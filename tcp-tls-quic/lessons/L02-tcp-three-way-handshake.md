# The TCP Three-Way Handshake

> A TCP "connection" is nothing but two machines agreeing on where to start counting bytes — the handshake is that agreement, and the state machine is everything that can happen to it afterward.

**Tier:** 2/10 - The Handshake | **Lesson handle:** `tcp-three-way-handshake`

## Intuition

Rung 1 left you with a postal service that moves postcards: IP delivers individual packets, best-effort, with no memory of what came before. Nothing on the wire knows about "connections." A router forwarding your packet has no idea it belongs to a session; it just reads the destination address and shoves it out an interface.

So here is the puzzle this rung answers: **if the wire is stateless, what is a TCP connection?**

The answer is that a connection is a *shared fiction*, held entirely in the memory of the two endpoints. Each side keeps a small block of state — roughly: "I am talking to address A, port B; the next byte I send is number X; the next byte I expect to receive is number Y." That's it. No router, switch, or cable between them stores any of it. (Middleboxes like NATs and firewalls *do* snoop on this fiction and keep their own shadow copies, which becomes a major plot point at rung 9 — but they are eavesdroppers on the agreement, not parties to it.)

For the fiction to work, both sides must agree on the starting numbers. That agreement is the three-way handshake:

1. **"I'd like to talk. I'll start counting my bytes at X."** (SYN)
2. **"Fine. I heard: you start at X. I'll start counting mine at Y."** (SYN-ACK)
3. **"Confirmed: you start at Y."** (ACK)

Why three messages and not two? Each side is proposing a number, and each proposal needs an acknowledgment, over a channel that can lose or delay messages. That is four logical acts: propose→confirm in each direction. TCP compresses them into three packets by piggybacking the server's proposal and its confirmation of the client's proposal into a single segment (the SYN-ACK). Two packets can't do it — the server would never learn whether the client received its number, so the server couldn't safely treat the connection as live.

The handle for this rung: *a connection is just two computers agreeing on where to start counting.* Everything after the handshake — the state machine, FIN, RST, TIME_WAIT — is bookkeeping around the lifecycle of that agreement: how it forms, how it ends politely, and how it dies violently.

## What's actually happening

### The three segments, byte by byte

TCP segments carry a set of header flags; the handshake uses two — **SYN** (synchronize) and **ACK** (acknowledge) — plus two 32-bit header fields, the **sequence number** and the **acknowledgment number**.

```mermaid
sequenceDiagram
    participant C as Client (active opener)
    participant S as Server (passive opener, LISTEN)
    Note over C: picks ISN x (randomized)
    C->>S: SYN, seq = x
    Note over C: state -> SYN_SENT
    Note over S: picks ISN y (randomized)
    S->>C: SYN + ACK, seq = y, ack = x + 1
    Note over S: state -> SYN_RCVD
    C->>S: ACK, ack = y + 1
    Note over C,S: both ESTABLISHED — data may flow
    C->>S: first data, seq = x + 1 (often rides in the same segment as the ACK)
```

**The whole handshake is two number proposals and two confirmations, packed into three packets — one full round trip before the client can send data it knows the server will accept.**

Walk through what each field means:

- **SYN (client → server).** The client picks an **initial sequence number (ISN)**, call it `x`, and sends a segment with the SYN flag set and `seq = x`. The SYN flag says "treat my sequence field as a proposal for where my byte numbering starts." The client is now in state `SYN_SENT`.
- **SYN-ACK (server → client).** The server, which was sitting in `LISTEN`, does two things in one segment: it acknowledges the client's proposal (`ACK` flag set, `ack = x + 1`) and makes its own proposal (`SYN` flag set, `seq = y`, its own independently chosen ISN). The server moves to `SYN_RCVD`.
- **ACK (client → server).** The client confirms the server's number: `ACK` flag, `ack = y + 1`. On sending it, the client is `ESTABLISHED`. When the server receives it, the server is `ESTABLISHED` too.

