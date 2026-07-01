# L03 — Topologies: Client-Server, Peer-to-Peer, and the Host

> **Where does the game actually live?**: Every multiplayer session needs a place that coordinates reality — this lesson maps every realistic choice and teaches you to pick the right one.

**Tier:** Novice  ·  **Lesson handle:** Draw client-server, listen-server, and full-mesh P2P side by side, then for a 4-player co-op game and a 64-player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.

---

## Intuition

Imagine you and three friends want to play a board game remotely. You have several ways to organize it.

**Option A — hire a referee.** You mail your moves to a neutral third party who owns the official board. They validate each move, update the board, and mail the new state back to everyone. Nobody can cheat because nobody except the referee touches the authoritative board. The referee costs money to hire, but everyone gets equal, fair service.

**Option B — one friend runs the board.** Your friend Dave agrees to host. He sits at his kitchen table with the real board, everyone calls Dave, Dave processes your move and reads back the current state. Dave has an obvious advantage: his moves are instant because he never has to call himself. If Dave's internet goes down, the game ends. If Dave is a sore loser, he might "accidentally" drop your call.

**Option C — everyone owns a copy.** Each player keeps their own board and you all call each other directly to announce moves. No single point of failure, no cost — but now every player must call every other player, and if Alice and Bob announce conflicting moves at the same moment, who wins?

These three scenarios map almost perfectly onto dedicated server, listen-server, and peer-to-peer mesh. Every multiplayer game you have ever played lives in one of these three worlds (or a hybrid). The choice shapes everything: your cost, your latency, your fairness, your security, and how many players you can realistically support.

---

## What's Actually Happening

### The Fundamental Problem: Shared State Needs an Owner

At the heart of all multiplayer networking is a deceptively simple question: *when two players disagree about the state of the world, who is right?*

In L02 you learned that packets travel through a network and arrive out of order, late, or not at all. Two players pressing their fire buttons at the exact same millisecond may have those packets arrive in different orders at different destinations. Without an owner of the truth, the game world fractures into inconsistent copies.

A topology is the answer to "who owns the truth and how do messages flow between participants?" Each topology answers it differently, with different consequences.

---

### Topology 1: Dedicated Server (Star Topology)

```
        [Player A]
            |
            |
[Player B]--[SERVER]--[Player C]
            |
            |
        [Player D]
```

A dedicated server is a process running on a machine that no player sits at. It exists purely to run the game simulation. Every client sends their input to the server, the server processes it, and the server sends the resulting game state (or state deltas) back to every client.

**The flow in concrete terms:**

1. Player A presses the spacebar to jump.
2. A packet leaves Player A's machine: `{ input: JUMP, tick: 1042, sequence: 7 }`.
3. The packet travels across the internet and arrives at the server.
4. The server applies the jump to its authoritative simulation.
5. The server sends the updated state to all connected clients: `{ player_a_y: 3.5, tick: 1043 }`.
6. Every client renders the new position.

**The topology is a star.** Every edge in the graph connects a client to the server. No client ever sends a packet directly to another client. This is the defining architectural property.

**Bandwidth scaling: linear in player count.**

If the server sends 10 KB/s of state updates to each client, and you have N clients, the server needs 10 × N KB/s of outbound bandwidth. Each client always needs the same 10 KB/s inbound regardless of how many other players exist (assuming the server is smart about only sending what each client needs). This is excellent scaling behavior: adding a 64th player costs you one more 10 KB/s stream from the server, not connections to 63 other players.

**Latency: one hop, but everyone pays it.**

Your input must travel to the server and the resulting state must travel back. This round trip is your effective input lag. A player in New York connecting to a server in Frankfurt pays roughly 80–120 ms of raw round-trip time before any processing. Techniques from L05 onward (client-side prediction, lag compensation) exist specifically to hide this cost.

Crucially, *everyone pays the same cost relative to the server's location*. There is no host-advantage.

**Trust: high.** The server validates every action. A client cannot tell the server "I teleported to the enemy base" and have it stick, because the server runs its own physics and checks whether the move was legal.

**Cost: ongoing.** Somebody has to pay for that machine (or cloud instances). For commercial games this cost is borne by the developer and priced into the game or subscription. For indie games, this is often the biggest ongoing operational expense.

**Who uses this?** Valorant, Counter-Strike 2, League of Legends, Fortnite, Apex Legends — essentially every competitive game where cheating would destroy the experience.

---

### Topology 2: Listen Server (Also Star, But a Player Is the Hub)

