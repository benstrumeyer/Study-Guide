# L08 — Lag Compensation, Bandwidth Budgets, and Interest Management

> **The server is a time machine and a bouncer**: it rewinds history to make shooting fair, then ruthlessly decides who gets to know what.

**Tier:** Advanced  ·  **Lesson handle:** Describe server-side rewind for a hitscan shot (reconstruct what the shooter saw at their render time), name the unfair side effect, then build a rough per-player bandwidth budget that uses interest management and quantization to fit a target.

---

## Intuition

Picture a busy intersection controlled by a traffic camera. Two cars enter the intersection at roughly the same moment. One car was close to the camera — its image arrived at the monitoring booth almost instantly. The other car was far away and the signal took a fraction of a second longer to reach the booth. By the time the booth sees both images, the "far" car's image is slightly in the past.

Now imagine the booth has to decide: "At the moment the near car turned left, where was the far car?" To answer fairly, it cannot look at where the far car is *right now* on the live feed. It has to scrub back the tape to the moment the near car acted.

That scrubbing-back-the-tape is **server-side rewind**, the cornerstone of lag compensation. Without it, shooting in a multiplayer game feels broken: you center your crosshair on an enemy, squeeze the trigger, and the server says "miss" because by the time your packet arrived, the enemy had already sidestepped — even though on your screen they were perfectly framed. With it, the server says: "Let me check where that enemy was when the shooter actually pulled the trigger." Fair. Sort of.

The "sort of" is where things get philosophically messy, and that is exactly what this lesson digs into. We will also zoom out from the individual shot to the full data pipeline: once you have a working authoritative server, you quickly discover that you cannot send *everything* to *everyone* at full speed. You need a budget — a principled, systematic approach to deciding how many bytes each player gets per tick, what goes in those bytes, and how tightly you pack them. That is interest management, priority scheduling, and quantization.

By the end of this lesson you will be able to hold a whiteboard conversation that covers both sides of advanced multiplayer engineering: making the game *feel* fair despite latency, and making it *run* within real network constraints.

---

## What's Actually Happening

### Part 1: The Timeline Problem

When a player fires a hitscan weapon (a weapon whose bullet travels instantaneously along a ray, like most rifles in shooters), the sequence of events is:

1. The player's client captures input: "fire pressed at local time T."
2. The client sends a message to the server: "I fired at direction V from position P, at my local time T." This packet arrives at the server at time T + RTT/2 (roughly half the round-trip time later).
3. The server processes the message. But here's the trap: other players' positions on the server right now — call it server time S — are *not* the same as what the shooter saw on their screen at time T. The shooter's screen was rendering a snapshot of the world that was itself delayed by their receive latency: typically 1–3 interpolation buffer intervals behind the server's present. By the time the server sees the shot, the target has moved on.

This is the timeline mismatch. Without correction, the server evaluates the shot against positions that were never displayed to the shooter. A player could have perfect aim and still miss.

### Part 2: Server-Side Rewind in Detail

The solution is to store a **history buffer** on the server — a rolling record of every entity's authoritative position and orientation for the last N milliseconds (typically 200–1000 ms depending on the max tolerated latency). Each entry is timestamped.

When a shot message arrives, the server:

1. **Calculates the render timestamp**: This is approximately `server_time - (client_receive_latency + interpolation_delay)`. The client often sends this directly as a "tick I was rendering when I fired" field. Some implementations use the client's reported timestamp with sanity-clamping (if you claim you fired 800 ms ago and your typical ping is 40 ms, something is wrong).

2. **Rewinds the world**: For every entity that could have been hit, the server looks up where it was at the render timestamp. It interpolates between the two closest history snapshots to get precise positions.

3. **Casts the ray in rewind-space**: It runs the hit-detection (ray vs. hitbox) against the rewound positions, not the current positions.

4. **Applies the result**: If the ray hits, the server registers a hit, applies damage, and broadcasts the event. Then it restores all entities to their current positions.

The history buffer is usually stored per-entity as a ring buffer of `(timestamp, position, rotation, hitbox_state)` structs. For characters with complex rigs, you might store per-bone positions or just the capsule/hitbox approximations — game-specific tradeoff between fidelity and storage cost.

