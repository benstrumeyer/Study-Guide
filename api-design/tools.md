# API Design: Tools

> The staff engineer's instrument panel for API design — the handful of tools that let you see what your contract actually promises, prove what a request actually did, and enforce that promise before a client ever depends on it. Most API bugs are invisible until you point one of these at them.

API design has an unusual property: the artifact you ship — a contract — is not directly observable. You can read the code and still not know what the API *promises*, because the promise lives in the exact combination of verb, status code, headers, and body shape that a caller comes to rely on. The tools below exist to make that invisible contract visible: to show you the real envelope on the wire, to pin the contract down as data, and to catch the moment you break it. A staff engineer doesn't reach for these to write the API — they reach for them to *know what the API is really doing*, which is a different and harder question.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `curl -i` / HTTPie / `.http` files | "What are the *exact* status, headers, and body on the wire — with no client in the way?" | The instant a response looks wrong; to isolate server behavior from client behavior |
| Browser DevTools → Network panel | "What did the *real* client actually send and receive, including CORS and timing?" | Debugging a browser-facing call; when curl works but the app doesn't |
| OpenAPI spec + typed codegen | "What is the contract, as a machine-readable source of truth?" | Designing a new surface; catching a mismatched field at compile time instead of in prod |
| Schema validator at the edge (Zod) | "Is this input valid, and if not, exactly which field failed?" | Every mutating endpoint; turning a would-be 500 into a precise 400 |
| Contract-test snapshot in CI | "Does this change break a client that worked yesterday?" | Every schema/event change, as a deploy gate |
| Redis (idempotency + rate-limit store) | "Have I seen this operation before, and how much has this caller spent?" | Retry-safety on POST; quota enforcement across many server instances |
| gRPC `.proto` + reflection tooling | "What does this binary RPC surface expose, and can I call it by hand?" | Internal service-to-service debugging where there's no URL to curl |
| GraphQL introspection + query-plan view | "What fields exist, and which subgraphs will a query actually hit?" | Diagnosing over-fetching, N+1, or a federated plan |
| Gateway / reverse-proxy access logs | "Where in the ingress path did this request get rejected or reshaped?" | Any failure that might be the gateway, not the service |
| Structured request logs + trace IDs | "What was the full lifecycle of *this one* request across services?" | Correlating a client-reported failure to a specific server-side event |

## Core tools, deeply

### `curl -i` (and its friends HTTPie, `.http` files)

**What it is.** A way to fire a raw HTTP request from the terminal and see the unvarnished response — status line, every header, and the body — with nothing between you and the server. `curl -i` prints the status and headers alongside the body in one shot; HTTPie and VS Code's REST Client (`.http` files) are the same idea with nicer formatting and reusable saved snippets.

**How a staff engineer actually uses it.** Not to "test that it works" — to *isolate*. The single most valuable move in API debugging is cutting the client out of the loop. When a frontend engineer says "the create endpoint is broken," you don't open their code; you fire the exact POST by hand and read the envelope. If curl gets a clean `201` with a `Location` header, the contract is fine and the bug is in the client (or in CORS, or in serialization). If curl gets a `200` where it should be `201`, or a `500` where it should be `400`, you've localized the fault to the server in thirty seconds. You also use it to confirm the *unglamorous* parts of the contract that UIs hide: that a `DELETE` really returns `204` with an empty body, that a `404` carries the RFC 7807 error envelope and not a stack trace, that `PATCH` left the untouched fields alone.

**One power move.** Fire the *same* request twice back-to-back and compare. This is how you smoke-test idempotency by hand: two identical `POST /charge` calls with the same idempotency key should return the same `chargeId`, and a `GET` of the resulting resource should show one charge, not two. Two identical calls that produce two resources is a duplicate-side-effect bug you just caught before a customer did.

**Blind spot.** curl tells you nothing about what a *browser* will do. It doesn't run CORS preflight, it doesn't enforce `Access-Control-Expose-Headers`, and it happily reads headers a browser would hide. A route that's perfect under curl can still be broken for a web client. curl proves the server's contract; it cannot prove the browser can consume it.

### Browser DevTools → Network panel

