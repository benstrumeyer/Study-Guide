# API Design Beyond REST — GraphQL, gRPC & tRPC — Dictionary

Every term used across the ten-rung ladder, defined once in plain English so you can read any lesson without stopping to look things up.

---

- **@deprecated directive**: A GraphQL SDL annotation that marks a field or enum value as discouraged without removing it. Clients continue to work; tooling surfaces a warning so teams can migrate before the field is eventually deleted.

- **Allow-list (query)**: A server-side registry of pre-approved GraphQL query strings (usually identified by a hash) that the server will execute. Any query not on the list is rejected, eliminating ad-hoc query-based DoS attacks at the cost of limiting spontaneous client exploration.

- **API contract**: The explicit agreement between a server and its clients about what operations are available, what inputs they accept, and what outputs they return. A stable contract lets client and server teams work independently; a broken contract breaks clients.

- **Argument**: A named value passed to a GraphQL field to parameterize its resolution — for example, `user(id: "42")`. Arguments are declared in the schema and validated before execution begins.

- **At-least-once delivery**: A messaging or API guarantee that an operation will be attempted until it succeeds, which means it may execute more than once. Safe only when the operation is idempotent or protected by a deduplication window.

- **Backpressure**: A flow-control signal from a consumer to a producer saying "slow down, I can't keep up." In gRPC streaming, HTTP/2's built-in flow-control window provides backpressure without application code needing to manage it explicitly.

- **Backward compatibility**: A schema or message change that older clients can still read correctly without modification. In protobuf this means never changing a field's tag number and never removing a field that old code depends on.

- **Batching**: Collecting multiple individual requests that arrive within the same event-loop tick and sending them to the data source as a single bulk request. DataLoader is the canonical batching implementation for GraphQL resolvers.

- **Bidirectional streaming**: A gRPC call type where both client and server send independent streams of messages over the same connection simultaneously. Useful for real-time collaboration, chat, or any protocol that needs full-duplex communication.

- **Boundary**: The architectural seam between two subsystems, teams, or deployment units. Choosing a contract paradigm (REST, GraphQL, gRPC, tRPC) at a boundary is a design decision with long-term maintenance consequences.

- **Breaking change**: A modification to an API contract that causes existing clients to fail or misbehave without any change on their side. Removing a field, renaming a type, or changing a field's type are classic breaking changes.

- **Client diversity**: The range of different clients (web, mobile, third-party integrations, internal services) consuming a single API. High client diversity is a primary driver toward GraphQL because each client can select exactly the fields it needs.

- **Client-streaming**: A gRPC call type where the client sends a stream of messages and the server replies with a single response once the stream is complete. Useful for bulk uploads or aggregating a sequence of events.

- **Code generation**: Automatically producing source code (stubs, type definitions, serialization logic) from a schema artifact like a `.proto` file or GraphQL SDL. It ensures client and server code stays in sync with the schema without manual translation.

- **Compile-time error**: An error caught by the TypeScript compiler before the code runs. In tRPC, mismatches between the procedure's expected input and what the caller passes surface as compile-time errors rather than runtime failures.

- **Connect protocol**: An HTTP-based RPC protocol that is compatible with gRPC but works natively with standard HTTP/1.1 and HTTP/2 without a special proxy. It allows gRPC-style typed services to be called from browsers and standard HTTP clients directly.

- **Connection (pagination)**: A GraphQL pagination pattern that wraps a list of items in a `Connection` object containing edges, nodes, and `pageInfo`. It standardizes cursor-based pagination across any list field.

- **Connection lifecycle**: The sequence of states a gRPC connection moves through — establishment, active use, idle, graceful shutdown, and error teardown. Long-lived connections make lifecycle management more important than in stateless HTTP/1.1 REST.

- **Contract artifact**: A concrete, shareable representation of an API contract — a `.proto` file, a GraphQL SDL document, or a TypeScript router type. The artifact is what teams version, review, and distribute.

- **Context (resolver)**: An object injected into every resolver in a GraphQL execution that carries per-request, shared state — authenticated user identity, database connections, DataLoader instances. It avoids threading that state through function arguments.

- **Cost analysis**: Assigning a numeric cost to each field or type in a GraphQL schema and summing the cost of an incoming query before execution. Queries that exceed a threshold are rejected, limiting expensive database joins triggered by a single query.

- **Cursor**: An opaque string that encodes a position in a result set for cursor-based pagination. The client passes it back on the next request to receive the next page; the server interprets it (often as an encoded primary key or timestamp).

