# Game AI — Agents, Pathfinding, and Believable Behavior: The Complete Ladder

Game AI is the craft of manufacturing the *impression* of intelligence in a player's mind — not simulating real cognition, and not the same discipline as machine learning. Almost everything you will encounter here is **authored behavior**: rules, state machines, trees, planners, and scoring functions a human designed on purpose, tuned for believability and fun rather than raw optimality. By the end of this ladder you will be able to design an agent's full stack — how it decides, how it moves, how it perceives and remembers, how it coordinates with teammates, and how a whole architecture is chosen and tuned so the finished creature is fun to fight, not just technically correct. Each level builds directly on the one before: decision-making tools evolve from FSM → behavior tree → utility scoring → planning, movement tools evolve from graph search → world representation → local steering, and it all culminates in perception/memory/coordination and the judgment to make it all serve the player's experience.

**How to use this lesson:** Read it top to bottom once for the full arc, then return to any level as a refresher — each is self-contained enough to re-teach itself. When you want to test yourself, do the "Prove it" line for that level before moving on.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand game AI as authored illusion, not ML; diagram the sense-think-act loop |
| 2 | Beginner | Design a finite state machine; recognize the transition-explosion problem |
| 3 | Novice | Model navigation as a weighted graph; hand-trace A* with an admissible heuristic |
| 4 | Novice | Choose grid/waypoint/navmesh representations; understand baking and path smoothing |
| 5 | Intermediate | Build steering behaviors and flocking; blend vs. prioritize competing forces |
| 6 | Intermediate | Build behavior trees; understand why Running makes them reactive |
| 7 | Advanced | Score actions with utility theory instead of branching |
| 8 | Advanced | Plan action sequences with GOAP; contrast with HTN and behavior trees |
| 9 | Expert | Build perception, memory, and squad coordination without a central brain |
| 10 | Master | Tune AI for fun; select a full architecture across decisions, movement, perception |

---

## Level 1 · The Illusion of Intelligence

**Capability:** Understand game AI as authored illusion, not machine learning; diagram the sense-think-act loop inside a game's update tick.

**Concepts in this level's cluster:** agent, NPC, sense-think-act loop (perception-decision-action loop), authored vs. learned behavior, believability vs. optimality, willing suspension of disbelief, perception filters, game loop / update tick, artificial stupidity.

**Teaching:** The foundational reframe of this whole ladder is that **believability, not intelligence, is the goal**. A Goomba that walks forward and reverses on collision, and a chess engine running deep minimax search, are both "game AI" in the same sense: both are programs that take in information about the world and produce output that changes it. Neither is actually thinking. The player's brain does the heavy lifting — humans are extraordinarily good at projecting intention onto moving things, and game AI's job is to give that projection something to land on.

Every agent — any entity that perceives and acts, whether an NPC, a flock member, or a spawner — runs some version of the **sense-think-act loop**: gather information (sense), decide what to do (think), change the world (act), and the changed world feeds back into the next sense phase. This loop is nested inside the game's own **update tick** (one iteration of `input → update → render`, typically 60 times a second). The AI step runs after physics (so it sees fresh collision data) and before rendering (so its choices show up on screen); critically, when the AI "acts" it usually sets an *intent* (a desired velocity, an animation flag) rather than teleporting the character directly — physics and animation systems fulfill the intent afterward.

The single biggest confusion beginners bring is assuming "game AI" means neural networks. It almost never does. **Machine learning** derives behavior from training data and optimizes a measurable metric; **authored behavior** — the dominant paradigm in shipped games — is hand-written rules optimizing for *player experience*. This is why **believability beats optimality**: a monster that always catches the player isn't scary, it's a wall; a sports opponent that never misses a shot isn't fun to play against. Deliberately building in limitations — **artificial stupidity** — is a real, respected design tool, not a compromise.

Perception is deliberately restricted, never omniscient. **Perception filters** — a field-of-view cone, a line-of-sight raycast, a sound radius, a short memory of "where I last saw you" — keep the agent's knowledge bounded so its behavior stays inside the **willing suspension of disbelief**: the player's readiness to accept the fiction as long as the AI stays consistent with their mental model of how that creature would behave. What breaks immersion isn't an agent making mistakes; it's an agent behaving in a way the player can't build a story around (teleporting, ignoring an obvious threat, seeing through walls).

**Prove it:** Explain to a friend why a patrolling Goomba and a chess engine are both "game AI," and diagram the sense-think-act loop for one enemy in a game you know, marking where each phase runs inside the game's update tick.

---

## Level 2 · Finite State Machines

**Capability:** Design an FSM for a simple enemy from scratch; explain transition explosion and how hierarchical FSMs mitigate it.

**Concepts in this level's cluster:** state, transition, transition condition, current-state variable, entry/exit actions, per-frame update pattern, hierarchical state machine (HSM), superstate, transition-explosion problem, resume state.

