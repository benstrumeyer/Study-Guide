# L05 — Actions as Objects: Input Remapping, Undo, Replay, and AI

> **Reify the verb**: wrapping an action in an object gives you the power to queue it, undo it, record it, and hand it to anyone.

**Tier:** Intermediate  ·  **Lesson handle:** Build an input handler that translates raw button presses into Command objects, make the buttons fully rebindable at runtime, point the same commands at an AI-controlled actor, and add execute/undo so the player can step a turn-based move backward.

---

## Intuition

Picture a restaurant. The waiter does not walk into the kitchen and personally flip your omelette. Instead, he takes a small slip of paper, writes "one omelette, extra cheese," and hands it to the chef. That slip of paper is a *command*. It is a thing, not an event. You can pin it to a corkboard and cook it later. You can hand it to a different chef if the first one is busy. You can pull it back and cancel it if the customer changed their mind. You can photograph every order slip that came in during the lunch rush and replay them to figure out why service slowed down.

That is the whole pattern. An **action** — something that would ordinarily happen invisibly inside a function call — gets promoted into a first-class **object**. The object knows how to perform the action (the `execute` method) and, optionally, how to reverse it (the `undo` method). Whoever holds the object can decide *when* and *where* to run it, and can keep a list of what has already been run.

In a game without Command, pressing the spacebar calls `player.jump()` directly. The keypress and the jump are fused together. You cannot rebind the spacebar, because the code literally says "spacebar → jump". You cannot let an AI jump the player, because the AI has no keyboard. You cannot undo a jump, because the jump happened and is gone. You cannot record the session for a replay, because there is no record of what happened, only that it happened.

In a game *with* Command, pressing the spacebar creates a `JumpCommand` object and hands it to an executor. The executor calls `execute()` on it. The jump still happens — but now you have the object in your hand. Hold onto it and you have a history. Swap out which object maps to the spacebar and you have rebinding. Hand the object to an AI unit instead of the player and you have AI that reuses the exact same action logic. Ask the object to reverse itself and you have undo.

Robert Nystrom's *Game Programming Patterns* calls this "one of my favorite patterns," and for good reason: it is a force multiplier. Every feature built on Command — undo, replay, deferred execution, networked actions — flows naturally from the same structural idea. You pay for the pattern once and get the features almost for free.

---

## What's Actually Happening

### The core structure

Command is a classic GoF (Gang of Four) behavioral pattern. In its game-programming form it has four parts:

**1. The Command interface (or abstract base class)**

Every concrete command implements a common interface. At minimum this is a single method:

```
interface Command {
    execute()
}
```

For undo support, add:

```
interface Command {
    execute()
    undo()
}
```

That is it. Two methods. Everything else is a concrete subclass.

**2. Concrete commands**

Each action in your game becomes a class. A `MoveCommand` stores the direction and the magnitude. A `AttackCommand` stores the target. A `UseItemCommand` stores which item. Each class implements `execute()` to perform its action and `undo()` to reverse it.

The key insight is that a concrete command usually stores the *parameters* for the action at creation time, not at execution time. When the player presses right, you create `new MoveCommand(actor, Direction.RIGHT, 1)`. That object is now a complete description of what to do. You can serialize it to disk, send it over the network, or store it for later — all without executing it yet.

**3. The invoker**

This is the thing that holds and fires commands. In a game this is typically your **input handler**, a **command queue**, or an **AI brain**. The invoker does not know *what* the command does; it just knows when to call `execute()` on it. This decoupling is the whole point. The invoker is ignorant of the receiver.

**4. The receiver**

This is the object that actually gets affected — the player character, an NPC, the game world. The receiver does not know it is being commanded; it just has a normal `move()` or `attack()` method that the command calls.

### Decoupling invoker from receiver

Without Command, the flow looks like this:

```
InputSystem → directly calls → PlayerCharacter.jump()
```

The input system *knows* it is talking to a `PlayerCharacter`. It has a hard dependency on that specific type.

With Command, the flow looks like this:

```
InputSystem → creates → JumpCommand(someActor)
                               ↓
                          executor calls execute()
                               ↓
                          JumpCommand calls → someActor.jump()
```

The input system only knows it creates a `Command`. The `JumpCommand` only knows it has an actor with a `jump()` method. `someActor` could be a player, an NPC, or a unit in a strategy game. The input system does not care. This is what Nystrom means when he describes Command as a way to "parameterize objects by an action."

