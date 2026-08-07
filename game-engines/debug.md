# Game Engines: Debugging at Staff Level

> A playbook for the bugs an engine produces — frame hitches, physics jitter, non-determinism, editor-versus-build divergence — and the ordered moves a staff engineer makes to corner each one.

Debugging inside a game engine is a different sport from debugging a web service. There is no request to replay, no clean stack trace pointing at the line. The engine runs a loop sixty times a second across several threads and a GPU, and your bug lives somewhere in the interaction between your code, the engine's subsystems, the frame's timing, and a specific machine. The symptom you see — a stutter, a body falling through the floor, a crash that only happens on one platform — is usually several layers away from the cause. This page is how you close that distance methodically instead of thrashing.

Everything here assumes you have the instrument panel from `./tools.md` within reach. The playbook is the *sequence and judgment*; the tools are what you read at each step.

---

## How this layer fails

Game engines have a characteristic bestiary of failure. Naming the species is half the fight, because each one has a different natural predator.

- **Frame-time failures (hitches and drops).** The game is functionally correct but misses its budget — a steady low frame rate, or worse, an intermittent *hitch*: one frame that takes 200ms while its neighbors take 16. These come from doing too much work per frame, doing spiky work on the main thread (a synchronous asset load, a garbage collection), or submitting too many draw calls. They are timing bugs, not logic bugs, and they hide from correctness tests entirely.

- **Physics and simulation instability.** Jitter, drift, tunneling (a fast object passing through a wall between two fixed steps), explosive joints, and things that "vibrate" at rest. These arise from the physics running on a *fixed timestep* that is decoupled from the render frame rate, from colliders that don't match the art, from scale abuse (a physics engine tuned for meters fed a thousand-unit object), or from the order in which forces and collisions resolve.

- **Non-determinism.** The same inputs produce different results across runs, machines, or frame rates. The usual root is *frame-rate-dependent logic* — movement or timers that use per-frame steps instead of delta time — or floating-point differences across platforms, or reliance on iteration order that isn't guaranteed. This is the failure mode that quietly destroys replays, networked lockstep, and reproducibility.

- **Lifecycle and initialization-order bugs.** Something reads a value before another object has set it: a null reference on the first frame, a system that works only if a scene loads in a particular order, a reference to an object that was destroyed this frame but is still being ticked. The engine's initialization order (Unity's `Start`/`Awake` split, Unreal's `BeginPlay`, Godot's `_ready`) is a minefield when code assumes a sequence the engine doesn't guarantee — see the lifecycle callbacks in `./concepts.md` and `./lessons/L05-scripting-and-the-programming-model.md`.

- **Asset-pipeline and import failures.** The mesh is scaled wrong, the texture is oversized and blowing the memory budget, the import setting differed between two machines, the reference to a prefab/scene broke and now resolves to nothing. These are *data* bugs, not code bugs — the code is fine and the asset is wrong — which is why they resist every code-side debugging instinct.

- **Editor-versus-build divergence.** It works in play-in-editor and breaks in the packaged build, or the reverse. The editor keeps assets loaded, runs editor-only code paths, uses a different initialization order, and runs on your fast machine. Any bug that lives in the gap between those two worlds is invisible until you build.

- **Platform-only failures.** Fine on desktop, crashes on mobile or console. Different GPU/driver behavior, a hard memory ceiling, different floating-point results, an unsupported shader feature, stricter API rules. The platform you don't test on daily is the platform that surprises you.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either cheaply rules out a whole class or tells you which tool to open next. Do not skip ahead to the fun hypothesis.

1. **Reproduce it, and pin down *when*.** First establish that you can make it happen on demand, and characterize the trigger: every frame, once on load, only after an hour, only when the camera faces a certain direction, only on one device. A bug you can reproduce in ten seconds is nearly solved; a bug you can't reproduce is the real emergency, and the whole game shifts to making it reproducible. This step comes first because everything downstream depends on it.

2. **Read the frame's shape before you theorize.** Glance at the `stat unit`-equivalent overlay: is this even a performance problem, and if so, is it game thread, render thread, or GPU? For a correctness bug, note whether it's timing-linked (worse at low frame rate?) or state-linked. Thirty seconds here routes you toward the right tool and away from the wrong one. Reaching for a GPU capture before you know the frame is GPU-bound is the classic wasted first move.

3. **Ask what changed.** "It worked last Tuesday" is a gift — it converts an open-ended hunt into a bisect. Check version control for what landed: code, but also *assets and import settings*, which people forget are part of "what changed." If nothing changed and it just started, suspect something time- or state-dependent that finally crossed a threshold (memory filled up, a counter overflowed, a leak matured).

4. **Isolate the layer.** Is this your code, the engine's subsystem, the asset data, or the platform? A fast disambiguating move: does it happen in a stripped-down test scene? Does it happen in the editor and the build both? Does it happen on a second machine? Each answer eliminates a layer. You are not trying to fix it yet — you are trying to *locate* it, because a bug located is a bug nearly killed.

