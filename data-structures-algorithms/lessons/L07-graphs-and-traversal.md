# Graphs and Traversal

> **The most general structure**: Everything that has relationships — dependencies, connections, routes, workflows — is a graph in disguise; learning to see it that way makes the algorithm a named, proven tool instead of a one-off loop.

**Tier:** Advanced  ·  **Lesson handle:** A real relationship-bearing problem modeled as a graph (nodes, edges, directed?, weighted?), with a stated choice of BFS or DFS to answer the question and the queue-versus-stack reasoning behind it.

---

## Intuition

Picture a subway system. Every station is a dot on the map. Every track between two stations is a line connecting two dots. That is a graph — nothing more, nothing less.

Now notice the details. Some cities have subway lines that only run in one direction during rush hour: you can ride from Downtown to the Airport, but that particular line does not go back. That is a directed edge. Other cities run the same track both ways. That is an undirected edge. Some segments are short hops — two stops, five minutes. Others are long, twenty-minute stretches. If you care about travel time you need to label each track with its duration. That label is a weight. A graph without labels treats every track as equal. A graph with labels — a weighted graph — lets you add up costs along a route and find the cheapest or fastest path.

Now ask two different questions about the subway:

The first question: "Can I get from Northgate to the Stadium?" You do not care how many transfers it takes or whether the route is optimal. You just need to know whether a path exists at all. To answer this you could follow the subway map outward from Northgate, always going as deep as one line can take you before backtracking to try another branch. If you eventually reach the Stadium, the answer is yes. That deep-plunge-then-backtrack instinct is depth-first search.

The second question: "What is the minimum number of stops between Northgate and the Stadium?" Now the depth-first plunge will mislead you — it may find a path, but not necessarily the shortest one. Instead you want to fan outward from Northgate in rings: first check every station one stop away, then every station two stops away, and so on. The first ring that touches the Stadium tells you the shortest stop-count. That expanding-rings instinct is breadth-first search.

Every graph problem you will ever meet is a variation on these two questions: does a path exist, and what is the best path? The graph is the map. BFS and DFS are the two ways of reading it.

---

## What's actually happening

### The raw definition

A graph is a set of nodes (also called vertices) connected by edges. That is the complete definition. Trees, which you saw in Rung 5, are a special case of graphs — specifically, a connected, acyclic, directed graph where every node has exactly one parent. Graphs are more general: a node can have any number of neighbors, edges can form cycles, and the graph can be broken into separate disconnected islands.

### Direction and weight

Every edge has two independently settable properties.

**Direction.** An undirected edge between A and B means you can travel A→B or B→A freely. A directed edge A→B means you can only travel from A to B, not the reverse. Package-dependency graphs are directed: library B depends on library A means A must be installed first (A→B in "must precede" terms). A friendship graph in a social network where "friend" is mutual is undirected. A follower graph on a platform where you can follow someone without them following back is directed.

**Weight.** An unweighted graph treats every edge as equal-cost — one hop is one hop. A weighted graph attaches a numeric value to each edge: distance in kilometers, latency in milliseconds, bandwidth in megabits, or monetary cost. Unweighted graphs are the simpler case and BFS handles their shortest-path question directly. Weighted graphs need extra machinery.

### Representing the graph in memory

You have two standard choices.

**Adjacency list.** Each node stores a list of the nodes it connects to. For a graph with V vertices and E edges, storage is O(V + E). Looking up all neighbors of a node is cheap — you just walk its list. Checking whether a specific edge exists requires scanning that list, which takes time proportional to the node's degree (number of neighbors). Adjacency lists are the right default for sparse graphs, where the number of edges is much smaller than V².

**Adjacency matrix.** A V-by-V grid. Cell [i][j] is 1 (or the edge weight) if an edge exists from i to j, and 0 otherwise. Edge existence is O(1) — just look up the cell. But storage is O(V²) regardless of how many edges actually exist, and listing all neighbors of a node requires scanning an entire row. Adjacency matrices make sense when the graph is dense (edges approach V² in count) or when you repeatedly need to answer "does edge X→Y exist?" for arbitrary pairs.

The practical default is the adjacency list. Most real-world graphs — social networks, web link graphs, dependency graphs, road networks — are sparse. A road network has millions of intersections but each intersection connects to only a handful of others, not to every other intersection on earth.

### Modeling is the first skill

