# gRPC and Protocol Buffers: Typed Contracts Over HTTP/2

> **The contract lives in the wire, not the label**: Protocol Buffers identifies every field by a number stamped into the binary payload — rename everything in your .proto and the bytes stay identical.

**Tier:** Intermediate  ·  **Lesson handle:** A `.proto` file defining a small `AccountService` with a unary `GetAccount` RPC and a server-streaming `WatchBalance` RPC, two message types, all field numbers annotated, each method's call type justified, and one sentence on why gRPC beats REST at this boundary.

---

## Intuition

Picture a large distribution warehouse that receives shipping containers from a hundred different suppliers every day. Each container holds hundreds of individual items, and when a crate arrives, the warehouse staff unpack it by reading a manifest — a numbered list: slot 1 is part number, slot 2 is quantity, slot 3 is weight class, and so on. The manifest has human-readable labels printed next to each slot number, but those labels exist only for the workers filling the crate. Once the crate is sealed and shipped, the warehouse on the receiving end ignores the labels entirely. The workers look at slot number 3 and they know exactly what goes there, no matter what language the label was written in, no matter how the supplier spells "weight class" in their internal system.

Now imagine that one day the shipping supplier decides to rename "weight class" to "mass category" in their internal software. They reprint the labels on their end. Nothing else changes — the same items go into slot 3. The receiving warehouse unpacks the crate the same way it always has, drops the value into slot 3, and continues without interruption. The rename was invisible on the wire.

That is Protocol Buffers. The `.proto` file is the manifest. The field numbers are the slot numbers. The field names are the human-readable labels that live only in your source code and generated stubs — they never travel across the network. When two services communicate over gRPC, what actually moves across the wire is a compact binary encoding keyed entirely by those field numbers. If you rename a field tomorrow, re-generate the code, and re-deploy both sides, the bytes in transit are byte-for-byte identical to what they were yesterday.

This is a fundamentally different philosophy from REST with JSON. In JSON, the field name `"accountId"` is what identifies the value to the receiver — the string literally travels across the network. If the sender and receiver disagree on spelling, the field silently disappears. Protocol Buffers replaces that fragile name-based coupling with a compact integer tag, and gRPC builds a full remote-procedure-call framework on top of that wire format, running over HTTP/2 for multiplexed, low-overhead transport. Together they form the contract backbone of most large-scale internal service meshes.

---

## What's Actually Happening

### .proto File Structure — syntax, message, service, rpc

A `.proto` file is the single source of truth for a gRPC API. It is a plain-text file that declares three things: the syntax version, one or more `message` types (the data shapes), and one or more `service` blocks (the callable operations).

```proto
syntax = "proto3";

package accounts.v1;

option go_package = "github.com/example/accounts/v1;accountsv1";
```

The `syntax = "proto3"` line at the top is mandatory. Protocol Buffers has gone through multiple language versions; proto3 is the current standard and the one you should default to. The `package` declaration namespaces the generated code and helps the protobuf runtime disambiguate message types when multiple `.proto` files are compiled together. The `option` lines are language-specific hints passed through to code generators — in this case, telling the Go generator where to place the generated package.

A `message` block declares a structured data type. Think of it as a schema for a single object:

```proto
message Account {
  string account_id = 1;
  string owner_name = 2;
  double balance    = 3;
  AccountStatus status = 4;
}

enum AccountStatus {
  ACCOUNT_STATUS_UNSPECIFIED = 0;
  ACCOUNT_STATUS_ACTIVE      = 1;
  ACCOUNT_STATUS_FROZEN      = 2;
}
```

A `service` block declares a group of RPCs — the callable endpoints:

```proto
service AccountService {
  rpc GetAccount(GetAccountRequest) returns (Account);
  rpc WatchBalance(WatchBalanceRequest) returns (stream BalanceUpdate);
}
```

Each `rpc` line names the method, specifies the request message type, and specifies the response message type. The keyword `stream` before a type indicates that side of the call is a streaming channel rather than a single message. More on that shortly.

The full file is checked into version control alongside your application code, shared between teams, and used as the contract artifact — the thing you point to when you ask "what does service X accept and return?"

### Protocol Buffers Is Binary, Compact, Schema-Required

