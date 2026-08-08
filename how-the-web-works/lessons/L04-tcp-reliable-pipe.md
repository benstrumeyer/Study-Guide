# TCP — Building a Reliable Pipe

> **The handshake costs a round trip before a single byte of your app can move**: understanding that cost — and everything TCP does to earn it — is the foundation of every latency conversation you will ever have.

**Tier:** Novice  ·  **Lesson handle:** A narrated TCP connection from SYN to teardown with handshake round trips counted and refused-vs-timed-out distinguished.

---

## Intuition

Picture making a phone call to someone on the other side of the country.

You pick up the handset and dial. Their phone rings. That ring signal travels across the network to them — that is message one leaving your end. They pick up and say "Hello?" — that is message two arriving at your ear. You say "Hello!" back — that is message three arriving at their ear. Only now, after those three messages have crossed the wire, do both of you know that the other person is present, awake, and ready to talk. You start your actual conversation on message four.

Why three messages? Because you need to verify both directions independently. After message one, they know you can send. After message two, you know they can send and that your signal reached them. After message three, they know you received their signal. Each direction gets one confirmation. Two messages would leave one direction unverified; one message is obviously not enough. Three is the irreducible minimum to synchronize both ends.

Now imagine the call is not just voice — imagine it is a reading of a long legal document, numbered word by word. Every time they read a word, you acknowledge its number so they know which one arrived. If you don't acknowledge word 47, they read it again. If your responses arrive out of order, they hold later ones aside and wait for the gap to fill. If static garbles a word, you say "please repeat from 47." The document always arrives complete and in sequence, no matter how bad the line gets. That is TCP.

The phone call is a TCP connection. The numbered words are TCP's sequence numbers. The acknowledgements are TCP's ACKs. The three-way open ("I'm calling" / "I'm here" / "I hear you") is the three-way handshake: SYN, SYN-ACK, ACK. And the critical lesson from the phone call is this: you cannot say anything useful until those three messages have completed their round trip. That round trip is a physical reality. Light takes time to travel. So does electricity in copper. So do radio signals. A server in a distant data center is, say, 80 milliseconds of round-trip time away from you. You spend that 80ms just completing the handshake before your browser can send a single character of an HTTP request.

Hold that cost in mind. Everything in later rungs — connection reuse, HTTP/2 multiplexing, QUIC — exists because engineers refused to pay it more than necessary.

---

## What's actually happening

### Ports and sockets: narrowing delivery to a service

When a network packet arrives at a machine, the operating system knows which machine it is for — that is the IP address. But a machine runs dozens of services simultaneously: a web server, a database, an SSH daemon, a monitoring agent. The OS needs to know which running process should receive this packet. That is what a **port** is: a 16-bit number (0–65535) that narrows delivery from "this machine" to "this specific service on this machine."

Well-known services claim low-numbered ports by convention. A web server expecting plain HTTP traditionally listens on port 80. HTTPS is port 443. SSH is port 22. A database might listen on 5432 or 3306. Your browser knows these conventions and fills in the port automatically when you type a URL — you rarely need to think about it unless you are running something on a non-standard port, in which case you put it explicitly in the URL with a colon: `http://localhost:3000`.

A **socket** is the combination of an IP address and a port. It is the full address of one end of a conversation: not just "that building" but "that building, room 443."

A single connection is identified by four things together: the client's IP, the client's port, the server's IP, and the server's port. This four-part identifier is called the **four-tuple** (or four-tuple connection identifier). The server's IP and port are fixed — the server is always at the same address. But the client's port is chosen at random by the OS for each new connection (from the range of ephemeral ports, typically above 1024). That random client port is what allows one server to hold thousands of simultaneous connections from thousands of different clients — and even from the same client opening multiple tabs — while keeping every conversation separate. Each conversation has a unique four-tuple.

### The three-way handshake: SYN / SYN-ACK / ACK

When your browser decides to open a TCP connection, the OS sends a **SYN** segment (short for synchronize). SYN is a flag bit set in the TCP header. This segment also carries an **initial sequence number** chosen by the client — a starting point for numbering bytes in this direction. The server receives the SYN and responds with a **SYN-ACK**: it acknowledges the client's sequence number and simultaneously announces its own initial sequence number for the server-to-client direction. The client then sends an **ACK** acknowledging the server's sequence number.

