# Multiplayer & Game Networking — Sync, Lag, and Authority

Every multiplayer game is an attempt to convince players in different physical locations that they share one world at one moment — and physics guarantees they cannot. This lesson teaches the complete arc from "why is there lag at all" to "how do I architect a whole networked game." By the end, you will be able to explain the physical floor on latency, choose a network topology, implement an authoritative server, decide what to synchronize, hide latency for the local player and for everyone else, make hit detection feel fair, choose between lockstep and rollback, and produce a full architecture decision — topology, authority, sync strategy, matchmaking, anti-cheat — for any game concept, justified against genre, player count, and budget.

The ten levels build strictly on each other: transport (how bits move) enables topology (who talks to whom), which enables authority (who decides truth), which enables sync strategy (what gets sent), which enables prediction (hiding lag for yourself) and interpolation (hiding lag for others), which together expose a fairness problem that lag compensation and bandwidth budgeting solve, which sits alongside an entirely different family — lockstep and rollback — for when there's no central authority, and it all culminates in system-level architecture judgment.

**How to use this lesson:** Read it top to bottom once for the throughline, then use it as a sparring partner — ask to be quizzed on any level's "Prove it" artifact, or ask "why" on any claim. Everything here is self-contained; no other file is needed.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why no networked game can show every player the same instant — the physics of latency, bandwidth, jitter, loss |
| 2 | Beginner | Choose delivery guarantees (TCP/UDP/reliability spectrum) per message type and justify why action games build on UDP |
| 3 | Novice | Choose a network topology (client-server, listen server, P2P mesh) and defend bandwidth/cost/trust tradeoffs |
| 4 | Novice | Implement the naive authoritative server loop and explain its full-RTT input lag cost |
| 5 | Intermediate | Choose what to synchronize — inputs, full snapshots, or delta snapshots — and compare bytes and failure modes |
| 6 | Intermediate | Implement client-side prediction with server reconciliation to hide latency for the local player |
| 7 | Advanced | Implement entity interpolation/extrapolation to smooth remote players, understanding the two-timeline architecture |
| 8 | Advanced | Implement lag compensation for fair hit registration and build a bandwidth budget with interest management |
| 9 | Expert | Choose between deterministic lockstep and rollback netcode based on genre, state size, and player count |
| 10 | Master | Produce a full architecture decision: topology, authority, sync, prediction, lockstep/rollback, matchmaking, anti-cheat |

---

## Level 1 · Beginner: The Latency Problem

**Concept cluster:** round-trip time (RTT/ping), latency vs bandwidth, jitter, packet loss, the speed-of-light floor, game loop and tick, the network as unreliable and delayed, the shared illusion.

**Teaching**

Every game runs a **game loop**: read input, update the world, render, repeat. One pass is a **frame**. Multiplayer games add a **tick** — a discrete, fixed-rate simulation step, often run on a server independent of rendering (common tick rates: 20, 60/64, 128 Hz). The tick rate sets a floor on how often authoritative state can possibly change: a 20 Hz server cannot give you new ground truth more than every 50 ms, no matter how fast your local frame rate is.

**Latency** is one-way travel time; **round-trip time (RTT)**, colloquially "**ping**," is out-and-back. These are governed by the **speed-of-light floor**: electrical signals in fiber travel at roughly two-thirds the speed of light in vacuum (~200,000 km/s), so a coast-to-coast US signal takes ~20 ms one-way at minimum, and real-world routing overhead pushes practical RTTs to 60–80 ms even under ideal conditions. No software optimization beats this — it's physics, not code quality. Rough feel bands: under 30 ms is excellent, 30–80 ms is good, 80–150 ms acceptable for most genres (fighting games start to suffer), 150–300 ms is noticeable lag, over 300 ms is unpleasant for most real-time genres.

**Latency and bandwidth are independent axes.** Latency is delay (how long one byte takes); bandwidth is throughput (how many bytes per second the pipe carries). A satellite link can have enormous bandwidth and terrible latency simultaneously — you cannot buy back milliseconds with more megabits. Most game sessions use only 10–100 kbps; the scarce resource is time, not throughput.

**Jitter** is variance in packet arrival timing — a router or wireless link queues packets unevenly, so consecutive packets sent 50 ms apart might arrive 45 ms, then 80 ms, then 55 ms apart. Rendered naively, jitter looks like stuttery, uneven motion. **Packet loss** is packets that never arrive at all — normal residential loss is 0.1–1%, with spikes to 5–10% on bad connections. Games must design for nonzero loss as a baseline assumption, not an edge case.

Putting it together: the **shared illusion** is the entire point of multiplayer engineering. Every player's machine is working from information that is at least one RTT stale, and any input they send won't affect anyone else's world for at least that long. Two players are never truly looking at "the same instant" — every technique in the levels that follow exists to hide this gap without eliminating it, because it cannot be eliminated.

**Prove it:** Draw a two-clock timeline showing one player's action, its trip to the host, and the reply coming back, and explain in plain English why both screens cannot show the truth at the same instant.

---

## Level 2 · Beginner: Packets and Transport

