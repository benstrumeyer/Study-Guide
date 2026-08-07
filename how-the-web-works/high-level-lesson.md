# How the Web Works, End to End: From Keystroke to Pixel

This is a single mental model of everything that happens when you press Enter in a browser: name resolution, connection setup, encryption, the HTTP exchange, caching, the wire protocol, and rendering. Ten levels, each adding one stage of the journey and depending on the vocabulary of the levels before it. By the end you'll be able to stand at any point in a request's life and say exactly what just happened, what happens next, and what could break — and you'll have a disciplined method for finding out which stage is actually guilty when something is "slow."

**How to use this lesson:** Read the levels in order — each one assumes the last. After each level, try explaining its "Prove it" challenge out loud before moving on; that's the actual skill, not the reading.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain the request/response loop and take apart a URL |
| 2 | Beginner | Name the five-stage pipeline (DNS→TCP→TLS→HTTP→render) and why we layer |
| 3 | Novice | Trace DNS resolution and reason about TTL-driven cache expiry |
| 4 | Novice | Narrate the TCP handshake and its round-trip cost |
| 5 | Intermediate | Explain TLS's three guarantees and diagnose certificate failures |
| 6 | Intermediate | Read HTTP methods, status codes, headers, and cookies as a stable contract |
| 7 | Advanced | Reason about freshness, validation, and multi-layer caching |
| 8 | Advanced | Explain HTTP/1.1 vs HTTP/2 vs HTTP/3, and head-of-line blocking |
| 9 | Expert | Trace the critical rendering path from bytes to pixels |
| 10 | Master | Bisect an opaque "it's slow" report station by station |

---

## Level 1 — The Request/Response Round Trip

**Capability:** Explain what happens when you press Enter; take a URL apart into its parts; understand that "one page" is really many requests.

**Cluster:** Clients, servers, URLs, and the basic exchange.

### Teaching

The web's entire foundation is one loop: a **client** (your browser, but also `curl`, a mobile app, or another server) asks, and a **server** answers. The server is passive — it never pushes content unless asked (ignore WebSockets/SSE for now). Client and server can be on the same machine or opposite sides of the planet; the protocol doesn't care about distance.

A **URL** is not one string but several glued parts, each with a distinct job:

- **scheme** (`https`) — which protocol to speak; determines the default port and whether the connection is encrypted.
- **host** (`shop.example.com`) — the domain name identifying the server. The browser can't connect to a name directly; it must resolve it to an IP first (that's Level 3).
- **port** (`:443`) — a number narrowing "this machine" to "this service on this machine." Defaults are silent: 80 for http, 443 for https.
- **path** (`/items`) — the specific resource within the server, interpreted however the server's application logic wants.
- **query string** (`?id=42`) — key-value parameters sent to the server. **Not hidden or private** — it shows up in address bars, browser history, server logs, and the `Referer` header sent to third parties. Never put secrets here.
- **fragment** (`#reviews`) — the only part that **never leaves the browser**. It's stripped before the request is sent; the server never sees it. It's a purely client-side instruction (scroll to an anchor, or route a single-page app view). A `#token` is not secure just because it's absent from server logs — it's still visible in the address bar and to page JavaScript.

An HTTP **request** is a method (`GET`), a path+query (no scheme, no host, no fragment), a version, and headers — most importantly `Host`, which lets one server IP host many different domains (virtual hosting). A **response** is a status line (`200 OK`), headers, and a body, with `Content-Type` telling the browser how to interpret the bytes.

The single biggest surprise for newcomers: **one page load is never one request.** The initial HTML is a manifest of references — `<link>`, `<script>`, `<img>` — and the browser fires a fresh request for every one it discovers. A news page might trigger 80–150 requests. This cascade is why request count, size, and ordering are the three levers of web performance: fewer requests means fewer round trips (each bounded by physical round-trip time), smaller responses transfer faster, and the right ordering gets critical content in front of the user sooner. None of this is a flaw — it's what lets each resource be cached, served from a CDN, and prioritized independently.

**Prove it:** Take a real URL apart into scheme/host/port/path/query/fragment; label which parts travel to the server and which stay in the browser; open a page's network panel and count how many separate requests one "page load" actually fired.

---

## Level 2 — Clients, Servers, and the Layered Journey

**Capability:** Name the five stages a request passes through, in order, and explain why we reason about networking in layers.

**Cluster:** The five-stage pipeline and why we think in layers.

### Teaching

Between pressing Enter and seeing pixels, a request marches through five fixed stages: **DNS** (turn the name into an address) → **TCP** (open a reliable pipe) → **TLS** (secure that pipe) → **HTTP exchange** (ask and answer) → **render** (bytes to pixels). You don't need the internals yet — just the order and the instinct that a failure lives at exactly one stage, never in a vague cloud called "the network."

We think in **layers** because no single piece of software could sanely handle wires, addressing, reliability, encryption, and page semantics all at once. Each layer provides a service to the layer above and trusts the layer below: HTTP rides on a secure channel, which rides on a reliable byte stream, which rides on packets, which ride on a physical link. This is **separation of concerns** — a durable design principle. Because of it, a failure "lives at exactly one stage": did DNS resolve? Did TCP connect? Did TLS complete? What status did HTTP return? Does it render? Each question eliminates or confirms a stage. This is a bisection strategy, and it's the seed of Level 10's whole method.

