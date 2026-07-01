# Game AI — Agents, Pathfinding, and Believable Behavior — Dictionary

Plain-English definitions for every term you will encounter across the Game AI study ladder, from the illusion of intelligence through designing AI that is actually fun.

---

## A

**Accuracy handicap** — A deliberate reduction in how precisely an AI agent aims or acts, applied as a difficulty lever. Lowering accuracy makes agents feel less robotic and gives human players time to react.

**Action (behavior tree leaf)** — A leaf node that performs a concrete operation in the game world, such as moving to a position, playing an animation, or firing a weapon. Actions return Running while in progress and Success or Failure when done.

**Action (GOAP)** — A discrete step an AI can execute, defined by its preconditions (what must be true for it to run) and its effects (how it changes the world state after running). GOAP chains actions together to satisfy a goal.

**Action cost (GOAP)** — A numeric value attached to a GOAP action expressing how expensive or undesirable that action is. The planner prefers cheaper sequences, similar to edge weights in graph search.

**Admissibility (A* heuristic)** — The property that a heuristic never overestimates the true remaining path cost. An admissible heuristic guarantees A* finds the optimal path.

**Agent** — Any autonomous game entity that perceives its environment, decides what to do, and acts on that decision. In game AI the term covers NPCs, enemies, allies, and crowd members.

**Agent radius** — The clearance distance a pathfinding system reserves around an agent so it does not clip through walls or other geometry. Navmesh baking shrinks traversable polygons inward by the agent radius.

**Aggregation (utility AI)** — Combining multiple sub-scores (considerations) into a single utility value, typically by multiplying or averaging them. The aggregation strategy controls how well individual factors compensate for each other.

**Alignment (boids)** — A steering behavior that nudges an agent toward the average velocity of its neighbors, producing the effect of a flock flying in the same direction.

**Appraisal-driven decisions** — An approach in utility AI where each possible action is scored by evaluating how desirable or urgent it is given the current context, rather than following a fixed priority order.

**A* (A-star)** — A best-first graph search algorithm that finds the lowest-cost path between two nodes. It combines Dijkstra's cost-so-far (g) with a heuristic estimate of cost-to-go (h) to focus search efficiently toward the goal.

**Artificial stupidity** — Deliberate limitations built into game AI to make it more entertaining. An AI that always plays optimally is often frustrating or unfair, so designers introduce controlled mistakes.

**Authored behavior** — AI behavior that a designer explicitly programs or scripted, as opposed to behavior that emerges from learning. Most shipping game AI is authored.

---

## B

**Backward planning** — See *regressive planning*.

**Behavior tree (BT)** — A hierarchical control structure for AI, built from composites, decorators, and leaf nodes. Each frame the tree is ticked from the root, and nodes return Success, Failure, or Running to drive traversal.

**Believability** — The quality of AI that makes players accept an NPC as having intentions and awareness, even when the underlying system is simple. Believability is the primary engineering goal in game AI.

**Blackboard** — A shared data store accessible to multiple AI systems or behavior-tree nodes. Nodes read from and write to the blackboard to communicate without direct coupling (e.g., last-known enemy position, current threat level).

**Boids** — Craig Reynolds's 1987 flocking model built from three local rules: separation, alignment, and cohesion. The emergent result mimics the collective motion of birds, fish, and crowds.

**Breadth-first search (BFS)** — A graph search that expands nodes level by level, guaranteeing it finds the path with the fewest edges. It ignores edge costs, so it is not optimal when edges have varying weights.

**BT vs FSM tradeoffs** — Behavior trees offer modularity and easy authoring of complex conditional logic; FSMs are simpler and more predictable for small agent behaviors. BTs scale better but add traversal overhead and are harder to debug when deep.

---

## C

**Carving (navmesh)** — The runtime process of cutting holes in a navmesh around dynamic obstacles (crates, doors, vehicles) so agents do not try to walk through them.

**Central coordination** — A squad AI pattern where a single controller assigns roles and orders to all members. Easier to reason about globally but creates a single point of failure.

**Closed set (A*)** — The collection of nodes A* has already fully evaluated. A node in the closed set will not be re-expanded unless a cheaper path to it is found.

**Cohesion (boids)** — A steering behavior that steers an agent toward the average position of its neighbors, keeping the flock together.

**Composite (behavior tree)** — A node with one or more children that defines a traversal policy: sequence runs children in order until one fails; selector tries children in order until one succeeds.

