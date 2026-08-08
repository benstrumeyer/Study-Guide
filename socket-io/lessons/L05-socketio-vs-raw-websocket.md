# Socket.IO vs. Raw WebSocket: The Tradeoff
> **Deliberate choice, not default**: Socket.IO is a set of tradeoffs, not a free upgrade over WebSocket — pick it consciously or pay for features you don't need.

**Tier:** Intermediate  ·  **Lesson handle:** A written decision matrix that, given three concrete scenarios, picks Socket.IO or raw WebSocket and defends each choice on transport-environment, feature, and lock-in grounds.

---

## Intuition

Imagine you are shipping a package across town. You have two options.

Option A: hand the box directly to a bicycle courier. The courier knows exactly one thing — deliver this box, fast. No tracking number, no insurance, no signature on delivery. Maximum speed, minimum overhead, zero extras.

Option B: use a courier service with a full logistics layer — barcode scanning, automatic rerouting if the first courier gets a flat tire, delivery confirmation SMS, and a customer portal. You pay for all of that whether you needed it or not. The box still arrives. Sometimes it arrives a few milliseconds slower because of the scanning step. But if your courier gets a flat tire, the service retries automatically and you never knew there was a problem.

Socket.IO is the courier service. Raw WebSocket is the bicycle courier.

Most of the time, neither is wrong. The question is whether the logistics layer pays for itself in your specific situation. This lesson makes that question answerable in concrete terms.

The trap that intermediate engineers fall into is treating Socket.IO as "WebSocket but better." It is not. It is WebSocket plus a proprietary framing protocol, plus a transport negotiation layer (Engine.IO), plus a set of application-layer conveniences — and you pay for every one of those layers in bytes, in CPU, in lock-in, and in version-coordination debt. Sometimes the payment is trivially cheap. Sometimes it is exactly the wrong tool. You need to know which situation you are in before you write the first line of code.

---

## What's Actually Happening

### The raw WebSocket API

WebSocket is an IETF standard (RFC 6455). Once the HTTP upgrade handshake completes, both ends have a full-duplex TCP channel. The browser's native `WebSocket` object gives you four events (`open`, `message`, `error`, `close`) and two methods (`send`, `close`). That is the entire API surface.

```javascript
// Raw WebSocket — browser side
const ws = new WebSocket("wss://example.com/ws");

ws.addEventListener("open", () => {
  ws.send(JSON.stringify({ type: "subscribe", channel: "prices" }));
});

ws.addEventListener("message", (event) => {
  const msg = JSON.parse(event.data);
  console.log(msg);
});

ws.addEventListener("close", (event) => {
  console.log("closed", event.code, event.reason);
  // reconnect logic is YOUR problem
});
```

The server side (Node.js `ws` library, for example) is similarly thin:

```javascript
// Raw WebSocket — server side (using the 'ws' npm package)
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", (ws) => {
  ws.on("message", (data) => {
    const msg = JSON.parse(data.toString());
    // routing, rooms, fan-out — all your code
  });

  ws.on("close", () => {
    // remove from any rooms you were tracking
  });
});
```

Notice what is absent: no named events, no rooms, no acknowledgements, no automatic reconnect, no fallback transport, no multiplexing. A raw WebSocket frame is a blob of bytes. You decide what they mean.

### The Socket.IO stack

Socket.IO is two layers stacked on top of a WebSocket (or HTTP long-poll) connection.

**Layer 1 — Engine.IO** handles transport negotiation and the heartbeat. Every new connection starts as HTTP long-polling, probes for WebSocket availability, and upgrades if the probe succeeds. This is the behavior described in L04. Engine.IO owns the `EIO=4` query parameter and manages ping/pong frames to detect silent disconnects.

**Layer 2 — Socket.IO protocol** adds:
- Packet typing (CONNECT, DISCONNECT, EVENT, ACK, CONNECT_ERROR, BINARY_EVENT, BINARY_ACK)
- Namespace multiplexing — multiple logical sockets over one physical connection
- Event names — first-class routing targets rather than raw byte blobs
- Acknowledgements — a built-in request/reply correlation mechanism
- Binary attachment framing — binary data is separated from JSON and reassembled on the other end

When you call `socket.emit("hello", "world")`, the wire frame looks like:

```
42["hello","world"]
```

The `4` is the Engine.IO "message" packet type. The `2` is the Socket.IO "EVENT" packet type. Then comes the JSON-serialized arguments array. For a namespace-scoped event with an acknowledgement it expands further:

