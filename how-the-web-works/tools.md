---
title: "How the Web Works — End to End: Tools"
tags: [how-the-web-works, tools, staff]
---

# How the Web Works — End to End: Tools

> The staff engineer's instrument panel for the keystroke-to-pixel path: which instrument answers which station's question, how to actually wield each one under fire, and what to wire up before the incident so the path debugs itself.

The whole guide rests on one habit: never say "the site is slow," always ask "at which station — DNS, TCP, TLS, the HTTP exchange, caching, the wire version, or the render — could this symptom originate?" and then reach for the single instrument that most cleanly answers *that* station. This page is the instrument side of that habit. Each tool below maps to a station on the path from [concepts.md](./concepts.md); mastery is not knowing every flag but knowing which tool to pick up first and what it can *not* tell you.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `dig` (and your OS resolver) | "What address is this name resolving to, from where, and how long is that answer cached?" | Name resolves wrong, resolves stale, or a cut-over hasn't taken — the DNS station |
| `curl -v` | "What actually happens on the wire — connect, TLS handshake, raw request, raw response headers — without the browser helping or hiding?" | Anything below the render: connection, handshake, redirects, status codes, headers, caching behavior |
| `openssl s_client` / a TLS inspector | "Is the certificate chain, validity, hostname, and negotiated cipher/version correct — and where does TLS terminate?" | Cert errors, handshake failures, "not secure" warnings — the TLS station |
| Browser DevTools **Network** panel + waterfall | "In what order, at what size, over which protocol version, and with what cache result did each of a real page's requests arrive?" | Real-page timing, cache hits/misses, protocol negotiation, request cascades — the HTTP + caching + wire stations, in situ |
| Browser DevTools **Performance** panel | "Where in parse → layout → paint → composite is the main thread spending time, and what's blocking first paint?" | Blank screens, jank, layout shift, slow interaction — the render station |
| A packet capture (Wireshark / `tcpdump`) | "What is truly on the network — retransmits, resets, round-trip counts, who spoke last?" | When higher tools disagree with reality: phantom timeouts, resets, loss, MTU/handshake mysteries |
| Server / edge / origin logs + traces | "Which hop actually served or failed this request, and how long did each leg take?" | Multi-hop setups (CDN → LB → origin): localizing *which* box owns the symptom |

## Core tools, deeply

### `dig` — the DNS station

**What it is.** A DNS query tool that asks resolvers directly and prints the raw answer: the record type, the value, and — the part that matters most — the TTL.