Two competing vocabularies name these layers. The **TCP/IP model** (how the internet actually works) has four layers: **link** (Ethernet/Wi-Fi, moving bits on one segment), **internet** (IP, routing packets across networks), **transport** (TCP/UDP, delivery between processes), **application** (HTTP, DNS, TLS — message meaning). The **OSI model** is a seven-layer teaching scaffold (Physical, Data Link, Network, Transport, Session, Presentation, Application) whose *numbers* persist in jargon — "Layer 7 load balancer" means application layer, "Layer 4" means transport, "Layer 3" means IP. Don't call HTTP "Layer 5"; don't treat layers as physical boxes in a rack — they're logical responsibilities your laptop's software implements end to end.

Each layer wraps the layer above's data in its own header — **encapsulation**. Your HTTP request is the **payload**; TCP wraps it in a segment (ports, sequence numbers); IP wraps that in a packet (source/destination IP); the link layer wraps that in a frame (MAC addresses). The receiving side strips each header in reverse. An IP router never parses HTTP; a TCP stack never understands HTML. This clean separation is what lets you swap HTTP/2 for HTTP/3 without touching TCP, or swap TCP for QUIC without touching HTTP semantics.

Finally: some stages are **once-per-page**, others are **per-resource**. On a **cold load** (first visit, empty caches), you pay DNS + TCP + TLS once for the HTML's origin, then reuse that connection for same-origin sub-resources — but pay the full cost again for each *new* origin (ads, fonts, analytics). On a **warm load** (revisit), DNS is cached, connections may be kept alive, TLS may resume, and cacheable assets are skipped entirely. Rendering (Stage 5) is not a network layer at all — it's local computation — but network and rendering interact: a render-blocking stylesheet on a slow CDN delays paint for a network reason, not a rendering-code reason.

**Prove it:** Draw the five-stage pipeline left to right, write one phrase under each stage saying what it's responsible for, and mark which stages are reused (not repeated) when the same page loads a second time.

---

## Level 3 — DNS: Turning a Name Into an Address

**Capability:** Trace resolution from browser cache through root/TLD/authoritative servers; explain TTL as the governor of "propagation."

**Cluster:** Hierarchical resolution, record types, caching, and TTLs.

### Teaching

Computers route by number; humans navigate by name. **DNS** is the distributed, hierarchical database that translates `shop.example.com` into an IP address. Resolution walks a chain of caches before ever hitting the network: browser cache → OS **stub resolver** cache → **recursive resolver** (your ISP's or a public one, e.g. 8.8.8.8/1.1.1.1). If all of those are cold, the recursive resolver does **iterative resolution**: it asks a **root server** ("who handles `.com`?"), gets an **NS record** referral to the **TLD server**, asks that ("who handles `example.com`?"), gets referred again to the **authoritative server**, and finally gets the real answer — an A or AAAA record plus a TTL. The stub resolver never talks to root/TLD directly; it just asks the recursive resolver for a complete answer (that's the "recursive" promise).

Four record types matter most: **A** (name→IPv4), **AAAA** (name→IPv6, "quad-A"), **CNAME** (alias — resolve this name by resolving *that* name instead; chains are followed until an A/AAAA is hit; a CNAME cannot legally sit at a **zone apex**, the bare domain itself, because the apex needs SOA/NS records — providers offer proprietary ALIAS/ANAME records that behave like a CNAME but resolve server-side), and **NS** (declares which servers are authoritative for a **zone**, a contiguous chunk of the DNS namespace one org administers). MX (mail) and TXT (free-form, used for SPF/DKIM/verification) exist but are out of scope here.

The concept that causes real production pain is the **TTL** — time to live, a lifetime in seconds attached to every record. Every resolver in the chain may cache the answer for that long. Crucially, **DNS does not "propagate" outward as a push** — there's no webhook, no invalidation signal. Changing a record only changes what the authoritative server answers to *future* queries; every cache already holding the old value keeps serving it until its own countdown hits zero. The word "propagation" is misleading because it implies a broadcast; the reality is a *pull* model where the rollout window is governed by the **TTL that was in effect before you made the change**, not the new one.

This produces an iron operational rule: **lower the TTL before a migration, not after**. If a TTL is 86400 seconds (a day) and you flip the IP right now, users whose caches just refreshed won't re-query for up to a day. The correct sequence: (1) lower the TTL well in advance (e.g., to 300s) without touching the value; (2) *wait* at least the old TTL's duration so every stale-TTL cache expires and re-fetches the now-short TTL; (3) verify across multiple resolvers; (4) only then flip the IP; (5) monitor; (6) restore the longer TTL once stable. Skipping step 2 — flipping the IP right after lowering the TTL — is the single most common migration mistake, because caches that grabbed the record *just before* your change are still counting down from the old, long TTL.

A mirror-image gotcha is **negative caching**: an NXDOMAIN ("no such name") or NODATA answer is also cached, for a duration set by the zone's SOA record. If you just added a new subdomain and some resolvers still say it doesn't exist, they cached the negative answer before you created it — you must wait out that negative TTL, there's no push-invalidation for this either.

**Prove it:** Use `dig` (and `dig +trace`, which bypasses caches and walks the hierarchy from root) to trace a name's full resolution path and read every TTL; write a short cut-over runbook for changing an A record with minimal downtime that explicitly calls out the lower-TTL-first step and explains why "propagation" is really just cache expiry.

---

## Level 4 — TCP: Building a Reliable Pipe

**Capability:** Narrate the handshake and teardown; explain flow/congestion control conceptually; distinguish "refused" from "timed out."

**Cluster:** Sockets, the handshake, reliability, and round-trip cost.

### Teaching

