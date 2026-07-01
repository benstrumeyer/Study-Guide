# Latency vs. Bandwidth — Reasoning About Network Performance
> **Two independent axes**: bandwidth is how wide the pipe is; latency is how long the trip takes — and conflating them is the most expensive mistake in network performance work.

**Tier:** Expert  ·  **Lesson handle:** For a given workload, estimate whether it is latency-bound or bandwidth-bound, count the round trips a cold request pays (DNS + TCP + TLS + first byte), and propose the highest-leverage fix (reuse, fewer RTTs, move closer, raise window) with a reason — explicitly avoiding the "just add bandwidth" reflex.

---

## Intuition

Picture two ways to ship boxes from a warehouse to a store.

**Option A:** A wide freight truck that holds 500 boxes but has to drive 6 hours each way. It can carry a lot per trip, but you wait 6 hours before the first box arrives.

**Option B:** A narrow courier van that holds 5 boxes but makes the same drive in 20 minutes. Tiny capacity, but the first box is at the door fast.

Bandwidth is the width of the truck. Latency is the length of the drive. They are completely independent. A slow, narrow connection is bad on both axes. A fast, wide connection is good on both. But — and this is the key — most web workloads are not trucks. They are couriers. You send a small request, wait for a small response, then send the next. The first box arriving fast matters enormously. The width of the truck is almost irrelevant.

This is the core insight: **request/response protocols are latency-bound, not bandwidth-bound.** Buying more bandwidth for a chatty API won't help if latency is the problem. Buying less latency (moving servers closer, reusing connections, cutting round trips) is almost always the higher-leverage investment.

The rest of this lesson is about making that claim precise so you can apply it to any workload you encounter.

---

## What's Actually Happening

### Bandwidth vs. Latency: The Formal Distinction

**Bandwidth** (sometimes called throughput) is the maximum rate at which data can be transferred across a link, measured in bits per second — megabits, gigabits, etc. It describes *capacity*. A 1 Gbps link can, under ideal conditions, push 1 billion bits per second.

**Latency** is the time it takes for a single bit (or packet) to travel from source to destination. It is usually measured as **round-trip time (RTT)** — the time for a packet to reach the other end and for the acknowledgement to come back — because most protocols work in request/response pairs and RTT is what you actually experience.

These two quantities are independent. A fiber link from New York to London has enormous bandwidth but high latency (the speed of light across ~6,000 km of cable imposes roughly 70–80 ms RTT no matter how wide the pipe is). A local Wi-Fi link has low latency but may have limited bandwidth if the channel is congested.

### Why Round Trips Are What Hurt

Every time a protocol needs to confirm something before it can proceed, you pay an RTT. Consider what happens when a browser opens a fresh HTTPS connection to a server it has never contacted:

1. **DNS resolution:** The browser asks its local resolver for the IP address. The resolver may recurse through the hierarchy. This can be 1–3 RTTs before a single byte of HTTP traffic flows. (Covered in L04.)
2. **TCP handshake:** SYN → SYN-ACK → ACK. One RTT before any application data can be sent. (Covered in L03.)
3. **TLS handshake:** At least one additional RTT for the cryptographic exchange before the HTTP request can be sent. Modern TLS (1.3) can reduce this, but a cold TLS connection still costs at least one RTT over and above the TCP handshake. (Covered in L05.)
4. **HTTP request/response:** The browser sends the request; the server processes and responds. This is the "time to first byte" (TTFB). One more RTT (at minimum) for the first chunk of content.

On a 100 ms RTT link (not unusual for cross-continental traffic), a cold page load has already spent **3–4 RTTs = 300–400 ms** before a single byte of the HTML body has arrived. If the HTML references 20 additional resources and each needs its own DNS + TCP + TLS cycle, you could be looking at seconds of overhead that have nothing to do with how much bandwidth is available.

Double the bandwidth and none of that changes. The RTT overhead is the same because it is a function of physical distance and the number of protocol handshakes, not pipe width.

### The Bandwidth-Delay Product

There is one place where bandwidth and latency interact in a precise, important way: **how much data can be "in flight" on a link at once.**

The **bandwidth-delay product (BDP)** is:

```
BDP = bandwidth × RTT
```

For example: a 1 Gbps link with 100 ms RTT has a BDP of:

```
1,000,000,000 bits/sec × 0.1 sec = 100,000,000 bits = ~12.5 MB
```

