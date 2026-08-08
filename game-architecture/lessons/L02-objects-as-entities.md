# L02 — Giving Your World Nouns: Classes, Objects, and the OO First Draft

> **Your game loop has a heartbeat — now give it something to pump blood to**: wrap every moving thing in a class, hand them all an `update()` and a `draw()`, and let the loop drive them without knowing what they are.

**Tier:** Beginner  ·  **Lesson handle:** Refactor a single-file loop into a Player class and an Enemy class that each own their state and an update()/draw() method, store them in one list of a shared base type, and update/draw them polymorphically.

---

## Intuition

Imagine you are stage-managing a puppet show. In the first draft you wrote everything on one sheet of paper: "move the knight two inches left, wiggle the dragon's head, draw the knight, draw the dragon." That works fine when you have two puppets. Now imagine you need fifty. The script becomes a wall of crossed-out lines, and every time you add a new puppet type you have to remember every place in the script that touches puppets and add a new branch.

The stage manager's real job is not to do everything personally. It is to hand each puppet a card that says "you know how to move, you know how to appear on stage — do your thing when I call your name." Then the script shrinks to: "for each puppet on stage, tell it to move; for each puppet, tell it to appear." The manager does not need to know whether a puppet is a knight or a dragon. The card (the class) handles the details.

Object-oriented design, applied to games, is exactly that insight: each *thing* in your world carries its own data (position, health, color, speed) and its own verbs (update itself, draw itself). The game loop becomes a thin conductor. It does not ask "are you a Player or an Enemy?" It just says "update" and "draw" to whoever is on the list.

This is not the only valid architecture — later rungs will show you why it eventually cracks — but it is the clearest first step from a chaotic update loop to a structured world. You will spend years working in codebases built on exactly this pattern, and you will also spend years refactoring out of it. Understanding it deeply is the prerequisite for both.

---

## What's Actually Happening

### State lives inside the object

In your L01 game loop, state probably looked something like this:

```python
# Pseudocode — before OO
player_x = 100
player_y = 200
player_health = 3

enemy_x = 400
enemy_y = 200
enemy_alive = True

while running:
    player_x += player_speed
    if player_x > enemy_x - 20:
        enemy_alive = False
    draw_rect(player_x, player_y, BLUE)
    if enemy_alive:
        draw_rect(enemy_x, enemy_y, RED)
```

All the variables are floating free at the top level, nameless flotsam. Every new enemy you add means two more variables. Every new piece of per-entity logic means more interleaved branches. The loop is doing the thinking for every entity simultaneously, in its own voice.

The OO move is to *encapsulate* each entity's state inside an object: bundle the variables with the code that operates on them, and give that bundle a name (the class).

```python
# Pseudocode — after OO
class Player:
    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.health = 3
        self.speed = 2

    def update(self):
        self.x += self.speed

    def draw(self):
        draw_rect(self.x, self.y, BLUE)
```

Now `player.x` is not a global. It belongs to the player. You cannot accidentally overwrite it with enemy logic because enemy logic lives inside the `Enemy` class. This is *encapsulation*: the data and the code that touches it travel together, and the outside world only gets what you explicitly expose.

### Class vs instance

A class is a *blueprint*. An instance is a *building made from that blueprint*. You define `class Enemy` once. You can make ten enemies from it — `Enemy(100, 200)`, `Enemy(300, 150)`, `Enemy(500, 300)` — and each one has its own separate `x`, `y`, `alive` values. Changing one enemy's position does not change another's. The blueprint is shared; the data is private to each instance.

This is the core power. You write the logic once (inside the class) and stamp out as many independent objects as you need.

### The update/draw contract

Game loops need every object to do two things each frame: advance its simulation state, and render itself to the screen. The standard convention is to put these in two methods:

- `update(dt)` — move, apply physics, handle input, check collisions, run AI. `dt` is delta time: how many seconds (or milliseconds) elapsed since the last frame. Using `dt` makes movement frame-rate independent — a topic worth a full detour (see Going Deeper).
- `draw()` (or `render()`) — read the current state and paint to the screen. Draw should be *read-only* with respect to game state: it should not move anything or make decisions, only visualize.

Keeping update and draw separate is not arbitrary style. It lets you run update multiple times per frame (for fixed-timestep physics), skip draw entirely when the window is minimized, or run a headless simulation for tests with no draw calls at all.

### The base class and polymorphism

