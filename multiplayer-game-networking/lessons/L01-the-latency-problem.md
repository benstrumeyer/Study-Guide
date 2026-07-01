# L01 — Why Networked Games Are Hard

> **The shared illusion is expensive**: every multiplayer game is two or more players convincing themselves they are living inside the same moment, but physics says they cannot be.

**Tier:** Beginner  ·  **Lesson handle:** Draw a two-clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.

---

## Intuition

Imagine you and a friend are playing chess by shouting moves across a long hallway. You call out "e4" and wait. Your friend hears it a fraction of a second later, shouts back "e5", and you hear that a fraction later still. While the sound is travelling, both of you are sitting there with a slightly different picture of the game: you have already moved your pawn, but your friend's board still shows the old position. When your friend's reply finally reaches you, you update. When your shout reaches them, they update. For a tiny slice of time — the time sound needs to cross the hallway — you each see something the other cannot see.

Now shrink the hallway to the length of an internet cable and speed up the game to sixty decisions per second. You have just described every multiplayer game ever made.

The hallway distance is **latency**. It is not a bug in your code. It is physics. Light — and the electrical signals that travel at nearly the speed of light through fibre-optic cables — still takes time to cross a continent. A signal from New York to London and back travels roughly 11,000 km round-trip. Light in a vacuum does that in about 37 milliseconds. Real fibre, routers, and network stacks push the practical minimum above 70–80 ms even under ideal conditions. When you add wireless hops, congested routers, and residential internet equipment, numbers above 100 ms are common, and spikes to 300 ms or more happen regularly.

Seventy milliseconds does not sound like much. But a game running at 60 frames per second shows a new frame every 16.6 ms. Seventy milliseconds is more than four frames. At 100 ms it is six frames. At 300 ms it is eighteen. If every action had to wait for confirmation from the other side before it appeared on your screen, your character would feel like it was moving through wet concrete. This is the core problem of networked game development, and everything else in this guide is a collection of clever tricks to paper over it without the player noticing.

---

## What's Actually Happening

### The Game Loop and the Tick

Before we can understand why the network causes problems, we need to understand what a game is doing locally with no network at all.

Every game runs a loop. It has done since Pong. The structure is always roughly:

1. Read player input
2. Update the game world (run physics, apply rules, move entities)
3. Render to screen
4. Go back to step 1

One complete pass through this loop is called a **frame**. If a game runs at 60 fps, it executes this loop sixty times every second, spending about 16.6 ms per frame.

In multiplayer games, especially server-authoritative ones, the concept of a **tick** becomes important. A tick is a discrete unit of simulation time — one step of the world simulation, on a fixed schedule. Servers often run at a fixed tick rate independent of any rendering: 20 ticks/s, 64 ticks/s, and 128 ticks/s are common in different genres. The tick rate determines how often the server processes input and how granular the simulation is. A server running at 20 ticks/s updates the world fifty milliseconds at a time; at 128 ticks/s it updates every ~7.8 ms.

The tick rate matters for networking because it determines the minimum spacing between authoritative state updates. If the server ticks twenty times per second, the client at best gets new ground-truth information twenty times per second — every 50 ms — regardless of how fast the local frame rate is.

### Round-Trip Time (RTT)

**RTT** is the time it takes for a message to travel from your machine to another machine and back. It is also called **ping**, after the network diagnostic tool of the same name that measures it by sending a tiny packet and timing the round trip.

RTT is the foundational metric in multiplayer networking. When a player on a fighting game presses "punch", the relevant question is: how long before the server knows about that input, and how long before the player's screen reflects the server's response? The answer, in the naivest possible design, is "one full RTT."

RTT is measured in milliseconds (ms). In practice:

- **Under 30 ms** — excellent; typical for same-city or LAN connections
- **30–80 ms** — good; most competitive online games feel responsive here
- **80–150 ms** — acceptable for most genres; fighting games start to feel sluggish
- **150–300 ms** — noticeable lag; tolerable for turn-based or slow-paced games
- **Over 300 ms** — poor; most real-time games become unpleasant or unplayable

