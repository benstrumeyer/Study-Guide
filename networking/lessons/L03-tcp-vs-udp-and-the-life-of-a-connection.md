# TCP vs. UDP — Reliability, Ports, and the Life of a Connection
> **The transport contract**: TCP promises every byte arrives in order; UDP promises only to try.

**Tier:** Novice  ·  **Lesson handle:** Narrate a TCP connection from SYN to FIN using a state diagram, identifying the handshake, a retransmission, and teardown; then justify, for three sample workloads (file download, live voice, DNS query), whether you'd build on TCP or UDP and why.

---

## Intuition

In the previous rung you learned that IP addresses locate machines, and subnets describe which machines are "nearby." But a machine runs dozens of programs simultaneously — your browser, your Slack client, a background update service, maybe a local database. When a packet arrives at your laptop, something has to route it to the right program. That something is the **transport layer**, and its first job is a surprisingly simple invention: the **port number**.

Think of an IP address as the street address of an apartment building, and the port number as the apartment number. The postal carrier (the network) gets the package to the building. The building directory (the OS networking stack) looks at the apartment number and slides it under the right door. Without apartment numbers, every resident would have to sort through every piece of mail.

Now, the building metaphor breaks down when we ask: what kind of delivery service are we using? Here the two protocols diverge dramatically.

**UDP is a courier who throws your envelope through the mail slot and walks away.** They don't ring the bell. They don't wait for a signature. They don't even confirm the building exists before throwing. If the envelope lands in the recycling bin, the courier never finds out. But they're fast — no waiting, no back-and-forth.

**TCP is a courier with a completely different philosophy.** Before delivering anything, they call ahead: "I'm about to deliver a package, are you ready?" The recipient says yes. The courier says great, I'll be right there. Only then does delivery begin. Every package gets a receipt. If the courier doesn't get a receipt within a certain time, they redeliver. They also keep the packages numbered so the recipient can reassemble them in order even if they arrived scrambled. This is slower and more expensive, but at the end you know with certainty that the complete shipment arrived intact.

Neither courier is better in the abstract. The question is always: what does your application need?

---

## What's Actually Happening

### Ports and Sockets: Demultiplexing Traffic

Every TCP or UDP packet carries four fields that together form a **connection identifier**:

- Source IP address
- Source port
- Destination IP address
- Destination port

The operating system uses all four fields together — this is called a **4-tuple** — to decide which process owns this traffic. Two connections between the same two machines are distinguished entirely by port numbers. This is why your browser can have dozens of open connections to the same web server simultaneously: each one has a different source port chosen by the OS when the connection opened.

**Well-known ports** (0–1023) are reserved by convention for standard services: port 80 for HTTP, port 443 for HTTPS, port 22 for SSH, port 53 for DNS. Your OS will usually refuse to bind to these without administrator privileges, because binding a well-known port is a declaration that you are that service.

**Ephemeral ports** (roughly 1024–65535, exact range varies by OS) are temporary ports the OS assigns to client connections. When your browser connects to a server on port 443, your OS picks a free ephemeral port on your machine — say, 54321 — to be the source port. The 4-tuple is then (your-IP:54321, server-IP:443). When the connection closes, that ephemeral port is freed for reuse.

A **socket** is the OS object that binds a process to a particular (IP, port) pair. When a server process calls `listen()` on port 8080, it is registering with the OS: "give me all incoming traffic destined for port 8080." The OS maintains a table of these bindings. When a packet arrives, the kernel walks the table, finds the owning socket, and hands the data to the attached process.

---

### UDP: The Stateless Sender

UDP adds almost nothing beyond IP. Its header contains just: source port, destination port, length, and a checksum. That's it. Four fields, eight bytes total.

When you send a UDP datagram:
1. Your application writes data to a UDP socket.
2. The OS wraps it in a UDP header and hands it to IP.
3. IP wraps it in an IP header and routes it toward the destination.
4. If it arrives, the destination OS strips the IP and UDP headers and delivers the data to the process listening on that destination port.
5. If it doesn't arrive — packet dropped somewhere in transit, router buffer overflow, physical error — nothing happens. The sender never knows.

