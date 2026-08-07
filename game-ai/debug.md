# Game AI: Debugging at Staff Level

> Why the agent looks stupid when the code is correct — a field guide to the failure modes of authored behavior, and the ordered moves that turn "it's acting weird" into a root cause.

The defining difficulty of debugging game AI is that **there is rarely a crash to catch.** The code executes, the tree ticks, the path returns — and the guard still moonwalks into a wall while the whole thing runs green. The bug is not an exception; it is a *believability regression*, a gap between what the agent does and what a watching human expects a mind to do. That gap is subjective, intermittent, emergent, and it lives in the data flowing between the sense-think-act layers, not in any single function. Staff-level debugging here is the practice of making that data-flow gap concrete: naming which layer failed, at which tick, on which input — and knowing when to stop and stabilize instead.

## How this layer fails

The failure modes of authored agents are specific to this domain and worth naming precisely, because each one has a different first move.

**Sense-layer failures — the agent's world is wrong before it thinks.** Line-of-sight against the wrong collision channel (sees through walls, or blind to a target in the open). Vision-cone angle or range mistuned. Stimulus events that don't respect wall occlusion, so a whisper "heard" through concrete. Last-known-position confidence decaying too fast (gives up instantly) or too slow (psychically tracks you forever). These produce an agent that reacts to a reality the player isn't in.

**Think-layer failures — correct inputs, wrong decision.** FSM transition explosion, where an eighth behavior wired to seven others leaves a gap no one tested and the agent falls into a dead state. Behavior-tree ordering bugs, where a selector's branches sit in the wrong priority and a low-priority action shadows the one that should fire. Utility-AI curve saturation, where a consideration hits 0 or 1 and either vetoes everything or drowns out every rival. GOAP producing a *valid but absurd* plan (picks up the banana to unlock the door) because an action's cost was never tuned. These are the hardest because everything upstream is correct.

**Act-layer failures — right decision, wrong motion.** The navmesh has a hole, an unbaked region, or two islands that look adjacent but share no edge. Funnel smoothing failing, so the agent clips corners or oscillates. Steering-force deadlock, where blended behaviors average two conflicting desires into a stall (the classic "vibrating in a doorway"). Path-following that overshoots waypoints because arrive-deceleration is missing. These are the most *visible* and, mercifully, the easiest to see with an overlay.

**Cross-layer and systemic failures — the ones that ruin weekends.** Blackboard write-order races: perception writes `TargetActor` the same tick decision reads it, and which wins depends on system execution order. Synchronized replan storms: a shared event invalidates every agent's plan on one frame and the frame hitches. Determinism drift: an un-seeded random makes the bug appear one run in twenty. AI-LOD seams: an agent behaves correctly at full fidelity and stupidly on the cheap distant loop, and the transition between them pops on camera. And the subtlest of all — the agent that works perfectly and is *no fun*, too accurate, too fast to react, exploiting no weakness the player can feel clever about.

## The triage sequence

The first fifteen minutes decide whether you spend an hour or a day. The order is not arbitrary; it walks the sense-think-act loop **in execution order, upstream to downstream**, because a fault in an early phase masquerades as a fault in a later one, and debugging downstream of a poisoned input is wasted motion.

**First: confirm you're debugging the right agent, and reproduce with the state overlay pinned.** In a crowd it is trivially easy to burn ten minutes on the wrong instance. Select the actual misbehaving agent, attach the gameplay-debugger overlay, and reproduce once. You are not diagnosing yet — you are establishing a repeatable observation.

**Second: read the sense layer.** Draw the perception overlay — cone, line-of-sight ray, stimuli, last-known-position. Ask the binary question: *does the agent's picture of the world match reality?* If the LOS ray passes through a wall or the LKP is stale, stop here — the think layer is reasoning correctly about garbage, and every further step downstream is a trap. Fix the input first.