### Runtime rebinding

If your input handler is just a lookup table from button to `Command`, rebinding becomes trivial:

```
// Before rebinding
buttonMap[Button.SPACE] = new JumpCommand(player)

// Player goes to settings and remaps jump to B button
buttonMap[Button.SPACE] = null
buttonMap[Button.B] = new JumpCommand(player)
```

No recompilation. No `if (button == SPACE)` chains to edit. The table drives everything.

In practice, most games store this mapping in a config file or save data so it persists across sessions. On load, you read the binding config and reconstitute the command objects. On save, you serialize the mapping. The command objects themselves never need to be serialized — only the binding (which button maps to which command type) needs to be stored, because the objects are created fresh from that mapping.

### Commanding any actor — player and AI unified

Here is where Command becomes genuinely powerful for game architecture. Consider a turn-based strategy game. On the player's turn, you read input and build a command. On an AI turn, the AI *also* builds a command — using exactly the same command classes. The execution pipeline is identical:

```
// Player turn
Command cmd = inputHandler.readCommand(playerUnit)
cmd.execute()

// AI turn
Command cmd = aiSystem.decideCommand(aiUnit)
cmd.execute()
```

The `MoveCommand` that the AI creates and the `MoveCommand` that the player creates are the same class. They go through the same executor. They can be undone by the same undo system. They appear identically in a replay file. The AI is not a special case; it is just another invoker.

This unification also helps with **testing**. You can script a sequence of commands in a test, feed them to the executor, and verify the game state at each step — without needing a human player or a live input device.

### Execute and undo: storing enough state

For undo to work, a command must know how to reverse itself. This means it needs to capture enough state *before* executing to restore things afterward. There are two common approaches:

**Store the delta.** If you moved right by one tile, undo is moving left by one tile. `MoveCommand` stores the direction it moved and undo moves the opposite direction. Simple, but fragile if the world state is complex — what if moving right triggered a door to open?

**Store a snapshot of affected state.** Before executing, the command saves the state it will change. Undo restores that saved state. More robust, sometimes more expensive in memory.

For most game commands, the delta approach is fine. The snapshot approach is worth it when commands have cascading side effects that are hard to invert mathematically.

A critical rule: **capture the state you need for undo at construction time or at the start of `execute()`, before you change anything.** If you wait until after you've already mutated the world, the information you needed is gone.

```
class MoveCommand {
    constructor(actor, dx, dy) {
        this.actor = actor
        this.dx = dx
        this.dy = dy
        // Capture position NOW, before execute changes it
        this.previousX = actor.x
        this.previousY = actor.y
    }

    execute() {
        this.actor.x += this.dx
        this.actor.y += this.dy
    }

    undo() {
        this.actor.x = this.previousX
        this.actor.y = this.previousY
    }
}
```

### The undo stack

Once you have command objects with `undo()`, building an undo system is just list management:

```
undoStack = []

function doCommand(cmd) {
    cmd.execute()
    undoStack.push(cmd)
}

function undoLastCommand() {
    if (undoStack.length > 0) {
        cmd = undoStack.pop()
        cmd.undo()
    }
}
```

For redo, you maintain a second stack. When you undo, you push the command onto the redo stack. When you redo, you pop from the redo stack, execute again, and push back onto the undo stack. If the player issues a *new* command after undoing, you clear the redo stack — the branching future is gone.

```
redoStack = []

function doCommand(cmd) {
    cmd.execute()
    undoStack.push(cmd)
    redoStack = []  // new action kills the redo branch
}

function undoLastCommand() {
    if (undoStack.length > 0) {
        cmd = undoStack.pop()
        cmd.undo()
        redoStack.push(cmd)
    }
}

function redoNextCommand() {
    if (redoStack.length > 0) {
        cmd = redoStack.pop()
        cmd.execute()
        undoStack.push(cmd)
    }
}
```

This pattern, sometimes called the **Command History** or **Memento-backed Command**, is the backbone of undo in most professional software — not just games. Text editors, Photoshop, CAD tools, and office suites all do something structurally identical.

### Command queues and deferred execution

Sometimes you do not want to execute a command immediately. You want to queue it for the next frame, or accumulate a batch to send over the network at once, or schedule it for after an animation completes.

