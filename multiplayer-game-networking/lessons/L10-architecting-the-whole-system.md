# L10 — Matchmaking, Anti-Cheat, and Choosing the Right Model

> **The architect's burden**: every networking decision you make is a bet — on your players' latency, on your budget, on your genre's tolerance for imperfection — and this lesson teaches you to place those bets consciously.

**Tier:** Master  ·  **Lesson handle:** Given a game concept, produce a one-page architecture decision: topology, authority model, what to sync, prediction/interpolation choices, lockstep-vs-rollback call, a matchmaking sketch, and a defense-in-depth anti-cheat plan — each justified against the genre's latency budget, player count, and cost.

---

## Intuition

Imagine you are the city planner for a brand-new metropolis. You have been handed a blank map, a finite budget, and a list of requirements: a hundred thousand people need to commute to work in under thirty minutes, nobody can cheat the toll system, and the roads must not collapse under rush-hour load. You could copy another city's layout, but if their city was designed around light rail and yours needs highways, you will build something expensive and broken.

Multiplayer game architecture is exactly that planning problem. Every choice — where authority lives, how state travels across the wire, how players find each other, how you stop cheaters — interacts with every other choice. A first-person shooter and a turn-based card game share almost no architecture, even though both send bytes across a network. The master-level skill is not memorizing one correct blueprint. It is knowing which blueprint fits which city, and being able to defend that choice in writing before you lay a single road.

This final lesson is about developing that judgment. We will walk through each dimension of the architecture decision, show you how the dimensions interact, and then hand you a repeatable procedure for producing your own one-page architecture brief on demand.

---

## What's Actually Happening

### The Architecture Dimensions

There are six interrelated dimensions every multiplayer system lives in. Change one and at least two others shift. Understand all six and you can navigate any genre.

**1. Topology — where computation lives**

Your three practical options are peer-to-peer (P2P), authoritative dedicated server, and a hybrid that offloads some simulation to a relay or listen-server while a dedicated service handles trust-critical logic.

Pure P2P means one player's machine is simultaneously a client and a partial server for every other player. Latency between players in the same region can be very low because packets travel directly rather than bouncing through a data center, but you hand authority to untrusted machines and you get NAT-traversal headaches on every connection. Fighting games and retro-style console games use this model with rollback netcode precisely because the player count is tiny (often just two) and the latency savings matter enormously at the frame level.

Dedicated servers mean a neutral, rented machine runs the simulation. Every client sends inputs to the server; the server updates the world and fans state back out. You gain authoritative anti-cheat, predictable routing (all traffic touches one host), and the ability to log everything for debugging. You pay for that machine 24 hours a day whether players are there or not, and you introduce at minimum one network hop between any two players.

Hybrid architectures are common in large-scale games. A matchmaking and relay service (like Valve's SDR, or Epic's EOS) connects players without exposing their IP addresses, handles NAT traversal, and routes packets through low-latency PoPs. The simulation authority might still live on a dedicated fleet, or on a trusted listen-server in casual modes.

The dimension that most tightly constrains topology is player count. Two players? P2P with rollback is viable. Sixty-four players in a battle royale? You need dedicated servers. A thousand players in an MMO zone? You need zone-sharded dedicated clusters plus an inter-zone message bus.

**2. Authority model — who is trusted to decide what**

Authority is not binary. You can be selective. In most competitive shooters the server owns all hit detection, position, and ability outcomes, but clients own their camera angles completely (since there is nothing gameplay-relevant the server needs from it). In an MMO, the server owns combat resolution but the client owns cosmetic emotes without any server confirmation at all.

The rule of thumb: anything that affects other players or game economy must flow through a trusted authority. Anything that only affects local experience — visual effects, audio, UI — can be handled entirely on the client.

Full server authority maximizes security but introduces latency for everything, because the client must wait for the server's confirmation before showing results. This is why lag compensation exists: the server rewinds its history to evaluate a player's shot from the player's perspective at the time the input was generated, then confirms or denies it. The client, meanwhile, showed the hit immediately (client-side prediction). Authority says the server decides. Prediction says the client shows the likely result fast.

**3. What to sync — the state selection problem**

You cannot send everything every frame. Even with generous bandwidth, most game state is irrelevant to most players most of the time. The professional approach is an interest management system, sometimes called an area of interest (AoI) or relevancy filter.

In a battle royale with 100 players spread over four square kilometers, a player near the north coast needs position updates for the twelve players within 300 meters, not the other 88. The server tracks proximity (or sector membership, or spatial hash buckets) and per-client relevancy lists, then sends only the delta for relevant entities.