DNS gave us an address; now the browser needs an actual channel, and for the web that's almost always **TCP** — a reliable, ordered, connection-oriented byte stream. A **port** (0–65535) narrows delivery from "this machine" to "this service." A **socket** is an (IP, port) pair. A single connection is identified by the **four-tuple**: source IP, source port, destination IP, destination port — the client's port is chosen at random for each new connection, which is how one server holds thousands of simultaneous conversations without confusion.

TCP opens with the **three-way handshake**: client sends **SYN** (carrying an initial sequence number), server replies **SYN-ACK** (acknowledging the client's number, announcing its own), client sends **ACK**. Three messages because each direction needs independent confirmation — two would leave one side unverified. The connection is now "established," and only *after* the ACK completes can application data (the HTTP request) move. **This costs one full round-trip time (RTT) before a single byte of your app can travel** — burn that into memory, because it's the headline fact motivating everything about connection reuse, HTTP/2, and QUIC in later levels. On an 80ms-RTT connection, that's 80ms spent before HTTP even starts.

**Sequence numbers** and **acknowledgement numbers** let TCP detect loss (retransmit unacknowledged bytes), handle reordering (hold out-of-order segments until gaps fill), and discard duplicates — all invisibly to the application. But TCP delivers a **byte stream**, not messages: it makes zero promises about preserving your application's write boundaries. Every protocol built on TCP (HTTP included) must invent its own **framing** (length prefixes, delimiters, `Content-Length`) to know where one message ends and the next begins.

Two self-regulating mechanisms keep TCP polite: **flow control**, where the receiver advertises a **window** — how much buffer space it has left — so a fast sender can't drown a slow receiver; and **congestion control**, where the sender starts cautiously and backs off sharply on any sign of loss, ramping up again gradually (a sawtooth pattern). A brand-new connection therefore never claims full bandwidth immediately — which is one more reason short-lived, one-shot connections (like unreused HTTP/1.1 requests) underperform reused ones.

Teardown is a **FIN/ACK** exchange in each direction (often collapsed to look like three steps) — a graceful goodbye. **RST** is an abrupt one: sent when a process crashes, a port has nothing listening, or a firewall rejects the attempt. Distinguishing **connection refused** (fast failure, ~1 RTT, an RST came back — "I got there, nobody's home": wrong port, process not running, or firewall replying with RST) from **connection timed out** (slow failure, tens of seconds of silent retransmission — "I never got there, or the reply never came back": firewall silently dropping, routing failure, or host truly unreachable) is one of the most useful two-way splits in networking diagnosis.

**Prove it:** Narrate a TCP connection from SYN to teardown (via a state diagram or a real capture), count the round trips the handshake added, and explain what "connection refused" versus "connection timed out" each reveal about where the failure sits.

---

## Level 5 — TLS: Encryption, Identity, and the Handshake

**Cluster:** Confidentiality, integrity, authentication, certificates, and resumption.

### Teaching

A bare TCP pipe is readable and tamperable by anyone on the path. **TLS** wraps it to provide exactly three guarantees. **Confidentiality**: the payload is encrypted — an eavesdropper sees ciphertext only. **Integrity**: any tampering with the ciphertext is detected via an authenticated tag on every record, and the altered record is discarded. **Authentication**: you've verified the server actually controls the private key for the domain you typed, which defeats man-in-the-middle attacks. TLS says nothing about whether the site behind the padlock is honest — a phishing site can hold a perfectly valid certificate.

Two things remain visible to a network observer *despite* TLS: the destination **IP address** (routing requires it), and — until **Encrypted Client Hello (ECH)** becomes universal — the **SNI** (Server Name Indication) hostname, sent in plaintext in the very first handshake message so a single IP can host many certificates and the server knows which one to present.

The handshake, conceptually: **(1) Negotiation** — client sends a ClientHello with supported TLS versions, cipher suites, SNI, and a random nonce; server picks one version/suite and replies. **(2) Certificate & authentication** — server sends its leaf certificate (and intermediates, not the root); client verifies every signature up the **certificate chain** to a **root CA** already in its **trust store**, and checks the hostname against the leaf's **SAN** (Subject Alternative Name) list. **(3) Key exchange** — both sides derive a shared secret via ephemeral Diffie-Hellman (ECDHE) without ever transmitting the secret; "ephemeral" gives **forward secrecy** — even if the server's long-term private key leaks later, past sessions (which used discarded, one-time keys) stay safe. **(4) Symmetric bulk encryption begins** — asymmetric crypto is expensive and only used for the handshake; the actual data uses fast symmetric ciphers (AES-GCM, ChaCha20-Poly1305).

Why intermediates exist: root CA private keys are kept offline because a root compromise would poison the entire web's trust; intermediates do day-to-day signing so a compromise there has a smaller blast radius. **Session resumption** (TLS 1.3 session tickets, a pre-shared key from a prior handshake) skips the full handshake on reconnect, sometimes enabling 0-RTT data — though 0-RTT carries replay risk, so it's unsuitable for non-idempotent requests.

Five classic failure modes, each with a distinct fix: **(1) expired certificate** — check `notBefore`/`notAfter`, but also check the *client's* system clock, since a clock far in the future makes valid certs look expired. **(2) name mismatch** — the hostname isn't in the SAN list; fix by issuing a cert that covers it (wildcards cover exactly one subdomain level). **(3) incomplete chain** — server sent only the leaf, no intermediate; works in browsers that cache intermediates from prior visits, fails on fresh clients (curl, mobile apps) — fix server-side by serving the full chain. **(4) untrusted root** — often a self-signed cert or private internal CA not in the trust store; fix by installing the root or switching to a public CA. **(5) version/cipher mismatch** — client and server's supported sets don't intersect; fix by widening the server's supported range.

When a CDN or load balancer sits in front of your origin, **TLS terminates at that edge** — the edge decrypts, and a separate connection (possibly re-encrypted, possibly plain) carries traffic onward to origin. Inspecting the public hostname's certificate shows you the edge's cert, not the origin's; to see the origin's you must connect directly to its IP with the correct SNI.

**Prove it:** Inspect a live site's certificate chain and negotiated parameters with `openssl s_client` or `curl -v`, walk each handshake phase in plain English, diagnose three classic TLS errors from symptom to fix, and state where TLS terminates when the site sits behind a CDN.

---

## Level 6 — HTTP Semantics: Methods, Status, Headers, and Cookies

**Cluster:** The HTTP contract, status families, headers, and cookie-based sessions.

### Teaching

With a secure pipe up, the browser speaks HTTP — a **stable contract** that hasn't changed across wire versions (Level 8 changes only the envelope). Methods declare intent: **GET** (retrieve, no side effects) and **HEAD** (like GET, headers only) are **safe** — they can be cached, prefetched, retried freely. **PUT** (replace entirely), **DELETE** (remove), and **HEAD**/**OPTIONS** are **idempotent** — calling them N times equals calling once, so it's safe to retry them blindly after a network failure. **POST** (submit, server decides what happens) and **PATCH** (partial update) are neither safe nor idempotent — retrying a POST after a timeout risks a duplicate order or duplicate charge, which is exactly why browsers show "resubmit form?" warnings.

**Status codes**: the first digit is the family. **1xx** informational (rare in application code). **2xx** success — `200 OK`, `201 Created` (with a `Location` header), `204 No Content`, `206 Partial Content` (range requests). **3xx** redirection — `301`/`308` are *permanent* and get cached indefinitely by browsers (dangerous to get wrong, since un-ringing a bad 301 requires waiting out caches); `302`/`307` are temporary; historically 301/302 could silently downgrade a POST to a GET on redirect, while **307/308 guarantee the original method is preserved**; `304 Not Modified` is the conditional-request payoff, covered fully in Level 7. **4xx** client error — `400` malformed, `401` **not authenticated** ("I don't know who you are" — pairs with `WWW-Authenticate`), `403` **not authorized** (authenticated, but still no — confusing 401/403 causes login loops), `404` not found, `409` conflict, `429` rate-limited (often with `Retry-After`). **5xx** server error — `500` catch-all, `502` **bad gateway** (proxy got garbage from upstream), `503` **service unavailable** (backend unreachable/overloaded), `504` **gateway timeout** (upstream alive but too slow) — this 502/503/504 triad each points to a different diagnosis.

**Headers** carry most of HTTP's real behavior. Request side: `Host` (required for virtual hosting), `Accept`/`Accept-Encoding`/`Accept-Language` (content negotiation), `Authorization` (`Basic <base64>` or, far more common today, `Bearer <token>`), `User-Agent`. Response side: `Content-Type` (how to interpret the body), `Content-Length`, `Location` (redirect target or new-resource URL), `Cache-Control` (Level 7's whole subject), `Set-Cookie`. CORS headers (`Access-Control-Allow-Origin` etc.) govern whether cross-origin JavaScript may *read* a response — critically, **CORS is a browser-enforced policy, not a server security control**: the server still receives and processes the request regardless; CORS only decides whether browser JS gets to see the reply. A `curl` call or another server bypasses it entirely, so real access control still requires authentication and authorization.

