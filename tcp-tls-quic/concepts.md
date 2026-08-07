# TCP, TLS & QUIC — The Route Up

> Ten rungs from "what is a packet" to architect-level protocol judgment. Each rung assumes only the rungs below it. Place yourself with [the rubric](./rubric.md), then start one rung below where you think you are.

## Rung 1 — Wire Basics

**Cluster:** layering (link/IP/transport/application), packets vs segments vs datagrams, IP addresses and ports, sockets, MTU, TCP vs UDP at a glance, encapsulation.

**Handle:** *The network is a postal service that only moves postcards — everything bigger gets cut up, addressed, and reassembled.*

Lesson: [L01 — Packets, Ports & Layers](./lessons/L01-packets-ports-and-layers.md)

## Rung 2 — The Handshake

**Cluster:** the TCP 3-way handshake (SYN, SYN-ACK, ACK), initial sequence numbers, what "connection" means when the wire is stateless, the TCP state machine at a glance, teardown (FIN, RST, TIME_WAIT).

**Handle:** *A connection is just two computers agreeing on where to start counting.*

Lesson: [L02 — The TCP Three-Way Handshake](./lessons/L02-tcp-three-way-handshake.md)

## Rung 3 — Reliable Delivery

**Cluster:** ACKs and retransmission, RTO, duplicate ACKs and fast retransmit, SACK, the sliding window, receive window (rwnd), flow control vs congestion control, Nagle's algorithm.

**Handle:** *Reliability is a conversation: "got it up to byte N, send me more" — repeated forever.*

Lesson: [L03 — Reliability & Flow Control](./lessons/L03-reliability-and-flow-control.md)

## Rung 4 — Sharing the Pipe

**Cluster:** congestion window (cwnd), slow start, congestion avoidance, AIMD, loss as a congestion signal, CUBIC qualitatively, BBR qualitatively (model bandwidth + RTT instead of waiting for loss), bufferbloat intuition.

**Handle:** *TCP feels out the pipe's width by pouring faster until something spills — CUBIC watches the spill, BBR measures the pipe.*

Lesson: [L04 — Congestion Control](./lessons/L04-congestion-control.md)

## Rung 5 — The Latency Wall

**Cluster:** RTT as the unit of cost, the handshake tax on short transfers, bandwidth-delay product, why bandwidth stopped being the bottleneck, TCP head-of-line blocking, keep-alive and connection reuse.

**Handle:** *For most web traffic you're not paying for the water, you're paying for the round trips to the well.*

Lesson: [L05 — Latency & Head-of-Line Blocking](./lessons/L05-latency-and-head-of-line-blocking.md)

## Rung 6 — Locking the Channel

**Cluster:** what TLS actually provides (confidentiality, integrity, authentication), the TLS 1.3 handshake per RFC 8446 (ClientHello + key share, ServerHello, EncryptedExtensions, Certificate, CertificateVerify, Finished), ephemeral Diffie-Hellman and forward secrecy, cipher suites, what 1.3 removed from 1.2 and why.

**Handle:** *TLS 1.3 is a one-round-trip key agreement in public that eavesdroppers can watch but never solve.*

Lesson: [L06 — The TLS 1.3 Handshake](./lessons/L06-tls-13-handshake.md)

## Rung 7 — Who Do You Trust

**Cluster:** what a certificate asserts, X.509 in plain terms, leaf/intermediate/root and chain validation, certificate authorities and the trust store, expiry and common chain failures, revocation in brief (OCSP/CRL), SNI, ALPN.

**Handle:** *A certificate is a letter of introduction — you trust it because someone you already trust signed it, all the way up to a root you carry with you.*

Lesson: [L07 — Certificates & the Chain of Trust](./lessons/L07-certificates-and-chain-of-trust.md)

## Rung 8 — Skipping the Line

**Cluster:** why handshakes are worth skipping, TLS 1.3 session resumption via PSK/session tickets, 0-RTT early data, the replay problem, idempotency as the safety condition, when to enable 0-RTT and when to refuse.

**Handle:** *Resumption is a coat-check ticket: flash it and walk in — but anything you shout while walking in, an attacker can replay.*

Lesson: [L08 — Session Resumption & 0-RTT](./lessons/L08-session-resumption-and-0-rtt.md)

## Rung 9 — The UDP Rebuild

**Cluster:** protocol ossification and why the middleboxes froze TCP, QUIC per RFC 9000 (why UDP as substrate), streams as first-class transport objects, no transport-level HOL blocking, TLS 1.3 fused into the transport handshake, connection IDs and connection migration, HTTP/3 on top.

**Handle:** *QUIC is TCP + TLS rebuilt in an armored truck the middleboxes can't open — so it can finally change.*

Lesson: [L09 — QUIC & HTTP/3](./lessons/L09-quic-and-http3.md)

## Rung 10 — Choosing the Stack

**Cluster:** HTTP/1.1 vs 2 vs 3 head-to-head (multiplexing, HOL blocking at each layer, header compression, handshake cost, deployment reality), HTTP/2's TCP HOL trap on lossy links, reading a latency anomaly from first principles ("what would the trace show?"), architect judgment calls: CDN edge, mobile networks, corporate firewalls that block UDP, 0-RTT policy.

**Handle:** *Every HTTP version fixed the previous one's queue — the architect's job is knowing which queue your traffic actually waits in.*

Lesson: [L10 — HTTP Evolution & Protocol Judgment](./lessons/L10-http-evolution-and-judgment.md)