Before you can pick an algorithm, you have to construct the graph. This is the step beginners skip — they jump straight to thinking about BFS versus DFS before they have clearly defined what the nodes and edges even are. Getting this wrong makes the algorithm irrelevant.

**Package dependencies.** A software project has packages, each of which depends on other packages. Nodes are packages. A directed edge from A to B means "A depends on B" (equivalently, B must be installed before A). The question "in what order can I install everything?" is topological ordering on this directed graph. The question "does this dependency graph have a circular dependency?" is cycle detection.

**Social connections.** People are nodes. A friendship is an undirected edge. A follow relationship is a directed edge. "Find everyone within two hops of this person" is a BFS from that person's node stopping at depth 2.

**Road and transit networks.** Intersections or stations are nodes. Roads or tracks are edges. Distances or travel times are weights. "Shortest driving time between two cities" is a weighted shortest-path problem.

**Web pages and links.** Pages are nodes. Hyperlinks are directed edges. "Can you navigate from page A to page B following links?" is reachability — DFS or BFS from A.

**Build systems.** Tasks or build targets are nodes. A dependency "task B must complete before task A starts" is a directed edge B→A. Building in valid order is topological sort.

**State machines.** States are nodes. Transitions are directed edges, often weighted by probability or cost. "What sequence of states leads from the start to the goal?" is a path problem.

The pattern is always the same: find the things (nodes), find the relationships between things (edges), decide whether the relationship is one-way or two-way (directed vs undirected), decide whether each relationship has a cost (weighted vs unweighted). Once those four decisions are made, the problem maps onto a known algorithm.

### BFS: the expanding rings

BFS starts at a source node and explores the graph in order of increasing distance from the source. It uses a queue — the same FIFO queue from Rung 4 — to enforce that order.

The mechanics: push the source onto the queue. Mark it visited. Then loop: dequeue the front node, look at all its neighbors, and enqueue any neighbor that has not yet been visited (marking it visited as you enqueue it). Repeat until the queue is empty.

```python
from collections import deque

def bfs(graph, source):          # graph: dict of node -> list of neighbors
    visited = {source}
    queue = deque([source])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return visited
```

Why does this give shortest paths in an unweighted graph? Because you always process nodes in the order you discovered them. All nodes at distance 1 from the source are enqueued before any node at distance 2 (because they are discovered first). All distance-2 nodes are enqueued before any distance-3 nodes. The queue preserves that arrival order. So the first time you reach a destination node, you reached it by the shortest possible route — any longer path would have arrived later.

The visited set is critical. Without it, you would keep re-enqueuing nodes you have already seen. In a graph with cycles, that turns into an infinite loop. In a dense acyclic graph, it turns into exponential blowup — you explore the same nodes via dozens of redundant paths.

BFS is the right tool when:
- You need the shortest path in terms of hop count (unweighted edges).
- You need to process nodes level by level.
- You want to find all nodes reachable within a certain number of hops.
- You are checking whether two nodes are connected at all and want the most direct connection.

### DFS: the deep plunge

DFS starts at a source node and goes as deep as possible down one path before backtracking to try other branches. It uses a stack — either an explicit stack structure or the program's call stack via recursion.

The recursive form is often cleaner: visit a node, mark it visited, then recursively visit each unvisited neighbor. When you run out of unvisited neighbors, the recursion unwinds (backtracks) to the previous node.

The iterative form uses an explicit stack: push the source. Loop: pop the top node, if it is unvisited mark it visited and push all its unvisited neighbors. This mirrors the recursive form but keeps the stack explicit in your code.

DFS is the right tool when:
- You need to know whether a path exists at all (reachability), without caring about its length.
- You need to detect cycles. If during DFS you encounter a node that is already in your current recursion path (not just previously visited — currently on the call stack), you have found a cycle.
- You need topological ordering. After finishing all descendants of a node (all nodes reachable from it), you add that node to a result list. Reversing that list gives a valid topological order — nodes appear before everything that depends on them.
- You are exploring tree-shaped structures where the natural recursion mirrors the structure of the data.

One subtlety: in DFS, "visited" means two different things depending on the task. For simple reachability, you mark a node visited the moment you first see it, and you never touch it again. For cycle detection, you need to distinguish between nodes that are currently on the active recursion stack versus nodes that were visited on a completed branch. The former creates a "currently processing" set, the latter a "fully done" set. Getting this distinction wrong produces false positives or false negatives for cycle detection.

