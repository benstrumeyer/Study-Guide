# Lesson 2 — Clients, Servers, and the Layered Journey

> **Every request is a relay race**: your browser hands a baton through five distinct stages — DNS, TCP, TLS, HTTP, and rendering — and each stage hands it to the next without knowing the others' internal business.

**Tier:** Beginner  ·  **Lesson handle:** A left-to-right diagram of the five-stage pipeline with a one-phrase responsibility under each stage and the reused-vs-repeated stages marked.

---

## Intuition

Imagine you want to send a letter to someone you've never written to before. You sit down and write it — that's the content, the thing you actually care about. But writing the letter is only one small act in a much longer journey.

Before it can travel anywhere, you need an address. You look the person up in a directory, find their street address, and write it on the envelope. Then you seal the envelope — both to keep the contents private and to make it tamper-evident; if someone opens it, you'll know. Now you hand it to a postal carrier. That carrier doesn't read your letter. They look at the address, figure out which sorting facility it should go to, and drop it in the right bin. From there it rides trucks and planes — handed off between postal systems — until another carrier pulls it from a mailbox and walks it to the right door. Finally, the recipient opens the envelope and reads the words you wrote.

Every one of those handlers trusts the others to do their job. You didn't drive the truck. The truck driver didn't read your letter. The sorting machine didn't care what you wrote; it only cared about the ZIP code. Each part of the system focuses on exactly one responsibility and exposes a simple interface to the parts around it.

When your browser loads a web page, it works exactly the same way — just faster, and with five clearly named stations instead of a postal chain.

1. **DNS** is the directory lookup. Your browser knows the name `example.com` but computers route by number. DNS turns the name into an IP address — the numerical "street address" of the server.
2. **TCP** is the postal infrastructure. It opens a reliable two-way channel between your machine and the server — a pipe that guarantees bytes arrive in order and nothing is silently lost.
3. **TLS** is sealing the envelope. It encrypts the contents and verifies you're talking to the real server, not an impostor who intercepted the connection.
4. **HTTP** is the letter itself. Your browser asks for a specific resource (a page, an image, a script) and the server answers — status, headers, body.
5. **Rendering** is opening the envelope and reading. The browser takes the raw bytes it received and turns them into the pixels you see.

The reason this lesson exists — before any of the deeper rungs — is to hand you the map. Every later lesson expands one of these five stages. Without the map, each deep-dive feels like an isolated fact. With the map, every new detail clicks into a slot you already have reserved.

---

## What's actually happening

### The five stages in order

Let's walk through what actually happens from the moment you press Enter on `https://example.com/articles/intro` to the moment pixels appear on screen. We will keep each stage brief here — every later rung in this guide exists to expand one of them — but the sequence matters and is worth knowing cold.

**Stage 1 — Resolve the name (DNS)**

Your browser does not know where `example.com` lives. It knows a name. Names are for humans; routers work with numbers (IP addresses). The first thing the browser does is ask the DNS system: "what is the IP address for `example.com`?"

This lookup goes through a small chain: your machine checks its own cache first, then asks a local resolver (often your router or your ISP), which in turn may walk up a hierarchy of authoritative servers if it doesn't already know the answer. At the end, your browser has a number — say `93.184.216.34` — and a TTL telling it how long to trust that answer before asking again.

This entire step happens before a single byte of the page is requested. If DNS is broken, you get no further.

**Stage 2 — Open a connection (TCP)**

With an IP address in hand, the browser asks the operating system to open a TCP connection to that address on port 443 (for HTTPS). The OS sends a SYN packet to the server, the server sends back a SYN-ACK, the browser sends an ACK — three messages, one round trip — and now there is a reliable, ordered, bidirectional byte stream between the two machines.

This is called the three-way handshake. It exists because TCP's job is to make an unreliable network look reliable. The handshake establishes that both sides are reachable and synchronizes the counters both sides will use to track which bytes have been delivered.

