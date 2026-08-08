# What a Network Is, and Why We Think in Layers

> **The envelope model**: every message is wrapped in nested headers as it descends a stack of responsibilities, then unwrapped in reverse on the other side.

**Tier:** Beginner  ·  **Lesson handle:** Draw the journey of a single web request as it descends the sender's stack (HTTP → TCP → IP → link), crosses the wire, and climbs back up the receiver's stack — labeling which header each layer adds and strips, and naming one real protocol per layer.

---

## Intuition

Imagine you work in a large corporation. You need to send a confidential document to a colleague in another building. You do not walk there yourself. Instead, you drop the document into an internal envelope, write your colleague's name and department on the outside, and hand it to your floor's mail clerk. The mail clerk does not read the document — they seal your envelope inside a larger building-to-building envelope, stamp it with building codes, and hand it to the inter-building courier. The courier does not know what is inside either; they just know which truck route connects the two buildings. The truck driver does not know which department it is going to — only which building.

On the receiving end, the process reverses: the truck delivers to the building's mail room, the mail room strips the outer envelope and hands it to the right floor clerk, the floor clerk delivers to your colleague's desk, and your colleague finally opens the inner envelope and reads the document.

Every step involved a person who understood exactly one piece of the problem:

- **You** knew what the message said and who it was for.
- **The floor mail clerk** knew how to route within the building.
- **The inter-building courier** knew how to move between buildings.
- **The truck driver** knew the physical roads.

None of them needed to know the others' jobs. That separation — each handler doing one job and trusting the handlers above and below — is **layering**. Computer networking applies the same principle, and it is the reason the internet can exist: millions of organizations, hardware vendors, and application developers can build independently because each layer has a clean contract with the layers above and below it.

When someone asks "why does networking feel so complicated?" the honest answer is: it is not complicated, it is *layered*. Once you can see the layers, every protocol, tool, and error message snaps into place.

---

## What's Actually Happening

### The two models you will hear about

There are two layered models that come up constantly in networking conversations. You need to know both, but for different reasons.

**The OSI model** (Open Systems Interconnection) has seven layers and was designed in the late 1970s as a theoretical reference framework. No real protocol maps cleanly onto all seven layers, but OSI gives us a shared vocabulary — words like "Layer 3" or "Layer 7 firewall" come from OSI and are used everywhere. Think of OSI as the periodic table of networking: it is a taxonomy, not a recipe.

The seven OSI layers, from bottom to top:

| # | Name | One-line job |
|---|------|--------------|
| 7 | Application | What the data *means* — HTTP, DNS, SMTP |
| 6 | Presentation | Encoding, encryption, compression |
| 5 | Session | Managing dialogue state between apps |
| 4 | Transport | End-to-end delivery between processes — TCP, UDP |
| 3 | Network | Addressing and routing between machines — IP |
| 2 | Data Link | Node-to-node delivery on a single link — Ethernet, Wi-Fi |
| 1 | Physical | Raw bits on a wire, fiber, or radio wave |

In practice, layers 5 and 6 are mostly absorbed into the application layer in real implementations. You will rarely hear engineers talk about "Layer 5" in a real system.

**The TCP/IP model** (also called the Internet model) is what the internet actually uses. It collapses OSI into four practical layers:

| TCP/IP layer | Roughly maps to OSI | Real protocols here |
|---|---|---|
| Application | OSI 5, 6, 7 | HTTP, DNS, SMTP, SSH, TLS |
| Transport | OSI 4 | TCP, UDP |
| Internet | OSI 3 | IP (IPv4, IPv6), ICMP |
| Link (Network Access) | OSI 1, 2 | Ethernet, Wi-Fi, ARP |

The TCP/IP model is what you will work with day to day. The OSI model is what you will use when reading documentation, buying hardware ("this is a Layer 4 load balancer"), or arguing with colleagues about where a protocol "belongs."

Both are mental tools. Neither is a law of physics.

---

### What a "layer" actually buys you

The key insight is this: **each layer talks to its peer on the other machine, and trusts the layer below to handle delivery.**

When your browser sends an HTTP request, it does not think about Ethernet frames or IP routing. It just hands the request to the TCP layer below it and says "deliver this to port 80 on that server." TCP does not think about IP routing — it hands the bytes to IP and says "deliver this to that IP address." IP does not think about the physical medium — it hands the packet to the link layer and says "get this to the next hop."