The discipline is: reproduce, characterize, check what changed, isolate the layer — *then* form a hypothesis. Most thrashing comes from jumping to step five before finishing step one.

---

## Localizing the fault — cutting the search space in half

The core skill is bisection, and game engines give you several axes to cut along. Pick the axis that halves the biggest unknown.

- **Bisect time (version control).** With clean history, check out the midpoint between "worked" and "broke," reproduce or not, and halve again. In a handful of steps you have the exact commit. This is the highest-leverage cut when you have a working baseline — but it only works if history is bisectable and assets are versioned alongside code (see `./tools.md` on binary version control).

- **Bisect the scene.** Disable half the objects in the scene; does the bug survive? Keep halving the live half. This corners "some object in this level causes it" — a spawner, a script, a rogue collider, a particle system — without reading a line of code. For a performance problem, it localizes the expensive object; for a crash, the offending one.

- **Bisect the systems.** Turn off subsystems one at a time — disable the AI, freeze the physics, hide the particle effects, mute audio — and watch which removal makes the symptom vanish. This cuts across the "which subsystem" axis where the scene bisect cuts across the "which object" axis.

- **Bisect the platform gap.** For editor-versus-build or platform-only bugs, the two ends are known-good and known-bad; the cut is finding *what differs between them* — a code path guarded by an editor-only flag, an optimization enabled only in the build, an asset stripped from the package, a driver feature present on one device. Diff the two environments' configuration, not the code.

- **Binary-search a magic number.** For a threshold bug — jitter above some speed, breakage past some object count — live-edit the value (see the editor-as-instrument move in `./tools.md`) to find the exact boundary where behavior flips. The boundary itself is a powerful clue: a break exactly at some round number smells like a fixed buffer, a timestep, or a precision limit.

The meta-rule: never search linearly through a space you can halve. Each cut should eliminate roughly half of what's left, and you should always know which half you just ruled out.

---

## The hard bugs

These are the nightmares — the ones that eat days. Each has a signature and a way to corner it.

### The intermittent hitch

One frame in a few hundred takes ten times too long, then everything is fine. It never shows in the average, it's gone before you can look, and it's maddening on a real device. **Corner it** by capturing frame *history* in the CPU profiler and hunting the single tall frame, then reading what ran on it — almost always a garbage-collection spike (a burst of per-frame allocations finally triggering a collection) or a *synchronous load* on the main thread (an asset, a scene chunk, a shader compile). The fix follows the cause: pool allocations to stop feeding the collector, or move the load off the main thread / preload it. The staff instinct is that steady cost is a design problem and *spiky* cost is almost always allocation or a hidden synchronous operation — you look for the spike's source, not the frame's average.

### Tunneling and the fixed-timestep trap

A fast object passes clean through a wall; a stack of bodies jitters; behavior changes when the frame rate does. The root is the split between the *render frame rate* and the *fixed physics timestep* — physics steps at a fixed rate, and a body moving fast enough to cross a thin collider between two steps never registers the collision. **Corner it** by first confirming the bug is frame-rate-dependent (does it change when you cap or uncap the frame rate?), which points straight at the timestep relationship. The real fixes are continuous collision detection for fast objects, thicker colliders, or capping velocity — not "step physics more often," which just moves the threshold and burns CPU. This bug also teaches the deeper lesson: gameplay logic must live on delta time and fixed steps deliberately, never on the raw render frame.

### The heisenbug that the profiler fixes

The bug vanishes when you attach the debugger, add a log line, or build a development version — and returns in the shipping build. This is a *timing* or *optimization* bug: the instrumentation changes timing enough to hide a race between threads, or the optimized build reorders or elides something the development build kept. **Corner it** by refusing to trust the instrumented run — reproduce in the *closest possible* configuration to the failing one (optimized build, real device, minimal added logging) and lean on *after-the-fact* evidence: crash dumps, telemetry you built in ahead of time, and reasoning about the thread interaction rather than live inspection. The staff move is recognizing early that "adding a log fixes it" is itself the diagnosis — it tells you the bug is timing-sensitive — and pivoting to non-invasive evidence instead of chasing it with more logs.

### Non-determinism across runs and machines

Replays desync, networked lockstep diverges, a "random" bug won't reproduce twice the same way. **Corner it** by hunting the sources of divergence in priority order: first, any gameplay logic running on per-frame steps instead of delta time or the fixed timestep; second, reliance on iteration order or hash order that isn't guaranteed; third, floating-point differences across platforms or compiler settings; fourth, an uncontrolled random seed. The way to *make it reproducible* is to force determinism — fix the timestep, seed the randomness, log the inputs — and then replay the exact input stream. A staff engineer treats "it's random" as a claim to be falsified, not accepted: truly random behavior in a deterministic machine means an input you haven't controlled, and the job is to find and pin that input.

