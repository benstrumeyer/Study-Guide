# gRPC at the Edges: Browsers, Streaming, and Protobuf Evolution

> **The tag space is a graveyard ledger**: once a slot is occupied — even after the occupant is gone — you never reuse it, or you'll dig up the wrong body.

**Tier:** Advanced  ·  **Lesson handle:** Evolve a rung-6 `.proto` twice (add a field safely, remove one with `reserved`), annotate every tag in before/after form, state in three sentences the rules followed and the breakage each prevents, then separately justify one streaming mode against a concrete use case.

---

## Intuition

Picture a very old cemetery. Each plot has a number carved into the stone at the entrance gate — plot 1, plot 2, plot 3. Over the decades, families come and go. Occasionally a plot is vacated — the headstone removed, the ground cleared. A new groundskeeper arrives. He sees an empty plot with no headstone and, wanting to tidy things up, reassigns it to an incoming family. What he doesn't know is that the old ledger — the one every neighboring funeral home and county record office has a copy of — still records plot 7 as "the Hartley family." When the Hartley relatives arrive to pay their respects, they walk to plot 7 and find strangers buried there. The records say one thing; the ground says another.

This is exactly what happens when you reuse a protobuf field tag. Every binary-encoded message in the wild — sitting in a Kafka topic, cached in Redis, stored in a database blob column, or in flight across a network — was written against the old schema. The tag number is the *only* identity protobuf uses on the wire. There are no field names in a serialized message, no labels, no breadcrumbs. Just tag numbers paired with wire types and raw bytes. If tag 7 used to carry a `string username` and you repurpose it for an `int32 account_tier`, every reader built against the old definition will silently interpret your new integer bytes as a string. No error will fire. You'll just get garbage — or worse, plausible-looking garbage that passes validation.

The lesson generalizes well beyond that single rule. gRPC, built on protobuf, is a system designed for long-lived contracts between services. Those services get deployed independently, upgraded at different times, and sometimes run side-by-side for months. The schema — the `.proto` file — has to survive all of that. And gRPC itself, powerful as it is over HTTP/2, runs straight into a wall when the "client" is a browser. Understanding where that wall is, how the industry bridges it, and how to keep your schema alive through years of change: that's what this rung is about.

---

## What's actually happening

### Why browsers can't speak native gRPC

gRPC over HTTP/2 relies on direct, low-level control of the HTTP/2 framing layer. Specifically, it needs to:

1. **Trailers** — HTTP/2 has a concept of trailer headers, sent after the response body rather than before it. gRPC uses trailers to carry the final status code and any trailing metadata after a streaming response finishes. This is not a quirk; it's load-bearing. The status `grpc-status` and `grpc-message` fields are delivered in trailers.
2. **Raw HTTP/2 frame control** — gRPC speaks directly in HTTP/2 DATA frames, managing flow control and stream multiplexing at a level that browser JavaScript has no access to.

Browsers expose HTTP via the `fetch` API and `XMLHttpRequest`. Both of these are deliberately abstracted above raw HTTP/2 framing. The browser's networking stack handles the actual TCP connection, TLS negotiation, and HTTP/2 multiplexing — but JavaScript cannot reach in and manipulate it. Crucially, **browsers do not expose HTTP/2 trailers to JavaScript at all**. The `fetch` API's `Response` object has a `headers` property, but it only surfaces response headers — not trailers. There is no standardized way for a browser script to read HTTP/2 trailer frames.

This means a browser cannot receive the `grpc-status` trailer that tells it whether the call succeeded. It can receive bytes, but it can't confirm whether those bytes represent a complete, successful gRPC response or a partially-delivered failure. The protocol simply doesn't map onto the browser's networking primitives.