Here is the problem: your game loop wants to call `update()` on every entity. But your list might contain Players, Enemies, Projectiles, PowerUps, and Turrets. If those are unrelated types, the loop cannot call `update()` on all of them without knowing which type each one is and branching accordingly — exactly what you were trying to escape.

The solution is a *base class* (also called a *superclass* or *parent class*): a common ancestor that declares the `update()` and `draw()` contract without implementing the details.

```python
# Pseudocode
class GameObject:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def update(self, dt):
        pass  # default: do nothing

    def draw(self):
        pass  # default: draw nothing

class Player(GameObject):
    def update(self, dt):
        self.x += 150 * dt   # 150 pixels per second

    def draw(self):
        draw_rect(self.x, self.y, BLUE)

class Enemy(GameObject):
    def update(self, dt):
        self.x -= 80 * dt    # drifts left

    def draw(self):
        draw_rect(self.x, self.y, RED)
```

Now `Player` and `Enemy` both *inherit* from `GameObject`. They share the `x` and `y` attributes from the parent and each *override* `update()` and `draw()` with their own behavior.

The game loop can now hold a single list of `GameObject` references and call `update()` and `draw()` on all of them without any `if isinstance(obj, Player)` checks:

```python
# Pseudocode — the polymorphic game loop
entities = [Player(100, 200), Enemy(400, 200), Enemy(600, 150)]

while running:
    dt = clock.tick()

    for entity in entities:
        entity.update(dt)   # calls Player.update or Enemy.update automatically

    clear_screen()
    for entity in entities:
        entity.draw()       # calls the right draw for each type
```

This is *polymorphism*: the same method call — `entity.update(dt)` — does different things depending on the actual type of the object behind the reference. The loop is blissfully ignorant of the specifics. It just fires the signal and trusts each object to respond correctly.

