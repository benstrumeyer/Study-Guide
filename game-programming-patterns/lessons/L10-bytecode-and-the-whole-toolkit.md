# L10 — Behavior as Data, and the Judgment to Wield the Canon

> **The final unlock**: when behavior lives in data interpreted by a tiny VM you own, anyone — designers, modders, the game itself — can author spells, quests, and AI without ever touching compiled code; mastering this pattern, and knowing when every other pattern costs more than it buys, is what separates a senior from a craftsperson.

**Tier:** Master  ·  **Lesson handle:** Design a tiny stack-based bytecode VM for an in-game spell/behavior system — instruction set, interpreter loop, and why it's sandboxed against the host — then produce a one-page 'which pattern, when, and at what cost' decision guide that places all 18 canonical patterns and names the situations where reaching for one would be over-engineering.

---

## Intuition

Imagine a professional kitchen. The head chef has a lifetime of skill in her hands — knife techniques, heat intuition, years of muscle memory. She can cook anything, but she needs to be there to do it.

Now imagine instead that she writes down a recipe. The recipe is precise: "add 2 tsp salt; stir 30 seconds; add stock; reduce by half." Anyone who can read the cards and follow instructions can execute it. More importantly, the recipe runner cannot burn down the restaurant by accident — they only do what the cards say. You can hand the recipe to a line cook in Tokyo, a sous chef in São Paulo, or a robot arm in a factory, and get the same dish.

That is what the Bytecode pattern does. Your game's native C++ or C# is the head chef — fast, powerful, unrestricted. But some behaviors — spells, dialogue trees, NPC AI responses, quest triggers — need to be authored by designers who are not programmers, or by modders you will never meet, or need to be hot-swappable without a full recompile. You encode those behaviors as a sequence of simple instructions: the recipe cards. You write a tiny "recipe runner" — a virtual machine — that reads them. The runner only knows how to follow cards, not how to set fires. That isolation is not just safety. It is freedom: the freedom to define a behavior language perfectly tuned to your domain, to hot-reload it at runtime, and to let designers express complex logic without an IDE.

This is the last big conceptual move in Robert Nystrom's *Game Programming Patterns*, and it is the right capstone because it synthesizes everything that came before: data, behavior, performance, decoupling. After this lesson you will not only understand the pattern — you will understand when reaching for it (or any of the 17 others in the canon) is exactly right, and when it is the kind of engineering astronautics that adds complexity for no payoff.

---

## What's Actually Happening

### The Behavior Spectrum: Tables, Scripts, and Bytecode

Before you design a VM, you need to understand that Bytecode sits on a spectrum. The question is always: how much power does the behavior author need, and how much danger do you tolerate?

**Data tables** are at the low end. A spell defined by a row in a spreadsheet — `spell_id=42, damage=80, element=fire, cooldown=1.2` — is pure data. No programmer needed to change a spell's power. Safe, fast, entirely sandboxed. But a table cannot express *conditional* logic: "if the target is already on fire, double damage." The moment you need `if`, tables run out of road.

**Scripting languages** (Lua, Python, GDScript) are at the high end. They are Turing-complete, expressive, and familiar. Lua in particular has been the go-to embedded scripting layer in games for decades — used heavily in World of Warcraft's addon system, in Roblox, in Defold, and as the scripting layer in many custom engines. The tradeoff is that a full scripting language is a heavy dependency. You now ship an interpreter you did not write, with its own garbage collector, its own edge cases, and a surface area that may expose more host functionality than you intended if you are not careful about what you bind.

**Bytecode** is the middle ground — and often the sweet spot. You define a minimal, closed instruction set. You compile (or hand-author) programs in that instruction set. You write a tiny interpreter that executes them. The instruction set contains only what you choose. There is no way for a spell script to call `delete_save_file()` because that instruction does not exist. The VM has no file system access, no network access, no references to arbitrary game objects — only the surfaces you explicitly expose.

