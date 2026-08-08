# End-to-End — Owning the Whole Path from Keystroke to Pixel

> **The whole path is one system**: every prior rung is a station on a single chain, and a break anywhere on the chain looks the same from the outside — "it's slow."

**Tier:** Master  ·  **Lesson handle:** A full keystroke-to-pixel runbook for an opaque "slow for some users" report — station by station with instruments — ending in ranked root causes and one observability change.

---

## Intuition

Think about how a good doctor works when a patient walks in and says "I feel terrible." A bad doctor hears that complaint and immediately prescribes something — maybe an antibiotic, maybe rest, maybe fluids — because those things are usually fine to try. A good doctor does something different. They mentally walk a differential diagnosis: a structured list of candidate causes, ordered from most likely to most dangerous, with a single test for each. They do not reach for the prescription pad until they have eliminated every cheaper explanation. They do not run every test at once; they run the one test that will most efficiently split the remaining candidates into "ruled in" versus "ruled out." And they stop the moment they have positive confirmation — not when they run out of ideas, but when the evidence forces a conclusion.

That is exactly the discipline this lesson is about. A user files a ticket: "The site is slow for some of our users." That is the web equivalent of "I feel terrible." It is not a diagnosis. It is a symptom. Between that symptom and a root cause lies a chain with nine distinct stations: keystroke to DNS to TCP to TLS to the HTTP exchange (including caching) to the wire version to the rendering path to pixels on glass. Any one of those stations can be the source. Most debugging time is wasted by engineers who skip the differential and jump straight to the one station they happen to know best — usually the origin server — and spend an hour tuning it before discovering the problem was a stale DNS record in a resolver in Singapore.

The master skill, the thing that earns you rung ten, is not knowing every detail of every station. You have spent nine lessons doing that. The master skill is knowing how to walk the chain in order, forming a hypothesis at each station, choosing the single instrument that will confirm or kill that hypothesis, and never spending energy on station N+1 until you have genuinely cleared station N. It is also the design discipline that follows from this: a path you cannot inspect is a path that will ambush you. You instrument proactively, so the next failure debugs itself.

---

## What's actually happening

### The unified model

From the moment a user presses Enter in a browser address bar to the moment their eyes register a fully rendered page, the browser executes a pipeline with nine conceptually distinct stages. They do not happen in strict sequence — DNS may run in parallel with preconnect hints, HTTP/2 streams multiplex over a single connection, the parser fires before the full response arrives — but they form a logical dependency graph, and most bottlenecks are explainable by understanding which node in that graph is stalling.

**Stage 1 — Keystroke and URL parsing.** The browser parses the URL into scheme, host, optional port, path, query string, and fragment. It checks its own DNS cache first, then the OS resolver cache. If the name is not there, it makes a DNS query.

**Stage 2 — DNS resolution.** The stub resolver contacts the recursive resolver, which walks the hierarchy from root to TLD to authoritative server and returns an A or AAAA record. The TTL governs how long each layer caches the result. A low TTL means fresh data; it also means every user pays the full resolution latency on every request past cache expiry. A high TTL means low DNS latency; it also means a change in IP address — a failover, a migration — takes time to propagate globally.

**Stage 3 — TCP connection.** The browser opens a socket to the resolved IP. This costs one round-trip for the three-way handshake: SYN, SYN-ACK, ACK. Until that handshake completes, no data flows. The round-trip time to the server (or edge) is the floor under which nothing can get faster on this transport.

**Stage 4 — TLS handshake.** For HTTPS (which is all production traffic today), a TLS handshake adds at minimum one more round-trip, sometimes two depending on version and session state. The handshake establishes a shared symmetric key via asymmetric key exchange, validates the certificate chain against the browser's trust store, and confirms the server's identity via the leaf certificate's SAN matching the requested host.

**Stage 5 — HTTP exchange.** The browser sends an HTTP request. The server (or edge) reads it, executes any server-side logic, and sends back a response. The time between the last byte of the request leaving the client and the first byte of the response arriving is the time to first byte (TTFB). TTFB collapses many things: network propagation from client to server, server processing time, and any upstream dependencies the server waits on.