### Traversal cost: O(V + E)

Both BFS and DFS visit every reachable node once and process each edge once. That gives a time complexity of O(V + E) — proportional to the sum of vertices and edges. This is why the choice between adjacency list and adjacency matrix matters: with an adjacency list you can iterate only over the actual neighbors, so the total edge work is O(E). With an adjacency matrix, listing all neighbors of every node is O(V²), because you scan the full row even for nodes with no edge. In a sparse graph, V² is much larger than E, so the matrix form throws away the traversal's efficiency.

### The spectrum: unweighted BFS to weighted shortest paths

BFS gives shortest hop-count paths for free in unweighted graphs. But once edges have weights — different costs, different distances — BFS stops giving correct answers. A three-hop path with weights 1, 1, 1 costs 3. A two-hop path with weights 1, 100 costs 101. BFS would report the two-hop path as shorter because it has fewer edges, even though it costs far more.

Weighted shortest path is a separate problem. The classic algorithm for it uses a priority queue (a min-heap, from Rung 6) instead of a plain queue: always extend the cheapest known path first, not the soonest-discovered one. This approach — using a priority queue to greedily expand the lowest-cost frontier — is well-studied and has a known worst-case cost. You do not need to reinvent it; recognizing that your problem requires weighted shortest paths is enough to know that BFS alone will not work and a priority-queue-based approach is the right category of solution.

Similarly, topological sort is not something you typically hand-roll with raw DFS for production code — there are well-understood algorithms that extend DFS cleanly. Recognizing that your problem requires topological ordering is the key skill; the implementation follows from that recognition.

The general lesson: BFS and DFS are the two fundamental traversals. Named algorithms — weighted shortest path, topological sort, cycle detection — are extensions that add structure on top of those traversals. Recognizing which extension your problem needs is more valuable than memorizing algorithm implementations.

```mermaid
flowchart TD
    Q{"What does the question ask?"}
    Q -->|"Does a path exist at all?"| DFS["DFS (stack)"]
    Q -->|"Shortest path by hop count?"| BFS["BFS (queue)"]
    Q -->|"Minimum-cost path, weighted edges?"| PQ["Priority-queue shortest path"]
    Q -->|"Valid order respecting dependencies?"| TOPO["DFS post-order (topological sort)"]
```
*Naming the question first — reachability, hop count, cost, or ordering — picks the traversal; the traversal never has to be guessed.*

### Disconnected components

A real graph may not be fully connected. The subway map may have two separate lines with no interchange. A social network may have isolated clusters with no links between them. A package dependency graph may have independent subsystems.

A single BFS or DFS from one source node only visits nodes reachable from that source. If you need to process the entire graph — say, to find all connected components or to ensure every node is visited — you must loop over all nodes and start a new traversal from any node that has not yet been visited. Forgetting this produces bugs where you silently miss entire sections of the graph.

---

## The workflow (copy this)

1. **Name the nodes.** What are the things in this problem? List them. Each distinct entity type that has relationships is a candidate for a node.

2. **Name the edges.** What is the relationship between those things? Write it as a sentence: "A connects to B", "A depends on B", "A links to B". One relationship type = one edge type.

3. **Decide direction.** Is the relationship symmetric (if A relates to B, then B relates to A)? Undirected. Is it one-way? Directed. Get this wrong and your algorithm will give wrong answers.

4. **Decide weight.** Does the cost of traversing the relationship vary? If you care about minimizing total cost (time, distance, hops), add weights. If all edges are equal, leave them unweighted — it simplifies everything.

5. **Choose representation.** Sparse graph (each node has few neighbors)? Use an adjacency list. Dense graph (most nodes connect to most others)? Consider an adjacency matrix. When in doubt, use an adjacency list.

6. **Frame the question precisely.** "Does a path exist?" is reachability. "What is the shortest path in hop count?" is unweighted BFS. "What is the minimum-cost path?" is weighted shortest path. "In what order can I process nodes respecting dependencies?" is topological sort. "Does the graph have a cycle?" is cycle detection. Name the question before picking the algorithm.

7. **Pick BFS or DFS based on what the question needs.**
   - BFS if: shortest hop count, level-by-level processing, minimum number of steps.
   - DFS if: does a path exist, cycle detection, topological ordering, exhaustive exploration.
   - Weighted shortest path: neither plain BFS nor DFS — needs a priority queue.

