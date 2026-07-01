# L05 — Input, State, and Snapshot Synchronization

> **The question is not "how do I send data?" but "what data, and how much of it?"**: the three synchronization strategies sit on a spectrum of trust, bandwidth, and failure tolerance — and picking the wrong one costs you players.

**Tier:** Intermediate  ·  **Lesson handle:** Take one moving entity and show its sync three ways — as raw inputs, as full state snapshots, and as delta snapshots against a baseline — and compare the bytes-on-wire and failure modes of each.

---

## Intuition

Picture a busy kitchen where the head chef (the authoritative server from L04) is trying to keep three satellite kitchens (clients) all plating the same dish at the same time.

There are three strategies the head chef could use.

**Strategy one: shout orders.** "Add salt! Turn the heat to medium! Flip the fish!" The satellites follow the instructions in real time. If an instruction gets lost in the noise — if the "flip the fish" shout never arrives — one satellite serves raw fish while the others serve it cooked. The instructions are small and fast to transmit, but they carry no redundancy. This is input synchronization.

**Strategy two: send a photo of the finished plate.** Every few seconds the head chef photographs exactly what the dish looks like and faxes it to every satellite. The satellites throw away whatever they had and rebuild to match. Nothing gets "out of sync" permanently — the next photo resets everything. But every photo is large, and you're faxing full images even when 90% of the plate is identical to the last one. This is full-state snapshot synchronization.

**Strategy three: send a diff.** "Since the last photo, I moved the garnish two centimetres left and changed the sauce to a darker colour." The satellites apply only the change on top of what they already have. Tiny packets, but if a satellite's copy of the "last photo" has drifted — if an earlier diff was dropped — the patch lands in the wrong place and the plate is now a mess. This is delta snapshot synchronization.

Every real multiplayer game is somewhere on this spectrum, often using a mix of all three depending on the entity type, the network conditions, and how tolerant the gameplay is of brief inconsistency. The rest of this lesson unpacks each strategy until you can reach for the right one by instinct.

---

## What's Actually Happening

### The Simulation Loop and Fixed Timestep

Before you can understand what to synchronize, you need a firm grip on when the simulation advances. Most authoritative-server games run a **fixed simulation step** — also called a fixed tick — on the server. Every tick, the server:

1. Reads all pending inputs from all connected clients.
2. Advances the world by exactly one tick duration (say, 16 ms for a 60-tick server, or 20 ms for a 50-tick server).
3. Resolves physics, applies game rules, updates entity positions, resolves combat.
4. Optionally sends updates to clients.

The tick rate and the send rate are distinct knobs. A server might simulate at 64 ticks per second but only send snapshots at 20 Hz to save bandwidth. Clients interpolate between received snapshots to fill the gaps (that is the subject of a later rung). For now, the key insight is: **the server owns time**. The server's tick counter is the ground truth. Every piece of data the server produces is implicitly stamped with the tick it was produced on, and that stamp is what lets clients reconstruct a coherent timeline.

The **fixed timestep** matters because it makes the simulation deterministic given the same inputs. If you advance the world by a variable `deltaTime` each frame, two runs of the same inputs produce subtly different results due to floating-point accumulation — a problem that compounds over many ticks. With a fixed step, the same sequence of inputs produces the exact same positions, velocities, and collision outcomes every time, on every machine. That property is what makes input synchronization possible at all.

---

### Strategy 1: Input Synchronization

#### What Gets Sent

In input synchronization (sometimes called **lockstep** in its purest form, or **input replication** in looser forms), each client sends its raw player commands to the server rather than the desired outcome. The server does not send positions or velocities back; it sends processed results — but the conceptual model starts with: "send what the player pressed, not what happened."

A typical input packet for a single tick might look like this:

```
Tick:            uint16      // which simulation tick this input applies to
Move direction:  int8 × 2    // x and y axis, range -127..127
Jump:            1 bit
Fire:            1 bit
Aim pitch:       int16       // vertical look angle in 1/100-degree units
Aim yaw:         int16       // horizontal look angle
Padding:         6 bits
```

That is roughly 8–10 bytes per tick per client. At 64 ticks per second, that is about 640 bytes/second upstream per player — a tiny budget.

Because packets can be lost, clients typically **bundle the last two or three inputs** into every packet. If the most recent packet is dropped, the server still recovers the input from the next packet's redundant copy. This is called **input redundancy** and is a standard practice in every shipping first-person or action game.

#### How the Server Handles It

The server collects inputs, runs the fixed step, and the authoritative result is whatever the simulation produces. It then broadcasts that result to the other clients so they can see what happened to remote players. Each client runs the same simulation locally for their own character (prediction, covered in L06), but for remote entities the client waits for the server's authoritative output.

#### What Can Go Wrong

If the client's input arrives late (high latency or packet loss), the server either:
- **Waits** for it, which introduces latency for everyone else, or
- **Extrapolates** — reuses the last known input — then re-simulates if the real input arrives later (rollback). Rollback is covered in L07.

The deeper failure mode: input sync is only safe when all clients have deterministic, identical simulations. If one client runs a slightly different physics step — perhaps due to a floating-point difference between CPU architectures, or a frame rate that subtly changes the integration — the simulations diverge, and no amount of input sharing can fix it without forcing everyone to re-simulate from a state snapshot. This is why real-time action games rarely use pure lockstep; they pair input sync with frequent state corrections.

---

### Strategy 2: Full-State Snapshot Synchronization

#### What Gets Sent

Here the server, on every send interval, packages the complete state of every entity that clients need to know about and ships it. No inference required. No simulation on the client side beyond rendering.

A full snapshot for a single moving entity might include:

```
EntityID:     uint16
PositionX:    float32
PositionY:    float32
PositionZ:    float32
VelocityX:    float32
VelocityY:    float32
VelocityZ:    float32
RotationYaw:  float32
RotationPitch: float32
AnimState:    uint8
Health:       uint8
```

That is roughly 38 bytes per entity per snapshot. If you have 64 entities and send 20 snapshots per second, that is 64 × 38 × 20 = about 49 kilobytes per second downstream — before any other overhead. For a shooter with 100 players, the raw numbers balloon rapidly.

#### The Advantage

Full snapshots are catastrophe-tolerant. Drop ten packets in a row? The eleventh packet fully reconstructs the world. There is no accumulated error, no divergence to detect and correct, and no shared simulation state. Clients are essentially thin renderers: receive state, interpolate for smoothness, display. This architecture is much simpler to implement correctly, and it is the right choice for:

- Games with large numbers of loosely-coupled entities (MMOs, battle royales with 100+ players where most are far away).
- Entities the client does not need to simulate locally — trees blowing in the wind, distant NPCs, visual effects.
- Systems where you cannot trust the client to run any simulation (anti-cheat sensitive state).

#### What Can Go Wrong

The obvious problem is bandwidth. The less obvious problem is that full snapshots include **irrelevant entities**. A player at the north end of the map does not need the state of every entity at the south end. You need **area-of-interest filtering** (sometimes called relevancy or interest management) to cull which entities each client receives snapshots for. Without it, you are paying to synchronize things nobody can see.

The other failure mode is the "snapshot pop." If a client interpolates between two snapshots and the entity teleported (say, a server correction moved it 5 metres), the visual result is a jarring jump. Smoothing these corrections is a presentation problem, not a synchronization problem, but the frequency of full-state snapshotting affects how large those jumps can be.

---

### Strategy 3: Delta Snapshot Synchronization

#### The Core Idea

Delta compression starts from the observation that most entity state does not change between snapshots. A player standing still has the same position on every tick. Why send those four floats 20 times a second?