The peer-to-peer illusion is powerful. Your browser believes it is talking directly to the server's HTTP implementation. TCP on your machine believes it is talking directly to TCP on the server. They are — the layers below are just the pipes that make it happen.

This is also why layers can be swapped. You can change from a wired Ethernet connection to Wi-Fi and HTTP keeps working, because the link layer changed but everything above it stayed the same. You can use HTTPS instead of HTTP (adding TLS between application and transport) and TCP keeps working below it.

---

### Encapsulation: headers wrapped around payload

As a message descends the sender's stack, each layer wraps it in a new **header** — sometimes a **trailer** too. This process is called **encapsulation**. On the receiving end, each layer **strips** its own header and passes the remaining payload up.

Think of those nested envelopes from the analogy. Each handler adds an outer envelope with their own routing information written on it. The inner contents are opaque to them.

Here is what happens to a simple HTTP GET request as it travels from your browser to a web server:

**Step 1 — Application layer (HTTP)**

Your browser constructs an HTTP request:

```
GET /index.html HTTP/1.1
Host: example.com
Accept: text/html
[blank line]
```

This is the payload. No headers have been added by lower layers yet.

**Step 2 — Transport layer (TCP)**

TCP wraps the HTTP request in a TCP segment. The TCP header includes:

- **Source port**: a random high-numbered port your OS picked (e.g., 54321)
- **Destination port**: 80 (or 443 for HTTPS) — this is how the server knows which application to give it to
- **Sequence number**: where these bytes sit in the overall byte stream
- **Acknowledgment number**: which bytes from the server have been received so far
- **Flags**: SYN, ACK, FIN — signaling connection lifecycle events
- **Checksum**: verifies the segment arrived uncorrupted

The result is called a **TCP segment**. TCP does not know it is carrying HTTP; it just sees bytes.

**Step 3 — Internet layer (IP)**

IP wraps the TCP segment in an IP packet. The IP header includes:

- **Source IP address**: your machine's IP (e.g., 192.168.1.42)
- **Destination IP address**: the server's IP (e.g., 93.184.216.34, which is example.com)
- **Time to Live (TTL)**: a counter that decrements at each router, preventing packets from looping forever
- **Protocol**: 6 for TCP, 17 for UDP — tells the receiver's IP layer which transport protocol to hand up to
- **Checksum**: header integrity check

The result is called an **IP packet** (or **IP datagram**). IP does not know it is carrying TCP; it just sees bytes.

**Step 4 — Link layer (Ethernet)**

Ethernet wraps the IP packet in a **frame**. The Ethernet frame header includes:

- **Destination MAC address**: the MAC address of the *next hop* (your router, not the server — MAC addresses are local-link only)
- **Source MAC address**: your network card's hardware address
- **EtherType**: identifies the payload as IPv4 or IPv6

```
EtherType 0x0800 = IPv4
EtherType 0x86DD = IPv6
EtherType 0x0806 = ARP
```

Ethernet also adds a **trailer** (a frame check sequence, FCS) for error detection.

The result is called an **Ethernet frame** and is what actually travels on the wire — or over the air if you are using Wi-Fi.

**The frame hits the wire (or the air)**

At the physical layer, the Ethernet frame is converted to electrical signals on copper, light pulses on fiber, or radio waves in the case of Wi-Fi. This is just bits-to-physics and back. The physical layer has no headers — it is just the medium.

**Decapsulation on the receiver's side**

The server's network card receives the bits, reconstructs the Ethernet frame, checks the FCS trailer, sees the destination MAC matches its own, strips the Ethernet header and trailer, and hands the IP packet to the OS networking stack.

The OS networking stack reads the IP header, sees the destination IP matches the server's IP, checks the Protocol field (6 = TCP), strips the IP header, and hands the TCP segment to the TCP layer.

TCP reads the destination port (80), finds that a process is listening on port 80 (the web server), checks the sequence numbers, strips the TCP header, and hands the HTTP bytes to the web server process.

The web server reads the HTTP request and sends back an HTTP response — which descends the same stack in reverse.

At every stage, each layer read only its own header and treated the rest as an opaque payload. This is encapsulation working exactly as designed.

---

### Where familiar things live

Now that you can see the stack, you can locate everything you already know:

