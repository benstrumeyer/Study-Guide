# L07 — Defining the World as Data: Type Object, Flyweight, Prototype, and Subclass Sandbox

> **The spreadsheet is the game designer's programming language**: stop encoding "what kind of thing is this" in class hierarchies and start encoding it in tables that anyone can edit.

**Tier:** Advanced  ·  **Lesson handle:** Design a monster system where new monster 'breeds' (HP, sprite, attack) are added by editing a data table rather than writing classes (Type Object), back the shared sprite/mesh with a Flyweight so ten thousand instances share one copy, and sketch a Subclass Sandbox base class that exposes a curated set of safe operations to designers.

---

## Intuition

Picture a trading-card game. Every card has a name, a mana cost, an attack value, a defense value, and some flavor text. New cards ship with every expansion — hundreds of them per year. Now imagine the engineering strategy where every card is its own C++ class: `class FlameThrower : public Card`, `class IceDrake : public Card`, `class FungalGrowth : public Card`. That is thousands of classes, each with a constructor that hardcodes its own numbers. Adding a new card means a programmer writes code, the build pipeline runs for twenty minutes, and the QA team tests a new binary. A game designer who wants to nudge Flame Thrower's attack value from 3 to 4 has to file a ticket and wait a sprint.

Now imagine the other way: one `Card` class, and a spreadsheet with a row per card. Each row has columns for name, mana, attack, defense, flavor. The code reads the spreadsheet at startup, creates one `CardType` object per row, and every card instance in the game just holds a pointer to its type. Adding a new card is editing a row. Tweaking a value is editing a cell. The designer can hot-reload while the game is running and see results instantly.

That spreadsheet-driven approach is exactly what the **Type Object** pattern gives you. Robert Nystrom introduces it in *Game Programming Patterns* (free online at gameprogrammingpatterns.com) as the answer to the question: "what do you do when you want the *kinds* of your objects to be first-class data?" It sits alongside **Flyweight**, which is the answer to "how do you share the heavy shared data that all instances of the same kind need without paying for it N times?" And it pairs with **Subclass Sandbox**, which is the answer to "how do you let designers author behavior variations without giving them the keys to the whole engine?"

Think of it this way. A zoo has many lions. Each lion is an individual animal with its own hunger level, position, and health. But every lion shares a species definition: "Panthera leo — carnivore, 190 kg, nocturnal." The species definition is the **type object**. The individual animal is the **instance**. The species description printed on a placard and shared by every lion exhibit is the **flyweight**: one copy in memory, referenced by all. And if you hire a zookeeper and want to constrain what they can do — "you may feed the animals, call for a vet, and lock the enclosure, but you may not open the outer gate directly" — that curated set of safe operations is the **subclass sandbox**.

---

## What's Actually Happening

### Type Object: Breeds as Data

The core problem Type Object solves is the **combinatorial class explosion** that happens when you try to model "kinds of things" as subclasses.

Suppose your RPG has monsters. Monsters differ in max HP, attack damage, sprite, loot table, and AI behavior. You start with three monster types and write three subclasses. Then the designer wants twelve new ones. Then they want to mix and match: a fast goblin, a slow goblin, a poisonous goblin, a fire goblin — suddenly you are looking at a combinatorial product of traits. If you keep subclassing, you end up with `FastPoisonousFireGoblin extends FastPoisonousGoblin extends FastGoblin extends Goblin`, and every new variant requires a programmer.

Type Object breaks this by separating **type-level state** from **instance-level state**.

- **Type-level state** is everything that is the same for every individual of that kind: max HP, base attack, sprite path, name string, sound effect paths. This lives in a `MonsterType` (or `MonsterBreed`, or whatever you call it) object. You create exactly one `MonsterType` per breed.
- **Instance-level state** is everything that varies per individual: current HP, current position, current target, inventory. This lives in the `Monster` object. Each live monster in the game world is one `Monster` instance.

The `Monster` holds a pointer (or reference) to its `MonsterType`. When it needs to know its max HP, it asks its type. When it needs to know its position, it knows it itself.

