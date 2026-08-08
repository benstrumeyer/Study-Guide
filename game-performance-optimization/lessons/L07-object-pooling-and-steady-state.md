# L07 — Reusing Objects So The Frame Never Hiccups

> **The garage is better than the graveyard**: never destroy what you can park and redrive.

**Tier:** Advanced  ·  **Lesson handle:** On demand, implement an object pool for a frequently spawned-and-destroyed entity (bullets, particles, enemies), warm it at load, and prove the steady-state gameplay shows no GC spikes and stable frame time.

---

## Intuition

Picture a car-rental lot at an airport. When a traveller arrives, the clerk doesn't commission a new car from the factory, drive it off the production line, and hand it over — that would take days and cost a fortune. Instead, there is a row of identical cars already sitting there, fuelled and clean. The clerk hands one over, the traveller drives it, returns it, and the next traveller gets the same car after a five-minute wash.

That lot is your **object pool**. The travellers are bullets, particles, enemies, projectile decals — anything your game spawns and destroys rapidly. The "factory commission" is what your engine does when you call `Instantiate` or `new` or `spawn` at runtime: it allocates heap memory, runs constructors, possibly loads assets, wires up components, triggers physics registration — a cascade of work that lands squarely in the middle of a frame and hands the garbage collector a bag of litter to deal with later. The "car wash" is your **reset step**: the lightweight act of returning an object to a known-clean state before the next rider.

A well-built pool turns a chaotic pattern — spawn on fire, destroy on impact, spawn on fire again — into a quiet steady state where no new heap memory is ever asked for during gameplay. The GC has nothing to collect because you never gave it anything new to find. Frame time stops spiking. Your profiler flatlines. Players stop noticing the stutter.

This is not a micro-optimisation. In games that fire dozens of bullets per second, or systems that pop hundreds of particles per hit, the difference between pool and no-pool can be five to twenty milliseconds of allocation cost redistributed across load time where nobody cares about it. That is the margin between 60 fps and 45 fps.

---

## What's Actually Happening

### Why Instantiate and Destroy Are Expensive

When you call a runtime-spawn function — whatever your engine calls it — several things happen at once:

1. **Heap allocation.** The allocator finds a free block of the right size, marks it used, updates bookkeeping structures. If the heap is fragmented, it may have to scan or compact.
2. **Constructor / initialiser chain.** Every component or child node initialises its own fields. Deeply nested prefabs or scene nodes multiply this cost.
3. **Asset referencing.** Mesh, material, audio clip — the engine may need to increment reference counts, check streaming state, or pull something off disk if it was evicted.
4. **Engine registration.** Physics broadphase, renderer culling structures, audio mixer — the new object must register itself with every subsystem it participates in.
5. **Garbage created for later.** On garbage-collected runtimes (Unity/C#, Godot/C#, JavaScript engines), the old object that just got destroyed becomes garbage. The collector will find it later — possibly mid-frame — and stall to reclaim it.

Destroy is roughly the reverse: deregistration, destructor/finaliser calls, potential reference-count drops that cascade. The combined cost of a spawn-destroy pair can range from tens of microseconds to several milliseconds depending on the object complexity and the state of the heap. Do that fifty times per second and you have burned your entire frame budget on overhead alone.

### The Pool Data Structure

An object pool is conceptually simple: a collection of pre-constructed instances, divided at any moment into **available** (parked, ready to lend) and **in-use** (currently live in the world). You need two operations:

- **Acquire (get / rent / spawn-from-pool):** Move one instance from available to in-use and return it to the caller.
- **Release (return / recycle / despawn-to-pool):** Move one instance from in-use back to available after resetting its state.

The data structure backing "available" is usually a **stack** or a **queue**. A stack (last-in, first-out) is cache-friendlier because the most recently returned object is still warm in CPU cache when you acquire it next — it is the same memory you just touched. A queue (first-in, first-out) gives you round-robin reuse, which can reduce visual repetition in particle effects (avoids the same particle appearing twice in a row in the exact same position). Choose based on what matters more for your use case.

### Preallocation and Warming the Pool

"Warming" the pool means creating all your instances at load time — before the first frame of gameplay — and parking them in the available collection. The game loop never sees the allocation cost because it already happened during the loading screen.

A proper warm-up loop looks like this in pseudocode:

```
procedure warm_pool(pool, prefab, count):
    for i from 1 to count:
        instance = engine_instantiate(prefab)        // allocate once, at load
        instance.set_active(false)                   // hide it from the world
        instance.reset_state()                       // ensure clean initial state
        pool.available.push(instance)
```

The key decisions are: what to preallocate (which entity types), and how many. We come back to sizing shortly.

### The Acquire / Release Lifecycle

**Acquire:**

```
function pool_acquire(pool) -> instance:
    if pool.available is empty:
        handle_overflow(pool)           // expand, warn, or return null
    instance = pool.available.pop()
    instance.set_active(true)
    pool.in_use.add(instance)
    return instance
```

**Release:**

```
function pool_release(pool, instance):
    assert instance in pool.in_use      // safety check (optional but valuable)
    instance.reset_state()              // ← the most important step
    instance.set_active(false)
    pool.in_use.remove(instance)
    pool.available.push(instance)
```

Nothing about this touches the heap allocator. The instance already exists. You are just shuffling a reference between two lists and toggling visibility.

```mermaid
stateDiagram-v2
    [*] --> Available: warm_pool() at load
    Available --> InUse: acquire()
    InUse --> Available: release(), reset_state()
    [*] --> InUse: pool exhausted, expand policy allocates new instance
```

*Every instance is in exactly one of two states — overflow allocates straight into use rather than growing "available."*

### Resetting State on Reuse — The Most Dangerous Step

This is where pools bite people. When a bullet is released, it carries residual state from its previous life: velocity, rotation, a target reference, a timer value, a flag that says "I already dealt damage." If you forget to zero that state and then hand the same instance to the next shot, the new bullet may teleport, deal damage immediately, or behave randomly.

A reset function should be **exhaustive** — it must touch every field the object's logic can read. The safest pattern is to enumerate every piece of mutable state the object owns and write it to its known-good default. Do not rely on "most fields are fine": the one you miss is the one that causes a heisenbug three months later.

```
procedure bullet_reset(bullet):
    bullet.position = Vector3.zero
    bullet.velocity = Vector3.zero
    bullet.owner = null
    bullet.damage = 0
    bullet.lifetime_remaining = 0
    bullet.has_hit = false
    bullet.trail_renderer.clear()
    bullet.collider.enabled = true
    // ... every field, explicitly
```

After resetting, the caller (acquire's caller) is responsible for initialising the instance for its new job — setting position, velocity, damage values, etc. The reset leaves the object blank; the caller writes the new context.

### Steady-State Zero-Allocation

The goal is a **steady state** where, during normal gameplay, the allocation rate is zero. This means:

- Every spawn goes through the pool's acquire path (no fallback `new` during play).
- Every despawn goes through release (no `Destroy` during play).
- The pool itself does not allocate during acquire or release (the lists are pre-sized; no list growth mid-frame).

To achieve the last point, pre-size your internal collections at pool creation. If your pool will hold 200 bullets, initialise your stack/queue with capacity 200 from the start. A dynamic array that grows doubles its internal buffer when full — that growth is an allocation.

You can verify zero-allocation by using your engine's profiler or memory allocation tracker, looking for GC events during a gameplay session and correlating them with pool activity. In Unity, the Memory Profiler and the GC Allocation row in the CPU timeline are the primary tools. In Unreal, Insights shows memory events. In Godot, the Debugger's Monitor tab shows allocations over time.

### Pool Sizing and Growth Policy

How many instances should you preallocate? This requires measurement, not guessing:

1. **Profile the live game.** Run a typical gameplay session, count the peak simultaneous live instances for the entity you are pooling. Add a 20–30% safety margin.
2. **Size to peak, not average.** Average usage might be 30 bullets in flight. Peak might be 90 during a firefight. Pool at 90 (or 120 with margin).
3. **Choose a growth policy for overflow.** Three options:
   - **Expand:** If the pool runs dry, allocate more instances at runtime. This spikes GC exactly once per expansion and then never again. Acceptable if expansions are rare and happen early in a session.
   - **Warn and expand:** Same as expand but log a warning so you know your preallocated size was too small. Use this in development; tune the size until warnings stop.
   - **Reject:** Return null and drop the spawn. Appropriate for cosmetic effects (a missing particle is invisible) but never for gameplay-critical objects (a missing bullet is a gameplay bug).
4. **Shrink policy.** Pools generally do not shrink at runtime — shrinking means destroying instances, which is the thing you were avoiding. Some pools implement a low-water-mark shrink during scene transitions when a GC pause is acceptable.

### Pooling Beyond Objects — Buffers, Particles, Audio Sources

The pattern extends beyond game entities.

**Byte buffers / arrays.** Networking code, serialisation, physics ray cast result arrays — anything that allocates a temporary array and throws it away is a pooling candidate. `System.Buffers.ArrayPool<T>` in .NET is the standard solution: a thread-safe, tiered pool of arrays, built into the runtime. Use it. Returning the buffer is critical — a buffer pool that leaks is worse than no pool at all, because the leaked buffer is still allocated but unused.

**Particle systems.** Most engines have a built-in particle pool because particles are the canonical high-frequency spawn case. In Unity, `ParticleSystem` manages its own particle buffer internally; you do not manage individual particle instances. What you do pool is the `ParticleSystem` component itself (the GameObject hosting it), so you avoid the cost of the system initialisation every time an explosion triggers. Acquire the system, play it, release it when `IsAlive()` returns false.

**Audio sources.** Every `AudioSource.PlayClipAtPoint` call in Unity creates a temporary GameObject, plays the clip, and destroys it — a classic allocation trap. Replace it with a pool of `AudioSource` components that you acquire, configure with the clip and position, play, and release when playback ends. This is especially important for footsteps, gunshots, or any effect that fires at high frequency.

**UI elements.** Scroll lists with hundreds of entries should pool their row widgets. This is the virtual list / recycler view pattern, well-known in mobile UI — the same idea, applied to game HUD elements.

---

## The Workflow (copy this)

Use this exact procedure when you are introducing an object pool for a new entity type.

1. **Identify the hot path.** Profile first. Find the entity being spawned and destroyed at high frequency during gameplay. Confirm it shows up in the GC allocation view or the instantiation cost view of your profiler. Do not pool something that is already cheap.

2. **Create a pool class / module.** Keep it generic if your language supports it, or write one per entity type if not. The pool owns a stack/queue of available instances and (optionally) a set of in-use instances for safety checking.

3. **Write the reset function.** List every field the entity logic reads. Zero or clear each one. Write a unit test if your engine supports it: construct an instance, run it for a bit, call reset, assert every field is at its default.

4. **Write warm-up.** At load time (loading screen, scene initialisation, not in `Start` of a per-entity script), call `warm_pool` with your prefab/template and your chosen count. Verify in the profiler that allocations occur only during load, not during play.

5. **Replace spawn calls.** Find every call site that was doing `Instantiate` / `new` / `spawn`. Replace with `pool.acquire()`. Immediately after acquire, call the entity's configure function to set its gameplay parameters for this use.

6. **Replace destroy calls.** Find every call site that was calling `Destroy` / `free` / `queue_free`. Replace with `pool.release(instance)`. Ensure release is called from every exit path: timeout, impact, out-of-bounds, scene unload.

7. **Add an overflow handler.** Decide: expand (log a warning + allocate more) or reject (log a warning + skip spawn). During development, expand-with-warning. Tune your preallocated count until warnings disappear. Ship with a silent expand or a fixed-size pool depending on your risk tolerance.

8. **Profile the steady state.** Run gameplay for 60–120 seconds. Check that the GC allocation chart is flat. Check that frame time is stable. If you see spikes, identify their source — usually a missed spawn/destroy call site or an internal list growth.

9. **Handle scene transitions.** On scene unload, release all in-use instances back to the pool (or destroy the pool entirely if it is scene-scoped). Do not let stale references dangle across scenes.

10. **Document the pool contract.** Write a short comment at the pool's definition stating: what type it holds, the expected preallocated count, the growth policy, and who owns release responsibility. Future maintainers must know not to call `Destroy` directly.

---

## Produce the Artifact

Here is a concrete walkthrough that delivers the lesson handle: a bullet pool that demonstrates zero GC allocations in steady-state gameplay. The pseudocode below is engine-agnostic; adapt field names to your engine.

### Step 1 — Define the pool

```csharp
// BulletPool.cs (Unity-flavoured C#, illustrative)
using System.Collections.Generic;
using UnityEngine;

public class BulletPool : MonoBehaviour
{
    [SerializeField] private GameObject bulletPrefab;
    [SerializeField] private int initialSize = 100;

    private readonly Stack<Bullet> _available = new Stack<Bullet>(100);
    private readonly HashSet<Bullet> _inUse = new HashSet<Bullet>(100);

    private void Awake()
    {
        WarmPool();
    }

    private void WarmPool()
    {
        for (int i = 0; i < initialSize; i++)
        {
            GameObject go = Instantiate(bulletPrefab, transform);
            Bullet b = go.GetComponent<Bullet>();
            b.gameObject.SetActive(false);
            b.ResetState();
            _available.Push(b);
        }
    }

    public Bullet Acquire()
    {
        Bullet b;
        if (_available.Count == 0)
        {
            // Expand path: log and grow
            Debug.LogWarning("[BulletPool] Pool exhausted — expanding. Tune initialSize.");
            GameObject go = Instantiate(bulletPrefab, transform);
            b = go.GetComponent<Bullet>();
        }
        else
        {
            b = _available.Pop();
        }

        b.gameObject.SetActive(true);
        _inUse.Add(b);
        return b;
    }

    public void Release(Bullet b)
    {
        if (!_inUse.Contains(b))
        {
            Debug.LogError("[BulletPool] Attempt to release an object not owned by this pool.");
            return;
        }
        _inUse.Remove(b);
        b.ResetState();
        b.gameObject.SetActive(false);
        _available.Push(b);
    }
}
```

### Step 2 — Define the Bullet component with an exhaustive reset

```csharp
public class Bullet : MonoBehaviour
{
    public float speed;
    public float damage;
    public float lifetimeRemaining;
    public bool hasHit;
    public GameObject owner;
    private TrailRenderer _trail;
    private Rigidbody _rb;

    private void Awake()
    {
        _trail = GetComponent<TrailRenderer>();
        _rb = GetComponent<Rigidbody>();
    }

    public void ResetState()
    {
        speed = 0f;
        damage = 0f;
        lifetimeRemaining = 0f;
        hasHit = false;
        owner = null;
        if (_rb != null)
        {
            _rb.linearVelocity = Vector3.zero;
            _rb.angularVelocity = Vector3.zero;
        }
        if (_trail != null)
            _trail.Clear();
        transform.localPosition = Vector3.zero;
        transform.localRotation = Quaternion.identity;
    }

    // Called by the gun after Acquire, before the bullet is live
    public void Configure(Vector3 position, Vector3 direction, float spd, float dmg, float lifetime, GameObject src)
    {
        transform.position = position;
        transform.rotation = Quaternion.LookRotation(direction);
        speed = spd;
        damage = dmg;
        lifetimeRemaining = lifetime;
        owner = src;
    }

    private void Update()
    {
        if (hasHit) return;
        transform.position += transform.forward * speed * Time.deltaTime;
        lifetimeRemaining -= Time.deltaTime;
        if (lifetimeRemaining <= 0f)
            BulletPool.Instance.Release(this);   // simplify with a singleton ref or event
    }

    private void OnTriggerEnter(Collider other)
    {
        if (hasHit) return;
        hasHit = true;
        // deal damage, spawn impact effect (via its own pool), etc.
        BulletPool.Instance.Release(this);
    }
}
```

### Step 3 — Warm at load, not in Start

The pool's `Awake` method fires during scene load. As long as the pool GameObject is in the scene (not spawned dynamically), warming happens before the first frame of gameplay. If you are using additive scene loading, warm inside `OnSceneLoaded` before unpausing gameplay.

### Step 4 — Verify in the profiler

In Unity:
1. Open **Window → Analysis → Profiler**.
2. Enable **CPU Usage** and expand the **GC.Alloc** row.
3. Play the scene. Fire bullets at maximum rate for 30 seconds.
4. Pause. Scrub through the timeline. Every frame during sustained fire should show **0 B** GC allocation in the GC.Alloc row.
5. Confirm frame time is stable (no spikes correlating with rapid fire).

If you still see allocations, use **Deep Profile** mode to identify the source. Common culprits: a `foreach` over a collection that boxes an enumerator, a string format call somewhere in the bullet's path, or a Unity event that is allocated on the fly.

### Step 5 — Screenshot or record the evidence

Take a screenshot of the flat GC.Alloc row during sustained bullet fire. This is your artifact: visual proof that steady-state gameplay produces no garbage.

---

## Pitfalls

1. **Forgetting to reset all state before reuse.**
   A bullet returned to the pool still has `hasHit = true`, `damage = 50`, and a reference to the enemy it killed. The next shot using that instance appears to deal no damage (hasHit guard fires immediately) and leaks a dangling reference to a dead object.
   *Fix:* Write the reset function first, before any other pool code. Treat it as the contract of the pool. If you add a new field to the entity later, immediately add it to the reset function — make this a code-review checklist item.

2. **Returning an instance twice (double-release).**
   An object is released on timeout and also released on impact, because both code paths fire in the same frame. Now the same instance is in the available stack twice. The pool hands it out to two different callers simultaneously, and you have two "different" bullets sharing one GameObject. Chaos follows.
   *Fix:* Add a boolean flag (`_isInPool`) on the instance. In release, check the flag, set it true, and skip if already true. In acquire, clear the flag. Alternatively, use the `_inUse` set check shown above — if the instance is not in `_inUse`, the release is invalid.

3. **Calling Destroy on a pooled object instead of releasing it.**
   A new team member, unfamiliar with the pool, calls `Destroy(bullet.gameObject)` directly. The instance is gone; the pool still has a reference to it in `_inUse`. Next frame, `_inUse` holds a null reference. Attempting to release it or iterate it crashes.
   *Fix:* Document the pool contract prominently. Consider wrapping the entity's `MonoBehaviour` so it overrides or hides Destroy-like paths. In Unity, you can define a `Despawn()` method on Bullet and instruct the team never to call `Destroy` on bullets directly.

4. **Pool grows without bound due to missed releases.**
   Every acquire expands the pool when it is empty. Releases are missed (a bullet flies off-screen and no out-of-bounds check releases it). Over a ten-minute session, the pool has allocated 5000 instances.
   *Fix:* Give every bullet a maximum lifetime timer that triggers a guaranteed release. This is a good practice regardless of pooling. Log the pool's high-water mark in development builds.

5. **Warming too early, before the prefab's assets are loaded.**
   Warming happens in a static constructor or before the asset loading pipeline has finished. The prefab is not ready; instantiation throws.
   *Fix:* Warm inside `Awake` or `Start` at the latest, or inside a dedicated loading phase after assets are confirmed ready. In addressable-heavy projects, warm only after the addressable load completes.

6. **Pooling an object that holds a scene reference that becomes stale across a reload.**
   The pool is a singleton that persists across scene loads (`DontDestroyOnLoad`). Pooled bullets hold a reference to the enemy they were tracking — an enemy that lived in the old scene and is now destroyed. On reuse, the stale reference causes a null-reference error or accesses garbage memory.
   *Fix:* On scene transition, call `Release` on every in-use instance and clear scene-specific references from every available instance. Treat cross-scene pooling as a special case requiring deliberate hygiene.

7. **Not pre-sizing the internal lists.**
   The pool's `_available` stack starts empty and grows as you warm it. Every growth doubles the internal array — allocations at load time that could be avoided, and unpredictable initial GC pressure.
   *Fix:* Pass the capacity to the collection constructor: `new Stack<Bullet>(initialSize)`. Pre-size every collection the pool uses.

8. **Visual stutter because the pool recycles the most-recently-used instance.**
   With a stack-backed pool, the same instance is handed out over and over if usage is bursty. A particle effect gets the exact same particle object each time, and the trail renderer still shows a ghost of the last position before the clear, causing a one-frame visual artefact.
   *Fix:* Use a queue (FIFO) for effects where visual repetition is noticeable. The oldest-returned instance is the one handed out next, maximising the time between reuses.

---

## Terms Used

- **Object pool:** A cache of pre-constructed instances that are borrowed and returned rather than created and destroyed.
- **Preallocation:** Creating all pool instances before gameplay begins, typically during a loading phase.
- **Warming the pool:** The act of preallocation; filling the available collection so the pool is ready to serve from the first frame of play.
- **Acquire (rent/get/spawn-from-pool):** The operation of taking an available instance out of the pool and marking it in-use.
- **Release (return/recycle/despawn-to-pool):** The operation of returning an in-use instance to the available collection after resetting it.
- **Reset function:** A method that writes every mutable field of an instance back to its default state, erasing all context from its previous life.
- **Steady-state zero-allocation:** A runtime condition where normal gameplay produces no new heap allocations and therefore no garbage for the collector.
- **GC spike:** A sudden frame-time increase caused by the garbage collector pausing the program to reclaim unreferenced memory.
- **Available collection:** The portion of the pool holding instances ready to be acquired; typically a stack or queue.
- **In-use collection:** The portion of the pool holding instances currently active in the world; used for ownership tracking and safety.
- **Growth policy:** The rule governing what the pool does when the available collection is empty: expand (allocate more), warn-and-expand, or reject.
- **Double-release:** A bug where the same instance is returned to the pool twice, resulting in one instance being handed out to two callers simultaneously.
- **High-water mark:** The maximum number of simultaneously in-use instances observed during a session; used to tune preallocated count.
- **ArrayPool\<T\>:** A .NET runtime-provided pool for arrays, used to avoid byte-buffer allocations in networking, serialisation, and similar systems.
- **Virtual list / recycler view:** The UI analogue of object pooling, where a scroll container reuses row widgets rather than creating one per data item.
- **Overflow:** The condition where the pool is asked for an instance and the available collection is empty; triggers the growth policy.

---

## Going Deeper

Before moving to the next rung, work through these exercises:

1. **Instrument your pool.** Add a diagnostic that logs the current available count, in-use count, and all-time expansion count every ten seconds during a development build. Run a full gameplay session and examine the report. Does the high-water mark match your preallocated count? Is expansion ever triggered? Tune until it is not.

2. **Pool a second entity type.** If you pooled bullets, now pool the impact particle systems that bullets trigger on hit. Notice that the particle pool must handle the case where a particle system is still playing when you try to release it — either wait for `IsAlive()` to return false, or stop the system forcibly before release.

3. **Write a generic pool.** If your language and engine support generics/templates, refactor your bullet pool into a `Pool<T>` that takes a factory function and a reset action. Now pooling a new entity type is five lines of configuration, not a full class.

4. **Measure the difference.** Create a branch of your project with pooling disabled (all acquires fall back to `Instantiate`, all releases call `Destroy`). Profile the frame time and GC allocation side by side. The visual difference between pooled and unpooled is your justification for the added complexity.

5. **Explore engine built-ins.** Unity has had `ObjectPool<T>` in `UnityEngine.Pool` since Unity 2021. Godot has no built-in pool abstraction but the pattern is idiomatic GDScript. Unreal Engine's `TObjectPool` and the actor recycling patterns in its gameplay framework are worth studying. Know what your engine gives you for free before writing your own.

**Recommended reading:** "Game Programming Patterns" by Robert Nystrom has a chapter dedicated to the Object Pool pattern, written with game-engine specifics in mind and freely available online. Skim it for the tradeoffs section — Nystrom is careful about when the pattern hurts you as well as when it helps.

---

You have now achieved zero-allocation steady state. Your game loop is no longer feeding the garbage collector. But here is the thing: the CPU does not care only about how many allocations you make — it also cares about *where in memory* the data it needs lives. Two objects can be the same size, created at the same time, and yet one of them causes the CPU to stall for hundreds of cycles every frame while the other blazes through in nanoseconds. The difference is **cache locality**: whether the data the CPU needs is sitting in fast L1/L2 cache, or whether the CPU has to go all the way out to main RAM to fetch it.

In Rung 8, we step inside the CPU and learn to think in cache lines. You will see why a naive object pool that leaves instances scattered across the heap can still produce cache-miss stalls even with zero GC, and how **data-oriented design** — laying out your entity data in flat arrays rather than scattered objects — closes that gap. The pool you just built is the prerequisite: once you understand that objects can be reused, you are ready to ask the deeper question of how they should be *arranged in memory* to keep the CPU pipeline fed.
