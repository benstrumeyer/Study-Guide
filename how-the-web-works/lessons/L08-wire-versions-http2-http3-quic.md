# The Wire Versions — HTTP/1.1, HTTP/2, and HTTP/3 over QUIC

> **Semantics stay constant; the wire changes to buy back latency**: each version of HTTP attacks a specific bottleneck the previous version left on the table.

**Tier:** Advanced  ·  **Lesson handle:** A diagram of the same multi-asset load over HTTP/1.1, HTTP/2, and HTTP/3 marking where head-of-line blocking occurs in each, with the version-negotiation path explained.

---

## Intuition

Picture a supermarket checkout. In the 1990s there is exactly one checkout lane with one belt. Every customer queues behind the last. If the person ahead of you has a coupon dispute, you wait — that is HTTP/1.1 in a nutshell. The store manager adds a workaround: open six lanes in parallel, each with its own belt. Customers spread out and things move faster, though you are now paying for six cashiers, six card readers, and six sets of everything. That is the browser's multi-connection hack.

HTTP/2 is the clever redesign: one wide belt that carries *all* groceries simultaneously, each item tagged with a colour-coded label so the cashier knows whose order it belongs to. Throughput is much better — but the belt is still one physical conveyor. If a tin of beans falls and jams the belt, every customer's order stops until the jam is cleared, regardless of the colour-label system. That jam is TCP head-of-line blocking.

HTTP/3 tears out the shared belt entirely and replaces it with a row of pneumatic tubes — one tube per order, all running in parallel and independent. A jam in one tube does not slow any other. The tubes also run on a different physical principle (QUIC over UDP instead of TCP) that lets the system evolve the pneumatic mechanism in software rather than requiring the city to re-lay pipes through every wall in the building.

That is the whole arc. What follows is precisely what each redesign changed, what it did not change, and why the choices were made the way they were.

---

## What's actually happening

### The semantics are stable — only the wire evolves

Before diving into each version, hold this anchor: the HTTP *contract* — GET means fetch, POST means submit, 200 means OK, 404 means not found, headers carry metadata — has not changed since HTTP/1.1 was standardised. HTTP/2 and HTTP/3 are purely new *wire encodings* of the same semantic model. A browser's fetch call does not know or care which version carries its request under the hood. The server's route handler does not change. The versioning is a transport optimisation invisible above the application layer.

This is deliberate. Changing the semantics would have broken every application on the web simultaneously. Changing only the framing lets existing servers and clients negotiate the best mutually supported version and fall back gracefully.

---

### HTTP/1.1 — One at a time, with a keep-alive lifeline

When HTTP/1.0 was new, each request-response pair used a fresh TCP connection: connect, transact, close. Three-way handshake plus TLS on every single asset — catastrophically slow even by the standards of the era.

HTTP/1.1's first meaningful improvement was **keep-alive** (also called persistent connections): the TCP connection stays open after a response, so the next request can skip the handshake overhead. This is now the default; a `Connection: close` header is required to opt out.

The second attempted improvement was **pipelining**: send multiple requests down the pipe without waiting for the first response. In theory, this eliminates idle wire time. In practice, pipelining mostly failed. Proxy servers and older server implementations had subtle bugs handling pipelined requests. More fundamentally, responses still had to arrive *in the order the requests were sent* — the protocol had no way to label which response belonged to which request. If the server finished processing request 3 before request 1, it still had to send request 1's response first. Pipelining was specified but virtually no production browser enabled it by default.

The result is the defining property of HTTP/1.1: **head-of-line blocking at the connection level**. One response occupies the connection until it is fully delivered. A slow or large response blocks every subsequent request on that connection.

**The browser's workaround: multiple parallel connections.** Browsers learned to open several TCP connections to the same origin simultaneously — historically up to six per origin in most implementations. Requests are distributed across them. With six connections you can have six requests in flight at once.

This workaround is expensive. Each connection requires its own TCP three-way handshake. If TLS is involved (and it always is for anything meaningful), add another one to two round trips per connection for the handshake. On a mobile connection with fifty-millisecond round-trip time, six connections means six handshakes, potentially hundreds of milliseconds of setup cost before the first byte of any asset arrives. Memory usage on both client and server multiplies with connection count. And the connections compete with each other for congestion window growth — the mechanism TCP uses to avoid overwhelming the network — so none of them ramps up as efficiently as a single well-utilised connection would.

