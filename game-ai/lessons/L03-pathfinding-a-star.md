# L03 — Pathfinding I: Graphs, Grids, and A*

> **The map is not the territory, but the graph is both**: A* finds the shortest path through any searchable space by combining the cost you've already paid with a smart guess about what's left.

**Tier:** Novice  ·  **Lesson handle:** Hand-trace A* across a small weighted grid with obstacles, writing the open set and the g, h, and f values at each step, and explain why an admissible heuristic must never overestimate the true remaining cost.

---

## Intuition

Imagine you're standing in a corn maze. You want to reach the exit. You have two pieces of information at any moment: how far you've walked to get to where you currently are, and a rough guess of how far the exit might be from here (you can see a flag above the exit and estimate the straight-line distance).

A bad strategy: always pick the turn that feels closest to the exit, ignoring how far you've already detoured. That's Greedy Best-First Search — it charges toward the goal and gets trapped in dead ends.

Another bad strategy: methodically explore every corridor in order of how far you've walked, never using the flag as a guide at all. That's Dijkstra's algorithm — it's guaranteed to find the shortest path, but it wastes effort exploring corridors that are heading away from the exit.

A* (pronounced "A-star") combines both instincts. At every junction, it asks: "What's the total cost of the cheapest path I know to this spot, plus my best estimate of what it'll cost to reach the exit from here?" It keeps exploring the junction where that combined number is lowest. If your estimate of the remaining distance is honest — never an overestimate — A* is guaranteed to find the shortest path, and it does so by focusing its effort on the directions that look most promising.

That honesty requirement is the heart of the algorithm. Everything else is bookkeeping.

---

## What's Actually Happening

### Graphs: The Universal Language of Connection

Before A* makes sense, you need to understand what it's searching through.

A **graph** is just a collection of **nodes** (also called vertices) connected by **edges**. That's it. Nodes represent places, states, or things. Edges represent the connections between them. Each edge can optionally carry a **cost** — a number representing how expensive it is to travel along that edge. A graph with costs on its edges is called a **weighted graph**.

Graphs are an extraordinarily general abstraction. A city road network is a graph (intersections are nodes, roads are edges, travel time is cost). A chess game is a graph (board positions are nodes, legal moves are edges). A dialogue system is a graph (conversation states are nodes, player choices are edges). A 2D tile map is a graph (tiles are nodes, adjacency is edges, terrain type determines cost).

Edges can be **directed** (one-way streets) or **undirected** (you can travel either direction freely). In most game pathfinding grids, edges are undirected — moving from tile A to tile B costs the same as moving from B to A — but directed graphs come up constantly in navmesh pathfinding and more complex world representations.

### Grid Maps: Graphs in Disguise

Most beginner game AI starts with a grid map: a 2D array of tiles where each tile is either passable or an obstacle. This is just a graph in disguise. Each passable tile is a node. Each pair of adjacent passable tiles shares an edge. The cost of an edge might be uniform (1 for every step) or might vary by terrain — moving through a swamp tile costs more than moving across a road.

The four-directional grid (up, down, left, right) is the simplest. Eight-directional grids add diagonal movement, which introduces a subtlety: a diagonal step is longer than a cardinal step (roughly 1.414 times longer if you care about geometric accuracy, though many games just use 1 for simplicity). The choice matters when your heuristic needs to be accurate.

### Breadth-First Search: The Baseline

Before Dijkstra and A*, it helps to understand **Breadth-First Search (BFS)**, which is the simplest possible graph search.

BFS explores the graph in layers. It starts at the source node, visits all nodes one step away, then all nodes two steps away, and so on — always expanding the shallowest unexplored frontier first. It uses a **queue** (first-in, first-out) to manage which node to visit next.

BFS guarantees that the first time it reaches the goal, it has found the path with the fewest edges — the fewest steps. But "fewest steps" is only the same as "lowest cost" when all edges have equal cost. The moment terrain costs vary, BFS can return paths that cross many cheap swamp tiles instead of fewer expensive road tiles, and miss the actually-cheapest route.

