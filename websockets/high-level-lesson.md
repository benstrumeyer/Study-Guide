# WebSockets — The Protocol and Production Use

HTTP is a knock-and-wait protocol: the client asks, the server answers, and the exchange ends. That's elegant for browsing but a real liability for chat, live dashboards, multiplayer games, collaborative editors, or trading feeds — anything where the server needs to speak first. WebSockets replace the knock-and-wait loop with a single persistent, full-duplex TCP connection: once open, either side can send at any moment, at near-wire speed, with no polling overhead.

By the end of this lesson you will be able to: explain why WebSockets exist and drive the browser API through its full connection lifecycle; read the HTTP handshake that bootstraps a connection and decode raw frames off the wire; keep long-lived connections honest with heartbeats and close them cleanly; choose the right real-time transport for a given scenario instead of reflexively reaching for WebSockets; defend a server against a slow client backing up memory; get credentials onto a connection the browser API won't let you customize, and survive the gauntlet of proxies sitting between you and your users; scale a WebSocket service across many machines with a pub/sub backplane and design reconnection that survives a fleet-wide failure; and finally, architect and threat-model a million-connection system end to end.

**How to use this lesson.** The ten levels build strictly on each other — client API depends on the mental model from Level 1, framing depends on the handshake, scaling depends on backpressure and auth all being solved first. Read it top to bottom the first time. After that, treat it as a reference: jump to any level, and the "Prove it" line at the end of each section is a hands-on exercise you can actually go do to cement the concept.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Articulate the problem WebSockets solve and the two-way-pipe mental model |
| 2 | Beginner | Drive the browser `WebSocket` object through its full lifecycle |
| 3 | Novice | Read and verify the HTTP Upgrade handshake byte-for-byte |
| 4 | Novice | Decode RFC 6455 frames: opcodes, FIN, masking, fragmentation |
| 5 | Intermediate | Heartbeats, the close handshake, and permessage-deflate compression |
| 6 | Intermediate | Choose the right transport: WebSocket vs SSE vs polling vs WebTransport |
| 7 | Advanced | Detect and fix backpressure — the fast-producer/slow-consumer problem |
| 8 | Advanced | Authenticate connections and survive proxies, gateways, and idle timeouts |
| 9 | Expert | Scale horizontally: fan-out, sticky sessions, reconnection with jitter |
| 10 | Master | Architect a million-connection system under adversarial conditions |

---

## Level 1 · Beginner — What a WebSocket Actually Is

**Capability:** Articulate the core problem WebSockets solve, explain `ws://` vs `wss://`, name the client/server roles, and list canonical use cases with a defense of why polling loses.

**Concept cluster:** the HTTP request/response ceiling; short polling and long polling as pre-WebSocket workarounds; HTTP streaming/chunked transfer as a one-way approximation; the persistent full-duplex mental model; `ws://` vs `wss://`; client, server, frame, and message as vocabulary.

**Teaching**

Every HTTP transaction follows the same shape: client opens (or reuses) a connection, sends a request, server sends exactly one response, and the server then forgets the client. HTTP/1.1's `keep-alive` let you reuse the socket, and HTTP/2 let you multiplex several exchanges on it — but the model itself never changed. The server cannot speak until spoken to.

