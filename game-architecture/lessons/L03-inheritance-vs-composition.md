# L03 — When the Family Tree Collapses: Inheritance, Composition, and the Diamond of Death

> **The trap is seductive**: a tidy class hierarchy looks like good design — until the duck needs to fly, and the hierarchy shatters.

**Tier:** Novice  ·  **Lesson handle:** Take a brittle inheritance tree (e.g., a GameObject base where some subclasses fly, some swim, some do both) and redesign it with composition so a new combination of abilities requires no new branch in the hierarchy.

---

## Intuition

Picture a taxonomy wall in a natural history museum. At the top: *Animal*. Below it, branching neatly: *Vertebrate* and *Invertebrate*. Below *Vertebrate*: *Mammal*, *Bird*, *Fish*, *Reptile*. Everything looks orderly, inevitable, God-given.

Now imagine someone hands you a platypus.

The platypus is a mammal — it has fur and nurses its young. But it lays eggs. It hunts using electroreception. It has a duck bill. It is venomous. Every tidy branch you drew now needs an asterisk, a footnote, a special case. The wall does not shatter; it grows ugly patches. You tape a hand-written note next to *Mammal* that says "except when…" and another one next to *Bird* that says "or also…" and after a year the wall is unreadable.

This is what happens to a game's class hierarchy around month two of production.

You started with `GameObject`. Below it you made `Enemy` and `Player` and `Prop`. Smart. Below `Enemy` you added `FlyingEnemy` and `SwimmingEnemy` because some enemies fly and some swim. Then the designer says: "What about the sea-eagle boss? It flies AND swims." You stare at the tree. `FlyingSwimmingEnemy`? Does that extend `FlyingEnemy`? Which one? You cannot be in two places on the tree at once.

Composition says: stop trying to *be* things. Start *having* things instead.

A sea-eagle is not a member of the FlyingSwimmingEnemy family. It is an entity that *has* a flight capability and *also has* a swimming capability. Those capabilities are separate objects you plug in. The sea-eagle's branch on the tree stays flat; the tree never grows another fork.

That is the whole lesson, but we need to understand *why* the tree keeps growing and *exactly how* to stop it.

---

## What's Actually Happening

### Inheritance: Borrowing Your Parent's Clothes

When class `B` extends class `A`, it inherits everything `A` has — every field, every method, every quirk. This is called the **is-a relationship**: a `FlyingEnemy` *is a* `Enemy`, which *is a* `GameObject`. The relationship is fixed at compile time (or at class-definition time in dynamic languages). You cannot un-inherit something. If `GameObject` gains a new field called `physicsBody`, every single thing in your game — including the UI button that is technically a `GameObject` because you made everything extend it — now carries that field, whether it needs it or not.

This rigidity is inheritance's original sin.

### The Three Failure Modes

**Failure mode 1: The Exploding Hierarchy**

Imagine your game has abilities: fly, swim, burrow, teleport. You have five enemy archetypes. If you try to encode every *combination* of abilities as a class, you need up to 2^4 = 16 combination classes for just four abilities. Add a fifth ability? Now potentially 32 classes. This is called the **combinatorial explosion** of inheritance. In practice nobody goes that far — instead they start making weird compromises ("I'll just put `canFly` and `canSwim` booleans on `Enemy` and branch in the update loop") and the base class turns into a god object carrying state for every possible configuration.

**Failure mode 2: The Diamond Problem**

Suppose you try to use multiple inheritance to solve the sea-eagle problem: `SeaEagle` extends both `FlyingEnemy` and `SwimmingEnemy`. Now imagine both `FlyingEnemy` and `SwimmingEnemy` override the `takeDamage` method they both inherited from `Enemy`. Which version does `SeaEagle` get? The language has to pick one, and whichever it picks, you might be surprised. Worse, if both parents carry a `speed` field, does `SeaEagle` have one `speed` or two? This ambiguity is literally called the **diamond problem** because the inheritance graph draws a diamond shape: `Enemy` at the top, two children in the middle, and one grandchild at the bottom pointing up at both.

