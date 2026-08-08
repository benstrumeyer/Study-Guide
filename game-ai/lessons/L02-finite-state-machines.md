# L02 — Finite State Machines: Patrol, Chase, Attack

> **The simplest idea that actually works**: Give your enemy a handful of named moods, draw arrows between them, and you already have the backbone of most shipped game AI.

**Tier:** Beginner  ·  **Lesson handle:** Draw and write pseudocode for a four-state enemy FSM with explicit transition conditions, then identify exactly where it starts to break (the combinatorial transition explosion) when you add two more behaviors.

---

## Intuition

Picture a vending machine. It sits in one of a small number of modes: **Idle** (waiting for money), **Has Money** (waiting for a button press), **Dispensing** (motor running, product dropping), **Out Of Stock** (flashing a sad light). At any moment it is in exactly one of those modes — it cannot be both Idle and Dispensing. When you drop a coin the machine moves from Idle to Has Money. When you press a button it moves from Has Money to Dispensing. Each move is triggered by a specific event, and the machine does something different in each mode.

That is a Finite State Machine. "Finite" just means the number of states is bounded and known ahead of time — not infinite, not dynamic, not fuzzy. The machine is always in exactly one state. Events or conditions cause it to jump to another state. Each state has its own behavior.

Now replace the vending machine with a dungeon guard. **Patrol** (walking a route), **Alert** (heard a sound, turning to look), **Chase** (spotted the player, running), **Attack** (close enough to swing). Coin dropped = player made noise. Button pressed = guard spotted the player. Same math, much more interesting result.

This is why FSMs conquered game AI in the 1990s and never really left. They are small enough to fit on an index card, debuggable by anyone who can read a flowchart, and fast enough that you can run hundreds of them per frame. They are not smart — the enemy is still just a vending machine — but as L01 taught you, the player's imagination does the rest.

---

## What's Actually Happening

### States, Transitions, and the Current-State Variable

At runtime an FSM is almost embarrassingly simple. The entire machine lives in one variable: the **current state**. In code that is usually an integer, an enum, or a string. Everything else — the patrol route, the attack animation, the fleeing logic — is just a big `switch` statement or a table lookup keyed on that variable.

```
enum EnemyState { PATROL, CHASE, ATTACK, FLEE }
EnemyState currentState = PATROL
```

Every game frame you call an update function. That function does two things in order:

1. **Check transition conditions** — look at the world (player distance, health, line of sight) and decide whether the current state should change.
2. **Execute the current state's behavior** — move, animate, shoot, whatever that state does.

A **transition** is an edge in the graph: "from state A, if condition X is true, go to state B." Transitions are one-directional (unless you draw two arrows). The conditions are predicates — boolean expressions evaluated against the game world right now.

```
// Inside the update for PATROL:
if playerIsVisible() and distanceTo(player) < CHASE_RANGE:
    transition(CHASE)
```

That is the entire mechanism. There is no magic. An FSM is just structured decision-making with memory.

### The Classic Four-State Guard

Let us build the canonical example that appears in nearly every game AI textbook and most shipped games from 1994 onward.

**States:**
- **PATROL** — the enemy walks a predefined route (a series of waypoints). He is not paying special attention to the player.
- **CHASE** — the enemy has spotted the player and is sprinting toward them.
- **ATTACK** — the enemy is close enough to deal damage and is swinging, shooting, or casting.
- **FLEE** — the enemy's health is critically low; he runs toward a safe zone or a healer.

**Transition conditions:**

| From | To | Condition |
|------|----|-----------|
| PATROL | CHASE | `playerVisible AND distanceTo(player) < sightRange` |
| CHASE | ATTACK | `distanceTo(player) < attackRange` |
| CHASE | PATROL | `NOT playerVisible AND timeOutOfSight > 5s` |
| ATTACK | CHASE | `distanceTo(player) >= attackRange` |
| ATTACK | FLEE | `health < 20%` |
| CHASE | FLEE | `health < 20%` |
| FLEE | PATROL | `distanceTo(safeZone) < 10 AND health > 50%` |

