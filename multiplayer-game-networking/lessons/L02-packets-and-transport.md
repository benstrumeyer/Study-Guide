# L02 — How Bits Cross the Wire: UDP, TCP, and Reliability

> **The pipe doesn't care about your game**: the network hands you raw bytes, decides nothing about order or arrival, and your job is to build the right guarantees on top of that chaos.

**Tier:** Beginner  ·  **Lesson handle:** For chat, player movement, and a one-time pickup event, pick a delivery mode (reliable-ordered, reliable-unordered, or unreliable) and justify each choice in two sentences.

---

## Intuition

Picture a postal service staffed entirely by overworked couriers who never sleep, never communicate with each other, and have no memory of what they delivered yesterday.

You hand each courier a sealed envelope. They run to the destination. Most of the time they make it. Occasionally one trips in a puddle and the letter is lost forever. Occasionally two letters you sent ten seconds apart arrive in the wrong order because the second courier took a shortcut. Nobody calls you to say the letter arrived. Nobody calls you to say it didn't.

That is the internet's default delivery model, and it is called **UDP**.

Now imagine a different service. You hire a dedicated courier who stands at the door, waits for a signed receipt before handing over each letter, and will re-send it as many times as necessary until they get that signature. Letters always arrive in the exact order they were sent, and if one gets lost the whole queue stalls until that specific letter is re-delivered. This service is slower, especially when the roads are muddy, but nothing ever goes missing and nothing ever arrives out of order.

That is **TCP**.

The entire art of game networking transport boils down to this question: *which service do you hire for which kind of information, and when does it make more sense to build your own custom courier rules on top of the first service?*

---

## What's Actually Happening

### The Anatomy of a Packet

When your game sends data across a network, the data doesn't travel as one continuous stream. It travels as **packets** — small, self-contained chunks of bytes. Think of each packet as a tiny capsule with two parts: a **header** and a **payload**.

The header is the addressing information: where this capsule came from, where it's going, how big it is, and a few other bookkeeping numbers that routers along the way need to do their jobs. The payload is your actual game data — the player position, the chat message, whatever you put in.

When you hear the word **datagram**, that's just the formal name for a self-contained packet that includes enough addressing to get itself to its destination. UDP sends datagrams. Each one is independent: the network makes no assumption that datagrams from the same sender are related to each other.

### Sockets and Ports

A **socket** is the software object your program uses to talk to the network. When you open a socket, the operating system assigns it an **IP address** (which identifies the machine) and a **port number** (which identifies the specific program or service on that machine). Port numbers range from 0 to 65535. The well-known ones — 80 for HTTP, 443 for HTTPS — are reserved. Game servers typically pick a port in the dynamic/private range (49152–65535) or something in the registered range.

When your game client sends a packet, it says: "Deliver this to IP address X, port Y." The server's socket is listening on port Y. When the packet arrives, the operating system reads the port number and hands the bytes to the right program. Multiple clients can connect to the same server IP and port because the OS tracks the *full four-tuple*: source IP, source port, destination IP, destination port. Each combination is unique.

This matters in practice because your game server will have one socket and hundreds of clients sending to it simultaneously. The OS sorts the incoming packets and your server code processes them one at a time in a loop. We'll talk more about server architecture later in the ladder; for now, just know that ports are how the OS routes packets to the right program.

### UDP: The Unreliable Courier

**UDP** stands for User Datagram Protocol. It adds almost nothing on top of raw IP. You call send, the bytes go out, and that's it. No handshake, no receipt, no retransmission.

What UDP gives you:
- **Low overhead.** The UDP header is 8 bytes. Compare that to a TCP header of at least 20 bytes, often more.
- **Low latency.** There's no connection setup (TCP needs a three-way handshake before you can send a single byte). There's no waiting for acknowledgements before the next send.
- **No head-of-line blocking** (more on this in a moment).
- **You control everything.** If you want reliability, you build it yourself, exactly as bespoke as your game needs.

What UDP does not give you:
- Guaranteed delivery. Packets can be lost.
- Guaranteed ordering. Packet 5 might arrive before packet 3.
- Guaranteed uniqueness. Very rarely, a packet might arrive twice (network duplication is rare but real).
- Any knowledge of what happened. UDP is fire-and-forget.

