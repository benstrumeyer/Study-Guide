# API Design Beyond REST — GraphQL, gRPC & tRPC

REST returns a fixed representation from a fixed URL. That's a strength (cacheable, predictable, universally tooled) and a weakness: a mobile screen that needs three fields downloads the whole object (**over-fetching**), and a dashboard that needs five resources makes five round-trips (**under-fetching**). Neither failure is REST being "bad" — they're the direct cost of REST's design choice: fixed, server-shaped representations. GraphQL, gRPC, and tRPC are not REST replacements or competing frameworks; they are three different answers to the same underlying question — **how do a client and a server agree on shapes and operations?** — each built to cure a specific failure mode:

- **GraphQL** — the client describes exactly the data it wants from a typed graph; the response mirrors the query. Cures over/under-fetching for diverse clients.
- **gRPC** — strict typed service contracts, binary encoding, over HTTP/2. Built for fast, typed machine-to-machine calls inside a trust boundary.
- **tRPC** — no schema artifact at all; the server's TypeScript types *are* the contract, inferred by the client through a shared build. Built for full-stack TypeScript products.

By the end of Level 10 you will be able to: name which failure mode you're actually facing before reaching for a technology; read and author operations, schemas, and resolvers in GraphQL and diagnose/fix its signature performance bug (N+1); design and evolve a gRPC service without corrupting the wire; know exactly where tRPC's power ends; carry versioning, pagination, and idempotency reasoning across all three paradigms instead of relearning it each time; and make the senior-architect call of which paradigm belongs at which boundary of a real system, including how to migrate a boundary without breaking a single client.

**How to use this lesson:** it's a full ten-level course in one file — work top to bottom, the paradigms build on each other (GraphQL first, then gRPC, then tRPC, then the cross-cutting synthesis). Use voice Q&A to dig into any concept before moving on; the "Prove it" line at the end of each level is a good target for a spoken explanation-back.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Diagnose over-fetching vs. under-fetching and name the paradigm built for each |
| 2 | Beginner | Read/write GraphQL queries, mutations, subscriptions; predict response shape |
| 3 | Novice | Author a GraphQL schema in SDL; make deliberate nullability decisions |
| 4 | Novice | Understand resolvers; diagnose and fix the N+1 problem with batching |
| 5 | Intermediate | Handle GraphQL's operational costs: lost HTTP caching, partial-success errors, DoS surface |
| 6 | Intermediate | Define gRPC services in `.proto`; understand field-tag wire identity and the four call types |
| 7 | Advanced | Bridge gRPC to browsers; design streaming; evolve protobuf schemas safely |
| 8 | Advanced | Understand tRPC's type-inference contract and its hard shared-build constraint |
| 9 | Expert | Port versioning, pagination, and idempotency reasoning across all three paradigms |
| 10 | Master | Assign the right paradigm per architectural boundary; stage a safe contract migration |

---

## Level 1 — Why REST Isn't Always the Answer

**Capability:** Diagnose over-fetching vs. under-fetching and name the paradigm built for each.

**Concept cluster:** API contract · over-fetching · under-fetching · round-trip · contract paradigm · client diversity · latency budget

**Teaching:**

An **API contract** is the standing agreement between caller and callee about what operations exist and what shapes of data flow in and out. Both sides are written against it; violate it and something breaks. REST's contract is *server-shaped*: `GET /users/42` returns whatever fields the server author decided belong on a user, and every client — mobile, web, admin dashboard — gets the identical shape. That's fine when there's one client with stable needs. It hurts when two conditions compound: **client diversity** (many different clients needing different subsets of the same data) and a tight **latency budget** (every extra round-trip or unused byte has a visible cost, especially on mobile networks).

**Over-fetching** is receiving more data than you need — the mobile profile screen needing three fields gets the full user object (avatar, bio, email, phone, subscription tier, privacy settings...) and discards the rest. This wastes bandwidth, parse time, and creates accidental coupling when unused fields quietly get used. **Under-fetching** is the mirror problem: one response doesn't contain enough to render a view, so the client chains additional **round-trips** — `GET /feed` returns post IDs, then N calls for each post's content, then more calls for each author. Round-trips compound seriously because each is a full network traversal that (when dependent) can't start until the previous one returns.

These are not bugs — they are the built-in tradeoff of fixed, server-defined representations trading client flexibility for simplicity. The three alternatives are answers built for specific pressure points, not universal replacements:

- **GraphQL**: client-driven queries against a single typed graph — cures both failure modes directly by letting the client name exactly the shape it wants.
- **gRPC**: typed, binary, compiled service contracts over HTTP/2 — built for internal service-to-service speed and strict typing, not client flexibility.
- **tRPC**: no separate schema at all — the server's TypeScript types become the client's types via a shared build, eliminating drift for full-stack TS teams.

The senior discipline here is refusing to pick a paradigm by hype. Before any implementation conversation: name the failure mode you're actually experiencing (over-fetching? under-fetching? neither — REST is working fine?), then match it to the paradigm designed for it. GraphQL is not a universal REST upgrade — it adds real costs (a query-execution runtime, lost HTTP caching, a query-cost DoS surface) that aren't worth paying if your client is singular and stable. gRPC is internally-leaning — it's a poor choice for public APIs because browsers can't speak raw HTTP/2 framing. And contract paradigm is a separate question from serialization format — REST can carry protobuf, GraphQL almost always returns JSON; "paradigm" is about the agreement model, not the bytes.

**Prove it:** Take one real REST-backed screen. Document over-fetched fields and round-trip count, then write one sentence each on how GraphQL, gRPC, and tRPC would change that picture.

---

## Level 2 — The Shape of a Query Language: GraphQL Basics

**Capability:** Read/write GraphQL queries, mutations, subscriptions; predict response shape.

**Concept cluster:** GraphQL endpoint · selection set · field · argument · variable · query / mutation / subscription · schema (as contract)

**Teaching:**

