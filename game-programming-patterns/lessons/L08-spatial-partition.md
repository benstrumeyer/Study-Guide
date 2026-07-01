# L08 — Finding Things Fast: Grids, Quadtrees, and the Geometry of Performance

> **The O(n²) trap is the game dev version of leaving every light in the house on**: it works fine with five objects, bankrupts you with five thousand.

**Tier:** Advanced  ·  **Lesson handle:** Take a scene of thousands of moving units doing all-pairs proximity checks, measure why it crawls, then implement a uniform grid that turns each neighbor query into a check of nearby cells — and reason out loud about when a quadtree would beat the grid and when it wouldn't.

---

## Intuition

Picture a party at a sprawling venue. You need to find everyone standing within arm's reach of you. One approach: walk up to every single person in the building, measure the distance, and note down whoever is close. If there are 200 guests, that is 200 conversations just to find your neighbors. Now your neighbor does the same thing. Then the next person. You have just paid 200 × 200 = 40,000 interactions for a party that could have been managed in a few dozen handshakes by simply looking at who is standing in the same corner of the room as you.

That is the O(n²) pairwise problem. It is not a subtle bug — it is a structural choice that scales catastrophically. A scene with 100 units means 10,000 comparisons per frame. A scene with 1,000 units means 1,000,000. At 5,000 units you are asking your CPU to churn through 25 million distance checks sixty times a second. The physics will stutter. The players will notice. The frame budget will be gone before you even get to AI, rendering, or audio.

The Spatial Partition pattern — described by Robert Nystrom in *Game Programming Patterns* — is the systematic answer. Instead of distributing objects uniformly through your query logic, you distribute them by their position in the world. The data structure becomes a map of the world itself: objects that live close together in space are stored close together in memory (or at least reachable through the same few pointer hops). When you ask "who is near me?" you no longer ask every object. You ask the partition, and it hands you a short list of candidates drawn from the same neighborhood.

The party analogy holds all the way through: organize the venue into labeled zones — Zone A, Zone B, Zone C. Guests check in to their zone when they arrive and move their badge when they change zones. Now finding your neighbors is two steps: look up your zone, scan the dozen people in it. Everything else in the building is irrelevant.

---

## What's Actually Happening

### The O(n²) Pairwise Problem in Detail

All-pairs checks arise in at least three places every game reaches eventually:

1. **Collision detection** — does any unit overlap any other?
2. **Proximity queries** — which enemies are within targeting range?
3. **Line-of-sight and influence** — which objects can hear this sound, or fall inside this area-of-effect?

Without a partition, the naïve implementation looks like this (pseudocode):

```pseudocode
for each unit A in scene:
    for each unit B in scene:
        if A != B and distance(A, B) < threshold:
            handle(A, B)
```

For n objects that is O(n²) per frame. At n = 1,000 and 60 Hz, you are doing 60 million comparisons a second — most of them pointless, because unit A in the top-left corner of the map has zero chance of colliding with unit B in the bottom-right.

The insight that kills O(n²) is spatial locality: objects that cannot possibly interact are far apart, and far-apart objects can be ruled out by their coordinates alone, before you even compute a distance.

### Broad Phase and Narrow Phase

This insight is so valuable that professional physics engines split collision detection into two passes, a pattern called broad-phase / narrow-phase:

- **Broad phase**: rapidly discard pairs that obviously cannot be touching. The result is a list of *candidate pairs* — a much smaller set than all-pairs. Spatial partitions live here.
- **Narrow phase**: run an exact (and more expensive) overlap test on each candidate pair only.

The broad phase does not need to be precise. It just needs to be fast and conservative — it is allowed to include false positives (pairs that turn out not to overlap), but it must never miss true positives (pairs that actually do overlap). The narrow phase cleans up the false positives. The combination is dramatically faster than either approach alone.

