# L08 — Planning Ahead: GOAP and Goal-Oriented Agents

> **The planner as chess player**: instead of reacting move by move, the agent reasons forward through a chain of actions to find the sequence that gets from *here* to *winning*.

**Tier:** Advanced  ·  **Lesson handle:** Specify five actions with preconditions and effects plus a goal, then hand-trace how the planner chains them into a valid plan, and contrast GOAP with HTN and with a behavior tree on flexibility versus authorability.

---

## Intuition

Picture a soldier who needs to eliminate an enemy across a locked courtyard. A naive behavior tree tells her: *if enemy visible, shoot; else patrol*. She sees the enemy through a fence, tries to shoot, fails, and loops forever — the tree has no concept of *getting to* a position where shooting works.

A utility AI from L07 is a step up: she scores "move closer," "find cover," "reload," and picks the highest. But utility scoring is stateless — each tick she re-scores from scratch. She has no memory of *why* she chose her last action, so she can oscillate, never committing to a multi-step plan.

Now give her a **planner**. You describe the world as a set of boolean or numeric flags — `has_ammo`, `enemy_dead`, `in_cover`, `door_open` — and you describe each action as *what it needs to be true before it can run* (preconditions) and *what it makes true when it finishes* (effects). You hand the planner a **goal** — a desired world state, such as `enemy_dead = true` — and it searches backward through action effects, asking "which action produces this?" until it chains a sequence that leads from the current state to the goal.

That chain is a **plan**. The agent executes it step by step. If something unexpected happens mid-plan — she gets shot, the door was already open, the enemy moved — she can **replan** from the new situation. This is Goal-Oriented Action Planning, or GOAP, popularized by Jeff Orkin in his work on *F.E.A.R.* (2005) and described in his 2006 GDC paper "Three States and a Plan."

The analogy that locks it in: GOAP is the difference between a tourist who wanders until they stumble on a restaurant (reactive) and one who opens Google Maps, picks a destination, and follows turn-by-turn directions — replanning if a road is closed.

---

## What's Actually Happening

### The World State

A GOAP world state is a small, flat record of facts about the agent and its immediate environment. Each fact is a **key-value pair**: `has_weapon = true`, `ammo_count = 3`, `target_alive = true`, `in_cover = false`.

The set of facts is intentionally **local to the agent**. The designer doesn't model the entire game world — only the facts the agent's actions care about. This keeps the state space tractable.

You can use booleans exclusively (classic GOAP), integers, enums, or even floats — but every additional fact type multiplies the state space and slows the planner. Most production GOAP implementations use mostly booleans with a handful of integers.

### Actions: Preconditions and Effects

An action has three parts:

1. **Preconditions** — a set of facts that must hold in the current world state for the action to be *applicable*.
2. **Effects** — the facts that the action changes in the world state when it completes.
3. **Cost** — a number expressing how expensive or undesirable this action is. Lower cost is preferred.

Example action in pseudocode:

```
Action: ReloadWeapon
  preconditions:  has_weapon = true,  ammo_count = 0
  effects:        ammo_count = 3
  cost:           2
```

```
Action: PickUpWeapon
  preconditions:  weapon_nearby = true,  has_weapon = false
  effects:        has_weapon = true,  weapon_nearby = false
  cost:           3
```

The agent never hand-codes "first pick up weapon, then reload, then shoot." That logic emerges automatically from the planner connecting preconditions to effects.

### Goals

A **goal** is a desired world state — a subset of facts and their target values. It does not specify *how* to achieve them. Examples:

- `enemy_dead = true`
- `self_alive = true, in_cover = true`
- `alarm_disabled = true`

An agent typically has several possible goals simultaneously, each with a **priority** or **relevance score**. The active goal is selected by a separate decision layer (sometimes a simple priority list, sometimes a utility scorer from L07). Once selected, the goal is handed to the planner.

### The Planner as A\* over State Space

The GOAP planner is a **graph search**. Nodes are world states. Edges are actions. The start node is the current world state. The goal node is any state that satisfies the goal conditions.

Because you want the *cheapest* plan, not just any plan, the canonical implementation is **A\*** (which you know from L04):

- **g(n)**: the total cost of actions taken so far to reach state `n`.
- **h(n)**: a heuristic estimating the remaining cost. A common admissible heuristic is the **number of unsatisfied goal conditions** — each outstanding condition is assumed to cost at least 1.
- The planner expands states by finding all actions whose preconditions are satisfied in the current state, applies their effects to generate successor states, and continues until a state satisfying the goal is found.

