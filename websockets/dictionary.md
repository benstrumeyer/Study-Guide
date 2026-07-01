---
tags: [websockets, networking, protocols, glossary]
---

# WebSockets — The Protocol and Production Use: Dictionary

An exhaustive, alphabetically-sorted glossary of every significant term of art in the WebSocket ecosystem. Each entry is defined plainly and precisely; examples and analogies are provided where they sharpen intuition.

---

## A

**At-least-once delivery**
A delivery guarantee in which a message is transmitted until the receiver acknowledges it, meaning the receiver may process the same message more than once under failure conditions. Because WebSockets provide no built-in acknowledgement layer, at-least-once semantics must be implemented at the application level — typically by assigning sequence numbers, persisting unacknowledged messages, and replaying them after reconnection.

---

## B

**Backpressure**
The condition that arises when a producer sends data faster than a consumer can process it, causing a queue to grow unboundedly. In WebSocket servers, backpressure manifests when a slow client cannot drain the send buffer as fast as the application writes to it; the correct response is to stop writing until the buffer falls below a threshold rather than continuing to enqueue bytes.

**Binary frame**
A WebSocket data frame with opcode `0x2`, carrying an arbitrary sequence of bytes with no encoding implied. Use binary frames when sending structured data (Protocol Buffers, MessagePack, raw audio/video) to avoid the UTF-8 validation overhead imposed on text frames.

**bufferedAmount**
A read-only property on the browser `WebSocket` object that reports the number of bytes currently enqueued for transmission but not yet sent to the network. Polling `bufferedAmount` before each `send()` call is the standard browser-side backpressure technique — if the value is large, the application should pause and retry later rather than continuing to enqueue data.

---

## C

**Client masking**
The requirement — mandated by RFC 6455 — that every frame sent from a WebSocket client to a server must be XOR-masked with a randomly chosen 32-bit masking key. The key is prepended to the payload in the frame header, and the server unmasks before processing. Masking was introduced to defeat cache-poisoning attacks that could exploit transparent HTTP proxies that misinterpret WebSocket framing as HTTP responses; servers must close the connection if they receive an unmasked client frame.

**CloseEvent**
The DOM event object delivered to a WebSocket's `onclose` handler when a connection ends. It carries three fields: `code` (a numeric close code), `reason` (a human-readable UTF-8 string, up to 123 bytes), and `wasClean` (a boolean indicating whether the closing handshake completed normally rather than being cut by the network).

**Close code**
A 16-bit unsigned integer sent in the payload of a close frame to indicate why the connection is ending. RFC 6455 Section 7.4 defines the standard ranges: 1000 (normal closure), 1001 (going away — e.g., browser tab closed or server shutting down), 1002 (protocol error), 1003 (unsupported data type), 1006 (abnormal closure — never sent on the wire; generated locally when no close frame was received), 1007 (invalid frame payload data), 1008 (policy violation), 1009 (message too large), 1011 (unexpected server error). Codes 4000–4999 are reserved for application-defined use.

**Closing handshake**
The orderly four-step shutdown sequence defined in RFC 6455: (1) one side sends a close frame with an optional code and reason; (2) the other side, upon receiving it, sends its own close frame in reply; (3) the side that initiated the close then closes the underlying TCP connection. This ensures both peers know the connection ended intentionally and prevents data loss from in-flight messages. A missing closing handshake (e.g., due to network failure) results in close code 1006.

**Connection draining**
The process of gracefully shutting down a server by stopping it from accepting new WebSocket connections while allowing existing connections to finish naturally before the process exits. Essential during rolling deploys: the load balancer is told to stop routing new connections to the instance, existing clients either disconnect voluntarily (prompted by a server-initiated close frame) or are given a timeout after which they are forcibly terminated.

**Continuation frame**
A WebSocket frame with opcode `0x0`, used to deliver subsequent fragments of a message that was begun with a text or binary frame. The final fragment has the FIN bit set to 1. Intermediate control frames (ping/pong/close) may be interleaved between continuation frames; data frames from a different message may not.

**Context takeover**
In the `permessage-deflate` extension, the practice of reusing the LZ77 sliding window compression context across consecutive messages rather than resetting it at message boundaries. Context takeover significantly improves compression ratios for repetitive traffic (e.g., JSON telemetry with predictable field names) but increases memory usage and creates the CRIME/BREACH vulnerability surface. It can be disabled per-direction with the `server_no_context_takeover` or `client_no_context_takeover` extension parameters.

