---
title: "Networking — Tools: The Staff Engineer's Instrument Panel"
tags: [networking, tools, staff]
---

# Networking: Tools

> The instruments a staff engineer reaches for to turn "the network is broken" into "the SYN-ACK never came back from 10.2.4.7, here is why."

Networking debugging lives or dies on picking the *right* instrument for the layer you suspect. The amateur move is to run every tool at once and drown in output; the staff move is to name the layer you doubt, then choose the single measurement that most cleanly confirms or kills your hypothesis. This page is the panel: what each instrument answers, how it is actually used in anger (not the man-page tutorial), the one power move that separates fluent from competent, and — just as important — the blind spot that will lie to you if you trust the tool past its edge.

Every tool here maps to a rung on the [concepts ladder](./concepts.md). If a tool's output confuses you, the fix is usually to reread the rung it belongs to, not to run the tool again.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `dig` / `nslookup` | "What address does this name actually resolve to, from where, and for how long?" | DNS rung ([L04](./lessons/L04-dns-resolution-records-and-ttls.md)): wrong host, stale record, TTL surprise, split-horizon suspicion |
| `ping` | "Is the host reachable at the IP layer, and roughly how far away is it?" | First reachability sanity check; latency floor; is it up at all |
| `traceroute` / `tracert` | "Along which hops does the path run, and where does it stop or slow?" | Path problems, asymmetric routing, "slow for some users," a black hole mid-path |
| `mtr` | "Where is loss or latency *sustained* over many probes, per hop?" | Intermittent path degradation that a single traceroute misses |
| `curl -v` | "What does the full application-layer transaction look like, step by step?" | HTTP/TLS behavior ([L05](./lessons/L05-tls-handshake-and-the-trust-chain.md), [L06](./lessons/L06-http-evolution-multiplexing-and-head-of-line-blocking.md)): redirects, headers, status, cert, protocol version, timing breakdown |
| `openssl s_client` | "What certificate chain and TLS parameters does this endpoint actually present?" | TLS rung: expiry, hostname mismatch, missing intermediate, protocol/cipher negotiation |
| `tcpdump` / Wireshark | "What bytes actually left and arrived on the wire?" | Ground truth when higher-level tools disagree with reality; handshake, resets, retransmits |
| `ss` / `netstat` | "What sockets does this host have open, and in what state?" | Local endpoint truth: is it listening, are connections stuck in a state, port conflicts |
| `ip` / `ifconfig`, `ip route` | "What is this host's own addressing and routing decision?" | Addressing/subnet rung ([L02](./lessons/L02-ip-addresses-subnets-and-cidr.md)): wrong gateway, missing route, dual-stack surprises |

---

## Core tools, deeply

### `dig` — the name-resolution truth serum

**What it is.** A DNS query tool that shows you the exact answer a resolver returns, including record type, value, and TTL, without your application's caching or connection logic in the way.

**How a staff engineer actually uses it.** Not to "look up an IP" — your browser does that. You use `dig` to answer *which* resolver gave *which* answer and *why they differ*. The signature staff habit is querying the same name against several vantage points: your local resolver, a public resolver, and the domain's own authoritative server. When those three disagree, you have learned something enormous in one minute — a stale cache, a split-horizon (internal vs. external) view, or a change that has propagated to some resolvers but not others. You read the TTL not as trivia but as a countdown: it tells you how long the wrong answer will persist even after you fix the record, because propagation is cache expiry, not spreading (see [L04](./lessons/L04-dns-resolution-records-and-ttls.md)).

**Power move.** Trace the full delegation from the root down (`dig +trace`) to see *where* in the hierarchy the answer is coming from. When someone insists "DNS is fine, I can resolve it," a trace that shows the authoritative server handing back a different record than the recursive resolver caches ends the argument instantly.

**Blind spot.** `dig` tells you what a resolver *returns*, not what your *application* used. Your app may cache DNS itself (many runtimes and connection pools do, sometimes ignoring TTL entirely), so a perfect `dig` answer can coexist with an app still hitting the old IP. `dig` also cannot tell you whether the resolved host will actually *accept* a connection — resolution success and reachability are different rungs.

### `traceroute` / `tracert` — the path cartographer

**What it is.** A tool that maps the sequence of router hops between you and a destination by eliciting responses from each hop in turn, showing per-hop latency.

**How a staff engineer actually uses it.** You reach for it when the problem is "slow" or "works from here but not from there," because those are *path* problems. The skill is reading it correctly, which mostly means reading it *skeptically*. A single high-latency hop in the middle is usually not your problem — routers deprioritize replying to traceroute probes, so a hop can look slow while forwarding real traffic perfectly. What matters is latency that is high *and stays high for every hop after it*, and where the trace *stops advancing* — that terminal point is where packets are actually dying. You also watch for the path changing between runs (asymmetric or load-balanced routing), which explains "intermittent" behavior that no single capture reproduces.

