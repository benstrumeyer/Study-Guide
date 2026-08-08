# Choosing the Transport: WebSocket vs SSE vs Polling vs HTTP/2-3 and WebTransport

> **Stop defaulting to WebSockets**: every real-time transport has a niche where it wins — knowing which one saves you from weeks of operational pain.

**Tier:** Intermediate  ·  **Lesson handle:** A one-page decision matrix that, given a concrete scenario (live feed, chat, presence, telemetry), names the right transport and defends the choice on latency, directionality, proxy-friendliness, and operational cost.

---

## Intuition

Imagine you work at a busy restaurant. When a diner sits down and wants to order, the waiter walks over, takes the order, walks to the kitchen, returns with food, and the interaction is done. That is HTTP request/response — one trip, done.

Now imagine the diner says "I want to know the moment the kitchen finishes anything." One approach: the waiter checks back every 30 seconds. That is **polling**. Another approach: the waiter stands at the kitchen pass and shouts updates across the dining room whenever a dish is ready. That is **Server-Sent Events** — information flows one way, kitchen to diner, over a single open channel. The waiter does not need to hear anything back.

But now imagine the diner and the chef are collaborating in real time — the diner is customizing each element as it is being cooked, and the chef is asking clarifying questions. The waiter cannot do this; they need a **walkie-talkie** — a two-way, always-open channel. That is a **WebSocket**.

And then there is a scenario where dozens of things need to move simultaneously with absolute minimal delay — think of a live auction where hundreds of bid updates per second need to reach thousands of clients, and you also need to shout "bid cancelled!" with no guarantee it gets through but you cannot afford to wait for a retry. That is the world **WebTransport** and its unreliable datagrams are designed for.

The mistake engineers make is reaching for the walkie-talkie (WebSocket) every time, even when the waiter's notepad (SSE) or a simple status board the diner can check periodically (polling) would work just as well — or better — given the infrastructure they actually have.

---

## What's Actually Happening

### Long Polling

Long polling is the oldest workaround for "I need updates without the server being able to push." The client issues a normal HTTP GET, but the server holds the response open until it has something to say — or until a timeout fires. When the response arrives, the client immediately issues the next request. From a network perspective, this is a chain of ordinary HTTP requests, which means:

- Every browser, proxy, firewall, and CDN in the world handles it with zero special configuration.
- Each round trip incurs a full HTTP overhead (headers, connection setup if not kept alive, TLS handshake cost if the connection drops).
- Latency equals at minimum one round-trip time after the event occurs. Under load, request queuing adds more.
- The server holds open file descriptors for every waiting client, which can pressure connection limits.

Long polling is not fast. Its sole advantage is that it works absolutely everywhere, even behind the most aggressive corporate proxies that block WebSocket upgrades or buffer streaming responses. Treat it as a last resort or a fallback detection path.

### Server-Sent Events (SSE)

SSE is a browser-native protocol defined in the HTML Living Standard. It is simple: the server sends `Content-Type: text/event-stream` and then writes newline-delimited event records to the response body — forever. The browser's `EventSource` API parses that stream and fires `message` events. That's it.

```
data: {"price": 142.50, "symbol": "AAPL"}\n\n
event: alert\n
data: {"msg": "circuit breaker triggered"}\n\n
```

What makes SSE genuinely compelling:

**Automatic reconnection.** When the connection drops, `EventSource` reconnects on its own. The server can send an `id:` field with each event; the browser includes a `Last-Event-ID` header on reconnect, letting the server replay missed events. This is built into the protocol — you do not wire it yourself.

**HTTP/2 multiplexing.** Under HTTP/1.1, browsers limit concurrent connections per origin (typically six), and a long-lived SSE connection consumes one of those slots. Under HTTP/2, all streams share a single connection, so an SSE stream costs essentially nothing in terms of connection count. This was historically SSE's biggest weakness; HTTP/2 removes it almost entirely.

