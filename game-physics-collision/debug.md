# Game Physics & Collision: Debugging at Staff Level

> Physics doesn't crash — it *lies*. The playbook for when the stack breathes, the bullet ghosts through the wall, and it only happens on the other guy's machine.

Most subsystems fail loudly: a null pointer, a stack trace, a red test. Physics fails *plausibly*. A stack that's slowly disassembling looks like a design choice for ten seconds. A body sinking half a unit into the floor looks fine until someone stands on it. A simulation that diverges across two machines runs perfectly on both. This is what makes physics debugging its own discipline — the failures are visual, analog, single-tick, and often invisible in the thing you're allowed to see (the art). This playbook is how a staff engineer corners them anyway.

It assumes the [concepts ladder](./concepts.md) vocabulary and the instrument panel in [tools.md](./tools.md). The two documents are a pair: this one is *what to look for*, that one is *what to look with*.

---

## How this layer fails

Physics and collision bugs cluster into a small number of characteristic failure modes. Naming them precisely is half the battle, because each mode points at a *different rung* and a *different fix*, and the whole trap of this domain is that they *look alike* on screen.

- **Explosion (blow-up).** A body's velocity or position rockets to absurd values in a tick or two — coordinates in the millions, NaNs propagating outward. Causes: an energy-injecting integrator (explicit Euler on a stiff spring, rung 2/3), a deep-penetration case where the response applies an enormous correction, a divide-by-zero mass, or two constraints fighting. The signature is *sudden and exponential*.

- **Jitter (buzz / vibration).** Bodies at rest visibly shake, hum, or flicker between two positions. Causes: solver non-convergence (too few iterations, no warm starting, rung 8), an unstable contact manifold (flickering point count), or Baumgarte correction fighting gravity each tick. The signature is *sustained, small-amplitude, and at rest* — energy neither grows nor dies, it oscillates.

- **Sinking (mushy contact).** Bodies slowly interpenetrate — a box settles a bit into the floor, a stack compresses. Causes: too little positional correction, too much slop, or a solver that can't keep up with the load. The signature is *penetration that grows then stabilizes at a wrong resting depth*. It is the exact trade-off partner of jitter — overcorrect and you buzz, undercorrect and you sink.

- **Tunneling (pass-through).** A fast or thin object passes entirely through a surface in one tick because discrete detection only samples the end-of-tick position (rung 5). The signature is *the faster it moves, the more it leaks* — and it's invisible to contact debugging because the contact was never generated.

- **Sticking / catching.** A character or body snags on a surface it should slide along — hangs on a seam between two floor tiles, catches on an inside corner. Causes: a wrong or flipped normal, an internal edge in a mesh reporting a contact, or a collide-and-slide loop (rung 9) that doesn't project the remaining motion correctly. The signature is *motion arrested at a specific geometric feature*.

- **Drift / non-determinism.** Two runs from identical inputs diverge — the same replay ends differently, or two machines desync in a lockstep game (rung 10). Causes: cross-platform float differences, iteration order tied to memory layout or hash ordering, an uninitialized read, or wall-clock coupling. The signature is *reproducible only in aggregate* — perfect on each machine, different between them.

- **Ghost / phantom contacts.** Bodies react to collisions that shouldn't exist — bumping over invisible seams, jittering on flat ground. Usually internal mesh edges or stale contacts in the cache firing when they shouldn't.

The staff skill is *pattern-matching the visual to the mode in the first three seconds*, because the mode dictates which rung you open and which tool you reach for. Explosion → integrator/response. Jitter → solver. Sinking → correction constants. Tunneling → CCD. Sticking → normals. Drift → determinism discipline.

---

## The triage sequence

The first fifteen minutes decide whether you spend an hour or a day. The order below is deliberate — each step either localizes the bug or rules out an entire class, cheapest and most-common-cause first.

**First: is the geometry what you think it is?** Turn on the collider overlay *before any theorizing*. A staggering fraction of "physics bugs" are authoring bugs — a collider scaled wrong, offset from its sprite, a stray box in a compound shape, a mesh with flipped winding. This check costs ten seconds and pre-empties the most common bucket. You do it first because if the *shapes* are wrong, every downstream analysis of forces and solvers is wasted effort chasing a phantom. Never debug the math until you've confirmed the geometry.

