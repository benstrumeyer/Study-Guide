Multiplayer Game Networking. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/high-level-lesson.md)
5. [The Latency Problem](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L01-the-latency-problem.md)
6. [Packets And Transport](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L02-packets-and-transport.md)
7. [Who Hosts The Game](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L03-who-hosts-the-game.md)
8. [The Authoritative Server](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L04-the-authoritative-server.md)
9. [What To Synchronize](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L05-what-to-synchronize.md)
10. [Predicting The Local Player](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L06-predicting-the-local-player.md)
11. [Smoothing The Other Players](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L07-smoothing-the-other-players.md)
12. [Fairness And Budgets](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L08-fairness-and-budgets.md)
13. [Lockstep Versus Rollback](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L09-lockstep-versus-rollback.md)
14. [Architecting The Whole System](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/lessons/L10-architecting-the-whole-system.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/multiplayer-game-networking/dictionary.md)


Part 1. Index.

Multiplayer & Game Networking, Sync, Lag, and Authority.
From single player to networked games: client server, prediction, reconciliation, and cheat resistance.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: Why Networked Games Are Hard
L02: How Bits Cross the Wire: UDP, TCP, and Reliability
L03: Topologies: Client Server, Peer to Peer, and the Host
L04: Never Trust the Client: Authority and Game State
L05: Input, State, and Snapshot Synchronization
L06: Client Side Prediction and Server Reconciliation
L07: Entity Interpolation and Extrapolation
L08: Lag Compensation, Bandwidth Budgets, and Interest Management
L09: Deterministic Lockstep and Rollback Netcode
L10: Matchmaking, Anti Cheat, and Choosing the Right Model


Part 2. Rubric.

Multiplayer & Game Networking, Sync, Lag, and Authority: Self Assessment Rubric.

Rate yourself by what you can do on demand, not what you've heard of, skimmed a blog post about, or could reconstruct with an hour of Googling. Be honest. Find the highest rung where every capability described feels solid and automatic, something you could whiteboard or implement tomorrow without looking anything up. That rung is your current frontier. The one above it is your next target.


Part 3. Concepts.

Multiplayer & Game Networking, Sync, Lag, and Authority.

The CONCEPTS Ladder.

This ladder maps the terrain from zero to mastery. Each rung names an idea cluster, pairs it with a proof artifact (the "handle") that forces you to demonstrate real understanding, and points to the matching lesson. The rungs are ordered by dependency: later techniques are built on top of earlier ones, and skipping ahead leaves gaps that will surface as confusion when things get subtle. Work each rung until you can produce its handle without prompting, then move on.

Rung 1 Beginner The Latency Problem.

Concept cluster: round trip time (RTT/ping), latency vs bandwidth, jitter, packet loss, the speed of light floor, game loop and tick, the network as an unreliable and delayed channel, the shared illusion of one world

Every multiplayer game is an attempt to convince multiple machines in different physical locations that they are all looking at the same world at the same moment. The fundamental obstacle is that information cannot travel faster than light, and in practice it travels far slower, through copper, fiber, wireless hops, routers, and operating system queues. Latency is the one way travel time; round trip time (RTT, or ping) is how long it takes for a message to go out and an acknowledgement to come back. Bandwidth is the volume of data the channel can carry, and the two are mostly independent: a satellite link can have enormous bandwidth and catastrophic latency simultaneously.

A game loop runs at a fixed tick rate, typically 20 to 128 ticks per second, and each tick advances the simulation by one step. When a player presses a key, that input must travel to whoever is simulating the world, change the state, and some representation of that new state must travel back before the player's screen can reflect reality. Even on the best consumer connections (20, 40 ms RTT), the world the player sees is already in the past. Jitter is variance in that delay, and packet loss means some messages never arrive at all. Every technique in the rungs ahead is ultimately an answer to the question: given that we cannot eliminate this delay, how do we hide it? See L1.

Handle: Draw a two clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.

Rung 2 Beginner Packets And Transport.

Concept cluster: packets and datagrams, sockets and ports, UDP vs TCP, head of line blocking, reliable vs unreliable delivery, ordering and acknowledgements, the reliability spectrum, packet size and fragmentation (MTU), why most action games build on UDP

The internet moves data in discrete chunks called packets. Each packet travels independently through the network; routers forward each one based on its destination address, and different packets in the same stream may take different paths and arrive out of order. A socket is the OS abstraction that lets a process send and receive packets; a port number multiplexes many sockets on one machine.

UDP and TCP are the two dominant transport protocols. TCP provides reliable, ordered delivery: it retransmits lost packets and holds back later arriving packets until an earlier one arrives, guaranteeing the stream looks perfect to the application. That guarantee is expensive, the "head of line blocking" problem means one lost packet can stall all subsequent data by tens or hundreds of milliseconds while the retransmit arrives. For most game traffic, a stale position update is worthless anyway, so waiting for a retransmit is strictly worse than receiving nothing. UDP provides none of TCP's guarantees, but its simplicity means no built in blocking: lost packets stay lost, and the application can decide what to do. Most action games build on UDP and implement their own thin reliability layer (sequence numbers, selective ACKs) only for the messages that truly require it, configuration, events, chat, while leaving movement and input unreliable. The maximum transmission unit (MTU) sets a ceiling on packet size (typically 1,400 bytes on the open internet before fragmentation) and shapes how much state can fit per send. See L2.

Handle: For chat, player movement, and a one time pickup event, pick a delivery mode (reliable ordered, reliable unordered, or unreliable) and justify each choice in two sentences.

Rung 3 Novice Who Hosts The Game.

Concept cluster: client server, peer to peer mesh, dedicated server vs listen server, star vs mesh topology, bandwidth scaling with player count, host latency advantage, NAT traversal and relays, cost and trust tradeoffs

Once you can send packets, you have to decide who sends them to whom. The two broad families are client server (one central node; everyone else connects to it) and peer to peer mesh (every node connects to every other node). In a star topology, all bandwidth flows through the center, which scales predictably: each new player adds one connection's worth of bandwidth to the server, not N connections. In a full mesh, every player sends to every other player, so bandwidth grows as O(N²), fine for 2, 4 players, unworkable for 64.

Within client server, a listen server means one of the players' machines also runs the simulation; that player has near zero latency to the game state (the "host advantage") and can cheat more easily. A dedicated server is a separate machine with no local player, eliminating both problems at the cost of operating expenses. P2P eliminates hosting cost but introduces NAT traversal complexity (most home routers block unsolicited incoming connections) and requires relays (TURN servers) as a fallback, shifting the bandwidth cost elsewhere. STUN and ICE are standard protocols for punching through NAT; when they fail, a relay forwards traffic, adding latency and cost. The right topology depends on player count, budget, latency requirements, and how much you trust your players. See L3.

Handle: Draw client server, listen server, and full mesh P2P side by side, then for a 4 player co op game and a 64 player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.

Rung 4 Novice The Authoritative Server.

Concept cluster: server authority, 'never trust the client', the trust boundary, the naive dumb client loop (send inputs, receive state), game state ownership and replication, authority as the root of anti cheat, the full round trip input lag of the naive model

With the topology settled, you face the question of correctness: when two machines disagree about game state, whose version is right? The answer in competitive and cooperative multiplayer is the authoritative server, a single simulation that is the definition of truth. Clients do not move their own characters; they send inputs (button presses, analog stick values, intended actions) to the server, the server advances the simulation, and the server sends back the resulting state. The client simply renders what the server says.

This model is the foundation of anti cheat: if the server never accepts state claims from clients, only inputs it has validated, then a client cannot teleport, shoot through walls, or award itself health by modifying memory. The server can check every input against the rules of the game before applying it. The cost is severe latency: in the naive implementation, you press a key, the input travels to the server (half RTT), the server simulates a tick, the new state travels back (half RTT), and only then does your screen update. On a 100 ms connection, every action feels 100 ms late. This is not a niche concern, 100 ms of input lag is perceptible and uncomfortable, and it is the precise problem that the next three rungs exist to hide without surrendering server authority. See L4.

Handle: Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round trip of input lag.

Rung 5 Intermediate What To Synchronize.

Concept cluster: input synchronization, state synchronization, snapshot synchronization, tick rate vs send rate, fixed simulation step, serialization, full vs delta snapshots, baselines and delta compression, eventual consistency of replicated state

Knowing you need to synchronize a game world is different from knowing what bytes to put on the wire. There are three broad strategies. Input synchronization sends only the player's raw inputs; the receiver re simulates the world locally from those inputs and must therefore run an identical copy of the game logic, this is the lockstep family (Rung 9). State synchronization sends the current values of relevant game state, positions, velocities, health, without asking the receiver to re simulate anything; this is the snapshot family. Delta snapshots (also called delta compression) send only the fields that changed since the last acknowledged snapshot, using a baseline that both ends agree on; this is the dominant approach in modern shooters because full snapshots are prohibitively large at 64 Hz.

Tick rate (how often the server simulates) and send rate (how often snapshots are transmitted) can differ, a server might simulate at 64 Hz but send at 20 Hz to save bandwidth. Serialization is the mechanical work of encoding structs into bytes efficiently; quantization (encoding a float as a fixed precision integer) and bit packing reduce message size significantly. The replicated state is eventually consistent: a client that receives every snapshot will converge on truth, but in between snapshots it is working with stale data. Understanding this gap, when does the client know something, and how far is it from truth?, is the lens through which prediction (Rung 6) and interpolation (Rung 7) make sense. See L5.

Handle: Take one moving entity and show its sync three ways, as raw inputs, as full state snapshots, and as delta snapshots against a baseline, and compare the bytes on wire and failure modes of each.

Rung 6 Intermediate Predicting The Local Player.

Concept cluster: client side prediction, server reconciliation, input sequence numbers, pending input buffer, replay and re simulation, misprediction and correction, rubber banding, prediction error smoothing, authoritative correction

The naive authoritative loop makes the player feel their inputs one full RTT later. Client side prediction eliminates most of that lag for the local player: the client applies its own inputs immediately, advancing its local simulation without waiting for the server, and simultaneously sends those inputs to the server. Each input is stamped with a sequence number. When the server's authoritative state arrives (tagged with the last input sequence number it has processed), the client checks whether its local state at that sequence number matches the server's. If they match, it discards the old predicted states. If they diverge, due to a collision with another player, a physics edge case, or a server side game event, the client snaps to the server's authoritative position and replays all inputs that have not yet been acknowledged, re simulating from the correction forward to produce a new present moment state.

When the correction is large and abrupt, the player sees "rubber banding", the character visibly snaps backward and then lurches forward. Good implementations smooth small corrections over a few frames rather than snapping, making them nearly imperceptible. Client side prediction with server reconciliation is the single highest leverage latency hiding technique for the local player; games like Quake (1996) demonstrated it could make a shooter feel responsive even on dial up. What it does not do is make remote players move smoothly, their states arrive in discrete server rate packets, which the next rung addresses. See L6.

Handle: Trace a single mispredicted move end to end: stamp inputs with sequence numbers, apply locally at once, and when the authoritative state arrives, snap to it and replay the still pending inputs, then show where rubber banding appears.

Rung 7 Advanced Smoothing The Other Players.

Concept cluster: entity interpolation, interpolation delay and snapshot buffer, rendering remote entities in the past, extrapolation and dead reckoning, overshoot and convergence/blending, render time vs simulation time, the two timelines (predicted self in the present, interpolated others in the past)

The local player moves smoothly thanks to prediction, but remote players arrive as discrete state updates at the server's send rate, 20 snapshots per second produces a noticeably jerky presentation if rendered directly. Entity interpolation solves this by maintaining a small buffer of recent snapshots for each remote entity and always rendering them at a render time that lags behind the latest received snapshot by a fixed interpolation delay (typically one to three snapshot intervals, e.g., 50, 150 ms). The client smoothly lerps between the two surrounding snapshots for each rendered frame, producing fluid motion as long as snapshots arrive faster than they are consumed.

When snapshots stop arriving (packet loss), the client must extrapolate, projecting forward from the last known state using velocity or a motion model. This is sometimes called dead reckoning. Extrapolation works briefly but diverges quickly for characters with complex motion, so most implementations blend the extrapolated position back to the received truth when the next snapshot arrives. The deep architectural insight of this rung is that a client renders two different moments of time simultaneously: the local player exists at (approximately) the present, thanks to prediction, while remote players are rendered 50, 150 ms in the past. This is not a bug, it is a deliberate tradeoff to achieve smoothness, but it means that what the local player shoots at is not where those players actually are on the server right now. That discrepancy is a fairness problem, and it is exactly what the next rung resolves. See L7.

Handle: Diagram a client buffering snapshots and rendering remote players a fixed delay in the past, then show on the same timeline why the local predicted self and the interpolated others occupy different moments in time.

Rung 8 Advanced Fairness And Budgets.

Concept cluster: lag compensation, server side rewind and hit registration, favor the shooter, the 'shot behind cover' tradeoff, bandwidth budget, area of interest / relevancy / interest management, priority and send frequency, quantization and bit packing

Because remote players are rendered in the past, a hitscan shot that looks like a clean hit on the shooter's screen is aimed at where the target was, not where the server currently places them. Without compensation, all shots from high latency clients would miss even when aimed correctly. Lag compensation solves this by having the server rewind the game state to the moment the shot was fired (derived from the shooter's clock and latency) and evaluating the hit against the rewound positions. This "favor the shooter" approach produces the most satisfying local experience but creates an unintuitive failure mode: a target who has already moved behind cover on the server can still be hit because at the shooter's render time they were exposed. There is no perfect answer, the tradeoff is between shooter fairness and victim fairness, and most competitive shooters accept the shooter favoring model because the alternative (shots feeling random to the attacker) is worse for engagement.

Bandwidth budget is the other axis of Rung 8. Large sessions with many entities can overwhelm a player's connection if every entity sends at full rate. Area of interest (also called relevancy or interest management) filters each player's update stream to include only nearby or relevant entities, with entities farther away receiving lower send frequency or coarser quantization. A rough bandwidth budget might reserve 5, 8 KB/s per player for game state, leaving headroom for voice, reliability overhead, and anti cheat traffic. Bit packing and quantization, encoding positions as 16 bit integers over a known range, encoding angles in a byte, typically halve or better the raw byte count of a full precision snapshot. See L8.

Handle: Describe server side rewind for a hitscan shot (reconstruct what the shooter saw at their render time), name the unfair side effect, then build a rough per player bandwidth budget that uses interest management and quantization to fit a target.

Rung 9 Expert Lockstep Versus Rollback.

Concept cluster: deterministic lockstep, determinism discipline (synced RNG, float/fixed point pitfalls), input delay, command/turn synchronization for RTS, rollback netcode (GGPO style), state save/restore and re simulation cost, genre fit, relationship to prediction and reconciliation

The authoritative server model assumes a central node simulates the world and distributes results. An entirely different family of techniques assumes all peers can each simulate the world identically, no central authority needed, if and only if they start from the same state and receive the same inputs in the same order. This is deterministic lockstep. Each game turn, every peer waits to collect inputs from all other peers before simulating; the result is guaranteed to match on every machine. The cost is input delay: you cannot advance until you have everyone's inputs, so a peer with 100 ms RTT introduces 50, 100 ms of mandatory delay for all players. RTS games (StarCraft, Age of Empires) traditionally used lockstep because simulating thousands of units on a server was expensive and determinism was feasible.

Achieving true determinism is harder than it sounds. Floating point arithmetic is non deterministic across different CPU architectures and compilers unless you use fixed point math or carefully controlled IEEE modes. Random number generators must be seeded identically and advanced in the same order. Any non determinism silently desyncs all peers with no automatic recovery. Rollback netcode (popularized by the GGPO library and now standard in fighting games) solves the input delay problem within the lockstep family: each peer predicts remote inputs (typically by repeating the last known input), simulates forward immediately (no input delay), and if the prediction was wrong, rolls back to the last confirmed state and re simulates up to the present. This requires the ability to snapshot and restore full game state in microseconds, feasible for the small state spaces of fighting games, very expensive for large worlds. Fighting games prefer rollback because even 2, 3 frames of input delay destroys the feel of a 60 Hz action game. RTS games with thousands of units often stay on lockstep with added catch up logic. See L9.

Handle: Run the same two player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re simulate on mismatch), and recommend which fits a 200 unit RTS versus a fighting game, with reasons.

Rung 10 Master Architecting The Whole System.

Concept cluster: architecture selection by genre, latency and bandwidth budgets at scale, matchmaking (skill rating, latency based pooling, parties, backfill), dedicated server fleets and scaling cost, anti cheat defense in depth (server authority, input validation, statistical detection, client integrity, encryption), end to end tradeoff judgment

The previous nine rungs are individual instruments. Rung 10 is conducting the orchestra. A staff level multiplayer architect starts not from a technique but from a genre contract: what latency is tolerable, how many players, what does cheating cost the business, and what does infrastructure cost per concurrent session? A turn based strategy game with 4 players can tolerate 500 ms of latency and costs nearly nothing to host; a 100 player battle royale with anti cheat requirements demands dedicated servers, sub 100 ms RTT matchmaking pools, and a full anti cheat stack.

Matchmaking is where players enter the system: skill rating (Elo, TrueSkill, or proprietary variants) ensures competitive fairness; latency based pooling ensures peers are physically close enough for the chosen netcode to work; party handling keeps friend groups together while maintaining match quality; backfill replaces dropped players mid session. Dedicated server fleets must scale with demand, cloud providers (AWS GameLift, Azure PlayFab, Google Cloud) offer auto scaling server allocation, but cost modeling matters: each concurrent session costs real money, and session length, fill rate, and server density all feed the unit economics. Anti cheat is defense in depth, not a single solution: server authority (Rung 4) eliminates state injection cheats; input validation (bounds checking speed, fire rate, impossible actions) catches automation; statistical detection flags outlier accuracy, movement, or economy patterns over many sessions; client integrity checks (kernel mode anti cheat, code signing, memory scanning) raise the cost of modification; encryption prevents trivial packet injection. No single layer is sufficient; the realistic goal is raising the cost of cheating above the reward. At the top of the ladder, the deliverable is not a technique but a judgment: given this game's genre, audience, and budget, here is the stack, here are the tradeoffs I accepted, and here is the operational plan to run it. See L10.

Handle: Given a game concept, produce a one page architecture decision: topology, authority model, what to sync, prediction/interpolation choices, lockstep vs rollback call, a matchmaking sketch, and a defense in depth anti cheat plan, each justified against the genre's latency budget, player count, and cost.


Part 4. High Level Lesson.

Multiplayer & Game Networking, Sync, Lag, and Authority.

Every multiplayer game is an attempt to convince players in different physical locations that they share one world at one moment, and physics guarantees they cannot. This lesson teaches the complete arc from "why is there lag at all" to "how do I architect a whole networked game." By the end, you will be able to explain the physical floor on latency, choose a network topology, implement an authoritative server, decide what to synchronize, hide latency for the local player and for everyone else, make hit detection feel fair, choose between lockstep and rollback, and produce a full architecture decision, topology, authority, sync strategy, matchmaking, anti cheat, for any game concept, justified against genre, player count, and budget.

The ten levels build strictly on each other: transport (how bits move) enables topology (who talks to whom), which enables authority (who decides truth), which enables sync strategy (what gets sent), which enables prediction (hiding lag for yourself) and interpolation (hiding lag for others), which together expose a fairness problem that lag compensation and bandwidth budgeting solve, which sits alongside an entirely different family, lockstep and rollback, for when there's no central authority, and it all culminates in system level architecture judgment.

How to use this lesson: Read it top to bottom once for the throughline, then use it as a sparring partner, ask to be quizzed on any level's "Prove it" artifact, or ask "why" on any claim. Everything here is self contained; no other file is needed.

The 10 Level Map.

Level 1 Beginner: The Latency Problem.

Concept cluster: round trip time (RTT/ping), latency vs bandwidth, jitter, packet loss, the speed of light floor, game loop and tick, the network as unreliable and delayed, the shared illusion.

Teaching

Every game runs a game loop: read input, update the world, render, repeat. One pass is a frame. Multiplayer games add a tick, a discrete, fixed rate simulation step, often run on a server independent of rendering (common tick rates: 20, 60/64, 128 Hz). The tick rate sets a floor on how often authoritative state can possibly change: a 20 Hz server cannot give you new ground truth more than every 50 ms, no matter how fast your local frame rate is.

Latency is one way travel time; round trip time (RTT), colloquially "ping," is out and back. These are governed by the speed of light floor: electrical signals in fiber travel at roughly two thirds the speed of light in vacuum ( 200,000 km/s), so a coast to coast US signal takes 20 ms one way at minimum, and real world routing overhead pushes practical RTTs to 60, 80 ms even under ideal conditions. No software optimization beats this, it's physics, not code quality. Rough feel bands: under 30 ms is excellent, 30, 80 ms is good, 80, 150 ms acceptable for most genres (fighting games start to suffer), 150, 300 ms is noticeable lag, over 300 ms is unpleasant for most real time genres.

Latency and bandwidth are independent axes. Latency is delay (how long one byte takes); bandwidth is throughput (how many bytes per second the pipe carries). A satellite link can have enormous bandwidth and terrible latency simultaneously, you cannot buy back milliseconds with more megabits. Most game sessions use only 10, 100 kbps; the scarce resource is time, not throughput.

Jitter is variance in packet arrival timing, a router or wireless link queues packets unevenly, so consecutive packets sent 50 ms apart might arrive 45 ms, then 80 ms, then 55 ms apart. Rendered naively, jitter looks like stuttery, uneven motion. Packet loss is packets that never arrive at all, normal residential loss is 0.1, 1%, with spikes to 5, 10% on bad connections. Games must design for nonzero loss as a baseline assumption, not an edge case.

Putting it together: the shared illusion is the entire point of multiplayer engineering. Every player's machine is working from information that is at least one RTT stale, and any input they send won't affect anyone else's world for at least that long. Two players are never truly looking at "the same instant", every technique in the levels that follow exists to hide this gap without eliminating it, because it cannot be eliminated.

Prove it: Draw a two clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.

Level 2 Beginner: Packets and Transport.

Concept cluster: packets/datagrams, sockets and ports, UDP vs TCP, head of line blocking, reliable vs unreliable delivery, ordering and acknowledgements, the reliability spectrum, MTU/fragmentation, why action games build on UDP.

Teaching

Data crosses the network as packets, self contained envelopes with a header (addressing/metadata) and payload (your data). A datagram is a self contained, independently routed packet; UDP sends these with no relationship enforced between them. A socket is the OS object your program uses to send/receive; a port (0, 65535) multiplexes many sockets/programs on one machine via the IP+port four tuple.

UDP is minimal: 8 byte header, no handshake, no guarantees of delivery, order, or deduplication, fire and forget. TCP guarantees ordered, reliable delivery via acknowledgements and retransmission, at the cost of a three way handshake before any data flows, and Nagle's algorithm batching small writes (games disable this with TCP NODELAY). TCP's fatal flaw for games is head of line blocking: a lost packet stalls delivery of everything behind it until the lost one is retransmitted, for a 60 Hz position stream, this manifests as visible freezes, and worse, by the time the retransmit arrives the "recovered" old data is already stale and worthless. Since position updates are superseded within milliseconds anyway, waiting for a perfect retransmit of old data is strictly worse than just accepting the loss and moving on. This is the reason action games build custom reliability on UDP instead of using TCP wholesale.

Reliability is a spectrum, not a binary: unreliable unordered (fire and forget, best for state that's replaced every tick, like positions), unreliable sequenced (discard anything older than the last accepted packet, always show latest, never stale), reliable unordered (must arrive, order doesn't matter, e.g., independent pickup events), and reliable ordered (must arrive, in order, chat). Building your own reliability on UDP is mechanically simple: attach a sequence number to each packet, have the receiver send back acknowledgements (or a compact bitmask ACK covering the last 32 packets), and retransmit anything un acked after a timeout, applied selectively, per channel, only where it's worth the cost.

MTU (Maximum Transmission Unit) caps packet size, Ethernet's is 1500 bytes, and after IP/UDP headers you have roughly 1472 usable bytes, with games conventionally targeting under 1200 to leave headroom for VPNs/tunnels. Exceeding the MTU causes fragmentation: if any one fragment is lost, the entire datagram is lost, and some routers/firewalls drop fragments outright. Keep packets small; split large state across multiple packets with priority ordering instead.

Real games rarely hand roll all of this, libraries like ENet, Valve's GameNetworkingSockets, KCP, WebRTC data channels, or QUIC (which solves head of line blocking at the stream level) provide UDP based transport with configurable reliability channels, and every major engine (Unity, Unreal, Godot) follows the same pattern: UDP at the bottom, app layer reliability and channels on top.

Prove it: For chat, player movement, and a one time pickup event, pick a delivery mode (reliable ordered, reliable unordered, or unreliable) and justify each choice in two sentences.

Level 3 Novice: Who Hosts the Game.

Concept cluster: client server, peer to peer mesh, dedicated server vs listen server, star vs mesh topology, bandwidth scaling with player count, host latency advantage, NAT traversal and relays, cost/trust tradeoffs.

Teaching

Once packets can move, someone has to own the truth. Three topologies dominate.

A dedicated server runs on hardware no player controls, in a star topology: every client talks only to the server, never to each other. Bandwidth scales linearly with player count, the server's outbound cost is (per client bytes) no N, and adding a 64th player costs one more stream, not connections to 63 others. Trust is high (the server validates everything), cost is ongoing (you pay for the machine), and every player pays the same latency cost relative to server location, no one gets an unfair edge from where they sit.

A listen server is architecturally the same star shape, but one player's machine is the server. That player's inputs never cross the network, they're applied at local speed, giving them a real, structural host advantage (a fighting game trade the host wins by default, an FPS duel they win more often). It costs nothing to run (the host donates CPU/bandwidth) but the session usually dies if the host disconnects (host migration exists but is complex and rarely seamless), and trust is lower, the host's machine could be tampered with.

Peer to peer full mesh connects every player directly to every other player. Bandwidth scales quadratically: N no (N−1)/2 connections total, so 4 players is 6 connections (fine), 64 players is 2,016 (physically impractical on consumer connections). P2P has no hosting cost and can have excellent latency between geographically close peers, but there's no central authority to resolve disputes, you either designate one peer as authority (collapsing back to listen server), use deterministic lockstep (everyone runs an identical simulation from shared inputs, Level 9), or use rollback netcode. Trust is lowest here; there's no referee.

P2P also drags in NAT (Network Address Translation): home routers hide devices behind one public IP and, by default, block unsolicited inbound packets, fine for outbound connections, hostile to peer initiated connections. STUN lets a peer discover its own public facing address so two peers can attempt simultaneous "hole punching"; when that fails (common with symmetric NAT on corporate/cellular networks), a TURN relay server forwards all traffic as a fallback, at the cost of an added hop and bandwidth bill. ICE is the framework combining direct attempt, STUN, and TURN into one negotiation. The key lesson: "P2P" does not mean "zero infrastructure", you still need STUN/TURN servers, just much lighter ones than a simulation host.

Decision framework: cooperative small groups of trusted friends becomes listen server is fine (accept the host advantage). Competitive or large scale becomes dedicated server, full stop, because trust and bandwidth scaling both demand it. Small player counts with tight latency requirements and a deterministic simulation (fighting games, some RTS) becomes P2P with lockstep or rollback.

Prove it: Draw client server, listen server, and full mesh P2P side by side, then for a 4 player co op game and a 64 player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.

Level 4 Novice: The Authoritative Server.

Concept cluster: server authority, "never trust the client," the trust boundary, the naive dumb client loop, game state ownership and replication, authority as the root of anti cheat, full round trip input lag of the naive model.

Teaching

With topology settled, the next question is correctness: when clients disagree, who's right? The answer, for anything competitive or cooperative with stakes, is the authoritative server, a single simulation that is the definition of truth. This draws a trust boundary: everything the client sends is untrusted input; everything the server decides is canon. Clients send inputs (button presses, intents), never state claims ("I'm at position X"), and the server, which owns and simulates the world, decides what happens and replicates the result back.

This is the structural root of anti cheat. If the server never accepts a client's claim about its own position, health, or ammo, only validated inputs, then there's no channel through which a modified client can inject a false outcome. Infinite ammo, teleporting, self healing: all of these require the server to believe something the client said about itself, and an authoritative server simply never asks. It computes independently. (This doesn't stop every cheat, speed hacks that abuse legitimate looking inputs, statistical exploits, and social engineering survive, but it eliminates the whole "modify local memory to win" category.)

The naive authoritative loop is deceptively simple: client polls input becomes sends it to server becomes server validates and simulates one tick becomes server sends resulting state back becomes client renders it. This is correct, and it is also slow: total delay from keypress to visible response is 2L + P ≈ one full RTT (L = one way latency, P = negligible server processing time). At 100 ms RTT, every action feels 100 ms late, like moving through wet concrete. This isn't a bug to be optimized away with faster code; it's the honest cost of correctness in the simplest possible design, and it's precisely the problem Levels 6, 8 exist to hide.

Ownership (which machine's simulation is authoritative for an object) and replication (copying that authoritative state out to observers) are the two halves of this model. In the pure naive version, the server owns everything, every character, every projectile, every pickup, and clients hold only read only, always somewhat stale copies.

Prove it: Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round trip of input lag.

Level 5 Intermediate: What to Synchronize.

Concept cluster: input synchronization, state synchronization, snapshot synchronization, tick rate vs send rate, fixed simulation step, serialization, full vs delta snapshots, baselines and delta compression, eventual consistency.

Teaching

Knowing you must synchronize the world is different from knowing what bytes to actually put on the wire. There are three classic strategies.

Input synchronization sends only raw player commands; the receiver re simulates locally from those inputs, which requires every peer's simulation to be deterministic, same inputs always produce the same outcome, bit for bit. This is the lockstep family (Level 9) and it's extremely cheap on the wire (a tick's worth of movement + button state can be under 10 bytes), but it's fragile: any divergence in physics or floating point behavior between machines silently breaks the guarantee with no automatic recovery.

State (snapshot) synchronization instead sends the actual current values, positions, velocities, health, with no re simulation required on the receiving end. Full snapshots send every field regardless of whether it changed; simple and catastrophe tolerant (drop ten packets, the eleventh fully repairs you) but bandwidth heavy, 64 entities at 38 bytes each, 20 times a second, is 49 KB/s downstream before overhead. Delta snapshots send only fields that changed since an agreed baseline the client has acknowledged, often cutting bytes by half or more, since most game state doesn't change tick to tick (a standing still player needs almost nothing sent). The mechanism: server computes a field presence bitmask against the baseline, sends only the changed values. This is what Source engine and Unreal's replication system do under the hood.

Delta compression's critical failure mode is baseline mismatch: if the client never actually received the baseline the server is diffing against, applying the delta produces garbage, the entity appears in the wrong place with wrong stats. The two standard defenses are (1) only using baselines the client has explicitly acknowledged, and (2) periodic full snapshot resets as a safety valve when acknowledgment lapses.

Tick rate (how often the server simulates, e.g. 64 Hz) and send rate (how often it transmits to a given client, e.g. 20 Hz) are deliberately decoupled, simulating fine grained but sending coarser saves bandwidth, with clients interpolating the gaps (Level 7). Serialization is the mechanical encoding of structs to bytes; quantization (encoding a float as a fixed precision integer over a known range) is the single biggest lever for shrinking messages further.

The unifying concept is eventual consistency: replicated state on a client may be momentarily stale or wrong, but given enough time without further changes, it converges to the server's truth. This is fine for background/remote entities (50, 100 ms of staleness is invisible) but not for the local player's own feel of control, which is exactly why prediction exists.

Prove it: Take one moving entity and show its sync three ways, as raw inputs, as full state snapshots, and as delta snapshots against a baseline, and compare the bytes on wire and failure modes of each.

Level 6 Intermediate: Predicting the Local Player.

Concept cluster: client side prediction, server reconciliation, input sequence numbers, pending input buffer, replay/re simulation, misprediction and correction, rubber banding, prediction error smoothing, authoritative correction.

Teaching

The naive loop makes the local player feel every action one full RTT late, unacceptable for anything fast twitch. Client side prediction fixes this for the local player specifically: apply your own input to your own local simulation the instant you generate it, rendering the result immediately, while simultaneously sending that same input to the server for eventual validation.

The mechanism has two halves. Each input is stamped with a monotonically increasing sequence number and stored, along with the state it produced, in a pending input buffer, everything sent but not yet acknowledged. When the server's authoritative state arrives tagged with seq ack (the highest input sequence it has processed), the client runs server reconciliation: discard all buffered entries at or below seq ack (the server has spoken for those), snap the simulation to the server's authoritative values, then replay, re run the physics step for every remaining pending input, in order, using the exact same dt each was originally recorded with. The result of that replay is the corrected "now."

If nothing diverged, replay reproduces exactly what was already on screen and the correction is invisible. A misprediction happens when replay produces something different, typically because the client was missing information the server had (a collision, another player's action, a server side event like damage or knockback), or because physics diverged due to non determinism. The visible symptom of an unsmoothed, large misprediction is rubber banding: the character appears to snap or lurch backward as a jarring correction is applied. The fix is prediction error smoothing, instead of snapping instantly, blend the visual position toward the corrected simulation position over roughly 100, 300 ms (keeping the underlying simulation/hitbox state authoritative and instant, so aiming and collision never lag behind what's really happening). A common production pattern uses a threshold: small errors get smoothed, large errors snap immediately (because a big real event, like getting hit, should be felt, not hidden).

Not everything should be predicted. Predict the local player's own movement, ability cooldowns, and simple self fired projectiles. Do not predict contested shared resources (two players racing for a pickup), physics objects that interact with others, or complex server side ability logic, divergence there is near guaranteed and the correction will look like a bug (resources vanishing, items un picking up).

Prove it: Trace a single mispredicted move end to end: stamp inputs with sequence numbers, apply locally at once, and when the authoritative state arrives, snap to it and replay the still pending inputs, then show where rubber banding appears.

Level 7 Advanced: Smoothing the Other Players.

Concept cluster: entity interpolation, interpolation delay and snapshot buffer, rendering remote entities in the past, extrapolation/dead reckoning, overshoot and convergence blending, render time vs simulation time, the two timelines.

Teaching

Prediction solves the local player's feel, but it cannot apply to remote players, you don't have their inputs, only their discrete, server rate state updates (e.g. 20/second), which if rendered directly look jerky and jittery, especially under real world jitter in arrival timing.

The fix is entity interpolation: buffer a short window of recent, timestamped snapshots per remote entity, and always render that entity at a render time that deliberately lags the latest received data by a fixed interpolation delay, typically one to three snapshot intervals (50, 150 ms). At each frame, find the two snapshots that bracket the render time and lerp between them. As long as the buffer is deep enough relative to jitter, two bracketing snapshots are (almost) always available, and the motion is smooth regardless of how irregular the underlying packet arrivals were. For rotation, linear interpolation of raw angles produces artifacts (wrong direction turns, wraparound bugs), the correct tool is slerp (spherical linear interpolation) on quaternions, which maintains constant angular velocity along the shortest arc.

Choosing the delay is a tradeoff: deeper buffers absorb more jitter and look smoother but push remote players further into the past; shallower buffers feel more current but stutter more under jitter. A practical heuristic sets the delay to roughly two to three tick intervals above the measured jitter standard deviation.

When the buffer runs dry, a burst of loss, no snapshot ahead of render time, the client must either freeze (safe, looks like a brief stutter, and is accurate to what actually happened) or extrapolate: project the entity forward using its last known velocity (dead reckoning). Extrapolation works for a snapshot or two of straight line motion but overshoots badly the moment the entity turns, stops, or jumps; most implementations cap extrapolation at one or two missed snapshots and freeze beyond that. When a real snapshot finally arrives after extrapolation, snapping instantly to it creates a visible teleport, so implementations use convergence blending: smoothly steer from the (wrong) extrapolated position to the (correct) true position over 100, 200 ms, rather than snapping.

The deep architectural insight of this level: a client is simultaneously rendering two timelines. The local, predicted player exists at approximately the present (simulation time). Every remote entity is rendered at render time = now − interpolation delay, i.e., 50, 150 ms in the past. This is not a bug, it's the deliberate, correct tradeoff for smoothness, but it means what you're aiming at on your screen is not where that player actually is on the server right now. That gap is a fairness problem, and it's exactly what the next level resolves.

Prove it: Diagram a client buffering snapshots and rendering remote players a fixed delay in the past, then show on the same timeline why the local predicted self and the interpolated others occupy different moments in time.

Level 8 Advanced: Fairness and Budgets.

Concept cluster: lag compensation, server side rewind and hit registration, favor the shooter, the "shot behind cover" tradeoff, bandwidth budget, area of interest/relevancy/interest management, priority and send frequency, quantization and bit packing.

Teaching

Because remote players are rendered in the past (Level 7), a hitscan shot that looks perfectly aimed on the shooter's screen is aimed at where the target was, not where the server currently places them. Left uncorrected, high latency players would miss constantly despite perfect aim.

Lag compensation fixes this via server side rewind: the server keeps a rolling history buffer, timestamped past positions/hitboxes for every entity, typically 200 ms to 1 second deep. When a shot arrives, the server computes a render timestamp (roughly server time minus the shooter's one way latency and interpolation delay, often reported directly by the client and sanity clamped against a rewind cap), rewinds relevant entities to that moment, runs the hit test against the rewound positions, applies the result, then restores current state. This is the favor the shooter philosophy: judge the shot by what the shooter actually saw.

The tradeoff has a name and a real cost: "shot behind cover." A victim who has genuinely, visibly reached cover on their own screen can still die, because from the shooter's lagged perspective they were still exposed. This isn't a bug to be fixed, it's a deliberate, industry standard choice, because the alternative (shots that look perfectly aimed but mysteriously miss) feels worse to players and damages engagement more than an occasional unfair death. Mitigations include capping how far the server will rewind (bounding the abuse window and the unfairness window together) and, more rarely, extrapolating victim positions slightly more generously or treating melee differently from ranged hitscan.

Zooming out from the individual shot: a server cannot send full state for every entity to every client at full rate, the bandwidth is prohibitive and most of it is irrelevant (a player fighting on one side of a 100 player map doesn't need 60 Hz updates on someone kilometers away). Area of interest (AoI), also called relevancy filtering or interest management, restricts each client's update stream to entities that are actually relevant, by distance radius, by precomputed visibility volumes (PVS), by zone/sector subscription, or by importance overrides (flag carriers, bosses) layered on top of pure proximity. AoI is simultaneously a bandwidth optimization and an anti cheat measure, if a client's process never receives data about what's around a corner, no wallhack can reveal it, because the information was never sent.

Among relevant entities, priority scheduling and send frequency scaling further ration bandwidth: nearby, fast moving, or combat engaged entities get higher priority and update rate; distant or static entities get deprioritized to a lower tick, e.g. 60 Hz close / 20 Hz mid / 5 Hz far.

Finally, quantization (encoding a float as a fixed precision integer over a known range, e.g., 16 bit position instead of 32 bit float) and bit packing (not rounding to byte boundaries, 7 bits for 0, 100 health, 12 bits for a rotation) typically halve or better the raw byte count of an update. A neat trick worth knowing: a unit quaternion has 4 components but only 3 degrees of freedom, so smallest 3 compression drops the largest component (recoverable from the identity that the magnitudes sum to 1) and encodes the rest plus a 2 bit tag, roughly a 75% size reduction versus a raw float quaternion. Putting all of this together, a bandwidth budget works backward from a target (e.g., 120 KB/s per client) through tick rate to bytes per tick, then allocates that budget across categories (visible player states, world events, your own state, projectiles, protocol overhead) with headroom reserved for bursts.

Prove it: Describe server side rewind for a hitscan shot (reconstruct what the shooter saw at their render time), name the unfair side effect, then build a rough per player bandwidth budget that uses interest management and quantization to fit a target.

Level 9 Expert: Lockstep versus Rollback.

Concept cluster: deterministic lockstep, determinism discipline (synced RNG, float/fixed point pitfalls), input delay, command/turn synchronization for RTS, rollback netcode (GGPO style), state save/restore and re simulation cost, genre fit, relationship to prediction and reconciliation.

Teaching

Everything through Level 8 assumed a central authoritative server. A completely different family assumes no central authority: every peer runs an identical simulation and stays in sync purely because it starts from the same state and processes the same inputs in the same order. This is deterministic lockstep, and it requires earning determinism first, through strict discipline: a shared, deterministically seeded RNG advanced identically on every machine (not a language's default global RNG); fixed point arithmetic instead of floats wherever cross platform bit exactness matters, because IEEE 754 floating point operation ordering is not guaranteed identical across CPUs/compilers/optimization flags (fused multiply add being a classic silent divergence source); deterministic iteration order (sorted containers, never relying on hash map ordering); and either single threaded simulation or a job system with a fixed, deterministic merge order. Any lapse causes a desync, silent, unrecoverable divergence between machines, which production systems catch via periodic checksum validation across peers.

Under lockstep, the simulation advances in turns; no peer advances turn N until it has every other peer's input for turn N. This guarantees byte identical state everywhere and needs only tiny input messages on the wire (not full state), but the literal wait means the whole session moves at the pace of its slowest connection. The standard mitigation is input delay: deliberately execute input K turns after it was captured (not immediately), giving the network exactly enough slack to deliver everyone's inputs before they're needed, so nobody actually stalls, everyone just plays K turns "behind," a constant, predictable lag rather than a variable stutter. RTS games historically batch inputs into larger command turns (fewer, larger syncs) to further reduce network chatter; 4, 8 frames (roughly 130, 260 ms) of input delay is broadly tolerable for click to move RTS play, but would be a dealbreaker for a fighting game's frame perfect timing.

Rollback netcode (popularized by the GGPO library, standard in modern fighting games) solves lockstep's stall problem within the same deterministic simulation family: each peer predicts what remote players are doing (typically "repeat their last known input"), simulates forward immediately with no stall, and if a real input later arrives and contradicts the prediction, rolls back to the last confirmed state, then re simulates forward through to the present with the corrected input, all ideally within a single rendered frame, invisible if brief. This requires the ability to save and restore complete simulation state in microseconds, which is cheap for a fighting game (two characters, a few KB of state) and expensive for hundreds of interacting RTS units with pathfinding (tens of KB per snapshot, and re simulating several frames of that cost can blow a frame budget outright). This is precisely why fighting games overwhelmingly choose rollback (tiny state, high prediction accuracy since players hold inputs for many frames, and the genre cannot tolerate any added input delay) while large unit count RTS games overwhelmingly stay on lockstep with input delay (state too large and expensive to snapshot/re simulate cheaply, and the genre already tolerates a small constant delay on unit orders).

Rollback is conceptually the same idea as client side prediction and reconciliation (Level 6), predict, then correct on mismatch, just applied symmetrically to every peer's inputs rather than only your own, with no central server arbitrating.

Prove it: Run the same two player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re simulate on mismatch), and recommend which fits a 200 unit RTS versus a fighting game, with reasons.

Level 10 Master: Architecting the Whole System.

Concept cluster: architecture selection by genre, latency and bandwidth budgets at scale, matchmaking (skill rating, latency based pooling, parties, backfill), dedicated server fleets and scaling cost, anti cheat defense in depth, end to end tradeoff judgment.

Teaching

The previous nine levels are individual instruments; this one is conducting the orchestra. A staff level architect starts from a genre contract: what latency is tolerable, how many concurrent players, what does cheating cost the business, and what does infrastructure cost per session? Every dimension interacts with every other: topology, authority model, what to sync, prediction/interpolation policy, and the lockstep vs rollback call are not independent choices, player count and latency budget largely determine topology, which largely determines the rest.

As a compressed decision tree: 2, 16 players with a deterministic, cheaply snapshottable simulation and tight latency needs becomes P2P with rollback (plus a relay for NAT/anti cheat). Competitive or economy sensitive games at any scale from 2 to hundreds of players becomes dedicated server, non negotiable, because trust and linear bandwidth scaling both demand it. Thousands of concurrent players becomes sharded dedicated clusters. Authority itself isn't binary, server owns anything that affects other players or the economy (movement with lag compensation, hit detection, damage, currency); clients can own anything purely local and inconsequential (camera angle, cosmetic emotes, UI).

Matchmaking is where players enter the system, and it's fundamentally a queueing problem balancing match quality against wait time. Skill rating systems, Elo for simple 1v1, or Bayesian systems like TrueSkill that model each player as a mean/uncertainty distribution for team games, assign a comparability score; ticket aging widens the acceptable skill/latency range the longer someone waits, trading quality for speed as patience runs out. Latency based pooling groups players by measured RTT to a region/server so no one gets a structural disadvantage the topology can't fix. Parties (premade groups) are scored as a unit, usually with a coordination bonus applied to the group's effective rating. Backfill replaces disconnected players in an in progress match, aged aggressively since the match is already underway and every second of imbalance matters.

Server fleets carry real, ongoing cost: CPU hours per concurrent match, bandwidth per client, and the practical ceiling on matches per core is well below the theoretical one once OS overhead, I/O, and GC pauses are accounted for. Fleet orchestration platforms (Agones, GameLift, Multiplay) handle allocation, health monitoring, teardown, and scaling; the professional pattern pre warms capacity ahead of predicted demand rather than reacting after queues already hurt.

Anti cheat is defense in depth, no single layer is sufficient, because a rational adversary just attacks whichever layer is weakest. Layer 1, server authority, is the most powerful single measure: if the server is the only machine whose decisions count, client side manipulation of position, ammo, or health simply has nowhere to matter. Layer 2, input validation, checks every incoming action against physically plausible bounds (speed caps, fire rate caps, resource balances) before applying it, tuned permissively enough to tolerate real jitter induced catch up without false flagging honest laggy players. Layer 3, statistical detection, catches what validation can't: technically legal but inhuman aim snap velocity, superhuman reaction times, outlier hit rates, usually analyzed offline against a clean player baseline, feeding a suspicion score rather than an instant auto ban, because false positives are costly. Layer 4, client integrity, detects tampering (modified binaries, injected code, memory scanning), kernel level anti cheat is powerful but invasive and controversial; user space checks are weaker but less so. Layer 5, encryption (DTLS over UDP being the norm), prevents trivial packet forgery/replay, and state culling (never sending fog of war hidden data to a client at all) defeats ESP/wallhacks structurally, the same AoI machinery from Level 8 doing double duty as security.

The deliverable at this level isn't a technique, it's a judgment call, written down: given this game's genre, audience, and budget, here is the stack, here are the tradeoffs accepted, here is the operational plan. That one page brief, topology, authority, sync strategy, prediction/interpolation policy, lockstep vs rollback call, matchmaking sketch, anti cheat plan, each justified by latency budget, player count, and cost, is the artifact a master level architect produces in twenty to thirty minutes once the framework is internalized.

Prove it: Given a game concept, produce a one page architecture decision: topology, authority model, what to sync, prediction/interpolation choices, lockstep vs rollback call, a matchmaking sketch, and a defense in depth anti cheat plan, each justified against the genre's latency budget, player count, and cost.

Glossary.

Acknowledgement (ACK), Message confirming a specific packet arrived. TCP sends these automatically; UDP based reliability schemes implement their own.

Anti cheat, Layered technical/statistical measures preventing or detecting cheating; no single layer suffices alone.

Area of Interest (AoI), See Interest Management.

Authoritative Correction, Overwriting a client's local predicted state with the server's authoritative result during reconciliation.

Authoritative Server, The single source of truth for game state; clients send inputs, server decides outcomes.

Backfill, Replacing disconnected players in an in progress match.

Bandwidth, Maximum data throughput of a connection (bits/sec); independent of latency.

Bandwidth Budget, The max data a server/peer sends per second per client (or globally), allocated across categories.

Baseline (delta compression), A previously agreed snapshot both sides hold; future updates encode only the diff from it.

Bit packing, Encoding values using only the bits their range needs, not full byte/word boundaries.

Client, A player's process; renders and gathers input but (in client server) does not own authoritative state.

Client Server, Star topology: one authoritative server, all others connect to it.

Client Side Prediction, Applying local input immediately without waiting for server confirmation.

Client Integrity, Anti tamper checks on the client binary/memory (code signing, kernel AC, memory scanning).

Command/Turn Synchronization, In lockstep, batching commands into turns all peers execute identically once collected.

Convergence/Blending, Smoothly steering a wrong extrapolated position toward the corrected true position rather than snapping.

Datagram, A self contained, independently routed packet; UDP's unit of transmission.

Dead Reckoning, See Extrapolation.

Dedicated Server, A server process with no local player, hosting the simulation neutrally.

Delta Compression / Delta Snapshot, Sending only changed fields since a baseline, not the full state.

Determinism, Same initial state + same input sequence becomes same result, everywhere. Required for lockstep/rollback.

Deterministic Lockstep, All peers simulate identically, advancing a turn only once all peers' inputs for it are known.

Encryption, Encoding traffic (DTLS/TLS) to block packet injection/replay and protect privacy.

Entity Interpolation, Rendering remote entities by lerping/slerping between two bracketing past snapshots.

Eventual Consistency, Replicated state converges to truth given time, even if momentarily stale.

Extrapolation / Dead Reckoning, Projecting an entity forward from last known position/velocity when new data hasn't arrived.

Favor the Shooter, Lag compensation philosophy resolving latency ambiguity in the shooter's favor.

Fixed Simulation Step, Advancing simulation at a constant timestep regardless of render rate; required for determinism.

Float/Fixed Point Pitfalls, Floating point ops can differ across hardware/compilers; fixed point integers guarantee bit exact results.

Full Snapshot, Complete state of all relevant entities, sent regardless of what changed.

Game Loop, Read input becomes update becomes render, repeated; the tick rate governs how often the sim step runs.

GGPO, The canonical open source rollback netcode library, originally for fighting games.

Head of Line Blocking, A lost TCP packet stalls all packets behind it until retransmitted; disastrous for high frequency game state.

Hit Registration, Server determining whether an attack connected, often via lag compensated rewind.

Host Advantage, The zero latency edge a listen server host has over networked players.

Input Delay, Deliberate extra delay before an input takes effect, giving the network time to deliver remote inputs (lockstep).

Input Sequence Number, Incrementing ID per input, letting the server ack precisely and the client know what's still pending.

Input Synchronization, Sending raw inputs, not outcomes; receivers re simulate deterministically.

Input Validation, Server side plausibility checks on incoming inputs before applying them.

Interest Management, Deciding which entities a given client needs to know about (AoI/relevancy).

Interpolation / Interpolation Buffer / Interpolation Delay, Smoothly blending between two known snapshots; the buffer holding them; the fixed lag this introduces (typically 50, 150 ms).

Jitter, Variance in packet arrival timing.

Lag / Lag Compensation, Colloquial delay; server rewinding history to evaluate a past moment fairly (e.g., a shot).

Latency, One way (or round trip) signal travel time; has a hard physical floor.

Latency Based Pooling, Matchmaking that groups players by similar latency to a region/server.

Listen Server, A server co located with one player's client; simple, host advantaged, dies with the host.

Lockstep, See Deterministic Lockstep.

Matchmaking, Grouping players by skill, latency, party, and queue time.

Misprediction, Divergence between a client's predicted state and the server's authoritative result.

MTU, Largest packet a link forwards unfragmented (Ethernet: 1500 bytes; games target 1200 payload).

NAT / NAT Traversal, Router address sharing that blocks unsolicited inbound packets; STUN/hole punching/TURN work around it.

Network Topology, The shape of the communication graph: star, full mesh, partial mesh.

Ordering, Whether packets are guaranteed to arrive in send order (TCP yes, UDP no).

Overshoot, Extrapolation projecting past where the entity actually ends up, requiring a correction.

Packet / Packet Loss / Fragmentation, A discrete network data unit; failure to arrive; splitting when exceeding MTU (all or nothing loss risk).

Peer to Peer (P2P), Direct player to player connections, no central simulation server.

Pending Input Buffer, Client side queue of sent but unacknowledged inputs, replayed during reconciliation.

Ping, Colloquial RTT.

Port, 16 bit number routing packets to the right process on a host.

Prediction Error / Prediction Error Smoothing, The gap between predicted and corrected state; blending that gap away over a few frames instead of snapping.

Priority (update priority), Score determining which updates get sent first under a bandwidth constraint.

Quantization, Reducing a value's precision (e.g., float becomes 16 bit int) to save bytes.

Relay Server, Forwards traffic between peers that can't connect directly (TURN); adds latency, guarantees connectivity.

Reliability Spectrum, The range from raw unreliable UDP to fully reliable ordered TCP like delivery.

Reliable / Unreliable Delivery, Guaranteed with retransmission vs. no guarantee delivery modes.

Render Time vs Simulation Time, Local player rendered at simulation time (near present); remote entities at render time (past, by interpolation delay).

Replication, Distributing authoritative server state out to clients.

Re simulation (Replay), Re running buffered inputs atop a freshly received authoritative state (reconciliation) or atop a restored snapshot (rollback).

Rollback / Rollback Netcode, Predicting remote inputs, simulating ahead, then rewinding and re simulating on misprediction.

Round Trip Time (RTT), Full out and back message travel time; the naive model's minimum observable input lag.

Rubber Banding, Visible snap/lurch from an unsmoothed large prediction correction.

Send Rate, How often state is actually transmitted; can be lower than tick rate.

Serialization, Converting in memory state to bytes for transmission.

Server Authority, The principle that the server's simulation result is final; nothing the client claims is trusted at face value.

Server Reconciliation, Correcting client prediction against arrived authoritative state via snap + replay.

Server Side Rewind, Server maintaining rolling history to reconstruct a past moment for lag compensation.

Shared Illusion, The core goal: present all players a consistent world despite each having a different, delayed view.

Skill Rating, Numerical competitive ability estimate (Elo, TrueSkill, etc.) driving matchmaking.

Snapshot, A capture of state at a specific tick, sent server becomes client.

Socket, OS endpoint for sending/receiving network data, bound to a port.

Speed of Light Floor, The irreducible minimum latency set by distance and signal propagation speed.

Star Topology, All nodes connect only to a central hub.

State Synchronization, Server driven distribution of canonical state (or diffs) to clients.

Statistical Detection, Anti cheat via aggregate behavioral outlier analysis (aim, reaction time, movement).

TCP, Reliable, ordered transport with retransmission; costly head of line blocking under loss.

Tick / Tick Rate, One discrete simulation step; how many such steps run per second.

Trust Boundary, The line between code/data the server trusts and does not.

UDP, Minimal, connectionless, unreliable, low overhead transport; the base most action games build custom reliability on.

World History (server history buffer), Server's rolling record of past entity states, enabling lag compensation rewind.

Zero Input Lag (perceived), The felt goal of client side prediction: instant local response despite real network delay underneath.


Part 5. The Latency Problem.

L01, Why Networked Games Are Hard.
The shared illusion is expensive: every multiplayer game is two or more players convincing themselves they are living inside the same moment, but physics says they cannot be.

Tier: Beginner Lesson handle: Draw a two clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.

Intuition.

Imagine you and a friend are playing chess by shouting moves across a long hallway. You call out "e4" and wait. Your friend hears it a fraction of a second later, shouts back "e5", and you hear that a fraction later still. While the sound is travelling, both of you are sitting there with a slightly different picture of the game: you have already moved your pawn, but your friend's board still shows the old position. When your friend's reply finally reaches you, you update. When your shout reaches them, they update. For a tiny slice of time, the time sound needs to cross the hallway, you each see something the other cannot see.

Now shrink the hallway to the length of an internet cable and speed up the game to sixty decisions per second. You have just described every multiplayer game ever made.

The hallway distance is latency. It is not a bug in your code. It is physics. Light, and the electrical signals that travel at nearly the speed of light through fibre optic cables, still takes time to cross a continent. A signal from New York to London and back travels roughly 11,000 km round trip. Light in a vacuum does that in about 37 milliseconds. Real fibre, routers, and network stacks push the practical minimum above 70, 80 ms even under ideal conditions. When you add wireless hops, congested routers, and residential internet equipment, numbers above 100 ms are common, and spikes to 300 ms or more happen regularly.

Seventy milliseconds does not sound like much. But a game running at 60 frames per second shows a new frame every 16.6 ms. Seventy milliseconds is more than four frames. At 100 ms it is six frames. At 300 ms it is eighteen. If every action had to wait for confirmation from the other side before it appeared on your screen, your character would feel like it was moving through wet concrete. This is the core problem of networked game development, and everything else in this guide is a collection of clever tricks to paper over it without the player noticing.

What's Actually Happening.

The Game Loop and the Tick.

Before we can understand why the network causes problems, we need to understand what a game is doing locally with no network at all.

Every game runs a loop. It has done since Pong. The structure is always roughly:
Read player input
Update the game world (run physics, apply rules, move entities)
Render to screen
Go back to step 1

One complete pass through this loop is called a frame. If a game runs at 60 fps, it executes this loop sixty times every second, spending about 16.6 ms per frame.

In multiplayer games, especially server authoritative ones, the concept of a tick becomes important. A tick is a discrete unit of simulation time, one step of the world simulation, on a fixed schedule. Servers often run at a fixed tick rate independent of any rendering: 20 ticks/s, 64 ticks/s, and 128 ticks/s are common in different genres. The tick rate determines how often the server processes input and how granular the simulation is. A server running at 20 ticks/s updates the world fifty milliseconds at a time; at 128 ticks/s it updates every 7.8 ms.

The tick rate matters for networking because it determines the minimum spacing between authoritative state updates. If the server ticks twenty times per second, the client at best gets new ground truth information twenty times per second, every 50 ms, regardless of how fast the local frame rate is.

Round Trip Time (RTT).

RTT is the time it takes for a message to travel from your machine to another machine and back. It is also called ping, after the network diagnostic tool of the same name that measures it by sending a tiny packet and timing the round trip.

RTT is the foundational metric in multiplayer networking. When a player on a fighting game presses "punch", the relevant question is: how long before the server knows about that input, and how long before the player's screen reflects the server's response? The answer, in the naivest possible design, is "one full RTT."

RTT is measured in milliseconds (ms). In practice:
Under 30 ms, excellent; typical for same city or LAN connections
30, 80 ms, good; most competitive online games feel responsive here
80, 150 ms, acceptable for most genres; fighting games start to feel sluggish
150, 300 ms, noticeable lag; tolerable for turn based or slow paced games
Over 300 ms, poor; most real time games become unpleasant or unplayable

These are rough guidelines, not hard laws. A well engineered game at 150 ms RTT can feel better than a poorly engineered game at 50 ms.

Latency Versus Bandwidth.

These two words are often confused by newcomers. They measure completely different things.

Latency is delay, how long it takes for a single byte to travel from A to B. Think of it as the speed of the channel.

Bandwidth is throughput, how many bytes per second the channel can carry. Think of it as the width of the pipe.

A transatlantic fibre link might have enormous bandwidth (hundreds of gigabits per second) while still having 70 ms of latency, because that 70 ms is irreducible physics: it takes time for light to cross an ocean, no matter how wide the pipe. You cannot reduce latency by adding more bandwidth, any more than you can make sound travel faster by shouting louder.

For multiplayer games, latency is almost always the more painful constraint. A typical online game session uses somewhere between 10 and 100 kilobits per second, a trivial fraction of any modern residential connection's bandwidth. What the game cannot buy with any amount of money is fewer milliseconds between the player's input and the world's response.

Jitter.

Even if your average latency is 60 ms, individual packets do not all arrive exactly 60 ms after they were sent. The variation in arrival time from packet to packet is called jitter.

Jitter happens because packets are routed through shared infrastructure. A router that is momentarily busy processing other traffic will hold your packet in a queue before forwarding it. Wireless signals fluctuate. Traffic conditions change. The result is that one packet might arrive in 45 ms, the next in 80 ms, the one after in 55 ms. If your game is naively rendering whatever the latest packet says, the jittery arrivals translate directly into jittery, stuttery movement, entities teleporting in small jumps rather than moving smoothly.

Managing jitter is one of the reasons multiplayer games maintain a small receive buffer (also called a jitter buffer or playout buffer). Instead of consuming packets the moment they arrive, the game holds them briefly and plays them back on a slightly delayed, smooth schedule. This trades a little extra latency for smooth interpolation. More on this in later lessons.

Packet Loss.

Networks do not guarantee delivery. IP, the Internet Protocol, is explicitly a "best effort" service. Packets can and do get lost: dropped by an overloaded router, discarded by a faulty switch, or simply eaten by the chaos of wireless interference. Packet loss of 0.1, 1% is normal on residential internet connections. On bad days or bad connections, it can reach 5, 10% or higher.

For real time games, packet loss is painful in a different way than for file downloads. When you download a file, the protocol (usually TCP) retransmits lost packets automatically and you eventually get everything, you just have to wait. But in a fast game, a lost packet containing player positions from 60 ms ago is already stale by the time it could be retransmitted. Retransmitting it may arrive 100 ms after it was originally sent, which is now useless old news. This is why many games deliberately use UDP (the unreliable protocol) rather than TCP, accepting loss in exchange for not being held hostage to retransmission delays. We will explore this in L02.

The Speed of Light Floor.

Here is a fact that trips up many newcomers: you cannot beat the speed of light. This sounds obvious but its implications are profound.

Light travels in a vacuum at approximately 299,792 km/s. Signals in glass fibre travel at roughly 200,000 km/s (about two thirds of c). The straight line distance from Los Angeles to New York is about 3,940 km. A signal along that path (never perfectly straight in practice) takes at minimum about 20 ms one way, 40 ms round trip. Add the routing overhead through dozens of intermediate nodes and you are looking at 60, 80 ms in practice, even on a good day.

No software optimization, no faster computer, no smarter code can reduce this number. It is baked into the universe. This is why game developers talk about latency as a given and their job as hiding it, not eliminating it.

The practical corollary: a player in Japan playing a game with servers in Europe will always have at least 150, 200 ms RTT, and probably more. You cannot engineer your way to 20 ms across 9,000 km. Server placement and regional infrastructure matter enormously for competitive games, which is why large publishers operate servers on every continent.

The Shared Illusion.

Now we can state the core problem precisely.

A multiplayer game presents every player with an image of the same world. But that world's ground truth lives on a server (or in the most authoritative client, in peer to peer games). Every player's machine is working with information that is at least one RTT out of date, because the most recent update they received was sent some time ago, and any update they send will not influence the server's world for some time to come.

When player A presses left at time T, player A's screen can show that movement immediately (we will see why later, in lessons about client side prediction). But player B does not know about that leftward movement until T + network delay. And when the server sends its authoritative confirmation back to player A, player A receives it at T + RTT. Meanwhile the game world has continued ticking forward.

Both players are looking at the same game, but they are each looking at it from a different moment in time, and neither moment is "now" on the server. The shared illusion is exactly that, an illusion, maintained by increasingly sophisticated tricks that this guide will teach you.

The Workflow (copy this).

Use this procedure every time you start thinking about a networking problem. It keeps you grounded in the physical realities before you reach for code.
Identify the two endpoints. Who is sending? Who is receiving? Is there a server in between, or is this peer to peer?
Estimate the RTT. Where are your players likely to be? Same city? Cross continent? Look up typical RTTs for those routes. Do not assume 20 ms.
Identify what is time sensitive. Not all data needs to arrive instantly. Chat messages can be delayed. A player's position that others see in real time cannot.
Draw the timeline. Literally sketch it on paper or a whiteboard: left axis is time (in ms), right side has two vertical bars (client and server, or two clients). Draw arrows for messages and label them with your estimated RTT.
Ask: what does each side know at each moment? Where is the uncertainty? What is each machine displaying that might be wrong?
Name the lag. Is your problem high RTT? Jitter? Packet loss? They have different solutions. Misidentifying the cause leads to wrong fixes.
Check the tick rate. If your server only ticks 20 times a second, no client side tricks can create more information than that; the server's decisions arrive at most every 50 ms.

Produce the Artifact.

The lesson handle is: Draw a two clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.

Here is how to do it.

Step 1, Set up your page.

Take a sheet of paper (or a text file, anything you can draw lines in). Draw two vertical lines from top to bottom, spaced well apart. Label the left line CLIENT (Player A) and the right line SERVER. Along the top, write a time scale. You can use whatever units feel comfortable, milliseconds work well. Mark 0 ms, 50 ms, 100 ms, 150 ms, and 200 ms at regular intervals going down the page (time moves downward, as in most network diagrams).

Step 2, The action.

At T = 0 ms on the CLIENT line, draw a dot and label it: "Player presses Jump." This is the moment the player's finger hits the key.

Step 3, The outbound trip.

From that dot, draw a diagonal arrow pointing down right toward the SERVER line. Label this arrow "Input packet (jump command)". The arrow should arrive at the SERVER line at T = 50 ms (you are assuming a one way latency of 50 ms, which would be a 100 ms RTT). Draw a dot on the SERVER line at T = 50 ms and label it "Server receives jump, updates world."

Step 4, The server's reply.

At T = 50 ms on the SERVER line, draw another diagonal arrow pointing down left toward the CLIENT line. Label it "State update (player is now jumping)". The arrow arrives at the CLIENT line at T = 100 ms. Draw a dot there and label it "Client receives confirmation."

Step 5, A second player (optional but illuminating).

If you want to show why other players also cannot see the truth in real time, add a third vertical line on the far right and label it CLIENT (Player B). Draw a separate arrow from the SERVER at T = 50 ms diagonally to Player B's line. It arrives at T = 50 ms + Player B's one way latency. If Player B is further away, their dot is lower on the page.

Step 6, The written explanation.

Below your diagram, write (in your own words, not copied from here) a short paragraph that answers: "Why can't both screens show the same truth at the same instant?"

A good answer hits these points:
The jump happened on Player A's machine at T = 0. Only Player A's machine knows about it at T = 0.
The server did not know until T = 50. For those 50 ms, the server's world had no jumping player.
Player A's screen only got confirmation at T = 100. The server's answer traveled back through the same delay.
During all of T = 0 to T = 100, each participant had a different picture of the world, all of them valid given what that machine could have known, and none of them perfectly matching what any other machine saw.
No faster code fixes this. The delay is distance, and distance is physics.

If you can draw that diagram from memory and say that paragraph out loud without notes, you have this rung locked.

Pitfalls.

1. Confusing latency with bandwidth.
New developers often throw "faster internet" at lag problems, assuming higher download speed will fix it. Bandwidth and latency are independent. A 1 Gbps connection can still have 200 ms latency; a 10 Mbps connection can have 5 ms latency.
Fix: Always measure RTT separately. Run from a command line to see actual round trip times. Check your bandwidth separately with a speed test, but understand that for most games, RTT is the number that matters most for feel.

2. Assuming the server and client are synchronized in time.
Two computers, even in the same building, do not share a clock. Their clocks drift apart by milliseconds or more. A naively designed game that stamps events with local system time will have client and server disagreeing about "when" things happened.
Fix: This is addressed in later rungs. For now, just be aware that timestamps from different machines cannot be compared directly. Games use clock synchronization protocols or timestamp relative to connection start to handle this.

3. Assuming packet loss does not happen on "good" connections.
Developers often test on a LAN or localhost where packet loss is essentially zero, then ship a game that assumes all packets arrive.
Fix: Use network simulation tools during development to artificially introduce packet loss and jitter. Most operating systems and game frameworks have ways to do this. The game should degrade gracefully when packets are lost, not crash or produce impossible state.

4. Treating RTT as a constant.
RTT varies. A connection that was 60 ms yesterday may be 120 ms today. A single gaming session can see RTT fluctuate by 50% or more.
Fix: Measure RTT continuously during a session. Design systems around a range of RTTs, not a fixed assumed value. Adaptive algorithms that respond to changing network conditions are more robust than those that assume stable latency.

5. Ignoring the server tick rate when diagnosing lag.
A player might complain that "lag is 80 ms" but if the server ticks at 20 Hz (every 50 ms), there is also up to 50 ms of waiting for the server to process their input even after the packet arrives. The perceived lag is latency + tick time, not just latency.
Fix: Account for tick rate as a separate contributor to the input to feedback loop. Higher tick rates shrink this component but cost more server CPU.

6. Thinking the solution is "just make the server faster."
The server processing an input in 1 ms instead of 5 ms saves 4 ms. Over an 80 ms RTT, that is a 5% improvement. Server compute speed matters at scale and extreme latency, but it is rarely the bottleneck for the feel of lag in a typical game.
Fix: Focus first on RTT reduction (server placement, protocol choice) and then on latency hiding techniques (prediction, interpolation). Server compute optimization is a later concern.

Terms Used.
Latency, the time it takes for a signal to travel from source to destination; measured in milliseconds (ms). Often used loosely to mean RTT.
Round Trip Time (RTT), the time for a message to travel from sender to receiver and back again. The foundational metric of multiplayer networking. Also called ping.
Ping, informal name for RTT, derived from the ping diagnostic utility that measures it. "My ping is 80 ms" means the RTT to that server is 80 ms.
Bandwidth, the maximum data throughput of a network channel, measured in bits per second (bps) or bytes per second. Distinct from latency.
Jitter, the variation in packet arrival time from packet to packet. High jitter produces stuttery, inconsistent motion.
Packet loss, when one or more network packets fail to reach their destination. Expressed as a percentage of packets sent.
Game loop, the repeating cycle at the heart of every game: read input, update world, render, repeat.
Frame, one iteration of the game loop. At 60 fps, each frame takes 16.6 ms.
Tick, a discrete simulation step, often on a server. The tick rate (e.g., 64 ticks/s) sets the temporal resolution of the server's simulation.
Tick rate, how many simulation ticks the server runs per second. Higher tick rates produce more responsive gameplay but cost more CPU. Common values: 20, 60, 64, 128 Hz.
Speed of light floor, the irreducible minimum latency imposed by the physical distance between two machines and the finite speed of electromagnetic signals.
IP (Internet Protocol), the foundational network protocol that routes packets across the internet. It is a best effort service: no delivery guarantees.
UDP (User Datagram Protocol), a thin protocol layered on IP that adds source/destination ports but no ordering or reliability. Often preferred by games for low latency. (Covered in L02.)
TCP (Transmission Control Protocol), a protocol layered on IP that adds ordering and guaranteed delivery through retransmission. Reliability comes at the cost of head of line blocking. (Covered in L02.)
Shared illusion, the central challenge of multiplayer games: presenting every player with a consistent picture of a single world despite every player's machine having slightly different and slightly out of date information.
Jitter buffer / receive buffer, a small delay intentionally introduced on the receiving end to smooth out jitter, trading a little latency for smooth playback.
One way latency, the time for a signal to travel in one direction only: sender to receiver. One way latency is approximately RTT / 2, though network paths are not always symmetric.

Going Deeper.

Before moving to L02, do the following to solidify this rung:

Practice with ping. Open a terminal and run (Google's DNS server). Note the RTT values. Then ping a game server in a distant region, most competitive games publish server addresses. See how the numbers differ by region. Notice the "min/avg/max/mdev" breakdown, that mdev figure is a measure of jitter.

Simulate bad conditions. If you are on a computer, look up how to use your operating system's traffic shaping or packet loss simulation tools. On macOS, the in Xcode's Additional Tools is easy to use. On Linux, is powerful. On Windows, tools like clumsy or work. Set up 200 ms latency and 5% packet loss, then play a local multiplayer game or even just browse the web. Notice how different everything feels.

Read about speed of light and fibre. Cloudflare and Akamai both publish accessible articles about how signals travel through their networks. Understanding that light in glass travels at 200,000 km/s rather than 300,000 km/s in vacuum, and what that means for transatlantic cables, will make the "irreducible physics" argument concrete and intuitive.

Draw ten timelines. Vary the assumed RTT: try 20 ms, 60 ms, 150 ms, 300 ms. Add jitter by making the arrows slightly wavy or offset. Notice how the picture changes. Practice until you can draw one from memory in under a minute.

Think about a game you play. When you experience what feels like lag, try to categorize it: is it high latency (everything is delayed uniformly), jitter (movement is smooth then suddenly jumps), or packet loss (things teleport or disappear briefly)? They feel different once you know what to look for.

Once you can draw the two clock timeline, explain in plain English why simultaneous truth is impossible, and correctly distinguish latency from bandwidth and jitter from loss, you are ready for the next rung.

Coming up in L02, Packets and Transport: We have established that the network introduces delay and unreliability. Now we need to understand what it is actually sending: packets. L02 digs into what a packet is, how IP routes them across the internet, and why the choice between UDP and TCP is one of the most consequential decisions a multiplayer game architect makes. The timelines you drew here will get a lot more interesting once you understand that packets can arrive out of order, duplicated, or not at all, and that the "fix" for unreliability has its own latency costs.


Part 6. Packets And Transport.

L02, How Bits Cross the Wire: UDP, TCP, and Reliability.
The pipe doesn't care about your game: the network hands you raw bytes, decides nothing about order or arrival, and your job is to build the right guarantees on top of that chaos.

Tier: Beginner Lesson handle: For chat, player movement, and a one time pickup event, pick a delivery mode (reliable ordered, reliable unordered, or unreliable) and justify each choice in two sentences.

Intuition.

Picture a postal service staffed entirely by overworked couriers who never sleep, never communicate with each other, and have no memory of what they delivered yesterday.

You hand each courier a sealed envelope. They run to the destination. Most of the time they make it. Occasionally one trips in a puddle and the letter is lost forever. Occasionally two letters you sent ten seconds apart arrive in the wrong order because the second courier took a shortcut. Nobody calls you to say the letter arrived. Nobody calls you to say it didn't.

That is the internet's default delivery model, and it is called UDP.

Now imagine a different service. You hire a dedicated courier who stands at the door, waits for a signed receipt before handing over each letter, and will re send it as many times as necessary until they get that signature. Letters always arrive in the exact order they were sent, and if one gets lost the whole queue stalls until that specific letter is re delivered. This service is slower, especially when the roads are muddy, but nothing ever goes missing and nothing ever arrives out of order.

That is TCP.

The entire art of game networking transport boils down to this question: which service do you hire for which kind of information, and when does it make more sense to build your own custom courier rules on top of the first service?

What's Actually Happening.

The Anatomy of a Packet.

When your game sends data across a network, the data doesn't travel as one continuous stream. It travels as packets, small, self contained chunks of bytes. Think of each packet as a tiny capsule with two parts: a header and a payload.

The header is the addressing information: where this capsule came from, where it's going, how big it is, and a few other bookkeeping numbers that routers along the way need to do their jobs. The payload is your actual game data, the player position, the chat message, whatever you put in.

When you hear the word datagram, that's just the formal name for a self contained packet that includes enough addressing to get itself to its destination. UDP sends datagrams. Each one is independent: the network makes no assumption that datagrams from the same sender are related to each other.

Sockets and Ports.

A socket is the software object your program uses to talk to the network. When you open a socket, the operating system assigns it an IP address (which identifies the machine) and a port number (which identifies the specific program or service on that machine). Port numbers range from 0 to 65535. The well known ones, 80 for HTTP, 443 for HTTPS, are reserved. Game servers typically pick a port in the dynamic/private range (49152, 65535) or something in the registered range.

When your game client sends a packet, it says: "Deliver this to IP address X, port Y." The server's socket is listening on port Y. When the packet arrives, the operating system reads the port number and hands the bytes to the right program. Multiple clients can connect to the same server IP and port because the OS tracks the full four tuple: source IP, source port, destination IP, destination port. Each combination is unique.

This matters in practice because your game server will have one socket and hundreds of clients sending to it simultaneously. The OS sorts the incoming packets and your server code processes them one at a time in a loop. We'll talk more about server architecture later in the ladder; for now, just know that ports are how the OS routes packets to the right program.

UDP: The Unreliable Courier.

UDP stands for User Datagram Protocol. It adds almost nothing on top of raw IP. You call send, the bytes go out, and that's it. No handshake, no receipt, no retransmission.

What UDP gives you:
Low overhead. The UDP header is 8 bytes. Compare that to a TCP header of at least 20 bytes, often more.
Low latency. There's no connection setup (TCP needs a three way handshake before you can send a single byte). There's no waiting for acknowledgements before the next send.
No head of line blocking (more on this in a moment).
You control everything. If you want reliability, you build it yourself, exactly as bespoke as your game needs.

What UDP does not give you:
Guaranteed delivery. Packets can be lost.
Guaranteed ordering. Packet 5 might arrive before packet 3.
Guaranteed uniqueness. Very rarely, a packet might arrive twice (network duplication is rare but real).
Any knowledge of what happened. UDP is fire and forget.

TCP: The Reliable Courier.

TCP stands for Transmission Control Protocol. It adds a substantial stack of guarantees on top of IP, all of them implemented through acknowledgements, retransmission timers, and flow control.

What TCP gives you:
Guaranteed delivery. If a packet is lost, TCP automatically retransmits it. Your application code never sees the gap.
Guaranteed ordering. The stream of bytes your application reads is always in the exact order they were written, no matter what happened in transit.
Congestion control. TCP automatically backs off when the network is saturated, trying to be a good citizen and not flood the pipe.
Error detection. TCP has checksums.

What TCP costs you:
Latency on loss. When a packet is lost, TCP stalls the entire stream until that packet is retransmitted and acknowledged. This is called head of line blocking.
Connection overhead. You need a three way handshake (SYN, SYN ACK, ACK) before any data flows. That's one full round trip before the first byte.
Nagle's algorithm (by default). TCP tries to batch small writes together into bigger packets for efficiency, which introduces artificial delay. Games almost always disable this (TCP NODELAY), but you have to remember to do it.
No message boundaries. TCP is a byte stream. If you send two messages of 50 bytes each, the receiver might get them as one 100 byte blob or as four 25 byte pieces. You have to implement your own framing (typically a length prefix or a delimiter).

Head of Line Blocking: The Real Villain.

This concept is so important it deserves its own section.

Imagine you're streaming player positions. You send position update number 1, then number 2, then number 3. They all travel as separate TCP packets. Packet number 2 gets lost in transit.

TCP knows packet number 2 is missing because the sequence numbers jump. So it holds back packets number 3, number 4, number 5, and everything after them in the receiver's buffer, waiting for number 2 to be retransmitted. Your game gets nothing, the socket appears silent, for however long retransmission takes. On a good connection that might be 50, 100ms. On a bad one, multiple retransmits, and you're looking at hundreds of milliseconds or more.

Here's the brutal part: position update number 3 is staler than position update number 2 was when it was sent. By the time TCP re delivers number 2 and then hands you number 3, you've received information that is ancient by action game standards. And position updates are exactly the kind of data where the old value is worthless, you only care about the latest one.

Head of line blocking is why action games abandoned TCP. The retransmission guarantee, which sounds helpful, actively makes things worse when you're dealing with high frequency state that becomes stale the moment it's delayed.

The Reliability Spectrum.

Reliability is not binary. It's a dial with many positions. Here are the most useful ones:

Unreliable unordered: Fire and forget. Send it, never know if it arrived, might arrive in any order. Perfect for data that becomes worthless if it's late, player position, projectile state, input samples that have been superseded.

Unreliable sequenced: Like unreliable, but the receiver discards any packet with a sequence number older than the last one it accepted. If packet 7 arrives, then packet 5 arrives late, packet 5 is silently dropped. You always have the latest, never an old one. Still no retransmission.

Reliable unordered: If a packet doesn't get acknowledged, resend it until it does. But don't care what order packets arrive in. Good for events where each one must happen but the order doesn't matter, "player collected item A" and "player collected item B" are both important, but it doesn't matter which is processed first.

Reliable ordered: Resend until acknowledged AND hold later packets in a buffer until all earlier ones have been delivered in sequence. This is what TCP gives you on the whole stream. Useful for things like chat messages (you want them in order and you don't want to miss any).

Most game networking libraries give you all of these as channel types rather than forcing you to choose one protocol. You send your player position on an unreliable channel and your chat on a reliable ordered channel, all over the same UDP socket.

How Reliability Is Built on Top of UDP.

Building reliability yourself sounds daunting but the core loop is simple:
Attach a sequence number to each packet. A monotonically increasing integer.
The receiver sends back acknowledgements (ACKs), small packets saying "I received sequence number N."
The sender keeps a buffer of sent but not yet acknowledged packets. If a timeout expires without an ACK, it resends that packet.
The receiver tracks which sequence numbers it has seen and can send NACK (negative acknowledgement) or use bitmask ACKs, a 32 bit integer where each bit represents whether one of the last 32 packets was received.

The bitmask approach is efficient and is used by many game networking libraries. Instead of sending one ACK per packet, each outgoing packet from the receiver piggybacks a bitmask of recent receives. The sender reads the bitmask and knows immediately which of the last 32 packets were lost.

This is sometimes called reliable UDP or application layer reliability, and it lets you apply reliability selectively, only to the channels that need it, rather than to the entire connection.

Packet Size and Fragmentation (MTU).

Every network link has a Maximum Transmission Unit (MTU): the largest payload it can carry in one piece. The standard internet MTU for Ethernet is 1500 bytes. The IP and UDP headers eat 28 of those bytes, leaving you roughly 1472 bytes of usable payload per packet.

What happens if you try to send more than the MTU?

At the IP layer, the packet gets fragmented: split into multiple smaller packets. The receiving IP stack reassembles them. This sounds transparent, but it's a problem for games:
All or nothing delivery at the application layer. If any fragment of a fragmented UDP datagram is lost, the entire datagram is lost. The OS discards the partial reassembly. You get nothing.
Fragmentation is expensive. Routers that fragment packets burn extra CPU and memory.
Some routers silently drop fragmented packets or have reduced buffers. Corporate firewalls and some ISPs block IP fragments entirely.

The practical rule: keep your UDP packets under the MTU. In game networking, a common target is staying under 1200 bytes of payload. This leaves headroom for tunneling, VPNs, PPPoE overhead, and other protocol layers that some players' connections might have. If your game state for one tick is larger than that, split it across multiple packets, prioritize which state goes first, or send different clients only the state relevant to them (interest management, a later topic on this ladder).

Path MTU Discovery (PMTUD) is a mechanism that lets you probe the actual MTU of the path to a given host. Some game networking libraries do this automatically; others leave it to you. If you see mysterious packet loss only for large packets, a path MTU mismatch is a common culprit.

Why Action Games Build on UDP.

By now the answer should feel obvious, but let's state it cleanly.

Action games, shooters, fighting games, racing games, battle royales, have these properties:
State updates are frequent (20, 60+ times per second per client).
Old state is worthless. A position update from 200ms ago is noise, not signal.
Packet loss is tolerable if it's occasional. A dropped position update means a brief visual hitch, not a broken game.
Packet loss under TCP's model is intolerable. Head of line blocking turns occasional loss into perceptible freezes.
Latency is more important than completeness. Players will accept a rare visual glitch. They will not accept input feeling "sticky" or "laggy."

UDP lets you decide, for each type of data, what guarantees you actually need. You apply reliability only where it earns its cost. That fine grained control is impossible with TCP, which applies the same heavyweight guarantee to every single byte.

This doesn't mean TCP is wrong for games. Turn based games, card games, board games, anything where latency is not a primary concern and consistency is critical, often use TCP and do just fine. Some real time games use TCP for their lobby and matchmaking traffic (where reliability matters and latency doesn't) and UDP for their in game traffic (where the reverse is true).

The rule is: match your transport to your data's latency budget and loss tolerance, not to the transport's feature list.

Practical Library Landscape.

In the real world, you rarely write raw socket code. Here are the common layers:

ENet, a thin, mature C library (often used via bindings) that adds reliable/unreliable channels, sequencing, and peer management over UDP. Very common in indie games and older titles.

GameNetworkingSockets (GNS), Valve's open source library, extracted from Steam's networking stack. Provides reliable and unreliable channels over UDP, with optional encryption, P2P NAT traversal, and relay through Valve's network. Used in many shipped titles.

KCP, a lightweight reliable UDP protocol focused on minimizing latency at the cost of bandwidth. Popular in some mobile and Asian market games.

WebRTC Data Channels, for browser based or cross platform multiplayer, WebRTC provides a standardized reliable/unreliable transport over UDP with built in NAT traversal and encryption. More complex to set up but solves a lot of infrastructure problems.

QUIC, a modern protocol (the basis for HTTP/3) that runs over UDP and provides multiple independent streams without head of line blocking between streams. Solves the HOL blocking problem for stream based communication. Some game frameworks are beginning to explore it.

Unity: Unity's Netcode for GameObjects historically used LLAPI (deprecated) and now recommends Unity Transport Package (UTP), which is a UDP based transport with configurable reliability channels. Unity Relay uses this under the hood.

Unreal Engine: Unreal's networking stack runs over UDP by default. It implements its own reliability, ordering, and channel system. The UChannel abstraction, actor, control, voice, each maps to a reliability mode.

Godot: Godot's high level multiplayer API uses ENet under the hood by default, with a WebRTC option available via plugin.

The pattern is consistent across all of them: UDP at the bottom, application layer reliability layered on top, with separate channels for different reliability needs.

Concretely, in ENet that split is one call per channel, not one call per protocol:

The Workflow (copy this).

Use this procedure whenever you're designing the transport layer for a new game feature.
Name the data. What exactly are you sending? Player position, a chat message, a "you picked up the sword" event, health regeneration tick?
Ask: what if this packet is lost?
Does the game break permanently? becomes Reliable.
Is the next update going to correct the situation anyway? becomes Unreliable.
Does the player miss out on something they can never get back? becomes Reliable.
Ask: what if this packet arrives late or out of order?
Would applying it after a newer update cause a visible glitch or logical error? becomes Unreliable sequenced or reliable unordered.
Must earlier events be processed before later ones? becomes Reliable ordered.
Would applying it out of order be invisible or harmless? becomes Reliable unordered.
Assign a channel type from the spectrum:
Unreliable (raw): frequent, replaceable state.
Unreliable sequenced: frequent state where you want latest only.
Reliable unordered: events that must arrive, order unimportant.
Reliable ordered: events that must arrive in sequence.
Check your packet size. If the payload for one update tick might exceed 1200 bytes, plan for prioritization or fragmentation at the application layer.
Consider frequency. Reliable channels with retransmission add bandwidth overhead proportional to packet loss rate times packet frequency. Don't put 60Hz data on a reliable channel unless you've accepted that cost.
Document the channel assignment in your networking design doc or code comments. Future you will thank present you.

Produce the Artifact.

The lesson handle is: For chat, player movement, and a one time pickup event, pick a delivery mode (reliable ordered, reliable unordered, or unreliable) and justify each choice in two sentences.

Work through each one now. Don't just read the answers, write them in your own words, then compare.

Chat messages

Your answer should point to reliable ordered. Here's why: if a chat message is lost, the recipient never sees it, that's a broken experience. Chat messages need to arrive in the order they were sent, because a reply that appears before the question it's answering is confusing.

A good two sentence justification: Chat must use reliable ordered delivery because a missing message is information the player permanently loses, and receiving messages out of order breaks conversational meaning. Head of line blocking is acceptable here because chat is low frequency, one message every few seconds, so a brief stall while retransmitting has negligible impact on gameplay.

Player movement

Your answer should point to unreliable (or unreliable sequenced). Here's why: position updates are sent 20, 60 times per second. Any given update is superseded by the next one within 16, 50ms. A missed position update produces a small visual hitch. Waiting for a retransmit would produce a large stall that's far worse than the hitch. The "loss" is self correcting.

A good two sentence justification: Player position should use unreliable delivery because position data is replaced by the next update within milliseconds, making an occasional dropped packet visible only as a brief stutter rather than a game breaking gap. Waiting for a TCP style retransmit on old position data would introduce head of line blocking that freezes movement for far longer than the original jitter.

One time pickup event

Your answer should point to reliable unordered. Here's why: "player picked up the sword" is a one shot event. If the server never receives it, the game state is permanently wrong, the sword is still on the ground, the player never has it. It must arrive. But the order relative to other events might not matter; it doesn't have to precede or follow any specific other event to be logically correct.

A good two sentence justification: The pickup event must use reliable delivery because if it's lost, the game state diverges permanently, the sword remains unclaimed on the server while the player believes they have it. Ordering relative to other pickup events doesn't matter, so reliable unordered avoids the head of line blocking that reliable ordered would introduce if an earlier event were retransmitting.

If your justifications hit those key points, frequency, replaceability, permanence of loss, ordering need, you've got the concept. The specific words don't matter; the reasoning does.

Pitfalls.

1. Putting everything on a reliable channel "just to be safe."
It feels safer, and for small game jams with low player counts you might not notice the cost. In production, reliable channels under packet loss generate retransmits that compound: a 5% loss rate on a 60Hz channel means three retransmits per second per client, all consuming bandwidth and adding latency to other reliable messages in the queue.
Fix: Default to unreliable for all state that will be re sent anyway. Only escalate to reliable when you can answer "what breaks permanently if this is lost?"

2. Sending packets larger than the path MTU.
Symptoms: mysterious packet loss that only affects certain packets, or loss that varies wildly by player geography. Fragmented UDP datagrams have a much higher effective loss rate than unfragmented ones because a single lost fragment drops the whole datagram.
Fix: Cap your per packet payload at 1200 bytes. If you need to send more state, split it across multiple packets and apply priority: send the most important state first.

3. Forgetting that reliable ordered is stream like across the channel.
You implement a reliable ordered channel for game events. You send event A (a slow server side database lookup result) and event B (a fast local collision result). Event B is ready to deliver, but event A hasn't arrived yet, so B is held in the buffer. The player sees event B delayed even though it arrived first.
Fix: Use reliable unordered when event order doesn't matter, or use multiple channels with separate ordering scopes so slow events don't block fast ones.

4. Disabling Nagle but forgetting to set TCP NODELAY.
You're using TCP for a game component. You remember that Nagle's algorithm batches small writes, causing artificial delay, so you plan to disable it. Then you forget to actually set the socket option in code. You spend two hours debugging "why does my TCP feel laggy compared to my UDP?"
Fix: Make TCP NODELAY part of your socket setup checklist, not an afterthought. Add a comment next to it explaining why it's there so the next developer doesn't "clean it up."

5. Confusing sequence numbers with timestamps.
You use a sequence number to detect which packet is "newer," but your sequence number only goes up to 255 and wraps around. Packet 254, 255, 0, 1, your "is this newer?" check breaks at the wraparound boundary.
Fix: Use 32 bit sequence numbers (they wrap too, but at four billion, a game session won't hit it). When you do need wrap around safe comparison, implement it explicitly: packet A is newer than B if.

6. Treating packet loss as a binary event.
You test your game on a local network (zero loss, zero jitter) and everything is silky smooth. You ship. Players on mobile or congested home connections experience your "unreliable" player movement as teleporting because ten consecutive packets were lost in a burst, a real world pattern that your test environment never exposed.
Fix: Use a network simulation tool (most engines have one, or use on Linux, on macOS) to inject 5%, 10%, even 20% packet loss and 50, 200ms jitter as part of regular development testing.

Terms Used.
Packet: A discrete unit of data transmitted across a network, consisting of a header (addressing and metadata) and a payload (application data).
Datagram: A self contained, independent packet that carries enough addressing information to be routed from source to destination without requiring a prior connection.
Socket: An OS level object representing one endpoint of a network connection, identified by an IP address and port number.
Port: A 16 bit number (0, 65535) that identifies a specific service or application on a host. Allows the OS to route incoming packets to the correct program.
UDP (User Datagram Protocol): A minimal transport protocol that sends datagrams with no guarantee of delivery, ordering, or deduplication.
TCP (Transmission Control Protocol): A transport protocol that provides reliable, ordered, error checked delivery of a byte stream, with automatic retransmission and congestion control.
Head of line blocking: A TCP characteristic where a lost packet causes all subsequent packets in the stream to wait in the receiver's buffer until the lost packet is retransmitted and delivered. Catastrophic for high frequency game state.
Acknowledgement (ACK): A message sent by a receiver to confirm that a packet (or range of packets) was received.
NACK (Negative Acknowledgement): A message sent by a receiver to explicitly report that a specific packet was not received.
Bitmask ACK: A compact acknowledgement scheme where a single integer's bits each represent whether one of the last N packets was received. Common in game networking.
Sequence number: A monotonically increasing integer attached to each packet so the receiver can detect loss, duplicates, and out of order arrival.
Reliable ordered delivery: A mode where every packet is guaranteed to arrive and to be processed in the order it was sent.
Reliable unordered delivery: A mode where every packet is guaranteed to arrive, but ordering is not guaranteed or enforced.
Unreliable delivery: A mode where packets may be lost, duplicated, or arrive out of order; no retransmission.
Unreliable sequenced delivery: Unreliable delivery where the receiver silently discards any packet with a sequence number older than the last accepted one, ensuring only the latest data is ever seen.
MTU (Maximum Transmission Unit): The maximum payload size (in bytes) that a network link can carry in a single packet. Typically 1500 bytes on Ethernet; games target 1200 bytes to stay safely under path MTU.
Fragmentation: The process by which IP splits a packet larger than the MTU into multiple smaller packets. If any fragment is lost, the entire datagram is lost at the application layer.
Path MTU: The smallest MTU along the entire route between two hosts. Path MTU Discovery (PMTUD) probes this value.
Nagle's algorithm: A TCP optimization that delays sending small packets until a larger amount of data has accumulated, reducing overhead but adding latency. Almost always disabled in game networking via TCP NODELAY.
Retransmission: The act of re sending a packet that was not acknowledged within a timeout period.
Reliability spectrum: The range of delivery guarantees from fully unreliable to fully reliable ordered, with multiple intermediate modes. Game networking uses different points on this spectrum for different data types.
Channel: A logical subdivision of a connection, each with its own reliability and ordering configuration. Allows different data types to use different delivery modes on the same underlying socket.
ENet: A lightweight, mature UDP networking library providing reliable/unreliable channels and peer management.
GameNetworkingSockets (GNS): Valve's open source networking library providing UDP based transport with reliability, sequencing, and optional encryption/relay.

Going Deeper.

Before the next rung:
Download a game networking library (ENet or GameNetworkingSockets both have good documentation and examples) and write a minimal client server pair. Send player position on an unreliable channel and a "connected" event on a reliable channel. Watch in a packet capture (Wireshark) and observe the sequence numbers, ACKs, and retransmissions.
Use your engine's built in network simulation (or on Linux) to inject 10% packet loss and 100ms jitter. Play your minimal demo and feel the difference between how unreliable and reliable channels behave under stress.
Read Glenn Fiedler's "Networking for Game Programmers" articles, specifically "UDP vs TCP" and "Sending and Receiving Packets." They're freely available online, written by a veteran of AAA game networking, and go deeper on sequence number math and acknowledgement bitfields than this lesson has room for.
If you want to understand the full TCP specification, RFC 793 is the source document. You don't need to memorize it, but skimming it once gives you a visceral sense of how much TCP is doing that UDP doesn't.

Bridging to the next rung:

Now you know how bits move between two machines, what guarantees you have, what you have to build yourself, and why. But we've been talking as if there's one server and one client, connected simply. Real multiplayer games have a more complicated topology question sitting underneath all of this: who is the server? Is it a dedicated machine in a data center? Is it one of the players' PCs? Is there even a central authority at all?

The answers to those questions determine latency, cheat resistance, hosting cost, and how hard it is to implement all the sync logic we'll be building. In Rung 3, we climb up from transport and look at the game's topology, the relationship between hosts, servers, clients, and peers, and why the choice you make at this level shapes every design decision that follows.


Part 7. Who Hosts The Game.

L03, Topologies: Client Server, Peer to Peer, and the Host.
Where does the game actually live?: Every multiplayer session needs a place that coordinates reality, this lesson maps every realistic choice and teaches you to pick the right one.

Tier: Novice Lesson handle: Draw client server, listen server, and full mesh P2P side by side, then for a 4 player co op game and a 64 player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.

Intuition.

Imagine you and three friends want to play a board game remotely. You have several ways to organize it.

Option A, hire a referee. You mail your moves to a neutral third party who owns the official board. They validate each move, update the board, and mail the new state back to everyone. Nobody can cheat because nobody except the referee touches the authoritative board. The referee costs money to hire, but everyone gets equal, fair service.

Option B, one friend runs the board. Your friend Dave agrees to host. He sits at his kitchen table with the real board, everyone calls Dave, Dave processes your move and reads back the current state. Dave has an obvious advantage: his moves are instant because he never has to call himself. If Dave's internet goes down, the game ends. If Dave is a sore loser, he might "accidentally" drop your call.

Option C, everyone owns a copy. Each player keeps their own board and you all call each other directly to announce moves. No single point of failure, no cost, but now every player must call every other player, and if Alice and Bob announce conflicting moves at the same moment, who wins?

These three scenarios map almost perfectly onto dedicated server, listen server, and peer to peer mesh. Every multiplayer game you have ever played lives in one of these three worlds (or a hybrid). The choice shapes everything: your cost, your latency, your fairness, your security, and how many players you can realistically support.

What's Actually Happening.

The Fundamental Problem: Shared State Needs an Owner.

At the heart of all multiplayer networking is a deceptively simple question: when two players disagree about the state of the world, who is right?

In L02 you learned that packets travel through a network and arrive out of order, late, or not at all. Two players pressing their fire buttons at the exact same millisecond may have those packets arrive in different orders at different destinations. Without an owner of the truth, the game world fractures into inconsistent copies.

A topology is the answer to "who owns the truth and how do messages flow between participants?" Each topology answers it differently, with different consequences.

Topology 1: Dedicated Server (Star Topology).

A dedicated server is a process running on a machine that no player sits at. It exists purely to run the game simulation. Every client sends their input to the server, the server processes it, and the server sends the resulting game state (or state deltas) back to every client.

The flow in concrete terms:
Player A presses the spacebar to jump.
A packet leaves Player A's machine.
The packet travels across the internet and arrives at the server.
The server applies the jump to its authoritative simulation.
The server sends the updated state to all connected clients.
Every client renders the new position.

The topology is a star. Every edge in the graph connects a client to the server. No client ever sends a packet directly to another client. This is the defining architectural property.

Bandwidth scaling: linear in player count.

If the server sends 10 KB/s of state updates to each client, and you have N clients, the server needs 10 no N KB/s of outbound bandwidth. Each client always needs the same 10 KB/s inbound regardless of how many other players exist (assuming the server is smart about only sending what each client needs). This is excellent scaling behavior: adding a 64th player costs you one more 10 KB/s stream from the server, not connections to 63 other players.

Latency: one hop, but everyone pays it.

Your input must travel to the server and the resulting state must travel back. This round trip is your effective input lag. A player in New York connecting to a server in Frankfurt pays roughly 80, 120 ms of raw round trip time before any processing. Techniques from L05 onward (client side prediction, lag compensation) exist specifically to hide this cost.

Crucially, everyone pays the same cost relative to the server's location. There is no host advantage.

Trust: high. The server validates every action. A client cannot tell the server "I teleported to the enemy base" and have it stick, because the server runs its own physics and checks whether the move was legal.

Cost: ongoing. Somebody has to pay for that machine (or cloud instances). For commercial games this cost is borne by the developer and priced into the game or subscription. For indie games, this is often the biggest ongoing operational expense.

Who uses this? Valorant, Counter Strike 2, League of Legends, Fortnite, Apex Legends, essentially every competitive game where cheating would destroy the experience.

Topology 2: Listen Server (Also Star, But a Player Is the Hub).

A listen server runs the server simulation inside the same process as one of the players. Player C is both playing the game and running the authoritative simulation. Everyone else connects to Player C.

The topology diagram looks identical to the dedicated server. It is still a star. The difference is entirely about who sits at the center.

The host advantage problem.

Player C's input never travels over a network. It goes from their keyboard to the simulation running in the same process, processed in microseconds. Every other player's input must traverse the internet to reach Player C's machine before it can be simulated.

In practical terms: in a fighting game, if you and the host both press attack at the same frame, your input arrives at the host's simulation 60, 80 ms late. The host's input was already processed. You lose the trade that you should have tied. This is not cheating, it is an architectural inevitability.

The host migration problem.

If Player C closes their laptop, the server dies. Every other player is disconnected. Games that use listen servers either accept this (the session just ends) or implement host migration, the ability to elect a new host and transfer state to them. Host migration is technically complex and rarely seamless; players typically experience a multi second freeze and sometimes get dropped entirely.

The trust problem.

Player C runs the authoritative simulation on hardware they control. With enough effort (memory editing, modified game client), Player C can manipulate the simulation. This is why listen servers are considered unacceptable for competitive play but perfectly fine for cooperative games where all players are friends.

The cost advantage.

The host pays with their own CPU and bandwidth, not yours. For small co op games where players trust each other, this is free hosting. Minecraft's "open to LAN" feature, early Call of Duty multiplayer, and Terraria's server are all listen server models. The developer pays nothing for hosting.

Who uses this? Minecraft (LAN/player hosted), many co op games targeting friend groups, early generation console shooters (Halo 2 matchmaking used listen servers), and any game where the developer wants zero server costs and the players trust each other.

Topology 3: Peer to Peer Mesh (Full Mesh).

In a full mesh, every participant maintains a direct connection to every other participant. If there are N players, there are N no (N − 1) / 2 total connections.

For 4 players: 6 connections.
For 8 players: 28 connections.
For 16 players: 120 connections.
For 64 players: 2,016 connections.

Bandwidth scaling: quadratic in player count.

Each player must send their state to every other player. If each player to player stream costs B bytes per second, each player's total outbound bandwidth is B no (N − 1). The total network traffic across all edges is B no N no (N − 1). This grows with the square of player count. It is catastrophically bad at scale.

At 4 players with 10 KB/s per stream, each player sends 30 KB/s out. Manageable for a residential connection.

At 16 players, each player sends 150 KB/s out. Getting uncomfortable.

At 64 players, each player sends 630 KB/s out, and the total traffic across all edges approaches 40 MB/s network wide. This is why you have never seen a 64 player full mesh game. It is not physically practical on typical consumer hardware and internet connections.

Latency: direct, but unequal.

If you and your friend are both in the same city, your messages travel directly between you with minimal latency. You do not pass through a distant server. For small friend groups in the same region, P2P latency can be excellent.

But if one player is in Tokyo and another is in São Paulo, every message between them travels the full geographic distance. There is no server in a neutral location to equalize things.

Authority without a server: the hard problem.

Without a designated authority, P2P games face the distributed consensus problem. Two players pressing fire at the same tick, whose shot lands? Common solutions:
Lockstep / deterministic simulation: Every player runs an identical simulation locally. Players exchange only inputs, not state. The simulation is deterministic, so everyone arrives at the same result from the same inputs. If every player's input for tick N is received before simulating tick N, everyone stays synchronized. This works beautifully for real time strategy games (StarCraft, Age of Empires). It breaks down badly when one player's connection is slow, because everyone must wait.
One peer acts as authority: Effectively a listen server. Not true full mesh.
Rollback netcode: Each player simulates forward using predicted inputs from others. When the real input arrives, the simulation rolls back to that point and re simulates forward. This is the modern standard for fighting games (Guilty Gear Strive, Street Fighter 6). It requires a deterministic simulation and works best with small player counts and low frequency state (two players with limited interaction).

Trust: low.

There is no central authority to validate anything. In a P2P game, any participant could send fabricated state to others. Anti cheat in P2P games is an arms race that developers generally lose, which is why competitive games do not use it.

Cost: zero infrastructure.

Players host themselves. The developer pays nothing for session hosting. This is the defining financial appeal.

NAT traversal: the hidden complexity.

Home routers use Network Address Translation (NAT). Your computer has a private IP address (like 192.168.1.5) that is invisible to the internet. Your router has one public IP that it shares across all devices in your home. When a packet arrives at your router addressed to its public IP, the router needs to know which device to forward it to.

For outbound connections this works automatically, your router tracks which device opened the connection. For inbound connections from a stranger (as in P2P), the router has no record and drops the packet.

This means two players behind NAT routers often cannot connect to each other directly without help. The solutions:
STUN (Session Traversal Utilities for NAT): A technique where both clients first contact a known public STUN server, which tells each client its public facing IP and port. Both clients then attempt to send packets to each other simultaneously ("hole punching"). This exploits the fact that most routers will allow inbound packets from an IP that the client has recently sent packets to. NAT hole punching works for many NAT types but fails on symmetric NAT, which is common in corporate and cellular networks.
TURN (Traversal Using Relays around NAT): When hole punching fails, a TURN relay server acts as a middleman. Both clients connect to the relay, and all traffic flows through it. This always works but introduces a server hop (adding latency) and costs bandwidth (the relay must forward everything). It is the fallback of last resort.
STUN + TURN together = ICE (Interactive Connectivity Establishment): The standard protocol that tries direct connection first, then hole punching, then relay. WebRTC uses ICE. Many game engines' P2P solutions use ICE under the hood.

The key insight: "P2P" does not mean "zero infrastructure." You still need STUN/TURN servers. You just need much less than a full game server, STUN/TURN relay traffic is much cheaper than running a game simulation.

The Partial Mesh and Relay Variants.

Real games often use hybrid approaches:

Relay server without simulation: The server routes packets between clients but does not run the game logic. Clients still do P2P style lockstep or rollback but use the relay for connectivity. This solves NAT traversal without dedicating a full simulation server. Nintendo Switch Online uses this approach for many games.

Zone based or region based dedicated servers: Large open world games split the world into zones. Each zone runs on its own server process. Players in the same zone communicate via that zone's server. Players in adjacent zones may communicate via separate server processes that talk to each other.

Client side authority for non critical state: A hybrid where the dedicated server is authoritative for combat and scoring, but clients are authoritative for cosmetic effects, voice chat routing, and other low stakes state. This reduces server load.

Bandwidth Scaling: The Numbers Side by Side.

Let us put concrete numbers on a hypothetical where each player generates 5 KB/s of meaningful game state.

The quadratic blowup in P2P is plain. Dedicated servers scale to player counts that would make P2P physically impossible.

Host Latency Advantage: Quantified.

In a listen server game, the host processes input at local speed. Other players pay their round trip time to the host and back. A few concrete examples:
Host in Dallas, Player B in Los Angeles: 30 ms RTT. In a 60 Hz game (16.7 ms per tick), Player B's inputs are processed roughly 2 ticks later than the host's.
Host in Dallas, Player C in London: 120 ms RTT. Player C's inputs are processed roughly 7 ticks later.

In a fast action game like a shooter, 7 ticks of latency is the difference between a headshot and a miss. In a slow co op dungeon crawler, it is imperceptible.

This is why the listen server model is acceptable for co op games and unacceptable for competitive ones.

Cost and Trust: A Decision Framework.

The Workflow (copy this).

When you are designing the networking architecture for a new multiplayer game, walk through these steps before writing any code:
Define your player count range. What is the minimum, typical, and maximum number of players in a single session? Be specific: "2, 8 players in co op" or "up to 100 players on a server".
Assess trust requirements. Is this a competitive game where cheating ruins the experience? Or a cooperative game among friends where trust is assumed? Competitive becomes dedicated server or at minimum server authoritative architecture. Cooperative friend group becomes listen server is viable.
Estimate your bandwidth budget. Rough calculate the per player state footprint at your target tick rate. Multiply across player count for each topology. Compare against realistic consumer upload speeds (typically 5, 50 Mbps for a home connection). Reject any topology where the numbers exceed plausible budgets.
Assess your cost tolerance. Do you have a budget for ongoing server costs? Are you indie with zero budget? Is this a commercial game with subscription revenue? Map your budget to the topology options.
Consider the player experience of failure. What happens when a player disconnects? For a listen server, does the session die? Is that acceptable for your game genre? For a dedicated server, does the server crash affect all sessions or just one?
Check NAT traversal requirements. For P2P or listen servers, players must be able to connect. Will your platform handle this (console platforms often abstract it via their own relay infrastructure)? Do you need to implement STUN/TURN/ICE? What is your fallback when hole punching fails?
Prototype the connection model before building game logic. Get two clients connected and exchanging heartbeat packets before you write a single line of gameplay code. Networking surprises discovered late are expensive.
Document your topology choice and the reasoning. Six months later you or a teammate will ask "why did we choose this?" Write it down now.

Produce the Artifact.

The lesson handle asks you to: draw client server, listen server, and full mesh P2P side by side, then for a 4 player co op game and a 64 player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.

Work through this on paper or in a text document. Do not skip to the answers, drawing forces you to internalize the structure.

Step 1: Draw the three topologies.

Draw three boxes side by side. In each box, draw circles for 4 players (label them A, B, C, D).
Client server: Draw a fifth circle in the center labeled SERVER. Draw lines from each player circle to SERVER only. No player to player lines.
Listen server: Draw the same structure, but label one player circle "C (host+server)" instead of using a separate SERVER circle.
Full mesh P2P: Draw lines between every pair of player circles. Count them: for 4 players that is 6 lines (AB, AC, AD, BC, BD, CD).

Step 2: Annotate each diagram.

For each topology, annotate:
Who holds authoritative state?
How many connections does each node maintain?
What happens if the hub/host disconnects?

Step 3: The 4 player co op game recommendation.

Write out your recommendation. It should look something like:
For a 4 player co op dungeon crawler, I recommend a listen server (or optionally a lightweight dedicated server if budget allows).
Bandwidth: At 4 players, the listen server topology costs the host roughly N−1 = 3 outbound streams. At a modest 10 KB/s per player of game state, the host needs 30 KB/s upload, well within any residential connection. P2P mesh would require 15 KB/s per player (3 streams no 5 KB/s each), which is similar in cost but adds the NAT traversal complexity for all four participants. A dedicated server is overkill and adds ongoing cost.
Cost: A listen server costs nothing to operate. The developer pays no hosting bill. For an indie co op game targeting friend groups, this is the pragmatic choice.
Trust: In a cooperative game where players are friends, host authority is acceptable. The host advantage problem exists (the host has zero local latency) but is not competitively exploited in a cooperative context. There is no adversarial incentive to cheat.
Failure mode: If the host disconnects, the session ends. This is acceptable for a small group co op game. Host migration could be added later if player feedback demands it.

Step 4: The 64 player shooter recommendation.
For a 64 player competitive shooter, I recommend dedicated servers.
Bandwidth: At 64 players, a full mesh P2P topology would require each player to maintain 63 outbound connections. Even at 5 KB/s per stream, that is 315 KB/s outbound per player, exceeding many residential upload limits and certainly unacceptable for mobile or older connections. The total network traffic across all edges exceeds 10 MB/s. A dedicated server requires only linear bandwidth: 64 no (inbound stream) on the server side, and one inbound stream per client. A server with 100 Mbps handles this trivially.
Cost: Dedicated servers cost money. For a 64 player game, you are looking at a server that can handle the CPU load of 64 client connections plus game simulation. This is a real operating expense, but it is the cost of running a competitive game at this scale. It is typically priced into the game or funded by a battle pass.
Trust: This is the decisive factor. In a competitive shooter, any player who can manipulate the authoritative simulation has an unbounded advantage. A dedicated server that the developer controls and that no player can touch is the only acceptable architecture. Wall hacks, aimbots, and similar cheats must be detected by server side validation or anti cheat processes the player cannot tamper with.
Host advantage: With a dedicated server, every player's input travels the same number of network hops (one, to the server). Players closer to the server geographically have lower latency, which is addressed by having servers in multiple regions, not by topology choice.
Failure mode: If one server instance crashes, 64 players lose their session. This is acceptable, the developer restarts the server or provisions new instances. Other sessions on other server instances are unaffected.

Self check questions:
Can you explain why P2P scales quadratically without looking at your notes?
Can you name two situations where a listen server is the better choice than a dedicated server?
Can you explain what NAT traversal is and why it matters for P2P but not for dedicated servers?
Can you name one game (real or hypothetical) that fits each topology?

If you can answer all four clearly from memory, you have owned Rung 3.

Pitfalls.
Assuming "P2P" means "no servers needed."
You always need infrastructure for NAT traversal (STUN/TURN). Pure P2P with no servers at all only works if all players are on the same LAN. The moment players are behind home routers on the internet, you need at least a STUN server. TURN relay costs scale with traffic. "P2P" means "no game simulation server," not "zero servers."
Fix: Budget for STUN/TURN relay infrastructure in any P2P design. Evaluate whether TURN relay costs at your peak concurrent user count actually come out cheaper than dedicated server costs.
Choosing topology based on vibes, not bandwidth math.
"We'll just do P2P because it's cheaper", without running the numbers. Teams discover mid development that their P2P design is asking players to upload 500 KB/s, which is unrealistic.
Fix: Before committing to a topology, estimate your per player state footprint at your target tick rate, multiply by player count, and check against realistic consumer connection limits. Do this math on day one, not month six.
Underestimating the host advantage problem in listen servers.
"We're making a chill co op game so it doesn't matter." It does not matter until one player is across the ocean from the host and suddenly everything feels laggy and unresponsive for them.
Fix: Be explicit about whether your game is co op only (host advantage is acceptable) or has any competitive elements (host advantage is unacceptable). If competitive, go dedicated server.
Forgetting about session persistence.
A listen server dies when the host leaves. Teams build elaborate session systems and realize at launch that when the host quits, the session cannot be saved or continued.
Fix: Decide explicitly whether session death on host disconnect is acceptable. If not, design host migration or use dedicated servers.
Conflating "dedicated server" with "authoritative server."
A dedicated server is a hosting topology. An authoritative server is a trust model. You can have a dedicated server that does no validation (just relays packets) or a listen server that is fully authoritative. They are related but distinct concepts.
Fix: When discussing your architecture, name both the topology (dedicated/listen/P2P) and the authority model (who validates what) separately.
Ignoring platform specific NAT behavior.
Corporate networks, mobile carrier NAT (CGNAT), and some residential ISPs use symmetric NAT, which breaks UDP hole punching entirely. TURN relays always work, but they add latency and cost.
Fix: Always implement TURN as a fallback in any P2P or listen server design, not just as an afterthought. Assume some percentage of your players will be behind symmetric NAT.
Choosing dedicated servers without planning regional coverage.
A dedicated server solves topology problems but creates a new one: if your server is in Virginia and your players are in Tokyo, they all pay 150+ ms round trip time. A topology choice is not the end of the latency problem.
Fix: Dedicated servers require a regional deployment strategy. Plan for at least 3, 4 regions at launch (North America, Europe, Asia Pacific minimum) for any game with a global audience.

Terms Used.
Dedicated server: A server process running on hardware that no player controls, hosting the authoritative game simulation. Players connect as clients only.
Listen server: A server process running inside one player's game client. That player is simultaneously the host (running the simulation) and a participant.
Client server: A topology where all participants connect to a central server. No direct client to client connections.
Peer to peer (P2P): A topology where participants connect directly to each other, without a central server for game logic.
Full mesh: A P2P topology where every participant is connected to every other participant. Connections scale as N no (N − 1) / 2.
Star topology: A network shape where all nodes connect to one central hub and to no other nodes directly. Both dedicated server and listen server models use star topology.
Host advantage: The latency benefit enjoyed by the player running a listen server, whose inputs are processed with zero network delay compared to all other players.
Host migration: The process of electing a new host when the current host disconnects from a listen server session, attempting to preserve session state.
NAT (Network Address Translation): A technique used by routers to allow many devices to share one public IP address. It creates barriers to inbound connections that P2P networking must overcome.
STUN (Session Traversal Utilities for NAT): A protocol that lets a client discover its public facing IP address and port, enabling hole punching between peers.
TURN (Traversal Using Relays around NAT): A protocol that uses a relay server as a middleman when direct P2P connection is impossible. Always works but adds a server hop.
ICE (Interactive Connectivity Establishment): A framework that combines STUN, TURN, and direct connection attempts into a single negotiation process, used by WebRTC and many game engines.
Hole punching: A NAT traversal technique where two clients simultaneously send packets to each other through their respective NAT routers, causing each router to open a temporary inbound rule.
Bandwidth scaling: How total network traffic grows as player count increases. Linear scaling (dedicated server) is far more sustainable than quadratic scaling (full mesh P2P).
Lockstep: A synchronization model where all players' inputs for a tick must be received before the tick is simulated. Everyone runs the same deterministic simulation. Common in RTS games.
Rollback netcode: A synchronization model where each client simulates forward using predicted inputs, then rolls back and re simulates when real inputs arrive. Common in fighting games.
Relay server: A server that forwards packets between clients without running the game simulation. Cheaper than a full game server, solves NAT traversal, adds one network hop.
CGNAT (Carrier Grade NAT): NAT applied by ISPs and mobile carriers across many subscribers sharing one public IP. Particularly hostile to UDP hole punching.
Session persistence: Whether a game session can survive a host or server failure without all players being disconnected.

Going Deeper.

Before moving to Rung 4, practice these:
Set up a minimal two process experiment on your local machine: one process acts as a "server" (listen on a port, receive messages, print them, echo back), one acts as a "client." Measure the round trip time. This is the mechanical foundation of everything above.
Look at the networking documentation for one game engine you use or are curious about (Unity's Netcode for GameObjects, Godot's MultiplayerAPI, Unreal's replication system). Find where they document their topology assumptions. Do they support dedicated servers? Listen servers? P2P? What does the engine push you toward by default?
Read about lockstep networking in the context of real time strategy games. GGPO (Good Game Peace Out) is the canonical open source rollback implementation for fighting games, reading its design document is time well spent even if you never write a fighting game.
Think through what happens to your bandwidth estimates if your game has a 64 player battle royale that narrows to 10 players, then 5, then 2 as players are eliminated. The bandwidth requirements change mid session. How does each topology handle this?

Bridging to Rung 4, The Authoritative Server:

You now understand where the game lives and how messages flow between participants. The next rung asks a sharper question: what does the server actually do with those messages?

Just accepting whatever clients send and broadcasting it is not enough. A client could claim it teleported, that it has infinite health, that it shot you before you had a chance to duck. The authoritative server does not just receive inputs, it validates them, runs a trusted simulation, and decides what is true regardless of what any client claims happened.

In L04 you will learn how the server maintains its simulation, what it means to "validate" an action, how lag compensation lets the server make fair decisions about events that happened in each client's subjective past, and why the client's view of the world is always an approximation of the server's truth. Everything from this lesson, especially the trust model, becomes the foundation for understanding why authority matters and how to implement it correctly.


Part 8. The Authoritative Server.

L04, Never Trust the Client: Authority and Game State.
The golden rule of networked games: The server is always right, and the client is always lying until proven otherwise.

Tier: Novice Lesson handle: Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round trip of input lag.

Intuition.

Picture a poker game run by a trusted dealer. You and your friends are seated around a table, but none of you keep your own score. You don't manage the deck. You don't decide when a hand is over. You don't get to tell the dealer "I actually had five aces." The dealer runs the game. The dealer knows the true state of every hand. You are allowed to make moves, to say "I raise", but the dealer decides whether your raise is legal and tells everyone what just happened.

Now imagine someone at that table tries to slip a card from their sleeve. The dealer catches it, ignores it, and the game continues as if it never happened. The cheat didn't work because the dealer never let the cheat's private claim become reality. The cheat needed the dealer's endorsement to matter, and the dealer refused to give it.

That's an authoritative server in a nutshell.

In multiplayer games, the server is the dealer. Every player sends their intentions, their inputs, to the server. The server decides whether those inputs are legal, runs the simulation, and broadcasts the true state of the world back to everyone. What lives on your local machine is just a display of what the server told you. The server's version is canon; yours is a suggestion.

This sounds obvious once you say it out loud. But it has cascading consequences for everything: how you structure your code, where you validate gameplay rules, how cheating becomes structurally impossible (or at least much harder), and, the painful part, exactly how much lag every player feels on every single button press.

What's Actually Happening.

The Trust Boundary.

Every networked system has a trust boundary: a line that separates the code you control from code you don't. On the internet, you never fully control what runs on another person's machine. A player could be running a modified version of your client that reports whatever position it wants, fires bullets from wherever it wants, or claims to have items it never earned.

In the early days of online games, many developers made a catastrophic mistake: they let the client own the game state. The client would say "I moved to this position" and the server would just relay that to other players. The result was that anyone with a simple hex editor could teleport, fly, or walk through walls. This design pattern had a name in the early modding community, it was called a "dumb server" or "relay server", and it made entire games unplayable due to cheating within weeks of launch.

The authoritative server pattern draws the trust boundary at the server itself. The client is treated as an untrusted input device. It can send button presses and mouse movements; it cannot dictate outcomes. The server is the only code that runs the authoritative simulation.

What "Authority" Actually Means.

Authority in this context means ownership of simulation truth. Whoever runs the authoritative simulation decides:
Where every character is located
How much health every player has
What items exist in the world
Whether a bullet hit its target
Whether a player's jump is legal given the game's physics rules
When the game ends

None of these decisions happen on the client. The client renders what it's told. If the client's local physics says "you landed the shot," that's just a local prediction, it doesn't become real until the server agrees.

This is why the phrase "never trust the client" exists. It isn't paranoia. It's a structural guarantee. If the server never accepts game state claims from the client, only input claims, then there is no mechanism by which a modified client can produce a different outcome. The cheat has nowhere to inject itself.

The Shape of the Naive Authoritative Loop.

Let's be concrete about the simplest possible authoritative system. Call it the "naive" model because it works and it's correct, but it has a severe latency problem we'll see clearly in a moment.

Here's what happens every game tick in the naive model:

On the client:
Poll the player's input devices (keyboard, mouse, gamepad).
Package that input into a message: "this frame, the player held W, held Space, and moved the mouse 12 pixels right."
Send that message to the server over the network.
Wait.
Receive a state update from the server.
Render the state the server sent.
Go to step 1.

On the server:
Receive input messages from all connected clients.
For each client's input, advance that client's character through one tick of simulation given those inputs.
Check for interactions between characters (collisions, hit detection, pickups).
Resolve the physics and game rules.
Package the resulting world state.
Send state updates back to every client.
Go to step 1.

This is a clean, correct model. The server is in charge of everything. The client is literally just a fancy keyboard attached to a remote computer.

The Full Round Trip Lag Problem.

Here is the painful arithmetic. When you press W to move forward:
Your input is captured locally. ( 0ms, this is instant on your machine)
Your input travels across the network to the server. (call this one way latency: L)
The server receives your input and runs a tick. (call this server processing: P, usually a fraction of a millisecond for simple logic)
The server sends the new state back to you. (another one way latency: L)
Your client receives the new state and renders it.

Total delay from button press to visible response: 2L + P, which is approximately 2L, your full round trip time (RTT).

On a local network, RTT might be 2ms, which is imperceptible. But the moment you're playing with someone across the country, RTT climbs to 60, 120ms. Playing against someone overseas? 150, 250ms or more. At 200ms RTT, every button press you make takes 200ms to appear on your screen. That's a fifth of a second. Your character feels like it's swimming through honey. Games with fast twitch action, first person shooters, fighting games, platformers, become fundamentally unplayable.

This is not a bug. The naive authoritative loop is working exactly as designed. The latency is the price of correctness. The question future rungs will answer is: how do we keep the correctness guarantee while eliminating the felt latency? (Spoiler: the answer involves client side prediction, but that's Rung 6's territory. For now, understand the problem clearly before you reach for the solution.)

Game State Ownership and Replication.

"Ownership" and "replication" are terms you'll hear constantly in game networking. Let's define them precisely.

Ownership refers to which machine gets to run the authoritative simulation for a given object. In a pure authoritative server model, the server owns everything: every player character, every NPC, every projectile, every pickup. No client owns any object, they only have read only copies.

Replication is the process of copying state from the authoritative owner to everyone else. The server replicates its world state to clients. The clients receive replicated copies they can read and render, but they cannot write back. Think of it like a Google Doc where only the server has edit permissions and everyone else has view only access.

In more sophisticated systems you'll encounter partial authority, a client might be authoritative over its own character's position (for low latency local movement), while the server is authoritative over game outcomes like health, damage, and objectives. But in the naive model, this split doesn't exist. The server owns everything, period.

This ownership model is the root of anti cheat in networked games. If a client never gets to write game state, a modified client can only lie about its inputs, and even those lies can be detected server side with sanity checks. Did that player claim to move 50 meters in one tick? That's physically impossible given the game's movement rules, discard the input, flag the account.

What the Server Actually Sends Back.

The server has a choice about how to communicate state to clients. Two main approaches:

Full state snapshots: Every tick, send the complete state of the world. Simple to implement, expensive in bandwidth. Fine for small games (a few players, simple world state), impractical for large ones.

Delta compression: Send only what changed since the last acknowledged state. More complex, the server needs to track what each client has already received and acknowledged, but drastically more efficient. This is what virtually all production games use.

In the naive model we're studying here, we'll assume full state snapshots for simplicity. Delta compression is an optimization, not a conceptual change to the authority model.

Authority as the Root of Anti Cheat.

It's worth dwelling on this because it's one of those ideas that feels obvious in retrospect but is easy to underestimate.

Every cheat in an online game is an attempt to inject false information into the game's simulation. The cheat's goal is always the same: make the game believe something is true that isn't. "I have infinite ammo." "I'm standing here, not there." "That bullet didn't hit me." "I have 9999 gold."

The authoritative server defeats all of these by construction:
Infinite ammo: The server tracks ammo server side. The client cannot write ammo values. It can only fire, and the server checks whether it has ammo before accepting the shot.
Position spoofing: The server runs the physics. It doesn't ask where the client thinks it is, it calculates where the client should be based on the inputs received.
Hit denial: Hit detection runs on the server. The client's local hit confirmation is cosmetic only.
Resource cheats: All resource values live on the server. The client never sends "I now have X gold", it only sends actions like "I want to sell this item."

No anti cheat software running on the client can provide these guarantees. Client side anti cheat (like kernel level rootkits that scan memory) is a cat and mouse game, cheaters reverse engineer it and build around it. Server side authority is structural, there's no surface area to attack, because the client was never given authority in the first place.

This doesn't mean authoritative servers make cheating impossible. Speed hacks that manipulate input timing, coordinated exploits, account sharing, and social manipulation all survive. But it eliminates the entire category of "modify local values to win," which historically covers the vast majority of cheating attempts.

The Workflow (copy this).

Use this sequence whenever you're sketching a new multiplayer feature or reviewing an existing one for correctness:
Identify what state matters for this feature. Health? Position? Inventory? Score? Write it down explicitly.
Ask: where does this state live? The answer should always be: on the server, in the authoritative simulation. If you find yourself thinking "I'll just let the client track this," stop and reconsider.
Identify what inputs drive changes to this state. Player presses attack? Picks up item? Timer expires? These are the only things clients should be able to send.
Write the server side validation for each input. For every input the server receives: is this legal given the current authoritative state? If not, reject it silently (or log it as suspicious).
Write the server side simulation step. Given legal inputs, advance the state. This is your ground truth.
Write the replication step. What subset of the new state does each client need? Send it.
Write the client side render step. The client receives state and displays it. No game logic here, only presentation.
Draw the round trip on paper. Input leaves client becomes arrives at server becomes state computed becomes state leaves server becomes arrives at client becomes render. Label each arrow with a latency cost. This makes the lag budget visible and concrete.

Produce the Artifact.

Your lesson handle: Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round trip of input lag.

Here is how to work through it:

Step 1, Write the client loop.

Start with the client. Think: what does the client do each frame?

Step 2, Write the server loop.

Now write the server. Think: what does it do each tick?

Step 3, Annotate the lag explicitly.

Now combine them into a timeline and mark the lag:

Step 4, Self check questions.

After writing this, ask yourself:
Where in the loop does the server validate inputs? (After receiving, before simulating.)
What happens to an invalid input? (It's rejected. The server state doesn't change for that client.)
If the client sends a lie ("I teleported to position X,Y"), where does the server catch it? (In isLegal, the server recalculates based on its own state, never blindly accepting claimed positions.)
Could a modified client make itself invincible by never sending the input to take damage? (No, damage is computed server side based on server side hit detection. The client doesn't send "I got hit", the server detects that independently.)

Pitfalls.

1. Letting the client send position instead of inputs.

A common beginner mistake is having the client say "I am now at position (50, 0, 30)" instead of "I pressed W for one frame." Position is an outcome, not an input. The server should never accept positions from clients, only the inputs that produce positions.

Fix: Audit every message your client sends. If any message contains a game state value (position, health, ammo, score), convert it to the input that caused that value to change. The server computes the resulting state.

2. Running game logic on both client and server independently, then comparing.

This sounds reasonable, let the server double check the client's work, but it introduces a synchronization nightmare. If the client and server use even slightly different physics constants or tick rates, they drift. Now you have two versions of the truth.

Fix: The server is the only simulation. The client does not run an independent game simulation in the naive model. It only renders what the server sends. (Client side prediction, which does run a local simulation, is a deliberate and carefully managed exception, see Rung 6.)

3. Sending inputs every render frame, not every simulation tick.

If your render loop runs at 144fps but your simulation tick runs at 64Hz, sending one input packet per render frame floods the server with redundant data and creates variable rate input streams.

Fix: Decouple your render loop from your network tick. Accumulate inputs over one simulation tick's worth of time, send once per tick, then render as fast as you want. This is the fixed timestep pattern and it's foundational to stable networked simulations.

4. Trusting the client's timestamp.

Some implementations let the client timestamp its own input packets to help the server order them. A cheating client can manipulate timestamps to replay old inputs, reorder events, or make the server process inputs out of sequence.

Fix: Use server assigned tick numbers, not client supplied timestamps. The server knows what tick it's on. If a client sends an input claiming tick 1000 when the server is on tick 950, the server should be suspicious.

5. Forgetting that "state" includes invisible game logic, not just visible positions.

New developers often replicate only what they can see, character positions, animations, and forget to replicate game rule state: whose turn it is, how much ammo a player has, whether a door is locked. Clients then make decisions based on stale or missing logical state.

Fix: Enumerate all state that any client needs to render correctly and make decisions about. Replicate all of it. When in doubt, replicate more.

6. Treating "server says so" as instant.

After the server sends a state update, that update takes L milliseconds to arrive. Meanwhile, the server has already moved on and is simulating more ticks. The state the client receives is always in the past.

Fix: Understand that in the naive model, clients always render stale state. Lag compensation and interpolation exist to hide this, but they don't eliminate it. Accept the lag budget; it will inform every optimization you make on higher rungs.

Terms Used.
Authoritative server: A server that runs the official, canonical game simulation. Its state is ground truth. Clients cannot override it.
Trust boundary: The line in a distributed system separating trusted code (server) from untrusted code (client). Inputs cross the boundary inward; state crosses outward.
Input: An action or intention sent from a client to the server, button presses, mouse movement, gamepad axes. Inputs are what clients are allowed to send; they are not game state claims.
Game state: The complete description of the game world at a moment in time, all character positions, health values, inventory contents, physics body velocities, etc.
Simulation tick: One discrete step of the game's physics and logic engine. The simulation advances in ticks, not continuously. Tick rate (e.g. 64Hz) determines how often per second the server advances the simulation.
Replication: The process of copying authoritative state from the server to clients so they can render it. Replicated state on the client is a read only copy.
Ownership: Which machine has authority over a given object's state. In the pure authoritative server model, the server owns everything.
Round trip time (RTT): The time for a message to travel from sender to receiver and back. The felt lag in the naive authoritative loop is approximately one RTT.
One way latency (L): Half of RTT. The time for a single message to travel from client to server (or vice versa).
Full state snapshot: A message containing the complete state of the game world at a given tick. Simple but bandwidth heavy.
Delta compression: Sending only the state that changed since the client's last acknowledged snapshot. More complex but far more efficient.
Relay server: An older pattern where the server merely forwards client messages to other clients without running an authoritative simulation. Maximally vulnerable to cheating.
Dumb client: A client that does no game logic, only sends inputs and renders server state. The extreme end of the client authority spectrum. The naive model uses a dumb client.
Anti cheat: Systems designed to detect or prevent cheating. Server authority provides structural anti cheat by removing the client's ability to dictate game outcomes. Software anti cheat (client side scanning) is a separate, complementary layer.
Input validation: Server side checks that evaluate whether a received input is legal given current game state. First line of defense against malicious clients.
Fixed timestep: A pattern where the simulation advances in uniform time increments regardless of render frame rate. Essential for reproducible, networked simulations.

Going Deeper.

Before moving to the next rung, make the naive loop feel real by implementing it. You don't need a game, a simple simulation is enough to feel the problem:
Build the loop: In any language, write a client process and a server process communicating over localhost UDP or TCP. The "game" can be one number: a counter that increments when the client sends "increment." Measure the actual round trip time. Feel the latency even on localhost (it will be sub millisecond there, but the structure is the same).
Add an artificial delay: Add a simulated 100ms one way latency using a sleep or a delay queue. Now push "increment" and watch how long it takes the counter to update. This is what a cross country player feels on every button press. Sit with that discomfort, it motivates every optimization that follows.
Experiment with invalid inputs: Have the server reject inputs above a certain rate (simulating a speed hack detection). Watch how the client's counter stays at the server's value even though the client tried to send more. That's authority in action.
Read about tick rate trade offs: Valve's Source engine historically ran servers at 64Hz for casual and 128Hz for competitive play. Higher tick rates mean lower latency and more accurate simulation, but proportionally higher CPU and bandwidth costs. Look up why competitive FPS players care so deeply about tick rate, it's a direct expression of the concepts in this lesson.
Explore how this plays out in real engines: Unity's Netcode for GameObjects, Unreal Engine's built in replication system, and Godot's high level multiplayer API all implement the authoritative server pattern (or allow you to configure it). Read their introductory architecture pages, you'll recognize every concept from this lesson.

You now understand why server authority exists, what it costs in latency, and how the simplest possible authoritative loop is structured. You can write the loop, annotate the lag budget, and explain why the client's local claims don't matter.

But here's the problem you haven't solved: not all game state needs to be synchronized the same way. A character's precise position needs to arrive at other players with sub 100ms freshness or the game feels broken. The current score of a match can lag by a full second with no perceptible harm. The visibility state of a distant enemy might not need to be sent to you at all, and in fact, sending it would reveal information a cheater could exploit. The naive model sends everything to everyone on every tick. That's wasteful, insecure, and doesn't scale past a handful of players.

Rung 5 is about solving exactly this: What To Synchronize, how to look at a piece of game state and decide who needs it, how often, and with what fidelity. That decision is where the engineering craft of game networking really begins.


Part 9. What To Synchronize.

L05, Input, State, and Snapshot Synchronization.
The question is not "how do I send data?" but "what data, and how much of it?": the three synchronization strategies sit on a spectrum of trust, bandwidth, and failure tolerance, and picking the wrong one costs you players.

Tier: Intermediate Lesson handle: Take one moving entity and show its sync three ways, as raw inputs, as full state snapshots, and as delta snapshots against a baseline, and compare the bytes on wire and failure modes of each.

Intuition.

Picture a busy kitchen where the head chef (the authoritative server from L04) is trying to keep three satellite kitchens (clients) all plating the same dish at the same time.

There are three strategies the head chef could use.

Strategy one: shout orders. "Add salt! Turn the heat to medium! Flip the fish!" The satellites follow the instructions in real time. If an instruction gets lost in the noise, if the "flip the fish" shout never arrives, one satellite serves raw fish while the others serve it cooked. The instructions are small and fast to transmit, but they carry no redundancy. This is input synchronization.

Strategy two: send a photo of the finished plate. Every few seconds the head chef photographs exactly what the dish looks like and faxes it to every satellite. The satellites throw away whatever they had and rebuild to match. Nothing gets "out of sync" permanently, the next photo resets everything. But every photo is large, and you're faxing full images even when 90% of the plate is identical to the last one. This is full state snapshot synchronization.

Strategy three: send a diff. "Since the last photo, I moved the garnish two centimetres left and changed the sauce to a darker colour." The satellites apply only the change on top of what they already have. Tiny packets, but if a satellite's copy of the "last photo" has drifted, if an earlier diff was dropped, the patch lands in the wrong place and the plate is now a mess. This is delta snapshot synchronization.

Every real multiplayer game is somewhere on this spectrum, often using a mix of all three depending on the entity type, the network conditions, and how tolerant the gameplay is of brief inconsistency. The rest of this lesson unpacks each strategy until you can reach for the right one by instinct.

What's Actually Happening.

The Simulation Loop and Fixed Timestep.

Before you can understand what to synchronize, you need a firm grip on when the simulation advances. Most authoritative server games run a fixed simulation step, also called a fixed tick, on the server. Every tick, the server:
Reads all pending inputs from all connected clients.
Advances the world by exactly one tick duration (say, 16 ms for a 60 tick server, or 20 ms for a 50 tick server).
Resolves physics, applies game rules, updates entity positions, resolves combat.
Optionally sends updates to clients.

The tick rate and the send rate are distinct knobs. A server might simulate at 64 ticks per second but only send snapshots at 20 Hz to save bandwidth. Clients interpolate between received snapshots to fill the gaps (that is the subject of a later rung). For now, the key insight is: the server owns time. The server's tick counter is the ground truth. Every piece of data the server produces is implicitly stamped with the tick it was produced on, and that stamp is what lets clients reconstruct a coherent timeline.

The fixed timestep matters because it makes the simulation deterministic given the same inputs. If you advance the world by a variable deltaTime each frame, two runs of the same inputs produce subtly different results due to floating point accumulation, a problem that compounds over many ticks. With a fixed step, the same sequence of inputs produces the exact same positions, velocities, and collision outcomes every time, on every machine. That property is what makes input synchronization possible at all.

Strategy 1: Input Synchronization.

What Gets Sent.

In input synchronization (sometimes called lockstep in its purest form, or input replication in looser forms), each client sends its raw player commands to the server rather than the desired outcome. The server does not send positions or velocities back; it sends processed results, but the conceptual model starts with: "send what the player pressed, not what happened."

A typical input packet for a single tick might look like this:

That is roughly 8, 10 bytes per tick per client. At 64 ticks per second, that is about 640 bytes/second upstream per player, a tiny budget.

Because packets can be lost, clients typically bundle the last two or three inputs into every packet. If the most recent packet is dropped, the server still recovers the input from the next packet's redundant copy. This is called input redundancy and is a standard practice in every shipping first person or action game.

How the Server Handles It.

The server collects inputs, runs the fixed step, and the authoritative result is whatever the simulation produces. It then broadcasts that result to the other clients so they can see what happened to remote players. Each client runs the same simulation locally for their own character (prediction, covered in L06), but for remote entities the client waits for the server's authoritative output.

What Can Go Wrong.

If the client's input arrives late (high latency or packet loss), the server either:
Waits for it, which introduces latency for everyone else, or
Extrapolates, reuses the last known input, then re simulates if the real input arrives later (rollback). Rollback is covered in L07.

The deeper failure mode: input sync is only safe when all clients have deterministic, identical simulations. If one client runs a slightly different physics step, perhaps due to a floating point difference between CPU architectures, or a frame rate that subtly changes the integration, the simulations diverge, and no amount of input sharing can fix it without forcing everyone to re simulate from a state snapshot. This is why real time action games rarely use pure lockstep; they pair input sync with frequent state corrections.

Strategy 2: Full State Snapshot Synchronization.

What Gets Sent.

Here the server, on every send interval, packages the complete state of every entity that clients need to know about and ships it. No inference required. No simulation on the client side beyond rendering.

A full snapshot for a single moving entity might include:

That is roughly 38 bytes per entity per snapshot. If you have 64 entities and send 20 snapshots per second, that is 64 no 38 no 20 = about 49 kilobytes per second downstream, before any other overhead. For a shooter with 100 players, the raw numbers balloon rapidly.

The Advantage.

Full snapshots are catastrophe tolerant. Drop ten packets in a row? The eleventh packet fully reconstructs the world. There is no accumulated error, no divergence to detect and correct, and no shared simulation state. Clients are essentially thin renderers: receive state, interpolate for smoothness, display. This architecture is much simpler to implement correctly, and it is the right choice for:
Games with large numbers of loosely coupled entities (MMOs, battle royales with 100+ players where most are far away).
Entities the client does not need to simulate locally, trees blowing in the wind, distant NPCs, visual effects.
Systems where you cannot trust the client to run any simulation (anti cheat sensitive state).

What Can Go Wrong.

The obvious problem is bandwidth. The less obvious problem is that full snapshots include irrelevant entities. A player at the north end of the map does not need the state of every entity at the south end. You need area of interest filtering (sometimes called relevancy or interest management) to cull which entities each client receives snapshots for. Without it, you are paying to synchronize things nobody can see.

The other failure mode is the "snapshot pop." If a client interpolates between two snapshots and the entity teleported (say, a server correction moved it 5 metres), the visual result is a jarring jump. Smoothing these corrections is a presentation problem, not a synchronization problem, but the frequency of full state snapshotting affects how large those jumps can be.

Strategy 3: Delta Snapshot Synchronization.

The Core Idea.

Delta compression starts from the observation that most entity state does not change between snapshots. A player standing still has the same position on every tick. Why send those four floats 20 times a second?

In delta snapshot synchronization, the server maintains a baseline, a snapshot the client has definitely received and acknowledged. When the server computes a new snapshot, it diffs it against the baseline and sends only the fields that changed. The client applies the delta on top of its local copy of the baseline.

The mechanism in practice:
Server produces snapshot S at tick T.
Server knows the client acknowledged baseline B at tick T 12.
Server computes (conceptually, in practice, per field comparison).
Server sends a packet containing.
Client looks up its local copy of baseline B, applies the delta, and arrives at S.

The "changed fields bitmap" is often as small as 1, 2 bytes for an entity with 10, 15 fields, most of which did not change. A player standing still might need only 3, 4 bytes instead of 38.

Serialization Details.

A practical delta compressed entity packet uses a field presence bitmask followed only by the values of set bits:

If only position changed, the packet is instead of 38. If nothing changed, the packet may be omitted entirely (the client simply holds the last known state).

This is conceptually how Valve's Source engine (used in Counter Strike 2, Team Fortress 2, and their predecessors) works, and it is what Unreal Engine's replication system does under the hood when you mark properties with. The engine tracks what each client has acknowledged and only sends changes.

Quantization.

A further compression step: most game values do not need the full 32 bit float range. A position in a 1 km no 1 km world with millimetre precision needs about 20 bits. Yaw rotation from 0, 360 degrees with 0.1 degree precision fits in 12 bits. Reducing float32 fields to smaller integer representations, called quantization, can cut an entity's wire footprint by 50% or more. The tradeoff is you must define fixed ranges and precisions upfront and ensure both sides agree on the encoding.

What Can Go Wrong.

The critical failure mode in delta compression is a baseline mismatch. If the client never received baseline B (it was dropped by the network), and the server sends a delta against B, the client applies the delta to the wrong base. The result is garbage state, the entity appears in the wrong place, with wrong health, doing the wrong animation.

There are two standard defences:
Acknowledgement based baseline selection. The server only uses baselines the client has explicitly acknowledged (via ACK packets). If the client has not ACK'd anything in a while, the server falls back to sending a full snapshot.
Periodic full snapshots. Every N seconds, or whenever the server detects the client is out of sync, it sends a complete, uncompressed snapshot to reset the baseline. This is the safety valve.

The other failure mode is baseline lag. If the client's acknowledgement takes 100 ms to reach the server (50 ms each way), the server is always computing deltas against a baseline that is 100 ms old. In fast moving scenarios, more fields will have changed since that old baseline, which reduces compression effectiveness. Delta compression works best on stable, slow moving state; it degrades gracefully to near full snapshot cost when everything is changing fast.

Tick Rate vs. Send Rate vs. Render Rate.

These three rates are often confused. Let's be precise:
Tick rate (or simulation rate): how many times per second the server advances the authoritative simulation. Common values: 20 Hz (casual games, MMOs), 60, 64 Hz (competitive shooters), 128 Hz (pro CS2 servers). Higher tick rates give finer grained collision resolution and more accurate hit registration.
Send rate (or update rate, snapshot rate): how many times per second the server sends state updates to a given client. Always ≤ tick rate. Sending at the full tick rate is expensive; most games send at 20, 30 Hz and let clients interpolate. Some games allow players to configure their update rate (old Source engine "cl updaterate" and "sv maxupdaterate" settings).
Render rate (or frame rate): how many times per second the client draws a frame. Entirely client side. A client can render at 144 FPS while receiving server updates at 20 Hz; it interpolates between the last two received snapshots to produce the in between frames.

The gaps between send rate and render rate are filled by interpolation (or extrapolation for the local player). You do not need to understand interpolation yet, that is L06 and L07 territory, but you need to know that the send rate is a deliberate design decision, not something you set to "as fast as possible."

Eventual Consistency of Replicated State.

The phrase "eventual consistency" comes from distributed systems, and it applies to game networking in a precise way: at any given moment, clients may hold stale or incorrect entity state, but given enough time without further changes, all clients will converge to the same correct state as the server.

The key word is "eventually." In practice, "eventually" means "within one or two snapshot intervals," which at 20 Hz is 50, 100 ms. That is imperceptible for background entities. For the player's own character, 100 ms of stale state is very perceptible, which is why we predict the local player's state and only apply corrections from the server, rather than waiting for server snapshots to arrive. But for remote entities, other players, NPCs, physics objects, clients typically accept a little staleness in exchange for simplicity.

Understanding eventual consistency helps you reason about edge cases:
An entity is killed on the server. Clients might continue rendering it alive for one snapshot interval. That is expected and acceptable.
Two clients briefly see a projectile in different positions. As snapshots arrive, both converge to the server's authoritative position. That is expected and acceptable.
A client's baseline diverges dramatically (long packet loss). The server detects the divergence and sends a full snapshot. State is repaired. That is the safety valve working correctly.

Eventual consistency does NOT mean "it doesn't matter if state is wrong temporarily." It means you design your game's feedback systems, visual effects, audio cues, game rule consequences, to be based on authoritative server state, not transient client side state. A kill should be confirmed by the server, not by a client seeing a zero health value that might be corrected.

The Workflow (copy this).

Use this procedure every time you are designing the sync strategy for a new entity type or feature:
Classify the entity. Is it player controlled (needs low latency, prediction friendly), AI controlled (server driven, moderate latency acceptable), or purely cosmetic (no game logic consequence)?
List every piece of state the entity has. Position, velocity, rotation, health, ammo, animation state, status effects, inventory, everything. Write it out explicitly.
Estimate the per field change frequency. Position changes every tick (high). Health changes rarely (low). Animation state changes several times per second (medium).
Calculate full snapshot cost. Sum field sizes no send rate no entity count. If this fits in your bandwidth budget, full snapshots may be fine. Budget for the worst case (everyone moving, all fields dirty).
Estimate delta snapshot savings. For fields that change rarely, delta compression can cut their contribution near zero. Calculate the expected bytes when only the high frequency fields are dirty.
Decide on the sync strategy per entity type:
High frequency, player controlled, anti cheat sensitive becomes input sync + state correction.
Many entities, mostly static becomes delta snapshots.
Cosmetic or fire and forget becomes events/RPCs (no state at all, just a one shot message).
Define the baseline acknowledgement protocol. Decide how the client acknowledges received snapshots, how the server tracks the last acknowledged baseline per client, and what triggers a full snapshot reset.
Implement serialization for your smallest unit of state. Write a function that serializes a single entity to bytes. Test it with known inputs and check the byte output is what you expect.
Add a test harness that simulates packet loss. Randomly drop 10, 20% of packets between your server and client in a local test environment. Verify that state eventually corrects itself and does not diverge permanently.
Measure actual bytes on wire under realistic load. Do not trust your theoretical estimates; capture actual traffic with a tool like Wireshark or your engine's built in network profiler. Compare to your budget.

Produce the Artifact.

The lesson handle asks you to take one moving entity and demonstrate all three sync strategies. Here is a precise, repeatable exercise.

Setup: Define a single entity, a player character, with the following state:

Total: 30 bytes of raw state.

Representation 1: Raw Input Synchronization

At tick 412, the player is pressing "forward" and "fire," with no movement on the vertical axis. Their input packet contains:

Wire size: approximately 8, 9 bytes for this tick.

With redundancy (last 3 ticks bundled), you send 24, 27 bytes per packet.

Failure mode: if this packet is lost and the redundant copy in the next packet is also lost, the server processes tick 412 with the previous tick's input (forward, no fire). The bullet never fires. When this happens, no client sees the discrepancy immediately, it only becomes apparent through game consequences (the enemy does not die). The server's simulation diverged from what the player intended. There is no automatic recovery; the missed input is gone.

Representation 2: Full State Snapshot

At tick 412, the server packages the complete entity state:

Wire size: 34 bytes for this entity (plus packet framing overhead).

For a game with 20 entities and a 20 Hz send rate: 20 no 34 no 20 = 13,600 bytes/second downstream per client.

Failure mode: if this packet is dropped, the client renders the entity at its position from the previous snapshot (one interval stale, at 20 Hz that is 50 ms old). The next snapshot fully corrects it. No divergence. The cost is a 50 ms position error that self heals automatically.

Representation 3: Delta Snapshot Against a Baseline

The baseline is the full snapshot sent at tick 400. Since tick 400, the entity has moved (position and velocity changed) but has not changed health or animation state.

The delta packet:

Wire size: 23 bytes, a 32% reduction compared to the full snapshot, and the savings grow as more fields stay stable.

With quantization (12 bit position at 0.1 unit precision, 10 bit velocity at 0.01 unit precision), position + velocity could be packed into 10 bytes instead of 24, bringing the delta to under 15 bytes for a moving entity.

Failure mode: if this packet is received but the client never received the baseline at tick 400 (it was dropped and not retransmitted), the client applies the delta against whatever baseline it does have, say, tick 390. The position update lands 10 ticks' worth of stale. The entity appears to teleport. The server detects the acknowledgement gap and schedules a full snapshot reset. The client corrects on the next full snapshot, but there is a visible glitch in between.

The Comparison Table

Pitfalls.
Conflating tick rate with send rate. Teams build a 60 tick server and send 60 snapshots per second without thinking about it, burning bandwidth unnecessarily.
Fix: Set tick rate to what gameplay accuracy requires; set send rate to the minimum that lets clients interpolate smoothly (typically 20, 30 Hz). Profile before assuming more is better.
Sending the entire world state to every client. In a battle royale with 100 players, each client receives positions for 99 remote players, including the 80 who are 2 km away and invisible.
Fix: Implement area of interest filtering early. Only send entities within a client's visibility radius or frustum. This alone can cut downstream bandwidth by 80% in large world games.
Forgetting to acknowledge baselines in delta compression. Teams implement delta snapshots but never implement the client to server ACK for which snapshot was received. The server picks an arbitrary baseline, often one the client never got.
Fix: The client must echo back the latest snapshot tick it has successfully reconstructed, and the server must use only acknowledged ticks as baselines. This is non negotiable for delta compression to work.
Using floating point state directly without quantization. Floats transmit more precision than the game needs and more bytes than the wire can afford. They also introduce subtle cross platform representation issues.
Fix: Quantize all values to the minimum precision the game requires. Define min/max ranges upfront and document them alongside the serialization code. Test encoding/decoding round trips for edge cases.
Not testing packet loss. The sync strategy looks correct on a perfect loopback connection and breaks badly over a real network.
Fix: Add configurable artificial packet loss (5, 20%), reordering, and latency to your local test environment from day one. Run all sync integration tests with loss enabled.
Treating the local player's entity the same as remote entities. The local player cannot wait for a server snapshot, that would feel like rubber banding. Applying snapshot sync to the local player without prediction produces unplayable latency.
Fix: The local player's entity is always an exception. Predict locally (L06), receive server corrections, reconcile. Remote entities use snapshots. These are fundamentally different pipelines.
Sending unreliable inputs for actions that must not be lost. A "fire" input dropped in transit means the player pressed fire and nothing happened, the worst feel in a shooter.
Fix: Bundle the last N inputs in every packet so each input is effectively sent N times. For truly critical one shot events (level up, item use), send them on a reliable channel and handle deduplication with sequence numbers.
Ignoring serialization versioning. The client and server end up running slightly different code versions during a rolling update, and the field layout no longer matches.
Fix: Include a protocol version handshake at connection time and reject mismatched clients. Keep a serialization changelog alongside the struct definitions.

Terms Used.
Input synchronization: A sync strategy where clients send player commands (inputs) to the server, and the server simulates the outcome. Clients do not receive state snapshots for entities they simulate locally.
State synchronization: The general practice of distributing the authoritative state of entities to all clients that need to render them.
Snapshot synchronization: A sync strategy where the server periodically packages the complete or partial state of entities and sends it to clients.
Full snapshot: A snapshot containing every field of every relevant entity, regardless of whether the field changed since the last update.
Delta snapshot: A snapshot containing only the fields that changed since a known baseline snapshot.
Baseline: A previously sent full snapshot that both server and client agree the client has received. Used as the reference point for computing deltas.
Tick rate: The frequency at which the authoritative server advances the simulation. Measured in Hz (ticks per second).
Send rate (update rate): The frequency at which the server sends state updates to clients. Always ≤ tick rate.
Fixed simulation step: Advancing the simulation by a fixed, predetermined duration each tick rather than a variable elapsed time. Required for determinism.
Serialization: The process of converting in memory game state (structs, objects) into a flat byte sequence suitable for transmission over a network.
Quantization: Reducing a floating point value to a smaller integer representation by defining a fixed range and precision. Reduces bytes on wire at the cost of some precision.
Field presence bitmask: A bitmask in a delta packet where each bit indicates whether the corresponding field is included in the packet.
Input redundancy: Bundling the last N tick inputs into each packet so that a dropped packet can be recovered from a subsequent packet's redundant copy.
Area of interest filtering (relevancy): Server side logic that determines which entities are relevant to a given client and omits irrelevant entities from that client's updates.
Eventual consistency: The property that all replicas (clients) will converge to the correct state given sufficient time without further changes, even if they are temporarily stale or incorrect.
Baseline mismatch: An error condition where a client applies a delta against a baseline it never correctly received, producing garbage state.
Baseline acknowledgement: A message from client to server confirming which snapshot tick the client has successfully received and can use as a delta baseline.
Determinism: The property of a simulation that produces identical output given identical input, regardless of when or on what hardware it runs. Required for input sync strategies.

Going Deeper.

Before moving to the next rung, practice these exercises to solidify your grip on synchronization:

Exercise 1, Wire cost audit. Take a game you play regularly (or any open source game project) and estimate its theoretical downstream bandwidth per client using the techniques in this lesson. Count entities, estimate field sizes, look up or guess the send rate, and compute full snapshot cost vs. delta cost. Then open the network profiler (if available) or use Wireshark and compare your estimate to reality.

Exercise 2, Implement the three representations. Write a small standalone program (language does not matter) that defines a player entity struct, implements three serializers (raw input, full snapshot, delta snapshot against a hardcoded baseline), and prints the byte output of each. Feed the same entity state into all three and compare sizes.

Exercise 3, Simulate baseline mismatch. In your delta implementation, artificially corrupt the client's baseline (change one field before applying a delta) and observe the result. Then implement a full snapshot reset that repairs it. This hands on experience with divergence is worth more than reading about it.

Exercise 4, Add quantization. Extend your full snapshot serializer to quantize position (1 cm precision over 1 km range) and rotation (0.1 degree precision). Compare the compressed size to the raw float version.

For deeper reading, Glenn Fiedler's "Game Networking" series (archived at gafferongames.com) remains the best freely available treatment of these mechanics, covering the physics of packet loss, clock synchronization, and snapshot interpolation in rigorous but accessible depth. Valve's developer wiki entries on Source engine networking describe real world delta compression at production scale. Unreal Engine's online documentation on the replication system shows how these concepts map to a commercial engine's APIs.

You now know what to put in those packets. But there is a player who needs to feel instant even though their inputs take 50, 150 ms to reach the server and come back as authoritative state. The next rung answers that: how do you make the local player feel lag free without lying to them about where they actually are? That is L06, Predicting the Local Player, where client side prediction goes from "nice idea" to "precise, correctable simulation running in parallel with the server."


Part 10. Predicting The Local Player.

L06, Client Side Prediction and Server Reconciliation.
The world does not wait for permission: apply every input immediately on the local machine, then quietly fix any mistakes when the server writes back.

Tier: Intermediate Lesson handle: Trace a single mispredicted move end to end: stamp inputs with sequence numbers, apply locally at once, and when the authoritative state arrives, snap to it and replay the still pending inputs, then show where rubber banding appears.

Intuition.

Imagine you are writing a letter to a friend who lives overseas. You want to know what they are going to say before their reply arrives, so you write both sides of the conversation in your head, act on your imagined reply, and carry on with your day. When the real letter arrives, you check whether your imagined reply matched. If it did, great, nothing changes. If it did not, you have to mentally rewind, re read from where you went wrong, and catch your internal model up to reality.

That is exactly what client side prediction does for a player's own character.

Without prediction, every time you press a key you would have to wait a full round trip, your input travels to the server, the server ticks, the result travels back, before your character moves. At 80 ms of round trip latency that is less than a tenth of a second, which sounds small, but it makes controls feel thick and unresponsive. Competitive players feel latency differences at around 20, 30 ms. An 80 ms delay on your own character is effectively unplayable for any game that demands quick reactions.

With prediction, you treat your local simulation as a rough draft. The authoritative server is the final editor. Every input you send is also applied locally at the moment you send it, so movement feels instant. The server processes the same input (usually a few frames later, after it arrives over the network), produces its authoritative result, and sends that result back. Your client compares the authoritative state to what it predicted. If they match, wonderful. If they do not, maybe a collision happened on the server that your client missed, or another player pushed you, you correct silently and re simulate any inputs that have not yet been acknowledged.

Done well, prediction is invisible. Done badly, it produces the symptom everyone has seen: rubber banding, where your character snaps backward or lurches in an unexpected direction. Understanding why rubber banding happens, and how to eliminate it, is the whole point of this lesson.

What's Actually Happening.

The timeline of a single input.

Picture three actors: your keyboard, your client, and the server. They live on separate clocks and are connected by a pipe that takes some time to traverse in each direction.

At frame F on your client, you press "move forward." Five things happen, nearly simultaneously from your perspective:
Your client records the input in a pending input buffer tagged with a sequence number, call it seq=42.
Your client applies that input to the local game state right now, at frame F. Your character steps forward.
Your client sends a packet to the server containing: seq=42, timestamp, and the exact input (move forward, held for this fraction of a second).
Some frames pass. Nothing special happens locally, you keep pressing keys, each one gets a new sequence number and is applied locally.
About half a round trip later, the server receives seq=42. It validates it (is this input physically plausible? is it too old to matter?) and applies it to the authoritative simulation. It then sends back a snapshot containing: seq ack=42 (the last input it processed for you), your authoritative position, velocity, and health.

When your client receives that snapshot, you are now at frame F+delta, where delta is the round trip time in frames. The snapshot describes where you were when the server processed seq=42. You must now figure out where you should be right now given that past truth, because you have sent, and applied locally, inputs 43, 44, 45, 46. up to whatever the current sequence number is.

The client keeps predicting ahead while the seq ack is in flight, then replays only the inputs the server has not yet acknowledged.

The pending input buffer in detail.

The pending input buffer is a simple ordered list of every input you have sent but not yet had acknowledged by the server. In pseudocode it looks like this:

Each frame you:
Sample the input device.
Assign the next sequence number.
Apply the input to your local state, producing a new predicted state.
Store in the buffer.
Send the input (with seq and dt) to the server.

The predictedState field is what you predicted the world would look like after this input was fully processed. You keep it around specifically for reconciliation.

Reconciliation: what happens when the server writes back.

When a snapshot arrives tagged with, your client knows: "The server has processed all of my inputs up to and including seq=42. The authoritative state it is reporting is the truth for that moment."

The reconciliation algorithm:
Discard all pending input buffer entries with seq ≤ 42. The server has already acknowledged them. You do not need them anymore.
Snap your simulation state to the authoritative state contained in the snapshot. Do not blend or interpolate, literally overwrite your position, velocity, and other authoritative fields with the server's values.
Replay every remaining entry in the pending input buffer (seq 43, 44, 45, 46.) in order, re running the physics step for each one using the same dt and input data that was originally used.
The result of the last replay step is your new predicted state for "right now."

If everything went perfectly, no collisions the server saw that you missed, no other player interference, identical physics, the replayed state after step 3 will exactly match what you were already showing on screen. The snap is invisible because the correction is zero.

If something differed, the server applied a force you did not predict, you walked into a wall your client had not yet loaded, or floating point rounding diverged, the replayed state will differ from what you were showing. That difference is a misprediction. The correction is applied, and your character appears to jump or snap.

Why mispredictions happen.

Mispredictions are almost always caused by one of these:

Missing information. Your client does not know about the other player who shoved you because that event packet has not arrived yet. The server did; you did not.

Divergent physics. If your client and server run physics at slightly different rates, or use floating point in subtly different ways, determinism breaks down. After many frames, tiny errors accumulate into visible corrections.

Server side events. Damage, knockback, forced teleports, speed changes, anything the server applies to you that your client cannot anticipate produces a misprediction on the next reconciliation.

Lag in your own input pipeline. If you apply input to the local state in one place but the buffer records it slightly differently, the replay will not reproduce the original result.

Missing or wrong input. Network reorder or drop can cause the server to process inputs in a different order or skip one. Most servers handle this with a merge/extrapolation strategy, but the authoritative state it sends back will reflect whatever it actually did.

Rubber banding: the visible artifact of blunt correction.

Rubber banding is what happens when the correction in step 2 above is large and you snap immediately to the authoritative position without any smoothing. Your character teleports backward (or sideways, or forward) and then the replay pulls it to where it should be, but the player already saw the snap.

The name comes from the feeling: you run forward, and then a rubber band attached to your starting position snaps you back.

It is tempting to blame rubber banding purely on high latency, but that is only half the story. High latency makes mispredictions larger. But even at moderate latency, bad prediction (not accounting for a common physics interaction) or aggressive correction (no error smoothing) produces rubber banding.

The other cause of rubber banding is server side anti cheat that deliberately corrects clients who appear to be moving faster than physically possible. If a cheater is sending modified inputs, the server rejects them and sends back a corrected position. The correction appears as rubber banding to the cheater. For legitimate players, if the anti cheat is too aggressive or the thresholds are wrong, legitimate fast movement (e.g., slide jumping, rocket jumps, abilities that grant velocity) gets incorrectly detected and corrected, producing rubber banding for innocent players.

Prediction error smoothing.

Instead of snapping immediately to the corrected position, most production games blend the correction over a short window, typically between 100 ms and 300 ms. There are two common approaches:

Position smoothing (visual layer only). Keep two representations: the simulation position (authoritative + replayed) and the rendered position. After a correction, move the rendered position toward the simulation position at some fixed speed or with exponential decay. The simulation is always correct; only the camera follows with a slight lag. This is the simplest and most common approach.

State blending. Interpolate the entire predicted state toward the corrected and replayed state. More complex, but works for velocity and rotation too, not just position.

The danger of smoothing is that it can make the game feel sluggish if the smoothing window is too long, or can leave the visual character noticeably out of sync with hitboxes if the simulation and render positions diverge. For shooter games, hitboxes must match the visual character closely enough that shots feel fair. A smoothing window over about 150 ms starts to introduce visible desynchronization between the character the player aims at and the hitbox the server uses for hit detection.

A common pattern in production: use a small threshold. If the misprediction error is below, say, 5 cm, smooth it out. If it is larger, snap immediately. The rationale: small errors are likely physics drift and can be hidden; large errors mean something real happened on the server (you got hit, you were blocked) and smoothing would look worse than snapping.

Input buffering on the server.

The server is not passively waiting. It runs at its own tick rate, typically 20 Hz to 128 Hz depending on the game, and processes inputs from all clients each tick. Because inputs arrive over a network that has variable delay, the server needs to handle inputs that arrive:
On time: process normally.
Early (the client is running ahead of the server's expectation of this client): buffer them until the right tick.
Late (the input's timestamp predates the current server tick): either apply with a late penalty, extrapolate, or discard, depending on game design.

Most competitive games run a server side input buffer of 1, 3 ticks. If the client's input arrives within that window, it gets processed without penalty. Outside that window, the server either rolls forward (applies input late) or extrapolates the player's state.

How the server handles late or missing inputs directly affects what authoritative state it sends back, which in turn determines how often and how severely clients mispredicted.

The sequence number as the synchronization anchor.

The sequence number is the key that unlocks reconciliation. Without it, the client cannot know which pending inputs the server has processed. It would have to guess based on timestamps, which is unreliable.

With sequence numbers:
The client sends seq with every input.
The server echoes seq ack (the highest seq it has processed) in every state update.
The client uses seq ack to know exactly which pending inputs are now stale.

One subtlety: the server might process multiple inputs per state update (e.g., if the client sends 30 inputs per second and the server ticks at 20 Hz, the server processes 1, 2 inputs per tick). The seq ack only needs to carry the highest processed sequence number; the client infers that everything below it is also acknowledged.

Sequence numbers should be unsigned integers that wrap around. A 16 bit sequence number wraps at 65535. A 32 bit number is large enough that wrapping is not a practical concern in a single session.

When prediction should be skipped.

Not everything should be predicted. Prediction is appropriate for:
The local player's position, velocity, and rotation
The local player's ability cooldowns and resource counts (with server authority on actual use)
Simple projectiles fired by the local player

Prediction is inappropriate or risky for:
Other players (handled by interpolation, covered in L07)
Items, pickups, and shared resources (too much conflict risk, let the server decide and accept the latency)
Physics objects that interact with other players (divergence is almost guaranteed)
Abilities with complex server side logic (damage, status effects, interrupts)

The rule of thumb: predict things that are entirely under the local player's control and that follow deterministic physics. Defer to the server for anything that depends on information the client does not have.

The Workflow (copy this).

Here is the complete client side prediction and reconciliation loop you implement once and re use for every tick:

Each client frame:
Sample inputs (keyboard, mouse, gamepad).
Increment the local sequence counter.
Run the physics step: apply the input to the current predicted state, producing a new predicted state. This might mean calling your movement function, your jump logic, your collision resolver, whatever constitutes a simulation step.
Store in the pending input buffer (append to end).
Send a packet to the server. (You do not send the predicted state, the server does not care what you predicted.)
Render from the current predicted state.

When a state update packet arrives from the server (may happen mid frame or between frames):
Read seq ack from the packet.
Remove all entries from the pending input buffer where.
Read the authoritative state from the packet (position, velocity, health, etc.).
Overwrite your simulation state with the authoritative values.
Replay every remaining pending input buffer entry in order: for each entry, run the same physics step you ran originally, using entry.dt and entry.inputData.
After replaying all pending inputs, your simulation state is your best prediction of "now."
Check the error between your pre correction predicted position and the post correction position.
If error threshold: smoothly blend the visual position toward the simulation position over N frames.
If error = threshold: snap the visual position to the simulation position immediately (or snap and play a visual effect to mask it).

Capacity management:
Cap the pending input buffer at some maximum (e.g., 120 entries at 60 Hz client = 2 seconds of inputs). If the server has not acknowledged inputs older than 2 seconds, something is deeply wrong with the connection; discard the oldest entries.
Use a ring buffer or deque rather than a plain list for efficient front removal.

Produce the Artifact.

Work through the lesson handle step by step. You should be able to narrate this without notes before moving to L07.

Setup:

Imagine a top down 2D game with simple WASD movement. The server ticks at 20 Hz (once every 50 ms). The client runs at 60 Hz. Round trip latency is 100 ms, so the server processes your input about 50 ms after you send it, and you receive the acknowledgment about 50 ms after that, roughly 100 ms total, or about 6 client frames.

Step 1: Stamping inputs with sequence numbers.

You press W at client frame 100. You assign seq=100 and apply the step locally: your character moves from (0, 0) to (0, 1). You store in the buffer and send it.

Frames 101 through 105 pass. You hold W each frame. The buffer now contains entries 100, 105. Your predicted position is (0, 6).

Step 2: The server receives seq=100 (and probably 101, 103 by now).

The server processes seq=100 at its tick. But on the server, there is a wall at y=3 that your client did not know about (it arrived in the level data update packet that is still in flight). The server moves your character from (0, 0) toward (0, 1) but stops at (0, 3), it hit the wall. The server sends back.

Step 3: Reconciliation on the client.

Your client receives this packet at frame 106 (roughly). You:
Remove buffer entries 100, 101, 102, 103 (seq ≤ 103). Remaining buffer: entries 104 and 105.
Snap simulation state to (0, 3).
Replay entry 104 (W key, dt=0.0167s): the client side physics now knows about the wall (that level data packet has arrived by now), so the step resolves to (0, 3), still stuck against the wall.
Replay entry 105 (W key, dt=0.0167s): same result, (0, 3).
Post replay simulation position: (0, 3).

Your predicted position before reconciliation was (0, 6). Your post reconciliation position is (0, 3). The error is 3 units, quite large.

Step 4: Where rubber banding appears.

If you snap immediately: the player sees their character teleport from (0, 6) back to (0, 3). That is rubber banding. The character had run forward and then snapped back.

If you smooth: over the next 6 frames, the rendered character glides from (0, 6) toward (0, 3). The player sees a slight backward drift rather than a snap. This is still a misprediction, but it is less jarring.

The root cause was not bad prediction technique, it was missing information (the wall). The fix for this specific case is to ensure level geometry is loaded before the player can interact with it, not to change the prediction algorithm.

Step 5: Tracing the still pending inputs.

After reconciliation at frame 106, the buffer still has entry 106 (the new input sampled at frame 106) being added to it right now. The server has not yet seen anything past seq=103. Inputs 104, 105, and 106 are pending. The replay in step 3 above applies them all, so the client's current predicted state already incorporates those unacknowledged inputs. When the server eventually acknowledges 104, 105, and 106 (via the next state update), reconciliation will run again, but this time the predicted and authoritative states should match (both are stuck at the wall), so no visible correction happens.

Self check questions:
What would happen if you forgot to replay pending inputs after snapping to the authoritative state?
What sequence number should you use if the client briefly has no inputs this frame (player is idle)?
If the server sends state updates every 50 ms but the client runs at 60 Hz, how many pending inputs does the client typically hold in the buffer at any moment?

Pitfalls.

1. Not keeping the predicted state per buffer entry.

Some implementations store only the input and replay the entire buffer from a stored base state each time a reconciliation packet arrives. This works but becomes expensive as latency increases, replaying 120 frames of physics every 50 ms adds up.

Fix: Store the predicted state per entry. During reconciliation, you only need to replay the pending inputs that remain after discarding acknowledged ones. Keep the replay window small by acknowledging inputs frequently.

2. Replaying at the wrong delta time.

During reconciliation replay, some code accidentally uses the current frame's dt instead of the original dt stored with each pending input. This means the replay does not reproduce the original physics step, causing divergence even when there was no server side correction.

Fix: Always replay each pending input using the dt that was recorded when that input was originally applied, not the current frame's dt.

3. Applying prediction to things that should not be predicted.

A common beginner mistake: predicting the pickup of an item (gold coin, health pack, ammo) before the server confirms it. If two players race for the same item, one client predicts a pickup, shows the resource increase, and then the server says the other player got it. The correction looks like resources being removed from the player, which feels like a bug.

Fix: Do not predict shared or contested resources. Show them as "pending" until the server confirms, or simply do not predict them at all and accept the 100 ms delay on pickups.

4. Not capping the pending input buffer.

In the event of a severely degraded connection, the buffer can grow unbounded. This means each reconciliation replays thousands of inputs, which takes significant CPU time and can cause the game to stutter.

Fix: Cap the buffer at a reasonable maximum, 1, 2 seconds of inputs. If the buffer is full, drop the oldest unacknowledged entries and accept that reconciliation will be imperfect for that window.

5. Snapping when you should smooth, and smoothing when you should snap.

Smoothing all corrections hides physics drift nicely, but it also hides real gameplay events (you got hit, you teleported). Players feel cheated if they are obviously flung backward but the smooth correction makes it look like they drifted backward over half a second.

Fix: Use a threshold. Small errors (sub centimeter in a human scale game, sub unit in whatever your coordinate system uses) get smoothed. Large errors snap. Tune the threshold based on playtest feedback.

6. Forgetting to send inputs when the player is idle.

Some implementations stop sending input packets when no keys are pressed. This seems efficient, but it means the server stops getting seq increments, and its seq ack values stagnate. When you press a key again and the server sends a new seq ack, the client may discard too many pending inputs because the acknowledged range jumped unexpectedly.

Fix: Either send "no op" inputs every frame (input packet with zero movement), or use a different mechanism (timestamp ranges) to track acknowledgment. Sending no ops is simpler and ensures the server's clock of your inputs keeps ticking.

7. Conflating simulation state and render state.

If you smooth corrections by moving the visual representation, make sure hitboxes, collision, and game logic use the simulation position, not the visual position. Players will aim at the visual character; if the hitbox is at the simulation position (meters away during a large correction), shots that look like hits will miss on the server.

Fix: Keep visual smoothing as a pure rendering concern. Game logic always uses simulation state. Tune the smoothing window to keep visual and simulation positions close enough that the discrepancy is imperceptible.

8. Using wall clock time instead of frame delta time for replays.

If you try to replay pending inputs by querying the system clock rather than the stored dt, you will get different results if replays happen at different times. Physics replay must be deterministic: same input, same dt, same result.

Fix: Store dt with each pending input and use it verbatim during replay.

Terms Used.
Client side prediction: Applying the local player's inputs to the local simulation immediately, without waiting for server confirmation, to eliminate the feel of input latency.
Server reconciliation: The process of correcting the client's predicted state when the authoritative server state arrives and differs from what was predicted.
Input sequence number (seq): A monotonically increasing integer assigned to each input packet. Used by the server to acknowledge which inputs it has processed, and by the client to know which pending inputs are still outstanding.
Pending input buffer: A client side ordered list of inputs that have been sent to the server but not yet acknowledged. Used to replay inputs during reconciliation.
Replay / re simulation: Running the physics step again for each pending input, in order, on top of the freshly received authoritative state, to produce an up to date predicted state.
Misprediction: A situation where the client's predicted state after replay differs from what was being shown before reconciliation, indicating the server applied a different result than the client predicted.
Authoritative state: The server's definitive version of game state. In a server authoritative architecture, the server always wins when its state conflicts with a client's prediction.
Authoritative correction: The act of overwriting the local predicted state with the server's authoritative state as part of reconciliation.
Rubber banding: The visible symptom of a large, unsmoothed misprediction correction, the player's character appears to snap or teleport, often backward, when the server's authoritative state is applied.
Prediction error smoothing: A technique for hiding small corrections by blending the visual position toward the corrected simulation position over several frames, rather than snapping immediately.
seq ack: The highest sequence number the server has processed for a given client, echoed in state updates so the client knows which pending inputs to discard.
Snapshot: A server sent packet containing authoritative game state for a specific point in time, typically including seq ack for the receiving client.
Deterministic physics: A physics simulation that produces exactly the same result given the same initial state, input, and delta time, a prerequisite for reliable replay.
Input buffer (server side): A small queue of recent client inputs the server holds to handle minor jitter, ensuring inputs that arrive slightly out of order or slightly late can still be processed at the right tick.
No op input: An input packet containing zero movement or neutral input, sent to keep the sequence counter and acknowledgment pipeline alive even when the player is idle.

Going Deeper.

Practice exercises before moving on:
Implement the pending input buffer, reconciliation loop, and replay for a simple 2D or 3D character controller in whatever environment you have available. Even a local loopback test with an artificial 100 ms delay is enough to see the system working.
Deliberately break determinism: change the physics step on the client slightly (add a tiny random nudge). Watch the corrections accumulate. Then remove the nudge and watch reconciliation become invisible again. This builds intuition for why deterministic physics matters.
Introduce a simulated wall on the server that the client does not know about. Watch rubber banding occur. Then add error smoothing and watch it become subtle. Tune the threshold until the difference between "smoothed out" and "teleport corrected" feels natural.
Read about how specific games handle this. Valve's 2001 paper "Latency Compensating Methods in Client/Server In game Protocol Design and Optimization" (available publicly) is the canonical reference. It covers prediction, reconciliation, and lag compensation in Source Engine games. Gabriel Gambetta's blog series "Fast Paced Multiplayer" walks through the same ideas with interactive browser demos, highly recommended for visual learners.
Look at how Overwatch's ECS and tick rate design interacts with prediction. Blizzard's GDC 2017 talk "Overwatch Gameplay Architecture and Netcode" covers their approach to deterministic simulation at scale. It is dense but rewarding.

Bridging to L07:

You have now mastered predicting the local player. The local player is special: you have the inputs, you can replay them, and you have the server's authoritative snapshots to anchor every correction. Other players are a fundamentally different problem. You do not have their inputs. You cannot predict what they will do. And you cannot replay anything for them.

The classic solution is interpolation: instead of showing other players at the server authoritative position right now, you render them slightly in the past, typically one or two snapshot intervals behind the latest data, and smoothly interpolate between the positions contained in consecutive snapshots. This introduces a small, fixed visual delay for other players, but eliminates jitter and avoids the need for prediction at all. L07 will show you how to build the snapshot buffer that makes this possible, why the interpolation delay is a deliberate and controllable design parameter, and how that delay interacts with hit registration (lag compensation) in games where you shoot at other players.


Part 11. Smoothing The Other Players.

L07, Entity Interpolation and Extrapolation.
Two clocks, one screen: your predicted self lives in the present while every other player you see is a ghost from the recent past, and that split is not a bug, it is the design.

Tier: Advanced Lesson handle: Diagram a client buffering snapshots and rendering remote players a fixed delay in the past, then show on the same timeline why the local predicted self and the interpolated others occupy different moments in time.

Intuition.

Picture a live sports broadcast. The camera captures the action, the signal travels through a chain of encoders, satellites, and cables, and the image appears on your screen. Even for a "live" feed, there is always a buffer, a few seconds of delay that the broadcaster introduces deliberately to absorb the irregular timing of the signal and guarantee smooth playback. If they tried to show every frame the instant it arrived, the screen would stutter whenever a packet was late. The buffer is not a flaw; it is the mechanism that makes smooth video possible.

Entity interpolation is exactly that buffer, applied to game state instead of video frames.

The server sends a new snapshot of the world, the positions and states of every player, roughly once per tick. In a competitive game running at 20 server ticks per second, that is one snapshot every 50 milliseconds. Your monitor refreshes at 60, 144, or 240 times per second. Those two rates are unrelated, and snapshots arrive with irregular timing on top of that. If your renderer tried to jump directly from snapshot to snapshot, remote players would visibly snap and stutter at 20 times per second no matter how fast your frame rate was.

The solution is to buffer several snapshots and then render remote players from a point slightly in the past, always between two known snapshots, so you can smoothly interpolate between them. The price you pay is that remote players are always slightly behind real time. On most networks, that offset is 50 to 150 milliseconds. That sounds small, but it has real consequences for shooting and collision that we will explore in detail.

Now pair that picture with what you learned in L06. Your own character does not use this buffer at all. You apply inputs immediately and simulate your own physics locally, so you exist at approximately "now." The result is two distinct timelines running simultaneously on the same screen: your predicted self in the present, and everyone else rendered from the past. Understanding why those timelines must be different, and what breaks if you try to collapse them, is the entire intellectual payload of this lesson.

What's Actually Happening.

Snapshots and Why They Arrive Unevenly.

The server runs a fixed rate simulation loop. Every tick it reads all queued inputs, advances physics, resolves collisions, and then broadcasts a snapshot of the resulting world state. In principle, snapshots should arrive at the client with perfectly regular spacing.

In practice they do not, for two reasons. First, the network does not guarantee uniform delivery timing. A packet sent every 50ms might arrive at 52ms, then 47ms, then 61ms, then 43ms, that irregular spread is called jitter, and it is unavoidable on real networks. Second, packets can arrive out of order or not at all, requiring the client to either drop the late arrival or reorder its buffer.

If you rendered directly from each snapshot the moment it arrived, the effective frame rate of remote entities would vary frame to frame in proportion to jitter. At 20 ticks per second with 10ms of jitter, entities would lurch noticeably with every update.

The Snapshot Buffer.

The fix is a time stamped ring buffer. Every incoming snapshot is tagged with the server time at which it was generated (not the time it arrived) and inserted into the buffer in order. The client then maintains a render cursor, a timestamp that advances in lockstep with wall clock time, but is offset backward by the interpolation delay.

At each rendered frame, instead of asking "what is the latest snapshot?" the renderer asks "what was the world state at time?" The buffer finds the two snapshots that bracket that query time, one before it, one after it, and linearly interpolates between them. As long as the buffer is deep enough and the delay is long enough, there will always be two snapshots available, and the interpolated state will be smooth regardless of how jittery the underlying arrival pattern was.

Here is the essential pseudocode for a minimal buffer:

The buffer itself is usually a deque or ring of fixed maximum size, you only need to keep the last two to four seconds of snapshots, and in practice the working set is just two or three frames at any time.

Choosing the Interpolation Delay.

The interpolation delay must be large enough that the buffer almost never runs dry, but small enough that remote players do not feel detached from reality.

A useful heuristic: measure the rolling standard deviation of inter arrival intervals on the client, and set the delay to at least two to three server tick durations above the jitter baseline. At 50ms tick intervals with 15ms of jitter one standard deviation, a delay of 100ms gives comfortable margin. At 50ms ticks with 30ms jitter, you might need 150ms.

Common values in shipped games:
Competitive shooters (20 Hz servers): 50, 100ms delay. This is tight; bursts of packet loss may force brief extrapolation.
Casual or co op games (10, 20 Hz): 100, 200ms. Smooth and stable, and the audience cares less about the latency gap.
Source engine default: 100ms, requiring at least two snapshots ahead of the render point. These two variables are the reason Source's network model was written about so extensively.

Some engines implement adaptive buffering: they watch the buffer depth and shrink the delay when the buffer is consistently full (good network conditions) and expand it when the buffer runs low (degrading conditions). Adaptive buffering reduces latency in favorable conditions but can cause subtle rendering rhythm changes as the delay shifts.

The Two Timelines in Detail.

This is the conceptual centerpiece of the lesson, and it is worth slowing down here.

Timeline A, The local player, living in the predicted present

You learned in L06 that client side prediction means your inputs are applied immediately to a local simulation. When you press W, your character starts moving right now, without waiting for the server to confirm. Your local render shows your character at approximately now, modulo a few milliseconds of processing.

The server is running the same simulation with a slight lag. When its authoritative state arrives and disagrees with your prediction, you reconcile silently. The net result: for all practical purposes, you see yourself at the present moment.

Timeline B, Remote players, rendered in the interpolated past

Remote players are rendered at. On a 100ms delay they are displayed at the position they were in 100ms ago. There is nothing you can do about this: you do not have their present moment position, because the server snapshot containing it has not arrived yet. The interpolation delay is the minimum window you need to guarantee two snapshots are in hand.

The gap between the timelines

Suppose your ping to the server is 50ms each way (100ms round trip) and your interpolation delay is 100ms. When you pull a trigger, here is what happens:
Your input fires at time T. Your client sends it to the server.
The server receives it at roughly T + 50ms and processes it.
The server responds with a hit confirmation at T + 100ms (round trip).
The enemy player you were aiming at was rendered on your screen at T 100ms (interpolation delay).

So there is a 200ms gap between where the enemy appeared on your screen when you fired and where they were when the server processed your shot. Without any compensation, bullets that look on target will miss because the server sees the enemy 200ms ahead of where you were aiming.

This gap is why lag compensation exists, and you will study it in detail in L08. For now, the key insight is: the two timeline architecture is not a mistake. It is the correct tradeoff for smooth rendering, and its side effects are managed at the server rather than by eliminating the gap.

Why You Cannot Just Predict Remote Players.

The natural question is: if prediction works so well for the local player, why not predict remote players too? Eliminate the delay, run them at the present, and be done with it.

The reason comes down to information. For your own character, you have perfect information about your inputs the moment you generate them. Your local simulation can reproduce your exact trajectory because it has the same inputs as the authoritative server.

For remote players, you have no input data until a snapshot arrives. You know where they were. You do not know what they pressed after the last snapshot. Any forward projection is a guess based on their last known velocity, dead reckoning, and it breaks the moment they change direction, stop, or jump.

When a misprediction of a remote player is corrected, the entity visibly snaps or blurs to its true position. There is nowhere to hide that correction the way you hide self prediction corrections behind animation blending and the fact that the player is focused on their own hands, not their feet. For enemies and teammates the player is actively watching, a snap is disorienting.

Interpolation trades temporal delay for visual smoothness. For entities you do not control, that is unambiguously the right tradeoff.

What Happens When the Buffer Runs Dry: Extrapolation and Dead Reckoning.

Even with a sensible interpolation delay, the buffer can sometimes run dry, a burst of packet loss, a temporary route change, a spike in jitter. You are at render time T and there is no snapshot ahead of T in the buffer. You have two choices: freeze or extrapolate.

Freezing is safe. You hold the entity at its last known position. It looks like a lag spike, a brief stutter, which is accurate, because that is exactly what happened. For short gaps (one or two missing snapshots) freezing is often the right call, because the gap will self heal as soon as the next snapshot arrives.

Extrapolation means projecting forward from the last known state using the entity's velocity and possibly acceleration:

This is called dead reckoning, borrowed from navigation. A ship's navigator without GPS can estimate position by integrating known heading and speed forward in time. It works until the ship turns.

Extrapolation can cover gaps of 50, 100ms reasonably well for entities that are moving in straight lines. It fails badly for entities that stop, turn sharply, or jump, the extrapolated ghost will drift away from the true position and then snap back when the next snapshot arrives. This snap is more jarring than a freeze, because the entity visibly moved somewhere wrong before correcting.

Most production implementations extrapolate for no more than one or two missed snapshots and freeze after that, because the inaccuracy of dead reckoning compounds rapidly.

Overshoot and Convergence Blending.

When a real snapshot arrives after a period of extrapolation, the entity's extrapolated position may be far from its actual position. Snapping instantly is a teleport. Instead, you blend.

Convergence blending (also called smoothing or error correction) is the process of steering from the stale extrapolated position toward the authoritative position over a short window, typically 100, 200ms:

This is structurally identical to the reconciliation blending you learned in L06 for self prediction, just applied to a different entity. The blend duration is a tuning parameter: too short and the correction is still visibly abrupt; too long and the entity looks sluggish to catch up after network hiccups.

Some engines use ease curves (smooth step, cubic) rather than linear lerp for the blend to make the convergence look more natural, the entity glides into position rather than advancing at constant speed.

Rotation: Why You Need Slerp, Not Lerp.

Linear interpolation of Euler angles (raw yaw/pitch/roll values) produces the wrong result for rotation. If an entity turns 180 degrees between two snapshots, lerping the angles at alpha=0.5 might give you 90 degrees or might give you a wild artifact depending on how the angles wrap. Lerping components of a rotation matrix is even worse, you get shear and scale distortion.

The correct tool is slerp, spherical linear interpolation, applied to quaternions. Slerp maintains constant angular velocity along the shortest arc between two orientations, which is exactly what smooth rotation looks like:

All mainstream game engines expose quaternion slerp as a built in. In Unity it is Quaternion.Slerp. In Unreal it is. In Godot it is Quaternion.slerp. The details differ but the operation is the same everywhere.

Render Time vs Simulation Time: The Architecture.

In a well structured multiplayer client, the simulation system and the rendering system operate on separate clocks:
Simulation time drives your local physics and prediction. It advances at the server tick rate and is the clock used to replay unconfirmed inputs during reconciliation. It should be as close to the server's authoritative clock as your round trip measurement allows.
Render time is simply. It advances at the display refresh rate, completely decoupled from tick rate.

Remote entity queries always use render time. Local entity queries (for your own character) use simulation time. This decoupling is what allows the two timelines to coexist without confusion.

The rendering layer should never directly index into the snapshot buffer using wall clock now. It should always pass render time. This is such a common source of bugs that it is worth stating as a rule: if you are in a render function and you touch the snapshot buffer, double check that you subtracted the interpolation delay.

Clock Synchronization.

For render time and interpolation to work correctly, the server timestamps embedded in snapshots must be translatable to the client's local clock. This requires clock synchronization at connection time.

The standard approach is analogous to the Network Time Protocol. The client sends a timestamp to the server, the server echoes it back with a server timestamp, and the client measures the round trip time. Assuming symmetric latency:

With this offset, the client can convert any server timestamp to local time. The measurement should be repeated periodically and filtered (median of several samples) to account for jitter. Without accurate clock sync, the interpolation alpha can be wildly wrong, you might be interpolating between snapshots that are far apart in time as if they were adjacent, producing stuttery or smeared motion.

Engine Specific Notes.

Unity (Netcode for GameObjects, FishNet, Mirror):
NGO's NetworkTransform component handles snapshot buffering internally. FishNet's NetworkTransform exposes buffer size and interpolation settings per object. Mirror's newer network transforms support interpolation with configurable delay. In all cases you can observe the buffer depth via debug visualizations in editor mode. The core academic model is identical to what this lesson describes; the engine wraps it in inspector configurable components.

Unreal Engine:
Unreal handles remote proxy smoothing inside UCharacterMovementComponent. The component maintains separate smooth position and smooth rotation for the proxy, blending toward the replicated position over time. Key CVars include p.NetEnableMoveSmoothingThreshold and component properties like NetworkSimulatedSmoothNetUpdateTime. The proxy path is distinct from the locally controlled path, which is exactly the two timeline model, locally controlled characters use prediction, remote proxies use smooth blending of replicated state.

Godot 4:
Godot's MultiplayerSynchronizer synchronizes named properties at a configurable interval. For smooth remote entity rendering, the community pattern is to track a buffer of recent pairs in physics process and sample from it at a delayed render time in process. The physics/render separation in Godot's process model maps naturally onto the simulation/render time separation this lesson describes.

Source Engine (historical reference):
Valve's 2001 Gamasutra article "Latency Compensating Methods in Client/Server In game Protocol Design and Optimization" remains the clearest public description of entity interpolation as applied to a shipped game. Source exposes cl interp (the delay in seconds) and cl interp ratio (minimum snapshots ahead of render point). The system is widely analyzed and worth reading as a concrete reference even though the engine itself is old.

The Workflow (copy this).

Follow this sequence when implementing entity interpolation from scratch:
Establish clock sync at connection. Measure round trip time, compute clock offset, apply it to all incoming server timestamps. Verify by logging raw server timestamps and locally translated timestamps side by side, they should advance in lockstep.
Build the snapshot buffer. Create a sorted collection keyed by server timestamp. Add snapshots as they arrive. Implement that returns an interpolated state by finding the two bracketing snapshots.
Compute render time every frame. Pass this to the snapshot buffer query, never raw wall clock.
Implement lerp for position, slerp for rotation. Test with a fast rotating object; linear angle interpolation will show artifacts that slerp eliminates.
Implement the extrapolation fallback. When get state at has no forward snapshot, project from the latest snapshot using the entity's last known velocity. Limit extrapolation to a configurable maximum (start with two tick intervals).
Implement convergence blending. When a real snapshot arrives after extrapolation, do not snap. Blend from the extrapolated position to the true position over 150ms.
Tune the interpolation delay. Start with two server tick intervals (100ms at 20Hz). Lower it gradually while watching for buffer underruns in your logging. Set your target to "lowest delay that keeps underrun rate below 1% under normal network conditions."
Verify the two timeline separation. Log or visualize the render time for a remote entity and the simulation time for the local entity on the same axis. Confirm they differ by approximately your interpolation delay. If they are the same, something has gone wrong, you are probably rendering everything at the same time.
Test under simulated jitter. Most network simulation tools let you add artificial latency variance. Run at 30ms jitter and observe whether the buffer depth holds. Run at 60ms jitter and observe extrapolation engaging.
Integrate with your animation system. Interpolated position and rotation must feed into the animation state machine or blend tree. Velocity (derived from the position delta between frames) should drive locomotion blend weights. Without this, interpolated entities will slide or snap through animations.

Produce the Artifact.

Draw a horizontal timeline with time increasing to the right. Mark specific clock values, for example, T=0 at the left margin, T=400ms at the right. Use two horizontal tracks, one above the other, to separate the two entities you are diagramming.

Track 1: Server snapshots for a remote player.

Mark vertical tick marks at S1 (T=0), S2 (T=50), S3 (T=100), S4 (T=150), S5 (T=200) representing five server snapshots arriving at the client with their server timestamps.

Because of jitter, draw the actual arrival times slightly offset from the server timestamps: S1 arrives at T=12, S2 at T=63, S3 at T=98, S4 at T=171, S5 at T=211. Mark these as small circles above the track, slightly displaced from the ideal tick marks, to show the irregular arrival pattern.

The snapshot buffer window.

Draw a shaded horizontal band between T=100 and T=200 on Track 1. Label it "Buffer window." This represents the snapshots currently held in the buffer at the moment the client's wall clock reads T=200.

The render cursor.

Draw a vertical dashed line descending from the top of the diagram at T=100 (which is T wall=200 minus interpolation delay=100). Label this line "Render time T render = 100ms." This is the query point passed to get state at.

Draw a small segment between S2 and S3 on Track 1 and label the interpolation: "alpha = (100 50) / (100 50) = 1.0. wait." Redo it clearly: "alpha = (T render S2.time) / (S3.time S2.time) = (100 50) / (100 50) = 1.0", which would mean exactly at S3. Adjust your example: put T render at 75ms (interpolating halfway between S2=50 and S3=100), label "alpha = 0.5," and draw the rendered position as a midpoint between S2 and S3 on a position axis below the time axis. This makes the interpolation visually concrete.

Track 2: The local player.

Draw a separate horizontal track below Track 1, labeled "Local player (client side prediction)."

On this track, mark a series of prediction steps at every frame (they should be much denser than the server ticks, perhaps every 7ms for a 144Hz display). Draw a smooth curve through them advancing forward.

At T wall=200ms, draw a prominent dot on Track 2 labeled "Local player at T render = 200ms (present)."

The gap arrow.

Now draw a horizontal double headed arrow between the remote player's render cursor (T=100ms) and the local player's present dot (T=200ms). Label this arrow "Interpolation delay = 100ms, the gap between the two timelines."

Optionally, extend the diagram by adding a third event: a bullet fired at T wall=200ms. Annotate: "Bullet fires here on client" at T=200ms. Annotate: "Server processes shot at T wall 250ms" (50ms outbound latency). Annotate: "Enemy was at this position when you fired" with a marker on Track 1 at T render=100ms. Show that these are different positions with a small displacement on the position axis. Label the whole thing "Why lag compensation is needed", teeing up L08.

Self check questions:
Can you explain verbally why the interpolation delay must be at least one server tick interval?
If you removed the interpolation delay entirely and rendered remote players from the latest snapshot, what would the visual result be?
On your diagram, if the interpolation delay were increased to 200ms, where would the remote player's render cursor move? What happens to the gap arrow?
Where on your diagram would extrapolation engage if S3 were lost (never arrived)?

Pitfalls.
Interpolation delay shorter than jitter variance. If packets regularly arrive 60ms late but your interpolation delay is 50ms, the buffer will run dry constantly and extrapolation will be your default path, not your fallback.
Fix: Measure jitter on the actual network before choosing a delay. Start high (two to three tick intervals) and reduce only after profiling real underrun frequency.
Snapping to the corrected position after extrapolation. When the next real snapshot arrives and the extrapolated position was wrong, snapping the entity there creates a visible teleport.
Fix: Always use convergence blending. Store the extrapolated position at correction time as correction start, store the true position as correction target, and blend over 100, 200ms.
Using linear interpolation for rotation. Lerping Euler angles produces non linear arcs, gimbal lock artifacts, and incorrect behavior near angle wraparound (e.g., interpolating between 355 degrees and 5 degrees the wrong way around).
Fix: Convert all rotations to quaternions before storing in the snapshot buffer. Use slerp for all rotation queries.
Not synchronizing clocks before computing the interpolation alpha. If the server timestamps are in server local time and you compare them to client wall clock without applying the clock offset, the alpha will be wrong, possibly negative or greater than 1, producing no op or wild extrapolation.
Fix: Translate every incoming server timestamp to client local time at arrival. Store only translated timestamps in the snapshot buffer.
Applying the interpolation delay to the local player as well. If your rendering code uniformly applies the same delayed render time to all entities including the player's own character, the local player will feel delayed, inputs will feel sluggish even though prediction is working.
Fix: Bifurcate the rendering path. Remote entities go through the snapshot buffer at. The local entity is rendered from the prediction state at now.
Extrapolating indefinitely. Projecting dead reckoning forward for 500ms or more produces wildly inaccurate positions for any entity that changed behavior, and the eventual correction snap is severe.
Fix: Cap extrapolation at one to two server tick intervals. Beyond that, freeze and wait for real data. A visible freeze is less jarring than a large snap.
Forgetting entity lifecycle events at render time. An entity might spawn in snapshot B but not exist in snapshot A. If your lerp code assumes all entities exist in both snapshots, it will try to interpolate from a nonexistent state.
Fix: Check entity existence in both snapshots before interpolating. Spawn the entity at the interpolation point when it first appears, rather than at snapshot B's arrival time.
Using wall clock time directly in the buffer query. A single missed subtraction of the interpolation delay means you are always querying the present moment, which means you always need data that has not arrived yet, which means you always extrapolate.
Fix: Audit every call to get state at and confirm the argument is, not now.

Terms Used.
Snapshot: A record of the complete (or delta compressed) world state at a specific server tick, timestamped with the server time at which it was generated.
Snapshot buffer: A time indexed, sorted collection of recent snapshots maintained on the client. Used to answer interpolated state queries at any render timestamp.
Interpolation delay: The fixed offset subtracted from wall clock time to produce the render timestamp for remote entities. Chosen to be large enough that two bracketing snapshots are almost always available.
Render time. The timestamp passed to the snapshot buffer for remote entity queries. Advances at the display refresh rate.
Simulation time: The time axis used by local physics, client side prediction, and input replay. Tracks the server's authoritative clock as closely as possible.
Entity interpolation: The technique of rendering remote entities by linearly (or spherically) interpolating between two known snapshot states that bracket the render time.
Lerp (linear interpolation): Blending between two scalar or vector values proportionally. Correct for position; incorrect for rotation.
Slerp (spherical linear interpolation): Interpolation between two quaternions along the shortest arc, maintaining constant angular velocity. Correct for rotation.
Extrapolation: Projecting an entity's state beyond the last known snapshot by continuing its last known velocity forward in time. An educated guess that degrades with time.
Dead reckoning: The navigation derived term for extrapolation using velocity and possibly acceleration. Borrowed into game networking to describe forward projection of entity state without incoming data.
Overshoot: The condition where a dead reckoned entity has moved to a position farther from the true corrected position than the last known position was. Produces a large correction snap.
Convergence blending: The technique of smoothly steering from an incorrect extrapolated position toward the true authoritative position over a short time window after a correction arrives.
Buffer underrun: The condition where the snapshot buffer does not contain a snapshot ahead of the render timestamp, forcing extrapolation or freeze.
Clock synchronization / clock offset: The measured difference between the server's clock and the client's local clock, used to translate server timestamps into client local time.
Jitter: The variance in packet arrival intervals relative to the expected sending interval. Higher jitter requires a larger interpolation delay buffer.
Render cursor: Informal name for the current render time, the moving point on the timeline from which remote entity states are sampled each frame.
Two timelines: The architectural split in which the local player is rendered using simulation time (the present) and remote players are rendered using render time (the past). Both run simultaneously in the same frame.
Remote proxy: Engine terminology (common in Unreal) for the representation of an entity that is controlled remotely, a different code path from the locally controlled entity, using smooth blending rather than prediction.

Going Deeper.

Before moving to L08, work through these exercises to consolidate the material:

Practice 1, Build the buffer from scratch. Write a minimal snapshot buffer outside of any game engine, using only your language's standard collections. Feed it synthetic snapshots with random jitter applied to arrival times. Plot the render time query results versus the "true" positions on a graph and verify the interpolated curve is smooth.

Practice 2, Measure and tune the delay. In your target engine, enable whatever debug visualization shows the snapshot buffer depth. Run a local server and client. Add artificial jitter (100ms variance) using a network emulator like clumsy on Windows or on Linux. Watch the buffer depth. Find the minimum interpolation delay at which underruns drop below 1% of frames.

Practice 3, Implement convergence blending. Deliberately break your extrapolation by killing the server for 300ms while an entity is moving. Watch the snap without blending. Then implement blending and compare. The difference in feel is dramatic and will make the tradeoff visceral.

Practice 4, Draw the two timeline diagram for your own project. Find a game you are building or studying. Identify where in the code the local entity's position is determined versus where remote entity positions are determined. Confirm they use different clocks. If they use the same clock, that is a bug worth fixing.

Read: Valve's "Latency Compensating Methods in Client/Server In game Protocol Design and Optimization" (available as a Gamasutra / Game Developer article, 2001, by Yahn Bernier) describes the Source engine's interpolation model in the author's own words. It is dense but precise and gives you the mental model this lesson is built on.

At this point you understand how each player experiences the world at a different point in time, and you have the tools to make remote entities move smoothly on any client. But smooth rendering is only half the problem. The two timeline split creates a fundamental fairness question: when a player fires at an enemy they see at render time T, and the server evaluates the shot at server time T+delay, who is right about where the enemy was? The answer is neither, strictly speaking, and resolving it requires the server to maintain a history of past world states and rewind to the moment the shot was fired.

That is lag compensation, and it is what L08 is about. You have already built all the prerequisites: you understand the two timelines, you understand the clock offset between client render time and server simulation time, and you understand snapshot buffers as a way to query past state. L08 takes exactly that infrastructure and applies it on the server side to adjudicate shots fairly across latency gaps.


Part 12. Fairness And Budgets.

L08, Lag Compensation, Bandwidth Budgets, and Interest Management.
The server is a time machine and a bouncer: it rewinds history to make shooting fair, then ruthlessly decides who gets to know what.

Tier: Advanced Lesson handle: Describe server side rewind for a hitscan shot (reconstruct what the shooter saw at their render time), name the unfair side effect, then build a rough per player bandwidth budget that uses interest management and quantization to fit a target.

Intuition.

Picture a busy intersection controlled by a traffic camera. Two cars enter the intersection at roughly the same moment. One car was close to the camera, its image arrived at the monitoring booth almost instantly. The other car was far away and the signal took a fraction of a second longer to reach the booth. By the time the booth sees both images, the "far" car's image is slightly in the past.

Now imagine the booth has to decide: "At the moment the near car turned left, where was the far car?" To answer fairly, it cannot look at where the far car is right now on the live feed. It has to scrub back the tape to the moment the near car acted.

That scrubbing back the tape is server side rewind, the cornerstone of lag compensation. Without it, shooting in a multiplayer game feels broken: you center your crosshair on an enemy, squeeze the trigger, and the server says "miss" because by the time your packet arrived, the enemy had already sidestepped, even though on your screen they were perfectly framed. With it, the server says: "Let me check where that enemy was when the shooter actually pulled the trigger." Fair. Sort of.

The "sort of" is where things get philosophically messy, and that is exactly what this lesson digs into. We will also zoom out from the individual shot to the full data pipeline: once you have a working authoritative server, you quickly discover that you cannot send everything to everyone at full speed. You need a budget, a principled, systematic approach to deciding how many bytes each player gets per tick, what goes in those bytes, and how tightly you pack them. That is interest management, priority scheduling, and quantization.

By the end of this lesson you will be able to hold a whiteboard conversation that covers both sides of advanced multiplayer engineering: making the game feel fair despite latency, and making it run within real network constraints.

What's Actually Happening.

Part 1: The Timeline Problem.

When a player fires a hitscan weapon (a weapon whose bullet travels instantaneously along a ray, like most rifles in shooters), the sequence of events is:
The player's client captures input: "fire pressed at local time T."
The client sends a message to the server: "I fired at direction V from position P, at my local time T." This packet arrives at the server at time T + RTT/2 (roughly half the round trip time later).
The server processes the message. But here's the trap: other players' positions on the server right now, call it server time S, are not the same as what the shooter saw on their screen at time T. The shooter's screen was rendering a snapshot of the world that was itself delayed by their receive latency: typically 1, 3 interpolation buffer intervals behind the server's present. By the time the server sees the shot, the target has moved on.

This is the timeline mismatch. Without correction, the server evaluates the shot against positions that were never displayed to the shooter. A player could have perfect aim and still miss.

Part 2: Server Side Rewind in Detail.

The solution is to store a history buffer on the server, a rolling record of every entity's authoritative position and orientation for the last N milliseconds (typically 200, 1000 ms depending on the max tolerated latency). Each entry is timestamped.

When a shot message arrives, the server:
Calculates the render timestamp: This is approximately. The client often sends this directly as a "tick I was rendering when I fired" field. Some implementations use the client's reported timestamp with sanity clamping (if you claim you fired 800 ms ago and your typical ping is 40 ms, something is wrong).
Rewinds the world: For every entity that could have been hit, the server looks up where it was at the render timestamp. It interpolates between the two closest history snapshots to get precise positions.
Casts the ray in rewind space: It runs the hit detection (ray vs. hitbox) against the rewound positions, not the current positions.
Applies the result: If the ray hits, the server registers a hit, applies damage, and broadcasts the event. Then it restores all entities to their current positions.

The history buffer is usually stored per entity as a ring buffer of structs. For characters with complex rigs, you might store per bone positions or just the capsule/hitbox approximations, game specific tradeoff between fidelity and storage cost.

The server briefly rewinds its own history to judge the shot at the moment the shooter actually saw it, then snaps everything back to the present.

In Valve's Source engine (the canonical reference for this system, documented in their 2001 Latency Compensating Methods paper), the history buffer is typically 1 second deep. Unreal Engine's network system has similar hooks; games built on it often implement this at the UProjectileMovementComponent or custom ability system layer. Godot does not provide this out of the box but the pattern is straightforward to implement in any authoritative server setup.

Part 3: The Unfair Side Effect, "Shot Behind Cover".

Here is the philosophical crack in the wall. Server side rewind is fair to the shooter but can feel deeply unfair to the victim.

Imagine this scenario:
Player A has 80 ms ping. Player B has 80 ms ping.
Player B is sprinting toward a doorway. They duck behind the door frame. On their own screen, they are fully in cover.
Player A sees Player B still exposed (because A is seeing a slightly delayed version of the world). A fires.
The server rewinds to "what A saw," finds B still in the open, and registers the hit.
Player B, who was indisputably behind cover on their own screen, takes a bullet.

This is the "shot behind cover" tradeoff. It is not a bug, it is an intentional design decision. The industry consensus is that it's better to have this than the alternative (shooter fires and misses despite perfect aim, because the target already moved server side). The shooter has no feedback loop about their shot; missing despite perfect aim is a worse gameplay experience than occasionally taking a hit after reaching cover.

But the tradeoff is real and has a name: "favor the shooter". When you implement server side rewind without restriction, you are explicitly choosing to favor the shooter's experience over the victim's. The victim's visual position is overridden.

Mitigations (none are perfect):
Rewind cap: Only rewind up to a max latency (e.g., 150 ms). Players with worse ping than the cap still experience some "ahead of server" discrepancy but the window is bounded. This protects against abuse (someone claiming they shot 800 ms ago).
Predictive victim positioning: Some games extrapolate the victim's likely path to be slightly more generous to them. Rarely implemented, adds complexity for marginal gain.
Separate hit detection for high latency players: Very rare. Some competitive games reduce the rewind allowance for players with very high ping to limit their advantage window.
Melee vs. ranged distinctions: Some designs only apply lag compensation to ranged hitscan weapons and use a slightly different (proximity window) model for melee, reducing the "hit through cover" severity.

The "shot behind cover" issue is also worse as ping increases. At 20 ms ping it's almost unnoticeable. At 150 ms it becomes frequent. This is one reason competitive shooters enforce ping limits in ranked matches.

Part 4: Area of Interest and Relevancy, Who Needs to Know What?.

Shift gears entirely. Forget the individual shot. Think about the server's job at the scale of a full match: a 64 player battle royale, a 32v32 war game, an MMO zone with hundreds of characters.

The server must send state updates to every connected client every tick (or close to it). If it sent everything to everyone, the bandwidth would be enormous. In a 64 player game, if each player's state is 100 bytes and you tick at 64 Hz, each client would need to receive data about 63 other players at 64 Hz: 63 no 100 no 64 = roughly 403 KB/s per client for player state alone, before world events, projectiles, UI, voice, and everything else. That is not viable on typical consumer broadband, and it would waste computation.

More importantly, most of that data is useless to the receiver. If you're fighting in a building on the north side of the map, you don't need 60 Hz updates on 50 players who are kilometers away.

Area of interest (AoI), sometimes called relevancy filtering or interest management, is the system that decides which entities each client needs to receive updates about. The core idea: only send updates for entities that are relevant to this receiver.

The simplest form is a radius check: for each client, only replicate entities within radius R. This works well in small maps or tight game modes. The radius is sometimes called the "relevance radius" or "interest bubble."

More sophisticated approaches:
Visibility/PVS (Potentially Visible Set): Used heavily in Source and Quake lineage games. The map is divided into convex volumes. The server precomputes which volumes can see which other volumes. At runtime it only sends entities in volumes the client's current volume can see. Highly accurate to actual sight lines but requires authored visibility data.
Sector/zone partitioning: The world is divided into cells. Clients subscribe to cells. Used in MMOs where the world is enormous and entities are dense in towns, sparse in the wilderness.
Importance scoring: An entity might not be within radius but is still highly relevant, the flag carrier in a CTF game, a boss entity, a player you're spectating. Importance scoring overlays additional rules on top of pure distance.
Subscription models: Clients explicitly subscribe to "channels" (a room, a vehicle, a squad). Entity updates are published to channels. Only subscribers receive them. Common in MMO architectures.

The key insight: AoI is not just about saving bandwidth. It is also a cheat prevention measure. If a client never receives position data about an enemy who is around a corner, they cannot write a wallhack that reveals them. The server is the information gatekeeper.

Part 5: Priority and Send Frequency.

Even among relevant entities, you do not always send everything at maximum frequency. A player directly in front of you, actively shooting at you, you need their update every tick. A player 150 meters away, standing still, maybe every 3rd or 5th tick is fine.

Priority scheduling assigns a priority score to each entity receiver pair. Entities that haven't been updated in a while get higher priority (aging). Entities that are close, moving fast, or in combat get higher priority. When the tick runs out of bandwidth budget, low priority updates are deferred to the next tick.

Send frequency (update rate) scaling is a simpler form: entities in different distance tiers get different update rates. Close: 60 Hz. Mid: 20 Hz. Far: 5 Hz. This is easier to reason about than per entity priority queues but less adaptive.

Both approaches require care: if you drop an entity's update rate too aggressively, the receiver's interpolation (learned in L07) will produce visibly wrong motion, jerky, elastic looking movement. You must match the send rate to what the interpolation system can tolerate.

Part 6: Quantization and Bit Packing.

Now we get into the bytes themselves. Even after AoI filters out irrelevant entities and priority scheduling decides what to send this tick, you want each update to be as small as possible.

Quantization is the process of reducing numerical precision to save bits. A floating point position using IEEE 754 floats takes 12 bytes (3 no 4 bytes) for X/Y/Z. But you usually don't need millimeter precision for a networked entity position. If your world is 4096 units across and you need 0.1 unit precision, you need about 16 bits per axis (2 16 = 65536 steps, which gives 4096 / 65536 ≈ 0.06 unit precision). Three axes at 16 bits = 6 bytes. That's a 50% savings just from position. You can push further with custom ranges per axis (Y/height in many games spans a much smaller range than X/Z).

Bit packing generalizes this: you don't round to byte boundaries. A player health value 0, 100 fits in 7 bits. A rotation about the vertical axis fits in 12 bits (4096 steps becomes 0.088 degree precision, which is visually indistinguishable). You pack these directly into a bitstream rather than using full bytes or ints.

Common fields and their quantized sizes:

Smallest 3 quaternion compression is worth knowing: a unit quaternion has 4 components but only 3 degrees of freedom (it's constrained to length 1). You can drop the largest component (recoverable from the other three via the identity w² + x² + y² + z² = 1) and encode a 2 bit "which component was largest" tag plus the three remaining components quantized. This gets a full orientation into about 4 bytes at reasonable precision, compared to 16 bytes for a raw float quaternion.

Delta encoding is the complement to quantization: instead of sending the full value, send only the change since the last acknowledged state. If a player is standing still, their position delta is zero and can be represented in very few bits (often a "no change" flag). This pairs naturally with a reliable acknowledgment channel (you know what the client last confirmed receiving, so you know your delta baseline).

Huffman / arithmetic coding on top of quantized values can squeeze further, but is more complex and adds CPU cost. Most games stop at quantization + bit packing and consider entropy coding a last resort.

Part 7: Putting It Together, The Bandwidth Budget.

A "bandwidth budget" is not a single number. It's a structured accounting of every category of data you send per player per second, with targets for each.

Let's sketch a realistic competitive shooter budget. Assume:
64 player server, 64 Hz tick rate
Target: each client receives ≤ 120 KB/s incoming (a conservative cap for varied player connections)
Per tick: 120,000 bytes/s ÷ 64 ticks/s = 1875 bytes per tick per client

Now allocate:

The "visible player states" line is the most interesting. We started with 63 potential players. AoI reduces this to around 12 who are actively relevant (close, visible, or important). At 64 Hz updates each that's 64 no 12 updates = 768 updates/s. But with priority scheduling, distant ish players might only send at 20 Hz. So effective updates/s is lower. At 50 bytes per quantized update (position 6B + velocity 5B + rotation 4B + flags 2B + animation 2B + delta metadata 5B + padding to align ≈ 24, 30 bytes per entity update, but with packet headers and framing let's say 50 bytes in context), this works out comfortably.

50 bytes per player state sounds large. With aggressive quantization and delta encoding, you can get a player update down to 12, 20 bytes in a well tuned system. That gives even more headroom, or lets you support more visible players, or increase tick rate.

This kind of accounting, working backward from a bandwidth target through AoI, priority, and quantization, is exactly what you do at the design stage of a networked game, and revisit iteratively as you profile in playtests.

The Workflow (copy this).

Follow this procedure when adding lag compensation and building a bandwidth budget for a new game feature:

Lag compensation setup:
Instrument your tick loop to save entity state snapshots to a ring buffer. Each entry. Buffer depth: max tolerated latency + 2 interpolation frames (e.g., 300 ms is a safe starting point).
Timestamp your inputs on the client. When the player fires, record the tick/timestamp the client was rendering (this is typically, which the client knows). Send this with the fire event.
On the server, receive the fire event and clamp the reported timestamp. Typical MAX REWIND is 200, 300 ms. MIN REWIND is 0 ms (can't rewind to the future).
Look up or interpolate positions from the ring buffer at rewind time for all entities that could be in the ray's path.
Run your ray cast against those rewound hitboxes. Apply results.
Restore positions to current state and continue the tick.
Test with simulated latency: Use a network simulator (many game engines have in editor latency simulators; you can also use OS level traffic shapers like on Linux) to test at 50, 100, 150, 200 ms latency. Verify hits register correctly. Look for "shot through wall" false positives.

Bandwidth budget setup:
Profile first: Add per category byte counters to your outgoing packet serializer. Run a real play session. Know what you're actually sending before optimizing.
Set your target: Pick a KB/s cap based on your audience (e.g., 100 KB/s for a casual game, 60 KB/s for a mobile game, 150 KB/s for a competitive PC shooter).
Identify your tick rate and derive bytes per tick budget.
Apply AoI: Define relevance rules. Start simple (distance radius). Profile impact. Refine if needed (PVS, importance overrides).
Apply priority scheduling: Sort entity updates by priority (age no importance no proximity). Fill each packet to budget, defer the rest.
Quantize entity fields: Start with position and velocity, these are usually the largest items. Use fixed point with domain appropriate precision. Add smallest 3 quaternion compression for rotations.
Add delta encoding for high frequency fields where consecutive values are similar (position when a character is moving steadily, for example).
Measure again: Profile the impact of each optimization. Stop when you're consistently under budget with ≥ 20% headroom for spikes.

Produce the Artifact.

Work through this to demonstrate you own the material.

Part A, Server Side Rewind Walkthrough

Imagine a 5v5 tactical shooter. Player A has 80 ms RTT. The server runs at 64 Hz (tick interval ≈ 15.6 ms). The game uses an interpolation buffer of 2 ticks (≈ 31 ms).

Player A fires at server tick 1000. Their fire packet arrives at the server. They report they were rendering tick 994 when they pulled the trigger (approximately: = 1000 (2 3 + 2) ≈ 994, 996; exact value depends on implementation).

Walk through:
Server receives fire event at tick 1000 with render tick = 994.
Server looks up the ring buffer. At tick 994, Player B was at position (50, 0, 30), in the open.
At current tick 1000, Player B is at position (58, 0, 30), they sprinted 2 units/tick for 6 ticks and are now behind a crate at X=57.
Server casts ray from A's position through A's aim direction against B's hitbox at position (50, 0, 30). Ray hits.
Server applies damage to B, broadcasts hit event.

Name the unfair side effect: Player B, on their own screen, was clearly behind the crate (they moved there 6 ticks ago). But the server rewound to what A saw, found B in the open, and registered the hit. B died "behind cover" from their perspective. This is the favor the shooter tradeoff, the shooter's view is treated as ground truth, at the cost of occasionally invalidating the victim's sense of being safely in cover.

Part B, Bandwidth Budget

Construct a budget for a 32 player mobile battle royale with these constraints:
Target: 60 KB/s per client incoming (mobile aware)
Tick rate: 20 Hz (lower tick for mobile CPU/battery)
Budget per tick: (60,000 bytes/s) / 20 = 3000 bytes/tick

Make your assumptions explicit, then allocate:

At 30 bytes/player with quantization, 8 nearby players cost only 240 bytes, 8% of budget. This is why quantization is powerful. The remaining headroom could absorb a surge of combat events in a dense final circle, or support up to 20 nearby players at 20 Hz before hitting the cap.

Write out your own version with different numbers. Verify it adds up. That is the deliverable.

Pitfalls.
Rewinding too far (or with no cap).
A cheating client claims it fired 2 seconds ago. Without a max rewind clamp, the server happily rewinds to a state where the target was in a completely different position. This turns lag compensation into a one shot teleport hack.
Fix: Always clamp rewind depth to a reasonable maximum (1.5 no your 99th percentile player ping, or a hard cap like 200, 300 ms). Sanity check the timestamp against the sender's known latency.
Not accounting for interpolation delay in the rewind timestamp.
You calculate rewind time as. But the client's view is also delayed by interpolation buffer. If you ignore the interpolation delay, you rewind too little and shots still appear to miss.
Fix: The rewind target is approximately. Have clients report the tick they were rendering explicitly; it's more accurate than estimating from ping alone.
Storing full world state in the ring buffer.
You try to snapshot every entity for every tick. In a 64 player game this becomes gigabytes of data per minute. The ring buffer eats memory.
Fix: Store only what ray cast hit detection needs: positions, orientations, and hitbox descriptors. Skip cosmetic state (animations, particles, attachment states). For large entity counts, store deltas in the ring buffer and reconstruct on demand.
Applying AoI with a fixed radius and forgetting edge cases.
Players just outside the radius are invisible to the client. When they sprint to the edge of the radius and enter it, they "pop in" suddenly, a jarring visual artifact and a gameplay advantage for the entering player (they see you before you see them).
Fix: Use a hysteresis window: entities enter relevancy at R, leave relevancy at R + H (hysteresis). They are sent at lower priority in the outer band. This prevents flip flopping and pop in.
Quantizing aggressively without checking visual artifacts.
You quantize position to 8 bits per axis to maximize savings. At runtime, players visibly stutter as they move, the 256 step precision across a large world produces visible grid snapping.
Fix: Test quantization in motion, not just at rest. Use enough bits that the quantization step is smaller than the per frame movement of the fastest entity. For a player moving at 10 units/frame in a 4096 unit world, 8 bits (16 unit steps) is catastrophically coarse. 14 bits (0.25 unit steps) is fine. Profile bit costs vs. visual quality empirically.
Sending priority updates without acknowledging what the client received.
Your priority scheduler defers low priority updates, but you have no idea if previous updates were received. You defer B's update for 10 ticks and the client never got the last one either, now B's state is severely stale.
Fix: Track per entity "last acknowledged tick" per client (piggybacked on the client's ack packets). Use this as the delta baseline and as the priority aging input. Entities with unacknowledged updates get higher priority faster.
Treating bandwidth budget as a static design time number.
You calculate a budget, hit your targets in a test with 8 players, and ship. At 60 players in the final zone, the budget explodes.
Fix: Budget for worst case scenarios. Stress test with full player counts in high density scenarios (final circles, choke points). Build a runtime monitor that measures outgoing bytes per tick per player and alerts (or adaptively reduces quality) when the budget is exceeded.

Terms Used.
Hitscan: A weapon mechanic where the bullet's path is resolved instantaneously as a ray, rather than simulating a physical projectile. Rifles and most pistols in shooters are hitscan.
Server side rewind (lag compensation): The technique where the server reconstructs past world state (from a history buffer) to evaluate a hit at the moment the shooter actually fired, accounting for their latency.
Render timestamp: The moment in the server's timeline that corresponds to what the shooter was seeing on their screen when they pulled the trigger.
History / ring buffer: A fixed size circular array of past world snapshots used to support rewind. New entries overwrite the oldest.
Favor the shooter: The design philosophy (and tradeoff) that lag compensation makes correct by giving priority to the shooter's temporal perspective over the victim's.
Shot behind cover: The unfair side effect scenario where a player is already in cover on their own screen but gets hit because the rewound server state showed them exposed from the shooter's perspective.
Rewind cap: A maximum time limit on how far back the server will rewind for lag compensation. Prevents exploitation and bounds the "shot behind cover" window.
Area of interest (AoI): The system that determines which entities are relevant enough to each client to warrant receiving updates. Also called relevancy filtering or interest management.
Relevance radius: A simple AoI rule: only replicate entities within a given distance of the receiving client.
PVS (Potentially Visible Set): An AoI technique using precomputed visibility between map volumes. Only entities in volumes the client's current volume can see are replicated.
Hysteresis (in AoI): A gap between the radius at which entities become relevant and the (larger) radius at which they stop being relevant. Prevents rapid enter/exit oscillation (pop in).
Priority scheduling: A system that ranks entity updates by importance (proximity, time since last update, combat significance) and fills the bandwidth budget with the highest priority updates first, deferring the rest.
Send frequency / update rate scaling: Assigning different replication rates to entities based on their relevance tier, nearby entities get full tick rate updates, distant ones get reduced rates.
Quantization: Reducing numerical precision to save bits. Representing a float position in 12, 16 bits instead of 32 bits.
Fixed point encoding: Representing a value as an integer scaled by a known factor (e.g., position in centimeters stored as an integer, divide by 100 to get meters). A form of quantization.
Bit packing: Writing values into a bitstream without rounding to byte boundaries. A 7 bit health value sits immediately next to a 12 bit orientation value without padding.
Smallest 3 quaternion compression: A rotation encoding technique that drops the largest component of a unit quaternion (recoverable from the other three) and stores only three components plus a 2 bit tag, achieving 75% size reduction vs. raw float quaternion.
Delta encoding: Sending only the change in a value since the last acknowledged state, rather than the full current value. Highly effective when values change slowly.
Bandwidth budget: A structured, per player, per tick accounting of expected data volume across all categories, used to ensure the server's output fits within network capacity.
Interest management: The general discipline of deciding which entities each client needs to know about, at what frequency, and at what precision. AoI + priority + quantization together.

Going Deeper.

Before moving to the next rung, practice these:
Implement a minimal ring buffer in your language of choice that stores the last 200 ms of entity positions at 60 Hz. Write a function that interpolates between the two nearest snapshots.
Take a game with a simple position update and apply quantization: encode position as a 16 bit unsigned integer per axis, scaled to the world bounds. Verify positions round trip correctly and check maximum error. Then try 12 bits. Where does it break down visually?
On paper, design an AoI system for a 100 player battle royale. How many players can be "relevant" to one client before the bandwidth budget breaks? What radius gives you that player count on average? What happens in the final zone?
Read Valve's original "Latency Compensating Methods in Client/Server In game Protocol Design and Optimization" (2001, freely available online). Despite its age, every concept in this lesson traces directly to that paper. It's short, readable, and the ideas have not changed.
Explore your engine of choice's replication system (Unreal's NetUpdateFrequency and bAlwaysRelevant, Unity Netcode for GameObjects' Network Object relevancy APIs, or Godot's multiplayer spawner). Find where AoI and update rate are configured.

Bridge to Rung 9, Lockstep Versus Rollback:

Everything in this lesson has assumed an authoritative server: one machine that holds truth, rewinds history, filters information, and broadcasts state. Clients are display terminals with prediction on top. The server is never wrong.

But there is an entire other lineage of multiplayer architecture, one where there is no dedicated server, where every peer runs the same simulation and the simulation itself must be perfectly deterministic. In this world, lag compensation by server rewind is impossible (there is no server). Instead, fairness emerges through a completely different mechanism: all players simulate the exact same sequence of inputs, either by waiting for everyone (lockstep) or by running ahead and then correcting when the truth arrives (rollback netcode).

Lockstep and rollback are the dominant patterns in fighting games, real time strategy, and some competitive indie games. They have wildly different tradeoffs from the client server model you've mastered in Rungs 1, 8. Rung 9 is where you learn to think in both paradigms, and understand which to reach for.


Part 13. Lockstep Versus Rollback.

L09, Deterministic Lockstep and Rollback Netcode.
Two clocks, two philosophies: lockstep says "wait for everyone before moving forward"; rollback says "move forward confidently, then rewrite history when you were wrong."

Tier: Expert Lesson handle: Run the same two player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re simulate on mismatch), and recommend which fits a 200 unit RTS versus a fighting game, with reasons.

Intuition.

Imagine two pianists sight reading a duet in the same room. In the lockstep version, they agree on a rule before they start: never play the next bar until you can hear the other person finish the previous one. If one pianist hesitates, both stall. Nobody is ever out of sync, the definition of "the current bar" is always the same for both players, but if one is slow, silence fills the hall.

In the rollback version, each pianist plays ahead at full speed, guessing what the other will play. When they hear a wrong note from across the room, they mentally "rewind" to where the mistake began, replay the correct version in their head, and carry on from there. The audience hears tiny flickers of correction, but the music never stops.

Both approaches solve the same fundamental problem: two computers running the same simulation must stay byte for byte identical, yet they live on separate machines separated by a network that takes time to cross. The difference is in how they handle that time.

What's Actually Happening.

The Shared Simulation Problem.

At Rung 8 you learned about fairness and budgets, making sure no player has an unfair timing edge and that your tick budget is spent wisely. Here we go one level deeper: the synchronization model itself. Both lockstep and rollback assume a world where the simulation is fully deterministic: given the same inputs in the same order, both machines produce the exact same world state, bit for bit, forever. That assumption is load bearing. If it breaks, both approaches fall apart.

Determinism Discipline.

Before you can choose between lockstep and rollback, you have to earn the right to use either one. That means scrubbing your simulation clean of every source of non determinism.

Random number generation. Every machine must pull numbers from the same sequence. You seed a single shared RNG from a value both sides agree on (often the match seed negotiated at game start), and you only advance it in response to game events that both sides process. If Player A and Player B each call random a different number of times, perhaps because one machine processes an edge case differently, the sequence diverges and the simulation splits. The fix is a deterministic RNG (a linear congruential generator or xorshift is common; cryptographic RNGs are overkill and slower) that lives inside your simulation, not in your engine's global.

Floating point arithmetic. This is the classic trap. The IEEE 754 standard specifies arithmetic behavior precisely, but leaves the order of operations up to compilers and hardware. A fused multiply add instruction (FMA) on one CPU can produce a result that differs from the separate multiply then add on another. Compiler flags like are lethal to determinism because they reorder floating point operations for speed at the cost of bit exact reproducibility. Even moving between debug and release builds can break determinism if the compiler reorders differently under optimization.

The safest solution for strict determinism is to use fixed point arithmetic: represent positions and velocities as integers (e.g., int32 t where the unit is 1/1000 of a world unit). Integer arithmetic is perfectly deterministic across all hardware and compilers. The downside is that you must rewrite physics, collision, and math libraries to use fixed point, which is a large investment. Many RTS games (StarCraft II, Age of Empires, Command & Conquer) have done this; they had no alternative.

A middle path used by some teams: enforce strict compiler settings ( on MSVC, on Clang/GCC), pin the simulation to a single thread, and avoid platform specific SIMD intrinsics in simulation code. This buys you float determinism on matching hardware, but cross platform play (PC vs. console) still risks divergence if the hardware FPU behaves differently. If you need cross platform float determinism, fixed point is still the honest answer.

Order of iteration. Hash maps and unordered sets have undefined iteration order. If your simulation iterates over a to process attacks, and the order differs between machines, different units attack first, ties break differently, and the simulation diverges. Use sorted containers or deterministic ordering (sort by entity ID, for example) whenever simulation order matters.

Multithreading. You cannot parallelize simulation work arbitrarily if you need determinism. Thread scheduling is non deterministic. Either run the simulation single threaded (common in lockstep RTS), or use a job system with a deterministic merge order (all workers write to separate buffers; you merge in a fixed order on the main thread). Many teams simply ban multithreading from the simulation layer and reserve threads for rendering and I/O.

External state. System timers, file modification times, hash of filenames for asset loading, none of these belong anywhere near simulation logic. Quarantine them.

Deterministic Lockstep.

Once you have a deterministic simulation, the simplest synchronization model is lockstep. Here is how it works:

The simulation runs in turns (often called "game turns" or "command frames" or "steps"). Each turn is a fixed duration: in a 30 Hz simulation, a turn is 33 ms. On every turn, each player submits their inputs to a central authority (or to each other in a peer to peer setup). No machine advances to turn N+1 until it has received inputs from all players for turn N.

Because both machines run the same deterministic simulation with the same inputs in the same order, they produce byte identical state. You don't need to send world state over the network at all, only inputs. For a 200 unit RTS, sending the full state every frame would be prohibitive; sending "unit 47 ordered to move to (300, 500)" is tiny.

The fatal flaw is the wait. If Player 2 is on a 200 ms connection, Player 1 must stall 200 ms every single turn. At 30 Hz, a turn is 33 ms. A 200 ms delay means Player 1 waits for roughly 6 turns before simulating each one. The game feels sluggish.

Input Delay (Artificial Latency).

The classic solution is to deliberately introduce input delay: your inputs at turn N are actually executed at turn N+K, where K is your input delay in turns. If K=3, you press a key on frame 1 and the simulation responds on frame 4.

Why does this help? Because it gives the network time to deliver remote inputs before you need them. If both players agree to an input delay of 4 turns (about 130 ms at 30 Hz), and the network latency is 80 ms round trip (40 ms one way), then Player 1's frame 1 inputs arrive at Player 2 with 90 ms to spare before Player 2 needs them for frame 5. Neither player has to wait, both are always simulating 4 turns behind real time, but they're simulating smoothly.

The tradeoff is that the game feels delayed. In an RTS, 4 8 frames of input delay (130, 260 ms at 30 Hz) is broadly acceptable, you're clicking to move units, not frame canceling attacks. In a fighting game, 4 frames of extra delay is the difference between a playable experience and "this game feels broken." Fighting game players are extremely sensitive to input latency because their genre is built around precise 2, 4 frame reaction windows.

Command/Turn Synchronization for RTS.

In RTS games, lockstep is refined further. Rather than syncing every input frame, many RTS games group inputs into "command turns" that are larger than render frames. A game might render at 60 FPS but only advance the simulation 8 times per second (every 125 ms). Players submit commands in batches. This reduces network traffic and gives more time to collect inputs from all players before advancing.

Age of Empires (1997) popularized this architecture. StarCraft's original networking worked similarly. The players saw smooth rendering (because the renderer interpolated between simulation states), but the actual game logic only ticked a handful of times per second, giving the 56k modem era's high latency connections a fighting chance.

Checksum validation is often layered on top: both machines periodically hash their simulation state and exchange hashes. If hashes diverge, someone has gone out of sync ("desynced") and the game notifies players. This is how you detect hidden non determinism bugs in production, you can't visually spot that unit 200 has a velocity 0.0001 different between two machines, but a checksum mismatch catches it immediately.

Rollback Netcode (GGPO Style).

Rollback takes the opposite approach: don't wait for remote inputs. Instead, predict what the remote player will do, simulate optimistically, and then rewrite the past when the real inputs arrive and differ from your prediction.

The technique was popularized by Tony Cannon's open source library GGPO (Good Game Peace Out), originally developed around 2010, 2011 for fighting game community events. It has since been adopted widely in commercial fighters (Guilty Gear Strive, Street Fighter 6, Mortal Kombat 11, among others) and re implemented in projects like GGRS (Rust) and various engine plugins.

Here is the core loop:

The player sees no stall. The game never waits. In the best case (prediction was correct), there's zero visible artifact. In the worst case (prediction was wrong), you see a brief "rollback flicker", a frame or two of visual snapping, but the game immediately returns to correct state. For a fighting game, where both players are often holding the same button for multiple frames, predictions are correct the vast majority of the time. The experience feels like local play.

Peer A never stalls waiting for B, it predicts, then quietly rewrites its own recent history the moment the real input disagrees.

State Save and Restore.

Rollback requires the ability to save and restore complete simulation state at arbitrary frames. This is not cheap. You must snapshot everything in your simulation: entity positions, velocities, health values, attack timers, RNG state, physics state, AI state, everything. You keep a circular buffer of these snapshots, typically for as many frames as your maximum rollback window (often 8, 10 frames for a fighting game).

The cost of a snapshot depends on how much simulation state you have. A fighting game has two characters, a handful of projectiles, and some UI state, perhaps a few kilobytes per frame. Snapshotting at 60 Hz, keeping 8 frames, is about 40, 50 KB of state kept in a ring buffer. Affordable.

For a 200 unit RTS, the math changes. Each unit has position, velocity, target, path, health, status effects, construction progress, and more. 200 units might be 10, 20 KB of state by itself, before you account for the terrain, resources, building states, and event queues. Snapshots grow, and re simulating 8 frames of 200 unit pathfinding is expensive. Rollback is not impossible for RTS, but the cost benefit calculation shifts dramatically.

Re simulation Cost.

The hidden cost in rollback is re simulation. When you roll back 6 frames and re simulate forward, you run your entire simulation loop 6 additional times in a single render frame. If your simulation is already using 10 ms per frame and you roll back 6 frames, you're asking for 60 ms of extra computation, which is 3.6 full 60 Hz frame budgets spent in a single frame. The result is a visible frame drop.

Fighting games can get away with this because their simulations are lean: two characters, simple physics, no pathfinding. The simulation step might cost 0.5 ms. Six frames of rollback costs 3 ms, entirely within budget.

An RTS simulation running hundreds of units through A pathfinding, influence maps, and formation logic might cost 5, 15 ms per frame. Rolling back 6 frames could spike to 90 ms, killing the frame rate visibly. This is not a hypothetical problem, it is one of the primary reasons rollback has not been widely adopted in complex simulation genres.

Some teams have tried partial rollback: rolling back visual state but not full simulation state, using tricks to hide the correction. These are architecturally complex and fragile. Others try to make the simulation step cheaper (simplified path caching, amortized AI updates) to bring rollback into budget. It's an active area of research in the indie RTS scene.

Relationship to Prediction and Reconciliation.

In Rung 7 you studied client side prediction and server reconciliation, the model used by most modern action games. Rollback is conceptually similar but architecturally different.

In client side prediction, only the local client predicts its own movement ahead of server acknowledgment. The server is authoritative; clients correct toward server state. The prediction covers only the local player's own position.

In rollback, the entire simulation is predicted for all players. There is no separate authoritative server (in peer to peer rollback); both peers run identical simulations and roll back in sync when predictions fail. The authority is the deterministic simulation itself, both sides will always converge to the same state if given the same inputs, by construction.

Some modern implementations combine both: an authoritative server that uses rollback internally to handle client inputs with low latency while maintaining a canonical state. This is sometimes called "server side rollback" and appears in games like Rocket League and in some battle royale shooters. But the classic GGPO model is peer to peer, with no server in the critical path.

The Workflow (copy this).

Here is a concrete procedure for implementing and testing both models in a toy two player simulation. You can do this in any language; pseudocode follows.

Step 1: Build a Deterministic Simulation.

Use only integers. copy.deepcopy is your save state. Hash the state to verify determinism across machines.

Step 2: Implement Lockstep.

Notice, if the packet hasn't arrived, this stalls the loop. That stall is the "wait" that lockstep is famous for.

Step 3: Implement Rollback.

This is simplified, a production system tracks which frames are fully confirmed versus predicted more carefully, but the core logic is here: predict, detect mismatch, rewind, re simulate.

Step 4: Trace the Same Exchange Under Both Models.

Set up a two frame exchange manually. Suppose:
Frame 1: P1 presses RIGHT (+1), P2 presses LEFT ( 1).
Frame 2: P1 presses STOP (0), P2 presses RIGHT (+1).
Network delivers P2's frame 1 input 2 frames late.

Trace lockstep (INPUT DELAY=2):
Frame 1 simulates with inputs from frame 1 (no ops from pre game padding).
Frame 2: P1's frame 1 input (RIGHT) executes; P2's frame 1 input (LEFT) arrives just in time (2 frames later).
Frame 3: P1's frame 2 input (STOP) executes with P2's frame 2 input (RIGHT).
P1 starts at 0. After 3 sim frames: 0 + 0 + 1 + 0 = 1. P2 starts at 100. After 3 sim frames: 100 + 0 + ( 1) + 1 = 100. Both states agree.

Trace rollback (no input delay):
Frame 1: P2's input not yet received. Predict P2 = 0 (no op, last known). Simulate: P1=1, P2=100.
Frame 2: P2's frame 1 input ( 1) arrives. Mismatch with prediction (0!= 1). Rollback to frame 0. Re simulate frame 1 with real inputs: P1=1, P2=99. Re simulate frame 2: P1=1+0=1, P2=99+1=100.
Frame 2 render shows corrected state. No stall occurred.

This is the artifact you need to be able to walk through on demand.

Produce the Artifact.

The lesson handle is: Run the same two player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re simulate on mismatch), and recommend which fits a 200 unit RTS versus a fighting game, with reasons.

Here is how to produce it on demand, this is the self check.

The Exchange.

Define the scenario:
Both players start at position 0.
Input delay for lockstep: 3 frames (assume 100 ms RTT on a 30 Hz sim).
Max rollback window: 6 frames.
Frame 1: P1 inputs +1, P2 inputs +2.
Frame 2: P1 inputs 0, P2 inputs 1.
P2's inputs arrive at P1 exactly 4 frames late (simulating 130 ms one way latency).

Lockstep Trace.

At frame 1, P1 submits "+1" (to be executed frame 4 due to delay=3). P2 submits "+2" (ditto).
At frame 4, P1 receives P2's delayed input "+2". Both simulate:
P1 pos = 0 + 0 + 0 + 0 + 1 = 1 (first 3 frames use padding no ops, frame 4 uses real inputs from frame 1)

Wait, let's be cleaner. With 3 frame input delay, input at frame F executes at frame F+3.

P1 stalls at frames 4 and 5 waiting for P2's inputs (arriving 4 frames late means they arrive right on time if delay=3. actually arrives 1 frame late, causing a 1 frame stall). In practice, the game would freeze for one frame at frame 4.

Rollback Trace.

P1 does not wait. No input delay.

At frame 5, rollback occurs: restore state to frame 0, re simulate frames 1 and 2 with real inputs (+2, 1), then continue from frame 3 through 5 with the corrected state. Final correct state: P1 = 1, P2 = 1. No stall. One frame with a visual flicker of correction.

The Recommendation.

Fighting game (two characters, precise frame timing):
Use rollback. The simulation state is tiny (kilobytes), re simulation cost is trivial, and the genre's core feel demands zero input lag. The prediction accuracy is high because players hold inputs for multiple frames. GGPO style rollback is the industry standard for fighters in 2024. Adding even 3 frames of artificial input delay, which lockstep requires, is a dealbreaker for the genre's competitive audience.

200 unit RTS:
Use deterministic lockstep with input delay and command turns. Your reasons:
State size: 200 units with full AI/path state makes save/restore expensive (hundreds of KB per frame snapshot). Rollback's ring buffer and re simulation cost would spike frame time unacceptably.
Genre tolerance: RTS players are clicking to direct units over 1, 5 second timescales. 3, 6 frames of input delay ( 100, 200 ms at 30 Hz command turns) is imperceptible on unit orders.
Network traffic: You only send input commands, not world state. Even 200 unit RTS commands are a few KB per command turn.
Historical precedent: Every major RTS (Warcraft III, StarCraft II, Age of Empires, Command & Conquer) uses deterministic lockstep. The architecture is proven at scale.
Determinism investment: RTS games already require fixed point arithmetic and deterministic ordering for lockstep. The investment yields a bonus: perfect replay files (store all inputs, replay is bit exact) and clean desync detection via checksum.

Pitfalls.

1. Using floating point math in your simulation and wondering why clients desync.
Fix: Switch the simulation layer to fixed point integers. Keep floats in rendering only (interpolated visual positions, particle effects). The simulation should never touch float or double.

2. Using a different input delay on different connections instead of a fixed global delay.
Fix: Lockstep input delay must be the same for all players. If you dynamically adjust delay per connection, players on a low latency connection get a different delay than those on high latency, which means the simulation runs differently for each player, breaking determinism. Set one global delay at match start based on the highest measured latency.

3. Trying to roll back 20+ frames in a complex simulation and wondering why you get frame spikes.
Fix: Rollback windows above 10 frames are expensive. Measure re simulation cost for your worst case simulation step. If 8 frames of rollback would exceed your frame budget, rollback is the wrong model. Switch to lockstep, or radically simplify the simulation step.

4. Forgetting to save and restore RNG state in rollback snapshots.
Fix: Your snapshot must include the full RNG state. If you restore position and health but leave the RNG at its current position, re simulation produces different random numbers than the original run, causing simulation divergence even when inputs match.

5. Iterating over non deterministic collections (HashMap, HashSet) during simulation.
Fix: Sort entities by a stable ID before processing, or use sorted containers. This is subtle and shows up as rare, hard to reproduce desyncs.

6. Assuming lockstep scales infinitely with more players.
Fix: Lockstep's stall time grows with the number of players and their maximum latency. In a 4 player RTS, you wait for the slowest player every command turn. For 8+ players, this becomes painful. Mitigations: increase command turn size (reduces frequency of waits), increase input delay, or drop to a client server model where the server validates and batches inputs.

7. Not validating determinism with checksums during development.
Fix: Add a checksum of the full simulation state every N frames. Log it. If two clients ever diverge, this catches it immediately. Without checksums, you'll ship subtle non determinism bugs that users only notice as "sometimes the game desyncs for no reason."

8. Implementing rollback but keeping authoritative server state that conflicts with predicted state.
Fix: Rollback is typically peer to peer. If you mix it with a server authoritative model, you need to decide: does the server roll back too? Does the client roll back to server state, or vice versa? These are valid designs (server side rollback), but they require explicit architecture decisions, not accidental combination.

Terms Used.
Deterministic simulation: A simulation where identical inputs always produce identical outputs, bit for bit, regardless of hardware or execution timing.
Fixed point arithmetic: Integer arithmetic where a virtual decimal point is tracked in software (e.g., 1/1000 units), ensuring perfectly deterministic math across all platforms.
Lockstep: A synchronization model where all peers must submit inputs before any peer advances the simulation. No prediction; no latency hiding.
Input delay (artificial latency): Intentionally delaying when an input takes effect in the simulation, to give the network time to deliver remote inputs before they are needed.
Command turn: A larger unit of simulation time (often multiple render frames) over which inputs are batched. Common in RTS lockstep to reduce synchronization frequency.
Rollback: A synchronization model where each peer simulates ahead using predicted inputs, then rewinds and re simulates when real inputs arrive and differ from predictions.
GGPO: "Good Game Peace Out", Tony Cannon's open source rollback netcode library, the reference implementation of rollback for fighting games.
State snapshot: A complete copy of all simulation data at a given frame, used by rollback to restore prior state.
Rollback window: The maximum number of frames the rollback system can rewind. Typically 8, 10 frames; larger windows increase snapshot memory and re simulation cost.
Re simulation: Running the simulation forward again from a restored snapshot, applying correct inputs. The per frame simulation cost multiplied by the rollback depth.
Desync: A state where two clients' simulations have diverged, they have different state despite receiving the same inputs. Usually caused by non determinism bugs.
Checksum validation: Hashing the simulation state at regular intervals and comparing hashes across peers to detect desync.
Deterministic RNG: A pseudo random number generator seeded identically on all peers, advanced only in response to deterministic simulation events.
Peer to peer (P2P) rollback: Rollback without a server in the critical path, peers exchange inputs directly and both simulate identically.
Prediction accuracy: How often a rollback system's guess about remote inputs matches the real input. High accuracy means fewer rollbacks; common in genres with sustained inputs.

Going Deeper.

Before the next rung, do these to solidify this one:
Implement the toy simulation from the workflow section in a language you're comfortable with. Make it actually transmit over localhost sockets with artificial 100 ms delay ( before send). Watch the lockstep version stall visibly. Watch the rollback version predict and correct. This is worth more than reading ten articles.
Read the GGPO documentation and source code. Cannon's original design notes are still available and explain the problem with unusual clarity. Even if you never use GGPO directly, the reasoning is illuminating.
Try to desync your deterministic simulation on purpose. Add to one code path. Watch checksums diverge. Then fix it. Experiencing desync bugs hands on builds the intuition for why determinism discipline is so strict.
Read about StarCraft II's networking architecture. Blizzard's GDC talks and blog posts describe their fixed point simulation, command turn system, and how they handled desync detection at scale. It is a masterclass in production lockstep.
Explore GGRS (the Rust rollback library) or Bevy GGRS if you work in that ecosystem. The API surface reveals what a production rollback system needs: session management, input confirmation, frame advantage calculation, spectator support.

You have now internalized the two great families of synchronization: wait for everyone (lockstep) and predict and correct (rollback). Both are built on the same foundation, deterministic simulation, and each is the right answer for a different genre and scale. Neither is universally superior; the choice is an engineering tradeoff that must be made with eyes open.

The final rung, L10, Architecting the Whole System, zooms out from these individual mechanisms and asks: how do all of the pieces you've studied (transport, authority models, lag compensation, fairness, lockstep, rollback) compose into a complete, shippable multiplayer system? What are the seams? Where do the models break down under real production conditions, players behind NAT, regional server distribution, anti cheat, live patching of a running game? L10 is where the individual techniques become a unified architecture.


Part 14. Architecting The Whole System.

L10, Matchmaking, Anti Cheat, and Choosing the Right Model.
The architect's burden: every networking decision you make is a bet, on your players' latency, on your budget, on your genre's tolerance for imperfection, and this lesson teaches you to place those bets consciously.

Tier: Master Lesson handle: Given a game concept, produce a one page architecture decision: topology, authority model, what to sync, prediction/interpolation choices, lockstep vs rollback call, a matchmaking sketch, and a defense in depth anti cheat plan, each justified against the genre's latency budget, player count, and cost.

Intuition.

Imagine you are the city planner for a brand new metropolis. You have been handed a blank map, a finite budget, and a list of requirements: a hundred thousand people need to commute to work in under thirty minutes, nobody can cheat the toll system, and the roads must not collapse under rush hour load. You could copy another city's layout, but if their city was designed around light rail and yours needs highways, you will build something expensive and broken.

Multiplayer game architecture is exactly that planning problem. Every choice, where authority lives, how state travels across the wire, how players find each other, how you stop cheaters, interacts with every other choice. A first person shooter and a turn based card game share almost no architecture, even though both send bytes across a network. The master level skill is not memorizing one correct blueprint. It is knowing which blueprint fits which city, and being able to defend that choice in writing before you lay a single road.

This final lesson is about developing that judgment. We will walk through each dimension of the architecture decision, show you how the dimensions interact, and then hand you a repeatable procedure for producing your own one page architecture brief on demand.

What's Actually Happening.

The Architecture Dimensions.

There are six interrelated dimensions every multiplayer system lives in. Change one and at least two others shift. Understand all six and you can navigate any genre.

1. Topology, where computation lives

Your three practical options are peer to peer (P2P), authoritative dedicated server, and a hybrid that offloads some simulation to a relay or listen server while a dedicated service handles trust critical logic.

Pure P2P means one player's machine is simultaneously a client and a partial server for every other player. Latency between players in the same region can be very low because packets travel directly rather than bouncing through a data center, but you hand authority to untrusted machines and you get NAT traversal headaches on every connection. Fighting games and retro style console games use this model with rollback netcode precisely because the player count is tiny (often just two) and the latency savings matter enormously at the frame level.

Dedicated servers mean a neutral, rented machine runs the simulation. Every client sends inputs to the server; the server updates the world and fans state back out. You gain authoritative anti cheat, predictable routing (all traffic touches one host), and the ability to log everything for debugging. You pay for that machine 24 hours a day whether players are there or not, and you introduce at minimum one network hop between any two players.

Hybrid architectures are common in large scale games. A matchmaking and relay service (like Valve's SDR, or Epic's EOS) connects players without exposing their IP addresses, handles NAT traversal, and routes packets through low latency PoPs. The simulation authority might still live on a dedicated fleet, or on a trusted listen server in casual modes.

The dimension that most tightly constrains topology is player count. Two players? P2P with rollback is viable. Sixty four players in a battle royale? You need dedicated servers. A thousand players in an MMO zone? You need zone sharded dedicated clusters plus an inter zone message bus.

2. Authority model, who is trusted to decide what

Authority is not binary. You can be selective. In most competitive shooters the server owns all hit detection, position, and ability outcomes, but clients own their camera angles completely (since there is nothing gameplay relevant the server needs from it). In an MMO, the server owns combat resolution but the client owns cosmetic emotes without any server confirmation at all.

The rule of thumb: anything that affects other players or game economy must flow through a trusted authority. Anything that only affects local experience, visual effects, audio, UI, can be handled entirely on the client.

Full server authority maximizes security but introduces latency for everything, because the client must wait for the server's confirmation before showing results. This is why lag compensation exists: the server rewinds its history to evaluate a player's shot from the player's perspective at the time the input was generated, then confirms or denies it. The client, meanwhile, showed the hit immediately (client side prediction). Authority says the server decides. Prediction says the client shows the likely result fast.

3. What to sync, the state selection problem

You cannot send everything every frame. Even with generous bandwidth, most game state is irrelevant to most players most of the time. The professional approach is an interest management system, sometimes called an area of interest (AoI) or relevancy filter.

In a battle royale with 100 players spread over four square kilometers, a player near the north coast needs position updates for the twelve players within 300 meters, not the other 88. The server tracks proximity (or sector membership, or spatial hash buckets) and per client relevancy lists, then sends only the delta for relevant entities.

What you choose to sync affects bandwidth budget directly. A typical competitive shooter might budget 20, 40 KB/s upstream per player (inputs) and 40, 80 KB/s downstream per player (world state), though these numbers vary significantly by design. An MMO with large player counts in a zone must be far more aggressive: 2, 5 KB/s downstream per client is common. You achieve that by sending lower frequency updates for distant entities, batching changes, and compressing state aggressively.

The state you choose to sync also affects what you can predict and interpolate. If you do not send velocity alongside position, interpolation is harder. If you do not send animation state, other clients stutter when a player suddenly reverses direction.

4. Prediction and interpolation choices

By now from earlier rungs you understand dead reckoning, client side prediction with server reconciliation, and entity interpolation. At the architecture level, the question is: where do you apply each, and how aggressively?

For the local player, you nearly always want full client side prediction of movement and ability use, with server reconciliation correcting divergence. The feel of control is non negotiable for retention.

For remote players, interpolation is safer than prediction. You buffer a small window (commonly 100, 150 ms worth of snapshots) and smoothly advance through it. Prediction of remote players is risky, if you guess wrong about another player's dodge and show a miss on your screen, the corrective snap is jarring and confusing.

High speed projectiles (hitscan weapons, fast bullets) require a different approach: the server uses lag compensation, rewinding its history to the firing player's interpolation point and doing the hit test there. This lets two players with 80 ms RTT each consistently register hits without waiting for the server's frame to catch up.

5. Lockstep vs rollback

This choice is almost entirely determined by genre and player count.

Lockstep means all clients hold the exact same simulation and advance one tick only when inputs from all participants have arrived. It guarantees perfect determinism at the cost of being held hostage by the slowest connection. For games with a small number of players (2, 8), stable connections, and complex shared simulation (an RTS where thousands of units must behave identically on every machine), lockstep remains viable if you add input delay to mask the wait. A 4 player RTS on a local network with 20 ms round trip can add 3 frame input delay and feel perfectly responsive.

Rollback means each client speculatively advances using its best guess of remote inputs, then rewinds and re simulates when real inputs arrive. It absorbs packet jitter gracefully and tolerates higher latency than lockstep, at the cost of computation (you may re simulate 8 frames per frame) and the requirement that your entire game simulation is deterministic and snapshottable. Fighting games at 60 fps can sustain rollback up to 7, 8 frames of compensation before mispredictions become visually disruptive.

For anything above 8, 16 players, neither lockstep nor rollback is practical in a full simulation sense. You switch to a client server model where the server is the single authoritative simulation and clients are thin renderers of server state. Large scale games do not rollback 64 simultaneous players' inputs; they predict the local player only and interpolate everyone else from authoritative server snapshots.

6. Cost model, the fleet economics

Dedicated servers cost money per CPU hour. Matchmaking that fills servers efficiently is the primary cost lever.

A server running at 10% capacity because you spawned it too eagerly costs the same as one running at 90%. Modern fleet management responds to demand: you pre warm capacity before known traffic peaks, scale down rapidly after, and set hard floors for regional availability so players in lower traffic regions still find a game.

Cloud providers (AWS, GCP, Azure) offer spot/preemptible instances at significant discounts, but games cannot tolerate a server eviction mid match. The professional pattern is to run baseline fleet capacity on reserved or on demand instances and spin spot instances only for overflow that can tolerate a small risk of restart (or you handle this with session migration, which is complex).

Dedicated game server orchestration platforms (Agones on Kubernetes, AWS GameLift, Multiplay / Unity Gaming Services, Edgegap) abstract fleet lifecycle. At minimum, you need: allocation of a server when a match is created, health monitoring, session teardown when a match ends, and metrics aggregation so you can tune fleet size over time.

A rough rule: if your game runs at 20 ticks/second and each tick costs 1 ms of CPU time to simulate 16 players, a single modest server core can handle roughly 50 concurrent matches. The practical limit per machine is well below theoretical, OS overhead, network I/O, and GC spikes eat headroom. Plan for 60, 70% utilization headroom and you will not scramble during spikes.

Matchmaking.

Matchmaking is a queuing problem masquerading as a social problem. At its core, you want to group players such that match quality is high (everyone has a fair, engaging game) and wait time is low (players do not leave the queue in frustration). These goals pull in opposite directions: perfect quality requires waiting for exactly the right eight players; zero wait means taking whoever is available right now.

Skill rating

The dominant approach in competitive games is some variant of TrueSkill or Elo. Elo is simpler and works well in 1v1. TrueSkill (Microsoft Research, circa 2007) extends to team games by modeling each player as a Gaussian distribution over true skill, a mean (mu) and an uncertainty (sigma). After each match, mu shifts toward the correct value and sigma shrinks. New players have high uncertainty, so they are placed in matches that maximize information gain, not just skill match quality.

At the architecture level, the matchmaker is a service (not a game server). It maintains a queue of players, continuously tries to assemble groups that satisfy quality constraints, and fires a match creation request to the fleet manager when a valid group is found. The constraints are typically expressed as a score function over the group, and the acceptable range of that score widens as wait time increases, this is the "ticket aging" pattern. A player who has waited 45 seconds should be matched with a slightly wider skill range than one who just queued.

Latency based pooling

Skill alone is not enough. A 100 ms RTT match between two players on the same continental region is very different from a 300 ms RTT match with one player in São Paulo and one in Seoul. The matchmaker must factor in estimated inter player latency, which you get by measuring ping from each client to regional PoPs or actual game servers during the queue period.

Common approaches: hard region locks (APAC, EU, NA), soft pools with latency thresholds that expand under low population, and dedicated latency tier servers (players with 30 ms to a PoP get matched together on that PoP's server).

Parties

When a premade group queues together, they are treated as a unit for skill purposes. The usual approach is to take the highest skilled member's MMR and apply a party bonus to account for coordination advantage (premade teams outperform solo queue teams at equivalent individual MMRs). The matchmaker then searches for opponent groups of similar effective MMR.

The tricky cases: a 5 player premade in a 5v5 game should be matched against another 5 player premade whenever possible. Mixed queues (3 friends + 2 randoms vs another such group) require the matchmaker to treat the premade sub group and the solo players as distinct units for skill modeling.

Backfill

When a player disconnects during a match, the remaining players are stuck in a degraded game unless the matchmaker can find a replacement quickly. Backfill is a second class ticket: a player who accepts a backfill slot knows they are joining an in progress match, at a disadvantage, with none of the pre match social rituals. This reduces backfill acceptance rates. Incentivizing backfill (bonus rewards, shortened wait for their next queue) is a common retention technique.

Architecturally, backfill is a separate queue with its own priority lane. The match server signals the fleet manager that a slot is open; the fleet manager creates a backfill ticket; the matchmaker ages this ticket fast (wide skill/latency thresholds immediately) because the match has already started and every second counts.

Anti Cheat: Defense in Depth.

No single anti cheat measure is sufficient. Cheaters are adversarial and rational, they find the weakest point and exploit it. Defense in depth means layering multiple independent protections so that bypassing one layer is not sufficient.

Layer 1: Server authority

The most powerful anti cheat measure is making the server the only machine whose decisions count. If the server performs all hit detection, no amount of client side aimbotting gives a cheater infinite range or wallhacks that let bullets pass through terrain, the server simply validates the shot and rejects impossible ones.

Server authority costs latency and computation. You pay it by designing your server side validation to be permissive within realistic human capability. A player who fires at a target 80 ms ago should register a hit under lag compensation. A player whose bullet travels through a solid wall should not. The server maintains an authoritative collision mesh and evaluates all hit queries against it.

Layer 2: Input validation

Even when the server is authoritative, clients send inputs that the server must trust to some degree. A movement input of "move north at 10 units/tick" is reasonable. A movement input of "teleport to coordinates 4000, 0, 4000" should be rejected. Input validation means the server checks every incoming message against physically and mechanically plausible bounds before applying it to the simulation.

Rules to validate: maximum speed per tick (extrapolate what a player could achieve with maximum acceleration from their last known velocity), weapon fire rate (never faster than the weapon's designed RPM), ability usage (not before cooldown expires), and resource transactions (you cannot spend gold you do not have).

The failure mode here is overly strict validation rejecting legitimate inputs from players with high jitter. A player on a mobile connection might skip a tick due to a burst of packet loss, then catch up with a slightly larger than normal positional delta. Your validation must tolerate a plausible catch up window without rejecting the input entirely.

Layer 3: Statistical detection

Some cheats cannot be caught by validation alone. An aimbot that automatically snaps to enemy heads might always produce technically valid shots (the accuracy is just inhuman). A speed hack that caps at 105% of normal speed (just above the validation threshold) slowly accumulates distance.

Statistical detection runs offline or asynchronously. You log raw input timelines, aim velocity changes, reaction times between "enemy appeared" and "weapon fired," and hit rate broken down by range and target motion. You run these metrics against baseline distributions (from known clean players) and flag statistical outliers for human review or automated banning.

The most reliable statistical signals: superhuman reaction time ( 80 ms consistently), aim velocity that changes instantaneously (human aim has inertia even with very fast mouse movements), hit rate at long range against moving targets far exceeding top percentile human performance, and unusually symmetric or periodic input patterns (aimbots often have quantized step sizes).

Automated banning on statistical signals alone is dangerous, the false positive rate matters. The production pattern is to accumulate evidence, assign a suspicion score, and trigger a higher scrutiny review window (more detailed logging, secondary checks) before an automated ban. Hard bans are issued when confidence is very high or when a human reviewer confirms.

Layer 4: Client integrity

Even with server authority, you want to deter client side modifications because they affect a cheater's screen (wallhacks, ESP overlays showing enemy positions through walls) even if they cannot affect outcomes. Client integrity checks attempt to detect modified game binaries, injected DLLs, or memory that has been tampered with.

Kernel level anti cheat (Riot Vanguard, Easy Anti Cheat in kernel mode, BattlEye) runs at ring 0 and can observe system memory and loaded drivers directly. This is highly effective but controversial because it requires trust, a kernel driver has more access to your machine than any user space application, and bugs in it are OS destabilizing. Many players object to kernel AC on principle.

User space integrity checks are weaker but less invasive: hash the game binary at startup, check for known injector signatures in process memory, monitor for unexpected DLL loads in the game's process. Cheaters work around these within days of a game's release; the value is raising the barrier for casual cheaters, not stopping determined ones.

Layer 5: Encryption and obfuscation

Network traffic between clients and servers should be encrypted (TLS or DTLS for UDP) to prevent packet injection and replay attacks. A cheater who can forge packets to the server and have the server accept them bypasses all client side measures. Encryption forces the attacker to compromise the server endpoint or obtain the session keys, both much harder.

Obfuscation of game state sent to clients: in games with fog of war, only send state the client legitimately sees. If the server sends all player positions to all clients and just lets the client render only the visible ones, any player with a modified client can read the memory and build a minimap ESP. The server must cull invisible state before sending. This is both a bandwidth optimization and an anti cheat measure.

Putting It Together: Architecture Selection by Genre.

Here is how the dimensions converge for representative genres.

Competitive FPS (e.g., 5v5 tactical shooter)

Topology: dedicated servers, mandatory. No P2P for competitive integrity. Player count is small enough that a single server handles the match.

Authority: full server authority on positions, hit detection (with lag compensation), economy. Clients predict local movement only.

Sync: positional snapshots at 60, 128 Hz server tick rate for nearby players. No AoI needed at 10 players. Bandwidth budget: 40, 80 KB/s downstream per client.

Prediction/interpolation: local player fully predicted; remote players interpolated from 64, 100 ms buffer.

Lockstep vs rollback: neither, dedicated server model. No lockstep; rollback only for local player prediction and reconciliation.

Matchmaking: skill first (TrueSkill variant), hard regional pools, latency cap of 80 ms preferred.

Anti cheat: server authority on all outcomes + lag compensation, strict input validation (fire rate, movement speed), kernel or user space client integrity, statistical aim analysis, DTLS encryption.

Battle Royale (e.g., 100 player)

Topology: dedicated servers. One large server per match (or two three physical machines per match with state partitioning for very large maps).

Authority: server authoritative but with some relaxation on movement (clients have more positional control due to scale), strict authority on damage and loot.

Sync: heavy AoI. Players only receive updates for entities within a relevancy radius. Distant players may update at 5, 10 Hz instead of 30 Hz. Bandwidth budget must be kept aggressive, 20, 40 KB/s downstream per client.

Prediction/interpolation: local player predicted; remote players interpolated at variable frequency based on distance.

Lockstep vs rollback: neither.

Matchmaking: skill optional (many BR games use casual no skill sort matchmaking, or very light MMR). Primary concern is server fill (100 players needed) and regional latency. Backfill is uncommon due to late join being unfair in a shrinking zone game.

Anti cheat: server authority on all damage. Statistical detection is critical because at 100 players the statistical signal is strong (you have a large baseline). Cull fog of war state strictly on the server, ESP hacks are the number 1 cheat in this genre.

Real Time Strategy (e.g., 2v2 up to 4v4)

Topology: P2P with deterministic lockstep or rollback, OR dedicated server with authoritative simulation. Historically, RTS used P2P lockstep because the simulation complexity (thousands of units) was cheaper to run on each player's machine than on a server. Modern titles increasingly use dedicated servers to enable spectators, replays, and anti cheat.

Authority: in P2P lockstep, every client is fully authoritative and you depend on determinism for consistency. In dedicated server mode, server owns all unit positions and combat outcomes.

Sync: in P2P lockstep, only inputs are shared (extremely low bandwidth, a few bytes per tick). In dedicated server, full unit state must stream to clients, which is expensive at large unit counts. Spatial AoI helps if the map is large.

Prediction/interpolation: in lockstep, no prediction is needed, you wait for inputs before advancing. In dedicated server mode, you can predict unit movement locally.

Lockstep vs rollback: lockstep with input delay remains common for small player count (2, 4) where the network is stable. Rollback is viable if your simulation can snapshot and re simulate cheaply, which is hard when you have tens of thousands of interacting entities.

Matchmaking: skill first (1v1 and 2v2 ladder). Latency is critical, high latency in lockstep means high input delay for all players. Hard latency cap ( 120 ms RTT) above which you offer a choice: play with high delay or cancel.

Anti cheat: determinism verification (each client hashes simulation state at agreed intervals and shares hashes, divergence means someone is running a different simulation). Resource validation on the server. Map hack prevention (in P2P mode, you cannot hide fog of war information from a player's own machine, this is a fundamental limitation of P2P).

Turn Based Card Game (e.g., 2 player online)

Topology: P2P is viable for very casual play; dedicated relay for competitive. The relay need not simulate, it just routes messages.

Authority: server validates turn legality (did you play a card you own? Is it your turn? Is the effect legal given current board state?). The server is basically an arbiter, not a full simulation host.

Sync: extremely low bandwidth. A turn is a few hundred bytes. Updates happen once per player action, not per frame.

Prediction/interpolation: not applicable in the traditional sense. The UI animates the effect of a played card locally; the server confirms legality. If the server rejects, you undo the animation (rare).

Lockstep vs rollback: not applicable.

Matchmaking: skill first. Latency budget is loose (hundreds of milliseconds per turn are acceptable). Regional pools optional, the game is globally playable.

Anti cheat: server holds the canonical deck for each player. The client cannot invent cards. All play actions are validated against the server's known game state. Client integrity is less critical, you cannot aimbot a card game.

The Workflow (copy this).

Use this procedure every time you need to produce an architecture decision for a game concept.

Step 1: Identify genre constraints (5 minutes)

Write down three numbers: maximum tolerable input to result latency (what the genre's feel requires), concurrent player count per match, and expected total concurrent players at launch. These three numbers are your architectural forcing functions. A 60 Hz fighting game needs 100 ms end to end. A card game tolerates 500 ms. Those answers nearly determine the topology before you touch anything else.

Step 2: Choose topology

Apply this decision tree:
2, 16 players, latency critical, same region: P2P with rollback is viable. Consider dedicated relay for NAT and anti cheat.
2, 128 players, competitive or economy sensitive: dedicated server, mandatory.
1,000+ players per zone: sharded dedicated clusters.

If you choose dedicated server, sketch your fleet: one machine per match, or many matches per machine? At what tick rate? This determines CPU and bandwidth cost per concurrent player.

Step 3: Assign authority

List every game system (movement, combat, economy, cosmetics, chat). For each, mark it server authoritative or client autonomous. Default to server authoritative; only move to client autonomous when (a) the outcome does not affect other players AND (b) the bandwidth or latency cost of server round trip is prohibitive.

Step 4: Define what to sync

For each category of game object (players, enemies, projectiles, interactables, terrain changes), decide: at what frequency (Hz), over what distance (AoI radius or zone), and at what fidelity (position only? velocity? animation state?). Estimate peak downstream bandwidth per client and make sure it fits your budget.

Step 5: Prediction and interpolation policy

For the local player: full client side prediction with server reconciliation? Yes, unless the game is turn based.
For remote entities: interpolation buffer size? (Rule of thumb: 1.5 no your median RTT, rounded to a round number of ticks.)
For projectiles: client side visual only, with server lag compensation for hit confirmation?

Step 6: Lockstep vs rollback (if P2P or small player count)

If P2P: is your simulation fully deterministic and snapshottable cheaply? If yes, rollback. If simulation is too complex to snapshot, lockstep with input delay.
If dedicated server: this question becomes "how aggressively do I predict the local player?" which you answered in step 5.

Step 7: Matchmaking sketch

Define: skill metric (Elo? TrueSkill? casual no MMR?), regional pool strategy, latency cap, party handling rules, backfill policy, and how tickets age (what parameters relax as wait time increases). Write one paragraph, not a full spec.

Step 8: Anti cheat plan

For each cheat category relevant to your genre (aimbot, ESP/wallhack, speed hack, teleport, economy exploit, packet injection), identify which defense layer stops it:
Server authority stops: teleport, invalid resource transactions, impossible fire rate.
Input validation stops: speed hacks just above threshold, out of bound actions.
Statistical detection catches: aimbot, subtle speed hacks.
Client integrity deters: memory editing, DLL injection.
Encryption stops: packet injection, replay attacks.
State culling stops: ESP from server side data.

Mark which layers you will implement at launch vs post launch. This is honest: a small studio may ship with server authority + input validation + encryption and add statistical detection after the game has enough data to build baselines.

Step 9: Write the one page brief

One section per dimension. Each section: decision in bold, then two to three sentences of justification referencing genre latency budget, player count, or cost. Keep it to a page, the discipline of brevity forces clarity.

Produce the Artifact.

Here is a worked example that demonstrates the procedure. The game concept: a 6v6 hero shooter (abilities, cooldowns, team based objectives), targeting PC and console, competitive ranked mode.

Architecture Decision Brief: 6v6 Hero Shooter

Topology: Dedicated authoritative server per match, hosted on a cloud fleet (e.g., GameLift or Agones). No P2P. Competitive integrity requires a neutral host. At 12 players per match and assumed 50,000 concurrent players at launch, peak fleet demand is 4,200 active matches. Single server per match; approximately 30, 40 matches per physical 4 core server instance at 64 Hz tick rate.

Authority model: Server owns all movement (with lag compensation for hit detection), all ability outcomes, all damage/healing transactions, all spawn/death events. Clients own camera orientation and UI state only. Local player movement is fully predicted client side and reconciled against server authoritative position at each tick.

What to sync: All 12 player positions at 64 Hz (full match, no AoI, player count is too low to need culling). Ability state, cooldowns, and health synced on change events rather than every tick. Projectile visuals are client side only; hit results come from server lag compensation. Estimated downstream bandwidth: 50, 70 KB/s per client.

Prediction/interpolation: Local player: full movement prediction + reconciliation. Remote players: interpolation with 100 ms buffer (1.5 no target median RTT of 65 ms). Hitscan weapons: server rewinds 100 ms of position history to evaluate shots at the firing client's interpolation point.

Lockstep vs rollback: Not applicable (dedicated server model). Local player uses client side prediction with rollback on misprediction. No distributed lockstep.

Matchmaking: TrueSkill 2 variant for ranked; separate MMR per hero role (tank, damage, support). Regional pools: NA, EU, APAC, SA, with soft cross region fallback after 90 seconds at ±200 ms RTT cap. Party handling: up to 6 player premade matched against equal size premade wherever possible; MMR adjusted by +5% per organized player above 3. Ticket aging: skill range expands ±50 MMR every 15 seconds after 45 seconds in queue. Backfill: enabled for casual mode; disabled for ranked (match aborts if a player disconnects in first 30 seconds, restarts with a fresh queue).

Anti cheat (defense in depth):
Layer 1 (Server authority): All hit detection server side with lag compensation. No client can report a kill directly. Economy transactions (unlocks, XP) only from server signed events.
Layer 2 (Input validation): Velocity cap per tick (110% of maximum hero speed to allow brief catch up). Ability fire rate hard capped at designed RPM server side. Out of bounds position rejection.
Layer 3 (Statistical detection): Offline analysis pipeline: reaction time distribution, aim snap velocity, hit rate by range and target velocity. Flag accounts exceeding 3 sigma on two or more metrics for human review. Auto ban at launch only for deterministic violations (fire rate, teleport). Statistical bans deferred until enough data for reliable baselines.
Layer 4 (Client integrity): User space binary hash check at launch. Known injector detection at startup. Kernel AC under evaluation for post launch competitive season.
Layer 5 (Encryption): DTLS for game UDP traffic. TLS for matchmaking and account services. Fog of war: server culls invisible enemy positions from client snapshots (abilities and effects behind walls not transmitted).

That is a one page architecture decision. Notice what it does not have: implementation code, vendor specific API calls, or speculation about systems you did not decide yet. It answers each dimension, gives the reason, and is specific enough that an engineer can start building from it.

Now produce your own for a game concept of your choice. Use the 9 step workflow. Time yourself, you should be able to produce a draft in 20, 30 minutes once the framework is internalized.

Pitfalls.
Choosing topology by familiarity, not by genre requirements. A developer who learned on Unity Netcode defaults to dedicated server for a 2 player fighting game, then wonders why the latency feels bad.
Fix: Start every new project by writing down the latency budget and player count before opening any networking library.
Treating server authority as an on/off switch. Teams either put everything on the server (slow, expensive) or declare "we'll do server authority for important stuff" without defining what counts as important.
Fix: Make a table: every game system, marked server authoritative or client autonomous, with a one line reason. If you cannot write the reason, you have not decided.
Underestimating bandwidth at scale. A design that works at 100 concurrent players may cost ten times the expected bandwidth at 100,000 because nobody calculated per client data rate early.
Fix: Do the bandwidth math in step 4 of the workflow, always, before writing code. Per client KB/s no max concurrent players = your infrastructure cost driver.
Matchmaking that optimizes only for skill. A perfectly skill matched game that connects a player in Nairobi to a server in Oregon at 300 ms RTT is worse than a slightly less balanced match at 40 ms.
Fix: Always include latency as a first class constraint in the matchmaker, not an afterthought. Hard cap RTT, then optimize skill within the viable pool.
Anti cheat theater, implementing visible but ineffective measures. Adding a client side hash check that can be bypassed in 20 minutes by any experienced cheater, then calling the game "anti cheat protected."
Fix: Assess each measure against a realistic attacker model. Ask: "if a motivated cheater spends a week on this, does it still stop them?" If not, treat it as a deterrent against casual cheaters only, and plan a deeper layer.
Ignoring the backfill user experience. Backfill is added as an afterthought and players who join in progress matches feel punished (they load into a losing game mid round).
Fix: Design the backfill experience explicitly: what information do they see before accepting, what rewards offset the disadvantage, and can they decline without penalty.
Locking the tick rate before profiling. Teams commit to 128 Hz servers because Valve's CS:GO used it, then discover their server costs doubled without measurable player experience improvement in their genre.
Fix: Profile what tick rate your genre actually needs. Most hero shooters are indistinguishable to players above 64 Hz. Run both and measure. Server cost scales linearly with tick rate; feel improvements do not.
Building fleet scaling reactively. You scale up after players are already experiencing queues longer than two minutes, which means you lost them before the fix landed.
Fix: Build predictive scaling from day one. Feed matchmaking queue length into your fleet scaling signal, and pre warm capacity 5, 10 minutes before predicted peaks (historical traffic patterns, scheduled events).

Terms Used.
Topology: The physical arrangement of computation, which machines run what logic and how clients connect to them.
Dedicated server: A neutral, continuously running machine that hosts and simulates a match without any player's machine being directly involved in the simulation.
P2P (peer to peer): A topology where player machines connect directly to each other, with one or more acting as partial hosts for the simulation.
Authority model: The assignment of which machine or service has final say over each piece of game state.
Lag compensation: Server technique that rewinds historical position state to evaluate a past moment in time (e.g., when a shot was fired), allowing accurate hit detection despite network latency.
Area of Interest (AoI): A relevancy filter that limits which entities the server sends to each client, based on proximity or zone membership.
TrueSkill: A Bayesian skill rating system from Microsoft Research that models each player as a Gaussian distribution (mean and variance) to handle team games and uncertainty in skill estimation.
Ticket aging: The matchmaking pattern where acceptable match quality parameters (skill range, latency cap) gradually relax as a player's queue time increases.
Backfill: The process of finding a replacement player to join an in progress match after another player disconnects.
Defense in depth: A security principle where multiple independent layers of protection are stacked so that circumventing one layer is insufficient to succeed.
Input validation: Server side verification that each incoming client input is within physically and mechanically plausible bounds before applying it to the simulation.
Statistical detection: An anti cheat approach that analyzes distributions of player behavior over time and flags statistical outliers indicative of automation or hacking.
Client integrity check: A software mechanism that detects modification of game binaries or injection of unauthorized code into the game process.
DTLS: Datagram Transport Layer Security, a cryptographic protocol that provides TLS equivalent encryption for UDP traffic.
State culling: The practice of the server omitting game state from client snapshots that the client has no legitimate reason to see (e.g., enemy positions behind fog of war).
Fleet orchestration: The automated management of game server lifecycle, allocation, health monitoring, session teardown, and scaling, often via platforms like Agones, GameLift, or Multiplay.
Agones: An open source Kubernetes based platform for running dedicated game server fleets.
Pre warming: Spinning up server capacity in advance of predicted demand peaks, rather than waiting for demand to arrive.
Input delay (lockstep): Intentional delay between a player's input and its application in a lockstep simulation, used to hide the wait for remote inputs within the window of the delay.
Rollback: A netcode technique where each client speculatively advances the simulation using predicted inputs, then rewinds and re simulates when real inputs arrive from remote peers.
Determinism: The property of a simulation that produces identical output from identical input on any machine, required for both lockstep and rollback to work correctly across clients.
Spatial hashing: A data structure that partitions space into a grid of buckets, used for fast proximity queries in AoI systems.
Elo: A simple skill rating system where points flow between players based on match outcomes, weighted by the rating difference between them.
Matchmaking ticket: A queued record representing a player (or party) seeking a match, carrying their skill rating, latency measurements, preferences, and time in queue.
SDR (Steam Datagram Relay): Valve's network of relay PoPs that route game traffic without exposing player IP addresses and measure real time inter PoP latency.

Going Deeper.

Practice this:
Take three games you play regularly and write a one page architecture brief for each, as if you were designing them from scratch. Then look up whatever technical postmortems or GDC talks exist about those games' actual architecture and compare your brief to reality. The discrepancies are your learning.
Prototype one piece of the matchmaking system: build a simple queue with skill rating, ticket aging, and a latency constraint. Run a simulation with random player arrivals, vary the aging rate, and observe how average wait time and average match quality trade off. This gives you intuition no amount of reading provides.
Read Valve's developer pages on Source engine networking and their SDR documentation. Read the Riot Games engineering blog posts on their anti cheat work in Valorant. Read the Halo Reach and Halo 5 GDC talks on dedicated server fleet management. These are primary sources from teams that solved these problems at scale.
Build a toy game server that does input validation: receive movement inputs, validate them against speed caps and physics plausibility, and log rejections. Watch what happens when you introduce artificial latency and jitter on the client side, does your validation become too strict and start rejecting legitimate inputs from lagging players?
For anti cheat practice, set up your own game instance and write a simple speed hack against it, then try to catch it with the statistical detection principles from this lesson. This attacker mindset exercise is worth more than a semester of passive study.

What comes next, your own coaching

You have climbed all ten rungs. You understand the socket layer, reliability over UDP, game clocks, snapshot delta coding, client side prediction, lag compensation, entity interpolation, large scale state management, the lockstep vs rollback decision, and now the full system architecture view. That is the complete map.

But mastery in engineering is not a destination, it is a practice. The field moves. QUIC as a transport substrate is gaining traction and may displace raw UDP+custom reliability in some contexts within the next few years. WebTransport is opening low latency options for browser based games. Prediction algorithms are borrowing from ML to make smarter guesses about player intent. Anti cheat will be an arms race for as long as there is money in competitive games.

The way to keep growing without a teacher is to stay close to primary sources, GDC talks, engineering blogs, open source netcode implementations, and to build. Every game you ship teaches you something a study guide cannot: the weird interaction between your lag compensation window and your server's garbage collector, the matchmaking failure mode you did not predict, the cheat you did not model. Your next ten thousand hours belong to you. Go build something, break it, understand why it broke, and fix it. That cycle is the only curriculum that scales to mastery.

The systems that feel like magic to players, the game that just feels fair, the match that just feels smooth, the competitive ranking that just feels right, are engineering choices made explicitly and justified honestly. You now know how to make those choices. Trust the framework, do the math, and ship.


Part 15. Debug.

Multiplayer & Game Networking: Debugging at Staff Level.
How networked games fail, the order to look in when they do, and the judgment to stop root causing and stabilize when a live match is on the line.

Debugging netcode is unlike debugging almost anything else, because the bug is distributed across machines that never fully agree, transient (gone before you can attach a debugger), and often invisible in the code, it lives in the gap between the three timelines from Rung 7: the predicted local self near the present, the interpolated others in the past, and the server's authoritative now. Most of your instinct from single player debugging actively misleads you here. This page is the playbook for thinking clearly when the world stops agreeing with itself.

How this layer fails.

The characteristic failure modes of networked games, specific to this domain:
Rubber banding, the local character snaps backward then lurches forward. The client predicted (Rung 6), the server disagreed, and the correction was large and unsmoothed. Root causes cluster in prediction/reconciliation: an off by one in input sequence handling, a physics path the client and server simulate differently, or a clock estimate that drifted so the client is predicting from the wrong tick.
Remote player teleporting / stutter, other players jump instead of gliding. The interpolation buffer (Rung 7) starved (snapshots arrived slower than consumed, so it ran dry and extrapolated then snapped back), or the interp delay is tuned too short for the jitter on this connection.
Hits that don't register (or register from behind cover), the lag compensation rewind (Rung 8) is judging against the wrong moment. Either the server is rewinding to a render time that doesn't match what the shooter saw, or you're watching the intended unfair side effect of favor the shooter and mistaking it for a bug.
Desync, in deterministic lockstep (Rung 9), two peers' simulations silently diverge and never recover. A float rounded differently across CPUs, an RNG advanced in a different order, iteration over an unordered container, or uninitialized state. There is no automatic recovery; the whole session is poisoned from one tick onward.
Bandwidth blowout, fine at 4 players, unplayable at 64. Interest management (Rung 8) isn't filtering hard enough, a field never got deltated, or you hit the O(N²) mesh trap from Rung 3.
Reliability layer stalls, periodic freezes that look like lag spikes but are your own thin reliability layer (or an accidental TCP socket) doing head of line blocking, holding back everything behind one lost packet (Rung 2).
Connection failures for some players, NAT traversal failed, relay fallback misfired, or a firewall ate the handshake (Rung 3). Reproduces for the affected player, never for you.

The unifying trait: nearly all of these are conditions of a hostile network (latency, jitter, loss), so they are invisible on localhost and only appear in the field, which is why reproduction, not the fix, is the hard part.

The triage sequence.

The first fifteen minutes, in order, and why the order:

First, classify by which timeline is wrong, using the net overlay. One glance at RTT, loss, the arrival strip, and the correction counter (see tools) tells you which rung's problem you have before you touch code. High RTT, no loss, smooth strip becomes it's the speed of light floor, nothing is broken, manage expectations. Gappy strip becomes jitter/loss, look at interpolation. Correction counter spiking becomes prediction is fighting the server. You look here first because it's free, live, and collapses five hypotheses into one reading. Guessing before this glance is how people spend a day in Wireshark for a problem the overlay would have named in five seconds.

Second, establish whether it's one player or the fleet, using the dashboard. Before you invest in one session, confirm the blast radius. A single report is an anecdote; a p99 climbing in one region after a deploy is an incident with a completely different response. This is second, not first, because the overlay reading shapes what you look for on the dashboard (correction rate vs RTT vs starvation).

Third, prove whether the network or the code is at fault, using dual end packet capture. Only now, with the timeline and blast radius known, do you drop to the wire. Capture both ends and diff: packet present on sender, absent on receiver becomes the network ate it, stop reading code. Present on both, unprocessed becomes your receive path, stop blaming the network. This third step resolves the single most expensive argument in netcode ("us or the internet?") and it comes third because the first two steps are cheaper and usually make it unnecessary.

The discipline: each step is cheaper than the next and narrows what the next step examines. Skipping to packet capture, the tempting "real" debugging, wastes the two free readings that would have told you whether you even needed it.

Localizing the fault.

The domain specific art is cutting the search space in half along the right axis:
Wire vs simulation vs render. The primary cut. Dual end capture proves the wire clean or guilty. If the wire is clean, the replay proves whether the simulation did the right thing. If the simulation was right, the bug is in render/perception, the past shifted view the human actually saw. Never search all three at once; prove one innocent and delete it.
One knob at a time on the conditioner. The cleanest bisection this domain offers. Reproduce under the reported condition, then hold latency fixed and raise only loss, then only jitter. The knob that summons the bug names the failure class: pure latency becomes prediction/lag comp tuning; loss becomes reliability layer or extrapolation; jitter becomes interpolation buffer sizing. This converts a vague "bad network" into one specific dimension.
Bisect the tick on a deterministic replay. For desyncs, the replay re simulates bit for bit. Log a state checksum per tick on each peer and binary search for the first tick where checksums diverge, that tick's code is your culprit. This turns "somewhere in 100,000 ticks" into "this one function on this one tick."
Bisect the entity on the byte layout dump. For bandwidth blowout, sort fields by total bytes across the match; the fault is almost always one entity type or one un deltated field, not a diffuse leak.
Player count bisection with the bot harness. For "fine small, broken large," walk the population up and watch for the cliff, the count where per player bandwidth or server tick time crosses the line localizes the interest management gap.
Build bisection against the dashboard. For "it regressed," the correction rate and starvation series pinned to deploy timestamps often names the exact build, turning a code hunt into a diff review.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:

The determinism desync (the silent poison). Two peers diverge on one tick and never recover, with no error, just two players watching different games. This is the worst bug in the domain because floats are non deterministic across CPUs/compilers, RNGs desync if advanced out of order, and unordered container iteration differs run to run. You corner it with per tick state checksums logged on every peer plus a deterministic replay: bisect to the first divergent tick, then diff the two peers' state at that tick to see which field split. The fix is upstream discipline, fixed point or carefully controlled float math, identically seeded and identically ordered RNG, deterministic iteration, but you cannot fix what you cannot locate, and the checksum per tick harness is what makes it locatable. Ship it before you need it; you cannot add it to a desync that already happened.

The reconciliation heisenbug. Rubber banding that vanishes the moment you add logging, because the logging changes timing enough to hide the race between the pending input buffer and the server's ack. Corner it not with live logging but with automatic replay capture on large correction events plus input sequence numbers stamped end to end. Replay the captured case offline where timing is frozen, and the off by one in sequence handling becomes visible as a mismatch you can grep, not a ghost that flees the debugger.

The prod only NAT/relay failure. Some players can never connect, and it never reproduces for you because your network path punches through NAT fine. Corner it by instrumenting the connection handshake itself, log which traversal path each attempt took (direct, STUN assisted, relay fallback) and where it failed (Rung 3), so the pattern (one carrier, one router class, symmetric NAT) emerges from aggregate telemetry rather than from a reproduction you'll never get.

The clock drift corruption. Everything works, then slowly degrades, corrections creep up, interpolation stutters, because the client's estimate of server time is drifting, so it predicts from the wrong tick and interpolates against a mis mapped timeline. Corner it with the clock/tick tracer: log the client's server time estimate against actual server time and watch the gap widen. The symptom is diffuse and everywhere; the cause is one number slowly going wrong, and only the timeline trace makes it legible.

The bandwidth cliff. Silky at 8 players, a slideshow at 64, because cost scales super linearly and interest management isn't filtering hard enough under clustering. Corner it with the bot harness driven by clustered real input (uniform scatter hides it) plus the byte layout dump, walking the population up to find the exact cliff and the exact field responsible.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"Hits from behind cover = a bug." Usually the intended favor the shooter side effect of lag compensation (Rung 8): the server rewound to when the shooter saw an exposed target. Chasing it as a bug leads you to "fix" the thing that makes the game feel responsive. Confirm against the replay before touching lag comp.
"High ping = our netcode is broken." Often the speed of light floor (Rung 1), a physically distant player, nothing to fix in code. The overlay's loss and arrival strip readings, not the RTT number, tell you whether anything is actually wrong.
"Rubber banding = the network." The reflex is to blame packets, but a clean dual end capture frequently exonerates the wire and points straight at prediction/reconciliation. The visible symptom is on screen (render), the cause is in the sim, opposite ends of the pipeline.
"Stuttering remote players = packet loss." Sometimes, but just as often an interpolation delay tuned too short for this connection's jitter, the buffer starves even with zero loss. Look at buffer occupancy, not just the loss counter.
"It's laggy" from a tester. The least informative report in the domain; "laggy" conflates RTT, loss, jitter, correction, and starvation, five different fixes. Never act on the word; act on the overlay screenshot.
"It works on localhost, so the code is fine." Localhost's 1 ms, zero loss path hides every latency hiding bug you own. Localhost success proves almost nothing about field behavior; only the conditioner does.

When to stop debugging.

Netcode failures are live, a desync or a bandwidth blowout is degrading real matches for real players right now, so the mitigate first instinct is stronger here than in most domains. The staff judgment:

Stabilize first when the blast radius is systemic and growing. If the dashboard shows correction rate or connection failures climbing across a region after a deploy, you roll back the build immediately and root cause from the artifact afterward. A netcode regression in production is not a puzzle to solve live while players churn; the rollback is the fix, and the investigation happens on your schedule, not the incident's. The same applies to a fleet wide desync outbreak or a server CPU cliff taking matches down, mitigate (roll back, drain to healthy servers, or cap match size) before you diagnose.

Keep root causing when it's contained and reproducible. A single player NAT failure, a rubber band one tester can reproduce under a conditioner profile, these aren't burning the fleet, and the reproduction is the valuable thing. Stopping to "stabilize" a contained bug just delays the real fix.

Preserve evidence while you stabilize, this is the part people skip. Before you roll back, capture the state that only exists live: pull the auto captured replays from the affected window, snapshot the dashboard graphs at the current time range (they'll look normal again after rollback and you'll lose the shape of the incident), and grab a packet capture or overlay screenshot from an affected session if you can get one. The rollback erases the reproduction; the recordings are how you root cause tomorrow. A staff engineer never trades away the evidence to stop the bleeding, they do both, evidence first by seconds, because a mitigation with no preserved evidence just guarantees the bug returns with the next deploy.

The mindset: in a live networked game, stability is the deliverable and the root cause is a follow up. The engineer who insists on solving it live while matches degrade is optimizing the wrong thing. Roll back, preserve the trace, and win the actual investigation from the replay.

See also.
Tools, the instruments this playbook reaches for.
The Concepts ladder, the rungs whose failure modes appear here.
L06: Client Side Prediction and Server Reconciliation, the rung behind most rubber band bugs.
L09: Deterministic Lockstep and Rollback Netcode, the rung behind desyncs.
Debugging, the general discipline this specializes.
Incident Response, the mitigate first, preserve evidence judgment at organizational scale.
Distributed Systems, clocks, partial failure, and machines that disagree.


Part 16. Tools.

Multiplayer & Game Networking: Tools.
The staff engineer's instrument panel for a networked game, what to reach for when the world stops agreeing with itself, and what to wire in long before it does.

Netcode is the one subsystem where the bug is almost never in the code you're staring at. The character rubber bands, the hit doesn't register, the remote player teleports, but the cause is a lost packet three hops upstream, a clock that drifted, a snapshot that arrived 40 ms late, or a float that rounded differently on an AMD box than on an Intel one. You cannot reason your way to these answers from source alone. You need instruments that make the invisible channel, the packets, the timelines, the two clock disagreement from Rung 1, visible. This page is the panel of instruments a staff engineer keeps within reach.

The mental model to hold: every tool here answers a question about one of three things, what left the machine (the wire), what the simulation believed (the state), or what the human actually saw (the render). Most wasted debugging hours come from asking a wire question of a state tool, or a render question of the wire.

The toolbox at a glance.

Core tools, deeply.

Packet capture, Wireshark and tcpdump.

What it is. A tap on the network interface that records every datagram, source, destination, size, timestamp, payload, independent of your game code entirely. It sees what the OS actually sent and received, which is frequently not what your send call thought it did.

How a staff engineer actually uses it. Not to read your protocol packet by packet like the tutorial shows, your payload is quantized, bit packed, probably encrypted, and unreadable anyway. You use capture for the questions that live below your protocol: Is the packet leaving the machine at all? Is it arriving? What's the real inter arrival timing, steady 20 Hz, or clumped in bursts because something is coalescing sends? Are packets fragmenting because you blew past the 1,400 byte MTU ceiling from Rung 2? Did you accidentally open a TCP connection where you meant UDP (head of line blocking hiding as "random lag spikes")? A staff engineer captures on both ends simultaneously and lines up the timestamps, that's how you prove loss is real and locate which hop is eating packets versus the app dropping them after receipt.

Power move. Capture on both endpoints at once and diff the two traces by size and timing. If a packet is on the sender's trace and absent from the receiver's, the network ate it, stop reading your code. If it's on both traces but your game never processed it, the bug is in your receive path, stop blaming the network. That single diff resolves the most expensive argument in netcode: "is it us or is it the internet?"

Blind spot. Capture sees bytes, not meaning. It cannot tell you why the simulation diverged, whether a correction was justified, or what the player saw on screen. It has no idea what a "misprediction" is. Once you've proven the packets arrived intact and on time, capture is done, the bug is now above the wire, and you switch instruments.

In engine net overlay, the net graph / packet HUD.

What it is. A live on screen readout, rendered by the client itself, of its own networking vitals: current RTT, packet loss in each direction, chosen interpolation delay, incoming/outgoing packet rate, and often a scrolling strip of recent packet arrivals (steady vs gappy). Source engine games shipped the canonical version; most engines and studios build their own.

How a staff engineer actually uses it. As the first glance on any "feels bad" report, because it collapses five separate questions into one screen and requires zero setup, it's already shipped. The read is diagnostic by shape: high RTT but zero loss and a smooth arrival strip means the player is simply far away, nothing is broken, it's the speed of light floor. Low RTT but a gappy arrival strip means jitter or bursty loss, interpolation (Rung 7) is your lever. A correction/misprediction counter spiking means the prediction path (Rung 6) is fighting the server. The overlay tells you which rung's problem you have before you've opened a single file.

Power move. Get the overlay into QA's and streamers' hands and ask them to screenshot it at the moment it feels wrong. A field report that says "laggy" is nearly useless; a screenshot showing 30 ms RTT, 8% loss, and a ragged arrival strip is a diagnosis. You've turned every tester into a distributed sensor.

Blind spot. It reports this one client's view. It cannot distinguish "my Wi Fi is bad" from "the server region is overloaded", for that you need the fleet wide dashboard. And its numbers are the client's own estimates, which can themselves be wrong if the clock sync is off.

Network conditioner, clumsy, tc netem, Network Link Conditioner, dummynet.

What it is. A shim that deliberately degrades your own connection, injecting latency, jitter, packet loss, reordering, and bandwidth caps, so you can reproduce hostile network conditions on a healthy LAN or localhost.

How a staff engineer actually uses it. This is the tool that makes netcode testable. Almost every prediction, interpolation, and lag compensation bug is invisible at 1 ms localhost RTT and only appears at 100 ms with 5% loss. A staff engineer keeps a small set of named profiles, "good home broadband," "congested Wi Fi," "mobile / LTE," "transcontinental," "packet loss hell", and reproduces field reports by matching the profile, not by guessing. The deeper move is using it as a regression gate: run the same scripted movement under each profile in CI adjacent testing and assert that correction rate, visible rubber banding, and hit registration stay within bounds. Netcode that isn't tested under loss is untested.

Power move. Reproduce the exact reported condition, then turn one knob at a time, hold latency fixed and raise only loss, then only jitter. The knob that makes the bug appear names the failure class: pure latency points at prediction/lag comp tuning, loss points at your reliability layer or extrapolation, jitter points at interpolation buffer sizing.

Blind spot. A conditioner models the network as a simple statistical pipe. Real internet pathologies, bufferbloat, asymmetric routes, NAT rebinding mid session, carrier grade NAT, a router that reorders only large packets, are messier than any profile. Passing every conditioner profile is necessary, not sufficient; the long tail of real conditions still bites in production.

Snapshot & replay recorder, demo files and deterministic playback.

What it is. A recording of a session detailed enough to reconstruct it, either a stream of snapshots (state sync) or, for deterministic builds, the seed plus the full ordered input stream that re simulates the session bit for bit (Rung 9).

How a staff engineer actually uses it. As the ground truth time machine. When two players disagree about what happened, or a position looks impossible, you don't argue from logs, you replay the recording and watch it, stepping tick by tick. For deterministic lockstep games, the replay is authoritative: if it desyncs on playback the same way it did live, you can bisect the exact tick where machines diverged. Staff engineers arrange for these recordings to be captured automatically on rare events (a desync, a kill dispute, an anti cheat flag) so the evidence exists before anyone knows to look for it. A bug you can replay deterministically is a bug you have already 80% solved.

Power move. Attach automatic short replay capture to your desync/anti cheat/assertion triggers so the recording is already in hand when the ticket arrives. The single hardest thing about netcode bugs is reproduction; a saved replay converts a heisenbug into a unit test.

Blind spot. Replays capture the simulation's record, not the human's perception or the raw wire. A replay shows where the server placed everyone, it does not show the interpolated, past shifted view the shooter actually aimed at, which is the whole crux of lag compensation disputes (Rung 8). For those you need the render time timeline, not the sim record.

Telemetry / metrics dashboard.

What it is. Aggregated, fleet wide time series of the networking vitals, RTT and loss distributions, correction/reconciliation rate, bandwidth per player, snapshot send rate, tick time budget on the server, sliced by region, build, and hardware.

How a staff engineer actually uses it. To answer the question no single client can: is this systemic? One angry forum post is an anecdote; a p99 RTT climbing in one datacenter is an incident. You watch percentiles, never averages, the mean RTT hides the 5% of players having a miserable time, and those are the ones who churn. Correction rate is the netcode specific vital sign: if the fraction of predicted moves the server overrules jumps after a deploy, you shipped a prediction or clock regression, full stop. A staff engineer wires these before launch so that "did the netcode change make things worse?" is a dashboard glance, not a forensic project.

Power move. Alert on correction rate and interpolation starvation rate, not just RTT. RTT is mostly the player's ISP and your problem to route around; correction rate and buffer starvation are your code's health, and they move the instant a bad build lands.

Blind spot. Aggregates flatten the individual. The dashboard tells you 3% of players in one region are suffering but not why any one of them is, for the specific case you still drop to capture, overlay, and replay on that session.

Bot / load harness.

What it is. A fleet of headless clients driven by synthetic or recorded input that you can point at a server to simulate a full match, or a full fleet, without a QA army.

How a staff engineer actually uses it. To find the cliffs before players do. Bandwidth scales with player count in ways that are invisible at 4 players and fatal at 64 (the O(N²) trap of Rung 3, the interest management pressure of Rung 8). A bot harness lets you run a real 64 player load against one server and watch bandwidth per client, server tick time, and CPU as you turn up the count, locating the exact population where interest management stops keeping the per player budget in line. It's also how you tune relevancy: cluster the bots tightly (worst case for area of interest) and confirm the budget still holds.

Power move. Drive the bots with recorded human input replayed at scale, not random walks, clustered, contested, realistic movement stresses interest management and lag comp far harder than uniformly scattered noise, which is exactly the case that breaks in production.

Blind spot. Bots don't share the client's real network path, don't reproduce human aim/reaction timing, and won't surface perceptual problems ("it feels floaty"). They prove the server and bandwidth hold up; they don't prove the game feels good.

Clock / tick tracer.

What it is. Structured per tick logging, tick number, processed input sequence number, server simulation time, and the client's estimate of server time, on both ends, so you can lay the two timelines side by side.

How a staff engineer actually uses it. Reconciliation, interpolation, and lag comp are all timeline problems: the predicted local self lives near the present, the interpolated others live 50, 150 ms in the past, and the server rewinds to some third moment to judge a hit. When any of that misbehaves, you cannot debug it without seeing the clocks. A staff engineer logs the input sequence number the server last processed alongside the client's pending input buffer, so a bad reconciliation replay (Rung 6) becomes a visible off by one in sequence numbers rather than a mysterious rubber band. For lag comp, you log the render time the server rewound to and compare it against what the client claims it saw.

Power move. Stamp everything with the input sequence number, end to end, inputs, the server's ack, the correction. Reconciliation bugs are almost always a sequence number mismatch, and once every record carries the sequence number, the mismatch is a grep, not a mystery.

Blind spot. Tracing is invasive and volume heavy; you cannot leave full per tick tracing on in production for every session. It's a scalpel for a reproduced case, not a monitoring layer, which is exactly why the automatic replay capture above matters, so you can turn tracing on during replay instead of hoping to catch it live.

Byte layout inspector.

What it is. Instrumentation in your serializer that reports, per snapshot, how many bits each field and each entity consumed, the itemized bill for your bandwidth budget.

How a staff engineer actually uses it. Rung 8 is a budget, and budgets are won by knowing where the money goes. When you're 30% over your per player byte target, you don't guess, you dump the byte layout and find the one entity type or un quantized float eating the packet. Staff engineers check this before optimizing, because intuition about wire cost is reliably wrong: the "obviously expensive" full position vector is often cheap after quantization, while some innocuous rarely changing flag is being sent full every frame because it never got deltated.

Power move. Sort fields by total bytes across the whole match, not per message size. A tiny field sent every tick to every player outweighs a fat field sent once, and the sort surfaces exactly the fields that should move to delta only or lower send frequency.

Blind spot. It measures size, not correctness or feel. It'll happily confirm you fit the budget while your quantization is so coarse that positions visibly snap to a grid. Fitting the budget and looking right are two separate tests.

Choosing under pressure.

"A player reports it feels laggy." Overlay first, one glance separates "far away, nothing broken" (high RTT, no loss, smooth strip) from "jitter/loss" (gappy strip) from "prediction fighting the server" (correction counter spiking). Only then pick the next instrument. Do not open Wireshark first; you'll drown in bytes before you know which question you're asking.

"Hits aren't registering." This is a timeline problem, not a wire problem. Go to the replay plus clock tracer and reconstruct what the shooter saw at their render time versus where the server placed the target, the past shift of Rung 7 and the rewind of Rung 8 are almost always the story. Packet capture will show you healthy packets and teach you nothing.

"Players are desyncing / rubber banding badly." If it's a deterministic lockstep title, the recorded replay is your bisection tool, find the tick where machines diverge. If it's predicted client server, it's the clock/tick tracer and the input sequence numbers, reconciliation is misfiring. Reach for the conditioner to reproduce it on your desk at the reported latency.

"It's fine for me but the forums are on fire." Straight to the fleet dashboard, this is systemic until proven otherwise. Check correction rate and per region p99 against the last deploy. Your local machine is the least representative sensor you own; trust the percentiles.

Setup that pays rent.

The staff move in netcode is temporal: the instruments must exist before the incident, because the failures are transient, field only, and unreproducible after the fact. You cannot add logging to a desync that already happened. Wire these in while it's calm:
Ship the net overlay in every build, including release (gated behind a flag). Your single best field sensor is the player's own screen; a QA or streamer screenshot at the moment of failure is worth a day of guessing. If it only exists in dev builds, it's absent exactly when real networks misbehave.
Emit the fleet vitals from day one, RTT, loss, correction rate, interp starvation, per player bandwidth, server tick time, sliced by region and build. These are what turn "did we regress?" into a glance. Watch percentiles, alert on the netcode specific ones (correction rate, starvation), not just RTT.
Auto capture short replays on rare bad events, desync assertions, anti cheat flags, kill disputes. The evidence has to be collected before anyone files the ticket, because you will never reproduce it on demand. This one investment converts the domain's signature heisenbugs into replayable test cases.
Stamp the input sequence number through the entire pipeline, client input, server ack, correction, logs, replay. Reconciliation bugs are sequence mismatches; make them greppable in advance.
Keep named conditioner profiles in source control and run scripted movement through them. A regression gate that runs the netcode under "100 ms + 5% loss" catches the prediction/interpolation regression on the desk instead of in the forums.
Build the bot harness before you need capacity answers. The N player bandwidth cliff is invisible until you can summon N clients on demand; standing that up during a scaling incident is far too late.

The through line: netcode debugging is a game of evidence you had to have collected before the bug appeared. The engineer who wins isn't the one who reasons fastest during the incident, it's the one who instrumented the invisible channel months earlier so that, when the world stops agreeing with itself, the disagreement is already on a graph.

See also.
Debugging at Staff Level, the playbook that puts these instruments to work under fire.
The Concepts ladder, the rungs each tool illuminates.
Debugging, the general discipline these domain instruments specialize.
Distributed Systems, the wider world of clocks, partial failure, and disagreement across machines.
TCP, TLS, QUIC, the transports underneath the packets you'll be capturing.


Part 17. Dictionary.

Multiplayer & Game Networking, Sync, Lag, and Authority, Dictionary.

A plain English reference for every term you will encounter across the Multiplayer & Game Networking study ladder, from raw latency through full production architecture.

A.

Acknowledgement (ACK), A message sent by the receiver back to the sender confirming that a specific packet arrived. TCP sends ACKs automatically; UDP based protocols implement their own ACK schemes when reliability is required.

Anti cheat, The collection of technical and statistical measures that prevent or detect cheating. Defense in depth combines server authority, input validation, statistical anomaly detection, client integrity checks, and encrypted communication, because no single layer is sufficient.

Area of Interest (AoI), See Interest Management.

Authoritative Correction, When the server sends a state update that disagrees with what a client predicted, the client must discard its prediction and re simulate from the server's authoritative result. How smoothly this happens determines whether the player sees a jarring "pop" or a subtle correction.

Authoritative Server, A server that is the single source of truth for game state. All clients send inputs; the server decides the outcome; clients display what the server says. Nothing the client claims about its own state is accepted at face value.

B.

Backfill, The process of adding new players to a match that has already started in order to replace players who disconnected. Matchmaking systems must decide when a partial match is playable and when to wait for a full lobby.

Bandwidth, The maximum volume of data a network connection can carry per unit of time, usually measured in megabits per second (Mbps). Distinct from latency: a satellite link can have high bandwidth but also very high latency.

Bandwidth Budget, The maximum amount of data a server (or a peer) is willing to send per second per client, or globally per tick. Architects set a budget and then decide which updates fit within it, using priority and relevancy to discard low value data first.

Baseline (delta compression), A previously agreed upon snapshot that both sender and receiver hold. Future updates are encoded as a delta from that baseline rather than a full copy, reducing bytes on the wire.

Bit packing, Encoding values using the minimum number of bits their range actually requires rather than defaulting to full 8 or 32 bit integers. A rotation that only needs 9 bits of precision wastes 23 bits if stored as a 32 bit float; bit packing reclaims those bits.

C.

Client, A player's game process that connects to a server (or peers) to participate in a shared game session. Clients render the game and gather local input, but in a client server model they do not own authoritative game state.

Client Server, A network topology where one machine (the server) holds authoritative game state and all other machines (clients) connect to it in a star pattern. The server runs the simulation; clients send inputs and receive state updates.

Client Side Prediction, A technique where the client immediately simulates the result of its own input locally, without waiting for the server's response, so that local character movement feels instant. The server later confirms or corrects this prediction.

Client Integrity, Measures that verify the client executable has not been tampered with, certificate pinning, code signing, memory scanning, and anti tamper software. One layer of anti cheat; alone it is insufficient without server authority.

Command/Turn Synchronization, In deterministic lockstep, players send their intended commands for a future turn to all other players. Once all commands for that turn are received, every machine simulates it identically and advances together.

Convergence / Blending, After extrapolation produces an incorrect position for a remote entity, the client smoothly blends from the wrong extrapolated position toward the corrected received position rather than snapping. This hides interpolation artifacts.

D.

Datagram, A self contained, individually addressed unit of data sent over a network. UDP transmits datagrams; each one may arrive, be lost, or arrive out of order independently of all others.

Dead Reckoning, See Extrapolation.

Dedicated Server, A server process that runs purely to host the game, it has no player of its own. It is typically run in a data center, giving all players roughly equal (though nonzero) latency and removing host advantage.

Delta Compression, Sending only the fields that changed since the last acknowledged snapshot rather than the full game state every tick. Dramatically reduces bandwidth for games with large but slowly changing state sets.

Delta Snapshot, A snapshot that encodes only the differences from a known baseline. Contrast with Full Snapshot.

Determinism, The property that given the same initial state and the same sequence of inputs, a simulation always produces exactly the same result on any machine. Required for lockstep and rollback netcode. Subtle sources of non determinism include floating point math, hash map iteration order, and unsynchronized random number generators.

Deterministic Lockstep, A networking model in which every peer simulates the game identically step by step, advancing only when all peers have submitted their inputs for the current turn. Requires strict determinism; historically used in RTS games.

E.

Encryption, Encoding network traffic so that third parties cannot read or trivially modify it. Relevant to anti cheat (prevents packet injection) and privacy. Modern games typically use DTLS or a custom symmetric scheme over UDP.

Entity Interpolation, Rendering remote entities at a position calculated by interpolating between two past received snapshots, rather than at their "true" current position. Trades a small display delay (the interpolation buffer) for smooth, glitch free motion.

Eventual Consistency, A property of replicated systems where, given enough time and no new updates, all replicas will converge to the same state. Networked game state is eventually consistent: clients may lag behind the server momentarily but catch up.

Extrapolation, Estimating where a remote entity is right now by projecting its last known position forward using its last known velocity and heading. Less accurate than interpolation but introduces no additional delay; also called dead reckoning.

F.

Favor the Shooter, A hit registration policy where, when there is ambiguity about whether a shot connected due to latency, the game resolves the doubt in favor of the shooting player. Reduces frustration for attackers but may feel unfair to victims.

Fixed Simulation Step, Running the game simulation at a constant, predictable timestep (e.g., 60 Hz) regardless of rendering frame rate. Essential for deterministic simulation and for making tick based networking reliable.

Float / Fixed Point Pitfalls, Floating point arithmetic can produce subtly different results across CPU architectures, compilers, or optimization levels, breaking determinism. Deterministic systems often use fixed point integers (integers scaled to represent fractions) to guarantee identical results everywhere.

Full Snapshot, A complete copy of all relevant game state sent from the server to clients. Simple to implement but bandwidth intensive; typically replaced by delta snapshots after the naive approach is profiled.

G.

Game Loop, The central loop of a game process: read input, update simulation, render. In a networked game, the loop also includes reading and sending network packets. The rate at which the loop runs (the tick rate) determines how frequently the simulation advances.

GGPO, A widely referenced open source rollback netcode library (Good Game Peace Out) originally built for fighting games, now generalized. Its design, save state, simulate, roll back, re simulate, is the canonical rollback model.

H.

Head of Line Blocking, A TCP behavior where a lost packet stalls delivery of all subsequent packets behind it in the stream until the lost packet is retransmitted and received. In a game receiving 60 updates per second, this stall produces visible hitches, which is why many games use UDP.

Hit Registration, The server side process of determining whether an attack connected with a target. In a lag compensated system this involves rewinding the server's world history to the moment the shooter fired, then checking for collision against the rewound positions.

Host Advantage, In a listen server or peer to peer arrangement, the machine that hosts the game simulation has zero latency to the authoritative state, giving that player a competitive edge over remote players who experience round trip delay.

I.

Input Delay, A deliberate extra delay imposed on local input before it is sent in lockstep systems. Giving the network a few frames of slack means commands from all peers can arrive before the simulation needs them, avoiding stalls. The tradeoff is that every player's controls feel slightly sluggish.

Input Sequence Number, An incrementing integer attached to each input packet so the server can order inputs correctly, detect duplicates, and identify which inputs are still "in flight" waiting for authoritative acknowledgement.

Input Synchronization, The networking strategy where clients send their raw inputs (key presses, stick angles) to the server each tick, and the server runs the full simulation. The server owns the outcome; clients display what the server sends back.

Input Validation, Server side checking that a received input is physically possible, speed below a cap, action only available in the current state, rate within allowed limits, before applying it to the simulation. A fundamental anti cheat layer.

Interest Management, Deciding which entities each client actually needs to know about. Clients in a 100 player battle royale do not need updates for players on the far side of the map; culling those updates saves significant bandwidth. Also called Area of Interest (AoI) or relevancy filtering.

Interpolation, Computing a smooth in between value from two known data points. In networking, this means rendering an entity between two received snapshot positions. See Entity Interpolation.

Interpolation Buffer, A small FIFO queue of received snapshots that the client keeps, intentionally rendering slightly behind the latest snapshot so it always has two frames to interpolate between. The depth of this buffer is a tradeoff: deeper buffers are smoother but increase display lag.

Interpolation Delay, The additional display latency introduced by the interpolation buffer. A typical value is one to three snapshot intervals (e.g., 50, 100 ms at 20 Hz snapshots). Remote entities are effectively shown in the past by this amount.

J.

Jitter, Variation in the time between packet arrivals. A steady 80 ms latency is more manageable than latency that fluctuates between 30 ms and 200 ms unpredictably. Jitter is the enemy of the interpolation buffer, which must be deep enough to absorb it.

L.

Lag, Colloquial term for high or variable latency causing noticeable delays between a player's action and its visible effect. Often used loosely to include jitter and packet loss effects.

Lag Compensation, A server technique that rewinds the historical world state to the timestamp at which a client fired or acted, then performs collision/hit detection in that rewound state. This allows a player to aim at what they see on their screen rather than where the target actually is on the server.

Latency, The time it takes for a signal to travel from one point to another, typically measured one way or as a round trip (RTT). Distinct from bandwidth. Latency has a hard physical floor set by the speed of light across the physical distance.

Latency Based Pooling, Matchmaking logic that prefers to group players whose latency to the same server region is similar, so no player has a severe disadvantage relative to others.

Listen Server, A server that also runs one player's client simultaneously. Simpler to deploy than a dedicated server but introduces host advantage and typically dies when the host disconnects.

Lockstep, See Deterministic Lockstep.

M.

Matchmaking, The system that groups players into game sessions based on criteria such as skill rating, latency, party membership, and queue time. Good matchmaking balances fairness (similar skill) against speed (short waits) and latency (nearby servers).

Misprediction, When a client's locally predicted state diverges from the server's authoritative result, usually because another player's action affected the outcome. The client must correct itself, ideally without the player noticing.

MTU (Maximum Transmission Unit), The largest packet a given network link will forward without fragmenting it. Ethernet's MTU is 1500 bytes. Game UDP packets are typically kept well under this (around 1200 bytes after IP/UDP headers) to avoid fragmentation, which can cause packet loss.

N.

NAT (Network Address Translation), A mechanism that allows many devices behind a router to share one public IP address. It complicates peer to peer networking because neither peer has a publicly reachable address, requiring NAT traversal techniques.

NAT Traversal, Techniques (STUN, hole punching) that allow two peers behind NATs to establish a direct connection by exploiting how NATs track outgoing connections. When traversal fails, traffic must be relayed through a server (TURN / relay server).

Network Topology, The shape of the communication graph between machines in a session. Common topologies: star (client server), full mesh (peer to peer), and partial mesh.

O.

Ordering, The property that packets arrive in the same sequence they were sent. TCP guarantees ordering; UDP does not. Ordered delivery is expensive when combined with reliability because a single lost packet blocks everything behind it.

Overshoot, When extrapolation projects a remote entity past where it actually ends up, requiring the client to snap or blend back. A visible artifact of aggressive dead reckoning.

P.

Packet, A discrete chunk of data sent over a network, containing a header (addressing and metadata) and a payload (the actual content). Networks route, drop, and reorder packets independently.

Packet Fragmentation, What happens when a packet exceeds the MTU and must be split into smaller pieces by the network. If any fragment is lost, the whole packet is lost. Games avoid fragmentation by keeping packets small.

Packet Loss, The failure of one or more packets to reach their destination. Networks drop packets when routers are overloaded, links are poor, or wireless interference occurs. Games must design for nonzero packet loss even on good connections.

Peer to Peer (P2P), A network model where players connect directly to each other rather than through a central server. Avoids dedicated server cost but introduces host advantage, makes NAT traversal necessary, and complicates anti cheat because no single machine has authority.

Pending Input Buffer, The client side queue of inputs that have been sent to the server but not yet acknowledged. On receiving an authoritative state update, the client replays these pending inputs on top of the server state to arrive at the present predicted state.

Ping, Colloquial term for round trip time (RTT). Technically, "ping" is the ICMP echo utility, but in games it universally means the latency displayed in the HUD.

Port, A 16 bit number within a host that identifies a specific socket endpoint. IP routes packets to a machine; the port routes them to the correct process or service on that machine.

Prediction Error, The difference between the client's predicted position and the server's authoritative position. Small errors are smoothed; large errors (mispredictions) may require a visible correction.

Prediction Error Smoothing, Rather than instantly snapping to the corrected position, the client applies a gradual blend or ease in out function over several frames to make corrections imperceptible to the player.

Priority (update priority), A score assigned to each entity or state update indicating how urgently the client needs it. High priority updates (nearby enemies, locally relevant events) are sent before low priority ones (distant environment details) when bandwidth is constrained.

Q.

Quantization, Reducing the precision of a continuous value to a fixed number of discrete levels before transmitting it. A position that needs only centimeter precision can be quantized to an integer in centimeters rather than sent as a 32 bit float, saving bytes.

R.

Relay Server, A server that forwards traffic between two peers that cannot connect directly (e.g., because NAT traversal failed). Adds latency and server cost but guarantees connectivity. TURN is the standard relay protocol.

Reliability Spectrum, The range of delivery guarantees between raw unreliable UDP datagrams and fully reliable TCP streams. Many game networking libraries occupy the middle ground: reliable delivery for important messages, unreliable for position updates.

Reliable Delivery, Guaranteeing that a packet reaches its destination, retransmitting it if necessary. TCP provides this natively; UDP based systems implement it selectively for messages that must arrive (e.g., spawn events, score changes).

Render Time vs Simulation Time, In a prediction and interpolation system, the client renders the local player at the current simulation time (predicted present) while rendering remote entities at a slightly earlier time (interpolation delay in the past). These two timelines coexist in every frame.

Replication, The process of distributing a server's authoritative game state to connected clients. A replication system tracks what each client knows, sends diffs, and handles priority, it is the backbone of client server multiplayer.

Re simulation (replay), After receiving an authoritative server update, the client re runs its own simulation from that point forward, applying its buffered pending inputs, to produce a corrected present time predicted state. The core of server reconciliation.

Rollback, A networking technique where a peer detects that it received late inputs from a remote player, rewinds its simulation to the last point at which all inputs were known, applies the newly arrived inputs, and fast forwards back to the present. Enables low latency local play at the cost of hidden simulation work per frame.

Rollback Netcode, The full rollback approach popularized by GGPO, primarily used in fighting games and increasingly in other genres. Each frame: save state, simulate, potentially receive late inputs, roll back and re simulate. Gives each player the feeling of zero input delay locally, at the cost of opponents' characters occasionally snapping.

Round Trip Time (RTT), The total time for a message to travel from sender to receiver and for an acknowledgement to return. A player with 60 ms RTT waits 60 ms before the server confirms any input. In the naive model, this is the minimum observable input lag.

Rubber Banding, A visible artifact where a player's character snaps backward or lurches because a large authoritative correction teleported them to the server's position. Caused by aggressive prediction without adequate smoothing.

S.

Send Rate, How often the server (or client) actually transmits packets, which can be lower than the tick rate. A server simulating at 64 Hz might only send snapshots to clients at 20 Hz to reduce bandwidth.

Serialization, Converting in memory game state (structs, objects) into a stream of bytes for transmission, and deserializing bytes back into state on the receiving end. Good serialization is compact, fast, and versioning aware.

Server Authority, The design principle that the server's simulation result is final. Clients propose actions via inputs; the server applies them and broadcasts results. No client claim about its own health, position, or ammunition is accepted without server confirmation.

Server Reconciliation, The client side process of reconciling its prediction with the server's authoritative state: discard the old prediction, re simulate from the server's result using buffered pending inputs, and correct the displayed state.

Server Side Rewind, The server maintaining a rolling history of world state (typically a few hundred milliseconds) so it can reconstruct where entities were at a past timestamp for lag compensation purposes.

Shared Illusion, The conceptual goal of multiplayer networking: despite each player's machine having an independent, delayed, and imperfect view of the world, the game must feel as if all players inhabit one shared reality.

Skill Rating, A numerical estimate of a player's competitive ability, used by matchmaking to create balanced matches. Common systems include Elo, Glicko 2, TrueSkill, and game specific proprietary variants.

Snapshot, A complete or partial capture of the game state at a specific tick, transmitted from the server to clients. Clients receive snapshots and interpolate between them to render smooth motion.

Snapshot Synchronization, A networking strategy where the server sends full or delta snapshots of game state to clients each tick, and clients render from those snapshots. The server is authoritative; clients are displays.

Socket, A software endpoint through which a program sends and receives network data. A socket is bound to a port on a local network interface. UDP sockets are connectionless; TCP sockets maintain a stateful connection.

Speed of Light Floor, The physical minimum latency imposed by the time electromagnetic signals take to traverse a given distance. Fiber optic signals travel roughly 200,000 km/s (two thirds the speed of light); routing overhead adds more. No software optimization can beat physics.

Star Topology, A network graph where every client connects only to a central server. All traffic flows through the hub. Scales simply but the server is a single point of failure and cost.

State Synchronization, Broadly, any scheme for keeping distributed copies of game state consistent. Specifically, a server driven model where the server periodically sends the canonical state (or diffs) and clients update their local copy accordingly.

Statistical Detection, Anti cheat that identifies suspicious behavior through aggregate data analysis, impossibly consistent aim accuracy, superhuman reaction times, movement at impossible speeds, without needing to inspect the client binary.

T.

TCP (Transmission Control Protocol), A transport protocol that guarantees reliable, ordered delivery via acknowledgements and retransmission. The guarantee comes at the cost of head of line blocking and higher latency under loss, making it unsuitable for real time position updates in most action games.

Tick, One iteration of the authoritative game simulation. The server advances the world by one fixed timestep (the tick interval) per tick, processing all inputs received since the last tick and producing new state.

Tick Rate, The number of simulation ticks per second the server (or a peer in lockstep) processes. Common values: 20, 30, 64, 128 Hz. Higher tick rates reduce the maximum input latency and improve responsiveness but increase CPU and bandwidth costs.

Trust Boundary, The conceptual line between code and data the server trusts and code and data it does not. Everything the client sends is on the untrusted side; the server must validate it before acting on it.

U.

UDP (User Datagram Protocol), A minimal transport protocol that sends packets with no delivery guarantees, no ordering, and no retransmission. Faster and simpler than TCP for real time data where losing an old update is preferable to waiting for retransmission.

Unreliable Delivery, Sending a packet with no guarantee it arrives, and no retransmission if it doesn't. Appropriate for data that becomes stale quickly, such as position updates: if a packet is lost, the next snapshot will arrive soon anyway.

W.

World History (server history buffer), A circular buffer on the server storing snapshots of entity positions and states over the last N milliseconds, used by lag compensation to rewind the world to a specific past timestamp.

Z.

Zero Input Lag (perceived), The goal of client side prediction: the player sees their character respond to input immediately, as if there were no network at all. The server's authoritative result arrives later and reconciles silently.
