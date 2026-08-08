# L09 — The Game Without Recompiling: Data-Driven Design, Serialization, and Saves

> **Content is not code**: the moment you stop hard-coding numbers and start loading them from files, your game grows a nervous system that anyone — not just programmers — can tune.

**Tier:** Expert  ·  **Lesson handle:** Move hard-coded enemy/item stats out into data files so designers can tune the game without recompiling, then implement save/load that serializes the minimal authoritative state and survives a schema change via a version field and migration.

---

## Intuition

Imagine a restaurant. The kitchen (your engine, your systems) never changes its equipment or its cooking techniques. But the menu changes every season. The chef does not weld new burners to the stove every time the menu shifts — they just hand the line cook a new recipe card.

Hard-coded game stats are the stove with the menu engraved on it. Every time the designer wants to change a goblin's hit points, a programmer has to open a `.cpp` or `.cs` file, edit a literal, recompile, wait, test, commit. That is absurd and expensive. In a real production, designers vastly outnumber programmers, and they need to iterate ten times for every once the programmer touches the build. Data-driven design gives designers their own recipe cards — JSON files, spreadsheets, scriptable objects, Lua tables, whatever format the pipeline supports — that the engine loads at startup. The kitchen never has to change. Only the cards do.

Save systems extend this idea in the other direction: instead of baking the world's state into the executable, you serialize a snapshot of what matters at runtime — who has what item, which door is open, how much health the player has — and write it to disk. Reload means reading that snapshot back and reconstructing the world from it. The challenge is that the snapshot format changes over time as the game grows. A save file from version 1 should still load in version 2, or the players who bought your early-access launch will be furious.

Both problems share a root idea: **separate durable, versioned data from ephemeral, in-memory state**. Master this and you gain a game that designers can tune daily, a modding surface that players can extend, and a save system robust enough to survive the whole development arc.

---

## What's Actually Happening

### From Literals to Loaded Data

In the simplest possible game, enemy stats live in code:

```python
# BAD — hard-coded, recompile to change
class Goblin:
    max_hp = 30
    move_speed = 3.5
    xp_reward = 12
    attack_damage = 7
```

The first step toward data-driven design is extracting those numbers into a data file:

```json
// data/enemies/goblin.json
{
  "id": "goblin",
  "display_name": "Goblin",
  "max_hp": 30,
  "move_speed": 3.5,
  "xp_reward": 12,
  "attack_damage": 7
}
```

And then loading it:

```python
class EnemyRegistry:
    def __init__(self):
        self._defs = {}

    def load_all(self, data_dir):
        for path in glob(data_dir + "/enemies/*.json"):
            with open(path) as f:
                defn = json.load(f)
            self._defs[defn["id"]] = defn

    def get(self, enemy_id) -> dict:
        return self._defs[enemy_id]
```

At runtime, spawning a goblin means pulling its definition from the registry and using those values to initialize the entity. The code compiles once. The data changes freely.

### The Data Definition as a Contract

A data file is not just a bag of numbers; it is a **contract** between the content team and the engine. The engine says: "I expect every enemy definition to have `id`, `max_hp`, `move_speed`, and `attack_damage`. If those fields are present, I can make an enemy." The designer says: "I will provide exactly those fields and only add new ones after we agree."

This contract can be enforced with a schema validator (JSON Schema, Zod for TypeScript, Pydantic for Python, or a homegrown checker) that runs at load time and tells you immediately if a designer's file has a typo or a missing field. Catching errors at load rather than at runtime (when the goblin is supposed to appear) saves enormous debugging time.

Good contract design means:
- Fields have **defaults** so adding new fields does not break old data files.
- Required fields are truly required, not secretly optional.
- Enum-like strings (e.g., `"damage_type": "fire"`) are validated against a known set.
- Nested structures are flat unless the nesting genuinely reflects the concept.

### Scriptable Objects, Prototypes, and Templates

Different engines have different idioms for this pattern:

**Unity ScriptableObjects** are assets that live in the project as serialized data files but are typed C# classes. You define the fields in code, then create instances in the editor. No JSON round-trip needed — the editor itself is the authoring tool, and the instances serialize to `.asset` files under source control. The advantage is that Unity's inspector gives you type safety, dropdowns for enums, and reference pickers for other assets. The disadvantage is that you need a programmer to add a new field before a designer can use it.

