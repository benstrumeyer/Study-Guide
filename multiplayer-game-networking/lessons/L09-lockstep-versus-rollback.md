# L09 — Deterministic Lockstep and Rollback Netcode

> **Two clocks, two philosophies**: lockstep says "wait for everyone before moving forward"; rollback says "move forward confidently, then rewrite history when you were wrong."

**Tier:** Expert  ·  **Lesson handle:** Run the same two-player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re-simulate on mismatch), and recommend which fits a 200-unit RTS versus a fighting game, with reasons.

---

## Intuition

Imagine two pianists sight-reading a duet in the same room. In the **lockstep** version, they agree on a rule before they start: never play the next bar until you can hear the other person finish the previous one. If one pianist hesitates, both stall. Nobody is ever out of sync — the definition of "the current bar" is always the same for both players — but if one is slow, silence fills the hall.

In the **rollback** version, each pianist plays ahead at full speed, guessing what the other will play. When they hear a wrong note from across the room, they mentally "rewind" to where the mistake began, replay the correct version in their head, and carry on from there. The audience hears tiny flickers of correction, but the music never stops.

Both approaches solve the same fundamental problem: two computers running the same simulation must stay byte-for-byte identical, yet they live on separate machines separated by a network that takes time to cross. The difference is in *how they handle that time*.

---

## What's Actually Happening

### The Shared Simulation Problem

At Rung 8 you learned about fairness and budgets — making sure no player has an unfair timing edge and that your tick budget is spent wisely. Here we go one level deeper: the *synchronization model* itself. Both lockstep and rollback assume a world where the simulation is **fully deterministic**: given the same inputs in the same order, both machines produce the exact same world state, bit for bit, forever. That assumption is load-bearing. If it breaks, both approaches fall apart.

### Determinism Discipline

Before you can choose between lockstep and rollback, you have to earn the right to use either one. That means scrubbing your simulation clean of every source of non-determinism.

**Random number generation.** Every machine must pull numbers from the same sequence. You seed a single shared RNG from a value both sides agree on (often the match seed negotiated at game start), and you only advance it in response to game events that both sides process. If Player A and Player B each call `random()` a different number of times — perhaps because one machine processes an edge case differently — the sequence diverges and the simulation splits. The fix is a deterministic RNG (a linear congruential generator or xorshift is common; cryptographic RNGs are overkill and slower) that lives inside your simulation, not in your engine's global `Math.random()`.

**Floating-point arithmetic.** This is the classic trap. The IEEE 754 standard specifies arithmetic behavior precisely, but leaves the *order of operations* up to compilers and hardware. A fused multiply-add instruction (FMA) on one CPU can produce a result that differs from the separate multiply-then-add on another. Compiler flags like `-ffast-math` are lethal to determinism because they reorder floating-point operations for speed at the cost of bit-exact reproducibility. Even moving between debug and release builds can break determinism if the compiler reorders differently under optimization.

The safest solution for strict determinism is to use **fixed-point arithmetic**: represent positions and velocities as integers (e.g., `int32_t` where the unit is 1/1000 of a world unit). Integer arithmetic is perfectly deterministic across all hardware and compilers. The downside is that you must rewrite physics, collision, and math libraries to use fixed-point, which is a large investment. Many RTS games (StarCraft II, Age of Empires, Command & Conquer) have done this; they had no alternative.

A middle path used by some teams: enforce strict compiler settings (`/fp:strict` on MSVC, `-ffp-contract=off` on Clang/GCC), pin the simulation to a single thread, and avoid platform-specific SIMD intrinsics in simulation code. This buys you float determinism on matching hardware, but cross-platform play (PC vs. console) still risks divergence if the hardware FPU behaves differently. If you need cross-platform float determinism, fixed-point is still the honest answer.

**Order of iteration.** Hash maps and unordered sets have undefined iteration order. If your simulation iterates over a `HashMap<EntityID, Unit>` to process attacks, and the order differs between machines, different units attack first, ties break differently, and the simulation diverges. Use sorted containers or deterministic ordering (sort by entity ID, for example) whenever simulation order matters.