```
        [Player A]
            |
            |
[Player B]--[Player C / HOST]
            |
            |
        [Player D]
```

A listen server runs the server simulation *inside the same process as one of the players*. Player C is both playing the game and running the authoritative simulation. Everyone else connects to Player C.

The topology diagram looks identical to the dedicated server. It is still a star. The difference is entirely about *who* sits at the center.

**The host advantage problem.**

Player C's input never travels over a network. It goes from their keyboard to the simulation running in the same process, processed in microseconds. Every other player's input must traverse the internet to reach Player C's machine before it can be simulated.

In practical terms: in a fighting game, if you and the host both press attack at the same frame, your input arrives at the host's simulation 60–80 ms late. The host's input was already processed. You lose the trade that you should have tied. This is not cheating — it is an architectural inevitability.

**The host migration problem.**

If Player C closes their laptop, the server dies. Every other player is disconnected. Games that use listen servers either accept this (the session just ends) or implement host migration — the ability to elect a new host and transfer state to them. Host migration is technically complex and rarely seamless; players typically experience a multi-second freeze and sometimes get dropped entirely.

**The trust problem.**

Player C runs the authoritative simulation *on hardware they control*. With enough effort (memory editing, modified game client), Player C can manipulate the simulation. This is why listen servers are considered unacceptable for competitive play but perfectly fine for cooperative games where all players are friends.

**The cost advantage.**

The host pays with their own CPU and bandwidth, not yours. For small co-op games where players trust each other, this is free hosting. Minecraft's "open to LAN" feature, early Call of Duty multiplayer, and Terraria's server are all listen-server models. The developer pays nothing for hosting.

**Who uses this?** Minecraft (LAN/player-hosted), many co-op games targeting friend groups, early-generation console shooters (Halo 2 matchmaking used listen servers), and any game where the developer wants zero server costs and the players trust each other.

---

### Topology 3: Peer-to-Peer Mesh (Full Mesh)

```
[Player A]---[Player B]
    |    \  /    |
    |     \/     |
    |     /\     |
    |   /    \   |
[Player D]---[Player C]
```

In a full mesh, every participant maintains a direct connection to every other participant. If there are N players, there are N × (N − 1) / 2 total connections.

For 4 players: 6 connections.
For 8 players: 28 connections.
For 16 players: 120 connections.
For 64 players: 2,016 connections.

**Bandwidth scaling: quadratic in player count.**

Each player must send their state to every other player. If each player-to-player stream costs B bytes per second, each player's total outbound bandwidth is B × (N − 1). The total network traffic across all edges is B × N × (N − 1). This grows with the square of player count. It is catastrophically bad at scale.

At 4 players with 10 KB/s per stream, each player sends 30 KB/s out. Manageable for a residential connection.

At 16 players, each player sends 150 KB/s out. Getting uncomfortable.

At 64 players, each player sends 630 KB/s out, and the total traffic across all edges approaches 40 MB/s network-wide. This is why you have never seen a 64-player full-mesh game. It is not physically practical on typical consumer hardware and internet connections.

**Latency: direct, but unequal.**

If you and your friend are both in the same city, your messages travel directly between you with minimal latency. You do not pass through a distant server. For small friend groups in the same region, P2P latency can be excellent.

But if one player is in Tokyo and another is in São Paulo, every message between them travels the full geographic distance. There is no server in a neutral location to equalize things.

**Authority without a server: the hard problem.**

Without a designated authority, P2P games face the distributed consensus problem. Two players pressing fire at the same tick — whose shot lands? Common solutions:

- **Lockstep / deterministic simulation**: Every player runs an identical simulation locally. Players exchange only *inputs*, not state. The simulation is deterministic, so everyone arrives at the same result from the same inputs. If every player's input for tick N is received before simulating tick N, everyone stays synchronized. This works beautifully for real-time strategy games (StarCraft, Age of Empires). It breaks down badly when one player's connection is slow, because everyone must wait.

- **One peer acts as authority**: Effectively a listen server. Not true full-mesh.

- **Rollback netcode**: Each player simulates forward using predicted inputs from others. When the real input arrives, the simulation rolls back to that point and re-simulates forward. This is the modern standard for fighting games (Guilty Gear Strive, Street Fighter 6). It requires a deterministic simulation and works best with small player counts and low-frequency state (two players with limited interaction).

**Trust: low.**