```
42/admin,1["tellme"]
```

Where `/admin` is the namespace and `1` is the acknowledgement ID.

This is not WebSocket. A plain `WebSocket` client pointed at a Socket.IO server will receive `0{"sid":"...","upgrades":["websocket"],...}` (the Engine.IO handshake packet) and then fail to parse it as your application data. Conversely, a Socket.IO client pointed at a plain WebSocket server will send the Engine.IO handshake and receive nothing it understands. **The Socket.IO client and server are a matched pair. You cannot mix them with raw WebSocket endpoints.**

### What Socket.IO buys you

Here is what you would have to write yourself if you used raw WebSocket and wanted the same behavior:

| Socket.IO feature | What you implement on raw WebSocket |
|---|---|
| Automatic reconnect with exponential backoff | Your own `setTimeout` loop, tracking attempts, computing delay, capping it, handling the `close` event reliably across browsers |
| HTTP long-poll fallback | Entire second transport path: polling loop, session ID management, ordering guarantee, upgrade detection |
| Named events | An envelope format (`{type, payload}`), a dispatcher, error handling for unknown types |
| Acknowledgements | A correlation ID counter, a pending-acks `Map`, a timeout mechanism, cleanup on disconnect |
| Rooms / fan-out | A `Map<roomName, Set<WebSocket>>`, join/leave bookkeeping, safe iteration during concurrent sends |
| Namespace multiplexing | An envelope with a namespace field, per-namespace event registries, connection lifecycle per namespace |
| Binary support | Detect `ArrayBuffer` vs string, decide on a hybrid frame strategy or use `msgpack` consistently |
| Heartbeat / silent-disconnect detection | Your own ping/pong timing, server-side timeout per socket, cleanup on timeout |

None of these are impossible. But each one is a surface area for bugs, and they interact in subtle ways. The reconnect logic has to clean up pending acks. The room bookkeeping has to survive the socket being garbage-collected during reconnect. The heartbeat timeout has to not fire during a legitimate burst of traffic that delayed the pong. Socket.IO has already fought these bugs for you — check its GitHub issue history if you want proof that they were real.

### What Socket.IO costs you

**Protocol overhead.** Every message carries the Engine.IO digit and Socket.IO digit prefix, plus JSON serialization of the event name and arguments as an array. For a short event like `socket.emit("x", 1)` the message is `42["x",1]` — the overhead is small in absolute bytes but constant. For high-frequency, tiny messages (game state ticks, sensor readings), this overhead is measurable. You can swap the default JSON parser for a `msgpack` parser (the `socket.io-msgpack-parser` package), but you must deploy it on both client and server simultaneously, and you lose the ability to inspect frames in plain-text devtools.

**Lock-in to Socket.IO on both ends.** Any client that wants to talk to your Socket.IO server must speak the Socket.IO protocol. Native mobile SDKs exist (the official `socket.io-client-java` and `socket.io-client-swift` are maintained), but third-party or embedded clients (IoT devices, external partners, CLI tools) cannot use a plain WebSocket or `curl --no-buffer`. This matters when you are building a public API that non-browser clients need to consume.

**Version-compatibility constraints.** The Socket.IO protocol has versioned — the current server (v4.x) speaks Socket.IO protocol v5 and Engine.IO protocol v4. Older clients (v2.x) are not compatible with a v4 server without explicit configuration. If you have long-lived mobile apps that users do not update, a server upgrade requires a compatibility shim or you will silently break those clients. Raw WebSocket has no versioning problem: RFC 6455 is RFC 6455.

**Bundle size.** The Socket.IO client adds weight to your browser bundle (check current docs for the exact figure, as it varies with tree-shaking and version). For a product where initial load performance is critical and the WebSocket feature is non-core, this is not free.

**Abstraction opacity.** When something goes wrong — a connection is not establishing, messages are silently dropped, reconnection loops — you are debugging two layers (Engine.IO + Socket.IO) rather than one. L04 equipped you to read the network trace; that skill is specifically needed when Socket.IO's behavior surprises you.

---

## The Workflow (copy this)

This is a mental procedure you run once per project (or once per significant architectural decision), not per feature. Run it before you write any realtime code.

**Step 1 — Identify your transport environment.**