**What it is.** The panel that shows every request the real client made — method, URL, status, request and response headers, payload, response body, and a timing waterfall.

**How a staff engineer actually uses it.** As the tie-breaker when "it works in curl but not in the app." The Network panel is where you see the things curl can't: the CORS preflight `OPTIONS` that failed before your real request ever ran, the `Content-Type` the client actually sent (often not what the developer thinks), the custom header like `X-Total-Count` that's present on the wire but invisible to `fetch` because the server never listed it in `Access-Control-Expose-Headers`. You read the waterfall not for micro-optimization but to distinguish "the server is slow" from "the client fired six sequential round-trips because the API forces N calls for related data" — an over-fetching/under-fetching design smell, not a performance bug.

**One power move.** "Copy as cURL" on a failing request, then replay it in the terminal. This instantly bridges the two tools: you take the browser's exact request — every header, cookie, and body byte — and re-run it without the browser, splitting a client bug from a contract bug with zero guesswork about what the client "really" sent.

**Blind spot.** It only shows requests this browser, on this origin, actually made. It can't show you what a mobile app on an old build sends, or what a server-to-server caller does — precisely the clients most likely to break on a contract change. Browser-visible traffic is a biased sample of your real client population.

### OpenAPI spec + typed codegen

**What it is.** A machine-readable description of every path, parameter, and response shape (the REST equivalent of a `.proto` file), plus tooling that turns that spec into typed client code at build time — `openapi-typescript` generating types, `openapi-fetch` wrapping calls so a mismatched field is a compile error.

**How a staff engineer actually uses it.** As the single source of truth that both sides agree on *before* code exists, and as a lint target in CI. The staff move is to treat the spec as the contract and the implementation as a follow-on — design the envelope (status codes, error shapes, pagination params) in the spec, review *that*, and only then build. Downstream, a generated client means a breaking change to the spec turns into a red build in every consumer that regenerates, which is exactly where you want to discover it. This is how you buy gRPC-style compile-time safety without giving up HTTP's caching and tooling story.

**One power move.** Wire spec-drift detection into CI: generate the spec from the running server (or validate the running server against the checked-in spec) and fail the build if they diverge. This closes the classic gap where the documented contract and the deployed contract quietly drift apart until an integrator files a bug.

**Blind spot.** The spec describes *shape*, not *behavior*. It cannot tell you that your `PUT` nulls out omitted fields, that your POST isn't idempotent under retry, or that your offset pagination skips rows under concurrent writes. A perfectly-valid OpenAPI document can describe a semantically broken API. Shape conformance is necessary, never sufficient.

### Schema validation at the edge (Zod)

**What it is.** A validation library that checks an incoming body against a schema and, in the same call, hands your handler a fully-typed, guaranteed-valid value — or returns a structured list of exactly which fields failed and why.

**How a staff engineer actually uses it.** As the boundary that converts untyped, untrusted input into typed, trusted data in one place, so no handler ever hand-writes an `if`-forest. The real value isn't type safety — it's the *error contract*. A `safeParse` failure becomes a precise `400` with a machine-readable `issues` array (field + what was wrong), which is the difference between an API that helps a caller fix their mistake and one that stonewalls them with a generic 500. Staff engineers put the validator at the very edge, before any business logic, because a validation failure is a *client* error (`4xx`) and must never be allowed to surface as a *server* error (`5xx`) deeper in the stack.

**One power move.** Reuse the same schema for validation *and* for the OpenAPI/response types, so the thing you validate against and the thing you document are provably the same object — no drift between "what the docs say" and "what the server accepts."

**Blind spot.** It validates one request in isolation. It cannot see cross-field or cross-request invariants that depend on stored state — "this idempotency key was already used," "this cursor is stale," "this version's field split hasn't been applied." Edge validation guarantees a well-formed request, never a legal one.

### Contract-test snapshot in CI

**What it is.** A stored snapshot of your API or event schema plus a CI job that diffs a proposed change against it and classifies the change as breaking (remove a required field, rename, narrow a type, add a required field) or safe (add an optional field, widen a type), failing the build on anything breaking.

