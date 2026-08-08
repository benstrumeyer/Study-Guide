# L06 — The Hidden Tax Of Making Garbage Every Frame

> **Every allocation is a debt you owe the garbage collector**: spend carelessly per frame and the collector will eventually take payment as a stutter.

**Tier:** Intermediate  ·  **Lesson handle:** On demand, use a profiler's memory view to find what is allocating each frame in a hot loop, and rewrite it to allocate (near) zero per frame, demonstrating the GC spikes disappear from the frame-time graph.

---

## Intuition

Picture a restaurant kitchen at dinner service. Every time a cook needs a cutting board they shout "new cutting board!" and one appears from the storeroom. After they're done they toss it on the floor. Service hums along until the floor is completely covered. At that point someone yells "stop everything!" — the whole kitchen freezes while one person picks up every discarded board, carries them back to the storeroom, and checks each one to see if it is still needed. Then service resumes. The delay was not random bad luck; it was the inevitable consequence of every cook treating cutting boards as single-use.

That is garbage collection. The kitchen is your game process. The cooks are your hot game-logic functions, firing sixty times a second. The cutting boards are heap-allocated objects. The storeroom sweep is a GC collection. The freeze is the frame hitch your players feel.

The fix is not to make the GC faster. The fix is to stop covering the floor with cutting boards in the first place.

---

## What's Actually Happening

### The Two Places Memory Lives

When a program runs, every piece of data it touches has to live somewhere while it is in use. There are two fundamentally different places.

**The stack** is a region of memory that behaves like a tray of nested boxes. When a function is called, a new box (called a stack frame) is pushed on top. Every local variable declared inside that function — integers, booleans, small structs, pointers — lives inside that box. When the function returns, the box is popped and everything in it is instantly gone. No tracking, no scanning, no cleanup: the CPU just moves a single register (the stack pointer) back to where it was before the call. Pushing and popping cost virtually nothing. Stack allocation is, for practical purposes, free.

The catch is that the stack is limited in size (typically a few megabytes per thread) and, crucially, objects allocated on the stack cannot outlive the function that created them. You cannot return a pointer to a local variable and expect it to stay valid. The lifetime is fixed at compile time.

**The heap** is a large, shared pool of memory managed at runtime. When you write `new Foo()` or the equivalent in your language, the runtime finds a contiguous free region of the right size, marks it as occupied, and hands you a reference (a pointer) to it. That object can now outlive the function that created it and can be passed anywhere. This flexibility is what makes most interesting programs possible.

The price is bookkeeping. To hand out memory safely, the runtime must track which regions are free. To reclaim memory, it must figure out which objects are no longer reachable — no live reference points to them — and return their memory to the pool. That tracking and reclamation is the garbage collector's job.

### Allocation Cost Is Not Just The Bytes

When you allocate a heap object, the runtime has to:

1. Walk a free-list or bump a pointer (fast in modern GCs, but still work).
2. Potentially ask the OS for more memory if the heap is exhausted (slow — involves a syscall).
3. Write an object header so the GC can understand the object's shape and find the references inside it.
4. In a generational GC, record the new object in the "nursery" or young generation.

None of these is catastrophically slow in isolation. The disaster is doing all of it tens of thousands of times per second in a 16-millisecond frame budget.

### How The Garbage Collector Works (Without Mysticism)

A garbage collector is just an algorithm that periodically traverses all the references in your program, starting from a set of "root" references (stack variables, static fields, CPU registers), and marks every object it can reach. Any object it cannot reach is unreachable — dead — and its memory can be reclaimed.

