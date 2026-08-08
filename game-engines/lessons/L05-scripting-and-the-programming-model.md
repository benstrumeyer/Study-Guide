# L05 — Giving Objects Behavior: Three Programming Models

> **Scripts are the engine's nervous system**: every engine wires code to objects differently, and the shape of that wiring determines how you think about every behavior you ever build.

**Tier:** Intermediate  ·  **Lesson handle:** Conceptually attach a 'move when a key is pressed' behavior in each engine, naming the right base class or node and the correct lifecycle hook.

---

## Intuition

Imagine you are a theater director. You have a stage (the scene), props and actors (your objects), and a production bible (the engine runtime). When you want an actor to walk across the stage every time a spotlight hits them, you don't reach into the actor and rewire their neurons — you hand them a script that says "when the light hits you, walk left."

That script has a structure: there's a moment at the top of the show where the actor reads their blocking notes (initialization), a moment every few seconds where they check whether their cue has fired (the per-frame tick), and moments triggered by specific events (the spotlight). The game engine is the stage manager who calls out those cues on a reliable schedule.

Each of the three major engines hands actors scripts differently:

- **Unity** treats every script as a component you clip onto a game object, like a sticky note. The note has standard sections (Start, Update) that the engine reads at the right moment.
- **Unreal Engine** treats actors as typed entities in a class hierarchy, so the script *is* a class — either a C++ class or a Blueprint graph — and the engine calls virtual methods on it.
- **Godot** treats everything as a node in a tree, and you attach a script directly to a node; the script can override the node's built-in methods like `_ready` and `_process`.

Same concept, three different shapes. By the end of this lesson you will be able to map any behavior idea onto the right slot in any engine.

---

## What's Actually Happening

### The Game Loop: The Heartbeat Under Everything

Before comparing the three engines, you need to understand what they all share: the game loop. Every interactive game, at its lowest level, is doing roughly this, thousands of times per minute:

1. **Process input** — read what the player did since last time.
2. **Update the world** — run every script's per-frame logic, apply physics, move things.
3. **Render** — draw the current state to the screen.
4. **Repeat.**

This loop runs at whatever frame rate the hardware can sustain (or is capped to). When a script's "Update" or "_process" method is called, it is called once per iteration of this loop. That's the rhythm every script lives inside.

A secondary loop, the physics loop, often runs at a fixed rate (commonly 50 or 60 times per second regardless of frame rate) to keep physics simulation deterministic. This is why all three engines have a separate "physics update" hook in addition to the regular per-frame hook.

### Unity: Components and MonoBehaviour

Unity's fundamental design idea is the **Entity-Component** pattern, sometimes called **Entity-Component-System (ECS)** in its older sense (though Unity now has a separate, distinct ECS architecture in its DOTS stack — we'll use the classic component approach here, which is still the dominant mental model most Unity developers work with).

Every object in a Unity scene is a **GameObject**. A bare GameObject does nothing but exist at a position. Behavior is added by attaching **Components** — modular pieces that each handle one responsibility. The Rigidbody component makes the object obey physics. The AudioSource component lets it play sounds. The Collider component gives it a shape for collision detection.

Your custom logic lives in a component too, and specifically in a class that inherits from **MonoBehaviour**.

```csharp
// Unity — C#
using UnityEngine;

public class PlayerMover : MonoBehaviour
{
    public float speed = 5f;

    void Start()
    {
        // Called once, the frame this object becomes active.
        // Good for initialization: cache references, set starting state.
        Debug.Log("Player initialized");
    }

    void Update()
    {
        // Called once per frame.
        // Good for input, non-physics movement, UI updates.
        float horizontal = Input.GetAxis("Horizontal");
        float vertical   = Input.GetAxis("Vertical");

        Vector3 direction = new Vector3(horizontal, 0, vertical);
        transform.Translate(direction * speed * Time.deltaTime);
    }
}
```

`Time.deltaTime` is the number of seconds since the last frame. Multiplying movement by it makes speed frame-rate independent — the object travels the same world-space distance per second whether the game is running at 30 FPS or 144 FPS. Forgetting `deltaTime` is one of the most common beginner bugs.

