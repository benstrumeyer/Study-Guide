# Game Architecture: Debugging at Staff Level

> How game architecture actually fails — stale reads, event ghosts, archetype misses, lifetime leaks, save-migration rot — and the ordered moves a staff engineer makes in the first fifteen minutes to corner each one without chasing the wrong cause.

Debugging a game's architecture is different from debugging a request-response service in one decisive way: **the bug is a function of time and order, not just of inputs.** A web handler that's given the same request produces the same result; a game system produces different results depending on what ran before it *this frame*, what state was left over from *last frame*, and how many frames the world has been drifting. The characteristic bugs of this layer are ordering bugs, lifetime bugs, and state-drift bugs — and the staff-level skill is recognizing which family you're in before you've touched a line of code.

This playbook assumes the concepts and vocabulary in [concepts.md](./concepts.md) and the instruments in [tools.md](./tools.md). It's organized the way a real incident unfolds: what the failures look like, how you triage the first fifteen minutes, how you cut the search space, the nightmare bugs and how to corner each, the false trails that eat afternoons, and when a staff engineer stops root-causing and stabilizes instead.

---

## How this layer fails

Game architecture has its own zoo of failure modes, distinct from the generic "null pointer / bad input" bugs. Learn to recognize them by shape.

- **The stale-read / frame-order bug.** System A reads a value that System B writes *this same frame*, but the update order runs A before B. A sees last frame's value. The symptom is subtle: everything works, but reactions lag by exactly one frame, or a fix "works every other frame." This is the signature failure of the update phase ([L01](./lessons/L01-the-game-loop.md)) and the reason update order is architecture, not detail.
- **The event ghost.** A signal fires and nothing reacts (nobody subscribed, or the subscriber unsubscribed on scene change and never re-subscribed), or a signal fires and *too much* reacts (a duplicate subscription, so the sound plays twice, the damage applies twice). Because the emitter is decoupled from listeners by design ([L06](./lessons/L06-events-and-messaging.md)), nothing in the emitting code points at the bug.
- **The re-entrancy cascade.** An immediate (synchronous) event, handled mid-update, emits another event, which emits another — and now you're mutating a collection you're iterating, or applying damage inside a damage handler, or the frame's logic runs in an order no one designed. Deferred/queued events trade this for a one-frame lag; picking the wrong mode is an architectural bug.
- **The archetype/query miss.** In true ECS ([L07](./lessons/L07-data-oriented-ecs.md)), a system silently skips an entity because the entity doesn't match the query — a component is missing, or present when it shouldn't be, so the entity lives in a different archetype than the system iterates. No error, no crash: the entity simply never gets updated, and the bug is invisible in the system's own code.
- **The lifetime / ownership leak.** An entity, a node, or an event subscription is created and never released. Counts creep, memory climbs, and eventually you hitch or crash. The scene-graph version is a node freed from logic but still parented; the event version is a subscriber that outlives the object it belongs to and keeps reacting from beyond the grave.
- **The transform / space bug.** A child parented to the wrong node inherits the wrong world transform ([L05](./lessons/L05-scene-graph-and-transforms.md)); a position computed in local space is used as if it were world space (or vice versa). The object appears in the wrong place, at the wrong scale, or jitters when the parent moves.
- **The state-machine trap.** A boolean-flag soup that should have been an explicit state machine reaches an impossible combination (`isDead && isAttacking`), or an FSM/pushdown stack ([L08](./lessons/L08-state-and-state-machines.md)) gets stuck because a transition's `exit` hook didn't run, or a `Pause` pushed over `Gameplay` never pops cleanly and input goes to two states at once.
- **The save-migration rot.** A field added to the save silently defaults to zero on old saves; a schema change drops data; determinism breaks and a replay diverges. The bug ships fine and detonates weeks later on a player's old file ([L09](./lessons/L09-data-driven-and-saves.md)) — the hardest failures to catch because they're invisible until real-world data hits them.

---

## The triage sequence — the first fifteen minutes

