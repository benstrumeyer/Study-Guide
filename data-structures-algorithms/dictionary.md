# Data Structures & Algorithms in Practice — The Diagnosis Behind "It's Slow" — Dictionary

Every term used across all ten lessons, defined in plain English — a reference to reach for when a word trips you up mid-lesson.

---

- **Address**: The numbered location of a slot in memory. Computing an address directly from a base address plus an offset is what lets an array jump to any element in a single step, without scanning from the front.

- **Adjacency list**: A graph representation that stores, per node, the list of nodes it connects to. Efficient for sparse graphs because you only store the edges that actually exist.

- **Adjacency matrix**: A graph representation using a grid of node-by-node cells, each cell marking whether an edge exists between that pair. Lookups are fast (one cell read), but the grid costs O(n²) memory regardless of how many edges exist — wasteful for sparse graphs.

- **Amortized**: An average cost spread over a sequence of operations, where occasional expensive steps are averaged into cheaper ones. An array resize is expensive in isolation but, averaged across all the appends that made it necessary, costs O(1) per append.

- **Array**: A contiguous block of memory holding elements reachable by index in one step. Because elements are packed together at known offsets, any element can be reached by arithmetic alone — no traversal needed.

- **Asymptotic**: Describing how an algorithm behaves as input size grows toward infinity, ignoring constant factors and small-input effects. Asymptotic analysis lets you compare algorithms by their growth shape, not their exact instruction counts.

- **Average case**: The expected cost of an algorithm over typical or random inputs, as opposed to the best or worst case. Average-case analysis can be optimistic — real workloads are rarely random, and a hash map's average-case O(1) hides its worst-case O(n).

- **B-tree**: A fat, shallow, self-balancing tree designed for disk access, where each node holds many keys to minimize the number of disk reads needed to reach a value. The structure behind most relational database indexes.

- **Balance**: The property of a tree that keeps all root-to-leaf paths roughly the same length, preserving O(log n) operations. When a tree degenerates — every insertion lands on the same side — it becomes a list and operations degrade to O(n).

- **BFS (breadth-first search)**: Graph traversal that uses a queue to explore nodes in expanding rings outward from the start. Because it visits nodes in order of distance, BFS finds shortest paths in unweighted graphs.

- **Big-O**: Notation describing how an algorithm's cost grows with input size, dropping constants and lower-order terms to expose the dominant trend at scale. O(n²) means cost grows quadratically — doubling input roughly quadruples work.

- **Binary search**: A technique that repeatedly halves a sorted range by comparing the middle element and discarding the half that cannot contain the target. Gives O(log n) lookups — one extra comparison buys you the ability to skip half the remaining candidates.

- **Binary search tree (BST)**: A tree where each node's left subtree contains only smaller keys and the right subtree contains only larger keys. When kept balanced, searching takes O(log n); when unbalanced, it degrades to O(n).

- **Blast radius**: How much damage a wrong structure choice can cause in production — whether a worst-case spike breaks a service-level agreement, causes data loss, or merely looks bad in a benchmark.

- **Bottleneck**: The dominant cost driver that limits a system's overall performance. Fixing anything that is not the bottleneck will not meaningfully speed up the system.

- **Bucket**: The slot a hash function maps a key into. When two keys map to the same bucket, a collision occurs and the bucket must hold both.

- **Cache locality**: How close together in memory the data you access sits. Arrays have excellent locality — elements are adjacent, so the CPU can prefetch them. Linked nodes scattered across the heap have poor locality and cause frequent cache misses.

- **Cache miss**: A memory access that cannot be satisfied by the CPU's fast cache and must go to slower main memory. Cache misses are a real cost that Big-O completely ignores; they can make a theoretically faster algorithm slower in practice.

- **Child**: A tree node directly below another node. A node may have zero or more children; a node with no children is a leaf.

- **Collision**: When two distinct keys hash to the same bucket. Too many collisions degrade a hash map's performance toward O(n) as the bucket grows into a list that must be scanned.

- **Comparison sort**: A sort whose only information about elements is whether one comes before another. It is provably impossible for any comparison sort to beat O(n log n) in the general case.

- **Complexity class**: A category such as O(1), O(log n), O(n), O(n log n), or O(n²) describing how an algorithm's cost scales with input size. Knowing an operation's complexity class lets you predict how it behaves at scale.

- **Concurrency**: Multiple threads accessing a structure at the same time. Concurrent access can force a different structure choice and adds locking or synchronization overhead that Big-O does not capture.