**Concept cluster:** packets/datagrams, sockets and ports, UDP vs TCP, head-of-line blocking, reliable vs unreliable delivery, ordering and acknowledgements, the reliability spectrum, MTU/fragmentation, why action games build on UDP.

**Teaching**

Data crosses the network as **packets** — self-contained envelopes with a header (addressing/metadata) and payload (your data). A **datagram** is a self-contained, independently-routed packet; UDP sends these with no relationship enforced between them. A **socket** is the OS object your program uses to send/receive; a **port** (0–65535) multiplexes many sockets/programs on one machine via the IP+port four-tuple.

**UDP** is minimal: 8-byte header, no handshake, no guarantees of delivery, order, or deduplication — fire and forget. **TCP** guarantees ordered, reliable delivery via acknowledgements and retransmission, at the cost of a three-way handshake before any data flows, and **Nagle's algorithm** batching small writes (games disable this with `TCP_NODELAY`). TCP's fatal flaw for games is **head-of-line blocking**: a lost packet stalls delivery of everything behind it until the lost one is retransmitted — for a 60 Hz position stream, this manifests as visible freezes, and worse, by the time the retransmit arrives the "recovered" old data is already stale and worthless. Since position updates are superseded within milliseconds anyway, waiting for a perfect retransmit of old data is strictly worse than just accepting the loss and moving on. This is *the* reason action games build custom reliability on UDP instead of using TCP wholesale.

Reliability is a **spectrum**, not a binary: unreliable-unordered (fire and forget — best for state that's replaced every tick, like positions), unreliable-sequenced (discard anything older than the last accepted packet — always show latest, never stale), reliable-unordered (must arrive, order doesn't matter — e.g., independent pickup events), and reliable-ordered (must arrive, in order — chat). Building your own reliability on UDP is mechanically simple: attach a **sequence number** to each packet, have the receiver send back **acknowledgements** (or a compact **bitmask ACK** covering the last 32 packets), and retransmit anything un-acked after a timeout — applied selectively, per channel, only where it's worth the cost.

**MTU** (Maximum Transmission Unit) caps packet size — Ethernet's is 1500 bytes, and after IP/UDP headers you have roughly 1472 usable bytes, with games conventionally targeting under ~1200 to leave headroom for VPNs/tunnels. Exceeding the MTU causes **fragmentation**: if any one fragment is lost, the entire datagram is lost, and some routers/firewalls drop fragments outright. Keep packets small; split large state across multiple packets with priority ordering instead.

Real games rarely hand-roll all of this — libraries like ENet, Valve's GameNetworkingSockets, KCP, WebRTC data channels, or QUIC (which solves head-of-line blocking at the stream level) provide UDP-based transport with configurable reliability channels, and every major engine (Unity, Unreal, Godot) follows the same pattern: UDP at the bottom, app-layer reliability and channels on top.

**Prove it:** For chat, player movement, and a one-time pickup event, pick a delivery mode (reliable-ordered, reliable-unordered, or unreliable) and justify each choice in two sentences.

---

## Level 3 · Novice: Who Hosts the Game

**Concept cluster:** client-server, peer-to-peer mesh, dedicated server vs listen server, star vs mesh topology, bandwidth scaling with player count, host latency advantage, NAT traversal and relays, cost/trust tradeoffs.

**Teaching**

Once packets can move, someone has to own the truth. Three topologies dominate.

A **dedicated server** runs on hardware no player controls, in a **star topology**: every client talks only to the server, never to each other. Bandwidth scales **linearly** with player count — the server's outbound cost is (per-client bytes) × N, and adding a 64th player costs one more stream, not connections to 63 others. Trust is high (the server validates everything), cost is ongoing (you pay for the machine), and every player pays the same latency cost relative to server location — no one gets an unfair edge from where they sit.

A **listen server** is architecturally the same star shape, but one player's machine *is* the server. That player's inputs never cross the network — they're applied at local speed — giving them a real, structural **host advantage** (a fighting-game trade the host wins by default, an FPS duel they win more often). It costs nothing to run (the host donates CPU/bandwidth) but the session usually dies if the host disconnects (**host migration** exists but is complex and rarely seamless), and trust is lower — the host's machine could be tampered with.

**Peer-to-peer full mesh** connects every player directly to every other player. Bandwidth scales **quadratically**: N×(N−1)/2 connections total, so 4 players is 6 connections (fine), 64 players is 2,016 (physically impractical on consumer connections). P2P has no hosting cost and can have excellent latency between geographically close peers, but there's no central authority to resolve disputes — you either designate one peer as authority (collapsing back to listen-server), use **deterministic lockstep** (everyone runs an identical simulation from shared inputs — Level 9), or use **rollback netcode**. Trust is lowest here; there's no referee.

P2P also drags in **NAT (Network Address Translation)**: home routers hide devices behind one public IP and, by default, block unsolicited inbound packets — fine for outbound connections, hostile to peer-initiated connections. **STUN** lets a peer discover its own public-facing address so two peers can attempt simultaneous "hole punching"; when that fails (common with symmetric NAT on corporate/cellular networks), a **TURN relay server** forwards all traffic as a fallback, at the cost of an added hop and bandwidth bill. **ICE** is the framework combining direct-attempt, STUN, and TURN into one negotiation. The key lesson: "P2P" does not mean "zero infrastructure" — you still need STUN/TURN servers, just much lighter ones than a simulation host.