Unity's PhysX integration, Unreal Engine's Chaos physics, and Godot's Jolt-based backend all use broad + narrow phase internally. When you call `Physics.OverlapSphere` in Unity, the broad phase is already doing the heavy lifting behind the scenes. But if you are writing your own game logic — unit targeting, ability radius, influence maps — you are responsible for not reinventing O(n²).

### The Uniform Grid

The simplest spatial partition is the **uniform grid**. You lay an invisible grid over the game world, with cells of a fixed size. Each object is assigned to the cell its position falls in. Neighbor queries become: find your cell, check your cell and the immediately surrounding cells (typically 3×3 in 2D, 3×3×3 in 3D), and compare against everything in those cells only.

```pseudocode
function cellIndex(position, cellSize):
    col = floor(position.x / cellSize)
    row = floor(position.y / cellSize)
    return (row, col)

function insert(unit):
    cell = cellIndex(unit.position, CELL_SIZE)
    grid[cell].add(unit)

function queryNeighbors(unit, radius):
    candidates = []
    minCell = cellIndex(unit.position - radius, CELL_SIZE)
    maxCell = cellIndex(unit.position + radius, CELL_SIZE)
    for row in minCell.row .. maxCell.row:
        for col in minCell.col .. maxCell.col:
            candidates.addAll(grid[(row, col)])
    return candidates
```

The critical design question is **cell size**. If a cell is much larger than the interaction radius, each cell contains too many objects and queries become expensive again — you are checking too many candidates per cell. If a cell is much smaller than the interaction radius, a query must touch many cells, and the per-cell overhead dominates. The sweet spot is a cell size roughly equal to the largest interaction radius you care about — that way a query almost always touches only a 3×3 block of cells, and each cell holds only a handful of objects on average.

For objects of heterogeneous sizes (a bullet and a tank in the same scene), this becomes a harder problem. One common approach is to pick the cell size based on the smallest frequent objects and give large objects a presence in multiple cells.

### Keeping the Grid Updated

A static scene is easy: build the grid once and query forever. Moving objects are harder. Every time a unit moves, you must:

1. Check whether it has crossed a cell boundary.
2. If yes, remove it from the old cell and insert it into the new one.

This is cheap if done per-move — O(1) to remove and O(1) to insert, because each object tracks which cell it currently belongs to. The update cost is proportional to how often objects cross cell boundaries, which is proportional to their speed relative to cell size. Fast units crossing small cells pay more update cost. This is the core tradeoff in every dynamic partition: the more frequently you update the structure, the more accurate it is, but the more CPU time it costs to maintain.

### Quadtrees and Octrees

A **quadtree** is a recursive grid. You start with one cell covering the entire world. When a cell contains more than a threshold number of objects (say, four), you split it into four equal quadrants. Each quadrant can split again, recursively, until cells are small enough or contain few enough objects. A query descends the tree: if a node's bounding box does not intersect the query radius, skip it entirely; if it does, recurse into its children.

An **octree** is the 3D equivalent — each node splits into eight children along all three axes.

The key advantage over a uniform grid: quadtrees adapt to the *distribution* of objects. In a scene where 5,000 units cluster in a city while the rest of the map is empty wilderness, a uniform grid wastes memory on empty cells. A quadtree only subdivides where objects actually live — the dense city gets fine-grained cells, the empty plains get one big cell. This adaptivity makes quadtrees excellent for non-uniform distributions.

The disadvantage: the tree structure is more expensive to update when objects move. Removing a unit from a leaf and potentially merging its parent node if the leaf count drops below threshold is more bookkeeping than the grid's O(1) remove-and-reinsert. Trees also have pointer-chasing overhead that grids avoid with flat array indexing — a real consideration once you care about CPU cache behavior (which Rung 9 will treat seriously).

Queries on a quadtree are O(log n + k) where k is the number of results returned, assuming a reasonably balanced tree. In the worst case — all objects in one spot — a quadtree degenerates toward O(n). Uniform grids do not have this worst case; they are always O(1) to look up a cell, though they can have bad constant factors when cells are overloaded.

### BSP Trees

