---
title: "Networking — Fundamentals to Production: Dictionary"
tags: [networking, reference, glossary]
---

# Networking — Fundamentals to Production: Dictionary

Exhaustive, alphabetically sorted glossary. Every term defined plainly, 1–3 sentences, with a brief example where it helps. Specific version numbers, byte limits, and pricing are kept qualitative — verify current specs in official documentation.

---

## A

**A Record**
A DNS resource record that maps a hostname to an IPv4 address. When your browser looks up `example.com`, the authoritative DNS server returns an A record such as `93.184.216.34`. Multiple A records for the same hostname enable simple round-robin load distribution.

**ACK (Acknowledgement)**
A TCP control flag and field indicating that the receiver has successfully received data up to a given sequence number. Every TCP segment (after the initial SYN) carries an ACK flag set, and the acknowledgement number field tells the sender which byte the receiver expects next.

**ACL (Access Control List)**
An ordered list of rules applied to network traffic, each rule specifying match criteria (source IP, destination port, protocol) and an action (permit or deny). ACLs are used on routers, firewalls, and cloud security groups to enforce ingress and egress policy. Rules are evaluated top-to-bottom; the first match wins.

**Address Resolution Protocol (ARP)**
A layer-2 protocol used on IPv4 networks to discover the MAC address of a host given its IP address. A host broadcasts "who has 192.168.1.1?" and the owner replies with its MAC address; the result is cached in the sender's ARP table. ARP has no authentication, making it vulnerable to ARP spoofing.

**Anycast**
A routing technique where the same IP address is announced from multiple geographic locations, and the network routes each client to the topologically nearest instance. CDNs and DNS resolvers use anycast so that queries automatically land on a close server without the client knowing about the others.

**Asymmetric Encryption**
Encryption that uses a mathematically linked key pair: a public key (shareable) for encryption and a private key (secret) for decryption (or vice versa for signatures). It is computationally expensive, so TLS uses asymmetric cryptography only during the handshake to exchange or agree on a symmetric session key.

**Authoritative Name Server**
A DNS server that holds the definitive records for a specific zone (e.g., `example.com`). When a recursive resolver cannot answer from cache, it eventually reaches the authoritative server, which returns the actual record — not a referral. Contrast with a recursive resolver, which fetches on the client's behalf.

**Autonomous System (AS)**
A collection of IP prefixes under the administrative control of a single organization, identified by an Autonomous System Number (ASN). BGP is the protocol that exchanges routing information between autonomous systems on the internet. Examples: a major ISP, a cloud provider, or a large enterprise.

---

## B

**Bandwidth**
The maximum data-transfer capacity of a network link, typically measured in bits per second (Kbps, Mbps, Gbps). Bandwidth is a ceiling, not a guarantee; actual throughput is often lower due to overhead, congestion, and protocol inefficiencies. Do not confuse bandwidth with latency — a high-bandwidth link can still have high latency.

**Bandwidth-Delay Product (BDP)**
The product of a link's bandwidth and its round-trip time, representing the amount of data "in flight" at any moment when the pipe is full. For example, a 1 Gbps link with a 100 ms RTT has a BDP of ~12.5 MB. TCP's receive window must be at least this large to fully utilize such a link.

**BGP (Border Gateway Protocol)**
The exterior routing protocol that exchanges reachability information between autonomous systems on the internet. BGP routers advertise IP prefixes they can reach; each AS selects best paths based on policy, path attributes, and AS-path length. BGP is often called "the protocol that runs the internet."

---

## C

**Cache Hit**
A cache hit occurs when a requested resource (DNS record, HTTP response, CDN object) is found in the cache and served without contacting the origin. A high cache-hit ratio reduces latency and origin load. The complement is a cache miss, which requires a round-trip to the source.

**Cache Invalidation**
The process of removing or marking stale a cached entry before its TTL expires. Invalidation strategies include purging by key, surrogate/cache-tag invalidation, and versioned URLs. Cache invalidation is notoriously tricky because you must coordinate the cache, the origin, and any in-flight requests.

**CDN (Content Delivery Network)**
A geographically distributed set of servers that caches and serves content closer to end users, reducing latency and origin load. CDNs handle static assets (images, scripts), stream video, and increasingly run edge compute. Examples include Cloudflare, Fastly, and AWS CloudFront — check current provider docs for feature specifics.

