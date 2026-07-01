# L03 — Composition Over Inheritance: Building Entities From Parts

> **The Swiss Army knife problem**: When one class tries to do everything, it ends up doing nothing well — split your entities into focused, swappable components instead.

**Tier:** Novice  ·  **Lesson handle:** Take a god-class 'Player' that does input, physics, rendering, and AI, and refactor it into an entity that owns separate Input, Physics, and Graphics components — then show how reusing the Physics component on a non-player object becomes trivial.

---

## Intuition

Imagine you are building a bicycle. You could, in theory, manufacture the whole thing as a single welded piece of metal — frame, handlebars, wheels, brakes, chain, seat, all fused together. That bicycle would work fine as long as you never need to change anything. But the moment a spoke breaks, you replace the entire bicycle. The moment you want a different seat height, you melt it all down and start over. The moment you want to put the same wheels on a different frame, you cannot — they are not separable objects, they are just regions of the same blob.

Real bicycles are not built that way. They are assembled from discrete, interchangeable parts. The wheels bolt on and off. The brakes are a sub-assembly you swap as a unit. The seat post slides out. Each part has a clear contract with the rest: "I connect here, I do this one job." If you want a racing bicycle and a mountain bicycle that share the same drivetrain, you just bolt the same drivetrain component onto two different frames. No duplication, no melting, no full rebuild.

The Component pattern applies the exact same idea to game objects. Your `Player`, your `Enemy`, your `Tree` — these are not monolithic blobs. They are containers. They hold parts. Each part does one job: handling keyboard input, applying physics forces, drawing pixels to the screen, deciding what to do next. When two different entity types need the same behavior, you give them the same component. When a behavior changes, you update the component once. When you want to experiment, you swap the component.

Robert Nystrom, in *Game Programming Patterns*, frames this as the solution to one specific, painful problem: you have a codebase where entities are defined by a deep class hierarchy, and adding one feature requires threading it through an inheritance chain that was never designed for it. The Component pattern cuts the Gordian knot by abandoning that hierarchy almost entirely.

---

## What's Actually Happening

### The Problem: The God Class and the Inheritance Trap

Before you can appreciate the Component pattern, you need to feel the pain it cures.

Start with a simple game. You have a `Player` class. It reads input from the keyboard, it simulates physics (gravity, velocity, collision), it draws a sprite on screen, and it has some simple AI for pathfinding back to spawn when it falls off the map. You write it all in one class. A few hundred lines. Fine.

Then you get a second character type: a `Zombie`. A `Zombie` does not read keyboard input — it uses AI instead. But it does have physics and rendering. Your first instinct is to make an inheritance tree:

```
GameObject
  ├── PhysicsObject
  │     ├── RenderedObject
  │     │     ├── Player       (adds Input)
  │     │     └── Zombie       (adds AI)
```

This looks reasonable. Then you need a `Ghost` — it has no physics (it floats through walls), but it has rendering and AI. Now your hierarchy breaks. `Ghost` should not extend `PhysicsObject`. Do you pull physics up into a mixin? Do you copy-paste it? Do you invert the whole hierarchy?

Then you need a `StaticProp` — a barrel that has physics (it can be knocked over) but no AI and no rendering of its own (it uses a pooled renderer). Do you give it a `PhysicsObject` base? Then `Player` and `StaticProp` share a base class but almost nothing else.

This is the **deep inheritance hierarchy** anti-pattern. It surfaces in almost every game codebase that grows naively. The hierarchy made sense for the first two entity types. By the sixth, it has become a house of cards. Every new entity requires you to find where it fits in the tree, and if it does not fit cleanly, you start copy-pasting behavior or reaching for multiple inheritance.

**Multiple inheritance** looks like the escape hatch. Make `Player` inherit from both `InputHandler` and `PhysicsSimulated` and `Renderable` and `AIAgent`. C++ technically allows this. But then two base classes both define a method called `update()`. Which one does the child use? This is the **diamond problem** — the inheritance graph has a diamond shape, and the compiler and the programmer both have to figure out which path to follow. The answers are ugly: virtual base classes in C++, ambiguity errors in other languages, and conceptual confusion everywhere.