- **Connected component**: A maximal set of graph nodes all reachable from one another. A graph may have many disconnected islands; a traversal from one node cannot reach nodes in a different component.

- **Constant factor**: The fixed multiplier that Big-O drops. Two O(n) algorithms may have very different constant factors; at small input sizes, the one with the better constant wins even if its Big-O is nominally the same.

- **Constant time**: O(1) — cost that does not grow with input size. Array index access and hash map lookup (average case) are constant time.

- **Contiguous**: Stored in one unbroken run of memory. Contiguous storage is what gives arrays their indexing speed and cache-friendly access pattern.

- **Cumulative sum**: See prefix sum. A running total enabling O(1) range-sum queries after a single O(n) precomputation pass.

- **Cycle**: A path in a graph that begins and ends at the same node. Detecting cycles is a classic DFS task; directed cycles can make topological sorting impossible.

- **Deduplication**: Removing duplicate items from a collection. A set is the natural structure for deduplication because membership testing and insertion are both near-constant time.

- **Denormalization**: Duplicating or restructuring stored data so that an expensive query becomes cheap by precomputing part of the answer. A form of precomputation at the data-modeling level.

- **Deque**: A double-ended queue (pronounced "deck") that allows cheap add and remove at both ends. More flexible than a queue or stack, and useful for sliding-window algorithms where you need to evict from both ends.

- **Dequeue**: Removing an item from the front of a queue. The operation that serves the oldest item in a FIFO structure.

- **DFS (depth-first search)**: Graph traversal that uses a stack (often the call stack via recursion) to plunge as far down a path as possible before backtracking. Used for reachability, cycle detection, and topological ordering.

- **Dictionary**: See hash map. A key-to-value structure with near-constant-time lookup by key. Many languages call their hash map a dictionary or dict.

- **Directed**: A graph whose edges have a one-way direction — an edge from A to B does not imply an edge from B to A. Directed graphs model dependencies, workflows, and causality.

- **Dominant operation**: The operation whose total cost — frequency multiplied by per-instance cost — drives a system's overall performance. Finding the dominant operation is the first step in any meaningful performance diagnosis.

- **Dynamic array**: A resizable array that supports append in amortized O(1) time by allocating a larger backing store (often doubling) when it runs out of space. The underlying structure behind Python's list and Java's ArrayList.

- **Edge**: A connection between two nodes in a graph. An edge may carry a direction (directed) and a numeric weight (weighted).

- **Element**: A single item stored in a structure such as an array or list.

- **Enqueue**: Adding an item to the back of a queue, where it will wait its turn behind all earlier arrivals.

- **Extract-min**: Removing the smallest element from a min-heap. The operation costs O(log n) because the heap must restore its partial order after removal.

- **FIFO (first-in-first-out)**: The queue discipline — the oldest item is served first. Models real-world queues such as task schedulers, print spoolers, and BFS frontiers.

- **Frequency map**: A hash map counting how many times each item appears in a collection. Often paired with a sliding window to track counts within a moving range.

- **Garbage collection**: Automatic memory reclamation that frees objects no longer reachable by the program. GC pauses are a runtime cost that Big-O does not account for, and can cause unpredictable latency spikes.

- **Graph**: The most general relational structure: a set of nodes connected by edges, optionally directed and optionally weighted. Trees and linked lists are special cases of graphs.

- **Hash function**: A function that deterministically converts a key into a bucket index. A good hash function distributes keys uniformly across buckets to minimize collisions.

- **Hash map**: A structure that uses hashing to provide near-constant-time lookup, insert, and delete by key, at the cost of ordering and worst-case guarantees. Also called a hash table, dictionary, or map.

- **Heap**: A tree-shaped structure maintaining a partial order so that the minimum (min-heap) or maximum (max-heap) element is always at the root for O(1) peek. Insert and extract cost O(log n).

- **Height**: The length of the longest root-to-leaf path in a tree. Balance keeps height at O(log n); an unbalanced tree can reach O(n) height, destroying logarithmic operations.

- **Hot path**: A section of code that executes very frequently and therefore dominates total runtime. Optimizing a hot path yields large gains; optimizing cold paths yields almost none.

- **Index (data structure)**: A separate structure — often a B-tree — that lets a database find rows without scanning the entire table. Indexes trade write overhead and storage for dramatically faster reads.

- **Index (position)**: The numeric position used to access an array element in one step. Zero-based indexing means the first element is at index 0.