Three pre-WebSocket workarounds existed to fake push, and understanding why each falls short is what motivates the protocol. **Short polling**: the client asks "anything new?" on a timer. Most polls come back empty, yet every poll still pays full HTTP overhead (headers, TCP/TLS negotiation if the connection isn't kept warm) — you burn bandwidth for silence, and your worst-case latency is the polling interval. **Long polling**: the client's request is held open by the server until there's something to say, then the client immediately reopens. This approaches real-time behavior but is operationally expensive — every "push" restarts the request lifecycle, and idle connections tie up threads or file descriptors just waiting. **HTTP streaming / chunked transfer**: the server never closes the response body and streams newline-delimited chunks (this is the mechanical basis of SSE, covered in Level 6). It solves server-to-client push cleanly, but the channel is still one-directional — the client can't talk back over it.

A WebSocket is the actual fix: a persistent, full-duplex channel over a single TCP connection, established by upgrading an ordinary HTTP/1.1 connection. "Full-duplex" means both parties can send simultaneously and independently — neither waits for the other. This is a genuinely different mode from HTTP's half-duplex turn-taking, and from SSE's server-only flow.

Mechanically, the bootstrap is deliberate: a WebSocket connection is *born* as a normal HTTP GET with an `Upgrade` header. If the server agrees, it replies `101 Switching Protocols`, and from that instant the TCP socket stops speaking HTTP and starts speaking the RFC 6455 (2011) binary framing format — a minimal envelope (as few as 2 bytes of header) versus HTTP's hundreds of bytes of headers per exchange. This design is why WebSockets traverse the exact same infrastructure HTTP already uses — ports 80/443, the same TLS termination, the same reverse proxies — as long as those proxies know to forward the `Upgrade` header (a recurring theme through Level 8).

URI schemes mirror HTTP's: `ws://` is unencrypted (like `http://`), `wss://` is TLS-wrapped (like `https://`). **Always use `wss://` in production.** `ws://` traffic is plaintext-readable by anyone on the path, and browsers increasingly block mixed-content `ws://` from `https://` pages. A `wss://` connection on port 443 is indistinguishable from ordinary HTTPS traffic to most firewalls — one reason WebSockets survive in restrictive corporate networks where exotic protocols get blocked.

Vocabulary that recurs throughout this lesson: the **client** initiates the connection (sends the HTTP upgrade); the **server** accepts it and holds state for every open socket; a **frame** is the smallest unit on the wire (you rarely touch these directly — libraries assemble/disassemble them); a **message** is the logical, application-level unit your code actually works with — one or more frames reassembled. Canonical use cases: chat, live dashboards, multiplayer games, collaborative editing, financial ticks — all cases where the server must push at arbitrary moments and where polling's latency/waste tradeoff is unacceptable. A last calibration point worth internalizing early: WebSocket connections are **stateful and per-node** — a socket lives on one specific server process, unlike a stateless HTTP API. This constraint quietly drives everything from Level 7 onward.

**Prove it:** Open DevTools, connect to a public echo server, send a message, read it back — then explain in plain English why polling would have been worse for that exchange.

---

## Level 2 · Beginner — Driving the Client API and Connection Lifecycle

**Capability:** Open a connection, wire the four lifecycle events, send/receive text and binary, and read close codes to distinguish a clean shutdown from a silent failure.

**Concept cluster:** the `WebSocket` constructor and subprotocol negotiation; the four `readyState` values; the four lifecycle events (`open`, `message`, `error`, `close`); sending strings vs. `ArrayBuffer`/`Blob`; `binaryType`; `bufferedAmount`; `close(code, reason)` and the `CloseEvent`.

**Teaching**

`new WebSocket(url, protocols)` returns immediately and begins the upgrade in the background — the object is *not* connected yet. It tracks a one-way state machine via `readyState`: `CONNECTING` (0) → `OPEN` (1) → `CLOSING` (2) → `CLOSED` (3). It can only move forward; a closed socket must be replaced with a new object, never reopened. Four events map onto these transitions. `open` fires on the 0→1 transition and is the *gate*: calling `send()` before it fires throws `InvalidStateError`. The fix pattern is either to queue messages and flush them in `open`, or to guard every send with `readyState === WebSocket.OPEN`. `message` fires per complete, reassembled message — a `MessageEvent` whose `.data` is a `string` (text was sent) or an `ArrayBuffer`/`Blob` (binary was sent, depending on `binaryType`). `error` fires when something breaks, but the spec deliberately starves it of detail for security reasons (leaking why a private server rejected you would itself be a leak) — treat it as "something happened," and do your real diagnosis in `close`, which almost always follows immediately. `close` delivers a `CloseEvent` with three fields you should always inspect: `wasClean` (did both sides exchange a proper close handshake?), `code` (why), and `reason` (an optional UTF-8 string, capped at 123 bytes — passing something longer throws `SyntaxError`).

Close codes matter for triage. `1000` (normal) and `1001` (going away — page navigated, server restarting) are deliberate, clean exits. `1006` (abnormal closure) is special: it is *synthesized locally by the browser* and never actually appears in a wire frame — it means the TCP connection just died with no close frame ever received (a network drop, a proxy silently killing an idle connection, a server crash). `1005` and `1015` are similarly synthetic API-only signals. The single most important diagnostic split is `wasClean: true` vs. `wasClean: false` — your reconnection logic (fully built out in Level 9) should treat them differently; a 1006 usually warrants a retry, a deliberate 1000 usually doesn't. Codes `4000–4999` are yours to define for application-specific meaning.

Sending accepts four shapes: `string` (UTF-8 text frame), `ArrayBuffer`, `ArrayBufferView` (e.g. `Uint8Array`), or `Blob` (all become binary frames). The mirror-image property `binaryType` controls how *incoming* binary is delivered: `"blob"` (default, memory-efficient for pass-through data) or `"arraybuffer"` (synchronous byte access — better when you're parsing a structured binary protocol). Set it before messages start arriving; there's no runtime cost either way.

`bufferedAmount` is a read-only byte count of what you've queued via `send()` but hasn't hit the network yet. It's your first exposure to backpressure — a value that keeps growing across calls means you're outpacing what the connection can drain (Level 7 builds the full policy around this signal).

Subprotocols are negotiated, not enforced: the constructor's second argument lists protocol names you're willing to speak (e.g. `["graphql-ws", "v1.chat"]`), sent via the `Sec-WebSocket-Protocol` header; the server picks at most one and echoes it back, available afterward as `ws.protocol` (empty string if nothing matched). WebSocket itself doesn't police what you actually send over a negotiated subprotocol — it's purely an application-level handshake-time agreement.

**Prove it:** Build a tiny chat page that visibly tracks `readyState`, renders incoming/outgoing messages, and prints the close code, reason, and `wasClean` flag when the connection drops.

---

## Level 3 · Novice — The HTTP Upgrade Handshake

**Capability:** Walk the upgrade byte-for-byte — every required client and server header — and hand-verify `Sec-WebSocket-Accept` from the client key and the RFC 6455 GUID.

**Concept cluster:** the five required client headers; the four required server headers; the `Sec-WebSocket-Accept` derivation algorithm; the magic GUID; optional negotiation headers (`Sec-WebSocket-Protocol`, `Sec-WebSocket-Extensions`); why the handshake lives on HTTP/1.1 and ports 80/443; RFC 8441/9220 as the HTTP/2/3 paths.

**Teaching**

Think of it as a hotel concierge desk: you ask for a room (the HTTP GET), the concierge verifies you and hands you a keycard (the 101 response), and tells you the phone upstairs works differently from now on. The lobby (HTTP) was only ever needed to get you there.

Five client headers are mandatory. `Upgrade: websocket` names the target protocol. `Connection: Upgrade` tells every intermediary this is a hop-by-hop upgrade, not an end-to-end header — some proxies additionally want `Connection: keep-alive, Upgrade`. `Host` is the ordinary HTTP/1.1 requirement. `Sec-WebSocket-Key` is 16 random bytes, base64-encoded — critically, this is **not a security credential**; it's a nonce whose only job is to stop a plain HTTP server from accidentally answering 101 to a request it doesn't understand. `Sec-WebSocket-Version: 13` is the only version in force since RFC 6455 shipped; anything else gets rejected with `426 Upgrade Required`.

The server answers with exactly four headers: the status line `HTTP/1.1 101 Switching Protocols` (a `200 OK`, even with the right body, is *not* a valid handshake response — 101 is the only acceptable code), `Upgrade: websocket` and `Connection: Upgrade` echoed back, and `Sec-WebSocket-Accept` — the proof the server actually understood WebSocket.

The Accept computation is simple enough to do by hand and worth internalizing exactly: take the client's `Sec-WebSocket-Key` **in its literal base64-encoded form** (do not decode it first — this is the single most common hand-computation mistake), concatenate it with the fixed RFC 6455 magic GUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11` (a UUID chosen specifically so a non-WebSocket-aware server can't accidentally satisfy the check), SHA-1 hash the resulting string, and base64-encode the 20-byte digest. That's it — string concatenation, one hash, one encode. If you try this in a shell, use `echo -n` (or `printf`) rather than plain `echo`: a trailing newline silently changes the hash and is the classic "my hand-computed Accept doesn't match" bug.

Optional headers extend the negotiation: `Sec-WebSocket-Protocol` lets the client list application-level subprotocols in preference order; the server picks at most one or omits the header entirely (it must never return multiple — that's a protocol violation). `Sec-WebSocket-Extensions` negotiates protocol extensions, most commonly `permessage-deflate` (full treatment in Level 5).

The moment the 101 leaves the server, HTTP is over on that socket — both ends switch to speaking WebSocket framing (Level 4) directly, with no more headers per message. This is precisely why the handshake rides port 80/443: firewalls and proxies see an ordinary HTTP GET and let it through; new ports would mean new firewall rules everywhere. Note the boundary case: RFC 6455's `Upgrade` mechanism is HTTP/1.1-only. HTTP/2 has no `Upgrade` header at all; RFC 8441 defines an alternate bootstrap over HTTP/2's Extended CONNECT, and RFC 9220 extends that idea to HTTP/3/QUIC — but as of this writing HTTP/1.1 upgrade remains the dominant production path, so this lesson (and most tooling) focuses there.

**Prove it:** Capture a real handshake with `curl -v --http1.1`, label each required header, and verify the server's `Sec-WebSocket-Accept` value by hand from the client key plus the GUID.

---

## Level 4 · Novice — Framing, Fragmentation, and Control Frames

**Capability:** Decode a captured binary frame byte by byte — opcode, FIN, mask bit, payload length — and explain the asymmetry between client and server masking.

**Concept cluster:** the RFC 6455 frame header layout; data opcodes vs. control opcodes; the MASK bit and the proxy-poisoning threat it defends against; payload length sentinels (126/127); fragmentation rules and interleaving; control-frame size/fragmentation constraints; RSV bits and extensions.

**Teaching**

Every frame is an envelope: a compact header (as small as 2 bytes) answering four questions — what kind of thing is this (opcode), is this the last piece (FIN), has the payload been scrambled (MASK + key), and how many bytes follow (length field). Byte 0 holds FIN (bit 7), three RSV bits reserved for extensions like permessage-deflate (must be zero unless a negotiated extension claims them — a non-zero RSV bit you didn't negotiate is a protocol error), and a 4-bit opcode. Byte 1 holds MASK (bit 7) and a 7-bit length field that's a *hint*, not always the truth: 0–125 is the literal length; 126 means "read the next 2 bytes as a big-endian uint16 for the real length" (covers up to 65,535 bytes); 127 means "read the next 8 bytes as a uint64" (a theoretical ceiling near 9.2 exabytes — real implementations enforce far smaller limits). Getting the 126/127 sentinel handling wrong is the classic hand-rolled-parser bug: read the 7-bit value first, decide whether to consume extension bytes, *then* you know where the mask key and payload actually start.

Opcodes split into two families. Data frames carry application payload: `0x0` continuation, `0x1` text (must be valid UTF-8 — invalid encoding gets closed with 1007), `0x2` binary (no validation). Control frames carry protocol machinery: `0x8` close, `0x9` ping, `0xA` pong. `0x3–0x7` and `0xB–0xF` are reserved; receiving one is a protocol error.

Masking is the most commonly misunderstood mechanic — it is **not encryption**. The payload, once unmasked, is fully readable to anyone who has the frame, because the 4-byte masking key travels in plaintext right alongside it. Masking exists to defeat cache-poisoning attacks against proxies that predate WebSocket standardization: without it, an attacker could craft a payload that a transparent, non-WebSocket-aware proxy might mistake for a real cacheable HTTP response. Because the XOR key (`masked_byte[i] = original_byte[i] XOR key[i % 4]`) is fresh and unpredictable per frame, an attacker can't pre-craft content that survives masking and still looks like forgeable HTTP. The rule is absolute: **every client-to-server frame must be masked; every server-to-client frame must not be.** A server that receives an unmasked client frame must close with 1002; a client that receives a masked server frame must also close. This asymmetry exists because the injection threat runs specifically from client toward proxy-observed traffic — the reverse direction doesn't carry the same risk.

Fragmentation lets a message span multiple frames: the first carries the real opcode (text/binary) with FIN=0, middle frames carry opcode `0x0` (continuation) with FIN=0, and the last carries `0x0` with FIN=1 — concatenating payloads in order reconstructs the message. This matters for two reasons: streaming data of unknown total size without buffering it all first, and — more importantly — letting **control frames interleave into an in-flight fragmented message**. Data frames from a *different* message can never interleave (only one fragmented message per direction at a time), but ping/pong/close can slip between continuation frames so a heartbeat isn't stuck waiting behind a multi-megabyte upload. This is exactly why control frames have hard constraints: max 125 bytes payload, and they must never themselves be fragmented (FIN is always 1) — an implementation needs to process them immediately without buffering, and a heartbeat that could get queued behind a huge message would defeat its own purpose.

The close frame's payload, when present, is structured: the first 2 bytes are a 16-bit status code, anything after is a UTF-8 reason string. Remember from Level 2/3: codes 1005/1006/1015 are synthetic API signals and must *never* appear as bytes in an actual close frame on the wire.

**Prove it:** Decode a captured binary frame byte by byte — name the opcode, FIN, mask bit, and payload length — and explain why a browser-originated frame is always masked but a server frame is not.

---

## Level 5 · Intermediate — Heartbeats, Close Handshakes, and permessage-deflate

**Capability:** Explain why TCP keepalive can't substitute for application-level liveness checks, run the bidirectional close handshake correctly, and reason through permessage-deflate's compression/memory/security tradeoffs.

**Concept cluster:** the half-open connection problem; ping/pong control frames vs. application-level heartbeats; the four-step closing handshake; the full close-code registry; permessage-deflate negotiation and the RSV1 bit; context takeover and its parameters; the CRIME/BREACH risk.

**Teaching**

TCP's own keepalive cannot save you here, for three compounding reasons. It defaults to firing its first probe after roughly two hours of idleness (`tcp_keepalive_time`) — far slower than any reverse proxy's own idle timeout (often 60 seconds to a few minutes), which means the *proxy* silently drops the connection at the network level long before TCP would ever notice. The result is a **half-open connection**: one side (typically your server) believes the socket is live; the peer's state was already discarded. Nothing errors until you actually try to write to it. And TCP keepalive is a kernel concern below the WebSocket layer entirely — unconfigurable from JavaScript and unable to distinguish "peer idle but alive" from "peer's interface is dead."

The protocol's actual answer is ping/pong: either side sends a ping (opcode `0x9`, ≤125 bytes), and the receiver must reply with a pong (`0xA`) as its next opportunity, optionally echoing the same payload. Unsolicited pongs are valid too (a one-way liveness signal the peer needn't answer). The production pattern: set a timer (commonly 20–30s), ping every connected client, expect a pong within a window, and if it's missing, the peer is dead — terminate immediately. A crucial code-level distinction: use `terminate()` (destroys the socket immediately), not `close()` (initiates the full close *handshake* and will hang waiting for a reply from a peer that's already gone). One subtlety worth internalizing: the browser's built-in API doesn't let JavaScript *send* protocol-level pings — it only auto-responds to server-sent ones. If a browser client needs to initiate liveness checks, or wants to carry a payload (timestamps, sequence numbers), it does so as an ordinary application-level JSON message, not a raw ping frame. Production systems often run both layers simultaneously without conflating them.

The close handshake is bidirectional and exists to prevent data loss: the initiator sends a close frame (opcode `0x8`, optional 2-byte status code + UTF-8 reason), the receiver replies with its own close frame after flushing anything it was mid-send on, and only then does the TCP connection actually tear down — by convention the server closes it. Skipping this and just yanking TCP would risk losing in-flight messages from whichever side didn't get to finish. The close-code registry, worth knowing cold: `1000` normal, `1001` going away, `1002` protocol error, `1003` unsupported data type, `1007` invalid payload (bad UTF-8), `1008` policy violation, `1009` message too big, `1011` internal server error; `1004/1005/1006/1015` are reserved/synthetic and must never be set in an actual frame; `3000–3999` is for library/framework registration; `4000–4999` is yours to define freely (document it the way you'd document HTTP status codes).

