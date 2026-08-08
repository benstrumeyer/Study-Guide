Api Design. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/high-level-lesson.md)
5. [Http Verb Explorer](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L01-http-verb-explorer.md)
6. [Crud Todos](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L02-crud-todos.md)
7. [Resource Modeling](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L03-resource-modeling.md)
8. [Idempotency Keys](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L04-idempotency-keys.md)
9. [Api Versioning](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L05-api-versioning.md)
10. [Protocol Tradeoffs](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L06-protocol-tradeoffs.md)
11. [Batch Lro](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L07-batch-lro.md)
12. [Realtime Event Streams](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L08-realtime-event-streams.md)
13. [Api Gateway Platform](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L09-api-gateway-platform.md)
14. [Federated Graph](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/lessons/L10-federated-graph.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/api-design/dictionary.md)


Part 1. Index.

API Design.

The ladder.
HTTP verb explorer, The request/response envelope, method, URL, headers, body, and the status codes and headers (201 + Location, 204 no body, 404 error envelope) that carry the meaning.
CRUD routes & input validation, One resource with GET/POST/PATCH/DELETE, correct explicit status codes, the route param vs query param vs body split, and schema validation at the boundary returning structured 400s.
Resource modeling & pagination, Flat vs nested routes, one uniform RFC 7807 shaped error envelope, offset pagination's ghost row bug vs keyset/cursor stability, plus field selection allowlists and content negotiation.
Idempotency keys, Making POST safe to retry when the response is lost, client generated keys, a server side key to result store that replays instead of repeating work, proven by a ledger that stays at one charge.
API versioning, Evolving a shipped contract via URL prefix, version header, or content negotiation, with a translation layer over one shared store and Deprecation/Sunset/Link headers signaling the runway.
Protocol choice: REST vs gRPC vs GraphQL, REST's HTTP cacheability vs over fetching, gRPC's schema first binary HTTP/2 streaming, GraphQL's client driven shape and N+1 trap, and OpenAPI as REST's machine readable contract for typed codegen.
Batch endpoints & long running operations, Best effort batching with per item results and 200/207/422 aggregate codes, and the 202 Accepted + poll URL pattern for work that cannot finish inside the request.
Realtime delivery, Polling, SSE, WebSockets, and webhooks compared as transports, a token bucket rate limiter returning 429 + Retry After, and a contract test gate classifying breaking vs safe schema changes.
API gateway platform, One door enforcing ordered style guide lint rules (422 with violations) and sliding window quotas via a Redis sorted set, plus rules registry, audit log, health endpoint, and deliberate fail open degradation.
GraphQL Federation, Independently owned subgraphs composed into a supergraph via @key and @external entity resolution, with build time schema composition and a query plan that sequences, parallelizes, and prunes subgraph fetches.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

API Design, Rubric.

Ten levels, one per lesson in this guide, in ladder order. Each level says what you can actually do at that rung, and then names the honest signal that you are stuck between that level and the next, the thing that is still true of your work even after you can describe the concept out loud.

Score yourself on what you can build and defend under real conditions, not on what you have read about.

Using this rubric.
Levels 1, 3 are the contract of one service: envelopes, correct codes, a coherent resource graph.
Levels 4, 5 are surviving reality: retries and time. Both exist because the network and your clients are not under your control.
Levels 6, 8 are shape and delivery: which protocol, how many results per call, and who initiates.
Levels 9, 10 are platform: enforcing rules across many services, then composing across many teams.

Do not skip a rung because the vocabulary is familiar. The stuck signals are written to catch exactly that, each one describes work that looks correct until the next lesson's pressure is applied to it.

See also: Concepts, the route up, Tools, Debugging, High level lesson.


Part 3. Concepts.

API Design, Concepts.

The route up. This guide climbs in one direction: from the envelope on the wire, to the contract of a single service, to surviving retries and time, to choosing a shape and a delivery model, and finally to governing and composing many services. Each rung exists because the previous rung's design breaks under a new kind of pressure. Work the Handle at each level before climbing, the handle is the smallest thing you can actually build that proves you hold the rung.
HTTP verb explorer.

Cluster: the request and response envelope, and the meaning carried by method, status code, and headers.

Everything else in this guide is a convention layered on two text messages. The request carries a method (the semantics of the operation), a URL (what it applies to), headers (metadata, the content type you are sending, the type you will accept), and an optional body. The response carries a status code in one of five families, headers, and a body that is sometimes deliberately empty. The five verbs you use constantly divide cleanly: GET is safe and cacheable with no body, POST creates or commands and is not idempotent, PUT fully replaces, PATCH merges a partial change, DELETE removes.

The distinctions that matter are the ones you can see on the wire. A create returns with a Location header naming the new resource, not a with an id buried in the body. A delete returns and no body, because the resource is gone. A miss returns with a structured error envelope, a standard problem shape with type, title, status, detail, not silence. Headers carry out of band information the body should not, such as a total count alongside a list. And PATCH with only a name leaves the other fields intact while PUT with only a name nulls them out: same looking call, different contract.

This lesson is placed first because the rest of the ladder is a sequence of decisions about which code, which header, and which verb, and you cannot make those decisions if the envelope is still opaque.

Handle: Stand up one in memory resource with all five verbs. For each call, write down the status code you expect before you fire it, then open the Network panel and check. Specifically prove three things to yourself: the Location header appears on the create, a follow up read after a delete returns with a JSON error body, and PATCH with one field preserves the field you omitted while PUT with the same body does not.
CRUD routes & input validation.

Cluster: one resource, four operations, correct codes on every path, and a validated boundary so handlers only see clean data.

Level 1 taught you to read the envelope. This level makes you emit it correctly under your own hand. The framework will not infer your intent: a status code other than the default has to be set explicitly, which is why, and every 4xx are things you actively choose. Returning on a create is wrong in a specific, checkable way, the caller cannot tell whether anything was created.

The second half is the split between the three places data arrives, which is the most common beginner confusion: a route param identifies which resource, a query param filters or paginates a collection, and a body carries the payload for creates and updates. Keeping them in their roles is what makes an API predictable before anyone reads its docs.

The third half, and it is a full half, is validation at the boundary. A schema parse at the edge either hands the handler a fully typed, guaranteed valid value or hands you a structured failure you can return as a with the specific issues listed. One parse replaces a forest of if statements and gives you the types for free. Without it, bad input becomes a runtime crash surfaced as an opaque, which is the difference between an API a client can debug against and one they can only guess at.

Handle: Build a single resource with create, list, read, partial update, and delete. Make every failure path explicit: a malformed body returns with the parse issues, a missing id returns with the same envelope shape as every other error, and the delete of a nonexistent id returns rather than pretending to succeed. Add a boolean filter as a query param on the list route and validate it. Then check your log against a status code table and confirm each operation lands on the right code.
Resource modeling & pagination.

Cluster: how resources relate, how errors are shaped uniformly, and how you page through data that is changing underneath you.

One correct resource does not make an API. This rung is where a collection of resources becomes coherent. The relationship question, flat  or nested, gets a rule instead of a preference: nest when the child route only makes sense under the parent and the parent id is enough to scope the query; go flat when clients need the child list independent of any one parent. The error question gets a rule too: the status code tells the client the class of problem, the envelope tells it the details, and every 4xx and 5xx returns the same envelope so clients parse one branch rather than switching on message strings.

Then pagination, which is where the lesson earns its place in the ladder. Offset pagination is plus a count query, trivial to write, and it silently corrupts. Insert a row while a client is between pages and every subsequent row shifts by one: the client skips a row or sees a duplicate. Cursor (keyset) pagination replaces arithmetic position with a value in the data, an opaque pointer to the last row seen, turned into a filter. No concurrent insert can skip or double a row, because position is defined by the data rather than by a count. The cost is real: no random jump to page 5, and a slightly harder implementation. The tradeoff is: offset for small or static sets, cursor for anything live.

Two smaller ideas ride along, and both are about not leaking your schema. Field selection lets a client ask for three of your eight columns, validated against an allowlist before it becomes a dynamic column list, because user input near a query builder is exactly where injection lives. Content negotiation lets one URL serve multiple formats by inspecting the accept header, keeping format out of the path.

Handle: Model three related resources against a real database. Expose one nested route and one flat route over the same relationship and write a sentence justifying each choice. Then build one list endpoint that supports both pagination strategies behind a switch, with limit clamped, sort validated, and fields checked against an allowlist. Prove the ghost row: paginate to page 2 in offset mode, insert a row, and watch a row you already saw reappear, then repeat the same experiment in cursor mode and watch it not happen.
Idempotency keys.

Cluster: making an operation exactly once when the method is not idempotent and the network is not reliable.

Everything so far assumed each request arrives once. It does not. The precise failure is narrow and unavoidable: the request succeeds on the server and the response is lost, a dropped connection, a timeout. The client now cannot distinguish success from failure, and a sensible client retries. GET, PUT, and DELETE shrug this off by construction; POST means "do something new," so a retry means a duplicate charge, a duplicate order, a double send.

The fix makes the operation idempotent even though the method is not. The client generates a unique key per logical operation and resends the same key on every retry. The server keys a store on it: first time, do the work and persist; every time after, return the stored result verbatim and do no new work. The proof is a single number, double fire one $50 charge with one key and the ledger reads total 50, count 1, not 100.

The store being an in process map is a teaching choice for isolation. In production it is Redis with a TTL, or a table with a uniqueness constraint on the key. The contract does not change: same key in, same result out, work done exactly once. This belongs directly after resource modeling because it is the first lesson where the client's behavior, not your handler, is part of the design, and it is the pattern L07's batch retry story leans on.

Handle: Build a create style endpoint that takes a client supplied key alongside its payload, and back it with a ledger you can inspect. Fire two concurrent requests with the same key and make the response tell you which one did the work and which one replayed. Then check the ledger total. Change the store from a map to Redis or a table with a unique constraint and confirm the endpoint's contract did not move.
API versioning.

Cluster: evolving a shipped contract when you cannot update every client at once.

L04 handled the failure that happens in seconds. This one handles the failure that happens over months. The moment you rename, split, or remove a field, every client reading that field breaks, and you cannot push a fix to all of them simultaneously, because some are mobile apps in an app store review queue and some belong to teams you do not control. So the old shape stays alive behind a version boundary while new clients move to the new one.

There are three ways to express that boundary, and they trade the same currency differently:

The translation layer is the part people skip and regret. Both versions share one canonical store; the old version's handlers adapt inbound old shaped payloads into the canonical model and adapt canonical records back out into the old shape. Forking storage per version is how you end up with two divergent products.

The deprecation signal is what turns "we'll remove it someday" into something a client can automate against: a deprecation date, a sunset date after which the endpoint stops responding, and a machine readable link to the replacement. A client can parse the sunset date and alert its own on call before the deadline instead of discovering it in an outage.

Handle: Take one resource and make a genuinely breaking change to it, split one field into two, or add a field the old shape did not have. Serve both versions live under all three boundary strategies against a single shared store. Attach deprecation, sunset, and successor link headers to the old version only, and confirm from the response headers that the new version carries none of them. Then write the schema diff in two lines and use it to explain why the old version cannot simply be deleted.
Protocol choice: REST vs gRPC vs GraphQL.

Cluster: three answers to "how should two programs talk," and the situations each one actually fits.

Up to here, HTTP shaped REST was an assumption. This rung turns it into a decision. The point is not which is best, it is which fits.

REST is a style on top of HTTP that uses HTTP's uniform interface on purpose: the URL is identity, the verb is the operation, status codes carry semantics, and every request is self contained. Because it rides plain HTTP, every cache layer that already exists, browser, CDN, reverse proxy, understands it for free. That is REST's decisive advantage for public APIs. The cost is that the server decides which fields come back, so clients over fetch, and related data takes extra round trips.

gRPC is contract first and binary. The schema file is the API; a compiler generates client stubs and server skeletons, so you cannot send a field the schema does not have. Messages serialize to compact binary rather than JSON, and the transport multiplexes many streams over one connection, which is what enables unary, server streaming, client streaming, and bidirectional modes. There is no meaningful URL per operation, all calls hit a single path derived from service and method name. The cost is that you cannot casually inspect it from a terminal, and browsers need a proxy layer.

GraphQL decouples the data graph from how clients consume it. One endpoint, and the client's query names exactly the fields it needs, so over fetching disappears. The schema is strongly typed and introspectable at runtime, which is what makes its tooling so good. Two costs: arbitrary nesting invites the N+1 resolver trap (the fix is batching and caching all data source calls within a request tick), and HTTP level caching effectively breaks because everything is a POST, you need a normalized client side cache instead.

That last point generalizes into the sharpest observation in the lesson: a single endpoint model always POSTs, which is exactly why it cannot be HTTP cached. Protocol choice is largely a choice about who gets to decide the response shape and what you give up in the caching layer to get it.

Finally, OpenAPI is REST's machine readable contract, the analogue of a schema file, and generating types from it gives a REST client compile time safety without abandoning standard HTTP semantics.

Handle: Expose the same small catalogue over two surfaces at once: a resource oriented surface with real verbs and status codes, and a single endpoint RPC surface that takes a method name and params and always returns HTTP 200 with success or error in the body. Fire the same logical operation against both and log protocol, operation, latency, and response size side by side. Then write down, from your own log, two things: what the RPC envelope costs you at the caching layer, and what the resource surface costs you in round trips. Serve a machine readable spec from the resource surface and describe what a generated typed client would buy you.
Batch endpoints & long running operations.

Cluster: many outcomes in one response, and work that cannot finish inside the request.

Now that the protocol is a choice, the shape of an operation becomes one too. Two shapes break the one request one outcome assumption.

Batch with partial failure. Send N items and some succeed while others do not. Three designs exist: all or nothing transactional (simple, but you lose five good items over one bad one), first failure abort (predictable and wasteful), and best effort (process each item independently, return a result per item). Best effort is usually right, and it needs the status code to describe the aggregate: all succeeded, mixed via a multi status code, all failed. Per item errors use the same standard problem shape from L01 and L03, so a client machine reads the failure instead of string matching a message. And the retry story points straight back at L04: the successful items are already committed, so a client re submits only the failed ids, which is only safe if those creates carry idempotency keys.

Long running operations. Report generation, transcoding, large exports, inference, work that will not finish inside an HTTP timeout. The pattern separates acceptance from completion: the create returns immediately with a job id and a poll URL, having only recorded the job and kicked off async work; a job endpoint reports state moving with a progress value and eventually a result or an error; and a well behaved client backs off rather than hammering. is not an error, it is a deliberate handoff.

The simulated timers and in process job map are stand ins. Swap them for a durable queue and a real table and the poll API is unchanged, which is the design's whole point.

Handle: Build a batch endpoint that takes a bounded list, validates the envelope before touching any item, then processes each item independently and returns a per item result with a standard problem shape on failures. Craft an input that mixes successes and failures and confirm the aggregate status code differs from both the all success and all failure cases. Then build an async job: return acceptance immediately with a poll URL, drive progress in the background, poll it from a client, and make sure the failure path surfaces a real error rather than a hang. Launch several jobs at once and watch them race.
Realtime delivery.

Cluster: four transports for getting server events to a client, plus the two controls that keep the endpoint alive, rate limiting and a contract gate.

L07 ended with a client that has to keep asking. This rung is about who initiates, and it is a genuine four way tradeoff rather than a ranking.

The token bucket is worth understanding precisely, because it is why the limiter feels fair: a rigid per second window punishes a client that was idle and then needs a burst, while a bucket that refills continuously lets that client spend accumulated tokens at once and still bounds sustained throughput.

The second control is the one that outlives everything else in this guide: the contract gate. An API contract is a promise to every consumer, and it can only change under one rule, be liberal in what you accept, be conservative in what you remove. Removing a field, renaming one, narrowing a type, and adding a required field are all breaking, because consumers crash on what is missing or fail to validate what changed. Adding an optional field and widening a type are safe, because consumers ignore unknown keys and existing values still validate. Snapshot the schema, diff it in CI, and fail the build on any breaking rule. That is the mechanism behind L05's whole story: versioning is what you do when the gate legitimately has to be crossed.

Handle: Publish a stream of events from a server into a small ring buffer and consume the same stream two ways at once, a cursor based poll loop and a streaming push connection, with both logs on screen. Fire a manual event and watch the latency gap directly. Put a token bucket in front of both endpoints and hammer one until you see the rejection status and its retry header. Then serve your event schema from an endpoint, write down five candidate changes to it, and for each one decide whether a CI gate should pass or fail, and say why in one sentence.
API gateway platform.