These are rough guidelines, not hard laws. A well-engineered game at 150 ms RTT can feel better than a poorly-engineered game at 50 ms.

### Latency Versus Bandwidth

These two words are often confused by newcomers. They measure completely different things.

**Latency** is delay — how long it takes for a single byte to travel from A to B. Think of it as the speed of the channel.

**Bandwidth** is throughput — how many bytes per second the channel can carry. Think of it as the width of the pipe.

A transatlantic fibre link might have enormous bandwidth (hundreds of gigabits per second) while still having 70 ms of latency, because that 70 ms is irreducible physics: it takes time for light to cross an ocean, no matter how wide the pipe. You cannot reduce latency by adding more bandwidth, any more than you can make sound travel faster by shouting louder.

For multiplayer games, latency is almost always the more painful constraint. A typical online game session uses somewhere between 10 and 100 kilobits per second — a trivial fraction of any modern residential connection's bandwidth. What the game cannot buy with any amount of money is fewer milliseconds between the player's input and the world's response.

### Jitter

Even if your average latency is 60 ms, individual packets do not all arrive exactly 60 ms after they were sent. The variation in arrival time from packet to packet is called **jitter**.

Jitter happens because packets are routed through shared infrastructure. A router that is momentarily busy processing other traffic will hold your packet in a queue before forwarding it. Wireless signals fluctuate. Traffic conditions change. The result is that one packet might arrive in 45 ms, the next in 80 ms, the one after in 55 ms. If your game is naively rendering whatever the latest packet says, the jittery arrivals translate directly into jittery, stuttery movement — entities teleporting in small jumps rather than moving smoothly.

Managing jitter is one of the reasons multiplayer games maintain a small **receive buffer** (also called a **jitter buffer** or **playout buffer**). Instead of consuming packets the moment they arrive, the game holds them briefly and plays them back on a slightly delayed, smooth schedule. This trades a little extra latency for smooth interpolation. More on this in later lessons.

### Packet Loss

Networks do not guarantee delivery. IP — the Internet Protocol — is explicitly a "best effort" service. Packets can and do get lost: dropped by an overloaded router, discarded by a faulty switch, or simply eaten by the chaos of wireless interference. Packet loss of 0.1–1% is normal on residential internet connections. On bad days or bad connections, it can reach 5–10% or higher.

For real-time games, packet loss is painful in a different way than for file downloads. When you download a file, the protocol (usually TCP) retransmits lost packets automatically and you eventually get everything — you just have to wait. But in a fast game, a lost packet containing player positions from 60 ms ago is already stale by the time it could be retransmitted. Retransmitting it may arrive 100 ms after it was originally sent, which is now useless old news. This is why many games deliberately use UDP (the unreliable protocol) rather than TCP, accepting loss in exchange for not being held hostage to retransmission delays. We will explore this in L02.

### The Speed-of-Light Floor

Here is a fact that trips up many newcomers: **you cannot beat the speed of light.** This sounds obvious but its implications are profound.

Light travels in a vacuum at approximately 299,792 km/s. Signals in glass fibre travel at roughly 200,000 km/s (about two-thirds of c). The straight-line distance from Los Angeles to New York is about 3,940 km. A signal along that path (never perfectly straight in practice) takes at minimum about 20 ms one way, 40 ms round-trip. Add the routing overhead through dozens of intermediate nodes and you are looking at 60–80 ms in practice, even on a good day.

No software optimization, no faster computer, no smarter code can reduce this number. It is baked into the universe. This is why game developers talk about latency as a given and their job as hiding it — not eliminating it.

The practical corollary: a player in Japan playing a game with servers in Europe will always have at least 150–200 ms RTT, and probably more. You cannot engineer your way to 20 ms across 9,000 km. Server placement and regional infrastructure matter enormously for competitive games, which is why large publishers operate servers on every continent.