**Power move.** Run it from *both directions* when you control both ends. Internet routing is frequently asymmetric — the path out is not the path back — and a one-directional trace can send you hunting on the wrong half of the route entirely.

**Blind spot.** It shows the *forward* path's hops and their willingness to reply, not the return path, and not application health. A clean traceroute to a host that is refusing connections proves only that packets can reach the front door; it says nothing about whether anyone answers it. Firewalls that silently drop probe traffic also make healthy paths look broken partway.

### `curl -v` — the application-layer narrator

**What it is.** An HTTP client whose verbose mode narrates the entire transaction: DNS resolution, connection, TLS handshake, request headers sent, response headers received, and status.

**How a staff engineer actually uses it.** `curl -v` is the fastest way to collapse "the site is broken" into a specific layer, because it *labels each step as it happens*. You watch which stage it stalls or fails at: if it hangs before "Connected," it is DNS or reachability; if it connects but stalls in the TLS handshake, it is a certificate or negotiation problem; if TLS completes but the response is a 502 or 504, you are past the edge and into the origin or load balancer ([L08](./lessons/L08-load-balancing-proxies-and-cdns.md)). You lean on it to see the *negotiated protocol version* and the *actual redirect chain* and the *response headers that reveal which cache or proxy served you* — the same request semantics across HTTP/1.1, 2, and 3, so it isolates version-specific behavior cleanly ([L06](./lessons/L06-http-evolution-multiplexing-and-head-of-line-blocking.md)).

**Power move.** Use curl's timing breakdown to separate DNS time, connect time, TLS time, and time-to-first-byte. When a page is "slow," that split immediately tells you whether you are paying for name resolution, connection setup, handshake round trips, or a slow origin — which are four completely different fixes (see the latency rung, [L09](./lessons/L09-latency-bandwidth-and-performance-reasoning.md)).

**Blind spot.** `curl` is a single, fresh, well-behaved client. It does not reproduce browser connection reuse, parallelism, HTTP/2 stream multiplexing under load, or the head-of-line blocking that only shows up with many concurrent assets. A page that curls perfectly can still feel broken in a real browser because the failure is a concurrency or caching behavior curl never exercises.

### `openssl s_client` — the certificate inspector

**What it is.** A tool that opens a raw TLS connection to an endpoint and dumps the certificate chain it presents along with the negotiated protocol and cipher.

**How a staff engineer actually uses it.** When TLS fails, the browser's error is a euphemism ("your connection is not private"). `openssl s_client -connect host:443` gives you the unvarnished chain: which certificate the server sent, which intermediates it included (or forgot), the expiry dates, and the names the cert is valid for. The staff diagnosis is fast because the four classic failures each have a distinct fingerprint here — an expired leaf, a hostname the cert's Subject Alternative Names don't cover, an *incomplete chain* (the server didn't send the intermediate, so some clients can't build a path to a trusted root), or a version/cipher mismatch (see [L05](./lessons/L05-tls-handshake-and-the-trust-chain.md)).

**Power move.** Reproduce the *client's* view by pointing it at the exact hostname via SNI. The incomplete-chain bug is insidious precisely because it works in your browser (which cached the intermediate from an earlier site) and fails for a fresh client that has no cached intermediate. Testing with a clean tool from a clean host reproduces the customer's failure your browser is hiding.

**Blind spot.** It validates what the *server presents*, not what a *specific client* trusts. Trust anchors differ across OSes, browsers, and language runtimes; a chain that one client accepts another rejects because its root store is older or narrower. The tool also connects at the moment you run it — it cannot tell you the cert *will* be renewed before it expires, which is the failure that actually pages you.

### `tcpdump` / Wireshark — the wire's ground truth

**What it is.** Packet capture: the literal bytes crossing an interface, decoded per protocol. `tcpdump` is the terse CLI; Wireshark is the graphical analyzer, and they read the same captures.

**How a staff engineer actually uses it.** This is the court of last resort — the tool you invoke when the higher-level tools *disagree with each other* or with reality, and you need to know what actually happened on the wire rather than what some abstraction claims. You capture narrowly (filter by host and port before you record — an unfiltered capture on a busy host is a firehose that buries the signal) and you look for a small number of tells: did the three-way handshake complete, or did the SYN go out with no SYN-ACK returning (reachability or firewall)? Are there retransmissions (loss)? Did a RST appear, and *which side* sent it (an application refusing, versus a middlebox tearing down)? Those signatures map directly onto the transport rung ([L03](./lessons/L03-tcp-vs-udp-and-the-life-of-a-connection.md)).

**Power move.** Capture *simultaneously on both ends* of the connection and compare. This is the single most decisive move in network debugging: if the sender's capture shows bytes leaving that never appear in the receiver's capture, the loss is unambiguously in the middle (a NAT, firewall, or link) and you have cut the entire problem in half with one experiment. Nothing else in the toolbox gives you that certainty.