Cluster: enforcing auth, identity, quotas, and style rules once at a single door instead of in every service.

Every control so far lived inside one service. Multiply that by an organization and the controls drift: one service uses mixed case paths, another never sends a caller identity, a third re implements quotas slightly differently. A gateway is a reverse proxy that every request passes through first, so upstreams only ever see pre vetted, pre stamped requests and never implement cross cutting concerns themselves.

Three ideas here are the actual content. First, fail fast with structure: a lint violation returns a code that names the class of problem plus a list of exactly which rules were broken, so the caller fixes it without a support ticket, and the rulebook itself is fetchable, so a caller can learn the rules before sending anything. Second, sliding window beats fixed window: a fixed counter that resets at a sharp boundary lets a client fire a full quota just before the reset and another immediately after, sneaking double the intended rate across the seam; looking back exactly one window per request removes the seam entirely. Third, degrade on purpose: when the quota store is unreachable, the gateway keeps serving with quota checks failing open while linting continues, and it says so on its health endpoint rather than pretending.

The supporting surface is what makes it a platform rather than a proxy: a registry endpoint publishing the rules, a quota inspection endpoint that does not consume a slot, an audit log of every decision, a dry run linter so callers can test a request without routing it, and a health endpoint a load balancer can use to pull an instance from rotation.

Handle: Put a gateway in front of two stub upstreams. Enforce three ordered style rules and return a structured rejection listing every violation, not just the first. Add a sliding window quota keyed by caller and flood it with more concurrent requests than the limit, confirm from the audit log that the first batch succeeds and the remainder are rejected with a retry header. Expose the rulebook, a non consuming quota inspector, and a health endpoint. Then kill the quota store and confirm the gateway still lints, still serves, and still tells you it is degraded.
GraphQL Federation.

Cluster: composing independently owned services into one schema clients query as if it were a monolith.

The gateway solved governance but left the client doing composition, it still has to know which service holds which piece. Federation is the last rung because it only makes sense once everything below it holds: independently deployed services (L09), a protocol whose schema is the contract (L06), and a hard rule about breaking changes (L08) enforced in CI.

Each service publishes a partial schema describing the types it owns and how it extends types it does not. The mechanism is a protocol, not a shared database. A subgraph marks its identifying field with a key directive, which declares: give me this key and I will resolve any field of this type. A subgraph that references a type it does not own marks that field external, "I point at this, I do not own it", and the gateway resolves it by calling the owning subgraph with entity representations carrying the type name and the key. The client never sees any of this; it asked for a nested field and got one.

At query time the gateway builds a query plan: a dependency ordered graph of subgraph fetches. Independent fetches run in parallel; a fetch that needs a key from an earlier result is sequenced behind it; and a subgraph is pruned entirely when the selection set never touches its fields, ask for users and their products and the reviews service is never called at all. The fragments come back as JSON and get merged into one response tree matching the client's selection set.

Before any of that runs, composition happens at build time: the router reads each subgraph's schema, validates that key types agree across services, checks for conflicts, and produces the composed supergraph. That build time artifact is precisely why a schema registry and schema checks in CI are the deployment gate, you catch a breaking change before it reaches the gateway, not after.

And the reason to accept all this machinery is ownership: each subgraph deploys independently, without coordinating with the others. Federation is the contract that makes that independence safe.

Handle: Stand up three small services that each own their own types, where two of them reference a type owned by a third. Mark the identifying fields and the external references. Then write four queries that exercise different resolution paths, a full traversal touching every service, one that deliberately never selects fields from one of them, and two single entity lookups by key. For each, predict the fetch sequence before you run it, then log the actual fetches and compare. Confirm the unused service is never called. Finally, describe what composition would have rejected at build time if two services disagreed about a key.

Where to go from here.
Rubric, score yourself rung by rung, including the honest signal for being stuck between two levels.
Tools, the servers, validators, clients, and inspection tools these lessons use.
Debugging, what to do when a route, a header, or a stream is not behaving.
High level lesson, the whole subject in one pass.


Part 4. High Level Lesson.

API Design, the full course.

API design is the discipline of shaping the contract between a server and everyone who calls it: which nouns exist, which verbs act on them, what every outcome looks like, and how that contract survives years of change without breaking anyone. This course builds that discipline in ten levels, each anchored to a working proof of concept. By Level 10 you'll be able to design a CRUD resource with textbook correct status codes, model resource hierarchies and pagination that survive concurrent writes, protect unsafe operations from duplicate execution, evolve a public contract across versions without breaking old clients, choose intelligently between REST/gRPC/GraphQL, handle bulk operations and slow jobs without blocking, push realtime updates over the right transport, run a gateway that enforces org wide policy at a single choke point, and reason about a federated GraphQL graph composed from independently owned services.

How to use this lesson. Read top to bottom once for the arc, each level assumes the previous one. Then treat it as a reference: ask follow up questions about any mechanism, tool, or tradeoff and dig deeper on that one spot.

The 10 Level Map.

Level 1, HTTP verb explorer.

Concepts: the request envelope (method, URL, headers, body); the response envelope (status code, headers, body); the five status code families; the five verbs that matter in practice (GET/POST/PUT/PATCH/DELETE); Location and as informative headers; RFC 7807 shaped error bodies; validation at the edge.

Teaching. Every HTTP exchange is two structured text messages, not a mysterious black box. The request carries a method, the verb, which is the semantic core of the call: GET says "bring me something" and is safe (no side effects) and cacheable; POST says "make me something new" or "run a command" and is not idempotent, firing it twice can create two somethings; PUT says "replace my whole plate with this" and is idempotent, sending it N times leaves the same end state as sending it once; PATCH says "change just this part," merging fields rather than replacing them; DELETE says "take this away" and is idempotent (deleting something already gone is still "gone"). The request also carries a URL naming the resource, headers as metadata ( tells the server what format the body is in, Accept tells it what format you want back), and an optional body, the payload, usually JSON.

The response mirrors this shape: a status code in one of five families, informational (rare), success (, ), redirect, client error, server error, plus headers (a Location header on a points at the newly created resource so the client never has to parse the body to find it; a custom header like carries out of band metadata such as a collection's total size for pagination), and a body that may be empty (a intentionally sends none, the resource is gone, there's nothing to show).

The core discipline this level drills is: the method says what to do, the URL says to what, the status code says how it went, and getting all three exactly right is what separates a professional API from an ad hoc one. Concretely: POST that creates something must answer (not, the caller literally cannot tell whether something was created if you return ), and it should carry a Location header. A GET on a missing resource must answer with a structured error body (, the RFC 7807 shape you'll see everywhere from here on), not a silent empty response. PATCH with a partial payload leaves omitted fields untouched; PUT with the same partial payload treats missing fields as "not present" and can null them out, this is the concrete difference between "merge" and "replace" semantics, and mixing them up is a common design bug. Validation belongs at the edge, before a handler ever touches the data, a schema library (Zod, in these PoCs) either hands the handler a fully typed, guaranteed valid value or returns a structured describing exactly what was wrong, replacing a fragile if forest.

Debugging tools worth internalizing from day one: the browser's Network panel is the single most important tool for inspecting real request/response pairs (headers, body, timing); prints status + headers + body from the terminal in one shot and is the fastest way to test a route in isolation without a UI.

Prove it: Fire all five verbs at a Fastify items resource and confirm each exact status/header/body combination, the +Location on create, the +JSON error on a miss, the empty body on delete, and the PATCH vs PUT field survival difference.

Level 2, CRUD routes & input validation.

Concepts: the exact status code per operation (GET becomes 200, POST becomes 201+Location, PATCH becomes 200/404, DELETE becomes 204/404); route params vs query params vs body semantics; Zod safeParse for structured 400s; Fastify's /.

Teaching. This level locks in the rule that every outcome gets its own signal, nothing succeeds silently and nothing fails silently. GET never mutates and is safe to retry, always. POST creates and must answer with a Location header pointing at the new resource, using here is a design smell because the caller can no longer distinguish "created" from "here's some data." PATCH applies a partial update, only the fields present in the body change, and answers with the full updated resource, or if the id doesn't exist. DELETE answers (no body needed: the resource is gone, there's nothing left to describe) or if it was already gone.

A second discipline, easy to get sloppy about: route params, query params, and bodies carry different semantics and must not be conflated. (a route param) identifies which resource you mean. (a query param) filters or paginates a collection, it never identifies a single resource. A JSON body carries the payload for a create or update. Mixing these, e.g., putting a filter in the path or an identifier in the query string, is the most common beginner mistake and makes an API's contract unpredictable.

Zod's safeParse is the workhorse: it validates and types in a single call. A bad POST body returns with a structured list of Zod issues (field name + what was wrong) rather than a stack trace or a generic 500, this is the difference between an API that helps a caller fix their mistake and one that stonewalls them. On the framework side, Fastify defaults every response to unless you explicitly call / /, forgetting this call is a real, easy bug. is what attaches the create pointer header. TypeScript generics on route definitions  give you typed, autocompleted access to req.params instead of unknown, worth doing from the start rather than retrofitting.

Prove it: Build the four CRUD routes on a Map backed todos store; confirm the status code cheat sheet against a live HTTP log, including the filter query param and a deliberate 404 on deleting a nonexistent id.

Level 3, Resource modeling & pagination.

Concepts: flat vs nested resource routes; RFC 7807 error envelopes; offset pagination  and its concurrency flaw; cursor/keyset pagination and why it's stable; field selection (sparse fieldsets); content negotiation via Accept.

Teaching. Resource hierarchy is about making the URL say the relationship. A flat route  treats posts as independently addressable, filterable by any dimension. A nested route  says "these posts only make sense in the context of user 3", the parent id scopes the query and the URL reads like a sentence. The rule of thumb: nest when the child only makes sense under a specific parent and the parent id is sufficient to scope it; go flat when clients need the child collection on its own, independent of any one parent.

Error envelopes solve a different problem: status codes tell you the class of failure, but a client still needs details in a predictable, machine readable shape. RFC 7807 ("Problem Details for HTTP APIs") standardizes this as, every 4xx/5xx an API returns has the identical shape, so a client parses one branch instead of switching on ad hoc string content.

Pagination is where this level does its deepest work, because the two strategies have a real, concrete correctness gap. Offset pagination  is simple, the database just skips k rows, and needs a to report total pages. Its fatal flaw is that it defines "where you are" by position, not by content: if a row is inserted while you're paging, every row downstream shifts by one slot, and you either skip a row or see a duplicate, the "ghost row" bug. This is fine for small or static datasets and wrong for anything live. Cursor (keyset) pagination fixes this by having the client hold an opaque pointer to the last row it actually saw (typically encoded, e.g. base64 of a timestamp+id), and the query becomes, a filter on real data values, not an arithmetic skip. No row can be skipped or doubled regardless of concurrent inserts, because position is anchored to content. The tradeoff: cursor pagination can't jump to "page 5" arbitrarily, you can only walk forward/backward from a cursor, but for any feed that changes underneath you, it's the correct choice, full stop.

Field selection  lets a client request only the columns it needs, both saving bandwidth and reducing coupling to your full schema, the server validates the requested field list against an allowlist before building the SQL SELECT clause, never trusting client supplied column names directly. Content negotiation is the general mechanism behind this and behind versioning (Level 5): the Accept header lets one endpoint serve different representations (JSON, CSV, XML) without polluting the URL, the server inspects Accept, picks the best match, and sets accordingly.

Prove it: Build nested routes  over Postgres, then implement the pagination lab supporting both and with limit, sort, fields, and a userId filter, and deliberately trigger the ghost row bug in offset mode by inserting a row mid page while cursor mode stays stable.

Level 4, Idempotency keys.

Concepts: naturally idempotent verbs (GET/PUT/DELETE) vs non idempotent POST; the lost response failure mode; the idempotency key pattern (client generated key, server side store, replay on repeat); the relationship to ETags/ optimistic concurrency.

Teaching. Some methods are idempotent by definition of what they mean: GET, PUT, and DELETE all describe an end state, so sending them N times produces the same state as sending them once. POST means "create/do a new thing," and that's precisely why retrying it is dangerous. The concrete failure mode is: a POST succeeds on the server but the response never reaches the client (dropped connection, timeout), the client genuinely cannot tell success from failure, so a naive client retries, and without protection that produces a duplicate charge, a duplicate order, a double send.

The idempotency key pattern fixes this at the operation level even though the HTTP method itself isn't idempotent. The client generates a unique key per logical operation (not per HTTP attempt) and resends that same key on every retry of that operation. The server keys a store on it: the first time a key is seen, it does the real work and persists; every subsequent time the same key arrives, it returns the stored result without redoing any work. This is exactly a coat check ticket: present ticket number 42 once, get your coat and a stub is kept; present number 42 again, get the identical coat back, never a second one. In these PoCs the store is an in process Map for isolation, but the production equivalent is Redis (, the NX is what makes "first write wins" atomic) or a database table with a UNIQUE constraint on the key column. The contract is identical regardless of backing store: same key in, same result out, work done exactly once.

Worth noting as a sibling concept: ETags + solve a related but distinct problem, safe concurrent updates (optimistic concurrency, "don't let two writers silently clobber each other"), versus idempotency keys, which solve safe retries of creates/commands. Same family of thinking ("don't duplicate/don't clobber"), different mechanism.

Prove it: Fire two concurrent requests with the same idempotency key and confirm the ledger total reflects one charge, not two, one request is tagged (did the work) and the other (got the stored result), with the same chargeId in both.

Level 5, API versioning.

Concepts: URL prefix versioning, header versioning, content negotiation versioning; the translation layer pattern (old inputs adapted to the canonical model); deprecation signaling via Deprecation, Sunset, and Link headers (RFC 8594).

Teaching. The premise: you can't un deploy a contract. The instant a client reads a field from your JSON response, that shape is a promise. If you rename, split, or remove that field, every client reading it breaks, and you usually can't push a coordinated fix to all of them simultaneously, because some are mobile apps on old builds, some are third party integrations you don't control. So the move is to keep the old shape alive behind a version boundary while new clients adopt the new shape, exactly like a coffee shop that renames "small/medium/large" to "8oz/12oz/16oz" but keeps honoring "give me a small" for existing regulars while it transitions.

