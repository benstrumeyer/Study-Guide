# Multiplayer & Game Networking — Sync, Lag, and Authority
## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery. Each rung names an idea cluster, pairs it with a proof artifact (the "handle") that forces you to demonstrate real understanding, and points to the matching lesson. The rungs are ordered by dependency: later techniques are built on top of earlier ones, and skipping ahead leaves gaps that will surface as confusion when things get subtle. Work each rung until you can produce its handle without prompting, then move on.

---

## Rung 1 · [Beginner] The Latency Problem

**Concept cluster:** round-trip time (RTT/ping), latency vs bandwidth, jitter, packet loss, the speed-of-light floor, game loop and tick, the network as an unreliable and delayed channel, the shared illusion of one world

Every multiplayer game is an attempt to convince multiple machines in different physical locations that they are all looking at the same world at the same moment. The fundamental obstacle is that information cannot travel faster than light, and in practice it travels far slower — through copper, fiber, wireless hops, routers, and operating system queues. Latency is the one-way travel time; round-trip time (RTT, or ping) is how long it takes for a message to go out and an acknowledgement to come back. Bandwidth is the volume of data the channel can carry, and the two are mostly independent: a satellite link can have enormous bandwidth and catastrophic latency simultaneously.

A game loop runs at a fixed tick rate — typically 20 to 128 ticks per second — and each tick advances the simulation by one step. When a player presses a key, that input must travel to whoever is simulating the world, change the state, and some representation of that new state must travel back before the player's screen can reflect reality. Even on the best consumer connections (20–40 ms RTT), the world the player sees is already in the past. Jitter is variance in that delay, and packet loss means some messages never arrive at all. Every technique in the rungs ahead is ultimately an answer to the question: given that we cannot eliminate this delay, how do we hide it? See **L1**.

**Handle:** Draw a two-clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.

---

## Rung 2 · [Beginner] Packets And Transport

**Concept cluster:** packets and datagrams, sockets and ports, UDP vs TCP, head-of-line blocking, reliable vs unreliable delivery, ordering and acknowledgements, the reliability spectrum, packet size and fragmentation (MTU), why most action games build on UDP

The internet moves data in discrete chunks called packets. Each packet travels independently through the network; routers forward each one based on its destination address, and different packets in the same stream may take different paths and arrive out of order. A socket is the OS abstraction that lets a process send and receive packets; a port number multiplexes many sockets on one machine.

UDP and TCP are the two dominant transport protocols. TCP provides reliable, ordered delivery: it retransmits lost packets and holds back later-arriving packets until an earlier one arrives, guaranteeing the stream looks perfect to the application. That guarantee is expensive — the "head-of-line blocking" problem means one lost packet can stall all subsequent data by tens or hundreds of milliseconds while the retransmit arrives. For most game traffic, a stale position update is worthless anyway, so waiting for a retransmit is strictly worse than receiving nothing. UDP provides none of TCP's guarantees, but its simplicity means no built-in blocking: lost packets stay lost, and the application can decide what to do. Most action games build on UDP and implement their own thin reliability layer (sequence numbers, selective ACKs) only for the messages that truly require it — configuration, events, chat — while leaving movement and input unreliable. The maximum transmission unit (MTU) sets a ceiling on packet size (typically ~1,400 bytes on the open internet before fragmentation) and shapes how much state can fit per send. See **L2**.

**Handle:** For chat, player movement, and a one-time pickup event, pick a delivery mode (reliable-ordered, reliable-unordered, or unreliable) and justify each choice in two sentences.

---

## Rung 3 · [Novice] Who Hosts The Game

**Concept cluster:** client-server, peer-to-peer mesh, dedicated server vs listen server, star vs mesh topology, bandwidth scaling with player count, host latency advantage, NAT traversal and relays, cost and trust tradeoffs

Once you can send packets, you have to decide who sends them to whom. The two broad families are client-server (one central node; everyone else connects to it) and peer-to-peer mesh (every node connects to every other node). In a star topology, all bandwidth flows through the center, which scales predictably: each new player adds one connection's worth of bandwidth to the server, not N connections. In a full mesh, every player sends to every other player, so bandwidth grows as O(N²) — fine for 2–4 players, unworkable for 64.