**Multithreading.** You cannot parallelize simulation work arbitrarily if you need determinism. Thread scheduling is non-deterministic. Either run the simulation single-threaded (common in lockstep RTS), or use a job system with a deterministic merge order (all workers write to separate buffers; you merge in a fixed order on the main thread). Many teams simply ban multithreading from the simulation layer and reserve threads for rendering and I/O.

**External state.** System timers, file modification times, hash-of-filenames for asset loading — none of these belong anywhere near simulation logic. Quarantine them.

---

### Deterministic Lockstep

Once you have a deterministic simulation, the simplest synchronization model is lockstep. Here is how it works:

The simulation runs in **turns** (often called "game turns" or "command frames" or "steps"). Each turn is a fixed duration: in a 30 Hz simulation, a turn is 33 ms. On every turn, each player submits their inputs to a central authority (or to each other in a peer-to-peer setup). No machine advances to turn N+1 until it has received inputs from **all players** for turn N.

```
Turn 1:  P1 sends [move right], P2 sends [attack unit 7]
         Both machines wait until they have both inputs.
         Both machines simulate turn 1 with those inputs.
Turn 2:  P1 sends [stop], P2 sends [build barracks]
         Both machines wait...
         Both simulate turn 2.
```

Because both machines run the same deterministic simulation with the same inputs in the same order, they produce byte-identical state. You don't need to send world state over the network at all — only inputs. For a 200-unit RTS, sending the full state every frame would be prohibitive; sending "unit 47 ordered to move to (300, 500)" is tiny.

The fatal flaw is the **wait**. If Player 2 is on a 200 ms connection, Player 1 must stall 200 ms every single turn. At 30 Hz, a turn is 33 ms. A 200 ms delay means Player 1 waits for roughly 6 turns before simulating each one. The game feels sluggish.

#### Input Delay (Artificial Latency)

The classic solution is to deliberately introduce **input delay**: your inputs at turn N are actually executed at turn N+K, where K is your input delay in turns. If K=3, you press a key on frame 1 and the simulation responds on frame 4.

Why does this help? Because it gives the network time to deliver remote inputs before you need them. If both players agree to an input delay of 4 turns (about 130 ms at 30 Hz), and the network latency is 80 ms round-trip (40 ms one way), then Player 1's frame-1 inputs arrive at Player 2 with 90 ms to spare before Player 2 needs them for frame 5. Neither player has to wait — both are always simulating 4 turns behind real time, but they're simulating smoothly.

```
Frame 1:  P1 presses [right arrow]. Input queued for turn 5.
Frame 2:  P1 sends that input over network.
Frame 3:  P2 receives P1's turn-5 input. (40 ms later, no stall needed)
Frame 4:  ...
Frame 5:  Both simulate. P1's right-arrow is now in the simulation.
```

The tradeoff is that the game feels delayed. In an RTS, 4-8 frames of input delay (130–260 ms at 30 Hz) is broadly acceptable — you're clicking to move units, not frame-canceling attacks. In a fighting game, 4 frames of extra delay is the difference between a playable experience and "this game feels broken." Fighting game players are extremely sensitive to input latency because their genre is built around precise 2–4 frame reaction windows.

#### Command/Turn Synchronization for RTS

In RTS games, lockstep is refined further. Rather than syncing every input frame, many RTS games group inputs into "command turns" that are larger than render frames. A game might render at 60 FPS but only advance the simulation 8 times per second (every 125 ms). Players submit commands in batches. This reduces network traffic and gives more time to collect inputs from all players before advancing.

Age of Empires (1997) popularized this architecture. StarCraft's original networking worked similarly. The players saw smooth rendering (because the renderer interpolated between simulation states), but the actual game logic only ticked a handful of times per second, giving the 56k-modem era's high-latency connections a fighting chance.

**Checksum validation** is often layered on top: both machines periodically hash their simulation state and exchange hashes. If hashes diverge, someone has gone out of sync ("desynced") and the game notifies players. This is how you detect hidden non-determinism bugs in production — you can't visually spot that unit 200 has a velocity 0.0001 different between two machines, but a checksum mismatch catches it immediately.

---

### Rollback Netcode (GGPO-Style)

Rollback takes the opposite approach: don't wait for remote inputs. Instead, **predict** what the remote player will do, simulate optimistically, and then *rewrite the past* when the real inputs arrive and differ from your prediction.

