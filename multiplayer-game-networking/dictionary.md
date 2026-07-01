# Multiplayer & Game Networking — Sync, Lag, and Authority — Dictionary

A plain-English reference for every term you will encounter across the Multiplayer & Game Networking study ladder, from raw latency through full production architecture.

---

## A

**Acknowledgement (ACK)** — A message sent by the receiver back to the sender confirming that a specific packet arrived. TCP sends ACKs automatically; UDP-based protocols implement their own ACK schemes when reliability is required.

**Anti-cheat** — The collection of technical and statistical measures that prevent or detect cheating. Defense in depth combines server authority, input validation, statistical anomaly detection, client integrity checks, and encrypted communication, because no single layer is sufficient.

**Area of Interest (AoI)** — See *Interest Management*.

**Authoritative Correction** — When the server sends a state update that disagrees with what a client predicted, the client must discard its prediction and re-simulate from the server's authoritative result. How smoothly this happens determines whether the player sees a jarring "pop" or a subtle correction.

**Authoritative Server** — A server that is the single source of truth for game state. All clients send inputs; the server decides the outcome; clients display what the server says. Nothing the client claims about its own state is accepted at face value.

---

## B

**Backfill** — The process of adding new players to a match that has already started in order to replace players who disconnected. Matchmaking systems must decide when a partial match is playable and when to wait for a full lobby.

**Bandwidth** — The maximum volume of data a network connection can carry per unit of time, usually measured in megabits per second (Mbps). Distinct from latency: a satellite link can have high bandwidth but also very high latency.

**Bandwidth Budget** — The maximum amount of data a server (or a peer) is willing to send per second per client, or globally per tick. Architects set a budget and then decide which updates fit within it, using priority and relevancy to discard low-value data first.

**Baseline (delta compression)** — A previously agreed-upon snapshot that both sender and receiver hold. Future updates are encoded as a *delta* from that baseline rather than a full copy, reducing bytes on the wire.

**Bit-packing** — Encoding values using the minimum number of bits their range actually requires rather than defaulting to full 8- or 32-bit integers. A rotation that only needs 9 bits of precision wastes 23 bits if stored as a 32-bit float; bit-packing reclaims those bits.

---

## C

**Client** — A player's game process that connects to a server (or peers) to participate in a shared game session. Clients render the game and gather local input, but in a client-server model they do not own authoritative game state.

**Client-Server** — A network topology where one machine (the server) holds authoritative game state and all other machines (clients) connect to it in a star pattern. The server runs the simulation; clients send inputs and receive state updates.

**Client-Side Prediction** — A technique where the client immediately simulates the result of its own input locally, without waiting for the server's response, so that local character movement feels instant. The server later confirms or corrects this prediction.

**Client Integrity** — Measures that verify the client executable has not been tampered with — certificate pinning, code signing, memory scanning, and anti-tamper software. One layer of anti-cheat; alone it is insufficient without server authority.

**Command/Turn Synchronization** — In deterministic lockstep, players send their intended commands for a future turn to all other players. Once all commands for that turn are received, every machine simulates it identically and advances together.

**Convergence / Blending** — After extrapolation produces an incorrect position for a remote entity, the client smoothly blends from the wrong extrapolated position toward the corrected received position rather than snapping. This hides interpolation artifacts.

---

## D

**Datagram** — A self-contained, individually addressed unit of data sent over a network. UDP transmits datagrams; each one may arrive, be lost, or arrive out of order independently of all others.

**Dead Reckoning** — See *Extrapolation*.

**Dedicated Server** — A server process that runs purely to host the game — it has no player of its own. It is typically run in a data center, giving all players roughly equal (though nonzero) latency and removing host advantage.

**Delta Compression** — Sending only the fields that changed since the last acknowledged snapshot rather than the full game state every tick. Dramatically reduces bandwidth for games with large but slowly-changing state sets.

**Delta Snapshot** — A snapshot that encodes only the differences from a known baseline. Contrast with *Full Snapshot*.