### The Shared Illusion

Now we can state the core problem precisely.

A multiplayer game presents every player with an image of the same world. But that world's ground truth lives on a server (or in the most authoritative client, in peer-to-peer games). Every player's machine is working with information that is at least one RTT out of date — because the most recent update they received was sent some time ago, and any update they send will not influence the server's world for some time to come.

When player A presses left at time T, player A's screen can show that movement immediately (we will see why later, in lessons about client-side prediction). But player B does not know about that leftward movement until T + network delay. And when the server sends its authoritative confirmation back to player A, player A receives it at T + RTT. Meanwhile the game world has continued ticking forward.

Both players are looking at the same game, but they are each looking at it from a different moment in time, and neither moment is "now" on the server. The shared illusion is exactly that — an illusion, maintained by increasingly sophisticated tricks that this guide will teach you.

---

## The Workflow (copy this)

Use this procedure every time you start thinking about a networking problem. It keeps you grounded in the physical realities before you reach for code.

1. **Identify the two endpoints.** Who is sending? Who is receiving? Is there a server in between, or is this peer-to-peer?

2. **Estimate the RTT.** Where are your players likely to be? Same city? Cross-continent? Look up typical RTTs for those routes. Do not assume 20 ms.

3. **Identify what is time-sensitive.** Not all data needs to arrive instantly. Chat messages can be delayed. A player's position that others see in real time cannot.

4. **Draw the timeline.** Literally sketch it on paper or a whiteboard: left axis is time (in ms), right side has two vertical bars (client and server, or two clients). Draw arrows for messages and label them with your estimated RTT.

5. **Ask: what does each side know at each moment?** Where is the uncertainty? What is each machine displaying that might be wrong?

6. **Name the lag.** Is your problem high RTT? Jitter? Packet loss? They have different solutions. Misidentifying the cause leads to wrong fixes.

7. **Check the tick rate.** If your server only ticks 20 times a second, no client-side tricks can create more information than that; the server's decisions arrive at most every 50 ms.

---

## Produce the Artifact

The lesson handle is: **Draw a two-clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.**

Here is how to do it.

### Step 1 — Set up your page

Take a sheet of paper (or a text file — anything you can draw lines in). Draw two vertical lines from top to bottom, spaced well apart. Label the left line **CLIENT (Player A)** and the right line **SERVER**. Along the top, write a time scale. You can use whatever units feel comfortable — milliseconds work well. Mark 0 ms, 50 ms, 100 ms, 150 ms, and 200 ms at regular intervals going down the page (time moves downward, as in most network diagrams).

### Step 2 — The action

At T = 0 ms on the CLIENT line, draw a dot and label it: **"Player presses Jump."** This is the moment the player's finger hits the key.

### Step 3 — The outbound trip

From that dot, draw a diagonal arrow pointing down-right toward the SERVER line. Label this arrow **"Input packet (jump command)"**. The arrow should arrive at the SERVER line at T = 50 ms (you are assuming a one-way latency of 50 ms, which would be a 100 ms RTT). Draw a dot on the SERVER line at T = 50 ms and label it **"Server receives jump, updates world."**

### Step 4 — The server's reply

At T = 50 ms on the SERVER line, draw another diagonal arrow pointing down-left toward the CLIENT line. Label it **"State update (player is now jumping)"**. The arrow arrives at the CLIENT line at T = 100 ms. Draw a dot there and label it **"Client receives confirmation."**

### Step 5 — A second player (optional but illuminating)

If you want to show why other players also cannot see the truth in real time, add a third vertical line on the far right and label it **CLIENT (Player B)**. Draw a separate arrow from the SERVER at T = 50 ms diagonally to Player B's line. It arrives at T = 50 ms + Player B's one-way latency. If Player B is further away, their dot is lower on the page.

### Step 6 — The written explanation