After the ACK arrives at the server, both sides have synchronized their sequence number counters in both directions, and the connection is **established**. The client can send its first application data in the same segment as the ACK, or immediately after — implementations vary, but from the application's perspective, it is allowed to write to the socket the moment the handshake completes.

The critical geometry here: the SYN leaves the client, travels to the server, the SYN-ACK leaves the server and travels back to the client — that is one full round trip. Then the ACK and the first data leave the client together (or back-to-back). The server can start reading your HTTP request only after it has received that ACK. So the connection setup costs one full round-trip time before any application data can be processed. On a connection with an 80ms RTT, you spend 80ms in handshake before the HTTP request even departs. This is the headline cost of this lesson. Burn it into memory.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: SYN, seq=x
    Server-->>Client: SYN-ACK, seq=y, ack=x+1
    Client->>Server: ACK, ack=y+1
    Note over Client,Server: Connection established
    Client->>Server: ACK plus first application data
```
*Three messages, one full round trip, before the client can send a single byte of its request.*

### Sequence numbers and acknowledgement numbers: detecting loss

Every byte flowing from client to server carries an implicit position in the stream, tracked by the **sequence number**. The sequence number in a segment tells the receiver "the first byte in this segment is byte N of the stream." The receiver replies with an **acknowledgement number** that means "I have received everything up through byte N; send me byte N+1 next."

This scheme handles three problems without any extra machinery:

**Loss detection.** If the sender transmits segment with bytes 1000–1499 and never receives an ACK for those bytes within a timeout window, it retransmits. The receiver also signals gaps: if it receives bytes 1500–1999 but is missing 1000–1499, it keeps acknowledging "I want byte 1000" until the missing segment arrives. (Selective acknowledgement extensions let receivers tell senders exactly which ranges they have, reducing redundant retransmission, but the basic concept is the same.)

**Reordering.** Packets take different paths through the internet and arrive out of order constantly. The receiver holds out-of-order segments in a buffer and does not deliver them to the application until the gap is filled. From the application's perspective, the stream always arrives in order.

**Duplicate detection.** If a segment is retransmitted and the original also eventually arrives, the duplicate is discarded based on its sequence number.

The sequence number space is large (32 bits, wrapping around) so that even at high data rates, you are very unlikely to confuse an old delayed duplicate for new data.

### TCP delivers a byte stream, not messages

This is one of the most important things to understand about TCP, and one of the most commonly misunderstood. TCP does not preserve your application's write boundaries. If your application calls `write("Hello")` and then `write(" World")`, TCP is free to deliver `"Hello W"` in one read and `"orld"` in another. Or `"Hello World"` in one read. Or `"H"` followed by `"ello World"`. TCP promises that all the bytes arrive, in order, without corruption — but it makes no promise about how they are chunked into reads at the other end.

This is what "**byte stream**" means: a continuous sequence of bytes with no inherent message boundaries. Every application protocol that runs over TCP — HTTP, SSH, database wire protocols — must implement its own framing to know where one message ends and the next begins. HTTP/1.1 uses `Content-Length` headers and blank-line delimiters. HTTP/2 uses explicit length-prefixed frames. If you are ever building something directly on top of TCP, you must solve framing yourself. This is not a bug; it is a deliberate simplicity in the design that keeps TCP's job small and composable.

The unit TCP actually sends on the wire is called a **segment**. A segment has a header (with source and destination ports, sequence and acknowledgement numbers, flags, window size, and other fields) and a payload of application data. Segments are encapsulated in IP packets. But none of this structure is visible to the application reading from the socket — it just sees a stream of bytes.

```text
TCP segment header (conceptual fields)
  source_port:      54321
  destination_port: 443
  sequence_number:  1481981821
  ack_number:       2938174655
  flags:            [SYN]        // or [ACK], [SYN, ACK], [FIN, ACK], [RST]
  window_size:      65535
  payload:          <application data, if any>
