Game Ai. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/high-level-lesson.md)
5. [Illusion Of Intelligence](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L01-illusion-of-intelligence.md)
6. [Finite State Machines](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L02-finite-state-machines.md)
7. [Pathfinding A Star](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L03-pathfinding-a-star.md)
8. [Navmeshes And Spatial Representation](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L04-navmeshes-and-spatial-representation.md)
9. [Steering And Flocking](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L05-steering-and-flocking.md)
10. [Behavior Trees](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L06-behavior-trees.md)
11. [Utility Ai](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L07-utility-ai.md)
12. [Goap And Planning](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L08-goap-and-planning.md)
13. [Perception Memory Coordination](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L09-perception-memory-coordination.md)
14. [Designing Ai For Fun](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/lessons/L10-designing-ai-for-fun.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/game-ai/dictionary.md)


Part 1. Index.

Game AI, Agents, Pathfinding, and Believable Behavior.
From dumb enemies to convincing agents: state machines, behavior trees, pathfinding, and steering.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: The Illusion of Intelligence: What Game AI Really Is
L02: Finite State Machines: Patrol, Chase, Attack
L03: Pathfinding I: Graphs, Grids, and A
L04: Pathfinding II: Navmeshes and Representing the World
L05: Movement That Feels Alive: Steering and Flocking
L06: Behavior Trees: Reactive Decisions That Scale
L07: Utility AI: Scoring the World to Choose
L08: Planning Ahead: GOAP and Goal Oriented Agents
L09: Senses, Memory, and Squads: Knowledge Driven AI
L10: Designing AI for Fun: Difficulty, Believability, and Judgment


Part 2. Rubric.

Game AI, Agents, Pathfinding, and Believable Behavior: Self Assessment Rubric.

Rate yourself by what you can do on demand, not what you've heard of, skimmed a blog post about, or could look up in ten minutes. Be honest: find the highest rung where every capability described feels solid and automatic, something you could execute under interview conditions or in a live codebase without hesitation. That rung is your frontier. Everything above it is your study target.


Part 3. Concepts.

Game AI, Agents, Pathfinding, and Believable Behavior.

The CONCEPTS Ladder.

This ladder maps the terrain from zero to mastery in Game AI. Each rung names an idea cluster, pairs it with a proof artifact called the "handle," and points to the matching lesson. The rungs are ordered by dependency: the mental models installed on earlier rungs are the vocabulary and intuition that make later rungs legible. You cannot skip rungs.

Rung 1 Beginner The Illusion of Intelligence.

Concept cluster: Game AI is not machine learning, it is authored behavior designed to produce the impression of intelligence in a player's mind. The fundamental unit is the agent: any entity that perceives its environment, makes decisions, and acts. Non player characters (NPCs) are agents. So is a turret or a spawner. The canonical model for how an agent exists in a running game is the sense think act loop: each update tick the agent gathers perceptual inputs (sense), runs decision logic (think), and produces outputs like movement or animation (act). Believability, not optimality, is the design goal; a chess engine that plays a perfect endgame is not good game AI if it stops being fun.

The single most important idea on this rung is the willing suspension of disbelief goal: players do not need an agent to behave correctly in every case, they need it to feel correct in the cases they notice. This framing licenses every shortcut and approximation that comes later in the ladder. It also immediately distinguishes two families of behavior: authored behavior, where a designer explicitly specifies every state and transition, and learned behavior, where parameters emerge from training data. The ladder focuses on authored systems because they dominate shipped games and because their failure modes are the designer's responsibility to understand.

The sense think act loop runs inside the game's main update tick, usually once per frame or at a fixed simulation rate. Understanding where in that tick each phase runs, and that it is bounded by a per agent CPU budget, is essential before you touch any concrete structure. See L1.

Handle: Explain to a friend why a patrolling Goomba and a chess engine are both "game AI," and diagram the sense think act loop for one enemy in a game you know, marking where each phase runs inside the game's update tick.

Rung 2 Beginner Finite State Machines.

Concept cluster: A finite state machine (FSM) formalizes the think phase of rung 1. The agent is always in exactly one state (Patrol, Chase, Attack, Flee). Each state defines what the agent does per tick (its entry action, its per frame update, and its exit action). Transitions are directed edges between states, each guarded by a condition (e.g., moves from Patrol to Chase). A hierarchical state machine (HSM) nests states inside super states, allowing shared transitions and reducing duplication. The core scaling problem is transition explosion: with N states the worst case number of transitions is N², and each new behavior can require wiring transitions to and from every existing state.

FSMs are the workhorse of introductory game AI for good reason: they are trivial to implement (a switch on an enum), cheap to execute (one condition check per candidate transition), and easy to debug (log which state is active). Every other decision architecture in this ladder is ultimately measured against the FSM baseline because FSMs make the tradeoffs visible. The transition explosion problem is not hypothetical, a real game enemy with eight behaviors has potentially 56 directed transitions to author and test. That pain is the direct motivation for behavior trees on rung 6, and the movement limitations of a purely state driven agent motivate the pathfinding work on rung 3. See L2.

Handle: Draw and write pseudocode for a four state enemy FSM with explicit transition conditions, then identify exactly where it starts to break (the combinatorial transition explosion) when you add two more behaviors.

Rung 3 Novice Graphs, Grids, and A.

Concept cluster: Graph search answers the question "how do I get from here to there?" A graph is a set of nodes connected by weighted edges; costs represent distance, time, or danger. Grid maps are a common special case where each cell is a node and movement to adjacent cells has a fixed or terrain scaled cost. Breadth first search (BFS) finds shortest paths when all edges have equal cost. Dijkstra's algorithm generalizes to arbitrary positive costs by always expanding the lowest cost frontier node first. A adds a heuristic h(n), an estimate of the remaining cost to the goal, to Dijkstra's open set priority, giving nodes closer to the goal a boost. For A to be guaranteed optimal, the heuristic must be admissible (never overestimate) and consistent (satisfies the triangle inequality across edges). Common heuristics are Manhattan distance for four directional grids and Euclidean distance for free movement. Each node tracked in the open set carries g (cost from start), h (heuristic to goal), and f = g + h. When the goal is popped from the open set, the path is reconstructed by following parent pointers back to the start.

A is not a curiosity, it is the practical core of nearly every pathfinding system in shipped games, either directly or as the graph search engine inside a higher level planner. Internalizing the open/closed set mechanics and the admissibility requirement is necessary because every later rung that involves movement (navmeshes, hierarchical pathfinding, GOAP) either runs A or reasons about why it does not. The rung raises its own successor question: A needs a graph to search over, but level geometry is not naturally a graph. That is the problem navmeshes solve on rung 4. See L3.

Handle: Hand trace A across a small weighted grid with obstacles, writing the open set and the g, h, and f values at each step, and explain why an admissible heuristic must never overestimate the true remaining cost.

Rung 4 Novice Navmeshes and World Representation.

Concept cluster: A navigation mesh (navmesh) is a collection of convex polygons that tiles the walkable surface of a level. It is one of three main world representations: waypoint graphs (sparse manually placed nodes connected by edges), grid maps (uniform or hierarchical cells), and navmeshes (polygon based continuous surfaces). Navmesh baking is the offline or cook time process of analyzing level geometry and producing the polygon set, respecting agent radius (the agent must fit through every passage) and step height (the maximum vertical step an agent can climb). A is run over the dual graph of the navmesh, one node per polygon, edges between adjacent polygons, to find a sequence of polygons from source to destination. That raw sequence is a corridor, not a path; the funnel algorithm (also called the Simple Stupid Funnel or string pulling) tightens the corridor into a smooth polyline that hugs corners. Off mesh links extend the navmesh with authored connections for jumps, ladders, or teleports that geometry cannot represent. Dynamic obstacles can be handled by carving holes in the navmesh at runtime or by re baking affected regions. Hierarchical pathfinding layers a coarse abstract graph (e.g., room to room) over the fine navmesh to enable fast long distance route planning.

Navmeshes are the de facto standard in modern game engines. Unreal Engine's Recast/Detour system, Unity's built in NavMesh, and Godot's NavigationServer all produce polygon navmeshes and expose funnel smoothed paths. Understanding what baking produces, and why funnel smoothing is not optional, prevents the classic mistake of shipping agents that walk through level geometry corners or waste CPU re baking large areas for small obstacles. Navmeshes give the agent a route; converting that route into fluid, physically plausible motion among other moving agents is the steering problem addressed on rung 5. See L4.

Handle: Given a level, choose among grid, waypoint graph, and navmesh representations with justification, explain what "baking a navmesh" produces, and show why raw A output needs funnel based smoothing before an agent walks it.

Rung 5 Intermediate Steering and Flocking.

Concept cluster: Steering behaviors translate a desired destination (or path) into per frame velocity adjustments for a single moving agent. The foundational behaviors from Craig Reynolds's 1999 paper are: seek (accelerate toward a target), flee (accelerate away), arrive (seek with deceleration zone), pursue (seek a moving target's predicted future position), and evade. Path following applies seek/arrive along the waypoints produced by rung 4. Obstacle avoidance deflects the agent away from nearby geometry. Boids, also from Reynolds, model flocks using three local rules applied per agent: separation (avoid crowding neighbors), alignment (steer toward average heading), and cohesion (steer toward average position). These three rules produce emergent flocking without any central coordination. For dense crowds of agents, Reciprocal Velocity Obstacles (RVO) and its successor ORCA compute collision free velocities analytically, assuming other agents will also apply the algorithm, making crowd avoidance smooth and jitter free. Kinematic movement treats the agent as a point with instant velocity changes; dynamic movement adds mass and applies forces, producing more realistic acceleration curves. When multiple behaviors run simultaneously, their outputs must be combined: weighted blending sums forces and normalizes; prioritized blending runs behaviors in priority order and stops at the first non zero output.

Steering is the layer between the navmesh path (a list of waypoints) and the animation system (a velocity or root motion input). Getting this layer wrong produces the characteristic "ice skating" or "wall hugging" feel that players notice immediately. Blending versus prioritization is a genuine engineering decision, blending can produce agents that average conflicting forces into a deadlock, while prioritization can make low priority behaviors feel ignored. This rung completes the movement stack (graph search on rung 3, world representation on rung 4, local motion on rung 5). With movement solid, the ladder pivots back to the decision layer and the scalability problems FSMs leave unsolved. See L5.

Handle: Combine path following with separation and obstacle avoidance to move a crowd down a corridor without clumping or jittering, and explain how you blend versus prioritize the competing steering forces.

Rung 6 Intermediate Behavior Trees.

Concept cluster: A behavior tree (BT) is a tree of nodes that is traversed ("ticked") from the root each update. Leaf nodes are either action nodes (do something, return Running while in progress, then Success or Failure) or condition nodes (test something, return Success or Failure immediately). Composite nodes combine children: a sequence node ticks children left to right and returns Failure at the first child failure (logical AND); a selector (or fallback) node ticks children left to right and returns Success at the first child success (logical OR). Decorator nodes wrap a single child to invert its result, limit tick count, add a timer, or force a repeated tick. The Running status is the architectural key: it allows a long running action to span multiple frames without blocking the tree, and it allows the tree to re evaluate conditions on every tick, making the agent reactive to world changes without explicit transition wiring. A blackboard is a shared key value store that nodes read from and write to, decoupling producers and consumers of information. BTs are more modular and composable than FSMs: a sub tree can be authored once and reused as a node in many places.

Behavior trees became the dominant decision architecture in AAA games through the mid 2010s (Halo 2's pioneering use, then widespread adoption via Unreal Engine's built in BT system) because they solve the FSM transition explosion problem while remaining designer editable. The trade off is that BTs are still fundamentally reactive: the designer must anticipate every situation and author a branch for it. When many behaviors compete on continuous, scored criteria, how hungry is the agent? how scared? how curious?, a branching tree becomes unwieldy, which is exactly the gap utility AI fills on rung 7. See L6.

Handle: Convert your rung 2 FSM into a behavior tree, show how a selector over sequences encodes the same patrol/chase/attack logic, and explain why the Running status is what makes a behavior tree reactive.

Rung 7 Advanced Utility AI.

Concept cluster: Utility theory replaces binary branching with continuous scoring. Each candidate action has a set of considerations, named input signals drawn from the blackboard (e.g., current health, distance to food, time since last sleep). Each consideration maps its raw value through a response curve (linear, quadratic, logistic, etc.) to a normalized score in 0, 1. The per consideration scores for an action are aggregated (typically multiplied, so a near zero consideration can veto the action, or summed with weights) to produce the action's overall utility. The agent selects the action with the highest utility. Dual utility systems first rank actions into tiers, then apply weighted scoring within tiers, preventing urgent survival actions from being outscored by minor preferences. The Infinite Axis Utility System (IAUS), documented by Dave Mark, formalizes this approach. Utility scorers can be integrated with behavior trees: the utility layer selects which sub tree to execute, while the BT handles the execution detail within each behavior.

Utility AI produces emergent, nuanced behavior that surprises even its designers, because combinations of inputs the designer never explicitly tested can produce novel action selections. The downside is debuggability: when an agent makes an unexpected choice, tracing which consideration pushed which score requires dedicated tooling. The deeper limitation is that utility AI is still choosing the single best next action, it has no concept of planning a sequence. An agent that is hungry, holding a key, and standing in front of a locked pantry will correctly score "eat" highly but cannot reason that it must unlock the door first. That gap, multi step planning, is what GOAP addresses on rung 8. See L7.

Handle: Design a four action utility scorer for an NPC (eat, sleep, flee, socialize) with named considerations and response curves per action, and explain a concrete case where utility selection beats a behavior tree.

Rung 8 Advanced GOAP and Planning.

Concept cluster: Goal Oriented Action Planning (GOAP) frames decision making as a search problem. The world state is a set of boolean or numeric facts (HasKey: false, DoorOpen: false, HungerLevel: 0.8). Each action has preconditions (world state facts that must be true) and effects (world state facts it changes). A goal specifies a desired world state. The GOAP planner runs A over the space of world states, starting from the current state and searching for a sequence of actions whose chained effects satisfy the goal, this is regressive (backward) planning: start from the goal and find actions whose effects match it, then satisfy their preconditions. Replanning fires when execution fails or world state changes invalidate the current plan. Hierarchical Task Networks (HTNs) are an alternative planning formalism where high level tasks decompose into ordered subtasks via methods, giving designers more explicit control over plan structure at the cost of some flexibility. The most famous GOAP case study is F.E.A.R. (Monolith, 2005), where each AI action encoded a small, composable world state change, producing emergent squad tactics from simple rules. The core tradeoff is flexibility versus authorability: GOAP can produce plans the designer never anticipated (good and bad), while HTNs give the designer more predictable decomposition.

Planning is the most flexible decision model in the ladder precisely because it separates what the agent wants (the goal) from how it gets there (the plan). This separation means a new action added to the action set automatically participates in planning without any transition wiring. The practical cost is planner complexity and the risk of the agent finding plans that are technically valid but narratively absurd ("why did the guard pick up the banana to unlock the door?"). Cost functions on actions and goal priorities manage this. Planning still depends entirely on what the agent knows, a planner with a stale world state produces wrong plans, which makes accurate perception and knowledge representation the next critical topic on rung 9. See L8.

Handle: Specify five actions with preconditions and effects plus a goal, then hand trace how the planner chains them into a valid plan, and contrast GOAP with HTN and with a behavior tree on flexibility versus authorability.

Rung 9 Expert Perception, Memory, and Coordination.

Concept cluster: Perception systems determine what an agent knows about the world. Vision is typically modeled with a cone check (is the target within angle and range?) followed by a line of sight raycast against level geometry. Hearing is modeled with stimulus events: a gunshot broadcasts a sound stimulus to all agents within radius, filtered by walls. Raw perception feeds a sensory memory layer: the agent does not immediately forget a target it loses sight of; instead it retains the last known position (LKP) with a timestamp and confidence score, driving search behavior. Knowledge representation decides which facts live on a per agent blackboard versus a shared team blackboard. Influence maps are 2D scalar fields overlaid on the level: each cell accumulates a value from nearby agents or events (e.g., "threat level"), letting agents make spatially aware decisions by sampling the map. Environment Query System (EQS) style queries evaluate a set of candidate positions against a set of criteria (cover from threat, proximity to ally, line of sight to target) and return the best scoring position, this is how agents pick cover intelligently. Squad coordination assigns roles (flanker, suppressor, breacher) and synchronizes actions (wait for signal, then move) without requiring a single central controller; decentralized coordination via shared blackboard and role tokens is more robust to agent loss than a central squad brain.

This rung is where agents cross from mechanical competence to genuine tactical believability. The difference between an agent that loses sight of you and immediately stops caring versus one that searches your last known position, radios teammates, and cuts off your likely escape routes is entirely explained by perception memory and coordination. The expert trap is to implement all of this and produce an agent that is too good, which is exactly the synthesis rung 10 addresses. See L9.

Handle: Design a sensing plus memory system that makes a guard search your last known position after losing sight of you, use an influence map or environment query to pick cover, and explain how a squad coordinates flanking without a single central "brain."

Rung 10 Master Designing AI for Fun.

Concept cluster: The capstone reframes every prior rung: the goal was never the most capable agent but the most fun, fair, and memorable one. Artificial stupidity is the deliberate engineering of agent limitations so that players feel capable and engaged. Telegraphing and tells are animation, audio, or visual cues that warn the player a dangerous action is coming, they make the agent feel readable and fair without reducing its lethality. Reaction time handicaps delay the frame at which the agent "notices" stimuli; accuracy caps add jitter to projectile aim; both are tunable per difficulty level. Dynamic Difficulty Adjustment (DDA) monitors player performance metrics (deaths, time to kill, accuracy) and nudges AI parameters in real time to keep the player in a flow state. Rubber banding is DDA applied to racing games: trailing AI accelerates, leading AI slows. Perceived intelligence, the player's subjective read of how smart the enemy is, often diverges from the agent's actual capability; a few well chosen tells and deliberate misses can make a weaker agent feel smarter than one playing optimally. Architecture selection at the staff level means asking: what failure modes can the player exploit and will those feel fun or frustrating? What authoring burden does this architecture impose on the design team? What is the per agent CPU budget, and does this architecture fit inside it? AI level of detail (AI LOD) reduces the think phase fidelity for agents far from the camera, running full GOAP for 200 distant NPCs is wasteful; a simple scripted loop is not.

This rung turns a toolbox of techniques into engineering judgment. A senior or staff game AI programmer can read a design doc for a new game and map its agent requirements to a justified architecture selection across all three layers, decision, movement, and perception, with honest estimates of authoring cost, runtime budget, and failure modes. The most important insight this rung delivers is that the player's experience is the specification, and every technical choice from rung 1 onward is only justified if it serves that experience. See L10.

Handle: Take an enemy that is "too good" and tune it to be fun, enumerate the levers (telegraphing, reaction delays, accuracy caps, DDA, deliberate mistakes), then choose and justify a full AI architecture for a given game pitch across decisions, movement, and perception.


Part 4. High Level Lesson.

Game AI, Agents, Pathfinding, and Believable Behavior: The Complete Ladder.

Game AI is the craft of manufacturing the impression of intelligence in a player's mind, not simulating real cognition, and not the same discipline as machine learning. Almost everything you will encounter here is authored behavior: rules, state machines, trees, planners, and scoring functions a human designed on purpose, tuned for believability and fun rather than raw optimality. By the end of this ladder you will be able to design an agent's full stack, how it decides, how it moves, how it perceives and remembers, how it coordinates with teammates, and how a whole architecture is chosen and tuned so the finished creature is fun to fight, not just technically correct. Each level builds directly on the one before: decision making tools evolve from FSM becomes behavior tree becomes utility scoring becomes planning, movement tools evolve from graph search becomes world representation becomes local steering, and it all culminates in perception/memory/coordination and the judgment to make it all serve the player's experience.

How to use this lesson: Read it top to bottom once for the full arc, then return to any level as a refresher, each is self contained enough to re teach itself. When you want to test yourself, do the "Prove it" line for that level before moving on.

The 10 Level Map.

Level 1 The Illusion of Intelligence.

Capability: Understand game AI as authored illusion, not machine learning; diagram the sense think act loop inside a game's update tick.

Concepts in this level's cluster: agent, NPC, sense think act loop (perception decision action loop), authored vs. learned behavior, believability vs. optimality, willing suspension of disbelief, perception filters, game loop / update tick, artificial stupidity.

Teaching: The foundational reframe of this whole ladder is that believability, not intelligence, is the goal. A Goomba that walks forward and reverses on collision, and a chess engine running deep minimax search, are both "game AI" in the same sense: both are programs that take in information about the world and produce output that changes it. Neither is actually thinking. The player's brain does the heavy lifting, humans are extraordinarily good at projecting intention onto moving things, and game AI's job is to give that projection something to land on.

Every agent, any entity that perceives and acts, whether an NPC, a flock member, or a spawner, runs some version of the sense think act loop: gather information (sense), decide what to do (think), change the world (act), and the changed world feeds back into the next sense phase. This loop is nested inside the game's own update tick (one iteration of, typically 60 times a second). The AI step runs after physics (so it sees fresh collision data) and before rendering (so its choices show up on screen); critically, when the AI "acts" it usually sets an intent (a desired velocity, an animation flag) rather than teleporting the character directly, physics and animation systems fulfill the intent afterward.

The single biggest confusion beginners bring is assuming "game AI" means neural networks. It almost never does. Machine learning derives behavior from training data and optimizes a measurable metric; authored behavior, the dominant paradigm in shipped games, is hand written rules optimizing for player experience. This is why believability beats optimality: a monster that always catches the player isn't scary, it's a wall; a sports opponent that never misses a shot isn't fun to play against. Deliberately building in limitations, artificial stupidity, is a real, respected design tool, not a compromise.

Perception is deliberately restricted, never omniscient. Perception filters, a field of view cone, a line of sight raycast, a sound radius, a short memory of "where I last saw you", keep the agent's knowledge bounded so its behavior stays inside the willing suspension of disbelief: the player's readiness to accept the fiction as long as the AI stays consistent with their mental model of how that creature would behave. What breaks immersion isn't an agent making mistakes; it's an agent behaving in a way the player can't build a story around (teleporting, ignoring an obvious threat, seeing through walls).

Prove it: Explain to a friend why a patrolling Goomba and a chess engine are both "game AI," and diagram the sense think act loop for one enemy in a game you know, marking where each phase runs inside the game's update tick.

Level 2 Finite State Machines.

Capability: Design an FSM for a simple enemy from scratch; explain transition explosion and how hierarchical FSMs mitigate it.

Concepts in this level's cluster: state, transition, transition condition, current state variable, entry/exit actions, per frame update pattern, hierarchical state machine (HSM), superstate, transition explosion problem, resume state.

Teaching: A finite state machine formalizes the "think" phase from Level 1. The agent is always in exactly one state (Patrol, Chase, Attack, Flee), the current state variable is the machine's entire memory. Each state defines an entry action (fires once on entering, play an animation, reset a timer), a per frame update (what happens every tick while in that state), and an exit action (fires once on leaving, cancel an animation, clear a flag). A transition is a directed edge guarded by a boolean transition condition evaluated against the live world. The standard runtime pattern checks transitions before executing behavior each frame, in a deliberately ordered priority (e.g., check FLEE before ATTACK) so simultaneous trigger ambiguity doesn't produce nondeterministic behavior.

FSMs dominate introductory game AI because they are trivially cheap (a switch on an enum), transparent, and debuggable by logging state changes. But the FSM has no memory of history beyond "where am I right now", if you need the agent to behave differently on a second encounter, you must add an explicit flag; the FSM won't infer it.

The scaling problem is the transition explosion problem: with N states, the worst case number of directed transitions grows as N no (N−1), O(N²). Adding a STUNNED state to a four state guard means potentially wiring a return transition from every other state, plus a resume state variable to remember what to go back to. Hierarchical state machines (HSMs) address this by nesting states inside superstates: a transition defined once on the superstate ("if health 20%, flee") is automatically inherited by every child state, so you stop duplicating the same guard condition across a dozen states. HSMs push the ceiling higher but don't eliminate it, at large N, non hierarchical dependencies still tangle the graph. That ceiling is exactly what motivates behavior trees on Level 6, and the pure movement limitations of a state driven agent (it can chase, but how does it navigate there?) motivate pathfinding on Level 3.

Prove it: Draw and write pseudocode for a four state enemy FSM with explicit transition conditions, then add two more behaviors and count how the transition arrows roughly double, that's the explosion made concrete.

Level 3 Graphs, Grids, and A.

Capability: Model any navigable space as a weighted graph and hand trace A to a provably optimal path.

Concepts in this level's cluster: graph, node, edge, weighted graph, grid map, breadth first search (BFS), Dijkstra's algorithm, A, g/h/f cost, heuristic, admissibility, consistency, Manhattan/Euclidean/Chebyshev/octile heuristics, open set, closed set, path reconstruction, weighted A.

Teaching: A graph is nodes connected by (optionally weighted) edges; a grid map is a graph in disguise, where each passable tile is a node and adjacency defines edges. Breadth first search explores in layers using a plain queue and finds the fewest edges path, but that's only the cheapest path when every edge costs the same. Dijkstra's algorithm generalizes to variable costs by always expanding the lowest cumulative cost (g) frontier node from a priority queue; it's optimal but explores uniformly in every direction, wasting effort on nodes heading away from the goal.

A adds a compass: a heuristic h(n) estimating remaining cost to the goal, so the priority queue (the open set) is sorted by f = g + h instead of g alone. Each node discovered gets a parent pointer; once the goal is popped from the open set, following parent pointers backward and reversing gives the final path (path reconstruction). Nodes fully processed move to the closed set and, with a consistent heuristic, are never revisited.

The heart of the algorithm is the correctness requirement on h(n): it must be admissible, never overestimate the true remaining cost. If it never overestimates, then whenever A pops the goal, every node still in the open set has an f that's a valid lower bound on any complete path through it, so no cheaper path could have been missed. Consistency is stronger (the heuristic satisfies a triangle inequality like bound across every edge) and guarantees you never need to reopen a closed node. Practical heuristic choices: Manhattan distance  for four directional grids, Chebyshev for eight directional grids with uniform diagonal cost, Octile for eight directional grids with geometric ( 1.414) diagonal cost, and Euclidean straight line distance as a general purpose baseline (e.g., for navmeshes). Using the wrong heuristic for your movement model, Manhattan on an eight directional grid, makes it overestimate and breaks the optimality guarantee. Weighted A deliberately inflates h by a constant W 1 to search faster at the cost of a bounded suboptimal path, a common practical tradeoff when "close enough" is fine.

Obstacles simply never enter the open set, A naturally routes around impassable terrain and prefers cheap terrain over expensive terrain because those are just edges with different costs. Complexity depends entirely on heuristic quality: a perfect heuristic expands only the optimal path; a zero heuristic degenerates to Dijkstra.

Prove it: Hand trace A across a small weighted grid with obstacles, writing the open set and the g/h/f values at each step, and explain why an admissible heuristic must never overestimate the true remaining cost.

Level 4 Navmeshes and World Representation.

Capability: Choose among grid, waypoint graph, and navmesh representations with justification; explain navmesh baking and why raw A output needs smoothing.

Concepts in this level's cluster: grid map, waypoint graph, navigation mesh (navmesh), navmesh baking (voxelization, walkability filtering, agent radius erosion, region segmentation, polygon generation), agent radius, step height, max slope, portal, polygon channel/corridor, funnel algorithm (SSFA / string pulling), off mesh links, dynamic obstacles and navmesh carving, hierarchical pathfinding (HPA).

Teaching: A needs a graph, but level geometry isn't naturally one, that's the problem this level solves with three representations. Grids overlay a regular lattice; trivial to build and to update for dynamic obstacles (flip a cell), but memory hungry at fine resolution and produce robotic, axis aligned "staircase" paths. Waypoint graphs are hand placed nodes at doorways and corners; tiny and designer controlled, but coverage is only as good as what a human placed, and new obstacles between two connected nodes are invisible to the graph. Navmeshes, a set of convex polygons tiling the walkable surface, represent space continuously: an agent's position is a real point inside a polygon, open areas are covered by a few large polygons instead of millions of cells, and the geometry needed for tight path smoothing is baked in. This is why Unity's NavMesh, Unreal's Recast/Detour, and Godot's NavigationServer all center on navmeshes for modern 3D games.

Baking a navmesh (the Recast pipeline, used across engines) runs: (1) voxelization of static geometry into a heightfield; (2) walkability filtering by max slope angle, min clearance height, and step height (the maximum rise counted as a step, not a wall); (3) agent radius erosion, shrinking the walkable area inward by the agent's physical radius so its center never gets close enough to a wall for its body to clip it (this is why you must bake a separate navmesh per meaningfully different agent size, a tank cannot reuse a soldier's tight mesh); (4) region segmentation and (5) contour tracing into convex polygons with adjacency data. The shared edge between two adjacent polygons is a portal.

Running A over this polygon graph gives you a polygon channel/corridor, a sequence of polygons, but connecting their centers with straight lines zig zags unnaturally. The funnel algorithm (Simple Stupid Funnel Algorithm / string pulling) fixes this: imagine a taut string threaded through the portal sequence; it maintains an apex and a left/right boundary that narrow as each new portal is considered, snapping to a turn waypoint whenever a portal crosses the opposite boundary. The result is the geometrically shortest path through the corridor, hugging inside corners, running straight through open sections. This is never optional in production: raw A polygon center output looks broken in motion.

Levels have deliberate discontinuities (jumps, ladders, teleports) that polygon adjacency can't represent, off mesh links bridge them, carrying their own traversal cost and animation type, and participate in A like any other edge. Dynamic obstacles are best handled two different ways depending on how they move: moving agents get local avoidance (steering, Level 5) rather than mesh changes; slow moving or stationary blockers (a pushed crate, a closed door) get navmesh carving, cutting a hole in the mesh around the obstacle, with a tunable carving latency to avoid re carving every frame. For large worlds, hierarchical pathfinding (HPA ) layers a coarse cluster graph above the fine navmesh so long distance routes are found by searching dozens of clusters instead of thousands of polygons.

Prove it: Given a level, choose among grid, waypoint graph, and navmesh with justification; explain what baking a navmesh produces; show why raw A output needs funnel based smoothing before an agent walks it.

Level 5 Steering and Flocking.

Capability: Combine path following with separation and obstacle avoidance to move a crowd smoothly; know when to blend forces vs. prioritize them.

Concepts in this level's cluster: kinematic vs. dynamic movement, desired velocity, steering force, seek, flee, arrive, pursue, evade, wander, path following, obstacle avoidance, boids (separation, alignment, cohesion), local vs. global navigation, force blending vs. prioritization, context steering, RVO/ORCA.

Teaching: Where Level 4 gives you a route, steering decides how a body actually moves along it, frame by frame. Kinematic movement sets velocity directly (snappy, no inertia); dynamic movement, what almost every modern game uses, computes a steering force as, applies it as acceleration (clamped to max force), and integrates into velocity (clamped to max speed). This single subtraction underlies Craig Reynolds's whole taxonomy: seek points the desired velocity straight at the target (oscillates on arrival); flee is seek negated; arrive fixes the oscillation with a slowing radius that scales desired speed down as distance shrinks; pursue/evade target the moving target's predicted future position  rather than its current spot, which reads as noticeably smarter; wander produces organic meandering by seeking a point that drifts slowly around a circle projected ahead of the agent.

Path following connects steering to Level 4's output: rather than seeking the next waypoint directly (which produces overshoot and swing artifacts), you find the closest point on the path, advance a look ahead distance, and seek that point, the "carrot on a stick." Obstacle avoidance is local and reactive: cast a speed scaled detection box ahead, find the nearest intersecting obstacle, push laterally away from it with force inversely proportional to distance, and brake slightly.

Boids (Reynolds, 1987) produce flocking from three purely local rules applied per neighbor within a radius: separation (push away from crowding neighbors, weighted by closeness), alignment (steer toward neighbors' average heading), cohesion (steer toward neighbors' average position). No central controller, the emergent group motion comes entirely from these three vectors interacting. The crucial architectural distinction is global navigation (the navmesh/A route, computed rarely, says "go this way overall") vs. local navigation (steering, computed every frame, says "but veer here, right now"). These two layers must cooperate: if local avoidance overrides global path following too aggressively at a chokepoint, agents get stuck.

Combining multiple simultaneous forces is the central engineering decision: weighted blending sums all forces with tunable weights, smooth, but forces can cancel and freeze the agent (equal pulls in opposite directions summing to zero, or the "Buridan's ass" problem between two equal goals); priority based (truncated) steering runs behaviors in ranked order and only lets a lower priority force spend whatever force budget remains, decisive, avoids the highest priority behavior (avoidance) ever being diluted, but can produce abrupt transitions. Context steering is a middle path: behaviors vote interest/danger scores into a ring of discrete directions instead of vectors, sidestepping most cancellation and making the choice highly visualizable. For dense crowds, unilateral avoidance causes oscillation (both agents dodge the same way, mirror each other); RVO/ORCA solves this by having each agent take half the avoidance responsibility, computing a velocity guaranteed collision free assuming the other agent does the same, eliminating the jitter, at the cost of assuming roughly circular agents and occasionally hitting a no solution case in very tight spaces.

Prove it: Combine path following with separation and obstacle avoidance to move a crowd down a corridor without clumping or jittering, and explain how you blend versus prioritize the competing steering forces.

Level 6 Behavior Trees.

Capability: Build a behavior tree from composites, decorators, and leaves; explain why Running makes the tree reactive without explicit transitions.

Concepts in this level's cluster: tick, leaf node (condition, action), composite node (sequence, selector/fallback), decorator (inverter, repeater, succeeder, cooldown), Success/Failure/Running, blackboard, selector over sequences, preemption/interruption, stateful (memory) execution, on abort callback.

Teaching: Where an FSM tracks where it is, a behavior tree has no memory of its own position, every tick, evaluation restarts at the root and flows downward. Leaf nodes do the real work: condition nodes ask a yes/no question and return instantly (Success/Failure, never Running, no side effects); action nodes do something and return Running while multi frame work is in progress, then Success or Failure. Composite nodes combine children: a sequence runs children left to right and fails at the first failure (logical AND, think a recipe, one bad step ruins the dish); a selector/fallback runs children left to right and succeeds at the first success (logical OR, a troubleshooting checklist). Decorators wrap one child to invert its result, repeat it, force success, or gate it with a cooldown.

The whole point of the architecture is the selector over sequences idiom: a root Selector tries several child Sequences in priority order, each Sequence being a "mode" guarded by leading condition nodes (Attack Branch = CanSeePlayer AND InAttackRange AND FireWeapon; falls through to Chase Branch; falls through to Patrol). This directly encodes the same priority logic as an FSM, but with zero explicit state variables or transition wiring.

Running is the mechanism that makes reactivity structural rather than programmatic. Because every tick restarts at the root, if a higher priority Sequence's conditions newly succeed while a lower priority action is Running, the Selector picks the higher branch this tick and the running action is preempted, no "if chasing and player enters range, switch to attacking" transition was ever written; the tree structure provided it. In practice, most implementations use stateful (memory) execution, a composite remembers which child was Running and resumes there, while still re evaluating higher priority conditions every tick so preemption still works. Preempted actions need an on abort callback to clean up side effects (cancel a pathfinding request, stop a looping sound), forgetting this is one of the most common BT bugs.

A blackboard, a shared key value store, usually per agent, is the side channel nodes use to pass data without coupling directly: a condition that spots the player writes target ref; a downstream action reads it. Behavior trees beat FSMs at scale because adding a behavior is local (graft a subtree, touch nothing else) rather than O(N) transition rewiring, and subtrees are reusable Lego bricks across agent types. FSMs still win for tiny state spaces, strict history dependent transitions, and animation state machines. The next gap: BTs still require a designer to anticipate every branch explicitly, when many competing, continuously varying considerations pile up, a branching tree becomes unwieldy, which is exactly what utility AI solves next.

Prove it: Convert your Level 2 FSM into a behavior tree, show how a selector over sequences encodes the same patrol/chase/attack logic, and explain why the Running status is what makes a behavior tree reactive.

Level 7 Utility AI.

Capability: Score candidate actions with weighted considerations and response curves instead of branching logic.

Concepts in this level's cluster: consideration, response/utility curve (linear, power/exponential, logistic, step), normalization, weighting, aggregation (weighted sum vs. multiplicative), dual utility (viability check), inertia bonus, Infinite Axis Utility System (IAUS), compensation factor, utility selector node, appraisal.

Teaching: Utility AI replaces binary branching with continuous scoring: every candidate action gets a set of considerations, narrow, single purpose functions reading one raw world value (hunger level, threat distance), normalizing it to 0,1 via clamped, and passing it through a response curve to produce a 0,1 score. Curve choice is the design: linear for proportional relationships; power/exponential with n 1 (convex, ignore mild hunger, spike hard at acute hunger) or n 1 (concave, diminishing returns, e.g., a fourth nearby ally barely helps); logistic/sigmoid for soft thresholds (a distant threat scores near zero, then flips hard once within strike range); step as a binary gate, used sparingly or the system degenerates back into a decision tree.

Per action scores are combined by aggregation: weighted sum is intuitive but lets one high score fully compensate for zeros elsewhere (wrong when a precondition is truly required); multiplicative aggregation, the IAUS default, means one near zero consideration effectively vetoes the action, enforcing "all conditions must be somewhat met" without an explicit guard, at the cost of geometric score shrinkage as considerations pile up (eight considerations at 0.7 each multiply to 0.06). A compensation factor partially offsets this shrinkage. The dual utility pattern runs a cheap binary viability check first (is there food nearby at all?) to discard clearly inapplicable actions before paying for the full multi consideration score, keeping cost proportional to viable actions, not all actions.

Selection is simple argmax (highest score wins), but naive argmax jitters when two scores hover near equal; the standard fixes are an inertia bonus added to whichever action is currently running (sticks until beaten by more than the bonus) and/or a refractory cooldown after an action completes. Dave Mark's Infinite Axis Utility System (IAUS) formalizes the whole pattern, actions as first class objects with considerations and curves reading from a shared context, multiplicative aggregation with compensation, data driven so designers tune without code changes. Utility scoring integrates cleanly with behavior trees via a utility selector node that scores its children and runs the best scorer instead of checking left to right, letting you drop continuous decision making anywhere inside a tree.

The concrete argument for utility over a behavior tree: when a designer keeps asking "can it eat even while slightly threatened, if starving?", a BT answer means nesting more conditions and decorators, each edit risking breaking another branch. A utility answer is a curve parameter tweak, local, designer accessible, and composable, because you design preferences, not priorities; preferences compose, priorities conflict. The remaining gap: utility AI always picks the single best next action. It has no notion of committing to a multi step sequence, an agent that is hungry, holding a key, and standing at a locked pantry can't reason "unlock door, then eat." That's what planning (Level 8) adds.

Prove it: Design a four action utility scorer for an NPC (eat, sleep, flee, socialize) with named considerations and response curves per action, and explain a concrete case where utility selection beats a behavior tree.

Level 8 GOAP and Planning.

Capability: Represent world state and actions as preconditions/effects; plan a valid action sequence via backward A search; contrast with HTN and BTs.

Concepts in this level's cluster: world state (facts), precondition, effect, action cost, goal, planner (A over state space), regressive (backward) planning, replanning, Hierarchical Task Network (HTN: compound task, primitive task, method), plan ahead vs. react tradeoff.

Teaching: Goal Oriented Action Planning frames decision making as search. The world state is a small flat set of key value facts, deliberately local to the agent, not the whole game. An action is defined purely by its preconditions (facts that must hold for it to be applicable) and effects (facts it changes on completion), plus a numeric action cost the planner tries to minimize. A goal is a desired subset of world state values, designer or utility selected, but how to reach it is never hand authored; the planner discovers that.

The planner is A over state space: nodes are world states, edges are actions, g is cumulative cost, h is commonly the count of unsatisfied goal conditions (admissible, each still costs at least 1). Regressive (backward) planning, starting from the goal and working backward through "which action produces this effect? what does it need?", is far more efficient in practice than forward search because it only explores actions relevant to the goal; this is the formulation Jeff Orkin used for F.E.A.R. (2005), the canonical case study, whose 12 shared GOAP actions (take cover, flush with grenade, flank) combined into tactically emergent squad behavior the designers never scripted directly, because the planner discovered novel action chains from first principles, and squad members shared coordination facts on a blackboard.

Plans execute step by step; replanning fires when a precondition fails at execution time, the world changes meaningfully, a higher priority goal appears, or a periodic timer elapses, cheap enough (plans are short, typically 3, 8 actions) to do frequently without a dedicated thread in most cases. Action cost is how preferences are expressed without hard coding sequences: flanking costs more than a direct assault, so the planner defaults to direct assault but flanks when direct access is blocked.

Hierarchical Task Networks (HTN) offer an alternative, top down formalism: compound tasks decompose into ordered subtasks via designer authored methods conditioned on context, bottoming out in primitive tasks (executable actions). Where GOAP derives sequences bottom up from a graph of preconditions/effects (high flexibility, emergent, harder to author precise guarantees), HTN gives designers explicit, predictable decomposition (high authorability, but only decompositions someone anticipated are possible). The flexibility vs authorability tradeoff is the crux: GOAP for open ended emergent scenarios with a modest action set; HTN or behavior trees for scripted, narratively controlled sequences where predictability matters more. Studios frequently mix all three: HTN for strategic structure, GOAP for tactical execution, BTs/FSMs for scripted set pieces, with a fast reactive layer (BT/FSM) able to interrupt or suspend an in progress plan for immediate threats, since planning trusts that its world state is accurate, and that accuracy is only as good as the perception system feeding it, which is exactly Level 9's subject.

Prove it: Specify five actions with preconditions and effects plus a goal, then hand trace how the planner chains them into a valid plan, and contrast GOAP with HTN and with a behavior tree on flexibility versus authorability.

Level 9 Perception, Memory, and Coordination.

Capability: Build sensing and memory that make agents search a last known position and pick tactical cover; coordinate a squad without a central brain.

Concepts in this level's cluster: stimulus, vision cone, line of sight raycast, hearing/stimulus events, sensory memory, last known position (LKP), confidence decay, predicted position, knowledge representation/belief state, shared blackboard, influence map, Environment Query System (EQS), cover selection, role assignment, decentralized coordination, squad director, alert states.

Teaching: Real perception is a pipeline, not a boolean. Stimulus detection (the world generates visual, auditory, tactile events with position/intensity/type) feeds filtering, a vision cone (range + angle) followed by a line of sight raycast for sight; a hearing radius scaled by intensity, possibly occluded by walls, for sound, followed by attention/salience limits, followed by updating the agent's belief state. Vision cone checks and raycasts are expensive, so production systems stagger perception updates (every 100, 200ms, matching that humans can't react faster than 150ms anyway) and pre filter with spatial partitioning before any raycast.

The pipeline's output feeds sensory memory: a per target record of entity, last known position (LKP), last perception timestamp, and confidence, held at 1.0 while actively seen, decaying once sight breaks (e.g., halving every few seconds) until the memory expires. LKP is not the target's actual current position, it's where the agent last confirmed them, which is exactly the gap where player agency lives; some systems add a predicted position by extrapolating last known velocity forward, capped to a sane horizon so it doesn't feel like cheating. Alert states (Unaware/Suspicious/Alert, or Green/Yellow/Red) are a coarse summary of belief that requires accumulated evidence (not a single noise) to escalate, preventing flicker, and can propagate to nearby agents with a deliberate communication delay.

Knowledge representation ranges from flat per entity belief dictionaries, to hierarchical typed predicate knowledge bases (the same fact format GOAP uses, clean separation: sensing writes facts, planner reads them), to full probabilistic location maps for dedicated stealth mechanics. A shared blackboard lets a squad pool knowledge: any agent can write a sighting, any other can read it, critically, tagged with timestamp and source so stale secondhand data is weighted with appropriate lower confidence than fresh personal perception.

Influence maps are a spatial grid where each cell accumulates a scalar (threat, ally presence, search coverage), diffused from sources with a falloff kernel, updated on a coarser interval than per frame, agents sample this grid to make spatially aware decisions cheaply (a lookup instead of scanning every agent). Environment Query System (EQS) style queries generalize this to arbitrary tactical questions: generate candidate positions, filter by hard constraints (reachability, occupancy), score by weighted criteria (line of sight to threat, exposure, distance), select the best (or sample near the top for variety). Cover selection is the classic instance: cover nodes carry metadata (blocked directions, capacity) so multiple agents don't pile into the same spot.

Squad coordination works best decentralized: no commander issuing orders, but agents claiming roles (suppressor, flanker) from a shared registry, each independently the best candidate by distance/health/weapon, resilient because there's no single point of failure, and a role reopens automatically if its holder dies. Spatial separation via influence maps produces implicit flanking without any explicit coordination code, because each agent penalizes cells already claimed by allies. When sequencing genuinely matters (synchronized breaches), add only a thin squad director, a phase state machine (Patrol becomes Alert becomes Suppress becomes Assault becomes Search) that sets squad level intent on the blackboard without micromanaging individual positions; agents retain full autonomy over their own execution. This is the "command intent" model, and it's the difference between resilient coordination and a fragile central brain.

Prove it: Design a sensing plus memory system that makes a guard search your last known position after losing sight of you, use an influence map or environment query to pick cover, and explain how a squad coordinates flanking without a single central "brain."

Level 10 Designing AI for Fun.

Capability: Diagnose why "correct" AI feels unfun and apply the tuning levers; select and justify a full architecture across decisions, movement, and perception for a given game.

Concepts in this level's cluster: telegraphing/tells, reaction time handicap, accuracy cap, burst/cooldown patterns, artificial stupidity (deliberate mistakes), Dynamic Difficulty Adjustment (DDA), rubber banding, perceived vs. actual intelligence, AI Director, architecture selection, AI level of detail (LOD AI), time slicing, simulation bubble, token system, debug tooling.

Teaching: This capstone reframes every prior level: the goal was never the most capable agent, but the most fun one. A perfectly optimal AI removes prediction and agency, the player feels erased, not outplayed, because they never had a chance to read what was happening. The fix isn't dumber AI; it's legible, paced AI.

Telegraphing and tells, a wind up animation, an audio cue, a laser sight, communicate an upcoming action before it lands, giving a fair reaction window while also making the agent feel like a creature with a readable signature (a discovered pattern makes the player feel clever). Reaction time handicaps insert an artificial buffer (roughly 0.2, 0.4s, matching real human response latency) between perceiving a stimulus and acting on it, an instant reacting AI is acting 10 18 no faster than any human possibly could. Accuracy caps add noise/spread to aim so shots miss or graze at low difficulty and near perfectly hit at high difficulty; burst and cooldown patterns (fire three shots, pause) create a readable rhythm and a window for the player to act. These three levers stack independently, a fast reacting, inaccurate enemy reads completely differently from a slow, precise sniper.

Artificial stupidity, deliberate, motivated mistakes, is the counterintuitive core insight: an enemy that takes the second best cover because a squadmate claimed the best, or glances at a distraction mid attack, feels like a character choice, not a bug, and prevents the AI from feeling omniscient or robotic. The key discipline is that the mistake must always have an inferable motivation; unmotivated mistakes read as bugs.

Dynamic Difficulty Adjustment (DDA) measures player performance (time to kill, damage taken, accuracy) in real time and nudges AI or world parameters smoothly toward a target "flow" experience, invisibly, via rolling averages over several minutes and capped adjustment magnitude, never a visible snap (which reads as patronizing). Rubber banding is DDA applied to racing/competitive games; the least controversial form helps the trailing player (feels like luck) rather than punishing the leader (feels like cheating). The AI Director pattern (Left 4 Dead) manages pacing and tension at the session level rather than tuning individual agents.

Perceived vs. actual intelligence is the senior level insight: players judge AI entirely by what they can observe, not what it's actually computing. A simple state machine with excellent animation and audio can feel smarter than a sophisticated planner that acts silently. Investing in expressibility, barks, tells, visible suspicion meters, is as important as investing in the underlying decision quality; a hidden "tracker" AI (Alien: Isolation) that always knows the player's location but only ever expresses itself through a simpler visible behavior layer is a legitimate, widely used pattern.

Architecture selection is the synthesis of the entire ladder: the question is never "which is most powerful" but "which gives designers the control this game's intent needs." FSMs suit small, highly authored, transparent characters; behavior trees suit hierarchical, interruptible, designer editable logic; utility AI suits many continuously competing options; GOAP/HTN suit emergent long horizon planning; production games routinely combine them (a BT with a utility selector on top and GOAP sub planners for tactical sequences). Selection must also account for the performance layer: time slicing spreads agent updates across frames instead of updating every agent every frame; AI level of detail (LOD AI) runs cheap logic (or none) for agents outside the player's simulation bubble, upgrading seamlessly as the player approaches; a token system caps how many agents may attack simultaneously, keeping combat readable. None of this is tunable without debug tooling, behavior visualization, perception overlays, frame stepping, and logging are not optional polish; they are how you close the gap between the AI you built and the AI players actually experience. The player's experience is the specification; every technical choice from Level 1 onward is only justified if it serves that experience.

Prove it: Take an enemy that is "too good" and tune it to be fun, enumerate the levers (telegraphing, reaction delays, accuracy caps, DDA, deliberate mistakes), then choose and justify a full AI architecture for a given game pitch across decisions, movement, and perception.

Glossary.

Accuracy handicap / accuracy cap, Deliberate reduction in AI aim precision (spread/noise) as a tunable difficulty lever.

Action (BT), A leaf node performing real work; returns Running while in progress, then Success/Failure.

Action (GOAP), A discrete step defined by preconditions and effects; the planner chains actions to satisfy a goal.

Admissibility, A heuristic never overestimates true remaining cost; required for A optimality.

Agent, Any entity that perceives its environment and acts on it: NPCs, flock members, spawners, turrets.

Agent radius, Clearance reserved around an agent during navmesh baking so its body doesn't clip walls.

Aggregation (utility), Combining consideration scores into one action score: weighted sum or multiplicative.

AI Director, Session level meta AI (Left 4 Dead) managing pacing and tension rather than individual agents.

AI LOD (level of detail), Reducing decision making fidelity for agents far from the player to save CPU.

Alert state, Coarse categorical summary (Unaware/Suspicious/Alert) of an agent's perception situation.

Alignment (boids), Steering toward neighbors' average heading.

Artificial stupidity, Deliberate, motivated limitations/mistakes that make AI feel human and keep it fun to fight.

A, Best first graph search combining cost so far (g) with a heuristic estimate (h) via f = g + h.

Authored behavior, Hand programmed rules; the dominant paradigm in shipped game AI, contrasted with learned (ML) behavior.

Behavior tree (BT), A hierarchical tree of composite/decorator/leaf nodes, ticked from the root each frame, returning Success/Failure/Running.

Believability, The quality of AI that supports players' acceptance of an NPC's apparent intent; the primary success metric.

Blackboard, A shared key value store nodes/agents read and write to communicate without direct coupling.

Boids, Reynolds's flocking model: separation, alignment, cohesion.

Composite node (BT), Sequence (AND) or Selector (OR); combines children's results by a rule.

Confidence (memory), Scalar certainty in a perceived target record; decays over time without fresh perception.

Consideration (utility), A named, single purpose input mapping a normalized world value through a response curve to a utility score.

Consistency (heuristic), Stronger than admissibility; guarantees a node is never reopened after closing.

Cover selection, Querying candidate cover positions and scoring by safety, exposure, and proximity.

DDA (Dynamic Difficulty Adjustment), Real time tuning of AI/world parameters based on measured player performance.

Decorator (BT), Single child wrapper modifying behavior/result (Inverter, Repeater, Cooldown, Succeeder).

Dijkstra's algorithm, Graph search expanding lowest cumulative cost nodes first; optimal for non negative weights.

EQS (Environment Query System), Generate/filter/score/select spatial candidates for tactical positioning.

Entry/exit action (FSM), Code run once on entering/leaving a state.

FSM (Finite State Machine), Agent in exactly one of a finite set of states; transitions fire on conditions.

Funnel algorithm (SSFA), Path smoothing over a navmesh polygon corridor via a narrowing left/right boundary.

GOAP, Goal Oriented Action Planning; A search over world states via action preconditions/effects.

Heuristic, Estimate of remaining cost to goal used to guide A.

HSM (Hierarchical State Machine), FSM with nested superstates sharing transitions across children.

HTN (Hierarchical Task Network), Top down planning via compound task decomposition into subtasks via methods.

IAUS (Infinite Axis Utility System), Dave Mark's formalized utility framework: multiplicative aggregation with compensation.

Influence map, Spatial grid accumulating a scalar (threat, ally presence) for cheap tactical queries.

Inertia bonus (utility), Small score bonus for the currently running action to prevent flip flop jitter.

Kinematic vs. dynamic movement, Direct velocity setting vs. force/acceleration based movement with inertia.

Last known position (LKP), Where an agent last confirmed a target before losing sight; anchors search behavior.

Line of sight (LOS) raycast, Physics query determining whether geometry blocks visibility between two points.

Manhattan/Chebyshev/Octile/Euclidean, Grid appropriate admissible heuristic distance functions.

Navigation mesh (navmesh), Convex polygons tiling walkable surface; the modern pathfinding representation.

Navmesh baking, Offline pipeline (voxelize becomes filter becomes erode becomes segment becomes polygonize) producing a navmesh.

Off mesh link, Authored connection (jump, ladder, teleport) bridging non adjacent navmesh points.

ORCA / RVO, Reciprocal collision avoidance algorithms where agents share responsibility for avoidance, eliminating oscillation.

Perceived vs. actual intelligence, The gap between how smart AI appears and what it's really computing; presentation drives perception.

Perception filter, Deliberate restriction on agent knowledge (FoV cone, sound range, memory).

Precondition/Effect (GOAP), What an action requires to run / what it changes when it completes.

Priority (steering), Running behaviors in ranked order, stopping once the force budget is spent.

Regressive (backward) planning, GOAP search starting from the goal and chaining backward to the current state.

Replanning, Re invoking the GOAP planner when execution fails or world state changes invalidate the plan.

Response curve, Function (linear/power/logistic/step) mapping a normalized input to a utility score.

Rubber banding, DDA applied to racing games; trailing player boosted, leader subtly slowed.

Sense think act loop, The canonical perceive/decide/act cycle every agent runs inside the game's update tick.

Sensory memory, Per agent record of perceived entities, positions, timestamps, and confidence.

Sequence (BT), Composite node: AND logic, fails at first child failure.

Selector/Fallback (BT), Composite node: OR logic, succeeds at first child success.

Squad director, Thin phase state machine setting squad level intent without micromanaging individual agents.

State/Transition (FSM), A named mode / the directed, condition guarded edge between modes.

Steering behavior, Per tick force/velocity adjustment (seek, flee, arrive, pursue, evade, wander, avoidance).

Telegraphing / tell, A signal (animation, audio, visual) forecasting an AI action before it executes.

Time slicing, Distributing AI updates across frames so not every agent updates every frame.

Transition explosion problem, O(N²) growth in FSM transitions as states increase.

Utility AI, Scoring each candidate action via considerations/curves and selecting the highest scorer.

Vision cone, Angle and range volume defining what an agent can potentially see, gated by a LOS raycast.

Weighted A, A with heuristic inflated by a constant W 1 for faster, bounded suboptimal search.

World state (GOAP), Flat set of key value facts the planner reasons over.


Part 5. Illusion Of Intelligence.

L01, The Illusion of Intelligence: What Game AI Really Is.
The trick has never been to make something smart: it's been to make something look smart for long enough that you forget to check.

Tier: Beginner Lesson handle: Explain to a friend why a patrolling Goomba and a chess engine are both 'game AI', and diagram the sense think act loop for one enemy in a game you know, marking where it runs inside the game's update tick.

Intuition.

Imagine you are watching a stage magician pull a rabbit out of a hat. You know, intellectually, that there is no magic. But for a moment, maybe just a moment, you forget. The trick works not because it fools your brain forever, but because it fools it just long enough. The magician is in the business of manufacturing belief, not truth.

Game AI is the same business.

A Goomba in Super Mario Bros. does exactly two things: it walks forward, and when it hits a wall or an edge, it turns around. That is the entire program. There is no "mind" inside the Goomba. There is no awareness of Mario, no fear, no purpose. And yet, when you see it shuffling toward you across World 1 1, your brain instantly categorizes it as a creature with intent. You step over it, or you stomp it, and in doing so you have been completely taken in. The illusion worked.

The stage magician's trick and the Goomba share the same secret: the audience does the heavy lifting. Human brains are ferociously good at pattern matching and at projecting intention onto moving things. A game AI's job is simply to give that projection something to land on.

This is the foundational insight of the entire field: believability, not intelligence, is the goal. A chess engine is solving a different problem, it is trying to find genuinely good moves in a combinatorially enormous search space, but it is still in the same family. Both the Goomba script and the chess engine are programs that process some input about the state of the world and produce output that affects that world. One of them looks like a creature. The other looks like a grandmaster. Neither one is actually thinking.

Hold that idea, believability as the real goal, and you have the lens that explains almost every design decision you will encounter in this guide.

What's Actually Happening.

Game AI vs. Machine Learning: The Big Confusion.

People who hear "game AI" in 2024 often assume it involves neural networks, training data, and GPUs. Sometimes it does. More often, it absolutely does not, and mixing up these two things will cause you endless confusion as you learn this subject.

Machine learning (ML) is a family of techniques where a system learns its behavior from data. You show it thousands of examples of cat photos, it adjusts internal numbers (weights), and eventually it can recognize cats it has never seen. The behavior is not authored by a programmer; it emerges from the training process. Modern large language models, image generators, and game playing systems like AlphaGo all fall into this category.

Game AI, at least as the term is used in game development, refers to the systems that control NPC behavior, pathfinding, decision making, and world simulation inside a shipped game. The vast majority of this work is authored behavior: a programmer (or designer) explicitly writes rules that govern what a character does. No training. No data. Just "if the player is within 10 meters and is in line of sight, start shooting."

Why the distinction? Because the goals are different.
ML systems optimize for a metric, minimize loss, maximize score. They can be evaluated objectively.
Game AI systems optimize for player experience. A game enemy that plays perfectly is often not fun. An enemy that feels alive and threatening, but gives the player a fair chance, is what you are actually after.

That said, the boundary is blurring. Modern games use ML for procedural animation, dialogue generation, and playtesting. But the moment to moment logic that makes enemies patrol, react, and coordinate? Still almost always hand authored rule systems. Both approaches co exist, and understanding the authored side first is the right foundation.

The Agent.

The word agent comes from philosophy and AI research, but in practice it just means: something that perceives its environment and acts on it. An agent is the unit of autonomous behavior in your game.

An agent does not have to be humanoid. It does not have to be an enemy. A flock of birds is a collection of agents. The traffic system in a city builder is a network of agents. The fire spreading algorithm in a survival game is a kind of agent. What defines an agent is the loop it runs: take in information, produce output.

In games, we often call these agents NPCs, Non Player Characters, when they have a character level identity: the guard, the shopkeeper, the boss. But the agent concept is broader. Think "anything in the game that runs its own decision logic."

The Sense Think Act Loop.

Every agent, no matter how simple or complex, runs some version of the same loop:

This loop is called the sense think act loop, or sometimes the perception decision action loop. Different textbooks use different labels, but the structure is identical.

Let's make it concrete with the Goomba.

Sense: The Goomba checks: "Am I touching a wall? Am I about to walk off a ledge?" In the original NES Mario, this was implemented by checking tile collision, the game's physics system reported whether the character's hitbox overlapped a solid tile.

Think: "If I am about to collide with something, reverse my direction. Otherwise, keep going."

Act: Move one step forward (or update the velocity flag so the physics system will move it forward on the next tick).

That is the entire Goomba AI. Two conditional checks. No memory, no awareness of Mario, no goal hierarchy. And yet it produces behavior that reads as intentional and threatening.

Now consider a chess engine like Stockfish.

Sense: The board position is the world state. The engine reads which pieces are where, whose turn it is, what moves are legal.

Think: Run a search tree (minimax with alpha beta pruning and various heuristics) to evaluate which move leads to the best outcome.

Act: Output the chosen move.

Both systems run the sense think act loop. One runs it in microseconds and produces a single direction flag. The other runs it for hundreds of milliseconds and produces a chess move. The loop is the same. The complexity of the "think" step is radically different.

This is important: the shape of game AI is nearly universal. What varies enormously is the content of each step, how much the agent perceives, how sophisticated the decision logic is, and what range of actions it can take.

The Game Loop and the Update Tick.

Now let's connect this to how games actually work. If you have never thought about the game loop before, here is the short version.

A game is, at its core, a program running inside an infinite loop:

The update tick is one iteration of this loop. On each tick, everything in the game advances by a small slice of time, typically targeting 30, 60, or sometimes higher frames per second. Physics moves. Animations advance. And AI runs.

Your NPC's sense think act loop is called during the update phase of each game tick. For a simple enemy, this might mean the full loop runs every single frame, sixty times per second. For a more expensive AI (a complex planner, a pathfinding calculation), the logic might run only every N frames, or be spread across multiple frames, or be computed on a background thread.

Here is where the timing lives in a more detailed diagram:

The AI step happens after physics (so it has fresh collision data) and before rendering (so its decisions are reflected in the frame the player sees). It reads state from the game world and writes new state back, movement targets, animation flags, attack commands. The renderer then draws whatever state the world is in.

One subtlety: when the AI step "acts," it usually does not directly teleport the character. It sets an intent, "I want to move left at speed X", and the physics or movement system fulfills that intent later in the frame (or the next one). This separation between intent and execution is a recurring pattern in game architecture.

Perception: What the Agent Actually Sees.

"Sensing" sounds simple until you ask: how much does the agent actually get to know?

In real life, a guard can see what their eyes see and hear what their ears hear, roughly a cone in front of them, muffled by walls, degraded by distance. Giving your game agent godlike knowledge of the entire game state would be cheap to program but would produce behavior that feels unnatural and unfair: a guard who always knows exactly where you are is not scary, it is just frustrating.

So game AI systems typically implement perception filters, deliberate restrictions on what the agent "knows":
Field of view cone: The agent can only "see" entities within a certain angle and distance in front of it.
Line of sight check: Even within the cone, the agent cannot see through walls (this is typically a raycast, shoot a ray from the agent's eyes to the target; if it hits a wall first, no sight).
Sound range: The agent can "hear" loud events (gunshots, footsteps on gravel) within a radius, but walls may muffle or block sound.
Memory: If the agent saw the player two seconds ago and then lost sight, does it "forget" immediately? Most systems give the agent a short memory, it knows approximately where the player was, and may go investigate.

The richer the perception system, the more believable the agent's behavior, but also the more expensive it is to compute. This is the fundamental tradeoff you will encounter over and over: fidelity vs. performance.

The Think Step: Authored vs. Learned Behavior.

The think step is where decisions get made. In authored behavior, which is most game AI, a programmer has hand written the rules. The simplest form is a chain of if then else statements:

This is not sophisticated, but it produces recognizable behavior. The next rung of this guide (L02) will introduce finite state machines, which are a cleaner way to organize this kind of rule based logic. Later rungs will cover behavior trees, goal oriented planning, utility systems, and more.

Learned behavior, using machine learning to train an agent, produces agents that can adapt to the player in ways that hand authored agents cannot. But learned agents are harder to control artistically, may exhibit unexpected strategies, and are much more expensive to produce. Most studios reserve ML techniques for specific tasks (animation, physics, playtesting) rather than running ML agents in the shipped game.

Believability vs. Optimality.

This is perhaps the most important concept in game AI, and it runs contrary to what most people expect.

You might assume that the goal is to make the best possible agent, the one that would win every encounter. This is the wrong goal for almost every game.

Consider a horror game. The monster should feel relentless and terrifying, but it should almost never be actually impossible to escape. A monster that always catches the player is not scary, it is just a wall. The tension comes from the near miss. So the monster's AI is deliberately tuned to be slightly slower than the player in most situations, to lose the player if they hide long enough, and to make small navigational mistakes that give the player windows to exploit. This is worse by any objective metric, and it makes a better game.

Or consider a sports game. An AI opponent that always makes the optimal pass is no fun to play against. You tune the AI to match a difficulty level, to miss shots at the rate a human at that skill level would miss them. This requires adding mistakes to the AI, not removing them.

This design philosophy has a name: artificial stupidity, the deliberate introduction of limitations to make an agent more fun to interact with. You are not optimizing for an agent that wins; you are optimizing for an agent that produces a satisfying player experience.

The willing suspension of disbelief is your success metric. Players will forgive a lot of technical limitation if the behavior feels right. They will tolerate a guard who cannot pathfind around a pillar as long as the guard's reaction to seeing them felt real and threatening. What breaks immersion is behavior that the player cannot build a mental model for, an enemy that teleports, or one that inexplicably ignores you, or one that seems to be cheating by knowing where you are through walls.

Your job as a game AI programmer is to write systems that stay inside the player's mental model of "how this creature would behave", not to write systems that are technically optimal.

The Workflow (copy this).

When you approach any game AI problem for the first time, run this procedure before writing a single line of code:
Name the agent. What is the entity whose behavior you are designing? Be specific: "the patrol guard on level 2," not "enemies."
Define the world it lives in. What information is available to this agent? What does the game engine give you for free (player position, physics queries, pathfinding graph), and what would you need to build?
List its perceptions. What does it sense? Sight range, hearing range, other agents, game events? Deliberately constrain this list, don't give it more than it needs.
List its possible actions. What can it do? Move to a point, play an animation, deal damage, call for help, open a door? Keep this list concrete and small.
Sketch the decision logic. Given what it senses, what does it do? Write this in plain English first: "If it hears a noise and has no visual, it moves to investigate. If it sees the player, it attacks. If it takes damage, it calls for backup." This is your behavior spec.
Draw the sense think act loop. Put your perception inputs at the top, your decisions in the middle, your action outputs at the bottom. Draw arrows. Identify where each step runs in the game tick.
Identify the believability goal. What should the player feel about this agent? Threatened? Challenged? Amused? Curious? Let this guide your tuning decisions.
Start small. Implement the simplest version that produces recognizable behavior. Iterate from there.

This workflow is applicable whether you are building a simple patrol enemy or a complex squad system. The scale changes; the structure does not.

Produce the Artifact.

The lesson handle asks you to do two things. Here is how to work through both.

Part 1: The Goomba and the Chess Engine.

You are going to explain to an imaginary friend why both are "game AI." Try writing this out in your own words before reading the model below.

Your friend might object: "But a chess engine is actually smart, it calculates the best move. A Goomba just bounces around." Here is how to respond.

"Both of them run the same basic loop. They take in some information about the game state, the chess engine takes in a board position, the Goomba takes in a collision flag, and they produce output that affects the game. The chess engine's 'think' step is much more sophisticated, involving a deep search tree. The Goomba's 'think' step is barely more than an if statement. But they are both agents running sense think act. The reason we call them both 'game AI' is that they are both programs designed to produce behavior in a game world. Game AI is a spectrum from 'bounce off wall' to 'calculate 20 moves ahead', and the goal in both cases is to produce something the player has an interesting experience with, not to actually be intelligent."

If your friend pushes back: "But can't the chess engine actually think?" you can add: "Stockfish does not know it is playing chess. It has no experience of calculation. It is a very fast function that maps board states to moves. It is intelligent looking the same way the Goomba is, both are producing behavior that pattern matches to something in our experience of intelligent action. That is the illusion."

Part 2: Diagram the Loop for an Enemy You Know.

Pick any enemy from any game you have played. Here are some options to spark the memory:
Minecraft Creeper, approaches silently, detonates when close
Dark Souls enemy, patrols, reacts to sight/sound, tracks player, has attack combos
Halo Grunt, patrols in group, panics when leader dies, throws grenades
Pac Man Ghost, each ghost has a distinct targeting algorithm in chase mode
Metal Gear Solid guard, has vision cone, hears noise, alerts others, searches last known position

Let's work through a Dark Souls hollow warrior as an example.

Now draw yours. You do not need to be precise about the implementation, just identify:
What information goes into the Sense step
What conditions drive the decision in the Think step
What outputs come out of the Act step
Where in the frame (before physics? after?) you think this runs

If you are not sure where in the frame it runs, make your best guess and annotate it as a guess. The goal is to start seeing AI behavior as a loop with clear inputs and outputs, not as magic.

Pitfalls.
Assuming game AI means machine learning.
Game AI and ML are overlapping fields but are not the same thing. The vast majority of game AI you will write or encounter is hand authored rule systems, state machines, behavior trees, planners. Assuming otherwise will make the learning curve feel steeper than it is.
Fix: When you see "game AI," translate it as "authored NPC behavior systems" until you have a concrete reason to think otherwise.
Optimizing for the agent winning instead of the player having fun.
Building the most accurate, optimal agent is the wrong goal. An enemy that always makes the perfect decision is usually not a fun opponent.
Fix: Define your believability and fun goals first. Use "what should the player feel?" as your primary design question, not "what would the agent do if it were real?"
Giving the agent too much information.
It is tempting to let your AI agent read the full game state, it is available, it is easy. But an agent that knows everything behaves like it knows everything, which breaks immersion and fairness.
Fix: Explicitly define what the agent is allowed to perceive. Start with the minimum, a sight range and a collision check, and add more only if behavior feels incomplete.
Confusing the sense think act loop with the game loop.
The game loop runs every frame. The AI's sense think act logic runs inside the game loop during the update phase. They are related but not the same.
Fix: Draw both loops explicitly: the outer game loop, and the inner AI loop nested inside it. Mark where the AI step lives.
Treating "believable" as the same as "realistic."
Believability in games is not realism. A real guard would call the police, run away, and be incapacitated by a single well placed hit. A game guard does none of those things because they would not be fun. Believability means consistent with the player's mental model of this game's world, not consistent with the real world.
Fix: Ask "does this behavior make sense within this game's fiction?" rather than "would a real person do this?"
Letting the AI run expensive computation every frame.
Complex pathfinding or search operations cannot usually run 60 times per second without tanking performance. Running them every frame "just because the loop runs every frame" is a common beginner mistake.
Fix: Identify which parts of your agent logic need to be per frame (like checking if you are about to hit a wall) and which can run less often (like recalculating a path to the player). You will learn the tools for this, coroutines, update frequency throttling, async queries, in later rungs.

Terms Used.
Agent, Any entity in a game that perceives its environment and produces output that changes that environment. The fundamental unit of autonomous game behavior.
NPC (Non Player Character), An in game character controlled by the game's AI rather than by a human player. Agents with a character level identity.
Game AI, The field of programming techniques used to produce autonomous, interactive behavior for entities in games. Distinct from (though overlapping with) machine learning.
Machine Learning (ML), A family of techniques where a system learns behavior from data rather than having rules explicitly programmed. Neural networks are one class of ML technique.
Authored behavior, AI behavior that is explicitly programmed by a human, using rules, conditions, and hand tuned parameters. The dominant paradigm in shipped game AI.
Learned behavior, AI behavior that emerges from a training process (typically ML). More adaptive, less controllable, higher production cost.
Sense Think Act loop, The canonical structure of an agent: perceive the world (sense), decide what to do (think), change the world (act). Also called the perception decision action loop.
Perception, The sense step: what information the agent gathers about its environment. Usually deliberately limited to produce natural, fair behavior.
Decision logic, The think step: the rules, conditions, or algorithms that determine what action the agent takes given its current perceptions.
Game loop, The infinite loop at the core of a game: handle input, update world state, render. Runs once per frame.
Update tick, One iteration of the game loop. The AI's sense think act logic runs during the update phase of each tick.
Delta time (dt), The elapsed time since the last frame. Used to make movement and simulation frame rate independent: instead of moving 5 pixels per frame, you move 300 pixels per second no dt.
Field of view (FoV), The angular cone within which an agent can "see." A common perception constraint.
Line of sight (LoS), A check that determines whether one point can "see" another without obstruction. Typically implemented as a raycast.
Raycast, A query in the physics engine: "Starting from point A in direction D, what is the first object hit?" Used for LoS checks, range detection, and many other AI queries.
Believability, The quality of AI behavior that keeps it within the player's mental model of how that entity would behave. The primary success metric for game AI.
Optimality, Producing the technically best possible output (e.g., the move that maximizes winning probability). Usually not the primary goal in game AI.
Artificial stupidity, The deliberate design of AI limitations to produce fairer, more enjoyable player experiences. A real and respected design tool.
Willing suspension of disbelief, The player's readiness to accept the fiction of the game world. Game AI succeeds when it supports this acceptance and fails when it breaks it.
Aggro, Informal game design term for "aggression" or "aggro range", the condition or distance at which an enemy notices the player and begins actively engaging.
Perception filter, Any deliberate restriction on what an agent is allowed to know about the game state. Examples: FoV cone, LoS check, sound radius.

Going Deeper.

Before moving to L02, do the following:
Find one game you have played and describe its enemies' behavior using the sense think act framework. Write it out in plain text. Do not code anything. Just: what do they sense, what do they decide, what do they do?
Play a game specifically watching the AI. Pick any game with visible enemies, even something casual, and watch the AI rather than playing to win. Try to catch the moment when the illusion breaks. What exposed it? A guard that walked through a wall? An enemy that attacked you without seeming to notice you? These breaks are learning opportunities.
Read the Wikipedia article on emergent gameplay, and skim the entry on finite state machines (just the introduction). Do not study either deeply; just prime your brain for the vocabulary.
Ask yourself: "If I were making the Goomba smarter, adding one feature, what would I add first?" (There is no wrong answer. But having an opinion will make L02 immediately useful.)

The Goomba bounces back and forth forever, and it is enough. But you have probably already noticed that even a small upgrade, "also chase the player when you can see them", would require the enemy to be in different states: patrolling, or chasing. Switch to chasing when you see the player, switch back to patrolling when you lose them.

That switch, between named, discrete modes of behavior, is exactly what a Finite State Machine is. In L02, you will build one from scratch: first on paper, then in code. You will see how to encode every behavior you described above as a node in a graph, with edges that represent the conditions that trigger transitions. The Goomba will become a guard. The guard will have a patrol state, an alert state, and an attack state. And once you can see AI as a graph of states, you will be able to read and write the behavior logic of half the enemies ever put in a video game.


Part 6. Finite State Machines.

L02, Finite State Machines: Patrol, Chase, Attack.
The simplest idea that actually works: Give your enemy a handful of named moods, draw arrows between them, and you already have the backbone of most shipped game AI.

Tier: Beginner Lesson handle: Draw and write pseudocode for a four state enemy FSM with explicit transition conditions, then identify exactly where it starts to break (the combinatorial transition explosion) when you add two more behaviors.

Intuition.

Picture a vending machine. It sits in one of a small number of modes: Idle (waiting for money), Has Money (waiting for a button press), Dispensing (motor running, product dropping), Out Of Stock (flashing a sad light). At any moment it is in exactly one of those modes, it cannot be both Idle and Dispensing. When you drop a coin the machine moves from Idle to Has Money. When you press a button it moves from Has Money to Dispensing. Each move is triggered by a specific event, and the machine does something different in each mode.

That is a Finite State Machine. "Finite" just means the number of states is bounded and known ahead of time, not infinite, not dynamic, not fuzzy. The machine is always in exactly one state. Events or conditions cause it to jump to another state. Each state has its own behavior.

Now replace the vending machine with a dungeon guard. Patrol (walking a route), Alert (heard a sound, turning to look), Chase (spotted the player, running), Attack (close enough to swing). Coin dropped = player made noise. Button pressed = guard spotted the player. Same math, much more interesting result.

This is why FSMs conquered game AI in the 1990s and never really left. They are small enough to fit on an index card, debuggable by anyone who can read a flowchart, and fast enough that you can run hundreds of them per frame. They are not smart, the enemy is still just a vending machine, but as L01 taught you, the player's imagination does the rest.

What's Actually Happening.

States, Transitions, and the Current State Variable.

At runtime an FSM is almost embarrassingly simple. The entire machine lives in one variable: the current state. In code that is usually an integer, an enum, or a string. Everything else, the patrol route, the attack animation, the fleeing logic, is just a big switch statement or a table lookup keyed on that variable.

Every game frame you call an update function. That function does two things in order:
Check transition conditions, look at the world (player distance, health, line of sight) and decide whether the current state should change.
Execute the current state's behavior, move, animate, shoot, whatever that state does.

A transition is an edge in the graph: "from state A, if condition X is true, go to state B." Transitions are one directional (unless you draw two arrows). The conditions are predicates, boolean expressions evaluated against the game world right now.

That is the entire mechanism. There is no magic. An FSM is just structured decision making with memory.

The Classic Four State Guard.

Let us build the canonical example that appears in nearly every game AI textbook and most shipped games from 1994 onward.

States:
PATROL, the enemy walks a predefined route (a series of waypoints). He is not paying special attention to the player.
CHASE, the enemy has spotted the player and is sprinting toward them.
ATTACK, the enemy is close enough to deal damage and is swinging, shooting, or casting.
FLEE, the enemy's health is critically low; he runs toward a safe zone or a healer.

Transition conditions:

Notice that each transition arrow has exactly one owner: the state it departs from. The CHASE state checks whether to move to ATTACK, move to PATROL, or move to FLEE. It does not check things that are irrelevant to its situation (it does not, for example, check waypoint arrival, that is PATROL's job).

The guard is always in exactly one of these four states; every arrow is owned by the state it leaves.

Entry and Exit Actions.

Raw behavior per frame is not the whole story. Many state changes need setup or teardown:
Entry action: code that runs once when you enter a state. Useful for playing an animation, setting a speed, choosing a target, or resetting a timer.
Exit action: code that runs once when you leave a state. Useful for canceling an animation, notifying other systems, or logging a debug event.

Entry and exit actions are optional but they clean up a huge category of bugs. Without them you end up with leftover animation states, speeds that were not reset, and timers that carry over from the wrong context. Get into the habit of using them from day one.

The Current State Variable Is All The Memory You Get.

This is the key limitation of a pure FSM and you need to feel it in your bones before you can understand why anything more complex was invented.

The FSM has no memory of history beyond what state it is currently in. If the player breaks line of sight during a CHASE, the guard does not remember which patrol waypoint he was on before he started chasing. If you want that memory you have to explicitly add a variable to store it, at which point you are extending the FSM with external state, which is fine and common, but you should do it consciously.

The practical consequence: if you want an enemy to behave differently during his "second" encounter with the player than his first, a pure FSM cannot do that without you adding a hasSeenPlayerBefore flag yourself. FSMs do not infer history; they only know "where am I right now."

Per Frame Update Pattern.

The standard pattern you will see in almost every codebase:

Two things to notice. First, transitions are checked before behavior executes. This prevents a frame of wrong behavior when a condition triggers. Second, the order of transition checks within a state matters, if FLEE and ATTACK both trigger in the same frame, whichever you check first wins. Make that ordering a deliberate design decision, not an accident.

Hierarchical State Machines (HSM).

After a few projects you will hit a wall. You have a BOSS enemy with twelve states. Several of them share identical logic: "if health drops below 20%, flee." You end up copy pasting the same transition check into eight different states. When a designer changes the flee threshold you have to find all eight copies.

Hierarchical State Machines solve this by letting states contain other states. A "superstate" (sometimes called a composite state) is a parent that owns a cluster of child states. Transitions defined on the superstate are inherited by all children, so "if health 20%, flee" on the parent automatically applies whether the enemy is in PATROL, CHASE, or ATTACK, without repeating yourself.

Think of it like a class hierarchy in code. The child state inherits the parent's transitions and can override them if it needs to.

Now every state under Alive automatically "knows" to check for death and to flee when hurt. You wrote the condition once. This is the HSM's core value proposition: group shared behavior into superstate transitions.

HSMs are directly supported in Unreal Engine's Behavior Trees (which are a different but related formalism), and many FSM implementations let you nest states. In Unity you often approximate HSMs with the Animator State Machine's sub state machines or by building nested FSM classes in code.

The Transition Explosion Problem.

Now for the bad news, which is also the bridge to more powerful techniques.

Add a STUNNED state (enemy can't act after being hit). Add an ALERTED state (heard a noise, but not yet seen the player). You now have six states: PATROL, ALERTED, CHASE, ATTACK, STUNNED, FLEE.

In an unstructured FSM, every state potentially needs a transition to every other state. With four states you have at most 4 no 3 = 12 possible directed edges. With six states you have at most 6 no 5 = 30. With ten states you have 90. The number of possible transitions grows as N no (N 1), which is O(N²).

In practice not every state transitions to every other state, but the growth is still painful. Here is what goes wrong:
STUNNED needs to return to the right state, was the enemy chasing or attacking when it got stunned? A pure FSM must encode STUNNED FROM CHASE and STUNNED FROM ATTACK as separate states, or store the "resume state" in an external variable.
ALERTED needs different behavior than PATROL but they share waypoints, do you duplicate the waypoint logic?
Every new behavior is O(N) transition work, adding STUNNED means editing PATROL, ALERTED, CHASE, ATTACK, and FLEE to each add a "if stunned STUNNED" transition. Miss one and you have a bug.

This is the combinatorial transition explosion. It is not a disaster at small N, but it compounds fast. By the time you are designing a modern open world enemy with 15, 20 behaviors, hand managing a flat FSM becomes genuinely painful. This is precisely what motivated behavior trees (L06) and utility AI (L07), they are better answers to the scale problem.

HSMs help because shared transitions live in the superstate, cutting the duplication. But even HSMs hit a ceiling when the state space grows large and non hierarchical dependencies appear.

The Workflow (copy this).

Here is the procedure for designing and implementing an FSM from scratch. Follow it every time and you will catch the common mistakes before they hit the game.

1. Enumerate your states on paper first.
Write each state as a noun phrase describing the enemy's mode: "Patrolling route," "Chasing player," "Attacking player," "Fleeing to spawn." Do not write any code yet.

2. Draw the state diagram.
Put each state in a circle. Draw arrows between states where a transition can occur. Label every arrow with its condition. At this stage you are discovering the structure, not implementing it.

3. Identify entry and exit actions.
For each state, write what must happen the moment you enter it (play an animation, reset a timer, set a speed) and what must happen the moment you leave it (cancel an animation, clear a flag).

4. Identify any shared external variables.
What does the FSM need to read from the world? (player distance, health, line of sight, time in state). Make these explicit. If you need to remember "which state was active before STUNNED," add a resumeState variable now, not later when you are hunting a bug.

5. Implement transitions before behavior.
Write the update function's transition checks first, leaving the behavior stub empty (just a log message). Test that state changes happen correctly by printing state changes to the console.

6. Implement behavior per state.
Fill in the actual movement, animation, and combat logic for each state one at a time. Test each state in isolation before connecting them.

7. Add entry/exit actions.
Wire them into a central transition function so they always run on state change, without needing to remember to call them at each call site.

8. Stress test edge cases.
What happens if the player teleports behind the enemy during ATTACK? What if health drops to zero during PATROL? Walk every transition manually and look for missing edges or incorrect priority ordering.

Produce the Artifact.

Work through this yourself. The goal is to have something you can explain out loud in thirty seconds.

Step 1, Draw the state diagram.

On paper or a whiteboard, draw four circles:

Label every arrow. Use the transition table from the "What's Actually Happening" section above. Make sure every circle has at least one outgoing arrow and one incoming arrow (except possibly DEAD, which is a terminal state).

Step 2, Write pseudocode.

Write a version of the update function that you could read aloud to a designer. Aim for twenty to thirty lines. It should be clear enough that a non programmer could understand what each state does.

Here is a minimal skeleton, fill it in with your own conditions:

Step 3, Add two states and find the explosion.

Now add STUNNED (enemy is briefly incapacitated after a heavy hit) and ALERTED (heard a noise but has not confirmed visual contact; turns to face sound source, waits two seconds).

Ask yourself:
Which existing states need a new "if stunned STUNNED" transition? (Answer: all of them except FLEE, arguably. That is four edits minimum.)
How does STUNNED know which state to return to? (You need a resumeState variable or you must duplicate STUNNED into STUNNED FROM PATROL, STUNNED FROM CHASE, STUNNED FROM ATTACK.)
Where does ALERTED fit in the graph? Can the enemy enter ALERTED from PATROL only, or from CHASE too? Each answer adds more arrows.

Count the arrows on your new six state diagram. Compare to your original four state diagram. You should see the arrow count roughly double (from around 7, 8 explicit arrows to 15, 18). Now imagine doing this for a twelve state boss. That is the transition explosion problem made concrete, not abstract.

Write a short note (two or three sentences) describing where the design started to feel unwieldy. That note is the insight this lesson is building toward.

Pitfalls.

1. Forgetting to reset per state timers in entry actions.
If timeOutOfSight is not reset to zero when you enter CHASE, stale values from a previous chase session will trigger premature timeouts on the next encounter.
Fix: Reset all timers and counters that belong to a state in that state's entry action, every time, without exception.

2. Checking transitions after behavior instead of before.
If you execute ATTACK behavior for one frame before checking that the player is out of range, you get a single frame ghost attack. Harmless at 60fps, jarring at 20fps.
Fix: Always check transitions at the top of the update function, before executing any behavior for that frame.

3. Priority ambiguity in transition checks.
If FLEE and ATTACK are both valid this frame (health just dropped, but the player is also in range), which wins? An unordered check causes nondeterministic behavior.
Fix: Always check transition conditions in a deliberate, documented priority order. FLEE before ATTACK is the usual choice for survival instinct.

4. Missing transitions leaving the machine stuck.
If the enemy enters FLEE and there is no transition out (safeZone is unreachable), it will run forever. Or if ATTACK never transitions back to CHASE when the player retreats, the enemy stands frozen.
Fix: For every state, write down "what are all the ways out?" before writing code. Every state should have at least one exit path unless it is explicitly a terminal state (like DEAD).

5. Conflating transition logic with behavior logic.
Some developers put the transition checks inside the behavior functions, scattered across many methods. A month later, tracing why the enemy is stuck in PATROL requires grepping fifteen files.
Fix: Keep all transition decisions in one place, the central update function or a dedicated evaluateTransitions method. Behavior functions should not call transition directly; they should return signals that the update loop acts on.

6. Not logging state changes during development.
When the enemy does something unexpected you have no idea how it got into that state.
Fix: Add a debug log every time transition is called. Comment it out in shipping builds with a compile flag.

7. Duplicating shared transition conditions instead of extracting them.
When every state except FLEE has an identical "if health 20%, flee" check, you will eventually change the threshold in one place and miss another.
Fix: Extract shared conditions into well named functions (isLowHealth, canSeePlayer). Or use an HSM superstate so the condition is declared once.

Terms Used.
State, A named mode that an FSM can occupy. The enemy is in exactly one state at any given moment. States are represented by circles in a state diagram and by enum values in code.
Transition, A directed edge between two states in the diagram. A transition fires when its condition evaluates to true, moving the machine from its current state to the target state.
Transition condition, A boolean predicate evaluated against the current game world (e.g., ). When it becomes true, its associated transition fires.
Current state variable, The single variable that holds which state the machine is in right now. This is the FSM's entire memory.
Entry action, Code that executes exactly once when a state is entered. Used for setup: playing animations, resetting timers, setting movement speed.
Exit action, Code that executes exactly once when a state is left. Used for teardown: canceling animations, clearing flags.
Per frame update, The pattern of calling the FSM's update method every game tick. Each call checks transition conditions and executes the current state's behavior.
Finite State Machine (FSM), A computational model consisting of a finite set of states, a set of transitions with conditions, a designated initial state, and (in games) per frame behavior for each state. The machine is always in exactly one state.
Hierarchical State Machine (HSM), An extension of FSMs where states can contain other states (sub states). Transitions defined on a parent superstate are inherited by all its children, reducing transition duplication.
Superstate, A parent state in an HSM that owns a cluster of child states and defines transitions that apply to all of them.
Transition explosion problem, The O(N²) growth in the number of required transition edges as the number of states N increases. Adding one new state potentially requires editing every existing state to add a transition to or from the new one.
Terminal state, A state with no outgoing transitions (or none that ever trigger). DEAD is the classic example. A machine that reaches a terminal state stays there forever.
Resume state, An external variable used to remember which state was active before entering an interrupting state (like STUNNED), so the machine can return to the right place afterward.
State diagram, A visual representation of an FSM: circles for states, labeled arrows for transitions. The standard tool for designing and communicating an FSM before writing code.

Going Deeper.

Before moving to L03, practice these:
Implement the four state FSM in your language of choice. Do not rely on a game engine's built in tools for this exercise, write the switch statement by hand. The goal is to feel how simple the runtime actually is.
Add the STUNNED state and solve the resume state problem. Implement the resumeState variable approach. Notice how it is essentially a mini "stack" of one entry. This foreshadows pushdown automata, a natural FSM extension.
Try an FSM with a door. Build a simple door that has three states: CLOSED, OPENING, OPEN. The transitions are: player enters trigger zone becomes OPENING; tween completes becomes OPEN; player leaves zone becomes CLOSING (add a fourth state); tween completes becomes CLOSED. Non combat FSMs are just as common as combat ones and good for isolating the mechanics from the content.
Read the chapter on FSMs in "Artificial Intelligence for Games" by Ian Millington. It covers the same material at greater depth and includes discussion of finite automata theory if you want the mathematical grounding. The book's examples are in C++ but readable without prior C++ knowledge.
Look at Unity's Animator State Machine or Unreal's State Tree. These are production FSM implementations. The concepts map directly to what you built by hand: states, transitions, conditions, entry/exit events. Seeing the engine GUI next to your hand written code builds the mental bridge from theory to production.

In L01 you learned that believable AI is mostly smoke and mirrors, the player's imagination doing heavy lifting. In this lesson you built the first real mechanism: a machine with explicit states, explicit conditions, and no ambiguity about what is happening or why. Finite State Machines are the foundation because they make AI behavior legible. You can draw it on a whiteboard, hand it to a designer, and have a real conversation about what the enemy is doing and when.

But you also saw the seam. Transition explosion is real. An FSM with many behaviors becomes a plate of spaghetti arrows. The six state version of your guard is already more tangled than the four state version. Scale it to twenty behaviors and the problem compounds to the point of impracticality.

L03, Graphs, Grids, and A, shifts focus from decision making to movement. Before an enemy can chase you it needs to know how to get to you, and that requires navigating a world that has walls, slopes, and choke points. You will build the graph model that underlies every pathfinding algorithm in shipping games, and you will implement A from first principles so that by L04, when you combine movement and decision making, you understand both halves of the machine.


Part 7. Pathfinding A Star.

L03, Pathfinding I: Graphs, Grids, and A.
The map is not the territory, but the graph is both: A finds the shortest path through any searchable space by combining the cost you've already paid with a smart guess about what's left.

Tier: Novice Lesson handle: Hand trace A across a small weighted grid with obstacles, writing the open set and the g, h, and f values at each step, and explain why an admissible heuristic must never overestimate the true remaining cost.

Intuition.

Imagine you're standing in a corn maze. You want to reach the exit. You have two pieces of information at any moment: how far you've walked to get to where you currently are, and a rough guess of how far the exit might be from here (you can see a flag above the exit and estimate the straight line distance).

A bad strategy: always pick the turn that feels closest to the exit, ignoring how far you've already detoured. That's Greedy Best First Search, it charges toward the goal and gets trapped in dead ends.

Another bad strategy: methodically explore every corridor in order of how far you've walked, never using the flag as a guide at all. That's Dijkstra's algorithm, it's guaranteed to find the shortest path, but it wastes effort exploring corridors that are heading away from the exit.

A (pronounced "A star") combines both instincts. At every junction, it asks: "What's the total cost of the cheapest path I know to this spot, plus my best estimate of what it'll cost to reach the exit from here?" It keeps exploring the junction where that combined number is lowest. If your estimate of the remaining distance is honest, never an overestimate, A is guaranteed to find the shortest path, and it does so by focusing its effort on the directions that look most promising.

That honesty requirement is the heart of the algorithm. Everything else is bookkeeping.

What's Actually Happening.

Graphs: The Universal Language of Connection.

Before A makes sense, you need to understand what it's searching through.

A graph is just a collection of nodes (also called vertices) connected by edges. That's it. Nodes represent places, states, or things. Edges represent the connections between them. Each edge can optionally carry a cost, a number representing how expensive it is to travel along that edge. A graph with costs on its edges is called a weighted graph.

Graphs are an extraordinarily general abstraction. A city road network is a graph (intersections are nodes, roads are edges, travel time is cost). A chess game is a graph (board positions are nodes, legal moves are edges). A dialogue system is a graph (conversation states are nodes, player choices are edges). A 2D tile map is a graph (tiles are nodes, adjacency is edges, terrain type determines cost).

Edges can be directed (one way streets) or undirected (you can travel either direction freely). In most game pathfinding grids, edges are undirected, moving from tile A to tile B costs the same as moving from B to A, but directed graphs come up constantly in navmesh pathfinding and more complex world representations.

Grid Maps: Graphs in Disguise.

Most beginner game AI starts with a grid map: a 2D array of tiles where each tile is either passable or an obstacle. This is just a graph in disguise. Each passable tile is a node. Each pair of adjacent passable tiles shares an edge. The cost of an edge might be uniform (1 for every step) or might vary by terrain, moving through a swamp tile costs more than moving across a road.

The four directional grid (up, down, left, right) is the simplest. Eight directional grids add diagonal movement, which introduces a subtlety: a diagonal step is longer than a cardinal step (roughly 1.414 times longer if you care about geometric accuracy, though many games just use 1 for simplicity). The choice matters when your heuristic needs to be accurate.

Breadth First Search: The Baseline.

Before Dijkstra and A, it helps to understand Breadth First Search (BFS), which is the simplest possible graph search.

BFS explores the graph in layers. It starts at the source node, visits all nodes one step away, then all nodes two steps away, and so on, always expanding the shallowest unexplored frontier first. It uses a queue (first in, first out) to manage which node to visit next.

BFS guarantees that the first time it reaches the goal, it has found the path with the fewest edges, the fewest steps. But "fewest steps" is only the same as "lowest cost" when all edges have equal cost. The moment terrain costs vary, BFS can return paths that cross many cheap swamp tiles instead of fewer expensive road tiles, and miss the actually cheapest route.

Dijkstra's Algorithm: Handling Variable Costs.

Dijkstra's algorithm (pronounced "DIKE struh") solves the variable cost problem. Instead of a queue sorted by depth, it uses a priority queue sorted by g cost, the actual cumulative cost of reaching each node from the start along the best known path.

The procedure:
Set the g cost of the start node to 0. Set all others to infinity.
Put the start node in the priority queue.
Pull the node with the lowest g cost from the queue. This is the current node.
For each neighbor of the current node, calculate. If this is lower than the neighbor's known g cost, update the neighbor's g cost and record that you arrived via the current node. Push the neighbor into the priority queue.
Mark the current node as "done" (closed). Never revisit it.
Repeat from step 3 until you pull the goal node from the queue.

Dijkstra is guaranteed to find the lowest cost path in a graph with non negative edge weights. But it has a blind spot: it explores in all directions equally. If the goal is to your right, Dijkstra will spend just as much time exploring to your left. It's thorough, not directed.

A: Adding a Compass.

A keeps everything Dijkstra does and adds one ingredient: a heuristic function h(n), which estimates the cost of reaching the goal from node n.

Instead of sorting the priority queue by g cost alone, A sorts by f cost:
g(n): the actual cost of the cheapest path found so far from the start to node n
h(n): the estimated cost from n to the goal (the heuristic)
f(n): the estimated total cost of the cheapest path through n

A always expands the node with the lowest f cost next. By factoring in h(n), it biases its exploration toward nodes that appear to be on a cheap path to the goal. If h(n) is always zero, A degenerates to Dijkstra. If h(n) is perfect (always exactly equal to the true remaining cost), A expands only the nodes on the optimal path and nothing else.

The Open and Closed Sets.

A maintains two collections of nodes:

The open set (also called the frontier or open list) contains nodes that have been discovered but not yet fully processed. These are candidates for expansion. At any point, the node with the lowest f cost in the open set is the next one to process. A priority queue (min heap) is the efficient data structure for this.

The closed set (also called the visited set or closed list) contains nodes that have already been expanded, we've found their best g cost and processed all their neighbors. We don't need to revisit these unless we find a cheaper path to them (which A with a consistent heuristic guarantees won't happen).

The algorithm:
Initialize: put the start node in the open set with g = 0, h = heuristic(start, goal), f = g + h.
Loop:
a. If the open set is empty, no path exists. Return failure.
b. Pop the node with the lowest f from the open set. Call it current.
c. If current is the goal, reconstruct and return the path.
d. Move current to the closed set.
e. For each neighbor of current:
If neighbor is in the closed set, skip it.
Calculate.
If neighbor is not in the open set, add it with this g, compute h, set f = g + h, and record current as its parent.
If neighbor is already in the open set and tentative g is lower than its current g, update its g and f, and update its parent to current.
Path reconstruction: starting from the goal, follow parent pointers back to the start. Reverse to get the path start becomes goal.

Heuristics: The Soul of A.

The heuristic function h(n) is what separates A from Dijkstra. Choosing a good heuristic is the art form.

Admissibility is the correctness requirement: h(n) must never overestimate the true cost of reaching the goal from n. An admissible heuristic ensures A finds the optimal path.

Why? Think of it this way. A declares a path optimal when it pops the goal from the open set. At that moment, it has an f value for the goal, a g (the actual path cost) plus an h (which is h(goal) = 0 by convention). If any node still in the open set had a lower f, A would have expanded that node first. But if h is admissible, the f of any open node is a lower bound on the true cost of any complete path through it. So when A pops the goal, no unexplored path can be cheaper.

Overestimating h breaks this reasoning. If h(n) inflates the remaining cost, A might deprioritize a promising branch and settle for a suboptimal path.

Consistency (also called monotonicity) is a stronger property. A heuristic is consistent if, for every node n and every neighbor n', the heuristic satisfies the triangle inequality:

In plain English: the heuristic estimate from n should never exceed the actual cost of the step from n to n', plus the heuristic estimate from n'. Consistency implies admissibility, and with a consistent heuristic, A never needs to re examine a node once it's in the closed set, the first time you pop a node, you have its optimal g cost.

Common heuristics for grid maps:
Manhattan distance. Count the minimum number of horizontal plus vertical steps to reach the goal, ignoring obstacles. This is admissible and consistent for four directional grids with uniform step cost 1. On eight directional grids, it overestimates (you can cut diagonals, which are shorter than two cardinal steps), so it's inadmissible there.
Chebyshev distance. The minimum number of steps on an eight directional grid where diagonal cost equals cardinal cost. Admissible and consistent for that setting.
Octile distance: Handles eight directional grids where diagonal cost is the geometric value ( 1.414 per diagonal step). Admissible and consistent.
Euclidean distance: Straight line distance. Always admissible for any movement that can't be faster than a straight line. But it can be too low an estimate for grids with cardinal only movement, making it less informative (A must explore more nodes). For navmesh pathfinding in 3D space, Euclidean is often the right baseline.

Weighted A: Sometimes you deliberately inflate h by a constant factor W 1, accepting that the result may not be perfectly optimal in exchange for dramatically faster search. This is called weighted A or epsilon suboptimal A. The found path is guaranteed to be at most W times the optimal cost. In games where "close enough" is fine and speed matters, this is a common practical choice.

Why Obstacles Don't Break Anything.

When A encounters a neighbor that is an obstacle (an impassable tile), it simply skips that neighbor. The obstacle tile is never added to the open set and never expanded. A naturally routes around impassable terrain because any path through it is impossible. This generalizes gracefully: high cost terrain just means edges with large costs, and A naturally prefers cheaper routes around it.

The Cost of A.

The time and space complexity of A depend on the heuristic quality. With a perfect heuristic, A is O(path length), it expands only the optimal path nodes. With a zero heuristic (Dijkstra), it's O(b d) in the worst case, where b is the branching factor and d is the path depth. In practice, on a 100x100 game grid with a decent heuristic, A is fast enough to run in a fraction of a millisecond. On very large open maps or maps with complex topology, pathfinding can become a performance concern, but that's the territory of Rung 4 and beyond.

One important practical detail: priority queue operations (insert, decrease key, extract min) cost O(log n). Most game implementations use a binary heap for the open set. More exotic options (Fibonacci heaps) offer better theoretical complexity but are rarely worth the implementation complexity in game contexts.

The Workflow (copy this).

Here is the repeatable procedure for running A on any weighted grid. Memorize the shape of this loop before you try to implement it.

Setup:
Represent your grid as a 2D array. Each cell stores: passable/impassable, and optionally a movement cost multiplier.
Define your neighbors function: for cell (x, y), return all adjacent passable cells (4 directional or 8 directional, your choice).
Define your heuristic: use Manhattan distance for 4 directional grids, Octile for 8 directional.
Create a g cost table (2D array or dictionary), initialized to infinity for all cells except the start (g = 0).
Create a parent table (2D array or dictionary), initialized to null.
Create the open set: a min priority queue keyed by f = g + h. Insert the start node.
Create the closed set: a boolean 2D array or set, initialized to all false.

Main loop:
While open set is not empty:
a. Pop the cell with the lowest f. Call it current.
b. If current equals goal: break, you're done.
c. Mark current as closed.
d. For each passable neighbor nbr of current:
If nbr is closed: skip.
Compute.
If:
Update.
Update.
Push nbr into the open set with f = new g + h(nbr, goal). (If already present, this is a decrease key or re insert depending on your priority queue implementation.)
If the loop ends without breaking: no path exists. Return empty.

Path reconstruction:
Starting at goal, follow parent pointers until you reach start.
Reverse the collected sequence: that's your path from start to goal.

Quick sanity checks:
Did you remember to set before the loop?
Is your heuristic returning 0 for the goal node itself?
Are you skipping closed nodes in the neighbor loop?
Are you updating the open set when you find a better g, not just ignoring duplicates?

Produce the Artifact.

Let's hand trace A through a concrete small grid. This is your lesson handle, you should be able to reproduce this trace on paper from memory.

The grid (5 columns, 4 rows, zero indexed as (col, row)):
= passable, movement cost 1 per step
= obstacle (impassable)
G = goal at (4, 3)
Start = (0, 0) (top left)

Laid out with coordinates (col, row):

We'll use 4 directional movement (no diagonals) and Manhattan distance as the heuristic.

Precompute h for a few key cells (you'd compute these on the fly in practice):
h(0,0) = 4 + 3 = 7
h(1,0) = 3 + 3 = 6
h(2,0) = 2 + 3 = 5
h(0,1) = 4 + 2 = 6
h(2,1) = 2 + 2 = 4
h(3,1) = 1 + 2 = 3
h(4,1) = 0 + 2 = 2
h(0,2) = 4 + 1 = 5
h(1,2) = 3 + 1 = 4
h(2,2) = 2 + 1 = 3
h(4,2) = 0 + 1 = 1
h(0,3) = 4 + 0 = 4
h(1,3) = 3 + 0 = 3
h(2,3) = 2 + 0 = 2
h(3,3) = 1 + 0 = 1
h(4,3) = 0 + 0 = 0

Notation: I'll write each open set entry as.

Iteration 1:

Open set:

Pop: (0,0), f=7. Move to closed.

Neighbors of (0,0): right=(1,0), down=(0,1). (Up and left are out of bounds.)
(1,0): g = 0+1 = 1, h = 6, f = 7. Add to open. Parent = (0,0).
(0,1): g = 0+1 = 1, h = 6, f = 7. Add to open. Parent = (0,0).

Open set after,

Iteration 2:

Tie between (1,0) and (0,1), both f=7. Pick (1,0) (break ties arbitrarily).

Pop: (1,0), f=7. Move to closed.

Neighbors of (1,0): left=(0,0) closed, skip, right=(2,0), down=(1,1), skip. Up is out of bounds.
(2,0): g = 1+1 = 2, h = 5, f = 7. Add. Parent = (1,0).

Open set after,

Iteration 3:

Tie: (0,1) and (2,0) both f=7. Pick (0,1).

Pop: (0,1), f=7. Move to closed.

Neighbors of (0,1): up=(0,0) closed, skip, right=(1,1), skip, down=(0,2). Left is out of bounds.
(0,2): g = 1+1 = 2, h = 5, f = 7. Add. Parent = (0,1).

Open set after,

Iteration 4:

Tie: (2,0) and (0,2) both f=7. Pick (2,0).

Pop: (2,0), f=7. Move to closed.

Neighbors of (2,0): left=(1,0) closed, skip, right=(3,0), skip, down=(2,1). Up is out of bounds.
(2,1): g = 2+1 = 3, h = 4, f = 7. Add. Parent = (2,0).

Open set after,

Iteration 5:

Tie: (0,2) and (2,1) both f=7. Pick (0,2).

Pop: (0,2), f=7. Move to closed.

Neighbors of (0,2): up=(0,1) closed, skip, right=(1,2), down=(0,3). Left is out of bounds.
(1,2): g = 2+1 = 3, h = 4, f = 7. Add. Parent = (0,2).
(0,3): g = 2+1 = 3, h = 4, f = 7. Add. Parent = (0,2).

Open set after,

Iteration 6:

Three way tie at f=7. Pick (2,1).

Pop: (2,1), f=7. Move to closed.

Neighbors of (2,1): up=(2,0) closed, skip, left=(1,1), skip, right=(3,1), down=(2,2).
(3,1): g = 3+1 = 4, h = 3, f = 7. Add. Parent = (2,1).
(2,2): g = 3+1 = 4, h = 3, f = 7. Add. Parent = (2,1).

Open set after includes,

Iteration 7:

All four candidates have f=7. Pick (3,1).

Pop: (3,1), f=7. Move to closed.

Neighbors: up=(3,0), skip, left=(2,1) closed, skip, right=(4,1), down=(3,2), skip.
(4,1): g = 4+1 = 5, h = 2, f = 7. Add. Parent = (3,1).

Iteration 8:

Still many f=7 candidates. Pick (4,1).

Pop: (4,1), f=7. Move to closed.

Neighbors: up=(4,0), left=(3,1) closed, skip, down=(4,2).
(4,0): g = 5+1 = 6, h = 3, f = 9. Add. Parent = (4,1).
(4,2): g = 5+1 = 6, h = 1, f = 7. Add. Parent = (4,1).

Iteration 9:

Among remaining candidates, (4,2) has f=7. Pop it.

Pop: (4,2), f=7. Move to closed.

Neighbors: up=(4,1) closed, skip, left=(3,2), skip, down=(4,3)=Goal!
(4,3): g = 6+1 = 7, h = 0, f = 7. Add. Parent = (4,2).

Iteration 10:

Pop (4,3), this is the goal! Stop.

Path reconstruction: Follow parents from (4,3):
(4,3) from (4,2) from (4,1) from (3,1) from (2,1) from (2,0) from (1,0) from (0,0)

Reversed: (0,0) becomes (1,0) becomes (2,0) becomes (2,1) becomes (3,1) becomes (4,1) becomes (4,2) becomes (4,3)

Total cost: 7 steps (each step costs 1). This is optimal, you can verify by counting: the obstacles force a path of at least 7 steps. A found it exactly.

Why admissibility matters, the proof in miniature:

Notice that throughout the trace, every node's f value was 7 or higher. The true optimal path cost is 7. Because our heuristic (Manhattan distance) never overestimated the true remaining cost, every node's f = g + h was a lower bound on any complete path through it. When A popped the goal with f = 7 and g = 7, no other node in the open set could possibly be on a cheaper path, they all had f ≥ 7, and any complete path through them would cost at least that much. So A stopped at the right moment with the right answer.

If we had used an inflated heuristic, say, then some nodes would have had artificially high f values, and we might have explored them later than we should, potentially missing the optimal path and declaring a worse path optimal prematurely.

Pitfalls.

1. Forgetting to update the open set when a better path is found.
You find a neighbor already in the open set. You calculate a better g. You skip it because "it's already there." The node keeps its old, worse g. The resulting path is suboptimal.
Fix: Always check if the new g is better than the stored g. If so, update g, f, and parent, and re insert or decrease key in the priority queue.

2. Using the wrong heuristic for your movement model.
You have 8 directional movement but use Manhattan distance. Manhattan overestimates on diagonal grids because you can often shortcut with a diagonal step. A may return a suboptimal path because h was inadmissible.
Fix: Match the heuristic to the movement model. 4 directional: Manhattan. 8 directional with uniform diagonal cost: Chebyshev. 8 directional with geometric diagonal cost ( 1.414): Octile.

3. Revisiting closed nodes because of a duplicate in the priority queue.
Some implementations use a simple heap that allows multiple entries per node. You push the same node multiple times as you find better paths. Later, you pop an outdated entry for a node already in the closed set and process it again.
Fix: When popping a node, check if it's already closed. If so, discard it and continue. Or use a proper decrease key operation to avoid duplicates.

4. Reconstructing the path incorrectly.
You follow parent pointers from goal to start and return that sequence. It's backward.
Fix: Reverse the sequence, or collect it into a stack and pop it out.

5. Treating all edges as cost 1 even when terrain varies.
Your swamp tiles cost 3 and your road tiles cost 1, but your neighbor cost function always returns 1. A finds the path with the fewest steps, not the cheapest path.
Fix: Make your edge cost function terrain aware. should return the actual cost of that step.

6. Placing the heuristic computation inside the edge loop instead of caching it.
Your heuristic is called O(branching factor no open set size) times. For cheap heuristics like Manhattan distance this doesn't matter. For more expensive ones (say, a pre computed lookup table for a complex map), it adds up.
Fix: Compute h(n, goal) once when a node is first discovered and cache it in the node's record.

7. Running A every frame for many agents.
You have 100 enemies, each recalculating their full path every frame. A is fast but not free.
Fix: Cache paths and recompute only on significant events (obstacle changes, target moved far enough). Stagger recalculations across frames. Share paths when multiple agents have the same destination. These optimizations belong to Rung 5 and beyond, but knowing the problem exists is half the battle.

Terms Used.
Graph: A data structure consisting of nodes (vertices) and edges (connections between nodes). Edges may carry costs.
Node (vertex): A point in a graph representing a location, state, or thing.
Edge: A connection between two nodes. Can be directed (one way) or undirected (two way).
Weighted graph: A graph where edges carry numeric costs.
Grid map: A 2D array of tiles used as a graph; tiles are nodes, adjacency defines edges.
Breadth First Search (BFS): A graph search that explores nodes layer by layer (by number of edges from the start). Optimal for unweighted graphs.
Dijkstra's algorithm: A graph search that always expands the node with the lowest accumulated cost. Optimal for weighted graphs with non negative edge costs.
A (A star): A graph search that extends Dijkstra's by adding a heuristic estimate of remaining cost. Optimal when the heuristic is admissible.
g cost (g(n)): The actual cost of the best known path from the start node to node n.
h cost (h(n)): The heuristic estimate of the cost from node n to the goal.
f cost (f(n)): The estimated total cost of a path through n. f(n) = g(n) + h(n).
Heuristic: A function that estimates an unknown quantity. In pathfinding, it estimates the remaining path cost.
Admissibility: A heuristic is admissible if it never overestimates the true remaining cost to the goal. Required for A to guarantee optimal paths.
Consistency (monotonicity): A heuristic is consistent if h(n) ≤ edge cost(n, n') + h(n') for all neighbors n'. Implies admissibility.
Open set (frontier): The set of discovered but not yet fully processed nodes in A. Stored as a priority queue keyed by f cost.
Closed set: The set of nodes that have been fully processed by A. Not revisited (assuming a consistent heuristic).
Priority queue (min heap): A data structure that efficiently returns the element with the lowest key value. Used for the open set.
Parent pointer: A record stored per node indicating which node led to it on the best known path. Used to reconstruct the path after search completes.
Path reconstruction: The process of following parent pointers from goal to start (then reversing) to produce the final path sequence.
Manhattan distance. Admissible heuristic for 4 directional grids with unit cost per step.
Euclidean distance: Straight line distance. Admissible for any space where straight line travel is the minimum.
Chebyshev distance. Admissible for 8 directional grids with uniform cost per step (diagonal = cardinal = 1).
Octile distance: Admissible heuristic for 8 directional grids with geometric diagonal cost ( 1.414).
Weighted A: A with the heuristic multiplied by a constant W 1. Faster but returns paths within a bounded factor W of optimal.
Branching factor: The average number of neighbors each node has. Affects the exponential cost of uninformed search.

Going Deeper.

Practice before the next rung:
Implement A from scratch in any language on a small grid (20 no 20 is plenty). Don't use a library, write the priority queue, the open/closed sets, and the parent reconstruction yourself. At least once, you need to have held every piece of it in your hands.
Experiment with different heuristics on the same grid. Try h = 0 (degrades to Dijkstra) and watch how many more nodes get expanded. Try h = 2 no Manhattan (inadmissible) on a grid where you know the optimal path length, and observe whether A returns a suboptimal result.
Add terrain costs: make some tiles cost 5 instead of 1. Run A and verify it prefers to route around them rather than through them.
Read through Peter Hart, Nils Nilsson, and Bertram Raphael's original 1968 paper "A Formal Basis for the Heuristic Determination of Minimum Cost Paths", even just the abstract and introduction. Understanding that A was invented for a physical robot navigating a physical room makes the algorithm feel less abstract.
Explore Amit Patel's guide at redblobgames.com (the "Introduction to A" article). It has interactive visualizations that let you watch the open set expand in real time. There is no better complement to this lesson.

Bridging to L04, Navmeshes and World Representation:

You now know how to find the shortest path through a graph. But we've been quietly assuming that the graph is handed to you: a pre baked grid where every cell is the same size and shape. Real 3D game worlds don't work like that. A grid fine enough to represent a detailed room would contain millions of cells; the walls don't align neatly with grid boundaries; the floor is irregular, with ramps and stairs and ledges.

The next rung addresses this: how do you represent a navigable 3D space as a graph in the first place? The answer, used in virtually every serious 3D game from Unity to Unreal, is the navmesh (navigation mesh): a polygon mesh that covers only the walkable surfaces of a scene. Nodes are polygons; edges connect adjacent polygons. A runs on the navmesh graph the same way it runs on a grid, but it now handles complex geometry gracefully.

Understanding A deeply, as you now do, means that when you encounter navmeshes, you'll see them clearly: they're just a smarter graph representation. The search algorithm is the same; the art is in the representation. That's exactly where we're headed.


Part 8. Navmeshes And Spatial Representation.

L04, Pathfinding II: Navmeshes and Representing the World.
The map is not the territory, but the wrong map makes your agents walk through walls: how you represent space determines everything about path quality, performance, and authoring pain.

Tier: Novice Lesson handle: Given a level, choose among grid, waypoint graph, and navmesh representations with justification, explain what 'baking a navmesh' produces, and show why raw A output needs funnel based smoothing before an agent walks it.

Intuition.

Picture a stranger giving you directions through a city they know poorly. They might say: "Go to the corner of Fifth and Main, then go to the corner of Eighth and Broadway, then go to the corner of Twelfth and Park." These are waypoints, discrete landmarks the person memorized. You can follow them, but between any two corners you have to improvise. If you're wide shouldered and the alley between Eighth and Twelfth is too narrow, you'd better hope your directions accounted for that, they probably didn't.

Now picture a detailed hand drawn map. The streets, sidewalks, and parks are all colored in. You can see at a glance that you could cut across the plaza in the park instead of hugging the road. You can see exactly where the walls are. You can find any path you like, not just the three corners someone picked for you. That map is a navmesh.

Between those two extremes sits a grid, like graph paper laid over the city, every square marked walkable or not. More information than waypoints, less elegant than a proper map. Great for some uses, badly suited for others.

The question of which "map" to give your AI agents is the subject of this lesson. We'll go deep on all three representations, then spend the majority of our time on navmeshes, the modern industry standard, including how they're built automatically, why the paths A produces on them look terrible without a fixup step, and how the funnel algorithm turns those jagged paths into something an agent can actually walk.

What's Actually Happening.

Three Ways to Represent Navigable Space.

Before you can run A, you need a graph: nodes and edges. The question is where those nodes come from and what they represent. Your three main choices each answer that question differently.

Grids.

The simplest idea: overlay a regular grid on your level. Every cell is either walkable or not. Neighbors connect to adjacent cells, four connected (cardinal directions only) or eight connected (diagonals included). A runs on this graph exactly as L03 described.

Strengths. Grids are trivially easy to construct. Mark a cell occupied if any geometry sits inside it. They also make it dead simple to handle dynamic obstacles: flip a few cells from walkable to blocked when a crate is pushed, flip them back when it moves. Many real time strategy games (StarCraft, Age of Empires) use grids because the gameplay is tile based anyway and the overhead is predictable.

Weaknesses. Space complexity explodes with large worlds. A 1 km² outdoor level at 50 cm resolution is a 2000 no 2000 grid, four million cells. At 10 cm resolution for precision, that's 100 million cells. Memory and search time scale accordingly. More painfully, grid paths have an aliasing problem: they consist of horizontal, vertical, and 45 degree diagonal moves. Agents following these paths look robotic, doing staircase movements across open space where they could walk in a straight line. You can mitigate this with post processing (string pulling, which we'll cover), but the grid wasn't designed for it.

Grids also waste representation: in a large open field, millions of cells all say "walkable" and add no information. You're spending memory to describe emptiness.

Waypoint Graphs.

The hand placed approach: a level designer (or a script) manually identifies key positions, doorways, corners, platform edges, ladder tops and bottoms, and places navigation nodes there. Edges connect nodes that have clear line of sight to each other. A runs on this hand crafted graph.

Strengths. The graph is tiny. A hundred nodes might describe a large level adequately. Search is extremely fast. Designers have direct control over which routes AI agents favor.

Weaknesses. The coverage guarantee is weak. Nodes only exist where someone placed them. An agent navigating from node to node has no spatial information about the geometry between them; it just lerps its position. If a new obstacle appears between two connected nodes, the agent walks straight into it because the edge still says "passable." Large open areas need many closely spaced nodes to feel natural, which erodes the size advantage. And when level geometry changes, say you're procedurally generating dungeons, you'd need to regenerate the waypoint graph from scratch, which is non trivial.

Waypoint graphs were dominant through the 1990s and early 2000s (Quake, Half Life, early Halo) because they were cheap and the levels were small enough that sparse coverage was acceptable. They feel dated today.

Navigation Meshes.

A navmesh is a collection of convex polygons that exactly tile the walkable surface of a level. "Walkable surface" here means: geometry that an agent of a given size could stand on, given slope and clearance constraints. The polygons share edges, two polygons that share an edge are adjacent, and that shared edge is called a portal.

Strengths. A navmesh represents space continuously. An agent's position is a point inside a polygon, not a discrete cell. It can move to any position inside the mesh without artificial diagonal constraints. Because the polygons can be large and irregular, open areas are represented by a handful of big polygons rather than thousands of cells. The graph you hand to A has nodes (polygon centers, or the polygon IDs themselves) and edges (adjacency through portals), and this graph tends to be much smaller than an equivalent grid even for complex geometry. Most importantly, the path smoothing step (funnel algorithm) works beautifully on navmeshes: because you know the exact shape of each polygon and portal, you can compute the geometrically tightest path through them.

Weaknesses. Navmeshes are harder to build, especially automatically. They require a baking pipeline. Dynamic obstacles are more expensive to handle, you can't just flip a cell; you have to re carve polygons. For highly dynamic environments with many moving, blocking objects, hybrid approaches (or grids for certain areas) make sense.

For the vast majority of 3D games, navmeshes win. That's why Unity's built in system, Unreal Engine's Recast based system, and Godot's NavigationServer all center on navmeshes.

Baking a Navmesh.

"Baking" a navmesh is the offline (or offline ish) process of analyzing level geometry and producing the polygon mesh. The dominant algorithm for this, used by Unity, Godot, and many custom engines, is Recast, an open source library by Mikko Mononen. Understanding Recast's pipeline gives you a mental model that transfers to every engine.

Step 1: Voxelization.

Recast starts by rasterizing all static geometry into a voxel heightfield. Think of the level being filled with tiny cubes (voxels). Every voxel that solid geometry occupies is marked solid. The voxel size, your cell size and cell height parameters, determines navmesh resolution. Smaller voxels mean more accurate navmeshes but more baking time and memory. A typical cell size is 10, 30 cm.

This isn't a 3D voxel grid in the Minecraft sense; it's a 2.5D structure (a "column based" heightfield), for each (x, z) column, Recast records the top surface height of any solid spans. Caves and multi story levels require careful setup, but the core structure handles most cases.

Step 2: Walkability Filtering.

Not all solid surfaces are walkable. Recast applies three filters, controlled by your bake settings:
Max slope angle, surfaces steeper than this (typically 45°) are marked unwalkable. An agent can't stand on a cliff face.
Min walkable height, clearance above a surface must be at least this tall (your agent's height plus some margin). Low ceilings and under ledge spaces get culled.
Max step height, the maximum vertical drop or rise between adjacent walkable cells that counts as a single step rather than a fall. Stairs work because each step is within the step height; a cliff edge doesn't because the drop is far larger.

After this pass, the heightfield has only walkable spans remaining.

Step 3: Agent Radius Erosion.

Here's the most important and most misunderstood step. A real agent isn't a point; it has a physical radius (half its capsule width). If the navmesh extended all the way to a wall, the agent's center could be on the navmesh edge while its body was inside the wall, a collision. To prevent this, Recast erodes the walkable area inward by the agent radius. Any walkable cell within agent radius cells of an unwalkable cell gets marked unwalkable.

The result is a "shrunken" walkable region. When you later pathfind on this region, the agent's center is always at least agent radius away from any obstacle. You move a point, but it behaves like a capsule.

This is why you must bake a separate navmesh for each meaningfully different agent size. A tank and a soldier have very different radii. Using the soldier's tight navmesh for the tank will let the tank squeeze through corridors where it physically cannot fit. Using the tank's wider navmesh for the soldier wastes passable routes.

In Unity, the bake parameters described above map directly onto NavMeshBuildSettings, and a path query at runtime returns the already funnel smoothed corners:

Step 4: Region Segmentation.

Recast now divides the eroded walkable area into regions, contiguous blobs of walkable cells separated by gaps or obstacles. It uses a watershed or monotone partitioning algorithm to break the heightfield into regions that can each be cleanly converted to a polygon. The exact algorithm is a tuning parameter; different strategies favor either baking speed or polygon quality.

Step 5: Contour Tracing and Polygon Generation.

Each region's boundary is traced to produce a polygon outline, then simplified to remove unnecessary vertices (the "max simplification error" parameter controls how tightly the polygon must fit the original voxel boundary). Finally, each region outline is triangulated or decomposed into convex polygons (Recast uses convex polygon decomposition because A and the funnel algorithm both require convex polygons to work correctly).

The output is a collection of convex polygons covering all walkable area, with adjacency information encoded (which polygon shares which edge with which neighbor). This is the baked navmesh.

Running A on a Navmesh.

With the navmesh in hand, A works on the polygon graph: each polygon is a node, each shared edge is an edge in the graph. The cost between two polygon nodes is typically the distance between their centers (or a midpoint of the shared edge). A with a Euclidean distance heuristic finds the cheapest sequence of polygons from the one containing the start point to the one containing the goal point.

This sequence is called the polygon channel or corridor, it's the "tube" of space you have to walk through. The problem is that the path A returns is a list of polygon centers, not a walkable trajectory. Connecting polygon centers with straight line segments produces a jagged zig zag that cuts corners too early, wastes distance, and looks bizarre in motion.

This is why raw A output on a navmesh is never used directly. You always post process it with path smoothing.

The Funnel Algorithm (String Pulling).

The funnel algorithm is the standard path smoothing technique for navmeshes. The intuition: imagine you have a taut rubber band running from start to goal, threaded through the sequence of portals (shared edges) that A identified. Gravity pulls the rubber band taut. Where it presses against portal edges, it bends; where it has room to be straight, it is. The funnel algorithm computes exactly this, the shortest path through the polygon channel.

The most common implementation is called the Simple Stupid Funnel Algorithm (SSFA), described by Mikko Mononen (same author as Recast). The name is a joke, it's actually quite clever.

How the Funnel Works.

You maintain three things:
An apex, the last "pinned" turn point. At the start, this is your start position.
A left boundary and right boundary, the two rays from the apex that define the widest possible cone (funnel) through the next portal. At the start, these point toward the two endpoints of the first portal.

Then you iterate through each successive portal:
Tighten the funnel. For each new portal, you narrow the funnel by replacing whichever boundary the new portal endpoint falls on. If the new left endpoint is to the right of the current left boundary, it becomes the new left boundary (tighter). Same logic for the right boundary.
Detect a crossing. If the new portal endpoint crosses the other boundary entirely, meaning the funnel has "collapsed" on one side, you've found a turning waypoint. The current boundary endpoint on that side becomes a waypoint (the path must turn there), and you reset the apex to that point, rebuilding the funnel from there.
Handle the goal. When you reach the goal polygon, treat the goal position as a degenerate portal and apply the same crossing logic.

The result is a set of waypoints (the turns) plus straight segments between them. This is the string pulled path, geometrically the shortest path through the channel that doesn't clip any portal edge. It's exactly what you'd get if you tied a string from start to goal, looped it through the portals, and pulled it tight.

Why This Matters Visually.

Without string pulling, a navmesh path through an L shaped corridor would go: center of polygon 1, center of polygon 2, center of polygon 3, cutting a diagonal through the inside corner and zig zagging across the corridor centerline. With string pulling, the path hugs the inside corner precisely and runs straight in the open portions. Agents look like they know where they're going.

One subtlety: the funnel algorithm gives you the optimal path for a point agent. A capsule agent with radius 0 walks this path but also has its own avoidance layer (steering, which L05 covers) to keep from rubbing walls. The path from the funnel is a high level route; the steering layer handles the close up body level avoidance.

Off Mesh Links.

Navmeshes represent continuous walkable surfaces, but levels have deliberate discontinuities: ledges you jump off, ladders you climb, vents you crawl through, ziplines, teleporters. These cannot be represented as polygon adjacency because the physical traversal is non walking.

Off mesh links are hand authored (or procedurally generated) connections that bridge two points on the navmesh that aren't geometrically adjacent. Each link has:
A start point and end point (both snapped to the navmesh)
A traversal cost (how expensive is this route? A long jump might cost more than walking the long way around)
A traversal type (jump, drop, climb, teleport), used by the animation system to play the right action

During A search, off mesh links appear as edges in the polygon graph just like portal edges. A treats the cost as any other edge weight and routes through links when they're cheaper than walking the long way.

When an agent reaches the start point of a link, the navigation system hands control to a specialized traversal behavior, the agent plays a jump animation, gets physically moved to the endpoint (possibly via a scripted arc), and then resumes navmesh pathfinding from the other side.

In Unity's NavMesh system, off mesh links can be added as OffMeshLink components or auto generated by the bake step (Unity can detect drop off edges and generate "jump down" links automatically). In Unreal, you use NavLinkProxy actors. In Godot, NavigationLink3D nodes serve this purpose.

Dynamic Obstacles and Navmesh Carving.

Baked navmeshes represent the world at bake time, static geometry only. But game worlds change: doors open, crates get pushed, NPCs stand in doorways. How do you handle moving obstacles?

The Problem.

If a crate is pushed onto the navmesh, agents will pathfind straight through it because the navmesh doesn't know it's there. You need to update the navmesh representation when dynamic objects change the walkable surface.

Local Avoidance (Not Carving).

For moving agents, other NPCs, the player, the right solution is almost never to modify the navmesh. Instead, the steering layer (L05) handles local avoidance in real time. The navmesh gives the high level path; steering makes the agent flow around other agents without collision. The navmesh isn't re baked every time an NPC walks by.

Navmesh Carving (for Static ish Obstacles).

For obstacles that block significant areas and don't move every frame, a parked vehicle, an opened/closed door, a crate that's been pushed and left, navmesh carving is the right tool. A NavMesh Obstacle component marks a region as blocked; the runtime system "carves" a hole in the local navmesh around it, cutting polygons at the obstacle boundary and removing the interior.

This is more expensive than flipping a grid cell but still fast enough for a moderate number of dynamic carvers. The key performance knob is carving latency: you typically don't re carve every frame but instead trigger re carving when an obstacle has moved more than a threshold distance. In Unity's NavMesh system, the NavMeshObstacle component with does this.

The tradeoff: many dynamic carving obstacles fragment the navmesh, increasing polygon count and path query time. There's a practical limit (dozens of large carvers, not hundreds). For scenarios with many blocking objects, a hybrid approach, a larger grid patch for the dynamic area, composited with the static navmesh, is sometimes used.

Full Runtime Navmesh Updates.

Some games (often with procedurally generated content) need to update the navmesh at runtime when new geometry is placed: building construction, dungeon expansion, etc. Most engines support this via NavMesh Tiles, the navmesh is divided into rectangular tiles, and individual tiles can be rebuilt (re baked) at runtime without invalidating the whole mesh. The cost is proportional to tile size. Keeping tiles small enough to rebuild quickly but large enough not to fragment excessively is a tuning exercise.

Recast's runtime re tiling is the basis for this in engines that use it. Unreal Engine's navmesh is tiled by default; Unity's built in navmesh requires the NavMesh Components package for tiled runtime updates.

Hierarchical Pathfinding.

For large worlds, even navmesh A can be slow if the graph has thousands of polygons and the path spans a long distance. Hierarchical pathfinding adds a fast coarse layer above the fine grained navmesh.

The classic approach: group polygons into clusters (rooms, areas, zones). Build a high level graph where nodes are clusters and edges connect adjacent clusters. When pathfinding from one end of the world to the other:
Run A on the high level cluster graph to find the sequence of clusters to pass through.
Only run fine grained navmesh A within each cluster boundary as the agent actually approaches it (lazy refinement).

This is conceptually similar to how you navigate a city: you first decide to go from downtown to the airport (high level), then navigate individual streets in each neighborhood as you pass through them (fine grained). You don't need the street level plan for the whole journey up front.

Hierarchical Pathfinding A (HPA) is a formalized version of this approach with provable near optimality guarantees. Navigation Mesh Clusters (used in some custom engines) partition polygons by region and pre bake cluster to cluster distances. Unreal Engine's navmesh includes a built in hierarchical approach.

The benefit is dramatic: a path that would require searching 5,000 polygons in flat A might require searching only 30 cluster nodes in the high level pass. Real time pathfinding for large open world games depends on this kind of layering.

The Workflow (copy this).

Here is the concrete procedure for setting up navmesh pathfinding in a game engine, from scratch:
Mark static geometry. Identify which objects are static (buildings, terrain, walls, fixed furniture). In Unity, enable "Static Navigation Static" on these objects. In Unreal, they contribute to the navmesh automatically if they have blocking collision.
Configure agent settings. Set agent radius (half the character capsule width), agent height (full capsule height), max slope (degrees), and step height (max stair riser). These filter what's walkable. When in doubt, be conservative, a navmesh that's slightly too small is safer than one that lets agents clip walls.
Bake the navmesh. Run the bake step. Inspect the result visually: the colored overlay shows what's walkable. Walk around the preview and look for missing areas (step height too small), areas that should be blocked but aren't (slope too permissive), and gaps near walls (agent radius correct or too large?).
Add off mesh links. Identify all intentional traversal discontinuities (drops, ladders, jumps). Author an off mesh link at each one. Test that agents route through them as expected.
Add NavMesh Agents / Characters. Wire your NPCs to the navigation system. Each agent queries the navmesh at runtime: "find a path from my current polygon to the goal polygon."
Verify path smoothing is on. Most engine systems apply string pulling automatically. If your agents are zig zagging, check that the path following logic is using the smoothed waypoints, not raw polygon centers.
Add dynamic obstacles. Place NavMesh Obstacle components on objects that should block AI. Configure carving to be on, with an appropriate carving move threshold (e.g., 0.1 m, re carve only when the obstacle moves more than 10 cm).
Test edge cases. Move the goal onto unwalkable geometry, does the agent pathfind to the nearest reachable point? Trigger a dynamic obstacle to block the only route, does the agent recompute? Stand the agent at a drop off off mesh link, does the animation play?
Profile and tile if needed. For large levels, enable navmesh tiling. Measure pathfinding query times; if any exceed your frame budget (typically you want pathfinding below 1 ms for a single query on the main thread, or use async queries), tune tile size or enable hierarchical nav.

Produce the Artifact.

Work through this exercise to confirm you can deliver the lesson handle on demand.

Setup: You are given three levels. For each one, decide: grid, waypoint graph, or navmesh? Justify your choice. Then answer the navmesh specific questions.

Level A: Classic real time strategy (StarCraft style)
The level is a 256 no 256 tile overhead map. Units are tile sized. Terrain is tile based (grass, cliff, water). A resource gathering unit needs to find a path from its base to a mineral patch.

Your answer: Grid. The gameplay is already tile discrete, unit positions snap to tiles. The map is not large in absolute terms (65,536 cells is trivial), and the tile based structure makes dynamic blocking (buildings placed on tiles) trivially handled by flipping cells. A navmesh offers no advantage when your world is already a grid, and waypoints would be under specified for the high density of strategic options in an RTS map.

Level B: 1990s era first person shooter (Quake style)
The level is a tightly authored 3D dungeon with corridors, arenas, and key rooms. It ships once and never changes. The AI budget is extremely tight. All important positions are bottlenecks (doorways, corridor intersections, arena edges).

Your answer: Waypoint graph. The level is small, hand crafted, and static. The designer knows exactly which positions matter. Waypoints placed at doorways and corners give the AI all the positional reasoning it needs with minimal runtime cost. This is what Quake actually used. A navmesh would be overkill; a grid would waste memory on hallways.

Level C: Modern open world action game (The Witcher style)
The level is a large outdoor village with roads, buildings, gardens, and uneven terrain. NPCs patrol, seek cover, chase the player, and navigate ladders. Some crates are moveable. The world is loaded at runtime in streaming chunks.

Your answer: Navmesh (tiled, with off mesh links and dynamic carving). The geometry is complex, 3D, and irregular, a grid would waste huge memory on open terrain and still alias badly. Waypoints couldn't cover all the organic movement needed across open ground. A navmesh handles irregular surfaces naturally, tiled navmesh enables streaming, off mesh links handle the ladders, dynamic carving handles the moveable crates. This is exactly what production open world games use.

What does baking produce?

Baking takes the raw level geometry (meshes, collision volumes) and outputs a set of convex polygons covering all surfaces an agent of the specified size can stand on. Specifically it produces:
A polygon list with vertex positions in world space
Polygon adjacency data (which polygon shares which edge with which neighbor, this is your pathfinding graph)
Portal edge data (the exact shared edges, used by the funnel algorithm)
Off mesh link connection points (where hand authored jump/ladder connections hook in)

The navmesh does NOT contain the original geometry, it's an abstraction over it, much smaller, optimized for pathfinding queries.

Why does raw A output need the funnel algorithm?

A on a navmesh finds the cheapest sequence of polygons. The path it returns is a list of polygon IDs, or at best, their centerpoints. Connecting centerpoints with straight lines produces a path that cuts corners unrealistically and zig zags across open corridors. The funnel algorithm treats the sequence of portals (shared polygon edges) as a channel and finds the geometrically shortest path through it, producing a small set of actual turn waypoints. The result is a smooth path that hews tightly to obstacles at corners and runs straight in the open, exactly what a purposeful agent should do.

Pitfalls.
Baking with the wrong agent settings, then scratching your head about holes.
Agents walk through narrow gaps and fall off ledges they shouldn't. Usually the agent radius or step height is wrong.
Fix: After baking, always inspect the navmesh visually with the debug overlay on. Compare the navmesh boundary to the geometry. Adjust radius / step height / slope and re bake. Don't trust defaults.
Using one navmesh for agents of very different sizes.
A fat enemy walks through doorways it physically cannot fit through because the soldier navmesh is too tight. Or a small enemy can't reach areas it should because the tank navmesh eroded those corridors away.
Fix: Bake a separate navmesh (or separate NavMesh Agent type in Unity, separate agent config in Unreal) for each meaningfully different agent radius. You can layer multiple baked meshes in the same level.
Placing off mesh links and forgetting to set traversal costs.
Every off mesh link defaults to some cost. A shortcut across a gap might be assigned a cost lower than walking around, causing agents to always prefer the jump even when the difference is trivial and the jump animation is jarring.
Fix: Set off mesh link cost to reflect the real world cost of the traversal (risk, energy, time). A risky jump should cost more than the equivalent walking distance.
Expecting navmesh carving to handle fast moving objects.
A NavMesh Obstacle carves in real time, but carving is expensive and has latency. A fast moving car re carves too slowly to be useful and tanks performance.
Fix: Use navmesh carving for slow moving or stationary objects (doors, pushed crates, parked vehicles). Use local avoidance / steering (L05) for moving characters and vehicles.
Forgetting to handle the "no path found" case.
A on a navmesh returns nothing if the goal is unreachable (different navmesh island, carved off). If your code assumes it always gets a valid path and indexes into an empty list, the agent freezes or crashes.
Fix: Always null check the path result. Fall back gracefully, idle in place, alert the game logic that the goal is unreachable, pick the nearest reachable point on the navmesh to the goal and path there instead.
Not smoothing the path.
Agents zig zag between polygon centers, looking confused and mechanical.
Fix: Verify that the engine's path following code is using string pulled waypoints, not raw polygon centers. If you're writing your own navigation, implement the funnel algorithm before consuming the A result.
Assuming large navmesh tiles are always faster.
Huge tiles mean fewer tile boundaries to cross during pathfinding, but each tile takes longer to bake and longer to re bake at runtime if you need dynamic updates.
Fix: Profile both bake time and runtime query time. Match tile size to your update frequency needs. For mostly static levels, larger tiles are fine. For frequently updated sections (e.g., a construction site), keep those tiles small.
Ignoring hierarchical pathfinding in large worlds.
A over thousands of polygons is slow enough to miss frame budgets. Agents pause noticeably before starting to move.
Fix: Enable hierarchical pathfinding (available in most production navmesh systems). For custom implementations, cluster polygons into areas and build a two level graph.

Terms Used.
Navigation mesh (navmesh): A collection of convex polygons tiling the walkable surface of a level, used as the graph for pathfinding.
Grid: A regular 2D or 2.5D array of cells, each marked walkable or not; the simplest spatial representation.
Waypoint graph: A hand authored set of navigation nodes connected by passable edges; the historical precursor to navmeshes.
Baking: The offline process of analyzing level geometry and producing a navmesh (voxelization becomes walkability filtering becomes erosion becomes polygon generation).
Voxelization: Converting continuous geometry into a 3D grid of volume elements (voxels) as a first step in baking.
Agent radius: Half the physical width of an agent's collision capsule; used to erode the walkable area inward during baking so agent centers stay clear of walls.
Step height: The maximum vertical rise or drop between adjacent surfaces that counts as a traversable step rather than a wall.
Max slope angle: The steepest surface angle still considered walkable; surfaces beyond this are filtered out during baking.
Portal: The shared edge between two adjacent navmesh polygons; the "doorway" from one polygon to the next in the polygon channel.
Polygon channel (corridor): The sequence of adjacent polygons A identified as the route from start to goal; the input to the funnel algorithm.
Funnel algorithm / SSFA (Simple Stupid Funnel Algorithm): A path smoothing technique that finds the geometrically shortest path through a polygon channel by progressively narrowing a cone (funnel) through each portal.
String pulling: Informal name for the funnel style path smoothing process, analogous to tying a string through the channel and pulling it taut.
Apex: The current pinned vertex of the funnel, the last confirmed turning point in the string pulled path.
Off mesh link: A manually authored connection between two non adjacent navmesh points representing non walking traversal (jump, ladder, teleporter).
NavMesh Obstacle / carving: A runtime component that cuts a hole in the navmesh around a dynamic blocking object, making that area unpathable.
Carving latency: The configurable threshold distance an obstacle must move before re carving is triggered, used to limit carving overhead.
NavMesh tile: A rectangular sub region of the navmesh that can be independently baked or re baked at runtime, enabling streaming and dynamic updates.
Hierarchical pathfinding: A two level (or multi level) pathfinding approach where a coarse cluster graph gives a fast high level route, then fine grained A refines it locally.
HPA (Hierarchical Pathfinding A): A formalized hierarchical pathfinding algorithm that clusters nodes into abstract regions and provides near optimal paths with much lower search cost.
Recast: The dominant open source navmesh baking library (by Mikko Mononen), used as the basis for Unity, Godot, and many custom engines' navmesh systems.
Detour: The companion runtime pathfinding library to Recast; handles polygon queries, A search, and path smoothing on the baked navmesh.
Erosion (agent radius erosion): The bake step that shrinks the walkable area inward by agent radius so no valid navmesh position puts the agent center inside geometry.
Convex polygon: A polygon where all interior angles are less than 180°; any two points inside it can be connected by a straight line that stays inside the polygon. Required by the funnel algorithm.
Continuous representation: A spatial representation (like a navmesh) where positions are real valued coordinates inside polygons, not discrete cells.

Going Deeper.

Practice before moving on:
Open a 3D engine (Unity, Godot, or Unreal are all free) and bake a navmesh on any scene with at least one walkable floor and a few obstacles. Adjust agent radius and observe how the navmesh boundary changes relative to walls.
Place a NavMesh Agent (or equivalent) and a goal marker. Run the game and observe the path. If the engine exposes a debug path visualization, confirm the smoothed waypoints look reasonable.
Hand author at least one off mesh link (a drop from a ledge or a ladder). Verify the agent uses it when it's the shorter route.
Find or write a minimal funnel algorithm implementation (the SSFA is small enough to code from scratch in an afternoon). Feed it a hand constructed polygon channel and verify it produces the tightest path.
Read Mikko Mononen's original Recast/Detour documentation and the SSFA article on his blog to see the real implementation details behind the concepts covered here.

Reading:
Mononen, M. (2009). Recast navigation, the source repository README and documentation explain the baking pipeline in detail. The code is extensively commented.
Tozour, P. (2002). "Building a Near Optimal Navigation Mesh." In AI Game Programming Wisdom. This predates Recast but explains the polygon mesh concept clearly.
Van den Berg, J. et al. (2008). "Reciprocal Velocity Obstacles for Real Time Multi Agent Navigation.", foundational paper for the local avoidance layer that complements navmeshes (preview of L05).

Bridging to the next rung:

The funnel algorithm gives you a sequence of waypoints, a high level route. But a waypoint is not a behavior. An agent that simply moves toward each waypoint in turn will clip corners when it's wide, collide with other agents sharing the same narrow corridor, and look like it's on rails. The moment two NPCs are navigating the same space at the same time, their high level paths don't account for each other at all.

This is where steering enters. Steering behaviors, the subject of Rung 5, are the low level, reactive layer that sits between "I have a target waypoint" and "I actually get there without bumping into things." Steering combines the navmesh path (which says where to go at a high level) with forces for separation, alignment, obstacle avoidance, and velocity matching. The result is agents that feel like they have bodies and awareness rather than agents that teleport between points. Navmeshes and steering are designed to complement each other: the navmesh handles global topology, steering handles local dynamics. Rung 5 teaches you the forces, the flocking rules, and how to compose them.


Part 9. Steering And Flocking.

L05, Movement That Feels Alive: Steering and Flocking.
The secret to believable crowds: every agent only sees what's nearby, yet the whole group behaves as if it has a plan.

Tier: Intermediate Lesson handle: Combine path following with separation and obstacle avoidance to move a crowd down a corridor without clumping or jittering, and explain how you blend versus prioritize the competing steering forces.

Intuition.

Imagine you're late for a concert and you're weaving through a dense crowd in a narrow hallway. You don't have a map of everyone's position. You don't coordinate with strangers. You glance a few feet ahead, adjust a little left when someone drifts into your path, speed up when you have a gap, slow down when the crowd thickens. Somehow, everyone manages to flow in roughly the right direction without a traffic controller.

That's steering behavior in a nutshell. Each agent runs a small stack of local rules, "move toward my target," "don't run into that person," "don't get too far from the group", and the emergent result looks coordinated, organic, even intelligent. No central planner. No global knowledge. Just a handful of forces competing quietly inside each agent's update loop.

Craig Reynolds codified this intuition in a famous 1987 paper on "boids" (bird oid objects) and a follow up 1999 paper on steering behaviors. His core insight was that you can decompose desired movement into composable atomic behaviors, each producing a steering force or velocity adjustment, and then combine those forces to get rich emergent motion. Three decades later, his taxonomy is still the foundation of agent locomotion in almost every game engine.

The analogy that makes blending vs. prioritization click: think of the steering forces as voices in a committee. Blending lets everyone speak at once and takes the average, calm, smooth, but sometimes nobody wins and the agent freezes in the middle. Prioritization is a chain of command, the general shouts first, if they say something definitive the others stay quiet, otherwise the next officer speaks. More decisive, less jittery, but you have to rank the voices wisely.

What's Actually Happening.

Kinematic vs. Dynamic Movement.

Before the behaviors themselves, you need to know what you're actually computing.

Kinematic movement sets the agent's velocity (and orientation) directly, every frame. The agent teleports to wherever the math says it should be. This is simple and works fine for many games, think classic top down arcade games or early RTS units. There's no concept of mass or momentum; the agent changes direction instantly.

Dynamic movement computes a steering force (or acceleration) instead. That force is applied to the agent's velocity each frame, which in turn moves the position. This is basic Newtonian physics. The result feels much more physical, agents ease into turns, overshoot a little, have to brake to stop. Almost all modern game agents use dynamic movement because the emergent feel is far more convincing.

Reynolds formalized this with two key ideas:
Desired velocity: what direction and speed the agent wants to move right now, based on a behavior.
Steering force. This is the nudge that, when applied as an acceleration, will move the agent toward the desired velocity over time.

This subtraction is the heart of the system. If you want to seek a target, you compute as your desired velocity, subtract your current velocity, and apply the result as a force. The agent doesn't snap to the target direction; it curves toward it, and the curve radius is controlled naturally by max force and mass.

One important constraint: you clamp the steering force's magnitude to max force (so agents don't accelerate infinitely) and the velocity's magnitude to max speed (so agents don't move faster than physically intended).

The Core Steering Behaviors.

Seek is the simplest behavior. The desired velocity points directly from the agent to the target at maximum speed. Steering =. The agent will fly past the target and oscillate.

Flee is just seek with the direction negated. Move directly away from the threat at full speed.

Arrive fixes seek's oscillation problem. It defines a slowing radius around the target. Outside that radius, the agent moves at full speed toward the target. Inside it, the desired speed is scaled down linearly to zero as the agent closes in. The agent glides to a smooth stop. This one behavior does what would otherwise require careful PID tuning.

Pursue is seek applied to a predicted future position of a moving target, not its current position. The prediction is simple, where look ahead time is often just. Pursuing agents cut corners, which looks much smarter than always running at where the target currently is.

Evade is pursue with the direction negated. Flee from where the pursuer will be, not where they are now.

Wander produces smooth, organic meandering. Rather than picking a random direction each frame (which creates jitter), Reynolds' technique projects a circle ahead of the agent and moves a point around the circumference of that circle by a small random amount each frame. The agent seeks that point. The result is gradual, believable direction changes with no sudden lurching.

Path Following.

Path following is where steering connects directly to what you built in L04. Your navmesh or waypoint graph gives you a sequence of positions to move through. The path following behavior picks a point along the path ahead of the agent (not just the next waypoint) and seeks it. A common method:
Find the closest point on the path to the current agent position.
Advance along the path from that closest point by a look ahead distance.
Seek the look ahead point.

This "carrot on a stick" approach keeps the agent tracking the path smoothly even when they drift slightly off it. If you just seek the next waypoint and switch when close, you get the classic overshoot and swing back artifacts that make paths look robotic.

The look ahead distance is a tunable parameter. Too short and the agent wobbles frantically, reacting to every tiny curve. Too long and the agent cuts corners badly or ignores short duration obstacles. A value around one to two agent body lengths usually reads naturally.

Obstacle Avoidance.

Obstacle avoidance is local, it handles things in the immediate vicinity that the global pathfinding didn't account for, like dynamic objects, other agents, or small props.

The standard Reynolds technique casts a narrow "detection box" (or cylinder in 3D) ahead of the agent. The box length scales with speed, moving faster means you need more warning time. Every obstacle whose bounds intersect this box is a candidate. You pick the closest intersecting obstacle and compute a lateral force that steers around it.

The force direction: imagine the obstacle center projected onto the detection box's local axes. If it's to the left, push right; if to the right, push left. The magnitude is inversely proportional to distance, the closer the obstacle, the stronger the shove. A small braking force is also typically applied (scale back the forward component of velocity) to give the agent time to turn.

For convex obstacles, this works well. For concave shapes (an L shaped wall, for instance), you need to lean on your navmesh from L04, global pathfinding routes around concavities, local avoidance handles the last meter stuff.

Boids: Separation, Alignment, Cohesion.

Reynolds' boids paper introduced three group behaviors that together produce flocking:

Separation prevents crowding. Each agent looks at every neighbor within a small radius. For each neighbor, it computes a vector pointing away from that neighbor, weighted inversely by distance (closer neighbors push harder). The sum of all those vectors is the separation force. Without separation, agents pile up into a single pixel.

Alignment makes agents face the same direction as their neighbors. Each agent averages the velocity vectors of nearby neighbors, computes the steering force toward that average direction. This is what creates the synchronized swooping of a bird flock, agents continuously match each other's heading.

Cohesion keeps the group together. Each agent seeks the centroid (average position) of nearby neighbors. Without cohesion, groups fracture and drift apart. With too much cohesion, the group collapses into a clump (separation fights back against this).

The magic is in the interaction of all three. Separation keeps agents apart, alignment makes them coordinate direction, cohesion keeps them grouped. Tune the weights and neighbor radii carefully and you get stunningly organic emergent behavior from twelve lines of math.

The neighborhood is the key parameter set. Reynolds' original boids actually used a more biologically plausible view cone (neighbors only count if they're within a field of view angle), which reduces the jarring instant reaction when a neighbor suddenly comes into range. In games, a simpler radius only check is common for performance.

Local vs. Global Navigation.

This is a key architectural distinction that trips up many developers.

Global navigation (your navmesh, your A pathfinder) answers: "What is the high level route from here to there, considering walls, terrain, and permanent obstacles?" It runs infrequently, maybe once per second per agent, or only when the destination changes. It produces a path of waypoints or a corridor to follow.

Local navigation (steering behaviors) answers: "Right now, this frame, given what I can see immediately around me, how should I adjust my motion?" It runs every frame. It handles dynamic obstacles, other moving agents, temporarily blocked passages, a door that just opened.

These two layers should not fight each other. The global layer says "go approximately this way," and the local layer says "but right now, veer left to avoid this person." If local avoidance overrides the global path so completely that the agent never makes progress, you have a stuck agent problem, often diagnosed by drawing both the intended path and the actual velocity vector.

A classic failure: global path routes through a narrow doorway, but local separation forces push the agent sideways so hard they can never align with the doorway. The fix is often to temporarily increase the priority of path following near chokepoints, or to thin the crowd by staggering entry.

Force Blending vs. Force Prioritization.

This is the central engineering decision in any steering system, and it's worth spending real time on.

Weighted linear blending computes all active steering forces simultaneously and sums them with weights:

Pros: smooth, continuous, easy to tune by adjusting weights. The motion feels organic because all influences are always pulling. Cons: the forces can cancel each other out. Classic example, an agent equally attracted to a goal on the right and repelled by an obstacle on the left may produce a zero net force and freeze. Another failure mode is the "two goal problem": an agent caught equidistant between two food sources in a pure blend can starve by staying perfectly between them (Buridan's ass). In practice these exact cancellations are rare but the directional smearing is common.

Priority based (truncated) steering runs behaviors in ranked order and stops accumulating force once the budget is full:

Pros: high priority behaviors (don't walk into walls) always win; avoidance never gets diluted by a gentle cohesion pull. Cons: abrupt transitions when the dominant behavior suddenly kicks in or drops out, which can cause jitter if the priority threshold is too close to noise.

Context maps (sometimes called context steering, popularized by Andrew Fray's GDC talks) are a newer approach. Instead of force vectors, each behavior votes on a set of discrete directions by depositing "interest" or "danger" scores into an array of slots around a circle (say, 16 or 32 directions). The system picks the highest interest direction that's also low danger. This makes avoidance extremely legible, you can visualize the interest and danger rings, and sidesteps most cancellation problems because you're picking one direction rather than averaging forces. The tradeoff is slightly more bookkeeping and a granularity limit on direction.

In production codebases you often see a hybrid: a priority layer handles hard constraints (obstacle avoidance is always top priority), a blend layer handles soft preferences (path following, cohesion), and context maps handle direction selection for the final output.

Reciprocal Velocity Obstacles (RVO) and ORCA.

The behaviors above are all "unilateral", each agent computes its own avoidance without knowing whether the other agent is also avoiding. This leads to "social force oscillation": agent A dodges right, agent B sees A move right and also dodges right, they end up bouncing back and forth.

Reciprocal Velocity Obstacles (RVO), and its improved form ORCA (Optimal Reciprocal Collision Avoidance), solve this elegantly. The insight: if both agents each take half the responsibility for avoidance, neither needs to overcorrect, and they converge on a collision free pair of velocities without oscillation.

Concretely, each agent computes its set of "forbidden" velocities (those that would cause a collision within a time horizon) from the perspective that I will adjust halfway and the other agent will adjust halfway. It then picks the velocity closest to its preferred velocity that falls outside the forbidden region. When both agents run this logic, they naturally separate without the oscillation.

ORCA is widely used in crowd simulations (the RVO2 library is a common reference implementation). Unity's NavMesh system uses a variant for local avoidance. The tradeoff vs. Reynolds style behaviors: ORCA is more mathematically sound for dense crowds but assumes agents are circular, moves in a flat plane (the full 3D version ORCA 3D is more complex), and can struggle in very tight environments where no valid velocity exists (the "no solution" case, typically handled by falling back to stop in place).

The Workflow (copy this).

This is the step by step process for building the lesson handle scenario: a crowd moving down a corridor with path following, separation, and obstacle avoidance.

1. Set up your agents with a physics like velocity model.
Give each agent: position, velocity, max speed, max force, mass. Even if your engine provides a character controller, maintain these yourself so you control the steering math. Apply as acceleration each frame.

2. Generate a global path for the corridor.
Use your navmesh from L04 or a simple waypoint chain down the corridor centerline. This is your agents' intended route. One path can be shared by all agents (offset slightly per agent to spread them out laterally), or each agent can pathfind individually.

3. Implement path following as the base behavior.
For each agent:
Find the closest point on the path to the agent's current position.
Advance that point along the path by.
Compute.
Compute, clamped to max force.

4. Implement separation.
For each agent, iterate over all other agents within separation radius (start with ). For each neighbor:
Weight by (closer = stronger).
Sum all pushes into separation force, normalize, scale to.

5. Implement obstacle avoidance.
For each agent, cast a cylinder (or box) of length forward. For any static obstacle whose bounds intersect:
Find the closest intersecting obstacle.
Compute a lateral force pushing away from the obstacle center.
Add a small braking component (oppose forward velocity).
Scale force inversely with distance.

6. Choose your blending strategy and tune weights.
Start with weighted blending. A reasonable starting point: path following weight 1.0, separation weight 1.5, obstacle avoidance weight 2.0. Normalize or clamp the total to max force. Watch for agents freezing (forces cancelling) or jittering (weights too high or mismatched update rates).

If you see freezing, switch path following to a priority layer above separation. Run avoidance first (budget permitting), then path following, then separation, then cohesion.

7. Tune the neighborhood radii.
Separation radius too small: agents clip through each other. Too large: agents form a loose gas cloud and won't fit through the corridor. A good starting ratio is for tight corridor crowds.

8. Debug visually.
Draw: the path and look ahead point (a dot on the path), each agent's velocity vector, the separation force vector, the avoidance force vector, and the combined force. This visual decomposition is invaluable. Jittering almost always becomes obvious when you can see the forces oscillating.

9. Handle the corridor chokepoint.
If agents cluster at narrow sections, stagger their path starts by a frame or two, or temporarily increase the path following priority near the bottleneck. ORCA style avoidance handles corridor crowds far better than Reynolds' bilateral avoidance, consider swapping in an ORCA solver if density is high.

10. Profile and simplify.
Separation is O(n²) in the naive case. For small crowds ( 50 agents) this is fine. For large crowds, partition agents into a grid or use a spatial hash so each agent only checks neighbors in nearby cells, reducing to O(n no k) where k is the average neighborhood size.

Produce the Artifact.

The lesson handle asks you to demonstrate and explain a working corridor crowd. Here is how to deliver it:

Step 1: Set the scene.
Describe (or sketch, or code) a corridor that is 3, 4 agent diameters wide and 20, 30 agent diameters long. Spawn 10, 20 agents at one end, all heading toward the far end. This is enough to produce interesting crowding without being a full crowd sim.

Step 2: Run it with path following only.
Agents will converge on the path centerline and overlap badly. They reach the far end, but they pile up into a single point. This is what separation fixes.

Step 3: Add separation.
Agents spread laterally, but if the weights aren't balanced they may overshoot the corridor walls and jitter. Tune separation weight until agents maintain personal space without oscillating. The corridor should look like a reasonable queue, not a mosh pit.

Step 4: Add obstacle avoidance (static pillars or walls inside the corridor).
Place one or two props in the corridor. With path following and separation alone, agents may get stuck behind a prop. Obstacle avoidance should steer them around it. The blended behavior should let agents re join the path after clearing the obstacle without being launched sideways.

Step 5: Explain your blending choice.
For the explanation portion of the handle, be ready to say something like:
"I use weighted blending with obstacle avoidance at weight 2.0, path following at 1.0, and separation at 1.5, normalized to max force each frame. I chose blending over prioritization because in this scenario all three behaviors operate in the same spatial region constantly, agents are always on the path, always near neighbors, and always near walls, so I need all three to contribute continuously. Prioritization would suppress separation whenever avoidance fires, and the agents would bunch up behind obstacles. The tradeoff is that at exactly equal crowd densities on both sides of an obstacle, a small number of agents briefly zero out and pause; I handle that edge case by adding a tiny random jitter to the separation radius each frame."

That explanation is the actual demonstration that you understand the material. A working simulation without the explanation only shows you can implement; the explanation shows you understand when and why.

Pitfalls.

1. Using kinematic movement and wondering why the motion feels robotic.
Kinematic agents snap to new directions every frame. There's no inertia, no curving, no ramp up.
Fix: Add a velocity field and accumulate steering forces as acceleration. Even a single line, transforms the feel entirely.

2. Seek oscillation, the agent bounces past the target forever.
Seeking a stationary target with full speed desired velocity, the agent overshoots and must seek back, overshoots again.
Fix: Use arrive instead of seek for any goal the agent should stop at. Define a slowing radius and scale desired speed down linearly inside it.

3. Separation radius too large, agents repel across the whole corridor.
A separation radius of 5 no agent size means every agent interacts with every other agent at all times. In a corridor, this creates a shockwave of forces that ripples back and forth.
Fix: Keep separation radius small, 1.1, 1.5 no agent radius for dense crowds. The goal is "don't overlap," not "maintain personal space."

4. Forces cancelling and producing frozen agents.
Two equal magnitude forces in opposite directions sum to zero. An agent between a wall obstacle on the left and the preferred path on the right with equal weights goes nowhere.
Fix: Switch to prioritized steering, or use context maps, so avoidance always wins. Alternatively, add a small forward biased "wander" or path following minimum velocity so the agent always has some motion.

5. Naive O(n²) neighbor search killing performance at crowd scale.
Checking every agent against every other agent is fine for 20 agents but unusable at 200.
Fix: Partition the world into a uniform grid with cell size equal to the separation radius. Each agent checks only its cell and the 8 (or 26 in 3D) neighboring cells. This is simple to implement and reduces complexity dramatically.

6. Path following using hard waypoint switching.
"Go to waypoint 0, when close enough switch to waypoint 1" produces visible corner cutting and sharp direction snaps at each waypoint.
Fix: Use the look ahead point on the path rather than waypoints directly. Alternatively, smooth the waypoint path with Catmull Rom splines before following it.

7. Obstacle avoidance firing on other agents.
Treating agents as static obstacles for the avoidance behavior and running it simultaneously means two agents dodge each other simultaneously in the same direction, they mirror each other and the collision still happens.
Fix: Handle agent agent avoidance with separation (a different force entirely) or with ORCA. Reserve obstacle avoidance for static and slow moving environmental geometry.

8. Debugging purely through final behavior.
It's very hard to diagnose whether separation or avoidance is causing jitter from watching the agents move.
Fix: Always build debug visualization first. Draw each force vector as a colored arrow from the agent's center. You will diagnose in seconds what might otherwise take an hour.

9. Assuming ORCA solves everything.
ORCA is mathematically elegant but has real failure modes: no solution cases in very tight spaces, the circular agent assumption breaks for elongated characters, and it can produce unnatural looking sidesteps that feel wrong for humanoid agents.
Fix: Use ORCA for crowd density and collision correctness, then layer animation state machines on top to smooth out the body movement so the physics doesn't show.

10. Tuning weights globally and being confused by context dependent failure.
A separation weight that works in an open plaza produces freezing in a narrow corridor because the balance of forces is completely different.
Fix: Tune behaviors in the specific environments they'll run in. Consider environment aware weight profiles, heavier path following priority in narrow spaces, heavier cohesion in open areas.

Terms Used.
Steering behavior: An atomic rule that computes a desired velocity or force nudging an agent toward some local goal (seek a target, avoid an obstacle, match neighbors' heading).
Kinematic movement: Movement model that sets position and velocity directly each frame, with no inertia or mass. Direction changes are instantaneous.
Dynamic movement: Movement model based on force and acceleration. Forces accumulate into velocity, which accumulates into position. Produces inertia and smooth curves.
Desired velocity: The velocity the agent wants to have right now, as computed by a steering behavior.
Steering force. Applied as an acceleration, this nudges the agent toward its desired velocity.
Max force: A cap on the magnitude of the steering force, preventing infinite acceleration.
Max speed: A cap on the magnitude of the velocity vector.
Seek: Steer directly toward a target position at maximum speed.
Flee: Steer directly away from a target position at maximum speed.
Arrive: Like seek, but scale down desired speed linearly inside a slowing radius so the agent stops smoothly at the target.
Pursue: Seek the predicted future position of a moving target.
Evade: Flee from the predicted future position of a moving pursuer.
Wander: Produce smooth organic meandering by moving a seek target around a circle projected ahead of the agent.
Path following: Steer toward a look ahead point on a predefined path rather than to the nearest waypoint directly.
Look ahead point: The point a fixed distance ahead of the agent along the path; the agent seeks this point to stay on the path smoothly.
Slowing radius: In arrive, the distance from the target at which the agent begins to decelerate.
Detection box: A projected volume ahead of the agent used to detect imminent obstacle intersections for avoidance.
Obstacle avoidance: A steering behavior that applies lateral and braking forces to steer around nearby static or slow moving obstacles.
Boids: Reynolds' model of flocking based on three local rules: separation, alignment, cohesion.
Separation: A flocking behavior that pushes agents away from neighbors within a small radius, preventing overlap and crowding.
Alignment: A flocking behavior that steers agents toward the average heading of nearby neighbors.
Cohesion: A flocking behavior that steers agents toward the average position of nearby neighbors, keeping the group together.
Neighborhood / neighbor radius: The radius within which other agents are considered "neighbors" for flocking behavior calculations.
Local navigation: Frame by frame steering adjustments based on immediate surroundings; handles dynamic obstacles and agent agent avoidance.
Global navigation: High level route planning (navmesh, A, waypoint graph) that runs infrequently and handles the full scene topology.
Weighted linear blending: Force combination method where all behaviors compute forces simultaneously and a weighted sum is used. Smooth but subject to cancellation.
Priority based (truncated) steering: Force combination method where behaviors run in ranked order and lower priority behaviors only contribute if the force budget isn't exhausted.
Context map / context steering: Direction voting approach where behaviors deposit interest and danger scores into a directional array; the system picks the best non dangerous direction.
RVO (Reciprocal Velocity Obstacles): A collision avoidance algorithm where each agent takes half the responsibility for avoidance, eliminating the oscillation of unilateral approaches.
ORCA (Optimal Reciprocal Collision Avoidance): A refined version of RVO that frames the problem as finding the minimum velocity adjustment outside a set of forbidden velocity half planes.
Time horizon: In RVO/ORCA, how many seconds ahead to consider potential collisions. Shorter = more reactive; longer = smoother but more conservative.
Spatial hash / grid partition: A data structure that maps positions to cells so neighbor lookups are O(1) per agent rather than O(n).
Force budget: In prioritized steering, the remaining force magnitude available to lower priority behaviors after higher priority behaviors have consumed their share.

Going Deeper.

Practice before moving on:
Implement all five core behaviors (seek, flee, arrive, pursue, evade) from scratch in your engine of choice. Don't use the engine's built in agent/navmesh tools yet, write the force math yourself.
Build the corridor crowd scenario from the lesson handle. Get it working with blending, then rewrite the combiner to use prioritization, and compare the visual results side by side.
Extend the boids simulation to 200+ agents in an open space. Measure the frame time before and after adding a spatial grid. The difference will calibrate your intuition for when O(n²) becomes a real problem.
Read Reynolds' original 1987 boids paper (it's short and beautifully written) and his 1999 GDC paper "Steering Behaviors for Autonomous Characters." Both are freely available. The 1999 paper contains detailed pseudocode for every behavior discussed here.
If you can access it, look at the RVO2 library on GitHub. Even just reading the header files will show you what inputs ORCA expects and what it produces.
Experiment with context steering (Andrew Fray's "Context Steering" GDC talk is the canonical resource). Build a simple 16 slot interest/danger ring and replace your blended force with a ring based direction picker. Notice how much more debuggable it is.

Where this leads:

Steering behaviors are autonomous but directionless, an agent with seek, separate, and avoid will navigate the immediate moment but has no sense of what to do next, or under what conditions to switch from "walk toward the door" to "take cover." That decision layer is what Behavior Trees provide. In L06, you will build the reasoning scaffolding that tells the steering system what goal to pursue and when to change goals, think of steering as the motor cortex and behavior trees as the prefrontal cortex sitting above it. You now know how an agent moves; next you will learn how it decides.


Part 10. Behavior Trees.

L06, Behavior Trees: Reactive Decisions That Scale.
The FSM killer: Behavior trees give you the clean logic of a flowchart, the reactivity of a live sensor, and the reusability of Lego bricks, all in one structure that actually scales past a dozen states.

Tier: Intermediate Lesson handle: Convert your rung 2 FSM into a behavior tree, show how a selector over sequences encodes the same patrol/chase/attack logic, and explain why the Running status is what makes a behavior tree reactive.

Intuition.

Picture a corporate org chart, but one that actually makes decisions.

At the top is the CEO node. Every frame, a message arrives at the CEO's desk: "What should we do?" The CEO doesn't answer directly. Instead, she delegates downward to her direct reports, one at a time, left to right. Each report either handles the request and reports back "Success," says "I can't handle this, try someone else" (Failure), or says "I'm working on it, check back next frame" (Running). The CEO collects those responses and summarizes upward according to simple rules that depend on what kind of manager she is.

That's the entire behavior tree execution model. The "CEO" is your root node. The "direct reports" are child nodes. The rules for how a manager node summarizes its children's results are what make it a Sequence or a Selector. The individual workers who do actual things, check a condition, fire a weapon, play an animation, are the leaf nodes. And the three word vocabulary (Success, Failure, Running) is the whole language they speak.

Now here's the twist that makes behavior trees interesting compared to the FSMs you built in Rung 2: an FSM keeps track of where it is. It has a current state and transitions between states. A behavior tree has no memory of where it was, every single frame, execution starts at the root and flows downward until a leaf returns Running or the whole tree completes. It doesn't remember where it was last frame. Instead, it re evaluates every condition it encounters on the way down.

That re evaluation is not a bug. It is the core feature. It means your NPC can be interrupted mid action the moment conditions change, without you having to wire up any explicit transition. The tree is always asking "given the world right now, what should I be doing?", not "where was I and where do I go next?"

What's Actually Happening.

The Three Node Types.

Behavior tree nodes fall into three families. Understanding each one precisely is the whole game.

Leaf nodes are the bottom of the tree. They do real work or ask real questions about the world. There are two kinds:
Condition nodes ask a yes/no question about the world state. "Is the player within 10 meters?" "Does my ammunition count exceed zero?" "Is the door locked?" They do not change anything. They just check, and they return Success if the answer is yes, or Failure if the answer is no. They never return Running, conditions are instant.
Action nodes do something. "Move toward the player." "Fire weapon." "Open door." "Play idle animation." They may take multiple frames. While they're working, they return Running. When they finish, they return Success or Failure. An action node that moves a character toward a waypoint returns Running every frame until the character arrives, then returns Success. If something makes arrival impossible, a wall appears, the character dies, it returns Failure.

Composite nodes are the managers. They have one or more children and define rules for how to process them. The two foundational composites are:
Sequence (often drawn as a box with " becomes " or depicted as a row of nodes): runs children left to right, and succeeds only if all children succeed. The moment one child fails, the sequence stops and reports Failure without running the remaining children. Think "AND": condition A AND condition B AND action C. Like a recipe, if any step fails, you stop cooking and declare the dish ruined.
Selector (often drawn as "?" or a box with branches): runs children left to right, and succeeds as soon as one child succeeds. The moment one child succeeds, the selector stops and reports Success. If all children fail, the selector reports Failure. Think "OR": try option A, OR try option B, OR try option C. Like a troubleshooter's checklist, try the first fix, and if it works, stop; otherwise try the next.

Decorator nodes are wrappers with exactly one child. They modify that child's behavior or result in some way. Common examples:
Inverter: flips Success to Failure and vice versa. Turns a condition into its negation.
Repeater: runs the child repeatedly, either a fixed number of times or until it fails.
Succeeder: always reports Success regardless of what the child returns, useful for optional steps you don't want to abort a sequence.
Cooldown / Timer: prevents the child from ticking more often than a specified interval.

The Tick.

The engine calls the root node once per frame (or at whatever rate you choose). This call is called a tick. The tick propagates downward through the tree according to each node's rules. Eventually some leaf node returns Running (it's still working), Success (it finished), or Failure (it can't do the task). That result propagates back up through composites, which combine results according to their rules, until the root node receives a final status for this frame.

Here is the key rule for Running: when a leaf returns Running, its parent composite typically remembers which child was Running and resumes from that child on the next tick, rather than re evaluating from the leftmost child. This is called stateful or memory execution. Some behavior tree implementations are stateless (restart every sequence from the beginning every tick), but stateful execution is far more common in games because it's more efficient and produces smoother behavior.

However, and this is subtle, in a reactive behavior tree, higher priority conditions at the top of the tree are still re evaluated every tick even when a lower node is Running. If a high priority condition that was previously Failing suddenly Succeeds (the player just entered attack range), the tree can abort the currently Running action and switch to the higher priority branch. This is called preemption or interruption, and it's implemented via special composite types:
Priority Selector (the default selector in many implementations): checks children from left to right every tick, and re evaluates even when a child is already Running. If a higher priority (more leftward) child now succeeds where it previously failed, it preempts the current Running child.
Some trees distinguish between composites that preempt (reactive) and those that don't (memory), giving designers explicit control over which decisions can be interrupted mid execution.

The Blackboard.

A behavior tree by itself has no shared memory. Leaf nodes need to read and write information, "where is the player?", "what is my current health?", "which waypoint am I heading toward?", and composite nodes often need to share information between their children (a condition that detects an enemy needs to communicate the enemy's position to the action that pursues it).

The solution is the blackboard: a shared key value store, typically one per agent, that all nodes in the tree can read and write. A condition node writes when it detects the player. An action node downstream reads enemy ref to know who to shoot at. The blackboard is not part of the tree structure, it's a side channel, like a whiteboard in a room full of people making decisions together.

Blackboard entries commonly include:
References to detected entities (enemies, items, allies)
Computed values (distance to target, current health fraction)
Flags set by actions ("door has been opened", "alarm has been raised")
Planned waypoints or paths from pathfinding actions

Blackboards can be scoped. Some implementations support a local blackboard per tree instance, a shared blackboard for a squad, and a global blackboard for world state. Nodes declare which blackboard scope they read from and write to.

Sequence and Selector as Logic Gates.

It helps to see the logic encoded in a subtree written out explicitly. Consider this small tree:

Read the Selector first: "Try the Attack Branch. If it fails, try the Chase Branch."

Read the Attack Branch: "CanSeePlayer AND InAttackRange AND FireWeapon. All three must succeed."
If the player is not visible: CanSeePlayer returns Failure, the Attack Sequence immediately fails, the Selector moves on to the Chase Branch.
If the player is visible but out of range: CanSeePlayer succeeds, InAttackRange fails, the Attack Sequence fails, the Selector moves on to Chase.
If the player is visible and in range: both conditions succeed, FireWeapon starts returning Running each frame. The Attack Sequence returns Running. The Selector returns Running. Done for this tick.

Read the Chase Branch: "CanSeePlayer AND MoveTowardPlayer."
If the player is not visible at all: CanSeePlayer fails, Chase Sequence fails, Selector fails, the agent does nothing (or falls through to a third branch, like Patrol).

This pattern, a Selector over Sequences, where each Sequence represents a "mode" of behavior with its conditions as guards, is the foundational BT design idiom. It directly encodes the same logic as an FSM but without explicit state variables or transition wires.

The Running Status and Reactivity.

Let's be very precise about why Running makes behavior trees reactive in a way FSMs are not.

In an FSM, once you are in the Chase state, you stay in the Chase state until an explicit transition rule fires. You might check those transitions every frame, but the locus of control is the state itself, it decides when to leave. Reactivity has to be designed state by state.

In a behavior tree, every tick starts at the root. Even if MoveTowardPlayer was Running last frame, this frame the Selector first checks the Attack Branch, specifically, it re evaluates CanSeePlayer and InAttackRange. If the player stepped into attack range during the last frame, InAttackRange now returns Success, the Attack Sequence succeeds through its conditions, and FireWeapon begins, preempting the chase that was underway. You didn't write any "if chasing and player enters range, switch to attacking" transition. The tree structure provided it automatically.

This is the core claim about behavior trees: reactivity is structural, not programmatic. You encode priority by left to right ordering in a Selector, and the tick mechanism handles the rest.

The cost of this reactivity is that you must be careful about what happens to a preempted action. If MoveTowardPlayer was Running and gets interrupted, does it clean up properly? (Cancel the pathfinding request, clear the blackboard entry for the planned path?) Most BT frameworks address this with an on abort callback that runs when a Running node is preempted. Getting those callbacks right is one of the main sources of bugs in behavior tree implementations.

The Selector re checks Attack from the top every tick, so a newly succeeding higher branch preempts the Running Chase branch without any transition being written.

BT vs FSM: The Tradeoff Map.

Behavior trees did not replace FSMs because FSMs are wrong. They replaced them for a specific class of problem: complex NPC logic that would require dozens of states and hundreds of explicit transitions in an FSM.

Where behavior trees win:
Scalability. Adding a new behavior to an FSM means adding transitions from every potentially adjacent state. Adding a new branch to a BT is local, you add a subtree without touching anything else.
Readability at scale. A BT with 50 leaf nodes is still readable as a hierarchy. A 50 state FSM's transition graph is typically a hairball.
Modularity and reuse. You can define a subtree (e.g., "reload weapon when ammo low") and attach it to multiple trees or multiple positions in the same tree. Reusing states in an FSM is awkward.
Reactivity without explicit transitions. The tick from root model handles priority based interruption structurally.

Where FSMs still win:
Very small state spaces. A door that is Open, Closed, or Locked doesn't need a behavior tree. An FSM is clearer and faster.
Strict transition logic. When transitions need complex guards that consider history (e.g., "only go to state B if we came from state A through state C"), FSMs can express this more directly.
Animation state machines. Animation layers often use FSMs because animation transitions have directional constraints and blending properties that map naturally to FSM edges. (Unreal's Animation Blueprints, Unity's Animator, these are FSMs, not BTs.)
Network replication. Replicating a current state enum is trivial. Replicating a running behavior tree cleanly requires more infrastructure.

In practice, shipped games often combine both: a behavior tree drives high level decisions, and the leaf actions might internally use small FSMs or animations state machines for their own transitions.

The Workflow (copy this).

This is the process for building behavior tree logic for a new NPC type from scratch.

1. Write out the NPC's behaviors as a priority list.

In plain English, list what the NPC should do in descending order of urgency:
Attack if player is visible and in range
Chase if player is visible but out of range
Investigate last known position if player was recently seen
Patrol between waypoints otherwise

2. Identify conditions and actions separately.

Go through the list and pull out every check (condition) and every doable thing (action):
Conditions: CanSeePlayer, InAttackRange, HasLastKnownPosition.
Actions: FireWeapon, MoveToPlayer, MoveToLastKnownPosition, PatrolToNextWaypoint.

3. Build each behavior as a Sequence.

For each item in your priority list, build a Sequence whose leftmost children are the conditions that must hold for this behavior to apply, followed by the action:

4. Wire sequences under a root Selector.

The Selector tries each Sequence in priority order (highest priority on the left):

5. Identify what needs the blackboard.

Any value that needs to flow from a condition to an action goes on the blackboard. In the example: the condition CanSeePlayer writes target entity to the blackboard; MoveToPlayer reads target entity. Document every key, its type, and which nodes write/read it.

6. Handle multi frame actions explicitly.

For each action node that takes more than one frame: confirm it returns Running while working, Success when done, and Failure if it can't complete. Confirm it has an abort handler that cleans up if it's interrupted.

7. Test one branch at a time.

Disable all branches except one. Verify the conditions correctly return Success/Failure under the expected world states. Verify the action returns Running, then Success/Failure at the right moments. Re enable branches one at a time, checking that priority preemption works as expected.

8. Add decorators for special cases.

After the main logic is verified, layer in decorators: cooldowns on expensive actions, limiters on attack rate, inverters on negative conditions.

Produce the Artifact.

Your lesson handle: Convert your Rung 2 FSM into a behavior tree, show how a selector over sequences encodes the same patrol/chase/attack logic, and explain why the Running status is what makes a behavior tree reactive.

Here is how to produce it, step by step.

Step 1: Write down your Rung 2 FSM.

Write out your FSM from Rung 2 (or reconstruct one if you don't have it). It should have at minimum:
States: Patrol, Chase, Attack
Transitions:
Patrol becomes Chase: player enters detection radius
Chase becomes Attack: player enters attack radius
Attack becomes Chase: player leaves attack radius
Chase becomes Patrol: player leaves detection radius (usually after a timeout)

In pseudocode notation:

Count the transitions: 4 explicit conditional branches wiring states together.

Step 2: Build the equivalent BT.

Now express the same logic as a behavior tree. The key insight is that the FSM's priority ("attack takes precedence over chase, chase takes precedence over patrol") is encoded in the left to right order of sequences under a selector.

Note what disappeared: there are no state variables, no explicit transitions, no "if state == X, go to Y." The transitions are implicit in the selector's evaluation order.

Step 3: Trace through a scenario.

Trace through what happens when the player walks from out of range into detection range and then into attack range.

Tick 1, player far away:
Root Selector tries Attack Branch becomes IsPlayerInAttackRange? becomes Failure. Attack Branch fails.
Root Selector tries Chase Branch becomes IsPlayerInDetectionRange? becomes Failure. Chase Branch fails.
Root Selector tries PatrolToNextWaypoint becomes Running.
Root returns Running. Agent is patrolling.

Tick N, player enters detection range:
Root Selector tries Attack Branch becomes IsPlayerInAttackRange? becomes Failure. Attack Branch fails.
Root Selector tries Chase Branch becomes IsPlayerInDetectionRange? becomes Success (writes player ref). MoveToward starts becomes Running. Chase Branch returns Running.
Root returns Running. Agent starts chasing. PatrolToNextWaypoint is never called this tick, it gets preempted structurally.

Tick M, player enters attack range:
Root Selector tries Attack Branch becomes IsPlayerInAttackRange? becomes Success. FireAt starts becomes Running. Attack Branch returns Running.
The Chase Branch is never tried this tick. Root returns Running. Agent is attacking. The MoveToward action was preempted.

No transition code was written. No line exists anywhere.

Step 4: Explain the Running status in writing.

Write a short paragraph (in your notes, a document, or out loud to a rubber duck) that answers: why does Running make this reactive?

A good answer looks like: "Running is what keeps a multi frame action alive across ticks. Without Running, every action would have to complete in one frame. But Running alone isn't enough for reactivity, what matters is that the Selector still evaluates from the highest priority branch every tick, even when a lower branch is Running. This means if the Attack Branch's conditions become true while the Chase Branch is Running, the Selector picks Attack and the Chase is preempted, automatically, without any transition wiring. Running is the mechanism; the Selector is the policy."

If you can write that paragraph fluently, you have internalized this rung.

Pitfalls.

1. Putting expensive computation in condition nodes that tick every frame.

Every tick, every condition node on the path from root to the currently Running node gets evaluated. If your condition node runs a full pathfinding query or a broad physics overlap test, that's every frame, even when the result won't change.

Fix: Keep condition nodes cheap. Cache expensive query results on the blackboard and refresh them at a controlled rate (using a Cooldown decorator on the action that updates the blackboard, or using a separate sensory system that writes to the blackboard asynchronously). The condition node only reads the blackboard, it doesn't recompute.

2. Actions that don't handle interruption.

An action returns Running while it works. If a higher priority branch preempts it, the framework should call the action's abort/cleanup method. If you forget to implement that, the action's side effects linger: a movement command stays active, an animation plays forever, a sound loops.

Fix: Every multi frame action node must implement three methods: on start, on tick, and on abort. The on abort cleans up exactly what on start set up. Treat it as mandatory, not optional.

3. Conditions that have side effects.

A condition node should only read state, never write it. If a condition both detects an enemy and writes the waypoint path to the blackboard, you now have a node that does two things, and you've broken the clean separation between checking and doing.

Fix: Condition nodes read only. If detection needs to write to the blackboard, make it an action node that returns Success/Failure based on whether it found a target. Then put it at the start of a sequence as a "sensing action."

4. Building a flat list of sequences instead of a hierarchy.

It's tempting to put 15 sequences under one root selector and call it done. This becomes unmaintainable fast, it's just a priority list in tree clothing, with no modularity.

Fix: Group related sequences into sub trees and give those sub trees a composite root. "Combat behavior" becomes a subtree with its own internal priority ordering, and "non combat behavior" becomes another. The root selector chooses between them. This is where BT's modularity actually pays off.

5. Forgetting about the "no memory" re evaluation cost.

If your selector re evaluates from the top every tick and you have 20 condition nodes before you reach the currently Running action, you're running 20 condition checks every frame for an agent that's just walking a patrol path.

Fix: Use stateful composites (memory sequences/selectors) where re evaluation from scratch every tick is not needed. Reserve reactive/priority selectors for the branches where preemption matters. Profile before optimizing, with cheap conditions and a reasonable number of agents, this is rarely a bottleneck.

6. Encoding state in the tree structure instead of the blackboard.

Some designers try to simulate FSM like "current state" by having actions set flags that lock out other branches. This defeats the whole point of a behavior tree.

Fix: State goes on the blackboard. The tree structure encodes logic and priority. The blackboard holds values. Keep them separate.

7. Making the tree too deep without testing intermediate layers.

A tree with 8 levels of nesting is hard to debug. When something goes wrong, you don't know which level is misbehaving.

Fix: Test each subtree in isolation before composing them. Most BT frameworks let you run any subtree as a root for debugging purposes. Use this relentlessly.

Terms Used.
Behavior tree (BT): A hierarchical structure of nodes that an AI agent evaluates each frame (tick) to determine its behavior. Nodes return Success, Failure, or Running.
Tick: A single evaluation pass through the behavior tree, initiated at the root. Typically called once per frame or at a fixed AI update rate.
Leaf node: A node with no children. Either a Condition (reads world state, returns Success or Failure instantly) or an Action (performs work, may return Running across multiple ticks).
Condition node: A leaf that asks a yes/no question about the world. Returns Success  or Failure. Has no side effects.
Action node: A leaf that does something in the world. Returns Running while working, Success when complete, Failure if unable to complete.
Composite node: A node with one or more children that defines rules for combining their results. The two primary types are Sequence and Selector.
Sequence: A composite that runs children left to right and succeeds only if all children succeed. Fails as soon as one child fails. Encodes "AND" logic.
Selector (Fallback): A composite that runs children left to right and succeeds as soon as one child succeeds. Fails only if all children fail. Encodes "OR" logic.
Decorator: A composite with exactly one child that modifies the child's behavior or result (e.g., Inverter, Repeater, Cooldown, Succeeder).
Success / Failure / Running: The three value status returned by every node. Running indicates multi frame work is in progress.
Running status: Signals that an action is still executing. It spans ticks, keeping the action alive across frames while preventing the tree from selecting a different branch in that moment, unless a higher priority branch preempts it.
Preemption (interruption): When a higher priority branch begins succeeding, causing the currently Running lower priority action to be aborted. Handled by the Selector re evaluating from its leftmost child every tick.
Blackboard: A shared key value store (typically one per agent) that all nodes in the tree can read and write. Allows conditions to communicate detected information to downstream actions.
Selector over sequences: The foundational BT design idiom in which a root Selector chooses between several child Sequences, each representing a behavioral mode guarded by conditions. Directly encodes priority ordered decision logic.
Stateful (memory) execution: When a composite node remembers which child was Running last tick and resumes from that child, rather than re evaluating from the leftmost child. Contrasted with stateless execution.
Reactive behavior tree: A BT that re evaluates higher priority conditions every tick even when a lower priority action is Running, enabling preemption.
on abort callback: A method called on a Running action node when it is preempted. Should undo any side effects set up by the action's start. Essential for clean interruption handling.

Going Deeper.

Practice exercises before moving on:
Implement the FSM to BT conversion from the artifact section in actual code. Use any BT library (BehaviorDesigner for Unity, BehaviorTree.CPP for C++, or write a minimal one yourself, a BT core is only 100 lines). Run it. Watch it switch branches in real time.
Add a fourth behavior: "Flee if health is below 20%." Place it at the highest priority in the Selector (leftmost). Verify it preempts attack and chase correctly. Notice that you added this behavior without touching any existing branch.
Add a Cooldown decorator to the FireAt action so it can only fire once per second. Observe that the decorator wraps the action without modifying it.
Break one of the on abort callbacks on purpose. Observe the lingering side effect. Fix it.
Profile: measure how long the tree evaluation takes per frame for 100 agents. Identify the most expensive condition node.

To read:
Game AI Pro (volumes 1, 3, available free online) contains several chapters on behavior tree implementation and design patterns, written by practitioners at shipped studios. The chapters by Alex Champandard and Jurek Skuriat are especially useful.
The BehaviorTree.CPP library documentation provides a clean conceptual model and is worth reading even if you don't use C++.
Behavior Trees in Robotics and AI by Michele Colledanchise and Petter Ögren is an academic text that proves formal properties of BTs (fallback composites are Turing complete, etc.), useful if you want mathematical grounding.

Bridging to Rung 7, Utility AI:

Behavior trees are excellent at encoding what an agent should do given discrete, hierarchical priorities. They struggle when the choice between behaviors isn't cleanly hierarchical, when "attack," "flee," "heal," and "seek cover" all have some merit simultaneously, and the right answer depends on weighing them against each other continuously.

That's the problem Utility AI solves. Instead of a priority tree that picks the first branch that passes its conditions, a utility system scores every possible action numerically based on the current world state, and selects the highest scorer. The winner is not the one at the top of a hierarchy, it's the one whose score is highest right now.

Think of a behavior tree as a series of "if this, then this" rules arranged by priority. Think of utility AI as "here are 12 things I could do, let me compute how much each one benefits me right now and pick the best one." The two approaches feel very different when you're designing them, and they shine in different scenarios. Rung 7 will show you when utility scoring beats tree priority, and when it doesn't.


Part 11. Utility Ai.

L07, Utility AI: Scoring the World to Choose.
Numbers beat rules: instead of writing conditions that describe when to act, you write functions that describe how much you want to act, and the highest score wins.

Tier: Advanced Lesson handle: Design a four action utility scorer for an NPC (eat, sleep, flee, socialize) with named considerations and response curves per action, and explain a concrete case where utility selection beats a behavior tree.

Intuition.

Imagine you are standing in a food court. There is a burger place, a noodle bar, a salad counter, and a coffee stand. You do not follow a decision tree ("if hungry and no meeting in 30 minutes, go to burger place; else if tired, go to coffee stand."). You glance around and something closer to the following happens in your head: the burger scores high because you skipped breakfast; the noodle bar scores a little lower because the queue looks long; the salad scores low because you had salad twice this week; the coffee stands high because you are fading fast. You walk to whichever stall feels most compelling in that moment, and the feeling is the composite of all those pushes.

That is utility AI. Every candidate action gets scored by a bundle of considerations, hunger, fatigue, queue length, novelty, and the action with the highest total score wins. Nothing is hard wired. The NPC does not care about which branch it is on; it cares only about which number is biggest.

The classic demonstration of this in games is The Sims. Every interaction, chatting, eating, sleeping, watching TV, using the bathroom, is scored against eight internal meters: Hunger, Energy, Fun, Social, Hygiene, Bladder, Comfort, and Environment. The game picks the action (or nudges the player toward it) with the highest combined score. That mechanic, in a game from the year 2000, is a direct ancestor of the industrial grade utility frameworks used in AAA titles today.

What's Actually Happening.

Utility Theory in One Paragraph.

Economic utility theory says that a rational agent assigns a numeric "value" to every possible outcome and chooses the action that maximizes expected value. Game AI borrows this idea but strips away the probability math for real time use: instead of expected utility, we compute current utility, how desirable is this action right now, given the state of the world? The result is fast, continuous, and gracefully degrades as circumstances shift.

Considerations.

A consideration is a named input to an action's score. It answers a narrow question: "How hungry am I?" or "How close is the nearest threat?" Each consideration:
Reads one value from the world (a blackboard entry, a sensory percept, a timer).
Normalizes that raw value to the range 0, 1.
Passes the normalized value through a response curve that maps it to a utility score, also in 0, 1.

The key discipline is keeping considerations narrow and single purpose. A consideration should ask one question, not two. "How hungry and also how close to food am I?" is two considerations masquerading as one.

Response Curves.

The response curve is where the design lives. You are not just mapping linearly; you are expressing a shape of desire. The four curves you will use constantly:

Linear ( or ): Desire rises or falls in direct proportion to the input. Good for "health as a fraction of max" or "distance as a fraction of max range."

Exponential / Power: When the curve is convex, the agent cares little at low values but urgency ramps quickly at high values. Hunger works this way: you can ignore mild hunger for a long time, but acute hunger demands immediate action. When the curve is concave, early gains matter most (diminishing returns). Useful for "we already have three allies nearby; a fourth barely helps."

Logistic / Sigmoid: The S curve. Stays near zero, transitions sharply around a midpoint, then plateaus near one. Excellent for threat detection: a distant enemy scores nearly zero, but once within strike range the score flips hard toward one.

Step: Binary. Useful as a gate, "there is food available at all", but overuse of steps turns utility AI back into a decision tree. Use sparingly.

You do not have to derive these from scratch every time. Most utility systems expose a curve editor (or at minimum a table of parameters) so a designer can tweak a power exponent or a sigmoid steepness without touching code.

Normalization.

Before hitting a curve, every raw value must be in 0, 1. This is not optional. If hunger is measured in calories (0, 3000) and threat distance in meters (0, 50), mixing them without normalization produces garbage, the bigger numbered axis dominates regardless of its actual importance.

The normalization transform is usually where min and max are designer specified bounds for that sensor. Clamp the result to 0, 1 to handle out of bounds readings.

Weighting and Aggregation.

Once each consideration produces a score in 0, 1, you must combine them into a single action score. Two strategies:

Weighted sum (additive):

Pros: intuitive, easy to reason about. Cons: a very high score on one consideration can fully compensate for zeroes elsewhere. If flee has high score on "threat nearby" but zero on "has escape route," additive aggregation might still pick flee, which is wrong.

Multiplicative:

One consideration at zero kills the whole action. This enforces "all conditions must be somewhat met" without writing a single explicit guard. The Infinite Axis Utility System (IAUS) uses multiplication as the default, with an optional compensation factor to prevent a large number of considerations from collectively dragging every action toward zero:

where n is the number of considerations. This partial compensation formula was popularized by Dave Mark in his GDC talks on utility AI and blunts, but does not eliminate, the shrinkage from many multiplied fractions.

In practice many teams use multiplication within a single action and a weighted sum across actions (or simply take the max). The combination depends on the semantics you want.

Dual Utility: Rank Then Weight.

A common refinement is the dual utility pattern. Before computing the full weighted score, you run a fast viability check: does this action pass a minimum threshold? If not, discard it entirely without computing the rest.

Example: "socialize" has a viability check, "is there a friendly agent within 20 metres?" If no, viability = 0 and the action is removed from this frame's candidate set. The expensive multi consideration score is never computed. This keeps the system O(viable actions no considerations) rather than O(all actions no considerations), which matters in a scene with dozens of NPCs and hundreds of candidate behaviors.

Highest Score Action Selection.

After scoring, the simplest policy is argmax, just run the highest scoring action. But pure argmax produces jittery behavior if two actions score nearly equally and the scores oscillate frame to frame. Two common fixes:

Inertia bonus: Add a small bonus (say, 0.05) to whatever action is currently running. The agent sticks with an action until another action beats it by more than the bonus. Simple to implement, very effective.

Cooldown/refractory period: Once an action completes or is interrupted, it cannot be selected again for N seconds. Prevents the agent from flip flopping between eat and sleep every other tick.

Softmax sampling (less common in AAA but seen in research and indie projects): Rather than taking the single highest score, treat scores as unnormalized probabilities and sample from the distribution. This produces pleasingly varied behavior at the cost of predictability. The temperature parameter controls how "focused" the sampling is.

The Infinite Axis Utility System.

Dave Mark's IAUS, described in his GDC 2012 talk "Improving AI Decision Modeling Through Utility Theory" and refined in subsequent work with Kevin Dill, gives the pattern its most industrial form. The key ideas:
Actions are first class objects with a list of considerations and a curve per consideration.
Considerations read from a shared context object (the world state snapshot for this tick).
Scores are combined multiplicatively with compensation.
An action set is selected (not just a single action), allowing layered behaviors: a locomotion set, a combat set, a social set, all scored independently.
The system is data driven, designers can add/remove/tune actions and curves without code changes.

A data driven action definition, the kind a designer edits without touching code, looks something like this:

The IAUS has influenced utility libraries in Unity (e.g., the Apex Utility AI package, now discontinued but widely cloned) and Unreal (custom utility systems in several studios). The underlying pattern, normalize becomes curve becomes multiply becomes compensate becomes select, is portable to any language or engine.

Blending Utility Scorers into Behavior Trees.

Utility AI and behavior trees are not rivals; they are often combined. The most common hybrid: a behavior tree handles the structure and sequencing of behavior (walk to food, wait in queue, eat, celebrate) while a utility scorer handles the selection of which high level goal to pursue. The utility layer outputs one of a small set of goal tokens ("eat", "sleep", "flee"), and the behavior tree is parameterized to execute the corresponding sub tree.

A cleaner alternative used in some engines: a utility selector node replaces the ordinary BT selector. Instead of checking children left to right until one succeeds, the utility selector scores all children and runs the highest scoring one. This lets you drop a utility scorer anywhere inside a behavior tree, giving you local continuous decision making without converting the whole system.

Appraisal Driven Decisions.

"Appraisal" is the term for the agent's internal evaluation of a percept or event. In utility AI, appraisal happens through considerations. When the NPC sees an enemy, a consideration named "ThreatProximity" reads the distance to the nearest hostile and curves it sharply. That appraisal then flows into the utility scores for every action that cares about threats.

A more sophisticated appraisal system gives the NPC emotional state that mediates utility. A "fear" variable rises when threats are seen; that variable feeds into multiple considerations ("flee" scores higher when fear is high, "socialize" scores lower). This is how utility AI can produce apparently emotional behavior without simulating emotions explicitly, the utility math acts as if the NPC is afraid, because the scores shift in ways that produce fearful behavior.

The Workflow (copy this).
List candidate actions. Write down every behavior the NPC should be capable of. Keep the list modest at first, four to eight actions is plenty for a prototype.
For each action, list considerations. Ask: "What facts about the world should push this action up or down?" Name each consideration in plain English ("HungerLevel", "ThreatDistance", "EnergyReserve"). Aim for two to four considerations per action.
Define the sensor for each consideration. What raw value does it read? From where? What are the min and max bounds for normalization?
Choose a response curve for each consideration. Sketch the shape on paper first. Is urgency proportional (linear)? Does it spike at extremes (exponential with n 1)? Does it have a threshold (sigmoid)? Write down the curve type and its key parameters.
Decide on aggregation. Start multiplicative. If an action has only one or two considerations, weighted sum is fine. Add a viability check if any consideration is a hard gate.
Set a default weight for each action. Start at 1.0 for all actions. Only differentiate weights when playtesting reveals that one action is chronically over or under selected.
Add an inertia bonus. Add 0.05 (or similar) to the currently running action on every tick. Tune until switching feels natural.
Playtest and tune curves. The first set of curves will be wrong. Watch the NPC, identify which action is dominating or being ignored, then tweak the curve shape or normalization bounds, not the weights, until selection feels right.
Add cooldowns where needed. If any action flip flops, add a refractory period. Start with 0.5, 2 seconds.
Document every consideration and curve in a table. This becomes your system's living specification and the reference designers use when adding new actions.

Produce the Artifact.

Walk through designing a four action utility scorer for a survival game NPC. The NPC has four candidate actions: Eat, Sleep, Flee, Socialize. Below is the full design.

World State Snapshot (what the NPC can read each tick).

Action: Eat.

Goal: Reduce hunger when food is available.

Aggregation: viability check on FoodAvailable first, then multiply HungerLevel curved no NotExhausted curved.

Pseudocode:

Action: Sleep.

Goal: Recover energy when fatigued.

Aggregation: multiply FatigueLevel curved no Safety curved.

Key design note: The logistic on Safety means sleep collapses to near zero the instant a threat appears, which is the desired behavior. You could implement this as a viability gate (threat distance 10 becomes discard sleep) instead, but the logistic produces a softer transition that looks more natural.

Action: Flee.

Goal: Increase distance from threats when health or safety is low.

Viability: if, threat nearby = false becomes discard Flee entirely (no hostile detected).

Aggregation: viability check, then multiply ThreatProximity curved no HealthVulnerability curved.

Key design note: ThreatProximity uses the inverse of normalized distance so that closeness maps to high score. This inversion is done at the normalization step, the curve itself is then a normal logistic. Keeping the inversion in the normalization (not the curve) makes the curve library reusable.

Action: Socialize.

Goal: Reduce social need by interacting with nearby allies.

Aggregation: viability check on NotInDanger, then multiply SocialNeed curved no AlliesNearby curved.

Concrete Trace: What Happens When a Threat Appears.

Suppose the NPC's state is.
Eat: viability passes (food nearby).. Score ≈.
Sleep. Safety logistic at becomes near the steep zone becomes. Score ≈.
Flee: viability passes (threat nearby).. Score ≈.
Socialize: viability fails (threat at 8 m 15 m threshold). Score = 0.

Winner: Flee with score 0.30. The NPC runs. If the threat moves away to 40 m: threat proximity drops near zero, Flee score collapses, Eat rises back to 0.11 and becomes the winner. The transition is smooth and automatic, no state machine, no rule update.

Where Utility Beats a Behavior Tree: The Concrete Case.

Imagine you model this same NPC in a behavior tree. You write a priority selector: Flee (highest priority) becomes Eat becomes Sleep becomes Socialize. This works for the basic cases. Now your designer asks: "Can the NPC eat even when slightly threatened, if it is starving?" In a behavior tree, you add a condition: "if hunger 0.8 AND threat distance 20, allow Eat before Flee." Fine. Then: "But if the NPC is both starving and exhausted, sleep should edge out eating." Another condition. Then: "If there are two allies nearby and a distant threat, socializing should be acceptable." More conditions.

After three feature requests, your "Flee becomes Eat becomes Sleep becomes Socialize" tree has turned into a thicket of nested conditions, custom decorators, and hand wired priorities. Every new nuance requires a programmer. The tree is fragile because adding a rule in one place can silently break another.

With utility AI, those three feature requests are implemented by:
Reducing the power exponent on ThreatProximity slightly (threat matters less at a distance).
Ensuring fatigue curved and hunger curved both contribute their scores, no rule needed; they naturally trade off.
Reducing the viability threshold for Socialize from 15 m to 25 m when ally count 1.

Three curve/parameter tweaks, each local, each designer accessible. The scoring handles the rest. This is the core argument for utility AI: you design preferences, not priorities. Preferences compose; priorities conflict.

Pitfalls.
Failing to normalize before curving.
The raw sensor value feeds directly into the curve, producing scores that depend on units (metres vs centimetres, hit points vs fractions). Two considerations with different raw ranges become incomparable and the one with larger numbers wins.
Fix: Always define explicit min/max bounds per consideration and clamp normalize before the curve. Make this a library helper, not an afterthought.
Using only linear curves.
Everything feels flat. Low hunger and high hunger compete on the same slope, so the NPC starts eating the moment it gets even slightly hungry and never stops.
Fix: Sketch the desired urgency shape before picking a curve. Most survival needs are convex (urgent only at extremes); use power n 1 as a default starting point and tune from there.
Too many considerations per action.
Multiplicative aggregation shrinks the score geometrically. Eight considerations each scoring 0.7 multiply to, which is indistinguishable from zero. Every action ends up near zero and the selection becomes noisy.
Fix: Keep consideration count to two to four per action. Apply compensation if you genuinely need more. Or promote the weakest considerations to viability checks (binary) rather than soft scores.
Treating weights as the primary tuning knob.
Designers crank weights when scores feel wrong, and the system becomes unreadable. A hunger weight of 12 and a threat weight of 0.3 tell you nothing about the underlying design intent.
Fix: Tune curves first; adjust weights only to resolve scale differences after curves are set. Maintain a discipline that weights stay close to 1.0.
No inertia, causing jitter.
Two actions score 0.51 and 0.49 on frame N; they swap on frame N+1. The NPC stutters, walking one step toward food, then away, then toward it.
Fix: Add an inertia bonus to the running action. A value of 5, 10% of the typical score range is usually enough to stabilize selection.
Skipping documentation.
Six months later no one remembers why the SocialNeed curve has a power of 1.5 or what the normalization bounds on threat distance represent. New designers break the system because they cannot reason about it.
Fix: Maintain a living table (spreadsheet or wiki) with one row per consideration: action, consideration name, sensor, min/max, curve type, parameters, and a one sentence rationale.
Confusing utility AI with fuzzy logic.
Utility AI scores actions, not facts. Fuzzy logic categorizes facts into fuzzy sets ("slightly hungry", "very hungry"). They can be combined, use fuzzy categorization inside a consideration, but they are different tools.
Fix: If you find yourself trying to classify world state into named linguistic categories, you might want fuzzy logic. If you are selecting among candidate actions based on scored preferences, stay with utility AI.

Terms Used.
Utility: A numeric measure of how desirable a particular action or outcome is, in the range 0, 1 in game implementations.
Consideration: A named, single purpose function that reads one world state value, normalizes it to 0, 1, and passes it through a response curve to produce a utility in 0, 1.
Response curve (utility curve): A mathematical function mapping a normalized input to a utility output. Common shapes: linear, power/exponential, logistic/sigmoid, step.
Normalization: The transform, clamped to 0, 1, that converts a raw sensor value into a dimensionless fraction.
Weighting: Multiplying a consideration's output by a designer specified scalar before aggregation. Weights express relative importance across considerations.
Aggregation: The step that combines multiple consideration scores into a single action score. Common methods: weighted sum (additive) and product (multiplicative).
Dual utility: A pattern where a fast viability check (pass/fail) precedes the full multi consideration score, discarding unviable actions cheaply.
Inertia bonus: A small constant added to the score of the currently running action to prevent rapid flip flopping between near equal alternatives.
Highest score selection (argmax): The policy of executing whichever action has the highest composite score on a given tick.
Infinite Axis Utility System (IAUS): Dave Mark's formalized framework for utility AI, featuring multiplicative aggregation with compensation, data driven curve configuration, and action sets.
Compensation factor: An adjustment applied after multiplicative aggregation to partially offset score shrinkage when many considerations are combined.
Utility selector node: A behavior tree node that scores its children using utility considerations and runs the highest scorer, rather than checking left to right.
Appraisal: The NPC's internal evaluation of a perceived event or world state, expressed here as consideration values that shift action utilities.
Refractory period (cooldown): A minimum time an action must be dormant before it can be selected again, preventing re entry immediately after completion.
Softmax sampling: A selection policy that treats action scores as unnormalized probabilities and samples stochastically rather than always selecting the maximum.

Going Deeper.

Practice before L08:
Implement the four action scorer from this lesson in code. Write a tick function that reads the world state, evaluates all considerations, aggregates, and prints the selected action. Use hardcoded test cases to confirm the concrete trace above matches your implementation.
Add a fifth action of your own design (patrol, hide, call for help). Define two to three considerations, pick curves, and tune them against the existing four.
Swap the multiplicative aggregation to weighted sum, run the same test cases, and note where the behavior diverges. Observe which aggregation handles the "sleeping while threatened" case better.
Read Dave Mark's GDC 2012 talk slides ("Improving AI Decision Modeling Through Utility Theory") and his follow up pieces with Kevin Dill. These are the primary sources, not paraphrases of paraphrases.
If you have a Unity or Unreal project, try replacing one behavior tree selector with a scored utility selector. Observe what happens to edge case behavior.

Bridging to L08, GOAP and Planning:

Utility AI answers "what should I do right now?" It is excellent at expressing preferences and producing continuous, graceful behavior. What it does not do is plan ahead. Choosing to eat is trivial; choosing to eat requires finding food, which requires knowing there is a kitchen, which requires navigating a house, that is a sequence of steps, not a single scored action.

Goal Oriented Action Planning (GOAP) answers "what sequence of actions gets me from here to my goal?" Instead of scoring actions in isolation, GOAP defines goals (desired world states), defines actions as precondition/effect pairs, and searches a graph of possible action sequences for the least cost plan that achieves the goal. Where utility AI is reactive and score driven, GOAP is deliberative and plan driven.

The two systems are complementary. Utility AI is often used to select the goal ("I most urgently want to be fed"), and GOAP is used to plan the sequence of actions that achieves it ("go to kitchen becomes open fridge becomes take food becomes eat"). Understanding utility AI deeply, especially how considerations express preferences, will make the cost functions and heuristics in GOAP feel immediately familiar. The number driven reasoning carries right across.


Part 12. Goap And Planning.

L08, Planning Ahead: GOAP and Goal Oriented Agents.
The planner as chess player: instead of reacting move by move, the agent reasons forward through a chain of actions to find the sequence that gets from here to winning.

Tier: Advanced Lesson handle: Specify five actions with preconditions and effects plus a goal, then hand trace how the planner chains them into a valid plan, and contrast GOAP with HTN and with a behavior tree on flexibility versus authorability.

Intuition.

Picture a soldier who needs to eliminate an enemy across a locked courtyard. A naive behavior tree tells her: if enemy visible, shoot; else patrol. She sees the enemy through a fence, tries to shoot, fails, and loops forever, the tree has no concept of getting to a position where shooting works.

A utility AI from L07 is a step up: she scores "move closer," "find cover," "reload," and picks the highest. But utility scoring is stateless, each tick she re scores from scratch. She has no memory of why she chose her last action, so she can oscillate, never committing to a multi step plan.

Now give her a planner. You describe the world as a set of boolean or numeric flags, has ammo, enemy dead, in cover, door open, and you describe each action as what it needs to be true before it can run (preconditions) and what it makes true when it finishes (effects). You hand the planner a goal, a desired world state, such as, and it searches backward through action effects, asking "which action produces this?" until it chains a sequence that leads from the current state to the goal.

That chain is a plan. The agent executes it step by step. If something unexpected happens mid plan, she gets shot, the door was already open, the enemy moved, she can replan from the new situation. This is Goal Oriented Action Planning, or GOAP, popularized by Jeff Orkin in his work on F.E.A.R. (2005) and described in his 2006 GDC paper "Three States and a Plan."

The analogy that locks it in: GOAP is the difference between a tourist who wanders until they stumble on a restaurant (reactive) and one who opens Google Maps, picks a destination, and follows turn by turn directions, replanning if a road is closed.

What's Actually Happening.

The World State.

A GOAP world state is a small, flat record of facts about the agent and its immediate environment. Each fact is a key value pair.

The set of facts is intentionally local to the agent. The designer doesn't model the entire game world, only the facts the agent's actions care about. This keeps the state space tractable.

You can use booleans exclusively (classic GOAP), integers, enums, or even floats, but every additional fact type multiplies the state space and slows the planner. Most production GOAP implementations use mostly booleans with a handful of integers.

Actions: Preconditions and Effects.

An action has three parts:
Preconditions, a set of facts that must hold in the current world state for the action to be applicable.
Effects, the facts that the action changes in the world state when it completes.
Cost, a number expressing how expensive or undesirable this action is. Lower cost is preferred.

Example action in pseudocode:

The agent never hand codes "first pick up weapon, then reload, then shoot." That logic emerges automatically from the planner connecting preconditions to effects.

Goals.

A goal is a desired world state, a subset of facts and their target values. It does not specify how to achieve them. Examples:
An agent typically has several possible goals simultaneously, each with a priority or relevance score. The active goal is selected by a separate decision layer (sometimes a simple priority list, sometimes a utility scorer from L07). Once selected, the goal is handed to the planner.

The Planner as A over State Space.

The GOAP planner is a graph search. Nodes are world states. Edges are actions. The start node is the current world state. The goal node is any state that satisfies the goal conditions.

Because you want the cheapest plan, not just any plan, the canonical implementation is A (which you know from L04):
g(n): the total cost of actions taken so far to reach state n.
h(n): a heuristic estimating the remaining cost. A common admissible heuristic is the number of unsatisfied goal conditions, each outstanding condition is assumed to cost at least 1.
The planner expands states by finding all actions whose preconditions are satisfied in the current state, applies their effects to generate successor states, and continues until a state satisfying the goal is found.

The resulting path through state space is the plan, an ordered list of actions.

The state space can be enormous if you have many boolean facts (2 N states for N booleans). In practice, game GOAP worlds use 10, 30 facts, and the planner never needs to explore most of the space.

Regressive (Backward) Planning.

Forward search starts from the current state and explores forward. This works, but it can waste time exploring states that never lead toward the goal.

Regressive planning (also called backward chaining) starts from the goal and works backward: "To satisfy, which action has that as an effect? ShootEnemy. What does ShootEnemy need?. Which actions produce those?" and so on, until you reach the current world state.

Regressive planning is significantly more efficient in practice because it prunes the search space to only actions that are relevant to the goal. Jeff Orkin's F.E.A.R. implementation uses regressive planning, and the published GDC paper describes the planner working on a regressive A formulation.

In regressive search:
Nodes are goal states (what still needs to be satisfied).
An action is relevant if at least one of its effects matches an unsatisfied condition.
Applying an action backward means: replace the satisfied conditions with the action's preconditions (which now need to be satisfied).

The search terminates when all conditions in the current node are satisfied by the current world state, meaning we've traced a complete chain back to where we are.

This is the loop the hand trace below walks through by hand: resolve one condition, and either close it out or replace it with the precondition that produces it.

Plan Execution and Replanning.

Once a plan exists, the agent executes actions one by one. After each action, the world state is updated.

Replanning triggers include:
An action's preconditions are no longer satisfied when it tries to run (the world changed).
An action fails (e.g., a door was supposed to open but didn't).
A higher priority goal becomes active.
A timer fires (the agent replans periodically regardless).

Replanning calls the planner again from the new current state. Because plans are short (typically 3, 8 actions) and the planner is fast (milliseconds on modern hardware for small state spaces), replanning is cheap enough to do frequently without a dedicated thread, though many studios run the planner on a background thread or spread work across frames to avoid spikes.

Action Cost and Plan Quality.

Cost is how you express preferences without hard coding sequences. Examples:
Flanking costs more than direct assault becomes the agent prefers direct assault but will flank if the direct path is blocked.
Using a grenade costs more than shooting becomes grenades are used only when shooting is impossible.
Running costs more than walking becomes the agent walks unless urgency justifies running.

Cost can be dynamic, computed at planning time based on world conditions. "Distance to target" as a cost component makes the planner prefer nearby actions automatically.

The F.E.A.R. Case Study.

F.E.A.R. shipped with approximately 12 squad AI behaviors (take cover, reload, flush enemy with grenade, melee attack, etc.), each as a GOAP action. The game's AI was widely praised for feeling reactive and tactically intelligent, despite the relatively small action set.

Key design decisions from the published postmortem:
Shared action library, all AI characters drew from the same action pool, reducing authoring cost.
Three states, the agent had three high level states (Idle, Alert, Combat), and only planned within the relevant state's action set.
Animation as GOAP actions, locomotion and animation states were modeled as actions with preconditions and effects, allowing the planner to reason about movement.
Squad coordination via shared world state, squad members wrote "squad member covering door X" into a shared blackboard, which other members read as preconditions, enabling emergent squad tactics without explicit coordination code.

The lesson from F.E.A.R.: GOAP shines when you want emergent multi step behavior from a modest number of authored actions. The planner does the combination work so the designer doesn't have to.

Hierarchical Task Networks (HTN).

HTN planning is a related but distinct approach. Where GOAP works purely from preconditions and effects, HTN uses task decomposition:
Tasks are either primitive (directly executable actions) or compound (abstract tasks that decompose into subtasks via methods).
A method says: "To accomplish task T, if condition C holds, decompose into subtasks A, B, C."
Planning in HTN is top down: start with the top level task, select a method, decompose, repeat until only primitives remain.

Example HTN:

HTNs are extremely authorable, designers can express exactly how a task should be broken down and in what order. This makes the AI's behavior predictable and easy to tune. The tradeoff is that the designer must anticipate and encode all decomposition strategies. Novel situations not covered by any method cause the planner to fail.

GOAP, by contrast, derives plans from first principles (the action graph), so it can find novel sequences, but this makes behavior harder to predict and harder for designers to control precisely.

When to use which:

In practice, many studios combine the two: HTN for high level strategic structure, GOAP or simpler planners for tactical execution.

GOAP vs. Behavior Trees.

You know behavior trees from L06. The comparison:

Behavior trees encode control flow explicitly. A designer draws the tree, and the AI does exactly what the tree says, in the order specified. Adding a new behavior means finding the right place in the tree and grafting it in. Emergent behavior from unexpected combinations rarely happens. Trees are highly readable, debuggable, and predictable, a huge advantage for content production and QA.

GOAP encodes actions independently and lets the planner combine them. A designer adds an action with its preconditions and effects, and the planner automatically uses it wherever it fits. Emergent combinations happen without extra design work. But debugging "why did the AI plan that sequence?" requires understanding the planner's search, which is less visual than a tree.

Flexibility vs. authorability:
BT: high authorability, low flexibility. The designer is always in full control. Novel situations require explicit new branches.
GOAP: high flexibility, lower authorability. Novel plans emerge, but the designer loses fine grained control over exactly what sequence is chosen.

For a narrative game with scripted encounters, a BT is easier to ship correctly. For an emergent gameplay sandbox with many interacting systems, GOAP or a hybrid approach handles complexity better.

Plan Ahead vs. React Tradeoff.

Planning implies committing to a sequence of future actions. This is powerful but carries risk:
The world may change mid plan, invalidating assumptions.
Plans can be stale if replanning is infrequent.
A committed plan may prevent the agent from reacting to immediate threats.

Pure reactive systems (BT, FSM) have the opposite profile: always up to date, but no multi step reasoning.

Production AI often mixes both: a reactive layer handles immediate threats (getting shot, obstacle avoidance) and can interrupt or suspend the plan, while the planning layer handles tactical goal seeking. The reactive layer operates at high frequency (every frame or every few frames); the planning layer fires when needed (goal change, plan failure, periodic replan timer).

The Workflow (copy this).

Follow these steps to design and implement a GOAP system from scratch:
Identify the world state facts. List every condition that matters for agent decision making. Start with booleans. Aim for fewer than 20 facts initially. Name them clearly: has weapon, enemy visible, in cover, alarm active.
Define goals. Write out 2, 5 goals with their target fact values and a priority or relevance condition. Example: goal KillEnemy (target, active when: ).
Define actions. For each action the agent can take, write:
Name
Preconditions (facts that must be true)
Effects (facts changed when complete)
Cost (start with 1 for uniform cost, tune later)
Choose a planner algorithm. Implement regressive A for production. For prototyping, a simple forward BFS works fine. The planner takes and returns an ordered list of actions.
Implement action execution. Each action is a coroutine or state that runs until complete (success or failure). On completion, update the world state with the action's effects.
Implement a replan trigger. At minimum: replan when an action's preconditions fail at execution time. Optionally: replan on a timer (every 0.5, 2 seconds) and on goal change.
Add a goal selector. A priority list or utility scorer (from L07) picks the active goal each planning cycle.
Tune costs. Run the agent in a scenario and observe which plans emerge. If an undesired plan is chosen, raise the cost of the actions in it or lower the cost of the preferred actions.
Add a reactive interrupt layer. Identify behaviors that must fire immediately regardless of the current plan (taking damage, spotting an immediate threat). Implement these outside the planner as an interrupt that suspends or cancels the current plan.
Profile the planner. Measure planner call time in worst case scenarios. If it exceeds your frame budget, consider: reducing the number of facts, limiting the action set per goal, using iterative deepening instead of full A, or moving planning to a background thread.

Produce the Artifact.

Work through this by hand, do not skip to code. Hand tracing is how you internalize the planner's logic.

Step 1: Define the scenario.

An enemy soldier needs to eliminate a target that is behind a locked door. The initial world state is:

Goal:

Step 2: Define five actions.

Write these out before reading the trace. Then compare.

Total cost of the only valid plan: 1 + 2 + 2 + 1 + 1 = 7.

Step 3: Hand trace the regressive planner.

Start from the goal: we need.

Node 0, Unsatisfied:
Which actions have as an effect? Action E: ShootTarget.
Apply E backward: replace with E's preconditions.
Partial plan so far, cost so far: 1.

Node 1, Unsatisfied:
Check current state: (unsatisfied), (unsatisfied), (unsatisfied).
Three unsatisfied conditions. Heuristic h = 3.

The planner can resolve any of the three. It picks the one that A deems cheapest to resolve. Let's resolve them in turn (in a real planner, all branches are explored; here we'll follow the optimal path).

Resolve: Action A (PickUpWeapon) has this effect. Precondition: (already true in initial state, no new unsatisfied conditions added). Cost of A = 1. Apply A backward. is now resolved.

Partial plan, cumulative cost: 2.
Remaining unsatisfied.

Resolve: Action B (FindAmmo) has this effect. Precondition: (already true in initial state). Cost of B = 2.
Apply B backward. resolved.

Partial plan, cumulative cost: 4.
Remaining unsatisfied.

Resolve: Action C (UnlockDoor) has this effect. Preconditions. In initial state: (unsatisfied!), (satisfied). So applying C backward adds as a new unsatisfied condition.

Partial plan, cumulative cost: 5.
Remaining unsatisfied.

Resolve: Action D (GrabKey) has this effect. Precondition: (already true in initial state). Cost of D = 2.
Apply D backward. resolved.

Partial plan, cumulative cost: 7.
Remaining unsatisfied: none.

The backward chain is complete. Reverse the plan (since we built it backward):

Final plan:

Note that the planner found the only valid plan, not because we guided it, but because preconditions and effects formed a forced chain. If we had added a cheaper alternative (say, a BreakDoor action that doesn't need the key), the planner would prefer whichever total cost path is lower.

Step 4: Contrast GOAP with HTN and BT.

Write out this comparison as your self check. Fill in the blanks from your own understanding before reading mine.

GOAP:
The designer specifies what each action does, not when or in what order.
The planner discovers the sequence automatically.
Adding a new action (say, BreakWindow with precondition and effect ) automatically integrates into existing plans, no tree to update.
Flexibility: high. You can get emergent sequences no designer anticipated.
Authorability: lower. Hard to guarantee "the agent always flanks before shooting."

HTN:
The designer explicitly specifies decomposition methods: "To kill target: if door locked, use GrabKey then UnlockDoor then ShootTarget; else ShootTarget."
Adding a new approach means adding a new method. The designer is always in the loop.
Flexibility: lower. Only planned sequences the designer encoded are possible.
Authorability: high. Narratively scripted behaviors are easy.

Behavior Tree:
The designer draws a tree of nodes, explicitly ordering every choice and sequence.
Multi step behaviors like "grab key, unlock door, shoot" require an explicit Sequence node.
Flexibility: lowest of the three for novel combinations.
Authorability: highest. Artists and designers can read and edit the tree in a visual editor.
Predictability: highest. QA knows exactly what the tree will do in any state.

Summary: If you want emergent emergent feeling tactical AI with modest authoring budget, GOAP wins. If you want a large, narrative driven game where designers control moment to moment behavior with precision, BTs win. HTN sits in between, giving structure without pure reaction.

Pitfalls.
Too many world state facts.
Every fact added roughly doubles the potential state space. A planner with 50 boolean facts can be milliseconds in the typical case but catastrophically slow in edge cases.
Fix: Keep world state to the minimum set of facts that your actions actually read or write. Facts that no action uses are noise.
Circular action dependencies.
If Action A's effect satisfies Action B's precondition and Action B's effect satisfies Action A's precondition, the planner can loop forever (in forward search) or create infinite backward chains.
Fix: In regressive planning, track visited states (or visited pairs) and refuse to revisit them. In forward search, track visited states with a closed set, as in standard A.
Forgetting to replan on world state change.
The agent commits to a plan, the world changes (enemy moves, door gets blown open), but the agent keeps executing the stale plan.
Fix: Before each action execution, validate that the action's preconditions still hold in the current world state. If not, trigger a replan immediately.
Action effects not matching what the action actually does.
The planner assumes FindAmmo sets. If the action code fails silently (no ammo found), the world state says but the agent has no ammo.
Fix: Actions must communicate success or failure back to the planner. On failure, replan from the real current state, do not blindly apply effects.
Using GOAP for simple, predictable, scripted encounters.
A designer carefully authors a cutscene adjacent combat encounter. GOAP generates a surprising plan that breaks the pacing.
Fix: For authored scripted sequences, use a behavior tree or FSM. GOAP is for open ended emergent scenarios. Mixing them, BT for scripted, GOAP for free roam, is common and correct.
Ignoring action duration and interruptibility.
The planner reasons in terms of completed actions. A RunToPosition action might take 3 seconds. If the world changes at second 1, the agent is stuck mid action.
Fix: All actions must be interruptible. Define an Abort path for each action. The execution layer monitors replan triggers and can abort the current action, replan, and start fresh.
Tuning cost without measuring.
Designers raise and lower action costs intuitively, without observing actual planner output. The AI behaves unexpectedly.
Fix: Log every plan the planner generates, including total cost, during development. Build a debug display that shows the current plan in editor. Tune costs against observed plans, not intuition alone.
Planning too frequently.
Calling the planner every frame on dozens of agents causes frame rate spikes.
Fix: Replan only on triggers (goal change, action failure) plus a periodic timer (e.g., every 1, 2 seconds per agent, staggered so not all agents plan on the same frame). For large agent counts, use a background thread or thread pool.

Terms Used.
World state, a flat record of key value facts describing the agent's current situation, used as the input and output of the planner.
Fact, a single key value entry in the world state (e.g., ). Usually boolean in basic GOAP.
Precondition, a world state fact (or set of facts) that must be true for an action to be applicable.
Effect, a world state change that an action applies when it completes successfully.
Goal, a desired world state or subset thereof that the planner is trying to achieve.
Action cost, a numeric value representing how expensive or undesirable an action is; the planner minimizes total plan cost.
Plan, an ordered sequence of actions that, when executed from the current world state, is expected to achieve the goal.
Planner, the search algorithm (typically A ) that finds the optimal plan given a world state, a goal, and an action set.
Forward search, planning by starting from the current world state and applying action effects to generate successor states, searching toward the goal.
Regressive (backward) planning, planning by starting from the goal and working backward through action effects to preconditions, until the chain reaches the current world state.
State space, the set of all possible world states; the graph the planner searches over.
Admissible heuristic, a heuristic that never overestimates the true remaining cost; guarantees A finds the optimal plan.
Replanning, discarding the current plan and running the planner again from a new world state, triggered by world changes or action failures.
GOAP (Goal Oriented Action Planning), an AI architecture where agents select actions by planning over preconditions and effects to satisfy a goal, originally described by Jeff Orkin for F.E.A.R.
HTN (Hierarchical Task Network), a planning approach using top down task decomposition via compound tasks and methods, giving designers explicit control over plan structure.
Compound task, an HTN task that decomposes into subtasks via methods; not directly executable.
Primitive task, an HTN task that maps directly to an executable action.
Method, an HTN rule specifying how to decompose a compound task into subtasks under a given condition.
Reactive layer, a high frequency behavioral system that handles immediate threats or interrupts, operating alongside and above the planning layer.
Blackboard, a shared data structure (from L07) that multiple agents can read and write, enabling indirect coordination.
Action interruptibility, the ability to abort an in progress action, necessary for safe replanning mid execution.

Going Deeper.

Before moving to L09, practice these:
Implement a minimal GOAP planner in your language of choice. Start with forward BFS (no cost), then upgrade to A with a count of unsatisfied conditions heuristic. Test it on the five action scenario from this lesson.
Extend the scenario: add a BreakDoor action (precondition, effect, cost 4) and hand trace which plan the planner now prefers. Vary costs and observe how the preferred plan changes.
Read Jeff Orkin's GDC 2006 paper "Three States and a Plan: The A.I. of F.E.A.R.", it is publicly available and the primary source for practical GOAP. Pay attention to how Orkin handles locomotion as GOAP actions and squad coordination via shared world state.
Compare your GOAP implementation against a hand authored behavior tree for the same scenario. Count the number of nodes in the BT required to cover the same behaviors your five GOAP actions produce. This makes the authoring tradeoff concrete.
Research HTN implementations. The and NPBehave libraries for Unity expose BT based systems; SHOP2 is a classical HTN planner from academic AI. Understanding the difference between "task decomposition" and "state space search" is the key conceptual divide.

Bridging to L09:

Notice what GOAP assumes: the world state is always accurate. The planner trusts that is true when it says so, that actually means the door is closed, and that reflects reality.

But in a real game, agents don't have omniscient knowledge. They have sensors, line of sight raycasts, hearing radii, memory of last seen positions. They can be deceived. They forget. They make decisions based on beliefs about the world, not the world itself.

L09, Perception, Memory, and Coordination, digs into exactly this: how agents gather information, how they remember what they've seen, how beliefs go stale, and how multiple agents share knowledge to act as a coordinated team. The world state you've been treating as given in this lesson is built from the systems you'll design in the next one, making the planner only as good as the perception layer that feeds it.


Part 13. Perception Memory Coordination.

L09, Senses, Memory, and Squads: Knowledge Driven AI.
AI that knows what it knows: the moment your agents reason about incomplete, decaying information instead of omniscient truth, they stop feeling like puppets and start feeling like opponents.

Tier: Expert Lesson handle: Design a sensing plus memory system that makes a guard search your last known position after losing sight of you, use an influence map or environment query to pick cover, and explain how a squad coordinates flanking without a single central 'brain'.

Intuition.

Picture a detective who has just lost the suspect in a crowd. The detective does not freeze. She does not teleport to the correct alleyway. She reasons: I last saw him heading east near the market stall. He is probably still within two blocks. The loading dock is a likely hiding spot. She acts on her best model of the world, not on ground truth.

That is exactly what a perception and memory system does for a game AI agent. The agent does not see the game state. It sees stimuli, light, sound, footsteps, a muzzle flash, and builds a private, fallible, time stamped model of reality. When the stimuli stop, the model decays. The agent acts on its stale belief until new evidence updates it.

This single insight separates "AI that reads from a global position array" from "AI that feels like a thinking adversary." An omniscient guard who always knows your position is frustrating. A guard who searches your last known position, nearly catches you behind the crate, then calls his partner to cover the exit, that guard is memorable.

The second half of this lesson widens the lens to squads. A squad of guards is not one big brain. Each guard has its own senses and its own beliefs. But they share knowledge through communication, through a shared blackboard, and through environmental cues. Coordination emerges from local rules, not from a central scheduler issuing orders. Understanding how that works, and when to break the rule and add a thin layer of central authority, is the craft at this rung.

What's Actually Happening.

Perception Is a Pipeline, Not a Boolean.

The naive implementation: every frame, check. If true, agent knows everything.

The reality grounded implementation is a pipeline with four stages.

Stage 1, Stimulus detection. The world generates stimuli: visual (a moving shape, a light source), auditory (a gunshot, a footstep, a door slam), tactile (a tripwire, a collision). Each stimulus has a position, an intensity, and a type. The agent does not sample the entire world; the world pushes stimuli to agents who are in range of them.

Stage 2, Filtering (can I actually perceive this?). Before a stimulus registers, the agent runs eligibility tests. For vision: is the target within the cone angle? Is the line of sight raycast unobstructed? Is the target illuminated enough? For sound: is the distance within hearing range given the stimulus intensity? Is there a wall blocking the path? These tests are cheap geometry; do them before any memory writes.

Stage 3, Attention and attention limits. Real perception has a capacity limit. A guard distracted by a noise may not notice motion on his periphery. Games usually simplify this to a priority queue: the most salient stimulus of each type wins. But more sophisticated systems model a "focus" target that suppresses peripheral stimuli, which makes feints and distractions mechanically meaningful.

Stage 4, Updating the belief model. A stimulus that passes all filters updates the agent's knowledge representation. This is where memory lives.

Vision Cones and Line of Sight Raycasts.

A vision cone is defined by three parameters: range (how far), horizontal angle (how wide), and optionally a vertical angle (for 3D environments with elevation). A target passes the cone test if its position is within range meters and the angle between the agent's forward vector and the vector to the target is less than half angle.

The raycast is the expensive part. On large maps with many agents, you will not run this every frame for every agent target pair. Common optimizations:
Staggered updates. Run perception checks on a fixed interval (every 100, 200 ms) rather than every frame. Humans cannot react faster than 150, 200 ms anyway; your AI should not either.
Spatial partitioning pre filter. Only raycast against targets within the cone's bounding sphere. A broad phase check (using the game's octree or grid) eliminates most pairs before any geometry query.
Importance scaling. The player always gets full rate perception checks. Distant guards doing the same against each other can run at lower frequency.

For 2D top down games, the line of sight check can be a 2D segment vs wall intersection test rather than a full 3D raycast. Some developers pre bake a visibility polygon per navmesh cell to amortize cost, the guard's current cell tells you its visibility polygon, and you only raycast for targets on the polygon's boundary.

Hearing and Stimulus Events.

Sound perception inverts the direction of the pipeline. Instead of the guard polling the world, sound events are broadcast by sources and received by listeners.

A footstep event might look like:

The game's acoustic system computes which agents are within hearing range (intensity no max hearing distance), optionally subtracting for walls (a rough occlusion factor, rarely full wave simulation). Each eligible agent receives the stimulus and can respond.

A gunshot might alert everyone within 50 meters. A crouched footstep on carpet might alert no one. The designer tunes these numbers; the system is the same.

The key engineering point: sound events should be registered into the same memory system as visual perceptions. A guard who hears a noise should store "I heard something at position X at time T" in exactly the same structure as "I saw the player at position X at time T." The downstream behavior, searching, alerting, transitioning alert state, does not need to care whether the stimulus was visual or auditory.

Sensory Memory and Last Known Position.

This is the heart of the lesson. A sensory memory is a data structure that records what the agent perceived, where, when, and with what confidence. It is the bridge between raw stimuli and behavior.

A minimal memory record:

The confidence value decays over time. While the agent has line of sight, confidence is 1.0 and position is updated every perception tick. The moment line of sight breaks, the position freezes at the last confirmed location and confidence begins decaying, perhaps halving every three seconds. When confidence drops to zero, the memory is discarded (or archived as a cold record).

Last known position (LKP) is the value of last known position at the moment sight broke. This is what the guard walks to when searching. It is not where you are, it is where the guard last knew you to be. If you sprinted around a corner while he was blinking, the LKP will be the last position before the corner, not your actual current position. That gap is where the player's agency lives.

Some systems augment LKP with a predicted position: extrapolate the last known velocity forward by elapsed time, capped to a reasonable distance. A sprinting player disappearing around a corner might cause the guard to search not the corner itself but a point 10 meters past it. This makes guards feel smarter, but it can also feel unfair if overdone. Tune the prediction horizon to match the tone of your game.

Knowledge Representation and Belief State.

A single PerceivedTarget record is personal knowledge. But agents often need richer world models. Three common approaches, in increasing sophistication:

Flat belief dictionaries. Each agent maintains a dictionary keyed by entity, containing the latest memory record. Lookup is O(1), updates are simple, and it works fine for small squads with a handful of tracked entities. The downside: no structure to reason about uncertainty or relationships.

Hierarchical knowledge bases. Some games give agents a belief state that includes not just "where is the player" but "is the player armed," "is the player in cover," "was there a recent gunshot," "how many hostiles are in the building." These facts are represented as typed predicates, exactly the same format used by GOAP from L08. A planner can then query the knowledge base when selecting a goal or action. The sensing pipeline writes facts; the planner reads them. This is a clean separation.

Probabilistic maps. For stealth games, some studios model a probability distribution over the target's location rather than a point estimate. Instead of "last known position = (42, 0, 17)," the guard carries a 2D grid of probabilities that represents "how likely is it that the target is in each cell." Hearing a noise spikes probability around the noise's origin. Time passing diffuses the distribution (the target could have moved). Visual confirmation collapses it back to a delta. This makes searching behavior feel genuinely intelligent, the guard prioritizes cells with high probability. The cost is higher memory and query complexity; it suits projects with a dedicated search/stealth simulation as a core mechanic, not background NPC behavior.

For most games, the flat belief dictionary or hierarchical knowledge base is the right call. Probabilistic maps are powerful but expensive to tune and debug.

Shared Blackboards.

A blackboard is a shared mutable data structure that multiple agents can read from and write to. Think of it as a corkboard in a police station: any detective can pin a note ("suspect spotted at 3rd and Main, 14:32"), and any other detective can read it.

In practice, a squad blackboard might store:
The last known position of each hostile, tagged with which agent reported it and when
The current alert level of the squad
Which cells of the map have been searched recently
Role assignments ("Agent A is suppressing, Agent B is flanking")
A priority queue of tasks for unoccupied agents

The blackboard is not a brain. It does not issue orders. It is a communication medium. Each agent reads from it, makes its own decisions based on its own behavior tree or planner, and optionally writes back.

The critical design rule for blackboards: writes must be tagged with a timestamp and a source. An agent reading a LKP from the blackboard should know it was reported 4 seconds ago by Agent 3, not freshly confirmed. Stale blackboard data should be treated with lower confidence than fresh personal perception.

Unity's DOTS/ECS crowd agent approaches and Unreal's EQS + Behavior Tree combo both encourage blackboard style shared state, though Unreal's Behavior Tree blackboard is per agent by default, squads need an additional shared structure (often a UObject or component on a squad manager actor) to share state across the tree.

Influence Maps.

An influence map is a spatial data structure, typically a 2D grid overlaid on the world, where each cell stores a scalar value representing some quantity of interest. You can have an influence map for:
Threat level: how dangerous is each cell? High near enemies, low in covered areas.
Ally presence: how many friendly units are in or near each cell?
Noise level: how recently was there a loud event near each cell?
Exploration coverage: how recently was this cell searched?

Influence propagates across the grid using a diffusion or falloff kernel. A single hostile presence at cell (10, 10) might spread threat influence to neighbors with a Gaussian falloff over a 5 cell radius. Sum together multiple sources and you get a continuous heat map of the tactical situation.

Computing influence maps from scratch each frame is expensive. Production implementations use one or more of:
Incremental updates: only recompute cells near changed sources.
Coarse grids: the influence map runs at a lower resolution than the navmesh (one cell per 4 no 4 meters rather than per 1 no 1).
Separate update frequency: update influence maps every 250, 500 ms, not every frame.

Reading from influence maps is where the value shows up in behavior. An agent choosing where to move can sample the threat map and the ally presence map, combine them with a tactical goal ("I want low threat and no ally crowding"), and walk to the cell with the best combined score. This is cheap, spatial, and produces naturally distributed positioning without any explicit coordination.

Environment Query System (EQS) and Spatial Queries.

Influence maps are excellent for continuous scalar fields, but sometimes you need to ask more complex spatial questions: "Find me a valid cover point within 20 meters that has line of sight to the threat and blocks line of sight from the player."

This class of query is what Unreal Engine's Environment Query System (EQS) formalizes, though the concept exists in every engine under different names. The pattern is:
Generate candidates. Sample a set of points, navmesh nodes, cover nodes, pre baked cover spots, or a grid of positions within a radius.
Filter candidates. Eliminate candidates that fail hard requirements (not reachable, occupied by another agent, inside a no go zone).
Score candidates. For each surviving candidate, compute a weighted sum of scores: distance to agent, line of sight to threat, exposure to player, distance to ally, etc.
Select. Return the highest scoring candidate, or sample stochastically from the top N to add variation.

The result is a spatial decision that feels contextual and smart. The guard does not just run to cover; she runs to the best cover given her tactical situation. The same query system can answer "where should I flank from," "where is the best sniping position," "where should I patrol next."

Cover selection specifically: cover spots are often pre authored in the level (designers place cover nodes on walls, pillars, barriers) or auto detected at runtime (scan navmesh edges for geometry transitions that indicate a low wall or corner). Each cover node stores metadata: which directions it blocks, whether it allows peek left/peek right, its capacity (how many agents can use it simultaneously). An EQS query for cover filters to nodes that block line of sight from the threat, scores by distance and exposure, and checks capacity.

Auto detected cover is more robust for procedural levels; pre authored cover is more reliable in bespoke levels where designers know the intended sightlines. Most shipped games use pre authored cover with a runtime fallback query.

Squad Coordination Without a Central Brain.

Here is where the lesson goes from "smart individual" to "smart group." The wrong mental model: a squad commander issues commands ("you, go left; you, cover; you, suppress"). The right mental model: each agent pursues a local role given shared information, and cooperation emerges.

Decentralized coordination relies on three mechanisms:

1. Shared knowledge (the blackboard). When one agent spots the player, it writes the sighting to the squad blackboard. Every other agent reads the updated LKP and can immediately incorporate it into its planning. No radio call modeled explicitly, the shared data structure does the work. If your game wants explicit radio callouts (for audio and feel), fire those as side effects of the blackboard write.

2. Role assignment via claiming. Instead of a commander assigning roles, each agent tries to claim a role from a priority list. The blackboard tracks which roles are filled. When a suppressor role is empty, any unclaimed agent checks whether it is the best candidate (by distance to cover, current health, weapon type) and claims it. When the suppressor is killed, the role opens up and another agent claims it next tick. This is inherently resilient, no commander to kill, no single point of failure.

Role claiming works well for simple role sets (suppressor, flanker, medic, scout). For complex tactical plans with ordering dependencies ("A must suppress before B can advance"), you need a thin coordination layer, see below.

3. Spatial separation via influence maps. Even without explicit coordination, agents naturally spread out if each agent penalizes positions already occupied by allies. The ally presence influence map creates implicit repulsion. Two agents will not stack on the same cover node because each scores that node lower when it is already occupied. Flanking emerges because each agent independently seeks an angle on the target that is not already covered by another ally.

When to Add a Thin Central Layer.

Decentralized coordination is robust and scales, but it has limits. Complex maneuvers, coordinated breaches, synchronized flanks with specific timing, escort missions, require some sequencing. The minimal approach: a squad director that is not a full commander but a lightweight state machine governing squad level phase transitions.

The director does not micromanage agents. It changes the squad phase, which each agent reads from the blackboard and uses to modulate its own goal selection. An agent in SUPPRESS phase picks a suppression behavior. An agent in ASSAULT phase picks an advance behavior. The director is a phase clock, not a puppet master.

This thin central layer gives you sequencing and timing without the fragility of a full top down controller. It is the "command intent" model from military doctrine: the commander sets the objective and timing; each soldier uses their own judgment to execute within that intent.

Alert States as a Perception Aggregator.

A practical detail that ties everything together: alert states are the high level summary of an agent's belief about the threat situation. Common three tier model:
Unaware / Green: no stimulus registered. Normal patrol behavior.
Suspicious / Yellow: stimulus detected but unconfirmed (a noise, a shadow). Investigation behavior, head toward the stimulus, increase perception sensitivity.
Alert / Red: threat confirmed visually. Combat or high urgency response behavior.

Transitioning between states requires evidence accumulation, not instant snap. A single noise does not push to Red; it pushes to Yellow. Visual confirmation within a time window pushes to Red. This prevents flickering and makes the AI feel more deliberate.

Alert states are per agent but contagious. When an agent writes Red to the blackboard, neighboring agents can raise their own state in response, the classic "alarm has been raised" propagation. The radius and speed of propagation is a game design dial: tight and slow for stealth games, wide and fast for action games.

A single noise nudges the agent to Yellow, not Red, only accumulated or confirmed evidence pushes it the rest of the way.

The Workflow (copy this).

Use this procedure whenever you are designing or building a perception and coordination system.
Define your stimuli. List every type of sensory event your game will produce: visual, auditory, tactile, etc. Give each a position, intensity, and type. Decide whether stimuli are polled (agent asks each frame) or pushed (event broadcast to nearby agents). For most games, push is cleaner.
Build the filtering pipeline per sense. For vision: cone angle + range + raycast + optional luminance. For hearing: range no intensity + optional occlusion. Write a function that is testable in isolation.
Design the memory record. At minimum: entity, last known position, last perception time, confidence, stimulus type. Decide on your confidence decay curve, linear, exponential, step function at fixed intervals.
Wire perception to belief state. On each perception tick, update the relevant memory record. On each update tick, decay confidence for all records not currently perceived. Discard records whose confidence falls below a threshold.
Implement LKP behavior. When an agent loses sight of a target, fire a "target lost" event. The agent transitions to a search goal, using the LKP from its memory record as the search destination. Add optional LKP extrapolation if your game wants predictive searching.
Set up the squad blackboard. Create a shared data structure accessible to all squad members. Define write operations (report sighting, claim role, mark cell searched) and their timestamp semantics. Wire each agent's perception output to blackboard writes.
Build your spatial query. Enumerate what questions your AI needs to answer spatially: "best cover," "best flank position," "best search waypoint." For each: define candidate generation, filters, and scoring weights. Test by visualizing candidates and scores in your editor.
Implement role claiming. Define your role set. Each agent, each tick, checks if its current role is still valid and whether a better role is available. Roles are registered on the blackboard to prevent duplicates.
Add the squad director (if needed). If your squad needs sequenced phases, implement a thin phase state machine on a squad level object. It reads the blackboard and writes a phase value that agents use to modulate their goal selection.
Tune with debug visualization. Draw vision cones, raycast hits/misses, confidence values, blackboard entries, influence map heat, and EQS candidate scores in your editor's debug overlay. You cannot tune what you cannot see.

Produce the Artifact.

Walk through each component to convince yourself you could build this system.

Part 1, The sensing to LKP pipeline.

Sketch the PerceivedTarget struct you would use for your guard. It should include at minimum: entity reference, last known position (a Vector3 or Vector2), last seen timestamp (a float), and current confidence (a float between 0 and 1).

Describe in plain language how the confidence value changes each second: while the guard has clear line of sight, confidence is held at 1.0. The moment line of sight breaks, confidence decays by some amount per second (choose a value, 0.15 per second works for a 7 second search window). When confidence reaches 0.0, the memory expires.

Describe the guard's alert state machine: Green (unaware, patrol), Yellow (suspicious, heard something), Red (confirmed sighting). Explain which transitions require accumulated evidence versus immediate response.

Part 2, The search behavior.

When the guard loses visual contact (confidence just dropped below 1.0 from a 1.0 state), it transitions to a "search" goal. Describe what the guard does: move to the LKP stored in the memory record. On arrival, if the target is not re sighted, choose a search pattern, sweep a radius around the LKP using pre baked waypoints or a navmesh scatter. If confidence reaches zero mid search, the guard may de escalate to Yellow and then Green, returning to patrol with raised alertness for a cool down period.

If your game includes LKP extrapolation, describe how you compute the predicted position: take the last known velocity vector at the moment of LKP, multiply by elapsed time (capped at a maximum of 3, 5 seconds of extrapolation to prevent absurd predictions), and use that predicted position as the search destination instead of the raw LKP.

Part 3, Cover selection via spatial query.

Describe the cover query your guard runs when entering combat or search. Candidates: all cover nodes within 25 meters. Filters: must be reachable on the navmesh, must provide line of sight blocking from the threat direction, must not be occupied by another guard (check the blackboard). Scoring: lower score for cover close to the threat (unless the guard is aggressive, tune this per role), higher score for cover that allows a peek angle toward the threat, lower score for cover already chosen by another guard. The guard moves to the top scoring valid candidate.

If you do not have pre authored cover nodes: describe how you would generate candidates dynamically. Sample a ring of navmesh positions at 10, 20 meters from the guard, test each for "is there solid geometry within 1 meter that could provide cover," score by threat exposure.

Alternatively, describe an influence map approach: maintain a threat influence grid updated when hostiles move. The guard samples the grid and moves toward low threat cells that still allow sightlines to the target.

Part 4, Squad coordination without a central brain.

Describe a three guard squad responding to a player sighting. Guard A has line of sight and writes the player's position to the blackboard. Guards B and C read the blackboard. Each guard evaluates the available roles: suppressor (stay at current position, maintain fire to pin the player), flanker left, flanker right. Guard A, already in position with line of sight, claims suppressor. Guards B and C, not yet in position, evaluate flanker left and flanker right. B is closer to the left corridor and claims flanker left; C claims flanker right.

Each guard now independently navigates toward its role's objective using EQS: B finds a flank position to the player's left with good sightlines and low exposure; C does the same on the right. Guard A continues to suppress from its position using the LKP on the blackboard. No single guard directed the others. The coordination emerged from shared information (the blackboard LKP and role registry) and independent decision making.

Describe how this is robust: if Guard B is shot mid flank, the flanker left role is released on the blackboard. Guard C could switch if Guard A can cover both arcs; or the squad transitions to a two guard suppress and advance. The system degrades gracefully.

Pitfalls.
Omniscient AI disguised as perception. You add a vision cone check, but you still read the player's position directly when calculating pathfinding or deciding whether to alert. The cone check is decorative; the AI cheats underneath.
Fix: The only position the agent can use in any decision is the position stored in its memory record. If the memory record is empty or expired, the agent does not know where the player is, period. Enforce this by making the player's actual transform inaccessible to AI code except through the perception pipeline.
LKP never expiring. You store LKP on sight break but never decay or discard it. Guards search forever, across the entire map, which feels like cheating.
Fix: Implement confidence decay. When confidence hits zero, the guard transitions out of search to a "lost target" state and eventually resumes patrol. The LKP record is archived or discarded.
All guards alert instantly when one spots the player. One guard fires a raycast and the entire squad flips to combat mode simultaneously, with no propagation delay or range limit.
Fix: Alert propagation from blackboard reads should be gated on each agent's own alert state and a communication range. A guard who is out of radio range, or who is already at Red from a different cause, does not instantly inherit another guard's sighting. Add a short latency (0.5, 1.5 seconds) to simulate communication.
Cover selection ignoring capacity. Multiple guards pile into the same cover node because each independently selected it as best.
Fix: Cover nodes carry a maximum occupant count. When a guard claims a node, it registers on the blackboard. Other guards' EQS queries filter out fully occupied nodes. Guard claiming must be ordered to prevent race conditions, last writer wins is usually sufficient for frame rate ticking.
Influence maps updated every frame. A 200 no 200 influence map updated at 60 Hz with Gaussian diffusion is a significant CPU cost, especially with many sources.
Fix: Update influence maps on a fixed interval (every 200, 500 ms) via a time sliced job. Use a coarser grid than your navmesh. Consider splitting into separate maps per concern (threat, ally, search coverage) updated at different frequencies based on how rapidly they change.
EQS candidates not filtered before scoring. You generate 500 candidate positions and score all of them, including unreachable ones behind walls and occupied nodes.
Fix: Apply hard filters first (reachability, occupancy, basic geometry checks) to eliminate candidates before scoring. Scoring should only run on a small surviving set. Pre filter to a radius, not the whole map.
Squad director over centralizing. The director starts making per agent decisions ("Agent 2, move to position X") instead of setting phase. You end up with a fragile central AI that breaks whenever individual agents fail.
Fix: The director's only outputs are squad phase value and high level intent written to the blackboard. Individual agents always retain autonomy over their specific position, path, and micro decisions. "Flank the player" is a valid director intent; "go to (42, 0, 17) and crouch behind the third crate" is not.
No debug visualization. You cannot see what each agent believes, what its confidence is, what the influence map looks like, or which EQS candidates were evaluated.
Fix: Invest in debug drawing early. Visualize vision cones, LKP markers, confidence bars, blackboard contents, and EQS scores as in editor overlays. Time spent on debug tools pays off massively in tuning time saved. Every professional AI system you will encounter in production has extensive debug visualization.

Terms Used.
Stimulus: a discrete sensory event in the world, a sound, a light, a vibration, described by position, intensity, type, and optionally source.
Vision cone: the geometric volume within which an agent can potentially see targets, defined by range and angular width (and optionally vertical angle in 3D).
Line of sight raycast: a physics query that traces a ray between two points and reports whether geometry obstructs the path; the definitive test for visual occlusion.
Sensory memory: the per agent data structure storing what entities have been perceived, where, when, and with what confidence.
Last known position (LKP): the spatial position of a target at the moment the agent last had confirmed perception of it; the anchor point for search behavior.
Confidence / belief confidence: a scalar representing how certain the agent is about the current state of a memory record; decays over time without fresh perception.
Predicted position: an extrapolated estimate of where a target has moved since LKP, computed from last known velocity and elapsed time.
Knowledge representation: the data structures and schemas an agent uses to store and reason about beliefs about the world.
Belief state: the full set of facts and uncertainties an agent currently holds about the world; the agent acts on this, not on ground truth.
Alert state: a coarse categorical summary of the agent's perception situation (e.g., unaware / suspicious / alert), used to gate behavior transitions.
Blackboard (shared): a shared mutable data structure accessible to all agents in a group, used as a communication medium for facts, role assignments, and tactical data.
Influence map: a spatial grid where each cell holds a scalar representing some tactical quantity (threat level, ally presence, search coverage); updated incrementally as sources change.
Environment Query System (EQS): a spatial query pattern that generates candidate positions, filters them by hard constraints, scores them by weighted criteria, and returns the best; popularized by Unreal Engine but the concept is engine agnostic.
Cover node: a pre authored or dynamically detected point in the world that provides geometric protection from a threat direction; carries metadata about blocking direction and occupant capacity.
Role assignment: the process by which agents in a squad claim behavioral roles (suppressor, flanker, scout) from a registry, preventing duplicate roles and enabling emergent coordination.
Decentralized coordination: squad behavior that emerges from local agent decisions plus shared information, without a central controller issuing per agent commands.
Squad director: a thin, squad level state machine that manages phase transitions (alert, suppress, assault, search) and broadcasts high level intent to the blackboard; does not micromanage individual agents.
Attention / perceptual salience: the prioritization of stimuli when multiple compete; a highly salient stimulus (muzzle flash) suppresses attention to lower salience ones (distant footstep).
Confidence decay: the process of reducing a memory record's confidence value over time when the percept is not actively refreshed; drives the transition from certain knowledge to search behavior to ignorance.
Probabilistic location map: an advanced representation of target location as a probability distribution over spatial cells, rather than a point estimate; supports richer searching strategies.

Going Deeper.

Practice before the next rung:
Implement a minimal LKP system in your engine. Place a guard and a player. Have the guard track the player in its memory record. When the player steps behind a wall, watch the guard walk to the LKP. Tune the confidence decay curve until the search duration feels fair but not trivial.
Extend it: add a second guard who receives the LKP via a shared blackboard when the first guard spots the player. Verify that the second guard navigates to the right position even when it never had line of sight itself.
Build a five node cover query for your guard. Generate candidates from pre placed cover volumes. Filter for navmesh reachability and threat side occlusion. Score by distance. Watch the guard move to cover in combat. Add a flanker role that scores for exposure in the threat direction and watches the second guard take an aggressive position.
Sketch an influence map, even a hand drawn grid on paper, showing what the threat influence would look like during a combat scenario with two player positions and three guards. Trace how the map would change as the player moves. This mental model is more valuable than any code you could write in an hour.

Reading:
Game AI Pro (volumes 1, 3, freely accessible online) contains dedicated chapters on perception systems, shared blackboards, and influence maps written by practitioners who shipped these systems in AAA titles. The chapters by Eric Maruyama (situational awareness), Kevin Dill (blackboard architecture), and Paul Tozour (influence maps) are especially relevant at this rung.
Study Unreal Engine's behavior tree + blackboard + EQS stack in the documentation and in the ShooterGame sample project. You do not need to use Unreal, understanding how its designers decomposed the problem reveals the reasoning behind those decomposition choices.
Look at F.E.A.R.'s postmortem papers. The game's AI director, squad behavior, and perception system were documented thoroughly by Jeff Orkin and remain a landmark reference for exactly the ideas in this lesson.

Bridging to L10, Designing AI for Fun:

You now understand how to make AI agents that are genuinely knowledgeable, appropriately uncertain, and tactically coordinated. You can make opponents that are formidable and believable on a technical level. But there is a trap at the top of the technical ladder: the AI you can build and the AI that is actually fun to fight are not the same thing.

A guard with perfect perception filtering, realistic confidence decay, flawless cover selection, and textbook squad flanking maneuvers might be technically correct, and completely miserable to play against. She might be too accurate, too coordinated, too relentless. Or she might be impressive in isolation but invisible in the fog of play, where the player never gets to appreciate the flanking maneuver because she never saw it coming.

L10 is about the design layer that sits on top of everything you have built: how do you tune, constrain, handicap, telegraph, and choreograph AI behavior so that it serves the experience rather than optimizing against it? The answer involves deliberate mistakes, readable tells, graduated difficulty, and the principle that the player's feeling of skill always outweighs the AI's measurable competence. Everything from this lesson, the perception cone you can narrow, the confidence you can slow, the cover scoring weights you can adjust, the squad phases you can throttle, becomes a dial to turn in service of that goal.


Part 14. Designing Ai For Fun.

L10, Designing AI for Fun: Difficulty, Believability, and Judgment.
The best AI you will ever ship is the AI the player never notices: it loses gracefully, fights interestingly, and makes the player feel smart.

Tier: Master Lesson handle: Take an enemy that is 'too good' and tune it to be fun, enumerate the levers (telegraphing, reaction delays, accuracy caps, DDA, deliberate mistakes), then choose and justify a full AI architecture for a given game pitch across decisions, movement, and perception.

Intuition.

Imagine you are playing chess against a grandmaster who plays at full strength. You do not feel challenged, you feel erased. The grandmaster finds the theoretically optimal move every time. There is no drama, no moment where you think "I almost had them," no satisfaction in the few exchanges you understand. The game is technically perfect and emotionally hollow.

Now imagine the grandmaster plays at eighty percent. She still plays beautifully, but occasionally develops a piece to a slightly awkward square, occasionally trades when she did not have to, occasionally lets your counterplay breathe for one extra move before crushing it. The game still ends in her favor, but now there are three moments where you saw a fork coming, one moment where you thought you had equalised, and a final blunder by you that explains why you lost. You walk away wanting a rematch.

The grandmaster did not get worse. She got more interesting. That gap between optimal and interesting is the entire subject of this lesson.

Everything in the nine rungs before this one, pathfinding, decision making, perception, memory, coordination, has been about making AI that functions correctly. This rung is about making AI that functions enjoyably. Those are different engineering problems. A perfectly functional AI is often a nightmare to play against, and an AI that plays like a person, hesitating, telegraphing, occasionally fumbling, can be vastly more satisfying even though it is technically weaker.

The mental model to carry through this lesson: your enemy AI is not a simulation of the perfect opponent. It is a performance. Like an actor in a fight scene, it needs to sell the drama, not win the fight.

What's Actually Happening.

Why Optimal AI Stops Being Fun.

A perfectly optimal AI exploits every weakness simultaneously, reacts faster than a human can perceive, and never wastes a resource. Against it, the player experiences a wall, not a fight. The player cannot read the AI, cannot find moments to exploit, and cannot predict what will happen. Prediction and agency are what make games feel fair. When both vanish, frustration arrives.

There is also a cognitive load argument. Players can only track so many threats at once. If the enemy does everything right, flanks, suppresses, uses cover, throws grenades in optimal sequence, the player is overwhelmed not by skill but by information. They feel cheated, not outplayed, because they had no chance to understand what was happening, let alone respond.

The fix is not to make AI dumb. The fix is to make AI legible and paced, to give the player the time and the signal they need to respond, and to give the AI a believable reason for not doing everything at once.

Telegraphing and Tells.

A telegraph is any signal that an attack or action is coming before it lands. In fighting games this is literal: a charge move requires you to hold a direction for a second before the attack comes out. That second is the window. In shooters, an enemy might play a wind up animation before a charge attack. In strategy games, a build order produces visible units that signal the opponent's intent.

Telegraphs serve a double purpose. They give the player a fair play window to respond, and they make the AI feel like a thinking creature with an identifiable signature. A sniper that always sweeps left to right before shooting is readable. A player who discovers that pattern feels clever. The pattern is a designed tell.

Designing tells is craft. Asks yourself:
What is the action?
What is the minimum time a skilled player needs to react to it? That is your telegraph window floor.
What visual, audio, or positional signal communicates the action coming?
Is the tell consistent enough that players can learn it, but not so obvious it is insulting?

In practice, tells are implemented as animation states, audio cues, or explicit "windup" timers that delay the damaging frame of an attack. In Unity you might trigger a "ChargeWindup" animation state and start a coroutine that waits 0.7 seconds before enabling the damage collider. In Unreal you might use a notify in an animation montage to fire the damage event 18 frames in. The exact mechanism varies; the design contract, signal before damage, does not.

Reaction Time and Accuracy Handicaps.

A human aiming a mouse takes between 150ms and 300ms to acquire a moving target, depending on skill level. A bot that runs an AcquireTarget function every frame and immediately snaps to perfect accuracy is perceiving and reacting in one frame, approximately 16ms at 60fps. That is ten to eighteen times faster than a human can possibly respond.

The fix is to insert artificial delay and spread.

Reaction delay is a buffer between the AI noticing a stimulus and acting on it. You store the stimulus in a queue with a timestamp and only act on stimuli older than reactionTime seconds. A value of 0.2s to 0.4s already feels human for most genres. Combat AI designers at studios like Insomniac and Naughty Dog have talked publicly about reaction time being one of the most powerful single levers for difficulty tuning.

Accuracy caps are applied during the aim calculation. Instead of pointing perfectly at the target's center, you add a noise offset, usually sampled from a cone or Gaussian distribution. The cone angle shrinks as difficulty increases. At low difficulty, a 15 degree spread means most shots miss or graze. At high difficulty, a 1 degree spread means near perfect aim. The key is that spread feels random in any individual encounter but averages out to a designed accuracy over a session.

Burst and cooldown patterns are a third lever. An AI that fires three shots and then pauses for 0.8 seconds is much easier to read than one that fires continuously. The pause gives the player a window to advance, duck, or heal. It also makes the AI feel like it has a rhythm, a personality.

These three levers, reaction delay, spread, and burst patterns, are independent and stackable. You can have fast reacting, inaccurate enemies (panicked, spraying) or slow reacting, accurate enemies (snipers waiting for the clean shot). Each combination implies a different creature with a different emotional texture.

Deliberate Mistakes and Artificial Stupidity.

This is the counterintuitive heart of this rung. Great AI designers do not just limit AI capability, they give AI reasons to make interesting mistakes.

The term "artificial stupidity" was popularized by Chris Crawford in the early days of game design. The idea: if an AI is too competent, inject a calculated fumble. The fumble should look like a character choice, not a technical failure.

Examples:
A soldier runs for cover and picks the second best piece of cover because the best piece is "claimed" by a squadmate. This is technically suboptimal but entirely believable and prevents all soldiers from clustering in one spot.
A boss telegraphs a powerful attack, then mid animation glances toward a triggered alarm, a scripted distraction window. Players feel they discovered an exploit; designers built it in.
An AI shopkeeper in an RPG "forgets" to mention a crucial piece of information the first time you talk to him, requiring you to ask again. This is pure narrative fumble, but it makes him feel like a real human who gets flustered.
A racing opponent who is winning pulls slightly off the ideal line in a long straight, giving you a chance to catch up.

The common thread is motivation. The mistake is never unmotivated. The AI has a reason, social, behavioral, perceptual, that the player can infer. Unmotivated mistakes feel like bugs. Motivated mistakes feel like personality.

Implementing this requires you to build small failure modes into your decision architecture. In a utility system, you can introduce "social pressure" or "stress" modifiers that push agents away from the globally optimal choice. In a behavior tree, you can add a low probability branch that fires an alternate behavior. In a GOAP planner, you can increase the cost of the optimal plan by a small random amount occasionally, causing the planner to select the second best plan.

Dynamic Difficulty Adjustment (DDA).

DDA is the practice of measuring how the player is doing in real time and adjusting AI parameters (or world parameters) to push the game toward a target experience. The target is usually "flow", the state where challenge is just barely exceeding current skill.

The simplest form of DDA is death based scaling: if the player dies three times on the same encounter, reduce enemy health by 10%. This is coarse and visible, players who notice it often feel patronized.

Sophisticated DDA is invisible and continuous. The system tracks metrics like:
Time to kill (how fast the player defeats enemies)
Damage taken per minute
Accuracy percentage
Resource usage rates (ammo, health items)
Session length and engagement signals

It then adjusts AI parameters smoothly, not by snapping enemy health down 20%, but by slowly raising accuracy caps, shortening reaction delays, or adding a new enemy variant to the next encounter. The player feels the game getting harder or easier; they do not see a number change.

Resident Evil 4 shipped a DDA system called the "Bottle Rockets" system internally (later documented in postmortems). If the player was struggling, enemies would become slightly less aggressive, items would become slightly more plentiful, and the spawn rate of certain enemy types would drop. The game never announced any of this. Players simply felt the game was well balanced.

Left 4 Dead's "AI Director" is the canonical example of cinematic level DDA. The Director tracks player stress (health, threat density, ammo levels) and makes real time decisions about item spawns, special infected timing, and music intensity. It is not adjusting enemy stats, it is adjusting the dramatic arc of the session. A key design insight: the Director was not trying to kill the players or save them. It was trying to produce tension followed by relief, repeatedly.

DDA design checklist:
Identify the metrics that best represent player experience (not just player performance).
Define your target range for each metric. "Player should die 0 2 times per encounter, and damage taken should be 20 60% of max health."
Choose the adjustment levers that are least perceptible. Prefer accuracy changes over health changes. Prefer spawn timing over enemy count. Prefer item placement over direct handicaps.
Set smoothing windows. Never adjust instantly. Use rolling averages over 3 5 minutes of gameplay.
Cap adjustment magnitudes. DDA should compensate for variance, not replace skill. An expert player should still beat an easy encounter fast even with DDA active.

Rubber Banding.

Rubber banding is DDA applied to competitive racing and kart games. The trailing player gets invisible boosts, items that are more powerful, AI opponents that slow down, and the leading player gets subtle penalties. The intent is to keep races close and dramatic.

Rubber banding is controversial because skilled players who earned their lead feel cheated when they are robbed of it. The design tension is between spectacle (close races are more fun to watch and to experience) and fairness (earned skill should be rewarded).

The best rubber banding systems are asymmetric: they help the trailer more than they hurt the leader. Mario Kart has been analyzed extensively by players and the consensus is that its rubber banding operates mainly through item probability tables (trailers get better items) rather than AI speed handicaps, which makes it feel more legitimate, you are not slowed down, your opponent just got lucky with a blue shell.

For your own systems, prefer positive rubber banding (help the loser) over negative rubber banding (punish the winner). Positive banding feels like luck. Negative banding feels like cheating.

Perceived vs Actual Intelligence.

Here is a principle that separates senior AI designers from junior ones: players judge AI by what they can observe, not by what the AI is actually computing.

An AI that runs A pathfinding and a three node behavior tree can feel smarter than an AI running a full Monte Carlo Tree Search if the simpler AI has better animation, better audio cues, more responsive body language, and more contextually appropriate voice lines.

Conversely, a very sophisticated AI that makes great decisions but does so silently, without any expressible intention, can feel random and stupid even though it is technically playing well.

This is why "smoke and mirrors" has always been an honest tool in game AI. Classic examples:
The alien in Alien: Isolation uses two separate AI systems. One drives the alien's visible behavior (animation, audio, local navigation). A second, invisible "tracker" AI knows where the player is at all times and guides the visible AI toward the player via environmental cues. Players never see the tracker. They see an alien that seems to hunt intelligently. The tracker is the smoke; the visible AI is the mirror.
Halo's Marine AI uses a "bark" system, contextual voice lines that narrate what the marine is doing. "Grenade out!" when throwing a grenade. "I'm pinned!" when suppressed. The barks do not influence behavior; they explain it. Players perceive the marines as aware and communicative. They are; just through audio, not cognition.
Many stealth games show an enemy's "suspicion meter", a visible gauge that fills as you make noise or move. The meter is not the AI's internal state. It is a simplified readout designed to be legible. The actual detection system may be far more complex (cone based, multi layered, time weighted). The meter is communication design.

The lesson: invest in expressibility as much as in intelligence. An AI that communicates clearly what it is doing and why will always feel more alive than one that is smarter but mute.

Designer Intent and Architecture Selection.

By this point in the guide you know several AI architectures: finite state machines, behavior trees, utility systems, GOAP, HTN planners, and (from the conceptual map) the emerging role of learned policies. How do you choose?

The question is not "which is most powerful?" The question is "which gives the designer the control they need for this game's intent?"

Consider four game pitches and the architecture implications:

Pitch A, Horror survival (one monster, long cat and mouse).
Designer intent: the monster should feel unpredictable but never unfair. Players need to learn its behavior well enough to survive. The monster should have moods (searching, stalking, agitated) that blend rather than snap. Architecture recommendation: a layered behavior tree with a top level utility selector choosing between moods, and sub trees handling per mood behavior. Reaction time should be long (0.5s 1.5s) and vary by mood, the monster in "searching" mode is slower to react than in "agitated" mode. Perception should use the layered model from L09: sound propagates, sight is cone based, memory decays slowly. A separate director script raises/lowers global aggression based on player proximity to safe rooms, creating natural tension arcs.

Pitch B, Tactical shooter (squads vs squads, realistic ish).
Designer intent: enemies should use cover intelligently, coordinate suppression and flanks, and communicate intent to the player through visible body language and squad callouts. Architecture recommendation: squad level HTN planner that decomposes mission objectives into tasks (suppress left flank, advance center, grenade that doorway), with individual agents running behavior trees for per agent execution. Reaction delay: 0.2 0.3s at medium difficulty. Accuracy: cone based, narrowing as enemies "settle" into a firing position for more than one second. Coordination via a shared blackboard for cover point ownership and suppression tracking (as covered in L09).

Pitch C, Hack and slash action (player vs many weak enemies + occasional elites).
Designer intent: enemies should create readable, rhythmic combat. Weak enemies telegraph attacks with long wind ups. Elites have distinct move sets players can memorize. The game should never overwhelm the player with simultaneous attacks. Architecture recommendation: a simple behavior tree for grunt enemies is sufficient, the states are few (approach, circle strafe, attack, stagger, flee). The key design work is in the attack scheduling: a global "token system" limits how many enemies can attack simultaneously. Elites get a more complex behavior tree with phase transitions. DDA adjusts token count (more simultaneous attackers = harder) and wind up duration (shorter = harder). No full HTN needed; the tree depth and token system do the coordinating.

Pitch D, Narrative RPG (companion AI + shopkeepers + guards).
Designer intent: characters should feel like people. They should have routines, react to world state, express emotion, and remember past encounters. Architecture recommendation: a utility based schedule system for daily routines (sleep, work, socialize, patrol), with behavior trees for moment to moment interaction. Memory should persist across play sessions (write to a save file). The "deliberate mistake" lever is especially important here: occasionally characters make suboptimal social choices (gossip when they should not, offer trades that favor the player) to feel human. No combat AI needed for most of these agents; the complexity budget goes entirely to social cognition and environmental responsiveness.

Notice the pattern: architecture selection is downstream of designer intent, which is downstream of the experience you are trying to create. There is no universal "best" architecture. There is only the right fit for the specific game's emotional contract with the player.

Authoring and Debug Tooling.

Even the best AI architecture becomes a liability if your designers cannot author behaviors and your engineers cannot debug them. Senior AI engineers invest heavily in tooling because bad tooling means slower iteration and more bugs in production.

Essential tooling for a game AI system:

Behavior visualization in editor. A live view of what state each agent is in, what its current goal is, what its last sensory inputs were. In Unreal Engine, the built in AI debugging overlay  shows behavior tree state, blackboard values, and pathfinding information per agent. Unity lacks a built in equivalent but frameworks like NodeCanvas or Behavior Designer provide this. If you roll your own system, build a GUI debug view early, you will use it every day.

Perception visualization. Draw the sight cones, hearing radii, and current "known threats" overlay on screen during development. Misunderstandings about what the AI can see are responsible for a large fraction of reported AI bugs. Make it impossible to misunderstand by drawing it.

Slow motion and time step control. The ability to step through AI decision making frame by frame is invaluable for debugging reaction timing and combat AI. Some teams implement a custom time scale slider accessible in debug builds.

Behavior authoring tools. Designers should be able to author behavior trees, tune utility curves, and edit blackboard defaults without touching code. Graph based tools (behavior tree editors, utility curve editors with visual previews) dramatically reduce the iteration loop. Build or adopt them before the game goes into content production.

Logging and replay. The ability to capture a session of AI decisions to a log file, then replay it to reproduce a bug, is a huge quality of life improvement for late stage debugging. Even a simple CSV log of can save hours of reproduction effort.

Cheat codes for AI state. Debug commands that force an agent into a specific state, clear its memory, or set its blackboard values let you stress test edge cases in isolation. Build these for your QA team.

AI Performance Budgets and Level of Detail AI.

AI computation is not free. A complex GOAP planner running on 40 simultaneous agents in a dense open world level will stall your frame. Managing AI performance is as important as managing graphics performance.

Time slicing is the foundational technique. Instead of updating every agent every frame, distribute updates across frames. If you have 60 agents and your AI update budget is 1ms per frame, update approximately 4 agents per frame at 60fps, each agent gets an update every 15 frames, which at 60fps means roughly once every 250ms. For most AI, this is imperceptibly infrequent. Agents still animate every frame; only their decision logic is time sliced.

Level of detail AI (LOD AI) applies the same principle as LOD meshes: agents far from the player run simpler, cheaper behavior. A soldier 200 meters away does not need full pathfinding and utility evaluation. He can run a state machine with three states: idle, alerted, patrol. An agent 10 meters away runs the full behavior tree. When the player approaches, the agent seamlessly upgrades to full fidelity. The transition needs to be invisible, usually handled by running the cheaper simulation with state that is consistent with where the full simulation would have left off.

Culling inactive agents. Agents that are not in the player's awareness volume (often called the "simulation bubble") can stop all computation. This requires some care: if an agent in an adjacent room should have noticed a gunshot 30 seconds ago, you need to handle that event even though the agent was culled. One pattern is to process significant events (combat, loud noises) globally and flag off screen agents for re evaluation when the player approaches.

Pathfinding budget control. A is expensive for long paths on large meshes. Maintain a pathfinding request queue sorted by priority (agents near the player, agents in combat get priority). Limit how many path requests resolve per frame. For agents waiting for paths, have them execute a cheaper stand in behavior (hold position, shuffle in place) until their path arrives.

Profiling regularly. AI performance bugs are invisible until they are catastrophic. Profile on your target hardware at least once a week during production. Track: time per AI update tick, peak agent count, average path request latency, time slicing miss rate (how often an agent went too many frames without an update). Budget alerts that fire in your CI when any of these exceed thresholds will catch regressions before they become crises.

The Workflow (copy this).

Use this when you receive the brief: "this enemy feels unfair / overpowered / boring."

Step 1, Observe and measure.
Play the encounter. Record (even just mental notes): what is the enemy doing that feels wrong? Is it too fast? Too accurate? Too coordinated? Does it feel random? Does it feel dumb? Get specific. "The sniper locks on instantly" is actionable. "It feels bad" is not.

Step 2, Map the levers.
Write out every parameter you can adjust. For most combat AI this list looks like:
Reaction delay (ms or seconds)
Accuracy / aim cone (degrees)
Burst count and cooldown duration
Telegraph animation duration (frames or seconds)
Detection threshold in perception system
Simultaneous attack token count
Aggression modifier (DDA controlled)
Move speed, patrol density, respawn rate

Step 3, Isolate the dominant problem.
One or two levers usually explain 80% of the "bad feel." Instant aim lock is a reaction time problem. Enemy stacking in a doorway is a cover ownership problem. Enemy that ignores all distractions is a perception tuning problem. Fix the dominant problem first.

Step 4, Add telegraphs before reducing capability.
Before you lower the enemy's damage or accuracy, try lengthening its telegraph. Often a 0.3 second wind up animation transforms "unfair" into "hard but learnable." This preserves difficulty while adding fairness.

Step 5, Tune in layers.
After telegraphs: add reaction delay if the enemy still feels superhuman. After reaction delay: tune accuracy if it still feels too punishing. After accuracy: add deliberate mistake behaviors if it still feels robotic. Each layer is additive.

Step 6, Play at each difficulty tier.
If your game has difficulty settings, play every tier in the encounter. DDA should keep the floor and ceiling distinct but both within "fun." Low difficulty should feel enabling, not boring. High difficulty should feel demanding, not opaque.

Step 7, Get fresh eyes.
AI feel is subjective and context dependent. Watch someone who is not you play the encounter without coaching. Observe where they look, what surprises them, where they die, where they laugh. Your observations will tell you more than any metric.

Step 8, Document what you shipped.
Write down the final parameter values and the reasoning behind each choice. AI tuning is rarely final, the next feature, the next patch, the next difficulty tier will require revisiting these numbers. Notes written now save hours of archaeology later.

Produce the Artifact.

The lesson handle is: take an enemy that is 'too good' and tune it to be fun, enumerate the levers, then choose and justify a full AI architecture for a given game pitch.

Here is how to produce it. Work through both halves as if you were delivering a design document to a team.

Half One, Tuning the Too Good Enemy.

Take this scenario: you are working on a tactical shooter. You have an enemy sniper archetype. As currently implemented, the sniper:
Acquires the player target in 1 frame ( 16ms)
Fires with perfect accuracy at all ranges
Immediately repositions after firing, never missing cover
Does not telegraph when it is about to fire

The sniper is currently a death sentence. Players hit open ground and die before they can react. Let us tune it.

Enumerate the levers:
Reaction delay. Add a 400ms delay between acquiring line of sight and beginning to aim. This gives the player time to recognize the threat and dive for cover.
Aim settle time. The sniper should take 1.2 seconds to fully settle its aim from the moment it begins aiming. During this time, display a laser pointer or scoped glint so the player knows they are being aimed at. This is your telegraph.
Aim spread. At 400ms settle time (half settled), the sniper has a 3 degree inaccuracy. At full settle (1.2s), inaccuracy drops to 0.3 degrees. The player who moves immediately on seeing the glint will likely avoid the shot; the player who hesitates will be hit.
Reposition cooldown. After firing, the sniper waits 2 seconds before repositioning. This gives the player a window to push or call out the position.
DDA hook. If the player has died twice in this encounter, the settle time increases to 1.8 seconds and the reposition cooldown increases to 3 seconds. The sniper is not less lethal, it just gives more time to react.
Deliberate mistake. 10% of the time, when the player ducks behind cover with 0.5 seconds to spare, the sniper fires anyway (missing) and then pauses for an extra 0.8 seconds, as if deciding whether to reposition. This models impatience. It gives a subtle tell and makes the sniper feel like it has a temperament.

Result: The sniper is still dangerous. A player who crosses open ground without reading the glint will likely die. But a player who learns the tell, the glint, the settle time, the reposition window, can engage and win. The sniper now rewards learning.

Half Two, Architecture Justification.

Take a new pitch: a co op survival horror game. Up to 4 players. One AI controlled creature hunts them. The creature should feel terrifyingly intelligent, learn player behaviors across a session, and adapt to group tactics. Sessions last 20 40 minutes.

Decisions layer:

The creature needs top level reasoning about which player to target, when to split the group's attention, and when to fall back and wait. A utility system is the right fit here. Each possible action (hunt nearest player, cut off group escape, investigate noise, stalk silently) gets a utility score that the creature evaluates every 2 seconds. Utility is weighted by: distance to target, group cohesion (clustered group = hunt; split group = stalk outlier), player stress level (estimated from how much they are moving and vocalizing, proxied by player speed and input frequency). The utility selector runs on a 2 second tick, not every frame, this interval is itself a tuning lever.

Within each utility selected action, a behavior tree handles execution. "Hunt nearest player" decomposes to: calculate path, move along path, check for new information, react to player behavior changes. Behavior trees are good at this kind of sequential with interrupts logic.

Movement layer:

A over a navigation mesh handles core pathing. The creature should prefer paths that are less visible to the group (prefer corridors to open rooms when not in active pursuit). Implement this as a path cost modifier: tiles visible to a known player location cost 1.5x. This makes the creature feel like it is flanking without requiring you to explicitly program flanking.

The creature should also stop before rounding corners and wait, implementing the "tension beat" moment. A simple behavior tree branch checks: "is there a known player on the other side of this corner?" If yes, trigger a WaitAndListen behavior for 3 5 seconds before rounding. This is cheap, uses existing perception data, and creates enormous dread.

Perception layer:

The creature hears sounds using the propagation model from L09. Sound events propagate through rooms with attenuation. The creature has a "suspicion" state that rises when sounds are unexplained and falls when they are explained (the creature investigates and finds a cause). Sight is short range but penetrating, the creature sees through minor obstructions (the thing it sees in the dark). Memory: the creature remembers last known positions for all four players. It forgets slowly (90 second decay per player) unless it hears new information. This means it can hunt the group intelligently even when they scatter.

The "learning" feature:

Implement a session scoped behavior weighting system. Track which player hides most (measure: time in stationary + crouched state). After 10 minutes of session, increase the creature's utility weight for "search hiding spots" by a small multiplier. Track which player runs most. Increase utility weight for "intercept sprinting player." This is not machine learning, it is a simple session scoped stat tracker that adjusts utility weights. Players will perceive it as the creature "figuring them out." The underlying mechanism is a few counters and a weight table.

Performance budget:

Creature is a singleton (one creature), so update cost is trivial. Path requests run every 2 seconds or when the creature's planned path becomes blocked. The utility evaluation also runs on a 2 second tick. Visual and audio cues are updated every frame. Total AI compute cost is negligible, the creature is complex in design, cheap in runtime.

Tooling:

Build a debug overlay that shows: current utility scores for all actions, active behavior tree node, last known positions for all players (visualized as fading ghost markers), and the learning weight table. Your QA team will catch 90% of AI bugs through this overlay in playtests.

Pitfalls.
Tuning by gut alone without observing players.
You have played this game a thousand times. Your sense of "fair" is calibrated to someone who knows all the AI's patterns. Watch a fresh player for one hour. Their confusion will reveal what you normalized past.
Fix: Schedule a new player playtest before every milestone. Observe silently. Take notes on every moment of visible frustration or confusion.
Reducing difficulty by making AI dumber rather than more readable.
Lowering enemy damage or health is the lazy fix. It reduces challenge but does not improve legibility. The enemy is still opaque; it just hurts less. Players still do not understand what it is doing or why.
Fix: Before touching stats, add or lengthen a telegraph. If the telegraph alone closes the gap, ship it. Stats are last resort.
DDA that is too aggressive or too visible.
If DDA snaps difficulty down the moment a player dies once, experienced players will notice and feel patronized. If it snaps up after one good kill, players feel punished for doing well.
Fix: Use rolling averages over 3 5 minutes of gameplay. Cap the magnitude of any single adjustment. Test by playing deliberately badly, then deliberately well, and checking that transitions feel gradual.
Building a sophisticated architecture before you know your designer needs.
GOAP planners and HTN systems are powerful but expensive to build and maintain. Teams have shipped them for games where a behavior tree would have been sufficient, wasted months, and ended up simplifying anyway.
Fix: Start with the simplest architecture that could meet your needs. Add complexity only when you run into a concrete wall. "We might need it later" is not a wall.
No debug tooling until late in production.
The moment your behavior tree has more than a dozen nodes, you cannot debug it by reading code. Without visualization, every AI bug requires hours of printf archaeology.
Fix: Build behavior visualization before content production begins, not after. It takes a week to build a useful overlay. It saves weeks of debugging later.
Forgetting AI performance until you have 80 agents on screen.
AI performance problems are invisible at low agent counts and catastrophic at high counts. Teams that skip profiling until late in production face impossible optimization passes.
Fix: Set an AI performance budget at the start of production. Profile weekly. Add LOD AI and time slicing before you need them, not after.
Perceived intelligence drained by poor animation and audio.
A sophisticated AI making excellent decisions still feels dumb if it slides into position, fires silently, and moves mechanically. Players read agents through their presentation.
Fix: Pair every AI behavior with a matching animation, audio cue, or particle effect. Invest in expressibility as a first class feature. "Does this behavior have a visible tell?" should be a review question for every new behavior.

Terms Used.
Telegraph / tell: A signal, animation, audio, particle, UI, that communicates an agent's upcoming action, giving the player time to react.
Reaction delay: An artificial buffer between an agent perceiving a stimulus and acting on it, used to bring AI reaction times in line with human perception windows.
Accuracy cap / aim cone: A constraint on AI aiming precision, implemented as a maximum spread angle from the true target position.
Burst and cooldown: A firing pattern where the AI fires a fixed number of shots and then pauses, creating rhythmic windows for player counterplay.
Artificial stupidity: The deliberate design of motivated mistakes, fumbles, and suboptimal choices that make AI feel human rather than robotic.
Dynamic Difficulty Adjustment (DDA): A system that measures player performance in real time and adjusts AI (or world) parameters to maintain a target challenge level.
Rubber banding: DDA applied to competitive games, providing trailing players advantages and/or leading players subtle disadvantages to maintain close competition.
Flow state: The psychological state of optimal challenge, difficulty just slightly exceeding current skill, identified by Mihaly Csikszentmihalyi and commonly used as a DDA design target.
Perceived intelligence: What the player believes about an agent's competence, as distinct from what the agent is actually computing. Determined heavily by presentation (animation, audio, readable behavior).
Utility system: An AI decision architecture where each available action is scored by a utility function, and the highest scoring action is selected.
Behavior tree: A hierarchical AI control structure using composite nodes (sequence, selector, parallel) and leaf nodes (actions, conditions) to define complex behavior with clear fallback logic.
GOAP (Goal Oriented Action Planning): An AI architecture where agents select actions that form a chain toward a declared goal, computed dynamically via a planning algorithm.
HTN (Hierarchical Task Network): An AI planning architecture where complex tasks are decomposed into subtasks recursively until primitive, executable actions are reached.
LOD AI (Level of Detail AI): Reducing the complexity of an agent's decision making in proportion to its distance from the player, analogous to mesh LOD in graphics.
Time slicing: Distributing AI update computation across multiple frames so that not all agents are updated every frame, reducing per frame AI cost.
Simulation bubble: The volume around the player within which agents run full fidelity simulation; agents outside the bubble are culled or run simplified behavior.
Token system: A coordination mechanism that limits how many agents can perform an action (such as attacking) simultaneously, preventing pile ons and creating readable combat rhythm.
Behavior visualization / debug overlay: A real time in editor or in game display of AI internal state, current node, blackboard values, perception state, used for development and debugging.
Session scoped learning: Adapting AI weights or parameters based on observed player behavior within a single play session, without persistent machine learning.
AI Director: A meta AI system (popularized by Left 4 Dead) that manages pacing, tension, and resource distribution at the session level rather than controlling individual agents.

Going Deeper.

What to do before you consider yourself done with this rung.

Build the tuned enemy. Take any enemy you have built in a previous lesson or exercise and apply the full tuning workflow from this lesson. Measure before and after: how does the fight feel? Can a fresh player learn the tell? Document the parameters.

Write an architecture decision document. Take a game pitch, real or invented, and write a one to two page document justifying your architecture choices for decision, movement, and perception. Force yourself to explain why you chose what you chose over the alternatives. The discipline of justification reveals gaps in your reasoning.

Build a debug overlay. For whatever AI system you have built, add a visual debug mode. Draw sight cones, show current behavior tree state, show last known positions. Use it for one week of debugging. You will never want to go back.

Read and play deliberately. Play games with your designer hat on. When an encounter feels fair, ask why. When it feels unfair, ask what tell you missed or what the AI failed to communicate. Read postmortems: the GDC Vault has talks from teams on Halo, Alien: Isolation, FEAR, Left 4 Dead, and The Last of Us that cover AI design at production depth. These are primary sources, not summaries.

Study the research, lightly. Julian Togelius and colleagues have written on procedural content generation and AI in games. Mark Riedl has written on narrative AI. The Game AI Pro volumes (Bayliss et al.) are practitioner written reference books covering most of the architectures in this guide at implementation depth. You do not need to read them cover to cover, use them as references when you hit a specific problem.

Coaching yourself from here.

You have reached the top of this ladder. You know pathfinding, decision architectures, perception, memory, squad coordination, and now difficulty design and architecture selection. The skills you have are real. The gap between this rung and the rung above it, wherever you want to put it, is not knowledge of new algorithms. It is judgment.

Judgment is built by shipping things, watching players fail and succeed at them, and iterating. It is built by explaining your decisions to colleagues who push back. It is built by reading the postmortems of shipped games and asking "would I have made that call?" It is built by disagreeing with received wisdom and testing whether your alternative is actually better.

The best AI designers you will read about, Damian Isla, Alex Champandard, Richard Evans, are not AI researchers in the academic sense. They are people who shipped games, watched players play them, felt the gap between what they intended and what was perceived, and closed that gap repeatedly until their judgment became reliable. That reliability is what you are building.

The work now is to make things. Real things with real players. The ladder was here to give you a map. The territory is the game you build next.

Go make the player feel smart.


Part 15. Debug.

Game AI: Debugging at Staff Level.
Why the agent looks stupid when the code is correct, a field guide to the failure modes of authored behavior, and the ordered moves that turn "it's acting weird" into a root cause.

The defining difficulty of debugging game AI is that there is rarely a crash to catch. The code executes, the tree ticks, the path returns, and the guard still moonwalks into a wall while the whole thing runs green. The bug is not an exception; it is a believability regression, a gap between what the agent does and what a watching human expects a mind to do. That gap is subjective, intermittent, emergent, and it lives in the data flowing between the sense think act layers, not in any single function. Staff level debugging here is the practice of making that data flow gap concrete: naming which layer failed, at which tick, on which input, and knowing when to stop and stabilize instead.

How this layer fails.

The failure modes of authored agents are specific to this domain and worth naming precisely, because each one has a different first move.

Sense layer failures, the agent's world is wrong before it thinks. Line of sight against the wrong collision channel (sees through walls, or blind to a target in the open). Vision cone angle or range mistuned. Stimulus events that don't respect wall occlusion, so a whisper "heard" through concrete. Last known position confidence decaying too fast (gives up instantly) or too slow (psychically tracks you forever). These produce an agent that reacts to a reality the player isn't in.

Think layer failures, correct inputs, wrong decision. FSM transition explosion, where an eighth behavior wired to seven others leaves a gap no one tested and the agent falls into a dead state. Behavior tree ordering bugs, where a selector's branches sit in the wrong priority and a low priority action shadows the one that should fire. Utility AI curve saturation, where a consideration hits 0 or 1 and either vetoes everything or drowns out every rival. GOAP producing a valid but absurd plan (picks up the banana to unlock the door) because an action's cost was never tuned. These are the hardest because everything upstream is correct.

Act layer failures, right decision, wrong motion. The navmesh has a hole, an unbaked region, or two islands that look adjacent but share no edge. Funnel smoothing failing, so the agent clips corners or oscillates. Steering force deadlock, where blended behaviors average two conflicting desires into a stall (the classic "vibrating in a doorway"). Path following that overshoots waypoints because arrive deceleration is missing. These are the most visible and, mercifully, the easiest to see with an overlay.

Cross layer and systemic failures, the ones that ruin weekends. Blackboard write order races: perception writes TargetActor the same tick decision reads it, and which wins depends on system execution order. Synchronized replan storms: a shared event invalidates every agent's plan on one frame and the frame hitches. Determinism drift: an un seeded random makes the bug appear one run in twenty. AI LOD seams: an agent behaves correctly at full fidelity and stupidly on the cheap distant loop, and the transition between them pops on camera. And the subtlest of all, the agent that works perfectly and is no fun, too accurate, too fast to react, exploiting no weakness the player can feel clever about.

The triage sequence.

The first fifteen minutes decide whether you spend an hour or a day. The order is not arbitrary; it walks the sense think act loop in execution order, upstream to downstream, because a fault in an early phase masquerades as a fault in a later one, and debugging downstream of a poisoned input is wasted motion.

First: confirm you're debugging the right agent, and reproduce with the state overlay pinned. In a crowd it is trivially easy to burn ten minutes on the wrong instance. Select the actual misbehaving agent, attach the gameplay debugger overlay, and reproduce once. You are not diagnosing yet, you are establishing a repeatable observation.

Second: read the sense layer. Draw the perception overlay, cone, line of sight ray, stimuli, last known position. Ask the binary question: does the agent's picture of the world match reality? If the LOS ray passes through a wall or the LKP is stale, stop here, the think layer is reasoning correctly about garbage, and every further step downstream is a trap. Fix the input first.

Third: read the think layer, but read its inputs, not its output. With the world picture confirmed good, dump the blackboard and the active decision node. The output ("chasing nothing") is the symptom; the input (TargetActor is a corpse reference) is the cause. Confirm the decision is correct given its inputs. If it is, the fault is act layer and you move on; if it isn't, you've localized to the decision architecture.

Fourth: read the act layer. Only now do you draw the navmesh, the corridor, the funnel path, and the steering forces. By reaching this step you already know sensing and deciding are sound, so a stuck or clipping agent is a movement problem and nothing else.

The why of this order: each layer consumes the one before it. A stale last known position (sense) makes the search behavior (think) look broken, which sends the agent to the wrong place (act). Debug act first and you'll "fix" three symptoms of one upstream cause and ship all three back the next week.

Localizing the fault.

Cutting the search space in half is the whole game. The domain gives you clean bisection axes:

Bisect by layer (the primary cut). The triage sequence is a bisection: sense, think, act are three roughly equal chunks of the pipeline, and the "does the input match reality / does the decision match the input" questions each eliminate a third in one observation. This is the highest value cut and it's why triage order matters.

Bisect the tree/graph by disabling branches. For a behavior tree or utility set, temporarily force a subtree to always fail (or gate an action's utility to zero) and see if the misbehavior vanishes. If it does, the fault is inside that branch; if not, it's elsewhere. You are binary searching the decision structure the same way you'd bisect a commit history.

Bisect the path by inspecting the corridor midpoint. When movement fails, check where along the route it breaks. Path returns but agent stops at polygon 4 of 9 becomes the break is a navmesh connectivity or off mesh link issue at that seam, not a global pathfinding failure. You've halved a nine node route to one edge.

Bisect time with the recorder. Scrub the visual log to the transition frame. Everything before it was fine, everything after is corrupted; the cause lives in the tick at the boundary. This converts a temporal search into a single frame inspection.

Bisect by agent count / LOD. If a bug only appears in the crowd, halve the crowd. Gone becomes it's an interaction or contention bug (shared blackboard, crowd steering, replan storm), not per agent logic. Still there at N=1 becomes it's the individual agent and the crowd was a red herring.

The hard bugs.

Five nightmares recur in this domain. Each has a signature and a cornering technique.

The blackboard write order race. Perception writes a key the same tick the decision layer reads it; the winner depends on system execution order, so the agent reacts one frame late, or intermittently not at all. The tell is intermittency correlated with frame timing, it worsens under load. Corner it by logging the value with its writer and its tick into the temporal logger; the replay shows the read landing before the write on exactly the bad frames. The fix is ordering discipline (define the sense becomes think becomes act execution order explicitly), not a retry.

The synchronized replan storm. A shared world event (alarm, player death, objective flip) invalidates every agent's plan on the same frame; they all run A/GOAP at once and the frame hitches, sometimes cascading as the hitch changes timing and triggers more replans. The tell is a periodic profiler spike aligned to game events, not to any single agent. Corner it in the profiler by correlating the spike with the broadcast, then confirm in the logger that all agents replanned on one tick. The fix is to stagger replans across frames and to make plan invalidation lazy.

The determinism drift Heisenbug. A rare misbehavior, the boss skips his tell, the guard picks an impossible target, that vanishes when you look and won't reproduce. The tell is rarity plus non reproducibility, usually traceable to an un seeded random or a frame rate dependent timestep. Corner it by making RNG seedable and logging the seed every session; when it recurs, you have the seed, and the unfixable becomes a deterministic regression test. Never chase this one by re running and hoping.

The navmesh phantom connectivity bug. An agent refuses to path between two areas that are visually adjacent, or takes an absurd detour. The tell is "pathfinding is broken" that's actually a data problem. Corner it by rendering navmesh connectivity, not just the polygons, two islands sharing an edge that never baked (agent radius too wide for the gap, a step height mismatch, a dynamic prop carving the surface) look connected to the eye and are disjoint to the graph. The fix is in the bake parameters or the geometry, never in the search code.

The "too good" agent. Everything works, and playtesters hate it. The agent reacts in one frame, never misses, exploits no weakness, and reads as a cheating machine rather than an opponent. The tell is technical correctness plus negative player sentiment; there is no error to find because there is no error. Corner it not with a debugger but with the design levers from rung 10, telegraphing, reaction time handicaps, accuracy caps, deliberate mistakes, measured against player experience metrics. This is the domain's ultimate lesson that correctness was never the specification.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Learn them cold.

"The pathfinding is broken." Almost never the search algorithm, A is correct and battle tested. It is the navmesh data: a hole, an unbaked region, phantom connectivity, an agent radius that won't fit the passage. Debugging A itself is the classic wasted afternoon.

"The behavior tree logic is wrong." Usually the tree is fine and the blackboard is stale or written in the wrong order, the tree is faithfully executing on bad inputs. Reading the tree structure for an hour when the fault is one poisoned key is the standard trap. Read the inputs before you read the logic.

"The agent sees through walls, so the vision code is broken." Frequently a collision channel or geometry problem, the LOS ray is testing against the wrong layer, or a wall lacks the collision the ray expects. The perception logic is correct; the world it's raycasting against is misconfigured.

"The steering is jittery, so the steering weights are wrong." Often the upstream path is the culprit, an unsmoothed corridor or a path replanned every frame feeds the steering layer a target that jumps, and the agent faithfully chases the jitter. Tune the weights and you're polishing a symptom.

"The utility AI made a random choice." Utility AI is deterministic given its inputs; the "randomness" is a consideration you didn't expect spiking, a curve saturating, an input you forgot feeds the score. It feels random only because the scoring is opaque. The logged scores will show one number dominating.

"It only breaks in the shipping build." Reflexively blamed on optimization, but usually a timing or determinism difference, different frame pacing changes a race outcome, or a debug only code path was masking the bug in dev. The bug was always there; the dev build was hiding it.

When to stop debugging.

Root causing is a luxury with a budget, and a staff engineer knows when to spend stabilization instead. Stop root causing and mitigate first when the bug is player facing and live, when it's intermittent and you lack a repro, or when the root cause sits in someone else's system and the fix isn't yours to make today. A guard that occasionally T poses in a shipped level is a rollback or flag decision, not a debugging session decision, you stabilize now and diagnose on your own clock.

The mitigations, roughly in order of reach: flag the behavior off (disable the misbehaving branch or agent type via a feature toggle, the agent gets simpler but stops embarrassing you), roll back the change that introduced the regression if you can bisect it to one, or clamp the symptom (cap the reaction, force a fallback state) to buy time. All three trade believability for stability, which is the correct trade when the alternative is a visible broken agent in front of players.

The staff move is preserving evidence while you stabilize. Before you flag or roll back, capture the RNG seed, save the visual logger recording, and note the exact build and repro conditions. The instinct under pressure is to make the bug go away as fast as possible; the discipline is to make it go away and keep everything you'd need to fix it properly next sprint. A mitigation that also destroys the repro has traded a live bug for a permanent mystery, you'll be back, with nothing. Stabilize the player's experience, protect the evidence, then root cause on your own schedule.

See also.
Tools: the instrument panel for this domain
Concepts: the ladder from illusion of intelligence to designing for fun
L06: Behavior Trees, where think layer ordering bugs live
L04: Navmeshes and world representation, where "pathfinding is broken" actually lives
L09: Perception, memory, and coordination, the sense layer and its races


Part 16. Tools.

Game AI: Tools.
The staff engineer's instrument panel for authored agents, the overlays, loggers, and profilers that turn "the enemy is acting weird" into a coordinate, a tick number, and a fix.

Game AI has a cruel property: the code is correct and the agent still looks stupid. A behavior tree that ticks perfectly can still produce a guard who stares at a wall, because the fault lives in data the code never surfaces, a blackboard value written a frame too late, a navmesh polygon that never baked, a consideration curve that saturates. So the real skill here is not writing agents; it is making the invisible visible. Every tool below exists to pull one hidden layer of the sense think act loop onto the screen where your eyes can catch what your reasoning missed.

This is a discipline built on overlays and replays, not print statements. A patrolling agent generates thousands of decisions per minute across dozens of instances; you cannot printf your way through that. You instrument it so the game draws its own reasoning.

The toolbox at a glance.

Core tools, deeply.

Gameplay debugger / agent state overlay.

What it is. A live heads up overlay you attach to one selected agent that prints its decision layer internals on top of the game view: which FSM state or BT node is active, the full blackboard key value dump, the current move target, and usually the perception summary. Unreal ships this as the Gameplay Debugger; Unity teams build the equivalent with on screen Debug text plus gizmos; Godot exposes NavigationServer and process state similarly.

How a staff engineer actually uses it. The tutorial move is to glance at "current state." The staff move is to watch the blackboard tick by tick and catch the frame where a value is wrong before the behavior is wrong. Believable agent bugs are almost always one layer upstream of where they show: the agent chases nothing because TargetActor is stale, not because the Chase branch is broken. You pin the overlay, reproduce, and read the inputs to the decision, not the decision. You also use it to confirm the agent is even the one you think, in a crowd it is easy to debug the wrong instance for ten minutes.

One power move. Select the misbehaving agent at runtime and freeze time (see time controls) with the overlay up. Now the blackboard is a static snapshot you can read like a stack trace: every considered input, frozen, at the moment of the bad choice.

Blind spot. It shows you state, not history. It cannot tell you that the value was correct two frames ago and got clobbered, by the time you read it, the damage is done and the cause has scrolled off. For that you need the temporal logger.

Visual logger (temporal replay).

What it is. A recorder that timestamps and stores AI events, perception stimuli, path requests, decision changes, custom annotations, into a timeline you scrub after the fact. Unreal's Visual Logger is the reference implementation; the pattern is a ring buffer of structured AI events plus geometry you can replay frame by frame.

How a staff engineer actually uses it. This is your flight recorder, and the discipline is to instrument before the incident, not after. You annotate the moments that matter, "acquired target," "plan invalidated, replanning," "arrived at LKP", so that when a QA report says "the guard gave up too early in the warehouse," you open the recording, scrub to the giveup, and read the confidence decay and the exact tick the last known position search timed out. It converts irreproducible bug reports into scrubbable evidence.

One power move. Log the decision inputs alongside the decision: for a utility agent, record every action's computed score each time it selects. When it makes a baffling choice, the timeline shows you which consideration spiked, no re running required.

Blind spot. You only see what you chose to log. An un annotated subsystem is a black hole in the replay, and the bug loves to live exactly there. The logger rewards foresight and punishes the assumption that "this part never breaks."

Navmesh / path visualization.

What it is. A rendering of the navigation data itself: the baked convex polygons tiling the walkable surface, the polygon adjacency graph A runs over, the raw corridor a query returns, the funnel smoothed polyline the agent actually follows, and the off mesh links for jumps and ladders. Recast/Detour (Unreal), Unity's NavMesh visualization, and Godot's navigation debug all draw this.

How a staff engineer actually uses it. When an agent "won't move," the amateur debugs the movement code; the staff engineer draws the navmesh first and looks for the hole. Nine times out of ten the walkable surface simply isn't there, a dynamic prop carved it, the agent radius was too large to fit the doorway so no polygon spans it, or a step height mismatch left a ledge disconnected. You also draw the corridor versus the funnel path to diagnose corner clipping: if the agent shaves through geometry, the funnel string pulling is the suspect, not steering.

One power move. Toggle the polygon connectivity, not just the polygons. Two navmesh islands that look visually adjacent but share no edge is the single most common "pathfinding is broken" root cause, and it is invisible until you render the links.

Blind spot. It shows the static baked world and the planned path. It cannot show you why the agent physically isn't tracking the path, that gap between a correct path and wrong motion is the steering layer's, and this tool is blind to it.

Perception debugger.

What it is. An overlay of the agent's sensing: vision cone (angle + range), the line of sight raycasts and where they hit geometry, hearing radii and the stimulus events that fired, and the retained last known position markers with their timestamps and confidence.

How a staff engineer actually uses it. Perception bugs split cleanly into "senses too much" (shoots you through a wall) and "senses too little" (walks past you in the open), and this overlay tells you which instantly. You draw the LOS ray and watch where it terminates: if it passes through a wall the raycast is hitting the wrong collision channel; if it stops short on a thin decoration the geometry is over blocking. For the "gave up too fast" class you watch the LKP confidence decay curve and the search radius.

One power move. Render the vision cone and the LOS ray together. A target inside the cone with a blocked ray is correct silence; a target inside the cone with a clear ray and no reaction means the fault is downstream in the decision layer, not perception, which immediately cuts your search space in half.

Blind spot. It shows what the agent sensed, not what it remembers believing. Sensory memory, team shared knowledge, and the fusion of the two live on the blackboard, not the sensor, a correct sensor feeding a stale memory still produces a dumb agent, and this tool won't flag it.

EQS / query and influence map visualization.

What it is. Two related spatial overlays. Environment query visualization draws the set of candidate positions a query evaluated (cover, flank, retreat) colored by their aggregate score, best spots hot, rejected spots cold. Influence map overlays draw the 2D scalar fields (threat, control, desirability) as a heatmap across the level. Unreal's EQS Testing Pawn is the canonical in editor version: drop it in the level and watch the query score the space around it live.

How a staff engineer actually uses it. When an agent picks bad cover, "why" is a scoring question, and scores are invisible without a picture. You render the candidate cloud and read it like a topographic map: if the spot the agent chose is genuinely the hottest, your scoring is wrong (a test is weighted backwards, a distance falloff is inverted); if a better spot scored cold, your generation is wrong (the good point was never a candidate). The EQS testing pawn lets you tune this in editor against static geometry before ever running the game.

One power move. Sweep the testing pawn through the space and watch the heatmap flow. Scoring bugs that hide at one position, a curve that only misbehaves at close range, reveal themselves as a discontinuity in the field as you move.

Blind spot. It scores the world as the query sees it. If the influence map feeding the query is stale or the candidate generation samples the wrong volume, the heatmap will be beautifully colored and completely wrong, and it looks authoritative while lying.

CPU / frame profiler.

What it is. Your engine's timeline profiler (Unreal Insights, the Unity Profiler, or equivalent) sliced to the AI think phase: per tick decision cost, pathfinding query time, perception update cost, and the frame spikes when many agents replan at once.

How a staff engineer actually uses it. The believability work is worthless if it blows the frame budget, so you profile against a per agent think budget you set deliberately, not against "is it fast enough." The characteristic AI profile bug is not steady cost, it is the synchronized spike: every agent replans on the same frame because a shared event invalidated all their plans at once, and the frame hitches. You look for the spike shape, then stagger the work (time slice replans across frames, or use AI level of detail to drop distant agents to a cheap loop). Running full GOAP for 200 off screen NPCs is the classic budget crime the profiler catches.

One power move. Profile with agent count as the independent variable, 10, 50, 200, and read the slope, not the absolute. A cost that grows super linearly (agents sensing each other, crowd avoidance) will kill you at ship scale even when it's fine in the test level.

Blind spot. It tells you what is slow, never whether it is correct. A profiler is perfectly happy with a fast agent making the wrong decision, and it will never once mention that the guard is stuck.

Time controls & deterministic replay.

What it is. Pause, slow motion, and single tick advance over the simulation, ideally paired with a captured RNG seed and recorded inputs so a run is byte identical on replay.

How a staff engineer actually uses it. Many AI faults are one frame events, a decision that flips and flips back, an attack canceled the tick after it starts, and at real speed your eye never catches them. You slow time to read the transition, then single step to isolate the exact tick. For the whole class of "it only did it once" bugs, utility AI producing a surprise, a race between perception and decision, determinism is the only cure: capture the seed, and the Heisenbug becomes a regression test.

One power move. The moment a rare bug appears, freeze and capture the seed before touching anything. A reproducible seed turns an unfileable "sometimes the boss skips his tell" into a fixable, verifiable bug, and later into a test that fails until you fix it.

Blind spot. Determinism is fragile. One un seeded random call, one frame rate dependent timestep, one bit of physics nondeterminism, and the replay diverges from the real run, and a replay that doesn't reproduce the bug is worse than none, because it convinces you the bug is gone.

Choosing under pressure.

"An agent is stuck / won't move." Navmesh visualization first, draw the polys and connectivity and look for the missing surface or the disconnected island. Only if the navmesh is intact and the path is valid do you move to steering and the state overlay.

"An agent reacts wrong to the player, too early, too late, through walls." Perception debugger first, cone, LOS ray, stimuli. It splits the bug into sensing too much vs. sensing too little in seconds and tells you whether to keep digging in perception or jump to the decision layer.

"An agent makes a baffling choice (wrong target, wrong cover, wrong action)." State overlay to read the inputs to the decision, then the scoring visualization (EQS heatmap for positions, logged utility scores for actions). The choice is downstream of a number; find the number.

"It hitches / won't scale to the crowd." Profiler first, with agent count as the variable. Find the spike shape (synchronized replan) or the bad slope (super linear sensing), then time slice or apply AI LOD.

"It happened once and I can't reproduce it." Deterministic replay and the visual logger, capture the seed, scrub the timeline. Do not try to reproduce by hand; you will waste the afternoon.

Setup that pays rent.

The incident is not the time to add instrumentation, by then the agent has already shipped or the repro has already vanished. Configure this before you need it:
Wire the state overlay for every agent type from day one. Current decision node plus a full blackboard dump is the single highest leverage view in the domain, and it costs nothing to leave permanently available behind a debug key.
Annotate the temporal logger at the decision boundaries as you write them, "acquired target," "plan invalidated," "arrived at LKP," "utility scores this tick." You are recording the flight data before the crash. Un logged code is where the bug will hide.
Set an explicit per agent think budget and a profiler marker around the think phase. A named budget turns "feels fine" into a number you can defend, and the marker means the first profiling pass is one click, not an afternoon of adding scopes.
Make randomness seedable and log the seed every session. This one decision converts the entire Heisenbug class from unfixable to reproducible, and it is nearly free if you do it before the RNG calls are scattered everywhere.
Keep navmesh and perception overlays bound to hotkeys in dev builds. The two most common bug classes (movement, sensing) each have a one key answer; make that key exist before QA files the report.
Add AI level of detail hooks early, even as stubs. Retrofitting LOD into a system that assumed every agent runs full fidelity is a rewrite; leaving the seam in from the start is a line.

The through line: the agents in this domain are opaque by default and only become debuggable when you decide, in advance, to make them draw their own minds. Do that work up front and every tool above becomes a hotkey instead of a heroics session.


Part 17. Dictionary.

Game AI, Agents, Pathfinding, and Believable Behavior, Dictionary.

Plain English definitions for every term you will encounter across the Game AI study ladder, from the illusion of intelligence through designing AI that is actually fun.

A.

Accuracy handicap, A deliberate reduction in how precisely an AI agent aims or acts, applied as a difficulty lever. Lowering accuracy makes agents feel less robotic and gives human players time to react.

Action (behavior tree leaf), A leaf node that performs a concrete operation in the game world, such as moving to a position, playing an animation, or firing a weapon. Actions return Running while in progress and Success or Failure when done.

Action (GOAP), A discrete step an AI can execute, defined by its preconditions (what must be true for it to run) and its effects (how it changes the world state after running). GOAP chains actions together to satisfy a goal.

Action cost (GOAP), A numeric value attached to a GOAP action expressing how expensive or undesirable that action is. The planner prefers cheaper sequences, similar to edge weights in graph search.

Admissibility (A heuristic), The property that a heuristic never overestimates the true remaining path cost. An admissible heuristic guarantees A finds the optimal path.

Agent, Any autonomous game entity that perceives its environment, decides what to do, and acts on that decision. In game AI the term covers NPCs, enemies, allies, and crowd members.

Agent radius, The clearance distance a pathfinding system reserves around an agent so it does not clip through walls or other geometry. Navmesh baking shrinks traversable polygons inward by the agent radius.

Aggregation (utility AI), Combining multiple sub scores (considerations) into a single utility value, typically by multiplying or averaging them. The aggregation strategy controls how well individual factors compensate for each other.

Alignment (boids), A steering behavior that nudges an agent toward the average velocity of its neighbors, producing the effect of a flock flying in the same direction.

Appraisal driven decisions, An approach in utility AI where each possible action is scored by evaluating how desirable or urgent it is given the current context, rather than following a fixed priority order.

A (A star), A best first graph search algorithm that finds the lowest cost path between two nodes. It combines Dijkstra's cost so far (g) with a heuristic estimate of cost to go (h) to focus search efficiently toward the goal.

Artificial stupidity, Deliberate limitations built into game AI to make it more entertaining. An AI that always plays optimally is often frustrating or unfair, so designers introduce controlled mistakes.

Authored behavior, AI behavior that a designer explicitly programs or scripted, as opposed to behavior that emerges from learning. Most shipping game AI is authored.

B.

Backward planning, See regressive planning.

Behavior tree (BT), A hierarchical control structure for AI, built from composites, decorators, and leaf nodes. Each frame the tree is ticked from the root, and nodes return Success, Failure, or Running to drive traversal.

Believability, The quality of AI that makes players accept an NPC as having intentions and awareness, even when the underlying system is simple. Believability is the primary engineering goal in game AI.

Blackboard, A shared data store accessible to multiple AI systems or behavior tree nodes. Nodes read from and write to the blackboard to communicate without direct coupling (e.g., last known enemy position, current threat level).

Boids, Craig Reynolds's 1987 flocking model built from three local rules: separation, alignment, and cohesion. The emergent result mimics the collective motion of birds, fish, and crowds.

Breadth first search (BFS), A graph search that expands nodes level by level, guaranteeing it finds the path with the fewest edges. It ignores edge costs, so it is not optimal when edges have varying weights.

BT vs FSM tradeoffs, Behavior trees offer modularity and easy authoring of complex conditional logic; FSMs are simpler and more predictable for small agent behaviors. BTs scale better but add traversal overhead and are harder to debug when deep.

C.

Carving (navmesh), The runtime process of cutting holes in a navmesh around dynamic obstacles (crates, doors, vehicles) so agents do not try to walk through them.

Central coordination, A squad AI pattern where a single controller assigns roles and orders to all members. Easier to reason about globally but creates a single point of failure.

Closed set (A), The collection of nodes A has already fully evaluated. A node in the closed set will not be re expanded unless a cheaper path to it is found.

Cohesion (boids), A steering behavior that steers an agent toward the average position of its neighbors, keeping the flock together.

Composite (behavior tree), A node with one or more children that defines a traversal policy: sequence runs children in order until one fails; selector tries children in order until one succeeds.

Condition (behavior tree leaf), A leaf node that tests a fact about the world and immediately returns Success or Failure without side effects (e.g., "Is the enemy visible?").

Consistency (A heuristic), A stronger property than admissibility: the heuristic satisfies the triangle inequality, meaning the estimated cost from any node never decreases by more than one edge when moving to a neighbor. A consistent heuristic prevents A from reopening closed nodes.

Considerations (utility AI), Individual factors that each produce a 0, 1 score contributing to an action's total utility. Examples: how hungry the agent is, how close an enemy is, how much health remains.

Cover selection, The process by which an agent queries the environment for valid cover points (positions shielded from threats) and evaluates them by safety, proximity, and tactical value.

Current state variable, In an FSM, the single variable that records which state is active right now. Each update tick, the FSM runs the logic for that state.

D.

Decentralized coordination, A squad AI pattern where each member runs its own AI but reads shared state (blackboard, influence map) to self organize into coherent group behavior without a central controller.

Decorator (behavior tree), A node with exactly one child that modifies how that child's result is interpreted or when it is run (e.g., Inverter flips Success/Failure; Repeater re ticks the child N times; Cooldown prevents re entry for a duration).

Dijkstra's algorithm, A graph search that finds the lowest cost path from a source to all reachable nodes. It expands nodes in order of accumulated cost, guaranteeing optimality on non negative weight graphs. A is Dijkstra's with a heuristic added.

Dynamic difficulty adjustment (DDA), A system that automatically tunes AI strength, reaction time, or accuracy in response to measured player performance, keeping challenge in a comfortable range without the player's awareness.

Dynamic obstacles, Movable objects in the game world (doors, vehicles, physics props) that can block agent paths at runtime, requiring navmesh carving or local steering to handle them.

Dual utility, A utility AI pattern that first ranks action categories by importance, then scores options within the winning category. This prevents a marginally higher scoring low priority action from beating a high priority one.

E.

Edge (graph), A connection between two nodes representing a traversable link. Edges may be directed (one way) or undirected, and carry a cost (distance, time, danger).

Entry action, Logic executed exactly once when an FSM transitions into a state (e.g., playing a new animation, setting a timer).

Environment Query System (EQS), A family of spatial query tools (popularized by Unreal Engine) that let AI ask questions like "find the five nearest cover points that have line of sight to the player." Results are scored and the best candidate is acted on.

Euclidean heuristic, An A heuristic that estimates remaining cost as the straight line distance to the goal. Admissible on grids where diagonal movement is allowed and cheaper than or equal to the actual cost.

Exit action, Logic executed exactly once when an FSM leaves a state (e.g., cancelling a reload animation, clearing a target reference).

F.

F.E.A.R. case study, First Encounter Assault Recon (2005) used GOAP for its enemy AI, demonstrating that planning based agents could produce tactically sophisticated, emergent behavior (flanking, suppression, room clearing) without hand authored scripts for every scenario.

f cost (A), The total estimated path cost through a node: f = g + h. A always expands the open set node with the lowest f score.

Fallback node, See selector.

Finite State Machine (FSM), A control model in which an agent is always in exactly one of a finite set of states, transitions between states when conditions are met, and runs state specific logic each tick.

Flocking, Emergent group motion produced by boids rules (separation, alignment, cohesion) applied locally to each agent. No central controller is needed.

Force blending, A steering approach that sums all active steering forces (weighted) into a single resulting velocity. Simple but can cause conflicting forces to cancel, leading to paralysis.

Force prioritization, A steering approach that ranks behaviors by priority and satisfies higher priority behaviors first, only adding lower priority forces if budget remains. Avoids the cancellation problem of force blending.

Funnel algorithm, A post processing step that converts a raw navmesh portal sequence into a smooth, tight path that hugs convex corners rather than passing through polygon centers.

G.

g cost (A), The accumulated real cost from the start node to the current node along the best known path so far.

Game loop, The central repeating cycle of a game: process input, update game state (AI, physics, logic), render. AI update functions are called once per iteration of this loop.

Game AI, The collection of techniques used to give non player characters the appearance of intelligent, purposeful behavior. Distinct from academic machine learning: game AI prioritizes runtime performance, predictability, and designer control.

Goal (GOAP), A desired world state an agent wants to achieve. The planner finds a sequence of actions whose combined effects satisfy the goal's conditions.

Goal oriented action planning (GOAP), An AI architecture where an agent defines goals and available actions with preconditions and effects, and an A like planner automatically finds the cheapest action sequence to achieve the goal.

Graph search, Any algorithm that systematically explores a graph of nodes and edges to find a path or optimal solution. BFS, Dijkstra, and A are all graph searches.

Grid map, A pathfinding representation that divides the world into uniform cells (tiles), each marked walkable or blocked. Simple to implement but memory intensive and resolution dependent.

H.

h cost (A), The heuristic estimate of the remaining cost from the current node to the goal. Must be admissible for A to guarantee optimality.

Hearing (perception), A stimulus based perception channel where sounds (footsteps, gunshots, voiced dialogue) are broadcast as events. Agents within range and with unobstructed hearing register the stimulus.

Hierarchical pathfinding, A two level approach where a high level planner finds a coarse route between regions (e.g., navmesh sectors), then a local planner handles detailed movement within each region. Scales to large worlds with far lower cost than flat A.

Hierarchical state machine (HSM), An FSM extension where states can themselves contain sub FSMs. A superstate transition applies to all its substates, dramatically reducing the number of explicit transitions needed.

Hierarchical task network (HTN), A planning method that decomposes high level tasks into subtasks recursively until primitive actions are reached. More structured than GOAP; designers control the decomposition hierarchy directly.

Heuristic, An estimate function used in A to guide search toward the goal without exploring every node. A good heuristic is fast to compute and tightly estimates the true remaining cost.

I.

Influence map, A grid or spatial structure overlaid on the game world where each cell accumulates a numeric value (e.g., threat, safety, ally presence). Agents sample the map for tactical decisions such as flanking routes or retreat directions.

Infinite Axis Utility System (IACUS / Dave Mark's model), A utility AI framework where actions are scored by multiplying normalized consideration scores across an arbitrary number of axes (dimensions). Named for its extensibility to any number of considerations.

K.

Kinematic movement, Agent movement that directly sets position and velocity each frame, ignoring mass and inertia. Simple and predictable; used when physical realism is unnecessary.

Knowledge representation, How an AI agent stores what it knows about the world: facts about itself, remembered percepts, beliefs about other entities. Well structured knowledge enables smarter decisions.

L.

Last known position (LKP), The location where an agent last perceived a target. When the target leaves perception range, the agent remembers the LKP and may investigate or predict where the target went.

Learned behavior, Agent behavior produced by machine learning (reinforcement learning, imitation learning, etc.) rather than hand authored logic. Increasingly used for locomotion and animation blending; still rare for high level game AI.

Level of detail AI (LOD AI), A system that reduces AI computation for agents far from the player or camera: running cheaper update rates, simplified FSMs, or no per frame logic at all. Essential for large open worlds with many agents.

Line of sight (LOS) raycast, A visibility test that casts a ray from an agent's eye position toward a target and checks whether geometry blocks it. The primary mechanism for vision checks in game AI.

Local navigation, The layer of movement that handles immediate obstacle avoidance and steering, operating independently of the global pathfinding route (which gives the general direction to travel).

M.

Manhattan heuristic, An A heuristic that estimates remaining cost as the sum of horizontal and vertical grid steps. Admissible on 4 directional grids where diagonal movement is not allowed.

Machine learning (ML) in games, Statistical techniques (neural networks, reinforcement learning) that derive behavior from data or reward signals. Distinct from traditional game AI: ML is used selectively due to cost and opacity.

Modularity (behavior trees), The property that BT subtrees can be developed, tested, and reused independently. A subtree encapsulating "search building" can be plugged into any agent that needs that capability.

N.

Navigation mesh (navmesh), A set of convex polygons that covers all walkable surfaces in a level. Agents pathfind over polygon adjacency graphs, giving more accurate and efficient routing than grids.

Navmesh baking, The offline (or semi offline) process of analyzing level geometry and generating a navmesh. Parameters like agent radius, step height, and slope angle control which surfaces are included.

Node (graph), A discrete location or state in a graph. In pathfinding, nodes represent positions the agent can occupy (tile centers, navmesh polygon centers, waypoints).

NPC (non player character), Any game character not controlled by the human player. The primary target of game AI techniques.

Normalization (utility AI), Scaling raw scores into the 0, 1 range so that considerations with different units and magnitudes can be combined meaningfully.

O.

Off mesh link, A manually or procedurally authored connection in a navmesh that bridges surfaces agents cannot walk between automatically (a jump across a gap, climbing a ladder, opening a door). The agent triggers a special animation or teleport when traversing it.

Open set (A), The priority queue of nodes A has discovered but not yet fully evaluated, ordered by f cost. The node with the lowest f is always expanded next.

Optimality, Finding the provably best (lowest cost) solution. Optimal pathfinding guarantees shortest paths; optimal AI decisions guarantee highest payoff actions. Game AI often trades optimality for believability or performance.

ORCA (Optimal Reciprocal Collision Avoidance), A local multi agent avoidance algorithm in which each agent independently computes velocity obstacles caused by neighbors and selects a velocity that avoids collisions without central coordination. RVO (Reciprocal Velocity Obstacles) is the foundational formulation; ORCA is its refinement.

P.

Path following, A steering behavior that generates forces keeping an agent moving along a predetermined path, typically by finding the nearest path point and seeking ahead of it.

Path reconstruction, After A finds the goal node, working backward through each node's parent pointer to produce the ordered list of nodes forming the path.

Path smoothing, Post processing a raw navmesh path to remove unnecessary waypoints and produce natural looking curved or straight motion. The funnel algorithm is the standard method on navmeshes.

Perception system, The component that determines what an agent can currently sense: which enemies are visible, which sounds were heard, which objects are nearby. Results feed the agent's knowledge store.

Perceived vs actual intelligence, The gap between how smart an AI appears and how smart it actually is. Game AI exploits this gap: simple systems appear sophisticated because animations, sound, and timing carry much of the cognitive load.

Perception decision action, The three phase functional loop of an AI agent: gather information from the world, choose what to do with it, then execute the chosen action.

Plan ahead vs react tradeoff, Planners (GOAP, HTN) compute multi step sequences upfront, giving coherent long horizon behavior but incurring planning latency. Reactive systems (BT, FSM) respond immediately but may thrash or lack goal coherence. Hybrid architectures interleave both.

Planner (GOAP), The algorithm that searches the space of possible action sequences to find one that transforms the current world state into a goal state. Typically implemented as A over a state space graph.

Precondition (GOAP), A condition on the world state that must be true before a GOAP action can be selected. Example: "HasWeapon = true" before the Attack action is valid.

Priority force, See force prioritization.

Pursue, A steering behavior where the agent predicts where a moving target will be in the future and seeks that predicted position, rather than the target's current location.

R.

Reaction time handicap, A deliberate delay inserted between when an AI perceives an event and when it acts on it, simulating human response latency and giving players a fair window to react.

Reciprocal agent avoidance, See ORCA.

Regressive (backward) planning, A GOAP planning strategy that starts from the goal state and searches backward through action effects and preconditions to reach the current state. Often explores a smaller search space than forward planning.

Replanning, Discarding a current GOAP plan and invoking the planner again when the world changes enough to invalidate the plan's preconditions. How frequently to replan vs tolerate plan drift is a key design decision.

Response curve / utility curve, A mathematical function (linear, exponential, sigmoid, logistic, etc.) that maps a raw input value (e.g., distance to enemy) to a 0, 1 utility score. Curves let designers shape how a consideration grows or saturates.

Role assignment (squad AI), The process of distributing tactical responsibilities (point man, flanker, suppressor, medic) among squad members, usually based on proximity, capability, or a central or decentralized negotiation.

Rubber banding, A form of DDA in which a trailing player's AI opponents are secretly slowed or weakened and a leading player's opponents are strengthened, keeping the competition close. Named for the elastic band metaphor in racing games.

Running (behavior tree status), The third return status a BT node can return, indicating the action is in progress and should be ticked again next frame. It allows long duration actions without blocking the tree.

S.

Seek, The simplest steering behavior: generate a force pointing directly from the agent toward the target's current position.

Selector (behavior tree), A composite node that ticks children left to right and returns Success as soon as one child succeeds. If all children fail, the selector fails. Also called a fallback node. Models priority ordered alternatives.

Sense think act loop, See perception decision action. The canonical description of an autonomous agent's update cycle.

Sensory memory, The record of what an agent has perceived over recent time. Agents use it to retain knowledge of a target after it leaves the sensor range (via last known position, last heard position, etc.).

Separation (boids), A steering behavior that pushes an agent away from neighbors that are too close, preventing overlap within a flock or crowd.

Sequence (behavior tree), A composite node that ticks children left to right and returns Failure as soon as one child fails. Only returns Success if all children succeed. Models a series of steps that must all complete.

Shared blackboard, A blackboard accessible to multiple agents or AI systems, enabling information sharing (e.g., one agent marks an enemy position; teammates read it).

Spatial query, A question posed against the game environment to find candidate positions or objects meeting tactical criteria. Examples: nearest cover, best overwatch spot, closest health pickup. EQS style systems generalize these queries with scoring.

Squad coordination, Mechanisms that allow multiple AI agents to behave as a coherent team: shared perception, role assignment, coordinated movement, communication of threats.

State (FSM), A distinct mode of behavior an agent can be in (e.g., Patrol, Chase, Attack, Flee). In any given tick, only the active state's logic runs.

State per frame update, The FSM pattern where the active state's update function is called once per game loop iteration, runs its logic, checks transition conditions, and either stays or switches state.

State space (GOAP), The set of all possible world states reachable by applying sequences of actions. GOAP's planner performs A search through this space.

Steering behavior, A function that computes a desired velocity or force pushing an agent toward a local movement goal (seek, flee, arrive, pursue, evade, obstacle avoidance, etc.). Multiple behaviors are blended or prioritized to produce final movement.

Step height, The maximum vertical rise an agent can step over (curbs, low ledges) during navmesh traversal. Geometry taller than step height is treated as a wall.

T.

Tactical query, See spatial query.

Telegraphing, Communicating an enemy's intent to the player before the action executes: a wind up animation, a sound cue, or a targeting reticle. Makes AI feel fair and readable even when it is strong.

Tell, A specific visual or audio signal that forecasts an AI action (e.g., a grunt before a charge). A good tell gives the player just enough time to react.

Tick (behavior tree), One traversal of a behavior tree, initiated from the root each frame (or on a schedule). The tree propagates the tick downward, and each node returns a status upward.

Transition (FSM), A directed link from one state to another, triggered when a condition becomes true. When a transition fires, the current state's exit action runs, then the new state's entry action runs.

Transition condition, The Boolean test that must pass for an FSM transition to fire. Example: "distance to player 5 meters" triggers Chase becomes Attack.

Transition explosion problem, The combinatorial growth of explicit transitions as an FSM gains more states, making it difficult to maintain. Hierarchical FSMs and behavior trees both address this.

U.

Update tick, One execution of the game loop. AI update functions run once per tick, typically at the same rate as physics (30, 120 Hz), sometimes throttled to a lower AI specific rate.

Utility AI, An AI architecture where each possible action is scored by evaluating multiple weighted considerations, and the action with the highest total score is selected each decision cycle.

Utility theory, The decision theoretic idea that agents select actions to maximize expected utility (value). Utility AI in games borrows this framing but applies it heuristically and in real time.

V.

Vision cone, A spatial approximation of an agent's field of view, typically a forward facing cone defined by angle and range. Targets inside the cone are candidates for the more expensive line of sight raycast.

W.

Waypoint graph, A pathfinding representation consisting of manually placed nodes connected by edges, forming a sparse graph over the navigable space. Simpler than navmeshes but requires hand placement and produces less precise movement.

Weighting (utility AI), Multiplying a consideration's score by a designer set coefficient to express how much that factor matters relative to others before aggregation.

Willing suspension of disbelief, The audience's voluntary acceptance that a fictional construct is real enough to engage with emotionally. In game AI, it means players stop noticing the AI is a script and start believing the NPC has intentions.

World state (GOAP), A snapshot of key facts about the game world relevant to AI decisions, represented as a list of key value pairs (e.g., HasWeapon=true, EnemyAlive=true, InCover=false). GOAP actions transform world state.