Within client-server, a listen server means one of the players' machines also runs the simulation; that player has near-zero latency to the game state (the "host advantage") and can cheat more easily. A dedicated server is a separate machine with no local player, eliminating both problems at the cost of operating expenses. P2P eliminates hosting cost but introduces NAT traversal complexity (most home routers block unsolicited incoming connections) and requires relays (TURN servers) as a fallback, shifting the bandwidth cost elsewhere. STUN and ICE are standard protocols for punching through NAT; when they fail, a relay forwards traffic, adding latency and cost. The right topology depends on player count, budget, latency requirements, and how much you trust your players. See **L3**.

**Handle:** Draw client-server, listen-server, and full-mesh P2P side by side, then for a 4-player co-op game and a 64-player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.

---

## Rung 4 · [Novice] The Authoritative Server

**Concept cluster:** server authority, 'never trust the client', the trust boundary, the naive dumb-client loop (send inputs, receive state), game state ownership and replication, authority as the root of anti-cheat, the full round-trip input lag of the naive model

With the topology settled, you face the question of correctness: when two machines disagree about game state, whose version is right? The answer in competitive and cooperative multiplayer is the authoritative server — a single simulation that is the definition of truth. Clients do not move their own characters; they send inputs (button presses, analog stick values, intended actions) to the server, the server advances the simulation, and the server sends back the resulting state. The client simply renders what the server says.

This model is the foundation of anti-cheat: if the server never accepts state claims from clients, only inputs it has validated, then a client cannot teleport, shoot through walls, or award itself health by modifying memory. The server can check every input against the rules of the game before applying it. The cost is severe latency: in the naive implementation, you press a key, the input travels to the server (half RTT), the server simulates a tick, the new state travels back (half RTT), and only then does your screen update. On a 100 ms connection, every action feels 100 ms late. This is not a niche concern — 100 ms of input lag is perceptible and uncomfortable, and it is the precise problem that the next three rungs exist to hide without surrendering server authority. See **L4**.

**Handle:** Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round-trip of input lag.

---

## Rung 5 · [Intermediate] What To Synchronize

**Concept cluster:** input synchronization, state synchronization, snapshot synchronization, tick rate vs send rate, fixed simulation step, serialization, full vs delta snapshots, baselines and delta compression, eventual consistency of replicated state

Knowing you need to synchronize a game world is different from knowing what bytes to put on the wire. There are three broad strategies. Input synchronization sends only the player's raw inputs; the receiver re-simulates the world locally from those inputs and must therefore run an identical copy of the game logic — this is the lockstep family (Rung 9). State synchronization sends the current values of relevant game state — positions, velocities, health — without asking the receiver to re-simulate anything; this is the snapshot family. Delta snapshots (also called delta compression) send only the fields that changed since the last acknowledged snapshot, using a baseline that both ends agree on; this is the dominant approach in modern shooters because full snapshots are prohibitively large at 64 Hz.

Tick rate (how often the server simulates) and send rate (how often snapshots are transmitted) can differ — a server might simulate at 64 Hz but send at 20 Hz to save bandwidth. Serialization is the mechanical work of encoding structs into bytes efficiently; quantization (encoding a float as a fixed-precision integer) and bit-packing reduce message size significantly. The replicated state is eventually consistent: a client that receives every snapshot will converge on truth, but in between snapshots it is working with stale data. Understanding this gap — when does the client know something, and how far is it from truth? — is the lens through which prediction (Rung 6) and interpolation (Rung 7) make sense. See **L5**.

**Handle:** Take one moving entity and show its sync three ways — as raw inputs, as full state snapshots, and as delta snapshots against a baseline — and compare the bytes-on-wire and failure modes of each.

---

## Rung 6 · [Intermediate] Predicting The Local Player

**Concept cluster:** client-side prediction, server reconciliation, input sequence numbers, pending-input buffer, replay and re-simulation, misprediction and correction, rubber-banding, prediction-error smoothing, authoritative correction

The naive authoritative loop makes the player feel their inputs one full RTT later. Client-side prediction eliminates most of that lag for the local player: the client applies its own inputs immediately, advancing its local simulation without waiting for the server, and simultaneously sends those inputs to the server. Each input is stamped with a sequence number. When the server's authoritative state arrives (tagged with the last input sequence number it has processed), the client checks whether its local state at that sequence number matches the server's. If they match, it discards the old predicted states. If they diverge — due to a collision with another player, a physics edge case, or a server-side game event — the client snaps to the server's authoritative position and replays all inputs that have not yet been acknowledged, re-simulating from the correction forward to produce a new present-moment state.