**Stage 6 — Caching.** Every layer between the browser and the origin is a potential cache: browser cache, service worker, CDN or reverse proxy edge, and sometimes a shared proxy. A cache hit at the edge means the origin never sees the request. A cache miss at the edge means a full round-trip to origin plus the origin's own processing time. The Cache-Control headers the origin sends govern what gets cached, for how long, and under what conditions it must be revalidated.

**Stage 7 — Wire version.** The version of HTTP negotiated over ALPN determines the multiplexing behavior of the connection. HTTP/1.1 with no pipelining means sub-resources are fetched serially per connection, with browsers opening multiple parallel connections to compensate. HTTP/2 multiplexes many streams over one TCP connection, eliminating connection-setup cost per resource — but a single packet loss stalls all streams because TCP's byte-stream abstraction requires in-order delivery. HTTP/3 over QUIC eliminates that second form of head-of-line blocking by moving multiplexing into the transport layer where streams can recover independently.

**Stage 8 — Parsing and sub-resource fetches.** Once the HTML response bytes arrive, the parser begins building the DOM. It encounters CSS links, which block rendering until the CSSOM is built. It encounters scripts, which by default block the parser until they execute. Each sub-resource triggers its own mini-pipeline: DNS (often warm), TCP (often reused), TLS (often resumed), HTTP exchange, response. The preload scanner can start fetching critical sub-resources before the main parser reaches them, but only if the resources are discoverable in the raw HTML bytes.

**Stage 9 — Layout, paint, composite.** With DOM and CSSOM ready, the browser builds the render tree, runs layout to assign geometry to every box, paints pixels into layers, and composites those layers on the GPU. Any style that triggers layout — width, height, position, font-size — is expensive to change after initial render. Styles that affect only compositing — opacity, transform — are cheap. Jank happens when main-thread work (JavaScript, layout, paint) blocks the compositor from hitting its frame deadline.

### Refusing "the site is slow" as a diagnosis

"Slow" collapses at least a dozen distinct problems into one word. Slow to first byte? Slow to visually meaningful content? Slow to interactive? Slow only on mobile? Slow only from Asia? Slow after a deploy? Each of those has a different station as the likely cause, and each has a different fix. The first thing you do with any performance report is convert it from "slow" into a specific metric, a specific population, and a specific time window. "P95 TTFB spiked from 180ms to 1.4s for users in Southeast Asia starting at 14:30 UTC" is a diagnosis-ready symptom. "It feels laggy sometimes" is not.

### The hypothesis-driven method

At each station you ask two questions. First: could the observed symptom plausibly originate at this station? If not, skip it. Second: what is the single measurement that would confirm or eliminate this station as the cause? Gather that measurement. Update your hypothesis. Move to the next station. You are bisecting the path — each test cuts the candidate space in half. You never change anything until you have a confirmed root cause, because changing two things simultaneously makes it impossible to know which one fixed it (or whether either did).

### Instruments mapped to stations

**dig** — DNS. This is your first instrument. Run `dig @8.8.8.8 example.com A` (using a known public resolver) to see what IP address the world is resolving to, what the TTL is, and whether CNAME chains are adding latency. Run it from multiple locations — a stale record in one resolver is invisible from another. The answer section and the TTL column are the evidence.

**curl -v** (or `curl --verbose`) — connection, TLS handshake, raw HTTP. curl speaks HTTP without a browser's caching, prefetching, or rendering. Running `curl -v https://example.com/path` shows you: whether TCP connected and how long it took (look at the "Connected to" line timestamp), the TLS handshake details (certificate subject, cipher suite negotiated, TLS version), the raw request headers sent, and the raw response headers received including status code and Cache-Control. Add `--http2` or `--http3` to test specific wire versions. Add `-o /dev/null -w "%{time_starttransfer}"` to measure TTFB precisely.

