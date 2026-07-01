# L07 — Entity Interpolation and Extrapolation

> **Two clocks, one screen**: your predicted self lives in the present while every other player you see is a ghost from the recent past — and that split is not a bug, it is the design.

**Tier:** Advanced  ·  **Lesson handle:** Diagram a client buffering snapshots and rendering remote players a fixed delay in the past, then show on the same timeline why the local predicted self and the interpolated others occupy different moments in time.

---

## Intuition

Picture a live sports broadcast. The camera captures the action, the signal travels through a chain of encoders, satellites, and cables, and the image appears on your screen. Even for a "live" feed, there is always a buffer — a few seconds of delay that the broadcaster introduces deliberately to absorb the irregular timing of the signal and guarantee smooth playback. If they tried to show every frame the instant it arrived, the screen would stutter whenever a packet was late. The buffer is not a flaw; it is the mechanism that makes smooth video possible.

Entity interpolation is exactly that buffer, applied to game state instead of video frames.

The server sends a new snapshot of the world — the positions and states of every player — roughly once per tick. In a competitive game running at 20 server ticks per second, that is one snapshot every 50 milliseconds. Your monitor refreshes at 60, 144, or 240 times per second. Those two rates are unrelated, and snapshots arrive with irregular timing on top of that. If your renderer tried to jump directly from snapshot to snapshot, remote players would visibly snap and stutter at 20 times per second no matter how fast your frame rate was.

The solution is to buffer several snapshots and then render remote players from a point slightly in the past — always between two known snapshots — so you can smoothly interpolate between them. The price you pay is that remote players are always slightly behind real time. On most networks, that offset is 50 to 150 milliseconds. That sounds small, but it has real consequences for shooting and collision that we will explore in detail.

Now pair that picture with what you learned in L06. Your own character does not use this buffer at all. You apply inputs immediately and simulate your own physics locally, so you exist at approximately "now." The result is two distinct timelines running simultaneously on the same screen: your predicted self in the present, and everyone else rendered from the past. Understanding why those timelines must be different — and what breaks if you try to collapse them — is the entire intellectual payload of this lesson.

---

## What's Actually Happening

### Snapshots and Why They Arrive Unevenly

The server runs a fixed-rate simulation loop. Every tick it reads all queued inputs, advances physics, resolves collisions, and then broadcasts a snapshot of the resulting world state. In principle, snapshots should arrive at the client with perfectly regular spacing.

In practice they do not, for two reasons. First, the network does not guarantee uniform delivery timing. A packet sent every 50ms might arrive at 52ms, then 47ms, then 61ms, then 43ms — that irregular spread is called jitter, and it is unavoidable on real networks. Second, packets can arrive out of order or not at all, requiring the client to either drop the late arrival or reorder its buffer.

If you rendered directly from each snapshot the moment it arrived, the effective frame rate of remote entities would vary frame to frame in proportion to jitter. At 20 ticks per second with 10ms of jitter, entities would lurch noticeably with every update.

### The Snapshot Buffer

The fix is a time-stamped ring buffer. Every incoming snapshot is tagged with the server time at which it was generated (not the time it arrived) and inserted into the buffer in order. The client then maintains a render cursor — a timestamp that advances in lockstep with wall clock time, but is offset backward by the interpolation delay.

At each rendered frame, instead of asking "what is the latest snapshot?" the renderer asks "what was the world state at time `T_render = now - delay`?" The buffer finds the two snapshots that bracket that query time — one before it, one after it — and linearly interpolates between them. As long as the buffer is deep enough and the delay is long enough, there will always be two snapshots available, and the interpolated state will be smooth regardless of how jittery the underlying arrival pattern was.

Here is the essential pseudocode for a minimal buffer:

