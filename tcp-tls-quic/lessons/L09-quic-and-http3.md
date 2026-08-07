# QUIC & HTTP/3
> QUIC rebuilds TCP + TLS on top of UDP — encrypted so middleboxes can't freeze it — with independent streams, a fused 1-RTT handshake, and connections that survive changing networks.

**Tier:** 9/10 - The UDP Rebuild | **Lesson handle:** `quic-and-http3`

## Intuition

By Rung 5 you saw the crime scene: HTTP/2 multiplexes many requests onto one TCP connection, but TCP delivers a single ordered byte stream. Lose one packet and *every* stream behind it stalls, even streams whose bytes already arrived. The fix is obvious on a whiteboard — make the transport understand streams, so a loss only stalls the stream it hit.

So why didn't we just fix TCP? Because we can't ship a new TCP. TCP's headers travel in cleartext, and thirty years of routers, NATs, load balancers, and "security appliances" — collectively, *middleboxes* — have grown opinions about what those headers should look like. A middlebox that sees a TCP option it doesn't recognize may strip it or drop the packet. Deploy a TCP extension and some fraction of the internet silently breaks. This is **protocol ossification**: the protocol froze not because it's finished, but because too many boxes in the middle inspect it. On top of that, TCP lives in the operating system kernel, so even a compatible change waits years for OS upgrades to roll out everywhere.

QUIC's answer is a heist movie move. UDP is the one transport every middlebox already forwards — it's just addressed postcards, no state, no options to mangle. So QUIC builds a full modern transport *inside* UDP datagrams, encrypts almost everything including most of its own transport header, and ships the implementation in user space (in your browser, in your server library) instead of the kernel. Middleboxes see opaque UDP traffic they can't parse, so they can't ossify it. The handle for this rung:

> *QUIC is TCP + TLS rebuilt in an armored truck the middleboxes can't open — so it can finally change.*

Everything distinctive about QUIC follows from that one decision: fused TLS handshake, first-class streams, connection IDs, migration — all possible because nobody in the middle can see in.

## What's actually happening

QUIC is specified in RFC 9000 (transport), with TLS integration in RFC 9001 and HTTP/3 on top in RFC 9114. Here's the machinery, piece by piece.

### The stack, reshuffled

With HTTP/2 you have four separate layers doing separate jobs: HTTP/2 framing on top of TLS on top of TCP on top of IP. With HTTP/3, QUIC absorbs both the reliability job (from TCP) and the security job (TLS 1.3 runs *inside* QUIC, not underneath it), and exposes streams directly to HTTP/3.

```mermaid
graph TD
    subgraph H2["HTTP/2 stack"]
        A[HTTP/2 framing<br/>streams, priorities, HPACK] --> B[TLS 1.3<br/>encryption, auth]
        B --> C[TCP<br/>ordering, reliability, congestion control<br/>ONE byte stream — HOL blocking lives here]
        C --> D[IP]
    end
    subgraph H3["HTTP/3 stack"]
        E[HTTP/3<br/>request mapping, QPACK] --> F[QUIC — RFC 9000<br/>streams, reliability, congestion control,<br/>TLS 1.3 fused in, connection IDs]
        F --> G[UDP<br/>just a dumb datagram shim]
        G --> H[IP]
    end
```
**The takeaway: HTTP/3 didn't add a layer — QUIC merged TCP's and TLS's jobs into one encrypted, user-space transport, and UDP is only there as a doorway past the middleboxes.**