**Plain HTTP.** Every reverse proxy, load balancer, and CDN that handles HTTP handles SSE. Nginx requires `proxy_buffering off;` — one config line — and it works. No `Upgrade:` header negotiation, no special proxy_pass directives, no WebSocket-specific timeouts.

**Directionality constraint.** The channel is strictly server-to-client. The client can only communicate through separate ordinary HTTP requests. For most server-push use cases, that is fine — in fact it is cleaner, because reads and writes remain independently scalable.

### WebSockets

A WebSocket starts as HTTP, completes a handshake (covered in L03), and the TCP connection upgrades to a binary framing protocol that is neither HTTP nor anything else. After that, both sides can send frames at will: the server can push, the client can push, and neither side waits for the other to speak first.

Key characteristics:

- **True bidirectionality.** A single connection carries traffic in both directions at the application layer. This is architecturally simpler for protocols where the client and server are peers, such as collaborative editors, multiplayer game state, or trading systems where the client sends orders and receives fills.
- **Single TCP stream.** WebSockets run over one TCP connection, which means TCP-level head-of-line blocking applies: if a single packet is lost, all subsequent frames in that connection wait for retransmission, regardless of whether they are related to each other.
- **Proxy complexity.** Because the WebSocket wire format is not HTTP, intermediaries that do not understand the `Upgrade:` handshake may buffer, block, or silently close the connection. Explicit proxy configuration is required on most infrastructure. (L08 covers this in depth.)
- **Stateful on the server.** The server must hold connection state per socket: file descriptor, read/write buffers, authentication context. This shapes horizontal scaling. (L09 covers this in depth.)
- **Mature ecosystem.** WebSockets have near-universal browser support and a rich library ecosystem. They are the right choice for bidirectional, low-latency communication — just not for everything.

### HTTP/2 and HTTP/3 as Transport Context

It is important to distinguish between HTTP/2-3 *as a transport substrate* for existing protocols, and HTTP/2-3 *as a replacement for WebSockets*.

**HTTP/2 multiplexing** solves a different problem than WebSockets. HTTP/2 multiplexes independent request/response pairs over a single connection. Each is still a request followed by a response — the directionality model does not change. SSE over HTTP/2 works very well (one stream among many), but WebSockets still require the upgrade dance even on HTTP/2.

**Head-of-line blocking.** HTTP/2 eliminates application-level HOL blocking (no more sequential request queuing) but retains TCP-level HOL blocking: a single dropped packet stalls all 100 streams on that TCP connection until the packet is retransmitted. On a reliable LAN this is negligible. On a mobile network with 2% packet loss, it can add tens of milliseconds of latency that compounds across streams.

**HTTP/3 and QUIC** replace TCP with QUIC, a UDP-based transport that implements reliability, ordering, and flow control independently *per stream*. When packet #42 is lost on a QUIC connection carrying 100 streams, only the stream that owned that packet stalls. The other 99 continue flowing immediately. This is a genuine latency improvement in lossy network conditions — mobile, satellite, congested Wi-Fi. HTTP/3 also merges the transport and cryptographic handshakes, reducing connection setup to 1 RTT (and 0-RTT for resumed connections).

Neither HTTP/2 nor HTTP/3 by themselves give you bidirectional push in the WebSocket sense. They improve the transport layer under existing HTTP patterns.

### WebTransport

WebTransport is a browser API — and a protocol — that runs over HTTP/3 (QUIC) and exposes the full power of QUIC streams to web applications. A single WebTransport session can carry:

- **Reliable bidirectional streams** (`WebTransportBidirectionalStream`): ordered, reliable delivery in both directions, like a WebSocket but without TCP's HOL blocking.
- **Reliable unidirectional streams** (`WebTransportSendStream` / `WebTransportReceiveStream`): for one-way flows.
- **Unreliable datagrams** (`WebTransportDatagramDuplexStream`): sent best-effort with no ordering guarantee and no retransmission. Dropped if the network drops them.