Below your diagram, write (in your own words, not copied from here) a short paragraph that answers: "Why can't both screens show the same truth at the same instant?"

A good answer hits these points:

- The jump happened on Player A's machine at T = 0. Only Player A's machine knows about it at T = 0.
- The server did not know until T = 50. For those 50 ms, the server's world had no jumping player.
- Player A's screen only got confirmation at T = 100. The server's answer traveled back through the same delay.
- During all of T = 0 to T = 100, each participant had a different picture of the world — all of them valid given what that machine could have known, and none of them perfectly matching what any other machine saw.
- No faster code fixes this. The delay is distance, and distance is physics.

If you can draw that diagram from memory and say that paragraph out loud without notes, you have this rung locked.

---

## Pitfalls

**1. Confusing latency with bandwidth.**
New developers often throw "faster internet" at lag problems, assuming higher download speed will fix it. Bandwidth and latency are independent. A 1 Gbps connection can still have 200 ms latency; a 10 Mbps connection can have 5 ms latency.
*Fix:* Always measure RTT separately. Run `ping <server-ip>` from a command line to see actual round-trip times. Check your bandwidth separately with a speed test, but understand that for most games, RTT is the number that matters most for feel.

**2. Assuming the server and client are synchronized in time.**
Two computers, even in the same building, do not share a clock. Their clocks drift apart by milliseconds or more. A naively designed game that stamps events with local system time will have client and server disagreeing about "when" things happened.
*Fix:* This is addressed in later rungs. For now, just be aware that timestamps from different machines cannot be compared directly. Games use clock synchronization protocols or timestamp-relative-to-connection-start to handle this.

**3. Assuming packet loss does not happen on "good" connections.**
Developers often test on a LAN or localhost where packet loss is essentially zero, then ship a game that assumes all packets arrive.
*Fix:* Use network simulation tools during development to artificially introduce packet loss and jitter. Most operating systems and game frameworks have ways to do this. The game should degrade gracefully when packets are lost, not crash or produce impossible state.

**4. Treating RTT as a constant.**
RTT varies. A connection that was 60 ms yesterday may be 120 ms today. A single gaming session can see RTT fluctuate by 50% or more.
*Fix:* Measure RTT continuously during a session. Design systems around a range of RTTs, not a fixed assumed value. Adaptive algorithms that respond to changing network conditions are more robust than those that assume stable latency.

**5. Ignoring the server tick rate when diagnosing lag.**
A player might complain that "lag is 80 ms" but if the server ticks at 20 Hz (every 50 ms), there is also up to 50 ms of waiting for the server to process their input even after the packet arrives. The perceived lag is latency + tick time, not just latency.
*Fix:* Account for tick rate as a separate contributor to the input-to-feedback loop. Higher tick rates shrink this component but cost more server CPU.

**6. Thinking the solution is "just make the server faster."**
The server processing an input in 1 ms instead of 5 ms saves 4 ms. Over an 80 ms RTT, that is a 5% improvement. Server compute speed matters at scale and extreme latency, but it is rarely the bottleneck for the feel of lag in a typical game.
*Fix:* Focus first on RTT reduction (server placement, protocol choice) and then on latency-hiding techniques (prediction, interpolation). Server compute optimization is a later concern.

---

## Terms Used

- **Latency** — the time it takes for a signal to travel from source to destination; measured in milliseconds (ms). Often used loosely to mean RTT.

- **Round-Trip Time (RTT)** — the time for a message to travel from sender to receiver and back again. The foundational metric of multiplayer networking. Also called ping.

- **Ping** — informal name for RTT, derived from the `ping` diagnostic utility that measures it. "My ping is 80 ms" means the RTT to that server is 80 ms.

- **Bandwidth** — the maximum data throughput of a network channel, measured in bits per second (bps) or bytes per second. Distinct from latency.

- **Jitter** — the variation in packet arrival time from packet to packet. High jitter produces stuttery, inconsistent motion.