**Domain sharding** was an additional workaround that emerged from this constraint: since browsers cap parallel connections *per origin*, spreading assets across multiple hostnames (e.g., `static1.example.com`, `static2.example.com`) multiplied the cap. A page serving assets from four shard domains could have twenty-four parallel connections. Effective for HTTP/1.1, but — as we will see — actively counterproductive under HTTP/2.

---

### HTTP/2 — Binary framing and true multiplexing

HTTP/2 (standardised in 2015, originally developed as SPDY at Google) attacks the application-layer head-of-line problem directly. Its key structural change is the introduction of a **binary framing layer** between TCP and the HTTP message.

In HTTP/1.1, a request looks like human-readable text: `GET /logo.png HTTP/1.1\r\nHost: example.com\r\n\r\n`. Parsing is done by reading characters until you find the right delimiters. This textual format is charming but has no natural slot for "this chunk belongs to request #7."

HTTP/2 frames every message as a structured binary chunk with a fixed header that includes, crucially, a **stream identifier** — a number the client and server both track. Every request is assigned a stream ID. Every frame (headers, data chunks, control signals) is tagged with that ID. Frames from different streams are freely interleaved on the wire; the receiver reassembles each stream independently using the IDs.

```text
HTTP/2 frame header (9 bytes, conceptual)
  length:     14237        // payload size, 24 bits
  type:       HEADERS      // or DATA, SETTINGS, RST_STREAM, ...
  flags:      END_HEADERS
  stream_id:  7            // ties this frame to one multiplexed request
  payload:    <frame-type-specific bytes>
```

This is **multiplexing**: multiple independent request-response exchanges happening simultaneously over one TCP connection, with no obligation for one to finish before another begins. A slow database query on stream 7 does not prevent stream 11's CSS file from arriving. The browser can make all of a page's sub-resource requests at once, over one connection, and each response arrives as soon as the server produces it.

**HPACK header compression** is the companion optimisation. HTTP/1.1 sends full headers — including cookies, which can be hundreds or thousands of bytes — with every single request. Over a dozen requests for a page's assets, you might send the same `Cookie` header twelve times. HTTP/2 introduces a shared compression table (the HPACK format) on each connection: headers seen before are replaced with a short integer reference to the table entry. Subsequent requests for the same origin send almost no header bytes. This meaningfully reduces latency on connections with small congestion windows.

**Stream prioritisation** allows clients to signal which streams are more important. The browser can tell the server "give stream 3, which carries the CSS, higher priority than stream 9, which carries a below-fold image." In practice, prioritisation proved complex to implement correctly on the server side, and the HTTP/2 prioritisation model was reworked substantially for HTTP/3 (via a separate specification called Extensible Priorities). Treat it as directionally useful rather than a precision tool.

**Server push** was an HTTP/2 feature that allowed servers to proactively send resources the client had not yet requested. The idea: when the browser asks for `index.html`, the server already knows the browser will need `main.css` and `app.js`, so it pushes them immediately rather than waiting for the browser to parse the HTML and discover them. In principle, this eliminates the discovery round trip. In practice, server push was widely abandoned. The server has no visibility into the browser's cache; it might push resources the browser already has, wasting bandwidth. Interaction with HTTP caches is complex. Many CDNs never supported it well. The `103 Early Hints` status code — where the server sends Link headers *before* the full response — has largely replaced push as the preferred mechanism for this use case. HTTP/3 still specifies push but it is rarely enabled.

**The TCP head-of-line problem that HTTP/2 does not solve.** Here is the subtle and important failure mode: all those multiplexed HTTP/2 streams share a single TCP connection. TCP's job is to deliver a reliable, ordered byte stream. If a single IP packet is lost, TCP detects the gap in the sequence numbers and cannot deliver any data past that gap until the lost packet is retransmitted and received. Every stream on the connection stalls — the entire multiplexed pipeline freezes — waiting for one packet to arrive again.

Under HTTP/1.1, a lost packet only stalls one of your six connections; the other five keep moving. Under HTTP/2, a single lost packet stalls everything. On reliable, high-quality networks this does not matter much; packet loss is rare. On mobile networks, satellite links, or any connection with meaningful loss rate, HTTP/2 can actually perform worse than HTTP/1.1's multi-connection approach. This is TCP head-of-line blocking, and it is baked into TCP's design — there is no way to fix it from the application layer.