The unreliable datagram is the capability that has no equivalent in WebSockets or SSE. It enables patterns like:

- Game state updates where stale state is worse than no state — send position 60 times per second, lose a few frames, never wait for retransmits.
- Voice/video synchronization metadata where a missed frame is better discarded than delivered late.
- Sensor telemetry at very high frequency where dropped points are acceptable but latency spikes are not.

**Current support status.** As of early 2026, WebTransport has crossed into Baseline status — Chrome, Edge, Firefox, and Safari all ship it. The W3C specification is in Candidate Recommendation. The underlying IETF protocol specifications are still maturing. Always verify current browser support against caniuse.com or MDN before shipping to production.

**Operational reality.** WebTransport requires HTTP/3, which requires QUIC, which requires UDP on port 443. Many corporate networks, older firewalls, and some CDN edge nodes still block UDP or lack QUIC support. You must implement a fallback strategy. WebTransport is currently most appropriate for specialized high-performance applications — gaming, real-time media — where the developer controls or can detect network conditions. For general-purpose bidirectional communication, WebSockets remain operationally safer.

---

## The Default Heuristic

Before reaching for a transport, answer two questions:

1. **Who sends data — server only, or both sides?**
2. **What does the latency budget look like, and what is the penalty for missing a message?**

```
Server → Client only?
    YES → Use SSE (unless you need sub-10ms or datagrams → then WebTransport)
    NO (both directions) →
        Need unreliable datagrams or multiple independent streams?
            YES → WebTransport (verify network supports QUIC/UDP)
            NO  → WebSocket
        Cannot get WebSocket or SSE through infrastructure?
            → Long Polling as last resort
```

Polling (short-interval repeated requests) is almost never the right answer for new systems. Use it only when forced to by a constraint you cannot change — a third-party API that does not push, a platform that blocks both upgrade headers and streaming responses.

```mermaid
flowchart TD
    A["Who sends data?"] -->|Server only| B{"Need sub-10ms<br/>or datagrams?"}
    B -->|Yes| C["WebTransport"]
    B -->|No| D["SSE"]
    A -->|Both directions| E{"Need unreliable datagrams<br/>or multiple independent streams?"}
    E -->|Yes| F["WebTransport<br/>(verify QUIC/UDP support)"]
    E -->|No| G{"Can WebSocket reach<br/>through the infrastructure?"}
    G -->|No| H["Long Polling (last resort)"]
    G -->|Yes| I["WebSocket"]
```
*The same heuristic as the ASCII tree above, laid out as an explicit decision path.*

---

## The Workflow (copy this)

Use this checklist every time you are about to reach for a transport.

**Step 1 — Characterize the data flow.**

Write down which direction data flows:
- Server pushes to client (price ticks, notifications, log tails): SSE candidate.
- Client sends to server and server responds (REST-style but real-time): HTTP/2 streaming response.
- Both sides push at any time, frequently: WebSocket candidate.
- Both sides push at high frequency with loss tolerance: WebTransport candidate.

**Step 2 — Audit the latency requirement.**

- Is > 500ms acceptable? Long polling works fine.
- Is 50-500ms acceptable with no loss tolerance? SSE or WebSocket.
- Is < 50ms required or is loss preferable to latency? WebSocket or WebTransport.

**Step 3 — Audit the infrastructure.**

Ask these questions about every environment the app must reach:
- Does Nginx/HAProxy/your CDN allow WebSocket `Upgrade:` headers? (If not: SSE or long polling.)
- Does the network allow outbound UDP/QUIC? (If not: WebTransport is unavailable.)
- Are you behind a corporate proxy that buffers responses? (Chunked SSE may be buffered: test it. Long polling may be required.)
- What is your proxy's idle timeout? (Affects heartbeat strategy — see L05 and L08.)

**Step 4 — Estimate operational cost.**