There is no central authority to validate anything. In a P2P game, any participant could send fabricated state to others. Anti-cheat in P2P games is an arms race that developers generally lose, which is why competitive games do not use it.

**Cost: zero infrastructure.**

Players host themselves. The developer pays nothing for session hosting. This is the defining financial appeal.

**NAT traversal: the hidden complexity.**

Home routers use Network Address Translation (NAT). Your computer has a private IP address (like 192.168.1.5) that is invisible to the internet. Your router has one public IP that it shares across all devices in your home. When a packet arrives at your router addressed to its public IP, the router needs to know which device to forward it to.

For outbound connections this works automatically — your router tracks which device opened the connection. For *inbound* connections from a stranger (as in P2P), the router has no record and drops the packet.

This means two players behind NAT routers often cannot connect to each other directly without help. The solutions:

- **STUN (Session Traversal Utilities for NAT)**: A technique where both clients first contact a known public STUN server, which tells each client its public-facing IP and port. Both clients then attempt to send packets to each other simultaneously ("hole punching"). This exploits the fact that most routers will allow inbound packets from an IP that the client has recently sent packets to. NAT hole punching works for many NAT types but fails on symmetric NAT, which is common in corporate and cellular networks.

- **TURN (Traversal Using Relays around NAT)**: When hole punching fails, a TURN relay server acts as a middleman. Both clients connect to the relay, and all traffic flows through it. This always works but introduces a server hop (adding latency) and costs bandwidth (the relay must forward everything). It is the fallback of last resort.

- **STUN + TURN together = ICE (Interactive Connectivity Establishment)**: The standard protocol that tries direct connection first, then hole punching, then relay. WebRTC uses ICE. Many game engines' P2P solutions use ICE under the hood.

The key insight: "P2P" does not mean "zero infrastructure." You still need STUN/TURN servers. You just need much less than a full game server — STUN/TURN relay traffic is much cheaper than running a game simulation.

---

### The Partial Mesh and Relay Variants

Real games often use hybrid approaches:

**Relay server without simulation**: The server routes packets between clients but does not run the game logic. Clients still do P2P-style lockstep or rollback but use the relay for connectivity. This solves NAT traversal without dedicating a full simulation server. Nintendo Switch Online uses this approach for many games.

**Zone-based or region-based dedicated servers**: Large open-world games split the world into zones. Each zone runs on its own server process. Players in the same zone communicate via that zone's server. Players in adjacent zones may communicate via separate server processes that talk to each other.

**Client-side authority for non-critical state**: A hybrid where the dedicated server is authoritative for combat and scoring, but clients are authoritative for cosmetic effects, voice chat routing, and other low-stakes state. This reduces server load.

---

### Bandwidth Scaling: The Numbers Side by Side

Let us put concrete numbers on a hypothetical where each player generates 5 KB/s of meaningful game state.

| Topology | Players | Server outbound | Per-client outbound | Total network traffic |
|---|---|---|---|---|
| Dedicated server | 4 | 20 KB/s | ~5 KB/s in | ~40 KB/s |
| Dedicated server | 64 | 320 KB/s | ~5 KB/s in | ~640 KB/s |
| Listen server | 4 | 15 KB/s (host) | ~5 KB/s | ~40 KB/s |
| Full mesh P2P | 4 | — | 15 KB/s | ~60 KB/s |
| Full mesh P2P | 16 | — | 75 KB/s | ~600 KB/s |
| Full mesh P2P | 64 | — | 315 KB/s | ~10 MB/s |

The quadratic blowup in P2P is plain. Dedicated servers scale to player counts that would make P2P physically impossible.

---

### Host Latency Advantage: Quantified

In a listen-server game, the host processes input at local speed. Other players pay their round-trip time to the host and back. A few concrete examples:

- Host in Dallas, Player B in Los Angeles: ~30 ms RTT. In a 60 Hz game (16.7 ms per tick), Player B's inputs are processed roughly 2 ticks later than the host's.
- Host in Dallas, Player C in London: ~120 ms RTT. Player C's inputs are processed roughly 7 ticks later.

In a fast-action game like a shooter, 7 ticks of latency is the difference between a headshot and a miss. In a slow co-op dungeon crawler, it is imperceptible.

This is why the listen-server model is acceptable for co-op games and unacceptable for competitive ones.

---

### Cost and Trust: A Decision Framework