- **Your web browser** — Application layer. It speaks HTTP and HTTPS.
- **TLS/SSL** — Sits between Application and Transport in the TCP/IP model (it is roughly OSI Layer 6). It encrypts and authenticates the connection. We will cover it in detail in Lesson 5.
- **TCP and UDP** — Transport layer. TCP gives you reliable, ordered delivery; UDP gives you fast, best-effort delivery. Lesson 3 covers both.
- **IP addresses** — Internet layer. Every machine on the internet has one, and routers use them to forward packets. Lesson 2 covers addressing in depth.
- **Ethernet frames, Wi-Fi packets** — Link layer. Handles delivery on a single physical segment, using MAC addresses.
- **Network cables, fiber, radio waves** — Physical layer. Carries bits as signals.

Some real protocols that span layers or sit at edges:

- **DNS** — Application layer protocol, but it answers questions that the IP layer needs (turning `example.com` into `93.184.216.34`). Lesson 4.
- **ARP** (Address Resolution Protocol) — Link/Internet boundary. Translates IP addresses to MAC addresses within a local network.
- **ICMP** — Internet layer. Used for diagnostic messages like "destination unreachable" and for the `ping` and `traceroute` tools you will use throughout this series.

---

### OSI as a diagnostic compass

Even though OSI's seven-layer model does not match the real TCP/IP stack perfectly, it earns its keep as a **debugging compass**. When something is broken, engineers ask: "what layer is the problem at?"

- Can you plug a cable in and get a link light? → Physical (Layer 1) is up.
- Can you ping the gateway? → Link (Layer 2) and Internet (Layer 3) are up.
- Can you open a TCP connection to port 80? → Transport (Layer 4) is up.
- Can you get an HTTP 200? → Application (Layer 7) is up.

Each question narrows the search space. You will run these exact checks in Lesson 10's end-to-end debugging framework.

---

## The Workflow (copy this)

Use this procedure every time you encounter a new protocol or networking concept and want to place it in the model.

**1. Name the protocol or technology.**
Example: "QUIC" (the transport protocol underlying HTTP/3).

**2. Ask: what job does it do?**
- Does it address and route packets across machines? → Internet layer (L3).
- Does it manage end-to-end delivery between processes? → Transport layer (L4).
- Does it define the meaning and format of an application exchange? → Application layer (L7).
- Does it move bits between directly connected nodes? → Link layer (L2).

QUIC: it manages end-to-end delivery with its own reliability and flow control, so it sits at the Transport layer — but it runs *over* UDP (itself a Transport layer protocol) for reasons we will explore in Lesson 6.

