# L02 — One Frame at a Time: Giving Every Object Its Own Slice of Life

> **Every living thing in your game world gets a heartbeat**: the Update Method pattern is how you give each object its own slice of every frame, letting dozens of independent creatures think, move, and breathe simultaneously.

**Tier:** Beginner  ·  **Lesson handle:** Model a small world (e.g. patrolling guards) as a collection of objects each owning an `update(dt)` method, drive them from the loop of rung 1, and demonstrate a bug caused by update order or by mutating the entity list mid-iteration — then fix it.

---

## Intuition

Picture a puppet show. There is one puppeteer (your Game Loop from L01) and a cast of puppets — guards, torches, birds, doors. On every beat of the music, the puppeteer reaches down the line and gives each puppet its one moment: the guard takes a step, the torch flickers, the bird flaps a wing. When the puppeteer finishes the whole row, the audience sees one complete frame. Then the beat repeats.

That is the Update Method pattern in its entirety. Each puppet owns a tiny script — its `update` function — that says "here is what I do when it's my turn." The puppeteer's job is just to walk the line and call each script in turn. The puppeteer doesn't care whether a puppet is a guard or a torch; it just calls the function and moves on.

Now imagine the puppeteer has a stopwatch. Each beat might be slightly longer or shorter depending on how complicated the show is getting. Instead of saying "take exactly one step," the guard's script says "walk at 80 pixels per second" and uses the elapsed time — the beat duration, called **delta time** or `dt` — to calculate precisely how far to move. A short beat means a small step; a long beat means a bigger one. Over time, the guard covers the same real distance regardless of whether the audience's heartbeat was fast or slow. This is **frame-rate independence**, and it is one of the most important guarantees that `update(dt)` gives you.

The puppeteer analogy also reveals the key constraint: each puppet only gets its turn once per beat, and it must finish before the next puppet starts. There is no multithreading here (at least not at this level). Objects take turns, they don't truly run simultaneously. That's fine — the turns happen fast enough that the audience can't tell.

---

## What's Actually Happening

### The Pattern in One Sentence

Robert Nystrom defines the Update Method pattern in *Game Programming Patterns* as follows: "The game world maintains a collection of objects. Each object implements an update method that simulates one frame of that object's behavior. Each frame, the game updates every object in the collection."

Simple. But there is a surprising amount of nuance hiding inside those three sentences.

### From Game Loop to Update Method

In L01 you built a Game Loop that looks roughly like this (pseudocode):

```
while running:
    dt = elapsed_since_last_frame()
    process_input()
    update(dt)        // <-- one big update call
    render()
    sleep_if_needed()
```

That single `update(dt)` call is where the Update Method pattern lives. The loop itself doesn't know what's in the game world; it just calls one top-level function and trusts that function to orchestrate everything else. The pattern answers the question: what does that top-level `update` actually do?

The answer is: it walks a list of objects and calls `update(dt)` on each one.

```
// Pseudocode — top-level update
function update(dt):
    for each entity in entities:
        entity.update(dt)
```

That's the whole mechanism. Everything else — delta time, the entity list, the per-entity behavior — is just filling in the details of that loop.

### The Entity and Its Update Method

Each game object (entity, actor, sprite — the names vary by codebase) owns its own `update` method. The method receives `dt`, the number of seconds (or milliseconds — pick a convention and stick to it) since the last frame, and uses it to advance that object's internal state.

Here is a simple guard entity in pseudocode:

```
class Guard:
    x = 0
    y = 0
    direction = RIGHT
    speed = 80          // pixels per second
    patrol_left = 0
    patrol_right = 200

    function update(dt):
        x += direction * speed * dt

        if x >= patrol_right:
            direction = LEFT
        if x <= patrol_left:
            direction = RIGHT
```

Nothing in this code knows or cares how long a frame takes. The guard multiplies her velocity by `dt` and advances by exactly the right distance. If the game runs at 60 FPS, `dt` ≈ 0.0167 seconds and she moves about 1.33 pixels per frame. If the game drops to 30 FPS, `dt` ≈ 0.033 and she moves 2.67 pixels — twice as far per frame, but the same real distance per second. From the player's perspective, she moves at a steady 80 pixels per second regardless of frame rate.

