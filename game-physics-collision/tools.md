# Game Physics & Collision: Tools

> The staff engineer's instrument panel for seeing the invisible: contacts, integration error, timestep drift, and the numbers behind the wobble.

Physics is the one subsystem where the bug is almost never in the line of code you're staring at — it's in a normal pointing the wrong way, a penetration depth you never printed, or a `dt` that quietly doubled last Tuesday. The whole discipline of debugging simulation is really the discipline of *rendering the state the simulation refuses to show you*. This page is the instrument panel: what to reach for, how a staff engineer actually drives each tool, the one power move per tool, and — most importantly — the blind spot each one has, because trusting a tool past its blind spot is how you burn a day.

Everything here assumes the vocabulary from [the concepts ladder](./concepts.md): normals and penetration depth (rung 5), the contact manifold (rung 7), the impulse solver and slop (rung 8), the fixed timestep and accumulator (rung 3), and determinism (rung 10). If a term is fuzzy, the [dictionary](./dictionary.md) is the fast lookup.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Debug draw / collider overlay** | "Is the *geometry* what I think it is — the right shape, position, and scale?" | First, always. Before touching math, confirm the shapes on screen match the shapes in the solver. |
| **Contact / manifold visualizer** | "Where exactly is contact being reported, which way does the normal point, and how deep is it?" | The moment a collision *response* looks wrong: things fling, stick, sink, or push sideways. |
| **Deterministic replay + input recorder** | "Can I reproduce this exact explosion on demand, frame for frame?" | Any intermittent bug — jitter, an occasional launch, a tunnel that happens 1 in 50 times. |
| **Frame stepper / time scrubber** | "What did the state look like *one tick before* it went wrong?" | When the failure is a single-tick event too fast to see at real speed. |
| **Timestep / accumulator instrumentation** | "How many physics ticks ran this frame, and what `dt` did each get?" | Frame-rate-dependent weirdness, spiral-of-death suspicion, 'it's fine on my machine' reports. |
| **Energy / momentum probes** | "Is the simulation gaining or losing energy it shouldn't?" | Slow-growing amplitude, orbits that drift, stacks that heat up over minutes. |
| **Solver telemetry (iterations, residual, warm-start hit rate)** | "Is the solver converging, and how hard is it working to get there?" | Soft/spongy stacks, jitter at rest, contacts that never settle. |
| **CPU profiler + broad-phase counters** | "Where is the frame budget going, and how many pairs are we actually testing?" | Frame spikes, scaling cliffs, 'it dies at 400 objects'. |
| **Headless / batch harness** | "Does this input produce the same result across runs, builds, and machines?" | Determinism validation, regression gating, network desync hunts. |

---

## Core tools, deeply

### Debug draw (the collider overlay)

**What it is.** A rendering pass that draws the *physics* representation of the world — collider outlines, AABBs, sphere/capsule wireframes, broad-phase cells — on top of (or instead of) the art. It is the single highest-leverage tool in this domain, and the one beginners skip because "the game looks fine."

**How a staff engineer actually uses it.** Not as a one-off. You wire a persistent toggle early and leave the hooks in the shipped build behind a flag, because the collider and the sprite drifting apart is the most common class of "physics bug" that isn't a physics bug at all — it's an authoring bug. The move is to *stop trusting the art entirely* and only reason about the debug shapes. When a character catches on an invisible corner, you don't theorize about the solver; you turn on the overlay and 80% of the time you see a collider that's a few units bigger than the sprite, an origin offset, or a compound shape with a stray box left in from a copy-paste.

**One power move.** Color-code shapes by state: sleeping bodies one color, awake another, actively-in-contact a third. Now "why won't this body react" and "why won't this stack sleep" become a glance instead of an investigation — you *see* the body that refuses to sleep flickering awake against its neighbor.

**Blind spot.** Debug draw shows you *geometry and position*, never *forces or velocity*. A shape can be drawn perfectly and still be exploding because of a normal or an impulse you can't see. It also renders *end-of-tick* state by default, so it cannot show you the sub-tick sweep where a fast body tunneled — the shape was never *drawn* inside the wall.