What you choose to sync affects bandwidth budget directly. A typical competitive shooter might budget 20–40 KB/s upstream per player (inputs) and 40–80 KB/s downstream per player (world state), though these numbers vary significantly by design. An MMO with large player counts in a zone must be far more aggressive: 2–5 KB/s downstream per client is common. You achieve that by sending lower-frequency updates for distant entities, batching changes, and compressing state aggressively.

The state you choose to sync also affects what you can predict and interpolate. If you do not send velocity alongside position, interpolation is harder. If you do not send animation state, other clients stutter when a player suddenly reverses direction.

**4. Prediction and interpolation choices**

By now from earlier rungs you understand dead-reckoning, client-side prediction with server reconciliation, and entity interpolation. At the architecture level, the question is: where do you apply each, and how aggressively?

For the local player, you nearly always want full client-side prediction of movement and ability use, with server reconciliation correcting divergence. The feel of control is non-negotiable for retention.

For remote players, interpolation is safer than prediction. You buffer a small window (commonly 100–150 ms worth of snapshots) and smoothly advance through it. Prediction of remote players is risky — if you guess wrong about another player's dodge and show a miss on your screen, the corrective snap is jarring and confusing.

High-speed projectiles (hitscan weapons, fast bullets) require a different approach: the server uses lag compensation, rewinding its history to the firing player's interpolation point and doing the hit test there. This lets two players with 80 ms RTT each consistently register hits without waiting for the server's frame to catch up.

**5. Lockstep vs rollback**

This choice is almost entirely determined by genre and player count.

Lockstep means all clients hold the exact same simulation and advance one tick only when inputs from all participants have arrived. It guarantees perfect determinism at the cost of being held hostage by the slowest connection. For games with a small number of players (2–8), stable connections, and complex shared simulation (an RTS where thousands of units must behave identically on every machine), lockstep remains viable if you add input delay to mask the wait. A 4-player RTS on a local network with 20 ms round-trip can add 3-frame input delay and feel perfectly responsive.

Rollback means each client speculatively advances using its best guess of remote inputs, then rewinds and re-simulates when real inputs arrive. It absorbs packet jitter gracefully and tolerates higher latency than lockstep, at the cost of computation (you may re-simulate 8 frames per frame) and the requirement that your entire game simulation is deterministic and snapshottable. Fighting games at 60 fps can sustain rollback up to 7–8 frames of compensation before mispredictions become visually disruptive.

For anything above 8–16 players, neither lockstep nor rollback is practical in a full-simulation sense. You switch to a client-server model where the server is the single authoritative simulation and clients are thin renderers of server state. Large-scale games do not rollback 64 simultaneous players' inputs; they predict the local player only and interpolate everyone else from authoritative server snapshots.

**6. Cost model — the fleet economics**

Dedicated servers cost money per CPU-hour. Matchmaking that fills servers efficiently is the primary cost lever.

A server running at 10% capacity because you spawned it too eagerly costs the same as one running at 90%. Modern fleet management responds to demand: you pre-warm capacity before known traffic peaks, scale down rapidly after, and set hard floors for regional availability so players in lower-traffic regions still find a game.

Cloud providers (AWS, GCP, Azure) offer spot/preemptible instances at significant discounts, but games cannot tolerate a server eviction mid-match. The professional pattern is to run baseline fleet capacity on reserved or on-demand instances and spin spot instances only for overflow that can tolerate a small risk of restart (or you handle this with session migration, which is complex).

Dedicated game server orchestration platforms (Agones on Kubernetes, AWS GameLift, Multiplay / Unity Gaming Services, Edgegap) abstract fleet lifecycle. At minimum, you need: allocation of a server when a match is created, health monitoring, session teardown when a match ends, and metrics aggregation so you can tune fleet size over time.

A rough rule: if your game runs at 20 ticks/second and each tick costs 1 ms of CPU time to simulate 16 players, a single modest server core can handle roughly 50 concurrent matches. The practical limit per machine is well below theoretical — OS overhead, network I/O, and GC spikes eat headroom. Plan for 60–70% utilization headroom and you will not scramble during spikes.

---

### Matchmaking

Matchmaking is a queuing problem masquerading as a social problem. At its core, you want to group players such that match quality is high (everyone has a fair, engaging game) and wait time is low (players do not leave the queue in frustration). These goals pull in opposite directions: perfect quality requires waiting for exactly the right eight players; zero wait means taking whoever is available right now.