### TCP: The Reliable Courier

**TCP** stands for Transmission Control Protocol. It adds a substantial stack of guarantees on top of IP, all of them implemented through acknowledgements, retransmission timers, and flow control.

What TCP gives you:
- **Guaranteed delivery.** If a packet is lost, TCP automatically retransmits it. Your application code never sees the gap.
- **Guaranteed ordering.** The stream of bytes your application reads is always in the exact order they were written, no matter what happened in transit.
- **Congestion control.** TCP automatically backs off when the network is saturated, trying to be a good citizen and not flood the pipe.
- **Error detection.** TCP has checksums.

What TCP costs you:
- **Latency on loss.** When a packet is lost, TCP stalls the entire stream until that packet is retransmitted and acknowledged. This is called **head-of-line blocking**.
- **Connection overhead.** You need a three-way handshake (SYN, SYN-ACK, ACK) before any data flows. That's one full round trip before the first byte.
- **Nagle's algorithm** (by default). TCP tries to batch small writes together into bigger packets for efficiency, which introduces artificial delay. Games almost always disable this (`TCP_NODELAY`), but you have to remember to do it.
- **No message boundaries.** TCP is a byte stream. If you send two messages of 50 bytes each, the receiver might get them as one 100-byte blob or as four 25-byte pieces. You have to implement your own framing (typically a length prefix or a delimiter).

### Head-of-Line Blocking: The Real Villain

This concept is so important it deserves its own section.

Imagine you're streaming player positions. You send position update #1, then #2, then #3. They all travel as separate TCP packets. Packet #2 gets lost in transit.

TCP knows packet #2 is missing because the sequence numbers jump. So it holds back packets #3, #4, #5, and everything after them in the receiver's buffer, waiting for #2 to be retransmitted. Your game gets nothing — the socket appears silent — for however long retransmission takes. On a good connection that might be 50–100ms. On a bad one, multiple retransmits, and you're looking at hundreds of milliseconds or more.

Here's the brutal part: **position update #3 is staler than position update #2 was when it was sent.** By the time TCP re-delivers #2 and then hands you #3, you've received information that is ancient by action-game standards. And position updates are exactly the kind of data where the old value is worthless — you only care about the latest one.

Head-of-line blocking is why action games abandoned TCP. The retransmission guarantee, which sounds helpful, actively makes things worse when you're dealing with high-frequency state that becomes stale the moment it's delayed.

### The Reliability Spectrum

Reliability is not binary. It's a dial with many positions. Here are the most useful ones:

**Unreliable-unordered**: Fire and forget. Send it, never know if it arrived, might arrive in any order. Perfect for data that becomes worthless if it's late — player position, projectile state, input samples that have been superseded.

**Unreliable-sequenced**: Like unreliable, but the receiver discards any packet with a sequence number older than the last one it accepted. If packet 7 arrives, then packet 5 arrives late, packet 5 is silently dropped. You always have the latest, never an old one. Still no retransmission.

**Reliable-unordered**: If a packet doesn't get acknowledged, resend it until it does. But don't care what order packets arrive in. Good for events where each one must happen but the order doesn't matter — "player collected item A" and "player collected item B" are both important, but it doesn't matter which is processed first.

