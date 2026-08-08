# HTTP/1.1 vs. 2 vs. 3 — Multiplexing and Head-of-Line Blocking

> **Protocol evolution as problem-solving**: each HTTP version exists because the previous one had a specific, measurable bottleneck — and that bottleneck has a name.

**Tier:** Intermediate  ·  **Lesson handle:** Capture or diagram the same multi-asset page load over HTTP/1.1, /2, and /3, and explain exactly where head-of-line blocking occurs in each (connection-level, TCP-level, eliminated) and why HTTP/3's move to QUIC over UDP changes the failure mode.

---

## Intuition

Imagine a coffee shop with a single counter and one rule: the barista takes your order, makes your drink completely, hands it over, *then* takes the next order. No parallelism. If you order a complicated frappuccino, everyone behind you waits — even the person who just wants a plain black coffee. That waiting is **head-of-line blocking**: the line can only move as fast as whatever is at the head of it.

Now imagine the shop installs a second counter. Better — two drinks can be made simultaneously. But there are still two independent lines. If the frappuccino person is at counter 1 and the black coffee person is at counter 2, the black coffee is done in 30 seconds while counter 1 is still blending. That is roughly what browsers did with HTTP/1.1: open multiple parallel connections to work around the one-at-a-time constraint.

HTTP/2 redesigns the counter entirely. One counter, but the barista can interleave work — they pull espresso shots for drink A while steaming milk for drink B. Multiple orders in flight, one counter, everything prioritised and interleaved. This is **multiplexing**.

But here is the catch with HTTP/2: the entire counter shares one cash-register terminal (TCP). If the terminal freezes — say, a packet gets lost on the network — *every* drink in progress is paused until the terminal comes back, even the drinks that have nothing to do with the lost packet. That is TCP-level head-of-line blocking, and it is the problem HTTP/2 cannot solve.

HTTP/3 replaces the cash-register terminal with a new system (QUIC over UDP) where each order has its own independent receipt. If one receipt jams, only that order pauses. Everything else keeps moving.

The whole history of HTTP is just the industry finding each version of the jam and building a counter that routes around it.

---

## What's Actually Happening

### HTTP Semantics: The Stable Core

