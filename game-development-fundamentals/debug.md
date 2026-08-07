# Game Development Fundamentals: Debugging at Staff Level

> The loop fails in the dimension you cannot see — time. This is how a staff engineer corners bugs that live between frames, only reproduce on someone else's hardware, and vanish the instant you attach a debugger.

Ordinary software fails in space: a wrong value, a null pointer, a branch not taken. The game loop fails in *time*. The value is right, the logic is right, and the game is still wrong — because it ran at the wrong rate, sampled input a frame too late, or took one step where it should have taken four. A breakpoint, the classic weapon, is nearly useless here: the moment you pause, dt balloons to several seconds, the accumulator floods, and you have destroyed the very timing you were trying to observe. Debugging the loop is therefore less about stepping through code and more about instrumenting time and making the invisible visible. This playbook assumes you have the instruments from [tools.md](./tools.md) already wired in — because, as that guide insists, the incident is not the time to add them.

## How this layer fails

The loop has a characteristic bestiary. Learn to recognize the species on sight:

- **Frame-rate dependence (Rung 5).** Something moves, spawns, or drains at a rate tied to frames instead of seconds — a `+= 5` per frame that never got its dt multiply. Symptom: the game is twice as fast on a 144 Hz monitor, half speed on a 30 FPS machine. The logic is flawless; the *unit* is wrong.
- **Timestep pathology (Rung 6).** The accumulator, the fixed step, and the render rate disagree. Sub-species: the **spiral of death** (each update takes longer than the step, the accumulator grows without bound, the game grinds to slow-motion and never recovers); **jitter from missing interpolation** (the sim is fine but presentation snaps between discrete sim positions); and **large-dt tunneling** (a frame spike makes dt huge, and a fast object teleports through a wall in one step).
- **Input timing bugs (Rung 4).** The edge-vs-level confusion in its many disguises: a jump that fires every frame the key is held, a press that lands *between* polls and is lost, a just-pressed flag that isn't cleared and fires twice, input sampled *after* the update so it's always one frame stale.
- **Clear/draw-order bugs (Rung 3).** Ghost trails (forgot to clear the framebuffer), objects drawn a frame behind (drew before updating), or the y-down convention fighting your math-class instincts so everything moves the wrong way vertically.
- **State-machine leaks (Rung 9).** The game is in two states at once, or stuck between them — paused but still simulating, game-over but still reading movement input, a transition that fires twice. Usually a tangle of boolean flags standing in for an explicit state machine.
- **Determinism drift (Rung 10).** A simulation that was supposed to be reproducible isn't — a replay diverges, two networked clients desync — because something read wall-clock time, un-seeded randomness, or hardware-specific floating-point where it should have read only recorded inputs.
- **Budget-overrun stutter (Rung 10).** The frame occasionally blows its 16.6 ms — a GC pause, an asset streaming in, a spawn storm — and the smooth average hides a periodic pothole.

## The triage sequence

The first fifteen minutes, in order, and *why* the order:

**First: read the frame-time graph, not the FPS number.** Before you form any theory, you need to know which *kind* of failure you are in, and the frame graph's shape sorts them instantly. A flat line at the target with correct behavior means your bug is *logical*, not *temporal* — stop looking at timing. A jittery line or periodic spikes means a budget/stutter problem. A line pinned at double the target time means a missed v-sync. A steadily climbing staircase means something is leaking or growing. You look here first because it eliminates entire branches of the search tree in one glance, and because looking anywhere else first means you might spend twenty minutes profiling frames that were never slow.

**Second: turn on the debug overlay and confirm the numbers match the picture.** Now that you know the *category*, check whether world state agrees with what's on screen. Is the player's coordinate what you'd expect? Is the active game-state name right? Is dt sane, or is it spiking? This is where frame-rate dependence and state-machine leaks expose themselves — the position is drifting at a rate that tracks your monitor, or the state says "GameOver" while the player is still moving. You do this second because it's nearly free and it converts a vague "it's wrong" into "*this specific number* is wrong."

**Third: reproduce it deterministically before you touch the code.** If the bug is intermittent — and loop bugs love to be intermittent — capture an input recording *now*, while it's happening, so you can re-run it on demand. You do this third, before any fix attempt, because the single most expensive mistake in loop debugging is to start changing code against a bug you can only trigger by luck. Every change you make is then unfalsifiable: did it fix the bug, or did the bug just not happen this time? A deterministic reproduction is what makes every later step actually mean something.