UDP is **stateless**. The sender and receiver share no notion of a "connection." Every datagram stands alone. There is no ordering guarantee: if you send datagrams A, B, C, the receiver might get C, A, B, or just B, or none of them.

This sounds terrible. It's actually perfect for a surprising number of applications, which we'll cover in the workflow section.

---

### TCP: The Reliable Stream

TCP turns the unreliable IP layer into a reliable, ordered, byte-stream abstraction. It does this through several interlocking mechanisms.

#### The Three-Way Handshake

Before any data moves, TCP establishes a **connection** with a three-message dance:

```
Client                          Server
  |                               |
  |--- SYN (seq=1000) ----------->|   "I want to talk. I'll start numbering at 1000."
  |                               |
  |<-- SYN-ACK (seq=5000,        |   "OK. I'll start at 5000. Got your 1000,
  |            ack=1001) ---------|    expecting 1001 next."
  |                               |
  |--- ACK (ack=5001) ----------->|   "Got your 5000, expecting 5001. Let's go."
  |                               |
  |         [data flows]          |
```

The **SYN** (synchronize) flag announces the connection and carries the sender's **Initial Sequence Number (ISN)** — a random-ish starting value chosen to prevent old packets from a previous connection being mistaken for new ones. The **ACK** (acknowledge) flag carries the next sequence number the sender expects from the other side.

After the handshake both sides have agreed on starting sequence numbers in both directions, and the connection is **ESTABLISHED**. This back-and-forth costs one round trip before data can flow — a cost that becomes significant when you chain many small connections (see rung 6 on HTTP/1.1 vs. HTTP/2).

#### Sequence Numbers and Acknowledgements

Every byte of data in a TCP stream carries a **sequence number**. The receiver tracks which bytes it has received and sends back an **ACK** saying "I've received everything up to byte N, send me N+1 next." This cumulative acknowledgement scheme means:

- If a segment is lost, the receiver keeps ACKing the last contiguous byte it received, and the sender eventually notices it never got an ACK past that point.
- If segments arrive out of order, the receiver can buffer them and wait for the missing piece before delivering to the application.
- Duplicate segments are detected and discarded because the sequence number reveals they've already been received.

#### Retransmission

TCP uses a **retransmission timeout (RTO)** — an estimate of how long a round trip takes (the RTT, round-trip time) plus some margin. If the sender doesn't receive an ACK for a segment before the RTO expires, it retransmits. The RTO is adaptive: TCP keeps measuring actual RTT samples and adjusts the timeout, so a connection that suddenly experiences more delay will retransmit less aggressively.

A more efficient signal is **duplicate ACKs**: if the receiver gets segment 3 after having already received segments 1, 2, and 4 (so 3 was out-of-order), it keeps sending ACK=3 for every subsequent segment it gets. Three duplicate ACKs in a row is a strong signal that segment 3 was lost, so TCP retransmits it immediately without waiting for the RTO. This is called **fast retransmit**.

Here is a simplified picture of what a packet capture (`tcpdump` or Wireshark) looks like during a retransmission:

```
Time    Src       Dst       Info
0.000   client    server    TCP SYN seq=0
0.020   server    client    TCP SYN-ACK seq=0 ack=1
0.021   client    server    TCP ACK ack=1
0.022   client    server    [segment 1] seq=1   len=1448
0.022   client    server    [segment 2] seq=1449 len=1448
0.022   client    server    [segment 3] seq=2897 len=1448   <-- LOST
0.022   client    server    [segment 4] seq=4345 len=1448
0.035   server    client    TCP ACK ack=2897               <-- dup ACK 1
0.035   server    client    TCP ACK ack=2897               <-- dup ACK 2
0.035   server    client    TCP ACK ack=2897               <-- dup ACK 3
0.036   client    server    [TCP Retransmission] seq=2897  <-- fast retransmit
0.055   server    client    TCP ACK ack=5793               <-- caught up
```