**How a staff engineer actually uses it.** As the mechanism that lets a long-lived contract survive years without breaking last year's client. The rule it encodes — *be liberal in what you accept, conservative in what you remove* — is impossible to enforce by human vigilance across dozens of PRs, so you make it a gate. The staff framing: a breaking change isn't forbidden, it's *routed* — it must go through a new version boundary (a `/v2`, a new event type) rather than mutating the existing shape in place. The contract test is what forces that routing to happen instead of a well-meaning "small tweak" silently shattering downstream consumers.

**One power move.** Run the consumer's own recorded expectations against your provider in CI (consumer-driven contract testing), so you fail *before* deploy on exactly the fields a real consumer depends on — not on your guess about what they might use.

**Blind spot.** It only catches changes to fields something has *snapshotted*. A field no test covers can break freely, and a *semantic* change that keeps the shape identical — you kept the `status` field but changed when `"done"` is emitted — sails straight through. It guards structure, not meaning.

### Redis (idempotency + rate-limit store)

**What it is.** A fast shared key-value store that, in this domain, does two jobs: it holds the idempotency-key → result mapping that makes retried POSTs safe, and it holds the per-client counters (token buckets, or sorted sets for sliding windows) that enforce quotas across many server instances at once.

**How a staff engineer actually uses it.** As the shared brain that makes stateless app servers behave consistently. Idempotency and rate limiting both fail the moment each server instance keeps its own count — a caller load-balanced across ten instances gets ten times the quota, and a retry that lands on a different instance duplicates the side effect. Putting the state in Redis is what makes "exactly once" and "N requests per window" true globally. Staff engineers care most about the *atomicity*: a first-write-wins insert for idempotency, and a prune-insert-count sequence pipelined into a single round trip for sliding-window limits, so two concurrent requests can't both think they're the first.

**One power move.** Design the quota/idempotency path to *fail open on the non-critical check and fail closed on the critical one*. When Redis is unreachable, treating a quota check as "allowed" keeps traffic flowing (a brief over-limit is survivable), while still rejecting genuinely malformed requests. Deciding which dependency is allowed to fail open, before the outage, is the staff move.

**Blind spot.** Redis state is fast but not durable by default, and its TTLs are a footgun: an idempotency record that expires before a slow client retries turns a "safe replay" back into a "duplicate side effect." The store tells you a key exists *now*; it can't promise it existed for the whole retry window a client might use.

### gRPC `.proto` + reflection tooling; GraphQL introspection + query-plan view

**What it is.** For gRPC: the `.proto` schema is the contract, and a reflection-capable client lets you call a binary RPC surface by hand even though there's no URL to curl. For GraphQL: introspection (`__schema`) exposes the full type graph at runtime, and a query-plan view shows which subgraphs a federated query will actually fetch and in what order.

**How a staff engineer actually uses it.** These are the "curl equivalents" for the non-REST surfaces — the way you inspect a contract you can't just hit with a browser. On the gRPC side you use reflection to confirm a method's real request/response messages when the generated client and the running server disagree. On the GraphQL side, introspection tells you what's *possible* and the query plan tells you what a specific query will *cost*: which subgraph gets called, which calls run in parallel, and — critically — which subgraphs get *pruned* because the query never selected their fields.

**One power move.** Read the query plan to catch an N+1 before it ships: if the plan shows a per-item fetch at a nesting level, that's the signature of a resolver that needs a batching loader, visible in the plan long before it shows up as prod latency.

**Blind spot.** Introspection and reflection show the schema, never the runtime cost against *real data volume*. A plan that looks clean on three seed rows can melt under a production graph with deep nesting and large fan-out. The shape of the query is not its price.

### Gateway / reverse-proxy access logs

**What it is.** The request log at the single ingress every call passes through before reaching any service — where auth, style-guide linting, and quota enforcement happen centrally.

**How a staff engineer actually uses it.** As the first place to look when a request fails in a way the service never saw. A `422` from a style-lint rule (missing `X-Client-Id`, non-JSON `Content-Type`, mixed-case path) or a `429` from the limiter is generated *at the gateway* — the service log will show nothing, because the request never got there. The staff instinct on any "the service returned an error I can't find in the service logs" is: check whether the gateway rejected or reshaped it first.