**Stage 3 — Secure it (TLS)**

Once the TCP connection exists, the browser and server immediately run a TLS handshake on top of it. TLS does three things: it encrypts the traffic so nobody snooping on the wire can read it, it authenticates the server (the server presents a certificate proving it really is `example.com`, signed by a certificate authority your browser trusts), and it establishes an integrity guarantee so that tampering is detected.

Only after TLS completes does your browser send the actual HTTP request. Before that point, it has done two round trips (TCP handshake + TLS handshake) and hasn't asked for a single byte of content yet. On a cold load to a server you've never visited, that latency is real.

**Stage 4 — Exchange HTTP**

Now the browser sends an HTTP request:

```
GET /articles/intro HTTP/1.1
Host: example.com
Accept: text/html
```

The server processes this and responds with a status code, headers, and a body:

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 14327

<!DOCTYPE html>...
```

That first response is just the HTML document. The browser parses it and discovers it needs additional resources — a stylesheet, several scripts, images, fonts. Each of those is a sub-resource. For each one, the browser may need to resolve another DNS name (if the resource is on a different origin), or it may be able to reuse the existing TCP+TLS connection (if it's on the same server).

**Stage 5 — Render to pixels**

The browser parses the HTML into a tree structure (the DOM), parses the CSS into another tree (the CSSOM), merges them into a render tree, calculates where every element sits on screen (layout), determines what color each pixel should be (paint), and sends layers to the GPU to be composited into the final image you see. This process is entirely local — the network is done. But it can still be slow if, for example, a script blocks parsing or a web font hasn't loaded yet.

```mermaid
sequenceDiagram
    participant Browser
    participant Resolver as DNS Resolver
    participant Server as example.com
    Browser->>Resolver: Resolve example.com
    Resolver-->>Browser: 93.184.216.34, TTL 300
    Browser->>Server: SYN
    Server-->>Browser: SYN-ACK
    Browser->>Server: ACK
    Browser->>Server: ClientHello
    Server-->>Browser: ServerHello, certificate
    Browser->>Server: GET /articles/intro
    Server-->>Browser: 200 OK, HTML body
    Note over Browser: Parse, layout, paint, composite