```
// Pseudocode — illustrative, not a specific engine's API

struct MonsterType {
    string name;
    int    maxHp;
    int    attackDamage;
    string spritePath;
    string soundHit;
    string soundDie;
    float  moveSpeed;
};

class Monster {
public:
    Monster(const MonsterType* type)
        : type_(type), currentHp_(type->maxHp), position_({0,0}) {}

    void takeDamage(int amount) {
        currentHp_ -= amount;
        if (currentHp_ <= 0) die();
    }

    const string& name()    const { return type_->name; }
    int           maxHp()   const { return type_->maxHp; }
    int           attack()  const { return type_->attackDamage; }

private:
    const MonsterType* type_;
    int   currentHp_;
    Vec2  position_;
};
```

Now add a new monster breed by inserting a row in a JSON or CSV file, not by writing a class. The loading code deserializes each row into a `MonsterType` and stores it in a registry:

```
// Data file (monsters.json) — edited by designers, not programmers
[
  { "name": "Goblin",     "maxHp": 30,  "attackDamage": 8,  "spritePath": "goblin.png",     "moveSpeed": 2.5 },
  { "name": "Troll",      "maxHp": 120, "attackDamage": 25, "spritePath": "troll.png",      "moveSpeed": 1.0 },
  { "name": "Fire Drake", "maxHp": 80,  "attackDamage": 40, "spritePath": "firedrake.png",  "moveSpeed": 3.0 }
]
```

At startup you parse this, build a `map<string, MonsterType>` registry, and hand out const pointers as needed. Spawning a goblin is `new Monster(registry["Goblin"])`. Adding a Poison Drake is editing the JSON.

#### Inheritance Between Types

One of the best features of Type Object — one Nystrom highlights — is that types themselves can form a small hierarchy. A "Fire Goblin" type might delegate to a "Goblin" base type for any fields it does not override. This gives designers a lightweight composition model without touching code:

```
// types.json
[
  { "id": "goblin",      "maxHp": 30, "attackDamage": 8,  "spritePath": "goblin.png" },
  { "id": "fire_goblin", "parent": "goblin", "attackDamage": 15, "spritePath": "fire_goblin.png" }
]
```

The `MonsterType` loader checks: if a field is absent, look it up from the parent type. Fire Goblin inherits `maxHp: 30` from Goblin, overrides `attackDamage` and `spritePath`. This is exactly the prototype-chain concept that JavaScript uses for objects, and it is genuinely powerful for content authoring. Nystrom notes this connection explicitly — Type Object with parent delegation is essentially a manually-implemented prototype system.

```mermaid
classDiagram
    class MonsterType {
        +string id
        +int maxHp
        +int attackDamage
        +Texture sprite
        +MonsterType parent
        +getMaxHp() int
    }
    class Monster {
        +MonsterType type
        +int currentHp
        +Vec2 position
        +takeDamage(amount)
    }
    Monster --> MonsterType : holds a reference
    MonsterType --> MonsterType : parent delegation
```

*Every live `Monster` points at one shared `MonsterType`; `fire_goblin` resolves its missing fields by walking up to its `goblin` parent.*

---

### Flyweight: One Copy of Heavy Shared Data

Type Object solves the "who defines the kind" problem. Flyweight solves the "this shared data is expensive and we have ten thousand instances" problem.

Nystrom describes Flyweight (drawing from the classic Gang of Four pattern) as splitting an object's state into **intrinsic** and **extrinsic** parts:

- **Intrinsic state**: context-independent, shared, immutable per-type. The sprite texture, the mesh geometry, the material, the collision shape definition. Every goblin uses the same sprite sheet. Storing it once and referencing it from all goblins is Flyweight.
- **Extrinsic state**: context-dependent, per-instance. Position, rotation, current animation frame, health. Each goblin owns its own copy.

In practice, if your `MonsterType` stores the actual loaded `Texture*` or `Mesh*` object (not just the path), then *the type object is already acting as a flyweight*. Every `Monster` that points to the same `MonsterType` is sharing those heavy GPU-resident resources through that single type object. You do not need a separate pattern object — the shapes overlap.

The Flyweight pattern becomes explicitly visible when you need to share data across objects that are not the same "type" in your domain sense, or when the shared data is something other than type state. The canonical game example in Nystrom's book is a tile-based terrain system: every grass tile on a map shares one `TerrainType` object that holds the texture, the movement cost, and the is-water flag. A 512×512 map has 262,144 tiles but only a handful of terrain types. Without Flyweight you might store a full `Terrain` struct per tile including the texture reference; with Flyweight each tile cell is a tiny `uint8_t` index into a terrain-type table.