```
// Called when a new snapshot packet arrives
function on_snapshot_received(server_time, world_state):
    buffer.insert_sorted(server_time, world_state)
    buffer.drop_older_than(render_cursor - margin)

// Called every render frame
function get_interpolated_state(entity_id):
    target_time = wall_clock_now() - interpolation_delay
    A, B = buffer.find_bracketing_snapshots(target_time)

    if A and B:
        alpha = (target_time - A.time) / (B.time - A.time)
        return lerp(A.state[entity_id], B.state[entity_id], alpha)

    if only A exists (no B yet):
        // extrapolate — covered below
        return extrapolate(A, target_time)

    // no data at all — freeze
    return last_known_state[entity_id]
```

The buffer itself is usually a deque or ring of fixed maximum size — you only need to keep the last two to four seconds of snapshots, and in practice the working set is just two or three frames at any time.

### Choosing the Interpolation Delay

The interpolation delay must be large enough that the buffer almost never runs dry, but small enough that remote players do not feel detached from reality.

A useful heuristic: measure the rolling standard deviation of inter-arrival intervals on the client, and set the delay to at least two to three server tick durations above the jitter baseline. At 50ms tick intervals with 15ms of jitter one standard deviation, a delay of 100ms gives comfortable margin. At 50ms ticks with 30ms jitter, you might need 150ms.

Common values in shipped games:

- **Competitive shooters (20 Hz servers):** 50–100ms delay. This is tight; bursts of packet loss may force brief extrapolation.
- **Casual or co-op games (10–20 Hz):** 100–200ms. Smooth and stable, and the audience cares less about the latency gap.
- **Source engine default:** 100ms (`cl_interp 0.1`), requiring at least two snapshots ahead of the render point (`cl_interp_ratio 2`). These two variables are the reason Source's network model was written about so extensively.

Some engines implement adaptive buffering: they watch the buffer depth and shrink the delay when the buffer is consistently full (good network conditions) and expand it when the buffer runs low (degrading conditions). Adaptive buffering reduces latency in favorable conditions but can cause subtle rendering rhythm changes as the delay shifts.

### The Two Timelines in Detail

This is the conceptual centerpiece of the lesson, and it is worth slowing down here.

**Timeline A — The local player, living in the predicted present**

You learned in L06 that client-side prediction means your inputs are applied immediately to a local simulation. When you press W, your character starts moving right now, without waiting for the server to confirm. Your local render shows your character at approximately `now`, modulo a few milliseconds of processing.

The server is running the same simulation with a slight lag. When its authoritative state arrives and disagrees with your prediction, you reconcile silently. The net result: for all practical purposes, you see yourself at the present moment.

**Timeline B — Remote players, rendered in the interpolated past**

Remote players are rendered at `now - interpolation_delay`. On a 100ms delay they are displayed at the position they were in 100ms ago. There is nothing you can do about this: you do not have their present-moment position, because the server snapshot containing it has not arrived yet. The interpolation delay is the minimum window you need to guarantee two snapshots are in hand.

**The gap between the timelines**

Suppose your ping to the server is 50ms each way (100ms round trip) and your interpolation delay is 100ms. When you pull a trigger, here is what happens:

1. Your input fires at time T. Your client sends it to the server.
2. The server receives it at roughly T + 50ms and processes it.
3. The server responds with a hit confirmation at T + 100ms (round trip).
4. The enemy player you were aiming at was rendered on your screen at T - 100ms (interpolation delay).

So there is a 200ms gap between where the enemy appeared on your screen when you fired and where they were when the server processed your shot. Without any compensation, bullets that look on-target will miss because the server sees the enemy 200ms ahead of where you were aiming.

This gap is why lag compensation exists, and you will study it in detail in L08. For now, the key insight is: the two-timeline architecture is not a mistake. It is the correct tradeoff for smooth rendering, and its side effects are managed at the server rather than by eliminating the gap.

### Why You Cannot Just Predict Remote Players

The natural question is: if prediction works so well for the local player, why not predict remote players too? Eliminate the delay, run them at the present, and be done with it.

The reason comes down to information. For your own character, you have perfect information about your inputs the moment you generate them. Your local simulation can reproduce your exact trajectory because it has the same inputs as the authoritative server.