**Reliable-ordered**: Resend until acknowledged AND hold later packets in a buffer until all earlier ones have been delivered in sequence. This is what TCP gives you on the whole stream. Useful for things like chat messages (you want them in order and you don't want to miss any).

Most game networking libraries give you all of these as channel types rather than forcing you to choose one protocol. You send your player position on an unreliable channel and your chat on a reliable-ordered channel, all over the same UDP socket.

### How Reliability Is Built on Top of UDP

Building reliability yourself sounds daunting but the core loop is simple:

1. Attach a **sequence number** to each packet. A monotonically increasing integer.
2. The receiver sends back **acknowledgements** (ACKs) — small packets saying "I received sequence number N."
3. The sender keeps a buffer of sent-but-not-yet-acknowledged packets. If a timeout expires without an ACK, it resends that packet.
4. The receiver tracks which sequence numbers it has seen and can send **NACK** (negative acknowledgement) or use **bitmask ACKs** — a 32-bit integer where each bit represents whether one of the last 32 packets was received.

The bitmask approach is efficient and is used by many game networking libraries. Instead of sending one ACK per packet, each outgoing packet from the receiver piggybacks a bitmask of recent receives. The sender reads the bitmask and knows immediately which of the last 32 packets were lost.

This is sometimes called **reliable UDP** or **application-layer reliability**, and it lets you apply reliability selectively — only to the channels that need it — rather than to the entire connection.

### Packet Size and Fragmentation (MTU)

Every network link has a **Maximum Transmission Unit** (MTU): the largest payload it can carry in one piece. The standard internet MTU for Ethernet is 1500 bytes. The IP and UDP headers eat 28 of those bytes, leaving you roughly **1472 bytes** of usable payload per packet.

What happens if you try to send more than the MTU?

At the IP layer, the packet gets **fragmented**: split into multiple smaller packets. The receiving IP stack reassembles them. This sounds transparent, but it's a problem for games:

- **All-or-nothing delivery at the application layer.** If any fragment of a fragmented UDP datagram is lost, the entire datagram is lost. The OS discards the partial reassembly. You get nothing.
- **Fragmentation is expensive.** Routers that fragment packets burn extra CPU and memory.
- **Some routers silently drop fragmented packets** or have reduced buffers. Corporate firewalls and some ISPs block IP fragments entirely.

The practical rule: **keep your UDP packets under the MTU.** In game networking, a common target is staying under 1200 bytes of payload. This leaves headroom for tunneling, VPNs, PPPoE overhead, and other protocol layers that some players' connections might have. If your game state for one tick is larger than that, split it across multiple packets, prioritize which state goes first, or send different clients only the state relevant to them (interest management — a later topic on this ladder).

**Path MTU Discovery** (PMTUD) is a mechanism that lets you probe the actual MTU of the path to a given host. Some game networking libraries do this automatically; others leave it to you. If you see mysterious packet loss only for large packets, a path MTU mismatch is a common culprit.

### Why Action Games Build on UDP

By now the answer should feel obvious, but let's state it cleanly.

Action games — shooters, fighting games, racing games, battle royales — have these properties:

1. **State updates are frequent** (20–60+ times per second per client).
2. **Old state is worthless.** A position update from 200ms ago is noise, not signal.
3. **Packet loss is tolerable** if it's occasional. A dropped position update means a brief visual hitch, not a broken game.
4. **Packet loss under TCP's model is intolerable.** Head-of-line blocking turns occasional loss into perceptible freezes.
5. **Latency is more important than completeness.** Players will accept a rare visual glitch. They will not accept input feeling "sticky" or "laggy."

UDP lets you decide, for each type of data, what guarantees you actually need. You apply reliability only where it earns its cost. That fine-grained control is impossible with TCP, which applies the same heavyweight guarantee to every single byte.

This doesn't mean TCP is wrong for games. Turn-based games, card games, board games — anything where latency is not a primary concern and consistency is critical — often use TCP and do just fine. Some real-time games use TCP for their lobby and matchmaking traffic (where reliability matters and latency doesn't) and UDP for their in-game traffic (where the reverse is true).

The rule is: **match your transport to your data's latency budget and loss tolerance, not to the transport's feature list.**

### Practical Library Landscape

In the real world, you rarely write raw socket code. Here are the common layers:

**ENet** — a thin, mature C library (often used via bindings) that adds reliable/unreliable channels, sequencing, and peer management over UDP. Very common in indie games and older titles.

**GameNetworkingSockets (GNS)** — Valve's open-source library, extracted from Steam's networking stack. Provides reliable and unreliable channels over UDP, with optional encryption, P2P NAT traversal, and relay through Valve's network. Used in many shipped titles.

**KCP** — a lightweight reliable-UDP protocol focused on minimizing latency at the cost of bandwidth. Popular in some mobile and Asian-market games.

**WebRTC Data Channels** — for browser-based or cross-platform multiplayer, WebRTC provides a standardized reliable/unreliable transport over UDP with built-in NAT traversal and encryption. More complex to set up but solves a lot of infrastructure problems.

**QUIC** — a modern protocol (the basis for HTTP/3) that runs over UDP and provides multiple independent streams without head-of-line blocking between streams. Solves the HOL-blocking problem for stream-based communication. Some game frameworks are beginning to explore it.