GraphQL collapses REST's many URLs into **one endpoint** — conventionally `POST /graphql` — where every operation, regardless of type, is expressed inside the request body, not the URL. The single rule that explains everything else: **the response mirrors the query.** Write a **selection set** — the curly-brace block naming exactly the fields you want, nestable to any depth — and the response comes back with that identical shape: same keys, same nesting, same order. `user { name posts { title } }` in, `{"data":{"user":{"name":"...","posts":[{"title":"..."}]}}}` out. This predictability is load-bearing: it's what makes typed clients, code generators, and normalized caches possible, because a client can statically know the response shape before the request even fires.

There are exactly three **operation types**. A **query** reads, declares no side effects, and can be executed in parallel field-by-field. A **mutation** writes, executes its top-level fields serially (order matters when effects depend on each other), and — unlike a REST POST that returns only a status — lets you select fields on the result right in the same round-trip. A **subscription** opens a persistent connection (typically WebSocket) and pushes a message shaped like its selection set every time a server-side event fires; it needs separate transport setup from queries/mutations, which trips people up constantly.

A **field** is a named unit of data; scalar fields terminate a selection set, object fields require one. An **argument** parameterizes a field — `user(id: "42")` — and can appear at any nesting depth, not just the root. Inline literal arguments work for exploration, but production code should use **variables**: `$userId: ID!` declared at the operation signature, referenced with `$` in the body, with the actual value passed separately in a `"variables"` JSON object. This keeps the query document static (cacheable, injection-safe) while only the variables payload changes per call.

Underneath every operation sits the **schema** — the typed contract that declares every field, argument, and type the server exposes. Every operation is validated against it before execution even starts; ask for a nonexistent field and you get a rejection at parse time, not halfway through data-fetching. The schema is also **introspectable** — queryable by clients — which is what powers tooling like GraphiQL and code generators (and, as Level 5 covers, a security tradeoff in production).

Concretely, this cures both Level 1 failure modes in one stroke: over-fetching disappears because the server only serializes fields you selected; under-fetching disappears because one nested query traverses relationships (user → posts → commentCount) that REST would need three separate URLs to assemble.

**Prove it:** Write three GraphQL operations against an imagined blog graph — a query fetching a user with posts and comment counts, a mutation creating a post, a subscription for new comments. Annotate read/write/stream and predict the query's response JSON.

---

## Level 3 — GraphQL Schema and Type System

**Capability:** Author a GraphQL schema in SDL; make deliberate nullability decisions.

**Concept cluster:** SDL · object type · scalar / custom scalar · enum · input type · interface · union · root type (Query/Mutation/Subscription) · nullability (`!`) · list type · argument (as schema construct) · introspection

**Teaching:**

**SDL** (Schema Definition Language) is the declarative text format for a GraphQL schema — it says *what exists*, not how to fetch it. An **object type** (`type Post { id: ID! title: String! }`) names a domain entity with typed fields; these map to output — data the server sends. The schema always designates up to three **root types** — `Query`, `Mutation`, `Subscription` — as the only entry points a client traversal can start from; every other type is reachable only if some root field (or a chain from one) leads there.

**Scalars** are the graph's leaves: the five built-ins are `Int`, `Float`, `String`, `Boolean`, `ID` (opaque — never assume it's numeric or parseable, so backends can swap ID schemes freely). **Custom scalars** (`DateTime`, `URL`) communicate domain intent in the schema even though serialization logic lives in server code. **Enums** are closed sets of named values enforced at parse time — adding a value is non-breaking, removing one is breaking.

The trickiest early trap: **you cannot use an object type as a mutation argument.** Output types (what the server returns) and **input types** (what the client sends, marked with the `input` keyword) are structurally separate — input types can't have resolvers, can't cycle, can't use interfaces/unions, and typically omit server-generated fields like `id`. Every mutation argument beyond a single scalar should be a dedicated input type.

**Interfaces** name a field set that multiple object types must implement (`interface Node { id: ID! }`), enabling polymorphic queries with inline fragments for type-specific fields; the widely-adopted `Node` convention (every object gets a globally unique `id`) powers universal refetch-by-id. **Unions** are looser — "this field returns one of these types" with no shared-field requirement (`union SearchResult = User | Post | Tag`), always requiring inline fragments to access anything.

**Nullability is the single most consequential schema decision.** Fields are nullable by default; `String!` marks non-null. This is a promise with teeth: if a non-null field's resolver ever returns null, GraphQL's **null propagation** bubbles the error up to the nearest nullable ancestor, nulling that instead — potentially wiping out a large response subtree from one failed field deep in a non-null chain. Mark a field non-null only when you're confident it can never legitimately be absent (stable IDs, server-set timestamps); leave it nullable when it might genuinely be missing (a bio, an optional relation, a call to an external service that can fail). The two failure extremes are equally bad: marking everything non-null invites propagation blowups from one edge case; marking everything nullable forces every client into defensive null-checking on fields that are structurally guaranteed. **List types** add a second nullability axis — `[Post]`, `[Post!]`, `[Post]!`, `[Post!]!` — where `[Post!]!` ("always a list, never a null slot") is the common default for collections; prefer returning an empty array over a null list.

**Arguments** on schema fields let one field serve filtering, sorting, and pagination simultaneously (`posts(status: PostStatus, first: Int, after: String): [Post!]!`) — this single field replaces what REST might need several endpoints for. Arguments are part of the contract: adding an optional one is safe, making one required is breaking.

Finally: **model the domain graph, not the database.** GraphQL types should mirror how your problem domain thinks about entities (one `User` type reachable from many directions — root query, a post's author, a comment's author, a search result) rather than mirroring normalized tables or REST endpoint boundaries. And remember **introspection** is enabled by default in most servers — a deliberate, not default, decision is needed about whether to leave it on in production.

**Prove it:** Write an SDL schema for users/posts/comments/tags with at least one enum, one interface or union, one input type, and deliberate nullability everywhere — commented on three fields.

---

## Level 4 — Resolvers and the N+1 Problem

**Capability:** Diagnose and fix the N+1 problem with batching.

**Concept cluster:** resolver · resolver tree · execution (GraphQL) · context (resolver) · N+1 problem · fan-out · batching · DataLoader · per-request cache · tick