**CRIME / BREACH**
A class of compression-oracle attacks against encrypted connections. CRIME (Compression Ratio Info-leak Made Easy) exploits TLS-level compression; BREACH exploits HTTP-level compression. Both rely on the attacker being able to inject chosen plaintext adjacent to a secret and observe the compressed ciphertext length — if compression shrinks more when plaintext matches the secret, the secret leaks bit by bit. `permessage-deflate` with context takeover creates an analogous risk when an attacker can influence message content: RFC 7692 Section 8 requires implementors to assess this risk and notes that disabling context takeover (at a compression ratio cost) eliminates it.

**Cross-Site WebSocket Hijacking (CSWSH)**
A CSRF-style attack against WebSocket endpoints. Because the browser automatically attaches session cookies to the upgrade HTTP request, a malicious page on a different origin can open a WebSocket connection to a victim's authenticated endpoint and communicate as the victim — the Same-Origin Policy does not block cross-origin WebSocket connections the way it blocks cross-origin XHR. The defence is to validate the `Origin` header on the server during the upgrade handshake and reject origins not on an allowlist.

---

## D

**Data frame**
A WebSocket frame that carries application payload — either a text frame (opcode `0x1`) or a binary frame (opcode `0x2`). Contrasted with control frames (ping, pong, close), which carry protocol-level metadata and are subject to different size and fragmentation rules.

---

## E

**Exponential backoff**
A reconnection strategy in which each successive connection attempt after a failure waits twice as long as the previous attempt (e.g., 1 s, 2 s, 4 s, 8 s…) up to a configured maximum. This prevents a restarting server from being immediately re-overwhelmed by all clients reconnecting at once. Almost always combined with jitter to further spread reconnection attempts.

---

## F

**Fan-out**
The act of delivering one incoming message to many connected subscribers. In a WebSocket server this is the central operation of any pub/sub or broadcast system: a single write from one client (or from an internal event) triggers one `send()` per subscribed connection. At scale, fan-out is expensive — sending to 100,000 connections is 100,000 syscalls — and is typically offloaded to a dedicated pub/sub backplane.

**File descriptor limit**
The operating-system cap on the number of open file handles a process may hold simultaneously. On Linux each WebSocket connection consumes one file descriptor (the underlying TCP socket). The default per-process limit is typically 1,024; production WebSocket servers must raise it (via `ulimit -n` or `LimitNOFILE` in systemd) to match expected concurrency. At scale, other bottlenecks (memory, CPU, kernel networking parameters) often bind before the file descriptor ceiling; check current OS tuning guides for recommended values.

**FIN bit**
A single bit in the first byte of a WebSocket frame header that indicates whether this frame is the final fragment of a message. When FIN = 1 on a text or binary frame, the message is complete in that one frame (unfragmented). When FIN = 0, the message continues with one or more continuation frames; the last continuation frame has FIN = 1.

**Flow control**
Mechanisms that prevent a fast sender from overwhelming a slow receiver. TCP provides flow control at the transport layer via the receive window, but this operates below the WebSocket layer. At the application layer, WebSocket has no built-in flow control: the sender must infer receiver capacity indirectly (e.g., via `bufferedAmount` in browsers, or write-callback signals in server libraries) and self-throttle.

**Fragmentation**
The splitting of a single logical WebSocket message across multiple frames. The first frame carries the appropriate opcode (text or binary) with FIN = 0; subsequent frames carry opcode `0x0` (continuation) until the final fragment sets FIN = 1. Fragmentation allows streaming large payloads without buffering the entire message before sending, and allows control frames to be interleaved in long transfers.

**Frame**
The fundamental unit of data in the WebSocket wire format. Each frame contains a small header (2–10 bytes) followed by payload. The header encodes: the FIN bit, three reserved extension bits (RSV1–RSV3), the opcode (4 bits), the MASK bit, and the payload length (7 bits, extended to 16 or 64 bits for large payloads). Optionally, a 4-byte masking key follows before the payload data. Think of frames as the "envelopes" that carry either application data or protocol signals.

**Full-duplex**
A communication mode in which both parties can send data simultaneously and independently, without taking turns. WebSocket is full-duplex over a single TCP connection — the server can push data to the client at any time without the client having asked for it, and the client can send to the server at the same time the server is sending to the client. This distinguishes WebSocket from HTTP/1.1 request-response (half-duplex) and from Server-Sent Events (server-to-client only).

---

## H