**permessage-deflate** (RFC 7692) compresses each message payload with DEFLATE, negotiated during the upgrade via `Sec-WebSocket-Extensions` and signaled per-frame by claiming the RSV1 bit — any RSV1=1 frame without a negotiated extension is a protocol error. The key design knob is **context takeover**: by default the DEFLATE sliding window (compression history) persists across messages, which improves ratio substantially for repetitive traffic (JSON with predictable field names, chat transcripts) but costs memory *per connection*, since both ends must hold that window in RAM. `server_no_context_takeover` / `client_no_context_takeover` reset the window after every message — worse compression, materially lower memory at scale (meaningful once you have 100k+ connections). `server_max_window_bits` / `client_max_window_bits` cap the window size (8–15 bits, 15 = 32KB history) as a middle-ground memory/ratio tradeoff. Compression pays off on large, textual, self-similar messages when bandwidth (not CPU) is your bottleneck; it's a liability on small messages (DEFLATE header overhead can *expand* a 50-byte payload), already-compressed binary data (images, audio, encrypted blobs), and CPU-bound servers, since zlib operations are synchronous and can spike latency percentiles under burst load — most libraries expose a `threshold` option to skip compressing anything below a size cutoff, and a `concurrencyLimit` to cap simultaneous zlib operations.

