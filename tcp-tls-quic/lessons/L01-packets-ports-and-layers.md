# Packets, Ports & Layers
> The network is a postal service that only moves postcards — everything bigger gets cut up, addressed, and reassembled.

**Tier:** 1/10 - Wire Basics | **Lesson handle:** `L01-packets-ports-and-layers`

## Intuition

Imagine you want to mail a novel to a friend, but the postal service has one absurd rule: it only carries postcards. Not envelopes, not boxes — postcards, each with a hard size limit. To send your novel, you have to cut it into postcard-sized chunks, number each one so your friend can reassemble them in order, write the destination address on every single card, and drop them all in the mailbox. Some cards may arrive out of order. Some may get lost entirely. The postal service makes no promises — it does "best effort" delivery and nothing more.

That is the internet. Every web page, video call, and file download you have ever experienced was cut into small chunks called **packets**, each independently addressed, each individually shoved into a network that promises nothing, and reassembled on the other side into something that feels like a smooth, continuous, reliable stream.

The genius of the design is *who does what*. The postal service (the IP layer) stays dumb on purpose: it moves postcards and that is all. Everything smart — putting chunks back in order, noticing one went missing, asking for a re-send, deciding which apartment in the building the mail is for — happens at the *edges*, on the sending and receiving computers. This is the famous "dumb network, smart endpoints" principle, and it is why the same network that carried text emails in the 1980s carries 4K video today without the routers in the middle needing to understand either one.

This lesson gives you the vocabulary and the mental model for everything above it in this guide: layers, packets, addresses, ports, sockets, and the two transport personalities — TCP and UDP — that everything else is built on.

## What's actually happening

### The layer cake

Networking is organized as a stack of layers, where each layer solves exactly one problem and hands the rest to the layer above or below it. You will see two competing models in the wild: the 7-layer OSI model (beloved by textbooks and certification exams) and the 4-to-5-layer TCP/IP model (what actually describes the internet). This guide uses the practical one:

| Layer | Job | Unit of data | Examples | Postal analogy |
|---|---|---|---|---|
| **Application** | What the data *means* | Message | HTTP, DNS, TLS, SMTP | The letter's contents |
| **Transport** | Getting data between *programs*, with whatever guarantees the program needs | Segment (TCP) / Datagram (UDP) | TCP, UDP | Which apartment in the building; tracking numbers |
| **Internet (IP)** | Getting packets between *machines* across the whole world | Packet | IPv4, IPv6 | The street address; the routing between post offices |
| **Link** | Getting frames across *one physical hop* | Frame | Ethernet, Wi-Fi, LTE/5G | The mail truck on one leg of the journey |

Two things to internalize about this table:

**1. Each layer only talks to its counterpart.** When your browser sends an HTTP request, the HTTP code on your machine is conceptually conversing with the HTTP code on the server. Neither knows or cares whether the bytes crossed fiber, Wi-Fi, or a satellite link. The transport layer on your machine converses with the transport layer on the server about sequence numbers and acknowledgments — the routers in between never look at that. IP is the only layer the middle of the network processes; everything above it is, to the network, opaque cargo.

**2. Each layer wraps the one above it.** This wrapping is called **encapsulation**. Your HTTP request becomes the *payload* of a TCP segment, which gets a TCP header stapled to the front. That whole segment becomes the payload of an IP packet, which gets an IP header. That packet becomes the payload of an Ethernet or Wi-Fi frame, with its own header (and trailer). It is envelopes inside envelopes: the link-layer envelope is opened and replaced at every hop (each mail truck relabels for the next leg), the IP envelope is read at every router (to decide where next), and the TCP envelope is only opened at the final destination.

```mermaid
graph TD
    subgraph "What actually goes on the wire"
        F["Frame header | IP header | TCP header | HTTP request ... | Frame trailer"]
    end
    A["HTTP request<br/>(Application data)"] -->|"TCP adds header:<br/>ports, sequence number, flags"| B["TCP segment"]
    B -->|"IP adds header:<br/>source + destination IP address, TTL"| C["IP packet"]
    C -->|"Link layer adds header/trailer:<br/>MAC addresses, checksum"| F
```

**The takeaway: each layer wraps the layer above like nested envelopes — routers only ever open the IP envelope; the TCP and HTTP envelopes stay sealed until the destination.**