**Unity**: Unity's Netcode for GameObjects historically used LLAPI (deprecated) and now recommends Unity Transport Package (UTP), which is a UDP-based transport with configurable reliability channels. Unity Relay uses this under the hood.

**Unreal Engine**: Unreal's networking stack runs over UDP by default. It implements its own reliability, ordering, and channel system. The `UChannel` abstraction — actor, control, voice — each maps to a reliability mode.

**Godot**: Godot's high-level multiplayer API uses ENet under the hood by default, with a WebRTC option available via plugin.

The pattern is consistent across all of them: UDP at the bottom, application-layer reliability layered on top, with separate channels for different reliability needs.

Concretely, in ENet that split is one call per channel, not one call per protocol:

```c
// ENet: one channel per reliability need, both over the same UDP peer
ENetPacket *pos = enet_packet_create(&posUpdate, sizeof(posUpdate), 0);
enet_peer_send(peer, /* channel */ 0, pos);   // unreliable — movement

ENetPacket *pickup = enet_packet_create(&pickupEvent, sizeof(pickupEvent),
                                         ENET_PACKET_FLAG_RELIABLE);
enet_peer_send(peer, /* channel */ 1, pickup); // reliable — one-shot event
```

---

## The Workflow (copy this)

Use this procedure whenever you're designing the transport layer for a new game feature.

1. **Name the data.** What exactly are you sending? Player position, a chat message, a "you picked up the sword" event, health regeneration tick?

2. **Ask: what if this packet is lost?**
   - Does the game break permanently? → Reliable.
   - Is the next update going to correct the situation anyway? → Unreliable.
   - Does the player miss out on something they can never get back? → Reliable.

3. **Ask: what if this packet arrives late or out of order?**
   - Would applying it after a newer update cause a visible glitch or logical error? → Unreliable-sequenced or reliable-unordered.
   - Must earlier events be processed before later ones? → Reliable-ordered.
   - Would applying it out of order be invisible or harmless? → Reliable-unordered.

4. **Assign a channel type** from the spectrum:
   - Unreliable (raw): frequent, replaceable state.
   - Unreliable-sequenced: frequent state where you want latest-only.
   - Reliable-unordered: events that must arrive, order unimportant.
   - Reliable-ordered: events that must arrive in sequence.

5. **Check your packet size.** If the payload for one update tick might exceed 1200 bytes, plan for prioritization or fragmentation at the application layer.

6. **Consider frequency.** Reliable channels with retransmission add bandwidth overhead proportional to packet loss rate times packet frequency. Don't put 60Hz data on a reliable channel unless you've accepted that cost.

7. **Document the channel assignment** in your networking design doc or code comments. Future-you will thank present-you.

---

## Produce the Artifact

The lesson handle is: *For chat, player movement, and a one-time pickup event, pick a delivery mode (reliable-ordered, reliable-unordered, or unreliable) and justify each choice in two sentences.*

Work through each one now. Don't just read the answers — write them in your own words, then compare.

**Chat messages**

Your answer should point to **reliable-ordered**. Here's why: if a chat message is lost, the recipient never sees it — that's a broken experience. Chat messages need to arrive in the order they were sent, because a reply that appears before the question it's answering is confusing.

A good two-sentence justification: *Chat must use reliable-ordered delivery because a missing message is information the player permanently loses, and receiving messages out of order breaks conversational meaning. Head-of-line blocking is acceptable here because chat is low-frequency — one message every few seconds — so a brief stall while retransmitting has negligible impact on gameplay.*

**Player movement**

Your answer should point to **unreliable** (or unreliable-sequenced). Here's why: position updates are sent 20–60 times per second. Any given update is superseded by the next one within 16–50ms. A missed position update produces a small visual hitch. Waiting for a retransmit would produce a large stall that's far worse than the hitch. The "loss" is self-correcting.

A good two-sentence justification: *Player position should use unreliable delivery because position data is replaced by the next update within milliseconds, making an occasional dropped packet visible only as a brief stutter rather than a game-breaking gap. Waiting for a TCP-style retransmit on old position data would introduce head-of-line blocking that freezes movement for far longer than the original jitter.*

**One-time pickup event**