**A TLS inspector** (openssl s_client, or browser certificate viewer) — certificate problems. When a cert failure is suspected, `openssl s_client -connect example.com:443 -servername example.com` dumps the full certificate chain, tells you whether it verifies against the system trust store, and shows expiry dates. It catches problems that curl's `-v` output may abbreviate.

**Browser network panel and waterfall** — fetch timing, cache hits and misses, negotiated wire version. The network panel's waterfall shows every request the browser made, in timeline order. Each bar is divided into phases: DNS, TCP, TLS, waiting (TTFB), content download. A long DNS bar at the start of a waterfall is a different problem from a long waiting bar on the main document. The "Size" column distinguishes cache hits (shown as "(disk cache)" or "(memory cache)") from actual network fetches. The "Protocol" column shows whether HTTP/2 or HTTP/3 was negotiated. Request headers and response headers are visible per request.

**Browser performance panel** — rendering path. The performance panel records a timeline of browser main-thread work, compositor frames, and GPU activity. It shows you where layout, style recalculation, paint, and JavaScript execution are consuming time. A long purple "Layout" block after a JavaScript event is a reflow. A red triangle on a frame is a missed deadline — jank. The LCP candidate is annotated. This is the instrument you reach for when the network panel shows fast fetches but the page still feels slow to render.

### "Slow for some users" — the canonical hard case

This phrase should immediately trigger a geographic hypothesis. The web is not a point-to-point system; it is a geographically distributed one, and latency is ultimately limited by the speed of light. A user in Singapore connecting to an origin in Virginia experiences roughly 175ms of round-trip time just from physics. If your CDN has no edge node in Southeast Asia, every cache miss — or worse, every request if nothing is cached — pays that round trip. A user in Virginia with the same CDN sees 10ms. The "slow for some users" report is often, at its root, "we have users far from our infrastructure and our cache hit rate is too low to hide that."

Beyond geography, "some users" implicates several other variables. Different DNS resolvers may have cached different IPs — useful during a migration, dangerous if the old IP still has traffic. Different devices may have negotiated different wire versions, with older mobile browsers or corporate proxies that do not support HTTP/2. Different devices have different CPU and GPU capabilities, so a rendering path that is fast on a modern laptop may be slow on a mid-range phone where main-thread JavaScript is ten times slower. Different users hit different CDN edge nodes, which may have different cache states.

The bisection discipline handles all of this. You gather data for the affected population specifically — not global averages, which will drown the signal. You use real user monitoring (RUM) data segmented by region, device class, and connection type. You reproduce with curl or dig from a machine in the affected region, or use an online testing tool that places an agent there. You do not trust a single measurement from your laptop in a single location as a proxy for global behavior.

### Designing for observability

The most important thing this lesson teaches is not the debugging workflow itself — it is the attitude that makes the next debugging session faster than this one. An opaque path is a debugging trap. A well-instrumented path debugs itself. Here is what that means in practice for each station.

**DNS.** Set TTLs that match your operational cadence. If you do failovers monthly, a 300-second TTL is fine. If you do weekly blue-green deploys, a 60-second TTL before the deploy window is prudent. Know your authoritative server's response time. Publish records that let you verify which IP a resolver is returning.

**Edge and CDN.** Log cache hit/miss ratios and TTFB at the edge separately from TTFB at the origin. A high cache miss rate is visible immediately. Emit a `X-Cache` or `CF-Cache-Status` response header (most CDNs do this automatically) so any engineer with curl can see whether their request was served from cache. Set Cache-Control headers intentionally — every response should have one that reflects a conscious decision, not the CDN default.

**Origin.** Attach a request ID (also called a trace ID or correlation ID) to every inbound request at the edge, propagate it through every downstream service call, and log it everywhere. When a user reports a slow request, you want to be able to take the request ID from the browser's network panel and find the matching server-side trace that shows which database query or downstream API call was the bottleneck. Without a request ID, distributed tracing is impossible.