In delta snapshot synchronization, the server maintains a **baseline** — a snapshot the client has definitely received and acknowledged. When the server computes a new snapshot, it diffs it against the baseline and sends only the fields that changed. The client applies the delta on top of its local copy of the baseline.

The mechanism in practice:

1. Server produces snapshot S at tick T.
2. Server knows the client acknowledged baseline B at tick T-12.
3. Server computes `delta = S XOR B` (conceptually — in practice, per-field comparison).
4. Server sends a packet containing: `[tick T] [baseline tick T-12] [changed fields bitmap] [changed field values]`.
5. Client looks up its local copy of baseline B, applies the delta, and arrives at S.

The "changed fields bitmap" is often as small as 1–2 bytes for an entity with 10–15 fields, most of which did not change. A player standing still might need only 3–4 bytes instead of 38.

#### Serialization Details

A practical delta-compressed entity packet uses a **field presence bitmask** followed only by the values of set bits:

```
// Conceptual pseudocode, not tied to any engine

struct EntityDelta {
    uint16 entity_id;
    uint16 baseline_tick;
    uint16 delta_tick;
    uint16 field_mask;       // one bit per field, 1 = "this field changed"
    // only the fields whose bit is set follow, in a fixed order:
    float32? pos_x;
    float32? pos_y;
    float32? pos_z;
    float32? vel_x;
    float32? vel_y;
    float32? vel_z;
    float32? rot_yaw;
    float32? rot_pitch;
    uint8?   anim_state;
    uint8?   health;
};
```

If only position changed, the packet is `2 + 2 + 2 + 2 + 12 = 20 bytes` instead of 38. If nothing changed, the packet may be omitted entirely (the client simply holds the last known state).

This is conceptually how Valve's Source engine (used in Counter-Strike 2, Team Fortress 2, and their predecessors) works, and it is what Unreal Engine's replication system does under the hood when you mark properties with `UPROPERTY(Replicated)`. The engine tracks what each client has acknowledged and only sends changes.

#### Quantization

A further compression step: most game values do not need the full 32-bit float range. A position in a 1 km × 1 km world with millimetre precision needs about 20 bits. Yaw rotation from 0–360 degrees with 0.1-degree precision fits in 12 bits. Reducing float32 fields to smaller integer representations — called **quantization** — can cut an entity's wire footprint by 50% or more. The tradeoff is you must define fixed ranges and precisions upfront and ensure both sides agree on the encoding.

#### What Can Go Wrong

The critical failure mode in delta compression is a **baseline mismatch**. If the client never received baseline B (it was dropped by the network), and the server sends a delta against B, the client applies the delta to the wrong base. The result is garbage state — the entity appears in the wrong place, with wrong health, doing the wrong animation.

There are two standard defences:

1. **Acknowledgement-based baseline selection.** The server only uses baselines the client has explicitly acknowledged (via ACK packets). If the client has not ACK'd anything in a while, the server falls back to sending a full snapshot.
2. **Periodic full snapshots.** Every N seconds — or whenever the server detects the client is out of sync — it sends a complete, uncompressed snapshot to reset the baseline. This is the safety valve.

The other failure mode is **baseline lag.** If the client's acknowledgement takes 100 ms to reach the server (50 ms each way), the server is always computing deltas against a baseline that is 100 ms old. In fast-moving scenarios, more fields will have changed since that old baseline, which reduces compression effectiveness. Delta compression works best on stable, slow-moving state; it degrades gracefully to near-full-snapshot cost when everything is changing fast.

---

### Tick Rate vs. Send Rate vs. Render Rate

These three rates are often confused. Let's be precise:

- **Tick rate** (or simulation rate): how many times per second the server advances the authoritative simulation. Common values: 20 Hz (casual games, MMOs), 60–64 Hz (competitive shooters), 128 Hz (pro CS2 servers). Higher tick rates give finer-grained collision resolution and more accurate hit registration.

