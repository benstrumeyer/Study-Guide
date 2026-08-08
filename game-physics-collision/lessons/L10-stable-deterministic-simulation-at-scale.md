# L10 — Determinism, CCD, Sleeping, and Tuning Physics for Production

> **The final rung is about trust**: a physics simulation only earns the right to ship when it produces the same world every time you hand it the same inputs — and when it keeps doing that under pressure, across machines, and at any framerate.

**Tier:** Master  ·  **Lesson handle:** Take a custom or engine-backed simulation and harden it: lock it to a fixed step with a defined iteration order, enable CCD on fast bodies, add sleeping/islands, and demonstrate that a given input sequence produces an identical result across repeated runs (and ideally across machines) — while diagnosing any jitter, explosion, or tunneling that appears.

---

## Intuition

Imagine you are a conductor leading an orchestra. You have a hundred musicians (rigid bodies), each playing a complex part. If you beat time inconsistently — sometimes fast, sometimes slow, sometimes skipping a beat — the musicians drift out of sync. The violins finish a phrase before the brass, and by the third movement the performance is unrecognizable. Every concert sounds different even from the same score.

Now impose a strict tempo: a metronome that clicks at exactly 60 beats per minute, every time, no exceptions. You rehearse the same way. You perform the same way. The recording sounds identical to the live show. A video copy of the recording sounds identical to the original. That is what a fixed-timestep, deterministic physics simulation feels like. The metronome is your physics tick. The musicians are your constraint solvers. The concert is your game.

The complications at the Master level are:
- Keeping the metronome perfectly in sync even when the frame rate lurches.
- Making sure fast-moving musicians do not teleport through the walls between beats (tunneling).
- Letting sleeping musicians rest quietly without being woken for every tiny vibration (sleeping and islands).
- Tuning the ensemble so that the brass does not blow the roof off and the strings do not sink into the floor (solver tuning).
- Getting the recording to sound identical on a different sound system in a different country (cross-platform determinism).

---

## What's Actually Happening

### Fixed Timestep — The Metronome

Every physics tutorial eventually says "use a fixed timestep." Almost none explain *why* with enough depth to let you make good choices. Here is the full picture.

A physics integrator is a difference equation. It says: given the state of the world at time *t*, compute the state at time *t + dt*. That equation was derived assuming *dt* is a constant — a specific real number baked into the numerical approximation. When you vary dt (feeding the raw frame delta), you are solving a *different* equation every frame. The solution drifts. A spring that is stable at dt = 16 ms can become unstable at dt = 32 ms, because the implicit error in the approximation scales with dt. More subtly, even if the simulation stays numerically stable, it produces a different trajectory for every sequence of frame timings. You cannot reproduce a bug. You cannot replay a match. You cannot trust a networked game.

The canonical fix, described well by Glenn Fiedler's "Fix Your Timestep" article (which has been standard reading in game physics for over a decade), is the **accumulator loop**:

```
accumulator += frame_delta_time
while accumulator >= FIXED_DT:
    physics_step(FIXED_DT)
    accumulator -= FIXED_DT
render(interpolate(previous_state, current_state, accumulator / FIXED_DT))
```

The physics world advances in locked, uniform steps. The renderer interpolates between the last two physics states for smooth display. Frame rate and physics rate decouple completely. A 144 Hz display and a 30 Hz display will see different frame counts but identical physics trajectories, as long as the input sequence is the same.

The choice of FIXED_DT is a real engineering decision. 60 Hz (≈16.67 ms) is conventional for action games. 120 Hz is used in high-fidelity vehicle or character simulations. Lower rates (30 Hz) appear in turn-based or strategy games where responsiveness matters less. The tradeoff: lower rates are cheaper but increase the error in constraint solving and collision detection.