**Skill rating**

The dominant approach in competitive games is some variant of TrueSkill or Elo. Elo is simpler and works well in 1v1. TrueSkill (Microsoft Research, circa 2007) extends to team games by modeling each player as a Gaussian distribution over true skill — a mean (mu) and an uncertainty (sigma). After each match, mu shifts toward the correct value and sigma shrinks. New players have high uncertainty, so they are placed in matches that maximize information gain, not just skill match quality.

At the architecture level, the matchmaker is a service (not a game server). It maintains a queue of players, continuously tries to assemble groups that satisfy quality constraints, and fires a match creation request to the fleet manager when a valid group is found. The constraints are typically expressed as a score function over the group, and the acceptable range of that score widens as wait time increases — this is the "ticket aging" pattern. A player who has waited 45 seconds should be matched with a slightly wider skill range than one who just queued.

**Latency-based pooling**

Skill alone is not enough. A 100-ms RTT match between two players on the same continental region is very different from a 300-ms RTT match with one player in São Paulo and one in Seoul. The matchmaker must factor in estimated inter-player latency, which you get by measuring ping from each client to regional PoPs or actual game servers during the queue period.

Common approaches: hard region locks (APAC, EU, NA), soft pools with latency thresholds that expand under low population, and dedicated latency-tier servers (players with <30 ms to a PoP get matched together on that PoP's server).

**Parties**

When a premade group queues together, they are treated as a unit for skill purposes. The usual approach is to take the highest-skilled member's MMR and apply a party bonus to account for coordination advantage (premade teams outperform solo-queue teams at equivalent individual MMRs). The matchmaker then searches for opponent groups of similar effective MMR.

The tricky cases: a 5-player premade in a 5v5 game should be matched against another 5-player premade whenever possible. Mixed queues (3 friends + 2 randoms vs another such group) require the matchmaker to treat the premade sub-group and the solo players as distinct units for skill modeling.

**Backfill**

When a player disconnects during a match, the remaining players are stuck in a degraded game unless the matchmaker can find a replacement quickly. Backfill is a second-class ticket: a player who accepts a backfill slot knows they are joining an in-progress match, at a disadvantage, with none of the pre-match social rituals. This reduces backfill acceptance rates. Incentivizing backfill (bonus rewards, shortened wait for their next queue) is a common retention technique.

Architecturally, backfill is a separate queue with its own priority lane. The match server signals the fleet manager that a slot is open; the fleet manager creates a backfill ticket; the matchmaker ages this ticket fast (wide skill/latency thresholds immediately) because the match has already started and every second counts.

---

### Anti-Cheat: Defense in Depth

No single anti-cheat measure is sufficient. Cheaters are adversarial and rational — they find the weakest point and exploit it. Defense in depth means layering multiple independent protections so that bypassing one layer is not sufficient.

**Layer 1: Server authority**

The most powerful anti-cheat measure is making the server the only machine whose decisions count. If the server performs all hit detection, no amount of client-side aimbotting gives a cheater infinite range or wallhacks that let bullets pass through terrain — the server simply validates the shot and rejects impossible ones.

Server authority costs latency and computation. You pay it by designing your server-side validation to be permissive within realistic human capability. A player who fires at a target 80 ms ago should register a hit under lag compensation. A player whose bullet travels through a solid wall should not. The server maintains an authoritative collision mesh and evaluates all hit queries against it.

**Layer 2: Input validation**

Even when the server is authoritative, clients send inputs that the server must trust to some degree. A movement input of "move north at 10 units/tick" is reasonable. A movement input of "teleport to coordinates 4000, 0, 4000" should be rejected. Input validation means the server checks every incoming message against physically and mechanically plausible bounds before applying it to the simulation.

Rules to validate: maximum speed per tick (extrapolate what a player could achieve with maximum acceleration from their last known velocity), weapon fire rate (never faster than the weapon's designed RPM), ability usage (not before cooldown expires), and resource transactions (you cannot spend gold you do not have).

The failure mode here is overly strict validation rejecting legitimate inputs from players with high jitter. A player on a mobile connection might skip a tick due to a burst of packet loss, then catch up with a slightly larger-than-normal positional delta. Your validation must tolerate a plausible catch-up window without rejecting the input entirely.

**Layer 3: Statistical detection**

Some cheats cannot be caught by validation alone. An aimbot that automatically snaps to enemy heads might always produce technically valid shots (the accuracy is just inhuman). A speed hack that caps at 105% of normal speed (just above the validation threshold) slowly accumulates distance.

Statistical detection runs offline or asynchronously. You log raw input timelines, aim velocity changes, reaction times between "enemy appeared" and "weapon fired," and hit rate broken down by range and target motion. You run these metrics against baseline distributions (from known-clean players) and flag statistical outliers for human review or automated banning.

The most reliable statistical signals: superhuman reaction time (<80 ms consistently), aim velocity that changes instantaneously (human aim has inertia even with very fast mouse movements), hit rate at long range against moving targets far exceeding top-percentile human performance, and unusually symmetric or periodic input patterns (aimbots often have quantized step sizes).

Automated banning on statistical signals alone is dangerous — the false positive rate matters. The production pattern is to accumulate evidence, assign a suspicion score, and trigger a higher-scrutiny review window (more detailed logging, secondary checks) before an automated ban. Hard bans are issued when confidence is very high or when a human reviewer confirms.

**Layer 4: Client integrity**

Even with server authority, you want to deter client-side modifications because they affect a cheater's screen (wallhacks, ESP overlays showing enemy positions through walls) even if they cannot affect outcomes. Client integrity checks attempt to detect modified game binaries, injected DLLs, or memory that has been tampered with.

Kernel-level anti-cheat (Riot Vanguard, Easy Anti-Cheat in kernel mode, BattlEye) runs at ring-0 and can observe system memory and loaded drivers directly. This is highly effective but controversial because it requires trust — a kernel driver has more access to your machine than any user-space application, and bugs in it are OS-destabilizing. Many players object to kernel AC on principle.

User-space integrity checks are weaker but less invasive: hash the game binary at startup, check for known injector signatures in process memory, monitor for unexpected DLL loads in the game's process. Cheaters work around these within days of a game's release; the value is raising the barrier for casual cheaters, not stopping determined ones.

**Layer 5: Encryption and obfuscation**

Network traffic between clients and servers should be encrypted (TLS or DTLS for UDP) to prevent packet injection and replay attacks. A cheater who can forge packets to the server and have the server accept them bypasses all client-side measures. Encryption forces the attacker to compromise the server endpoint or obtain the session keys — both much harder.

Obfuscation of game state sent to clients: in games with fog of war, only send state the client legitimately sees. If the server sends all player positions to all clients and just lets the client render only the visible ones, any player with a modified client can read the memory and build a minimap ESP. The server must cull invisible state before sending. This is both a bandwidth optimization and an anti-cheat measure.

---

### Putting It Together: Architecture Selection by Genre

Here is how the dimensions converge for representative genres.

**Competitive FPS (e.g., 5v5 tactical shooter)**

Topology: dedicated servers, mandatory. No P2P for competitive integrity. Player count is small enough that a single server handles the match.

Authority: full server authority on positions, hit detection (with lag compensation), economy. Clients predict local movement only.

Sync: positional snapshots at 60–128 Hz server tick rate for nearby players. No AoI needed at 10 players. Bandwidth budget: 40–80 KB/s downstream per client.

Prediction/interpolation: local player fully predicted; remote players interpolated from 64–100 ms buffer.

Lockstep vs rollback: neither — dedicated server model. No lockstep; rollback only for local player prediction and reconciliation.

Matchmaking: skill-first (TrueSkill variant), hard regional pools, latency cap of ~80 ms preferred.

Anti-cheat: server authority on all outcomes + lag compensation, strict input validation (fire rate, movement speed), kernel or user-space client integrity, statistical aim analysis, DTLS encryption.

**Battle Royale (e.g., 100-player)**

Topology: dedicated servers. One large server per match (or two-three physical machines per match with state partitioning for very large maps).

Authority: server-authoritative but with some relaxation on movement (clients have more positional control due to scale), strict authority on damage and loot.

Sync: heavy AoI. Players only receive updates for entities within a relevancy radius. Distant players may update at 5–10 Hz instead of 30 Hz. Bandwidth budget must be kept aggressive — 20–40 KB/s downstream per client.

Prediction/interpolation: local player predicted; remote players interpolated at variable frequency based on distance.

Lockstep vs rollback: neither.

Matchmaking: skill optional (many BR games use casual no-skill-sort matchmaking, or very light MMR). Primary concern is server fill (100 players needed) and regional latency. Backfill is uncommon due to late-join being unfair in a shrinking-zone game.

Anti-cheat: server authority on all damage. Statistical detection is critical because at 100 players the statistical signal is strong (you have a large baseline). Cull fog-of-war state strictly on the server — ESP hacks are the #1 cheat in this genre.

**Real-Time Strategy (e.g., 2v2 up to 4v4)**

Topology: P2P with deterministic lockstep or rollback, OR dedicated server with authoritative simulation. Historically, RTS used P2P lockstep because the simulation complexity (thousands of units) was cheaper to run on each player's machine than on a server. Modern titles increasingly use dedicated servers to enable spectators, replays, and anti-cheat.

Authority: in P2P lockstep, every client is fully authoritative and you depend on determinism for consistency. In dedicated server mode, server owns all unit positions and combat outcomes.

Sync: in P2P lockstep, only inputs are shared (extremely low bandwidth — a few bytes per tick). In dedicated server, full unit state must stream to clients, which is expensive at large unit counts. Spatial AoI helps if the map is large.

Prediction/interpolation: in lockstep, no prediction is needed — you wait for inputs before advancing. In dedicated server mode, you can predict unit movement locally.

Lockstep vs rollback: lockstep with input delay remains common for small player count (2–4) where the network is stable. Rollback is viable if your simulation can snapshot and re-simulate cheaply, which is hard when you have tens of thousands of interacting entities.

Matchmaking: skill-first (1v1 and 2v2 ladder). Latency is critical — high latency in lockstep means high input delay for all players. Hard latency cap (~120 ms RTT) above which you offer a choice: play with high delay or cancel.

Anti-cheat: determinism verification (each client hashes simulation state at agreed intervals and shares hashes — divergence means someone is running a different simulation). Resource validation on the server. Map-hack prevention (in P2P mode, you cannot hide fog-of-war information from a player's own machine — this is a fundamental limitation of P2P).

**Turn-Based Card Game (e.g., 2-player online)**

Topology: P2P is viable for very casual play; dedicated relay for competitive. The relay need not simulate — it just routes messages.

Authority: server validates turn legality (did you play a card you own? Is it your turn? Is the effect legal given current board state?). The server is basically an arbiter, not a full simulation host.

Sync: extremely low bandwidth. A turn is a few hundred bytes. Updates happen once per player action, not per frame.

Prediction/interpolation: not applicable in the traditional sense. The UI animates the effect of a played card locally; the server confirms legality. If the server rejects, you undo the animation (rare).

Lockstep vs rollback: not applicable.

Matchmaking: skill-first. Latency budget is loose (hundreds of milliseconds per turn are acceptable). Regional pools optional — the game is globally playable.

Anti-cheat: server holds the canonical deck for each player. The client cannot invent cards. All play actions are validated against the server's known game state. Client integrity is less critical — you cannot aimbot a card game.

---

## The Workflow (copy this)

Use this procedure every time you need to produce an architecture decision for a game concept.

**Step 1: Identify genre constraints (5 minutes)**

Write down three numbers: maximum tolerable input-to-result latency (what the genre's feel requires), concurrent player count per match, and expected total concurrent players at launch. These three numbers are your architectural forcing functions. A 60 Hz fighting game needs <100 ms end-to-end. A card game tolerates 500 ms. Those answers nearly determine the topology before you touch anything else.

**Step 2: Choose topology**

Apply this decision tree:
- 2–16 players, latency-critical, same-region: P2P with rollback is viable. Consider dedicated relay for NAT and anti-cheat.
- 2–128 players, competitive or economy-sensitive: dedicated server, mandatory.
- 1,000+ players per zone: sharded dedicated clusters.

If you choose dedicated server, sketch your fleet: one machine per match, or many matches per machine? At what tick rate? This determines CPU and bandwidth cost per concurrent player.

**Step 3: Assign authority**

List every game system (movement, combat, economy, cosmetics, chat). For each, mark it server-authoritative or client-autonomous. Default to server-authoritative; only move to client-autonomous when (a) the outcome does not affect other players AND (b) the bandwidth or latency cost of server round-trip is prohibitive.

**Step 4: Define what to sync**

For each category of game object (players, enemies, projectiles, interactables, terrain changes), decide: at what frequency (Hz), over what distance (AoI radius or zone), and at what fidelity (position only? velocity? animation state?). Estimate peak downstream bandwidth per client and make sure it fits your budget.

**Step 5: Prediction and interpolation policy**

For the local player: full client-side prediction with server reconciliation? Yes, unless the game is turn-based.
For remote entities: interpolation buffer size? (Rule of thumb: 1.5× your median RTT, rounded to a round number of ticks.)
For projectiles: client-side visual only, with server lag compensation for hit confirmation?

**Step 6: Lockstep vs rollback (if P2P or small-player count)**

If P2P: is your simulation fully deterministic and snapshottable cheaply? If yes, rollback. If simulation is too complex to snapshot, lockstep with input delay.
If dedicated server: this question becomes "how aggressively do I predict the local player?" which you answered in step 5.

**Step 7: Matchmaking sketch**

Define: skill metric (Elo? TrueSkill? casual no-MMR?), regional pool strategy, latency cap, party handling rules, backfill policy, and how tickets age (what parameters relax as wait time increases). Write one paragraph, not a full spec.

**Step 8: Anti-cheat plan**

For each cheat category relevant to your genre (aimbot, ESP/wallhack, speed hack, teleport, economy exploit, packet injection), identify which defense layer stops it:
- Server authority stops: teleport, invalid resource transactions, impossible fire rate.
- Input validation stops: speed hacks just above threshold, out-of-bound actions.
- Statistical detection catches: aimbot, subtle speed hacks.
- Client integrity deters: memory editing, DLL injection.
- Encryption stops: packet injection, replay attacks.
- State culling stops: ESP from server-side data.

Mark which layers you will implement at launch vs post-launch. This is honest: a small studio may ship with server authority + input validation + encryption and add statistical detection after the game has enough data to build baselines.

**Step 9: Write the one-page brief**

One section per dimension. Each section: decision in bold, then two to three sentences of justification referencing genre latency budget, player count, or cost. Keep it to a page — the discipline of brevity forces clarity.

---

## Produce the Artifact

Here is a worked example that demonstrates the procedure. The game concept: a 6v6 hero-shooter (abilities, cooldowns, team-based objectives), targeting PC and console, competitive ranked mode.

---

**Architecture Decision Brief: 6v6 Hero-Shooter**

**Topology:** Dedicated authoritative server per match, hosted on a cloud fleet (e.g., GameLift or Agones). No P2P. Competitive integrity requires a neutral host. At 12 players per match and assumed 50,000 concurrent players at launch, peak fleet demand is ~4,200 active matches. Single server per match; approximately 30–40 matches per physical 4-core server instance at 64 Hz tick rate.

**Authority model:** Server owns all movement (with lag compensation for hit detection), all ability outcomes, all damage/healing transactions, all spawn/death events. Clients own camera orientation and UI state only. Local player movement is fully predicted client-side and reconciled against server authoritative position at each tick.

**What to sync:** All 12 player positions at 64 Hz (full match, no AoI — player count is too low to need culling). Ability state, cooldowns, and health synced on change events rather than every tick. Projectile visuals are client-side only; hit results come from server lag compensation. Estimated downstream bandwidth: ~50–70 KB/s per client.

**Prediction/interpolation:** Local player: full movement prediction + reconciliation. Remote players: interpolation with 100 ms buffer (1.5× target median RTT of 65 ms). Hitscan weapons: server rewinds 100 ms of position history to evaluate shots at the firing client's interpolation point.

**Lockstep vs rollback:** Not applicable (dedicated server model). Local player uses client-side prediction with rollback on misprediction. No distributed lockstep.

**Matchmaking:** TrueSkill-2 variant for ranked; separate MMR per hero role (tank, damage, support). Regional pools: NA, EU, APAC, SA, with soft cross-region fallback after 90 seconds at ±200 ms RTT cap. Party handling: up to 6-player premade matched against equal-size premade wherever possible; MMR adjusted by +5% per organized player above 3. Ticket aging: skill range expands ±50 MMR every 15 seconds after 45 seconds in queue. Backfill: enabled for casual mode; disabled for ranked (match aborts if a player disconnects in first 30 seconds, restarts with a fresh queue).

**Anti-cheat (defense in depth):**
- Layer 1 (Server authority): All hit detection server-side with lag compensation. No client can report a kill directly. Economy transactions (unlocks, XP) only from server-signed events.
- Layer 2 (Input validation): Velocity cap per tick (110% of maximum hero speed to allow brief catch-up). Ability fire rate hard-capped at designed RPM server-side. Out-of-bounds position rejection.
- Layer 3 (Statistical detection): Offline analysis pipeline: reaction time distribution, aim snap velocity, hit rate by range and target velocity. Flag accounts exceeding 3-sigma on two or more metrics for human review. Auto-ban at launch only for deterministic violations (fire rate, teleport). Statistical bans deferred until enough data for reliable baselines.
- Layer 4 (Client integrity): User-space binary hash check at launch. Known-injector detection at startup. Kernel AC under evaluation for post-launch competitive season.
- Layer 5 (Encryption): DTLS for game UDP traffic. TLS for matchmaking and account services. Fog-of-war: server culls invisible-enemy positions from client snapshots (abilities and effects behind walls not transmitted).

---

That is a one-page architecture decision. Notice what it does not have: implementation code, vendor-specific API calls, or speculation about systems you did not decide yet. It answers each dimension, gives the reason, and is specific enough that an engineer can start building from it.

Now produce your own for a game concept of your choice. Use the 9-step workflow. Time yourself — you should be able to produce a draft in 20–30 minutes once the framework is internalized.

---

## Pitfalls

1. **Choosing topology by familiarity, not by genre requirements.** A developer who learned on Unity Netcode defaults to dedicated server for a 2-player fighting game, then wonders why the latency feels bad.
   *Fix:* Start every new project by writing down the latency budget and player count before opening any networking library.

2. **Treating server authority as an on/off switch.** Teams either put everything on the server (slow, expensive) or declare "we'll do server authority for important stuff" without defining what counts as important.
   *Fix:* Make a table: every game system, marked server-authoritative or client-autonomous, with a one-line reason. If you cannot write the reason, you have not decided.

3. **Underestimating bandwidth at scale.** A design that works at 100 concurrent players may cost ten times the expected bandwidth at 100,000 because nobody calculated per-client data rate early.
   *Fix:* Do the bandwidth math in step 4 of the workflow, always, before writing code. Per-client KB/s × max concurrent players = your infrastructure cost driver.

4. **Matchmaking that optimizes only for skill.** A perfectly skill-matched game that connects a player in Nairobi to a server in Oregon at 300 ms RTT is worse than a slightly less balanced match at 40 ms.
   *Fix:* Always include latency as a first-class constraint in the matchmaker, not an afterthought. Hard cap RTT, then optimize skill within the viable pool.

5. **Anti-cheat theater — implementing visible but ineffective measures.** Adding a client-side hash check that can be bypassed in 20 minutes by any experienced cheater, then calling the game "anti-cheat protected."
   *Fix:* Assess each measure against a realistic attacker model. Ask: "if a motivated cheater spends a week on this, does it still stop them?" If not, treat it as a deterrent against casual cheaters only, and plan a deeper layer.

6. **Ignoring the backfill user experience.** Backfill is added as an afterthought and players who join in-progress matches feel punished (they load into a losing game mid-round).
   *Fix:* Design the backfill experience explicitly: what information do they see before accepting, what rewards offset the disadvantage, and can they decline without penalty.

7. **Locking the tick rate before profiling.** Teams commit to 128 Hz servers because Valve's CS:GO used it, then discover their server costs doubled without measurable player experience improvement in their genre.
   *Fix:* Profile what tick rate your genre actually needs. Most hero-shooters are indistinguishable to players above 64 Hz. Run both and measure. Server cost scales linearly with tick rate; feel improvements do not.

8. **Building fleet scaling reactively.** You scale up after players are already experiencing queues longer than two minutes, which means you lost them before the fix landed.
   *Fix:* Build predictive scaling from day one. Feed matchmaking queue length into your fleet scaling signal, and pre-warm capacity 5–10 minutes before predicted peaks (historical traffic patterns, scheduled events).

---

## Terms Used

- **Topology**: The physical arrangement of computation — which machines run what logic and how clients connect to them.
- **Dedicated server**: A neutral, continuously running machine that hosts and simulates a match without any player's machine being directly involved in the simulation.
- **P2P (peer-to-peer)**: A topology where player machines connect directly to each other, with one or more acting as partial hosts for the simulation.
- **Authority model**: The assignment of which machine or service has final say over each piece of game state.
- **Lag compensation**: Server technique that rewinds historical position state to evaluate a past moment in time (e.g., when a shot was fired), allowing accurate hit detection despite network latency.
- **Area of Interest (AoI)**: A relevancy filter that limits which entities the server sends to each client, based on proximity or zone membership.
- **TrueSkill**: A Bayesian skill rating system from Microsoft Research that models each player as a Gaussian distribution (mean and variance) to handle team games and uncertainty in skill estimation.
- **Ticket aging**: The matchmaking pattern where acceptable match-quality parameters (skill range, latency cap) gradually relax as a player's queue time increases.
- **Backfill**: The process of finding a replacement player to join an in-progress match after another player disconnects.
- **Defense in depth**: A security principle where multiple independent layers of protection are stacked so that circumventing one layer is insufficient to succeed.
- **Input validation**: Server-side verification that each incoming client input is within physically and mechanically plausible bounds before applying it to the simulation.
- **Statistical detection**: An anti-cheat approach that analyzes distributions of player behavior over time and flags statistical outliers indicative of automation or hacking.
- **Client integrity check**: A software mechanism that detects modification of game binaries or injection of unauthorized code into the game process.
- **DTLS**: Datagram Transport Layer Security — a cryptographic protocol that provides TLS-equivalent encryption for UDP traffic.
- **State culling**: The practice of the server omitting game state from client snapshots that the client has no legitimate reason to see (e.g., enemy positions behind fog of war).
- **Fleet orchestration**: The automated management of game server lifecycle — allocation, health monitoring, session teardown, and scaling — often via platforms like Agones, GameLift, or Multiplay.
- **Agones**: An open-source Kubernetes-based platform for running dedicated game server fleets.
- **Pre-warming**: Spinning up server capacity in advance of predicted demand peaks, rather than waiting for demand to arrive.
- **Input delay (lockstep)**: Intentional delay between a player's input and its application in a lockstep simulation, used to hide the wait for remote inputs within the window of the delay.
- **Rollback**: A netcode technique where each client speculatively advances the simulation using predicted inputs, then rewinds and re-simulates when real inputs arrive from remote peers.
- **Determinism**: The property of a simulation that produces identical output from identical input on any machine, required for both lockstep and rollback to work correctly across clients.
- **Spatial hashing**: A data structure that partitions space into a grid of buckets, used for fast proximity queries in AoI systems.
- **Elo**: A simple skill rating system where points flow between players based on match outcomes, weighted by the rating difference between them.
- **Matchmaking ticket**: A queued record representing a player (or party) seeking a match, carrying their skill rating, latency measurements, preferences, and time in queue.
- **SDR (Steam Datagram Relay)**: Valve's network of relay PoPs that route game traffic without exposing player IP addresses and measure real-time inter-PoP latency.

---

## Going Deeper

**Practice this:**

1. Take three games you play regularly and write a one-page architecture brief for each, as if you were designing them from scratch. Then look up whatever technical postmortems or GDC talks exist about those games' actual architecture and compare your brief to reality. The discrepancies are your learning.

2. Prototype one piece of the matchmaking system: build a simple queue with skill rating, ticket aging, and a latency constraint. Run a simulation with random player arrivals, vary the aging rate, and observe how average wait time and average match quality trade off. This gives you intuition no amount of reading provides.

3. Read Valve's developer pages on Source engine networking and their SDR documentation. Read the Riot Games engineering blog posts on their anti-cheat work in Valorant. Read the Halo Reach and Halo 5 GDC talks on dedicated server fleet management. These are primary sources from teams that solved these problems at scale.

4. Build a toy game server that does input validation: receive movement inputs, validate them against speed caps and physics plausibility, and log rejections. Watch what happens when you introduce artificial latency and jitter on the client side — does your validation become too strict and start rejecting legitimate inputs from lagging players?

5. For anti-cheat practice, set up your own game instance and write a simple speed hack against it — then try to catch it with the statistical detection principles from this lesson. This attacker-mindset exercise is worth more than a semester of passive study.

**What comes next — your own coaching**

You have climbed all ten rungs. You understand the socket layer, reliability over UDP, game clocks, snapshot delta-coding, client-side prediction, lag compensation, entity interpolation, large-scale state management, the lockstep-vs-rollback decision, and now the full-system architecture view. That is the complete map.

But mastery in engineering is not a destination, it is a practice. The field moves. QUIC as a transport substrate is gaining traction and may displace raw UDP+custom-reliability in some contexts within the next few years. WebTransport is opening low-latency options for browser-based games. Prediction algorithms are borrowing from ML to make smarter guesses about player intent. Anti-cheat will be an arms race for as long as there is money in competitive games.

The way to keep growing without a teacher is to stay close to primary sources — GDC talks, engineering blogs, open-source netcode implementations — and to build. Every game you ship teaches you something a study guide cannot: the weird interaction between your lag compensation window and your server's garbage collector, the matchmaking failure mode you did not predict, the cheat you did not model. Your next ten thousand hours belong to you. Go build something, break it, understand why it broke, and fix it. That cycle is the only curriculum that scales to mastery.

The systems that feel like magic to players — the game that just feels fair, the match that just feels smooth, the competitive ranking that just feels right — are engineering choices made explicitly and justified honestly. You now know how to make those choices. Trust the framework, do the math, and ship.