```json
{
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "request_id": "req_8f21c9",
  "spans": [
    { "name": "edge.cache_lookup", "duration_ms": 2, "result": "MISS" },
    { "name": "origin.db_query", "duration_ms": 340 },
    { "name": "origin.render", "duration_ms": 12 }
  ]
}
```

**Browser.** Use the Navigation Timing API (exposed automatically in many analytics platforms) to capture DNS, TCP, TLS, TTFB, and rendering metrics from real user browsers. Set up Core Web Vitals monitoring so you get LCP, CLS, and INP segmented by device and region. A synthetic test from a single location is a canary; real user monitoring is the population.

---

## The workflow (copy this)

This is an ordered runbook. Work each station in sequence. Do not skip forward. Mark each station as **Cleared** or **Flagged** before moving on. Stop at the first **Flagged** station, gather confirming evidence, form a root cause hypothesis, then rank it by likelihood before attempting a fix.

```
RUNBOOK: "Slow for some users" — keystroke to pixel bisection
======================================================================

[ ] 0. DEFINE THE SYMPTOM
    - What metric is slow? (TTFB? LCP? Time to interactive?)
    - Which population is affected? (Region? Device? ISP? Auth state?)
    - Since when? (Matches a deploy? A config change? A traffic spike?)
    - Baseline: what is the expected value vs. observed value?

---

STATION 1: DNS
Instrument: dig

[ ] Run: dig @8.8.8.8 <hostname> A
    Evidence: what IP is returned? What is the TTL?

[ ] Run from a second resolver / second geography.
    Evidence: is the same IP returned? Is there a long CNAME chain?

[ ] Check: is the TTL unexpectedly low (causing repeated resolution
    latency) or unexpectedly high (causing stale-record problems after
    a recent IP change)?

[ ] Status: CLEARED if DNS resolves consistently and TTL is appropriate.
            FLAG if IP differs by region, TTL is misconfigured, or
            resolution latency is anomalously high.

---

STATION 2: TCP + TLS connection
Instrument: curl -v

[ ] Run: curl -v -o /dev/null -w "\nTTFB: %{time_starttransfer}s\n" \
         https://<host>/<path>

    Evidence: did TCP connect? How long did TLS take?
    Look for: "SSL connection using TLS 1.3 / TLS 1.2"
    Look for: time_starttransfer value

[ ] Is the server address in the curl output the CDN edge or the origin?
    (Check the resolved IP against known CDN ranges or the Cloudflare/
    Fastly/Akamai documentation for your CDN.)

[ ] Is TTFB from curl (no browser overhead) fast? If yes, the problem
    is not TCP/TLS or origin processing. If slow, narrow further.

[ ] Status: CLEARED if TCP connects promptly, TLS handshake succeeds,
            and TTFB from curl is in the expected range.
            FLAG if connection refused, TLS fails, or TTFB is slow here.

---

STATION 3: TLS certificate
Instrument: curl -v (look at cert block), or openssl s_client

[ ] Check: does the certificate SAN match the requested hostname?
[ ] Check: is the certificate chain complete (leaf + intermediates)?
[ ] Check: is the certificate within its validity window?
[ ] Check: is the root CA in the browser's trust store?
    (curl uses the system trust store; browser uses its own)

[ ] Status: CLEARED if cert is valid, chain is complete, hostname matches.
            FLAG if any cert warning or error appears.

---

STATION 4: HTTP exchange + caching
Instrument: curl -v response headers; browser network panel

[ ] What status code does the response carry?
[ ] What Cache-Control header does the response carry?
    (no-store? max-age? public/private? immutable?)

[ ] Is there an X-Cache, CF-Cache-Status, or equivalent CDN header?
    HIT = served from edge cache. MISS/EXPIRED = fetched from origin.

[ ] In the browser network panel:
    - Is the main document cached? (memory cache / disk cache?)
    - Is it validated on each load? (conditional request sent? 304 back?)
    - Are sub-resources (CSS, JS, images, fonts) cache-busted with
      content hashes? Are they hitting cache?

[ ] Status: CLEARED if caching behavior matches intent — long-lived assets
            are actually long-lived, dynamic content is not over-cached.
            FLAG if cache miss rate is unexpectedly high, or assets lack
            proper Cache-Control.

---

STATION 5: Wire version
Instrument: curl --http2 / --http3; browser network panel Protocol column

[ ] What protocol is the browser negotiating? (h2? h3? http/1.1?)

[ ] Is HTTP/2 or HTTP/3 available and being used?
    If HTTP/1.1 only: are multiple parallel connections being opened?
    Is there request queuing visible in the waterfall?

[ ] If HTTP/2 is in use: is there evidence of TCP head-of-line blocking?
    (Many streams stalling together during packet loss — hard to confirm
    without packet capture, but visible as "waves" of parallel requests
    all stalling at the same time in the waterfall.)

[ ] Status: CLEARED if a multiplexed protocol is in use and sub-resources
            are loading in parallel without visible queuing.
            FLAG if HTTP/1.1 only, heavy request queuing, or version
            negotiation is falling back unexpectedly.

---

STATION 6: Origin TTFB (server processing)
Instrument: curl TTFB from a machine close to origin; server-side traces

[ ] If curl from a machine co-located with or near the origin shows
    high TTFB: the problem is server-side (slow query, slow API call,
    slow computation).

[ ] Is there a request ID in the response headers? If so, pull the
    server-side trace and identify the slow span.

[ ] Does TTFB scale with load? (Spike in concurrent users?)

[ ] Status: CLEARED if origin TTFB is fast when measured close to origin.
            FLAG if origin TTFB is slow regardless of network position.

---

STATION 7: Critical rendering path
Instrument: browser performance panel; Lighthouse

[ ] Open the performance panel, record a page load.
    - Is LCP triggered early or late?
    - Is there a long render-blocking phase before first paint?
    - Is there a large layout / style recalc block on the main thread?

[ ] In the network panel waterfall: are any CSS or synchronous JS files
    blocking the parser? (Their bar will overlap with the main document
    response and visually delay everything after them.)

[ ] Is LCP delayed because the LCP image is discovered late?
    (Not in initial HTML, loaded via CSS background or JS?)

[ ] On a throttled mobile CPU profile: is main-thread JS execution
    delaying interactivity?

[ ] Status: CLEARED if first paint is fast, LCP is fast relative to
            TTFB, and no blocking resources add significant delay.
            FLAG if render-blocking resources, late LCP discovery,
            or heavy main-thread work.

---

STATION 8: Geography / edge proximity
Instrument: dig from multiple regions; synthetic test tools

[ ] Is the affected population geographically distant from the nearest
    CDN edge node?

[ ] Does the CDN have edge presence in the affected region?

[ ] What is the RTT from the affected region to the nearest edge?
    (Use a synthetic test agent placed in that region.)

[ ] Is the cache hit rate at the relevant edge node high enough to
    absorb the traffic? (Low cache hit rate + high RTT to origin = slow.)

[ ] Status: CLEARED if edge nodes are geographically close to affected
            users and cache hit rates are high.
            FLAG if affected users are effectively bypassing the edge,
            or if edge is present but cache hit rate is low.

---

[ ] 9. RANK ROOT CAUSES
    List every Flagged station. For each, estimate:
    a) Probability it is the root cause
    b) Impact if fixed
    c) Effort to fix

[ ] 10. ONE OBSERVABILITY CHANGE
    Identify the single instrumentation gap that made this investigation
    harder than it should have been. Define the change. Ship it.
======================================================================
```