**Teaching:** A finite state machine formalizes the "think" phase from Level 1. The agent is always in exactly **one state** (Patrol, Chase, Attack, Flee) — the **current-state variable** is the machine's *entire memory*. Each state defines an **entry action** (fires once on entering — play an animation, reset a timer), a **per-frame update** (what happens every tick while in that state), and an **exit action** (fires once on leaving — cancel an animation, clear a flag). A **transition** is a directed edge guarded by a boolean **transition condition** evaluated against the live world (`distanceTo(player) < attackRange`). The standard runtime pattern checks transitions *before* executing behavior each frame, in a deliberately ordered priority (e.g., check FLEE before ATTACK) so simultaneous-trigger ambiguity doesn't produce nondeterministic behavior.

FSMs dominate introductory game AI because they are trivially cheap (a switch on an enum), transparent, and debuggable by logging state changes. But the FSM has no memory of history beyond "where am I right now" — if you need the agent to behave differently on a second encounter, you must add an explicit flag; the FSM won't infer it.

The scaling problem is the **transition-explosion problem**: with N states, the worst-case number of directed transitions grows as N×(N−1) — O(N²). Adding a STUNNED state to a four-state guard means potentially wiring a return transition from every other state, plus a **resume state** variable to remember what to go back to. **Hierarchical state machines (HSMs)** address this by nesting states inside **superstates**: a transition defined once on the superstate ("if health < 20%, flee") is automatically inherited by every child state, so you stop duplicating the same guard condition across a dozen states. HSMs push the ceiling higher but don't eliminate it — at large N, non-hierarchical dependencies still tangle the graph. That ceiling is exactly what motivates behavior trees on Level 6, and the pure movement limitations of a state-driven agent (it can chase, but *how* does it navigate there?) motivate pathfinding on Level 3.

**Prove it:** Draw and write pseudocode for a four-state enemy FSM with explicit transition conditions, then add two more behaviors and count how the transition arrows roughly double — that's the explosion made concrete.

---

## Level 3 · Graphs, Grids, and A*

**Capability:** Model any navigable space as a weighted graph and hand-trace A* to a provably optimal path.

**Concepts in this level's cluster:** graph, node, edge, weighted graph, grid map, breadth-first search (BFS), Dijkstra's algorithm, A*, g/h/f cost, heuristic, admissibility, consistency, Manhattan/Euclidean/Chebyshev/octile heuristics, open set, closed set, path reconstruction, weighted A*.

**Teaching:** A **graph** is nodes connected by (optionally weighted) **edges**; a **grid map** is a graph in disguise, where each passable tile is a node and adjacency defines edges. **Breadth-first search** explores in layers using a plain queue and finds the fewest-*edges* path — but that's only the cheapest path when every edge costs the same. **Dijkstra's algorithm** generalizes to variable costs by always expanding the lowest cumulative-cost (**g**) frontier node from a priority queue; it's optimal but explores uniformly in every direction, wasting effort on nodes heading away from the goal.

**A\*** adds a compass: a **heuristic** h(n) estimating remaining cost to the goal, so the priority queue (the **open set**) is sorted by **f = g + h** instead of g alone. Each node discovered gets a **parent pointer**; once the goal is popped from the open set, following parent pointers backward and reversing gives the final path (**path reconstruction**). Nodes fully processed move to the **closed set** and, with a consistent heuristic, are never revisited.

The heart of the algorithm is the correctness requirement on h(n): it must be **admissible** — never overestimate the true remaining cost. If it never overestimates, then whenever A* pops the goal, every node still in the open set has an f that's a valid lower bound on any complete path through it, so no cheaper path could have been missed. **Consistency** is stronger (the heuristic satisfies a triangle-inequality-like bound across every edge) and guarantees you never need to reopen a closed node. Practical heuristic choices: **Manhattan distance** (`|dx|+|dy|`) for four-directional grids, **Chebyshev** for eight-directional grids with uniform diagonal cost, **Octile** for eight-directional grids with geometric (~1.414) diagonal cost, and **Euclidean** straight-line distance as a general-purpose baseline (e.g., for navmeshes). Using the wrong heuristic for your movement model — Manhattan on an eight-directional grid — makes it overestimate and breaks the optimality guarantee. **Weighted A\*** deliberately inflates h by a constant W>1 to search faster at the cost of a bounded-suboptimal path — a common practical tradeoff when "close enough" is fine.

Obstacles simply never enter the open set — A* naturally routes around impassable terrain and prefers cheap terrain over expensive terrain because those are just edges with different costs. Complexity depends entirely on heuristic quality: a perfect heuristic expands only the optimal path; a zero heuristic degenerates to Dijkstra.

**Prove it:** Hand-trace A* across a small weighted grid with obstacles, writing the open set and the g/h/f values at each step, and explain why an admissible heuristic must never overestimate the true remaining cost.

---

## Level 4 · Navmeshes and World Representation

**Capability:** Choose among grid, waypoint-graph, and navmesh representations with justification; explain navmesh baking and why raw A* output needs smoothing.

**Concepts in this level's cluster:** grid map, waypoint graph, navigation mesh (navmesh), navmesh baking (voxelization, walkability filtering, agent-radius erosion, region segmentation, polygon generation), agent radius, step height, max slope, portal, polygon channel/corridor, funnel algorithm (SSFA / string pulling), off-mesh links, dynamic obstacles and navmesh carving, hierarchical pathfinding (HPA*).