The tradeoff against a full scripting language: you own it. If a designer needs a new capability, you add an instruction. That is extra work. But you also have full control over performance tuning, memory layout, and the security boundary.

### The Bytecode Pattern in Plain English

As Nystrom describes it, the Bytecode pattern defines behavior as an array of instructions, and provides a small machine that interprets them. The canonical structure has four parts:

**1. The instruction set.** A flat enumeration of every operation your VM understands. For a spell system this might be: `PUSH_VALUE`, `GET_HEALTH`, `GET_STAT`, `MULTIPLY`, `ADD`, `DAMAGE`, `HEAL`, `PLAY_PARTICLES`, `JUMP_IF_ZERO`, `JUMP`. Each instruction has an opcode (a small integer) and optionally some inline operands (the arguments encoded directly in the bytestream).

**2. The bytecode.** A byte array encoding a sequence of instructions. The byte `0x03` might mean `GET_HEALTH`, followed by byte `0x00` meaning target player, followed by `0x05 PUSH_VALUE 10`, `0x06 MULTIPLY` — multiply the player's health by 10. The bytecode is just data. You can serialize it to disk, send it over the network, generate it at runtime from a designer's node graph.

**3. The virtual machine (VM).** The interpreter loop. It maintains a program counter (PC) — an index into the byte array — and a stack. On each tick of the loop it reads the opcode at PC, advances PC, reads any operands, executes the instruction's effect on the stack and on the game world, and repeats until a `HALT` instruction or the end of the array.

**4. The compiler (optional but common).** A tool that translates a human-readable spell definition language — or a visual node graph — into bytecode. Designers author in the high-level form; the compiler produces the byte array. Simple spell systems sometimes skip this and hand-encode bytecode arrays in data files, which is tedious but fine for small instruction sets.

### A Stack-Based VM, Step by Step

Most small game VMs use a stack rather than registers (the alternative). Stack machines are simpler to implement correctly. There are no register allocation concerns; every instruction pops its inputs from the top of the stack and pushes its outputs back. Here is what execution looks like for the pseudo-instruction `DAMAGE(target, GET_HEALTH(caster) * 0.5)`:

```
// Bytecode array (pseudocode representation):
PUSH_CASTER      // push a reference to the caster entity
GET_HEALTH       // pop entity, push its current HP as a number
PUSH_LITERAL 0.5 // push the constant 0.5
MULTIPLY         // pop two numbers, push their product
PUSH_TARGET      // push the target entity reference
SWAP             // reorder: target below, damage amount on top
APPLY_DAMAGE     // pop damage amount, pop target, deal damage
HALT
```

The interpreter loop in C++ looks roughly like this:

```cpp
// Illustrative pseudocode — not a real engine API
void VM::execute(const uint8_t* code, int length) {
    int pc = 0;
    while (pc < length) {
        Opcode op = static_cast<Opcode>(code[pc++]);
        switch (op) {
            case OP_PUSH_LITERAL: {
                float value;
                memcpy(&value, &code[pc], sizeof(float));
                pc += sizeof(float);
                stack.push(Value(value));
                break;
            }
            case OP_GET_HEALTH: {
                Entity* e = stack.pop().as_entity();
                stack.push(Value(e->health));
                break;
            }
            case OP_MULTIPLY: {
                float b = stack.pop().as_float();
                float a = stack.pop().as_float();
                stack.push(Value(a * b));
                break;
            }
            case OP_APPLY_DAMAGE: {
                float amount = stack.pop().as_float();
                Entity* target = stack.pop().as_entity();
                target->take_damage(amount);
                break;
            }
            case OP_HALT:
                return;
        }
    }
}
```

That is the entire core. A real implementation adds bounds checking on the stack, a step budget (to prevent infinite loops in malformed bytecode from freezing the frame), and error reporting. But the conceptual loop never gets more complex.

