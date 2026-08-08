# L04 — Behavior Over Time: Finite, Hierarchical, and Pushdown State Machines

> **Boolean soup is a design smell**: the moment you need more than two or three flags to track what a character is "doing right now," you have accidentally reinvented the state machine — badly.

**Tier:** Novice  ·  **Lesson handle:** Implement a character controller (standing, jumping, ducking, diving) first as a tangle of booleans to feel the pain, then as a clean state machine, then extend it with a pushdown automaton so the character can return to its previous state after an interruption.

---

## Intuition

Imagine a vending machine. When it is waiting for money, it ignores the "dispense" button entirely — not because it is broken, but because it is in the *wrong state* for that input to mean anything. Once you have put in enough coins, the machine transitions to a "ready to dispense" state, and now pressing the button does something. After it dispenses, it goes back to waiting.

The vending machine has a small number of clearly defined situations it can be in. From any given situation, only certain events can move it to another situation. Every other event is either ignored or triggers an error buzzer. Nothing about the machine changes structurally between states — it is always the same metal box — but its *behavior* is completely different depending on which state it is in.

That is a finite state machine. There are a finite number of states (waiting, has-money, dispensing, sold-out). There are transitions that move between them, usually triggered by some input or event. And crucially, the machine is always in exactly one state at a time.

Your game character works the same way. When she is standing, pressing Jump should launch her into the air. But if she is already in the air, pressing Jump should do nothing — or maybe trigger a double-jump, if the design allows it. If she is ducking, pressing Jump should make her stand up first, not teleport her skyward from a crouch. These are not arbitrary rules. They are the edges in a state graph.

The problem is that most programmers discover the state machine *after* the fact — after the code already looks like a plate of spaghetti.

---

## What's Actually Happening

### The Boolean Flag Trap

You start simple. Your character can stand and jump:

```
isJumping = false
```

Press jump: set `isJumping = true`, apply upward velocity. When she lands: set `isJumping = false`. Clean.

Then the designer asks for ducking. Fine:

```
isDucking = false
```

Press down: set `isDucking = true`. But wait — what if the player presses down *while jumping*? That should be a dive-bomb, not a duck. So:

```
if isJumping and pressedDown:
    isDiving = true  # new flag
```

Now you have three flags. What combinations are valid? Standing-not-jumping-not-ducking is fine. Jumping-not-diving is fine. Jumping-and-diving is fine. But standing-and-diving? That should be impossible. Standing-and-jumping? Also impossible — you are either on the ground or in the air. You are already managing invalid state in your head, not in your code.

Then the designer asks for a wall-slide state. And a ledge-hang state. And a swimming state. Each new state explodes the number of flag combinations you must mentally track, and only some of those combinations are legal. Your `update()` method becomes a maze of nested `if` statements where the order of checks matters in ways that are not obvious from reading the code, where bugs hide in the dark corners of flag combinations nobody tested.

This is what Robert Nystrom calls "the hairy ball of state": you have distributed state across a collection of booleans and implicit assumptions, and it is impossible to reason about correctly.

### The Core FSM Model

The finite state machine (FSM) replaces all those flags with one canonical answer to the question: "what is the character doing right now?" At any moment, she is in exactly one state. That state determines how inputs are processed and what happens every frame.

A minimal FSM has four ingredients:

1. **States** — a fixed set of situations the machine can be in. In our character example: STANDING, JUMPING, DUCKING, DIVING.
2. **Inputs** (or events) — things that can happen. PRESS_JUMP, PRESS_DOWN, RELEASE_DOWN, LAND, HIT_CEILING.
3. **Transitions** — rules of the form "if you are in state X and input Y arrives, move to state Z." Not every input is valid in every state; unrecognized inputs are simply ignored.
4. **Actions** — code that runs as a result of being in a state (on entry, on exit, or every frame while active).

The machine can only be in one state at a time. You never need to ask "but what if `isJumping` and `isDucking` are both true?" Because those two conditions cannot both be true when state is represented as a single enum value.