When the correction is large and abrupt, the player sees "rubber-banding" — the character visibly snaps backward and then lurches forward. Good implementations smooth small corrections over a few frames rather than snapping, making them nearly imperceptible. Client-side prediction with server reconciliation is the single highest-leverage latency-hiding technique for the local player; games like Quake (1996) demonstrated it could make a shooter feel responsive even on dial-up. What it does not do is make remote players move smoothly — their states arrive in discrete server-rate packets, which the next rung addresses. See **L6**.

**Handle:** Trace a single mispredicted move end to end: stamp inputs with sequence numbers, apply locally at once, and when the authoritative state arrives, snap to it and replay the still-pending inputs — then show where rubber-banding appears.

---

## Rung 7 · [Advanced] Smoothing The Other Players

**Concept cluster:** entity interpolation, interpolation delay and snapshot buffer, rendering remote entities in the past, extrapolation and dead reckoning, overshoot and convergence/blending, render time vs simulation time, the two timelines (predicted self in the present, interpolated others in the past)

The local player moves smoothly thanks to prediction, but remote players arrive as discrete state updates at the server's send rate — 20 snapshots per second produces a noticeably jerky presentation if rendered directly. Entity interpolation solves this by maintaining a small buffer of recent snapshots for each remote entity and always rendering them at a render time that lags behind the latest received snapshot by a fixed interpolation delay (typically one to three snapshot intervals, e.g., 50–150 ms). The client smoothly lerps between the two surrounding snapshots for each rendered frame, producing fluid motion as long as snapshots arrive faster than they are consumed.

When snapshots stop arriving (packet loss), the client must extrapolate — projecting forward from the last known state using velocity or a motion model. This is sometimes called dead reckoning. Extrapolation works briefly but diverges quickly for characters with complex motion, so most implementations blend the extrapolated position back to the received truth when the next snapshot arrives. The deep architectural insight of this rung is that a client renders two different moments of time simultaneously: the local player exists at (approximately) the present, thanks to prediction, while remote players are rendered 50–150 ms in the past. This is not a bug — it is a deliberate tradeoff to achieve smoothness — but it means that what the local player shoots at is not where those players actually are on the server right now. That discrepancy is a fairness problem, and it is exactly what the next rung resolves. See **L7**.

**Handle:** Diagram a client buffering snapshots and rendering remote players a fixed delay in the past, then show on the same timeline why the local predicted self and the interpolated others occupy different moments in time.

---

## Rung 8 · [Advanced] Fairness And Budgets

**Concept cluster:** lag compensation, server-side rewind and hit registration, favor-the-shooter, the 'shot behind cover' tradeoff, bandwidth budget, area-of-interest / relevancy / interest management, priority and send-frequency, quantization and bit-packing

Because remote players are rendered in the past, a hitscan shot that looks like a clean hit on the shooter's screen is aimed at where the target was, not where the server currently places them. Without compensation, all shots from high-latency clients would miss even when aimed correctly. Lag compensation solves this by having the server rewind the game state to the moment the shot was fired (derived from the shooter's clock and latency) and evaluating the hit against the rewound positions. This "favor-the-shooter" approach produces the most satisfying local experience but creates an unintuitive failure mode: a target who has already moved behind cover on the server can still be hit because at the shooter's render time they were exposed. There is no perfect answer — the tradeoff is between shooter fairness and victim fairness, and most competitive shooters accept the shooter-favoring model because the alternative (shots feeling random to the attacker) is worse for engagement.

Bandwidth budget is the other axis of Rung 8. Large sessions with many entities can overwhelm a player's connection if every entity sends at full rate. Area of interest (also called relevancy or interest management) filters each player's update stream to include only nearby or relevant entities, with entities farther away receiving lower send frequency or coarser quantization. A rough bandwidth budget might reserve 5–8 KB/s per player for game state, leaving headroom for voice, reliability overhead, and anti-cheat traffic. Bit-packing and quantization — encoding positions as 16-bit integers over a known range, encoding angles in a byte — typically halve or better the raw byte count of a full-precision snapshot. See **L8**.

**Handle:** Describe server-side rewind for a hitscan shot (reconstruct what the shooter saw at their render time), name the unfair side effect, then build a rough per-player bandwidth budget that uses interest management and quantization to fit a target.