- WebSockets require stateful server-side connection management. Every connected client holds a file descriptor and memory. This shapes your scaling strategy (L09).
- SSE connections are also stateful (an open HTTP response) but are structurally simpler: reads are separate from writes, so you can scale read endpoints and write endpoints independently.
- Long polling is stateless between requests. Your server only holds a connection while waiting for data. Operationally the simplest, latency aside.

**Step 5 — Decide and document.**

Write one paragraph in your design doc:

> "We chose [transport] because [directionality requirement]. We ruled out [alternative] because [constraint]. The operational cost is [X connections per node]. Our fallback if [condition] is [Y]."

This forces the decision to be conscious and reviewable rather than reflexive.

---

## Produce the Artifact

Below is the decision matrix this lesson is built to produce. Fill in the "My scenario" column for your actual use case.

---

### Transport Decision Matrix

| Scenario | Transport | Directionality | Latency | Proxy-friendliness | Operational cost | Notes |
|---|---|---|---|---|---|---|
| **Stock price feed** | SSE | Server → Client | Medium (50-200ms fine) | Excellent (plain HTTP) | Low — stateless write path | HTTP/2 multiplexes many feeds; `Last-Event-ID` handles reconnect |
| **Browser-based chat** | WebSocket | Bidirectional | Low (< 100ms) | Good (needs Upgrade config) | Medium — one FD per user | Scale with sticky sessions or backplane (L09) |
| **Presence / "who's online"** | SSE or WebSocket | Server → Client primary; occasional client-to-server via POST | Medium | SSE preferred for simplicity | Low to medium | Client sends heartbeat via separate XHR; server pushes presence changes |
| **Live multiplayer game state** | WebSocket (reliable) or WebTransport (lossy ok) | Bidirectional, high-frequency | Very low (< 30ms) | WebTransport needs QUIC/UDP | High — many small messages per second | WebTransport datagrams for position; WebSocket for reliable events (kills, scores) |
| **Sensor telemetry ingest** | WebSocket or HTTP/2 streaming | Client → Server primary | Low to medium | Good | Medium — many concurrent ingest connections | SSE is backwards here (wrong direction); consider MQTT for IoT specifically |
| **Notification / alert push** | SSE | Server → Client | Medium | Excellent | Low | SSE reconnection + `Last-Event-ID` is purpose-built for this |
| **Log / event tail** | SSE | Server → Client | Medium | Excellent | Low | Chunked HTTP streaming; SSE handles reconnect cleanly |
| **Collaborative document editing** | WebSocket | Bidirectional | Low | Good | Medium-High — rich server state per session | OT/CRDT state sits on server; WebSocket is the right socket-shaped primitive |
| **High-frequency financial data (sub-10ms)** | WebTransport | Bidirectional | Very low | Poor (needs QUIC/UDP) | High — specialized infra | Only if network allows UDP; fallback to WebSocket required |
| **Legacy / hostile proxy environment** | Long Polling | Request/response | High (poll interval + RTT) | Excellent | Low (stateless between polls) | Last resort only |

**My scenario:**

| Dimension | Answer |
|---|---|
| What data flows and in which direction? | ___ |
| Latency budget? | ___ |
| Loss acceptable? | ___ |
| Infrastructure allows WebSocket Upgrade? | ___ |
| Infrastructure allows UDP/QUIC? | ___ |
| Transport chosen | ___ |
| Fallback transport | ___ |
| Justification (1 sentence) | ___ |

---

## Pitfalls

**Pitfall 1 — Using WebSockets for server-push-only workloads.**

If the server pushes data and the client only listens, a WebSocket is unnecessary complexity. You pay for stateful bidirectional connection management on every server node, you need to configure proxy upgrades, and you gain nothing over SSE. Replace with SSE unless you have a concrete reason for the bidirectional channel.

*Fix:* Ask "does the client need to send anything other than the initial request?" If no: SSE.

---

**Pitfall 2 — Ignoring HTTP/2's effect on SSE connection limits.**