Order matters, because each step either rules out a whole family of bugs or tells you which instrument to open next. Do them in this order and *resist* the urge to jump to the code you suspect.

1. **Reproduce and pin the trigger.** First: does it happen every time, sometimes, or once? A deterministic repro is a bug you'll fix today; an intermittent one is a heisenbug or a race and you should immediately start capturing an input log ([tools.md](./tools.md)) so you don't lose it. *Why first:* everything downstream depends on whether you can make it happen on command.
2. **Read the debug HUD.** Frame time, entity/node count, current state. In ten seconds this classifies enormous swaths of the problem: creeping count means a lifetime leak, spiking ms means a hitch, a stuck state label means a state-machine bug. *Why second:* it's free and it often names the family before you've opened a single tool.
3. **Look at the live scene/entity tree, not the source.** Confirm the world actually contains what you think, parented how you think. Is the "destroyed" thing still alive? Is the child under the right parent? *Why third:* the source describes intent; the live tree shows reality, and the gap between them is where the bug lives. Most "wrong place / still happening" bugs end here.
4. **Establish frame ordering.** If steps 2-3 didn't crack it and the symptom smells like timing (works every other frame, lags by one), freeze one frame in the debugger and walk the update order. *Why fourth:* ordering bugs are invisible to every static view and only appear when you watch one tick unfold.
5. **Only now, read the suspected system's code.** With the family identified and the live state confirmed, you open the source knowing what you're looking for. *Why last:* reading code first is how you spend twenty minutes confirming a theory the HUD would have disproved in ten seconds.

The throughline: **cheap and broad before expensive and narrow.** The HUD and live tree are cheap and rule out whole families; the debugger and code-reading are expensive and narrow, so they come after the family is known.

---

## Localizing the fault — cutting the search space in half

Games give you unusually good ways to bisect, because you control time, space, and the set of active systems.

- **Bisect by system (disable half).** The update loop is a list of systems. Turn off half of them — or comment out half the components on an entity — and see if the bug survives. This is the fastest cut in ECS and EC architectures precisely because systems and components are *designed* to be independent ([L04](./lessons/L04-entity-component-pattern.md), [L07](./lessons/L07-data-oriented-ecs.md)). If the bug disappears when the AI system is off, you've halved the space in one move.
- **Bisect by entity (isolate one).** Spawn a single instance of the misbehaving entity in an empty scene. If it misbehaves alone, the bug is intrinsic to that entity's components/logic; if it only misbehaves in a crowd, the bug is an *interaction* — a shared resource, an event collision, a query that matches too much.
- **Bisect in time (freeze and step).** For frame-order bugs, the search space is "which of the N systems that ran this frame touched the value wrong." Freeze the frame and single-step; a conditional breakpoint on the entity ID or the exact frame turns 60×N operations a second into the one you care about.
- **Bisect in space (local vs world).** For transform bugs, the split is always local-space versus world-space. Print both for the misbehaving node and its parent; the one that's wrong tells you whether the parenting is wrong or the space conversion is.
- **Bisect by state (which state, which transition).** For state-machine bugs, log every enter/exit with the state name. The transition that's missing, doubled, or out of order localizes instantly once the transitions are a visible sequence instead of implicit flag flips.
- **Bisect by save (diff two files).** For load bugs, diff a known-good save against the broken one. For migration bugs, diff the re-serialized old save against the original. The changed field *is* the bug ([L09](./lessons/L09-data-driven-and-saves.md)).

The unifying idea: your architecture already partitions the world into independent pieces — systems, entities, states, transforms, save fields. **Debug along the seams the architecture already gave you**, and each seam is a place to cut the space in half.

---

## The hard bugs

These are the classics — the ones that cost afternoons and teach you the domain. Each has a shape and a way a staff engineer corners it.

### The one-frame stale read (order-of-update race)

**The shape.** Input or a state change appears to take effect one frame late, or a value is briefly wrong for exactly one frame. Reordering two systems "fixes" it — which should make you suspicious, because you've moved the bug, not killed it.

