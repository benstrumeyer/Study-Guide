# L08 — One Thing at a Time: State Machines for Screens, Characters, and AI

> **Boolean soup is the enemy**: Every time you reach for a new `isAttacking` flag, you're writing a state machine by accident — write one on purpose instead.

**Tier:** Advanced  ·  **Lesson handle:** Model both a screen-flow stack (menu → gameplay → pause-on-top → resume) and a character/AI behavior (idle/patrol/chase/attack) as explicit state machines with enter/exit hooks, then explain when you'd graduate the AI to a behavior tree.

---

## Intuition

Picture a traffic light. At any given moment it is in exactly one of three states: Red, Yellow, or Green. It does not simultaneously think about being green and being red. It cannot skip from Red straight to Green. When it transitions — say from Green to Yellow — it does a clean handoff: "I am leaving Green, I am entering Yellow." The signal is never ambiguous about where it stands.

Now imagine instead that the traffic light was implemented with three independent boolean flags: `isRed`, `isYellow`, `isGreen`. There is nothing stopping the code from accidentally setting all three to `true` at once. There is no enforced order of transitions. A bug that sets `isGreen = false` without setting `isRed = true` leaves the intersection in a ghost state that the original designer never imagined. Drivers die.

Your game's screens are a traffic light. Your enemy AI is a traffic light. Your game-flow (main menu, loading, gameplay, pause, game-over) is a traffic light. The moment you start coding these things with a pile of flags and nested `if` statements, you have built a traffic light out of booleans — and you are one missed assignment away from a ghost state that neither your designers nor your QA team can reproduce.

A **finite state machine** (FSM) is the simplest technology that enforces the traffic-light guarantee: exactly one state is active at a time, transitions between states are explicit and named, and each transition triggers clean entry and exit callbacks. That is the whole idea. Everything else in this lesson — hierarchical machines, pushdown stacks, behavior trees — is just the traffic light scaled up to handle more complexity without losing the guarantee.

---

## What's Actually Happening

### Game State vs. Application State

Before the mechanics, a vocabulary split that trips people up.

**Game state** is the simulation: player health, enemy positions, inventory contents, the score, which dungeon room you're in. This is the data the game world cares about. It lives in your ECS (see L07) or in your scene's component data. It is saved to disk when the player hits Save.

**Application state** (sometimes called **program state** or **flow state**) is the meta-layer: is the player on the main menu or in the game? Is the game paused? Are we in a loading screen? Is a dialog box open on top of gameplay? This is what state machines most naturally model. It is almost never saved to disk — when you reload a save you always land in gameplay, not in the pause menu.

The confusion happens when developers conflate the two. Your FSM should govern *application flow*. Your simulation data is separate and managed separately. A FSM does not need to know the player's health; it needs to know whether it is in the `GameOver` state or the `Gameplay` state.

That said, FSMs also appear inside the simulation — specifically in AI and in character animation. An enemy's behavioural state (`Idle`, `Patrol`, `Chase`, `Attack`) is not saved to disk either; it is reconstructed from position and proximity when you load. So "application state" versus "simulation state" is still a useful split, but the FSM tool is useful in both domains.

### The Three Ingredients of a Finite State Machine

Every FSM, regardless of domain or language, has the same three ingredients:

**1. States** — the set of distinct modes the machine can be in. Each state has an identity and usually three lifecycle hooks:
- `enter()` — called once when transitioning *into* this state
- `update(delta)` — called every frame while this state is active
- `exit()` — called once when transitioning *out of* this state

**2. Transitions** — the arrows between states. A transition says: "If I am in state A and condition C becomes true, move to state B." Transitions are usually triggered either by explicit events (a user presses Pause) or by polling conditions checked inside `update()`.

**3. Guards** — optional conditions that must be true before a transition is allowed to fire. A guard on the `Chase → Attack` transition might be: "only if the enemy is within melee range *and* the attack cooldown has expired." Guards are checked before `exit()` and `enter()` are called.

