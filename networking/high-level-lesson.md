# Networking — Fundamentals to Production: The Complete Ladder

Networking is the discipline of getting a message reliably from one machine to another across a path neither end controls. This lesson climbs a ten-level ladder from "what is a network" all the way to "diagnose a production incident behind a CDN and load balancer." By the end you'll be able to: place any protocol in the stack, compute subnets by hand, explain TCP vs UDP tradeoffs, run and interpret `dig`, read a TLS handshake and diagnose certificate errors, explain why HTTP changed wire formats three times, reason about NAT and firewalls, diagram a request through proxies/load-balancers/CDNs, distinguish latency from bandwidth problems, and run a disciplined layer-by-layer debugging triage on a live incident.

Each level builds vocabulary the next level assumes — work it in order. Every concept from the source ladder's ten concept-clusters is covered here; nothing has been dropped, only compressed.

**How to use this lesson:** Read a level, then talk it through out loud — explain the "Prove it" task back in your own words before moving on. Ask me to quiz you, to go deeper on any subsection, or to work through the hands-on Handle for a level. This file is self-contained — no other notes needed.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain hosts/links/packets, place protocols in the four-layer TCP/IP stack, draw encapsulation |
| 2 | Beginner | Read/write CIDR, compute network/broadcast/host-range by hand, know private/loopback/link-local ranges |
| 3 | Novice | Narrate the TCP handshake/teardown, explain flow vs. congestion control, choose TCP vs UDP |
| 4 | Novice | Trace DNS resolution, know record types, explain TTL/caching and why "propagation" is really cache expiry |
| 5 | Intermediate | Narrate the TLS handshake, verify a chain of trust, diagnose the 5 classic TLS failures |
| 6 | Intermediate | Explain HTTP/1.1 vs 2 vs 3, locate head-of-line blocking at each layer, explain why HTTP/3 moves to QUIC |
| 7 | Advanced | Explain NAT translation tables, diagnose asymmetric ("can't be reached inbound") failures, use stateful firewalls |
| 8 | Advanced | Distinguish L4/L7 load balancing, explain CDN caching/invalidation, debug "one backend misbehaving" |
| 9 | Expert | Distinguish latency from bandwidth, compute bandwidth-delay product, rank the highest-leverage performance fixes |
| 10 | Master | Run a disciplined layer-by-layer triage with dig/traceroute/tcpdump, write a root cause, design for observability |

---

## Level 1 — What a Network Is, and Why We Think in Layers

**Capability:** Given a blank whiteboard, sketch the four TCP/IP layers, label what each owns, and explain in one sentence why layering is useful.

**Concepts in this cluster:** hosts and links; the OSI seven-layer reference model vs. the practical TCP/IP four-layer model; the peer-to-peer illusion each layer maintains; encapsulation (headers wrapping payload like nested envelopes) and decapsulation; where real protocols live in the stack.

### Teaching

A network is just computers connected by links, and the entire intellectual project of networking is getting a message from one to another reliably across a path neither end controls. The trick that makes this tractable is **layering**: each layer does exactly one job, hands its output to the layer below, and trusts that layer to deliver it — without needing to know how. Picture inter-office mail: you seal a letter in an envelope addressed to a colleague; the floor clerk seals that in a building envelope; the inter-building courier only cares about the building code; the truck driver only cares about roads. Nobody needs to understand anyone else's job. That separation is why the internet works — millions of organizations can build independently because each layer has a clean contract above and below.

Two models describe this. The **OSI model** has seven layers (Physical, Data Link, Network, Transport, Session, Presentation, Application) and is a teaching taxonomy — no real protocol maps cleanly onto all seven; Sessions and Presentation are mostly absorbed into "Application" in practice. It survives as vocabulary: "Layer 3" means IP-level, "Layer 7 load balancer" means it understands HTTP. The **TCP/IP model** collapses this into four practical layers that map directly to what's actually implemented: **Application** (HTTP, DNS, SMTP, SSH, TLS), **Transport** (TCP, UDP), **Internet** (IP, ICMP), and **Link/Network Access** (Ethernet, Wi-Fi, ARP). Use TCP/IP for implementation, OSI for vocabulary and as a debugging compass ("is Layer 1 up? Layer 2? Layer 4?").

The core mechanical idea is **encapsulation**: as a message descends the sender's stack, each layer wraps it in its own header (sometimes a trailer too), and on the receiver's side each layer strips its own header and hands the remainder up — this is **decapsulation**. Walk a browser's HTTPS GET request down the stack: the Application layer produces the HTTP request text as pure payload. TCP wraps it in a segment with a header carrying source/destination port, sequence number, ack number, and flags (SYN/ACK/FIN) — TCP doesn't know it's carrying HTTP, it just sees bytes. IP wraps the TCP segment in a packet with source/destination IP, TTL, and a protocol field (6=TCP, 17=UDP) — IP doesn't know about TCP internals. Ethernet wraps the IP packet in a frame with source/destination **MAC address** (the *next hop's* MAC, not the final destination's — MAC is local-link only) and an EtherType field, plus a trailer (frame check sequence) for error detection. The physical layer just converts this to electrical signals, light, or radio — no headers, just bits-to-physics. On the receiving end this unwinds in exact reverse: strip Ethernet, check destination MAC matches, hand IP packet up; strip IP, check destination IP matches and read the protocol field, hand TCP segment up; strip TCP, check destination port, hand HTTP bytes to the listening process.

Each layer maintains a **peer-to-peer illusion**: your browser believes it's talking directly to the server's HTTP implementation; TCP on your machine believes it's talking directly to TCP on the server. This is why layers are swappable — switch from Ethernet to Wi-Fi and HTTP keeps working because only the link layer changed; add HTTPS (TLS between application and transport) and TCP keeps working underneath.