The security angle is not theoretical: **CRIME/BREACH**-style attacks exploit the correlation between plaintext content and compressed output size. If an attacker can inject content adjacent to a secret (a session token, say) within the *same compression context*, they can iteratively test byte-by-byte whether their guess matches the secret by watching whether the compressed size shrinks. Context takeover is precisely what creates the shared context these attacks need across message boundaries — disabling `*_no_context_takeover` closes that specific window at a compression-ratio cost. For endpoints carrying auth tokens, payment data, or other secrets alongside anything an attacker can influence, the conservative and often correct choice is to disable compression entirely.

**Prove it:** Add a server-side heartbeat that pings idle clients and terminates those that miss N pongs, then enable permessage-deflate and measure payload size vs. CPU on a representative message mix.

---

## Level 6 · Intermediate — Choosing the Transport

**Capability:** Reason through the full real-time transport landscape and give a defensible, concrete recommendation for a given scenario on latency, directionality, proxy-friendliness, and operational cost.

**Concept cluster:** long polling; Server-Sent Events and `EventSource`; WebSocket's true bidirectionality; HTTP/2 multiplexing vs. TCP head-of-line blocking; HTTP/3/QUIC eliminating HOL blocking; WebTransport's reliable streams and unreliable datagrams; the default heuristic.

**Teaching**

The mistake this level exists to prevent: reaching for the bidirectional walkie-talkie (WebSocket) every time you need "something real-time," when a simpler tool already fits.

**Long polling** — hold an HTTP request open until data exists, then immediately reopen — is the universal fallback. Every proxy, firewall, and CDN on Earth handles it with zero configuration, because it's just a chain of ordinary HTTP requests. The cost is real: every push pays a full round-trip restart, and the server holds a file descriptor open per waiting client, pressuring connection limits under load. Treat it as a last resort for hostile network environments, not a default choice.

**Server-Sent Events (SSE)** is the right call whenever the server is the *only* sender. It's a `text/event-stream` HTTP response the browser's native `EventSource` API parses, firing `message` events per newline-delimited record. Its two killer features are built in: **automatic reconnection** (the browser handles it, and the server can attach an `id:` to each event so the browser sends `Last-Event-ID` on reconnect, letting the server replay exactly what was missed), and it rides plain HTTP — no `Upgrade` negotiation, no special proxy config beyond something like `proxy_buffering off;`. SSE's historical weakness — browsers cap concurrent HTTP/1.1 connections per origin (typically six), and a permanent SSE stream burns one — is essentially gone under HTTP/2, where all streams multiplex over a single connection at no per-stream cost. The hard constraint remains directionality: SSE is server-to-client only; anything the client needs to say goes over a separate ordinary request.

**WebSocket** is the right call when both sides genuinely push, frequently, over the same connection — chat, collaborative editing, multiplayer state, trading systems. It runs on a single TCP stream, which means it inherits **TCP-level head-of-line blocking**: one lost packet stalls every subsequent frame on that connection regardless of logical independence. It also needs explicit proxy support for the `Upgrade` handshake (the entire subject of Level 8) and is stateful per connection on the server (the entire subject of Level 9) — real architectural costs you're accepting in exchange for genuine bidirectionality.

**HTTP/2 and HTTP/3 as transport substrate** solve a different problem than WebSocket does — don't conflate them. HTTP/2 multiplexes independent request/response pairs over one TCP connection; it removes *application-level* queuing but not TCP's own HOL blocking — a single dropped packet on a lossy network (think mobile) still stalls all 100 streams on that connection while it retransmits. **HTTP/3 over QUIC** fixes this at the transport layer: QUIC implements reliability, ordering, and flow control *per stream*, so a lost packet only stalls the one stream that owned it — a genuine latency win on lossy links, plus faster connection setup (1-RTT, or 0-RTT on resumption). Neither HTTP/2 nor HTTP/3 by itself gives you WebSocket-style bidirectional push; they improve the substrate under existing patterns.