HTTP is **stateless** by design (any server can handle any request, which is why it scales horizontally) — but virtually every app needs to remember "who you are," and the mechanism is the **cookie**: the server issues an opaque session token via `Set-Cookie`, the browser echoes it back via `Cookie` on every subsequent request to that origin. Because a stolen session cookie means full impersonation, the `Set-Cookie` attributes are security-critical: **Secure** (HTTPS only), **HttpOnly** (invisible to JavaScript, the primary XSS defense), **SameSite** (`Strict` never sent cross-site, `Lax` sent on top-level navigation only, `None` — must pair with `Secure` — sent everywhere, needed for third-party/embedded contexts), plus **Domain**/**Path** scoping and **Expires**/**Max-Age** (absent = session cookie, cleared on browser close).

**Prove it:** Given a raw HTTP response (status line + headers), predict exactly what the browser does next — follow a redirect, reuse a cache entry, install a cookie, block a cross-origin read — and for one status code write the precise rule for when a server should and shouldn't return it.

---

## Level 7 — Caching Semantics: Freshness, Validation, and the CDN

**Cluster:** Cache-Control, conditional requests, cache layers, and invalidation.

### Teaching

The fastest request is the one never sent. HTTP caching has two halves. **Freshness** lets a cache serve a stored response with zero contact to the origin, governed by `Cache-Control` directives: **max-age=N** (fresh for N seconds from generation — the `Age` header, added by intermediate caches, tells you how much of that lifetime is already spent in transit); **no-cache** (a commonly misread name — it does *not* mean "don't cache," it means "store it, but revalidate with the origin before every use"); **no-store** (never store anywhere — reserve for genuinely sensitive one-time data); **private** (only the end-user's browser may store it — critical for personalized responses, since a shared cache serving user A's data to user B is a real data leak) vs. **public** (shared caches may store it); **immutable** (skip revalidation entirely even on a manual reload — only ever safe paired with content-hashed URLs). The legacy **Expires** header (an absolute date, vulnerable to clock skew) is superseded by `max-age`; when both appear, `Cache-Control` wins.

