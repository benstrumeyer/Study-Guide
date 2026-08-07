     # L09 — Architecture That Survives Past the Prototype

> **The prototype trap**: Every game starts as one big file — and the best ones stay playable because someone decided, at exactly the right moment, to stop adding features and start paying the structural debt.

**Tier:** Expert  ·  **Lesson handle:** Refactor a growing prototype into discrete scenes with a clean state transition, an entity model using composition (or ECS), and a working save/load — then pool a frequently spawned object.

---

## Intuition

Imagine you are a stage manager for a theatre company. Your job is not to act — it is to make sure the right actors are on stage at the right time, the props are ready, the lights hit the correct marks, and when the curtain falls on Act 1 the crew can strike the set and rebuild Act 2 in sixty seconds flat without the audience hearing a crash.

A game is the same operation, running at sixty frames per second.

Your "scenes" are the acts. Your "state machine" is the stage manager's clipboard. Your entities are the actors. Your components are their individual skills — one actor can fence, another can sing; you cast by attaching skills, not by hiring a new person for every possible combination. Your event system is the intercom that lets the lighting booth change a color without the stage manager having to personally walk over and twist every knob. Your save/load system is the prompt script: a complete written record of exactly where everyone stands so you can freeze the show, go home, and pick up tomorrow at the exact same line.

And your object pool? That is the props table in the wings: a row of swords that the fight coordinator grabs before the duel and puts back after. You do not forge a new sword for every parry; you reuse the ones already made.

Good architecture is not academic. It is the difference between adding a new feature in an afternoon and spending three days untangling spaghetti to find out why the health bar breaks when you open the pause menu.

---

## What's Actually Happening

### The Problem With One Giant Update Loop

When you first build a game, everything lives in one place. There is a global `update()` and `draw()`. The player, the UI, the menu, the pause logic — they all share the same variables. It works beautifully until it does not.

The moment you try to add a "Game Over" screen, you discover that your player is still moving underneath it. The moment you try to add a main menu, you realise your game music starts immediately because there is no concept of "not being in the gameplay scene yet." The moment you try to serialize the game state for a save file, you discover that "the game state" is spread across forty different variables with no clear boundary.

These are not beginner mistakes. They are the natural consequence of building fast, which is exactly what you should do in a prototype. The skill at this rung is recognising when the prototype has earned a real structure — and then applying that structure without rewriting everything from scratch.

### Scenes and the Scene Stack

A **scene** (sometimes called a **screen** or **state**) is a self-contained unit of the game. The main menu is a scene. The gameplay level is a scene. The pause menu is a scene. Each scene owns its own `enter()`, `update()`, `draw()`, and `exit()` lifecycle, and knows nothing about the internals of other scenes.

A **scene stack** is slightly more powerful than a simple scene switcher. Instead of replacing the current scene when you push a new one, you push the new scene on top of a stack. The pause menu sits on top of the gameplay scene. The pause menu gets input; the gameplay scene beneath it does not. When you pop the pause menu, the gameplay scene resumes exactly where it left off because it was never torn down. A stack-based system handles menus, pause screens, and modal dialogs almost for free.

The core interface looks like this in pseudocode:

```
SceneManager:
  stack: [Scene]

  push(scene):
    stack.top().pause()   // optional — freeze input on the covered scene
    stack.push(scene)
    scene.enter()

  pop():
    scene = stack.pop()
    scene.exit()
    stack.top().resume()  // optional

  replace(scene):
    pop()
    push(scene)

  update(dt):
    stack.top().update(dt)

  draw():
    // Optionally draw all transparent scenes (e.g., pause over gameplay)
    for scene in stack:
      scene.draw()
```

The `replace` operation is what you use for level-to-level transitions: you do not want the previous level sitting underneath the new one. The `push/pop` pair is what you use for menus layered on top of gameplay.

```mermaid
stateDiagram-v2
    [*] --> MainMenu
    MainMenu --> Gameplay : replace() on New Game
    Gameplay --> GameOver : replace() on player death
    GameOver --> MainMenu : replace() on Main Menu button
    Gameplay --> Paused : push() on Pause
    Paused --> Gameplay : pop() on Resume
```

**`replace()` tears down and swaps the scene outright; `push()`/`pop()` layer a scene like Pause on top without ever destroying what's underneath.**