**WebTransport** runs atop HTTP/3/QUIC and exposes the full power of QUIC to the browser: reliable bidirectional streams (a WebSocket-like channel without TCP's HOL blocking), reliable unidirectional streams, and — the capability nothing else here has — **unreliable datagrams**, sent best-effort with no ordering guarantee and no retransmission. This unlocks patterns where stale data is worse than dropped data: game position updates at 60Hz where a missed frame beats a delayed one, high-frequency sensor telemetry where latency spikes hurt more than gaps. As of this writing it has reached Baseline browser support, but it depends on QUIC/UDP passing through the network path — a meaningful number of corporate networks and older firewalls still block UDP on 443, so any production use needs a WebSocket fallback and runtime feature detection. Treat WebTransport as the right tool for specialized, high-performance, loss-tolerant workloads, not yet a general-purpose default. (Always check current browser-support figures before shipping — this is an actively evolving area.)

**The default heuristic:** server-push-only → SSE (WebTransport only if you need sub-10ms or datagrams specifically). Both directions, no loss tolerance needed → WebSocket. Both directions with high frequency and loss tolerance, and the network supports it → WebTransport. Infrastructure blocks everything else → long polling as the fallback of last resort. Document the choice explicitly in your design doc rather than reaching for WebSocket reflexively — a paragraph naming the directionality requirement, the ruled-out alternative, and the operational cost forces the decision to be conscious.

**Prove it:** Produce a one-page decision matrix that, given a concrete scenario (live feed, chat, presence, telemetry), names the right transport and defends the choice on latency, directionality, proxy-friendliness, and operational cost.

---

## Level 7 · Advanced — Backpressure and Flow Control

**Capability:** Identify the fast-producer/slow-consumer problem on a duplex pipe, read the right signals (`bufferedAmount`, `writableLength`), and choose the correct policy — pause, drop-and-coalesce, or disconnect.

**Concept cluster:** the buffer chain from application to kernel to network to peer; `bufferedAmount` in browser and server libraries; TCP's own flow control and why it doesn't save you; the pub/sub fan-out amplification of the problem; the three flow-control policies; Nagle's algorithm and `TCP_NODELAY`.

**Teaching**

Calling `send()` doesn't teleport bytes to the browser — it hands them to a chain of buffers: an application-level send queue inside your WebSocket library, the kernel's TCP send buffer, the network itself, and finally the peer's TCP receive buffer. Every layer has finite capacity. When a client is slow — bad connection, CPU-saturated browser, deliberate throttling — the chain backs up, and if your code keeps calling `send()` unconditionally, bytes pile up in *your process's heap memory*, not the client's. Left unchecked, this is an unbounded memory leak with a deadline: OOM.

The cruel property of this failure mode is that it's invisible at low scale. Ten connections, no problem. Ten thousand connections with a handful of slow ones, and you're minutes from a crash — because the accumulation is per-connection and silent until the aggregate tips over.

The signal you actually have access to is `bufferedAmount`: in the browser, bytes queued by `send()` but not yet handed to the OS; in Node's `ws` library, the equivalent concept at the library layer. Neither includes bytes already accepted into the kernel's own TCP send buffer — that's a separate, lower-level queue (`net.Socket.writableLength`, bounded by `writableHighWaterMark`, with a `'drain'` event firing when it empties). Critically, **TCP's own flow control does not save you here.** TCP will correctly stop transmitting when the receiver's advertised window is full — but that only halts writes at the kernel boundary. Nothing tells your application-level event loop to stop calling `send()`. The library just keeps queuing frames in heap memory while the kernel refuses to accept more, and that's the exact mechanism of the blowup: Node blocked from writing to the kernel, `ws` queuing in RAM, your code still calling `send()` in a loop.

This gets sharply worse in a naive pub/sub broadcast: `for (const client of clients) { client.send(message) }` looks harmless, but each `send()` is fire-and-forget — one slow subscriber among a thousand fast ones doesn't slow the loop down at all; its bytes just accumulate silently in *its own* queue. A single bad mobile connection in a large room becomes a slow-motion denial-of-service against your own server's memory.

Three policies exist, and there's no universally correct one — the right choice depends on whether stale data is acceptable:

- **Pause/resume**: stop producing once `bufferedAmount` crosses a high-watermark; resume once it drains. Right when every message matters and loss is unacceptable (a collaborative document editor).
- **Drop and coalesce**: discard or collapse queued updates for a backed-up client, keeping only the freshest state. Right when old data is worthless (live prices, sensor telemetry, game state) — the client gets caught up to *now*, not a queue of stale history.
- **Disconnect**: terminate a client whose queue blows past a hard ceiling; it reconnects and resyncs (mechanism built out fully in Level 9). Right when an unboundedly slow client is worse than a clean, quick reconnect.

Production systems typically combine all three: pause at a soft limit, drop past a harder limit, and disconnect if the queue never drains within a timeout window. On the wire-tuning side, Nagle's algorithm — which coalesces small TCP writes to reduce segment count — is usually disabled (`TCP_NODELAY`) for latency-sensitive WebSocket traffic (Node does this by default), which has the side benefit of keeping your `bufferedAmount` signal clean: a nonzero value means genuine congestion, not batching delay.

One easily-missed detail: fixing the WebSocket send side while ignoring the *upstream* source just relocates the problem. If you're relaying from a Redis subscription or a database cursor and you pause the outbound socket, data will now pile up wherever it's coming from instead — you must propagate the pause upstream too (unsubscribe, pause the readable stream, stop attaching listeners), or you've moved the queue, not eliminated it.

**Prove it:** Reproduce a memory blowup by firing messages at a deliberately slow client, then fix it with a bounded-buffer policy (pause-on-high-watermark or drop-and-coalesce) and demonstrate stable memory under the same load.

---

## Level 8 · Advanced — Authentication, Proxies, and the Intermediary Gauntlet

**Capability:** Explain and choose among the three browser-viable auth patterns, design in-band re-authentication for long-lived connections, and configure every intermediary in the path to survive the upgrade and idle timeouts.

**Concept cluster:** why the browser API exposes no custom headers; cookie-based auth and CSWSH; token-in-query-string; subprotocol-header token smuggling; first-message auth; in-band token refresh; the Upgrade header gauntlet across proxies; idle timeouts as the hidden guillotine; connection draining during deploys.

**Teaching**

The `WebSocket` constructor takes exactly a URL and an optional protocols list — no `headers` option, unlike `fetch`. This is a deliberate API minimalism, not an oversight, and it forces every authentication scheme into one of a small set of workarounds.

**Cookies** work automatically — the browser attaches origin-scoped cookies to the upgrade request the same as any other, so `HttpOnly; Secure; SameSite=Strict` session cookies "just work" for WebSocket auth if you're already using them for your REST API. The catch is structural: WebSocket upgrades are *not* protected by the Same-Origin Policy the way cross-origin `fetch`/XHR reads are. A malicious page on a completely different origin can open a WebSocket to your server, and the victim's cookies travel along with it — this is **Cross-Site WebSocket Hijacking (CSWSH)**, WebSocket's analogue to CSRF. The only real defense is validating the `Origin` header on the server during the handshake against an explicit allowlist (never prefix/substring match — `evil-yourcompany.com` passes a naive prefix check against `yourcompany.com`) and rejecting anything unrecognized.

**Token in the query string** (`wss://api.example.com/ws?token=...`) is simple and works from any client, but query strings land in access logs everywhere — nginx, your app server, your load balancer, your CDN — making a long-lived token a live credential sitting in plaintext log files. The mitigation is the **ticket pattern**: a server-issued, single-use, seconds-lifetime token generated specifically for this handshake and exchanged immediately, so even if it leaks into a log it's already useless.

**Subprotocol header smuggling** (`new WebSocket(url, ["bearer.${token}"])`) is a creative misuse of a mechanism designed for something else entirely — it keeps the token out of the URL and browser history, though it still appears in the raw Upgrade request headers, which some (not most) proxy logging configurations do capture. Treat it as a moderate improvement over query strings, not a fully secure solution.

**First-message auth** connects unauthenticated, then requires an explicit auth message as the very first frame before any business logic runs. This keeps the token entirely out of headers and URLs, but opens a window where a TCP socket exists without being authorized — if your server allocates real resources at connection time (before the auth message arrives), an attacker can open thousands of unauthenticated sockets and exhaust memory before any of them ever authenticate. The fix mirrors TCP SYN-flood mitigation: don't allocate session-level resources until auth succeeds, and set a short authentication deadline (a few seconds) after which unauthenticated sockets self-destruct.

None of these solve the **token expiry over long-lived connections** problem: a 15-minute JWT validated at connection time doesn't automatically re-validate itself an hour later while the socket is still open. If continuous authorization matters (permissions changed mid-session, a revoked user), you need an **in-band refresh**: the client tracks its token's expiry, sends a refresh message at roughly 80–90% of the token's lifetime, the server validates and acknowledges, and if the client fails to refresh in time the server closes with an application-defined code (e.g. 4003) signaling "reconnect and reauthenticate." The refresh *token* itself (as opposed to the short-lived access token) should never travel over the WebSocket at all — that exchange belongs to your normal HTTPS auth flow.

Getting credentials right is only half the battle; getting the connection *through the network* is the other half. Every intermediary between client and server — reverse proxy, API gateway, load balancer — was designed primarily for stateless HTTP request/response, and each one must be **explicitly** taught to forward the upgrade. `Upgrade` and `Connection` are hop-by-hop headers, meaning proxies are technically supposed to consume rather than forward them by default; a misconfigured proxy silently swallows the upgrade and forwards a plain GET, producing a confusing error with no clue that "the proxy ate your Upgrade header" is the actual cause. The canonical nginx fix requires three specific things: `proxy_http_version 1.1;` (nginx defaults to 1.0 for upstream connections, and 1.0 has no Upgrade mechanism at all — this missing line is the single most common cause of broken WebSocket proxying), `proxy_set_header Upgrade $http_upgrade;`, and `proxy_set_header Connection "upgrade";` (or a `map` block deriving `$connection_upgrade` if the same upstream also serves plain HTTP).

**Idle timeouts are the hidden guillotine.** Every intermediary in the chain has one — the duration of silence after which it assumes the connection is dead and kills it, regardless of whether ping/pong is quietly keeping the application layer alive. Concrete but shifting numbers (verify current docs before trusting any of these): nginx's `proxy_read_timeout` defaults to 60s; AWS ALB defaults to 60s and is configurable up to 4000s; AWS API Gateway WebSocket has a *hard, non-configurable* 2-hour maximum connection duration and a 10-minute idle disconnect — if you need longer sessions than that, API Gateway WebSocket is architecturally the wrong tool. The universal rule: **set your heartbeat interval to no more than half the most restrictive idle timeout anywhere in the path** — and the most restrictive intermediary always wins, regardless of how generously you've tuned the others.

Finally, **connection draining** during deploys: when an old instance shuts down, existing WebSocket sessions — potentially hours long — don't get to simply "finish" the way an HTTP request does in a few seconds. Your options are accepting an abrupt cutoff (clients see 1006 and reconnect, survivable if Level 9's reconnection logic is solid), or the cleaner path: before shutdown, send every connected client a graceful `1001 Going Away` close so they know to reconnect on purpose rather than discovering it via a broken pipe. In Kubernetes this means handling `SIGTERM` explicitly: catch it, drain connections with `1001`, wait for a bounded grace period, then exit.