### The contact / manifold visualizer

**What it is.** A specialized debug draw that renders the output of the narrow phase: each contact point as a dot, the collision normal as an arrow from that point, and (if you instrument it) the penetration depth as a label or a scaled line. This is where you *see* the MTV from rung 5 and the manifold from rung 7.

**How a staff engineer actually uses it.** The normal arrow is the thing. A staggering share of response bugs — objects that shoot sideways, climb walls, or get sucked into surfaces — are a normal pointing the wrong direction or along the wrong axis (SAT returned an edge axis instead of a face axis). You watch the arrow at the instant of the bad behavior. A normal that points *along* a surface instead of *out* of it, or one that flips direction frame-to-frame, is a smoking gun that sends you straight into the narrow-phase code rather than the solver. Second: you watch the *number* of contact points. A resting box that should have a two-point (2D) or four-point (3D) manifold but is reporting a single flickering point will jitter no matter how good your solver is — the bug is upstream, in manifold generation or contact caching.

**One power move.** Persist contact points for a few frames (a short trail) instead of clearing them every tick. Contact *identity* is what warm-starting depends on; if the visualized points teleport around a resting face every tick rather than staying put, your contact IDs aren't stable, warm starting is doing nothing, and *that* is your jitter — a conclusion you'd never reach from a single-frame snapshot.

**Blind spot.** It shows you the contact the engine *found*. It says nothing about the contact it *missed* — the tunneling case, or the deep-penetration case where SAT picked the wrong (shallowest) axis and produced a plausible-looking-but-wrong normal. A confident, stable, wrong arrow looks exactly like a correct one.

### Deterministic replay and the input recorder

**What it is.** A harness that records the exact input stream (and seed, and starting state) and can re-drive the simulation to produce a bit-identical run. It converts a heisenbug into a fixture.

**How a staff engineer actually uses it.** This is the tool that separates people who *fix* intermittent physics bugs from people who *pray* about them. The instant someone reports "sometimes the ragdoll launches into orbit," the goal is not to understand the launch — it's to *capture* one. You record continuously in the background (a ring buffer of the last N seconds of input is cheap), and when the bad event happens you dump the buffer. Now you have a seed you can replay a hundred times, step through, and bisect against. Determinism (rung 10) isn't just a networking feature — it's the debugging superpower that makes every other tool on this page repeatable.

**One power move.** Bisect *in the replay*, not in the code. Once you can reproduce, binary-search the *time axis*: replay to frame 5000, is the state already corrupt? To 2500? You corner the exact tick the invariant first breaks, often in three or four replays, and only *then* open the debugger — pointed at one specific tick instead of a live, unreproducible mess.

**Blind spot.** Replay is only as deterministic as your simulation. If the bug *is* non-determinism — cross-platform float drift, iteration order tied to pointer addresses or hash ordering, an uninitialized read — then replay on the *same* machine may reproduce perfectly while the actual field bug lives in the *divergence between* machines, which a single-machine replay is structurally blind to. When replay "can't reproduce" a field desync, that failure to reproduce is itself the finding.

### The frame stepper / time scrubber

**What it is.** Manual control over the simulation clock: pause, single-tick advance, and ideally scrub backward through recorded states. It turns a real-time event you can't perceive into a slideshow you can inspect.

**How a staff engineer actually uses it.** Physics disasters happen in one tick — a body is fine, then it's at coordinates of 1e18. At 60 Hz you will never see the transition. You reproduce (via replay), scrub to just before the blow-up, and single-step *into* it, watching the manifold visualizer and the state probes tick by tick. The failure almost always announces itself one tick early: a penetration depth that suddenly spikes, a normal that flips, a velocity that jumps an order of magnitude *before* the position does. That one-tick-early signal is the actual root cause; the explosion is just its echo.