- **Send rate** (or update rate, snapshot rate): how many times per second the server sends state updates to a given client. Always ≤ tick rate. Sending at the full tick rate is expensive; most games send at 20–30 Hz and let clients interpolate. Some games allow players to configure their update rate (old Source engine "cl_updaterate" and "sv_maxupdaterate" settings).

- **Render rate** (or frame rate): how many times per second the client draws a frame. Entirely client-side. A client can render at 144 FPS while receiving server updates at 20 Hz; it interpolates between the last two received snapshots to produce the in-between frames.

The gaps between send rate and render rate are filled by **interpolation** (or extrapolation for the local player). You do not need to understand interpolation yet — that is L06 and L07 territory — but you need to know that the send rate is a deliberate design decision, not something you set to "as fast as possible."

---

### Eventual Consistency of Replicated State

The phrase "eventual consistency" comes from distributed systems, and it applies to game networking in a precise way: **at any given moment, clients may hold stale or incorrect entity state, but given enough time without further changes, all clients will converge to the same correct state as the server.**

The key word is "eventually." In practice, "eventually" means "within one or two snapshot intervals," which at 20 Hz is 50–100 ms. That is imperceptible for background entities. For the player's own character, 100 ms of stale state is very perceptible — which is why we predict the local player's state and only apply corrections from the server, rather than waiting for server snapshots to arrive. But for remote entities — other players, NPCs, physics objects — clients typically accept a little staleness in exchange for simplicity.

Understanding eventual consistency helps you reason about edge cases:

- An entity is killed on the server. Clients might continue rendering it alive for one snapshot interval. That is expected and acceptable.
- Two clients briefly see a projectile in different positions. As snapshots arrive, both converge to the server's authoritative position. That is expected and acceptable.
- A client's baseline diverges dramatically (long packet loss). The server detects the divergence and sends a full snapshot. State is repaired. That is the safety valve working correctly.

Eventual consistency does NOT mean "it doesn't matter if state is wrong temporarily." It means you design your game's feedback systems — visual effects, audio cues, game-rule consequences — to be based on authoritative server state, not transient client-side state. A kill should be confirmed by the server, not by a client seeing a zero-health value that might be corrected.

---

## The Workflow (copy this)

Use this procedure every time you are designing the sync strategy for a new entity type or feature:

1. **Classify the entity.** Is it player-controlled (needs low latency, prediction-friendly), AI-controlled (server-driven, moderate latency acceptable), or purely cosmetic (no game-logic consequence)?

2. **List every piece of state the entity has.** Position, velocity, rotation, health, ammo, animation state, status effects, inventory — everything. Write it out explicitly.

3. **Estimate the per-field change frequency.** Position changes every tick (high). Health changes rarely (low). Animation state changes several times per second (medium).

4. **Calculate full-snapshot cost.** Sum field sizes × send rate × entity count. If this fits in your bandwidth budget, full snapshots may be fine. Budget for the worst case (everyone moving, all fields dirty).

5. **Estimate delta-snapshot savings.** For fields that change rarely, delta compression can cut their contribution near zero. Calculate the expected bytes when only the high-frequency fields are dirty.

6. **Decide on the sync strategy per entity type:**
   - High-frequency, player-controlled, anti-cheat sensitive → input sync + state correction.
   - Many entities, mostly static → delta snapshots.
   - Cosmetic or fire-and-forget → events/RPCs (no state at all, just a one-shot message).

7. **Define the baseline acknowledgement protocol.** Decide how the client acknowledges received snapshots, how the server tracks the last acknowledged baseline per client, and what triggers a full-snapshot reset.

8. **Implement serialization for your smallest unit of state.** Write a function that serializes a single entity to bytes. Test it with known inputs and check the byte output is what you expect.

9. **Add a test harness that simulates packet loss.** Randomly drop 10–20% of packets between your server and client in a local test environment. Verify that state eventually corrects itself and does not diverge permanently.

