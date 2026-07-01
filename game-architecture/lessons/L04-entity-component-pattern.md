# L04 — Entities as Bags of Parts: Composition Made Concrete

> **The component model flips inheritance on its head**: instead of asking "what is this thing?" you ask "what does this thing do?" — and you answer by snapping together independent, reusable pieces.

**Tier:** Novice  ·  **Lesson handle:** Build an entity that is just an ID plus a list of components (Transform, Sprite, Health, Movement), where each component holds its slice of data/behavior, and assemble two different game objects purely by choosing which components to attach.

---

## Intuition

Picture a child's LEGO set. The bricks are not secretly "almost a car" or "secretly a castle." A single 2×4 red brick knows nothing about cars. But you can clip it to other bricks — wheels, a windshield, a chassis — and suddenly you have a vehicle. Swap out the wheels for towers and you have a fort. The brick itself did not change; what changed was which other bricks you chose to attach.

Game entities work exactly this way in the component model. An **entity** is the empty LEGO baseplate: just a unique identifier, a slot to hold bricks. The **components** are the bricks. `Transform` is a brick that knows where in space this baseplate lives. `Sprite` is a brick that knows which image to draw. `Health` is a brick that tracks hit points. `Movement` is a brick that knows how to apply velocity each frame.

Clipping `Transform + Sprite + Health + Movement` onto one baseplate gives you an enemy soldier. Clipping only `Transform + Sprite` onto another gives you a decorative background tree. The bricks are unchanged; the assemblies are completely different objects. You described the soldier not by writing a `Soldier` class that extends `LivingThing` that extends `Actor` that extends `GameObject` — you described it by pointing at a list of components.

This is the core intuition: **identity through assembly, not through ancestry.**

The contrast with L03 is deliberate. In L03 you saw what happens when you try to define game objects through inheritance chains. A `FlyingEnemySoldier` that is also `Armored` and also `Exploding` forced you to either copy-paste behavior or invent increasingly tortured parent classes. The hierarchy cracked under the weight of real variety. The component model dissolves that problem entirely: there is no hierarchy. There are only bricks, and whichever bricks you clip together are the object.

---

## What's Actually Happening

### The Entity Is Just an ID

In the component model's purest form, an entity is nothing more than a number. It has no position, no image, no health — none of that lives on the entity itself. The number is just a handle, like a row ID in a database table.

```
entity 42  →  []   (nothing attached yet)
entity 43  →  []
```

That might feel anticlimactic. Where is the game object? Nowhere, yet. The entity alone is empty. Its character emerges entirely from which components you attach.

### Components Hold the Actual Data and Behavior

A component is a self-contained package. It owns one slice of state and the code that operates on that slice. Nothing more, nothing less.

Here are four canonical components spelled out:

**Transform** — knows where this entity lives in the world.
```
Transform {
    position: Vector2   // x, y coordinates
    rotation: float     // angle in degrees or radians
    scale: Vector2      // width/height multiplier
}
```

**Sprite** — knows how to draw the entity.
```
Sprite {
    texture: Image      // the pixel art or texture asset
    width: int
    height: int
    visible: bool
}
```

**Health** — knows the entity's vitality.
```
Health {
    current: int
    maximum: int
    isAlive: bool       // derived: current > 0
}
```

**Movement** — knows how the entity moves each frame.
```
Movement {
    velocity: Vector2   // current speed + direction
    speed: float        // max movement speed
    friction: float     // how quickly velocity bleeds off
}
```

Each component is purposefully narrow. `Transform` does not know about health. `Health` does not know about sprites. The narrowness is the point: a component that does one thing can be reused everywhere that thing is needed, without dragging unrelated baggage along.

### The Entity Becomes a Bag

When you attach components to an entity, you get what the industry commonly calls a "bag of components." The entity's identity is now its component list:

```
entity 42:
    Transform  { position: (100, 200), rotation: 0, scale: (1,1) }
    Sprite     { texture: soldier_png, visible: true }
    Health     { current: 100, maximum: 100 }
    Movement   { velocity: (0,0), speed: 3.0, friction: 0.9 }

entity 43:
    Transform  { position: (400, 100), rotation: 0, scale: (2,2) }
    Sprite     { texture: tree_png, visible: true }
    (no Health, no Movement)
```

Entity 42 is a soldier: it can be seen, has hit points, and can move. Entity 43 is a tree: it can be seen but cannot be hurt or moved. The difference between them is purely which components you chose to attach.

### Attaching and Detaching at Runtime

One of the most powerful things the component model enables is adding or removing components while the game is running. An entity can start without a `Frozen` component, then gain one when a spell lands, causing the movement system to skip it, then lose it when the spell wears off — all without the entity class itself changing.

```
// Player casts freeze spell on entity 42
entity 42.attach( Frozen { duration: 3.0 } )

// Later, the spell expires
entity 42.detach( Frozen )
```

This is genuinely difficult in inheritance hierarchies. You cannot at runtime say "this object is now a FlyingObject" when it wasn't born one. With components, capability is just a component: snap it on, snap it off.

### Component Communication

Components on the same entity often need to know about each other. `Movement` needs `Transform` so it can update the position. `Sprite` might need `Transform` so it knows where to draw itself. How they communicate is a design choice, and it matters.

**Direct lookup (simple, common in Unity-style engines):**
The component reaches into the entity's component bag and asks for a sibling by type.

```
// Inside Movement's update function:
transform = entity.getComponent(Transform)
transform.position += velocity * deltaTime
```

This is easy to write but creates implicit coupling. `Movement` now assumes `Transform` will always be present. If it isn't, you have a runtime error.

**Events / messaging (looser coupling):**
Components communicate by firing events that other components can listen to. `Health` fires `OnDamageTaken`; a `HitFlash` component listens and briefly changes the sprite color. Neither component knows about the other directly.

**Shared data bus (ECS-style):**
In a full Entity-Component-System (ECS) architecture — which you'll meet later in this guide — components hold only data, and behavior lives in separate Systems that read and write components in bulk. Communication happens through the data itself, not through method calls.

For now, at the novice rung, the direct lookup approach is the clearest to reason about and is exactly how Unity's `GetComponent<T>()` works.

### Unity's GameObject and MonoBehaviour

Unity is the most widely encountered implementation of this model, so it is worth being precise about how it maps.

In Unity, the **entity** is a `GameObject`. Every `GameObject` has a unique instance ID managed internally by the engine. You rarely touch that ID directly; instead you hold a reference to the `GameObject` object.

The **components** are `MonoBehaviour` subclasses (plus built-in components like `Rigidbody`, `Collider`, `Renderer`). You write a component by extending `MonoBehaviour` and implementing lifecycle methods like `Start()` (called once when the object activates) and `Update()` (called every frame).

```csharp
// Unity C# — a simple Health component
public class Health : MonoBehaviour
{
    public int maxHealth = 100;
    private int currentHealth;

    void Start()
    {
        currentHealth = maxHealth;
    }

    public void TakeDamage(int amount)
    {
        currentHealth -= amount;
        if (currentHealth <= 0)
            Destroy(gameObject);
    }
}
```

You attach this to a `GameObject` in the editor by dragging the script onto the Inspector panel, or at runtime via `gameObject.AddComponent<Health>()`. You remove it with `Destroy(GetComponent<Health>())`. You find a sibling via `GetComponent<Movement>()`.

The Unity Editor surfaces this beautifully for designers: a `GameObject` in the Hierarchy is a row; its Inspector panel shows the stack of attached components as a vertical list of panels, each exposing its serialized fields. A designer can snap in or snap out components and tweak their values without touching code.

### Godot Nodes: A Closely Related Cousin