When a gRPC client calls `GetAccount`, the `GetAccountRequest` message it sends is not JSON text. It is a binary blob produced by the protobuf encoding algorithm. The encoding is dense: it uses variable-length integers, packs small integers into very few bytes, and omits fields that hold their zero/default value entirely. A message with ten fields where seven are unset takes no space for those seven fields on the wire.

The critical consequence is that **you cannot decode a protobuf payload without the schema**. If you receive a binary blob and you do not have the `.proto` file or the generated code that matches it, the blob is unreadable. There is no self-describing metadata embedded in the payload the way there is in JSON or XML. This is a deliberate trade-off: compactness and speed in exchange for the requirement that both sender and receiver always have access to compatible schema definitions.

Contrast this with JSON REST: you can paste a JSON response into a browser tab, read it, curl it, jq it, log it to Kibana, and understand its shape without any additional tooling. Protobuf gives you none of that convenience out of the box. You trade human-readability for roughly a three-to-ten times reduction in payload size (the actual ratio depends heavily on your data), and significantly faster serialization and deserialization because the binary format maps closely to in-memory representations.

### Field Numbers (Tags) Are the Wire Identity

Every field in a protobuf message has a number — called the **field number** or **tag** — after the `=` sign in the declaration. This is not an array index or a default value. It is the permanent wire identity of that field for the lifetime of the message type.

```proto
message GetAccountRequest {
  string account_id = 1;   // tag 1 owns "account_id" forever
  string currency   = 2;   // tag 2 owns "currency" forever
}
```

When protobuf encodes this message, it does not write the string `"account_id"` into the bytes. It writes a small varint that encodes tag 1 plus a wire type indicator, followed by the encoded string value. On the receiving end, the decoder sees tag 1, looks up tag 1 in its local schema, and knows to populate `account_id`. The string `"account_id"` was never on the wire.

This has a profound implication: **you must never reuse a tag number for a different field**. If tag 1 meant `account_id` in version 1.0 of your schema, and you delete that field and add a new field `external_id` and assign it tag 1 in version 2.0, an old client that sends a `GetAccountRequest` will populate tag 1 with an `account_id` string, and a new server expecting `external_id` in tag 1 will happily consume it as `external_id`. The data meaning has silently changed. This class of mistake causes production bugs that are extremely difficult to diagnose because they are invisible in logs — the serialization succeeds, the types are compatible (both are strings), but the semantic meaning is wrong.

The right move when deleting a field is to mark it `reserved`:

```proto
message GetAccountRequest {
  reserved 1;
  reserved "account_id";
  string currency = 2;
}
```

The `reserved` declarations cause the protobuf compiler to raise an error if anyone tries to reuse tag 1 or the name `account_id` in a future version of the message. This turns a silent runtime bug into a loud compile-time failure.

Tags 1–15 encode in a single byte on the wire; tags 16–2047 encode in two bytes. Fields you expect to be present on every message should use low tag numbers. Fields that are optional, rarely set, or added later can use higher tags without material cost in practice, but knowing the boundary is useful when you care deeply about payload size.

### Code Generation Produces Typed Client and Server Stubs

The `.proto` file does nothing by itself at runtime. You pass it through the `protoc` compiler (and typically a language-specific plugin, such as `protoc-gen-go` for Go or the built-in support in `grpc-tools` for Node.js) and it generates two artifacts:

1. **Message classes/structs** — language-native types with getters, setters, serialization, and deserialization built in. In Go these are structs. In Java these are builder-pattern classes. In TypeScript these are classes or interfaces depending on the plugin.

2. **Service stubs** — a client stub you instantiate and call as if it were a local object (`client.GetAccount(req)`), and a server interface you implement by providing the handler functions for each RPC. The networking is completely hidden behind these stubs.

The generation step is typically wired into your build system. Go projects often use `buf generate`; Java projects use the `protobuf-gradle-plugin`; Node.js projects can use `buf` or call `grpc_tools_node_protoc` directly. The key point is that after generation, calling a remote service looks almost identical to calling a local function. The type checker enforces the contract at compile time: if you construct a `GetAccountRequest` with the wrong field type, the build fails before anything is deployed.

This is a significant productivity and safety advantage over REST + JSON in large polyglot teams. You define the contract once in `.proto`, run generation for Go, Java, and TypeScript, and all three languages get synchronized, type-safe client code pointing at the same underlying wire format.