This is the bottleneck HTTP/3 was designed to eliminate.

---

### HTTP/3 on QUIC — Per-stream delivery over UDP

**Why UDP?** TCP is a kernel-level protocol whose behaviour is determined by the operating system implementation and, critically, by the firmware running on billions of middleboxes — routers, firewalls, load balancers, NAT devices — distributed across the internet. These middleboxes have deeply embedded assumptions about TCP's packet structure. Changing TCP's wire format in a meaningful way is effectively impossible: you cannot ship new behaviour in TCP without updating every middlebox, and those devices update on timescales of years or decades, if ever. This ossification is real and well-documented.

UDP makes no reliability promises and no assumptions about ordering. It is a thin protocol: a source port, destination port, length, and checksum, then payload. That thinness is the point. QUIC takes UDP datagrams as its substrate and implements — in userspace application code, not kernel code — all the reliability, ordering, and congestion control that TCP provides, plus more. Because QUIC lives in userspace, it can be updated and deployed like any other software: a browser ships a new version, and the updated QUIC logic is live. No middlebox coordination required.

**QUIC's per-stream delivery.** QUIC implements multiplexing natively, at the transport layer. Each stream inside a QUIC connection is independently flow-controlled and independently reliable. A lost UDP packet contains data for one or a few streams; only those streams pause while the packet is retransmitted. Every other stream continues delivering data unaffected. This is the fundamental difference from TCP, and it is why HTTP/3 can deliver substantially lower latency on lossy connections.

**Folded-in TLS 1.3 handshake.** TCP requires a three-way handshake (SYN, SYN-ACK, ACK) before any data can flow. Then TLS adds its own handshake on top — at least one additional round trip for TLS 1.3. A cold connection to a new server over HTTP/2 costs at minimum two round trips of pure setup before any HTTP request can be sent.

QUIC folds the cryptographic handshake into the connection setup. A QUIC connection uses TLS 1.3 internally, but the key exchange messages are carried in QUIC's own handshake packets, interleaved with the connection establishment. In the common case, a new QUIC connection is ready to send HTTP/3 requests in one round trip. With session resumption (where the client has previously connected and cached a session ticket), QUIC can send application data in zero additional round trips — the first packet the client sends can contain HTTP data.

This is a measurable latency improvement for every cold connection, which matters most on mobile where users are frequently connecting to new origins.

**Connection migration.** TCP connections are identified by the four-tuple: source IP, source port, destination IP, destination port. When a mobile device moves from Wi-Fi to a cellular network, the source IP address changes. From TCP's perspective, the connection is broken; a new handshake is required. This produces a visible reconnection delay.

QUIC connections are identified by an opaque **connection ID** — a value chosen during the handshake and embedded in each QUIC packet. The connection ID has no relationship to IP addresses or ports. When your device switches networks and your IP address changes, you send the next QUIC packet with the same connection ID from the new address, and the server recognises you and continues the connection without renegotiation. Connection migration is transparent at the application layer: your HTTP/3 download resumes mid-stream as if nothing happened.

---

### Version negotiation — ALPN and Alt-Svc

The web did not switch to HTTP/2 or HTTP/3 on a single day. Different servers support different versions; different network paths block UDP in ways that prevent QUIC. Clients and servers need a mechanism to agree on the best version they both support.

**ALPN** (Application-Layer Protocol Negotiation) is a TLS extension. During the TLS handshake, the client includes a list of protocol identifiers it supports — for example `["h2", "http/1.1"]` — ordered by preference. The server picks the best match it supports and returns that choice in its handshake response. Before the TLS handshake completes, both sides have agreed on which HTTP version to use. This is how HTTP/2 is negotiated for HTTPS connections.

HTTP/3 presents a bootstrapping problem: QUIC is a new transport, not a new TLS extension. The client cannot discover that a server supports HTTP/3 until it has already connected — typically over TCP. The solution is **Alt-Svc** (Alternative Services). A server responds to an HTTP/1.1 or HTTP/2 request with an `Alt-Svc` response header (or, equivalently, an `Alt-Svc` frame for HTTP/2) that advertises its HTTP/3 availability: `alt-svc: h3=":443"; ma=86400`. This tells the client "I am also available as HTTP/3 on port 443, and you can trust this for the next 86400 seconds."