```mermaid
flowchart TD
    A["Start: pc = 0"] --> B{"pc less than length?"}
    B -->|No| H["Halt: end of program"]
    B -->|Yes| C["Read opcode at code[pc], advance pc"]
    C --> D{"Which opcode?"}
    D -->|PUSH_LITERAL| E["Push constant onto stack"]
    D -->|GET_HEALTH| F["Pop entity, push its HP"]
    D -->|APPLY_DAMAGE| G["Pop amount and target, deal damage"]
    D -->|HALT| H
    E --> B
    F --> B
    G --> B
```

*The interpreter loop the VM runs every tick — fetch, decode, execute, repeat, until `HALT` or the step budget trips.*

### Why Sandboxing Matters

When you call native code — say, a `Spell::cast()` virtual function in a subclass — that code runs with the full privileges of the process. A bug can corrupt arbitrary memory. A malicious modder can craft a shared library that phones home. At minimum, untested spell code in a release build can crash the game in ways that are hard to reproduce.

The bytecode VM inverts that. The VM controls all reads and writes. The spell cannot access memory the VM does not hand it. `APPLY_DAMAGE` exists as an opcode because you wrote it; it calls the specific `take_damage` path you chose; it cannot be redirected. The stack is bounded; a spell cannot blow it arbitrarily because you check before every push. The instruction budget prevents infinite loops.

This is why modding ecosystems that allow user-submitted content — think Roblox scripts sandboxed in Luau, or custom spells in an ARPG — almost universally run user logic inside a restricted VM or a stripped scripting environment. The game publisher controls the opcode surface. Users can compose powerful behaviors from allowed operations; they cannot reach outside the fence.

### The Interpreter Pattern vs Bytecode: When to Use Which

The classic Gang of Four **Interpreter** pattern also represents behavior as data — specifically as a tree of objects where each node is an expression. A `MultiplyExpression` holds two child expressions and evaluates them recursively. It is elegant and easy to extend: add a new expression class, add a new capability.

But tree traversal has costs: pointer chasing, cache misses, recursive function calls. For a spell system that runs thousands of times per frame, or for a behavior tree driving hundreds of NPCs simultaneously, a tree of heap-allocated nodes can become a performance bottleneck.

Bytecode is the compiled form of the same idea. Flatten the tree into a sequential array of instructions, then walk it with a tight loop. Better cache behavior, no recursion overhead, and the byte array is trivially serializable. The cost is complexity: you need the compiler step (or hand-authored bytecode), and debugging bytecode programs is harder than debugging a tree you can inspect directly.

**Rule of thumb:** Use Interpreter when the behavior language is small, performance is not critical, and you want easy extensibility without a compiler. Use Bytecode when performance matters, you want the smallest possible runtime footprint, or you need to send behavior over the wire and security concerns require a fixed instruction surface.

### Composing the Whole Canon

By this point in the guide you have walked through all 18 patterns. What you may not have had a chance to see clearly is that real systems compose them. A spell system built with Bytecode almost certainly also uses:

- **Command** — each decoded instruction is effectively a command object executed against the game world.
- **Observer** — the spell fires events (damage dealt, target affected) that the rest of the game observes without the VM knowing who is listening.
- **Object Pool** — VMs are allocated from a pool rather than heap-allocated fresh for each cast.
- **Flyweight** — the bytecode itself is shared data; two instances of the same spell type share one byte array.
- **Data Locality** — if you run many VMs per frame (e.g., one per AI), you batch their step budgets in a cache-friendly order.
- **Type Object** — the spell's metadata (name, icon, element) lives in a shared type record; the bytecode is part of that record.

This is normal. Patterns are not mutually exclusive frameworks; they are vocabulary for recurring structural decisions. A mature game system layers half a dozen of them without it feeling forced, because each one is solving a genuinely different problem at a different layer.

---

## The Workflow (copy this)

This is the procedure for designing a bytecode spell VM from scratch. Follow it top to bottom.