### gRPC Runs Over HTTP/2 — Multiplexed Streams Over One Connection

gRPC uses HTTP/2 as its transport, and this is not incidental — several of gRPC's performance characteristics come directly from HTTP/2 features.

HTTP/1.1 is fundamentally a request-response protocol with text headers. Every request opens a new connection (or reuses one from a pool, but still one request at a time per connection unless pipelining is used, which browsers largely abandoned). HTTP/2 introduced the concept of **streams** within a single TCP connection: multiple independent request-response exchanges interleaved on the same socket, each assigned a stream ID. Neither stream blocks the other; a slow response on stream 3 does not hold up a fast response on stream 5. This is **multiplexing**.

For gRPC, this means:

- A single long-lived connection between a client and server can carry hundreds of concurrent RPCs simultaneously.
- There is no per-request TCP handshake overhead. The TLS negotiation happens once when the connection is established.
- Headers are compressed using HPACK (HTTP/2's header compression scheme), so the overhead of per-call metadata is drastically lower than in HTTP/1.1.
- Streaming RPCs — server-streaming, client-streaming, bidirectional — map naturally onto HTTP/2 streams. A server-streaming response is simply one HTTP/2 stream that stays open, sending data frames until the server closes it.

One consequence of the HTTP/2 requirement is that **both the client and the server must support HTTP/2**, and the full network path between them must not strip or downgrade it. In practice this means gRPC works smoothly for internal service-to-service traffic in a cluster, where you control the load balancers and proxies. It becomes complicated at the browser layer, because browsers do not expose the HTTP/2 framing API that gRPC needs — a limitation addressed by gRPC-Web and the Connect protocol, which are the subject of rung 7.

### The Four Call Types

gRPC defines four shapes of RPC, distinguished by whether the request side, response side, or both are single messages or streams.

**Unary** is the simplest. The client sends one message; the server processes it and sends back one message. It looks and behaves like a normal function call. Use it whenever the interaction is naturally a one-shot request-response: fetch this account, create this order, authenticate this token.

```proto
rpc GetAccount(GetAccountRequest) returns (Account);
```

**Server-streaming** lets the server send a sequence of messages in response to a single client request. The client sends one message; the server reads it and begins writing zero or more response messages over the open stream before closing it. Use it when the server has a collection of results to push back, or when the response is too large to fit comfortably in one message, or when the server wants to send updates over time — "watch this account balance and notify me of changes."

```proto
rpc WatchBalance(WatchBalanceRequest) returns (stream BalanceUpdate);
```

**Client-streaming** is the reverse: the client sends a sequence of messages and the server waits for all of them before sending a single response. Use it for bulk ingestion — "here is a stream of transactions, tell me the final aggregated result when I'm done."

```proto
rpc UploadTransactions(stream Transaction) returns (UploadSummary);
```

**Bidirectional streaming** opens a full-duplex channel: both sides send streams of messages independently, interleaved however the logic requires. Neither side has to wait for the other to finish before sending. Use it for real-time collaborative scenarios, live game state synchronization, or any protocol where the client and server are genuinely talking at the same time rather than taking turns.

```proto
rpc SyncLedger(stream LedgerEvent) returns (stream LedgerEvent);
```

A crucial design decision is to **choose the call type based on the data shape and the communication pattern, not on habit**. Many teams default to unary for everything because it is most familiar and looks like a normal function call. This works, but it misses cases where streaming would eliminate polling, reduce round trips, or allow the server to push results incrementally before it has computed everything. Ask: "Is either side of this interaction a sequence rather than a single thing?" If yes, streaming deserves serious consideration.

### Why gRPC Wins Internally

For service-to-service communication inside a controlled network (a Kubernetes cluster, a private VPC, an internal microservices mesh), gRPC holds several structural advantages over REST+JSON:

**Low latency and small payloads.** Binary encoding plus header compression means each call carries less data. On high-frequency internal calls — health checks, per-request auth lookups, event fan-out — the difference compounds across millions of requests per day.

**Strict typing enforced at build time.** The generated stubs mean a type mismatch between caller and callee is a compile error, not a production incident. You cannot accidentally pass an integer to a field expecting a string and have it silently coerce or error at runtime.

**Multiplexing reduces connection overhead.** A service making ten simultaneous downstream calls can run all ten concurrently over a single HTTP/2 connection. HTTP/1.1 connection pools handle concurrency too, but with more overhead per connection and without head-of-line blocking avoidance.

**Streaming is a first-class primitive.** Bulk data transfer, real-time subscriptions, and bidirectional protocol exchanges do not require workarounds like long-polling or chunked transfer encoding. They are built into the call type system.

**Schema enforcement prevents drift.** Because both sides generate code from the same `.proto`, there is no drift between what the server expects and what the client sends — not without a build failure catching it first.

### Where gRPC Is Awkward

**Not human-readable on the wire.** You cannot open Chrome DevTools network tab, look at a gRPC request, and read the payload. Binary protobuf is opaque without tooling. Debugging requires a CLI like `grpcurl` or purpose-built proxies that decode the binary. This matters less in mature teams with good tooling, but it slows down initial debugging cycles and makes ad-hoc exploration harder.

**No native browser support.** Browsers cannot make raw HTTP/2 gRPC calls because the Fetch and XHR APIs do not expose the framing layer gRPC requires. Calling a gRPC backend from a browser requires either gRPC-Web (a modified protocol with a translation proxy) or the Connect protocol (a newer approach that works over standard HTTP/1.1 and HTTP/2 with a compatibility layer). Both solutions work, but they add infrastructure complexity. If your primary consumers are browsers, REST or GraphQL is usually simpler. This limitation is the main topic of rung 7.

**Requires HTTP/2 end to end.** Load balancers, proxies, API gateways, and any middleware in the call path must understand HTTP/2. Some older infrastructure components still downgrade to HTTP/1.1 or terminate HTTP/2 at the edge, breaking gRPC. This is not a deal-breaker for modern cloud deployments, but it is a real operational concern when working with legacy infrastructure.

**Operational tooling is thinner than REST.** The REST ecosystem for logging, monitoring, replay, and testing is enormous and decades deep. gRPC tooling has caught up significantly, but it is still less ubiquitous. Teams new to gRPC often underestimate the investment in building good observability around binary-encoded traffic.

### Contrast With JSON/REST on the Wire

Consider what happens when a REST client fetches an account:

```
GET /accounts/acct-123 HTTP/1.1
Host: api.example.com
Accept: application/json
```

The server responds with something like:

```json
{
  "accountId": "acct-123",
  "ownerName": "Alice",
  "balance": 1042.75,
  "status": "ACTIVE"
}
```

Every field name travels across the wire as a UTF-8 string. The response is self-describing — a recipient with no prior knowledge of the schema can identify every field by name. HTTP/1.1 caches this response by URL. A curl command produces something readable in a terminal.

Now consider the equivalent gRPC call. The client sends roughly 12 bytes: a tag-1 varint plus the encoded string `acct-123`. The server responds with roughly 30-40 bytes of binary encoding the same four fields, using tag numbers 1-4 rather than string keys. Nothing is human-readable without the `.proto`. HTTP caching at the URL level does not apply (gRPC uses POST over HTTP/2 for all calls). But the payload is smaller, the serialization is faster, the type contract is enforced at build time, and the transport supports multiplexing a hundred of these calls over one connection simultaneously.

Neither is strictly better. They optimize for different constraints. REST+JSON optimizes for accessibility, cacheability, and ecosystem breadth. gRPC+Protobuf optimizes for throughput, latency, strict typing, and streaming. A well-designed system uses both where each fits.

---

## The Workflow (Copy This)

Follow these five steps every time you design a new gRPC service boundary.

**Step 1 — Name the service and its RPCs.**
Start with behavior, not data. Write down what callers need to do: "get a single account," "watch balance changes," "upload a batch of transactions." Each action becomes an RPC name. Group related RPCs into one `service` block. If the RPCs span very different domains, consider separate services.

**Step 2 — Define message types with explicit tags.**
For each RPC, identify the request shape and the response shape. Create a `message` type for each. Assign tag numbers starting at 1 for the fields you expect to be most commonly populated. Assign tags sequentially and document them. Do not skip numbers casually — future maintainers will wonder if a gap is intentional or a mistake.

**Step 3 — Pick a call type per RPC by data shape.**
For each RPC, ask: "Is the request a single thing or a sequence? Is the response a single thing or a sequence over time?" Use the answers to select unary, server-streaming, client-streaming, or bidirectional. Default to unary only after confirming streaming is not a better fit.

**Step 4 — Note the generated-stub workflow.**
Identify how code generation plugs into your build system. For a Go project, this is typically `buf generate` with a `buf.gen.yaml` config. For Node.js, it is a `grpc_tools_node_protoc` invocation or a buf configuration. Document the generation command in your repo's README so that any developer can regenerate stubs after a `.proto` change.

**Step 5 — Justify gRPC vs REST for the boundary.**
Write one sentence (literally one sentence) explaining why gRPC is the right choice at this boundary. Common reasons: "This is a high-frequency internal call where binary encoding and multiplexing reduce overhead substantially." "Both sides are Go services in the same cluster and strict typing catches mismatches at build time." "The response is a live stream of events, not a single payload." If you cannot write that sentence, reconsider the choice. Public-facing APIs, browser clients, and simple CRUD boundaries are often better served by REST.

---

## Produce the Artifact

The lesson handle is a `.proto` file for a small `AccountService`. Annotate every field tag with a short comment explaining its identity role, and annotate each `rpc` with its call type and justification.

```proto
// accounts/v1/accounts.proto
// Source of truth for the AccountService gRPC contract.

syntax = "proto3";

package accounts.v1;

// Language-specific generation options — adjust per target language.
option go_package = "github.com/example/accounts/gen/accounts/v1;accountsv1";

// ─── Messages ────────────────────────────────────────────────────────────────

// GetAccountRequest carries the identity of the account to fetch.
message GetAccountRequest {
  // tag 1: primary lookup key. Tag 1 encodes in one byte — use low tags
  // for fields that are almost always present.
  string account_id = 1;

  // tag 2: optional currency code for balance display (e.g. "USD").
  // Empty string means "return the account's native currency."
  string currency = 2;
}

// Account is the full account record returned by GetAccount.
message Account {
  string account_id  = 1;  // tag 1: permanent wire identity for account_id
  string owner_name  = 2;  // tag 2: permanent wire identity for owner_name
  double balance     = 3;  // tag 3: permanent wire identity for balance
  AccountStatus status = 4; // tag 4: permanent wire identity for status
}

// AccountStatus enumerates the lifecycle states of an account.
// Always define an _UNSPECIFIED variant at tag 0 — proto3 zero value.
enum AccountStatus {
  ACCOUNT_STATUS_UNSPECIFIED = 0;
  ACCOUNT_STATUS_ACTIVE      = 1;
  ACCOUNT_STATUS_FROZEN      = 2;
  ACCOUNT_STATUS_CLOSED      = 3;
}

// WatchBalanceRequest identifies which account to watch.
message WatchBalanceRequest {
  string account_id = 1;  // tag 1: same role as in GetAccountRequest
}

// BalanceUpdate is one event pushed by the server-streaming WatchBalance RPC.
message BalanceUpdate {
  string account_id     = 1;  // tag 1: which account changed
  double new_balance    = 2;  // tag 2: the balance after the change
  string change_reason  = 3;  // tag 3: human-readable reason (e.g. "DEPOSIT")
  // tag 4 reserved for a future timestamp field — do not reuse
  reserved 4;
  reserved "occurred_at";
}

// ─── Service ─────────────────────────────────────────────────────────────────

service AccountService {

  // CALL TYPE: Unary — one request, one response.
  // WHY: Fetching a single account record is a one-shot lookup.
  //      The result is a bounded, complete record; no streaming needed.
  // WHY gRPC over REST: Both callers are internal Go services.
  //      Binary encoding and build-time type safety outweigh REST's
  //      cacheability advantage here — accounts are user-specific and
  //      not meaningfully cacheable at the HTTP layer anyway.
  rpc GetAccount(GetAccountRequest) returns (Account);

  // CALL TYPE: Server-streaming — one request, stream of responses.
  // WHY: The server pushes balance change events as they occur.
  //      The number of events is unbounded and the timing is unpredictable;
  //      polling via unary would add latency and unnecessary load.
  //      Server-streaming keeps the connection open and delivers each
  //      BalanceUpdate the moment it is available.
  rpc WatchBalance(WatchBalanceRequest) returns (stream BalanceUpdate);
}
```

Checklist before you commit this file:

- [ ] `syntax = "proto3"` present and first non-comment line.
- [ ] `package` declaration matches your directory structure.
- [ ] Every message field has an explicit, sequential tag starting at 1.
- [ ] Low-tag numbers (1–15) assigned to fields present in most calls.
- [ ] Every enum has an `_UNSPECIFIED = 0` variant.
- [ ] Each `rpc` has a comment stating call type and justification.
- [ ] Any deleted or reserved fields are covered by `reserved` declarations.
- [ ] Generation command documented (in README or `buf.gen.yaml`).

---

## Pitfalls

**Pitfall 1: Thinking field names matter on the wire.**
The tell: A developer renames `owner_name` to `full_name` in the `.proto`, regenerates, and deploys only the server. Old clients that were compiled with `owner_name` continue to receive data correctly without redeployment. The developer assumes names are the contract and is surprised this works — or worse, assumes the rename broke something and rolls back unnecessarily.
Fix: Internalize that the tag number is the contract. Names are for human readability only. You can rename a field freely as long as you never change its tag. Document this in your team's protobuf style guide so it is not surprising.

**Pitfall 2: Starting tags carelessly and not reserving deleted fields.**
The tell: A message has fields 1, 2, 3. Field 2 is deleted during a cleanup. Six months later, a new field is added and assigned tag 2 because it "was open." Old clients or servers that still have the old schema interpret the new field's data as the deleted field's data. The bug surfaces as subtly wrong values with no serialization error.
Fix: Always `reserved` deleted tag numbers and field names. Treat tag numbers as permanently allocated slots. A small audit tool or a linter (buf has one) can enforce this automatically.

**Pitfall 3: Assuming gRPC is just "fast JSON."**
The tell: A team migrates from REST+JSON to gRPC expecting a drop-in replacement with better performance, but they are surprised by binary payloads in logs, the inability to test with curl, the requirement to install grpcurl and a proto-aware proxy, and the compile step needed after any contract change.
Fix: Treat gRPC as a different paradigm, not a performance dial on REST. Budget time for tooling setup (grpcurl, reflection, buf), update logging infrastructure to handle binary, and train the team on reading generated stubs rather than raw HTTP.

**Pitfall 4: Defaulting every RPC to unary when streaming fits.**
The tell: A service has an RPC `ListRecentTransactions` that returns potentially thousands of items. It returns a single `ListTransactionsResponse` message containing a repeated field `transactions` holding all items. Large responses are common, memory spikes during serialization, and the client cannot act on any result until the entire list arrives.
Fix: When the response is a collection of independent items, consider server-streaming: return each `Transaction` as it is ready. The client can process items incrementally, the server can begin flushing before it has computed the full result, and large responses do not require a single giant allocation.

**Pitfall 5: Expecting to read payloads in a browser network tab.**
The tell: A developer opens Chrome DevTools while testing a gRPC endpoint and sees binary garbage in the network inspector. They conclude something is wrong with the encoding.
Fix: Binary is correct behavior. Use `grpcurl` from the command line for quick human-readable inspection (it decodes protobuf using server reflection or a provided proto file). For browser-originated calls, remember that native gRPC is not supported in browsers — you need gRPC-Web or the Connect protocol (rung 7 covers both).

**Pitfall 6: Forgetting that gRPC needs HTTP/2 end to end.**
The tell: A gRPC service works perfectly in local development but fails silently in staging. Investigation reveals that the staging load balancer is configured for HTTP/1.1 only, or that an nginx proxy is downgrading connections.
Fix: Before adopting gRPC, audit every component in the call path — client, load balancer, service mesh sidecar, target server — for HTTP/2 support. In Kubernetes, this often means switching from a Layer 4 load balancer to a Layer 7 one with explicit HTTP/2 configuration, or using a service mesh like Envoy that handles gRPC natively.

---

## Terms Used

- **Protocol Buffers (protobuf):** Google's binary serialization format. Data is encoded using field numbers as keys rather than field names, producing compact binary payloads that are faster to serialize and smaller on the wire than JSON, but require a schema to decode.

- **.proto file:** The schema definition file for Protocol Buffers. Contains `syntax`, `package`, `message`, `service`, `rpc`, and `enum` declarations. Serves as the contract artifact for a gRPC API.

- **Message (protobuf):** A structured data type declared in a `.proto` file, analogous to a struct or class. Each field has a name, a type, and a field number (tag).

- **Service (gRPC):** A named group of RPCs declared in a `.proto` file. Maps to a generated server interface (to implement) and a generated client stub (to call).

- **rpc method:** A single callable operation within a gRPC `service`. Specifies a name, a request message type, and a response message type. Optionally marked `stream` on either side.

- **Field number (tag):** The integer assigned to each field in a protobuf `message` with `= N`. This number — not the field name — is what appears in the binary encoding. It is the permanent wire identity of the field and must never be reused for a different semantic meaning.

- **Wire format:** The binary representation of a protobuf message as it travels over the network. Consists of varint-encoded (tag, wire-type) pairs followed by field values. Not human-readable without schema.

- **Code generation:** The process of running `protoc` (plus language plugins) against a `.proto` file to produce language-native message types and service stubs. Generated code is typically committed to the repo or regenerated as part of the build.

- **Stub:** The generated client-side object that exposes RPC methods as local function calls, handling all serialization, networking, and deserialization transparently. Also used for the server-side generated interface that application code implements.

- **HTTP/2:** The second major version of the HTTP protocol. Introduces multiplexed streams over a single TCP connection, binary framing, and header compression (HPACK). gRPC uses HTTP/2 as its transport layer.

- **Multiplexing:** The ability to run multiple independent request-response exchanges concurrently over a single connection, each on its own stream, without one blocking the others.

- **Unary call:** A gRPC call where the client sends one request message and receives one response message. The simplest call type; analogous to a normal function call.

- **Server-streaming:** A gRPC call type where the client sends one request message and the server responds with a stream of zero or more messages before closing the stream.

- **Client-streaming:** A gRPC call type where the client sends a stream of messages and the server responds with a single message after the client closes its stream.

- **Bidirectional streaming:** A gRPC call type where both the client and server independently send streams of messages over the same open connection, with neither side waiting for the other to finish.

---

## Going Deeper

**Read:**
- The official Protocol Buffers Language Guide (proto3) at protobuf.dev covers syntax, field types, reserved declarations, and the encoding format in authoritative detail. Verify the current URL against protobuf.dev since documentation paths evolve.
- The gRPC documentation at grpc.io covers the call types, error codes, metadata, and deadlines with concrete examples in multiple languages. The "Core concepts" section is the right starting point.
- The `buf` tool documentation (buf.build) covers a modern, opinionated workflow for managing `.proto` files, running linters, enforcing breaking-change detection, and generating code — a significant improvement over raw `protoc` invocations for team use.

**Practice:**
- Write the full `.proto` from the artifact section by hand, then run `protoc` (or `buf generate`) against it for your language. Examine the generated files: find where the tag numbers appear, notice how the message types map to language-native structs or classes.
- Use `grpcurl` with server reflection enabled to call your `GetAccount` RPC from the command line and inspect the decoded response. Then look at the raw bytes with a hex viewer to see the varint encoding.
- Add a field to `Account`, assign it tag 5, re-generate, and confirm the old client (compiled before your change) still works correctly — it simply ignores the unknown field. Then try reusing tag 3 for a new field and observe the semantic corruption.
- Implement `WatchBalance` as a server-streaming handler: push three synthetic `BalanceUpdate` events with a short sleep between them and observe the client receiving each one incrementally rather than waiting for all three.

**Bridge to Rung 7:**
This lesson established the core contract — `.proto`, tags, call types, HTTP/2. Rung 7 picks up three threads that this lesson deliberately deferred. First: browsers cannot make native gRPC calls, and the solutions (gRPC-Web, the Connect protocol) each involve trade-offs in proxy infrastructure and protocol compatibility that need their own treatment. Second: the four streaming modes have design subtleties — backpressure, half-close semantics, error propagation mid-stream — that become important the moment you move past unary. Third: the tag-number rules you saw here are the foundation of safe schema evolution, but there is more to it — unknown fields, default values, reserved ranges, and the distinction between backward and forward compatibility require a full dedicated discussion. All three threads are the subject of rung 7.