On the first visit to a server, the client connects over TCP and negotiates HTTP/1.1 or HTTP/2. It receives the Alt-Svc advertisement. From that point forward, the client *races* a QUIC connection against the established TCP connection and uses whichever succeeds first — typically QUIC if UDP is unblocked. The `ma` (max-age) value tells the client how long to remember and prefer HTTP/3 without re-advertising.

Some DNS configurations also include HTTPS resource records that can hint at ALPN values, allowing clients to know about HTTP/3 availability before the first TCP connection, but Alt-Svc remains the primary mechanism in wide deployment.

The practical consequence: in a browser's network panel, you will sometimes see the first request to an origin negotiated as HTTP/2 and subsequent requests as HTTP/3. This is normal; it is the Alt-Svc race playing out. Different requests to the same page might show different versions if the race was close.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: TCP plus TLS handshake, ALPN offers h2 and http/1.1
    Server-->>Client: ALPN selects h2
    Client->>Server: GET / over h2
    Server-->>Client: 200 OK, Alt-Svc h3 available for 86400s
    Note over Client: Opens a QUIC connection in parallel
    Client->>Server: QUIC handshake, ALPN selects h3
    Server-->>Client: Subsequent requests served over h3
```
*The first connection to a new origin negotiates h2 over TCP; only after the Alt-Svc hint arrives does the client race a QUIC connection to h3.*

---

### A note on deployment reality

HTTP/2 is now overwhelmingly common. Any modern web server (nginx, Apache, Caddy, cloud load balancers) supports it, and most CDNs have supported it for years. HTTP/3 adoption has grown substantially; major CDNs (Cloudflare, Fastly, Google Cloud CDN, and others) support it, and most browsers support it. UDP port 443 is, however, blocked by some corporate firewalls and older network hardware, which is why the QUIC-to-TCP fallback path matters.

The performance difference between versions is highly context-dependent. On a fast, reliable broadband connection, you may observe little difference between HTTP/1.1, HTTP/2, and HTTP/3 — the network is not the bottleneck. On a congested mobile network with packet loss, the difference between HTTP/2 and HTTP/3 can be significant. The versions are optimisations for different threat models, not universal upgrades.

---

## The workflow (copy this)

Use these steps to diagram a multi-asset load and identify the negotiated version in practice.

**Step 1 — Choose your specimen page.**
Pick a page that loads a meaningful number of sub-resources: a homepage, a news article with images. Avoid single-page content or pages behind authentication for simplicity.

**Step 2 — Open the browser network panel.**
In Chrome DevTools or Firefox: F12 → Network tab. Check "Disable cache" to force a cold load. Enable the "Protocol" column if it is not visible (right-click any column header and add it).

**Step 3 — Load the page and inspect the protocol column.**
Each row shows the HTTP version used for that request: `http/1.1`, `h2`, `h3`. Note which version the first navigation request uses, and whether subsequent requests shift to a different version.

**Step 4 — Identify the Alt-Svc upgrade.**
If you see a mix of `h2` and `h3`, sort by waterfall start time. The earliest requests likely used `h2`; later requests (once the Alt-Svc header was received and QUIC connected) used `h3`. Confirm by clicking the first `h2` request and checking its response headers for an `Alt-Svc` entry.

**Step 5 — Sketch the HOL diagram for each version.**
Draw three horizontal timelines — one per version. Each timeline represents a connection (or connections for HTTP/1.1). Place rectangles on each timeline representing asset transfers. Mark:
- HTTP/1.1: six lanes (six parallel connections); assets serialise within each lane; lost packet stalls one lane.
- HTTP/2: one wide lane; multiple coloured streams interleave; a lost TCP packet annotated as "freezes all streams."
- HTTP/3: one wide lane; multiple coloured streams interleave; a lost UDP packet annotated as "freezes only its stream."

**Step 6 — Trace the negotiation path.**
On your diagram, add a box labelled "TLS handshake" on each connection. For HTTP/1.1, show six handshakes. For HTTP/2, show one handshake with ALPN (`h2` selected). For HTTP/3, show the first TCP connection negotiating `h2`, the `Alt-Svc` header emitted, and a subsequent QUIC connection negotiating `h3` via ALPN inside the QUIC handshake.

**Step 7 — Annotate domain sharding as an anti-pattern for HTTP/2.**
On the HTTP/2 diagram, add a note: if the origin had sharded to three hostnames, each shard would require its own connection, destroying the single-connection multiplexing benefit and multiplying handshake cost.

---

## Produce the artifact

Copy and complete the following diagram template. Fill in the asset names with real or representative filenames. Extend or shorten lanes as needed; the structure is what matters.

```
=======================================================================
MULTI-ASSET LOAD DIAGRAM — Three HTTP Versions
=======================================================================