```mermaid
sequenceDiagram
    participant Shooter
    participant Server
    participant History as History Buffer
    Shooter->>Server: fire event, rendered at T-100ms
    Server->>History: look up target position at T-100ms
    History-->>Server: rewound position
    Server->>Server: cast ray against rewound hitbox
    Server->>Server: restore entities to current positions
    Server-->>Shooter: hit confirmed
```
*The server briefly rewinds its own history to judge the shot at the moment the shooter actually saw it, then snaps everything back to the present.*

In Valve's Source engine (the canonical reference for this system, documented in their 2001 Latency Compensating Methods paper), the history buffer is typically 1 second deep. Unreal Engine's network system has similar hooks; games built on it often implement this at the `UProjectileMovementComponent` or custom ability system layer. Godot does not provide this out of the box but the pattern is straightforward to implement in any authoritative server setup.

### Part 3: The Unfair Side Effect — "Shot Behind Cover"

Here is the philosophical crack in the wall. Server-side rewind is fair to the **shooter** but can feel deeply unfair to the **victim**.

Imagine this scenario:

- Player A has 80 ms ping. Player B has 80 ms ping.
- Player B is sprinting toward a doorway. They duck behind the door frame. On their own screen, they are fully in cover.
- Player A sees Player B still exposed (because A is seeing a slightly delayed version of the world). A fires.
- The server rewinds to "what A saw," finds B still in the open, and registers the hit.
- Player B, who was indisputably behind cover on their own screen, takes a bullet.

This is the **"shot behind cover"** tradeoff. It is not a bug — it is an intentional design decision. The industry consensus is that it's *better* to have this than the alternative (shooter fires and misses despite perfect aim, because the target already moved server-side). The shooter has no feedback loop about their shot; missing despite perfect aim is a worse gameplay experience than occasionally taking a hit after reaching cover.

But the tradeoff is real and has a name: **"favor-the-shooter"**. When you implement server-side rewind without restriction, you are explicitly choosing to favor the shooter's experience over the victim's. The victim's visual position is overridden.

**Mitigations** (none are perfect):

- **Rewind cap**: Only rewind up to a max latency (e.g., 150 ms). Players with worse ping than the cap still experience some "ahead of server" discrepancy but the window is bounded. This protects against abuse (someone claiming they shot 800 ms ago).
- **Predictive victim positioning**: Some games extrapolate the victim's likely path to be slightly more generous to them. Rarely implemented — adds complexity for marginal gain.
- **Separate hit detection for high-latency players**: Very rare. Some competitive games reduce the rewind allowance for players with very high ping to limit their advantage window.
- **Melee vs. ranged distinctions**: Some designs only apply lag compensation to ranged hitscan weapons and use a slightly different (proximity-window) model for melee, reducing the "hit through cover" severity.

The "shot behind cover" issue is also worse as ping increases. At 20 ms ping it's almost unnoticeable. At 150 ms it becomes frequent. This is one reason competitive shooters enforce ping limits in ranked matches.

### Part 4: Area-of-Interest and Relevancy — Who Needs to Know What?

Shift gears entirely. Forget the individual shot. Think about the server's job at the scale of a full match: a 64-player battle royale, a 32v32 war game, an MMO zone with hundreds of characters.

The server must send state updates to every connected client every tick (or close to it). If it sent *everything* to *everyone*, the bandwidth would be enormous. In a 64-player game, if each player's state is 100 bytes and you tick at 64 Hz, each client would need to receive data about 63 other players at 64 Hz: 63 × 100 × 64 = roughly 403 KB/s per client for player state alone, before world events, projectiles, UI, voice, and everything else. That is not viable on typical consumer broadband, and it would waste computation.

More importantly, most of that data is useless to the receiver. If you're fighting in a building on the north side of the map, you don't need 60 Hz updates on 50 players who are kilometers away.

**Area-of-interest (AoI)**, sometimes called **relevancy filtering** or **interest management**, is the system that decides which entities each client needs to receive updates about. The core idea: only send updates for entities that are *relevant* to this receiver.

