# GraphQL Operational Reality: Caching Loss, Errors, Security

> **Flexibility has a price**: GraphQL's power to serve any query breaks HTTP caching, replaces status codes with a partial-success model, and opens a denial-of-service surface that REST never had.

**Tier:** Intermediate  ·  **Lesson handle:** A one-page operational note for one GraphQL service covering where caching now lives, how partial failures surface, and production DoS mitigations with a one-line rationale each.

---

## Intuition

Picture a high-end restaurant with two modes of operation.

The first mode is a prix-fixe kitchen. Every table orders the same five-course meal. The kitchen pre-plates course three before the doors even open. When the waiter needs it, it's ready. No cooking required — just walk it out. This is a traditional REST API with aggressive HTTP caching: the server computed the response once, stored it at a URL, and every subsequent request for that URL gets the pre-plated answer from a CDN edge node somewhere close to the client.

The second mode is a fully custom-order kitchen. Every guest submits a handwritten card describing exactly what they want — their own combination of proteins, sauces, temperatures, and garnishes. No two cards are alike. The kitchen can't pre-plate anything, because it has no idea what any table is going to order. Every request requires live cooking. This is GraphQL: every query is bespoke, the response mirrors the client's exact selection set, and the caching infrastructure that worked for the prix-fixe model largely collapses.

Now add one more wrinkle to the custom-order kitchen. There is no maximum menu length. A single guest can submit a card asking for a fifty-course tasting menu with every course requiring a different sauce reduction that takes an hour to prepare. While that one table occupies every burner and every sous chef, the rest of the dining room waits. The kitchen has no defense — no rule that says "maximum ten courses per guest." That is GraphQL's denial-of-service surface: a single malicious or naive query can request so much work that the server chokes on it, affecting every concurrent client.

These two problems — the loss of HTTP caching and the open query-cost surface — are the operational realities that every GraphQL deployment must confront before going to production. The partial-success error model is a third surprise: GraphQL returns HTTP 200 even when parts of the response failed. Understanding all three, and the concrete mitigations that address each, is what this lesson is about.

---

## What's actually happening

### Why HTTP caching breaks

HTTP caching is built on the assumption that a URL is a stable identifier for a resource. When a browser or CDN sees a GET request to `/api/users/42`, it can store the response, attach an ETag or expiry header, and serve that stored response to the next person who requests the same URL — no server involvement at all. The URL is the cache key.

GraphQL collapses all of that. Every GraphQL operation, whether it fetches one field or a hundred, is sent to the same URL: typically something like `/graphql`. And almost all GraphQL clients send queries as HTTP POST requests, with the actual query text living in the request body. CDNs and intermediate proxies do not cache POST responses by default, because a POST is assumed to have side effects. More fundamentally, even if you forced caching on, the cache has no way to know that two different request bodies represent different queries. It would need to parse GraphQL to generate a meaningful cache key, which is not something CDN infrastructure does.

ETags and 304 Not Modified responses depend on the same URL-is-a-resource model. When the URL never changes, ETags become meaningless. You cannot key a conditional GET on the contents of a POST body.

This is not a flaw — it is a direct consequence of the design. REST spread your data across many URL-shaped resources specifically so that HTTP's caching model could apply per resource. GraphQL concentrates access to all data at one endpoint in exchange for client-driven flexibility. You get the flexibility; you give up the cache layer.

### Where caching moves: normalized client store and persisted queries

The caching problem does not disappear — it moves. Two patterns replace what HTTP caching used to provide.

**Normalized client-side cache.** Libraries like Apollo Client and urql maintain a local in-memory store keyed by object identity, not by query shape. When a query returns a `User` object with `id: "42"`, the client stores that object under a canonical key — usually something derived from the type name and id. If a later query returns the same `User` object as part of a different selection set, the client recognizes the identity and merges the new fields into the existing record rather than storing a second copy. When a mutation updates that user, the client invalidates the cached record by identity, and every active query that happened to include that user automatically re-renders with the fresh data.

