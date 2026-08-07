---
title: "How the Web Works — End to End: Debugging at Staff Level"
tags: [how-the-web-works, debugging, staff]
---

# How the Web Works — End to End: Debugging at Staff Level

> The keystroke-to-pixel path has exactly one property that makes it debuggable: a failure lives at one station, not in a cloud called "the network." This is the playbook for bisecting that path in order, cornering its classic nightmares, and knowing when to stop root-causing and stabilize.

The concepts ladder ([concepts.md](./concepts.md)) ends on a single discipline: refuse "the site is slow" as a diagnosis, and instead walk the path — DNS, TCP, TLS, the HTTP exchange, caching, the wire version, the render — forming a hypothesis at each station and gathering the *one* piece of evidence that confirms or kills it before moving on. Everything below is that discipline made concrete: how this layer characteristically breaks, the order you look in, how to halve the search space, the bugs that eat days, the symptoms that lie, and when to walk away from the root cause and stabilize instead.

## How this layer fails

The path fails in station-specific ways, and learning the *taxonomy* is what lets you match a symptom to a station instead of guessing.

- **DNS station.** Stale answers surviving a cut-over because a resolver is still inside the old TTL window; a name resolving to the *wrong* address through an unexpected CNAME alias; split-horizon surprises where internal and external resolvers disagree; a name that resolves perfectly to a host that is dead (DNS's blind spot becomes your bug).
- **TCP station.** Connection *refused* (something answered and said no — the port is closed or nothing is listening) versus connection *timed out* (nothing answered at all — a firewall black-holed it or the host is unreachable); these two failures point at completely different causes and must never be conflated. Also: the round-trip tax of opening fresh connections to distant servers, felt as latency before HTTP even begins.
- **TLS station.** The five recognizable failures — expired certificate, hostname not in the certificate's Subject Alternative Names, incomplete chain (leaf sent without its intermediate), untrusted root, and version/cipher negotiation breakdown — plus the subtler class where TLS terminates at a CDN edge and the problem lives on the invisible origin leg you weren't inspecting.
- **HTTP-semantics station.** Status codes that mislead: 401 (not authenticated) confused with 403 (authenticated but forbidden); 502 vs 503 vs 504 conflated when they mean bad-upstream-response vs service-unavailable vs timeout respectively; redirect loops; cookies that never stick because a `Secure`, `HttpOnly`, `SameSite`, or domain/path attribute silently scoped them out of the request that needed them.
- **Caching station.** The signature bug of the whole domain: *some* users see stale content while others see fresh, because browser caches, proxy caches, and CDN edges each expire on their own schedule. Plus `Vary`-driven surprises where a response cached under one encoding is served to a client that asked for another, and manual purges that miss a layer.
- **Wire-version station.** A single lost packet on HTTP/2 stalling *every* multiplexed stream because they all ride one ordered TCP connection (transport-level head-of-line blocking); an unexpected fallback to an older, slower version because ALPN negotiated something you didn't plan for.
- **Render station.** A blank screen from render-blocking CSS or a parser-blocking script; late text from slow font or CSS delivery; jank from layout-forcing work on the main thread; content that shifts because space wasn't reserved. Each symptom names a distinct stage — layout, paint, or composite.

## The triage sequence — the first fifteen minutes

Debug the path *in order*, low to high, because each station depends on the ones below it and clearing a station **exonerates it permanently** — you never have to reconsider it. Working out of order means chasing a render bug that was really a stale DNS answer three stations down.

1. **Resolve the name first (`dig`).** Cheapest possible check, and it gates everything above. Confirm the name maps to the address you expect and isn't stale. Why first: a wrong or stale address makes *every* higher symptom lie — you'd debug a "slow origin" that's actually the *old* origin. Clear this and DNS is off the table.
2. **Reach the box (TCP).** Can you connect at all, and is *refused* vs *timed out* the answer? Why second: no connection means nothing above it can possibly be the cause, and the two failure modes split "wrong door" from "no door" instantly.
3. **Secure the channel (TLS).** If the symptom is a security warning or the handshake never completes, inspect the certificate and chain from a *fresh* client, and note where TLS terminates. Why third: a broken handshake means HTTP never happened, so any "HTTP" symptom is a mirage.
4. **Read the raw HTTP exchange (`curl -v`).** Now — and only now — look at the actual status line and headers, with the browser's help stripped away. Why fourth: this is the first station where "the app" enters the picture, and the raw response tells you whether the origin is even doing what you think before caching and rendering complicate it.
5. **Then, and only then, the real page (DevTools).** Load it cold and throttled, read the waterfall for cascade/cache/version behavior, and if the bytes arrived fine but paint is late, hand off to the Performance panel. Why last: the browser layers caching, cookies, scripts, and rendering on top of everything below, so it's the *noisiest* place to start and the *right* place to finish.

The reason this order is non-negotiable: latency and failure at a low station *propagate upward as symptoms* at high stations, but never the reverse. A slow render never causes a DNS failure; a stale DNS answer routinely causes what looks like a render or content bug. Debug bottom-up and each answer is final.

## Localizing the fault — cutting the search space in half

The path is a *sequence*, which makes it ideal for bisection. Don't hunt linearly; halve.

- **Bisect the path by station.** The single most powerful cut in this domain: `curl -v` performs DNS, TCP, TLS, and the raw HTTP exchange all in one shot. If it succeeds cleanly, every station *below HTTP is exonerated at once* and the bug is in caching, the wire version, the render, or the app — the top half. If it fails, the verbose output names *which* lower station broke. One command halves seven stations into "above HTTP" or "at/below HTTP."
- **Bisect the topology: edge vs origin.** In any CDN-fronted stack, request the origin *directly* and then through the edge and compare. Identical answers exonerate the CDN; different answers pin the fault to a cache/edge layer. This is the cut that resolves the majority of "stale for some users" and "works sometimes" incidents, because it splits the two systems that independently cache and transform your traffic.
- **Bisect the population: who sees it?** "Some users" is a bisection axis, not a shrug. Slice by geography (points at a specific CDN edge or a regional resolver), by client version (points at ALPN/protocol negotiation or a cache generation), by fresh-vs-returning visitor (points at caching), by network (Wi-Fi vs cellular points at connection migration or MTU). The dimension along which the split falls names the station.
- **Bisect warm vs cold.** Reproduce with the cache disabled and again with it primed. A bug that vanishes cold is a caching bug; a bug that only appears cold is a first-connection or first-paint bug. This single toggle separates the two biggest symptom families.
- **Bisect the render pipeline.** Once you know it's the render station, the Performance panel splits it further: blank = blocking resource, late text = font/CSS delivery, jank = layout-forcing work, shift = unreserved space. Four symptoms, four stages, one measurement.

## The hard bugs

These are the nightmares of the web path — the ones that survive a first look and eat an afternoon. Each has a signature and a way a staff engineer corners it.

- **The stale-cache split-brain.** Some users get the new deploy, some get the old, and it "fixes itself" unevenly over hours. This is not random: browser, proxy, and CDN caches each expire on their own schedule, so the population is a mix of expiry states. Cornering it: stop trying to reproduce it on your (freshly cached) machine — instead read the actual `Cache-Control`, `ETag`, and `Vary` headers with `curl` at both origin and edge, and confirm whether your static assets even *have* content-hashed URLs. The real fix is architectural, not a purge: content-hashed filenames plus long `max-age` so a deploy invalidates by *replacement*. A purge is a bandage; hashed URLs are the cure. See [../caching/_index.md](../caching/_index.md).
- **The DNS cut-over that "won't propagate."** You changed the record; some clients see the new address, some the old, and it feels stuck. It isn't propagating outward — the *old* TTL is expiring inward, cache by cache. Cornering it: query the authoritative nameserver directly (it holds the truth) and compare to your resolver; the gap between them is the stale window, and its length is governed by the TTL that was in effect *before* the change. Lowering the TTL now does nothing for clients already holding the old value — the lesson is to lower it *before* the next cut-over. See [../dns/_index.md](../dns/_index.md).
- **The incomplete-chain "works on my machine" TLS bug.** The certificate validates for you and fails for others, with no pattern you can see. The cause: the server sends its leaf but omits an intermediate, and it works for anyone whose OS or browser already cached that intermediate — including you. Cornering it: inspect from a *fresh* trust store that has never seen the site, which reproduces the failure on demand, then confirm the server is configured to send the full chain itself. The bug hides specifically from the person debugging it, which is why you must debug as a stranger. See [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md).
- **The single lost packet that stalls everything (HTTP/2 head-of-line blocking).** Throughput is fine, then one page inexplicably hangs across *all* its resources at once, then recovers. Because HTTP/2 multiplexes many streams over one ordered TCP connection, a single lost packet blocks *every* stream until it's retransmitted — the multiplexing that was supposed to help now spreads one loss across everything. Cornering it: a packet capture shows the retransmit and the correlated stall; the structural answer is HTTP/3 over QUIC, which delivers each stream independently so one loss affects only its own stream. Recognize it by the "everything stalls together, briefly, on lossy networks" signature. See [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md).
- **The heisenbug of the primed local machine.** Every performance and caching bug on this list shares one trait: your development machine has every DNS answer resolved, every connection warm, every asset cached, and every intermediate certificate stored — so it is the *worst* possible place to reproduce a cold-visitor bug. Cornering it: institutionalize the cold, throttled, fresh-trust-store reproduction as your default, not your last resort. The single most common reason a web bug "can't be reproduced" is that the engineer is testing from the one environment where it cannot occur.

## False trails

Symptoms in this domain that reliably point people at the wrong station:

- **"DNS is propagating slowly" is never the cause — it's cache expiry.** People wait, or re-flip records, or blame the registrar. The truth is the old TTL is running down. Chasing "propagation" wastes the exact hours the TTL was always going to take.
- **A 403 read as an authentication problem.** Engineers see "forbidden," assume login is broken, and dig into TLS or credentials. But 403 means you *are* authenticated and simply not allowed — the bug is authorization, a different station entirely. (401 is the "not authenticated" code.) See [../authorization/_index.md](../authorization/_index.md).
- **A 502/503/504 blamed on "the server being down."** These are three different stories: 502 a bad *upstream* response, 503 the service deliberately unavailable, 504 an upstream *timeout*. Treating them as one "it's down" collapses three distinct root causes and sends you to the wrong box in a multi-hop stack.
- **Slowness blamed on the origin when the waterfall shows a front-loaded gap.** A long delay *before* the first byte is DNS or connection cost, not a slow application — but people reflexively profile the backend. Read *which phase* of the request the time lives in before accusing a station.
- **"It's slow" blamed on the network when the bytes arrived fine and the render is late.** The Performance panel shows a healthy-but-late paint and the engineer keeps staring at the network. If the network stations are clean, the network is innocent; the render pipeline owns it. See [../browser-rendering-pipeline/_index.md](../browser-rendering-pipeline/_index.md).
- **A TLS error blamed on the certificate when TLS terminates at the edge.** You inspect the origin's cert and find it fine, but users see errors — because TLS terminated at the CDN and the *edge's* certificate (or the edge-to-origin leg) is the real problem. Inspecting the wrong endpoint sends you chasing a healthy certificate.
- **Cookie "not working" blamed on the server not setting it.** The `Set-Cookie` header is present, yet the cookie never comes back — because a `SameSite`, `Secure`, or domain/path attribute scoped it out of the request that needed it. The server did its job; the *attributes* are the bug. See [../web-auth/_index.md](../web-auth/_index.md).

## When to stop debugging

Root-causing and stabilizing are different jobs, and a staff engineer knows when to switch. The trigger to *stop* root-causing and *start* stabilizing is simple: when users are actively harmed and you have a safe lever that stops the harm, pull the lever first — the root cause will still be there to find afterward, and a stable system is a calmer place to find it.

- **Rollback-first when a deploy is the prime suspect.** If the symptom started at a release boundary, reverting is almost always faster and safer than diagnosing forward — and a content-hashed, replacement-based cache strategy makes rollback clean because the old URLs are still valid. Roll back, confirm recovery, *then* investigate the reverted change at leisure.
- **Mitigate-first for the stale-cache split-brain.** Rather than root-cause every layer's expiry state during the incident, ship a change that forces new URLs (or, if you must, purge the layers you can) to converge users onto one version — then fix the underlying header strategy so it can't recur.
- **Fail over, don't debug live, for a bad station.** If the edge, a region, or an upstream is the localized fault, route around it (serve from origin, shift regions, drain the bad upstream) to restore service, and debug the drained component out of the traffic path.
- **Preserve evidence while you stabilize.** This is the part amateurs skip. *Before* you roll back or purge, capture what you'll need to root-cause later: the failing response headers (`curl -v` output), a Network waterfall or HAR of the broken load, the relevant request IDs and traces, the `dig` answers showing the stale window, and timestamps of when it started and recovered. Stabilizing destroys the crime scene — a rollback erases the broken deploy, a purge erases the stale entries — so grab the artifacts in the same motion. The discipline is: mitigate the harm, but never let the mitigation take the evidence with it. An incident you stabilized but can't explain is an incident you'll have again.

## See also

- [./tools.md](./tools.md) — the instrument panel: which tool answers which station's question, and what each can't tell you.
- [./concepts.md](./concepts.md) — the concepts ladder this playbook debugs against, station by station.
- [../dns/_index.md](../dns/_index.md) — the DNS station in depth: resolution, records, TTLs, and cut-overs.
- [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md) — the transport and encryption stations: handshakes, chains, multiplexing, and QUIC.
- [../caching/_index.md](../caching/_index.md) — freshness, validation, cache layers, and invalidation by replacement.
- [../browser-rendering-pipeline/_index.md](../browser-rendering-pipeline/_index.md) — the render station: DOM/CSSOM, blocking resources, layout, paint, composite.
- [../web-performance/_index.md](../web-performance/_index.md) — reading and fixing slowness across the whole keystroke-to-pixel path.