A command queue is just a list that your game loop drains at a controlled point:

```
commandQueue = []

// Input processing (early in frame)
if (buttonPressed(Button.SPACE)) {
    commandQueue.push(new JumpCommand(player))
}

// Command execution (later in frame, after physics setup)
while (commandQueue.length > 0) {
    cmd = commandQueue.shift()
    cmd.execute()
}
```

Nystrom covers the **Event Queue** pattern as a sibling concept: a queue of events (or commands) decouples the *sender* from the *receiver* in time, not just in code. The command queue is a specialized form of that idea where each queued item knows how to execute itself.

Deferred execution also enables **animation-locked commands** in action games. When the player presses attack, you enqueue the `AttackCommand` but only execute it when the wind-up animation frame hits the active hitbox window. The command sits in the queue, waiting. This is far cleaner than scattering `if animationFrame == 12` checks through your attack logic.

### Recording commands for replays and networking

If every game action is a command, a replay file is just a log of commands with timestamps:

```
timestamp=0.0 command=MoveCommand actor=player1 dx=1 dy=0
timestamp=0.5 command=AttackCommand actor=player1 target=enemy3
timestamp=1.2 command=MoveCommand actor=player1 dx=0 dy=-1
```

To replay, you start from the same initial seed, advance time, and fire commands at their timestamps. Because commands fully describe what happened (actor, action, parameters), the replay is deterministic — assuming your game logic itself is deterministic, which is a separate concern but an important one.

Networking uses the same idea. In a deterministic lockstep multiplayer game (the approach used by many RTS games), each player sends their commands to the server each tick. The server collects all commands, broadcasts the full set, and every client applies the same commands in the same order. Because everyone runs the same simulation from the same starting state, the game states converge without streaming the entire world state — only the commands travel over the wire.

This is why Command pairs naturally with the **Game Loop** pattern from Rung 2. The loop drives time; commands are the discrete events that mutate state within that loop. The loop is the machine; commands are the fuel.

### Null commands and the Null Object pattern

When you have a button-to-command table, some buttons may have no binding. Instead of checking for null everywhere:

```
if (buttonMap[button] != null) {
    buttonMap[button].execute()
}
```

...you can put a `NullCommand` in unbound slots:

```
class NullCommand {
    execute() { /* do nothing */ }
    undo()    { /* do nothing */ }
}
```

Every slot has a valid command object. Your executor loop becomes:

```
buttonMap[button].execute()  // always safe, no null check
```

The Null Object pattern is a small but valuable companion to Command.

### When Command is overkill

Command is not free. Every action becomes a heap allocation. For very high-frequency actions — particle system updates, physics substep decisions — the overhead of allocating and garbage-collecting thousands of command objects per frame may hurt. In those cases, keep the direct call. Command earns its weight when:

- Actions need to be undoable.
- Actions need to be queued or deferred.
- Actions need to be logged, recorded, or networked.
- The invoker and receiver need to be independent (e.g., AI reusing player actions).
- Buttons need to be remappable at runtime.

If none of these apply, a simple function call is simpler and faster. The pattern is a tool, not a mandate.

---

## The Workflow (copy this)

Follow these steps to introduce Command into a game's input system.

**1. Define the Command interface.**
Create a base class or interface with `execute()`. Add `undo()` if you need history. In a statically-typed language, make it abstract or purely virtual. In a dynamic language, it is just a duck-typed contract.

**2. Identify your actions.**
List every action a player (or AI) can take: move, jump, attack, use item, open menu, etc. Each becomes its own concrete command class.

**3. Write one concrete command.**
Start with `MoveCommand`. Give it a constructor that takes the actor and the parameters (direction, distance). Implement `execute()` to call the appropriate method on the actor. If you need undo, record the old state at construction time and implement `undo()` to restore it.

**4. Build the input handler as a lookup table.**
Replace your `if/else` or `switch` input code with a map from button/key to command. Initialize the map with default bindings. On each frame, check which buttons are pressed, pull their commands, and execute.

**5. Test rebinding.**
At runtime, reassign a map entry to a different command or a different actor. Verify that the new binding works without touching any other code.

**6. Point commands at a non-player actor.**
Create a simple AI that returns a `MoveCommand` targeting an AI unit. Run it through the same executor. Verify the AI unit moves using the same code path as the player.

