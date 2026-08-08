# L06 — Culling the Pairs: Broad vs Narrow Phase, Spatial Partitioning, and Raycasts

> **The phone-book problem**: checking every object against every other object is catastrophic at scale — so you stop doing it.

**Tier:** Intermediate  ·  **Lesson handle:** Implement a broad phase (uniform grid or sweep-and-prune) that culls non-neighboring pairs before narrow-phase tests, plus a ray-vs-AABB test used for a hitscan shot or a ground check.

---

## Intuition

Picture a party with two hundred guests. The host wants to find every pair of guests who know each other. One approach: walk every guest up to every other guest and ask. That is 200 × 199 ÷ 2 = 19,900 introductions. Now double the guest list to 400. Suddenly you have nearly 80,000 introductions. The cost grows with the square of the number of guests — this is what programmers mean by O(n²).

Your physics engine faces the same combinatorial explosion. With 500 objects in a scene, naively checking every pair costs about 125,000 tests per frame. At 60 frames per second. Most of those pairs are nowhere near each other — a coin in the top-left corner can never touch a boulder in the bottom-right corner this frame — but the naive loop doesn't know that, so it tests them anyway.

The solution the game industry settled on decades ago is exactly what a good party host does: arrange the room into tables. You only need to check pairs sitting at the same table or adjacent tables. Guests (objects) that are physically far apart are never introduced at all.

This "arranging into tables" is the **broad phase**. Its only job is to quickly produce a short list of *candidate pairs* — pairs that *might* be touching. The broad phase is allowed to be optimistic (it can include some pairs that turn out not to touch), but it must not be pessimistic (it must never exclude a pair that actually does touch).

Once you have that short list, you run your exact overlap tests from L05 — SAT, GJK, circle tests, whatever you like — on those candidates only. That is the **narrow phase**.

Think of it as a two-stage filter:

1. **Broad phase** — cheap, approximate, high recall. Gets you from 125,000 pairs down to, say, 200 candidates.
2. **Narrow phase** — expensive, exact, zero false negatives. Runs on those 200 candidates and produces the real contacts.

The ratio can be extraordinary. In a typical open-world game, the broad phase might discard 99.9% of the pairs before the narrow phase ever runs.

```mermaid
flowchart TD
    A["All object pairs<br/>(O(n²) candidates)"] --> B["Broad phase<br/>(grid / SAP / BVH)"]
    B --> C{"AABBs could overlap?"}
    C -->|No| D["Discard pair"]
    C -->|Yes| E["Apply layer/mask filter"]
    E --> F{"Layers compatible?"}
    F -->|No| D
    F -->|Yes| G["Narrow phase<br/>(exact SAT/circle/AABB test)"]
    G --> H["Contact manifold"]
```
*Broad phase and layer filtering discard the vast majority of pairs before any exact test runs.*

---

## What's Actually Happening

### The O(n²) problem in cold numbers

Let's be concrete. Each frame you have n dynamic bodies. A naive double loop:

```
for i in 0..n:
    for j in i+1..n:
        test_overlap(bodies[i], bodies[j])
```

produces n(n−1)/2 tests. Here is how that scales:

| Objects | Pairs |
|---------|-------|
| 50      | 1,225 |
| 200     | 19,900 |
| 500     | 124,750 |
| 1,000   | 499,500 |
| 5,000   | 12,497,500 |

A narrow-phase test for even a simple shape takes microseconds. Twelve million of them per frame at 60 Hz is simply not possible on consumer hardware. The broad phase is not an optimisation — it is a requirement for any non-trivial scene.

### Bounding Volumes as Cheap Proxies

Before picking a broad-phase algorithm, you need a shape that is cheap to test for overlap. The universal choice is the **Axis-Aligned Bounding Box (AABB)** — a rectangle (2D) or box (3D) whose sides are parallel to the world axes. You already built AABBs in L05. The key properties that make them ideal for broad phase work:

- **Cheap overlap test**: two AABBs overlap if and only if they overlap on every axis. Two 3D boxes: check x-intervals, check y-intervals, check z-intervals. Nine subtractions and six comparisons.
- **Trivial to compute**: just take the min and max of all vertex coordinates.
- **Conservative**: an AABB always contains its object, so if two AABBs do not overlap, the objects definitely do not overlap. No false negatives.