### The Update List (or Collection)

The entity list is just a container — an array, a linked list, a vector, whatever your language provides — that the top-level update loop walks each frame. The pattern works with any container, but the choice matters for performance and for the hazards covered below.

The simplest version is a plain array or list:

```
entities = []

function spawn(entity):
    entities.append(entity)

function update(dt):
    for each entity in entities:
        entity.update(dt)
```

In many codebases this list is owned by the "world" or "scene" — a central manager that also handles spawning and destroying entities. The guard, the torch, the door — they are all just entries in the same flat list, processed one after another.

### Delta Time: The Contract Between Loop and Entity

Delta time is the shared language between the Game Loop and the Update Method. The loop measures how much real wall-clock time elapsed since the last frame and hands that measurement to every `update` call. Each entity uses it to scale its changes so they are time-proportional, not frame-proportional.

A few practical notes on delta time:

**Cap your delta.** If the game is paused in a debugger for ten seconds and then resumes, `dt` will be ten seconds. A guard moving at 80 px/s would jump 800 pixels in one frame. That's not just wrong — it can break collision detection, push objects through walls, and crash your physics. Most engines cap `dt` at some maximum (commonly one-third of a second or the equivalent of 20 FPS) before passing it to the update loop.

**Choose a unit and never mix them.** Seconds are standard in most engines. Milliseconds are also common. Mixing the two silently (some entities expecting seconds, some expecting milliseconds) is a category of bug that is agonizing to debug because all values look plausible.

**Fixed vs. variable timestep.** Variable timestep (`dt` changes every frame) is simple but can make physics simulations jittery or non-deterministic. Fixed timestep (always pass the same `dt`, run multiple physics steps per frame if needed) is more correct for physics but more complex to implement. For now, variable timestep is fine; L05 and beyond cover the tradeoffs in depth.

### Simulating Independence

The magic of the Update Method is that it creates the *illusion* of simultaneous, independent behavior from a strictly sequential loop. Each entity's `update` method is isolated: it reads from and writes to its own state. As long as entities don't read each other's state during their own `update` call (a rule we'll examine shortly), each one behaves as if it ran in parallel with all the others.

This is why the pattern is so powerful. You can have fifty guards, two hundred particles, a dozen doors, and a handful of animated banners — each with completely different behavior — and the loop handles them all with the same four lines of code:

```
for each entity in entities:
    entity.update(dt)
```

Adding a new kind of entity means writing a new class with a new `update` method. The loop doesn't change. This is the Open/Closed Principle appearing naturally from the pattern: the loop is closed for modification but open for extension.

---

## The Workflow (copy this)

Follow these steps whenever you want to introduce Update Method into a project:

**1. Define a base Entity type.**
Create an interface, abstract class, or duck-typed convention that guarantees every entity has an `update(dt)` method. In statically typed languages this is a formal interface or abstract base class. In dynamic languages it is a convention enforced by documentation or runtime checks.

```
// Pseudocode — abstract base
abstract class Entity:
    abstract function update(dt: float)
```

**2. Create your first concrete entity.**
Write a class that extends or implements Entity and fills in `update(dt)` with real behavior. Use `dt` to scale every time-dependent quantity.

```
class Guard extends Entity:
    x = 100
    direction = 1   // 1 = right, -1 = left
    speed = 80

    function update(dt):
        x += direction * speed * dt
        if x > 300: direction = -1
        if x < 100: direction = 1
```

**3. Create the entity list and a spawn helper.**
In your world or scene manager, declare a mutable list and a function to add entities to it.

```
class World:
    entities: List<Entity> = []

    function spawn(e: Entity):
        entities.append(e)
```

**4. Write the top-level update and wire it into your Game Loop.**
Walk the list and call `update(dt)` on each entry. Call this from the loop you built in L01.