**Certificate**
A digital document (typically X.509) that binds a public key to an identity (domain name, organization) and is signed by a certificate authority. Browsers and TLS clients verify the certificate to confirm they are talking to the intended server. Certificates have a validity period; expired certificates cause TLS errors.

**Certificate Authority (CA)**
A trusted entity that issues and signs digital certificates, vouching that the public key in a certificate belongs to the stated identity. Browsers ship a built-in list of trusted root CAs. Domain Validation (DV) CAs verify domain control only; Organization Validation (OV) and Extended Validation (EV) CAs perform additional vetting.

**Chain of Trust**
The hierarchical sequence of certificates from a root CA through zero or more intermediate CAs down to the end-entity (leaf) certificate. A TLS client validates the chain by verifying each signature until it reaches a trusted root. Intermediate CAs exist so root keys can be kept offline for security.

**CIDR (Classless Inter-Domain Routing)**
A notation for specifying IP address blocks that replaces the old Class A/B/C system. Written as an IP address followed by a prefix length (e.g., `192.168.1.0/24`), where the prefix length indicates how many leading bits are the network portion. CIDR allows flexible block sizes, reducing address waste and routing table size.

**Congestion Control**
A set of TCP algorithms that reduce the sender's transmission rate when network congestion is detected, preventing collapse. Algorithms such as CUBIC, BBR, and Reno use packet loss or delay signals to probe available bandwidth and back off when the network signals overload. This is distinct from flow control, which is receiver-driven.

**CNAME (Canonical Name Record)**
A DNS record type that aliases one hostname to another. For example, `www.example.com CNAME example.com` means resolvers should look up `example.com` to find the address. A CNAME cannot coexist with other record types at the same name and cannot be used at the zone apex in standard DNS (some providers offer proprietary workarounds).

---

## D

**Default Gateway**
The router a host sends packets to when the destination IP address is not on the local subnet. Every host needs a default gateway configured (or learned via DHCP) to reach the rest of the internet. If the default gateway is unreachable, off-subnet traffic fails entirely.

**DHCP (Dynamic Host Configuration Protocol)**
A protocol that automatically assigns IP addresses, subnet masks, default gateways, and DNS server addresses to hosts on a network. A client broadcasts a DHCP Discover message; the DHCP server responds with an offer; the client accepts; the server acknowledges (DORA handshake). Leases are time-limited and must be renewed.

**dig**
A command-line DNS query tool (`Domain Information Groper`) that sends queries to DNS servers and displays the full response, including answer, authority, and additional sections. `dig example.com A` queries for A records; `dig @8.8.8.8 example.com` directs the query to a specific resolver. Invaluable for debugging DNS propagation and misconfiguration.

**DNS (Domain Name System)**
A hierarchical, distributed database that translates human-readable hostnames (e.g., `example.com`) into IP addresses (and vice versa, and more). DNS is organized into zones delegated from the root down through TLDs to individual domain authoritative servers. Nearly every network connection begins with a DNS lookup.

**DNS Caching**
The temporary storage of DNS query results by resolvers and operating systems to avoid repeated lookups. Each cached record is held for its TTL; after expiry the resolver must re-query. Aggressive caching reduces latency and resolver load, but slows propagation when records change.

**DNS over HTTPS (DoH)**
A protocol that wraps DNS queries inside HTTPS, preventing eavesdropping and tampering by network intermediaries. Queries look like ordinary HTTPS traffic to observers. DoH improves privacy but bypasses network-level DNS filtering, which is controversial in enterprise environments.

**DNS over TLS (DoT)**
Similar to DoH in privacy goals, but runs DNS over a dedicated TLS connection on a well-known port rather than over HTTPS. Easier for network admins to identify and optionally filter than DoH.

---

## E

**Encapsulation**
The process of wrapping a higher-layer protocol's data unit inside the data unit of a lower layer, adding headers (and sometimes trailers) at each step. For example, HTTP data becomes the payload of a TCP segment, which becomes the payload of an IP packet, which becomes the payload of an Ethernet frame. Decapsulation is the reverse on the receiving side.