The technique was popularized by Tony Cannon's open-source library **GGPO** (Good Game Peace Out), originally developed around 2010–2011 for fighting game community events. It has since been adopted widely in commercial fighters (Guilty Gear Strive, Street Fighter 6, Mortal Kombat 11, among others) and re-implemented in projects like GGRS (Rust) and various engine plugins.

Here is the core loop:

```
Frame N:
  - You have your own input (known immediately from your keyboard).
  - You do NOT yet have the remote player's input (it's in transit).
  - PREDICT: Assume remote player repeats their last known input.
  - SIMULATE frame N with (your_real_input, predicted_remote_input).
  - Render the result. The player sees something.

Frame N+K (when remote input for frame N finally arrives):
  - Compare: was predicted_remote_input == actual_remote_input?
  - If YES: nothing to do. Prediction was correct.
  - If NO: ROLLBACK.
    - Restore saved state from frame N-1.
    - Re-simulate frame N with (your_real_input, actual_remote_input).
    - Re-simulate frames N+1 through N+K-1 as well (you need to catch up).
    - Now you're at frame N+K with correct state.
  - Render the corrected frame N+K.
```

The player sees **no stall**. The game never waits. In the best case (prediction was correct), there's zero visible artifact. In the worst case (prediction was wrong), you see a brief "rollback flicker" — a frame or two of visual snapping — but the game immediately returns to correct state. For a fighting game, where both players are often holding the same button for multiple frames, predictions are correct the vast majority of the time. The experience feels like local play.

```mermaid
sequenceDiagram
    participant A as Peer A
    participant B as Peer B
    A->>A: simulate frame N with own input + predicted B input
    A->>B: send own input for frame N
    B->>A: send own input for frame N, arrives late
    Note over A: real B input for frame N contradicts the prediction
    A->>A: rollback to frame N-1
    A->>A: re-simulate frames N..N+K with the real input
```
*Peer A never stalls waiting for B — it predicts, then quietly rewrites its own recent history the moment the real input disagrees.*

#### State Save and Restore

Rollback requires the ability to **save and restore complete simulation state** at arbitrary frames. This is not cheap. You must snapshot everything in your simulation: entity positions, velocities, health values, attack timers, RNG state, physics state, AI state — everything. You keep a circular buffer of these snapshots, typically for as many frames as your maximum rollback window (often 8–10 frames for a fighting game).

The cost of a snapshot depends on how much simulation state you have. A fighting game has two characters, a handful of projectiles, and some UI state — perhaps a few kilobytes per frame. Snapshotting at 60 Hz, keeping 8 frames, is about 40–50 KB of state kept in a ring buffer. Affordable.

For a 200-unit RTS, the math changes. Each unit has position, velocity, target, path, health, status effects, construction progress, and more. 200 units might be 10–20 KB of state by itself, before you account for the terrain, resources, building states, and event queues. Snapshots grow, and re-simulating 8 frames of 200-unit pathfinding is expensive. Rollback is not impossible for RTS, but the cost-benefit calculation shifts dramatically.

#### Re-simulation Cost

The hidden cost in rollback is **re-simulation**. When you roll back 6 frames and re-simulate forward, you run your entire simulation loop 6 additional times in a single render frame. If your simulation is already using 10 ms per frame and you roll back 6 frames, you're asking for 60 ms of extra computation — which is 3.6 full 60 Hz frame budgets spent in a single frame. The result is a visible frame drop.

Fighting games can get away with this because their simulations are lean: two characters, simple physics, no pathfinding. The simulation step might cost 0.5 ms. Six frames of rollback costs 3 ms — entirely within budget.

An RTS simulation running hundreds of units through A* pathfinding, influence maps, and formation logic might cost 5–15 ms per frame. Rolling back 6 frames could spike to 90 ms, killing the frame rate visibly. This is not a hypothetical problem — it is one of the primary reasons rollback has not been widely adopted in complex simulation genres.

Some teams have tried **partial rollback**: rolling back visual state but not full simulation state, using tricks to hide the correction. These are architecturally complex and fragile. Others try to make the simulation step cheaper (simplified path caching, amortized AI updates) to bring rollback into budget. It's an active area of research in the indie RTS scene.

#### Relationship to Prediction and Reconciliation