**Validation** takes over once freshness expires: the cache sends a **conditional request** carrying a fingerprint — either an **ETag** (opaque version token, sent back as `If-None-Match`) or a **Last-Modified** date (sent back as `If-Modified-Since`). The origin replies `304 Not Modified` (headers only, no body) if unchanged, or a fresh `200` if not. A 304 saves the *body transfer* but not the round trip — worth a lot for a 2MB bundle, negligible for a 50-byte file.

These rules stack across independent layers, each running its own clock: **browser cache** (private, fastest possible hit — literally a disk read, no network at all), **proxy/shared caches** (corporate perimeters), and **CDN edge caches** (geographically distributed nodes serving many users each). A cache's lookup key is the URL plus whatever the **Vary** header names — `Vary: Accept-Encoding` stores separate gzip and plain copies so a client that can't decompress never gets served the wrong variant. Over-broad Vary (e.g. `Vary: User-Agent`, which has effectively unlimited distinct values in the wild) can destroy hit rate by fragmenting the cache into one entry per request.

Because every layer runs its own clock, **a deploy can leave different users on different versions simultaneously** — not a bug, exactly the behavior a long `max-age` asked for. If you deploy new JS at 2pm with `max-age=3600`, anyone whose browser cached the old file at 1:30 keeps it until 2:30; any CDN edge that cached it at 1:45 serves it to all its users until 2:45. The professional fix isn't shortening max-age (which forces constant revalidation, sacrificing the whole performance win) — it's **content-hashed filenames + long max-age**: `/assets/main.abc123.js` instead of `/assets/main.js`. When content changes, the hash changes, the URL changes, and the old cached entry becomes permanently correct and irrelevant simultaneously — nobody ever needs to invalidate it because nothing at that URL ever changes. This is **invalidation by replacement**, and it's why `Cache-Control: public, max-age=31536000, immutable` is completely safe on a hashed asset but dangerous on an un-hashed one. The HTML entry point itself can't be hashed (users must always request it by the same URL), so it should carry `no-cache` or a short max-age, ensuring it always points at the currently-correct hashed asset URLs even while those assets cache forever.

Explicit CDN **purge** exists as an emergency backstop but is not a reliable primary strategy — propagation across edge nodes is eventually consistent, and no purge touches a browser's private cache.

**Prove it:** Map a single asset's journey through browser, proxy, and CDN caches; for a sample response, state whether it's served fresh, revalidated with a 304, or refetched, and which header decided; design a content-hash-plus-long-max-age strategy that makes the next deploy invalidate cleanly with no manual purges.

---

## Level 8 — The Wire Versions: HTTP/1.1, HTTP/2, and HTTP/3 over QUIC

**Cluster:** Wire formats, multiplexing, head-of-line blocking, and QUIC.

### Teaching

HTTP's semantics (Level 6) never change; only the wire *encoding* evolves to attack latency. **HTTP/1.1** sends one response at a time per connection. **Keep-alive** (default today) reuses the TCP connection across requests, avoiding repeated handshakes, but responses must still return in the order requested — a slow response blocks everything queued behind it on that connection. This is **head-of-line (HOL) blocking at the connection/application level**. **Pipelining** (send multiple requests without waiting) was specified but essentially never deployed, because buggy intermediaries and the in-order-response constraint made it fragile. Browsers worked around HOL blocking by opening several parallel connections per origin (historically up to six) — expensive, since each pays its own TCP+TLS handshake and starts its own slow congestion-control ramp-up. **Domain sharding** (spreading assets across multiple hostnames to multiply that per-origin connection cap) was a further HTTP/1.1-era hack.