A **Binary Space Partition (BSP) tree** divides the world by arbitrary planes (or lines in 2D), not aligned to the axes. At each internal node you choose a splitting hyperplane; everything on one side goes into the left child, everything on the other side goes into the right child. You recurse until each leaf is small enough.

BSPs were the backbone of Doom, Quake, and many early 3D games. Their superpower is that they can precompute a *back-to-front rendering order* for any camera position, which was critical before depth buffers were cheap. For collision and proximity queries their main advantage is the ability to cut the world along geometry-aligned planes — a wall in your game map can literally be the splitting plane, making "is this point on the inside of this wall?" queries trivially O(log n).

BSPs are expensive to build (construction is O(n log²n) or worse in the general case) and nearly always used for static geometry. Moving objects do not live in BSP trees — you typically pair a BSP for the static level with a grid or quadtree for dynamic entities.

### k-d Trees

A **k-d tree** is a BSP tree with a constraint: splits are always axis-aligned, and the splitting axis cycles in a round-robin fashion (x, then y, then z, then x again). This makes them simpler to implement than general BSPs and very fast for nearest-neighbor and radius queries in low-dimensional spaces.

k-d trees shine in point-cloud problems — finding the closest point in a set of millions of static points is classic k-d territory. Game uses include navmesh waypoint lookup, spline closest-point queries, and some audio occlusion systems. Like BSPs they are not great for frequently-moving objects; rebuilding or rebalancing a k-d tree is expensive. Some engines maintain a k-d tree over static navigation nodes and a separate grid for dynamic units.

### Bounding Volume Hierarchies (BVH)

A **Bounding Volume Hierarchy** wraps geometry in simple bounding volumes — typically axis-aligned bounding boxes (AABBs) or spheres — and organizes them into a tree where each parent node's bounding volume tightly encloses all its children. To answer "does ray R hit anything?" you start at the root: if the ray misses the root AABB, nothing is hit. If it hits, recurse into children. At each node, a miss prunes an entire subtree.

BVHs are the dominant structure for ray tracing and GPU ray-marching. Nvidia's RTX hardware literally implements BVH traversal in silicon. For game logic (rather than rendering), BVHs appear in physics engines for broad-phase collision among objects of varied shapes and sizes. Unity's DOTS physics and Unreal's Chaos both use BVHs or BVH-adjacent structures for their broad phase.

BVHs are excellent when objects have heterogeneous sizes. A uniform grid struggles when you have both a tiny bullet and a massive terrain chunk in the same scene — you cannot pick one cell size that works well for both. A BVH adapts: the terrain chunk sits near the root with a large bounding box; the bullet is a leaf with a tiny one.

Dynamic BVHs (where the tree restructures as objects move) are implemented in the Box2D and Bullet physics libraries. The algorithm incrementally reinserts objects whose bounding boxes have grown beyond their allocated node, using a heuristic called the *surface area heuristic (SAH)* to decide where to insert each new leaf for minimum expected query cost.

### Static vs. Dynamic Partitions

This is the most important design axis:

| | **Static partition** | **Dynamic partition** |
|---|---|---|
| **Best for** | Level geometry, navmesh, baked lighting probes | Moving units, projectiles, players |
| **Build cost** | Paid once, offline or at load time | Paid continuously as objects move |
| **Query cost** | Potentially very low; structure can be highly optimized | Slightly higher; structure may be suboptimal at any moment |
| **Examples** | BSP, k-d tree, precomputed BVH | Uniform grid, dynamic BVH, loose quadtree |

In practice, most games use a *layered* approach: a static partition for the world geometry and a dynamic partition (usually a grid) for moving entities. Queries that need to check both (e.g., "is there any obstacle or enemy within 10 meters?") query both structures and merge results.

### Memory vs. Speed

A uniform grid over a large world with small cells uses enormous memory, most of it empty. You can mitigate this with a **sparse grid** (a hash map from cell coordinates to cell data — only cells with objects allocated). Sparse grids give you the O(1) cell lookup of a flat grid with much lower memory for sparse worlds, at the cost of hash-map overhead and less cache-friendly access.