```mermaid
stateDiagram-v2
    [*] --> STANDING
    STANDING --> JUMPING: PRESS_JUMP
    STANDING --> DUCKING: PRESS_DOWN
    JUMPING --> DIVING: PRESS_DOWN
    JUMPING --> STANDING: LAND
    DUCKING --> STANDING: RELEASE_DOWN
    DIVING --> STANDING: LAND
```

*The character controller's full transition graph — every arrow is a recognized input, and every box is a state the character is fully in.*

### Enum-and-Switch: The Pragmatic First Step

The cheapest way to build an FSM is an enum plus a switch statement:

```
enum CharacterState { STANDING, JUMPING, DUCKING, DIVING }

currentState = STANDING

function handleInput(input):
    switch currentState:
        case STANDING:
            if input == PRESS_JUMP:
                currentState = JUMPING
                velocity.y = JUMP_FORCE
            elif input == PRESS_DOWN:
                currentState = DUCKING
                # shrink hitbox
        case JUMPING:
            if input == PRESS_DOWN:
                currentState = DIVING
                velocity.y = -DIVE_FORCE
        case DUCKING:
            if input == RELEASE_DOWN:
                currentState = STANDING
                # restore hitbox
        case DIVING:
            if input == LAND:
                currentState = STANDING
```

This is already a massive improvement over the boolean soup. You can read the transitions directly. You cannot get into an impossible combination. Adding a new state means adding a new case, not auditing every existing `if` statement for interactions.

The enum-and-switch approach is the right choice for simple FSMs. Nystrom is clear about this in *Game Programming Patterns*: do not reach for the object-oriented version until the switch statement becomes unwieldy.

### Entry and Exit Actions

One thing the enum-and-switch version handles awkwardly is code that should run exactly once when you enter or leave a state — resizing the hitbox when ducking starts, triggering an animation when jumping begins, playing a landing sound when you touch the ground.

If you check state every frame and run behavior based on it, you end up adding guard variables to track "did I just enter this state?" That is the boolean trap sneaking back in.

The cleaner approach is to make transitions explicit:

```
function transition(newState):
    # run exit action for current state
    switch currentState:
        case DUCKING: restoreHitbox()
        case JUMPING: stopJumpAnimation()
    
    currentState = newState
    
    # run entry action for new state
    switch currentState:
        case DUCKING: shrinkHitbox()
        case JUMPING: playJumpAnimation()
```

Now `shrinkHitbox()` is called exactly once, when you enter DUCKING. `restoreHitbox()` is called exactly once, when you leave DUCKING. No guard flags needed.

### State Objects: The OOP Upgrade

When your switch statement grows large enough that it becomes hard to navigate, or when each state needs to carry its own data (a timer, a sub-counter, a reference), it is time to promote each state to an object.

The classic State pattern gives each state a class with the same interface:

```
interface CharacterState:
    function handleInput(character, input)
    function update(character)
    function onEnter(character)
    function onExit(character)
```

Your standing, jumping, ducking, and diving behaviors become classes that implement this interface. The character holds a reference to its current state object:

```
class Character:
    currentState: CharacterState = StandingState()
    
    function handleInput(input):
        currentState.handleInput(this, input)
    
    function update():
        currentState.update(this)
    
    function transition(newState):
        currentState.onExit(this)
        currentState = newState
        currentState.onEnter(this)
```

```
class JumpingState implements CharacterState:
    function onEnter(character):
        character.velocity.y = JUMP_FORCE
        character.animator.play("jump")
    
    function handleInput(character, input):
        if input == PRESS_DOWN:
            character.transition(DivingState())
    
    function update(character):
        if character.isOnGround():
            character.transition(StandingState())
    
    function onExit(character):
        character.animator.stop("jump")
```

Each state class is a self-contained capsule of behavior. Adding a new state — say, a WallSlideState — means writing a new class, not touching the existing ones. This is the Open/Closed principle in action: open for extension, closed for modification.