This cache is powerful, but it lives in the client process. It does not help with cold starts, does not benefit users on other machines, and does not reduce load on your origin server across clients the way a shared CDN cache does.

**Persisted queries.** A persisted query (sometimes called an Automated Persisted Query, or APQ) flips the transport model. Instead of sending the full query text in every request body, the client sends a short hash — a content-addressed identifier for the query. The server looks up that hash in its registry and executes the corresponding query. If the server does not recognize the hash, it asks the client to re-send the full text so it can register it.

Why does this matter for caching? Because once queries are identified by a stable hash, you can send them over GET instead of POST. `/graphql?operationHash=abc123&variables=...` is a cacheable URL. A CDN can key on it. Edge caches can serve repeated requests with the same hash and variables without hitting your origin at all. Persisted queries restore edge caching — at the cost of requiring a deployment step to register queries ahead of time (or a round-trip negotiation on first use).

An Automated Persisted Query (APQ) request carries the hash instead of the query text:

```json
{
  "extensions": {
    "persistedQuery": {
      "version": 1,
      "sha256Hash": "ecf4edb46db40b5132295c0291d62fb65d6759a9f70b26e17ea826d0d3f4e6b"
    }
  },
  "variables": { "userId": "42" }
}
```

Persisted queries also have a security benefit that we will return to: they allow you to run an allow-list, rejecting any query whose hash the server does not recognize.

### The error model: partial success and null propagation

In REST, HTTP status codes carry semantic weight. A 200 means the operation succeeded. A 404 means the resource was not found. A 500 means something went wrong on the server. Clients branch on status codes.

GraphQL deliberately decouples operation success from transport success. The HTTP layer almost always returns 200 — the transport succeeded, the server understood the request and produced a response. Whether the data inside that response is complete is a different question entirely, answered by examining the response body.

A GraphQL response body has two top-level keys: `data` and `errors`. Either, both, or neither may be present. When a field resolver throws an exception or returns an unexpected value, GraphQL does not abort the entire response. It records the error in the `errors` array and proceeds with the rest of the execution tree. The `data` key might contain a rich, mostly-complete object graph alongside an `errors` array that describes which fields could not be resolved. This is called partial success: the response is simultaneously successful and failed, depending on which part of it you look at.

**Null propagation** is the mechanism GraphQL uses to handle field errors without corrupting adjacent data. When a resolver for a field fails, GraphQL nulls that field. If that field was declared non-null in the schema (using the `!` suffix in SDL), the null is not valid — it propagates upward to the nearest nullable parent, nulling that parent instead. The propagation continues until it reaches a nullable field or the root. In practice this means a field error in a deeply nested, non-null subtree can null out a large portion of the response. This is intentional: GraphQL guarantees that the `data` object always conforms to the schema's shape. A non-null field in the schema will never appear as null in `data` unless the entire subtree above it has been nulled out due to an error.

The practical consequence is that client developers must read the `errors` array on every response, not just on non-200 responses. An HTTP 200 with a non-empty `errors` array is a partial failure. A response with no `errors` key and a complete `data` object is a full success. The distinction matters and it requires explicit handling.

**The HTTP 200 on error** situation trips up teams migrating from REST. Monitoring tools that alert on non-200 status codes will be silent when GraphQL field errors occur. Application-layer error rates must be tracked by inspecting response bodies — either at the client, at a logging proxy, or in a GraphQL-aware APM layer. If you ship a GraphQL service without instrumenting the `errors` array, you will have blind spots in your error visibility.

### The DoS surface unique to GraphQL

REST APIs have natural query complexity bounds. A GET to `/users/42` returns one user. A GET to `/users` might return a paginated list. The surface area is bounded by what the server's route handlers do. The client can request a path; they cannot request an arbitrary computation graph.

GraphQL inverts this. The client describes the shape and depth of the computation, and the server executes it. This is the feature. The security consequence is that a client can request a computation that is arbitrarily expensive.

Three specific attack shapes matter:

**Deep nesting.** GraphQL schemas frequently have cycles or near-cycles in their type graph. A `User` has `friends`, which are `User` objects, each of which has `friends`, and so on. A query that nests this relationship twenty levels deep will cause the server to execute resolvers at every level of that tree. The total number of resolver calls grows exponentially with depth. A query that takes milliseconds at depth two might take minutes at depth twenty.

**Wide fan-out.** Even without deep nesting, a single query can request many fields across many types. If each field invokes a non-trivial resolver — one that makes a database query or calls a downstream service — a wide, shallow query can still generate a large number of downstream calls. Fan-out attacks don't require depth; they require breadth.

**Expensive fields.** Some fields are inherently expensive: full-text search, aggregate queries, or fields that join across large tables. A single request for one such field is fine. A request that includes dozens of them is not. Without per-field cost awareness, the server cannot distinguish a reasonable query from a pathological one.

### Mitigations layered

No single mitigation eliminates the GraphQL DoS surface. The production answer is a layered defense where each layer catches what the others miss.

**Depth limiting.** The simplest mitigation. Count the nesting depth of the incoming query's AST and reject any query that exceeds a configured maximum. A depth limit of eight or ten eliminates the exponential nesting attack at zero performance cost — the check runs on the parsed AST before any resolver executes. The tradeoff: legitimate deeply nested queries are also rejected. In practice, most real queries are shallow, and teams rarely need more than eight levels of nesting.

**Query complexity / cost scoring.** Assign a numeric cost to each field in the schema. Simple scalar fields might cost one point. List fields might cost ten, because they fan out into N child resolvers. Fields that call external services might cost twenty or fifty. Before execution, walk the query AST, accumulate costs, and reject any query whose total score exceeds a configured budget. This catches the wide fan-out attack that depth limiting misses. The tradeoff: cost assignment is manual and must be maintained as the schema evolves. An unscored new field implicitly gets a default cost, which might be wrong.

**Persisted / allow-listed queries.** The most aggressive mitigation. Only queries whose hash appears in a pre-registered registry are executed. Arbitrary query text is rejected outright. This eliminates the depth and complexity attack surfaces entirely, because the full universe of valid queries is fixed at deploy time. The tradeoff: it breaks the development experience — developers must register queries before running them — and it means ad-hoc exploration with tools like GraphiQL requires a special bypass for non-production environments. Schema changes can invalidate registered queries, requiring coordinated client and server deploys.

**Pagination caps.** Wherever a list field accepts a `first` or `limit` argument, enforce a server-side maximum. A query asking for `first: 10000` should be rejected or silently capped. Without this, a single query can pull unbounded rows from a database. This is less about computational depth and more about data volume, but the effect on server resources is equivalent.

**Timeouts.** Set a wall-clock timeout on query execution. If a query takes longer than, say, five seconds to resolve, abort it. This is a blunt instrument — it catches everything that slips through the other defenses, but it also affects legitimate slow queries. Timeouts are a safety net, not a primary defense.

**Disabling introspection in production.** GraphQL's introspection system lets any client ask the server for its full schema — every type, field, argument, and relationship. This is invaluable during development. In production it is a free schema map for an attacker: they can see the entire surface area of your API, identify expensive fields, find relationships to exploit for nesting attacks, and understand your data model without ever looking at your source code. Disabling introspection in production environments removes this reconnaissance capability. Teams that need schema access in production for legitimate tooling (schema-based clients, documentation generators) can expose introspection through a separately authenticated endpoint.

```mermaid
flowchart TD
    A[Incoming GraphQL query] --> B{"Depth > limit? (e.g. 8)"}
    B -->|Yes| R1[Reject before execution]
    B -->|No| C{"Complexity score > budget?"}
    C -->|Yes| R2[Reject before execution]
    C -->|No| D{"Allow-listed query? (if enforced)"}
    D -->|No, unknown hash| R3[Reject]
    D -->|Yes, or not enforced| E["Execute<br/>(pagination caps + timeout apply)"]
    E --> F[Return response]
```
*Each mitigation is a cheap check that runs before the next, more expensive one — depth and allow-listing reject at zero execution cost, timeouts are the last-resort net.*