Quadtrees and BVHs use memory proportional to the number of objects, not the size of the world — better for sparse worlds, worse for dense uniform distributions.

There is also the **cache question**. A flat array grid stores its data in contiguous memory; iterating a 3×3 neighborhood is cache-friendly. A pointer-linked tree forces pointer chasing across heap allocations; each traversal step may be a cache miss. At the scale where spatial partitions matter, cache behavior is often the difference between a 2× and 10× speedup. Rung 9 will go deep on this; for now, remember it as a reason to prefer simpler flat structures over trees when either would give adequate query complexity.

---

## The Workflow (copy this)

**1. Profile first.** Before touching the data structure, run a profiler with your current n-squared loop. Note the frame time, the per-call cost, and the number of comparisons per frame. This becomes your before-measurement. Do not guess that the loop is the bottleneck; confirm it.

**2. Pick your interaction radius.** The dominant query shape drives your choice of partition. A fixed radius ("all units within 15 meters") maps cleanly to a grid with cell size ≈ 15 m. A variable radius or a nearest-k query maps better to a BVH or quadtree.

**3. Estimate object density.** Divide your total world area by your expected average object count. If average cells would hold under ~10 objects at your chosen cell size, a grid is likely the right first move. If the distribution is extremely non-uniform (dense clumps, vast empty space), consider a quadtree.

**4. Implement the uniform grid.** Unless you have a compelling reason not to, start here. It is the simplest partition to implement correctly and the fastest to iterate on. Keep cells as a flat array (or sparse hash map for large worlds). Track each object's current cell so removal is O(1).

**5. Integrate into the update loop.** On every move, check whether the object's new position falls in a different cell. If so, remove from old, insert into new. Do not rebuild the whole grid each frame — that negates the benefit.

**6. Re-profile.** Compare frame time, comparisons per frame, and memory usage. If the grid wins on all fronts, ship it. If query performance is still poor, consider: Is cell size wrong? Is the grid too sparse (switch to a sparse hash map) or too dense (use a larger cell size)?

**7. Evaluate alternatives only if the grid fails.** If your object distribution is highly non-uniform and the grid wastes too much memory or CPU on empty space, prototype a quadtree. Measure the same metrics. Choose based on data, not intuition.

**8. Document your choice.** Leave a comment in the code explaining: the cell size and why it was chosen, the expected n, and the profiled performance gain. Future maintainers will thank you when they need to change it.

---

## Produce the Artifact

Here is the self-check that this rung requires. Do it in three phases.

### Phase 1 — Observe the Problem

Create a simple simulation (or use an existing one). Place 2,000 units at random positions in a 1,000×1,000 world. Each frame, run this loop:

```pseudocode
for each unit A:
    for each unit B:
        if A != B and distance(A, B) < 50:
            unit A marks unit B as "in range"
```

Run it for 100 frames. Measure total time. Calculate: how many comparisons per frame? (Answer: 2,000 × 1,999 ≈ 4 million.) How many of those actually returned a neighbor? (Probably a few hundred, depending on density.) The rest — several million — are wasted. Write this down. This is your baseline.

### Phase 2 — Implement the Grid

Choose a cell size of 50 (matching the interaction radius). Your world is 1,000×1,000, so your grid is 20×20 = 400 cells. Use a flat 2D array; each cell holds a list of units.