**Ethernet**
The dominant link-layer (layer 2) technology for wired local area networks, standardized in IEEE 802.3. Ethernet frames carry source and destination MAC addresses, a type/length field, a payload (typically an IP packet), and a CRC trailer. Modern Ethernet runs at speeds from 10 Mbps to 400 Gbps and beyond; check current IEEE specs.

---

## F

**Flow Control**
A TCP mechanism by which the receiver tells the sender how much buffer space is available (the receive window), preventing the sender from overwhelming it. If the receiver's buffer fills up, it advertises a window of zero, pausing transmission until space frees up. This is receiver-driven, unlike congestion control which is sender-driven.

**Forward Proxy**
A proxy server that sits between clients and the internet, forwarding client requests on their behalf. Common uses include content filtering, caching, and anonymizing outbound traffic. The origin server sees the proxy's IP, not the client's. Contrast with a reverse proxy, which sits in front of servers.

**Fragmentation**
The process of splitting an IP packet into smaller pieces (fragments) when it exceeds the MTU of a link on its path. Each fragment is reassembled at the destination. Fragmentation is generally avoided in modern networks through Path MTU Discovery; it adds overhead and can cause subtle failures if firewalls block ICMP.

**Full-Duplex**
A communication mode where data flows in both directions simultaneously over the same link. Modern switched Ethernet is full-duplex; both sides can transmit at line rate without collisions. Contrast with half-duplex, where only one side transmits at a time.

---

## G

**Gateway**
A network node that connects two different networks and translates between protocols or address spaces as needed. In everyday usage, "gateway" usually refers to the default gateway (the local router). In broader usage it can mean any boundary device including application-layer API gateways.

---

## H

**Head-of-Line Blocking**
A condition where a queue's first item blocks all subsequent items from being processed, even if later items could proceed independently. In HTTP/1.1, one slow response on a TCP connection blocks all subsequent responses on that connection. HTTP/2 and HTTP/3 use multiplexing to mitigate this at the application layer; HTTP/3 over QUIC eliminates it at the transport layer as well.

**Header**
Metadata prepended to a protocol data unit, describing how to handle the payload. A TCP header contains source and destination ports, sequence and acknowledgement numbers, flags, and window size. An IP header contains source and destination addresses, TTL, and protocol. Headers are consumed and stripped at each layer.

**Health Check**
A periodic probe sent by a load balancer or monitoring system to verify that a backend server is alive and able to serve traffic. Common forms include TCP connect checks, HTTP GET checks (expecting a specific status code), and custom application-level checks. Servers failing health checks are removed from the rotation.

**Host**
Any device with a network interface and an IP address that participates in network communication, typically an endpoint (computer, server, phone) rather than a router. In TCP/IP documentation, "host" usually means a non-forwarding device. Routers are sometimes called "intermediate systems" to distinguish them.

**HTTP/1.1**
The version of HTTP that introduced persistent connections (keep-alive) and chunked transfer encoding, standardized in RFC 7230–7235. Requests and responses are plain text; a single TCP connection can issue multiple sequential requests but cannot pipeline effectively in practice. Head-of-line blocking at the protocol level limited concurrency.

**HTTP/2**
A binary, multiplexed revision of HTTP that sends multiple request/response streams over a single TCP connection simultaneously, eliminating HTTP-level head-of-line blocking. It also adds header compression (HPACK) and server push. HTTP/2 still suffers TCP-level head-of-line blocking; see HTTP/3 for the fix.

**HTTP/3**
The version of HTTP that runs over QUIC instead of TCP, eliminating TCP-level head-of-line blocking and enabling faster connection establishment. HTTP/3 retains HTTP/2's stream multiplexing and header compression (QPACK). Connection migration allows a session to survive IP address changes (e.g., switching from Wi-Fi to cellular).

**HTTPS**
HTTP carried over a TLS connection, providing encryption, authentication, and integrity. The TLS handshake happens before any HTTP exchange. Browsers flag non-HTTPS pages as insecure; most APIs and production services require HTTPS.

---

## I

**ICMP (Internet Control Message Protocol)**
A network-layer protocol used to send error messages and operational information, not user data. `ping` uses ICMP Echo Request/Reply to test reachability; `traceroute` uses ICMP Time Exceeded messages. Blocking ICMP entirely can break Path MTU Discovery and other diagnostic functions.