The simplest form is a **radius check**: for each client, only replicate entities within radius R. This works well in small maps or tight game modes. The radius is sometimes called the "relevance radius" or "interest bubble."

More sophisticated approaches:

- **Visibility/PVS (Potentially Visible Set)**: Used heavily in Source and Quake-lineage games. The map is divided into convex volumes. The server precomputes which volumes can see which other volumes. At runtime it only sends entities in volumes the client's current volume can see. Highly accurate to actual sight lines but requires authored visibility data.
- **Sector/zone partitioning**: The world is divided into cells. Clients subscribe to cells. Used in MMOs where the world is enormous and entities are dense in towns, sparse in the wilderness.
- **Importance scoring**: An entity might not be within radius but is still highly relevant — the flag carrier in a CTF game, a boss entity, a player you're spectating. Importance scoring overlays additional rules on top of pure distance.
- **Subscription models**: Clients explicitly subscribe to "channels" (a room, a vehicle, a squad). Entity updates are published to channels. Only subscribers receive them. Common in MMO architectures.

The key insight: AoI is not just about saving bandwidth. It is also a **cheat prevention** measure. If a client never receives position data about an enemy who is around a corner, they cannot write a wallhack that reveals them. The server is the information gatekeeper.

### Part 5: Priority and Send Frequency

Even among relevant entities, you do not always send everything at maximum frequency. A player directly in front of you, actively shooting at you — you need their update every tick. A player 150 meters away, standing still — maybe every 3rd or 5th tick is fine.

**Priority scheduling** assigns a priority score to each entity-receiver pair. Entities that haven't been updated in a while get higher priority (aging). Entities that are close, moving fast, or in combat get higher priority. When the tick runs out of bandwidth budget, low-priority updates are deferred to the next tick.

**Send-frequency (update rate) scaling** is a simpler form: entities in different distance tiers get different update rates. Close: 60 Hz. Mid: 20 Hz. Far: 5 Hz. This is easier to reason about than per-entity priority queues but less adaptive.

Both approaches require care: if you drop an entity's update rate too aggressively, the receiver's interpolation (learned in L07) will produce visibly wrong motion — jerky, elastic-looking movement. You must match the send rate to what the interpolation system can tolerate.

### Part 6: Quantization and Bit-Packing

Now we get into the bytes themselves. Even after AoI filters out irrelevant entities and priority scheduling decides what to send this tick, you want each update to be as small as possible.

**Quantization** is the process of reducing numerical precision to save bits. A floating-point position using IEEE 754 floats takes 12 bytes (3 × 4 bytes) for X/Y/Z. But you usually don't need millimeter precision for a networked entity position. If your world is 4096 units across and you need 0.1-unit precision, you need about 16 bits per axis (2^16 = 65536 steps, which gives 4096 / 65536 ≈ 0.06-unit precision). Three axes at 16 bits = 6 bytes. That's a 50% savings just from position. You can push further with custom ranges per axis (Y/height in many games spans a much smaller range than X/Z).

**Bit-packing** generalizes this: you don't round to byte boundaries. A player health value 0–100 fits in 7 bits. A rotation about the vertical axis fits in 12 bits (4096 steps → 0.088-degree precision, which is visually indistinguishable). You pack these directly into a bitstream rather than using full bytes or ints.

Common fields and their quantized sizes:

| Field | Full size | Quantized | Technique |
|---|---|---|---|
| Position (world, 3 axes) | 12 bytes | 4–6 bytes | Fixed-point, known range |
| Velocity (3 axes) | 12 bytes | 3–5 bytes | Bounded range, lower precision |
| Rotation (full quaternion) | 16 bytes | 4–6 bytes | Smallest-3 quaternion compression |
| Health (0–100) | 4 bytes | 1 byte | Direct byte |
| Animation state index | 4 bytes | 1–2 bytes | Enum fits in bits |
| Flags (crouching, sprinting, firing...) | N bytes | 1–2 bytes | Bit flags |