```csharp
// Unity — the schema lives in code, instances are authored as assets
[CreateAssetMenu(fileName = "Enemy", menuName = "Data/Enemy")]
public class EnemyDefinition : ScriptableObject
{
    public string id;
    public int maxHp;
    public float moveSpeed;
    public int xpReward;
}
```

**Godot Resources** do the same job. A `Resource`-derived script defines the schema; designers create instances in the editor and save them as `.tres` or `.res` files. Godot also lets you load JSON or other formats via `FileAccess` if you prefer a text-first pipeline.

**Unreal Data Tables** let you define a struct in C++ or Blueprints, then fill rows in a spreadsheet-like editor (or import from CSV). Each row is a named record. This works well for large flat tables like item databases.

The pattern is universal even though the mechanism differs: **schema in code, content in data, engine reads data at load time**.

### Separating Content from Code: The Flyweight Pattern

When you have ten thousand goblins on screen, you do not want each one storing its own copy of `max_hp = 30`. That is the **Flyweight pattern**: all instances share a single read-only definition object, and each instance stores only its own mutable state (current HP, position, target).

```python
class GoblinInstance:
    def __init__(self, defn: dict):
        self.defn = defn          # shared, read-only
        self.current_hp = defn["max_hp"]  # mutable per-instance
        self.position = Vector2(0, 0)
```

The definition is loaded once; the instances are cheap. This is exactly how ECS (from L02) naturally works — components store per-entity state while archetypes or prototype entities store default values.

### Serialization and Deserialization

**Serialization** means converting in-memory objects into a portable byte sequence (JSON, binary, XML, MessagePack, etc.). **Deserialization** is the reverse. For save systems, you serialize the game state when the player saves, and deserialize it when they load.

The central question is: **what state is authoritative and what is derived?**

Consider a player who has the "Firebolt" spell unlocked, which also grants a passive +5 fire resistance. You need to save that they have Firebolt. You do not need to save the +5 resistance — that is derived from having Firebolt and can be recalculated on load. Saving derived state creates two problems: redundancy that wastes space, and divergence where the saved derived value gets stale if you change the base formula in a patch.

The rule: **persist only the minimal authoritative state. Derive everything else on load.**

Authoritative state is typically:
- Player stats that change via gameplay (level, XP, current HP if you want persistent health)
- Inventory contents
- Quest flags and progress markers
- World mutations that persist (opened doors, looted chests, defeated bosses)
- Player position and facing (for open-world or dungeon-crawl games)
- Settings and configuration

Derived state that you should recalculate:
- Stat modifiers from equipped items (recalculate when equipment loads)
- UI state (which panel was open, scroll position)
- Physics simulation state (reset on load)
- AI state machines (reset to idle on load)
- Cached lookup tables

### Schema Versioning and Migration

Your save format will change. You add a new field, remove an old one, rename something, restructure a nested object. Players who saved under the old format must still be able to load under the new one. This is **backward compatibility**, and it requires **schema versioning**.

The simplest mechanism is a `schema_version` field at the top of every save file:

```json
{
  "schema_version": 3,
  "player": {
    "name": "Aria",
    "level": 12,
    "hp": 85
  },
  "inventory": [...]
}
```

When loading, your save loader reads `schema_version` first, then runs a chain of **migration functions** to bring the save up to the current version:

```python
CURRENT_VERSION = 3

def migrate_v1_to_v2(data):
    # In v2 we moved "gold" from the top level into player.currency
    data["player"]["currency"] = {"gold": data.pop("gold", 0)}
    data["schema_version"] = 2
    return data

def migrate_v2_to_v3(data):
    # In v3 we renamed "hp" to "current_hp" for clarity
    data["player"]["current_hp"] = data["player"].pop("hp")
    data["schema_version"] = 3
    return data

MIGRATIONS = {
    1: migrate_v1_to_v2,
    2: migrate_v2_to_v3,
}

def load_save(raw: dict) -> dict:
    version = raw.get("schema_version", 1)  # treat missing as v1
    while version < CURRENT_VERSION:
        raw = MIGRATIONS[version](raw)
        version = raw["schema_version"]
    return raw
```