10. **Measure actual bytes on wire under realistic load.** Do not trust your theoretical estimates; capture actual traffic with a tool like Wireshark or your engine's built-in network profiler. Compare to your budget.

---

## Produce the Artifact

The lesson handle asks you to take one moving entity and demonstrate all three sync strategies. Here is a precise, repeatable exercise.

**Setup:** Define a single entity — a player character — with the following state:

```
position:   (x, y, z) — three float32 values
velocity:   (x, y, z) — three float32 values
rotation:   (yaw, pitch) — two float32 values
health:     uint8
anim_state: uint8
```

Total: 30 bytes of raw state.

---

**Representation 1: Raw Input Synchronization**

At tick 412, the player is pressing "forward" and "fire," with no movement on the vertical axis. Their input packet contains:

```
tick:        412         (2 bytes)
move_x:      0           (1 byte, signed, no horizontal strafe)
move_y:      127         (1 byte, signed, full forward)
fire:        1           (1 bit)
jump:        0           (1 bit)
aim_yaw:     18000       (2 bytes, 180.00 degrees in 1/100-degree units)
aim_pitch:   -500        (2 bytes, -5.00 degrees, looking slightly down)
```

Wire size: approximately **8–9 bytes** for this tick.

With redundancy (last 3 ticks bundled), you send ~24–27 bytes per packet.

Failure mode: if this packet is lost and the redundant copy in the next packet is also lost, the server processes tick 412 with the previous tick's input (forward, no fire). The bullet never fires. When this happens, no client sees the discrepancy immediately — it only becomes apparent through game consequences (the enemy does not die). The server's simulation diverged from what the player intended. There is no automatic recovery; the missed input is gone.

---

**Representation 2: Full State Snapshot**

At tick 412, the server packages the complete entity state:

```
entity_id:  0x0007      (2 bytes)
tick:       412         (2 bytes)
pos_x:      124.5       (4 bytes float32)
pos_y:      0.0         (4 bytes float32)
pos_z:      -88.3       (4 bytes float32)
vel_x:      0.0         (4 bytes float32)
vel_y:      5.4         (4 bytes float32)
vel_z:      0.0         (4 bytes float32)
rot_yaw:    180.0       (4 bytes float32)
rot_pitch:  -5.0        (4 bytes float32)
health:     85          (1 byte)
anim_state: 0x03        (1 byte)
```

Wire size: **34 bytes** for this entity (plus packet framing overhead).

For a game with 20 entities and a 20 Hz send rate: 20 × 34 × 20 = **13,600 bytes/second** downstream per client.

Failure mode: if this packet is dropped, the client renders the entity at its position from the previous snapshot (one interval stale, at 20 Hz that is 50 ms old). The next snapshot fully corrects it. No divergence. The cost is a 50 ms position error that self-heals automatically.

---

**Representation 3: Delta Snapshot Against a Baseline**

The baseline is the full snapshot sent at tick 400. Since tick 400, the entity has moved (position and velocity changed) but has not changed health or animation state.

The delta packet:

```
entity_id:     0x0007   (2 bytes)
baseline_tick: 400      (2 bytes)
delta_tick:    412      (2 bytes)
field_mask:    0b00111100  (1 byte — bits for pos_x, pos_y, pos_z, vel_y set)
pos_x:         124.5    (4 bytes — changed from 121.2)
pos_y:         0.0      (4 bytes — unchanged but included for illustration)
pos_z:         -88.3    (4 bytes — changed from -85.1)
vel_y:         5.4      (4 bytes — changed from 0.0)
```

Wire size: **23 bytes** — a 32% reduction compared to the full snapshot, and the savings grow as more fields stay stable.

With quantization (12-bit position at 0.1-unit precision, 10-bit velocity at 0.01-unit precision), position + velocity could be packed into ~10 bytes instead of 24, bringing the delta to under 15 bytes for a moving entity.