The receiver doesn't discard segments 4, 5, 6... while waiting for 3. It buffers them, and once it finally gets 3 it can deliver the whole in-order run to the application.

#### Flow Control: The Receive Window

If the sender could blast data as fast as its network card allowed, it might overwhelm the receiver. The receiver's kernel maintains a **receive buffer** — memory where incoming data sits until the application reads it. If the application is slow to read, this buffer fills up.

TCP handles this with the **receive window** (often called `rwnd`): a field in every TCP header that the receiver uses to advertise how many more bytes it can accept right now. The sender must not have more than `rwnd` bytes of unacknowledged data in flight at any moment. If the window drops to zero, the sender stops and waits until the receiver re-opens it. This creates backpressure all the way from the application up through the network.

In a packet capture you can watch the window field change. A window that collapses to zero and stays there for a long time is a sign of a slow consumer — an application that can't keep up with the data rate.

#### Congestion Control: Backing Off When the Network Is Overloaded

Flow control protects the receiver. **Congestion control** protects the network itself. If every sender flooded the network at maximum rate, router buffers would overflow, dropping packets everywhere, causing everyone to retransmit, making things worse — a collapse.

TCP infers congestion from packet loss. It maintains a **congestion window** (`cwnd`) — a sender-side limit on how many bytes can be in flight simultaneously. The effective send rate is bounded by the minimum of `rwnd` and `cwnd`.

TCP opens slowly and backs off on loss. The two classic phases:

- **Slow start**: `cwnd` doubles each round trip (exponential growth) until a threshold is reached. "Slow" refers to the starting point (one segment), not the rate of growth.
- **Congestion avoidance**: After the threshold, `cwnd` grows linearly (one segment per round trip) until a loss is detected. On loss, TCP halves `cwnd` and enters congestion avoidance again (or resets to slow start for a timeout-triggered loss).

This saw-tooth behavior — growing, halving, growing again — is visible in throughput graphs of long TCP downloads. It's the protocol being a polite citizen of the network, probing for capacity without overwhelming it.

#### The Four-Way Teardown

Closing a TCP connection gracefully takes four messages because each direction closes independently:

```
Client                          Server
  |                               |
  |--- FIN ---------------------->|   "I'm done sending."
  |<-- ACK -----------------------|   "Got it."
  |                               |   [server may still send data]
  |<-- FIN -----------------------|   "I'm done too."
  |--- ACK ---------------------->|   "Got it. Bye."
  |                               |
  [client waits in TIME_WAIT for ~2 minutes]
```

After the final ACK, the client enters **TIME_WAIT** for roughly twice the maximum segment lifetime before fully releasing the port. This ensures any delayed packets from this connection can't be confused with a new connection on the same port. TIME_WAIT is a common surprise when you're building servers that make many outbound connections — you can run out of ephemeral ports if they're all stuck in TIME_WAIT.

An alternative is **RST** (reset): either side can send RST at any time to abruptly terminate the connection without the polite four-way dance. This appears in captures when a server crashes, a firewall kills a session, or a process crashes with open sockets. The other side gets "connection reset by peer."

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: client connect - sends SYN
    CLOSED --> LISTEN: server listen
    LISTEN --> SYN_RCVD: SYN received - sends SYN-ACK
    SYN_SENT --> ESTABLISHED: SYN-ACK received - sends ACK
    SYN_RCVD --> ESTABLISHED: ACK received
    ESTABLISHED --> FIN_WAIT_1: local close - sends FIN
    ESTABLISHED --> CLOSE_WAIT: FIN received - sends ACK
    FIN_WAIT_1 --> FIN_WAIT_2: ACK received
    FIN_WAIT_2 --> TIME_WAIT: FIN received - sends ACK
    CLOSE_WAIT --> LAST_ACK: local close - sends FIN
    LAST_ACK --> CLOSED: ACK received
    TIME_WAIT --> CLOSED: timer expires after 2xMSL