This chain pattern means you only ever write migrations one step at a time. A save from version 1 runs through v1→v2 then v2→v3, arriving at v3 without you having to write a direct v1→v3 migration.

**Forward compatibility** — loading a save file *newer* than the current code — is harder. The general advice is to gracefully ignore unknown fields rather than crashing, and to document what version of the game produced the save. You typically do not need to support forward compatibility in single-player games, but multiplayer and cloud-save scenarios may require it.

### What Happens When a Field Is Removed

If version 2 saved a field that version 3 removes, the v2→v3 migration should simply drop that field (`data.pop("old_field", None)`). If version 3 adds a field that version 2 did not have, the migration supplies a sensible default. Defaults should be conservative: a missing `mute_music` flag defaults to `false`, not `true`. A missing `difficulty_modifier` defaults to `1.0`.

### Binary Formats vs. Text Formats

JSON and similar text formats are human-readable, easy to debug, and easy to version-control. They are the right default for most games through the prototype and early-production phases. The downsides are size and parse speed for very large worlds.

Binary formats (Protocol Buffers, MessagePack, FlatBuffers, custom packed structs) are faster to parse and smaller on disk, at the cost of requiring tooling to inspect them. For a hobby game or indie project, JSON is almost always the right call until you have measured a real performance problem. Premature binary optimization is a common expert-level trap: the save file for a 60-hour RPG is maybe a few hundred KB of JSON, which loads in milliseconds.

If you do move to binary, consider keeping a JSON schema alongside it so migrations remain readable even if the on-disk format is not.

### Determinism and Replays

A **replay** is a special case of serialization: instead of recording the full game state, you record only the inputs — every button press, every random seed — and re-simulate the world from scratch on playback. This works if and only if the simulation is **deterministic**: given the same initial state and the same sequence of inputs, the simulation always produces the same result.

Determinism is harder than it sounds:
- Floating-point arithmetic can differ across CPU architectures and compiler optimization levels (use fixed-point or carefully-ordered operations if you need cross-platform determinism).
- Hash maps and unordered sets in many languages have nondeterministic iteration order; avoid iterating over them in simulation code.
- Random number generators must use a seeded, reproducible source, never the system clock.
- Multithreading introduces nondeterminism via race conditions; keep the simulation single-threaded or use a carefully structured data-parallel approach.

Games that need replays (fighting games, RTS games, competitive puzzle games) design for determinism from the beginning. Retrofitting it onto an existing simulation is painful. If replays are in your design brief, treat determinism as a first-class constraint from day one.

### Hot-Reload

**Hot-reload** means updating data files while the game is running without restarting. You change `goblin.json`, switch back to the game, and the next goblin that spawns has the new stats. Some engines reload the currently-running enemies too.

Implementation sketch:
1. A file-watcher thread monitors the data directory for modifications.
2. On change, it fires an event with the changed file path.
3. The registry re-parses the file, validates it, and updates the in-memory definition.
4. Existing live instances either keep their current stats (for simplicity) or receive a notification to re-read from the updated definition.

Hot-reload is a massive quality-of-life win for designers: the iteration loop goes from "edit → compile → launch → navigate to test area → observe" (maybe 2 minutes) to "edit → tab back → observe" (maybe 5 seconds). At scale, that difference compounds enormously.

The main pitfall: hot-reload only works cleanly if instances cleanly separate their mutable state from the shared definition. If your `GoblinInstance` cached a local copy of every stat at spawn time, reloading the definition file does not help — you still need to respawn goblins to see the change. Keep the flyweight discipline clean.

### The Modding Surface

Data-driven design is the prerequisite for a modding surface. Once your content lives in files outside the executable, a modder can add new files, replace existing ones, or patch specific fields without touching the source code.

A robust modding pipeline adds:
- A **load order** so mods can override each other in a defined priority order.
- A **patch format** so a mod can change one field in an existing record without replacing the whole file (reduces conflicts between two mods both touching the same enemy).
- A **sandbox** (script-level, not full isolation) so modded Lua or Python scripts cannot crash the game with unbounded loops.
- Tooling for players to enable/disable mods, resolve conflicts, and check compatibility.