| Factor | Dedicated Server | Listen Server | P2P Mesh |
|---|---|---|---|
| Infrastructure cost | High (ongoing) | Zero | Near-zero (STUN/TURN) |
| Trust / anti-cheat | High | Medium | Low |
| Host advantage | None | Severe | N/A (no host) |
| Bandwidth scaling | Linear (good) | Linear (good) | Quadratic (bad) |
| Max practical players | Thousands | ~16 | ~8 |
| Session persistence | Always on | Dies with host | Dies if all leave |
| NAT traversal needed | No (server has public IP) | Yes (clients connect in) | Yes, critically |
| Typical use case | Competitive, large-scale | Cooperative, friend groups | Fighting games, RTS |

---

## The Workflow (copy this)

When you are designing the networking architecture for a new multiplayer game, walk through these steps before writing any code:

1. **Define your player count range.** What is the minimum, typical, and maximum number of players in a single session? Be specific: "2–8 players in co-op" or "up to 100 players on a server".

2. **Assess trust requirements.** Is this a competitive game where cheating ruins the experience? Or a cooperative game among friends where trust is assumed? Competitive → dedicated server or at minimum server-authoritative architecture. Cooperative friend group → listen server is viable.

3. **Estimate your bandwidth budget.** Rough-calculate the per-player state footprint at your target tick rate. Multiply across player count for each topology. Compare against realistic consumer upload speeds (typically 5–50 Mbps for a home connection). Reject any topology where the numbers exceed plausible budgets.

4. **Assess your cost tolerance.** Do you have a budget for ongoing server costs? Are you indie with zero budget? Is this a commercial game with subscription revenue? Map your budget to the topology options.

5. **Consider the player experience of failure.** What happens when a player disconnects? For a listen server, does the session die? Is that acceptable for your game genre? For a dedicated server, does the server crash affect all sessions or just one?

6. **Check NAT traversal requirements.** For P2P or listen servers, players must be able to connect. Will your platform handle this (console platforms often abstract it via their own relay infrastructure)? Do you need to implement STUN/TURN/ICE? What is your fallback when hole punching fails?

7. **Prototype the connection model before building game logic.** Get two clients connected and exchanging heartbeat packets before you write a single line of gameplay code. Networking surprises discovered late are expensive.

8. **Document your topology choice and the reasoning.** Six months later you or a teammate will ask "why did we choose this?" Write it down now.

---

## Produce the Artifact

The lesson handle asks you to: *draw client-server, listen-server, and full-mesh P2P side by side, then for a 4-player co-op game and a 64-player shooter recommend a topology and defend the bandwidth, cost, and trust tradeoffs.*

Work through this on paper or in a text document. Do not skip to the answers — drawing forces you to internalize the structure.

**Step 1: Draw the three topologies.**

Draw three boxes side by side. In each box, draw circles for 4 players (label them A, B, C, D).

- **Client-server**: Draw a fifth circle in the center labeled SERVER. Draw lines from each player circle to SERVER only. No player-to-player lines.
- **Listen server**: Draw the same structure, but label one player circle "C (host+server)" instead of using a separate SERVER circle.
- **Full mesh P2P**: Draw lines between every pair of player circles. Count them: for 4 players that is 6 lines (AB, AC, AD, BC, BD, CD).

**Step 2: Annotate each diagram.**

For each topology, annotate:
- Who holds authoritative state?
- How many connections does each node maintain?
- What happens if the hub/host disconnects?

**Step 3: The 4-player co-op game recommendation.**

Write out your recommendation. It should look something like:

> For a 4-player co-op dungeon crawler, I recommend a **listen server** (or optionally a lightweight dedicated server if budget allows).
>
> **Bandwidth**: At 4 players, the listen-server topology costs the host roughly N−1 = 3 outbound streams. At a modest 10 KB/s per player of game state, the host needs ~30 KB/s upload — well within any residential connection. P2P mesh would require 15 KB/s per player (3 streams × 5 KB/s each), which is similar in cost but adds the NAT traversal complexity for all four participants. A dedicated server is overkill and adds ongoing cost.
>
> **Cost**: A listen server costs nothing to operate. The developer pays no hosting bill. For an indie co-op game targeting friend groups, this is the pragmatic choice.
>
> **Trust**: In a cooperative game where players are friends, host authority is acceptable. The host-advantage problem exists (the host has zero local latency) but is not competitively exploited in a cooperative context. There is no adversarial incentive to cheat.
>
> **Failure mode**: If the host disconnects, the session ends. This is acceptable for a small-group co-op game. Host migration could be added later if player feedback demands it.

**Step 4: The 64-player shooter recommendation.**