```
// Flyweight terrain example (pseudocode)
struct TerrainType {
    Texture* texture;       // intrinsic — shared
    int      moveCost;      // intrinsic — shared
    bool     isWater;       // intrinsic — shared
};

class World {
public:
    const TerrainType* tileAt(int x, int y) const {
        return &terrainTypes_[grid_[x][y]];
    }

private:
    TerrainType terrainTypes_[NUM_TERRAIN_TYPES];  // tiny table
    uint8_t     grid_[WIDTH][HEIGHT];              // one byte per tile
};
```

A 512×512 grid with `uint8_t` cells is 256 KB. The same grid with a naive per-tile struct holding a Texture pointer and two more fields might be 4–8 MB — and you still only have a few unique textures loaded. The Flyweight keeps memory proportional to the number of *distinct* types, not the number of *instances*.

#### Intrinsic vs. Extrinsic: The Discipline

The discipline Flyweight demands is clarity about what is intrinsic and what is extrinsic. It breaks silently if you put mutable per-instance state into the shared type object (now all instances share a single current health bar, which is not what you want). Keep the rule strict: intrinsic data is *never* mutated after construction.

---

### Prototype and Cloning: Data-Driven Spawners

The **Prototype** pattern addresses a related question: when you want to spawn a new object that starts as a copy of some template, what is the best mechanism?

In Nystrom's treatment, Prototype in games usually appears not as the classic GoF class-hierarchy trick (`clone()` virtual method on a base class) but as a **data-driven spawner**: you describe a "template instance" in data, and the spawner copies that template to create a live instance.

This is the design you see in many action RPGs: a chest might have a "loot table template" that is itself described as a data record. When the chest opens, it clones the template and randomizes from it. In Unity, `GameObject` prefabs are the mainstream realization of this idea — a prefab is a serialized template instance. Instantiating a prefab is a clone operation.

The interesting wrinkle is how Prototype interacts with Type Object and Flyweight. In a pure Type Object system, you might not need Prototype at all: spawning a goblin is `new Monster(goblinType)`, not `goblinTemplate.clone()`. But if your instances need to carry default per-instance state that varies by template — "this particular chest always starts with 3 health potions, that is a per-instance default, not a per-type definition" — then you layer a prototype template on top of the type. The template is an instance that holds those defaults; cloning it produces a live instance with the right starting state; the live instance still points at its type for shared heavy data.

The practical takeaway: use Type Object + Flyweight for shared type-level data; use Prototype-style template records when you need default per-instance starting state that differs between spawn points.

---

### Subclass Sandbox: A Safe Toolbox for Designer-Authored Behavior

Type Object and Flyweight handle data. But games also need behavioral variation: goblins might flee when below 20% HP, fire drakes might enrage and charge. You could encode all behavior rules in the data table (a "behavior flags" column), but complex behavior quickly exhausts what a flat data table can express. At some point, you want behavior that is authored as logic.

The **Subclass Sandbox** pattern gives you a disciplined way to let designers (or scripters) write behavioral subclasses without giving them unconstrained access to the engine internals.

Nystrom describes the pattern as: define a base class that exposes a rich set of *protected* operations — things like "play this sound", "spawn this particle", "deal damage to nearby enemies", "apply a status effect". Subclasses override a `superpower()` or `activate()` or `update()` method and build their behavior by composing those protected operations. The base class never exposes raw pointers to the audio engine, the physics system, or the renderer directly. It wraps those systems behind a curated API.

```
// Subclass Sandbox (pseudocode)
class Skill {
public:
    virtual void activate(Monster* caster) = 0;

protected:
    // Safe toolbox — all the things a subclass is allowed to do
    void dealDamage(Monster* target, int amount);
    void healCaster(Monster* caster, int amount);
    void spawnProjectile(Vec2 origin, Vec2 direction, ProjectileType type);
    void playSound(SoundId id);
    void spawnParticles(ParticleEffect effect, Vec2 position);
    void applyStatusEffect(Monster* target, StatusEffect effect, float duration);
};

// Designer-authored subclass — only uses the protected toolbox
class FireBreathSkill : public Skill {
public:
    void activate(Monster* caster) override {
        playSound(SoundId::FIRE_BREATH);
        spawnParticles(ParticleEffect::FIRE_CONE, caster->position());
        for (Monster* nearby : caster->nearbyEnemies(5.0f)) {
            dealDamage(nearby, 40);
            applyStatusEffect(nearby, StatusEffect::BURNING, 3.0f);
        }
    }
};
```