You do not need to design a full modding pipeline on day one. But if you think mods are in your future, keep the content pipeline clean: all content in files, no content baked into code, consistent IDs as foreign keys between files. That foundation costs almost nothing extra and makes the modding story vastly easier to add later.

---

## The Workflow (copy this)

1. **Audit your hard-coded values.** Search the codebase for numeric literals that represent content (HP, damage, speed, XP, cost, duration). Flag every place a designer might legitimately want to tune.

2. **Design your data schema.** For each category of content (enemies, items, spells, levels), write down the fields. Decide what is required and what has a default. Write this down as a JSON Schema or equivalent — it is the contract.

3. **Write the data files.** Move the audited values into JSON (or your chosen format). One file per category or one file per entity, depending on scale. Keep file names consistent and predictable.

4. **Build the registry / loader.** Write a loader that reads all data files for a category at startup, validates each against the schema, and stores them in a dictionary keyed by ID. Fail fast on schema violations — do not silently swallow bad data.

5. **Update code to use the registry.** Replace every hard-coded literal with a registry lookup. Test that nothing changed for the player yet — this step is a refactor, not a feature.

6. **Add file-watcher hot-reload (optional but highly recommended).** Wire up a file-watcher so that editing a data file while the game runs triggers a registry reload. Gate this behind a dev-mode flag so it ships disabled.

7. **Identify your save state.** List every piece of runtime state that must survive a save/load cycle. Cross off anything that is derived. What remains is your save schema.

8. **Write the serializer and deserializer.** Serialize to JSON with a `schema_version: 1` field. Deserializer reads the version and runs any needed migrations before handing the data to game systems.

9. **Write a migration harness.** Even if you only have version 1 today, build the migration chain now — `MIGRATIONS = {}` with a `load_save()` function that loops through versions. Adding a v2 migration later will be trivial.

10. **Test round-trips.** Save a game, load it, verify state. Save it again after some actions, load it, verify again. Write an automated test that does this without a full game launch if you can.

11. **Test migrations.** Keep a golden save file at every schema version you have shipped. On every CI run, load the oldest golden file and verify it migrates successfully to the current version.

---

## Produce the Artifact

Walk through this sequence to deliver the lesson handle:

**Part A — Externalize Stats**

Start with a tiny game that has enemies with hard-coded stats. Pick at least two enemy types (e.g., Goblin and Troll) with different HP, speed, and XP values hard-coded in their class definitions.

Create a `data/enemies/` directory. Write one JSON file per enemy type. Each file should have at minimum: `id`, `display_name`, `max_hp`, `move_speed`, `attack_damage`, `xp_reward`.

Write an `EnemyRegistry` class with:
- `load_all(data_dir)` — scans for `*.json` files, parses, validates required fields, stores by ID.
- `get(id)` — returns the definition dict (or raises a clear error if not found).

Add a minimal schema check (required fields present, `max_hp` is a positive number, etc.). Print a clear error and exit if a data file is invalid.

Replace all hard-coded stat references with registry lookups. Verify the game plays identically to before — this is a pure refactor.

Now change a goblin's `max_hp` in the JSON file. Run the game. Confirm the change takes effect without recompilation.

**Part B — Save and Load**

Identify what state to save. For a minimal game: player position, player current HP, player inventory (list of item IDs), and a set of "defeated boss" flags.

Write a `SaveGame` function that collects this state into a Python dict (or equivalent), adds `"schema_version": 1`, and writes it to `save.json` via `json.dump`.

Write a `LoadGame` function that reads `save.json`, runs it through a `load_save()` migration harness (even if there are no migrations yet), then uses the resulting dict to restore player state.

Test: start a game, pick up some items, defeat a boss, save, quit, load, verify items and boss flag are present, verify health is correct.

**Part C — Schema Migration**

Now simulate a schema change. Suppose in version 2 you rename `"defeated_bosses"` (a list) to `"boss_flags"` (a dict mapping boss ID to boolean, allowing per-boss partial progress).

Bump `CURRENT_VERSION` to 2. Write `migrate_v1_to_v2` that converts the old list to a dict: `{"dragon": true, "lich": true}` from `["dragon", "lich"]`. Add it to `MIGRATIONS`.

