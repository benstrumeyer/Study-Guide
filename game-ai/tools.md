# Game AI: Tools

> The staff engineer's instrument panel for authored agents — the overlays, loggers, and profilers that turn "the enemy is acting weird" into a coordinate, a tick number, and a fix.

Game AI has a cruel property: the code is correct and the agent still looks stupid. A behavior tree that ticks perfectly can still produce a guard who stares at a wall, because the fault lives in data the code never surfaces — a blackboard value written a frame too late, a navmesh polygon that never baked, a consideration curve that saturates. So the real skill here is not writing agents; it is **making the invisible visible**. Every tool below exists to pull one hidden layer of the sense-think-act loop onto the screen where your eyes can catch what your reasoning missed.

This is a discipline built on overlays and replays, not print statements. A patrolling agent generates thousands of decisions per minute across dozens of instances; you cannot `printf` your way through that. You instrument it so the game draws its own reasoning.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Gameplay debugger / agent state overlay** | "What does this specific agent think it's doing *right now*?" — current state, active BT node, blackboard values, target | First move on any single-agent misbehavior |
| **Visual logger (temporal replay)** | "What was true at the exact tick it went wrong?" — recorded perception, paths, decisions over time | Intermittent bugs, races, anything you can't reproduce on demand |
| **Navmesh / path visualization** | "Does the agent even have a valid route, and is the route what I think?" — baked polys, corridor, funnel path, off-mesh links | Anything movement-related: stuck agents, wall-clipping, "won't path" |
| **Perception debugger** | "What can this agent actually sense?" — vision cones, LOS rays, heard stimuli, last-known-position markers | Agent reacts too early, too late, or through walls |
| **EQS / query visualization** | "Why did it pick *that* cover spot?" — scored candidate points as a heatmap | Bad positional choices; cover, flank, retreat targets |
| **Influence-map overlay** | "What does the agent believe about space?" — threat/desirability scalar fields as a heatmap | Whole-squad spatial decisions, chokepoint avoidance |
| **CPU / frame profiler** | "What is the think phase costing, and which agent is the pig?" — per-tick time, path query cost, spikes | Frame hitches, scaling to N agents, budget planning |
| **Time controls (pause / slow-mo / single-step)** | "Can I freeze the exact frame and step it?" — tick-by-tick advance | Fast events: a one-frame decision flip, an animation-canceled attack |
| **Deterministic replay / seed capture** | "Can I make this bug happen again identically?" — fixed RNG seed + recorded inputs | Heisenbugs, utility-AI surprises, "it only did it once" |

## Core tools, deeply

### Gameplay debugger / agent state overlay
**What it is.** A live heads-up overlay you attach to one selected agent that prints its decision-layer internals on top of the game view: which FSM state or BT node is active, the full blackboard key-value dump, the current move target, and usually the perception summary. Unreal ships this as the Gameplay Debugger; Unity teams build the equivalent with on-screen `Debug` text plus gizmos; Godot exposes NavigationServer and process state similarly.

**How a staff engineer actually uses it.** The tutorial move is to glance at "current state." The staff move is to **watch the blackboard tick-by-tick and catch the frame where a value is wrong before the behavior is wrong.** Believable-agent bugs are almost always one layer upstream of where they show: the agent chases nothing because `TargetActor` is stale, not because the Chase branch is broken. You pin the overlay, reproduce, and read the *inputs* to the decision, not the decision. You also use it to confirm the agent is even the one you think — in a crowd it is easy to debug the wrong instance for ten minutes.

**One power move.** Select the misbehaving agent *at runtime* and freeze time (see time controls) with the overlay up. Now the blackboard is a static snapshot you can read like a stack trace: every considered input, frozen, at the moment of the bad choice.

**Blind spot.** It shows you *state*, not *history*. It cannot tell you that the value was correct two frames ago and got clobbered — by the time you read it, the damage is done and the cause has scrolled off. For that you need the temporal logger.

### Visual logger (temporal replay)
**What it is.** A recorder that timestamps and stores AI events — perception stimuli, path requests, decision changes, custom annotations — into a timeline you scrub after the fact. Unreal's Visual Logger is the reference implementation; the pattern is a ring buffer of structured AI events plus geometry you can replay frame by frame.

**How a staff engineer actually uses it.** This is your flight recorder, and the discipline is to **instrument before the incident, not after.** You annotate the moments that matter — "acquired target," "plan invalidated, replanning," "arrived at LKP" — so that when a QA report says "the guard gave up too early in the warehouse," you open the recording, scrub to the giveup, and read the confidence decay and the exact tick the last-known-position search timed out. It converts irreproducible bug reports into scrubbable evidence.