The resulting path through state space is the **plan** — an ordered list of actions.

The state space can be enormous if you have many boolean facts (2^N states for N booleans). In practice, game GOAP worlds use 10–30 facts, and the planner never needs to explore most of the space.

### Regressive (Backward) Planning

Forward search starts from the current state and explores forward. This works, but it can waste time exploring states that never lead toward the goal.

**Regressive planning** (also called backward chaining) starts from the **goal** and works backward: "To satisfy `enemy_dead = true`, which action has that as an effect? `ShootEnemy`. What does `ShootEnemy` need? `has_ammo = true, weapon_drawn = true`. Which actions produce those?" and so on, until you reach the current world state.

Regressive planning is significantly more efficient in practice because it prunes the search space to only actions that are *relevant* to the goal. Jeff Orkin's *F.E.A.R.* implementation uses regressive planning, and the published GDC paper describes the planner working on a regressive A\* formulation.

In regressive search:
- Nodes are **goal states** (what still needs to be satisfied).
- An action is relevant if at least one of its effects matches an unsatisfied condition.
- Applying an action backward means: replace the satisfied conditions with the action's preconditions (which now need to be satisfied).

The search terminates when all conditions in the current node are satisfied by the current world state — meaning we've traced a complete chain back to where we are.

```mermaid
flowchart TD
    A["Unsatisfied conditions from goal"] --> B{"Any condition unsatisfied?"}
    B -- No --> C["Plan complete, reverse the chain"]
    B -- Yes --> D["Find an action whose effect matches a condition"]
    D --> E{"Is the action's precondition already true<br/>in the current world state?"}
    E -- Yes --> F["Resolve that condition, prepend action to plan"]
    E -- No --> G["Add the precondition as a new unsatisfied condition"]
    F --> B
    G --> B
```
*This is the loop the hand-trace below walks through by hand: resolve one condition, and either close it out or replace it with the precondition that produces it.*

### Plan Execution and Replanning

Once a plan exists, the agent executes actions one by one. After each action, the world state is updated.