In statically typed languages (C++, Java, C#, Go with interfaces), you need to declare the base class or interface explicitly, and the compiler enforces that every subclass implements the required methods. In Python the duck-typing system means you can get polymorphism without a base class at all — if an object has an `update` method, you can call it. The base class is still worth writing explicitly because it documents the contract and provides sensible defaults.

```mermaid
classDiagram
    class GameObject {
        +float x
        +float y
        +update(dt)
        +draw()
    }
    class Player {
        +float speed
        +update(dt)
        +draw()
    }
    class Enemy {
        +float speed
        +bool alive
        +update(dt)
        +draw()
    }
    GameObject <|-- Player
    GameObject <|-- Enemy
```
*The loop holds a list of `GameObject` references and calls update/draw on each — polymorphism decides whether Player's or Enemy's version runs.*

### The heterogeneous list

"Heterogeneous" just means "mixed types." Before OO your loop probably had separate lists — `players`, `enemies`, `bullets` — and separate loops over each. With a shared base class you can put everything in one list: `entities`. This makes certain operations much simpler: "update everything," "draw everything," "remove everything that is dead." It also makes spawn order and draw order easy to control — you just control the order in the list.

### Virtual methods (C++ / C# context)

If you are working in C++ or C#, there is an extra detail: methods on a base class are not automatically overridable. You have to mark them `virtual` (C++) or `virtual`/`abstract` (C#) in the base class. If you forget and override a non-virtual method, the language may call the *base* version even through a pointer/reference to the derived type — a subtle, maddening bug.

```cpp
// C++ illustrative example
class GameObject {
public:
    virtual void update(float dt) {}   // virtual = can be overridden
    virtual void draw() {}
    virtual ~GameObject() {}           // always make destructors virtual in polymorphic bases
};

class Player : public GameObject {
public:
    void update(float dt) override { x += 150.0f * dt; }
    void draw() override { /* render player */ }
private:
    float x = 0, y = 0;
};
```

The `override` keyword in modern C++ (C++11 and later) is not required but is strongly encouraged: it tells the compiler "I intend to override a virtual method — shout at me if I got the signature wrong."

In C# and Java, all instance methods are effectively virtual by default (unless the class or method is marked `sealed`/`final`), so this is less of a trap — but the concepts of `virtual`, `override`, and `abstract` are still present and worth knowing.

### Encapsulation and access control

Encapsulation also means deciding what is public and what is private. In most typed languages you annotate fields and methods with access modifiers:

- `public` — anyone can read or write this.
- `private` — only code inside this class can touch it.
- `protected` — this class and its subclasses can touch it.

A common pattern: make data fields `private` and expose them through getter methods or properties. This lets you add validation later (e.g., clamping health to zero when it goes negative) without changing every caller.

In small game jams and prototypes, people often make everything public for speed, and that is fine — but as the codebase grows you will start wishing for the guard rails.

---

## The Workflow (copy this)

This is the repeatable process for converting a flat, imperative game loop into an OO entity system.

**1. Identify your nouns.**
Read your existing loop and highlight every group of related variables: `player_x, player_y, player_health` is one group. `enemy_x, enemy_y, enemy_alive` is another. Each group is a candidate class.

**2. Write the base class first.**
Before writing Player or Enemy, write `GameObject` (or `Entity`, `Actor` — pick a name and be consistent). Give it the common fields every entity shares (position, alive flag) and declare `update(dt)` and `draw()` with empty bodies.

**3. Create subclasses, one at a time.**
For each noun: create a class that inherits from your base, move the relevant state into `__init__` / the constructor, and port the update logic into `update()` and the draw logic into `draw()`. Test after each class — do not convert everything at once and then debug a pile of errors.

**4. Replace bare variables with instances.**
Delete `player_x = 100` and replace it with `player = Player(100, 200)`. Delete `enemy_x = 400` and replace it with `enemy = Enemy(400, 200)`.

**5. Build the entity list.**
Create `entities = [player, enemy]` (or whatever instances you have).

**6. Collapse the loop.**
Replace the per-type update code with `for e in entities: e.update(dt)` and replace the per-type draw code with `for e in entities: e.draw()`. Delete the old branching code.

**7. Run and verify.**
The game should behave identically to before. If it does not, you moved state incorrectly or forgot to port some logic. Compare the old and new loops line by line.

**8. Add a second enemy.**
The real test: instantiate `Enemy(600, 150)` and add it to `entities`. It should appear and move with no additional loop changes. If it does, your polymorphism is working.

---

## Produce the Artifact

Here is the exact exercise. Do it in whatever language you are comfortable with — Python, JavaScript, C#, C++, or GDScript all work. The pseudocode below is close to valid Python but leave out imports and windowing boilerplate for clarity.

**Starting point — the flat loop you are refactoring:**

```python
# BEFORE: single-file flat loop
player_x, player_y = 100, 300
player_speed = 150  # pixels per second

enemy_x, enemy_y = 500, 300
enemy_speed = 80
enemy_alive = True

running = True
while running:
    dt = clock.tick() / 1000.0  # seconds

    # Update player
    keys = get_keys()
    if keys["right"]:
        player_x += player_speed * dt
    if keys["left"]:
        player_x -= player_speed * dt

    # Update enemy
    if enemy_alive:
        enemy_x -= enemy_speed * dt
        if enemy_x < player_x + 20:
            enemy_alive = False

    # Draw
    clear_screen()
    draw_rect(player_x, player_y, 32, 32, BLUE)
    if enemy_alive:
        draw_rect(enemy_x, enemy_y, 32, 32, RED)
```

**Step 1 — write the base class:**

```python
class GameObject:
    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.alive = True

    def update(self, dt):
        pass

    def draw(self):
        pass
```

**Step 2 — write Player:**

```python
class Player(GameObject):
    def __init__(self, x, y, speed):
        super().__init__(x, y)  # call parent constructor
        self.speed = speed

    def update(self, dt):
        keys = get_keys()
        if keys["right"]:
            self.x += self.speed * dt
        if keys["left"]:
            self.x -= self.speed * dt

    def draw(self):
        draw_rect(self.x, self.y, 32, 32, BLUE)
```

Note `super().__init__(x, y)`: you call the parent's constructor so that `self.x`, `self.y`, and `self.alive` are set up. Forgetting this is a classic beginner mistake.

**Step 3 — write Enemy:**

```python
class Enemy(GameObject):
    def __init__(self, x, y, speed, player_ref):
        super().__init__(x, y)
        self.speed = speed
        self.player = player_ref  # reference to the player object

    def update(self, dt):
        if not self.alive:
            return
        self.x -= self.speed * dt
        if self.x < self.player.x + 20:
            self.alive = False

    def draw(self):
        if self.alive:
            draw_rect(self.x, self.y, 32, 32, RED)
```

**Step 4 — assemble the loop:**

```python
player = Player(100, 300, 150)
enemy  = Enemy(500, 300, 80, player)

entities = [player, enemy]

running = True
while running:
    dt = clock.tick() / 1000.0

    for entity in entities:
        entity.update(dt)

    clear_screen()
    for entity in entities:
        entity.draw()
```

**Self-check:** Add a second enemy — `Enemy(700, 300, 60, player)` — and append it to `entities`. Does it appear and move without any other loop changes? If yes, you have a working heterogeneous entity list with polymorphic dispatch. That is the artifact.

**Stretch goal:** Add a `Bullet` class that inherits from `GameObject`, moves to the right, and marks itself `alive = False` when it leaves the screen. Add it to `entities`. Observe that the loop needs zero changes to accommodate it.

---

## Pitfalls

**1. Forgetting to call `super().__init__()` (or the equivalent).**
You define `class Player(GameObject)` and write your own `__init__` but forget `super().__init__(x, y)`. Now `self.x` and `self.y` do not exist. Your draw method crashes with `AttributeError: 'Player' object has no attribute 'x'`.
*Fix:* The first line of every subclass `__init__` should call `super().__init__(...)` with all the arguments the parent needs. Make it a habit so automatic it becomes muscle memory.

**2. Putting game-logic decisions in `draw()`.**
The enemy checks whether it has been hit, updates its health, and plays a sound — all inside `draw()`. Now running headless or skipping a frame corrupts your simulation.
*Fix:* `draw()` reads state; it does not write it. Every decision, state change, and side effect belongs in `update()`. If you find yourself writing `self.health -= 1` inside `draw()`, stop and move it.

**3. Storing position in pixels and confusing update order.**
Player moves at 150 pixels per second. You multiply by `dt` in frames (not seconds). On a 60fps machine your player moves at 2.5 pixels per frame, which feels fine. On a 30fps machine it moves at 5 pixels per frame — twice as fast.
*Fix:* Ensure `dt` is in seconds (divide milliseconds by 1000). Speed values are "pixels per second." Movement is `self.x += self.speed * dt`. The result is frame-rate independent.

**4. Using `isinstance()` checks inside the loop.**
Your loop works until you need to do something special for the Player, so you write `if isinstance(entity, Player): handle_input(entity)`. Then you add another special case for Enemy. The loop fills with type checks and you have undone the polymorphism.
*Fix:* The right OO move is to push the special behavior back into the class. If only the Player should handle input, put `handle_input()` inside `Player.update()`. The loop stays clean.

**5. Mutating `entities` while iterating over it.**
An enemy dies and you write `entities.remove(enemy)` inside the loop that is currently looping over `entities`. In Python this silently skips elements; in other languages it may crash or produce undefined behavior.
*Fix:* Collect dead entities in a separate list during the update pass and remove them after the loop finishes. A common pattern:

```python
for entity in entities:
    entity.update(dt)

entities = [e for e in entities if e.alive]
```

**6. Giving the base class too much concrete behavior.**
You put player-specific collision logic in `GameObject` because "all objects might collide eventually." Now every object has collision overhead, and subclasses are forced to override or undo behavior they do not need.
*Fix:* Keep the base class thin. It declares the contract (`update`, `draw`) and holds only truly universal state (position). Specific behaviors belong in the subclasses or in separate components (a topic for Rung 4 and beyond).

**7. Deep inheritance: adding a `FlyingEnemy` that inherits from `Enemy`.**
You need an enemy that flies, so you make `class FlyingEnemy(Enemy)`. Then you need a flying enemy with a shield, so `class ShieldedFlyingEnemy(FlyingEnemy)`. Three rungs deep and you are already in trouble. Changing `Enemy` might break `FlyingEnemy`, changing `FlyingEnemy` might break `ShieldedFlyingEnemy`, and adding "FlyingShieldedBoss" requires yet another class in the tree.
*Fix:* This is the Inheritance Trap, and it is exactly what Rung 3 is about. For now, keep the hierarchy to one level deep: `GameObject → Player`, `GameObject → Enemy`. Resist the urge to subclass your subclasses.

---

## Terms Used

- **Class** — A blueprint that defines a category of objects: the fields they have and the methods they expose. The class itself is not an object; it is the description of one.

- **Instance** — A concrete object created from a class. `Player(100, 200)` creates one instance of the `Player` class. Two instances have independent copies of their fields.

- **Encapsulation** — Bundling data and the code that operates on that data together inside a class, and controlling what the outside world can see. Reduces the chance that unrelated code accidentally corrupts your object's state.

- **State** — The current values of an object's fields at a given moment. `(self.x = 240, self.y = 300, self.health = 2)` is an enemy's state.

- **Behavior** — What an object can do; defined by its methods. `update()` and `draw()` are behaviors.

- **Update method** — The method called each frame to advance an object's simulation: move it, run AI, consume input, handle timers. Should not call any rendering API.

- **Draw method** — The method called each frame to render an object to the screen. Should read state only, never write it.

- **Base class (superclass / parent class)** — A class that other classes inherit from. Defines the common interface and shared state. In a game entity system, this is often `GameObject`, `Entity`, or `Actor`.

- **Subclass (derived class / child class)** — A class that inherits from a base class. It gets the base class's fields and methods and can override them with its own implementations.

- **Inheritance** — The mechanism by which a subclass automatically receives the fields and methods of its parent class without rewriting them.

- **Override** — To replace a method from the parent class with a new implementation in the subclass. The subclass method has the same name and signature but different body.

- **Polymorphism** — The ability to call the same method on objects of different types and get type-specific behavior. Calling `entity.update(dt)` on a list that contains Players and Enemies will call each class's own implementation.

- **Virtual method** — In C++ and similar languages, a method marked `virtual` on the base class so that the correct override is called even when you hold the object behind a base-class pointer. In Python all methods are effectively virtual.

- **Heterogeneous list** — A list (or array) that holds objects of different types, unified by a shared base type or interface. `entities = [Player(...), Enemy(...), Enemy(...)]` is a heterogeneous list.

- **Delta time (dt)** — The time elapsed since the last frame, typically in seconds. Multiplying speed by dt makes movement frame-rate independent.

- **Access modifier** — A keyword (`public`, `private`, `protected`) that controls which code can read or write a field or call a method.

- **Constructor** — The special method called when a new instance is created (`__init__` in Python, same name as class in C++/C#/Java). Responsible for setting initial state.

- **`super()`** — A reference to the parent class, used to call the parent's version of a method — most commonly the constructor — from within a subclass.

---

## Going Deeper

Before you move on to Rung 3, practice these things until they feel mechanical:

**Practice 1 — Add a third entity type.**
Write a `Coin` class that inherits from `GameObject`, sits at a fixed position, draws as a yellow circle, and marks itself `alive = False` when the player gets within 30 pixels. Add several coins to `entities`. Verify the loop still has no type-specific code.

**Practice 2 — Frame-rate independence.**
Run your loop deliberately at two different frame rates (cap it at 30fps, then 120fps). Confirm the player moves the same distance per second both times. If it does not, you have a dt bug — find and fix it.

**Practice 3 — The draw-order problem.**
Notice that entities draw in list order. What happens when an enemy overlaps the player? Which one appears on top? Experiment with reordering `entities`. Then think about how you would sort by y-coordinate to fake depth in a top-down game. You do not need to implement it yet — just observe the issue.

**Practice 4 — Read about the Entity-Component-System pattern.**
Search for "ECS game architecture" or "entity component system explained." You do not need to understand it fully yet — just get a feel for the vocabulary. You will see why OO hierarchies strain at scale.

**For reference reading:** Most game programming books cover this ground in early chapters. "Game Programming Patterns" by Robert Nystrom (free online at gameprogrammingpatterns.com) has a chapter called "Game Loop" you already know, and the next relevant chapters are "Update Method" and "Component." They are short and densely practical.

---

The object-oriented entity model is the foundation of almost every game you have ever played. Unity's `MonoBehaviour` is exactly this pattern: a base class with `Update()` and rendering hooks, subclassed into every component you write. Godot's `Node` system is a variation. Unreal's `AActor` is another. Even ECS engines, which deliberately move *away* from this model, are reacting to the problems that arise when you push OO too far.

Those problems are exactly what Rung 3 is about. You have built a beautiful flat hierarchy — `GameObject → Player`, `GameObject → Enemy`, `GameObject → Coin` — and it is clean and readable. Now imagine you need a `FlyingEnemy` that is like `Enemy` but moves in two axes. And a `ShieldedEnemy` that is like `Enemy` but absorbs one hit. And a `FlyingShieldedEnemy`. You feel the urge to start subclassing your subclasses. Rung 3 shows you why that urge leads somewhere painful, and what to do instead.