**7. Add the undo stack.**
Wrap command execution in a `doCommand()` helper that also pushes to a stack. Implement `undoLastCommand()`. Test by executing several commands and then unwinding them one by one, verifying the game state at each step.

**8. (Optional) Add a command queue.**
Instead of executing immediately, push to a queue at input-read time and drain the queue at a controlled point in the game loop. Verify that the game still works and that you can inspect the queue before it drains.

**9. (Optional) Log commands to a file.**
As commands execute, append a serialized description to a log. Write a simple replay loader that reads the log and re-executes commands against a fresh game state. Verify the end state matches.

---

## Produce the Artifact

Build this system and verify each capability in turn. The walkthrough below uses pseudocode close enough to real code that you can translate it to whatever language your engine uses.

### Step A: The interface and one concrete command

```
// Abstract base
class Command {
    execute() { throw "not implemented" }
    undo()    { throw "not implemented" }
}

// MoveCommand: moves an actor one tile in a direction
class MoveCommand extends Command {
    constructor(actor, dx, dy) {
        super()
        this.actor = actor
        this.dx = dx
        this.dy = dy
        // Snapshot for undo
        this.prevX = actor.x
        this.prevY = actor.y
    }

    execute() {
        this.actor.x += this.dx
        this.actor.y += this.dy
    }

    undo() {
        this.actor.x = this.prevX
        this.actor.y = this.prevY
    }
}
```

Verify: create a `MoveCommand`, call `execute()`, check the actor moved. Call `undo()`, check it returned to the original position.

### Step B: The input handler as a rebindable table

```
class InputHandler {
    constructor(actor) {
        // Default bindings
        this.bindings = {
            [Button.UP]:    new MoveCommand(actor,  0, -1),
            [Button.DOWN]:  new MoveCommand(actor,  0,  1),
            [Button.LEFT]:  new MoveCommand(actor, -1,  0),
            [Button.RIGHT]: new MoveCommand(actor,  1,  0),
        }
    }

    rebind(button, command) {
        this.bindings[button] = command
    }

    handleInput() {
        for (const button of getPressedButtons()) {
            const cmd = this.bindings[button]
            if (cmd) return cmd   // return it; caller decides when to execute
        }
        return null
    }
}
```

In your game loop:

```
const handler = new InputHandler(player)
const undoStack = []

function update() {
    const cmd = handler.handleInput()
    if (cmd) {
        cmd.execute()
        undoStack.push(cmd)
    }

    if (undoButtonPressed()) {
        if (undoStack.length > 0) {
            undoStack.pop().undo()
        }
    }
}
```

Verify: default movement works. Then call `handler.rebind(Button.UP, new MoveCommand(player, 1, 0))` (remapping UP to move right) and verify the remapped behavior.

### Step C: Pointing commands at an AI actor

```
class AIBrain {
    constructor(aiUnit, playerUnit) {
        this.aiUnit = aiUnit
        this.playerUnit = playerUnit
    }

    decideCommand() {
        // Trivial AI: always move toward player
        const dx = Math.sign(this.playerUnit.x - this.aiUnit.x)
        const dy = Math.sign(this.playerUnit.y - this.aiUnit.y)
        return new MoveCommand(this.aiUnit, dx, dy)
    }
}
```

In your game loop on the AI's turn:

```
const aiCmd = aiBrain.decideCommand()
aiCmd.execute()
// Optionally push to undo stack if you want to undo AI moves too
```

Verify: the AI unit moves toward the player each turn. Notice that `MoveCommand` required zero changes — it works on any actor.

### Step D: Full undo/redo

```
const undoStack = []
const redoStack = []

function doCommand(cmd) {
    cmd.execute()
    undoStack.push(cmd)
    redoStack.length = 0  // clear redo branch
}

function undo() {
    if (undoStack.length === 0) return
    const cmd = undoStack.pop()
    cmd.undo()
    redoStack.push(cmd)
}

function redo() {
    if (redoStack.length === 0) return
    const cmd = redoStack.pop()
    cmd.execute()
    undoStack.push(cmd)
}
```

Verify: make three moves, undo twice, verify position is two moves back. Redo once, verify position is one move back from end. Make a new move, verify redo stack is now empty (the branch was cut).

### Step E: Self-check questions

Answer these without looking back at the code:

1. Why does `MoveCommand` capture `prevX` and `prevY` in its constructor rather than at the start of `execute()`?
2. What change would you make to let the player rebind jump to the B button at runtime?
3. If the AI issues a `MoveCommand` and the player issues a `MoveCommand`, how many code paths handle the actual movement logic?
4. What happens to the redo stack when the player makes a new move after undoing?
5. How would you add an `AttackCommand` that stores both the attacker and the target, and records enough state to undo the target's health change?

If you can answer all five clearly, you have internalized the lesson.

---

## Pitfalls

**1. Capturing state for undo after you already mutated it.**
You call `execute()`, which changes `actor.x`, then you try to save the old `x` for undo. It is already gone.
*Fix:* Always capture state for undo *before* any mutation — in the constructor or at the very start of `execute()`, before any writes.

**2. Forgetting that commands hold references, not values.**
You create a `MoveCommand(actor, ...)` and store it. Then you destroy the actor. On undo, you dereference a dead object.
*Fix:* Manage actor lifetimes carefully. In garbage-collected languages, keep a reference to the actor in the command (which will prevent collection). In manual-memory languages, use handles or weak references with validity checks.

**3. Making commands too coarse-grained.**
You create a single `TakeTurnCommand` that internally moves, attacks, opens a door, and picks up an item. Now undo is all-or-nothing and the command is impossible to compose.
*Fix:* Make commands fine-grained — one discrete action each. Compose them with a `MacroCommand` (a command that holds a list of commands and executes/undoes them in order) if you need to batch.

**4. Making commands too fine-grained.**
Every pixel of movement is a command. The undo stack has 60,000 entries per second of gameplay.
*Fix:* Commands should map to *logical* actions (one tile moved, one attack landed), not to physical simulation steps. Quantize appropriately.

**5. Not clearing the redo stack on new actions.**
The player undoes three moves, then makes a new move. The old redo stack still contains the original commands. Calling redo now re-applies stale commands against a changed world state, corrupting the game.
*Fix:* Every call to `doCommand()` must clear the redo stack.

**6. Mutable state shared between commands.**
Two commands both hold a reference to the same mutable object. One command's undo changes the object; the other command's undo sees unexpected state.
*Fix:* Snapshot the values you need for undo (primitive numbers, copies of small structs), not references to shared mutable objects.

**7. Commands with side effects that cannot be cleanly undone.**
A `PurchaseItemCommand` charges a real credit card. Undo cannot refund it automatically.
*Fix:* Distinguish between **reversible** and **irreversible** actions. Do not put irreversible actions on the undo stack, or handle them specially (e.g., disable undo at that point, or treat undo as a "request to refund" that may be rejected).

**8. Allocating a new command object every frame even when no button is pressed.**
Your input handler allocates `new NullCommand()` every frame to return something safe.
*Fix:* Cache a single shared `NullCommand` singleton and return the same instance. Or return null and check at the call site. Object allocation is cheap in most runtimes, but churning allocations in the hot path accumulates GC pressure.

**9. Breaking determinism in your replay or network system.**
Commands log correctly but replays diverge. Usually caused by using `Math.random()` or a wall-clock timer inside an `execute()` method — state that is not captured by the command.
*Fix:* If you need randomness inside commands, use a seeded pseudorandom number generator (PRNG) whose seed is part of the game's initial state. Record and sync the PRNG state, not the random output.

**10. Conflating Command with Event.**
An event says "this happened." A command says "do this." Mixing them up leads to loops where executing a command emits an event that triggers another command.
*Fix:* Keep the two concepts separate. Commands are intentional actions. Events (or Observer callbacks) are notifications that something has already changed. The command fires; the event reports.

---

## Terms Used