That means 12.5 MB of data can be in transit (sent but not yet acknowledged) at any given moment for this link to be fully utilized. If the TCP send window — the amount of unacknowledged data the sender is allowed to have outstanding — is smaller than 12.5 MB, the sender will hit the window limit before the ACKs arrive and will stall, leaving bandwidth unused.

This is why a **"fat, long" link** — high bandwidth, high latency — is hard to fill. You need a large TCP window. The default TCP window sizes on most operating systems are tuned for LAN conditions and can severely underutilize long high-bandwidth paths. Modern kernels have auto-tuning, but it is worth knowing this is a knob, not a constant.

The practical consequence: if you are bulk-transferring large files across a high-latency link and throughput is disappointing, the problem may be window size (a latency-times-bandwidth interaction), not raw bandwidth. More on diagnosing this in the workflow section.

### How Handshakes Compound

Let's make the cold-request cost concrete. Assume RTT = 50 ms (a reasonable number for a server in the same continent but not the same city):

| Step                     | RTTs | Time added |
|--------------------------|------|------------|
| DNS resolution (cached)  | 0    | ~0 ms      |
| DNS resolution (cold)    | 1–3  | 50–150 ms  |
| TCP handshake            | 1    | 50 ms      |
| TLS 1.3 handshake        | 1    | 50 ms      |
| HTTP request/first byte  | 1    | 50 ms      |
| **Total (DNS cached)**   | **3**| **150 ms** |
| **Total (DNS cold)**     | **4–6**| **200–300 ms** |

Now compare to a warm connection with DNS cached, TCP and TLS already established, and HTTP/2 or HTTP/3 multiplexing:

| Step                     | RTTs | Time added |
|--------------------------|------|------------|
| HTTP request/first byte  | 1    | 50 ms      |
| **Total**                | **1**| **50 ms**  |

That is a 3–6x reduction in overhead for a small response — purely by reusing connections and keeping DNS hot. No additional bandwidth was purchased.

### Jitter: When Latency Is Unpredictable

**Jitter** is variation in latency. If packets arrive at 50 ms, 52 ms, 48 ms, 51 ms — that is low jitter, and the network is behaving predictably. If packets arrive at 50 ms, 120 ms, 30 ms, 200 ms — that is high jitter, and it is extremely disruptive for anything that expects a steady stream: video calls, audio, real-time games, anything using UDP-based media transport.

Jitter hurts because receive buffers (playout buffers) must be sized to absorb the worst-case delay variation. A video player with 200 ms of jitter must buffer roughly 200 ms of extra content before it starts playing, or it will stutter. That buffering adds perceived latency to the user.

Common sources of jitter: Wi-Fi channel contention, congested router queues, and variable processing time on overloaded hosts.

### Packet Loss and Congestion Control: The Throughput Killer

TCP's congestion control algorithm infers network congestion by watching for packet loss (or, with more modern algorithms, by watching for increasing RTT). When loss is detected, it backs off — it cuts the send window. On a lossy network, TCP can get caught in a cycle of filling the window, detecting loss, cutting back, slowly growing again, detecting loss again. Effective throughput collapses.

The relationship is well-characterized. As a rough mental model: effective TCP throughput scales inversely with the square root of the packet loss rate. Double the loss rate and throughput drops by roughly 30%. At 1% packet loss, a high-bandwidth link may achieve only a fraction of its rated speed. At 5% loss, throughput can crater to a tiny fraction of capacity.

This is why a 1 Gbps link with 2% random packet loss can deliver dramatically less real throughput than a 100 Mbps link with 0% loss. Bandwidth does not matter if packets keep getting dropped and retransmitted.

**HTTP/3 and QUIC** were designed specifically to address this: they run over UDP instead of TCP, so one lost packet does not stall all multiplexed streams (head-of-line blocking at the transport layer). But congestion control still exists in QUIC — the algorithm just does not impose the same cross-stream stall that TCP does. (Covered in L06.)

### Latency-Bound vs. Bandwidth-Bound Workloads

Here is the practical classification that drives the lesson handle:

**Latency-bound workloads** are characterized by many small exchanges where each one must complete before the next can begin. The bottleneck is the number of RTTs, not the volume of data.