Most modern GCs are **generational**, based on the empirical observation that most objects die young. Memory is divided into at least two regions: the young generation (also called the nursery or Generation 0 in .NET's terminology) and the old generation. New allocations go into the young generation. Collections of the young generation are fast because the region is small and most objects are already dead by the time collection runs. Objects that survive a young-generation collection are promoted into the old generation. Old-generation collections are much more expensive because the region is large and the GC has to do more work.

The critical word above was "stop." Many GC implementations require a **stop-the-world** pause: all application threads must be halted so the GC can safely walk the heap without references changing under it. Even concurrent GCs — which do most of their work in parallel with your threads — typically have short stop-the-world phases. For most applications a 5-millisecond GC pause is invisible. For a game targeting 16 ms per frame (60 Hz), a 5 ms pause eats 31% of your budget in a single, unpredictable shot. For 120 Hz (8.3 ms budget), it is a full-blown hitch.

```mermaid
stateDiagram-v2
    [*] --> YoungGen: heap allocation
    YoungGen --> Collected: unreachable at young-gen GC
    YoungGen --> OldGen: survives young-gen collection
    OldGen --> Collected: unreachable at old-gen GC
    Collected --> [*]
```

*Most objects die young and never leave the nursery — the expensive old-generation sweep only happens to what survives.*

The cruel irony is that GC pauses are not proportional to how much memory you allocate right now. They are triggered by how fast you exhaust the young generation, and their cost is proportional to how many live objects the GC finds to traverse. If you have a large scene with many game objects already alive and you are also generating thousands of small temporaries every frame, the GC has to scan all of it.

### Why GC Spikes Line Up With Frame Hitches

Look at any GC-language game profile and you will see the pattern: frame time is stable at 6–8 ms, then suddenly there is a 20 ms spike with no obvious code change. Zoom in. You will see GC.Collect (or equivalent) sitting right at the base of the tall spike, taking 14 ms by itself.

This is not random. The young generation fills up at a rate proportional to your per-frame allocation rate. If you allocate 2 MB per frame (a surprisingly easy number to hit with careless code) and the young generation holds 4 MB, you get a collection every two frames. The latency of the application goes from smooth 60 Hz to feeling broken, even though average frame time barely changes. Players do not perceive averages. They perceive hitches.

### Per-Frame Allocations: The Common Culprits

Here are the things that generate heap allocations, many of which look completely innocent in code.

**Creating instances with `new`** is the obvious one. `new List<Enemy>()`, `new Vector3[]` every frame — these are easy to spot.

**Boxing** is the sneaky one. Boxing is what happens when a value type (an integer, a float, a struct, an enum) is treated as a reference type (an `object` or an interface). The runtime must wrap the value in a heap-allocated box so it can be passed by reference. In C# specifically, this happens when you pass a struct or primitive into a method that accepts `object`, when you use non-generic collections (`ArrayList`, `Hashtable`), when you use `string.Format` with value-type arguments, and in several other places. A single innocent-looking `Debug.Log("Player HP: " + playerHP)` — where `playerHP` is an `int` — causes a boxing allocation plus a string concatenation allocation every frame if called in Update.

**String operations** generate new strings almost every time you touch them. Strings in managed runtimes (C#, Java, GDScript in Godot with GDScript's string type) are immutable. `"Hello " + name` does not modify an existing string; it allocates a brand-new one. Build strings in a loop and you get O(n) allocations where n is the number of concatenations. Every frame, if this is in Update.

**Temporary collections** are a common pattern in logic code. "I need all enemies within range" → allocate a `List<Enemy>`, fill it, use it, discard it. Each call allocates. If this runs sixty times a second, you are allocating sixty lists per second just for that one query.

**Closures and anonymous functions** capture variables from the surrounding scope by wrapping them in a compiler-generated class instance — a heap allocation. In C#, `someList.Where(e => e.IsAlive)` allocates a closure object for the lambda if the lambda captures a local variable. LINQ in general is a significant source of per-call allocations: each LINQ operator returns a new lazy enumerable object. LINQ is excellent for offline or editor code; it is a source of GC pressure in hot game-loop paths.

**Iterator methods and coroutines** (functions that use `yield return`) are compiled into state-machine classes. The first time you call such a function, you allocate the state machine on the heap. In Unity, starting a coroutine allocates; the `IEnumerator` returned by your coroutine method is a heap object.

**Foreach loops over certain collections** can allocate in C#. Iterating a `List<T>` with foreach is safe (the enumerator is a struct). Iterating an `IEnumerable<T>` or a dictionary can allocate. Unity's own container types have had this issue historically, though Unity and the C# compiler have improved this area over time. When in doubt, measure.

**GetComponent and similar reflection-adjacent calls** do not always allocate, but they are slow in ways that compound with frequent calls. The allocation angle here is usually that the return value is a managed wrapper that may be freshly created or may involve internal bookkeeping. This is engine-specific; profile to know for certain.

### Managed Memory in Unmanaged Engine Contexts

A subtlety worth naming: many game engines (Unity, Godot with GDScript, Defold with Lua) have a managed scripting layer sitting on top of a C++ engine core. When you call `GetComponent<Renderer>()` in Unity C#, the C++ engine knows the answer, but returning it to C# sometimes means creating or updating a thin C# wrapper object. The C++ side has no GC. The C# side does. The boundary between the two — called the interop boundary — can generate allocations that are not obvious from reading your code. The profiler memory view is the only reliable witness.

---

## The Workflow (copy this)

This is a repeatable, end-to-end process for finding and eliminating per-frame allocations.

**1. Identify a hot loop to investigate.**
Pick a system that runs every frame and is performance-sensitive: the enemy AI update, the projectile physics step, the particle system tick, the UI update. You need a specific target, not "the whole game."

**2. Open the profiler and switch to the memory or allocations view.**
In Unity, open the Profiler window, switch to the Memory module, and look for the "GC Alloc" column in the CPU timeline view. Every row in the call tree shows how many bytes were allocated in that call and its children. In Unreal (C++), the GC is less of a concern for native code, but Blueprint VMs and FString operations can allocate — use Unreal Insights' memory track. In Godot 4, use the built-in profiler's "calls" view; the GDScript profiler shows call counts but not direct allocation bytes, so combine it with the monitor panel watching memory usage. In any .NET-based runtime, the dotnet-trace / PerfView / JetBrains dotMemory tooling shows allocations per call site.

**3. Run the game in a representative scenario.**
Load the scene or level where your hot loop fires. Let it run for 10–30 seconds with typical gameplay. Do not capture from the title screen or a loading screen — you want to profile the path players actually spend time in.

**4. Find the GC spikes.**
In the frame-time graph, find the tall spikes. Click one. Expand the call tree under the GC collection event. The profiler will tell you how much was collected and, in a good profiler, where the allocations that triggered the collection came from.

**5. Sort by GC Alloc, descending.**
In Unity's profiler CPU view, click the "GC Alloc" column header to sort. The biggest allocators float to the top. This is almost always revealing — the top three entries account for 80–90% of the total. They are usually not what you expected.

**6. Trace each top allocator back to source.**
Double-click a high-allocation row to jump to the call site. Read the code. Ask: "Why is this allocating?" Use the taxonomy above (boxing, string, closure, temporary collection, etc.) to categorize the cause.

**7. Rewrite the hot path to allocate zero.**
Apply one of the patterns in the next section. Commit to a strategy — pre-allocation, pooling, struct vs class, cached references — and rewrite.

**8. Profile again and compare.**
Run the same scenario. Compare the GC Alloc total per frame. Your target is near-zero for the hot path (some allocations from engine internals you do not control are acceptable). Check that the GC spikes in the frame-time graph have shrunk or disappeared.

**9. Check for regressions in behavior.**
Allocation-free code sometimes means the logic changed subtly (reusing a list that now has stale state, for example). Run your tests. Play through manually. Trust the profiler but verify the behavior.

---

## Produce the Artifact

This section walks you through demonstrating mastery of the lesson handle.

### Set Up a Deliberately Broken Hot Loop

Create a simple scenario that generates per-frame allocations. Here is an illustrative C# example (Unity-flavored, but the pattern applies anywhere):

```csharp
// EnemyManager.cs — deliberately bad version
void Update()
{
    // Allocates a new List every frame
    List<Enemy> nearbyEnemies = new List<Enemy>();

    foreach (Enemy e in allEnemies)
    {
        // String concatenation allocates every frame
        string tag = "enemy_" + e.Id;

        if (Vector3.Distance(transform.position, e.transform.position) < searchRadius)
        {
            nearbyEnemies.Add(e);
        }
    }

    ProcessEnemies(nearbyEnemies);
}
```

With 200 enemies and a 60 Hz update, `new List<Enemy>()` fires 60 times per second. The string concatenation fires 12,000 times per second. Run this and open the profiler.

### Capture the Baseline

Profile for 20 seconds. In Unity's profiler, the GC Alloc column for the Update call should show a nonzero number every single frame — probably tens of kilobytes. Observe the frame-time graph. There should be periodic spikes where GC.Collect appears.

Take a screenshot or note the numbers: bytes per frame, GC spike frequency, spike duration.

### Rewrite to Zero Allocation

```csharp
// EnemyManager.cs — allocation-free version
// Pre-allocated list, reused every frame
private List<Enemy> _nearbyEnemiesBuffer = new List<Enemy>(256);

void Update()
{
    _nearbyEnemiesBuffer.Clear(); // Clear does not deallocate; it sets Count = 0

    float radiusSq = searchRadius * searchRadius;

    foreach (Enemy e in allEnemies)
    {
        // No string allocation — compare by value directly
        float distSq = (transform.position - e.transform.position).sqrMagnitude;

        if (distSq < radiusSq)
        {
            _nearbyEnemiesBuffer.Add(e);
        }
    }

    ProcessEnemies(_nearbyEnemiesBuffer);
}
```

Key changes:
- The `List<Enemy>` is now a field, allocated once at construction.
- `Clear()` resets the logical size without freeing the backing array. The next frame reuses the same memory.
- `sqrMagnitude` replaces `Distance` to avoid a square root. This is a bonus optimization, but also note that `Distance` returns a float — no allocation there. The real win was removing `new List` and the string.
- The string tag was eliminated by changing the logic to not need it.

### Profile Again

Run the same scenario. The GC Alloc column for Update should now read 0 B. The frame-time graph should look much smoother, with the periodic GC spikes either gone or dramatically reduced in height and frequency.

If spikes remain, they are from a different source — keep investigating. The point of the lesson handle is that you can demonstrate the before/after relationship between specific allocations and GC spikes, not just that you made the number smaller.

### Document What You Found

Write two sentences (for yourself or a teammate):

*"Before: Update was allocating X bytes per frame due to Y. After: 0 bytes per frame. GC spikes went from Z ms every N frames to [absent / much rarer / shorter]."*

This habit — quantified before and after, with root cause named — is what separates systematic optimization from lucky guessing.

---

## Pitfalls

**1. Measuring allocation only in the editor, not in a build.**

The Unity editor adds significant overhead and its own allocations. Many GC allocation counts look different (often worse) in the editor than in a development build with the profiler attached. Always validate your fixes in a build.

*Fix:* Profile using a development build with deep profiling enabled, or attach the profiler to a development build running standalone. Use editor profiles only for rapid iteration.

**2. Clearing a list before returning it to a pool, then reading stale data.**

When you reuse a buffer by calling `Clear()`, the objects that were in it are no longer referenced by the list — but they still exist on the heap until GC runs. If your `ProcessEnemies` method stashes a reference to the buffer and reads it on the next frame, it will see the old data from the previous `Clear()`.

*Fix:* After calling `Clear()`, the buffer is logically empty. Any code that holds a reference to the buffer must understand this. Either document the reuse contract clearly, or copy results out before releasing the buffer.

**3. Treating "0 GC Alloc in Update" as "0 allocations ever."**

Some allocations happen in editor callbacks, in serialization, in asset loading, in physics callbacks. These are real but not part of your per-frame hot path. Hunting them to zero is often not worth the effort unless they are triggering spikes in contexts you care about.

*Fix:* Scope your zero-allocation target to the specific hot paths that run every frame. Accept managed allocations in one-time or infrequent paths (level load, save, UI navigation).

**4. Replacing one allocation with a different one.**

A common mistake after learning about `List.Clear()` reuse: the developer makes the list a field but also captures a lambda that closes over `this`, and now has a closure allocation on every method call that uses the lambda.

*Fix:* After each rewrite, re-profile. Do not assume you know all sources of allocation from reading code. The profiler always knows more than you do.

**5. Pre-allocating with a capacity that is too small, causing resize.**

`new List<Enemy>(16)` is better than `new List<Enemy>()` — but if you regularly add 200 enemies, the list will resize repeatedly, allocating new backing arrays. Each resize doubles capacity and allocates a new array.

*Fix:* Pre-allocate to the maximum plausible size, or to a number slightly above your typical count. `new List<Enemy>(256)` with a scene cap of 200 enemies means the list never resizes. This is a one-time allocation at startup, not a per-frame cost.

**6. Boxing enums or other value types through interface calls.**

You replaced `string.Format` with a hand-written approach and removed LINQ, but the code still calls a method that takes `object` with an enum argument. The enum gets boxed on every call and you wonder why the profiler still shows allocations.

*Fix:* Use generic methods instead of `object`-accepting methods where possible. For logging/debugging, check whether your logging framework supports structured logging without boxing. In C#, `string.Format` with value types boxes; `string.Create` / `Span<char>`-based approaches or format-free debug output do not.

**7. Assuming coroutines are free because they look like functions.**

A Unity coroutine started with `StartCoroutine(MyCoroutine())` allocates at minimum two objects: the iterator state machine class and the coroutine runner wrapper. Starting coroutines in Update — even to check a condition — burns allocations.

*Fix:* Start coroutines once and let them loop internally. For frame-delayed logic, prefer `Update` state machines or `UniTask` / `async`-based approaches that are allocation-friendly (UniTask in particular is designed for zero-allocation async in Unity game loops).

---

## Terms Used

- **Stack**: A region of memory managed automatically by function call/return. Data here is allocated and freed in LIFO order, at near-zero cost. Objects on the stack cannot outlive the function that creates them.
- **Heap**: A large shared memory region where objects can be allocated with arbitrary lifetimes. Requires explicit or garbage-collected deallocation. Allocations are more expensive than stack and involve runtime bookkeeping.
- **Stack frame**: The chunk of stack memory reserved for a single function call, containing that function's local variables and return address.
- **Heap allocation**: The act of claiming a region of heap memory for a new object at runtime.
- **Garbage collector (GC)**: A runtime component that automatically reclaims heap memory that is no longer reachable from any live reference.
- **GC pause / stop-the-world**: A period during which all application threads are halted so the GC can safely traverse the heap without concurrent mutations. The duration of this pause contributes directly to frame time.
- **Young generation / nursery**: The portion of the managed heap where newly allocated objects live. Collected more frequently and cheaply than the old generation.
- **Old generation**: The portion of the heap where long-lived objects are promoted after surviving young-generation collections. Collections here are expensive.
- **Generational hypothesis**: The empirical observation that most objects die young, which motivates generational GC designs.
- **Boxing**: The operation of wrapping a value type (struct, int, enum) in a heap-allocated reference-type wrapper so it can be passed where a reference type is expected. Incurs a heap allocation.
- **Unboxing**: The reverse of boxing: extracting a value type from its heap-allocated wrapper.
- **Closure**: A function that captures variables from its enclosing scope. In C# and similar languages, a closure is implemented as a compiler-generated class instance — a heap allocation.
- **Anonymous function / lambda**: An inline function expression. Can be a closure if it captures outer variables.
- **Iterator / coroutine state machine**: The class the compiler generates to implement a `yield return` iterator or coroutine. Allocated on the heap when the iterator is first created.
- **LINQ**: Language Integrated Query in C#. A set of extension methods for querying collections in a declarative style. Convenient but typically allocates enumerator objects per call — unsuitable for per-frame hot paths.
- **String interning**: A technique where string literals that are identical share the same heap object. Does not help with dynamically concatenated strings.
- **Immutable string**: A string whose contents cannot be changed after creation. Every operation that appears to "modify" a string actually creates a new one.
- **Buffer reuse**: The practice of allocating a collection or array once (or at startup) and clearing/resetting it between uses rather than reallocating each time.
- **sqrMagnitude**: The squared magnitude of a vector, computed without a square root. Used when only distance comparison is needed (comparing d² < r² is equivalent to d < r and avoids the sqrt cost).
- **GC Alloc**: Unity Profiler's per-frame column showing bytes allocated on the managed heap in a given call. A useful proxy for per-frame allocation pressure.
- **Interop boundary**: The interface between a managed scripting runtime (C#, Lua, GDScript) and the native C++ engine core. Crossing this boundary can generate allocations in the managed layer.
- **Development build**: A build of the game with profiling symbols and the profiler connection enabled, distinct from the release build. Used for accurate performance measurement outside the editor.

---

## Going Deeper

### What to practice before moving on

**1. Zero-allocation hot loop challenge.** Pick any system in your current or practice project that runs every frame. Profile it cold — before reading any code — using only the profiler's memory view. Write down every allocating call site. Then eliminate each one. Measure before and after. Do this for three different systems. By the third, pattern recognition will feel automatic.

**2. Find one hidden allocation you did not expect.** After you think you have eliminated all allocations in a loop, look again with the profiler. There is almost always one hidden source you missed — a foreach over a type you thought was safe, a LINQ call in a helper method two levels deep, a format string in a conditional debug log that still fires in non-development builds. Find it. Name it. Fix it.

**3. Read your runtime's GC documentation.** For Unity/C#: the Boehm GC (legacy) vs the incremental GC (available in Unity 2019+) have meaningfully different pause characteristics. The incremental GC spreads work across frames to reduce spike height at the cost of slightly higher steady-state overhead. Understanding when to enable it — and its limitations with pinned memory — is practical knowledge. For Godot: understand which types are reference-counted (RefCounted / Object subclasses) vs value types, because Godot's memory management is hybrid. For Unreal (C++): the GC manages UObjects specifically; avoid creating UObjects in hot loops and prefer POD structs instead.

**4. Instrument a StringBuilder or a fixed-size string-formatting alternative.** String building is one of the most common sources of per-frame allocations in UI code (showing health values, ammo counts, timers). Implement a simple integer-to-char-span formatter that writes into a pre-allocated `char[]` buffer and feeds it to a text component, with zero intermediate string allocations. This exercise teaches you exactly how string immutability and buffer reuse interact.

**5. Learn your profiler's allocation callstack capture.** In Unity, enable "Allocation Callstacks" in the Memory Profiler package or use the standalone Memory Profiler. In .NET, run `dotnet-trace` with the `gc-collect` keyword. In Unreal, use `LLM` (Low Level Memory) tags. Each profiler has a mode that goes beyond "this function allocated X bytes" and tells you "this specific line allocated X bytes, and here is the call chain." That level of precision cuts investigation time in half.

### The bridge to the next rung

You have now learned to see allocations — to use the profiler as a microscope that reveals the hidden creation and destruction of memory objects. You know that the GC is not magical: it is a consequence of how fast you fill the young generation, and its pauses are the price of careless heap use.

But there is a subtle limit to what "allocate zero per frame" means in practice. Sometimes you genuinely do need to create and destroy objects at runtime — enemies spawning and dying, projectiles appearing and disappearing, particles born and killed. You cannot always pre-allocate everything at startup, because you do not always know how many you will need, and keeping everything alive wastes memory.

The solution is not to avoid creation and destruction but to make it free at runtime: you pre-create a pool of objects, hand them out on demand, and return them when done — the storeroom stays stocked, no cutting board is ever actually thrown away, and the GC never sees new allocations. That is the subject of the next rung.

**L07 — Object Pooling and Steady State** is where allocation discipline meets object lifecycle management: how to design systems that maintain a constant memory footprint at runtime, eliminating both GC pressure and the performance cost of repeated construction and destruction.