**Prove it:** Stand up a WebSocket service behind a reverse proxy, prove the Upgrade passes end to end, then tune heartbeat interval below the proxy's idle timeout so connections survive — and document the exact configuration knobs touched.

---

## Level 9 · Expert — Horizontal Scale: Fan-Out, Sticky Sessions, and Reconnection

**Capability:** Design a multi-node WebSocket architecture from scratch — routing, fan-out, and a reconnection protocol that survives a fleet-wide event without a thundering herd.

**Concept cluster:** why connections are fundamentally node-local; sticky sessions vs. externalized session state; the pub/sub backplane pattern and specific broker tradeoffs; room/channel routing at scale; exponential backoff with full jitter; state resynchronization strategies; idempotency and at-least-once delivery.

**Teaching**

The constraint that shapes everything in this level: a WebSocket connection is a file descriptor owned by one OS process. There is no mechanism — no load balancer trick, no shared memory, nothing short of impractical kernel-level connection migration — to move a *live* socket from one process to another. Every scaling pattern here is a workaround for that single immovable fact.

**Sticky sessions** (session affinity) are the pragmatic starting point: the load balancer pins each client to the same backend for the life of its session, via IP-hash (simple, but breaks when many clients share a NAT IP, and skews load unevenly) or cookie-based affinity (more reliable, requires HTTPS to avoid leakage). The appeal is that all session state stays in that one process's memory — no external store needed. The cost is fragility: when that node dies or drains, every client it held loses its session simultaneously, with no fallback because no other node has the state.

**Externalized session state** is the more resilient alternative: treat every node as a dumb relay holding live sockets but trusting nothing that isn't also durable in shared storage (Redis, a database). Subscription lists, auth context, room membership — none of it lives only in a process's in-memory `Map`. On reconnect, the client can land on *any* node, which reconstructs context from the shared store. This costs latency on every state lookup but buys you the ability for load balancers to freely redistribute reconnections and for rolling deploys to drain nodes without losing sessions.

