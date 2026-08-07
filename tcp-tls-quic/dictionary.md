# TCP, TLS & QUIC — Dictionary

Every technical term the ladder uses, plus obvious siblings, in plain English. Alphabetized.

**0-RTT (early data)** — A TLS 1.3 / QUIC feature that lets a returning client send application data in its very first packet, before the handshake completes, using a key from a previous session. Saves a round trip but is replayable, so it's only safe for idempotent requests.

**ACK (acknowledgment)** — A message from the receiver telling the sender "I have received everything up to byte N." TCP's reliability is built on this continuous confirmation loop.

**AIMD (additive increase, multiplicative decrease)** — TCP's classic fairness strategy: grow the sending rate slowly (add a little each round trip), but cut it sharply (usually in half) when loss signals congestion.

**ALPN (Application-Layer Protocol Negotiation)** — A TLS extension where client and server agree during the handshake which application protocol (e.g., HTTP/1.1 vs HTTP/2) will run over the connection, avoiding an extra negotiation round trip.

**bandwidth-delay product (BDP)** — Link bandwidth multiplied by round-trip time: the amount of data that can be "in flight" filling the pipe at once. A sender's window must be at least this big to fully use the link.

**BBR** — Google's congestion-control algorithm that estimates the pipe's actual bandwidth and round-trip time and paces sending to match, rather than speeding up until packet loss occurs. Tends to perform well on lossy or deep-buffered paths.

**bufferbloat** — Excessive queuing delay caused by oversized buffers in routers: packets aren't dropped, they just wait in long lines, so latency balloons while loss-based congestion control never gets its "slow down" signal.

**certificate (X.509)** — A signed document binding a public key to an identity (usually a domain name), issued by a certificate authority. It's what lets a client verify it's really talking to example.com and not an impostor.

**certificate authority (CA)** — An organization trusted to verify identities and sign certificates. Browsers and operating systems ship with a list of trusted CAs (the trust store); trust in any website certificate traces back to one of them.

**chain of trust** — The validation path from a website's leaf certificate, through one or more intermediate certificates, up to a root certificate the client already trusts. Every link must be correctly signed and unexpired.

**cipher suite** — The named bundle of cryptographic algorithms a TLS connection uses (key exchange, encryption, hashing). TLS 1.3 cut the list down to a handful of modern, safe combinations.

**ClientHello** — The first message of a TLS handshake: the client announces supported versions and cipher suites and, in TLS 1.3, includes its Diffie-Hellman key share up front so the handshake can finish in one round trip.

**congestion avoidance** — The phase after slow start where TCP grows its sending rate cautiously (roughly linearly) instead of doubling, probing for extra capacity without overwhelming the network.

**congestion control** — The set of mechanisms by which a sender limits its rate to avoid overloading the network path itself (routers and links shared with everyone). Distinct from flow control, which protects only the receiver.

**congestion window (cwnd)** — The sender's own limit on how much unacknowledged data it will put in flight, adjusted continuously by the congestion-control algorithm. The actual send limit is the smaller of cwnd and the receive window.

**connection ID** — QUIC's identifier for a connection, independent of IP address and port. Because the connection is named by this ID rather than the address 4-tuple, it can survive a change of network.

**connection migration** — QUIC's ability to keep a connection alive when the client's IP address changes (e.g., phone moves from Wi-Fi to cellular), because the connection is identified by connection IDs, not addresses. TCP connections die in the same situation.

**CUBIC** — The default loss-based congestion-control algorithm in Linux and most modern stacks. It regrows the congestion window along a cubic curve after a loss: fast at first, cautious near the previous loss point, then probing beyond it.

**datagram** — A self-contained, independently routed message with no delivery guarantee — the unit UDP sends. Fire and forget.

**Diffie-Hellman (ephemeral, DHE/ECDHE)** — A key-agreement method where both sides derive the same secret from publicly exchanged values that an eavesdropper can see but can't solve. "Ephemeral" means fresh keys per connection, which is what gives forward secrecy.

