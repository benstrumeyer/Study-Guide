# Lesson 5 — Trees and the Logarithmic Win

> **The halving principle**: sorted data lets one comparison eliminate half the remaining candidates; a binary search tree encodes that rule permanently into the shape of memory.

**Tier:** Intermediate  ·  **Lesson handle:** A tree identified hiding in a daily-used system (filesystem, DOM, DB index, or ordered map): its nodes and ordering described, one operation it makes fast, and one situation where a tree-backed sorted map beats a hash map with the log n cost justified.

---

## Intuition

Picture yourself holding a thick, printed dictionary — the kind that weighs two kilograms and lives on a shelf you rarely visit. You need the word "peregrinate." You do not open to page one and read forward. You do not flip randomly and hope. You do something so practiced it feels instinctive: you open roughly to the middle. The page says "M." That single action just told you something extraordinary — you now know that "peregrinate" is not in the first half of the book at all. You have eliminated five hundred pages with one comparison.

You fold the right half into your attention, open its middle. "R." Still too far. You fold again, open the middle of the remaining quarter. "P." Closer — now you're scanning by first two letters. One more fold, one more comparison: "Pe." You are within a dozen pages of your target. What started as a thousand-page search has collapsed to ten steps.

Count the folds: you started with roughly a million entries in a large dictionary, and you needed only about twenty comparisons to land on one. That is not an accident of dictionaries. It is the mathematical consequence of halving. Every time you cut a population in half, you subtract one from the number of halvings remaining. The number of halvings needed to reach one item from n items is log base 2 of n. A million entries? Twenty halvings. A billion? Thirty. The growth is so slow it looks like a miracle.

This lesson is about that miracle — what makes it possible, how data structures encode the halving rule into their shape, where that shape appears throughout the systems you use every day, and crucially, when you pay the small cost of log n in exchange for the enormous win of staying sorted.

---

## What's actually happening

### Binary search: the algorithm that runs the dictionary trick

To run the dictionary trick on data, you need two things: the data must be sorted, and you must be able to jump directly to the middle of whatever range you are currently examining.