**Condition (behavior tree leaf)** — A leaf node that tests a fact about the world and immediately returns Success or Failure without side effects (e.g., "Is the enemy visible?").

**Consistency (A* heuristic)** — A stronger property than admissibility: the heuristic satisfies the triangle inequality, meaning the estimated cost from any node never decreases by more than one edge when moving to a neighbor. A consistent heuristic prevents A* from reopening closed nodes.

**Considerations (utility AI)** — Individual factors that each produce a 0–1 score contributing to an action's total utility. Examples: how hungry the agent is, how close an enemy is, how much health remains.

**Cover selection** — The process by which an agent queries the environment for valid cover points (positions shielded from threats) and evaluates them by safety, proximity, and tactical value.

**Current-state variable** — In an FSM, the single variable that records which state is active right now. Each update tick, the FSM runs the logic for that state.

---

## D

**Decentralized coordination** — A squad AI pattern where each member runs its own AI but reads shared state (blackboard, influence map) to self-organize into coherent group behavior without a central controller.

**Decorator (behavior tree)** — A node with exactly one child that modifies how that child's result is interpreted or when it is run (e.g., Inverter flips Success/Failure; Repeater re-ticks the child N times; Cooldown prevents re-entry for a duration).

**Dijkstra's algorithm** — A graph search that finds the lowest-cost path from a source to all reachable nodes. It expands nodes in order of accumulated cost, guaranteeing optimality on non-negative-weight graphs. A* is Dijkstra's with a heuristic added.

**Dynamic difficulty adjustment (DDA)** — A system that automatically tunes AI strength, reaction time, or accuracy in response to measured player performance, keeping challenge in a comfortable range without the player's awareness.

**Dynamic obstacles** — Movable objects in the game world (doors, vehicles, physics props) that can block agent paths at runtime, requiring navmesh carving or local steering to handle them.

**Dual-utility** — A utility AI pattern that first ranks action categories by importance, then scores options within the winning category. This prevents a marginally-higher-scoring low-priority action from beating a high-priority one.

---

## E

**Edge (graph)** — A connection between two nodes representing a traversable link. Edges may be directed (one-way) or undirected, and carry a cost (distance, time, danger).

**Entry action** — Logic executed exactly once when an FSM transitions into a state (e.g., playing a new animation, setting a timer).

**Environment Query System (EQS)** — A family of spatial query tools (popularized by Unreal Engine) that let AI ask questions like "find the five nearest cover points that have line-of-sight to the player." Results are scored and the best candidate is acted on.

**Euclidean heuristic** — An A* heuristic that estimates remaining cost as the straight-line distance to the goal. Admissible on grids where diagonal movement is allowed and cheaper than or equal to the actual cost.

**Exit action** — Logic executed exactly once when an FSM leaves a state (e.g., cancelling a reload animation, clearing a target reference).

---

## F

**F.E.A.R. case study** — First Encounter Assault Recon (2005) used GOAP for its enemy AI, demonstrating that planning-based agents could produce tactically sophisticated, emergent behavior (flanking, suppression, room-clearing) without hand-authored scripts for every scenario.

**f cost (A*)** — The total estimated path cost through a node: f = g + h. A* always expands the open-set node with the lowest f score.

**Fallback node** — See *selector*.

**Finite State Machine (FSM)** — A control model in which an agent is always in exactly one of a finite set of states, transitions between states when conditions are met, and runs state-specific logic each tick.

**Flocking** — Emergent group motion produced by boids rules (separation, alignment, cohesion) applied locally to each agent. No central controller is needed.

**Force blending** — A steering approach that sums all active steering forces (weighted) into a single resulting velocity. Simple but can cause conflicting forces to cancel, leading to paralysis.

**Force prioritization** — A steering approach that ranks behaviors by priority and satisfies higher-priority behaviors first, only adding lower-priority forces if budget remains. Avoids the cancellation problem of force blending.

**Funnel algorithm** — A post-processing step that converts a raw navmesh portal sequence into a smooth, tight path that hugs convex corners rather than passing through polygon centers.

---

## G

**g cost (A*)** — The accumulated real cost from the start node to the current node along the best known path so far.

**Game loop** — The central repeating cycle of a game: process input, update game state (AI, physics, logic), render. AI update functions are called once per iteration of this loop.

**Game AI** — The collection of techniques used to give non-player characters the appearance of intelligent, purposeful behavior. Distinct from academic machine learning: game AI prioritizes runtime performance, predictability, and designer control.

