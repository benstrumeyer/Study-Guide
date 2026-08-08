# L04 — Pathfinding II: Navmeshes and Representing the World

> **The map is not the territory — but the wrong map makes your agents walk through walls**: how you represent space determines everything about path quality, performance, and authoring pain.

**Tier:** Novice  ·  **Lesson handle:** Given a level, choose among grid, waypoint-graph, and navmesh representations with justification, explain what 'baking a navmesh' produces, and show why raw A* output needs funnel-based smoothing before an agent walks it.

---

## Intuition

Picture a stranger giving you directions through a city they know poorly. They might say: "Go to the corner of Fifth and Main, then go to the corner of Eighth and Broadway, then go to the corner of Twelfth and Park." These are waypoints — discrete landmarks the person memorized. You can follow them, but between any two corners you have to improvise. If you're wide-shouldered and the alley between Eighth and Twelfth is too narrow, you'd better hope your directions accounted for that — they probably didn't.

Now picture a detailed hand-drawn map. The streets, sidewalks, and parks are all colored in. You can see at a glance that you could cut across the plaza in the park instead of hugging the road. You can see exactly where the walls are. You can find any path you like, not just the three corners someone picked for you. That map is a navmesh.

Between those two extremes sits a grid — like graph paper laid over the city, every square marked walkable or not. More information than waypoints, less elegant than a proper map. Great for some uses, badly suited for others.

The question of which "map" to give your AI agents is the subject of this lesson. We'll go deep on all three representations, then spend the majority of our time on navmeshes — the modern industry standard — including how they're built automatically, why the paths A* produces on them look terrible without a fixup step, and how the funnel algorithm turns those jagged paths into something an agent can actually walk.

---

## What's Actually Happening

### Three Ways to Represent Navigable Space

Before you can run A*, you need a graph: nodes and edges. The question is where those nodes come from and what they represent. Your three main choices each answer that question differently.

#### Grids

The simplest idea: overlay a regular grid on your level. Every cell is either walkable or not. Neighbors connect to adjacent cells — four-connected (cardinal directions only) or eight-connected (diagonals included). A* runs on this graph exactly as L03 described.

**Strengths.** Grids are trivially easy to construct. Mark a cell occupied if any geometry sits inside it. They also make it dead simple to handle dynamic obstacles: flip a few cells from walkable to blocked when a crate is pushed, flip them back when it moves. Many real-time strategy games (StarCraft, Age of Empires) use grids because the gameplay is tile-based anyway and the overhead is predictable.

**Weaknesses.** Space complexity explodes with large worlds. A 1 km² outdoor level at 50 cm resolution is a 2000×2000 grid — four million cells. At 10 cm resolution for precision, that's 100 million cells. Memory and search time scale accordingly. More painfully, grid paths have an aliasing problem: they consist of horizontal, vertical, and 45-degree diagonal moves. Agents following these paths look robotic, doing staircase movements across open space where they could walk in a straight line. You can mitigate this with post-processing (string pulling, which we'll cover), but the grid wasn't designed for it.

Grids also waste representation: in a large open field, millions of cells all say "walkable" and add no information. You're spending memory to describe emptiness.

#### Waypoint Graphs

The hand-placed approach: a level designer (or a script) manually identifies key positions — doorways, corners, platform edges, ladder tops and bottoms — and places navigation nodes there. Edges connect nodes that have clear line-of-sight to each other. A* runs on this hand-crafted graph.

**Strengths.** The graph is tiny. A hundred nodes might describe a large level adequately. Search is extremely fast. Designers have direct control over which routes AI agents favor.

**Weaknesses.** The coverage guarantee is weak. Nodes only exist where someone placed them. An agent navigating from node to node has no spatial information about the geometry between them; it just lerps its position. If a new obstacle appears between two connected nodes, the agent walks straight into it because the edge still says "passable." Large open areas need many closely-spaced nodes to feel natural, which erodes the size advantage. And when level geometry changes — say you're procedurally generating dungeons — you'd need to regenerate the waypoint graph from scratch, which is non-trivial.