**How to corner it.** Make the update order *explicit and visible*. Freeze one frame, walk the order, and find the read that happens before the write. The real fix is rarely "swap the two systems" (that just relocates the fragility); it's establishing a principled ordering — writers before readers for that data — or splitting into a fixed-update phase where the dependency is honored deterministically. If two systems genuinely have a mutual dependency, that's a design smell pointing back at [L10](./lessons/L10-architecture-at-scale.md): the module boundary is wrong.

### The double-subscription / event ghost

**The shape.** A reaction happens twice (damage applied twice, sound doubled) or not at all. There is nothing in the emitting code to see, because the emitter doesn't know its listeners.

**How to corner it.** Go straight to subscriber count via the event tracer. Zero listeners is a missing/lost subscription — usually an object that subscribed once but re-subscribes on every scene reload, or unsubscribed on death and the object came back. More-than-expected is a duplicate subscription, almost always a subscribe-on-enable without a matching unsubscribe-on-disable. The durable fix is a symmetry discipline: **every subscribe has exactly one unsubscribe on the same lifetime boundary.** The logging shim from [tools.md](./tools.md) makes both variants obvious.

### The heisenbug that dies under the debugger

**The shape.** It happens in play, but the moment you attach a debugger or add a breakpoint it vanishes — because pausing changes timing, and the bug lives in a race between parallel ECS systems, or between the fixed-update and render steps.

**How to corner it.** Stop trying to catch it live; you're perturbing the very timing that causes it. Capture it instead. If the sim is deterministic, record the input log and replay it offline where you can instrument freely without changing timing. If it's a parallel-system data race, the fix is architectural: declare the component access honestly so the scheduler knows two systems conflict, or serialize the conflicting write. Reaching for `print` logging over breakpoints here is correct precisely *because* logging perturbs timing less than a pause.

### The slow leak (lifetime / ownership)

**The shape.** Memory or entity count climbs slowly over a session; eventually a GC hitch, then a crash or swap-thrash. Nothing is obviously wrong in any single frame.

**How to corner it.** Read the *shape of the curve* on the memory profiler: a staircase (monotonic climb) is retention, a sawtooth is churn. For a leak, snapshot two moments that should be identical — same room, before and after one combat wave — and diff. The thing present in the second snapshot but not the first is your leak, named. The usual culprits are an entity created-but-never-freed, a node freed from logic but still parented, or an event subscriber that outlived its object. All three are lifetime bugs: something has no clear owner responsible for ending it.

### The save that loads a wrong world (migration / rehydration)

**The shape.** A save loads into a subtly wrong state — a stat reset to zero, progress lost, an item gone. It shipped fine; it only breaks on old saves or after a schema change.

**How to corner it.** Diff the save. If the field is *wrong in the file*, serialization saved bad state — the bug is at save time. If the field is *correct in the file but wrong in the world*, rehydration is dropping or mis-deriving it — the bug is at load time. If it's an old-version save, the migration is the suspect: check the version field, and check what the migration does with a field the old save doesn't have (silent default-to-zero is the classic). The staff move is to have caught this in CI with an archived-old-saves corpus *before* it reached a player whose file you can't patch.

### The state-machine stuck state

**The shape.** A character or screen gets stuck — input goes nowhere, or two states seem active at once (movement plus a menu). Often an `exit` hook didn't run, or a pushdown `Pause` pushed over `Gameplay` never popped ([L08](./lessons/L08-state-and-state-machines.md)).