**3. Ask: what header does it add?**
Name at least one field in that header and explain why it is there.
QUIC adds a connection ID — a stable identifier that survives IP address changes (unlike TCP's four-tuple of src IP / src port / dst IP / dst port).

**4. Ask: what does it trust the layer below to do?**
QUIC trusts UDP to ferry its datagrams across the network. UDP trusts IP to route them. IP trusts Ethernet/Wi-Fi to deliver to the next hop.

**5. Ask: what does it hide from the layer above?**
QUIC hides the details of packet loss, reordering, and retransmission. HTTP/3 on top of QUIC can just write bytes into a stream without caring that the underlying transport is UDP and needs to reconstruct order itself.

Repeat for any protocol you encounter. After a few iterations this becomes automatic.

---

## Produce the Artifact

Fill in this table for the journey of a browser's HTTPS request to `https://example.com/page`. Add one row per layer. A partially completed version is shown — finish the empty cells.

```
Layer           | Protocol used | Header added by this layer              | What this layer trusts the layer below to do
----------------|---------------|-----------------------------------------|----------------------------------------------
Application     | HTTP          | GET /page HTTP/1.1 + Host header        | Deliver bytes reliably to port 443 on the server
[TLS — between  | TLS 1.3       | TLS record header (type, version, len)  | Deliver encrypted bytes in order
 app & transport|               |                                         |
Transport       | TCP           | [fill in: name 3 fields]                | [fill in]
Internet        | IPv4 or IPv6  | [fill in: name 3 fields]                | [fill in]
Link            | Ethernet      | [fill in: name 2 fields]                | [fill in]
Physical        | (no protocol) | none — raw signals                      | (nothing; this is the bottom)
```

Expected answers for self-check:

- **TCP header fields**: source port, destination port, sequence number (also acceptable: acknowledgment number, flags, window size, checksum).
- **TCP trusts IP to**: route the segment to the destination IP address across any number of hops.
- **IP header fields**: source IP address, destination IP address, TTL (also acceptable: Protocol field, header checksum, DSCP/ToS).
- **IP trusts Ethernet to**: deliver the packet to the next-hop MAC address on the local link.
- **Ethernet header fields**: destination MAC address, source MAC address (also: EtherType field).
- **Ethernet trusts Physical to**: convert the frame to signals and move them across the cable or air.

Draw this as a stack diagram too — a vertical set of boxes, with the data payload nested inside each successively larger wrapper. Label each box with the protocol name and one key header field. That diagram is the artifact you will mentally carry into every lesson that follows.

---

## Pitfalls

**Pitfall 1: Confusing IP addresses with MAC addresses.**

IP addresses are logical — they are assigned by software, can change, and work across the whole internet. MAC addresses are physical — they are burned into network hardware, and only matter within a single local network segment. When a packet crosses a router, the destination MAC address changes at every hop (because MAC is local-link), but the destination IP address stays the same all the way to the destination. Beginners often think MAC addresses route traffic across the internet. They do not.

*Fix*: Remember that IP is the internet's "envelope address" and MAC is the "to the next desk" address. ARP resolves IP → MAC within one network; routing resolves IP → next-hop IP across networks.

**Pitfall 2: Treating OSI layers as real protocol boundaries.**

Real protocols do not respect OSI's seven layers cleanly. TLS sits between OSI Layer 4 and Layer 7. DNS is Application layer but operates at the boundary of Internet layer concerns. HTTP/2 does its own multiplexing that encroaches on what OSI would call a Session layer responsibility.

*Fix*: Use OSI for thinking and vocabulary, not for mapping real protocols. When someone says "Layer 7 load balancer," they mean it operates on HTTP content — not that it implements OSI Layer 7 precisely.

**Pitfall 3: Thinking encapsulation means the inner layers are hidden from attackers.**

Encapsulation hides payload from *protocol layers*, not from adversaries. A router along the path does not read your HTTP body, but it could — the payload is still just bytes on a wire. This is why TLS (Lesson 5) encrypts the payload: to protect it from eavesdroppers at intermediate nodes who can see the packets.

*Fix*: Distinguish "not read by the protocol" from "not readable by anyone." Encryption is the only true confidentiality protection.

**Pitfall 4: Conflating the TCP/IP model with OSI.**

Some resources draw the TCP/IP model as five layers (splitting Physical from Data Link) or as four (merging them). Others label TCP/IP layers using OSI numbers (calling TCP "Layer 4" even in a TCP/IP-model discussion). This is inconsistent but common.

*Fix*: Always clarify which model a diagram is using before reading it. In practice, "Layer 4" almost always means TCP/UDP, and "Layer 7" almost always means HTTP/application-level — use context to interpret.

**Pitfall 5: Thinking lower layers are "simpler" or less important.**

Beginners often focus on application-layer problems because that is where the code lives. But the most confusing production outages often live at Layer 2 (bad switch configurations, duplicate MACs) or Layer 3 (IP address exhaustion, asymmetric routing). The layers are equally important; they are just responsible for different things.

*Fix*: When debugging, always start at Layer 1/2 and work up. A sophisticated application bug is less likely than a misconfigured switch VLAN.

---

## Terms Used

**Application layer** — The top layer in the TCP/IP model, where protocols define the meaning and format of exchanges between programs. Examples: HTTP, DNS, SMTP, SSH.

**ARP (Address Resolution Protocol)** — A protocol that maps an IP address to a MAC address within a local network. Operates at the boundary of the Internet and Link layers.

**Decapsulation** — The process of stripping a header added by a given layer, performed by the peer layer on the receiving end.

**Encapsulation** — The process of wrapping a payload in a new header (and sometimes trailer) as a message descends the protocol stack on the sender's side.

**Ethernet** — The dominant Link-layer protocol for wired local networks. Uses MAC addresses for node-to-node delivery and organizes data into frames.

**EtherType** — A two-byte field in an Ethernet frame header that identifies the protocol of the encapsulated payload (e.g., IPv4, IPv6, ARP).

**Frame** — The data unit produced by the Link layer. An IP packet wrapped in a Link-layer header and trailer.

**Header** — Protocol-specific metadata prepended to a payload by a given layer. Contains addressing, sequencing, or control information needed by the peer layer on the receiver.

**Host** — Any device that participates in a network by sending or receiving data — a laptop, a server, a smartphone, a printer.

**ICMP (Internet Control Message Protocol)** — An Internet-layer protocol used for diagnostics and error reporting. Carries messages like "host unreachable" and "TTL exceeded," and powers `ping` and `traceroute`.

**Internet layer** — The TCP/IP layer responsible for addressing and routing packets across multiple networks. The primary protocol is IP.

**IP (Internet Protocol)** — The Internet-layer protocol that assigns addresses to hosts and routes packets from source to destination across an arbitrary network topology.

**IP address** — A logical address assigned to a network interface, used for routing at the Internet layer. Comes in IPv4 (32-bit, written as four decimal octets) and IPv6 (128-bit) variants.

**IP packet** (also *IP datagram*) — The data unit produced by the Internet layer. A TCP segment (or other payload) wrapped in an IP header.

**Link layer** — The TCP/IP layer responsible for delivering data between two directly connected nodes on the same physical network. Also called the Network Access layer.

**MAC address** (Media Access Control address) — A hardware identifier assigned to a network interface, used for node-to-node delivery within a single Link-layer network segment. Not routable across the internet.

**OSI model** — A seven-layer theoretical reference model (Physical, Data Link, Network, Transport, Session, Presentation, Application) used as a vocabulary framework for networking concepts.

**Payload** — The data a layer hands off to the layer above, after stripping its own header. From the perspective of any given layer, the payload is opaque.

**Physical layer** — The bottom of both the OSI and TCP/IP stacks. Converts frames to physical signals (electrical, optical, or radio) and back.

**Port** — A 16-bit number in the TCP and UDP headers that identifies which application process on a host should receive a given segment. Ports allow a single IP address to host many services simultaneously.

**Protocol** — A defined set of rules for how two peers in the same layer communicate: what headers they exchange, what each field means, and how they handle errors or state changes.

**Router** — A device that operates at the Internet layer (Layer 3). It reads IP destination addresses and forwards packets toward their destination, one hop at a time.

**Segment** — The data unit produced by the TCP Transport layer. An HTTP request (or other application payload) wrapped in a TCP header.

**Switch** — A device that operates at the Link layer (Layer 2). It forwards Ethernet frames within a local network based on MAC addresses.

**TCP (Transmission Control Protocol)** — A Transport-layer protocol that provides reliable, ordered, error-checked delivery of a byte stream between two processes. Detailed in Lesson 3.

**TCP/IP model** — A four-layer practical model (Application, Transport, Internet, Link) that describes how the internet's protocols are actually organized.

**Time to Live (TTL)** — A field in the IP header that decrements by one at each router. When it reaches zero, the packet is discarded and an ICMP "TTL exceeded" message is sent back. Prevents loops.

**Trailer** — Protocol metadata appended *after* the payload, rather than prepended. The Ethernet frame check sequence (FCS) is an example.

**UDP (User Datagram Protocol)** — A Transport-layer protocol that provides a simple, connectionless, best-effort datagram service. Detailed in Lesson 3.

---

## Going Deeper

**What to study next:**

- Read the original RFC 791 (IP) introduction section — it is short, written for humans, and defines the "best-effort" contract that every layer above IP relies on.
- Run `wireshark` (or `tcpdump` on Linux/macOS) and capture a single HTTP request. Click on any packet in Wireshark and expand the protocol tree in the detail pane. You will see exactly the encapsulation hierarchy described in this lesson: Frame → Ethernet → IP → TCP → HTTP. Every field described here will be visible.
- Look up "RFC 1122 — Requirements for Internet Hosts." It specifies what the TCP/IP layer boundaries actually mean in implementable terms.

**Bridge to Lesson 2:**

Now that you can see the Internet layer's job — routing packets using IP addresses — the natural next question is: *how are those addresses structured, and how does a router know which direction to send a packet?* That requires understanding subnets and CIDR notation, which is exactly what Lesson 2 covers. You will learn to look at an IP address and immediately know whether two hosts are on the same network, and what determines whether a packet needs a router at all.