### The slow leak that kills you an hour in

Fine in a QA session, dead after a long play or on a memory-tight console. **Corner it** with the memory-profiler *diff across a load/unload round trip* (see `./tools.md`): snapshot at baseline, cycle the suspect system, snapshot again, and read what failed to release. In managed-language engines the culprit is usually a dangling reference — an event subscription never removed, a static collection that only grows, a cached asset with no eviction — keeping a whole subgraph alive. The bug is invisible in any short test by construction; the only defense is the round-trip assertion done deliberately, ideally in CI, long before certification forces the issue.

---

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves days.

- **"The frame rate is low, so we need better hardware / to optimize the GPU."** Very often the frame is *CPU*-bound on the game or render thread and the GPU is idle. Buying a faster GPU or optimizing shaders does nothing. Always read the thread split first; the loudest symptom (low FPS) is silent about which thread is guilty.

- **"Physics is buggy, so the physics engine is broken."** The physics engine is almost never the bug. The bug is scale abuse, colliders that don't match the visible art, mixing manual transform-setting with physics-driven movement on the same body, or reading physics state on the wrong tick. The engine is doing exactly what your setup tells it to.

- **"It crashes in the build, so the build is broken."** The build didn't introduce the bug — it *revealed* one the editor was hiding, usually an initialization-order assumption or a reliance on an asset the editor kept loaded and the package stripped. The build is the honest environment; the editor was the one lying.

- **"Adding a log line fixed it."** It did not fix anything — it changed timing and *hid* a race or an optimization-dependent bug. Treat a log line that "fixes" a bug as a strong signal you have a timing bug, not as a resolution.

- **"It only happens on that one artist's machine."** Tempting to dismiss as "their machine is weird." Usually it's a real difference in data — a divergent import setting, an uncommitted asset, a different platform target — and that one machine is showing you a bug the rest of the team will hit at ship. Chase the data difference, not the person.

- **"It's random."** Rarely truly random. It's an uncontrolled input — timing, an unseeded generator, iteration order, a leaked bit of state from a previous run. "Random" is a description of your ignorance, not of the machine.

---

## When to stop debugging

Root-causing is a luxury of calm. There are moments when the staff move is to *stop* looking for the cause and stabilize first — and the judgment about *when* is itself a senior skill.

**Mitigate first when the bleeding is active.** If a build is broken for the whole team, a milestone is hours away, or players are hitting a crash in production, your first duty is to stop the harm, not to satisfy your curiosity. Roll back to the last known-good commit or build, disable the offending feature behind a flag, or ship a hotfix that treats the symptom. The root cause is still there and still yours to fix — but on your schedule, not the incident's. Engineers who insist on root-causing while the team is blocked are indulging themselves at everyone else's expense.

**Preserve evidence while you stabilize.** The danger of rolling back is that you also roll back your ability to reproduce. So before you revert: capture what you have — a repro build, a crash dump, a saved profiler capture, the exact commit hash, a copy of the offending scene or asset, the platform and settings. Snapshot the failing state so that after the fire is out you can reproduce it in isolation. The staff discipline is doing both at once: stop the harm *and* bottle a sample of it, so mitigation doesn't cost you the investigation.

**Know the difference between a fix and a workaround, and say which you shipped.** Capping velocity to hide tunneling, forcing a garbage collection at a loading screen to hide a hitch, pinning a frame rate to hide frame-rate-dependent logic — these are legitimate *mitigations* that keep you shipping, but they are not fixes, and a staff engineer names them as debt out loud rather than letting the team believe the problem is solved. The bug is buried, not dead; write it down so it doesn't get re-discovered as a surprise.

**Stop when the cost of certainty exceeds its value.** Not every bug earns a full root-cause. A cosmetic glitch that appears once an hour on a config no one ships may deserve a note and a shrug, not a week. The judgment is weighing the bug's real impact against the days it would cost to fully corner — and having the maturity to spend your investigation budget where it matters, which is usually the crash, the corruption, and the determinism bug, not the flickering shadow in the corner.

---

## See also

- `./tools.md` — the instrument panel: which profiler, capture, or monitor to read at each step above.
- `./concepts.md` — the vocabulary these bugs live in: the game loop, delta time, lifecycle callbacks, render pipelines, the asset pipeline.
- `./lessons/L07-runtime-systems-rendering-physics-2d-3d.md` — the rendering and physics runtime whose failure modes fill half this page.
- `./lessons/L05-scripting-and-the-programming-model.md` — lifecycle callbacks and per-frame ticks, the source of the initialization-order and frame-rate-dependence bugs.
- `./lessons/L01-the-game-loop-and-why-engines-exist.md` — the loop, delta time, and fixed timestep that underlie the hardest determinism and physics bugs.