**Second: can you reproduce it on demand?** If the bug is intermittent, *stop trying to understand it* and capture it into a deterministic replay. An unreproducible physics bug is nearly unsolvable — the events are single-tick and unrepeatable by hand. Converting it to a fixture you can replay a hundred times is worth more than any amount of staring. This is second because the rest of the sequence (stepping, bisection) *requires* reproducibility to function.

**Third: what did the tick *before* the failure look like?** Physics disasters are one-tick events; the visible explosion is the echo of a corruption that happened the tick before. Reproduce, scrub to just before the failure, and single-step *into* it watching the manifold and state probes. The root cause announces itself one tick early — a penetration that spikes, a normal that flips, a velocity that jumps *before* the position does. You look here third because you now *can* (you have a repro), and because this is where the actual causal event lives, as opposed to its downstream symptom.

**Then: match the mode and branch.** With geometry confirmed, a repro in hand, and the failing tick isolated, you pattern-match to the failure taxonomy above and dive the specific rung. Jitter sends you to solver telemetry; explosion to the integrator and response math; tunneling to swept tests; drift to the headless state-diff.

The discipline is *resisting the urge to jump to step four first*. The instinct under pressure is to theorize about the solver immediately. But most of the time the geometry check (step one) or the "it's a one-tick-early event" insight (step three) ends the investigation before you ever open the solver — and skipping to the math means debugging a problem that was never in the math.

---

## Localizing the fault

The core question in any hard physics bug is *where in this pipeline did the state first go wrong*, and the pipeline is long: authoring → broad phase → narrow phase (manifold + normal) → solver → integrator → next tick's state. Bisection is how you cut that search space in half.

**Bisect the pipeline stages.** The state flows through fixed stages each tick. Instrument the *boundaries*: is the manifold correct coming out of narrow phase but the velocity wrong after the solver? Then the bug is in the solver, and you've eliminated four other stages. Is the manifold *itself* wrong? Then it's narrow phase or upstream, and the solver is innocent. Print or assert the state at each stage boundary for the one failing tick and you halve the pipeline with each check.

**Bisect time.** Once you can reproduce, binary-search the *tick axis*. Replay to tick 5000 — is the invariant already broken? To 2500? You corner the exact tick the state first violates an invariant (a penetration exceeds sane bounds, energy jumps, a velocity goes non-finite) in a handful of replays. This is dramatically faster than watching a live run, and it hands the frame stepper an exact target.

**Bisect the scene.** If a scene with 300 bodies misbehaves, halve it. Does the bug survive with 150? With 10? With 2? Physics bugs often reduce to a *specific pair* or a *specific configuration* — two bodies with an extreme mass ratio, one collider with a bad edge. Deleting bodies until the bug vanishes localizes it to the last few you removed. The endgame is a *minimal reproduction*: the smallest scene that still fails, which usually makes the cause self-evident.

**Bisect the parameters.** Set restitution to zero — does the bounce bug survive? Set friction to zero — does the sticking survive? Freeze rotation — does the spin-out survive? Each parameter you neutralize either kills the bug (localizing it to that mechanism) or doesn't (exonerating it). This is how you separate a friction bug from a normal bug from a restitution bug when they all *look* like "it moves wrong."

**Bisect platforms/builds (for drift).** Non-determinism is localized by diffing tick-by-tick state hashes between the two divergent contexts — two machines, two build configs, debug vs release. The *first* tick where the hashes differ is the exact operation that diverged, converting a vague "they desync eventually" into "these two floats differ after this specific computation on this tick."

The meta-move: every bisection replaces a *vague* question ("why is physics wrong") with a *sharp* one ("why does the solver produce this velocity from this correct manifold on this tick"). Sharp questions have findable answers.

---

## The hard bugs

These are the classic nightmares — the ones that eat days. Each gets its own cornering strategy.