**Teaching:** A* needs a graph, but level geometry isn't naturally one — that's the problem this level solves with three representations. **Grids** overlay a regular lattice; trivial to build and to update for dynamic obstacles (flip a cell), but memory-hungry at fine resolution and produce robotic, axis-aligned "staircase" paths. **Waypoint graphs** are hand-placed nodes at doorways and corners; tiny and designer-controlled, but coverage is only as good as what a human placed, and new obstacles between two connected nodes are invisible to the graph. **Navmeshes** — a set of convex polygons tiling the walkable surface — represent space continuously: an agent's position is a real point inside a polygon, open areas are covered by a few large polygons instead of millions of cells, and the geometry needed for tight path-smoothing is baked in. This is why Unity's NavMesh, Unreal's Recast/Detour, and Godot's NavigationServer all center on navmeshes for modern 3D games.

**Baking** a navmesh (the Recast pipeline, used across engines) runs: (1) **voxelization** of static geometry into a heightfield; (2) **walkability filtering** by max slope angle, min clearance height, and **step height** (the maximum rise counted as a step, not a wall); (3) **agent-radius erosion** — shrinking the walkable area inward by the agent's physical radius so its *center* never gets close enough to a wall for its *body* to clip it (this is why you must bake a separate navmesh per meaningfully different agent size — a tank cannot reuse a soldier's tight mesh); (4) region segmentation and (5) contour tracing into convex polygons with adjacency data. The shared edge between two adjacent polygons is a **portal**.

Running A* over this polygon graph gives you a **polygon channel/corridor** — a sequence of polygons — but connecting their centers with straight lines zig-zags unnaturally. The **funnel algorithm (Simple Stupid Funnel Algorithm / string pulling)** fixes this: imagine a taut string threaded through the portal sequence; it maintains an apex and a left/right boundary that narrow as each new portal is considered, snapping to a turn waypoint whenever a portal crosses the opposite boundary. The result is the geometrically shortest path through the corridor — hugging inside corners, running straight through open sections. This is *never optional* in production: raw A* polygon-center output looks broken in motion.

Levels have deliberate discontinuities (jumps, ladders, teleports) that polygon adjacency can't represent — **off-mesh links** bridge them, carrying their own traversal cost and animation type, and participate in A* like any other edge. Dynamic obstacles are best handled two different ways depending on how they move: moving agents get **local avoidance** (steering, Level 5) rather than mesh changes; slow-moving or stationary blockers (a pushed crate, a closed door) get **navmesh carving** — cutting a hole in the mesh around the obstacle, with a tunable carving latency to avoid re-carving every frame. For large worlds, **hierarchical pathfinding (HPA\*)** layers a coarse cluster-graph above the fine navmesh so long-distance routes are found by searching dozens of clusters instead of thousands of polygons.

**Prove it:** Given a level, choose among grid, waypoint-graph, and navmesh with justification; explain what baking a navmesh produces; show why raw A* output needs funnel-based smoothing before an agent walks it.

---

## Level 5 · Steering and Flocking

**Capability:** Combine path-following with separation and obstacle avoidance to move a crowd smoothly; know when to blend forces vs. prioritize them.

**Concepts in this level's cluster:** kinematic vs. dynamic movement, desired velocity, steering force, seek, flee, arrive, pursue, evade, wander, path following, obstacle avoidance, boids (separation, alignment, cohesion), local vs. global navigation, force blending vs. prioritization, context steering, RVO/ORCA.

**Teaching:** Where Level 4 gives you a route, steering decides *how a body actually moves along it*, frame by frame. **Kinematic movement** sets velocity directly (snappy, no inertia); **dynamic movement** — what almost every modern game uses — computes a **steering force** as `desired_velocity − current_velocity`, applies it as acceleration (clamped to `max_force`), and integrates into velocity (clamped to `max_speed`). This single subtraction underlies Craig Reynolds's whole taxonomy: **seek** points the desired velocity straight at the target (oscillates on arrival); **flee** is seek negated; **arrive** fixes the oscillation with a slowing radius that scales desired speed down as distance shrinks; **pursue**/**evade** target the moving target's *predicted future position* (`position + velocity × look_ahead_time`) rather than its current spot, which reads as noticeably smarter; **wander** produces organic meandering by seeking a point that drifts slowly around a circle projected ahead of the agent.

**Path following** connects steering to Level 4's output: rather than seeking the next waypoint directly (which produces overshoot-and-swing artifacts), you find the closest point on the path, advance a look-ahead distance, and seek that point — the "carrot on a stick." **Obstacle avoidance** is local and reactive: cast a speed-scaled detection box ahead, find the nearest intersecting obstacle, push laterally away from it with force inversely proportional to distance, and brake slightly.

**Boids** (Reynolds, 1987) produce flocking from three purely local rules applied per neighbor within a radius: **separation** (push away from crowding neighbors, weighted by closeness), **alignment** (steer toward neighbors' average heading), **cohesion** (steer toward neighbors' average position). No central controller — the emergent group motion comes entirely from these three vectors interacting. The crucial architectural distinction is **global navigation** (the navmesh/A* route — computed rarely, says "go this way overall") vs. **local navigation** (steering — computed every frame, says "but veer here, right now"). These two layers must cooperate: if local avoidance overrides global path-following too aggressively at a chokepoint, agents get stuck.