In 3D, bounding spheres are similarly cheap (one distance-squared test), but they tend to have more false positives for non-spherical objects, so AABBs dominate in practice.

---

### Broad-Phase Algorithm 1: Uniform Spatial Grid

The simplest real broad-phase is the **uniform grid** (also called a spatial hash grid or spatial partition grid). Divide the world into a regular grid of cells. Each cell is sized to be slightly larger than the largest object you expect. Each frame:

1. Clear the grid (or use a dirty-flag scheme).
2. For each object, compute which cell(s) its AABB overlaps. Insert the object's ID into those cells.
3. For each cell, check every pair of objects that are in that cell against each other.

Because only nearby objects land in the same cell, you automatically cull distant pairs.

**Choosing cell size** is the critical tuning knob. Too small: large objects span many cells and get inserted many times, bloating memory and re-checking pairs that share multiple cells. Too large: many objects pile into each cell and you lose the culling benefit. A common rule of thumb is to make cells roughly twice the diameter of the average dynamic object.

**Implementation note — the spatial hash**: For large or infinite worlds you can't allocate a grid array for the whole world. Instead, hash the (col, row) or (col, row, layer) cell coordinates into a fixed-size hash table. A fast hash like `(col * 73856093) XOR (row * 19349663) XOR (layer * 83492791)` modulo table size works well in practice. Collisions in the hash table mean slightly more pair candidates — a false positive — which is acceptable since the narrow phase filters them.

**Strengths**: Simple to implement, cache-friendly, works well when objects are roughly uniform in size.

**Weaknesses**: Falls apart when objects vary wildly in size (a pebble and a stadium). Requires global rebuild or incremental update each frame. Poor fit for very sparse worlds with clustered objects.

---

### Broad-Phase Algorithm 2: Sweep and Prune (Sort and Sweep)

**Sweep and prune** (SAP) — also called sort and sweep — exploits a mathematical fact: two AABBs can only overlap in 3D if they overlap on all three axes simultaneously. If you can quickly find pairs that overlap on the x-axis, then filter by y, then by z, you have your candidates.

The algorithm in one axis:

1. For each object, emit two events: an **open** event at its AABB's min-x, and a **close** event at its AABB's max-x.
2. Sort all events by their x position.
3. Walk the sorted list, maintaining an "active set" of objects whose intervals have opened but not yet closed.
4. Every time an open event is seen, the new object potentially overlaps all objects currently in the active set on the x-axis.
5. Every time a close event is seen, remove the object from the active set.

After this sweep, you have pairs that overlap on x. Repeat for y and z, then intersect the three pair lists. What remains are your candidates.

In 3D, the three-axis intersection is often done by maintaining per-axis pair sets and keeping a running count: a pair is a candidate iff it appears in all three axis sweeps (count == 3).

**Incremental SAP**: The big win with SAP is that it is extremely cache-friendly for incremental updates. Objects usually don't move far between frames, so the sorted list stays nearly sorted. A single pass of **insertion sort** on a nearly-sorted list is O(n + k) where k is the number of swaps, which is tiny when velocities are small. This makes incremental SAP one of the best-performing broad phases for scenes with many slowly-moving objects.

**Strengths**: Excellent for scenes with many objects, especially when they move slowly. No cell-size tuning. Naturally handles heterogeneous object sizes.

**Weaknesses**: One large object spanning the entire world still generates many pairs. Harder to parallelize than grid methods. Full re-sort is O(n log n) when object order scrambles (e.g., teleportation or spawning).

---

### Broad-Phase Algorithm 3: Bounding Volume Hierarchies (BVH) and AABB Trees

A **Bounding Volume Hierarchy** is a tree where each leaf node holds one object's AABB, and each internal node holds an AABB that tightly encloses all of its children. To find candidates for a given object, traverse the tree: if the object's AABB doesn't intersect a node's AABB, skip that entire subtree.

The beauty is that a single traversal prunes huge swaths of the scene in logarithmic time (for a balanced tree, O(log n) per query). BVHs are the dominant structure for:

- **Static geometry** (the level mesh, terrain): build once offline, query many times.
- **Raycasting**: follow the ray through the tree, skipping branches whose bounding boxes the ray misses.
- **Broad-phase self-collision**: traverse two trees simultaneously, pruning whenever their bounding boxes don't overlap.

