---
title: "WebSockets — Tools: The Staff Engineer's Instrument Panel"
tags: [websockets, networking, real-time, study-guide, tools]
---

# WebSockets: Tools

> The instruments a staff engineer reaches for to see a persistent, stateful, full-duplex connection that a request/response toolchain was never built to observe.

Most of your debugging reflexes were trained on HTTP: fire a request, read a status code, done. WebSockets break that reflex. A connection is born from an HTTP GET, then stops speaking HTTP entirely (see [the handshake lesson](./lessons/L03-handshake-upgrade.md)); after that, everything interesting happens *inside* a socket that stays open for minutes or days. Your access log shows a single `101` and then silence — even as thousands of frames flow, buffers swell, and connections quietly die. The tools below exist to make that invisible traffic visible.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Browser DevTools (Network → WS/Messages) | "What frames is *this* client actually sending and receiving, and what close code killed it?" | First stop for anything client-side or reproducible in a browser |
| `websocat` / `wscat` (CLI clients) | "Does the server behave when I take the browser out of the equation?" | Isolating server behavior from client-code bugs; scripted probes |
| `curl -v` (handshake only) | "Did the `101 Switching Protocols` upgrade actually complete through the path?" | Diagnosing handshakes that never reach `OPEN` |
| Wireshark / `tcpdump` | "What is on the wire, frame by frame — opcode, mask, FIN, length?" | Protocol-level disputes; masking bugs; extension misbehavior |
| `ss` / `lsof` (socket + fd stats) | "Are send queues backing up? Am I running out of file descriptors?" | Backpressure and capacity investigations |
| Autobahn|Testsuite | "Is my server/library RFC 6455 conformant, including edge cases?" | Building or vendoring a WebSocket implementation |
| Load generators (k6, Artillery) | "Does it hold up under N thousand concurrent connections?" | Capacity planning; pre-launch soak tests |
| Server metrics (Prometheus/Grafana) | "What is the fleet doing right now — count, churn, buffer depth, missed pongs?" | Continuous operation; the only tool that catches trouble *before* users do |

## Core tools, deeply

### Browser DevTools — the WS frame inspector

**What it is.** In Chrome/Edge/Firefox DevTools, the Network panel lists each WebSocket connection as a single request row (the `101` handshake). Click it and a Messages tab reveals the individual frames streaming in both directions, colored by direction, with timestamps and payloads. The handshake's request and response headers — `Upgrade`, `Connection`, `Sec-WebSocket-Key`, `Sec-WebSocket-Accept`, the negotiated subprotocol and extensions — are all there in the Headers tab.

**How a staff engineer actually uses it.** Not to "watch messages scroll." The tutorial move is to read payloads; the staff move is to read *timing and close semantics*. You watch the gap between the last inbound frame and the disconnect to distinguish a clean application close from a silent death. You confirm whether a close frame carried code `1000` (you meant it), `1001` (going away), `1008`/`1009` (you tripped a policy or size cap), or `1006` (nobody sent a close frame at all — the connection was severed underneath the protocol, see [heartbeats & close](./lessons/L05-heartbeats-close-compression.md)). You check the Headers tab to verify `permessage-deflate` actually got negotiated when you thought you disabled it.

**One power move.** When a browser refuses to connect and the `error` event is uselessly vague (the spec deliberately starves it of detail for security), open `chrome://net-export`, record the failing attempt, and load the capture in the netlog viewer. It exposes the real reason the browser hid from your JavaScript — a mixed-content block on `ws://` from an `https://` page, a failed TLS validation, a proxy rejection — that no amount of `console.log` around the socket will ever surface.

**Blind spot.** It sees exactly one client — the tab it's attached to. It cannot tell you whether the problem is fleet-wide or local, cannot see what your other 200,000 connections are doing, and cannot see anything that happens after the frame leaves the browser and enters the proxy. A frame that shows as "sent" here may still be sitting in an OS buffer the browser can't observe.

### `websocat` and `wscat` — netcat for WebSockets

**What it is.** Command-line WebSocket clients. They open a connection to a `ws://` or `wss://` URL, let you type or pipe frames in, and print what comes back. `websocat` is the more powerful of the two — it can act as a client or a server, bridge a socket to stdio or to a TCP port, and script sequences of frames.

**How a staff engineer actually uses it.** As a *control* in an experiment. When a bug reproduces in your web app, the first question is always "is it the client code or the server?" A known-good CLI client answers it in thirty seconds: if `websocat` talks to prod cleanly but the browser fails, the bug lives in your client-side reconnection, framing, or auth logic — not the server. Inverted, if the CLI client *also* fails, you've cleared an entire codebase from suspicion. Staff engineers also use it to reach the app server *directly*, bypassing the load balancer, to bisect the network path (below).

**One power move.** Point the CLI client straight at an internal app node's address, skipping the public load balancer and any layer-7 proxy. If the connection that fails through the front door succeeds through the back, you have localized the fault to the intermediary — a proxy stripping the `Upgrade` header, an idle timeout, or a drain misconfiguration — without touching a line of application code.