Two details in there repay attention.

**Why `x + 1` and not `x`?** Sequence numbers count *bytes*, and the acknowledgment number always means "the next byte I expect from you." The SYN flag itself, despite carrying no data, **consumes one sequence number** — it occupies position `x` in the stream. So the first byte of real data the client sends is numbered `x + 1`, and the server's `ack = x + 1` reads as "I have everything through your SYN; next I expect byte x+1." The FIN flag consumes a sequence number for the same reason: both are events in the stream that must themselves be acknowledgeable. A pure ACK, by contrast, consumes nothing — you can send a thousand ACKs and the sequence number doesn't move.

**Why is the ISN random rather than zero?** Two reasons, one about correctness and one about security:

1. *Old duplicates.* Packets can be delayed in the network and arrive long after they were sent. If every connection between the same two ports started counting at 0, a stale segment from a *previous* connection (same addresses, same ports) could arrive with a sequence number that looks perfectly valid for the *current* connection, silently corrupting the stream. Starting each connection at a different point in the 32-bit space makes that collision unlikely. The original TCP specification (RFC 793) tied the ISN to a clock for exactly this reason.
2. *Off-path attackers.* To inject data into (or reset) someone else's TCP connection without seeing its traffic, an attacker must guess an in-window sequence number. Predictable ISNs made that trivial — this was a real class of spoofing and hijacking attack. Modern stacks generate ISNs with a keyed hash of the connection's addresses and ports plus a clock (the approach standardized in RFC 6528), so ISNs are unpredictable to outsiders while still monotonic-ish within a connection pair.

One more thing the handshake does besides number agreement: the SYN segments carry **TCP options** — the two sides exchange things like their maximum segment size (MSS), whether they support selective acknowledgment (SACK), window scaling, and timestamps. These can only be negotiated here; you cannot bolt them on mid-connection. Rung 3 leans on several of them. This is also why the handshake, and not just the data transfer, matters: it is the connection's constitutional convention.

### What "connection" means, precisely

After the handshake, each endpoint holds a **Transmission Control Block (TCB)** — kernel memory recording the 4-tuple (source IP, source port, destination IP, destination port), the current state, both sequence-number horizons, window sizes, negotiated options, and timers. The 4-tuple is the connection's identity: it is how an arriving segment gets matched to the right TCB. This has a consequence you'll meet again at rung 9: if either endpoint's IP address changes (phone hops from Wi-Fi to cellular), the 4-tuple changes, no TCB matches, and the connection is simply dead. TCP connections are welded to addresses; QUIC's connection IDs exist precisely to break that weld.

> **Common misconception:** "The network establishes a connection for TCP, like a phone circuit being switched." No. Nothing in the network path is reserved, configured, or informed. Every segment of an established connection is routed independently, exactly like the postcards of rung 1, and different segments may even take different paths. The connection exists only as matching state in two endpoint kernels. This is why a server can hold a connection to a client that vanished hours ago (a *half-open* connection) and not know it until it next tries to send: silence and absence look identical when there is no circuit to test.

### The state machine at a glance

The handshake and teardown are the two interesting regions of TCP's connection state machine. You do not need to memorize every arc, but you should be able to place any state a tool like `netstat` or `ss` shows you into the story: *opening*, *talking*, or *closing*.

```mermaid
stateDiagram-v2
    [*] --> LISTEN: passive open (server)
    [*] --> SYN_SENT: active open, send SYN (client)
    LISTEN --> SYN_RCVD: recv SYN, send SYN-ACK
    SYN_SENT --> ESTABLISHED: recv SYN-ACK, send ACK
    SYN_RCVD --> ESTABLISHED: recv ACK
    ESTABLISHED --> FIN_WAIT_1: app closes, send FIN
    ESTABLISHED --> CLOSE_WAIT: recv FIN, send ACK
    FIN_WAIT_1 --> FIN_WAIT_2: recv ACK of FIN
    FIN_WAIT_2 --> TIME_WAIT: recv FIN, send ACK
    CLOSE_WAIT --> LAST_ACK: app closes, send FIN
    LAST_ACK --> [*]: recv ACK of FIN
    TIME_WAIT --> [*]: 2MSL timer expires
```