Failure mode: if this packet is received but the client never received the baseline at tick 400 (it was dropped and not retransmitted), the client applies the delta against whatever baseline it does have — say, tick 390. The position update lands 10 ticks' worth of stale. The entity appears to teleport. The server detects the acknowledgement gap and schedules a full snapshot reset. The client corrects on the next full snapshot, but there is a visible glitch in between.

---

**The Comparison Table**

| | Input sync | Full snapshot | Delta snapshot |
|---|---|---|---|
| Bytes per tick | ~8–27 | ~34 | ~8–23 |
| Redundancy | Built-in (bundle history) | Self-correcting (each packet complete) | Fragile (needs baseline ACK) |
| Packet loss recovery | Next redundant copy | Next snapshot | Full snapshot reset |
| Client complexity | Must simulate locally | Thin renderer | Must maintain baseline copies |
| Bandwidth at scale | Low (input only) | High (all entities, all state) | Low (only changes) |
| Best for | Local player, deterministic game | Many entities, cosmetic state | Remote players, complex state |

---

## Pitfalls

1. **Conflating tick rate with send rate.** Teams build a 60-tick server and send 60 snapshots per second without thinking about it, burning bandwidth unnecessarily.
   *Fix:* Set tick rate to what gameplay accuracy requires; set send rate to the minimum that lets clients interpolate smoothly (typically 20–30 Hz). Profile before assuming more is better.

2. **Sending the entire world state to every client.** In a battle royale with 100 players, each client receives positions for 99 remote players — including the 80 who are 2 km away and invisible.
   *Fix:* Implement area-of-interest filtering early. Only send entities within a client's visibility radius or frustum. This alone can cut downstream bandwidth by 80% in large-world games.

3. **Forgetting to acknowledge baselines in delta compression.** Teams implement delta snapshots but never implement the client-to-server ACK for which snapshot was received. The server picks an arbitrary baseline, often one the client never got.
   *Fix:* The client must echo back the latest snapshot tick it has successfully reconstructed, and the server must use only acknowledged ticks as baselines. This is non-negotiable for delta compression to work.

4. **Using floating-point state directly without quantization.** Floats transmit more precision than the game needs and more bytes than the wire can afford. They also introduce subtle cross-platform representation issues.
   *Fix:* Quantize all values to the minimum precision the game requires. Define min/max ranges upfront and document them alongside the serialization code. Test encoding/decoding round-trips for edge cases.

5. **Not testing packet loss.** The sync strategy looks correct on a perfect loopback connection and breaks badly over a real network.
   *Fix:* Add configurable artificial packet loss (5–20%), reordering, and latency to your local test environment from day one. Run all sync integration tests with loss enabled.

6. **Treating the local player's entity the same as remote entities.** The local player cannot wait for a server snapshot — that would feel like rubber-banding. Applying snapshot sync to the local player without prediction produces unplayable latency.
   *Fix:* The local player's entity is always an exception. Predict locally (L06), receive server corrections, reconcile. Remote entities use snapshots. These are fundamentally different pipelines.

7. **Sending unreliable inputs for actions that must not be lost.** A "fire" input dropped in transit means the player pressed fire and nothing happened — the worst feel in a shooter.
   *Fix:* Bundle the last N inputs in every packet so each input is effectively sent N times. For truly critical one-shot events (level-up, item use), send them on a reliable channel and handle deduplication with sequence numbers.

8. **Ignoring serialization versioning.** The client and server end up running slightly different code versions during a rolling update, and the field layout no longer matches.
   *Fix:* Include a protocol version handshake at connection time and reject mismatched clients. Keep a serialization changelog alongside the struct definitions.

---

## Terms Used

- **Input synchronization:** A sync strategy where clients send player commands (inputs) to the server, and the server simulates the outcome. Clients do not receive state snapshots for entities they simulate locally.

- **State synchronization:** The general practice of distributing the authoritative state of entities to all clients that need to render them.