**Goal (GOAP)** — A desired world state an agent wants to achieve. The planner finds a sequence of actions whose combined effects satisfy the goal's conditions.

**Goal-oriented action planning (GOAP)** — An AI architecture where an agent defines goals and available actions with preconditions and effects, and an A*-like planner automatically finds the cheapest action sequence to achieve the goal.

**Graph search** — Any algorithm that systematically explores a graph of nodes and edges to find a path or optimal solution. BFS, Dijkstra, and A* are all graph searches.

**Grid map** — A pathfinding representation that divides the world into uniform cells (tiles), each marked walkable or blocked. Simple to implement but memory-intensive and resolution-dependent.

---

## H

**h cost (A*)** — The heuristic estimate of the remaining cost from the current node to the goal. Must be admissible for A* to guarantee optimality.

**Hearing (perception)** — A stimulus-based perception channel where sounds (footsteps, gunshots, voiced dialogue) are broadcast as events. Agents within range and with unobstructed hearing register the stimulus.

**Hierarchical pathfinding** — A two-level approach where a high-level planner finds a coarse route between regions (e.g., navmesh sectors), then a local planner handles detailed movement within each region. Scales to large worlds with far lower cost than flat A*.

**Hierarchical state machine (HSM)** — An FSM extension where states can themselves contain sub-FSMs. A superstate transition applies to all its substates, dramatically reducing the number of explicit transitions needed.

**Hierarchical task network (HTN)** — A planning method that decomposes high-level tasks into subtasks recursively until primitive actions are reached. More structured than GOAP; designers control the decomposition hierarchy directly.

**Heuristic** — An estimate function used in A* to guide search toward the goal without exploring every node. A good heuristic is fast to compute and tightly estimates the true remaining cost.

---

## I

**Influence map** — A grid or spatial structure overlaid on the game world where each cell accumulates a numeric value (e.g., threat, safety, ally presence). Agents sample the map for tactical decisions such as flanking routes or retreat directions.