**Smallest-3 quaternion compression** is worth knowing: a unit quaternion has 4 components but only 3 degrees of freedom (it's constrained to length 1). You can drop the largest component (recoverable from the other three via the identity w² + x² + y² + z² = 1) and encode a 2-bit "which component was largest" tag plus the three remaining components quantized. This gets a full orientation into about 4 bytes at reasonable precision, compared to 16 bytes for a raw float quaternion.

**Delta encoding** is the complement to quantization: instead of sending the full value, send only the *change* since the last acknowledged state. If a player is standing still, their position delta is zero and can be represented in very few bits (often a "no change" flag). This pairs naturally with a reliable acknowledgment channel (you know what the client last confirmed receiving, so you know your delta baseline).

**Huffman / arithmetic coding** on top of quantized values can squeeze further, but is more complex and adds CPU cost. Most games stop at quantization + bit-packing and consider entropy coding a last resort.

### Part 7: Putting It Together — The Bandwidth Budget

A "bandwidth budget" is not a single number. It's a structured accounting of every category of data you send per player per second, with targets for each.

Let's sketch a realistic competitive shooter budget. Assume:
- 64-player server, 64 Hz tick rate
- Target: each client receives ≤ 120 KB/s incoming (a conservative cap for varied player connections)
- Per tick: 120,000 bytes/s ÷ 64 ticks/s = **~1875 bytes per tick per client**

Now allocate:

| Category | Bytes/tick (target) | Notes |
|---|---|---|
| Visible player states | 600 | ~12 players visible, 50 bytes/player after quant. |
| World events (shots, hits, deaths) | 150 | Sparse, variable |
| Your own authoritative state | 60 | Full precision echo-back |
| Projectiles / grenades in AoI | 100 | Small, fast-moving |
| Sound/VFX cues | 50 | Short event packets |
| Map/objective state | 40 | Flags, scores, zones |
| Protocol overhead (headers, seq, ack) | 100 | Fixed per packet |
| **Headroom / burst reserve** | 775 | ~40% slack for spikes |
| **Total** | **1875** | Fits budget |

The "visible player states" line is the most interesting. We started with 63 potential players. AoI reduces this to around 12 who are actively relevant (close, visible, or important). At 64 Hz updates each that's 64 × 12 updates = 768 updates/s. But with priority scheduling, distant-ish players might only send at 20 Hz. So effective updates/s is lower. At 50 bytes per quantized update (position 6B + velocity 5B + rotation 4B + flags 2B + animation 2B + delta metadata 5B + padding to align ≈ 24–30 bytes per entity update, but with packet headers and framing let's say 50 bytes in context), this works out comfortably.

50 bytes per player state sounds large. With aggressive quantization and delta encoding, you can get a player update down to 12–20 bytes in a well-tuned system. That gives even more headroom, or lets you support more visible players, or increase tick rate.

This kind of accounting — working backward from a bandwidth target through AoI, priority, and quantization — is exactly what you do at the design stage of a networked game, and revisit iteratively as you profile in playtests.

---

## The Workflow (copy this)

Follow this procedure when adding lag compensation and building a bandwidth budget for a new game feature:

**Lag compensation setup:**

1. **Instrument your tick loop** to save entity state snapshots to a ring buffer. Each entry: `{ timestamp, entity_id, position, rotation, hitbox_descriptor }`. Buffer depth: max tolerated latency + 2 interpolation frames (e.g., 300 ms is a safe starting point).

2. **Timestamp your inputs** on the client. When the player fires, record the tick/timestamp the client was rendering (this is typically `server_time - interpolation_delay`, which the client knows). Send this with the fire event.