Godot's architecture uses **nodes** rather than a strict entity/component separation, but the spirit is the same. A scene is a tree of nodes; each node type carries its own data and behavior. A `CharacterBody2D` node handles physics-based movement; a `Sprite2D` child node handles rendering; an `AnimationPlayer` child handles animations.

You compose an object by assembling a subtree of nodes, where each node provides one capability. The root node is roughly the "entity" and its children are roughly the "components." The main practical difference is that Godot nodes form a tree (parent-child spatial relationships are built in), whereas in the pure entity-component model you attach components flatly to an entity. The scene graph that emerges from Godot's approach is exactly what L05 covers.

### Entity-Component vs. Full ECS

This lesson focuses on the **entity-component** (EC) pattern, which is the model Unity popularized and which you will encounter first in most game engines. It is worth naming the distinction now so you are not confused later.

In the **entity-component (EC)** model:
- An entity is a container object that holds component instances.
- Each component can have both data and behavior (methods, lifecycle callbacks).
- Communication is typically via direct method calls between components.
- Systems are not a formal concept; logic lives inside components.

In a full **entity-component-system (ECS)** architecture:
- An entity is only an ID (an integer).
- Components hold only data — no methods, no behavior.
- All behavior lives in **Systems**, which iterate over entities that possess a specific set of components and update them in bulk.
- This model is designed for cache efficiency and parallelism, and is what engines like Unity's DOTS, Flecs, and bevy use.

You are learning EC now. ECS builds on it — the component idea is the same; what changes is where the behavior lives and how the loop runs. This guide returns to that distinction in a later rung.

### Why This Model Is Designer-Friendly

The component model unlocks something that inheritance never could: designers can create new game objects without writing code. In Unity's editor, a non-programmer can:

1. Create a new empty `GameObject`.
2. Attach a `Sprite` component, drag in an asset.
3. Attach a `Rigidbody2D` — now it falls with gravity.
4. Attach a custom `PickupItem` component — now it disappears when touched.
5. Save as a prefab.

The whole workflow happens in the Inspector, clicking and configuring. The designer assembled behavior by choosing components, not by editing class files. This is a major reason Unity's model proved so popular for studios with mixed programmer/artist/designer teams: the assembly is visual, additive, and reversible.

---

## The Workflow (copy this)

This is the step-by-step procedure for building any entity in the component model. Follow this every time you compose a new game object.

**1. Define your entity container.**
Create a minimal entity type that holds an ID and a way to store components. In pseudocode:

```
class Entity:
    id: int
    components: Map<Type, Component>

    attach(component):
        components[component.type] = component
        component.owner = self

    detach(type):
        components.remove(type)

    get(type):
        return components[type]  // or null if absent
```

You do not subclass Entity. Every game object in your game uses the same `Entity` class.

**2. Define each component as a self-contained struct or class.**
Give it the data it needs and, if using the EC (not full ECS) pattern, the behavior methods that operate on that data.

```
class Transform extends Component:
    position: Vector2
    rotation: float
    scale: Vector2

class Sprite extends Component:
    texture: Image
    visible: bool

class Health extends Component:
    current: int
    maximum: int
    owner: Entity    // backref set by attach()

    takeDamage(amount):
        current -= amount

class Movement extends Component:
    velocity: Vector2
    speed: float

    update(deltaTime):
        transform = owner.get(Transform)
        if transform:
            transform.position += velocity * deltaTime
```

**3. Assemble your first game object by attaching components.**

```
soldier = Entity(id=1)
soldier.attach( Transform(position=(100,200), rotation=0, scale=(1,1)) )
soldier.attach( Sprite(texture=load("soldier.png"), visible=true) )
soldier.attach( Health(current=100, maximum=100) )
soldier.attach( Movement(velocity=(0,0), speed=3.0) )
```

**4. Assemble a second, different game object using the same component types.**

```
tree = Entity(id=2)
tree.attach( Transform(position=(400,100), rotation=0, scale=(2,2)) )
tree.attach( Sprite(texture=load("tree.png"), visible=true) )
// no Health — trees don't die
// no Movement — trees don't move
```