**Head-of-line blocking**
A queueing problem in which a large or slow message at the front of a queue prevents all subsequent messages from being delivered, even if they are small and ready. Within a single WebSocket connection over TCP, a large binary frame blocks smaller control or data frames behind it (TCP itself is ordered). HTTP/2 multiplexing avoids this across different streams, but WebSocket over HTTP/1.1 is always subject to it; WebTransport over QUIC eliminates it entirely by multiplexing at the QUIC layer.

**Heartbeat**
A periodic ping/pong exchange used to verify that a connection is still alive and to reset intermediate-device idle timers. Without heartbeats, NAT devices, load balancers, and firewalls that impose idle-connection timeouts will silently drop a connection, leaving both endpoints unaware for an extended period. A common production pattern is for the server to send a ping every 20–30 seconds; if no pong is received within a reasonable window, the connection is considered dead and closed.

**HTTP Upgrade**
The HTTP/1.1 mechanism (defined in RFC 7230) by which a client requests that the server switch the current connection to a different protocol. A WebSocket handshake starts as an ordinary HTTP/1.1 GET request with `Connection: Upgrade` and `Upgrade: websocket` headers; if the server agrees, it responds with `101 Switching Protocols` and the connection is thereafter governed entirely by the WebSocket framing protocol.

**HTTP/2**
The second major version of HTTP (RFC 9113), which introduces binary framing, header compression (HPACK), and multiplexing of many logical streams over a single TCP connection. WebSocket can run over HTTP/2 via RFC 8441 (Extended CONNECT), allowing multiple WebSocket connections to share one TCP connection — particularly valuable in browser environments that cap HTTP/1.1 connections per host. RFC 8441 support is available in modern browsers and some servers, but HTTP/1.1 tunneling remains more widely deployed as of 2026.

**HTTP/3**
The third major version of HTTP (RFC 9114), which runs over QUIC instead of TCP. WebSocket over HTTP/3 is defined in RFC 9220 (published 2022) but as of early 2026 has not yet shipped in major browsers or web servers; use HTTP/2 or HTTP/1.1 WebSockets for broad production compatibility.

---

## I

**Idle timeout**
A configuration parameter on network devices, reverse proxies, and servers that closes a connection after it has carried no data for a specified duration. WebSocket connections that use long-lived but infrequent messaging are particularly vulnerable: a 60-second nginx `proxy_read_timeout`, for instance, will terminate a connection that sends no data for 60 seconds even if both endpoints consider it alive. The solution is application-level heartbeats that ensure some data flows before any relevant timeout expires.

**Idempotency**
The property of an operation such that applying it multiple times produces the same result as applying it once. In WebSocket messaging, idempotent message handlers allow safe at-least-once delivery: if a message is replayed after a disconnect/reconnect, the server can process it again without causing duplicate side-effects (e.g., by checking that a sequence number has not already been processed).

---

## J

**Jitter**
Deliberate randomness added to reconnection timers to prevent synchronized reconnection storms. Instead of retrying at exactly 4 seconds, a client might retry at `4 × rand(0.75, 1.25)` seconds. Combined with exponential backoff, jitter ensures that a fleet of clients disconnected simultaneously (e.g., by a server restart) will spread their reconnection attempts across a window rather than all hitting the server at the same instant.

---

## L

**Load balancer**
A network component that distributes incoming connections across a pool of backend servers. Because WebSocket connections are long-lived and stateful, a load balancer must either implement sticky sessions (so all frames of a connection reach the same backend) or the application must store shared session state externally (e.g., in Redis) so any backend can serve any connection. Layer-7 load balancers (nginx, HAProxy, AWS ALB) must be configured to proxy the HTTP Upgrade and keep the TCP connection open for the lifetime of the WebSocket session.

**Long-polling**
A workaround for HTTP's request-response model: the client sends a request, the server holds it open until it has something to push, then responds, and the client immediately issues another request. It simulates server push over plain HTTP but with significant overhead: each "push" requires a full HTTP round-trip, and the client and server must manage the request lifecycle carefully. Long-polling was the dominant real-time technique before WebSocket and Server-Sent Events matured and is now used only in environments that block WebSocket traffic.

---

## M

**MASK bit**
A single bit in the second byte of a WebSocket frame header. When set to 1, the frame payload is XOR-masked, and the 4-byte masking key immediately follows the length field. RFC 6455 requires the MASK bit to be 1 on all client-to-server frames and 0 on all server-to-client frames; a violation is a protocol error requiring connection closure.