A practical note on state object lifetime: you can either create fresh state objects on every transition (simple, slightly more allocation) or use a set of preallocated singleton-style state instances shared across all characters. For simple states with no per-instance data, singletons work fine and save garbage collection pressure. For states that need to remember something (how long they have been active, what sub-state they are in), create fresh instances.

### Guards: Transitions with Conditions

A guard is a condition that must be true for a transition to fire. "Press jump" transitions to JUMPING — but only if the character is on the ground. The guard filters out invalid transitions before they happen.

In an enum-and-switch FSM, guards are just `if` statements inside the case. In a state object FSM, they live inside `handleInput` or `update`. Either way, the concept is the same: not every input should cause a transition, only inputs that are both recognized in the current state and whose guard condition is satisfied.

Guards also encode game feel. A coyote-time window (a brief period after walking off a ledge where jumping is still allowed) is implemented as a guard: "allow PRESS_JUMP to transition to JUMPING if `coyoteTimer > 0`, even if `isOnGround` is false." That timer, updated in the STANDING state's exit code and decremented in whatever state follows, captures a design rule that would have been a mystery boolean in the spaghetti version.

```
function handleInput(input):
    if input == PRESS_JUMP and (isOnGround or coyoteTimer > 0):
        transition(JumpingState())
        coyoteTimer = 0   // consumed — no double jump off the same ledge

function update(dt):
    if not isOnGround:
        coyoteTimer -= dt   // ticks down after leaving the ground
```

### Hierarchical State Machines (HFSMs)

Flat FSMs have a scaling problem. Imagine your character now has a dozen states: standing, walking, running, crouching, crouching-walking, jumping, double-jumping, falling, wall-sliding, ledge-hanging, swimming, climbing. Half of those states share the same response to TAKE_DAMAGE: play a hurt animation and subtract health. The other half share PRESS_PAUSE: pause the game.

In a flat FSM, you have to duplicate that TAKE_DAMAGE logic in every state that handles it. Change the hurt animation later, and you have twelve places to update.

The Hierarchical State Machine solves this by nesting states inside superstates. You might have an ON_GROUND superstate that contains STANDING, WALKING, RUNNING, and CROUCHING. Any behavior common to all ground states lives in ON_GROUND. Behaviors specific to running live only in RUNNING.

When an input arrives, the machine checks the most specific (deepest) state first. If that state does not handle it, the input bubbles up to the parent superstate. If the parent does not handle it, it keeps bubbling. This inheritance of behavior is the key insight: a substate *overrides* its parent for inputs it cares about, and *inherits* its parent's behavior for everything else.

Practically speaking, HFSMs are often implemented by giving state objects a parent pointer:

```
class RunningState implements CharacterState:
    parent: OnGroundState  # shared superstate
    
    function handleInput(character, input):
        if input == PRESS_JUMP:
            character.transition(JumpingState())
            return  # handled here, don't bubble up
        
        # not handled — delegate to parent
        parent.handleInput(character, input)
```

Animation systems in game engines lean heavily on HFSMs. Unity's Animator and Unreal's Animation Blueprint both expose a node-based HFSM where you can nest state machines inside states. A "locomotion" superstate handles all the ground movement states, and they all inherit a common "apply root motion" behavior from the parent layer. The practical payoff of understanding HFSMs is that you will be able to read and reason about these systems rather than just clicking at them blindly.

### Pushdown Automata: The State Stack

Here is a problem flat FSMs cannot solve cleanly: the character is running. She falls into a hole. While falling, she grabs a ledge — entering the LEDGE_HANG state. She pulls herself up. She should return to... what? Running? Standing? Falling, technically, is the prior state, but she should not resume falling after pulling up.

The real problem is: what was she doing *before* the interruption? A flat FSM does not remember. Every transition is one-way; the machine has no memory of where it came from.

A pushdown automaton fixes this by replacing the single "current state" with a stack of states. The top of the stack is always the active state. Three operations are possible:

- **Push**: start a new state on top of the stack, suspending the previous one. The suspended state remembers it was interrupted.
- **Pop**: exit the current state and resume the one below it on the stack.
- **Replace**: pop and push in one move — transition with no intent to return. This is what a flat FSM always does.

Applied to our character:

```
stack: [STANDING]

player presses jump:
    push JUMPING
stack: [STANDING, JUMPING]

player is jumping, falls into grab-ledge trigger:
    push LEDGE_HANG
stack: [STANDING, JUMPING, LEDGE_HANG]

player pulls up:
    pop LEDGE_HANG
stack: [STANDING, JUMPING]  # resumes jumping logic, notices she is now on top of the ledge

player lands:
    pop JUMPING
stack: [STANDING]  # back to standing
```

This is exactly how game dialogue systems work. The character is walking around (EXPLORE state). She walks into an NPC trigger. Push DIALOGUE. Player talks through the conversation. Pop DIALOGUE. She resumes EXPLORE exactly where she left off — walking in the same direction, with the same momentum, as if the dialogue was a transparent overlay.

Inventory screens, cutscenes that interrupt gameplay, tutorial overlays, pause menus — all of these are pushdown automaton uses at the game-level FSM layer.

The stack does not have to be deep. Most game systems cap it at two or three levels. The key discipline is making sure that every push is matched by an eventual pop, and that popped states resume sensibly (you may need to refresh their entry logic or just let them continue from where they were suspended, depending on what the state tracks).

### Concurrent / Orthogonal State Machines

Sometimes a character needs to track multiple independent dimensions of behavior simultaneously. Her *movement* can be standing, walking, or running. Her *equipment* can be unarmed, holding a gun, or holding a sword. Her *status* can be normal, poisoned, or on fire. These three dimensions are genuinely independent — being poisoned does not change whether she is walking or running. Running does not change whether she is on fire.

You could model this as one giant FSM with every combination of states (STANDING_UNARMED_POISONED, WALKING_GUN_ONFIRE, etc.). That quickly becomes unmanageable.

The alternative is multiple concurrent FSMs running in parallel, one per independent dimension. Each machine manages its own state. Each frame, all machines update independently. Inputs are routed to whichever machine cares about them.

Concurrent FSMs are sometimes called orthogonal state machines, because the state dimensions are orthogonal (independent) of each other. This is the model behind many animation layer systems: one layer handles full-body movement, another handles arm/weapon animations, a third handles facial expressions. Each layer is a state machine. They run in parallel and get blended together at the end.

The tradeoff is coordination. If the machines are not fully independent — if being on fire should prevent running, for example — you need to add communication between them. Too much cross-machine communication is a sign that the dimensions are not truly orthogonal and should maybe be modeled differently.

### Where FSMs Appear in Real Engines

**Animation (Unity Animator, Unreal AnimGraph, Godot AnimationTree):** The bones of these tools are HFSMs. Each node in the graph is a state. Transitions have conditions (guards). Sub-state machines are literally nested FSMs. Understanding the pattern makes you a faster user of these tools.

**AI behavior:** Enemy AI in action games is often a flat or hierarchical FSM: PATROL → ALERT → CHASE → ATTACK → SEARCH → PATROL. The transitions are triggered by perception events (player spotted, player lost, player dead). Before behavior trees became the dominant idiom for complex AI, FSMs were universal in game AI. They are still common for simple enemies and bosses because they are easy to tune and debug.

**Game-level flow control:** Main menu, loading screen, gameplay, pause, game over — this is an FSM at the application level. Many games implement this explicitly with a GameStateManager that runs one state at a time and handles transitions between them.

**Network protocol state:** Connection handshaking, session negotiation, in-game sync — all modeled as FSMs in network programming.

**Narrative / dialogue systems:** Conversation trees are acyclic graphs, but managing which phase of a quest is active (not started, started, objective complete, handed in, failed) is an FSM.

---

## The Workflow (copy this)

This is the procedure to build an FSM from scratch. Follow these steps every time:

1. **List every distinct behavioral situation.** Ask: "what are all the ways the object can *be* right now?" For a character controller, that is something like: standing, jumping, ducking, diving. Do not list flags; list situations.

2. **Draw the transition graph.** Put each state in a box. Draw an arrow between any two states where a transition is possible. Label each arrow with the input or event that triggers it and any guard condition. If you cannot draw this on paper in five minutes, your state set is probably not right yet.

3. **List the entry and exit actions for each state.** For each state box, note: "what do I need to do the moment I enter this state?" and "what do I need to undo or finalize when I leave?"

4. **Decide on implementation style.** Fewer than five or six states with simple per-state logic? Use enum-and-switch. More states, or states that need their own data? Use state objects.

5. **Implement the core loop first.** Get transitions working with no entry/exit actions. Hardcode the state in a variable and verify that inputs correctly move between states before adding any behavior.

6. **Layer in entry and exit actions.** Route all transitions through a single `transition()` function (or method) that calls `onExit` and `onEnter` consistently. Never change the state variable directly from outside this function.

7. **Test each state in isolation.** Manually put the object into each state and verify its behavior independently before testing transition sequences.

8. **Test transitions in sequence.** Walk through every edge in your graph and verify the expected behavior at each step.

9. **Extend with HFSM if duplication appears.** If you notice two or three states handling the same input the same way, extract a superstate that handles it. Substates inherit and can override.

10. **Extend with pushdown if "resume after interruption" appears.** If you need to return to a previous state after a temporary one, replace the single-state variable with a stack.

---

## Produce the Artifact

Work through this in three stages. Use whatever language you are comfortable with — Python, C#, GDScript, JavaScript, Rust. The concepts are the same.

### Stage 1: The Boolean Tangle (feel the pain)

Implement a character controller with these four behaviors: standing, jumping, ducking, diving. Rules:
- Standing: can jump (press J), can duck (press D).
- Jumping: can dive (press D while airborne).
- Ducking: can stand again (release D).
- Diving: lands and returns to standing automatically (call `land()` after a frame or two).

Do it entirely with booleans: `isJumping`, `isDucking`, `isDiving`. Write `handleInput(input)` and `update()` using nested `if` statements.

Then answer honestly: how many illegal combinations of booleans are theoretically possible? (`isJumping and isDucking` — can that happen? What prevents it?) How many checks do you have to add to prevent impossible states? How confident are you that the code is correct?

### Stage 2: The Clean State Machine

Replace the booleans with a single `currentState` enum: `STANDING`, `JUMPING`, `DUCKING`, `DIVING`.

Rewrite `handleInput(input)` as a switch on `currentState`. Rewrite `update()` the same way. Route all transitions through a `transition(newState)` function that handles entry and exit actions.

Add these entry/exit behaviors to verify they fire correctly:
- Enter JUMPING: print "launched into air"
- Exit JUMPING: print "left air"
- Enter DUCKING: print "hitbox shrunk"
- Exit DUCKING: print "hitbox restored"

Run the same input sequences you tested in Stage 1. Verify the same external behavior. Notice that the "hitbox shrunk" and "hitbox restored" messages fire exactly once per transition, not every frame.

Count the lines of `handleInput`. It should be shorter and easier to read than the boolean version. Count the number of places where illegal states are *structurally impossible*, not just guarded against.

### Stage 3: The Pushdown Automaton

Now add an INTERRUPTED state that represents something like taking a hit or activating a timed ability — a brief state the character enters and then *returns from* to whatever she was doing before.

Extend your implementation:
- Replace `currentState` with a `stateStack` (a list or array, treated as a stack).
- Add `push(newState)` — adds to the top of the stack, calls `onEnter` for the new state.
- Add `pop()` — calls `onExit` for the top state, removes it, calls nothing for the resumed state (it was already entered and was just suspended).
- Add `replace(newState)` — pops and pushes (for transitions with no intent to return).
- Use `replace` everywhere your Stage 2 transitions were. Use `push`/`pop` only for the INTERRUPTED state.

