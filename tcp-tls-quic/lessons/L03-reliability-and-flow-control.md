# Reliability & Flow Control

> How TCP turns a lossy, reordering, best-effort network into a byte stream that never drops or duplicates anything — using ACKs, timers, and a window the receiver controls.

**Tier:** 3/10 - Reliable Delivery | **Lesson handle:** `tcp-reliability-flow-control`

## Intuition

The handle for this rung: *reliability is a conversation — "got it up to byte N, send me more" — repeated forever.*

IP, the layer under TCP, promises almost nothing. Packets can be dropped by an overloaded router, duplicated by a flaky retransmission somewhere in the path, reordered when two packets take different routes, or corrupted by a bad link. IP's contract is "I'll try." That's it.

Yet when you call `socket.write()` and the other side calls `socket.read()`, the bytes come out exactly once, in exactly the order you wrote them, or the connection dies trying. Somebody has to bridge that gap, and that somebody is TCP.

Think of it as sending a book to a friend one page at a time through unreliable mail:

1. You number every page (sequence numbers), so your friend can reassemble the book even if pages arrive out of order.
2. Your friend regularly mails back a postcard saying "I have every page up through page N" (cumulative ACKs).
3. You keep a copy of every page you've sent until it's been acknowledged. If a postcard doesn't come in a reasonable time, you resend (retransmission timeout).
4. Your friend's desk only holds so many unread pages. Each postcard also says "and my desk has room for K more pages" (the receive window). You never mail more than fits — no matter how fast you *could* mail.

That fourth rule is **flow control**, and it's the piece people conflate with congestion control. Keep them straight from the start:

- **Flow control** protects the *receiver*: "don't overrun the buffer of the machine you're talking to." The receiver dictates the limit (rwnd).
- **Congestion control** protects the *network*: "don't overrun the routers and links in between." The sender infers the limit (cwnd — that's rung 4, not this lesson).

At any instant the sender obeys **both** limits — it may have `min(rwnd, cwnd)` bytes in flight. This lesson is the rwnd half of that min.

## What's actually happening

### Sequence numbers name bytes, not segments

TCP's core mental model: the application hands TCP a **stream of bytes**, and TCP names each byte with a 32-bit sequence number (starting from the random ISN negotiated in the handshake — rung 2). Segments are just containers; the numbers belong to the bytes.

A segment carrying bytes 1001–1500 has sequence number 1001 and length 500. If it must be retransmitted, TCP is free to repackage: it could resend bytes 1001–1500 in one segment or combine 1001–2000 into a bigger one. The receiver doesn't care about segment boundaries — it cares about which byte ranges it holds. This is also why TCP is a *stream* protocol with no message boundaries: two `write()` calls can arrive as one `read()`, or one write as three reads. The bytes are what's guaranteed, not the framing.

### Cumulative ACKs: "everything before N"

Every TCP segment carries an acknowledgment number. `ACK = N` means: "I have received every byte with sequence number **less than** N; the next byte I expect is N." This is a **cumulative** acknowledgment.

Cumulative ACKs are wonderfully robust — a lost ACK costs nothing if a later ACK arrives, because the later one subsumes it. But they're also coarse: if bytes 1–1000 arrive, 1001–1500 is lost, and 1501–3000 arrives, the receiver can only keep saying "ACK 1001." The sender has no way to know that 1501–3000 landed safely. That blind spot is what SACK (below) fixes.

Receivers typically also use **delayed ACKs**: rather than ACKing every single segment instantly, a receiver may wait briefly (or until a second segment arrives) so one ACK covers two segments, halving ACK traffic. Harmless most of the time; it becomes interesting when it interacts with Nagle's algorithm (see Pitfalls).

### Retransmission timeout (RTO): the safety net

The sender starts a timer when it sends data. If the ACK doesn't arrive before the timer fires, the sender assumes loss and retransmits from the oldest unacknowledged byte.

How long should the timer be? Too short and you retransmit data that was merely slow — wasting bandwidth and confusing your own measurements. Too long and every loss stalls the connection. So TCP continuously **estimates the RTT**: it keeps a smoothed average of measured round-trip times *and* a measure of their variance, and sets the RTO from both (a connection with jittery RTTs gets a more conservative timeout than one with steady RTTs). When an RTO fires and the retransmission is *also* lost, the timeout doubles each attempt — **exponential backoff** — so a dead path doesn't get hammered.

Two things to internalize about RTO:

- It's the mechanism of **last resort**. An RTO is expensive: the sender has been sitting idle for at least a full (padded) RTT, and — spoiler for rung 4 — an RTO also makes TCP assume the network is badly congested and slam its sending rate down.
- A subtle rule (Karn's algorithm): you can't take an RTT sample from a retransmitted segment, because when the ACK arrives you can't tell whether it acknowledges the original or the retransmission. RTT sampling only uses unambiguous exchanges (or explicit timestamps, which modern stacks carry as a TCP option).

### Duplicate ACKs and fast retransmit: loss detection without waiting

Waiting a full RTO for every loss would be brutal. TCP has a faster signal.

When a segment goes missing but *later* segments keep arriving, the receiver keeps emitting the same cumulative ACK — "still waiting for byte 1001" — once for each out-of-order arrival. These are **duplicate ACKs**. One duplicate could just mean reordering. But the classic heuristic says three duplicate ACKs (four identical ACKs total) is strong evidence of a real hole, not mere reordering.

On the third duplicate ACK, the sender performs **fast retransmit**: it immediately resends the missing segment without waiting for the RTO. The connection barely stumbles instead of stalling.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: seq 1 (bytes 1-1000)
    R->>S: ACK 1001
    S--xR: seq 1001 (bytes 1001-2000) LOST
    S->>R: seq 2001 (bytes 2001-3000)
    R->>S: ACK 1001 (dup #1, SACK 2001-3000)
    S->>R: seq 3001 (bytes 3001-4000)
    R->>S: ACK 1001 (dup #2, SACK 2001-4000)
    S->>R: seq 4001 (bytes 4001-5000)
    R->>S: ACK 1001 (dup #3, SACK 2001-5000)
    Note over S: 3 dup ACKs -> fast retransmit
    S->>R: seq 1001 (retransmit)
    R->>S: ACK 5001 (hole filled, cumulative jump)
```

**Three duplicate ACKs trigger an immediate resend of the missing segment — no timeout needed — and one retransmission un-jams everything the receiver was holding.**

Notice the last ACK: the moment the hole fills, the cumulative ACK leaps from 1001 to 5001, because the receiver had been buffering the out-of-order segments all along.

### SACK: telling the sender exactly what's missing

The sequence diagram above already shows the fix for the cumulative-ACK blind spot. **Selective Acknowledgment (SACK)** is a TCP option, negotiated during the handshake, that lets the receiver attach up to a few ranges of "I also hold these bytes above the hole": `ACK 1001, SACK 2001-5000`.

With SACK, the sender knows precisely that only 1001–2000 is missing, and retransmits just that. Without SACK, a sender recovering from multiple losses in one window has to guess — often retransmitting data the receiver already has, or discovering the losses one RTT at a time. SACK matters most exactly when things are worst: multiple losses per window on a long, fat path. Every mainstream OS negotiates it by default today; if you ever see a capture where SACK isn't negotiated, something (usually an old middlebox) stripped it, and loss recovery on that path will be visibly clumsier.

### The sliding window: pipelining with a leash

Stop-and-wait — send one segment, wait for its ACK, send the next — would limit throughput to one segment per RTT. On a 50 ms RTT path that's absurd. So TCP keeps **many segments in flight at once**, bounded by a window.

Picture the sender's byte stream as a tape with a window sliding along it:

```mermaid
flowchart TD
    subgraph tape["Sender's byte stream (left = oldest)"]
        A["1. Sent & ACKed<br/>(done, forget)"] --> B["2. Sent, awaiting ACK<br/>(in flight — keep copy)"]
        B --> C["3. May send now<br/>(inside window)"]
        C --> D["4. Beyond window<br/>(must wait)"]
    end
    ACKin["Incoming ACK N"] -->|"left edge advances to N"| B
    WIN["Window size = min(rwnd, cwnd)"] -->|"sets right edge"| C
```

**The window is the sender's leash: ACKs pull its left edge forward, the advertised window sets its right edge, and only region 3 may be transmitted.**

Every arriving ACK does two jobs: it lets the sender discard its copies of the newly acknowledged bytes (region 2 shrinks from the left) and it slides the whole window right, admitting fresh bytes into region 3. Data flows in bursts clocked by returning ACKs — TCP is often described as "ACK-clocked" for this reason.

The window size also puts a hard ceiling on throughput. You can never have more than one window of unacknowledged data in flight, and each window takes at least one RTT to acknowledge, so:

**max throughput ≤ window / RTT**

This inequality is worth memorizing — it explains an entire genre of "why is my transfer slow on a fast link" mysteries, and it's the doorway to the bandwidth-delay product discussion in rung 5.

### The receive window (rwnd): flow control proper

Where does the window size come from? In this lesson's half of the story: **from the receiver**.

The receiver maintains a buffer where arriving in-order data sits until the application `read()`s it. Every ACK the receiver sends carries a **window advertisement**: "I have this many bytes of buffer space free." The sender treats that as a hard cap on unacknowledged in-flight data.

Now the crucial dynamic: the buffer drains only as fast as the *application* reads. If the application is slow — busy, blocked on a database call, paused in a debugger — the buffer fills, and the advertised window shrinks with each ACK. If the buffer fills completely, the receiver advertises a **zero window**, and the sender must stop entirely. This is **backpressure**, propagated across the network: a slow consumer in one process throttles a producer on another continent, with no application-level protocol needed.

Two machine details keep the zero-window state from wedging:

- **Window update problem:** when the application finally reads and space frees up, the receiver sends a window update. But that update is a bare ACK — if it's lost, the sender still thinks the window is zero, the receiver thinks it told the sender to resume, and both wait forever. To prevent this deadlock, a sender facing a zero window periodically sends **zero-window probes** — tiny segments that provoke the receiver into re-stating its current window.
- **Silly window syndrome:** naive implementations could advertise tiny windows (a few bytes) as soon as a few bytes drain, causing the connection to degenerate into a stream of tiny inefficient segments. Real stacks avoid it by rule: receivers don't advertise small window increases (wait until a full segment's worth or a decent fraction of the buffer is free), and senders avoid sending tiny segments when more data is coming (that's Nagle, next).

```mermaid
stateDiagram-v2
    [*] --> Open : receiver has buffer space
    Open --> Shrinking : app reads slower than data arrives
    Shrinking --> Open : app catches up, window re-grows
    Shrinking --> ZeroWindow : buffer full, rwnd = 0
    ZeroWindow --> ZeroWindow : sender sends periodic zero-window probes
    ZeroWindow --> Open : app reads, window update ACK arrives
```

**Flow control is a live feedback loop: the receiver's application read-rate directly opens and closes the sender's spigot, and probes prevent the shut state from deadlocking.**

One more sizing detail: the window field in the TCP header is 16 bits — a max of 64 KB, laughably small for modern paths. The **window scale option**, negotiated in the handshake (rung 2's SYN options suddenly matter), multiplies the advertised value by a power of two, allowing windows into the hundreds of megabytes. Modern OSes also **auto-tune** receive buffers, growing them as a connection demonstrates it can use more — which is why you almost never hand-tune socket buffers anymore, and also why a middlebox that strips the window-scale option can silently cap a connection at 64 KB per RTT.

### Nagle's algorithm: don't spray crumbs

The last piece of this rung sits on the sender side. Interactive applications generate tiny writes — a telnet session sends one keystroke at a time, and a naive TCP would wrap each 1-byte payload in ~40 bytes of TCP/IP headers. Nagle's algorithm is the sender-side rule against this waste:

> If there is unacknowledged data in flight, buffer small writes and coalesce them; send the accumulated small data only when the previous data is ACKed (or when you've accumulated a full-size segment).

Self-tuning and elegant: on a fast LAN, ACKs return quickly and small writes flow almost unimpeded; on a slow path, writes coalesce into efficient full segments.

The famous failure mode is **Nagle + delayed ACK**. Sender: "I won't send this small segment until I get an ACK." Receiver: "I won't ACK until more data arrives or my delay timer fires." Result: the connection idles for the delayed-ACK interval on every exchange — a recurring stall that murders latency-sensitive request/response traffic built from small writes. This is why latency-sensitive software (games, trading systems, many RPC stacks, Redis clients) sets `TCP_NODELAY` to disable Nagle, and why "have you set TCP_NODELAY" is the first question when someone reports mysterious fixed-size delays on small messages.

The better fix, when you control the code, is to not generate silly write patterns in the first place: build the full message in your own buffer and hand it to TCP in one `write()`, rather than dribbling out a header write, then a body write, then a checksum write.

> **Common misconception:** "The receive window and congestion window are two names for the same thing." They are entirely different mechanisms answering different questions. The **receive window (rwnd)** is *advertised by the receiver* and protects the receiver's buffer — it's explicit, exact, and travels in every ACK. The **congestion window (cwnd)** is *inferred by the sender* and protects the network in between — it's a guess, continuously revised from loss and delay signals, and never appears on the wire. A sender is limited by whichever is smaller at that moment. When a transfer is slow, "which window is the binding constraint?" is the first diagnostic fork in the road: rwnd-bound means the far application isn't reading; cwnd-bound means the network path is the limit.

## The workflow (copy this)

When a TCP transfer is slow or stalling and you need to reason about reliability/flow-control behavior, work this sequence:

1. **Establish the RTT and the achieved throughput.** `ping` (or the RTT column in a packet capture) for the former; the transfer tool's own numbers for the latter. Compute `throughput × RTT` — that's the window the connection is effectively running at. If that number is suspiciously close to 64 KB, suspect a window-scaling problem.

2. **Capture the handshake.** In Wireshark/tcpdump, look at the SYN and SYN-ACK options: Was SACK permitted by both sides? Was window scale negotiated, and with what shift? Was a sensible MSS exchanged? Most pathological connections announce their pathology in the first two packets.

3. **Watch the advertised window over time.** Wireshark's "Window Scaling" stream graph (or just the `win=` column, remembering to apply the scale factor) shows rwnd across the connection. A window that steadily shrinks toward zero — or hits `TCP ZeroWindow` markers — says the *receiving application* is the bottleneck, not the network. Stop debugging the network and go profile the reader.

4. **Look for retransmission signatures and classify them.** Wireshark flags `Fast Retransmission`, `Retransmission` (timeout-based), `Dup ACK`, and `Out-of-Order`. The classification matters:
   - Bursts of dup-ACKs followed by a fast retransmit = ordinary loss, handled gracefully; some are normal on any real path.
   - RTO-based retransmissions (long gaps, then a resend) = bad — either heavy loss, loss of the *last* segment of an exchange (no following data means no dup ACKs, so only the timer can save you), or a broken path.
   - Retransmissions of data the SACK blocks show the receiver already had = spurious retransmission; suspect a too-aggressive RTO or a path with wild RTT variance.

5. **Check for the Nagle/delayed-ACK stall.** The signature: request/response traffic where a small final piece of each message consistently departs a fixed several-dozen-milliseconds after the rest. If you see it, check whether the sending code does multiple small writes per message and whether `TCP_NODELAY` is set.

6. **Only then think about congestion control.** If rwnd never binds, there's no zero-window, loss is present, and throughput tracks a sawtooth or ramp pattern — you're cwnd-bound, and rung 4 is your lesson.

The discipline this workflow encodes: **decide whether you're receiver-limited, sender-behavior-limited (Nagle/small writes), or network-limited before touching any knob.** Each has a completely different fix, and the symptoms genuinely look alike from the application's point of view ("it's slow").

## Produce the artifact

Do this on any machine with Wireshark (or tcpdump) — 20 minutes, and it permanently converts this lesson from theory to something you've seen:

1. Start a capture filtered to one connection, then download a moderately large file over HTTP from any server that's at least a few tens of ms away (so the window dynamics are visible).
2. In Wireshark, open **Statistics → TCP Stream Graphs → Time Sequence (tcptrace)** for the download direction. Identify, on the real graph: the data segments climbing, the ACK line chasing them, and the receive-window line above — the vertical gap between the data line and the window line is the sender's remaining leash.
3. Find the SYN/SYN-ACK and write down: MSS, window scale shift on each side, SACK-permitted or not.
4. Now artificially create a zero-window: write a tiny client (a dozen lines of Python) that connects to something serving bulk data, reads a little, then sleeps for 30 seconds without reading. Capture it. Find the shrinking `win=` values, the `TCP ZeroWindow` flag, and the sender's `TCP ZeroWindowProbe` packets while your client sleeps. Then let it read again and watch the window update un-stick the flow.
5. Write a five-line summary in your notes: observed RTT, negotiated window scale, the largest in-flight amount you saw, and the computed `window / RTT` ceiling versus the throughput you actually got.

If you complete step 4, you have personally witnessed flow control doing its job — receiver backpressure crossing the network — which is the single concept this rung exists to install.

## Pitfalls

- **Conflating flow control with congestion control.** Covered above, but it's the #1 error at this rung and it will silently corrupt your reasoning in rungs 4, 5, and 9 if it survives. rwnd = receiver's explicit limit; cwnd = sender's inferred network limit; effective window = min of the two.
- **Assuming ACKed means delivered-to-application.** An ACK means the receiver's *TCP* has the bytes buffered — not that the application has read them, and certainly not that it has processed them. If the receiving process crashes after ACKing, the data is gone and the sender will never know. Application-level acknowledgments exist because TCP's cannot make this promise.
- **Assuming segment boundaries survive.** TCP is a byte stream. One `send()` does not equal one `recv()`. Every protocol on TCP needs its own framing (length prefixes, delimiters). Code that "works on localhost" because writes happen to arrive intact breaks the moment coalescing or segmentation kicks in.
- **Blaming the network when the receiver is the bottleneck.** A shrinking advertised window is the receiver's application failing to keep up. Teams have re-provisioned links to fix what was actually a slow consumer thread. Look at rwnd first — it's free information in every capture.
- **Treating every retransmission as a crisis.** Some loss and fast-retransmit activity is normal on real paths — TCP is *designed* to run at the edge of loss (rung 4). The pathological signatures are RTO-based stalls and spurious retransmissions, not the mere presence of dup ACKs.
- **Setting TCP_NODELAY reflexively — or never.** Disabling Nagle is right for latency-sensitive request/response traffic with small messages, and it's harmless if you also write in whole messages. But it's a workaround for write-pattern problems as often as it's a genuine need; fixing the code to write complete messages in one call is the cleaner cure.
- **Forgetting the last-segment blind spot.** Dup-ACK-based fast retransmit needs *subsequent* data to generate dup ACKs. Lose the final segment of a response and there's nothing behind it — recovery waits for a full RTO. This is why small request/response exchanges feel loss much more painfully than bulk transfers, an observation that returns with force in rung 5.

## Terms used

- **ACK (acknowledgment):** field in the TCP header; `ACK N` = "I hold every byte below N; send N next." Cumulative.
- **Delayed ACK:** receiver tactic of briefly waiting before ACKing so one ACK can cover more data.
- **Duplicate ACK:** repeated ACK for the same byte, emitted when out-of-order data arrives; three of them conventionally trigger fast retransmit.
- **Fast retransmit:** resending a segment on dup-ACK evidence instead of waiting for the timeout.
- **RTO (retransmission timeout):** adaptive timer, derived from smoothed RTT + variance, that forces retransmission when ACKs stop; backs off exponentially on repeated failure.
- **Karn's algorithm:** rule that RTT samples must not be taken from retransmitted segments (ambiguous ACKs).
- **SACK (selective acknowledgment):** TCP option letting the receiver report exact ranges held above a hole, so the sender retransmits only what's missing.
- **Sliding window:** the pipelining scheme — a bounded region of the byte stream may be in flight unacknowledged; ACKs slide it forward.
- **rwnd (receive window):** buffer space the receiver advertises in every ACK; the flow-control limit.
- **cwnd (congestion window):** the sender's inferred network-capacity limit (rung 4); effective send limit is min(rwnd, cwnd).
- **Zero window / zero-window probe:** rwnd = 0 halts the sender; periodic probes prevent deadlock if the reopening window update is lost.
- **Silly window syndrome:** degenerate tiny-window, tiny-segment behavior; avoided by receiver and sender heuristics.
- **Window scale option:** handshake option multiplying the 16-bit window field by a power of 2, enabling windows far beyond 64 KB.
- **Nagle's algorithm:** sender rule to coalesce small writes while data is unacknowledged; disabled by `TCP_NODELAY`.
- **Backpressure:** a slow consumer throttling a fast producer; TCP implements it end-to-end via the shrinking rwnd.

## Going deeper

- **Stevens, *TCP/IP Illustrated, Vol. 1*** — the canonical treatment; the chapters on TCP data flow, retransmission, and flow control are the long-form version of this lesson, with real traces throughout.
- **RFC 9293 (TCP)** — the current consolidated TCP specification; readable for the window and ACK machinery.
- **RFC 2018 (SACK)** and **RFC 7323 (window scale + timestamps)** — short, and worth skimming to see how options extend a 1981 protocol without breaking it.
- **Grigorik, *High Performance Browser Networking*, ch. 2** — the same mechanics viewed from the application's seat, and the bridge to rungs 4 and 5.
- John Nagle's own commentary (he's active on tech forums under his own name) on the delayed-ACK interaction is a fun primary-source read: he considers the interaction a bug in delayed ACK as much as in his algorithm.

## Check yourself

1. A receiver sends `ACK 5001, SACK 7001-9000`. Exactly which bytes does the sender know are missing, and what should it retransmit?
2. Your service's advertised window keeps shrinking and eventually the capture shows `TCP ZeroWindow`. What is the bottleneck, and what would you investigate — the network path, the sender, or something else?
3. Why does losing the *last* segment of an HTTP response hurt more than losing one in the middle?
4. A colleague says "we set the receive buffer to 4 MB, so we can get 4 MB/s from that server." The path RTT is 100 ms. What's the actual ceiling that buffer implies, and what formula gives it?
5. Requests to a backend consistently take ~40 ms longer than expected, and the capture shows the final small segment of each request departing late. Name the interaction, and give two distinct fixes.

<details><summary>Answers</summary>

1. Missing: bytes 5001–7000 (the cumulative ACK says everything below 5001 arrived; the SACK block says 7001–9000 arrived). The sender should retransmit only 5001–7000, not anything at or above 7001.
2. The bottleneck is the *receiving application* — it isn't reading from its socket fast enough, so the receive buffer is filling. Investigate the consumer process: blocked threads, slow downstream calls, GC pauses, a paused debugger. The network is exonerated by the shrinking rwnd.
3. Fast retransmit relies on duplicate ACKs, which are generated only when data *after* the hole keeps arriving. Behind the last segment there is no more data, so no dup ACKs are produced and recovery must wait for the full retransmission timeout — a much longer stall.
4. Throughput ≤ window / RTT = 4 MB / 0.1 s = 40 MB/s is the *ceiling* that buffer allows — but a ceiling is not a promise; actual throughput can be lower for congestion or application reasons. (If the colleague's link or expectation is other than this, the formula window/RTT is the reasoning tool.)
5. The Nagle + delayed-ACK interaction: the sender holds a small trailing segment waiting for an ACK, while the receiver holds the ACK waiting for more data or a timer. Fixes: (a) set `TCP_NODELAY` on the sending socket; (b) restructure the code to write each message in a single `write()` so no small trailing segment exists. (Reducing the receiver's delayed-ACK behavior is a third, less portable option.)

</details>

## TL;DR

- IP delivers "maybe, maybe out of order"; TCP builds "exactly once, in order" on top using numbered bytes + ACKs + timers.
- Sequence numbers name **bytes**, not segments; TCP is a stream — framing is your application's job.
- Cumulative `ACK N` = "have everything below N." SACK adds "and also these ranges above the hole," making multi-loss recovery precise.
- Loss detection is two-tier: **3 dup ACKs → fast retransmit** (fast, cheap) and **RTO** (slow safety net, exponential backoff, adaptive from RTT mean + variance).
- The **sliding window** keeps many segments in flight; throughput ≤ window / RTT — memorize this.
- **Flow control (rwnd)** = receiver-advertised buffer space, explicit in every ACK, protects the receiver; **congestion control (cwnd)** = sender-inferred, protects the network; the sender obeys min(rwnd, cwnd).
- Shrinking rwnd / ZeroWindow means the *receiving app* is slow — that's backpressure working, not a network fault; probes prevent zero-window deadlock.
- Window scale (handshake option) lifts the 16-bit / 64 KB window cap; SACK and scale are both negotiated in the SYN exchange, so the first two packets of a capture tell you a lot.
- Nagle coalesces small writes; combined with delayed ACK it causes fixed small stalls — fix with `TCP_NODELAY` or by writing whole messages at once.
- Diagnostic order: receiver-limited (rwnd)? sender-behavior-limited (Nagle/small writes)? Only then network-limited (cwnd, rung 4).