**5. Write the game loop to tick components.**
Each frame, iterate all entities and call update on whichever components need per-frame logic.

```
loop each frame:
    for entity in allEntities:
        if entity.has(Movement):
            entity.get(Movement).update(deltaTime)
        if entity.has(Sprite):
            entity.get(Sprite).draw()
```

**6. Test runtime attachment/detachment.**
Add a `Frozen` component to the soldier mid-game and verify that the movement update skips it:

```
Movement.update(deltaTime):
    if owner.has(Frozen):
        return   // frozen, skip movement
    transform = owner.get(Transform)
    transform.position += velocity * deltaTime
```

Then `soldier.attach(Frozen())`, run a few frames, then `soldier.detach(Frozen)` — movement resumes.

---

## Produce the Artifact

Your lesson handle is: **Build an entity that is just an ID plus a list of components (Transform, Sprite, Health, Movement), where each component holds its slice of data/behavior, and assemble two different game objects purely by choosing which components to attach.**

Work through this on paper, in a notebook, or in whatever language you are most comfortable with. The exact language does not matter; the structure does.

---

**Step 1: Sketch the Entity class.**

Draw or write a box labeled `Entity`. Inside it, put two fields: `id` (an integer) and `components` (a dictionary mapping component type to component instance). Add three methods in pseudocode: `attach`, `detach`, `get`. Do not add any game-specific fields like `position` or `health` directly to Entity. Those live in components.

---

**Step 2: Write each of the four components.**

For each of the four components, write a box containing:
- Its name
- Its data fields
- Any behavior methods (just the signature and one-line description is fine)

**Transform:** position (x,y), rotation, scale. No behavior — pure data.

**Sprite:** texture reference, visible flag. Behavior: `draw()` — sends the texture to the renderer at the position from Transform.

**Health:** current int, maximum int. Behavior: `takeDamage(int amount)` — subtracts from current; `isAlive()` — returns current > 0.

**Movement:** velocity (x,y), speed float. Behavior: `update(deltaTime)` — fetches Transform from owner and adds velocity to position.

---

**Step 3: Assemble the Soldier.**

On paper, draw an entity box labeled `Soldier` with `id = 1`. Below it, draw four connected component boxes: Transform, Sprite, Health, Movement. Fill in plausible values:

```
Soldier (id=1)
├── Transform  { position: (100, 200), rotation: 0.0, scale: (1.0, 1.0) }
├── Sprite     { texture: "soldier.png", visible: true }
├── Health     { current: 100, maximum: 100 }
└── Movement   { velocity: (0, 0), speed: 3.0 }
```

---

**Step 4: Assemble the Background Tree.**

Draw a second entity box labeled `Tree` with `id = 2`. Attach only Transform and Sprite. Deliberately leave out Health and Movement. Fill in values:

```
Tree (id=2)
├── Transform  { position: (400, 100), rotation: 0.0, scale: (2.0, 2.0) }
└── Sprite     { texture: "tree.png", visible: true }
```

---

**Step 5: Answer the check questions out loud or in writing.**

1. If you want the tree to be destructible in a future update, what do you do? (Attach a `Health` component. You do not change any existing class.)

2. What happens when Movement's `update` method calls `owner.get(Transform)` on the Tree entity, which has no Movement? (It never does — the game loop only calls Movement's update on entities that have a Movement component. The Tree has no Movement, so its update is never called.)

3. What would you change to make the Soldier invisible for two seconds after being hit? (Attach a temporary `InvisibilityEffect` component, or set `Sprite.visible = false` via the Health component's `takeDamage` method, then restore it after two seconds. You do not change the Soldier's class.)

If you can answer all three without hesitation, you have the artifact. If any question trips you up, re-read "What's Actually Happening" above and try again.

---

## Pitfalls

**1. Putting game-specific data directly on the Entity class.**

