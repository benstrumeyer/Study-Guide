# TCP, TLS & QUIC

> From raw packets to HTTP/3: how the web's transport stack moves bytes, earns trust, and fights latency — one rung at a time.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Packets, Ports & Layers](./lessons/L01-packets-ports-and-layers.md) | The network as a postal service that only moves postcards — everything bigger gets cut up, addressed, and reassembled. |
| 2 | [The TCP Three-Way Handshake](./lessons/L02-tcp-three-way-handshake.md) | A TCP "connection" is just two machines agreeing on where to start counting bytes — the handshake is that agreement, plus the state machine around it. |
| 3 | [Reliability & Flow Control](./lessons/L03-reliability-and-flow-control.md) | How TCP turns a lossy, reordering network into a byte stream that never drops or duplicates — ACKs, timers, and a receiver-controlled window. |
| 4 | [Congestion Control](./lessons/L04-congestion-control.md) | TCP accelerates until the network pushes back — Reno-style AIMD, CUBIC, and BBR differ mainly in what counts as "pushback." |
| 5 | [Latency & Head-of-Line Blocking](./lessons/L05-latency-and-head-of-line-blocking.md) | Round trips, not bandwidth, dominate web traffic — and TCP's in-order guarantee turns one lost packet into a stalled queue. |
| 6 | [The TLS 1.3 Handshake](./lessons/L06-tls-13-handshake.md) | How two strangers agree on a secret in one round trip, in full view of everyone — and why TLS 1.3 threw out half of TLS 1.2. |
| 7 | [Certificates & the Chain of Trust](./lessons/L07-certificates-and-chain-of-trust.md) | A certificate is a signed letter of introduction; validation walks the signatures upward to a root you already carry. |
| 8 | [Session Resumption & 0-RTT](./lessons/L08-session-resumption-and-0-rtt.md) | Returning clients skip the expensive handshake; 0-RTT sends data even earlier — at the price of replayability. |
| 9 | [QUIC & HTTP/3](./lessons/L09-quic-and-http3.md) | QUIC rebuilds TCP + TLS on UDP — encrypted against middleboxes, with independent streams, a fused 1-RTT handshake, and migration-proof connections. |
| 10 | [HTTP Evolution & Protocol Judgment](./lessons/L10-http-evolution-and-judgment.md) | HTTP/1.1, 2, and 3 each fixed the previous version's queue — judgment is knowing which queue your traffic actually waits in. |