The protected methods are thin wrappers that route to the real engine systems. A designer subclassing `Skill` can produce a huge variety of behaviors by composing these operations, but they cannot directly call `AudioEngine::instance().loadFileRaw(...)` or corrupt the physics state — those surfaces are hidden.

#### Why Not Just Let Them Call Anything?

The sandbox constraint is not condescension; it is an interface contract that protects both sides. From the engine side: the base class can ensure that sounds are played through the proper mixer channel, that damage is logged for the kill-credit system, that particle spawns are budgeted. From the designer side: the toolbox is documented and finite. A designer authoring a new skill knows exactly what they can do, and they do not accidentally break the leaderboard tracker because they called the wrong damage function.

In practice, Subclass Sandbox pairs naturally with Bytecode (the next frontier, covered in L09) and with scripting languages: instead of C++ subclasses, the "safe toolbox" becomes a scripting API that Lua or Python code calls. The idea — curate a bounded set of operations, hide the engine internals — is the same regardless of whether the caller is a C++ class or a Lua script.

---

### Connecting the Patterns

These four patterns are not independent; they form a layered stack for data-driven content:

1. **Type Object** — define breeds/kinds as data rows, not subclasses. One `MonsterType` per breed, many `Monster` instances per type.
2. **Flyweight** — keep the heavy shared data (textures, meshes, sound buffers) in the type object and share it across all instances. Pay once, not N times.
3. **Prototype** — when instances need default per-instance starting state that varies by spawn template, describe templates as data and clone them. Works alongside (not instead of) Type Object.
4. **Subclass Sandbox** — when behavioral variation cannot be expressed as pure data, let behavior subclasses be authored against a curated protected API rather than raw engine internals.

Together they move almost all content authoring — "what monsters exist, what they look like, what they cost in memory, what they do" — out of programmer code and into data and bounded scripting surfaces.

---

## The Workflow (copy this)

Here is a concrete, reproducible procedure for applying these patterns to a new system:

**Step 1: Audit what is type-level vs. instance-level.**
List every field in your current entity. Ask for each: "Is this the same for every individual of this kind, or does it vary per individual?" Same-for-all goes in the type object. Varies-per-individual stays on the instance.

**Step 2: Define the type struct.**
Create a plain data struct (no virtual methods needed) for the type-level fields. Keep it immutable after construction. Give it an `id` or `name` field so it can be looked up by key.

**Step 3: Build a registry.**
Write a loader that reads your data file (JSON, CSV, XML, custom binary) and populates a `map<string, TypeObject>` or flat array. Load this at startup (or stream it asynchronously). Expose a `const TypeObject* lookup(const string& id)` function.

**Step 4: Update the instance class.**
Replace any hardcoded type-level fields on the instance with a pointer/reference to the type object. Delegate reads to the type: `int maxHp() { return type_->maxHp; }`.

**Step 5: Identify the heavy shared resources.**
In the type struct, any field that holds a loaded resource (texture, mesh, sound buffer) is a flyweight-shared resource. Ensure the type struct owns these objects (or holds counted references to pooled resources) and that instances never duplicate them.

**Step 6: Add parent-delegation if needed.**
If your types will naturally form families (fire_goblin extends goblin), add a `parent` pointer to the type struct and implement fallback lookup: if a field is unset, return the parent's value. Apply this recursively with a reasonable depth cap (avoid cycles).

**Step 7: Define the prototype templates (if needed).**
For spawn points or loot tables that need default per-instance starting state beyond what the type provides, define template data records in your data file. The spawner reads the template, constructs an instance, and applies template overrides on top of the type defaults.

**Step 8: Define the Subclass Sandbox base.**
Identify the behavioral variation points that cannot be expressed as data flags. Create a base class (or scripting API table) with a single override point (`activate`, `update`, `onDeath`, etc.) and a protected toolbox of safe engine operations. Route all engine access through those wrappers.

**Step 9: Wire up hot-reload (optional but high-value).**
If your runtime can watch the data file for changes and reload the type registry, designers get near-instant feedback without restarting the game. Instance objects that hold a pointer to the type object automatically see the updated data on the next frame without needing to be rebuilt.