Note what UDP is *not* doing here: it provides no reliability, no ordering, no congestion control. QUIC reimplements all of that itself — ACKs, retransmission, loss detection, congestion control (the RFC 9002 default is modeled on TCP's NewReno; real deployments commonly use CUBIC or BBR, the same families you met at Rung 4). UDP is purely the delivery envelope.

### Streams as first-class transport objects

In TCP, "stream" is an application-layer fiction — HTTP/2 draws stream boundaries in its own framing, but TCP below sees one undifferentiated byte sequence and enforces total ordering across all of it. In QUIC, streams are the transport's native unit. A QUIC connection carries many concurrent streams, each identified by a stream ID, and each stream is an *independent* ordered, reliable byte stream:

- **Ordering is per-stream, not per-connection.** Bytes within stream 4 arrive in order; there is no ordering promise *between* stream 4 and stream 8.
- **Loss is isolated.** If a packet carrying stream 4's data is lost, only stream 4 waits for the retransmission. Packets carrying streams 8 and 12 that arrived after the loss are delivered to the application immediately. This is the death of transport-level head-of-line blocking — the payoff the whole rung ladder has been building toward.
- **Streams are cheap.** Opening a stream costs no round trip — you just start sending frames with a new stream ID. Either endpoint can open streams; they come in bidirectional and unidirectional flavors.
- **Flow control is two-tier.** Each stream has its own flow-control limit (so one greedy stream can't starve the rest), and the connection has an aggregate limit (so the sum of streams can't overrun the receiver). This is the rwnd idea from Rung 3, applied at both granularities.

One subtlety worth internalizing: QUIC packet numbers are *monotonically increasing and never reused*, even for retransmissions. When TCP retransmits, the retransmitted segment carries the same sequence numbers as the original, so an ACK is ambiguous — was it for the original or the retransmission? (This is the classic retransmission ambiguity that complicates TCP's RTT estimation.) QUIC retransmits lost *data* in a *new* packet with a *new* packet number, so every ACK unambiguously identifies which transmission it acknowledges, giving cleaner RTT samples and simpler loss recovery. Data position within a stream is tracked separately by stream offsets. Packet numbers order packets; stream offsets order bytes. Decoupling the two is quietly one of QUIC's best design decisions.

### The fused handshake

You know from Rung 5 that round trips are the cost that matters, and from Rungs 2 and 6 what each handshake buys. Classic HTTPS pays sequentially: one RTT for the TCP handshake, then one RTT for the TLS 1.3 handshake, *then* the first request can go — request data flows on roughly the third round trip. QUIC refuses to pay twice. There is no separate transport handshake: the very first QUIC packets carry the TLS 1.3 ClientHello, and the transport's own parameters (initial flow-control limits, connection IDs, and so on) ride *inside* the TLS handshake as an extension, protected by it. Transport setup and key agreement complete together.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP + TLS 1.3 (fresh connection)
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK  — 1 RTT spent, still no request
    C->>S: TLS ClientHello
    S->>C: TLS ServerHello ... Finished
    C->>S: TLS Finished + HTTP request  — request leaves after ~2 RTTs
    Note over C,S: QUIC (fresh connection)
    C->>S: Initial packet (TLS ClientHello + QUIC transport params)
    S->>C: TLS ServerHello ... Finished (+ can start sending)
    C->>S: Finished + HTTP request  — request leaves after ~1 RTT
```
**The takeaway: QUIC deletes the separate TCP handshake round trip by carrying TLS 1.3 in its first packets — a fresh connection reaches "request sent" one full RTT sooner.**

Everything from Rung 8 carries over: QUIC supports TLS 1.3 session resumption via tickets, and 0-RTT early data — the client can send application data in its *very first flight* to a server it has spoken to before. The replay caveat from Rung 8 applies with exactly the same force: 0-RTT data can be replayed, so only idempotent requests belong there. QUIC changes the plumbing, not the threat model.

Encryption is also why ossification can't recur. Nearly the entire QUIC packet is encrypted or cryptographically protected — including most transport-header fields that TCP exposes in cleartext, like packet numbers and ACK information. Middleboxes can see that it's UDP, the connection ID, and a handful of invariant bits, and essentially nothing else. They cannot parse QUIC's internals, so they cannot grow dependencies on them, so future QUIC versions can change those internals freely. The designers were paranoid enough to *grease* the protocol — deliberately exercising reserved values so that any middlebox that starts assuming fixed values breaks immediately in testing rather than silently ossifying the ecosystem. Encryption here is an anti-ossification mechanism first and a privacy mechanism second.

### Connection IDs and migration

A TCP connection *is* its 4-tuple: (source IP, source port, destination IP, destination port). Change any one — walk out of Wi-Fi range and hop to cellular, or have a NAT rebind your port — and the connection is dead. Your app reconnects: new handshake, new slow start, dropped downloads.

QUIC severs that link. A QUIC connection is identified by **connection IDs** — values the endpoints choose and exchange during the handshake — not by the IP/port tuple. When packets arrive from a new source address bearing a known connection ID, the server recognizes the connection. The client validates the new path (the endpoints exchange PATH_CHALLENGE/PATH_RESPONSE frames to prove the new address actually receives packets — this prevents an attacker from spoofing a migration to redirect your traffic), congestion state for the new path is reset (it's a different pipe; Rung 4 logic says you must probe it fresh), and the session continues. TLS keys, open streams, in-flight requests: all survive.

```mermaid
sequenceDiagram
    participant C as Client (phone)
    participant S as Server
    Note over C: On Wi-Fi — IP 192.0.2.10
    C->>S: packets with Connection ID K
    S->>C: response packets
    Note over C: Walks outside — switches to cellular, new IP 198.51.100.7
    C->>S: same Connection ID K, new source address
    Note over S: Recognizes K — same connection, new path
    S->>C: PATH_CHALLENGE (prove you own this address)
    C->>S: PATH_RESPONSE
    Note over C,S: Migration complete — streams, TLS keys, requests all intact.<br/>Congestion state resets for the new path.
```
**The takeaway: because a QUIC connection is named by a connection ID instead of the IP/port 4-tuple, switching networks is a path validation, not a teardown and re-handshake.**

For privacy, endpoints supply multiple connection IDs and switch to a fresh one when migrating, so an observer can't trivially link your Wi-Fi traffic to your cellular traffic by watching one ID move.

### HTTP/3 on top

HTTP/3 (RFC 9114) is deliberately thin, because QUIC already does the heavy lifting HTTP/2 had to do itself. Each request/response pair maps to its own bidirectional QUIC stream — HTTP/3 doesn't need HTTP/2's stream-multiplexing machinery because the transport provides it natively. Two details deserve attention:

**QPACK, not HPACK.** HTTP/2's header compression (HPACK) assumes the compressor's dynamic-table updates arrive in order — safe on TCP, where everything is totally ordered. On QUIC, streams arrive independently, so a naive HPACK port would let a header block reference a table entry that hasn't arrived yet, quietly reintroducing cross-stream blocking through the back door. QPACK (RFC 9204) redesigns the scheme: dynamic-table updates travel on dedicated unidirectional streams, and encoders can choose how much blocking risk to accept (referencing only entries known to be acknowledged trades a little compression for zero blocking). The lesson generalizes: *when you remove ordering from the transport, every layer above that silently assumed ordering must be reexamined.*

**Discovery and fallback.** A browser can't just fire UDP at port 443 and hope. Servers advertise HTTP/3 support via the `Alt-Svc` response header on an existing HTTP/1.1 or HTTP/2 connection (e.g., `alt-svc: h3=":443"`), and increasingly via HTTPS/SVCB DNS records that tell the client about h3 support before the first connection. Clients typically race or quickly fall back: if UDP is blocked — some corporate and hotel networks block or throttle it — the connection silently proceeds over TCP with HTTP/2. This graceful degradation is why HTTP/3 could deploy at all, and it's an architect-level fact you'll use at Rung 10: *you must always keep a working TCP path.*

### What QUIC costs

No free lunch. Being in user space over UDP means QUIC historically couldn't lean on the mature kernel and NIC offload machinery that makes TCP cheap (segmentation offload, decades of kernel tuning), so QUIC tends to cost more CPU per byte served — mitigations like UDP generic segmentation offload narrow the gap, but it's real at scale. Every packet is encrypted-and-authenticated including headers, which adds per-packet crypto work. Load balancers had to learn to route on connection IDs instead of 4-tuples. And ISP network operators lost the ability to passively measure or troubleshoot the transport (they can no longer see loss/RTT signals in cleartext the way they could with TCP) — that's a genuine operational tradeoff the ossification-proofing deliberately accepted, with the optional *spin bit* offered as a tiny concession for passive RTT measurement.

## The workflow (copy this)

Goal: verify with your own eyes what protocol your traffic actually uses, and reason about when h3 wins. Do this on any site you operate or use daily.

1. **Check what a major site negotiates.** Open browser DevTools → Network tab → right-click the column header → enable the **Protocol** column. Load a large site (a Google property or a Cloudflare-fronted site is a safe bet). Read the column: `h3` means HTTP/3 over QUIC, `h2` means HTTP/2 over TCP+TLS, `http/1.1` means the old world. → verify: you can see a mix, and you can explain *why* the first-ever request to a fresh origin often shows h2 (no Alt-Svc or DNS hint seen yet) while later requests show h3.
2. **Find the advertisement.** In the response headers of an h2 response from that origin, look for `alt-svc: h3=...`. That header is the server saying "I also speak HTTP/3 over on UDP 443." → verify: you found the header and can state its role in the upgrade dance.
3. **Force each protocol and compare.** If your curl build supports HTTP/3 (`curl --version` must list `HTTP3` under Features — many stock builds don't), run `curl -sI --http3-only https://<site>/` and `curl -sI --http2 https://<site>/` and compare. No h3-capable curl? Use the browser: DevTools protocol column plus the timing waterfall gives you the same evidence. → verify: you got a response over each protocol, or you confirmed and can explain a failure (UDP blocked? curl built without HTTP/3?).
4. **Predict where h3 helps before you look.** Write down your prediction: h3's edge is largest on (a) fresh connections (1 fewer RTT), (b) lossy links (no transport HOL blocking), (c) mobile clients that change networks (migration). On a clean low-loss wired LAN fetching one small file, predict *little to no* difference. → verify: your prediction distinguishes the three mechanisms rather than vaguely saying "QUIC is faster."
5. **Walk the failure path.** Ask: what happens to my users if their network blocks UDP 443? Trace the answer through Alt-Svc/fallback logic until you can say it in one sentence ("they silently use h2 over TCP; nothing breaks, they just lose QUIC's advantages"). → verify: you can name the fallback and why keeping TCP listeners is non-negotiable.

## Produce the artifact

Write a one-page **protocol observation report** for one real origin (a site you run, or a major public site). It must contain:

1. The origin, and the protocol DevTools shows for its main document and for 5+ subresources.
2. The exact `Alt-Svc` header value you found (or the HTTPS DNS record via `nslookup -type=HTTPS <domain>` on a resolver that supports it), and one sentence on what it advertises.
3. A three-row table: for *fresh-connection latency*, *lossy-network throughput*, and *network switch mid-transfer*, name the QUIC mechanism that helps (fused handshake / independent streams / connection migration) and the TCP+TLS behavior it replaces.
4. One paragraph: your recommendation on whether this origin benefits from HTTP/3, given its audience (mobile-heavy? corporate-network-heavy? long-lived transfers?), ending with the fallback story.

Keep it to one page. The point is connecting each observed fact to the mechanism from this lesson — a report that says "h3 is faster" without naming *which* mechanism applies is a fail.

## Pitfalls

- **"QUIC is unreliable because it's UDP."** Backwards. UDP is only the envelope; QUIC implements ACKs, retransmission, ordering (per-stream), flow control, and congestion control itself. QUIC over UDP is exactly as reliable as TCP — per stream.
- **Expecting h3 to be dramatically faster everywhere.** On a low-loss, low-latency network with a warm connection, h2 and h3 perform similarly. QUIC's wins concentrate where its mechanisms bite: connection setup, lossy paths, and network changes. Benchmark claims that ignore network conditions are noise.
- **Forgetting the UDP-blocked case.** Some networks block or throttle UDP 443. If you deploy HTTP/3 and remove your TCP listeners, those users are simply down. HTTP/3 is an *addition* to your stack, never a replacement.
- **Treating 0-RTT as free.** QUIC 0-RTT inherits the Rung 8 replay problem unchanged. Non-idempotent requests in early data are a real vulnerability, not a theoretical one.
- **Porting ordering assumptions.** Any protocol or middleware you layer over QUIC that implicitly assumed "everything on this connection arrives in order" (the HPACK trap) will misbehave. Audit ordering assumptions whenever you move something from TCP to QUIC.
- **Debugging with the TCP toolbox.** `ss`/`netstat` TCP state machines, sequence-number analysis in Wireshark, kernel TCP counters — none of it sees inside QUIC. You need QUIC-aware tooling (Wireshark with TLS key logging via `SSLKEYLOGFILE`, or qlog output from QUIC libraries) to see streams and loss.

> **Common misconception:** "HTTP/3 finally eliminated head-of-line blocking." It eliminated *transport-level* HOL blocking *between streams*. Within a single stream, ordering is still enforced — lose a packet carrying bytes of stream 4 and the rest of stream 4 waits, exactly as it should. And if your page depends on one critical resource, putting it on its own stream doesn't make packet loss painless; it just stops that loss from also stalling every *other* resource. HOL blocking was scoped down from "the whole connection" to "the one stream that was hit" — a huge win, not a magic wand.

## Terms used

- **Protocol ossification** — the freezing of a protocol's evolvability because middleboxes inspect and enforce its current wire format, breaking anything new.
- **Middlebox** — any device between endpoints that inspects or modifies traffic: NATs, firewalls, load balancers, traffic shapers.
- **QUIC** — the encrypted, multiplexed, UDP-based transport protocol of RFC 9000; carries TLS 1.3 natively.
- **Stream (QUIC)** — an independent ordered, reliable byte stream within a QUIC connection; the transport's first-class unit, identified by a stream ID.
- **Connection ID** — endpoint-chosen identifier that names a QUIC connection independently of IP addresses and ports; enables migration.
- **Connection migration** — continuing an established QUIC connection from a new client address (e.g., Wi-Fi → cellular) after path validation, without a new handshake.
- **Path validation** — PATH_CHALLENGE/PATH_RESPONSE exchange proving an endpoint actually receives packets at a claimed new address; anti-spoofing guard for migration.
- **HTTP/3** — the mapping of HTTP semantics onto QUIC streams, RFC 9114.
- **QPACK** — HTTP/3's header compression (RFC 9204), redesigned from HPACK so out-of-order stream delivery can't cause cross-stream blocking.
- **Alt-Svc** — response header advertising that an origin is also reachable via another protocol/endpoint, e.g. HTTP/3 on UDP 443; one of the h3 discovery paths alongside HTTPS/SVCB DNS records.
- **Grease** — deliberately exercising reserved protocol values so middleboxes can't quietly ossify around fixed patterns.
- **Packet number** — QUIC's monotonically increasing, never-reused per-packet counter; decoupled from stream offsets, killing retransmission ambiguity.

## Going deeper

- **RFC 9000** (QUIC transport) — read §1-§2 for the design rationale and stream model; it's unusually readable for an RFC.
- **RFC 9001** (Using TLS to Secure QUIC) — how the TLS handshake is embedded and how packet protection keys are derived.
- **RFC 9114** (HTTP/3) and **RFC 9204** (QPACK) — the thin HTTP mapping and the ordering-safe header compression.
- **RFC 9002** — QUIC loss detection and congestion control; shows how the Rung 3-4 machinery was rebuilt with cleaner primitives.
- Grigorik, *High Performance Browser Networking* — the latency-first worldview this whole ladder uses; pairs the "why" with QUIC's "how."
- Explore **qlog/qvis** tooling to visualize real QUIC connections stream-by-stream — the closest thing to seeing this lesson's diagrams drawn from live traffic.

## Check yourself

1. Why did QUIC's designers build on UDP instead of either extending TCP or registering a brand-new IP protocol number?
2. A single packet is lost on an HTTP/2-over-TCP connection carrying three in-flight responses, and the same happens on an HTTP/3 connection. What stalls in each case, and why?
3. Your phone switches from Wi-Fi to cellular mid-download. Walk through what happens to a TCP connection versus a QUIC connection, naming the QUIC mechanisms involved.
4. Why couldn't HTTP/3 reuse HPACK unchanged, and what does that teach you about moving any protocol from TCP to QUIC?
5. QUIC encrypts almost its entire transport header, which network operators dislike because they can no longer passively measure loss and RTT. Why did the designers accept that cost anyway?

<details><summary>Answers</summary>

1. Extending TCP fails because middleboxes parse and police TCP's cleartext headers — unknown options get stripped or dropped (ossification) — and TCP lives in kernels, making deployment glacial. A new IP protocol number is even worse: most NATs and firewalls only pass TCP and UDP at all. UDP is the universally-forwarded, stateless envelope, and running in user space over it lets QUIC deploy and evolve at application-update speed.
2. On HTTP/2-over-TCP, TCP enforces one totally ordered byte stream, so the lost packet blocks delivery of *all* bytes after it — all three responses stall until the retransmission arrives (transport HOL blocking). On HTTP/3, only the stream whose bytes were in the lost packet waits; the other streams' packets are delivered to the application immediately, because ordering is per-stream.
3. TCP: the connection is identified by the 4-tuple; the new cellular IP means the old connection is dead — the app must reconnect, redo TCP + TLS handshakes, restart congestion probing, and typically restart or resume the transfer at the application layer. QUIC: the connection is identified by connection IDs, so the client keeps sending (typically switching to a fresh connection ID for privacy); the server recognizes the connection, the endpoints run path validation (PATH_CHALLENGE/PATH_RESPONSE) to prove the new address is genuine, congestion state resets for the new path, and streams, TLS keys, and in-flight requests all survive.
4. HPACK's dynamic table assumes compressor updates arrive in order before the header blocks that reference them — guaranteed by TCP's total ordering, but not by QUIC's independent streams; a naive port would reintroduce cross-stream blocking via the header table. QPACK moves table updates to dedicated streams and lets encoders bound blocking risk. General lesson: every layer above the transport must be audited for hidden ordering assumptions when you remove connection-wide ordering.
5. Because cleartext transport fields are exactly what middleboxes ossify around — TCP froze because the middle could see it. Encrypting the header is primarily an anti-ossification mechanism: what middleboxes can't parse, they can't grow load-bearing assumptions about, so QUIC keeps the freedom to change its own internals in future versions. The spin bit was offered as a deliberate, minimal concession for passive RTT measurement.

</details>

## TL;DR

- TCP couldn't evolve because middleboxes parse its cleartext headers (ossification) and it lives in slow-to-update kernels; QUIC escapes both by running encrypted, in user space, over plain UDP.
- UDP contributes nothing but delivery — QUIC itself reimplements reliability, ordering, flow control, and congestion control (RFC 9002; CUBIC/BBR families in practice).
- Streams are first-class: ordering and loss recovery are per-stream, so one lost packet stalls one stream, not the connection — transport HOL blocking is gone.
- TLS 1.3 is fused into the handshake: a fresh QUIC connection sends the request ~1 RTT sooner than TCP+TLS; resumption and 0-RTT carry over, replay risk included.
- Packet numbers never repeat and are decoupled from stream offsets — cleaner RTT samples, no retransmission ambiguity.
- Connection IDs replace the 4-tuple as the connection's identity, so Wi-Fi→cellular is a path validation, not a teardown.
- Near-total header encryption is anti-ossification armor first, privacy second; grease keeps middleboxes honest.
- HTTP/3 is a thin mapping of requests onto QUIC streams; QPACK replaces HPACK because HPACK secretly assumed TCP's total ordering.
- Discovery is via Alt-Svc headers and HTTPS DNS records, with silent fallback to h2-over-TCP — you must always keep a TCP path.
- Costs are real: more CPU per byte, new load-balancer and debugging tooling, opaque to network operators — QUIC's wins concentrate on fresh connections, lossy links, and mobile clients.