1. **List the behaviors you need to express.** Before defining a single opcode, enumerate real spells: "deal fire damage equal to 80% of caster INT," "heal target for 50 HP if their health is below 30%," "apply a buff stack if the target has a debuff." Concrete cases tell you exactly what operations the VM must support.

2. **Classify operations into categories.** From your list, group operations: arithmetic (add, multiply, compare), world queries (get_health, get_stat, get_distance), world mutations (deal_damage, apply_effect, play_vfx), flow control (jump_if_zero, halt), and stack housekeeping (push_literal, dup, pop, swap). This classification reveals the shape of your instruction set.

3. **Assign opcodes.** Give each operation a stable integer identifier. Document each opcode: its id, its stack effect (how many values it pops and pushes), and any inline operands (values encoded directly in the byte stream following the opcode byte). Write this down as a table before you write a single line of VM code. Changing opcodes later breaks existing bytecode.

4. **Implement the interpreter loop.** Allocate a fixed-size stack (e.g., 256 slots). Write the `switch` over opcodes. Add a step counter: if you exceed a budget (say, 10,000 instructions without a HALT), abort and log an error. This prevents infinite loops from freezing a frame.

5. **Define the sandbox boundary explicitly.** For every world-mutation opcode, ask: what can this instruction touch? Restrict entity references to pre-approved handles the host passes in when launching the VM (caster, target, optionally a list of affected entities). The VM should not be able to request arbitrary entity lookups by ID.

6. **Write a tiny assembler or serializer.** Even if you hand-author bytecode as a uint8 array in a test, write a helper that takes named opcodes and serializes them. This keeps the bytecode readable to you and makes it easy to write unit tests for individual spells.

7. **Test isolation first, correctness second.** Write a test that attempts to perform an operation the VM should not support (e.g., querying a global list of all entities) and verify it cannot. Then write correctness tests that compare spell output to expected values.

8. **Wire in a compiler or authoring tool if needed.** If designers will author spells, the compiler can be as simple as a JSON-to-bytecode pass that reads `{ "op": "DEAL_DAMAGE", "amount": { "op": "MULTIPLY", "a": { "op": "GET_STAT", "stat": "INT" }, "b": 0.8 } }` and emits the correct byte sequence. A node graph in a visual editor generates the same JSON, or directly emits opcodes.

---

## Produce the Artifact

### Part 1: The Spell VM Design Document

Sit down with a blank file and produce these four sections.

**A. Instruction Set Table**

Define at least 12 opcodes for a minimal but real spell system. Use this format:

| Opcode | Byte Value | Pops | Pushes | Inline Operands | Description |
|---|---|---|---|---|---|
| HALT | 0x00 | 0 | 0 | none | End execution normally |
| PUSH_FLOAT | 0x01 | 0 | 1 float | 4-byte IEEE float | Push a constant |
| PUSH_CASTER | 0x02 | 0 | 1 entity | none | Push entity handle for caster |
| PUSH_TARGET | 0x03 | 0 | 1 entity | none | Push entity handle for primary target |
| GET_HEALTH | 0x04 | 1 entity | 1 float | none | Pop entity, push its current HP |
| GET_MAX_HEALTH | 0x05 | 1 entity | 1 float | none | Pop entity, push its max HP |
| GET_STAT | 0x06 | 1 entity | 1 float | 1-byte stat_id | Pop entity, push named stat value |
| ADD | 0x07 | 2 floats | 1 float | none | a + b |
| MULTIPLY | 0x08 | 2 floats | 1 float | none | a * b |
| COMPARE_LT | 0x09 | 2 floats | 1 bool | none | Push 1.0 if a < b, else 0.0 |
| JUMP_IF_ZERO | 0x0A | 1 bool | 0 | 2-byte signed offset | Skip if top of stack is 0.0 |
| APPLY_DAMAGE | 0x0B | 2 (entity, float) | 0 | none | Deal damage; cannot be redirected |
| APPLY_HEAL | 0x0C | 2 (entity, float) | 0 | none | Heal target |
| PLAY_VFX | 0x0D | 1 entity | 0 | 2-byte vfx_id | Play a pre-approved visual effect |