**Step 10: Document the data schema.**
Write a schema comment or schema file (JSON Schema, a CSV header with a data dictionary comment, whatever fits your pipeline) so designers know every column's meaning, type, valid range, and default. This replaces a programmer having to explain what every magic number means.

---

## Produce the Artifact

Your lesson handle is: design a monster system where new breeds are added by editing a data table (Type Object), the shared sprite/mesh is backed by a Flyweight, and a Subclass Sandbox base class exposes a curated toolbox to designer-authored subclasses. Walk through it now.

### Part A: The Type Object Layer

Start with your data file. Define at minimum these columns: `id`, `name`, `maxHp`, `attackDamage`, `spritePath`, `moveSpeed`. Add a `parent` column that is optional. Write at least three rows: a base `goblin`, a `troll`, and a `fire_goblin` that inherits from `goblin` and overrides only `attackDamage` and `spritePath`.

Now write the `MonsterType` struct in pseudocode or whatever language you are using. Include a `const MonsterType* parent` field (null for root types). Write a `getMaxHp()` accessor that returns `maxHp` if set, otherwise delegates to `parent->getMaxHp()`.

Write a `MonsterTypeRegistry` class with:
- `void loadFromFile(const string& path)` — parses the data file, constructs `MonsterType` objects, resolves parent pointers.
- `const MonsterType* get(const string& id) const` — returns a const pointer, null if not found.

Write the `Monster` class with a constructor that takes `const MonsterType*`, stores it, and initializes `currentHp` to `type->getMaxHp()`. Expose `name()`, `attack()`, `maxHp()` as delegating getters, and `currentHp` as its own field.

Verify: can you add a new monster breed by adding one row to the data file without touching any `.cpp` or `.h` file? If yes, you have Type Object working.

### Part B: The Flyweight Layer

Look at `MonsterType.spritePath`. Right now it is a string. Change it to `Texture* sprite` (or `shared_ptr<Texture>`). The registry, when it loads a type, loads the texture from `spritePath` and stores the pointer in the type struct. If two types share the same `spritePath` value, the registry detects this and stores the same `Texture*` in both — one texture in GPU memory, two types referencing it.

Write a helper in the registry: `Texture* loadOrShare(const string& path)` that checks a `map<string, Texture*>` cache before loading. If the path is already cached, return the existing pointer. If not, load it, cache it, return it.

Verify: instantiate ten thousand `Monster` objects of the same type. Count how many distinct `Texture*` values exist across all instances — there should be exactly one per unique sprite path, regardless of instance count. You have Flyweight working.

### Part C: The Subclass Sandbox Layer

Define a `Skill` abstract base class. It has one pure virtual method: `virtual void activate(Monster* caster) = 0`. In the protected section, add these methods (implement as stubs that forward to your engine systems):

- `void dealDamage(Monster* target, int amount)` — apply damage, fire combat log event, award kill credit if lethal.
- `void applyBurn(Monster* target, float duration)` — attach a burn status component, register with the tick system.
- `void playSound(const string& soundId)` — look up the sound in the audio manager and play it through the combat channel.
- `void spawnParticles(const string& effectId, Vec2 position)` — request a particle burst from the VFX pool.

Now write two concrete subclasses:

`BasicAttackSkill` — calls `dealDamage(nearestEnemy, caster->attackDamage())` and `playSound("hit_generic")`.

`FireBreathSkill` — calls `playSound("fire_breath")`, `spawnParticles("fire_cone", caster->position())`, then loops over nearby enemies within range 5.0 and calls `dealDamage` and `applyBurn` on each.

Notice that neither subclass ever touches the `AudioManager` class directly, never calls `ParticleSystem::getInstance()`, never dereferences the physics engine pointer. All engine contact goes through the protected wrappers.

Verify: can a designer add a new skill behavior by subclassing `Skill` and composing only the protected toolbox calls? Is there any way for a subclass author to accidentally corrupt the audio mixer's channel routing or break the kill-credit system? If the answers are "yes" and "no" respectively, you have Subclass Sandbox working.

### Tying It Together

