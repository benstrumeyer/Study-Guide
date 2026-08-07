# TCP, TLS & QUIC — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where **every** descriptor is true without looking anything up. Be honest — the ladder only works if you start on the right rung.

This guide covers transport mechanics end to end: how TCP moves bytes reliably, how TLS 1.3 secures the channel, and how QUIC/HTTP-3 rebuilt the whole stack on UDP. Canon: Stevens' *TCP/IP Illustrated*, Grigorik's *High Performance Browser Networking*, RFC 8446 (TLS 1.3), RFC 9000 (QUIC).

## Level 1 — Wire Basics

- You can explain what a packet is and why data gets chopped into pieces instead of sent as one blob.
- You know an IP address identifies a machine and a port identifies a program on that machine.
- You can say in one sentence how TCP and UDP differ ("TCP is reliable and ordered, UDP is fire-and-forget").

## Level 2 — The Handshake

- You can draw the TCP 3-way handshake (SYN, SYN-ACK, ACK) from memory and say what each step establishes.
- You can explain why the handshake needs three messages, not two.
- You know what a sequence number is for and roughly what happens at connection close (FIN exchange, TIME_WAIT).

## Level 3 — Reliable Delivery

- You can explain how ACKs and retransmission turn a lossy network into a reliable byte stream.
- You can describe the sliding window and what the receive window (rwnd) advertises.
- You can distinguish flow control ("don't drown the receiver") from congestion control ("don't drown the network") without conflating them.

## Level 4 — Sharing the Pipe

- You can walk through slow start: cwnd doubles per RTT until loss or a threshold, then growth backs off.
- You can explain qualitatively how CUBIC and BBR differ — loss-based backoff versus modeling bandwidth and RTT.
- You know why a lost packet is treated as a congestion signal, and when that heuristic misfires (e.g. lossy wireless links).

## Level 5 — The Latency Wall

- You can compute a rough time budget for a fresh HTTPS request in units of RTT, and explain why RTT (not bandwidth) dominates small transfers.
- You can explain TCP head-of-line blocking: one lost segment stalls everything behind it, even unrelated data.
- You know what the bandwidth-delay product is and why it sets the window size a connection needs to fill a pipe.

## Level 6 — Locking the Channel

- You can walk through the TLS 1.3 handshake: ClientHello with key share, ServerHello, encrypted extensions, certificate, Finished — one round trip.
- You can explain what ephemeral Diffie-Hellman buys you (forward secrecy) in plain language.
- You know why TLS 1.3 is faster and safer than 1.2 (1-RTT, legacy ciphers removed, more of the handshake encrypted).

## Level 7 — Who Do You Trust

- You can explain what a certificate actually asserts and how a chain (leaf → intermediate → root) is validated.
- You know what a certificate authority is, where root certs live, and what goes wrong when a chain is incomplete or expired.
- You can explain SNI and ALPN and why each exists.

## Level 8 — Skipping the Line

- You can explain TLS 1.3 session resumption with PSKs/session tickets and what it saves.
- You can explain 0-RTT early data — and articulate the replay risk and why 0-RTT requests must be idempotent.
- You can decide, for a given endpoint, whether enabling 0-RTT is safe, and defend the call.

## Level 9 — The UDP Rebuild

- You can explain why QUIC is built on UDP (middlebox ossification) and what it re-implements in userspace.
- You can explain QUIC streams and why per-stream delivery kills transport-level head-of-line blocking.
- You can describe connection migration via connection IDs and why a phone switching Wi-Fi to LTE keeps its connection alive.

## Level 10 — Choosing the Stack

- You can compare HTTP/1.1, HTTP/2, and HTTP/3 on multiplexing, HOL blocking, header compression, and handshake cost — and pick the right one for a given workload with reasons.
- You can reason about a latency or throughput anomaly from first principles ("what would the packet trace show?") without needing Wireshark open.
- You can argue both sides of real deployment calls: HTTP/2 on a lossy mobile network, QUIC behind a corporate firewall, 0-RTT on a payments API.
- You can explain what each layer's designers were trading off, and where the next redesign pressure is building.