Take your existing `save.json` (which has `schema_version: 1`). Load it. Confirm the migration fires, the data is correct after migration, and the game works as expected. Save again — the new save file should have `schema_version: 2` and the new `boss_flags` structure.

If you did Part A and B and C and all three work correctly, you have delivered the artifact.

---

## Pitfalls

1. **Saving derived state.** You serialize every stat modifier from every buff, every cached ability score, the full computed damage formula result. On load, if the underlying formulas changed in a patch, the saved values are stale and wrong.
   *Fix:* Identify what is authoritative (the player's base strength, the list of active buffs) versus derived (total strength including buffs). Save only the authoritative state. Recalculate derived state on load using the current formulas.

2. **No schema version at all.** You start saving to JSON without a version field because "the format won't change." Six months later the format has changed four times and you have no migration path for players' saves.
   *Fix:* Add `schema_version: 1` from day one. The migration harness costs you 20 lines of code and buys you unlimited future flexibility.

3. **Migrating the live save file in place.** Your migration function reads `save.json`, modifies it, and writes it back. If the migration crashes halfway, the save file is corrupted and unrecoverable.
   *Fix:* Write migrations to a temporary file first, verify it loaded cleanly, then atomically replace the original (write to `save.tmp`, then rename over `save.json`). Keep a backup of the pre-migration file for one load cycle.

4. **Validating data too loosely.** A designer sets `max_hp` to a string instead of a number (a copy-paste mistake). The engine silently coerces it or crashes mid-fight.
   *Fix:* Fail loudly at load time. Your registry should validate types and ranges the moment the file is read, not when the value is first used in gameplay. Print the file name and field name in the error message so the designer can find it instantly.

5. **Reloading instances during hot-reload.** Hot-reload updates the definition in the registry. Existing live goblins still point to the old definition dict because they grabbed a reference at spawn. The designer changes HP but the three goblins already on screen don't change.
   *Fix:* Maintain the flyweight discipline — instances store a reference to the definition, not a snapshot of it. If the definition dict is mutated in place (not replaced), existing instances see the update automatically. Alternatively, invalidate and respawn all instances of a changed type on hot-reload, accepting a brief visual pop.

6. **Storing absolute file paths in save data.** You save the full path to the player's equipped sword (`/Users/alice/GameName/data/items/iron_sword.json`). Load on a different machine or after moving the game directory fails.
   *Fix:* Save only IDs (`"iron_sword"`) and resolve them through the registry at load time. Data files are addressed by logical ID, never by filesystem path.

7. **Relying on dict/hash iteration order for determinism.** Your simulation uses a hash map to process entities and the order is random per run. Replays break because entities are processed in a different sequence.
   *Fix:* Use ordered structures (sorted by entity ID, insertion-order-preserving dicts in Python 3.7+, explicit sorted iteration) in any simulation-affecting loop. Reserve unordered structures for lookups only.

8. **Designing the data format around a single tool.** You write all content in one big Excel spreadsheet because that is what the team knows. Later you need version control diffs, merge conflict resolution, and a modding pipeline. Binary Excel files are terrible for all three.
   *Fix:* Use text-based formats (JSON, TOML, YAML, CSV) as the source of truth. If designers prefer spreadsheets, write a pipeline that exports from the spreadsheet to text files, and treat the text files as what goes into source control.

---

## Terms Used

- **Data-driven design**: An architectural approach where content values (stats, behaviors, configurations) are read from external data files at runtime rather than compiled into the executable.
- **Flyweight pattern**: A design pattern where multiple instances share a single read-only data object (the definition) rather than each storing their own copy.
- **Schema**: A formal definition of the expected structure and types for a data format — the contract between content authors and the engine.
- **Schema validator**: Code that checks a data file against its schema at load time and reports violations immediately.
- **Registry**: A runtime dictionary that stores all loaded definitions keyed by ID, providing a single authoritative source for content lookups.
- **Serialization**: Converting in-memory objects into a portable byte sequence (JSON, binary, etc.) for storage or transmission.
- **Deserialization**: Parsing a byte sequence back into in-memory objects.
- **Authoritative state**: The minimal set of values that fully describe the game state and from which all other values can be derived.
- **Derived state**: Values computed from authoritative state — cached for performance but not persisted, because they can be recalculated.
- **Schema version**: An integer stored in a save file indicating which version of the save format was used to write it.
- **Migration function**: A function that upgrades a save file from one schema version to the next, transforming its structure as needed.
- **Migration chain**: A sequence of migration functions executed in order to bring a save from any past version to the current version.
- **Backward compatibility**: The ability for new code to correctly load data produced by older code.
- **Forward compatibility**: The ability for old code to load data produced by newer code (usually not required, but graceful field-ignoring helps).
- **Determinism**: The property of a simulation that guarantees identical outputs for identical inputs, every time, on every machine.
- **Replay**: A recording of input events (plus initial seed) sufficient to re-simulate an entire game session without storing intermediate state.
- **Hot-reload**: Updating data files while the game is running so changes take effect immediately without a restart.
- **File-watcher**: A system service or library that monitors a directory for file changes and fires events when files are created, modified, or deleted.
- **ScriptableObject** (Unity): A Unity-specific asset class that stores data in the project as a typed C# object, used as the canonical Unity idiom for data-driven content.
- **Data Table** (Unreal): An Unreal Engine asset that stores rows of struct data, importable from CSV.
- **Modding surface**: The set of data files and APIs deliberately exposed to players for creating mods.
- **Load order**: The sequence in which mods are applied, determining which mod's version of a conflicting file wins.
- **Patch format**: A data format that describes changes to an existing record (add/remove/modify specific fields) rather than replacing it wholesale.
- **Atomic write**: Writing to a temporary file and then renaming it over the target, ensuring the target is never in a partially-written state.

---

## Going Deeper

**Before moving to L10**, consolidate this rung with hands-on practice:

- **Extend your enemy data files** with a new category: items, with fields like `id`, `display_name`, `stack_size`, `base_sell_price`, `weapon_damage` (optional). Wire them through the same registry pattern. Notice how the same loader architecture handles a second content type with zero new structural code.

- **Write a golden-save test**: serialize a game state, load it, assert specific values. Then make a schema change, write the migration, and assert that the old golden save still produces the correct post-migration state. This test will catch future accidental breakage.

- **Try hot-reload**: add a file-watcher (Python's `watchdog` library, Unity's `FileSystemWatcher`, or equivalent) and verify that changing a JSON file updates the in-memory registry without a restart. Focus on ensuring the flyweight contract holds.

- **Read about Protocol Buffers and FlatBuffers** — not to use them immediately, but to understand what binary formats buy you (speed, size, schema enforcement) and what they cost (tooling, readability, migration complexity). This calibrates when a text format is good enough and when it is not.

- **Study one shipping game's modding API**: Dwarf Fortress Adventure Mode, Rimworld's XML mod system, or Minecraft's data packs. Observe how they handle load order, conflict resolution, and schema documentation for modders. These are mature implementations of the ideas you just learned.

For reading: Jon Nygaard Sørensen's *Game Programming Patterns* chapter on Data Locality and the Flyweight pattern gives the performance lens. The Unity documentation on ScriptableObjects and the Godot manual on Resources show two concrete, production-tested implementations of data-driven content. For save system depth, look at how GDC talks on live-service games handle save file migrations across multi-year lifespans — the problems are the same, just at higher stakes.

Data-driven design and save systems are not glamorous subjects. They rarely appear in game jam code, and they rarely make anyone's highlight reel. But they are what separate a project that exists only as a programmer's personal sandbox from one that a team of designers can actually ship. You have now learned to give your game an external nervous system — content that lives outside the binary, state that survives process death, and a migration path that honors the player's time even as the game evolves beneath them.

L10 is the capstone: **Architect's Judgment — Choosing and Combining at Scale**. Everything you have built across nine rungs — ECS, scene graphs, event systems, state machines, data-driven content, save systems — now becomes material to reason about rather than techniques to apply mechanically. The final lesson asks not "how do I implement X?" but "given this project's constraints, which X is right, and how do I combine them without painting myself into a corner?" The answer, as you will see, requires exactly the kind of systems thinking you have been developing since L01.