```pseudocode
CELL_SIZE = 50
GRID_WIDTH = 20   // 1000 / 50
GRID_HEIGHT = 20

grid = 2D array of lists, size GRID_WIDTH x GRID_HEIGHT

function cellOf(position):
    col = clamp(floor(position.x / CELL_SIZE), 0, GRID_WIDTH - 1)
    row = clamp(floor(position.y / CELL_SIZE), 0, GRID_HEIGHT - 1)
    return (row, col)

function insert(unit):
    (row, col) = cellOf(unit.position)
    grid[row][col].add(unit)
    unit.currentCell = (row, col)

function remove(unit):
    (row, col) = unit.currentCell
    grid[row][col].remove(unit)

function onUnitMoved(unit):
    newCell = cellOf(unit.position)
    if newCell != unit.currentCell:
        remove(unit)
        unit.currentCell = newCell
        grid[newCell.row][newCell.col].add(unit)

function queryNeighbors(unit, radius):
    (centerRow, centerCol) = cellOf(unit.position)
    span = ceil(radius / CELL_SIZE)  // usually 1
    result = []
    for row in (centerRow - span) .. (centerRow + span):
        for col in (centerCol - span) .. (centerCol + span):
            if inBounds(row, col):
                result.addAll(grid[row][col])
    return result
```

Now rewrite your neighbor-finding loop:

```pseudocode
for each unit A:
    candidates = queryNeighbors(A, 50)
    for each unit B in candidates:
        if A != B and distance(A, B) < 50:
            unit A marks unit B as "in range"
```

Re-run for 100 frames. Measure again. With uniform random distribution of 2,000 units in a 1,000×1,000 world and cell size 50, each cell holds on average 2,000 / 400 = 5 units. A 3×3 neighborhood check covers at most 9 cells × ~5 units = ~45 candidates per unit. Total comparisons per frame: 2,000 × 45 = ~90,000 — roughly 45× fewer than the naïve approach.

Write down the actual improvement you measured. Note any cases where it was less than expected (distribution was not uniform? Cell size was wrong?).

### Phase 3 — Reason About Quadtrees

Now ask yourself: when would a quadtree beat this grid?

Walk through each scenario and write a one-paragraph answer for each:

**Scenario A:** The 2,000 units are not uniformly distributed — 1,800 of them cluster inside a 100×100 hotzone, and 200 are scattered across the rest of the 1,000×1,000 world. With cell size 50, the hotzone has 4 cells, each containing ~450 units. A query in the hotzone now has 9 cells × 450 = 4,050 candidates — far worse than intended. A quadtree would subdivide the hotzone further, capping each leaf at a manageable count. *The quadtree wins when distribution is highly non-uniform.*

**Scenario B:** The 2,000 units are uniformly distributed, but the world is 100,000×100,000 and your cell size is still 50. Your grid would need 2,000 × 2,000 = 4 million cells, most empty, burning hundreds of megabytes. A sparse hash map grid fixes the memory problem, but a quadtree also fixes it naturally. *Either a sparse grid or a quadtree wins for very large sparse worlds.*

**Scenario C:** The 2,000 units are uniformly distributed in a 1,000×1,000 world and the interaction radius is fixed at 50. The grid works perfectly as shown above. A quadtree would have similar query complexity but higher per-query constant factor (pointer chasing vs. array indexing) and higher update cost per moved unit. *The grid wins for uniform distributions with a fixed radius.*

**Scenario D:** You need nearest-k queries ("find the 5 closest enemies") rather than radius queries. A grid can answer this by expanding the search ring until you have k results, but this is clumsy and may scan too many cells. A k-d tree or BVH is built for nearest-neighbor queries and handles them with clean O(log n) guarantees. *Tree structures win for nearest-k when the interaction shape is not a fixed radius.*

By working through these four scenarios, you have internalized the real decision criteria. Write your answers in a notebook or comment. That reasoning is the artifact, alongside the working grid implementation.

---

## Pitfalls