Three concrete ways to express the version boundary, each with real tradeoffs:
URL prefix, the version lives in the path, unambiguous on every request without any special header, trivial to route in a reverse proxy, and easy to spot in logs. The purist objection is that a URL is supposed to identify a resource, not a representation, the user is "the same resource" regardless of version, but in practice this is the most widely used strategy because it's the easiest to reason about.
Version header, keeps the URL itself stable and clean, but every client must remember to set the header on every call, and any routing layer has to inspect headers rather than just the path.
Content negotiation, reuses HTTP's actual Accept/ negotiation machinery, which is the historically "correct" mechanism; more verbose to construct but semantically the most faithful to HTTP's design (this is what GitHub's API does with ).

Whichever strategy you pick, the hard part underneath is the translation layer: if v2 splits a name field into firstName+lastName, both versions still need to share one underlying data store. The v1 handlers adapt old shaped input into the canonical (v2) model on the way in, and adapt the canonical model back into the old shape on the way out, this is what lets and coexist against a single source of truth instead of drifting into two databases.

Deprecation signaling turns "we're planning to remove this" into something a client can programmatically act on, via three response headers on every deprecated version response: (when the decision was made, per RFC 8594), (when the endpoint will actually stop responding, per RFC 8594, a client or monitoring system can parse this and alert an on call engineer automatically as the date approaches), and (a machine readable pointer straight to the replacement). Together these give a migration runway with an unambiguous deadline, instead of a deprecation notice buried in a changelog nobody reads.

Prove it: Serve the same "users" resource three ways, vs (URL prefix), header on, and content negotiation on, and confirm deprecation headers appear only on v1 responses while correctly persists into the shared v2 shaped store.

Level 6, Protocol tradeoffs: REST vs gRPC vs GraphQL.

Concepts: REST as an HTTP native style (URL=identity, verb=operation, status=semantics, stateless); gRPC as schema first binary RPC over HTTP/2 (Protobuf, four streaming modes, single endpoint per method); GraphQL as a client driven query graph (single endpoint, strong typing, the N+1 problem and DataLoader); OpenAPI + typed codegen as REST's answer to gRPC's compile time safety.

Teaching. These are three genuinely different answers to "how should two programs talk," and the real skill is matching the tool to the situation rather than picking a favorite.

REST is a style layered on top of plain HTTP, not a separate protocol, and its power comes from taking HTTP's existing machinery seriously: the URL is resource identity ( always means that book), the verb is the operation, and status codes carry semantics (, all mean something specific without you having to read the body). It's stateless, each request is self contained, the server holds no session. Because REST rides plain HTTP, every existing cache layer (browser, CDN, reverse proxy) already understands it for free, a GET with just works, no special infrastructure needed. This is REST's killer advantage for public facing APIs. The cost is over fetching (the server decides the response shape) and multiple round trips for related data.

gRPC is schema first and binary. You define the API in a file; a compiler generates client stubs and server skeletons in any language, and types are enforced at compile time, you literally cannot send a field the schema doesn't define. Messages serialize to compact Protobuf binary (typically 2, 10x smaller than the equivalent JSON). It runs over HTTP/2, which multiplexes many logical streams over one physical connection, enabling four streaming modes (unary, server streaming, client streaming, bidirectional), this is why gRPC is the default choice for internal microservice to microservice traffic, especially where real time data needs to flow between services. There's no per operation URL, every call is a POST to; the schema, not the URL, carries the meaning. The cost: you can't just curl it casually (you need the and a generated client), and browser support requires a proxy (gRPC Web).

GraphQL decouples the data graph from how any particular client consumes it. Everything goes through one endpoint (, or GET for pure queries); the client writes a query naming exactly the fields it wants, eliminating over fetching entirely. The schema is strongly typed and introspectable at runtime ( schema queries), which is what powers tools like GraphQL Code Generator producing typed client hooks. Its signature gotcha is N+1: because clients can nest arbitrarily deep, a naive resolver implementation calls the database once per item at each nesting level, the standard fix is DataLoader, which batches and caches all DB calls within a single request tick so N nested lookups collapse into one batched query. The cost: HTTP level caching effectively breaks (mutations look like POSTs regardless of what they do), and client side caching requires a normalized cache like Apollo's InMemoryCache. GraphQL is overkill for simple CRUD and the right tool when many different clients (mobile, web, partner API) each need a different slice of the same underlying data model.

OpenAPI + typed codegen is REST's way of buying gRPC style compile time safety without abandoning HTTP semantics. You write (or generate) a YAML/JSON OpenAPI spec describing every path, parameter, and response shape, the REST equivalent of a file. Tools like turn that spec into TypeScript types at build time, and wraps fetch with those types so every call is checked at compile time, you get REST's caching/tooling story plus gRPC's "the compiler catches a mismatched field" story.

Prove it: Expose the same book catalogue as both a REST surface (, proper verbs+codes) and an RPC envelope surface (single with, responses wrapped in /), then compare request logs side by side, note REST always caches cleanly via distinct URLs+verbs while the RPC surface, being all POST, cannot be cached at the HTTP layer at all.

Level 7, Batch endpoints & long running operations.

Concepts: all or nothing vs first failure abort vs best effort batch semantics; for mixed outcomes; RFC 7807 per item errors; the LRO pattern ( + jobId + poll endpoint); job status lifecycle; client side backoff /.

Teaching. Batch processing raises a question a single resource endpoint never has to answer: what do you return when some items in a request succeed and others fail? Three designs exist. All or nothing (transactional): fail the entire request if any single item fails, simple, but you lose five good items because of one bad one, which is often the wrong call. First failure abort: process items in order and stop at the first error, predictable, but wasteful, since you may have thrown away work on items that would have succeeded. Best effort (partial failure): process every item independently and return a per item result, this is almost always the right design for anything resembling a bulk import. The aggregate HTTP status communicates the overall shape: if everything succeeded, if everything failed, and, the key insight of this level, if the outcome is mixed. Each item in the response's results array carries its own status, and per item errors use the same RFC 7807 shape you've seen since Level 3 (type, title, detail), so a client can programmatically distinguish "this line item failed because of a negative amount" from "this line item failed because the id was blocked," without string matching a message.

Long running operations (LROs) solve a different problem: work that genuinely cannot finish inside an HTTP request's timeout window, report generation, video transcoding, large exports, ML inference. The pattern has three parts. First, answers immediately, the server acknowledges the request, creates a job record, kicks off the real work asynchronously, and hands back a jobId and a pollUrl; nothing blocks the caller. Second, is the poll target, its response carries a status field walking through, typically a progress percentage, and eventually either a result (on success) or an error (on failure). Third, well behaved clients back off, exponential backoff, or honoring a server supplied header, rather than hammering the poll endpoint as fast as possible. The status itself is the crucial signal: it is not an error and not a success with data; it's a deliberate "I've got this, come back later" handoff, distinct from every other status family.

A connective note across levels: retrying a failed item from a batch, or re polling a stuck LRO, both eventually run into the same duplicate side effect risk that Level 4's idempotency keys exist to solve, if you re submit only the failed IDs from a batch, the already succeeded items should never be reprocessed, which is exactly the idempotency key contract.

Prove it: Submit a batch CSV with a mix of a valid item, a negative amount item, and a blocked id item, and confirm the endpoint returns with per item RFC 7807 errors for the two bad rows; separately, and confirm an instant + pollUrl, then poll and watch progress climb from 0 to 100 before flipping to done (or occasionally failed, simulated).

Level 8, Realtime event streams.

Concepts: polling vs SSE vs WebSockets vs webhooks as four realtime delivery transports; the ring buffer + listener set server pattern; token bucket rate limiting; contract testing (breaking vs safe schema changes) as a CI gate.

Teaching. Four transports, four different tradeoffs for getting server side events to a client. Polling  has the client hold a cursor (lastSeq) and repeatedly ask "everything after seq N?", dead simple, works behind any HTTP load balancer, but latency is bounded by the polling interval, not by how fast events actually happen, and you're making round trips even when nothing changed. SSE (Server Sent Events)  is a response that never closes: the server sets, flushes headers immediately, and then writes lines as events occur; the browser's built in EventSource API parses these into message events with no library needed. It's unidirectional (server becomes client only) but rides plain HTTP, so it passes through most corporate firewalls and proxies without special configuration; on reconnect the browser sends so the server can replay whatever was missed. WebSockets upgrade the connection  into a framed, full duplex, bidirectional channel over raw TCP, lower per message overhead than SSE (no HTTP headers per event) and the only option when the client also needs to send frequent messages back (chat, multiplayer). The cost is needing careful reverse proxy/load balancer configuration to pass the upgrade through correctly. Webhooks flip the relationship entirely: instead of the client listening, the server makes an outbound POST to a URL the client registered, whenever an event happens, this is the only one of the four that works cleanly across arbitrary network boundaries (the consumer doesn't need an open inbound connection), but reliable delivery requires retries with exponential backoff and a way to verify the sender (a shared secret signature header).

Rate limiting in this level uses a token bucket: each client gets a bucket of N tokens (here, 10) that refills at a fixed rate per second; each request consumes one token; an empty bucket means the next request gets with a header telling the client when tokens will be available again. The advantage over a rigid fixed window ("10 requests per second, hard reset every second") is burst friendliness, a client idle for 5 seconds has accumulated tokens ready to spend all at once rather than being throttled artificially. In production the bucket lives in Redis (shared across server instances) rather than in process.