### Dijkstra's Algorithm: Handling Variable Costs

**Dijkstra's algorithm** (pronounced "DIKE-struh") solves the variable-cost problem. Instead of a queue sorted by depth, it uses a **priority queue** sorted by **g cost** — the actual cumulative cost of reaching each node from the start along the best known path.

The procedure:

1. Set the g cost of the start node to 0. Set all others to infinity.
2. Put the start node in the priority queue.
3. Pull the node with the lowest g cost from the queue. This is the current node.
4. For each neighbor of the current node, calculate: `tentative_g = current_g + edge_cost`. If this is lower than the neighbor's known g cost, update the neighbor's g cost and record that you arrived via the current node. Push the neighbor into the priority queue.
5. Mark the current node as "done" (closed). Never revisit it.
6. Repeat from step 3 until you pull the goal node from the queue.

Dijkstra is guaranteed to find the lowest-cost path in a graph with non-negative edge weights. But it has a blind spot: it explores in all directions equally. If the goal is to your right, Dijkstra will spend just as much time exploring to your left. It's thorough, not directed.

### A*: Adding a Compass

**A*** keeps everything Dijkstra does and adds one ingredient: a **heuristic function** h(n), which estimates the cost of reaching the goal from node n.

Instead of sorting the priority queue by g cost alone, A* sorts by **f cost**:

```
f(n) = g(n) + h(n)
```

- **g(n)**: the actual cost of the cheapest path found so far from the start to node n
- **h(n)**: the estimated cost from n to the goal (the heuristic)
- **f(n)**: the estimated total cost of the cheapest path through n

A* always expands the node with the lowest f cost next. By factoring in h(n), it biases its exploration toward nodes that appear to be on a cheap path to the goal. If h(n) is always zero, A* degenerates to Dijkstra. If h(n) is perfect (always exactly equal to the true remaining cost), A* expands only the nodes on the optimal path and nothing else.

### The Open and Closed Sets

A* maintains two collections of nodes:

**The open set** (also called the frontier or open list) contains nodes that have been discovered but not yet fully processed. These are candidates for expansion. At any point, the node with the lowest f cost in the open set is the next one to process. A priority queue (min-heap) is the efficient data structure for this.