**One power move.** Log the *decision inputs alongside the decision*: for a utility agent, record every action's computed score each time it selects. When it makes a baffling choice, the timeline shows you which consideration spiked — no re-running required.

**Blind spot.** You only see what you chose to log. An un-annotated subsystem is a black hole in the replay, and the bug loves to live exactly there. The logger rewards foresight and punishes the assumption that "this part never breaks."

### Navmesh / path visualization
**What it is.** A rendering of the navigation data itself: the baked convex polygons tiling the walkable surface, the polygon adjacency graph A* runs over, the raw corridor a query returns, the funnel-smoothed polyline the agent actually follows, and the off-mesh links for jumps and ladders. Recast/Detour (Unreal), Unity's NavMesh visualization, and Godot's navigation debug all draw this.

**How a staff engineer actually uses it.** When an agent "won't move," the amateur debugs the movement code; the staff engineer **draws the navmesh first and looks for the hole.** Nine times out of ten the walkable surface simply isn't there — a dynamic prop carved it, the agent radius was too large to fit the doorway so no polygon spans it, or a step-height mismatch left a ledge disconnected. You also draw the corridor versus the funnel path to diagnose corner-clipping: if the agent shaves through geometry, the funnel string-pulling is the suspect, not steering.

**One power move.** Toggle the polygon *connectivity*, not just the polygons. Two navmesh islands that look visually adjacent but share no edge is the single most common "pathfinding is broken" root cause, and it is invisible until you render the links.

**Blind spot.** It shows the *static* baked world and the *planned* path. It cannot show you why the agent physically isn't tracking the path — that gap between a correct path and wrong motion is the steering layer's, and this tool is blind to it.

### Perception debugger
**What it is.** An overlay of the agent's sensing: vision cone (angle + range), the line-of-sight raycasts and where they hit geometry, hearing radii and the stimulus events that fired, and the retained last-known-position markers with their timestamps and confidence. 

**How a staff engineer actually uses it.** Perception bugs split cleanly into "senses too much" (shoots you through a wall) and "senses too little" (walks past you in the open), and this overlay tells you which instantly. You draw the LOS ray and watch where it terminates: if it passes through a wall the raycast is hitting the wrong collision channel; if it stops short on a thin decoration the geometry is over-blocking. For the "gave up too fast" class you watch the LKP confidence decay curve and the search radius.

**One power move.** Render the vision cone *and* the LOS ray together. A target inside the cone with a blocked ray is correct silence; a target inside the cone with a clear ray and no reaction means the fault is downstream in the decision layer, not perception — which immediately cuts your search space in half.

**Blind spot.** It shows what the agent *sensed*, not what it *remembers believing*. Sensory memory, team-shared knowledge, and the fusion of the two live on the blackboard, not the sensor — a correct sensor feeding a stale memory still produces a dumb agent, and this tool won't flag it.

### EQS / query and influence-map visualization
**What it is.** Two related spatial overlays. Environment-query visualization draws the set of candidate positions a query evaluated (cover, flank, retreat) colored by their aggregate score — best spots hot, rejected spots cold. Influence-map overlays draw the 2D scalar fields (threat, control, desirability) as a heatmap across the level. Unreal's EQS Testing Pawn is the canonical in-editor version: drop it in the level and watch the query score the space around it live.

**How a staff engineer actually uses it.** When an agent picks bad cover, "why" is a scoring question, and scores are invisible without a picture. You render the candidate cloud and read it like a topographic map: if the spot the agent chose is genuinely the hottest, your *scoring* is wrong (a test is weighted backwards, a distance falloff is inverted); if a better spot scored cold, your *generation* is wrong (the good point was never a candidate). The EQS testing pawn lets you tune this in-editor against static geometry before ever running the game.

**One power move.** Sweep the testing pawn through the space and watch the heatmap flow. Scoring bugs that hide at one position — a curve that only misbehaves at close range — reveal themselves as a discontinuity in the field as you move.

**Blind spot.** It scores the world *as the query sees it*. If the influence map feeding the query is stale or the candidate generation samples the wrong volume, the heatmap will be beautifully colored and completely wrong, and it looks authoritative while lying.

### CPU / frame profiler
**What it is.** Your engine's timeline profiler (Unreal Insights, the Unity Profiler, or equivalent) sliced to the AI think phase: per-tick decision cost, pathfinding query time, perception update cost, and the frame spikes when many agents replan at once.