**The full MonoBehaviour lifecycle** (most important ones):

| Method | When it fires |
|--------|--------------|
| `Awake()` | When the object is created/loaded, before Start, even if the component is disabled. Good for self-initialization. |
| `Start()` | First frame the component is active. Good for cross-reference setup (because all Awakes have already run). |
| `Update()` | Every frame, as fast as the hardware allows. |
| `FixedUpdate()` | Every physics step, at a fixed rate. Use this for Rigidbody-based movement. |
| `LateUpdate()` | After all Updates have run. Good for cameras that follow the player. |
| `OnEnable()` / `OnDisable()` | When the component is toggled. |
| `OnDestroy()` | When the object is removed. Good for cleanup. |

The key insight: **the order is Start → (Update every frame) → OnDestroy**. Awake fires even earlier, before Start, and FixedUpdate is interleaved with Update but on a different clock.

```mermaid
sequenceDiagram
    participant Engine
    participant Script as PlayerMover
    Engine->>Script: Awake()
    Engine->>Script: Start()
    loop Every frame
        Engine->>Script: Update(deltaTime)
    end
    Engine->>Script: OnDestroy()
```
*The engine drives lifecycle hooks in a fixed order, calling Update once per frame until the object is destroyed.*

To attach the `PlayerMover` to a character, you drag the script file onto the character's GameObject in the Inspector, or use "Add Component" and search for it. The Inspector then exposes any `public` field — like `speed` — as a tweakable slider, no recompile needed.

**MonoBehaviour's cost**: Unity's classic MonoBehaviour system has a non-trivial per-frame overhead when you have thousands of objects, because calling managed C# code from the native engine runtime involves marshaling. This is why Unity developed DOTS/Burst/ECS for performance-critical scenarios. For most games, with hundreds of active objects, MonoBehaviour is completely fine.

### Unreal Engine: Actors, Components, and Blueprints

Unreal's design is object-oriented in the classical C++ sense. Instead of attaching components to featureless containers, you subclass. The world is full of **Actors** — the base class for anything that can be placed in a level. Characters are `ACharacter` (which itself inherits from `APawn`, which inherits from `AActor`). Static props are `AStaticMeshActor`. You can also compose Actors using **components** (Unreal has components too, notably `UActorComponent` and `USceneComponent`), but the inheritance hierarchy is the first layer of differentiation.

The lifecycle hooks on Actors are virtual C++ methods (or their Blueprint equivalents):