**Left path down = the side that closes first (active closer, ends in TIME_WAIT); right path = the side that closes second (passive closer, ends via LAST_ACK).**

Reading tips for the diagram:

- **LISTEN** is not a connection. It is a standing offer — a socket waiting for SYNs. Each arriving handshake spawns a *separate* connection with its own TCB; the listening socket stays in LISTEN forever. This is how one server port serves thousands of clients: the connections differ in the client half of the 4-tuple.
- **SYN_RCVD** is where half-done handshakes wait. The server has committed memory (a TCB, or at least a slot in the SYN backlog) for a client that has not yet proven it will finish. This asymmetry is exploitable: a **SYN flood** sends storms of SYNs (often from spoofed addresses) and never completes step three, exhausting the backlog so real clients get refused. The classic countermeasure, **SYN cookies**, is elegant: the server encodes the connection's essentials *into its own ISN choice* and keeps no state at all until the final ACK arrives and the cookie checks out — the handshake's math, turned into a stateless proof-of-work check on the client's reachability.
- The state machine also contains rare arcs this lesson skips (simultaneous open, where both sides SYN at once; CLOSING, when both FIN simultaneously). Know they exist; don't memorize them.

### Teardown: four segments, two half-closes

Closing is *not* the handshake in reverse, and it takes four segments rather than three, for a principled reason: **a TCP connection is two independent one-way byte streams**, and each direction must be closed separately. "I'm done sending" says nothing about whether you're done receiving.

- The side that decides to close first (the **active closer**) sends a **FIN** ("no more bytes from me after this sequence number") and enters `FIN_WAIT_1`.
- The peer ACKs the FIN — and may keep sending data as long as it likes. This is a **half-close**: one stream shut, the other open. The peer sits in `CLOSE_WAIT` (waiting for its own application to finish and call close), the active closer in `FIN_WAIT_2`.
- Eventually the peer's application closes too; the peer sends its own FIN (`LAST_ACK`), the active closer ACKs it, and the peer is done.
- The active closer, having sent the final ACK, enters **TIME_WAIT**.