One hazard: the **spiral of death**. If a single physics step takes longer than FIXED_DT to compute, the accumulator grows. The loop runs more steps. Each step takes more time. The accumulator grows faster. The game freezes in an infinite loop. The fix is to clamp the accumulator (cap it at, say, 5 × FIXED_DT) and accept that the simulation temporarily runs slower than real time rather than locking up. Most engines do this silently.

### Reproducible Arithmetic — Why Floating Point Is Dangerous

Two machines running the same code can produce different floating-point results. This is not a bug in either machine. It is the IEEE 754 standard interacting with:

- **Extended precision registers.** x87 FPU on x86 uses 80-bit internal precision. The same computation done with 80-bit internal vs 64-bit produces a different last bit. When that bit propagates through ten iterations of a constraint solver, the results diverge.
- **Compiler reordering.** `a + b + c` and `a + c + b` can produce different results in floating point because addition is not associative at the bit level. Compilers may reorder for performance unless you tell them not to.
- **SIMD vs scalar paths.** A physics step compiled with AVX may compute a dot product differently than the scalar fallback on a CPU that lacks AVX.
- **fused multiply-add (FMA).** `a * b + c` computed with FMA uses one rounding step. Computed as two separate operations, it rounds twice. Different CPUs, different toolchains.
- **Different operating systems, different math libraries.** `sinf`, `sqrt`, `atan2` are not required by any standard to be bit-identical across platforms.

The practical consequence: if your networked game relies on both clients simulating the same physics and comparing results (lockstep networking, more below), a single divergent float will cause the simulations to fork. Within seconds they are in completely different states.

**Mitigations in practice:**

1. **Force SSE2 / disable x87.** On MSVC: `/arch:SSE2`. On GCC: `-msse2 -mfpmath=sse`. This eliminates extended-precision registers.
2. **Disable fast-math.** `/fp:precise` on MSVC, no `-ffast-math` on GCC/Clang. Prevents reordering and FMA fusion that breaks associativity.
3. **Fixed-point arithmetic.** Use integers scaled by a power of two (e.g., 1 unit = 65536 internal units). Integer arithmetic is perfectly reproducible across all platforms. The cost: you must manage overflow, you lose the dynamic range of floats, and every operation requires careful scale tracking. Fixed-point is standard in competitive fighting games (Street Fighter, Marvel vs. Capcom), competitive RTS games (Starcraft), and any game that must guarantee byte-identical replays.

```cpp
// Q16.16 fixed-point: 1 world unit = 65536 internal units
struct Fixed32 {
    int64_t raw;  // scaled integer — bit-identical on every platform

    static Fixed32 fromFloat(float v) { return { (int64_t)(v * 65536.0f) }; }
    Fixed32 operator+(Fixed32 o) const { return { raw + o.raw }; }
    Fixed32 operator*(Fixed32 o) const { return { (raw * o.raw) >> 16 }; }
};
```
4. **Softfloat libraries.** Implement IEEE 754 in software so the bit pattern is identical everywhere. Very slow; used when absolute bit-identity matters more than performance.
5. **Deterministic math libraries.** Some studios maintain a deterministic math library: `det_sin`, `det_sqrt`, etc., implemented as lookup tables or carefully bounded polynomial approximations that are identical on any platform.

For many games, perfect cross-platform determinism is not required. Same-platform determinism (replay systems, save-states, testing) is much easier — just ensure FIXED_DT and iteration order are locked.

### Iteration Order — The Hidden Source of Divergence

Even with identical floating-point results, a simulation can diverge if the order in which constraints are solved changes. Solvers like Gauss-Seidel iterate over contacts in a list. If that list is rebuilt every frame (bodies added and removed, hash-based data structures), the order can change unpredictably. Later contacts see the results of earlier constraint solves; changing the order changes the result.