**Dynamic BVH (AABB Tree)**: For dynamic objects, the BVH needs to be updated as objects move. Rebuilding the whole tree each frame is expensive. The practical solution — used in Box2D and Bullet — is a **dynamic AABB tree** that inserts and removes leaves incrementally, using rotations to rebalance, and **fattening** each leaf's AABB by a small margin (a few centimetres) so the leaf doesn't need to be re-inserted just because the object moved a little. Only when the object's real AABB escapes its fattened leaf AABB does the tree update.

**Fattening** is a subtle but important detail. Without it, a fast-moving object causes constant tree churn. With it, small movements are absorbed cheaply, and the margin is small enough that it doesn't cause many extra narrow-phase tests.

**Quadtrees and Octrees**: These are hierarchical grids — a square/cube that subdivides into four/eight equal children when a region becomes too crowded. They are conceptually simpler than BVHs but less efficient in practice because they use fixed subdivisions rather than object-tight bounds. You'll see them in older engines, tutorials, and situations where the simplicity is worth the cost.

---

### Collision Layers and Masks

Most engines layer a filtering step on top of the broad phase: **collision layers and masks**. Each object belongs to one or more layers (e.g., "player", "enemy", "projectile", "environment"). Each object also carries a mask specifying which layers it should test against.

Before (or after) the broad phase emits a candidate pair, the engine checks: does object A's mask include object B's layer, or vice versa? If not, skip.

This is a bit-field operation:

```
// pair (A, B) is testable if:
(A.layer_bits & B.mask_bits) != 0  OR  (B.layer_bits & A.mask_bits) != 0
```

Layers and masks are not a spatial optimization — they're a semantic one. They prevent the "bullet tests against other bullets" case without any spatial knowledge. Engines typically do this check as early as possible (even in the broad phase event loop) to avoid wasted work.

In Unity Physics, this maps to the **Layer Collision Matrix** in Project Settings. In Godot, every `CollisionObject` has `collision_layer` and `collision_mask` as bit fields. In Unreal, collision channels and responses serve the same role.

```csharp
// Unity: hitscan shot restricted to the "Enemy" and "Environment" layers
int mask = LayerMask.GetMask("Enemy", "Environment");
if (Physics.Raycast(gunMuzzle.position, gunMuzzle.forward, out RaycastHit hit, 100f, mask))
{
    Debug.Log($"Hit {hit.collider.name} at {hit.point}");
}
```

---

### Raycasting

A **ray** is a half-line: an origin point and a direction vector, extending to infinity (or capped at a max distance). **Raycasting** is the process of finding what the ray first hits (or all things it hits) in the scene.

Raycasts are everywhere in games:

- **Hitscan shooting**: "Did my bullet hit anything?" Fire a ray from the gun barrel, find the first object it intersects.
- **Ground probes**: "Is my character standing on something?" Cast a ray straight down from the character's feet.
- **Line-of-sight / vision checks**: "Can the enemy see the player?" Cast a ray between two points; if it hits a wall, blocked.
- **Camera collision**: "Is there a wall between the camera and the player?" Cast a ray, pull the camera to the hit point.

Raycasting into the broad phase works the same way: the ray is first tested against the BVH or grid to find candidate objects, then exact ray-vs-shape tests are done on candidates.

---

### Ray vs. AABB — The Slab Test

The most important raycast primitive is **ray vs. AABB**, because it's used both as a broad-phase step and as a final hit test for AABB-shaped geometry.

The **slab method** (also called the Kay-Kajiya method) works by treating the AABB as the intersection of three pairs of infinite parallel planes (slabs):

- x-slab: planes at x = min.x and x = max.x
- y-slab: planes at y = min.y and y = max.y
- z-slab: planes at z = min.z and z = max.z

A point is inside the AABB if and only if it is inside all three slabs simultaneously.

For a ray `P(t) = origin + t * direction`, find the t values where the ray enters and exits each slab:

```
t_enter_x = (box.min.x - origin.x) / direction.x
t_exit_x  = (box.max.x - origin.x) / direction.x
```

Because direction.x could be negative, swap t_enter and t_exit if needed so t_enter ≤ t_exit:

```
if t_enter_x > t_exit_x: swap(t_enter_x, t_exit_x)
```

Repeat for y and z slabs. Then:

```
t_enter = max(t_enter_x, t_enter_y, t_enter_z)  // latest entry across all slabs
t_exit  = min(t_exit_x,  t_exit_y,  t_exit_z)   // earliest exit across all slabs
```