**Blind spot.** A CLI client is a *well-behaved, fast* consumer on a good network. It will never reproduce the backpressure and slow-consumer failures that only appear with real clients on real mobile networks (see [backpressure](./lessons/L07-backpressure-flow-control.md)). It also does not carry your browser's cookies or `Origin` header, so it will sail past exactly the CSWSH and origin-allowlist checks that block a real browser — which is a feature for isolation and a trap if you forget it.

### `curl -v` — the handshake microscope

**What it is.** `curl` with verbose output shows you the raw HTTP exchange that bootstraps every WebSocket. For handshake diagnosis you don't need full frame support — you need to see whether the request carrying `Upgrade: websocket` comes back as `101 Switching Protocols` with a valid `Sec-WebSocket-Accept`, or as a `200`, `400`, `403`, or `502` that reveals an intermediary mishandling the upgrade.

**How a staff engineer actually uses it.** To answer one binary question fast: *did the upgrade survive the path?* A `200 OK` where you expected `101` is the classic fingerprint of a proxy that treated the request as ordinary HTTP and never forwarded the `Upgrade` and `Connection` headers. A `502`/`504` points at the app node being unreachable or timing out during the handshake. Because this is still plain HTTP, you can run it hop by hop — against the public URL, against the proxy, against the app node — and watch exactly where `101` turns into something else.

**One power move.** Verify the server's `Sec-WebSocket-Accept` by hand when you suspect a broken or spoofed implementation in the path: concatenate the client key you sent with the fixed RFC 6455 GUID, SHA-1 it, base64 it, and compare (the mechanism is spelled out in [the handshake lesson](./lessons/L03-handshake-upgrade.md)). A mismatch means something in the middle is forging or mangling the handshake rather than passing it through.

**Blind spot.** It tells you the connection *can be born*. It tells you nothing about whether it *stays alive* — idle timeouts, missed pongs, and backpressure all happen long after the `101` that `curl` stops at.

### Wireshark and `tcpdump` — the wire, byte by byte

**What it is.** Packet capture with a WebSocket dissector. Wireshark decodes each frame into its fields — FIN bit, opcode, MASK bit, payload length, masking key — turning the raw bytes described in [framing](./lessons/L04-framing-control-frames.md) into a readable structure.

**How a staff engineer actually uses it.** As the court of last resort when two implementations disagree about what "should" be on the wire. It settles arguments no higher-level tool can: whether a client is correctly masking every frame (RFC 6455 requires it; an unmasked client frame is a protocol violation the server must reject), whether a `permessage-deflate` extension is corrupting a payload, whether fragmented messages are being reassembled correctly, or whether the pings you *think* you're sending are actually leaving the box.

**One power move.** Capture on both ends of a suspected-dead connection simultaneously. When a client believes it's connected and the server believes the same, but no application data flows, comparing the two captures reveals the half-open truth: one side is sending frames into a socket the network already severed, and the ACKs never come back. That side-by-side is how you *prove* a silent death rather than infer it.

**Blind spot.** Under `wss://` you capture ciphertext — the dissector cannot decode frames without the TLS session keys, which in production you usually can't (and shouldn't) extract. Capture is also volume-brutal: at scale you cannot record every connection, so you must know *which* one to capture before you start, which means you need a client identifier from another tool first.

### `ss` and `lsof` — the socket and descriptor census

**What it is.** `ss` reports on kernel sockets, including the send and receive queue depths per connection. `lsof` counts open file descriptors for a process. Together they measure the two resources a WebSocket server spends: one file descriptor per connection, and one send buffer per connection that can back up.

**How a staff engineer actually uses it.** This is the backpressure and capacity instrument. When memory is climbing and you suspect a slow-consumer problem, growing send-queue depths across many connections are the smoking gun — the OS send buffer is full because the client's network can't drain it as fast as you're writing (the exact mechanism behind [backpressure](./lessons/L07-backpressure-flow-control.md)). When new connections start failing to establish, an fd count pinned at the process or system limit tells you you've run out of descriptors, not memory or CPU.

**One power move.** Distinguish "the app is slow" from "the network is slow" by reading the send-queue column. If application write buffers are empty but kernel send queues are full, your code is keeping up and the *client links* are the bottleneck — the fix is a backpressure policy (pause, coalesce, or shed), not more CPU. If both are full, you're producing faster than the whole system can ship, and you need to slow the producer.

**Blind spot.** These are per-host, point-in-time snapshots. They show a queue is deep *now*; they don't show the trend, don't aggregate across the fleet, and don't tell you *which user* owns the backed-up socket. They diagnose; they don't monitor.

### Autobahn|Testsuite — the conformance oracle

**What it is.** The de facto RFC 6455 conformance test suite for WebSocket implementations. It throws hundreds of cases at a server or client — malformed frames, illegal fragmentation, oversized control frames, bad UTF-8, edge-case close codes, `permessage-deflate` corner cases — and reports pass/fail per case.

**How a staff engineer actually uses it.** Only when you own an implementation — you're writing a WebSocket server, forking a library, or vetting a vendored one before betting production on it. You don't run it against someone else's finished product to debug an incident; you run it in CI against *your* code so the incident never happens. A green Autobahn report is how you retire an entire class of "does our framing handle this weird case?" questions permanently.