**IP Address**
A numerical label assigned to each network interface, used for addressing and routing at the network layer. IPv4 addresses are 32 bits (dotted-decimal, e.g., `192.168.1.1`); IPv6 addresses are 128 bits (colon-hexadecimal, e.g., `2001:db8::1`). An IP address identifies both a host and the network it belongs to.

**IPv4**
Internet Protocol version 4, using 32-bit addresses that allow roughly 4.3 billion unique values. IPv4 address exhaustion drove the development of NAT and eventually IPv6. The header includes TTL, protocol, source/destination addresses, and optional fields for fragmentation.

**IPv6**
Internet Protocol version 6, using 128-bit addresses — a vastly larger address space than IPv4. IPv6 simplifies the header (no checksum, no fragmentation fields at the base layer), mandates support for IPsec, and uses Neighbor Discovery Protocol instead of ARP. Adoption is widespread but not universal; dual-stack operation (both IPv4 and IPv6) is common.

---

## J

**Jitter**
The variation in packet arrival times, often measured as the standard deviation or mean absolute deviation of one-way delay. High jitter degrades real-time applications (VoIP, video calls, gaming) because packets may arrive out of order or in bursts. Jitter buffers compensate at the cost of increased latency.

---

## K

**Keep-Alive**
An HTTP/1.1 mechanism (and TCP option) that keeps a connection open after a request/response cycle so subsequent requests reuse it without a new TCP handshake. HTTP/1.1 enables keep-alive by default. Without it, each HTTP request requires a fresh TCP and TLS handshake, dramatically increasing latency.

---

## L

**L4 (Layer 4) Load Balancer**
A load balancer that operates at the transport layer, distributing connections based on IP address and port number without inspecting the payload. Very fast and efficient because it performs no application-level parsing. Limited to routing decisions that don't require understanding of URLs, cookies, or HTTP headers.

**L7 (Layer 7) Load Balancer**
A load balancer that operates at the application layer, able to route based on HTTP headers, URL paths, cookies, or request body content. More flexible than L4 (e.g., route `/api/` to one backend, `/static/` to another), but adds processing overhead. Also called an application load balancer.

**Latency**
The time delay between a request being sent and a response beginning to arrive, typically measured in milliseconds. Latency is bounded below by the speed of light (propagation delay) plus hardware processing time. It differs from bandwidth: a satellite link can have high bandwidth but also very high latency.

**Link Layer**
Layer 2 in both the OSI and TCP/IP models, responsible for node-to-node delivery of frames within the same network segment. The link layer handles MAC addressing, framing, and error detection on a single hop. Ethernet and Wi-Fi (802.11) are the most common link-layer technologies.

**Load Balancer**
A device or software component that distributes incoming network traffic across multiple backend servers to improve availability and scalability. Load balancers monitor backend health, remove failed servers from rotation, and may provide TLS termination, session persistence, and request routing. Can operate at L4 or L7.

**Loopback**
A virtual network interface present on every host, used for communication within the same machine. The IPv4 loopback address is `127.0.0.1`; the IPv6 equivalent is `::1`; the hostname `localhost` conventionally resolves to these. Traffic to/from loopback never leaves the host's network stack.

---

## M

**MAC Address (Media Access Control Address)**
A 48-bit hardware identifier assigned to a network interface card, used for addressing within a single network segment at the link layer. Written as six colon- or hyphen-separated hexadecimal pairs (e.g., `00:1A:2B:3C:4D:5E`). Switches use MAC addresses to forward frames to the correct port; MAC addresses are not routed beyond the local segment.

**Maximum Transmission Unit (MTU)**
The largest payload size (in bytes) that a given link layer can carry in one frame. Standard Ethernet MTU is 1500 bytes; jumbo frames extend this. If an IP packet exceeds the MTU, it must be fragmented or the packet is dropped and an ICMP "fragmentation needed" message is sent back.

**Multiplexing**
Sending multiple logical streams of data over a single physical connection. HTTP/2 and HTTP/3 multiplex multiple request/response streams over one connection, so a slow response does not block others. TCP/IP multiplexes multiple application streams over a shared network by using port numbers.

---

## N

**NAT (Network Address Translation)**
A technique where a router rewrites IP addresses (and usually port numbers) in packet headers as they pass through, allowing many private-addressed hosts to share one public IP. The NAT device maintains a translation table to map outbound connections to internal hosts and route returning packets correctly. NAT is ubiquitous in home and office routers.