### Tradeoff framing: flexibility vs. safety

Each mitigation narrows the query space that clients can send. Allow-listing narrows it to a fixed set. Depth limiting narrows the shape dimension. Complexity scoring narrows the cost dimension. The fully locked-down configuration — allow-listed queries, introspection off, tight timeouts — is operationally the safest but sacrifices the exploratory flexibility that makes GraphQL appealing in the first place.

The right position on this spectrum depends on the audience. An internal API consumed only by clients you control can afford stricter allow-listing because you control all the query registrations. A public API consumed by arbitrary third-party developers needs more flexibility, which means depth and complexity limits become more important (since you cannot enumerate all valid queries in advance). A development environment should have none of these restrictions in place, or developer experience suffers badly.

---

## The workflow (copy this)

Follow these five steps when operationalizing a new GraphQL service for production.

**Step 1: Inventory what was cached at the HTTP layer.**
List every GraphQL query the service exposes. For each query, ask: in a REST equivalent, would this response have been cached at the CDN, the browser, or a shared proxy? Note the expected cache lifetime. This gives you the gap you need to close.

**Step 2: Decide client-store vs. persisted-query strategy.**
For each query identified in Step 1, choose a caching home. Queries that benefit from per-client in-memory freshness (user-specific data) belong in the normalized client store. Queries that return shared, slowly-changing data (product catalogs, reference lists) are candidates for persisted queries sent over GET to an edge cache. Document the decision per query.

**Step 3: Define the error-surfacing contract for clients.**
Write down, explicitly, how clients must handle the `errors` array. At minimum: always check `errors` on every response; treat a non-empty `errors` array as a partial or full failure depending on whether `data` is also present; never rely on HTTP status codes as the sole signal of success. Distribute this as a client integration guide.

**Step 4: Set depth and complexity budgets.**
Inspect your schema. Find the deepest legitimate query your own clients send — this is your depth floor. Add a comfortable margin (typically two to four levels). Set this as your depth limit. Then walk through your schema's most expensive fields, assign relative cost weights, and add up the cost of your most expensive legitimate query. Set the complexity budget at some multiple of that cost. Start generous and tighten as you observe production traffic.

**Step 5: Decide introspection policy per environment.**
In development and staging: introspection on, no restrictions. In production: introspection off unless there is a specific, authenticated use case. Document the exception if you leave it on, and lock it behind authentication.

---

## Produce the artifact

The lesson handle is a one-page operational note. Fill in the bracketed sections for your specific service.

```markdown
# GraphQL Operational Note — [Service Name]
Prepared by: [Author]  |  Date: [Date]  |  Environment scope: production

---

## 1. Caching Strategy

**What HTTP used to cache for us:**
- [List the data previously cached at CDN/proxy/browser and its TTL]

**Where caching lives now:**

| Query / Data Type         | Cache Home            | Mechanism                        | Rationale                          |
|---------------------------|-----------------------|----------------------------------|------------------------------------|
| [Query name]              | Client normalized store | Apollo/urql identity cache      | User-specific; not shareable       |
| [Query name]              | Edge CDN              | Persisted query over GET         | Shared reference data; slow-change |
| [Query name]              | No cache (live)       | Fresh resolver on each request   | Requires real-time accuracy        |

---

## 2. Error-Surfacing Contract

**Rule 1:** HTTP status codes are not reliable error signals. Always inspect the response body.

**Rule 2:** A 200 response with a non-empty `errors` array is a partial or full failure.

**Rule 3:** Check whether `data` is present alongside `errors`:
  - `data` present + `errors` present → partial success; degrade gracefully for the null subtrees
  - `data` absent + `errors` present → full failure; treat as an error state

**Rule 4:** Field errors null upward to the nearest nullable parent. Clients must handle nulls at any level of the response shape.

**Monitoring commitment:** Error rates are tracked by inspecting `errors` array presence in responses, not by HTTP status. Alert threshold: [define threshold, e.g., >1% of responses contain errors].

---

## 3. DoS Mitigations

| Mitigation              | Configured Value         | Rationale                                                  |
|-------------------------|--------------------------|------------------------------------------------------------|
| Depth limit             | [e.g., max depth = 8]    | Eliminates exponential nesting at zero execution cost      |
| Complexity budget       | [e.g., max cost = 1000]  | Catches wide fan-out that depth limit misses               |
| Pagination cap          | [e.g., max first = 100]  | Prevents unbounded row fetches on list fields              |
| Execution timeout       | [e.g., 5 seconds]        | Safety net for anything that slips past other defenses     |
| Persisted queries       | [On / Off / Roadmap]     | Allow-list removes arbitrary query surface in production   |
| Introspection           | [Off in prod]            | Removes free schema reconnaissance for attackers           |

---

## 4. Open Questions / Revisit Dates

- [ ] [Any mitigation not yet implemented, with owner and target date]
- [ ] [Cost weights for newly added expensive fields — assign before next release]
- [ ] [Persisted query registration process — document if using APQ]
```