The four segments are FIN, ACK, FIN, ACK. (The middle ACK and FIN sometimes coalesce into one segment when the passive closer has nothing more to send, which is why you'll occasionally see a three-segment close in captures.)

**Why TIME_WAIT exists** — this is the part everyone gets wrong, so take it slowly. The active closer waits in TIME_WAIT for twice the "maximum segment lifetime" (2MSL — MSL is a defined bound on how long a segment can survive in the network; implementations commonly make the whole wait around a minute) before releasing the TCB. Two jobs:

1. **Reliable termination of the other side.** The final ACK might be lost. If it is, the peer (stuck in LAST_ACK) will retransmit its FIN. Someone must still be around to re-ACK it — otherwise the peer's retransmitted FIN hits a machine with no matching TCB and gets a RST, making a clean close end in an error. TIME_WAIT is that someone.
2. **Quarantining old duplicates.** It prevents a new connection from being created on the *same 4-tuple* while stray segments from the old one could still be wandering the network. 2MSL guarantees anything from the old incarnation has died in transit before the tuple is reusable. This is the same "old duplicates" enemy the random ISN fights — defense in depth around the counting agreement.

The practical consequence: **TIME_WAIT lands on whoever closes first.** A busy server (or client-side proxy) that actively closes tens of thousands of short connections accumulates tens of thousands of TIME_WAIT entries. They are cheap individually, but the 4-tuple reservation can exhaust the *client's* ephemeral port range when one client machine churns connections to one server endpoint — a classic load-generator and reverse-proxy failure. The architectural fixes are at rung 5 (connection reuse) — not sysctl whack-a-mole.

### RST: the violent exit

FIN says "I have no more data, let's finish properly" — it is part of the stream, sequenced and acknowledged. **RST (reset)** says "there is no conversation," and it is not part of any stream: no ACK, no handshaking, the connection is simply gone the instant it's received. You'll see RSTs when:

- a SYN arrives at a port nobody is listening on (this RST is what "connection refused" means);
- a segment arrives for a connection the receiver has no TCB for — e.g., the server rebooted and the client, knowing nothing, sends data on its half-open connection; the reboot-fresh server RSTs it;
- an application aborts rather than closes, or a middlebox (firewall, IDS) decides to kill the connection by forging RSTs into it — possible for any on-path device precisely because a RST with a believable sequence number is all it takes.

FIN vs RST is a diagnostic gift: in a capture, a close via FIN means both applications finished on purpose; a close via RST means something *decided* the connection should not exist — crashed process, refused port, middlebox interference, or a peer that never knew about your half of the fiction.

| | FIN | RST |
|---|---|---|
| Meaning | "No more data from me" | "No such connection" |
| Sequenced/ACKed? | Yes — consumes a sequence number, is retransmitted if lost | No — fire and forget |
| Data after it? | Other direction may continue (half-close) | Nothing; both directions dead instantly |
| Typical cause | Application called close | Refused port, crashed peer, abort, middlebox |
| What a trace tells you | Orderly shutdown | Something went wrong — find out what knew the connection shouldn't exist |

**FIN is a signature on the agreement's last page; RST is tearing the paper up.**

## The workflow (copy this)

Goal: stop *believing* the handshake and *watch* one. This works on macOS/Linux with `tcpdump`, or Windows with Wireshark (use capture filter `tcp port 80`).

1. **Capture a handshake against a real server.** In one terminal:
   `sudo tcpdump -n -S 'tcp and host example.com'`
   (`-n` = no name resolution, `-S` = print *absolute* sequence numbers, not relative ones.) In another terminal: `curl http://example.com/ >/dev/null`. Use plain HTTP for now so TLS noise doesn't bury the transport story — TLS gets rungs 6-8 to itself.
2. **Identify the three handshake segments.** Look for `Flags [S]`, then `Flags [S.]` (tcpdump prints ACK as `.`), then `Flags [.]`. Write down both ISNs from the capture.
3. **Verify the arithmetic.** Check that the SYN-ACK's ack field equals client-ISN + 1, and the final ACK's ack field equals server-ISN + 1. Then find the first data segment (`Flags [P.]`, with a length) and confirm its sequence number is client-ISN + 1 — the SYN really did consume one number.
4. **Watch the teardown.** At the end of the curl exchange, find the FINs (`Flags [F.]`) and their ACKs. Note *which side sent FIN first* — that side owns the TIME_WAIT.
5. **See the state machine live.** Immediately after the transfer, run `ss -tan | grep -i time-wait` (Linux) or `netstat -an | grep TIME_WAIT`, and find your connection's 4-tuple sitting in TIME_WAIT. Wait a minute or two, run it again, and watch it evaporate as 2MSL expires.
6. **Provoke a RST.** `curl http://example.com:81/ --connect-timeout 5` against a filtered port usually times out silently, so use a host you control or localhost: `curl http://127.0.0.1:9/` while capturing on loopback. You'll see SYN → RST with no SYN-ACK: connection refused, on the wire.

Run this once and the flags, the +1s, and TIME_WAIT stop being trivia — they become things you have personally watched happen.

## Produce the artifact

Create **`handshake-autopsy.md`**: an annotated dissection of one real connection, from your own capture in the workflow above. It must contain:

1. The raw tcpdump/Wireshark lines for the three handshake segments and the teardown segments (trimmed to the relevant fields).
2. Next to each line, one sentence in your own words: which state each endpoint is in *after* this segment, and what the seq/ack numbers prove.
3. The two ISNs, and explicit arithmetic showing `ack = ISN + 1` in both directions, plus the first data byte's sequence number.
4. A closing paragraph (5-8 sentences) answering: *who closed first, who held TIME_WAIT, and what specifically would break if TIME_WAIT were skipped on this connection?*

Done well, this one page is your proof you can read any TCP capture's opening and closing — a skill every later rung (loss at rung 3, handshake latency at rung 5, QUIC's fused handshake at rung 9) builds on.