**Determinism** — The property that given the same initial state and the same sequence of inputs, a simulation always produces exactly the same result on any machine. Required for lockstep and rollback netcode. Subtle sources of non-determinism include floating-point math, hash map iteration order, and unsynchronized random number generators.

**Deterministic Lockstep** — A networking model in which every peer simulates the game identically step by step, advancing only when all peers have submitted their inputs for the current turn. Requires strict determinism; historically used in RTS games.

---

## E

**Encryption** — Encoding network traffic so that third parties cannot read or trivially modify it. Relevant to anti-cheat (prevents packet injection) and privacy. Modern games typically use DTLS or a custom symmetric scheme over UDP.

**Entity Interpolation** — Rendering remote entities at a position calculated by interpolating between two past received snapshots, rather than at their "true" current position. Trades a small display delay (the interpolation buffer) for smooth, glitch-free motion.

**Eventual Consistency** — A property of replicated systems where, given enough time and no new updates, all replicas will converge to the same state. Networked game state is eventually consistent: clients may lag behind the server momentarily but catch up.

**Extrapolation** — Estimating where a remote entity is *right now* by projecting its last known position forward using its last known velocity and heading. Less accurate than interpolation but introduces no additional delay; also called dead reckoning.

---

## F

**Favor-the-Shooter** — A hit-registration policy where, when there is ambiguity about whether a shot connected due to latency, the game resolves the doubt in favor of the shooting player. Reduces frustration for attackers but may feel unfair to victims.

**Fixed Simulation Step** — Running the game simulation at a constant, predictable timestep (e.g., 60 Hz) regardless of rendering frame rate. Essential for deterministic simulation and for making tick-based networking reliable.

**Float / Fixed-Point Pitfalls** — Floating-point arithmetic can produce subtly different results across CPU architectures, compilers, or optimization levels, breaking determinism. Deterministic systems often use fixed-point integers (integers scaled to represent fractions) to guarantee identical results everywhere.

**Full Snapshot** — A complete copy of all relevant game state sent from the server to clients. Simple to implement but bandwidth-intensive; typically replaced by delta snapshots after the naive approach is profiled.

---

## G

**Game Loop** — The central loop of a game process: read input, update simulation, render. In a networked game, the loop also includes reading and sending network packets. The rate at which the loop runs (the tick rate) determines how frequently the simulation advances.

**GGPO** — A widely referenced open-source rollback netcode library (Good Game Peace Out) originally built for fighting games, now generalized. Its design — save state, simulate, roll back, re-simulate — is the canonical rollback model.

---

## H

**Head-of-Line Blocking** — A TCP behavior where a lost packet stalls delivery of all subsequent packets behind it in the stream until the lost packet is retransmitted and received. In a game receiving 60 updates per second, this stall produces visible hitches, which is why many games use UDP.

**Hit Registration** — The server-side process of determining whether an attack connected with a target. In a lag-compensated system this involves rewinding the server's world history to the moment the shooter fired, then checking for collision against the rewound positions.

**Host Advantage** — In a listen-server or peer-to-peer arrangement, the machine that hosts the game simulation has zero latency to the authoritative state, giving that player a competitive edge over remote players who experience round-trip delay.

---

## I

**Input Delay** — A deliberate extra delay imposed on local input before it is sent in lockstep systems. Giving the network a few frames of slack means commands from all peers can arrive before the simulation needs them, avoiding stalls. The tradeoff is that every player's controls feel slightly sluggish.

**Input Sequence Number** — An incrementing integer attached to each input packet so the server can order inputs correctly, detect duplicates, and identify which inputs are still "in flight" waiting for authoritative acknowledgement.

**Input Synchronization** — The networking strategy where clients send their raw inputs (key presses, stick angles) to the server each tick, and the server runs the full simulation. The server owns the outcome; clients display what the server sends back.

**Input Validation** — Server-side checking that a received input is physically possible — speed below a cap, action only available in the current state, rate within allowed limits — before applying it to the simulation. A fundamental anti-cheat layer.

