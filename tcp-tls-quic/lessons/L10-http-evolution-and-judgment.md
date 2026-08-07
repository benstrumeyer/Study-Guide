# HTTP Evolution & Protocol Judgment

> HTTP/1.1, 2, and 3 each fixed the previous version's queue — architect-level judgment is knowing which queue *your* traffic actually waits in, and reading a latency anomaly back to the layer that caused it.

**Tier:** 10/10 - Choosing the Stack | **Lesson handle:** `http-evolution-and-judgment`

## Intuition

Every rung below this one taught you a mechanism. This rung teaches you the meta-skill: seeing the whole stack as a series of queues, and diagnosing which queue is the bottleneck for a given workload.

Here's the through-line of HTTP's evolution, told as a story about lines at a bank:

- **HTTP/1.0** — you walk into the bank, wait in line, do one transaction, and the teller closes the window. Next transaction, you go back outside and get in line again (a new TCP connection per request).
- **HTTP/1.1** — the teller keeps the window open (persistent connections, keep-alive), so you can do several transactions in a row. But it's still one transaction at a time per window. If your first transaction is slow, everything you queued behind it waits. That's **application-layer head-of-line blocking**. Browsers coped by opening several windows at once (multiple parallel connections per origin).
- **HTTP/2** — one window, but the teller now interleaves many customers' paperwork simultaneously (multiplexed streams over one TCP connection). The application-layer queue is gone. But all that interleaved paperwork travels through the building in a single pneumatic tube — TCP — and if one capsule gets lost, the tube stops delivering *everything* until the lost capsule is retransmitted. That's **transport-layer head-of-line blocking**, and it's the trap you learned in rung 5: HTTP/2 moved the queue down a layer, it didn't eliminate it.
- **HTTP/3** — replace the single pneumatic tube with a bundle of independent tubes (QUIC streams over UDP, rung 9). A lost capsule stalls only its own tube. Plus the handshake tax shrinks: transport and TLS keys are negotiated together in one round trip.

Notice the pattern: **each generation fixed the head-of-line blocking of the layer above and exposed the head-of-line blocking of the layer below.** HTTP/1.1's queue was per-request. HTTP/2's queue was per-TCP-segment. HTTP/3's remaining queue is per-stream — which is the finest granularity that still makes sense, because bytes *within* one response genuinely must arrive in order.

The architect's job is not to memorize "3 > 2 > 1." It's to ask: *for this workload, on this network, through these middleboxes, which queue dominates?* Sometimes the honest answer is that HTTP/1.1 over a warm connection is indistinguishable from HTTP/3 — and sometimes the answer is that HTTP/2 is actively worse than HTTP/1.1. This lesson is about being able to tell which situation you're in.

## What's actually happening

### The three versions, head to head