**How a staff engineer actually uses it.** The believability work is worthless if it blows the frame budget, so you profile against a **per-agent think budget** you set deliberately, not against "is it fast enough." The characteristic AI profile bug is not steady cost — it is the *synchronized spike*: every agent replans on the same frame because a shared event invalidated all their plans at once, and the frame hitches. You look for the spike shape, then stagger the work (time-slice replans across frames, or use AI level-of-detail to drop distant agents to a cheap loop). Running full GOAP for 200 off-screen NPCs is the classic budget crime the profiler catches.

**One power move.** Profile with agent count as the independent variable — 10, 50, 200 — and read the *slope*, not the absolute. A cost that grows super-linearly (agents sensing each other, crowd avoidance) will kill you at ship scale even when it's fine in the test level.

**Blind spot.** It tells you what is slow, never whether it is *correct*. A profiler is perfectly happy with a fast agent making the wrong decision, and it will never once mention that the guard is stuck.

### Time controls & deterministic replay
**What it is.** Pause, slow-motion, and single-tick-advance over the simulation, ideally paired with a captured RNG seed and recorded inputs so a run is byte-identical on replay.

**How a staff engineer actually uses it.** Many AI faults are one-frame events — a decision that flips and flips back, an attack canceled the tick after it starts — and at real speed your eye never catches them. You slow time to read the transition, then single-step to isolate the exact tick. For the whole class of "it only did it once" bugs — utility AI producing a surprise, a race between perception and decision — determinism is the only cure: capture the seed, and the Heisenbug becomes a regression test.

**One power move.** The moment a rare bug appears, freeze and capture the seed *before* touching anything. A reproducible seed turns an unfileable "sometimes the boss skips his tell" into a fixable, verifiable bug — and later into a test that fails until you fix it.

**Blind spot.** Determinism is fragile. One un-seeded random call, one frame-rate-dependent timestep, one bit of physics nondeterminism, and the replay diverges from the real run — and a replay that doesn't reproduce the bug is worse than none, because it convinces you the bug is gone.

## Choosing under pressure

**"An agent is stuck / won't move."** Navmesh visualization first — draw the polys and connectivity and look for the missing surface or the disconnected island. Only if the navmesh is intact and the path is valid do you move to steering and the state overlay.

**"An agent reacts wrong to the player — too early, too late, through walls."** Perception debugger first — cone, LOS ray, stimuli. It splits the bug into sensing-too-much vs. sensing-too-little in seconds and tells you whether to keep digging in perception or jump to the decision layer.

**"An agent makes a baffling *choice* (wrong target, wrong cover, wrong action)."** State overlay to read the inputs to the decision, then the scoring visualization (EQS heatmap for positions, logged utility scores for actions). The choice is downstream of a number; find the number.

**"It hitches / won't scale to the crowd."** Profiler first, with agent count as the variable. Find the spike shape (synchronized replan) or the bad slope (super-linear sensing), then time-slice or apply AI LOD.

**"It happened once and I can't reproduce it."** Deterministic replay and the visual logger — capture the seed, scrub the timeline. Do not try to reproduce by hand; you will waste the afternoon.

## Setup that pays rent

The incident is not the time to add instrumentation — by then the agent has already shipped or the repro has already vanished. Configure this *before* you need it:

- **Wire the state overlay for every agent type from day one.** Current decision node plus a full blackboard dump is the single highest-leverage view in the domain, and it costs nothing to leave permanently available behind a debug key.
- **Annotate the temporal logger at the decision boundaries as you write them** — "acquired target," "plan invalidated," "arrived at LKP," "utility scores this tick." You are recording the flight data before the crash. Un-logged code is where the bug will hide.
- **Set an explicit per-agent think budget and a profiler marker around the think phase.** A named budget turns "feels fine" into a number you can defend, and the marker means the first profiling pass is one click, not an afternoon of adding scopes.
- **Make randomness seedable and log the seed every session.** This one decision converts the entire Heisenbug class from unfixable to reproducible, and it is nearly free if you do it before the RNG calls are scattered everywhere.
- **Keep navmesh and perception overlays bound to hotkeys in dev builds.** The two most common bug classes (movement, sensing) each have a one-key answer; make that key exist before QA files the report.
- **Add AI level-of-detail hooks early**, even as stubs. Retrofitting LOD into a system that assumed every agent runs full fidelity is a rewrite; leaving the seam in from the start is a line.

The through-line: the agents in this domain are opaque by default and only become debuggable when you decide, in advance, to make them draw their own minds. Do that work up front and every tool above becomes a hotkey instead of a heroics session.