Examples:
- API calls returning small JSON payloads
- Database queries returning a handful of rows
- Web page loads fetching many small assets (JS, CSS, images) sequentially
- Anything where the client is idle for most of the time, waiting for responses

**Bandwidth-bound workloads** are characterized by continuous large transfers where you are actively pushing data as fast as possible.

Examples:
- Uploading a multi-gigabyte video file
- Bulk database export/import over a network link
- CDN serving large media files to many users simultaneously
- Backup jobs transferring terabytes overnight

The test: **If you doubled the bandwidth and the job would complete in half the time, it is bandwidth-bound. If you doubled the bandwidth and the job would complete in almost the same time, it is latency-bound.**

Most interactive web applications are solidly in the latency-bound category. This is why the highest-leverage optimizations for web performance are almost universally about reducing RTTs (connection reuse, HTTP/2 multiplexing, server push, CDN edge proximity, prefetching) rather than upgrading link speed.

### The Highest-Leverage Fixes, in Order

When you have diagnosed a latency problem, interventions roughly rank as follows (highest leverage first):

1. **Eliminate round trips entirely.** Can a response be cached so no network request is needed at all? Can prefetching answer the question before it is asked? This is infinitely better than making the round trip faster.

2. **Reuse connections.** Keep TCP connections alive across requests (HTTP keep-alive, connection pooling). Amortize the DNS + TCP + TLS overhead over many requests instead of paying it fresh each time.

3. **Reduce round trip count per request.** HTTP/2 and HTTP/3 multiplex multiple requests over a single connection. TLS 1.3 eliminates one handshake RTT. 0-RTT resumption can eliminate the TLS overhead on reconnection entirely (with caveats — it is not safe for non-idempotent requests).

4. **Move closer.** Deploy to a region near the user. Use a CDN that terminates TCP and TLS at an edge node physically close to the user, even if the origin is far away. The physical RTT shrinks because the TCP/TLS handshakes happen over a short hop to the nearest edge PoP, not across an ocean.

5. **Increase window sizes for bulk transfers.** If the workload really is bandwidth-bound over a high-latency link, ensure the TCP receive window is large enough to fill the bandwidth-delay product. Modern OS kernels handle this with auto-tuning, but verify it has not been misconfigured.

6. **Buy more bandwidth.** This is the last resort, and only appropriate if the workload is genuinely bandwidth-bound and the link is the bottleneck.

---

## The Workflow (Copy This)

Use this procedure when a service or page feels slow and you want to diagnose whether the bottleneck is latency or bandwidth.

**Step 1: Measure raw RTT to the server.**

```bash
ping -c 10 example.com
```

Look at the average and the standard deviation. High standard deviation = jitter. The average RTT tells you the physics budget for every round trip.

**Step 2: Count the round trips for a cold request.**

Answer these questions:
- Is DNS hot (TTL not expired) or cold? Add 1–3 RTTs if cold.
- Is a TCP connection already open? Add 1 RTT if not.
- Is TLS already established? Add 1 RTT (TLS 1.3) or more (TLS 1.2) if not.
- How many sequential HTTP request/response cycles does the critical path require? Add 1 RTT each.

Multiply RTT count by the measured RTT. This is your **theoretical minimum latency** for that request under current conditions.

**Step 3: Measure actual time to first byte (TTFB).**

```bash
curl -o /dev/null -s -w \
  "dns: %{time_namelookup}s\ntcp: %{time_connect}s\ntls: %{time_appconnect}s\nttfb: %{time_starttransfer}s\ntotal: %{time_total}s\n" \
  https://example.com/api/thing
```

This breaks down where time is actually spent. Compare each phase to your RTT estimate:
- `time_namelookup` close to zero = DNS is cached; nonzero = DNS overhead is real.
- `time_connect - time_namelookup` = TCP handshake time. Should be ~1 RTT.
- `time_appconnect - time_connect` = TLS handshake time. Should be ~1–2 RTTs.
- `time_starttransfer - time_appconnect` = Server processing + first byte. Anything much larger than 1 RTT points to server-side latency.

**Step 4: Determine if the workload is latency-bound or bandwidth-bound.**

Ask: how large is the response body?
- Under ~1 MB: almost certainly latency-bound. The transfer time for the body at any reasonable bandwidth is negligible compared to handshake overhead.
- Multi-MB or larger: do a rough calculation. At your available bandwidth (check with a speed test to the same region), how long should the transfer take? If measured transfer time is close to that theoretical time, you are bandwidth-bound. If it is much longer, and the connection was warm, consider packet loss.