**One power move.** Pair the stepper with a *conditional* pause — auto-break the sim the tick any body's speed, penetration, or position crosses a sane threshold. Instead of hunting for the bad frame, the simulation freezes itself on it and hands you the crime scene intact.

**Blind spot.** Stepping changes timing. Anything coupled to *wall-clock* time rather than sim time (a threaded job, an async asset load, a frame-rate-dependent input smoother) behaves differently under the stepper than at speed — so a bug that only manifests under real-time scheduling can vanish the moment you pause, which is itself a clue that the bug is in the timing layer, not the physics.

### Timestep / accumulator instrumentation

**What it is.** A readout of the loop from rung 3: how many fixed ticks ran this render frame, the leftover accumulator, the raw frame `dt`, and any clamping that fired. Often just an on-screen graph.

**How a staff engineer actually uses it.** When someone says "it's floaty" or "jumps are higher on the fast PC," this graph is the first thing up. You're looking for two pathologies. One: `dt` being fed variably into what should be a fixed step — the tell is jump height or projectile range changing with frame rate, and the graph shows a wandering per-tick `dt` instead of a flat line. Two: the spiral of death — one slow frame triggers several catch-up ticks, which slow the next frame further; the graph shows ticks-per-frame climbing (2, 3, 5, 8...) until the clamp saves you or the game stalls. Seeing *ticks-per-frame* directly turns a vague "it stutters under load" into "we're running 6 physics ticks per render frame and blowing the budget."

**One power move.** Log the accumulator leftover and the interpolation alpha together. Micro-stutter on a perfectly steady frame rate is usually not the physics at all — it's the *render interpolation* between ticks being wrong (extrapolating instead of interpolating, or using the wrong alpha), and seeing a healthy fixed `dt` next to a jittery alpha tells you to stop debugging the solver and go fix the renderer's tween.