A useful mental workflow for placing any new protocol: name it, ask what job it does (addressing/routing → Internet layer; end-to-end delivery between processes → Transport; meaning/format of an exchange → Application; node-to-node on one physical segment → Link), ask what header field it adds and why, ask what it trusts the layer below to do, and ask what it hides from the layer above. QUIC, for example, is a Transport-layer protocol (it manages end-to-end delivery with its own reliability) that itself runs over UDP; it adds a connection ID (unlike TCP's four-tuple) so a connection can survive an IP address change; it trusts UDP to ferry datagrams; it hides packet loss/reordering/retransmission from HTTP/3 above it.

### Prove it

Draw the journey of a single web request as it descends the sender's stack (HTTP → TCP → IP → link), crosses the wire, and climbs back up the receiver's stack — label which header each layer adds and strips, and name one real protocol per layer.

---

## Level 2 — Addresses, Subnets, and CIDR

**Capability:** Given an IP address and a /N prefix, determine the network address, broadcast address, and whether a second address is on the same subnet — without a calculator.

**Concepts in this cluster:** IPv4/IPv6 address structure; network portion vs. host portion; subnet mask and CIDR notation; private/loopback/link-local/documentation ranges; address vs. route; routing tables and longest-prefix match; the default gateway decision.

### Teaching

An IP address is like a postal address: everything except the house number describes the "neighborhood," and only once mail reaches the right neighborhood does the house number matter. Every IPv4 address (32 bits, written as four dotted decimal octets) splits into a **network portion** (the neighborhood — shared by every machine on the local network) and a **host portion** (the house number — distinguishes individual machines). The **subnet mask** — a 32-bit run of 1s followed by 0s — marks where that split happens; **CIDR notation** just counts the 1s: `192.168.1.42/24` means the first 24 bits are network, the last 8 are host.

From an address+prefix you can derive four things by hand: **binary-AND** the address with the mask to get the **network address** (host bits zeroed — this names the subnet, it's not assignable to a host); **OR** the network address with the inverted mask to get the **broadcast address** (host bits all 1s — delivers to every host on the subnet, also not assignable); the **usable host range** is everything strictly between those two; the **host count** is 2^(host bits) − 2 (subtracting the network and broadcast addresses). A /24 gives 254 usable hosts; a /30 gives exactly 2 (the classic point-to-point router link); a /32 addresses exactly one host (used in routing tables and firewall rules for surgical precision, not a mistake). Two addresses are on the **same subnet** if and only if ANDing each with the same mask yields the same network address — this single test determines whether traffic flows across a switch directly (fast, Layer 2, using **ARP** to resolve the destination's MAC address) or must go to the **default gateway** (a router, itself always inside the local subnet).

Certain ranges are reserved and matter operationally: the **private ranges** (RFC 1918) — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` — are free for internal use and never routed on the public internet (but "private" is not "secure": anyone on the same LAN can still reach it). **Loopback** `127.0.0.0/8` (any address in the block, not just `127.0.0.1`) stays inside the machine — `localhost` resolves here. **Link-local** `169.254.0.0/16` is what a machine self-assigns when DHCP fails — seeing this on a production box means investigate DHCP, not the application. IPv6 uses the identical network/host logic at 128 bits, colon-hex notation (`2001:db8::1`), with `::1` as loopback, `fe80::/10` as link-local, and `fc00::/7` as the RFC-1918 equivalent.

A critical distinction: **an address tells you who a machine is; a route tells you how to reach it.** A machine can have a perfectly valid address and be totally unreachable if no route exists, a firewall drops the traffic, or NAT hides it (Level 7). Every host — not just routers — keeps a **routing table**: a priority list of destination-prefix → gateway/interface rules. The catch-all entry `0.0.0.0/0` (the **default route**) matches anything not more specifically matched. When multiple entries could match, **longest-prefix match** wins — a /24 beats a /16 beats a /0. This is the exact same rule backbone routers use at internet scale, just with millions of entries instead of two or three.

### Prove it

Given a host address and CIDR prefix, compute the network address, broadcast address, usable host range, and host count by hand; then explain why two given addresses are or are not on the same subnet and what that implies for whether traffic hits the default gateway.

---

## Level 3 — TCP vs. UDP — Reliability, Ports, and the Life of a Connection

**Capability:** Walk through what happens on the wire when a browser first connects to a web server — handshake through first bytes — and explain what would differ with UDP.

**Concepts in this cluster:** ports and sockets as transport-layer demultiplexing; the 4-tuple connection identifier; TCP's three-way handshake, sequence/ack numbers, retransmission, flow control, congestion control, four-way teardown; UDP's stateless datagram model; protocol choice per workload.

### Teaching

An IP address gets a packet to the right *machine*; a **port** (16-bit, 0–65535) narrows it to the right *process on that machine*. The combination is a **socket**, and a TCP connection is uniquely identified by the **4-tuple**: (source IP, source port, destination IP, destination port) — this is how your browser can hold dozens of simultaneous connections to the same server, each with a different ephemeral source port. **Well-known ports** (0–1023: 80/HTTP, 443/HTTPS, 22/SSH, 53/DNS) are conventionally reserved; **ephemeral ports** (roughly 1024–65535) are what the OS hands out for outgoing client connections.

**UDP** is the courier who throws the envelope through the mail slot and walks away: four header fields (source port, destination port, length, checksum), no handshake, no ordering, no delivery guarantee, no retransmission. If a datagram is lost, the sender never knows. This sounds bad but is exactly right for a large class of workloads.

**TCP** turns unreliable IP into a reliable, ordered byte stream through several interlocking mechanisms. It opens with the **three-way handshake**: client sends **SYN** with an **Initial Sequence Number**; server replies **SYN-ACK** acknowledging the client's ISN and sending its own; client replies **ACK**. This costs one round trip before any data flows, and the connection only becomes **ESTABLISHED** after all three messages complete — a failed `connect()` means the SYN-ACK never arrived. Every byte carries a **sequence number**; the receiver cumulatively **ACK**s the highest contiguous byte received, so gaps, duplicates, and reordering are all detectable. If an ACK doesn't arrive within the adaptive **retransmission timeout (RTO)**, TCP resends; a faster signal is **three duplicate ACKs**, which triggers immediate **fast retransmit** without waiting for the timeout. **Flow control** protects the *receiver*: the **receive window (rwnd)** in every TCP header tells the sender how much buffer space remains, and a window that collapses to zero signals a slow consumer. **Congestion control** protects the *network*: TCP maintains a **congestion window (cwnd)**, growing it exponentially during **slow start** until a threshold, then linearly during **congestion avoidance**, and halving it on detected loss — this saw-tooth pattern is TCP being a polite citizen, probing capacity without overwhelming shared infrastructure. Closing gracefully takes a **four-way teardown** (FIN, ACK, FIN, ACK — each direction closes independently, so a connection can be "half-closed"), after which the initiator sits in **TIME_WAIT** for roughly twice the maximum segment lifetime to absorb stray delayed packets — a common trap for servers making many short-lived outbound connections, which can exhaust ephemeral ports if not pooled. **RST** is the abrupt alternative to a graceful close — seen when nothing is listening, a firewall kills a session, or a process crashes.

The workload-choice logic, made concrete: a **2GB file download** needs TCP because a single corrupted or missing byte can ruin the whole archive, and the handshake/congestion-control overhead is negligible against the transfer size. A **live voice call** needs UDP — a lost 20ms audio packet is better skipped and concealed by the codec than retransmitted 100ms late, by which point it would just create jitter and stalls; this is why WebRTC, Zoom, and VoIP all use UDP or QUIC. A **DNS query** is UDP for a different reason: the whole exchange is one query and one tiny answer — one round trip — versus TCP's minimum eight packets (three handshake, one query, one response, three teardown); DNS falls back to TCP only for oversized responses like zone transfers or DNSSEC payloads. The universal caution: don't assume UDP is "faster" without measuring — TCP's overhead is often irrelevant, and correctness usually outweighs marginal savings.

### Prove it

Narrate a TCP connection from SYN to FIN using a real capture or state diagram, identifying the handshake, a retransmission, and teardown; then justify for three workloads (file download, live voice, DNS query) whether you'd build on TCP or UDP and why.

---

## Level 4 — DNS — Turning Names Into Addresses, and the TTL Trap

**Capability:** When a colleague says "I updated the DNS record an hour ago, why isn't it working?", explain every caching layer that might still be holding the old answer.

**Concepts in this cluster:** the DNS hierarchy (root → TLD → authoritative); stub vs. recursive resolvers; record types (A, AAAA, CNAME, MX, NS, TXT, SOA); TTL as a caching lease, not a push; negative caching; split-horizon DNS.

### Teaching

DNS is a giant globally distributed phone book with no single copy — instead a hierarchy: **root servers** know which servers handle each top-level domain; **TLD** registries know which **authoritative name servers** are responsible for each registered domain; the authoritative server holds the actual records. Your OS's **stub resolver** does almost nothing itself — it hands the query to a configured **recursive resolver** (your ISP's, or a public one like 8.8.8.8), which does the real work: walking root → TLD → authoritative, collecting the final answer, and caching it. DNS never carries your actual traffic — it's purely a lookup, and your application opens a separate TCP/UDP connection to whatever IP it returns.

A DNS zone holds **resource records**, each with a name, TTL, class, type, and data. **A** maps a name to an IPv4 address; **AAAA** to IPv6; **CNAME** aliases one name to another (and the resolver must follow the chain — CNAMEs cannot coexist with other records at the same name, and cannot sit at the zone apex, which must carry NS/SOA records — some providers offer proprietary "ALIAS"/"ANAME" workarounds); **MX** identifies mail servers with a priority (lower wins, and MX must point to a *hostname*, never a raw IP); **NS** delegates a zone to its authoritative servers; **TXT** holds arbitrary text — heavily load-bearing today for SPF, DKIM, and domain-ownership verification; **SOA** carries zone metadata including the negative-caching minimum.

Every record carries a **TTL** in seconds — a lease telling every resolver in the chain how long it's *permitted* to cache the answer, not a guarantee of when it will re-check. This is the crux of the lesson: **there is no active "propagation."** You do not broadcast a DNS change; you publish a new answer and wait for old cached leases to expire, independently, at different resolvers, at different times. The correct mental model is "waiting for caches to expire," not "waiting for the change to spread." This is exactly why the standard migration runbook is: lower the TTL to something small (e.g. 300s) *days before* the change, wait the full duration of the *old* TTL so every cache expires and re-fetches the new short TTL, then make the actual cutover — your maximum exposure during rollback becomes just the new low TTL, not the original long one. Note also that low TTLs are a best-effort *request* to resolvers — some enterprise resolvers impose their own minimum floor and may ignore very short values, so plan conservatively.

**Negative caching** is an easily-missed trap: querying a name that doesn't exist yet returns **NXDOMAIN**, and that negative result is cached too (for the duration in the SOA's MINIMUM field) — so if you query a name before creating its record, your resolver may serve the cached "doesn't exist" answer for minutes after you fix it. **Split-horizon DNS** serves different answers to internal vs. external clients (private IP vs. public IP) — a real and confusing source of "works on my machine" bugs at the DNS layer, diagnosable by checking which server (the `SERVER:` line in `dig` output) each party actually queried.

The tool of the trade is `dig`: `dig example.com A` (or MX, TXT, NS) reads records and their remaining TTL as seen by whichever resolver answered; `dig @8.8.8.8 ...` targets a specific resolver directly, bypassing your OS cache; `dig +trace` performs the walk itself (root → TLD → authoritative), the single most useful command for locating exactly where a resolution chain breaks.

### Prove it

Use `dig` to trace a name's full resolution path, read the records and their TTL values, and write a short runbook for changing a record with minimal downtime — explaining the TTL-lowering step and why propagation is really cache expiry, not "spreading."

---

## Level 5 — TLS — Encryption, Identity, and the Handshake

**Capability:** Given a TLS error message in a browser or curl, identify which of the five classic failure modes is occurring and state the correct fix without guessing.

**Concepts in this cluster:** confidentiality, integrity, authentication; the chain of trust and certificate authorities; the TLS 1.3 handshake steps; Diffie-Hellman key exchange; SNI; certificate validity/revocation; the classic failure modes.

### Teaching

TLS provides exactly three properties. **Confidentiality**: the payload is encrypted (symmetric ciphers like AES-GCM after the handshake) so an eavesdropper sees only ciphertext. **Integrity**: tampering is detectable — every TLS record carries a MAC, and flipping a single bit breaks it. **Authentication**: you can verify which server you're actually talking to — without this, a perfectly encrypted channel to an attacker is worthless. What TLS explicitly does *not* hide: the server's IP address, and (absent Encrypted Client Hello, still rolling out) the hostname you're connecting to, sent in the clear via **SNI**.

Authentication rests on a **chain of trust**. A **certificate** is a signed document saying "this public key belongs to `example.com`," signed by a Certificate Authority. Your OS/browser ships a hardcoded list of trusted **root CAs**. A root's certificate is self-signed and terminates the chain; day-to-day signing is done by **intermediate CAs** (so the root's private key can stay offline in a vault) — the typical chain is Root → Intermediate → Server certificate, and your client walks it upward until it finds a trusted root. If it can't, you get "connection not private."

The TLS 1.3 handshake takes one round trip. **ClientHello**: client sends supported versions, cipher suites, a random nonce, and speculative Diffie-Hellman key-share data. **ServerHello + Certificate + CertificateVerify + Finished** (bundled in one flight): server picks the cipher suite and version, sends its nonce and DH key share, its certificate chain, a signature proving it holds the matching private key, and a Finished MAC over the transcript so far. Both sides can now independently compute the same shared session key from the two DH halves plus the nonces — the secret itself is never transmitted. **Client Finished**: the client verifies the chain, the signature, and the MAC, then sends its own Finished; from here every record is encrypted, and application data (the HTTP request) can ride the very next flight — no extra round trips. The underlying trick, **Diffie-Hellman** (in TLS 1.3, ephemeral elliptic-curve DH / ECDHE, typically on X25519): both sides contribute a private random value, exchange public "shares" derived from it, and each independently combines the other's share with their own private value to land on the identical secret — a secret that's computationally infeasible to derive from the public shares alone. Using *ephemeral* DH (discarded after the session) rather than the server's static key gives **forward secrecy**: compromising the server's long-term key later doesn't unlock past sessions.

**SNI** exists because one IP can host hundreds of HTTPS sites, and the server must know which certificate to present *before* the encrypted channel exists — so the client announces the target hostname in plaintext in the ClientHello. Certificates carry `Not Before`/`Not After` validity windows, and can be revoked early via **CRL** (a downloadable list — heavy), **OCSP** (a live per-certificate query — adds latency and a privacy leak to the CA), or the preferred **OCSP Stapling** (the server pre-fetches and attaches its own signed OCSP response, so the client needs no extra round trip).

The five classic failure modes, diagnosable from symptom to fix: **(1) Expired certificate** — `Not After` is in the past; renew, and set a 30-day-out expiry monitor so you never rely on memory. **(2) Hostname mismatch** — the connected hostname isn't in the cert's **SAN** (Subject Alternative Name — the field modern clients actually check; the legacy CN is ignored); common causes are a missing `www` variant, connecting by raw IP, or a wildcard (`*.example.com`) not covering the apex or a two-level subdomain; fix by reissuing with the right SANs or fixing virtual-host routing. **(3) Incomplete/missing intermediate certificate** — the server sends only the leaf, not the intermediates needed to build the chain; mobile clients are less forgiving of this than desktop browsers, which sometimes auto-fill gaps via AIA chasing; fix by serving the full chain (leaf + intermediates, not the root) — Let's Encrypt's `fullchain.pem` does this correctly by default. **(4) Protocol/cipher negotiation failure** — the server only offers deprecated TLS 1.0/1.1 (vulnerable to BEAST/POODLE) that modern clients refuse; fix by enabling TLS 1.2/1.3 and disabling the old versions. **(5) Self-signed certificate in production** — fine for internal tooling where you control and install the trust anchor, never appropriate for public HTTPS; get a CA-issued cert (Let's Encrypt is free and auto-renewing). A sixth, less common case is **certificate pinning mismatch**, where an app hardcodes an expected cert/key and breaks after a legitimate rotation — coordinate pin updates with your rotation schedule.

### Prove it

Inspect a live site's certificate chain and negotiated parameters with a CLI tool (`openssl s_client`), walk through each handshake step in plain English, and diagnose three classic TLS errors (expired, hostname mismatch, incomplete chain) from their symptoms to their fix.

---

## Level 6 — HTTP/1.1 vs. 2 vs. 3 — Multiplexing and Head-of-Line Blocking

**Capability:** Explain why a site with many small resources might not benefit from HTTP/2 as much as expected on a lossy link, involving TCP head-of-line blocking, and what HTTP/3 changes.

**Concepts in this cluster:** stable HTTP semantics vs. changing wire format; HTTP/1.1 keep-alive and connection-level head-of-line blocking; HTTP/2 binary framing, streams, multiplexing, HPACK, and the TCP-level HOL blocking it exposes; HTTP/3's move to QUIC over UDP and what that buys.

### Teaching

What stays constant across all three HTTP versions is **semantics**: methods (GET/POST/PUT/DELETE...), status codes, and headers mean the same thing everywhere. What changes is purely the **wire format** — how those semantics get encoded and transported.

**HTTP/1.1** is text-based, and its core limitation is that a single connection processes one request-response cycle at a time. **Keep-alive** let connections persist across sequential requests (avoiding a fresh handshake every time), but responses still had to return in the exact order requests were sent — a slow response blocks everything queued behind it on that connection. This is **connection-level head-of-line blocking**. Pipelining was specified to help but was inconsistently implemented and largely abandoned. The real-world workaround: browsers open roughly six parallel TCP connections per origin — which works, but multiplies connection setup, TLS handshake, and slow-start cost by six, and a 30–80 asset page load still queues in batches (a "staircase" pattern in a waterfall chart).

**HTTP/2** redesigns this with a **binary framing layer**: every message becomes discrete frames tagged with a stream ID, carried over one TCP connection. A **stream** is a logical bidirectional channel for one request/response pair; many streams **multiplex** over the single connection, with frames from different streams interleaved on the wire and reassembled by stream ID at the receiver — a slow response on stream 5 no longer blocks a fast one on stream 7. **HPACK** header compression maintains a shared table between client and server so repeated headers (Host, large Authorization tokens) become tiny index references instead of full strings — a meaningful bandwidth win for API-heavy or mobile traffic. **Server push** (proactively sending assets before they're requested) was part of the spec but proved hard to tune correctly and has largely faded from real deployments.

But HTTP/2 traded connection-level HOL blocking for a *transport-level* one it cannot fix: TCP guarantees strictly in-order delivery to the application. If a packet carrying stream 3's data is lost, TCP will not hand *any* stream's data to HTTP/2 — not stream 1's, not stream 7's — until the lost packet is retransmitted and the gap fills. All multiplexing gains at the application layer are erased by TCP's ordering contract underneath. On reliable data-center links this rarely matters; on lossy links (cellular, flaky Wi-Fi) it is measurable, and studies have shown HTTP/1.1's six independent connections sometimes outperform HTTP/2's single shared connection under loss — because a loss on one HTTP/1.1 connection only stalls that connection, not the other five.

**HTTP/3** doesn't patch HTTP/2's TCP problem — it replaces TCP with **QUIC**, a transport protocol built on **UDP** where each stream carries its own independent flow control and ordering. A lost packet stalls only the stream that needed it; every other stream keeps flowing. QUIC also folds the transport and TLS 1.3 handshakes into a single exchange, so a new connection costs **1-RTT** (versus TCP+TLS's typical two-plus round trips) and a resumed connection to a previously-seen server can hit **0-RTT** — application data in the very first packet. Because QUIC identifies a connection by a **connection ID** rather than TCP's four-tuple, it supports **connection migration**: a phone switching from Wi-Fi to cellular (changing its IP) can keep the same QUIC connection alive, something a TCP connection cannot survive. QUIC also mandates TLS 1.3 — there is no unencrypted QUIC — and uses **QPACK** instead of HPACK for header compression, because HPACK assumed in-order delivery that QUIC doesn't guarantee. The failure-mode shift to internalize: HTTP/3 does not eliminate packet loss, it *localizes the blast radius* of a loss event to one stream instead of the whole connection. A real practical friction: many enterprise firewalls and middleboxes, built assuming TCP-on-443, block or throttle UDP-on-443, forcing automatic fallback to HTTP/2 — check the actual negotiated protocol in DevTools rather than assuming.

### Prove it

Capture or diagram the same multi-asset page load over HTTP/1.1, /2, and /3, and explain exactly where head-of-line blocking occurs in each (connection-level, TCP-level, eliminated) and why HTTP/3's move to QUIC over UDP changes the failure mode.

---

## Level 7 — NAT and Firewalls — How Private Networks Meet the Public Internet

**Capability:** Given "a service inside a private VPC can reach external hosts, but external clients cannot initiate connections to it," explain exactly why, state the minimal fix, and identify any security trade-offs.

**Concepts in this cluster:** why NAT exists; the translation table and Port Address Translation; the outbound/inbound asymmetry; port forwarding and hole punching; stateful firewalls vs. stateless ACLs; cloud security groups vs. network ACLs.

### Teaching

IPv4 has roughly 4.3 billion addresses and the internet ran out, so **NAT (Network Address Translation)** lets an entire private network share one public IP: a router rewrites the source address/port of outbound packets and remembers the mapping in a **translation table** (a.k.a. conntrack table) to reverse it on the way back. The specific mechanism — many private endpoints multiplexed onto one public IP by varying the *port* — is **PAT/NAPT**, colloquially just called "NAT." Picture an apartment building sharing one street address: the front desk (NAT) remembers which apartment placed an outgoing order and routes the delivery back correctly; a stranger showing up unannounced, with no prior order on record, gets turned away.

Walk an outbound TCP connection through it: client `192.168.1.10:54321` sends a SYN to `93.184.216.34:443`. NAT rewrites the source to `203.0.113.5:41000` and records the mapping. The server's SYN-ACK arrives addressed to `203.0.113.5:41000`; NAT looks that up, rewrites the destination back to `192.168.1.10:54321`, and delivers it — the client never knows translation happened. This produces the fundamental asymmetry: **outbound traffic self-registers in the translation table; inbound traffic finds no matching row and is silently dropped** — no RST, no ICMP unreachable, just a timeout from the sender's perspective. This is *the* diagnostic signature: "times out" (packet vanished, NAT/firewall) versus "connection refused" (packet arrived, nothing listening) point to completely different layers.

The fix for hosting something behind NAT is **port forwarding (DNAT)**: a static rule pre-populating the table so inbound traffic to a specific public (IP, port) routes to a specific private (IP, port) — but this requires administrative control of the NAT device, which two arbitrary peers on the internet don't have over each other's routers. That's what **hole punching** solves: both peers contact a third-party **STUN** server that tells each of them what public (IP, port) their own NAT assigned to an outbound connection; they exchange this info and simultaneously send packets to each other's public address, and because each sent outbound first, each NAT already has a permitting table entry when the other's packet arrives. This is clever but fragile — it fails against **symmetric NAT**, which assigns a *different* public port per unique destination, making the STUN-observed port useless for a different peer connection; the fallback is a **TURN** relay server, and **ICE** (used in WebRTC) tries direct, then hole-punched, then relayed paths automatically.

A **stateful firewall** is a related but separate concern from NAT: it tracks connection state via **connection tracking** and automatically permits return traffic for connections *you* initiated, while dropping unsolicited new inbound connections that match no rule — this is what makes modern firewall rule-writing tractable (write outbound rules; returns are automatic). A **stateless** ACL has no memory and evaluates every packet independently, requiring explicit rules in both directions. In cloud terms: a **security group** is a stateful, instance-level firewall (AWS terminology) — write inbound/outbound rules, return traffic is automatic. A **Network ACL (NACL)** is a stateless, subnet-level filter — you must explicitly permit both the inbound service port *and* the outbound ephemeral-port-range return traffic, or connections will hang after the SYN gets through but the reply gets silently dropped. Traffic in a cloud VPC typically passes both layers (NACL then security group), and either can independently drop a packet the other permitted.

Common asymmetric-reachability scenarios and their fixes: a server behind home NAT with no port forward — add the forward, or use an outbound tunnel to a relay. A cloud instance with no inbound security-group rule on the needed port — add the minimum-scope inbound allow. A webhook receiver that works locally but not in production — needs a public address, an open inbound rule, or (for local dev) a tunnel tool. Also worth knowing: **NAT hairpinning/loopback** (reaching your own public IP from inside the same network) is not universally supported — test from truly outside the NAT, not from inside pointed at the public IP.

### Prove it

Map a packet's address and port as it crosses a NAT in both directions, then diagnose a "connection times out but only inbound" scenario by reasoning about NAT state and firewall rules — and state the minimal rule or forwarding change that fixes it.

---

## Level 8 — Load Balancers, Proxies, and CDNs — Scaling and Serving at the Edge

**Capability:** Given "a deployment causes stale assets to be served from a CDN to some users but not others," explain why and design an invalidation strategy that avoids it next time.

**Concepts in this cluster:** forward vs. reverse proxy; L4 vs. L7 load balancing and distribution strategies; health checks and connection draining; sticky sessions; TLS termination models; CDN caching, cache keys, `Vary`, origin shielding, and invalidation strategies.

### Teaching

A **forward proxy** sits in front of *clients* and acts on their behalf (the destination server sees the proxy's IP, not the client's) — corporate content filters and VPN exit nodes are forward proxies. A **reverse proxy** sits in front of *servers*, invisible to the client, forwarding inward — load balancers, CDNs, and API gateways are all reverse proxies. This is what most engineers mean by "proxy" in production contexts.

Load balancing splits into two altitude levels. **L4** operates at the transport layer — it sees only IP/port, cannot parse HTTP, and is extremely fast because it never buffers or parses application data; appropriate when you just need to spread raw connections across identical backends. **L7** fully terminates the client's TCP connection, reads the actual HTTP request, and opens a *separate* connection to the chosen backend — carrying overhead (parsing, buffering, two live connections per request) but enabling routing decisions on URL path, method, Host header, cookies, or custom headers.

Once a pool is chosen, a **distribution strategy** picks the specific instance: **round-robin** cycles predictably but can pile up backlog behind a slow request; **least connections** routes to whichever backend has the fewest active connections and is the right default for heterogeneous request costs; **weighted** variants scale proportionally to declared backend capacity; **IP hash/consistent hash** deterministically pins a client to a backend (a cookie-free form of stickiness, vulnerable to reshuffling on backend death unless using a disruption-minimizing scheme like Rendezvous or Ketama hashing); "**power of two choices**" picks two backends at random and takes the less-loaded one — nearly as good as least-connections without a global counter.

**Health checks** keep the pool honest. Passive checks infer health from real traffic (error/timeout counters) — zero overhead but slow to react. Active checks are synthetic periodic probes (e.g., GET `/health` every few seconds, remove after N consecutive failures, re-add after M consecutive passes) — faster, but only as good as the endpoint: a health check that returns 200 without touching the database will happily keep routing traffic to a backend whose database connection is dead. **Connection draining** (deregistration delay) lets in-flight requests finish before a backend is pulled from rotation — without it, rolling deploys RST requests mid-flight; the drain timeout must comfortably exceed your slowest realistic request. **Sticky sessions** pin a client to one backend (usually via cookie) for applications that store session state in server memory — the cost is uneven load distribution and total state loss if that backend dies; the architecturally correct fix is externalizing session state (Redis, a shared DB) so any backend can serve anyone.

**TLS termination** has three configurations, all covered in Level 5's mechanics: terminate at the edge (the balancer holds the cert, backends see plaintext or a re-encrypted internal hop — enables L7 routing and centralizes cert management); **passthrough** (the encrypted stream rides untouched to the backend, balancer works at L4 using only the SNI to pick a target — needed when regulation forbids any intermediate decryption); **end-to-end** (edge terminates client TLS, then opens a *new* TLS connection to the backend — gets you both L7 routing and internal encryption, at the cost of managing internal certs).

**CDNs** are geographically distributed reverse-proxy caches: a request lands at the nearest **edge node/PoP**, serving from cache on a hit or fetching from **origin** on a miss — the entire value proposition is physics (Tokyo user hitting a Tokyo edge vs. a Virginia origin: ~5ms vs. ~170ms). The **cache key** is usually the URL, but the `Vary` response header folds specific request headers into the key (`Vary: Accept-Encoding` caches gzip and Brotli separately) — the classic footprint gun is accidentally inheriting `Vary: Cookie` or `Vary: Authorization` on static assets, which creates a unique cache entry per logged-in user and silently defeats caching entirely, hammering the origin. `Cache-Control` headers set policy: `s-maxage` specifically controls CDN/shared-cache TTL independent of `max-age` (browser TTL); `public, max-age=31536000` for fingerprinted immutable assets; `private, no-store` for sensitive per-user data. The `X-Cache` response header (HIT/MISS/PASS/REVALIDATED) tells you what happened per-request — but edge nodes don't share caches with each other, so a MISS at one PoP doesn't mean a HIT at the next request's PoP. **Origin shielding** inserts a mid-tier cache between all edges and the origin so a sudden burst of misses across, say, 200 edges collapses into a single origin fetch instead of 200 simultaneous ones — preventing a **thundering herd**. Related is **request coalescing**: multiple concurrent client requests for the same missing key should trigger exactly one upstream fetch, not one per client.

**Invalidation** is the perennial hard problem: wait for TTL expiry (simplest, staleness window guaranteed); purge by exact URL (fast, precise, doesn't scale to thousands of URLs); purge by **surrogate key/cache tag** (tag responses via a header, invalidate an entire group with one call — the most powerful option for complex content graphs); or, the gold standard for static assets, **URL fingerprinting** — embed a content hash in the filename (`app.a3f9c21.js`) so changed content gets a brand-new URL, old URLs stay harmlessly cached forever, and "invalidation" becomes just changing a filename. The classic scenario in the capability statement — some users see stale assets, others don't, after a deploy — is almost always partial invalidation propagation (a purge that hit some edge PoPs before global propagation completed) or cache sharding across regions; the fix is fingerprinted URLs wherever possible, since they sidestep invalidation timing entirely.

For debugging "one backend is erroring intermittently behind a load balancer": get backend identity into the response (`X-Backend-Instance` header), hammer the endpoint and correlate error responses to a specific instance, check why the health check hasn't pulled it (the health endpoint may not exercise the actually-broken dependency), bypass the LB and hit the suspect instance directly to confirm, compare its config/resources/logs against a healthy sibling, and manually deregister it to stop the bleeding before continuing to investigate.

### Prove it

Diagram a request through a reverse proxy, an L7 load balancer, and a CDN edge to an origin, labeling where TLS terminates, where the cache decision happens, and which header drives it; then explain how you'd debug "one server is returning errors but only sometimes" behind a load balancer.

---

## Level 9 — Latency vs. Bandwidth — Reasoning About Network Performance

**Capability:** Given a bulk file transfer between two cloud regions running far below available bandwidth, propose a diagnostic approach and identify the most likely culprit among RTT, window size, loss, and connection count.

**Concepts in this cluster:** bandwidth vs. latency as independent axes; why request/response protocols are RTT-bound; the bandwidth-delay product; handshake round-trip costs and how they compound; jitter; packet loss's effect on TCP throughput; latency-bound vs. bandwidth-bound classification; the ranked list of fixes.

### Teaching

**Bandwidth** is the width of the pipe — bits per second of capacity. **Latency** is the length of the trip — usually measured as **RTT** (round-trip time), since most protocols are request/response and RTT is what you actually feel. These are completely independent: a transoceanic fiber link has enormous bandwidth but ~70–80ms RTT enforced by the speed of light over thousands of kilometers, no matter how wide the pipe; a congested local Wi-Fi channel can have low latency but poor bandwidth. The single highest-leverage insight in this level: **request/response protocols are latency-bound, not bandwidth-bound**, because the client sits idle waiting for each reply before sending the next request — throughput is bounded by RTT count, not pipe width. Doubling bandwidth for a chatty API does nothing if latency is the bottleneck.

Every time a protocol must confirm something before proceeding, it pays a full RTT. A cold HTTPS connection compounds several: DNS resolution (1–3 RTTs if cold, per Level 4), TCP handshake (1 RTT, per Level 3), TLS handshake (at least 1 RTT even with TLS 1.3, per Level 5), then the HTTP request/first-byte itself (1 more RTT). On a 100ms-RTT link that's already 300–400ms before a single byte of the response body arrives — and if the page references 20 more resources each paying their own cycle, you're looking at seconds of overhead that has nothing to do with available bandwidth. Warming the path (DNS cached, connection reused, TLS session resumed) can cut this from 4–6 RTTs down to a single RTT — a 3–6x reduction purchased with zero additional bandwidth.

There is exactly one place bandwidth and latency interact precisely: the **bandwidth-delay product (BDP = bandwidth × RTT)**, the amount of data that must be simultaneously "in flight" to keep a link fully saturated. A 1 Gbps link at 100ms RTT has a BDP of ~12.5 MB — if the TCP window (the sender's cap on unacknowledged bytes outstanding) is smaller than that, the sender stalls waiting for ACKs before the pipe is full, leaving bandwidth unused regardless of how wide the pipe actually is. This is why a "long fat" link (high bandwidth, high latency) is notoriously hard to fill without a properly-sized (or auto-tuned) TCP window — and it's precisely the diagnostic to reach for when a bulk cross-region transfer underperforms its nominal bandwidth.

**Jitter** — variance in packet arrival timing — is separately damaging: real-time media needs a **playout buffer** sized to absorb worst-case jitter, and that buffer itself adds perceived latency; high jitter (Wi-Fi contention, congested router queues) forces bigger buffers and worse experience even when average latency looks fine. **Packet loss interacts catastrophically with TCP's congestion control**: loss is interpreted as a congestion signal, triggering the sender to cut its window — effective throughput scales roughly with the inverse square root of loss rate, so doubling loss can cut throughput by ~30%, and a 1 Gbps link with 2% loss can deliver dramatically less real throughput than a lossless 100 Mbps link. This is exactly why HTTP/3/QUIC (Level 6) matters here too: it doesn't eliminate loss, but a lost packet no longer stalls every multiplexed stream, only its own.

The practical classification test: **if doubling bandwidth would roughly halve completion time, the workload is bandwidth-bound; if it barely changes completion time, it's latency-bound.** Small API calls, sequential asset-heavy page loads, and anything where the client mostly waits are latency-bound. Multi-gigabyte uploads, bulk exports, and CDN-served large media are bandwidth-bound. Most interactive web applications land solidly in the latency-bound category — which is exactly why the highest-leverage web-performance work is almost always about reducing round trips, not upgrading link speed.

The ranked fix list, highest leverage first: **(1) Eliminate the round trip entirely** — cache the response, or prefetch before it's needed; nothing beats not making the trip. **(2) Reuse connections** — keep-alive and pooling amortize DNS+TCP+TLS setup across many requests instead of paying it per request. **(3) Reduce round-trip count per request** — HTTP/2/3 multiplexing, TLS 1.3's single-RTT handshake, 0-RTT resumption for safe (idempotent) requests. **(4) Move closer** — deploy near the user, or terminate TCP/TLS at a CDN edge so the handshake RTT is a short hop even if the origin is far away. **(5) Increase window size** — if the workload really is bandwidth-bound over a high-latency link, ensure the TCP window covers the BDP (usually auto-tuned by modern kernels, but verify it isn't misconfigured). **(6) Buy more bandwidth** — the last resort, appropriate only when the workload is genuinely bandwidth-bound and the link itself is saturated. The diagnostic workflow to get there: measure raw RTT and packet loss with `ping`, break down a real request's timing with `curl -w` (dns/tcp/tls/ttfb/total), compare response-body size against available bandwidth to classify the workload, check for **bufferbloat** (ping under load, not idle — oversized router queues can hide latency spikes that only appear when the link is busy, since nothing is actually dropped so congestion control never engages), and confirm connection reuse is actually happening in DevTools or your HTTP client's pool configuration.

### Prove it

For a given workload, estimate whether it is latency-bound or bandwidth-bound, count the round trips a cold request pays (DNS + TCP + TLS + first byte), and propose the highest-leverage fix (reuse, fewer RTTs, move closer, raise window) with a reason — explicitly avoiding the "just add bandwidth" reflex.

---

## Level 10 — End-to-End Debugging — Owning the Whole Path

**Capability:** Given a production incident describing intermittent connection failures to a service behind a CDN and load balancer, write the full diagnostic runbook layer by layer, tool by tool, and identify the two or three most likely root causes ranked by probability with confirming evidence for each.

**Concepts in this cluster:** the full request path as a sequence of independently-failing operations; what each tool (`dig`, `traceroute`, `tcpdump`, `curl`, `openssl s_client`) actually measures and nothing more; hypothesis-driven bisection; "some users" as a diagnostic clue; designing systems for observability.

### Teaching

Every prior level is a tool in this one. The discipline is refusing to accept "the network is broken" as an answer: bisect the path, form an explicit hypothesis at each layer, gather exactly the one piece of evidence that confirms or kills it, then move on. This is exactly how a doctor works a diagnosis — vital signs first, then a focused exam layer by layer, never jumping straight to an expensive scan.

A request to `https://api.example.com/data` must clear, in order: **DNS resolution** (Level 4 — cached at OS/resolver/app layers per TTL), **routing to the resolved IP** (Level 1/2 — hop by hop), the **TCP handshake** (Level 3 — anything dropping SYNs on the path stalls it), the **TLS handshake** (Level 5 — cipher negotiation, cert presentation, validation), the **HTTP request/response** inside the encrypted tunnel (Level 6/8 — where a proxy or LB may be the actual TLS termination point), and finally **application logic** — which is a legitimate diagnosis your triage must be able to reach explicitly, not a default assumption.

Each tool measures exactly one thing and nothing more — know the boundary. **`dig`** shows the DNS answer, which server answered, query time, and TTL; querying `@8.8.8.8` bypasses your local cache; it says nothing about routing, TCP, TLS, or the app. **`traceroute`/`tracert`** sends packets with incrementing TTLs to map the hop-by-hop path and per-hop RTT via ICMP Time Exceeded replies — but many routers deprioritize or block ICMP, so a silent hop *followed by a normally-responding hop* just means that router filters ICMP, not that it's broken; a *true* break looks like normal hops, then a silent hop, then everything after it is also silent. **`tcpdump`/Wireshark** capture ground truth on the wire — proof a SYN was sent with no SYN-ACK reply (dropped, likely firewall), a RST from a middlebox versus the destination itself, or the exact TLS alert code that killed a handshake; it's the most powerful and most noisy tool, so bring a specific hypothesis and a tight filter before reaching for it. **`curl -v`** is your fastest end-to-end sanity check, spanning all layers in one command — it shows the resolved IP, TCP connect time, TLS handshake time, and the full HTTP exchange; use `--resolve` to pin a hostname to a specific IP and bypass DNS when isolating a specific backend, or hit a backend directly to bypass a load balancer entirely. **`openssl s_client`** opens a raw TLS connection and prints the certificate chain and handshake result independent of any browser's trust-store quirks — check the `Verify return code` line (0 = validated) and the `notAfter` date.

The core method is **hypothesis-driven bisection**, walked bottom-up because lower-layer failures mask upper-layer symptoms: before running any command, state the specific belief it will test ("I believe this is DNS because the symptom is connection-refused, which fits a stale-cache client hitting the wrong IP"), run exactly that command, and let the result confirm or kill the hypothesis before moving to the next layer. This prevents aimless poking. The reported symptom itself is a data point — "down for some users" (not everyone) immediately narrows the hypothesis space to something partial: geography/routing-dependent, DNS split-brain or partial propagation, a load balancer sending a subset of traffic to one bad backend, a client-side quirk (specific OS/browser/TLS version being rejected, a corporate proxy interfering), or TTL-related — some users resolved before a change, others after. Ask what the affected users have in common (ISP, region, browser, time window) before touching a terminal.

A worked triage sequence for "connection times out for users in one region": reproduce from multiple vantage points with `curl -v` (a US VM succeeding while an EU VM times out on the *same IP* already rules out DNS); confirm with `dig @8.8.8.8` from both regions that they resolve identically (kills the DNS hypothesis cleanly); run `traceroute -T -p 443` from the failing region and find where it dies (a hop within a known transit AS, correlated with a recent BGP change, is strong circumstantial evidence); confirm with `tcpdump` that SYNs are being sent and retransmitted with *no* SYN-ACK ever arriving (proves silent drop in the network, not a server-side firewall, which would typically RST instead). Only then write the root cause: a specific sentence naming the failure, the layer, the exact evidence, the fix, and how you'll confirm it worked — written down *before* touching anything, because applying an unverified fix that only addresses a symptom is the single most common production mistake, and it hides the real cause until it resurfaces.

Six recurring traps to avoid: assuming silent application logs mean "it must be the network" (a pre-application drop produces no app log at all — check with `tcpdump` at the server's own NIC to see if packets even arrive); concluding a traceroute hop is "broken" purely because it shows `* * *` (ICMP deprioritization, not necessarily a break); testing only from your own laptop and declaring victory (your cache, route, trust store, and outbound IP may all differ from affected users' — always reproduce from a vantage point matching theirs); fixing the first unrelated thing you notice mid-incident (log it for later, don't pollute the causal chain); using `ping` to test application reachability (ICMP is frequently filtered even when TCP 443 is wide open — use `nc -zv` or `curl` instead); and trusting a health-check dashboard as ground truth during an incident (it tests one specific code path from one specific vantage point — real traffic may diverge, so always reproduce from something resembling actual user traffic).

Debugging is cheaper when systems are *built* to be debuggable. Design principles worth carrying forward: give health checks real dependency coverage (a `/healthz` that actually queries the database catches a bad backend before users do, and its history tells you exactly when things turned bad); expose layer-specific debug endpoints (`/debug/dns`, `/debug/tls`) that turn a production mystery into a lookup; thread a **correlation/request ID** through every log line from the edge inward so one user's bug report reconstructs the full cross-service path; set DNS TTLs intentionally — low on anything you might need to fail over quickly, high on stable third-party records to reduce load and improve cache hit rates; and separate **blast radius** deliberately — terminate TLS in one place so TLS errors are never scattered across every service, and use dedicated DNS record sets for production vs. disaster-recovery so failover is a DNS change, not a deploy.

### Prove it

Take an opaque "the site is down for some users" report and run a structured layer-by-layer triage with `dig`, `traceroute`, and `tcpdump` — forming a hypothesis at each layer, gathering the one piece of evidence that confirms or kills it, and ending with a written root cause plus the change that fixes it.

---

## Glossary

**0-RTT / 1-RTT** — QUIC/TLS 1.3 connection-setup timings: a new connection costs one round trip; a resumed connection to a previously-seen server can send application data in the very first packet (0-RTT), safe only for idempotent (GET/HEAD) requests due to replay risk.

**4-tuple** — (source IP, source port, destination IP, destination port): uniquely identifies a TCP/UDP connection.

**A record** — DNS record mapping a hostname to an IPv4 address.

**AAAA record** — DNS record mapping a hostname to an IPv6 address.

**ACK (Acknowledgement)** — TCP flag/field indicating bytes received up to a given sequence number.

**ACL (Access Control List)** — Ordered permit/deny rules matched against traffic; first match wins.

**AEAD** — Cipher modes (AES-GCM, ChaCha20-Poly1305) providing encryption and integrity together; standard in TLS 1.3.

**ARP (Address Resolution Protocol)** — Resolves an IP address to a MAC address within a local network segment.

**Asymmetric encryption** — Public/private keypair cryptography, used in TLS only during the handshake due to computational cost.

**Authoritative name server** — Holds the definitive DNS records for a zone.

**Autonomous System (AS)** — A network under one organization's administrative control, identified by an ASN; BGP routes between ASes.

**Bandwidth** — Maximum data-transfer capacity of a link (bits/sec); a ceiling, not a guarantee.

**Bandwidth-Delay Product (BDP)** — Bandwidth × RTT; the data that must be in flight to fully utilize a link.

**BGP (Border Gateway Protocol)** — Exterior routing protocol exchanging reachability between autonomous systems.

**Broadcast address** — Address with all host bits set to 1; delivers to every host on a subnet.

**Bufferbloat** — Excessive router queuing causing high latency under load without packet loss (so congestion control never triggers).

**Cache hit / miss** — Whether a cache lookup found (hit) or didn't find (miss) a valid stored response.

**Cache invalidation** — Removing/marking a cached entry stale before its TTL expires.

**CDN (Content Delivery Network)** — Geographically distributed reverse-proxy cache network.

**Certificate / Certificate Authority (CA)** — A signed document binding a public key to an identity; issued and vouched for by a CA.

**Chain of trust** — The certificate sequence from a trusted root, through intermediates, to the leaf/server certificate.

**CIDR** — Notation specifying an address block as address + prefix length (`/24`).

**CNAME** — DNS record aliasing one hostname to another.

**Congestion control / window (cwnd)** — TCP's sender-driven mechanism limiting bytes in flight to avoid overwhelming the network; inferred from loss.

**Connection draining** — Letting in-flight requests finish before removing a backend from a load balancer's rotation.

**Connection tracking / stateful firewall** — Firewall behavior that permits return traffic for connections it saw initiated outbound.

**Default gateway / default route** — The router (always in-subnet) traffic goes to for off-subnet destinations; `0.0.0.0/0` matches any destination absent a more specific route.

**DHCP** — Assigns IP configuration automatically via a Discover/Offer/Request/Acknowledge exchange.

**dig** — CLI DNS query tool; `+trace` walks the hierarchy manually.

**DNS / DNS caching / TTL** — The hierarchical name-to-address lookup system; TTL is the permitted cache lifetime for an answer, not an enforcement guarantee.

**Encapsulation / decapsulation** — Wrapping a payload in a lower layer's header on send; stripping it on receive.

**Ephemeral port** — Temporary OS-assigned port for outbound client connections.

**Fast retransmit** — Immediate TCP retransmission triggered by three duplicate ACKs, without waiting for the timeout.

**FIN** — TCP flag signaling no more data to send; graceful close needs FIN from both sides.

**Flow control / receive window (rwnd)** — Receiver-driven mechanism advertising available buffer space to the sender.

**Forward proxy** — Sits in front of clients, acting on their behalf; destination sees the proxy's IP.

**Goodput** — Application-layer useful data rate, net of retransmits and protocol overhead.

**Head-of-line blocking** — A stalled item blocking independent items queued behind it; occurs at the connection level (HTTP/1.1), the TCP level (HTTP/2), or is eliminated (HTTP/3/QUIC).

**Health check** — A probe (active or passive) a load balancer uses to decide whether a backend can serve traffic.

**Hole punching / STUN / TURN / ICE** — NAT traversal techniques for direct peer-to-peer connections when neither peer controls port forwarding.

**HPACK / QPACK** — Header compression for HTTP/2 and HTTP/3 respectively.

**HTTP/1.1, HTTP/2, HTTP/3** — Successive HTTP wire formats: sequential-per-connection, multiplexed-over-TCP, multiplexed-over-QUIC/UDP.

**Jitter** — Variance in packet arrival timing; disruptive to real-time media.

**Keep-alive** — Persisting a TCP connection across multiple sequential HTTP/1.1 requests.

**L4 / L7 load balancer** — Transport-layer (IP/port only) vs. application-layer (HTTP-aware) load balancing.

**Latency / RTT** — Time for a packet to travel and be acknowledged; the dominant cost in request/response protocols.

**Loopback** — `127.0.0.0/8` (IPv4) / `::1` (IPv6); traffic never leaves the sending machine.

**MAC address** — Hardware identifier used for link-layer (same-segment) delivery; not routable across the internet.

**MTU / Path MTU Discovery / Fragmentation** — Largest frame payload a link supports; discovering it to avoid splitting packets.

**Multiplexing** — Carrying multiple independent logical streams over one physical/transport connection.

**NAT / PAT / NAPT / SNAT / DNAT** — Rewriting addresses (and typically ports) at a network boundary; SNAT rewrites source (outbound), DNAT rewrites destination (port forwarding, load balancing).

**Negative caching / NXDOMAIN** — Caching a "this name doesn't exist" answer, per the SOA MINIMUM field.

**Network address** — Address with all host bits zeroed; names a subnet, not assignable to a host.

**Network ACL (NACL) vs. Security Group** — Stateless subnet-level filter (both directions needed) vs. stateful instance-level filter (return traffic automatic).

**Octet** — One of the four 8-bit groups in an IPv4 address.

**OSI model** — Seven-layer theoretical reference framework; a vocabulary, not an implementation map.

**Origin server / origin shielding** — The canonical content source behind a CDN; a mid-tier cache preventing thundering-herd misses from reaching it.

**Port / socket** — 16-bit process identifier on a host; a socket is the (IP, port) binding through which an app sends/receives.

**Port forwarding** — Static NAT rule mapping a public (IP, port) to a private (IP, port) for inbound reachability.

**Private address range (RFC 1918)** — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`; never routed publicly.

**QUIC** — UDP-based transport underlying HTTP/3; per-stream independent delivery, integral TLS 1.3, connection migration via connection ID.

**Reverse proxy** — Sits in front of servers, invisible to clients; load balancers/CDNs/API gateways are reverse proxies.

**RST** — TCP flag abruptly terminating a connection (vs. graceful FIN teardown).

**Round-Trip Time (RTT)** — Time for a packet to reach a destination and its acknowledgement to return.

**Sequence number** — Byte-offset identifier in a TCP stream, used for reordering, gap detection, and dedup.

**SNI (Server Name Indication)** — TLS extension sending the target hostname in the clear during the handshake, enabling one IP to host multiple certificates.

**Split-horizon DNS** — Serving different answers to internal vs. external clients.

**Stateful vs. stateless firewall** — Tracks connection state and auto-permits return traffic vs. evaluates every packet independently.

**Sticky session (session affinity)** — Pinning a client to the same backend, typically via cookie.

**Subnet mask / prefix length** — Marks the network/host split in an address; CIDR's `/N` is the count of network bits.

**Symmetric encryption** — Same key for encryption and decryption; fast, used for TLS bulk data after the handshake.

**TCP** — Reliable, ordered, connection-oriented transport protocol with handshake, retransmission, flow and congestion control.

**TCP/IP model** — The practical four-layer stack: Application, Transport, Internet, Link.

**tcpdump / Wireshark** — Packet capture tools providing ground truth on wire traffic.

**Three-way handshake / four-way teardown** — TCP's SYN/SYN-ACK/ACK connection open; FIN/ACK/FIN/ACK connection close.

**TIME_WAIT** — Post-close TCP state absorbing delayed packets; can exhaust ephemeral ports without connection pooling.

**TLS** — Cryptographic protocol providing confidentiality, integrity, and authentication over a connection; successor to SSL.

**traceroute / tracert** — Maps the hop-by-hop path via incrementing TTLs and ICMP Time Exceeded replies.

**Trusted root / trust anchor** — A self-signed CA certificate pre-installed in a client's trust store.

**TXT record** — Arbitrary DNS text, used for SPF/DKIM/domain verification.

**UDP** — Connectionless, unreliable, low-overhead transport protocol; no handshake, ordering, or retransmission.

**`Vary` header** — Tells caches which request headers to fold into the cache key.

**Well-known port** — Ports 0–1023 reserved by convention (80=HTTP, 443=HTTPS, 22=SSH, 53=DNS).

**Zone / Resource Record (RR) / SOA** — A DNS-administered namespace segment; a single record entry; the per-zone metadata record (including negative-cache TTL).

---

*A closing note carried from the source material: specific protocol version numbers, timeout defaults, vendor limits, and benchmark figures change over time. Treat precise numbers in this lesson as illustrative and verify against current documentation before relying on them operationally.*