In Godot, this concept maps directly to the SceneTree: you can change scenes with `get_tree().change_scene_to_file()` for full replacement, or instantiate subscenes and add them as children for overlay-style layering. In Unity, you use `SceneManager.LoadScene()` with `LoadSceneMode.Single` (replace) or `Additive` (stack). In a framework like Phaser or pygame, you often implement this yourself with a simple list.

The key discipline is this: **scenes do not reach into each other.** If the gameplay scene needs to tell the HUD scene that the player's health changed, it does so through an event — not by holding a direct reference to the HUD object and mutating it.

### The Game State Machine

Scenes handle coarse-grained transitions (main menu → gameplay → game over). Within gameplay, you often need finer-grained state management for individual entities: an enemy that can be Patrolling, Alerted, Chasing, or Dead. This is the domain of the **finite state machine** (FSM).

An FSM defines a fixed set of states, the conditions that trigger transitions between them, and what code runs when entering, updating, or exiting each state. The discipline it enforces is enormous: you can never be in two states simultaneously (unless you use a hierarchical FSM, which is a deliberate design choice), and every transition is explicit and traceable.

A simple FSM for an enemy:

```
EnemyFSM:
  state = PATROL

  update(dt):
    match state:
      PATROL:
        move_along_path(dt)
        if player_in_range(alert_radius):
          transition(ALERT)
      ALERT:
        stop()
        play_animation("look_around")
        alert_timer -= dt
        if player_visible():
          transition(CHASE)
        if alert_timer <= 0:
          transition(PATROL)
      CHASE:
        move_toward(player)
        if player_out_of_range(chase_radius):
          transition(PATROL)
      DEAD:
        // nothing

  transition(new_state):
    exit_state(state)
    state = new_state
    enter_state(state)
```

```mermaid
stateDiagram-v2
    [*] --> PATROL
    PATROL --> ALERT : player_in_range(alert_radius)
    ALERT --> CHASE : player_visible()
    ALERT --> PATROL : alert_timer <= 0
    CHASE --> PATROL : player_out_of_range(chase_radius)
    PATROL --> DEAD
    ALERT --> DEAD
    CHASE --> DEAD
```

**An enemy is in exactly one named state at a time, and every transition is an explicit, traceable edge — not an implicit combination of boolean flags that can drift out of sync.**

The alternative to an explicit FSM is a pile of boolean flags: `is_alerted`, `is_chasing`, `is_dead`. This looks simpler at first and becomes unmaintainable fast, because two flags can be `true` simultaneously in impossible ways, and the logic to prevent that scatters throughout your codebase.

At a staff engineering level, you need to know when FSMs break down: they become unwieldy when the number of states or transitions explodes. That is when you reach for a Behavior Tree (common in action games with complex AI) or a pushdown automaton (a stack-based FSM where a state can "return" to the previous one — useful for interruptions and sub-behaviors).

### OOP / Inheritance vs. Composition vs. ECS

This is one of the most important architectural decisions you will make, and it is worth taking the time to feel the tradeoffs in your hands.

**Inheritance hierarchies** are where most game programmers start, because they feel natural. `GameObject` → `Actor` → `Character` → `Enemy` → `Boss`. The problem is that game entities have wildly varying combinations of capabilities. You end up wanting a `FlyingShootingEnemy` and a `GroundShootingEnemy` and a `FlyingMeleeEnemy`, and a rigid inheritance tree forces you to either duplicate code or create strange base classes that are partly relevant to half their children. This is the "diamond problem," and game code is especially prone to it.

**Composition** solves this by making an entity a container of components rather than a subclass of a hierarchy. Instead of an enemy *being* a `Shooter`, the enemy entity *has* a `ShootingComponent`. You compose behavior by attaching components, and you can mix and match freely. A flying, shooting enemy gets a `MovementComponent` configured for flight, a `ShootingComponent`, a `HealthComponent`, and a `SpriteComponent`. A ground, melee enemy gets a different `MovementComponent`, a `MeleeComponent`, and the same `HealthComponent` and `SpriteComponent`.

```mermaid
classDiagram
    class Enemy {
      +MovementComponent movement
      +ShootingComponent shooting
      +HealthComponent health
      +SpriteComponent sprite
    }
    class MovementComponent
    class ShootingComponent
    class HealthComponent
    class SpriteComponent
    Enemy *-- MovementComponent
    Enemy *-- ShootingComponent
    Enemy *-- HealthComponent
    Enemy *-- SpriteComponent
```