```
*The state machine underneath the SYN/ACK and FIN/ACK exchanges shown above — this is what "ESTABLISHED" and "TIME_WAIT" actually refer to.*

---

## The Workflow (Copy This)

Follow these steps to observe a real TCP connection and then reason about protocol choice for three workloads.

### Part A: Capture and Label a TCP Connection

**Step 1 — Install a capture tool.** On Linux/macOS, `tcpdump` is likely already present. On Windows, install Wireshark (which includes `tshark` for command-line use).

**Step 2 — Start the capture on the loopback or Ethernet interface.**

```bash
# Linux/macOS: capture on loopback, filter to port 8080, write to file
sudo tcpdump -i lo -w /tmp/capture.pcap 'port 8080'

# Or on your main interface (replace eth0 with your interface name):
sudo tcpdump -i eth0 -w /tmp/capture.pcap 'port 8080'
```

**Step 3 — Generate traffic.** In a second terminal, start a simple HTTP server and make a request:

```bash
# Serve the current directory on port 8080
python3 -m http.server 8080

# In a third terminal:
curl http://localhost:8080/
```

**Step 4 — Stop the capture** (Ctrl-C in the tcpdump terminal).

**Step 5 — Read the capture and label the phases.**

```bash
# Print packets with timestamps and TCP flags
tcpdump -r /tmp/capture.pcap -n -tttt 'port 8080'
```

Look for these flag patterns in the output (flags are shown in brackets like `[S]`, `[S.]`, `[.]`, `[F.]`):

| Flag pattern | Meaning                       |
|--------------|-------------------------------|
| `[S]`        | SYN (connection open request) |
| `[S.]`       | SYN-ACK (server accepts)      |
| `[.]`        | ACK (pure acknowledgement)    |
| `[P.]`       | PSH+ACK (data segment)        |
| `[F.]`       | FIN+ACK (graceful close)      |
| `[R]`        | RST (abrupt close)            |

**Step 6 — Annotate a copy of the output.** Mark:
- The three-way handshake (SYN / SYN-ACK / ACK)
- The data transfer segments
- The four-way teardown (FIN / ACK / FIN / ACK)

If you want to see a retransmission, you can simulate packet loss on Linux with `tc` (traffic control):

```bash
# Add 10% random packet loss on loopback (restore after with 'del' instead of 'add')
sudo tc qdisc add dev lo root netem loss 10%
```

Then repeat the curl. You should see retransmission events appear in the capture.

**Step 7 — Remove the artificial packet loss** when done:

```bash
sudo tc qdisc del dev lo root
```

### Part B: Observe UDP

```bash
# Send a single DNS query over UDP and watch it with tcpdump
sudo tcpdump -i any -n 'port 53' &
dig @8.8.8.8 example.com

# You'll see one outbound UDP datagram (query) and one inbound (response)
# No handshake. No teardown. Two packets total.
```

Note the absence of any SYN/SYN-ACK/FIN sequence. The query goes out, the answer comes back, done.

### Part C: Reason About Three Workloads

For each workload below, decide TCP or UDP and write down your reasoning before reading the explanation in the next section.

1. Downloading a 2 GB Linux ISO
2. A live voice call
3. A DNS query

---

## Produce the Artifact

Fill in this template. Use your capture output and the reasoning exercise from Part C.

```
===========================================================
TCP CONNECTION NARRATIVE — [date] [your name]
===========================================================

CAPTURE DETAILS
  Interface captured:   _______________
  Filter applied:       _______________
  Tool used:            tcpdump / Wireshark / tshark

---

PHASE 1: THREE-WAY HANDSHAKE
  Packet 1 (SYN):
    Time:           ___
    Client port:    ___
    Server port:    ___
    Sequence #:     ___
    Flags:          [S]

  Packet 2 (SYN-ACK):
    Time:           ___
    Server seq #:   ___
    ACK #:          ___
    Flags:          [S.]

  Packet 3 (ACK):
    Time:           ___
    ACK #:          ___
    Flags:          [.]

  Round-trip time for handshake: ___ ms

---