| Dimension | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Substrate | TCP (+ TLS) | TCP (+ TLS, ALPN `h2`) | QUIC over UDP (TLS 1.3 built in) |
| Framing | Text (request/status lines, headers, CRLF) | Binary frames on streams | Binary frames on QUIC streams |
| Concurrency model | One request at a time per connection; browsers open several connections per origin | Many streams multiplexed on one connection | Many streams, each an independent QUIC stream |
| App-layer HOL blocking | Yes — a slow response blocks everything queued behind it on that connection | No | No |
| Transport-layer HOL blocking | Yes, but spread across several connections | Yes — one lost TCP segment stalls **all** streams | No — a lost packet stalls only the streams whose data it carried |
| Header compression | None (headers resent in full every request) | HPACK (static + dynamic table, per-connection) | QPACK (HPACK redesigned so header compression itself can't reintroduce cross-stream HOL blocking) |
| Cold handshake cost (typical) | 1 RTT TCP + 1 RTT TLS 1.3 before the request | Same as 1.1 | 1 RTT combined transport+TLS; 0-RTT possible on resumption (rung 8 caveats apply) |
| Server push / prioritization | N/A | Server push (in practice largely abandoned); stream priorities | Prioritization via the extensible priorities scheme; push effectively dead |
| Connection identity | (IP, port) 4-tuple | (IP, port) 4-tuple | Connection ID — survives NAT rebinding and network migration (rung 9) |
| Middlebox friendliness | Maximum — everything understands it | High — it's still TCP+TLS on 443 | Lower — UDP/443 is blocked or throttled on some corporate and hotel networks; must fall back |
| Debuggability | Trivial (read the text) | Needs a frame-aware tool (browser devtools, nghttp2, Wireshark with keys) | Hardest — encrypted transport headers; you need qlog/browser internals or keys |

**Read this table column-by-column when choosing, row-by-row when debugging: each row is a queue or a cost, and your workload decides which rows matter.**

### Why HTTP/2 can lose to HTTP/1.1 — the TCP HOL trap, precisely

This is the single most important judgment fact on this rung, so let's slow down on the mechanism.

HTTP/2 multiplexes, say, 20 streams onto one TCP connection. TCP, as you know from rung 3, presents the application with a single ordered byte stream. It does not know or care that the bytes belong to 20 logically independent responses. If segment N is lost, TCP will buffer segments N+1, N+2, … in the receiver's kernel and deliver *nothing* to the application until N is retransmitted and arrives — even if N+1 onward contain complete frames for 19 streams that had nothing to do with the lost segment.

Now compare against HTTP/1.1 as browsers actually deployed it: several parallel TCP connections per origin. A lost segment on connection 3 stalls only the request on connection 3; the other connections keep delivering. So HTTP/1.1's "primitive" workaround — parallel connections — is, on a lossy link, an accidental form of loss isolation that HTTP/2 gave up when it consolidated everything onto one connection.

The consequence: **on a clean, low-loss network, HTTP/2 generally beats HTTP/1.1** (one congestion-controlled connection, header compression, no per-request queuing, fewer handshakes). **On a lossy network — bad Wi-Fi, congested cellular — HTTP/2's single connection concentrates all the pain**, and tail latencies can degrade past what HTTP/1.1 with parallel connections would show. This isn't a bug in HTTP/2; it's the inevitable result of running a multiplexed protocol over a substrate that enforces total ordering. HTTP/3 exists in large part because this trap could not be fixed without replacing the substrate — and rung 9 explained why TCP itself was frozen by ossification.

Qualitatively: the higher the loss rate and the more parallel streams you multiplex, the worse HTTP/2's disadvantage; at negligible loss the disadvantage disappears and HTTP/2's efficiencies win. There's no universal crossover number you should quote — it depends on RTT, loss pattern (random vs bursty), and object sizes. What you should carry is the *shape* of the tradeoff and the reflex to check loss rate before blaming the protocol.

### Handshake cost, one more time, with everything assembled

Cold-start cost to first HTTP response byte, in round trips, for a fresh connection to a new origin (DNS excluded, TLS 1.3 assumed):

- **HTTP/1.1 or HTTP/2 over TCP+TLS 1.3:** 1 RTT (TCP SYN/SYN-ACK) + 1 RTT (TLS ClientHello→Finished) + 1 RTT (request→response) ≈ **3 RTTs**.
- **HTTP/3 over QUIC:** transport and TLS handshake share the same flights ≈ 1 RTT, + 1 RTT (request→response) ≈ **2 RTTs**.
- **HTTP/3 with 0-RTT resumption:** request rides the first flight ≈ **1 RTT** — subject to every replay caveat from rung 8 (idempotent requests only, server may reject early data).

On a 10 ms RTT (same-city CDN edge) the difference between 3 and 2 RTTs is 10 ms — usually noise. On a 300 ms RTT (intercontinental, or high-latency mobile) it's 100–300 ms of pure protocol tax per cold connection — very visible. This is rung 5's lesson cashing out: **the value of HTTP/3's handshake savings is proportional to your RTT and to how often you connect cold.** A CDN that keeps connections warm and terminates close to users has already bought most of the win by other means.

### The judgment scenarios

Four recurring architect calls, and how the reasoning runs:

**1. CDN edge.** Your users talk to an edge PoP tens of ms away; the edge talks to your origin over long-lived, warm, well-managed connections. Enable HTTP/3 at the edge (users on flaky cellular/Wi-Fi benefit from loss isolation and faster cold handshakes; connection migration helps phones hopping between Wi-Fi and cellular). Edge-to-origin, HTTP/2 or even HTTP/1.1 over persistent connections is usually fine — low loss, warm connections, the queues that HTTP/3 fixes barely form there. Don't burn effort deploying QUIC on a path where its advantages don't apply.

**2. Mobile-heavy consumer traffic.** This is HTTP/3's home turf: higher and more variable RTT (bigger handshake savings), non-negligible loss (stream-level loss isolation matters), and network switching (connection migration via connection IDs — a QUIC connection survives moving from Wi-Fi to cellular, where TCP's 4-tuple identity forces a full reconnect). If you serve a mobile app or mobile web audience, HTTP/3 support is one of the higher-leverage transport decisions available.