Assets loaded by the page (example set — substitute real names):
  A  index.html       ~5 KB   (navigation)
  B  main.css         ~40 KB
  C  app.js           ~120 KB
  D  logo.png         ~15 KB
  E  hero.webp        ~200 KB
  F  analytics.js     ~25 KB

-----------------------------------------------------------------------
HTTP/1.1  (6 parallel connections to origin; keep-alive)
-----------------------------------------------------------------------

  Conn 1: [A: index.html --------]
  Conn 2:                 [B: main.css ------][F: analytics.js ----]
  Conn 3:                 [C: app.js ---------------------------]
  Conn 4:                 [D: logo.png -----]
  Conn 5:                 [E: hero.webp --------------------------------]
  Conn 6:                 (idle)

  Each Conn N opened with its own TCP+TLS handshake (cost: ~1-2 RTTs each).
  HOL BLOCKING: if a packet is lost on Conn 3, only Conn 3 stalls.
                Conns 1,2,4,5 keep flowing.
  COST:  6× TLS handshakes. 6× congestion windows start from slow-start.

-----------------------------------------------------------------------
HTTP/2  (1 connection; multiplexed streams; ALPN negotiated h2)
-----------------------------------------------------------------------

  One TCP+TLS handshake (ALPN: h2 selected).

  Stream 1 (A: index.html)    [====]
  Stream 3 (B: main.css)            [========]
  Stream 5 (C: app.js)              [=======================]
  Stream 7 (D: logo.png)            [=======]
  Stream 9 (E: hero.webp)           [================================]
  Stream 11(F: analytics.js)        [=========]

  All streams interleaved on ONE TCP connection.
  HOL BLOCKING: a lost TCP packet *** FREEZES ALL STREAMS ***
                until the packet is retransmitted.
                (Annotate the loss point on the timeline as !! FREEZE !!)

  ANTI-PATTERN: domain sharding splits streams across connections,
                destroying multiplexing and multiplying handshakes.

-----------------------------------------------------------------------
HTTP/3  (1 QUIC connection; per-stream delivery; UDP port 443)
-----------------------------------------------------------------------

  NEGOTIATION PATH:
    1. First visit: TCP connection → ALPN selects h2
    2. Server responds with: Alt-Svc: h3=":443"; ma=86400
    3. Client opens QUIC connection → ALPN inside QUIC selects h3
    4. Subsequent loads use h3 directly (or race TCP vs QUIC)

  QUIC handshake: 1 RTT (0-RTT on resumption).
  TLS 1.3 folded in — no separate TLS handshake round trip.

  Stream 1 (A: index.html)    [====]
  Stream 3 (B: main.css)            [========]
  Stream 5 (C: app.js)              [=======================]
  Stream 7 (D: logo.png)            [=======]
  Stream 9 (E: hero.webp)           [================================]
  Stream 11(F: analytics.js)        [=========]

  HOL BLOCKING: a lost UDP packet affects ONLY its stream.
                Other streams continue unaffected.
                (Annotate: Stream 5 pauses, all others keep flowing.)

  CONNECTION MIGRATION: if device switches Wi-Fi → cellular mid-load,
                        connection ID persists; streams resume.

=======================================================================
VERSION NEGOTIATION SUMMARY
=======================================================================

  HTTP/1.1:  no negotiation; default when no upgrade available
  HTTP/2:    ALPN during TLS handshake (client offers ["h2","http/1.1"];
             server selects "h2")
  HTTP/3:    Alt-Svc advertisement on prior connection; client races
             QUIC vs TCP; ALPN inside QUIC handshake selects "h3"