8. **Plan for disconnected components.** Will your traversal miss nodes? If the graph could be disconnected and you need to cover everything, wrap your traversal in a loop over all nodes.

9. **Track visited nodes.** Always. No exceptions. Define what "visited" means for your specific task (first-touch vs. currently-on-stack).

10. **Verify the model before coding.** Draw three or four concrete nodes and edges for your specific problem. Run your chosen traversal mentally for one or two steps. Does it produce the right answer on this tiny example? If yes, code it up. If no, your model is wrong — fix it before writing a line.

---

## Produce the artifact

```
GRAPH MODEL
===========
Problem: [one sentence describing what the system or scenario is]

Nodes: [what each node represents]
  Example nodes: [2-3 concrete instances]

Edges: [what a connection between nodes means]
  Example edges: [2-3 concrete instances as "A → B" or "A — B"]

Directed or undirected: [your choice] because [one sentence of reasoning]

Weighted or unweighted: [your choice] because [one sentence of reasoning]

Representation: [adjacency list / adjacency matrix] because [one sentence]

QUESTION FRAMING
================
The question I am answering: [exact restatement]
This maps to: [reachability / shortest hop count / minimum-cost path /
               topological order / cycle detection / connected components]

TRAVERSAL CHOICE
================
Algorithm: [BFS / DFS / weighted shortest path]

Reasoning:
  - BFS was [chosen / rejected] because [one sentence]
  - DFS was [chosen / rejected] because [one sentence]

Data structure driving the traversal: [queue / stack / priority queue]

VISITED TRACKING
================
I will track visited nodes as: [a set initialized empty / two sets for
  in-progress and done]
I will handle disconnected components by: [starting from one node /
  looping over all nodes and starting new traversals for unvisited ones]

EXPECTED OUTPUT
===============
What the traversal produces: [a yes/no answer / a shortest path / an
  ordered list of nodes / a list of cycles / a list of components]
```

Fill this out for your actual problem before writing a single line of traversal code. The model is the hard part. The traversal is mechanical once the model is right.

---

## Pitfalls

**Pitfall 1: Skipping the visited set**

The tell: your traversal runs for a long time or never finishes on a graph that has cycles. You test it on a tiny acyclic example and it works fine, then it explodes on a real dataset.

Fix: always initialize a visited set before starting the traversal. Add a node to visited the moment you enqueue it (BFS) or the moment you begin processing it (DFS). Do not wait until after processing — if you add it after, you may enqueue the same node multiple times before any of those enqueue operations process it.

**Pitfall 2: Using DFS to find shortest unweighted paths**

The tell: your code finds a path between two nodes, but it is not always the shortest one. You test it on a graph where there is only one path, so it looks correct. Then a graph with multiple paths reveals that you found a longer route.

Fix: use BFS for shortest hop-count paths. DFS will find some path, but not necessarily the shortest. The queue in BFS is what enforces the "closest nodes first" property. DFS has no such guarantee because a stack processes the most recently added node, not the closest one.

**Pitfall 3: Modeling direction wrong**

The tell: your algorithm reports that two things are connected in a direction they should not be, or fails to find a connection that clearly exists. The bug is invisible until you trace the actual edges your code would follow.

Fix: before writing any traversal code, write out several concrete edges as "A → B" or "A — B" and check them against the real-world semantics. "Package A depends on B" as a directed edge should mean: to install A, you need B first. Check: does your edge direction encode that? Does your traversal follow edges in the direction that answers your question?

**Pitfall 4: Ignoring disconnected components**

The tell: your traversal finishes but clearly missed nodes. You start from node X, traverse everything reachable from X, declare victory, and miss a whole cluster of nodes that are not reachable from X.

Fix: after your first traversal, check whether any nodes were not visited. If your problem requires covering the entire graph, wrap your traversal in a loop: for every node, if it has not been visited, start a new traversal from it. This pattern finds all connected components.

**Pitfall 5: Confusing "visited in a previous branch" with "currently on the stack" for cycle detection**

The tell: your cycle detection either finds cycles that do not exist (false positives) or misses real cycles (false negatives) in directed graphs.

Fix: for cycle detection in a directed graph, you need two states, not one: "currently being processed" (node is on the active recursion path) and "fully processed" (node is done, all descendants explored). A cycle exists when DFS encounters a node in the "currently being processed" state. Encountering a "fully processed" node is not a cycle — it is just a shared dependency. For undirected graphs the logic is simpler: a cycle exists when DFS encounters any already-visited node that is not the direct parent.