Add a `skillId` column to your monster data table. Store a `Skill*` on each `MonsterType` (resolved from a skill registry keyed by the string id). When a monster attacks, it calls `type_->skill->activate(this)`. New monsters get new behaviors by (a) writing a new `Skill` subclass in code, or (b) pointing an existing breed's `skillId` at an existing skill. New breeds that combine existing skills require zero new code.

---

## Pitfalls

1. **Putting mutable state on the type object.**
If you store `currentHp` or `currentTarget` in `MonsterType`, all instances share one health bar. Every goblin on the map will have the same HP. This is the most common Type Object mistake for newcomers.
*Fix:* Audit the type struct on every change. If a field can differ between two live instances of the same breed, it does not belong in the type struct. Only truly shared, read-after-construction data goes there.

2. **Forgetting to cap parent-chain depth.**
If your type data has a cycle (A's parent is B, B's parent is A), delegating lookups will infinite-loop. Broken data files can introduce cycles.
*Fix:* When resolving parent pointers in the registry loader, detect cycles with a visited set and fail fast with an error message. Alternatively, cap delegation depth at a small constant (four levels is usually plenty) and log a warning if you hit it.

3. **Loading the same texture multiple times despite the Flyweight intent.**
If you forget to check the cache before loading, each `MonsterType` with the same `spritePath` loads its own copy of the texture. You get the right behavior but waste GPU memory.
*Fix:* Make `loadOrShare` the only path to texture creation in the registry. Conduct a post-load audit: log all loaded textures and flag any two types with the same `spritePath` that have different `Texture*` values.

4. **Exposing too much surface area in the Subclass Sandbox toolbox.**
If `dealDamage` is protected but you also expose `getPhysicsWorld()` because one skill needed it, you have broken the sandbox. Now any subclass author can do anything with the physics world.
*Fix:* When a subclass needs something the toolbox does not offer, add a new narrow protected method for that exact capability. Never expose the underlying system object. "I needed to apply a knockback, so I added `applyKnockback(target, direction, force)`" is the right move; "I needed to apply a knockback, so I added `getPhysicsWorld()`" is the wrong one.

5. **Making the data schema implicit.**
If your data format is CSV with no header documentation and you rely on column order, onboarding new designers is painful and mistakes are silent.
*Fix:* Use a format that is self-describing (JSON with named keys, or a CSV with a documented header row and a companion data dictionary). Consider validating the file at load time with a schema checker and printing clear errors for invalid rows rather than silently using zero values.

6. **Treating Type Object as the cure for all behavioral variation.**
Type Object handles data variation beautifully. It handles behavioral variation only up to a point — you can have a `behaviorId` string that resolves to a class, but the classes still have to exist. Designers who want truly novel behavior still need programmers (or a scripting system).
*Fix:* Know the boundary. Type Object is for content; Subclass Sandbox (and eventually Bytecode/scripting) is for behavior. Use both together. Do not try to encode complex AI decision trees as CSV columns.

7. **Hot-reload leaving stale instance pointers.**
If you reload the type registry at runtime and replace all `MonsterType` objects with new ones, every live `Monster` holding an old `MonsterType*` is now pointing at freed memory.
*Fix:* Either (a) use reference-counted handles (`shared_ptr`) so old instances keep the old type alive until they die and new spawns get the new type, or (b) do a full flush-and-restart of the affected entity pool on reload, or (c) have instances hold a string key and resolve the type pointer each frame (slower, but simple). Choose the strategy before implementing hot-reload, not after a segfault.

---

## Terms Used

- **Type Object** — A pattern where "kinds" or "breeds" of entities are represented as first-class data objects rather than as subclasses. One type object per breed; many instances per type. Enables content authoring without code changes.

- **Instance-level state** — Data that belongs to one particular individual: current HP, position, target. Stored on the instance, not the type.

- **Type-level state** — Data that is the same for every individual of a given breed: max HP, sprite path, name, attack values. Stored on the type object and shared by all instances.

- **Flyweight** — A pattern that minimizes memory use by sharing as much data as possible between similar objects. Splits state into intrinsic (shared, immutable per-type) and extrinsic (per-instance, context-dependent).

- **Intrinsic state** — The shared, context-independent part of a Flyweight: textures, meshes, terrain costs. Lives in the flyweight object.

- **Extrinsic state** — The per-instance, context-dependent part of a Flyweight: position, current animation frame, health. Passed in by the caller or stored in the instance.