**Third: read the think layer, but read its inputs, not its output.** With the world-picture confirmed good, dump the blackboard and the active decision node. The output ("chasing nothing") is the symptom; the input (`TargetActor` is a corpse reference) is the cause. Confirm the decision is *correct given its inputs*. If it is, the fault is act-layer and you move on; if it isn't, you've localized to the decision architecture.

**Fourth: read the act layer.** Only now do you draw the navmesh, the corridor, the funnel path, and the steering forces. By reaching this step you already know sensing and deciding are sound, so a stuck or clipping agent is a movement problem and nothing else.

The *why* of this order: each layer consumes the one before it. A stale last-known-position (sense) makes the search behavior (think) look broken, which sends the agent to the wrong place (act). Debug act-first and you'll "fix" three symptoms of one upstream cause and ship all three back the next week.

## Localizing the fault

Cutting the search space in half is the whole game. The domain gives you clean bisection axes:

**Bisect by layer (the primary cut).** The triage sequence *is* a bisection: sense, think, act are three roughly equal chunks of the pipeline, and the "does the input match reality / does the decision match the input" questions each eliminate a third in one observation. This is the highest-value cut and it's why triage order matters.

**Bisect the tree/graph by disabling branches.** For a behavior tree or utility set, temporarily force a subtree to always-fail (or gate an action's utility to zero) and see if the misbehavior vanishes. If it does, the fault is inside that branch; if not, it's elsewhere. You are binary-searching the decision structure the same way you'd bisect a commit history.

**Bisect the path by inspecting the corridor midpoint.** When movement fails, check where along the route it breaks. Path returns but agent stops at polygon 4 of 9 → the break is a navmesh connectivity or off-mesh-link issue at that seam, not a global pathfinding failure. You've halved a nine-node route to one edge.

**Bisect time with the recorder.** Scrub the visual log to the transition frame. Everything before it was fine, everything after is corrupted; the cause lives in the tick at the boundary. This converts a temporal search into a single-frame inspection.

**Bisect by agent count / LOD.** If a bug only appears in the crowd, halve the crowd. Gone → it's an interaction or contention bug (shared blackboard, crowd steering, replan storm), not per-agent logic. Still there at N=1 → it's the individual agent and the crowd was a red herring.

## The hard bugs

Five nightmares recur in this domain. Each has a signature and a cornering technique.

**The blackboard write-order race.** Perception writes a key the same tick the decision layer reads it; the winner depends on system execution order, so the agent reacts one frame late, or intermittently not at all. The tell is *intermittency correlated with frame timing* — it worsens under load. Corner it by logging the value with its writer and its tick into the temporal logger; the replay shows the read landing before the write on exactly the bad frames. The fix is ordering discipline (define the sense→think→act execution order explicitly), not a retry.

**The synchronized replan storm.** A shared world event (alarm, player death, objective flip) invalidates every agent's plan on the same frame; they all run A*/GOAP at once and the frame hitches, sometimes cascading as the hitch changes timing and triggers more replans. The tell is a *periodic profiler spike aligned to game events*, not to any single agent. Corner it in the profiler by correlating the spike with the broadcast, then confirm in the logger that all agents replanned on one tick. The fix is to stagger replans across frames and to make plan-invalidation lazy.

**The determinism-drift Heisenbug.** A rare misbehavior — the boss skips his tell, the guard picks an impossible target — that vanishes when you look and won't reproduce. The tell is *rarity plus non-reproducibility*, usually traceable to an un-seeded random or a frame-rate-dependent timestep. Corner it by making RNG seedable and logging the seed every session; when it recurs, you have the seed, and the unfixable becomes a deterministic regression test. Never chase this one by re-running and hoping.

**The navmesh phantom-connectivity bug.** An agent refuses to path between two areas that are visually adjacent, or takes an absurd detour. The tell is *"pathfinding is broken" that's actually a data problem*. Corner it by rendering navmesh *connectivity*, not just the polygons — two islands sharing an edge that never baked (agent radius too wide for the gap, a step-height mismatch, a dynamic prop carving the surface) look connected to the eye and are disjoint to the graph. The fix is in the bake parameters or the geometry, never in the search code.

**The "too good" agent.** Everything works — and playtesters hate it. The agent reacts in one frame, never misses, exploits no weakness, and reads as a cheating machine rather than an opponent. The tell is *technical correctness plus negative player sentiment*; there is no error to find because there is no error. Corner it not with a debugger but with the design levers from rung 10 — telegraphing, reaction-time handicaps, accuracy caps, deliberate mistakes — measured against player-experience metrics. This is the domain's ultimate lesson that correctness was never the specification.

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Learn them cold.

**"The pathfinding is broken."** Almost never the search algorithm — A* is correct and battle-tested. It is the *navmesh data*: a hole, an unbaked region, phantom connectivity, an agent radius that won't fit the passage. Debugging A* itself is the classic wasted afternoon.

**"The behavior tree logic is wrong."** Usually the tree is fine and the *blackboard is stale or written in the wrong order* — the tree is faithfully executing on bad inputs. Reading the tree structure for an hour when the fault is one poisoned key is the standard trap. Read the inputs before you read the logic.

**"The agent sees through walls, so the vision code is broken."** Frequently a *collision-channel or geometry* problem — the LOS ray is testing against the wrong layer, or a wall lacks the collision the ray expects. The perception logic is correct; the world it's raycasting against is misconfigured.

**"The steering is jittery, so the steering weights are wrong."** Often the *upstream path* is the culprit — an unsmoothed corridor or a path replanned every frame feeds the steering layer a target that jumps, and the agent faithfully chases the jitter. Tune the weights and you're polishing a symptom.

**"The utility AI made a random choice."** Utility AI is deterministic given its inputs; the "randomness" is a *consideration you didn't expect spiking* — a curve saturating, an input you forgot feeds the score. It feels random only because the scoring is opaque. The logged scores will show one number dominating.

**"It only breaks in the shipping build."** Reflexively blamed on optimization, but usually a *timing or determinism* difference — different frame pacing changes a race outcome, or a debug-only code path was masking the bug in dev. The bug was always there; the dev build was hiding it.

## When to stop debugging

Root-causing is a luxury with a budget, and a staff engineer knows when to spend stabilization instead. **Stop root-causing and mitigate first when the bug is player-facing and live, when it's intermittent and you lack a repro, or when the root cause sits in someone else's system and the fix isn't yours to make today.** A guard that occasionally T-poses in a shipped level is a rollback-or-flag decision, not a debugging-session decision — you stabilize now and diagnose on your own clock.

The mitigations, roughly in order of reach: **flag the behavior off** (disable the misbehaving branch or agent type via a feature toggle — the agent gets simpler but stops embarrassing you), **roll back** the change that introduced the regression if you can bisect it to one, or **clamp the symptom** (cap the reaction, force a fallback state) to buy time. All three trade believability for stability, which is the correct trade when the alternative is a visible broken agent in front of players.

The staff move is **preserving evidence while you stabilize.** Before you flag or roll back, capture the RNG seed, save the visual-logger recording, and note the exact build and repro conditions. The instinct under pressure is to make the bug go away as fast as possible; the discipline is to make it go away *and* keep everything you'd need to fix it properly next sprint. A mitigation that also destroys the repro has traded a live bug for a permanent mystery — you'll be back, with nothing. Stabilize the player's experience, protect the evidence, then root-cause on your own schedule.

## See also
- [Tools: the instrument panel for this domain](./tools.md)
- [Concepts: the ladder from illusion-of-intelligence to designing for fun](./concepts.md)
- [L06: Behavior Trees — where think-layer ordering bugs live](./lessons/L06-behavior-trees.md)
- [L04: Navmeshes and world representation — where "pathfinding is broken" actually lives](./lessons/L04-navmeshes-and-spatial-representation.md)
- [L09: Perception, memory, and coordination — the sense-layer and its races](./lessons/L09-perception-memory-coordination.md)