**Replanning triggers** include:
- An action's preconditions are no longer satisfied when it tries to run (the world changed).
- An action fails (e.g., a door was supposed to open but didn't).
- A higher-priority goal becomes active.
- A timer fires (the agent replans periodically regardless).

Replanning calls the planner again from the new current state. Because plans are short (typically 3–8 actions) and the planner is fast (milliseconds on modern hardware for small state spaces), replanning is cheap enough to do frequently without a dedicated thread — though many studios run the planner on a background thread or spread work across frames to avoid spikes.

### Action Cost and Plan Quality

Cost is how you express preferences without hard-coding sequences. Examples:

- Flanking costs more than direct assault → the agent prefers direct assault but will flank if the direct path is blocked.
- Using a grenade costs more than shooting → grenades are used only when shooting is impossible.
- Running costs more than walking → the agent walks unless urgency justifies running.

Cost can be **dynamic** — computed at planning time based on world conditions. "Distance to target" as a cost component makes the planner prefer nearby actions automatically.

### The F.E.A.R. Case Study

*F.E.A.R.* shipped with approximately 12 squad AI behaviors (take cover, reload, flush enemy with grenade, melee attack, etc.), each as a GOAP action. The game's AI was widely praised for feeling reactive and tactically intelligent, despite the relatively small action set.

Key design decisions from the published postmortem:
- **Shared action library** — all AI characters drew from the same action pool, reducing authoring cost.
- **Three states** — the agent had three high-level states (Idle, Alert, Combat), and only planned within the relevant state's action set.
- **Animation as GOAP actions** — locomotion and animation states were modeled as actions with preconditions and effects, allowing the planner to reason about movement.
- **Squad coordination via shared world state** — squad members wrote "squad member covering door X" into a shared blackboard, which other members read as preconditions, enabling emergent squad tactics without explicit coordination code.

The lesson from *F.E.A.R.*: GOAP shines when you want emergent multi-step behavior from a modest number of authored actions. The planner does the combination work so the designer doesn't have to.

### Hierarchical Task Networks (HTN)

HTN planning is a related but distinct approach. Where GOAP works purely from preconditions and effects, HTN uses **task decomposition**:

- **Tasks** are either **primitive** (directly executable actions) or **compound** (abstract tasks that decompose into subtasks via **methods**).
- A **method** says: "To accomplish task T, if condition C holds, decompose into subtasks [A, B, C]."
- Planning in HTN is top-down: start with the top-level task, select a method, decompose, repeat until only primitives remain.

Example HTN:

```
CompoundTask: EliminateEnemy
  Method 1 (if enemy_in_cover):
    FlankEnemy → ShootEnemy
  Method 2 (if has_grenade):
    ThrowGrenade
  Method 3 (default):
    AdvanceToEnemy → ShootEnemy
```

HTNs are extremely **authorable** — designers can express exactly *how* a task should be broken down and *in what order*. This makes the AI's behavior predictable and easy to tune. The tradeoff is that the designer must anticipate and encode all decomposition strategies. Novel situations not covered by any method cause the planner to fail.

GOAP, by contrast, derives plans from first principles (the action graph), so it can find novel sequences — but this makes behavior harder to predict and harder for designers to control precisely.

**When to use which:**

| Dimension | GOAP | HTN |
|---|---|---|
| Plan derivation | Bottom-up from preconditions/effects | Top-down from task decomposition |
| Novel sequences | Yes, emerges from search | Only if a method exists |
| Designer control | Low (indirect via costs and actions) | High (explicit methods) |
| Predictability | Lower | Higher |
| Authoring cost | Lower for small action sets | Higher as task hierarchy grows |
| Industry examples | *F.E.A.R.*, various FPS AI | *Halo* (partial), many RTS AI |

In practice, many studios combine the two: HTN for high-level strategic structure, GOAP or simpler planners for tactical execution.

### GOAP vs. Behavior Trees

You know behavior trees from L06. The comparison:

**Behavior trees** encode control flow explicitly. A designer draws the tree, and the AI does exactly what the tree says, in the order specified. Adding a new behavior means finding the right place in the tree and grafting it in. Emergent behavior from unexpected combinations rarely happens. Trees are highly readable, debuggable, and predictable — a huge advantage for content production and QA.

**GOAP** encodes actions independently and lets the planner combine them. A designer adds an action with its preconditions and effects, and the planner automatically uses it wherever it fits. Emergent combinations happen without extra design work. But debugging "why did the AI plan *that* sequence?" requires understanding the planner's search, which is less visual than a tree.

**Flexibility vs. authorability:**

- BT: *high authorability, low flexibility*. The designer is always in full control. Novel situations require explicit new branches.
- GOAP: *high flexibility, lower authorability*. Novel plans emerge, but the designer loses fine-grained control over exactly what sequence is chosen.

For a narrative game with scripted encounters, a BT is easier to ship correctly. For an emergent-gameplay sandbox with many interacting systems, GOAP or a hybrid approach handles complexity better.

### Plan-Ahead vs. React Tradeoff

Planning implies committing to a sequence of future actions. This is powerful but carries risk:

- The world may change mid-plan, invalidating assumptions.
- Plans can be stale if replanning is infrequent.
- A committed plan may prevent the agent from reacting to immediate threats.

Pure reactive systems (BT, FSM) have the opposite profile: always up-to-date, but no multi-step reasoning.

Production AI often mixes both: a **reactive layer** handles immediate threats (getting shot, obstacle avoidance) and can interrupt or suspend the plan, while the **planning layer** handles tactical goal-seeking. The reactive layer operates at high frequency (every frame or every few frames); the planning layer fires when needed (goal change, plan failure, periodic replan timer).

---

## The Workflow (copy this)

Follow these steps to design and implement a GOAP system from scratch:

1. **Identify the world state facts.** List every condition that matters for agent decision-making. Start with booleans. Aim for fewer than 20 facts initially. Name them clearly: `has_weapon`, `enemy_visible`, `in_cover`, `alarm_active`.

2. **Define goals.** Write out 2–5 goals with their target fact values and a priority or relevance condition. Example: goal `KillEnemy` (target: `enemy_dead = true`, active when: `enemy_visible = true`).

3. **Define actions.** For each action the agent can take, write:
   - Name
   - Preconditions (facts that must be true)
   - Effects (facts changed when complete)
   - Cost (start with 1 for uniform cost, tune later)

4. **Choose a planner algorithm.** Implement regressive A\* for production. For prototyping, a simple forward BFS works fine. The planner takes `(current_state, goal)` and returns an ordered list of actions.

5. **Implement action execution.** Each action is a coroutine or state that runs until complete (success or failure). On completion, update the world state with the action's effects.

6. **Implement a replan trigger.** At minimum: replan when an action's preconditions fail at execution time. Optionally: replan on a timer (every 0.5–2 seconds) and on goal change.

7. **Add a goal selector.** A priority list or utility scorer (from L07) picks the active goal each planning cycle.

8. **Tune costs.** Run the agent in a scenario and observe which plans emerge. If an undesired plan is chosen, raise the cost of the actions in it or lower the cost of the preferred actions.

9. **Add a reactive interrupt layer.** Identify behaviors that must fire immediately regardless of the current plan (taking damage, spotting an immediate threat). Implement these outside the planner as an interrupt that suspends or cancels the current plan.

10. **Profile the planner.** Measure planner call time in worst-case scenarios. If it exceeds your frame budget, consider: reducing the number of facts, limiting the action set per goal, using iterative deepening instead of full A\*, or moving planning to a background thread.

---

## Produce the Artifact

Work through this by hand — do not skip to code. Hand-tracing is how you internalize the planner's logic.

### Step 1: Define the scenario

An enemy soldier needs to eliminate a target that is behind a locked door. The initial world state is:

```
has_weapon    = false
has_ammo      = false
door_open     = false
target_dead   = false
key_held      = false
```

**Goal:** `target_dead = true`

### Step 2: Define five actions

Write these out before reading the trace. Then compare.

```
Action A: PickUpWeapon
  preconditions:  has_weapon = false
  effects:        has_weapon = true
  cost: 1

Action B: FindAmmo
  preconditions:  has_ammo = false
  effects:        has_ammo = true
  cost: 2

Action C: UnlockDoor
  preconditions:  key_held = true,  door_open = false
  effects:        door_open = true
  cost: 1

Action D: GrabKey
  preconditions:  key_held = false
  effects:        key_held = true
  cost: 2

Action E: ShootTarget
  preconditions:  has_weapon = true,  has_ammo = true,  door_open = true
  effects:        target_dead = true
  cost: 1
```

Total cost of the only valid plan: 1 + 2 + 2 + 1 + 1 = 7.

### Step 3: Hand-trace the regressive planner

Start from the **goal**: we need `target_dead = true`.

**Node 0 — Unsatisfied:** `{target_dead = true}`
Which actions have `target_dead = true` as an effect? **Action E: ShootTarget**.
Apply E backward: replace `target_dead = true` with E's preconditions: `has_weapon = true, has_ammo = true, door_open = true`.
Partial plan so far: `[ShootTarget]`, cost so far: 1.

**Node 1 — Unsatisfied:** `{has_weapon = true, has_ammo = true, door_open = true}`
Check current state: `has_weapon = false` (unsatisfied), `has_ammo = false` (unsatisfied), `door_open = false` (unsatisfied).
Three unsatisfied conditions. Heuristic h = 3.

The planner can resolve any of the three. It picks the one that A\* deems cheapest to resolve. Let's resolve them in turn (in a real planner, all branches are explored; here we'll follow the optimal path).