```
*DNS, the TCP handshake, and the TLS handshake all complete before the first HTTP byte moves; rendering happens entirely after the network is done.*

---

### Why we reason in layers

The five-stage pipeline is not an arbitrary grouping. It reflects a design principle called **separation of concerns**, and it is the reason networking has been so durable and composable for decades.

Each layer provides a specific service to the layer above it, using the service of the layer below it, and communicating with its peer on the far side. HTTP does not know or care whether the TCP connection underneath it runs over a fiber optic cable in a data center or a cellular radio in a moving car. HTTP behaves the same either way because TCP provides the same abstraction — a reliable ordered byte stream — regardless of what carries it physically. TCP does not know or care whether HTTP is sending HTML or video or JSON. TCP sees bytes.

This means each layer can be improved, replaced, or debugged independently. When HTTP/2 wanted to add multiplexing (sending many requests over one connection), it did that inside the HTTP layer without touching TCP. When engineers eventually replaced TCP with QUIC for HTTP/3, HTTP's semantics didn't change — only the transport layer changed underneath it.

For you as a developer, this has a practical payoff: **a failure lives at exactly one stage**. When a page doesn't load, you are not staring at a vague cloud called "the network is down." You can ask: did DNS resolve? Did the TCP connection open? Did TLS complete? Did the server return a 5xx? Did the browser throw a render error? Each question eliminates or confirms one stage. The layers give you a bisection strategy.

---

### The two models: TCP/IP and OSI

You will encounter two different ways of naming the layers, and conflating them causes real confusion.

**The TCP/IP model** (also called the Internet model) is how the internet actually works. It has four layers:

| Layer | Responsibility | Example protocols |
|---|---|---|
| **Application** | The content and semantics of the conversation | HTTP, DNS, TLS (at this level of abstraction) |
| **Transport** | Reliable (or fast) delivery between two processes | TCP, UDP |
| **Internet** | Routing packets across networks to the right machine | IP |
| **Link** | Moving bits across one physical network segment | Ethernet, Wi-Fi |

**The OSI model** (Open Systems Interconnection) is a teaching scaffold developed in the 1980s that has seven layers. It breaks the TCP/IP application layer into three pieces (Application, Presentation, Session) and the link layer into two (Data Link, Physical). You will see OSI layer numbers constantly in documentation, certifications, and vendor marketing — "Layer 7 load balancer," "Layer 3 switch," "Layer 4 firewall." These are OSI numbers.

The key thing to know: **OSI layer numbers, TCP/IP layer names**. When someone says "Layer 7," they mean the application layer — HTTP. When someone says "Layer 4," they mean the transport layer — TCP or UDP. When someone says "Layer 3," they mean the internet/network layer — IP. Nobody actually implements seven discrete layers in their code; the OSI model is a vocabulary, not an engineering blueprint.

Do not mix up the two models by, say, calling HTTP "Layer 5" or treating OSI's seven layers as seven distinct machines in a rack. They are logical responsibilities, and in practice they overlap and blur at the edges.

---

### Encapsulation: wrapping the payload

When your browser sends an HTTP request, what actually travels on the wire is not just the HTTP bytes. Each layer wraps the data from the layer above in its own **header** — a small block of metadata that tells that layer's peer at the other end what to do.

- Your HTTP request is the **payload**: the actual content someone cares about.
- TCP wraps it in a **TCP segment** with source and destination ports, sequence numbers, and flags.
- IP wraps that segment in an **IP packet** with source and destination IP addresses.
- The link layer wraps that packet in a **frame** with MAC addresses for the local network hop.

At the far end, the process runs in reverse. The network card strips the frame header and hands the IP packet to the OS. The OS strips the IP header and hands the TCP segment to the right process (based on the port). The process (your web server) strips the TCP header and reads the HTTP bytes.

This is encapsulation. Each layer neither knows nor cares what is inside the payload it is wrapping — it only looks at its own header. An IP router looks at the IP destination address and forwards the packet. It does not parse HTTP. A TCP stack reassembles segments into a stream; it does not understand HTML. This clean separation is what makes the internet composable: you can swap HTTP for a different application protocol and every layer below it stays the same.

---

### Once-per-page vs. per-resource

One of the most practically important things to understand about the pipeline is which stages happen once per page load versus which stages repeat for every sub-resource.

On a **cold load** — visiting a server for the first time, with empty caches — you pay the full price:

1. DNS lookup for the HTML document's origin
2. TCP handshake
3. TLS handshake
4. HTTP request/response for the HTML
5. Parse HTML, discover sub-resources
6. For each sub-resource on the same origin: reuse the existing connection, send another HTTP request
7. For each sub-resource on a different origin: DNS lookup + TCP handshake + TLS handshake + HTTP request

That means a page that loads resources from five different origins (common for ads, analytics, CDNs, and font services) could be paying the DNS + TCP + TLS cost five separate times, in parallel or in sequence. This is exactly why connection reuse, connection pooling, and keeping sub-resources on as few origins as possible matter to performance.

On a **warm load** — revisiting a page you've loaded before — most of this is free:

- DNS answers are cached (until TTL expires)
- TCP connections may be kept alive from the previous visit
- TLS sessions can be resumed without a full handshake
- Resources with long cache lifetimes don't need to be fetched again at all

The spectrum from cold to warm explains why "first visit" performance is always harder than "returning visitor" performance — and why performance work often focuses disproportionately on reducing the cost of those cold-path steps.

---

### A note on where rendering sits

Rendering — Stage 5 — is not a network layer at all. It is local computation in the browser. But it belongs in this map for two reasons.

First, the boundary matters. Network problems can disguise themselves as rendering problems if you don't know where the network ends. If the page is blank, you need to know whether that's because the HTML never arrived (network/server problem) or because it arrived but JavaScript threw an error before painting anything (rendering/code problem). The stages give you a place to look.

Second, network and rendering are coupled in subtle ways. A render-blocking stylesheet that lives on a slow CDN delays rendering because of a network stage (the CSS fetch), not because of anything wrong with the rendering code. You will not understand why a page is slow if you think of "network" and "rendering" as completely separate worlds. They interact. But they are still distinct stages, and the interaction always flows in one direction: network stages deliver content, rendering consumes it.

---

## The workflow (copy this)

When you encounter a page load problem — or just want to reason clearly about what a browser does — walk through the five stages in order. For each stage, ask: did this stage complete successfully? If no, stop here; this is the problem. If yes, move to the next stage.

**Step 1 — Check DNS resolution**
Open your browser's network panel or run `nslookup example.com` / `dig example.com` in a terminal. Did you get an IP address back? If the name doesn't resolve, everything stops here. The server's existence is unknown to the client. Note the TTL — it tells you how long this answer is cached.

**Step 2 — Check TCP connectivity**
If DNS resolved, can you reach the IP on the right port? You can test this with `curl -v` or by watching the network panel for whether a connection was established. A connection refused or timeout lives at this stage. Note: this is also where firewall rules and routing failures show up.

**Step 3 — Check TLS**
If TCP connected, did TLS complete? A certificate error, an expired cert, a hostname mismatch — these are TLS failures, not HTTP failures. Your browser will show a specific error page (the padlock with a red X, or ERR_CERT_COMMON_NAME_INVALID, etc.) before any HTTP content is shown. `curl -v` will also show you the TLS handshake steps.

**Step 4 — Check the HTTP response**
If TLS completed, what did the server return? Look at the status code. 200 means OK. 404 means the resource doesn't exist at that path. 500 means the server crashed. 301/302 means you're being redirected — follow the chain. The status code tells you who is responsible: 4xx means the client sent something the server didn't like; 5xx means the server failed on its own.

**Step 5 — Check rendering**
If the response came back with a 200 and a body, does it render? Open the browser console. Are there JavaScript errors? Are there sub-resources that failed to load (red entries in the network panel)? Is something blocking the render (a synchronous script, a render-blocking stylesheet)?

At each stage, you are either confirming success and moving forward, or naming the exact stage where the failure sits. "The network is down" is not a diagnosis. "DNS resolution is failing for api.example.com but resolving correctly for www.example.com" is a diagnosis.

---

## Produce the artifact

Your deliverable for this lesson is a hand-drawn or text-based left-to-right diagram of the five-stage pipeline. It should show:

1. The five stages in order with a one-phrase responsibility beneath each
2. Which stages are once-per-page vs. potentially-per-resource
3. Which stages are part of the network vs. local browser work

Copy this template and fill it in by hand or in a text file:

```
COLD LOAD — five-stage pipeline (left to right)

  CLIENT                                                        SERVER
  |                                                                 |
  |  [1. DNS]       [2. TCP]       [3. TLS]      [4. HTTP]         |
  |  "resolve       "open a        "seal the     "ask + answer"    |
  |   the name"      connection"    channel"                       |
  |                                                                 |
  |               <- NETWORK STAGES (remote round trips) ->        |
  |                                                                 |
  |  [5. RENDER]                                                    |
  |  "bytes to pixels" (local — no network)                        |
  |                                                                 |