The **god class** or **blob** anti-pattern is what you get when you dodge both problems by putting everything in one class. The `Player` class directly contains all the logic for input, physics, rendering, and AI. It has hundreds or thousands of lines. Every feature touches it. No one can add something without risking breaking something else. This is the most common outcome in hobby game projects because it *works* — right up until it does not.

### The Solution: Entities as Containers

The Component pattern makes the entity — the `Player`, the `Zombie`, the `StaticProp` — into a thin container. The container's job is to hold references to a set of component objects. Each component object encapsulates one domain of behavior:

- **InputComponent** — reads from keyboard/controller, produces a movement intent
- **PhysicsComponent** — takes movement intent and velocity, integrates forces, resolves collisions
- **GraphicsComponent** — reads position and state, issues draw calls
- **AIComponent** — computes movement intent from pathfinding or a behavior tree

The entity itself does almost nothing except own these components and, usually, forward the game loop calls down to each one.

```
// Pseudocode — not tied to any specific engine or language

class Entity {
    InputComponent*   input;
    PhysicsComponent* physics;
    GraphicsComponent* graphics;
    AIComponent*      ai;

    void update(float dt) {
        if (input)    input->update(*this, dt);
        if (ai)       ai->update(*this, dt);
        if (physics)  physics->update(*this, dt);
        if (graphics) graphics->update(*this, dt);
    }
}
```

A player entity is constructed with a real `KeyboardInputComponent`, a `RigidbodyPhysicsComponent`, and a `SpriteGraphicsComponent`, and no AI component. A zombie is constructed with a `BehaviorTreeAIComponent` (in place of input), the same `RigidbodyPhysicsComponent`, and the same `SpriteGraphicsComponent`. A ghost is constructed with a different `GhostPhysicsComponent` (or no physics component at all) and the same AI and graphics components.

Notice what happened: the `PhysicsComponent` code lives in exactly one place. Both the player and the zombie use it. When you fix a physics bug, both benefit simultaneously. When you want a ghost with different physics behavior, you write a new, small `GhostPhysicsComponent` rather than threading special-case logic through the entire physics simulation.

This is **composition over inheritance**: instead of building a type by stacking base classes on top of each other, you build it by assembling objects that each do one thing.

### Domains and Decoupling

The power of the pattern comes from how cleanly the domains separate. Physics does not know what the sprite sheet looks like. Input does not know how forces integrate. AI does not know what kind of physics body it is standing on. Each component knows about the entity it is attached to (so it can read position, write velocity, etc.) and about its own domain. Nothing more.

This decoupling means the teams or systems responsible for each domain can evolve independently. The person improving the physics simulation does not have to touch rendering code. The person adding a new AI behavior does not have to understand the input system. In a solo project, this still matters: when you return to the physics component a month later, you are only looking at physics code.

### Component Communication

The one tricky question is: how do components talk to each other? A physics component needs to know the desired movement velocity. A graphics component needs to know the current world position. There are three main approaches, each with tradeoffs:

**1. The entity as shared blackboard.** The entity object itself holds shared state — position, velocity, facing direction — that any component can read or write. The physics component writes the final position; the graphics component reads it. Simple. The downside is that the entity starts accumulating fields and becomes a shared mutable blob. For small games, this is fine.

```
class Entity {
    Vector2 position;
    Vector2 velocity;
    bool    isGrounded;
    // ... components below
}
```

**2. Components reference each other directly.** The `GraphicsComponent` holds a pointer to the `PhysicsComponent` and asks it for position. Explicit, fast, easy to trace. The downside is that components become coupled to each other — your graphics component now depends on a specific physics component type.

**3. Message passing / events.** Components communicate through messages or events rather than direct calls. The physics component fires a `PositionChanged` event; the graphics component listens and updates itself. This is the most decoupled approach and the most flexible, but it adds complexity. You will see this in full Entity-Component-System (ECS) architectures where no component talks directly to another at all.

For a novice project, the shared blackboard approach is the right starting point. It is simple to understand, simple to debug, and gets out of the way so you can focus on learning the pattern itself. You can migrate toward message passing once you feel the actual pain of tight coupling.

### Unity's GameObject and MonoBehaviour

