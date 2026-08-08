Rest. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/high-level-lesson.md)
5. [What Rest Actually Is](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L01-what-rest-actually-is.md)
6. [Uri Design And Resource Modeling](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L02-uri-design-and-resource-modeling.md)
7. [Methods Status Codes Semantics](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L03-methods-status-codes-semantics.md)
8. [Representations And Content Negotiation](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L04-representations-and-content-negotiation.md)
9. [Statelessness Pagination Filtering Sorting](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L05-statelessness-pagination-filtering-sorting.md)
10. [Caching Conditional Requests Concurrency](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L06-caching-conditional-requests-concurrency.md)
11. [Idempotency Patch Bulk Errors](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L07-idempotency-patch-bulk-errors.md)
12. [Auth Rate Limiting Security](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L08-auth-rate-limiting-security.md)
13. [Versioning Evolution Hateoas](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L09-versioning-evolution-hateoas.md)
14. [Openapi Governance When Not Rest](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/lessons/L10-openapi-governance-when-not-rest.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/dictionary.md)
18. [00 Rest Mastery Levels](https://github.com/benstrumeyer/Study-Guide/blob/main/rest/00-rest-mastery-levels.md)


Part 1. Index.

REST, Designing HTTP APIs.
Go from "I made some endpoints" to designing consistent, evolvable HTTP APIs, and knowing when REST is the wrong tool.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what rest actually is
L02: uri design and resource modeling
L03: methods status codes semantics
L04: representations and content negotiation
L05: statelessness pagination filtering sorting
L06: caching conditional requests concurrency
L07: idempotency patch bulk errors
L08: auth rate limiting security
L09: versioning evolution hateoas
L10: openapi governance when not rest


Part 2. Rubric.

REST, Designing HTTP APIs: 1, 10 Self Assessment Rubric.

REST is deceptively easy to start and deceptively hard to do well. Most developers can wire up a route and return JSON on day one; far fewer can design an API that stays coherent as it grows, plays nicely with HTTP caches and proxies, and can evolve without breaking clients. This rubric maps that progression honestly. Score yourself on what you can do reliably under real conditions, not on what you've heard of.


Part 3. Concepts.

REST, Designing HTTP APIs: The Route Up.

HTTP APIs are everywhere, but most developers learn REST by imitation rather than by understanding its underlying model. This ladder takes you from the foundational mental shift, resources, not endpoints, all the way to the architect's judgment of when REST is the wrong tool entirely. Each rung builds directly on the last. Work through the handles before climbing.
Beginner What REST Actually Is: Resources Over HTTP.

Cluster: The mental shift from "endpoints" to "resources".

A REST API exposes named things (resources) addressed by URIs, and you act on them with a small fixed set of HTTP verbs. Client server, request/response, and the request line (method + path) form the core unit of communication. Contrast the "verb in the URL" RPC style  with resource oriented design, where the verb is the HTTP method and the noun is the path.

Handle: Take three RPC style routes you've written (e.g., ) and rewrite them as resources + verbs (, ). Write one sentence explaining what the "resource" is in each case.
Beginner URI Design and Resource Modeling.

Cluster: Designing readable, consistent URIs.

Collections vs singletons vs sub resources, plural nouns, hierarchy and nesting, when nesting becomes too deep, IDs vs slugs, path vs query parameters, and naming conventions (lowercase, hyphens, no file extensions, no trailing verbs). Model relationships carefully and avoid leaking your database schema, your table names and foreign keys are implementation details, not a public contract.

Handle: Design the full URI map for a small domain (e.g. a blog: posts, comments, authors, tags) on one page. List every collection and item path, mark which relationships are nested vs referenced by ID, and justify each nesting decision in a phrase.
Novice HTTP Methods and Status Codes: Honoring the Contract.

Cluster: The precise semantics of GET, POST, PUT, PATCH, DELETE, and the safe/idempotent properties of each.

Safe methods (GET, HEAD) have no side effects and may be prefetched or cached freely. Idempotent methods (PUT, DELETE, and GET) can be retried without changing the outcome beyond the first call, this matters enormously for retry logic and distributed systems. Choosing correct status codes across the 2xx/3xx/4xx/5xx families is equally important: 200 vs 201 vs 204, 400 vs 401 vs 403 vs 404 vs 409 vs 422, and never returning 200 with an error body. Use a Location header when returning 201 on resource creation.

The status code you choose is a direct report of what happened server side, not a formality.

Handle: Build a status code + method decision table for one resource's full lifecycle (create, read, update, replace, delete, plus three failure cases: "not found", "validation failed", "duplicate"). Mark each method safe/idempotent/neither and state why.
Novice Representations and Content Negotiation.

Cluster: A resource is separate from its representation.

The same resource  can be served as JSON, XML, or CSV, the URI names the thing, not the format. Accept and headers carry the negotiation; the client declares what it can accept, the server picks from what it can produce and declares the result. Within JSON, establish consistent conventions: camelCase vs snake case field names, dates as ISO 8601/RFC 3339 strings, how to handle money and large integers (avoid floating point), nulls vs omitted fields, and whether you wrap responses in an envelope  or return raw objects. These choices become a stable public contract the moment you ship.

Handle: Write the canonical JSON representation for one resource and document its rules: naming convention, date format, how absent vs null is handled, and whether you wrap in an envelope. Then show the same resource negotiated to a second format, or explain why you only offer JSON and what that tradeoff costs you.
Intermediate Statelessness, Pagination, Filtering, and Sorting.

Cluster: Statelessness and the practical query layer for large collections.

Statelessness means every request carries all the information needed to process it, no server side session affinity, no sticky routing. This constraint is what makes horizontal scaling straightforward. For collections, you need a query layer: pagination (offset/limit is simple but drifts on inserts; cursor/keyset pagination is stable but harder to implement), filtering, sorting, field selection (sparse fieldsets to reduce payload), and communicating the next page to the client (Link headers, next cursor in the body, or total counts). Design query parameters that compose cleanly without accidentally becoming a full query language.

Handle: Design the collection query contract for one large list endpoint: choose offset vs cursor pagination with a written rationale, define the filter/sort/field selection parameters, and show an example request plus the paginated response shape (including how the client gets the next page).
Intermediate Caching, Conditional Requests, and Optimistic Concurrency.

Cluster: HTTP's built in caching model and the ETag machinery that powers both caching and safe concurrent writes.

directives (, private, public) tell clients and intermediaries how long a response is fresh. ETag and are validators: on a re request, the client sends or, and the server returns (no body, saves bandwidth) if nothing changed. The same ETag validator doubles as an optimistic concurrency lock for writes: a PUT or PATCH sends, and the server returns if the resource was modified by someone else since the client last read it, preventing lost updates. Caching can live at the client, CDN, or reverse proxy, knowing which layer holds a stale copy is essential for debugging.

The same ETag that saves bandwidth on reads also guards writes from clobbering someone else's change.

Handle: Add HTTP caching to one read endpoint (set + emit an ETag, then demonstrate a on a conditional re request) and add optimistic concurrency to its update endpoint (require, return on a stale write). Document the full request/response pair for each scenario.
Advanced Idempotency Keys, PATCH, Bulk Ops, and Error Formats.

Cluster: Making unsafe operations safe to retry, partial updates done right, and machine readable errors.

Network failures happen after the server processes a request but before the client receives the response, for non idempotent POSTs (like charging a card or creating an order), this means retrying can duplicate side effects. Idempotency keys solve this: the client generates a unique key per logical operation, sends it in a header, and the server deduplicates on it for a window of time. For partial updates, PATCH is the right verb, but you must pick a patch format: JSON Merge Patch (RFC 7396) is simple and human readable but cannot explicitly set a field to null in all cases; JSON Patch (RFC 6902) is a precise operation list (add, remove, replace) but verbose. Bulk operations that partially succeed need a clear response shape. Machine readable error bodies via RFC 9457, with type, title, status, detail, and per field extensions, give API consumers something they can act on rather than just display.

The server never learns whether the first response was lost, only that the key was already seen.

Handle: Specify three things for one write heavy resource: (1) an idempotency key flow for create with the deduplication behavior documented, (2) a PATCH contract naming which patch format you chose and why, and (3) a error body covering a validation failure with per field detail.
Advanced Auth, Rate Limiting, and the API Security Surface.

Cluster: Authentication, authorization, and the controls that keep an API from being weaponized.

Authentication answers "who are you?" (Bearer tokens in the Authorization header); authorization answers "what are you allowed to do?" (scopes, roles, resource ownership). OAuth 2.0 is the standard delegation framework for third party access, the authorization code flow, scopes, and the distinction between short lived access tokens and longer lived refresh tokens are the concepts to internalize; the exact parameter names and endpoint URLs should be verified against current provider docs. API keys are simpler for machine to machine clients but carry their own lifecycle and rotation concerns. JWTs are stateless (no lookup), which is convenient, but revocation is genuinely hard, understand the tradeoff before defaulting to them. Rate limiting and throttling protect the service: with a header and rate limit headers tells clients how to back off gracefully. Never leak internal details in error messages; ensure HTTPS everywhere; scope permissions as narrowly as possible to the resource. Note: verify specific OAuth flows, JWT library behavior, and rate limit header conventions against current provider/framework documentation, these details shift.

Handle: Define the auth and protection model for an API: pick a token scheme with rationale, list the scopes/permissions for two resources, and design the full rate limit response (status, headers, ) plus what an unauthorized (401) vs forbidden (403) response looks like and why they are different.
Expert Versioning, Evolution, and the Richardson Maturity Model.

Cluster: Evolving an API without breaking clients, and mapping how "RESTful" an API actually is.

A breaking change is anything that forces existing clients to update: removing a field, renaming a field, changing a field's type, changing a status code, or removing an endpoint. Non breaking changes are additive: new optional fields, new endpoints, new optional query parameters. Additive evolution lets you avoid versioning for a long time, if you're careful. When you do version, the three common strategies are URI versioning (, simple and visible), header/media type versioning (cleaner URIs, harder to test in a browser), and "never version" via strict additive only discipline. Deprecation requires communication: sunset headers, documentation, and a reasonable migration window. HATEOAS (Hypermedia as the Engine of Application State) takes this further: responses include links and link relations so clients discover what transitions are available rather than hardcoding URLs. The Richardson Maturity Model maps the RESTfulness spectrum from Level 0 (one endpoint, one verb, RPC over HTTP) through Level 1 (multiple resources), Level 2 (HTTP verbs and status codes used correctly), to Level 3 (hypermedia controls), most production APIs target Level 2.

Each level is a stricter commitment to letting HTTP itself carry the meaning, culminating in responses that tell clients what they can do next.

Handle: Pick a real breaking change (e.g. renaming a field or splitting a resource) and write the migration: classify it as breaking, choose a versioning strategy with rationale, and write the deprecation plan (what you communicate, when, and how long you maintain both). Separately, place an existing API of yours on the Richardson Maturity Model and justify the level with specific examples.
Master OpenAPI, API Governance, and Knowing When REST Is Wrong.

Cluster: Treating the API as a product, and the architect's judgment of paradigm fit.

OpenAPI (formerly Swagger) is the lingua franca for describing REST APIs: schema first design means you write the spec before writing code, then generate documentation, client SDKs, server stubs, mocks, and contract tests from a single source of truth. Code first generates the spec from annotations, which is faster to start but tends to produce messier specs. Linting your spec against an org wide style guide (naming, error shapes, pagination contracts, versioning policy) is how you maintain consistency across many teams. At scale, webhooks fill the gap REST leaves for server initiated events, you define the event schema, the consumer registers a URL, and the server POSTs to it. For paradigm fit: REST excels at resource oriented CRUD with caching, broad client support, and human debuggable HTTP. GraphQL is better when clients have very different data needs and over/under fetching is a real cost (mobile clients vs dashboards against the same service). gRPC is better for low latency, high throughput, typed internal service to service communication with streaming needs. The decision is not religious, it is an engineering tradeoff anchored to your clients, your team's tooling, and your operational constraints.

Handle: Produce a one page API design guideline document for a hypothetical org (naming, errors, pagination, versioning, auth defaults) anchored to an OpenAPI spec excerpt showing at least one endpoint with request/response schema and error responses. Then write a short decision memo choosing REST vs GraphQL vs gRPC for two concrete scenarios with explicit tradeoff reasoning (client diversity, latency budget, team tooling, operational maturity).


Part 4. High Level Lesson.

REST, Designing HTTP APIs: A Complete Mini Course.

REST is deceptively easy to start and deceptively hard to master. Anyone can wire up a route and return JSON on day one. Far fewer people can design an API that stays coherent as it grows, plays nicely with HTTP caches and proxies, survives concurrent writers, resists retries turning into duplicate charges, and evolves for years without breaking the clients depending on it. This lesson takes you through all ten levels of that skill, from the foundational reframe, resources, not actions, to the architect's judgment of when REST is the wrong tool entirely.

By the end you will be able to: model a domain as resources and URIs without leaking your database schema; use HTTP methods and status codes precisely enough that caches, proxies, and retry logic all work for you instead of against you; design representations and content negotiation as a real public contract; build query layers for large collections that scale; use HTTP's caching and ETag machinery for both bandwidth savings and safe concurrent writes; make non idempotent writes safe to retry; design PATCH, bulk operations, and machine readable errors; secure an API with proper auth, scoping, and rate limiting; evolve an API without breaking clients, using the Richardson Maturity Model as an honest yardstick; and govern an API as a product, including knowing when GraphQL or gRPC is a better fit than REST.

How to use this lesson: Each level builds on the previous one, concepts from early levels (resources, methods, status codes) are assumed and reused everywhere later. Read straight through the first time, then use it as a reference: if you're mid conversation and want to go deeper on ETags, jump to Level 6. When you're ready to test yourself, use the "Prove it" line at the end of each level as a hands on exercise, and ask the assistant to grill you or role play a design review.

The 10 Level Map.

Level 1, What REST Actually Is: Resources Over HTTP.

Capability: You understand REST is about things, not actions. You can convert RPC style routes to resource oriented ones, and you read a request line (method + path) correctly.

Concepts in this level's cluster: the mental shift from endpoints to resources; RPC style vs. resource oriented design; client server and stateless constraints; the uniform interface; the request line as the atomic unit of design.

Teaching.

Picture a library. It doesn't have a "Get Book Door" and a separate "Return Book Door", it has books, each at a stable shelf address, and a small shared vocabulary of actions (borrow, return, renew) that apply universally. REST models APIs the same way: you expose resources, users, orders, invoices, each living at a stable URI, and you act on them using HTTP's small fixed vocabulary of methods (GET, POST, PUT, PATCH, DELETE) rather than inventing a bespoke verb per operation.

The alternative is RPC style design. Every operation is a custom procedure name, almost always sent as POST regardless of whether it reads or destroys data. This works in the sense that bytes get delivered, but it throws away everything HTTP infrastructure already knows how to do. A proxy, cache, or load balancer reads the method, not your private naming convention, to them, looks like a safe, cacheable read. If a cache serves a stale response to that "read," the deletion silently never happens as far as the client model is concerned.

REST, the architectural style Roy Fielding described in his 2000 dissertation, is a set of constraints layered onto HTTP. Three matter most here:
Client server: UI concerns and data/logic concerns are separated.
Statelessness: every request is self contained (developed fully at Level 5).
Uniform interface: every interaction goes through the same standardized vocabulary, HTTP methods, URIs, headers, status codes, which is what makes any REST API generically comprehensible to any HTTP aware tool.

Every HTTP request begins with a request line. This two part structure, method plus path, is the atomic unit of API design. The path names the resource; the method names the operation. Same path, different methods gives you distinct, unambiguous operations: fetches, replaces, partially updates, removes, creates a new one, lists them.

A critical nuance: a resource is not a database row. It's a conceptual thing your API exposes, it might be one row, a join across five tables, a computed aggregate, or external data. names "the collection of orders belonging to user 99," a meaningful domain concept, not a literal table. Don't let your URIs mirror your schema, that couples your public contract to an implementation detail that will change.

The conversion workflow: (1) name the noun the operation touches, not the action; (2) choose the plural collection path; (3) decide collection vs. specific member; (4) pick the method matching the true semantics (read becomes GET, create becomes POST, replace becomes PUT, partial becomes PATCH, remove becomes DELETE); (5) verify the (method, path) pair reads naturally; (6) write one sentence defining what the resource is, if you can't, the resource isn't well conceived yet. A trickier case: verbs like "cancel" usually aren't new endpoints, they're state changes: becomes with. The action lives in the method; the new state lives in the resource.

Common pitfalls: verbs baked into the path  which make method semantics meaningless; singular resource names  that create ambiguity between collection and member; nesting so deep it becomes brittle (, promote deeply nested things to their own top level collection); using POST for everything including reads, which breaks caching and retry semantics; and conflating resource design with your database schema. Also don't over apply the "no verbs" rule as dogma, some operations are genuinely action oriented with no clean CRUD analog ( is an accepted sub resource action pattern); know the principle before you break it.

Prove it: Take three RPC style routes you've written (e.g., ) and rewrite them as resources + verbs (, ). Write one sentence explaining what the "resource" is in each case.

Level 2, URI Design and Resource Modeling.

Capability: You design clean, consistent, guessable URIs without leaking your database schema, and know when to nest vs. reference.

Concepts in this level's cluster: collections vs. singletons vs. sub resources; plural nouns; hierarchy/nesting and its depth limit; IDs vs. slugs; path vs. query parameters; naming conventions (lowercase, hyphens, no extensions, no trailing verbs); avoiding schema leakage.

Teaching.

Good URIs are guessable, like a well organized library where a patron can navigate to Fiction/G/row 3/slot 12 without asking a librarian. If someone knows your API has, they should be able to correctly guess and that comments might live at.

Every resource type has two forms: a collection (, responds to GET list and POST create) and a singleton (, responds to GET, PUT/PATCH, DELETE). When resource B belongs to resource A, you choose between nesting (, B's identity depends on A) and referencing (, B stands alone, A is just a filter). The judgment call: does the child have independent identity, or does it only exist in the parent's context? Comments on a post are the canonical nesting case, a comment without a post is meaningless. A practical rule: nest one level deep for strongly owned children, stop at two or three levels max, beyond that, paths become brittle and start leaking join structure rather than domain meaning.

For identifiers, choose between numeric IDs (opaque, trivially unique, fast) and slugs (, readable, SEO friendly, but hazardous if mutable: renaming a slug breaks every bookmark and external link unless you 301 redirect old to new). For public content APIs, slugs are attractive; for most internal/developer APIs, numeric IDs or UUIDs are simpler and safer.

The path vs query split has a clean rule: path parameters identify a specific resource or collection; query parameters filter/sort/paginate/project a set. A common mistake is putting filter state in the path  because it "feels RESTy", it isn't; it creates a parallel namespace that collides with real IDs and can't be extended cleanly. Equally wrong: using a query param to identify a singleton ( is ambiguous about singular vs list intent), use.

Naming conventions to lock in before your first endpoint: collections are always plural (, never ); paths are lowercase; multi word segments use hyphens not underscores (safer in hyperlinked contexts); no trailing slash; no file extensions in the path (content type belongs in headers, not the URL); no verbs. The most insidious mistake is designing paths that mirror your database tables, this couples your public contract to a storage implementation detail that will inevitably change, forcing a breaking API change when it does.

The workflow: list your domain nouns becomes classify each as first class or subordinate becomes choose plural, hyphenated collection names becomes add singleton paths with / placeholders becomes decide nesting per relationship ("does the child exist without the parent?") becomes add query parameters for list behavior becomes sanity check for verbs, excessive depth, and guessability becomes document the whole thing on one page as a resource map (method path description table). This resource map is itself the artifact and the starting point for every later level.

Prove it: Design the full URI map for a small domain (e.g. a blog: posts, comments, authors, tags) on one page. List every collection and item path, mark which relationships are nested vs. referenced by ID, and justify each nesting decision in a phrase.

Level 3, HTTP Methods and Status Codes: Honoring the Contract.

Capability: You apply the correct verb for every operation, articulate safe/idempotent properties precisely, and choose status codes with surgical precision, never returning 200 with an error body.

Concepts in this level's cluster: safe methods (GET, HEAD); idempotent methods (GET, PUT, DELETE, HEAD) vs. non idempotent POST vs. conditionally idempotent PATCH; the 2xx/3xx/4xx/5xx status families and their specific members (200 vs 201 vs 204; 400 vs 401 vs 403 vs 404 vs 409 vs 422); the Location header on 201.

Teaching.

Every HTTP method carries a precise behavioral promise, and infrastructure between your client and server (load balancers, CDNs, retry logic, browser prefetchers) trusts that promise completely. Two properties matter above all:

Safe means the method has no side effects, clients and intermediaries can invoke it freely, prefetch it, or let crawlers follow it without consent. GET and HEAD are safe. If your GET endpoint has a side effect (e.g., ), every automated system that speculatively follows GET links is now silently triggering that side effect, a real bug class.

Idempotent means calling the method N times produces the same server state as calling it once. GET, HEAD, PUT, and DELETE are idempotent by spec; POST is not; PATCH is not guaranteed to be (it depends on whether your patch instruction is absolute, "set field to value," idempotent, or relative, "increment by 1," not idempotent). This matters enormously for retries: a network timeout is ambiguous about whether the server processed the request. If the method is idempotent, blind retry is safe. If it isn't (POST), retrying can duplicate a real world effect like a $500 charge, which is exactly the problem idempotency keys (Level 7) exist to solve. Note safe implies idempotent, but not the reverse.

Choosing the method: fetching becomes GET; creating with server assigned ID becomes POST to the collection, with a Location header in the response; creating/replacing at a known ID becomes PUT; replacing the whole resource becomes PUT (omitted fields get erased/defaulted, PUT must not silently merge, or you've turned it into a confusing PATCH); changing a few fields becomes PATCH; removing becomes DELETE. The most common failure mode is using POST for everything because "it's the one that takes a body", this discards the entire safety/idempotency signal that retry systems, caches, and monitoring depend on.

Status codes are three digit codes grouped by leading digit, 1xx informational, 2xx success, 3xx redirect, 4xx client error, 5xx server error, and the family matters even when a client doesn't recognize the specific code (a client seeing an unfamiliar 4xx should still treat it as "client's fault, don't blindly retry"). Within 2xx: 200 OK is the generic success with body; 201 Created is specifically for successful creation and must carry a Location header pointing at the new resource; 204 No Content means success with nothing to return (typical for DELETE) and must not carry a body; 202 Accepted signals asynchronous processing has begun.

Within 4xx, precision is everything: 400 Bad Request is for malformed/unparseable requests (can't even interpret it); 401 Unauthorized, despite the name, actually means unauthenticated, and must include a header; 403 Forbidden means authenticated but not permitted, retrying with the same credentials won't help; 404 Not Found means nothing exists at this URI (or you're deliberately hiding that it does, for security); 405 Method Not Allowed means the resource exists but this method isn't supported here, and must include an Allow header; 409 Conflict covers duplicate creation attempts, invalid state transitions, or concurrency conflicts; 410 Gone is a permanent, intentional removal (distinct from 404's ambiguity); 415 Unsupported Media Type is for an unrecognized request Content Type; 422 Unprocessable Entity is for syntactically valid but semantically invalid data (a business rule violation, distinct from 400's parse failure); 429 Too Many Requests signals rate limiting and needs a header. Within 5xx, 500 is your fault (unhandled exception, never leak a stack trace), while 502/503/504 typically come from infrastructure and should be treated by clients as retriable.

The single worst anti pattern in REST API design is returning with in the body. Every piece of infrastructure that reads status codes, load balancer health checks, CDN caching, APM/monitoring, SDK retry logic, sees a success and acts accordingly. The error becomes invisible to everything except a human reading the body. Rule: if something went wrong, the status code is 4xx or 5xx, no exceptions.

Common pitfalls: using POST for everything (kills retry safety and cacheability); returning 200 for errors (the capital sin above); confusing 401 with 403 (401 = "go authenticate," 403 = "stop, more credentials won't help"); returning 404 on a DELETE retry when the resource is already gone (defensible fix: treat "already deleted" as success, 204, and be consistent); omitting the Location header on 201; treating PUT as if it were PATCH by silently merging instead of replacing; using 422 for auth failures (reserve it for validation); and leaking stack traces or internal paths in 500 bodies (log internally with a correlation ID, return a sanitized body instead).

Prove it: Build a status code + method decision table for one resource's full lifecycle (create, read, update, replace, delete, plus three failure cases: "not found," "validation failed," "duplicate"). Mark each method safe/idempotent/neither and state why.

Level 4, Representations and Content Negotiation.

Capability: You know a resource and its representation are separate things, use Content Type/Accept correctly, and design JSON bodies as deliberate, stable public contracts.

Concepts in this level's cluster: resource vs. representation; Content Type and Accept headers; content negotiation and quality factors; Vary header; JSON naming conventions (camelCase vs snake case); ISO 8601/RFC 3339 dates; money and large integer handling; null vs. omitted fields; envelopes vs. raw bodies.

Teaching.

A museum coin is the resource; a photograph, a rubbing, a curator's description are all different representations of that same coin. None of them is the coin. Likewise, names a resource; what actually crosses the wire, JSON, XML, CSV, is a representation, chosen through content negotiation: the client advertises what it can handle via the Accept header (with optional q quality factors expressing preference order, e.g. ), the server picks its best match, and declares the chosen format in on the response. If nothing matches, the server returns. On requests carrying a body, the client's own header tells the server how to parse it; an unsupported one gets. When a server negotiates content, it must emit a Vary header (typically ) so caches key their stored copies correctly, otherwise a cache can serve a JSON response to a client that asked for XML.

In practice most APIs only offer JSON, and that's a legitimate, documented choice, but understanding the machinery means you can add a second format later without breaking anyone, and it explains headers you'll see everywhere (, for compression, gzip typically shrinks JSON 70 80%).

The second half of this level is designing the JSON body itself, a decision set that calcifies the moment you ship, because clients write code against it:
Field naming: pick camelCase (idiomatic JS/mobile) or snake case (idiomatic Python/Ruby) and apply it everywhere, including nested objects. The specific choice matters less than uniformity, a field that's orderId in one endpoint and order id in another is a tax on every integrator.
Dates/times: always ISO 8601/RFC 3339 strings, never Unix epoch integers or locale formats. Timestamps must carry a timezone offset or Z; date only values use. This gives you lexicographic sortability and unambiguous parsing everywhere.
Numbers, the money and big integer traps: JSON numbers are IEEE 754 doubles. Never represent money as a float ( is not exactly ), use an integer in the smallest currency unit  or a decimal string. Any integer that could exceed 2 53 (64 bit database IDs) must be sent as a string, or JS clients will silently truncate it, this is exactly the bug that forced Twitter to add a parallel id str field.
Null vs. omitted: these are different signals. A present field with null typically means "explicitly cleared/known absent"; an absent field means "not applicable in this context." Flip flopping between the two breaks strictly typed clients (Go, TypeScript, Swift) that distinguish "missing key" from "explicit null." Pick one policy (nullable always, omit when inapplicable, or a documented hybrid) and hold to it.
Envelope vs. raw body: wrap in or return the resource directly? Envelopes give you a consistent home for metadata (request IDs, pagination) without depending on headers, at the cost of an extra unwrap step for every client. A common pragmatic pattern (GitHub, Stripe): raw body for single resources, a light envelope for lists.

Common pitfalls: floating point money (rounding drift at scale); timestamps with no timezone (ambiguous across DST/data center migrations); inconsistent field naming conventions within one API; flip flopping null vs. omitted for the same logical field; forgetting Vary when doing content negotiation (a CDN serves the wrong format); enveloping inconsistently across endpoints ( here, there); exposing raw DB column abbreviations (crt ts, ord stat cd) as your public field names; and leaving enum values undocumented (clients hardcode from examples and miss valid states, always note "this list may grow, handle unknown values gracefully").

Prove it: Write the canonical JSON representation for one resource and document its rules: naming convention, date format, how absent vs. null is handled, and whether you wrap in an envelope. Then show the same resource negotiated to a second format, or explain why you only offer JSON and what that tradeoff costs you.

Level 5, Statelessness, Pagination, Filtering, and Sorting.

Capability: You explain why statelessness enables horizontal scaling, and design a coherent, composable query layer for large collections.

Concepts in this level's cluster: statelessness as an architectural constraint; offset/limit vs. cursor/keyset pagination and their tradeoffs; filtering (exact match, range, multi value); sorting conventions; sparse fieldsets; the response envelope for lists.

Teaching.

At a library with no memory of you, every visit requires you to state who you are and what you want from scratch, frustrating for a person, but exactly what lets any librarian at any desk serve any patron. That's statelessness: the server holds no session state between requests; every request carries everything needed to process it, most concretely, authentication travels as a bearer token on every request rather than living in server side session memory. This is why JWTs (self contained, signature verifiable without a database lookup) fit REST so naturally, and why session store backed auth reintroduces exactly the shared dependency coupling statelessness is designed to avoid. The payoff is horizontal scaling: any of a hundred server instances behind a load balancer can handle any request, no sticky routing, no session replication. The cost: tokens are bigger than session IDs, and you can't invalidate a JWT early without adding back a lookup (a blocklist), a deliberate, honest tradeoff, not a free lunch.

A well designed list endpoint answers four questions via query parameters, composably: which page, which subset (filter), what order (sort), which fields (sparse fieldsets).

Pagination is the central, consequence laden decision. Offset/limit  is intuitive and supports jumping to arbitrary pages, but degrades at scale: the database must skip N rows before returning your page (slower with depth), records shift under concurrent inserts (you skip or duplicate items), and total counts require expensive full scans. Cursor/keyset pagination replaces "skip N rows" with a stable pointer: "give me rows after the last one you saw." The cursor is an opaque, client treated as black box token (often base64) encoding the sort key values of the last row. This gives consistent index seek performance at any depth and stability under concurrent writes, at the cost of no random page jumping, and it requires a unique tiebreaker in the sort (usually id), sorting by a non unique field alone makes cursors ambiguous when two rows tie. Decision rule: cursor for large/unbounded datasets with sequential "load more" UIs; offset for small, bounded datasets with genuine page number UIs where jump to page matters more than correctness under concurrent writes.

Filtering should stay a flat, exact match first vocabulary, with a documented convention for ranges (suffix or bracket ) and multi value sets. The critical judgment call is knowing when to stop: if clients need arbitrary boolean logic across many fields, that's a signal for a dedicated endpoint with a structured JSON body, not an ever more baroque query string. Filter parameter names are part of your public contract, they should be chosen for the domain, not copied verbatim from database column names, so a schema rename doesn't force an API version bump.

Sorting uses a field + direction convention, most commonly the minus prefix ( = descending by created at, tiebroken ascending by id). Only expose sortable fields that are actually indexed, an arbitrary sort field can trigger a full table scan. Document sortable fields explicitly and return for anything else.

Sparse fieldsets  let bandwidth constrained clients request only what they need, implement this reactively, once you have evidence of a real payload size problem, not speculatively.

The response needs the page's data plus enough for the client to get the next page. An envelope object  is more common in practice than Link headers (, RFC 5988) because it's self contained and survives gateways/logging pipelines that strip headers, though Link headers are the more "correct" HTTP mechanism and are what GitHub's API uses.

Common pitfalls: defaulting to offset pagination on tables that will grow large (migrate to cursor, or support both with a deprecation signal); tying a cursor to a non unique sort key (always append a unique tiebreaker); making pagination stateful by storing the cursor server side keyed by a short token (this violates statelessness and adds a shared, unbounded, expiring cache, encode the position directly in the cursor instead); always computing and returning total count (expensive at scale, gate it behind an explicit opt in, or return an estimate); leaking schema through filter parameter names; failing to bound limit (someone requests and you dutifully execute it); forgetting that filters must be reapplied on every cursor paginated request (they aren't encoded in the cursor, clients must repeat them, or you must); and designing an unbounded nested filter language in query parameters instead of routing complex queries to a dedicated search endpoint.

Prove it: Design the collection query contract for one large list endpoint: choose offset vs. cursor pagination with a written rationale, define the filter/sort/field selection parameters, and show an example request plus the paginated response shape (including how the client gets the next page).

Level 6, Caching, Conditional Requests, and Optimistic Concurrency.

Capability: You use HTTP's layered caching model and the ETag/Last Modified validators for both cache revalidation (304s) and safe concurrent writes (412s).

Concepts in this level's cluster: Cache Control directives and the three cache layers (client, CDN, reverse proxy); ETag and Last Modified as validators; conditional GET (If None Match/If Modified Since becomes 304); conditional writes (If Match becomes 412) as optimistic concurrency control; the 412 vs. 428 distinction.

Teaching.

A librarian who says "you have the March edition, nothing newer has arrived" instead of handing you a redundant copy is performing a 304 Not Modified. A colleague who submits an edit that silently overwrites another colleague's uncommitted edit, with no error, just quietly wrong data, has caused a lost update. HTTP solves both problems with the same mechanism: a validator, a fingerprint naming a specific version of a resource. Sent on a GET, it lets the server skip re transmitting an unchanged body. Sent on a write, it lets the server refuse to apply a write to data that's changed since you last read it. The key insight: ETags are version tokens first, cache optimizers second, the same header does double duty for bandwidth and for correctness.

Caching happens in three places, all governed by the response header: the client cache (browser/library), the shared/CDN cache (Cloudflare, Varnish, the big multiplicative win, since one response serves thousands of clients), and a reverse proxy at the origin. Key directives: (fresh for N seconds); (never cache anywhere, for sensitive data); (confusingly, this does cache, but must always revalidate before serving, not the same as no store); private (client cache only, not CDNs, for user specific data); public (any cache may store); (max age but scoped to shared/CDN caches); (never serve stale under any circumstance); immutable (never revalidate, for content hashed static assets).

An ETag is an opaque string uniquely identifying one version of a resource, generated via a hash of the body, a version counter, or a timestamp, and must be quoted (, not bare abc123). A strong ETag implies byte for byte identity; a weak ETag  implies semantic equivalence only. Last Modified is a simpler, lower resolution (second granular) timestamp validator, easy to derive from an updated at column; if you emit both, prefer the ETag check when both conditional headers arrive.

On a conditional GET, the client resends its stored validator: means "give me the body only if the ETag differs", if it matches, the server returns with no body, and the client reuses its cache, saving the full transmission. On a conditional write, the same ETag becomes a concurrency guard: on a PUT/PATCH means "apply this only if the resource's current ETag is exactly this", if another writer already changed it, the server returns, and the client must re fetch and retry. This is optimistic concurrency control: no lock is held during editing; conflicts are assumed rare and resolved only if one actually occurs, which fits stateless HTTP far better than pessimistic locking. Distinguish (you supplied a precondition and it evaluated false) from (you supplied no precondition at all, but the server requires one), using 428 as a guard rail means a client can't accidentally clobber data by simply forgetting to send.

Implementation detail that matters: there's a classic TOCTOU race between checking the ETag and committing the write. The robust fix pushes the version check into the database transaction itself, so if zero rows are affected, you know a concurrent writer won and you return 412; if one row is affected, you won the race.

Common pitfalls: forgetting to quote ETags (silently breaks some clients/proxies); confusing with (no cache still stores, just always revalidates, for truly sensitive data you want no store); computing ETags from volatile fields like a view counter, which defeats caching by changing on every request; omitting on 304 responses (the client won't know when to revalidate again); treating as optional on writes (reopens the lost update hole, prefer 428 to force it); caching private, user specific data as public (CDNs will happily serve user A's data to user B); ETags that differ across server instances due to non deterministic serialization (always sort keys and use canonical timestamp formats); and caching error responses like 404 without (a CDN can keep serving a stale "not found" after the resource is created).

Prove it: Add HTTP caching to one read endpoint (set Cache Control + emit an ETag, then demonstrate a 304 on a conditional re request) and add optimistic concurrency to its update endpoint (require If Match, return 412 on a stale write). Document the full request/response pair for each scenario.

Level 7, Idempotency Keys, PATCH, Bulk Ops, and Error Formats.

Capability: You make unsafe POST operations safe to retry, apply PATCH correctly with a chosen format, design partial success batch endpoints, and produce machine readable error bodies.

Concepts in this level's cluster: idempotency keys for retryable creates; JSON Merge Patch (RFC 7396) vs. JSON Patch (RFC 6902); bulk operation patterns and partial success reporting (207 Multi Status); problem+json (RFC 9457) error bodies.

Teaching.

A payment terminal that hiccups mid transaction and doesn't know whether the charge went through faces exactly the retry ambiguity problem from Level 3, except here the fix isn't "retry less" (retries are the correct behavior for unreliable networks), it's making the operation safe to retry by attaching a receipt number up front. That's an idempotency key: the client generates a unique token (typically UUIDv4) before the first attempt, sends it in an header, and reuses the same key on every retry of that same logical operation. On first receipt the server processes normally and durably stores, atomically with the operation itself, or a crash between the two steps leaves the key unwritten and a retry re executes. On a duplicate key, the server returns the stored response verbatim (same status code, a replayed create still returns 201, not 200) without re executing. If a second request with the same key arrives while the first is still processing, return ("already in progress, retry shortly"), the server has no result yet to replay. Keys are scoped per authenticated client and expire after a window (Stripe uses 24 hours). A subtle asymmetry worth documenting: on a 4xx failure the key should not be consumed (the operation never executed, fix and retry with the same key); on a 5xx failure the key should remain consumed, because the operation may have completed before the crash.

PATCH exists for partial updates, but the HTTP spec doesn't define its body format, that's a media type choice. JSON Merge Patch (RFC 7396) sends a partial JSON object; present fields overwrite, absent fields are untouched, null deletes a field. It's simple and readable but can't do array element operations and can't distinguish "leave this nested object alone" from "replace it entirely", setting a sub object triggers full replacement, silently deleting sibling keys you didn't mean to touch. JSON Patch (RFC 6902) sends an array of explicit operations (add, remove, replace, move, copy, test) addressed by JSON Pointer paths, far more expressive (array manipulation, and a test op that acts as an inline precondition enabling atomic conditional patches) but noticeably more complex to generate and parse. Choose Merge Patch for flat domain objects; choose JSON Patch for document style resources needing array or nested object surgery. Neither replaces PUT: PUT is for when the client holds the complete intended state; PATCH is for when the client holds a diff. And PATCH is not idempotent by spec, an additive JSON Patch operation applied twice can change the resource twice.

Bulk operations come in three shapes: a synchronous batch create endpoint ( with an array body, returning per item results); a PATCH collection endpoint for bulk status updates; or an async job polling pattern ( becomes with a job ID, client polls ) for slow or very large batches. The hard design question is partial success: all or nothing (atomic, transactional, simplest for clients but one bad item can reject everything valid), best effort (each item processed independently, results returned via with a per item status/resource/error), or fail fast (stop at first failure, report index, rare, only sensible for ordered workflow steps). is the correct status for a heterogeneous outcome batch, returning when three of a hundred items failed is a lie that hides failures from clients checking only the top level status.

Machine readable errors follow RFC 9457 problem+json (supersedes RFC 7807): type (a stable, dereferenceable URI naming the error category, not a bare string, so it can double as documentation and clients can branch on it programmatically; is an explicit fallback if you lack docs), title (fixed short summary of the type), status (the HTTP code, duplicated in body for log only consumers), detail (human readable specifics of this occurrence), and instance (a URI identifying this specific occurrence, useful for support/log correlation). The community standard extension for validation failures is an array with per field field, code (a stable snake case string clients can localize), and detail. The response Content Type is, letting clients distinguish a problem body from a normal payload before even parsing JSON.

Common pitfalls: generating a fresh idempotency key on every retry attempt instead of once up front (defeats the entire mechanism); returning 200 instead of the original 201 on a replay (breaks clients checking to detect "was this newly created"); copying POST's required field validation onto PATCH (Merge Patch's absent means unchanged semantics require PATCH validation to not mandate fields that legitimately aren't present); silently nulling sibling fields via Merge Patch's whole object replacement of nested structures; returning for a partially failed batch instead of; making type in problem+json a bare string instead of a URI; and leaking implementation details (stack traces, internal class names) in the detail field, that's for API consumers, not for debugging your own service.

Prove it: Specify three things for one write heavy resource: (1) an idempotency key flow for create with the deduplication behavior documented, (2) a PATCH contract naming which patch format you chose and why, and (3) a problem+json error body covering a validation failure with per field detail.

Level 8, Auth, Rate Limiting, and the API Security Surface.

Capability: You distinguish authentication from authorization, implement bearer token/OAuth/API key schemes appropriately, and design rate limiting and error responses that don't leak information.

Concepts in this level's cluster: authentication vs. authorization; Bearer tokens; API keys; OAuth 2.0 (Authorization Code flow, scopes, access vs. refresh tokens); JWT tradeoffs (stateless verification vs. revocation difficulty); rate limiting (429, Retry After, quota headers, token bucket/sliding window); least privilege scoping; not leaking information in errors.

Teaching.

At a secure office building, showing your passport once at the front desk is authentication, proving who you are, producing a badge (a token). Showing that badge at every subsequent door, where colored stripes gate which doors open, is authorization, a separate check of what an already known identity is allowed to do. HTTP status codes track this split precisely: (misleadingly named, it actually means unauthenticated: no credentials, or invalid ones, with a header telling the client how to fix that) tells a client "go get better credentials and retry"; (identity known, action denied) tells a client "stop, re authenticating won't help." Getting this distinction backwards breaks client retry logic.

The dominant REST auth pattern is the Bearer token in the Authorization header, "bearer" meaning whoever holds it can use it, with no further proof, which is exactly why transport security (HTTPS everywhere, no exceptions) is non negotiable and tokens must never appear in URLs (they leak into logs, browser history, and Referer headers). For machine to machine clients with no interactive user, cron jobs, CI pipelines, partner integrations, a long lived opaque API key (delivered the same way, via the Authorization header) is the simpler, correct tool; because it's long lived, rotation (supporting two active keys during a transition) and revocation/audit logging must be built in from day one, and keys should be scoped as tightly as the integration needs (a read only reporting key should not carry write access).

OAuth 2.0 is a delegation framework, not itself an authentication protocol, it lets a user grant a third party app limited access without the app ever seeing the user's password. The Authorization Code flow is the model to internalize: the app redirects the user to an authorization server with requested scopes; the user authenticates there and consents; the auth server redirects back with a short lived code; the app's backend exchanges that code plus a client secret for an access token and a refresh token (server to server, never exposed in the browser); the short lived access token rides every API call; when it expires, the refresh token silently gets a new one. Scopes  are the mechanism for requesting and granting fine grained permission, coarse enough for a human consent screen, fine enough to enforce least privilege. OAuth is a framework whose exact parameter names, endpoints, and grant types are provider specific and shift, always verify against current docs before implementing.

JWTs are the common access token format: a signed, base64url header.payload.signature carrying claims (sub, exp, scope) that any holder of the public key can verify with stateless verification, no database round trip needed, which is the whole draw for horizontally scaled, stateless architectures. The cost is revocation: once issued, a JWT is valid until it expires, full stop, you can't un issue it. Mitigations are all partial: keep lifetimes short (minutes to low hours), maintain a blocklist for critical revocation events (which reintroduces the very state you were trying to avoid, a deliberate tradeoff), and rotate signing keys periodically.

Rate limiting protects backend capacity: exceeding a quota returns with a header (seconds, or an HTTP date) telling the client exactly when it's safe to retry. Good API citizenship also means exposing quota state proactively on every successful response via headers like, clients that can see how close they are can throttle themselves before hitting the wall, avoiding thundering herd retry storms. Layered quota strategies combine per IP (coarse, anonymous abuse defense), per API key/per user (the main lever, enables tiered plans), and per endpoint limits (expensive operations like PDF generation get their own lower ceiling). The two practical algorithms: token bucket (a bucket holds N tokens, refills at rate R, allows bursts up to bucket size, simple and intuitive to explain to consumers) and sliding window (counts requests in the trailing N seconds, smoother, avoids the fixed window boundary burst problem, costs more storage per caller).

Least privilege in practice means: design scopes before designing endpoints; scope by resource type and operation level (// as separate grants); never infer scope from role alone (an admin role token still only carries the scopes actually requested); and, critically, check ownership, not just scope. A token with scope should only be able to read orders it owns; returning another user's order to an authenticated but differently scoped caller is BOLA (Broken Object Level Authorization), one of the most prevalent real world API vulnerabilities. Finally, error responses must be helpful to legitimate callers but opaque to attackers: don't distinguish "user not found" from "wrong password" in a 401 (user enumeration); return rather than when a resource exists but the caller doesn't own it (a 403 confirms existence, is information leakage); never let a 500 body carry a stack trace or SQL error (log server side with a correlation ID, return only the ID and a generic message).

Common pitfalls: tokens in URLs (logged everywhere); returning 403 for resources the caller doesn't own instead of 404 (confirms existence to an attacker); confusing 401/403 or omitting; long lived access tokens (eliminates your safety window after a leak, keep them short, lean on refresh tokens); no rate limit headers on success responses (clients discover the ceiling only by hitting it); missing or wrong (forces clients to guess and over retry); a single all encompassing scope like full access (not a scope model, a bypass, a compromised token exposes everything); and leaking internal detail in 500 bodies.

Prove it: Define the auth and protection model for an API: pick a token scheme with rationale, list the scopes/permissions for two resources, and design the full rate limit response (status, headers, Retry After) plus what an unauthorized (401) vs. forbidden (403) response looks like and why they're different.

Level 9, Versioning, Evolution, and the Richardson Maturity Model.

Capability: You distinguish breaking from non breaking changes, evaluate versioning strategies on real tradeoffs, plan deprecation properly, understand HATEOAS, and can honestly place any API on the Richardson Maturity Model.

Concepts in this level's cluster: breaking vs. additive changes; URI versioning vs. header/media type versioning vs. "version never"; deprecation and sunset headers; HATEOAS and link relations; the Richardson Maturity Model (Levels 0 3).

Teaching.

Once an API has production clients you don't control and can't redeploy, it becomes a published transit map that people have memorized, rename a station or split a line and stranded commuters show up at platforms that no longer exist. The core diagnostic question for any change is: "if a client doesn't update, does this deployment break it?" Breaking changes: removing or renaming a field, changing a field's type, making an optional request field required, removing an endpoint or method, changing a status code's meaning, tightening validation on previously accepted input, or splitting one resource into two. Additive (non breaking) changes: new optional response fields, new optional query parameters, new endpoints, new methods on an existing resource, relaxed validation. The crucial nuance is that additive safety depends on clients following the robustness principle (Postel's Law, "be conservative in what you send, liberal in what you accept"): if your clients are strictly typed and error on unrecognized JSON keys, then even adding a field becomes breaking for them, which is exactly why your SDKs matter as much as your wire contract. New enum values are a similar trap: additive in principle, but breaking for any client with an exhaustive switch statement, document your enum extensibility contract explicitly.

Three versioning strategies, each with real tradeoffs: URI versioning  is the most common in practice, highly visible in logs/browsers/curl, trivial to route at a gateway, but technically violates the principle that a URI identifies one stable resource ( and are "the same user," conceptually), and tempts teams to bump the whole API when only one endpoint changed. Header/media type versioning (, or a custom header) keeps URIs semantically clean and can support fine grained date based versioning (Stripe's ), at the cost of being invisible in a browser bar and requiring Vary on every response so caches key correctly on the header. "Version never", pure additive evolution, old and new fields coexisting during a migration window, needs no versioning infrastructure and imposes zero coordination cost on clients, but demands total discipline forever and eventually still needs a deprecation cycle when cruft must be removed; it can't express a true rename, only "add the new name alongside the old."

A version strategy is worthless without a deprecation lifecycle: announce via the Deprecation response header and documentation with a stated sunset date; add the Sunset header (RFC 8594) to responses from the deprecated surface, ideally with a; run both versions in parallel for a real migration window (six to eighteen months for public APIs); monitor actual traffic by version/client before removing anything, sunsetting while a critical partner is still on the old path is a preventable production incident; and when you do remove it, return, not, 410 explicitly signals "this existed and was intentionally removed," distinct from 404's ambiguity about typos versus real absence.

HATEOAS (Hypermedia As The Engine Of Application State) is REST's most misunderstood constraint and the defining trait of Maturity Level 3. Instead of clients hardcoding which URLs and transitions are valid at each resource state, the server embeds links describing what's actually available right now. If an order is already confirmed, the server simply omits the confirm link and no client side guard is needed; if the underlying URL for cancellation changes, clients that follow the link never notice. Link relations (self, next, prev, related, and IANA registered others) standardize what a link means, not just where it points. Common formats include HAL ( links/ embedded, minimal, widely adopted informally), JSON:API (fully opinionated), and Siren/JSON LD (more complex, less common). Most teams that adopt anything adopt lightweight HAL style links without full spec formality, pragmatic Level 3.

The Richardson Maturity Model maps how far an API actually travels down the REST path, as a descriptive tool for honest conversation, not a report card to maximize: Level 0, the "swamp of POX," one endpoint, one verb (almost always POST), the real operation named inside the body; status codes are ignored (everything's 200), caching is impossible. Level 1, multiple distinct resource URLs exist, but a single method (still typically POST) does everything to each. Level 2, multiple resources and correct, semantic use of HTTP verbs and status codes; this is where caching, safe retries, and standard tooling actually start paying off, and it's where the overwhelming majority of real world "REST APIs" live and should live. Level 3, Level 2 plus HATEOAS; this is what Fielding's dissertation actually requires to be called REST, but it carries real costs (bigger payloads, more server side link assembly, cache invalidation complexity for dynamic hrefs) that most teams reasonably decline to pay unless client coupling is causing genuine, ongoing maintenance pain.

Common pitfalls: treating "we've never broken a client" as proof "our changes are always non breaking" (an added enum value silently breaks any exhaustive switch); URI versioning the entire API when only one endpoint changed (forces every client to retest everything); sunsetting without pulling actual usage analytics first (a very bad surprise on launch day); chasing Level 3 as a prestige goal rather than a solution to a named coupling problem; forgetting Vary under header based versioning (a CDN serves the wrong version); returning 404 instead of 410 after a real sunset; and shipping HATEOAS links that no client actually follows, vestigial links that drift out of sync and carry all of hypermedia's costs with none of its benefit (either build the client to follow them, or don't implement them at all; an honestly maintained Level 2 beats a decorative Level 3).

Prove it: Pick a real breaking change (e.g. renaming a field or splitting a resource) and write the migration: classify it as breaking, choose a versioning strategy with rationale, and write the deprecation plan (what you communicate, when, and how long you maintain both). Separately, place an existing API of yours on the Richardson Maturity Model and justify the level with specific examples.

Level 10, OpenAPI, API Governance, and Knowing When REST Is Wrong.

Capability: You treat the API as a long lived product, schema first design, org wide linting, deprecation policy at scale, and you exercise real paradigm judgment among REST, GraphQL, and gRPC.

Concepts in this level's cluster: OpenAPI and schema first vs. code first design; style linting and API governance; webhooks; paradigm selection (REST vs. GraphQL vs. gRPC).

Teaching.

Before electricity became standardized infrastructure, every building ran its own generator with its own voltage, fine until you needed buildings to connect. The same holds for APIs: one team can get by on informal convention; five teams sharing a platform cannot, or the fourth team ships and clients break. OpenAPI (formerly Swagger) is the machine readable YAML/JSON contract that makes many author consistency possible: a single spec (openapi, info, servers, paths, components, security) can generate reference docs, client SDKs in a dozen languages, server stubs, mock servers for frontend teams, and contract tests that fail CI when the live service drifts from the spec. The $ref mechanism (reusable schemas in ) is the leverage point: define PaymentMethod once, reference it from twenty operations, and a single edit propagates everywhere.

Two philosophies get you there: code first (annotate implementation code, generate the spec from it, fast to start, automatically in sync, but only as clean as the annotations) and spec first/design first (write and review the YAML before any code, forces deliberate design, harder to keep disciplined, but is what public/multi consumer APIs almost always converge on as they mature). Whichever you pick, the spec must be a single canonical, versioned artifact, tested against the live service.

Style linting (tools like Spectral) turns your API design guide into enforced CI rules, path casing, required error shapes, mandatory descriptions, no inline schemas, so consistency doesn't depend on a reviewer catching every naming deviation by hand. Governance at the platform level layers on top: a written, versioned design guide (not a wiki page nobody reads) covering naming/errors/pagination/versioning/auth defaults; a lightweight design review process for new or breaking endpoints, catching problems before code is written; a formal deprecation policy (notice period, Deprecation/Sunset headers, removal date) so removals are never a fire drill; and a machine readable changelog with migration guides for breaking changes.

REST is fundamentally request driven, but real systems need server initiated events, the standard answer inside a REST platform is webhooks: the consumer registers a callback URL, and the server POSTs to it when an event fires. A well governed webhook system needs a subscription API, a consistent event envelope (type, timestamp, payload, delivery ID), signature verification (HMAC over the raw body, so receivers can reject spoofed calls, omitting this is a real, common vulnerability), retry with exponential backoff, and idempotent event handling on the receiving side, since delivery may repeat. OpenAPI 3.1 added a first class webhooks section to document these payload shapes alongside regular endpoints.

The Master tier judgment call is paradigm selection, knowing when REST is not the right tool. REST wins for resource shaped CRUD, broad/heterogeneous client bases (browsers, mobile, partners), and anywhere HTTP caching infrastructure is a real asset, it's the lowest friction interoperability story and the easiest to debug and operate. GraphQL wins when different clients need meaningfully different shapes of the same underlying graph, a mobile card needs 4 fields, a dashboard needs 30, turning REST's choice between building N bespoke endpoints or over fetching into a single client driven query; its honest costs are harder HTTP level caching (a single POST endpoint defeats URL based caching, requiring persisted queries or normalized query caching instead), field level authorization complexity, N+1 query problems requiring DataLoader style batching, and the need for query depth/complexity limits to prevent an accidental or adversarial "fetch everything" request. gRPC wins for internal, same team, same network service to service calls needing low latency, high throughput, bidirectional streaming, and compile time enforced typed contracts (via files), its costs are limited browser support (needs gRPC Web or a transcoding proxy), non human readable wire format requiring dedicated tooling (grpcurl), and the operational discipline protobuf field numbering requires for safe schema evolution.

The decision framework is three ordered questions: who are the clients (public/browser becomes REST; internal services becomes consider gRPC; mobile with wildly different view needs becomes consider GraphQL); what's the data model (resource CRUD becomes REST; interconnected graph with heterogeneous consumer needs becomes GraphQL; typed method calls between services becomes gRPC); what are the operational constraints (caching critical becomes REST; latency/throughput critical in a controlled network becomes gRPC; developer velocity and flexible queries becomes GraphQL). These answers rarely all point the same direction, the deliverable is a memo that names the tradeoffs you're deliberately accepting, not a claim that one paradigm is universally correct. This is exactly what distinguishes senior engineering judgment (choosing the right tool per constraint) from junior default reaching (choosing the familiar tool regardless of fit).

Common pitfalls: treating an OpenAPI spec as after the fact documentation instead of the enforced contract (it drifts silently, fix with contract tests running on every deploy); a style guide that lives in a wiki nobody reads (version it as code, link it from linter error messages); adding dozens of linter rules on day one (teams disable a noisy linter, ship five high value rules, add incrementally); adopting GraphQL because it's fashionable rather than because you can name a concrete over/under fetching or graph traversal pain it solves; choosing gRPC for a public facing API (it needs HTTP/2 and proto tooling and has weak browser support, fine internally, wrong externally unless paired with a transcoding proxy); shipping without a deprecation policy (every future removal becomes a fire drill); and webhooks without signature verification (an unauthenticated attack surface).

Prove it: Produce a one page API design guideline document for a hypothetical org (naming, errors, pagination, versioning, auth defaults) anchored to an OpenAPI spec excerpt showing at least one endpoint with request/response schema and error responses. Then write a short decision memo choosing REST vs. GraphQL vs. gRPC for two concrete scenarios with explicit tradeoff reasoning (client diversity, latency budget, team tooling, operational maturity).

Glossary.

Accept header, Request header listing media types the client can handle, in preference order via q factors; drives content negotiation.

API key, A long lived opaque credential for machine clients; requires rotation and revocation infrastructure since it can't expire quickly like a user access token.

API versioning, Any strategy (URI, header/media type, or none/additive only) for evolving an API while protecting existing clients from breaking changes.

Authentication, Verifying who the caller is. Failure becomes 401.

Authorization, Verifying what an authenticated caller is allowed to do. Failure becomes 403.

Backward compatibility, The property that existing clients keep working unmodified after a change; additive changes are typically backward compatible, removals/renames typically are not.

Base URL (base URI), The common scheme+host+path prefix shared by all endpoints, e.g.

Bearer token, A credential passed as; whoever holds it can use it, so it must travel only over HTTPS.

BOLA (Broken Object Level Authorization), The vulnerability where an authenticated caller accesses another user's objects by manipulating IDs; one of the most common REST security bugs. Prevented by checking ownership, not just scope.

Breaking change, Any change that causes an existing, correctly written client to fail: removing/renaming a field, changing a type, altering status code meaning, removing an endpoint.

Bulk operation, A single request that creates/updates/deletes multiple resources; raises the question of atomic vs. partial success reporting.

Cache Control, Response (and request) header governing caching, private, public, immutable.

CDN, A distributed proxy network caching content near end users; governed by public/.

Client error (4xx), Status class meaning the client's request itself was the problem; retrying identically won't help.

Collection resource, A plural named resource representing a list of items; GET lists, POST creates a new member.

Conditional request, A request carrying a precondition header (, ) so the server only acts if the condition holds.

Content negotiation, The mechanism by which client and server agree on a representation's format via Accept/.

Content Type header, Identifies the media type of a request or response body.

Cursor pagination (keyset pagination), Pagination via an opaque pointer to the last seen row's sort key, giving consistent performance and stability under concurrent writes; requires a unique tiebreaker.

DELETE, Removes a resource; idempotent (repeating it leaves the same end state).

Deprecation, Signaling that a feature/endpoint/version will be removed, via the Deprecation header, docs, and a sunset date.

Dedup store, Server side storage mapping idempotency keys to their outcomes; must be durable and written atomically with the guarded operation.

ETag, An opaque, quoted string identifying a specific version of a resource; doubles as a cache validator  and a concurrency guard.

Endpoint, An addressable (method, URI) combination the server handles.

Error response, A 4xx/5xx response with a body explaining what went wrong; (RFC 9457) is the standard machine readable shape.

Filtering, Narrowing a collection via query parameters matching client supplied criteria.

GET, Retrieves a representation; safe and idempotent; typically cacheable.

GraphQL, A client driven query language/runtime where clients specify exactly the data shape they need from a graph of types; solves over/under fetching at the cost of harder HTTP caching and field level auth.

gRPC, A binary, protobuf based, HTTP/2 RPC framework for typed, low latency, streaming capable internal service communication.

HATEOAS, Hypermedia As The Engine Of Application State: embedding links in responses so clients discover available transitions rather than hardcoding URLs; Richardson Maturity Model Level 3.

Header versioning, Signaling API version via a request header (custom or media type) rather than the path.

HTTP method (verb), The standardized action token (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS) declaring intended operation semantics.

Hypermedia, Content containing links/controls to related resources or actions; HTML is hypermedia natively, JSON is only if deliberately structured that way (HAL, JSON:API, Siren).

Idempotency key, A client generated unique token attached to a non idempotent request (typically POST) so the server can detect and safely replay a retry instead of re executing it.

Idempotent method, A method where repeating the same request N times has the same server state effect as once; GET, HEAD, PUT, DELETE, OPTIONS by spec; POST is not; PATCH is conditional on design.

If Match, Conditional write header: proceed only if the resource's ETag matches; else. The mechanism behind optimistic concurrency.

If None Match, Conditional GET header: return the body only if the ETag differs; else.

JSON Merge Patch (RFC 7396), A PATCH format sending a partial object; present fields overwrite, absent fields untouched, null deletes. Can't express array element ops.

JSON Patch (RFC 6902), A PATCH format sending an ordered list of explicit operations (add/remove/replace/move/copy/test) via JSON Pointer paths; more expressive, more verbose.

JWT (JSON Web Token), A signed, self contained token (RFC 7519) enabling stateless verification at the cost of hard to achieve early revocation.

Link relation, A semantic label (self, next, prev, custom) describing what a hypermedia link means, not just where it points.

Media type (MIME type), A identifier for payload format, e.g.

Media type versioning, Encoding API version in a custom Accept media type, e.g.

OAuth 2.0, A delegation framework (RFC 6749) letting a resource owner grant a third party limited, revocable access without sharing credentials; the Authorization Code flow is the canonical case.

Offset/limit pagination, Pagination via a skip count and page size; simple but degrades in performance and correctness at scale and under concurrent writes.

OpenAPI, A machine readable spec format for describing REST APIs, driving docs, SDKs, mocks, and contract tests from one source of truth.

Optimistic concurrency, Allowing concurrent reads/writes freely and rejecting a write  only if the resource changed since the client last read it, via ETag + If Match.

PATCH, Applies a partial update; format defined by the chosen media type (Merge Patch or JSON Patch); not idempotent by spec.

Path parameter, A variable URI segment identifying a specific resource ( in ).

POST, Creates a resource or triggers a non idempotent action; not safe, not idempotent.

problem+json (RFC 9457), Standardized machine readable error shape: type, title, status, detail, instance, plus extension fields like per field.

PUT, Creates or fully replaces a resource at a known URI; idempotent.

Query parameter, A key value pair after used for filtering, sorting, pagination, field selection, never for identifying a specific resource.

Rate limiting, Server enforced cap on requests per window; with on violation.

Representation, A serialized rendering of a resource in a specific media type; what actually travels over the wire.

Resource, Any named thing the API exposes and addresses via a URI; conceptual, not necessarily a database row.

Retry After, Header on 429/503 telling the client how long to wait before retrying (seconds or HTTP date).

Richardson Maturity Model, A four level (0, 3) scale of REST compliance: single endpoint/verb becomes resources becomes correct HTTP verbs/codes becomes +HATEOAS.

Safe method, A method with no server side side effects; GET, HEAD, OPTIONS; safe implies idempotent.

Schema first vs. code first, Writing the OpenAPI spec before code (deliberate design, harder discipline) vs. deriving the spec from annotated code (fast, auto synced, can be messy).

Scope, An OAuth string declaring the specific permissions a token grants; enforced on every request by the resource server.

Singleton resource, A resource with exactly one instance in context, accessed without an ID.

Sorting, Ordering a collection via a field+direction query convention, commonly a minus prefix for descending.

Statelessness, Every request self contained; no server side session between requests; the property enabling horizontal scaling.

Status code, Three digit response code; leading digit signals the class (1xx info, 2xx success, 3xx redirect, 4xx client error, 5xx server error).

Sub resource, A resource whose identity is meaningful only relative to a parent, addressed via nesting.

Swagger, The predecessor name/toolset for what is now the OpenAPI Specification.

Trailing slash, Presence/absence of a final in a path; pick one convention and 301 redirect the other.

Uniform interface, The REST constraint that all resource interaction goes through one consistent method/URI/header/media type vocabulary, decoupling clients from server internals.

URI (Uniform Resource Identifier), The stable address of a resource; nouns, not verbs.

URI versioning, Embedding the API version directly in the path; the most visible, most common strategy.

Webhook, A server initiated HTTP callback to a client registered URL when an event occurs; needs signature verification and idempotent, retry tolerant handling on the receiving end.

200 OK, Generic success with a body.

201 Created, Successful creation; must include a Location header.

204 No Content, Success with no body (typical for DELETE).

304 Not Modified, Conditional GET's precondition held; client reuses its cache; no body.

400 Bad Request, Malformed/unparseable request.

401 Unauthorized, Actually means unauthenticated; include.

403 Forbidden, Authenticated but not permitted; re authenticating won't help.

404 Not Found, No resource at this URI (or existence deliberately hidden).

409 Conflict, Request conflicts with current resource state (duplicate, invalid transition, concurrency clash).

410 Gone, Permanent, intentional removal, distinct from 404's ambiguity.

412 Precondition Failed, A supplied precondition (e.g. If Match) evaluated false; the backbone of optimistic concurrency.

422 Unprocessable Entity, Syntactically valid but semantically invalid (business rule/validation failure).

428 Precondition Required, No precondition was supplied at all, but the server requires one.

429 Too Many Requests, Rate limit exceeded; include.

503 Service Unavailable, Temporary server side inability to handle the request; include; clients should back off with jitter.


Part 5. What Rest Actually Is.

What REST Actually Is: Resources Over HTTP.
The core reframe: REST is not a set of rules about URL formatting, it is an architectural style where your domain is modeled as things (resources), each with a stable address, and you act on them using the verbs HTTP already provides.

Tier: Beginner Lesson handle: Take three RPC style routes you've written (e.g., ) and rewrite them as resources + verbs (, ). Write one sentence explaining what the "resource" is in each.

Intuition.

Imagine a public library. The library does not have a separate door for every possible thing you might want to do: no "Get Book Door," no "Return Book Door," no "Renew Book Door." Instead, the library exposes things, books, each identified by a shelf location, and a small shared vocabulary of actions: borrow, return, renew. You walk up to a book at its known location and perform an action on it. The location is stable; the actions are universal.

REST works the same way. Your API exposes resources, users, orders, invoices, products, each living at a stable address called a URI. The actions are not invented per resource; they come from the HTTP specification: GET, POST, PUT, PATCH, DELETE, and a handful of others. A client who knows the address of a resource and the universal vocabulary of HTTP verbs can immediately reason about what operations are possible, without reading bespoke documentation for each endpoint.

The alternative, the style REST is often contrasted with, is RPC style endpoint design. In RPC thinking, you invent a named operation for every action your server can take:

Each of these is a custom verb, encoded in the URL, almost always sent as a POST regardless of whether the operation reads or writes data. The server is a bag of procedures; the URL is how you name the procedure to call. This works, but it throws away everything HTTP already knows how to do, caching, idempotent retries, safe prefetching, because the client and intermediate infrastructure have no way to know whether is a safe read or a destructive write.

REST says: stop inventing verbs. Start naming things. Put the noun in the path, put the action in the method. Everything downstream, caching, error handling, client libraries, documentation tooling, gets easier when you honor that separation.

What's Actually Happening.

HTTP is already a protocol for acting on named resources.

HTTP was designed from the start around the concept of a resource. RFC 9110 (the current HTTP semantics specification) defines a resource as "any information that can be identified by a URI." A URI (Uniform Resource Identifier) is the address. The method (GET, POST, etc.) is the operation you want to perform on whatever lives at that address.

When you write and route it to a POST handler, you are working against this model. The method field says "create something" but the path says "delete something." Proxies, caches, load balancers, and monitoring tools all read the method. They cannot read your private routing convention. A is, to every piece of HTTP infrastructure between client and server, a safe, cacheable read. If a cache returns a stale response to that "read," you silently skip the deletion.

REST, as described by Roy Fielding in his 2000 dissertation, is a set of architectural constraints applied to the web's existing infrastructure. The constraints that matter most at this rung are:
Client server: the client and server are separate concerns; the client handles the user interface, the server handles data storage and logic.
Statelessness: every request carries all the information the server needs to fulfill it; the server holds no session state between requests.
Uniform interface: all interactions go through a consistent, well defined interface, specifically, the HTTP method + URI combination, plus standardized headers and status codes.

The "uniform interface" constraint is what REST buys you over RPC. Because every API uses the same set of HTTP verbs, any client that understands HTTP has a reasonable starting model for any REST API. The cognitive overhead of learning an API is concentrated in learning its resources (what things does this service expose?) rather than also learning a bespoke operation vocabulary.

The request line is the core unit.

Every HTTP request begins with a request line:

This two part structure, method plus path, is the atomic unit of REST API design. When you design a REST endpoint, you are designing a (method, path) pair and deciding what it means. The method carries the semantics of the operation. The path carries the identity of the resource.

Same path, different methods, six distinct, unambiguous operations. No custom verbs. No ambiguity about whether the operation is safe or destructive.

Resources are not database rows.

A common beginner mistake is to think "resource = table row." A resource is a conceptual thing your API exposes. It might correspond to a single database row, or to a join across five tables, or to a computed value, or to an external service's data. What matters is that it has a stable, addressable identity and a coherent representation.

Consider a resource like. The "resource" here is not a table called user orders. It is the collection of orders belonging to user 99, a meaningful domain concept that happens to require a join to construct. The path expresses a relationship: orders are nested under a specific user.

Similarly, might represent a computed aggregate with no direct database analog. It is still a resource: a named piece of information with a stable address.

RPC vs. REST: a direct comparison.

The RPC column is not wrong in the sense that it will fail to deliver bytes. It is wrong in the sense that it discards information. HTTP infrastructure cannot help you because it cannot trust the semantics of the method.

The Workflow (copy this).

Use this procedure every time you need to convert an RPC style route to REST, or design a new endpoint from scratch.

Step 1: Name the thing, not the action.

Ask: "What is the thing this operation touches?" Not "What do I want to do?" but "What noun am I operating on?"
becomes the thing is a user
becomes the thing is a collection of orders belonging to a user
becomes the thing is an order
becomes the thing is an order (cancellation is a state change on it)

Write the noun down. That noun becomes your resource name.

Step 2: Choose the collection path.

Resources live in collections. Collections are plural nouns:
users becomes
orders becomes
invoices becomes
products becomes

If the resource is nested under another resource, express that relationship:
orders belonging to a user becomes
line items belonging to an order becomes

Step 3: Decide whether you need the collection or a specific member.
Operating on the whole collection? Use the collection path:
Operating on one specific item? Add the identifier:

Step 4: Pick the HTTP method.

Match the action to the semantics of the method:

Step 5: Write the (method, path) pair and verify it reads naturally., delete the order identified by 42. Clear., get the orders belonging to user 99. Clear., create a new user. Clear.

If you find yourself wanting to put a verb in the path (e.g., ), pause. Ask whether "cancel" is a state change that can be expressed as a PATCH or PUT to the order's status field. Sometimes a sub resource action path is the right call (rung 7 covers this), but it should be a deliberate choice, not a default.

Step 6: Write one sentence per resource defining what the resource is.

This is not documentation busywork. It is a design forcing function. If you cannot write a clear one sentence definition of the thing at a given path, the resource is probably not well conceived yet.

The workflow converges on a single (method, path) pair, pausing only when a verb tempts you into the path.

Produce the Artifact.

Below is a template. Fill in the three rows with your own routes, either routes you have actually written or the example set from the lesson handle. Then add a fourth row for a route you invent yourself.

Worked example using a hypothetical e commerce API:

Notice what happened in each case:
The verb (create, get, delete) was removed from the path entirely.
The noun was placed in the path, plural, as a collection.
The specific item's identity was moved to a path parameter.
The intent moved into the HTTP method, where HTTP infrastructure can actually read it.

A slightly harder case, what about?

Cancel is a verb. The resource is still an order. Cancellation is a state change on that order. The REST translation:

You are not cancelling an order by invoking a "cancel" procedure. You are updating the order's status to. The order, at, reflects its new state. A subsequent will show. The state is in the resource; the action is in the method.

Cancellation isn't a procedure call, it's the order transitioning to a new status value.

Pitfalls.

Pitfall 1: Verbs in the path.

Mistake:

Why it hurts: The method is meaningless, everything is POST or GET regardless of semantics. Caches cannot reason about whether a response is safe to serve stale. Retry logic cannot know whether re sending will duplicate the order.

Fix: Extract the verb, keep the noun. Move the action into the HTTP method.

Pitfall 2: Singular resource names.

Mistake:

Why it hurts: REST collections are addressed uniformly. could mean "the user resource" (singleton) or "the user collection." Plural names disambiguate instantly: is always the collection, is always a member.

Fix: Use plural nouns for all collections.

Pitfall 3: Deep nesting for the sake of completeness.

Mistake:

Why it hurts: Deeply nested paths are brittle. If can only ever be accessed through that exact chain, clients must construct the full path every time. In practice, a discount has its own identity; it should be directly addressable.

Fix: Nest one or two levels where the nesting expresses a meaningful ownership relationship. Beyond that, consider promoting the sub resource to a top level collection.

Two hops of nesting expresses ownership; a fifth hop just makes the resource harder to reach.

Rung 2 covers resource modeling and nesting depth in detail.

Pitfall 4: Using POST for everything.

Mistake:

Why it hurts: POST is not safe or idempotent. Caches will not cache POST responses. Clients cannot retry POST requests without risking duplication. Monitoring tools flag POST errors differently than GET errors.

Fix: Use GET for reads. It is safe (no side effects), idempotent (same result every time), and cacheable.

Pitfall 5: Conflating the resource with the database schema.

Mistake: Designing your URIs to mirror your database tables exactly, including join tables, foreign key columns, and internal IDs that leak implementation details.

Why it hurts: Your API becomes coupled to your schema. Changing the database requires changing the API contract. Clients see internal artifacts (e.g., user order mapping id) that mean nothing to them.

Fix: Design resources around domain concepts, not storage artifacts. The API is a product; the database is an implementation detail. A response should look like a coherent list of orders, not a raw join result.

Pitfall 6: Treating REST as a strict rule set.

Mistake: Refusing to use a sub resource action path (like ) because "verbs in the path are banned."

Why it hurts: Some operations are genuinely action oriented and don't map cleanly to CRUD. Forcing them into a resource model can make the API less intuitive, not more.

Fix: Understand the principle, prefer nouns, use HTTP methods semantically, and apply judgment. When a state change can be expressed as a PATCH to a field, do that. When an operation is a complex, non idempotent action with no clean resource analog (e.g., ), a sub resource action path is an accepted convention. Know the rule before you break it. Rung 7 covers this territory directly.

Terms Used.

Resource
Any named piece of information your API exposes, identified by a URI. Examples: a user, a collection of orders, a generated report. Not the same as a database table, though the two often correspond.

URI (Uniform Resource Identifier)
The stable address of a resource. In HTTP APIs this is typically the path component of a URL. The full URL includes the scheme and host.

HTTP Method (verb)
The operation you want to perform on the resource at a given URI. The primary methods are GET (read), POST (create), PUT (replace), PATCH (partial update), and DELETE (remove). The method is separate from the path; together they form the complete request semantics.

Request line
The opening line of an HTTP request, containing the method and the path. In REST API design, every endpoint is fundamentally a (method, path) pair.

REST (Representational State Transfer)
An architectural style for distributed hypermedia systems, described by Roy Fielding in 2000. In practice, "REST API" refers to an HTTP API that honors the uniform interface constraint: resources identified by URIs, manipulated through a standardized set of HTTP methods, returning representations of those resources.

RPC (Remote Procedure Call)
An architectural style where the client invokes named procedures on the server. In the context of HTTP APIs, "RPC style" usually means encoding operation names in the URL  rather than using HTTP methods semantically.

Collection
A resource that represents a group of similar items. Addressed with a plural noun path. Individual members of the collection are addressed by appending an identifier.

Path parameter
A variable segment in a URI path, conventionally written with curly braces. At runtime, is replaced with the actual identifier of the resource being addressed, e.g.

Safe (HTTP method property)
A method is safe if it does not modify server state. GET and HEAD are safe. Safe methods can be freely retried, prefetched, or cached without risk of unintended side effects.

Idempotent (HTTP method property)
A method is idempotent if calling it multiple times with the same input produces the same server state as calling it once. GET, PUT, DELETE, and HEAD are idempotent. POST is not. Idempotent methods can be safely retried on network failure.

Uniform interface
One of Fielding's REST constraints. It means all interactions use the same small, fixed vocabulary, HTTP methods, rather than a bespoke per service operation vocabulary. This is what makes REST APIs generically understandable to any HTTP client.

Going Deeper.

Immediate practice. Before moving to rung 2, pull up any project you have worked on and find five endpoints. Classify each one: is it RPC style or resource oriented? If it is RPC style, convert it using the workflow above. The conversion exercise will surface exactly where the resource model is unclear, that tension is the signal; it means the design needs thought, not that REST is wrong.

Roy Fielding's dissertation. Chapter 5 of Fielding's dissertation ("Representational State Transfer") is the original source. It is academic but readable, and the constraints it describes are the actual definition of REST, not any particular framework or URL convention. Reading the original prevents cargo culting.

RFC 9110. The current HTTP semantics specification. Sections on request methods (GET, POST, PUT, DELETE, etc.) define their semantics precisely, including safety and idempotency properties. When you want to know what a method actually means, this is the authoritative source. Check the IETF datatracker for the current version.

What comes next. Rung 2, URI Design and Resource Modeling, takes the resource oriented mindset installed here and turns it into a complete, defensible resource map for a real domain. You will make concrete decisions about nesting depth, when to use path parameters versus query parameters, and how to handle resources that don't fit neatly into a collection hierarchy. The single skill this rung gave you, separate the noun from the action, is the foundation everything in rung 2 stands on.


Part 6. Uri Design And Resource Modeling.

URI Design and Resource Modeling.
Predictable paths: Good URIs are guessable, a reader who knows your conventions should be able to construct any path without consulting the docs.

Tier: Beginner Lesson handle: Design the full URI map for a small domain (a blog: posts, comments, authors, tags) on one page, list every collection and item path, mark which relationships are nested vs referenced, and justify each nesting decision in a phrase.

Intuition.

Think about a public library. Every shelf, row, and slot has a unique address, Fiction / G / row 3 / slot 12, and the address tells you something about what lives there. You don't need to ask a librarian where thrillers are; the system is predictable enough that you can navigate it yourself.

REST URIs work the same way. A URI is an address for a resource. When your address system is consistent, a developer who has never read your docs can make a reasonable guess: "This API has, so it probably also has, and related comments might live under." When your address system is inconsistent, some resources are plural, some singular; some IDs are numeric, some are slugs; some actions are in the path, some are query parameters, every new endpoint requires a trip to the docs.

The goal of this lesson is to make you fluent in the conventions that produce predictable URIs, and to give you the judgment to know when nesting hierarchies help versus when they get in the way.

What's actually happening.

Resources, not actions.

A URI identifies a resource, a thing, not an operation. The operation is carried by the HTTP method (covered in L03). This distinction is what separates REST from older RPC style designs.

Bad (action in the path):

Good (resource in the path, action in the method):

The first style keeps inventing new verbs. The second style says: "Here is the resource. The HTTP method tells you what to do with it."

Collections and singletons.

Every resource type appears in two forms:
A collection, the set of all instances:
A singleton (item), one specific instance:

Collections respond to GET (list all), POST (create one). Singletons respond to GET (fetch one), PUT/PATCH (update), DELETE (remove). You will design both forms for every resource type in your API.

Hierarchy: nesting vs. referencing.

When resource B belongs to resource A, you have two choices:
Nest B under A in the path, comment is identified via its parent post.
Reference A from B's representation, comment stands alone; the post relationship is a filter.

Neither is universally correct. The judgment call is: does B have an independent identity, or does it only exist in the context of A?

Comments on a blog post are a canonical case for nesting, a comment without a post has no meaning. User profiles, on the other hand, could be either: (nested) or (standalone). If a profile can be surfaced independently, e.g. a public profile page, standalone is often cleaner.

The nesting call comes down to one question: can B stand alone?

A practical rule: nest one level deep when the child is strongly owned by the parent. Stop nesting when you reach two or three levels; beyond that, paths become unwieldy and the hierarchy starts leaking database join structure rather than domain meaning.

The identifier: numeric ID vs. slug.

A slug is a human readable identifier derived from a name: instead of. Slugs appear in the wild on content platforms (Medium, Dev.to) because they are:
Readable, tells you what you're about to see.
SEO friendly, the path appears in search results.
Stable (if you enforce uniqueness and immutability), bookmarks survive database re imports.

Numeric IDs are:
Trivially unique and stable.
Opaque, they don't reveal anything about the resource.
Fast to generate and index.

For most internal or developer facing APIs, numeric IDs are fine. For public facing content APIs where discoverability matters, slugs (or UUIDs for privacy) are worth considering. The main hazard with slugs: if you allow them to change, you break every URL that referenced the old slug.

Path vs. query parameters.

The split rule:
Path parameters identify a specific resource or collection.
Query parameters filter, sort, paginate, or project a collection.

A path parameter says "give me this exact thing." A query parameter says "give me things from this set that match these criteria."

"Give me this exact thing" is a path; "give me things matching this" is a query string.

One common mistake: putting filter criteria in the path because "it feels more RESTy." It isn't. as a collection of published posts looks clean but breaks your collection pattern, is published an ID? A filter? A category? Stick to.

Another common mistake: using query parameters to identify a singleton. is ambiguous, does this return a list with one item, or a singleton? Use.

Naming conventions.

These are broadly adopted across well designed APIs:

The hyphen vs. underscore debate is real. Underscores are sometimes misrendered in hyperlinks (rendered as a continuation of underline formatting). Hyphens are safer in paths. Query parameter names often use underscores because query strings are less likely to be hyperlinked, but pick one and be consistent.

Don't leak your database schema.

The most insidious URI mistake is designing paths that mirror your database tables. If your tables are blog post, blog post tag, and blog post comment, you might be tempted to produce:

This is wrong in three ways: it uses underscores instead of hyphens, it uses singular instead of plural, and most importantly, it exposes your internal data model. If you rename or restructure the table, the URI changes, and URIs should be stable. Design URIs around domain concepts, not storage concepts.

The workflow (copy this).

Follow these steps every time you design a URI surface.

1. List your domain nouns.
Write down every "thing" your API deals with. For a blog: Post, Comment, Author, Tag.

2. Classify each noun.
For each noun, decide: is it a first class resource (can stand alone, has its own lifecycle), or is it subordinate (only meaningful attached to a parent)?

3. Choose collection names.
Pluralize, lowercase, hyphenate. Post becomes. BlogAuthor becomes (or just if the domain is only blogs).

4. Add singleton paths.
For each collection, add the item path using or as the identifier placeholder.

5. Decide nesting for each relationship.
For every relationship between nouns, ask: "Does the child exist without the parent?" If no, nest. If yes, reference (query param or top level collection).

6. Add query parameters for list behavior.
For each collection endpoint, decide which filters, sorts, and pagination parameters it accepts. Write them out explicitly.

7. Check your work.
Does any path segment contain a verb? Remove it.
Does any path go deeper than three levels? Consider flattening.
Could a new engineer guess any path from the others? If not, find the inconsistency.

8. Document the map.
Lay every path on one page in a table: method, path, description. This is your resource map and the deliverable for this lesson.

Produce the artifact.

Below is a complete resource map for a blog API. Fill this pattern in for your own domain. The justification column is the design work, force yourself to write it.

Blog API, Resource Map.

Authors.

Nesting decision: Authors are top level. A post references an author, but authors exist independently, an author can exist before writing any posts.

Posts.

Nesting decision: Posts are top level. They belong to an author, but the author relationship is a filter, not a hierarchical address. A post's identity does not require knowing its author's ID.

Comments.

Nesting decision: Comments are nested under posts. A comment has no meaning without its post, you would never browse "all comments globally" as a first class operation, and a comment's lifecycle is entirely owned by its post. One level of nesting is acceptable here; two is the practical limit.

Tags.

Nesting decision: Tags are top level. They are shared across posts, many posts can carry the same tag, so a tag is not owned by any single post. The relationship between posts and tags is a many to many; neither owns the other.

Slug choice: Tags use slugs  rather than numeric IDs because tag identities are inherently human readable, and clients typically want to construct tag URLs from the tag name without an extra lookup.

Post Tag relationship.

Design note: The relationship itself (post has tag) is a sub resource of the post. PUT here is idempotent, applying the same tag twice is a no op. This is a common pattern for many to many association management without a dedicated join resource endpoint.

Query parameter catalog.

Collect your query parameters here so they are consistent across all list endpoints.

Pitfalls.
Nesting too deep.

Mistake:

Why it hurts: Every level of nesting forces the client to know the full ancestor chain to address any resource. The path becomes brittle, if comments move to a different context, all paths break.

Fix: Ask whether the deeply nested resource needs to be addressed independently. If so, give it a top level path and use query parameters for context. A rule of thumb: stop nesting at two levels.

Every extra level forces the client to know the whole ancestor chain just to build a URL.
Verbs in the path.

Mistake,

Why it hurts: You are re inventing HTTP methods. is a custom action that HTTP has no way to describe semantically, proxies, caches, and clients can't reason about it.

Fix: Model the action as a state change on a resource. publish is a state transition: with body. search is a filter. login is session creation: or. If you genuinely have an action that resists resource modeling, prefer POST to a noun endpoint over inventing a verb.
Inconsistent pluralization.

Mistake, some plural, some singular, mixed.

Why it hurts: The client has to memorize which resources are plural and which are singular. There's no guessing rule.

Fix: Always plural for collections, no exceptions. Enforce this in a linter or API review checklist.
Leaking the database.

Mistake,

Why it hurts: You've coupled your API contract to your storage schema. A future refactor (renaming a table, splitting it, migrating to a different store) becomes a breaking API change.

Fix: Name resources after domain concepts, not storage artifacts. The URI surface is a public contract; the storage layer is an implementation detail.
Mutable slugs.

Mistake: Using the post title as a slug and allowing titles to change, then the user renames the post and it becomes.

Why it hurts: Every external link to the old slug breaks. Search engine indexing is lost. Bookmarks fail.

Fix: Either use immutable IDs (numeric or UUID), or use slugs that are set once at creation and never change. If you must allow slug changes, issue a redirect from old slug to new.
Filtering via path instead of query.

Mistake, treating filter states as path segments.

Why it hurts: published looks like an ID. You've invented a parallel naming space that conflicts with numeric IDs. What if a post ID is published? What if you add more states?

Fix: Filter via query parameters. Path segments identify resources; query parameters filter them.
No consistency across teams.

Mistake: One team uses, another uses, another uses.

Why it hurts: Clients integrating multiple endpoints have to handle three different naming styles. Onboarding is slower and error prone.

Fix: Document naming conventions in a shared API style guide before any endpoints ship. Enforce them with linting (covered in L10). Make the first endpoint you write the template for all others.

Terms used.

Resource, A named concept in your domain that can be addressed via a URI. Resources are nouns: posts, users, comments, tags. Not verbs, not actions.

Collection, The set of all instances of a resource type. Addressed as a plural noun. Responds to GET (list) and POST (create).

Singleton, One specific instance of a resource. Addressed by appending an identifier. Responds to GET, PUT, PATCH, DELETE.

Nesting, Expressing a parent child relationship by placing the child's path segment under the parent's.

Sub resource, A resource whose address is nested under another resource. Comments are a sub resource of posts in.

Path parameter, A variable segment in a URI path that identifies a specific resource: the in. Written as or in route templates.

Query parameter, A key value pair in the query string used to filter, sort, or paginate.

Slug, A human readable, URL safe string used as an identifier, typically derived from a name: instead of.

UUID, Universally Unique Identifier. A 128 bit random identifier, commonly used when you want opaque, non sequential IDs that don't reveal record counts or creation order.

Resource map, A complete table of every URI in an API surface: method, path, description. The deliverable of this lesson and the starting artifact for API design.

Many to many, A relationship where each instance of A can relate to multiple instances of B and vice versa. Posts and tags are many to many. Managed via a join sub resource or query parameter.

Going deeper.

The next natural question after "what path?" is "what method, and what does the response look like?" That is L03: HTTP Methods and Status Codes: Honoring the Contract, which formalizes the semantics of GET, POST, PUT, PATCH, DELETE, and the idempotency guarantees clients and caches rely on. Once your URI map is solid, the method layer is where you specify what each address actually does.

Before moving on, study one real API's URI design:
GitHub REST API (api.github.com), well documented, consistent plural nouns, clean nesting. Note how they stop at two or three levels even for deeply relational resources.
Stripe API, financial domain, strong consistency, useful examples of when to flatten vs nest (charges are top level even though they relate to customers).
Twilio, look at how they handle sub resources for things like calls and recordings.

For each: draw the resource map. Name every collection and item path. Mark every nested relationship and ask yourself whether you agree with the nesting decision.

The test for this rung: given a new domain (an e commerce store: products, orders, line items, customers, reviews), produce a complete resource map without looking anything up. If you can do that with confidence, you are ready for L03.


Part 7. Methods Status Codes Semantics.

HTTP Methods and Status Codes: Honoring the Contract.
The contract you can't break: HTTP methods and status codes are load bearing promises, clients, proxies, and caches all bet their correctness on them.

Tier: Novice Lesson handle: Build a status code + method decision table for one resource's full lifecycle (create, read, update, replace, delete, plus three failure cases like 'not found', 'validation failed', 'duplicate'). Mark each method safe/idempotent/neither and state why.

Intuition.

Imagine you're a courier company and you've issued every driver a laminated card with five instructions on it: Look, Create, Replace, Update, Delete. Those five words are HTTP methods. The card also says what each instruction guarantees: Look never changes anything at the warehouse, so dispatchers can send two drivers to Look at the same shelf and neither trip causes a problem. Replace can be sent twice by accident and the shelf ends up in exactly the same state either way. Update is different, sending it twice might apply the same delta twice, which could corrupt the shelf.

Now imagine a second card: the status report. Every driver returns one. "200, found it and here it is." "201, created a new bin, here's its address." "404, that bin number doesn't exist." "409, someone else already took that slot." The warehouse manager, the dispatcher, and the automated retry system all read this card and decide what to do next. If a driver lies on the card, writes "200 OK" when the shelf was actually empty, the retry system concludes everything is fine and stops trying. The error is silent.

That laminated card is the HTTP specification. Every piece of infrastructure between your client and your server, load balancers, reverse proxies, CDN edge nodes, service meshes, SDK retry logic, has memorized those cards and acts on them. When your API honors the contract, all of that infrastructure works for you. When you break it, returning 200 for an error, using POST where PUT belongs, or ignoring idempotency, the infrastructure silently works against you.

What's Actually Happening.

The Five Core Methods and What They Promise.

HTTP defines a small vocabulary of methods (sometimes called "verbs"), each with a precise behavioral contract defined in RFC 9110 (the current HTTP semantics specification). You don't need to memorize the RFC, but you do need to internalize two key properties each method either has or lacks.

Safe: A method is safe if it is defined to not change the state of the server. Clients and intermediaries are allowed to initiate a safe method on behalf of the user without asking for confirmation. Browsers prefetch safe requests. Google's crawler follows safe links without user consent. If you make a GET endpoint that has side effects, you've opted in to all of that.

Idempotent: A method is idempotent if making the same request N times has the same effect as making it once. This is what retry logic depends on. A network timeout is ambiguous, the server might have received the request or it might not. If the method is idempotent, the client can safely resend without fear of double processing. Note that safe implies idempotent (if nothing changes, repeating changes nothing), but idempotent does not imply safe.

Here is the complete picture for the five methods you'll use constantly:

PATCH can be designed to be idempotent (e.g., "set field X to value Y") but is not guaranteed to be idempotent by specification. A PATCH that says "increment count by 1" is not idempotent. Because the spec makes no guarantee, clients and retry logic cannot assume idempotency.

Why Safe Matters Beyond Ethics.

When a browser encounters a link, it may speculatively prefetch it. When a CDN sees a GET, it may cache the response and serve it to the next thousand clients without ever hitting your server. When a developer pastes a URL into Slack, Slack's link preview bot fetches it.

If your GET endpoint has a side effect, say, all of those automated systems are triggering your side effect. You've broken the safety contract. The fix is: side effects belong on POST, PUT, PATCH, or DELETE. If marking an email read is a meaningful state change, it belongs on or with.

Why Idempotent Matters for Retries.

Consider an order creation endpoint. The client sends with a $500 charge. The network times out. The client doesn't know if the order was created. What happens next?
If the endpoint is not idempotent (which POST is not), retrying creates a second $500 order. The customer is charged twice.
This is why payment systems, at minimum, layer an idempotency key mechanism on top of POST (covered in rung 7). For now, the lesson is: the non idempotent nature of POST is not a bug, it's the correct behavior for creation, but it means you need a strategy for handling retries.

For PUT, the calculation is different. with a full order body: if it arrives twice, the second write simply overwrites the first with the same data. The result is the same. Retry logic can safely resend.

POST retries can double charge; PUT retries overwrite the same data and land on the same state either way.

Choosing the Right Method.

A heuristic: ask what the HTTP method says about your operation.
Fetching data? GET.
Creating a new resource where the server assigns the ID? POST to the collection. The response should include a Location header pointing to the newly created resource.
Creating or replacing a resource where the client knows or controls the ID? PUT to the specific resource.
Replacing an entire resource in full? PUT. You send every field; fields you omit get erased or set to defaults.
Changing one or a few fields without touching the rest? PATCH.
Removing a resource? DELETE.

The most common mistake is using POST for everything because "it's the one that sends a body." That discards the entire behavioral contract the spec provides. If an operation is idempotent and you use POST, you've told every retry system in the world it's unsafe to retry, even though it actually is. Use the right method.

The method falls out of two questions: read or write, and if write, whose ID is it and how much of the resource changes.

Status Codes: Speaking the Protocol's Language.

Status codes are three digit integers grouped by their leading digit:
1xx, Informational (rarely seen in REST APIs; is the only common one)
2xx, Success
3xx, Redirection
4xx, Client error (the client sent something wrong)
5xx, Server error (the server failed to fulfill a valid request)

The grouping matters independently of the specific code. A client that doesn't recognize can still treat it as a 4xx and know the request was bad. This is called the "generic code" fallback and you should design around it: never invent a code in the wrong family.

The 2xx Family: Success Isn't One Thing.

200 OK, The generic success. Used when you're returning a body with the result. GET responses, successful PATCH responses, and successful PUT responses all use 200.

201 Created, A new resource was created. Use this on POST (and sometimes PUT) when creation occurred. You must include a Location header pointing to the new resource's URL. Many clients and frameworks rely on Location to know where the new thing lives.

204 No Content, Success, but there is no body to return. Use this for DELETE (you deleted it, there's nothing to send back) and sometimes for PUT/PATCH when the client already has all the information it needs. Do not return a body with 204, the spec forbids it and some clients will error.

202 Accepted, The request was received and will be processed asynchronously. Used for long running operations. The response body or a Location header should point to a status resource the client can poll.

Four success codes, one question each: is it async, did you create something, and is there a body to send back.

The 4xx Family: Client Errors, Precisely Named.

This is where most of the nuance lives, because most bugs in REST APIs involve using the wrong 4xx code.

400 Bad Request, The request is malformed: missing required field, wrong type, unparseable JSON. This is the generic "you sent something broken" code. Use it when you can't even begin to interpret the request.

401 Unauthorized, Despite the name, this means unauthenticated. The client has not provided credentials, or the credentials are invalid/expired. The implication is: please authenticate and try again. The response should include a header telling the client how to authenticate.

403 Forbidden, The client is authenticated but is not allowed to perform this action. The distinction from 401 is crucial: 401 says "I don't know who you are," 403 says "I know exactly who you are and you're not allowed." Retrying with better credentials won't help (unless the user's permissions change). This is an authorization failure, not an authentication failure.

404 Not Found, The resource does not exist at this URI. Importantly, this says nothing about why, the resource might have never existed, might have been deleted, or might exist but you're choosing to hide it (for security reasons, hiding a 403 as a 404 is sometimes correct). Use this for path parameters that don't match any record.

405 Method Not Allowed, The resource exists but doesn't support this HTTP method. For example, (you can delete an individual order, but not the whole collection). The response must include an Allow header listing the methods that are permitted.

409 Conflict, The request conflicts with the current state of the resource. Classic uses: trying to create a resource that already exists (duplicate), trying to transition a state machine to an invalid state (canceling an already delivered order), or optimistic concurrency conflicts. The body should explain what the conflict is.

410 Gone, Like 404 but permanent and definitive. Use this if you know the resource existed and was intentionally deleted and will never return. Useful for clients and search engines to stop indexing the URL.

415 Unsupported Media Type, The client sent a Content Type the server doesn't support. For example, sending XML to an endpoint that only accepts JSON.

422 Unprocessable Entity (or Unprocessable Content in newer HTTP specs), The request is syntactically valid (parseable JSON, correct Content Type) but semantically invalid. A business rule or validation constraint failed: the end date is before the start date, the quantity is negative, the email doesn't match the regex. This is the "your JSON parsed fine, but the data inside it is wrong" code. 400 vs 422 is a judgment call: the most important thing is consistency within your API.

429 Too Many Requests, Rate limited. Include a header (either a delay in seconds or an HTTP date) so the client knows when to try again.

The 5xx Family: Server Errors.

500 Internal Server Error, Something unexpected went wrong on the server. The client did nothing wrong; this is your fault. Use as a catch all for unhandled exceptions. The response body should not leak stack traces or internal paths.

502 Bad Gateway / 503 Service Unavailable / 504 Gateway Timeout, These typically come from infrastructure (load balancers, proxies) rather than your application code. They signal that your upstream is down or overloaded. Clients should treat these as retriable.

The Capital Sin: 200 With an Error Body.

This pattern is everywhere and it is always wrong. The entire retry/caching/monitoring ecosystem reads the status code, not your body. Datadog will mark this request as successful. Your load balancer health check will pass. Your CDN may cache the "error." The client's SDK retry logic will not retry it. GraphQL uses this pattern for historical reasons and pays for it with extra complexity everywhere. REST has no such excuse.

Rule: If something went wrong, the status code must be 4xx or 5xx. No exceptions.

The Location Header on Creation.

When you create a resource via POST, the response must include a Location header pointing to the canonical URL of the new resource. This is not optional, it's the mechanism by which the client discovers where the new thing lives.

Some APIs skip this and put the URL in the body. That works in practice but breaks convention: HTTP aware tools (like curl's flag) know how to follow Location headers. Some clients parse them automatically. Including both (Location header plus URL in the body) is perfectly fine and generous.

The Workflow (Copy This).

Use this procedure whenever you're designing an endpoint or reviewing one:
Name the operation in plain English. "The client wants to change the shipping address on an existing order." Don't reach for a method yet.
Identify the resource. What noun is being acted on?. Is it the resource itself or a sub resource? In this case, the shipping address is a field on the order, so the resource is still.
Ask: does this operation read or write? Read becomes GET (or HEAD). Write becomes proceed to step 4.
Ask: does this operation replace the whole resource or just part of it? Replace entirely becomes PUT. Change some fields becomes PATCH. Create new becomes POST. Remove becomes DELETE.
Ask: is this operation idempotent in practice? If it's PUT or DELETE, yes. If it's PATCH, think carefully: is your patch instruction "set field to value" (idempotent) or "apply a delta" (not idempotent)? If you need PATCH to be safe to retry, design the instruction to be absolute, not relative.
Choose the success status code. Did you create something new? 201 + Location. Is there something meaningful to return? 200. Is there nothing to return? 204.
Enumerate failure modes and assign codes. For each thing that can go wrong: is it the client's fault or the server's? Client becomes 4xx. Which 4xx captures it most precisely? Write these down.
Check: does any error case return a 200? If yes, fix it.
Check: does your choice of method match the safety/idempotency contract? If you marked something idempotent but used POST, reconsider.

Produce the Artifact.

Here is a decision table for a becomes resource lifecycle. Fill in a table like this for every resource you design.

Failure cases, same resource:

Fill this in for your own resource now. Pick any domain you're working in, users, products, invoices, bookings, and produce both tables from scratch. The artifact is your decision tables, annotated with your reasoning for each status code choice.

Pitfalls.

Pitfall 1: Using POST for Everything.

Mistake: Every endpoint is, regardless of whether it reads, replaces, or deletes.

Why it hurts: Clients can't safely retry. Caches can't cache. The operation's semantics are opaque. You've thrown away the entire protocol contract.

Fix: Ask "what is the closest HTTP verb?" for every operation. Most "actions" map to a state change on a resource, which maps to PUT or PATCH. If it genuinely doesn't map to a resource (e.g., "send invoice"), use POST to a noun: or.

Pitfall 2: Returning 200 for Errors.

Mistake: with HTTP 200.

Why it hurts: Every system that reads status codes, monitoring, load balancers, CDNs, SDK retry logic, APM tools, sees a success. Your error is invisible.

Fix: The status code is the machine readable signal. Use 4xx/5xx for errors, always. Put the human readable detail in the body.

Pitfall 3: Confusing 401 and 403.

Mistake: Returning 403 when the user isn't logged in, or 401 when the user is logged in but lacks permission.

Why it hurts: Clients and security tools use these to decide next steps. A 401 means "go get credentials." A 403 means "these credentials are insufficient for this action." Mixing them breaks auth flows.

Fix: Ask "does the server know who this user is?" No credentials or invalid credentials becomes 401. Valid credentials, insufficient permissions becomes 403.

Pitfall 4: DELETE Returns 404 After the First Call.

Mistake: succeeds the first time, returns 204. On a retry (network glitch), the server returns 404 because the order is now gone.

Why it hurts: DELETE is idempotent, meaning the effect of repeating it should be the same. If a client retries and gets 404, it may treat that as an error when it shouldn't, the desired end state (order deleted) was achieved.

Fix: There are two defensible positions: return 204 for all deletes of a resource that did exist (treating "already deleted" as success), or return 404 only if the resource never existed. Many teams choose the former for simplicity. Be consistent and document your choice.

Pitfall 5: Omitting the Location Header on 201.

Mistake: Returning 201 with the new resource in the body but no Location header.

Why it hurts: The client has to parse your body to discover the canonical URL, and that parsing logic is now coupling the client to your body shape. HTTP gives you a standard mechanism, use it.

Fix: Always include when returning 201. Include the new resource in the body too, that's not redundant, it saves a round trip.

Pitfall 6: Treating PUT as a Patch.

Mistake: with a partial body (only the fields you want to change), expecting the other fields to be preserved.

Why it hurts: PUT semantically replaces the entire resource. If your server code merges rather than replaces, you've made PUT behave like PATCH, which confuses clients who read the spec. A client that sends a full PUT to reset a resource will find its "reset" gets merged instead.

Fix: PUT should accept and require a complete representation. If the client omits a field, that field should be erased or set to its default. For partial updates, use PATCH. If you want the convenience of partial updates via PUT, document the deviation prominently, but consider just using PATCH.

Pitfall 7: Using 422 for Authentication/Authorization Failures.

Mistake: Returning 422 with "invalid token" or "permission denied."

Why it hurts: 422 means the data is semantically invalid, the business logic rejected the payload. Auth failures are a different category entirely (401/403).

Fix: Reserve 422 for data validation failures. Auth failures always get 401 or 403.

Pitfall 8: Leaking Internal Errors in 500 Bodies.

Mistake: Returning stack traces, database error messages, or file paths in 500 responses.

Why it hurts: This is an information disclosure vulnerability. Attackers use stack traces to fingerprint your stack and find exploit paths.

Fix: Log the full error internally (with a correlation ID). Return a sanitized body. The trace ID lets support correlate the incident without exposing internals.

Terms Used.

Safe method, An HTTP method that is defined to have no observable side effects on the server. The client (and intermediaries) may initiate it without user action. GET and HEAD are safe.

Idempotent method, An HTTP method where making the same request multiple times has the same effect as making it once. PUT, DELETE, GET, and HEAD are idempotent. POST is not. PATCH is not guaranteed to be.

201 Created, HTTP status code indicating a new resource was successfully created. Must be accompanied by a Location header.

204 No Content, HTTP status code indicating success with no response body. Used for DELETE and sometimes PUT/PATCH.

400 Bad Request, Client sent a malformed or unparseable request.

401 Unauthorized, The client is not authenticated. Despite the name, this is an authentication failure.

403 Forbidden, The client is authenticated but lacks permission. An authorization failure.

404 Not Found, No resource exists at the requested URI.

409 Conflict, The request conflicts with the current state of the resource (duplicate, invalid state transition).

422 Unprocessable Entity, The request is syntactically valid but semantically invalid (business rule or validation failure).

Location header, An HTTP response header that provides the URL of a newly created or redirected resource. Required with 201.

WWW Authenticate header, An HTTP response header accompanying a 401 that tells the client what authentication scheme is required.

RFC 9110, The current HTTP semantics specification (published 2022), which defines method properties and status code meanings.

Generic code fallback, The behavior of an HTTP client that encounters an unrecognized status code: treat it as the generic code for its class (e.g., treat 418 as a 400).

Going Deeper.

RFC 9110 (HTTP Semantics) is surprisingly readable for a standards document, skim sections 9 (methods) and 15 (status codes) to see the authoritative definitions.

PATCH semantics open up into a design question: what format do you use to describe a partial update? JSON Merge Patch (RFC 7396) is simple but can't express "delete this field." JSON Patch (RFC 6902) is precise but verbose. Rung 7 covers this in detail alongside idempotency keys for non idempotent POST operations.

Representations and Content Negotiation (rung 4) is the natural next step: now that you know which method and code to use, rung 4 covers what goes in the body and how clients negotiate the format they want. The same principle applies, respect the HTTP contract for Accept and Content Type headers, and you get format negotiation for free.


Part 8. Representations And Content Negotiation.

Representations and Content Negotiation.
The bytes on the wire are not the resource: A resource is an abstract thing; what clients receive is one possible representation of it, chosen through negotiation.

Tier: Novice Lesson handle: Write the canonical JSON representation for one resource and document its rules: naming convention, date format, how absent vs null is handled, and whether you wrap in an envelope. Then show the same resource negotiated to a second format (or explain why you only offer JSON).

Intuition.

Imagine a museum artifact, say, a Roman coin from 44 BC. The coin itself is the resource. But that coin can be represented in many ways: a high resolution photograph, a pencil rubbing, a curator's written description, a 3D scan file, an entry in a database spreadsheet. None of those representations is the coin. Each is a different rendering of the same underlying thing, chosen because it suits a particular audience or purpose.

REST works the same way. When a client requests, the server does not hand the client a coin, it hands the client a representation of the coin resource. Usually that's a JSON document. But the same resource could also be represented as XML for a legacy integration partner, as CSV for a data analyst piping to a spreadsheet, or as an HTML page for a browser. The resource is stable; its representations can vary.

Content negotiation is the handshake that decides which representation to send. The client announces what it can handle, the server picks the best match from what it has, and the response tells the client exactly what it got. Most of the time this handshake is invisible because everyone defaults to JSON, but understanding the mechanism gives you the vocabulary to add new formats later without breaking existing clients, and it explains a cluster of HTTP headers you will encounter in every real API.

The second half of this lesson is about designing the JSON representation itself. A JSON body is not just a dump of your database columns, it is a public contract that clients will write code against. Field names, date formats, how you signal "this field doesn't exist" versus "this field exists but has no value," whether you wrap your body in an envelope, these choices calcify quickly. Getting them right early prevents a thousand small inconsistencies from spreading across your API surface.

What's Actually Happening.

Resources vs. Representations.

In REST, a resource is anything worth naming with a URI. A resource is conceptual, it exists whether or not it has been serialized. A representation is a sequence of bytes, plus metadata describing how to interpret those bytes. The metadata is carried in HTTP headers; the bytes are the response body.

When you, the server:
Identifies the resource (order 1042).
Determines the best representation to send, given what the client asked for.
Serializes the resource into that representation.
Sends the bytes with headers that describe the representation.

The key insight is that step 2 and step 3 are separate from the resource itself. The resource has a stable identity (its URI). Its representation is ephemeral, context dependent, and can change without changing the resource.

The resource stays fixed at step 1; everything after it is negotiable.

The Content Type Header.

Every response that has a body carries a header. It tells the client how to parse the bytes it just received.

The value is a media type (formerly called a MIME type). The structure is, optionally followed by parameters. Common media types in REST APIs:

The vnd. prefix signals a vendor media type, a format registered by or for a specific organization or standard. If your API evolves its JSON shape in a breaking way, you can publish a new vendor type (e.g., ) rather than changing the path.

The Accept Header.

When a client sends a request, it can advertise which representations it is willing to accept using the Accept header:

Breaking this down, most preferred, implicit quality factor of 1.0, acceptable, but less preferred (quality 0.8), will accept anything else as a last resort

The q parameter is a quality factor from 0 to 1 (default 1). The server reads the client's preference list and picks the best format it can produce. This process is content negotiation.

If the server cannot produce any format the client listed, it should return with a body describing what it can produce. In practice, most APIs only offer JSON and most clients only ask for JSON, so the negotiation is implicit, defaulting to on both sides. But if you ever add a second format, you have the machinery ready.

The Content Type Request Header.

When the client sends a body (POST, PUT, PATCH), it must tell the server what format the body is in, using the request's own header:

If the server does not support the format the client sent, it returns.

The Accept Language and Accept Encoding Headers.

Two cousins of Accept are worth knowing, preferred natural language for human readable strings, acceptable compression schemes for the body

is the most practically important of these because gzip compression typically reduces JSON bodies by 70, 80%, which matters at scale. Most HTTP clients and servers negotiate compression automatically, but it is still content negotiation.

The Vary Header.

When a server uses content negotiation, cached responses must be keyed not just on the URL but also on the headers used to negotiate. The Vary header tells caches which request headers were consulted:

This prevents a cache from returning a JSON response to a client that asked for XML. L06 covers caching in depth; the key takeaway here is: if your server does content negotiation, set Vary correctly.

The negotiation is invisible to most clients only because everyone defaults to JSON.

Designing the JSON Representation.

Now we turn to the body itself. Even if you only ever serve JSON (which is fine for most APIs), you still have many design decisions to make. These decisions form an implicit contract. Make them consciously and document them; consistency within an API matters more than any particular choice.

Field Naming Conventions.

Pick one and apply it everywhere. The three main options:

camelCase, idiomatic JavaScript, maps directly to object properties in the browser. Most common in REST APIs consumed by web or mobile clients.

snake case, idiomatic Python and Ruby. Common in APIs from companies with Python or Rails backends that expose columns directly.

PascalCase, rare in REST, more common in SOAP/XML heritage APIs and some.NET ecosystems.

The choice matters less than the consistency. A field named order id in one endpoint and orderId in another is a genuine tax on every client developer who reads your docs. Pick one, write it into your API style guide (L10 returns to this), and lint for it.

Dates and Times: ISO 8601 / RFC 3339.

Always use ISO 8601 / RFC 3339 strings for dates and timestamps. Never use Unix epoch integers, and never use locale specific formats like.

Rules:
Timestamps include date, time, and a timezone offset or Z (UTC). A timestamp without timezone information is ambiguous and will cause bugs when servers cross DST boundaries.
Date only values (birthdays, invoice dates with no relevant time component) use without a time part.
Duration values use ISO 8601 duration strings: P30D (30 days), PT1H30M (1 hour 30 minutes).

RFC 3339 is a strict profile of ISO 8601 commonly used in HTTP. They are compatible for all practical API purposes. The critical properties: strings are sortable lexicographically, parseable by every modern language's standard library without a third party library, and unambiguous across timezones.

Numbers: The Money and Big Integer Traps.

JSON's number type is IEEE 754 double precision floating point. That gives you 53 bits of integer precision, which covers integers up to 2 53 (about 9 quadrillion). This is fine for most IDs and counts, but it creates two notorious traps:

Money: Never represent monetary amounts as floating point JSON numbers. is not in IEEE 754. Represent money as either:
An integer in the smallest currency unit (cents for USD):
A string if the receiving environment may not have a decimal type:

Document your convention and pick one across the API.

Large integers (IDs from 64 bit databases): Twitter's original API sent tweet IDs as JSON numbers. JavaScript clients silently truncated IDs larger than 2 53, causing clients to request the wrong tweets. Twitter had to add a parallel id str field. If your database issues 64 bit integer IDs, send them as strings in JSON. Alternatively, use UUIDs or other string identifiers from the start.

Nulls vs. Omitted Fields.

Two different things can be true:
A field has been set to the explicit value "nothing", the user cleared it out.
A field is not applicable or was never set, it doesn't belong in this context.

JSON gives you two tools: null (explicit nothing) and field omission (not present). Use them to mean different things:

The problem with inconsistent treatment: if your clients write they are relying on both null and absence being falsy. That works in JavaScript but produces silent bugs in strictly typed languages like TypeScript, Swift, or Go where a missing key versus an explicit null are structurally different.

Pick a policy and document it:
Nullable policy: Include all fields always; use null for absent values. Simpler for clients to type because the shape is always the same.
Omission policy: Omit fields that are not applicable. Smaller payloads but clients must handle optional fields.
Hybrid: Include required fields always; omit optional fields when not applicable and use null when explicitly cleared.

Whatever you choose, document it in your API reference so client developers do not have to reverse engineer it from examples.

Same "falsy" surface in JavaScript, but structurally different in Go, Swift, or strict TypeScript.

Envelopes vs. Raw Bodies.

Should you wrap your response in a container object?

Raw body, the resource directly:

Enveloped body, wrapped in a container:

Arguments for envelopes:
A consistent place to put metadata (request IDs, timing, deprecation warnings) without putting it in headers where clients may ignore it.
Easier to add top level keys later without changing the resource shape.
Required by some standard formats like JSON:API.

Arguments against:
Every client has to unwrap data before accessing the resource.
HTTP headers (, Deprecation) already have a standard place for metadata.
Makes list responses slightly awkward (is it or?).

Many successful APIs (GitHub, Stripe) use a light envelope or no envelope for single resource responses and a consistent wrapper for lists. JSON:API and HAL are more opinionated standards that define the full envelope shape. L09 covers HAL/hypermedia; for now, pick a policy and stick to it.

Consistent List Shape.

List endpoints deserve their own shape contract. A minimal, defensible list response:

L05 goes deep on pagination strategies (offset vs. cursor). For this lesson, the key point is that the list shape should be the same across all collection endpoints. A client building a generic data layer should not have to know whether orders are in orders, data, items, or results depending on the endpoint.

The Workflow (Copy This).

When designing the representation for a new resource, walk through these steps in order:
Name the resource and its fields. List every field the representation will carry. Resist copying your database schema, the representation is a public contract, not an ORM dump.
Apply your naming convention. Pick camelCase or snake case. Apply it to every field name, including nested objects. Write it down.
Mark each field's type and constraints. For each field, write: type (string, integer, boolean, array, object), required or optional, nullable or omittable, possible values for enumerations.
Classify all date/time fields. Apply ISO 8601 / RFC 3339. Decide: timestamp (with timezone) or date only? Document it next to the field.
Audit numeric fields for money and large integer hazards. Any field representing money becomes use cents integer or decimal string. Any field that could exceed 2 53 becomes use a string.
Define your null/omit policy. Write one sentence that applies to all optional fields in the API. Put it at the top of your API docs.
Decide: envelope or raw? For single resource responses. For list responses, always wrap. Document the shape.
Write the canonical example. A real, complete JSON body, not a schema, a full example. This is the artifact clients will copy from your docs.
Decide what other formats you will support. For most teams: JSON only is correct. Write down explicitly that JSON is the only supported format and that the server will return for other Accept headers. If you want to add CSV for data export, document it as a separate endpoint or with a query param (simpler than full conneg for this case).
Document the Content Type and Accept headers your API requires and returns. Put this in the getting started section of your docs, not buried in a reference page.

Produce the Artifact.

Below is a canonical JSON representation for an Order resource, with accompanying documentation. Fill in your own domain; this is the template.

Canonical JSON Representation: Order.

Field Rules (Document These).

Naming convention: snake case for all field names, including nested objects.

IDs: All id fields are opaque strings prefixed with a resource code (ord, cus ). Never parse the prefix or assume the trailing characters are numeric. IDs may be up to 64 characters.

Monetary amounts: All money fields use the cents suffix and carry integer values in the smallest unit of the stated currency. The currency field is a 3 letter ISO 4217 code. Divide by 100 for USD/EUR/GBP display; check the ISO 4217 minor unit for other currencies before dividing.

Timestamps: All timestamps are ISO 8601 / RFC 3339 with UTC offset (Z). All timestamps are in UTC. Date only fields use without a time component.

Status enum: status is one of: pending, processing, shipped, delivered, cancelled. The set of values may grow; clients must handle unknown values gracefully (treat as opaque strings, do not error).

Null vs. omitted:
Fields that are always applicable but may have no value are present and null when empty. (notes, cancelled at, shipped at on a pending order.)
Fields that belong only to certain resource subtypes are omitted entirely when not applicable.
Clients should treat a missing field and a null field the same way unless documentation says otherwise.

Envelope: Single resource responses are returned as a raw JSON object (no wrapping). List responses are wrapped:

Content Negotiation Contract.

Why JSON only: Our clients are web and mobile applications. We have no current requirement for XML or CSV. If data export use cases emerge, we will add a endpoint returning rather than adding XML support to existing endpoints.

Negotiation Headers in Practice.

Pitfalls.

Pitfall 1: Floating Point Money.

Mistake, looks fine, breaks under arithmetic.

Why it hurts: in IEEE 754 is. At scale, rounding errors accumulate, tax calculations drift, and reconciliation fails.

Fix: with a documented currency. Let the client format for display.

Pitfall 2: Timestamps Without Timezone.

Mistake, no Z, no offset.

Why it hurts: Is that UTC? Server local time? EST? When servers migrate data centers or cross a DST boundary, timestamps become uninterpretable. Clients in different timezones render wrong times.

Fix: Always append Z for UTC or a numeric offset like. Prefer UTC (Z) for storage and API transmission; let clients convert to display timezone.

Pitfall 3: Inconsistent Field Naming.

Mistake: orderId, customer id, ShippedAt, three conventions in one object.

Why it hurts: Client developers must remember exceptions. Codegen tools produce inconsistent property names. It signals the API was not designed but assembled.

Fix: Pick one convention before writing the first endpoint. Use a linter (L10 covers this) to enforce it. If you inherit an inconsistent API, at minimum be consistent within each new resource you add.

Pitfall 4: Treating Null and Omitted Identically (Then Changing Your Mind).

Mistake: Sometimes you return, sometimes you omit notes entirely. Clients write code that handles one case and breaks on the other.

Why it hurts: In Go, a missing JSON key does not set a pointer to nil, the pointer keeps its zero value. In TypeScript with strict null checks, an optional field requires different handling than. Flip flopping between null and absent forces clients to handle both cases for every field.

Fix: Write a one sentence policy before your first endpoint. Apply it mechanically. Document it visibly.

Pitfall 5: Forgetting the Vary Header.

Mistake: Your server does content negotiation but does not set.

Why it hurts: A CDN or shared cache stores the JSON response for. The next request comes in with. The cache serves the JSON. The client gets when it expected XML, and the parse fails.

Fix: Any response whose content depends on a request header must list that header in Vary. For most REST APIs: covers both format negotiation and compression.

Pitfall 6: Enveloping Inconsistently.

Mistake: Some endpoints return, others return, others return the resource directly.

Why it hurts: Client code that processes API responses has to special case every endpoint. Generic API clients and code generators cannot handle it.

Fix: Pick one wrapper key (or none) and use it everywhere. If you use an envelope for lists, use a consistent key (data is conventional). Write down the rule.

Pitfall 7: Exposing Internal Database Column Names.

Mistake, the DBA's abbreviations become your public API.

Why it hurts: Your public contract is now coupled to your internal schema naming. If you rename the column, the API breaks. Client developers read docs that look like archeology.

Fix: Map to clean, readable field names at the serialization layer. The representation is a deliberate interface, not a schema reflection.

Pitfall 8: Not Documenting Enum Values.

Mistake: The status field can be one of several values, but the docs just say string.

Why it hurts: Clients hardcode values from examples, miss valid states, and write (wrong case) in production.

Fix: List every current valid value. Add the note: "This list may grow; handle unknown values gracefully." Clients that switch on status must have a default/fallback branch.

Terms Used.

Resource, The abstract, named thing a URI identifies. Conceptually stable; exists independent of any serialization.

Representation, A specific serialization of a resource's state, composed of bytes and a media type. What actually travels over the wire.

Media type (MIME type), A string identifying a data format. Examples. Registered with IANA; vendor types use the vnd. prefix.

Content Type, An HTTP header (on both requests and responses) that declares the media type of the accompanying body.

Accept, An HTTP request header listing the media types the client is willing to receive, with optional quality factors indicating preference order.

Content negotiation, The process by which a client expresses format preferences and a server selects and returns the best available representation.

Quality factor (q), A decimal 0, 1 appended to an Accept value to express relative preference. Default is 1 (highest preference).

406 Not Acceptable, The status code returned when the server cannot produce any format the client listed in Accept.

415 Unsupported Media Type, The status code returned when the server cannot process the format the client sent in a request body.

Vary, A response header listing which request headers the server consulted when generating the response. Required for correct cache behavior when content negotiation is in use.

ISO 8601 / RFC 3339, Standards for formatting dates and timestamps as human readable strings. is the common form. RFC 3339 is a strict internet profile of ISO 8601.

IEEE 754, The floating point number standard used by JSON, JavaScript, and most CPUs. Represents numbers in binary, which causes decimal values like and to be approximations.

Envelope, A wrapper object around the resource body that provides a consistent place for metadata. is a common pattern.

Vendor media type, A media type with a vnd. prefix, used to identify organization specific or standard specific formats. Example: for JSON:API.

JSON:API, A specification for building APIs in JSON that defines a complete envelope format, relationship linking, and error shape. A more opinionated alternative to designing your own conventions.

Null vs. omitted, The distinction between a JSON field present with value null (explicitly empty) versus a field absent from the object entirely (not applicable). These carry different semantics in many typed client languages.

snake case / camelCase, Two common conventions for multi word JSON field names. snake case uses underscores (created at); camelCase capitalizes each word after the first (createdAt).

Going Deeper.

Sharpen the mechanic:
Read RFC 7231 sections 3.4 (content negotiation) and 5.3 (accept header fields). It is short and precise.
Read RFC 3339, the actual timestamp format. It fits on a page.
Study the Stripe API reference. Stripe's representation design is one of the most imitated in the industry: snake case, amount in cents, string IDs, consistent envelope patterns.
Read the JSON:API spec (jsonapi.org) to see what a fully opinionated envelope standard looks like. You do not have to adopt it, but knowing it sharpens your own choices.

For the money problem specifically:
Research how your server language handles decimal arithmetic. Python has decimal.Decimal; Java has BigDecimal; JavaScript does not have a built in decimal type (a Decimal proposal is in progress as of this writing, verify current status). Know your tools before you wire money through them.

Next rung: L05, Statelessness, Pagination, Filtering, and Sorting. You have now locked down the shape of a single resource response. The next challenge is what happens when there are thousands of them: how you design a stateless, scalable query contract for list endpoints, including the offset vs cursor choice that will either serve you or haunt you at scale.


Part 9. Statelessness Pagination Filtering Sorting.

Statelessness, Pagination, Filtering, and Sorting.
The scalable query contract: Statelessness lets your API scale horizontally; pagination, filtering, and sorting give clients the precise slice of a collection they actually need.

Tier: Intermediate Lesson handle: Design the collection query contract for one large list endpoint: choose offset vs cursor pagination with a written rationale, define the filter/sort/field parameters, and show an example request plus the paginated response shape (including how the client gets the next page).

Intuition.

Imagine you walk into a public library. The librarian does not remember you. Every time you approach the desk, you must tell them who you are, what you are looking for, and what kind of help you need, because there is no "your tab" kept behind the counter. This is frustrating for a person, but it is a feature for a library with a thousand simultaneous visitors: any librarian at any desk can serve any patron, because the patron carries all the context.

That is statelessness. The server has no per client session. Every HTTP request is self contained. The consequence for scaling is profound: you can run a hundred copies of your server behind a load balancer and route any request to any instance. No sticky sessions, no session replication, no shared in memory state that breaks when a node restarts. The horizontal scaling story for REST APIs is entirely predicated on this property.

Any instance can serve any request because the client, not the server, carries the context.

Now extend the analogy. That same library has two million books. You do not want all of them. You want a curated slice: mystery novels, published after 2010, sorted by average rating, twenty at a time. The library's catalog system has to give you a way to express those constraints without becoming a full query language, and it has to tell you how to get the next twenty when you are ready.

That is the collection query contract. Statelessness sets the architectural foundation; pagination, filtering, sorting, and field selection are the practical tools that make large collections usable. This lesson delivers both.

What's actually happening.

Statelessness: the architectural constraint.

"Stateless" in REST means that the server holds no conversational state between requests. There is no concept of "the current user" living in server memory keyed by a session cookie. If a piece of information is required to process a request, it must be present in that request, in a header, in the path, in a query parameter, or in the body.

The practical implication is that authentication context travels on every request, typically as a bearer token in the Authorization header. The server validates the token, extracts the identity and permissions encoded in it, and uses that to process the request, then forgets it. The next request from the same client arrives fresh and proves its identity again.

This is why JWTs (JSON Web Tokens) fit naturally with REST: they are self contained, cryptographically signed blobs that carry claims without requiring a database lookup to validate. A stateless server can verify a JWT with a secret key alone. Contrast this with a session based approach where the server must hit a session store to look up a session ID, that store becomes a shared dependency that all instances must reach, which is exactly the kind of coupling statelessness is designed to avoid.

Statelessness has costs too. Tokens are larger than session IDs. You cannot invalidate a JWT before it expires without adding back a lookup (a blocklist), which re introduces server state. These are genuine tradeoffs; the point is to understand that statelessness is an architectural choice with clear scaling benefits and real operational costs.

The anatomy of a collection endpoint.

A well designed list endpoint, say, needs to answer four questions from the client:
Which page am I on? (Pagination)
Which subset of records do I want? (Filtering)
In what order? (Sorting)
Which fields from each record? (Sparse fieldsets)

Each of these is expressed as a query parameter. The skill is designing a parameter set that is composable (all four can be combined independently), consistent (the same pattern works across all list endpoints), and bounded (it does not silently become a full SQL query language that leaks your schema).

Pagination: offset/limit vs cursor/keyset.

This is the central decision of collection design, and it has correctness and performance consequences at scale.

Offset/limit is the intuitive approach. You specify how many records to skip (offset) and how many to return (limit). Page 1 is, page 2 is, and so on.

The appeal is obvious: you can jump to any page directly, and the math is simple. The problems are equally clear at scale:
The database must count or skip N rows before returning your page. At, the database walks past ten thousand rows it will never return. This gets progressively slower as you page deeper.
Records shift under your feet. If someone inserts a new order between your page 1 and page 2 fetch, the item at position 20 in the database is now the item that was at position 19, you will either skip a record or see a duplicate, depending on the insert timing.
Total counts are expensive. Computing on a large table to tell the client "you are on page 3 of 847" often requires a full table scan.

Cursor/keyset pagination solves these problems by replacing the skip count with a stable pointer. Instead of "skip 20 rows," you say "give me the 20 rows whose id comes after " (or after a composite key like if sorting by time).

The cursor is typically an opaque base64 encoded blob containing the stable sort key values of the last record seen. Opaque means the client treats it as a black box, it does not parse it, it just passes it back. This gives you the freedom to change what the cursor encodes without breaking clients.

Keyset pagination advantages:
Consistent performance at any depth. The database uses an index seek, not a skip. is O(1) regardless of how many records precede it.
Stable results. Inserts and deletes before the cursor position do not affect what you see next.
No lost or duplicated records in the face of concurrent writes.

Keyset pagination limitations:
No random access to arbitrary pages. You cannot jump to page 50 directly; you must walk from the beginning.
Sorting must include a unique tiebreaker. If you sort by created at alone and two records share the same timestamp, the cursor is ambiguous. The fix is always to append id (or another unique column) to the sort key.
Changing sort order mid session is awkward. A cursor is tied to a specific sort column set; switching sort order invalidates the cursor.

The decision rule:

For most production APIs serving large data, cursor pagination is the right default. Offset pagination is fine for admin dashboards with bounded datasets and a genuine page number UI.

The decision hinges on dataset size first, then on whether the UI needs random access to a page.

Filtering.

Filtering narrows the result set. The design question is how expressive to make the filter syntax before it becomes a query language.

The simplest pattern is exact match query parameters:

Each parameter is a field name; the value is the exact match. Simple, readable, easy to document. Works for the common cases.

For range queries, you need a convention. The two most common are:
Suffix convention:
Bracket convention:

Suffix convention survives URL encoding without ambiguity. Bracket convention is more visually explicit but requires careful URL encoding in some clients. Pick one and apply it uniformly.

For multi value filters (in a set):

or

Avoid building a mini SQL language. If clients need arbitrary boolean logic across many fields, that is a signal the resource might benefit from a search endpoint ( with a JSON body) or a dedicated query API like GraphQL. The REST list endpoint should cover the 80% use case; edge case queries deserve a different interface.

Sorting.

Sorting is expressed as a parameter that names the field and direction. The most common conventions:

The minus prefix convention  is concise and composable with multi column sorts:

This reads as: sort by created at descending, then by id ascending as the tiebreaker. Multi column sort is especially important when using cursor pagination, where the tiebreaker must be part of the sort key.

Document which fields are sortable. Not every field is indexed; allowing arbitrary sort fields can trigger full table scans. Return a with a clear error body when a client requests a sort on an unsupported field.

Sparse fieldsets (field selection).

Sometimes clients need only a few fields from a large resource. Returning the entire object wastes bandwidth and forces clients to parse data they discard.

The response objects then contain only id, status, and total. This is sometimes called "sparse fieldsets", the term comes from JSON:API but the pattern is widely applicable.

Field selection is optional complexity. Implement it when you have evidence that response size is a real problem for specific clients (mobile apps on metered connections, high throughput webhooks). Do not build it speculatively.

The response envelope.

The paginated response needs to return:
The array of resource objects for this page.
Enough information for the client to get the next page.
Optionally: total count, page metadata.

There are two main patterns:

Envelope object, all metadata lives in a wrapper:

Link headers, metadata travels in HTTP headers, body is the raw array:

The envelope object is more common in practice because it is self contained and survives API gateways and logging pipelines that strip headers. Link headers are semantically correct HTTP (RFC 5988) and used by GitHub's API, but require clients to parse header values, which is slightly less ergonomic.

A pragmatic choice: use the envelope object, include a next URL as a convenience, and omit total count unless you can compute it cheaply.

The workflow (copy this).

Use this procedure when designing a new list endpoint.

1. Name the resource and write the base URL.

2. Decide on pagination strategy.
Answer these questions:
Will this collection exceed tens of thousands of records in production?
Do users need to jump to arbitrary page numbers?
Does the UI have "load more" / infinite scroll or numbered pages?

Write down your choice and one sentence rationale. If cursor, identify the stable sort key (usually id or ).

3. Define filter parameters.
List every field clients will realistically filter on. For each:
Is exact match sufficient, or are range queries needed?
Can the value be a list (multi value)?
Is the field indexed in the database?

Document them in a table.

4. Define sort parameters.
List sortable fields (indexed only). Decide on the sort syntax (minus prefix is recommended). Identify the mandatory tiebreaker for cursor pagination.

5. Decide on field selection.
Is there evidence response size is a problem? If yes, add a fields parameter. If no, skip it and revisit later.

6. Design the response envelope.
Sketch the JSON response shape:
data array
Pagination metadata (cursor or offset info, has more, optional total)
Optional links.next URL

7. Write one complete example.
A real request URL and a real response body, with plausible fake data. This becomes the first thing you put in your API docs.

8. Define error cases.
Invalid filter value becomes with descriptive error
Unsupported sort field becomes with list of valid sort fields
limit above maximum becomes or silently cap (document which)
Invalid cursor becomes with "cursor is invalid or expired"

9. Validate statelessness.
Review the request. Can it be processed without any server side session? Does the Authorization header carry the identity? Does the cursor embed the sort position without requiring server side storage?

Produce the artifact.

Design the query contract for. Fill in every section.

Pitfalls.

Pitfall 1: Using offset pagination on large tables.

The mistake: Defaulting to (which translates to ) because it is familiar, then wondering why the orders list page becomes slow as the table grows.

The fix: Use cursor/keyset pagination for any collection that will realistically grow beyond a few thousand rows. If you already shipped offset pagination and need to migrate, you can support both: if after is present, use cursor logic; if offset is present, use offset logic with a deprecation warning header.

Pitfall 2: Cursor tied to a non unique sort key.

The mistake: Sorting by created at and encoding only created at in the cursor. Two orders created in the same second produce an ambiguous cursor, and records are silently skipped or duplicated.

The fix: Always include a unique field (typically id) as the tiebreaker in the sort, and encode both values in the cursor. The database query becomes.

Pitfall 3: Stateful pagination, storing cursor server side.

The mistake: Generating a short cursor token (like a UUID), storing the actual sort position in a server side cache keyed by that UUID, and returning the UUID to the client. This feels clean but violates statelessness and introduces a new dependency: the cache must be shared across all server instances, it can expire, and it grows without bound.

The fix: Encode the sort position directly in the cursor value (base64 is fine). The cursor is self contained. No server side storage required. The client owns the cursor; the server only validates and decodes it.

The anti pattern reintroduces a shared dependency; the fix keeps the sort position traveling with the client.

Pitfall 4: Returning total count always.

The mistake: Every list response includes, computed via. At the beginning this is free. As the table grows and the filter gets complex, the count query takes seconds and your list endpoint becomes slow.

The fix: Separate total count from pagination. Do not return it unless the client explicitly requests it. When you do return it, consider returning an estimated count (available cheaply in PostgreSQL via pg class.reltuples) for informational display, and a precise count only for export/reporting flows where accuracy matters. Document the distinction.

Pitfall 5: Leaking schema through filter parameter names.

The mistake: Filter parameters are exact database column names: created at, customer id, line item quantity. When you rename a column or move to a different data store, you must version the API.

The fix: Treat filter parameter names as part of your public API contract, not your database schema. They may coincidentally match column names, but they are chosen for the domain, not the implementation. When the internal column changes, keep the external parameter name stable via a mapping layer.

Pitfall 6: Not validating and bounding limit.

The mistake: Accepting and faithfully executing, returning a 50 MB response and hammering the database.

The fix: Enforce a maximum limit server side. Return a if the client asks for more than the maximum, or silently cap it (both are defensible; pick one and document it). A common pattern is to cap silently and include the effective limit in the response:

Pitfall 7: Forgetting that filters must also apply to the cursor query.

The mistake: Page 1: works correctly. Page 2: the client sends the cursor but forgets to include, or the server forgets to apply the filter to the cursor query. The client gets unfiltered results from position N.

The fix: Filters are not encoded in the cursor, they are passed alongside it on every request. The server must apply both the filter and the cursor position to every query. Document clearly that clients must repeat all filter and sort parameters on every page request. Alternatively, encode the entire query context in the cursor, but this trades simplicity for coupling.

Pitfall 8: Designing an unbounded filter language.

The mistake: Adding nested filter expressions. Now you have a query language in your URL parameters. Clients struggle to construct it; your server struggles to validate it; documentation becomes a nightmare.

The fix: Serve the 80% use case with simple flat parameters. When clients need complex boolean queries, provide a dedicated search endpoint that accepts a JSON body:

A structured body is the right tool for structured queries. Query parameters are the right tool for simple, flat filters.

Terms used.

Statelessness
The REST constraint that each request must contain all information necessary for the server to process it. No server side session is maintained between requests. Enables horizontal scaling because any server instance can handle any request.

Bearer token
An opaque or self contained credential carried in the header on every request. The server validates it without consulting per client session storage.

JWT (JSON Web Token)
A compact, self contained token format. A JWT encodes claims (identity, permissions, expiration) in a signed JSON blob. The server validates the signature without a database lookup, making it naturally suited to stateless architectures. Claims and exact supported algorithms vary by provider; verify current docs.

Offset pagination
Pagination strategy where clients specify how many records to skip (offset) before the records they want. Simple but degrades in performance and correctness at large offsets.

Cursor pagination (keyset pagination)
Pagination strategy where clients specify a stable pointer (cursor) derived from the sort key values of the last record seen. The server translates this to an indexed range query. Consistent performance at any depth; stable under concurrent writes.

Opaque cursor
A cursor value whose internal encoding is not part of the API contract. Clients treat it as a black box and pass it back unchanged. Allows the server to change what the cursor encodes without a breaking change.

Sparse fieldsets
A convention where the client specifies which fields to include in the response (e.g., ), reducing payload size. Sometimes called field selection or field projections.

Tiebreaker
A secondary sort key, typically a unique column like id, appended to any non unique sort field to ensure a deterministic, unambiguous ordering. Required for correct cursor pagination.

Envelope object
A JSON wrapper that contains both the resource data (data array) and metadata (pagination info, links). Makes responses self describing at the cost of one extra nesting level.

Keyset query
The SQL pattern underlying cursor pagination. Uses an index and avoids row skipping.

Link header
An HTTP response header  used to express relationships between resources, including pagination navigation, as defined in RFC 5988. An alternative to embedding pagination links in the response body.

Range filter
A filter that selects records where a field value falls within a range. Typically expressed via suffix operators ( gte, lte) or bracket notation.

Going deeper.

Conditional requests and ETags (rung 6): Now that you have a well designed collection endpoint, the next layer is caching and concurrency. Rung 6 covers, ETag, and, the machinery that lets clients avoid redundant fetches and lets servers prevent lost updates when multiple clients write to the same resource. The same stateless request model you internalized here is what makes conditional requests compose cleanly: the validator travels in a header on each request, not in a server side session.

Further reading:
RFC 5988 (Web Linking), the standard behind pagination headers.
PostgreSQL documentation on index scans vs sequential scans, helps build intuition for why OFFSET degrades and keyset pagination does not.
JSON:API specification (jsonapi.org), a fully specified standard for JSON envelopes, sparse fieldsets, sorting, and filtering that you can adopt wholesale or mine for conventions.
Stripe API docs, a real world example of opaque cursor pagination done well, with has more and starting after/ending before parameters.
GitHub REST API docs, examples of offset pagination with Link headers and.


Part 10. Caching Conditional Requests Concurrency.

Caching, Conditional Requests, and Optimistic Concurrency.
HTTP is not a dumb pipe: its built in caching and concurrency model saves bandwidth, reduces server load, and prevents lost updates, if you actually use it.

Tier: Intermediate Lesson handle: Add HTTP caching to one read endpoint (set Cache Control + emit an ETag, then demonstrate a 304 on a conditional re request) and add optimistic concurrency to its update endpoint (require If Match, return 412 on a stale write). Document the full request/response for each.

Intuition.

Picture a reference book at a library. When you visit, the librarian checks your card and says: "You have the March edition. We got an April update, here it is." If the April edition hasn't arrived yet, she says: "Nothing new, you still have the latest." You walked in, asked a question, and left without carrying a new book. That's a 304 Not Modified.

Now picture two people who both checked out the same manuscript to make edits. Person A submits her changes. Person B submits his changes an hour later, but Person B was working from the original, so his version doesn't include Person A's edits. When Person B submits, he has silently overwritten Person A's work. That's a lost update, and it's one of the most insidious bugs in distributed systems because it leaves no error trace, the data just quietly changes to something wrong.

HTTP gives you the machinery to solve both problems using the same concept: a validator. A validator is a fingerprint (or timestamp) that names a specific version of a resource. Send the fingerprint on a GET and the server skips the body if nothing changed. Send it on a PUT and the server refuses to apply your write if someone else got there first.

The key insight is that ETags are version tokens, not just cache optimizers. Everything you learn about caching in this rung transfers directly to concurrency control, same headers, same mental model, two different use cases.

What's actually happening.

The caching layer stack.

Before diving into headers, you need to know where caching happens. There are three places:
Client cache, the browser (or HTTP client library) stores responses and reuses them for repeat requests to the same URL without hitting the network at all.
Shared/CDN cache, a reverse proxy like Nginx, Varnish, Cloudflare, or AWS CloudFront sits between your clients and origin server. One client's response can be reused to serve thousands of other clients. This is the big win for public data.
Reverse proxy at the origin, an internal proxy like Nginx in front of your app servers that absorbs traffic before it hits your application code.

The header governs all three. Whether a response is eligible for each layer depends on the directives you set.

Cache Control directives.

is a response header (it can also appear on requests, but you're designing the server side here). The directives that matter most:

Common combinations:

ETags: the validator.

An ETag (entity tag) is an opaque string that uniquely identifies one version of a resource. The server generates it however it likes; the client just stores it and sends it back. Common generation strategies:
Hash of the response body, deterministic, works across server instances, but costs a hash computation.
Version counter, cheap if you have a version column in your database.
Last modified timestamp as a string, works, but has one second resolution (more on that shortly).

Strong vs. weak ETags:
Strong ETag, byte for byte identical responses only. Safe for range requests.
Weak ETag, semantically equivalent but maybe not byte identical (e.g., gzip vs. identity). Can differ in whitespace or encoding.

For the caching and concurrency use cases in this lesson, strong ETags are what you want.

Last Modified: the timestamp validator.

is an alternative validator, a date string instead of a hash. It has lower resolution (HTTP dates are second granular) and is less reliable when resources can change multiple times per second, but it's simpler to generate from a database updated at column.

You can emit both ETag and. If the client sends both conditional headers, the server should prefer the ETag check.

Conditional GET: If None Match and If Modified Since.

On subsequent requests, the client sends a conditional request using the validator it stored, "Give me the resource, but only if its ETag is not abc123.", "Give me the resource, but only if it changed after this date."

If the condition is false (meaning the resource hasn't changed), the server returns with no body, just headers. The client reuses its cached copy. This saves the bandwidth of re transmitting the full response body.

The response body is empty. No bytes wasted retransmitting something the client already has.

A conditional GET either confirms the client's cached copy is still good or delivers the new version.

Conditional write: If Match and optimistic concurrency.

The same ETag the client stored for cache revalidation can be sent on a write operation, "Apply this update, but only if the resource's current ETag is exactly abc123."

If the ETag has changed since the client fetched the resource, because another writer got there first, the server returns. The client now knows: "My write was rejected because the data changed. I need to fetch the latest version, reapply my changes, and try again."

Client B's update doesn't silently clobber Client A's work. The API has prevented a lost update using only standard HTTP.

Both clients read the same version, but only the first write to arrive succeeds, the second is rejected instead of silently overwriting it.

This is called optimistic concurrency control because it assumes conflicts are rare. You don't hold a lock during editing, you let both clients work freely, then resolve the conflict at write time if one actually happens. Compare to pessimistic locking (holding a database lock for the duration of editing), which doesn't translate well to stateless HTTP.

Where 412 vs. 428 differ.

Two status codes are easy to confuse here:
412 Precondition Failed, A precondition you provided was evaluated and was false. You sent and the server's current ETag is.
428 Precondition Required, You didn't provide a precondition at all, but the server requires one. Use this to enforce that clients always send on unsafe write operations.

Using 428 as a guard means clients can't accidentally clobber data by forgetting the concurrency header, the server rejects writes without it outright.

Two different failures look similar but mean different things: 428 is a missing precondition, 412 is a failed one.

The workflow (copy this).

Step 1, Identify the read endpoint to cache.

Pick one resource endpoint that returns data which changes infrequently enough to be worth caching. A good first candidate: a single item GET like.

Ask:
Can multiple users share this response? becomes Use public. Is it user specific? becomes Use private.
How stale can clients tolerate? becomes Sets your.
Do you need CDN caching separate from client caching? becomes Use.

Step 2, Generate and emit an ETag.

In your handler, after you load the resource:

Key detail: the ETag must be wrapped in double quotes, not abc123. That's the HTTP spec.

Step 3, Handle the conditional GET (If None Match).

Before building the response body, check the incoming conditional header:

Note: you still load the resource from the database to compute the current ETag. The saving is in not transmitting the body, not in skipping the DB query. (You can skip the DB query if you store the ETag independently, but that's an optimization to add later.)

Step 4, Add If Match to the write endpoint.

On your handler:

Step 5, Document the full request/response sequences.

Write these down in your API docs or OpenAPI spec. See "Produce the artifact" below.

Step 6, Test the flows manually.

Use curl to exercise all four cases:

Produce the artifact.

Document the following four request/response pairs for your chosen endpoint. These become your caching and concurrency contract, suitable for inclusion in API docs.

Flow 1, Initial GET (cache miss).

Request:

Response:

What happens: Server loads the article, serializes it, computes an ETag, and returns the full body with caching headers. The client (and any CDN in the path) stores the response for up to 60 seconds.

Flow 2, Conditional GET (cache revalidation, no change).

Request:

Response:

What happens: Server computes current ETag, finds it matches, returns 304 with no body. Client reuses its cached copy and resets the max age timer. Zero body bytes transmitted.

Flow 3, Conditional PUT (concurrent write, correct ETag).

Request:

Response:

What happens: Client's ETag matches the server's current ETag. The update is applied. The new ETag reflects the new version. The client should store the new ETag for any future conditional operations.

Flow 4, Conditional PUT (concurrent write, stale ETag).

Request:

Response:

What happens: Between the client's last GET and this PUT, another writer updated the article. The server's current ETag (f7a8b9c0d1e2f3a4) doesn't match the client's value (d4e5f6a7b8c9d0e1). The server rejects the write with 412 and includes the current ETag in the response so the client can decide whether to re fetch and merge.

Pitfalls.

Pitfall 1, Forgetting the double quotes around ETags.

Wrong:

Right:

The HTTP spec requires ETags to be quoted strings. Many clients and proxies will silently accept the unquoted form, but some won't, and you'll get mysterious cache misses that are a nightmare to debug. Always quote.

Pitfall 2, Using when you mean.

does not mean "do not cache." It means "cache this, but always revalidate before using it." If you send a user's bank balance with, a CDN may store it and serve it to another user (after revalidating with the origin, but the origin might still return it as fresh). For truly sensitive data that must never be stored anywhere, use.

When in doubt about sensitive data.

Pitfall 3, Computing ETags from mutable fields.

If your ETag is a hash of the response body and your response body includes a view count that increments on every GET, your ETag will change on every request, making caching useless. ETags should reflect the data that matters for the resource's meaningful content. Consider excluding volatile, low signal fields from the hash input, or hashing only the stable fields.

Pitfall 4, Not including Cache Control on 304 responses.

When you return 304, you must still include (and ideally ETag) in the response headers. The 304 tells the client to reuse its cached body, but the headers on the 304 update the cached headers. If you omit, the client may not know when to revalidate again, it might treat the cached copy as stale immediately or hold it forever.

Pitfall 5, Treating If Match as optional on writes.

If your PUT/PATCH endpoint accepts writes without, you're back to the lost update problem. Return for writes that arrive without the header. Yes, it's slightly more friction for clients. That friction is what prevents silent data corruption.

Some teams compromise: require only on resources known to have concurrent writers. This is acceptable, but document the decision explicitly. Inconsistency without documentation is just a future bug.

Pitfall 6, Caching private data in public caches.

If you return on a response that contains user specific data (profile info, order history, authentication state), CDNs will cache that response and potentially serve it to other users. Always use private for user scoped responses, and for responses containing credentials or tokens.

A useful heuristic: if the response would be the same regardless of which authenticated user requests it, public may be appropriate. If it varies by user identity, use private at minimum.

Pitfall 7, Race condition between ETag check and write.

There's a classic TOCTOU (time of check/time of use) race: you load the record, compute the ETag, check, decide to proceed, and then between that check and your UPDATE, another writer commits a change. The correct fix is to perform the ETag check inside a database transaction, ideally by including the version in the WHERE clause of your UPDATE:

If the UPDATE affects 0 rows, you know a concurrent write won. Return 412. If it affects 1 row, you won the race, return 200.

This moves the check into the database engine, which has proper concurrency control, rather than relying on application level timing.

Pitfall 8, Wildcard If Match.

The HTTP spec allows, which means "apply this write as long as the resource exists" (i.e., it's not a new resource). This is useful for DELETE, you want to confirm the resource exists but don't care what version it's at. Don't use on PUT/PATCH for existing resources you're editing; you lose the lost update protection entirely. Use only when you deliberately don't care about concurrent edits.

Pitfall 9, ETags that differ across server instances.

If you run multiple application server instances and compute ETags by hashing the response body, you may get different ETags for the same resource if the serialization order changes between instances (e.g., json.dumps without sort keys, map iteration order, locale sensitive formatting). Use (Python) or equivalent in your JSON serializer, and ensure timestamps are serialized to a canonical format (ISO 8601 UTC). ETags must be deterministic across instances.

Pitfall 10, Caching error responses.

Caches will sometimes cache 4xx and 5xx responses, particularly 404. If a resource temporarily doesn't exist and you return without, a CDN might cache that 404 and keep serving it even after the resource is created. Add (or at minimum a very short ) to all error responses.

Terms used.

Cache Control, An HTTP response (and request) header that directives governing how and for how long a response may be cached. The primary mechanism for instructing clients, CDNs, and proxies.

CDN (Content Delivery Network), A distributed network of proxy servers that cache content close to end users. Governed by the public / directives.

Conditional request, An HTTP request that includes a precondition header (, ) asking the server to evaluate that condition before responding.

ETag (Entity Tag), An opaque string, wrapped in double quotes, that identifies a specific version of a resource. The server generates it; the client stores and sends it back in conditional headers.

If Match, A conditional request header used on writes. "Apply this operation only if the resource's current ETag matches one of these values." Returns 412 if the condition is false.

If Modified Since, A conditional GET header using a timestamp instead of an ETag. "Return the resource only if it changed after this date." Returns 304 if unchanged.

If None Match, A conditional GET header. "Return the resource only if its ETag is not in this list." Returns 304 if the ETag matches (meaning: nothing new to send).

Last Modified, A response header carrying the date the resource was last changed. The timestamp validator, used by clients in headers.

Lost update, A concurrency bug where Client B's write overwrites Client A's prior write because B was working from a stale version of the resource.

max age, A directive specifying how many seconds a cached response remains fresh before it must be revalidated.

no cache, A directive meaning "cache this response but always revalidate before serving it." Confusingly, does not mean "do not cache."

no store, A directive meaning "do not store this response anywhere." The correct directive for sensitive data.

Optimistic concurrency control, A concurrency strategy that allows concurrent reads and writes freely, but rejects a write if the underlying data changed since the client last read it. Implemented in HTTP via + ETag.

Precondition, A condition embedded in a request header that the server must evaluate before processing the request. The operation proceeds only if the condition is true.

private, A directive restricting storage to the end client's cache only; shared/CDN caches must not store.

public, A directive allowing any cache, including shared CDN caches, to store the response.

304 Not Modified, The response status a server returns when a conditional GET's precondition is false (i.e., the resource hasn't changed). Body is empty; client uses its cached copy.

412 Precondition Failed, The response status when a provided precondition (e.g., ) evaluated to false. The operation was not performed.

428 Precondition Required, The response status when a server requires a precondition header that the client did not include.

s maxage, A directive like, but applies only to shared caches (CDNs). Overrides for shared caches.

Strong ETag, An ETag indicating byte for byte identity. Used for safe range requests and precise concurrency control.

TOCTOU (Time of Check / Time of Use), A class of race condition where the state you checked is no longer valid by the time you act on it. Resolved in ETag concurrency by embedding the check in the database write.

Validator, A piece of metadata, ETag or Last Modified, that identifies a version of a resource and can be used to build conditional requests.

Weak ETag, An ETag indicating semantic equivalence but not byte identity. Two responses with the same weak ETag have the same "meaning" but may differ in encoding.

Going deeper.

Within this rung: The flows above use a single ETag per resource. Real APIs sometimes need per field granularity, a large document where clients only care about one section. Look into sparse fieldsets (covered in L05's filtering patterns) combined with ETags scoped to the projected representation, not the full resource.

Database level versioning: If your ORM supports optimistic locking (Hibernate's, ActiveRecord's lock version, SQLAlchemy's version id col), use it rather than computing ETags from hashes. Let the database own the version counter; map it to ETag strings in your API layer.

CDN specific features: Major CDN providers expose their own or headers for tag based cache invalidation. When a resource changes, you can purge all cached responses tagged with that resource's ID, a much more targeted invalidation than waiting for to expire. Verify your CDN's specific implementation against its current documentation.

Vary header: tells caches whether to cache; Vary tells them which request headers produce different responses. means "cache a separate copy per encoding (gzip, br, identity)." means "cache per content type." Without Vary, a cache might serve a gzipped response to a client that didn't request gzip, or serve JSON to a client that asked for XML. Set Vary correctly on any endpoint that does content negotiation (covered in L04).

The next rung (L07, Idempotency Keys, PATCH, Bulk Ops, and Error Formats): This rung's concurrency story assumed the client retries after a 412 by fetching fresh data and resubmitting. But retries in general are perilous, a network timeout on a might mean the order was created or wasn't. The next rung introduces idempotency keys, which let clients retry any operation safely because the server recognizes a replayed request and returns the original result instead of executing the operation twice. The mental model extends naturally: where ETags prevent lost updates from stale data, idempotency keys prevent duplicate effects from retried requests.


Part 11. Idempotency Patch Bulk Errors.

Idempotency Keys, PATCH, Bulk Ops, and Error Formats.
Production grade writes: Design retryable creates, surgical partial updates, mixed result batch endpoints, and machine readable error bodies that clients can actually act on.

Tier: Advanced Lesson handle: Specify three things for one write heavy resource: (1) an idempotency key flow for create with the dedup behavior, (2) a PATCH contract naming which patch format you use and why, and (3) a problem+json error body covering a validation failure with per field detail.

Intuition.

Picture a payment terminal at a coffee shop. You tap your card, the network hiccups, and the terminal asks: "Did that go through?" It has no idea. So it tries again. If the payment processor isn't careful, you just bought two lattes. The fix isn't to retry less, networks are unreliable and retries are correct behavior. The fix is to make the operation safe to retry by attaching a receipt number before you even start, so the processor can say "I already did this one" instead of doing it twice.

That's an idempotency key in one paragraph.

Now zoom out. Beyond the retry problem, real APIs deal with three more sharp edges that rung 7 covers:
Partial updates, A client wants to change one field on a resource without sending (and potentially clobbering) all the other fields. PATCH exists for this, but "just use PATCH" is not a design, you need a specific format and contract.
Batch operations, Sometimes you need to create or update a hundred records in one HTTP round trip. The tricky part isn't doing the work; it's what you return when 97 succeed and 3 fail.
Error bodies, Clients can't parse. They need a structured, machine readable shape with enough detail to display per field validation errors in a form without screenscraping your prose.

These four topics feel unrelated but share a theme: they're all about what happens when things go partially or temporarily wrong. Idempotency handles temporary network failure. PATCH handles partial intent. Batch handles partial success. Problem+JSON handles partial information in errors. Get these four right and your API stops being a source of bugs in your clients.

What's actually happening.

Idempotency keys.

HTTP's safe/idempotent model (from rung 3) covers GET, PUT, and DELETE natively. POST is not idempotent, two identical POST requests are two operations. But many real world actions are expressed as POST: create a payment, send an email, provision a resource. These are exactly the operations where retries are most dangerous.

The idempotency key pattern adds a client generated, server deduplicated identifier to any POST. Here is the full mechanism:
Client generates a key, typically a UUID v4, generated fresh before the first attempt. The key travels on every retry of the same logical operation, usually in an header (Stripe popularized this; it's common enough to be a de facto standard).
Server stores key + outcome, on the first receipt of a key the server processes the request normally and stores in a durable store (database, Redis with TTL, etc.) before responding.
On duplicate receipt, if the same key arrives again (same client retrying), the server looks it up and returns the stored response without re executing the operation. The response is byte for byte identical: same status code, same body, same resource state.
Key scoping, keys are scoped to an authenticated client, not globally. User A's key abc and User B's key abc are independent records.
Key expiry, keys expire after some window (Stripe uses 24 hours; choose based on your retry policy). After expiry, the same key on a new request would be treated as a fresh operation, this is rarely an issue because a legitimate retry window is measured in seconds or minutes.

What happens during the first request if it's still processing? If a second request with the same key arrives while the first is in flight (e.g., the client retried extremely fast), the server returns to signal "this is already being processed." The client backs off and retries later. This is the correct behavior, the server cannot yet replay the result because it doesn't have one.

Same key, three outcomes: fresh execution, replayed result, or a 409 while the original is still in flight.

What happens if the key is missing? You have two valid policies: reject the request with (strict mode, good for payments), or process it as if no deduplication is desired (lenient mode). Document which one you use.

PATCH: JSON Merge Patch vs JSON Patch.

PATCH means "apply this partial modification." But the HTTP spec does not define what the request body looks like, that's left to the media type. Two formats dominate:

JSON Merge Patch (RFC 7396), The body is a JSON object that looks like a partial version of the resource. Fields present in the body overwrite the corresponding fields on the resource. Fields absent from the body are left untouched. To explicitly null a field, set it to null in the body.

This sets status to and touches nothing else. Readable, simple, and easy to implement.

The limitation: you cannot express array operations. If tags is and you want to add, you must send the entire new array. You cannot say "append this element." You also cannot distinguish "omit this field" from "leave this field alone" for nested objects, setting a nested object to replaces the whole sub object, not merges it. For most APIs, these are acceptable tradeoffs.

JSON Patch (RFC 6902), The body is a JSON array of operation objects, each with an op (add, remove, replace, move, copy, test), a path (a JSON Pointer string like ), and a value. This is a full surgical instruction set.

The test operation is particularly powerful, it functions as a precondition. If the test fails, the entire patch is rejected atomically. This is how you implement optimistic concurrency inside a PATCH body (complementing ETag/If Match from rung 6).

JSON Patch is more expressive but significantly more complex to implement, parse, and generate on the client. It's the right choice for document style resources with deep nesting and array manipulation requirements. It's overkill for typical flat domain objects.

Most flat domain objects don't need JSON Patch's precision, so Merge Patch is the default and JSON Patch is the exception.

The PATCH vs PUT question, PATCH and PUT are not exclusive. PUT is appropriate when the client holds the full intended state of the resource and wants to replace it entirely. PATCH is appropriate when the client holds a diff. Many APIs offer both. One nuance: PATCH is not idempotent in the HTTP spec (the same patch applied twice might change the resource twice if the patch is additive). This is worth documenting, especially if you offer JSON Patch with add operations.

Bulk / batch operations.

Three patterns exist, each with different tradeoffs:

1. Batch create endpoint, with an array body. The server processes all items and returns an array of per item results. This is the most common pattern for write heavy ingestion.

2. PATCH collection endpoint, with an array of partial updates, each identifying the target resource. Less common, but reasonable for bulk status updates.

3. Async batch with job polling, server returns with a job ID, client polls until complete. Use this when individual operations are slow (seconds each) or when the batch is very large (thousands of items). The synchronous patterns above are fine for batches that complete in under 10 seconds.

The hard design question is partial success. Options:
All or nothing (atomic), wrap everything in a transaction. Return if all succeed, / if any fail. Easiest for clients, requires database transaction support, can reject valid items because of one bad one.
Best effort (non atomic), process each item independently. Return with a per item result array. Clients must inspect each item's status. More complex for clients, more forgiving for data with mixed quality.
Fail fast, process in order, stop on first failure. Return the index that failed and what succeeded before it. Rare, only makes sense when items are ordered steps in a workflow.

is the correct HTTP status for a non atomic batch response. It signals "I processed your collection and the results are heterogeneous, read the body." Each item in the response array carries its own status field (an HTTP status code number), a resource (the created/updated object if it succeeded), and an error object if it failed.

Partial success is the hard design question in batch endpoints, and the right status code depends on which of these three policies you picked.

Problem+JSON error bodies (RFC 9457).

RFC 9457 (which supersedes RFC 7807) defines a standard JSON shape for API error responses:

The fields:
type, a URI that uniquely identifies this error category. It should be a dereferenceable URL pointing to human readable documentation for this error type. If you don't have docs yet, use as a placeholder (RFC 9457 explicitly allows this, in which case title should match the HTTP status phrase).
title, a short, human readable summary of the error type. Does not change per instance ("Validation Failed", not "Email is required").
status, the HTTP status code as a number. Included in the body so clients that read only the body (e.g., after logging) have it without parsing headers.
detail, a human readable explanation specific to this occurrence. Can mention what the client sent and why it was wrong.
instance, a URI identifying this specific occurrence. Useful for support: "give me the instance URI and I can look it up in our logs." Optional but valuable.

RFC 9457 explicitly supports extension members. For validation errors, the community convention is an errors array with per field detail:

The for this response is. This lets clients distinguish a problem body from a normal API response body even before parsing JSON, they can inspect the content type.

The workflow (copy this).

This workflow applies when you're designing a new write heavy resource from scratch. Use it to produce the artifact below.

1. Pick your resource.
Choose a resource that has a create operation with real world retry risk (payments, orders, emails, provisioning). Not a simple CRUD entity where double create is harmless.

2. Design the idempotency key contract.
Decide:
Header name (recommend )
Key format (recommend UUIDv4, client generated)
Required or optional? (required is safer for payments)
What status do you return on in flight collision?
What status do you return on replay? (same as original, again with the same body)
How long do keys live? (document the TTL)
What happens if the key is absent and it's required? ( with a problem+json body)

3. Choose your PATCH format.
Ask: do clients need array element operations or JSON Pointer precision? If yes: JSON Patch. If no: JSON Merge Patch. Document the Content Type ( or ), write down which fields are patchable, and note whether PUT also exists for full replacement.

4. Decide on batch (if needed).
Is batch needed? If yes: synchronous for small batches, async job polling for large or slow batches. Document atomicity policy.

5. Define your error catalog.
List the error type URIs you'll use. At minimum, conflict, unauthorized. For each, specify: title (fixed), which HTTP status it maps to, and what extension fields (like ) it carries.

6. Write the OpenAPI fragments.
Capture idempotency key as a header parameter, PATCH body schema referencing the patch media type, and a responses entry for your problem+json shape (reuse a $ref to a shared Problem schema component).

7. Validate with a scenario walkthrough.
Walk through three scenarios:
Happy path create (key present, first request)
Retry create (key present, second identical request)
Validation failure (missing required field)

Confirm each returns the right status, right headers, right body shape.

Produce the artifact.

Below is a complete three part specification for an Order resource. Fill in or adapt each section for your own resource.

Part 1: Idempotency Key flow for.

Header:

Required: Yes. Absence returns:

First request (key unseen):

Server processes the order, stores, responds:

Retry (key seen, operation complete):
Server retrieves stored response, returns:

The header is a non standard but extremely useful signal, it tells the client "this is a replay" without them needing to check the order ID.

In flight collision (key seen, operation still processing):

Key TTL: 24 hours from first receipt. After expiry, the key is no longer in the dedup store; a new request with the same key string is treated as a fresh create.

Key mismatch (same key, different body): Return, the key was issued for a different payload. This catches bugs in client retry logic.

Part 2: PATCH contract for.

Format chosen: JSON Merge Patch (RFC 7396)
Rationale: Orders have a flat structure with no array element operations needed. Fields are either scalars or fully replaced sub objects. JSON Merge Patch keeps the client code simple and the wire format readable.

Media type:

Patchable fields:

Non patchable fields (ignored or rejected with ): id, customer id, amount, currency, created at. These are immutable after creation. Sending them in the body triggers a with an error listing each immutable field the client attempted to modify.

Example request:

Success response:

The / ETag pairing (from rung 6) is retained, PATCH is still a write and still subject to lost update races.

Attempting an invalid status transition:

Part 3: Problem+JSON error body, validation failure.

This example shows a request that fails validation on two fields simultaneously.

Request:

Response:

Key design choices in this shape:
type is a stable URI, clients can switch on it in code.
code within each error is a stable snake case string, clients can display localized messages by looking up the code.
detail within each error is English prose for developers reading logs, not for end user display.
The idempotency key was provided on this request. A validation failure does not consume the key, the operation never executed, so the client may fix the body and resubmit with the same key.

Pitfalls.

Generating idempotency keys inside the retry loop.
If the client generates a fresh UUID on every attempt, every attempt is treated as a new operation. The key must be generated once, before the first attempt, and reused on every retry of the same logical operation. Store it next to your retry counter.

Returning 200 on an idempotent replay of a 201.
The replay should return, the same status code as the original. If you return on replay, clients that check to detect "was this newly created?" will get the wrong answer. Replay the original status faithfully.

Using PATCH to handle required fields the same way as PUT.
With JSON Merge Patch, absent fields mean "don't change this." This means your PATCH validation must not require fields that aren't present. A common bug: copying the POST/PUT schema for PATCH and making all business required fields mandatory, then clients can't update just one field without sending everything.

Nulling out fields unintentionally with Merge Patch.
If a client sends and the resource has, the affiliate key is silently deleted because Merge Patch replaces the entire metadata object. Document this clearly. For sub objects where partial merge is needed, JSON Patch is the better choice, or you can define specific sub resources.

Returning 200 for batch operations that partially failed.
If three items failed, is a lie. Use and put the status codes in the body. Clients that check only the top level HTTP status will miss failures entirely and assume success.

Making type in problem+json a human readable string instead of a URI.
If type is, clients in different languages can all agree on it, but you've lost the ability to link to documentation, you've created a string that might collide with another team's errors, and you've violated the spec. Use a URI. Even with a meaningful title is better than a bare string.

Leaking implementation details in error detail.
tells an attacker where to look and embarrasses your team. The detail field is for API consumers, not stack traces. Log the stack trace server side, include the instance URI so support can find it, and write a human readable explanation of what went wrong from the caller's perspective.

Not storing the idempotency key atomically with the result.
If you process the order and then store the key, a crash between those two steps means the key never gets stored. The next retry re runs the operation. You must write the key to your dedup store as part of the same transaction that creates the order, or use a compare and swap on the key to mark "in progress" before processing.

Different idempotency behavior for 4xx vs 5xx failures.
A clean rule: if the request fails with a 4xx (client error, bad body, validation failure), the key is not consumed. The client should fix the request and retry with the same key. If the request fails with a 5xx (server error, crash, timeout), the key was consumed if the operation completed before the crash (you don't know), so the client should retry with the same key and the server deduplication will protect them. This asymmetry is important to document.

Terms used.

Idempotency key, A client generated identifier, typically a UUID, attached to a non idempotent request so the server can detect and deduplicate retries. The server stores the key and the outcome; on replay, it returns the stored outcome without re executing.

Dedup store, The server side storage (database table, cache, etc.) that maps idempotency keys to their outcomes. Must be durable (survive server restarts) and must be written atomically with the operation it guards.

In flight collision, The situation where a second request with an already known idempotency key arrives while the first request is still processing. Conventionally handled with.

JSON Merge Patch (RFC 7396), A PATCH format where the body is a partial JSON object. Present fields overwrite; absent fields are unchanged; null fields are deleted. Media type.

JSON Patch (RFC 6902), A PATCH format where the body is an array of operation objects (add, remove, replace, move, copy, test) operating on JSON Pointers. More expressive, more complex. Media type.

JSON Pointer (RFC 6901), A string syntax for referencing a specific value within a JSON document. Example: refers to the city field inside the address object. Used by JSON Patch for path values.

207 Multi Status, An HTTP status code indicating that the response body contains per item status information, used for batch/collection operations with heterogeneous outcomes.

All or nothing (atomic batch), A batch strategy where all items succeed or none do. Implemented with a database transaction. Returns a single top level success or failure.

Best effort (non atomic batch), A batch strategy where items are processed independently. Returns with per item results. Some items may succeed while others fail.

Problem+JSON / RFC 9457, An IETF standard defining a JSON format for HTTP error responses. Key fields: type (URI), title (fixed string), status (HTTP code), detail (instance specific explanation), instance (URI for this occurrence). Supports extension members like for per field validation details. Media type. (RFC 9457 supersedes RFC 7807.)

type URI, In problem+json, the identifier for an error category. Should be a stable, dereferenceable URL to documentation for this error type. Clients can branch on it programmatically.

instance URI, In problem+json, a URI identifying this specific occurrence of the error. Useful for log correlation and support lookups.

Error code, An extension field (not part of the RFC) added to per field error objects, containing a stable machine readable string like must be positive. Enables clients to look up localized UI messages without parsing English prose., A non standard but common response header set to true when the server is returning a cached replay of a previous idempotent request rather than executing the operation fresh.

Going deeper.

Stripe's idempotency guide is the best practical reference for idempotency keys in payment systems, it covers edge cases like the key/body mismatch policy, TTL choices, and what to do when a 5xx fires during an idempotent operation. Read it even if you're not building payments; the patterns generalize.

RFC 7396 (JSON Merge Patch) and RFC 6902 (JSON Patch) are both short and readable. Reading the actual RFC for each takes about 20 minutes and resolves most implementation questions about null handling and array behavior.

RFC 9457 (Problem Details for HTTP APIs) is the current standard for problem+json. If you find references to RFC 7807, they're pointing at the predecessor, 9457 is largely backward compatible but clarifies several ambiguous points.

For bulk operations at scale, look at how large APIs (Google, Stripe, Twilio) structure their batch endpoints. Google's batch documentation for their APIs covers the async job pattern in detail.

Bridge to rung 8: Now that your write surface is hardened, idempotent creates, surgical PATCHes, machine readable errors, the next question is who is allowed to call these endpoints and how many times. Rung 8 covers token based auth, OAuth 2.0 scopes, and rate limiting with correct signaling: the full security and abuse control layer that every production API needs before it faces real traffic.


Part 12. Auth Rate Limiting Security.

Auth, Rate Limiting, and the API Security Surface.
Security is a first class design concern: an API is a public attack surface, so auth and abuse control are baked into the design, not bolted on afterward.

Tier: Advanced Lesson handle: Define the auth + protection model for an API: pick a token scheme with rationale, list the scopes/permissions for two resources, and design the rate limit response (status, headers, Retry After) plus what an unauthorized vs forbidden response looks like.

Intuition.

Imagine you work at a large company that has a secure office building. At the front desk there is a security guard. When you walk in for the first time, you show your passport, that is authentication: proving who you are. The guard issues you a badge. From that point on, you show your badge at every door; the guard no longer needs your passport. That badge is your token.

Now the badge has colored stripes on it. The red stripe lets you into the engineering wing; the blue stripe lets you into the cafeteria; you do not have a gold stripe, so you cannot enter the executive floor. Those stripes are scopes. Even if you are fully authenticated, the system still checks which doors you are allowed through. That second check is authorization.

Finally, the building has a rule: no visitor can badge through a door more than 60 times per hour, because the turnstile mechanism wears out. If you exceed that limit, the guard stops you and says "come back in 20 minutes." That is rate limiting.

The entire security surface of a REST API works exactly like this building, authentication, authorization, and abuse control, and if you design all three correctly from the beginning, adding new resources later is just adding new door labels, not rewiring the whole system.

What's actually happening.

Authentication vs authorization.

These two words are constantly conflated. They are distinct steps with distinct failure modes.

Authentication answers "who are you?" It is the process of verifying the identity of the caller. The result is a principal, a user ID, a service account name, a client ID.

Authorization answers "are you allowed to do this?" It takes the authenticated principal and checks it against a policy. The result is a yes or no.

HTTP status codes reflect this distinction:
is a misleading name, it actually means unauthenticated. The request carries no credentials, or the credentials are invalid. The server includes a header telling the client how to authenticate.
means the caller is authenticated but not authorized. The server knows who you are; it just will not let you do this.

Getting these codes right matters because clients behave differently on each. A tells a client to refresh a token and retry. A tells a client to stop retrying, no amount of re authentication will help.

Bearer tokens and the Authorization header.

The dominant pattern for REST API auth is the bearer token. A bearer token is an opaque string (from the server's perspective, though it may have internal structure) that is presented on every request. "Bearer" means whoever holds this token can use it, there is no additional proof of identity required, which means the token itself must be protected in transit (hence HTTPS everywhere, always).

The standard delivery mechanism is the HTTP Authorization header:

The header has two parts: the scheme (Bearer) and the credential. Other schemes exist (Basic, Digest, ) but bearer tokens dominate modern REST APIs. Do not put tokens in URLs, they end up in server logs, browser history, and Referer headers.

API keys for machine clients.

For server to server communication, a cron job calling your API, a CI pipeline, a third party integration, a long lived opaque API key is often the right tool. There is no user to authenticate interactively. The key is issued once, stored in the caller's environment, and sent on every request.

API keys look exactly like bearer tokens in transit:

Some APIs use a custom header instead. This is non standard but functionally equivalent; prefer the Authorization header because it is what proxies and middleware already understand.

The critical difference from user tokens: API keys are long lived. This means:
Rotation must be easy and safe (support two active keys simultaneously during rotation windows).
Compromise is catastrophic, build key revocation and audit logging from day one.
Scope them tightly: a key for a read only reporting integration should not have write access.

OAuth 2.0 at a glance.

OAuth 2.0 is a delegation framework. It lets a user grant a third party application access to resources on their behalf, without giving that application their password. The core insight is that the user's credentials never touch the third party app.

The most important flow for understanding the model is the Authorization Code flow:
Your app redirects the user to the authorization server with a, a client id, a redirect uri, and a list of scope values the app wants.
The authorization server authenticates the user (their username/password stays with the auth server, not your app) and shows a consent screen: "App X wants to read your orders and view your profile. Allow?"
On consent, the auth server redirects back to your redirect uri with a short lived authorization code.
Your app's backend exchanges that code (plus a client secret) for an access token and a refresh token. This exchange happens server to server, so the tokens are never exposed in the browser.
The access token is used on every subsequent API call. It is short lived (minutes to hours, depending on the provider, verify current defaults in their docs).
When the access token expires, the backend uses the refresh token to get a new access token without user interaction. Refresh tokens are long lived but must be stored securely.

Only the code (step 3) ever reaches the browser, the tokens themselves are exchanged server to server in step 4.

The scopes in step 1 are the mechanism by which permissions are requested and granted. Examples:

A well designed scope system is coarse enough to be comprehensible to users in a consent dialog, but fine enough to enforce least privilege. Typical granularity: one scope per resource type, split by read/write access level.

OAuth 2.0 is a framework, not a protocol. The exact token format, endpoint URLs, supported grant types, and scope naming conventions are all provider specific. Always consult current provider documentation, details shift between versions and implementations.

JWT tradeoffs: stateless verification vs revocation.

JSON Web Tokens (JWTs) are a common access token format. A JWT is a base64url encoded JSON header, payload, and cryptographic signature, concatenated with dots:

The payload carries claims: sub (subject/user ID), exp (expiry timestamp), scope, aud (intended audience), and any custom claims your system needs.

The key property of a signed JWT is stateless verification: any service that holds the public key can verify the token's authenticity and read its claims without calling a central database. This is the main draw, it makes auth fast and horizontally scalable.

The key liability is revocation. Once you issue a JWT, it is valid until it expires. If a user logs out, changes their password, or if a token is compromised, you cannot un issue it, you can only wait for expiry. The standard mitigations:
Keep access token lifetimes short (minutes to low hours). Accept the refresh token overhead.
Maintain a token blocklist for critical revocation (logout, compromise). This reintroduces state, partially erasing the statelessness benefit, it is a deliberate tradeoff.
Rotate signing keys on a schedule and on suspected compromise.

For API keys (long lived, opaque), JWT is the wrong format. For short lived user access tokens in distributed systems, JWT trades revocation complexity for scale. For monoliths or systems with a single auth gateway, opaque tokens with a fast token info lookup are often simpler.

HTTPS everywhere.

This deserves its own paragraph because it is non negotiable: every API endpoint must be served over TLS. Bearer tokens are credentials; sending them over plain HTTP is equivalent to writing a password on a postcard. Redirect HTTP to HTTPS. Use HSTS  so browsers and clients cache the redirect permanently. Do not expose internal APIs over plain HTTP even on a "private" network, internal traffic is not automatically safe.

Rate limiting and throttling.

Rate limiting caps how often a caller can invoke your API in a time window. Throttling (sometimes used interchangeably, sometimes meaning something slightly different) refers to actively slowing down requests rather than rejecting them. In REST API design, we mostly care about the rejection model: return a well formed error when a caller exceeds their quota.

The correct status code is.

Every response should include a header telling the client when it is safe to retry:

can be a number of seconds (an integer delay) or an HTTP date. The seconds form is simpler and almost universally preferred.

Beyond, proactively exposing rate limit state on every successful response is good API citizenship. Common headers (not standardized, so check what your provider uses or pick a convention and document it):

is typically a Unix timestamp when the current window resets. Some APIs use (seconds until reset) to avoid timezone confusion.

Quota strategies.

Different callers need different limits. A common layered model:
Per IP limits: the outermost defense against anonymous abuse. These are coarse and not a substitute for authenticated limits.
Per API key / per user limits: the main lever. Each API key gets its own bucket. This lets you offer tiered plans (free tier: 100 req/min; paid tier: 10,000 req/min).
Per endpoint limits: expensive operations (full text search, PDF generation, ML inference) often have separate, lower limits than cheap read endpoints.
Burst vs sustained: allow short bursts (token bucket algorithm) but enforce a lower sustained rate. A token bucket of size 200 with a refill rate of 100/minute lets a caller make 200 quick requests, then 100/minute thereafter.

The token bucket and sliding window algorithms are the two most practical:
Token bucket: a bucket holds up to N tokens, refilled at rate R. Each request consumes one token. Bursts are allowed up to the bucket size. Simple to implement, intuitive to explain to API consumers.
Sliding window: counts requests in the last N seconds at any point in time. Smoother than fixed window (which allows a burst at the boundary of every window) but requires more storage per caller.

Bursts drain the bucket fast; the refill rate R is what caps the sustained average.

Scoping permissions to resources.

Least privilege is the core principle: a token should grant access to exactly the resources it needs, and nothing more. In practice this means:
Design scopes before designing endpoints. Know what permission model you want, then make sure every endpoint enforces it.
Scope to resource type and operation level. lets you list and read orders; lets you create and update; is separate if deletion is sensitive.
Never infer scope from role alone. A token may have the admin role but only have scope if that is what the application requested. Role and scope are orthogonal.
Check ownership, not just scope. A token with scope should only read orders belonging to the authenticated principal. Returning other users' orders to an authenticated caller is a broken object level authorization (BOLA) vulnerability, one of the most common REST API security bugs.

Not leaking detail in error responses.

Error messages are a rich source of intelligence for attackers. Design your error bodies carefully:
responses: do not explain why credentials were rejected. "Invalid or missing credentials" is enough. Do not say "user not found" vs "wrong password", that is user enumeration.
responses: do not reveal what resource the caller is not allowed to see. If an order belongs to another user, return rather than, to avoid confirming the order exists.
responses: never include stack traces, SQL errors, or internal service names in production error bodies. Log them server side where you control access.
Validation errors (/): these are fine to be detailed, the caller made a mistake and needs to know how to fix it.

The pattern is: be helpful to legitimate callers (rich validation errors), be opaque to potential attackers (hide resource existence, internal structure, and failure specifics).

A 403 only ever fires after identity and scope are confirmed, ownership failures return 404 instead, so an attacker can't tell "not yours" from "doesn't exist".

The workflow (copy this).

Use this procedure when designing the auth and protection model for a new API (or auditing an existing one):
Identify your client types. Human users via a browser or mobile app? Machine clients (other services, scripts)? Both? The answer determines whether you need OAuth 2.0's delegation flow or simpler API keys, or both.
Choose a token scheme per client type.
Human users via a third party app: OAuth 2.0 Authorization Code flow with short lived access tokens and refresh tokens.
Human users via your own first party app: OAuth 2.0 with PKCE, or a session backed opaque token, avoid long lived tokens in browser storage.
Machine clients: API keys, scoped at issuance, rotatable, with audit logging.
Write the rationale down: "we chose API keys for machine clients because they never need user delegation and we want simple, auditable credentials."
Define your scope set for each resource. For every resource in your API, list at minimum read and write scopes. Add delete or admin scopes if those operations are sensitive enough to warrant separate permission. Name them for clarity. Document what each scope grants.
Map every endpoint to a required scope. A table works well:
Design the 401 and 403 responses. Decide: what goes in the body? What goes in the headers? Write the exact shape you will return. Include on 401. Use the machine readable error format from L07.
Design your rate limit model. For each client tier (unauthenticated, free, paid), specify the limit and window. Pick an algorithm. Decide which endpoints get separate lower limits. Write the exact response shape including.
Pick your rate limit headers. Choose a consistent set of headers for proactive exposure ( or from emerging IETF drafts). Document them.
Verify transport security. HTTPS everywhere. HSTS enabled. Token never in URL.
Audit for information leakage. Walk through every error scenario: does any 4xx or 5xx response leak user enumeration, resource existence, or internal structure? Fix any that do.
Document the auth model in your API reference. Every endpoint should state its required scope. The authentication section should explain token acquisition. Rate limits should be documented per tier.

Produce the artifact.

Below is a worked example for a fictional e commerce API with two resources: Orders and Users. Fill this in or adapt it for your own API.

Pitfalls.

Pitfall: Putting tokens in URLs

looks convenient. It is not. Tokens in URLs appear in server access logs, browser history, Referer headers sent to third parties, and CDN logs. Use the Authorization header. Always.

Fix: move the token to. If you are dealing with a legacy system that requires URL tokens, at minimum use short lived, single use tokens and log them minimally.

Pitfall: Returning 403 when the resource does not exist (for the caller)

If user A requests and order 999 belongs to user B, returning confirms to user A that order 999 exists and they just do not have access to it. That is information leakage, an attacker can enumerate resource IDs.

Fix: return when a resource exists but the caller does not own it. Your authorization check and your ownership check are one combined gate.

Pitfall: Confusing 401 and 403

A with no header, or a when credentials are simply missing, these are protocol violations that confuse API clients and token refresh logic.

Fix: return with when credentials are absent or invalid. Return when credentials are valid but the scope or ownership check fails. If your framework conflates these, override the default behavior.

Pitfall: Long lived access tokens

Issuing access tokens that last days or weeks for convenience eliminates the safety window after compromise. If a token is stolen, you have no recourse until expiry.

Fix: keep access tokens short lived. Use refresh tokens for continuity. Accept the engineering cost, it is the right tradeoff. If your use case genuinely needs long lived machine tokens (API keys), invest in revocation and audit logging to compensate.

Pitfall: No rate limit headers on successful responses

Clients that cannot see how close they are to the limit cannot back off gracefully. They discover the limit by hitting it. This leads to thundering herd retry storms: many clients all hit simultaneously and all retry at the same time.

Fix: emit, and on every successful response. Good clients will throttle themselves before they hit the wall.

Pitfall: Missing or wrong Retry After on 429

A with no forces the client to guess. Many clients implement exponential backoff from zero, fine, but it creates more load than necessary and degrades user experience unpredictably.

Fix: always include. Set it to the actual reset time, not an arbitrary large number. For fixed window rate limits, it is the seconds remaining in the window. For token bucket limits, it is the time until the bucket refills enough for one more request.

Pitfall: A single scope for everything

is not a scope model, it is a bypass. Every token gets everything, which means a compromised token exposes everything.

Fix: design scopes before designing endpoints. Err on the side of more granular scopes. It is easy to issue a combined scope  but impossible to un issue permissions you collapsed together.

Pitfall: Leaking internal detail in 500 errors

Stack traces, SQL error messages, internal service names, and file paths in production error bodies are free reconnaissance for attackers.

Fix: catch all unhandled errors at a top level middleware layer. Log the full error server side with a correlation ID. Return only the correlation ID and a generic message to the client:

Pitfall: Not enforcing HTTPS at the transport layer

Your auth model is irrelevant if tokens travel in plaintext. An HTTP endpoint that "nobody uses" is still a liability.

Fix: redirect all HTTP traffic to HTTPS at the load balancer or ingress. Enable with a long and include subdomains. Never issue API credentials until you have verified TLS is enforced everywhere.

Terms used.

Authentication: The process of verifying who the caller is. Produces an identity (user ID, client ID). Failure becomes 401.

Authorization: The process of verifying what an authenticated caller is allowed to do. Failure becomes 403.

Bearer token: A credential presented on every request in the header. Whoever holds it can use it, transport security is therefore mandatory.

API key: A long lived opaque credential issued to machine clients. Scoped at issuance; must support rotation and revocation.

OAuth 2.0: A delegation framework that lets users grant third party apps access to their resources without exposing their password. Not itself an authentication protocol, it is an authorization delegation protocol.

Authorization Code flow: The OAuth 2.0 flow for server side apps (and public clients with PKCE) where the user authenticates at the auth server, a code is exchanged for tokens by the backend.

PKCE (Proof Key for Code Exchange): An extension to the Authorization Code flow that prevents authorization code interception attacks; essential for public clients (mobile, SPA).

Scope: A string label representing a permission requested and (after consent) granted within an OAuth token. Coarse enough for a consent dialog; fine enough to enforce least privilege.

Access token: A short lived credential used on API calls. Often a JWT. Expires quickly.

Refresh token: A long lived credential used only to obtain new access tokens. Never sent to the API itself.

JWT (JSON Web Token): A signed, self describing token format. Enables stateless verification (no database lookup needed) at the cost of making revocation difficult.

Stateless verification: Verifying a token's authenticity using only a public key and the token itself, no call to a central auth database required.

401 Unauthorized: HTTP status code meaning unauthenticated, credentials are missing or invalid. Must include.

403 Forbidden: HTTP status code meaning authenticated but not authorized, the caller's identity is known but the action is not permitted.

429 Too Many Requests: HTTP status code indicating the caller has exceeded a rate limit.

Retry After: HTTP response header on 429 (and 503) indicating how long the caller should wait before retrying. Value is a number of seconds or an HTTP date.

Rate limiting: Enforcing a cap on how many requests a caller can make in a time window.

Token bucket: A rate limiting algorithm where a bucket holds up to N tokens, refilled at rate R per unit time. Each request consumes one token; bursts are allowed up to bucket size.

Sliding window: A rate limiting algorithm that counts requests in the most recent N seconds at any moment. Smoother than fixed window; avoids boundary bursts.

BOLA (Broken Object Level Authorization): The API security vulnerability where an authenticated caller can access objects belonging to other users by manipulating resource IDs. One of the most prevalent REST API security bugs.

HSTS (HTTP Strict Transport Security): A response header instructing clients to only connect over HTTPS for a specified duration. Prevents protocol downgrade attacks.

Least privilege: The security principle that every token, key, and role should have exactly the permissions it needs and no more.

Going deeper.

The auth model described in this lesson is the foundation, but the specifics of every piece, OAuth endpoint URLs, JWT library APIs, rate limit header names, token lifetime defaults, vary by provider and framework and change over time. Before implementing, go to the current documentation for whatever identity provider or auth library you are using and verify every detail.

What to study next:
OpenID Connect (OIDC): the thin authentication layer built on top of OAuth 2.0. If OAuth 2.0 is about authorization, OIDC adds the id token for user identity. Most modern "login with X" implementations use OIDC under the hood.
OWASP API Security Top 10: a regularly updated list of the most critical API security risks. BOLA (Broken Object Level Authorization) and excessive data exposure are perennially at the top. Read it; it is practical and short.
Token storage security: where and how to store tokens in mobile apps, SPAs, and server side apps each has different tradeoffs and attack surface (localStorage vs httpOnly cookies vs secure storage).

Bridge to L09, Versioning, Evolution, and the Richardson Maturity Model:

Once your API is secured and public, it acquires clients you cannot redeploy. The next rung is about living with that reality: how to evolve an API without breaking existing callers, the major versioning strategies, and how to reduce client coupling so that evolution is possible at all.


Part 13. Versioning Evolution Hateoas.

Versioning, Evolution, and the Richardson Maturity Model.
Evolvability is the senior skill: Real APIs live for years and accumulate clients you can't redeploy, design for change from the start.

Tier: Expert Lesson handle: Pick a real breaking change, write the migration, classify it, choose a versioning strategy with rationale, write the deprecation plan. Then place an existing API on the Richardson Maturity Model and justify the level.

Intuition.

Imagine you published a city transit map. Millions of commuters have memorized the routes. Now the city decides to rename "Central Station" to "Union Square Hub" and split the Green Line into two branches. The commuters holding old maps are stranded, they show up at a platform that no longer exists.

An API is that transit map. Once clients are in production, they have memorized your resource paths, your field names, your status code semantics. Your job is to keep the map useful for new riders without stranding the ones already on the train.

The Richardson Maturity Model (RMM) is the complementary frame. It asks: how far down the REST path has this API actually gone? Leonard Richardson's 2008 model divides the journey into four levels (0, 3), and it gives teams a shared vocabulary for honest conversations, "we're at Level 2, hypermedia is Level 3, here's what that would cost us." Neither level is automatically superior; the model is descriptive, not a report card.

Together, these two ideas, evolvability strategies and RMM, are what separate an API you can maintain for five years from one that collapses under the weight of its own clients.

What's actually happening.

Breaking vs. non breaking changes.

The fundamental question is always: "If I deploy this change and a client does not update, does anything break?" If yes, it's breaking. If no, it's additive (non breaking).

Breaking changes include:
Removing a field from a response body
Renaming a field (user name becomes username)
Changing the type of a field
Changing a field from optional to required in a request body
Removing an endpoint or HTTP method
Changing the meaning of a status code or error shape
Restricting previously accepted input (tightening validation)
Splitting a resource into two (e.g., splits into and )
Changing authentication scheme

Additive (non breaking) changes include:
Adding a new optional field to a response body (clients must ignore unknown fields, this is called the robustness principle or Postel's Law)
Adding a new optional query parameter
Adding a new endpoint
Adding a new HTTP method to an existing resource
Adding a new enum value (with caveats, clients that switch exhaustively on enums will break)
Relaxing validation (accepting more input than before)

The crucial nuance: clients that follow the robustness principle, "be conservative in what you send, liberal in what you accept", make additive evolution safe. JSON clients should ignore unknown fields. If your clients are strongly typed and error on unknown properties, adding a field becomes breaking too. This is why your SDKs and generated clients matter as much as your API contract itself.

Versioning strategies.

There are three main camps. Each trades off differently on discoverability, cacheability, client simplicity, and operational complexity.

URI versioning.

The version is embedded in the path. This is by far the most common approach in practice and the most visible to developers.

Pros:
Immediately obvious in logs, browser bars, curl commands, documentation
Easy to route at the load balancer or API gateway level
Old and new versions can coexist indefinitely on the same host
Copy pasteable URLs work as expected

Cons:
Violates REST's principle that a URI identifies a resource, and are the same user, not different resources
Clients must update base URLs, not just headers
Tempts teams to version at the wrong granularity (everything moves to v2 even if only one endpoint changed)
Can lead to version proliferation if you never sunset old versions

When to use it: Public APIs, developer facing APIs, APIs where discoverability and simplicity for new integrators outweigh REST purity. Stripe, Twilio, and most large platform APIs use URI versioning. It wins on pragmatism.

Header / media type versioning.

Or using a custom header:

The URI stays stable; the version is negotiated via headers.

Pros:
URIs identify resources without version noise, semantically cleaner
Aligns with HTTP content negotiation machinery
Date based versioning (e.g., Stripe's ) gives a finer grained, audit friendly change history
Forces clients to explicitly request versions rather than inheriting them from URL copy paste

Cons:
Harder to test in a browser bar or share as a link
Custom media types  are unfamiliar to most developers
Caching becomes trickier, proxies must vary on the custom header (add or )
Routing logic moves into application code rather than the load balancer

When to use it: Internal APIs, APIs consumed by a sophisticated client team, teams that want strict RFC 7231 alignment, or when you need fine grained versioning granularity (per date rather than per major version).

"Version never", additive evolution.

The third strategy is to never version at all. Every change is additive. Old fields are deprecated in documentation but remain in responses. New fields appear alongside old ones during a transition window. Clients migrate at their own pace.

Pros:
No coordination cost for clients, they keep working until they choose to migrate
No versioning infrastructure needed
Forces disciplined, backward compatible design

Cons:
Requires discipline every single time, one slip and you break clients
Response bodies accumulate cruft over time
Eventually you do need to remove deprecated fields, which requires a deprecation and sunset cycle anyway
Doesn't handle genuinely incompatible changes (you can't rename a field this way, you can only add the new name alongside the old)

When to use it: Teams with a very small number of clients they control, internal microservices, or as a complement to URI versioning (use v2 only for truly fundamental redesigns, use additive evolution for everything else).

Deprecation and sunsetting.

A version strategy is useless without a deprecation lifecycle. The pattern:
Announce deprecation. Communicate through the Deprecation response header (RFC 8594), changelog, developer portal, and direct emails to registered API consumers. Include a sunset date.
Add the Sunset header (RFC 8594) to responses from the deprecated endpoint:
Run both versions in parallel for the migration window (typically 6, 18 months for public APIs; shorter for internal).
Monitor adoption. Track traffic by version. Don't sunset while significant traffic remains.
Communicate again as the sunset date approaches, 90 days, 30 days, 7 days.
Return 410 Gone (not 404) from sunset endpoints. This signals intentional removal vs. a missing resource.

The endpoint moves through exactly one state at a time, and the header changes are what tell clients which state it's in.

HATEOAS and hypermedia.

HATEOAS stands for Hypermedia As The Engine Of Application State. It is the defining characteristic of Richardson Maturity Model Level 3 and the most misunderstood concept in REST.

The core idea: instead of clients hardcoding URLs and knowing which HTTP operations are valid at each state, the server tells them, through links embedded in responses.

Compare two versions of an order response.

Level 2 (no hypermedia):

The client has to know: "If status is pending, I can POST to /orders/123/cancel or POST to /orders/123/confirm." That knowledge is baked into the client. If you ever change those URLs or add a new state machine transition, every client breaks.

Level 3 (HATEOAS):

Now the client discovers available transitions at runtime. If an order is already confirmed, the server simply omits the confirm link, no client side guard needed. If you change to as a top level resource, the href changes in the response and clients follow it automatically.

In Level 2 the transition logic lives in the client's head, in Level 3 it lives in the response.

Link relations standardize what links mean. IANA maintains a registry of standard link relations: self, next, prev, first, last, related, describedby, and many others. You can also define your own using URIs as relation names.

Common hypermedia formats:
HAL (Hypertext Application Language): links and embedded keys, the most widely adopted, minimal overhead
JSON:API: opinionated, includes links, relationships, and included resources, verbose but comprehensive
Siren: actions alongside links, good for form like interactions
JSON LD / Hydra: semantic web approach, powerful but complex

In practice, most teams adopt HAL style links without the full spec formality. That's pragmatic Level 3.

The Richardson Maturity Model.

Leonard Richardson's model describes four levels of REST compliance. Roy Fielding's original REST dissertation describes the full architectural style; Richardson's model maps practical API designs to how close they get to it.

Level 0, The Swamp of POX (Plain Old XML/JSON).

HTTP is used as a transport tunnel for a remote procedure call protocol. One endpoint, one verb (almost always POST), the operation name is in the body.

SOAP APIs and many early XML RPC systems live here. The URL carries no semantic meaning. HTTP status codes are often ignored, everything returns 200, errors are in the body. Caching is impossible because you can't tell GET from POST at the HTTP layer.

Level 1, Resources.

Multiple URLs, each representing a distinct resource. But still only one HTTP method (typically POST for everything).

Progress: URIs now carry meaning. Regression: HTTP verbs still don't.

Level 2, HTTP Verbs.

The level where most "REST APIs" actually live. Multiple resources and correct use of HTTP verbs. GET is safe and idempotent, PUT/PATCH for updates, DELETE for deletion, correct status codes.

You get caching (GET responses can be cached), meaningful retries (idempotent methods can be safely retried), and standard tooling that understands HTTP semantics. This is where the benefits of HTTP start materializing. Most modern REST APIs stop here.

Level 3, Hypermedia Controls.

Level 2 plus HATEOAS. Responses include links that drive client navigation and surface available state transitions. Clients discover the API at runtime rather than hardcoding knowledge of it.

This is what Roy Fielding says REST actually requires. Most APIs marketed as RESTful are Level 2. That's not necessarily wrong, Level 3 has real costs (response size, client complexity, caching implications of dynamic links), but it's worth being honest about where you are.

The RMM is a descriptive tool, not a goal. "We should be Level 3" is not automatically a good argument. The question is: what client coupling problems do we have, and would hypermedia links solve them at acceptable cost?

Each level is a superset of the one before it, Level 2 still needs distinct resource URLs, Level 3 still needs correct verbs.

The workflow (copy this).

This lesson has two deliverables. Work through them in order.

Part A: Write a breaking change migration.

Step 1, Identify the breaking change.

Pick a concrete field rename, resource split, or type change from an API you're familiar with (or use the worked example below). Write down exactly what is changing and why, the business reason matters because it affects how long you can delay sunsetting.

Step 2, Classify the change.

Ask: "If a client sends the old request / reads the old response and I deploy this change, what breaks?" Enumerate every breakage. Then ask: "Is there any additive path to this change, or is a version boundary unavoidable?"

Step 3, Choose a versioning strategy and justify it.

Consider:
How many external clients do you have?
Do you control the clients?
Is this a one time large redesign or a routine incremental change?
What is your team's operational capacity to run parallel versions?

Write down your strategy choice and one paragraph of rationale.

Step 4, Design the migration path.

Sketch the parallel field approach if doing additive evolution, or the v2 endpoint design if doing URI versioning. Write the actual JSON diff, what does the old response look like, what does the new one look like?

Step 5, Write the deprecation plan.

Include: announcement date, migration window duration, sunset date, how you'll signal deprecation in responses (headers), what you return after sunset (410), and what triggers you'll monitor.

Part B: RMM audit of an existing API.

Step 1, Pick an API you've built or worked with.

It can be a side project, a work project, or a public API you've consumed. You just need to know its actual behavior.

Step 2, Audit against each RMM level.

For Level 0 becomes 1: Do URIs represent distinct resources, or is there one monolith endpoint?
For Level 1 becomes 2: Are HTTP verbs used semantically? Are status codes meaningful (not everything 200)?
For Level 2 becomes 3: Are there links in responses? Do responses surface available transitions?

Step 3, Assign a level and write the justification.

"This API is at Level 2 because." is the deliverable. If it's between levels, say so: "Mostly Level 2 but violates it by returning 200 for errors."

Step 4, Identify the highest value next step.

What single change would move the API closest to the next level? Is it worth doing? State whether you'd actually pursue it and why.

Produce the artifact.

Worked example: splitting name into first name + last name.

The change: The endpoint returns as a single string. The product team needs first name and last name as separate fields for a new localization feature.

Step 1, Classification:

This is a breaking change. Existing clients that read name will find the field absent if we remove it. Clients that send name in POST/PUT bodies will fail validation if we make first name and last name required. However, it has an additive migration path: we can add the new fields alongside the old one during a transition window.

Step 2, Strategy choice: Additive evolution with eventual field removal.

Rationale: We have roughly 40 clients, 12 of which are internal and 28 of which are external partners. The change is isolated to one resource. A full URI version bump (v2) would require every client to update their base URL and retest their full integration, which is disproportionate to the scope of this change. Instead, we will use additive evolution: add first name and last name alongside name for 12 months, then remove name with a 90 day notice period. The removal of name will then require a coordinated deprecation announcement.

Step 3, Migration path:

Phase 1 (deploy immediately, no client changes needed):

Phase 2 (after migration window, name removed):

For request bodies (POST /users, PUT /users/ id ), both forms accepted during migration window:

Server normalization logic during migration: if name is sent and first name/last name are absent, split on the first space. Document this fallback behavior and its known limitations (two word names only).

Step 4, Deprecation plan:

Worked example: RMM audit of a typical order management API.

The API: An order management API for a small e commerce platform with endpoints for orders, products, and customers.

Level 0 becomes 1 check:
Orders, distinct resources. Pass.
Products, distinct. Pass.
No single monolith endpoint. Clears Level 1.

Level 1 becomes 2 check, 200 on success, 400 on bad filter param. Good., implemented. Good., replaces order. Good., returns 201 with Location header. Good., returns. 200 with. Fail. This should be 404.
Cancel action: with body. Fail. This is a Level 1 pattern hiding inside what is otherwise a Level 2 API. Should be or with.

Level 2 becomes 3 check:
No links in any response.
No Link response headers.
Client must know that a pending order can be cancelled but a shipped order cannot, this guard is in the client code, not surfaced by the server. Does not clear Level 2.

Verdict: Level 2 with two violations.
Error responses return 200 instead of 4xx, easy fix, high value for caching and tooling.
Cancel action uses body encoded verb instead of a distinct resource or PATCH, breaks idempotency guarantees.

Highest value next step: Fix the 200 for errors pattern first. It costs almost nothing, it fixes every HTTP cache and monitoring tool that looks at status codes, and it's a correctness issue not a style issue. The Level 3 HATEOAS work is appealing but expensive, defer it unless client coupling is causing real maintenance pain.

Pitfalls.

Pitfall 1: Treating "we've never broken clients" as "our changes are always non breaking."

Teams often add an enum value to a status field and call it additive. Clients that use exhaustive switch statements (common in typed languages) will throw on an unknown value. Document your enum extensibility policy explicitly: "clients MUST treat unknown enum values as a forward compatibility signal and handle them gracefully (e.g., treat as 'unknown')."

Fix: State your extensibility contract in your API docs. Consider adding an explicit unknown or other value to every enum and documenting that new values may appear. Add a note in generated SDK docs.

Pitfall 2: URI versioning the entire API when only one endpoint changed.

When teams version at the API level, every client has to retest everything, even the 95% of endpoints that didn't change. This creates an enormous adoption tax.

Fix: Consider resource level versioning if your framework supports it, or design v2 to include only the changed resources and redirect unchanged ones. Better: use additive evolution for incremental changes and reserve major version bumps for fundamental redesigns.

Pitfall 3: Sunsetting without monitoring actual usage.

Setting a sunset date and then discovering, on that date, that three critical partners are still using the old version is a very bad day.

Fix: Before sunsetting, pull traffic analytics by version and by client (use API key or OAuth client id). Identify the long tail. Reach out to them directly. Do not sunset until traffic is negligible or you've gotten explicit sign off from identified holdouts.

Pitfall 4: Conflating RMM level with REST quality.

Teams sometimes pursue Level 3 as a prestige goal. Hypermedia links have real costs: larger payloads, more server computation to assemble them, more client code to follow them, and cache invalidation complexity when link hrefs are dynamic.

Fix: Ask the concrete question: "What client coupling problems would HATEOAS solve for us?" If the answer is "none that are causing pain," stay at Level 2. The RMM describes what you have, not what you must aspire to.

Pitfall 5: Forgetting that the Vary header is required when using header based versioning.

If you version via Accept or a custom header, and a CDN or proxy is in front of your API, the proxy will serve the cached v1 response to a v2 client unless you tell it to vary its cache key on that header.

Fix:

Include this on every response when using header based versioning. Verify your CDN honors Vary, not all do.

Pitfall 6: 404 instead of 410 on sunset endpoints.

Returning 404 after sunsetting tells clients "this resource doesn't exist at this URL", which might mean a typo. 410 Gone says "this resource existed here and was intentionally removed." The semantic difference matters for monitoring and client diagnostics.

Fix: Return with a body that explains where the replacement lives.

Pitfall 7: HATEOAS links that are never actually followed by any client.

Teams implement links in responses but never build client tooling to use them. The links become documentation that drifts out of sync, carrying the costs of hypermedia with none of the benefits.

Fix: Either build the client to follow links and remove hardcoded URLs, or don't implement HATEOAS. A Level 2 API maintained honestly is better than a Level 3 API with vestigial links nobody follows.

Terms used.

Breaking change, A change to an API that causes existing clients (without modification) to fail, return incorrect results, or behave differently than before.

Additive change (non breaking), A change that adds new fields, endpoints, or parameters without altering existing behavior. Safe under the robustness principle.

Robustness principle (Postel's Law), "Be conservative in what you send, liberal in what you accept." In REST, clients should ignore unknown response fields; servers should accept reasonable variants of expected input.

URI versioning, Embedding the API version in the path.

Header versioning, Expressing the API version in a request header ( or ) while keeping URIs stable.

Additive evolution, A versioning strategy that avoids version bumps entirely by making only backward compatible changes over time.

Deprecation, The public announcement that a field, endpoint, or version will be removed at a future date, with a migration path provided.

Sunset, The date on which a deprecated feature is actually removed. Communicated via the RFC 8594 Sunset response header.

Sunset header, An HTTP response header (RFC 8594) that signals when a deprecated resource will cease to exist.

Deprecation header, An HTTP response header (RFC 8594) that signals a resource is deprecated: or a date string.

410 Gone, HTTP status indicating a resource was intentionally and permanently removed (as opposed to 404 Not Found, which may be transient).

HATEOAS, Hypermedia As The Engine Of Application State. A REST constraint in which the server embeds links in responses to surface available transitions, reducing client coupling to hardcoded URLs and operation knowledge.

Hypermedia, Media type content that contains links to other resources or actions. HTML with tags is the original example; JSON hypermedia uses links or similar.

Link relation, The semantic meaning of a hypermedia link (e.g., self, next, cancel, ). Standardized relations are in the IANA Link Relations registry.

HAL, Hypertext Application Language. A minimal JSON hypermedia format using links for links and embedded for inline related resources.

Richardson Maturity Model (RMM), A four level model (0, 3) describing how fully an API exploits HTTP's architecture: Level 0 (single endpoint), Level 1 (resources), Level 2 (HTTP verbs and status codes), Level 3 (hypermedia controls).

Level 0, HTTP as a tunnel for RPC. One endpoint, one verb, operation in the body.

Level 1, Multiple resources (distinct URLs), but verbs still not semantically used.

Level 2, Resources plus correct use of HTTP verbs and status codes. Where most "REST APIs" live.

Level 3, Level 2 plus HATEOAS: links embedded in responses drive client navigation and surface state transitions.

Vary header, An HTTP response header that tells caches which request headers must match for a cached response to be reused. Critical for header based versioning.

Enum extensibility, The API contract guarantee (or lack thereof) about whether new enum values may appear in future responses. Clients that handle unknown enum values gracefully enable additive evolution of enumerations.

Going deeper.

The Deprecation and Sunset headers: Read RFC 8594 directly, it's short and precise, and the exact header format matters. Many API gateways (Kong, AWS API Gateway, Apigee) have built in support for injecting these headers at the gateway layer without touching application code.

HAL specification: The HAL spec at stateless.co is minimal and worth reading in full. The HAL Browser and related tooling can make Level 3 APIs self navigable in a browser, a compelling demo for stakeholders.

Semantic versioning for APIs: The semver.org spec was written for libraries, but the breaking/non breaking distinction maps directly. Reading it clarifies the vocabulary even if your API uses date based versioning.

Stripe's versioning model: Stripe's engineering blog has detailed posts on how they manage hundreds of API versions with a single codebase. Their date based versioning with per account pinned versions is one of the most sophisticated real world implementations.

Roy Fielding's dissertation, Chapter 5: The source of REST. Chapter 5 is where HATEOAS and the uniform interface constraints live. It's academic but readable, and it will recalibrate your sense of what "REST" actually means vs. what the industry calls "REST."

Next rung (L10): L10 covers OpenAPI, API governance, and knowing when REST is the wrong tool entirely, including when GraphQL or gRPC would serve your clients better. The bridge from this rung: once you can articulate what level your API is at and what your versioning strategy costs, you're ready to put that in a machine readable contract (OpenAPI) and defend the paradigm choice in a design review.


Part 14. Openapi Governance When Not Rest.

OpenAPI, API Governance, and Knowing When REST Is Wrong.
The API as a product: A governed spec drives docs, clients, and consistency; knowing which paradigm to pick is the architect's real job.

Tier: Master Lesson handle: Produce a one page API design guideline document anchored to an OpenAPI spec excerpt, and write a short decision memo choosing REST vs GraphQL vs gRPC for two concrete scenarios with explicit tradeoff reasoning.

Intuition.

Imagine a city's electrical grid. In the early days, every building owner ran their own generator, picked their own voltage, and wired things however they liked. It worked, until you needed to connect buildings, share power across blocks, or bring in a new contractor who had to re learn the local quirks from scratch. The moment electricity became infrastructure, someone had to standardize voltage, plugs, safety codes, and inspection procedures. Those standards did not eliminate engineering judgment, they freed engineers to focus on higher level problems because the boring stuff was settled.

Your API is the same story. A single team can get away with informal conventions. Five teams writing endpoints against the same platform cannot. When the fourth team ships instead of, clients break, linters miss it, and someone on team three files a bug. A governed API, one where the spec is the contract, the style guide is enforced by tooling, and the deprecation policy is written down, is infrastructure. It lets many authors stay coherent without a committee meeting every time someone adds a field.

The other half of this rung is the architect's honest question: should this even be REST? REST is one tool. GraphQL is another. gRPC is a third. Senior engineers pick the right tool; junior engineers pick the familiar one. The decision memo you write in the artifact section forces you to reason about tradeoffs out loud, which is what interviewers and tech leads actually want to see.

What's actually happening.

OpenAPI: spec first vs code first.

OpenAPI (formerly Swagger) is a language agnostic YAML or JSON document that describes your API's endpoints, request/response shapes, authentication, and documentation in a machine readable format. That machine readability is the whole point: the same spec file can generate:
Reference documentation (Swagger UI, Redoc, Stoplight)
Client SDKs in a dozen languages (openapi generator, kiota)
Server stubs so a team can start a new service from the contract
Mock servers so frontend teams do not block on backend completion
Contract tests that fail the CI build if the live server drifts from the spec
Style linting (Spectral, vacuum) that flags camelCase field names when your org standard is snake case

There are two philosophies for getting to an OpenAPI document:

Code first means you write implementation code, annotate it (with decorators, comments, or framework hooks), and generate the spec from those annotations. FastAPI and Spring Boot do this well. The spec stays in sync automatically because it is derived from the code. The risk: if the annotations are messy, the spec is messy, and the spec is what third party clients read.

Spec first (design first) means you write the YAML first, review it like a design document, and then generate server stubs and client SDKs from it. The spec is the source of truth; code is the artifact. This is harder to maintain discipline around, it is easy to implement something slightly different and not update the spec, but it forces API design to be deliberate. Teams building public APIs or APIs that multiple consuming teams depend on almost always end up spec first.

In practice, most mature platforms start code first for velocity and migrate toward spec first as the API becomes load bearing infrastructure. The important thing is that a single canonical spec exists, is versioned, and is tested against the live service.

What an OpenAPI document contains.

At the top level a spec has:
openapi, the spec version (e.g., )
info, title, version, description, contact
servers, base URLs for production, staging, sandbox
paths, the actual endpoint definitions
components, reusable schemas, responses, parameters, security schemes
security, global default security requirements

Each path entry describes one or more HTTP operations. Each operation has parameters (path, query, header, cookie), a request body with a schema, and a set of possible responses, each with its own schema. Schemas are JSON Schema (in 3.1, full JSON Schema; in 3.0, a subset).

The power comes from $ref, you define a UserResponse schema once in and reference it from twenty endpoints. Change the schema once, and every endpoint that references it is updated.

Style linting and governance.

Style linting is automated style guide enforcement over the spec. Tools like Spectral let you write rules like:
All paths must use
All responses must reference a schema
The description field is required on every operation
Error responses must use the org standard shape
No inline schemas in responses, everything must be a $ref

These rules run in CI. A pull request that introduces a new endpoint must pass the linter before merge, just like unit tests. This is how many author consistency works at scale: you do not rely on code review catching every naming deviation; you make violations fail the build.

API governance at the platform level.

Linting is necessary but not sufficient. Governance also means:

A written API design guide. Not a wiki page that one engineer maintains, a versioned document that teams cite, that has examples, and that explains the why behind each convention. The one page version you produce in the artifact section is a minimal version of this.

A design review process. New APIs, or breaking changes to existing ones, go through a lightweight review before implementation. The reviewer is not a gatekeeper, they are checking for consistency with the platform contract. This catches problems at the cheapest moment: before the code is written.

A deprecation policy. Endpoints do not disappear overnight. The policy says: we announce deprecation via a Deprecation response header and sunset date (the IETF Sunset header is a real standard; verify current status in docs), we maintain deprecated endpoints for a stated period (six months, a year), and we remove them on the announced date. This lets client teams plan. Without a policy, every removal is a crisis.

An endpoint is in exactly one of these states, and the sunset date is the only thing allowed to move it forward.

A changelog. Machine readable (keep a CHANGELOG.md with a consistent format) and communicated to consuming teams. Breaking changes get a migration guide.

Webhooks and server push in a REST platform.

REST is request driven: the client asks, the server answers. But many real use cases are event driven: the server needs to push state changes to clients. For a REST platform, the standard solution is webhooks, the client registers a callback URL, and the server sends HTTP POST requests to that URL when events occur.

A well governed webhook system needs:
A subscription management API
A defined event envelope with a consistent shape (event type, timestamp, payload, delivery ID)
Signature verification (HMAC over the payload with a shared secret, sent as a header) so clients can reject spoofed requests
Retry logic with exponential backoff on delivery failure
A delivery log API so clients can inspect failed deliveries
An explicit event catalog in the spec or docs

The client registers once, then the server pushes events out of band, signing each one so the client can reject spoofed requests.

OpenAPI 3.1 added a first class webhooks section in the spec document so you can document the shape of the payloads your server will send, not just the endpoints clients call.

The Richardson Maturity Model as a vocabulary.

Rung 9 introduced the Richardson Maturity Model. At the master tier you use it as a communication tool in governance: when a new team ships an API, you can say "this is level 1, you have resources but you are not using HTTP methods correctly" and the team understands immediately. The model also sets expectations for the platform: "our baseline is level 2; hypermedia is optional but recommended for discovery APIs."

Paradigm selection: the architect's real job.

This is where the lesson earns the "Master" tier label. REST, GraphQL, and gRPC each solve a real problem. Picking the wrong one costs months of retrofitting. Here is the durable model for the decision:

REST shines when:
Resources map cleanly to URLs (CRUD heavy domains)
The API is public or consumed by third parties, HTTP is universal, REST is the lowest friction interoperability story
Caching matters, HTTP caching infrastructure works out of the box
The consumer base is heterogeneous (browsers, mobile, CLI tools, partner integrations)
Simple operational model, HTTP is easy to debug, load balance, and monitor

GraphQL shines when:
Clients have very different data needs for the same underlying resource (a mobile client needs 3 fields; a dashboard needs 30)
Over fetching and under fetching are real pain, the client driven query model eliminates both
The product team iterates UI frequently and does not want to coordinate backend changes for every new view
The schema doubles as documentation and type checking for frontend teams
You have a complex graph of interconnected types and the client needs to traverse relationships flexibly

GraphQL's costs (be honest about these):
Caching is harder, POST to a single endpoint breaks URL level HTTP caching; you need client side or CDN level query caching
Authorization is more complex, field level access control is harder than endpoint level
N+1 query problems require DataLoader patterns
Tooling for rate limiting and observability is less mature than REST
A bad query can accidentally ask for an enormous response; depth and complexity limits are necessary

gRPC shines when:
Service to service communication inside a data center or private network
Low latency and high throughput matter, binary protobuf encoding is smaller and faster to serialize than JSON
Bi directional streaming is needed (real time feeds, long lived connections)
Strong typing across service boundaries is valuable, the file is a strict contract
You control both client and server (gRPC is not universal; browser support requires gRPC Web or a transcoding proxy)

gRPC's costs:
Not human readable, debugging requires tooling (grpcurl, Postman gRPC, Buf Studio)
Browser support is limited without a proxy layer
Schema evolution requires care with field numbering in protobuf
Operational complexity, you need to manage proto files, code generation pipelines

The decision framework in plain language:

Ask three questions in order:
Who are the clients? Public/third party/browser becomes REST almost always. Internal services becomes gRPC is worth evaluating. Mobile with complex views becomes GraphQL is worth evaluating.
What is the data model? Resource shaped CRUD becomes REST. Graph of interconnected types with variable client needs becomes GraphQL. Typed method calls on services becomes gRPC.
What are the operational constraints? Caching critical becomes REST. Latency and throughput critical in a controlled network becomes gRPC. Developer velocity and flexible queries becomes GraphQL.

The answers rarely all point the same way. That is fine, the memo articulates which tradeoffs you are accepting.

Three independent questions, each casting a vote, the memo weighs the votes rather than expecting them to agree.

The workflow (copy this).

Step 1: Establish the spec as the source of truth.
Pick spec first or code first. Document the choice. If code first, add a CI step that generates the spec and commits it; if the generated spec differs from the committed one, the build fails. If spec first, add a contract test that hits the live service and validates it against the spec.

Step 2: Write the design guide.
One page. Cover: naming conventions, error format, pagination contract, versioning strategy, auth defaults. This is the document new teams read before designing endpoints. Version it like code.

Step 3: Instrument a linter.
Add Spectral (or equivalent) to CI. Start with the built in oas ruleset. Add org specific rules one at a time; do not add 40 rules on day one or teams will disable the linter. Prioritize: naming, required descriptions, error shape.

Step 4: Define the deprecation policy.
Write it down: notice period, Deprecation header, sunset date, removal process. Add a linter rule that flags endpoints with a marker but no extension.

Step 5: Design the webhook system (if needed).
Define the subscription API, the event envelope schema, and the signature verification scheme. Document the event catalog in the spec using the webhooks section. Add delivery retry behavior to the runbook.

Step 6: Make the paradigm selection.
For any new initiative, write a one page decision memo. State the use case, list the three or four decision relevant tradeoffs, name the winner and what you are accepting by not choosing the alternatives.

Step 7: Generate everything from the spec.
Docs: point your doc host at the spec. Client SDKs: run the generator in CI on spec changes. Mock server: stand one up for frontend teams from day one. Contract tests: run on every deployment.

Produce the artifact.

Artifact A: One page API design guideline (Acme Corp).

Artifact B: OpenAPI spec excerpt anchored to the guidelines.

Artifact C: Decision memo for two concrete scenarios.

Pitfalls.

Pitfall 1: Treating OpenAPI as documentation, not the contract.
Teams write the spec after the fact, from the implementation, without testing that the spec matches. The spec drifts. Clients trust the spec. Things break.
Fix: Run contract tests (Dredd, schemathesis, or a custom harness) on every deployment that hit the live service and validate responses against the spec. Make spec drift a CI failure, not a documentation problem.

Pitfall 2: A style guide nobody reads because it lives in a wiki.
Style guides written in Confluence accumulate dust. New engineers do not know they exist. Existing engineers do not update them when conventions evolve.
Fix: Version the style guide as code in the API repository. Link to it from the README and from the linter error messages. When a Spectral rule fires, the error message should include a link to the relevant section: "See API Guidelines §Naming."

Pitfall 3: Adding too many linter rules too fast.
A well intentioned governance team adds 60 rules on day one. Teams find the linter noisy, disable it locally, and stop trusting it.
Fix: Ship with five rules that catch the most consequential violations (missing descriptions, wrong error format, unauthenticated endpoints). Add rules incrementally as pain points emerge. Every new rule should have a clear rationale.

Pitfall 4: Choosing GraphQL because it is fashionable.
GraphQL solves over/under fetching and graph traversal problems. If your API is CRUD over five resource types and all consumers need roughly the same data, GraphQL adds complexity without benefit.
Fix: Before adopting GraphQL, list the concrete problems you are solving. If you cannot articulate "clients need X but REST would force us to Y," REST is probably fine.

Pitfall 5: Choosing gRPC for a public API.
gRPC requires HTTP/2, proto tooling, and code generation. Browser support without a proxy is limited. Partners and third parties will ask for REST or at minimum an HTTP/JSON transcoding layer.
Fix: gRPC is for internal service meshes. If the API will be consumed by external parties, REST (or GraphQL for the graph cases) is the right default. If you need gRPC internally and REST externally, a transcoding proxy (grpc gateway, Cloud Endpoints) can bridge them, verify current tooling options against current docs.

Pitfall 6: No deprecation policy means every removal is a fire drill.
Without a stated notice period, removing an endpoint requires hunting down every consumer, negotiating migration timelines, and inevitably someone's integration breaks in production.
Fix: Write the policy before you ship the first public endpoint. State it in the style guide. Enforce it with a linter rule that flags missing Sunset dates on deprecated endpoints.

Pitfall 7: Webhooks without signature verification.
A webhook receiver that does not verify the HMAC signature will process any POST from anyone who knows the URL. This is a real attack surface.
Fix: Always sign webhook payloads and document the verification procedure. Make the X Acme Signature header required in the spec. Provide reference verification code in the docs.

Pitfall 8: Generated clients treated as an afterthought.
If SDK generation is manual and infrequent, clients get out of date. Developers stop trusting the generated client and write hand rolled HTTP calls, defeating the point.
Fix: Generate clients in CI on every spec change. Publish them to a package registry automatically. Make the generated client the official, supported way to call the API.

Terms used.

OpenAPI, A language agnostic specification format (YAML or JSON) for describing REST APIs, including endpoints, schemas, authentication, and documentation. Supersedes the Swagger specification.

Spec first (design first), An API development approach where the OpenAPI spec is written and reviewed before implementation begins; code is generated from the spec.

Code first, An approach where the spec is derived from annotations in the implementation code; the spec is an output of development, not an input.

Spectral, An open source JSON/YAML linter that can enforce custom rule sets over OpenAPI documents. Used for API style governance in CI pipelines.

Contract test, A test that verifies a live service's responses conform to a stated spec or contract, distinct from unit or integration tests.

$ref, A JSON Reference pointer used in OpenAPI to reuse schema definitions from the components section.

Webhooks, An event delivery mechanism where the server sends HTTP POST requests to a client registered callback URL when events occur, as opposed to the client polling for updates.

HMAC SHA256, A message authentication code algorithm used to sign webhook payloads so receivers can verify authenticity.

GraphQL, A query language and runtime for APIs where clients specify exactly the data they need. Operates over a single endpoint; suited to graph shaped data with heterogeneous consumer needs.

gRPC, A high performance RPC framework using HTTP/2 and Protocol Buffers (protobuf) for transport and schema. Suited for typed, low latency service to service communication.

Protocol Buffers (protobuf), Google's binary serialization format, used as the schema and encoding layer for gRPC. More compact and faster to parse than JSON.

Over fetching, Receiving more data from an API than the client needs; wasteful in bandwidth constrained contexts. A motivator for GraphQL adoption.

Under fetching, Receiving too little data from a single API call, requiring multiple round trips to assemble a complete view. Also a GraphQL motivator.

N+1 problem, In data fetching: loading a list of N items and then making N additional requests to fetch a related resource for each. Solved by batching (DataLoader in GraphQL, join queries in REST).

DataLoader, A batching and caching utility pattern (popularized by Facebook's reference implementation) that aggregates multiple individual data load requests into a single batch query.

Deprecation policy, An org level agreement specifying how long deprecated APIs remain available, how removal is announced, and what migration support is provided.

Sunset header, An HTTP response header  indicating when a deprecated endpoint will cease to be available. Referenced in IETF standards; verify current status.

Richardson Maturity Model, A scale from Level 0 to Level 3 characterizing how fully an HTTP API uses REST constraints (Level 3 includes hypermedia/HATEOAS).

buf.build, A schema registry and tooling platform for Protocol Buffers, providing linting, breaking change detection, and code generation for gRPC projects. Verify current feature set against docs.

Going deeper.

The canonical next steps from this rung branch in three directions based on what you will build:

For OpenAPI and governance: Read the OpenAPI 3.1 specification directly (the spec itself is readable and precise). Study the Spectral rule writing guide to understand how to encode your org's conventions as code. Look at real public API design guides from Stripe, Twilio, and Adyen, these are published and represent years of production learning.

For GraphQL: The GraphQL specification at graphql.org is the ground truth. Study the Apollo Federation architecture if you need GraphQL across multiple backend services. Study the Relay specification for pagination conventions, even if you do not use Relay client side, the conventions are sound.

For gRPC: Read the Protocol Buffers Language Guide (proto3) and the gRPC documentation. Study buf.build for schema registry and breaking change detection. The Google Cloud APIs Design Guide (published publicly) shows how Google governs a large gRPC based platform.

The bridge to what comes after this series: This ten rung guide covered the design of an individual API and eventually the governance of a platform of APIs. The adjacent domain is distributed systems design, how services that expose these APIs coordinate, handle failures, maintain consistency, and scale. The concepts from this guide (idempotency, ETags, statelessness, event delivery) recur there, but at the system level rather than the endpoint level. That is the next ladder to climb.


Part 15. Debug.

REST, Designing HTTP APIs: Debugging at Staff Level.
HTTP APIs fail in a small number of characteristic ways, and almost every one of them is diagnosable if you look at the layers in the right order. This is that order.

The good news about debugging HTTP is that the thing you're debugging is text on a wire, method, path, headers, status, body. The bad news is that between your application code and that wire sit a browser, a CORS policy, one or more caches, a load balancer, and a reverse proxy, each of which can silently rewrite the request or answer it before your code ever runs. Staff level debugging in this domain is mostly about disciplined layer isolation: proving which of those layers the fault lives in, before you start reading application code. This page assumes the vocabulary in./concepts.md and the instruments in./tools.md.

How this layer fails.

The failure modes here are specific to HTTP APIs, not generic "the code is wrong." Learn to recognize them by shape:
The status code lies. The single most common REST specific failure: an endpoint returns with an error inside the body, or returns for both "resource doesn't exist" and "you're not allowed to see it," or returns for what is actually a client mistake. Clients build retry logic, alerting, and caching on the status code, when it lies, everything downstream makes the wrong decision. A with an error body means every cache and monitor thinks the call succeeded.
A layer answered before your code did. A, a redirect, a from the rate limiter, a from the proxy's body size limit, a cached from the CDN, these can all come from the load balancer, CDN, or reverse proxy without your application ever seeing the request. Your app logs show nothing because your app never ran. This is why "the server is broken but there's no log line" is a classic REST symptom.
CORS rejection masquerading as a broken endpoint. The frontend reports "the API call fails," but the actual failure is the browser's preflight OPTIONS request being rejected, or the response missing the headers, so the browser blocks a response that actually arrived fine. The endpoint works perfectly from curl and fails only in the browser.
Content negotiation mismatch. Client sends, server can only produce something else and returns, or worse, ignores the header and returns the wrong format with a. Or the client POSTs a body with the wrong (or missing) and the server silently parses it as empty. The bug hides in a header, not the body.
The lost update. Two clients read a resource, both modify it, both PUT it back, the second write silently overwrites the first with no error (rung 6 of./concepts.md). There is no exception, no, no log line; the data just quietly becomes wrong. Invisible without ETag/ concurrency control in place.
The duplicate side effect. A POST that charges a card or creates an order succeeds on the server, but the response is lost to a network blip, so the client retries and does it twice. Non idempotent operations without idempotency keys turn every network hiccup into a data integrity bug (rung 7).
Pagination drift and missing/duplicated rows. Offset based pagination over a collection that's being inserted into returns the same row on two pages, or skips one entirely, because the offsets shifted between requests. The bug only appears under concurrent writes and looks like "records randomly go missing."
Auth boundary confusion. (who are you?) and (I know who you are, you can't do this) get conflated; a resource ownership check is missing so user A can read user B's data by guessing an ID (broken object level authorization); an expired token reads as a generic failure. The security relevant bugs of this domain almost all live at this boundary.
Serialization edge cases in the representation. A large integer silently loses precision because it went through a floating point path; a null field versus an omitted field breaks a client that distinguished them; a date in the wrong format or timezone. These are contract bugs, the wire format doesn't match what the consumer parses (rung 4).

The triage sequence, the first 15 minutes.

The order matters because each step is cheaper than the next and rules out an entire layer. Do not skip ahead to reading application code, that's the last resort here, not the first.

1. Read the exact status line and headers, from ground truth. Hit the endpoint with curl (or pull the failing request out of DevTools). The status code + headers tell you which layer answered before you read a single line of body. A, or a Via//Server header pointing at a CDN means a cache, redirect, limiter, or proxy handled this, not your app. You've just located the layer. Reading the body first is the classic junior mistake: the body is the representation, the contract is in the status and headers.

2. Establish where the response came from. Compare curl from your shell against the failing client (browser/mobile). If curl succeeds and the client fails, the fault is in the client specific layer, CORS, cache, cookies, an added header, and you've cut the problem in half without touching server code. If curl also fails, the fault is server side and reproducible; carry the exact curl command forward as your unit of investigation.

3. Check the server access log for this request. Using the correlation/request ID (you set this up per./tools.md, right?), find the request in the origin's access log. Two outcomes, both diagnostic: the request is there with a status, now you know your app ran and produced this, so it's an application/data bug, or it isn't there at all, which means a layer in front (LB, CDN, WAF, proxy) answered it and your app never saw it. This single check partitions "my code" from "the infrastructure in front of my code."

4. Only now, follow it inward. If and only if the log confirms your application handled the request, move to application logs, traces, and the data layer. By this point you've spent maybe ten minutes and eliminated three entire layers, so you're reading the right code instead of guessing.

The discipline is: status/headers becomes client vs shell becomes server saw it or not becomes application code. Each step is fast and each rules out a layer. Jumping straight to application code means you might spend an hour debugging code that never even ran.

Localizing the fault, cutting the search space in half.

Bisection in this domain isn't about (though that still applies to regressions), it's about bisecting the request path and the request itself.
Bisect the network path with curl from different vantage points. Run the same request from: your laptop, a shell on the origin box (bypassing LB/CDN entirely, e.g. against localhost on the app), and from a client behind the CDN. Where the behavior changes is where the fault lives. If it works against the origin directly but fails through the CDN, the CDN (cache config, header stripping) is your culprit. This is the highest value cut in the whole domain: it isolates "infrastructure in front" from "application" in two commands.
Bisect the request by stripping headers. Take the failing request and remove headers one at a time, Authorization, Accept, custom headers, until the behavior flips. The header whose presence/absence changes the outcome is the bug's neighborhood. A request that starts working when you drop is a caching/validator problem; one that changes with Accept is content negotiation.
Bisect by request rate. If a bug only appears "sometimes," reproduce it under a controlled load generator and vary the rate. A failure that appears above N req/s is a rate limit, connection pool, or race condition, not a logic bug in the single request path. Turning an intermittent bug into a rate dependent one that appears reliably above a threshold is often 80% of solving it.
Bisect the data, not just the code. For "works for most records, fails for one," the fault is usually a data edge case, a huge integer, a null where the client expects a value, a unicode field, a record with a broken foreign key, surfacing as a serialization or error. Diff a working resource against the failing one field by field (jq helps) rather than assuming the code path differs.
For regressions, bisect the deploy. If it worked yesterday, the search space is "what shipped." A spec diff between the last known good and current version, or a over the API handler, narrows it fast, but do step 3 above first to confirm it's even your application that changed behavior, not an infra or dependency change.

The hard bugs.

These are the nightmares, the ones that eat days. Each has a signature and a way to corner it.

The lost update (silent data corruption under concurrency). Two writers, last write wins, no error. The nightmare property is that there's no failure signal, you find out from a confused user, days later. Corner it by making it loud: introduce ETag/ optimistic concurrency (rung 6) so a stale write returns instead of silently winning. To confirm the diagnosis before fixing, reproduce with two curl requests: read the resource (capture the ETag), have a "second client" write it (bumping the ETag), then replay the first client's write and watch it clobber. Once you can reproduce the overwrite on demand, the fix is provable.

The retry that double charges (non idempotent POST + network flake). The server did the work, the response got lost, the client retried, the side effect happened twice. A heisenbug: it only occurs on the specific timing where the failure lands after processing but before the client sees the response. You can't reliably reproduce it by hand, so reproduce it deliberately with an intercepting proxy that drops the response after the server processed it, forcing the client's retry. The fix is idempotency keys (rung 7): the client sends a unique key per logical operation, the server dedupes on it. Corner future recurrences by logging idempotency key hits so you can see dedup actually firing.

The "works in curl, broken in the browser" ghost (CORS). Endpoint is perfect from the shell, dead from the app. The fault is invisible to every server side tool because the browser is enforcing a policy the server merely advertises. Corner it in DevTools: look for the OPTIONS preflight before the real request and check whether it was rejected, and inspect the actual response for the // the browser demands. The tell is that the network trace shows a response arriving that the browser then refuses to hand to JavaScript. Once you know it's the preflight or a missing allow header, it's a server CORS config fix, not an endpoint bug.

The prod only cache staleness. A change deployed, the API returns updated data everywhere except for some users who see the old thing, because a copy is cached at the client, CDN, or reverse proxy, and you don't know which. The nightmare is that it's environment specific and layer ambiguous. Corner it with the vantage point bisection: request directly against the origin (fresh?), then through the CDN (stale?), and read the cache diagnostic headers (Age, Via) to see which layer is serving the old copy and how old it is. The Age header tells you how long that layer has held it. Now you know exactly which cache to purge and which directive was wrong.

The clock/timezone corruption. Timestamps come back an hour off, or "expires" logic misfires, or two services disagree about whether a token is expired. The bug hides because it's correct most of the time and only wrong across a DST boundary, a timezone edge, or between two machines with skewed clocks. Corner it by pinning everything to UTC/RFC 3339 on the wire (rung 4) and checking the actual bytes of the date field in the response, not the rendered local time your client shows you. For expiry/skew bugs across services, compare the two machines' clocks directly, a few seconds of skew breaks token expiry checks.

False trails.

These symptoms reliably send people to the wrong cause. Recognize the misdirection:
"It works in curl, so the API is fine." The domain's number one false trail. curl is one request from your shell with none of a browser's CORS, cache, cookie, or added header behavior. A curl success only proves the endpoint works for that request, it says nothing about the browser client that's actually failing. Always confirm against the real client.
A that's actually a. A server error status makes everyone hunt for a server bug, but the trigger is frequently malformed client input the handler failed to validate, a bad, an oversized body, an unparseable field. Check what the client sent before you go spelunking in server code; the fix may be input validation, not a logic bug.
blamed on routing. A looks like "the route is wrong," but it's just as often an authorization choice (hiding a resource the caller can't access by returning instead of ) or a resource that genuinely doesn't exist because a prior write failed silently. Don't assume the router is broken until you've confirmed the resource should exist and the caller should see it.
Blaming the database for latency that's really a fan out. "The API is slow" leads people straight to query optimization, but a REST endpoint that calls three downstream services is often slow because of one hop, not the DB. Without a trace you'll tune the wrong thing. Read the trace waterfall first; the slow span names the culprit.
"Intermittent, so it's flaky infrastructure." Intermittent failures get written off as network flakiness, but in this domain they're frequently load dependent, a rate limit, a connection pool ceiling, or a race that only manifests under concurrency. Reproduce under controlled load before you blame the network; a failure that appears reliably above a request rate threshold is a design bug, not bad luck.
The cache that "isn't the problem" because you cleared your cache. Clearing the browser cache and still seeing stale data convinces people caching is ruled out, but the stale copy may live at the CDN or reverse proxy, layers your browser refresh never touches. Rule out all three cache layers by vantage point, not just the client.

When to stop debugging.

Root causing is a luxury of time you don't always have. The staff judgment is knowing when to stop understanding why and start stopping the bleeding, and how to do it without destroying the evidence you'll need later.

Mitigate first when the impact is active and the fix is unknown. If the API is returning errors to real users, or worse, silently corrupting data (a lost update or double charge bug), your first duty is to stop the harm, not to explain it. For a bad deploy, roll back, a regression that started with the last release is fastest killed by returning to the last known good version, and you can root cause the reverted diff at leisure. For a resource exhaustion or abuse pattern, tighten the rate limit or shed load. For a stale cache incident, purge the offending layer. The instinct to "just find the root cause first" is the wrong instinct when data integrity is actively degrading, every minute of investigation is more corrupted rows.

Roll back rather than roll forward under uncertainty. A forward fix is a new change with its own risk, written under incident pressure, the conditions least likely to produce a correct change. Reverting to a known good state is almost always lower risk than shipping a hot patch you haven't reviewed. Roll forward only when rollback is impossible (an irreversible migration) or clearly more dangerous.

Preserve evidence while you stabilize, the mitigation must not erase the crime scene. This is the part juniors miss. Before you purge that cache, capture a stale response (headers included) so you can still diagnose which layer held it and why. Before you roll back, snapshot the current logs, a failing trace, and a reproducing curl command, the rolled back code won't reproduce the bug afterward. If data is being corrupted, capture examples of the corrupted records and preserve the request logs that caused them (this is where the correlation ID and structured logs earn their keep). The goal is to be able to fully root cause after the incident is stable, from artifacts you deliberately saved, rather than re triggering an outage to reproduce it.

The decision rule: if the harm is ongoing and the root cause isn't already in hand, stabilize now and investigate from preserved evidence. If the harm is contained (a non critical endpoint, no data corruption, low volume) and you're close, it can be worth finishing the diagnosis, a real fix beats a rollback you'll have to un do. The mistake is treating every incident as a puzzle to be solved live; the senior move is separating "stop the bleeding" from "understand the wound," and doing them in that order.

See also./tools.md, the instruments each move above reaches for (curl, DevTools, proxies, traces, logs)./concepts.md, the model behind the failures: validators, idempotency, status semantics, statelessness./how the web works/ index.md, the HTTP/TLS/DNS/CORS layers where many of these bugs actually live./incident response/ index.md, the broader mitigate first / preserve evidence discipline this page applies to APIs./caching/ index.md, the multi layer cache model behind the prod only staleness nightmare.


Part 16. Tools.

REST, Designing HTTP APIs: Tools.
The staff engineer's instrument panel for HTTP APIs, the handful of instruments that let you see a request exactly as the wire saw it, before opinions get involved.

Everything in this domain travels as text over HTTP: a method, a path, some headers, maybe a body, and a status line coming back. That is a gift. It means almost every problem is observable if you have the right instrument pointed at the right layer. The trap is reaching for your application's logs when the truth is in a header your framework silently rewrote, or trusting your browser's rendered JSON when the actual bytes on the wire tell a different story. This page is about seeing the raw thing.

Read./concepts.md first if the terms below (validator, ETag, conditional request, content negotiation, idempotency key) aren't second nature yet, this page assumes them.

The toolbox at a glance.

Core tools, deeply.

curl, the ground truth instrument.

What it is. A command line HTTP client that sends exactly what you tell it and shows you exactly what came back, byte for byte. No rendering, no auto retry, no helpful reformatting. In this domain, curl is your oscilloscope: when two people disagree about what an endpoint does, you settle it with curl.

How a staff engineer actually uses it. Not and eyeballing the body. You live in the headers and status line, because that's where REST's contract lives, the body is just the representation. You reach for to include the response headers inline, and when you need to see the full request headers going out and the TLS handshake alongside them. You reproduce the precise failing request: for the method, repeated flags for each header, (or when whitespace and encoding must be preserved exactly) for the body. The discipline that separates staff from junior use is isolation: you strip the request down to the minimum that still reproduces the bug, drop one header at a time until the behavior flips, and now you've localized the fault to that header. A curl command is also the ideal bug report currency: it's complete, unambiguous, and the person on call can paste it and see what you saw.

One power move. curl speaks conditional requests natively. It can save a response's ETag validator to a file and replay it as on the next request ( / ), so you can prove your caching layer returns instead of arguing about whether it should. Pair that with the write out facility  to print just the status code and timing after a request, and you can build a tiny loop that hammers an endpoint and reports only status + latency, a poor man's probe you can assemble in thirty seconds during an incident.

Blind spot. curl tells you what happens for one request from your shell. It cannot tell you what your users' browsers do: it doesn't run CORS preflights the way a browser does, doesn't share the browser's cache, doesn't carry the browser's cookie jar or send the same Origin. "It works in curl" is the single most common false lead in this domain (see./debug.md). curl also won't reveal load dependent behavior, races, rate limits, connection pool exhaustion, because it's one request at a time.

The HTTP GUI client (Postman / Insomnia / Bruno).

What it is. A workbench for building, saving, and organizing requests into collections, with environments (dev/staging/prod), stored variables, and token management. Where curl is one shot, these tools hold a workflow.

How a staff engineer actually uses it. For multi step flows that curl makes tedious: authenticate and capture the token, use it to create a resource, capture the returned ID, read it back, then clean up. You save that as a collection so the next engineer, or future you at 2am, can replay the whole sequence without reconstructing it. The staff move is treating a collection as executable documentation of the contract: a well organized collection is often more honest than the written docs because it actually runs. You also lean on the environment switcher to run the identical request against staging and prod and diff the responses, a fast way to catch config drift.

One power move. Extract a reproduction into a shareable collection and hand it to whoever owns the failing service. You've converted "the API is broken" into "here is the exact sequence that breaks it, click Run." That collapses a day of back and forth into one exchange. (Most of these tools also export any saved request as a curl command, bridge the GUI convenience back to the scriptable ground truth when you need to put it in a ticket.)

Blind spot. Convenience hides the wire. These clients quietly add headers you didn't set (Accept, encoding), manage cookies for you, and follow redirects, so a request that "works in Postman" may carry headers your real client never sends. When Postman and curl disagree, drop to curl and diff the outbound headers; the difference is your bug.

Browser DevTools, the Network tab.

What it is. The browser's own record of every request the page made: method, URL, status, timing waterfall, request/response headers, payload, and the cache decision. This is ground truth for the browser as a client, a fundamentally different client from curl.

How a staff engineer actually uses it. Frontend reported API bugs get triaged here first, because the browser does things no shell client does. You check whether a failing cross origin call was preceded by an OPTIONS preflight and whether that preflight, not the real request, is what got rejected. You read the "from disk cache" / "from memory cache" / annotations to understand whether the browser even hit your server. You copy any request straight out as a curl command to move it to the shell. The staff instinct: when a user says "the save button does nothing," you look for the request that didn't happen or the / the app swallowed silently.

One power move. Filter to the failing request, then "copy as curl" and replay it in a terminal. If it now works in curl, the delta is browser specific, CORS, cache, cookies, or a header the browser added, and you've just cut the search space in half without touching server code.

Blind spot. It only sees this one browser, this one session, on your machine. It won't show you what a different browser version, a corporate proxy, or a mobile WebView does, and it can't see server side latency causes, only that the response was slow, not why.

Intercepting proxy (mitmproxy / Charles / Fiddler).

What it is. A man in the middle proxy you deliberately point a client at, so you can watch, and modify, every request/response flowing through, including HTTPS (by trusting the proxy's certificate). This is how you see traffic from clients you can't instrument: mobile apps, closed source SDKs, third party integrations.

How a staff engineer actually uses it. When the misbehaving client is a black box, a vendor's mobile app hitting your API, or your app hitting a vendor's API, you route it through the proxy and finally see the calls: the exact auth header, the exact body, the exact sequence. The advanced move is fault injection: the proxy can rewrite a response on the fly, so you can force a, mangle a payload, delay a response, or return a stale ETag, and watch how the client handles it, testing retry and error paths you otherwise can't reach without breaking the real server.

One power move. Map (rewrite) a live response to simulate the failure you're chasing, return a or a truncated body for one endpoint, to confirm a hypothesis about client behavior without deploying anything. You reproduce the production symptom on demand, in a controlled setting, with evidence.

Blind spot. It requires trusting the proxy's cert, which many mobile apps refuse (certificate pinning), so some traffic simply won't decrypt. And it observes the client's view, it still can't tell you why the server produced a given response, only that it did.

OpenAPI spec + linter (Spectral).

What it is. OpenAPI is the machine readable description of your API, every path, method, request/response schema, and error shape. A linter like Spectral checks that spec against a ruleset: naming conventions, required error formats, pagination contracts, versioning policy. Together they're how you inspect the contract rather than a single live response.

How a staff engineer actually uses it. Design review happens against the spec before code exists (schema first, per rung 10 of./concepts.md). But the staff level use is governance at scale: you encode the org's house rules, plural collection names, errors, cursor pagination shape, no verbs in paths, as lint rules, and every team's spec gets checked in CI. That's how you keep fifty endpoints across ten teams feeling like one API instead of ten. You also diff two versions of a spec to catch breaking changes mechanically, a removed field or a changed type shows up in the diff before a customer's client shows up in your error budget.

One power move. Wire spec linting into the pull request check so a breaking or off house style change fails the build. Consistency stops depending on whether a reviewer happened to notice, and becomes a property of the pipeline.

Blind spot. A spec describes intent, not reality. Nothing here guarantees the running server actually matches the spec, code first drift, an endpoint that returns an undocumented, a field the implementation renamed but the spec didn't. For "does the server match the contract," you need contract tests or a live check, not a linter.

jq, the JSON scalpel.

What it is. A command line processor for JSON. In this domain it's the piece that turns a curl response body into something you can assert on or slice, rather than scroll through.

How a staff engineer actually uses it. Piped after curl to pull one field out of a large response, to confirm a paginated list actually returned the cursor you expected, or to check that a field is null versus absent (a real contract distinction from rung 4, content negotiation and representation rules). In scripts, it's how you build a check that exits non zero when a response is malformed, so a health probe can be one curl and jq line.

One power move. Diff two environments structurally: fetch the same resource from staging and prod, normalize both with jq (sort keys, strip volatile fields like timestamps), and diff the results. Config and version drift that would hide in raw text jumps out once the noise is removed.

Blind spot. jq only sees the body. Everything that makes an API RESTful, status codes, headers, validators, cache directives, is invisible to it. Never let a jq check on the body convince you a response was "fine" when you never looked at its status line.

Contract and load tools (Pact; k6 / Vegeta).

What they are. Contract testing tools (e.g. Pact) verify that a provider still satisfies the expectations real consumers depend on. Load generators (k6, Vegeta, and similar) drive controlled traffic at a target so you can watch behavior under pressure.

How a staff engineer actually uses them. Contract tests are the safety net for API evolution: consumers record what they actually use, and the provider's CI fails if a change would break them, catching the breaking change at merge time instead of in a customer's incident. Load tools answer the questions single request tools can't: at what request rate does latency spike, does your / rate limiting actually kick in and back clients off correctly, does the connection pool exhaust. You run them before launch, deliberately, not after users find the ceiling.

One power move. Point a load generator at your rate limit boundary specifically to prove the limiter returns with a correct and recovers cleanly, validating the failure path, not just the happy path throughput.

Blind spot. Contract tests only cover interactions consumers thought to record, an unexercised endpoint is unprotected. Load tests in a non production environment miss real world cache hit ratios, CDN behavior, and noisy neighbor effects; treat their numbers as directional, not gospel.

Choosing under pressure.

The domain has a handful of recurring "which instrument first" moments. Match the symptom to the layer:
"The API returns the wrong thing" (you can call it directly). curl first, always. Reproduce the exact request with and read the status line and headers before the body. One command settles what the endpoint actually does, with no client side magic in the way. Only once you have the ground truth response do you decide whether it's a server bug or the caller's fault.
"It works for me but not in the app / in the browser." DevTools Network tab first, then "copy as curl" and replay in the shell. If curl works and the browser doesn't, the fault is in the browser specific layer, CORS preflight, cache, cookies, or an added header, and you've halved the problem. If curl also fails, it was never browser specific; go back to the server.
"A mobile app / third party SDK is misbehaving and I can't add logging." Intercepting proxy first. You can't instrument the client, so instrument the pipe. Route its traffic through mitmproxy/Charles and read the real requests; escalate to response rewriting only once you can see them.
"We're about to change/ship an endpoint and I need to know what breaks." Spec diff + linter, plus contract tests, first, before deploy. The whole point is to catch the breaking change at design/merge time. Live curl checks confirm the deployed reality after; they're the second move, not the first.

Setup that pays rent.

The staff truth of this domain: the incident is not the time to start adding observability. By the time an API is misbehaving in prod, the evidence you need either already exists or is gone. Configure these before you need them.
Log the request line, status, and latency on every request, with a request/correlation ID. Structured access logs (method, path, status, duration, and a per request ID that also comes back to the client in a response header) are the single highest leverage thing to have in place. In an incident they let you answer "what did the server actually see, and at what rate" in seconds, and the correlation ID lets a user's failing request be found in your logs and traces from the ID alone. Without it, you're guessing.
Emit (RFC 9457) errors from day one, with a stable type per failure class. If your errors are machine readable and categorized from the start, your logs and dashboards can count error classes instead of grepping free text messages. Retrofitting an error format after launch is a breaking change; doing it up front is free.
Instrument distributed tracing across service hops (OpenTelemetry). A REST call that fans out to three downstream services is opaque without tracing. Propagate trace context so that when one endpoint is slow, the trace waterfall shows which hop, instead of you bisecting by hand at 3am. This is the difference between "the API is slow" and "the auth service's DB call is slow."
Publish and version control your OpenAPI spec, and lint it in CI. A checked in, linted spec means breaking changes and house style violations get caught by the pipeline, and clients/mocks/docs stay generated from one source of truth. The spec you write under deadline pressure after an outage is never as good as the one that's been guarding the contract all along.
Keep a saved collection of canonical requests (a smoke suite). A small, version controlled set of "these must always work" requests, auth, a create, a read back, a paginated list, a conditional GET, turns "is the API healthy?" into one Run click or one script. During a deploy or an incident, you want to confirm the basics in seconds, not reconstruct them from memory.
Set cache and concurrency headers deliberately, and log the cache decision. Decide, ETag, and behavior at design time (rung 6), and make sure your logs/tracing can tell you whether a given response was a cache hit, a, or a. "Which layer is holding a stale copy" is unanswerable after the fact unless you instrumented the cache decision before the fact.

See also./concepts.md, the ladder of what these tools are for: resources, methods, validators, idempotency, versioning./debug.md, the staff level debugging playbook; this page is the instruments, that page is the method./how the web works/ index.md, the HTTP/TLS/DNS layers underneath every request you're inspecting./api design beyond rest/ index.md, when the paradigm itself (GraphQL, gRPC) is the better instrument./caching/ index.md, the caching model that and ETag plug into, one layer down.


Part 17. Dictionary.

REST, Designing HTTP APIs: Dictionary.
Exhaustive, alphabetically sorted glossary of terms of art for REST and HTTP API design.
One bolded term per entry, 1, 3 sentences, brief example where it helps.

A.

Accept header
A request header sent by the client listing the media types it can handle, in preference order. The server uses this to drive content negotiation and selects the best matching representation. Example.

API versioning
A strategy for evolving a public API while protecting existing clients from breaking changes. Common approaches include URI versioning, a custom request header, and media type versioning. Each approach involves tradeoffs in cacheability, discoverability, and client coupling.

Authentication
The act of verifying the identity of the caller making a request. HTTP APIs commonly authenticate via Bearer tokens, API keys, or OAuth 2.0 flows. Authentication must occur before authorization can be applied.

Authorization
The act of deciding whether an authenticated caller is permitted to perform a specific action on a specific resource. Even after identity is established, the server must check whether the caller's scope or role allows the requested operation.

B.

Backward compatibility
The property of an API change that allows existing clients to keep working without modification. Adding optional fields to a response or adding new endpoints are typically backward compatible; removing fields or changing their types are typically breaking changes.

Base URL (base URI)
The common prefix shared by all endpoints in an API, typically including the scheme, host, and a path prefix. Example. Clients resolve all resource paths relative to this root.

Bearer token
An opaque or structured credential passed in the Authorization header as. The server accepts (bears) the token as proof of identity without further challenge. Bearer tokens must be transmitted only over HTTPS to prevent interception.

Breaking change
Any API modification that causes an existing, correctly written client to fail or behave incorrectly. Examples include removing a field, renaming a field, changing a field's type, or altering the semantics of a status code. Breaking changes typically require a new API version.

Bulk operation
A single API request that creates, updates, or deletes multiple resources at once to reduce round trips. Common patterns include accepting an array in the request body or a dedicated endpoint. Bulk operations raise questions about partial failure: the API must define whether the batch is all or nothing or processes items independently and reports per item results.

C.

Cache Control
An HTTP header (both request and response) that governs caching behavior for a resource representation. Directives include (cache for N seconds), (never cache), private (client cache only), and. Proper use dramatically reduces server load and latency.

Client error (4xx)
The class of HTTP status codes indicating the client made a request the server cannot or will not fulfil due to a problem with the request itself. The client must fix the request before retrying. Contrast with 5xx server errors, where retrying (possibly after a delay) may succeed.

Collection resource
A resource that represents a list of related items, typically addressable with a plural noun. Example: returns all orders. Clients POST to a collection to create a new member; the collection itself is a first class resource with its own URI.

Conditional request
A request that includes a precondition header (, etc.) so the server only performs the action if the condition is met. Used for cache validation and optimistic concurrency. A failed precondition returns (caching) or (concurrency).

Content negotiation
The mechanism by which a client and server agree on the format of the response representation. The client advertises preferences via Accept; the server picks the best match and declares the chosen format in. If no acceptable format exists the server may return.

Content Type header
A header that identifies the media type of the payload body in a request or response. The sender uses it so the receiver knows how to parse the body. Example.

Cursor pagination
A pagination strategy where the server returns an opaque cursor (pointer) alongside a page of results, and the client passes that cursor to fetch the next page. More stable than offset pagination under concurrent inserts/deletes because the cursor marks a position in the dataset rather than a row count. Example.

D.

DELETE
The HTTP method used to remove a resource. DELETE is idempotent: deleting a resource that is already gone should return or (not an error) because the desired state, resource does not exist, already holds. DELETE is not safe because it changes server state.

Deprecation
The process of signalling to API consumers that a feature, endpoint, or version will be removed in the future. Common mechanisms include a Deprecation response header, documentation notices, and sunset dates. Good deprecation gives clients ample time to migrate before removal.

E.

ETag
An HTTP response header whose value is an opaque token (often a hash or version number) uniquely identifying the current state of a resource's representation. Clients store the ETag and send it in subsequent or headers to enable cache validation and optimistic concurrency. Example.

Endpoint
An addressable combination of an HTTP method and a URI that the server recognizes and handles. Example: is one endpoint. The word is informal, the REST specification talks about resources and uniform interfaces, but "endpoint" is universally understood in practice.

Error response
A response with a 4xx or 5xx status code that carries a body explaining what went wrong. The format (RFC 9457) is the standard structure for machine readable error details. A good error response includes a human readable message, a machine readable error type, and enough context for the client to diagnose the problem.

F.

Filtering
Narrowing a collection response to items that match client supplied criteria, typically via query parameters. Example. The API should document which fields are filterable; unsupported filter keys should return a clear error rather than silently returning unfiltered results.

Functional idempotency
See Idempotent method. Sometimes used to distinguish the HTTP protocol guarantee (repeated requests have the same server side effect) from an application level guarantee that may need an idempotency key.

G.

GET
The HTTP method for retrieving the current representation of a resource. GET is both safe (no side effects) and idempotent (repeated calls return the same result). Responses to GET are typically cacheable. GET must not carry a request body that alters server state.

GraphQL
A query language and runtime for APIs, developed by Meta, where clients send a typed query describing exactly the data they need and the server returns precisely that shape. Contrast with REST, where the server defines fixed resource shapes. GraphQL uses a single endpoint and solves over fetching and under fetching at the cost of more complex caching and tooling.

gRPC
A high performance RPC framework from Google that uses HTTP/2 for transport and Protocol Buffers for serialization. Strongly typed, supports streaming, and generates client/server stubs from schema files. Often chosen over REST for internal microservice communication where performance and strict contracts matter more than human readability.

H.

HATEOAS (Hypermedia as the Engine of Application State)
The REST constraint that says responses should include hypermedia links describing what actions are available and how to take them, so clients navigate the API by following links rather than hardcoding URIs. Level 3 of the Richardson Maturity Model. In practice, full HATEOAS is rare in JSON APIs but the principle of self describing responses remains valuable.

Header versioning
An API versioning strategy where the client signals the desired version via a custom request header (e.g., ) rather than in the URI. Keeps URIs stable but is less visible in browser based tooling and logs.

HTTP method (verb)
One of the standardized action tokens in HTTP, GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, etc., that declares the intended operation on the target resource. Correct method selection underpins REST's uniform interface constraint and determines cacheability, idempotency, and safe method semantics.

Hypermedia
Content that includes links or controls pointing to related resources or available actions, making it self describing. HTML is hypermedia; JSON is not unless the API deliberately embeds links (e.g., HAL, JSON:API, Siren). See HATEOAS.

I.

Idempotency key
A client generated unique token (often a UUID) sent in a request header (e.g., ) so that a non idempotent operation (typically POST) can be safely retried. The server stores the key and, if it sees a duplicate within a time window, returns the original response instead of processing again. Prevents duplicate charges, duplicate orders, etc.

Idempotent method
An HTTP method where making the same request multiple times produces the same server side state as making it once. GET, HEAD, PUT, DELETE, OPTIONS, and TRACE are idempotent by specification. POST is not. Idempotency enables safe retries after network failures.

If Match
A conditional request header containing one or more ETags. The server performs the operation only if the resource's current ETag matches one of the supplied values; otherwise it returns. Used to implement optimistic concurrency: prevent overwriting a resource that another client has already modified.

If None Match
A conditional request header containing ETags; the server returns if the resource's current ETag matches, allowing the client to use its cached copy. Used for cache revalidation. The complement of.

J.

JSON Merge Patch (RFC 7396)
A PATCH format where the client sends a JSON object containing only the fields to change; null values signal field deletion. Simple and readable for shallow objects but cannot express operations on array elements or distinguish "set to null" from "delete". Media type.

JSON Patch (RFC 6902)
A PATCH format that expresses a sequence of operations (add, remove, replace, move, copy, test) on a JSON document using JSON Pointer paths. More expressive than JSON Merge Patch, supports array manipulation and conditional operations, but more verbose. Media type.

JWT (JSON Web Token)
A compact, URL safe token format (RFC 7519) consisting of a Base64URL encoded header, payload, and cryptographic signature, separated by dots. Commonly used as Bearer tokens: the payload encodes claims (user ID, roles, expiry) that the server can verify without a database lookup. Verify the signature and expiry on every request; treat the payload as untrusted input until verified.

L.

Link relation
A semantic label (e.g., self, next, prev, related) that describes the relationship between the current resource and a linked resource. Standardized link relations are registered with IANA; custom ones should use a URI. Used in HATEOAS style APIs so clients know the meaning of a link, not just its target.

M.

Media type (MIME type)
A standardized identifier for the format of a payload body, composed of a type and subtype (e.g., ). Registered with IANA. The and Accept headers carry media types to drive content negotiation.

Media type versioning
An API versioning strategy where the version is encoded in a custom media type sent via the Accept header. Example. Cleanly separates versioning from URIs but is invisible in browser address bars and less commonly supported by off the shelf tooling.

O.

OAuth 2.0
An authorization framework (RFC 6749) that lets a resource owner grant a third party client limited access to their resources without sharing credentials. The client obtains an access token (usually a Bearer token) from an authorization server after the owner consents. OAuth 2.0 defines several grant types (Authorization Code, Client Credentials, etc.) for different use cases; verify current best practices with the latest security BCP.

Offset/limit pagination
A pagination strategy where the client specifies a starting position (offset) and page size (limit) as query parameters. Example: returns items 41, 60. Simple to implement but can return inconsistent results under concurrent writes (rows shift) and becomes slow at high offsets on large datasets.

OpenAPI
A language agnostic, machine readable specification format (YAML or JSON) for describing REST APIs, their endpoints, request/response schemas, authentication requirements, and more. Formerly bundled with Swagger; version 3.x is the current major line. Tools can generate documentation, client SDKs, server stubs, and test suites from an OpenAPI document.

Optimistic concurrency
A strategy for handling concurrent edits where no lock is taken; instead, the client reads a resource (capturing its ETag or version), modifies it, and sends the update with an precondition. If another client updated the resource in between, the server rejects the write with and the client must re read and retry. Preferable to pessimistic locking for most HTTP APIs.

P.

PATCH
The HTTP method for applying a partial update to a resource. The client sends only the fields that should change, not the full representation. PATCH is neither safe nor guaranteed idempotent by spec (though specific patch formats can be idempotent). Common body formats: JSON Merge Patch and JSON Patch.

Path parameter
A variable segment embedded directly in the URI path, typically enclosed in curly braces in URI templates. Used to identify a specific resource or sub resource. Example: in, and are path parameters.

POST
The HTTP method for creating a new resource or triggering a non idempotent action. Typically sent to a collection URI; the server creates the resource, assigns its URI, and returns with a Location header. POST is neither safe nor idempotent.

problem+json (RFC 9457)
A standardized media type  for machine readable error responses. A problem detail object includes at minimum type (a URI identifying the error class) and title (a short description); optional fields include status, detail, and instance. Replaces ad hoc error schemas and enables generic error handling tooling.

PUT
The HTTP method for creating or replacing a resource at a known URI with the full representation provided in the request body. PUT is idempotent: sending the same PUT twice leaves the resource in the same state as sending it once. If the resource does not yet exist, the server may create it and return; if it replaces an existing resource, return or.

Q.

Query parameter
A key value pair appended to a URI after, used to pass optional input that does not identify the resource itself. Common uses: filtering, sorting, pagination, and sparse fieldsets. Multiple parameters are separated by.

R.

Rate limiting
Server side enforcement of a maximum number of requests a client may make in a given time window, to protect backend capacity and ensure fair usage. Responses include headers (e.g., ) so clients can self throttle. When the limit is exceeded the server returns.

Representation
The current state of a resource serialized into a particular format (media type) for transmission. A single resource can have multiple representations (JSON, XML, CSV) negotiated via Accept. The representation is what travels over the wire, the resource itself is a conceptual entity on the server.

Resource
Any named thing of interest that a client can interact with through the API, a user, an order, a file, a search result, even an abstract concept. Resources are identified by URIs and manipulated via representations. A resource is not the data itself; it is the conceptual target of a request.

Retry After
A response header accompanying a or response that tells the client how long to wait before retrying. The value may be a number of seconds or an HTTP date. Clients that ignore this header and hammer the server anyway are considered misbehaving.

Richardson Maturity Model
A model (described by Leonard Richardson) that grades REST APIs by how fully they adopt REST constraints: Level 0, single URI, single method (RPC over HTTP); Level 1, multiple URIs (resources) but single method; Level 2, multiple URIs plus correct use of HTTP methods and status codes; Level 3, Level 2 plus HATEOAS. Most production JSON APIs target Level 2.

S.

Safe method
An HTTP method that is defined to have no side effects on the server, it only retrieves information. GET, HEAD, and OPTIONS are safe. Clients and intermediaries (proxies, prefetch agents) can freely call safe methods without risk of mutation. Safe methods are also idempotent, but the converse is not required.

Schema first vs code first
Two philosophies for creating an API contract. Schema first: write the OpenAPI (or other) specification before any code; generate stubs from the spec. Code first: write the implementation and derive the spec from it (annotations, reflection). Schema first encourages deliberate API design and better alignment between teams; code first is faster to start but can produce awkward contracts.

Scope
In OAuth 2.0, a string (or space delimited set of strings) that declares the specific permissions an access token grants. Example. The authorization server encodes granted scopes in the token; the resource server checks scopes on every request to enforce least privilege access.

Singleton resource
A resource of which only one instance exists within its context, accessed without an ID. Example: returns the currently authenticated user; returns the current session's cart. Contrast with collection members, which are identified by a key.

Sorting
Ordering a collection response by one or more fields, typically expressed via query parameters. Common conventions include for ascending or for descending (leading minus). Multiple sort keys are often expressed as a comma separated list.

Statelessness
The REST constraint that each request from a client to a server must contain all information needed to understand and process it; the server holds no session state between requests. Authentication credentials, pagination cursors, and context must be sent with every request. Statelessness enables horizontal scaling and simplifies server design.

Status code
A three digit integer in the HTTP response that concisely conveys the outcome of the request. The first digit indicates the class: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error. Correct status codes let clients branch on outcome without parsing the body.

Sub resource
A resource whose identity is meaningful only in relation to a parent resource. Accessed via a nested path. Example, an order item is a sub resource of an order. Use sub resources when the child cannot exist independently of the parent.

Swagger
The original name for what became the OpenAPI Specification; the name is now used for the Swagger toolset (Swagger UI, Swagger Editor, Swagger Codegen) that works with OpenAPI documents. "Swagger" and "OpenAPI" are sometimes used interchangeably in conversation, but OpenAPI is the specification standard.

T.

Trailing slash
The presence or absence of a at the end of a URI path. Choose one convention and enforce it consistently across all endpoints; redirect the non canonical form with a rather than treating both as valid. Inconsistency causes duplicate cache entries and client confusion.

U.

Uniform interface
One of the core REST architectural constraints, requiring that all resources are accessed through a consistent, standardized interface (HTTP methods, URIs, headers, media types). This decouples clients from server implementations and enables generic tooling such as proxies, caches, and API gateways.

URI (Uniform Resource Identifier)
The address that uniquely identifies a resource within an API. Composed of a scheme, authority, path, optional query string, and optional fragment. In REST, URIs are nouns (things), not verbs (actions): is preferred over.

URI versioning
An API versioning strategy that embeds the version number directly in the URI path. Example. Highly visible, easy to test in a browser, and straightforward for routing, but results in multiple base URLs and complicates HATEOAS link generation across versions.

W.

Webhook
An HTTP callback: a consumer registers a URL with a provider, and the provider POSTs a notification to that URL when a specified event occurs. Webhooks invert the request/response model, the server initiates the call to the client. Implementations must handle delivery guarantees, signature verification (to authenticate the provider's POST), and idempotent event handling (events may be delivered more than once).

2 / 3 / 4 / 5 (Status Code Classes).

2xx (Success)
The class of status codes indicating the server successfully received, understood, and accepted the request. Key members.

3xx (Redirection)
The class of status codes indicating the client must take further action, typically following a new URI. Key members: (permanent redirect, update bookmarks), / (temporary), (cache valid).

4xx (Client Error)
The class of status codes indicating the client sent a request the server cannot process due to a problem with the request. Retrying the identical request without modification will not succeed. Key members.

5xx (Server Error)
The class of status codes indicating the server encountered an error or is incapable of performing the request. The client may retry after a delay. Key members.

200 OK
The generic success status: the request succeeded and the response body contains the result. Returned for successful GET, PUT, PATCH, and DELETE operations that produce a body.

201 Created
Returned after a successful resource creation (typically POST or PUT to a new URI). The response should include a Location header pointing to the new resource's URI and typically includes the created resource representation in the body.

204 No Content
Indicates success with no body to return. Common after DELETE or a PATCH/PUT that the server processes without returning the updated resource. Clients must not expect a body; some HTTP client libraries may reject unexpected bodies on 204.

304 Not Modified
Returned in response to a conditional GET when the resource has not changed since the client's cached copy (matched via or ). The client reuses its cache; no body is sent. Reduces bandwidth significantly for frequently polled resources.

400 Bad Request
The catch all for malformed or invalid requests: missing required fields, invalid JSON, type mismatches, constraint violations the server can detect syntactically. The response body should explain what was wrong.

401 Unauthorized
Despite its name, indicates the request lacks valid authentication credentials. The response should include a header describing the required authentication scheme. The client should authenticate and retry.

403 Forbidden
The caller is authenticated but lacks permission to perform the requested action on the resource. Unlike 401, re authenticating will not help. Return 403 (not 404) only when acknowledging the resource exists is acceptable; use 404 to hide existence entirely.

404 Not Found
The requested resource does not exist at the given URI, or the server deliberately refuses to reveal its existence. The safest default when a resource cannot be found; sometimes used intentionally instead of 403 to avoid leaking information.

409 Conflict
The request conflicts with the current state of the resource. Common scenarios: attempting to create a resource that already exists (duplicate unique key), a version mismatch in optimistic concurrency, or a state machine transition that is not allowed. The response body should explain the conflict.

412 Precondition Failed
A conditional request's precondition  was not met, the resource was modified by another client since the client last read it. The client must re read the current state before retrying. The backbone of optimistic concurrency control.

422 Unprocessable Entity
The request is syntactically valid (parseable) but semantically invalid, the server understands what was sent but cannot process it due to business rule violations. Example: creating an order with a negative quantity. Use 400 for parse failures; use 422 for validation failures.

429 Too Many Requests
The client has exceeded the server's rate limit. The response should include a header and optionally rate limit headers explaining the current quota. Clients must back off and respect the retry guidance.

503 Service Unavailable
The server is temporarily unable to handle the request, usually due to overload or maintenance. Should include a header. Clients should implement exponential backoff with jitter when retrying 503 responses.


Part 18. 00 Rest Mastery Levels.

REST Mastery Levels, Junior to Architect.

A leveled guide to REST API design. Each level has a clear mental model, analogy, core concepts, and a "you're here" checklist so you know exactly when you've earned the next level.

Work through these in order. Don't skip levels, each one is the foundation for the next.

Level 1, What Even Is an API?.

The analogy: a restaurant.

You're a customer (the client). The kitchen is the database, it has all the food (data). You don't walk into the kitchen yourself. Instead there's a waiter (the API) who takes your order, goes to the kitchen, and brings back what you asked for.

An API (Application Programming Interface) is the waiter. It's the agreed upon set of rules for how one piece of software asks another for something.

A REST API specifically is a waiter who follows a particular style of service, a set of conventions about how orders are placed and how food is delivered. We'll define those conventions as we level up.

Why does this exist?

Without an API, your frontend (the browser) would need direct access to the database. That's like letting every customer walk into the kitchen themselves, chaotic, dangerous, and impossible to secure. The waiter is the gatekeeper.

Core concepts:
Client: the thing making the request (browser, mobile app, another server)
Server: the thing responding (your backend)
API: the contract between them, what can be asked, and what will come back

✅ You're at Level 1 when you can answer:
What is a client? What is a server?
Why can't the browser just query the database directly?
In the restaurant analogy, what is the API? What is the database?

Level 2, HTTP: The Language of the Web.

The analogy: sending a letter.

HTTP is the postal system of the internet. Every interaction between client and server is a request (a letter you send) and a response (the letter you get back).

Every letter has the same structure:

The verb tells the server what you want to do. The URL tells it what you're talking about. The body carries any data you're sending. The status code tells you whether it worked.

The five verbs you need to know:

Status codes at a glance:

The most important rule: 4xx = the client did something wrong. 5xx = the server blew up.

✅ You're at Level 2 when you can answer:
What are the five main HTTP verbs and when do you use each?
What does a 404 mean? A 401? A 500?
What's the difference between a request header and a request body?
Why would a GET request have no body?

Level 3, REST: A Style, Not a Protocol.

The analogy: IKEA instructions.

REST isn't a technology or a library. It's a set of conventions, like IKEA's instruction style. IKEA doesn't mandate what tools you use, but if you follow their conventions (numbered steps, diagrams, standard fasteners), the result is predictable and anyone can pick up where you left off.

REST (Representational State Transfer) is a set of six constraints defined by Roy Fielding in 2000. You don't need to memorize all six, but here are the ones that shape real world APIs:

1. Client Server separation.
The client and server are independent. The browser doesn't know how the database works. The server doesn't know what the browser looks like. They only communicate through the API contract.

2. Statelessness.
Every request must contain all the information the server needs to fulfill it. The server doesn't remember you between requests. It's like a waiter with amnesia, every time you call them over, you have to re introduce yourself. This is why auth tokens exist: you attach your identity to every request.

3. Uniform interface.
All resources are accessed the same way. No special snowflakes. This is the big one, it's what makes REST predictable.

4. Layered system.
The client doesn't know (or care) if there's a load balancer, a cache, or three servers behind the API. It just talks to one URL.

✅ You're at Level 3 when you can answer:
What does "stateless" mean and why does it matter?
Why is REST called a "style" rather than a protocol?
What's the difference between REST and HTTP?
If REST is stateless, how does the server know who you are?

Level 4, Resources and URLs: Nouns, Not Verbs.

The analogy: a filing cabinet.

A REST API is organized around resources, things, not actions. A resource is like a drawer in a filing cabinet. You have a Users drawer, a Posts drawer, a Comments drawer.

The golden rule: URLs are nouns. Verbs are HTTP methods.

URL patterns:

Nesting (like ) expresses relationships, "give me the posts that belong to this user." But don't nest more than two levels deep. is a bad filing system, you'd never find anything.

✅ You're at Level 4 when you can answer:
What's wrong with?
How would you design the URL for "get all comments on post 7"?
What's the difference between and?
Why shouldn't URLs contain verbs?

Level 5, Request and Response Bodies.

The analogy: the order slip and the receipt.

When you POST or PATCH, you're sending data to the server. That data goes in the request body, the order slip. When the server responds, it sends data back in the response body, the receipt.

In modern REST APIs, both are almost always JSON (JavaScript Object Notation).

Creating a user (POST):

The server responds:

Notice: the client sent name, email, role. The server gave back those fields plus id and createdAt, things only the server can generate.

Headers you'll see constantly:

The rule: if you're sending a body, always set. If you don't, the server might not know how to read it, like handing the waiter an order written in a language they don't speak.

✅ You're at Level 5 when you can answer:
What's the difference between a request body and a response body?
Why does GET have no request body?
What does tell the server?
Why does the response to a POST usually contain more fields than the request?

Level 6, Status Codes In Depth.

The analogy: the waiter's facial expression.

Status codes are how the server communicates what happened, without you having to read the whole response body first. A good API uses them precisely. A bad API returns 200 OK for everything and hides errors inside the body (don't do this).

The codes you'll actually use:

The 401 vs 403 distinction is a common interview question:
401: "I don't know who you are. Please log in."
403: "I know exactly who you are. You're just not allowed to do this."

The 400 vs 422 distinction:
400: malformed request, missing required field, wrong data type, unparseable JSON
422: valid request structure but semantically wrong, e.g. "endDate cannot be before startDate"

✅ You're at Level 6 when you can answer:
What's the difference between 401 and 403?
When do you use 204 vs 200?
Why is returning 200 for an error bad practice?
What status code do you return when someone tries to register with an email that's already taken?

Level 7, Authentication and Authorization.

The analogy: a hotel key card.

Authentication = proving who you are (checking in at the front desk, getting your key card).
Authorization = what you're allowed to do (your key card only opens your room, not every room).

Three common REST auth patterns:

1. API Keys, a static secret string, sent in a header.

Simple. Good for server to server. Bad for browsers (hard to keep secret).

2. JWT (JSON Web Token), a signed token the server issues after login.

The token encodes the user's identity and is cryptographically signed. The server can verify it without a database lookup. Used in Doxy's auth layer.

3. Session cookies, the server stores a session, sends back a cookie. The browser automatically attaches the cookie to every subsequent request.

The statelessness connection:
Because REST is stateless, the server can't remember "Ben logged in earlier." So the client must prove its identity on every request by attaching the token or cookie. The server verifies it fresh each time.

✅ You're at Level 7 when you can answer:
What's the difference between authentication and authorization?
Why can't the server just "remember" you're logged in?
What does a Bearer token actually contain?
What's the tradeoff between API keys and JWTs?

Level 8, REST Pain Points.

The analogy: a menu with no substitutions.

You've been using REST, you understand it well. Now it's time to see its cracks, because this is exactly what motivated GraphQL, gRPC, and other modern API styles.

1. Over fetching.
You need the user's name to show in a navbar. The API gives you name, email, role, createdAt, address, preferences, and 12 other fields. You asked for a sandwich, you got a banquet. The extra data wastes bandwidth and parsing time.

2. Under fetching (the N+1 problem).
You want to show a list of posts with each author's name. One request gives you the posts. But posts only contain authorId, not the author's name. So you make another request per post to get the author. For 20 posts, that's 21 requests. The waiter keeps running back to the kitchen.

3. Versioning.
You need to change the shape of a response, rename a field, remove one, add a required one. But existing clients are using the old shape. So you create and now you're maintaining two versions of everything, forever.

4. No single contract.
With REST, you have to read documentation or look at the code to know what fields a response has. There's no built in schema enforcement, the shape is informal unless you add something like OpenAPI on top.

5. Multiple round trips for complex screens.
A dashboard that shows user info, their recent posts, and their notifications might need three separate REST requests. GraphQL collapses that into one.

✅ You're at Level 8 when you can answer:
What is over fetching? Give an example.
What is the N+1 problem?
Why is API versioning painful?
What problem does GraphQL solve that REST doesn't handle well?

Level 9, REST Best Practices and API Design.

The analogy: writing a menu that everyone can read.

At this level you're not just consuming APIs, you're designing them. These are the principles that separate a thoughtful API from one that people complain about in Slack.

Naming:
Plural nouns for collections, not,
Lowercase and hyphenated, not or
Never verbs in URLs: is wrong; is right

Idempotency:
An operation is idempotent if calling it multiple times has the same effect as calling it once.
GET: always idempotent (reading doesn't change anything)
DELETE: idempotent (deleting something twice still results in it being deleted)
PUT: idempotent (replacing a resource with the same data twice = same result)
POST: NOT idempotent (creating twice creates two things)
PATCH: usually not idempotent (depends on the operation)

This matters for retry logic, if a network hiccup causes a request to be sent twice, idempotent operations are safe to retry. POST is not.

Pagination:
Never return all records. For collections, always paginate:

Error response shape:
Be consistent. Pick a shape and stick to it across every error:

Filtering, sorting, searching:
Use query parameters, not separate endpoints:

✅ You're at Level 9 when you can answer:
What does idempotent mean and which HTTP verbs are idempotent?
How would you design pagination for a endpoint?
How do you handle filtering and sorting without creating a new endpoint for each case?
What makes a good error response body?

Level 10, REST at Scale: Caching, Rate Limiting, and Architecture.

The analogy: running a restaurant chain.

One location is easy. A hundred locations with millions of customers, now you need systems. Level 10 is about the infrastructure concerns that only matter at scale, but that architects design for from day one.

Caching:
HTTP has caching built in. The server can tell the client (or a CDN) how long to keep a response:

GET requests are cacheable by default. POST, PUT, PATCH, DELETE are not, they change state.

The ETag pattern: the server sends a hash of the resource. Next time the client asks, it sends. If nothing changed, the server returns with no body. Saves bandwidth.

Rate limiting:
Protect your server from being overwhelmed. Return when a client exceeds their quota. Best practice is to tell them when to retry:

Versioning strategies:
URL versioning, explicit, ugly, easy to route
Header versioning, clean URLs, harder to test in a browser
Most teams use URL versioning for its simplicity

Idempotency keys:
For non idempotent operations (POST) at scale, clients can send an header. The server stores the result of the first call and returns the same result for duplicates. Stripe uses this pattern, if a payment request times out, you retry safely without double charging.

REST vs alternatives:
GraphQL: single endpoint, client defined queries, solves over/under fetching, built in schema
gRPC: binary protocol, very fast, excellent for service to service, poor browser support
tRPC: type safe RPC for TypeScript full stack apps, no codegen
REST is still the right default for public APIs and teams that need broad tooling support

✅ You're at Level 10 when you can answer:
How does HTTP caching work and which requests are cacheable?
What is an ETag and when would you use it?
What is an idempotency key and why does Stripe use them?
When would you choose gRPC over REST?
What problems does GraphQL solve that REST doesn't, and what does REST do better?

The Map.

Start at Level 1. When you can answer every ✅ checklist question for a level without hesitation, move to the next. Levels 1, 6 are junior territory. Levels 7, 8 are mid level. Levels 9, 10 are senior to architect.

After Level 8, return to 05 graphql and api design, the pain points you just learned are exactly what GraphQL was designed to solve.