**Interest Management** — Deciding which entities each client actually needs to know about. Clients in a 100-player battle royale do not need updates for players on the far side of the map; culling those updates saves significant bandwidth. Also called Area of Interest (AoI) or relevancy filtering.

**Interpolation** — Computing a smooth in-between value from two known data points. In networking, this means rendering an entity between two received snapshot positions. See *Entity Interpolation*.

**Interpolation Buffer** — A small FIFO queue of received snapshots that the client keeps, intentionally rendering slightly behind the latest snapshot so it always has two frames to interpolate between. The depth of this buffer is a tradeoff: deeper buffers are smoother but increase display lag.

**Interpolation Delay** — The additional display latency introduced by the interpolation buffer. A typical value is one to three snapshot intervals (e.g., 50–100 ms at 20 Hz snapshots). Remote entities are effectively shown in the past by this amount.

---

## J

**Jitter** — Variation in the time between packet arrivals. A steady 80 ms latency is more manageable than latency that fluctuates between 30 ms and 200 ms unpredictably. Jitter is the enemy of the interpolation buffer, which must be deep enough to absorb it.

---

## L

**Lag** — Colloquial term for high or variable latency causing noticeable delays between a player's action and its visible effect. Often used loosely to include jitter and packet loss effects.

**Lag Compensation** — A server technique that rewinds the historical world state to the timestamp at which a client fired or acted, then performs collision/hit detection in that rewound state. This allows a player to aim at what they see on their screen rather than where the target actually is on the server.

**Latency** — The time it takes for a signal to travel from one point to another, typically measured one-way or as a round trip (RTT). Distinct from bandwidth. Latency has a hard physical floor set by the speed of light across the physical distance.

**Latency-Based Pooling** — Matchmaking logic that prefers to group players whose latency to the same server region is similar, so no player has a severe disadvantage relative to others.

**Listen Server** — A server that also runs one player's client simultaneously. Simpler to deploy than a dedicated server but introduces *host advantage* and typically dies when the host disconnects.

**Lockstep** — See *Deterministic Lockstep*.

---

## M

**Matchmaking** — The system that groups players into game sessions based on criteria such as skill rating, latency, party membership, and queue time. Good matchmaking balances fairness (similar skill) against speed (short waits) and latency (nearby servers).

**Misprediction** — When a client's locally predicted state diverges from the server's authoritative result — usually because another player's action affected the outcome. The client must correct itself, ideally without the player noticing.

**MTU (Maximum Transmission Unit)** — The largest packet a given network link will forward without fragmenting it. Ethernet's MTU is 1500 bytes. Game UDP packets are typically kept well under this (around 1200 bytes after IP/UDP headers) to avoid fragmentation, which can cause packet loss.

---

## N

**NAT (Network Address Translation)** — A mechanism that allows many devices behind a router to share one public IP address. It complicates peer-to-peer networking because neither peer has a publicly reachable address, requiring NAT traversal techniques.

**NAT Traversal** — Techniques (STUN, hole-punching) that allow two peers behind NATs to establish a direct connection by exploiting how NATs track outgoing connections. When traversal fails, traffic must be relayed through a server (TURN / relay server).

**Network Topology** — The shape of the communication graph between machines in a session. Common topologies: star (client-server), full mesh (peer-to-peer), and partial mesh.

---

## O

**Ordering** — The property that packets arrive in the same sequence they were sent. TCP guarantees ordering; UDP does not. Ordered delivery is expensive when combined with reliability because a single lost packet blocks everything behind it.

**Overshoot** — When extrapolation projects a remote entity past where it actually ends up, requiring the client to snap or blend back. A visible artifact of aggressive dead reckoning.

---

## P

**Packet** — A discrete chunk of data sent over a network, containing a header (addressing and metadata) and a payload (the actual content). Networks route, drop, and reorder packets independently.

**Packet Fragmentation** — What happens when a packet exceeds the MTU and must be split into smaller pieces by the network. If any fragment is lost, the whole packet is lost. Games avoid fragmentation by keeping packets small.

**Packet Loss** — The failure of one or more packets to reach their destination. Networks drop packets when routers are overloaded, links are poor, or wireless interference occurs. Games must design for nonzero packet loss even on good connections.