Combining multiple simultaneous forces is the central engineering decision: **weighted blending** sums all forces with tunable weights — smooth, but forces can cancel and freeze the agent (equal pulls in opposite directions summing to zero, or the "Buridan's ass" problem between two equal goals); **priority-based (truncated) steering** runs behaviors in ranked order and only lets a lower-priority force spend whatever force-budget remains — decisive, avoids the highest-priority behavior (avoidance) ever being diluted, but can produce abrupt transitions. **Context steering** is a middle path: behaviors vote interest/danger scores into a ring of discrete directions instead of vectors, sidestepping most cancellation and making the choice highly visualizable. For dense crowds, unilateral avoidance causes oscillation (both agents dodge the same way, mirror each other); **RVO/ORCA** solves this by having each agent take *half* the avoidance responsibility, computing a velocity guaranteed collision-free assuming the other agent does the same — eliminating the jitter, at the cost of assuming roughly circular agents and occasionally hitting a no-solution case in very tight spaces.

**Prove it:** Combine path-following with separation and obstacle avoidance to move a crowd down a corridor without clumping or jittering, and explain how you blend versus prioritize the competing steering forces.

---

## Level 6 · Behavior Trees

**Capability:** Build a behavior tree from composites, decorators, and leaves; explain why Running makes the tree reactive without explicit transitions.

**Concepts in this level's cluster:** tick, leaf node (condition, action), composite node (sequence, selector/fallback), decorator (inverter, repeater, succeeder, cooldown), Success/Failure/Running, blackboard, selector-over-sequences, preemption/interruption, stateful (memory) execution, on_abort callback.

**Teaching:** Where an FSM tracks *where it is*, a behavior tree has no memory of its own position — every **tick**, evaluation restarts at the root and flows downward. **Leaf nodes** do the real work: **condition** nodes ask a yes/no question and return instantly (Success/Failure, never Running, no side effects); **action** nodes do something and return **Running** while multi-frame work is in progress, then Success or Failure. **Composite nodes** combine children: a **sequence** runs children left-to-right and fails at the first failure (logical AND — think a recipe, one bad step ruins the dish); a **selector/fallback** runs children left-to-right and succeeds at the first success (logical OR — a troubleshooting checklist). **Decorators** wrap one child to invert its result, repeat it, force success, or gate it with a cooldown.

The whole point of the architecture is the **selector-over-sequences** idiom: a root Selector tries several child Sequences in priority order, each Sequence being a "mode" guarded by leading condition nodes (Attack Branch = CanSeePlayer AND InAttackRange AND FireWeapon; falls through to Chase Branch; falls through to Patrol). This directly encodes the same priority logic as an FSM — but with zero explicit state variables or transition wiring.

**Running is the mechanism that makes reactivity structural rather than programmatic.** Because every tick restarts at the root, if a higher-priority Sequence's conditions newly succeed while a lower-priority action is Running, the Selector picks the higher branch this tick and the running action is **preempted** — no "if chasing and player enters range, switch to attacking" transition was ever written; the tree structure provided it. In practice, most implementations use **stateful (memory) execution** — a composite remembers which child was Running and resumes there — while still re-evaluating higher-priority conditions every tick so preemption still works. Preempted actions need an **on_abort callback** to clean up side effects (cancel a pathfinding request, stop a looping sound) — forgetting this is one of the most common BT bugs.

A **blackboard** — a shared key-value store, usually per-agent — is the side channel nodes use to pass data without coupling directly: a condition that spots the player writes `target_ref`; a downstream action reads it. Behavior trees beat FSMs at scale because adding a behavior is *local* (graft a subtree, touch nothing else) rather than O(N) transition rewiring, and subtrees are reusable Lego bricks across agent types. FSMs still win for tiny state spaces, strict history-dependent transitions, and animation state machines. The next gap: BTs still require a designer to anticipate every branch explicitly — when many competing, continuously-varying considerations pile up, a branching tree becomes unwieldy, which is exactly what utility AI solves next.

**Prove it:** Convert your Level-2 FSM into a behavior tree, show how a selector-over-sequences encodes the same patrol/chase/attack logic, and explain why the Running status is what makes a behavior tree reactive.

---

## Level 7 · Utility AI

**Capability:** Score candidate actions with weighted considerations and response curves instead of branching logic.

**Concepts in this level's cluster:** consideration, response/utility curve (linear, power/exponential, logistic, step), normalization, weighting, aggregation (weighted sum vs. multiplicative), dual-utility (viability check), inertia bonus, Infinite Axis Utility System (IAUS), compensation factor, utility selector node, appraisal.

**Teaching:** Utility AI replaces binary branching with continuous scoring: every candidate action gets a set of **considerations** — narrow, single-purpose functions reading one raw world value (hunger level, threat distance), **normalizing** it to [0,1] via `(raw − min)/(max − min)` clamped, and passing it through a **response curve** to produce a [0,1] score. Curve choice *is* the design: **linear** for proportional relationships; **power/exponential** with n>1 (convex — ignore mild hunger, spike hard at acute hunger) or n<1 (concave — diminishing returns, e.g., a fourth nearby ally barely helps); **logistic/sigmoid** for soft thresholds (a distant threat scores near zero, then flips hard once within strike range); **step** as a binary gate, used sparingly or the system degenerates back into a decision tree.