A note on the words, because people use them sloppily: a **segment** is TCP's unit, a **datagram** is UDP's unit (and also IP's, formally), and a **packet** is IP's unit — but in everyday engineering speech, "packet" is used loosely for all of them. In this guide, when precision matters we will say segment/datagram; otherwise "packet" means "a chunk of data traversing the network."

### IP: best-effort delivery between machines

The Internet Protocol does one job: it moves a packet from one IP address to another IP address, across any number of intermediate networks, with **no guarantees whatsoever**. Packets can be:

- **dropped** (a router's queue was full — it just throws the packet away, silently),
- **reordered** (two packets took different routes; the second one arrived first),
- **duplicated** (rare, but possible),
- **delayed** (queued behind other traffic).

This is called **best-effort delivery**, and it is a feature, not a bug. Because routers make no promises, they need almost no memory of what came before — each packet is routed independently, based only on its destination address. That statelessness is what lets the internet scale to billions of devices and route around failures: if a link dies, packets simply start flowing a different way, and no "connection" inside the network needed to be repaired, because the network never had one.

An **IP address** identifies a machine (more precisely, a network interface) on the network. IPv4 addresses are 32 bits, written as four numbers like `142.250.72.196`; the world ran short of them decades ago, which is why NAT (many devices sharing one public address) is everywhere. IPv6 addresses are 128 bits, written in hex like `2607:f8b0:4005:80b::2004`, and exist in vast supply. For this guide's purposes, both do the same job: they are the street address on the postcard.

### The MTU: why packets are the size they are

Why postcards and not boxes? Every link technology has a **Maximum Transmission Unit (MTU)** — the largest payload one frame can carry. For standard Ethernet, that is 1500 bytes, and because Ethernet won the last mile, 1500 bytes is the de facto ceiling for most internet paths. If an IP packet is bigger than a link's MTU, one of two things happens: the router fragments it (splits it into smaller packets — legal in IPv4 but slow and fragile, since losing one fragment loses the whole packet), or, if the packet's "don't fragment" flag is set, the router drops it and sends back an error message. Modern practice avoids fragmentation: senders discover the path's usable size (**Path MTU Discovery**) and cut their data to fit before it ever leaves.

The practical consequence: your 2 MB web page will cross the network as well over a thousand individual packets, each independently addressed, each independently at risk of loss or reordering. Every mechanism in the rest of this guide — sequence numbers, acknowledgments, windows, congestion control — exists to build a trustworthy stream out of that shower of untrustworthy postcards.

### Ports: which program gets the mail

An IP address gets a packet to the right *machine*. But a machine runs many networked programs at once — a browser with thirty tabs, a mail client, a game, a system updater. When a packet arrives, the operating system needs to know which program's mail this is. That is the job of **ports**.

A port is a 16-bit number (0–65535) that lives in the transport-layer header (TCP or UDP). Think of the IP address as the street address of an apartment building and the port as the apartment number. Every packet carries four values that together identify a conversation:

**(source IP, source port, destination IP, destination port)** — the **4-tuple** (5-tuple if you count the protocol, TCP vs UDP). The OS uses this tuple to demultiplex incoming packets to the right program.

Conventions make the system workable:

- **Well-known ports** (0–1023) are reserved for standard services: 80 for HTTP, 443 for HTTPS, 53 for DNS, 22 for SSH. When your browser fetches `https://example.com`, it connects to port 443 on that server — no negotiation needed, because the convention *is* the agreement.
- **Ephemeral ports** (high-numbered, typically in the tens of thousands; the exact range varies by OS) are picked automatically by your OS for the *client's* side of a connection. Each browser tab's connection gets its own source port, which is how thirty tabs can all talk to port 443 on different servers — or even the same server — without their replies getting mixed up: every connection has a unique 4-tuple.

### Sockets: the programmer's handle on all this

A **socket** is the operating system's API object for network communication — the thing your code actually reads from and writes to. When a program calls `connect()` to a server's IP and port, the OS creates a socket, assigns an ephemeral source port, and (for TCP) runs the connection setup you will meet in Lesson 2. A server does the mirror image: it creates a socket, `bind()`s it to a port (say, 443), and `listen()`s; each arriving client connection is `accept()`ed as a *new* socket dedicated to that client.

The key abstraction: to your application, a TCP socket looks like a plain two-way byte pipe — you write bytes in, the other side reads bytes out, in order, reliably. All the postcard-cutting, numbering, resending, and reassembling happens below the socket API, invisible to your code. That invisible machinery is precisely what Lessons 2 through 4 open up.

One subtlety worth planting now: TCP is a **byte stream**, not a message stream. If you write "hello" and then "world" to a socket, the receiver might read "helloworld" in one gulp, or "hel" then "loworld". TCP preserves byte order, not your write boundaries. Application protocols (like HTTP) define their own message framing on top — headers, content lengths, delimiters — precisely because the transport doesn't.

### TCP vs UDP at a glance

The transport layer offers two personalities built on the same best-effort IP:

| | **TCP** (Transmission Control Protocol) | **UDP** (User Datagram Protocol) |
|---|---|---|
| Model | Connection: a set-up, ordered byte stream between two endpoints | Connectionless: independent datagrams, fire and forget |
| Reliability | Guaranteed: lost packets are detected and retransmitted | None: lost datagrams are simply gone |
| Ordering | Bytes arrive in the order sent | Datagrams may arrive in any order |
| Boundaries | Byte stream — no message boundaries preserved | Each datagram is a discrete message |
| Speed of delivery | Can stall waiting for retransmissions | Whatever arrives is delivered immediately |
| Overhead | Handshake to start, state on both ends, larger header (20+ bytes) | No setup, minimal state, 8-byte header |
| Congestion control | Built in — backs off when the network is busy | None — the application must behave itself |
| Typical uses | Web (HTTP/1.1, HTTP/2), email, file transfer, SSH | DNS lookups, live video/voice, games, and — crucially — QUIC/HTTP-3 |

UDP is barely a protocol at all: it adds ports and an optional checksum to raw IP, and that's the whole feature list. That thinness looks like a weakness, but it is actually the point. UDP means "give me raw best-effort delivery plus a port number, and I will build exactly the guarantees I want in my application." A live video call *prefers* to lose a frame rather than pause the world to retransmit it — a re-sent packet containing 200 ms-old audio is worthless. TCP's guarantees would actively hurt there.

Hold onto this thought, because it detonates in Lesson 9: QUIC — the transport under HTTP/3 — is built on UDP, not because UDP is fast, but because UDP is *empty*: a blank slate on which a modern, encrypted, multiplexed transport could be built without asking the internet's middleboxes for permission.

```mermaid
flowchart TD
    A["Choosing a transport for your application"] --> B{"Can the app tolerate<br/>losing some data?"}
    B -->|"No — every byte matters<br/>(file, web page, email)"| C{"Willing to wait for<br/>retransmissions when<br/>packets are lost?"}
    B -->|"Yes — freshness beats<br/>completeness (live audio,<br/>video, game state)"| D["UDP<br/>(app handles loss its own way)"]
    C -->|"Yes"| E["TCP<br/>(ordered, reliable byte stream)"]
    C -->|"No — need reliability but<br/>not one shared queue"| F["Build on UDP with custom<br/>reliability — the QUIC path<br/>(Lesson 9)"]
```

**The takeaway: TCP vs UDP is not fast-vs-slow — it is "guaranteed, ordered stream" vs "raw postcards you build your own guarantees on."**

> **Common misconception:** "UDP is faster than TCP." UDP does not move bits through the network any faster — packets from both travel the same wires at the same speed. What UDP skips is *waiting*: no connection setup before the first byte, and no stalling the delivery of packet 12 because packet 11 went missing. If the network drops nothing, TCP and UDP deliver at essentially the same rate. The honest statement is: UDP has lower *latency overhead* and no *ordering stalls*, at the price of giving you no guarantees at all. When people say "UDP is faster," what's usually true underneath is "my application doesn't need TCP's guarantees, so paying for them would be pure loss."

> **Common misconception:** "The network keeps track of my connection." It does not. Routers in the middle of the internet have no idea your TCP connection exists — they see individual, self-contained IP packets and forward each one independently. The "connection" is a *fiction maintained by the two endpoints*, made of nothing but agreed-upon counters and timers in the memory of the two machines. (This is exactly why Lesson 2's handshake exists: it is how the two ends bootstrap that shared fiction. The caveat — NATs and firewalls near the edges *do* track flows, which has huge consequences we'll hit in Lesson 9.)

### Tracing one request through the stack

Let's make it concrete with the guide's running example: your browser fetching `https://example.com/index.html`. (We'll wave at DNS and TLS here and open those boxes in later lessons.)

1. **Name to address.** The browser needs an IP address for `example.com`, so it asks DNS — itself a tiny application-layer exchange, classically a single UDP datagram to port 53 and one back. Say the answer is `93.184.215.14`.
2. **Socket setup.** The browser asks the OS for a TCP connection to `93.184.215.14:443`. The OS allocates a socket, picks an ephemeral source port — say `51820` — and performs the TCP handshake (Lesson 2's whole subject). The conversation is now uniquely named by the 4-tuple `(your IP, 51820, 93.184.215.14, 443)`.
3. **Encapsulation on send.** The browser writes an HTTP request (wrapped in TLS — Lesson 6) into the socket. TCP slices it to fit within the path MTU, prepends each slice with a TCP header carrying ports and a sequence number. IP prepends each segment with source and destination addresses. The link layer wraps each packet in a frame addressed to the next hop — your home router — and the bits hit the wire or the air.
4. **The middle.** Each router along the path reads *only the IP header*, picks the next hop, decrements the TTL (a hop counter that keeps lost packets from circling forever), re-wraps the packet in a fresh link-layer frame for the next leg, and forwards it. Fifteen hops, fifteen mail trucks, none of them opening the TCP envelope.
5. **Demultiplexing on receive.** The server's OS strips the frame and IP headers, sees TCP port 443, matches the 4-tuple to the accepted socket, uses TCP's sequence numbers to place the bytes in order (holding any early arrivals until their predecessors show up), and delivers a clean in-order byte stream to the web server process.
6. **The reply** retraces the pattern in reverse — the response is cut into over a thousand packets for a typical page, each addressed back to `(your IP, 51820)`, reassembled by your OS, and handed to your browser as one smooth stream.

Every layer did one job. No layer needed to understand the others' work. That separation is what lets you swap Wi-Fi for Ethernet, IPv4 for IPv6, or — as you'll see at the top of this ladder — TCP for QUIC, without rewriting the web.

## The workflow (copy this)

When you face any networking question — an interview prompt, a production incident, a design decision — run this layer walk before reaching for tools or answers:

1. **Name the two endpoints.** Which machine, which process on it? Write down what you know of the 4-tuple: source IP:port, destination IP:port. Half of all networking confusion evaporates once the tuple is explicit.
2. **Walk the layers top-down for the sender.** What is the application message? What transport carries it (TCP or UDP), and what does that choice guarantee — or not? What IP addresses go on the packet? Don't skip layers; the bug usually lives in the one you skipped.
3. **Ask "what can the middle see?"** Routers see IP headers. NATs and firewalls see the transport ports too. Nobody in the middle sees inside TLS. If a behavior requires the network to "know" something above IP, be suspicious — either a middlebox is inspecting, or your mental model is wrong.
4. **Ask "what happens if a packet is lost here?"** Every layer has an answer: link layers may retry locally, IP shrugs, TCP retransmits, UDP delivers silence, applications on UDP do whatever they were coded to do. Locating who handles loss tells you who to blame for stalls.
5. **Verify with a look at the real packets.** Never let the model float free of evidence — capture the traffic (workflow below) and check that what you predicted at each layer is what actually appears on the wire.

This "walk the stack, then look at the wire" loop is the same one you will use for handshake analysis in Lesson 2, congestion behavior in Lesson 4, and latency anomalies in Lesson 10 — only the questions get sharper.

## Produce the artifact

Your artifact for this rung: **an annotated layer-walk of one real request from your own machine** — proof you can connect the model to actual packets.

1. **Pick a target.** Any plain HTTP or HTTPS site works; a simple page keeps the capture small.
2. **Capture the traffic.** Install Wireshark (or use `tcpdump` on a server). Start a capture on your active interface, load the page in a browser (a private window reduces noise), stop the capture after a few seconds.
3. **Find your conversation.** Filter to the server's IP (`ip.addr == <server-ip>`) or just `tcp.port == 443`. Right-click a packet and choose "Follow > TCP Stream" to isolate one connection.
4. **Annotate the layers in one packet.** Pick any packet from the stream and expand it in Wireshark's detail pane. Screenshot or sketch it, labeling: the frame (link layer — note the MAC addresses change per hop, you only see your local hop's), the IP header (find source/destination addresses and TTL), the TCP header (find source/destination ports — identify which is the ephemeral one), and the encrypted application payload.
5. **Document the 4-tuple** of your connection, and note how many packets the full page load took. Compare a text-light page vs an image-heavy one.
6. **Write five sentences**, one per layer plus one for encapsulation, explaining what you saw in your own words. If a sentence is hard to write, that layer is the one to re-read.

Done well, this artifact takes under an hour and permanently converts "layers" from a diagram you memorized into a thing you have seen.

## Pitfalls

- **Treating the OSI 7-layer model as physical reality.** It is a teaching taxonomy from a protocol suite that lost. Real internet engineering uses the 4/5-layer TCP/IP model; "layer 4" (transport) and "layer 7" (application) survive mostly as jargon in load-balancer marketing. Know the mapping, but reason with the practical stack.
- **Saying "packet" when you need precision.** In debugging or interviews, "the packet was retransmitted" vs "the segment was retransmitted" can matter: IP never retransmits anything; TCP does. Sloppy units signal a sloppy model.
- **Forgetting that TCP is a byte stream.** Writing code that assumes one `send()` equals one `recv()` is among the most common networking bugs in existence. It even works on localhost and small messages — then breaks in production when segments split differently. Frame your messages at the application layer, always.
- **Assuming the client's port is the service's port.** The server listens on 443; your side is an ephemeral port. Firewall rules, packet filters, and debug sessions go sideways when this is mixed up.
- **Believing the network is reliable because your app is.** Every guarantee you enjoy over TCP was manufactured by the endpoints. Under load, real paths drop packets by design — that's the congestion signal Lesson 4 lives on. Designs that assume zero loss are designs that fail in the wild.
- **Ignoring MTU until it bites.** VPNs and tunnels shave bytes off the usable MTU; symptoms are maddening (small requests work, large ones hang). When "some requests hang," put MTU/fragmentation on the suspect list early.

## Terms used

- **Packet** — a self-contained chunk of data routed independently through the network; formally IP's unit, informally the generic word.
- **Segment** — TCP's unit: a chunk of the byte stream plus a TCP header.
- **Datagram** — UDP's unit: one discrete, self-contained message plus a UDP header.
- **Frame** — the link layer's unit; wraps a packet for one physical hop.
- **Encapsulation** — each layer wrapping the layer above's data with its own header (envelopes inside envelopes).
- **IP address** — the network-layer identifier of a machine/interface (IPv4: 32-bit, e.g. `93.184.215.14`; IPv6: 128-bit).
- **Best-effort delivery** — IP's contract: packets may be dropped, reordered, duplicated, or delayed, with no notification.
- **TTL (Time To Live)** — a per-packet hop counter decremented by each router; at zero the packet is discarded (prevents forwarding loops; also how `traceroute` works).
- **MTU (Maximum Transmission Unit)** — the largest payload a link's frame can carry; 1500 bytes on standard Ethernet.
- **Path MTU Discovery** — the technique of finding the smallest MTU along a path so senders can avoid fragmentation.
- **Fragmentation** — splitting an oversized IP packet into smaller ones; legal in IPv4, avoided in practice.
- **Port** — a 16-bit number identifying a specific program/service endpoint on a machine.
- **Well-known port** — conventionally assigned service ports 0–1023 (80 HTTP, 443 HTTPS, 53 DNS).
- **Ephemeral port** — a temporary high-numbered port the OS assigns to the client side of a connection.
- **4-tuple / 5-tuple** — (source IP, source port, destination IP, destination port[, protocol]); uniquely identifies a conversation.
- **Socket** — the OS API object a program uses to send/receive network data; for TCP, a bidirectional byte pipe.
- **Byte stream** — TCP's delivery model: ordered bytes with no preserved message boundaries.
- **TCP** — connection-oriented transport providing reliable, ordered byte-stream delivery with congestion control.
- **UDP** — minimal connectionless transport: ports and a checksum over raw IP, no other guarantees.
- **NAT (Network Address Translation)** — middlebox technique letting many devices share one public IP by rewriting addresses/ports.
- **Demultiplexing** — the OS routing an arriving packet to the correct socket via its 4-tuple.

## Going deeper

- **Stevens, *TCP/IP Illustrated, Volume 1* (2nd ed.)** — chapters 1 (architecture), 5 (IPv4/IPv6 headers), and 10 (UDP and fragmentation). The canonical packet-level walk-through; read with Wireshark open.
- **Grigorik, *High Performance Browser Networking*** — chapters 1 ("Primer on Latency and Bandwidth") and 2 ("Building Blocks of TCP"). Free online; frames this lesson's material in terms of what web developers pay for it.
- **RFC 791 (IP)** and **RFC 768 (UDP)** — the originals. RFC 768 is famously about three pages; reading it makes UDP's "barely a protocol" nature visceral.
- **Wireshark's own sample captures and documentation** — the fastest path from diagram-knowledge to wire-knowledge.
- Next rung: [L02 — The TCP Three-Way Handshake](./L02-tcp-three-way-handshake.md), where the two endpoints bootstrap the shared fiction called a "connection."

## Check yourself

1. A router in the middle of the internet handles one of your HTTPS packets. Exactly which headers does it read, and which parts of the packet does it never look at?
2. Your friend claims their multiplayer game "uses UDP because it's faster." Give the more precise version of what they should be claiming.
3. Two browser tabs both connect to `93.184.215.14:443`. When a response packet arrives, how does your OS know which tab's connection it belongs to?
4. You write `send(sock, "PING")` and then `send(sock, "PONG")` on a TCP socket. What are the possible things the receiver's next `recv()` calls could return, and why?
5. What is the MTU, why does it force data to be "cut into postcards," and what are the two possible fates of an IPv4 packet that exceeds a link's MTU?

<details><summary>Answers</summary>

1. The router reads the link-layer frame header (to receive it on that hop) and the IP header — destination address to pick the next hop, TTL to decrement. It never reads the TCP header (ports, sequence numbers) and never sees inside the TLS-encrypted payload. It strips and replaces the link-layer framing for the next hop.
2. UDP doesn't move bits faster; it avoids *waiting* — no connection setup before sending, and no stalling delivery of fresh data behind retransmission of lost older data. For a game, stale state is worthless, so the app prefers to drop lost updates and keep going — guarantees TCP would force on it would add latency for no benefit.
3. By the 4-tuple. Both connections share destination IP `93.184.215.14` and destination port 443, but each was assigned a different ephemeral *source* port by the OS, making the tuples distinct. Arriving packets are matched to a socket by (source IP, source port, destination IP, destination port).
4. Anything from `"PINGPONG"` in one read, to `"PI"` then `"NGPONG"`, to `"PING"` then `"PONG"` — any split of the byte sequence, in order. TCP guarantees byte order but preserves no message boundaries; segmentation depends on timing, buffering, and MTU. Applications must add their own framing.
5. The MTU is the largest payload a link's frame can carry (1500 bytes on standard Ethernet), so any larger message must be split into multiple packets before or during transit. An oversized IPv4 packet is either fragmented by the router into smaller packets (fragile — losing one fragment loses all), or, if its don't-fragment flag is set, dropped with an error sent back — which is what Path MTU Discovery relies on to find the safe size.

</details>

## TL;DR

- The internet only moves small independent **packets**; everything larger is cut up, addressed, sent, and reassembled at the edges.
- Four practical layers: **link** (one hop), **IP** (machine to machine, worldwide), **transport** (program to program, with chosen guarantees), **application** (meaning).
- **Encapsulation**: each layer wraps the one above; routers only ever open the IP envelope.
- **IP is best-effort**: drops, reordering, duplication, and delay are all legal and expected. The network is dumb on purpose; endpoints supply the intelligence.
- **MTU** (~1500 bytes on Ethernet) caps packet size and is why big transfers become thousands of packets.
- **Ports** direct packets to programs; the **4-tuple** (src IP, src port, dst IP, dst port) uniquely names a conversation; servers use well-known ports, clients get ephemeral ones.
- A **socket** is your program's handle; TCP sockets are ordered **byte streams** with no message boundaries — frame your own messages.
- **TCP** = reliable, ordered, connection-based, congestion-controlled. **UDP** = ports over raw IP, no guarantees — a blank slate (which is exactly why QUIC builds on it).
- "UDP is faster" really means "UDP doesn't wait" — no setup handshake, no ordering stalls.
- The "connection" lives only in the endpoints' memory; the middle of the network doesn't know it exists.