**Blind spot.** It tells you *how time was diced*, never whether the *integrator* using those slices is correct. A perfectly flat fixed `dt` will still let an explicit-Euler stiff spring explode (rung 2's pathology). Clean timestep telemetry can coexist with a fundamentally unstable integration scheme.

### Energy and momentum probes

**What it is.** A running readout of conserved (or near-conserved) quantities — total kinetic + potential energy of a closed subsystem, total linear/angular momentum. Cheap to compute, brutally diagnostic.

**How a staff engineer actually uses it.** Slow-motion bugs — a stack that heats up and disassembles over sixty seconds, an orbit that spirals out over minutes, a pendulum that gains amplitude — are invisible frame to frame and obvious on an energy plot. A monotonically *rising* energy line in a system with no energy input is the signature of an integration or solver defect injecting energy (classic explicit-Euler symptom, or an over-eager Baumgarte correction from rung 8 pushing bodies apart with more velocity than the penetration warrants). A *falling* line where it shouldn't means excess damping. The staff move is to treat these curves as invariants you *assert on*, the same way you'd assert on a checksum.

**One power move.** Wire an energy/momentum assertion into your headless test suite: run a known closed scenario (two bodies bouncing elastically, restitution 1, no friction) for 10,000 ticks and fail the build if total energy drifts beyond a tolerance. This catches a whole class of integrator and solver regressions that no unit test on a single tick ever would.

**Blind spot.** Energy is a *global aggregate*. It tells you the system is bleeding or gaining energy but not *which body, which contact, or which line* is responsible — a rising curve narrows *what kind* of bug you have, not *where* it is. And with restitution < 1 or friction present, energy *should* decrease, so the probe only cleanly diagnoses the conservative sub-cases you deliberately construct.

### Solver telemetry

**What it is.** Instrumentation of the sequential-impulse solver from rung 8: iterations run, the residual (how far from satisfied the constraints still are after the last iteration), warm-start hit rate, and per-contact accumulated impulse.

**How a staff engineer actually uses it.** Jitter and sponginess at rest are solver-convergence stories, and this telemetry tells you which. A residual that's still large after your iteration cap means the solver *ran out of budget* before satisfying the stack — the fix is more iterations or better warm starting, not a different algorithm. A warm-start hit rate near zero means contact IDs aren't stable across ticks (tying back to the manifold visualizer finding), so every tick starts cold and the stack visibly settles-then-sags each frame. A staff engineer reads these numbers *before* touching solver constants, because tuning slop and Baumgarte blind is how you trade jitter for sinking and back forever.

**One power move.** Plot residual-vs-iteration for a single hard frame. If it's dropping fast then flattening, you're near convergence and a couple more iterations finish the job cheaply. If it's flat from iteration one, more iterations won't help — you have a modeling problem (an over-constrained configuration, a mass ratio that's too extreme, a bad contact) and you should go fix *that* instead of cranking the iteration count and burning frame budget for nothing.

**Blind spot.** Convergence telemetry assumes the *inputs* to the solver are correct. A solver can converge beautifully to a wrong answer if the manifold, normal, or masses fed to it are wrong. Green solver numbers do not mean correct physics — only *self-consistent* physics.

### CPU profiler and broad-phase counters

**What it is.** A sampling/instrumenting profiler plus domain-specific counters: broad-phase pair count, narrow-phase test count, active vs sleeping body count, contacts per island.

**How a staff engineer actually uses it.** Physics performance is dominated by *pair explosion* (rung 6's O(n²) monster), not by the arithmetic in any one test. So the first number a staff engineer looks at is not a flame graph — it's the *candidate pair count* out of the broad phase. If narrow-phase time is high, the question is almost never "is my SAT slow"; it's "why is the broad phase handing narrow phase 50,000 pairs." A broad phase that's degenerated (everything in one grid cell, a sweep-and-prune with a bad axis, a BVH that's gone stale) shows up as a pair count wildly out of proportion to the visible clustering.

**One power move.** Track the *ratio* of narrow-phase tests to actual collisions. A healthy broad phase culls hard — most candidate pairs should survive to narrow phase and *collide*. A ratio where you run 50,000 narrow tests to find 200 real contacts means the broad phase isn't culling and *that's* your perf bug, independent of how fast any single test is.

**Blind spot.** The profiler tells you where *time* goes, not where *correctness* went. It will happily show you a fast, smooth 0.8 ms physics frame that is producing subtly wrong results. And sampling profilers *miss* the rare catastrophic frame — the one tick that ran CCD on 400 bodies and spiked — because it's a statistical outlier the sampler steps right over; you need per-frame max-time tracking, not averages, to catch spikes.

### The headless / batch harness

**What it is.** The simulation running with no renderer, no window, driven by scripted input at controlled speed — usable in CI, runnable thousands of times, comparable run-to-run and machine-to-machine.

**How a staff engineer actually uses it.** This is where determinism (rung 10) stops being a claim and becomes a *test*. You run a scenario headless on two build configs, two platforms, or the same platform twice, and diff the state hash tick by tick. The first tick where the hashes diverge is the exact location of your non-determinism — a far more precise instrument than any live playtest. It's also the home for the energy-invariant assertions and the "does this input still produce this result" regression suite that guards against solver-tuning changes silently altering game feel.

**One power move.** Hash the full simulation state every tick and store the hash sequence as a golden file. Now *any* change — a refactor, a compiler upgrade, a "harmless" reordering of a loop — that perturbs the simulation shows up as a golden-file diff at the exact tick it first bites, turning invisible determinism regressions into ordinary failing tests.

**Blind spot.** Headless removes the renderer, the real input timing, and often the threading of the shipping build — so it cannot catch bugs that live in exactly those layers (render interpolation, wall-clock-coupled input, race conditions between the render and physics threads). A scenario that's perfectly deterministic headless can still desync in the real game if the *coupling* to the outside world is where the non-determinism enters.

---

## Choosing under pressure

**"Objects are jittering / vibrating at rest."** Contact visualizer first — count and stability of contact points. Stable multi-point manifold? Go to solver telemetry (residual, warm-start hit rate). Flickering single point? It's manifold generation or contact IDs, upstream of the solver. Only touch slop/Baumgarte constants after you've confirmed the solver is actually converging on a *good* manifold. See [L08](./lessons/L08-collision-response-restitution-friction.md).

**"It explodes / launches to infinity."** Deterministic replay to capture it, then frame stepper with a conditional break on a sanity threshold to freeze the tick *before* the blow-up. Read the manifold and velocity probes on that one tick. The one-tick-early signal (a spiking penetration, a flipped normal, a huge impulse) is the root cause. Suspect a deep-penetration wrong-axis pick (rung 7) or an energy-injecting correction (rung 8).

**"Feels different / breaks at different frame rates."** Timestep instrumentation first — is a variable `dt` leaking into the fixed step, or is ticks-per-frame spiraling? Then the accumulator/alpha readout to split "physics is wrong" from "render interpolation is wrong." See [L03](./lessons/L03-semi-implicit-euler-and-fixed-timestep.md).

**"Fast objects pass through walls."** This is tunneling, and no amount of contact visualization helps because the contact was *never generated* — the shape was never drawn inside the wall. Confirm with the stepper (scrub the trajectory across the surface tick by tick to see the position jump the wall), then it's a CCD / swept-test question, not a detection-tuning question. See [L10](./lessons/L10-stable-deterministic-simulation-at-scale.md).

**"It dies at N objects."** Profiler and broad-phase counters. Look at candidate pair count and the narrow-tests-to-real-collisions ratio *before* the flame graph. The bug is almost always a degenerate broad phase, not slow narrow-phase math. See [L06](./lessons/L06-broad-phase-narrow-phase-and-raycasts.md).

---

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. Physics bugs are single-tick, unreproducible, and invisible in the art — the exact profile of bug you *cannot* debug reactively. So you build the instrument panel *before* you need it, and you leave it in.

- **Wire debug draw on day one, behind a persistent toggle, and never remove it.** Collider overlay, AABBs, broad-phase cells, contact points with normal arrows, and sleep-state coloring. This one investment pre-solves the largest category of "physics bugs" (which are authoring bugs) at a glance. Leave the hooks in the shipping build behind a flag — the bug you can reproduce on the QA machine but not yours needs the overlay *there*.

- **Record input continuously into a ring buffer from the start.** Determinism plus a background recorder means every field bug arrives with a reproduction attached. Retrofitting a recorder *after* the intermittent bug report is how you spend a week failing to reproduce. Design the sim to be replay-driven from the beginning; it's nearly free early and nearly impossible to bolt on late.

- **Compute energy/momentum probes and full-state hashes even when nothing's wrong.** Cheap to compute, and they turn slow drift and determinism regressions into CI failures at the tick they first appear instead of playtest mysteries months later. The golden-hash test is the single best guard against a solver-tuning change silently wrecking game feel.

- **Expose timestep, accumulator, and solver telemetry as an always-available on-screen graph.** Ticks-per-frame, per-tick `dt`, interpolation alpha, iterations, residual. When the "floaty on the fast PC" report comes in, you want to *read the answer*, not start instrumenting from scratch mid-incident.

- **Stand up the headless harness before you need cross-platform determinism.** Because the day you discover a network desync is the worst possible day to *start* building the tick-by-tick state-diff tool that finds it. Have it ready, seeded, and hashing.

The pattern across all five: the tools that find physics bugs must exist *before* the physics bug, because the bug itself is a one-frame event that leaves no trace in the thing you can see. Build the panel while it's calm.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook that drives these instruments
- [The concepts ladder](./concepts.md) — the ten rungs these tools serve
- [The dictionary](./dictionary.md) — fast lookup for any term above
- [../profiling-benchmarking/_index.md](../profiling-benchmarking/_index.md) — the general discipline behind the CPU-profiler and broad-phase-counter work
- [../game-performance-optimization/_index.md](../game-performance-optimization/_index.md) — frame-budget and scaling concerns when physics is the bottleneck
- [../game-engines/_index.md](../game-engines/_index.md) — what the mature engines' built-in physics debuggers give you for free