**Network Layer**
Layer 3 in the OSI model, responsible for logical addressing and routing packets across multiple hops between networks. IP is the dominant network-layer protocol. Routers operate at layer 3, making forwarding decisions based on IP destination addresses.

**nslookup**
A command-line tool for querying DNS servers, available on most operating systems. Simpler than `dig` but less detailed in output. `nslookup example.com` returns A records; `nslookup -type=MX example.com` queries MX records. `dig` is generally preferred for troubleshooting.

---

## O

**Origin Server**
In CDN terminology, the authoritative server that holds the canonical copy of content. When a CDN edge node does not have a cached copy (cache miss), it fetches from the origin. Protecting the origin from direct traffic is a key CDN benefit — during attacks or traffic spikes the CDN absorbs the load.

**OSI Model (Open Systems Interconnection Model)**
A seven-layer conceptual framework for understanding and designing network protocols: Physical, Data Link, Network, Transport, Session, Presentation, Application. It is a reference model rather than a strict implementation guide; real protocols often span or blur layers. Useful for diagnosing where in the stack a problem originates.

---

## P

**Packet**
The fundamental unit of data transmitted over an IP network. A packet consists of a header (containing routing and control information) and a payload (the data being transported). IP packets are independently routed, may take different paths, and may arrive out of order.

**Packet Capture**
Recording the raw packets traversing a network interface for later analysis. Tools like `tcpdump` or Wireshark perform packet captures. Captures are invaluable for debugging protocol issues, confirming encryption is active, and diagnosing latency problems — but contain sensitive data, so handle with care.

**Packet Loss**
The failure of one or more transmitted packets to reach their destination. Causes include congestion (queue overflow), faulty hardware, and wireless interference. TCP detects packet loss via missing acknowledgements and triggers retransmission; UDP applications must handle loss themselves.

**Path MTU Discovery (PMTUD)**
A mechanism by which a host discovers the smallest MTU along the path to a destination, allowing it to send packets sized to avoid fragmentation. The host sends large packets with the "Don't Fragment" bit set; if a router cannot forward them it sends an ICMP "fragmentation needed" message, and the host retries with a smaller size.

**Payload**
The actual data carried by a packet or frame, excluding headers and trailers. From a TCP perspective, the payload is the application data (e.g., HTTP request bytes). Each protocol layer treats the layer above's header + payload as its own payload. The term is relative to which layer you're standing at.

**ping**
A network diagnostic command that sends ICMP Echo Request packets to a host and reports round-trip time and packet loss. `ping 8.8.8.8` tests basic IP reachability; responses include RTT per packet. Some hosts block ICMP, so no response does not always mean the host is down.

**Port**
A 16-bit unsigned integer (0–65535) that identifies a specific process or service on a host at the transport layer. IP routes packets to a host; the port identifies which application receives them. Well-known ports (0–1023, e.g., 80 for HTTP, 443 for HTTPS, 22 for SSH) are assigned by IANA; registered and ephemeral ports fill the rest.

**Port Forwarding**
A NAT technique that maps an external IP:port to an internal host:port, allowing inbound connections from the internet to reach a host behind NAT. Example: forwarding external port 8080 to internal `192.168.1.10:80`. Required for hosting servers behind a home or office router.

**Private Address Range**
IP address blocks reserved for use within private networks, not routable on the public internet. IPv4 private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. IPv6 uses Unique Local Addresses (`fc00::/7`). Routers discard packets with private source addresses arriving from the internet.

**Protocol**
A set of rules governing the format, timing, sequencing, and error-checking of data exchanged between network entities. Protocols exist at every layer (Ethernet, IP, TCP, HTTP, TLS, DNS). Both ends must implement the same protocol to communicate.

---

## Q

**QUIC**
A modern transport protocol developed by Google and standardized by the IETF, designed to replace TCP for HTTP/3. QUIC runs over UDP, encrypts all headers and payload (TLS 1.3 is integral), and supports multiplexed streams without head-of-line blocking. Connection establishment is faster: a new connection often takes one round trip (0-RTT for resumed sessions).

---

## R