**Teaching:**

Every field in a schema — not just root fields — has a **resolver**: a function `(parent, args, context) => value` that produces that field's value. **Execution** walks the query tree depth-first, calling the resolver for each selected field; for scalar fields that just mirror a property already on the parent object, most frameworks apply a trivial default resolver automatically. The **context** argument is a per-request object (rebuilt fresh on every incoming request) carrying shared state — auth identity, DB connections, and critically, DataLoader instances.

Here's the trap: if a query asks for `users { name posts { title } }`, and `User.posts` is resolved by querying `WHERE user_id = parent.id` independently for each user in the result, then resolving N users triggers 1 query for the list plus N queries for each user's posts — **1+N**, the **N+1 problem**. Nest one more relation (posts → comments) and it compounds multiplicatively: 1 + N + N×M. This is invisible in development (3 seed rows, microsecond local DB) and catastrophic in production (5,000 users × 2ms round-trip = 10 seconds, plus connection-pool starvation under concurrent load). The **fan-out** field — the one that fires once per item in a parent list, recognizable by receiving a single parent ID and querying a backend with it — is always the culprit.

The standard cure is **batching**, popularized by the **DataLoader** pattern/library: instead of firing a query immediately, a resolver registers its key (`parent.id`) with a loader and returns a deferred Promise. All registrations that happen within the same event-loop **tick** get collected; when the tick ends, the loader's batch function fires exactly once with the full array of keys (`WHERE user_id IN (1,2,...,50)`), then distributes results back to each waiting Promise in the same order the keys were given (an ordering contract the batch function must honor). Net result for N=50: 1 (users) + 1 (batched posts) = **2 queries**, flat regardless of N.