For remote players, you have no input data until a snapshot arrives. You know where they were. You do not know what they pressed after the last snapshot. Any forward projection is a guess based on their last known velocity — dead reckoning — and it breaks the moment they change direction, stop, or jump.

When a misprediction of a remote player is corrected, the entity visibly snaps or blurs to its true position. There is nowhere to hide that correction the way you hide self-prediction corrections behind animation blending and the fact that the player is focused on their own hands, not their feet. For enemies and teammates the player is actively watching, a snap is disorienting.

Interpolation trades temporal delay for visual smoothness. For entities you do not control, that is unambiguously the right tradeoff.

### What Happens When the Buffer Runs Dry: Extrapolation and Dead Reckoning

Even with a sensible interpolation delay, the buffer can sometimes run dry — a burst of packet loss, a temporary route change, a spike in jitter. You are at render time T and there is no snapshot ahead of T in the buffer. You have two choices: freeze or extrapolate.

**Freezing** is safe. You hold the entity at its last known position. It looks like a lag spike — a brief stutter — which is accurate, because that is exactly what happened. For short gaps (one or two missing snapshots) freezing is often the right call, because the gap will self-heal as soon as the next snapshot arrives.

**Extrapolation** means projecting forward from the last known state using the entity's velocity and possibly acceleration:

```
dt = target_render_time - last_snapshot.time
extrapolated_pos = last_snapshot.pos + last_snapshot.velocity * dt
```

This is called dead reckoning, borrowed from navigation. A ship's navigator without GPS can estimate position by integrating known heading and speed forward in time. It works until the ship turns.

Extrapolation can cover gaps of 50–100ms reasonably well for entities that are moving in straight lines. It fails badly for entities that stop, turn sharply, or jump — the extrapolated ghost will drift away from the true position and then snap back when the next snapshot arrives. This snap is more jarring than a freeze, because the entity visibly moved somewhere wrong before correcting.

Most production implementations extrapolate for no more than one or two missed snapshots and freeze after that, because the inaccuracy of dead reckoning compounds rapidly.

### Overshoot and Convergence Blending

When a real snapshot arrives after a period of extrapolation, the entity's extrapolated position may be far from its actual position. Snapping instantly is a teleport. Instead, you blend.

Convergence blending (also called smoothing or error correction) is the process of steering from the stale extrapolated position toward the authoritative position over a short window, typically 100–200ms:

```
blend_timer = 0
correction_start = current_extrapolated_pos
correction_target = true_pos_from_snapshot

// each frame:
blend_timer += delta_time
t = clamp(blend_timer / blend_duration, 0, 1)
rendered_pos = lerp(correction_start, correction_target, t)
```

This is structurally identical to the reconciliation blending you learned in L06 for self-prediction, just applied to a different entity. The blend duration is a tuning parameter: too short and the correction is still visibly abrupt; too long and the entity looks sluggish to catch up after network hiccups.

Some engines use ease curves (smooth-step, cubic) rather than linear lerp for the blend to make the convergence look more natural — the entity glides into position rather than advancing at constant speed.

### Rotation: Why You Need Slerp, Not Lerp

Linear interpolation of Euler angles (raw yaw/pitch/roll values) produces the wrong result for rotation. If an entity turns 180 degrees between two snapshots, lerping the angles at alpha=0.5 might give you 90 degrees or might give you a wild artifact depending on how the angles wrap. Lerping components of a rotation matrix is even worse — you get shear and scale distortion.

The correct tool is slerp — spherical linear interpolation — applied to quaternions. Slerp maintains constant angular velocity along the shortest arc between two orientations, which is exactly what smooth rotation looks like:

```
rendered_rotation = slerp(A.rotation_quat, B.rotation_quat, alpha)
```

All mainstream game engines expose quaternion slerp as a built-in. In Unity it is `Quaternion.Slerp`. In Unreal it is `FQuat::Slerp`. In Godot it is `Quaternion.slerp`. The details differ but the operation is the same everywhere.

### Render Time vs Simulation Time: The Architecture

In a well-structured multiplayer client, the simulation system and the rendering system operate on separate clocks:

- **Simulation time** drives your local physics and prediction. It advances at the server tick rate and is the clock used to replay unconfirmed inputs during reconciliation. It should be as close to the server's authoritative clock as your round-trip measurement allows.
- **Render time** is simply `wall_clock_now - interpolation_delay`. It advances at the display refresh rate, completely decoupled from tick rate.

Remote entity queries always use render time. Local entity queries (for your own character) use simulation time. This decoupling is what allows the two timelines to coexist without confusion.

The rendering layer should never directly index into the snapshot buffer using wall clock now. It should always pass render time. This is such a common source of bugs that it is worth stating as a rule: if you are in a render function and you touch the snapshot buffer, double-check that you subtracted the interpolation delay.

### Clock Synchronization

For render time and interpolation to work correctly, the server timestamps embedded in snapshots must be translatable to the client's local clock. This requires clock synchronization at connection time.

The standard approach is analogous to the Network Time Protocol. The client sends a timestamp to the server, the server echoes it back with a server timestamp, and the client measures the round-trip time. Assuming symmetric latency:

```
one_way_latency = (arrival_time - send_time) / 2
server_now_in_client_time = server_echo_time + one_way_latency
clock_offset = server_now_in_client_time - client_local_time
```

With this offset, the client can convert any server timestamp to local time. The measurement should be repeated periodically and filtered (median of several samples) to account for jitter. Without accurate clock sync, the interpolation alpha can be wildly wrong — you might be interpolating between snapshots that are far apart in time as if they were adjacent, producing stuttery or smeared motion.

### Engine-Specific Notes

**Unity (Netcode for GameObjects, FishNet, Mirror):**
NGO's `NetworkTransform` component handles snapshot buffering internally. FishNet's `NetworkTransform` exposes buffer size and interpolation settings per-object. Mirror's newer network transforms support interpolation with configurable delay. In all cases you can observe the buffer depth via debug visualizations in editor mode. The core academic model is identical to what this lesson describes; the engine wraps it in inspector-configurable components.

**Unreal Engine:**
Unreal handles remote proxy smoothing inside `UCharacterMovementComponent`. The component maintains separate smooth position and smooth rotation for the proxy, blending toward the replicated position over time. Key CVars include `p.NetEnableMoveSmoothingThreshold` and component properties like `NetworkSimulatedSmoothNetUpdateTime`. The proxy path is distinct from the locally-controlled path, which is exactly the two-timeline model — locally controlled characters use prediction, remote proxies use smooth blending of replicated state.

**Godot 4:**
Godot's `MultiplayerSynchronizer` synchronizes named properties at a configurable interval. For smooth remote entity rendering, the community pattern is to track a buffer of recent `(tick, state)` pairs in `_physics_process` and sample from it at a delayed render time in `_process`. The physics/render separation in Godot's process model maps naturally onto the simulation/render-time separation this lesson describes.

**Source Engine (historical reference):**
Valve's 2001 Gamasutra article "Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization" remains the clearest public description of entity interpolation as applied to a shipped game. Source exposes `cl_interp` (the delay in seconds) and `cl_interp_ratio` (minimum snapshots ahead of render point). The system is widely analyzed and worth reading as a concrete reference even though the engine itself is old.

---

## The Workflow (copy this)

Follow this sequence when implementing entity interpolation from scratch:

1. **Establish clock sync at connection.** Measure round-trip time, compute clock offset, apply it to all incoming server timestamps. Verify by logging raw server timestamps and locally-translated timestamps side by side — they should advance in lockstep.

2. **Build the snapshot buffer.** Create a sorted collection keyed by server timestamp. Add snapshots as they arrive. Implement `get_state_at(render_time)` that returns an interpolated state by finding the two bracketing snapshots.

3. **Compute render time every frame.** `render_time = wall_clock_now() - interpolation_delay`. Pass this to the snapshot buffer query, never raw wall clock.

4. **Implement lerp for position, slerp for rotation.** Test with a fast-rotating object; linear angle interpolation will show artifacts that slerp eliminates.

