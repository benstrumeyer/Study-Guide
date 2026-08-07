# Game Programming Patterns — The Canonical Toolkit: A Standalone Mini-Course

This is the full ten-level ladder of Robert Nystrom's *Game Programming Patterns* (free at gameprogrammingpatterns.com), taught in one sitting. Nystrom's canon adapts the Gang of Four's foundational *Design Patterns* (Gamma, Helm, Johnson, Vlissides, 1994) specifically for real-time interactive software. By the end of Level 10 you will be able to: run a deterministic game loop; drive a world of independent objects; compose entities from parts instead of inheritance trees; model behavior with state machines; reify actions as commands with undo/replay; decouple systems with Observer/Event Queue/Service Locator; move content out of code and into data; make proximity queries fast at scale; understand why memory layout dominates performance; and design a sandboxed bytecode VM — while knowing, for every one of these 18 patterns, when reaching for it would be overkill.

The levels build strictly on each other. Level 1's game loop is the substrate everything else runs inside. Level 2 populates that loop with many objects. Level 3 gives those objects internal structure. Level 4 gives them behavior over time. Level 5 turns behavior into first-class objects. Level 6 lets objects talk without knowing each other. Level 7 moves "kinds of things" into data. Level 8 makes queries over many things fast. Level 9 makes the machine itself fast. Level 10 makes behavior itself data, and teaches the judgment to know when *not* to use any of this.

**How to use this lesson:** Read it top to bottom once for the full arc, then use it as a voice-conversation reference — ask to go deeper on any pattern, request the pseudocode again, or be quizzed on the self-check questions embedded in each level. Everything you need is here; nothing outside this file is assumed.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Write a fixed-timestep game loop with an accumulator; explain why naive loops break across hardware |
| 2 | Beginner | Drive many independent objects via `update(dt)`; handle mid-iteration mutation and update-order hazards |
| 3 | Novice | Refactor a god-class into components (Input/Physics/Graphics); reuse components across entity types |
| 4 | Novice | Replace boolean-flag soup with clean FSMs; extend to hierarchical and pushdown state machines |
| 5 | Intermediate | Reify actions as Command objects: rebinding, AI reuse, undo/redo, replay, networking |
| 6 | Intermediate | Decouple systems with Observer, Event Queue, and Service Locator; articulate each pattern's cost |
| 7 | Advanced | Move "kinds of things" into data (Type Object), share heavy data (Flyweight), safe designer toolboxes (Subclass Sandbox) |
| 8 | Advanced | Replace O(n²) proximity checks with spatial partitions (grid, quadtree, BSP, k-d tree, BVH) |
| 9 | Expert | Understand cache-driven performance: Data Locality, Dirty Flag, Double Buffer |
| 10 | Master | Design a sandboxed bytecode VM; produce a pattern-selection decision guide for all 18 patterns |

---

## Level 1 · Beginner — Foundations and the Game Loop

**Capability:** Write a fixed-timestep game loop with an accumulator that decouples simulation rate from render rate, and explain in plain English why a naive "update as fast as you can" loop breaks on different hardware.

**Concept cluster:** what a design pattern is and is not; Nystrom's problem/mechanism/when/cost framing; the game loop; decoupling game time from processor speed; frames vs. ticks; fixed vs. variable timestep; delta time; the spiral of death; vsync and frame rate; render-update separation.

### Teaching

A design pattern is a named, reusable solution to a recurring problem in a given context — not a rule, not a framework, not something to apply reflexively. Nystrom opens the book acknowledging the Gang of Four and then arguing patterns have real costs: indirection, complexity, over-abstraction. Every pattern in this course is taught with his four-part discipline: the **problem** it solves, the **mechanism** by which it solves it, **when** to reach for it, and its **cost**. Internalizing this framing now is what keeps the rest of the ladder from becoming cargo-cult pattern-matching.

The **Game Loop** is the first pattern because every real-time game has one, consciously designed or not. A word processor waits for input and responds; a game must keep the world moving even when the player does nothing. The naive loop —
```
while (running) { processInput(); update(); render(); }
```
— runs at whatever speed the CPU allows. On fast hardware it might tick 10,000 times a second; on slow hardware, 5. If your physics moves an object a fixed distance per update, it travels wildly different real-world speeds depending on hardware — tunneling through walls at high speed, crawling at low speed.

The fix has two flavors. **Variable timestep** measures elapsed real time (`delta time`, `dt`) each frame and scales movement by it: `position += speed * dt`. This makes movement frame-rate-independent but is **non-deterministic** — the same inputs produce slightly different results at different frame rates, which is fatal for lockstep multiplayer or replay systems.

The pathological failure mode of a naive loop is the **spiral of death**: if an update takes longer than its timestep, the next frame must simulate more time, which costs more, which makes the next frame even later — an accelerating runaway slowdown that has shipped in real games.

The canonical fix — popularized by Glenn Fiedler's "Fix Your Timestep!" and taught by Nystrom — is the **fixed-timestep loop with an accumulator**. Separate simulation rate from render rate: the simulation always advances in fixed chunks (e.g. 16ms/60Hz); the renderer draws as fast as hardware allows; an **accumulator** banks leftover real time not yet simulated.

```
MS_PER_TICK = 16
MAX_DELTA   = 250        // spiral-of-death cap

accumulator = 0
while (running) {
    frameTime = measure_elapsed_time()
    if (frameTime > MAX_DELTA) frameTime = MAX_DELTA   // cap, prefer slow-motion over spiral
    accumulator += frameTime

    while (accumulator >= MS_PER_TICK) {
        processInput()
        update(MS_PER_TICK)      // always exactly one fixed tick
        accumulator -= MS_PER_TICK
    }

    alpha = accumulator / MS_PER_TICK   // fractional tick remaining, for render interpolation
    render(alpha)
}
```