The discipline underneath the order: **categorize (frame graph) → localize the symptom (overlay) → lock down reproduction (replay), and only then form and test hypotheses.** Rushing to a fix before you can reliably reproduce is how you spend an afternoon "fixing" a bug that was never fixed.

## Localizing the fault

The search space in a game loop has two axes — *which system* and *which frame* — and you cut each in half differently.

- **Bisect the frame, not just the code.** Because everything happens inside three phases (read, update, draw), you can localize a bug to a phase faster than to a line. Is the wrong value already wrong *before* draw, or does draw make it wrong? Log or overlay the suspect value at the end of update and again at the start of the next frame. If it's correct after update and wrong on screen, your bug is in render or draw order (Rung 3). If it's already wrong after update, render is innocent — descend into update.
- **Bisect systems by disabling them.** The update phase is a stack of systems — physics, AI, movement, collision. Turn them off one at a time (or better, turn them *all* off and add back one at a time). The frame that the bug returns names the guilty system. This is far faster than reasoning about interactions, and it works precisely because the loop's phases are separable.
- **Bisect time with the replay.** With a deterministic recording, you can step to the exact frame the bug appears and inspect state on *that* frame and the one before. This collapses "sometime during this run" down to "frame 814," and a single-frame window is small enough to read by hand.
- **Bisect the timestep itself.** For "behaves differently on different hardware" bugs, artificially force the frame rate — cap it low, uncap it high — and watch whether the bug tracks the rate. If it does, you've confirmed frame-rate dependence and narrowed it to code that scales with frames instead of seconds. If it doesn't, timing is exonerated and you look elsewhere.
- **Bisect determinism by varying render rate.** If a replay drifts, change *only* the render rate and re-run. A correctly decoupled sim (Rung 6, Rung 10) produces identical simulation results regardless of how often you draw. If it drifts, something in your simulation is reading presentation-side data — frame count, wall-clock — and you've narrowed the leak to whatever changed.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

**The spiral of death.** Update takes longer than the fixed step, so the accumulator drains slower than it fills; next frame there's even more to process, which takes even longer, and the game collapses into permanent slow-motion. It's a nightmare because it's a *feedback loop* — once started, it feeds itself, and adding a print statement makes it worse. Corner it by instrumenting the accumulator: watch how many fixed steps run per frame. One or two is healthy; a number that climbs every frame is the spiral. The fix is architectural, not a patch — cap the maximum steps per frame (accept that the game slows rather than freezes) and, separately, find *why* a single update exceeds the step, because the cap is a safety net, not a cure.

**The high-frame-rate heisenbug.** "Movement is smooth at 60 but jittery at 144." Maddening because faster hardware makes it *worse*, which is backwards from every other performance bug, and because it often vanishes when you attach a profiler (which slows the frame rate back down). This is the canonical Rung 10 bug, and the answer is almost always that simulation and presentation are not properly decoupled: either physics is integrating with variable dt in a way that isn't dt-stable, or the renderer is interpolating between the wrong pair of simulation states, or the accumulator cap is too aggressive. Corner it by forcing the sim to a fixed step and confirming the jitter tracks render rate, then checking the interpolation is reaching *back* to the previous sim state, not forward.

**The between-frames input drop.** A press that lands and releases entirely within one frame's gap between polls simply never existed as far as your loop is concerned. It's a heisenbug of the cruelest kind — the player *knows* they pressed it, and your logs show nothing, because the event was gone before you looked. Corner it by moving detection off level-triggering (is the key down *now*) onto edge-capture at the OS-event boundary, so a press-and-release is latched even if it didn't survive to poll time — and by tracing input right where it crosses into the frame, so "never arrived" and "arrived but misread" become distinguishable.

**Large-dt tunneling.** A frame hitches — a debugger pause, an asset load, an alt-tab — dt becomes enormous, and in that one giant step a fast-moving object leaps clean through a wall the collision code would have caught at any normal step size. It's a nightmare because it only happens on the *worst* frames, which are the hardest to reproduce, and because it looks like a collision bug when it's really a timestep bug. Corner it by capping dt to a sane maximum (Rung 5) so a hitch can never produce a physically impossible step — the game visibly stutters instead of the object teleporting, which is the right trade — and by preferring the fixed timestep (Rung 6), which bounds step size by construction.

