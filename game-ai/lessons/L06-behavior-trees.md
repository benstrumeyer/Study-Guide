# L06 — Behavior Trees: Reactive Decisions That Scale

> **The FSM killer**: Behavior trees give you the clean logic of a flowchart, the reactivity of a live sensor, and the reusability of Lego bricks — all in one structure that actually scales past a dozen states.

**Tier:** Intermediate  ·  **Lesson handle:** Convert your rung-2 FSM into a behavior tree, show how a selector-over-sequences encodes the same patrol/chase/attack logic, and explain why the Running status is what makes a behavior tree reactive.

---

## Intuition

Picture a corporate org chart — but one that actually makes decisions.

At the top is the CEO node. Every frame, a message arrives at the CEO's desk: "What should we do?" The CEO doesn't answer directly. Instead, she delegates downward to her direct reports, one at a time, left to right. Each report either handles the request and reports back "Success," says "I can't handle this, try someone else" (Failure), or says "I'm working on it, check back next frame" (Running). The CEO collects those responses and summarizes upward according to simple rules that depend on what kind of manager she is.

That's the entire behavior tree execution model. The "CEO" is your root node. The "direct reports" are child nodes. The rules for how a manager node summarizes its children's results are what make it a **Sequence** or a **Selector**. The individual workers who do actual things — check a condition, fire a weapon, play an animation — are the **leaf nodes**. And the three-word vocabulary (Success, Failure, Running) is the whole language they speak.

Now here's the twist that makes behavior trees interesting compared to the FSMs you built in Rung 2: an FSM keeps track of where it is. It has a current state and transitions between states. A behavior tree has no memory of where it was — every single frame, execution starts at the root and flows downward until a leaf returns Running or the whole tree completes. It doesn't remember where it was last frame. Instead, it re-evaluates every condition it encounters on the way down.

That re-evaluation is not a bug. It is the core feature. It means your NPC can be interrupted mid-action the moment conditions change, without you having to wire up any explicit transition. The tree is always asking "given the world right now, what should I be doing?" — not "where was I and where do I go next?"

---

## What's Actually Happening

### The Three Node Types

Behavior tree nodes fall into three families. Understanding each one precisely is the whole game.

**Leaf nodes** are the bottom of the tree. They do real work or ask real questions about the world. There are two kinds:

- **Condition nodes** ask a yes/no question about the world state. "Is the player within 10 meters?" "Does my ammunition count exceed zero?" "Is the door locked?" They do not change anything. They just check, and they return Success if the answer is yes, or Failure if the answer is no. They never return Running — conditions are instant.

- **Action nodes** do something. "Move toward the player." "Fire weapon." "Open door." "Play idle animation." They may take multiple frames. While they're working, they return Running. When they finish, they return Success or Failure. An action node that moves a character toward a waypoint returns Running every frame until the character arrives, then returns Success. If something makes arrival impossible — a wall appears, the character dies — it returns Failure.

**Composite nodes** are the managers. They have one or more children and define rules for how to process them. The two foundational composites are:

- **Sequence** (often drawn as a box with "→" or depicted as a row of nodes): runs children left to right, and succeeds only if all children succeed. The moment one child fails, the sequence stops and reports Failure without running the remaining children. Think "AND": condition A AND condition B AND action C. Like a recipe — if any step fails, you stop cooking and declare the dish ruined.

- **Selector** (often drawn as "?" or a box with branches): runs children left to right, and succeeds as soon as one child succeeds. The moment one child succeeds, the selector stops and reports Success. If all children fail, the selector reports Failure. Think "OR": try option A, OR try option B, OR try option C. Like a troubleshooter's checklist — try the first fix, and if it works, stop; otherwise try the next.

**Decorator nodes** are wrappers with exactly one child. They modify that child's behavior or result in some way. Common examples:

- **Inverter**: flips Success to Failure and vice versa. Turns a condition into its negation.
- **Repeater**: runs the child repeatedly, either a fixed number of times or until it fails.
- **Succeeder**: always reports Success regardless of what the child returns — useful for optional steps you don't want to abort a sequence.
- **Cooldown** / **Timer**: prevents the child from ticking more often than a specified interval.

### The Tick