Answer: will there be WebSocket-hostile proxies, load balancers, or corporate firewalls between your client and server? Are you targeting environments where WebSocket may not be available (some older or restricted corporate proxies, certain mobile carrier configurations)?

- If yes, or if you are uncertain: Socket.IO's long-poll fallback is load-bearing, not a nice-to-have. Score one point for Socket.IO.
- If no (private internal network, controlled cloud environment, native app with known network path): the fallback transport is waste. Score one point for raw WebSocket.

**Step 2 — Inventory the features you actually need.**

Go through the feature list above and mark what your application genuinely requires. Be honest about which features you are likely to need vs. which you might want someday.

- Rooms / fan-out to groups: almost every chat, notification, or collaborative tool needs this. It is the most work to reimplement correctly.
- Automatic reconnect with backoff: any user-facing product needs this. Raw WebSocket reconnect is ~20 lines of careful code but it is not zero.
- Acknowledgements with timeout: if you need request/reply semantics over WebSocket, you will implement this yourself or use Socket.IO. There is no third option.
- Long-poll fallback: only needed if transport environment is uncertain (Step 1).
- Named events / routing: you will implement some version of this regardless. The question is whether you want it built in.

If you need three or more items from this list: Socket.IO is likely cheaper overall. If you need zero or one: raw WebSocket is likely cleaner.

**Step 3 — Assess your client landscape.**

Who connects to your server? Browser only? Native mobile apps? Third-party integrations? Partner systems? IoT devices?

- Browser + your own mobile apps: Socket.IO client SDKs cover this. Lock-in cost is low because you control both ends.
- Third-party clients or public API: lock-in cost is high. Any external consumer must implement or bundle the Socket.IO protocol. Raw WebSocket is a universal, standard interface.
- Mixed (some yours, some external): split the concern. Run a Socket.IO namespace for your browser/app clients and a separate plain WebSocket endpoint for external integrations. This adds complexity but is the honest architecture.

**Step 4 — Check your performance profile.**

Is your application message-frequency high (hundreds of messages per second per connection, or thousands of connections each sending frequently)?

- At high message frequency, the per-message overhead (the two prefix bytes, JSON serialization of the array) is measurable. It is usually not the bottleneck — serialization cost, event loop saturation, and garbage collection are more likely bottlenecks — but do not dismiss it without measuring.
- If you have genuine ultra-low-latency requirements (financial market data, high-frequency game state): benchmark your specific payload shape before committing. The difference is usually small, but "usually" is not "always."
- At normal frequencies (a few messages per second per user): the overhead is negligible and should not influence your decision.

**Step 5 — Write down your decision and the reasoning.**

Produce the artifact described in the next section. The act of writing it catches assumptions you did not know you were making.

```mermaid
flowchart TD
    A["Step 1: WebSocket-hostile proxies/firewalls likely?"] -->|"yes or unsure"| B["+1 Socket.IO<br/>(fallback is load-bearing)"]
    A -->|"no, controlled network"| C["+1 raw WebSocket<br/>(fallback is waste)"]
    B --> D["Step 2: count needed features<br/>(rooms, reconnect, acks, fallback)"]
    C --> D
    D -->|"3 or more needed"| E[Socket.IO likely cheaper]
    D -->|"0-1 needed"| F[raw WebSocket likely cleaner]
    E --> G["Step 3: third-party/external clients?"]
    F --> G
    G -->|yes| H["lock-in cost high<br/>lean raw WebSocket"]
    G -->|"no, you control all clients"| I["lock-in cost low<br/>lean Socket.IO"]
    H --> J["Step 4: measure performance profile<br/>before ruling anything out"]
    I --> J
    J --> K["Step 5: write the Decision Matrix"]
```
*The mental procedure above, laid out as a decision path — score accumulates left to right, and Step 5 always produces a written artifact.*

---

## Produce the Artifact

The deliverable for this rung is a **Decision Matrix**. Here is a filled-in template for three concrete scenarios. Study the reasoning structure; then fill in a blank version for your own project.

---

### Decision Matrix: Socket.IO vs. Raw WebSocket

**Author:** [your name] · **Date:** [date] · **Project:** [project name]

---

#### Scenario A: Internal dashboard for operations team (50 concurrent users, VPN-only access)

| Dimension | Assessment |
|---|---|
| Transport environment | Internal corporate VPN. WebSocket traffic is not proxied. No hostile intermediaries. |
| Features needed | Server-push only (metrics updates). No rooms, no fan-out, no acks, no reconnect complexity beyond a basic retry. |
| Client landscape | Single browser SPA, controlled internally. |
| Performance profile | ~2 updates/second/user. Negligible. |