3. **On the server, receive the fire event** and clamp the reported timestamp: `rewind_time = clamp(reported_time, server_time - MAX_REWIND, server_time - MIN_REWIND)`. Typical `MAX_REWIND` is 200–300 ms. `MIN_REWIND` is 0 ms (can't rewind to the future).

4. **Look up or interpolate positions** from the ring buffer at `rewind_time` for all entities that could be in the ray's path.

5. **Run your ray cast** against those rewound hitboxes. Apply results.

6. **Restore positions** to current state and continue the tick.

7. **Test with simulated latency**: Use a network simulator (many game engines have in-editor latency simulators; you can also use OS-level traffic shapers like `tc netem` on Linux) to test at 50, 100, 150, 200 ms latency. Verify hits register correctly. Look for "shot through wall" false positives.

**Bandwidth budget setup:**

1. **Profile first**: Add per-category byte counters to your outgoing packet serializer. Run a real play session. Know what you're actually sending before optimizing.

2. **Set your target**: Pick a KB/s cap based on your audience (e.g., 100 KB/s for a casual game, 60 KB/s for a mobile game, 150 KB/s for a competitive PC shooter).

3. **Identify your tick rate and derive bytes-per-tick budget**: `budget_bytes = (target_kbps * 1000 / 8) / tick_rate`.

4. **Apply AoI**: Define relevance rules. Start simple (distance radius). Profile impact. Refine if needed (PVS, importance overrides).

5. **Apply priority scheduling**: Sort entity updates by priority (age × importance × proximity). Fill each packet to budget, defer the rest.

6. **Quantize entity fields**: Start with position and velocity — these are usually the largest items. Use fixed-point with domain-appropriate precision. Add smallest-3 quaternion compression for rotations.

7. **Add delta encoding** for high-frequency fields where consecutive values are similar (position when a character is moving steadily, for example).

8. **Measure again**: Profile the impact of each optimization. Stop when you're consistently under budget with ≥ 20% headroom for spikes.

---

## Produce the Artifact

Work through this to demonstrate you own the material.

**Part A — Server-Side Rewind Walkthrough**

Imagine a 5v5 tactical shooter. Player A has 80 ms RTT. The server runs at 64 Hz (tick interval ≈ 15.6 ms). The game uses an interpolation buffer of 2 ticks (≈ 31 ms).

Player A fires at server tick 1000. Their fire packet arrives at the server. They report they were rendering tick 994 when they pulled the trigger (approximately: `server_tick - (ping_ticks + interp_ticks)` = 1000 - (2-3 + 2) ≈ 994–996; exact value depends on implementation).

Walk through:
1. Server receives fire event at tick 1000 with render_tick = 994.
2. Server looks up the ring buffer. At tick 994, Player B was at position (50, 0, 30), in the open.
3. At current tick 1000, Player B is at position (58, 0, 30) — they sprinted 2 units/tick for 6 ticks and are now behind a crate at X=57.
4. Server casts ray from A's position through A's aim direction against B's hitbox at position (50, 0, 30). Ray hits.
5. Server applies damage to B, broadcasts hit event.

**Name the unfair side effect**: Player B, on their own screen, was clearly behind the crate (they moved there 6 ticks ago). But the server rewound to what A saw, found B in the open, and registered the hit. B died "behind cover" from their perspective. This is the **favor-the-shooter** tradeoff — the shooter's view is treated as ground truth, at the cost of occasionally invalidating the victim's sense of being safely in cover.

**Part B — Bandwidth Budget**

Construct a budget for a 32-player mobile battle royale with these constraints:
- Target: 60 KB/s per client incoming (mobile-aware)
- Tick rate: 20 Hz (lower tick for mobile CPU/battery)
- Budget per tick: (60,000 bytes/s) / 20 = **3000 bytes/tick**

Make your assumptions explicit, then allocate:

| Category | Estimate | Reasoning |
|---|---|---|
| Nearby player states (AoI: ≈8 players at 20 Hz) | 8 × 30 bytes = 240 | 30 B/player with quantization: pos 6B, vel 4B, rot 4B, anim+flags 3B, delta+framing 13B |
| Mid-range players (≈10 players at 5 Hz = every 4th tick) | avg 10 × 30/4 = 75/tick | lower priority, lower rate |
| Loot / interactables in AoI | ~100 | sparse, mostly static |
| Combat events (shots, hits, rings) | ~80 | variable, bursty |
| Own state echo | ~40 | full precision, your own character |
| Zone ring position | ~20 | single update, slow moving |
| Protocol overhead | ~80 | headers, seq, ack |
| Reserve | ~2365 | ~79% headroom — too generous; use to expand AoI or add more event types |

At 30 bytes/player with quantization, 8 nearby players cost only 240 bytes — 8% of budget. This is why quantization is powerful. The remaining headroom could absorb a surge of combat events in a dense final circle, or support up to 20 nearby players at 20 Hz before hitting the cap.

Write out your own version with different numbers. Verify it adds up. That is the deliverable.

---

## Pitfalls

1. **Rewinding too far (or with no cap).**
   A cheating client claims it fired 2 seconds ago. Without a max-rewind clamp, the server happily rewinds to a state where the target was in a completely different position. This turns lag compensation into a one-shot teleport hack.
   *Fix:* Always clamp rewind depth to a reasonable maximum (1.5× your 99th-percentile player ping, or a hard cap like 200–300 ms). Sanity-check the timestamp against the sender's known latency.

2. **Not accounting for interpolation delay in the rewind timestamp.**
   You calculate rewind time as `server_time - client_ping / 2`. But the client's view is *also* delayed by interpolation buffer. If you ignore the interpolation delay, you rewind too little and shots still appear to miss.
   *Fix:* The rewind target is approximately `server_time - (one_way_latency + interp_delay)`. Have clients report the tick they were rendering explicitly; it's more accurate than estimating from ping alone.

3. **Storing full world state in the ring buffer.**
   You try to snapshot every entity for every tick. In a 64-player game this becomes gigabytes of data per minute. The ring buffer eats memory.
   *Fix:* Store only what ray-cast hit detection needs: positions, orientations, and hitbox descriptors. Skip cosmetic state (animations, particles, attachment states). For large entity counts, store deltas in the ring buffer and reconstruct on demand.

4. **Applying AoI with a fixed radius and forgetting edge cases.**
   Players just outside the radius are invisible to the client. When they sprint to the edge of the radius and enter it, they "pop in" suddenly — a jarring visual artifact and a gameplay advantage for the entering player (they see you before you see them).
   *Fix:* Use a hysteresis window: entities enter relevancy at R, leave relevancy at R + H (hysteresis). They are sent at lower priority in the outer band. This prevents flip-flopping and pop-in.

5. **Quantizing aggressively without checking visual artifacts.**
   You quantize position to 8 bits per axis to maximize savings. At runtime, players visibly stutter as they move — the 256-step precision across a large world produces visible grid-snapping.
   *Fix:* Test quantization in motion, not just at rest. Use enough bits that the quantization step is smaller than the per-frame movement of the fastest entity. For a player moving at 10 units/frame in a 4096-unit world, 8 bits (16-unit steps) is catastrophically coarse. 14 bits (0.25-unit steps) is fine. Profile bit costs vs. visual quality empirically.

6. **Sending priority updates without acknowledging what the client received.**
   Your priority scheduler defers low-priority updates, but you have no idea if previous updates were received. You defer B's update for 10 ticks and the client never got the last one either — now B's state is severely stale.
   *Fix:* Track per-entity "last acknowledged tick" per client (piggybacked on the client's ack packets). Use this as the delta baseline and as the priority aging input. Entities with unacknowledged updates get higher priority faster.

7. **Treating bandwidth budget as a static design-time number.**
   You calculate a budget, hit your targets in a test with 8 players, and ship. At 60 players in the final zone, the budget explodes.
   *Fix:* Budget for worst-case scenarios. Stress-test with full player counts in high-density scenarios (final circles, choke points). Build a runtime monitor that measures outgoing bytes per tick per player and alerts (or adaptively reduces quality) when the budget is exceeded.

---

## Terms Used

- **Hitscan**: A weapon mechanic where the bullet's path is resolved instantaneously as a ray, rather than simulating a physical projectile. Rifles and most pistols in shooters are hitscan.
- **Server-side rewind (lag compensation)**: The technique where the server reconstructs past world state (from a history buffer) to evaluate a hit at the moment the shooter actually fired, accounting for their latency.
- **Render timestamp**: The moment in the server's timeline that corresponds to what the shooter was seeing on their screen when they pulled the trigger.
- **History / ring buffer**: A fixed-size circular array of past world snapshots used to support rewind. New entries overwrite the oldest.
- **Favor-the-shooter**: The design philosophy (and tradeoff) that lag compensation makes correct by giving priority to the shooter's temporal perspective over the victim's.
- **Shot behind cover**: The unfair-side-effect scenario where a player is already in cover on their own screen but gets hit because the rewound server state showed them exposed from the shooter's perspective.
- **Rewind cap**: A maximum time limit on how far back the server will rewind for lag compensation. Prevents exploitation and bounds the "shot behind cover" window.
- **Area-of-interest (AoI)**: The system that determines which entities are relevant enough to each client to warrant receiving updates. Also called relevancy filtering or interest management.
- **Relevance radius**: A simple AoI rule: only replicate entities within a given distance of the receiving client.
- **PVS (Potentially Visible Set)**: An AoI technique using precomputed visibility between map volumes. Only entities in volumes the client's current volume can see are replicated.
- **Hysteresis (in AoI)**: A gap between the radius at which entities become relevant and the (larger) radius at which they stop being relevant. Prevents rapid enter/exit oscillation (pop-in).
- **Priority scheduling**: A system that ranks entity updates by importance (proximity, time since last update, combat significance) and fills the bandwidth budget with the highest-priority updates first, deferring the rest.
- **Send frequency / update rate scaling**: Assigning different replication rates to entities based on their relevance tier — nearby entities get full tick-rate updates, distant ones get reduced rates.
- **Quantization**: Reducing numerical precision to save bits. Representing a float position in 12–16 bits instead of 32 bits.
- **Fixed-point encoding**: Representing a value as an integer scaled by a known factor (e.g., position in centimeters stored as an integer, divide by 100 to get meters). A form of quantization.
- **Bit-packing**: Writing values into a bitstream without rounding to byte boundaries. A 7-bit health value sits immediately next to a 12-bit orientation value without padding.
- **Smallest-3 quaternion compression**: A rotation encoding technique that drops the largest component of a unit quaternion (recoverable from the other three) and stores only three components plus a 2-bit tag, achieving ~75% size reduction vs. raw float quaternion.
- **Delta encoding**: Sending only the change in a value since the last acknowledged state, rather than the full current value. Highly effective when values change slowly.
- **Bandwidth budget**: A structured, per-player, per-tick accounting of expected data volume across all categories, used to ensure the server's output fits within network capacity.
- **Interest management**: The general discipline of deciding which entities each client needs to know about, at what frequency, and at what precision. AoI + priority + quantization together.

---

## Going Deeper

**Before moving to the next rung, practice these:**

- Implement a minimal ring buffer in your language of choice that stores the last 200 ms of entity positions at 60 Hz. Write a function `get_position_at(entity_id, timestamp)` that interpolates between the two nearest snapshots.
- Take a game with a simple position update and apply quantization: encode position as a 16-bit unsigned integer per axis, scaled to the world bounds. Verify positions round-trip correctly and check maximum error. Then try 12 bits. Where does it break down visually?
- On paper, design an AoI system for a 100-player battle royale. How many players can be "relevant" to one client before the bandwidth budget breaks? What radius gives you that player count on average? What happens in the final zone?
- Read Valve's original "Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization" (2001, freely available online). Despite its age, every concept in this lesson traces directly to that paper. It's short, readable, and the ideas have not changed.
- Explore your engine of choice's replication system (Unreal's `NetUpdateFrequency` and `bAlwaysRelevant`, Unity Netcode for GameObjects' Network Object relevancy APIs, or Godot's multiplayer spawner). Find where AoI and update rate are configured.

**Bridge to Rung 9 — Lockstep Versus Rollback:**

Everything in this lesson has assumed an **authoritative server**: one machine that holds truth, rewinds history, filters information, and broadcasts state. Clients are display terminals with prediction on top. The server is never wrong.

But there is an entire other lineage of multiplayer architecture — one where there is no dedicated server, where every peer runs the same simulation and the simulation itself must be perfectly deterministic. In this world, lag compensation by server rewind is impossible (there is no server). Instead, fairness emerges through a completely different mechanism: all players simulate the exact same sequence of inputs, either by waiting for everyone (lockstep) or by running ahead and then correcting when the truth arrives (rollback netcode).

Lockstep and rollback are the dominant patterns in fighting games, real-time strategy, and some competitive indie games. They have wildly different tradeoffs from the client-server model you've mastered in Rungs 1–8. Rung 9 is where you learn to think in both paradigms — and understand which to reach for.