---

## Produce the artifact

Below is a filled-in runbook template for a canonical "slow for some users" case. Fill in the bracketed sections for your actual incident.

```
INCIDENT RUNBOOK: [Incident ID / Date]
Report: "[Exact user-facing complaint]"

=== STEP 0: SYMPTOM DEFINITION ===

Metric:         [e.g., P95 LCP from Southeast Asia users]
Baseline:       [e.g., 1.8s expected]
Observed:       [e.g., 4.2s for ~15% of sessions]
Time window:    [e.g., onset 14:30 UTC, ongoing]
Trigger:        [e.g., deploy? config change? traffic shift?]

=== STATION 1: DNS ===

Command run:    dig @8.8.8.8 example.com A
Result:         [IP returned, TTL value]
Second region:  [IP returned from a different resolver]
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:        [e.g., "TTL is 86400 — fine, no recent IP change"]

=== STATION 2: TCP + TLS ===

Command run:    curl -v -o /dev/null -w "\nTTFB: %{time_starttransfer}s\n" https://example.com/
TTFB (curl):    [value]
TLS version:    [TLS 1.3 / TLS 1.2]
Edge or origin: [Which IP did curl connect to?]
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:        [e.g., "TTFB 180ms from US-East, edge is responding fast"]

=== STATION 3: TLS CERTIFICATE ===

SAN match:      [ ] Yes   [ ] No
Chain complete: [ ] Yes   [ ] No
Expiry:         [Date]
Trust:          [ ] System trust store accepts chain
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:

=== STATION 4: HTTP EXCHANGE + CACHING ===

Status code:    [e.g., 200]
Cache-Control:  [value from response header]
CDN cache header: [X-Cache or equivalent: HIT / MISS / EXPIRED]
Browser cache:  [disk cache? memory cache? full fetch?]
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:        [e.g., "LCP image is Cache-Control: no-store — never cached"]

=== STATION 5: WIRE VERSION ===

Protocol (network panel): [h2 / h3 / http/1.1]
Request queuing visible:  [ ] Yes   [ ] No
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:

=== STATION 6: ORIGIN TTFB ===

TTFB near origin: [value]
Request ID found: [ ] Yes   [ ] No
Slow span (if traced): [service / query]
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:

=== STATION 7: CRITICAL RENDERING PATH ===

LCP timing (performance panel): [value]
Render-blocking resources:      [list, or none]
Main-thread work > 50ms:        [ ] Yes   [ ] No
LCP image discovered:           [ ] In initial HTML   [ ] Late (CSS/JS)
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:        [e.g., "LCP image not in HTML — discovered only after JS runs"]

=== STATION 8: GEOGRAPHY / EDGE ===

Affected region:        [e.g., Southeast Asia]
Nearest CDN edge:       [e.g., Singapore PoP present / absent]
RTT to edge:            [value]
CDN cache hit rate:     [value]
Assessment:     [ ] CLEARED   [ ] FLAGGED
Finding:

=== RANKED ROOT CAUSES ===

1. [Highest probability] — [description]
   Fix: [specific action]
   Evidence confirms: [what you saw]

2. [Second] — [description]
   Fix:
   Evidence confirms:

3. [Third] — [description]
   Fix:
   Evidence confirms:

=== ONE OBSERVABILITY CHANGE ===

Gap identified: [e.g., "No request IDs in responses; can't correlate
                browser traces to server-side spans"]
Change:         [e.g., "Add X-Request-ID header at edge, propagate to
                origin, log in all service spans"]
Owner:          [Team or person]
Deadline:       [Date]
```