**Decision: Raw WebSocket.**

**Defense:** The transport environment makes Engine.IO's polling fallback worthless. The feature set is so thin that there is nothing in Socket.IO's feature list the team needs. Lock-in cost is irrelevant (internal use only, but adopting Socket.IO here would still force all future dashboard contributors to know the library). A 50-line WebSocket client and a 30-line server handler are the right tool. Adding Socket.IO buys nothing and adds a dependency, a bundle weight, and an abstraction to debug.

---

#### Scenario B: Collaborative document editor (SaaS product, browser + iOS/Android apps, unknown network conditions)

| Dimension | Assessment |
|---|---|
| Transport environment | Unknown. Public internet, mobile networks, corporate WiFi. Some users will be behind WebSocket-hostile proxies. |
| Features needed | Rooms (one per document), presence broadcasting, operation acknowledgements, reconnect with state recovery, cursor position fan-out. |
| Client landscape | Browser (React), iOS (Swift), Android (Kotlin). All clients are owned by the team. |
| Performance profile | Moderate: operation events are infrequent, but cursor moves can be high-frequency. Can throttle cursor events. |

**Decision: Socket.IO.**

**Defense:** The transport environment is uncertain enough that the long-poll fallback is genuinely load-bearing — losing the connection for mobile users behind corporate proxies is a product failure, not a minor edge case. The feature set maps almost perfectly onto what Socket.IO provides: rooms (one per doc), broadcasting, acks for operations, and automatic reconnect. Reimplementing all of that on raw WebSocket would be weeks of engineering and testing surface. The official iOS and Android client SDKs mean the lock-in cost is manageable — you control all three clients. The cursor event frequency can be handled by throttling at the application layer before emit, so message overhead is not a material concern. Socket.IO pays for itself here.

One note: enable Connection State Recovery (v4.6+) to handle the reconnect-and-resync problem without building a full replay queue. That feature alone justifies the dependency for collaborative tools. (See L07 for the full reconnection story.)

---

#### Scenario C: Public financial data feed (WebSocket API consumed by algorithmic trading clients)

| Dimension | Assessment |
|---|---|
| Transport environment | Known: the clients are professional trading systems on reliable datacenter connections. WebSocket is available. |
| Features needed | Server push only. No rooms. No acks. Ultra-low latency. Binary-efficient payload. |
| Client landscape | External: clients are Python scripts, Rust binaries, Go services, and a few browser-based dashboards. They implement their own reconnect. |
| Performance profile | High: potentially hundreds of ticks per second per connection. Payload size and serialization overhead matter. |

**Decision: Raw WebSocket.**

**Defense:** The lock-in cost is disqualifying on its own. External clients cannot be required to bundle or implement the Socket.IO protocol. They connect with `websockets` (Python), `tokio-tungstenite` (Rust), or `gorilla/websocket` (Go) — all of which are plain RFC 6455 WebSocket clients. Socket.IO would make the API inaccessible to the primary audience. Beyond lock-in: the performance profile (high frequency, binary payloads, professional clients on clean networks) points away from Socket.IO's JSON framing and toward a binary protocol like MessagePack or Protobuf over raw WebSocket frames. The transport fallback adds no value on datacenter connections. Raw WebSocket is not just acceptable here — Socket.IO would be actively wrong.

---

### Blank template (fill this in for your project)

```
#### Scenario: [description]

| Dimension | Assessment |
|---|---|
| Transport environment | [proxy/firewall situation, mobile vs. controlled network] |
| Features needed | [rooms? acks? reconnect? fan-out? binary?] |
| Client landscape | [browser only? external/third-party? mixed?] |
| Performance profile | [messages/second, payload size, latency sensitivity] |

**Decision:** [Socket.IO | Raw WebSocket | Hybrid]

**Defense:** [2-4 sentences: which factors drove the decision, what the cost of the alternative would have been, any caveats or conditions under which you'd revisit]
```

---

## Mental Reimplementation Exercise

Before moving on, spend 10 minutes with this thought experiment. It is how the feature costs become visceral rather than abstract.

**Pick one feature from the list: automatic reconnect with exponential backoff.** Open a blank file and write the raw WebSocket reconnect logic from scratch. You need:

1. A function that opens a new `WebSocket` and registers all four event handlers.
2. A `close` handler that schedules a retry after `Math.min(baseDelay * 2^attempt, maxDelay)` milliseconds, where `attempt` tracks consecutive failures.
3. Logic to reset `attempt` to 0 when the connection is stable for at least one heartbeat interval.
4. A check that does not retry if the close was intentional (e.g., the user navigated away or you called `ws.close()` explicitly).
5. Handling for the case where the retry fires, opens a new socket, but the `open` event never fires (the server is down) — you need the timeout path.
6. Cleanup: cancel any pending retry `setTimeout` if the component unmounts before the retry fires.

Count the edge cases you had to think about. Now look at what Socket.IO gives you with a single option:

```javascript
const socket = io("https://example.com", {
  reconnectionDelay: 1000,
  reconnectionDelayMax: 30000,
  randomizationFactor: 0.5,   // jitter to avoid thundering herd
});
```

That is the value proposition made concrete. It is not magic — Socket.IO has the same edge cases — but they have already been handled and tested. The question is always whether you need the other 90% of the library to justify pulling in that 10%.

---

## Pitfalls

**Pitfall 1: Pointing a Socket.IO client at a plain WebSocket server (or vice versa).**

This fails silently in confusing ways. The Socket.IO client sends the Engine.IO handshake (`GET /socket.io/?EIO=4&transport=polling`) and receives a 404 or an unparseable response. You see "WebSocket connection failed" in the console and spend an hour checking CORS before realizing the protocols are incompatible.

Fix: read the official warning. From the Socket.IO docs: "Socket.IO is not a WebSocket implementation. A WebSocket client will not be able to successfully connect to a Socket.IO server, and a Socket.IO client will not be able to connect to a WebSocket server." Treat the two as entirely different protocols. Do not try to bridge them at the transport level.

**Pitfall 2: Using Socket.IO for a public API and expecting non-Socket.IO clients to connect.**

The Socket.IO framing is proprietary. If your API documentation says "connect via WebSocket to `wss://api.example.com/stream`" and you are running a Socket.IO server, every external client will fail with the handshake mismatch above. You will get support tickets that are hard to explain.

Fix: if you need a public WebSocket API, run a plain WebSocket server. You can run both side by side — Socket.IO for your browser product, raw WebSocket for the external API — but be explicit about which endpoint serves which protocol.

**Pitfall 3: Assuming Socket.IO version compatibility across major versions.**

A v2.x Socket.IO client does not speak the same protocol as a v4.x server. If you have long-lived mobile apps (users on old app versions) and you upgrade your server from v2 to v4, those users will silently fail to connect. The failure mode is not an obvious error — the handshake completes at the HTTP level but the Socket.IO CONNECT packet is rejected.

Fix: Socket.IO v4 introduced `allowEIO3: true` as a server option to accept v2/v3 clients during a migration window. Use it deliberately, set a deprecation timeline, and remove it once the old clients are below an acceptable threshold. Never upgrade a Socket.IO server major version without auditing your client version distribution first.

**Pitfall 4: Treating the long-poll fallback as a permanent state.**

Socket.IO starts on long-polling and upgrades to WebSocket. In environments where the upgrade is blocked (certain aggressive reverse proxies), the connection stays on long-polling indefinitely. This is correct behavior — the connection works — but long-polling has meaningfully higher latency and server resource cost than WebSocket. Teams sometimes deploy behind a proxy that blocks WebSocket and never notice, wondering why their "WebSocket app" seems slow.

Fix: log the transport that each socket is using on the server. If you see a significant fraction of connections on `polling`, investigate your proxy configuration. In L04 you read the network trace for the upgrade; use that skill here to confirm which transport is active in production.

**Pitfall 5: Dismissing raw WebSocket as "too low-level" without measuring the build cost.**

Some engineers reach for Socket.IO because writing reconnect logic feels risky. But for simple cases — a single server-push stream, no fan-out, no acks, no mobile clients, controlled network — the raw WebSocket implementation is genuinely small. The "too low-level" instinct is correct for complex cases but incorrect for simple ones.

Fix: before reaching for Socket.IO on a new project, write the raw WebSocket skeleton first. If you find yourself reinventing rooms, reconnect backoff, acks, and binary framing, stop and use Socket.IO. If you stop after 40 lines and have everything you need, you probably do not need the library.