**3. Corporate / enterprise networks that block UDP.** Some firewalls drop or throttle UDP/443; some "inspect TLS" middleboxes only understand TCP. HTTP/3 deployment therefore *requires* graceful fallback: the browser races or falls back to TCP-based HTTP/2, and servers advertise HTTP/3 availability via the `Alt-Svc` mechanism (and more recently via DNS HTTPS records). The architect's rule: **HTTP/3 is an upgrade path, never the only path.** If your clients are predominantly corporate-managed devices, measure how much of your traffic actually negotiates h3 before investing in QUIC-specific tuning — it may be a minority.

**4. 0-RTT policy.** Rung 8's decision, now in production terms: enable 0-RTT only for requests that are safe to replay (idempotent GETs to cacheable content are the classic case), ensure your application or CDN rejects or downgrades early data for anything with side effects, and accept that the server may reject early data and force a retry. On a CDN, the sane default is: 0-RTT on for static asset paths, off (or server-rejected) for API endpoints.

### Reading a latency anomaly from first principles

The question that separates rung 10 from rung 5 is: *given a symptom, what would the trace show?* You now have the full stack in your head, so you can run the diagnosis top-down as a layered elimination:

1. **Is it DNS?** Slow or repeated lookups show up before any packet to the server.
2. **Is it connection establishment?** Compare time-to-first-byte on cold vs warm connections. If cold is slow and warm is fine, you're paying handshake tax: count the RTTs (TCP? TLS? both?), check whether resumption/0-RTT/HTTP-3 is actually being negotiated (ALPN result, session ticket reuse), check RTT to the terminating server (is TLS terminating far away?).
3. **Is it loss?** Retransmissions, duplicate ACKs, SACK blocks in a TCP trace; in a QUIC trace, packet-number gaps and loss epochs in qlog. If loss is present *and* you're on HTTP/2, suspect the TCP HOL trap: the tell is many streams all stalling *simultaneously* and resuming simultaneously — the signature of one connection-wide queue, not many independent slow responses.
4. **Is it flow control?** A receive window (or HTTP/2 stream/connection window) that's exhausted shows as the sender stopping with data in hand — zero-window or WINDOW_UPDATE starvation — usually a misconfigured or slow-reading receiver.
5. **Is it congestion control?** Long transfers ramping slowly on high-BDP paths (rung 4), or bufferbloat inflating RTT under load.
6. **Is it the application?** Only after the layers below are exonerated. Server think-time shows as a quiet wire between request and response — no packets, no stalls, just the origin being slow. This is the most common cause in practice, and the layers below are how you *prove* it, not just assert it.

The discipline: every hypothesis names what the trace would show. "The network is slow" is not a diagnosis; "cold connections cost 3 RTTs at 280 ms RTT because we terminate TLS in one region and h3 negotiation is failing behind this client's firewall" is.

```mermaid
flowchart TD
    A[Latency complaint] --> B{Cold connections only?}
    B -- yes --> C[Handshake tax:<br/>count RTTs, check ALPN/h3,<br/>resumption, TLS termination distance]
    B -- no --> D{Loss in the trace?}
    D -- yes --> E{HTTP/2, many streams<br/>stalling in lockstep?}
    E -- yes --> F[TCP HOL trap:<br/>consider HTTP/3 or<br/>connection strategy change]
    E -- no --> G[Plain loss/congestion:<br/>rung 3-4 analysis, path quality]
    D -- no --> H{Sender stopped with<br/>data in hand?}
    H -- yes --> I[Flow control starvation:<br/>rwnd / HTTP-2 windows / slow reader]
    H -- no --> J{Wire quiet between<br/>request and response?}
    J -- yes --> K[Application think-time:<br/>the server is slow, not the network]
    J -- no --> L[Long-transfer ramp / bufferbloat:<br/>congestion-control analysis]
```