**1. Choosing cell size arbitrarily or too small.**
Developers often pick a "round" cell size (e.g., 10 units because it's a nice number) without relating it to the interaction radius. A cell much smaller than the interaction radius means queries touch many cells per unit, and the per-cell overhead can exceed the savings.
*Fix:* Set initial cell size equal to your most common interaction radius. Adjust up if cell populations are too dense on average.

**2. Rebuilding the entire grid every frame.**
A common first implementation clears and re-inserts all objects each frame. This is O(n) per frame just for maintenance, which is acceptable but wastes the O(1) incremental update that the pattern enables.
*Fix:* Track each object's current cell. On move, only update the grid if the cell changed. For slowly moving objects in large cells, most moves require no grid update at all.

**3. Off-by-one in boundary cells.**
Objects at the exact edge of the world (position.x == 1000.0 in a 1000-wide world with cell size 50) can map to cell index 20, which is out-of-bounds for a 20-wide grid.
*Fix:* Always clamp cell indices: `clamp(floor(x / cellSize), 0, gridWidth - 1)`. Test with objects at world corners.

**4. Forgetting to check within the candidate set.**
The grid returns candidates — objects in nearby cells. You still need to do the exact distance check among candidates. Without the inner check, you will process pairs that are in adjacent cells but on opposite sides of the cell boundary, beyond the actual interaction radius.
*Fix:* Keep the exact distance (or overlap) check inside the inner loop over candidates. The grid culls the outer loop; the exact check culls the inner loop.

**5. Using a tree structure for uniformly distributed, fast-moving objects.**
Quadtrees and BVHs require rebalancing or reinsertion as objects move. For a real-time strategy game with 1,000 units all moving every frame, the maintenance cost of a quadtree can exceed the savings versus a grid.
*Fix:* Profile both. If objects move every frame and the distribution is uniform, the grid almost always wins on total update + query cost.

**6. Allocating a new list per cell per frame.**
Some implementations create fresh lists for each cell at the start of each frame. Allocation pressure at this rate kills performance through garbage collection spikes (in GC languages) or heap fragmentation (in C++).
*Fix:* Use pre-allocated lists per cell, or a pool of nodes. Clear the lists rather than destroying and recreating them.

**7. Ignoring object size in cell placement.**
A large object (a building with a 40-unit radius) placed in one cell will be missed by neighbor queries from units in adjacent cells if those queries only check the 3×3 neighborhood around the querying unit.
*Fix:* Either store large objects in all cells they overlap, or use a separate query for large static objects (often just a spatial hash or a secondary flat list scanned with broad bounding-box rejection). Many engines handle this by dividing objects into "small dynamic," "large dynamic," and "static" pools, each with a different structure.

---

## Terms Used

- **Spatial Partition**: The pattern of organizing objects by their position in the world so that proximity queries become fast by consulting only the relevant region of the structure, not every object in the scene.
- **O(n²) (quadratic complexity)**: An algorithm whose work scales with the square of the input size. For n objects doing pairwise checks, the work is proportional to n × n.
- **Broad phase**: The first pass of collision or proximity detection, responsible for quickly eliminating pairs that obviously cannot interact, producing a small candidate set.
- **Narrow phase**: The second pass that runs exact overlap or distance tests on each candidate pair produced by the broad phase.
- **Uniform grid**: A spatial partition that divides the world into a regular grid of equal-sized cells. Objects are stored in the cell their position falls in.
- **Cell size**: The width (and height/depth) of a single grid cell. Optimal cell size is typically equal to the dominant interaction radius.
- **Sparse grid**: A grid implemented as a hash map from cell coordinates to cell data, allocating memory only for occupied cells. Reduces memory for large sparse worlds at the cost of hash-map overhead.
- **Quadtree**: A tree where each node covers a square region and subdivides into four equal child quadrants when the object count exceeds a threshold. Adapts to non-uniform distributions.
- **Octree**: The 3D generalization of a quadtree; each node subdivides into eight child octants.
- **BSP tree (Binary Space Partition)**: A tree that recursively partitions space using arbitrary splitting planes. Used historically for static level geometry and visibility ordering.
- **k-d tree**: An axis-aligned BSP tree where the splitting axis cycles through dimensions round-robin. Efficient for nearest-neighbor queries in static or slowly-changing point sets.
- **Bounding Volume Hierarchy (BVH)**: A tree of bounding volumes (usually AABBs or spheres) enclosing geometry. Traversal prunes entire subtrees when the bounding volume misses a query shape. Dominant structure in ray tracing and GPU acceleration.
- **AABB (Axis-Aligned Bounding Box)**: A rectangular box whose faces are aligned to the world axes. Cheap to compute intersections against.
- **Dynamic partition**: A spatial partition that updates as objects move, paying continuous maintenance cost.
- **Static partition**: A spatial partition built once for data that does not move (level geometry, navmesh). Queries are fast; updates are expensive or impossible.
- **Surface Area Heuristic (SAH)**: A cost model used to choose where to split nodes in a BVH or k-d tree. Minimizes expected ray-intersection cost by preferring splits that reduce surface area of the resulting child bounding boxes.
- **Interaction radius**: The distance threshold beyond which two objects are considered not to interact. The primary parameter for choosing grid cell size.
- **Candidate pair**: A pair of objects identified by the broad phase as potentially interacting, passed to the narrow phase for exact testing.
- **Pointer chasing**: The performance penalty from accessing data through a chain of pointers to non-contiguous memory locations, causing CPU cache misses at each step.

---

## Going Deeper

**Practice before moving on:**

1. Implement a working uniform grid in your language of choice. Do not use a library — write the insert, remove, update, and query functions yourself. Test it with a simple 2D simulation of 2,000 moving dots checking proximity. Confirm that the results match the naïve O(n²) implementation (they must — correctness before speed).

2. Instrument both implementations with a frame timer and a comparison counter. Run them at n = 100, n = 1,000, n = 5,000. Plot the curves. You should see the naïve version grow as n² and the grid version grow as approximately n × (constant query cost per cell), which looks nearly linear.

3. Stress-test your boundary handling: put units at the exact corners of the world, move them across cell boundaries rapidly, and verify that no units disappear from or duplicate in the grid.

4. Read Robert Nystrom's Spatial Partition chapter in *Game Programming Patterns* (freely available at gameprogrammingpatterns.com). Pay attention to his discussion of object size versus cell size, and his note that the pattern is intentionally simple — the value is in the idea (organize by position), not in any particular implementation.

5. If you use Unity: look at how `Physics2D.OverlapCircleAll` and `Physics.OverlapSphere` are documented to work internally. Look at the NativeMultiHashMap in Unity's DOTS collection, which is how their ECS physics implements a spatial grid with job-system parallelism.

6. If you use Godot: examine the `PhysicsServer3D` broad-phase settings. Godot's BroadPhase2DBVH is a concrete example of a dynamic BVH in a production engine.

7. Optional deep dive: implement a loose quadtree, where each node's bounding box is twice the size of the tight quadrant. This eliminates the need to reinsert objects that straddle quadrant boundaries. Compare update-cost measurements against your strict quadtree.

**The bridge to Rung 9:**

You have now learned to ask *fewer* questions of the CPU — spatial partitions slash the number of comparisons your game logic must perform. But the questions you still ask matter enormously in how the CPU answers them. A grid that is theoretically O(1) per lookup can still be 5× slower than expected if its data is scattered across heap memory in a pattern the CPU's cache hates. Rung 9 — *Performance and the Machine* — is about the hardware reality beneath the algorithm: cache lines, branch predictors, SIMD lanes, and the Dirty Flag pattern (Nystrom's answer to the question "how do I avoid recomputing things that have not changed?"). Everything you have built so far, from Object Pools (L05) to Data-Driven Content (L07) to the spatial grid you wired up in this rung, will be examined through the lens of what the CPU actually does with the memory you have laid out. The spatial partition told you *which* objects to touch. The machine performance lesson will tell you *how* to touch them so the cache stays warm and the pipeline stays full.

---

*This lesson is part of the Game Programming Patterns — The Canonical Toolkit ladder. See `rubric.md` to rate your current rung, `concepts.md` for the conceptual route from beginner to mastery, and `dictionary.md` for a full glossary of terms across all ten rungs.*