=======================================================================
```

---

## Pitfalls

**Pitfall 1: Expecting HTTP/2 to fix latency on lossy links — "It should be faster, but it isn't."**
The tell: a page loads perceptibly slower over an LTE connection after upgrading to HTTP/2, or load time improves when you artificially throttle in DevTools to a "bad mobile" profile.
Fix: remember that HTTP/2 eliminates *application-layer* head-of-line blocking but not *transport-layer* HOL blocking. On links with meaningful packet loss (mobile, satellite, congested Wi-Fi), the single TCP connection means a single lost packet freezes everything. HTTP/3 is the fix here, not HTTP/2 tuning. If HTTP/3 is not available, HTTP/1.1's multiple connections can outperform HTTP/2 on very lossy links.

**Pitfall 2: Domain sharding on an HTTP/2 server.**
The tell: a site built for HTTP/1.1 performance still shards assets across `static1.example.com` and `static2.example.com`, and the DevTools protocol column shows `h2` on each origin with separate connection rows.
Fix: consolidate assets to one origin. HTTP/2 multiplexing only works within a single connection to a single origin. Sharding forces multiple connections, each requiring its own handshake, and splits the multiplexing benefit across connections. The same assets served from one origin over one HTTP/2 connection will almost always be faster. Remove DNS shards; redirect them to the canonical origin.

**Pitfall 3: Assuming server push is a net win.**
The tell: a service worker or server configuration pushes CSS and JS alongside every HTML response, and cache hit rates for those assets are high — meaning the browser already had them.
Fix: server push sends resources without knowing the client's cache state. If the browser already cached the pushed asset, the pushed bytes are wasted bandwidth and the push competes with the navigation request for the connection's capacity. Use `103 Early Hints` with `Link: rel=preload` instead: it gives the browser advance notice of upcoming requests while respecting the cache, and it is implemented in major CDNs. Disable server push in your HTTP/2 configuration unless you have measured that it helps in your specific traffic profile.

**Pitfall 4: Thinking HTTP/3 is a new HTTP semantics.**
The tell: a developer asks "do I need to rewrite my API for HTTP/3?" or "does HTTP/3 change status codes?"
Fix: no, and no. HTTP/3 is a new wire encoding. The methods, status codes, header names, and all semantic behaviour are identical to HTTP/1.1 and HTTP/2. The application layer — route handlers, middleware, client fetch calls — is unaware of the wire version. HTTP/3 is a transport-level optimisation managed by the browser and server infrastructure, not by application code.

**Pitfall 5: Thinking QUIC is insecure because it runs over UDP.**
The tell: a security review flags QUIC as "unencrypted UDP traffic" because UDP itself has no security guarantees, or a firewall policy blocks UDP 443 under the assumption that encrypted traffic must be TCP 443.
Fix: QUIC mandates TLS 1.3 as an integral part of its protocol. You cannot establish a QUIC connection without completing the TLS 1.3 handshake; it is not a bolt-on. All HTTP/3 data is encrypted. The security model is equivalent to HTTP/2 over TLS. The firewall concern is real in practice — many enterprise firewalls do block UDP 443, which is why browsers fall back to TCP/HTTP/2 — but this is a compatibility concern, not a security concern.

**Pitfall 6: Concluding from DevTools that a site "uses HTTP/3" or "doesn't" based on one request.**
The tell: looking at a single row in the network panel, seeing `h2`, and concluding HTTP/3 is not supported.
Fix: the first request to an origin will often be `h2` even when the server supports HTTP/3, because the Alt-Svc advertisement has not been received yet. Click around; subsequent loads (once the Alt-Svc is cached) will show `h3`. The mix of versions within a single page load is expected. To see HTTP/3 from the first request, you need either a pre-populated Alt-Svc cache (from a prior visit) or a DNS HTTPS record advertising ALPN values.

---

## Terms used

- **HTTP/1.1** — The version of HTTP standardised in 1997 and revised in 2014; sends requests and responses as human-readable text; supports keep-alive but serialises responses per connection.
- **HTTP/2** — The version of HTTP standardised in 2015; introduces binary framing, stream multiplexing, HPACK header compression, and stream prioritisation, all over a single TCP connection.
- **HTTP/3** — The version of HTTP that runs over QUIC rather than TCP; retains HTTP semantics while eliminating TCP head-of-line blocking, reducing handshake round trips, and enabling connection migration.
- **keep-alive** — A mode where a TCP connection is kept open after a response so that subsequent requests to the same server can reuse it without a new handshake. Default in HTTP/1.1.
- **pipelining** — An HTTP/1.1 feature allowing multiple requests to be sent without waiting for the previous response; rarely deployed because responses had to arrive in request order, and buggy intermediaries broke it.
- **head-of-line blocking** — A condition where one blocked message prevents all subsequent messages behind it from being delivered. In HTTP/1.1 it occurs at the application layer (one response per connection); in HTTP/2 it occurs at the TCP transport layer (one lost packet stalls all streams).
- **multiplexing** — The ability to carry multiple independent request-response exchanges simultaneously over one connection, interleaving their frames and delivering each independently.
- **stream** — A logical, bidirectional channel within an HTTP/2 or HTTP/3 connection, identified by a stream ID, carrying one request-response pair.
- **binary framing** — The HTTP/2 mechanism of encoding all messages as structured binary frames with fixed-field headers, including a stream ID, rather than as human-readable text.
- **HPACK** — The header compression format used by HTTP/2; maintains a shared table of recently seen header name-value pairs on each connection and replaces repeated headers with short integer references.
- **header compression** — Any mechanism that reduces the size of HTTP headers transmitted on the wire; HPACK for HTTP/2, QPACK for HTTP/3.
- **server push** — An HTTP/2 feature allowing a server to proactively send resources to a client before they are requested; largely abandoned in practice due to cache-blindness and CDN support gaps.
- **QUIC** — A transport protocol developed by Google and standardised by the IETF; runs over UDP, implements per-stream reliability, folds in TLS 1.3, and supports connection migration.
- **UDP** — User Datagram Protocol; a connectionless transport protocol that sends packets with no reliability, ordering, or congestion control guarantees; used as the substrate for QUIC because its simplicity allows QUIC to implement its own semantics in userspace.
- **connection migration** — QUIC's ability to survive an IP address change (e.g., Wi-Fi to cellular) by identifying connections via an opaque connection ID rather than the four-tuple of IP addresses and ports.
- **connection ID** — An opaque identifier assigned to a QUIC connection during its handshake; embedded in each QUIC packet; allows the connection to persist across network address changes.
- **ALPN** — Application-Layer Protocol Negotiation; a TLS extension in which the client advertises a list of supported protocol identifiers and the server selects one during the TLS handshake; used to negotiate `h2` or `h3`.
- **Alt-Svc** — Alternative Services; a response header (or HTTP/2 frame) by which a server advertises that it is also reachable via a different protocol or address, commonly used to announce HTTP/3 availability.
- **domain sharding** — The practice of spreading assets across multiple hostnames to bypass browser per-origin connection limits under HTTP/1.1; counterproductive under HTTP/2 because it fragments multiplexing across multiple connections.

---

## Going deeper

**Read:**
- The IETF specifications for HTTP/2 (RFC 9113) and HTTP/3 (RFC 9114) are dense but readable if you skim the introductory sections and the framing layer descriptions. The QUIC transport spec is RFC 9000.
- Cloudflare's engineering blog has published several qualitative articles on the real-world performance of HTTP/3 in different network conditions — loss-heavy vs. low-latency links — without fabricating specific numbers. Search for "HTTP/3 performance" there.
- The Chrome team's documentation on the network stack describes how ALPN and Alt-Svc racing work in practice.

**Practice:**
- Load a major CDN-backed site (one that is publicly known to support HTTP/3, such as a Google or Cloudflare property) in Chrome with DevTools open and Protocol column visible. Reload several times. Observe when the version shifts from `h2` to `h3` and find the Alt-Svc header that triggered it.
- Use `curl --http2 -v https://example.com` and `curl --http3 -v https://example.com` (if your curl build supports it) to see the negotiation output directly in the terminal.
- Intentionally configure domain sharding on a local HTTP/2 server and measure the waterfall before and after consolidating to a single origin. The difference is instructive even in a localhost environment.

**Bridge to Rung 9 — The Critical Rendering Path:**
The versions we studied in this lesson describe how bytes travel across the wire to the browser. Once they arrive — once the HTTP/3 streams have delivered their payloads and the browser has the HTML, CSS, JavaScript, and image bytes in memory — an entirely different pipeline begins. The browser must parse those bytes, build the DOM and CSSOM, identify which resources block rendering, execute scripts, compute layout, paint, and composite layers onto the screen. This pipeline has its own blocking points and its own set of metrics. Rung 9 picks up exactly at the moment the last byte lands.