In Rung 7 you studied client-side prediction and server reconciliation — the model used by most modern action games. Rollback is conceptually similar but architecturally different.

In client-side prediction, *only the local client* predicts its own movement ahead of server acknowledgment. The server is authoritative; clients correct toward server state. The prediction covers only the local player's own position.

In rollback, the *entire simulation* is predicted for *all players*. There is no separate authoritative server (in peer-to-peer rollback); both peers run identical simulations and roll back in sync when predictions fail. The authority is the deterministic simulation itself — both sides will always converge to the same state if given the same inputs, by construction.

Some modern implementations combine both: an authoritative server that uses rollback internally to handle client inputs with low latency while maintaining a canonical state. This is sometimes called "server-side rollback" and appears in games like Rocket League and in some battle-royale shooters. But the classic GGPO model is peer-to-peer, with no server in the critical path.

---

## The Workflow (copy this)

Here is a concrete procedure for implementing and testing both models in a toy two-player simulation. You can do this in any language; pseudocode follows.

### Step 1: Build a Deterministic Simulation

```python
# simulation.py

class SimState:
    def __init__(self):
        self.p1_pos = 0    # integer, not float
        self.p2_pos = 100  # integer
        self.rng_seed = 12345

def step(state: SimState, p1_input: int, p2_input: int) -> SimState:
    """Advance simulation one frame. Returns new state."""
    new = copy.deepcopy(state)
    new.p1_pos += p1_input   # input is -1, 0, or +1
    new.p2_pos += p2_input
    # RNG advance (if game logic needed it):
    new.rng_seed = (new.rng_seed * 1664525 + 1013904223) & 0xFFFFFFFF
    return new
```

Use only integers. `copy.deepcopy` is your save-state. Hash the state to verify determinism across machines.

### Step 2: Implement Lockstep

```python
# lockstep_session.py

INPUT_DELAY = 3   # frames

def run_lockstep(frames: int):
    state = SimState()
    p1_queue = deque()   # inputs scheduled for future frames
    p2_queue = deque()
    history = []

    for frame in range(frames):
        # Collect local input NOW; it will execute at frame + INPUT_DELAY
        p1_now = get_local_input()
        p1_queue.append(p1_now)
        send_to_peer(frame, p1_now)   # transmit immediately

        # Receive remote input (for frame - INPUT_DELAY)
        # This should have arrived by now if INPUT_DELAY > RTT/2
        p2_delayed = receive_from_peer(blocking=True)
        p2_queue.append(p2_delayed)

        if len(p1_queue) > INPUT_DELAY and len(p2_queue) > INPUT_DELAY:
            p1_exec = p1_queue.popleft()
            p2_exec = p2_queue.popleft()
            state = step(state, p1_exec, p2_exec)
            history.append(state)

        render(state)   # render current state, not predictive
```

Notice: `receive_from_peer(blocking=True)` — if the packet hasn't arrived, this stalls the loop. That stall is the "wait" that lockstep is famous for.

### Step 3: Implement Rollback

```python
# rollback_session.py

MAX_ROLLBACK = 8   # frames

def run_rollback(frames: int):
    state = SimState()
    confirmed_states = deque(maxlen=MAX_ROLLBACK + 1)  # ring buffer
    confirmed_states.append(copy.deepcopy(state))

    p1_inputs = {}   # frame -> input (always known: local)
    p2_inputs = {}   # frame -> input (may be received late)
    p2_last_known = 0   # last confirmed p2 input

    last_confirmed_frame = 0

    for frame in range(frames):
        p1_inputs[frame] = get_local_input()
        send_to_peer(frame, p1_inputs[frame])

        # Receive any pending p2 inputs (non-blocking)
        while True:
            msg = receive_from_peer(blocking=False)
            if msg is None:
                break
            f, inp = msg
            p2_inputs[f] = inp
            p2_last_known = inp   # remember for prediction

        # Predict p2 input for this frame if not yet received
        p2_inputs.setdefault(frame, p2_last_known)

        # Check if we need to rollback
        earliest_unconfirmed = last_confirmed_frame + 1
        need_rollback = False
        rollback_to = frame
        for f in range(earliest_unconfirmed, frame + 1):
            if f in p2_inputs and p2_inputs[f] != predicted_p2(f):
                need_rollback = True
                rollback_to = f
                break

        if need_rollback:
            # Restore state from just before rollback_to
            idx = rollback_to - (frame - len(confirmed_states) + 1)
            state = copy.deepcopy(confirmed_states[max(0, idx)])
            # Re-simulate from rollback_to to current frame
            for f in range(rollback_to, frame + 1):
                state = step(state, p1_inputs[f], p2_inputs[f])
        else:
            # Normal advance
            state = step(state, p1_inputs[frame], p2_inputs[frame])

        confirmed_states.append(copy.deepcopy(state))
        render(state)
```