- **Snapshot synchronization:** A sync strategy where the server periodically packages the complete or partial state of entities and sends it to clients.

- **Full snapshot:** A snapshot containing every field of every relevant entity, regardless of whether the field changed since the last update.

- **Delta snapshot:** A snapshot containing only the fields that changed since a known baseline snapshot.

- **Baseline:** A previously-sent full snapshot that both server and client agree the client has received. Used as the reference point for computing deltas.

- **Tick rate:** The frequency at which the authoritative server advances the simulation. Measured in Hz (ticks per second).

- **Send rate (update rate):** The frequency at which the server sends state updates to clients. Always ≤ tick rate.

- **Fixed simulation step:** Advancing the simulation by a fixed, predetermined duration each tick rather than a variable elapsed time. Required for determinism.

- **Serialization:** The process of converting in-memory game state (structs, objects) into a flat byte sequence suitable for transmission over a network.

- **Quantization:** Reducing a floating-point value to a smaller integer representation by defining a fixed range and precision. Reduces bytes-on-wire at the cost of some precision.

- **Field presence bitmask:** A bitmask in a delta packet where each bit indicates whether the corresponding field is included in the packet.

- **Input redundancy:** Bundling the last N tick inputs into each packet so that a dropped packet can be recovered from a subsequent packet's redundant copy.

- **Area-of-interest filtering (relevancy):** Server-side logic that determines which entities are relevant to a given client and omits irrelevant entities from that client's updates.

- **Eventual consistency:** The property that all replicas (clients) will converge to the correct state given sufficient time without further changes, even if they are temporarily stale or incorrect.

- **Baseline mismatch:** An error condition where a client applies a delta against a baseline it never correctly received, producing garbage state.

- **Baseline acknowledgement:** A message from client to server confirming which snapshot tick the client has successfully received and can use as a delta baseline.

- **Determinism:** The property of a simulation that produces identical output given identical input, regardless of when or on what hardware it runs. Required for input-sync strategies.

---

## Going Deeper

Before moving to the next rung, practice these exercises to solidify your grip on synchronization:

**Exercise 1 — Wire cost audit.** Take a game you play regularly (or any open-source game project) and estimate its theoretical downstream bandwidth per client using the techniques in this lesson. Count entities, estimate field sizes, look up or guess the send rate, and compute full-snapshot cost vs. delta cost. Then open the network profiler (if available) or use Wireshark and compare your estimate to reality.

**Exercise 2 — Implement the three representations.** Write a small standalone program (language does not matter) that defines a player entity struct, implements three serializers (raw input, full snapshot, delta snapshot against a hardcoded baseline), and prints the byte output of each. Feed the same entity state into all three and compare sizes.

**Exercise 3 — Simulate baseline mismatch.** In your delta implementation, artificially corrupt the client's baseline (change one field before applying a delta) and observe the result. Then implement a full-snapshot reset that repairs it. This hands-on experience with divergence is worth more than reading about it.

**Exercise 4 — Add quantization.** Extend your full-snapshot serializer to quantize position (1 cm precision over 1 km range) and rotation (0.1-degree precision). Compare the compressed size to the raw float version.

For deeper reading, Glenn Fiedler's "Game Networking" series (archived at gafferongames.com) remains the best freely-available treatment of these mechanics, covering the physics of packet loss, clock synchronization, and snapshot interpolation in rigorous but accessible depth. Valve's developer wiki entries on Source engine networking describe real-world delta compression at production scale. Unreal Engine's online documentation on the replication system shows how these concepts map to a commercial engine's APIs.

---

You now know what to put in those packets. But there is a player who needs to feel instant even though their inputs take 50–150 ms to reach the server and come back as authoritative state. The next rung answers that: how do you make the local player feel lag-free without lying to them about where they actually are? That is **L06 — Predicting the Local Player**, where client-side prediction goes from "nice idea" to "precise, correctable simulation running in parallel with the server."