**B. The Interpreter Loop (prose + pseudocode)**

Describe the loop's lifecycle: initialization (set PC to 0, clear stack, record step budget), execution (read opcode, advance PC, switch, act on stack), and termination (HALT instruction, budget exceeded, malformed bytecode).

Write the pseudocode loop as shown in the lesson's "What's Actually Happening" section, with at least five opcode handlers filled in.

**C. Sandboxing Argument**

Write three paragraphs arguing why this VM is safer than a native C++ `Spell` subclass hierarchy:

- Paragraph 1: Fixed opcode surface. The spell cannot call anything that is not an opcode.
- Paragraph 2: Bounded execution. Step budget prevents runaway loops.
- Paragraph 3: Sealed entity references. The VM receives exactly the entity handles the host chooses to pass; it cannot enumerate the world.

**D. A Sample Spell Encoded**

Choose a non-trivial spell — "deal damage equal to 20% of the target's missing health" — and write out both the human-readable logic and the corresponding bytecode sequence opcode by opcode, annotating each step. This proves your instruction set is expressive enough for real gameplay logic.

---

### Part 2: The One-Page Pattern Decision Guide

This is the artifact that makes you dangerous in design reviews. For each of the 18 patterns, write one row: **Pattern | Problem it solves | When it is right | When it is over-engineering**.

Here is the full guide. In your own version, internalize this and extend it with examples from games you have shipped or studied.

---

**Game Loop** — Decouples the game's update rate from the platform's event loop. Right when you need deterministic simulation at a fixed timestep alongside variable rendering. Over-engineering when your platform (a browser `requestAnimationFrame` loop or a Unity-managed app) already handles this correctly; adding your own loop on top adds complexity for nothing.

**Update Method** — Gives each entity a per-frame update slice without the host knowing the entity's type. Right when you have heterogeneous entities that each need a little behavior per frame. Over-engineering when you have only a handful of objects with uniform behavior; a plain loop over a struct array is clearer.

**Double Buffer** — Prevents a half-written frame from being read while it is being written. Right for rendering, physics snapshots, or anything where reads and writes happen concurrently. Over-engineering when your data is write-once or when your engine's rendering backend already handles buffer flipping.

**Component** — Composes entity behavior from small, swappable parts without deep inheritance. Right when entity types vary along many independent axes (physics + rendering + AI + sound) and subclass explosion becomes unmanageable. Over-engineering for simple games with three entity types that share 90% of behavior — plain inheritance or data structs are easier to understand.

**Event Queue** — Decouples the sender of a message from its receiver in time. Right when receivers should process events at their own pace, or when cross-frame delivery is needed. Over-engineering when sender and receiver can be called directly in the same frame; a direct function call is lower overhead and easier to trace.

**Observer** — Lets objects react to events without the event source knowing who is listening. Right for UI updates, achievement triggers, audio cues — anything that reacts to state changes without being in the simulation loop. Over-engineering when there is exactly one listener — just call it directly.

**State (FSM / HFSM / Pushdown)** — Organizes branchy behavior into discrete, explicit states. Right for AI, animation controllers, UI flow, character controllers. Plain FSM is right for simple cases. HFSM when states share sub-behavior. Pushdown automaton when you need a stack (e.g., menus overlaid on gameplay). Over-engineering when the object only has two or three modes that change rarely — a bool or enum with a switch is clearer.

**Flyweight** — Shares immutable data across many instances to reduce memory. Right when thousands of objects (trees, bullets, particles) share the same mesh, stat block, or spell definition. Over-engineering when you have dozens of objects, not thousands; the added indirection costs readability for negligible memory savings.