Test this sequence:
1. Start in STANDING.
2. Press J — transition to JUMPING via `replace`.
3. Trigger INTERRUPTED via `push` — stack is now [STANDING, JUMPING, INTERRUPTED].
4. Interrupt ends, call `pop` — back to JUMPING.
5. Call `land()` — JUMPING transitions via `replace` to STANDING.

Verify the final stack is just [STANDING]. Verify that JUMPING's behavior resumed correctly after the interrupt ended — she is still airborne, still applying gravity, still waiting to land.

---

## Pitfalls

1. **Transitioning directly to a state by setting the variable instead of calling `transition()`.** You end up with entry/exit actions that silently do not fire. You discover this six hours later when a hitbox refuses to restore.

   *Fix:* Make the state variable private. Never set it from outside `transition()`. If your language supports it, make `transition()` the only mutator.

2. **Handling inputs in `update()` instead of `handleInput()`.** Mixing per-frame polling with event handling blurs the separation between "what am I doing?" and "what just happened?" and makes it hard to add input buffering later.

   *Fix:* Route discrete player inputs to `handleInput()`. Route time-based logic (gravity, timers, checking if on the ground) to `update()`.

3. **Not having explicit transitions for every valid edge in your graph.** You decide that DIVING automatically transitions to STANDING when `land()` is called, but you forget to add the `land()` handler in the DIVING case. The character gets stuck.

   *Fix:* Keep your transition graph diagram up to date as you code. Every arrow in the graph must have corresponding code. Every case in your switch must handle only the inputs that are arrows from that node.

4. **Building an HFSM prematurely.** You have four states and you immediately build an inheritance hierarchy because it feels more "correct." Now you have six classes and a parent pointer you do not need yet.

   *Fix:* Start flat. Introduce hierarchical structure only when you see duplication that cannot be cleaned up any other way. Nystrom is explicit about this: prefer simplicity, upgrade when the pain is real.

5. **Letting state objects talk to each other directly.** Your JumpingState calls a method on StandingState to share some data. Now the states are coupled and you cannot change one without affecting the other.

   *Fix:* State objects should communicate only through the host object (the Character). Everything a state needs from the world, it gets via the Character reference passed into its methods.

6. **Using the state stack for everything, including transitions that should not return.** You push every state, the stack grows unbounded, and you have a memory leak that is also conceptually wrong.

   *Fix:* Pushdown automata are for temporary interruptions with a return. They are not a replacement for flat transitions. Most transitions in a typical FSM should be `replace`. Only a small number — pause menus, dialogues, temporary status effects — warrant `push`/`pop`.

7. **Failing to handle the "resume" semantics correctly when popping.** You pop back to a jumping state, but the character is now standing on the ground (the landing already happened while she was interrupted). The popped state runs its airborne logic on a grounded character.

   *Fix:* Either have the pop trigger a fresh `onEnter` (re-evaluate the situation from scratch) or have `update()` immediately check for a required state change on the first frame after resumption. The right choice depends on your game's needs, but you must make it consciously.

---

## Terms Used