5. **Implement the extrapolation fallback.** When `get_state_at` has no forward snapshot, project from the latest snapshot using the entity's last known velocity. Limit extrapolation to a configurable maximum (start with two tick intervals).

6. **Implement convergence blending.** When a real snapshot arrives after extrapolation, do not snap. Blend from the extrapolated position to the true position over ~150ms.

7. **Tune the interpolation delay.** Start with two server tick intervals (100ms at 20Hz). Lower it gradually while watching for buffer underruns in your logging. Set your target to "lowest delay that keeps underrun rate below 1% under normal network conditions."

8. **Verify the two-timeline separation.** Log or visualize the render time for a remote entity and the simulation time for the local entity on the same axis. Confirm they differ by approximately your interpolation delay. If they are the same, something has gone wrong — you are probably rendering everything at the same time.

9. **Test under simulated jitter.** Most network simulation tools let you add artificial latency variance. Run at 30ms jitter and observe whether the buffer depth holds. Run at 60ms jitter and observe extrapolation engaging.

10. **Integrate with your animation system.** Interpolated position and rotation must feed into the animation state machine or blend tree. Velocity (derived from the position delta between frames) should drive locomotion blend weights. Without this, interpolated entities will slide or snap through animations.

---

## Produce the Artifact

Draw a horizontal timeline with time increasing to the right. Mark specific clock values — for example, T=0 at the left margin, T=400ms at the right. Use two horizontal tracks, one above the other, to separate the two entities you are diagramming.

**Track 1: Server snapshots for a remote player.**

Mark vertical tick marks at S1 (T=0), S2 (T=50), S3 (T=100), S4 (T=150), S5 (T=200) representing five server snapshots arriving at the client with their server timestamps.

Because of jitter, draw the actual arrival times slightly offset from the server timestamps: S1 arrives at T=12, S2 at T=63, S3 at T=98, S4 at T=171, S5 at T=211. Mark these as small circles above the track, slightly displaced from the ideal tick marks, to show the irregular arrival pattern.

**The snapshot buffer window.**

Draw a shaded horizontal band between T=100 and T=200 on Track 1. Label it "Buffer window." This represents the snapshots currently held in the buffer at the moment the client's wall clock reads T=200.

**The render cursor.**

Draw a vertical dashed line descending from the top of the diagram at T=100 (which is T_wall=200 minus interpolation_delay=100). Label this line "Render time T_render = 100ms." This is the query point passed to `get_state_at()`.

Draw a small segment between S2 and S3 on Track 1 and label the interpolation: "alpha = (100 - 50) / (100 - 50) = 1.0... wait." Redo it clearly: "alpha = (T_render - S2.time) / (S3.time - S2.time) = (100 - 50) / (100 - 50) = 1.0" — which would mean exactly at S3. Adjust your example: put T_render at 75ms (interpolating halfway between S2=50 and S3=100), label "alpha = 0.5," and draw the rendered position as a midpoint between S2 and S3 on a position axis below the time axis. This makes the interpolation visually concrete.

**Track 2: The local player.**

Draw a separate horizontal track below Track 1, labeled "Local player (client-side prediction)."

On this track, mark a series of prediction steps at every frame (they should be much denser than the server ticks — perhaps every 7ms for a 144Hz display). Draw a smooth curve through them advancing forward.

At T_wall=200ms, draw a prominent dot on Track 2 labeled "Local player at T_render = ~200ms (present)."

**The gap arrow.**

Now draw a horizontal double-headed arrow between the remote player's render cursor (T=100ms) and the local player's present dot (T=200ms). Label this arrow "Interpolation delay = 100ms — the gap between the two timelines."

Optionally, extend the diagram by adding a third event: a bullet fired at T_wall=200ms. Annotate: "Bullet fires here on client" at T=200ms. Annotate: "Server processes shot at T_wall ~250ms" (50ms outbound latency). Annotate: "Enemy was at this position when you fired" with a marker on Track 1 at T_render=100ms. Show that these are different positions with a small displacement on the position axis. Label the whole thing "Why lag compensation is needed" — teeing up L08.