- **Command pattern** — A behavioral design pattern that reifies an action as an object with an `execute()` method, decoupling the invoker from the receiver.
- **Invoker** — The entity that holds and triggers a command. Examples: an input handler, an AI brain, a scripting system. It does not know what the command does internally.
- **Receiver** — The object that the command acts upon. Examples: a player character, an NPC, the game world. It has no knowledge of being commanded.
- **Concrete command** — A specific class that implements the Command interface for one particular action, such as `MoveCommand` or `AttackCommand`.
- **execute()** — The method that performs the action. Called by the invoker at the appropriate time.
- **undo()** — The method that reverses the action. Requires that the command captured enough state before executing to restore the prior condition.
- **Reify** — To make something abstract into a concrete, tangible object. Reifying an action means turning a function call into a command object.
- **Undo stack** — A last-in, first-out list of executed commands. Popping and calling `undo()` reverses history one step at a time.
- **Redo stack** — A list of undone commands that can be re-applied. Cleared whenever a new command is executed.
- **Command history** — The record of commands that have been executed, used for undo/redo, replay, and auditing.
- **Null command / Null Object** — A command that does nothing, used as a safe placeholder to avoid null checks.
- **MacroCommand** — A command that contains a sequence of other commands and delegates `execute()` and `undo()` to each in order (or reverse order for undo).
- **Command queue** — A first-in, first-out list of commands waiting to be executed, allowing deferred or batched execution.
- **Rebinding** — Reassigning a button or key to a different command at runtime, enabled by the Command pattern's separation of input from action.
- **Deterministic replay** — Re-running a sequence of commands from an identical starting state to reproduce exactly the same sequence of game events.
- **Lockstep multiplayer** — A networking model where all clients execute the same sequence of commands in the same order, keeping game state synchronized without streaming world state.
- **Delta undo** — Recording the mathematical inverse of a change (e.g., move left to undo a move right), as opposed to snapshotting the full prior state.
- **Snapshot undo** — Saving a copy of the affected state before executing, then restoring the copy on undo. More robust for complex side effects.
- **Deferred execution** — Running a command at a later time than when it was created, enabled by the command being a self-contained object.
- **Seeded PRNG** — A pseudorandom number generator initialized with a known seed, producing deterministic sequences — essential for replay correctness when actions involve randomness.

---

## Going Deeper

**Practice exercises before moving on:**

1. **Add a `RotateCommand`** to your turn-based demo. Give the actor an orientation (N/E/S/W). Undo should restore the previous orientation. Verify undo works across a mix of move and rotate commands.

2. **Implement a `MacroCommand`** that bundles two moves into one atomic "jump diagonally" action. Verify that undoing it undoes both moves in one step.

3. **Write a command logger.** After each `execute()`, serialize the command to a human-readable string and append it to an array. Write a function that prints the full command history. Extend it to replay the log against a fresh actor and verify the final state matches.

4. **Limit the undo stack.** Cap it at 10 commands. When a new command would exceed the cap, drop the oldest entry. Verify that undo works correctly at the boundary.

5. **Build a simple demo AI** that operates on a second actor using only command objects. Let both the player and the AI use the undo system. Verify that undoing an AI command correctly reverts the AI actor's state.

6. **Stress-test rebinding.** At runtime, swap the left and right movement commands, play for a few moves, swap them back, then undo back to the original state. Verify undo correctly reverses the moves as they actually happened, regardless of what the keys meant when they were pressed.

**Reading:**

- *Game Programming Patterns* by Robert Nystrom, Chapter 2 (Command). Available free at gameprogrammingpatterns.com. The discussion of "configuring actors" and "undo and redo" maps directly to this lesson.
- The original Gang of Four *Design Patterns* (Gamma et al.), Command chapter — the academic root, denser but precise.
- The source code for any open-source turn-based strategy game (Wesnoth is a good one) to see how command logging and replay work in a production codebase.

**Before you move on, be honest with yourself.** Can you implement the full lesson handle from memory — input handler, rebinding, AI actor, undo/redo — without referring back to these notes? If not, spend another session building it in a real project before moving to Rung 6. The next rungs build on the assumption that you have this wiring in your fingers.

---

**Bridging to L06 — Decoupling Communication.**

You have now seen how Command decouples the *invoker* from the *receiver*. A `MoveCommand` holds a reference to its actor directly — tight enough to work, loose enough to be flexible. But what happens when many objects need to react to an action? What if a `MoveCommand` should also notify the sound system, the achievements system, the minimap, and a network peer — and none of those systems should need to know about each other? Holding explicit references to all of them inside the command would make the command a knot, not a clean object.

Rung 6 answers that question with two complementary patterns: **Observer** and **Event Queue**. Observer lets objects subscribe to changes in another object without tight coupling. Event Queue buffers those notifications so they do not cascade synchronously. Together they give you the other half of the decoupling story: Command handles *action dispatch* (who does the thing); Observer and Event Queue handle *reaction broadcasting* (who hears about it afterward). The two halves fit together into a complete, loosely-coupled game architecture — and that is exactly where L06 begins.