**Blind spot.** Packet capture shows transport reality but is nearly blind to *encrypted payload* — with TLS, you see the handshake and the connection lifecycle but not the plaintext, so it cannot tell you *why* the application behaved as it did, only *that* the bytes flowed. It is also volume-hostile and easy to misread: capturing everything drowns you, and packet-level detail can seduce you into the weeds on a problem that a 30-second `dig` would have solved. Reach for it when cheaper layers have genuinely failed to answer.

### `ss` / `netstat` — the local socket ledger

**What it is.** A snapshot of the host's own sockets: what is listening, what is connected, and the TCP state of each connection.

**How a staff engineer actually uses it.** Before blaming "the network," you confirm the *local* truth, and `ss` is how. Is the service actually listening on the port and interface you think it is (a service bound to loopback only will refuse every external client while looking perfectly healthy locally)? Are connections piling up in a particular state — many in a half-open or waiting-to-close state points at a specific transport pathology rather than a routing problem. It answers the embarrassing-but-common root causes — wrong bind address, port conflict, exhausted local ports — that would otherwise send you traceroute-ing across the internet for a bug living on your own box.

**Power move.** Check the *listen address*, not just the port. "It's listening on 8080" and "it's listening on 127.0.0.1:8080" are wildly different facts — the second explains "works when I curl it on the server, times out from everywhere else" with no further investigation.

**Blind spot.** It is a *local* and *instantaneous* view: it describes this host's sockets right now, and tells you nothing about the peer, the path, or what happened a second ago. A connection stuck in a waiting state is a symptom whose cause lives elsewhere.

---

## Choosing under pressure

When the page fires, resist the urge to open five terminals. Match the *symptom shape* to the first instrument:

- **"The site is down / times out."** Start at the top with `curl -v` from a clean host. Its step labels tell you in one shot whether you failed at DNS, connect, TLS, or origin — which routes you to `dig`, `traceroute`, `openssl s_client`, or the load-balancer/origin respectively. One command, and you know which of the next tools to grab.
- **"It's slow (but works)."** This is almost always a path or round-trip problem, not an outage. Reach for curl's timing split first to see *which phase* is slow, then `mtr` (not a single traceroute) if the slowness is in the path, because intermittent loss only reveals itself over many probes. Resist "add bandwidth" — most slowness is latency- or RTT-bound (see [L09](./lessons/L09-latency-bandwidth-and-performance-reasoning.md)).
- **"HTTPS error / certificate warning."** Go straight to `openssl s_client` against the exact hostname from a clean client. The chain dump names the failure — expired, mismatched, or incomplete — faster than reading the browser's euphemism.
- **"Works for some users, not others."** Suspect DNS divergence or asymmetric routing first. Run `dig` from multiple vantage points to catch split answers or half-propagated changes, and `traceroute` from an affected location to catch a path that only some users traverse. The tool that lies to you here is *your own machine*, which works fine — so measure from where it's broken, not from where it isn't.

---

## Setup that pays rent

The incident is not the time to add logging. The staff move is to make the path observable *before* it breaks, so that when it does, the evidence is already sitting there and triage is reading, not archaeology. Invest here in calm weather:

- **Structured logs with a request ID that follows the request across every hop.** A request that crosses a CDN, a load balancer, and an origin is impossible to reconstruct after the fact unless a single ID ties those log lines together. This is the difference between "grep three systems and correlate by hand" and "one query." Wire it in before you need it.
- **Distributed tracing with per-span timing.** The latency rung teaches that a cold request pays compound round trips — DNS, TCP, TLS, first byte ([L09](./lessons/L09-latency-bandwidth-and-performance-reasoning.md)). Tracing turns that from a guess into a measurement, showing you *which* span ate the time so you fix the real bottleneck instead of the loudest one.
- **Health signals that mean something.** A health check that returns 200 as long as the process is alive is worse than useless — it keeps a broken backend in the load-balancer pool. A health endpoint that actually exercises the dependency path lets connection draining and failover do their jobs (see [L08](./lessons/L08-load-balancing-proxies-and-cdns.md)).
- **Lowered TTLs ahead of any planned DNS change.** TTL is your rollback window. Lower it *days* before a migration, not the hour of, because the old TTL — not your change — determines how long the world keeps hitting the old address (see [L04](./lessons/L04-dns-resolution-records-and-ttls.md)).
- **Synthetic probes from multiple regions.** The "works for some users" class of bug is invisible from a single vantage point. Continuous checks from several geographies catch DNS divergence, regional path failures, and edge-node problems while they are small, and give you a *baseline* — you cannot tell "slow" from "normal" without knowing what normal was.

## See also

- [Debugging at staff level](./debug.md) — the playbook that wields these instruments
- [Concepts ladder](./concepts.md) — the ten rungs each tool maps onto
- [Dictionary](./dictionary.md) — every term used above, defined
- [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md) — deeper on the transport and TLS internals
- [../dns/_index.md](../dns/_index.md) — the naming layer in full
- [../incident-response/_index.md](../incident-response/_index.md) — running the incident these tools serve