PHASE 2: DATA TRANSFER
  First data segment:
    Sequence range: ___ to ___
    Length:         ___ bytes
    Flags:          [P.]

  [Optional] Retransmission observed?   YES / NO
  If yes:
    Original segment seq:   ___
    Retransmit time delta:  ___ ms
    Trigger:                timeout / dup ACKs / fast retransmit

---

PHASE 3: TEARDOWN
  FIN from:         client / server
  Full four-way:    YES / NO (if NO, describe what happened instead)
  TIME_WAIT visible in ss/netstat output?   YES / NO

---

WORKLOAD PROTOCOL CHOICES
  1. 2 GB file download
     Protocol:     TCP / UDP
     Key reason:   _______________________________________________

  2. Live voice call
     Protocol:     TCP / UDP
     Key reason:   _______________________________________________

  3. DNS query
     Protocol:     TCP / UDP
     Key reason:   _______________________________________________

===========================================================
```

---

## Pitfalls

### Pitfall 1: Confusing "connection" with "session"

**Mistake:** Thinking that because UDP has no connection, it can't maintain a session.

**Fix:** Connection and session are different concepts. UDP applications can absolutely have sessions — a session is a higher-level concept maintained in application code. QUIC (the protocol under HTTP/3) is built on UDP but implements its own reliable, ordered delivery and session management. The absence of a TCP connection just means the reliability machinery is the application's responsibility.

---

### Pitfall 2: Assuming UDP is always faster for your use case

**Mistake:** Switching to UDP because "TCP has overhead" without measuring.

**Fix:** The handshake costs one round trip. On a LAN this is sub-millisecond — irrelevant for most use cases. UDP's real advantage is for loss-tolerant, real-time workloads where a retransmitted old frame is worse than a missing one. For anything where correctness matters, TCP's overhead is worth it. Always measure before optimizing.

---

### Pitfall 3: Misreading ACK numbers

**Mistake:** Confusing the ACK number with a packet count. Seeing "ACK 2897" and thinking "the receiver got 2897 packets."

**Fix:** ACK numbers are byte offsets, not packet counts. "ACK 2897" means "I have received all bytes up to and including byte 2896; send me byte 2897 next." The byte count includes all data bytes, not headers.

---

### Pitfall 4: Not accounting for TIME_WAIT when writing servers

**Mistake:** A server that makes many short outbound connections (acting as a client to another service) runs out of ephemeral ports because thousands of connections are stuck in TIME_WAIT.

**Fix:** Use connection pooling so connections are reused rather than opened and closed per request. Alternatively, on Linux you can enable `SO_REUSEADDR` and tune `net.ipv4.tcp_tw_reuse` — but understand these are tradeoffs, not free wins. Check with `ss -s` to see how many sockets are in TIME_WAIT.

---

### Pitfall 5: Thinking SYN means "the connection is established"

**Mistake:** Writing client code that assumes the connection is usable after sending SYN.

**Fix:** The connection is ESTABLISHED only after the client receives SYN-ACK and sends ACK. From the application's perspective, a successful `connect()` call means the three-way handshake completed. A failed `connect()` means the SYN-ACK never came (server not listening, firewall dropped it, etc.).

---

### Pitfall 6: Assuming a zero-length FIN means no data can follow

**Mistake:** Thinking once you see a FIN the connection is dead.

**Fix:** FIN closes one direction. After sending FIN, that side can still receive data from the other side until the other side sends its own FIN. This half-closed state is legal TCP. `shutdown(SHUT_WR)` in socket programming triggers the FIN while leaving the read side open. Watch for this in HTTP/1.1 keep-alive connections and in protocols that have separate request and response streams.

---

### Pitfall 7: Ignoring congestion control when benchmarking

**Mistake:** Running a short benchmark (a few seconds) and concluding "TCP is slow to this server."

**Fix:** TCP takes time to ramp up. During slow start, throughput grows as the congestion window opens. A 10-second benchmark might show half the throughput of a 60-second one. If you need to see maximum steady-state throughput, run longer tests or use a tool like `iperf3` that reports per-interval throughput so you can see the ramp.

---

## Workload Reasoning (the Three Choices)

Here are the answers to Part C, with the underlying reasoning.

### 1. Downloading a 2 GB Linux ISO — TCP

The entire value of downloading a file is that the file arrives complete and uncorrupted. A single flipped bit in a gzip header corrupts the entire archive. You need every byte, in order, verified.

TCP gives you exactly this. If a packet is lost, TCP retransmits it. If packets arrive out of order, TCP reorders them before handing data to the application. The application (the download manager, the browser) receives a clean byte stream and doesn't need to think about the network at all.

The cost — a handshake, occasional retransmits, congestion control — is negligible against a 2 GB transfer. Even if congestion control halves your throughput for a minute during a burst, you'll take the hit rather than receive a corrupt file.

UDP would require reimplementing everything TCP already does (ordering, retransmission, integrity) inside the application, for no benefit. BitTorrent does use UDP (via uTP) but implements its own congestion control and integrity checking — proving the point that the work doesn't disappear, it just moves.

### 2. Live Voice Call — UDP

A voice call produces audio about 20 milliseconds at a time. Each 20 ms chunk is encoded and sent as a packet. If a packet is lost, you have a choice: wait for the retransmit (which might arrive 50–200 ms late, now useless), or skip it and let the audio codec conceal the gap (which the ear barely notices).

TCP's retransmission would make the situation worse. TCP wouldn't deliver byte 5001 to the application until byte 5000 arrived. A lost packet causes all subsequent packets to queue up in the kernel buffer, waiting. This creates **jitter** — sudden bursts of silence followed by a flood of audio — which is far more disruptive than the brief crackle of a skipped packet.

With UDP, lost packets are simply gone. The codec notices a gap and synthesizes a short concealment frame. The call sounds slightly degraded for a fraction of a second, then continues. This is the right tradeoff for real-time media.

This is why Zoom, WebRTC, FaceTime, and virtually every VoIP application uses UDP (or QUIC, which also sits on UDP). The correctness guarantee of TCP is actively harmful to real-time media.

### 3. DNS Query — UDP (mostly)

A DNS query is tiny — typically under 512 bytes, definitely under 4096 bytes. The request and response each fit in a single packet. The entire conversation is two datagrams: question, answer.

Using TCP for this would mean:
- Three packets for the handshake
- One packet for the query
- One packet for the response
- Four packets for the teardown
- Total: eight packets minimum, three round trips

Using UDP: one packet for the query, one packet for the response. Total: two packets, one round trip. If the response doesn't arrive, the DNS resolver just re-sends the query after a short timeout. Given that DNS resolvers query multiple servers in parallel and retry aggressively anyway, this application-level retry logic makes TCP's automatic retransmission redundant.

**The exception:** DNS does use TCP when responses are large (zone transfers between authoritative servers, DNSSEC-signed responses that exceed the UDP size limit). Modern DNS resolvers advertise a larger UDP buffer size via EDNS0 to avoid TCP for most queries, but they fall back to TCP when needed. This is controlled automatically by the resolver and is invisible to most applications.

---

## Terms Used

**4-tuple** — The four-field identifier (source IP, source port, destination IP, destination port) that uniquely identifies a TCP or UDP connection within the OS.

**ACK (Acknowledgement)** — A TCP flag indicating the ACK number field is valid. An ACK segment tells the sender how many bytes the receiver has successfully received.

**Congestion control** — TCP's mechanism for limiting send rate when the network between sender and receiver is overloaded. Infers congestion from packet loss and backs off.

**Congestion window (cwnd)** — The sender-side limit on bytes in flight, maintained by TCP's congestion control algorithm.

**Datagram** — A self-contained unit of data sent via UDP. Each datagram is independent; ordering and delivery are not guaranteed.

**Duplicate ACK** — An ACK that repeats the same acknowledgement number as a previous ACK, signaling that out-of-order segments arrived. Three consecutive duplicate ACKs trigger fast retransmit.

**Ephemeral port** — A temporary port number chosen by the OS for a client connection, typically in the range 1024–65535.

**ESTABLISHED** — The TCP connection state in which the handshake is complete and data can flow in both directions.

**Fast retransmit** — A TCP optimization that retransmits a lost segment upon receiving three duplicate ACKs, without waiting for the retransmission timeout.

**FIN (Finish)** — A TCP flag signaling that the sender has no more data to send. A graceful TCP close requires FIN from both sides.

**Flow control** — TCP's mechanism for preventing the sender from overwhelming the receiver. Implemented via the receive window advertised in TCP headers.

**Four-way teardown** — The graceful TCP connection termination sequence: FIN, ACK, FIN, ACK (each direction closes independently).

**Initial Sequence Number (ISN)** — A randomly chosen starting sequence number for a TCP connection, used to prevent old segments from being confused with new ones.

**Jitter** — Variation in packet arrival times. Particularly harmful to real-time media because it causes audio or video to stall or burst.

**Port** — A 16-bit number (0–65535) that, together with an IP address, identifies a socket endpoint. Ports allow a single machine to run many services simultaneously.

**Receive window (rwnd)** — The number of bytes the receiver can accept before its buffer is full, advertised in TCP headers. The sender may not have more than rwnd bytes unacknowledged.

**Retransmission** — TCP resending a segment for which no acknowledgement was received within the retransmission timeout.

**Retransmission timeout (RTO)** — The adaptive timer TCP uses to decide when to retransmit an unacknowledged segment. Based on measured round-trip time.

**Round-trip time (RTT)** — The time for a packet to travel from sender to receiver and for the ACK to return. The fundamental latency measure for a connection.

**RST (Reset)** — A TCP flag that abruptly terminates a connection without the four-way teardown. Seen when a server is not listening on the target port, a firewall kills a session, or a process crashes.

**Sequence number** — A byte offset in the TCP stream. Every data byte has a sequence number; the receiver uses these to detect gaps, reorder segments, and discard duplicates.

**Slow start** — The initial phase of TCP congestion control in which the congestion window grows exponentially to probe available bandwidth quickly.

**Socket** — An OS object binding a process to a (IP, port) pair. The interface through which applications send and receive network data.

**SYN (Synchronize)** — A TCP flag used in the three-way handshake to announce a connection request and communicate the Initial Sequence Number.

**Three-way handshake** — The TCP connection establishment sequence: SYN, SYN-ACK, ACK. Costs one round trip before data can flow.

**TIME_WAIT** — The TCP state entered by the connection initiator of the close after the final ACK. Lasts approximately twice the maximum segment lifetime (often around 60–120 seconds) to absorb delayed packets from the closing connection.

**UDP (User Datagram Protocol)** — A stateless transport protocol that adds port demultiplexing to IP but provides no delivery guarantees, ordering, or congestion control.

**Well-known port** — A port in the range 0–1023, reserved by convention for standard services (80=HTTP, 443=HTTPS, 22=SSH, 53=DNS).

---

## Going Deeper

**Practical next steps:**

- Install Wireshark and open a `.pcap` file with the protocol decode turned on. Click any TCP segment and examine the Sequence Number, Acknowledgement Number, and Window fields in the detail pane.
- Run `ss -s` on a Linux machine under load and note the TIME_WAIT count. Run it on a machine making many short HTTP/1.1 connections and see it spike.
- Read RFC 793 (TCP specification) at least the abstract and the state machine diagram (Section 3.4). It's old but surprisingly readable and the state machine is the definitive reference.
- Explore QUIC: it is UDP underneath but implements its own reliability, ordering, and congestion control — a clean example of building the guarantees you need at the layer where it makes sense.

**What comes next:**

Rung 4 covers DNS — the system that turns `example.com` into an IP address before TCP can even begin its handshake. You'll see how a UDP exchange feeds the 4-tuple that makes everything in this lesson possible, and you'll learn why TTL caching means a DNS change can take time to propagate even after your server is already pointing somewhere new.