Per-action scores are combined by **aggregation**: **weighted sum** is intuitive but lets one high score fully compensate for zeros elsewhere (wrong when a precondition is truly required); **multiplicative** aggregation — the IAUS default — means one near-zero consideration effectively vetoes the action, enforcing "all conditions must be somewhat met" without an explicit guard, at the cost of geometric score-shrinkage as considerations pile up (eight considerations at 0.7 each multiply to ~0.06). A **compensation factor** partially offsets this shrinkage. The **dual-utility** pattern runs a cheap binary **viability check** first (is there food nearby at all?) to discard clearly-inapplicable actions before paying for the full multi-consideration score — keeping cost proportional to viable actions, not all actions.

Selection is simple **argmax** (highest score wins), but naive argmax jitters when two scores hover near-equal; the standard fixes are an **inertia bonus** added to whichever action is currently running (sticks until beaten by more than the bonus) and/or a refractory **cooldown** after an action completes. Dave Mark's **Infinite Axis Utility System (IAUS)** formalizes the whole pattern — actions as first-class objects with considerations and curves reading from a shared context, multiplicative aggregation with compensation, data-driven so designers tune without code changes. Utility scoring integrates cleanly with behavior trees via a **utility selector node** that scores its children and runs the best-scorer instead of checking left-to-right, letting you drop continuous decision-making anywhere inside a tree.

The concrete argument for utility over a behavior tree: when a designer keeps asking "can it eat even while slightly threatened, if starving?", a BT answer means nesting more conditions and decorators, each edit risking breaking another branch. A utility answer is a curve-parameter tweak — local, designer-accessible, and composable, because **you design preferences, not priorities; preferences compose, priorities conflict.** The remaining gap: utility AI always picks the single best *next* action. It has no notion of committing to a multi-step sequence — an agent that is hungry, holding a key, and standing at a locked pantry can't reason "unlock door, then eat." That's what planning (Level 8) adds.

**Prove it:** Design a four-action utility scorer for an NPC (eat, sleep, flee, socialize) with named considerations and response curves per action, and explain a concrete case where utility selection beats a behavior tree.

---

## Level 8 · GOAP and Planning

**Capability:** Represent world state and actions as preconditions/effects; plan a valid action sequence via backward A* search; contrast with HTN and BTs.

**Concepts in this level's cluster:** world state (facts), precondition, effect, action cost, goal, planner (A* over state space), regressive (backward) planning, replanning, Hierarchical Task Network (HTN: compound task, primitive task, method), plan-ahead vs. react tradeoff.

**Teaching:** Goal-Oriented Action Planning frames decision-making as search. The **world state** is a small flat set of key-value **facts** (`has_ammo: false`, `door_open: false`) — deliberately local to the agent, not the whole game. An **action** is defined purely by its **preconditions** (facts that must hold for it to be applicable) and **effects** (facts it changes on completion), plus a numeric **action cost** the planner tries to minimize. A **goal** is a desired subset of world-state values (`enemy_dead = true`) — designer- or utility-selected, but *how* to reach it is never hand-authored; the planner discovers that.

The **planner** is A* over state space: nodes are world states, edges are actions, g is cumulative cost, h is commonly the count of unsatisfied goal conditions (admissible — each still costs at least 1). **Regressive (backward) planning** — starting from the goal and working backward through "which action produces this effect? what does *it* need?" — is far more efficient in practice than forward search because it only explores actions relevant to the goal; this is the formulation Jeff Orkin used for *F.E.A.R.* (2005), the canonical case study, whose ~12 shared GOAP actions (take cover, flush with grenade, flank) combined into tactically emergent squad behavior the designers never scripted directly — because the planner discovered novel action chains from first principles, and squad members shared coordination facts on a blackboard.

Plans execute step by step; **replanning** fires when a precondition fails at execution time, the world changes meaningfully, a higher-priority goal appears, or a periodic timer elapses — cheap enough (plans are short, typically 3–8 actions) to do frequently without a dedicated thread in most cases. Action **cost** is how preferences are expressed without hard-coding sequences: flanking costs more than a direct assault, so the planner defaults to direct assault but flanks when direct access is blocked.

**Hierarchical Task Networks (HTN)** offer an alternative, top-down formalism: **compound tasks** decompose into ordered **subtasks** via designer-authored **methods** conditioned on context, bottoming out in **primitive tasks** (executable actions). Where GOAP derives sequences bottom-up from a graph of preconditions/effects (high flexibility, emergent, harder to author precise guarantees), HTN gives designers explicit, predictable decomposition (high authorability, but only decompositions someone anticipated are possible). The **flexibility-vs-authorability tradeoff** is the crux: GOAP for open-ended emergent scenarios with a modest action set; HTN or behavior trees for scripted, narratively-controlled sequences where predictability matters more. Studios frequently mix all three: HTN for strategic structure, GOAP for tactical execution, BTs/FSMs for scripted set-pieces — with a fast **reactive layer** (BT/FSM) able to interrupt or suspend an in-progress plan for immediate threats, since planning trusts that its world state is accurate — and that accuracy is only as good as the perception system feeding it, which is exactly Level 9's subject.