An ordinary sorted array gives you both. You have an index into any position in one step (Rung 1's contiguity payoff), and you have a definite order to compare against. The algorithm is three lines of logic repeated:

1. Find the midpoint of your current range.
2. Compare the middle element to your target.
3. If equal, done. If target is smaller, drop the right half. If target is larger, drop the left half.

Each iteration cuts the remaining search space exactly in half. After k iterations you have reduced n candidates to n / 2^k candidates. When that reaches 1, you have your answer. Setting n / 2^k = 1 and solving gives k = log₂(n). This is where O(log n) comes from — not from a theorem about algorithms in the abstract, but from the concrete act of halving a count repeatedly.

The catch is in the first word of what binary search needs: sorted. An unsorted array gives you no useful information from the middle element. You cannot eliminate a half. You are back to scanning linearly, O(n). The sorted order is not just a convenience — it is the entire mechanism that lets a single comparison do the work of half a scan.

### The binary search tree: sorting the structure instead of the data

Binary search on a sorted array is fast for lookups but expensive for insertions. To insert a new element into a sorted array in the right position, you must shift every element to its right one slot forward. On average that is n/2 shifts — linear time. If you insert a lot of new data while also searching, a sorted array forces a tradeoff: pay O(n) on every insert, or keep a messy array and lose binary search.

A binary search tree (BST) escapes this tradeoff by baking the ordering rule into the shape of the structure itself rather than into a flat array.

The rule is simple: every node in a BST stores a key. For any node X, every key in X's left subtree is strictly less than X's key, and every key in X's right subtree is strictly greater. That invariant, enforced at every node, means the tree is sorted by its shape.

Now search works exactly like the dictionary trick, but you follow pointers instead of jumping to array indices:

1. Start at the root.
2. Compare your target to the current node's key.
3. If equal, found. If target is smaller, move to the left child. If larger, move to the right child.
4. Repeat until found or you reach a null — meaning the key is not present.

Each step moves you one level deeper in the tree and eliminates one subtree entirely. If the tree is perfectly balanced — roughly equal numbers of nodes on every left and right side — each step discards half the remaining nodes. The path from root to any leaf is the height of the tree, and with balance that height is O(log n).

Insert also walks a root-to-leaf path — comparing at each node to decide left or right — and attaches the new node at the appropriate null. No shifting. The work is proportional to the height of the tree, O(log n) when balanced.

```mermaid
flowchart TD
    N50((50)) --> N30((30))
    N50 --> N70((70))
    N30 --> N20((20))
    N30 --> N40((40))
    N70 --> N60((60))
    N70 --> N80((80))
```
*Searching for 60: start at 50, go right (discard the left subtree), land on 70, go left, found — two comparisons instead of scanning six nodes.*

Delete is more involved (particularly for nodes with two children, which require finding the in-order successor) but still traces a root-to-leaf path, so it too is O(log n) on a balanced tree.

### Balance: the whole game

Here is the sharp edge of BSTs that beginners consistently miss: the O(log n) guarantee is conditional. It holds only when the tree is balanced. Balance means that the height of the tree stays proportional to log n rather than growing toward n.

Consider what happens when you insert data that is already sorted — say the sequence 1, 2, 3, 4, 5, 6, 7. Follow the BST insertion rule: 1 becomes the root. 2 is greater, so it becomes the right child of 1. 3 is greater than both, so it becomes the right child of 2. Each new element attaches as the rightmost node. The resulting shape is not a tree with branching — it is a straight line tilting to the right. A linked list. The height is n, not log n. Search is now O(n). You get zero benefit over scanning a flat array.

This degenerate case is not exotic. It happens whenever insertions arrive in sorted or nearly-sorted order. Reverse-sorted insertions produce a left-leaning chain. Insertions that alternate between extremes can produce a chain just a few steps from worst-case.

Self-balancing trees solve this by running a bookkeeping process after every insert and delete that detects imbalance and performs local rearrangements — called rotations — to restore a bounded height. AVL trees keep a strict balance factor (left and right subtree heights differ by at most one). Red-black trees use a color-labeling scheme that allows slightly more imbalance but requires fewer rotations on average, making writes faster in practice. You do not need to memorize the rotation mechanics for most engineering work, but you must know the guarantee they provide: on a self-balancing BST, height stays at O(log n), so search, insert, and delete are all guaranteed O(log n) regardless of insertion order.

Standard library sorted maps and sets in most languages are backed by a self-balancing BST (commonly a red-black tree). When you use a `TreeMap` in Java, a `std::map` in C++, or a `SortedDict` backed by a tree in Python (via the `sortedcontainers` library), you are using a self-balancing BST. The log n cost of each operation is the price for ordering being always maintained.

### The spectrum: hash map vs. tree

At this point in the ladder you know two powerful key-based structures: the hash map from Rung 3 and the BST from this rung. They feel like they solve the same problem — store and retrieve by key — and in the simplest cases they do. But they are not interchangeable. They represent different positions on a spectrum with a real tradeoff.

A hash map converts your key into a bucket position and jumps there. The lookup cost is O(1) on average — essentially constant regardless of how many items are stored. But hashing destroys order. The bucket your key lands in has no relationship to whether its key is "small" or "large." Iterating over a hash map gives you keys in an arbitrary, unpredictable sequence. Asking "give me all keys between 100 and 200" requires scanning every key in the table.

A tree-backed sorted map stores keys in sorted order by the tree's structural invariant. Every operation costs O(log n) — not O(1). But the ordering is always maintained. You can iterate in sorted order by doing an in-order traversal (visit left subtree, then current node, then right subtree) which visits every node in ascending key order. You can find the minimum or maximum in O(log n) by walking left or right from the root all the way down. You can find the predecessor or successor of any key. And crucially, you can answer range queries — "give me all keys between 100 and 200" — in O(log n + k) where k is the number of keys in that range.

Choosing between them is not about which is "better." It is about which access pattern your problem requires. If you only ever look up keys one at a time and never care about order, a hash map's O(1) is the right answer — you would be paying log n for nothing with a tree. If your problem involves ordering, ranges, or sorted iteration, a tree is earning its cost on every such query.

### Trees in the wild: they are everywhere you look

Once you see the BST pattern, you recognize it hiding in systems you use constantly.

**Filesystems.** A directory tree is almost literally a tree data structure. The root node is `/` or `C:\`. Each directory node has children that are subdirectories or files. The parent-child relationship follows a strict hierarchy with no cycles. Operating systems often store directory entries in sorted order internally (by name) so that listing a directory is an in-order traversal that returns names alphabetically. On many modern filesystems, directory lookup — finding the inode for `documents/projects/report.pdf` — walks a tree path, which is why deeply nested directories are only marginally slower to look up than shallow ones.

**The DOM.** A web browser's Document Object Model is a tree. The `<html>` element is the root. `<head>` and `<body>` are children. Every `<div>`, `<p>`, `<span>`, and `<a>` is a node with a parent, optional children, and siblings. CSS selector matching, JavaScript's `querySelector`, event bubbling (an event that fires on a `<button>` propagates up through parent nodes to the `<body>` and `<html>`) — these all operate as traversals of the DOM tree. The tree structure reflects the hierarchical nature of markup.

**Database indexes: the B-tree.** This is the most consequential tree in everyday software engineering. When you run `SELECT * FROM orders WHERE customer_id = 12345`, the database has two options. Option one: scan every row in the `orders` table, checking each `customer_id`. If the table has ten million rows, that is ten million comparisons — O(n). Option two: use an index on `customer_id`. An index is a separate data structure that, given a `customer_id`, quickly returns the location of matching rows.

That data structure is almost always a B-tree. A B-tree is a generalization of a BST designed specifically for the conditions of disk storage. On disk, the expensive operation is not a CPU comparison — it is an I/O read, fetching a block of data from disk. Disk reads are vastly slower than memory operations, and they come in blocks (a page of perhaps four or eight kilobytes at a time). A B-tree is designed to be fat and shallow: each node stores many keys (perhaps dozens or hundreds, filling one disk page), and has many children. The branching factor is high, so the height of the tree is very small. A B-tree indexing millions of rows might be only three or four levels deep — meaning finding any row takes three or four disk reads. A table scan of ten million rows without an index takes orders of magnitude more reads.

The ordering property of the B-tree is what makes range queries efficient: `WHERE customer_id BETWEEN 1000 AND 2000` finds the starting key in O(log n) disk reads, then scans forward through consecutive leaf nodes (B-trees keep leaves linked) until it passes 2000. This is dramatically cheaper than a table scan.

When you add an index to a database column, you are building a B-tree over that column's values. When you query on an unindexed column, the planner has no tree to walk — it must scan. This is why "add an index" is often the fastest performance fix in database tuning, and why understanding what an index actually is (a disk-tuned self-balancing tree) helps you know when an index helps (range queries, equality lookups on high-cardinality columns) and when it has overhead (writes now maintain two structures — the table and the index tree).

**Ordered maps and sets in standard libraries.** When you reach for `SortedList`, `TreeSet`, `std::set`, or `std::map`, you are using a self-balancing BST. Operations cost O(log n) rather than the O(1) of a hash set, but you get `first()`, `last()`, `floor(key)` (greatest key ≤ key), `ceiling(key)` (least key ≥ key), and `subMap(from, to)` for free. These are the operations the tree is buying you.

### When to choose tree over hash map

The decision rule is clean: if the problem asks anything that requires knowing the order of keys, use a tree-backed structure. If the problem only asks about individual key lookups and you do not care about order, use a hash map.

The clearest indicators that you need a tree:

**Ordered iteration.** "Print all users sorted by last name" — a hash map cannot do this without first extracting all keys and sorting them, which costs O(n log n) at query time. A tree maintains sorted order structurally, so iteration is O(n) (in-order traversal) and the sorting cost was amortized into every insert.

**Range queries.** "Find all transactions between date X and date Y" — a hash map must scan every key, O(n). A balanced tree (or B-tree index) finds the start in O(log n) and reads forward.

```python
import bisect
sorted_ids = [12, 47, 88, 103, 156, 200]
lo = bisect.bisect_left(sorted_ids, 50)    # first index >= 50
hi = bisect.bisect_right(sorted_ids, 150)  # first index > 150
sorted_ids[lo:hi]  # -> [88, 103, 156], an O(log n) range query
```
*A sorted structure answers "everything between X and Y" in O(log n) plus the size of the result; a hash map would have to scan every key.*

**Min and max.** "What is the smallest/largest key currently stored?" — a hash map must scan all keys, O(n). A BST's minimum is the leftmost node, reachable in O(log n) by following left children from the root. Many tree-backed structures cache the min and max, making this O(1).

**Predecessor and successor.** "What is the next-largest key after this one?" — essential for pagination ("give me the next page of results after cursor X") and for certain event-scheduling problems. Hash maps have no concept of "next." Trees give this in O(log n).

**Maintaining a running sorted structure under frequent insertions.** If items arrive in arbitrary order and you need a sorted view at any moment, a sorted array requires O(n) per insert. A self-balancing BST gives O(log n) per insert while always maintaining order.

The price you pay in all these cases is log n per operation instead of constant time. For most practical sizes — millions of items — log n is still extremely fast, around 20 operations. The raw speed of a hash map's O(1) is better in isolation, but it purchases nothing toward ordering. You are paying log n to buy a maintained sort order that is perpetually available without any extra work.

---

## The workflow (copy this)

When you encounter a system, a slow query, or an unfamiliar data structure, run this five-step process to identify whether a tree is operating and whether it should be.

**Step 1: Name what is being stored.**
What are the nodes? What value does each node represent? In a filesystem, nodes are directories and files. In a database index, nodes hold column values and row pointers. In the DOM, nodes are HTML elements. Be concrete.

**Step 2: Identify the ordering rule.**
How does the tree decide left vs. right (in a BST) or which child to descend into (in a B-tree)? Is it alphabetical? Numeric? Chronological? The ordering rule is the invariant that makes search fast.

**Step 3: Trace one operation.**
Pick the operation you care about — lookup, insert, range query. Walk it from the root to a leaf, narrating what each comparison eliminates. Confirm that each step discards roughly half (or 1/branching-factor) of the remaining candidates.

**Step 4: Assess balance.**
Is this tree self-balancing? If it is a standard library sorted map or a database B-tree, yes. If it is a naive BST built by user code with no balancing logic, ask: what is the insertion order? Could it degenerate? If sorted data could arrive, you have a risk.

**Step 5: Decide tree vs. hash.**
List the operations the problem needs. Does any of them require ordering — range query, sorted iteration, min/max, predecessor/successor? If yes, the tree earns its log n cost. If all operations are single-key lookups with no ordering requirement, a hash map's O(1) is the right answer.

---

## Produce the artifact

Write up a "hidden tree" you've found in a system you use daily. Use this template:

```
HIDDEN TREE WRITE-UP
====================

System: <name of the system — e.g., "PostgreSQL B-tree index", "Linux ext4 directory", "browser DOM", "Java TreeMap">

What the nodes are:
  <describe one node — what data it holds, roughly how large>

Ordering rule:
  <how does the tree decide left vs. right, or which child to follow?>

One operation this makes fast (and how fast):
  <name the operation; explain which path through the tree it walks; state the complexity>

One operation that would be slow without the tree:
  <name a query or access that would degrade to O(n) without the tree structure>

Why tree beats hash map here:
  <state the specific ordering need — range query / sorted iteration / min-max / predecessor-successor — and why a hash map cannot serve it without extra work>

Balance guarantee:
  <is this tree self-balancing? what mechanism keeps height logarithmic? what would happen if it were not balanced?>

log n justified because:
  <one sentence: the log n cost is worth paying because ___>
```

A strong write-up names the ordering rule precisely ("keys are 64-bit integers representing Unix timestamps, smaller values go left"), traces one real operation, and is specific about why order matters for the use case.

---

## Pitfalls

**Pitfall 1: Assuming any tree is balanced.**
The tell: You hear "we're using a BST" and assume O(log n) operations. Later, performance is O(n).
Fix: Ask — or check — whether the tree is self-balancing. A naive BST built by hand has no rotation logic. If insertion order is unpredictable, an unbalanced BST can degenerate. Standard library sorted structures (TreeMap, std::map, SortedList) are self-balancing and safe. Roll-your-own BSTs are not, unless you explicitly implement AVL or red-black balancing. Trust the guarantee, not the name.

**Pitfall 2: Using a tree when a hash map suffices.**
The tell: You reach for a sorted map "to be safe" or because it feels more structured, then every lookup pays log n overhead for no benefit — no range queries are ever run, no sorted iteration ever happens.
Fix: Before choosing a tree-backed structure, list the operations your problem actually needs. If every operation is a single-key lookup or membership test with no ordering requirement, use a hash map. Paying log n for nothing is a real cost at scale — a table of ten million entries has log n ≈ 23; a hash map lookup is conceptually 1. That 23x overhead accumulates on hot paths.

**Pitfall 3: Forgetting an unindexed database column scans.**
The tell: A query is slow. You add a `WHERE` clause on a column. The query gets slower or stays the same. You expected the database to "know" to look it up fast.
Fix: The database only has a tree (B-tree index) on a column if an index was explicitly created on that column (or if it is part of a primary key, which is indexed automatically). An unindexed column is a table scan — every row examined, O(n). Use `EXPLAIN` (or your database's equivalent query plan tool) to see whether the planner is using an index scan or a sequential scan. If you see a sequential scan on a large table for a selective query, an index is almost certainly missing.

**Pitfall 4: Confusing tree height with node count.**
The tell: A tree has a million nodes, so you estimate height as roughly a million.
Fix: Height is log₂ of the node count for a balanced binary tree, not the node count itself. A million nodes gives height ≈ 20. A billion nodes gives height ≈ 30. This is the whole point of logarithmic growth — height grows almost imperceptibly as the number of nodes skyrockets. Confusing height with count makes you vastly overestimate traversal cost and miss when O(log n) is effectively constant for any realistic input.

**Pitfall 5: Ignoring the write cost of maintaining a tree.**
The tell: You switch from a hash map to a sorted map everywhere because you "might need ordering." Write throughput drops noticeably.
Fix: Every insert and delete into a self-balancing tree may trigger rotations to restore balance. This is O(log n) work — fast in absolute terms, but meaningfully more expensive than a hash map's O(1) amortized insert. If you have a write-heavy workload where ordering is rarely or never queried, the rebalancing overhead is pure cost. Read/write ratio matters. A structure queried a hundred times per write can afford more per-insert overhead than one written to constantly and rarely read in sorted order.

**Pitfall 6: Treating log n as free at extreme scale.**
The tell: You design a system expecting log n to be "basically constant" for any n, then at a hundred million operations per second, the twenty-step tree walk becomes the bottleneck.
Fix: log n is slow-growing, not zero. At very high throughput, even twenty comparisons per operation is significant. This is part of why databases invest heavily in B-tree tuning (reducing height by increasing node width to minimize disk reads) and why hash-based structures dominate caching layers (Redis, Memcached) where single-key lookup at extreme throughput is the only access pattern. Know the constant factor in your environment, not just the Big-O class.

---

## Terms used

- **Tree** — a hierarchical structure of nodes with one root, parent-child relationships, and no cycles; height determines the cost of root-to-leaf operations.
- **Node** — a single element of a tree, holding a key (and often a value) plus references to its children.
- **Root** — the single topmost node of a tree; every traversal begins here.
- **Leaf** — a node with no children; represents the bottom of a root-to-leaf path.
- **Parent** — a node directly above another in the hierarchy; each non-root node has exactly one parent.
- **Child** — a node directly below its parent; a binary tree node has at most two children.
- **Binary search tree (BST)** — a tree where each node keeps smaller keys in its left subtree and larger keys in its right subtree, enabling O(log n) search, insert, and delete on a balanced tree.
- **Binary search** — an algorithm that repeatedly halves a sorted range by comparing the middle element, locating a target in O(log n) comparisons.
- **Balance** — the property of a tree keeping all root-to-leaf paths short (height proportional to log n); lost when degenerate insertion order produces a chain.
- **Self-balancing tree** — a tree that rearranges itself via rotations on insert/delete to keep its height logarithmic regardless of insertion order; AVL and red-black trees are common examples.
- **Height** — the length of the longest root-to-leaf path; what balance keeps at O(log n) and what degeneration inflates to O(n).
- **B-tree** — a fat, shallow, self-balancing tree where each node holds many keys, tuned for disk access by minimizing the number of I/O reads needed to reach any key; the structure behind most database indexes.
- **Index (data structure)** — a separate structure (almost always a B-tree) built over a database column so that queries on that column avoid a full table scan.
- **Sorted map** — an ordered key-to-value structure, typically backed by a self-balancing BST, that maintains key order and supports range queries, sorted iteration, and min/max efficiently.
- **Range query** — a request for all keys or values within a lower and upper bound; efficiently served by trees via a single O(log n) entry point followed by sequential traversal, but requiring an O(n) scan on a hash map.
- **In-order traversal** — a tree traversal that visits the left subtree, then the current node, then the right subtree; on a BST this visits all nodes in ascending key order.
- **Logarithmic** — O(log n); cost grows by one each time input doubles, the signature of a halving process.

---

## Going deeper

**Read:**
If you want to see the B-tree in action, look at the documentation or source commentary for any open-source database's storage engine. PostgreSQL's documentation on indexes explains the B-tree choice and why leaf pages are linked for range scans. This will make the "disk-tuned, fat, shallow" description concrete.

For self-balancing BSTs, a standard algorithms text covers AVL trees and red-black trees with rotation diagrams. You do not need to implement them from memory, but tracing one rotation by hand makes "the tree repairs its own invariant after insert" feel real rather than magical.

**Practice:**
Run a binary search by hand on a sorted list of twenty items. Pick a target, write down your current range [lo, hi] at each step, compute the midpoint, compare, and update the range. Count the steps. Confirm it is at most 5 (since log₂(20) ≈ 4.3). Then do it again with a list of a thousand items — you should land in at most 10 steps.

Next, insert the sequence 1, 2, 3, 4, 5 into a naive BST by hand, drawing the resulting shape. Then insert 3, 1, 5, 2, 4 and draw that shape. Compare the heights. This single exercise makes "insertion order determines balance" visceral.

**Bridge to Rung 6 — Heaps, Priority, and Sorting:**
Both trees and heaps are tree-shaped structures, but they maintain very different invariants. A BST keeps full order — every node knows its place in the total ranking of all keys. A heap keeps only partial order — the top of the heap is the smallest (or largest) element, but the rest of the tree is not sorted. That weaker invariant is cheaper to maintain (no rotations needed) and is all you need when the problem is "give me the next-most-important item" rather than "find a specific key." Rung 6 asks: when is partial order enough, and what does sorting (arranging into total order) actually cost?