**Object Pool** — Pre-allocates a fixed block of objects to avoid runtime allocation. Right for bullets, particles, projectiles, VMs — anything allocated and freed at high frequency during gameplay. Over-engineering when the object is created once at level load and lives until level end; allocation cost is paid once and irrelevant.

**Spatial Partition** — Structures objects in space (grid, quadtree, BVH, k-d tree) so that proximity queries are sub-linear. Right when you need frequent "which entities are near X" queries with hundreds or thousands of entities. Over-engineering when you have 20 enemies in an arena — a linear search over 20 items is faster in practice than maintaining a tree.

**Dirty Flag** — Avoids recomputing expensive derived data unless the source data actually changed. Right for scene graph transforms, baked lighting, cached pathfinding costs — anything where the derived result is expensive to compute and the source changes infrequently. Over-engineering when the computation is trivially cheap; tracking the dirty flag costs more than just recomputing.

**Service Locator** — Provides a global access point to a service (audio, logging, rendering) without hard-coding a specific implementation. Right when you need to swap implementations (e.g., null audio in tests, real audio in release) and cannot inject dependencies easily. Over-engineering — and potentially dangerous — when used as "fancy global variable" without the swappable implementation benefit; prefer dependency injection when your architecture supports it.

**Command** — Encapsulates a request as an object, enabling undo, replay, and queuing. Right for input handling, undo/redo systems, replay recording, UI button actions. Over-engineering when the action is one-shot, fire-and-forget, and never needs to be undone or queued — a direct function call is less machinery.

**Bytecode** — Encodes behavior as an instruction array interpreted by a VM. Right when designers or modders need to author behavior, when sandboxing is required, or when you need to hot-reload behavior without recompiling. Over-engineering when the behavior is fixed at compile time and written by programmers only — a virtual function or a Lua binding is less infrastructure to maintain.

**Subclass Sandbox** — Lets derived classes implement behavior using a safe set of base-class-provided primitives, without reaching into the engine directly. Right when you have many parallel subclasses (spell effects, ability types) that all need engine services and you want to control the API surface. Over-engineering when you only have two or three subclasses; just call the engine directly.

**Type Object** — Moves per-type data into a shared data object rather than a subclass. Right when you have many entity types defined by content (RPG item categories, unit types in a strategy game) that are data-driven and hot-reloadable. Over-engineering when types are static and few; a plain enum + switch is clearer and cheaper.

**Data Locality** — Arranges data so that things processed together are stored together (SoA, component arrays, ECS). Right at performance-critical hot paths where cache misses are the measured bottleneck. Over-engineering — and genuinely harmful to readability — when applied speculatively to code that is not performance-critical.