**Infinite Axis Utility System (IACUS / Dave Mark's model)** — A utility AI framework where actions are scored by multiplying normalized consideration scores across an arbitrary number of axes (dimensions). Named for its extensibility to any number of considerations.

---

## K

**Kinematic movement** — Agent movement that directly sets position and velocity each frame, ignoring mass and inertia. Simple and predictable; used when physical realism is unnecessary.

**Knowledge representation** — How an AI agent stores what it knows about the world: facts about itself, remembered percepts, beliefs about other entities. Well-structured knowledge enables smarter decisions.

---

## L

**Last-known position (LKP)** — The location where an agent last perceived a target. When the target leaves perception range, the agent remembers the LKP and may investigate or predict where the target went.

**Learned behavior** — Agent behavior produced by machine learning (reinforcement learning, imitation learning, etc.) rather than hand-authored logic. Increasingly used for locomotion and animation blending; still rare for high-level game AI.

**Level-of-detail AI (LOD AI)** — A system that reduces AI computation for agents far from the player or camera: running cheaper update rates, simplified FSMs, or no per-frame logic at all. Essential for large open worlds with many agents.

**Line-of-sight (LOS) raycast** — A visibility test that casts a ray from an agent's eye position toward a target and checks whether geometry blocks it. The primary mechanism for vision checks in game AI.

**Local navigation** — The layer of movement that handles immediate obstacle avoidance and steering, operating independently of the global pathfinding route (which gives the general direction to travel).

---

## M

**Manhattan heuristic** — An A* heuristic that estimates remaining cost as the sum of horizontal and vertical grid steps. Admissible on 4-directional grids where diagonal movement is not allowed.

**Machine learning (ML) in games** — Statistical techniques (neural networks, reinforcement learning) that derive behavior from data or reward signals. Distinct from traditional game AI: ML is used selectively due to cost and opacity.

**Modularity (behavior trees)** — The property that BT subtrees can be developed, tested, and reused independently. A subtree encapsulating "search building" can be plugged into any agent that needs that capability.

---

## N

**Navigation mesh (navmesh)** — A set of convex polygons that covers all walkable surfaces in a level. Agents pathfind over polygon adjacency graphs, giving more accurate and efficient routing than grids.

**Navmesh baking** — The offline (or semi-offline) process of analyzing level geometry and generating a navmesh. Parameters like agent radius, step height, and slope angle control which surfaces are included.

**Node (graph)** — A discrete location or state in a graph. In pathfinding, nodes represent positions the agent can occupy (tile centers, navmesh polygon centers, waypoints).

**NPC (non-player character)** — Any game character not controlled by the human player. The primary target of game AI techniques.

**Normalization (utility AI)** — Scaling raw scores into the 0–1 range so that considerations with different units and magnitudes can be combined meaningfully.

---

## O

**Off-mesh link** — A manually or procedurally authored connection in a navmesh that bridges surfaces agents cannot walk between automatically (a jump across a gap, climbing a ladder, opening a door). The agent triggers a special animation or teleport when traversing it.

**Open set (A*)** — The priority queue of nodes A* has discovered but not yet fully evaluated, ordered by f cost. The node with the lowest f is always expanded next.

**Optimality** — Finding the provably best (lowest cost) solution. Optimal pathfinding guarantees shortest paths; optimal AI decisions guarantee highest-payoff actions. Game AI often trades optimality for believability or performance.

**ORCA (Optimal Reciprocal Collision Avoidance)** — A local multi-agent avoidance algorithm in which each agent independently computes velocity obstacles caused by neighbors and selects a velocity that avoids collisions without central coordination. RVO (Reciprocal Velocity Obstacles) is the foundational formulation; ORCA is its refinement.

---

## P

**Path following** — A steering behavior that generates forces keeping an agent moving along a predetermined path, typically by finding the nearest path point and seeking ahead of it.

**Path reconstruction** — After A* finds the goal node, working backward through each node's parent pointer to produce the ordered list of nodes forming the path.

**Path smoothing** — Post-processing a raw navmesh path to remove unnecessary waypoints and produce natural-looking curved or straight motion. The funnel algorithm is the standard method on navmeshes.

**Perception system** — The component that determines what an agent can currently sense: which enemies are visible, which sounds were heard, which objects are nearby. Results feed the agent's knowledge store.

**Perceived vs actual intelligence** — The gap between how smart an AI appears and how smart it actually is. Game AI exploits this gap: simple systems appear sophisticated because animations, sound, and timing carry much of the cognitive load.

**Perception-decision-action** — The three-phase functional loop of an AI agent: gather information from the world, choose what to do with it, then execute the chosen action.

**Plan-ahead vs react tradeoff** — Planners (GOAP, HTN) compute multi-step sequences upfront, giving coherent long-horizon behavior but incurring planning latency. Reactive systems (BT, FSM) respond immediately but may thrash or lack goal coherence. Hybrid architectures interleave both.

**Planner (GOAP)** — The algorithm that searches the space of possible action sequences to find one that transforms the current world state into a goal state. Typically implemented as A* over a state-space graph.

**Precondition (GOAP)** — A condition on the world state that must be true before a GOAP action can be selected. Example: "HasWeapon = true" before the Attack action is valid.

**Priority force** — See *force prioritization*.

**Pursue** — A steering behavior where the agent predicts where a moving target will be in the future and seeks that predicted position, rather than the target's current location.

---

## R

**Reaction time handicap** — A deliberate delay inserted between when an AI perceives an event and when it acts on it, simulating human response latency and giving players a fair window to react.

**Reciprocal agent avoidance** — See *ORCA*.

**Regressive (backward) planning** — A GOAP planning strategy that starts from the goal state and searches backward through action effects and preconditions to reach the current state. Often explores a smaller search space than forward planning.

**Replanning** — Discarding a current GOAP plan and invoking the planner again when the world changes enough to invalidate the plan's preconditions. How frequently to replan vs tolerate plan drift is a key design decision.

**Response curve / utility curve** — A mathematical function (linear, exponential, sigmoid, logistic, etc.) that maps a raw input value (e.g., distance to enemy) to a 0–1 utility score. Curves let designers shape how a consideration grows or saturates.

**Role assignment (squad AI)** — The process of distributing tactical responsibilities (point man, flanker, suppressor, medic) among squad members, usually based on proximity, capability, or a central or decentralized negotiation.

**Rubber-banding** — A form of DDA in which a trailing player's AI opponents are secretly slowed or weakened and a leading player's opponents are strengthened, keeping the competition close. Named for the elastic-band metaphor in racing games.

**Running (behavior tree status)** — The third return status a BT node can return, indicating the action is in progress and should be ticked again next frame. It allows long-duration actions without blocking the tree.

---

## S

**Seek** — The simplest steering behavior: generate a force pointing directly from the agent toward the target's current position.

**Selector (behavior tree)** — A composite node that ticks children left-to-right and returns Success as soon as one child succeeds. If all children fail, the selector fails. Also called a fallback node. Models priority-ordered alternatives.

**Sense-think-act loop** — See *perception-decision-action*. The canonical description of an autonomous agent's update cycle.

**Sensory memory** — The record of what an agent has perceived over recent time. Agents use it to retain knowledge of a target after it leaves the sensor range (via last-known position, last-heard position, etc.).

**Separation (boids)** — A steering behavior that pushes an agent away from neighbors that are too close, preventing overlap within a flock or crowd.

**Sequence (behavior tree)** — A composite node that ticks children left-to-right and returns Failure as soon as one child fails. Only returns Success if all children succeed. Models a series of steps that must all complete.

**Shared blackboard** — A blackboard accessible to multiple agents or AI systems, enabling information sharing (e.g., one agent marks an enemy position; teammates read it).

**Spatial query** — A question posed against the game environment to find candidate positions or objects meeting tactical criteria. Examples: nearest cover, best overwatch spot, closest health pickup. EQS-style systems generalize these queries with scoring.

**Squad coordination** — Mechanisms that allow multiple AI agents to behave as a coherent team: shared perception, role assignment, coordinated movement, communication of threats.

**State (FSM)** — A distinct mode of behavior an agent can be in (e.g., Patrol, Chase, Attack, Flee). In any given tick, only the active state's logic runs.

**State-per-frame update** — The FSM pattern where the active state's update function is called once per game loop iteration, runs its logic, checks transition conditions, and either stays or switches state.

**State space (GOAP)** — The set of all possible world states reachable by applying sequences of actions. GOAP's planner performs A* search through this space.

**Steering behavior** — A function that computes a desired velocity or force pushing an agent toward a local movement goal (seek, flee, arrive, pursue, evade, obstacle avoidance, etc.). Multiple behaviors are blended or prioritized to produce final movement.

**Step height** — The maximum vertical rise an agent can step over (curbs, low ledges) during navmesh traversal. Geometry taller than step height is treated as a wall.

---

## T

**Tactical query** — See *spatial query*.

**Telegraphing** — Communicating an enemy's intent to the player before the action executes: a wind-up animation, a sound cue, or a targeting reticle. Makes AI feel fair and readable even when it is strong.

**Tell** — A specific visual or audio signal that forecasts an AI action (e.g., a grunt before a charge). A good tell gives the player just enough time to react.

**Tick (behavior tree)** — One traversal of a behavior tree, initiated from the root each frame (or on a schedule). The tree propagates the tick downward, and each node returns a status upward.

**Transition (FSM)** — A directed link from one state to another, triggered when a condition becomes true. When a transition fires, the current state's exit action runs, then the new state's entry action runs.

**Transition condition** — The Boolean test that must pass for an FSM transition to fire. Example: "distance to player < 5 meters" triggers Chase → Attack.

**Transition-explosion problem** — The combinatorial growth of explicit transitions as an FSM gains more states, making it difficult to maintain. Hierarchical FSMs and behavior trees both address this.

---

## U

**Update tick** — One execution of the game loop. AI update functions run once per tick, typically at the same rate as physics (30–120 Hz), sometimes throttled to a lower AI-specific rate.

**Utility AI** — An AI architecture where each possible action is scored by evaluating multiple weighted considerations, and the action with the highest total score is selected each decision cycle.

**Utility theory** — The decision-theoretic idea that agents select actions to maximize expected utility (value). Utility AI in games borrows this framing but applies it heuristically and in real-time.

---

## V

**Vision cone** — A spatial approximation of an agent's field of view, typically a forward-facing cone defined by angle and range. Targets inside the cone are candidates for the more expensive line-of-sight raycast.

---

## W

**Waypoint graph** — A pathfinding representation consisting of manually placed nodes connected by edges, forming a sparse graph over the navigable space. Simpler than navmeshes but requires hand-placement and produces less precise movement.

**Weighting (utility AI)** — Multiplying a consideration's score by a designer-set coefficient to express how much that factor matters relative to others before aggregation.

**Willing suspension of disbelief** — The audience's voluntary acceptance that a fictional construct is real enough to engage with emotionally. In game AI, it means players stop noticing the AI is a script and start believing the NPC has intentions.

**World state (GOAP)** — A snapshot of key facts about the game world relevant to AI decisions, represented as a list of key-value pairs (e.g., HasWeapon=true, EnemyAlive=true, InCover=false). GOAP actions transform world state.