> For a 64-player competitive shooter, I recommend **dedicated servers**.
>
> **Bandwidth**: At 64 players, a full-mesh P2P topology would require each player to maintain 63 outbound connections. Even at 5 KB/s per stream, that is 315 KB/s outbound per player — exceeding many residential upload limits and certainly unacceptable for mobile or older connections. The total network traffic across all edges exceeds 10 MB/s. A dedicated server requires only linear bandwidth: 64 × (inbound stream) on the server side, and one inbound stream per client. A server with 100 Mbps handles this trivially.
>
> **Cost**: Dedicated servers cost money. For a 64-player game, you are looking at a server that can handle the CPU load of 64 client connections plus game simulation. This is a real operating expense, but it is the cost of running a competitive game at this scale. It is typically priced into the game or funded by a battle pass.
>
> **Trust**: This is the decisive factor. In a competitive shooter, any player who can manipulate the authoritative simulation has an unbounded advantage. A dedicated server that the developer controls and that no player can touch is the only acceptable architecture. Wall hacks, aimbots, and similar cheats must be detected by server-side validation or anti-cheat processes the player cannot tamper with.
>
> **Host advantage**: With a dedicated server, every player's input travels the same number of network hops (one, to the server). Players closer to the server geographically have lower latency, which is addressed by having servers in multiple regions, not by topology choice.
>
> **Failure mode**: If one server instance crashes, 64 players lose their session. This is acceptable — the developer restarts the server or provisions new instances. Other sessions on other server instances are unaffected.

**Self-check questions:**

- Can you explain why P2P scales quadratically without looking at your notes?
- Can you name two situations where a listen server is the better choice than a dedicated server?
- Can you explain what NAT traversal is and why it matters for P2P but not for dedicated servers?
- Can you name one game (real or hypothetical) that fits each topology?

If you can answer all four clearly from memory, you have owned Rung 3.

---

## Pitfalls

1. **Assuming "P2P" means "no servers needed."**
You always need infrastructure for NAT traversal (STUN/TURN). Pure P2P with no servers at all only works if all players are on the same LAN. The moment players are behind home routers on the internet, you need at least a STUN server. TURN relay costs scale with traffic. "P2P" means "no game simulation server," not "zero servers."
*Fix:* Budget for STUN/TURN relay infrastructure in any P2P design. Evaluate whether TURN relay costs at your peak concurrent user count actually come out cheaper than dedicated server costs.

2. **Choosing topology based on vibes, not bandwidth math.**
"We'll just do P2P because it's cheaper" — without running the numbers. Teams discover mid-development that their P2P design is asking players to upload 500 KB/s, which is unrealistic.
*Fix:* Before committing to a topology, estimate your per-player state footprint at your target tick rate, multiply by player count, and check against realistic consumer connection limits. Do this math on day one, not month six.

3. **Underestimating the host-advantage problem in listen servers.**
"We're making a chill co-op game so it doesn't matter." It does not matter until one player is across the ocean from the host and suddenly everything feels laggy and unresponsive for them.
*Fix:* Be explicit about whether your game is co-op-only (host advantage is acceptable) or has any competitive elements (host advantage is unacceptable). If competitive, go dedicated server.

4. **Forgetting about session persistence.**
A listen server dies when the host leaves. Teams build elaborate session systems and realize at launch that when the host quits, the session cannot be saved or continued.
*Fix:* Decide explicitly whether session death on host disconnect is acceptable. If not, design host migration or use dedicated servers.

5. **Conflating "dedicated server" with "authoritative server."**
A dedicated server is a hosting topology. An authoritative server is a trust model. You can have a dedicated server that does no validation (just relays packets) or a listen server that is fully authoritative. They are related but distinct concepts.
*Fix:* When discussing your architecture, name both the topology (dedicated/listen/P2P) and the authority model (who validates what) separately.

6. **Ignoring platform-specific NAT behavior.**
Corporate networks, mobile carrier NAT (CGNAT), and some residential ISPs use symmetric NAT, which breaks UDP hole punching entirely. TURN relays always work, but they add latency and cost.
*Fix:* Always implement TURN as a fallback in any P2P or listen-server design, not just as an afterthought. Assume some percentage of your players will be behind symmetric NAT.

7. **Choosing dedicated servers without planning regional coverage.**
A dedicated server solves topology problems but creates a new one: if your server is in Virginia and your players are in Tokyo, they all pay 150+ ms round-trip time. A topology choice is not the end of the latency problem.
*Fix:* Dedicated servers require a regional deployment strategy. Plan for at least 3–4 regions at launch (North America, Europe, Asia-Pacific minimum) for any game with a global audience.