**Receive Window**
A TCP flow-control field advertising how many bytes the receiver is prepared to accept in its buffer. The sender may not have more than this many unacknowledged bytes in flight. A small receive window throttles throughput; it must be at least as large as the bandwidth-delay product to saturate a fast, long-latency link. Window scaling (RFC 7323) extends the field beyond 64 KB.

**Recursive Resolver**
A DNS server (often run by an ISP, company, or public provider such as 8.8.8.8) that accepts queries from clients and performs the full lookup on their behalf: querying root servers, TLD servers, and authoritative servers in sequence. The resolver caches answers and returns the final result to the client.

**Retransmission**
TCP's mechanism for recovering lost data: if the sender does not receive an acknowledgement for a segment within a timeout period (RTO), or receives duplicate ACKs signaling a gap, it retransmits the unacknowledged segment. Retransmission adds latency and, combined with congestion control, reduces throughput.

**Reverse Proxy**
A server that sits in front of backend services, accepting client requests and forwarding them to the appropriate backend. From the client's perspective it appears to be the origin server. Common uses include load balancing, TLS termination, caching, compression, and authentication. Nginx and HAProxy are popular reverse proxies.

**Round-Trip Time (RTT)**
The time for a packet to travel from sender to receiver and for an acknowledgement to return — the full round trip. RTT includes propagation delay, transmission delay, and queuing. TCP uses RTT measurements to calculate retransmission timeouts. High RTT degrades interactive protocols more than bulk transfer.

**Routing**
The process of selecting a path through a network for traffic to travel from source to destination. Routers examine the destination IP address of each packet and consult their routing table to decide which interface to forward it on. Routing can be static (manually configured) or dynamic (learned via protocols like OSPF or BGP).

**Routing Table**
A data structure in a router (or host) that maps destination IP prefixes to next-hop addresses and outgoing interfaces. The longest-matching prefix wins when multiple entries match. A default route (`0.0.0.0/0` for IPv4) acts as the catch-all for destinations not otherwise listed.

---

## S

**Sequence Number**
A 32-bit number in the TCP header that identifies the position of the first byte of the segment's payload in the overall byte stream. The receiver uses sequence numbers to reassemble out-of-order segments and detect duplicates. The initial sequence number (ISN) is chosen randomly to reduce collision risk.

**SNI (Server Name Indication)**
A TLS extension that allows the client to announce the target hostname at the start of the TLS handshake, before the server sends its certificate. This enables a single server with one IP address to host multiple TLS-enabled domains and present the correct certificate for each. Without SNI, only one certificate per IP would be possible.

**Socket**
A software abstraction representing one endpoint of a network connection, identified by an IP address plus a port number. A TCP connection is uniquely identified by the four-tuple: (source IP, source port, destination IP, destination port). Sockets are the API through which applications send and receive data over the network.

**Stateful Firewall**
A firewall that tracks the state of network connections (TCP handshake progression, UDP pseudo-sessions, ICMP flows) and allows return traffic automatically for established connections. This contrasts with a stateless ACL that evaluates each packet independently. Stateful inspection significantly reduces the complexity of firewall rules.

**Sticky Session (Session Affinity)**
A load-balancer feature that routes all requests from the same client to the same backend server, typically based on a cookie or source IP. Necessary for applications that store session state in memory on the server. Reduces flexibility for horizontal scaling; stateless backends with a shared cache or database are generally preferred.

**Subnet**
A logical subdivision of an IP network, sharing a common network prefix. Hosts within a subnet can communicate directly at layer 2; traffic to other subnets must go through a router. Subnetting allows network administrators to segment traffic, apply policy, and conserve IP space.

**Subnet Mask**
A 32-bit value (for IPv4) that distinguishes the network portion of an IP address from the host portion. Written in dotted-decimal (e.g., `255.255.255.0`) or as a CIDR prefix length (`/24`). Performing a bitwise AND of an IP address with its subnet mask yields the network address.

**Symmetric Encryption**
Encryption where the same key is used for both encryption and decryption. Much faster than asymmetric encryption; used for bulk data encryption during a TLS session after the handshake has established a shared secret. Common symmetric algorithms include AES-GCM and ChaCha20-Poly1305 — verify current recommendations in security literature.

---

## T