**Diagnose top-down by elimination — each branch names the trace evidence that would confirm it, and "the app is slow" is a conclusion you earn by exonerating the layers below.**

### Deployment reality, briefly

Judgment includes knowing what the ecosystem actually did, not just what the RFCs allow:

- HTTP/2 is negotiated via ALPN during the TLS handshake; in browsers it is effectively HTTPS-only.
- HTTP/2 **server push** was standardized, deployed, found to waste bandwidth more often than it helped (servers guessing wrong about client caches), and has been effectively abandoned — major browsers removed or disabled it. Lesson: a clever protocol feature is worthless if no one can operate it well.
- HTTP/3 discovery is advisory: clients learn h3 support out-of-band (`Alt-Svc` header, DNS HTTPS records) and must keep a TCP fallback forever, because some networks will always eat UDP.
- All three versions share HTTP's *semantics* — methods, status codes, header fields mean the same thing. The versions differ only in the mapping to the wire. This is why upgrading is (mostly) an ops decision, not an application rewrite.

## The workflow (copy this)

When you face a "which protocol / why is it slow" decision, run this sequence:

1. **Characterize the workload.** Object sizes, request fan-out per page or per operation, connection lifetime (many cold short connections vs few warm long ones), interactivity (is tail latency user-visible?).
2. **Characterize the path.** Typical RTT (edge-terminated or cross-ocean?), loss profile (wired office vs cellular), and the middlebox environment (any population behind UDP-blocking firewalls?).
3. **Locate the dominant queue.** Use the table: is the workload bottlenecked on per-request serialization (HTTP/1.1's queue), on loss-coupled multiplexing (HTTP/2's queue), on cold handshakes (RTT tax), or on none of the above (warm connections, clean path — protocol choice barely matters)?
4. **Choose, with fallback.** Default modern posture: offer h3, h2, and http/1.1 simultaneously and let ALPN/Alt-Svc negotiation sort clients; put HTTP/3 effort where mobile/lossy/high-RTT traffic lives; keep TCP fallback healthy and *measured* (know your h3 negotiation rate).
5. **Set the 0-RTT policy explicitly.** Decide per-route which requests may ride early data, using idempotency as the criterion (rung 8). Don't accept a CDN default without reading it.
6. **Verify with a trace, not a vibe.** Before/after: time-to-first-byte cold and warm, tail latency under real loss, negotiated protocol distribution. Every claim in steps 1–5 is checkable in a packet capture, browser devtools, or CDN analytics — check the ones that carried your decision.

## Produce the artifact

Write a one-page **protocol decision memo** for a real (or realistic) service you know — the kind you'd hand a team before an infrastructure change. It must contain:

1. **Workload profile** (5 lines max): who connects, from where, how often cold, object mix, tail-latency sensitivity.
2. **Dominant queue diagnosis** (1 paragraph): which of the four queues (per-request serialization, TCP HOL under multiplexing, handshake tax, none) dominates, with the reasoning.
3. **The call**: which protocols you offer, where HTTP/3 effort goes (edge only? everywhere?), and your 0-RTT policy per route class.
4. **The falsifier**: for each claim, one measurement that would prove you wrong (e.g., "if <X>% of traffic negotiates h3, the QUIC tuning work is not worth it"; "if warm-connection TTFB equals cold, handshake tax was never the problem").
5. **One trace prediction**: pick the likeliest future incident ("mobile users report slowness") and write 3 lines on what the trace would show under your top two hypotheses.

If you can't fill in section 4, you don't have a decision — you have a preference. Go back to step 3 of the workflow.

## Pitfalls