Your answer should point to **reliable-unordered**. Here's why: "player picked up the sword" is a one-shot event. If the server never receives it, the game state is permanently wrong — the sword is still on the ground, the player never has it. It must arrive. But the order relative to other events might not matter; it doesn't have to precede or follow any specific other event to be logically correct.

A good two-sentence justification: *The pickup event must use reliable delivery because if it's lost, the game state diverges permanently — the sword remains unclaimed on the server while the player believes they have it. Ordering relative to other pickup events doesn't matter, so reliable-unordered avoids the head-of-line blocking that reliable-ordered would introduce if an earlier event were retransmitting.*

If your justifications hit those key points — frequency, replaceability, permanence of loss, ordering need — you've got the concept. The specific words don't matter; the reasoning does.

---

## Pitfalls

**1. Putting everything on a reliable channel "just to be safe."**
It feels safer, and for small game jams with low player counts you might not notice the cost. In production, reliable channels under packet loss generate retransmits that compound: a 5% loss rate on a 60Hz channel means three retransmits per second per client, all consuming bandwidth and adding latency to other reliable messages in the queue.
*Fix: Default to unreliable for all state that will be re-sent anyway. Only escalate to reliable when you can answer "what breaks permanently if this is lost?"*

**2. Sending packets larger than the path MTU.**
Symptoms: mysterious packet loss that only affects certain packets, or loss that varies wildly by player geography. Fragmented UDP datagrams have a much higher effective loss rate than unfragmented ones because a single lost fragment drops the whole datagram.
*Fix: Cap your per-packet payload at 1200 bytes. If you need to send more state, split it across multiple packets and apply priority: send the most important state first.*

**3. Forgetting that reliable-ordered is stream-like across the channel.**
You implement a reliable-ordered channel for game events. You send event A (a slow server-side database lookup result) and event B (a fast local collision result). Event B is ready to deliver, but event A hasn't arrived yet, so B is held in the buffer. The player sees event B delayed even though it arrived first.
*Fix: Use reliable-unordered when event order doesn't matter, or use multiple channels with separate ordering scopes so slow events don't block fast ones.*

**4. Disabling Nagle but forgetting to set `TCP_NODELAY`.**
You're using TCP for a game component. You remember that Nagle's algorithm batches small writes, causing artificial delay, so you plan to disable it. Then you forget to actually set the socket option in code. You spend two hours debugging "why does my TCP feel laggy compared to my UDP?"
*Fix: Make `TCP_NODELAY` part of your socket setup checklist, not an afterthought. Add a comment next to it explaining why it's there so the next developer doesn't "clean it up."*