---

## Pitfalls

**Pitfall 1: Changing multiple variables at once.**
The tell: you deploy three changes simultaneously — a new CDN configuration, a cache header tweak, and an updated JS bundle — and TTFB improves. You close the incident. A week later the problem recurs and you have no idea which change had the effect.
Fix: make one change at a time, measure, confirm, then move to the next. In an emergency where you need to apply multiple fixes simultaneously, keep a log of each change and its timestamp so you can correlate against the metrics timeline afterward.

**Pitfall 2: Trusting one resolver or one region as global truth.**
The tell: you run `dig` from your laptop, the IP looks correct, you declare DNS cleared, but users in Brazil are still getting the old IP because their ISP's resolver hasn't expired its cache yet.
Fix: always run DNS checks from at least two geographically distinct resolvers. Use a public resolver like `8.8.8.8` or `1.1.1.1` as a baseline, but verify from the affected geography using a synthetic test agent or a cloud VM spun up in that region.

**Pitfall 3: Stopping at the first plausible cause without confirming.**
The tell: the cache hit rate at the edge looks low, so you immediately change Cache-Control headers. The P95 LCP barely moves. The actual cause was a late-discovered LCP image loaded by JavaScript, which you would have found at Station 7.
Fix: when you find a plausible cause, before acting, check whether it is sufficient to explain the full observed symptom. If fixing it would only move the metric from 4.2s to 3.8s and the baseline is 1.8s, keep bisecting.