This is simplified — a production system tracks which frames are fully confirmed versus predicted more carefully — but the core logic is here: predict, detect mismatch, rewind, re-simulate.

### Step 4: Trace the Same Exchange Under Both Models

Set up a two-frame exchange manually. Suppose:
- Frame 1: P1 presses RIGHT (+1), P2 presses LEFT (-1).
- Frame 2: P1 presses STOP (0), P2 presses RIGHT (+1).
- Network delivers P2's frame-1 input 2 frames late.

Trace lockstep (INPUT_DELAY=2):
- Frame 1 simulates with inputs from frame -1 (no-ops from pre-game padding).
- Frame 2: P1's frame-1 input (RIGHT) executes; P2's frame-1 input (LEFT) arrives just in time (2 frames later).
- Frame 3: P1's frame-2 input (STOP) executes with P2's frame-2 input (RIGHT).
- P1 starts at 0. After 3 sim frames: 0 + 0 + 1 + 0 = 1. P2 starts at 100. After 3 sim frames: 100 + 0 + (-1) + 1 = 100. Both states agree.

Trace rollback (no input delay):
- Frame 1: P2's input not yet received. Predict P2 = 0 (no-op, last known). Simulate: P1=1, P2=100.
- Frame 2: P2's frame-1 input (-1) arrives. Mismatch with prediction (0 != -1). Rollback to frame 0. Re-simulate frame 1 with real inputs: P1=1, P2=99. Re-simulate frame 2: P1=1+0=1, P2=99+1=100.
- Frame 2 render shows corrected state. No stall occurred.

This is the artifact you need to be able to walk through on demand.

---

## Produce the Artifact

The lesson handle is: **Run the same two-player exchange under deterministic lockstep (with input delay) and under rollback (predict, then roll back and re-simulate on mismatch), and recommend which fits a 200-unit RTS versus a fighting game, with reasons.**

Here is how to produce it on demand — this is the self-check.

### The Exchange

Define the scenario:
- Both players start at position 0.
- Input delay for lockstep: 3 frames (assume ~100 ms RTT on a 30 Hz sim).
- Max rollback window: 6 frames.
- Frame 1: P1 inputs +1, P2 inputs +2.
- Frame 2: P1 inputs 0, P2 inputs -1.
- P2's inputs arrive at P1 exactly 4 frames late (simulating ~130 ms one-way latency).

### Lockstep Trace

At frame 1, P1 submits "+1" (to be executed frame 4 due to delay=3). P2 submits "+2" (ditto).
At frame 4, P1 receives P2's delayed input "+2". Both simulate:
- P1_pos = 0 + 0 + 0 + 0 + 1 = 1 (first 3 frames use padding no-ops, frame 4 uses real inputs from frame 1)

Wait — let's be cleaner. With 3-frame input delay, input at frame F executes at frame F+3.

| Render Frame | Simulated Turn Inputs | P1 pos | P2 pos |
|---|---|---|---|
| 1 | no-op, no-op (pre-game padding) | 0 | 0 |
| 2 | no-op, no-op | 0 | 0 |
| 3 | no-op, no-op | 0 | 0 |
| 4 | +1, +2 (from frame 1) | 1 | 2 |
| 5 | 0, -1 (from frame 2) | 1 | 1 |

P1 stalls at frames 4 and 5 waiting for P2's inputs (arriving 4 frames late means they arrive right on time if delay=3... actually arrives 1 frame late, causing a 1-frame stall). In practice, the game would freeze for one frame at frame 4.

### Rollback Trace

P1 does not wait. No input delay.

