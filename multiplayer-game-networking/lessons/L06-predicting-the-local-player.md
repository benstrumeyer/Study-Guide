# L06 — Client-Side Prediction and Server Reconciliation

> **The world does not wait for permission**: apply every input immediately on the local machine, then quietly fix any mistakes when the server writes back.

**Tier:** Intermediate  ·  **Lesson handle:** Trace a single mispredicted move end to end: stamp inputs with sequence numbers, apply locally at once, and when the authoritative state arrives, snap to it and replay the still-pending inputs — then show where rubber-banding appears.

---

## Intuition

Imagine you are writing a letter to a friend who lives overseas. You want to know what they are going to say before their reply arrives, so you write both sides of the conversation in your head, act on your imagined reply, and carry on with your day. When the real letter arrives, you check whether your imagined reply matched. If it did, great — nothing changes. If it did not, you have to mentally rewind, re-read from where you went wrong, and catch your internal model up to reality.

That is exactly what client-side prediction does for a player's own character.

Without prediction, every time you press a key you would have to wait a full round-trip — your input travels to the server, the server ticks, the result travels back — before your character moves. At 80 ms of round-trip latency that is less than a tenth of a second, which sounds small, but it makes controls feel thick and unresponsive. Competitive players feel latency differences at around 20–30 ms. An 80 ms delay on your own character is effectively unplayable for any game that demands quick reactions.

With prediction, you treat your local simulation as a rough draft. The authoritative server is the final editor. Every input you send is also applied locally at the moment you send it, so movement feels instant. The server processes the same input (usually a few frames later, after it arrives over the network), produces its authoritative result, and sends that result back. Your client compares the authoritative state to what it predicted. If they match, wonderful. If they do not — maybe a collision happened on the server that your client missed, or another player pushed you — you correct silently and re-simulate any inputs that have not yet been acknowledged.

Done well, prediction is invisible. Done badly, it produces the symptom everyone has seen: rubber-banding, where your character snaps backward or lurches in an unexpected direction. Understanding why rubber-banding happens — and how to eliminate it — is the whole point of this lesson.

---

## What's Actually Happening

### The timeline of a single input

Picture three actors: your keyboard, your client, and the server. They live on separate clocks and are connected by a pipe that takes some time to traverse in each direction.

At frame F on your client, you press "move forward." Five things happen, nearly simultaneously from your perspective:

1. Your client records the input in a **pending-input buffer** tagged with a **sequence number** — call it seq=42.
2. Your client applies that input to the local game state right now, at frame F. Your character steps forward.
3. Your client sends a packet to the server containing: seq=42, timestamp, and the exact input (move forward, held for this fraction of a second).
4. Some frames pass. Nothing special happens locally — you keep pressing keys, each one gets a new sequence number and is applied locally.
5. About half a round-trip later, the server receives seq=42. It validates it (is this input physically plausible? is it too old to matter?) and applies it to the authoritative simulation. It then sends back a snapshot containing: seq_ack=42 (the last input it processed for you), your authoritative position, velocity, and health.

When your client receives that snapshot, you are now at frame F+delta, where delta is the round-trip time in frames. The snapshot describes where you were when the server processed seq=42. You must now figure out where you should be right now given that past truth, because you have sent — and applied locally — inputs 43, 44, 45, 46… up to whatever the current sequence number is.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>C: apply input seq=42 locally, frame F
    C->>S: send input seq=42
    Note over C: frames continue, seq 43-46 applied locally
    S->>S: receive seq=42, validate, simulate
    S->>C: state update, seq_ack=42, authoritative position
    C->>C: discard seq<=42, snap to authoritative state
    C->>C: replay seq 43-46 on top of the snapshot
```
*The client keeps predicting ahead while the seq_ack is in flight, then replays only the inputs the server has not yet acknowledged.*

### The pending-input buffer in detail

The pending-input buffer is a simple ordered list of every input you have sent but not yet had acknowledged by the server. In pseudocode it looks like this:

```
// Each entry in the buffer
struct PendingInput {
    int    seq;         // monotonically increasing
    float  dt;          // frame duration this input was sampled over
    Input  data;        // keys, mouse delta, etc.
    State  predictedState; // what we thought the world looked like after applying this input
}