**The heisenbug that vanishes under the debugger.** The stack explodes at full speed but is perfectly stable when you pause and step. This almost always means the bug is *timing-coupled*: a variable `dt` leaking into the fixed step, a spiral-of-death catch-up burst, a race between the render and physics threads, or wall-clock-coupled input. The corner: don't fight it in the stepper. Go to the *timestep instrumentation* and watch ticks-per-frame and per-tick `dt` at full speed. The bug lives in the *time-slicing layer*, not the physics math — the physics is a correct function being fed a wrong `dt` or being run a wrong number of times. Reproduce it by artificially injecting frame spikes rather than trying to catch it live.

**The cross-platform desync.** Lockstep or rollback netcode drifts apart even though each machine is internally deterministic (rung 10). The cause is almost always floating-point: different SIMD rounding, `-ffast-math`-style reordering, a transcendental function (sin/sqrt) implemented differently in two math libraries, or iteration order tied to pointer/hash ordering that differs across allocators. The corner: headless harness, hash full state every tick on both platforms, diff the hash streams, find the first divergent tick, and narrow to the exact operation. The fix is either arithmetic discipline (fixed operator order, disable fast-math, a shared math library) or fixed-point for the parts that must be bit-exact. This bug is *unsolvable* without the state-diff tooling — brute-force staring never finds it.