**How to corner it.** Log every enter/exit with the state name and make the sequence visible. A stuck state almost always shows a missing `exit` (so the old state's per-frame logic keeps running) or a push without a pop (so the stack has two live states). The fix is making transitions total and symmetric — every enter pairs with an exit, every push with a pop — which is the whole reason explicit state machines beat boolean-flag soup: the invalid state becomes *unrepresentable* instead of merely unlikely.

---

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves you the afternoon.

- **"The GC is slow / the engine is slow."** Almost never true. A periodic hitch that correlates with a game event is *your* per-frame allocation, not the collector's fault. The profiler timeline read against the event that triggers it names the real culprit; blaming the runtime is where people stop looking one step too early.
- **"Reordering the two systems fixed it."** It relocated the bug. A stale-read race that a reorder "fixes" will re-break the moment a third system enters the ordering. Treat a reorder-fix as a *diagnosis* (you found an order dependency) not a *cure* (you must make the ordering principled).
- **"The event system is broken."** The event system is fine; your subscription lifetimes aren't. Ghost and double-fire bugs are subscribe/unsubscribe asymmetry, not a bug in signals/the bus. Rewriting the messaging layer is the expensive wrong move.
- **"It's a rendering bug — the object is in the wrong place."** Wrong-position bugs are usually *transform/parenting* bugs (scene-graph structure), not rendering. The renderer faithfully drew the object where its world transform said to. Check the parent and the local-vs-world space before you touch anything graphical.
- **"It only happens on the player's machine, so it's their hardware."** For a deterministic sim, cross-platform divergence is usually a float-precision or un-seeded-RNG break in *your* determinism ([floating-point](../floating-point/_index.md)), not their hardware. The replay that diverges is telling you your determinism has a hole, not that the player has a bad GPU.
- **"Frame rate is fine, so performance isn't the problem."** Average FPS hides spikes. A game that averages 60 but hitches to 20 every few seconds has a per-frame allocation or a periodic system doing too much — visible in frame-time-ms, invisible in an FPS number. Read ms, not FPS.

---

## When to stop debugging

A staff engineer knows that *root cause is a goal, not a duty*. When players are affected right now, the job is to stop the bleeding first and diagnose second — and to do it without destroying the evidence.

**Mitigate/rollback first when:**

- **The bug is live and reaching players.** A build that corrupts saves, a state that soft-locks progression, a leak that crashes long sessions — pull or roll back the build now. Every additional player who hits it is a support cost and, with save corruption, a *permanent* one you can't undo later. The rollback is the mitigation; root-causing happens after the bleeding stops.
- **You have a mitigation but not a cause.** If disabling one system, feature-flagging one path, or reverting one commit makes the symptom stop, ship that stabilization even without understanding *why* it works. A stable game with an open investigation beats an unstable game with a half-formed theory.
- **The cost of continuing to debug live exceeds the cost of the workaround.** Chasing a heisenbug in production while players suffer is ego, not engineering. Stabilize, then reproduce it on your terms with the input log.

**Preserve the evidence while you stabilize.** The rollback instinct can destroy your ability to ever fix the bug, so before you revert:

- **Capture the input log / replay** from a session that reproduces it. This is the single most valuable artifact — it turns the bug into something you can re-run offline all week.
- **Snapshot the broken save file** (and a known-good one) before any migration or rollback touches it. Corrupted saves are the evidence *and* the victim; copy them aside.
- **Grab a profiler capture and a screenshot of the debug HUD** at the moment of failure — frame time, counts, state. Ten seconds of capture now saves you a re-reproduction later.
- **Record the exact build/commit** the failure occurred on, so the offline repro runs against the right code.

The discipline: **stabilize the player's experience immediately, but never at the cost of the one artifact that lets you fix it for good.** A staff engineer leaves an incident with the game stable *and* a reproducible case in hand — not one at the expense of the other.

---

## See also

- [Tools](./tools.md) — the instruments this playbook drives, and the setup that pays rent
- [Concepts ladder](./concepts.md) — the vocabulary and rung structure behind every failure mode here
- [Architecture at Scale](./lessons/L10-architecture-at-scale.md) — when a recurring bug is really a module-boundary problem
- [Game Programming Patterns](../game-programming-patterns/_index.md) — the observer, state, and component patterns whose failure modes appear above
- [Game Performance Optimization](../game-performance-optimization/_index.md) — deep coverage of hitches, leaks, and frame-time analysis
- [Game Engines](../game-engines/_index.md) — engine-specific debugger, profiler, and inspector behavior
