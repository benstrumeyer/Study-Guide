# TCP, TLS & QUIC: Tools
> The staff engineer's instrument panel for the transport stack — what each tool sees, how to read it, and what it can never tell you.

You cannot debug a protocol you cannot see. The whole difficulty of this domain is that the interesting events happen on the wire, in kernel buffers, and inside encrypted handshakes — all places your application code has no window into. A `curl: (35) SSL error` or a request that hangs for exactly 21 seconds is your application reporting a *symptom* three layers above where the *cause* lives. The tools below are how you drop down to the layer where the truth is.

The staff move is not knowing the flags. It is knowing which instrument answers which question, reaching for it in the right order, and — most of all — knowing what each instrument is blind to, so you don't spend an hour interrogating a tool that structurally cannot see your bug.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **`ping` / `mtr`** | What is the RTT floor, and where does the path lose packets? | First — establish the physical latency wall (rung 5) before blaming software. |
| **`dig`** | Is name resolution correct and fast, or is DNS the hidden first round trip? | Before touching transport, when "the site is slow/down" but you haven't proven where. |
| **`ss` (socket statistics)** | What does the *kernel* think about this live connection — cwnd, RTT estimate, retransmits, state? | When a connection exists but behaves wrong: stalls, slow ramp, stuck in a weird state. |
| **`tcpdump` / `tshark`** | What actually crossed the wire, packet by packet? | When you need ground truth about handshakes, retransmits, resets, or timing. |
| **Wireshark** | Same capture, but with expert analysis, flow graphs, and stream reassembly. | When the pcap is too big or too subtle to read as text — retransmit storms, HOL blocking, TLS alerts. |
| **`openssl s_client`** | What does the TLS handshake and certificate chain actually look like from a raw client? | Any cert, SNI, ALPN, protocol-version, or handshake-failure question (rungs 6-7). |
| **`curl -v` + `-w`** | What does one full request cost, phase by phase, and where does it break? | The universal first probe for "is it TCP, TLS, or HTTP?" — it timestamps each phase. |
| **`nstat` / `netstat -s`** | Are systemic problems accumulating — listen-queue drops, retransmit rate, port exhaustion? | When the issue is aggregate ("2% of requests are slow"), not one connection. |
| **`SSLKEYLOGFILE` + Wireshark** | What is *inside* the encrypted stream (TLS or QUIC)? | When you must see decrypted HTTP/2 or HTTP/3 frames, not just ciphertext. |
| **qlog + qvis** | What did the QUIC stack decide — streams, congestion, loss recovery — moment by moment? | QUIC/HTTP/3 (rung 9): tcpdump can't see inside QUIC, so this is your packet trace. |
| **`tc` netem** | Does the bug reproduce under loss, delay, or reordering? | To *manufacture* the lossy-link conditions where HOL blocking and congestion bugs live. |
| **`h2load` / `iperf3`** | How does the stack behave under real concurrency or sustained throughput? | Load-shaped questions: multiplexing limits, throughput ceilings, bufferbloat. |

## Core tools, deeply

### `ss` — the kernel's private opinion of your connection

`ss -tin` is the single most underused instrument in this domain. A packet capture shows you what left the machine; `ss` shows you what the kernel's TCP state machine currently *believes*. For a live socket it will print the connection state, the smoothed RTT estimate the kernel is using for its timers, the current congestion window, the slow-start threshold, the receive window, and cumulative retransmit counts — the exact internal variables from rungs 3 and 4, live.

**How a staff engineer actually uses it:** not to confirm a connection exists (any tool does that), but to catch a connection that is *technically working and quietly terrible*. A cwnd that never grows past a handful of segments across a fat pipe means you're capped by the window, not the bandwidth. A retransmit counter ticking up on one connection tells you loss is real, not imagined. An RTT estimate wildly higher than your `ping` baseline means the kernel has been poisoned by bufferbloat and its timers are now sluggish. You read the numbers against the mental model, not in isolation.

**One power move:** run `ss` in a tight loop against a single slow connection (`watch` it, or script a poll every fraction of a second) and watch cwnd evolve in real time. You will literally see slow start ramp, a loss event halve the window, and congestion avoidance crawl it back — the rung-4 diagram happening live. That turns "the transfer is slow" into "the transfer is slow *because the window collapses every few seconds*," which is a completely different bug.