Two correctness details matter enormously. First, **per-request cache**: a loader also deduplicates identical keys requested twice within one request (two paths in a query both needing user #42 get one fetch, not two) — this cache must be scoped to a single request; if you accidentally instantiate a loader at module/app scope instead of inside the per-request context factory, you get either stale data (request A's fetch leaking into request B) or cross-user data leakage. Second, batching is a *pattern*, not a specific library — any deferral mechanism (`setTimeout(fn,0)`, `Promise.resolve().then(fn)`) works; DataLoader just handles the scheduling, ordering, deduplication, and caching in one battle-tested package. And the pattern generalizes past databases — any resolver hitting an external service, cache, or microservice per-parent is an N+1 candidate.

**Prove it:** Write a naive resolver set for `users { name posts { title } }` exhibiting N+1, count calls for N=50 (51), rewrite `posts` with a batching loader, recount (2).

---

## Level 5 — GraphQL Operational Reality: Caching Loss, Errors, Security

**Capability:** Handle GraphQL's operational costs: lost HTTP caching, partial-success errors, DoS surface.

**Concept cluster:** normalized cache · persisted query · allow-list · partial success · errors array · field error · null propagation (production framing) · depth limiting · query complexity / cost analysis · introspection (as security concern)

**Teaching:**

GraphQL's flexibility is not free, and three operational realities need explicit handling before any service reaches production.

**HTTP caching largely disappears.** REST's caching model (CDN/ETag/304) assumes a URL is a stable resource identifier; GraphQL sends every operation as a POST to the same single URL with the query in the body, and proxies neither cache POSTs by default nor know how to key on parsed query content. Caching moves elsewhere: a **normalized cache** on the client (Apollo, urql) stores objects by identity — type+id — rather than by query shape, so a mutation updating one user automatically refreshes every active query that included that user; this helps client-side freshness but does nothing for cold starts or cross-client server load. **Persisted queries** flip the transport: the client sends a content hash instead of full query text, the server resolves it from a registry, and because the request is now identified by a stable short string it can go over `GET` — restoring CDN cacheability at the cost of a query-registration step. Persisted queries also enable an **allow-list**: reject any query hash not pre-registered, eliminating ad-hoc query attacks entirely (at the cost of blocking spontaneous exploration).

**The error model is partial success, not status codes.** GraphQL almost always returns HTTP 200 regardless of whether individual fields failed — transport success and operation success are deliberately decoupled. A response body carries `data` and/or `errors`; when a resolver throws, that field nulls out (recorded in the **errors array** as a **field error** with a path) while sibling fields keep resolving — this is **partial success**. If the failed field was non-null in the schema, **null propagation** climbs to the nearest nullable ancestor, potentially wiping a large subtree. The practical consequence: monitoring that only watches HTTP status codes is blind to GraphQL failures; client code must always inspect the `errors` array, and teams need two distinct handling paths — complete failure (`!data && errors`) versus partial success (`data && errors`, degrade gracefully for null subtrees).

**The DoS surface is genuinely new.** Because the client controls query shape and depth, three attack shapes exist that REST's fixed routes never had: **deep nesting** (a recursive `friends { friends { friends... } }` relationship traversed to absurd depth, growing resolver calls exponentially), **wide fan-out** (many fields across many types, each triggering a non-trivial resolver), and **expensive fields** (full-text search, aggregates) requested in bulk. No single mitigation covers all three — production needs a layered defense: **depth limiting** (reject queries past a configured AST nesting depth — cheap, catches nesting attacks, occasionally rejects legitimate deep queries), **query complexity / cost analysis** (assign per-field cost weights, sum them per query, reject over a budget — catches wide fan-out that depth limits miss, but requires ongoing maintenance as the schema grows), pagination caps on `first`/`limit` arguments, execution timeouts as a blunt safety net, and **disabling introspection** in production (introspection is invaluable in dev but hands an attacker a complete map of your schema — types, fields, relationships — for reconnaissance). The right position on the flexibility-vs-safety spectrum depends on audience: internal APIs can allow-list aggressively; public APIs need depth/complexity limits since you can't enumerate every valid query in advance.

**Prove it:** Write a one-page operational note for one GraphQL service: where caching now lives, how partial failure surfaces to clients, and concrete production DoS mitigations with a one-line rationale each.

---

## Level 6 — gRPC and Protocol Buffers: Typed Contracts Over HTTP/2

**Capability:** Define gRPC services in `.proto`; understand field-tag wire identity and the four call types.

**Concept cluster:** .proto file · message (protobuf) · service (gRPC) · Protocol Buffers · field number (tag) · code generation · stub · HTTP/2 · multiplexing · unary / server-streaming / client-streaming / bidirectional streaming

**Teaching:**

A **.proto file** is the single source of truth for a gRPC API: it declares `message` types (data shapes) and `service` blocks (callable RPCs), and a compiler (`protoc`, or the `buf` toolchain) generates typed **stubs** — client objects you call like local functions, and server interfaces you implement — in every target language. **Protocol Buffers** is the wire format: binary, compact (omits fields at their zero/default value entirely), and **schema-required** — a protobuf blob is unreadable without the matching schema, unlike self-describing JSON.

The single load-bearing idea: **field numbers (tags), not names, are the wire identity.** `string email = 2;` is encoded on the wire as tag 2 plus type plus value — the string `"email"` never travels across the network. This means renaming a field is completely free (old and new deployments interoperate seamlessly), but reusing a tag number for a semantically different field is catastrophic: an old reader will decode new bytes as the old meaning, silently, with no parse error. Tags 1–15 encode in one byte; use them for near-always-present fields.

**Code generation** turns the `.proto` into native message classes/structs and client/server stubs; the contract is enforced at compile time — a type mismatch is a build failure, not a production incident. This is the polyglot win: define once, generate for Go, Java, TypeScript, and all three stay synchronized against one wire format.

gRPC runs over **HTTP/2**, and this isn't incidental — **multiplexing** (many independent request/response streams interleaved over one TCP connection, no stream blocking another) is what makes gRPC's low-latency, high-concurrency story work: no per-call handshake, HPACK header compression, and streaming RPCs map naturally onto long-lived HTTP/2 streams. The requirement cuts both ways: every hop in the path (load balancers, proxies, service mesh) must support HTTP/2, or gRPC silently breaks.

Four **call types**, chosen by whether request/response is single or sequential: **unary** (one request, one response — the default, use unless you have a specific reason for streaming), **server-streaming** (one request, a stream of responses — live feeds, incremental large results, "watch this and notify me"), **client-streaming** (a stream of requests, one response — bulk uploads, aggregating telemetry), **bidirectional streaming** (both sides stream independently and interleaved — chat, collaborative editing, full-duplex protocols). Choose by data shape and communication pattern, not habit — defaulting everything to unary misses cases where streaming eliminates polling or lets the server push partial results early.

gRPC wins internally: low latency and small payloads (binary + header compression compound across millions of calls), compile-time-enforced typing (no runtime coercion surprises), multiplexing (many concurrent calls, one connection), and first-class streaming. It's awkward at the edges: payloads aren't human-readable (no browser DevTools inspection — you need `grpcurl`), and it has no native browser support (the subject of Level 7).

**Prove it:** Write a `.proto` for an `AccountService` with a unary `GetAccount` and server-streaming `WatchBalance`, two message types, explicit field numbers, each call type annotated and justified, and one sentence on why gRPC beats REST at this boundary.

---

## Level 7 — gRPC at the Edges: Browsers, Streaming, and Protobuf Evolution

**Capability:** Bridge gRPC to browsers; design streaming; evolve protobuf schemas safely.

**Concept cluster:** gRPC-Web · Connect protocol · proxy translation · HTTP/2 framing (trailers) · backpressure · connection lifecycle · schema evolution · reserved field · tag reuse · backward / forward compatibility · unknown fields · default values

**Teaching:**

**Native gRPC cannot run in browsers.** gRPC needs raw control of HTTP/2 framing — specifically **trailers**, header-like metadata sent *after* the response body carrying the final `grpc-status`. Browser JavaScript (`fetch`, `XHR`) is deliberately abstracted above this layer and cannot read HTTP/2 trailers at all, so a browser can receive bytes but can't confirm whether a gRPC call actually succeeded. "Just call gRPC from React" is a trap precisely because it looks like it should work (the types compile fine) but fails at the transport layer — Node.js gRPC libraries use networking APIs that simply don't exist in a browser bundle.

Two bridges exist. **gRPC-Web** re-encodes trailers as a distinguished byte-prefixed chunk inside the response body (something `fetch` *can* read), but the backend still speaks real gRPC — so you need a **proxy translation** layer (commonly Envoy) sitting between browser and backend, translating gRPC-Web ⇄ native gRPC transparently. **Connect** is newer: a single server implementation that natively speaks gRPC, gRPC-Web, and a plain-HTTP mode from one port, eliminating the separate proxy for browser use cases at the cost of adopting Connect's server library. Both are production-viable; choose based on existing infrastructure (already running Envoy → gRPC-Web; starting fresh → Connect is worth evaluating).

**Streaming mode selection deserves real reasoning, not defaulting.** Unary stays the default until there's a concrete reason otherwise. Server-streaming fits "single trigger, ongoing results" (live price feeds, incremental search results). Client-streaming fits "multiple inputs, one synthesized output" (chunked uploads, telemetry accumulation). Bidirectional fits only genuinely independent, interleaved flows in both directions (chat, collaborative editing) — the most common mistake is reaching for bidirectional when the client only ever sends once and reads (that's server-streaming) or when messages strictly alternate (that's repeated unary or server-streaming with a rich request).

Streaming also inherits HTTP/2's **backpressure**: flow-control windows automatically slow a producer when a consumer can't keep up, preventing unbounded server memory growth — but only if you don't buffer messages above the transport layer yourself. **Connection lifecycle** matters more for long-lived streams than short unary calls: keepalive PING frames detect dead connections, but need explicit configuration, and each active streaming client consumes server resources proportional to connection count.

The deepest advanced skill is **protobuf schema evolution** — the wire identity being tag-based, not name-based, makes evolution both remarkably flexible and remarkably unforgiving. Three inviolable rules: **never reuse a tag number** (old serialized data everywhere — Kafka, caches, databases — still has bytes at that tag; a repurposed tag causes silent semantic corruption, not an error); **never renumber a field** (equivalent to deleting-and-recreating at a new tag — old data at the old tag becomes invisible); **never change a field's type incompatibly** (most type changes aren't wire-compatible; add a new field with a new tag instead). Deleting a field requires marking its tag (and ideally name) `reserved` — this makes the compiler reject any future reuse attempt, turning a silent runtime bug into a loud compile-time failure. Reserve the name too, because protobuf's JSON encoding uses names, not just tags.