**duplicate ACK** — A repeated acknowledgment for the same byte position, sent when the receiver gets out-of-order data. Several in a row tell the sender a specific segment was probably lost, triggering fast retransmit.

**encapsulation** — Wrapping data in successive layers of headers as it moves down the stack: application data inside a TCP segment, inside an IP packet, inside a link-layer frame. Each layer only reads its own wrapper.

**fast retransmit** — Resending a segment as soon as several duplicate ACKs arrive, without waiting for the retransmission timer to expire. Turns a probable loss into a quick fix instead of a long stall.

**FIN** — The TCP flag that signals "I'm done sending." Each side sends its own FIN to close its direction, making teardown a two-sided goodbye.

**flow control** — The receiver protecting itself: it advertises how much buffer space it has (the receive window), and the sender must not exceed it. About the endpoint's capacity, not the network's.

**forward secrecy** — The property that recorded traffic stays unreadable even if the server's long-term private key is later stolen, because each session's encryption keys were ephemeral and are gone. Standard in TLS 1.3.

**handshake** — The initial exchange of messages that establishes a connection or a shared secret before real data flows. TCP's takes one round trip; TLS 1.3's takes one more; QUIC fuses both into one.

**head-of-line (HOL) blocking** — When one delayed item stalls everything queued behind it. Happens in HTTP/1.1 (one response blocks the connection), and in HTTP/2 at the TCP layer (one lost packet stalls all multiplexed streams). QUIC eliminates it at the transport level by making streams independent.

**HTTP/1.1** — The classic text-based web protocol: one request at a time per connection, so browsers open several parallel connections to compensate. Introduced keep-alive so connections could be reused.

**HTTP/2** — Multiplexes many streams over a single TCP connection with binary framing and header compression (HPACK). Fixes HTTP-level HOL blocking but inherits TCP's: one lost packet stalls every stream.

**HTTP/3** — HTTP mapped onto QUIC instead of TCP. Same semantics as HTTP/2 (streams, header compression via QPACK) but with independent stream delivery, a faster combined handshake, and connection migration.

**initial sequence number (ISN)** — The randomly chosen starting byte number each side picks during the TCP handshake. Agreeing on where to start counting is, in essence, what "establishing a connection" means.

**IP address** — The network-layer address that identifies a host on the internet, used to route packets hop by hop toward their destination.

**keep-alive** — Reusing an established connection for multiple requests instead of paying the handshake tax each time. Also refers to periodic probes that keep an idle connection from being torn down.

**latency** — The time for data to travel from sender to receiver. For short web transfers it, not bandwidth, is usually the bottleneck — and it's bounded below by the speed of light.

**MTU (maximum transmission unit)** — The largest packet a link will carry (typically ~1500 bytes on Ethernet). Anything bigger must be fragmented or, better, never sent that large in the first place.

**multiplexing** — Carrying many independent streams of data over one connection, interleaved. HTTP/2 does it over TCP; QUIC does it natively with true stream independence.

**Nagle's algorithm** — A TCP option that batches small writes into fewer, fuller segments to reduce overhead. Helps chatty telnet-era traffic; adds latency for modern request/response patterns, so it's often disabled (TCP_NODELAY).

**OCSP / CRL** — The two mechanisms for checking whether a certificate has been revoked before its expiry: OCSP asks the CA about one certificate in real time; a CRL is a downloadable list of revoked certificates. Both are patchy in practice.

**ossification** — The freezing of a protocol's evolvability because middleboxes (firewalls, NATs, load balancers) inspect and enforce its visible fields, breaking anything new. The reason TCP couldn't be changed and QUIC encrypts almost everything.

**packet** — The general unit of data moved across a network; at the IP layer, an independently routed chunk with source and destination addresses.

**port** — A 16-bit number that identifies which program on a host a packet is for. An IP address gets you to the machine; the port gets you to the process.

**PSK (pre-shared key)** — In TLS 1.3, a secret both sides already hold — typically from a previous session via a session ticket — that lets them skip certificate exchange on reconnection and enables 0-RTT.