```
// Inside World
function update(dt):
    for each entity in entities:
        entity.update(dt)

// Inside Game Loop
world.update(dt)
```

**5. Spawn some entities at startup and verify.**
Add a few guards with different starting positions and speeds. Run the loop. They should move independently at their own rates.

**6. Add a remove helper and introduce a tombstone or deferred-removal strategy** (explained in Pitfalls below) before you implement any entity that can be destroyed mid-frame.

```
// Safe deferred removal — see Pitfalls #3
pending_removal: List<Entity> = []

function mark_for_removal(e: Entity):
    pending_removal.append(e)

function update(dt):
    for each entity in entities:
        entity.update(dt)
    // After iteration, flush removals
    for each e in pending_removal:
        entities.remove(e)
    pending_removal.clear()
```

**7. Add a deferred-add list for entities spawned mid-frame.**

```
pending_add: List<Entity> = []

function spawn(e: Entity):
    pending_add.append(e)   // not entities directly

function update(dt):
    // Flush pending adds from last frame first
    entities.extend(pending_add)
    pending_add.clear()

    for each entity in entities:
        entity.update(dt)

    for each e in pending_removal:
        entities.remove(e)
    pending_removal.clear()
```

**8. Run. Break it intentionally. Fix it.** This is the lesson handle. See the next section.

---

## Produce the Artifact

The artifact for this lesson is a small runnable world — even a console printout is fine — that demonstrates:

1. Multiple guards patrolling independently, driven by `update(dt)`.
2. A bug caused either by update order or by mutating the entity list mid-iteration.
3. The fixed version.

Here is a complete worked example in Python-style pseudocode. Treat it as a template, not a prescription — rewrite it in whatever language you are using.

### Step 1: Build the working base

```python
import time

class Guard:
    def __init__(self, name, x, speed, left_bound, right_bound):
        self.name = name
        self.x = x
        self.speed = speed
        self.left = left_bound
        self.right = right_bound
        self.direction = 1  # 1 = right, -1 = left

    def update(self, dt):
        self.x += self.direction * self.speed * dt
        if self.x >= self.right:
            self.direction = -1
        elif self.x <= self.left:
            self.direction = 1

class World:
    def __init__(self):
        self.entities = []

    def spawn(self, entity):
        self.entities.append(entity)

    def update(self, dt):
        for entity in self.entities:
            entity.update(dt)

    def render(self):
        for entity in self.entities:
            print(f"  {entity.name}: x={entity.x:.1f}")

# Setup
world = World()
world.spawn(Guard("Alpha", x=50,  speed=80,  left_bound=0,   right_bound=200))
world.spawn(Guard("Bravo", x=150, speed=120, left_bound=100, right_bound=400))
world.spawn(Guard("Charlie", x=300, speed=60, left_bound=250, right_bound=500))

# Game loop (simplified, no real sleep for brevity)
prev = time.time()
for frame in range(5):
    now = time.time()
    dt = now - prev
    prev = now
    world.update(dt)
    print(f"Frame {frame}:")
    world.render()
```

Run this. All three guards move at their own speeds between their own bounds. They don't know about each other. They don't know about `dt`'s actual value. They just move correctly.

### Step 2: Introduce the mid-iteration mutation bug

Now add a guard that, on its first update, decides to summon a reinforcement — spawning a new guard directly into `entities` during the loop.

```python
class ReinforcingGuard(Guard):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.has_called_backup = False

    def update(self, dt):
        super().update(dt)
        if not self.has_called_backup:
            self.has_called_backup = True
            # BUG: mutating entities while iterating it
            world.entities.append(Guard("Backup", x=50, speed=50,
                                        left_bound=0, right_bound=100))
            print("  [BUG] Backup spawned mid-iteration!")

world.spawn(ReinforcingGuard("Ringo", x=200, speed=90,
                              left_bound=150, right_bound=350))
```