The **pub/sub backplane** is what makes cross-node fan-out actually work: when node A needs to deliver to a client living on node B, it publishes to a shared bus; node B, subscribed to the relevant channel, receives it and relays to its local sockets. **Redis pub/sub** is the common first choice — cheap and well understood, but fire-and-forget: if a subscriber connection blips even briefly, messages published during that window are simply gone (fine for ephemeral cursor positions, not fine for anything that must not be lost), and it applies *no* backpressure to slow subscribers (the Level 7 problem reappearing at the infrastructure layer). It also requires two separate client connections per node — one dedicated to subscribe, one to publish — because a Redis connection in subscribe mode rejects publish commands outright. **Redis Streams** adds durability, ordering, and consumer-group replay at the cost of more application code — appropriate when messages truly cannot be lost (a document's operation log). **NATS** is a lighter-weight purpose-built broker, popular specifically as a WebSocket backplane once Redis pub/sub's fire-and-forget limitation starts to bite; NATS JetStream adds persistence. **Kafka** brings guaranteed delivery, ordered partitions, and durable replay over hours or days, but its operational overhead is overkill unless you already run it or genuinely need that durability horizon (e.g. a financial system replaying trades on reconnect). Managed services (Ably, Pusher, PubNub, AWS API Gateway WebSockets) abstract the whole backplane away at the cost of vendor lock-in and per-message pricing that scales with volume — check current pricing before committing.

**Room/channel routing** keeps backplane traffic proportional to what a node actually needs: a node subscribes only to channels with local members, and unsubscribes the moment its last local member leaves a room. Skip that unsubscribe step and every node accumulates subscriptions to rooms it no longer serves — fan-out cost then grows with *every room the node has ever seen*, not the rooms currently active, a scaling trap that's easy to miss until it's already expensive.

**Reconnection** is where a naive implementation turns a small outage into a bigger one. When a node dies, every client it held disconnects simultaneously; if they all retry immediately, you get a thundering herd against whatever capacity remains. The fix is **exponential backoff with full jitter**: `delay = random_between(0, min(cap, base * 2^attempt))` — the critical detail being that the randomness spans the *entire* computed window (0 to the cap), not a small fraction of it. Without genuine full-window jitter, thousands of clients retrying at "exactly 4 seconds, then 8, then 16" in lockstep produces synchronized tsunami waves instead of a steady trickle. A sensible base is 500ms–1s, a sensible cap is around 30s (beyond that, users perceive the app as broken), and you choose between an indefinite retry (fine for background services) or a hard attempt limit with a surfaced error (better for interactive UIs).

Reconnecting successfully is only half the job — the client also missed whatever happened while it was gone, and **state resynchronization** needs a deliberate strategy. A full **snapshot on connect** is simplest (discard stale local state, replace wholesale) and fits small state — presence lists, leaderboards. **Sequence numbers plus replay** has every server message carry a monotonically increasing number scoped to a stream; the client reports its `last_seq` on reconnect and the server replays a bounded rolling buffer of recent messages after that point (falling back to a full snapshot if the client fell further behind than the buffer retains — size that buffer to your 99th-percentile reconnect gap, not the average). **Cursor/offset-based resumption** generalizes this to any system with native seek semantics (a Kafka offset, a Redis Streams ID). **CRDT-based merge** (Yjs, Automerge) sidesteps the whole log-replay question by making the document itself mergeable from any two states — the most sophisticated option, and it requires committing to a CRDT-aware data model throughout. Whatever strategy you pick, replaying inherently risks re-delivering messages the client already processed before disconnecting — this is **at-least-once delivery**, and the standard fix is **idempotency**: every message carries a stable ID, and the client deduplicates against a small bounded set of recently-seen IDs before processing. One structural trap worth naming explicitly: sequence numbers only help if a *single authority* assigns them per room — if two node instances each maintain their own independent counter for the same room, you get interleaved, ambiguous sequences that the client can't reason about at all.

**Prove it:** Run two server instances behind a load balancer with a pub/sub backplane so a message published on node A reaches a subscriber on node B, then kill a node and show clients reconnect with backoff-plus-jitter and resync missed state.

---

## Level 10 · Master — Architecting for Failure and Hostility at Scale

**Capability:** Design a production WebSocket system end-to-end under adversarial conditions — capacity math, security posture, fan-out architecture, failure-mode register, zero-downtime deploys, and the observability to catch each failure before users do.

**Concept cluster:** the five constraint axes (fds, memory, CPU, ports, backplane throughput); the WebSocket-specific threat surface (CSWSH, connection exhaustion, message flooding, payload/compression bombs, slow-read, token replay); security controls at edge and gateway; capacity planning; graceful degradation; connection-oriented observability; zero-downtime deploy strategy; SLOs and runbooks.

**Teaching**

Every prior level built toward one uncomfortable synthesis: a production WebSocket fleet is a **stateful distributed system** where every client holds persistent open state on a specific machine — categorically harder to secure, operate, and reason about than a stateless HTTP service, because deployments can't just restart (they must drain), autoscaling must track connection counts and not just CPU, and observability has to answer "how many sockets are open right now, in what state" in addition to the usual request-rate questions.

**Five constraint axes** define where a large fleet actually hits ceilings, roughly in this order. **File descriptors** — one per connection on Linux; default per-process limits are historically tiny (often 1,024) relative to a million-connection target, and raising them (`ulimit -n`, `LimitNOFILE`) is mandatory, though other bottlenecks usually bind first. **Memory** — empirically somewhere between 2KB and 20KB per idle connection depending on runtime, TLS state, and how much per-user context you cache; at 10KB/connection, a million connections is roughly 10GB of RAM on gateway nodes *before* the application layer does anything — measure your actual footprint rather than trusting a rule of thumb. **CPU** — idle connections are nearly free; active ones (frequent messages, TLS re-keying, compression) are not, and the ratio of active-to-idle connections defines your compute profile far more than raw connection count. **Ephemeral port range** — a real but usually secondary ceiling on high-fan-out relay nodes making many outbound connections. **Backplane throughput** — a broadcast to N nodes passes through the backplane once *per node*, not once total; at 100 nodes fanning out one logical broadcast, that's 100x write amplification you must size the backplane for, not the raw logical message rate.

The **threat surface** a public WebSocket endpoint presents differs from a REST API precisely because the connection outlives short-horizon mitigations like after-the-fact IP bans. **CSWSH** (Level 8's problem, now at fleet scale) — mitigated by strict exact-match `Origin` allowlisting on every handshake, never prefix/substring matching. **Connection exhaustion / Slowloris variants** — an attacker opens many connections and never completes the handshake, or completes it and then sends nothing — mitigated by upgrade-handshake timeouts and per-IP connection/rate limits at the edge. **Message flooding** from an authenticated user — the critical insight here is that **per-IP rate limits alone are insufficient against a botnet**: 10 msg/sec per IP across 100,000 distinct IPs is still 1,000,000 msg/sec hitting your business logic, so **per-identity** rate limits (keyed on authenticated user/token, enforced *after* auth) are the control that actually matters, with per-IP limits retained only as a pre-auth defense layer. **Payload/compression bombs** — a small compressed frame that expands to gigabytes on decompression — must be capped at the *inflate stage*, counting bytes as they stream out and aborting the moment the cap is exceeded; checking size *after* fully decompressing means you've already allocated the memory for the bomb before rejecting it. **Slow-read attacks** are Level 7's backpressure problem weaponized deliberately — the same `bufferedAmount` monitoring and forced-close policy applies. **Token replay / stale credentials** on long-lived connections is Level 8's in-band refresh problem, now a fleet-wide operational requirement rather than a nice-to-have.

The security perimeter splits cleanly across two enforcement points. At the **edge/load balancer**: terminate TLS, never allow plaintext `ws://` from the internet, enforce HSTS, apply per-IP new-connection-rate limits and per-IP simultaneous-connection caps (calibrated to observed legitimate traffic, not guessed), and set a short upgrade-handshake completion timeout. At the **gateway/application layer**: validate `Origin` by exact allowlist match; authenticate before the upgrade completes or within the first message (never accept business messages from an unauthenticated socket); enforce idle timeouts (close with `1001` if nothing — not even a ping — arrives within N minutes); enforce per-identity message rate limits as a token bucket, rejecting rather than buffering excess; cap incoming frame size at the wire *and* cap decompressed size at the inflate stage; and re-verify credentials on long-lived connections via the pre-expiry refresh pattern from Level 8.

The **fan-out and backpressure architecture** synthesizes Levels 7 and 9 into one pipeline: `Client → Edge (TLS) → Gateway (auth, rate-limit, heartbeat) → Backplane (pub/sub per channel) → Worker pool (business logic) → Backplane publish → all subscribed gateways → local delivery`. The backpressure rule at this scale is absolute: a full send buffer on one slow client must never block the gateway thread serving everyone else — track `bufferedAmount` (or the OS-level TCP send buffer depth) and drop or close, never stall.

A **failure-mode register** is the single artifact that turns "we hope this is resilient" into something reviewable: for each failure (gateway OOM, backplane partition, connection-exhaustion DoS, CSWSH attempts, JWT expiry on live sockets, slow-read/buffer growth, compression bombs, deploy-induced disconnects, post-node-loss reconnection storms), name a concrete detection signal and a concrete mitigation. Walking this table with a colleague and finding the cells with *no* detection signal tells you exactly where your next production incident will be invisible until it's already bad.

**Zero-downtime deploys** must be designed around the fact that WebSocket connections do not survive process restarts, full stop. Blue/green is preferred for major changes: bring up the new fleet, route *new* connections to it while old connections stay pinned to the old fleet, put the old fleet into drain mode (stop accepting new connections, keep serving existing ones), send a structured protocol-level message to connected clients (`{"type":"server_draining","reconnect_after_ms":5000}`) so their reconnect logic can time itself sensibly rather than discovering the close cold, wait out a bounded drain window, then decommission. This entire strategy is worthless without the client-side prerequisite: clean reconnection with exponential backoff and jitter (Level 9) — a drain notification means nothing to a client that doesn't act on it.

**Observability** for a connection-oriented system asks different questions than request-rate dashboards do. Track live connection count (gauge, per node and total), churn rate (opens/closes per second — rising churn with a flat total count signals a thrash problem specifically, distinct from a capacity problem), per-connection send-buffer depth (rising depth signals backpressure), message drop rate, reconnect rate (a spike signals a server-side or network event, not user behavior), and missed-pong/heartbeat-failure rate. Define SLOs with a metric behind each one — upgrade success rate, P99 message delivery latency, unexpected-disconnect rate per 1,000 connection-hours, reconnect success rate — and alert on burn rate, not just static thresholds, so you have runway to respond before an SLO window fully closes. The unifying discipline across this whole level: capacity math, security controls, backpressure policy, failure modes, and deploy strategy all have to reinforce each other simultaneously — that's the actual difference between an engineer who knows the protocols and an architect who can be trusted to run a fleet of them.

**Prove it:** Write an architecture document and threat model for a million-connection WebSocket system: capacity math, fan-out and backplane design, backpressure policy, security controls, failure modes with mitigations, and the dashboards and alerts that would catch each one before users do.

---

## Glossary

**At-least-once delivery** — A guarantee that a message is transmitted until acknowledged, meaning the receiver may see it more than once under failure. WebSockets have no built-in ack layer, so this must be built at the application level via sequence numbers and replay.

**Backpressure** — The condition where a producer sends faster than a consumer can drain, causing an unbounded queue. Correct handling means pausing the producer, not continuing to enqueue.

**Binary frame** — A data frame with opcode `0x2`, carrying arbitrary bytes with no UTF-8 validation.

**`bufferedAmount`** — Bytes queued for send but not yet transmitted; the standard client-side and server-library backpressure signal.

**Client masking** — RFC 6455's requirement that every client-to-server frame be XOR-masked with a fresh 32-bit key, defending against proxy cache-poisoning attacks (not encryption).

**Close code** — A 16-bit integer in a close frame's payload indicating why a connection ended (1000 normal, 1001 going away, 1006 abnormal/synthetic-only, 4000–4999 application-defined).

**Closing handshake** — The bidirectional close sequence: initiator sends a close frame, receiver echoes one back, then TCP tears down.

**CloseEvent** — The browser event delivered to `onclose`, carrying `code`, `reason`, and `wasClean`.

**Connection draining** — Gracefully stopping new connections to an instance while letting existing ones finish, essential during rolling deploys.

**Continuation frame** — Opcode `0x0`, carries subsequent fragments of a message begun with a text or binary frame.

**Context takeover** — In permessage-deflate, reusing the DEFLATE sliding window across messages for better compression at the cost of memory and CRIME/BREACH exposure.

**CRIME / BREACH** — Compression-oracle attacks that infer secrets by observing how compressed size changes when attacker-controlled content shares a compression context with the secret.

**Cross-Site WebSocket Hijacking (CSWSH)** — A CSRF-style attack exploiting the fact that browsers attach cookies to cross-origin WebSocket upgrades; mitigated by server-side `Origin` allowlisting.

**Data frame** — A frame carrying application payload: text (`0x1`) or binary (`0x2`).

**Exponential backoff** — Doubling the wait between reconnection attempts up to a cap; almost always paired with jitter.

**Fan-out** — Delivering one message to many subscribers; expensive at scale and typically offloaded to a pub/sub backplane.

**File descriptor limit** — The OS cap on open handles per process; each WebSocket connection consumes one and the default limit must usually be raised for production scale.

**FIN bit** — Marks whether a frame is the final fragment of a message.

**Flow control** — Mechanisms preventing a fast sender from overwhelming a slow receiver; WebSocket has none built in above the TCP layer, so the application must self-throttle.

**Fragmentation** — Splitting one message across multiple frames, enabling streaming and control-frame interleaving.

**Frame** — The smallest unit on the wire: a small header plus payload.

**Full-duplex** — Both parties can send simultaneously and independently; WebSocket's defining property versus HTTP's half-duplex or SSE's one-directional model.

**Head-of-line blocking** — A slow item at the front of a queue delaying everything behind it; present at the TCP layer for WebSocket, eliminated per-stream by QUIC/WebTransport.

**Heartbeat** — Periodic ping/pong used to detect dead connections and reset intermediary idle timers.

**HTTP Upgrade** — The RFC 7230 mechanism letting a client request a protocol switch on an existing connection; WebSocket's bootstrap.

**HTTP/2** — Multiplexes many streams over one TCP connection; WebSocket can run over it via RFC 8441 Extended CONNECT, though HTTP/1.1 tunneling remains dominant.

**HTTP/3** — Runs over QUIC instead of TCP; WebSocket-over-HTTP/3 is defined in RFC 9220 but not yet broadly production-shipped.

**Idle timeout** — A proxy/server setting that closes connections after a period of silence; the most common cause of unexpected WebSocket drops.

**Idempotency** — An operation producing the same result no matter how many times it's applied; essential for safely handling replayed messages after reconnection.

**Jitter** — Randomness added to reconnection delays to prevent synchronized thundering-herd reconnects.

**Load balancer** — Distributes connections across backends; must support sticky sessions or rely on externalized state for WebSocket traffic.

**Long-polling** — Client holds a request open until the server has data, then immediately re-requests; universal fallback with high per-message overhead.

**MASK bit** — Signals whether a frame's payload is XOR-masked; must be 1 client→server, 0 server→client.

**Opcode** — The 4-bit frame-type tag: continuation, text, binary, close, ping, pong (others reserved).

**Origin header** — Browser-sent, unforgeable-by-JS header used to allowlist permitted WebSocket origins and prevent CSWSH.

**`permessage-deflate`** — RFC 7692's per-message DEFLATE compression extension, negotiated at handshake time.

**Ping / Pong** — Control-frame pair (`0x9`/`0xA`) for liveness checking.

**Pub/sub backplane** — A shared broker (Redis, NATS, Kafka) decoupling WebSocket server nodes so any node can deliver to any client's room.

**QUIC** — A UDP-based, multiplexed, encrypted transport underlying HTTP/3 and WebTransport; eliminates cross-stream head-of-line blocking.

**Rate limiting** — Capping connections or messages per identity/IP within a time window; must be enforced per-identity to resist botnets.

**`readyState`** — The WebSocket object's lifecycle phase: `CONNECTING`(0), `OPEN`(1), `CLOSING`(2), `CLOSED`(3).

**Reconnection** — Application-implemented re-establishment of a dropped connection, ideally with backoff, jitter, and state resync.

**Reverse proxy** — Sits in front of WebSocket backends; must be explicitly configured to forward `Upgrade`/`Connection` and hold connections open long-term.

**RFC 6455** — The core WebSocket protocol standard (2011): handshake, framing, opcodes, masking, closing, security.

**RFC 7692** — Defines `permessage-deflate` compression.

**Room / channel** — An application-level grouping of connections for targeted broadcast, typically implemented atop a pub/sub backplane.

**Sec-WebSocket-Accept** — Server's handshake proof: base64(SHA-1(client key + RFC 6455 magic GUID)).

**Sec-WebSocket-Key** — A random client-generated nonce, not a security credential.

**Sec-WebSocket-Protocol** — Negotiates an application-level subprotocol at handshake time.

**Sec-WebSocket-Version** — Must be `13`; the only RFC 6455 version.

**Send buffer** — The buffer (kernel or userspace) holding data not yet transmitted; growth here is the core backpressure signal.

**Sequence number** — A per-stream integer letting a reconnecting client identify and request replay of a gap.

**Server-Sent Events (SSE)** — A unidirectional, HTTP-native server-push protocol with built-in reconnection via `Last-Event-ID`.

**Session affinity / sticky session** — Load-balancer policy pinning a client to one backend node for its session lifetime.

**Slowloris** — A low-and-slow DoS opening many connections and starving the server without completing legitimate work.

**Slow consumer** — A client that can't drain data as fast as it's produced, causing its send buffer to grow.

**State resync** — Reconciling a reconnecting client's state with the server's after a gap, via snapshot, sequence replay, cursor seek, or CRDT merge.

**Subprotocol** — An application-level protocol layered on raw WebSocket framing, negotiated via `Sec-WebSocket-Protocol`.

**Text frame** — Opcode `0x1`, payload must be valid UTF-8.

**Thundering herd** — Many clients reconnecting simultaneously after an outage, overwhelming the recovering server; mitigated by jittered backoff.

**TLS** — Required for production WebSocket (`wss://`); typically terminated at the reverse proxy.

**WebSocket** — RFC 6455's full-duplex, bidirectional protocol over one TCP connection, bootstrapped via HTTP Upgrade.

**WebTransport** — A browser API/protocol over HTTP/3 (QUIC) offering reliable streams and unreliable datagrams with no cross-stream head-of-line blocking; production-capable in modern browsers but not a universal WebSocket replacement yet.

**`ws://`** — Unencrypted WebSocket URI scheme; acceptable only for localhost.

**`wss://`** — TLS-encrypted WebSocket URI scheme; required in production.

**101 Switching Protocols** — The HTTP status confirming a successful WebSocket upgrade; the only valid success code for the handshake.