The ray hits the AABB if and only if `t_enter <= t_exit` AND `t_exit >= 0` (the box isn't entirely behind the ray origin) AND `t_enter <= max_distance` (the box isn't beyond the ray's maximum reach).

The hit point is `origin + t_enter * direction`.

**Handling division by zero**: When `direction.x == 0`, the ray is parallel to the x-slabs. If the origin is outside the x-slab, there's no hit (return no intersection early). If it's inside, the x contribution is irrelevant (set t_enter_x = -infinity, t_exit_x = +infinity). Many implementations use IEEE floating-point's behavior: `1.0 / 0.0 = +inf` and `-1.0 / 0.0 = -inf`, which makes the comparisons work out correctly without an explicit branch — but verify this on your target platform.

---

### Ray vs. Sphere

The sphere test is elegant and worth knowing:

1. Let `L = sphere_center - ray_origin`.
2. Project L onto the ray direction: `t_ca = dot(L, direction)` (assuming direction is unit length).
3. If `t_ca < 0`, the sphere center is behind the origin. Check if `dot(L, L) <= radius²` (origin is inside sphere); otherwise no hit.
4. Compute `d² = dot(L, L) - t_ca²`. This is the squared perpendicular distance from the sphere center to the ray line.
5. If `d² > radius²`, the ray misses.
6. `t_hc = sqrt(radius² - d²)`.
7. The two intersection distances are `t_ca - t_hc` (entry) and `t_ca + t_hc` (exit). The nearer one (that is ≥ 0) is the hit.

---

### Ray vs. Plane

A plane is defined by a normal n and a distance d from the origin: `dot(n, P) = d`. The ray `P(t) = origin + t * direction` hits the plane when:

```
dot(n, origin + t * direction) = d
dot(n, origin) + t * dot(n, direction) = d
t = (d - dot(n, origin)) / dot(n, direction)
```

If `dot(n, direction) ≈ 0`, the ray is parallel to the plane (no hit, or infinitely many hits if it lies on the plane). Otherwise the hit is valid if `t >= 0`. The hit point is `origin + t * direction`.

This is the foundation for triangle intersection (Möller-Trumbore algorithm), which you can think of as ray-vs-plane followed by a barycentric-coordinate check to confirm the hit is inside the triangle.

---

### How Engines Wire It All Together

A full collision pipeline in a modern physics engine (Box2D, Bullet, PhysX, Jolt, etc.) looks roughly like:

1. **Update AABBs** — recompute bounding boxes from current transforms.
2. **Broad phase** — run the chosen algorithm (dynamic AABB tree in Bullet, SAP in older Box2D, AABB tree in Jolt and Box2D v3), produce candidate pair list. Apply layer/mask filters.
3. **Narrow phase** — run exact shape tests on candidates, compute contact manifolds (contact points, normals, penetration depths).
4. **Constraint solver** — resolve overlaps and apply impulses (L07 onwards).

Raycasting is a separate query path that also goes through the broad phase (the BVH or grid) before doing per-shape exact tests.

---

## The Workflow (copy this)

Follow this sequence every time you build or debug a collision pipeline:

1. **Wrap every collidable object in an AABB.** Compute `min` and `max` from the object's shape each frame (or incrementally). This is your currency for the broad phase.

2. **Choose your broad-phase algorithm** based on scene characteristics:
   - Roughly same-sized objects, grid-friendly world → uniform grid or spatial hash.
   - Many objects, slow movement → incremental SAP.
   - Mixed sizes, complex queries, raycasting → dynamic AABB tree / BVH.
   - Tiny project or prototype → skip it (just keep n small) or use a library.

3. **Insert every AABB into the broad phase.** For a grid, compute which cells the AABB covers and insert the object ID. For SAP, emit open/close events and sort. For a BVH, insert leaf nodes.

4. **Collect candidate pairs** from the broad phase. Apply layer/mask bit tests. This is your narrow-phase input list.

5. **Run narrow-phase tests** on candidates only. Use the exact shape tests from L05 (circle-circle, AABB-AABB, etc.). Record actual contacts.

6. **For raycasts**: query the broad-phase structure (skip cells or subtrees whose AABBs the ray misses), then do exact ray-vs-shape tests on the remaining candidates. Return the closest hit.

7. **Debug by visualising AABBs and the broad-phase grid/tree.** Most engines have a debug draw mode for this. If broad-phase candidate counts are unexpectedly high, your cell size or tree is poorly tuned.

8. **Profile separately.** Use your engine's performance tools to measure broad-phase time vs. narrow-phase time. If narrow phase dominates, your broad phase is under-culling. If broad phase dominates, revisit your data structure choice or insertion strategy.

---

## Produce the Artifact

Work through this in your language/engine of choice. The artifact has two parts.

### Part A — Broad Phase (Uniform Grid or Sweep and Prune)

**Option A1: Uniform Spatial Grid**

```pseudocode
CELL_SIZE = 64  // world units; tune to ~2x your largest object's radius

// Grid stored as a hash map: cell_key -> list of object IDs
grid = {}

function cell_key(col, row):
    return col * 100003 XOR row  // cheap hash; use a real hash in production

function aabb_cells(aabb):
    col_min = floor(aabb.min.x / CELL_SIZE)
    col_max = floor(aabb.max.x / CELL_SIZE)
    row_min = floor(aabb.min.y / CELL_SIZE)
    row_max = floor(aabb.max.y / CELL_SIZE)
    return all (col, row) pairs in [col_min..col_max] x [row_min..row_max]

function broad_phase(objects):
    grid.clear()
    for obj in objects:
        for cell in aabb_cells(obj.aabb):
            grid[cell_key(cell.col, cell.row)].append(obj.id)

    candidates = set()
    for cell_objects in grid.values():
        for i in 0..len(cell_objects):
            for j in i+1..len(cell_objects):
                a, b = cell_objects[i], cell_objects[j]
                pair = (min(a,b), max(a,b))
                candidates.add(pair)   // set deduplicates pairs in multi-cell spans

    return candidates
```

Test it: place 200 objects randomly. Print `len(candidates)`. It should be far less than `200*199/2 = 19900`. If it's not, your CELL_SIZE is too large.

**Option A2: Sweep and Prune (1 axis, 2D)**

```pseudocode
function broad_phase_sap(objects):
    events = []
    for obj in objects:
        events.append({ t: obj.aabb.min.x, id: obj.id, type: OPEN })
        events.append({ t: obj.aabb.max.x, id: obj.id, type: CLOSE })

    events.sort(by t)

    active = set()
    candidates_x = set()

    for event in events:
        if event.type == OPEN:
            for active_id in active:
                pair = (min(event.id, active_id), max(event.id, active_id))
                candidates_x.add(pair)
            active.add(event.id)
        else:
            active.remove(event.id)

    // Now filter candidates_x by y-axis overlap
    candidates = []
    for (a, b) in candidates_x:
        if aabbs_overlap_on_y(objects[a].aabb, objects[b].aabb):
            candidates.append((a, b))

    return candidates
```

For a 3D engine, add a third axis filter.

### Part B — Ray vs. AABB (Slab Test)

```pseudocode
struct RayHit:
    hit: bool
    t: float          // distance along ray; hit point = origin + t * direction
    normal: vec3      // surface normal at hit point

function ray_vs_aabb(origin, direction, box_min, box_max, max_dist):
    t_min = 0.0
    t_max = max_dist
    hit_normal = vec3(0, 0, 0)

    for axis in [X, Y, Z]:
        inv_d = 1.0 / direction[axis]
        t0 = (box_min[axis] - origin[axis]) * inv_d
        t1 = (box_max[axis] - origin[axis]) * inv_d

        if inv_d < 0:
            swap(t0, t1)

        if t0 > t_min:
            t_min = t0
            hit_normal = vec3(0, 0, 0)
            hit_normal[axis] = -sign(direction[axis])  // face normal pointing outward

        t_max = min(t_max, t1)

        if t_max < t_min:
            return RayHit(hit=false)

    return RayHit(hit=true, t=t_min, normal=hit_normal)
```

**Self-check — hitscan shot:**

1. Place an AABB enemy at position (10, 0, 0) with half-extents (1, 2, 0.5).
2. Fire a ray from origin (0, 0, 0) in direction (1, 0, 0).
3. Expected result: `hit=true`, `t=9.0`, `normal=(-1, 0, 0)` (hitting the left face).
4. Fire a ray in direction (0, 1, 0) (straight up). Expected: `hit=false`.

**Self-check — ground probe:**

1. Place a floor AABB from (-100, -1, -100) to (100, 0, 100).
2. Fire a ray from (5, 10, 5) in direction (0, -1, 0), max distance 20.
3. Expected: `hit=true`, `t=10.0` (hit at y=0), `normal=(0, 1, 0)` (floor normal pointing up).

Connect Part A and Part B: run the broad phase to collect candidate objects, then call `ray_vs_aabb` on each candidate's bounding box. Return the closest hit.

---

## Pitfalls

1. **Not deduplicating pairs in the grid broad phase.** An object near a cell boundary is inserted into multiple cells. Without deduplication, you'll generate duplicate pairs, wasting narrow-phase work and, worse, applying collision responses twice.
   *Fix:* Use a set for candidate pairs, keyed on `(min(a,b), max(a,b))`. Or track a "frame stamp" per pair in a hash map and skip pairs already seen this frame.

2. **Setting CELL_SIZE too large.** A cell that can hold every object in the scene offers zero culling — you're back to O(n²).
   *Fix:* Profile candidate count. If it's still near n(n−1)/2, halve the cell size (and accept more cells and possible memory growth).

3. **Forgetting that SAP candidates must still pass the y (and z) axis test.** The one-axis sweep gives pairs overlapping on x only. An object at (0, 0) and one at (0, 1000) can both have x-interval [0, 5] and appear as a candidate.
   *Fix:* After the x sweep, filter by y overlap. After y, filter by z. Only pairs that pass all axes are real candidates.

4. **Dividing by zero in the slab test without care.** If `direction[axis] == 0.0` exactly, `1.0 / 0.0` may or may not produce IEEE infinity on your platform/language, causing silent errors.
   *Fix:* Test explicitly: if `abs(direction[axis]) < EPSILON`, check whether `origin[axis]` is inside `[box_min[axis], box_max[axis]]`; if not, return no hit; if yes, skip that axis's slab contribution.

5. **Returning the wrong t value for the ground check.** The slab test returns `t_min` — the entry point. For a ground check fired downward, you want the point where the ray *first* touches the floor, which is the entry. But if you fire a ray from inside a collider (e.g., the character's feet are slightly embedded), `t_min` can be negative.
   *Fix:* Clamp `t_min` to 0 after the test, or start the ray from slightly above the character's feet. Many engines fire ground probes from a "probe origin" offset upward by a skin width.

6. **Confusing collision layer with collision mask.** Layer is "what am I?" Mask is "what do I interact with?" Setting both to the same value works for objects that collide with their own type, but "projectile should not collide with other projectiles" requires the mask to exclude the projectile layer.
   *Fix:* Draw a simple collision matrix on paper for your object categories. Fill it before writing the bit values.

7. **Rebuilding the entire broad phase from scratch every frame when an incremental update would do.** A full BVH rebuild is O(n log n). For scenes with 10,000+ objects, this is measurable.
   *Fix:* Use a dynamic BVH with fattened leaf AABBs (only re-insert leaves whose real AABB escapes its fattened AABB), or use incremental SAP with insertion sort on an already-sorted list.

8. **Testing ray vs. shape in world space when the shape is stored in local space.** A common engine mistake when writing custom ray tests.
   *Fix:* Transform the ray into the object's local space (multiply origin and direction by the inverse transform), run the test in local space, then transform the hit point and normal back. The normal transforms by the inverse-transpose of the rotation matrix (for non-uniform scales).

---

## Terms Used

- **Broad phase**: The first pass of collision detection. Quickly culls object pairs that are too far apart to possibly overlap, producing a short candidate list.
- **Narrow phase**: The second pass. Runs exact overlap tests (from L05: circle, AABB, SAT, GJK) only on the candidate pairs the broad phase produced.
- **O(n²)**: "Order n squared." Describes algorithms whose cost grows proportional to the square of the input size. For n objects, naively checking all pairs is O(n²).
- **Uniform spatial grid / spatial hash**: Broad-phase structure that divides the world into equal-sized cells and groups objects by which cells their AABBs occupy. Pairs are only tested if they share a cell.
- **Spatial hash**: A hash map version of the uniform grid for large or infinite worlds, where cell coordinates are hashed to a fixed-size table.
- **Sweep and prune (SAP) / sort and sweep**: Broad-phase algorithm that sorts AABB interval endpoints on one or more axes and uses the sorted order to find overlapping intervals without testing all pairs.
- **Active set** (in SAP): The running set of objects whose x-interval has opened (AABB min-x passed) but not yet closed (AABB max-x not yet reached) during the SAP sweep.
- **Bounding Volume Hierarchy (BVH)**: A tree where each node's AABB encloses all AABBs in its subtree. Enables O(log n) candidate lookup by pruning subtrees whose bounding box doesn't overlap the query object or ray.
- **Dynamic AABB tree**: A BVH designed for objects that move, using incremental leaf re-insertion and fattened bounding boxes to minimise per-frame rebuild cost.
- **Fattening** (BVH): Expanding each leaf's stored AABB by a fixed margin so small object movements don't trigger re-insertion into the tree.
- **Quadtree / Octree**: Hierarchical grid that recursively subdivides space into 4 (2D) or 8 (3D) equal children. Simpler than a BVH but less tight-fitting.
- **Collision layer**: A bit flag indicating what category an object belongs to (e.g., "player", "enemy", "terrain").
- **Collision mask**: A bit field indicating which layers an object should be tested against.
- **Ray**: A half-line defined by an origin point and a direction vector, extending to a maximum distance.
- **Raycast**: A query that finds the first (or all) object(s) a ray intersects in the scene.
- **Hitscan**: A raycast used to resolve instant-travel projectile hits (bullets, lasers) — "did the shot hit anything this frame?"
- **Ground probe**: A downward raycast from a character's position used to detect floors, slopes, and drop-offs.
- **Line-of-sight check**: A raycast between two points used to determine whether vision is blocked by geometry.
- **Slab test (Kay-Kajiya)**: Ray-vs-AABB algorithm that treats the box as the intersection of axis-aligned slab pairs and computes entry/exit t values per axis.
- **t value**: The scalar parameter along a ray: `point = origin + t * direction`. t=0 is the origin; t=1 is one direction-length away.
- **Hit normal**: The surface normal of the geometry at the ray's hit point, pointing outward. Used to reflect projectiles, orient decals, determine slope angle, etc.
- **Candidate pair**: A pair of objects that the broad phase believes *might* be touching, and therefore passes to the narrow phase for an exact test.
- **False positive** (broad phase): A candidate pair that the narrow phase proves is not actually overlapping. Acceptable as long as not excessive.
- **False negative** (broad phase): A real overlap the broad phase missed and never sent to the narrow phase. **Never acceptable** — results in tunnelling and ghost collisions.
- **Insertion sort**: A sort algorithm efficient on nearly-sorted data, used for incremental SAP updates. O(n + k) where k is the number of out-of-order elements.

---

## Going Deeper

**Before moving to L07, solidify this rung:**

- Implement the uniform grid broad phase for a 2D scene with 300 randomly placed AABBs. Measure how many candidate pairs it produces vs. the naive n² count. Visualise the grid with debug lines.

- Implement the slab test and test it with a ground probe beneath a moving character. Draw the ray and hit normal. Verify the normal flips correctly when firing from below a floor.

- Try both broad-phase algorithms (grid and SAP) on the same scene. Profile them. Note when one is faster.

- Read the Box2D v3 source (`src/collision/b2_broad_phase.*`) or the Jolt Physics `BroadPhaseLayer` documentation to see how production engines structure this. Notice how they handle AABB fattening and incremental updates.

- Experiment with collision layers and masks in your engine. Create three object types (player, enemy, bullet) and configure them so bullets don't hit each other but hit both players and enemies, and enemies and players collide with each other and with the environment.

**Bridging to L07 — Convex Collision and the Separating Axis Theorem:**

Everything you have built so far — AABBs, circles, and your new broad phase — handles *axis-aligned* or *rotationally symmetric* shapes. The moment your game introduces a rotated rectangle, a hexagonal tile, a car body, or any polygon that doesn't align to the world axes, your current narrow-phase tests break. L07 introduces the **Separating Axis Theorem (SAT)**, which is the mathematical foundation for exact overlap detection between any two convex shapes, regardless of orientation. You will see how SAT generalises the axis-aligned AABB overlap test you already know — in fact, the AABB test is a degenerate case of SAT — and how to find not just *whether* two shapes overlap but *how much* and *in which direction*, giving you the data you need to push shapes apart correctly.