**Step 5: Check for packet loss.**

```bash
ping -c 100 example.com
```

Look at the packet loss percentage in the summary. Even 0.5% sustained loss can meaningfully degrade TCP throughput on a long path. On a corporate or home network, also check for bufferbloat (see Terms section).

**Step 6: Check connection reuse.**

In the browser DevTools Network tab, look at the "Connection ID" column. Are sequential requests to the same origin sharing a connection? If every request shows a new connection, keep-alive is not working or the connection pool is misconfigured.

For server-to-server calls, check whether your HTTP client library is using a connection pool. Many libraries do not pool by default without explicit configuration.

**Step 7: Identify the highest-leverage fix.**

Use the ranked list from the prior section. For each fix you can apply, estimate the RTTs it eliminates, multiply by current RTT, and that is your expected improvement in milliseconds. This gives you a concrete argument to make to stakeholders instead of vague performance promises.

---

## Produce the Artifact

Fill in the following template for any request flow you are analyzing. This is the deliverable: a latency budget and a diagnosis with a proposed fix.

```
## Latency Budget: [Service Name] — [Endpoint or Flow]

### Measured RTT to server
  Region: [e.g., us-east-1 → eu-west-1]
  Measured RTT (avg): __ ms
  Jitter (std dev):   __ ms
  Packet loss:        __%

### Cold request RTT breakdown (theoretical)
  DNS resolution:     __ RTTs × __ ms = __ ms   [hot/cold]
  TCP handshake:      __ RTTs × __ ms = __ ms   [new/reused]
  TLS handshake:      __ RTTs × __ ms = __ ms   [new/resumed/0-RTT]
  HTTP request:       __ RTTs × __ ms = __ ms
  ─────────────────────────────────────────────
  Total theoretical:  __ ms

### Measured (curl breakdown)
  dns:   __ s
  tcp:   __ s
  tls:   __ s
  ttfb:  __ s
  total: __ s

### Response body size: __ KB / MB
### Bandwidth available (to this region): __ Mbps

### Verdict
  [ ] Latency-bound   [ ] Bandwidth-bound   [ ] Mixed

### Root cause
  [Describe the dominant bottleneck — e.g., "Cold TLS on every request because
   the connection pool is sized to 1 in the HTTP client config."]

### Proposed fix (highest leverage first)
  1. [Fix] — eliminates __ RTTs — expected saving: __ ms
  2. [Fix] — eliminates __ RTTs — expected saving: __ ms
  3. [Fix] — …

### Would adding bandwidth help?
  [ ] Yes, because ___   [ ] No, because the bottleneck is RTT count, not pipe width
```

**Example filled-in:**

```
## Latency Budget: Search API — GET /search?q=widgets

### Measured RTT to server
  Region: browser (NYC) → origin (us-west-2)
  Measured RTT (avg): 72 ms
  Jitter (std dev):   4 ms
  Packet loss:        0%

### Cold request RTT breakdown (theoretical)
  DNS resolution:     1 RTT × 72 ms = 72 ms    [cold, no cache]
  TCP handshake:      1 RTT × 72 ms = 72 ms    [new connection]
  TLS handshake:      1 RTT × 72 ms = 72 ms    [TLS 1.3, new]
  HTTP request:       1 RTT × 72 ms = 72 ms
  ─────────────────────────────────────────────
  Total theoretical:  288 ms

### Measured (curl breakdown)
  dns:   0.068 s
  tcp:   0.072 s
  tls:   0.072 s
  ttfb:  0.078 s
  total: 0.290 s

### Response body size: 4 KB

### Bandwidth available: 500 Mbps

### Verdict
  [x] Latency-bound

### Root cause
  Cold connection on every search request. The search bar fires a new HTTPS
  request on each keystroke. The HTTP client is not reusing connections and
  DNS TTL is set to 30 s so it also resolves frequently.

### Proposed fix (highest leverage first)
  1. Enable connection pooling in the HTTP client — eliminates TCP + TLS RTTs
     on subsequent requests — expected saving: 144 ms per request after first
  2. Raise DNS TTL to 300 s — eliminates DNS RTT on most requests — saving: 72 ms
  3. Deploy a CDN edge termination node in us-east — reduces base RTT from
     72 ms to ~8 ms — saving: ~64 ms × 4 RTTs = ~256 ms on cold requests

### Would adding bandwidth help?
  [x] No — 4 KB at 500 Mbps takes 0.064 ms to transfer.
      The bottleneck is 4 RTTs × 72 ms, not pipe width.
```