If you have used Unity, you have already been using the Component pattern without necessarily knowing it by that name.

A Unity `GameObject` is exactly the "entity as container" described above. It holds zero or more components. When you add a `Rigidbody` in the inspector, you are attaching a physics component. When you add a `SpriteRenderer`, you are attaching a graphics component. Your own scripts extend `MonoBehaviour`, which is Unity's base class for custom components. The engine calls `Update()` on every active `MonoBehaviour` each frame — this is the Update Method pattern (from L02) applied to each component individually.

When you call `GetComponent<Rigidbody>()` in Unity, you are asking the entity (the `GameObject`) for the specific component of that type. This is the "components reference each other" communication style, mediated through the container rather than through direct pointers.

Unity is not a perfect embodiment of the pattern — `MonoBehaviour` carries a lot of historical baggage, and the engine mixes component-ish ideas with inheritance (`MonoBehaviour` itself is a class hierarchy). But the mental model is the right one: a game object is a bag of components, each doing one job.

Godot has a similar concept with its Node system, though nodes are arranged in a tree rather than a flat list of components on an entity. Unreal Engine uses the Actor/ActorComponent model: an `Actor` is the container, and `UActorComponent` subclasses are the components.

### The Bridge to ECS

The Component pattern as described here is sometimes called an "object-based" or "OOP-flavored" component system: components are objects, entities are objects, and everything lives on the heap with pointer indirection between the pieces.

The logical next step, when performance becomes critical, is the **Entity-Component-System (ECS)** architecture. ECS strips the pattern down to its pure data-and-behavior form:

- **Entities** are just integer IDs — not objects, not containers, just numbers.
- **Components** are pure data structs, stored in dense arrays sorted by component type (so all `PhysicsComponent` data is contiguous in memory).
- **Systems** are functions that iterate over all entities that have a specific combination of components and process them in bulk.