It is tempting to add `position`, `health`, or `sprite` as fields directly on your Entity class, especially when you are in a hurry. But then Entity is no longer a generic bag — it is a specific kind of game object with a fixed set of fields. You have reinvented the monolith.

*Fix:* Keep Entity's fields at exactly two: an ID and a component container. Everything else goes in a component. If you find yourself adding a field to Entity, ask: "Wouldn't this be a component?"

---

**2. Components that know too much about each other.**

A `Movement` component that imports and references a specific `AnimatedSprite` class to trigger animations is no longer reusable. It is coupled to that specific component type. You cannot use `Movement` in a context without `AnimatedSprite`.

*Fix:* Communicate through the entity's `get(Type)` lookup, not through direct imports. Better still, fire events: Movement finishes a step, fires `OnMoved`, and AnimatedSprite subscribes to that event. Neither component directly knows about the other.

---

**3. Giant "god components" that do too many things.**

A `PlayerController` component that handles input, physics, animation, sound, UI, and inventory simultaneously is not really a component — it is the entire player class stuffed into a MonoBehaviour. It is impossible to reuse any one piece without dragging the whole thing.

*Fix:* When a component's `update` method grows past roughly 50–80 lines, ask which responsibility could be extracted into a new, narrower component. Split `PlayerController` into `InputReader`, `MovementApplier`, `AnimationDriver`, `SoundEmitter`. Each can be reused independently.

---

**4. Forgetting that not every entity has every component.**

Code like this will crash at runtime:

```
for entity in allEntities:
    entity.get(Health).takeDamage(10)  // crash if entity has no Health
```

*Fix:* Always guard with a presence check before accessing a component:

```
for entity in allEntities:
    if entity.has(Health):
        entity.get(Health).takeDamage(10)
```

Or design your lookup to return null/None and handle the null case.

---

**5. Confusing Entity-Component with full ECS and expecting cache efficiency.**

The EC pattern as described here — where components have methods and call each other via `getComponent` — is not the cache-friendly data-oriented ECS. If you benchmark it and wonder why it's slow with 100,000 entities, it's because method dispatch and pointer-chasing across heap-allocated component objects is not what cache-efficient ECS solves. Those are different tools.

*Fix:* Know which model you are using. For most games, EC is perfectly fast and far easier to reason about. Reach for full ECS only when profiling reveals that entity processing is the actual bottleneck — which is rare outside of simulations and MMOs.

---

**6. Attaching multiple instances of the same component type without a clear plan.**

Can an entity have two `Health` components? Two `Transform` components? In some engines, yes; in others, no. In Unity, each component type is unique per GameObject unless explicitly allowed. Attaching two of the same can silently overwrite the first or create confusing multi-instance scenarios.

*Fix:* Define a clear policy upfront. The simplest: one instance per type per entity. If you need variation (two separate health bars, for instance), create distinct component types — `ShieldHealth` and `HullHealth` — rather than duplicating the same type.

---

## Terms Used

- **Entity** — A game object represented as a unique identifier (commonly an integer) plus a container for components. In the EC model, the entity may also be a lightweight class instance; in full ECS, it is only an integer.

- **Component** — A self-contained package of data and (in EC) behavior that represents one slice of an entity's identity. Examples: Transform, Sprite, Health, Movement. A component is not useful alone; it gains meaning when attached to an entity.

- **Transform** — The component that tracks an entity's position, rotation, and scale in world space. Almost every visible entity has one.

- **Sprite** — A component that stores a 2D texture and rendering parameters. Tells the renderer what image to draw and whether it is visible.

- **Health** — A component that tracks current and maximum hit points. May also handle death logic.

- **Movement** — A component that stores velocity and speed and applies them to the entity's Transform each frame.

- **Bag of components** — An informal but useful name for the entity-component pattern: an entity is literally a bag (container) of component instances snapped onto an ID.

- **Attach / Detach** — The operations of adding or removing a component from an entity at construction time or at runtime.