**HTTP/2** attacks the application-layer HOL problem directly with a **binary framing layer**: every message is chunked into frames tagged with a **stream identifier**, and frames from many streams interleave freely on one TCP connection — true **multiplexing**. A slow stream no longer blocks any other. **HPACK** header compression maintains a shared table so repeated headers (cookies, user-agent) shrink to small integer references instead of being resent in full every time. **Server push** (proactively sending resources the client hasn't asked for yet) was specified but has been largely abandoned in practice — the server can't see the client's cache state, so it often pushes bytes the browser already has; `103 Early Hints` has mostly replaced it as the preferred mechanism.

But HTTP/2's multiplexing still rides on **one ordered TCP byte stream** — and that's the residual bottleneck. If a single IP packet is lost, TCP can't deliver *anything* past the gap until it's retransmitted, so **every multiplexed stream freezes simultaneously**, even though logically they're independent. This is **TCP-layer head-of-line blocking**, and it means HTTP/2 can actually underperform HTTP/1.1's multiple-connections approach on lossy links (mobile, satellite) — under HTTP/1.1, a lost packet only stalls one of your six connections; under HTTP/2, it stalls all of them.

**HTTP/3** eliminates this by abandoning TCP entirely for **QUIC**, a transport built on UDP. Because TCP's wire behavior is deeply ossified into billions of middleboxes (routers, firewalls, NATs) that can't be updated in any reasonable timeframe, QUIC instead implements reliability, ordering, and congestion control itself in userspace atop thin, assumption-free UDP — letting browsers ship protocol improvements the same way they ship any other software update. QUIC's headline feature: **each stream is delivered and retransmitted independently**, so one lost packet stalls only its own stream while every other stream keeps flowing — true per-stream HOL-blocking elimination. QUIC also **folds TLS 1.3 into its own handshake**, cutting a cold connection's setup cost to one round trip (zero with session resumption, meaning application data can ride the very first packet). Finally, QUIC identifies connections by an opaque **connection ID** rather than the TCP four-tuple, enabling **connection migration**: a phone switching from Wi-Fi to cellular keeps the same QUIC connection alive with no renegotiation, because the connection ID — not the IP address — is what's tracked.

Version negotiation happens two ways. **ALPN** (Application-Layer Protocol Negotiation, a TLS extension) lets the client advertise supported protocols (`h2`, `http/1.1`) during the TLS handshake so the server picks one before the handshake even finishes. HTTP/3 has a bootstrapping problem — a client can't know a server supports QUIC until *after* connecting over TCP — solved by **Alt-Svc**: the server's response over HTTP/1.1 or HTTP/2 includes an `Alt-Svc` header advertising HTTP/3 availability, after which the client races a QUIC connection against future requests and prefers whichever succeeds. This is why a browser's network panel often shows the first request to an origin as `h2` and later requests as `h3` — that's the Alt-Svc race playing out normally, not a bug.

**Prove it:** Diagram the same multi-asset page load over HTTP/1.1, HTTP/2, and HTTP/3, marking exactly where head-of-line blocking occurs in each (connection-level, TCP-level, eliminated); explain what HTTP/3's move to QUIC-over-UDP changes and what it leaves the same; identify how a connection's version gets negotiated.

---

## Level 9 — The Critical Rendering Path: From Bytes to Pixels

**Cluster:** DOM/CSSOM, blocking resources, layout/paint/composite, and metrics.

### Teaching

Bytes have arrived; now the browser must turn them into something visible, and this pipeline is where much of perceived performance is won or lost. The **tokenizer** reads raw HTML bytes and emits typed tokens (open tag, text, close tag); the tree-builder consumes these to construct the **DOM** — a live tree JavaScript can mutate at any time. In parallel, every `<link rel="stylesheet">` and `<style>` block is parsed into the **CSSOM**, a parallel tree of cascaded, computed styles. The two combine into a **render tree** — only the elements that will actually be painted (`display:none` elements are excluded; `visibility:hidden` elements are included but not drawn, since they still occupy space).

Two facts dominate the early page-load experience. **CSS is render-blocking**: the browser refuses to paint anything until the CSSOM is complete, because painting unstyled content first would flash ugly, unstyled markup and then visibly jump once styles applied (Flash of Unstyled Content) — so it deliberately waits, meaning a slow or huge CSS file can hold the entire page blank. A plain `<script>` is **parser-blocking**: encountering one halts the HTML parser completely until the script is fetched and executed, because JavaScript could call `document.write()` and inject content mid-stream, so the browser plays it safe. Two attributes escape this: **`async`** (fetch in parallel, execute the instant it arrives — execution order across multiple async scripts is *not* guaranteed) and **`defer`** (fetch in parallel, execute only after parsing completes, in document order — the right choice for most application scripts). A secondary, lightweight **preload scanner** runs concurrently with the main parser even while it's blocked, scanning ahead in the raw bytes to discover and start fetching images/CSS/scripts early — but it can't see resources JavaScript injects dynamically, since it only reads the original HTML bytes, not the live DOM. The browser also assigns each discovered resource a **resource priority**, which developers can influence with `<link rel="preload" as="...">` (fetch something at high priority before it'd normally be discovered), `<link rel="preconnect">` (open the TCP+TLS connection to a third-party origin early), and the `fetchpriority` attribute.

Once a render tree exists, three genuinely distinct steps run, and knowing they're distinct is what lets you fix the correct one. **Layout** (aka **reflow** when re-triggered after initial paint) computes exact position and size for every box — expensive because geometry cascades: a child's height can affect a parent's, which can shift a sibling. **Paint** fills in actual pixels — colors, text, shadows — for each box in the render tree; conceptually a two-stage process (issue drawing commands, then rasterize them), which lets unchanged layers' pixel buffers be cached. **Composite** assembles painted layers (cached pixel buffers) into the final on-screen image, and on modern browsers this step runs on the **GPU** via the **compositor** — which is precisely why `transform` and `opacity` changes can animate at 60fps even while the main thread is busy: they're pure compositor operations, touching neither layout nor paint. Properties like `width`, `height`, `top`, `left` instead force layout to re-run (potentially through the whole document) and then repaint — doing that 60 times a second on a complex page produces **jank**, visible stutter from missing the ~16ms frame budget.

These mechanics map directly onto the metrics teams watch: **First Contentful Paint (FCP)** — when anything first appears, killed by render-blocking CSS or parser-blocking scripts; **Largest Contentful Paint (LCP)** — when the largest visible element renders, killed by slow transfers or late resource discovery; **Interaction to Next Paint (INP)** — how fast the page responds to input, killed by long main-thread JavaScript tasks; **Cumulative Layout Shift (CLS)** — how much visible content jumps unexpectedly, caused by images/embeds/ads with no reserved dimensions, or web fonts flashing in late.

**Prove it:** For a slow page, identify which rendering-path stage is the bottleneck purely from the symptom — blank screen (blocking resources), late text (font/CSS delivery), janky scroll (layout-forcing work), shifting layout (unreserved space) — explain the mechanism, and propose the one targeted fix (defer a script, inline critical CSS, reserve image dimensions).

---

## Level 10 — End-to-End: Owning the Whole Path from Keystroke to Pixel

**Cluster:** Layer-by-layer triage, instrument selection, and observable design.

### Teaching

Every prior level becomes one station on a single chain: keystroke → DNS → TCP → TLS → HTTP exchange and caching → wire version → rendering path → pixels. Mastery means refusing "the site is slow" as a diagnosis — that phrase collapses a dozen distinct problems (slow to first byte? slow to LCP? slow only on mobile? only from one region? only since a deploy?) into one useless word. The first move on any performance report is converting it into a specific metric, a specific affected population, and a specific time window: "P95 LCP jumped from 1.8s to 4.2s for Southeast Asia users starting 14:30 UTC" is diagnosable; "it feels laggy" is not.

The method is **hypothesis-driven, bisecting debugging**: at each station, ask "could the symptom plausibly originate here?" and "what single measurement would confirm or kill this hypothesis?" — gather exactly that evidence, then move on. Never change two things at once; you'll never know which fix actually worked. Walk the stations *in order*, and stop at the first flagged one rather than running every instrument at once.

Instruments map cleanly onto stations. **`dig`** (querying from multiple resolvers/regions, since a stale record in one location is invisible from another) confirms DNS resolution and TTLs. **`curl -v`** shows raw TCP-connect timing, the TLS handshake summary (version, cipher, cert), and the raw HTTP request/response — without any browser overhead, prefetching, or caching to muddy the read. A **TLS inspector** (`openssl s_client`) dumps the full certificate chain and verifies it against the trust store when a cert failure is suspected. The browser's **network panel and waterfall** show every request's phases (DNS, TCP, TLS, waiting/TTFB, download), cache status (memory/disk cache vs. real fetch), and negotiated protocol version. The **performance panel** records main-thread and GPU activity — JavaScript execution, layout, paint, compositor frames — and is the instrument to reach for specifically when network fetches are fast but the page still feels slow to render, since a fast network response is necessary but not sufficient for a fast page.

"Slow for some users" should immediately trigger a **geography hypothesis**: latency is fundamentally bounded by the speed of light, so a user far from your CDN's nearest edge pays that round trip on every cache miss (and every request, if nothing is cached there). Beyond geography, "some users" also implicates differing DNS resolver cache states, different negotiated wire versions (older clients or corporate proxies stuck on HTTP/1.1), and wildly different device CPU/GPU capability for the rendering path. The fix is to segment: use real user monitoring (RUM) data cut by region/device/connection rather than trusting a single measurement from your own laptop as a proxy for global behavior.

The other half of mastery is designing so the *next* failure is self-evident rather than mysterious: TTLs chosen deliberately for your operational cadence; every response carrying an intentional `Cache-Control` (not a framework default nobody thought about); cache-hit/miss ratios logged at the edge separately from origin, with `X-Cache`/`CF-Cache-Status`-style headers visible to any engineer with curl; a **request ID** (correlation ID) attached at the edge and propagated through every downstream call and log line, so a slow request in a HAR file can be joined directly to the exact server-side trace that explains it; and browser-side Navigation Timing / Core Web Vitals monitoring segmented by device and region rather than a single synthetic canary. An opaque path is a debugging trap; a well-instrumented one debugs itself.

**Prove it:** Take an opaque "it's slow for some users" report and write the full keystroke-to-pixel runbook — station by station, instrument by instrument — forming a hypothesis at each and naming the evidence that settles it; end with the two or three most likely root causes ranked by probability, and the one architectural/observability change that would make the same failure self-evident next time.

---

## Glossary

- **A record** — DNS record mapping a hostname to an IPv4 address.
- **AAAA record** — DNS record mapping a hostname to an IPv6 address.
- **ACK** — TCP flag acknowledging receipt of data up to a given sequence number.
- **Age header** — Response header a cache adds stating how many seconds old its copy is; subtract from max-age for remaining freshness.
- **ALPN** — TLS extension letting client/server negotiate the application protocol (h2, h3, http/1.1) during the handshake.
- **Alt-Svc** — Header advertising an alternative endpoint (typically HTTP/3) the client may try for future requests.
- **application layer** — Topmost network layer; HTTP, DNS, TLS define message meaning here.
- **async attribute** — Script attribute: fetch in parallel with parsing, execute immediately on arrival; order across scripts not guaranteed.
- **asymmetric encryption** — Public/private key pair scheme; used in TLS key exchange.
- **authentication** — Verifying identity; in TLS, the server proves it controls its certificate's private key.
- **Authorization header** — Request header carrying credentials, e.g. `Bearer <token>`.
- **binary framing** — HTTP/2's encoding of messages as tagged binary frames, enabling multiplexing.
- **byte stream** — TCP's delivery model: ordered bytes with no inherent message boundaries.
- **cache** — A store that serves a saved response without re-fetching from origin.
- **cache busting** — Changing a resource's URL (typically via content hash) so clients fetch fresh content.
- **cache hit / miss** — Whether a cache lookup finds (hit) or fails to find (miss) a usable stored response.
- **cache key** — The lookup identity for a cached response: URL plus any `Vary`-named headers.
- **Cache-Control** — Header carrying caching directives (max-age, no-cache, no-store, private/public, immutable).
- **certificate / certificate authority / certificate chain** — A cert binds a public key to a domain, signed by a CA; the chain runs leaf → intermediate → trusted root.
- **cipher suite** — Named bundle of key-exchange, encryption, and MAC algorithms negotiated in TLS.
- **client / server** — The party that initiates a request vs. the party that answers it.
- **CNAME** — DNS alias record; cannot sit at a zone apex.
- **composite / compositor** — Final rendering step assembling painted layers (often on GPU); transform/opacity animate here cheaply.
- **conditional request** — Request carrying ETag/Last-Modified asking "has this changed?"; answered with 304 if not.
- **confidentiality / integrity** — TLS guarantees: data unreadable to eavesdroppers; tampering detectable.
- **congestion control / flow control** — TCP mechanisms limiting sender rate to what the network (congestion) or receiver (flow, via its window) can absorb.
- **connection ID / connection migration** — QUIC's identifier independent of IP/port, allowing a connection to survive a network change.
- **content hash** — Digest of a file's bytes embedded in its filename/URL; changes exactly when content changes.
- **cookie / Set-Cookie** — Token mechanism layering sessions on top of stateless HTTP.
- **CORS / same-origin policy / origin** — Browser-enforced rule restricting cross-origin JS reads; origin = scheme+host+port.
- **CSSOM** — Parsed-CSS tree, parallel to the DOM; must be complete before paint.
- **defer attribute** — Script attribute: fetch in parallel, execute after parsing completes, in document order.
- **DNS** — Distributed hierarchical system translating hostnames to IP addresses.
- **DOM** — Browser's tree representation of parsed HTML.
- **encapsulation** — Each network layer wrapping the layer above's data in its own header.
- **ETag / If-None-Match** — Opaque version token and the conditional-request header that carries it back.
- **fetchpriority** — Attribute nudging a resource's fetch priority up or down.
- **forward secrecy** — Property where compromising a long-term key doesn't expose past sessions, thanks to ephemeral per-session keys.
- **four-tuple** — (client IP, client port, server IP, server port) identifying a TCP connection.
- **fragment** — URL portion after `#`; never sent to the server.
- **head-of-line blocking** — One stalled item blocking everything behind it; occurs at the connection level (HTTP/1.1), TCP level (HTTP/2), or is eliminated (HTTP/3/QUIC).
- **HPACK / QPACK** — Header-compression schemes for HTTP/2 and HTTP/3 respectively.
- **HTTP/1.1, HTTP/2, HTTP/3** — Successive wire encodings of the same stable HTTP semantics.
- **HttpOnly** — Cookie attribute hiding it from JavaScript.
- **idempotent** — A method where repeating it N times equals doing it once (GET, HEAD, PUT, DELETE, OPTIONS).
- **immutable** — Cache-Control directive skipping revalidation entirely; safe only with content-hashed URLs.
- **jank** — Visible stutter from missed frame budget, usually from layout/paint forced during animation.
- **keep-alive** — HTTP/1.1's default connection reuse across requests.
- **key exchange** — TLS phase deriving a shared secret without transmitting it.
- **largest/first contentful paint (LCP/FCP)** — Core rendering-performance metrics.
- **layer** — A logical, bounded networking responsibility (link, internet, transport, application in TCP/IP; seven in OSI).
- **layout / reflow** — Computing element geometry; expensive, can cascade through the document.
- **max-age** — Cache-Control directive: seconds of freshness from generation.
- **method / safe method** — HTTP verb; "safe" means no server-side side effects (GET, HEAD).
- **multiplexing** — Interleaving many independent streams over one connection (HTTP/2, HTTP/3).
- **negative caching** — Caching of NXDOMAIN/NODATA "doesn't exist" answers.
- **no-cache / no-store** — Cache-Control directives: revalidate-before-use vs. never-store.
- **NS record** — DNS record declaring a zone's authoritative servers.
- **paint** — Rendering step filling in pixels for each box.
- **parser-blocking / render-blocking** — A synchronous script halts parsing; CSS halts painting.
- **port / socket** — A service identifier on a machine; a socket is an (IP, port) pair.
- **preload scanner** — Secondary parser discovering resources ahead of the blocked main parser.
- **private / public** — Cache-Control directives restricting storage to browser-only vs. permitting shared caches.
- **propagation** — Misleading term for DNS change visibility; really governed by TTL-driven cache expiry, a pull not a push.
- **QUIC** — UDP-based transport underlying HTTP/3; per-stream reliability, folded-in TLS 1.3, connection migration.
- **redirect** — 3xx response naming a new URL via `Location`; 301/308 permanent (308 preserves method), 302/307 temporary (307 preserves method).
- **RST** — TCP flag for abrupt, ungraceful connection termination.
- **RTT (round-trip time)** — Time for a message to cross and its acknowledgement to return; the base unit of network latency cost.
- **SameSite** — Cookie attribute controlling cross-site send behavior (Strict/Lax/None).
- **SAN (Subject Alternative Name)** — Certificate field listing the hostnames it covers.
- **Secure attribute** — Cookie attribute restricting it to HTTPS.
- **SNI (Server Name Indication)** — TLS extension sending the target hostname in plaintext during handshake.
- **status code** — 3-digit HTTP response code; first digit is the family (1xx–5xx).
- **stream** — A virtual, independent channel multiplexed within an HTTP/2 or HTTP/3 connection.
- **SYN / SYN-ACK** — TCP handshake flags initiating and acknowledging a connection.
- **TCP** — Reliable, ordered, connection-oriented transport protocol.
- **TLD (Top-Level Domain)** — Rightmost domain label (.com, .org); has its own tier of DNS servers.
- **TLS / TLS termination** — Protocol providing confidentiality/integrity/authentication over TCP; termination is the point (often a CDN edge) where encryption ends.
- **TTFB (time to first byte)** — Elapsed time from request sent to first response byte received.
- **TTL (time to live)** — Seconds a DNS record (or cached response) may be used before re-checking.
- **UDP** — Connectionless, unreliable transport; the substrate QUIC builds reliability atop.
- **URL** — scheme + host + optional port + path + optional query + optional fragment.
- **validation / revalidation** — Confirming with origin whether a stale cached copy is still current.
- **Vary** — Header extending the cache key by named request headers (e.g. Accept-Encoding).
- **window** — TCP's flow-control (receiver buffer) or congestion-control (network capacity estimate) throttle.
- **zone** — A contiguous, independently administered portion of the DNS namespace.
