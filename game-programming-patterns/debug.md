# Game Programming Patterns: Debugging at Staff Level

> The bugs in a pattern-driven game engine live in the *seams between patterns* — the loop, the update order, the event graph, the cache — and cornering them is about reading structure, not reading lines.

Ordinary application bugs are mostly *what*: wrong value, wrong branch. The characteristic bugs of a pattern-heavy real-time engine are mostly *when* and *who*: a value that is correct on frame 41 and wrong on frame 42, a change with no visible cause, a slowdown with no visible cost. This playbook is about those. It assumes you have read [Tools](./tools.md) — the instruments are named there; here is how a staff engineer *sequences* them.

---

## How this layer fails

The failure modes below are specific to this canon. Learn to recognize each by its silhouette.

**Timing failures (the Game Loop, [L01](./lessons/L01-foundations-and-the-game-loop.md)).** The **spiral of death**: a frame that takes longer to simulate than the wall-clock time it represents, so the accumulator grows every frame and the game falls permanently behind. **Frame-rate-dependent simulation**: movement or physics that multiplied by a fixed constant instead of `dt`, so the game plays faster on faster hardware — invisible on your dev machine, catastrophic in the field. **Timestep non-determinism**: a variable timestep feeding a system that assumed a fixed one, so results differ run to run.

**Update-order & iteration failures (the Update Method, [L02](./lessons/L02-the-update-method.md)).** **Mutate-during-iteration**: an entity's `update` adds or removes entities from the very list being iterated, so the iterator skips or double-visits. **Order-dependent reads**: object A reads a position B hasn't updated yet this frame, so behavior flips the day someone reorders the list. **Stale reads**: half the world updated, half not, and a system reads across the seam.

**State-machine failures ([L04](./lessons/L04-state-machines.md)).** **Stuck states**: an entity enters a state with no valid exit transition. **Skipped entry/exit actions**: a transition that bypasses `exit()`/`enter()`, leaking whatever the state was supposed to clean up. **Pushdown stack leaks**: pushes without matching pops, so the state stack grows and the character never returns to where it was.

**Decoupled-communication failures ([L06](./lessons/L06-decoupling-communication.md)).** The **lapsed-listener**: a subject still holds a reference to an observer that was destroyed — a notification into freed memory, or a slow leak. **Re-entrant notification**: an observer's handler triggers another notification mid-notification, corrupting the observer list or recursing. **Event-queue latency**: an event enqueued this frame but processed next, so two systems disagree about the current state. **Feedback loops**: event A handled by firing event B whose handler fires A.

**Data-driven failures ([L07](./lessons/L07-data-driven-content.md)).** **Flyweight aliasing**: something wrote to *intrinsic* (shared) state, so mutating one instance mutates all of them. **Shallow-clone sharing**: a Prototype clone that shares a mutable sub-object with its template. **Bad table rows**: a data table row with a typo or out-of-range value that no compiler ever checked.

**Performance/hardware failures ([L09](./lessons/L09-performance-and-the-machine.md)).** **Cache-miss stalls**: pointer-chasing through scattered heap objects, a loop that is slow despite trivial work. **Dirty-flag staleness**: a mutation path that forgot to set the dirty flag, so derived data is silently stale. **Double-buffer tearing**: reading and writing the same buffer in one step, so early-updated objects see a different world than late ones. **O(n²) proximity**: all-pairs checks that were fine at 100 entities and melt at 10,000, the problem a Spatial Partition ([L08](./lessons/L08-spatial-partition.md)) exists to solve.

**VM failures ([L10](./lessons/L10-bytecode-and-the-whole-toolkit.md)).** Unbounded bytecode cost (a script with no instruction budget), stack under/overflow, malformed instruction streams.

---

## The triage sequence — the first fifteen minutes

Order matters because each step *shrinks the space* the next step searches. Do them in order; skipping ahead is how you spend an hour profiling a correctness bug.