Notice that each transition arrow has exactly one owner: the state it departs from. The CHASE state checks whether to move to ATTACK, move to PATROL, or move to FLEE. It does not check things that are irrelevant to its situation (it does not, for example, check waypoint arrival — that is PATROL's job).

```mermaid
stateDiagram-v2
    [*] --> PATROL
    PATROL --> CHASE: playerVisible AND dist < sightRange
    CHASE --> ATTACK: dist < attackRange
    CHASE --> PATROL: not playerVisible AND timeOutOfSight > 5s
    ATTACK --> CHASE: dist >= attackRange
    ATTACK --> FLEE: health < 20 percent
    CHASE --> FLEE: health < 20 percent
    FLEE --> PATROL: distToSafeZone < 10 AND health > 50 percent
```
*The guard is always in exactly one of these four states; every arrow is owned by the state it leaves.*

### Entry and Exit Actions

Raw behavior-per-frame is not the whole story. Many state changes need setup or teardown:

- **Entry action**: code that runs once when you *enter* a state. Useful for playing an animation, setting a speed, choosing a target, or resetting a timer.
- **Exit action**: code that runs once when you *leave* a state. Useful for canceling an animation, notifying other systems, or logging a debug event.

```
function transition(newState):
    currentState.onExit()    // e.g., stop patrol animation
    currentState = newState
    currentState.onEntry()   // e.g., play chase animation, set speed = RUN
```

Entry and exit actions are optional but they clean up a huge category of bugs. Without them you end up with leftover animation states, speeds that were not reset, and timers that carry over from the wrong context. Get into the habit of using them from day one.

### The Current-State Variable Is All The Memory You Get

This is the key limitation of a pure FSM and you need to feel it in your bones before you can understand why anything more complex was invented.

The FSM has no memory of history beyond what state it is currently in. If the player breaks line of sight during a CHASE, the guard does not remember which patrol waypoint he was on before he started chasing. If you want that memory you have to explicitly add a variable to store it — at which point you are extending the FSM with external state, which is fine and common, but you should do it consciously.

The practical consequence: if you want an enemy to behave differently during his "second" encounter with the player than his first, a pure FSM cannot do that without you adding a `hasSeenPlayerBefore` flag yourself. FSMs do not infer history; they only know "where am I right now."

### Per-Frame Update Pattern

The standard pattern you will see in almost every codebase:

```
function Enemy.update(deltaTime):
    // 1. Evaluate transitions
    match currentState:
        case PATROL:
            if playerVisible() and distanceTo(player) < sightRange:
                transition(CHASE)
            else:
                advancePatrolRoute(deltaTime)
        case CHASE:
            if distanceTo(player) < attackRange:
                transition(ATTACK)
            elif not playerVisible() and timeOutOfSight > LOSE_INTEREST_TIME:
                transition(PATROL)
            elif health < FLEE_THRESHOLD:
                transition(FLEE)
            else:
                moveToward(player, RUN_SPEED, deltaTime)
        case ATTACK:
            if health < FLEE_THRESHOLD:
                transition(FLEE)
            elif distanceTo(player) >= attackRange:
                transition(CHASE)
            else:
                swingAt(player, deltaTime)
        case FLEE:
            if distanceTo(safeZone) < SAFE_RADIUS and health > RECOVER_THRESHOLD:
                transition(PATROL)
            else:
                moveToward(safeZone, RUN_SPEED, deltaTime)
```

Two things to notice. First, transitions are checked before behavior executes. This prevents a frame of wrong behavior when a condition triggers. Second, the order of transition checks within a state matters — if FLEE and ATTACK both trigger in the same frame, whichever you check first wins. Make that ordering a deliberate design decision, not an accident.

### Hierarchical State Machines (HSM)

After a few projects you will hit a wall. You have a BOSS enemy with twelve states. Several of them share identical logic: "if health drops below 20%, flee." You end up copy-pasting the same transition check into eight different states. When a designer changes the flee threshold you have to find all eight copies.

**Hierarchical State Machines** solve this by letting states contain other states. A "superstate" (sometimes called a composite state) is a parent that owns a cluster of child states. Transitions defined on the superstate are inherited by all children — so "if health < 20%, flee" on the parent automatically applies whether the enemy is in PATROL, CHASE, or ATTACK, without repeating yourself.

Think of it like a class hierarchy in code. The child state inherits the parent's transitions and can override them if it needs to.

```
// Pseudocode concept
SUPERSTATE Alive:
    transition: if health <= 0 -> DEAD
    transition: if health < 20% -> FLEE

    SUBSTATE PATROL: ...
    SUBSTATE CHASE: ...
    SUBSTATE ATTACK: ...

STATE DEAD: // not a child of Alive, standalone
STATE FLEE: // not a child of Alive — exits to it
```

Now every state under Alive automatically "knows" to check for death and to flee when hurt. You wrote the condition once. This is the HSM's core value proposition: **group shared behavior into superstate transitions**.

HSMs are directly supported in Unreal Engine's Behavior Trees (which are a different but related formalism), and many FSM implementations let you nest states. In Unity you often approximate HSMs with the Animator State Machine's sub-state machines or by building nested FSM classes in code.

### The Transition-Explosion Problem

Now for the bad news, which is also the bridge to more powerful techniques.

Add a STUNNED state (enemy can't act after being hit). Add an ALERTED state (heard a noise, but not yet seen the player). You now have six states: PATROL, ALERTED, CHASE, ATTACK, STUNNED, FLEE.

In an unstructured FSM, every state potentially needs a transition to every other state. With four states you have at most 4×3 = 12 possible directed edges. With six states you have at most 6×5 = 30. With ten states you have 90. The number of possible transitions grows as N×(N-1), which is O(N²).

In practice not every state transitions to every other state, but the growth is still painful. Here is what goes wrong:

- **STUNNED needs to return to the right state** — was the enemy chasing or attacking when it got stunned? A pure FSM must encode STUNNED_FROM_CHASE and STUNNED_FROM_ATTACK as separate states, or store the "resume state" in an external variable.
- **ALERTED needs different behavior** than PATROL but they share waypoints — do you duplicate the waypoint logic?
- **Every new behavior is O(N) transition work** — adding STUNNED means editing PATROL, ALERTED, CHASE, ATTACK, and FLEE to each add a "if stunned -> STUNNED" transition. Miss one and you have a bug.

This is the combinatorial transition explosion. It is not a disaster at small N, but it compounds fast. By the time you are designing a modern open-world enemy with 15–20 behaviors, hand-managing a flat FSM becomes genuinely painful. This is precisely what motivated behavior trees (L06) and utility AI (L07) — they are better answers to the scale problem.

HSMs help because shared transitions live in the superstate, cutting the duplication. But even HSMs hit a ceiling when the state space grows large and non-hierarchical dependencies appear.

---

## The Workflow (copy this)

Here is the procedure for designing and implementing an FSM from scratch. Follow it every time and you will catch the common mistakes before they hit the game.

**1. Enumerate your states on paper first.**
Write each state as a noun phrase describing the enemy's mode: "Patrolling route," "Chasing player," "Attacking player," "Fleeing to spawn." Do not write any code yet.

**2. Draw the state diagram.**
Put each state in a circle. Draw arrows between states where a transition can occur. Label every arrow with its condition. At this stage you are discovering the structure, not implementing it.

**3. Identify entry and exit actions.**
For each state, write what must happen the moment you enter it (play an animation, reset a timer, set a speed) and what must happen the moment you leave it (cancel an animation, clear a flag).

**4. Identify any shared external variables.**
What does the FSM need to read from the world? (player distance, health, line of sight, time in state). Make these explicit. If you need to remember "which state was active before STUNNED," add a `resumeState` variable now, not later when you are hunting a bug.

**5. Implement transitions before behavior.**
Write the `update` function's transition checks first, leaving the behavior stub empty (just a log message). Test that state changes happen correctly by printing state changes to the console.

**6. Implement behavior per state.**
Fill in the actual movement, animation, and combat logic for each state one at a time. Test each state in isolation before connecting them.

**7. Add entry/exit actions.**
Wire them into a central `transition()` function so they always run on state change, without needing to remember to call them at each call site.

**8. Stress-test edge cases.**
What happens if the player teleports behind the enemy during ATTACK? What if health drops to zero during PATROL? Walk every transition manually and look for missing edges or incorrect priority ordering.

---

## Produce the Artifact

Work through this yourself. The goal is to have something you can explain out loud in thirty seconds.

### Step 1 — Draw the state diagram

On paper or a whiteboard, draw four circles:

```
[ PATROL ] -----> [ CHASE ] -----> [ ATTACK ]
    ^                  |                |
    |                  v                |
    +<-------- (timeout) --------+      |
                   |                   |
                   v                   v
               [ FLEE ] <-----------[ FLEE ]
```

Label every arrow. Use the transition table from the "What's Actually Happening" section above. Make sure every circle has at least one outgoing arrow and one incoming arrow (except possibly DEAD, which is a terminal state).

### Step 2 — Write pseudocode

Write a version of the `update` function that you could read aloud to a designer. Aim for twenty to thirty lines. It should be clear enough that a non-programmer could understand what each state does.

Here is a minimal skeleton — fill it in with your own conditions:

```
enum State { PATROL, CHASE, ATTACK, FLEE }

var currentState = PATROL
var patrolIndex = 0
var timeOutOfSight = 0.0

function onEnter(state):
    match state:
        PATROL:  setSpeed(WALK_SPEED); playAnim("walk")
        CHASE:   setSpeed(RUN_SPEED);  playAnim("run")
        ATTACK:  setSpeed(0);          playAnim("attack_idle")
        FLEE:    setSpeed(RUN_SPEED);  playAnim("run"); target = safeZone

function onExit(state):
    match state:
        ATTACK:  cancelAttackAnim()
        default: // nothing

function transition(newState):
    onExit(currentState)
    currentState = newState
    onEnter(currentState)

function update(dt):
    match currentState:
        PATROL:
            if playerVisible() and distanceTo(player) < SIGHT_RANGE:
                transition(CHASE)
            else:
                moveToWaypoint(patrolWaypoints[patrolIndex], dt)
                if arrivedAtWaypoint():
                    patrolIndex = (patrolIndex + 1) % patrolWaypoints.length

        CHASE:
            if health < FLEE_HP:
                transition(FLEE)
            elif distanceTo(player) < ATTACK_RANGE:
                transition(ATTACK)
            elif not playerVisible():
                timeOutOfSight += dt
                if timeOutOfSight > LOSE_INTEREST_SECS:
                    transition(PATROL)
            else:
                timeOutOfSight = 0
                moveToward(player, dt)

        ATTACK:
            if health < FLEE_HP:
                transition(FLEE)
            elif distanceTo(player) >= ATTACK_RANGE:
                transition(CHASE)
            else:
                tryAttack(player, dt)

        FLEE:
            if distanceTo(safeZone) < SAFE_RADIUS and health > RECOVER_HP:
                transition(PATROL)
            else:
                moveToward(safeZone, dt)
```

### Step 3 — Add two states and find the explosion

Now add **STUNNED** (enemy is briefly incapacitated after a heavy hit) and **ALERTED** (heard a noise but has not confirmed visual contact; turns to face sound source, waits two seconds).

Ask yourself:
- Which existing states need a new "if stunned -> STUNNED" transition? (Answer: all of them except FLEE, arguably. That is four edits minimum.)
- How does STUNNED know which state to return to? (You need a `resumeState` variable or you must duplicate STUNNED into STUNNED_FROM_PATROL, STUNNED_FROM_CHASE, STUNNED_FROM_ATTACK.)
- Where does ALERTED fit in the graph? Can the enemy enter ALERTED from PATROL only, or from CHASE too? Each answer adds more arrows.

Count the arrows on your new six-state diagram. Compare to your original four-state diagram. You should see the arrow count roughly double (from around 7–8 explicit arrows to 15–18). Now imagine doing this for a twelve-state boss. That is the transition-explosion problem made concrete, not abstract.

Write a short note (two or three sentences) describing where the design started to feel unwieldy. That note is the insight this lesson is building toward.

---

## Pitfalls

**1. Forgetting to reset per-state timers in entry actions.**
If `timeOutOfSight` is not reset to zero when you enter CHASE, stale values from a previous chase session will trigger premature timeouts on the next encounter.
*Fix:* Reset all timers and counters that belong to a state in that state's entry action, every time, without exception.

**2. Checking transitions after behavior instead of before.**
If you execute ATTACK behavior for one frame before checking that the player is out of range, you get a single-frame ghost attack. Harmless at 60fps, jarring at 20fps.
*Fix:* Always check transitions at the top of the update function, before executing any behavior for that frame.

**3. Priority ambiguity in transition checks.**
If FLEE and ATTACK are both valid this frame (health just dropped, but the player is also in range), which wins? An unordered check causes nondeterministic behavior.
*Fix:* Always check transition conditions in a deliberate, documented priority order. FLEE before ATTACK is the usual choice for survival instinct.

**4. Missing transitions leaving the machine stuck.**
If the enemy enters FLEE and there is no transition out (safeZone is unreachable), it will run forever. Or if ATTACK never transitions back to CHASE when the player retreats, the enemy stands frozen.
*Fix:* For every state, write down "what are all the ways out?" before writing code. Every state should have at least one exit path unless it is explicitly a terminal state (like DEAD).

**5. Conflating transition logic with behavior logic.**
Some developers put the transition checks inside the behavior functions, scattered across many methods. A month later, tracing why the enemy is stuck in PATROL requires grepping fifteen files.
*Fix:* Keep all transition decisions in one place — the central update function or a dedicated `evaluateTransitions()` method. Behavior functions should not call `transition()` directly; they should return signals that the update loop acts on.

**6. Not logging state changes during development.**
When the enemy does something unexpected you have no idea how it got into that state.
*Fix:* Add a debug log every time `transition()` is called: `print("Enemy " + id + ": " + oldState + " -> " + newState)`. Comment it out in shipping builds with a compile flag.

**7. Duplicating shared transition conditions instead of extracting them.**
When every state except FLEE has an identical "if health < 20%, flee" check, you will eventually change the threshold in one place and miss another.
*Fix:* Extract shared conditions into well-named functions (`isLowHealth()`, `canSeePlayer()`). Or use an HSM superstate so the condition is declared once.

---

## Terms Used

- **State** — A named mode that an FSM can occupy. The enemy is in exactly one state at any given moment. States are represented by circles in a state diagram and by enum values in code.

- **Transition** — A directed edge between two states in the diagram. A transition fires when its condition evaluates to true, moving the machine from its current state to the target state.

- **Transition condition** — A boolean predicate evaluated against the current game world (e.g., `distanceTo(player) < attackRange`). When it becomes true, its associated transition fires.

- **Current-state variable** — The single variable that holds which state the machine is in right now. This is the FSM's entire memory.

- **Entry action** — Code that executes exactly once when a state is entered. Used for setup: playing animations, resetting timers, setting movement speed.

- **Exit action** — Code that executes exactly once when a state is left. Used for teardown: canceling animations, clearing flags.

- **Per-frame update** — The pattern of calling the FSM's `update()` method every game tick. Each call checks transition conditions and executes the current state's behavior.

- **Finite State Machine (FSM)** — A computational model consisting of a finite set of states, a set of transitions with conditions, a designated initial state, and (in games) per-frame behavior for each state. The machine is always in exactly one state.

- **Hierarchical State Machine (HSM)** — An extension of FSMs where states can contain other states (sub-states). Transitions defined on a parent superstate are inherited by all its children, reducing transition duplication.

- **Superstate** — A parent state in an HSM that owns a cluster of child states and defines transitions that apply to all of them.

- **Transition-explosion problem** — The O(N²) growth in the number of required transition edges as the number of states N increases. Adding one new state potentially requires editing every existing state to add a transition to or from the new one.

- **Terminal state** — A state with no outgoing transitions (or none that ever trigger). DEAD is the classic example. A machine that reaches a terminal state stays there forever.

- **Resume state** — An external variable used to remember which state was active before entering an interrupting state (like STUNNED), so the machine can return to the right place afterward.

- **State diagram** — A visual representation of an FSM: circles for states, labeled arrows for transitions. The standard tool for designing and communicating an FSM before writing code.

---

## Going Deeper

**Before moving to L03, practice these:**

1. **Implement the four-state FSM in your language of choice.** Do not rely on a game engine's built-in tools for this exercise — write the `switch` statement by hand. The goal is to feel how simple the runtime actually is.

2. **Add the STUNNED state and solve the resume-state problem.** Implement the `resumeState` variable approach. Notice how it is essentially a mini "stack" of one entry. This foreshadows pushdown automata, a natural FSM extension.

3. **Try an FSM with a door.** Build a simple door that has three states: CLOSED, OPENING, OPEN. The transitions are: player enters trigger zone → OPENING; tween completes → OPEN; player leaves zone → CLOSING (add a fourth state); tween completes → CLOSED. Non-combat FSMs are just as common as combat ones and good for isolating the mechanics from the content.

4. **Read the chapter on FSMs in "Artificial Intelligence for Games" by Ian Millington.** It covers the same material at greater depth and includes discussion of finite automata theory if you want the mathematical grounding. The book's examples are in C++ but readable without prior C++ knowledge.

5. **Look at Unity's Animator State Machine or Unreal's State Tree.** These are production FSM implementations. The concepts map directly to what you built by hand: states, transitions, conditions, entry/exit events. Seeing the engine GUI next to your hand-written code builds the mental bridge from theory to production.

---

In L01 you learned that believable AI is mostly smoke and mirrors — the player's imagination doing heavy lifting. In this lesson you built the first real mechanism: a machine with explicit states, explicit conditions, and no ambiguity about what is happening or why. Finite State Machines are the foundation because they make AI behavior *legible*. You can draw it on a whiteboard, hand it to a designer, and have a real conversation about what the enemy is doing and when.

But you also saw the seam. Transition explosion is real. An FSM with many behaviors becomes a plate of spaghetti arrows. The six-state version of your guard is already more tangled than the four-state version. Scale it to twenty behaviors and the problem compounds to the point of impracticality.

**L03 — Graphs, Grids, and A*** — shifts focus from decision-making to movement. Before an enemy can chase you it needs to know *how to get to you*, and that requires navigating a world that has walls, slopes, and choke points. You will build the graph model that underlies every pathfinding algorithm in shipping games, and you will implement A* from first principles so that by L04, when you combine movement and decision-making, you understand both halves of the machine.