**Peer-to-Peer (P2P)** — A network model where players connect directly to each other rather than through a central server. Avoids dedicated-server cost but introduces *host advantage*, makes *NAT traversal* necessary, and complicates anti-cheat because no single machine has authority.

**Pending-Input Buffer** — The client-side queue of inputs that have been sent to the server but not yet acknowledged. On receiving an authoritative state update, the client replays these pending inputs on top of the server state to arrive at the present predicted state.

**Ping** — Colloquial term for round-trip time (RTT). Technically, "ping" is the ICMP echo utility, but in games it universally means the latency displayed in the HUD.

**Port** — A 16-bit number within a host that identifies a specific socket endpoint. IP routes packets to a machine; the port routes them to the correct process or service on that machine.

**Prediction Error** — The difference between the client's predicted position and the server's authoritative position. Small errors are smoothed; large errors (mispredictions) may require a visible correction.

**Prediction-Error Smoothing** — Rather than instantly snapping to the corrected position, the client applies a gradual blend or ease-in-out function over several frames to make corrections imperceptible to the player.

**Priority (update priority)** — A score assigned to each entity or state update indicating how urgently the client needs it. High-priority updates (nearby enemies, locally relevant events) are sent before low-priority ones (distant environment details) when bandwidth is constrained.

---

## Q

**Quantization** — Reducing the precision of a continuous value to a fixed number of discrete levels before transmitting it. A position that needs only centimeter precision can be quantized to an integer in centimeters rather than sent as a 32-bit float, saving bytes.

---

## R

**Relay Server** — A server that forwards traffic between two peers that cannot connect directly (e.g., because NAT traversal failed). Adds latency and server cost but guarantees connectivity. TURN is the standard relay protocol.

**Reliability Spectrum** — The range of delivery guarantees between raw unreliable UDP datagrams and fully reliable TCP streams. Many game networking libraries occupy the middle ground: reliable delivery for important messages, unreliable for position updates.

**Reliable Delivery** — Guaranteeing that a packet reaches its destination, retransmitting it if necessary. TCP provides this natively; UDP-based systems implement it selectively for messages that must arrive (e.g., spawn events, score changes).

**Render Time vs Simulation Time** — In a prediction-and-interpolation system, the client renders the local player at the current simulation time (predicted present) while rendering remote entities at a slightly earlier time (interpolation delay in the past). These two timelines coexist in every frame.

**Replication** — The process of distributing a server's authoritative game state to connected clients. A replication system tracks what each client knows, sends diffs, and handles priority — it is the backbone of client-server multiplayer.

**Re-simulation (replay)** — After receiving an authoritative server update, the client re-runs its own simulation from that point forward, applying its buffered pending inputs, to produce a corrected present-time predicted state. The core of server reconciliation.

**Rollback** — A networking technique where a peer detects that it received late inputs from a remote player, rewinds its simulation to the last point at which all inputs were known, applies the newly arrived inputs, and fast-forwards back to the present. Enables low-latency local play at the cost of hidden simulation work per frame.

**Rollback Netcode** — The full rollback approach popularized by GGPO, primarily used in fighting games and increasingly in other genres. Each frame: save state, simulate, potentially receive late inputs, roll back and re-simulate. Gives each player the feeling of zero input delay locally, at the cost of opponents' characters occasionally snapping.

**Round-Trip Time (RTT)** — The total time for a message to travel from sender to receiver and for an acknowledgement to return. A player with 60 ms RTT waits 60 ms before the server confirms any input. In the naive model, this is the minimum observable input lag.

**Rubber-Banding** — A visible artifact where a player's character snaps backward or lurches because a large authoritative correction teleported them to the server's position. Caused by aggressive prediction without adequate smoothing.

---

## S

**Send Rate** — How often the server (or client) actually transmits packets, which can be lower than the tick rate. A server simulating at 64 Hz might only send snapshots to clients at 20 Hz to reduce bandwidth.