**Prove it:** Specify five actions with preconditions and effects plus a goal, then hand-trace how the planner chains them into a valid plan, and contrast GOAP with HTN and with a behavior tree on flexibility versus authorability.

---

## Level 9 · Perception, Memory, and Coordination

**Capability:** Build sensing and memory that make agents search a last-known position and pick tactical cover; coordinate a squad without a central brain.

**Concepts in this level's cluster:** stimulus, vision cone, line-of-sight raycast, hearing/stimulus events, sensory memory, last-known position (LKP), confidence decay, predicted position, knowledge representation/belief state, shared blackboard, influence map, Environment Query System (EQS), cover selection, role assignment, decentralized coordination, squad director, alert states.

**Teaching:** Real perception is a pipeline, not a boolean `distance < 10`. **Stimulus detection** (the world generates visual, auditory, tactile events with position/intensity/type) feeds **filtering** — a **vision cone** (range + angle) followed by a **line-of-sight raycast** for sight; a hearing radius scaled by intensity, possibly occluded by walls, for sound — followed by attention/salience limits, followed by updating the agent's **belief state**. Vision-cone checks and raycasts are expensive, so production systems stagger perception updates (every 100–200ms, matching that humans can't react faster than ~150ms anyway) and pre-filter with spatial partitioning before any raycast.

The pipeline's output feeds **sensory memory**: a per-target record of entity, **last-known position (LKP)**, last-perception timestamp, and **confidence** — held at 1.0 while actively seen, decaying once sight breaks (e.g., halving every few seconds) until the memory expires. LKP is *not* the target's actual current position — it's where the agent last confirmed them, which is exactly the gap where player agency lives; some systems add a **predicted position** by extrapolating last-known velocity forward, capped to a sane horizon so it doesn't feel like cheating. **Alert states** (Unaware/Suspicious/Alert, or Green/Yellow/Red) are a coarse summary of belief that requires accumulated evidence (not a single noise) to escalate, preventing flicker, and can propagate to nearby agents with a deliberate communication delay.

**Knowledge representation** ranges from flat per-entity belief dictionaries, to hierarchical typed-predicate knowledge bases (the same fact format GOAP uses — clean separation: sensing writes facts, planner reads them), to full probabilistic location maps for dedicated stealth mechanics. A **shared blackboard** lets a squad pool knowledge: any agent can write a sighting, any other can read it — critically, tagged with timestamp and source so stale secondhand data is weighted with appropriate lower confidence than fresh personal perception.

**Influence maps** are a spatial grid where each cell accumulates a scalar (threat, ally presence, search coverage), diffused from sources with a falloff kernel, updated on a coarser interval than per-frame — agents sample this grid to make spatially-aware decisions cheaply (a lookup instead of scanning every agent). **Environment Query System (EQS)**-style queries generalize this to arbitrary tactical questions: generate candidate positions, filter by hard constraints (reachability, occupancy), score by weighted criteria (line-of-sight to threat, exposure, distance), select the best (or sample near the top for variety). **Cover selection** is the classic instance: cover nodes carry metadata (blocked directions, capacity) so multiple agents don't pile into the same spot.

**Squad coordination** works best decentralized: no commander issuing orders, but agents claiming roles (suppressor, flanker) from a shared registry, each independently the best candidate by distance/health/weapon — resilient because there's no single point of failure, and a role reopens automatically if its holder dies. **Spatial separation via influence maps** produces implicit flanking without any explicit coordination code, because each agent penalizes cells already claimed by allies. When sequencing genuinely matters (synchronized breaches), add only a **thin squad director** — a phase state machine (Patrol → Alert → Suppress → Assault → Search) that sets squad-level intent on the blackboard without micromanaging individual positions; agents retain full autonomy over their own execution. This is the "command intent" model, and it's the difference between resilient coordination and a fragile central brain.

**Prove it:** Design a sensing-plus-memory system that makes a guard search your last-known position after losing sight of you, use an influence map or environment-query to pick cover, and explain how a squad coordinates flanking without a single central "brain."

---

## Level 10 · Designing AI for Fun

**Capability:** Diagnose why "correct" AI feels unfun and apply the tuning levers; select and justify a full architecture across decisions, movement, and perception for a given game.

**Concepts in this level's cluster:** telegraphing/tells, reaction-time handicap, accuracy cap, burst/cooldown patterns, artificial stupidity (deliberate mistakes), Dynamic Difficulty Adjustment (DDA), rubber-banding, perceived vs. actual intelligence, AI Director, architecture selection, AI level-of-detail (LOD AI), time-slicing, simulation bubble, token system, debug tooling.

**Teaching:** This capstone reframes every prior level: the goal was never the most capable agent, but the most fun one. A perfectly optimal AI removes prediction and agency — the player feels erased, not outplayed, because they never had a chance to read what was happening. The fix isn't dumber AI; it's *legible, paced* AI.