List<PendingInput> pendingInputs;
```

Each frame you:
1. Sample the input device.
2. Assign the next sequence number.
3. Apply the input to your local state, producing a new predicted state.
4. Store `{ seq, dt, data, predictedState }` in the buffer.
5. Send the input (with seq and dt) to the server.

The `predictedState` field is what you predicted the world would look like after this input was fully processed. You keep it around specifically for reconciliation.

### Reconciliation: what happens when the server writes back

When a snapshot arrives tagged with `seq_ack=42`, your client knows: "The server has processed all of my inputs up to and including seq=42. The authoritative state it is reporting is the truth for that moment."

The reconciliation algorithm:

1. **Discard** all pending-input buffer entries with seq ≤ 42. The server has already acknowledged them. You do not need them anymore.
2. **Snap** your simulation state to the authoritative state contained in the snapshot. Do not blend or interpolate — literally overwrite your position, velocity, and other authoritative fields with the server's values.
3. **Replay** every remaining entry in the pending-input buffer (seq 43, 44, 45, 46…) in order, re-running the physics step for each one using the same `dt` and input data that was originally used.
4. The result of the last replay step is your new predicted state for "right now."

If everything went perfectly — no collisions the server saw that you missed, no other player interference, identical physics — the replayed state after step 3 will exactly match what you were already showing on screen. The snap is invisible because the correction is zero.

If something differed — the server applied a force you did not predict, you walked into a wall your client had not yet loaded, or floating-point rounding diverged — the replayed state will differ from what you were showing. That difference is a **misprediction**. The correction is applied, and your character appears to jump or snap.

### Why mispredictions happen

Mispredictions are almost always caused by one of these:

**Missing information.** Your client does not know about the other player who shoved you because that event packet has not arrived yet. The server did; you did not.

**Divergent physics.** If your client and server run physics at slightly different rates, or use floating-point in subtly different ways, determinism breaks down. After many frames, tiny errors accumulate into visible corrections.

**Server-side events.** Damage, knockback, forced teleports, speed changes — anything the server applies to you that your client cannot anticipate produces a misprediction on the next reconciliation.

**Lag in your own input pipeline.** If you apply input to the local state in one place but the buffer records it slightly differently, the replay will not reproduce the original result.

**Missing or wrong input.** Network reorder or drop can cause the server to process inputs in a different order or skip one. Most servers handle this with a merge/extrapolation strategy, but the authoritative state it sends back will reflect whatever it actually did.

### Rubber-banding: the visible artifact of blunt correction

Rubber-banding is what happens when the correction in step 2 above is large and you snap immediately to the authoritative position without any smoothing. Your character teleports backward (or sideways, or forward) and then the replay pulls it to where it should be — but the player already saw the snap.

The name comes from the feeling: you run forward, and then a rubber band attached to your starting position snaps you back.

It is tempting to blame rubber-banding purely on high latency, but that is only half the story. High latency makes mispredictions larger. But even at moderate latency, bad prediction (not accounting for a common physics interaction) or aggressive correction (no error smoothing) produces rubber-banding.

The other cause of rubber-banding is server-side anti-cheat that deliberately corrects clients who appear to be moving faster than physically possible. If a cheater is sending modified inputs, the server rejects them and sends back a corrected position. The correction appears as rubber-banding to the cheater. For legitimate players, if the anti-cheat is too aggressive or the thresholds are wrong, legitimate fast movement (e.g., slide-jumping, rocket jumps, abilities that grant velocity) gets incorrectly detected and corrected, producing rubber-banding for innocent players.

### Prediction-error smoothing

Instead of snapping immediately to the corrected position, most production games blend the correction over a short window — typically between 100 ms and 300 ms. There are two common approaches:

**Position smoothing (visual layer only).** Keep two representations: the simulation position (authoritative + replayed) and the rendered position. After a correction, move the rendered position toward the simulation position at some fixed speed or with exponential decay. The simulation is always correct; only the camera follows with a slight lag. This is the simplest and most common approach.

**State blending.** Interpolate the entire predicted state toward the corrected-and-replayed state. More complex, but works for velocity and rotation too, not just position.

The danger of smoothing is that it can make the game feel sluggish if the smoothing window is too long, or can leave the visual character noticeably out of sync with hitboxes if the simulation and render positions diverge. For shooter games, hitboxes must match the visual character closely enough that shots feel fair. A smoothing window over about 150 ms starts to introduce visible desynchronization between the character the player aims at and the hitbox the server uses for hit detection.

A common pattern in production: use a small threshold. If the misprediction error is below, say, 5 cm, smooth it out. If it is larger, snap immediately. The rationale: small errors are likely physics drift and can be hidden; large errors mean something real happened on the server (you got hit, you were blocked) and smoothing would look worse than snapping.

### Input buffering on the server

The server is not passively waiting. It runs at its own tick rate — typically 20 Hz to 128 Hz depending on the game — and processes inputs from all clients each tick. Because inputs arrive over a network that has variable delay, the server needs to handle inputs that arrive:

- **On time**: process normally.
- **Early** (the client is running ahead of the server's expectation of this client): buffer them until the right tick.
- **Late** (the input's timestamp predates the current server tick): either apply with a late penalty, extrapolate, or discard, depending on game design.

Most competitive games run a server-side input buffer of 1–3 ticks. If the client's input arrives within that window, it gets processed without penalty. Outside that window, the server either rolls forward (applies input late) or extrapolates the player's state.

How the server handles late or missing inputs directly affects what authoritative state it sends back, which in turn determines how often and how severely clients mispredicted.

### The sequence number as the synchronization anchor

The sequence number is the key that unlocks reconciliation. Without it, the client cannot know which pending inputs the server has processed. It would have to guess based on timestamps, which is unreliable.

With sequence numbers:
- The client sends seq with every input.
- The server echoes `seq_ack` (the highest seq it has processed) in every state update.
- The client uses `seq_ack` to know exactly which pending inputs are now stale.

One subtlety: the server might process multiple inputs per state update (e.g., if the client sends 30 inputs per second and the server ticks at 20 Hz, the server processes 1–2 inputs per tick). The `seq_ack` only needs to carry the highest processed sequence number; the client infers that everything below it is also acknowledged.

Sequence numbers should be unsigned integers that wrap around. A 16-bit sequence number wraps at 65535. A 32-bit number is large enough that wrapping is not a practical concern in a single session.

### When prediction should be skipped

Not everything should be predicted. Prediction is appropriate for:
- The local player's position, velocity, and rotation
- The local player's ability cooldowns and resource counts (with server authority on actual use)
- Simple projectiles fired by the local player

Prediction is inappropriate or risky for:
- Other players (handled by interpolation, covered in L07)
- Items, pickups, and shared resources (too much conflict risk — let the server decide and accept the latency)
- Physics objects that interact with other players (divergence is almost guaranteed)
- Abilities with complex server-side logic (damage, status effects, interrupts)

The rule of thumb: predict things that are entirely under the local player's control and that follow deterministic physics. Defer to the server for anything that depends on information the client does not have.

---

## The Workflow (copy this)

Here is the complete client-side prediction and reconciliation loop you implement once and re-use for every tick:

**Each client frame:**

1. Sample inputs (keyboard, mouse, gamepad).
2. Increment the local sequence counter: `seq++`.
3. Run the physics step: apply the input to the current predicted state, producing a new predicted state. This might mean calling your movement function, your jump logic, your collision resolver — whatever constitutes a simulation step.
4. Store `{ seq, dt, inputData, newPredictedState }` in the pending-input buffer (append to end).
5. Send a packet to the server: `{ seq, dt, inputData }`. (You do not send the predicted state — the server does not care what you predicted.)
6. Render from the current predicted state.

**When a state-update packet arrives from the server (may happen mid-frame or between frames):**

1. Read `seq_ack` from the packet.
2. Remove all entries from the pending-input buffer where `entry.seq <= seq_ack`.
3. Read the authoritative state from the packet (position, velocity, health, etc.).
4. Overwrite your simulation state with the authoritative values.
5. Replay every remaining pending-input buffer entry in order: for each entry, run the same physics step you ran originally, using `entry.dt` and `entry.inputData`.
6. After replaying all pending inputs, your simulation state is your best prediction of "now."
7. Check the error between your pre-correction predicted position and the post-correction position.
   - If error < threshold: smoothly blend the visual position toward the simulation position over N frames.
   - If error >= threshold: snap the visual position to the simulation position immediately (or snap and play a visual effect to mask it).

**Capacity management:**

- Cap the pending-input buffer at some maximum (e.g., 120 entries at 60 Hz client = 2 seconds of inputs). If the server has not acknowledged inputs older than 2 seconds, something is deeply wrong with the connection; discard the oldest entries.
- Use a ring buffer or deque rather than a plain list for efficient front-removal.

---

## Produce the Artifact

Work through the lesson handle step by step. You should be able to narrate this without notes before moving to L07.

**Setup:**

Imagine a top-down 2D game with simple WASD movement. The server ticks at 20 Hz (once every 50 ms). The client runs at 60 Hz. Round-trip latency is 100 ms, so the server processes your input about 50 ms after you send it, and you receive the acknowledgment about 50 ms after that — roughly 100 ms total, or about 6 client frames.

**Step 1: Stamping inputs with sequence numbers.**

You press W at client frame 100. You assign seq=100 and apply the step locally: your character moves from (0, 0) to (0, 1). You store `{ seq=100, dt=0.0167s, inputData=W, predictedState=(0,1) }` in the buffer and send it.

Frames 101 through 105 pass. You hold W each frame. The buffer now contains entries 100–105. Your predicted position is (0, 6).

**Step 2: The server receives seq=100 (and probably 101–103 by now).**

The server processes seq=100 at its tick. But on the server, there is a wall at y=3 that your client did not know about (it arrived in the level-data update packet that is still in flight). The server moves your character from (0, 0) toward (0, 1) but stops at (0, 3) — it hit the wall. The server sends back: `{ seq_ack=103, authoritativeState=(0, 3) }`.

**Step 3: Reconciliation on the client.**

Your client receives this packet at frame 106 (roughly). You:
1. Remove buffer entries 100, 101, 102, 103 (seq ≤ 103). Remaining buffer: entries 104 and 105.
2. Snap simulation state to (0, 3).
3. Replay entry 104 (W key, dt=0.0167s): the client-side physics now knows about the wall (that level-data packet has arrived by now), so the step resolves to (0, 3) — still stuck against the wall.
4. Replay entry 105 (W key, dt=0.0167s): same result, (0, 3).
5. Post-replay simulation position: (0, 3).

Your predicted position before reconciliation was (0, 6). Your post-reconciliation position is (0, 3). The error is 3 units — quite large.

**Step 4: Where rubber-banding appears.**

If you snap immediately: the player sees their character teleport from (0, 6) back to (0, 3). That is rubber-banding. The character had run forward and then snapped back.

If you smooth: over the next 6 frames, the rendered character glides from (0, 6) toward (0, 3). The player sees a slight backward drift rather than a snap. This is still a misprediction, but it is less jarring.

The root cause was not bad prediction technique — it was missing information (the wall). The fix for this specific case is to ensure level geometry is loaded before the player can interact with it, not to change the prediction algorithm.

**Step 5: Tracing the still-pending inputs.**

After reconciliation at frame 106, the buffer still has entry 106 (the new input sampled at frame 106) being added to it right now. The server has not yet seen anything past seq=103. Inputs 104, 105, and 106 are pending. The replay in step 3 above applies them all, so the client's current predicted state already incorporates those unacknowledged inputs. When the server eventually acknowledges 104, 105, and 106 (via the next state update), reconciliation will run again — but this time the predicted and authoritative states should match (both are stuck at the wall), so no visible correction happens.

**Self-check questions:**
- What would happen if you forgot to replay pending inputs after snapping to the authoritative state?
- What sequence number should you use if the client briefly has no inputs this frame (player is idle)?
- If the server sends state updates every 50 ms but the client runs at 60 Hz, how many pending inputs does the client typically hold in the buffer at any moment?

---

## Pitfalls

**1. Not keeping the predicted state per buffer entry.**

Some implementations store only the input and replay the entire buffer from a stored base state each time a reconciliation packet arrives. This works but becomes expensive as latency increases — replaying 120 frames of physics every 50 ms adds up.

*Fix:* Store the predicted state per entry. During reconciliation, you only need to replay the pending inputs that remain after discarding acknowledged ones. Keep the replay window small by acknowledging inputs frequently.

**2. Replaying at the wrong delta time.**

During reconciliation replay, some code accidentally uses the current frame's `dt` instead of the original `dt` stored with each pending input. This means the replay does not reproduce the original physics step, causing divergence even when there was no server-side correction.

*Fix:* Always replay each pending input using the `dt` that was recorded when that input was originally applied, not the current frame's `dt`.

**3. Applying prediction to things that should not be predicted.**

A common beginner mistake: predicting the pickup of an item (gold coin, health pack, ammo) before the server confirms it. If two players race for the same item, one client predicts a pickup, shows the resource increase, and then the server says the other player got it. The correction looks like resources being removed from the player — which feels like a bug.

*Fix:* Do not predict shared or contested resources. Show them as "pending" until the server confirms, or simply do not predict them at all and accept the ~100 ms delay on pickups.

**4. Not capping the pending-input buffer.**

In the event of a severely degraded connection, the buffer can grow unbounded. This means each reconciliation replays thousands of inputs, which takes significant CPU time and can cause the game to stutter.

*Fix:* Cap the buffer at a reasonable maximum — 1–2 seconds of inputs. If the buffer is full, drop the oldest unacknowledged entries and accept that reconciliation will be imperfect for that window.

**5. Snapping when you should smooth — and smoothing when you should snap.**

Smoothing all corrections hides physics drift nicely, but it also hides real gameplay events (you got hit, you teleported). Players feel cheated if they are obviously flung backward but the smooth correction makes it look like they drifted backward over half a second.

*Fix:* Use a threshold. Small errors (sub-centimeter in a human-scale game, sub-unit in whatever your coordinate system uses) get smoothed. Large errors snap. Tune the threshold based on playtest feedback.

**6. Forgetting to send inputs when the player is idle.**

Some implementations stop sending input packets when no keys are pressed. This seems efficient, but it means the server stops getting `seq` increments, and its `seq_ack` values stagnate. When you press a key again and the server sends a new `seq_ack`, the client may discard too many pending inputs because the acknowledged range jumped unexpectedly.

*Fix:* Either send "no-op" inputs every frame (input packet with zero movement), or use a different mechanism (timestamp ranges) to track acknowledgment. Sending no-ops is simpler and ensures the server's clock of your inputs keeps ticking.

**7. Conflating simulation state and render state.**

If you smooth corrections by moving the visual representation, make sure hitboxes, collision, and game logic use the simulation position, not the visual position. Players will aim at the visual character; if the hitbox is at the simulation position (meters away during a large correction), shots that look like hits will miss on the server.

*Fix:* Keep visual smoothing as a pure rendering concern. Game logic always uses simulation state. Tune the smoothing window to keep visual and simulation positions close enough that the discrepancy is imperceptible.

**8. Using wall-clock time instead of frame delta time for replays.**

If you try to replay pending inputs by querying the system clock rather than the stored `dt`, you will get different results if replays happen at different times. Physics replay must be deterministic: same input, same `dt`, same result.

*Fix:* Store `dt` with each pending input and use it verbatim during replay.

---

## Terms Used

- **Client-side prediction**: Applying the local player's inputs to the local simulation immediately, without waiting for server confirmation, to eliminate the feel of input latency.

- **Server reconciliation**: The process of correcting the client's predicted state when the authoritative server state arrives and differs from what was predicted.

- **Input sequence number (seq)**: A monotonically increasing integer assigned to each input packet. Used by the server to acknowledge which inputs it has processed, and by the client to know which pending inputs are still outstanding.

- **Pending-input buffer**: A client-side ordered list of inputs that have been sent to the server but not yet acknowledged. Used to replay inputs during reconciliation.

- **Replay / re-simulation**: Running the physics step again for each pending input, in order, on top of the freshly received authoritative state, to produce an up-to-date predicted state.

- **Misprediction**: A situation where the client's predicted state after replay differs from what was being shown before reconciliation, indicating the server applied a different result than the client predicted.

- **Authoritative state**: The server's definitive version of game state. In a server-authoritative architecture, the server always wins when its state conflicts with a client's prediction.

- **Authoritative correction**: The act of overwriting the local predicted state with the server's authoritative state as part of reconciliation.

- **Rubber-banding**: The visible symptom of a large, unsmoothed misprediction correction — the player's character appears to snap or teleport, often backward, when the server's authoritative state is applied.

- **Prediction-error smoothing**: A technique for hiding small corrections by blending the visual position toward the corrected simulation position over several frames, rather than snapping immediately.

- **seq_ack**: The highest sequence number the server has processed for a given client, echoed in state updates so the client knows which pending inputs to discard.

- **Snapshot**: A server-sent packet containing authoritative game state for a specific point in time, typically including `seq_ack` for the receiving client.

- **Deterministic physics**: A physics simulation that produces exactly the same result given the same initial state, input, and delta time — a prerequisite for reliable replay.

- **Input buffer (server-side)**: A small queue of recent client inputs the server holds to handle minor jitter, ensuring inputs that arrive slightly out of order or slightly late can still be processed at the right tick.

- **No-op input**: An input packet containing zero movement or neutral input, sent to keep the sequence counter and acknowledgment pipeline alive even when the player is idle.

---

## Going Deeper

**Practice exercises before moving on:**

1. Implement the pending-input buffer, reconciliation loop, and replay for a simple 2D or 3D character controller in whatever environment you have available. Even a local loopback test with an artificial 100 ms delay is enough to see the system working.

2. Deliberately break determinism: change the physics step on the client slightly (add a tiny random nudge). Watch the corrections accumulate. Then remove the nudge and watch reconciliation become invisible again. This builds intuition for why deterministic physics matters.

3. Introduce a simulated wall on the server that the client does not know about. Watch rubber-banding occur. Then add error smoothing and watch it become subtle. Tune the threshold until the difference between "smoothed out" and "teleport corrected" feels natural.

4. Read about how specific games handle this. Valve's 2001 paper "Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization" (available publicly) is the canonical reference. It covers prediction, reconciliation, and lag compensation in Source Engine games. Gabriel Gambetta's blog series "Fast-Paced Multiplayer" walks through the same ideas with interactive browser demos — highly recommended for visual learners.

5. Look at how Overwatch's ECS and tick-rate design interacts with prediction. Blizzard's GDC 2017 talk "Overwatch Gameplay Architecture and Netcode" covers their approach to deterministic simulation at scale. It is dense but rewarding.

**Bridging to L07:**

You have now mastered predicting the local player. The local player is special: you have the inputs, you can replay them, and you have the server's authoritative snapshots to anchor every correction. Other players are a fundamentally different problem. You do not have their inputs. You cannot predict what they will do. And you cannot replay anything for them.

The classic solution is **interpolation**: instead of showing other players at the server-authoritative position right now, you render them slightly in the past — typically one or two snapshot intervals behind the latest data — and smoothly interpolate between the positions contained in consecutive snapshots. This introduces a small, fixed visual delay for other players, but eliminates jitter and avoids the need for prediction at all. L07 will show you how to build the snapshot buffer that makes this possible, why the interpolation delay is a deliberate and controllable design parameter, and how that delay interacts with hit registration (lag compensation) in games where you shoot at other players.