**Serialization** — Converting in-memory game state (structs, objects) into a stream of bytes for transmission, and deserializing bytes back into state on the receiving end. Good serialization is compact, fast, and versioning-aware.

**Server Authority** — The design principle that the server's simulation result is final. Clients propose actions via inputs; the server applies them and broadcasts results. No client claim about its own health, position, or ammunition is accepted without server confirmation.

**Server Reconciliation** — The client-side process of reconciling its prediction with the server's authoritative state: discard the old prediction, re-simulate from the server's result using buffered pending inputs, and correct the displayed state.

**Server-Side Rewind** — The server maintaining a rolling history of world state (typically a few hundred milliseconds) so it can reconstruct where entities were at a past timestamp for lag compensation purposes.

**Shared Illusion** — The conceptual goal of multiplayer networking: despite each player's machine having an independent, delayed, and imperfect view of the world, the game must feel as if all players inhabit one shared reality.

**Skill Rating** — A numerical estimate of a player's competitive ability, used by matchmaking to create balanced matches. Common systems include Elo, Glicko-2, TrueSkill, and game-specific proprietary variants.

**Snapshot** — A complete or partial capture of the game state at a specific tick, transmitted from the server to clients. Clients receive snapshots and interpolate between them to render smooth motion.

**Snapshot Synchronization** — A networking strategy where the server sends full or delta snapshots of game state to clients each tick, and clients render from those snapshots. The server is authoritative; clients are displays.

**Socket** — A software endpoint through which a program sends and receives network data. A socket is bound to a port on a local network interface. UDP sockets are connectionless; TCP sockets maintain a stateful connection.

**Speed-of-Light Floor** — The physical minimum latency imposed by the time electromagnetic signals take to traverse a given distance. Fiber optic signals travel roughly 200,000 km/s (two-thirds the speed of light); routing overhead adds more. No software optimization can beat physics.

**Star Topology** — A network graph where every client connects only to a central server. All traffic flows through the hub. Scales simply but the server is a single point of failure and cost.

**State Synchronization** — Broadly, any scheme for keeping distributed copies of game state consistent. Specifically, a server-driven model where the server periodically sends the canonical state (or diffs) and clients update their local copy accordingly.

**Statistical Detection** — Anti-cheat that identifies suspicious behavior through aggregate data analysis — impossibly consistent aim accuracy, superhuman reaction times, movement at impossible speeds — without needing to inspect the client binary.

---

## T

**TCP (Transmission Control Protocol)** — A transport protocol that guarantees reliable, ordered delivery via acknowledgements and retransmission. The guarantee comes at the cost of head-of-line blocking and higher latency under loss, making it unsuitable for real-time position updates in most action games.

**Tick** — One iteration of the authoritative game simulation. The server advances the world by one fixed timestep (the tick interval) per tick, processing all inputs received since the last tick and producing new state.

**Tick Rate** — The number of simulation ticks per second the server (or a peer in lockstep) processes. Common values: 20, 30, 64, 128 Hz. Higher tick rates reduce the maximum input latency and improve responsiveness but increase CPU and bandwidth costs.

**Trust Boundary** — The conceptual line between code and data the server trusts and code and data it does not. Everything the client sends is on the untrusted side; the server must validate it before acting on it.

---

## U

**UDP (User Datagram Protocol)** — A minimal transport protocol that sends packets with no delivery guarantees, no ordering, and no retransmission. Faster and simpler than TCP for real-time data where losing an old update is preferable to waiting for retransmission.

**Unreliable Delivery** — Sending a packet with no guarantee it arrives, and no retransmission if it doesn't. Appropriate for data that becomes stale quickly, such as position updates: if a packet is lost, the next snapshot will arrive soon anyway.

---

## W

**World History (server history buffer)** — A circular buffer on the server storing snapshots of entity positions and states over the last N milliseconds, used by lag compensation to rewind the world to a specific past timestamp.

---

## Z

**Zero-Input Lag (perceived)** — The goal of client-side prediction: the player sees their character respond to input immediately, as if there were no network at all. The server's authoritative result arrives later and reconciles silently.