- **Packet loss** — when one or more network packets fail to reach their destination. Expressed as a percentage of packets sent.

- **Game loop** — the repeating cycle at the heart of every game: read input, update world, render, repeat.

- **Frame** — one iteration of the game loop. At 60 fps, each frame takes ~16.6 ms.

- **Tick** — a discrete simulation step, often on a server. The tick rate (e.g., 64 ticks/s) sets the temporal resolution of the server's simulation.

- **Tick rate** — how many simulation ticks the server runs per second. Higher tick rates produce more responsive gameplay but cost more CPU. Common values: 20, 60, 64, 128 Hz.

- **Speed-of-light floor** — the irreducible minimum latency imposed by the physical distance between two machines and the finite speed of electromagnetic signals.

- **IP (Internet Protocol)** — the foundational network protocol that routes packets across the internet. It is a best-effort service: no delivery guarantees.

- **UDP (User Datagram Protocol)** — a thin protocol layered on IP that adds source/destination ports but no ordering or reliability. Often preferred by games for low latency. (Covered in L02.)

- **TCP (Transmission Control Protocol)** — a protocol layered on IP that adds ordering and guaranteed delivery through retransmission. Reliability comes at the cost of head-of-line blocking. (Covered in L02.)

- **Shared illusion** — the central challenge of multiplayer games: presenting every player with a consistent picture of a single world despite every player's machine having slightly different and slightly out-of-date information.

- **Jitter buffer / receive buffer** — a small delay intentionally introduced on the receiving end to smooth out jitter, trading a little latency for smooth playback.

- **One-way latency** — the time for a signal to travel in one direction only: sender to receiver. One-way latency is approximately RTT / 2, though network paths are not always symmetric.

---

## Going Deeper

Before moving to L02, do the following to solidify this rung:

**Practice with ping.** Open a terminal and run `ping 8.8.8.8` (Google's DNS server). Note the RTT values. Then ping a game server in a distant region — most competitive games publish server addresses. See how the numbers differ by region. Notice the "min/avg/max/mdev" breakdown — that mdev figure is a measure of jitter.

**Simulate bad conditions.** If you are on a computer, look up how to use your operating system's traffic shaping or packet loss simulation tools. On macOS, the `Network Link Conditioner` in Xcode's Additional Tools is easy to use. On Linux, `tc netem` is powerful. On Windows, tools like `clumsy` or `Network Emulator for Windows Toolkit (NEWT)` work. Set up 200 ms latency and 5% packet loss, then play a local multiplayer game or even just browse the web. Notice how different everything feels.

**Read about speed of light and fibre.** Cloudflare and Akamai both publish accessible articles about how signals travel through their networks. Understanding that light in glass travels at ~200,000 km/s rather than 300,000 km/s in vacuum — and what that means for transatlantic cables — will make the "irreducible physics" argument concrete and intuitive.

**Draw ten timelines.** Vary the assumed RTT: try 20 ms, 60 ms, 150 ms, 300 ms. Add jitter by making the arrows slightly wavy or offset. Notice how the picture changes. Practice until you can draw one from memory in under a minute.

**Think about a game you play.** When you experience what feels like lag, try to categorize it: is it high latency (everything is delayed uniformly), jitter (movement is smooth then suddenly jumps), or packet loss (things teleport or disappear briefly)? They feel different once you know what to look for.

---

Once you can draw the two-clock timeline, explain in plain English why simultaneous truth is impossible, and correctly distinguish latency from bandwidth and jitter from loss — you are ready for the next rung.

**Coming up in L02 — Packets and Transport:** We have established that the network introduces delay and unreliability. Now we need to understand what it is actually sending: packets. L02 digs into what a packet is, how IP routes them across the internet, and why the choice between UDP and TCP is one of the most consequential decisions a multiplayer game architect makes. The timelines you drew here will get a lot more interesting once you understand that packets can arrive out of order, duplicated, or not at all — and that the "fix" for unreliability has its own latency costs.