- **Prototype (data-driven)** — In game contexts, a template instance whose fields are described in data; spawning an entity from a prototype means copying its data as a starting point. Distinct from (but related to) the GoF Prototype class-hierarchy pattern.

- **Clone** — The operation of creating a new object whose initial state is a copy of a template object.

- **Subclass Sandbox** — A pattern where a base class exposes a rich set of protected operations (the "toolbox") and defines one override point. Subclasses author behavior by composing toolbox operations, never by touching engine internals directly.

- **Protected operations / toolbox** — The curated set of methods on a Subclass Sandbox base class that subclasses are permitted to call. Each method wraps one specific, safe capability.

- **Type registry** — A data structure (usually a map keyed by string ID) that holds one instance of each type object and provides O(1) or O(log n) lookup by name.

- **Parent delegation** — In Type Object with inheritance, the mechanism by which a child type falls back to its parent type's values for fields it does not override. Analogous to a prototype chain.

- **Data-driven** — A design philosophy where behavior and content are controlled by external data (files, databases, tables) rather than by hardcoded values in source code. Enables content changes without recompilation.

- **Hot-reload** — The ability to update data files and see the effects in a running game session without restarting. Requires care to avoid stale pointers into replaced type objects.

- **Content authoring** — The process by which designers create and tune game content (monsters, items, levels, skills). Data-driven systems move this process out of code.

- **Spawner** — A game object or system responsible for creating new live instances of entities, often by looking up a type from the registry and constructing an instance from it.

---

## Going Deeper

**Before the next rung:**

- Read the Type Object, Flyweight, Prototype, and Subclass Sandbox chapters in Robert Nystrom's *Game Programming Patterns* (gameprogrammingpatterns.com — free). Pay attention to Nystrom's discussion of when *not* to use each pattern; the tradeoffs sections are where the real engineering judgment lives.

- Pick one entity in a game you have worked on or are working on. List its fields. Sort them into type-level and instance-level. If it is a monolithic class, sketch what the split would look like. You do not have to implement it; the exercise of categorizing fields builds the intuition.

- If you use Unity: look at ScriptableObjects, which are Unity's first-class mechanism for Type Object. A `MonsterBreedSO : ScriptableObject` with serialized fields is exactly the pattern. Prefabs are the Prototype mechanism. Understand how Unity's serialization system connects these to the Inspector so designers can edit them without code.

- If you use Unreal Engine: look at Data Tables (UDataTable) and Data Assets (UDataAsset). Data Tables are literally spreadsheet-rows-as-structs, exactly Type Object. Primary Data Assets support async loading via the Asset Manager, which handles the Flyweight concern for large assets.

- Implement the Subclass Sandbox protection consciously: write a skill, discover that it needs one thing the toolbox does not provide, and practice adding a narrow new protected method rather than exposing the underlying system. Do this three times and the discipline becomes habit.

- Consider the boundary between data and behavior. Try to express a simple AI rule ("flee when below 20% HP") as a data flag first. Then try something that cannot fit in a flat table — a skill that chains three effects with a delay between them. Notice where data tables stop being sufficient. That boundary is where scripting (Bytecode, Lua, GDScript) takes over, which the later rungs address.

Data-driven content systems are what separate hobbyist game engines from shipping titles. A solo developer can hardcode everything and ship; a team of thirty cannot. Learning to think in "what is data and what is code" is one of the most transferable skills in game engineering — the same reasoning appears in configuration management, in infrastructure-as-code, in machine learning feature pipelines. Wherever you work after game dev, you will use this mental model.

The next rung — **L08: Spatial Partition** — steps back from the "how do we define things" question and confronts the "how do we find things" question. When your data-driven world contains ten thousand goblins spread across a large map, querying "which goblins are within five units of the player" by iterating the full list every frame costs O(N) time for every entity that needs spatial awareness. That blows frame budgets fast. Spatial Partition gives you data structures — grids, quadtrees, BSPs, k-d trees — that reduce neighbor queries to O(1) or O(log N) by organizing entities by position. The Flyweight terrain grid from this lesson — one byte per cell, shared terrain type objects — is in fact a simple spatial partition: it organizes terrain by position so you can look up tile properties in O(1) without scanning every tile. L08 formalizes and extends that idea to moving entities, projectiles, and AI perception systems.