- **Upgrading the protocol to fix an application problem.** If the wire is quiet between request and response, no HTTP version will help. Exonerate the layers bottom-up before spending on transport.
- **Assuming HTTP/2 is a strict improvement over HTTP/1.1.** On lossy links, single-connection multiplexing concentrates loss damage. If you serve lossy-network users and can't deploy HTTP/3, measure before consolidating connections.
- **Treating HTTP/3 as universally available.** Some networks block or throttle UDP/443. Shipping h3 without a healthy, monitored TCP fallback strands those users; shipping it without measuring negotiation rates means you don't know what you actually deployed.
- **Enabling 0-RTT globally because it's a checkbox.** Early data is replayable. The checkbox is a per-route policy decision, not a performance freebie (rung 8).
- **Quoting benchmark numbers without the path conditions attached.** "HTTP/3 is X% faster" is meaningless without RTT, loss, and cold/warm ratio. Protocol advantage is a function of the path; carry the shape of the tradeoff, not a number.
- **Optimizing the wrong hop.** Users↔edge and edge↔origin are different paths with different queues. HTTP/3 wins mostly on the user-facing hop; warm inter-datacenter connections rarely care.
- **Forgetting that semantics are shared.** Teams sometimes fear an "HTTP/3 migration" as an application rewrite. It isn't: methods, headers, and status codes are unchanged; the work is in load balancers, firewalls, and observability.

> **Common misconception:** "HTTP/2 eliminated head-of-line blocking." It eliminated *application-layer* HOL blocking (requests queuing behind each other) and in doing so exposed *transport-layer* HOL blocking (all streams stalling behind one lost TCP segment) — which is arguably worse under loss, because now every stream shares one queue instead of the pain being spread across parallel connections. Only HTTP/3, by giving each stream independent loss recovery in QUIC, removes HOL blocking at both layers. And even then, bytes *within* a single stream still block in order — that queue is irreducible, because it's the ordering you actually asked for.

## Terms used

- **ALPN** — TLS extension where client and server agree on the application protocol (http/1.1, h2) during the handshake (rung 7).
- **Alt-Svc / DNS HTTPS records** — mechanisms by which a server advertises "I also speak HTTP/3 over there," enabling clients to upgrade on a later or parallel connection.
- **HOL (head-of-line) blocking** — anything queued behind a stalled item, at whatever layer the queue lives (rung 5).
- **HPACK / QPACK** — header compression for HTTP/2 / HTTP/3; QPACK restructures the dynamic table so a lost packet can't stall other streams' header decoding.
- **Multiplexing** — carrying many logical streams over one connection.
- **Server push** — HTTP/2 feature letting servers send unrequested resources; effectively abandoned in practice.
- **0-RTT / early data** — request data sent in the first flight of a resumed handshake; replayable, hence idempotent-only (rung 8).
- **Connection migration / connection ID** — QUIC's ability to survive a client's network change because the connection is named by an ID, not the IP/port 4-tuple (rung 9).
- **BDP (bandwidth-delay product)** — how much data fits in flight on a path; governs window sizing (rungs 4–5).
- **Ossification** — middleboxes freezing a protocol's wire image by dropping anything unfamiliar; the reason QUIC encrypts its transport headers (rung 9).

## Going deeper

- **Grigorik, *High Performance Browser Networking*** — chapters on HTTP/1.1, HTTP/2, and mobile networks; the canonical treatment of the latency-first worldview this whole guide is built on.
- **RFC 9110–9114** — the modern HTTP document family: semantics (9110), caching (9111), HTTP/1.1 (9112), HTTP/2 (9113), HTTP/3 (9114). Read 9114's design-rationale sections even if you skim the rest.
- **RFC 9000 / RFC 8446** — QUIC transport and TLS 1.3; you've met both (rungs 6, 9), and rereading their introductions *after* this rung is a good consolidation exercise.
- **Stevens, *TCP/IP Illustrated Vol. 1*** — for when a trace confuses you; the diagnosis flowchart in this lesson is essentially Stevens' method compressed.
- **qlog/qvis tooling and browser `net-export`** — learn one QUIC-native tracing workflow; HTTP/3 debugging without one is guesswork.
- **Practice:** take any site you operate, capture cold and warm page loads in browser devtools with the protocol column visible, and run the workflow above against what you see. The gap between "I know the table" and "I can read the waterfall" closes only this way.