**Self-check questions:**

- Can you explain verbally why the interpolation delay must be at least one server tick interval?
- If you removed the interpolation delay entirely and rendered remote players from the latest snapshot, what would the visual result be?
- On your diagram, if the interpolation delay were increased to 200ms, where would the remote player's render cursor move? What happens to the gap arrow?
- Where on your diagram would extrapolation engage if S3 were lost (never arrived)?

---

## Pitfalls

1. **Interpolation delay shorter than jitter variance.** If packets regularly arrive 60ms late but your interpolation delay is 50ms, the buffer will run dry constantly and extrapolation will be your default path, not your fallback.
   *Fix:* Measure jitter on the actual network before choosing a delay. Start high (two to three tick intervals) and reduce only after profiling real underrun frequency.

2. **Snapping to the corrected position after extrapolation.** When the next real snapshot arrives and the extrapolated position was wrong, snapping the entity there creates a visible teleport.
   *Fix:* Always use convergence blending. Store the extrapolated position at correction time as `correction_start`, store the true position as `correction_target`, and blend over 100–200ms.

3. **Using linear interpolation for rotation.** Lerping Euler angles produces non-linear arcs, gimbal lock artifacts, and incorrect behavior near angle wraparound (e.g., interpolating between 355 degrees and 5 degrees the wrong way around).
   *Fix:* Convert all rotations to quaternions before storing in the snapshot buffer. Use slerp for all rotation queries.

4. **Not synchronizing clocks before computing the interpolation alpha.** If the server timestamps are in server-local time and you compare them to client wall clock without applying the clock offset, the alpha will be wrong — possibly negative or greater than 1 — producing no-op or wild extrapolation.
   *Fix:* Translate every incoming server timestamp to client local time at arrival. Store only translated timestamps in the snapshot buffer.

5. **Applying the interpolation delay to the local player as well.** If your rendering code uniformly applies the same delayed render time to all entities including the player's own character, the local player will feel delayed — inputs will feel sluggish even though prediction is working.
   *Fix:* Bifurcate the rendering path. Remote entities go through the snapshot buffer at `now - delay`. The local entity is rendered from the prediction state at `now`.

6. **Extrapolating indefinitely.** Projecting dead reckoning forward for 500ms or more produces wildly inaccurate positions for any entity that changed behavior, and the eventual correction snap is severe.
   *Fix:* Cap extrapolation at one to two server tick intervals. Beyond that, freeze and wait for real data. A visible freeze is less jarring than a large snap.

7. **Forgetting entity lifecycle events at render time.** An entity might spawn in snapshot B but not exist in snapshot A. If your lerp code assumes all entities exist in both snapshots, it will try to interpolate from a nonexistent state.
   *Fix:* Check entity existence in both snapshots before interpolating. Spawn the entity at the interpolation point when it first appears, rather than at snapshot B's arrival time.

8. **Using wall clock time directly in the buffer query.** A single missed subtraction of the interpolation delay means you are always querying the present moment, which means you always need data that has not arrived yet, which means you always extrapolate.
   *Fix:* Audit every call to `get_state_at()` and confirm the argument is `now - interpolation_delay`, not `now`.

---

## Terms Used

- **Snapshot:** A record of the complete (or delta-compressed) world state at a specific server tick, timestamped with the server time at which it was generated.

- **Snapshot buffer:** A time-indexed, sorted collection of recent snapshots maintained on the client. Used to answer interpolated state queries at any render timestamp.

- **Interpolation delay:** The fixed offset subtracted from wall clock time to produce the render timestamp for remote entities. Chosen to be large enough that two bracketing snapshots are almost always available.

- **Render time:** `wall_clock_now - interpolation_delay`. The timestamp passed to the snapshot buffer for remote entity queries. Advances at the display refresh rate.

- **Simulation time:** The time axis used by local physics, client-side prediction, and input replay. Tracks the server's authoritative clock as closely as possible.

- **Entity interpolation:** The technique of rendering remote entities by linearly (or spherically) interpolating between two known snapshot states that bracket the render time.