**QUIC** — A transport protocol (RFC 9000) built on UDP that provides TCP-like reliability, native multiplexed streams without transport HOL blocking, TLS 1.3 built into its handshake, and connection migration. The transport under HTTP/3.

**receive window (rwnd)** — The amount of buffer space the receiver advertises in every ACK; the flow-control limit on how much data the sender may have outstanding.

**replay attack** — Capturing legitimate encrypted data and sending it again. The core danger of 0-RTT early data: a replayed "transfer $100" executes twice, which is why 0-RTT must be limited to idempotent requests.

**retransmission** — Sending a segment again because it was never acknowledged — TCP's basic repair mechanism, triggered by timeout (RTO) or by duplicate ACKs (fast retransmit).

**RST (reset)** — A TCP flag that abruptly kills a connection with no goodbye — sent on errors, or when a packet arrives for a connection the host doesn't recognize.

**RTO (retransmission timeout)** — How long the sender waits for an ACK before assuming a segment is lost and resending it, computed from measured round-trip times. The slow, last-resort recovery path.

**RTT (round-trip time)** — The time for a packet to reach the other side and the reply to come back. The fundamental unit of cost for handshakes and short transfers.

**SACK (selective acknowledgment)** — A TCP option letting the receiver report exactly which non-contiguous byte ranges arrived, so the sender resends only the actual gaps rather than everything after the first loss.

**segment** — TCP's unit of transmission: a chunk of the byte stream with a TCP header carrying sequence numbers, ACKs, and flags.

**sequence number** — The byte-position counter TCP stamps on data so the receiver can reorder, de-duplicate, and detect gaps. Everything reliable about TCP hangs off this counter.

**ServerHello** — The server's reply in the TLS handshake: its chosen cipher suite and its key share. In TLS 1.3, everything after this message is already encrypted.

**session resumption** — Reconnecting to a server using a saved secret (session ticket / PSK) instead of redoing the full handshake with certificates, saving computation and, with 0-RTT, a round trip.

**session ticket** — An encrypted blob the server hands the client after a TLS handshake, containing what the server needs to resume the session later. The "coat-check ticket" for resumption.

**sliding window** — The mechanism letting a sender keep many segments in flight at once: as ACKs arrive, the window of allowed-outstanding bytes slides forward. Without it, throughput would be one segment per RTT.

**slow start** — TCP's opening gambit: start the congestion window small and double it every round trip until loss or a threshold, quickly discovering roughly how much the path can carry.

**SNI (Server Name Indication)** — The TLS extension where the client names the host it wants (in the ClientHello), letting one server IP present the right certificate among many sites it hosts.

**socket** — The programming abstraction for a network endpoint: an IP address plus port that an application reads from and writes to like a file.

**stream (QUIC)** — A first-class, independently ordered byte stream within a QUIC connection. Loss in one stream never stalls another — this is how QUIC kills transport-level HOL blocking.

**SYN / SYN-ACK** — The first two messages of TCP's three-way handshake: the client's SYN proposes a connection and its starting sequence number; the server's SYN-ACK acknowledges it and proposes its own.

**three-way handshake** — TCP's connection setup: SYN, SYN-ACK, ACK. One full round trip in which both sides exchange initial sequence numbers before any data flows.

**TIME_WAIT** — The TCP state where the side that closed last lingers (typically tens of seconds) to absorb stray packets from the dead connection, so they can't corrupt a new connection reusing the same ports.

**TLS (Transport Layer Security)** — The protocol that adds confidentiality (encryption), integrity (tamper detection), and authentication (certificates) on top of a transport. TLS 1.3 (RFC 8446) is the current version, with a one-round-trip handshake.

**trust store** — The list of root CA certificates shipped with a browser or operating system. Every certificate a client accepts must chain up to one of these roots.

**UDP (User Datagram Protocol)** — The minimal transport: ports and a checksum over raw IP, with no connections, ordering, or retransmission. Its very emptiness is why QUIC could build a modern transport on top of it and still pass through middleboxes.