Requirements for a deterministic solver:
- **Deterministic body ID assignment.** Bodies get IDs in the order they are created; never reuse IDs in a way that changes the position of existing bodies in sorted order.
- **Sorted contact lists.** Before the solver loop, sort contacts by a stable key (pair of body IDs, contact manifold index). This is slightly more expensive but guarantees order.
- **Deterministic broad phase.** BVH traversal, spatial hashing — any non-deterministic ordering here poisons the contact list.
- **Fixed iteration count.** Don't exit the solver loop early based on an error threshold (the threshold comparison itself may not be deterministic). Always run exactly N iterations.

### Lockstep and Rollback Networking

Determinism is not academically interesting. It is the foundation of two dominant networking architectures.

**Lockstep:** Every peer simulates every frame. At each tick, each peer sends only its *inputs* (not its state). Every peer applies the same inputs in the same order and arrives at the same state — because the simulation is deterministic. No state is transmitted after initialization. Bandwidth is proportional to input size, not world size. This is what Age of Empires, Starcraft, and most RTS games use. The catch: if any peer diverges (floating-point difference, a bug, a de-synced random number generator), the games fork silently. Most lockstep implementations include a periodic hash of critical state and disconnect clients whose hash differs.

```mermaid
sequenceDiagram
    participant PeerA
    participant PeerB
    PeerA->>PeerB: tick N input (move, jump)
    PeerB->>PeerA: tick N input (move, jump)
    Note over PeerA,PeerB: both peers wait for all inputs before advancing
    PeerA->>PeerA: simulate tick N deterministically
    PeerB->>PeerB: simulate tick N deterministically
    PeerA->>PeerB: tick N state hash
    PeerB->>PeerA: tick N state hash
    Note over PeerA,PeerB: hash mismatch triggers disconnect (desync)
```
*Only inputs cross the wire — the hash exchange is what catches a silent divergence before it compounds.*

**Rollback (GGPO-style):** Each peer predicts what remote inputs will be (typically: "same as last frame"). It simulates ahead with those predictions. When real remote inputs arrive, it compares them to the prediction. If they differ, it rolls back the simulation to the last confirmed state, replays with the real inputs, and fast-forwards to the present. This requires saving the full simulation state at every tick (or at least frequently enough to bound rollback depth, typically 8–10 frames). It also requires the simulation to be deterministic so that rollback + replay produces the same result as if the correct inputs had been used originally. Rollback gives better perceived latency for fighting games (Street Fighter V, Guilty Gear Strive) and any peer-to-peer game where input delay is noticeable.

Both architectures live or die on two things: determinism and fast simulation. If your physics step is not deterministic, neither architecture is possible. If your physics step is too slow to simulate 8 frames at once during rollback, you get stutter.

### Continuous Collision Detection (CCD) and Conservative Advancement

Discrete collision detection asks: "Are these two shapes overlapping *right now*?" It runs once per step. A fast-moving bullet at the beginning of a step might be in front of a wall, and at the end of the step it might be behind the wall — but it never overlapped during the check. This is **tunneling**, and it is one of the most visually jarring physics failures.

**Swept tests (speculative CCD):** For simple shapes, you can compute the exact time of impact analytically. A swept sphere against a triangle computes the earliest moment the sphere's surface touches the triangle, across the full time interval [0, dt]. You integrate only to that time, resolve the collision, then continue. This is exact for sphere-vs-primitive but expensive for arbitrary convex-vs-convex.

**Conservative advancement:** A general-purpose CCD algorithm for convex bodies, used in Bullet Physics and others. The idea: given two convex bodies moving linearly across a step, find an upper bound on how far they can move without intersecting. Advance both by that bound. Recompute. Repeat until the gap between them is below a threshold or they touch. "Conservative" means the bound is always safe — you never skip past a collision. Convergence is fast for typical cases (a few iterations) but can stall for nearly-parallel face-face configurations.