---

## Terms Used

- **Dedicated server**: A server process running on hardware that no player controls, hosting the authoritative game simulation. Players connect as clients only.
- **Listen server**: A server process running inside one player's game client. That player is simultaneously the host (running the simulation) and a participant.
- **Client-server**: A topology where all participants connect to a central server. No direct client-to-client connections.
- **Peer-to-peer (P2P)**: A topology where participants connect directly to each other, without a central server for game logic.
- **Full mesh**: A P2P topology where every participant is connected to every other participant. Connections scale as N × (N − 1) / 2.
- **Star topology**: A network shape where all nodes connect to one central hub and to no other nodes directly. Both dedicated-server and listen-server models use star topology.
- **Host advantage**: The latency benefit enjoyed by the player running a listen server, whose inputs are processed with zero network delay compared to all other players.
- **Host migration**: The process of electing a new host when the current host disconnects from a listen-server session, attempting to preserve session state.
- **NAT (Network Address Translation)**: A technique used by routers to allow many devices to share one public IP address. It creates barriers to inbound connections that P2P networking must overcome.
- **STUN (Session Traversal Utilities for NAT)**: A protocol that lets a client discover its public-facing IP address and port, enabling hole punching between peers.
- **TURN (Traversal Using Relays around NAT)**: A protocol that uses a relay server as a middleman when direct P2P connection is impossible. Always works but adds a server hop.
- **ICE (Interactive Connectivity Establishment)**: A framework that combines STUN, TURN, and direct connection attempts into a single negotiation process, used by WebRTC and many game engines.
- **Hole punching**: A NAT traversal technique where two clients simultaneously send packets to each other through their respective NAT routers, causing each router to open a temporary inbound rule.
- **Bandwidth scaling**: How total network traffic grows as player count increases. Linear scaling (dedicated server) is far more sustainable than quadratic scaling (full mesh P2P).
- **Lockstep**: A synchronization model where all players' inputs for a tick must be received before the tick is simulated. Everyone runs the same deterministic simulation. Common in RTS games.
- **Rollback netcode**: A synchronization model where each client simulates forward using predicted inputs, then rolls back and re-simulates when real inputs arrive. Common in fighting games.
- **Relay server**: A server that forwards packets between clients without running the game simulation. Cheaper than a full game server, solves NAT traversal, adds one network hop.
- **CGNAT (Carrier-Grade NAT)**: NAT applied by ISPs and mobile carriers across many subscribers sharing one public IP. Particularly hostile to UDP hole punching.
- **Session persistence**: Whether a game session can survive a host or server failure without all players being disconnected.

---

## Going Deeper

**Before moving to Rung 4, practice these:**

- Set up a minimal two-process experiment on your local machine: one process acts as a "server" (listen on a port, receive messages, print them, echo back), one acts as a "client." Measure the round-trip time. This is the mechanical foundation of everything above.

- Look at the networking documentation for one game engine you use or are curious about (Unity's Netcode for GameObjects, Godot's MultiplayerAPI, Unreal's replication system). Find where they document their topology assumptions. Do they support dedicated servers? Listen servers? P2P? What does the engine push you toward by default?

- Read about lockstep networking in the context of real-time strategy games. GGPO (Good Game Peace Out) is the canonical open-source rollback implementation for fighting games — reading its design document is time well spent even if you never write a fighting game.

- Think through what happens to your bandwidth estimates if your game has a 64-player battle royale that narrows to 10 players, then 5, then 2 as players are eliminated. The bandwidth requirements change mid-session. How does each topology handle this?

**Bridging to Rung 4 — The Authoritative Server:**

You now understand *where* the game lives and how messages flow between participants. The next rung asks a sharper question: *what does the server actually do with those messages?*

Just accepting whatever clients send and broadcasting it is not enough. A client could claim it teleported, that it has infinite health, that it shot you before you had a chance to duck. The authoritative server does not just receive inputs — it validates them, runs a trusted simulation, and decides what is true regardless of what any client claims happened.

In L04 you will learn how the server maintains its simulation, what it means to "validate" an action, how lag compensation lets the server make fair decisions about events that happened in each client's subjective past, and why the client's view of the world is always an approximation of the server's truth. Everything from this lesson — especially the trust model — becomes the foundation for understanding why authority matters and how to implement it correctly.