**1. Classify: timing or logic?** Open the frame-time graph before anything else. A bug that *looks* like wrong behavior can be a hitch (a frame so long the player's input was dropped), and a bug that looks like a slowdown can be a logic error spawning ten thousand phantom entities. The graph separates these in one glance, and they need completely different tools. This is first because getting it wrong sends you down the wrong branch for the whole session.

**2. Determinism check: does it reproduce?** Can you make it happen on command? If input is reified as commands and the sim is deterministic, capture a replay *now*, before you change a thing — a bottled repro is worth more than any hypothesis. If it *won't* reproduce deterministically, the hidden non-determinism is itself a lead: an unseeded RNG, a wall-clock read in the sim, a `HashMap` iteration order, a thread race.

**3. Localize to a pattern, not a line.** Which subsystem's silhouette does this match? "Changed with no local cause" → decoupled communication. "Only at certain frame rates" → the loop / missing `dt`. "Slow loop, trivial work" → data locality. "All the instances changed together" → Flyweight aliasing. You are matching the bug to the failure taxonomy above, which tells you which tool to open third.

**4. Only now, the specific tool.** Sampling profiler, event trace, data breakpoint, debug overlay — chosen because steps 1–3 already told you the *kind* of bug. You have gone from "the game feels wrong" to "an event is being processed a frame late" without yet reading a line of the handler.

---

## Localizing the fault — cutting the search space in half

Bisection in a game engine is rarely a `git bisect` over commits (though that too). The high-value bisections here are over *runtime structure*:

- **Bisect the update list.** If a bug depends on update order, disable the first half of the entity list's updates, see if the bug survives, and binary-search from there. The half that makes the bug vanish contains the guilty interaction.

- **Bisect the command log.** With a deterministic replay, the bug is a suffix of the command stream. Truncate the log at the midpoint, replay, and ask whether the bad state still appears. Halve until you have the single command that tips the world over. This is the most powerful bisection in the domain because it isolates *cause* in time, not just in code.

- **Toggle the structure off.** Suspect the Spatial Partition is dropping neighbors? Replace it with a brute-force O(n²) scan and see if the bug disappears. If it does, the bug is in the *structure's bookkeeping* (insertion, cell hashing, movement updates), not in the query logic — a huge cut. Same move for Data Locality: swap SoA back to AoS; if correctness returns, the bug is in your layout conversion, not your algorithm.

- **Bisect by subsystem via the Service Locator.** Swap services (audio, analytics, AI) for null implementations one at a time. The one whose absence makes the bug vanish owns it. This works precisely because Service Locator ([L06](./lessons/L06-decoupling-communication.md)) gave you a swap point — a payoff of the pattern most people only think of as decoupling.

- **Toggle fixed vs. variable timestep.** If a bug only appears under variable timestep, it is a determinism or `dt` bug by construction. Forcing a fixed step to make it disappear confirms the category before you have read any physics code.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each.

**The frame-rate-dependent heisenbug.** Works flawlessly at 60 fps, breaks at 30, does something *else* at 144. The cause is almost always a simulation step that assumed a frame rate — a constant where a `dt` belonged, or an accumulator that clamps wrong. **How you corner it:** the frame-time graph overlaying sim-time against render-time is the tell; the moment they diverge you have the frame. Then force the frame rate to the breaking value (cap it, or step the loop manually) so the bug is no longer intermittent, and read the arithmetic in the hot update for a bare constant that should be `* dt`.

**Mutate-during-iteration that only crashes sometimes.** An entity that removes another entity from the update list works fine — until the removed entity happens to sit at exactly the iterator's current position, on exactly the frame something dies there. **How you corner it:** a conditional breakpoint on the removal call, filtered to fire only during iteration, catches the exact overlap. The fix is structural, not local: defer all mutations to end-of-frame, or iterate a snapshot. Chasing the individual crash site is a trap because the crash location moves.

**The lapsed-listener use-after-free.** An observer is destroyed but never unsubscribed; the subject keeps notifying it. Sometimes a crash, sometimes a slow corruption as the notification writes into recycled memory. **How you corner it:** a data breakpoint on the observer list, or the event trace showing a notification delivered to an object that logged its own destruction earlier. The staff-level fix addresses *lifetime as a policy* — subjects hold weak references, or observers unregister in their destructor as an enforced contract — not one missing `unsubscribe`.

**Flyweight / shared-state aliasing.** "All the trees turned red." Someone mutated *intrinsic* state that every instance shares by reference, believing it was per-instance. **How you corner it:** a data breakpoint on the shared intrinsic object catches the errant write with the guilty stack intact. This is nearly impossible to find by reading code because the write site looks innocent — it is operating on what it thinks is its own copy.

**Dirty-flag staleness.** A transform, a cached path, a derived total reads correct *most* of the time and wrong after one specific mutation path — the path that forgot to set the dirty flag ([L09](./lessons/L09-performance-and-the-machine.md)). **How you corner it:** compare the cached value against a freshly recomputed one every frame in a debug build and assert on mismatch. The assert fires on the exact frame and mutation that skipped the flag, converting a silent staleness into a loud, located failure.

**Double-buffer tearing.** Objects updated early in a step see next-frame state; objects updated late see this-frame state, because the code reads and writes one buffer. Manifests as order-dependent jitter or asymmetric interactions. **How you corner it:** the symptom's dependence on update *order* is the fingerprint — shuffle the update order and watch the artifact change. The fix is the pattern itself: a read-only current buffer and a write-only next buffer, swapped at step end.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"It's a rendering bug."** You *see* the wrong thing, so you blame the renderer — but you are seeing the faithful render of a wrong simulation. Update-order and double-buffer bugs almost always masquerade as visual bugs. Check the sim state (log the actual values, don't trust your eyes) before touching render code.

- **"The GPU is the bottleneck."** A stall gets blamed on the graphics card when the frame-time graph, split into CPU and GPU tracks, shows the CPU finished late and the GPU was starving. Most "graphics" performance problems in a pattern-heavy engine are CPU-side: a slow update, an O(n²) query, a cache-thrashing loop.

- **"Function X is the hot spot, optimize X."** The profiler's flat self-time list names the victim, not the culprit. `distance()` is hot because an all-pairs loop calls it a million times — optimizing `distance()` buys nothing; replacing the loop with a Spatial Partition buys everything. Always walk *up* the stack to the caller.

- **"This function is slow, it must be doing too much work."** When the work is trivial arithmetic but the function is expensive, the instinct to optimize the *code* is wrong — the cost is memory access, not computation. A cache-counter profiler redirects you from the algorithm to the data layout.

- **"It's a compiler bug."** When a bug vanishes the moment you attach the debugger or add a log line, people reach for "the compiler miscompiled it." It is almost always a race or a timing window that the debugger's overhead perturbs — a heisenbug, not a compiler bug. The disappearance under observation *is* the diagnosis: look for shared mutable state across threads or an ordering assumption.

- **"The physics is jittery, fix the physics."** Jitter is far more often an *interpolation* or *timestep* problem — rendering un-interpolated fixed-step state, or a variable step feeding a fixed-step system — than a bug in the physics math. Check the loop's render interpolation before you touch the solver.

---

## When to stop debugging

A staff engineer knows that in a live or shipping build, **root cause is not the first priority — stability is.** The judgment call is when to stop excavating and stabilize.

**Mitigate first when the bleeding is ongoing.** If players are hitting a spiral of death, clamp the accumulator so the loop caps catch-up and recovers, *then* find why frames got slow. If a data-table row is crashing spawns, roll the table back to the last good version — data reverts are instant and low-risk precisely because Type Object ([L07](./lessons/L07-data-driven-content.md)) moved content out of code. If one subsystem is corrupting state, swap it for its null implementation through the Service Locator to isolate it live. Each of these buys you a stable game and an unhurried investigation.

**Roll back rather than root-cause when** the bug arrived with a known recent change and the blast radius is wide. Reverting the change restores players faster than any diagnosis, and you can reproduce and root-cause the reverted change offline at your own pace.

**But preserve evidence while you stabilize — this is the part juniors skip.** Before you clamp, revert, or disable anything:

- **Capture the command replay and the seed.** The deterministic repro is the one artifact that survives a rollback. Without it, mitigating the symptom can erase your only path to the cause.
- **Snapshot the frame-time trace and any event log** covering the incident window. These are gone the moment you restart with the fix.
- **Record the exact build, data-table version, and config** that exhibited it. "It happened in prod" is not reproducible; "it happened in build 4412 with table v37 at 30 fps on this input stream" is.

The discipline: mitigation and investigation are two jobs, and doing them in the wrong order — investigating while players suffer, or mitigating while evidence evaporates — is the mistake. Stabilize the game, preserve the repro, *then* root-cause in peace.

---

## See also

- [Tools](./tools.md) — the instrument panel these moves depend on
- [Concepts ladder](./concepts.md) — the patterns whose seams these bugs live in
- [../debugging/_index.md](../debugging/_index.md) — debugging as a general discipline
- [../game-performance-optimization/_index.md](../game-performance-optimization/_index.md) — the performance failure modes in depth
- [../game-architecture/_index.md](../game-architecture/_index.md) — the structural decisions behind these failures