**Pitfall 6: Ignoring the msgpack option when payload size matters.**

The default Socket.IO JSON parser adds a constant per-message overhead and forces all payloads through `JSON.stringify`. For high-frequency or binary-heavy workloads you can replace the parser with `socket.io-msgpack-parser` to get binary-efficient encoding. Teams who have benchmarked Socket.IO against raw WebSocket with binary payloads sometimes conclude Socket.IO is too slow — but they benchmarked the default parser, not the msgpack parser.

Fix: if payload size or serialization CPU is a concern, benchmark with the msgpack parser before concluding raw WebSocket is necessary. If even that is insufficient, then raw WebSocket with a proper binary protocol is the correct answer.

---

## Terms Used

- **RFC 6455**: The IETF standard that defines the WebSocket protocol. A raw WebSocket client and server both speak this protocol. Socket.IO does not speak raw RFC 6455 at the application layer — it adds its own framing on top.

- **Engine.IO**: The transport layer inside Socket.IO. Responsible for the initial long-poll connection, the WebSocket upgrade probe, and the heartbeat. Engine.IO protocol is currently at version 4 (indicated by `EIO=4` in the connection URL).

- **Socket.IO protocol**: The application-layer protocol built on top of Engine.IO. Defines packet types (CONNECT, EVENT, ACK, etc.), namespace multiplexing, and acknowledgement correlation. Currently at version 5. This is the layer that makes Socket.IO incompatible with plain WebSocket clients.

- **Packet type prefixes**: The numeric characters at the start of a Socket.IO wire frame. `4` = Engine.IO "message". `2` = Socket.IO "EVENT". So `42["hello","world"]` is a Socket.IO EVENT packet carrying the event name `"hello"` and argument `"world"`.

- **Long-poll fallback**: An HTTP-based transport where the client makes a request that the server holds open until it has data to send, then the client immediately makes another request. Socket.IO uses this as the starting transport and upgrades to WebSocket if possible.

- **Lock-in (protocol lock-in)**: The state where both client and server must use Socket.IO because the protocol is proprietary. This is distinct from vendor lock-in — you can self-host Socket.IO — but it still means any client that is not running Socket.IO code cannot connect.

- **Custom parser**: A replaceable component in Socket.IO that handles serialization and deserialization of packets. The default parser uses JSON. The `socket.io-msgpack-parser` is the most common alternative, producing binary frames instead of text.

- **`allowEIO3`**: A Socket.IO v4 server option that accepts connections from v2/v3 clients (which use Engine.IO protocol v3). Used during major version migrations.

- **Thundering herd**: A failure mode where a large number of clients all attempt to reconnect simultaneously after a server outage, overwhelming the server as it comes back up. Socket.IO's `randomizationFactor` option adds jitter to reconnect delays to spread out the reconnect storm.

- **Connection State Recovery**: A Socket.IO v4.6+ feature that allows a server to buffer events during a client's temporary disconnection and replay them on reconnect, without the client having to implement its own replay or resync logic. It has a configurable buffer window; events older than the window are not recoverable.

---

## Going Deeper

**The Socket.IO "what it is not" page** (socket.io/docs/v4 — see the "What Socket.IO is not" section) is required reading. It is the official acknowledgement of the protocol incompatibility and should be bookmarked for every conversation with a stakeholder who says "can we use that Socket.IO thing for our public API?"

**Benchmark your specific workload.** The overhead comparison between Socket.IO and raw WebSocket is highly dependent on message shape. A message with a short event name and a small payload has high relative overhead from the framing. A message with a large binary payload has negligible relative overhead. Benchmarks you find online may not match your payload profile. Use `autocannon` or `k6` to measure what you actually care about.

**Read the `ws` npm package README.** The `ws` library is the most widely used raw WebSocket server for Node.js. Reading its API and examples is the fastest way to feel the gap Socket.IO fills — and to see that the gap is narrow for simple cases and wide for complex ones.

**The next rung — L06: Auth, Handshake, and Middleware — treats the connection as an attack surface.** Everything in this lesson assumed the connection is legitimate. L06 asks: how do you ensure it is? The Socket.IO middleware system (and its raw WebSocket equivalent) becomes the enforcement point for authentication and authorization. The decision you made in this rung — Socket.IO or raw WebSocket — has direct consequences for how you implement auth: Socket.IO middleware is a clean hook, while raw WebSocket auth requires you to inspect the upgrade request yourself.