**One power move.** Bypass the gateway and hit the service directly (from inside the network) to cleanly split "gateway rejected it" from "service mishandled it" — the single fastest bisection in a layered ingress.

**Blind spot.** The gateway sees the request as it arrives at the edge, not as the *client* constructed it. If a client SDK mangles a request before sending, or a CDN rewrites it, the gateway log shows the already-transformed version and quietly hides the real origin of the corruption.

### Structured request logs + trace IDs

**What it is.** Per-request log lines carrying a correlation/trace ID that follows one logical request across every hop — gateway, service, downstream calls — so you can reconstruct a single request's whole lifecycle.

**How a staff engineer actually uses it.** To turn "a customer says their charge failed at 2:03pm" into one specific request's story. Without a shared trace ID you're grepping timestamps across services and guessing; with one you pull the entire path of that exact call. Staff engineers insist the trace ID be *client-visible* (returned in a response header or error body) so a bug report can carry the ID straight to the log line — collapsing a support round-trip into a single lookup.

**One power move.** Log the idempotency key and the resolved API version on every mutating request. When a duplicate-charge or wrong-shape bug appears, those two fields instantly tell you whether it was a retry replay and which version's translation layer handled it — the two most common culprits, pre-answered.

**Blind spot.** Logs only contain what you chose to log, and the reflex to redact means the offending field is often the one scrubbed out. A trace can prove *that* a request failed and *where*, while omitting the payload detail that explains *why*. You see the path, not always the poison.

## Choosing under pressure

- **"A response looks wrong (unexpected status, missing header, wrong body)."** Reach for `curl -i` first, always. Reproduce the exact call by hand to confirm the server's real envelope before you touch any client code. If curl is clean but the browser fails, move to the Network panel — the fault is in CORS, serialization, or the client, not the contract.

- **"A client that worked yesterday is suddenly broken."** Assume a contract change until proven otherwise. Diff the deployed schema against the contract-test snapshot; if a breaking change slipped through (removed/renamed/narrowed field), that's your answer. This is a versioning failure, and the fix is usually to restore the old shape behind a version boundary, not to patch the client.

- **"Requests are being rejected and the service logs are empty."** Go to the gateway logs — a request the service never saw was killed at ingress (style-lint `422`, quota `429`, auth reject). Then bypass the gateway and hit the service directly to confirm the service itself is healthy.

- **"The API is slow / making too many calls."** For REST, the Network waterfall tells you whether it's one slow response or N sequential round-trips (an under-fetching design problem). For GraphQL, read the query plan for a per-item fetch signature — that's N+1, and the fix is a batching loader, not a bigger database.

## Setup that pays rent

The incident is not the time to add logging. Everything here is cheap to wire in on day one and priceless the day something breaks:

- **A checked-in OpenAPI (or `.proto`, or GraphQL SDL) spec, validated against the running server in CI.** This is the artifact that makes "what does the API promise" answerable at all. Retrofitting it after the fact means reverse-engineering your own contract from handlers.
- **A contract-test snapshot as a deploy gate.** Establish it *before* you have external clients, because its whole value is catching the first breaking change — and by the time you have clients, the change that breaks them is already in flight.
- **Trace/correlation IDs on every request, surfaced to the client.** Instrument this before you need it, because you cannot retroactively add a trace ID to the request that already failed. Log the idempotency key and resolved version alongside it.
- **Edge validation on every mutating endpoint from the first commit.** A route that ships without it will leak client mistakes as `5xx`s, and by the time you notice, callers have already built retries around the wrong error class.
- **The idempotency and rate-limit state in a shared store (not per-instance memory) from the start.** The single-instance version works in dev and silently breaks the moment you scale to two instances — which is exactly when you're too busy to debug it.
- **`Access-Control-Expose-Headers` set for every custom header a browser client must read.** Decide this when you add the header, not when a frontend engineer reports that `X-Total-Count` is mysteriously `null` in `fetch`.

The pattern across all of these: a contract is only as real as your ability to *observe and enforce* it. Wire the observation and the enforcement in while the API is calm, and every future incident starts with evidence instead of a guess.