**Adding fields is safe in both directions** because of two properties: **backward compatibility** (new schema readers can read old messages — missing new fields just get **default values**, zero/empty/false) and **forward compatibility** (old schema readers can read new messages — **unknown fields** are preserved, not discarded, by proto3 decoders, rather than causing a parse failure). This means either deployment order — servers first or clients first — is safe, as long as you never touch existing tags. Treat the `.proto` as a long-lived contract under change control: every tag that ever existed should be either active or `reserved`, never silently absent, because the file's history is load-bearing information for future maintainers.

**Prove it:** Evolve a Level 6 `.proto` twice — add a field safely, remove one with `reserved` — mark every tag before/after, state the three rules followed and the breakage each prevents, and separately justify one streaming mode against a concrete use case.

---

## Level 8 — tRPC and End-to-End Type Safety

**Capability:** Understand tRPC's type-inference contract and its hard shared-build constraint.

**Concept cluster:** tRPC · router · procedure (query/mutation) · type inference · shared build · monorepo · compile-time error · runtime validation · schema-validation library · end-to-end type safety · contract artifact (absence of)

**Teaching:**

tRPC takes a stance opposite to both siblings: **there is no schema language and no code-generation step.** GraphQL's contract is SDL text; gRPC's is a `.proto` file — both language-agnostic artifacts any tool in any language can consume. tRPC's "contract" is the server's TypeScript types themselves, and the client *infers* them directly by importing the router's type through a **shared build**. Change a procedure's return type on the server, save the file, and any client call site depending on the old shape becomes a **compile-time error** immediately — no codegen run, no schema regeneration, no runtime surprise in production. The type system enforces the contract because both sides are, quite literally, looking at the same type definition.

Server-side, a **router** collects **procedures** — **query procedures** (read, semantically idempotent, mapped to GET by default) and **mutation procedures** (write, mapped to POST by default) — each defined as a plain TypeScript function. `export type AppRouter = typeof appRouter` exports only the *type*, never the implementation, to the client — this distinction matters enormously (see pitfalls below). The client instantiates a typed client parameterized by `AppRouter`, and every call site — `trpc.post.create.mutate(...)` — gets full inference with zero manual annotation.

The hard constraint deserves precise framing: **"shared build" means the client's TypeScript compiler must be able to statically resolve the import of the server's router type** — not just "both happen to be TypeScript," but a direct file-system or package dependency, typically inside a **monorepo** (Turborepo, Nx, pnpm workspaces) or a single unified project. This is a structural requirement, not a convenience: a manually copied type snapshot updated "when someone remembers" silently defeats the entire premise — you've rebuilt exactly the staleness problem tRPC was designed to eliminate. What it categorically cannot span: separate repositories with no shared package, a non-TypeScript server, a native mobile client (Swift/Kotlin), or any third-party developer who can't import your types. In those cases tRPC isn't a suboptimal choice — it's the wrong tool entirely.

A subtlety that trips up nearly everyone: **TypeScript types are erased at runtime.** A curl command hitting your server sends raw JSON bytes that the compiler never sees. This is why tRPC idiomatically pairs every input with a **runtime validation** library — Zod, Valibot, Yup — attached via `.input(z.object({...}))`. The runtime validator does the actual defensive work at the trust boundary; the TypeScript type is *derived from* the validator so both stay in sync, but removing the validator because "TypeScript already enforces it" leaves the server processing unchecked bytes from any non-TypeScript caller. This is the same principle every paradigm shares — types describe the shape the compiler expects; validation checks the bytes an attacker actually sends.

Placed against its siblings: none of the three paradigms is universally better. GraphQL and gRPC both produce a portable, language-agnostic **contract artifact** anyone can consume; tRPC produces none — its "contract" exists only inside the TypeScript type-graph, giving it unmatched ergonomics within a single-team monorepo and zero reach outside it. Transport (HTTP method, URL, status code) becomes an implementation detail hidden entirely from the developer — a significant ergonomic win for the target use case, and a real limitation for any external consumer who needs to know "what do I POST and what comes back?"

**Prove it:** Write a small tRPC router (one query, one input-validated mutation) and client call site; describe in prose exactly what breaks and where when the mutation's return type changes; state the build/language constraint and one scenario where tRPC is wrong.

---

## Level 9 — Cross-Cutting Contract Concerns: Versioning, Pagination, Idempotency

**Capability:** Port versioning, pagination, and idempotency reasoning across all three paradigms.

**Concept cluster:** breaking / non-breaking change · @deprecated directive · reserved tag (as evolution mechanism) · type-error-as-signal (tRPC) · connection / edge / node / pageInfo · cursor / keyset pagination · page token · idempotency key · deduplication window · exactly-once effect · at-least-once delivery

**Teaching:**

Three problems recur in *every* paradigm, and the expert move is solving each once and porting the reasoning, rather than relearning it per stack.

**Versioning.** The precise definition: a change is **breaking** if it forces any existing caller to modify code or deployment to keep working; everything else is **non-breaking (additive)**. The subtle trap is a *semantic* change with no name change (a `price` field silently switching from pre-tax to post-tax) — breaking, and no tooling catches it. Each paradigm enforces this differently: **GraphQL** evolves additively with no URL versioning at all — new fields/types/optional arguments are free, and removal goes through the **@deprecated directive** with a migration window before deletion (schema governance, not URL forking, is how teams keep this disciplined). **Protobuf** evolves via tag stability — new tags are free, removed tags must be marked `reserved` to block future reuse, and package-level versioning (`myservice.v2`) is reserved for genuinely disruptive rewrites, not routine changes. **tRPC** surfaces every breaking change as an immediate compile-time type error across the shared build — the strictest and least forgiving of the three, because there's no deprecation grace period possible when caller and callee ship together.