**Blind spot:** `ss` only knows what the *local* kernel knows. It cannot see the peer's receive window logic, it cannot see loss that happened before this kernel noticed, and it tells you nothing about TLS or HTTP — it stops at the transport layer. It also shows you now, not history; a connection that already recovered looks healthy.

### `tcpdump` / `tshark` — ground truth on the wire

When the kernel's opinion and the application's opinion disagree, the packet capture is the tiebreaker, because bytes on the wire cannot lie. `tcpdump -i <iface> -n 'tcp port 443' -w capture.pcap` records everything; the `-n` keeps it from stalling on reverse-DNS, and writing to a file (rather than printing) lets you open the same evidence in Wireshark later. The staff engineer captures to disk first and analyzes second — you get exactly one chance to catch an intermittent bug, and you don't want to be squinting at a scrolling terminal when it happens.

**How a staff engineer actually uses it:** with a *tight capture filter* decided in advance. A firehose capture of a busy host is unreadable and can drop packets under load, corrupting the very evidence you need. You narrow by host and port at capture time, then widen your *display* filter afterward. You also capture at the right vantage point — a capture on the client and a simultaneous one on the server, compared, instantly localizes "who dropped the packet" (see the bisection section in [the debugging playbook](./debug.md)).

**One power move:** filter for the pathologies directly instead of reading linearly. In Wireshark, `tcp.analysis.retransmission` surfaces every retransmit, `tcp.analysis.duplicate_ack` surfaces the fast-retransmit trigger from rung 3, and `tcp.flags.reset == 1` finds every RST — the connection killed mid-flight. Three filters turn a 200,000-packet capture into the ten packets that matter.

**Blind spot:** it sees ciphertext. Past the TLS handshake, `tcpdump` shows you encrypted payload — you can time the bytes and see the TCP behavior underneath, but you cannot read the HTTP. And it is blind to QUIC's internals entirely: QUIC encrypts almost everything including its acknowledgements, so a QUIC capture without keys is a wall of opaque UDP datagrams.

### `openssl s_client` — a raw client for the TLS layer

Curl and browsers do too much for you. `openssl s_client -connect host:443 -servername host` gives you a naked TLS client that prints the negotiated version, the cipher suite, the full certificate chain the server actually sent, and then hands you a raw connection. It is the definitive answer to every question in rungs 6 and 7: *which* protocol version got negotiated, *what* chain the server presents (not what it should present — what it does), whether SNI changes which certificate comes back, and whether the handshake fails and precisely where.

**How a staff engineer actually uses it:** to isolate TLS from everything above it. When a browser throws a certificate error, the browser is combining its own trust store, its own hostname logic, and its own protocol policy into one red screen. `s_client` lets you ask the server directly, "what did you send?" and separate a genuinely broken chain from a client-side trust-store gap. Passing `-servername` explicitly is the tell of someone who has been burned: forget it and the server may hand back a *default* certificate, sending you chasing a mismatch that only exists because you didn't send SNI (rung 7).

**One power move:** diagnose the classic incomplete-chain bug. A server that sends only its leaf certificate — omitting the intermediate — works in browsers that happen to have cached the intermediate and fails everywhere else, the nastiest "works on my machine" in the whole domain. `s_client` prints the exact list of certificates the server transmitted; if the intermediate isn't in that list, you've found it in thirty seconds, no guessing.

**Blind spot:** it validates trust from *your* machine's trust store and *your* OpenSSL's protocol support. "It worked in `s_client`" does not mean it works from a mobile device with a different root store or an older client that lacks a needed algorithm. And it speaks TLS, not HTTP — a clean handshake tells you nothing about what the application does next.

### `curl -v` with `-w` timing — the universal first probe

`curl -v` narrates a request as it happens: DNS resolution, the TCP connect, the TLS handshake ("SSL connection using..."), the ALPN-negotiated protocol, the request headers out, the response headers in. In one command you watch a request traverse every layer of this guide, and the line where it stops is the layer that broke. That is why it is almost always the *first* thing to run: it partitions the problem before you commit to a heavier tool.

**How a staff engineer actually uses it:** with the write-out timing format to turn "slow" into a number attached to a phase. Curl exposes phase timestamps — the time to establish the TCP connection, the time until the TLS handshake completed (its "app connect"), the time until the first response byte, and the total. Subtracting these tells you *which round trips* cost the time. A large gap between connect and app-connect is TLS handshake cost (rungs 6, 8); a large gap between app-connect and first byte is server think-time or a slow-start-limited response body (rungs 4, 5). You've localized the latency to a layer without a single packet capture.