- **Finite State Machine (FSM):** A model of computation (and system design) where an object is always in exactly one of a finite set of states, and transitions between states are triggered by inputs or events.
- **State:** A distinct behavioral situation an object can be in. In an FSM, being in a state determines how inputs are processed and what happens each update.
- **Transition:** A rule that moves the machine from one state to another, triggered by a specific input or event.
- **Guard:** A condition that must be true for a transition to fire. If the guard fails, the input is ignored or another transition is evaluated.
- **Input (Event):** Something that can cause a transition — a button press, a collision, a timer expiring, a message from another system.
- **Entry action:** Code that runs exactly once when the machine enters a state.
- **Exit action:** Code that runs exactly once when the machine leaves a state.
- **Enum-and-switch FSM:** An FSM implemented with a single enum variable tracking current state and switch statements dispatching behavior.
- **State pattern:** The object-oriented design pattern where each state is represented as a class implementing a common interface; the host object delegates to its current state object.
- **Hierarchical State Machine (HFSM):** An FSM where states can be nested inside superstates. Substates inherit their superstate's behavior for inputs they do not handle themselves.
- **Superstate:** A parent state in an HFSM whose behavior is inherited by its child states.
- **Substate:** A child state inside a superstate in an HFSM. It overrides the superstate for inputs it handles explicitly.
- **Pushdown automaton (PDA):** An extension of the FSM that uses a stack of states instead of a single state. Pushing adds a new active state while suspending the previous one; popping resumes the suspended state.
- **State stack:** The underlying data structure of a pushdown automaton — a LIFO stack where the top element is always the active state.
- **Push:** Adding a new state to the top of the state stack, suspending the current state.
- **Pop:** Removing the current state from the top of the stack, resuming the state below.
- **Replace:** Swapping the current state for a new one without the ability to return — equivalent to a flat FSM transition implemented in a PDA context.
- **Concurrent (orthogonal) state machines:** Multiple independent FSMs running in parallel, each managing a different dimension of an object's behavior.
- **Coyote time:** A game-feel technique where the jump input is accepted for a brief window after the character walks off a ledge, implemented as a guard on the JUMP transition.
- **Boolean soup:** Informal term for the anti-pattern of tracking behavioral state through a collection of flags, producing an exponential number of theoretically possible (but mostly invalid) combinations.
- **Animation state machine:** An FSM or HFSM embedded in a game engine's animation system (Unity Animator, Unreal AnimGraph, Godot AnimationTree) where each state is an animation clip or blend tree and transitions are driven by parameter values.

---

## Going Deeper

**Practice these before moving on:**

- Extend your Stage 3 character controller with a SWIMMING state. It should push onto the stack when the character enters water and pop when she exits, resuming whatever she was doing (standing on the bottom, falling from above, etc.). Notice how natural the stack makes this feel versus how you would have handled it with flags.
- Add a double-jump. This requires the JUMPING state to track how many jumps have been used — a piece of data that lives in the state itself, not in the character. If you are using the enum-and-switch approach, this is the moment where you will feel the pressure to upgrade to state objects.
- Build a simple enemy patrol AI: PATROL (walks back and forth), ALERT (stops and looks around for a moment), CHASE (runs toward the player), ATTACK (plays attack animation if in range), SEARCH (returns to last known position, then goes back to PATROL). Draw the transition graph first. Notice how reading the graph is enough to understand the enemy's entire behavior.
- If you are using Unity, open the Animator window on any humanoid character. Find the state machine layers. Trace one transition from a ground-locomotion state to an airborne state. Find the condition (guard). Now you are reading an HFSM, not clicking randomly.
- Read the State chapter of *Game Programming Patterns* by Robert Nystrom, available free at gameprogrammingpatterns.com. Pay special attention to his discussion of when to stay flat versus when to go hierarchical or pushdown. His honesty about tradeoffs is more useful than any tutorial that presents one approach as universally correct.

**Before the next rung:**

The State pattern gives behavior a *memory* — the object knows what it has been doing and acts accordingly. But it handles inputs reactively: the state receives an input and decides what to do with it.

The next rung introduces the **Command pattern**, which takes the opposite perspective. Instead of asking "what state am I in, and how does this input affect me?", the Command pattern asks "what action is being requested, and how do I represent that action as a first-class object?" Commands are packets of intent that can be stored, queued, replayed, undone, and transmitted across a network.

The connection runs deeper than it looks: a pushdown automaton's state stack and a Command's undo stack are cousins. Both use a stack to manage history. Both allow "going back." In a complete game input system, you often see FSMs and Commands working side by side: the FSM decides whether an input is valid given the current state, and if it is, it creates and executes a Command object that performs the actual action and records itself for potential undo. Understanding that flow — state machine as gatekeeper, command as executor and historian — is where you start building serious game systems instead of one-off scripts.