**Speculative contacts:** A cheaper alternative (used in Unity's 2D physics and Box2D since version 2.3) that does not find the exact time of impact. Instead, it generates a contact constraint *speculatively* for any pair of bodies whose swept bounding volumes overlap, even if they are not yet touching. The constraint is one-sided: it only fires if the bodies would actually interpenetrate. This prevents tunneling in practice with much less computation than full CCD, though it can produce false positives (contact forces where none were needed) and does not handle very thin walls with very fast objects as reliably as swept tests.

**When to enable CCD:** Not on every body. CCD is significantly more expensive than discrete checks. The general rule: enable it on objects whose velocity in a single frame could exceed their own minimum dimension. A bullet with radius 2 cm moving at 900 m/s at 60 Hz travels 15 m per frame — CCD is essential. A wooden crate moving at 2 m/s — CCD is wasteful. Most engines let you set a velocity threshold above which CCD activates for a body.

### Sub-stepping

Even with CCD, very stiff systems (car suspension, cloth, ropes) can become unstable at normal timesteps. A spring with stiffness k and damping ratio that is stable at 60 Hz might oscillate or explode at 30 Hz. The fix is **sub-stepping**: run the physics at a multiple of the simulation rate.

```
for i in range(SUB_STEPS):
    physics_step(FIXED_DT / SUB_STEPS)
```

If your main tick is 60 Hz and you sub-step 4 times, the physics runs at 240 Hz internally. This dramatically improves stability for stiff constraints at the cost of 4× more solver work per frame. Unity's DOTS Physics and Unreal's Chaos offer sub-step controls. Godot exposes a physics ticks-per-second setting. For cloth, ragdolls, and vehicle suspension, sub-stepping at 120–300 Hz is common even when the main simulation runs at 60 Hz.

### Sleeping Bodies and Contact Islands

A real rigid body left on a table does not jitter forever. It loses energy, comes to rest, and stays there until something disturbs it. Physics engines simulate this with **sleeping**: a body that has been below velocity and angular velocity thresholds for some number of consecutive frames is put to sleep. A sleeping body is excluded from integration and constraint solving entirely. It costs almost nothing per frame.

The critical insight: you cannot put a body to sleep in isolation. A stack of ten boxes must all sleep together, or the bottom box's sleep might allow the upper boxes to drift. The mechanism is **contact islands** (also called "simulation islands" or "groups"). The engine builds a graph: nodes are bodies, edges are contacts and joints. A connected component of this graph is an island. An entire island sleeps only when every body in it is below threshold. When any body in the island is disturbed (hit by a projectile, velocity threshold exceeded), the entire island wakes up.

Island management is one of the most impactful performance wins in a large simulation. A scene with 10,000 sleeping boxes and 20 active ones does almost no work for the sleeping boxes. The cost of island management itself — building and traversing the contact graph — must be profiled; naive adjacency-list rebuilding can cost more than the solver savings it enables.

Practical details:
- **Sleep velocity threshold.** Set too high: bodies sleep while still visibly moving. Set too low: bodies jitter forever just below threshold. A common heuristic: threshold ≈ 0.05–0.1 m/s linear, 0.05–0.1 rad/s angular.
- **Sleep countdown.** Require N consecutive frames below threshold before sleeping (typically 20–60 frames). Prevents micro-jitter from toggling sleep constantly.
- **Wakeup radius.** Some engines propagate wakeup through the island and also wake nearby bodies that are not directly in contact, preventing the weird visual of a sleeping object not reacting to a nearby explosion.

### Solver Tuning

The constraint solver (typically an iterative impulse solver or a sequential impulse solver) has several knobs that dramatically affect simulation quality. These are the levers you pull when a simulation "feels wrong" but is not obviously broken.

**Iteration count.** The solver runs N passes over all contacts per step. More passes = more accurate constraints, slower per step. Box2D's default is 8 velocity iterations and 3 position iterations. Unreal's Chaos and PhysX use similar ranges. For a stack of 20 boxes to be perfectly stable, you may need 20+ iterations (one per box in the stack, roughly). For a flat floor with scattered objects, 8 is usually fine. Tuning: start at the engine default, increase if you see sinking or jitter in tall stacks, decrease if your frame budget is tight.

**Position correction (Baumgarte stabilization).** Constraint solvers let bodies overlap slightly, then push them apart over multiple frames using a position correction term. The Baumgarte parameter β controls how aggressively overlap is corrected. High β: fast correction, but prone to "pop" artifacts (objects suddenly snap apart). Low β: slow, smooth correction, but bodies gradually sink into floors (drift). The standard range is 0.1–0.3. Engines expose this as a "position correction factor" or "slop coefficient."

**Slop (penetration allowance).** A small allowed overlap (typically 1–4 mm in world units) below which no correction force is applied. This prevents constant micro-corrections from introducing jitter. Objects resting on a floor are always penetrating by some tiny amount; slop lets them rest quietly. If you see objects vibrating on a floor, increase slop. If objects visibly sink into floors, decrease it.

**Restitution threshold.** Restitution (bounciness) is only applied when the relative velocity at the contact exceeds a threshold. Below the threshold, the contact is treated as non-bouncy, preventing micro-bounces from objects that "should" be at rest. If coins keep bouncing forever on a table, your restitution threshold is too low. If thrown balls do not bounce at all, it is too high.

**Gravity.** Obvious, but often wrong. If you are working in meters, gravity should be approximately 9.81 m/s². Many tutorials set it to 10 for "nice numbers." This makes all dynamic objects feel slightly floaty. More subtly, if your world scale is wrong (you are working in centimeters but treating units as meters), gravity is off by a factor of 100 and the simulation will either feel like the moon or collapse instantly.

**Warm starting.** The solver can carry over the impulses computed in the previous frame as the initial guess for the current frame. Because contacts between resting objects are similar from frame to frame, the solver converges in far fewer iterations. Without warm starting, a stack of boxes requires many more iterations per frame to stay stable. With warm starting, 4–8 iterations is often enough for the same stack. The cost: you must cache contact impulses and invalidate them when contacts change.

---

## The Workflow (copy this)

This is the production hardening process, in order. Each step builds on the last.

**1. Lock the timestep.**
Replace any variable-delta physics call with an accumulator loop. Choose FIXED_DT based on your target simulation rate. Add a spiral-of-death cap on the accumulator. Verify by logging the number of physics steps per frame — it should almost always be 1, occasionally 2, never more.

**2. Determinize the simulation.**
- Assign stable, sorted body IDs.
- Sort contacts by body-ID pair before each solver pass.
- Replace hash-based data structures in the broad phase with sorted arrays or stable-order trees.
- Set a fixed iteration count; remove early-exit convergence checks.
- If cross-platform determinism is needed: disable fast-math, force SSE2, audit your math library for non-reproducible functions.

**3. Establish a determinism test.**
Write a test that: (a) seeds the simulation with a fixed world, (b) plays back a recorded input sequence, (c) hashes the state (positions, velocities, orientations of all bodies) at every physics tick, (d) asserts that the hash sequence is identical on every run. Run this in CI. A single failed assertion tells you exactly which tick diverged.

**4. Enable CCD on fast bodies.**
Identify bodies whose maximum realistic velocity, multiplied by FIXED_DT, exceeds their minimum dimension. Enable swept CCD or speculative contacts on those bodies. Verify with a high-velocity test: fire a bullet-speed object at a thin wall and confirm it never passes through.

**5. Add sub-stepping where needed.**
Profile your stiff systems (springs, ropes, cloth, vehicles). If they are unstable or require very high iteration counts to remain stable, add sub-steps until stability is comfortable. A good starting point for vehicles: 4 sub-steps. For cloth: 8–16 sub-steps.

**6. Tune sleeping and islands.**
Enable sleeping if your engine supports it. Set velocity thresholds based on your world scale. Stress-test with a large pile of objects: drop 500 crates from height, wait for them to settle, profile. A correctly sleeping pile should have near-zero physics CPU after settling.

**7. Tune solver parameters.**
- Set iteration count based on the tallest stable stack you need.
- Adjust slop to eliminate floor jitter without visible sinking.
- Set restitution threshold to match material feel.
- Enable warm starting.
- Verify gravity matches your world scale.

**8. Run the failure-mode suite.**
Deliberately trigger each classic failure mode (described in Pitfalls below) and confirm your tuning resolves it, or document why the tradeoff is acceptable.

---

## Produce the Artifact

Here is how to actually deliver the lesson handle: a hardened, demonstrably deterministic simulation.

**Part 1: The determinism harness.**

Write a small test scaffold around your simulation (custom or engine-backed). It needs to:
1. Create a reproducible world: same bodies, same positions, same properties, same seed.
2. Replay a fixed input sequence: a list of forces, impulses, or joint targets applied at specific ticks.
3. Record the state hash at every physics tick: a simple hash of all body positions and orientations (pack them into a byte array, run FNV-1a or xxHash).
4. Run the simulation twice (or ten times) from the same starting conditions, same inputs.
5. Assert the hash sequences are identical.

If this test fails, you have a non-determinism bug. The typical culprits are: non-sorted contact lists, a hash map with unstable iteration order, a branch conditioned on an uninitialized float, or a platform-specific math function. Binary-search the input sequence to find the first divergent tick, then add logging at that tick to find the diverging body.

For cross-platform testing, run the same harness on two different machines (ideally different OS or CPU vendor) and compare hash logs. If they differ, you have a floating-point portability problem. The fix path: disable fast-math, force SSE2, and audit transcendentals.

**Part 2: CCD demonstration.**

Set up a test scene: a wall of zero thickness (or one grid unit thick), and a body launched at it with a velocity that would carry it completely through the wall in a single tick. Run once with CCD disabled: the body passes through. Enable CCD: the body stops at the wall. Screenshot or log the body's position to prove it.

**Part 3: Sleeping demonstration.**

Drop 200 bodies into a pile. Record CPU time per physics tick as the simulation runs. Plot it: it should spike at drop, then gradually fall as bodies sleep, eventually flattening near zero. Log the number of awake bodies per tick to confirm the count drops as bodies settle.

**Part 4: Jitter, explosion, tunneling diagnosis.**

Deliberately misconfigure your simulation to trigger each failure mode (see Pitfalls), observe the symptom, apply the fix, and document the before/after. This builds the diagnostic intuition you will use for the rest of your career.

---

## Pitfalls

**1. Variable timestep fed directly to the integrator.**
Symptom: simulation behavior changes with frame rate, unstable at low FPS, unnaturally slow at high FPS.
*Fix:* Implement the accumulator loop. Physics never receives a raw frame delta.

**2. Non-deterministic contact ordering.**
Symptom: identical input sequences produce different results on different runs. Replay systems fail randomly. Network lockstep desyncs.
*Fix:* Sort all contact pairs by a stable body-ID key before every solver pass. Audit all containers in the broad phase for stable iteration order.

**3. Tunneling with fast-moving bodies.**
Symptom: bullets, fast projectiles, and thin walls — objects pass through solid geometry. Often only visible at certain frame rates or on faster machines.
*Fix:* Enable CCD (swept or speculative) on bodies whose velocity × dt > minimum dimension. Do not enable globally — it is expensive.

**4. Solver explosion.**
Symptom: objects suddenly launch at enormous velocity, usually after being stacked or constrained. Often happens when objects deeply penetrate and the position correction impulse overcorrects.
*Fix:* Increase slop to reduce micro-corrections. Reduce Baumgarte β. Increase iteration count so impulses converge smoothly. Check for objects spawned inside other objects (zero-distance contacts produce infinite correction forces).

**5. Sinking into floors.**
Symptom: objects slowly drift downward through static geometry over time, especially in tall stacks.
*Fix:* Increase position iteration count. Enable warm starting so the solver starts from a good guess. Slightly increase penetration allowance and Baumgarte β so corrections are applied more aggressively.

**6. Infinite jitter on resting surfaces.**
Symptom: objects at rest vibrate continuously, costing CPU and looking wrong.
*Fix:* Increase slop (small penetrations do not trigger corrections). Increase sleep velocity threshold. Increase restitution threshold so tiny velocities are not bounced. Check that gravity is applied at the right scale.

**7. Spiral of death.**
Symptom: game freezes or slows to 1 FPS when a spike occurs, then takes minutes to "catch up."
*Fix:* Cap the accumulator at a small multiple of FIXED_DT (e.g., 5 × FIXED_DT). Accept simulation slow-motion briefly rather than freezing.

**8. Sleeping bodies not waking on impact.**
Symptom: a sleeping pile does not respond to a thrown projectile. Objects appear to pass through sleeping bodies.
*Fix:* Ensure sleeping is implemented at the island level, not per-body. A collision with any body in an island must wake the entire island. Also check that CCD is not disabled for dynamic-vs-sleeping pairs.

**9. Cross-platform determinism failure with fast-math enabled.**
Symptom: determinism test passes on one machine, fails on another (different OS, different CPU brand).
*Fix:* Disable `-ffast-math` / enable `/fp:precise`. Force SSE2 floating-point mode. Audit transcendental math calls; replace with deterministic alternatives or lookup tables if bit-identity is required.

**10. Sub-step count too low for stiff springs.**
Symptom: vehicle suspensions or cloth simulations explode or oscillate wildly at normal timesteps.
*Fix:* Increase sub-step count. A good heuristic: the number of sub-steps should be at least dt × sqrt(k/m) / π, where k is spring stiffness and m is mass (this is the stability criterion for explicit Euler on a spring). In practice: 4–16 sub-steps resolves most vehicle and cloth instability.

---

## Terms Used

- **Fixed timestep:** A physics update interval that is always the same duration, independent of frame rate.
- **Accumulator loop:** The pattern of accumulating frame time and consuming it in fixed-size physics steps.
- **Spiral of death:** The failure mode where slow physics steps cause the accumulator to grow faster than it is consumed.
- **Determinism:** The property that the same initial state + same inputs + same code always produces the same output.
- **Lockstep networking:** A multiplayer architecture where all peers simulate the same deterministic world from the same inputs, transmitting only inputs.
- **Rollback networking (GGPO):** A multiplayer architecture that predicts remote inputs, speculatively simulates ahead, and rolls back + replays when the prediction is wrong.
- **Tunneling:** A collision failure where a fast-moving body passes through geometry between discrete collision checks.
- **Continuous collision detection (CCD):** Collision detection that operates over the full time interval of a step, finding the earliest contact, rather than only checking at the endpoint.
- **Swept test:** CCD that analytically computes the time of first contact for a moving shape against static or moving geometry.
- **Conservative advancement:** An iterative CCD algorithm for convex bodies that advances them by safe increments until contact is found.
- **Speculative contacts:** A CCD approximation that generates contact constraints for pairs whose swept bounds overlap, even before they touch.
- **Sub-stepping:** Running multiple physics steps per frame at a smaller timestep, improving stability for stiff systems.
- **Sleeping:** The optimization of excluding bodies below a velocity threshold from integration and solving.
- **Contact island / simulation island:** A connected component of the contact graph; bodies and constraints linked by contacts or joints. The unit of sleeping.
- **Constraint solver:** The algorithm that resolves contact and joint constraints by computing and applying impulses.
- **Gauss-Seidel / Sequential impulse:** An iterative solver that applies one constraint at a time, using updated values immediately in subsequent constraints.
- **Warm starting:** Initializing the solver's impulse guess from the previous frame's solution, dramatically improving convergence.
- **Baumgarte stabilization:** A technique that corrects constraint drift by adding a position-correction velocity term scaled by a factor β.
- **Slop (penetration allowance):** A small allowed overlap below which no position correction is applied, preventing jitter from micro-contacts.
- **Restitution threshold:** A minimum relative velocity below which restitution (bounce) is not applied.
- **Iteration count:** The number of passes the solver makes over all contacts per step; more iterations = more accuracy, more cost.
- **Fast-math / `-ffast-math`:** A compiler flag that allows reordering and FMA fusion of floating-point operations for performance, breaking reproducibility.
- **SSE2:** An x86 instruction set that forces 64-bit floating-point arithmetic, eliminating x87 extended-precision registers.
- **Fixed-point arithmetic:** Representing real numbers as scaled integers (e.g., 1 unit = 65536 internal units). Perfectly reproducible across all platforms.
- **Desyncs:** In lockstep networking, the moment two peers' simulations diverge due to non-determinism.

---

## Going Deeper

You have reached the top of the ladder. The view from here is broad, and the work is never finished. Here is how to keep growing as your own coach.

**Practice:**

- Implement the determinism harness in your own simulation and run it in CI. Every time a test fails, trace it to a root cause. Build a log of your root causes — you will start to recognize the patterns.
- Contribute to or study an open-source physics engine. Box2D (2D), Jolt Physics (3D), and Bullet Physics (3D) are all open, well-commented, and used in production. Jolt in particular has excellent documentation on its island management, CCD, and determinism guarantees.
- Build a two-peer lockstep demo. Even a simple one — two bouncing balls, same inputs on two windows — will surface every determinism problem immediately and permanently.
- Profile sleeping in a large scene. Instrument your engine to count awake bodies per tick and graph it over time. The shape of that graph tells you whether your sleep tuning is correct.
- Deliberately break things. Turn off warm starting and observe how many more iterations you need. Crank up Baumgarte and watch objects pop. Set restitution threshold to zero and watch resting objects bounce forever. Knowing what each knob does when taken to extremes makes you much faster at diagnosis.

**Read:**

- Glenn Fiedler's "Game Physics" series (gafferongames.com) — the "Fix Your Timestep" and "Networked Physics" articles are essential.
- Erin Catto's GDC slides on Box2D's constraint solver and warm starting (2006–2014, all public on his site) are the clearest explanation of sequential impulse solvers that exists.
- The Bullet Physics manual and Jolt Physics documentation for production-grade approaches to CCD, sleeping, and solver tuning.
- "Game Physics Engine Development" by Ian Millington for a ground-up implementation perspective.
- GGPO's documentation and the GDC talks on rollback networking (Tony Cannon's "I Got 99 Problems But Synchronization Ain't One" is a good starting point).

**The final bridge: you are now the solver.**

You started this guide by asking what makes a ball bounce. You understood why springs don't explode (when they don't), how friction emerges from constraints, how collision response is just an impulse calculation, and how joints and ragdolls hang together. You have now reached the point where the engine's failures are legible to you. You can look at a jittering stack and name the parameter to adjust. You can watch a bullet pass through a wall and know which flag to flip. You can read a desync log and reason about which operation lost determinism and why.

That literacy is the thing. Physics engines are not magic boxes. They are deterministic mathematical systems — when you make them so — that trade off accuracy, performance, and stability in measurable ways. Every decision you make going forward is a deliberate tradeoff, not a guess.

The next horizon is research-grade topics: position-based dynamics (XPBD), which trades constraint accuracy for unconditional stability; SPH and grid-based fluid simulation; GPU-parallel solvers that break the sequential-impulse model entirely; machine-learning-assisted physics for animation; and the intersection of physics simulation with differentiable computation for inverse design. None of those frontiers are magic either. They are just the next set of tradeoffs. You now have the foundation to read the papers, understand the mechanism, and make the decisions. Go build something.