- **Input size n**: The measure of how much data an algorithm processes, used as the variable in Big-O expressions. What counts as n depends on the problem: the length of an array, the number of nodes in a graph, or the number of characters in a string.

- **Invariant**: A condition that stays true throughout a computation — for example, that a sliding window always contains exactly k elements, or that the left pointer never passes the right pointer. Invariants are what make pointer patterns provably correct.

- **Key**: The value used to look something up — the query input for a map, or the sort criterion in an ordered structure.

- **Latency**: The time a single operation takes from start to finish. A primary real-world constraint that Big-O alone cannot tell you about.

- **Leaf**: A tree node with no children. Leaves are the endpoints of all root-to-leaf paths.

- **LIFO (last-in-first-out)**: The stack discipline — the most recently added item comes out first. Models call stacks, undo histories, and DFS frontiers.

- **Linear**: O(n) — cost grows in direct proportion to input size. A single loop over all elements is linear; two independent loops are still linear.

- **Linearithmic**: O(n log n) — the cost of a good comparison sort and a common practical ceiling for efficient algorithms that must touch every element at least once.

- **Linked list**: A structure of nodes each holding a value and a pointer to the next node. Cheap to insert or remove at known positions without shifting, but no indexing and poor cache locality make random access O(n).

- **Locking**: The coordination mechanism that prevents concurrent threads from corrupting a shared structure. Locking adds overhead Big-O ignores, and under high contention it can become the bottleneck.

- **Logarithmic**: O(log n) — cost grows by one unit each time input doubles. The signature of halving: binary search, balanced tree operations, and heap insert/extract are all logarithmic.

- **Loop**: A repeated block of code. The number of times a loop body runs as input grows determines the algorithm's contribution to complexity. A loop nested inside another loop multiplies their counts.

- **Max-heap**: A heap whose maximum element sits at the root for O(1) access. Used for top-K problems and priority queues that serve the highest-priority item first.

- **Membership**: Answering "is this item present?" — the core job of a set, answerable in near-constant time by hashing.

- **Memory**: The row of numbered slots where a program's data lives. Every value in a running program occupies one or more memory addresses.

- **Memory budget**: The limit on how much RAM a structure or algorithm may consume. A real constraint that can rule out theoretically faster options — an adjacency matrix may be too large for a sparse graph, even if it offers faster edge lookups.

- **Merge**: Combining two or more sorted sequences into one sorted sequence. Heaps efficiently merge many streams simultaneously; merge sort uses it as its core step.

- **Min-heap**: A heap whose minimum element sits at the root. The natural backing structure for a priority queue that always serves the cheapest or highest-priority item first.

- **Monotonic**: Consistently non-increasing or non-decreasing throughout a data structure or pointer movement. Some sliding-window variants maintain a monotonic deque to answer range-min or range-max queries in amortized O(1).

- **Node**: A single element of a tree or graph, holding a value and zero or more pointers to other nodes. In a graph, also called a vertex.

- **Parent**: A tree node directly above another in the hierarchy. Every node except the root has exactly one parent.

- **Partial order**: An ordering that ranks only some elements relative to each other — the top of a heap is always correct, but the rest of the heap is not fully sorted. Cheaper to maintain than a total order.

- **Peek**: Reading the top element of a heap or stack without removing it. An O(1) operation — you just look at the root or top without restructuring.

- **Pointer**: A reference stored in one node that points to another, as between linked-list nodes or tree parent-child pairs. Following a pointer is how traversal works in non-contiguous structures.

- **Pop**: Removing the top item from a stack — the most recently pushed item. An O(1) operation on a dynamic array or linked-list stack.

- **Precomputation**: Doing work ahead of time — building prefix sums, a frequency map, or a trie — so that later queries can be answered cheaply. Trades upfront time and memory for improved query speed.

- **Prefix**: The leading portion of a string or key. Tries are organized by shared prefixes so that all keys beginning with "ca" share a common path from the root.

- **Prefix sum**: A precomputed array of cumulative totals built in one O(n) pass, enabling any contiguous range sum to be answered in O(1) by subtraction. Also called a cumulative sum.

- **Premature optimization**: Optimizing code before measuring where the actual bottleneck is, or before performance is a real concern. It adds complexity without guaranteed benefit and often targets the wrong operation.

- **Priority queue**: An abstract data type that serves the highest-priority item next, regardless of insertion order. Usually backed by a heap but can be implemented other ways.