| Method | When it fires |
|--------|--------------|
| `BeginPlay()` | When the Actor is spawned and the game starts (analogous to Unity's Start) |
| `Tick(float DeltaTime)` | Every frame (analogous to Unity's Update). Note: must be enabled — set `PrimaryActorTick.bCanEverTick = true` in the constructor |
| `EndPlay(...)` | When the Actor is removed from the world |

A minimal C++ Actor that moves on input:

```cpp
// Unreal Engine — C++ (illustrative; actual input setup uses the Input System)
#include "MyCharacter.h"
#include "GameFramework/Character.h"

AMyCharacter::AMyCharacter()
{
    PrimaryActorTick.bCanEverTick = true; // enable Tick
}

void AMyCharacter::BeginPlay()
{
    Super::BeginPlay(); // always call super in Unreal
}

void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // DeltaTime is already the seconds-per-frame, same idea as Unity's Time.deltaTime
    FVector movement = FVector(InputAxisHorizontal, 0.f, 0.f);
    AddActorWorldOffset(movement * Speed * DeltaTime);
}
```

In practice, Unreal's input system is richer than this — you bind axes and actions in the project settings or the Enhanced Input system, then bind callbacks — but the Tick method remains the right hook for per-frame logic.

**Blueprints: Visual Scripting as a First-Class Language**

Unreal's standout feature is its **Blueprint Visual Scripting** system. Blueprints are not a simplified toy — they are Unreal's primary scripting language for many studios, and everything C++ can do, Blueprints can do (the reverse is also mostly true, with minor performance and low-level access differences).

A Blueprint is a class, visually edited. Nodes represent function calls, events, and values, and they are connected by "execution wires" (white lines showing control flow) and "data wires" (colored lines showing data flow). The same `BeginPlay` event is available as a red event node in the Blueprint graph.

The equivalent of the C++ Tick in a Blueprint:

1. Add an Event Tick node (fires every frame).
2. Connect it to a Get Actor Location node.
3. Add a Make Vector node, feed it from Get Input Axis.
4. Multiply it by DeltaSeconds (available from the Event Tick node) and by speed.
5. Feed the result into a Set Actor Location node.

This is the same logic, expressed as a graph instead of text. Blueprints compile to bytecode that the Unreal runtime executes. They are slower than compiled C++ — roughly 5–10x in tight loops in the worst case — but that gap rarely matters for game logic. Where it matters is in tight inner loops (thousands of enemies each running complex per-frame Blueprints). The common architecture at studios is: core systems and performance-critical math in C++, gameplay logic and designer-facing behavior in Blueprints.

Unreal can also natively use C++ and Blueprint in combination: a C++ class exposes functions and properties marked `UFUNCTION(BlueprintCallable)` or `UPROPERTY(EditAnywhere)`, and a Blueprint subclasses that C++ class to get those hooks graphically. This hybrid is the industry norm for larger Unreal projects.

### Godot: Node-Attached Scripts

Godot's mental model is a **tree of Nodes**. Every scene is a tree. Nodes have types (Sprite2D, RigidBody3D, CharacterBody3D, AudioStreamPlayer, etc.) that define what they do. A Node3D is a 3D transform. A MeshInstance3D renders a mesh. A CollisionShape3D defines a physics boundary.

You add behavior by attaching a **script** to any node. The script can override the node's virtual methods. Godot's primary scripting language is **GDScript**, a Python-inspired language that is:

- Dynamically typed by default (though optional type annotations are available and encouraged for performance and IDE help)
- Tightly integrated with the engine API — no import statements needed to use engine types
- Interpreted (converted to bytecode by the Godot runtime)

Godot also supports C# as a first-class language (requires the .NET build of Godot), and community bindings exist for C++ (GDExtension, the successor to GDNative) and Rust. For most use cases, GDScript is the idiomatic choice.

A GDScript attached to a `CharacterBody3D` that moves on input:

```gdscript
# Godot 4 — GDScript
extends CharacterBody3D

const SPEED = 5.0

func _ready():
    # Called once when this node enters the scene tree.
    # Equivalent to Unity's Start / Unreal's BeginPlay.
    print("Player ready")

func _process(delta):
    # Called every frame. delta is seconds since last frame.
    # Equivalent to Unity's Update / Unreal's Tick.
    var direction = Vector3.ZERO
    direction.x = Input.get_axis("ui_left", "ui_right")
    direction.z = Input.get_axis("ui_up", "ui_down")

    velocity = direction * SPEED
    move_and_slide()  # CharacterBody3D built-in: handles collision, moves the body
```

Notice `extends CharacterBody3D` at the top — this is how you declare what type of node the script is for. The script doesn't inherit from a generic "scriptable thing" base class like MonoBehaviour; it inherits from the specific node type, so it gets all that node type's methods directly.

**The Godot 4 lifecycle** (most important):

| Method | When it fires |
|--------|--------------|
| `_init()` | When the script object is constructed (before entering the scene tree) |
| `_ready()` | When the node (and all its children) have entered the scene tree |
| `_process(delta)` | Every frame. Avoid heavy work here. |
| `_physics_process(delta)` | Every physics step, at a fixed rate (default 60 Hz). Use for physics-based movement. |
| `_input(event)` | When any input event occurs (key, mouse, gamepad) |
| `_notification(what)` | Low-level lifecycle events (pausing, focus, etc.) |

Godot also has **VisualScript**, a Blueprint-like node graph, but it was removed in Godot 4 — the developers concluded that GDScript was approachable enough that visual scripting offered little benefit and added maintenance burden. If you want node-graph scripting in Godot, the community has third-party addons that replicate it, but it is no longer official.

### The Three Models Side by Side

| | Unity | Unreal | Godot |
|---|---|---|---|
| **Primary language** | C# | C++ and/or Blueprint | GDScript (also C#) |
| **Object container** | GameObject | Actor (AActor subclass) | Node (scene tree) |
| **Behavior attachment** | MonoBehaviour component | C++ class body or Blueprint class | Script attached to node |
| **Init hook** | `Start()` | `BeginPlay()` | `_ready()` |
| **Per-frame hook** | `Update()` | `Tick(float DeltaTime)` | `_process(delta)` |
| **Physics hook** | `FixedUpdate()` | Physics-specific overrides / substepping | `_physics_process(delta)` |
| **Visual scripting** | Bolt/Visual Scripting (add-on, in-box since Unity 2021) | Blueprint (first-class, fully featured) | Removed in Godot 4 |
| **Frame-rate independence** | Multiply by `Time.deltaTime` | Multiply by `DeltaTime` parameter | Multiply by `delta` parameter |

Frame-rate independence deserves emphasis because it trips up every beginner in every engine. If you write `transform.position.x += 0.1` in Unity's Update, the object will move twice as fast on a 60 FPS machine as on a 30 FPS machine. Always multiply continuous movement by the delta time.

### Visual Scripting vs Text Scripting: An Honest Comparison

**Where visual scripting shines:**
- **Designers and artists** can write gameplay logic without learning a programming language. This is Blueprints' primary value proposition at game studios — a designer can prototype a boss attack pattern without a programmer's help.
- **Visualizing flow**: for event-driven logic with many branches, seeing the graph can be clearer than reading nested if-statements.
- **Rapid prototyping**: drag a node, connect a wire, hit Play. No compile step (Blueprints "compile" fast, GDScript has no compile step at all).
- **Debugging**: Unreal's Blueprint debugger lets you watch data flowing through wires in real time.

**Where visual scripting struggles:**
- **Text is faster for experienced programmers.** Connecting 20 nodes to express what is one line of C# is slower to build and slower to read.
- **Version control is painful.** Blueprint files are binary (though Unreal has a text format option). Merging two designers' changes to the same Blueprint graph is notoriously difficult.
- **Reuse and abstraction**: code refactoring (extract function, rename symbol, etc.) is vastly more mature in text-based IDEs than in visual editors.
- **Performance at scale**: visual languages compile to interpreted bytecode, not native code. For inner loops, C++ or C# wins decisively.

The pragmatic answer most studios land on: text-based language for systems, algorithms, and anything performance-sensitive; visual scripting for the outer layer where designers need to wire things together.

### C# vs C++ vs GDScript: The Language Tradeoffs

**C# (Unity, Godot with .NET build)**
- Managed language with garbage collection. Most of the time, GC pauses are imperceptible; for frame-critical code you can pre-allocate and use `struct` to avoid heap allocations.
- Excellent tooling: Visual Studio and Rider have mature debuggers, autocomplete, and refactoring tools.
- Large ecosystem: any NuGet package that doesn't depend on platform-specific native code can be used.
- Learning curve: moderate. If you know JavaScript or Java, C# syntax is familiar.

**C++ (Unreal)**
- No garbage collection — memory is managed explicitly (with smart pointers and Unreal's own `TSharedPtr` / `UObject` garbage collector for engine objects). This gives predictable performance but requires more discipline.
- Fastest runtime performance of the three options. Real-time physics engines, rendering pipelines, and audio systems are written in C++ for a reason.
- Slowest iteration: changes require a compile step, which on large projects can take seconds to minutes (though Unreal's Hot Reload and Live Coding help considerably).
- Steep learning curve. If you're new to C++, start with Blueprint and add C++ incrementally.

**GDScript (Godot)**
- Purpose-built for Godot. Very readable, Python-like syntax. Every engine API is available without imports.
- Interpreted, so slower than compiled languages for tight loops, but for game logic (which is not a tight loop — it's a handful of objects running Update once per frame), this rarely matters.
- Fastest iteration of all three: save the file, switch to the game window, and changes are live. No compile step.
- Smallest ecosystem: GDScript libraries exist only in the Godot world. But GDScript is not meant to be a general-purpose language — Godot provides all the engine building blocks, and you wire them in GDScript.

**The practical hierarchy**: for getting a game made quickly, GDScript wins on iteration speed; for a large team with designers needing autonomy, Blueprint wins on accessibility; for maximum control and performance, C++ wins. Unity's C# sits between GDScript and C++ — compiled but managed, with excellent tooling and a huge ecosystem.

---

## The Workflow (copy this)

Here is a concrete procedure for attaching new behavior to an object in each engine. Do this for any new behavior you want to prototype.

### Unity
1. In the Project window, right-click → Create → C# Script. Name it after what it does (`PlayerMover`, not `Script1`).
2. Double-click to open in your IDE. The class already extends `MonoBehaviour` with empty `Start` and `Update` methods.
3. Inside `Update()`, use `Input.GetAxis("Horizontal")` and `Input.GetAxis("Vertical")` to read movement intent.
4. Multiply by `Time.deltaTime` and a speed float. Apply via `transform.Translate(direction * speed * Time.deltaTime)`.
5. In the scene, select the GameObject you want to move. In the Inspector, click "Add Component" and search for your script name.
6. Hit Play. Tweak `speed` in the Inspector without stopping play mode.

### Unreal Engine (Blueprint path)
1. In the Content Browser, right-click → Blueprint Class. Choose a parent class: `Character` for a player character, `Actor` for a generic object.
2. Open the Blueprint. Go to the Event Graph tab.
3. Right-click in the graph to add an "Event Tick" node (fires every frame).
4. Add a "Get Input Axis Value" node for the horizontal axis (set the Axis Name to match your project's input bindings — check Project Settings → Input → Axis Mappings).
5. Add a "Make Vector" node, feed the axis value into the X component.
6. Multiply the vector by DeltaSeconds (from the Tick node) and by a speed float constant.
7. Feed into "Add Actor World Offset".
8. Compile (the toolbar button), save, drag the Blueprint into the level, hit Play.

### Godot 4 (GDScript path)
1. In the scene tree, add a `CharacterBody3D` node (for a physics-driven character) or a `Node3D` (for simpler transform-based movement).
2. With the node selected, click the script icon (or press Ctrl+Shift+S to attach a script). Godot creates a `.gd` file.
3. Add `extends CharacterBody3D` at the top (or the correct type).
4. Implement `_physics_process(delta)` for physics movement: read `Input.get_axis("ui_left", "ui_right")`, build a velocity vector, call `move_and_slide()`.
5. Hit Play (F5). Edits to the script are live immediately — save the file while the game is running, and Godot's hot-reload picks up changes.

---

## Produce the Artifact

The lesson handle for this rung is: **conceptually attach a 'move when a key is pressed' behavior in each engine, naming the right base class or node and the correct lifecycle hook.**

Answer the following without looking. If you can answer all three clearly, you own Rung 5.

**Unity:**
> "I create a C# class that extends [what?]. I poll for keyboard input inside [which method?], multiply by [what variable?] to stay frame-rate independent, and apply it via [which transform method or property?]. I attach it to the character by [doing what in the Inspector?]."

Expected answers: `MonoBehaviour` · `Update()` · `Time.deltaTime` · `transform.Translate` or `transform.position +=` · "Add Component in the Inspector"

**Unreal Engine (Blueprint):**
> "I add an [which event node?] to the Event Graph. This node provides a [what parameter?] that I must multiply by to stay frame-rate independent. I read the player's horizontal input using a [what node?] and feed the result into [what movement node?]. The Blueprint class's parent is typically [what class?] for a player character."

Expected answers: `Event Tick` · `DeltaSeconds` · `Get Input Axis Value` · `Add Actor World Offset` (or `Add Movement Input` for a Character) · `Character`

**Godot 4:**
> "I attach a GDScript to a [what node type?] and write `extends [what?]` at the top. For physics-based movement I override [which method?] rather than `_process`, because it runs at a fixed rate. I read directional input with [what function?] and apply movement with [what built-in method?]."

Expected answers: `CharacterBody3D` · `extends CharacterBody3D` · `_physics_process(delta)` · `Input.get_axis(...)` · `move_and_slide()`

If any answers felt shaky, re-read the corresponding section and come back to this check.

---

## Pitfalls

**1. Moving in Update without multiplying by delta time.**
Your character moves twice as fast at 120 FPS as at 60 FPS. Every player on a different machine gets a different game.
*Fix:* Always multiply continuous movement by `Time.deltaTime` (Unity), `DeltaTime` (Unreal), or `delta` (Godot). The only exception is physics-based movement applied in `FixedUpdate` / `_physics_process`, which already runs at a fixed rate.

**2. Putting expensive operations (raycasts, FindObjectOfType, GetComponent) inside Update.**
These run every frame — potentially thousands of times per second. `GetComponent<T>()` in Unity is not free. `FindObjectOfType<T>()` is particularly slow (scans every object in the scene).
*Fix:* Cache references in `Start()` / `_ready()` / `BeginPlay()`. Call expensive lookups once at init, store the result in a field.

**3. Forgetting `Super::BeginPlay()` (or `Super::Tick()`) in Unreal C++.**
Unreal's parent classes do critical engine work in these methods. Skipping the super call breaks things subtly — components don't initialize, networking doesn't work, etc.
*Fix:* Always start Unreal lifecycle overrides with `Super::MethodName(...)` unless you have a deliberate reason not to.

**4. Trying to use `Start()` to reference a sibling component that hasn't called its own `Awake()` yet.**
Unity calls all `Awake()` methods before any `Start()` method, but the order of `Awake()` calls across different objects is not guaranteed.
*Fix:* Use `Awake()` for self-initialization only. Use `Start()` for anything that refers to other objects, since by that time all Awakes have finished.

**5. Forgetting `PrimaryActorTick.bCanEverTick = true` in Unreal C++.**
By default, custom Actors have ticking disabled to save performance. Your `Tick()` override silently never fires.
*Fix:* In the Actor's constructor: `PrimaryActorTick.bCanEverTick = true;`

**6. Using `_process` instead of `_physics_process` for physics-based movement in Godot.**
If you apply velocity or call `move_and_slide()` inside `_process`, you're doing it at a variable rate out of sync with the physics engine. Collisions will feel jittery or incorrect.
*Fix:* Physics movement always goes in `_physics_process(delta)`. Non-physics animation or UI updates go in `_process(delta)`.

**7. Overcomplicating a script by making it do too many things.**
A script named `PlayerController` that handles input, health, inventory, sound, camera, and spawn logic is a maintenance nightmare. Any bug could be anywhere. Any change breaks something elsewhere.
*Fix:* One script, one responsibility. Split behavior into focused components/scripts and let them communicate via events or direct references. This applies equally in all three engines.

**8. Ignoring the visual scripting option when working with Unreal (or underestimating it).**
Programmers often dismiss Blueprints as "not real code." But Blueprint logic that runs at game-logic frequency (not in tight per-frame inner loops) has acceptable performance, and the visual debugger is genuinely useful.
*Fix:* Use Blueprint for game logic and state machines. Drop to C++ when profiling reveals that a Blueprint function is measurably slow.

---

## Terms Used

- **Game loop**: The central engine loop that repeatedly processes input, updates the world, and renders. Every per-frame script hook is called inside this loop.
- **MonoBehaviour**: Unity's base class for component scripts. Provides lifecycle callbacks and access to the engine API.
- **Component (Unity)**: A modular piece of behavior attached to a GameObject. A single object can have many components, each responsible for one thing.
- **GameObject**: Unity's featureless container. By itself, it does nothing; its components give it identity and behavior.
- **Start()**: Unity lifecycle callback, called once on the first active frame. Used for initialization after all Awakes have run.
- **Awake()**: Unity lifecycle callback, called when the object is created, even if the component is disabled. Used for self-initialization.
- **Update()**: Unity's per-frame callback. Called as fast as the hardware allows.
- **FixedUpdate()**: Unity's fixed-rate callback, synchronized with the physics engine. Use for Rigidbody interactions.
- **Time.deltaTime**: Unity's seconds-since-last-frame value. Multiply movement by this for frame-rate independence.
- **Actor**: Unreal's base class for world objects (AActor). Anything placed in a level is an Actor or subclass thereof.
- **BeginPlay()**: Unreal's equivalent of Unity's Start. Called when the actor starts playing.
- **Tick(float DeltaTime)**: Unreal's per-frame callback. DeltaTime is the seconds-since-last-frame, the equivalent of Unity's Time.deltaTime.
- **Blueprint**: Unreal's visual scripting system. A Blueprint is a class, visually represented as a graph of connected nodes. Fully featured — not a simplified subset.
- **UFUNCTION / UPROPERTY**: Unreal C++ macros that expose functions and variables to the Blueprint system, the editor Inspector, and the networking layer.
- **Node (Godot)**: Godot's fundamental building block. The scene is a tree of nodes, each with a specific type (CharacterBody3D, Sprite2D, etc.).
- **extends**: GDScript keyword declaring which node type a script belongs to. The script gains all the methods of that type.
- **_ready()**: Godot's init callback, called once when the node (and all its children) enter the scene tree. Equivalent to Unity's Start.
- **_process(delta)**: Godot's per-frame callback. delta is seconds since last frame.
- **_physics_process(delta)**: Godot's fixed-rate physics callback. Use for any movement that interacts with the physics engine.
- **move_and_slide()**: A CharacterBody3D method in Godot that applies the node's `velocity` vector, handles collision response, and slides along surfaces.
- **GDScript**: Godot's primary scripting language. Python-inspired, dynamically typed with optional annotations, interpreted.
- **Delta time**: The number of seconds elapsed since the last frame. Multiplying movement by delta time makes it frame-rate independent. Called Time.deltaTime (Unity), DeltaTime (Unreal), or delta (Godot).
- **Frame-rate independence**: The property of movement or animation that looks the same regardless of whether the game runs at 30, 60, or 144 frames per second.
- **Hot reload / Live Coding**: Engine features that allow code changes to take effect without a full restart. Godot's is the fastest (script changes are nearly instant); Unreal's Live Coding and Unity's domain reload are slower.
- **Entity-Component pattern**: A design pattern where game objects (entities) are inert containers, and behavior is composed from modular pieces (components). Contrasted with deep class inheritance.
- **Lifecycle callback**: A method that the engine calls at a specific moment in an object's existence (creation, per-frame, destruction). Also called a lifecycle hook or lifecycle method.

---

## Going Deeper

**Before moving to the next rung**, practice these:

1. **In Unity**: Create a project with a Cube, attach a script, and make it move with WASD using `Input.GetAxis`. Then add a second script to the same GameObject that makes it rotate. Observe that two MonoBehaviours coexist cleanly on one object — this is the component model working as intended.

2. **In Godot 4** (free download, small): Create a CharacterBody3D scene, attach a GDScript, implement `_physics_process` with `move_and_slide()`. Add a `StaticBody3D` as a floor with a `CollisionShape3D`. Notice how `move_and_slide()` handles the floor without you writing collision code.

3. **Understand why `Start` vs `Awake` matters in Unity**: Create two MonoBehaviours. In one's `Awake()`, set a public value. In the other's `Start()`, read it. Confirm the value is already set. Then try the reverse (read in Awake, set in Start) and observe the bug.

4. **Read about Unreal's Enhanced Input system** (the current recommended input approach as of Unreal 5.x): it's more powerful than raw axis polling and introduces concepts like Input Actions and Input Mapping Contexts that you'll encounter in any modern Unreal project.

5. **Explore GDScript type annotations**: try adding `: float` to variable declarations in Godot and `: Vector3` to function parameters. Notice how the IDE autocomplete improves. Optional types are a significant quality-of-life upgrade over fully dynamic code.

---

The scripting model is the single most important thing to internalize in any engine, because everything else is built on top of it. Once you can reliably attach behavior to objects, control when that behavior runs, and keep frame-rate independence correct, you can build almost anything — it's just a question of what logic you put inside those hooks.

What happens to the behavior you've scripted when it needs to play a sound, show a visual effect, or move a mesh that doesn't exist yet in your scene? Those things have to come from somewhere. The engine doesn't invent assets at runtime — it loads them. Understanding how that loading works, what file formats the engine accepts, how assets are processed at import time, and how to get them from your hard drive into a running game is the domain of the next rung: **the Asset Pipeline**. The scripting hooks you now own are the demand side; the asset pipeline is the supply side that feeds them.