That is the complete FSM specification. Three ingredients. A traffic light.

### The State Pattern

In object-oriented code the cleanest encoding is the **State Pattern** (one of the original Gang of Four patterns). Each state is an object with `enter`, `update`, and `exit` methods. The machine holds a reference to the *current state object* and delegates to it:

```
// Pseudocode — language-agnostic

interface IState {
    enter(owner)
    update(owner, delta)
    exit(owner)
}

class StateMachine {
    currentState: IState
    owner: any  // the entity this machine drives

    changeState(nextState: IState) {
        currentState.exit(owner)
        currentState = nextState
        currentState.enter(owner)
    }

    update(delta) {
        currentState.update(owner, delta)
    }
}
```

The `owner` is whatever the machine is driving — a screen manager, an enemy entity, a player controller. Passing it through means each state can read and write the owner's data without the machine itself needing to know what's on the owner. States are plain data objects that receive context on each call.

This is deliberately simple. Resist the urge to add complexity before you feel the pain that would justify it.

### Screen Flow: The Pushdown Automaton

A plain FSM has one problem when it comes to screen management: it has no memory. When you pause the game and then resume, a plain FSM transitions: `Gameplay → Pause → Gameplay`. But the second Gameplay is a fresh `enter()` call — your camera might reset, your music might restart, your combo counter might clear. You wanted to *suspend* Gameplay, not *end and restart* it.

The solution is a **pushdown automaton** (PDA), also called a **state stack**. Instead of replacing the current state, you *push* a new state on top of a stack. The old state is still alive underneath — its `update()` just isn't called. When the top state is popped, the state below resumes naturally without a fresh `enter()`.

```
// Pseudocode state stack

class ScreenManager {
    stack: IState[]

    push(state: IState) {
        stack.top().pause()        // optional: notify the state it's being covered
        stack.push(state)
        state.enter(this)
    }

    pop() {
        stack.top().exit(this)
        stack.pop()
        stack.top().resume()       // optional: notify the state it's uncovered
    }

    update(delta) {
        stack.top().update(this, delta)
    }

    render() {
        // Optionally render bottom states too (e.g., pause overlay sees gameplay behind it)
        for each state in stack (bottom to top):
            if state.isOpaque: break
            state.render()
        stack.top().render()
    }
}
```

The PDA solves the "pause over gameplay" problem elegantly:

1. Start: stack = `[MainMenu]`
2. Player starts game: pop MainMenu, push Gameplay → stack = `[Gameplay]`
3. Player hits Pause: push Pause on top → stack = `[Gameplay, Pause]`
4. Player resumes: pop Pause → stack = `[Gameplay]`, Gameplay resumes naturally
5. Player dies: pop Gameplay, push GameOver → stack = `[GameOver]`
6. Player restarts: pop GameOver, push Gameplay (fresh enter) → stack = `[Gameplay]`

Notice that step 4 does not call Gameplay's `enter()`. The pause state is simply removed and Gameplay's `update()` resumes. This preserves every frame of gameplay state — the player's position mid-jump, the camera angle, the combo timer.

```mermaid
stateDiagram-v2
    [*] --> MainMenu
    MainMenu --> Gameplay: Play
    Gameplay --> Pause: pause input
    Pause --> Gameplay: Resume
    Pause --> MainMenu: Quit
    Gameplay --> GameOver: player death
    GameOver --> Gameplay: Restart
    GameOver --> MainMenu: MainMenu
```
*Pause sits on top of Gameplay rather than replacing it — Resume pops back without re-entering Gameplay, so mid-jump state survives.*

The render loop is also worth thinking through. A pause screen is typically an overlay: you want to see the gameplay world dimmed behind the pause menu. So the render pass draws Gameplay first (dimmed), then Pause on top. The "opaque" flag tells the renderer whether to bother rendering states below the current one.

### Transitions and Events