- **Profiling**: Measuring where a program actually spends its time during execution. Profiling locates the dominant operation empirically, cutting through assumptions and theoretical analysis.

- **Push**: Adding an item to the top of a stack. An O(1) operation — no shifting required.

- **Quadratic**: O(n²) — cost grows with the square of input size. The signature of a nested loop where both loops range over n; doubling input roughly quadruples work.

- **Queue**: A FIFO structure where items leave in the order they arrived. The natural backing structure for BFS and any first-come-first-served processing.

- **Range query**: A request for all keys within a range, or a summary (like a sum or count) of the values in that range. Trees and prefix sums serve range queries efficiently; hash maps do not, because they discard ordering.

- **Read/write ratio**: How often a data structure is read versus modified. A structure with a high read/write ratio should optimize for fast reads even at the cost of slower writes; a write-heavy workload flips that priority.

- **Root**: The top node of a tree — the single node with no parent. Every tree path begins at the root.

- **Self-balancing tree**: A tree that automatically rearranges itself on insert and delete to keep its height at O(log n). Common examples are AVL trees and red-black trees; they back sorted maps and sets in most standard libraries.

- **Set**: A structure storing unique items for fast membership testing and deduplication. Usually backed by a hash map or a balanced tree.

- **Shortest path**: The route between two graph nodes with the smallest total edge cost (or fewest edges in unweighted graphs). BFS finds shortest paths in unweighted graphs; weighted graphs require Dijkstra's or similar algorithms.

- **SLA (service-level agreement)**: A contractual or operational promise about performance — for example, "99th-percentile response time under 100 ms." Worst-case spikes, even if rare, can violate an SLA that average-case analysis would never flag.

- **Sliding window**: A two-pointer pattern that maintains a running summary over a contiguous, moving subrange of an array. It avoids recomputing from scratch by adjusting the summary as the window slides, often turning O(n²) into O(n).

- **Sorted map**: An ordered key-to-value structure, typically backed by a balanced tree, that supports range queries and ordered iteration in addition to point lookups. Java's TreeMap is a common example.

- **Stable sort**: A sort that preserves the relative order of equal elements. Stability matters when sorting by a secondary key should not disturb a prior sort by a primary key.

- **Stack**: A LIFO structure where the most recently added item comes out first. Implemented cheaply with a dynamic array or linked list. Backs recursive call frames and DFS traversal.

- **Streaming**: Processing data in a single pass without holding it all in memory simultaneously. Useful when the dataset is larger than available RAM; structures like heaps enable top-K streaming without storing everything.

- **Throughput**: How much work a system completes per unit time — requests per second, records processed per minute. Distinct from latency: a system can have high throughput but high latency if it batches work.

- **Top-K**: Finding the K largest or smallest items in a collection. A heap of size K processes the entire input in O(n log K) time without sorting everything.

- **Topological sort**: An ordering of a directed acyclic graph's nodes such that every edge points from an earlier node to a later one — respecting all "must-come-before" dependencies. Impossible if the graph contains a cycle.

- **Total order**: A complete ranking of all elements such that any two can be compared. What a sort produces; a heap only guarantees partial order.

- **Tree**: A hierarchical structure of nodes with one root, where every node except the root has exactly one parent and there are no cycles. A special case of a directed graph.

- **Trie**: A tree keyed by individual characters where each path from root to a node spells a prefix of one or more keys. Powers autocomplete, spell-checking, and IP routing tables by sharing common prefixes across many keys.

- **Two pointers**: A pattern that walks two indices through sequential data — converging toward each other or one chasing the other — to find pairs or ranges without a nested loop, often reducing O(n²) to O(n).

- **Undirected**: A graph whose edges have no direction — an edge between A and B means you can travel either way. Social networks and road maps with two-way streets are undirected.

- **Value**: The data associated with a key in a map. The key is what you search with; the value is what you get back.

- **Vertex**: A point in a graph. Synonymous with node; both terms appear in the literature and either is acceptable.

- **Visited set**: A record of nodes already explored during a graph traversal. Without it, a traversal on a graph with cycles would loop forever.

- **Weighted**: A graph whose edges carry a numeric cost, distance, or capacity. Shortest-path algorithms on weighted graphs must minimize total edge weight, not just hop count.

- **Worst case**: The most expensive input scenario an algorithm can encounter. Average-case Big-O can hide worst-case behavior — a hash map's O(1) average lookup degrades to O(n) under a pathological key distribution, and a resize spike hits at an unpredictable moment.