**Prototype** (the GoF pattern, distinct from JavaScript's prototype chain) — Uses an existing instance as the template for new instances; clone and modify. Right for spawning enemies with slight variation, for copy-on-write entity templates. Over-engineering when every new instance needs to be fully configured anyway — the clone offers no savings.

---

Now look at that guide. Notice the pattern: almost every "over-engineering" case is the same lesson restated. **Add the pattern only when the problem it solves is actually costing you something measurable.** Patterns are solutions to forces — coupling, performance, rigidity, safety. If the force is not present, the pattern is overhead.

---

## Pitfalls

**1. Designing the instruction set speculatively.**
You add opcodes for every behavior you can imagine, before you have real spells to test. The result is a bloated instruction set with unused opcodes, and you discover too late that the opcodes you actually needed were the ones you did not add.
*Fix:* Start from a list of at least ten real intended spells. Let the instruction set emerge from those cases. Add opcodes only when a real spell requires one.

**2. Forgetting the step budget.**
You forget to add an execution limit. A designer creates a spell with a conditional that loops indefinitely due to a logic error. The game freezes in the middle of a frame.
*Fix:* Implement the step counter before you test a single spell. Make the limit generous (10,000 steps handles complex spells easily) but hard. Log a clear error when it trips.

**3. Leaking host references into the VM.**
You add a `GET_ENTITY_BY_ID` opcode for convenience. Now a spell can reference any entity in the world — other players, the game manager, internal systems. The sandbox is broken.
*Fix:* The VM receives only the entity handles the host explicitly passes in at launch time. Entity lookup stays outside the opcode set.

**4. Treating the instruction set as stable too early.**
You ship bytecode to disk before the game launches, then discover you need to add a new opcode in a patch. Old bytecode files now have a different interpretation.
*Fix:* Version your bytecode format. The first two bytes of every bytecode file are a format version. The VM refuses to execute a file whose version it does not understand, and your tools recompile old spell definitions against the new format.

**5. Applying patterns to code that does not need them.**
You add an Observer because "this is the kind of thing that might have more listeners someday." You add Object Pool to a class that is instantiated once at startup. You use Service Locator because it sounds more professional than a global variable, but it provides no swappable implementation.
*Fix:* For each pattern you reach for, name the specific force that forces you toward it. If you cannot name it in one sentence, you are over-engineering.

**6. Using Bytecode when Lua would do.**
You spend six weeks building a bytecode VM, compiler, debugger, and serialization format. A Lua binding would have taken two days and delivered more expressiveness.
*Fix:* Bytecode is right when sandboxing requirements are strict, when you need a sub-kilobyte runtime, or when the instruction set is so domain-specific that no general scripting language would feel natural. If those conditions do not hold, embed Lua (or Wren, or your engine's built-in scripting layer) instead.

**7. Conflating the pattern with the book.**
Nystrom's *Game Programming Patterns* describes these patterns as they appear in game codebases, attributing and extending the Gang of Four (Gamma, Helm, Johnson, Vlissides, 1994). It is not a rulebook. It is a vocabulary. Citing "this is the Observer pattern therefore it is correct" is as wrong as "this breaks the Observer pattern therefore it is wrong." Patterns name structures. They do not confer correctness.
*Fix:* Always reason from first principles — what is the force? what is the coupling? what is the performance characteristic? — and name the pattern afterward as a communication shorthand, not as a justification.

---

## Terms Used

- **Bytecode** — a compact sequence of bytes encoding instructions for a virtual machine; the "compiled" form of a behavior program.
- **Virtual machine (VM)** — a software interpreter that maintains program state (program counter, stack, registers) and executes bytecode instructions.
- **Program counter (PC)** — an index into the bytecode array marking the next instruction to execute.
- **Stack (VM stack)** — a last-in-first-out buffer used by a stack-based VM as the working memory for operands; instructions pop inputs and push outputs.
- **Opcode** — a single byte (or short integer) identifying one instruction in the VM's instruction set.
- **Inline operand** — a value encoded immediately after an opcode in the byte stream, rather than taken from the stack.
- **Instruction set** — the complete enumeration of opcodes a VM understands; the "language" of the bytecode.
- **Sandbox** — an execution environment restricted from reaching outside approved interfaces; bytecode VMs are sandboxes because the instruction set is the only interface.
- **Step budget** — a maximum number of instructions the VM will execute before aborting; prevents infinite loops in malformed bytecode.
- **Compiler** — a tool that translates a human-readable spell definition (text or node graph) into a bytecode array.
- **Interpreter pattern** — the GoF pattern that represents a grammar as a tree of objects, each implementing an `interpret()` method; the tree-based precursor to flat bytecode.
- **Stack-based VM** — a VM that uses a stack rather than named registers as its working memory; simpler to implement and often sufficient for domain-specific VMs.
- **Register-based VM** — a VM where instructions name specific register slots rather than using a stack; used by production VMs like Lua 5 and the JVM because it can reduce instruction count at the cost of more complex decoding.
- **Bytecode format version** — a header field encoding the instruction set version; allows old bytecode files to be rejected by newer VMs with changed opcodes.
- **Entity handle** — an opaque reference to a game entity passed into the VM at launch; the VM can query and mutate this entity but cannot traverse to others.
- **Type Object** — a pattern where per-type data lives in a shared data record rather than a subclass; spell type data (icon, name, bytecode array) is the canonical example.
- **Flyweight** — a pattern sharing immutable state (like bytecode) across many instances of the same type.
- **ECS (Entity-Component System)** — an architectural pattern that extends the Component pattern to decouple entity behavior into pure data components processed in bulk by systems; the dominant paradigm in modern high-performance game engines (Unity DOTS, Flecs, Bevy).
- **Gang of Four (GoF)** — the four authors of *Design Patterns: Elements of Reusable Object-Oriented Software* (1994): Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides; the foundational pattern catalog.
- **Robert Nystrom** — author of *Game Programming Patterns* (2014, also freely available at gameprogrammingpatterns.com), which adapts and extends the GoF patterns specifically for game development contexts.

---

## Going Deeper

### What to practice before calling yourself a master of this rung

**Build the VM.** Do not skip the artifact. A spell VM you have actually coded — even 300 lines — teaches things no amount of reading can. You will discover opcode ordering bugs, stack underflow edge cases, and the surprising difficulty of designing a good `JUMP` instruction before you have done it.

**Read the source.** Nystrom's bytecode chapter at gameprogrammingpatterns.com is free, thorough, and short. Read it. Then read the Lua 5.1 source (lobject.h, lvm.c) — it is one of the cleanest small VMs ever written, and seeing a production implementation will anchor the abstract lesson in concrete code.

**Port a real scripting problem.** Take a behavior from a game you are working on — an enemy AI decision, a quest trigger condition, a dialogue branch — and design the instruction set needed to express it. You do not need to finish the implementation; designing the instruction set forces you to confront what the VM needs to support.

**Build the decision guide from memory.** Close this file. On a blank page, write down all 18 patterns, one sentence on what problem each solves, and one situation where it is over-engineering. Compare to the guide above. The gaps are your remaining weak spots; spend time with those specific chapters.

**Study ECS and Data Locality together.** ECS is the modern synthesis of Component + Data Locality applied at engine scale. Unity's DOTS (Data-Oriented Technology Stack), Flecs in C++, and Bevy in Rust all implement variations. Understanding ECS bridges the book patterns to production architecture in 2020s engines.

**Study a real game scripting system.** World of Warcraft's addon API (Lua), Roblox's Luau, Godot's GDScript runtime, and id Tech's QuakeC (one of the first game bytecode VMs, 1996) each make different tradeoffs. Comparing them trains the "when is bytecode the right call" judgment faster than any single codebase.

---

### Closing: Becoming Your Own Coach

You have climbed the full ladder — from the first analogy that made Game Loop click, through the cascade of sequencing and behavioral and optimization patterns, to this capstone where behavior dissolves into data and patterns become a vocabulary you wield instead of follow.

Mastery is not knowing the patterns. It is the judgment to pick the minimum structure that solves the actual problem, name it clearly in a design review, and push back confidently when a teammate reaches for a pattern that adds complexity without payoff. That judgment is not learned once; it is calibrated continuously against real shipped code.

The way to keep growing from here is to read code, not just books. Dig into an open-source engine — Godot is fully open, readable, and well-structured. Read the renderer for Double Buffer and Data Locality in action. Read the scene system for Component and Type Object. Read the physics for Spatial Partition. Read the GDScript bytecode compiler (in `modules/gdscript/`) for a production bytecode VM you can trace line by line. Every pattern you recognized in this guide will appear in there, not labeled, not announced — just quietly doing its job.

That is the move from senior to craftsperson: not that you know every pattern, but that you can read unfamiliar code and say "ah, they used Dirty Flag here to avoid recomputing the baked light contribution every frame, smart — and I see why they chose not to use Observer, because the set of listeners is fixed at level load." The canon Robert Nystrom codified gives you the words. Real shipped systems give you the judgment. Use both.

You are your own best coach from here.