---

## O

**Opcode**
A 4-bit field in the WebSocket frame header that identifies the frame's role. Defined opcodes: `0x0` continuation, `0x1` text, `0x2` binary, `0x3`–`0x7` reserved (non-control), `0x8` close, `0x9` ping, `0xA` pong, `0xB`–`0xF` reserved (control). Receiving an unknown opcode is a protocol error.

**Origin header**
An HTTP request header sent automatically by browsers on cross-origin requests, including WebSocket upgrade requests. It reports the scheme, hostname, and port of the page initiating the connection. Server-side WebSocket handlers should whitelist expected origins and reject others to prevent Cross-Site WebSocket Hijacking. Unlike cookies, the `Origin` header cannot be forged by JavaScript running in a browser.

---

## P

**`permessage-deflate`**
The WebSocket per-message compression extension defined in RFC 7692, registered under the name `permessage-deflate`. It applies DEFLATE compression (LZ77 + Huffman coding) to each message payload before framing, with optional context takeover across messages. Negotiated during the HTTP Upgrade handshake via `Sec-WebSocket-Extensions`; both endpoints must advertise and accept it. Extension parameters — `server_no_context_takeover`, `client_no_context_takeover`, `server_max_window_bits`, `client_max_window_bits` — let each side tune memory and security trade-offs independently.

**Ping / Pong**
A WebSocket control-frame pair used for connection liveness checking. A ping frame (opcode `0x9`) may carry up to 125 bytes of application data; the receiver must respond as soon as possible with a pong frame (opcode `0xA`) echoing that exact payload. Pong frames may also be sent unsolicited ("unidirectional heartbeat"). Both ping and pong are control frames and therefore must not exceed 125 bytes and must not be fragmented.

**Pub/sub backplane**
A message broker or shared data store (Redis Pub/Sub, NATS, Kafka, etc.) that decouples WebSocket servers in a multi-node cluster. When server A receives a message that should be delivered to a client connected to server B, it publishes the message to the backplane and server B's subscription delivers it to the client's connection. Without a backplane, WebSocket broadcast is limited to connections on the same process.

---

## Q

**QUIC**
A transport protocol developed by Google and standardised in RFC 9000, which provides multiplexed, encrypted streams over UDP. QUIC eliminates head-of-line blocking by treating each stream independently, and reduces connection establishment latency with 0-RTT or 1-RTT handshakes. HTTP/3 runs over QUIC; WebTransport also uses QUIC as its transport substrate.

---

## R

**Rate limiting**
Restricting how many WebSocket connections, upgrade requests, or messages a single client (identified by IP, token, or account) may initiate within a time window. Without rate limiting, a single misconfigured or malicious client can exhaust server resources. Rate limiting for WebSocket requires both handshake-time enforcement (cap new connections per second per IP) and per-connection enforcement (cap messages per second per connection).

**readyState**
A read-only property on the browser `WebSocket` object that reflects the current lifecycle phase of the connection as a numeric constant: `0` (`CONNECTING`) — the handshake is in progress; `1` (`OPEN`) — the connection is established and data can flow; `2` (`CLOSING`) — the closing handshake has been initiated; `3` (`CLOSED`) — the connection is fully closed. Calling `send()` in state `0` throws an exception; in states `2` or `3` the data is silently discarded.

**Reconnection**
The process by which a WebSocket client re-establishes a connection after an unexpected disconnection. WebSockets provide no automatic reconnection — it is the application's responsibility to detect the `onclose` event, wait (using exponential backoff with jitter), and open a new `WebSocket` object. After reconnecting, the client typically performs a state resync to recover any events it missed while disconnected.

**Reverse proxy**
A server that sits in front of one or more WebSocket backends, accepting client connections and forwarding them upstream. Nginx, HAProxy, Caddy, and Envoy are common choices. The reverse proxy must be configured to: pass the `Upgrade` and `Connection` headers verbatim, keep TCP connections open long-term (not close them after a brief timeout), and handle WebSocket-specific keep-alive behaviour. TLS termination is typically done at the reverse proxy, allowing unencrypted `ws://` between the proxy and backend.

**RFC 6455**
The IETF standard (published October 2011) that defines the WebSocket protocol. It specifies the HTTP Upgrade handshake, the binary framing format, all opcodes, masking requirements, fragmentation rules, the closing handshake, close codes, and security considerations. RFC 6455 is the normative reference for all WebSocket implementations.