**Pitfall 4: Ignoring the rendering path because "the request was fast."**
The tell: TTFB from curl is 90ms, the network panel shows all resources loaded in under a second, but LCP is 3.8s. You spend another hour looking at servers.
Fix: a fast network response is necessary but not sufficient for a fast page. Browser rendering is a separate pipeline with its own bottlenecks. When network looks clear, always check the performance panel. TTFB and LCP are not the same metric.

**Pitfall 5: No request ID correlation across hops.**
The tell: a user pastes a HAR file showing a request with 2s TTFB. You open the server logs and find hundreds of requests at that timestamp. You cannot determine which one was theirs. You cannot join browser-side timing to server-side traces.
Fix: emit a unique request ID (or trace ID) at the edge for every request, include it in the response headers, log it in every service that touches the request, and have your client-side error reporter capture it. A single field makes a three-hour investigation a three-minute lookup.

**Pitfall 6: Blaming the browser for an edge or origin problem.**
The tell: the performance panel shows "waiting (TTFB)" taking 1.8s on every resource. You assume the browser is slow to process. You profile JavaScript.
Fix: "waiting" in the network panel is time spent waiting for the server to respond — it is not browser work. High waiting time means the problem is at Station 2 (TCP/TLS), Station 4 (caching), or Station 6 (origin processing). The browser has not started doing any work during that interval. Look upstream, not at the renderer.

---

## Terms used

- **bisection**: A debugging strategy of repeatedly splitting the problem space in half by choosing the test that most efficiently distinguishes between the two halves. Applied to a pipeline, it means testing the midpoint first, then subdividing the half that contains the fault.

- **blast radius**: The scope of systems, users, or features that a failure or change affects. Understanding blast radius is critical for prioritizing fixes and for designing changes that fail safely.

- **curl**: A command-line HTTP client that speaks HTTP (and HTTPS) without a browser's caching, rendering, or JavaScript engine. It exposes raw connection timing, TLS details, and response headers, making it ideal for isolating network and server behavior from browser behavior.

- **dig**: A DNS query tool. It sends a DNS lookup to a specified resolver and returns the full answer section including record type, TTL, and resolved values. Essential for verifying what IP address a hostname resolves to from a given resolver.

- **distributed tracing**: A technique for tracking a single request across multiple services by attaching a shared trace ID to every operation the request triggers. The resulting trace shows the full call tree with timing for each span, making it possible to identify which service or query is responsible for high latency.

- **hypothesis-driven debugging**: A debugging method in which you form an explicit, falsifiable hypothesis ("DNS latency is causing the high TTFB for Singapore users") before gathering evidence, then choose the single measurement that would confirm or refute it. Contrasted with shotgun debugging, where you try many things simultaneously without a clear theory.

- **network panel**: The browser developer tools panel that records every HTTP request made during a page load, showing timing (DNS, TCP, TLS, waiting, download), headers, status codes, protocol version, and cache status for each request.

- **observability**: The property of a system that allows you to infer its internal state from its external outputs — logs, metrics, and traces. A highly observable system makes failures visible quickly; a low-observability system requires guesswork.

- **performance panel**: The browser developer tools panel that records a timeline of main-thread and GPU activity during a page load or interaction. It shows JavaScript execution, style recalculation, layout, paint, and compositor frames, and is used to diagnose rendering-path bottlenecks.