Under HTTP/1.1, a browser opened at most six connections per origin. An SSE connection consumed one permanently, leaving five for everything else. This was a real problem that led teams to avoid SSE. Under HTTP/2, all streams share a single connection, so this limit disappears. If your SSE deployment is on HTTP/1.1 only, the concern is valid; if you are on HTTP/2 (which almost all modern deployments are), it is not.

*Fix:* Check your server and CDN configuration. If HTTP/2 is available, SSE's old connection-limit argument is obsolete.

---

**Pitfall 3 — Deploying WebTransport without a QUIC fallback.**

WebTransport runs over HTTP/3, which requires QUIC, which requires UDP. A surprising number of enterprise networks, some cloud load balancers, and legacy firewall rules block UDP on port 443. A WebTransport-only deployment will silently fail for a meaningful percentage of users. Always check current browser support figures (MDN, caniuse.com) and implement WebSocket as a fallback.

*Fix:* Feature-detect WebTransport at runtime (`if ('WebTransport' in window) { ... }`) and fall back to WebSocket automatically.

---

**Pitfall 4 — Assuming SSE handles binary data well.**

SSE is a text protocol. Events are UTF-8 strings. If you need to stream binary data (audio, video frames, encoded sensor readings), you must base64-encode it, which adds ~33% overhead and encoding/decoding cost on both ends.

*Fix:* For binary streams, use WebSockets (which support binary frames natively) or WebTransport (which has binary stream support). Alternatively, serve the binary data via ordinary HTTP range requests triggered by SSE notifications.

---

**Pitfall 5 — Using polling when you mean long polling when you mean SSE.**

There are three distinct patterns here that get conflated:
- **Polling:** Client requests repeatedly on an interval, regardless of whether the server has data.
- **Long polling:** Client requests, server holds until data is available or timeout fires.
- **SSE:** Server holds a single response open indefinitely and streams events as they occur.

Polling wastes resources proportional to frequency. Long polling is better but re-establishes the connection repeatedly. SSE keeps one connection and events flow continuously. Choosing "polling" when you meant "SSE" is a common over-simplification that results in unnecessary load.

*Fix:* Default to SSE for any server-push scenario. Use long polling only when SSE is blocked. Never use interval polling for latency-sensitive data.

---

**Pitfall 6 — Forgetting that WebSocket and SSE connections are both stateful.**

SSE feels "more REST-like" than WebSockets, and engineers sometimes assume it scales like stateless HTTP. It does not: each SSE client holds an open HTTP response on a server goroutine/thread/event-loop slot. The connection count per node still caps out. SSE is easier to scale (read path and write path can be separated) but it is not free.

*Fix:* Model connection count as a capacity metric, not just CPU and memory. See L09 for the fan-out and horizontal scaling strategies that apply to both WebSocket and SSE.

---

**Pitfall 7 — Treating HTTP/2 server push as a real-time mechanism.**

HTTP/2 server push was a feature that allowed servers to proactively send resources (CSS, JS files) to the browser before the browser requested them, as a page-load optimization. It is not a general-purpose real-time messaging mechanism. It was removed from Chrome and deprecated in practice because the use cases were narrow and cache invalidation was complex. Do not confuse it with SSE or WebSockets.

*Fix:* For real-time server-to-client messaging, use SSE. For page load optimization, use resource hints (`<link rel="preload">`) instead of HTTP/2 server push.

---

## Terms Used

- **Long polling** — A pattern where the client issues an HTTP request and the server holds it open until data is available or a timeout expires, then the client immediately re-requests. Works through any proxy; high per-message latency.

- **Server-Sent Events (SSE)** — A browser-native API (`EventSource`) and protocol (`text/event-stream`) for server-to-client streaming over a single long-lived HTTP response. Includes built-in reconnection and event ID tracking.

- **`EventSource`** — The browser API for consuming SSE streams. Fires `message`, `open`, and `error` events. Reconnects automatically.