**The deep-penetration wrong-axis explosion.** Two bodies interpenetrate deeply in one tick (often after a small tunneling event or a teleport), and SAT picks the axis of *least* penetration — which, when overlap is deep, is the *wrong* axis, producing a normal that shoves the bodies apart sideways with enormous velocity. It reads as a random launch. The corner: the manifold visualizer at the failing tick shows a normal pointing in a clearly wrong direction with a huge penetration depth. The real fix is upstream — prevent the deep penetration (CCD/swept tests, or clamp max correction velocity so a deep case can't launch), rather than trusting SAT's axis pick when overlap is pathological.

**The jitter-sink tuning trap.** You fix jitter by cranking positional correction; now things sink less but buzz more. You fix sinking by adding slop; now they sink. You oscillate between the two forever tuning slop, Baumgarte factor, and iteration count blind. The corner: *stop tuning constants and read solver telemetry* (residual, warm-start hit rate). Jitter with a high residual means non-convergence — the fix is more iterations or working warm-starting, not correction constants. Jitter with a *low* residual but flickering contact points means the manifold is unstable — the fix is upstream in contact generation/caching. The trap is treating a *convergence* problem or a *manifold* problem as a *tuning* problem; the telemetry tells you which of the three you actually have.

**The internal-edge ghost catch.** A character sliding across a floor made of many collider tiles catches or bumps on the *seams between* tiles — an internal edge that shouldn't produce a collision reports a contact with a normal pointing *up the seam*. It reads as "the character trips on flat ground." The corner: contact visualizer shows a spurious contact with a normal perpendicular to the motion at the exact tile boundary. This is a known hard problem (internal edge / ghost collision); the fixes are mesh-level (merge the tiles, mark internal edges) or contact-level (reject contacts whose normal contradicts the surface the body is already resting on). Recognizing it as an *internal edge* rather than a solver bug is the whole game — you'll never fix it in the solver.

---

## False trails

Some symptoms in this domain reliably point people at the *wrong* cause. Knowing them saves days.

- **"It's floaty, so the gravity value is wrong."** Almost never. Floaty movement is far more often a *variable `dt` leaking into the fixed step* (jump height changes with frame rate) or *render interpolation* smoothing motion incorrectly. Check the timestep instrumentation before you touch the gravity constant — retuning gravity to fix a `dt` bug just masks it at one frame rate and breaks it at another.

- **"It jitters, so the solver needs more iterations."** Sometimes. But jitter from an *unstable manifold* (flickering contact points) or *stale contact IDs* (dead warm-starting) will not improve with more iterations at all — you'll burn frame budget for nothing. Read the residual first: only a *high* residual justifies more iterations.

- **"It tunnels, so detection is broken."** Detection is working *exactly as designed* — discrete detection samples end-of-tick position, and the object simply wasn't overlapping at either sampled instant. Nothing is broken; you're asking discrete detection to catch a continuous event. The fix is CCD/swept tests, not "fixing" the AABB test. People waste hours auditing correct detection code.

- **"It explodes, so there's a bug in my collision math."** The math is often fine; it's being *fed* a pathological input — a deep penetration, a NaN from an earlier tick, a zero or near-zero mass producing an infinite inverse mass. The explosion propagates *from* an earlier corruption. Bisect *time* to find where the first non-finite value appeared; it's usually several ticks upstream of where the visible blow-up happens, in a different body entirely.

- **"It only breaks in the release build, so the optimizer has a bug."** Extraordinarily rare. Far more likely: the release build runs faster (different frame timing exposing a `dt` bug), fast-math reordering changed float results (a determinism issue), or an uninitialized value that debug builds happened to zero. The optimizer is almost never wrong; the code was relying on debug-build accidents.

- **"The character sticks, so collide-and-slide is broken."** Check the *normal* first. Sticking is usually a wrong or flipped normal, or an internal-edge ghost contact — the slide algorithm is correctly projecting motion along a *wrong* surface direction. Fix the normal and the slide starts working; rewrite the slide loop and you've changed nothing.

The through-line: physics symptoms are *downstream echoes*, and the naive reading blames the stage where the symptom is *visible* rather than the stage where the state actually *went wrong*. Always trace upstream.

---

## When to stop debugging

Root-causing a physics bug can take days, and sometimes the responsible move is to stop and stabilize *first*. A staff engineer makes this call deliberately, not by exhaustion.

**Mitigate-first when the failure is bounded and rare.** An occasional ragdoll launch that a `clamp` on maximum velocity would tame, or a rare deep-penetration explosion that a max-correction-velocity cap would contain — these can be *fenced off* immediately even before you understand them. A velocity/position sanity clamp that catches a body before it reaches 1e18 turns a game-crashing explosion into a barely-visible hiccup. That's not a hack to be ashamed of; it's a guardrail that buys you time to root-cause calmly while players stop hitting the crash. The judgment: if a cheap invariant-enforcing clamp bounds the *blast radius* without distorting normal play, ship it now and investigate after.

**Rollback-first when it's a regression under time pressure.** If the stack was stable last build and buzzes this build, and a release is imminent, revert the physics-touching change *first* and root-cause on a branch. Physics tuning is deeply coupled — a "harmless" refactor that reordered a solver loop can perturb determinism or convergence invisibly. When you can't afford the investigation window, the golden-hash regression test (if you built one) tells you *exactly* which change perturbed the simulation, and reverting that is faster and safer than forward-fixing under a deadline.

**Preserve evidence while you stabilize.** The cardinal rule: *capture before you clamp*. Before you add the guardrail or revert, save the deterministic replay of the failure and the state-hash sequence. The moment you clamp velocities, the bug may never reproduce again — you've fixed the *symptom* and destroyed your only repro. So the correct order is: reproduce it, record the replay, snapshot the failing-tick state, *then* apply the mitigation. Now you have a permanent fixture to root-cause against on your own schedule, and a regression test that fails if the underlying bug ever resurfaces without the clamp. Mitigating without preserving is how a bug goes dormant for six months and returns in a context where the clamp doesn't save you.

**Know when "good enough" is the answer.** Not every jitter needs elimination; some resting buzz below the threshold of visibility is *fine*, and chasing it to zero can cost more than it's worth and destabilize other cases. Staff judgment includes recognizing when the simulation is *plausible enough for the game it serves* — a stylized platformer does not need the contact stability of a robotics simulator — and spending the saved effort where it moves the product. The goal is a game that feels right, not a physically perfect simulation.

---

## See also

- [Tools: the instrument panel](./tools.md) — the debug-draw, replay, stepper, and telemetry tools this playbook drives
- [The concepts ladder](./concepts.md) — the ten rungs whose failure modes this document catalogs
- [L08: Collision Response, Restitution, and Friction](./lessons/L08-collision-response-restitution-friction.md) — the solver behind jitter and sinking
- [L10: Stable, Deterministic Simulation at Scale](./lessons/L10-stable-deterministic-simulation-at-scale.md) — determinism, CCD, and the classic failure-mode diagnostics
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline these moves specialize
- [../multiplayer-game-networking/_index.md](../multiplayer-game-networking/_index.md) — where determinism drift becomes desync, and why it matters
- [../floating-point/_index.md](../floating-point/_index.md) — the arithmetic details behind cross-platform non-determinism