---

## Pitfalls

**Pitfall 1: Upgrading bandwidth when the bottleneck is RTT count.**

The reflex is real. A service is slow; the ticket says "request more bandwidth." Unless the service is bulk-transferring large files and the link is genuinely saturated, this almost never helps. Always measure TTFB and the cold-request RTT breakdown before making a bandwidth argument.

*Fix:* Run the curl timing breakdown. If TTFB is a large fraction of total time and the response body is small, bandwidth is not the lever.

---

**Pitfall 2: Ignoring the DNS round trip.**

DNS is often treated as instantaneous, but a cold resolution — especially one that recurses through multiple authoritative nameservers — can easily add 100–300 ms. Setting TTL too low (common when engineers are nervous about stale addresses during deployments) means every new client session pays this cost.

*Fix:* Check `time_namelookup` in your curl timing. If it is significant, raise your TTL to the highest value your deployment process can tolerate (typically 60–300 seconds during normal operation, reduced only during active cutover).

---

**Pitfall 3: Assuming TLS 1.3 means zero overhead.**

TLS 1.3 reduced the handshake from 2 RTTs to 1, and 0-RTT resumption can bring it to zero for resumed sessions. But 0-RTT has an important caveat: it is only safe for idempotent requests (GET, HEAD) because 0-RTT data can be replayed by an attacker. Enabling 0-RTT for POST or PUT requests is a security hole.

*Fix:* Use 0-RTT where safe; keep the 1-RTT path for state-modifying requests. Do not assume your TLS library enables 0-RTT by default or applies it correctly — check the documentation.

---

**Pitfall 4: Confusing bandwidth with goodput.**

**Goodput** is the rate at which useful application data is delivered, after subtracting retransmits, protocol overhead, and ACK traffic. On a lossy network or a highly chatty protocol, goodput can be a small fraction of raw bandwidth. An iPerf test to a server shows 900 Mbps available, but your application achieves 50 Mbps in production — because iPerf and your application have very different packet loss exposure or window-filling behavior.

*Fix:* Measure goodput at the application layer, not raw bandwidth at the network layer. The curl `--write-out "%{speed_download}"` field gives you application-layer download rate for a specific transfer.

---

**Pitfall 5: Treating all latency as server-side.**

When TTFB is high, engineers often assume the server is slow. But TTFB includes DNS + TCP + TLS + network transit time before the server even receives the request. If RTT is 80 ms and TLS adds another 80 ms, you will see 160 ms of TTFB even if the server responds instantaneously.

*Fix:* Subtract the known RTT overhead (TCP + TLS handshake time from the curl breakdown) from TTFB before attributing the remainder to server processing. Only the surplus is the server's problem.

---

**Pitfall 6: Forgetting that HTTP/2 multiplexing requires a single origin.**

HTTP/2 multiplexes many requests over one TCP connection — but only for requests to the same origin (scheme + host + port). If your page loads assets from ten different CDN domains, you get ten separate TCP + TLS handshakes, not one. Domain sharding (intentionally spreading resources across many subdomains to open parallel HTTP/1.1 connections) is actively harmful with HTTP/2, because it defeats multiplexing.

*Fix:* With HTTP/2, consolidate resources onto as few origins as possible. The opposite of the HTTP/1.1 era advice.

---

**Pitfall 7: Ignoring bufferbloat.**

**Bufferbloat** is a condition where routers and home gateways have enormous queues. When a link is congested, packets sit in these queues instead of being dropped. From TCP's perspective, nothing is wrong — no packets are lost, so congestion control does not back off. But latency balloons, sometimes to hundreds of milliseconds, as packets queue behind a burst of other traffic. Your ping looks fine under idle conditions but spikes under load.

*Fix:* Test RTT under load, not just idle. Tools like the `ping` command run simultaneously with a bandwidth-saturating transfer will reveal bufferbloat. In controlled environments, ensure routers use active queue management (AQM) like CAKE or FQ-CoDel.

---

## Terms Used