There are two schools for triggering transitions:

**Polling inside `update()`** — Each state checks conditions every frame and calls `machine.changeState(nextState)` when ready. This is simpler and is fine for AI states where you check distances and health values constantly.

**Event-driven** — External code fires named events at the machine (`machine.handleEvent("PLAYER_DIED")`), and the machine dispatches to the current state to decide whether to transition. This is cleaner for UI flows where transitions come from user input rather than per-frame conditions.

Many real codebases use both: input events for screen flow, polling for AI. That is fine. The key principle is that the *decision* to transition lives in or near the state (or in the machine's event table), never scattered across random systems.

### Hierarchical State Machines

A character might have a high-level state (`Alive` or `Dead`) and within `Alive`, a set of behavioural sub-states (`Idle`, `Patrol`, `Chase`, `Attack`). If the character takes lethal damage, every sub-state should transition to `Dead` — you do not want to write that transition on every leaf state individually.

**Hierarchical State Machines (HSMs)** — popularized by David Harel's "statecharts" — solve this by allowing states to contain child state machines. A parent state's transitions can intercept events before the child sees them. `Alive` catches the `DIED` event and transitions the whole hierarchy to `Dead`, without the sub-states needing to know about it.

HSMs are significantly more complex to implement from scratch. In practice:

- **Unity** developers reach for Unity's **Animator** (which is an HSM over animation clips) or third-party tools like the **NodeCanvas** or **Behavior Designer** packages.
- **Unreal** developers use **Gameplay State Trees** (introduced in UE5) or classic **AI Controllers** with Behavior Trees.
- **Godot** has no built-in FSM node; the community uses scripts directly or plugins. Godot 4's `AnimationTree` covers the animation-HSM use case.

For non-animation behaviour, most studios prefer behavior trees over HSMs once complexity grows — more on that shortly.

### AI States: The Classic Four

Enemy AI almost always starts with some variation of four states:

**Idle** — The enemy is stationary or performing ambient animations (breathing, looking around). It is scanning for the player. `update()` checks line-of-sight and distance; if the player is detected, transition to `Chase`.

**Patrol** — The enemy walks a predefined path. Still scanning for the player. Transition to `Chase` on detection, or back to `Idle` when the path is complete (or loop).

**Chase** — The enemy navigates toward the player. If it gets within attack range, transition to `Attack`. If it loses sight of the player for too long, transition back to `Idle` or `Patrol`. This is where you handle the "lost player" timer.

**Attack** — The enemy executes its attack animation and logic. When the attack concludes, check distance: still in range → loop back to `Attack`; player fled → `Chase`; player dead → `Idle`.

Each state has clean `enter()` setup (start nav agent, play anim, reset timer) and clean `exit()` teardown (stop nav agent, cancel anim). No flags. No "if was_attacking then stop animation" buried in the transition code — because `exit()` handles it.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Chase: player detected
    Idle --> Patrol: idle timer expires
    Patrol --> Chase: player detected
    Patrol --> Idle: waypoint loop complete
    Chase --> Attack: in range and cooldown ready
    Chase --> Patrol: lost sight too long
    Attack --> Attack: still in range
    Attack --> Chase: player fled
```
*The enemy is in exactly one of these four states at a time — no combination of booleans, just one active state with clean enter/exit hooks.*

### The Boolean-Flag Soup Anti-Pattern

To really understand why explicit states matter, look at what the alternative actually produces over time. A developer writes:

```
// Frame 1 of the enemy implementation
if distanceToPlayer < attackRange:
    isAttacking = true
    isPatrolling = false
    isChasing = false
```

Six months later, another developer adds a stun mechanic:

```
if isStunned:
    isAttacking = false
    isChasing = false
    // forgot to set isPatrolling = false
```

Now the enemy is stunned but the patrol logic still runs. Six more months: a rage mode:

```
if isRaging:
    attackDamage *= 2
    // but isRaging is checked in five different places, each with slightly
    // different combinations of the other flags
```

The machine has 2^N possible flag combinations, but only a handful are valid. The invalid ones are bugs. And you cannot reason about them without reading every place every flag is set. This is boolean-flag soup. The FSM reduces those 2^N combinations to exactly N valid states, with explicit transitions between them. Every invalid combination is simply unreachable.

---

## The Workflow (copy this)

Use this procedure whenever you need to add a new state machine — whether for screen flow, AI, or anything else.

**1. List every mode the thing can be in.**
Write them on paper. For a screen manager: MainMenu, Loading, Gameplay, Pause, GameOver, Settings. For an enemy: Idle, Patrol, Chase, Attack, Dead, Stunned. Do not skip any — ghost states come from forgotten modes.

**2. Draw the transitions.**
For each pair of states, ask: can you go from A to B? What triggers it? What guard must be true? A simple whiteboard diagram with arrows is fine. This catches impossible flows before you write a line of code.

**3. Write a base state interface or class.**
Three methods: `enter(owner)`, `update(owner, delta)`, `exit(owner)`. Keep it minimal.

**4. Write the machine class.**
Holds a reference to the current state (and a stack if you need PDA behaviour). Exposes `changeState(next)` or `push(next)` / `pop()`. Delegates `update` and `render` to the current state.

**5. Implement each state as a concrete class.**
Fill in `enter`, `update`, and `exit`. Put transition logic *inside* the state's `update` — the state calls `owner.stateMachine.changeState(...)` or `owner.stateMachine.push(...)` when its condition fires.

**6. Wire up the machine.**
Create the machine, create the initial state, call `changeState(initialState)` so `enter()` is called cleanly on startup.

**7. Test each transition in isolation.**
Force the machine into state A, then force the trigger condition, verify it lands in state B with the right side effects. States are small enough to unit test without a full game loop.

**8. Add guards last.**
Once the happy-path transitions work, layer in guards: minimum distances, cooldowns, "can only attack if has stamina." Guards belong in the `update()` check or in the machine's `changeState` method as a pre-condition.

---

## Produce the Artifact

This section walks you through building the two state machines that are this lesson's deliverable. You should be able to describe or sketch both from memory after working through this.

### Part A: The Screen-Flow Stack

**Setup:** You have a ScreenManager that owns a stack of IState objects. Four states: MainMenu, Gameplay, Pause, GameOver.

**States and their enter/exit hooks:**

```
// MainMenu
enter:  play menu music, show UI, enable menu input
update: wait for "Play" button event
exit:   stop menu music, hide UI, disable menu input
on Play → pop self, push Gameplay

// Gameplay
enter:  spawn player, start game music, enable gameplay input, start game timer
update: run game logic; on pause input → push Pause; on player death → pop self, push GameOver
exit:   disable gameplay input
// NOTE: no exit called on pause — Gameplay stays on the stack

// Pause
enter:  show pause overlay, disable gameplay input, slow time (optional)
update: wait for Resume or Quit input
exit:   hide pause overlay, restore time
on Resume → pop self  (Gameplay resumes underneath, no re-enter)
on Quit → pop self, pop Gameplay, push MainMenu

// GameOver
enter:  show game-over screen, record high score
update: wait for Restart or MainMenu input
exit:   hide game-over screen
on Restart → pop self, push Gameplay (fresh enter — intentional reset)
on MainMenu → pop self, push MainMenu
```

**The key moment to understand:** When the player presses Pause, the stack goes `[Gameplay, Pause]`. Gameplay's `exit()` is NOT called. When Resume is pressed and Pause is popped, Gameplay's `enter()` is NOT called. The game music keeps playing. The player is mid-air. The combo timer is still counting. This is exactly what you want.

Contrast with pressing Quit from the Pause menu: we pop Pause, then explicitly pop Gameplay (which calls Gameplay's `exit()` — stopping music, despawning player), then push MainMenu. Everything cleans up correctly because exit() runs.

**Verify your understanding:** Without looking above, answer these questions: After the player dies, what does the stack look like? If the player clicks Restart from GameOver, is Gameplay's `enter()` called? Why or why not?

### Part B: The Enemy AI Machine (Flat FSM)

**Setup:** An EnemyController component owns a StateMachine. Four states: Idle, Patrol, Chase, Attack.

**States and their hooks:**

```
// Idle
enter:  play idle animation, zero out velocity, reset lostPlayerTimer
update: scan for player (check distance + line-of-sight)
        if playerDetected → changeState(Chase)
        if idleTimer expires → changeState(Patrol)
exit:   cancel idle animation

// Patrol
enter:  pick next waypoint, play walk animation, start nav agent toward waypoint
update: scan for player → if detected, changeState(Chase)
        if reached waypoint → pick next or changeState(Idle)
exit:   stop nav agent, cancel walk animation

// Chase
enter:  play run animation, start nav agent toward player
update: update nav target to player position each frame
        if withinAttackRange AND attackCooldownReady → changeState(Attack)
        if lostSight AND lostPlayerTimer > threshold → changeState(Patrol)
exit:   stop nav agent, cancel run animation

// Attack
enter:  stop nav agent, play attack animation, trigger hitbox
update: wait for animation to finish
        if playerInRange → changeState(Attack)  // loop: attack again
        else → changeState(Chase)               // player fled
exit:   disable hitbox, reset attackCooldown timer
```

**The key moment to understand:** The attack cooldown is reset in `exit()` of Attack, not in `enter()`. This means it always resets when leaving Attack, regardless of which state you're going to. The hitbox is enabled in `enter()` and disabled in `exit()`. There is no flag anywhere. If the enemy is stunned by a player ability, you add a `Stunned` state and the transition `Chase → Stunned` (triggered by the stun event); when the stun expires, `Stunned → Chase`. The stunned state's `enter()` cancels the nav agent and plays the stagger animation; `exit()` resumes. No other state needs to know about stun.

### Part C: When to Graduate to a Behavior Tree

After building both machines above, ask yourself: what would it take to add a `Flee` state (enemy runs away at low health), a `CallForHelp` state (enemy alerts nearby allies), and a `Flank` state (enemy navigates to the player's side)?

With a flat FSM you now have 7 states and — if you want transitions between every reasonable pair — potentially dozens of arrows. Adding `GuardAlly` next week means more states and more arrows. The diagram becomes a plate of spaghetti. Transitions are hard to prioritize: what happens when the enemy is simultaneously in attack range AND at low health? Which transition fires? You need explicit priority ordering on the transitions, and that logic becomes hard to read.

**Behavior trees** solve this by replacing the transition graph with a tree of reusable *tasks* and *composites*:

- A **Sequence** node runs its children left-to-right and succeeds only if all succeed (like AND).
- A **Selector** (or Fallback) node tries children left-to-right and succeeds when the first one succeeds (like OR / priority).
- **Leaf tasks** are atomic actions: `MoveTo`, `PlayAnimation`, `AttackTarget`, `CheckDistance`.

Priority is baked into tree structure. The selector at the root tries "Is health low? → Flee" first, then "Is player in range? → Attack", then "Can I see player? → Chase", then "Patrol". The ordering is visible in the tree shape. Adding a new priority just means inserting a new branch at the right level.

**The decision rule in plain English:**

- Use a flat FSM when you have fewer than ~6–8 states and transitions are well-defined and stable.
- Use an FSM with hierarchy (HSM) when you have shared parent-level transitions (like `Alive → Dead`) that would otherwise repeat on every leaf state.
- Graduate to a behavior tree when you have more than ~8 distinct behaviours, when priorities among them are complex, or when a designer needs to author and tweak AI without touching code.

Behavior trees are not "better" than FSMs — they trade explicit state (you always know what state an FSM is in) for compositional flexibility (BT tasks are reusable across many agents). Many AAA games use both: a top-level FSM to switch between major modes (Combat, Exploration, Dead) and a behavior tree to drive the Combat sub-mode.

---

## Pitfalls

**1. Calling `enter()` and `exit()` manually in scattered places instead of routing through `changeState()`.**
*Fix:* The machine's `changeState` method is the only place `exit` and `enter` are called. If you're calling them directly anywhere else, you've broken the invariant. Add a linter comment or a code-review checklist item.

**2. Forgetting to call `enter()` on the initial state.**
*Fix:* In the machine constructor or `init()`, after setting `currentState`, explicitly call `currentState.enter(owner)`. The first state needs its setup just as much as any other.

**3. Transitioning inside `enter()` immediately.**
If `enter()` calls `changeState()` before the first `update()`, you get a double-transition: `exit()` of the second state fires before the outer `enter()` has finished. This is almost always a sign that the state is wrong — the thing you wanted to transition to immediately should just be the initial state.
*Fix:* Never call `changeState()` from inside `enter()`. If a condition is already true at entry, evaluate it in the first `update()`.

**4. Multiple transitions firing in the same frame.**
If `update()` calls `changeState(A)` and then later code in the same frame also calls `changeState(B)`, state B's `enter()` fires without A's `exit()` running properly.
*Fix:* After calling `changeState()`, return immediately from `update()`. Or queue the transition and apply it at the top of the next frame.

**5. Storing too much state inside the state object.**
If your `Chase` state object stores a reference to the enemy's current target, that reference is dangling when the state is not active — and if you reuse state object instances (flyweight pattern), it carries over from a previous activation.
*Fix:* State objects should be stateless (or nearly so). Per-activation data belongs on the `owner` (the entity), not the state. The state just reads and writes the owner.

**6. Forgetting the `pause()` / `resume()` hooks on the stack.**
In a PDA, when a state is covered by a pushed state, its `update()` stops. But what about sounds it started? Timers it's running? Without a `pause()` hook, music keeps playing under the pause menu, or a timer keeps ticking while the game is paused.
*Fix:* Add optional `pause()` and `resume()` hooks to your IState interface. States that own audio or timers implement them; others leave them empty.

**7. Deep nesting as a substitute for hierarchical states.**
Some developers solve the "Alive/Dead wrapper" problem by nesting `if (isAlive)` checks at the top of every state's `update()`. This is boolean-flag soup in disguise.
*Fix:* Model the hierarchy explicitly: either use an HSM, or use a two-level machine (outer machine for Alive/Dead, inner machine for the behavioural sub-states). The nesting is in the data structure, not in the conditionals.

**8. Designing screen flow without planning the Quit path.**
Every pushed state must eventually be popped. If you push a dialog without thinking about the "back" or "close" case, you get states that leak.
*Fix:* When you add any push to your transition diagram, immediately draw the corresponding pop path. Every pushed state must have a pop exit.

---

## Terms Used

- **Application state** — The meta-level mode of the program: which screen is showing, whether the game is paused. Distinct from game/simulation state.

- **Behavior tree (BT)** — A hierarchical task structure that drives agent AI using composites (Sequence, Selector) and leaf tasks. Replaces explicit transition graphs with tree-shaped priority ordering.

- **Boolean-flag soup** — The anti-pattern of using multiple independent booleans to track what a state machine should track, leading to invalid combinations and untestable code paths.

- **Enter / exit hooks** — The lifecycle callbacks (`enter()` and `exit()`) called when a state machine transitions into or out of a state. Used for setup and teardown.

- **Finite state machine (FSM)** — A computational model with a finite set of states, transitions between them, and exactly one active state at any time.

- **Game state** — The simulation data: player health, positions, inventory, score. Saved to disk. Distinct from application state.

- **Guard** — A boolean condition that must be true before a transition is allowed to fire.

- **Hierarchical state machine (HSM)** — An FSM extended to allow states to contain child FSMs, enabling shared parent-level transitions (e.g., any sub-state can be interrupted by a parent transition).

- **Idle state** — An AI state where the agent is stationary and scanning for stimuli, with no active navigation goal.

- **Opaque flag** — A flag on a screen state indicating that states below it in the stack do not need to be rendered (the top state fills the screen).

- **Patrol state** — An AI state where the agent navigates a predefined route while remaining alert to player detection.

- **Pause / resume hooks** — Optional lifecycle callbacks fired when a state in a PDA stack is covered or uncovered by a push/pop.

- **Pushdown automaton (PDA)** — An FSM variant that uses a stack of states instead of a single current state, enabling suspension and resumption of states (used for pause-over-gameplay screen flow).

- **Selector node** — A behavior tree composite that tries its children in priority order and succeeds when the first child succeeds.

- **Sequence node** — A behavior tree composite that runs children left-to-right and succeeds only if all children succeed.

- **State pattern** — The Gang of Four design pattern encoding an FSM as a set of objects (one per state) with polymorphic `enter`, `update`, and `exit` methods.

- **State stack** — The data structure backing a pushdown automaton. The top of the stack is the active state.

- **Transition** — A directed edge between two states, triggered by an event or a polled condition.

- **Update hook** — The per-frame callback (`update(delta)`) called on the active state, where per-frame logic and transition conditions are evaluated.

---

## Going Deeper

**Before the next rung, practice these:**

1. **Implement the screen stack from scratch.** Pick your language of choice, write the IState interface, the ScreenManager with push/pop/update/render, and all four screen states from Part A. Run it — even in a terminal with print statements instead of real rendering. The act of calling `push(Pause)` and watching Gameplay NOT call `exit()` will make the PDA click permanently.

2. **Build the enemy FSM in a real project.** Place a simple enemy in any engine — Unity, Godot, or a 2D canvas — and implement the four-state machine from Part B. Use actual nav (or fake it with a lerp). Add a `Stunned` state for bonus credit. Notice how adding Stunned requires touching only two transitions and one new class — nothing else changes.

3. **Draw the behavior tree version of the enemy.** Take your four-state FSM diagram and convert it to a behavior tree on paper. Add a Flee-at-low-health priority above everything else. Notice how the priority is visible in tree structure vs. buried in transition guards in the FSM. This is the moment the BT value proposition becomes concrete.

4. **Read David Harel's "Statecharts: A Visual Formalism for Complex Systems" (abstract/intro at minimum).** It is a 1987 paper that invented the hierarchical state machine formalism that underlies most game animation systems. Reading the motivation section alone will calibrate your intuition for when flat FSMs break down.

5. **Study one real behavior tree library.** Look at the source of a lightweight open-source BT library (there are several for Unity, Godot, and standalone C++/C#). Pay attention to how the tick/return-status protocol works (`SUCCESS`, `FAILURE`, `RUNNING`) — that three-value return is the mechanism that makes composites work.

**Bridging to L09 — Content as Data: Data-Driven Design and Save Systems:**

Notice that both state machines you built this lesson are *imperative*: the transitions are hardcoded in `update()` methods. A designer who wants to add a new enemy type with different state thresholds must ask a programmer to change the code. The natural next step is to ask: what if the states, transitions, and guard values were *data* — read from a JSON or XML file at startup? Then a designer can author new enemy types in a spreadsheet without touching code.

That is exactly what L09 is about. Data-driven design is the discipline of pulling configuration out of code and into assets. It applies to everything: enemy stats, level layouts, item properties — and, yes, state machine definitions. L09 will also cover the flip side: save systems, which are the mechanism for persisting game state (the simulation data we carefully distinguished from application state today) across sessions. Understanding what *is* state and how it flows — which you now do — is the prerequisite for understanding how to serialize and restore it correctly.