**5. Confusing sequence numbers with timestamps.**
You use a sequence number to detect which packet is "newer," but your sequence number only goes up to 255 and wraps around. Packet 254, 255, 0, 1 — your "is this newer?" check breaks at the wraparound boundary.
*Fix: Use 32-bit sequence numbers (they wrap too, but at four billion — a game session won't hit it). When you do need wrap-around-safe comparison, implement it explicitly: packet A is newer than B if `(A - B) mod 2^N < 2^(N-1)`.* 

**6. Treating packet loss as a binary event.**
You test your game on a local network (zero loss, zero jitter) and everything is silky smooth. You ship. Players on mobile or congested home connections experience your "unreliable" player movement as teleporting because ten consecutive packets were lost in a burst — a real-world pattern that your test environment never exposed.
*Fix: Use a network simulation tool (most engines have one, or use `tc netem` on Linux, `Network Link Conditioner` on macOS) to inject 5%, 10%, even 20% packet loss and 50–200ms jitter as part of regular development testing.*

---

## Terms Used

- **Packet**: A discrete unit of data transmitted across a network, consisting of a header (addressing and metadata) and a payload (application data).
- **Datagram**: A self-contained, independent packet that carries enough addressing information to be routed from source to destination without requiring a prior connection.
- **Socket**: An OS-level object representing one endpoint of a network connection, identified by an IP address and port number.
- **Port**: A 16-bit number (0–65535) that identifies a specific service or application on a host. Allows the OS to route incoming packets to the correct program.
- **UDP (User Datagram Protocol)**: A minimal transport protocol that sends datagrams with no guarantee of delivery, ordering, or deduplication.
- **TCP (Transmission Control Protocol)**: A transport protocol that provides reliable, ordered, error-checked delivery of a byte stream, with automatic retransmission and congestion control.
- **Head-of-line blocking**: A TCP characteristic where a lost packet causes all subsequent packets in the stream to wait in the receiver's buffer until the lost packet is retransmitted and delivered. Catastrophic for high-frequency game state.
- **Acknowledgement (ACK)**: A message sent by a receiver to confirm that a packet (or range of packets) was received.
- **NACK (Negative Acknowledgement)**: A message sent by a receiver to explicitly report that a specific packet was not received.
- **Bitmask ACK**: A compact acknowledgement scheme where a single integer's bits each represent whether one of the last N packets was received. Common in game networking.
- **Sequence number**: A monotonically increasing integer attached to each packet so the receiver can detect loss, duplicates, and out-of-order arrival.
- **Reliable-ordered delivery**: A mode where every packet is guaranteed to arrive and to be processed in the order it was sent.
- **Reliable-unordered delivery**: A mode where every packet is guaranteed to arrive, but ordering is not guaranteed or enforced.
- **Unreliable delivery**: A mode where packets may be lost, duplicated, or arrive out of order; no retransmission.
- **Unreliable-sequenced delivery**: Unreliable delivery where the receiver silently discards any packet with a sequence number older than the last accepted one, ensuring only the latest data is ever seen.
- **MTU (Maximum Transmission Unit)**: The maximum payload size (in bytes) that a network link can carry in a single packet. Typically 1500 bytes on Ethernet; games target ~1200 bytes to stay safely under path MTU.
- **Fragmentation**: The process by which IP splits a packet larger than the MTU into multiple smaller packets. If any fragment is lost, the entire datagram is lost at the application layer.
- **Path MTU**: The smallest MTU along the entire route between two hosts. Path MTU Discovery (PMTUD) probes this value.
- **Nagle's algorithm**: A TCP optimization that delays sending small packets until a larger amount of data has accumulated, reducing overhead but adding latency. Almost always disabled in game networking via `TCP_NODELAY`.
- **Retransmission**: The act of re-sending a packet that was not acknowledged within a timeout period.
- **Reliability spectrum**: The range of delivery guarantees from fully unreliable to fully reliable-ordered, with multiple intermediate modes. Game networking uses different points on this spectrum for different data types.
- **Channel**: A logical subdivision of a connection, each with its own reliability and ordering configuration. Allows different data types to use different delivery modes on the same underlying socket.
- **ENet**: A lightweight, mature UDP networking library providing reliable/unreliable channels and peer management.
- **GameNetworkingSockets (GNS)**: Valve's open-source networking library providing UDP-based transport with reliability, sequencing, and optional encryption/relay.

---

## Going Deeper

**Before the next rung:**
- Download a game networking library (ENet or GameNetworkingSockets both have good documentation and examples) and write a minimal client-server pair. Send player position on an unreliable channel and a "connected" event on a reliable channel. Watch in a packet capture (Wireshark) and observe the sequence numbers, ACKs, and retransmissions.
- Use your engine's built-in network simulation (or `tc netem` on Linux) to inject 10% packet loss and 100ms jitter. Play your minimal demo and feel the difference between how unreliable and reliable channels behave under stress.
- Read Glenn Fiedler's "Networking for Game Programmers" articles — specifically "UDP vs TCP" and "Sending and Receiving Packets." They're freely available online, written by a veteran of AAA game networking, and go deeper on sequence number math and acknowledgement bitfields than this lesson has room for.
- If you want to understand the full TCP specification, RFC 793 is the source document. You don't need to memorize it, but skimming it once gives you a visceral sense of how much TCP is doing that UDP doesn't.

**Bridging to the next rung:**

Now you know how bits move between two machines — what guarantees you have, what you have to build yourself, and why. But we've been talking as if there's one server and one client, connected simply. Real multiplayer games have a more complicated topology question sitting underneath all of this: *who is the server?* Is it a dedicated machine in a data center? Is it one of the players' PCs? Is there even a central authority at all?

The answers to those questions determine latency, cheat resistance, hosting cost, and how hard it is to implement all the sync logic we'll be building. In Rung 3, we climb up from transport and look at the game's topology — the relationship between hosts, servers, clients, and peers — and why the choice you make at this level shapes every design decision that follows.