**Latency:** The time for a packet to travel from source to destination. Commonly measured as round-trip time (RTT).

**Bandwidth:** The maximum rate of data transfer across a network link, measured in bits per second.

**RTT (Round-Trip Time):** The time for a packet to travel to a destination and for the acknowledgement to return to the sender. The fundamental unit of cost for request/response protocols.

**Bandwidth-Delay Product (BDP):** Bandwidth × RTT. The amount of data that can be "in flight" on a link at once. A sender whose TCP window is smaller than the BDP cannot fully utilize the link.

**TTFB (Time to First Byte):** The elapsed time from when the client sends a request to when it receives the first byte of the response. Includes all handshake time and server processing time.

**Goodput:** The application-layer data delivery rate, as opposed to raw link bandwidth. Accounts for retransmits, ACKs, and protocol overhead.

**Jitter:** Variation in packet arrival times. High jitter disrupts streaming and real-time applications even when average latency is acceptable.

**Congestion control:** TCP's algorithm for estimating available network capacity and adjusting the send rate to avoid overwhelming the network. Loss-based algorithms interpret packet loss as a congestion signal and reduce the send window.

**TCP window / send window:** The maximum number of bytes that can be in transit (sent but not yet acknowledged) at any given time. Bounded by both the sender's configuration and the receiver's advertised window.

**0-RTT resumption:** A TLS feature allowing a client with a pre-shared session ticket to send application data in the first message, eliminating the TLS handshake RTT on reconnection. Safe only for idempotent requests.

**Bufferbloat:** Excessive queuing delay caused by oversized buffers in network equipment, leading to high latency under load even without packet loss.

**Head-of-line blocking:** A condition where a stalled packet or stream prevents progress on other packets or streams behind it in the same queue or connection. TCP exhibits head-of-line blocking across all multiplexed HTTP/2 streams; QUIC/HTTP/3 addresses this at the transport layer.

**Connection pooling:** Keeping a set of open TCP (and TLS) connections available for reuse, so that subsequent requests pay only the HTTP request RTT rather than DNS + TCP + TLS setup costs.

**CDN edge / PoP (Point of Presence):** A geographically distributed server node operated by a content delivery network. By terminating TCP and TLS connections at the nearest PoP, the client pays handshake RTTs over a short hop, even if the origin server is far away.

---

## Going Deeper

**What to study next:**

- **TCP congestion control algorithms in depth:** CUBIC (the default in Linux), BBR (Google's bandwidth-delay-product probing algorithm), and RENO differ significantly in behavior on high-RTT and lossy links. BBR, in particular, measures RTT and bandwidth independently and does not rely on loss as a congestion signal — a significant departure from the loss-based model described in this lesson. Understanding BBR helps explain why some services can achieve much higher goodput over satellite or long-haul links.

- **HTTP/3 and QUIC internals:** The lesson touched on HOL blocking at the transport layer. QUIC's stream multiplexing, 0-RTT behavior, and connection migration (changing IP without breaking the connection, relevant for mobile) are worth studying in their own right. (L06 introduced this; the QUIC RFC and Cloudflare's engineering blog are good sources.)

- **Real User Monitoring (RUM) and the Core Web Vitals model:** Browser-side metrics like Largest Contentful Paint (LCP), First Input Delay (FID/INP), and Cumulative Layout Shift (CLS) operationalize latency impact on user experience. LCP in particular is often directly explained by TTFB and connection setup overhead. Mapping what you learned here onto these metrics bridges network fundamentals to product engineering.

- **iPerf3 and network benchmarking:** iPerf3 is the standard tool for measuring raw TCP and UDP throughput between two hosts, with control over window size, parallel streams, and test duration. Comparing iPerf throughput against application-layer goodput will often reveal exactly how much is being lost to retransmits and protocol overhead.

**Bridge to L10 — End-to-End Debugging:**

This lesson gave you the mental model and the measurement vocabulary. L10 fuses the entire ladder — DNS, TCP, TLS, HTTP, NAT, load balancers, and now latency analysis — into a repeatable debugging discipline backed by `dig`, `traceroute`, `tcpdump`, and `curl`. Where this lesson teaches you to estimate and reason, L10 teaches you to prove: to localize a failure to a specific layer, produce evidence, and close the loop. The latency budget template you filled in here becomes one of several structured artifacts in that end-to-end toolkit.