**An entity is a container of interchangeable components, not a slot in a rigid inheritance tree — swap or add capabilities without duplicating code across parallel subclasses.**

Unity's `MonoBehaviour` system is the most widely seen implementation of composition in game development. Every script you attach to a GameObject is a component. Godot's node system is structurally similar. The component fetches sibling components it needs via something like `GetComponent<Health>()`.

**ECS (Entity-Component-System)** is a more radical and performance-oriented form of composition. In a classical component model, components still hold behavior — a `PhysicsComponent` has an `update()` method. In ECS:
- **Entities** are just IDs, pure integers with no data or behavior of their own.
- **Components** are pure data structs with no methods: `Position { x, y }`, `Velocity { dx, dy }`, `Health { current, max }`.
- **Systems** are functions that iterate over all entities that have a specific set of components and process them.

A `MovementSystem` queries for every entity that has both a `Position` and a `Velocity`, and applies `position += velocity * dt`. That is the entire movement system. Nothing else touches those components for that frame step.

The power of ECS is not just architectural cleanliness — it is cache performance. Because all `Position` structs are stored contiguously in memory (in an array, not scattered across the heap), the CPU can fetch and process them in tight loops with excellent cache coherence. For games with tens of thousands of entities (bullets, particles, enemies in a bullet hell), this matters enormously.

ECS is dominant in high-performance game development. Unity's DOTS stack is a production ECS. Bevy (Rust) is built on ECS from the ground up. Flecs is a widely used standalone ECS library in C/C++. For a small indie game with hundreds of entities, classical composition is almost always the right call — it is simpler to reason about and debug. For a bullet-hell or city-simulation with massive entity counts, ECS is the right architectural foundation.

The honest answer is: **start with composition, graduate to ECS when you hit a performance wall that profiling confirms is entity iteration, and never use deep inheritance hierarchies.**

### Event and Message Systems

One of the stealthiest sources of coupling in game code is direct method calls across system boundaries. The HUD calls `player.get_health()` every frame. The door subscribes to the `enemy.on_death` by holding a reference to that specific enemy. The music system needs to know when you pick up a power-up, so it imports the power-up module.

These direct references seem harmless one at a time. Collectively they create a web that makes every change painful: you cannot touch the Player class without worrying about what the HUD will break, and you cannot test any system in isolation.

An **event system** (also called a **message bus**, **signal bus**, or **observer pattern**) decouples producers from consumers. The player does not know who cares about its health. It simply emits: `events.emit("player_health_changed", { current: 40, max: 100 })`. Any system anywhere can subscribe to `"player_health_changed"` without the player knowing it exists.

```
EventBus:
  subscribers: Map<EventName, [Callback]>

  subscribe(event_name, callback):
    subscribers[event_name].append(callback)

  unsubscribe(event_name, callback):
    subscribers[event_name].remove(callback)

  emit(event_name, data):
    for callback in subscribers[event_name]:
      callback(data)
```

Godot implements this natively as **Signals** — a first-class language feature. Unity has UnityEvents and the newer (and more performant) `EventSystem` in its UI framework; many Unity projects implement their own ScriptableObject-based event channels. Phaser has a built-in event emitter on every object.

The discipline that comes with an event system: **unsubscribe on cleanup.** The most common event-system bug is a destroyed object's callback still firing because nobody removed the subscription. Always pair `subscribe` in `enter()` with `unsubscribe` in `exit()`.

The second discipline: **do not make everything an event.** Direct method calls are fine for tight, stable relationships (the physics engine telling a rigid body to update). Events are for loose relationships where the producer should not know about its consumers. Use events to cross architectural boundaries; use direct calls within them.

### Data-Driven Design and External Configuration

Hard-coded constants are the enemy of iteration. If the enemy's speed is `3.5` buried in a constructor, tuning it means recompiling. If it lives in a JSON or TOML config file that the game reads at load time, a designer can tune it without touching code — and you can hot-reload it mid-session.

Data-driven design means separating the *definition* of a thing from the *behavior* of the thing. The behavior (the code that moves an enemy) is in source. The definition (how fast, how much health, which sprite, which drop table) is in external data.

A common pattern:

```json
// enemies.json
{
  "goblin": {
    "speed": 80,
    "health": 30,
    "sprite": "goblin_walk",
    "xp_reward": 10,
    "drops": ["coin", "coin", "potion"]
  },
  "orc": {
    "speed": 50,
    "health": 120,
    "sprite": "orc_walk",
    "xp_reward": 25,
    "drops": ["coin", "coin", "coin", "sword"]
  }
}
```

Your `EnemyFactory.create("goblin")` reads from this table and instantiates the entity with those parameters. Adding a new enemy type requires no code change — only a new entry in the data file. This is the foundation of every commercial RPG and action game you have ever played. The game engine ships; the content team populates the data files; the two workstreams barely block each other.

At a larger scale, this data lives in ScriptableObjects (Unity), resources (Godot `.tres` files), or a proper content pipeline backed by a spreadsheet or database. The principle is the same at every scale.

### Save/Load and Serialization

Saving a game means converting the current runtime state into a form that can be written to disk and later reconstructed exactly. This is harder than it sounds, because the "state" of a running game is spread across a complex web of objects and references.

The key insight is that you do not serialize *everything*. You serialize the **meaningful delta from the start state**: what has changed from a freshly-loaded level. The level layout itself is in the level file; you do not re-save the entire map. You save the player's position, inventory, health, which doors are open, which enemies are dead, how far the story has progressed.

A clean approach is to give every entity that needs persistence a `serialize()` method that returns a plain data dictionary, and a static `deserialize(data)` that reconstructs it:

```
Player.serialize():
  return {
    "position": { "x": self.x, "y": self.y },
    "health": self.health,
    "inventory": self.inventory.to_list(),
    "level_flags": self.completed_levels
  }

Player.deserialize(data):
  player = Player.new()
  player.x = data["position"]["x"]
  player.y = data["position"]["y"]
  player.health = data["health"]
  player.inventory = Inventory.from_list(data["inventory"])
  player.completed_levels = data["level_flags"]
  return player
```

You then iterate over every entity that needs saving, collect their dictionaries into a top-level save object, and write it to disk as JSON, MessagePack, or a binary format depending on your performance and readability requirements. JSON is the right choice for indie games: human-readable, easy to debug, plenty fast enough.

Common pitfalls: saving object references instead of IDs (the reference is invalid on load), forgetting to save random seeds (the procedural content regenerates differently), and not versioning your save format (a patch changes the data shape and every old save is now unreadable).

Versioning is simple and important: put a `"save_version": 3` field in every save file. On load, check the version and run a migration function if it is older. A migration function upgrades from version 2 to version 3, from 3 to 4, and so on. Never delete old migration paths until you are certain no player has a save that old.

### Object Pooling