- **getComponent / has** — The operations that retrieve a component of a given type from an entity's bag, or check whether that component is present.

- **MonoBehaviour** — Unity's base class for user-written components. Provides lifecycle methods (Awake, Start, Update, OnDestroy) called by the engine. Every custom script in Unity that attaches to a GameObject extends MonoBehaviour.

- **GameObject** — Unity's name for the entity. A container that holds components. Every object in a Unity scene is a GameObject.

- **Prefab** — In Unity, a reusable saved configuration of a GameObject with a fixed set of attached components and their serialized values. Prefabs let designers stamp out many instances of the same assembled entity.

- **Node (Godot)** — Godot's equivalent of a component-bearing object. Nodes form a tree; a parent node and its children together compose what in the EC model would be an entity plus components.

- **Entity-Component (EC)** — The pattern taught in this lesson: entities are containers for component objects; components hold both data and behavior.

- **Entity-Component-System (ECS)** — An extension of the component idea where components hold only data and all behavior lives in separate Systems that process entities in bulk. Designed for data-oriented performance.

- **System** — (In ECS) A function or class that processes all entities possessing a specific set of components. Absent from the EC model; introduced properly in a later rung.

- **Runtime composition** — The ability to add or remove components from an entity while the game is running, changing the entity's behavior without modifying its class.

- **Inspector (Unity)** — The editor panel that displays an entity's attached components as a vertical stack of configurable panels. The primary designer-facing interface for assembling entities.

- **Coupling** — The degree to which one component directly depends on the specifics of another. Lower coupling means a component is more reusable. The EC pattern aims for low coupling between components.

---

## Going Deeper

**Before the next rung, practice these:**

1. **Implement the bag in code.** Pick any language you know and build a minimal `Entity` class with `attach`, `detach`, `get`, and `has` methods backed by a dictionary. Write `Transform`, `Sprite`, `Health`, and `Movement` as simple classes with data fields and one or two methods. Assemble a soldier and a tree and print their component lists.

2. **Add a Projectile entity.** A bullet needs `Transform` and `Movement` (it moves), a `Sprite` (it's visible), and a `Collider` (so it can hit things). It does not need `Health` (bullets don't have hit points). Assemble it from your existing component types. Notice that Movement is reused unchanged from the soldier — that reuse is the whole point.

3. **Add a runtime event.** When `Health.takeDamage()` is called, attach a `DamageFlash` component to the entity. In `DamageFlash.update(deltaTime)`, count down a timer; when it hits zero, detach itself. This simulates the common "flash red when hurt" pattern using pure composition.

4. **Open Unity or Godot (free).** Create an empty scene, add a `GameObject` (Unity) or a `Node2D` scene (Godot). Attach a Sprite component and a Rigidbody. Run the scene. Watch the object fall under gravity. Then disable the Rigidbody component mid-play and watch it stop falling. What you just did with a checkbox is exactly runtime detachment of a component.

5. **Read about the Composite pattern** in "Design Patterns" by the Gang of Four (or any good summary). Entity-component is a game-specific evolution of this structural pattern. Knowing the original helps you see what problems it was designed to solve.

---

The component model you have learned here is one half of a larger structure. You know that entities hold components, and that components can position objects in space via `Transform`. But game worlds are not flat lists of positioned objects. Objects exist in relation to each other — a sword is attached to a soldier's hand; a soldier stands on a moving platform; a camera follows a player. Positions ripple: when the platform moves, the soldier on it should move too; when the soldier moves, the sword moves with the hand.

This is the **scene graph**: a tree of spatial relationships that propagates transforms from parent to child. In L05 you will build on everything you now know about components — particularly `Transform` — and see how nesting transforms in a hierarchy makes the platform-soldier-sword chain work automatically, without anyone manually synchronizing positions. The scene graph is the component model's natural companion for organizing space.

Finish your artifact, run your code, answer the three check questions, and then move on.