```

### Flow control: the receiver's window

TCP runs over a wide range of networks and connects devices with wildly different processing speeds. A fast sender can easily produce data faster than a slow receiver can consume it. If the receiver's buffer fills up and TCP kept sending, segments would be dropped and endlessly retransmitted — chasing your own tail.

Flow control prevents this. The receiver advertises a **window** size in every ACK: "I currently have room for N more bytes in my receive buffer." The sender is not allowed to have more than N bytes "in flight" (sent but not yet acknowledged) at any time. If the window shrinks to zero, the sender pauses and sends probe segments periodically until the receiver's window opens again.

This means that throughput is bounded not just by bandwidth but by the product of bandwidth and the window size relative to round-trip time. On a high-latency link, a small window will leave bandwidth idle because the sender runs out of "in-flight budget" before ACKs return. Tuning TCP buffer sizes on high-bandwidth, high-latency paths is a real performance concern in infrastructure work, though at the application level you rarely touch it directly.

### Congestion control: being a good citizen of the network

Flow control protects the receiver. Congestion control protects the network between sender and receiver.

Routers have finite buffers. If more traffic arrives at a router than it can forward, it drops packets. A network where every sender ignores this and sends as fast as possible would collapse into a death spiral of loss, retransmission, and more loss. TCP prevents this through congestion control: senders maintain their own estimate of how much the network can absorb and voluntarily restrain themselves.

The core intuition: start cautiously, probe for available capacity by sending a little more each round trip, and when you detect a sign of congestion (a dropped segment, or in modern algorithms, a delay signal), back off sharply. Then probe upward again. This produces the characteristic sawtooth pattern of TCP throughput over time.

You do not need to memorize the names of specific congestion control algorithms for this rung. What matters conceptually is that a brand-new TCP connection starts conservatively — it does not immediately claim the full bandwidth of the link. It ramps up over several round trips. This means that a short-lived connection that only sends a small amount of data (like many individual HTTP/1.1 requests) may never fully use the available bandwidth, because it finishes before the ramp-up completes. Again, this is a cost that motivates connection reuse.

### The headline cost: a full round trip before app data

Let's be precise about the timeline of a fresh connection to a distant server:

1. **t=0**: Browser's OS sends SYN.
2. **t=RTT/2**: SYN arrives at server.
3. **t=RTT/2**: Server sends SYN-ACK immediately.
4. **t=RTT**: SYN-ACK arrives at browser. Handshake is complete from browser's perspective.
5. **t=RTT**: Browser sends ACK + HTTP request (first application data).
6. **t=3×RTT/2**: HTTP request arrives at server. Server begins processing.
7. **t=3×RTT/2**: Server sends first byte of HTTP response.
8. **t=2×RTT**: First byte of response arrives at browser (TTFB from a cold connection).

So with a 80ms RTT, you spend 80ms on the handshake, and the first byte of the HTTP response cannot arrive before 160ms after you started — even with a server that processes requests instantaneously. This is purely the physics of the connection setup, with no TLS yet (TLS adds another one or two round trips on top, as you will see in Rung 5).

A connection to a local server (RTT under 1ms) makes this invisible. A connection to a server on another continent (RTT of 150–250ms) makes it very painful. This is why content delivery networks exist — they put servers physically closer to users — and why connection reuse is one of the highest-leverage performance techniques available.

### Teardown: FIN, FIN-ACK, FIN, FIN-ACK (and RST)

Closing a TCP connection gracefully takes a four-step exchange, because each direction closes independently.

When one side (say, the client) is done sending data, it sends a **FIN** segment. The server acknowledges it with an **ACK**. Now the server-to-client direction is still open — the server can continue sending data. When the server is also done, it sends its own **FIN**. The client acknowledges with an **ACK**. Now both directions are closed and the connection is terminated.

In practice, the server's ACK and its own FIN are often combined into one segment (FIN-ACK), making it appear as a three-step exchange, but conceptually it is four steps.

There is also **RST** (reset), which is an abrupt, ungraceful close. An RST says "this connection is being terminated immediately; discard any buffered data." RST is used when something is wrong: a process crashes and the OS cleans up its sockets, a firewall rejects a connection attempt, or a keepalive probe finds that the remote host has no memory of the connection (because it rebooted, for instance). An RST is not a polite goodbye — it is a hard hang-up. Understanding RST vs. graceful FIN teardown matters when you are debugging unexpectedly dropped connections in production.

### Connection refused vs. timed out: the two failure modes you must distinguish

When a TCP connection fails, there are two very different reasons it might fail, and they point to completely different problems.

**Connection refused** happens when the SYN reaches the destination machine and the machine actively replies "nobody is listening on that port." The OS at the destination sends a RST segment back. The connection fails immediately — within one RTT. From the application's perspective, it fails fast. From a diagnosis perspective, it almost always means: the server process is not running, or it is running on a different port than you think, or a firewall is configured to send RST rather than silently drop.

**Connection timed out** happens when the SYN is sent and simply... nothing comes back. The OS retransmits the SYN a few times with increasing delays, then eventually gives up, often after tens of seconds. This is slow failure. From a diagnosis perspective, it almost always means: a firewall is silently dropping packets, a routing problem means packets never reach the destination, or the destination machine is completely unreachable (powered off, network partition). The critical distinction: the server might be perfectly healthy and running — the packets just aren't getting to it.

The practical consequence: if you are debugging "I can't connect to the database," a fast failure (connection refused) tells you something very different from a slow failure (timeout). Refused means "got there, nobody home." Timeout means "never got there, or reply never came back."

---

## The workflow (copy this)

Use this workflow any time you are reading a network capture (in Wireshark, in the browser's Network panel showing connection timing, or in any output that shows TCP events in sequence) or reasoning through a connection narrative on paper.

1. **Identify the four-tuple.** Note client IP, client port (ephemeral, usually a high number), server IP, server port (usually 80 or 443). Confirm you are looking at one connection, not two interleaved ones.

2. **Find the SYN.** The first segment from the client to the server with the SYN flag set and no ACK flag (or ACK=0). Note the timestamp. Note the initial sequence number.

3. **Find the SYN-ACK.** The first segment from the server with both SYN and ACK flags set. The acknowledgement number should be client-ISN+1. Note the timestamp. The delta between SYN and SYN-ACK timestamps is approximately half the RTT.

4. **Find the ACK (third step).** A segment from the client with ACK set, no SYN. The acknowledgement number should be server-ISN+1. The delta between SYN and this ACK is approximately one full RTT. The connection is now established.

5. **Count handshake RTTs.** One full RTT elapsed. If TLS follows immediately, note that TLS will add more RTTs before application data flows (Rung 5).

6. **Identify first application data.** What is the first segment carrying HTTP or other application bytes? Note its timestamp relative to the SYN. This is the true cost of the fresh connection from the application's perspective.

7. **Find teardown or failure.** Look for FIN segments for graceful close, RST for abrupt close, or silence (timeout) for an unreachable destination. Mark which side closed first.

8. **Distinguish refused from timed out.** If the connection fails, did it fail within one RTT (refused — you likely saw a RST back) or did it fail after many seconds of silence (timed out — packets never reached, or reply never came back)?

9. **Write the narrative.** Produce the artifact below.

---

## Produce the artifact

Write a narrated connection from SYN to teardown. Use this template and fill in the blanks. You can do this from a real capture, from memory after reading a trace, or as a mental exercise to test your understanding.

```
=== TCP Connection Narrative ===