**Determinism drift / desync.** Two clients, or a recording and its replay, start identical and slowly diverge until they're playing different games. Brutal because the divergence is often microscopic at first — a single least-significant-bit difference in a float — and compounds silently over thousands of frames before it's visible, so the symptom appears far downstream of the cause. Corner it by binary-searching the frame of first divergence: log a cheap checksum of world state each frame on both runs, find the first frame the checksums differ, and inspect *only* that frame. The cause is always the same family — un-seeded randomness, wall-clock reads, iteration order over an unordered collection, or cross-platform float differences — and the first-divergence frame points straight at which one.

## False trails

Symptoms in this domain reliably send people at the wrong cause:

- **"The graphics are lagging" is usually not a rendering bug.** Sluggish, unresponsive-feeling movement sends people to the renderer, but the cause is far more often input sampled a frame late, an accumulator problem making the sim stutter, or update-order issues. The renderer is faithfully drawing a world that was already wrong. Check the sim and input timing before you touch draw code.
- **"It's slow, so I'll optimize the thing I think is slow."** The whole of Rung 10 is a warning against this. The function you *assume* is the hot path is, measured, almost never the one eating the frame. Optimizing it feels productive and moves nothing. Profile first; the widest band is rarely where your intuition pointed.
- **A high FPS number that "proves" performance is fine.** The average is comfortable and the game still feels like a pothole every second, because the average is hiding periodic spikes. FPS reassures you while the frame-time graph would have shown the truth. Never accept the average as evidence of smoothness.
- **"The collision detection is broken" when objects pass through walls.** Tunneling looks exactly like a collision bug and invites you to rewrite correct collision code. But if it only happens after a hitch or on slow hardware, the collision math is fine — the *step size* got too big. It's a timestep bug in a collision costume.
- **"It's fine on my machine, so their report must be exaggerated."** Frame-rate-dependence and determinism bugs are, by definition, invisible on the developer's hardware. Your smooth machine is not evidence; it's the reason you can't see the bug. Reproduce on the *reported* configuration or via a recording from it.
- **Blaming your logic for an input bug that lives at the boundary.** A jump that doesn't fire sends people combing through movement and state-machine code, when the press never crossed into the frame, or crossed as held instead of just-pressed. Trace input at the boundary before you suspect anything downstream of it.

## When to stop debugging

Root-causing a timing bug can swallow days, and there is a point where a staff engineer stops digging and *stabilizes* instead. Reach for mitigation-first when: the bug is degrading a live experience *right now* and every minute spent root-causing is a minute of players affected; the reproduction is rare enough that root-causing will be slow but the *symptom* has a cheap containment (cap dt, cap accumulator steps, disable the one system whose bisection you already narrowed to); or you're pre-ship and the calendar (Rung 9's cut-to-ship discipline) says a stabilized game beats a perfectly-understood one that misses the window.

The staff move is that mitigating and root-causing are *sequential*, not exclusive — you stabilize *first* to stop the bleeding, then root-cause *after* from a calm position. But stabilizing carelessly destroys the evidence you'll need for the real fix. So preserve as you mitigate:

- **Capture the reproduction before you change anything.** Save the input recording that triggers it. That recording is your entire investigation preserved in amber — you can re-run it against the fix later to *prove* the root cause is actually gone, which a symptom that merely "stopped happening" never proves.
- **Contain at the safety-net layer, not the logic layer.** Capping dt or capping accumulator steps stabilizes the *symptom* (no more tunneling, no more permanent slow-motion) without touching the system that's actually misbehaving — so the underlying bug is still reproducible for later study, just no longer catastrophic. That's the difference between a mitigation and an accidental cover-up.
- **Write down the frame graph's shape and the overlay values at the moment of failure.** A screenshot of the spike and the state readouts costs seconds and preserves the temporal fingerprint that a stabilized build will no longer show you.
- **Mark the mitigation as a mitigation.** A dt cap added in a fire is a safety net, not a cure, and the next engineer (or you, in six months) needs to know the real bug is still lurking underneath it. An honest note is the difference between a deliberate trade and a forgotten landmine.

## See also

- [Tools](./tools.md) — the instrument panel this playbook assumes is already wired in.
- [Concepts ladder](./concepts.md) — the ten rungs whose failure modes this playbook catalogs.
- [The Frame as a Budget (L10)](./lessons/L10-the-frame-as-a-budget.md) — the master-level lesson on decoupling, determinism, and diagnosing timing bugs.
- [Game Performance Optimization](../game-performance-optimization/_index.md) — deeper on budget, profiling, and stutter.
- [Game Architecture](../game-architecture/_index.md) — making simulation/presentation decoupling structural.
- [Debugging](../debugging/_index.md) — the general discipline of systematic fault-finding.