**RFC 7692**
The IETF standard that defines compression extensions for WebSocket, most importantly the `permessage-deflate` extension. It specifies the negotiation mechanism, DEFLATE parameters, context takeover, and security considerations including CRIME/BREACH.

**Room / channel**
An application-level abstraction (not part of the WebSocket protocol itself) in which a set of connections is grouped under a named identifier so that messages can be broadcast to the group. WebSocket libraries such as Socket.IO, µWebSockets, and Ably implement rooms/channels on top of raw WebSocket connections, typically using a pub/sub backplane when the server is clustered.

---

## S

**Sec-WebSocket-Accept**
The HTTP response header sent by the server during the WebSocket opening handshake to confirm it understands the WebSocket protocol. Its value is computed by: concatenating the client's `Sec-WebSocket-Key` with the fixed GUID string `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`, computing the SHA-1 digest of the result, and base64-encoding the 20-byte digest. A client that receives a mismatched value must abort the connection.

**Sec-WebSocket-Key**
An HTTP request header sent by the client in the WebSocket upgrade request. Its value is a randomly generated 16-byte sequence encoded in base64. It is not a security secret — its purpose is to prevent accidental acceptance of the upgrade by a plain HTTP server and to allow the client to verify the server's `Sec-WebSocket-Accept` response. A new value must be generated for every connection attempt.

**Sec-WebSocket-Protocol**
An HTTP header used to negotiate application-level subprotocols during the opening handshake. The client sends a comma-separated list of protocols it supports (e.g., `chat, superchat`); the server responds with exactly one that it accepts, or omits the header if none match. If the server omits the header and the client requires a specific protocol, the client must close the connection. See also: subprotocol.

**Sec-WebSocket-Version**
An HTTP request header sent by the client indicating which version of the WebSocket protocol it supports. RFC 6455 defines version `13`, which is the only version in use today. If a server receives a version it does not support, it must respond with `400 Bad Request` and include a `Sec-WebSocket-Version` header listing acceptable versions.

**Send buffer**
The kernel or userspace queue that holds bytes enqueued by `send()` (or the equivalent server-side write call) that have not yet been transmitted over the network. When a receiver is slow, the send buffer grows; writing to a full buffer either blocks the calling thread or returns an error, depending on socket configuration. Monitoring send buffer occupancy is a key production signal for diagnosing slow consumers.

**Sequence number**
An integer attached to each message by the application layer to allow the receiver to detect gaps, duplicates, or reordering. WebSocket delivers messages in order over a single TCP connection without loss, so sequence numbers are not needed for in-session ordering. Their value appears at reconnection: a client that reconnects can tell the server the last sequence number it received, and the server can replay any missed messages.

**Server-Sent Events (SSE)**
A browser API and HTTP-based protocol (standardised in the HTML Living Standard) for unidirectional server-to-client streaming over a persistent HTTP connection. SSE is simpler than WebSocket for push-only scenarios (e.g., live feeds, LLM token streaming), includes built-in reconnection with `Last-Event-ID`, and works over HTTP/1.1, HTTP/2, and HTTP/3 without special proxy configuration. It cannot carry client-to-server data streams; a separate XHR or fetch is required for that direction.

**Session affinity**
A synonym for sticky session. See: sticky session.

**Slowloris**
A low-and-slow denial-of-service attack that exhausts a server's connection limit by opening many connections and keeping them alive with minimal traffic, consuming sockets without completing requests. Against WebSocket servers the analogous attack opens many upgrade handshakes slowly or holds connections open without sending frames. Defences include per-IP connection limits, handshake-completion timeouts, and idle-timeout enforcement.

**Slow consumer**
A WebSocket client that cannot process incoming messages as fast as the server sends them, causing the server's send buffer for that connection to grow. A well-behaved server monitors buffer occupancy and either drops messages, pauses production, or disconnects the client after a grace period. Ignoring slow consumers can cause memory exhaustion.

**State resync**
The process of reconciling a client's local state with the server's authoritative state after a reconnection. Because events are missed during a disconnect window, the client must request a snapshot or a diff since its last known sequence number. Designing a clean resync path is often the hardest part of building a reliable WebSocket application.

**Sticky session**
A load-balancing configuration in which a client is consistently routed to the same backend server for the life of its WebSocket connection (and ideally for subsequent reconnections). Common implementations use client IP hashing or a session cookie that encodes the backend identifier. IP-hash-based stickiness can fail when clients share a NAT IP or when they reconnect from a different network; cookie-based stickiness is more reliable but requires the client to preserve the cookie across reconnects.