Four-tuple:
  Client:  <IP>:<port>   (e.g., 192.0.2.55:54321)
  Server:  <IP>:<port>   (e.g., 93.184.216.34:443)

-- HANDSHAKE --

[t=0ms]      CLIENT → SERVER   SYN
             Client ISN: <number>
             "I want to connect. My sequence numbers start here."

[t=<RTT/2>]  SERVER → CLIENT   SYN-ACK
             Server ISN: <number>
             ACK number: client-ISN + 1
             "I'm here. My sequence numbers start here. I received your SYN."

[t=<RTT>]    CLIENT → SERVER   ACK
             ACK number: server-ISN + 1
             "I received your SYN-ACK. Connection is established."

Handshake round trips: 1
RTT measured: ~<RTT>ms

-- APPLICATION DATA --

[t=<RTT>ms]         CLIENT → SERVER   ACK + DATA (e.g., HTTP GET request)
[t=<RTT + RTT/2>ms] SERVER → CLIENT   DATA (e.g., HTTP response begin)
[t=<2×RTT>ms]       First byte of response arrives at client (TTFB estimate)

-- TEARDOWN --

[t=Xms]   <side that finishes first> → other   FIN
[t=Xms]   <other side>               → first   ACK
[t=Xms]   <other side>               → first   FIN  (if graceful, both directions close)
[t=Xms]   <first side>               → other   ACK
Connection closed.

-- OR FAILURE --

Failure mode: [ ] Connection refused (RST received, fast — ~1 RTT)
              [ ] Timed out (no reply, slow — many seconds, retransmits visible)
Likely cause:
  Refused  → server process not running / wrong port / firewall sending RST
  Timed out → firewall dropping silently / routing failure / host unreachable