| Frame | P1 real input | P2 real input received? | P2 prediction | P2 actual (arrives frame 5) | P1 pos | P2 pos |
|---|---|---|---|---|---|---|
| 1 | +1 | No | 0 | — | 1 | 0 |
| 2 | 0 | No | 0 | — | 1 | 0 |
| 3 | ... | No | 0 | — | 1 | 0 |
| 4 | ... | No | 0 | — | 1 | 0 |
| 5 | ... | YES: +2, -1 for frames 1,2 | — | +2 (frame 1), -1 (frame 2) | **rollback!** | **rollback!** |

At frame 5, rollback occurs: restore state to frame 0, re-simulate frames 1 and 2 with real inputs (+2, -1), then continue from frame 3 through 5 with the corrected state. Final correct state: P1 = 1, P2 = 1. No stall. One frame with a visual flicker of correction.

### The Recommendation

**Fighting game (two characters, precise frame timing):**
Use **rollback**. The simulation state is tiny (kilobytes), re-simulation cost is trivial, and the genre's core feel demands zero input lag. The prediction accuracy is high because players hold inputs for multiple frames. GGPO-style rollback is the industry standard for fighters in 2024. Adding even 3 frames of artificial input delay — which lockstep requires — is a dealbreaker for the genre's competitive audience.

**200-unit RTS:**
Use **deterministic lockstep with input delay and command turns**. Your reasons:
1. State size: 200 units with full AI/path state makes save/restore expensive (hundreds of KB per frame snapshot). Rollback's ring buffer and re-simulation cost would spike frame time unacceptably.
2. Genre tolerance: RTS players are clicking to direct units over 1–5 second timescales. 3–6 frames of input delay (~100–200 ms at 30 Hz command turns) is imperceptible on unit orders.
3. Network traffic: You only send input commands, not world state. Even 200-unit RTS commands are a few KB per command turn.
4. Historical precedent: Every major RTS (Warcraft III, StarCraft II, Age of Empires, Command & Conquer) uses deterministic lockstep. The architecture is proven at scale.
5. Determinism investment: RTS games already require fixed-point arithmetic and deterministic ordering for lockstep. The investment yields a bonus: perfect replay files (store all inputs, replay is bit-exact) and clean desync detection via checksum.

---

## Pitfalls

**1. Using floating-point math in your simulation and wondering why clients desync.**
*Fix:* Switch the simulation layer to fixed-point integers. Keep floats in rendering only (interpolated visual positions, particle effects). The simulation should never touch `float` or `double`.

**2. Using a different input delay on different connections instead of a fixed global delay.**
*Fix:* Lockstep input delay must be the same for all players. If you dynamically adjust delay per-connection, players on a low-latency connection get a different delay than those on high-latency, which means the simulation runs differently for each player — breaking determinism. Set one global delay at match start based on the highest measured latency.

**3. Trying to roll back 20+ frames in a complex simulation and wondering why you get frame spikes.**
*Fix:* Rollback windows above 10 frames are expensive. Measure re-simulation cost for your worst-case simulation step. If 8 frames of rollback would exceed your frame budget, rollback is the wrong model. Switch to lockstep, or radically simplify the simulation step.

**4. Forgetting to save and restore RNG state in rollback snapshots.**
*Fix:* Your snapshot must include the full RNG state. If you restore position and health but leave the RNG at its current position, re-simulation produces different random numbers than the original run, causing simulation divergence even when inputs match.

**5. Iterating over non-deterministic collections (HashMap, HashSet) during simulation.**
*Fix:* Sort entities by a stable ID before processing, or use sorted containers. This is subtle and shows up as rare, hard-to-reproduce desyncs.

**6. Assuming lockstep scales infinitely with more players.**
*Fix:* Lockstep's stall time grows with the number of players and their maximum latency. In a 4-player RTS, you wait for the slowest player every command turn. For 8+ players, this becomes painful. Mitigations: increase command turn size (reduces frequency of waits), increase input delay, or drop to a client-server model where the server validates and batches inputs.

**7. Not validating determinism with checksums during development.**
*Fix:* Add a checksum of the full simulation state every N frames. Log it. If two clients ever diverge, this catches it immediately. Without checksums, you'll ship subtle non-determinism bugs that users only notice as "sometimes the game desyncs for no reason."