ONCE PER PAGE LOAD (for first origin):     DNS + TCP + TLS
REPEATED PER SUB-RESOURCE (same origin):   HTTP only (connection reused)
REPEATED PER NEW ORIGIN:                   DNS + TCP + TLS + HTTP

COLD LOAD: all five stages fresh
WARM LOAD: DNS cached, TCP/TLS reused or resumed, cached assets skipped
```

When you can draw this from memory — without the template — and accurately label which stages repeat and which don't, you have the mental model this lesson is building toward.

---

## Pitfalls

**Pitfall 1: "The network is down" as a diagnosis**

The tell: You (or a colleague, or a ticket) describe a loading problem as "the network is broken" or "it's a network issue" without naming which stage failed.

Fix: "The network" is not a single thing — it is five stages, each independently fallible. Before calling something a network issue, walk the pipeline. Did DNS resolve? Did TCP connect? Did TLS complete? Did the server respond? Each of these has different causes and different owners. "DNS is not resolving for api.example.com" is actionable; "the network is down" is not.

---

**Pitfall 2: Thinking rendering is part of the network**

The tell: You assume that a blank page means the server returned nothing, or that a JavaScript error "on the network" caused the page to be empty.

Fix: Once the HTTP response body arrives, the network is done. Everything after that is local browser work. A blank page after a 200 response is a rendering failure — usually a JavaScript crash, a missing stylesheet, or a script that cleared the DOM. Check the browser console, not the network panel, for these.

---

**Pitfall 3: Assuming every request re-does DNS and the TCP/TLS handshake**

The tell: You're confused about why loading fifty images from the same CDN origin doesn't take fifty times as long, or why "connection reuse" is listed as a performance optimization.

Fix: DNS answers are cached for the duration of their TTL (often minutes to hours). Once a TCP+TLS connection is open to a server, HTTP/1.1 keep-alive and HTTP/2 multiplexing let many requests reuse it. Only the very first request to a given origin pays the full DNS + TCP + TLS cost. Sub-resource fetches to the same origin after that skip straight to Stage 4.

---

**Pitfall 4: Mixing OSI layer numbers with TCP/IP layer names**

The tell: You say something like "HTTP operates at OSI Layer 5" or "I need to add a Layer 6 header," or you look up "Layer 3" expecting it to mean TCP.

Fix: In practice, people use OSI numbers (Layer 7, Layer 4, Layer 3) and TCP/IP names (application, transport, internet/network) — and these two systems don't map one-to-one. Layer 7 = application (HTTP). Layer 4 = transport (TCP/UDP). Layer 3 = network/internet (IP). Layer 2 = data link (Ethernet). Memorize that mapping; ignore OSI Layers 5 and 6 for most practical work. Never say "Layer 5" in a professional setting unless you're specifically discussing the OSI model in an academic context.

---

**Pitfall 5: Believing layers are physical machines rather than logical responsibilities**

The tell: You imagine that "the transport layer" is a separate box in the network, or that when you add a load balancer you are "adding a layer."

Fix: Layers are logical abstractions, not physical devices. Your laptop implements all four TCP/IP layers in software — the kernel handles link, internet, and transport; your browser handles application. A load balancer is a single physical device that typically inspects Layer 4 (transport) or Layer 7 (application) headers, but it is not itself a layer. The layers describe where in a packet's structure something lives and who reads it, not which machine in the rack handles it.

---

**Pitfall 6: Forgetting that DNS failure is silent to users**

The tell: A user reports "the site is down" but curl to the IP address works fine. You chase the server for ten minutes before thinking to check DNS.

Fix: DNS failure is opaque to users — they just see "site can't be reached." But DNS fails independently of the server being up. Always check DNS first, especially after deployments that touch DNS records (new domains, CDN changes, subdomain additions). `dig +short example.com` takes two seconds and either confirms resolution or immediately surfaces a DNS problem before you waste time elsewhere.

---

## Terms used

- **Layer** — A logical grouping of related networking responsibilities, defined so that each layer only communicates with the layer directly above or below it, and with its peer on the remote end. Layers can change their implementation without disturbing the others.

- **Encapsulation** — The process by which each layer adds its own header to the payload handed down from the layer above. At the receiving end, each layer strips its header and passes the inner payload up. The result is that each layer sees only its own data.

- **OSI model** — A seven-layer reference model for networking protocols, developed as a teaching framework. The seven layers are Physical, Data Link, Network, Transport, Session, Presentation, and Application. Commonly used for its layer numbers (Layer 3, Layer 4, Layer 7) rather than as a strict engineering blueprint.

- **TCP/IP model** — The four-layer model that describes how the internet actually works: Link, Internet, Transport, and Application. More concrete than OSI and directly reflected in real protocol stacks.

- **Link layer** — The TCP/IP layer responsible for moving bits across a single physical network segment (e.g., Ethernet between your laptop and your router, or Wi-Fi). Corresponds roughly to OSI Layers 1 and 2.

- **Internet layer** — The TCP/IP layer responsible for routing packets across multiple networks from source IP to destination IP. IP lives here. Corresponds to OSI Layer 3.

- **Transport layer** — The TCP/IP layer responsible for moving data between two processes on two machines, handling reliability (TCP) or low-latency delivery (UDP). Corresponds to OSI Layer 4.

- **Application layer** — The TCP/IP layer where protocols like HTTP, DNS, and TLS (at a conceptual level) live — where the meaning of the bytes is defined. Corresponds to OSI Layers 5–7.

- **Payload** — The data being carried by a given layer, handed down from the layer above. Each layer treats its payload as opaque content it does not parse.

- **Header** — Metadata prepended by a layer to its payload before handing it down. The peer layer on the far end reads the header to know what to do with the payload.

- **Client** — The party that initiates a request. In web contexts, typically a browser or a mobile app.

- **Server** — The party that receives a request and returns a response. In web contexts, typically a machine running web server software.

- **DNS (Domain Name System)** — The distributed system that translates human-readable hostnames (like `example.com`) into IP addresses that routers can use. The first stage of the pipeline.

- **TCP (Transmission Control Protocol)** — The transport-layer protocol that provides a reliable, ordered, bidirectional byte stream between two processes. Establishes a connection via a three-way handshake before data flows.

- **TLS (Transport Layer Security)** — The protocol that runs over TCP and provides encryption, authentication, and integrity for application-layer traffic. Formerly called SSL.

- **HTTP (Hypertext Transfer Protocol)** — The application-layer protocol used for requesting and transferring web resources. Defines methods (GET, POST, etc.), status codes, and headers.

- **Cold load** — A page load where all pipeline stages are fresh: DNS uncached, TCP connection not yet established, TLS not yet negotiated, and no cached assets. The worst-case latency scenario.

- **Warm load** — A page load where prior caching and connection state mean some stages are skipped or abbreviated: DNS answer cached, connection reused or TLS session resumed, cached assets not re-fetched.

- **Sub-resource** — Any resource a page fetches after the initial HTML document — stylesheets, scripts, images, fonts, API calls. Each sub-resource may or may not reuse an existing connection.

- **Round-trip time (RTT)** — The time it takes for a packet to travel from client to server and for the response to return. DNS, TCP handshake, and TLS handshake each cost at least one RTT before HTTP can begin.

---

## Going deeper

**Read:** The next lesson — Rung 3 — expands Stage 1 of this pipeline: DNS. You now know that DNS is the very first thing that happens and that its result is cached with a TTL. Rung 3 will show you how the lookup actually works (the hierarchy of resolvers and authoritative servers), what record types exist and when each matters, and why TTL is the key variable when you need to cut over a domain.

**Practice:** Before moving to Rung 3, draw the five-stage diagram from memory on paper. Label it cold vs. warm and once-per-page vs. per-resource. Then open your browser's DevTools network panel on a real website you use, look at the "Timing" tab for any request, and identify the stages you can see there: DNS lookup, initial connection, SSL, time to first byte, content download. You are looking at the pipeline made visible.

**Bridge to Rung 3:** When you type `example.com` and press Enter, the pipeline stalls until DNS gives back a number. The browser cannot open a TCP connection without it. That dependency — and the question of how quickly DNS can change when you need it to — is the entire subject of the next rung.