Waypoint graphs were dominant through the 1990s and early 2000s (Quake, Half-Life, early Halo) because they were cheap and the levels were small enough that sparse coverage was acceptable. They feel dated today.

#### Navigation Meshes

A navmesh is a collection of convex polygons that exactly tile the walkable surface of a level. "Walkable surface" here means: geometry that an agent of a given size could stand on, given slope and clearance constraints. The polygons share edges — two polygons that share an edge are adjacent, and that shared edge is called a portal.

**Strengths.** A navmesh represents space continuously. An agent's position is a point inside a polygon, not a discrete cell. It can move to any position inside the mesh without artificial diagonal constraints. Because the polygons can be large and irregular, open areas are represented by a handful of big polygons rather than thousands of cells. The graph you hand to A* has nodes (polygon centers, or the polygon IDs themselves) and edges (adjacency through portals), and this graph tends to be much smaller than an equivalent grid even for complex geometry. Most importantly, the path-smoothing step (funnel algorithm) works beautifully on navmeshes: because you know the exact shape of each polygon and portal, you can compute the geometrically tightest path through them.

**Weaknesses.** Navmeshes are harder to build, especially automatically. They require a baking pipeline. Dynamic obstacles are more expensive to handle — you can't just flip a cell; you have to re-carve polygons. For highly dynamic environments with many moving, blocking objects, hybrid approaches (or grids for certain areas) make sense.

For the vast majority of 3D games, navmeshes win. That's why Unity's built-in system, Unreal Engine's Recast-based system, and Godot's NavigationServer all center on navmeshes.

---

### Baking a Navmesh

"Baking" a navmesh is the offline (or offline-ish) process of analyzing level geometry and producing the polygon mesh. The dominant algorithm for this, used by Unity, Godot, and many custom engines, is **Recast** — an open-source library by Mikko Mononen. Understanding Recast's pipeline gives you a mental model that transfers to every engine.

#### Step 1: Voxelization

Recast starts by rasterizing all static geometry into a voxel heightfield. Think of the level being filled with tiny cubes (voxels). Every voxel that solid geometry occupies is marked solid. The voxel size — your cell size and cell height parameters — determines navmesh resolution. Smaller voxels mean more accurate navmeshes but more baking time and memory. A typical cell size is 10–30 cm.

This isn't a 3D voxel grid in the Minecraft sense; it's a 2.5D structure (a "column-based" heightfield) — for each (x, z) column, Recast records the top surface height of any solid spans. Caves and multi-story levels require careful setup, but the core structure handles most cases.

#### Step 2: Walkability Filtering

Not all solid surfaces are walkable. Recast applies three filters, controlled by your bake settings:

- **Max slope angle** — surfaces steeper than this (typically 45°) are marked unwalkable. An agent can't stand on a cliff face.
- **Min walkable height** — clearance above a surface must be at least this tall (your agent's height plus some margin). Low ceilings and under-ledge spaces get culled.
- **Max step height** — the maximum vertical drop or rise between adjacent walkable cells that counts as a single step rather than a fall. Stairs work because each step is within the step height; a cliff edge doesn't because the drop is far larger.

After this pass, the heightfield has only walkable spans remaining.

#### Step 3: Agent Radius Erosion

Here's the most important and most misunderstood step. A real agent isn't a point; it has a physical radius (half its capsule width). If the navmesh extended all the way to a wall, the agent's center could be on the navmesh edge while its body was inside the wall — a collision. To prevent this, Recast erodes the walkable area inward by the agent radius. Any walkable cell within `agent_radius` cells of an unwalkable cell gets marked unwalkable.

The result is a "shrunken" walkable region. When you later pathfind on this region, the agent's center is always at least `agent_radius` away from any obstacle. You move a point, but it behaves like a capsule.

This is why **you must bake a separate navmesh for each meaningfully different agent size**. A tank and a soldier have very different radii. Using the soldier's tight navmesh for the tank will let the tank squeeze through corridors where it physically cannot fit. Using the tank's wider navmesh for the soldier wastes passable routes.

In Unity, the bake parameters described above map directly onto `NavMeshBuildSettings`, and a path query at runtime returns the already funnel-smoothed corners:

```csharp
var settings = new NavMeshBuildSettings {
    agentRadius = 0.4f,   // erosion distance from Step 3
    agentHeight = 1.8f,
    agentSlope  = 45f,    // max slope angle from Step 2
    agentClimb  = 0.4f    // step height from Step 2
};

NavMeshPath path = new NavMeshPath();
if (NavMesh.CalculatePath(transform.position, target.position, NavMesh.AllAreas, path))
    agent.SetPath(path);  // path.corners are string-pulled, not polygon centers
```

#### Step 4: Region Segmentation

Recast now divides the eroded walkable area into regions — contiguous blobs of walkable cells separated by gaps or obstacles. It uses a watershed or monotone partitioning algorithm to break the heightfield into regions that can each be cleanly converted to a polygon. The exact algorithm is a tuning parameter; different strategies favor either baking speed or polygon quality.

#### Step 5: Contour Tracing and Polygon Generation

Each region's boundary is traced to produce a polygon outline, then simplified to remove unnecessary vertices (the "max simplification error" parameter controls how tightly the polygon must fit the original voxel boundary). Finally, each region outline is triangulated or decomposed into convex polygons (Recast uses convex polygon decomposition because A* and the funnel algorithm both require convex polygons to work correctly).

The output is a collection of convex polygons covering all walkable area, with adjacency information encoded (which polygon shares which edge with which neighbor). This is the baked navmesh.

---

### Running A* on a Navmesh

With the navmesh in hand, A* works on the polygon graph: each polygon is a node, each shared edge is an edge in the graph. The cost between two polygon nodes is typically the distance between their centers (or a midpoint of the shared edge). A* with a Euclidean distance heuristic finds the cheapest sequence of polygons from the one containing the start point to the one containing the goal point.

This sequence is called the **polygon channel** or **corridor** — it's the "tube" of space you have to walk through. The problem is that the path A* returns is a list of polygon centers, not a walkable trajectory. Connecting polygon centers with straight line segments produces a jagged zig-zag that cuts corners too early, wastes distance, and looks bizarre in motion.

**This is why raw A* output on a navmesh is never used directly.** You always post-process it with path smoothing.

---

### The Funnel Algorithm (String Pulling)

The funnel algorithm is the standard path smoothing technique for navmeshes. The intuition: imagine you have a taut rubber band running from start to goal, threaded through the sequence of portals (shared edges) that A* identified. Gravity pulls the rubber band taut. Where it presses against portal edges, it bends; where it has room to be straight, it is. The funnel algorithm computes exactly this — the shortest path through the polygon channel.

The most common implementation is called the **Simple Stupid Funnel Algorithm (SSFA)**, described by Mikko Mononen (same author as Recast). The name is a joke — it's actually quite clever.

#### How the Funnel Works

You maintain three things:
1. An **apex** — the last "pinned" turn point. At the start, this is your start position.
2. A **left boundary** and **right boundary** — the two rays from the apex that define the widest possible cone (funnel) through the next portal. At the start, these point toward the two endpoints of the first portal.

Then you iterate through each successive portal:

- **Tighten the funnel.** For each new portal, you narrow the funnel by replacing whichever boundary the new portal endpoint falls on. If the new left endpoint is to the right of the current left boundary, it becomes the new left boundary (tighter). Same logic for the right boundary.
- **Detect a crossing.** If the new portal endpoint crosses the other boundary entirely — meaning the funnel has "collapsed" on one side — you've found a turning waypoint. The current boundary endpoint on that side becomes a waypoint (the path must turn there), and you reset the apex to that point, rebuilding the funnel from there.
- **Handle the goal.** When you reach the goal polygon, treat the goal position as a degenerate portal and apply the same crossing logic.

The result is a set of waypoints (the turns) plus straight segments between them. This is the string-pulled path — geometrically the shortest path through the channel that doesn't clip any portal edge. It's exactly what you'd get if you tied a string from start to goal, looped it through the portals, and pulled it tight.

#### Why This Matters Visually

Without string pulling, a navmesh path through an L-shaped corridor would go: center of polygon 1, center of polygon 2, center of polygon 3 — cutting a diagonal through the inside corner and zig-zagging across the corridor centerline. With string pulling, the path hugs the inside corner precisely and runs straight in the open portions. Agents look like they know where they're going.

One subtlety: the funnel algorithm gives you the optimal path for a point agent. A capsule agent with radius > 0 walks this path but also has its own avoidance layer (steering, which L05 covers) to keep from rubbing walls. The path from the funnel is a high-level route; the steering layer handles the close-up body-level avoidance.

---

### Off-Mesh Links

Navmeshes represent continuous walkable surfaces, but levels have deliberate discontinuities: ledges you jump off, ladders you climb, vents you crawl through, ziplines, teleporters. These cannot be represented as polygon adjacency because the physical traversal is non-walking.

**Off-mesh links** are hand-authored (or procedurally generated) connections that bridge two points on the navmesh that aren't geometrically adjacent. Each link has:
- A start point and end point (both snapped to the navmesh)
- A traversal cost (how expensive is this route? A long jump might cost more than walking the long way around)
- A traversal type (jump, drop, climb, teleport) — used by the animation system to play the right action

During A* search, off-mesh links appear as edges in the polygon graph just like portal edges. A* treats the cost as any other edge weight and routes through links when they're cheaper than walking the long way.

When an agent reaches the start point of a link, the navigation system hands control to a specialized traversal behavior — the agent plays a jump animation, gets physically moved to the endpoint (possibly via a scripted arc), and then resumes navmesh pathfinding from the other side.

In Unity's NavMesh system, off-mesh links can be added as `OffMeshLink` components or auto-generated by the bake step (Unity can detect drop-off edges and generate "jump down" links automatically). In Unreal, you use `NavLinkProxy` actors. In Godot, `NavigationLink3D` nodes serve this purpose.

---

### Dynamic Obstacles and Navmesh Carving

Baked navmeshes represent the world at bake time — static geometry only. But game worlds change: doors open, crates get pushed, NPCs stand in doorways. How do you handle moving obstacles?

#### The Problem

If a crate is pushed onto the navmesh, agents will pathfind straight through it because the navmesh doesn't know it's there. You need to update the navmesh representation when dynamic objects change the walkable surface.

#### Local Avoidance (Not Carving)

For moving agents — other NPCs, the player — the right solution is almost never to modify the navmesh. Instead, the steering layer (L05) handles local avoidance in real time. The navmesh gives the high-level path; steering makes the agent flow around other agents without collision. The navmesh isn't re-baked every time an NPC walks by.

#### Navmesh Carving (for Static-ish Obstacles)

For obstacles that block significant areas and don't move every frame — a parked vehicle, an opened/closed door, a crate that's been pushed and left — navmesh carving is the right tool. A **NavMesh Obstacle** component marks a region as blocked; the runtime system "carves" a hole in the local navmesh around it, cutting polygons at the obstacle boundary and removing the interior.

This is more expensive than flipping a grid cell but still fast enough for a moderate number of dynamic carvers. The key performance knob is **carving latency**: you typically don't re-carve every frame but instead trigger re-carving when an obstacle has moved more than a threshold distance. In Unity's NavMesh system, the `NavMeshObstacle` component with `carve = true` does this.

The tradeoff: many dynamic carving obstacles fragment the navmesh, increasing polygon count and path query time. There's a practical limit (dozens of large carvers, not hundreds). For scenarios with many blocking objects, a hybrid approach — a larger grid patch for the dynamic area, composited with the static navmesh — is sometimes used.

#### Full Runtime Navmesh Updates

Some games (often with procedurally generated content) need to update the navmesh at runtime when new geometry is placed: building construction, dungeon expansion, etc. Most engines support this via **NavMesh Tiles** — the navmesh is divided into rectangular tiles, and individual tiles can be rebuilt (re-baked) at runtime without invalidating the whole mesh. The cost is proportional to tile size. Keeping tiles small enough to rebuild quickly but large enough not to fragment excessively is a tuning exercise.

Recast's runtime re-tiling is the basis for this in engines that use it. Unreal Engine's navmesh is tiled by default; Unity's built-in navmesh requires the NavMesh Components package for tiled runtime updates.

---

### Hierarchical Pathfinding

For large worlds, even navmesh A* can be slow if the graph has thousands of polygons and the path spans a long distance. Hierarchical pathfinding adds a fast coarse layer above the fine-grained navmesh.

The classic approach: group polygons into clusters (rooms, areas, zones). Build a high-level graph where nodes are clusters and edges connect adjacent clusters. When pathfinding from one end of the world to the other:

1. Run A* on the high-level cluster graph to find the sequence of clusters to pass through.
2. Only run fine-grained navmesh A* within each cluster boundary as the agent actually approaches it (lazy refinement).

This is conceptually similar to how you navigate a city: you first decide to go from downtown to the airport (high-level), then navigate individual streets in each neighborhood as you pass through them (fine-grained). You don't need the street-level plan for the whole journey up front.

Hierarchical Pathfinding A* (HPA*) is a formalized version of this approach with provable near-optimality guarantees. Navigation Mesh Clusters (used in some custom engines) partition polygons by region and pre-bake cluster-to-cluster distances. Unreal Engine's navmesh includes a built-in hierarchical approach.

The benefit is dramatic: a path that would require searching 5,000 polygons in flat A* might require searching only 30 cluster nodes in the high-level pass. Real-time pathfinding for large open-world games depends on this kind of layering.

---

## The Workflow (copy this)

Here is the concrete procedure for setting up navmesh pathfinding in a game engine, from scratch:

1. **Mark static geometry.** Identify which objects are static (buildings, terrain, walls, fixed furniture). In Unity, enable "Static > Navigation Static" on these objects. In Unreal, they contribute to the navmesh automatically if they have blocking collision.

2. **Configure agent settings.** Set agent radius (half the character capsule width), agent height (full capsule height), max slope (degrees), and step height (max stair riser). These filter what's walkable. When in doubt, be conservative — a navmesh that's slightly too small is safer than one that lets agents clip walls.

3. **Bake the navmesh.** Run the bake step. Inspect the result visually: the colored overlay shows what's walkable. Walk around the preview and look for missing areas (step height too small), areas that should be blocked but aren't (slope too permissive), and gaps near walls (agent radius correct or too large?).

4. **Add off-mesh links.** Identify all intentional traversal discontinuities (drops, ladders, jumps). Author an off-mesh link at each one. Test that agents route through them as expected.

5. **Add NavMesh Agents / Characters.** Wire your NPCs to the navigation system. Each agent queries the navmesh at runtime: "find a path from my current polygon to the goal polygon."

6. **Verify path smoothing is on.** Most engine systems apply string pulling automatically. If your agents are zig-zagging, check that the path-following logic is using the smoothed waypoints, not raw polygon centers.

7. **Add dynamic obstacles.** Place NavMesh Obstacle components on objects that should block AI. Configure carving to be on, with an appropriate carving move threshold (e.g., 0.1 m — re-carve only when the obstacle moves more than 10 cm).

8. **Test edge cases.** Move the goal onto unwalkable geometry — does the agent pathfind to the nearest reachable point? Trigger a dynamic obstacle to block the only route — does the agent recompute? Stand the agent at a drop-off off-mesh link — does the animation play?

9. **Profile and tile if needed.** For large levels, enable navmesh tiling. Measure pathfinding query times; if any exceed your frame budget (typically you want pathfinding below 1 ms for a single query on the main thread, or use async queries), tune tile size or enable hierarchical nav.

---

## Produce the Artifact

Work through this exercise to confirm you can deliver the lesson handle on demand.

**Setup:** You are given three levels. For each one, decide: grid, waypoint graph, or navmesh? Justify your choice. Then answer the navmesh-specific questions.

---

**Level A: Classic real-time strategy (StarCraft-style)**
The level is a 256×256 tile overhead map. Units are tile-sized. Terrain is tile-based (grass, cliff, water). A resource-gathering unit needs to find a path from its base to a mineral patch.

*Your answer:* Grid. The gameplay is already tile-discrete — unit positions snap to tiles. The map is not large in absolute terms (65,536 cells is trivial), and the tile-based structure makes dynamic blocking (buildings placed on tiles) trivially handled by flipping cells. A navmesh offers no advantage when your world is already a grid, and waypoints would be under-specified for the high density of strategic options in an RTS map.

---

**Level B: 1990s-era first-person shooter (Quake-style)**
The level is a tightly authored 3D dungeon with corridors, arenas, and key rooms. It ships once and never changes. The AI budget is extremely tight. All important positions are bottlenecks (doorways, corridor intersections, arena edges).

*Your answer:* Waypoint graph. The level is small, hand-crafted, and static. The designer knows exactly which positions matter. Waypoints placed at doorways and corners give the AI all the positional reasoning it needs with minimal runtime cost. This is what Quake actually used. A navmesh would be overkill; a grid would waste memory on hallways.

---

**Level C: Modern open-world action game (The Witcher-style)**
The level is a large outdoor village with roads, buildings, gardens, and uneven terrain. NPCs patrol, seek cover, chase the player, and navigate ladders. Some crates are moveable. The world is loaded at runtime in streaming chunks.

*Your answer:* Navmesh (tiled, with off-mesh links and dynamic carving). The geometry is complex, 3D, and irregular — a grid would waste huge memory on open terrain and still alias badly. Waypoints couldn't cover all the organic movement needed across open ground. A navmesh handles irregular surfaces naturally, tiled navmesh enables streaming, off-mesh links handle the ladders, dynamic carving handles the moveable crates. This is exactly what production open-world games use.

---

**What does baking produce?**

Baking takes the raw level geometry (meshes, collision volumes) and outputs a set of convex polygons covering all surfaces an agent of the specified size can stand on. Specifically it produces:

- A polygon list with vertex positions in world space
- Polygon adjacency data (which polygon shares which edge with which neighbor — this is your pathfinding graph)
- Portal edge data (the exact shared edges, used by the funnel algorithm)
- Off-mesh link connection points (where hand-authored jump/ladder connections hook in)

The navmesh does NOT contain the original geometry — it's an abstraction over it, much smaller, optimized for pathfinding queries.

---

**Why does raw A* output need the funnel algorithm?**

A* on a navmesh finds the cheapest sequence of polygons. The path it returns is a list of polygon IDs — or at best, their centerpoints. Connecting centerpoints with straight lines produces a path that cuts corners unrealistically and zig-zags across open corridors. The funnel algorithm treats the sequence of portals (shared polygon edges) as a channel and finds the geometrically shortest path through it, producing a small set of actual turn waypoints. The result is a smooth path that hews tightly to obstacles at corners and runs straight in the open — exactly what a purposeful agent should do.

---

## Pitfalls

1. **Baking with the wrong agent settings, then scratching your head about holes.**
   Agents walk through narrow gaps and fall off ledges they shouldn't. Usually the agent radius or step height is wrong.
   *Fix:* After baking, always inspect the navmesh visually with the debug overlay on. Compare the navmesh boundary to the geometry. Adjust radius / step height / slope and re-bake. Don't trust defaults.

2. **Using one navmesh for agents of very different sizes.**
   A fat enemy walks through doorways it physically cannot fit through because the soldier navmesh is too tight. Or a small enemy can't reach areas it should because the tank navmesh eroded those corridors away.
   *Fix:* Bake a separate navmesh (or separate NavMesh Agent type in Unity, separate agent config in Unreal) for each meaningfully different agent radius. You can layer multiple baked meshes in the same level.

3. **Placing off-mesh links and forgetting to set traversal costs.**
   Every off-mesh link defaults to some cost. A shortcut across a gap might be assigned a cost lower than walking around, causing agents to always prefer the jump even when the difference is trivial and the jump animation is jarring.
   *Fix:* Set off-mesh link cost to reflect the real-world cost of the traversal (risk, energy, time). A risky jump should cost more than the equivalent walking distance.

4. **Expecting navmesh carving to handle fast-moving objects.**
   A NavMesh Obstacle carves in real time, but carving is expensive and has latency. A fast-moving car re-carves too slowly to be useful and tanks performance.
   *Fix:* Use navmesh carving for slow-moving or stationary objects (doors, pushed crates, parked vehicles). Use local avoidance / steering (L05) for moving characters and vehicles.

5. **Forgetting to handle the "no path found" case.**
   A* on a navmesh returns nothing if the goal is unreachable (different navmesh island, carved off). If your code assumes it always gets a valid path and indexes into an empty list, the agent freezes or crashes.
   *Fix:* Always null-check the path result. Fall back gracefully — idle in place, alert the game logic that the goal is unreachable, pick the nearest reachable point on the navmesh to the goal and path there instead.

6. **Not smoothing the path.**
   Agents zig-zag between polygon centers, looking confused and mechanical.
   *Fix:* Verify that the engine's path-following code is using string-pulled waypoints, not raw polygon centers. If you're writing your own navigation, implement the funnel algorithm before consuming the A* result.

7. **Assuming large navmesh tiles are always faster.**
   Huge tiles mean fewer tile boundaries to cross during pathfinding, but each tile takes longer to bake and longer to re-bake at runtime if you need dynamic updates.
   *Fix:* Profile both bake time and runtime query time. Match tile size to your update frequency needs. For mostly static levels, larger tiles are fine. For frequently-updated sections (e.g., a construction site), keep those tiles small.

8. **Ignoring hierarchical pathfinding in large worlds.**
   A* over thousands of polygons is slow enough to miss frame budgets. Agents pause noticeably before starting to move.
   *Fix:* Enable hierarchical pathfinding (available in most production navmesh systems). For custom implementations, cluster polygons into areas and build a two-level graph.

---

## Terms Used

- **Navigation mesh (navmesh):** A collection of convex polygons tiling the walkable surface of a level, used as the graph for pathfinding.
- **Grid:** A regular 2D or 2.5D array of cells, each marked walkable or not; the simplest spatial representation.
- **Waypoint graph:** A hand-authored set of navigation nodes connected by passable edges; the historical precursor to navmeshes.
- **Baking:** The offline process of analyzing level geometry and producing a navmesh (voxelization → walkability filtering → erosion → polygon generation).
- **Voxelization:** Converting continuous geometry into a 3D grid of volume elements (voxels) as a first step in baking.
- **Agent radius:** Half the physical width of an agent's collision capsule; used to erode the walkable area inward during baking so agent centers stay clear of walls.
- **Step height:** The maximum vertical rise or drop between adjacent surfaces that counts as a traversable step rather than a wall.
- **Max slope angle:** The steepest surface angle still considered walkable; surfaces beyond this are filtered out during baking.
- **Portal:** The shared edge between two adjacent navmesh polygons; the "doorway" from one polygon to the next in the polygon channel.
- **Polygon channel (corridor):** The sequence of adjacent polygons A* identified as the route from start to goal; the input to the funnel algorithm.
- **Funnel algorithm / SSFA (Simple Stupid Funnel Algorithm):** A path-smoothing technique that finds the geometrically shortest path through a polygon channel by progressively narrowing a cone (funnel) through each portal.
- **String pulling:** Informal name for the funnel-style path smoothing process — analogous to tying a string through the channel and pulling it taut.
- **Apex:** The current pinned vertex of the funnel — the last confirmed turning point in the string-pulled path.
- **Off-mesh link:** A manually authored connection between two non-adjacent navmesh points representing non-walking traversal (jump, ladder, teleporter).
- **NavMesh Obstacle / carving:** A runtime component that cuts a hole in the navmesh around a dynamic blocking object, making that area unpathable.
- **Carving latency:** The configurable threshold distance an obstacle must move before re-carving is triggered, used to limit carving overhead.
- **NavMesh tile:** A rectangular sub-region of the navmesh that can be independently baked or re-baked at runtime, enabling streaming and dynamic updates.
- **Hierarchical pathfinding:** A two-level (or multi-level) pathfinding approach where a coarse cluster graph gives a fast high-level route, then fine-grained A* refines it locally.
- **HPA* (Hierarchical Pathfinding A*):** A formalized hierarchical pathfinding algorithm that clusters nodes into abstract regions and provides near-optimal paths with much lower search cost.
- **Recast:** The dominant open-source navmesh baking library (by Mikko Mononen), used as the basis for Unity, Godot, and many custom engines' navmesh systems.
- **Detour:** The companion runtime pathfinding library to Recast; handles polygon queries, A* search, and path smoothing on the baked navmesh.
- **Erosion (agent radius erosion):** The bake step that shrinks the walkable area inward by agent radius so no valid navmesh position puts the agent center inside geometry.
- **Convex polygon:** A polygon where all interior angles are less than 180°; any two points inside it can be connected by a straight line that stays inside the polygon. Required by the funnel algorithm.
- **Continuous representation:** A spatial representation (like a navmesh) where positions are real-valued coordinates inside polygons, not discrete cells.

---

## Going Deeper

**Practice before moving on:**

- Open a 3D engine (Unity, Godot, or Unreal are all free) and bake a navmesh on any scene with at least one walkable floor and a few obstacles. Adjust agent radius and observe how the navmesh boundary changes relative to walls.
- Place a NavMesh Agent (or equivalent) and a goal marker. Run the game and observe the path. If the engine exposes a debug path visualization, confirm the smoothed waypoints look reasonable.
- Hand-author at least one off-mesh link (a drop from a ledge or a ladder). Verify the agent uses it when it's the shorter route.
- Find or write a minimal funnel algorithm implementation (the SSFA is small enough to code from scratch in an afternoon). Feed it a hand-constructed polygon channel and verify it produces the tightest path.
- Read Mikko Mononen's original Recast/Detour documentation and the SSFA article on his blog to see the real implementation details behind the concepts covered here.

**Reading:**

- Mononen, M. (2009). *Recast navigation* — the source repository README and documentation explain the baking pipeline in detail. The code is extensively commented.
- Tozour, P. (2002). "Building a Near-Optimal Navigation Mesh." In *AI Game Programming Wisdom*. This predates Recast but explains the polygon mesh concept clearly.
- Van den Berg, J. et al. (2008). "Reciprocal Velocity Obstacles for Real-Time Multi-Agent Navigation." — foundational paper for the local avoidance layer that complements navmeshes (preview of L05).

**Bridging to the next rung:**

The funnel algorithm gives you a sequence of waypoints — a high-level route. But a waypoint is not a behavior. An agent that simply moves toward each waypoint in turn will clip corners when it's wide, collide with other agents sharing the same narrow corridor, and look like it's on rails. The moment two NPCs are navigating the same space at the same time, their high-level paths don't account for each other at all.

This is where **steering** enters. Steering behaviors — the subject of Rung 5 — are the low-level, reactive layer that sits between "I have a target waypoint" and "I actually get there without bumping into things." Steering combines the navmesh path (which says where to go at a high level) with forces for separation, alignment, obstacle avoidance, and velocity matching. The result is agents that feel like they have bodies and awareness rather than agents that teleport between points. Navmeshes and steering are designed to complement each other: the navmesh handles global topology, steering handles local dynamics. Rung 5 teaches you the forces, the flocking rules, and how to compose them.