**8. Implementing rollback but keeping authoritative server state that conflicts with predicted state.**
*Fix:* Rollback is typically peer-to-peer. If you mix it with a server-authoritative model, you need to decide: does the server roll back too? Does the client roll back to server state, or vice versa? These are valid designs (server-side rollback), but they require explicit architecture decisions, not accidental combination.

---

## Terms Used

- **Deterministic simulation**: A simulation where identical inputs always produce identical outputs, bit for bit, regardless of hardware or execution timing.
- **Fixed-point arithmetic**: Integer arithmetic where a virtual decimal point is tracked in software (e.g., 1/1000 units), ensuring perfectly deterministic math across all platforms.
- **Lockstep**: A synchronization model where all peers must submit inputs before any peer advances the simulation. No prediction; no latency hiding.
- **Input delay (artificial latency)**: Intentionally delaying when an input takes effect in the simulation, to give the network time to deliver remote inputs before they are needed.
- **Command turn**: A larger unit of simulation time (often multiple render frames) over which inputs are batched. Common in RTS lockstep to reduce synchronization frequency.
- **Rollback**: A synchronization model where each peer simulates ahead using predicted inputs, then rewinds and re-simulates when real inputs arrive and differ from predictions.
- **GGPO**: "Good Game Peace Out" — Tony Cannon's open-source rollback netcode library, the reference implementation of rollback for fighting games.
- **State snapshot**: A complete copy of all simulation data at a given frame, used by rollback to restore prior state.
- **Rollback window**: The maximum number of frames the rollback system can rewind. Typically 8–10 frames; larger windows increase snapshot memory and re-simulation cost.
- **Re-simulation**: Running the simulation forward again from a restored snapshot, applying correct inputs. The per-frame simulation cost multiplied by the rollback depth.
- **Desync**: A state where two clients' simulations have diverged — they have different state despite receiving the same inputs. Usually caused by non-determinism bugs.
- **Checksum validation**: Hashing the simulation state at regular intervals and comparing hashes across peers to detect desync.
- **Deterministic RNG**: A pseudo-random number generator seeded identically on all peers, advanced only in response to deterministic simulation events.
- **Peer-to-peer (P2P) rollback**: Rollback without a server in the critical path — peers exchange inputs directly and both simulate identically.
- **Prediction accuracy**: How often a rollback system's guess about remote inputs matches the real input. High accuracy means fewer rollbacks; common in genres with sustained inputs.

---

## Going Deeper

**Before the next rung**, do these to solidify this one:

1. **Implement the toy simulation** from the workflow section in a language you're comfortable with. Make it actually transmit over localhost sockets with artificial 100 ms delay (`time.sleep(0.1)` before send). Watch the lockstep version stall visibly. Watch the rollback version predict and correct. This is worth more than reading ten articles.

2. **Read the GGPO documentation and source code.** Cannon's original design notes are still available and explain the problem with unusual clarity. Even if you never use GGPO directly, the reasoning is illuminating.

3. **Try to desync your deterministic simulation on purpose.** Add `import random; random.random()` to one code path. Watch checksums diverge. Then fix it. Experiencing desync bugs hands-on builds the intuition for why determinism discipline is so strict.

4. **Read about StarCraft II's networking architecture.** Blizzard's GDC talks and blog posts describe their fixed-point simulation, command turn system, and how they handled desync detection at scale. It is a masterclass in production lockstep.

5. **Explore GGRS** (the Rust rollback library) or **Bevy GGRS** if you work in that ecosystem. The API surface reveals what a production rollback system needs: session management, input confirmation, frame advantage calculation, spectator support.

---

You have now internalized the two great families of synchronization: wait-for-everyone (lockstep) and predict-and-correct (rollback). Both are built on the same foundation — deterministic simulation — and each is the right answer for a different genre and scale. Neither is universally superior; the choice is an engineering tradeoff that must be made with eyes open.

**The final rung, L10 — Architecting the Whole System**, zooms out from these individual mechanisms and asks: how do all of the pieces you've studied (transport, authority models, lag compensation, fairness, lockstep, rollback) compose into a complete, shippable multiplayer system? What are the seams? Where do the models break down under real production conditions — players behind NAT, regional server distribution, anti-cheat, live patching of a running game? L10 is where the individual techniques become a unified architecture.