**Subprotocol**
An application-level protocol layered on top of raw WebSocket framing, negotiated via `Sec-WebSocket-Protocol`. Examples include STOMP, MQTT-over-WebSocket, WAMP, and custom JSON/binary protocols. Subprotocols define message formats, request/response correlation, and error handling that WebSocket itself deliberately leaves unspecified. Registering a subprotocol identifier with IANA is recommended for widely deployed protocols.

---

## T

**Text frame**
A WebSocket data frame with opcode `0x1`, carrying a payload that must be valid UTF-8. The receiver must validate UTF-8 encoding and close the connection with code 1007 if it is invalid. Use text frames for JSON, XML, and human-readable protocols; use binary frames to avoid the validation overhead for structured binary data.

**Thundering herd**
The phenomenon in which a large number of clients simultaneously reconnect to a server (e.g., after a server restart or brief network outage), overwhelming it with concurrent connection attempts, TLS handshakes, and authentication requests at the same instant. Exponential backoff with jitter is the standard mitigation: by spreading reconnect times, the herd is diffused into a manageable stream.

**TLS (Transport Layer Security)**
The cryptographic protocol that provides confidentiality, integrity, and authentication for network connections. When WebSocket runs over TLS the connection is referred to as `wss://`. TLS is strongly recommended for all production WebSocket deployments: it prevents eavesdropping and man-in-the-middle attacks, and several `permessage-deflate` security concerns are mitigated when the attacker cannot observe ciphertext length. In practice TLS termination is usually performed by the reverse proxy.

---

## W

**WebSocket**
A full-duplex, bidirectional communication protocol over a single TCP connection, defined in RFC 6455. It begins as an HTTP/1.1 request that is upgraded to the WebSocket protocol, after which either endpoint can send framed messages at any time without the overhead of HTTP headers on each exchange. WebSocket is the standard choice for real-time applications requiring low-latency two-way communication: chat, collaborative editing, live dashboards, multiplayer games, and financial data feeds.

**WebTransport**
A browser API and protocol that enables bidirectional, multiplexed communication over QUIC (HTTP/3), specified by the W3C and IETF. WebTransport supports both reliable ordered streams (analogous to WebSocket) and unreliable datagrams (analogous to UDP), with no head-of-line blocking across streams. As of early 2026 it is production-ready in Chromium-based browsers but not yet universally supported; it is not a drop-in replacement for WebSocket today, but is the direction browser vendors are heading for latency-sensitive applications.

**`ws://`**
The URI scheme for an unencrypted WebSocket connection. The connection is established over plain TCP with no encryption. Not suitable for production Internet-facing deployments due to eavesdropping, tampering, and proxy-interference risks; use `wss://` instead. `ws://` is acceptable on localhost or within a trusted internal network.

**`wss://`**
The URI scheme for a WebSocket connection encrypted with TLS. Analogous to `https://` for HTTP. Browsers and most server libraries default to port 443 for `wss://` connections. TLS termination may be done by the WebSocket server itself or, more commonly, by a reverse proxy upstream of it.

---

## 1

**101 Switching Protocols**
The HTTP status code sent by the server to confirm acceptance of the WebSocket upgrade. After sending this response the server must not interpret any further bytes on the connection as HTTP; they are WebSocket frames. A response with any status other than 101 means the upgrade was rejected and the connection remains plain HTTP (or is closed).

---

## Appendix: Quick-Reference Relationships

| Term | Relation |
|---|---|
| RFC 6455 | Defines WebSocket protocol (frames, handshake, close codes) |
| RFC 7692 | Defines `permessage-deflate` compression extension |
| RFC 8441 | WebSocket over HTTP/2 (Extended CONNECT) |
| RFC 9220 | WebSocket over HTTP/3 |
| `ws://` / `wss://` | Plain / TLS-encrypted WebSocket URI schemes |
| `readyState` | Browser API: 0 CONNECTING, 1 OPEN, 2 CLOSING, 3 CLOSED |
| Close codes | 1000 normal · 1001 going away · 1006 abnormal (local-only) · 4000–4999 app-defined |
| CSWSH mitigation | Validate `Origin` header on server during upgrade |
| Backpressure signal | `bufferedAmount` (browser) / write-callback (server libs) |
| Multi-node scaling | Pub/sub backplane + sticky sessions or external session store |