**Pagination.** The underlying algorithm is paradigm-independent: **keyset (cursor) pagination** — "give me everything after the record with stable key X" — beats offset/position pagination because it stays correct under concurrent inserts/deletes, at the cost of not supporting arbitrary page-jumping. **GraphQL** codifies this as the Relay **connection** pattern: a `Connection` wraps **edges** (each pairing a **node** — the actual record — with an opaque **cursor**), plus **pageInfo** (`hasNextPage`, `endCursor`) for navigation metadata. **gRPC** uses the equivalent **page token** — an opaque `next_page_token` string in the response, `page_token` in the next request — semantically identical to a cursor; for unbounded/live data, server-streaming replaces pagination entirely. **tRPC** ports the same cursor logic into a typed procedure, with the cursor as an explicit typed field rather than an opaque black box. The design discipline: build the cursor encoding *once* at the data layer (a stable key, a base64-JSON serialization) and express that one design in each paradigm's idiom — you're not building three pagination systems, you're wrapping one in three syntaxes.

**Idempotency** is the concern most often dropped. A client can never fully distinguish "my write failed" from "my write succeeded but the response got lost," so it retries — and a non-idempotent write executed twice duplicates its effect (double charge, double order). This is **at-least-once delivery** meeting a non-idempotent operation; transport-layer reliability (gRPC's HTTP/2 guarantees, retry policies) does *not* solve this — it only guarantees the packet was acknowledged, not that the application-level effect happened once. The fix is universal: an **idempotency key** — a client-generated UUID sent with the first attempt and every retry — that the server checks against a **deduplication window** (a bounded TTL store; unbounded storage is a real production failure mode) before executing; a repeat key within the window returns the stored result instead of re-executing. This achieves **exactly-once effect** despite at-least-once delivery. The syntax differs by paradigm (a mutation argument in GraphQL, a `string idempotency_key` field in a protobuf message, a required typed input field in tRPC) but the obligation — key generation, dedup store, bounded TTL, scoping the key to its operation type — is identical everywhere.

The master pattern across all three concerns: **transport changes the syntax, never the obligation.** A breaking change is a breaking change whether expressed in SDL, `.proto`, or TypeScript. A cursor is a cursor whether called `endCursor`, `next_page_token`, or `nextCursor`. An idempotency key is an idempotency key whether it's an HTTP header, a protobuf field, or a TypeScript input property.

**Prove it:** Pick one write operation and one paginated read; specify both across all three paradigms in a one-page, three-column spec — evolution rule, pagination shape, and a single idempotency-key design that holds regardless of transport.

---

## Level 10 — Paradigm Selection and Federated Architecture

**Capability:** Assign the right paradigm per architectural boundary; stage a safe contract migration.

**Concept cluster:** boundary · decision criteria (client diversity, latency budget, team language homogeneity, caching needs, public/internal, streaming, operational maturity) · heterogeneous architecture · federation · subgraph · supergraph · gateway · schema governance · schema stitching · parallel run · deprecation window · telemetry-gated cutover · single point of failure

**Teaching:**

The master-level reframe: the question is never "which technology should we standardize on" — it's "which paradigm fits *this specific boundary*, and what explicit criteria drove that choice?" A **boundary** is any seam where two things talk: mobile-to-backend, service-to-service, partner-to-platform. A **heterogeneous architecture** — different paradigms at different boundaries — isn't indecision; it's the correct response to a genuinely heterogeneous system, provided each choice has a written rationale rather than drifting to "we use X everywhere" from conference-talk momentum.

The **decision criteria**, scored per boundary: **client diversity** (many divergent clients pushes toward GraphQL; two internal services in the same language don't need that flexibility), **latency budget** (tight budgets want gRPC's binary framing and multiplexing; loose budgets don't care), **team language homogeneity** (gRPC's codegen shines across a controlled language set; tRPC requires TypeScript on both ends in one build — a monorepo win, a cross-team non-starter), **caching needs** (REST over cacheable GETs wins decisively for read-heavy public traffic; GraphQL and gRPC both largely lose HTTP-layer caching), **public vs. internal** (public boundaries need REST's universal accessibility; internal boundaries can mandate tighter contracts), **streaming requirements** (gRPC's four call types are first-class; GraphQL subscriptions need extra WebSocket infrastructure), and **operational maturity** (federation, schema governance, and protobuf evolution discipline all cost sustained investment — match the complexity to what the team can actually sustain, not to what's theoretically elegant).

Typical (not universal) assignments that fall out of these criteria: **GraphQL** for web/mobile-to-core-platform boundaries (high client diversity, frequent UI iteration); **gRPC** for service-to-service calls where both ends are engineering-owned and latency matters; **tRPC** for a BFF collocated with its frontend in one TypeScript monorepo; **REST** for the public partner API that arbitrary external engineering teams must be able to call without special tooling.

A heterogeneous system creates **seams between paradigms** — most commonly a **GraphQL gateway sitting in front of gRPC services**, translating client-facing flexible queries into typed internal calls (often batching via DataLoader to avoid pushing N+1 downstream). This gateway is new infrastructure with its own failure modes and needs instrumentation that distinguishes "this resolver is slow" from "the gRPC service behind it is slow."

At larger scale, GraphQL itself **federates**: independent teams each own a **subgraph** (a deployable service owning part of the type space), and a **gateway** composes them into one unified **supergraph** that clients query as if it were a single schema (an older technique, **schema stitching**, has mostly been superseded by federation's cleaner ownership model). Federation buys organizational scaling but costs real: the gateway becomes a new **single point of failure** unless redundant; **schema governance** (naming conventions, deprecation policy, review gates) becomes mandatory the moment two teams touch overlapping concepts; and partial failures need per-field distributed tracing to debug at all. Don't federate before the coordination pain is real — a monolithic schema with good code review is simpler for small teams.

Finally, the capstone skill: staging a **contract migration** so no client breaks. The cardinal sin is a hard cutover — flipping a switch on the same day you retire the old interface. The safe five-stage pattern: **(1) parallel run** — both old and new contracts live simultaneously, nobody's forced to change yet; **(2) deprecation with a communicated timeline** — mark it deprecated, set a public end-of-life date generous enough for slow movers; **(3) telemetry-gated monitoring** — watch actual traffic on the deprecated path decline, don't trust verbal assurances; **(4) active outreach** to the long tail of stragglers identified by telemetry; **(5) cutover only when telemetry says it's safe**, ideally with a grace period returning a clear "gone" error rather than deleting outright. The architect's actual deliverable is two documents: a decision memo (per-boundary paradigm assignment with named criteria) and a migration plan (the staged rollout with concrete telemetry gates) — this is what separates an architect from an engineer with an opinion about protocols.

**Prove it:** Write a one-page architecture memo assigning a paradigm to each boundary of a hypothetical company (internal services, web dashboard, mobile app, public partners) with criteria-based rationale, then sketch a staged migration plan moving one existing boundary to a new paradigm such that no client breaks.

---

## Glossary

- **@deprecated directive** — GraphQL SDL annotation marking a field/enum value discouraged without removing it; clients still work, tooling warns.
- **Allow-list (query)** — server registry of pre-approved query hashes; anything else is rejected.
- **API contract** — the standing agreement on available operations and data shapes between caller and callee.
- **Argument** — a named value parameterizing a GraphQL field, declared in the schema, validated pre-execution.
- **At-least-once delivery** — a guarantee an operation will be retried until it succeeds, meaning it may run more than once; safe only if idempotent.
- **Backpressure** — a consumer's flow-control signal to a producer to slow down; automatic in gRPC via HTTP/2 windows.
- **Backward compatibility** — a new schema version can still correctly read messages from an older version.
- **Batching** — collecting requests within one tick and sending them to the data source as one bulk call.
- **Bidirectional streaming** — gRPC call type where both sides send independent message streams simultaneously.
- **Boundary** — the architectural seam between two subsystems/teams/deployments; where a contract paradigm gets chosen.
- **Breaking change** — a contract modification that causes existing clients to fail without any change on their side.
- **Client diversity** — the range of different clients consuming one API; high diversity pushes toward GraphQL.
- **Client-streaming** — gRPC call type: client streams messages, server replies once at the end.
- **Code generation** — producing stubs/types automatically from a schema artifact (`.proto`, SDL).
- **Compile-time error** — an error the TypeScript compiler catches before runtime; how tRPC surfaces contract breaks.
- **Connect protocol** — HTTP-based RPC protocol compatible with gRPC that works natively over HTTP/1.1 and HTTP/2, browser-friendly without a separate proxy.
- **Connection (pagination)** — GraphQL pattern wrapping a list in edges + pageInfo for cursor-based pagination.
- **Connection lifecycle** — the states a gRPC connection moves through: establishment, active use, idle, shutdown, error teardown.
- **Contract artifact** — a concrete shareable representation of a contract (`.proto`, SDL, TS router type).
- **Context (resolver)** — per-request object injected into every GraphQL resolver carrying shared state (auth, DB, loaders).
- **Cost analysis** — assigning per-field cost weights and summing them per query to reject overly expensive requests.
- **Cursor** — an opaque string encoding a position in a paginated result set.
- **Custom scalar** — a GraphQL scalar beyond the built-in five, requiring custom serialize/validate logic.
- **DataLoader** — the reference batching/caching utility that solves N+1 in GraphQL servers.
- **Decision criteria** — the factors (client diversity, latency, team language, caching, public/internal, streaming, ops maturity) used to pick a paradigm per boundary.
- **Deduplication window** — the bounded time a server retains an idempotency key before treating a repeat as a new operation.
- **Default values** — what a protobuf decoder returns for absent fields (zero/empty/false); makes absence ambiguous with zero.
- **Depth limiting** — rejecting GraphQL queries whose nesting exceeds a configured max, at zero execution cost.
- **Deprecation window** — the announced period a deprecated feature stays available before removal.
- **DoS surface** — the inputs an attacker can use to exhaust server resources; GraphQL's is uniquely large due to client-controlled query shape.
- **Edge** — in a GraphQL Connection, wraps a Node plus its cursor.
- **End-to-end type safety** — server and client share one type definition, so a server change surfaces as a client compile error.
- **Enum** — a fixed named set of values; string-serialized in GraphQL, integer-serialized in protobuf.
- **Errors array** — the top-level `errors` key in a GraphQL response, listing field-level errors without necessarily failing the whole request.
- **Exactly-once effect** — the guarantee a side effect happens exactly once despite retries; approximated via idempotency keys + dedup window.
- **Execution (GraphQL)** — the engine phase walking the resolver tree depth-first and assembling results.
- **Fan-out** — a resolver pattern where one parent triggers many downstream fetches — root cause of N+1.
- **Federation** — GraphQL pattern where independently deployed subgraphs compose into one supergraph via a gateway.
- **Field (GraphQL)** — the atomic named unit of a schema/query, with a resolver behind it.
- **Field error** — an error attached to a specific field path in a GraphQL response; doesn't kill sibling fields.
- **Field number (tag)** — the integer identity of a protobuf field on the wire; permanent, must never be reused.
- **Forward compatibility** — newer messages can be safely read by older code (unknown fields preserved, not rejected).
- **Gateway** — the component in federated/heterogeneous architectures that routes, plans, and composes responses across subgraphs or paradigms.
- **GraphQL** — a query language/runtime where clients specify exact field shapes and the server returns exactly that, from one endpoint.
- **GraphQL endpoint** — the single URL (`/graphql`) receiving all GraphQL operations.
- **gRPC** — high-performance typed RPC framework using Protocol Buffers over HTTP/2, four call types, generated stubs.
- **gRPC-Web** — a browser-compatible variant of gRPC requiring a translating proxy (e.g. Envoy).
- **Heterogeneous architecture** — a system using different contract paradigms at different boundaries deliberately.
- **HTTP/2** — the transport gRPC depends on for multiplexed streams, header compression, and low per-call overhead.
- **Idempotency key** — a client-generated token letting a server dedupe retried write requests.
- **Input type** — a GraphQL type used only for arguments, never output; can't contain resolvers or cycles.
- **Interface (GraphQL)** — an abstract type defining fields any implementer must include; enables polymorphic queries.
- **Introspection** — GraphQL's built-in ability for clients to query the schema itself; a dev convenience, a prod reconnaissance risk.
- **Keyset pagination** — pagination using a stable indexed value as cursor rather than numeric offset; stable under inserts/deletes.
- **Latency budget** — the max acceptable end-to-end response time across all calls a request requires.
- **List type** — a GraphQL field wrapped in `[]`, with independent nullability for the list and its elements.
- **Message (protobuf)** — the fundamental typed data structure in Protocol Buffers.
- **Monorepo** — a single repo holding multiple related projects; the natural home for tRPC's shared-build requirement.
- **Multiplexing** — HTTP/2's ability to run many concurrent streams over one connection without blocking each other.
- **Mutation** — the GraphQL write operation type, executed sequentially, returning a selection set on the result.
- **N+1 problem** — fetching N parents then firing N additional per-parent queries; 1+N total backend calls.
- **Node** — the actual domain object wrapped inside a GraphQL Connection's Edge.
- **Non-breaking (additive) change** — a modification existing callers can ignore safely (new field, new optional arg).
- **Non-null** — the `!` suffix in SDL asserting a field will never return null; triggers upward propagation on violation.
- **Normalized cache** — a client-side GraphQL cache keyed by object identity rather than query shape.
- **Null propagation** — a null from a non-null field bubbling to the nearest nullable ancestor, which is then nulled instead.
- **Object type** — the standard GraphQL output type representing a domain entity.
- **Over-fetching** — receiving more data from an API than the client needs.
- **Page token** — gRPC's opaque continuation marker for pagination, semantically equivalent to a cursor.
- **pageInfo** — GraphQL Connection metadata (`hasNextPage`, cursors) for navigation.
- **Parallel run** — running old and new API implementations side by side before cutover.
- **Partial success** — a GraphQL response with both `data` and `errors` simultaneously.
- **Per-request cache** — a cache scoped to one GraphQL execution, deduplicating fetches within it (DataLoader's default behavior).
- **Persisted query** — sending a query hash instead of full text, enabling GET transport and CDN caching.
- **Procedure** — a tRPC router's typed callable unit: query (read) or mutation (write).
- **Protocol Buffers (protobuf)** — Google's binary, schema-required serialization format underlying gRPC.
- **.proto file** — the source-of-truth schema file for a gRPC contract.
- **Proxy translation** — a component converting between wire protocols (e.g. gRPC-Web ⇄ native gRPC).
- **Query (GraphQL operation)** — the read-only operation type, executable in parallel.
- **Query complexity** — a numeric cost score for a query, used to reject overly expensive requests.
- **Query procedure** — a tRPC read procedure, analogous to a GraphQL query.
- **Reserved field** — a protobuf declaration permanently retiring a tag/name from future reuse.
- **Resolver** — the function producing a single GraphQL field's value.
- **Resolver tree** — the hierarchy of resolver calls mirroring a query's selection set.
- **Root type** — one of `Query`/`Mutation`/`Subscription`; the only entry points into a GraphQL schema graph.
- **Round-trip** — one complete request-response cycle; the cost unit under-fetching multiplies.
- **Router (tRPC)** — the object grouping procedures into a typed, nestable API tree.
- **Runtime validation** — checking actual values against expected shape at execution time, not compile time (necessary since TS types are erased at runtime).
- **Schema** — the complete GraphQL type/field/operation definition, enforced by the server as the contract.
- **Schema evolution** — controlled schema change over time preserving compatibility for old and new callers alike.
- **Schema governance** — the cross-team process for reviewing/approving schema changes, essential in federation.
- **Schema stitching** — an older technique for merging multiple GraphQL schemas, largely superseded by federation.
- **Schema-validation library** — a TS library (Zod, Yup, Valibot) providing runtime validation that also derives compile-time types.
- **SDL (Schema Definition Language)** — the human-readable syntax for writing GraphQL schemas.
- **Selection set** — the `{ }` block naming exactly the fields a GraphQL operation wants.
- **Server-streaming** — gRPC call type: one client request, a stream of server responses.
- **Service (gRPC)** — a named group of RPCs in a `.proto` file.
- **Shared build** — tRPC's structural requirement that client and server TypeScript compile against the same router type.
- **Single point of failure** — a component whose failure takes down the whole system (e.g. an under-replicated gateway).
- **Stub** — generated client/server code providing a typed local-call interface over the network.
- **Subgraph** — an independently deployable GraphQL service owning part of a federated schema.
- **Subscription** — the GraphQL operation type opening a long-lived, server-pushed stream.
- **Supergraph** — the unified schema a federation gateway presents by composing all subgraphs.
- **Tag reuse** — the dangerous anti-pattern of assigning a retired protobuf tag to a new, different field.
- **Telemetry-gated cutover** — retiring an old API only after observability confirms negligible remaining traffic.
- **Tick** — one JavaScript event-loop turn; the window DataLoader collects batched keys within.
- **tRPC** — a TypeScript RPC framework using type inference (not schema/codegen) to share API types end-to-end.
- **Type inference** — TypeScript deriving types automatically from code without explicit annotation.
- **Under-fetching** — receiving too little data in one response, forcing additional round-trips.
- **Unary call** — the simplest gRPC call type: one request, one response.
- **Union (GraphQL)** — an abstract type resolving to one of several unrelated object types, requiring inline fragments.
- **Unknown fields** — protobuf fields present in a message but not recognized by the decoder's schema; preserved, not discarded.
- **Variable** — a named typed parameter in a GraphQL operation signature, keeping the query document static across calls.
- **Wire format** — the binary encoding protobuf uses on the network: tag–type–value triplets, absent fields unencoded.