Depending on your language and list implementation, this may:
- Cause the loop to visit the newly-added entity in the same frame (wrong — it hasn't been "born" yet from the game's perspective),
- Throw a "collection was modified during iteration" runtime error (Python's `list` is lenient but some iterators are not),
- Silently skip or double-visit entities.

None of these are correct. The new guard should not get its first update in the same frame it was spawned; it should enter play on the *next* frame.

### Step 3: Demonstrate the update-order hazard

Add a second type of bug: two guards where Guard B reads Guard A's position after A has already moved this frame, but Guard A reads Guard B's *old* position (from before B moved this frame). This asymmetry means A and B don't see a consistent snapshot of the world.

```python
class FollowerGuard:
    def __init__(self, name, target):
        self.name = name
        self.x = 0
        self.target = target  # another Guard

    def update(self, dt):
        # Reads target.x — but has target already moved this frame?
        # If target is earlier in the list: yes, already moved (stale for A, fresh for B)
        # If target is later in the list: no, will move after us
        # The behavior differs depending on list order — that's the hazard.
        self.x = self.target.x - 30
        print(f"  {self.name} following at x={self.x:.1f} "
              f"(target at {self.target.x:.1f})")
```

If you put the `FollowerGuard` before its target in the list, it reads the target's position from the *previous* frame. If it comes after its target, it reads the position from *this* frame. The guard's behavior is different depending on its position in the list — that's the order hazard. The fix is to separate reads and writes: either use a double-buffer (snapshot positions before updating) or accept the one-frame lag as intentional design.

### Step 4: Fix both bugs

**Fix 1 — Deferred add and remove:**

```python
class World:
    def __init__(self):
        self.entities = []
        self._pending_add = []
        self._pending_remove = []

    def spawn(self, entity):
        self._pending_add.append(entity)   # NOT entities directly

    def destroy(self, entity):
        self._pending_remove.append(entity)

    def update(self, dt):
        # Integrate pending adds from last frame
        self.entities.extend(self._pending_add)
        self._pending_add.clear()

        # Iterate a snapshot to be safe
        for entity in list(self.entities):
            entity.update(dt)

        # Flush removals after iteration
        for e in self._pending_remove:
            self.entities.remove(e)
        self._pending_remove.clear()
```

Now `ReinforcingGuard` calls `world.spawn(...)` which goes into `_pending_add`. The backup doesn't appear in `entities` until the *next* frame's update — correct behavior, no runtime error.

**Fix 2 — Snapshot iteration:**

`for entity in list(self.entities):` iterates over a snapshot copy of the list. Any mutations to `self.entities` during the loop don't affect the iteration. This is the simplest safe guard against mid-iteration mutation. It has a small memory cost (one temporary list) but is usually negligible for game-world entity counts.

**Fix 3 — For order hazards:** If reading a consistent world snapshot matters (physics, combat resolution), snapshot the positions before the update loop:

```python
# Capture world state before updates
snapshot = {e: e.x for e in self.entities}

for entity in self.entities:
    entity.update(dt, snapshot)  # pass snapshot instead of live world
```

Each entity reads from `snapshot` (last frame's truth) and writes to itself (this frame's truth). All entities see the same frozen world, so order no longer matters.

---

## Pitfalls

**1. Forgetting to multiply by `dt`.**

```
// Wrong
self.x += self.speed   // moves N pixels per frame

// Right
self.x += self.speed * dt  // moves N pixels per second
```

*Fix:* Any time a quantity changes per frame, ask "is this per-second or per-frame?" and scale accordingly. A useful debugging trick: halve your target frame rate and verify behavior looks the same. If the object moves twice as fast at half the frame rate, you forgot `dt`.

**2. Mixed `dt` units (seconds vs. milliseconds).**

Some engines report `dt` in seconds (Unity, Godot), others in milliseconds (some custom engines). If you accidentally use milliseconds where you meant seconds, a 60-FPS speed of `80` becomes `80,000` pixels per second. Your entity will teleport off-screen instantly.

*Fix:* Establish a project-wide unit at the top of your codebase and document it. Use a named constant if it helps: `DT_UNIT = "seconds"`.

**3. Mutating the entity list during iteration.**

The loop is walking `entities` from index 0 to N. If an entity's `update` call appends a new entry, the loop may visit it in the same frame (wrong), or an iterator may throw. If it removes an entry, later indices shift and you skip or double-visit entries.

*Fix:* Use the deferred-add / deferred-remove pattern shown above. Never let `update` touch the master entity list directly. All spawns and destroys go through a pending list flushed after the loop completes.

**4. Double-updating newly spawned entities.**

Even without the iterator-crash, if you flush pending adds *before* the iteration loop in the same frame, entities spawned this frame get their first `update` in the same frame they were spawned. Whether that's correct depends on your game, but it's almost always surprising.

*Fix:* Flush pending adds at the start of the *next* frame's update (i.e., extend entities at the top of `update`, before the loop, so entities added this frame only appear starting next frame). This is what the workflow above does.

**5. Update order sensitivity creating inconsistent behavior.**

If entity A reads entity B's position and B is processed after A, A reads last frame's B. If the order is reversed, A reads this frame's B. Two guards that should be symmetric behave differently depending on which one was spawned first.

*Fix:* For data that must be consistent across entities (positions used for collision, combat range checks), snapshot before the update loop and distribute the snapshot. For data that's naturally one-frame-lagged (a follower that chases a leader), accept and document the lag.

**6. Letting `dt` grow unbounded.**

If the machine is under load, `dt` can spike to multiple seconds. Physics integration with a large `dt` can make objects tunnel through walls or explode with energy.

*Fix:* Clamp `dt` to a maximum before passing it to `update`:

```
dt = min(elapsed, MAX_DT)   // e.g. MAX_DT = 0.05 (20 FPS equivalent)
```

**7. Updating destroyed entities.**

If an entity is marked dead mid-frame but not yet removed from the list, subsequent code (including other entities or the render pass) may read its stale state or try to update it again.

*Fix:* Add an `is_dead` flag. At the start of each entity's `update`, check `if self.is_dead: return`. Your deferred-remove flush should be gated on this flag too so you don't have to track two sources of truth.

```
function update(dt):
    for entity in list(self.entities):
        if not entity.is_dead:
            entity.update(dt)
    self.entities = [e for e in self.entities if not e.is_dead]
```

---

## Terms Used

- **Update Method** — The pattern where each game entity owns an `update(dt)` function that simulates one frame of its behavior; the game loop calls this on every entity each frame.

- **Delta time (`dt`)** — The elapsed time, in seconds (or milliseconds), since the last frame. Passed to `update` so entities can scale their changes to real time rather than frame count.

- **Frame-rate independence** — The property of a simulation where entity behavior (speed, animation rate, etc.) produces the same real-world result regardless of how many frames per second the game is running at. Achieved by multiplying all per-frame quantities by `dt`.

- **Entity (game object, actor)** — Any thing in the game world that has behavior and needs to be updated each frame: a guard, a particle, a door, a projectile.

- **Entity list (update list, entity collection)** — The container the game loop walks each frame to call `update(dt)` on every active entity. May be a flat array, a linked list, or a more sophisticated structure.

- **Deferred add** — A strategy where entities spawned during the update loop are placed in a pending list and added to the main entity list only after the loop completes, preventing mid-iteration mutation.

- **Deferred remove (tombstone pattern)** — A strategy where entities to be destroyed during the update loop are flagged (`is_dead = true`) or queued in a pending-remove list, and physically removed from the entity list only after the loop completes.

- **Update order hazard** — The bug where entity A's behavior differs depending on whether A is updated before or after entity B, because A reads B's state during its own `update` — and B's state may or may not have been updated yet this frame.

- **World snapshot** — A copy of relevant entity state captured before the update loop begins, distributed to entities so they all read from the same frozen state regardless of their order in the list.

- **Snapshot iteration** — Iterating over a copy of the entity list (`for e in list(entities):`) rather than the live list, so that mutations to the live list during iteration don't affect the loop.

- **`is_dead` flag (tombstone flag)** — A boolean on an entity set to `true` when the entity should be removed. Checked at the top of `update` to skip dead entities, and used to batch-remove them after the loop.

- **Capped delta time** — A maximum value applied to `dt` before it is passed to the update loop, preventing physics instability when the game pauses (in a debugger, behind a loading screen, etc.) and `dt` becomes unrealistically large.

- **Game Loop** — The outer loop from L01 that repeatedly measures `dt`, processes input, calls the world's `update(dt)`, renders, and waits. The Update Method pattern is hosted inside this loop.

- **Spawning** — Creating a new entity and adding it to the active entity list. When done mid-frame, must be deferred to avoid iterator invalidation.

- **Destroying** — Removing an entity from the active entity list permanently. When done mid-frame, must be deferred (or tombstoned) to avoid iterator invalidation and accessing dead state.

- **Per-second vs. per-frame** — The critical distinction when using `dt`. A quantity is per-second if it is multiplied by `dt` before being applied (correct for frame-rate independence). A quantity is per-frame if it is applied as-is (correct only if the frame rate is fixed and known).

---

## Going Deeper

**Before moving to L03, practice these:**

1. **Add a third type of entity** — a torch that doesn't move but flickers its brightness sinusoidally using `sin(time * frequency)`. Track cumulative `time += dt` inside the entity. Verify the flicker rate doesn't change when you artificially slow your loop.

2. **Implement the full deferred-add/remove pipeline** from scratch in your language of choice. Spawn a guard that, when it reaches the right wall, spawns two smaller guards and destroys itself. Verify: (a) no crash, (b) the original guard is gone after the frame ends, (c) the two new guards appear on the very next frame.

3. **Break update-order correctness deliberately.** Create two guards where Guard B always tries to stay 50 pixels behind Guard A. Put B first in the list; observe that it reads A's position from last frame. Swap their order; observe B now reads A's position from this frame. Which behavior is "right"? Write a comment in your code explaining the design choice.

4. **Cap `dt` and observe the effect.** Remove the cap, pause your game for three seconds (e.g. `time.sleep(3)` before the loop starts), then let it run. Observe the first-frame jump. Add `dt = min(dt, 0.05)` and observe the guard moves a small bounded distance on that first frame instead.

5. **Read chapters 11 (Update Method) and 9 (Game Loop) in Robert Nystrom's *Game Programming Patterns*** (free at gameprogrammingpatterns.com). The book's discussion of skeleton animation and the sleeping skeleton example is a masterclass in why per-entity update matters.

6. **Look at how a real engine does it.** In Unity, `MonoBehaviour.Update()`  is the per-entity update. In Godot 4, it's `_process(delta)` on `Node`. In Unreal, it's `Tick(DeltaTime)` on `Actor`. Find the equivalent in whichever engine you use and read how the engine walks the component/actor list internally.

**Bridging to L03 — The Component Pattern:**

You may have noticed a tension in the lesson above: the Guard class mixes patrol logic, position tracking, and (if you added it) rendering into one blob of code. Add health, a sprite, collision bounds, and an AI state machine, and the class explodes. Every new behavior requires modifying the Guard class itself.

The **Component Pattern** — the subject of L03 — is the answer. Instead of one fat entity class that does everything, an entity becomes a thin shell that owns a list of *components*, each responsible for exactly one concern: a `TransformComponent` for position, a `PatrolComponent` for movement logic, a `SpriteComponent` for rendering. Each component has its own `update(dt)`. The entity's `update` calls `update(dt)` on each of its components in turn — which means the Update Method from L02 is still doing the work, just applied one level deeper.

L03 will show you how to decompose a monolithic Guard into reusable, composable parts, and why Unity, Godot, and most modern engines are built on this exact architecture. Everything you practiced in L02 — the entity list, the `update(dt)` call, deferred add/remove, delta-time scaling — carries forward unchanged. You are not replacing the Update Method; you are giving it a better object to call it on.