C++ allows multiple inheritance and has complex rules (virtual inheritance) to resolve the diamond. Java and C# forbid multiple class inheritance entirely, allowing only single inheritance of classes — which is why Java introduced interfaces. Python allows multiple inheritance and uses a linearization algorithm (C3) to determine method resolution order. Game scripting languages (GDScript in Godot, for example) follow similar rules to their host language. The point is: diamonds are messy enough that many languages refuse to allow them for classes.

```mermaid
classDiagram
    class Enemy
    class FlyingEnemy
    class SwimmingEnemy
    class SeaEagle
    Enemy <|-- FlyingEnemy
    Enemy <|-- SwimmingEnemy
    FlyingEnemy <|-- SeaEagle
    SwimmingEnemy <|-- SeaEagle
```
*The diamond shape multiple inheritance draws: SeaEagle sits at the bottom point where two independently-overridden `takeDamage` implementations collide.*

```cpp
// C++ — a real diamond, not a hypothetical one
class Enemy       { public: virtual void takeDamage(int amt) { hp -= amt; }       int hp = 100; };
class FlyingEnemy   : public Enemy { public: void takeDamage(int amt) override { hp -= amt / 2; } };
class SwimmingEnemy : public Enemy { public: void takeDamage(int amt) override { hp -= amt * 2; } };
class SeaEagle : public FlyingEnemy, public SwimmingEnemy { };
// seaEagle.takeDamage(10) is ambiguous — the compiler cannot choose between
// FlyingEnemy's and SwimmingEnemy's override without an explicit
// SeaEagle::FlyingEnemy::takeDamage(10) qualification.
```

**Failure mode 3: The Fragile Base Class**

When you change a base class, you risk breaking every subclass, even subclasses whose authors had no idea the base class would ever change. If `GameObject.update()` starts calling a new virtual method `onPreUpdate()` that you forgot to implement in some obscure subclass written three months ago, that subclass silently gets the wrong behavior. The more subclasses you have, the more terrifying every base-class change becomes. This is called the **fragile base class problem** and it is one of the primary reasons large inheritance hierarchies become unmaintainable.

### The Has-A Alternative

Composition says: instead of `FlyingEnemy` *being* an enemy with flight, give `Enemy` a *reference* to a `FlightBehavior` object. The enemy *has* flight behavior. The distinction sounds subtle but the consequences are enormous.

```
// Inheritance approach
class Enemy { ... }
class FlyingEnemy extends Enemy {
    override update() { ... fly logic mixed with enemy logic ... }
}
class SwimmingEnemy extends Enemy {
    override update() { ... swim logic mixed with enemy logic ... }
}
// Oh no, we need FlyingSwimmingEnemy now

// Composition approach
class Enemy {
    movement: MovementBehavior   // could be FlightBehavior, SwimBehavior, etc.
    combat: CombatBehavior
    ...
    update() {
        this.movement.update(this)
        this.combat.update(this)
    }
}

class FlightBehavior implements MovementBehavior { ... }
class SwimBehavior implements MovementBehavior { ... }
class FlightAndSwimBehavior implements MovementBehavior { ... }
// Or even better: the entity holds a LIST of movement behaviors
```

Now a sea-eagle is just an `Enemy` configured with both a `FlightBehavior` and a `SwimBehavior`. No new class at all — just a different configuration of existing pieces.

### Interfaces and Mixins: Defining Capabilities Without Implementation