The consequence: if you write a React app that tries to call your gRPC service directly using a generated gRPC stub compiled to JavaScript, it will fail at the transport layer. Not because of CORS (though that's its own problem), not because of protobuf encoding (that works fine), but because the browser cannot speak the gRPC framing protocol that your server expects.

### Bridges: gRPC-Web via a proxy, and Connect-style protocols

The industry has developed two main bridging approaches.

**gRPC-Web** is the older, more established approach. It works by reformulating the gRPC protocol so that trailers are carried inside the response body rather than in actual HTTP trailers. A gRPC-Web response encodes a special "trailer frame" as the last data chunk in the body — a distinguished byte prefix tells the client "this chunk is actually trailer data, not payload data." Because the trailer information is now just bytes in the response body, the browser's `fetch` API can read it. The generated gRPC-Web client knows how to parse this encoding.

There's a catch: your gRPC server doesn't speak gRPC-Web natively. It speaks real gRPC. So you need a **proxy** sitting between the browser and the backend server. This proxy — Envoy is the most common choice — accepts incoming gRPC-Web requests from browsers, translates them to real gRPC, forwards them to the backend, receives the real gRPC response (including actual trailers), and re-encodes the response as gRPC-Web before sending it back to the browser. The translation is transparent to both sides. The browser thinks it's getting gRPC-Web; the backend thinks it's getting gRPC.

This works well but adds an operational piece: you have a proxy to deploy, configure, and keep running. For teams already running Envoy as a service mesh or API gateway, this is low-friction. For a small team that just wants to call a gRPC service from a web frontend, it's a meaningful infrastructure cost.

```mermaid
sequenceDiagram
    participant Browser
    participant Envoy as Envoy proxy
    participant Backend as gRPC backend
    Browser->>Envoy: gRPC-Web request, trailers encoded in body
    Envoy->>Backend: native gRPC request over HTTP/2
    Backend-->>Envoy: gRPC response with real HTTP/2 trailers
    Envoy-->>Browser: gRPC-Web response, trailers re-encoded into body
```
*The browser never speaks real gRPC — Envoy translates in both directions so neither side has to change.*

**Connect** is a newer protocol (developed by the team behind Buf) that takes a different architectural stance. Instead of a translation proxy, Connect is a server-side protocol library that speaks multiple wire formats from a single server implementation. A Connect server can accept:

- Native gRPC (for service-to-service calls from other backend languages)
- gRPC-Web (for older gRPC-Web clients)
- A Connect-native HTTP protocol (which uses straightforward HTTP/1.1 or HTTP/2 with JSON or binary protobuf, making it friendly to browsers and curl alike)

The generated Connect client for the browser knows which format to use. Because the server itself understands all three, no proxy translation step is required for the web use case. The same `.proto` definitions generate server code and browser client code with a shared understanding of the wire format. This is a meaningfully cleaner developer experience for teams building full-stack products with gRPC-style type safety.

Both approaches — proxy-mediated gRPC-Web and Connect — are actively maintained and production-ready. The right choice depends on your infrastructure: if you already have Envoy, gRPC-Web via proxy is natural. If you're starting fresh and want a simpler path for browser clients, Connect is worth evaluating. The key point is that *some* bridging step is always required when a browser is involved.

### "Just call gRPC from React" is a trap — naming the boundary

This mistake happens often enough to deserve its own section. A developer adds a gRPC service to their Node.js or Go backend, generates TypeScript types from the `.proto`, and thinks: "I already have the types. I'll just import the gRPC client in my React component and call it directly."

The problem isn't the TypeScript. It isn't even the serialization. The problem is the transport. The popular gRPC libraries for Node.js (like `@grpc/grpc-js`) use Node's raw networking APIs, which can speak real gRPC over HTTP/2. But that code runs in Node, not in a browser. When webpack or Vite bundles your React app, it runs in a browser environment where those low-level networking APIs don't exist. Even if the bundler doesn't fail outright, the resulting code will fail at runtime when it tries to open a raw HTTP/2 stream.

The boundary is this: **gRPC clients that use native transport work in Node.js environments (server-side rendering, worker processes, other backend services). They do not work in browser environments without a protocol bridge.** This boundary is not obvious from looking at the type definitions, which is exactly why the trap gets sprung so often.

The correct pattern: use a gRPC-Web client library or a Connect browser client in your React code, and make sure the server side is configured to accept that protocol (either via Envoy proxy or Connect server). The `.proto` definitions are shared; the client library is environment-specific.

### Designing streaming: server-streaming, client-streaming, bidirectional

gRPC's four call types were covered structurally in rung 6. Here the focus is on *when* to choose each one and what reasoning should drive that choice.

**Unary** is the default. One request, one response. If you can model your use case as a single request-response pair, use unary. It's easier to reason about, easier to test, easier to implement retry and timeout logic around, and compatible with all gRPC bridges including the simplest ones. The temptation to reach for streaming should be resisted until there's a concrete reason.

**Server-streaming** is the right choice when the server needs to push multiple results in response to a single request, and the client will consume them as they arrive rather than waiting for all of them. The canonical examples: live price feeds where a client subscribes to a symbol and receives updates; search results returned incrementally as they're found rather than after the full scan completes; a file download split into chunks so the client can start processing early. The key qualifier is "single trigger, multiple responses." The client sends one message and then reads from an ongoing stream until it closes.

**Client-streaming** is the right choice when the client needs to send a sequence of related messages before the server can produce a meaningful response. The canonical examples: uploading a large file in chunks, where the server assembles the pieces and responds with a confirmation once the upload is complete; streaming sensor readings or telemetry data to an ingestion endpoint, where the server accumulates them and responds with a batch acknowledgment. The key qualifier is "multiple inputs, one synthesized output."

**Bidirectional streaming** is the right choice when *both* sides need to send messages independently and asynchronously, interleaved in real time. The canonical examples: a chat system where each participant sends and receives messages without waiting for turns; a collaborative editing session where keystrokes flow in both directions; an interactive command-and-control channel where the server may send commands and the client may send status updates simultaneously. The key qualifier is "independent, interleaved message flows in both directions."

The most common design mistake here is reaching for bidirectional streaming when server-streaming would suffice. Bidirectional streams are harder to implement correctly, harder to reason about lifecycle for, harder to test, and impose higher complexity on both sides. If the client only ever sends one initial message (a subscription request, a query) and then just reads results, that's server-streaming, not bidirectional, even if it "feels" interactive.

### Backpressure and connection lifecycle, reasoned qualitatively

When a server generates results faster than a client can consume them, what happens to the unread messages? This is the backpressure problem, and gRPC inherits it from HTTP/2's flow control mechanism.

HTTP/2 has a built-in concept of flow control windows at both the connection level and the stream level. Each side advertises how many bytes it's willing to receive. When the receiver's buffer is full, it stops advertising window credits, and the sender must stop sending until credits are refreshed. This is flow control, and it's automatic at the transport layer.

For gRPC streaming, this means: if your client application is processing messages slowly — say it's doing expensive computation per message — the HTTP/2 layer will naturally apply back pressure on the server. The server's `Send` calls will eventually block when the transport buffers fill. This is the correct behavior. The alternative — the server buffering indefinitely — would cause memory exhaustion.

The practical implication for design: **don't produce messages on the server side faster than you expect clients to consume them without thinking about what happens when they can't keep up.** If you're server-streaming a live feed with potentially thousands of updates per second to a client that processes them at tens per second, you need to decide: do you let the transport buffer and back-pressure the producer? Do you drop messages on the slow path? Do you batch updates server-side before sending? There's no universally right answer, but ignoring the question leads to either server memory pressure or stalled producers.

Connection lifecycle is similarly important. Streaming connections are long-lived. Unlike a unary call that lasts milliseconds, a server-streaming subscription might last hours. This creates considerations that don't exist for short-lived calls: what happens when the server restarts? What happens when the network has a transient hiccup? How does the client know the stream is still alive versus silently stalled? gRPC has a keepalive mechanism (PING frames at the HTTP/2 level) that detects dead connections, but it requires explicit configuration — the defaults are not always appropriate for all network environments. Long-lived streams also consume server resources (goroutines, connection state) proportional to the number of active clients, which matters for capacity planning at scale.

### Protobuf evolution rules — the permanent ledger

This is the heart of the lesson and the source of the graveyard analogy.

The protobuf wire format is designed for *schema evolution* — the ability to change your `.proto` definition without breaking existing serialized data or running services built against older versions. This design is intentional and elegant, but it comes with strict rules. Violating the rules silently produces data corruption rather than loud errors, which makes the rules all the more important to internalize.

**Rule 1: Never reuse a tag number.**

When a field is removed from a message, its tag number is retired. That tag number must never be assigned to a new field. The reason: old serialized messages — in Kafka, in databases, in caches, in flight — still contain bytes at that tag. If a new schema repurposes the tag for a different type, any reader built against the new schema will attempt to decode those old bytes as the new type. The wire format doesn't carry type information; it carries the tag number, a wire type (varint, length-delimited, fixed-width), and the raw bytes. A mismatched type means the decoder either misinterprets the bytes or (if the wire types are incompatible) fails with a parse error. Neither is acceptable.

**Rule 2: Never renumber fields.**

This is the same rule from a different angle. Renaming a field is fine — the name is not in the wire format. Renumbering a field (assigning it a different tag) is equivalent to removing the field at its old tag and adding a new field at a new tag. Any message encoded against the old schema will have bytes under the old tag, which the new schema will treat as unknown. The renamed tag will receive the default value rather than the stored value. Data is silently dropped.

The temptation to renumber usually comes from a desire to "tidy up" a schema that has gaps in its tag sequence. Tags 1, 2, 3 are there; tags 4 and 5 were removed; tags 6 and 7 are there; the gaps look untidy. Resist this entirely. The gaps are correct. They are the permanent record of removed fields. Do not fill them.

**Rule 3: Never change a field's type incompatibly.**

Some type changes are wire-compatible — an `int32` and an `int64` both use the varint wire type, so old encoders and new decoders can interoperate, though you may get sign extension surprises. Most type changes are not wire-compatible. Changing a `string` to a `message` type, or a `bool` to a `bytes`, will cause parse errors or silent misinterpretation. As a general rule: treat the type of a field as permanent. If you need different semantics, add a new field with a new tag rather than changing an existing one.

### Adding fields is backward-compatible

New fields can be added at any time with a fresh tag number. The protobuf decoder's behavior for unknown tags is well-defined: **unknown fields are preserved**. When an old-schema encoder writes a message and a new-schema decoder reads it, the new fields are absent — the decoder receives their default values (zero for numbers, empty string for strings, false for bools, nil/null for message types). When a new-schema encoder writes a message and an old-schema decoder reads it, the new fields appear as unknown bytes, which are retained (not discarded) in the parsed message object. This means adding a field is both **backward-compatible** (old readers can still read new messages) and **forward-compatible** (new readers can still read old messages).

This is elegant and deliberate. It means you can deploy a new server version with new fields before updating clients — old clients will simply ignore the new fields. You can deploy new clients that know about new fields before updating servers — the servers will produce messages without those fields, and the clients will receive defaults. Either deployment order is safe.

The caveat is around required fields, which are a protobuf 2 concept that most modern `.proto3` schemas avoid entirely. In proto3, all singular fields are implicitly optional, which is exactly what makes the forward/backward compatibility story clean. If you're on proto3 (which you almost certainly are for new work), you don't need to think about the `optional` keyword for this to hold.

### Removing fields: mark the tag and name reserved

When you remove a field, two things need to happen. First, remove the field declaration from the message. Second — and this is the part that gets skipped — add the field's tag number and field name to a `reserved` declaration.

```protobuf
reserved 5;
reserved "old_field_name";
```

Or in combined form:

```protobuf
reserved 5, "old_field_name";
```

The `reserved` declaration causes the protobuf compiler to emit a compile-time error if anyone attempts to add a new field with that tag number or that name. This is the enforcement mechanism that prevents future developers (including future-you, six months from now, who has forgotten the history) from accidentally reusing the tag. Without `reserved`, nothing stops someone from writing `int32 new_thing = 5;` — the compiler will accept it, and silent data corruption will follow.

Why reserve the name as well as the number? Because protobuf JSON encoding uses field names rather than tag numbers. If the field name is reused for a different field, JSON-encoded messages could silently deserialize the wrong value. Reserving both name and number closes both attack surfaces.

### The .proto as a long-lived contract under change control

A `.proto` file is not a piece of source code that you refactor freely as your understanding of the domain evolves. It is a **contract artifact** — a document that external parties (other services, clients, stored data) have taken dependencies on, and that must be changed with the same care as a public API.

This means `.proto` files belong in source control, with change history, with code review, and ideally with an automated check that validates each change against the rules above. The tag space is a permanent ledger. Every tag that has ever existed in a production message definition should either be active in the current schema or appear in a `reserved` declaration. The `.proto` file, read in full including its `reserved` lines, should tell the complete history of the schema — not just its current shape.

Teams that treat the `.proto` as mutable internal code tend to accumulate silent compatibility bugs that surface as mysterious data corruption or subtle behavioral differences between service versions. Teams that treat it as a versioned contract tend to avoid these bugs entirely, because the rules are enforced by the compiler and by the review process rather than by individual developers' memories.

---

## The workflow (copy this)

**Step 1 — Classify your client and pick the bridge.**

Ask: is the client a browser-based application, or a service running in a server/backend context?

- Browser application → you need a bridge. If you already run Envoy or another gRPC-aware proxy, configure gRPC-Web translation there. If you're starting fresh, evaluate Connect — it eliminates the proxy step at the cost of adopting its server-side library.
- Server/backend service → native gRPC. No bridge needed. Use the standard generated stub for your language.
- Server-side rendering environment (Node.js) → can use native gRPC. The boundary is the browser runtime, not JavaScript itself.

**Step 2 — For each stream in your service, pick a mode by data direction.**

For each `rpc` method you're defining, answer two questions: how many requests does the client send? How many responses does the server return?

- One request, one response → unary. Start here unless you have a specific reason not to.
- One request, ongoing responses → server-streaming. Live feeds, incremental results, push notifications.
- Multiple requests, one response → client-streaming. File uploads, batch ingest, sensor data accumulation.
- Multiple requests, multiple responses, interleaved → bidirectional. Real-time chat, collaborative editing, control channels.

Default to the simplest mode that fits. Complexity in streaming is expensive across implementation, testing, and operations.

**Step 3 — To add a field, assign a fresh tag number.**

Look at your message definition. Find the highest tag number currently in use (check both active fields and `reserved` declarations — reserved numbers are off-limits too). Use a number higher than any previously used tag. Name the field, assign the type, write it. It is safe to deploy this change to servers before updating clients.

**Step 4 — To remove a field, reserve its tag number and name.**

Remove the field declaration. Add a `reserved` statement covering both the numeric tag and the string name. Verify the `.proto` compiles cleanly. Deploy. The field's slot is now permanently closed to future reuse.

**Step 5 — Review the diff for any renumber or type change before merging.**

Before merging any `.proto` change, scan the diff for:

- Any existing field with a different tag number than it had before (renumbering — reject)
- Any existing field with a different type than it had before (type change — reject unless you have verified wire compatibility)
- Any new field with a tag number that appears in any `reserved` declaration or that was recently used by a removed field (tag reuse — reject)
- Any `reserved` declaration that was removed (someone cleaning up "dead code" — reject)

These checks can be automated with tools like `buf breaking` (from the Buf project), which encodes the compatibility rules as machine-checkable constraints. Running this in CI prevents the class of mistakes that human review misses under time pressure.

---

## Produce the artifact

Below is a before/after `.proto` evolution demonstrating a safe field addition and a safe field removal. Every tag is annotated.

**Before (v1 — original schema):**

```protobuf
syntax = "proto3";

package acme.user.v1;

message UserProfile {
  // tag 1: user's stable identifier — core, never changes
  string user_id = 1;

  // tag 2: display name — used by UI
  string display_name = 2;

  // tag 3: email address — used for notifications
  string email = 3;

  // tag 4: legacy internal tier code — being phased out
  string legacy_tier_code = 4;

  // tag 5: account creation timestamp (Unix epoch seconds)
  int64 created_at_epoch = 5;
}
```

**After (v2 — field added, field removed):**

```protobuf
syntax = "proto3";

package acme.user.v1;

message UserProfile {
  // tag 1: user's stable identifier — core, never changes
  string user_id = 1;

  // tag 2: display name — used by UI
  string display_name = 2;

  // tag 3: email address — used for notifications
  string email = 3;

  // tag 4: REMOVED — was legacy_tier_code (string), retired in v2.
  // Name also reserved to block JSON collisions.
  reserved 4;
  reserved "legacy_tier_code";

  // tag 5: account creation timestamp (Unix epoch seconds)
  int64 created_at_epoch = 5;

  // tag 6: NEW in v2 — structured subscription tier, replaces legacy_tier_code.
  // Old readers (v1) will see default ("") for this field and continue to work.
  // tag 6 is fresh — never previously used in this message.
  string subscription_tier = 6;
}
```

**Three rules followed and the breakage each prevents:**

1. Tag 4 is added to `reserved` and never reused. This prevents a future developer from assigning tag 4 to a new field, which would cause old messages (and cached data) that carry the original `legacy_tier_code` bytes at tag 4 to be silently decoded as the new field's type — silent data corruption across any reader built against the new schema.

2. The new field `subscription_tier` is assigned tag 6, a number never previously used in this message. This ensures backward compatibility: old decoders that don't know about tag 6 will silently ignore those bytes, receiving the field's default value, rather than misinterpreting them.

3. No existing field (tags 1, 2, 3, 5) has been renumbered or had its type changed. Renumbering would cause old-encoded messages, which still carry bytes under the original tag, to be treated as unknown fields by new readers — silently dropping the data on any message encoded before the renumbering was deployed.

**Streaming mode justification:**

```
Use case: a monitoring dashboard that displays real-time CPU and memory metrics
for a fleet of servers, updated every few seconds.

Chosen mode: server-streaming

Justification: The client sends a single SubscribeMetrics request (specifying which
servers to watch and the sampling interval). The server then pushes MetricsUpdate
messages continuously as new samples arrive, until the stream is cancelled. The client
never needs to send additional messages once the subscription is established — it only
reads. Client-streaming and bidirectional streaming would add unnecessary complexity:
the client has nothing further to say after the initial request. Unary would require
repeated polling with all its latency and overhead. Server-streaming maps exactly to
the "single trigger, ongoing results" shape of this use case.
```

---

## Pitfalls

**Pitfall 1: Calling native gRPC from a browser**

The tell: you generate TypeScript stubs from a `.proto`, import them into a React component, and call them directly. The app compiles, but at runtime you get a transport error, a CORS error, or a cryptic "connection refused" on what looks like a valid URL.

Fix: native gRPC stubs using Node.js networking APIs don't run in browsers. Switch to a gRPC-Web client library or a Connect browser client. Configure the server side accordingly (Envoy proxy for gRPC-Web, or Connect server library for the Connect protocol). The `.proto` definitions are shared; only the client library changes.

**Pitfall 2: Reusing a freed tag number**

The tell: a field was removed and its tag number was not reserved. A later developer adds a new field and reuses the available-looking number. The protobuf compiler accepts it silently. Services start reporting subtly wrong data or occasional parse errors on messages encoded against the old schema.

Fix: always add a `reserved` declaration covering the numeric tag when removing a field. Run a breaking-change checker (such as `buf breaking`) in CI to catch tag reuse mechanically before it merges.

**Pitfall 3: Renumbering fields to tidy up gaps**

The tell: a schema has non-contiguous tag numbers (1, 2, 3, 6, 7) after a few fields were removed, and someone renumbers them to be sequential (1, 2, 3, 4, 5) "to make it cleaner." Old messages decode incorrectly; existing clients report wrong values for certain fields.

Fix: gaps in tag sequences are correct and intentional. They are the permanent record of removed fields. Do not fill them, ever. If the gaps bother you aesthetically, document them with a comment rather than closing them.

**Pitfall 4: Changing a field's type in place**

The tell: a field is `int32 score` and you realize you need floating-point precision, so you change it to `float score` in the same slot. Old messages carry the integer varint encoding at that tag. New readers attempt to decode a varint as a 32-bit float IEEE representation, producing nonsense values without any error.

Fix: add a new field with a new tag and the desired type. Deprecate the old field (optionally mark it with a comment). Migrate clients to write the new field, then eventually reserve the old one.

**Pitfall 5: Removing a field without reserving its tag and name**

The tell: a field is deleted from the `.proto` cleanly. No `reserved` declaration is added. Six months later, a new developer adds an unrelated field and picks the same number (it looks available). See Pitfall 2 — data corruption follows.

Fix: removal without reservation is an incomplete operation. The two steps are atomic from a correctness standpoint: delete the field declaration, add the `reserved` line. Never do one without the other.

**Pitfall 6: Choosing bidirectional streaming when unary or server-streaming suffices**

The tell: a gRPC service has a `stream` on the client side of an rpc, but examining the traffic reveals the client only ever sends one message (the initial request) and then only reads. Or both sides send, but requests and responses are always strictly alternating (client sends, server replies, client sends, server replies).

Fix: bidirectional streaming is for genuinely interleaved, independent message flows. If the client sends once and only reads, use server-streaming. If the messages alternate strictly, use repeated unary calls or server-streaming with a rich initial request. Bidirectional streaming adds connection lifecycle complexity, harder error recovery, and higher implementation burden; use it only when the use case genuinely requires independent concurrent flows in both directions.

**Pitfall 7: Ignoring backpressure on an unbounded server-streaming output**

The tell: a server-streaming handler iterates over a large dataset (or an infinite live feed) and calls `Send` in a tight loop without checking whether the client is keeping up. Under load, the server's memory grows as the gRPC runtime buffers outgoing messages waiting for the client to drain them. Eventually the server OOMs or slows dramatically.

Fix: structure server-streaming handlers to check for client cancellation on each iteration (`ctx.Done()` in Go, equivalent in other languages). For live feeds with a slow consumer, decide on an explicit policy — drop old messages, batch updates, or signal the client to reconnect with a higher sampling interval — rather than letting the buffer grow without bound. gRPC's HTTP/2 flow control will slow the producer, but if the application layer buffers messages above the transport layer, that protection doesn't apply.

---

## Terms used

- **gRPC-Web** — A modified wire protocol that encodes HTTP/2 trailer frames inside the response body, enabling browser JavaScript (which cannot access raw HTTP/2 trailers) to call gRPC services. Requires either a proxy that translates between gRPC-Web and native gRPC, or a server library that speaks both.

- **Connect protocol** — A newer protocol family that allows a single server implementation to accept native gRPC, gRPC-Web, and a Connect-native HTTP protocol from the same port, eliminating the need for a separate translation proxy for browser clients.

- **Proxy translation** — The pattern of placing an intermediary (such as Envoy) between a gRPC-Web browser client and a native gRPC backend server, where the proxy rewrites requests and responses between the two wire formats transparently.

- **HTTP/2 framing** — The low-level structure of HTTP/2 communication, where data is exchanged as typed frames (DATA, HEADERS, CONTINUATION, PUSH_PROMISE, PING, etc.) within multiplexed streams. gRPC uses features of this framing layer (specifically trailers carried in HEADERS frames after DATA frames) that browser JavaScript cannot access directly.

- **Backpressure** — The mechanism by which a slow message consumer signals the producer to slow down or pause, preventing unbounded buffer growth. In gRPC over HTTP/2, backpressure is applied automatically via HTTP/2 flow control windows; when the receiver's window is exhausted, the sender's `Send` calls block until the receiver drains its buffer and advertises new window credits.

- **Connection lifecycle** — The sequence of states a gRPC streaming connection passes through: establishment, active data exchange, half-close (one side signals it has finished sending), and final close (both sides have finished). Managing this correctly — including detecting and handling dead connections via keepalive pings — is especially important for long-lived streaming connections.

- **Schema evolution** — The practice of changing a data schema (such as a `.proto` definition) over time in a way that preserves the ability of older encoders to produce messages readable by newer decoders, and vice versa. Protobuf's wire format is explicitly designed to support schema evolution, but only if the evolution rules (no tag reuse, no renumbering, no incompatible type changes) are followed.

- **Reserved field** — A protobuf declaration (`reserved <tag>; reserved "<name>";`) that marks a field tag number or name as permanently off-limits for future field definitions, preventing accidental reuse of a retired tag. The protobuf compiler enforces this as a compile-time error.

- **Tag reuse** — The mistake of assigning a previously used field tag number to a new, different field in a protobuf message. Because serialized messages carry tag numbers rather than field names, old messages decoded by the new schema will silently interpret the bytes at the reused tag as the new field's type, producing data corruption without any error signal.

- **Backward compatibility** — The property that a new schema version can correctly read messages encoded by an older schema version. In protobuf, adding fields with fresh tags is backward-compatible because old-schema encoders simply won't include bytes for the new tags, and new-schema decoders will receive default values for absent fields.

- **Forward compatibility** — The property that an old schema version can correctly (or at least safely) read messages encoded by a newer schema version. In protobuf, forward compatibility holds because unknown tag numbers are preserved (not discarded) by decoders, allowing old readers to handle new-field bytes they don't understand without corrupting the rest of the message.

- **Unknown fields** — Fields present in a serialized protobuf message whose tag numbers are not recognized by the decoder's current schema. The protobuf specification requires that unknown fields be retained (not silently dropped) so that if the message is re-serialized, those bytes survive — important for proxies and routers that receive and forward messages without understanding all their fields.

- **Default values** — The values protobuf decoders return for fields absent from a received message. In proto3, the defaults are zero for all numeric types, `false` for booleans, empty string for strings, empty bytes for byte fields, and null/nil for embedded message types. New fields added to a schema will always appear as these defaults to older readers, which is part of what makes field addition backward-compatible.

- **Server-streaming** — A gRPC call type where the client sends one request message and the server responds with a stream of zero or more response messages, terminated by a final status. Used for live feeds, incremental results, and push notifications.

- **Client-streaming** — A gRPC call type where the client sends a stream of request messages and the server responds with a single response message after the client closes its side of the stream. Used for file uploads, batch ingest, and sensor data accumulation.

- **Bidirectional streaming** — A gRPC call type where both the client and server independently send streams of messages, interleaved without a fixed request-response alternation. Used for real-time, conversational interactions such as chat or collaborative editing.

---

## Going deeper

**Read:**

- The gRPC-Web specification document describes the encoding of trailers-in-body and the exact framing differences from native gRPC. It is short and worth reading in full. The Buf project's Connect documentation describes the Connect protocol's approach and the tradeoffs versus gRPC-Web-via-proxy; verify the current state of both as they evolve.
- The protobuf language guide's section on "Updating a Message Type" is the authoritative source for compatibility rules. It is dense but exact. Read it alongside the "Field Numbers" section that explains why tags are the only wire-level identity.
- For the `buf` CLI tool (a linter and breaking-change detector for `.proto` files), the documentation on `buf breaking` explains how to automate the enforcement of evolution rules in CI. Even if you don't adopt the full Buf toolchain, understanding what it checks will sharpen your intuition for what constitutes a breaking change.

**Practice:**

- Take the `UserProfile` message from the artifact above and deliberately introduce each of the forbidden mutations (reuse tag 4, renumber tag 5 to tag 4, change `string email` to `bytes email`). For each, trace what would happen to a message encoded against v1 when decoded against your mutated schema. Name the failure mode explicitly.
- Set up a two-service scenario (a simple producer and a consumer) with the consumer running an old schema version and the producer running a new one. Add a field to the producer's schema, deploy, and verify the consumer still processes messages correctly (receiving the default for the new field). Then try reserving a field and verify the compiler rejects a subsequent attempt to reuse the tag.
- Implement a server-streaming `rpc` and a unary `rpc` for the same logical operation (for example, "fetch paginated results"). Compare the client-side code complexity, the error-handling surface, and how you would implement a timeout for each. This exercise usually makes the case for preferring unary unless you have a specific streaming need.

**Bridge to rung 8 — tRPC:**

Rung 7 has been about contracts that *exist as explicit artifacts* — `.proto` files you author, commit, review, and generate code from. The tag space, the `reserved` declarations, the generated stubs: all of this is a carefully managed external artifact that both sides of the contract share.

Rung 8 asks: what if there were no artifact? tRPC's premise is that when the client and server share the same TypeScript codebase (the same build), you can use TypeScript's type inference engine itself as the contract. The API's type is not generated from a schema — it *is* the schema, inferred directly from the router definition. There is no `.proto`, no SDL, no codegen step. The contract exists only in the TypeScript compiler's type-graph.

This is powerful within its constraint (shared build, shared codebase) and completely unusable outside it. Understanding why that constraint is the boundary — and why crossing it breaks the entire model — is the core insight of rung 8.