**Resolve `has_weapon = true`:** Action A (PickUpWeapon) has this effect. Precondition: `has_weapon = false` (already true in initial state — no new unsatisfied conditions added). Cost of A = 1. Apply A backward. `has_weapon = true` is now resolved.

Partial plan: `[PickUpWeapon, ShootTarget]`, cumulative cost: 2.
Remaining unsatisfied: `{has_ammo = true, door_open = true}`.

**Resolve `has_ammo = true`:** Action B (FindAmmo) has this effect. Precondition: `has_ammo = false` (already true in initial state). Cost of B = 2.
Apply B backward. `has_ammo = true` resolved.

Partial plan: `[FindAmmo, PickUpWeapon, ShootTarget]`, cumulative cost: 4.
Remaining unsatisfied: `{door_open = true}`.

**Resolve `door_open = true`:** Action C (UnlockDoor) has this effect. Preconditions: `key_held = true, door_open = false`. In initial state: `key_held = false` (unsatisfied!), `door_open = false` (satisfied). So applying C backward adds `key_held = true` as a new unsatisfied condition.

Partial plan: `[UnlockDoor, FindAmmo, PickUpWeapon, ShootTarget]`, cumulative cost: 5.
Remaining unsatisfied: `{key_held = true}`.

**Resolve `key_held = true`:** Action D (GrabKey) has this effect. Precondition: `key_held = false` (already true in initial state). Cost of D = 2.
Apply D backward. `key_held = true` resolved.

Partial plan: `[GrabKey, UnlockDoor, FindAmmo, PickUpWeapon, ShootTarget]`, cumulative cost: 7.
Remaining unsatisfied: **none**.