Contract testing operationalizes a hard won rule for evolving any long lived event schema: be liberal in what you accept, conservative in what you remove (Postel's Law, extended over time). A concrete breaking/safe table for a schema like: removing a required field is breaking (consumers crash on undefined); renaming a field is breaking (same as remove+add); narrowing a type (object becomes ) is breaking (existing payloads stop validating); adding a required field is breaking (old producers never send it). By contrast, adding an optional field is safe (consumers simply ignore unknown keys), and widening a type (enum becomes string) is safe (every existing value is still valid). A contract test snapshots the schema and, in CI, diffs the proposed change against that snapshot before every deploy, if the diff matches any breaking rule, the build fails and the deploy is blocked. This is the mechanism that lets an API survive years of evolution without ever breaking a client that worked last year.

Prove it: Compare an SSE stream and a polling loop receiving the same published alert side by side and observe the latency gap directly; separately, hammer the poll endpoint past 10 requests/second and watch s with appear; and run each of five proposed schema changes through the contract test panel to see which ones a CI gate would block.

Level 9, API gateway platform.

Concepts: the gateway as a single reverse proxy choke point; style guide linting as a shared org wide rulebook (fail fast structured 422s); sliding window rate limiting via Redis sorted sets (vs fixed window's boundary burst flaw); the schema/rules registry; graceful degradation when a dependency (Redis) is down.

Teaching. A gateway is a reverse proxy that every request, external or internal, passes through before reaching any actual service. It authenticates, rate limits, logs, lints for style, and only then forwards the request onward. The point is that these cross cutting concerns get implemented once, centrally, instead of being re implemented (and inevitably done inconsistently) inside every individual service, exactly like a building lobby enforcing sign in and badge policy once at reception instead of every office hiring its own guard.

Style guide linting exists because organizations with dozens of services drift without governance: some routes end up camelCase, some omit, some never send a caller identity header. The gateway enforces a shared rulebook and fails fast with a structured error naming the exact violation, in this PoC, three concrete rules: (an header must be present, because without it the gateway can't attribute quota usage or audit log the caller), (mutating methods must declare, preventing silent payload format mismatches), and (catches inconsistent casing like sneaking into production). Any violation returns with the full violation list, the caller gets an itemized fix list, not a mystery rejection. In production this rulebook lives in a Git tracked registry that the gateway reloads on publish, so merging a PR to the style repo is the enforcement mechanism going live.

Sliding window rate limiting is the more rigorous cousin of Level 8's token bucket, and it fixes a specific flaw in the naive fixed window counter: a "100 requests per minute" window that resets at a sharp clock boundary lets a client send 100 requests in the last second of one window and another 100 in the first second of the next, 200 requests in two seconds, technically compliant, practically a burst the limit was supposed to prevent. The sliding window fix: for every incoming request, look back exactly windowSeconds from now and count how many requests this client has actually made in that trailing window, no fixed boundary to game. The standard Redis implementation is a sorted set per client, where the score is the Unix timestamp and the member is a unique nonce per request: ZREMRANGEBYSCORE prunes anything older than the window, ZADD inserts the new request, ZCARD counts what's left, all three pipelined into a single Redis round trip so the whole check costs one network hop.

The schema/rules registry  exposes the enforced rulebook and quota policy as data a caller (or a developer portal, or a CI job linting OpenAPI specs pre merge) can read before ever sending a request, turning "read the docs and hope you got it right" into "query the source of truth programmatically."

Worth internalizing as a general operational pattern: graceful degradation. If the Redis dependency backing quota checks is unreachable, the gateway doesn't hard fail every request, it catches the connection error, treats quota checks as (fail open on the non critical dependency), and keeps linting (the critical check) enforced regardless. A endpoint reports with an actionable hint when a dependency is down, which is exactly the signal a load balancer uses to pull an unhealthy instance out of rotation.

Prove it: Send a request without and confirm a structured; then fire 12 concurrent requests with the same client id ("Flood x12") and confirm the first 10 succeed while the rest come back with, watching the sliding window sorted set drain and refill via.

Level 10, Federated GraphQL.

Concepts: subgraphs owning partial schemas; the directive for entity identity; fields and entity representations ( entities query); the query plan as a dependency ordered fetch graph; schema composition into a supergraph (build time, registry gated); independent subgraph deployability.

Teaching. Federation answers a scaling problem: once several teams each own a slice of a data graph (Users, Products, Reviews), you either build one monolith that knows everything, force clients to stitch together separate calls themselves, or federate, give each team a gateway that speaks to all the owned services behind the scenes and hands the client one seamless, single request answer, as if the whole graph were one service.

The mechanism that makes this possible is each subgraph publishing a partial schema that names the types it owns and declares how to extend types it does not own. The directive is the crux: declares "if you have a User.id, you can ask the Users subgraph to resolve any field of that User." This is not a foreign key in a shared database, there is no shared database, it's a protocol: pass me the identifying key, I hand back the data. When the Products subgraph writes, it's saying "I reference this type but don't own its fields", the gateway resolves that reference by calling the Users subgraph with a special entities query, passing; the Users subgraph recognizes this shape as an entity lookup and returns exactly the requested fields. None of this entity resolution machinery is visible to the client, it only ever asked for in its original query.

At query time, the gateway builds a query plan: a directed graph of subgraph fetches sequenced by actual data dependencies. Some fetches are independent and can run in parallel (fetching the root products list has no dependency on fetching reviews); some are strictly sequential (fetching each product's owner requires already having the product's ownerId). The gateway issues these fetches in the right order, gets back JSON fragments from each subgraph, and merges them into a single response tree matching the client's original selection set, and critically, it prunes unused fetches: if a query never selects any review fields, the Reviews subgraph is never called at all, regardless of what the schema theoretically allows.

Before any of this runs live, schema composition happens at build time: a composition engine (Apollo Router, Hive Gateway, or a custom router) reads every subgraph's SDL, validates that types agree across services, checks for type conflicts, and produces the supergraph SDL that the gateway actually executes against. Because this is a build time artifact, a schema registry plus schema linting in CI is where breaking changes get caught, before they ever reach production, not after a client crashes.

The organizational payoff, and arguably the real point of the whole pattern, is independent deployability: the Users team ships to production without coordinating a release with the Products team, because the / contract is what makes that independence safe, each team only has to keep its own published contract stable, not the whole supergraph's implementation.

Prove it: Run the "all products + owner + reviews" query and watch the Query Plan panel animate the actual fetch sequence (Products becomes Users for each owner becomes Reviews becomes Users again for each review's author); then run "all users + their products" and confirm the Reviews subgraph is never called because the query never selects a review field, proof the gateway prunes the plan rather than blindly calling every subgraph every time.

Glossary.
Idempotent, an operation that produces the same end state no matter how many times it's applied (GET, PUT, DELETE by definition; POST only with an idempotency key).
RFC 7807 (Problem Details), the standard JSON error shape (type, title, status, detail) used consistently across 4xx/5xx responses so clients parse one branch, not ad hoc strings.
Cursor/keyset pagination, paginating by a pointer anchored to real row data (e.g. ) rather than an arithmetic offset, immune to concurrent inserts shifting rows.
Offset pagination, based paging; simple but subject to the "ghost row" bug under concurrent writes.
Idempotency key, a client generated unique token per logical operation, stored server side against the operation's result, so retries replay the original result instead of redoing the work.
Deprecation / Sunset headers (RFC 8594), response headers signaling, respectively, when an endpoint was deprecated and when it will stop responding, machine parseable for automated migration alerts.
OpenAPI, a machine readable REST contract (YAML/JSON) describing paths/params/responses; feeds typed codegen.
Protobuf, gRPC's compact binary wire format, defined by a schema compiled into typed client/server code.
N+1 problem / DataLoader, the GraphQL resolver pitfall of one DB call per nested item, fixed by batching+caching all DB calls within a request tick.
207 Multi Status, the HTTP status for a batch request with mixed per item success/failure outcomes.
202 Accepted, the status signaling "request accepted, work is async, poll for the result", the entry point of the long running operation pattern.
SSE (Server Sent Events), a never closing HTTP response streaming lines to the browser's built in EventSource, unidirectional server becomes client.
Token bucket, a rate limiting algorithm where each client has a refilling pool of tokens consumed per request, burst friendlier than a rigid fixed window.
Sliding window rate limiting, counting requests in a trailing window anchored to "now" (via a Redis sorted set) rather than a fixed clock boundary window, closing the fixed window burst loophole.
Contract testing, snapshotting an API/event schema and gating deploys in CI on whether a proposed change matches a known breaking rule (remove/rename/narrow/require) vs a known safe one (add optional/widen).
API gateway, a single reverse proxy ingress enforcing auth, style guide linting, and quotas once, centrally, instead of per service.
Federation / subgraph / supergraph, the pattern of composing independently owned partial GraphQL schemas (subgraphs) into one queryable schema (supergraph) via a gateway.
/, Apollo Federation directives: declares a type's identifying field(s) for cross subgraph lookup; marks a field a subgraph references but does not own.
Query plan, the gateway's dependency ordered sequence of subgraph fetches built to resolve one incoming federated query, with unused subgraphs pruned.


Part 5. Http Verb Explorer.

HTTP verb explorer.
Every HTTP API is just envelopes traveling over a wire: a request envelope with a verb, a URL, headers, and an optional body, and a response envelope back with a status code, headers, and a body. Understanding those envelopes is the foundation everything else builds on.

Intuition.

Think of HTTP like ordering at a diner using a standardized ticket system. The verb is the type of order: GET means "bring me something", POST means "make me something new", PUT means "replace my whole plate with this", PATCH means "swap just the garnish", DELETE means "take this away." The URL is the table and item number. The status code the waiter writes back is standardized too: 2xx means "done, here you go", 4xx means "you asked for something wrong", 5xx means "we messed up in the kitchen." The body is the food itself and the headers are sticky notes on the bag ("it's gluten free", "here's where to find more").

What's actually happening.

An HTTP exchange is two text messages. The request has:
A method (verb), the semantics of the operation. The nine official verbs collapse in practice to five you'll use constantly: GET (safe, cacheable, no body), POST (create or command, not idempotent), PUT (full replace, idempotent), PATCH (partial update), DELETE (remove, idempotent).
A URL, the identifier of the resource or collection being addressed.
Headers, metadata key/value pairs: tells the server what format the body is; Accept tells it what format you want back.
A body (optional), the payload, typically JSON for API calls.

The response has:
A status code in one of five families: informational (rarely seen), success (, ), redirect, client error, server error.
Headers, metadata about the response: describes the body, Location on a 201 points to the newly created resource, custom headers like carry out of band information.
A body, the response data, or empty (e.g. ).

The method tells the server what to do, the URL tells it to what, the status code tells the client how it went.

Walkthrough.

A Fastify backend (server.ts) runs an in memory items resource, a simple map of, and the React explorer fires all five verbs at it.

Routes and their contracts:
becomes 200 with plus a custom header showing how many items exist. No body sent.
becomes 200 with the item, or 404 with an RFC 7807 style error envelope if the id doesn't exist. The 404 path is as important as the 200, it's the standard way APIs signal "this resource doesn't exist."
becomes 201 with the created item, plus a Location header pointing at the new resource's URL. The + Location combination is the HTTP native way to announce a new resource.
becomes 200 with the fully replaced item. PUT means "replace the whole thing", omit a field and it disappears. Returns 404 if the item doesn't exist.
becomes 200 with the item after applying only the supplied fields. PATCH means "merge this change in", absent fields stay as is. Returns 404 if missing.
becomes 204 No Content on success (no body, that's intentional; the resource is gone). 404 if it was already gone.
becomes reseeds the store for re runs.

The explorer UI:

Each verb card has a "Send" button. Firing one writes an entry into the history log on the right. Clicking any history entry opens the full response inspector: the exact status code + text, every response header as key/value pairs, and the pretty printed response body (or "(empty, 204 No Content)" for deletes).

The things to notice:
POST returns 201 not 200; the Location header appears in the headers panel.
has in its headers, a common pattern for pagination metadata.
After a DELETE, a follow up for the same id returns 404 with a JSON error body, not silence.
PATCH with only a name field leaves the value field intact; PUT with only name replaces the whole document so value becomes null.

Validation is handled by Zod on the server, a missing or empty name returns a 400 with a machine readable issues array, not a generic 500.

Tools.
Fastify, the HTTP server framework; its route DSL (app.get, app.post, etc.) maps directly to HTTP verbs, making the method to handler relationship explicit.
Zod, validates request bodies and types them at the edge so handlers see guaranteed clean data; a bad body returns a structured 400 instead of a runtime crash.
Chrome DevTools becomes Network panel, the single most important debugging tool for HTTP: select any request to see its headers, payload, preview, and timing waterfall. Use it to confirm status codes, inspect custom headers like Location and, and see whether a body came back.
curl, fire raw requests from the terminal without a UI. prints status + headers + body in one shot; the fastest way to test a route in isolation.
HTTPie / files (VS Code REST Client), human readable alternatives to curl; save your verb examples as reusable snippets.
Browser DevTools becomes Application becomes Local Storage / Cookies, when you later add auth headers or cookies, this panel shows what the browser is sending alongside each request.
response.headers.forEach in the browser Fetch API, how the Demo reads response headers; note that only headers the server exposes via are visible in cross origin contexts.


Part 6. Crud Todos.

CRUD routes & input validation.
Four operations, one resource, every response code exactly right, that's the entire foundation of REST API design.

Intuition.

Think of a corkboard with sticky notes. You can read the board (GET), pin a new note (POST, and the board tells you exactly where it's pinned), edit a note in place (PATCH), or tear one off (DELETE). If you try to edit or tear a note that isn't there, the board tells you "no note at that spot", it doesn't silently succeed. That's what correct status codes do: every outcome gets its own signal.

What's actually happening.

HTTP defines a small vocabulary of methods (GET, POST, PATCH, DELETE) and a numeric status code system. Together they tell the caller what happened, without parsing the response body. The rules:
GET, read, never mutate, safe to retry. Returns 200 OK.
POST, create a new resource. Returns 201 Created plus a Location header pointing at the new resource's URL. Using 200 here is wrong, the caller can't tell whether something was created.
PATCH, partial update; only send the fields you want to change. Returns 200 OK with the updated resource (or 404 if the id doesn't exist).
DELETE, remove. Returns 204 No Content (no body needed, the resource is gone). Returns 404 if it never existed.

Route params, query strings, and bodies carry different semantics. (route param) identifies which resource. (query param) filters or paginates a collection. A JSON body carries the payload for creates and updates. Mixing these up is the most common beginner mistake.

Input validation with Zod is the first line of defense. Before your handler touches the data, safeParse either gives you a fully typed, guaranteed valid value or a structured error you can return as a 400. One Zod call replaces an if forest and buys you TypeScript types for free.

Walkthrough.

A Fastify backend (server.ts) holds a as the in memory store and exposes five routes under.

POST /todos, validates with Zod. A bad body returns with a structured error listing the Zod issues. A valid body mints a new todo (auto incrementing id, ISO createdAt), stores it, and replies with a header.

GET /todos, returns the full list. Accepts an optional query param (validated with Zod's ) to filter by state. No param becomes all todos.

GET /todos/:id, looks up the id in the Map. Hit becomes with the todo. Miss becomes with an RFC 7807 shaped error.

PATCH /todos/:id, validates (both optional so you can change just one field). Merges the patch onto the existing record with spread. Returns with the updated todo or if not found.

DELETE /todos/:id, removes the record. Returns (no body) on success, if the id was never there.

Client (Demo.tsx), an interactive todo list that fires real fetch calls. Each click shows up in the HTTP log on the right with method, path, and status code color coded. The filter tabs (all / active / done) show how query params work. The "DELETE /todos/9999" button deliberately triggers a 404 so you can see the error shape. Double clicking a title opens an inline edit that fires PATCH.

The status code cheat sheet in the bottom right panel is always visible, check the log against it to internalize which code goes with which operation.

Tools.
Fastify, the HTTP server; handles routing, plugin lifecycle, and serialization. Register routes with app.get, app.post, app.patch, app.delete and Fastify dispatches by method + path.
Zod, validates and types request bodies and query params at the boundary. Use safeParse when you want to return a structured 400; use parse when a thrown exception is fine., sets the response status in Fastify. Without this call, Fastify defaults to 200; you must call it for 201, 204, and 4xx responses., attaches the Location header on 201 responses so the caller knows exactly where the new resource lives without parsing the body.
Chrome DevTools becomes Network panel, inspect every request's method, URL, status, request body, and response headers (especially Location). The fastest way to see whether your routes are returning the right codes.
curl / HTTPie, fire raw requests from the terminal: lets you see the 404 body and headers without a browser.
TypeScript generics on Fastify routes, tells TypeScript the shape of req.params; without this, it's unknown and you lose autocomplete and type safety.


Part 7. Resource Modeling.

Resource modeling & pagination.
A well modeled API reads like sentences: "get the comments on post 7" maps directly to, errors always look the same, and paginating through a million rows never skips one.

Intuition.

Think of a library catalog.
Flat routes  are like separate index cards, simple, consistent, always accessible on their own.
Nested routes  are like walking up to an author's shelf, the URL itself says "give me Alice's books." You reach for nested when the child resource only makes sense in context.
Pagination is how a librarian hands you a thick catalog: "here are pages 1, 10; tell me where you left off and I'll bring the next batch." Two strategies for "where you left off": offset ("skip the first 50") and cursor ("start after this exact row").
Error envelopes are the library's standard slip: whatever went wrong, it always says title, code, and a human detail, not a blank stare.

What's actually happening.

Resource hierarchy. REST resources are nouns. Relationships between them map either as a flat pair  or a nested path. The rule of thumb: nest when the child route only makes sense under the parent, and the parent ID is enough to scope the query. Go flat (query param) when clients need the child list independent of a specific parent.

Error envelope. HTTP status codes tell a client the class of problem. An envelope tells it the details in a machine readable, consistent shape. RFC 7807 ("Problem Details for HTTP APIs") defines the pattern, type, title, status, detail. Every 4xx/5xx this API returns looks identical; clients never parse ad hoc strings.

Offset pagination. The database executes. Simple to implement; requires a for total pages. Fatal flaw: if a row is inserted on page 1 while you are reading page 2, every row shifts by one, you skip a row or see a duplicate. Fine for small or static data sets, wrong for live feeds.

Cursor pagination. The client holds an opaque pointer ("the last item I saw"). The query uses, a keyset filter. No row can be skipped or doubled regardless of concurrent inserts, because position is defined by a value in the data, not an arithmetic offset. Slightly harder to implement (no random access "jump to page 5"), but the correct choice for any feed that changes.

Field selection. Clients often need three of your eight columns. Sending all eight wastes bandwidth and couples the client to your schema. A query param maps to a dynamic SELECT column list. The server validates the requested fields against an allowlist before building SQL.

Content negotiation. The Accept request header lets one endpoint serve JSON, CSV, or XML without URL pollution. This PoC serves JSON only, but the pattern is: inspect Accept, match the best available type, set in the response.

Walkthrough.

The PoC has two sides: a Fastify backend (server.ts) and a React client (Demo.tsx).

Server, schema & seed. On startup, the server connects to PostgreSQL and creates three tables: rm users, rm posts, rm comments. rm posts.user id is a foreign key into rm users; rm comments.post id into rm posts. If the DB is unreachable, pool is set to null and every route returns a with a docker hint, the UI surfaces a banner., a flat list of all users, sorted by id. No pagination here because the user set is small and used as a filter dimension.

(flat single resource), returns one user or a error envelope. Demonstrates that the same envelope shape handles all error classes.

(nested route), returns that user's posts directly. The URL communicates the ownership relationship; the query is simply. Clicking a user in the demo populates this panel.

(deeper nesting), returns the comments for a specific post. First verifies the post exists (returns if not), then queries comments. Clicking a post in the nested panel drills into comments.

(the pagination lab). This is the heart of the PoC, switches the SQL strategy entirely.
limit, page size, clamped 1, 50.
offset (offset mode), row skip count; the server also runs a and returns meta.total.
cursor (cursor mode), base64 encoded ISO timestamp from the previous page's last row; the server decodes it and builds a keyset condition. Returns meta.nextCursor (encoded next page pointer) and a links.next URL.
userId, a filter applied before pagination., flips both direction and the keyset comparison operator.
fields, comma separated column names validated against an allowlist; maps to a dynamic SELECT list so omitted fields are never transmitted.
Validation is done with Zod's safeParse; failures return a envelope with the Zod issue array.

Client interactivity. The left panel lists users; clicking one fires and shows their posts. Clicking a post fires in a drill down panel. The right panel is the pagination lab: switch strategy, change limit/filter/sort/fields, and paginate. In cursor mode the client keeps a cursor stack (array of previous cursors) to enable "prev page."

Cursor stability callout. The amber box in the UI explains the ghost row bug concretely: switch to offset, go to page 2; in the same moment a post is inserted, you'll see a row that was on page 1 reappear at the top of page 2. Cursor mode never does this.

Error envelope display. The lower right box shows the exact JSON shape every error returns. Clients parse one branch, not a switch on status code strings.

Tools.
Fastify, the HTTP server; used here for route registration and built in schema first validation hooks. Mounts at.
pg (node postgres), the PostgreSQL driver; Pool manages connection recycling. Use for parameterized queries, never interpolate user input into SQL strings.
Zod, validates and types query params at the route boundary; the array feeds directly into the error envelope's issues field for debuggable 400s.
PostgreSQL, stores rm users, rm posts, rm comments; handles both the count query and the keyset condition natively. Use in psql to confirm the keyset filter uses an index.
psql, to inspect the schema; to verify seed data; test the cursor condition directly.
curl / HTTPie, then feed meta.nextCursor into the next call to manually walk pages. Fastest way to confirm cursor stability without the UI.
Chrome DevTools becomes Network, inspect each request's query params and response JSON; confirm the data array shrinks when you remove fields, and that meta.nextCursor is present only when more pages exist.
Chrome DevTools becomes Application becomes Cookies / Storage, not used here, but relevant when you add cursor persistence across sessions.
docker compose, spins up the PostgreSQL container the PoC connects to. if the connection fails.


Part 8. Idempotency Keys.

Idempotency keys.
A retry you can fire as many times as you like with the same effect as firing it once. The client stamps each unsafe request with a unique key; the server remembers what it did with that key and replays the original result instead of repeating the work.

Intuition.

A coat check ticket. You hand in your coat and get ticket number 42. Hand in the same ticket again and you get the same coat back, never a second coat materializes. The idempotency key is that ticket. The server keeps a stub: "key number 42 becomes I already created charge ch 1." Present number 42 again and it returns ch 1 verbatim rather than charging you twice.

What's actually happening.

Some HTTP methods are naturally idempotent: GET, PUT, DELETE produce the same end state however many times you send them. POST is the dangerous one, it means "create/do something new", and that's exactly where retries hurt. The classic failure: a request succeeds on the server but the response is lost (connection drop, timeout). The client can't tell success from failure, so it retries, and without protection you get duplicate charges, duplicate orders, double sends.

An idempotency key fixes this by making the operation idempotent even though the method isn't. The client generates a unique key per logical operation and resends the same key on retries. The server keys a store on it: first time, do the work and persist; subsequent times, return the stored result. (Related tool for safe concurrent updates: ETags +, optimistic concurrency, same family of "don't clobber/duplicate" thinking.)

Walkthrough.

A Fastify backend (server.ts) plus a React client visualize the duplicate retry scenario against a real ledger.

Server. validates the body with Zod, a malformed body returns a 400 in RFC 7807 ish shape. It holds two structures: (the idempotency store) and a ledger. Logic: if becomes return the stored charge with, doing no new work; otherwise mint ch N, record it in both the store and the ledger, return. returns the ledger total/count; clears everything for repeat experiments.

Client. Two buttons drive the two cases:
Charge once sends a fresh unique key becomes a new ch N, ledger grows.
Double fire same key (retry) fires two concurrent requests with the same key, simulating "did it land? send again." The server processes one and replays the other. The response list tags each row processed vs, and the ledger panel stays at one charge.

The payoff is the ledger: double fire a $50 key and the server total stays $50, count 1, not $100. That single number is the whole concept. (Verified live: double firing key k1 returned then, ledger.)

The sequence diagram in the Diagram tab traces it: request becomes store miss becomes process + store becomes (timeout) becomes retry same key becomes store hit becomes replay.

Tools.
Fastify, the HTTP server (fast, schema first); use it to define the, routes.
Zod, validates and types the request body in one step; use it at the edge so the handler only ever sees trusted, parsed data.
Map (in proc store), the idempotency store here for isolation; in production swap for Redis  or a DB table with a UNIQUE constraint on the key, same contract.
curl / HTTPie, fire the same idempotencyKey twice from the terminal to prove the replay without the UI; the fastest way to test idempotency.
Chrome DevTools becomes Network, inspect the two requests' payloads/responses; confirm the second returns with the same chargeId.
pino (server logs), Fastify's logger; watch it to see one request do work and the duplicate short circuit.
Postman/Insomnia or a file, save the duplicate request scenario to re run idempotency checks during development.

The store is an in process Map here to keep the lesson isolated, in production it's Redis or a DB table with a TTL and a uniqueness constraint on the key, but the contract is identical: same key in, same result out, work done exactly once.


Part 9. Api Versioning.

API versioning.
You can't un deploy a contract. Once clients depend on a shape, changing it breaks them, versioning is how you evolve an API without that collateral damage.

Intuition.

Picture a coffee shop menu. When you replace "small/medium/large" with "8 oz / 12 oz / 16 oz," your long time regulars who say "give me a small" still need to be served, you can't shout "that word is deprecated!" and turn them away. You keep accepting the old vocabulary for a while, put a sign up that says "we're switching to ounces in six months," and eventually retire the old terms.

API versioning is the same move. The old client is saying "give me a small." The server honours it, whispers "you should learn the new words soon," and eventually stops listening. The new client speaks the right language from day one.

What's actually happening.

The moment you rename, split, or remove a field in a JSON response, every client that reads that field breaks. You can't push the fix to all clients simultaneously, some are mobile apps, some are third party integrations, some belong to teams you don't control. So you keep the old shape alive behind a version boundary while new clients adopt the new one.

There are three common ways to express the version boundary:

URL prefix, the version is in the path. Every request is unambiguous without any special headers. Easy to route in nginx, easy to bookmark, easy to see in logs. The downside: URLs are supposed to identify resources, not representations, purists argue the user resource is the same resource regardless of version. In practice, URL versioning is the most widely used strategy and the easiest to reason about.

Version header, the URL stays stable, the version is in a custom request header. Keeps URLs clean but means clients must set a header on every call and reverse proxies must inspect headers to route traffic.

Content negotiation, uses the standard Accept / HTTP negotiation mechanism. Closest to HTTP's original intent. Verbose but semantically correct; used in the GitHub API (which accepts ).

Deprecation signaling is done via three response headers on every v1 response, when the deprecation decision was made (RFC 8594)., when the endpoint will stop responding (RFC 8594). Clients can parse this and alert on call engineers automatically., machine readable pointer to the replacement.

These headers give a migration runway without ambiguity about the deadline.

Walkthrough.

A Fastify server (server.ts) holds a seeded "users" resource. The v1 shape has a single name string; v2 splits it into firstName + lastName and adds createdAt. That rename is the breaking change the versioning strategy has to absorb.

Three strategies, all live:
URL prefix, returns the v1 shape + deprecation headers. returns v2, no deprecation headers.
Header, with returns v1 (+ deprecation headers); returns v2.
Content negotiation, with returns v1; returns v2 with the matching.

POST is versioned too. accepts, splits name into parts internally, and saves it as a v2 record, so the two versions share one data store. This is the canonical "translation layer" pattern: v1 handlers adapt old inputs to the canonical model and old outputs from it.

The demo lets you pick any strategy + version and fires a real fetch. The response header panel lights up amber when deprecation headers are present and shows the exact Deprecation, Sunset, and Link values. The user list changes shape between v1 and v2, amber tags for v1 rows, violet for v2.

The schema diff panel at the bottom makes the breaking change explicit: name becomes is why v1 cannot simply die; it has to coexist.

Reset restores the seeded three users so you can re run POST experiments without drift.

Tools.
Fastify, the HTTP server; each version strategy is a different set of routes all registered under the same FastifyInstance. The API sets the Deprecation, Sunset, and Link headers.
Zod, validates v1 and v2 request bodies separately (BodyV1, BodyV2), giving different required fields per version without shared schema gymnastics.
curl, the fastest way to probe headers: shows deprecation headers; add to test the header strategy.
Chrome DevTools becomes Network, inspect response headers live; look for deprecation, sunset, and link on v1 calls versus their absence on v2.
Postman / files, save both v1 and v2 requests side by side to confirm the strategy works as you refactor; the per request header control makes content negotiation tests easy.
RFC 8594, the spec behind Deprecation and Sunset headers; worth reading to understand what date semantics are expected and how clients should handle the Sunset date programmatically.
pino (server logs), Fastify's built in structured logger; add a deprecationWarning field on v1 handler log lines to give server side visibility into which callers are still on the old version.


Part 10. Protocol Tradeoffs.

Protocol choice: REST vs gRPC vs GraphQL.
Three very different answers to the question "how should two programs talk to each other?", and the real tradeoff isn't which one is best; it's which one fits your situation.

Intuition.

Imagine three restaurants.

REST is a diner with a menu. You walk in, say "give me table 5's order" (GET /orders/5) or "add an item to table 5" (POST /orders/5/items). The menu is standardized, every waiter knows that GET means "fetch" and POST means "add." Anyone walking in off the street can figure out how to order.

gRPC is a military grade radio channel. Before anyone transmits, both sides agree to a codebook (a Protobuf schema). Every message is compressed into binary frames and routed over a persistent multiplexed connection. You can't tune in casually, you need the codebook, but when you're sending ten thousand messages per second between services you know, that's exactly right.

GraphQL is a custom order chef. You hand in a query that describes the exact shape of data you want, "give me just the title and author, not the full book object", and the server assembles it. Useful when many different clients (mobile, web, partner API) each need a different slice of your data model.

What's actually happening.

REST.

REST is a style built on top of HTTP, not a protocol. It uses HTTP's uniform interface deliberately:
URL = resource identity ( is always that book)
Verb = operation (GET fetches, POST creates, PUT replaces, DELETE removes)
Status codes carry semantics (200 OK, 201 Created, 404 Not Found, 409 Conflict)
Stateless, each request carries full context; the server keeps no client session

Because REST rides plain HTTP, every cache layer (browser, CDN, reverse proxy) already knows how to handle it: a GET with a header just works. This is REST's killer advantage for public APIs. The cost: you over fetch (the server decides what fields come back) and related data needs multiple round trips.

gRPC.

gRPC is a binary, contract first RPC framework from Google. Its mental model:
Schema first: You define your API in a file. The compiler generates client stubs and server skeletons in any language. Types are enforced at compile time, you can't send a field that doesn't exist in the schema.
Protobuf encoding: Messages are serialized to compact binary, not JSON. A typical Protobuf message is 2, 10 no smaller than equivalent JSON.
HTTP/2 transport: HTTP/2 multiplexes many streams over one connection. gRPC uses this for four streaming modes: unary, server streaming, client streaming, bidirectional streaming. This is why gRPC is the go to for internal microservice calls, especially when you need real time data flowing between services.
No URL per operation: All calls POST to a single endpoint. URLs are not meaningful to humans; the schema is.

The cost: binary + HTTP/2 means you can't just curl it. You need a file and a generated client. Browser support requires a proxy (gRPC Web).

GraphQL.

GraphQL decouples the data graph from how clients consume it:
Single endpoint: everything goes through (or GET for queries).
Client driven shape: the client writes a query that names exactly the fields it needs. No over fetching.
Strongly typed schema (SDL): introspectable at runtime; schema queries give you the full type system. Tools like GraphQL Code Generator produce typed hooks.
N+1 gotcha: because clients can nest arbitrarily deep, a naive resolver hits the database once per item. The standard fix is DataLoader, batch + cache all DB calls in a single request tick.

The cost: HTTP level caching breaks (mutations look like POST queries). Client side caching is complex, you need a normalized cache like Apollo's InMemoryCache. Overkill for simple CRUD; the right tool when many clients with different data needs consume the same backend.

OpenAPI + typed codegen.

For REST, OpenAPI (formerly Swagger) is the machine readable contract equivalent to a file. You write (or generate) a YAML/JSON spec describing every path, parameter, and response shape. Tools like turn that into TypeScript types at build time; wraps fetch with those types so every call is checked at compile time. You get gRPC style type safety with standard HTTP semantics.

Walkthrough.

This PoC exposes the same book catalogue over two surfaces so you can compare them directly.

Server (server.ts). Fastify mounts all routes under:
REST surface. Each uses an appropriate HTTP verb and status code. A endpoint returns the OpenAPI 3.0 spec, the codegen artefact.
RPC surface: a single that accepts. Three methods mirror the REST operations: ListBooks, GetBook, CreateBook. All responses are wrapped in or, exactly like a gRPC response envelope.
restores the catalogue to its seed data.

Zod validates both surfaces. REST returns bare objects with HTTP status codes. RPC always returns HTTP 200 with the error in the body, because the transport layer (HTTP) is separate from the application layer error.

Client (Demo.tsx). Three tabs:
Tradeoffs, a side by side table covering semantics, type safety, caching, network efficiency, and best fit scenarios across REST, gRPC, and GraphQL.
Live, buttons that fire the actual REST and RPC endpoints. The request log shows the protocol, operation, response time in ms, and response size in bytes side by side. Notice REST uses different URLs and verbs; RPC always hits the same URL with a different method field. Both get the same result, but the wire format and URL semantics are completely different.
OpenAPI Spec, fetches and displays the live OpenAPI JSON the server is serving, with a callout explaining how would consume it to produce a typed client.

Key observation: the RPC surface returns where REST returns directly. In real gRPC the wrapper is the Protobuf message; here it's JSON, but the contract is the same. The single endpoint model means HTTP caching on the RPC surface is impossible, every call is a POST.

Creating a book: fill in the fields and click (REST) or CreateBook (RPC). Both add to the shared in memory catalogue. This shows the same backend operation expressed in two idioms.

Tools.
Fastify, HTTP server; use it to register REST routes (path + verb) and the unified POST route.
Zod, validates request bodies for both surfaces, including the RPC envelope's method enum; catches bad inputs at the boundary.
openapi typescript, in a real project, run to generate TypeScript types from the OpenAPI spec; zero runtime compile time safety for REST clients.
openapi fetch, a tiny fetch wrapper that takes the generated types and gives you a fully typed call.
Protobuf / protoc, the compiler for real gRPC; generates client stubs and server skeletons from a schema file.
grpc js, the Node.js gRPC runtime; the production equivalent of the endpoint in this PoC.
curl / HTTPie, smoke test REST routes directly  and poke the RPC endpoint with a method field.
Chrome DevTools becomes Network panel, compare REST vs RPC requests: REST shows different URLs and methods; RPC always shows with a method field in the payload. Inspect headers and response sizes.
Apollo Studio / GraphQL Playground, introspect and query a GraphQL endpoint interactively; the equivalent of curl for GraphQL.
Postman / Insomnia, save REST and RPC call collections to quickly re test the API as it evolves.


Part 11. Batch Lro.

Batch endpoints & long running operations.
Send N items in one request, get back N independent outcomes, and when the work is too slow for a synchronous response, accept the job immediately and poll for the result.

Intuition.

Batch: Think of a bank teller processing a stack of deposit slips. She doesn't refuse the whole stack if one slip has an illegible amount. She works through each slip, stamps it "OK" or "REJECTED," and hands the whole set back to you at once, a per item outcome, not an all or nothing verdict.

Long running operation (LRO): Think of ordering a custom piece of furniture. The shop doesn't make you stand at the counter for six weeks waiting. They hand you a ticket with a job number and say "come back later, or call us." You poll periodically. When it's ready you get the result; if something went wrong you get a clear error, not a timeout.

What's actually happening.

Batch + partial failure.

A naive batch endpoint returns 200 if the request was valid, or 400 if the whole payload was malformed, but what do you return when some items succeed and others fail? Three designs exist:
All or nothing (transactional): fail the whole request if any item fails. Simple, but often wrong, you'd lose five good items because of one bad one.
First failure abort: process in order, stop at the first error. Predictable but wasteful.
Best effort (partial failure): process every item independently, return a result per item. The HTTP status code signals the aggregate outcome: (all ok), (mixed), (all failed).

HTTP 207 is the right tool for mixed outcomes. Each item in the results array carries its own status. Errors use RFC 7807 ("Problem Details for HTTP APIs"), a standard JSON shape with type (a URI), title, and detail, so clients can machine read errors without string matching messages.

Long running operations (LRO).

Some work simply can't finish in the 30 second HTTP timeout: report generation, video transcoding, large exports, machine learning inference. The pattern:
becomes, the server acknowledges the request, creates a job record, kicks off async work, and immediately returns a jobId and a pollUrl. Nothing blocks.
becomes job state, the client polls this endpoint. The response includes status, a progress percentage, and eventually either a result or an error.
Client backs off, well behaved clients use exponential backoff or server sent headers rather than hammering at 10 req/s.

The status code is the key signal: "I got your request, I'm working on it, come back later." It's not an error; it's a deliberate handoff.

Walkthrough.

The PoC is split into two tabs.

Batch tab.

The textarea holds items in CSV format. The server's route:
Validates the whole body (must have 1, 20 items) with Zod, a malformed body returns with RFC 7807 shape before any item is processed.
Maps over each item independently. Two failure conditions are demonstrated:
Negative amount becomes RFC 7807 error
ID starts with fail becomes RFC 7807 error (simulating a fraud filter)
Returns if there's a mix, if all succeed, if all fail.

The UI surfaces the HTTP status code prominently, noticing vs is the whole lesson. Failed items expand into their RFC 7807 type and detail fields in the collapsible "RFC 7807 error details" section. The default textarea starts with a mix of good items, one fail id, and one negative amount so you see right away.

Retry semantics: in a real system, the client would re submit only the failed item IDs in a follow up batch. The successful items are already committed, re sending them would require idempotency keys (see L04).

LRO tab.

starts a simulated export job. The server returns with a pollUrl instantly. In the background, runJob fires five setTimeout ticks 400 ms apart, advancing progress from 0 becomes 100 and flipping status to done (or failed, 20% chance, to show the error path).

The client polls every 600 ms (via setInterval) and re renders the job list. Each job card shows a live progress bar while running, then the file URL and size when done, or the error message when failed. You can launch multiple export jobs simultaneously and watch them race to completion.

The endpoint is the canonical poll target, the pollUrl in the response points here. The list endpoint is a convenience for the UI to show history.

Tools.
Fastify, HTTP server; routes are. Each route is isolated, no shared mutable state between batch and LRO paths.
Zod, validates and types both BatchBody (array of ) and ExportBody; rejects bad payloads at the boundary before any business logic runs.
setTimeout (simulated async work), stands in for a real job queue (BullMQ, AWS SQS, etc.). In production, replace runJob with an enqueue to a durable worker; the poll API stays identical.
(in process state), stores job records for the demo; in production this would be a DB table (Postgres, Redis) so jobs survive restarts and can be queried across instances.
Chrome DevTools becomes Network tab, watch the return in under 1 ms, then observe the stream of poll requests; confirm and inspect the growing progress field across responses.
curl / HTTPie, reproduce the LRO flow from the terminal: becomes grab jobId becomes until.
Postman / files, save the batch payload with mixed items to re run partial failure scenarios during development; also useful for verifying the RFC 7807 error shapes match your client's parser.
RFC 7807 spec, the standard the error objects follow. Every error has a type (URI), title (human readable), and detail (instance specific). Machine readable without brittle string matching.


Part 12. Realtime Event Streams.

Realtime delivery.
Four ways to get server events to a client, polling, SSE, WebSockets, and webhooks, each with a different tradeoff, plus a rate limiter to protect the server and a contract test gate to keep a 5 year old API alive.

Intuition.

Imagine a stock ticker on the wall of a trading floor. You have four ways to know when the price changes:
Polling, you walk up to the board every 30 seconds and read the number. Simple, but you're late by up to 30 s and you're doing the walking even when nothing changed.
SSE (Server Sent Events), you plug in a radio receiver. The board broadcasts every change over your single channel; you just listen. One direction only, but no wasted trips.
WebSockets, you and the board both get a telephone handset on a persistent two way line. Either side can speak at any time. More overhead to set up, necessary when the client also needs to send high frequency data.
Webhooks, instead of listening yourself, you leave the board your home address. It mails you a letter when the price changes. Works across the internet, fire and forget, but delivery isn't guaranteed without retries.

The rate limiter is the bouncer at the door: you get 10 free entries per second; show up an 11th time and you wait.

The contract test is the photo you took of the board on day one. Before every deployment, a CI job holds up the photo and compares it to the current board. If a column has been renamed or removed, the build fails, you can't ship something that will break every client who is already listening.

What's actually happening.

Transport mechanics.

Polling, the client keeps a cursor (lastSeq). Each request asks "give me everything after seq N." The server returns a slice of its ring buffer. The client updates its cursor and waits a fixed interval. Simple to implement behind any HTTP load balancer. Latency is bounded by the interval, not by the speed of events.

SSE, HTTP/1.1 response that never ends. The server sets and flushes headers immediately. After that, it writes lines whenever a new event arrives. The browser's EventSource API parses these lines and fires message events. The connection is unidirectional (server becomes client) and works through most corporate firewalls because it is standard HTTP. On reconnect the browser sends so the server can replay missed events.

WebSockets, a protocol upgrade over TCP. After the HTTP handshake, both sides get a framed, bidirectional, full duplex channel. Lower overhead per message than SSE (no HTTP headers per event), required when clients send frequent messages back (chat, multiplayer games). Needs careful proxy/load balancer configuration. This PoC notes the WS endpoint but the shell does not guarantee the plugin is loaded, it degrades gracefully to a explanation endpoint.

Webhooks, the server makes an outbound HTTP POST to the client's URL on each event. Reverses the client/server relationship; the consumer registers an endpoint. Reliable cross network delivery requires retries with exponential backoff and signature verification (shared secret in ). Not demoed here as a live transport (it would need a public ingress), but the concept applies to all event driven integrations.

Rate limiting, token bucket.

The server gives each IP a bucket of 10 tokens. Each request consumes one token. The bucket refills at 10 tokens per second. If a request arrives when the bucket is empty, the server returns with a header. This is more bursty friendly than a rigid "10 req per second window", a client that was idle for 5 s has 10 tokens ready to spend at once. In production you'd use Redis so the bucket is shared across server instances.

Contract testing, breaking vs safe changes.

An API contract is the promise your server makes to all consumers. Once clients depend on it, you can only change it safely by following Postel's Law extended over time: be liberal in what you accept, be conservative in what you remove.

Rules for the event schema:

A contract test snapshot tests the schema before a deploy. If the diff contains any breaking rule, the CI gate fails and the deploy is blocked. This is the "5 year evolution" skill: ship changes without breaking anything that worked last year.

Walkthrough.

A Fastify server (server.ts) runs a background ticker that emits a simulated price event every 2 seconds into an in process ring buffer (max 200 events). A holds all active SSE/WS callbacks; publishing an event calls every listener synchronously.

SSE., the handler writes response headers  and flushes. It replays the last 5 events from the ring buffer so a freshly connecting client isn't blank. It then adds send to the listener set. When the request closes (tab closed, Stop button), the close event fires and removes the listener. The handler awaits the close event so Fastify doesn't close the response early.

Polling., validates after with Zod, returns. The client stores the last seq it saw in a ref and increments it. A setInterval at 1.5 s drives the poll loop. You can watch the log fill in chunks rather than one event at a time, that's the latency gap.

Publish alert., validates with Zod, calls. SSE listeners receive it immediately; the polling client picks it up on the next tick. Publish an alert while both transports are compared side by side and you see the latency difference concretely.

Rate limiter. Every call to and runs through. The token bucket is in process (a ). Try hammering the poll button repeatedly to see the 429 response surface in the network panel.

Contract test gate (UI). The right panel lists five proposed schema changes. Click any row and the panel shows whether a CI gate would pass or fail, with a plain English reason. This makes the abstract rule, "don't remove fields", concrete and immediate., returns the current schema shape and the breaking change rules as a JSON document. In a real pipeline, CI runs, diffs it against contract.snapshot.json in the repo, and fails the build on any breaking rule violation. returns your current token count so you can watch the bucket drain in real time.

Tools.
Fastify, the HTTP server; routes for SSE, polling, publish, contract snapshot, and rate status. Its reply.raw node stream is what lets you write the never ending SSE response.
Zod, validates query param and POST bodies at the edge; safeParse keeps handlers clean.
EventSource (browser API), the browser's built in SSE client; fires message events for each line. No library needed. Check the Network panel becomes EventStream tab to see each frame arrive.
setInterval (client polling), the simplest possible polling loop; replace with setTimeout for adaptive back off in production.
Token bucket (in process Map), the rate limiter state store; swap for ioredis with in production so all server instances share one bucket.
Chrome DevTools becomes Network becomes EventStream, filter by "EventStream" to see each SSE frame arrive with its timestamp; indispensable for verifying push latency.
Chrome DevTools becomes Network becomes WS, shows WebSocket frames in real time when the WS transport is active.
curl, streams SSE events to your terminal; disables output buffering so frames appear immediately.
HTTPie, readable HTTP testing with named query params.
Postman / files, save a rate limit test scenario (fire 11 requests in 1 s) to reproduce 429s on demand., the Fastify plugin that adds WebSocket support via ws under the hood; register it once and any route can opt into WS with.
Redis (ioredis), production replacement for both the in process bus (pub/sub channels) and the rate limit bucket (atomic INCRBY + EXPIRE); keeps state consistent across multiple server instances.


Part 13. Api Gateway Platform.

API gateway platform.
An API gateway is the single door every external (and internal) request walks through, the place where your org enforces authentication, quotas, and style rules once instead of in every service.

Intuition.

Think of a building's lobby. There's one reception desk. Every visitor must sign in (auth), wear a badge (identity), and follow the visitor policy (style rules). A guard watches for people making too many trips up the stairs in an hour (quotas). The individual offices behind the elevator don't each hire their own receptionist, that would be chaos. They trust the lobby to enforce the baseline; they only care about their own work.

An API gateway is that lobby. All traffic enters through one choke point. Services behind it see only pre vetted, pre stamped requests.

What's actually happening.

Gateway, a reverse proxy that sits in front of one or more upstream services. Every request hits the gateway first. The gateway authenticates, rate limits, logs, and then forwards the request to the right upstream. Upstreams never need to implement these cross cutting concerns themselves.

Style guide linting, organizations accumulate dozens of services and, without governance, each one makes different decisions: some use camelCase URLs, some omit Content Type, some never send a caller identity header. A gateway can enforce a shared rulebook. Rules fail fast with a structured error (here: 422 + the exact violation) so the caller knows exactly what to fix. In production the rulebook lives in a schema/style registry (often a Git tracked YAML); the gateway reloads it on publish so a merged PR to the style repo is the "merge gate."

Quotas, sliding window rate limiting, a fixed window counter ("100 req/min") resets at a sharp boundary, letting a burst of 200 requests sneak in across the boundary. A sliding window avoids that: for each incoming request, look back exactly windowSeconds and count how many requests that client already made. The standard Redis implementation uses a sorted set keyed by client ID: score = Unix timestamp, member = a unique nonce. ZREMRANGEBYSCORE prunes entries older than the window, ZADD inserts the new entry, ZCARD counts the set, three pipelined commands, one round trip.

Schema registry, a central inventory of every rule, version, and quota policy. Callers can to learn what the gateway enforces before they send anything. In production this feeds a developer portal and a CI job that lints OpenAPI specs against the rules before merge.

Walkthrough.

The PoC has a Fastify server (server.ts) and a React client (Demo.tsx).

Server routes (all under ), the main gateway endpoint. It runs the lint pipeline, then the quota check, then proxies to one of two fake upstream services. On success it adds and headers to the response; on failure it returns structured errors (422 for lint violations, 429 for quota exhaustion)., wildcard proxy variant that also demonstrates path routing to the right upstream., returns the style guide registry (three rules + quota policy). This is the "schema registry" in miniature., returns the current sliding window state for any client without consuming a request slot (used by the UI to refresh the gauge)., returns the last 50 gateway entries: client ID, upstream, status code, violations, quota remaining., dry run linter: submit any request and get back the violations without routing anywhere., clears the audit log and all Redis quota keys for a clean demo., reports gateway + Redis status; returns 503 with a hint when Redis is unreachable.

Lint pipeline, three rules enforced in order, header must be present. Without it the gateway can't attribute quota usage or log the caller., POST/PUT/PATCH must declare. Prevents silent payload mismatches., path segments must be lowercase. Catches or sneaking in.

Any violation returns 422 with the full violation list. The client shows each violation's rule ID and human readable detail.

Quota check, after lint passes, the gateway calls. It pipelines three Redis commands against a sorted set: prune stale entries, add the current request, count the set. If count 10, the request is rejected with 429 +. The UI has a "Flood no 12" button that fires 12 concurrent requests with the same client ID, quota kicks in around request 10 and the audit log shows 429s for the rest.

Demo interactions, three cases to explore:
Happy path, valid, correct headers, under quota becomes 200 + data from the upstream, quota gauge decrements.
Style violation, uncheck "Send X Client Id" or "Content Type: application/json" becomes 422, violation detail shown in the response panel and audit log.
Quota exhaustion, click "Flood no 12" becomes the first 10 succeed (200), the rest get 429. The gauge hits zero and shows the reset countdown.

Graceful degradation, if Redis is not running, getRedis catches the connection error and returns null. All quota checks short circuit to "allowed: true" so the gateway keeps working (linting still enforces). The UI shows an amber warning banner directing you to.

Tools.
Fastify, the HTTP server and routing layer. Its plugin architecture lets you register the entire gateway as a scoped sub application at a path prefix, exactly as production gateways are structured.
ioredis, the Redis client. Used here for the sorted set sliding window quota. Key methods: pipeline for batching ZREMRANGEBYSCORE + ZADD + ZCARD in one round trip; keys for bulk quota reset.
Zod, validates the upstream query parameter so the route handler only ever sees.
Redis sorted sets, the data structure powering the sliding window. inserts a timestamped entry; evicts old ones; counts the remainder. All three run in a pipeline so quota costs one RTT.
(terminal), inspect quota state live: shows every timestamped entry in the window; shows expiry. Essential for debugging sliding window edge cases.
Chrome DevTools becomes Network, inspect and response headers on every request; compare the 200 and 429 payloads side by side.
curl / HTTPie, send raw requests to probe individual gateway rules without the UI, fastest way to confirm a violation fires correctly., the gateway's own observability endpoint. In production this feeds a SIEM or a Datadog log pipeline; here it's polled by the React client to populate the audit table., the liveness/readiness probe. Returns 503 + a human hint when Redis is down; production load balancers use this to pull a gateway instance from rotation.


Part 14. Federated Graph.

GraphQL Federation.
Multiple independently owned GraphQL services, each knowing only its own slice of the world, composed by a gateway into one schema that clients query as if it were a single monolith.

Intuition.

Imagine three departments in a company: HR owns the employee directory, Warehouse owns the product catalog, and Customer Service owns the reviews. Each team runs their own database and their own service. A customer asks: "Who wrote the worst review for the standing desk, and who owns that product listing?" Without federation, you'd either build a monolith that knows everything, or make the client stitch together three separate API calls. Federation gives you a third option: a gateway that speaks to all three departments behind the scenes and hands the client one seamless answer.

The key innovation is that each department publishes a partial schema that describes their types, and critically, how to extend types owned by other departments. "I don't own User, but I can hang reviews off it if you give me the user's ID." The gateway composes those partials into a supergraph and knows the recipe for resolving any field.

What's actually happening.

The directive. Each subgraph marks the field(s) that uniquely identify its entities. tells the composition engine: "if you have a User.id, you can ask the Users subgraph to resolve any User field." This is how cross subgraph references work, not foreign keys in a shared DB, but a protocol: "pass me the key, I'll give you the data."

The query plan. When the gateway receives a query, it builds a query plan, a directed graph of subgraph fetches, sequenced by data dependencies. Fetching products is independent; fetching each product's owner depends on having ownerId first; fetching reviews is parallel with the owner fetch if there's no dependency between them. The gateway issues these fetches, receives JSON fragments, and merges them into one response tree matching the client's selection set.

and entity representations. When the Products subgraph says, it means "I reference this type but I don't own it." The gateway resolves it by calling the Users subgraph with a special entities query, passing. The Users subgraph recognizes this as an entity lookup and returns the fields the gateway needs. The client never sees any of this, it just asked for.

Schema composition. Before any of this runs at query time, the gateway (Apollo Router, Hive Gateway, or a custom router) runs schema composition: it reads each subgraph's SDL, validates that types match across services, checks for conflicts, and produces the supergraph SDL. This is a build time artifact, which is why a schema registry + schema linting in CI matters: you catch breaking changes before they reach production.

Ownership. Each subgraph is independently deployed. The Users team ships to production without coordinating with the Products team. Federation is the contract that makes that independence safe.

Walkthrough.

Three in process "subgraphs" (Users, Products, Reviews) share a Fastify backend for this PoC, in production each would be a separate deployed service.

Explorer tab. Four preset queries cover the full resolution surface:
All products + owner + reviews, the gateway hits all three subgraphs: Products for the root list, Users for each owner, Reviews for each reviews, then Users again for each review.author. The Query Plan panel shows every fetch in order, animating them as they resolve.
All users + their products, Users subgraph first, Products subgraph second. Reviews subgraph is never called because the query doesn't select any review fields, the gateway prunes unused fetches from the plan.
Single product by @key, entity lookup by id; three fetches: Products becomes Users (owner) becomes Reviews, then Users again (review authors).
Single user by @key, two fetches: Users becomes Products (owned products).

The Query Plan panel on the right animates each fetch as it resolves. Each row shows: which subgraph, which operation, and what arguments (the representations) were passed. The badges at the top show which subgraphs were actually hit, notice that the users query never touches Reviews.

Schema tab. The composed supergraph SDL, what clients see and query against. Note annotations and fields showing which subgraph owns what.

Subgraphs tab. Each subgraph's partial schema, URL (where it would live in production), and the types it owns.

server.ts implements three routes, returns the composed supergraph SDL., hand rolled query executor that replicates what a real gateway does: parse the selection set, build the fetch sequence, resolve cross service references by passing entity IDs between "subgraph" resolvers, merge results., returns subgraph metadata for the Subgraphs tab.

The query executor deliberately logs every "subgraph fetch" as a FetchEvent so the UI can visualize the query plan. Real gateways (Apollo Router) emit this as the queryPlan extension on the response, this PoC mirrors that shape.

Tools.
Apollo Router, the production grade gateway for Apollo Federation; reads the supergraph SDL, builds query plans, and executes them against subgraphs. Use it when you need federation at scale with subscription support, progressive override, and OTEL tracing.
Apollo Federation SDL (, ), the declarative contract that tells the composition engine how entities cross subgraph boundaries. Understand these four directives and you can reason about any federated schema.
Hive Gateway / GraphQL Mesh, alternative gateways; Hive Gateway is schema registry native, Mesh handles non GraphQL sources (REST, gRPC) in the mesh, useful when subgraphs aren't all GraphQL.
Apollo Rover CLI, the tool for schema composition  and schema checks. Use in CI to catch breaking changes before they reach the gateway.
Apollo Studio / Hive Schema Registry, stores published subgraph schemas, runs composition, tracks schema history, and surfaces breaking change diffs on every PR. The schema registry is the deployment gatekeeper., runs a local supergraph from subgraph SDL files without a running schema registry; use it while developing a new subgraph in isolation.
Apollo Sandbox / GraphiQL, browser IDE for exploring the supergraph; use the Query Plan tab in Sandbox to see the exact fetch sequence the gateway would execute for your query.
Chrome DevTools becomes Network, inspect the single request to the gateway vs what you'd need without federation (N separate XHRs); confirms the gateway is the only HTTP hop the client makes.
Fastify, the HTTP server for both the gateway and each subgraph in this PoC; in production each subgraph runs as its own Fastify/Express/whatever service.
Zod, validates the GraphQL request body  at the gateway edge so malformed requests are rejected before the query planner runs.
curl / HTTPie, test federation behavior directly: and inspect the extensions.queryPlan field to see the fetch sequence without the UI.


Part 15. Debug.

API Design: Debugging at Staff Level.
Debugging an API is rarely about a crash, it's about a contract that lied. The bug is usually not "the code threw," it's "the response said one thing and did another," and the whole discipline is learning to read the gap between what the envelope claimed and what actually happened.

Most guides teach you to debug code. An API is different: the thing that breaks is the contract, the promise a caller built on, and the failure often shows up in a client you don't own, days after you shipped, with no stack trace anywhere. So API debugging leans less on the debugger and more on the wire: what did the request really carry, what did the response really say, and where did those two diverge from the promise. This playbook is the ordered set of moves a staff engineer makes to close that gap fast.

How this layer fails.

The characteristic failure modes here are specific to contracts, not to logic:
Status code lies. The response says on a create (caller can't tell "created" from "here's data"), on an error (caller never triggers its error path), or on bad input (a client mistake masquerading as a server fault, so callers retry a request that will never succeed). The body and the status disagree.
Silent contract drift. A field was renamed, removed, narrowed, or made newly required, and the change shipped in place instead of behind a version boundary. Nothing errors on your side; a client crashes on undefined on theirs.
Duplicate side effects. A POST succeeded but its response never reached the client (timeout, dropped connection); the client retried; without an idempotency key you now have two charges, two orders, two emails.
Pagination corruption. Offset pagination under concurrent writes skips or doubles rows (the ghost row bug), no error, just a feed that's subtly wrong.
Fan out explosions. A GraphQL resolver or federated query plan issues one database call per nested item (N+1), fine on seed data and catastrophic on production volume.
Version translation bugs. A v1 handler adapting old input into the canonical model mis maps a split field (name becomes firstName/lastName), nulling data or writing the wrong shape into the shared store.
Quota misfires. A fixed window limiter lets a caller burst double the limit across a boundary; or the limiter fails closed when its store is down and takes the whole API offline.
Realtime delivery gaps. An SSE/WebSocket client misses events during a reconnect it didn't replay; a webhook consumer is down and the producer's retries either give up or storm.
Async lifecycle rot. An LRO job is stuck in running forever because its worker died, and clients poll it endlessly with no failed terminal state to release them.

Notice what's common: almost none of these throw. They're semantic failures, the contract behaves differently than it promised, which is exactly why they hide.

The triage sequence, the first fifteen minutes.

Work outside in, from the observable envelope toward the code, because the envelope is where the contract lives and it's the cheapest thing to read.
Read the status code family first. It instantly partitions the problem. A says "the client (allegedly) did something wrong", suspect input, auth, versioning, or a mislabeled server fault. A says "the server broke", suspect a handler, a downstream dependency, or an unvalidated input that should have been a. A that's still "wrong" is the most dangerous case: the contract is lying, and you're hunting a semantic bug, not an exception. Why first: it costs one glance and eliminates whole categories.
Reproduce the exact call by hand with, cutting the client out. This splits "the contract is broken" from "the client is broken", the single most important fork in API debugging. If curl reproduces the wrong envelope, the fault is server side and you stay. If curl is clean, the bug is in the client, CORS, or serialization, and you switch to the Network panel. Why second: everything downstream depends on knowing which side of the wire owns the bug.
Locate the request in the pipeline: gateway or service? If the failing status could come from ingress ( style lint, quota, auth), check the gateway logs, a request the service never saw was killed at the edge, and grepping the service logs will waste ten minutes finding nothing. Why third: once you know the fault is server side, the next cut is which server layer, and ingress vs service is the biggest, cheapest split available.
Only now open the handler. By this point you know the failure class (status family), the responsible side (server vs client), and the layer (gateway vs service). You're opening code with a hypothesis, not spelunking.

The logic of the order is strictly cheapest and most eliminating first: a glance at a status code, then one curl, then one log check, each halving the search space before you read a line of application code.

Localizing the fault.

Every bisection strategy here is about cutting the search space in half with a single decisive test:
Client vs contract: replay the exact request with curl (or "Copy as cURL" from the Network panel). Clean curl becomes client bug; broken curl becomes contract bug. This is the master cut; make it first.
Gateway vs service: hit the service directly, bypassing the gateway (from inside the network). Same failure becomes service owns it; failure disappears becomes the gateway rejected or reshaped the request.
Version A vs version B: fire the identical logical request at and (or with each version header). If one shape is correct and the other isn't, the bug is in that version's translation layer, not the shared store.
Single item vs batch: for a /batch endpoint, submit each item alone. If every item passes solo but the batch fails, the bug is in the aggregation/partial failure logic, not the per item handler.
Deep vs shallow selection (GraphQL): binary search the query plan by pruning the selection set. Remove nested fields until the latency or error vanishes; the level where it disappears is the resolver doing the damage. This corners an N+1 to a specific edge.
One client vs all clients: if only one caller is affected, suspect their scoping, a stale idempotency key, an old build sending a removed field, their own quota bucket, not a global contract break. If all clients broke at once, suspect a deploy: diff against the contract test snapshot.

The hard bugs.

The retry storm duplicate (the lost response bug). A charge is created twice, but the logs show the client only "tried once", because from the client's view the first response never arrived, so it retried, and both attempts succeeded server side. This is a heisenbug of the network, not the code: it only manifests when a response is lost in flight, which you can't easily reproduce on a fast local network. Corner it by looking at the result, not the request count: is there an idempotency key on the operation, and did two distinct requests with the same key both do work? A staff engineer stops trying to reproduce the dropped packet and instead proves the idempotency contract directly, fire two identical keyed requests concurrently and confirm one is tagged replayed and the ledger moved once. If there's no key at all, you've found the bug: the operation was never retry safe.

The ghost row pagination heisenbug. A user reports "I saw the same item twice" or "an item vanished mid scroll," and it's un reproducible on demand, because it only happens when a row is inserted or deleted while someone is paging, and only under offset pagination where position is defined by arithmetic  rather than content. Corner it by reproducing the condition, not the symptom: page with offset while inserting a row at the head between requests, and watch the boundary row skip or repeat. The fix is structural, cursor/keyset pagination anchored to real row values, not a patch to the offset math, which cannot be made correct under concurrent writes.

The N+1 that only wakes up in prod. A GraphQL or federated query is instant on seed data and grinds under load, because a resolver fires one database call per item at a nesting level and the cost is linear in a row count your test fixtures never reach. It hides because dev data is small. Corner it before prod by reading the query plan rather than the latency: a per item fetch at a nesting level is the N+1 signature, visible on three rows. Under a live incident, prune the selection set to find the exploding level, then collapse it with a batching loader that coalesces the per item calls into one batched query per tick.

The clock boundary quota burst. A caller "exceeds" a limit that says it's holding, because a fixed window counter resets on a sharp clock boundary, 100 requests in the last second of one window plus 100 in the first second of the next is 200 in two seconds, technically compliant. It's a time bug and looks like a limiter malfunction. Corner it by checking whether the window is fixed or trailing: if the burst always straddles a round clock second/minute, that's the boundary loophole, and the fix is a sliding window anchored to "now" rather than a fixed reset.

The "works in curl, dies in the browser" CORS/expose headers bug. The server is provably correct under curl, yet the web client sees a null header or a blocked request, because the browser enforces CORS and header exposure rules curl ignores. A custom header like exists on the wire but is invisible to fetch unless the server lists it in, and a real request can be blocked by a failed preflight the developer never notices. Corner it in the Network panel: look for the preflight OPTIONS, and check which response headers are actually exposed. The trap is that the server is right, the contract is complete but un consumable by this client class.

False trails.
A that's really a. An unvalidated bad input crashes deep in a handler and surfaces as a server error, sending you hunting a server bug when the real fix is edge validation that rejects the input as a client error up front. If a correlates with a specific malformed payload, suspect a misclassified.
"The API is slow" that's really the client's round trips. The server responds fast per call, but the client makes N sequential calls for related data (an under fetching design) or polls an endpoint far too aggressively. The waterfall, not the server timing, tells the truth.
A CORS error in the console masking a real. The browser reports a CORS failure because the error response lacked CORS headers, but the underlying response was a. Chasing the CORS config wastes the session; the actual bug is whatever made it.
Intermittent s after a successful write. Looks like a routing or existence bug; is often a read after write hitting a replica that hasn't caught up (eventual consistency). The resource exists, you read the wrong copy.
s blamed on the limiter. The limiter is working perfectly; a client without backoff is hammering the endpoint and tripping it. The fix is client side retry discipline (, exponential backoff), not a looser limit.

The through line: in this domain the loudest symptom (a, a CORS banner, a slow page) is frequently a downstream echo of a quieter upstream cause (bad input, a missing header, chatty client design). Distrust the loud signal.

When to stop debugging.

Root cause is a luxury; a stable contract is the obligation. A staff engineer stops root causing and stabilizes when the contract is actively breaking clients, not when the bug is fully understood. Concretely: mitigate first when a shipped breaking change is crashing live callers (a removed/renamed/narrowed field), when a duplicate side effect bug is producing real charges or orders, or when a limiter failing closed has taken the API down. In each case the correct move is to restore the promise, not to finish the investigation.

The mitigations, in rough order of reach for: roll back the schema/version so the old contract returns; flip a feature flag to disable the new path; widen a narrowed type back to accept the old values; fail open the non critical dependency (quota) while keeping the critical one (validation) enforced. All of these buy back the contract in minutes, versus a root cause fix that may take hours.

But you preserve evidence while you stabilize, because a rollback that destroys the reproduction leaves you blind to the next occurrence. Before rolling back: capture the offending request and response envelopes in full, the exact payload that triggered it, the trace/correlation ID (and the idempotency key and resolved version, if you logged them), and the schema snapshot diff that shows what changed. Snapshot these first, mitigate second, root cause third, with the evidence in hand and no customer bleeding. The discipline is that "make it stop" and "understand why" are separate phases, and a staff engineer never lets the second block the first.

See also.
Tools for this domain, the instrument panel: curl, the Network panel, contract test snapshots, trace IDs, and when to reach for each.
The full API Design course, the ten level concept map this playbook debugs against (this guide has no separate concepts.md; the high level lesson is its concepts spine).
Idempotency keys, the mechanism behind the duplicate side effect and retry storm bugs above.
Resource modeling & pagination, the offset vs cursor correctness gap behind the ghost row heisenbug.
API design beyond REST, deeper on the gRPC/GraphQL/federation surfaces whose query plan and N+1 failures appear here.
Rate limiting & quotas, the token bucket and sliding window internals behind the clock boundary burst bug.
Webhooks, reliable outbound delivery, retries, and signature verification for the realtime delivery failure mode.


Part 16. Tools.

API Design: Tools.
The staff engineer's instrument panel for API design, the handful of tools that let you see what your contract actually promises, prove what a request actually did, and enforce that promise before a client ever depends on it. Most API bugs are invisible until you point one of these at them.

API design has an unusual property: the artifact you ship, a contract, is not directly observable. You can read the code and still not know what the API promises, because the promise lives in the exact combination of verb, status code, headers, and body shape that a caller comes to rely on. The tools below exist to make that invisible contract visible: to show you the real envelope on the wire, to pin the contract down as data, and to catch the moment you break it. A staff engineer doesn't reach for these to write the API, they reach for them to know what the API is really doing, which is a different and harder question.

The toolbox at a glance.

Core tools, deeply.

(and its friends HTTPie, files).

What it is. A way to fire a raw HTTP request from the terminal and see the unvarnished response, status line, every header, and the body, with nothing between you and the server. prints the status and headers alongside the body in one shot; HTTPie and VS Code's REST Client ( files) are the same idea with nicer formatting and reusable saved snippets.

How a staff engineer actually uses it. Not to "test that it works", to isolate. The single most valuable move in API debugging is cutting the client out of the loop. When a frontend engineer says "the create endpoint is broken," you don't open their code; you fire the exact POST by hand and read the envelope. If curl gets a clean with a Location header, the contract is fine and the bug is in the client (or in CORS, or in serialization). If curl gets a where it should be, or a where it should be, you've localized the fault to the server in thirty seconds. You also use it to confirm the unglamorous parts of the contract that UIs hide: that a DELETE really returns with an empty body, that a carries the RFC 7807 error envelope and not a stack trace, that PATCH left the untouched fields alone.

One power move. Fire the same request twice back to back and compare. This is how you smoke test idempotency by hand: two identical calls with the same idempotency key should return the same chargeId, and a GET of the resulting resource should show one charge, not two. Two identical calls that produce two resources is a duplicate side effect bug you just caught before a customer did.

Blind spot. curl tells you nothing about what a browser will do. It doesn't run CORS preflight, it doesn't enforce, and it happily reads headers a browser would hide. A route that's perfect under curl can still be broken for a web client. curl proves the server's contract; it cannot prove the browser can consume it.

Browser DevTools becomes Network panel.

What it is. The panel that shows every request the real client made, method, URL, status, request and response headers, payload, response body, and a timing waterfall.

How a staff engineer actually uses it. As the tie breaker when "it works in curl but not in the app." The Network panel is where you see the things curl can't: the CORS preflight OPTIONS that failed before your real request ever ran, the the client actually sent (often not what the developer thinks), the custom header like that's present on the wire but invisible to fetch because the server never listed it in. You read the waterfall not for micro optimization but to distinguish "the server is slow" from "the client fired six sequential round trips because the API forces N calls for related data", an over fetching/under fetching design smell, not a performance bug.

One power move. "Copy as cURL" on a failing request, then replay it in the terminal. This instantly bridges the two tools: you take the browser's exact request, every header, cookie, and body byte, and re run it without the browser, splitting a client bug from a contract bug with zero guesswork about what the client "really" sent.

Blind spot. It only shows requests this browser, on this origin, actually made. It can't show you what a mobile app on an old build sends, or what a server to server caller does, precisely the clients most likely to break on a contract change. Browser visible traffic is a biased sample of your real client population.

OpenAPI spec + typed codegen.

What it is. A machine readable description of every path, parameter, and response shape (the REST equivalent of a file), plus tooling that turns that spec into typed client code at build time, generating types, wrapping calls so a mismatched field is a compile error.

How a staff engineer actually uses it. As the single source of truth that both sides agree on before code exists, and as a lint target in CI. The staff move is to treat the spec as the contract and the implementation as a follow on, design the envelope (status codes, error shapes, pagination params) in the spec, review that, and only then build. Downstream, a generated client means a breaking change to the spec turns into a red build in every consumer that regenerates, which is exactly where you want to discover it. This is how you buy gRPC style compile time safety without giving up HTTP's caching and tooling story.

One power move. Wire spec drift detection into CI: generate the spec from the running server (or validate the running server against the checked in spec) and fail the build if they diverge. This closes the classic gap where the documented contract and the deployed contract quietly drift apart until an integrator files a bug.

Blind spot. The spec describes shape, not behavior. It cannot tell you that your PUT nulls out omitted fields, that your POST isn't idempotent under retry, or that your offset pagination skips rows under concurrent writes. A perfectly valid OpenAPI document can describe a semantically broken API. Shape conformance is necessary, never sufficient.

Schema validation at the edge (Zod).

What it is. A validation library that checks an incoming body against a schema and, in the same call, hands your handler a fully typed, guaranteed valid value, or returns a structured list of exactly which fields failed and why.

How a staff engineer actually uses it. As the boundary that converts untyped, untrusted input into typed, trusted data in one place, so no handler ever hand writes an if forest. The real value isn't type safety, it's the error contract. A safeParse failure becomes a precise with a machine readable issues array (field + what was wrong), which is the difference between an API that helps a caller fix their mistake and one that stonewalls them with a generic 500. Staff engineers put the validator at the very edge, before any business logic, because a validation failure is a client error  and must never be allowed to surface as a server error  deeper in the stack.

One power move. Reuse the same schema for validation and for the OpenAPI/response types, so the thing you validate against and the thing you document are provably the same object, no drift between "what the docs say" and "what the server accepts."

Blind spot. It validates one request in isolation. It cannot see cross field or cross request invariants that depend on stored state, "this idempotency key was already used," "this cursor is stale," "this version's field split hasn't been applied." Edge validation guarantees a well formed request, never a legal one.

Contract test snapshot in CI.

What it is. A stored snapshot of your API or event schema plus a CI job that diffs a proposed change against it and classifies the change as breaking (remove a required field, rename, narrow a type, add a required field) or safe (add an optional field, widen a type), failing the build on anything breaking.

How a staff engineer actually uses it. As the mechanism that lets a long lived contract survive years without breaking last year's client. The rule it encodes, be liberal in what you accept, conservative in what you remove, is impossible to enforce by human vigilance across dozens of PRs, so you make it a gate. The staff framing: a breaking change isn't forbidden, it's routed, it must go through a new version boundary (a, a new event type) rather than mutating the existing shape in place. The contract test is what forces that routing to happen instead of a well meaning "small tweak" silently shattering downstream consumers.

One power move. Run the consumer's own recorded expectations against your provider in CI (consumer driven contract testing), so you fail before deploy on exactly the fields a real consumer depends on, not on your guess about what they might use.

Blind spot. It only catches changes to fields something has snapshotted. A field no test covers can break freely, and a semantic change that keeps the shape identical, you kept the status field but changed when is emitted, sails straight through. It guards structure, not meaning.

Redis (idempotency + rate limit store).

What it is. A fast shared key value store that, in this domain, does two jobs: it holds the idempotency key becomes result mapping that makes retried POSTs safe, and it holds the per client counters (token buckets, or sorted sets for sliding windows) that enforce quotas across many server instances at once.

How a staff engineer actually uses it. As the shared brain that makes stateless app servers behave consistently. Idempotency and rate limiting both fail the moment each server instance keeps its own count, a caller load balanced across ten instances gets ten times the quota, and a retry that lands on a different instance duplicates the side effect. Putting the state in Redis is what makes "exactly once" and "N requests per window" true globally. Staff engineers care most about the atomicity: a first write wins insert for idempotency, and a prune insert count sequence pipelined into a single round trip for sliding window limits, so two concurrent requests can't both think they're the first.

One power move. Design the quota/idempotency path to fail open on the non critical check and fail closed on the critical one. When Redis is unreachable, treating a quota check as "allowed" keeps traffic flowing (a brief over limit is survivable), while still rejecting genuinely malformed requests. Deciding which dependency is allowed to fail open, before the outage, is the staff move.

Blind spot. Redis state is fast but not durable by default, and its TTLs are a footgun: an idempotency record that expires before a slow client retries turns a "safe replay" back into a "duplicate side effect." The store tells you a key exists now; it can't promise it existed for the whole retry window a client might use.

gRPC + reflection tooling; GraphQL introspection + query plan view.

What it is. For gRPC: the schema is the contract, and a reflection capable client lets you call a binary RPC surface by hand even though there's no URL to curl. For GraphQL: introspection ( schema) exposes the full type graph at runtime, and a query plan view shows which subgraphs a federated query will actually fetch and in what order.

How a staff engineer actually uses it. These are the "curl equivalents" for the non REST surfaces, the way you inspect a contract you can't just hit with a browser. On the gRPC side you use reflection to confirm a method's real request/response messages when the generated client and the running server disagree. On the GraphQL side, introspection tells you what's possible and the query plan tells you what a specific query will cost: which subgraph gets called, which calls run in parallel, and, critically, which subgraphs get pruned because the query never selected their fields.

One power move. Read the query plan to catch an N+1 before it ships: if the plan shows a per item fetch at a nesting level, that's the signature of a resolver that needs a batching loader, visible in the plan long before it shows up as prod latency.

Blind spot. Introspection and reflection show the schema, never the runtime cost against real data volume. A plan that looks clean on three seed rows can melt under a production graph with deep nesting and large fan out. The shape of the query is not its price.

Gateway / reverse proxy access logs.

What it is. The request log at the single ingress every call passes through before reaching any service, where auth, style guide linting, and quota enforcement happen centrally.

How a staff engineer actually uses it. As the first place to look when a request fails in a way the service never saw. A from a style lint rule (missing, non JSON, mixed case path) or a from the limiter is generated at the gateway, the service log will show nothing, because the request never got there. The staff instinct on any "the service returned an error I can't find in the service logs" is: check whether the gateway rejected or reshaped it first.

One power move. Bypass the gateway and hit the service directly (from inside the network) to cleanly split "gateway rejected it" from "service mishandled it", the single fastest bisection in a layered ingress.

Blind spot. The gateway sees the request as it arrives at the edge, not as the client constructed it. If a client SDK mangles a request before sending, or a CDN rewrites it, the gateway log shows the already transformed version and quietly hides the real origin of the corruption.

Structured request logs + trace IDs.

What it is. Per request log lines carrying a correlation/trace ID that follows one logical request across every hop, gateway, service, downstream calls, so you can reconstruct a single request's whole lifecycle.

How a staff engineer actually uses it. To turn "a customer says their charge failed at 2:03pm" into one specific request's story. Without a shared trace ID you're grepping timestamps across services and guessing; with one you pull the entire path of that exact call. Staff engineers insist the trace ID be client visible (returned in a response header or error body) so a bug report can carry the ID straight to the log line, collapsing a support round trip into a single lookup.

One power move. Log the idempotency key and the resolved API version on every mutating request. When a duplicate charge or wrong shape bug appears, those two fields instantly tell you whether it was a retry replay and which version's translation layer handled it, the two most common culprits, pre answered.

Blind spot. Logs only contain what you chose to log, and the reflex to redact means the offending field is often the one scrubbed out. A trace can prove that a request failed and where, while omitting the payload detail that explains why. You see the path, not always the poison.

Choosing under pressure.
"A response looks wrong (unexpected status, missing header, wrong body)." Reach for first, always. Reproduce the exact call by hand to confirm the server's real envelope before you touch any client code. If curl is clean but the browser fails, move to the Network panel, the fault is in CORS, serialization, or the client, not the contract.
"A client that worked yesterday is suddenly broken." Assume a contract change until proven otherwise. Diff the deployed schema against the contract test snapshot; if a breaking change slipped through (removed/renamed/narrowed field), that's your answer. This is a versioning failure, and the fix is usually to restore the old shape behind a version boundary, not to patch the client.
"Requests are being rejected and the service logs are empty." Go to the gateway logs, a request the service never saw was killed at ingress (style lint, quota, auth reject). Then bypass the gateway and hit the service directly to confirm the service itself is healthy.
"The API is slow / making too many calls." For REST, the Network waterfall tells you whether it's one slow response or N sequential round trips (an under fetching design problem). For GraphQL, read the query plan for a per item fetch signature, that's N+1, and the fix is a batching loader, not a bigger database.

Setup that pays rent.

The incident is not the time to add logging. Everything here is cheap to wire in on day one and priceless the day something breaks:
A checked in OpenAPI (or, or GraphQL SDL) spec, validated against the running server in CI. This is the artifact that makes "what does the API promise" answerable at all. Retrofitting it after the fact means reverse engineering your own contract from handlers.
A contract test snapshot as a deploy gate. Establish it before you have external clients, because its whole value is catching the first breaking change, and by the time you have clients, the change that breaks them is already in flight.
Trace/correlation IDs on every request, surfaced to the client. Instrument this before you need it, because you cannot retroactively add a trace ID to the request that already failed. Log the idempotency key and resolved version alongside it.
Edge validation on every mutating endpoint from the first commit. A route that ships without it will leak client mistakes as s, and by the time you notice, callers have already built retries around the wrong error class.
The idempotency and rate limit state in a shared store (not per instance memory) from the start. The single instance version works in dev and silently breaks the moment you scale to two instances, which is exactly when you're too busy to debug it.
set for every custom header a browser client must read. Decide this when you add the header, not when a frontend engineer reports that is mysteriously null in fetch.

The pattern across all of these: a contract is only as real as your ability to observe and enforce it. Wire the observation and the enforcement in while the API is calm, and every future incident starts with evidence instead of a guess.


Part 17. Dictionary.

API Design, Dictionary.

Every term a reader meets across the ten lesson ladder, defined plainly in one or two sentences. Alphabetical, grouped under headings.

Numbers.

202 Accepted
The status a long running operation endpoint returns when the server has recorded the job and kicked off async work but the work itself isn't finished, the response carries a job id and a poll URL, and nothing about the request blocks on completion.

204 No Content
The status a successful DELETE returns, with no response body, the resource is gone, so there's nothing left to describe. Also used by a PUT/PATCH that processes without echoing the record back.

207 Multi Status
The status a best effort batch endpoint returns when the items it processed had mixed outcomes, some succeeded, some failed. It signals the aggregate result while each item in the response body still carries its own individual outcome.

429 Too Many Requests
The status returned when a caller has exhausted its rate limit allowance, an empty token bucket or an exceeded sliding window quota, typically paired with a header telling the caller when it's safe to try again.

Symbols.

@external Directive
A GraphQL Federation SDL annotation marking a field a subgraph references but does not own. The gateway resolves it by calling the owning subgraph's entity lookup query with a representation carrying the type name and key.

@key Directive
A GraphQL Federation SDL annotation marking the field(s) that uniquely identify a subgraph's entity type. Any subgraph holding that key value can ask the owning subgraph to resolve the rest of the entity's fields, the mechanism that replaces foreign keys in a shared database.

A.

API Gateway
A reverse proxy every request passes through first, enforcing authentication, quotas, logging, and style rules once at a single door so upstream services never have to implement those cross cutting concerns themselves.

Audit Log
The gateway's own record of every routing decision, client id, upstream, status code, any lint violations, and remaining quota, used for debugging and as the source an observability pipeline would consume.

B.

Best Effort Batch
A batch processing design where every item in a request is processed independently regardless of whether other items succeed or fail, returning a per item result rather than an all or nothing verdict.

Breaking vs. Safe Schema Change
The rule for evolving a shipped schema: removing a required field, renaming a field, narrowing a type, or adding a required field all break existing consumers; adding an optional field or widening a type does not, because consumers ignore unknown keys and already valid values keep validating.

C.

Content Negotiation
Using the Accept request header to let a single endpoint serve multiple representations, different formats, or a specific API version, without encoding the choice in the URL.

Contract Test Gate
A CI check that snapshots an API's schema and diffs it against the current shape before every deploy, failing the build if the diff violates a breaking change rule, the mechanism that keeps a long lived API from breaking clients that depend on it.

Cursor / Keyset Pagination
A pagination strategy where the client holds a pointer to the last row it saw and the server turns it into a filter. Because position is defined by a value in the data rather than an arithmetic offset, no concurrent insert can cause a row to be skipped or duplicated.

D.

Deprecation Header
A response header  attached to an old API version's responses, stating when the decision to deprecate it was made and giving clients a machine readable signal to start planning a migration.

E.

Entity Representations
The small JSON objects  a federation gateway passes to a subgraph's entity lookup query to ask it to resolve the rest of a field on a type it doesn't own.

EventSource
The browser's built in client for Server Sent Events. It opens the long lived HTTP connection, parses incoming lines, and fires a message event for each one, no library needed.

Exponential Backoff
A client retry strategy where each successive retry waits longer than the last, used by well behaved clients polling a long running operation so they don't hammer the poll endpoint at a fixed high rate.

F.

Fail Open
The degraded mode behavior a gateway takes when its quota store is unreachable: quota checks default to "allowed" so requests keep flowing while style guide linting keeps enforcing, and the health endpoint reports the degradation rather than pretending nothing is wrong.

Field Selection Allowlist
A server side list of permitted column or field names that a client's query param is checked against before it becomes a dynamic column list, keeping arbitrary client input away from query construction.

G.

GraphQL Selection Set
The enclosed set of fields a client names in a query, telling the server exactly the shape of data it wants back; the response mirrors the selection set field for field.

gRPC Streaming Modes
The four call shapes gRPC supports over its multiplexed HTTP/2 transport: unary (one request, one response), server streaming, client streaming, and bidirectional streaming.

H.

HTTP Verb
The method on an HTTP request carrying the semantics of the operation. The five used constantly: GET (safe, cacheable, no body), POST (create or command, not idempotent), PUT (full replace, idempotent), PATCH (partial update), DELETE (remove, idempotent).

HTTP/2 Multiplexing
HTTP/2's ability to run many independent request/response streams over a single TCP connection, the transport feature that makes gRPC's streaming modes efficient.

I.

Idempotency Key
A unique key the client mints per logical operation and resends unchanged on every retry of a non idempotent request (typically POST). The server stores the first time it sees the key and replays that stored result on every later call with the same key, so the underlying work happens exactly once.

L.

Last Event ID
A header the browser sends automatically when reconnecting a Server Sent Events stream, letting the server replay any events the client missed while disconnected.

Location Header
A response header on a response pointing at the URL of the newly created resource, so the caller learns where the new thing lives without parsing the response body.

Long Running Operation (LRO)
The pattern for work that can't finish inside an HTTP timeout: the create call returns immediately with a job id and a poll URL, and a separate job endpoint reports status moving.

Lost Response Retry
The failure idempotency keys exist to solve: the server successfully does the work, but the response back to the client is lost, dropped connection, timeout, so the client can't tell success from failure and retries the same operation.

N.

N+1 Resolver Problem
The GraphQL performance trap where a naive resolver hits the database once per item in a list because the client's query can nest arbitrarily deep. The standard fix is batching and caching all data source calls within a single request tick.

Nested vs. Flat Resource Routes
The choice between (nested, the URL itself expresses "this child belongs to that parent") and (flat). Nest when the child route only makes sense under the parent and the parent id is enough to scope the query; go flat when clients need the child list independent of any one parent.

O.

Offset Pagination
A pagination strategy built on plus a. Trivial to implement, but if a row is inserted while a client is between pages, every subsequent row shifts, the client skips a row or sees a duplicate.

Opaque Cursor
The pagination pointer a cursor based API hands back to the client, often a base64 encoded value derived from the last row seen. The client treats it as an inert token to pass back unmodified; the server decodes it into a keyset filter.

OpenAPI Spec
A machine readable YAML/JSON document describing every path, parameter, and response shape of a REST API, REST's equivalent of a schema file, that tooling can turn into compile time types for a typed client.

P.

Poll URL
The URL returned alongside a response that a client calls repeatedly to check a long running job's current state.

Polling Cursor
The lastSeq (or similar) value a polling client keeps between requests to an endpoint like, asking each time for "everything after the sequence number I last saw."

Protobuf
Google's binary serialization format used by gRPC. Messages are defined in a schema file, compiled into typed client and server code, and serialized to a compact binary payload typically several times smaller than the equivalent JSON.

Q.

Query Plan
The dependency ordered graph of subgraph fetches a federation gateway builds for an incoming query: independent fetches run in parallel, fetches that need a key from an earlier result are sequenced behind it, and subgraphs the selection set never touches are pruned from the plan entirely.

R.

Redis Sorted Set Quota
The production data structure behind a sliding window rate limiter: a sorted set keyed by client id, scored by timestamp. A request is checked by pruning entries older than the window, adding the new entry, and counting the set, three commands pipelined into one round trip.

Replayed Response
The result an idempotency protected endpoint returns when it recognizes a key it has already seen: the original stored result, returned verbatim, with no new work performed.

REST Uniform Interface
REST's defining discipline: the URL identifies the resource, the HTTP verb names the operation, and status codes carry semantics, the same conventions every cache layer (browser, CDN, reverse proxy) already understands without special configuration.

Retry After
A response header telling a rate limited or throttled client how long to wait before retrying, sent alongside a, or usable by a backing off client polling a long running operation.

RFC 7807 Problem Details
The standard shape for HTTP error bodies, type, title, status, detail, used consistently across every 4xx/5xx response so clients parse one error branch instead of switching on ad hoc message strings.

Route Param vs. Query Param
The split between the two places identifying information can live in a URL: a route param  identifies which resource, while a query param  filters or paginates a collection. Mixing the two up is the most common beginner mistake.

S.

Schema Composition
The build time step where a federation gateway reads every subgraph's partial schema, validates that shared key types agree across services, checks for conflicts, and produces the composed supergraph before any query runs against it.

Schema Registry
A central inventory of the rules, versions, and policies a platform enforces, the gateway's rulebook, or in federation, every subgraph's published schema and history, fetchable so callers and CI can check against it before sending traffic.

Schema Validation at the Boundary
Parsing and validating a request body or query param against a schema before a handler ever sees it, so the handler receives guaranteed typed, guaranteed valid data and a bad input returns a structured instead of a runtime crash.

Server Sent Events (SSE)
A one directional push transport built on a never ending HTTP response: the server sets and writes lines as events occur, while the browser's native EventSource client consumes them. Works through most firewalls because it's standard HTTP.

Sliding Window Rate Limit
A quota strategy that, for each incoming request, looks back exactly one window's worth of time and counts how many requests that client already made, avoiding the burst a fixed window counter lets through right at its reset boundary.

Status Code Family
The five groupings HTTP status codes fall into: informational, success, redirect, client error, server error. The family alone tells a client the class of outcome before it reads anything else.

Style Guide Lint Rule
A convention a gateway enforces on every incoming request, a caller identity header present, a JSON content type on mutating methods, lowercase path segments, so services behind it never see inconsistent, unattributable traffic.

Subgraph
An independently owned and independently deployed GraphQL service that publishes a partial schema describing the types it owns and, via /, how it extends types other subgraphs own.

Successor Version Link
A response header on a deprecated API version, pointing machine readably at its replacement so a client or its tooling can find the new endpoint without a human reading changelog notes.

Sunset Header
A response header  stating the date an old API version will stop responding entirely, giving clients a hard deadline they can parse and alert their own on call against.

Supergraph
The single composed GraphQL schema a federation gateway presents to clients, assembled from every subgraph's partial schema, so a client queries it as if it were one monolithic service.

T.

Token Bucket
A rate limiting algorithm that gives each client a bucket of N tokens, refilled continuously at N per second. Each request spends one token; an empty bucket returns with. Burst friendly by construction, because a client that was idle has accumulated tokens ready to spend all at once.

Translation Layer
The adapter logic in a versioned API where old version handlers convert inbound old shaped payloads into the canonical data model, and convert canonical records back out into the old shape on the way out, so both versions share one store instead of the data forking.

Typed Codegen
Generating compile time types from a machine readable API contract, an OpenAPI spec for REST, a file for gRPC, so a client's calls are checked against the real shape of the API at build time instead of discovered wrong at runtime.

U.

URL Prefix Versioning
Expressing an API's version boundary in the path itself. Every request is unambiguous without special headers, and it's the most widely used and easiest to route versioning strategy, at the cost of putting a representation detail in a URL that's supposed to identify a resource.

V.

Version Header
Expressing an API's version boundary in a custom request header  instead of the URL. Keeps URLs stable, at the cost of requiring every client to set the header and every proxy to inspect it in order to route traffic.

W.

Webhook Signature Verification
Checking a shared secret signature (e.g. ) on an inbound webhook POST to confirm it actually came from the registered sender before trusting its payload, necessary because a webhook reverses the normal client/server relationship and the receiver has no other way to authenticate the caller.

WebSocket Upgrade
The HTTP handshake  that promotes a connection from request/response into a persistent, full duplex, framed channel where either side can send at any time, needed when a client also has to send frequent messages back, not just receive them.