**How a staff engineer actually uses it.** Not "does the name resolve?" (the browser already told you it does or doesn't). You use `dig` to resolve the *disagreement between caches*. You query your local recursive resolver and you also query the domain's authoritative servers directly, and you compare. When those two answers differ, you have caught a cut-over in flight: the authoritative source already holds the new address, but resolvers along the path are still serving the old one until the *old* TTL expires. You read the TTL not as trivia but as a countdown — it tells you how long the stale window lasts and therefore whether to wait it out or force clients elsewhere. You also read the record *type* deliberately: a CNAME chain that resolves through an unexpected alias is a common "why is traffic going to the wrong place" root cause.

**One power move.** Query the authoritative nameserver directly, bypassing every cache in between, and compare its answer to what your normal resolver returns. Equal means the world has caught up; different means you are still inside the TTL window and "it's not propagating" is really "caches haven't expired yet." This one comparison settles most DNS cut-over arguments in seconds.

**Its blind spot.** `dig` tells you what a *name maps to*, never whether the box at that address is healthy, reachable, or listening. A perfect DNS answer pointing at a dead host looks identical to one pointing at a healthy host. The moment resolution is confirmed correct, DNS is exonerated and you move down to TCP.

### `curl -v` — the connection, handshake, and raw HTTP exchange

**What it is.** A single command that walks the entire lower path for one request and narrates it: the address it connected to, the TLS handshake and negotiated parameters, the exact request bytes it sent, and the exact response status line and headers it got back — with none of the browser's caching, cookie jar, or JavaScript in the way.

**How a staff engineer actually uses it.** As the great disambiguator. When a page misbehaves, the browser is doing a dozen helpful things that hide *where* the problem is — reusing connections, replaying cookies, following redirects silently, serving from its own cache. `curl -v` strips all of that away so you see one clean request. You use it to answer questions the browser obscures: Is this a redirect chain, and how many hops? Is the origin *actually* sending the cache header I think it is, or is an edge rewriting it? Does the raw status code match what the app claims? Is the connection even completing before HTTP begins? Because it prints the verbose handshake, one invocation tells you whether a failure lives at connect, at TLS, or in HTTP — collapsing three stations into one measurement.

**One power move.** Compare two requests that "should" behave the same but don't: same URL through the CDN edge versus straight to the origin, or with and without a particular request header (compression, conditional validators, auth). The header that changes the response is the header that owns the bug. Requesting the origin directly while bypassing the edge instantly splits "is this the CDN or the app?" — the single most valuable cut in any CDN-fronted stack.

**Its blind spot.** `curl` fetches one resource; it does not render, it does not run scripts, and it does not fire the *cascade* of dependent requests a real page fires. It also uses its own trust store and its own connection, so it can succeed while a real browser fails (different cached state, different cookies, different HTTP version). It proves the lower path can work; it cannot prove the *page* works.

### `openssl s_client` / a TLS inspector — the TLS station

**What it is.** A tool that opens a raw TLS connection and dumps everything about it: the certificate the server presented, the intermediates it did (or did not) send, the negotiated protocol version and cipher, and the validation result.

**How a staff engineer actually uses it.** TLS fails in a small, recognizable set of ways, and this tool maps a vague "connection not secure" straight onto one of them: certificate *expired* (check the validity dates), *hostname mismatch* (the name you asked for isn't in the certificate's Subject Alternative Names), *incomplete chain* (the server sent its leaf but forgot an intermediate, so clients that don't already hold that intermediate can't build a path to a trusted root), *untrusted root*, or a *version/cipher* negotiation breakdown. The staff move is to inspect from the client's perspective and specifically check whether the *chain* is complete — because incomplete-chain failures are the ones that "work on my machine" (your OS cached the intermediate) and fail for others, which is why they eat hours if you don't look for them directly.

**One power move.** Deliberately test from a client that has *not* seen the site before — a fresh trust store, no cached intermediates. A chain that validates on your daily machine but fails fresh is the fingerprint of a missing intermediate the server should be sending itself. This reproduces the "works for me, broken for them" class of TLS bug on demand.

**Its blind spot.** It verifies the *identity and channel*, not the application behind it. A flawless certificate says nothing about whether the server returns the right content, and it cannot see past a CDN edge: when TLS terminates at the edge, this tool inspects the *edge's* certificate, and a separate, invisible-to-you connection carries traffic onward to the origin. Knowing *where* TLS terminates is a prerequisite for reading its output correctly.

### Browser DevTools — Network panel and waterfall

**What it is.** The browser's own record of every request a real page made: its timing broken into phases (queued, DNS, connect, TLS, waiting, downloading), its size, the protocol version it used, and whether it was a cache hit, a revalidation, or a full fetch.

**How a staff engineer actually uses it.** This is where the abstract path becomes a real page's *cascade*. You read the waterfall shape, not individual rows: a staircase where each request waits for the one above means you're serializing work that should be parallel; a fat gap before anything starts means connection or DNS cost up front; a long "waiting" bar on one request means the origin is slow to *think*, not slow to *send*. You confirm the protocol version actually negotiated (not the one you assumed), you read the cache column to see which assets were served fresh versus refetched, and you check the `Vary`-driven duplication where the same URL is cached separately per encoding. Crucially, you use it to see what `curl` can't: the *interaction* between requests — the render-blocking CSS that's holding up paint, the parser-blocking script that stalled the cascade.

**One power move.** Throttle the connection and reload with the cache disabled to see the *cold* first-visit experience — the one real new users get — instead of your warm, primed local one. Most "it's fast for me" blindness dies here, because your machine has every DNS answer, every connection, and every asset already cached.

**Its blind spot.** The waterfall shows *timing and outcome*, not *cause inside a single request*. It tells you a request took 900ms waiting; it can't tell you the origin spent that time on a slow query versus a stalled upstream — for that you drop to server-side traces. And a disabled-cache reload measures the cold path but hides the caching *strategy* you actually shipped.

### Browser DevTools — Performance panel

**What it is.** A timeline of what the browser did *after* the bytes arrived: HTML parsing into the DOM, CSS into the CSSOM, and the main-thread work of layout, paint, and composite, plus where the meaningful paint milestones landed.

**How a staff engineer actually uses it.** The render station has distinct stages, and this panel exists to tell you *which* one is the bottleneck so you fix the right thing. A blank screen points at render-blocking resources — CSS the browser won't paint without, or a parser-blocking script. Long "layout" or "recalculate style" bands during scroll or animation mean you're forcing reflow — geometry the browser must recompute — where a transform or opacity change (which can often composite on the GPU) would have stayed smooth. Content that jumps as it loads is unreserved space. The staff read is: name the symptom, and the symptom names the stage, and the stage names the fix — defer the script, inline the critical CSS, reserve the image's dimensions.

**One power move.** Record the load, then find the *longest single main-thread task* and ask what it's blocking. First paint and first interaction are almost always hostage to one or two fat tasks, not to a diffuse slowness — killing or splitting that one task moves the metric more than a dozen micro-optimizations.

**Its blind spot.** It starts where the network ends. If the bytes arrived late, the render panel shows a late-but-healthy render and points you nowhere — you have to have already cleared the network stations to trust its story. It measures the paint pipeline, not why the paint had nothing to work with yet.

### Packet capture — the ground truth beneath everything

**What it is.** A recording of the actual packets on the wire: the TCP handshake, retransmissions, resets, the round trips, and who sent what when.

**How a staff engineer actually uses it.** Rarely, and deliberately — as the court of last resort when the higher tools disagree with reality. When `curl` says "timeout" but the server logs show nothing arrived, when connections mysteriously reset, when loss is suspected, the capture is the only instrument that can't be lied to by a layer above. You use it to *count round trips* (proving a handshake or redirect chain is the latency), to see *retransmits* (proving packet loss, which on a single ordered TCP stream stalls everything multiplexed on top of it), and to catch *resets* that tell you a box in the middle is actively refusing rather than silently dropping.

**One power move.** Capture at *both ends* of a suspicious hop simultaneously and compare: packets that leave one side but never arrive at the other localize the loss to the segment between them — the single most decisive way to pin "who is dropping my traffic."

**Its blind spot.** With modern TLS the payload is encrypted, so a capture shows you the *shape* of the conversation (timing, loss, resets, round trips) but not its *content*. It's a scalpel for transport-level truth and nearly useless for application-level logic.

## Choosing under pressure

- **"The site is down / won't load at all."** Start at `dig` — confirm the name resolves to the address you expect and isn't stale. If resolution is clean, jump to `curl -v` against both the edge and the origin: a clean connect + TLS + status proves the lower path and points you at the browser or the render; a failure at connect or handshake localizes it below HTTP immediately.
- **"It's slow, and I don't know where."** Go straight to the DevTools Network waterfall on a *cold, throttled* reload. The waterfall's *shape* triages for you: front-loaded gap = DNS/connect cost; long single "waiting" bar = slow origin (drop to server traces); staircase = serialized cascade; everything fast but paint late = hand off to the Performance panel.
- **"Certificate / security warning."** `openssl s_client` or a TLS inspector, first move, from a *fresh* trust store. Map the output to one of the five classic failures (expired, hostname mismatch, incomplete chain, untrusted root, negotiation) before touching anything else — and confirm *where* TLS terminates so you're inspecting the right certificate.
- **"Stale content / my deploy didn't take for some users."** Split the layers with `curl -v`: request the origin directly and read its cache headers, then request through the edge and compare. Different answers localize it to a cache layer; then check the browser cache column and the `Vary` split. The fault is almost always freshness/validation semantics, not a broken server. See [../caching/_index.md](../caching/_index.md).

## Setup that pays rent

The incident is not the time to add logging. Wire these before you need them, so the guilty station announces itself instead of hiding:

- **DNS TTLs chosen on purpose.** Set TTLs by how often a record actually changes, and *lower the TTL well before* a planned cut-over so caches turn over quickly when you flip it — lowering it afterward helps no one already holding the old value. A sane TTL policy is pre-paid incident time.
- **Cache headers that make freshness intentional and invalidation automatic.** Ship static assets with content-hashed filenames plus a long `max-age`, so a deploy references new URLs and old caches become irrelevant by *replacement* — no fragile manual purges, no partial-stale-users incident. Make the freshness of every response a decision you made, not an accident.
- **Request IDs and distributed traces threaded through every hop.** A request ID that survives from browser → edge → load balancer → origin turns "which box is slow?" from an investigation into a lookup. Instrument timing at DNS, edge, origin, and browser so a trace points at the guilty station instead of leaving you to guess — this is the one setup move that most reliably collapses a multi-hop mystery.
- **Protocol version negotiation you've actually verified.** Confirm in the Network panel which wire version your real clients negotiate (via ALPN), rather than assuming — two clients can land on different versions, and a fallback you didn't expect is a latency source hiding in plain sight. See [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md).
- **A known-good baseline waterfall.** Capture what a healthy cold load looks like *now*, while things are fine. When it degrades, "compared to the baseline, the connect phase doubled" is a diagnosis; "it feels slow" is not.

---

For the failure modes these instruments hunt, and the ordered playbook for wielding them under fire, see [debug.md](./debug.md). For the mental model each tool maps onto, return to [concepts.md](./concepts.md).