=== End Narrative ===
```

If you are working from a real browser's Network panel (DevTools > Network > click a request > Timing tab), the "Stalled," "DNS Lookup," "Initial connection," and "SSL" rows map directly onto the stages in this narrative. "Initial connection" is your handshake RTT. Make the annotation explicit.

---

## Pitfalls

**Pitfall 1: Confusing "connection refused" with "connection timed out"**

The tell: You say "I can't connect to the server" without noting whether the failure was fast or slow. A refused connection fails in roughly one RTT — almost instantly from a human perspective. A timed-out connection takes many seconds (often 20–75 seconds depending on OS retry settings) because the OS silently retransmits the SYN several times before giving up.

Fix: Always note the time-to-failure. Fast failure with a RST in the trace means refused — the machine is reachable but nothing is listening. Slow failure with no response means timeout — the machine is unreachable, packets are being dropped, or there is a routing problem. These point to different runbooks: refused sends you to "is the process running and on the right port?"; timeout sends you to "is the firewall open? is routing correct? is the host up?"

**Pitfall 2: Assuming TCP preserves message boundaries**

The tell: You write server code that calls `socket.read()` once and assumes it will get exactly one complete request. Sometimes it works in testing (because on a local loopback the kernel often delivers things conveniently) and mysteriously breaks in production or under load.

Fix: TCP is a byte stream. Always frame your messages explicitly at the application layer. Read in a loop until you have accumulated a complete message as defined by your protocol (a length prefix, a delimiter, a `Content-Length` worth of bytes, etc.). This is not optional; it is fundamental to every correct TCP application.

**Pitfall 3: Ignoring handshake latency in performance estimates**

The tell: You calculate "the response is 50KB, bandwidth is 10Mbps, so it takes about 40ms" and wonder why your users report 300ms load times.

Fix: Always add the handshake cost. A fresh TCP connection costs one RTT before any data moves. If TLS is involved (Rung 5), add more RTTs. If DNS is cold (Rung 3), add another RTT or more. The actual data transfer time is often the smallest component of a page-load experience, especially for small resources. Profile the timing breakdown before optimizing bandwidth.

**Pitfall 4: Assuming a new browser tab opens a new TCP connection**

The tell: You think "each HTTP request starts a fresh connection" and therefore estimate load time by multiplying handshake cost by the number of resources on the page.

Fix: Browsers aggressively reuse connections. HTTP/1.1 introduced keep-alive by default — the connection stays open after a request completes so the next request reuses it with no new handshake. HTTP/2 goes further: many requests share a single connection simultaneously. Connection reuse is one of the most important performance tools in the HTTP stack. The handshake cost is paid once per connection, not once per request. (Exactly when a new connection is opened — for a new origin, because the browser hit a connection limit, etc. — is something you learn at Rung 8.)

**Pitfall 5: Conflating a closed connection with a crashed server**

The tell: You see a connection error or a RST in your logs and immediately conclude "the server is down."

Fix: A closed connection means the TCP connection ended, not necessarily that the server is unhealthy. The server process might have deliberately closed the connection after responding (common in HTTP/1.0, and even in some HTTP/1.1 servers under load). A load balancer might have hit its idle timeout and sent a RST. The server might have restarted cleanly and accepted new connections immediately. Always check whether a new connection to the same host succeeds before concluding the server is down. Look at the full failure picture — RST vs. timeout, and whether retries succeed — before escalating.

**Pitfall 6: Thinking the three-way handshake is just ceremony**

The tell: You treat the handshake as a quirk of history, not a fundamental constraint, and propose "just skip it" in designs or dismiss latency concerns with "it's only one round trip."

Fix: The three-way handshake is the minimum required to synchronize two independent sequence number spaces across an unreliable network where old packets from previous connections might still be in transit. Skipping it would risk new connections being confused by leftover packets from old connections, or by replayed SYNs from attackers (QUIC, discussed at Rung 8, solves this differently — but it does not skip the synchronization, it just achieves it more efficiently). And "only one round trip" matters enormously at scale: it is the reason HTTP keep-alive exists, why persistent connections are the default, and why QUIC was designed to combine the transport and crypto handshakes into a single exchange. These are not minor optimizations.

---

## Terms used

- **TCP** (Transmission Control Protocol): The transport-layer protocol that provides reliable, ordered, error-checked delivery of a byte stream between two endpoints over an IP network.

- **UDP** (User Datagram Protocol): The alternative transport-layer protocol that sends individual datagrams with no reliability guarantees, no ordering, no connection setup. Faster and simpler; the application must handle any reliability needed. Mentioned here for contrast; covered more in Rung 8.

- **port**: A 16-bit number (0–65535) that identifies a specific service or process on a machine. Narrows delivery from "this machine" to "this service on this machine."

- **socket**: The combination of an IP address and a port number. The full address of one endpoint of a connection. Not to be confused with a WebSocket (an application-layer protocol).

- **four-tuple**: The four values that uniquely identify a TCP connection: (client IP, client port, server IP, server port). Allows a single server to maintain thousands of simultaneous connections.

- **SYN**: The TCP flag bit set in the first segment of a connection handshake. Short for "synchronize." Carries the sender's initial sequence number and signals the desire to open a connection.

- **SYN-ACK**: The second message in the three-way handshake, sent by the server. Has both the SYN and ACK flags set. Acknowledges the client's SYN and announces the server's own initial sequence number.

- **ACK**: The TCP flag bit set to acknowledge received data. The ACK number tells the receiver "I have received everything up to this byte; send me the next one." Used in every data segment after the handshake, not only during the handshake.

- **FIN**: The TCP flag bit set to signal the end of data in one direction. A graceful close requires a FIN from each side, acknowledged by the other.

- **RST**: The TCP reset flag. Signals an abrupt, ungraceful termination of the connection. Used when a port has nothing listening (connection refused), when a process crashes, or when a connection is forcibly terminated by a firewall or OS.

- **sequence number**: A 32-bit counter in the TCP header that identifies the byte-position of the first byte in a segment's payload within the overall stream. Enables loss detection, reordering, and duplicate discarding.

- **acknowledgement number**: The value in the TCP header that tells the sender which byte the receiver wants next ("I have received everything through byte N; send byte N+1"). Drives retransmission when the expected value does not advance.

- **segment**: The unit of data that TCP sends on the wire. Consists of a TCP header (ports, sequence/ack numbers, flags, window, etc.) plus a payload of application data. Encapsulated in an IP packet.

- **flow control**: TCP's mechanism for preventing a fast sender from overwhelming a slow receiver. The receiver advertises a window size (available buffer space); the sender may not have more unacknowledged bytes in flight than that window allows.

- **congestion control**: TCP's mechanism for preventing a sender from overwhelming the network between sender and receiver. The sender maintains a congestion window, starts small, grows it each round trip, and backs off sharply when it detects loss or other congestion signals.

- **window**: The number of bytes a receiver is willing to accept at a given moment (flow control window), or the number of bytes a sender believes the network can absorb (congestion window). TCP's actual sending rate is limited by the minimum of the two.

- **round-trip time (RTT)**: The time for a packet to travel from sender to receiver and for an acknowledgement to return. The fundamental latency budget for one exchange. Measured in milliseconds; varies by geographic distance, network path, and load.

- **byte stream**: TCP's delivery model: a continuous, ordered sequence of bytes with no inherent message boundaries. Contrasted with a datagram model (UDP) where each packet is a discrete unit. Applications must implement their own framing on top of a byte stream.

---

## Going deeper

**Read:** The original TCP specification is RFC 793, still readable as a historical document. More practically, the "TCP/IP Illustrated" series (W. Richard Stevens) gives the deepest and most concrete explanation of how these mechanisms interact in practice. Chapter 2 of the first volume is a model of technical clarity.

**Practice:** Open your browser's DevTools, go to the Network panel, click any HTTPS request, and open the Timing tab. Find "Initial connection" — that is your TCP handshake. Find "SSL" — that is the TLS handshake on top. Note their durations relative to "Waiting (TTFB)" and "Content Download." Produce the artifact template above by reading the timing breakdown directly.

If you have `curl` available, run `curl -w "%{time_connect} %{time_appconnect} %{time_starttransfer}\n" -o /dev/null -s https://example.com`. The difference between `time_connect` and `time_appconnect` is the TLS handshake time. `time_connect` alone reflects the TCP handshake. This maps directly to the timing model in this lesson.

**Bridge to Rung 5:** You now have a reliable pipe. The SYN-ACK-ACK ceremony is complete, bytes flow in order, and the four-tuple is established. But the pipe is transparent — anyone on the network path can read every byte you send. Your bank credentials, your session cookie, the body of your email — all pass in the clear. Rung 5 is about layering TLS on top of this pipe to make it confidential, to verify you are talking to the real server and not an impostor, and to ensure that no one can alter bytes in transit. The TLS handshake happens inside the already-open TCP connection — it is application-layer data from TCP's perspective — and it costs additional round trips before your HTTP request can finally move. Understanding the TCP round-trip cost from this lesson makes the TLS cost legible.