---

## Pitfalls

**Pitfall 1: Assuming HTTP caching still works.**
The tell: teams ship a GraphQL service and wonder why their CDN hit rate drops to near zero. They had aggressive cache-control headers on their REST endpoints and assumed GraphQL would inherit the same behavior.
Fix: Explicitly audit every query for cacheability at the start. Do not assume HTTP infrastructure carries over. Either set up persisted queries for shared data or accept that caching moves entirely client-side.

**Pitfall 2: Treating errors as all-or-nothing.**
The tell: client code checks `if (response.status !== 200) { showError() }` and completely ignores the `errors` array. Users see partial data rendered without any indication that parts of the response failed. Or the opposite: any non-empty `errors` array causes the entire UI to show an error state, even though `data` is mostly complete and useful.
Fix: Implement two distinct error-handling paths: one for complete failure (no `data`), one for partial failure (`data` present alongside `errors`). Show the valid data and degrade gracefully for the null portions.

**Pitfall 3: Leaking introspection in production as a free schema map.**
The tell: an attacker (or a curious competitor) sends an introspection query to the production endpoint and receives the complete schema, including field names that reveal internal data model details, potentially sensitive relationship paths, and expensive fields that are ideal targets for abuse.
Fix: Disable introspection in production as a default. Treat it as a privilege, not a default. If tooling genuinely requires introspection access in production, gate it behind authentication.

**Pitfall 4: No depth or complexity limit — open DoS.**
The tell: a staging environment stress test, or a production incident, reveals that a single malformed or malicious query caused the server's CPU to spike to 100% and all other requests to time out. The query had twelve levels of nested recursive relationships.
Fix: Set depth and complexity limits before the service goes live. These are configuration changes, not code changes — most GraphQL server libraries have middleware or plugins for both. Start with conservative values and loosen based on observed production query shapes.

**Pitfall 5: Persisted queries without an update path.**
The tell: the team implements persisted queries for security, then ships a schema change that adds a new field. Clients want to query that field immediately, but there is no process for registering the new query hash. Deployment is blocked. Or worse — the registration step is skipped, the query hash is unknown to the server, and the client silently gets rejections.
Fix: Define the query registration process before shipping persisted queries. Document whether you use compile-time registration (hashes embedded in the client build), an APQ negotiation round-trip, or a separate registration deploy. Make it a required step in the release checklist.

**Pitfall 6: Conflating field errors with transport errors.**
The tell: backend engineers instrument only HTTP-level errors in their APM dashboards. GraphQL field errors — resolver exceptions, downstream service failures, authorization denials — never appear in any alert. The service looks healthy by every metric, but users are experiencing silent partial failures constantly.
Fix: Add application-layer instrumentation that parses GraphQL response bodies and emits a metric whenever the `errors` array is non-empty. Many GraphQL server libraries emit this as a structured log or event automatically. Treat field error rate as a first-class SLI alongside latency and HTTP error rate.