---

## Rung 9 · [Expert] Lockstep Versus Rollback

**Concept cluster:** deterministic lockstep, determinism discipline (synced RNG, float/fixed-point pitfalls), input delay, command/turn synchronization for RTS, rollback netcode (GGPO-style), state save/restore and re-simulation cost, genre fit, relationship to prediction-and-reconciliation

The authoritative-server model assumes a central node simulates the world and distributes results. An entirely different family of techniques assumes all peers can each simulate the world identically — no central authority needed — if and only if they start from the same state and receive the same inputs in the same order. This is deterministic lockstep. Each game turn, every peer waits to collect inputs from all other peers before simulating; the result is guaranteed to match on every machine. The cost is input delay: you cannot advance until you have everyone's inputs, so a peer with 100 ms RTT introduces 50–100 ms of mandatory delay for all players. RTS games (StarCraft, Age of Empires) traditionally used lockstep because simulating thousands of units on a server was expensive and determinism was feasible.

Achieving true determinism is harder than it sounds. Floating-point arithmetic is non-deterministic across different CPU architectures and compilers unless you use fixed-point math or carefully controlled IEEE modes. Random number generators must be seeded identically and advanced in the same order. Any non-determinism silently desyncs all peers with no automatic recovery. Rollback netcode (popularized by the GGPO library and now standard in fighting games) solves the input-delay problem within the lockstep family: each peer predicts remote inputs (typically by repeating the last known input), simulates forward immediately (no input delay), and if the prediction was wrong, rolls back to the last confirmed state and re-simulates up to the present. This requires the ability to snapshot and restore full game state in microseconds — feasible for the small state spaces of fighting games, very expensive for large worlds. Fighting games prefer rollback because even 2–3 frames of input delay destroys the feel of a 60 Hz action game. RTS games with thousands of units often stay on lockstep with added catch-up logic. See **L9**.

**Handle:** Run the same two-player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re-simulate on mismatch), and recommend which fits a 200-unit RTS versus a fighting game, with reasons.

---

## Rung 10 · [Master] Architecting The Whole System

**Concept cluster:** architecture selection by genre, latency and bandwidth budgets at scale, matchmaking (skill rating, latency-based pooling, parties, backfill), dedicated-server fleets and scaling cost, anti-cheat defense in depth (server authority, input validation, statistical detection, client integrity, encryption), end-to-end tradeoff judgment

The previous nine rungs are individual instruments. Rung 10 is conducting the orchestra. A staff-level multiplayer architect starts not from a technique but from a genre contract: what latency is tolerable, how many players, what does cheating cost the business, and what does infrastructure cost per concurrent session? A turn-based strategy game with 4 players can tolerate 500 ms of latency and costs nearly nothing to host; a 100-player battle royale with anti-cheat requirements demands dedicated servers, sub-100 ms RTT matchmaking pools, and a full anti-cheat stack.

Matchmaking is where players enter the system: skill rating (Elo, TrueSkill, or proprietary variants) ensures competitive fairness; latency-based pooling ensures peers are physically close enough for the chosen netcode to work; party handling keeps friend groups together while maintaining match quality; backfill replaces dropped players mid-session. Dedicated-server fleets must scale with demand — cloud providers (AWS GameLift, Azure PlayFab, Google Cloud) offer auto-scaling server allocation, but cost modeling matters: each concurrent session costs real money, and session length, fill rate, and server density all feed the unit economics. Anti-cheat is defense in depth, not a single solution: server authority (Rung 4) eliminates state-injection cheats; input validation (bounds-checking speed, fire rate, impossible actions) catches automation; statistical detection flags outlier accuracy, movement, or economy patterns over many sessions; client integrity checks (kernel-mode anti-cheat, code signing, memory scanning) raise the cost of modification; encryption prevents trivial packet injection. No single layer is sufficient; the realistic goal is raising the cost of cheating above the reward. At the top of the ladder, the deliverable is not a technique but a judgment: given this game's genre, audience, and budget, here is the stack, here are the tradeoffs I accepted, and here is the operational plan to run it. See **L10**.

**Handle:** Given a game concept, produce a one-page architecture decision: topology, authority model, what to sync, prediction/interpolation choices, lockstep-vs-rollback call, a matchmaking sketch, and a defense-in-depth anti-cheat plan — each justified against the genre's latency budget, player count, and cost.