Every time you call `new Enemy()` or `Instantiate(bulletPrefab)`, you are asking the allocator for a chunk of memory. Allocating and garbage-collecting thousands of small objects per second causes frame-rate hitches, especially on managed-runtime platforms (JavaScript, C#, Java/Kotlin). The GC spikes are visible as frame drops in the profiler.

An **object pool** pre-allocates a fixed number of objects at startup, deactivates them, and hands them out on demand. When you need a bullet, you do not create one — you ask the pool for an inactive bullet, set it up, and activate it. When the bullet dies, you deactivate it and return it to the pool. No allocation, no garbage.

```
BulletPool:
  pool: [Bullet]  // pre-allocated at startup
  size = 64

  initialize():
    for i in range(size):
      b = Bullet.new()
      b.active = false
      pool.append(b)

  get():
    for bullet in pool:
      if not bullet.active:
        bullet.active = true
        return bullet
    // Pool exhausted — either grow it or return null and skip the spawn
    return null

  release(bullet):
    bullet.reset()
    bullet.active = false
```

The pool is especially important for anything spawned at high frequency: bullets, particles, damage numbers, explosions, hit sparks. You already built a particle system in L08 — a pool is the performance upgrade that makes it viable for dense scenes.

The right pool size is determined by profiling, not guessing. Run the game in your heaviest scenario, watch how many objects are live simultaneously at peak, and set the pool to 1.5× that number. Too small and you drop spawns under pressure; too large and you waste memory.

### Sprite Batching and Draw-Call Reduction

Every time the renderer switches from drawing one texture to drawing another, it must flush the current batch, bind a new texture, and start fresh. This state switch is called a **draw call**, and it has overhead on the GPU driver side. A naive game that draws 500 sprites from 500 different textures makes 500 draw calls. A well-structured game draws those same 500 sprites in 1–5 draw calls by keeping them on the same texture.

The tool is the **texture atlas** (also called a sprite sheet): a single large image that contains all your sprites packed together. The renderer draws a portion of the atlas for each sprite using UV coordinates. Because every sprite references the same texture, they can all be batched into one draw call.

In Godot, the `CanvasItem` renderer handles this automatically when sprites share a texture. Unity's 2D sprite atlas system (SpriteAtlas) packs textures at build time. In pygame, you blit from a surface already loaded as your atlas. In Phaser, `TextureAtlas` is a core workflow.

The second batching tool is the **tilemap renderer**: instead of creating one sprite entity per tile (potentially thousands), the tilemap renders chunks of tiles in single batched draws. This is why you should always use a dedicated tilemap system rather than individual tile sprites, as L05 established.

A practical rule: put all sprites that appear in the same scene into one or two atlases. Put UI sprites in their own atlas. Keep particle textures separate (they often have their own batching path). Profile before optimizing further.

### Culling

If the camera shows a 640×360 window of a 6400×3600 world, drawing every sprite in the world is wasteful. **Culling** means skipping the draw calls for objects that are off-screen.

Most engines do this automatically for you — Godot's `VisibilityNotifier2D` and Unity's camera frustum culling handle it. But you still need to be aware of it, because some things bypass automatic culling: custom draw calls in a loop, UI elements positioned off-screen, and update logic that still runs even when nothing is visible.

The distinction between **render culling** (do not draw) and **simulation culling** (do not update) matters. You might want to cull the draw call for an off-screen enemy but still run its AI. Or you might want to freeze enemies entirely when they are far off-screen and only wake them when the player approaches. The right choice is game-specific. The important thing is to make it an explicit decision, not an accident.

### Separating Simulation from Presentation

The most architecturally durable games maintain a clear boundary between what the game world *is* (the simulation) and how it *looks* (the presentation).

The simulation runs at a fixed timestep — usually 60Hz or 50Hz. It advances positions, resolves collisions, fires events, and transitions states. It knows nothing about rendering.

The presentation layer reads from the simulation every frame, interpolates if needed, and draws. It knows nothing about game logic.

Why does this matter? It lets you run the simulation at a different rate from the render loop. It makes deterministic replay and rollback networking possible (L10 territory). It makes testing trivial: you can unit-test the simulation without a window open. And it protects you from the classic bug where game logic runs at wildly different speeds depending on frame rate because someone multiplied velocity by frame delta but forgot to do the same for the enemy AI timer.

A simple implementation is a fixed-update loop:

```
accumulator = 0
fixed_step = 1/60  // 16.67ms

main_loop:
  dt = get_frame_delta()
  accumulator += dt

  while accumulator >= fixed_step:
    simulation.update(fixed_step)
    accumulator -= fixed_step

  // For smooth rendering between steps, pass the alpha
  alpha = accumulator / fixed_step
  presentation.draw(simulation, alpha)
```

The `alpha` value lets the renderer interpolate positions between the last two physics steps, producing smooth motion even when the render frame rate is not a perfect multiple of the simulation rate. This is the technique behind every smooth-feeling 2D platformer you have ever played.

### Profiling Basics

No architecture discussion is complete without this: **do not optimize what you have not measured.**

A profiler tells you where your time is actually going. Frame time is the total time to produce one frame. CPU time is how much of that is spent in your code. GPU time is how much is in the renderer. A spike is a frame that took dramatically longer than average and will cause a visible hitch.

Every major engine has a profiler:
- **Godot**: the built-in profiler tab in the editor shows function call times and can display custom monitors you add with `Performance.add_custom_monitor()`.
- **Unity**: the Profiler window shows CPU, GPU, memory, and rendering stats per frame. The Frame Debugger shows every draw call.
- **Pygame/custom**: Python's `cProfile` or `line_profiler` for CPU; for GPU, the display driver's own tools.

The workflow: run the game in a representative scenario (your heaviest level, maximum enemies, full particles), record a few seconds of profiling data, sort by self-time to find the hottest functions. Fix those. Remeasure. Repeat.

The most common sources of unexpected slowness in 2D games: unintentional draw calls from texture-switching, running expensive AI for off-screen entities, per-frame memory allocation (visible as GC spikes in the memory profiler), and pathfinding queries that recompute the full path every frame instead of caching.

---

## The Workflow (copy this)

This is the sequence to apply when a prototype has grown past a single file.

**1. Map what exists.**
List every distinct "mode" of your game: main menu, gameplay, pause menu, game over, settings, cutscenes. Each is a scene candidate.

**2. Define scene interfaces.**
For each scene, write out (even just in comments) what `enter()`, `update(dt)`, `draw()`, and `exit()` mean. What does entering this scene set up? What does exiting clean up?

**3. Implement a minimal SceneManager.**
Push/pop/replace operations on a stack. Wire `update` and `draw` to delegate to `stack.top()`. Do not add features until you need them.

**4. Migrate one scene at a time.**
Start with the main menu — it is usually the most self-contained. Move its code into a `MainMenuScene` class. Test that the game still works. Then migrate gameplay. Then pause.

**5. Audit your entity coupling.**
Find every place where one entity reaches directly into another. Flag each as either "acceptable tight coupling" (two things that truly belong together) or "should be an event." Implement the event bus. Migrate the flagged calls.

**6. Identify your entity model.**
If you have a `Player` class with 400 lines doing everything, it is time for composition. List every distinct responsibility: movement, health, inventory, animation, collision. Extract each into a component. Rewire the player to delegate to its components.

**7. Add external data files.**
Find every magic number that a designer would want to tune: character stats, level parameters, enemy definitions. Move them to a JSON or TOML file. Write a loader. Test that changing a number in the file changes behavior in-game without recompiling.

**8. Implement save/load.**
Define what "the save state" means for your game. Implement `serialize()` on every entity that needs it. Write a `SaveManager` that collects all serialized data, writes JSON to disk, reads it back, and reconstructs the scene. Test round-trip fidelity.

**9. Find your hot spawner.**
Run the profiler. Identify the object most frequently created and destroyed per second. Implement a pool for it. Measure the before/after frame time.

**10. Set up a texture atlas.**
Pack your sprites into atlases grouped by scene or usage. Measure draw calls before and after in the renderer's debug overlay. Expect a significant drop.

---

## Produce the Artifact

To check yourself against this lesson's handle, you need to deliver four things. Do them in order.

### 1. Discrete scenes with clean transitions

Take your prototype's main game loop and extract at least three scenes: `MainMenuScene`, `GameplayScene`, and `GameOverScene`. Implement a `SceneManager` with push/pop/replace. Wire the scenes together:
- "New Game" button → `manager.replace(GameplayScene.new())`
- Player dies → `manager.replace(GameOverScene.new(final_score))`
- "Main Menu" on game over → `manager.replace(MainMenuScene.new())`

Verify that the pause menu works as a push/pop overlay, not a replace, so that gameplay resumes correctly underneath.

**Self-check:** Does entering the main menu from the game over screen correctly reset all game state? If the player's health from the last run bleeds into the new run, your `exit()` cleanup is incomplete.

### 2. Entity model using composition

Pick the most complex entity in your prototype — probably the player. List every distinct behavior it has. Extract at least three of them into components. Wire the entity to delegate to its components.

Example for a platformer:
- `MovementComponent`: handles velocity, acceleration, friction, jumping
- `HealthComponent`: current/max HP, damage, death event
- `AnimatorComponent`: reads movement state and health state, selects and advances the right animation

The player entity itself becomes thin: it holds references to its components and in `update(dt)` calls `movement.update(dt)`, `health.update(dt)`, `animator.update(dt)`.

**Self-check:** Can you add a temporary invincibility shield by attaching an `InvincibilityComponent` that intercepts damage events — without touching the `HealthComponent` or `MovementComponent`?

### 3. Working save/load

Implement a save slot (a single save file is fine). When the player presses "Save," collect:
- Player position
- Player health
- Inventory contents (item IDs and quantities)
- Which enemies are dead (a list of enemy IDs)
- Current level identifier

Write to `save_slot_0.json`. When the player selects "Load," read the file, reconstruct the scene to that exact state, and verify that enemies who were dead are still dead and the player starts at the right position with the right inventory.

**Self-check:** Load the save file in a text editor and confirm it reads as sensible JSON, not binary garbage. Add a `"save_version"` field and write a stub migration function that would handle a hypothetical "version 1 → version 2" upgrade.

### 4. Object pool for a frequent spawner

Find the object that gets created most often during gameplay (bullets are the canonical example). Replace all `new Bullet()` calls with `bullet_pool.get()`. Replace all destroy calls with `bullet_pool.release(bullet)`.

Run the profiler before and after. Open the memory allocation graph and confirm that the spiky allocation pattern (many small allocs per second) is gone, replaced by a flat line (one pre-allocation at startup).

**Self-check:** What happens when the pool is exhausted? Does the game silently skip spawning, or does it crash? The correct behavior is a graceful skip with a debug warning. Handle it explicitly.

---

## Pitfalls

**1. Splitting into scenes but still passing global variables between them.**
You have `global_player_health` that both the gameplay scene and the game over scene read directly. Now the scenes are decoupled in name but coupled in practice.
*Fix:* Pass data explicitly through constructor arguments or a lightweight `GameContext` struct. The GameOver scene should receive its `final_score` parameter when it is constructed, not read a global at render time.

**2. Forgetting to unsubscribe event listeners on scene exit.**
A scene subscribes to `"player_died"` on enter. The scene is popped and a new one pushed. The old scene's callback still fires when the event triggers, operating on a destroyed scene.
*Fix:* Mirror every `subscribe` call in `enter()` with an `unsubscribe` call in `exit()`. Make this a code review checklist item.

**3. Using inheritance for entity composition.**
You have `FlyingEnemy extends Enemy extends Character extends GameObject`. You want a new enemy that flies but is also a boss. You create `FlyingBossEnemy extends BossEnemy` and `FlyingBossEnemy extends FlyingEnemy` and discover your language does not support multiple inheritance.
*Fix:* Flatten the hierarchy to one or two levels maximum. Move behavior into components. Reserve inheritance for truly "is-a" relationships.

**4. Serializing object references instead of IDs.**
Your save function stores `{ "target_door": <Door object> }`. The JSON serializer either crashes or writes garbage, because a runtime object is not a primitive.
*Fix:* Every serializable entity gets a stable string ID (assigned at level-design time or generated deterministically). Serialize IDs, not references. On load, resolve IDs to objects after the level is reconstructed.

**5. Not versioning the save format.**
You add a new field to the save file in v1.1. Every player's v1.0 save is now missing that field. On load, you get a null-reference crash.
*Fix:* Add `"save_version"` from day one. On load, always check the version and apply migration steps before attempting to use the data. Write the migration even before you think you will need it; it is a two-minute investment that prevents a support nightmare.

**6. Pool size set to a round number with no measurement.**
You set the bullet pool to 100 because it sounds like enough. In a boss fight with spread-shot patterns, 140 bullets are live simultaneously. The pool silently drops bullets. The boss becomes easier than designed because fewer projectiles exist.
*Fix:* Profile the heaviest scenario. Log the peak concurrent live count. Set the pool to 1.5× that number. Add a debug counter that reports pool exhaustion events during playtesting.

**7. Optimizing before profiling.**
You spend two hours converting the particle system to ECS because you read that ECS is faster. The actual bottleneck was a poorly written pathfinding query running every frame for every enemy.
*Fix:* Open the profiler before touching any performance-related code. Find the hottest function by self-time. Fix that. Remeasure. Never optimize by intuition alone at this level.

**8. Making the simulation depend on render timing.**
Your physics runs inside `draw()` or uses `render_delta` instead of a fixed timestep. The game runs at different speeds on different machines.
*Fix:* Separate simulation from presentation. Run simulation in a fixed-step accumulator loop. Pass only the interpolation alpha to the renderer.

---

## Terms Used

- **Scene (Screen / State):** A self-contained unit of the game with its own lifecycle (enter, update, draw, exit). Examples: main menu, gameplay level, pause screen.
- **Scene Stack:** A stack data structure that holds scenes. The topmost scene receives input and updates; lower scenes may still render (for transparency effects). Push adds a scene; pop removes it.
- **Finite State Machine (FSM):** A model with a fixed set of states and explicit transitions between them. An entity can be in exactly one state at a time.
- **Hierarchical FSM:** An FSM where states can contain sub-states, allowing high-level states to share transitions and behaviors.
- **Behavior Tree:** A tree-based AI model where nodes represent conditions (selectors, sequences) and leaves represent actions. Common in action games for complex, interruptible behaviors.
- **Composition:** An entity design pattern where behavior is added by attaching component objects, rather than through class inheritance.
- **ECS (Entity-Component-System):** An architecture where entities are IDs, components are pure data, and systems are functions that process entities with matching component sets. Optimized for cache performance.
- **Event System / Message Bus / Signal Bus:** A publish-subscribe mechanism where objects emit named events and other objects subscribe to them without direct references to each other.
- **Observer Pattern:** The general software design pattern underlying event systems: a subject notifies registered observers of state changes.
- **Data-Driven Design:** Separating behavior (code) from definitions (data files), so game content can be authored and tuned without code changes.
- **Serialization:** The process of converting runtime state into a storable format (JSON, binary, etc.). Deserialization is the reverse.
- **Save Version / Migration:** A version number embedded in save files, plus code that upgrades older formats to the current one when loading.
- **Object Pool:** A fixed set of pre-allocated objects that are recycled rather than created and destroyed, eliminating per-frame allocation pressure.
- **Garbage Collection (GC) Spike:** A visible frame-rate hitch caused by the runtime pausing to reclaim memory from destroyed objects.
- **Draw Call:** A command sent to the GPU to render a set of geometry with a given texture and shader state. Minimizing draw calls reduces CPU-GPU communication overhead.
- **Texture Atlas (Sprite Sheet):** A single image containing many sprites. Using one atlas for multiple sprites allows them to share draw calls (batching).
- **Sprite Batching:** Grouping multiple sprite draw commands into one GPU call because they share the same texture and state.
- **Culling:** Skipping the rendering (render cull) or update (simulation cull) of objects that are off-screen or otherwise not relevant.
- **Fixed Timestep:** Running the simulation at a constant time increment (e.g., 1/60s per step) regardless of actual frame rate, for deterministic and frame-rate-independent behavior.
- **Interpolation Alpha:** A value between 0 and 1 representing how far the renderer is between the last two simulation steps. Used to smooth rendered positions.
- **Profiler:** A tool that measures where CPU and GPU time is spent, frame by frame. Essential for finding real performance bottlenecks before optimizing.
- **Self-Time:** In profiling, the time spent in a function itself, excluding time in the functions it calls. The most useful metric for finding hotspots.

---

## Going Deeper

**Practice these before moving to L10:**

- Implement a second, completely different game mode (survival mode, speedrun mode) as a new scene layered on top of your gameplay scene. Notice how the scene stack makes this nearly free.
- Try rebuilding one system using ECS conventions — even if your engine does not natively support ECS, you can implement a tiny world registry manually. Feel the difference in how you query and iterate.
- Write a `SaveManager` that supports three save slots and handles version migration from a hypothetical v1 format to your current v2 format. Make the migration code run automatically and silently.
- Profile your game's busiest scenario. Find the top three hottest functions by self-time. Address at least one of them. Document what you measured before and after.
- Pack all your gameplay sprites into one atlas and all your UI sprites into another. Open your engine's render debugger and count draw calls before and after.
- Read about deterministic lockstep networking (even if you will not implement it). Notice how the simulation/presentation separation you built here is a prerequisite for it.

**Resources:** "Game Programming Patterns" by Robert Nystrom is available free online and covers object pools, state machines, observers, and component systems with game-specific context. The Godot documentation on the SceneTree and signals is an excellent applied reference. The Unity DOTS documentation shows what a production ECS looks like at full scale and is illuminating even if you never ship a DOTS project.

The structure you have built in this lesson — scenes, state machines, composition, events, data-driven definitions, save/load, pooling, batching, and a separation of simulation from presentation — is not a set of features. It is a set of habits. Each habit is cheap on a small project and priceless on a shipped one.

L10 asks the final question that all of this structure was in service of: what happens when you pick up this codebase in six months, or hand it to a teammate, or decide to port it to a new platform? The next lesson is about engine tradeoffs and the realities of shipping — license costs, platform constraints, performance budgets, and the decisions that look obvious in retrospect and agonizing in the moment. The architecture you have now means that when you face those decisions, you will be refactoring a structure, not escaping a tangle.