**One power move:** pin the path with `--resolve` to test one specific server behind a load balancer or CDN, bypassing DNS. When "one datacenter is slow" is the hypothesis, forcing curl to a specific IP while keeping the correct hostname (so SNI and Host stay right) lets you probe each backend in isolation — the difference between blaming "the CDN" and identifying the one unhealthy edge node.

**Blind spot:** curl is a well-behaved modern client. It will not reproduce the bug that only bites an old TLS stack, a browser's connection-pooling quirk, or an intermediary that mangles a specific header. A green curl against a service a browser can't load means the difference lives in client behavior curl doesn't replicate.

### `SSLKEYLOGFILE` + Wireshark — seeing inside the encryption

This is the master key, and it is the tool most engineers don't know exists. Set the `SSLKEYLOGFILE` environment variable before launching curl or a browser, and the client writes out the ephemeral session secrets it negotiates. Point Wireshark at that file and it decrypts the capture — you now read the HTTP/2 or HTTP/3 frames, the headers, the stream multiplexing, all of it, *without* weakening the connection or holding the server's private key (which forward secrecy makes useless for decryption anyway — see rung 6).

**How a staff engineer actually uses it:** to answer questions that live *above* TLS but manifest as transport weirdness — HTTP/2 stream prioritization, which requests share a connection, whether HOL blocking is happening at the TCP layer under an HTTP/2 session (rung 10's classic trap). Without the keys these are invisible; with them, the multiplexed streams light up in the flow graph.

**One power move:** this is the *only* practical way to see inside QUIC. Because QUIC encrypts its packet numbers and acks, a raw capture is opaque — but with the key log, Wireshark decrypts QUIC and HTTP/3 frames the same way it does TLS, turning rung 9's armored truck transparent for debugging.

**Blind spot:** it requires cooperation from the client — you must control the process and set the variable, so you cannot use it on traffic you can't instrument (you're not decrypting someone else's session). And it only decrypts captures for which you logged keys; a capture taken before you set it up stays sealed.

### qlog + qvis — the flight recorder for QUIC

Because packet capture can't see inside QUIC, the QUIC world built its own answer: **qlog**, a structured, standardized log of everything the QUIC stack decided — packets sent and received, stream events, congestion-control state, loss detection and recovery — emitted by the endpoint itself. Feed a qlog into the **qvis** visualizer and you get timeline diagrams of congestion window, RTT, and per-stream data flow. It is `ss` + `tcpdump` + Wireshark's analysis, reimagined for a protocol that hides from all three.

**How a staff engineer actually uses it:** as the primary QUIC debugging surface, not an afterthought. When an HTTP/3 connection underperforms, you don't reach for tcpdump — you enable qlog on the endpoint you control and read the congestion and stream timelines directly. It answers "is a single lost packet stalling one stream or all of them?" — the exact question that distinguishes QUIC's independent-streams win from TCP's HOL blocking (rungs 5, 9).

**One power move:** capture qlog on both endpoints of a migration event and watch a connection survive an IP change via its connection ID (rung 9) — the migration is invisible to every TCP tool because to TCP it would simply be a broken connection.

**Blind spot:** you only get qlog from a stack that emits it, and only for endpoints you control. Against a black-box server you're back to key-log-decrypted captures. And qlog is only as honest as the implementation writing it — it reports what the stack *thinks* it did.

### `tc` netem — manufacturing the failure

The hardest bugs in this domain only appear on bad networks, and your office network is annoyingly good. `tc` with the netem queuing discipline lets you inject delay, loss, reordering, and duplication into an interface on demand — turning your reliable LAN into a lossy cellular link or a high-latency satellite path at will. This is how you make rung 4's congestion control and rung 5's HOL blocking actually *happen* so you can watch them.

**How a staff engineer actually uses it:** to convert an unreproducible field report into a reproducible local test. "Users on mobile see stalls" is undebuggable until you add, say, meaningful delay plus a few percent loss to your own interface and watch the same stall appear on your desk. It is also the definitive way to *prove* an HTTP/2-vs-HTTP/3 hypothesis: run the same workload under injected loss over each protocol and measure which one degrades — the whole rung-10 judgment call, demonstrated instead of argued.

**One power move:** hold everything constant and toggle *only* loss to separate a latency problem from a loss problem. If added delay alone reproduces the bug, it's a round-trip/handshake issue (fix with fewer RTTs, resumption, or QUIC); if only added loss reproduces it, it's a congestion or HOL-blocking issue (a different fix entirely).

**Blind spot:** netem is a *model* of a bad network, not a real one. Real cellular links have correlated, bursty loss and variable latency that simple uniform loss doesn't capture, so a fix that works under netem can still underperform in the field. Use it to reproduce and to compare, not to certify.

## Choosing under pressure

The instinct under an incident is to grab the heaviest tool — a giant packet capture — and drown. Don't. Match the tool to the shape of the question.

- **"The site is slow"** — start with `curl -w` timing to a known endpoint. It partitions the latency across DNS, TCP, TLS, and first-byte in one shot, telling you which layer to investigate before you commit to anything heavier. If the DNS phase is the cost, drop to `dig`; if TLS is the cost, drop to `s_client`; if first-byte is the cost, the problem is above transport or it's slow start on a fat response.

- **"TLS/certificate error"** — go straight to `openssl s_client -servername`. Ask the server what it actually sends before you theorize about trust stores. Ninety percent of these are an incomplete chain, an expired leaf, a name mismatch, or a client that lacks a needed protocol version — all four visible in the `s_client` output immediately.

- **"Connection hangs or stalls mid-transfer"** — `ss -tin` on the live socket first (is cwnd collapsed, are retransmits climbing?), then a targeted `tcpdump` if the kernel's view isn't enough. The stall is almost always retransmission waiting on a lost packet (rung 3) or a window pinned shut — both of which `ss` shows before you capture a single packet.

- **"Slow only for some users / only on mobile"** — reproduce with `tc` netem locally, because you will never catch it by staring at healthy office traffic. Once it reproduces on your desk, `ss` and a capture (or qlog for HTTP/3) show you the mechanism.

- **"HTTP/2 or HTTP/3 behaving oddly"** — you need to see inside the encryption: `SSLKEYLOGFILE` + Wireshark for HTTP/2, qlog + qvis for HTTP/3. Transport-layer tools alone can't see the multiplexed streams where these bugs live.

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. By the time the page fires, the evidence you need has often already scrolled past. What you configure *before* you need it:

- **Baseline your normal.** Record the typical RTT to your key dependencies, the typical retransmit rate from `nstat`, and the typical curl phase-timings from a healthy path. A latency anomaly is only an anomaly against a known-good number; without a baseline you're guessing whether 40 ms is fine or terrible.

- **Turn on continuous transport telemetry.** Export the kernel's TCP counters — retransmits, listen-queue overflows, TIME_WAIT and port-exhaustion pressure — into your metrics system as standing dashboards, not one-off `nstat` runs. Retransmit-rate creep and listen drops are early warnings of trouble you can watch trend upward days before it pages anyone.

- **Emit qlog in staging (at least) for anything on QUIC/HTTP/3.** It is nearly free to leave on in non-production and it means that when HTTP/3 misbehaves you already have the flight recorder running instead of scrambling to enable it after the fact.

- **Pre-stage capture tooling on the boxes that matter.** Know your capture command, your interface names, and your capture filters *before* the incident. Rotate captures to a ring buffer on hosts where intermittent transport bugs bite, so the packets from the moment of failure are already on disk when you go looking.

- **Standardize the key-log workflow for reproductions.** Have the `SSLKEYLOGFILE` + Wireshark path documented and tested so that "let's see inside the encryption" is a two-minute move, not a research project mid-incident.

- **Keep a netem reproduction recipe on hand.** A saved script that turns your loopback or a test interface into "the bad mobile network" means you can reproduce field conditions the moment a report arrives, instead of building the harness from scratch under pressure.

The through-line: this domain punishes improvisation because its evidence is ephemeral and encrypted. The engineers who debug transport fast are the ones who wired up the instruments while the system was healthy.

## See also

- [Concepts](./concepts.md) — the ten-rung model these tools are instruments for.
- [Debugging at Staff Level](./debug.md) — the playbook that puts these tools in sequence.
- [DNS](../dns/_index.md) — the resolution round trip that precedes every connection here.
- [Web Performance](../web-performance/_index.md) — where transport latency becomes user-visible slowness.
- [PKI & Certificate Management](../pki-certificate-management/_index.md) — the trust infrastructure behind rung 7.