- **request ID**: A unique identifier (UUID or similar) attached to an HTTP request at ingress and propagated through every downstream system that handles it. Also called a correlation ID or trace ID. Enables stitching together logs and traces across services for a single request.

- **root cause**: The deepest, most fundamental cause of a failure — the one that, if corrected, eliminates the failure and does not merely suppress its symptom. Contrasted with a proximate cause, which may be the immediate trigger but not the underlying reason.

- **runbook**: A documented, step-by-step procedure for diagnosing or resolving a specific class of operational problem. A well-written runbook eliminates guesswork by specifying instruments, expected outputs, and decision criteria at each step.

- **time to first byte (TTFB)**: The elapsed time between the browser sending an HTTP request and receiving the first byte of the HTTP response body. It captures DNS + TCP + TLS (if not already connected) + server processing time + network propagation from server to client.

- **waterfall**: The visual representation of a page load in the browser network panel, where each request is shown as a horizontal bar positioned on a timeline. The shape of the waterfall — how many requests are parallel, where gaps appear, where queuing occurs — reveals the multiplexing behavior of the connection and the critical path through sub-resource loading.

- **DNS**: The Domain Name System. A globally distributed hierarchical database that maps human-readable hostnames to IP addresses. See Rung 3.

- **TTL**: Time to live. In DNS, the number of seconds a resolver may cache a record before re-querying the authoritative server. Governs the trade-off between DNS resolution latency and how quickly a change in the record propagates to clients.

- **TTFB**: See "time to first byte."

- **TLS**: Transport Layer Security. The cryptographic protocol that provides confidentiality, integrity, and authentication for HTTPS connections. See Rung 5.

- **cache**: A store of previously fetched responses, keyed by URL (and Vary headers), that allows future requests to be served without contacting the origin. Exists at multiple layers: browser, CDN edge, reverse proxy.

- **cache hit / cache miss**: A cache hit occurs when a valid cached response exists for a request and is served from cache. A cache miss occurs when no valid cached response exists and the request must be forwarded to the next layer or origin.

- **Cache-Control**: An HTTP response header that instructs caches how to handle a response: how long to store it, whether to share it across users, whether it must be revalidated before use.

- **ALPN**: Application-Layer Protocol Negotiation. A TLS extension that lets the client and server agree on the application protocol (h2, h3, http/1.1) during the TLS handshake, without an extra round trip.

- **head-of-line blocking**: The phenomenon where a stall on the first item in a queue prevents all subsequent items from being processed. In HTTP/1.1, a slow response blocks subsequent pipelined requests. In HTTP/2, TCP packet loss blocks all multiplexed streams. HTTP/3 over QUIC eliminates the second form.

- **LCP (largest contentful paint)**: The time at which the largest visible content element in the viewport is fully rendered. A Core Web Vital that approximates when a user perceives the page as "loaded."

- **render-blocking**: A resource (CSS stylesheet, or synchronous script) that, when encountered by the parser, halts DOM and/or CSSOM construction until the resource is fetched and processed.

---

## Going deeper

**Read:** Pull a real HAR file (export from browser network panel) from a production site you care about and walk it through the runbook above. Look at the waterfall shape: how much of the total time is DNS? TLS? Waiting? How many resources are render-blocking? Where is the LCP element in the loading sequence?

**Practice:** Build a deliberately broken page. Introduce one pathology at each station: a deliberately low DNS TTL, a missing Cache-Control header on a large image, a synchronous script that blocks the parser, a CSS background-image for the LCP element. Run the runbook. Confirm that the right station is flagged for each pathology, that the right instrument detects it, and that fixing it moves the metric.

**Bridge:** This is the capstone. There is no rung eleven because every subsequent debugging session you conduct is an application of this rung. Rungs 1 through 9 gave you the vocabulary and mechanics for each station. Rung 10 gives you the operating procedure that connects them. The mark of mastery is not that you can recite the TCP handshake or the Cache-Control grammar — it is that, when your phone rings at 2am with "the site is slow," you open the runbook, start at Station 1, and do not guess once.