Before diving into wire formats, note what *does not change* across versions: the semantics of HTTP. Methods (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD`, `OPTIONS`) mean the same thing in all three versions. Status codes (200, 301, 404, 500, etc.) are identical. Headers like `Content-Type`, `Authorization`, `Cache-Control`, and `ETag` carry the same meaning. Cookies work the same way.

What changes across versions is purely the **wire format** — how those semantics are encoded and transported between client and server. This is a deliberate design principle: applications can (mostly) ignore which version is in use; the protocol negotiation happens transparently at the transport layer.

### HTTP/1.1 — Text, Pipelines, and the Connection Tax

HTTP/1.1 is a **text-based protocol**. A request looks roughly like:

```
GET /style.css HTTP/1.1
Host: example.com
Accept: text/css
Connection: keep-alive

```

The server responds with headers (also text), a blank line, then the body. One request is sent, one response is received, and only then can the next request be sent over that connection.

**Keep-alive** was HTTP/1.1's first upgrade over HTTP/1.0. Rather than closing the TCP connection after each exchange (paying the full three-way handshake cost every time), keep-alive allows the connection to persist across multiple sequential requests. This is a big improvement — but the requests are still sequential on that connection.

**Pipelining** was specified to allow sending multiple requests without waiting for each response. In theory it should have helped. In practice, servers and intermediaries (proxies, CDNs) implemented it inconsistently, and browsers largely disabled it. The problem: responses still had to come back *in the same order the requests were sent*. If request 3 is fast but request 1 is slow, response 3 has to wait behind response 1. This is **connection-level head-of-line blocking**.

The real-world workaround browsers settled on: open **multiple parallel TCP connections** to the same server (typically around six connections per origin, though verify current browser limits in their documentation). Six parallel connections means six parallel streams — but also six times the connection setup overhead, six times the TCP slow-start ramp-up, and six times the TLS handshake cost (from L05). It works, but it is expensive and arbitrary.

**The connection tax in numbers:** A single page load might need 30–80 assets: HTML, CSS files, JavaScript bundles, images, fonts. With six parallel connections and strict sequencing on each, assets queue. The browser must also decide which assets to request first, because it can only issue six simultaneous requests at a time. Assets that unblock rendering (CSS, critical JS) compete with images and analytics scripts for the same six slots.

### HTTP/2 — Binary Frames and Multiplexing

HTTP/2 was designed by Google as SPDY and then standardised. It makes three foundational changes:

**1. Binary framing layer.** Instead of text, every message is broken into binary **frames**. A frame has a fixed header (containing the stream ID, frame type, length, and flags) followed by a payload. This makes parsing faster and less error-prone than text.

**2. Streams.** A **stream** is a logical, bidirectional channel inside a single TCP connection. Each request/response pair gets its own stream ID. The client can open many streams simultaneously — the exact limit is negotiable but typically in the dozens to hundreds. Every frame carries the ID of the stream it belongs to, so frames from different streams can be interleaved on the wire and the receiver reconstructs each stream independently.

**3. Multiplexing.** Because frames from different streams are interleaved, a slow response on stream 5 does not block a fast response on stream 7. One TCP connection carries all traffic. The browser no longer needs to open six parallel connections; one connection handles everything, often more efficiently.

HTTP/2 also adds **header compression** (HPACK), which removes the redundancy of sending the same headers (like `Host`, `Accept-Encoding`, `Authorization`) on every single request. In HTTP/1.1, headers are repeated verbatim on each request. HPACK maintains a shared compression table between client and server so repeated headers are sent as tiny indices rather than full strings. This meaningfully reduces overhead, especially for APIs that make many small requests with large auth headers.

**Server push** was another HTTP/2 feature: the server can proactively send assets (like a CSS file) before the client asks, because the server knows the client will need them. In practice, push was tricky to implement correctly, and many deployments found it complicated to tune without over-pushing. Its importance has faded.

**The TCP head-of-line blocking problem.** HTTP/2 solved connection-level head-of-line blocking completely. But it created — or rather revealed — a new one at the TCP layer.

TCP delivers a byte stream in order. If a TCP segment (a packet) is lost, TCP does not deliver later segments to the application layer until the lost segment is retransmitted and received. This is correct by TCP's contract: in-order delivery. But HTTP/2 put all of its streams onto a single TCP connection. When a packet is lost, *every stream on that connection* stalls, not just the stream that needed that packet.

Imagine streams 1, 3, 5, 7, and 9 are all in flight. A packet carrying data for stream 3 is dropped. TCP stalls all five streams — streams 1, 5, 7, and 9 could have continued delivering their data, but TCP cannot hand any of it to HTTP/2 until stream 3's gap is filled. The multiplexing that HTTP/2 painstakingly achieved at the application layer is completely undermined by TCP's in-order guarantee at the transport layer.

On a reliable network (most data-center-to-data-center traffic) this is rarely noticeable. On a lossy network — cellular, Wi-Fi, satellite — it is a real and measurable problem. Studies comparing HTTP/1.1 and HTTP/2 on lossy networks sometimes showed HTTP/1.1 performing *better*, because HTTP/1.1's six parallel TCP connections meant a loss on one connection stalled only that connection's stream, while the others kept flowing.

### HTTP/3 — QUIC and Per-Stream Delivery

HTTP/3 does not try to fix HTTP/2's TCP problem. It replaces TCP entirely.

**QUIC** (originally a Google project, now an IETF standard) is a transport protocol that runs over **UDP**. UDP is connectionless and provides no delivery guarantees — it just sends datagrams and does not care if they arrive. QUIC builds reliability, ordering, and congestion control on top of UDP, but with a crucial architectural difference from TCP: **streams in QUIC are independent**.

In QUIC, each stream has its own flow control and its own ordering guarantee. If a packet carrying data for stream 3 is lost, only stream 3 stalls waiting for retransmission. Streams 1, 5, 7, and 9 receive their data immediately and keep flowing. This eliminates TCP-level head-of-line blocking at the source.

QUIC also provides:

**Faster connection setup.** A TLS 1.3 over TCP connection requires one round trip for TCP (the three-way handshake), then either one or two round trips for TLS. QUIC combines the transport handshake and TLS handshake into a single exchange. A new connection takes **one round trip** (1-RTT) to establish, and a resumed connection to a server the client has talked to before can take **zero round trips** (0-RTT), sending application data in the very first packet. At 100ms of round-trip latency, cutting two RTTs off connection setup is substantial.

**Connection migration.** A QUIC connection is identified by a **connection ID** chosen by the endpoints, not by the four-tuple (source IP, source port, destination IP, destination port) that TCP uses. This means when your phone switches from Wi-Fi to cellular — changing its IP address — a QUIC connection can survive the transition. The connection ID stays the same; both endpoints recognise it and continue. A TCP connection over the same scenario breaks entirely and must reconnect.

**Built-in encryption.** QUIC requires TLS 1.3. There is no unencrypted QUIC. The protocol handshake and the TLS negotiation are interleaved by design.

HTTP/3 is the HTTP semantics layer (methods, status codes, headers — same as always) mapped onto QUIC streams rather than TCP streams. The binary framing concept from HTTP/2 remains, but header compression uses a new scheme called **QPACK** rather than HPACK (because HPACK had assumptions about in-order delivery that QUIC does not guarantee).

**The failure mode shift.** HTTP/3 does not eliminate packet loss — the network still loses packets. But the *failure mode* is different. With HTTP/3, a lost packet affects only the stream(s) that needed that packet's data. The impact is localised and proportional. With HTTP/2 over TCP, a single lost packet freezes the entire connection until retransmission completes.

**A note on middleboxes.** QUIC over UDP has faced real-world friction because many enterprise firewalls, NAT devices, and middleboxes were configured to block or rate-limit UDP on port 443 (the standard QUIC port). They were written when TCP on port 443 was assumed. When clients encounter this, they typically fall back to HTTP/2 over TCP. Verify current browser and server fallback behaviour in up-to-date documentation.

---

## The Workflow (Copy This)

This procedure lets you observe the real difference between HTTP versions on a page load you control.

**1. Pick a multi-asset page to observe.**

You need a page that loads several resources: HTML, CSS, JS, and images are ideal. Your own project works well, or use a simple static site. The more assets the better — the difference between protocol versions is more visible with 20+ assets than with 3.

**2. Open browser DevTools, go to the Network tab.**

In Chrome or Firefox: `F12` → Network tab. Make sure the tab is open *before* you load the page (so it captures everything from the start).

**3. Enable the Protocol column.**

In Chrome DevTools Network tab: right-click the column headers → check "Protocol". This shows `http/1.1`, `h2`, or `h3` next to each request.

**4. Load the page and look at the Waterfall.**

The waterfall chart is your primary artifact. Each row is a request; the bar shows its timeline. Look for:

- **Stairstepping (HTTP/1.1 pattern):** Requests queue, then a batch of six fires, then another batch. The staircase shape is visible — you can count the connection parallelism.
- **Fan-out (HTTP/2 pattern):** Most requests start at nearly the same time, overlapping heavily. The waterfall looks compressed horizontally because one connection carries everything in parallel.
- **Protocol label per request:** Confirm you are actually seeing the protocol you expect. Servers often negotiate the best mutually supported version automatically.

**5. Throttle the network to simulate packet loss.**

In Chrome DevTools: Network tab → "No throttling" dropdown → "Add..." → create a custom profile with packet loss enabled (or use "Slow 3G" to simulate a high-latency link). Reload with throttling on. This is when the TCP head-of-line blocking problem in HTTP/2 becomes visible as periodic stalls affecting many streams at once.

**6. Compare connection counts.**

In the DevTools Network tab, filter to a single domain. Look at the bottom status bar — it often shows total requests and active connections. With HTTP/1.1 you should see multiple connections. With HTTP/2 you should see one (or very few). This validates the architectural difference.

**7. Check TLS timing.**

Click an individual request → Timing tab. You will see `DNS lookup`, `Initial connection`, `SSL`, `TTFB` (time to first byte), and `Content download`. Compare these across a cold load (new connection, full TLS handshake) and a warm load (connection reused). HTTP/2 amortises the SSL cost across all requests. QUIC/HTTP/3 cuts the initial connection time further.

**8. Record your observations in the artifact template below.**

---

## Produce the Artifact

Fill in this table for your page load. Run the load three times per row and use representative values.

```
Page: _________________________
Date: _________________________
Network condition: ____________ (e.g., "no throttle", "Slow 3G", "100ms added latency")

| Metric                         | HTTP/1.1  | HTTP/2   | HTTP/3   |
|-------------------------------|-----------|----------|----------|
| Protocol shown in DevTools    | http/1.1  | h2       | h3       |
| Number of TCP connections     |           |          | (QUIC)   |
| Total load time (ms)          |           |          |          |
| Time to first byte (ms)       |           |          |          |
| Number of assets loaded       |           |          |          |
| Waterfall shape               | staircase | fan-out  |          |
| Stalls visible during loss?   |           | yes (all)| (per-stream only) |
```

**Head-of-line blocking column, explained in your own words:**

```
HTTP/1.1 HOL location: ________________________________________
  (Answer: at the connection level — one request at a time per connection)

HTTP/2 HOL location:   ________________________________________
  (Answer: at the TCP level — a lost packet stalls ALL streams on the connection)

HTTP/3 HOL location:   ________________________________________
  (Answer: eliminated at both levels — QUIC streams are independent)
```

**Diagram: same page load, three protocols**

Draw or sketch (ASCII is fine) the sequence of connections and requests for a page with 12 assets:

```
HTTP/1.1 (6 parallel connections):
  Conn 1: [asset 1]--------[asset 7]---------
  Conn 2: [asset 2]--------[asset 8]---------
  Conn 3: [asset 3]--------[asset 9]---------
  Conn 4: [asset 4]--------[asset 10]--------
  Conn 5: [asset 5]--------[asset 11]--------
  Conn 6: [asset 6]--------[asset 12]--------
  Time:   |--- batch 1 ---|--- batch 2 ------|
  (Note: 12 assets require 2 sequential batches, even though you have 6 connections)

HTTP/2 (1 TCP connection, 12 streams):
  Conn 1, Stream 1:  [asset 1 ]------
  Conn 1, Stream 2:  [asset 2 ]----
  Conn 1, Stream 3:  [asset 3 ]---------
  Conn 1, Stream 4:  [asset 4 ]-----
  ...all 12 start nearly simultaneously...
  *** PACKET LOSS: TCP stalls ALL 12 streams until retransmit ***

HTTP/3 (1 QUIC connection, 12 streams):
  QUIC Stream 1:  [asset 1 ]------
  QUIC Stream 2:  [asset 2 ]----
  QUIC Stream 3:  [asset 3 ]---------
  QUIC Stream 4:  [asset 4 ]-----
  ...all 12 start nearly simultaneously...
  *** PACKET LOSS: only the affected stream(s) pause; others continue ***
```

---

## Pitfalls

**Pitfall 1: Assuming HTTP/2 is always faster than HTTP/1.1.**

HTTP/2 wins on reliable networks with many assets. On lossy networks (cellular, flaky Wi-Fi) it can be slower than HTTP/1.1 because of TCP-level head-of-line blocking affecting the single shared connection. HTTP/1.1's six connections lose only one at a time to a loss event. Always measure; never assume.

*Fix:* Test under simulated packet loss (DevTools custom throttling profile). If HTTP/2 shows broad stalls during loss while HTTP/1.1 keeps some connections flowing, you have found the failure mode in action.

**Pitfall 2: Confusing the two kinds of head-of-line blocking.**

"Head-of-line blocking" is used to mean two different things in HTTP contexts: (a) the connection-level blocking in HTTP/1.1 where only one request can be outstanding per connection, and (b) the TCP-level blocking in HTTP/2 where a lost packet stalls all streams. They are different problems at different layers.

*Fix:* Always qualify: "HTTP/1.1 connection-level HOL blocking" vs. "HTTP/2 TCP-level HOL blocking." This prevents confusion when reading documentation or RFCs.

**Pitfall 3: Thinking HTTP/3 eliminates packet loss.**

It does not. Packets still get lost. What HTTP/3 changes is the *blast radius* of a loss event. With TCP, one lost packet stops the whole connection. With QUIC, one lost packet stops only the stream(s) that needed that data. On a network with 1% packet loss and 10 streams, TCP-over-HTTP/2 will have all 10 streams stall for every loss; QUIC-over-HTTP/3 will statistically stall only the one affected stream.

*Fix:* Think of it as a failure localisation improvement, not a loss-elimination improvement.

**Pitfall 4: Expecting HTTP/3 everywhere.**

HTTP/3 requires QUIC, which requires UDP on port 443 not being blocked. Many corporate firewalls and legacy network equipment block or severely rate-limit UDP traffic on that port. Browsers fall back to HTTP/2 automatically in this case, which is correct behaviour — but it means HTTP/3's benefits are not universally available. Server-side, not all web servers or reverse proxies support HTTP/3 yet; check current support status in the documentation for your stack.

*Fix:* Check the Protocol column in DevTools to confirm which version is actually negotiated. Do not assume HTTP/3 is in use just because your server claims to support it.

**Pitfall 5: Treating header compression as a minor footnote.**

HPACK (HTTP/2) and QPACK (HTTP/3) header compression matter more than they seem on first inspection. APIs that make many requests with large `Authorization` or `Cookie` headers can see meaningful bandwidth reductions. On mobile, where bandwidth is constrained, this compounds with multiplexing to make a real difference.

*Fix:* When profiling API-heavy applications on mobile, check transferred bytes in DevTools — not just timing. If `Authorization` headers are large and repeated, HTTP/2+ is providing compression you would lose if you forced HTTP/1.1.

**Pitfall 6: Confusing HTTP version with TLS version.**

These are independent. You can have HTTP/1.1 over TLS 1.3, or HTTP/2 over TLS 1.2 (though HTTP/2 in practice requires TLS 1.2 as a minimum). HTTP/3 requires TLS 1.3, full stop — QUIC has it built in.

*Fix:* In DevTools, the Security tab or the per-request security panel shows TLS version separately from HTTP version. Check both independently when diagnosing.

**Pitfall 7: Forgetting that HTTP/2 server push was mostly abandoned.**

HTTP/2 server push was hyped as a way to proactively send assets. In practice, it was hard to tune correctly, frequently over-pushed (sending assets already in the browser cache), and had poor support across CDNs. HTTP/3 (QUIC-based HTTP) initially carried push forward, but many implementations have deprioritised it. Browser support has been partially or fully removed in some cases.

*Fix:* Verify current browser and server support status before building a caching or performance strategy around server push. Do not treat it as a reliable, production-ready feature without checking current documentation.

---

## Terms Used

**Binary framing layer** — HTTP/2's mechanism for breaking all communication into discrete binary frames, each tagged with a stream ID, type, length, and flags. Replaces HTTP/1.1's text-based message format.

**Connection-level head-of-line blocking** — The HTTP/1.1 constraint where only one request can be in flight at a time on a given TCP connection, causing later requests to queue behind the current one regardless of their size or complexity.

**HPACK** — The header compression scheme used in HTTP/2. Maintains a shared dynamic table of recently sent headers between client and server, allowing repeat headers to be sent as small index references instead of full strings.

**HTTP/2** — The second major version of HTTP, standardised in 2015. Uses binary framing and multiplexing to carry multiple request/response streams over a single TCP connection. Solves connection-level HOL blocking but introduces TCP-level HOL blocking.

**HTTP/3** — The third major version of HTTP, standardised in 2022. Runs over QUIC instead of TCP, giving each stream independent delivery and eliminating TCP-level HOL blocking. Requires TLS 1.3.

**Keep-alive** — An HTTP/1.1 mechanism that allows a TCP connection to persist across multiple sequential request/response exchanges, avoiding the cost of a new TCP (and TLS) handshake for each request.

**Multiplexing** — The ability to carry multiple independent streams of data over a single connection simultaneously, with frames from different streams interleaved on the wire.

**0-RTT / 1-RTT** — QUIC connection setup times. A new QUIC connection to an unknown server takes 1 round trip (combining transport and TLS handshakes). A resumed connection to a previously visited server can send application data in the very first packet (0 round trips for the handshake, though with some security caveats — verify current TLS 1.3 0-RTT security considerations).

**QPACK** — The header compression scheme used in HTTP/3. Similar in spirit to HPACK but redesigned to work with QUIC's out-of-order stream delivery, since HPACK had implicit assumptions about in-order delivery that QUIC does not provide.

**QUIC** — A transport protocol built on UDP, originally developed by Google and standardised by the IETF. Provides reliability, congestion control, and encryption at the transport layer with per-stream independent delivery. The transport foundation of HTTP/3.

**Server push** — An HTTP/2 feature where the server can proactively send resources to the client before the client requests them, based on the server's knowledge that the client will need them. Largely deprecated in practice.

**Stream** — In HTTP/2 and HTTP/3, a single logical bidirectional channel inside a multiplexed connection, carrying one request/response pair. Identified by a stream ID. Streams on QUIC are independent; streams on TCP share the connection's ordering guarantees.

**TCP-level head-of-line blocking** — The HTTP/2 failure mode where a lost TCP packet causes TCP to stall delivery of all data for all streams on the connection until the lost packet is retransmitted, because TCP guarantees in-order delivery to the application layer.

**Time to First Byte (TTFB)** — The elapsed time from the client sending a request to receiving the first byte of the response. Includes connection setup, TLS negotiation, server processing time, and network transit. Visible in DevTools Timing panel.

**Waterfall chart** — The DevTools Network tab visualisation where each request is a horizontal bar showing its timeline, and bars are stacked vertically. The shape of the waterfall reveals the concurrency model in use: staircase patterns indicate sequential batches (HTTP/1.1); overlapping fan-outs indicate multiplexing (HTTP/2 or HTTP/3).

---

## Going Deeper

**Practice with curl.** `curl --http1.1`, `curl --http2`, and `curl --http3` (where supported) let you explicitly request a protocol version and see the headers and timing for a single request. Combine with `curl -v` for verbose output including the TLS handshake. This gives you a command-line view of the same protocol negotiation you see in DevTools.

**Study QUIC in more detail.** The IETF QUIC working group published the core specs as RFCs 8999–9002 and RFC 9000. The Cloudflare and Google engineering blogs have accessible summaries of the design decisions and real-world performance data. These are worth reading after you have the mental model from this lesson.

**Understand protocol negotiation.** HTTP version is negotiated automatically — clients and servers agree on the best mutually supported version. For TLS connections, this happens via the **ALPN** (Application-Layer Protocol Negotiation) TLS extension, where the client advertises which protocols it supports (`h2`, `h3`) and the server selects one. For QUIC/HTTP/3, discovery often happens via the `Alt-Svc` response header, which tells the client "I also support HTTP/3 on this port — try it next time":

```http
Alt-Svc: h3=":443"; ma=86400
```

Understanding this negotiation helps you debug why a connection uses HTTP/1.1 when you expected HTTP/2.

**Connect to the next rung.** Now that you understand how HTTP traffic flows — multiplexed streams or sequential connections — you are ready to reason about the infrastructure that sits *in front* of your server: NAT devices, firewalls, load balancers, and proxies. These are the topic of the next two rungs. A load balancer that terminates HTTP/2 and speaks HTTP/1.1 to your backends, for example, loses the multiplexing benefit at exactly the point where it was supposed to help. Understanding the protocol gives you the vocabulary to ask the right questions about where in the stack the bottleneck actually lives.

---

*Previous lesson: [L05-tls-handshake-and-the-trust-chain](../../networking/lessons/L05-tls-handshake-and-the-trust-chain.md) — TLS, the authentication and encryption layer that HTTP runs on top of.*

*Next lesson: [L07-nat-firewalls-and-the-stateful-edge](../../networking/lessons/L07-nat-firewalls-and-the-stateful-edge.md) — NAT and firewalls, the stateful edge that HTTP traffic must traverse to reach private backends.*