- **`Last-Event-ID`** — An HTTP request header that the browser sends on SSE reconnect, containing the `id` of the last successfully received event. Allows the server to replay missed events.

- **WebSocket** — A bidirectional, full-duplex protocol running over a single TCP connection, established via HTTP upgrade. Both sides can send frames at any time.

- **HTTP/2 multiplexing** — The ability for HTTP/2 to carry multiple independent request/response streams over a single TCP connection, eliminating the need for multiple connections and request queuing.

- **HTTP/2 server push** — A deprecated HTTP/2 feature allowing servers to proactively send resources before the browser requests them. Not a real-time messaging mechanism. Largely removed in practice.

- **Head-of-line (HOL) blocking** — When a single lost or delayed packet prevents subsequent data from being delivered to the application, even if the subsequent data has already arrived. HTTP/2 over TCP has HOL blocking at the TCP layer. HTTP/3 over QUIC eliminates it at the stream level.

- **QUIC** — A UDP-based transport protocol that implements reliability, ordering, congestion control, and TLS per-stream. The foundation of HTTP/3. Eliminates TCP-level HOL blocking across streams.

- **HTTP/3** — The third major version of HTTP, running over QUIC instead of TCP. Reduces connection setup latency and eliminates inter-stream HOL blocking.

- **WebTransport** — A browser API and protocol running over HTTP/3 (QUIC) that exposes multiple reliable bidirectional/unidirectional streams and unreliable datagrams in a single session.

- **WebTransport datagram** — An unreliable, unordered message sent via WebTransport. If dropped by the network, it is not retransmitted. Used for high-frequency data where staleness is worse than loss.

- **Baseline (web feature)** — A designation by the W3C/browser vendors indicating a feature is now supported across all major browsers (Chrome, Edge, Firefox, Safari) and can be used without polyfills for the latest versions. WebTransport reached Baseline in early 2026.

- **Proxy-friendliness** — The degree to which a transport protocol passes through intermediate HTTP proxies, load balancers, and firewalls without special configuration. SSE is highly proxy-friendly; WebSockets require Upgrade header support; WebTransport requires UDP/QUIC passthrough.

- **Directionality** — Whether a transport carries data from server to client only (unidirectional), client to server only, or both ways simultaneously (bidirectional). The primary axis for choosing a transport.

---

## Going Deeper

**Read next:**
- MDN's WebTransport API documentation — especially the `datagrams` section — to understand what the bidirectional stream and datagram APIs actually look like in code. Always read the current MDN page rather than relying on summaries; the spec matured fast in 2025-2026.
- The IETF drafts for the WebTransport over HTTP/3 protocol (search "draft-ietf-webtrans-http3") to understand the protocol-level framing and session establishment.
- The Ably and RxDB comparison articles (linked in the sources) for production-oriented perspectives on when SSE and WebSockets actually differ under load.

**Practice:**
1. Build a stock ticker page. First with polling (set a 2-second interval), then refactor to SSE using `EventSource`. Measure the difference in request count and server load in your browser's Network tab.
2. Build a minimal chat room. Implement it with SSE for delivery and plain POST for sending. Then refactor to WebSocket. Compare the server-side code complexity.
3. If you have Chrome and a local QUIC-capable server (or use a hosted demo), open the WebTransport API in the browser console and send a datagram. Observe what happens when you drop the network briefly.

**Bridge to L07 — Backpressure and Flow Control:**

Now that you can choose the right transport, the next question is what happens when you send faster than the other side can receive. WebSockets give you a single buffered pipe; SSE gives you a streaming HTTP response buffer; WebTransport gives you per-stream and per-datagram send queues. In all cases, if the sender outpaces the receiver, buffers grow — and eventually the server crashes or drops connections. L07 covers how to detect that your send buffer is growing, choose a flow-control policy (drop, queue, backpressure), and design a system that stays stable under load rather than degrading silently.