- **Custom scalar**: A GraphQL scalar beyond the built-in five (String, Int, Float, Boolean, ID) that encodes a specific domain value — Date, URL, JSON, UUID. Custom scalars require serialization and validation logic on the server.

- **DataLoader**: A utility (popularized by Facebook's reference implementation) that batches and caches data-fetching calls within a single request tick. It is the standard solution to the N+1 problem in GraphQL servers.

- **Decision criteria**: The factors — team structure, client diversity, performance requirements, type-safety needs — used to select a contract paradigm for a given architectural boundary.

- **Deduplication window**: A server-side time window (or persistent store) during which a previously seen idempotency key causes the server to return the cached result instead of re-executing the operation. Prevents duplicate effects from retried requests.

- **Default values**: Values a protobuf decoder uses when a field is absent from the wire format — zero for numbers, empty string for strings, false for bools. Because zero is indistinguishable from "not set," optional fields in proto3 require explicit `optional` or wrapper types to detect absence.

- **Depth limiting**: A GraphQL security mitigation that rejects queries whose field nesting exceeds a configured maximum depth. It stops trivially recursive queries (e.g., `friends { friends { friends { … } } }`) from exhausting server resources.

- **Deprecation window**: A defined period during which a deprecated API field, procedure, or service remains available. Teams use the window to migrate clients before the item is actually removed.

- **DoS surface**: The set of inputs or behaviors an attacker can exploit to exhaust server resources and cause a denial-of-service. GraphQL's flexible query language creates a larger DoS surface than REST because a single request can trigger arbitrary computation depth and breadth.

- **Edge**: In the GraphQL Connection pagination pattern, an `Edge` object wraps a single `Node` and carries the cursor for that position plus any relationship-specific metadata (e.g., a `joinedAt` date on a `FriendEdge`).

- **End-to-end type safety**: A guarantee that the TypeScript types describing API inputs and outputs are shared between server and client, so a change on the server surface produces a compile error on the client without any code-generation step.

- **Enum**: A GraphQL or protobuf type whose value must be one of a fixed, named set of options. Enums are serialized as strings in GraphQL and as integers in protobuf.

- **Errors array**: The top-level `"errors"` key in a GraphQL response that lists field-level errors. Its presence does not mean the entire request failed — partial data may still be present under `"data"`.

- **Exactly-once effect**: The strongest delivery guarantee: an operation's side effect happens precisely once regardless of retries or network failures. True exactly-once is very hard to guarantee end-to-end; idempotency keys combined with a deduplication window approximate it.

- **Execution (GraphQL)**: The engine phase that walks the resolver tree depth-first, calling each resolver with its parent value, arguments, and context, and assembling the results into the response shape.

- **Fan-out**: A pattern where a single top-level resolver triggers many downstream data fetches — one per item in a list — multiplying database or service calls. Fan-out is the root cause of the N+1 problem.

- **Federation**: A GraphQL architectural pattern where multiple independently deployed subgraph services each own a slice of the overall schema, and a gateway composes them into a unified supergraph that clients query as a single endpoint.

- **Field (GraphQL)**: The atomic unit of a GraphQL schema and query. Every field has a name and a return type; every field in a query is resolved by a corresponding resolver function.

- **Field error**: An error attached to a specific field path in a GraphQL response. Unlike HTTP 4xx/5xx errors, a field error leaves sibling fields intact in the response, enabling partial success.

- **Field number (tag)**: The integer identifier assigned to each field in a protobuf message definition. The tag, not the field name, is encoded on the wire, so renaming a field is safe but changing or reusing a tag is a breaking change.

- **Forward compatibility**: The ability of newer code to read messages or schemas written by older producers without crashing. In protobuf, unknown fields from newer messages are preserved and ignored rather than rejected.

- **Gateway**: In a federated GraphQL architecture, the component that receives client queries, plans how to split and route sub-queries to the appropriate subgraphs, and merges their responses into a single reply.

- **GraphQL**: A query language for APIs and a runtime for executing those queries, developed by Facebook and open-sourced in 2015. It lets clients describe exactly the data shape they need in a single request to a single endpoint.

- **GraphQL endpoint**: A single HTTP URL (conventionally `/graphql`) that accepts all GraphQL operations — queries, mutations, and subscriptions — unlike REST, which distributes operations across many URLs.

- **gRPC**: A high-performance, open-source RPC framework from Google that uses Protocol Buffers for serialization and HTTP/2 for transport. It generates client and server code from `.proto` definitions and supports four call types: unary, server-streaming, client-streaming, and bidirectional streaming.

- **gRPC-Web**: A JavaScript client library and proxy-layer specification that adapts gRPC over HTTP/2 to work in browsers, which cannot use raw HTTP/2 framing. It requires a server-side proxy (such as Envoy) to translate between gRPC-Web and native gRPC.

- **HTTP/2**: The second major version of HTTP, which supports multiplexed streams over a single TCP connection, header compression, and server push. gRPC depends on HTTP/2 for its streaming capabilities and connection efficiency.

- **Heterogeneous architecture**: A system composed of services that use different contract paradigms (some REST, some gRPC, some GraphQL) rather than a single uniform style across all boundaries.

- **Idempotency key**: A unique client-generated token (typically a UUID) attached to a mutating request so the server can detect and safely deduplicate retries. The same key on a repeated request returns the original result without re-executing the side effect.

- **Input type**: A special GraphQL object type used exclusively as an argument — it cannot appear in output positions. Input types let you pass structured objects (e.g., a `CreateUserInput`) rather than many flat arguments.

- **Interface (GraphQL)**: An abstract GraphQL type that defines a set of fields any implementing object type must include. Clients can query interface fields without knowing the concrete type, then use inline fragments for type-specific fields.

- **Introspection**: A built-in GraphQL mechanism that lets clients query the schema itself — listing types, fields, and their descriptions. Introspection powers tools like GraphiQL and code generators, but is often disabled in production to reduce the DoS and reconnaissance surface.

- **Keyset pagination**: A pagination strategy that uses a stable, indexed column value (often a primary key or timestamp) as the cursor position rather than a numeric offset. It remains performant and correct even as rows are inserted or deleted between pages.

- **Latency budget**: The maximum acceptable end-to-end response time allocated across all the network calls and processing steps a request requires. Under-fetching wastes the budget on extra round-trips; over-fetching wastes it on transferring unused data.

- **List type**: A GraphQL type modifier wrapping another type in square brackets — `[User]` — indicating the field returns an ordered collection of that type. Nullability of the list and of items inside it are independent concerns.

- **Message (protobuf)**: The fundamental data structure in Protocol Buffers, equivalent to a struct or class. Messages contain typed fields identified by tag numbers and are serialized to a compact binary format on the wire.

- **Monorepo**: A version-control repository that contains multiple related projects — for example, a Next.js frontend and its Express backend — in a single codebase. tRPC's shared-build requirement is most natural in a monorepo because client and server share the same TypeScript project.

- **Multiplexing**: HTTP/2's ability to send and receive multiple independent request/response streams concurrently over a single TCP connection. It eliminates the head-of-line blocking that limited HTTP/1.1 pipelining and makes gRPC streaming practical.

- **Mutation**: A GraphQL operation that writes data — creating, updating, or deleting a resource. Mutations are syntactically similar to queries but are executed serially to avoid race conditions.

- **N+1 problem**: A performance trap where fetching a list of N items fires one initial query to get the list and then N separate queries to resolve a related field on each item. It is the most common performance bug in naive GraphQL server implementations.

- **Node**: In GraphQL Connection pagination, a `Node` is the actual domain object (a `User`, `Product`, etc.) wrapped inside an `Edge`. The term also informally refers to any object in a graph with a globally unique ID.

- **Non-breaking (additive) change**: A schema or API change that existing clients can handle without modification — adding a new optional field, adding a new enum value, or introducing a new operation. Additive changes are the safe path for evolving a contract.

- **Non-null**: A GraphQL type modifier (the `!` suffix, e.g., `String!`) that tells the schema this field will never return null. If a non-null resolver does return null, GraphQL propagates the error up to the nearest nullable ancestor, potentially nulling out larger portions of the response.

- **Normalized cache**: A client-side GraphQL cache (like Apollo's InMemoryCache) that stores each entity once, keyed by its ID, rather than duplicating it per query. Mutations that update an entity automatically refresh all queries that include that entity.

- **Null propagation**: The GraphQL behavior where a null returned from a non-null field causes the error to "bubble up" to the nearest nullable parent field, which is then set to null. Deep non-null chains can wipe out large response subtrees on a single field error.

- **Object type**: The most common GraphQL schema construct — a named type with a set of fields, each with its own type. Object types map roughly to domain entities (User, Post, Order) and form the nodes of the schema graph.

- **Over-fetching**: Receiving more data from an API than the client actually needs. In REST, a `/users/{id}` endpoint returns the full user object even if the client only needs the display name, wasting bandwidth and parse time.

- **Page token**: An opaque string encoding pagination state, common in Google-style REST APIs. The server issues the token with each page; the client passes it back to retrieve the next page. Semantically equivalent to a cursor.

- **pageInfo**: The metadata object in a GraphQL Connection that tells the client whether more pages exist (`hasNextPage`, `hasPreviousPage`) and provides the cursors for the first and last edges on the current page.

- **Parallel run**: Running the old and new implementations of an API side-by-side, comparing their outputs, before fully cutting traffic over. It validates the migration without risking production correctness.

- **Partial success**: A GraphQL response that contains both valid data under `"data"` and errors under `"errors"` simultaneously. A single request can partially succeed when some fields resolve correctly and others encounter errors.

- **Per-request cache**: A short-lived cache scoped to a single GraphQL execution — typically provided by DataLoader — that deduplicates identical data fetches within the same request without persisting data across requests.

- **Persisted query**: A GraphQL optimization where the client sends only a hash of a query instead of its full text, and the server looks up the pre-registered query by that hash. It reduces request payload size and is commonly combined with allow-listing.

- **Procedure**: In tRPC, the fundamental unit of the API — a typed function exposed by the router that accepts validated input and returns typed output. Procedures are categorized as either query procedures (read) or mutation procedures (write).

- **Protocol Buffers (protobuf)**: Google's language-neutral, platform-neutral binary serialization format. Messages are defined in `.proto` files, compiled to code by `protoc`, and serialized to a compact binary encoding that is smaller and faster to parse than JSON.

- **.proto file**: The source file in which protobuf messages, enums, and gRPC service definitions are written. It is the single source of truth for a gRPC contract; client and server code are generated from it.

- **Proxy translation**: A server-side component (such as Envoy or grpc-gateway) that converts between two wire protocols — for example, from gRPC-Web or HTTP/1.1 REST to native gRPC — so that clients without HTTP/2 support can reach gRPC services.

- **Query (GraphQL operation)**: A read-only GraphQL operation that fetches data without side effects. Queries are executed in parallel (unlike mutations) and represent the most common operation type.

- **Query complexity**: A numeric score calculated from the fields and arguments in a GraphQL query, representing the estimated computational cost before execution. Queries above a threshold are rejected to protect the server.

- **Query procedure**: A tRPC procedure that reads data and has no side effects, analogous to a GraphQL query or HTTP GET. Query procedures are safe to cache and retry.

- **Reserved field**: A protobuf mechanism that marks a field number or name as permanently off-limits for future use, preventing developers from accidentally reusing a tag that old deployed code still expects to mean something else.

- **Resolver**: A function in a GraphQL server responsible for fetching or computing the value of a single field. Every field in a GraphQL schema has a resolver, though trivial resolvers (returning a property of the parent object) are often provided automatically.

- **Resolver tree**: The hierarchical structure of all resolvers for a given query, mirroring the query's selection set. The execution engine traverses this tree, calling each resolver with the result of its parent.

- **Root type**: One of the three special GraphQL types — `Query`, `Mutation`, and `Subscription` — that serve as the entry points into the schema graph. Every operation must start from a field on a root type.

- **Round-trip**: A complete request-response cycle from client to server and back. Each extra round-trip adds at least one network latency, so minimizing round-trips is central to both under-fetching mitigation and latency budget management.

- **Router (tRPC)**: The tRPC object that groups procedures into a typed tree, analogous to an Express router. Routers can be nested to organize large APIs; the root router's TypeScript type is exported for client consumption.

- **Runtime validation**: Checking that actual values at runtime conform to expected types or constraints, as opposed to compile-time checking. tRPC uses a schema-validation library (e.g., Zod) to validate inputs at runtime even though TypeScript types provide compile-time safety.

- **Schema**: The complete definition of a GraphQL API — all types, fields, and their relationships — written in SDL and served to clients via introspection. The schema is the contract between server and clients.

- **Schema evolution**: The practice of changing a schema over time in a controlled way, ensuring old clients continue to work while new clients gain access to new capabilities. Both protobuf and GraphQL have specific rules and patterns for safe evolution.

- **Schema governance**: The process of reviewing, approving, and enforcing standards for schema changes across teams — especially important in federated GraphQL where many teams contribute subgraphs to a shared supergraph.

- **Schema stitching**: An older GraphQL approach to combining multiple schemas into one by merging type definitions and routing resolvers at the gateway layer. Federation superseded stitching for most use cases because it distributes ownership more cleanly.

- **Schema-validation library**: A TypeScript library such as Zod, Yup, or Valibot that defines runtime schemas for parsing and validating values. In tRPC, the input schema doubles as the runtime validator and the TypeScript type source.

- **SDL (Schema Definition Language)**: The human-readable text syntax for writing GraphQL schemas. SDL defines types, fields, directives, and their relationships; it is the canonical form for sharing and reviewing a GraphQL contract.

- **Selection set**: The set of fields enclosed in `{ }` in a GraphQL operation, specifying exactly which fields the client wants returned. The server's response mirrors the shape of the selection set.

- **Server-streaming**: A gRPC call type where the client sends one request and the server responds with a stream of messages. Useful for pushing large datasets, live feeds, or progress updates without the client polling.

- **Service (gRPC)**: The top-level unit of a gRPC API, defined in a `.proto` file as a collection of `rpc` methods. A service is roughly analogous to a controller in REST or a router in tRPC.

- **Shared build**: The constraint in tRPC that the server's router type must be imported directly by the client at build time. This means both must be TypeScript projects that build together — typically in a monorepo — limiting tRPC to same-team or same-org usage.

- **Single point of failure**: A component whose failure brings down the entire system. In a federated GraphQL architecture, the gateway can become a single point of failure unless it is horizontally scaled and fault-tolerant.

- **Stub**: The generated client-side object (or server-side skeleton) that provides a typed API for calling remote procedures. In gRPC, the stub handles serialization, connection management, and request dispatch so application code calls a method rather than constructing raw HTTP/2 frames.

- **Subgraph**: In GraphQL federation, an independently deployable service that owns a subset of the overall schema's types and fields. Subgraphs expose their own GraphQL endpoint and declare which entities they contribute to the supergraph.

- **Subscription**: A GraphQL operation that establishes a long-lived connection (typically over WebSocket or SSE) and pushes data to the client whenever a specific server-side event occurs. Subscriptions power real-time features like live notifications.

- **Supergraph**: The unified GraphQL schema that the federation gateway presents to clients, composed from all subgraph schemas. Clients query the supergraph without knowing which subgraph owns which fields.

- **Tag reuse**: The dangerous anti-pattern of assigning a previously used field number to a new, differently typed field in a protobuf message. Old clients will misinterpret the new field as the old one, causing silent data corruption. Reserved fields prevent accidental tag reuse.

- **Telemetry-gated cutover**: A migration strategy where traffic is moved from an old to a new API implementation only after observability metrics — error rates, latencies, correctness checks — confirm the new implementation is healthy. It reduces the risk of a big-bang cutover.

- **Tick**: A single iteration of the JavaScript event loop. DataLoader collects all `load()` calls that occur within the same tick and sends them as one batched request, exploiting the event loop's turn-based execution model.

- **tRPC**: A TypeScript-first RPC framework that uses TypeScript's type inference to share API types between server and client with no code generation, no schema files, and no runtime overhead beyond what Zod or another validator provides.

- **Type inference**: TypeScript's ability to automatically derive types from values and function signatures without explicit annotations. tRPC exploits inference on the router definition so the client's API surface type is derived automatically rather than generated from a separate schema artifact.

- **Under-fetching**: Receiving less data than needed from a single API call, forcing the client to make additional requests. A REST endpoint that returns a post but not its author forces a second call to `/users/{authorId}`, burning extra round-trips.

- **Unary call**: The simplest gRPC call type: the client sends one request message and receives one response message, mirroring the request-response model of HTTP REST. It is the correct default when streaming is unnecessary.

- **Union (GraphQL)**: A GraphQL abstract type that a field can resolve to one of several distinct object types — unlike interfaces, union members share no required fields. Clients must use inline fragments (`... on Dog { ... }`) to access type-specific fields.

- **Unknown fields**: Fields present in a received protobuf message that the decoder's schema does not recognize. Proto3 preserves unknown fields by default rather than discarding them, ensuring forward compatibility when messages from newer producers reach older consumers.

- **Variable**: A named, typed parameter declared at the top of a GraphQL operation (e.g., `query GetUser($id: ID!)`) that replaces inline literal values in the selection set. Variables enable query reuse, safe parameterization, and efficient persisted-query matching.

- **Wire format**: The binary encoding that protobuf uses when serializing a message for transmission. Fields are encoded as tag–type–value triplets; absent fields are not encoded at all, keeping payloads compact.