ECS is popular in high-performance games (Unity's DOTS runtime, Unreal Mass, Bevy in Rust) because dense array iteration is cache-friendly, and because separating data from behavior opens the door to parallelism. But it is architecturally more demanding: debugging is harder, tooling is less mature, and the programming model is unfamiliar.

The Component pattern in this lesson is the conceptual prerequisite to ECS. You cannot understand why ECS makes the choices it does unless you have felt the object-based version first. The two share the same core insight — entities are defined by composition, not inheritance — but differ in how they organize memory and who owns the update loop.

---

## The Workflow (copy this)

Use this checklist whenever you are designing or refactoring an entity type.

**1. Identify the domains.**
List every distinct concern the entity has. Input? Physics? Graphics? AI? Sound? Inventory? Networking? Each distinct concern is a candidate for its own component.

**2. Define the shared state.**
What state do multiple components need to read or write? Position, velocity, health, facing direction — these typically live on the entity itself as a shared blackboard.

**3. Create a base interface for each component type (optional but useful).**
If you expect multiple interchangeable implementations (e.g., `KeyboardInputComponent` and `AIInputComponent`), define an abstract interface so the entity does not care which concrete type it holds.

```
// Pseudocode
interface InputComponent {
    void update(Entity& entity, float dt);
}

class KeyboardInputComponent implements InputComponent { ... }
class AIInputComponent     implements InputComponent { ... }
```

**4. Implement each component in isolation.**
Write `PhysicsComponent` as if it is the only thing that exists. Give it a clear input (velocity intent from the entity) and a clear output (updated position on the entity). Test it alone.

**5. Build the entity as a constructor that assembles components.**
Pass concrete component implementations in through the constructor or a factory function. This is where `Player` and `Zombie` diverge — same entity class, different components.

```
Entity makePlayer(World& world) {
    Entity e;
    e.input    = new KeyboardInputComponent();
    e.physics  = new RigidbodyPhysicsComponent(world);
    e.graphics = new SpriteGraphicsComponent("player.png");
    e.ai       = nullptr;
    return e;
}

Entity makeZombie(World& world, Vector2 target) {
    Entity e;
    e.input    = nullptr;
    e.physics  = new RigidbodyPhysicsComponent(world);
    e.graphics = new SpriteGraphicsComponent("zombie.png");
    e.ai       = new ChaseAIComponent(target);
    return e;
}
```

**6. Forward the game loop into the components.**
In your entity's `update()`, call `update()` on each component in the correct order (input/AI first to produce intent, physics second to consume intent and produce final position, graphics last to consume final position).

**7. Verify reuse.**
Before calling it done, check: can you drop the `PhysicsComponent` into a completely unrelated entity type without changing the component itself? If yes, you have done it right. If not, find what is coupling the component to the specific entity and extract it.

---

## Produce the Artifact

Work through this refactor in code (or carefully reasoned pseudocode). The artifact is a before-and-after pair plus a reuse demonstration.

### Step 1: Write the God Class

Start by writing a `Player` class that does everything itself. Do not abstract anything. This is the "before" state:

```
// BEFORE — everything in one class (illustrative pseudocode)

class Player {
    Vector2 position;
    Vector2 velocity;
    Sprite  sprite;
    float   pathTarget;

    void update(float dt) {
        // INPUT
        if (Keyboard::isDown(Key::RIGHT)) velocity.x += 5.0f;
        if (Keyboard::isDown(Key::LEFT))  velocity.x -= 5.0f;
        if (Keyboard::isDown(Key::JUMP) && isGrounded()) velocity.y = 10.0f;

        // PHYSICS
        velocity.y -= 9.8f * dt;  // gravity
        position   += velocity * dt;
        if (position.y < 0) {
            position.y = 0;
            velocity.y = 0;
        }

        // RENDERING
        sprite.setPosition(position);
        sprite.draw();

        // AI — find spawn if fallen
        if (position.y < -50.0f) {
            pathTarget = 0.0f;
            position.x = pathTarget;
            position.y = 0.0f;
        }
    }
}
```

Notice how every domain is mushed together. If you want to reuse the physics logic on a barrel, you copy-paste it. If you find a bug in the gravity calculation, you have to remember every class that copy-pasted it.

### Step 2: Extract the Interfaces

Define what each component needs to be able to do:

```
// Interfaces (pseudocode — language-agnostic)

interface InputComponent {
    void update(Entity& e, float dt);
}

interface PhysicsComponent {
    void update(Entity& e, float dt);
}

interface GraphicsComponent {
    void update(Entity& e, float dt);
}
```

### Step 3: Implement Each Component

**InputComponent — keyboard version:**

```
class KeyboardInputComponent implements InputComponent {
    void update(Entity& e, float dt) {
        if (Keyboard::isDown(Key::RIGHT)) e.velocity.x += 5.0f;
        if (Keyboard::isDown(Key::LEFT))  e.velocity.x -= 5.0f;
        if (Keyboard::isDown(Key::JUMP) && e.isGrounded) {
            e.velocity.y = 10.0f;
        }
    }
}
```

**PhysicsComponent — rigidbody version:**

```
class RigidbodyPhysicsComponent implements PhysicsComponent {
    void update(Entity& e, float dt) {
        e.velocity.y -= 9.8f * dt;
        e.position   += e.velocity * dt;
        if (e.position.y < 0) {
            e.position.y = 0;
            e.velocity.y = 0;
            e.isGrounded = true;
        } else {
            e.isGrounded = false;
        }
    }
}
```

**GraphicsComponent — sprite version:**

```
class SpriteGraphicsComponent implements GraphicsComponent {
    Sprite sprite;

    SpriteGraphicsComponent(string spritePath) {
        sprite = Sprite::load(spritePath);
    }

    void update(Entity& e, float dt) {
        sprite.setPosition(e.position);
        sprite.draw();
    }
}
```

### Step 4: Build the Slim Entity

```
class Entity {
    Vector2 position  = {0, 0};
    Vector2 velocity  = {0, 0};
    bool    isGrounded = false;

    InputComponent*   input    = nullptr;
    PhysicsComponent* physics  = nullptr;
    GraphicsComponent* graphics = nullptr;

    void update(float dt) {
        if (input)    input->update(*this, dt);
        if (physics)  physics->update(*this, dt);
        if (graphics) graphics->update(*this, dt);
    }
}
```

### Step 5: Construct a Player

```
Entity makePlayer() {
    Entity e;
    e.input    = new KeyboardInputComponent();
    e.physics  = new RigidbodyPhysicsComponent();
    e.graphics = new SpriteGraphicsComponent("player.png");
    return e;
}
```

### Step 6: Demonstrate Reuse on a Non-Player Object

Here is a falling crate — a `StaticProp` that has physics and graphics but no input and no AI. Look at how little new code you write:

```
Entity makeFallingCrate(Vector2 startPosition) {
    Entity e;
    e.position = startPosition;
    e.input    = nullptr;                                      // no input
    e.physics  = new RigidbodyPhysicsComponent();              // REUSED — same component
    e.graphics = new SpriteGraphicsComponent("crate.png");     // REUSED — different sprite
    return e;
}
```

The `RigidbodyPhysicsComponent` is used identically in both the player and the crate. Zero code duplication. A physics bug fixed in `RigidbodyPhysicsComponent` automatically fixes both. You could create a hundred different falling objects — boulders, boxes, enemies — and every one of them benefits from improvements to that single component.

This is the artifact. Make sure you can produce this from memory or first principles: a before god-class, an after entity-with-components, and a non-player entity that trivially reuses a component. When you can do that, you own this rung.

---

## Pitfalls

**1. Making your components too large.**
You extract `Player` into three components, but your `PhysicsComponent` also handles collision resolution, triggers, damage events, and sound effects. It is a god class with a different name.
*Fix:* A component should have a single sentence job description. If you need "and" to describe it, split it.

**2. Over-abstracting before you have two implementations.**
You define `InputComponent` as an abstract interface, then write `KeyboardInputComponent` as the only implementation. You have added indirection without benefit.
*Fix:* Start with a concrete class. Promote it to an interface when you actually write the second implementation. This is the YAGNI principle — "You Aren't Gonna Need It."

**3. Putting game logic inside the entity.**
The entity's `update()` method starts accumulating special-case logic: "if the player is holding a sword, the physics component should do X." The entity is becoming a blob again.
*Fix:* Logic belongs in components. If you find yourself writing game logic in the entity itself, it almost certainly belongs in a component you have not created yet (perhaps a `CombatComponent`).

**4. Components calling each other directly without going through the entity.**
Your `GraphicsComponent` holds a direct reference to `PhysicsComponent` and calls methods on it. Now graphics and physics are coupled to each other's concrete types.
*Fix:* Route communication through the shared entity state (the blackboard approach). Components read from and write to the entity; they do not call each other. If you need event-based communication, build a small event/message system on the entity, not cross-component pointers.

**5. Forgetting component update order matters.**
You call `graphics->update()` before `physics->update()`. Now the sprite is always drawn one frame behind the physics position.
*Fix:* Establish a canonical update order and document it: input/AI (produce intent) → physics (consume intent, produce position) → graphics (consume position, draw). Keep this order consistent across all entity types.

**6. Using the Component pattern when inheritance would have been simpler.**
You have three entity types that are 95% identical. Introducing full component decomposition adds three interfaces, six concrete classes, and factory functions for what could have been three subclasses and a few overridden methods.
*Fix:* The Component pattern shines when you have cross-cutting behaviors that do not fit cleanly in a hierarchy, or when you need runtime flexibility (swapping components at runtime). For simple cases, a thin subclass is less ceremony. Match the tool to the problem.

**7. Ignoring memory ownership and lifetime.**
You heap-allocate components in your factory functions with `new` and never `delete` them. Your game leaks memory.
*Fix:* Use the memory management idiom appropriate to your language and engine. In C++, prefer smart pointers (`unique_ptr`, `shared_ptr`). In Java or C#, the garbage collector handles this. In C, be explicit about who owns the allocation.

---

## Terms Used

- **Component pattern** — A design pattern where an entity is composed of discrete, self-contained objects (components), each responsible for one domain of behavior. Described by Robert Nystrom in *Game Programming Patterns*.
- **Composition over inheritance** — A design principle favoring assembling behavior from discrete parts rather than building it up through inheritance chains. The Component pattern is the canonical game-programming application of this principle.
- **God class / Blob anti-pattern** — A class that has grown to contain far too many responsibilities, making it hard to understand, change, or test. In games, this often looks like a `Player` class that handles input, physics, AI, rendering, and audio all at once.
- **Deep inheritance hierarchy** — An inheritance tree that has grown many levels deep to accommodate diverse entity types, becoming fragile and hard to extend without breaking existing behavior.
- **Diamond problem** — A multiple-inheritance ambiguity that arises when two base classes both define the same method or field and a child class inherits from both, leaving it unclear which version to use.
- **Entity** — In the Component pattern, the container object that holds components and shared state (position, velocity, etc.). It is the "thing" in the game world — a player, a prop, an enemy.
- **Domain** — A distinct area of concern: physics, rendering, input, AI, audio, networking. Each domain is a candidate for its own component.
- **Shared blackboard** — An approach to component communication where the entity holds shared mutable state that all its components can read and write. Simple and direct, but requires care to avoid hidden dependencies.
- **Interface / Abstract base class** — A type that defines what a component must be able to do (its public methods) without specifying how. Allows the entity to hold a component slot without knowing the concrete type.
- **Decoupling** — Reducing the dependencies between modules or classes so they can change independently. The Component pattern decouples physics logic from graphics logic, etc.
- **GameObject / MonoBehaviour (Unity)** — Unity's concrete embodiment of the Component pattern. A `GameObject` is the entity container; `MonoBehaviour` scripts are components that Unity calls `Update()` on each frame.
- **Entity-Component-System (ECS)** — An architectural evolution of the Component pattern where entities are integer IDs, components are plain data structs stored in dense arrays, and systems are functions that process all entities with a given component set. Favored for cache performance and parallelism.
- **YAGNI** — "You Aren't Gonna Need It." A programming principle advising against adding abstraction or features before there is a concrete need for them.
- **Factory function** — A function whose job is to construct and return a fully configured object, hiding the construction details from the caller. In the Component pattern, factory functions like `makePlayer()` or `makeZombie()` assemble the entity from its components.

---

## Going Deeper

Before you move to the next rung, cement this one with deliberate practice:

**Practice 1 — The refactor drill.** Take any small game project you have (even a tutorial project), find its biggest, messiest class, and refactor it using the Component pattern. Do not aim for perfection. Aim for: one class per domain, entity as thin container, at least one component reused by two different entity types.

**Practice 2 — Unity or Godot inspection.** Open any Unity scene and look at a complex `GameObject` in the inspector. Count the components. Read what each one does. Notice that you can enable and disable individual components at runtime. This is the Component pattern operating at its most literal.

**Practice 3 — Communication style comparison.** Implement the same refactor twice: once with the shared blackboard approach (entity holds position/velocity, components read and write it) and once with direct component references (graphics component holds a pointer to the physics component). Write down what you like and dislike about each. This gives you intuition for the tradeoff before you need it in a real project.

**Practice 4 — Read Nystrom.** The Component chapter in *Game Programming Patterns* (free at gameprogrammingpatterns.com) is short, clear, and covers edge cases this lesson does not — particularly how to handle the case where components need to communicate more richly than a shared blackboard allows. Read it after you have done the refactor yourself, so the words land on an already-prepared mind.

**What to read:** *Game Programming Patterns* by Robert Nystrom, Chapter "Component" (Part III: Decoupling Patterns). The book is available free online and in print.

---

You have now seen how to break a god class apart into composable, reusable pieces. The Component pattern solves the *structural* problem of game entities: how to organize their parts so they do not strangle each other.

But there is a different kind of complexity that components alone do not solve: an entity's *behavior over time*. A `Player` is not just a bag of components — it exists in different states. Right now it is idle. A moment later it is running. Then it is jumping. Then it is attacking. Then it is stunned. Each state enables different inputs, different animations, different physics responses. If you handle all of these with a forest of `if`/`else` checks scattered across your components, you will end up with a new kind of god — a logic tangle instead of a class tangle.

That is exactly what **State Machines** solve, and it is where we are going in L04. A state machine is a formal way to describe all the states an entity can be in and the transitions between them, so that behavior is organized by *current state* rather than scattered across every frame's worth of conditional checks. When you combine the Component pattern (how entities are built) with State Machines (how entities behave moment to moment), you have a foundation that can carry a real game all the way to shipping.