## Pitfalls

- **Thinking sequence/ack numbers count packets.** They count *bytes* (plus one each for SYN and FIN). An ACK of 4001 means "I have every byte through 4000," regardless of how many segments carried them.
- **Being fooled by Wireshark's relative numbering.** By default Wireshark displays sequence numbers *relative* to the ISN, so every handshake looks like it starts at 0. That's a display convenience, not the wire truth. Turn it off (or use `tcpdump -S`) at least once, or you'll half-believe ISNs really are zero.
- **Treating TIME_WAIT as a bug or a leak.** It is a correctness mechanism doing its job. If it's causing port exhaustion, the design problem is churning short connections (fix with reuse/pooling — rung 5), not the state itself.
- **Assuming an idle connection is alive.** No traffic means no verification. A peer that lost power leaves a half-open connection you'll only discover on your next send (retransmissions, then failure) — or never, if you never send. This is why application-level keepalives and timeouts exist.
- **Confusing FIN with "connection over."** FIN closes one direction. The other side may legitimately keep streaming data at you after you've sent your FIN — code that stops reading after closing its write side breaks real protocols.
- **Blaming the server for "connection refused" vs "timeout" without distinguishing them.** Refused = a RST came back = the machine is reachable and the port has no listener. Timeout = SYNs vanished = host down, or (more often) a firewall silently dropping. Different diagnoses, different fixes.
- **Forgetting the handshake is also option negotiation.** MSS, SACK, window scaling, timestamps only exist if both SYNs offered them. A middlebox that strips options during the handshake degrades the whole connection's lifetime behavior.

## Terms used

- **SYN / ACK / FIN / RST** — TCP header flags: synchronize (propose ISN), acknowledge, finish (close my direction), reset (abort; no such connection).
- **ISN (initial sequence number)** — the randomized 32-bit starting point each side picks for numbering its bytes.
- **Sequence number / acknowledgment number** — byte-position counters; ack = "next byte I expect from you."
- **Active/passive open** — initiating the handshake (client) vs listening for it (server).
- **Active/passive closer** — whoever sends the first FIN vs the side that responds; the active closer inherits TIME_WAIT.
- **TCB (Transmission Control Block)** — the kernel state block that *is* the connection at one endpoint.
- **4-tuple** — (src IP, src port, dst IP, dst port); the connection's identity for matching segments to TCBs.
- **Half-open connection** — one side holds connection state the other side has lost (crash, reboot); undetectable until traffic flows.
- **Half-close** — one direction FINed, the other still sending; legal and sometimes intentional.
- **TIME_WAIT / 2MSL** — the active closer's quarantine period: twice the maximum segment lifetime, to re-ACK a lost final exchange and let old duplicates die.
- **SYN flood / SYN cookies** — resource-exhaustion attack on SYN_RCVD state; the stateless-server defense that encodes the connection into the ISN.
- **MSS, SACK, window scaling** — options negotiated only in the SYN segments; they star in rung 3.

## Going deeper