---

## Terms used

- **Normalized cache**: A client-side store that indexes objects by identity (type + id) rather than by query shape. When two queries return the same object, they share a single cached record that updates atomically.

- **Persisted query**: A GraphQL query stored on the server under a content-hash identifier. Clients send only the hash at request time, enabling GET-based transport and CDN caching, and optionally enforcing an allow-list of known queries.

- **Partial success**: A GraphQL response state in which `data` and `errors` coexist — some fields resolved successfully, others failed. The HTTP status is 200; the application layer must inspect the body to determine which parts succeeded.

- **Errors array**: The top-level `errors` key in a GraphQL response body. Contains structured error objects, each including a message and the path within the response tree where the failure occurred.

- **Field error**: An error produced by a single resolver during query execution. It is recorded in the `errors` array and causes its field to be replaced with null in `data`, which may propagate up the tree.

- **Null propagation**: The rule that a field error nulls the failed field, and if that field is declared non-null in the schema, the null propagates upward to the nearest nullable ancestor, potentially nulling a large subtree.

- **Depth limiting**: A pre-execution check that counts the maximum nesting depth of a query's AST and rejects queries that exceed a configured threshold. Defends against exponential nesting attacks.

- **Query complexity**: A numeric score assigned to a query before execution by walking the AST and summing per-field cost weights. Queries that exceed a configured budget are rejected. Also called cost analysis.

- **Cost analysis**: The process of assigning numeric weights to schema fields based on their resolver expense, then summing those weights across a query to produce a complexity score. Used to enforce a per-query compute budget.

- **Introspection**: A built-in GraphQL capability that allows any client to query the server for its full schema — all types, fields, arguments, and relationships. Essential for developer tooling; a reconnaissance surface in production.

- **Allow-list (query)**: A server-side registry of permitted queries identified by hash. Any request with an unrecognized query hash is rejected. The strictest form of GraphQL access control.

- **DoS surface**: The set of request patterns that could exhaust server resources. In GraphQL, this includes deep nesting, wide fan-out, expensive individual fields, and unbounded list arguments — all of which are under client control.

---

## Going deeper

**Read:** The GraphQL Foundation's documentation on persisted queries describes both the compile-time registration model and the Automated Persisted Query negotiation flow. Understanding both helps you choose the right approach for your deployment model. The GraphQL over HTTP specification (a community working group document) clarifies the legitimate uses of GET vs. POST for GraphQL and describes how content-type negotiation works.

**Read:** Your GraphQL server library's documentation on validation rules and cost analysis plugins. Libraries for Node.js, Java, Python, and Go all have established patterns for plugging in custom validation — depth and complexity checks slot into the same validation pipeline that enforces schema conformance.

**Practice:** Take a schema you own or a public GraphQL API's schema. Identify the five fields you would classify as most expensive (because of fan-out, external calls, or aggregate queries). Assign relative cost weights. Write down what the most expensive plausible legitimate query looks like, sum its cost, and set a budget at twice that sum. Then write a query that would exceed the budget — verify that your intuition about the expensive fields is correct.

**Practice:** Implement the two-path error-handling contract from this lesson in a client you control. In one branch handle `!data && errors` (complete failure). In another handle `data && errors` (partial success). Verify that your monitoring surfaces field errors separately from HTTP errors.

**Bridge to Rung 6:** Everything in this lesson is a consequence of GraphQL's flexibility — the client drives the query shape, and the server adapts. If you are building an internal API where both sides are under your control and you do not need client-driven query composition, there is a different trade: give up the flexibility, fix the contract at deploy time, and gain back efficient binary transport, strong typing enforced at the wire level, and HTTP/2 multiplexing. That trade is gRPC, and it starts with a `.proto` file. Rung 6 builds the typed binary contract that eliminates the query-cost surface entirely — because in gRPC, the client cannot request more than what the contract defines.