Decision framework: cooperative small groups of trusted friends → listen server is fine (accept the host advantage). Competitive or large-scale → dedicated server, full stop, because trust and bandwidth scaling both demand it. Small player counts with tight latency requirements and a deterministic simulation (fighting games, some RTS) → P2P with lockstep or rollback.

**Prove it:** Draw client-server, listen-server, and full-mesh P2P side by side, then for a 4-player co-op game and a 64-player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.

---

## Level 4 · Novice: The Authoritative Server

**Concept cluster:** server authority, "never trust the client," the trust boundary, the naive dumb-client loop, game state ownership and replication, authority as the root of anti-cheat, full round-trip input lag of the naive model.

**Teaching**

With topology settled, the next question is correctness: when clients disagree, who's right? The answer, for anything competitive or cooperative-with-stakes, is the **authoritative server** — a single simulation that *is* the definition of truth. This draws a **trust boundary**: everything the client sends is untrusted input; everything the server decides is canon. Clients send **inputs** (button presses, intents) — never state claims ("I'm at position X") — and the server, which owns and simulates the world, decides what happens and replicates the result back.

This is the structural root of anti-cheat. If the server never accepts a client's claim about its own position, health, or ammo — only validated inputs — then there's no channel through which a modified client can inject a false outcome. Infinite ammo, teleporting, self-healing: all of these require the server to believe something the client said about itself, and an authoritative server simply never asks. It computes independently. (This doesn't stop every cheat — speed-hacks that abuse legitimate-looking inputs, statistical exploits, and social engineering survive — but it eliminates the whole "modify local memory to win" category.)

The **naive authoritative loop** is deceptively simple: client polls input → sends it to server → server validates and simulates one tick → server sends resulting state back → client renders it. This is correct, and it is also slow: total delay from keypress to visible response is **2L + P** ≈ one full RTT (L = one-way latency, P = negligible server processing time). At 100 ms RTT, every action feels 100 ms late — like moving through wet concrete. This isn't a bug to be optimized away with faster code; it's the honest cost of correctness in the simplest possible design, and it's precisely the problem Levels 6–8 exist to hide.

**Ownership** (which machine's simulation is authoritative for an object) and **replication** (copying that authoritative state out to observers) are the two halves of this model. In the pure naive version, the server owns everything — every character, every projectile, every pickup — and clients hold only read-only, always-somewhat-stale copies.

**Prove it:** Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round-trip of input lag.

---

## Level 5 · Intermediate: What to Synchronize

**Concept cluster:** input synchronization, state synchronization, snapshot synchronization, tick rate vs send rate, fixed simulation step, serialization, full vs delta snapshots, baselines and delta compression, eventual consistency.

**Teaching**

Knowing you must synchronize the world is different from knowing what bytes to actually put on the wire. There are three classic strategies.

**Input synchronization** sends only raw player commands; the receiver re-simulates locally from those inputs, which requires every peer's simulation to be **deterministic** — same inputs always produce the same outcome, bit for bit. This is the lockstep family (Level 9) and it's extremely cheap on the wire (a tick's worth of movement + button state can be under 10 bytes), but it's fragile: any divergence in physics or floating-point behavior between machines silently breaks the guarantee with no automatic recovery.

**State (snapshot) synchronization** instead sends the actual current values — positions, velocities, health — with no re-simulation required on the receiving end. **Full snapshots** send every field regardless of whether it changed; simple and catastrophe-tolerant (drop ten packets, the eleventh fully repairs you) but bandwidth-heavy — 64 entities at ~38 bytes each, 20 times a second, is ~49 KB/s downstream before overhead. **Delta snapshots** send only fields that changed since an agreed **baseline** the client has acknowledged — often cutting bytes by half or more, since most game state doesn't change tick to tick (a standing-still player needs almost nothing sent). The mechanism: server computes a **field-presence bitmask** against the baseline, sends only the changed values. This is what Source engine and Unreal's replication system do under the hood.

Delta compression's critical failure mode is **baseline mismatch**: if the client never actually received the baseline the server is diffing against, applying the delta produces garbage — the entity appears in the wrong place with wrong stats. The two standard defenses are (1) only using baselines the client has explicitly acknowledged, and (2) periodic full-snapshot resets as a safety valve when acknowledgment lapses.

**Tick rate** (how often the server *simulates*, e.g. 64 Hz) and **send rate** (how often it *transmits* to a given client, e.g. 20 Hz) are deliberately decoupled — simulating fine-grained but sending coarser saves bandwidth, with clients interpolating the gaps (Level 7). **Serialization** is the mechanical encoding of structs to bytes; **quantization** (encoding a float as a fixed-precision integer over a known range) is the single biggest lever for shrinking messages further.

The unifying concept is **eventual consistency**: replicated state on a client may be momentarily stale or wrong, but given enough time without further changes, it converges to the server's truth. This is fine for background/remote entities (50–100 ms of staleness is invisible) but not for the local player's own feel of control — which is exactly why prediction exists.

**Prove it:** Take one moving entity and show its sync three ways — as raw inputs, as full state snapshots, and as delta snapshots against a baseline — and compare the bytes-on-wire and failure modes of each.

---

## Level 6 · Intermediate: Predicting the Local Player

**Concept cluster:** client-side prediction, server reconciliation, input sequence numbers, pending-input buffer, replay/re-simulation, misprediction and correction, rubber-banding, prediction-error smoothing, authoritative correction.

**Teaching**

The naive loop makes the local player feel every action one full RTT late — unacceptable for anything fast-twitch. **Client-side prediction** fixes this for the *local* player specifically: apply your own input to your own local simulation the instant you generate it, rendering the result immediately, while simultaneously sending that same input to the server for eventual validation.

The mechanism has two halves. Each input is stamped with a monotonically increasing **sequence number** and stored, along with the state it produced, in a **pending-input buffer** — everything sent but not yet acknowledged. When the server's authoritative state arrives tagged with `seq_ack` (the highest input sequence it has processed), the client runs **server reconciliation**: discard all buffered entries at or below `seq_ack` (the server has spoken for those), **snap** the simulation to the server's authoritative values, then **replay** — re-run the physics step for every remaining pending input, in order, using the exact same `dt` each was originally recorded with. The result of that replay is the corrected "now."

If nothing diverged, replay reproduces exactly what was already on screen and the correction is invisible. A **misprediction** happens when replay produces something different — typically because the client was missing information the server had (a collision, another player's action, a server-side event like damage or knockback), or because physics diverged due to non-determinism. The visible symptom of an unsmoothed, large misprediction is **rubber-banding**: the character appears to snap or lurch backward as a jarring correction is applied. The fix is **prediction-error smoothing** — instead of snapping instantly, blend the *visual* position toward the corrected simulation position over roughly 100–300 ms (keeping the underlying simulation/hitbox state authoritative and instant, so aiming and collision never lag behind what's really happening). A common production pattern uses a threshold: small errors get smoothed, large errors snap immediately (because a big real event, like getting hit, should be felt, not hidden).

Not everything should be predicted. Predict the local player's own movement, ability cooldowns, and simple self-fired projectiles. Do **not** predict contested shared resources (two players racing for a pickup), physics objects that interact with others, or complex server-side ability logic — divergence there is near-guaranteed and the correction will look like a bug (resources vanishing, items un-picking-up).

**Prove it:** Trace a single mispredicted move end to end: stamp inputs with sequence numbers, apply locally at once, and when the authoritative state arrives, snap to it and replay the still-pending inputs — then show where rubber-banding appears.

---

## Level 7 · Advanced: Smoothing the Other Players

**Concept cluster:** entity interpolation, interpolation delay and snapshot buffer, rendering remote entities in the past, extrapolation/dead reckoning, overshoot and convergence blending, render time vs simulation time, the two timelines.

**Teaching**

Prediction solves the local player's feel, but it cannot apply to remote players — you don't have their inputs, only their discrete, server-rate state updates (e.g. 20/second), which if rendered directly look jerky and jittery, especially under real-world jitter in arrival timing.

The fix is **entity interpolation**: buffer a short window of recent, timestamped snapshots per remote entity, and always render that entity at a **render time** that deliberately lags the latest received data by a fixed **interpolation delay** — typically one to three snapshot intervals (50–150 ms). At each frame, find the two snapshots that bracket the render time and **lerp** between them. As long as the buffer is deep enough relative to jitter, two bracketing snapshots are (almost) always available, and the motion is smooth regardless of how irregular the underlying packet arrivals were. For rotation, linear interpolation of raw angles produces artifacts (wrong-direction turns, wraparound bugs) — the correct tool is **slerp** (spherical linear interpolation) on quaternions, which maintains constant angular velocity along the shortest arc.

Choosing the delay is a tradeoff: deeper buffers absorb more jitter and look smoother but push remote players further into the past; shallower buffers feel more current but stutter more under jitter. A practical heuristic sets the delay to roughly two to three tick intervals above the measured jitter standard deviation.

When the buffer runs dry — a burst of loss, no snapshot ahead of render time — the client must either freeze (safe, looks like a brief stutter, and *is* accurate to what actually happened) or **extrapolate**: project the entity forward using its last known velocity (**dead reckoning**). Extrapolation works for a snapshot or two of straight-line motion but **overshoots** badly the moment the entity turns, stops, or jumps; most implementations cap extrapolation at one or two missed snapshots and freeze beyond that. When a real snapshot finally arrives after extrapolation, snapping instantly to it creates a visible teleport — so implementations use **convergence blending**: smoothly steer from the (wrong) extrapolated position to the (correct) true position over ~100–200 ms, rather than snapping.

The deep architectural insight of this level: a client is simultaneously rendering **two timelines**. The local, predicted player exists at approximately the present (**simulation time**). Every remote entity is rendered at **render time** = now − interpolation delay, i.e., 50–150 ms in the past. This is not a bug — it's the deliberate, correct tradeoff for smoothness — but it means what you're aiming at on your screen is not where that player actually is on the server right now. That gap is a fairness problem, and it's exactly what the next level resolves.

**Prove it:** Diagram a client buffering snapshots and rendering remote players a fixed delay in the past, then show on the same timeline why the local predicted self and the interpolated others occupy different moments in time.

---

## Level 8 · Advanced: Fairness and Budgets

**Concept cluster:** lag compensation, server-side rewind and hit registration, favor-the-shooter, the "shot behind cover" tradeoff, bandwidth budget, area-of-interest/relevancy/interest management, priority and send-frequency, quantization and bit-packing.

**Teaching**

Because remote players are rendered in the past (Level 7), a hitscan shot that looks perfectly aimed on the shooter's screen is aimed at where the target *was*, not where the server currently places them. Left uncorrected, high-latency players would miss constantly despite perfect aim.

**Lag compensation** fixes this via **server-side rewind**: the server keeps a rolling **history buffer** — timestamped past positions/hitboxes for every entity, typically 200 ms to 1 second deep. When a shot arrives, the server computes a render timestamp (roughly server time minus the shooter's one-way latency and interpolation delay — often reported directly by the client and sanity-clamped against a **rewind cap**), rewinds relevant entities to that moment, runs the hit test against the *rewound* positions, applies the result, then restores current state. This is the **favor-the-shooter** philosophy: judge the shot by what the shooter actually saw.

The tradeoff has a name and a real cost: **"shot behind cover."** A victim who has genuinely, visibly reached cover on their own screen can still die, because from the shooter's lagged perspective they were still exposed. This isn't a bug to be fixed — it's a deliberate, industry-standard choice, because the alternative (shots that look perfectly aimed but mysteriously miss) feels worse to players and damages engagement more than an occasional unfair death. Mitigations include capping how far the server will rewind (bounding the abuse window and the unfairness window together) and, more rarely, extrapolating victim positions slightly more generously or treating melee differently from ranged hitscan.

Zooming out from the individual shot: a server cannot send full state for every entity to every client at full rate — the bandwidth is prohibitive and most of it is irrelevant (a player fighting on one side of a 100-player map doesn't need 60 Hz updates on someone kilometers away). **Area of interest (AoI)**, also called relevancy filtering or interest management, restricts each client's update stream to entities that are actually relevant — by distance radius, by precomputed visibility volumes (PVS), by zone/sector subscription, or by importance overrides (flag carriers, bosses) layered on top of pure proximity. AoI is simultaneously a bandwidth optimization *and* an anti-cheat measure — if a client's process never receives data about what's around a corner, no wallhack can reveal it, because the information was never sent.

Among relevant entities, **priority scheduling** and **send-frequency scaling** further ration bandwidth: nearby, fast-moving, or combat-engaged entities get higher priority and update rate; distant or static entities get deprioritized to a lower tick, e.g. 60 Hz close / 20 Hz mid / 5 Hz far.

Finally, **quantization** (encoding a float as a fixed-precision integer over a known range — e.g., 16-bit position instead of 32-bit float) and **bit-packing** (not rounding to byte boundaries — 7 bits for 0–100 health, 12 bits for a rotation) typically halve or better the raw byte count of an update. A neat trick worth knowing: a unit quaternion has 4 components but only 3 degrees of freedom, so **smallest-3 compression** drops the largest component (recoverable from the identity that the magnitudes sum to 1) and encodes the rest plus a 2-bit tag — roughly a 75% size reduction versus a raw float quaternion. Putting all of this together, a **bandwidth budget** works backward from a target (e.g., 120 KB/s per client) through tick rate to bytes-per-tick, then allocates that budget across categories (visible player states, world events, your own state, projectiles, protocol overhead) with headroom reserved for bursts.

**Prove it:** Describe server-side rewind for a hitscan shot (reconstruct what the shooter saw at their render time), name the unfair side effect, then build a rough per-player bandwidth budget that uses interest management and quantization to fit a target.

---

## Level 9 · Expert: Lockstep versus Rollback

**Concept cluster:** deterministic lockstep, determinism discipline (synced RNG, float/fixed-point pitfalls), input delay, command/turn synchronization for RTS, rollback netcode (GGPO-style), state save/restore and re-simulation cost, genre fit, relationship to prediction-and-reconciliation.

**Teaching**

Everything through Level 8 assumed a central authoritative server. A completely different family assumes **no** central authority: every peer runs an identical simulation and stays in sync purely because it starts from the same state and processes the same inputs in the same order. This is **deterministic lockstep**, and it requires earning determinism first, through strict discipline: a shared, deterministically-seeded RNG advanced identically on every machine (not a language's default global RNG); **fixed-point arithmetic** instead of floats wherever cross-platform bit-exactness matters, because IEEE 754 floating-point operation *ordering* is not guaranteed identical across CPUs/compilers/optimization flags (fused-multiply-add being a classic silent divergence source); deterministic iteration order (sorted containers, never relying on hash-map ordering); and either single-threaded simulation or a job system with a fixed, deterministic merge order. Any lapse causes a **desync** — silent, unrecoverable divergence between machines — which production systems catch via periodic **checksum validation** across peers.

Under lockstep, the simulation advances in **turns**; no peer advances turn N until it has every other peer's input for turn N. This guarantees byte-identical state everywhere and needs only tiny input messages on the wire (not full state) — but the literal wait means the whole session moves at the pace of its slowest connection. The standard mitigation is **input delay**: deliberately execute input K turns after it was captured (not immediately), giving the network exactly enough slack to deliver everyone's inputs before they're needed, so nobody actually stalls — everyone just plays K turns "behind," a constant, predictable lag rather than a variable stutter. RTS games historically batch inputs into larger **command turns** (fewer, larger syncs) to further reduce network chatter; 4–8 frames (roughly 130–260 ms) of input delay is broadly tolerable for click-to-move RTS play, but would be a dealbreaker for a fighting game's frame-perfect timing.

**Rollback netcode** (popularized by the GGPO library, standard in modern fighting games) solves lockstep's stall problem within the same deterministic-simulation family: each peer **predicts** what remote players are doing (typically "repeat their last known input"), simulates forward immediately with no stall, and if a real input later arrives and contradicts the prediction, **rolls back** to the last confirmed state, then **re-simulates** forward through to the present with the corrected input — all ideally within a single rendered frame, invisible if brief. This requires the ability to save and restore complete simulation state in microseconds, which is cheap for a fighting game (two characters, a few KB of state) and expensive for hundreds of interacting RTS units with pathfinding (tens of KB per snapshot, and re-simulating several frames of that cost can blow a frame budget outright). This is precisely why fighting games overwhelmingly choose rollback (tiny state, high prediction accuracy since players hold inputs for many frames, and the genre cannot tolerate *any* added input delay) while large-unit-count RTS games overwhelmingly stay on lockstep with input delay (state too large and expensive to snapshot/re-simulate cheaply, and the genre already tolerates a small constant delay on unit orders).

Rollback is conceptually the same idea as client-side prediction and reconciliation (Level 6) — predict, then correct on mismatch — just applied symmetrically to *every* peer's inputs rather than only your own, with no central server arbitrating.

**Prove it:** Run the same two-player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re-simulate on mismatch), and recommend which fits a 200-unit RTS versus a fighting game, with reasons.

---

## Level 10 · Master: Architecting the Whole System

**Concept cluster:** architecture selection by genre, latency and bandwidth budgets at scale, matchmaking (skill rating, latency-based pooling, parties, backfill), dedicated-server fleets and scaling cost, anti-cheat defense in depth, end-to-end tradeoff judgment.

**Teaching**

The previous nine levels are individual instruments; this one is conducting the orchestra. A staff-level architect starts from a **genre contract**: what latency is tolerable, how many concurrent players, what does cheating cost the business, and what does infrastructure cost per session? Every dimension interacts with every other: topology, authority model, what to sync, prediction/interpolation policy, and the lockstep-vs-rollback call are not independent choices — player count and latency budget largely determine topology, which largely determines the rest.

As a compressed decision tree: 2–16 players with a deterministic, cheaply-snapshottable simulation and tight latency needs → P2P with rollback (plus a relay for NAT/anti-cheat). Competitive or economy-sensitive games at any scale from 2 to hundreds of players → dedicated server, non-negotiable, because trust and linear bandwidth scaling both demand it. Thousands of concurrent players → sharded dedicated clusters. Authority itself isn't binary — server owns anything that affects other players or the economy (movement with lag compensation, hit detection, damage, currency); clients can own anything purely local and inconsequential (camera angle, cosmetic emotes, UI).

**Matchmaking** is where players enter the system, and it's fundamentally a queueing problem balancing match quality against wait time. **Skill rating** systems — Elo for simple 1v1, or Bayesian systems like TrueSkill that model each player as a mean/uncertainty distribution for team games — assign a comparability score; **ticket aging** widens the acceptable skill/latency range the longer someone waits, trading quality for speed as patience runs out. **Latency-based pooling** groups players by measured RTT to a region/server so no one gets a structural disadvantage the topology can't fix. **Parties** (premade groups) are scored as a unit, usually with a coordination bonus applied to the group's effective rating. **Backfill** replaces disconnected players in an in-progress match, aged aggressively since the match is already underway and every second of imbalance matters.

Server fleets carry real, ongoing cost: CPU-hours per concurrent match, bandwidth per client, and the practical ceiling on matches-per-core is well below the theoretical one once OS overhead, I/O, and GC pauses are accounted for. Fleet orchestration platforms (Agones, GameLift, Multiplay) handle allocation, health monitoring, teardown, and scaling; the professional pattern pre-warms capacity ahead of predicted demand rather than reacting after queues already hurt.

**Anti-cheat is defense in depth — no single layer is sufficient, because a rational adversary just attacks whichever layer is weakest.** Layer 1, **server authority**, is the most powerful single measure: if the server is the only machine whose decisions count, client-side manipulation of position, ammo, or health simply has nowhere to matter. Layer 2, **input validation**, checks every incoming action against physically plausible bounds (speed caps, fire-rate caps, resource balances) before applying it — tuned permissively enough to tolerate real jitter-induced catch-up without false-flagging honest laggy players. Layer 3, **statistical detection**, catches what validation can't: technically-legal-but-inhuman aim snap velocity, superhuman reaction times, outlier hit rates — usually analyzed offline against a clean-player baseline, feeding a suspicion score rather than an instant auto-ban, because false positives are costly. Layer 4, **client integrity**, detects tampering (modified binaries, injected code, memory scanning) — kernel-level anti-cheat is powerful but invasive and controversial; user-space checks are weaker but less so. Layer 5, **encryption** (DTLS over UDP being the norm), prevents trivial packet forgery/replay, and **state culling** (never sending fog-of-war-hidden data to a client at all) defeats ESP/wallhacks structurally, the same AoI machinery from Level 8 doing double duty as security.

The deliverable at this level isn't a technique — it's a judgment call, written down: given this game's genre, audience, and budget, here is the stack, here are the tradeoffs accepted, here is the operational plan. That one-page brief — topology, authority, sync strategy, prediction/interpolation policy, lockstep-vs-rollback call, matchmaking sketch, anti-cheat plan, each justified by latency budget, player count, and cost — is the artifact a master-level architect produces in twenty to thirty minutes once the framework is internalized.

**Prove it:** Given a game concept, produce a one-page architecture decision: topology, authority model, what to sync, prediction/interpolation choices, lockstep-vs-rollback call, a matchmaking sketch, and a defense-in-depth anti-cheat plan — each justified against the genre's latency budget, player count, and cost.

---

## Glossary

**Acknowledgement (ACK)** — Message confirming a specific packet arrived. TCP sends these automatically; UDP-based reliability schemes implement their own.

**Anti-cheat** — Layered technical/statistical measures preventing or detecting cheating; no single layer suffices alone.

**Area of Interest (AoI)** — See Interest Management.

**Authoritative Correction** — Overwriting a client's local predicted state with the server's authoritative result during reconciliation.

**Authoritative Server** — The single source of truth for game state; clients send inputs, server decides outcomes.

**Backfill** — Replacing disconnected players in an in-progress match.

**Bandwidth** — Maximum data throughput of a connection (bits/sec); independent of latency.

**Bandwidth Budget** — The max data a server/peer sends per second per client (or globally), allocated across categories.

**Baseline (delta compression)** — A previously agreed snapshot both sides hold; future updates encode only the diff from it.

**Bit-packing** — Encoding values using only the bits their range needs, not full byte/word boundaries.

**Client** — A player's process; renders and gathers input but (in client-server) does not own authoritative state.

**Client-Server** — Star topology: one authoritative server, all others connect to it.

**Client-Side Prediction** — Applying local input immediately without waiting for server confirmation.

**Client Integrity** — Anti-tamper checks on the client binary/memory (code signing, kernel AC, memory scanning).

**Command/Turn Synchronization** — In lockstep, batching commands into turns all peers execute identically once collected.

**Convergence/Blending** — Smoothly steering a wrong extrapolated position toward the corrected true position rather than snapping.

**Datagram** — A self-contained, independently routed packet; UDP's unit of transmission.

**Dead Reckoning** — See Extrapolation.

**Dedicated Server** — A server process with no local player, hosting the simulation neutrally.

**Delta Compression / Delta Snapshot** — Sending only changed fields since a baseline, not the full state.

**Determinism** — Same initial state + same input sequence → same result, everywhere. Required for lockstep/rollback.

**Deterministic Lockstep** — All peers simulate identically, advancing a turn only once all peers' inputs for it are known.

**Encryption** — Encoding traffic (DTLS/TLS) to block packet injection/replay and protect privacy.

**Entity Interpolation** — Rendering remote entities by lerping/slerping between two bracketing past snapshots.

**Eventual Consistency** — Replicated state converges to truth given time, even if momentarily stale.

**Extrapolation / Dead Reckoning** — Projecting an entity forward from last known position/velocity when new data hasn't arrived.

**Favor-the-Shooter** — Lag-compensation philosophy resolving latency ambiguity in the shooter's favor.

**Fixed Simulation Step** — Advancing simulation at a constant timestep regardless of render rate; required for determinism.

**Float/Fixed-Point Pitfalls** — Floating point ops can differ across hardware/compilers; fixed-point integers guarantee bit-exact results.

**Full Snapshot** — Complete state of all relevant entities, sent regardless of what changed.

**Game Loop** — Read input → update → render, repeated; the tick rate governs how often the sim step runs.

**GGPO** — The canonical open-source rollback netcode library, originally for fighting games.

**Head-of-Line Blocking** — A lost TCP packet stalls all packets behind it until retransmitted; disastrous for high-frequency game state.

**Hit Registration** — Server determining whether an attack connected, often via lag-compensated rewind.

**Host Advantage** — The zero-latency edge a listen-server host has over networked players.

**Input Delay** — Deliberate extra delay before an input takes effect, giving the network time to deliver remote inputs (lockstep).

**Input Sequence Number** — Incrementing ID per input, letting the server ack precisely and the client know what's still pending.

**Input Synchronization** — Sending raw inputs, not outcomes; receivers re-simulate deterministically.

**Input Validation** — Server-side plausibility checks on incoming inputs before applying them.

**Interest Management** — Deciding which entities a given client needs to know about (AoI/relevancy).

**Interpolation / Interpolation Buffer / Interpolation Delay** — Smoothly blending between two known snapshots; the buffer holding them; the fixed lag this introduces (typically 50–150 ms).

**Jitter** — Variance in packet arrival timing.

**Lag / Lag Compensation** — Colloquial delay; server rewinding history to evaluate a past moment fairly (e.g., a shot).

**Latency** — One-way (or round-trip) signal travel time; has a hard physical floor.

**Latency-Based Pooling** — Matchmaking that groups players by similar latency to a region/server.

**Listen Server** — A server co-located with one player's client; simple, host-advantaged, dies with the host.

**Lockstep** — See Deterministic Lockstep.

**Matchmaking** — Grouping players by skill, latency, party, and queue time.

**Misprediction** — Divergence between a client's predicted state and the server's authoritative result.

**MTU** — Largest packet a link forwards unfragmented (Ethernet: 1500 bytes; games target ~1200 payload).

**NAT / NAT Traversal** — Router address-sharing that blocks unsolicited inbound packets; STUN/hole-punching/TURN work around it.

**Network Topology** — The shape of the communication graph: star, full mesh, partial mesh.

**Ordering** — Whether packets are guaranteed to arrive in send order (TCP yes, UDP no).

**Overshoot** — Extrapolation projecting past where the entity actually ends up, requiring a correction.

**Packet / Packet Loss / Fragmentation** — A discrete network data unit; failure to arrive; splitting when exceeding MTU (all-or-nothing loss risk).

**Peer-to-Peer (P2P)** — Direct player-to-player connections, no central simulation server.

**Pending-Input Buffer** — Client-side queue of sent-but-unacknowledged inputs, replayed during reconciliation.

**Ping** — Colloquial RTT.

**Port** — 16-bit number routing packets to the right process on a host.

**Prediction Error / Prediction-Error Smoothing** — The gap between predicted and corrected state; blending that gap away over a few frames instead of snapping.

**Priority (update priority)** — Score determining which updates get sent first under a bandwidth constraint.

**Quantization** — Reducing a value's precision (e.g., float → 16-bit int) to save bytes.

**Relay Server** — Forwards traffic between peers that can't connect directly (TURN); adds latency, guarantees connectivity.

**Reliability Spectrum** — The range from raw unreliable UDP to fully reliable-ordered TCP-like delivery.

**Reliable / Unreliable Delivery** — Guaranteed-with-retransmission vs. no-guarantee delivery modes.

**Render Time vs Simulation Time** — Local player rendered at simulation time (near-present); remote entities at render time (past, by interpolation delay).

**Replication** — Distributing authoritative server state out to clients.

**Re-simulation (Replay)** — Re-running buffered inputs atop a freshly received authoritative state (reconciliation) or atop a restored snapshot (rollback).

**Rollback / Rollback Netcode** — Predicting remote inputs, simulating ahead, then rewinding and re-simulating on misprediction.

**Round-Trip Time (RTT)** — Full out-and-back message travel time; the naive model's minimum observable input lag.

**Rubber-Banding** — Visible snap/lurch from an unsmoothed large prediction correction.

**Send Rate** — How often state is actually transmitted; can be lower than tick rate.

**Serialization** — Converting in-memory state to bytes for transmission.

**Server Authority** — The principle that the server's simulation result is final; nothing the client claims is trusted at face value.

**Server Reconciliation** — Correcting client prediction against arrived authoritative state via snap + replay.

**Server-Side Rewind** — Server maintaining rolling history to reconstruct a past moment for lag compensation.

**Shared Illusion** — The core goal: present all players a consistent world despite each having a different, delayed view.

**Skill Rating** — Numerical competitive-ability estimate (Elo, TrueSkill, etc.) driving matchmaking.

**Snapshot** — A capture of state at a specific tick, sent server → client.

**Socket** — OS endpoint for sending/receiving network data, bound to a port.

**Speed-of-Light Floor** — The irreducible minimum latency set by distance and signal propagation speed.

**Star Topology** — All nodes connect only to a central hub.

**State Synchronization** — Server-driven distribution of canonical state (or diffs) to clients.

**Statistical Detection** — Anti-cheat via aggregate behavioral outlier analysis (aim, reaction time, movement).

**TCP** — Reliable, ordered transport with retransmission; costly head-of-line blocking under loss.

**Tick / Tick Rate** — One discrete simulation step; how many such steps run per second.

**Trust Boundary** — The line between code/data the server trusts and does not.

**UDP** — Minimal, connectionless, unreliable, low-overhead transport; the base most action games build custom reliability on.

**World History (server history buffer)** — Server's rolling record of past entity states, enabling lag-compensation rewind.

**Zero-Input Lag (perceived)** — The felt goal of client-side prediction: instant local response despite real network delay underneath.