**One power move.** Wire it into CI as a gate on your framing and close-handshake code. The cases that catch real bugs are the ones humans never write by hand: a fragmented message interleaved with a ping, a close frame with a reserved code, a text frame with an invalid UTF-8 continuation byte. Those are precisely the frames a hostile client will send you in production.

**Blind spot.** It certifies protocol correctness in isolation. It says nothing about your scaling, your fan-out, your backpressure policy, or your auth — a fully conformant server can still melt under a reconnect storm.

### Server metrics — Prometheus, Grafana, and the connection-oriented dashboard

**What it is.** Continuous instrumentation of the fleet, exported as time series and graphed. The critical insight from [architecting at scale](./lessons/L10-architecting-for-failure-and-security.md) is that a connection-oriented system needs *different* metrics than a request-rate service. The signals that matter are live connection count, connection churn (opens and closes per second), per-connection buffer depth, message drop rate, reconnect rate, and missed-pong rate.

**How a staff engineer actually uses it.** As the one tool that watches while you sleep and the *first* thing you open during an incident to establish scope. Each metric maps to a distinct failure mode, which is what makes the dashboard diagnostic rather than decorative: rising buffer depth means backpressure; rising reconnect rate means instability; rising churn against a *flat* connection count means thrash — clients connecting and dropping in a loop without the total ever growing. Reading which curve moved tells you which lesson to open before you touch a single host.

**One power move.** Alert on churn and missed-pong rate, not just connection count. Total connection count is a lagging, deceptively-smooth indicator — a thrash storm can rage with the headline number barely moving, because every dropped connection is instantly replaced. Churn and missed pongs spike *early*, catching the failure while it's still contained.

**Blind spot.** Aggregates hide individuals. A dashboard tells you 3% of connections are unhealthy; it cannot tell you *which* 3% or *why* any single one died. To go from "the fleet is unhappy" to "this connection failed because of that frame," you have to descend to per-client tools — DevTools, a targeted capture, `ss` on the specific host.

## Choosing under pressure

- **Clients can't connect at all (never reach `OPEN`).** Start with `curl -v` to see whether `101` completes, and run it hop by hop to find where the upgrade dies. It's almost always an intermediary — a proxy stripping `Upgrade`, a mixed-content block, an origin/auth rejection — not the app. DevTools' `net-export` disambiguates browser-side blocks.
- **Clients connect, then drop after a suspiciously regular interval.** Reach for server metrics first to confirm it's fleet-wide, then suspect an idle timeout in the path (load balancer or gateway, typically 60–300s) killing connections that heartbeat too slowly. The regularity of the interval is the tell. Confirm with a direct-to-node `websocat` connection that outlives the front-door one.
- **Memory or latency is climbing under load.** Go straight to `ss` for send-queue depths and cross-check with per-connection buffer metrics. Growing queues mean slow consumers and a missing backpressure policy; flat queues with high CPU point instead at `permessage-deflate` compression cost.
- **A bug reproduces in the app but you don't know whose fault it is.** Make `websocat` your control. CLI works + browser fails → client code. Both fail → server. Direct-to-node works + through-LB fails → intermediary. Each comparison halves the search space before you read any code.

## Setup that pays rent

The incident is not the time to add logging. A stateful, long-lived connection layer punishes under-instrumentation harder than any request/response service, because the evidence you need — *why did this specific socket die three minutes ago?* — is gone the instant the connection closes. Instrument before you need it:

- **Emit and dashboard the connection-oriented metrics from day one:** live count, churn, per-connection buffer depth, drop rate, reconnect rate, missed-pong rate. Retrofitting these mid-incident means flying blind through the exact window you most need to see.
- **Log every close with its code and reason, server-side.** The close-code distribution is the single richest diagnostic signal this domain offers, and a raw `1006` count over time will surface intermediary timeouts and drain failures long before a user complains. If you log nothing else, log closes.
- **Record the negotiated handshake per connection** — chosen subprotocol and whether `permessage-deflate` was enabled — so that when compression turns out to be your CPU villain, you can prove which connections carried it.
- **Pin down every idle timeout in the path and document it.** Enumerate the load balancer, gateway, and reverse-proxy idle timeouts *now*, and set your heartbeat interval safely below the most restrictive one (see [auth, proxies & timeouts](./lessons/L08-auth-proxies-timeouts.md)). This single number, written down before launch, prevents the most common production WebSocket failure there is.
- **Gate your implementation with Autobahn in CI** if you own any framing or close-handshake code, so protocol edge cases fail a build instead of a customer.
- **Rehearse a targeted capture.** Know, before an incident, how you'll grab a pcap or a per-connection trace for one identified client at scale — because "capture everything" is not an option when everything is a million connections.

## See also
- [Debugging at staff level](./debug.md) — the playbook these instruments feed
- [Concepts ladder](./concepts.md) — the route from first socket to million-connection system
- [Backend performance](../backend-performance/_index.md) — tail latency, buffers, and the profiling instinct
- [Queueing theory & capacity planning](../queueing-theory-capacity-planning/_index.md) — the math behind fan-out and buffer sizing