**The closed set** (also called the visited set or closed list) contains nodes that have already been expanded — we've found their best g cost and processed all their neighbors. We don't need to revisit these unless we find a cheaper path to them (which A* with a consistent heuristic guarantees won't happen).

The algorithm:

1. Initialize: put the start node in the open set with g = 0, h = heuristic(start, goal), f = g + h.
2. Loop:
   a. If the open set is empty, no path exists. Return failure.
   b. Pop the node with the lowest f from the open set. Call it `current`.
   c. If `current` is the goal, reconstruct and return the path.
   d. Move `current` to the closed set.
   e. For each neighbor of `current`:
      - If neighbor is in the closed set, skip it.
      - Calculate `tentative_g = g(current) + edge_cost(current, neighbor)`.
      - If neighbor is not in the open set, add it with this g, compute h, set f = g + h, and record `current` as its parent.
      - If neighbor is already in the open set and `tentative_g` is lower than its current g, update its g and f, and update its parent to `current`.
3. Path reconstruction: starting from the goal, follow parent pointers back to the start. Reverse to get the path start → goal.

### Heuristics: The Soul of A*

The heuristic function h(n) is what separates A* from Dijkstra. Choosing a good heuristic is the art form.

**Admissibility** is the correctness requirement: h(n) must never overestimate the true cost of reaching the goal from n. An admissible heuristic ensures A* finds the optimal path.

Why? Think of it this way. A* declares a path optimal when it pops the goal from the open set. At that moment, it has an f value for the goal — a g (the actual path cost) plus an h (which is h(goal) = 0 by convention). If any node still in the open set had a lower f, A* would have expanded that node first. But if h is admissible, the f of any open node is a lower bound on the true cost of any complete path through it. So when A* pops the goal, no unexplored path can be cheaper.

Overestimating h breaks this reasoning. If h(n) inflates the remaining cost, A* might deprioritize a promising branch and settle for a suboptimal path.

**Consistency** (also called monotonicity) is a stronger property. A heuristic is consistent if, for every node n and every neighbor n', the heuristic satisfies the triangle inequality:

```
h(n) <= edge_cost(n, n') + h(n')
```

In plain English: the heuristic estimate from n should never exceed the actual cost of the step from n to n', plus the heuristic estimate from n'. Consistency implies admissibility, and with a consistent heuristic, A* never needs to re-examine a node once it's in the closed set — the first time you pop a node, you have its optimal g cost.

**Common heuristics for grid maps:**

- **Manhattan distance**: `|x_goal - x_current| + |y_goal - y_current|`. Count the minimum number of horizontal plus vertical steps to reach the goal, ignoring obstacles. This is admissible and consistent for four-directional grids with uniform step cost 1. On eight-directional grids, it overestimates (you can cut diagonals, which are shorter than two cardinal steps), so it's inadmissible there.

- **Chebyshev distance**: `max(|dx|, |dy|)`. The minimum number of steps on an eight-directional grid where diagonal cost equals cardinal cost. Admissible and consistent for that setting.

- **Octile distance**: Handles eight-directional grids where diagonal cost is the geometric value (~1.414 per diagonal step): `max(|dx|, |dy|) + (sqrt(2) - 1) * min(|dx|, |dy|)`. Admissible and consistent.

- **Euclidean distance**: Straight-line distance. Always admissible for any movement that can't be faster than a straight line. But it can be *too* low an estimate for grids with cardinal-only movement, making it less informative (A* must explore more nodes). For navmesh pathfinding in 3D space, Euclidean is often the right baseline.

**Weighted A***: Sometimes you deliberately inflate h by a constant factor W > 1, accepting that the result may not be perfectly optimal in exchange for dramatically faster search. This is called weighted A* or epsilon-suboptimal A*. The found path is guaranteed to be at most W times the optimal cost. In games where "close enough" is fine and speed matters, this is a common practical choice.

### Why Obstacles Don't Break Anything

When A* encounters a neighbor that is an obstacle (an impassable tile), it simply skips that neighbor. The obstacle tile is never added to the open set and never expanded. A* naturally routes around impassable terrain because any path through it is impossible. This generalizes gracefully: high-cost terrain just means edges with large costs, and A* naturally prefers cheaper routes around it.

### The Cost of A*

The time and space complexity of A* depend on the heuristic quality. With a perfect heuristic, A* is O(path length) — it expands only the optimal path nodes. With a zero heuristic (Dijkstra), it's O(b^d) in the worst case, where b is the branching factor and d is the path depth. In practice, on a 100x100 game grid with a decent heuristic, A* is fast enough to run in a fraction of a millisecond. On very large open maps or maps with complex topology, pathfinding can become a performance concern — but that's the territory of Rung 4 and beyond.

One important practical detail: priority queue operations (insert, decrease-key, extract-min) cost O(log n). Most game implementations use a binary heap for the open set. More exotic options (Fibonacci heaps) offer better theoretical complexity but are rarely worth the implementation complexity in game contexts.

---

## The Workflow (copy this)

Here is the repeatable procedure for running A* on any weighted grid. Memorize the shape of this loop before you try to implement it.

**Setup:**

1. Represent your grid as a 2D array. Each cell stores: passable/impassable, and optionally a movement cost multiplier.
2. Define your neighbors function: for cell (x, y), return all adjacent passable cells (4-directional or 8-directional, your choice).
3. Define your heuristic: use Manhattan distance for 4-directional grids, Octile for 8-directional.
4. Create a `g_cost` table (2D array or dictionary), initialized to infinity for all cells except the start (g = 0).
5. Create a `parent` table (2D array or dictionary), initialized to null.
6. Create the open set: a min-priority queue keyed by f = g + h. Insert the start node.
7. Create the closed set: a boolean 2D array or set, initialized to all false.

**Main loop:**

8. While open set is not empty:
   a. Pop the cell with the lowest f. Call it `current`.
   b. If `current` equals goal: break — you're done.
   c. Mark `current` as closed.
   d. For each passable neighbor `nbr` of `current`:
      - If `nbr` is closed: skip.
      - Compute `new_g = g_cost[current] + move_cost(current, nbr)`.
      - If `new_g < g_cost[nbr]`:
        - Update `g_cost[nbr] = new_g`.
        - Update `parent[nbr] = current`.
        - Push `nbr` into the open set with f = new_g + h(nbr, goal). (If already present, this is a decrease-key or re-insert depending on your priority queue implementation.)
9. If the loop ends without breaking: no path exists. Return empty.

**Path reconstruction:**

10. Starting at `goal`, follow `parent` pointers until you reach `start`.
11. Reverse the collected sequence: that's your path from start to goal.

**Quick sanity checks:**

- Did you remember to set `g_cost[start] = 0` before the loop?
- Is your heuristic returning 0 for the goal node itself?
- Are you skipping closed nodes in the neighbor loop?
- Are you updating the open set when you find a better g, not just ignoring duplicates?

---

## Produce the Artifact

Let's hand-trace A* through a concrete small grid. This is your lesson handle — you should be able to reproduce this trace on paper from memory.

**The grid (5 columns, 4 rows, zero-indexed as (col, row)):**

```
. . . # .
. # . . .
. . . # .
. . . . G
```

- `.` = passable, movement cost 1 per step
- `#` = obstacle (impassable)
- `G` = goal at (4, 3)
- Start = (0, 0) (top-left)

Laid out with coordinates (col, row):

```
(0,0) (1,0) (2,0)  [#]  (4,0)
(0,1)  [#]  (2,1) (3,1) (4,1)
(0,2) (1,2) (2,2)  [#]  (4,2)
(0,3) (1,3) (2,3) (3,3) (4,3)=G
```

We'll use **4-directional movement** (no diagonals) and **Manhattan distance** as the heuristic. `h(col, row) = |4 - col| + |3 - row|`.

Precompute h for a few key cells (you'd compute these on the fly in practice):
- h(0,0) = 4 + 3 = 7
- h(1,0) = 3 + 3 = 6
- h(2,0) = 2 + 3 = 5
- h(0,1) = 4 + 2 = 6
- h(2,1) = 2 + 2 = 4
- h(3,1) = 1 + 2 = 3
- h(4,1) = 0 + 2 = 2
- h(0,2) = 4 + 1 = 5
- h(1,2) = 3 + 1 = 4
- h(2,2) = 2 + 1 = 3
- h(4,2) = 0 + 1 = 1
- h(0,3) = 4 + 0 = 4
- h(1,3) = 3 + 0 = 3
- h(2,3) = 2 + 0 = 2
- h(3,3) = 1 + 0 = 1
- h(4,3) = 0 + 0 = 0

**Notation:** I'll write each open set entry as `(col,row) [g=X h=Y f=Z]`.

---

**Iteration 1:**

Open set: `(0,0) [g=0 h=7 f=7]`

Pop: (0,0), f=7. Move to closed.

Neighbors of (0,0): right=(1,0), down=(0,1). (Up and left are out of bounds.)

- (1,0): g = 0+1 = 1, h = 6, f = 7. Add to open. Parent = (0,0).
- (0,1): g = 0+1 = 1, h = 6, f = 7. Add to open. Parent = (0,0).

Open set after: `(1,0)[g=1 h=6 f=7]`, `(0,1)[g=1 h=6 f=7]`

---

**Iteration 2:**

Tie between (1,0) and (0,1), both f=7. Pick (1,0) (break ties arbitrarily).

Pop: (1,0), f=7. Move to closed.

Neighbors of (1,0): left=(0,0)[closed, skip], right=(2,0), down=(1,1)[#, skip]. Up is out of bounds.

- (2,0): g = 1+1 = 2, h = 5, f = 7. Add. Parent = (1,0).

Open set after: `(0,1)[g=1 h=6 f=7]`, `(2,0)[g=2 h=5 f=7]`

---

**Iteration 3:**

Tie: (0,1) and (2,0) both f=7. Pick (0,1).

Pop: (0,1), f=7. Move to closed.

Neighbors of (0,1): up=(0,0)[closed, skip], right=(1,1)[#, skip], down=(0,2). Left is out of bounds.

- (0,2): g = 1+1 = 2, h = 5, f = 7. Add. Parent = (0,1).

Open set after: `(2,0)[g=2 h=5 f=7]`, `(0,2)[g=2 h=5 f=7]`

---

**Iteration 4:**

Tie: (2,0) and (0,2) both f=7. Pick (2,0).

Pop: (2,0), f=7. Move to closed.

Neighbors of (2,0): left=(1,0)[closed, skip], right=(3,0)[#, skip], down=(2,1). Up is out of bounds.

- (2,1): g = 2+1 = 3, h = 4, f = 7. Add. Parent = (2,0).

Open set after: `(0,2)[g=2 h=5 f=7]`, `(2,1)[g=3 h=4 f=7]`

---

**Iteration 5:**

Tie: (0,2) and (2,1) both f=7. Pick (0,2).

Pop: (0,2), f=7. Move to closed.

Neighbors of (0,2): up=(0,1)[closed, skip], right=(1,2), down=(0,3). Left is out of bounds.

- (1,2): g = 2+1 = 3, h = 4, f = 7. Add. Parent = (0,2).
- (0,3): g = 2+1 = 3, h = 4, f = 7. Add. Parent = (0,2).

Open set after: `(2,1)[g=3 h=4 f=7]`, `(1,2)[g=3 h=4 f=7]`, `(0,3)[g=3 h=4 f=7]`

---

**Iteration 6:**

Three-way tie at f=7. Pick (2,1).

Pop: (2,1), f=7. Move to closed.

Neighbors of (2,1): up=(2,0)[closed, skip], left=(1,1)[#, skip], right=(3,1), down=(2,2).

- (3,1): g = 3+1 = 4, h = 3, f = 7. Add. Parent = (2,1).
- (2,2): g = 3+1 = 4, h = 3, f = 7. Add. Parent = (2,1).

Open set after includes: `(1,2)[f=7]`, `(0,3)[f=7]`, `(3,1)[f=7]`, `(2,2)[f=7]`

---

**Iteration 7:**

All four candidates have f=7. Pick (3,1).

Pop: (3,1), f=7. Move to closed.

Neighbors: up=(3,0)[#, skip], left=(2,1)[closed, skip], right=(4,1), down=(3,2)[#, skip].

- (4,1): g = 4+1 = 5, h = 2, f = 7. Add. Parent = (3,1).

---

**Iteration 8:**

Still many f=7 candidates. Pick (4,1).

Pop: (4,1), f=7. Move to closed.

Neighbors: up=(4,0), left=(3,1)[closed, skip], down=(4,2).

- (4,0): g = 5+1 = 6, h = 3, f = 9. Add. Parent = (4,1).
- (4,2): g = 5+1 = 6, h = 1, f = 7. Add. Parent = (4,1).

---

**Iteration 9:**

Among remaining candidates, (4,2) has f=7. Pop it.

Pop: (4,2), f=7. Move to closed.

Neighbors: up=(4,1)[closed, skip], left=(3,2)[#, skip], down=(4,3)=Goal!

- (4,3): g = 6+1 = 7, h = 0, f = 7. Add. Parent = (4,2).

---

**Iteration 10:**

Pop (4,3) — this is the goal! Stop.

**Path reconstruction:** Follow parents from (4,3):
- (4,3) ← (4,2) ← (4,1) ← (3,1) ← (2,1) ← (2,0) ← (1,0) ← (0,0)

Reversed: **(0,0) → (1,0) → (2,0) → (2,1) → (3,1) → (4,1) → (4,2) → (4,3)**

Total cost: 7 steps (each step costs 1). This is optimal — you can verify by counting: the obstacles force a path of at least 7 steps. A* found it exactly.

---

**Why admissibility matters — the proof in miniature:**

Notice that throughout the trace, every node's f value was 7 or higher. The true optimal path cost is 7. Because our heuristic (Manhattan distance) never overestimated the true remaining cost, every node's f = g + h was a lower bound on any complete path through it. When A* popped the goal with f = 7 and g = 7, no other node in the open set could possibly be on a cheaper path — they all had f ≥ 7, and any complete path through them would cost at least that much. So A* stopped at the right moment with the right answer.

If we had used an inflated heuristic — say, `h = 2 * Manhattan` — then some nodes would have had artificially high f values, and we might have explored them later than we should, potentially missing the optimal path and declaring a worse path optimal prematurely.

---

## Pitfalls

**1. Forgetting to update the open set when a better path is found.**
You find a neighbor already in the open set. You calculate a better g. You skip it because "it's already there." The node keeps its old, worse g. The resulting path is suboptimal.
*Fix:* Always check if the new g is better than the stored g. If so, update g, f, and parent, and re-insert or decrease-key in the priority queue.

**2. Using the wrong heuristic for your movement model.**
You have 8-directional movement but use Manhattan distance. Manhattan overestimates on diagonal grids because you can often shortcut with a diagonal step. A* may return a suboptimal path because h was inadmissible.
*Fix:* Match the heuristic to the movement model. 4-directional: Manhattan. 8-directional with uniform diagonal cost: Chebyshev. 8-directional with geometric diagonal cost (~1.414): Octile.

**3. Revisiting closed nodes because of a duplicate in the priority queue.**
Some implementations use a simple heap that allows multiple entries per node. You push the same node multiple times as you find better paths. Later, you pop an outdated entry for a node already in the closed set and process it again.
*Fix:* When popping a node, check if it's already closed. If so, discard it and continue. Or use a proper decrease-key operation to avoid duplicates.

**4. Reconstructing the path incorrectly.**
You follow parent pointers from goal to start and return that sequence. It's backward.
*Fix:* Reverse the sequence, or collect it into a stack and pop it out.

**5. Treating all edges as cost 1 even when terrain varies.**
Your swamp tiles cost 3 and your road tiles cost 1, but your neighbor cost function always returns 1. A* finds the path with the fewest steps, not the cheapest path.
*Fix:* Make your edge cost function terrain-aware. `move_cost(from, to)` should return the actual cost of that step.

**6. Placing the heuristic computation inside the edge loop instead of caching it.**
Your heuristic is called O(branching_factor × open_set_size) times. For cheap heuristics like Manhattan distance this doesn't matter. For more expensive ones (say, a pre-computed lookup table for a complex map), it adds up.
*Fix:* Compute h(n, goal) once when a node is first discovered and cache it in the node's record.

**7. Running A* every frame for many agents.**
You have 100 enemies, each recalculating their full path every frame. A* is fast but not free.
*Fix:* Cache paths and recompute only on significant events (obstacle changes, target moved far enough). Stagger recalculations across frames. Share paths when multiple agents have the same destination. These optimizations belong to Rung 5 and beyond, but knowing the problem exists is half the battle.

---

## Terms Used

- **Graph**: A data structure consisting of nodes (vertices) and edges (connections between nodes). Edges may carry costs.
- **Node (vertex)**: A point in a graph representing a location, state, or thing.
- **Edge**: A connection between two nodes. Can be directed (one-way) or undirected (two-way).
- **Weighted graph**: A graph where edges carry numeric costs.
- **Grid map**: A 2D array of tiles used as a graph; tiles are nodes, adjacency defines edges.
- **Breadth-First Search (BFS)**: A graph search that explores nodes layer by layer (by number of edges from the start). Optimal for unweighted graphs.
- **Dijkstra's algorithm**: A graph search that always expands the node with the lowest accumulated cost. Optimal for weighted graphs with non-negative edge costs.
- **A* (A-star)**: A graph search that extends Dijkstra's by adding a heuristic estimate of remaining cost. Optimal when the heuristic is admissible.
- **g cost (g(n))**: The actual cost of the best known path from the start node to node n.
- **h cost (h(n))**: The heuristic estimate of the cost from node n to the goal.
- **f cost (f(n))**: The estimated total cost of a path through n. f(n) = g(n) + h(n).
- **Heuristic**: A function that estimates an unknown quantity. In pathfinding, it estimates the remaining path cost.
- **Admissibility**: A heuristic is admissible if it never overestimates the true remaining cost to the goal. Required for A* to guarantee optimal paths.
- **Consistency (monotonicity)**: A heuristic is consistent if h(n) ≤ edge_cost(n, n') + h(n') for all neighbors n'. Implies admissibility.
- **Open set (frontier)**: The set of discovered but not yet fully processed nodes in A*. Stored as a priority queue keyed by f cost.
- **Closed set**: The set of nodes that have been fully processed by A*. Not revisited (assuming a consistent heuristic).
- **Priority queue (min-heap)**: A data structure that efficiently returns the element with the lowest key value. Used for the open set.
- **Parent pointer**: A record stored per node indicating which node led to it on the best known path. Used to reconstruct the path after search completes.
- **Path reconstruction**: The process of following parent pointers from goal to start (then reversing) to produce the final path sequence.
- **Manhattan distance**: `|dx| + |dy|`. Admissible heuristic for 4-directional grids with unit cost per step.
- **Euclidean distance**: Straight-line distance. `sqrt(dx² + dy²)`. Admissible for any space where straight-line travel is the minimum.
- **Chebyshev distance**: `max(|dx|, |dy|)`. Admissible for 8-directional grids with uniform cost per step (diagonal = cardinal = 1).
- **Octile distance**: Admissible heuristic for 8-directional grids with geometric diagonal cost (~1.414).
- **Weighted A***: A* with the heuristic multiplied by a constant W > 1. Faster but returns paths within a bounded factor W of optimal.
- **Branching factor**: The average number of neighbors each node has. Affects the exponential cost of uninformed search.

---

## Going Deeper

**Practice before the next rung:**

- Implement A* from scratch in any language on a small grid (20×20 is plenty). Don't use a library — write the priority queue, the open/closed sets, and the parent reconstruction yourself. At least once, you need to have held every piece of it in your hands.

- Experiment with different heuristics on the same grid. Try h = 0 (degrades to Dijkstra) and watch how many more nodes get expanded. Try h = 2 × Manhattan (inadmissible) on a grid where you know the optimal path length, and observe whether A* returns a suboptimal result.

- Add terrain costs: make some tiles cost 5 instead of 1. Run A* and verify it prefers to route around them rather than through them.

- Read through Peter Hart, Nils Nilsson, and Bertram Raphael's original 1968 paper "A Formal Basis for the Heuristic Determination of Minimum Cost Paths" — even just the abstract and introduction. Understanding that A* was invented for a physical robot navigating a physical room makes the algorithm feel less abstract.

- Explore Amit Patel's guide at redblobgames.com (the "Introduction to A*" article). It has interactive visualizations that let you watch the open set expand in real time. There is no better complement to this lesson.

**Bridging to L04 — Navmeshes and World Representation:**

You now know how to find the shortest path through a graph. But we've been quietly assuming that the graph is handed to you: a pre-baked grid where every cell is the same size and shape. Real 3D game worlds don't work like that. A grid fine enough to represent a detailed room would contain millions of cells; the walls don't align neatly with grid boundaries; the floor is irregular, with ramps and stairs and ledges.

The next rung addresses this: how do you represent a navigable 3D space as a graph in the first place? The answer — used in virtually every serious 3D game from Unity to Unreal — is the **navmesh** (navigation mesh): a polygon mesh that covers only the walkable surfaces of a scene. Nodes are polygons; edges connect adjacent polygons. A* runs on the navmesh graph the same way it runs on a grid, but it now handles complex geometry gracefully.

Understanding A* deeply — as you now do — means that when you encounter navmeshes, you'll see them clearly: they're just a smarter graph representation. The search algorithm is the same; the art is in the representation. That's exactly where we're headed.