The engine calls the root node once per frame (or at whatever rate you choose). This call is called a **tick**. The tick propagates downward through the tree according to each node's rules. Eventually some leaf node returns Running (it's still working), Success (it finished), or Failure (it can't do the task). That result propagates back up through composites, which combine results according to their rules, until the root node receives a final status for this frame.

Here is the key rule for Running: **when a leaf returns Running, its parent composite typically remembers which child was Running and resumes from that child on the next tick** — rather than re-evaluating from the leftmost child. This is called **stateful** or **memory** execution. Some behavior tree implementations are *stateless* (restart every sequence from the beginning every tick), but stateful execution is far more common in games because it's more efficient and produces smoother behavior.

However — and this is subtle — in a **reactive** behavior tree, higher-priority conditions at the top of the tree are still re-evaluated every tick even when a lower node is Running. If a high-priority condition that was previously Failing suddenly Succeeds (the player just entered attack range), the tree can abort the currently-Running action and switch to the higher-priority branch. This is called **preemption** or **interruption**, and it's implemented via special composite types:

- **Priority Selector** (the default selector in many implementations): checks children from left to right every tick, and re-evaluates even when a child is already Running. If a higher-priority (more leftward) child now succeeds where it previously failed, it preempts the current Running child.

- Some trees distinguish between composites that preempt (reactive) and those that don't (memory), giving designers explicit control over which decisions can be interrupted mid-execution.

### The Blackboard

A behavior tree by itself has no shared memory. Leaf nodes need to read and write information — "where is the player?", "what is my current health?", "which waypoint am I heading toward?" — and composite nodes often need to share information between their children (a condition that detects an enemy needs to communicate the enemy's position to the action that pursues it).

The solution is the **blackboard**: a shared key-value store, typically one per agent, that all nodes in the tree can read and write. A condition node writes `enemy_ref = player_object` when it detects the player. An action node downstream reads `enemy_ref` to know who to shoot at. The blackboard is not part of the tree structure — it's a side channel, like a whiteboard in a room full of people making decisions together.

Blackboard entries commonly include:
- References to detected entities (enemies, items, allies)
- Computed values (distance to target, current health fraction)
- Flags set by actions ("door has been opened", "alarm has been raised")
- Planned waypoints or paths from pathfinding actions

Blackboards can be scoped. Some implementations support a local blackboard per tree instance, a shared blackboard for a squad, and a global blackboard for world-state. Nodes declare which blackboard scope they read from and write to.

### Sequence and Selector as Logic Gates

It helps to see the logic encoded in a subtree written out explicitly. Consider this small tree:

```
Selector
├── Sequence  [Attack Branch]
│   ├── Condition: CanSeePlayer?
│   ├── Condition: InAttackRange?
│   └── Action: FireWeapon
└── Sequence  [Chase Branch]
    ├── Condition: CanSeePlayer?
    └── Action: MoveTowardPlayer
```

Read the Selector first: "Try the Attack Branch. If it fails, try the Chase Branch."

Read the Attack Branch: "CanSeePlayer AND InAttackRange AND FireWeapon. All three must succeed."

- If the player is not visible: CanSeePlayer returns Failure, the Attack Sequence immediately fails, the Selector moves on to the Chase Branch.
- If the player is visible but out of range: CanSeePlayer succeeds, InAttackRange fails, the Attack Sequence fails, the Selector moves on to Chase.
- If the player is visible and in range: both conditions succeed, FireWeapon starts returning Running each frame. The Attack Sequence returns Running. The Selector returns Running. Done for this tick.

Read the Chase Branch: "CanSeePlayer AND MoveTowardPlayer."

- If the player is not visible at all: CanSeePlayer fails, Chase Sequence fails, Selector fails — the agent does nothing (or falls through to a third branch, like Patrol).

This pattern — a **Selector over Sequences**, where each Sequence represents a "mode" of behavior with its conditions as guards — is the foundational BT design idiom. It directly encodes the same logic as an FSM but without explicit state variables or transition wires.

### The Running Status and Reactivity

Let's be very precise about why Running makes behavior trees reactive in a way FSMs are not.

In an FSM, once you are in the Chase state, you stay in the Chase state until an explicit transition rule fires. You might check those transitions every frame, but the locus of control is the state itself — it decides when to leave. Reactivity has to be designed state by state.

In a behavior tree, every tick starts at the root. Even if MoveTowardPlayer was Running last frame, this frame the Selector first checks the Attack Branch — specifically, it re-evaluates CanSeePlayer and InAttackRange. If the player stepped into attack range during the last frame, InAttackRange now returns Success, the Attack Sequence succeeds through its conditions, and FireWeapon begins — *preempting the chase that was underway*. You didn't write any "if chasing and player enters range, switch to attacking" transition. The tree structure provided it automatically.

This is the core claim about behavior trees: **reactivity is structural, not programmatic**. You encode priority by left-to-right ordering in a Selector, and the tick mechanism handles the rest.

The cost of this reactivity is that you must be careful about what happens to a preempted action. If MoveTowardPlayer was Running and gets interrupted, does it clean up properly? (Cancel the pathfinding request, clear the blackboard entry for the planned path?) Most BT frameworks address this with an **on-abort** callback that runs when a Running node is preempted. Getting those callbacks right is one of the main sources of bugs in behavior tree implementations.

```mermaid
sequenceDiagram
    participant Root as Selector
    participant Atk as Attack Sequence
    participant Chase as Chase Sequence
    Root->>Atk: tick
    Atk->>Root: Failure, out of range
    Root->>Chase: tick
    Chase->>Root: Running, MoveToward
    Note over Root: next tick, player enters attack range
    Root->>Atk: tick
    Atk->>Root: Running, FireWeapon
    Root->>Chase: on_abort
```
*The Selector re-checks Attack from the top every tick, so a newly-succeeding higher branch preempts the Running Chase branch without any transition being written.*

### BT vs FSM: The Tradeoff Map

Behavior trees did not replace FSMs because FSMs are wrong. They replaced them for a specific class of problem: complex NPC logic that would require dozens of states and hundreds of explicit transitions in an FSM.

**Where behavior trees win:**

- **Scalability.** Adding a new behavior to an FSM means adding transitions from every potentially-adjacent state. Adding a new branch to a BT is local — you add a subtree without touching anything else.
- **Readability at scale.** A BT with 50 leaf nodes is still readable as a hierarchy. A 50-state FSM's transition graph is typically a hairball.
- **Modularity and reuse.** You can define a subtree (e.g., "reload weapon when ammo low") and attach it to multiple trees or multiple positions in the same tree. Reusing states in an FSM is awkward.
- **Reactivity without explicit transitions.** The tick-from-root model handles priority-based interruption structurally.

**Where FSMs still win:**

- **Very small state spaces.** A door that is Open, Closed, or Locked doesn't need a behavior tree. An FSM is clearer and faster.
- **Strict transition logic.** When transitions need complex guards that consider history (e.g., "only go to state B if we came from state A through state C"), FSMs can express this more directly.
- **Animation state machines.** Animation layers often use FSMs because animation transitions have directional constraints and blending properties that map naturally to FSM edges. (Unreal's Animation Blueprints, Unity's Animator — these are FSMs, not BTs.)
- **Network replication.** Replicating a current-state enum is trivial. Replicating a running behavior tree cleanly requires more infrastructure.

In practice, shipped games often combine both: a behavior tree drives high-level decisions, and the leaf actions might internally use small FSMs or animations state machines for their own transitions.

---

## The Workflow (copy this)

This is the process for building behavior tree logic for a new NPC type from scratch.

**1. Write out the NPC's behaviors as a priority list.**

In plain English, list what the NPC should do in descending order of urgency:
- Attack if player is visible and in range
- Chase if player is visible but out of range
- Investigate last known position if player was recently seen
- Patrol between waypoints otherwise

**2. Identify conditions and actions separately.**

Go through the list and pull out every check (condition) and every doable thing (action):
- Conditions: CanSeePlayer, InAttackRange, HasLastKnownPosition, ...
- Actions: FireWeapon, MoveToPlayer, MoveToLastKnownPosition, PatrolToNextWaypoint, ...

**3. Build each behavior as a Sequence.**

For each item in your priority list, build a Sequence whose leftmost children are the conditions that must hold for this behavior to apply, followed by the action:

```
Sequence [Attack]
  CanSeePlayer
  InAttackRange
  FireWeapon

Sequence [Chase]
  CanSeePlayer
  MoveToPlayer

Sequence [Investigate]
  HasLastKnownPosition
  MoveToLastKnownPosition
  ClearLastKnownPosition

Sequence [Patrol]
  PatrolToNextWaypoint
```

**4. Wire sequences under a root Selector.**

The Selector tries each Sequence in priority order (highest priority on the left):

```
Selector [Root]
  Sequence [Attack]
  Sequence [Chase]
  Sequence [Investigate]
  Sequence [Patrol]
```

**5. Identify what needs the blackboard.**

Any value that needs to flow from a condition to an action goes on the blackboard. In the example: the condition CanSeePlayer writes `target_entity` to the blackboard; MoveToPlayer reads `target_entity`. Document every key, its type, and which nodes write/read it.

**6. Handle multi-frame actions explicitly.**

For each action node that takes more than one frame: confirm it returns Running while working, Success when done, and Failure if it can't complete. Confirm it has an abort handler that cleans up if it's interrupted.

**7. Test one branch at a time.**

Disable all branches except one. Verify the conditions correctly return Success/Failure under the expected world states. Verify the action returns Running, then Success/Failure at the right moments. Re-enable branches one at a time, checking that priority preemption works as expected.

**8. Add decorators for special cases.**

After the main logic is verified, layer in decorators: cooldowns on expensive actions, limiters on attack rate, inverters on negative conditions.

---

## Produce the Artifact

Your lesson handle: **Convert your Rung 2 FSM into a behavior tree, show how a selector-over-sequences encodes the same patrol/chase/attack logic, and explain why the Running status is what makes a behavior tree reactive.**

Here is how to produce it, step by step.

### Step 1: Write down your Rung 2 FSM

Write out your FSM from Rung 2 (or reconstruct one if you don't have it). It should have at minimum:

- States: Patrol, Chase, Attack
- Transitions:
  - Patrol → Chase: player enters detection radius
  - Chase → Attack: player enters attack radius
  - Attack → Chase: player leaves attack radius
  - Chase → Patrol: player leaves detection radius (usually after a timeout)

In pseudocode notation:

```
state = PATROL

update():
  if state == PATROL:
    move_along_patrol_path()
    if player_in_detection_range():
      state = CHASE

  elif state == CHASE:
    move_toward(player)
    if player_in_attack_range():
      state = ATTACK
    elif not player_in_detection_range():
      state = PATROL

  elif state == ATTACK:
    fire_at(player)
    if not player_in_attack_range():
      state = CHASE
```

Count the transitions: 4 explicit conditional branches wiring states together.

### Step 2: Build the equivalent BT

Now express the same logic as a behavior tree. The key insight is that the FSM's priority ("attack takes precedence over chase, chase takes precedence over patrol") is encoded in the left-to-right order of sequences under a selector.

```
Selector [Root]
├── Sequence [Attack Branch]
│   ├── Condition: IsPlayerInAttackRange?      → reads player_ref from blackboard
│   └── Action: FireAt(player_ref)             → returns Running while firing
├── Sequence [Chase Branch]
│   ├── Condition: IsPlayerInDetectionRange?   → writes player_ref to blackboard on success
│   └── Action: MoveToward(player_ref)         → returns Running while moving
└── Action: PatrolToNextWaypoint               → always available as fallback
```

Note what disappeared: there are no state variables, no explicit transitions, no "if state == X, go to Y." The transitions are implicit in the selector's evaluation order.

### Step 3: Trace through a scenario

Trace through what happens when the player walks from out of range into detection range and then into attack range.

**Tick 1, player far away:**
- Root Selector tries Attack Branch → IsPlayerInAttackRange? → Failure. Attack Branch fails.
- Root Selector tries Chase Branch → IsPlayerInDetectionRange? → Failure. Chase Branch fails.
- Root Selector tries PatrolToNextWaypoint → Running.
- Root returns Running. Agent is patrolling.

**Tick N, player enters detection range:**
- Root Selector tries Attack Branch → IsPlayerInAttackRange? → Failure. Attack Branch fails.
- Root Selector tries Chase Branch → IsPlayerInDetectionRange? → **Success** (writes player_ref). MoveToward starts → Running. Chase Branch returns Running.
- Root returns Running. Agent starts chasing. **PatrolToNextWaypoint is never called this tick** — it gets preempted structurally.

**Tick M, player enters attack range:**
- Root Selector tries Attack Branch → IsPlayerInAttackRange? → **Success**. FireAt starts → Running. Attack Branch returns Running.
- **The Chase Branch is never tried this tick.** Root returns Running. Agent is attacking. The MoveToward action was preempted.

No transition code was written. No `state = ATTACK` line exists anywhere.

### Step 4: Explain the Running status in writing

Write a short paragraph (in your notes, a document, or out loud to a rubber duck) that answers: why does Running make this reactive?

A good answer looks like: "Running is what keeps a multi-frame action alive across ticks. Without Running, every action would have to complete in one frame. But Running alone isn't enough for reactivity — what matters is that the Selector still evaluates from the highest-priority branch every tick, even when a lower branch is Running. This means if the Attack Branch's conditions become true while the Chase Branch is Running, the Selector picks Attack and the Chase is preempted — automatically, without any transition wiring. Running is the mechanism; the Selector is the policy."

If you can write that paragraph fluently, you have internalized this rung.

---

## Pitfalls

**1. Putting expensive computation in condition nodes that tick every frame.**

Every tick, every condition node on the path from root to the currently-Running node gets evaluated. If your condition node runs a full pathfinding query or a broad physics overlap test, that's every frame, even when the result won't change.

*Fix:* Keep condition nodes cheap. Cache expensive query results on the blackboard and refresh them at a controlled rate (using a Cooldown decorator on the action that updates the blackboard, or using a separate sensory system that writes to the blackboard asynchronously). The condition node only reads the blackboard — it doesn't recompute.

**2. Actions that don't handle interruption.**

An action returns Running while it works. If a higher-priority branch preempts it, the framework should call the action's abort/cleanup method. If you forget to implement that, the action's side effects linger: a movement command stays active, an animation plays forever, a sound loops.

*Fix:* Every multi-frame action node must implement three methods: `on_start`, `on_tick`, and `on_abort`. The `on_abort` cleans up exactly what `on_start` set up. Treat it as mandatory, not optional.

**3. Conditions that have side effects.**

A condition node should only read state, never write it. If a condition both detects an enemy and writes the waypoint path to the blackboard, you now have a node that does two things, and you've broken the clean separation between checking and doing.

*Fix:* Condition nodes read only. If detection needs to write to the blackboard, make it an action node that returns Success/Failure based on whether it found a target. Then put it at the start of a sequence as a "sensing action."

**4. Building a flat list of sequences instead of a hierarchy.**

It's tempting to put 15 sequences under one root selector and call it done. This becomes unmaintainable fast — it's just a priority list in tree clothing, with no modularity.

*Fix:* Group related sequences into sub-trees and give those sub-trees a composite root. "Combat behavior" becomes a subtree with its own internal priority ordering, and "non-combat behavior" becomes another. The root selector chooses between them. This is where BT's modularity actually pays off.

**5. Forgetting about the "no memory" re-evaluation cost.**

If your selector re-evaluates from the top every tick and you have 20 condition nodes before you reach the currently-Running action, you're running 20 condition checks every frame for an agent that's just walking a patrol path.

*Fix:* Use stateful composites (memory sequences/selectors) where re-evaluation from scratch every tick is not needed. Reserve reactive/priority selectors for the branches where preemption matters. Profile before optimizing — with cheap conditions and a reasonable number of agents, this is rarely a bottleneck.

**6. Encoding state in the tree structure instead of the blackboard.**

Some designers try to simulate FSM-like "current state" by having actions set flags that lock out other branches. This defeats the whole point of a behavior tree.

*Fix:* State goes on the blackboard. The tree structure encodes logic and priority. The blackboard holds values. Keep them separate.

**7. Making the tree too deep without testing intermediate layers.**

A tree with 8 levels of nesting is hard to debug. When something goes wrong, you don't know which level is misbehaving.

*Fix:* Test each subtree in isolation before composing them. Most BT frameworks let you run any subtree as a root for debugging purposes. Use this relentlessly.

---

## Terms Used

- **Behavior tree (BT):** A hierarchical structure of nodes that an AI agent evaluates each frame (tick) to determine its behavior. Nodes return Success, Failure, or Running.

- **Tick:** A single evaluation pass through the behavior tree, initiated at the root. Typically called once per frame or at a fixed AI update rate.

- **Leaf node:** A node with no children. Either a Condition (reads world state, returns Success or Failure instantly) or an Action (performs work, may return Running across multiple ticks).

- **Condition node:** A leaf that asks a yes/no question about the world. Returns Success (yes) or Failure (no). Has no side effects.

- **Action node:** A leaf that does something in the world. Returns Running while working, Success when complete, Failure if unable to complete.

- **Composite node:** A node with one or more children that defines rules for combining their results. The two primary types are Sequence and Selector.

- **Sequence:** A composite that runs children left to right and succeeds only if all children succeed. Fails as soon as one child fails. Encodes "AND" logic.

- **Selector (Fallback):** A composite that runs children left to right and succeeds as soon as one child succeeds. Fails only if all children fail. Encodes "OR" logic.

- **Decorator:** A composite with exactly one child that modifies the child's behavior or result (e.g., Inverter, Repeater, Cooldown, Succeeder).

- **Success / Failure / Running:** The three-value status returned by every node. Running indicates multi-frame work is in progress.

- **Running status:** Signals that an action is still executing. It spans ticks, keeping the action alive across frames while preventing the tree from selecting a different branch in that moment — unless a higher-priority branch preempts it.

- **Preemption (interruption):** When a higher-priority branch begins succeeding, causing the currently-Running lower-priority action to be aborted. Handled by the Selector re-evaluating from its leftmost child every tick.

- **Blackboard:** A shared key-value store (typically one per agent) that all nodes in the tree can read and write. Allows conditions to communicate detected information to downstream actions.

- **Selector-over-sequences:** The foundational BT design idiom in which a root Selector chooses between several child Sequences, each representing a behavioral mode guarded by conditions. Directly encodes priority-ordered decision logic.

- **Stateful (memory) execution:** When a composite node remembers which child was Running last tick and resumes from that child, rather than re-evaluating from the leftmost child. Contrasted with stateless execution.

- **Reactive behavior tree:** A BT that re-evaluates higher-priority conditions every tick even when a lower-priority action is Running, enabling preemption.

- **on_abort callback:** A method called on a Running action node when it is preempted. Should undo any side effects set up by the action's start. Essential for clean interruption handling.

---

## Going Deeper

**Practice exercises before moving on:**

1. Implement the FSM-to-BT conversion from the artifact section in actual code. Use any BT library (BehaviorDesigner for Unity, BehaviorTree.CPP for C++, or write a minimal one yourself — a BT core is only ~100 lines). Run it. Watch it switch branches in real time.

2. Add a fourth behavior: "Flee if health is below 20%." Place it at the highest priority in the Selector (leftmost). Verify it preempts attack and chase correctly. Notice that you added this behavior without touching any existing branch.

3. Add a Cooldown decorator to the FireAt action so it can only fire once per second. Observe that the decorator wraps the action without modifying it.

4. Break one of the on_abort callbacks on purpose. Observe the lingering side effect. Fix it.

5. Profile: measure how long the tree evaluation takes per frame for 100 agents. Identify the most expensive condition node.

**To read:**

- *Game AI Pro* (volumes 1–3, available free online) contains several chapters on behavior tree implementation and design patterns, written by practitioners at shipped studios. The chapters by Alex Champandard and Jurek Skuriat are especially useful.
- The BehaviorTree.CPP library documentation provides a clean conceptual model and is worth reading even if you don't use C++.
- *Behavior Trees in Robotics and AI* by Michele Colledanchise and Petter Ögren is an academic text that proves formal properties of BTs (fallback composites are Turing-complete, etc.) — useful if you want mathematical grounding.

**Bridging to Rung 7 — Utility AI:**

Behavior trees are excellent at encoding *what* an agent should do given discrete, hierarchical priorities. They struggle when the choice between behaviors isn't cleanly hierarchical — when "attack," "flee," "heal," and "seek cover" all have some merit simultaneously, and the right answer depends on weighing them against each other continuously.

That's the problem Utility AI solves. Instead of a priority tree that picks the first branch that passes its conditions, a utility system scores every possible action numerically based on the current world state, and selects the highest scorer. The winner is not the one at the top of a hierarchy — it's the one whose score is highest right now.

Think of a behavior tree as a series of "if this, then this" rules arranged by priority. Think of utility AI as "here are 12 things I could do — let me compute how much each one benefits me right now and pick the best one." The two approaches feel very different when you're designing them, and they shine in different scenarios. Rung 7 will show you when utility scoring beats tree priority, and when it doesn't.