- **RFC 9293** — the current consolidated TCP specification (obsoletes RFC 793); Section 3.5 covers establishment, 3.6 covers closing, and the full state diagram is in Section 3.3.2. Read the state diagram with this lesson's Mermaid version beside it.
- **RFC 6528** — "Defending against Sequence Number Attacks": why and how ISNs are randomized.
- **RFC 4987** — "TCP SYN Flooding Attacks and Common Mitigations": the SYN cookie story in full.
- **Stevens, *TCP/IP Illustrated, Vol. 1*** — the chapters on TCP connection establishment and termination remain the best walkthrough ever written, built entirely on real captures (the same method as this lesson's workflow).
- **Grigorik, *High Performance Browser Networking*, ch. 2** — reframes this rung's handshake as a *latency cost*, the thread rungs 5-9 pull on.
- Look ahead: rung 3 fills the ESTABLISHED box (what the sequence numbers do for a living); rung 6 shows TLS 1.3 adding its own handshake on top of this one; rung 9 shows QUIC collapsing both into one round trip.

## Check yourself

1. Why does the handshake require three segments — what exactly goes unconfirmed in a two-segment version, and for which side?
2. The server's SYN-ACK carries `ack = x + 1` even though the client sent no data. What does the `+1` acknowledge, and which other flag behaves the same way?
3. Give the two independent reasons ISNs are randomized rather than starting at zero.
4. Your monitoring shows thousands of sockets in TIME_WAIT on a reverse proxy. What single fact about the proxy's behavior does this reveal, and what two correctness jobs are those sockets performing while they sit there?
5. A client sends data on a connection that was ESTABLISHED yesterday; it immediately receives a RST. Reconstruct the most likely history of the server across those hours.

<details><summary>Answers</summary>

1. Each side's ISN proposal needs its own confirmation. With only SYN and SYN-ACK, the *server's* proposal is never confirmed — the server can't know the client received its ISN (or that the client is even real and reachable), so it couldn't safely enter ESTABLISHED. The third segment is the client's confirmation of the server's number.
2. The `+1` acknowledges the SYN flag itself, which consumes one sequence number even though it carries no data — it occupies position `x` in the client's stream, so the next expected byte is `x + 1`. FIN behaves the same way; both must be sequenced so their delivery can be acknowledged and retransmitted.
3. (a) Correctness: distinct starting points keep delayed segments from a previous connection on the same 4-tuple from being mistaken for valid segments of the current one. (b) Security: an off-path attacker who can predict sequence numbers can inject data or forge RSTs into a connection they can't observe; randomized ISNs (RFC 6528) make guessing infeasible.
4. The proxy is the *active closer* — it sends the first FIN on (many, short) connections. While in TIME_WAIT those sockets (a) stand ready to re-ACK a retransmitted FIN if the final ACK was lost, so the peer's close completes cleanly, and (b) reserve the 4-tuple for 2MSL so stray old segments can't be misread by a new connection reusing it.
5. The server lost its TCB — almost certainly a reboot or crash (or the process died and another isn't listening in a way that preserves state). The client held a half-open connection all along; silence made the loss invisible. When the client's data segment arrived, the server found no matching TCB and answered with RST: "no such connection."

</details>

## TL;DR

- A TCP connection is state in two endpoint kernels — the network holds nothing; the 4-tuple is its identity.
- The handshake is a numbering agreement: SYN proposes the client's ISN, SYN-ACK confirms it and proposes the server's, ACK confirms the server's. Three packets, one round trip, then data.
- SYN and FIN each consume one sequence number, which is why acks during open/close are ISN + 1.
- ISNs are randomized to dodge stale segments from prior connections and to stop off-path injection attacks.
- The SYN segments also negotiate options (MSS, SACK, window scaling) — the connection's one-time constitutional convention.
- SYN_RCVD holds server memory for unproven clients; SYN floods exploit it, SYN cookies answer by encoding state into the ISN.
- Close takes four segments (FIN/ACK × 2) because each direction of the byte stream shuts independently; half-close is legal.
- The active closer waits in TIME_WAIT for 2MSL: to re-ACK a lost final FIN and to quarantine the 4-tuple against old duplicates.
- RST is the no-ceremony abort: connection refused, crashed peer, or middlebox surgery — in a trace, FIN means "finished," RST means "investigate."
- TCP connections are welded to IP addresses via the 4-tuple; remember this when QUIC's connection IDs unweld them at rung 9.