- **Lerp (linear interpolation):** Blending between two scalar or vector values proportionally. `lerp(a, b, t) = a + t * (b - a)`. Correct for position; incorrect for rotation.

- **Slerp (spherical linear interpolation):** Interpolation between two quaternions along the shortest arc, maintaining constant angular velocity. Correct for rotation.

- **Extrapolation:** Projecting an entity's state beyond the last known snapshot by continuing its last known velocity forward in time. An educated guess that degrades with time.

- **Dead reckoning:** The navigation-derived term for extrapolation using velocity and possibly acceleration. Borrowed into game networking to describe forward projection of entity state without incoming data.

- **Overshoot:** The condition where a dead-reckoned entity has moved to a position farther from the true corrected position than the last known position was. Produces a large correction snap.

- **Convergence blending:** The technique of smoothly steering from an incorrect extrapolated position toward the true authoritative position over a short time window after a correction arrives.

- **Buffer underrun:** The condition where the snapshot buffer does not contain a snapshot ahead of the render timestamp, forcing extrapolation or freeze.

- **Clock synchronization / clock offset:** The measured difference between the server's clock and the client's local clock, used to translate server timestamps into client-local time.

- **Jitter:** The variance in packet arrival intervals relative to the expected sending interval. Higher jitter requires a larger interpolation delay buffer.

- **Render cursor:** Informal name for the current render time — the moving point on the timeline from which remote entity states are sampled each frame.

- **Two timelines:** The architectural split in which the local player is rendered using simulation time (the present) and remote players are rendered using render time (the past). Both run simultaneously in the same frame.

- **Remote proxy:** Engine terminology (common in Unreal) for the representation of an entity that is controlled remotely — a different code path from the locally-controlled entity, using smooth blending rather than prediction.

---

## Going Deeper

Before moving to L08, work through these exercises to consolidate the material:

**Practice 1 — Build the buffer from scratch.** Write a minimal snapshot buffer outside of any game engine, using only your language's standard collections. Feed it synthetic snapshots with random jitter applied to arrival times. Plot the render-time query results versus the "true" positions on a graph and verify the interpolated curve is smooth.

**Practice 2 — Measure and tune the delay.** In your target engine, enable whatever debug visualization shows the snapshot buffer depth. Run a local server and client. Add artificial jitter (100ms variance) using a network emulator like `clumsy` on Windows or `tc netem` on Linux. Watch the buffer depth. Find the minimum interpolation delay at which underruns drop below 1% of frames.

**Practice 3 — Implement convergence blending.** Deliberately break your extrapolation by killing the server for 300ms while an entity is moving. Watch the snap without blending. Then implement blending and compare. The difference in feel is dramatic and will make the tradeoff visceral.

**Practice 4 — Draw the two-timeline diagram for your own project.** Find a game you are building or studying. Identify where in the code the local entity's position is determined versus where remote entity positions are determined. Confirm they use different clocks. If they use the same clock, that is a bug worth fixing.

**Read:** Valve's "Latency Compensating Methods in Client/Server In-game Protocol Design and Optimization" (available as a Gamasutra / Game Developer article, 2001, by Yahn Bernier) describes the Source engine's interpolation model in the author's own words. It is dense but precise and gives you the mental model this lesson is built on.

---

At this point you understand how each player experiences the world at a different point in time, and you have the tools to make remote entities move smoothly on any client. But smooth rendering is only half the problem. The two-timeline split creates a fundamental fairness question: when a player fires at an enemy they see at render time T, and the server evaluates the shot at server time T+delay, who is right about where the enemy was? The answer is neither, strictly speaking, and resolving it requires the server to maintain a history of past world states and rewind to the moment the shot was fired.

That is lag compensation — and it is what L08 is about. You have already built all the prerequisites: you understand the two timelines, you understand the clock offset between client render time and server simulation time, and you understand snapshot buffers as a way to query past state. L08 takes exactly that infrastructure and applies it on the server side to adjudicate shots fairly across latency gaps.