**Telegraphing and tells** — a wind-up animation, an audio cue, a laser sight — communicate an upcoming action before it lands, giving a fair reaction window while also making the agent feel like a creature with a readable signature (a discovered pattern makes the *player* feel clever). **Reaction-time handicaps** insert an artificial buffer (roughly 0.2–0.4s, matching real human response latency) between perceiving a stimulus and acting on it — an instant-reacting AI is acting 10-18× faster than any human possibly could. **Accuracy caps** add noise/spread to aim so shots miss or graze at low difficulty and near-perfectly hit at high difficulty; **burst-and-cooldown** patterns (fire three shots, pause) create a readable rhythm and a window for the player to act. These three levers stack independently — a fast-reacting, inaccurate enemy reads completely differently from a slow, precise sniper.

**Artificial stupidity** — deliberate, *motivated* mistakes — is the counterintuitive core insight: an enemy that takes the second-best cover because a squadmate claimed the best, or glances at a distraction mid-attack, feels like a character choice, not a bug, and prevents the AI from feeling omniscient or robotic. The key discipline is that the mistake must always have an inferable motivation; unmotivated mistakes read as bugs.

**Dynamic Difficulty Adjustment (DDA)** measures player performance (time-to-kill, damage taken, accuracy) in real time and nudges AI or world parameters smoothly toward a target "flow" experience — invisibly, via rolling averages over several minutes and capped adjustment magnitude, never a visible snap (which reads as patronizing). **Rubber-banding** is DDA applied to racing/competitive games; the least controversial form helps the trailing player (feels like luck) rather than punishing the leader (feels like cheating). The **AI Director** pattern (Left 4 Dead) manages pacing and tension at the *session* level rather than tuning individual agents.

**Perceived vs. actual intelligence** is the senior-level insight: players judge AI entirely by what they can observe, not what it's actually computing. A simple state machine with excellent animation and audio can feel smarter than a sophisticated planner that acts silently. Investing in *expressibility* — barks, tells, visible suspicion meters — is as important as investing in the underlying decision quality; a hidden "tracker" AI (Alien: Isolation) that always knows the player's location but only ever expresses itself through a simpler visible-behavior layer is a legitimate, widely-used pattern.

**Architecture selection** is the synthesis of the entire ladder: the question is never "which is most powerful" but "which gives designers the control this game's intent needs." FSMs suit small, highly-authored, transparent characters; behavior trees suit hierarchical, interruptible, designer-editable logic; utility AI suits many continuously-competing options; GOAP/HTN suit emergent long-horizon planning; production games routinely combine them (a BT with a utility selector on top and GOAP sub-planners for tactical sequences). Selection must also account for the **performance layer**: **time-slicing** spreads agent updates across frames instead of updating every agent every frame; **AI level-of-detail (LOD AI)** runs cheap logic (or none) for agents outside the player's **simulation bubble**, upgrading seamlessly as the player approaches; a **token system** caps how many agents may attack simultaneously, keeping combat readable. None of this is tunable without **debug tooling** — behavior visualization, perception overlays, frame-stepping, and logging are not optional polish; they are how you close the gap between the AI you built and the AI players actually experience. The player's experience is the specification; every technical choice from Level 1 onward is only justified if it serves that experience.

**Prove it:** Take an enemy that is "too good" and tune it to be fun — enumerate the levers (telegraphing, reaction delays, accuracy caps, DDA, deliberate mistakes) — then choose and justify a full AI architecture for a given game pitch across decisions, movement, and perception.

---

## Glossary

**Accuracy handicap / accuracy cap** — Deliberate reduction in AI aim precision (spread/noise) as a tunable difficulty lever.

**Action (BT)** — A leaf node performing real work; returns Running while in progress, then Success/Failure.

**Action (GOAP)** — A discrete step defined by preconditions and effects; the planner chains actions to satisfy a goal.

**Admissibility** — A heuristic never overestimates true remaining cost; required for A* optimality.

**Agent** — Any entity that perceives its environment and acts on it: NPCs, flock members, spawners, turrets.

**Agent radius** — Clearance reserved around an agent during navmesh baking so its body doesn't clip walls.

**Aggregation (utility)** — Combining consideration scores into one action score: weighted sum or multiplicative.

**AI Director** — Session-level meta-AI (Left 4 Dead) managing pacing and tension rather than individual agents.

**AI LOD (level-of-detail)** — Reducing decision-making fidelity for agents far from the player to save CPU.

**Alert state** — Coarse categorical summary (Unaware/Suspicious/Alert) of an agent's perception situation.

**Alignment (boids)** — Steering toward neighbors' average heading.

**Artificial stupidity** — Deliberate, motivated limitations/mistakes that make AI feel human and keep it fun to fight.

**A\*** — Best-first graph search combining cost-so-far (g) with a heuristic estimate (h) via f = g + h.

**Authored behavior** — Hand-programmed rules; the dominant paradigm in shipped game AI, contrasted with learned (ML) behavior.

**Behavior tree (BT)** — A hierarchical tree of composite/decorator/leaf nodes, ticked from the root each frame, returning Success/Failure/Running.