The backward chain is complete. Reverse the plan (since we built it backward):

**Final plan:** `GrabKey → UnlockDoor → FindAmmo → PickUpWeapon → ShootTarget`

Note that the planner found the only valid plan — not because we guided it, but because preconditions and effects formed a forced chain. If we had added a cheaper alternative (say, a `BreakDoor` action that doesn't need the key), the planner would prefer whichever total-cost path is lower.

### Step 4: Contrast GOAP with HTN and BT

Write out this comparison as your self-check. Fill in the blanks from your own understanding before reading mine.

**GOAP:**
- The designer specifies *what* each action does, not *when* or *in what order*.
- The planner discovers the sequence automatically.
- Adding a new action (say, `BreakWindow` with precondition `near_window = true` and effect `door_open = true, cost 3`) automatically integrates into existing plans — no tree to update.
- Flexibility: high. You can get emergent sequences no designer anticipated.
- Authorability: lower. Hard to guarantee "the agent always flanks before shooting."

**HTN:**
- The designer explicitly specifies decomposition methods: "To kill target: if door locked, use GrabKey then UnlockDoor then ShootTarget; else ShootTarget."
- Adding a new approach means adding a new method. The designer is always in the loop.
- Flexibility: lower. Only planned sequences the designer encoded are possible.
- Authorability: high. Narratively scripted behaviors are easy.

**Behavior Tree:**
- The designer draws a tree of nodes, explicitly ordering every choice and sequence.
- Multi-step behaviors like "grab key, unlock door, shoot" require an explicit Sequence node.
- Flexibility: lowest of the three for novel combinations.
- Authorability: highest. Artists and designers can read and edit the tree in a visual editor.
- Predictability: highest. QA knows exactly what the tree will do in any state.

**Summary:** If you want emergent emergent-feeling tactical AI with modest authoring budget, GOAP wins. If you want a large, narrative-driven game where designers control moment-to-moment behavior with precision, BTs win. HTN sits in between, giving structure without pure reaction.

---

## Pitfalls

1. **Too many world state facts.**
   Every fact added roughly doubles the potential state space. A planner with 50 boolean facts can be milliseconds in the typical case but catastrophically slow in edge cases.
   *Fix:* Keep world state to the minimum set of facts that your actions actually read or write. Facts that no action uses are noise.

2. **Circular action dependencies.**
   If Action A's effect satisfies Action B's precondition and Action B's effect satisfies Action A's precondition, the planner can loop forever (in forward search) or create infinite backward chains.
   *Fix:* In regressive planning, track visited states (or visited `(unsatisfied conditions, action)` pairs) and refuse to revisit them. In forward search, track visited states with a closed set, as in standard A\*.

3. **Forgetting to replan on world state change.**
   The agent commits to a plan, the world changes (enemy moves, door gets blown open), but the agent keeps executing the stale plan.
   *Fix:* Before each action execution, validate that the action's preconditions still hold in the *current* world state. If not, trigger a replan immediately.

4. **Action effects not matching what the action actually does.**
   The planner assumes `FindAmmo` sets `has_ammo = true`. If the action code fails silently (no ammo found), the world state says `has_ammo = true` but the agent has no ammo.
   *Fix:* Actions must communicate success or failure back to the planner. On failure, replan from the real current state — do not blindly apply effects.

5. **Using GOAP for simple, predictable, scripted encounters.**
   A designer carefully authors a cutscene-adjacent combat encounter. GOAP generates a surprising plan that breaks the pacing.
   *Fix:* For authored scripted sequences, use a behavior tree or FSM. GOAP is for open-ended emergent scenarios. Mixing them — BT for scripted, GOAP for free-roam — is common and correct.

6. **Ignoring action duration and interruptibility.**
   The planner reasons in terms of completed actions. A `RunToPosition` action might take 3 seconds. If the world changes at second 1, the agent is stuck mid-action.
   *Fix:* All actions must be interruptible. Define an `Abort()` path for each action. The execution layer monitors replan triggers and can abort the current action, replan, and start fresh.

7. **Tuning cost without measuring.**
   Designers raise and lower action costs intuitively, without observing actual planner output. The AI behaves unexpectedly.
   *Fix:* Log every plan the planner generates, including total cost, during development. Build a debug display that shows the current plan in-editor. Tune costs against observed plans, not intuition alone.

8. **Planning too frequently.**
   Calling the planner every frame on dozens of agents causes frame-rate spikes.
   *Fix:* Replan only on triggers (goal change, action failure) plus a periodic timer (e.g., every 1–2 seconds per agent, staggered so not all agents plan on the same frame). For large agent counts, use a background thread or thread pool.

---

## Terms Used

- **World state** — a flat record of key-value facts describing the agent's current situation, used as the input and output of the planner.
- **Fact** — a single key-value entry in the world state (e.g., `has_weapon = true`). Usually boolean in basic GOAP.
- **Precondition** — a world state fact (or set of facts) that must be true for an action to be applicable.
- **Effect** — a world state change that an action applies when it completes successfully.
- **Goal** — a desired world state or subset thereof that the planner is trying to achieve.
- **Action cost** — a numeric value representing how expensive or undesirable an action is; the planner minimizes total plan cost.
- **Plan** — an ordered sequence of actions that, when executed from the current world state, is expected to achieve the goal.
- **Planner** — the search algorithm (typically A\*) that finds the optimal plan given a world state, a goal, and an action set.
- **Forward search** — planning by starting from the current world state and applying action effects to generate successor states, searching toward the goal.
- **Regressive (backward) planning** — planning by starting from the goal and working backward through action effects to preconditions, until the chain reaches the current world state.
- **State space** — the set of all possible world states; the graph the planner searches over.
- **Admissible heuristic** — a heuristic that never overestimates the true remaining cost; guarantees A\* finds the optimal plan.
- **Replanning** — discarding the current plan and running the planner again from a new world state, triggered by world changes or action failures.
- **GOAP (Goal-Oriented Action Planning)** — an AI architecture where agents select actions by planning over preconditions and effects to satisfy a goal, originally described by Jeff Orkin for *F.E.A.R.*
- **HTN (Hierarchical Task Network)** — a planning approach using top-down task decomposition via compound tasks and methods, giving designers explicit control over plan structure.
- **Compound task** — an HTN task that decomposes into subtasks via methods; not directly executable.
- **Primitive task** — an HTN task that maps directly to an executable action.
- **Method** — an HTN rule specifying how to decompose a compound task into subtasks under a given condition.
- **Reactive layer** — a high-frequency behavioral system that handles immediate threats or interrupts, operating alongside and above the planning layer.
- **Blackboard** — a shared data structure (from L07) that multiple agents can read and write, enabling indirect coordination.
- **Action interruptibility** — the ability to abort an in-progress action, necessary for safe replanning mid-execution.

---

## Going Deeper

**Before moving to L09, practice these:**

1. Implement a minimal GOAP planner in your language of choice. Start with forward BFS (no cost), then upgrade to A\* with a count-of-unsatisfied-conditions heuristic. Test it on the five-action scenario from this lesson.

2. Extend the scenario: add a `BreakDoor` action (precondition: `has_weapon = true`, effect: `door_open = true`, cost 4) and hand-trace which plan the planner now prefers. Vary costs and observe how the preferred plan changes.

3. Read Jeff Orkin's GDC 2006 paper "Three States and a Plan: The A.I. of F.E.A.R." — it is publicly available and the primary source for practical GOAP. Pay attention to how Orkin handles locomotion as GOAP actions and squad coordination via shared world state.

4. Compare your GOAP implementation against a hand-authored behavior tree for the same scenario. Count the number of nodes in the BT required to cover the same behaviors your five GOAP actions produce. This makes the authoring tradeoff concrete.

5. Research HTN implementations. The `fluid-behavior-tree` and `NPBehave` libraries for Unity expose BT-based systems; SHOP2 is a classical HTN planner from academic AI. Understanding the difference between "task decomposition" and "state-space search" is the key conceptual divide.

**Bridging to L09:**

Notice what GOAP assumes: the world state is always accurate. The planner trusts that `enemy_visible = true` is true when it says so, that `door_open = false` actually means the door is closed, and that `has_ammo = 3` reflects reality.

But in a real game, agents don't have omniscient knowledge. They have **sensors** — line-of-sight raycasts, hearing radii, memory of last-seen positions. They can be deceived. They forget. They make decisions based on *beliefs* about the world, not the world itself.

L09, Perception, Memory, and Coordination, digs into exactly this: how agents gather information, how they remember what they've seen, how beliefs go stale, and how multiple agents share knowledge to act as a coordinated team. The world state you've been treating as given in this lesson is *built* from the systems you'll design in the next one — making the planner only as good as the perception layer that feeds it.