Walk through the mechanism: frame time is *measured*, never assumed. It fills the accumulator. The inner loop drains the accumulator in exactly-sized chunks — at 120 FPS most frames produce zero ticks (accumulator hasn't filled); at 30 FPS each frame produces two ticks. Either way the simulation ticks at exactly 60Hz regardless of render rate. The **MAX_DELTA cap** is the spiral-of-death guard: if update time spikes catastrophically, you clamp the frame time so the game goes into slow motion rather than an accelerating death spiral — survivable versus fatal. **Alpha**, the leftover fraction after draining, lets a renderer interpolate between the previous and current simulation state for smooth visuals even when render rate isn't a multiple of tick rate.

Think of two clocks: the **tick clock** (deterministic simulation heartbeat) and the **frame clock** (variable-cost render heartbeat, capped by **vsync** if enabled — vsync locks frame presentation to the monitor's refresh rate, eliminating **screen tearing** at the cost of latency). The accumulator is the translator between them.

Why does "update as fast as you can" break across hardware? Physics integration error accumulates with large/variable timesteps (numerical integration methods assume small consistent steps); movement/timers scaled per-frame instead of per-second run at different real speeds on different hardware; AI making one decision per frame becomes superhuman at high FPS; audio sync drifts; and replay/determinism breaks entirely without a fixed tick rate.

**Prove it:** Write a fixed-timestep loop with an accumulator (with the MAX_DELTA cap) and explain, in plain English good enough for a non-programmer, why the naive loop breaks, what the accumulator does, what the spiral of death is, and what alpha represents.

---

## Level 2 · Beginner — The Update Method

**Capability:** Take a working game loop and use it to drive a whole cast of independent objects, each carrying its own `update(dt)` method; name and fix the classic update-list hazards.

**Concept cluster:** the Update Method pattern; per-entity per-frame behavior; the update list/collection; calling `update(dt)` on every active object; order-of-update hazards; mutating a collection while iterating it; adding/removing entities mid-frame; frame-rate independence; relationship to the Game Loop.

### Teaching

The Game Loop from Level 1 provides one tick; the **Update Method** pattern answers what that tick does to a world of many independent things. Nystrom's definition: "The game world maintains a collection of objects. Each object implements an update method that simulates one frame of that object's behavior. Each frame, the game updates every object in the collection." The top-level update is just:
```
function update(dt):
    for each entity in entities:
        entity.update(dt)
```
Each entity — a guard, a projectile, a particle — is responsible for its own behavior without knowing the others exist, using `dt` to scale its changes so it moves the same real distance per second regardless of frame rate (**frame-rate independence**). This is the scaffolding that makes a game world feel alive, and it is also the Open/Closed principle appearing naturally: the loop is closed for modification (four lines, forever) but open for extension (add a new entity type, write a new `update`).

Two hazards appear immediately once you have more than a handful of entities:

**Mid-iteration mutation.** If one object's `update` adds or removes objects from the very list being iterated, the iterator can skip entities, visit them twice, or crash outright. The fix is **deferred add/remove**: spawns go into a `pending_add` list, destroys go into a `pending_remove` list (or a `tombstone`/`is_dead` flag), and both are flushed only *after* the full iteration completes — meaning an entity spawned mid-frame gets its first real update on the *next* frame, not the one it was born in. A cheaper partial fix for removal-during-iteration is **snapshot iteration**: iterate over a copy of the list (`for e in list(entities):`) so live mutations don't corrupt the loop.

**Update-order hazards.** If entity A reads entity B's position during A's own update, the result differs depending on whether B has already been updated this frame or not — a bug that depends on list order and can be invisible until that order changes. The principled fix, when consistency matters (collision, combat resolution), is a **world snapshot**: capture the relevant state of every entity *before* the update loop begins, and have every entity read from that frozen snapshot while writing to itself. This makes update order irrelevant. For behavior where a one-frame lag is acceptable and even correct (a follower chasing a leader), you can accept and document the lag instead.

Other practical delta-time notes: cap `dt` to a sane maximum (e.g. one-third of a second) so a debugger pause or loading-screen stall doesn't cause an entity to teleport hundreds of pixels in one frame; pick one time unit (seconds is standard) and never silently mix it with milliseconds.

**Prove it:** Model a small world (patrolling guards) as a collection of objects each owning `update(dt)`, drive them from your Level 1 loop, and demonstrate a bug caused by update order or by mutating the entity list mid-iteration — then fix it with deferred add/remove and/or a world snapshot.

---

## Level 3 · Novice — The Component Pattern

**Capability:** Take a god-class `Player` doing input, physics, rendering, and AI and refactor it into an entity that owns separate `Input`, `Physics`, and `Graphics` components — then show trivial reuse of a component on a non-player object.

**Concept cluster:** the Component pattern; composition over inheritance; deep inheritance hierarchy / god class / blob anti-pattern; the diamond problem; splitting an entity into physics/render/AI/input domains; decoupling domains so they evolve independently; entity as container of components; component communication; Unity's GameObject/MonoBehaviour; the bridge to ECS.

### Teaching

Once entities have an `update(dt)`, the natural next move is adding more behavior — and the natural mistake is inheritance. `Character extends PhysicsObject extends RenderedThing extends GameObject` works for the first two entity types. By the sixth (a `Ghost` with no physics, a `StaticProp` with physics but no AI or rendering), you either hit the **diamond problem** (two base classes both define a method — which wins?) or collapse into a **god class / blob**: one `Player` class with thousands of tangled lines doing everything, where every feature risks breaking every other feature.

The **Component pattern** cuts this knot: an entity becomes a thin container holding a set of single-responsibility **components**, one per domain — `InputComponent` reads controller/keyboard state, `PhysicsComponent` integrates forces and resolves collisions, `GraphicsComponent` draws, `AIComponent` runs behavior. The entity's `update()` just forwards to each held component in a fixed order (input/AI produce intent → physics consumes intent and produces position → graphics consumes position and draws):
```
class Entity {
    InputComponent* input; PhysicsComponent* physics; GraphicsComponent* graphics; AIComponent* ai;
    void update(float dt) {
        if (input) input->update(*this, dt);
        if (ai) ai->update(*this, dt);
        if (physics) physics->update(*this, dt);
        if (graphics) graphics->update(*this, dt);
    }
}
```
A player is constructed with a real `KeyboardInputComponent` + `RigidbodyPhysicsComponent` + `SpriteGraphicsComponent` and no AI. A zombie swaps input for `BehaviorTreeAIComponent` but reuses the *exact same* physics and graphics components — one bug fix in `RigidbodyPhysicsComponent` fixes it for every entity that uses it, and a completely new entity type (a falling crate: physics + graphics, no input, no AI) costs almost zero new code. This is **composition over inheritance**: build behavior by assembling interchangeable parts rather than stacking base classes.

The one tricky design question is **component communication** — how do components on the same entity talk to each other? Three approaches, in order of typical adoption: (1) the entity as a **shared blackboard** — position/velocity/facing live on the entity itself, any component reads/writes them (simple, right starting point for small projects); (2) components hold direct references to each other (explicit, fast, but couples concrete component types together); (3) message/event passing between components (most decoupled, most complex — the direction full ECS goes).

**Unity's GameObject + MonoBehaviour** is the Component pattern at production scale: a GameObject is the entity-as-container, each attached MonoBehaviour is a component, and Unity calling `Update()` on every active MonoBehaviour is the Update Method pattern (Level 2) applied one level deeper, to components instead of entities. Godot's Node tree and Unreal's Actor/ActorComponent are close cousins.

The conceptual bridge forward: **Entity-Component-System (ECS)** strips this pattern to its data-oriented extreme — entities become bare integer IDs, components become pure data structs stored in dense arrays by type, and systems become functions that bulk-iterate all entities holding a given component combination. Same core insight (composition, not inheritance), but ECS reorganizes memory for cache performance and enables parallelism — the subject of Level 9.

**Prove it:** Refactor a god-class `Player` (input + physics + rendering + AI all tangled) into an entity owning separate `Input`, `Physics`, and `Graphics` components, then construct a non-player entity (e.g. a falling crate) that reuses the `Physics` component with zero changes to the component itself.

---

## Level 4 · Novice — State Machines

**Capability:** Implement a character controller (standing, jumping, ducking, diving) first as boolean-flag soup, then as a clean FSM, then extend with a pushdown automaton so the character can resume its previous state after an interruption.

**Concept cluster:** the State pattern; finite state machines (FSMs); states, transitions, guards; the boolean-flag explosion; enum-and-switch vs. state-object implementations; entry/exit actions; hierarchical state machines (HFSMs) and superstates; pushdown automata and the state stack; concurrent/orthogonal state machines; FSMs in animation and AI.

### Teaching

Start simple: `isJumping = true` on jump, false on land. Add ducking: `isDucking`. Now what happens if the player presses down *while jumping*? That should dive-bomb, not duck — so you add `isDiving`. You are now mentally tracking which flag combinations are legal (standing+jumping is impossible; jumping+diving is fine) instead of the code enforcing it. Add wall-slide, ledge-hang, swimming states and the combinatorial space of flag interactions explodes — this is **boolean soup**, and it produces bugs that only appear in specific input orderings nobody thought to test.

A **finite state machine (FSM)** replaces distributed flags with one canonical answer to "what is the character doing right now?" Four ingredients: **states** (a fixed set of situations — STANDING, JUMPING, DUCKING, DIVING), **inputs/events** that can trigger change, **transitions** (rules: state X + input Y → state Z), and **actions** that run on entry/exit/per-frame. Because the machine is always in exactly one state, illegal combinations become *structurally impossible*, not just guarded against.

The cheapest implementation is **enum-and-switch**:
```
switch currentState:
    case STANDING: if input == PRESS_JUMP: currentState = JUMPING; velocity.y = JUMP_FORCE
    case JUMPING:  if input == PRESS_DOWN: currentState = DIVING
    ...
```
Nystrom is explicit: stay here until the switch genuinely becomes unwieldy. **Entry and exit actions** (shrink hitbox on entering DUCKING, restore it on exit) should route through a single `transition(newState)` function that always calls the old state's exit action then the new state's entry action — never set the state variable directly, or entry/exit code silently stops firing.

When the switch grows too large, or states need their own data (a timer, a jump counter for double-jump), promote each state to an object — the classic GoF **State pattern**. Each state implements a shared interface (`handleInput`, `update`, `onEnter`, `onExit`); the character holds a reference to its current state object and delegates to it. Adding a new state means adding a new class, not touching existing ones (Open/Closed principle again).

A **guard** is a condition gating a transition — "press jump" only transitions to JUMPING if grounded, or if a coyote-time timer is still positive (a brief post-ledge window where jump still registers, encoding a game-feel rule that would otherwise be a mystery boolean).

**Hierarchical State Machines (HFSMs)** solve duplication: if half your states (standing, walking, running, crouching) all handle `TAKE_DAMAGE` identically, factor that into a shared **superstate** (`ON_GROUND`) that all of them nest under. An unhandled input in a substate bubbles up to its superstate. Unity's Animator and Unreal's AnimGraph are HFSMs exposed through a visual node editor.

**Pushdown automata** solve a problem flat FSMs cannot: "resume what I was doing before an interruption." A flat FSM has no memory of where it came from — every transition is one-way. A pushdown automaton replaces the single current-state variable with a **state stack**: `push` suspends the current state and activates a new one on top; `pop` exits the top state and resumes whatever is now on top (which was never re-entered, just resumed); `replace` is pop+push in one move (what a flat FSM always effectively does). This is exactly how dialogue systems, pause menus, and ledge-grab interruptions work — walking (EXPLORE) → NPC trigger pushes DIALOGUE → conversation ends, pop → resumes EXPLORE exactly where it left off.

**Concurrent (orthogonal) state machines** run multiple independent FSMs in parallel on the same entity when dimensions are genuinely independent — movement (standing/walking/running), equipment (unarmed/gun/sword), status (normal/poisoned/on-fire). Modeling this as one giant FSM with every combination explodes; running three small FSMs side by side does not. FSMs appear pervasively: animation controllers, enemy AI (PATROL→ALERT→CHASE→ATTACK→SEARCH), game-level flow (menu/loading/gameplay/pause), network handshaking, and quest-phase tracking.

**Prove it:** Implement standing/jumping/ducking/diving first with booleans (feel the pain), then as a clean state machine with entry/exit actions, then extend with a pushdown automaton so an INTERRUPTED state can push and later pop back to resume JUMPING correctly.

---

## Level 5 · Intermediate — The Command Pattern

**Capability:** Build an input handler that turns raw button presses into Command objects, make bindings fully rebindable at runtime, point the same commands at an AI actor, and add execute/undo for stepping a turn-based move backward.

**Concept cluster:** the Command pattern; reifying an action as an object; decoupling invoker from receiver; configurable input handling and key rebinding; issuing commands to any actor; undo/redo via execute/undo pairs; command queues and deferred execution; recording commands for replay/networking; Command's relationship to the game loop's input stage.

### Teaching

Without Command, pressing spacebar directly calls `player.jump()` — the keypress and the jump are fused. You cannot rebind (the code literally says "spacebar → jump"), cannot let AI jump the player (no keyboard), cannot undo (the jump happened and is gone), cannot replay (no record exists). The **Command pattern** reifies the action into a first-class object: instead of calling `jump()` directly, the input handler constructs a `JumpCommand` and hands it to an executor. Nystrom calls this "one of my favorite patterns" because every downstream feature — rebinding, AI reuse, undo, replay, networking — flows from the same structural move almost for free.

The structure has four parts: a **Command interface** (`execute()`, optionally `undo()`); **concrete commands** (`MoveCommand`, `AttackCommand`) that store their parameters at *creation* time, not execution time, so they're complete, serializable descriptions of an action; the **invoker** (input handler, AI brain, replay system) that holds and fires commands without knowing what they do; and the **receiver** (the actor actually affected) that has no idea it's being commanded.

**Decoupling invoker from receiver**: without Command, `InputSystem → directly calls → PlayerCharacter.jump()`. With Command, `InputSystem → creates JumpCommand(actor) → executor calls execute() → JumpCommand calls actor.jump()`. The input system only knows it makes `Command` objects; `actor` could be a player, an NPC, or a strategy-game unit — the input system does not care.

**Runtime rebinding** becomes a table swap: `buttonMap[Button.SPACE] = new JumpCommand(player)` today, `buttonMap[Button.B] = new JumpCommand(player)` after the player remaps — no recompilation, no edited `if` chains.

**Commanding any actor** is the architectural payoff: in a turn-based game, the player's turn builds a command from input; the AI's turn builds the *same class* of command from its own decision logic. Both flow through the identical executor, undo system, and replay log. The AI is not a special case — it's just another invoker. This also enables scripted tests: feed a sequence of commands to the executor with no live input device at all.

**Undo** requires a command to know how to reverse itself, which means capturing state *before* mutation — either the **delta approach** (store the inverse operation: moved right, undo moves left) or the **snapshot approach** (save affected state before executing, restore it on undo — more robust for cascading side effects). The critical rule: capture undo state in the constructor or the very start of `execute()`, never after you've already mutated the world. Building on this, an **undo stack** (push each executed command, pop and call `undo()` to reverse) and a parallel **redo stack** (cleared whenever a genuinely new command executes, since the "future" it represented is now invalid) give you complete multi-level undo/redo — the same mechanism behind undo in text editors, Photoshop, and CAD tools, not just games.

**Command queues** decouple *when* a command is created from *when* it executes: push to a queue at input time, drain it at a controlled point in the frame — enabling animation-locked attacks (queue the command, execute only when the windup animation reaches its active frame) instead of scattering `if animationFrame == 12` checks everywhere.

**Recording commands** turns a replay into a simple timestamped log — `timestamp=0.5 command=AttackCommand actor=p1 target=e3` — replayed deterministically from the same starting seed. **Lockstep multiplayer** uses the identical idea: each client sends its command stream, not world state, and every client applies the same commands in the same order so simulations converge without streaming the whole world over the wire.

The **Null Object pattern** pairs naturally here: an unbound input slot holds a `NullCommand` (execute/undo do nothing) rather than requiring null-checks everywhere.

Command is not free — every action becomes a heap allocation, which matters for extremely high-frequency actions. Reach for it when actions need undo, queuing, logging/networking, or invoker/receiver independence (AI reusing player actions); skip it for one-shot, fire-and-forget calls.

**Prove it:** Build an input handler as a lookup table from button → Command, make it rebindable at runtime, point the same commands at an AI-controlled actor, and add execute/undo so a turn-based move can be stepped backward — verify undo/redo across a mixed sequence.

---

## Level 6 · Intermediate — Decoupling Communication

**Capability:** Implement an achievement system reacting to gameplay purely through Observer, convert the hot path to an Event Queue for controlled-time processing, and expose an audio system through a Service Locator instead of a Singleton — while naming the risk taken on.

**Concept cluster:** the Observer pattern; subjects and observers/pub-sub; decoupling in space vs. time; the lapsed-listener and observer-lifetime problems; synchronous-notification ordering and re-entrancy hazards; the Event Queue pattern; the Service Locator pattern; global access without hardcoded singletons; the Singleton trap.

### Teaching

As a game grows, independent systems (UI, audio, achievements, analytics) need to react to gameplay events without gameplay code knowing they exist. The **Observer pattern** is the canonical answer: a **subject** maintains a list of registered **observers** and calls `notify()` on all of them when something happens — like a radio DJ broadcasting without knowing who's listening. The achievement system observes "monster killed" without combat code holding any reference to achievements:
```
class Subject:
    def notify(event): for o in observers: o.on_notify(event)
```
This achieves **decoupling in space** — the subject never imports or references the observer's type. But notification is synchronous and in-order, which creates two real hazards. **Ordering**: if observer behavior depends on registration order, that's fragile and undocumented. **Re-entrancy**: if an observer's callback itself triggers another `notify()` on the same subject, you can get infinite recursion or corrupted iteration before you even see a bug — the fix is either an iterate-over-a-snapshot-copy guard or a "currently notifying, defer this" flag.

The most common Observer bug in games is the **lapsed listener problem**: an observer registers, is later destroyed (level unload, enemy death) without unregistering, and the subject later calls into dead memory. The fix is a disciplined contract — every observer removes itself in its destructor / `OnDestroy` / `_exit_tree`, non-negotiably.

The **Event Queue** pattern is Observer's calmer sibling, adding **decoupling in time**: instead of notifying synchronously the instant something happens, the sender **enqueues** the event into a buffer, and a controlled point in the game loop (start/end of frame) drains it and dispatches. This eliminates re-entrancy risk, enables **event coalescing** (fifty monster deaths in one explosion become one batched notification instead of fifty stacked sound effects), and makes thread-safety tractable (a lock-free ring buffer lets one thread enqueue while another dequeues). The cost is latency — usually imperceptible (a 16ms delay before an achievement popup) but wrong for anything needing same-frame response (collision resolution, damage calculation should stay synchronous Observer).

The **Service Locator** solves a third, different problem: how does code needing audio, logging, or rendering get access to it without hardcoding a global? A raw global variable (`AudioSystem* gAudio`) can't be swapped for a null/mock implementation during tests. A **Singleton** (one instance, globally accessible) fixes the multiple-instances problem but *worsens* the hidden-coupling problem by baking the concrete type into the access mechanism — Nystrom is explicit that Singleton is mostly a cautionary anti-pattern. Service Locator separates the interface from the implementation's location:
```
class Locator:
    _audio: AudioService = NullAudio()   # safe default — Null Object pattern
    @staticmethod
    def get_audio(): return Locator._audio
    @staticmethod
    def provide(service): Locator._audio = service or NullAudio()
```
Code calls `Locator.get_audio().play(...)` never knowing whether the implementation is real, mocked, or null. **What you take on**: this is global state with a polite mask. The dependency is invisible in any constructor signature — a system's needs can no longer be read off its interface. This makes testing harder (forget to register the service, silently get NullAudio), introduces order-of-initialization bugs, and hides the dependency graph from tooling. Prefer explicit **dependency injection** (pass services as constructor parameters) for systems you control with few callers; reserve Service Locator for genuinely cross-cutting global services where threading DI through every call-stack layer costs more than it saves — and always default to a Null Object so callers never null-check.

These three patterns answer three different questions: Observer — "does the sender know its receivers?" (no); Event Queue — "does the sender know *when* it's processed?" (no, adds latency); Service Locator — "does the caller know the concrete implementation?" (no, at the cost of hidden dependencies). Real games use all three together: combat fires into an Event Queue; achievement and audio systems subscribe via Observer; audio itself is retrieved through a Service Locator so tests can swap it for a mock.

**Prove it:** Build an achievement system reacting to "monster killed" purely through Observer, convert the hot path to an Event Queue so notifications process at a controlled frame point, expose audio through a Service Locator instead of a Singleton, and write down explicitly what hidden dependency and init-order risk you just accepted.

---

## Level 7 · Advanced — Data-Driven Content

**Capability:** Design a monster system where new breeds are added by editing a data table (Type Object), back shared sprite/mesh data with a Flyweight so ten thousand instances share one copy, and sketch a Subclass Sandbox base class exposing a curated toolbox to designers.

**Concept cluster:** the Type Object pattern; "kinds" as data rather than subclasses; type vs. instance state; the Flyweight pattern; intrinsic vs. extrinsic state; the Prototype pattern and cloning; data-driven spawners; the Subclass Sandbox pattern; moving content authoring from code into data.

### Teaching

A game needs hundreds of monster types, weapon variants, spell effects. The naive approach subclasses each: `Goblin extends Monster`, `FireGoblin extends Goblin` — a combinatorial explosion once you want to mix traits (fast + poisonous + fire goblin), and every new breed requires a programmer and a rebuild.

**Type Object** separates **type-level state** (same for every individual of a kind: max HP, sprite path, base attack — lives once in a `MonsterType` object) from **instance-level state** (varies per individual: current HP, position — lives on the live `Monster`, which just holds a pointer to its type):
```
struct MonsterType { name; maxHp; attackDamage; spritePath; moveSpeed; };
class Monster {
    Monster(const MonsterType* type) : type_(type), currentHp_(type->maxHp) {}
    int maxHp() const { return type_->maxHp; }   // delegates to type
};
```
New breeds become rows in a JSON/CSV data table the loader deserializes at startup — a designer edits a row, no code touches, no rebuild happens. A powerful bonus feature: types can form their own light hierarchy via **parent delegation** (a `fire_goblin` type inherits `maxHp` from `goblin` but overrides `attackDamage`), giving designers a lightweight composition model that mirrors JavaScript's prototype chain — without a programmer writing a new class.

**Flyweight** solves the adjacent memory problem: when thousands of instances share the same heavy data (a mesh, a texture, a tile's terrain rules), store it once and reference it everywhere. Flyweight splits state into **intrinsic** (shared, immutable-after-construction — the sprite texture) and **extrinsic** (per-instance — position, current HP). If your `MonsterType` already stores the loaded `Texture*` rather than just its path, the type object *is* already acting as a flyweight — every monster of that type shares the GPU-resident texture through one pointer. The canonical example is tile terrain: a 512×512 map has 262,144 tiles but only a handful of distinct terrain types; storing one `uint8_t` index per tile into a tiny terrain-type table (256KB) beats storing a full struct with a texture pointer per tile (4-8MB) by a wide margin. The discipline Flyweight demands: intrinsic data must never be mutated after construction, or you silently corrupt every instance sharing it.

**Prototype** addresses spawning: rather than constructing objects from scratch, clone a pre-configured template. In game contexts this usually shows up as a data-driven spawner (a "template instance" described in data, cloned to produce a live instance) rather than the classic GoF `clone()` virtual method — Unity prefabs are the mainstream realization: a prefab is a serialized template; instantiating it is a clone operation. Prototype layers on top of Type Object when instances need default per-instance starting state that varies by spawn point (a specific chest template always starts with 3 potions) — the template supplies the instance defaults while the instance still points at its type for shared heavy data.

**Subclass Sandbox** handles behavioral variation that can't be flattened into data columns. A rich abstract base class exposes a curated set of **protected operations** — play sound, spawn particle, deal damage, apply status effect — and subclasses (designer-authored) compose behavior purely from these safe primitives, never touching the audio engine, physics world, or renderer directly:
```
class Skill {
    virtual void activate(Monster* caster) = 0;
protected:
    void dealDamage(Monster* target, int amount);
    void playSound(SoundId id);
    void spawnParticles(ParticleEffect effect, Vec2 position);
};
class FireBreathSkill : public Skill {
    void activate(Monster* caster) override {
        playSound(FIRE_BREATH); spawnParticles(FIRE_CONE, caster->position());
        for (auto* e : caster->nearbyEnemies(5.0f)) { dealDamage(e, 40); applyStatusEffect(e, BURNING, 3.0f); }
    }
};
```
The base class ensures sounds route through the proper mixer channel, damage gets logged for kill-credit, particle spawns stay budgeted — protecting both the engine (bounded surface area) and the designer (they can't accidentally corrupt systems they don't understand). This pairs naturally with scripting/Bytecode (Level 10): the same "curated bounded toolbox" idea applies whether the caller is a C++ subclass or a Lua script.

These four patterns stack: Type Object defines breeds as data; Flyweight shares the heavy data those breeds reference; Prototype clones per-instance starting defaults; Subclass Sandbox handles the behavior that data alone cannot express. Together they move nearly all content authoring out of programmer code.

**Prove it:** Design a monster system where new breeds (HP, sprite, attack) are added by editing a data table rather than writing classes, back the shared sprite/mesh with a Flyweight so ten thousand instances share one copy, and sketch a Subclass Sandbox base class exposing a curated set of safe operations to designer-authored subclasses.

---

## Level 8 · Advanced — Spatial Partition

**Capability:** Take a scene of thousands of moving units doing all-pairs proximity checks, measure why it crawls, implement a uniform grid, and reason about when a quadtree would beat it.

**Concept cluster:** the Spatial Partition pattern; the O(n²) pairwise problem; broad-phase vs. narrow-phase; the uniform grid; quadtrees/octrees; BSP trees and k-d trees; bounding-volume hierarchies (BVH); static vs. dynamic partitions; the cost of keeping the structure updated; memory-vs-speed tradeoffs.

### Teaching

Once a world has thousands of objects, any system checking every object against every other scales as **O(n²)** — 1,000 units means 1,000,000 comparisons per frame; 5,000 units means 25 million, sixty times a second. Collision detection, nearest-enemy targeting, area-of-effect damage, and line-of-sight all collapse to this pairwise problem if implemented naively:
```
for each unit A: for each unit B: if distance(A,B) < threshold: handle(A,B)
```
The insight that kills O(n²) is spatial locality: objects far apart in the world can be ruled out by their coordinates alone, without computing an exact distance. Professional physics engines exploit this via **broad-phase / narrow-phase** splitting: the broad phase (where spatial partitions live) rapidly discards impossible pairs, producing a small **candidate pair** list; the narrow phase runs exact, expensive overlap tests only on those survivors. The broad phase is allowed false positives (extra candidates later rejected) but must never produce false negatives (missing a true collision).

The simplest partition is the **uniform grid**: lay a fixed-size grid over the world; bucket each object into the cell(s) its position falls in; a neighbor query touches only the object's cell and its immediate surroundings (typically a 3×3 block):
```
function queryNeighbors(unit, radius):
    minCell = cellIndex(unit.position - radius); maxCell = cellIndex(unit.position + radius)
    for row, col in that range: candidates.addAll(grid[row][col])
```
**Cell size is the critical tuning parameter**: too large and each cell holds too many objects (queries stay expensive); too small and a query must touch too many cells (per-cell overhead dominates). The sweet spot is roughly the size of your dominant interaction radius. Keeping a moving-object grid updated costs O(1) per object per move: check whether it crossed a cell boundary; if so, remove from old cell, insert into new — cheap, proportional to how often objects cross boundaries relative to cell size.

A **quadtree** (octree in 3D) is a recursive grid: start with one cell covering the whole world; split into four quadrants once a cell holds more than a threshold count of objects; recurse. This adapts to non-uniform distributions — a dense city gets fine cells, empty wilderness stays one big cell — where a uniform grid would waste memory on empty cells or overload dense ones. The cost: more expensive to update as objects move (rebalancing, possible node merging) and pointer-chasing overhead a flat grid array avoids. Quadtree queries run O(log n + k) on a balanced tree but degrade toward O(n) if everything clusters in one spot; uniform grids don't have that failure mode.

**BSP trees** split space with arbitrary (not axis-aligned) planes recursively — the backbone of Doom/Quake-era rendering and static-geometry collision, where a wall can literally *be* the splitting plane. Expensive to build (O(n log²n) or worse), essentially always used for **static** geometry only. **k-d trees** are BSPs constrained to axis-aligned, round-robin-cycling splits — simpler, and excellent for nearest-neighbor queries over static or slow-changing point sets (navmesh waypoints, spline closest-point). **Bounding-Volume Hierarchies (BVH)** wrap geometry in nested bounding boxes/spheres; traversal prunes whole subtrees on a bounding-volume miss. BVHs dominate ray tracing (RTX hardware implements BVH traversal in silicon) and handle **heterogeneous object sizes** gracefully (a tiny bullet and a huge terrain chunk in the same scene) in a way a single-cell-size grid cannot.

The most important design axis is **static vs. dynamic**: static partitions (BSP, k-d tree, precomputed BVH) pay build cost once for level geometry that never moves and get very fast queries; dynamic partitions (uniform grid, dynamic BVH) pay continuous maintenance cost for moving units and players. Most real games layer both: a static structure for the level, a dynamic grid for entities, merging results when a query needs both. Memory-wise, a dense uniform grid over a large sparse world wastes memory on empty cells (mitigated with a **sparse grid** / hash map from cell coords to contents); quadtrees and BVHs scale memory with object count instead, better for sparse worlds. There's also a cache dimension previewed here and fully explored in Level 9: a flat array grid is cache-friendly to iterate; a pointer-linked tree forces pointer chasing, and at scale this can be the difference between a 2× and 10× speedup — often enough reason to prefer the simpler flat structure when either would give adequate algorithmic complexity.

**Prove it:** Take a scene of thousands of moving units doing all-pairs checks, measure why it crawls (profile first — don't guess), implement a uniform grid that turns each neighbor query into a check of nearby cells, and reason through concrete scenarios about when a quadtree would beat the grid (highly clustered distribution) and when it would not (uniform distribution, fixed radius, fast-moving objects where update cost dominates).

---

## Level 9 · Expert — Performance and the Machine

**Capability:** Reorganize an entity update from pointers-to-objects into contiguous component arrays and explain why cache behavior improves; add a Dirty Flag so a transform recomputes only when its parent actually moves; use a Double Buffer to fix a tearing bug.

**Concept cluster:** the Data Locality pattern; the CPU memory hierarchy and cache lines; cache misses as a dominant modern cost; array-of-structs vs. struct-of-arrays; hot/cold data splitting; contiguous arrays over pointer-chasing; the link to ECS; the Dirty Flag pattern; deferring/caching expensive recomputation; the Double Buffer pattern; avoiding read-while-write tearing.

### Teaching

Modern CPUs execute arithmetic far faster than they can fetch data from RAM — a **cache miss** stalls the pipeline for roughly 100–300+ cycles, versus ~4 cycles for an L1 hit. The CPU never fetches a single byte; it fetches an entire **cache line** (typically 64 bytes) around the address you touched. If your next access sits nearby in memory, it's already in cache and nearly free; if it's elsewhere on the heap (because you followed a pointer), you pay full RAM latency again. The core rule: **spatial locality wins** — data accessed together should live together in memory.

This produces the classic **Array-of-Structs (AoS) vs. Struct-of-Arrays (SoA)** tension. The natural OOP layout gives every entity one big struct with all its fields (position, velocity, rotation, health, mesh pointer, AI pointer...) stored in an array. A physics loop that only needs position and velocity still pulls the entire struct's cache line into cache — most of it (rotation, mesh pointer, AI pointer) is dead weight evicting genuinely useful data. **SoA** flips this: each field gets its own contiguous array (`positions[10000]`, `velocities[10000]`, ...). The physics loop now iterates two dense arrays where every fetched byte is useful, and the CPU's **hardware prefetcher** (which detects sequential access and speculatively loads ahead) kicks in fully. The tradeoff: per-entity data is now scattered across arrays, making some code less readable and random single-entity access more awkward — you trade convenience for throughput. A lighter middle ground is **hot/cold splitting**: keep frequently-touched ("hot") fields packed together and rarely-touched ("cold") fields (name strings, debug info) elsewhere, so hot loops never pay for cold data.

The subtler cache killer is **pointer-chasing**: an `Entity*` is 8 bytes, but dereferencing it jumps to an arbitrary heap address the CPU cannot predict. An `array<Entity*>` has contiguous pointers but the objects they reference are scattered wherever `new` happened to place them — the loop makes as many random jumps as objects. This is exactly why linked lists are often slower in practice than arrays despite better big-O insertion cost. Data Locality's prescription: prefer contiguous arrays of values over arrays of pointers to scattered heap objects, especially on hot per-frame paths.

This is the direct architectural motivation for **ECS**: entities become IDs, components become plain data structs packed into per-type contiguous arrays, and systems become tight loops over exactly the arrays they need. Iterating all Position components is a sequential scan with maximal cache coherence — this is not incidental, it's the whole point of the architecture (Unity DOTS, Unreal Mass, Bevy, Flecs).

The **Dirty Flag** pattern defers/skips expensive recomputation. In a scene graph, a child's world transform is derived from its parent's — recomputing it every frame when the parent hasn't moved is wasted work. A boolean `dirty` bit stored alongside the cached result flips this to lazy evaluation:
```
void markDirty(node) { if (node.dirty) return; node.dirty = true; for c in node.children: markDirty(c); }  // early-exit
Transform getWorld(node) {
    if (node.dirty) { node.world = node.parent ? combine(getWorld(node.parent), node.local) : node.local; node.dirty = false; }
    return node.world;
}
```
The early-return in `markDirty` matters: if a node is already dirty its children must already be dirty too, so there's no need to recurse further, keeping writes cheap. The lazy check in `getWorld` means even marking a hundred nodes dirty costs nothing extra if only ten are ever read this frame. Use Dirty Flag when the source changes more often than the derived value is read, or the derived computation is expensive relative to checking a flag — and only when you control every write path to the source data (a public field bypassing your setter will silently desync the flag). Unity's transform system uses exactly this mechanism.

**Double Buffer** fixes a correctness bug, not just a performance one: **read-while-write tearing**. If a simulation step updates entities in place — reading neighbors' positions while writing its own — entities updated early in the loop are read as "new" by later entities but as "old" by earlier ones (or vice versa), making the result depend on iteration order. The fix: maintain two buffers, a read-only **current buffer** for this step's reads and a write-only **next buffer** for this step's writes; swap them atomically at the end of the step.
```
for i in entities: write.positions[i] = read.positions[i] + computeForce(i, read) * dt
swap(read, write)
```
Now every entity reads a consistent snapshot regardless of processing order. The identical technique underlies GPU framebuffer swap chains (the GPU displays one buffer while rendering into the other — the basis of vsync and every real-time renderer), audio engines (one thread reads a complete block while another fills the next), and classic cellular-automata/Game-of-Life simulations where next-state depends on current-neighbor-state, not partially-updated neighbor state. The cost is doubled memory for the buffered data — pay it only where reads and writes are genuinely unordered and concurrent (rendering, mutual-neighbor simulations), not for controlled sequential pipelines that don't need it.

**Prove it:** Reorganize an entity update from an array of pointers-to-objects into contiguous component arrays and explain qualitatively why cache behavior improves; add a Dirty Flag so a scene-graph transform recomputes only when its parent actually moves (verify via a recompute counter that it fires once, not every frame); use a Double Buffer to fix a tearing bug where two mutually-referencing entities produce different results depending on update order — verify both orderings now converge.

---

## Level 10 · Master — Bytecode and the Whole Toolkit

**Capability:** Design a tiny stack-based bytecode VM for an in-game spell/behavior system — instruction set, interpreter loop, and sandboxing rationale — then produce a one-page decision guide placing all 18 canonical patterns.

**Concept cluster:** the Bytecode pattern; behavior as data interpreted by a VM; instruction sets and a stack-based VM; why sandboxed bytecode is safer/more moddable than native code; Interpreter vs. Bytecode tradeoffs; the spectrum from data tables to scripting to bytecode; composing patterns together; the cost of every pattern; choosing the minimum pattern that solves the problem; attributing the canon to Nystrom and the Gang of Four.

### Teaching

Every level below has pushed behavior closer to data: Type Object made kinds data, Command made actions data, Event Queue made notifications data. **Bytecode** completes the arc by making arbitrary *behavior* data. Before designing a VM, place it on the spectrum: **data tables** (a spell as a spreadsheet row — safe, fast, fully sandboxed, but cannot express conditional logic: "if target is already on fire, double damage" exceeds what a table can say); **scripting languages** (Lua, Python, GDScript — Turing-complete and expressive, but a heavy dependency you didn't write, with its own GC and potentially more exposed surface than intended); and **bytecode** in the middle — a minimal, closed instruction set you fully own, executed by a tiny interpreter you wrote, where a spell script literally cannot call `delete_save_file()` because that instruction does not exist.

The pattern has four parts: an **instruction set** (a flat enumeration of every operation the VM understands — `PUSH_LITERAL`, `GET_HEALTH`, `MULTIPLY`, `APPLY_DAMAGE`, `JUMP_IF_ZERO`, `HALT`); the **bytecode** itself (a byte array encoding a sequence of instructions — serializable, network-sendable, generatable from a designer's node graph); the **virtual machine (VM)** — an interpreter loop maintaining a **program counter** and (usually) an operand **stack**, reading the opcode at PC, advancing, executing its stack effect, repeating until HALT; and optionally a **compiler** translating a human-readable or visual spell definition into the byte array.

Most small game VMs are **stack-based** rather than register-based — simpler to implement correctly, since every instruction just pops its inputs off the top of the stack and pushes its output back, with no register allocation to manage. A spell "deal damage equal to half the caster's health" compiles to:
```
PUSH_CASTER; GET_HEALTH; PUSH_LITERAL 0.5; MULTIPLY; PUSH_TARGET; SWAP; APPLY_DAMAGE; HALT
```
and the interpreter loop is just a `switch` on the opcode at each step:
```
while (pc < length) {
    switch (code[pc++]) {
        case OP_GET_HEALTH: { Entity* e = stack.pop().as_entity(); stack.push(e->health); break; }
        case OP_MULTIPLY:   { float b=stack.pop().as_float(), a=stack.pop().as_float(); stack.push(a*b); break; }
        case OP_APPLY_DAMAGE: { float amt=stack.pop().as_float(); Entity* t=stack.pop().as_entity(); t->take_damage(amt); break; }
        case OP_HALT: return;
    }
}
```
A real implementation adds bounds checking on the stack and a **step budget** — a hard cap on instructions executed before aborting, which is what prevents a malformed or malicious script from freezing a frame in an infinite loop.

**Why sandboxing matters**: native code (a `Spell::cast()` virtual override) runs with the full privileges of the process — a bug can corrupt arbitrary memory, and a malicious modder's code can do anything the process can do. The bytecode VM inverts this: the VM controls every read and write. `APPLY_DAMAGE` exists as an opcode only because you wrote it, calling only the exact path you chose — it cannot be redirected. The stack is bounded and checked before every push; the step budget bounds runtime. This is why modding ecosystems accepting user-submitted content (Roblox's Luau, custom ARPG spell systems) almost universally run untrusted logic inside a restricted VM: the publisher controls the entire opcode surface, and users can compose powerful behavior from *allowed* operations only — they cannot reach outside the fence, e.g. by enumerating arbitrary entities if you never exposed a "get entity by ID" opcode.

**Interpreter (GoF) vs. Bytecode**: the classic Interpreter pattern represents behavior as a tree of expression objects, walked recursively — elegant and easy to extend (new expression class = new capability) but costly at scale: pointer chasing, cache misses, recursive call overhead per evaluation. Bytecode is the compiled, flattened form of the same idea — a sequential array walked by a tight loop, trivially serializable, but requiring a compiler step and harder to debug than an inspectable tree. Use Interpreter for small, rarely-executed, easily-extended behavior languages; use Bytecode when performance matters, footprint must be minimal, or security requires a fixed instruction surface.

Real systems compose the whole canon around a bytecode core: each decoded instruction is effectively a **Command**; the spell fires **Observer** events (damage dealt) without the VM knowing who listens; VM instances come from an **Object Pool**; the bytecode array itself is shared **Flyweight** data across instances of the same spell; running many VMs per frame benefits from **Data Locality**-aware batching; and the spell's metadata (name, icon, the bytecode array) lives in a **Type Object** record. This composition is normal — patterns are vocabulary for recurring structural decisions, not competing frameworks, and a mature system layers several without it feeling forced because each solves a genuinely different problem at a different layer.

**The master move**, underlined throughout the canon, is knowing when *not* to reach for a pattern. Every pattern here costs something real — indirection, extra code, harder debugging, a whole toolchain to maintain. A senior engineer chooses the minimum mechanism that solves the actual problem and can defend that choice, in one sentence naming the specific force (coupling, performance, safety, rigidity) that justifies it. If you can't name the force in one sentence, you're over-engineering.

**Prove it:** Design a stack-based bytecode VM for a spell system — a documented instruction-set table (opcode, stack effect, inline operands), the interpreter loop, and a three-paragraph sandboxing argument (fixed opcode surface / bounded execution via step budget / sealed entity references) — then produce a one-page "which pattern, when, at what cost" guide covering all 18 canonical patterns (see Glossary index below for the full list), naming for each the situations where reaching for it would be over-engineering.

---

## Glossary

**Accumulator** — Holds un-simulated real time; filled by elapsed frame time, drained in fixed-size ticks. Core mechanism of the fixed-timestep loop.

**AABB (Axis-Aligned Bounding Box)** — A box aligned to world axes, cheap to intersect-test; building block of BVHs.

**Array-of-Structs (AoS) / Struct-of-Arrays (SoA)** — AoS: each element is a full struct in a contiguous array (cache-wasteful if a loop touches only one field). SoA: each field gets its own contiguous array (maximally cache-friendly for field-specific loops).

**Boolean soup** — The anti-pattern of tracking behavioral state via a growing set of flags, producing an exponential space of mostly-illegal combinations. Cured by FSMs.

**Broad-phase / narrow-phase** — Broad: cheap pass eliminating impossible pairs, producing candidates. Narrow: exact, expensive test on candidates only.

**Bytecode** — A compact instruction stream interpreted by a small VM; the pattern of encoding behavior as data.

**Cache line / cache miss** — A cache line (~64 bytes) is the unit fetched from RAM; a miss (data not in cache) stalls the CPU for ~100-300+ cycles.

**Command pattern** — Reifies an action as an object with `execute()`/`undo()`, decoupling invoker from receiver.

**Component pattern** — An entity is a thin container of single-responsibility component objects (physics, graphics, input, AI), replacing deep inheritance.

**Composition over inheritance** — Assemble behavior from interchangeable parts rather than class hierarchies.

**Data Locality** — Organizing data (contiguous arrays, SoA, hot/cold splitting) to maximize cache hits on hot loops.

**Delta time (dt)** — Elapsed real time since the last frame/tick, used to scale movement so it's frame-rate independent.

**Diamond problem** — Multiple-inheritance ambiguity when two base classes define the same member and a child inherits both.

**Dirty Flag** — A boolean marking cached derived data stale; enables lazy recomputation only when actually needed.

**Double Buffer** — Two buffers (read-only current, write-only next) swapped atomically per step, preventing read-while-write tearing.

**ECS (Entity-Component-System)** — Entities as IDs, components as packed data arrays by type, systems as bulk-iterating functions; the data-oriented evolution of Component + Data Locality.

**Entity** — A discrete game-world thing (player, enemy, prop); in Component pattern terms, a container of components.

**Event Queue** — Buffers events for processing at a controlled later point, decoupling sender from receiver in time.

**Finite State Machine (FSM)** — An object in exactly one of a fixed set of states at a time, with defined transitions between them.

**Flyweight** — Shares one copy of heavy immutable (intrinsic) data across many instances; each instance holds only its unique (extrinsic) state.

**Game Loop** — The central loop processing input, advancing simulation, and rendering; decouples game time from processor speed.

**God class / blob** — A class that has accumulated too many unrelated responsibilities; cured by the Component pattern.

**Hierarchical State Machine (HFSM)** — States nested inside superstates that provide shared default behavior for unhandled inputs.

**Lapsed listener problem** — An Observer bug: a destroyed observer was never unregistered, so the subject calls into dead memory.

**Null Object pattern** — A do-nothing implementation of an interface used as a safe default, avoiding null-checks.

**Observer pattern** — A subject notifies registered observers of changes without knowing their concrete types (decoupling in space).

**Pointer-chasing** — Following pointers to scattered heap addresses; each dereference risks a cache miss.

**Prototype pattern** — Cloning a pre-configured template to produce new instances, rather than constructing from scratch.

**Pushdown automaton** — An FSM extended with a stack of states; push suspends and starts a new state, pop resumes the suspended one.

**Service Locator** — A registry providing global access to a service by interface, swappable at runtime, without hardcoding the concrete type.

**Singleton** — Guarantees one instance with global access; Nystrom treats it as an anti-pattern due to hidden coupling — prefer Service Locator.

**Spatial Partition** — Organizes objects by position (grid, quadtree, BSP, k-d tree, BVH) so proximity queries examine only nearby objects, not all objects.

**Spiral of death** — A runaway game-loop failure where a slow frame causes a larger simulated delta, which costs more, causing the next frame to be even slower.

**State pattern** — Each state is an object with `enter()`/`update()`/`exit()`; the host delegates to whichever state object is current.

**Subclass Sandbox** — A base class exposes a curated set of protected operations so subclasses can compose behavior without touching engine internals.

**Type Object** — Represents "kinds"/"breeds" as data objects rather than subclasses; instances hold a reference to their shared type.

**Uniform grid** — The simplest spatial partition: fixed-size cells, O(1) insert/query, ideal for roughly evenly-distributed objects.

**Update Method** — Each active entity owns an `update(dt)` called once per frame by the game loop, simulating many independent objects.

**Virtual Machine (VM)** — A software interpreter executing a custom bytecode instruction set, maintaining a program counter and operand stack.

**All 18 canonical patterns (for the Level 10 decision guide):** Game Loop, Update Method, Double Buffer, Component, Event Queue, Observer, State (FSM/HFSM/Pushdown), Flyweight, Object Pool, Spatial Partition, Dirty Flag, Service Locator, Command, Bytecode, Subclass Sandbox, Type Object, Data Locality, Prototype.