**TCP (Transmission Control Protocol)**
A connection-oriented, reliable, byte-stream transport-layer protocol. TCP provides ordered delivery, error detection, retransmission, flow control, and congestion control. It is the foundation for HTTP, HTTPS, SSH, SMTP, and most other application protocols that require reliability. Connection setup requires a three-way handshake; teardown uses a four-step FIN/ACK exchange.

**TCP/IP Model**
A practical four-layer model describing the internet's protocol stack: Link (or Network Access), Internet, Transport, and Application. Less abstract than the seven-layer OSI model; it maps directly to real-world protocols (Ethernet → IP → TCP/UDP → HTTP). Most networking education uses OSI for concepts and TCP/IP for implementation.

**tcpdump**
A command-line packet capture and analysis tool available on most Unix-like systems. `tcpdump -i eth0 port 443` captures TLS traffic on interface eth0. Output shows packet headers; captured data can be saved to a `.pcap` file and opened in Wireshark for detailed analysis. Requires elevated privileges.

**Three-Way Handshake**
The TCP connection-establishment process: (1) client sends SYN with its initial sequence number; (2) server replies with SYN-ACK, acknowledging the client's sequence number and sending its own; (3) client replies with ACK. After this exchange both sides are synchronized and data transfer can begin. Takes one full RTT.

**TLS (Transport Layer Security)**
A cryptographic protocol that provides authentication, confidentiality, and integrity over a network connection. TLS replaced SSL and is the security layer beneath HTTPS. The handshake negotiates cipher suites, authenticates the server (and optionally the client) via certificates, and establishes session keys. TLS 1.3 streamlined the handshake to one round trip.

**TLS Termination**
The process of decrypting incoming TLS traffic at an intermediary (load balancer, reverse proxy, CDN edge node) rather than at the backend server. After termination, traffic may travel to backends in plaintext or be re-encrypted. Centralizing TLS termination simplifies certificate management and allows the proxy to inspect and route HTTP content.

**traceroute (tracert on Windows)**
A diagnostic command that discovers the sequence of routers (hops) a packet traverses from source to destination, along with the RTT to each hop. It works by sending packets with incrementally increasing TTL values; each router that decrements TTL to zero sends back an ICMP Time Exceeded message revealing its identity. Useful for identifying where latency or packet loss occurs in the path.

**TTL (Time To Live)**
In IP, a hop-count field in the IP header decremented by each router; the packet is discarded when it reaches zero, preventing infinite routing loops. In DNS, TTL is the number of seconds a resolver may cache a record before re-querying. Shorter DNS TTLs enable faster propagation of changes at the cost of more resolver queries.

---

## U

**UDP (User Datagram Protocol)**
A connectionless, unreliable transport-layer protocol that sends discrete datagrams with no handshake, ordering, or retransmission. Lower overhead than TCP; suitable for latency-sensitive applications (DNS, VoIP, video streaming, gaming) where occasional loss is acceptable or handled by the application. QUIC is built on top of UDP.

---

## V

**VLAN (Virtual LAN)**
A logical network segment created by tagging Ethernet frames (IEEE 802.1Q) so that devices on the same physical switch can be isolated into separate broadcast domains. VLANs allow network segmentation without separate physical hardware, improving security and reducing broadcast traffic.

**VPN (Virtual Private Network)**
A technology that creates an encrypted, authenticated tunnel over a public network, allowing remote hosts to communicate as if they were on the same private network. Common protocols include WireGuard, OpenVPN, and IPsec. Corporate VPNs grant remote employees access to internal resources; consumer VPNs route traffic through an exit node to mask the user's IP.

---

## W

**Wildcard Certificate**
A TLS certificate that covers a domain and all its immediate subdomains, denoted with an asterisk (e.g., `*.example.com` matches `api.example.com` and `www.example.com` but not `sub.api.example.com`). Simplifies certificate management when many subdomains are needed. Cannot be used for the apex domain itself without including it explicitly.

---

## Z

**Zero-RTT (0-RTT)**
A TLS 1.3 and QUIC feature allowing a client to send application data in the very first packet of a resumed connection, without waiting for the handshake to complete. This eliminates the handshake round trip for returning clients at the cost of limited replay-attack protection. Server operators must weigh the performance gain against the security implications.

---

*Accuracy note: specific byte limits, version numbers, and benchmarks evolve — always verify against the relevant RFC, vendor documentation, or official specification for current values.*