Languages without multiple class inheritance often offer **interfaces** (Java, C#, TypeScript) or **traits** (Rust, PHP) or **mixins** (Dart, various others) as a way to define *what an object can do* without dictating *how it does it*.

An interface says: "Any class that implements `IFlyable` must provide a `fly(deltaTime)` method." The interface carries no data and no implementation — it is a contract. A class can implement many interfaces even if it can only extend one class.

```
interface IFlyable { fly(dt: float): void }
interface ISwimmable { swim(dt: float): void }

class SeaEagle extends Enemy implements IFlyable, ISwimmable {
    fly(dt) { ... }
    swim(dt) { ... }
}
```

This is better than nothing — the sea-eagle does not need a `FlyingSwimmingEnemy` parent — but notice that `fly()` and `swim()` logic now live *inside* `SeaEagle`. If a pelican also needs `fly()` and `swim()`, you either duplicate the code or extract it into a helper class. You end up at composition anyway: the helper class that holds the behavior is a component.

Mixins go one step further: they let you attach default implementations to interfaces/traits so the logic *is* shared without requiring a common parent class. Mixins sidestep the diamond problem because the language defines a strict order for which mixin wins when there is a conflict. Mixins are useful and many game codebases use them (Unity's extension methods, Rust's default trait impls), but they are still a way of composing behaviors, not inheriting a class tree.

The guiding principle, stated famously in the Gang of Four design-patterns book (1994): **"Favor composition over inheritance."** It has not stopped being true.

### When Inheritance Is Fine

Inheritance gets a bad reputation, but it is not universally wrong. Short, stable hierarchies work well. `PhysicsBody extends RigidBody` is fine if you know `RigidBody` will never grow an identity crisis. `Button extends UIElement` is fine in a UI framework where the hierarchy truly is stable and IS-A genuinely holds.

The rule of thumb: if the hierarchy is more than two levels deep, or if subclasses need to carry meaningfully different sets of capabilities, reach for composition. If you find yourself wanting multiple inheritance, that is almost always a sign you need components instead.

In practice, most game engines use a **thin** inheritance layer (one or two levels) for engine types, and composition for everything that varies at runtime. Unity's `MonoBehaviour` is a perfect example: there is one base class (`MonoBehaviour`), every script extends it, but the interesting variation comes from which scripts you attach to a `GameObject`, not from subclassing `MonoBehaviour`.

### Where Behavior Lives: The Data/Behavior Seam

Every composition design has a seam: the boundary between data (what an entity *is* and *knows*) and behavior (what an entity *does*). You need to decide which side of that seam each thing lives on.

Data tends to be: position, health, velocity, team ID, inventory slots.
Behavior tends to be: movement logic, damage calculation, AI decision trees, animation state machines.

A common mistake is putting behavior in data classes and data in behavior classes until the seam disappears. Keep them honest: data classes are mostly dumb structs, behavior classes mostly act on data they receive as arguments. This separation makes behaviors reusable (the `FlightBehavior` does not care if the entity is an enemy or a friendly NPC — it just needs a position and a velocity to update).

This data/behavior seam will become central to the Entity-Component System pattern in Lesson 4. We are one step away from it now.

---

## The Workflow (copy this)

Use this process every time you suspect a hierarchy is getting brittle.

**Step 1: Draw the tree as it exists.**
Sketch your class hierarchy on paper or a whiteboard. Every class is a node. Every `extends` is an arrow pointing upward. Do not clean it up — draw the ugly truth.

**Step 2: Find the "and" problems.**
Read every leaf class name aloud. If the name contains an "and" — or if you need an "and" to describe what it does — you have found a composition candidate. "FlyingAndSwimmingEnemy" is obvious. "StealthShieldEnemy" is subtler but still an "and."

**Step 3: List the variable axes.**
For each "and" you found, write down the independent capabilities that vary. Example: movement (fly, swim, walk, teleport), combat (melee, ranged, none), vision (normal, blind, sonar). These axes become your *behavior slots* in the composition design.

**Step 4: Define behavior interfaces/base classes for each axis.**
One interface per axis. Keep them small — ideally a single method or a handful of tightly related ones. `MovementBehavior` with `update(entity, dt)`. `CombatBehavior` with `think(entity, dt)` and `attack(entity, target)`.

**Step 5: Implement concrete behaviors.**
Write `FlightBehavior`, `SwimBehavior`, `WalkBehavior` each implementing `MovementBehavior`. These classes are small, focused, and independently testable.

**Step 6: Flatten the entity class.**
The entity class holds *references* (or a list/set) of behavior objects. Its `update()` simply delegates to each behavior in turn. The entity class itself may be just one class — or a very shallow hierarchy of one level.

**Step 7: Construct entities via configuration, not subclassing.**
Define your entity types in data: a config file, a factory function, a designer-facing inspector. "Sea eagle = Enemy + FlightBehavior + SwimBehavior + NormalVision." Adding a new combination means editing a config, not writing a new class.

**Step 8: Test a new combination.**
Deliberately add one new combination you did not plan for — say, a burrowing teleporter. Verify you can create it by combining existing behaviors, with zero new classes. If you can, your design is composition-shaped.

---

## Produce the Artifact

Here is the lesson handle made concrete. Work through this yourself.

**Start with this brittle inheritance tree:**

```
GameObject
├── Player
└── Enemy
    ├── FlyingEnemy
    ├── SwimmingEnemy
    ├── FlyingSwimmingEnemy   ← had to add this for the sea-eagle boss
    ├── GroundEnemy
    └── BurrowingEnemy
```

Problems visible already: we need a `FlyingBurrowingEnemy` for the sand-wyrm boss that tunnels and then leaps. And a `SwimmingBurrowingEnemy` for the amphibious crab. Each new combination forks the tree.

**Your redesign target:**

After your redesign, a "flying burrowing enemy" should require:
- Zero new classes in the hierarchy
- Only configuration of existing behavior objects

**Walk through it:**

1. Identify the axes. Movement capability is the main one here: fly, swim, burrow, walk. Treat each as a value on the movement axis. (You could alternatively use a list of movement modes for entities that switch between them.)

2. Define your interface:
```
// Pseudocode — not language-specific
interface MovementBehavior {
    update(entity: Entity, dt: float): void
    // optional: getSpeed(): float, canReach(target: Vec3): bool
}
```

3. Implement concrete behaviors:
```
class WalkBehavior implements MovementBehavior {
    update(entity, dt) {
        // ground pathing logic
    }
}

class FlightBehavior implements MovementBehavior {
    update(entity, dt) {
        // air movement logic, gravity disabled
    }
}

class SwimBehavior implements MovementBehavior {
    update(entity, dt) {
        // underwater movement logic, buoyancy
    }
}

class BurrowBehavior implements MovementBehavior {
    update(entity, dt) {
        // subterranean pathfinding, emerge/submerge transitions
    }
}
```

4. Flatten the entity:
```
class Enemy {
    health: float
    team: TeamID
    movement: MovementBehavior   // set at construction
    // possibly also: combat: CombatBehavior, vision: VisionBehavior

    update(dt: float) {
        this.movement.update(this, dt)
        // ...combat, vision, etc.
    }
}
```

5. Construct the sea-eagle boss and the sand-wyrm boss:
```
// Sea-eagle: flies AND swims — handled by giving it a behavior that supports both modes
// Option A: a single DualModeBehavior that internally tracks current mode
// Option B: the entity holds a list of movement behaviors and switches between them at runtime

seaEagle = new Enemy()
seaEagle.movement = new DualModeBehavior(new FlightBehavior(), new SwimBehavior())

sandWyrm = new Enemy()
sandWyrm.movement = new DualModeBehavior(new FlightBehavior(), new BurrowBehavior())
```

6. Verify the self-check: did you write a new *subclass of Enemy* for the sea-eagle or the sand-wyrm? No. The hierarchy stays flat. The new combination required only a new `DualModeBehavior` configuration — and if you design `DualModeBehavior` generically enough, it requires no code changes either, just data.

**The self-check question:** "If the designer asks for a swimming burrowing teleporting enemy tomorrow, how many new *classes* do I need?" If the answer is "one or zero," your composition is working. If the answer is "a new subclass of Enemy plus some override mess," your hierarchy is still the source of truth.

---

## Pitfalls

**1. Making the base class do too much to avoid subclassing.**
When people realize subclassing is bad, they sometimes react by stuffing everything into one giant `Entity` class with fields for every possible capability: `canFly`, `canSwim`, `hasStealth`, `hasMagicArmor`, and so on, with null checks everywhere. This is a **god object** and it is worse than the hierarchy it replaced.
*Fix:* The fields do not live on the entity; the behavior objects do. If `canFly` is false for 95% of entities, those entities should not carry flight-related state at all. Give the behavior object to the 5% that need it.

**2. Making behavior objects stateful in ways that conflict.**
You design `FlightBehavior` but it has its own `altitude` field and its own `velocity` field, separate from whatever the entity tracks. Now you have two sources of truth for position and movement. They drift out of sync.
*Fix:* Behavior objects should act on entity state, not carry their own parallel state. Pass the entity (or its relevant data) into the behavior's `update()` call, and let the behavior read and write the entity's canonical fields.

**3. Overusing composition for things that truly are stable hierarchies.**
You delete all inheritance from your codebase, and now your `Button` and `Checkbox` and `Slider` UI classes all have to manually re-implement "hover state tracking" and "focus handling" because you refused to share it through a common base class.
*Fix:* One or two levels of inheritance for stable, well-understood relationships is not wrong. Use composition for the *variable* parts, inheritance for the *stable* parts. A two-level rule is a good heuristic: beyond two levels, pause and question.

**4. Creating a new subclass instead of a new configuration whenever the designer asks for a variant.**
Designers ask for variants constantly. If your reflex is to subclass, you are on autopilot. `GoldArmoredSwimmingEnemy extends SwimmingEnemy` is the old habit reasserting itself.
*Fix:* The question is never "what class do I make?" It is "what behavior configuration describes this enemy, and can I express it in data?" Write the configuration, not the class.

**5. Confusing the interface with the implementation.**
You define `MovementBehavior` as an interface, then immediately write one massive class `MovementBehaviorImpl` that handles all cases. You have all the ceremony of composition with none of the benefit.
*Fix:* Each *concrete* behavior class should handle one thing and do it well. If you need to combine two, write a combinator that holds two behaviors and delegates to each.

**6. Coupling behavior objects tightly to each other.**
`FlightBehavior` calls into `CombatBehavior` to check if the enemy is in attack mode before deciding altitude. Now flight and combat are entangled.
*Fix:* Behaviors communicate through the entity's shared state, not through direct references to each other. The entity is the blackboard; behaviors read and write to it but do not call each other directly.

---

## Terms Used

- **Inheritance (class inheritance):** A mechanism where a class acquires all fields and methods of a parent class. Expressed as `extends` or `:` depending on the language. Creates an *is-a* relationship.

- **Is-a relationship:** The semantic contract of inheritance. `FlyingEnemy` *is a* `Enemy` means everywhere an `Enemy` is expected, a `FlyingEnemy` can be used. This is called the Liskov Substitution Principle when stated formally.

- **Has-a relationship:** The semantic contract of composition. An `Enemy` *has a* `MovementBehavior`. The enemy does not *become* the behavior; it holds a reference to one.

- **Composition:** Building complex objects by assembling simpler ones. The complex object holds references to its parts and delegates work to them.

- **Combinatorial explosion:** The rapid growth of the number of subclasses needed when multiple independent traits combine. Four binary traits = up to 16 combinations = up to 16 subclasses.

- **Diamond problem:** An ambiguity in multiple inheritance when two parent classes both inherit from a common grandparent and both override the same method. The child class with both parents faces an unresolvable conflict about which override to use.

- **Fragile base class problem:** The property of an inheritance hierarchy where changes to a base class can silently break subclasses that did not anticipate the change.

- **God object (god class):** An object that knows about or does too many things. Often the result of stuffing the entire game's state into a single base class to avoid subclassing.

- **Interface:** A contract that defines what methods a class must implement, without providing any implementation itself. In Java and C# a class can implement many interfaces but only extend one class.

- **Trait / Mixin:** A unit of reusable behavior that can be mixed into a class without being its sole parent. Traits may carry default implementations and composable state. They resolve conflict via explicit ordering rules rather than the full diamond-problem semantics of multiple inheritance.

- **Behavior object:** In a composition design, a small object responsible for one aspect of an entity's behavior (movement, combat, vision, etc.). The entity delegates to behavior objects rather than overriding methods in a subclass.

- **Delegation:** The act of forwarding a request from one object to another. Composition is implemented through delegation: the entity receives `update()` and delegates it to `this.movement.update()`.

- **Axis (of variation):** One independent dimension along which entities vary. In the enemy example, movement capability is one axis; combat style is another. Each axis becomes one behavior slot in a composition design.

- **Data/behavior seam:** The boundary in a system between data (what entities know) and behavior (what entities do). Keeping this boundary explicit makes behaviors reusable and data structures predictable.

- **Factory / Configuration:** Instead of writing a subclass to define a new entity type, you write a configuration (a data file, a factory function, a designer inspector entry) that describes which behaviors to assemble. Configuration replaces subclassing as the way to create new types.

- **Liskov Substitution Principle (LSP):** One of the five SOLID principles. States that objects of a subclass should be usable wherever objects of the parent class are expected, without breaking correctness. Deep hierarchies frequently violate LSP when subclasses override behavior in surprising ways.

- **Gang of Four (GoF):** The four authors (Gamma, Helm, Johnson, Vlissides) of *Design Patterns: Elements of Reusable Object-Oriented Software* (1994), which introduced the principle "favor composition over inheritance" and catalogued 23 foundational design patterns.

---

## Going Deeper

**Practice before moving on:**

1. Take any codebase you have worked on (or a tutorial project) and find its deepest inheritance chain. Count the levels. Identify the shallowest point where a subclass carries capabilities a sibling does not need.

2. Redesign just one level of that hierarchy using composition. You do not need to refactor the whole thing — pick one class that has "and" in its name or description and extract one behavior object from it. Run whatever tests exist and confirm nothing broke.

3. Read the Wikipedia article on the Liskov Substitution Principle with fresh eyes. Notice how many "obvious" subclass relationships — `Square extends Rectangle`, `FlyingEnemy extends Enemy` — subtly violate it in ways that cause bugs later.

4. If you are working in Unity, open a project and look at a complex `MonoBehaviour`. Find every field that is only used in some configurations. Those are candidates for extraction into separate components. You are looking at a composition system that already exists; the question is whether you are using it intentionally.

5. Implement a small example: a list of entity types (some fly, some swim, some both, one walks-and-burrows), all using a shared `Entity` class and swappable behavior objects. Time yourself adding a new combination. It should feel cheap — a few lines of configuration. If it feels expensive, find what is still hardwired and extract it.

**Bridging to the next rung:**

You now know that composition beats deep hierarchies, and you know how to express it: entities hold behavior objects; behavior objects are interchangeable; new combinations emerge from configuration, not from new classes.

But there is a nagging question: if every entity holds a set of behavior objects, why do the entity class and the behavior objects still need to "know about" each other at all? What if the entity were just a bare identifier — a number, an ID — and the behaviors lived in entirely separate collections, organized by capability rather than by entity?

That is the question Lesson 4 answers. The **Entity-Component System (ECS)** takes the composition insight and pushes it to its logical extreme: strip the entity down to nothing but an ID, and store all data in flat arrays organized by component type. The result is a design where "what an entity can do" is determined purely by which component arrays contain an entry for its ID — and where the performance characteristics of iterating over thousands of entities become dramatically better. The family tree does not just stop growing. It disappears entirely.