**Believability** — The quality of AI that supports players' acceptance of an NPC's apparent intent; the primary success metric.

**Blackboard** — A shared key-value store nodes/agents read and write to communicate without direct coupling.

**Boids** — Reynolds's flocking model: separation, alignment, cohesion.

**Composite node (BT)** — Sequence (AND) or Selector (OR); combines children's results by a rule.

**Confidence (memory)** — Scalar certainty in a perceived-target record; decays over time without fresh perception.

**Consideration (utility)** — A named, single-purpose input mapping a normalized world value through a response curve to a utility score.

**Consistency (heuristic)** — Stronger than admissibility; guarantees a node is never reopened after closing.

**Cover selection** — Querying candidate cover positions and scoring by safety, exposure, and proximity.

**DDA (Dynamic Difficulty Adjustment)** — Real-time tuning of AI/world parameters based on measured player performance.

**Decorator (BT)** — Single-child wrapper modifying behavior/result (Inverter, Repeater, Cooldown, Succeeder).

**Dijkstra's algorithm** — Graph search expanding lowest-cumulative-cost nodes first; optimal for non-negative weights.

**EQS (Environment Query System)** — Generate/filter/score/select spatial candidates for tactical positioning.

**Entry/exit action (FSM)** — Code run once on entering/leaving a state.

**FSM (Finite State Machine)** — Agent in exactly one of a finite set of states; transitions fire on conditions.

**Funnel algorithm (SSFA)** — Path-smoothing over a navmesh polygon corridor via a narrowing left/right boundary.

**GOAP** — Goal-Oriented Action Planning; A* search over world states via action preconditions/effects.

**Heuristic** — Estimate of remaining cost to goal used to guide A*.

**HSM (Hierarchical State Machine)** — FSM with nested superstates sharing transitions across children.

**HTN (Hierarchical Task Network)** — Top-down planning via compound-task decomposition into subtasks via methods.

**IAUS (Infinite Axis Utility System)** — Dave Mark's formalized utility framework: multiplicative aggregation with compensation.

**Influence map** — Spatial grid accumulating a scalar (threat, ally presence) for cheap tactical queries.

**Inertia bonus (utility)** — Small score bonus for the currently-running action to prevent flip-flop jitter.

**Kinematic vs. dynamic movement** — Direct velocity-setting vs. force/acceleration-based movement with inertia.

**Last-known position (LKP)** — Where an agent last confirmed a target before losing sight; anchors search behavior.

**Line-of-sight (LOS) raycast** — Physics query determining whether geometry blocks visibility between two points.

**Manhattan/Chebyshev/Octile/Euclidean** — Grid-appropriate admissible heuristic distance functions.

**Navigation mesh (navmesh)** — Convex polygons tiling walkable surface; the modern pathfinding representation.

**Navmesh baking** — Offline pipeline (voxelize → filter → erode → segment → polygonize) producing a navmesh.

**Off-mesh link** — Authored connection (jump, ladder, teleport) bridging non-adjacent navmesh points.

**ORCA / RVO** — Reciprocal collision-avoidance algorithms where agents share responsibility for avoidance, eliminating oscillation.

**Perceived vs. actual intelligence** — The gap between how smart AI appears and what it's really computing; presentation drives perception.

**Perception filter** — Deliberate restriction on agent knowledge (FoV cone, sound range, memory).

**Precondition/Effect (GOAP)** — What an action requires to run / what it changes when it completes.

**Priority (steering)** — Running behaviors in ranked order, stopping once the force budget is spent.

**Regressive (backward) planning** — GOAP search starting from the goal and chaining backward to the current state.

**Replanning** — Re-invoking the GOAP planner when execution fails or world state changes invalidate the plan.

**Response curve** — Function (linear/power/logistic/step) mapping a normalized input to a utility score.

**Rubber-banding** — DDA applied to racing games; trailing player boosted, leader subtly slowed.

**Sense-think-act loop** — The canonical perceive/decide/act cycle every agent runs inside the game's update tick.

**Sensory memory** — Per-agent record of perceived entities, positions, timestamps, and confidence.

**Sequence (BT)** — Composite node: AND logic, fails at first child failure.

**Selector/Fallback (BT)** — Composite node: OR logic, succeeds at first child success.

**Squad director** — Thin phase-state-machine setting squad-level intent without micromanaging individual agents.

**State/Transition (FSM)** — A named mode / the directed, condition-guarded edge between modes.

**Steering behavior** — Per-tick force/velocity adjustment (seek, flee, arrive, pursue, evade, wander, avoidance).

**Telegraphing / tell** — A signal (animation, audio, visual) forecasting an AI action before it executes.

**Time-slicing** — Distributing AI updates across frames so not every agent updates every frame.

**Transition-explosion problem** — O(N²) growth in FSM transitions as states increase.

**Utility AI** — Scoring each candidate action via considerations/curves and selecting the highest scorer.

**Vision cone** — Angle-and-range volume defining what an agent can potentially see, gated by a LOS raycast.

**Weighted A\*** — A* with heuristic inflated by a constant W>1 for faster, bounded-suboptimal search.

**World state (GOAP)** — Flat set of key-value facts the planner reasons over.