## Check yourself

1. Each HTTP version "fixed the previous one's queue." Name the queue each of HTTP/1.1, HTTP/2, and HTTP/3 removed, and the queue each left behind.
2. Your HTTP/2 site shows fine median latency but terrible tail latency for users on cellular. What's your leading hypothesis, what would the packet trace show if it's right, and what are two remediations?
3. Why must every HTTP/3 deployment keep a working TCP fallback forever, and how does a client even learn that a server speaks HTTP/3?
4. A service sees slow requests. The trace shows the connection established quickly, the request sent, then 800 ms of a completely quiet wire, then a fast response. Which layer is guilty, and why can no protocol upgrade fix it?
5. Under what path conditions does HTTP/3's handshake advantage over HTTP/2 matter most, and under what conditions is it nearly irrelevant?

<details><summary>Answers</summary>

1. **HTTP/1.1** removed the connection-per-request cost (persistent connections) but left per-request serialization — application-layer HOL blocking on each connection. **HTTP/2** removed application-layer HOL blocking via multiplexed streams but left transport-layer HOL blocking — one lost TCP segment stalls all streams. **HTTP/3** removed transport-layer HOL blocking via independent QUIC streams; the remaining queue is in-order delivery *within* each stream, which is irreducible because that ordering is the service being requested.
2. Leading hypothesis: the TCP HOL trap — cellular loss on a single multiplexed HTTP/2 connection stalls every stream behind each lost segment, hitting tails hardest. The trace would show retransmissions/duplicate ACKs (or SACK blocks), with many streams stalling and resuming *simultaneously* — one connection-wide queue, not independent slow responses. Remediations: deploy HTTP/3 for those users (stream-level loss isolation), or as a stopgap revisit connection strategy (e.g., not concentrating everything on one connection for lossy-network clients).
3. Because some networks block or throttle UDP/443 (corporate firewalls, some hotel/carrier middleboxes), and that population never fully disappears — HTTP/3 is an upgrade path, not the only path. Clients learn h3 support out-of-band: the `Alt-Svc` response header on an existing TCP connection, or DNS HTTPS records, then attempt QUIC and fall back if it fails.
4. The application layer. A quiet wire — no packets, no retransmissions, no window stalls — between request and response means the network delivered everything and is waiting on the server. Protocol upgrades optimize connection setup and in-flight delivery; they cannot make an origin compute faster. The transport layers are exonerated by the trace, which is precisely their diagnostic value.
5. It matters most on high-RTT paths with frequent cold connections (distant users, no warm pool, mobile apps reconnecting) — the 1-RTT combined handshake (or 0-RTT resumption) saves a full round trip or more per connection, and round trips are expensive there. It's nearly irrelevant when connections are warm and long-lived or when RTT is tiny (edge-terminated CDN traffic), because the handshake happens rarely and costs little.

</details>

## TL;DR

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Fixed | Connection per request | Per-request queuing (app HOL) | TCP HOL + handshake tax + migration |
| Left behind | App-layer HOL per connection | Transport HOL: one lost segment stalls all streams | In-stream ordering only (irreducible) |
| Wins when | Warm connections, clean paths, simplicity | Low-loss networks, many small requests | Lossy/mobile/high-RTT, frequent cold starts |
| Loses when | High fan-out, cold starts | Lossy links (worse tails than 1.1 + parallel conns) | UDP-blocked networks (must fall back) |

- Each version fixed the queue above and exposed the queue below; judgment = locating *your* dominant queue.
- HTTP/2 on lossy links can be worse than HTTP/1.1 — single-connection multiplexing concentrates loss damage.
- HTTP/3's handshake savings scale with RTT and cold-connection frequency; warm edge↔origin paths barely care.
- Always ship h3 with a measured TCP fallback; 0-RTT is a per-route idempotency decision, not a checkbox.
- Diagnose latency top-down by elimination — DNS, handshake, loss, flow control, congestion, then app — and every hypothesis must name what the trace would show.