**Pitfall 6: Assuming BFS fits in memory for very wide graphs**

The tell: BFS runs correctly on small graphs but consumes enormous memory on graphs where nodes have very high degree (many neighbors), because the queue can grow to hold a huge number of nodes simultaneously.

Fix: consider whether BFS is actually necessary. If you only need reachability (not shortest path), DFS uses memory proportional to the depth of the longest path, not the width of the graph. For genuinely wide graphs where shortest path is required, be aware that the queue size is bounded by the maximum number of nodes at any single level — which can be very large in near-complete graphs. If memory is tight, that constraint belongs in your analysis alongside time complexity.

---

## Terms used

- **Graph** — the most general structure: a set of nodes connected by edges, possibly directed and weighted. Trees and linked lists are special cases.
- **Node (vertex)** — a single entity in a graph; the "thing" that has relationships.
- **Edge** — a connection between two nodes; may carry direction and/or weight.
- **Directed** — a graph whose edges have a one-way direction; A→B does not imply B→A.
- **Undirected** — a graph whose edges have no direction; A—B means you can travel either way.
- **Weighted** — a graph whose edges carry a numeric cost, distance, or capacity.
- **Adjacency list** — a graph representation storing, per node, the list of nodes it connects to; efficient for sparse graphs.
- **Adjacency matrix** — a graph representation using a V×V grid marking edges; O(1) edge lookup but O(V²) memory regardless of sparsity.
- **BFS (breadth-first search)** — graph traversal using a queue to explore in expanding rings; finds shortest paths in unweighted graphs.
- **DFS (depth-first search)** — graph traversal using a stack (often recursion) to plunge down a path before backtracking; used for reachability, cycle detection, and topological order.
- **Visited set** — a record of already-explored graph nodes that prevents infinite loops during traversal; must be maintained in any non-trivial graph traversal.
- **Cycle** — a path in a graph that returns to its starting node; a graph with no cycles is acyclic.
- **Topological sort** — an ordering of a directed acyclic graph's nodes such that every edge goes from earlier to later in the ordering; used for dependency resolution and build ordering.
- **Shortest path** — the minimum-cost or minimum-hop route between two nodes; BFS solves it for unweighted graphs.
- **Connected component** — a maximal set of graph nodes all reachable from one another; a graph may have multiple disconnected components.
- **Sparse graph** — a graph where the number of edges is much smaller than V²; adjacency lists are efficient here.
- **Dense graph** — a graph where edges approach V² in count; adjacency matrices become competitive.
- **Queue** — the FIFO structure BFS uses to enforce level-by-level exploration order.
- **Stack** — the LIFO structure DFS uses (often the call stack via recursion) to enforce depth-first plunging.
- **Priority queue** — a queue that serves the lowest-cost item next; required for weighted shortest-path algorithms beyond plain BFS.
- **Vertex** — synonym for node in graph terminology.

---

## Going deeper

**Read:** Study how topological sort works in the context of a real build system — the problem of determining a valid build order for targets with dependencies is exactly DFS post-order on a directed acyclic graph. Understanding one concrete application (build tool dependency resolution) makes the abstract algorithm concrete.

**Practice:** Take one problem you have encountered recently — a workflow, a set of dependencies, a routing scenario — and apply the artifact template above to model it as a graph. Do not write any traversal code. Just fill in nodes, edges, direction, weight, representation, and traversal choice. The modeling step is the skill that transfers.

**Practice:** Implement BFS from scratch on a small hand-crafted graph (five nodes, seven edges). Trace through each step manually: draw the queue contents after each dequeue. Then do the same for DFS. Confirming that the queue produces level-order and the stack produces depth-first behavior at the mechanical level eliminates future confusion.

**Bridge to Rung 8:** Once you can traverse a graph, the next skill is recognizing recurring patterns that ride on top of these structures — and on arrays and sequences — to turn quadratic solutions into linear ones. Rung 8 covers shapes like the two-pointer pattern (two indices converging or chasing through a sequence), the sliding window (a moving range with a running summary), the prefix sum (precomputed cumulative totals for O(1) range queries), and the trie (a prefix-keyed tree for fast string lookups). Each of these is a structural insight — a way of seeing that a problem has a shape that admits a faster pass — exactly as recognizing "this is a graph" in Rung 7 lets you stop reinventing traversal from scratch.
