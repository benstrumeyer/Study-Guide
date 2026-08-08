# Lesson 6 — Heaps, Priority, and Sorting

> **The triage insight**: You almost never need everything in order — you need the most important thing *next*, and those are very different problems.

**Tier:** Intermediate  ·  **Lesson handle:** A "top-K" or "always process most urgent next" problem solved with a heap and shown cheaper than full sorting, plus one problem the learner solved the hard way that a pre-sort would have reduced to a linear scan, with resulting complexity noted for both.

---

## Intuition

Picture the emergency room of a large urban hospital on a Saturday night. Patients stream in constantly — a sprained ankle, a suspected heart attack, a kid with a high fever, a construction worker with a laceration, a cyclist with a broken collarbone. They arrive in no particular order. Some are critical. Some can wait.

Now ask yourself: does the charge nurse sort all the patients into a single strict ranked list before anyone gets treated? Of course not. That would be absurd. Sorting requires comparing every patient against every other patient, updating ranks as new arrivals come in, re-sorting when someone's condition changes. The computation never ends, and meanwhile the heart attack patient is in the waiting room filling out paperwork.

What the charge nurse actually does is keep a mental model of *who is most urgent right now*. She does not know the exact rank of patient number four versus patient number seven. She knows that the chest pain goes back immediately, the high fever goes next, and the sprained ankle can keep watching the TV in the waiting room. She maintains just enough order to always identify the next person who should be seen — not a total ranking, but enough.

That mental model is a heap.

A heap is a data structure that keeps a *partial order*: it guarantees that the most important item (the minimum, or maximum, depending on orientation) is always at the top and reachable in a single step. Everything else is organized just enough to restore that property after each insertion or extraction. The heap does not know whether the third item is more important than the seventh. It does not need to. When you pull the most urgent item out, it reorganizes itself to promote the next most urgent to the top — and it does this in a small, predictable number of steps.

The contrast with full sorting is sharp. Sorting gives you total order — a complete strict ranking of every element from first to last. That is powerful when you genuinely need it. But most "give me the important things" problems do not need total order. They need partial order: always know the next winner. Reaching for a full sort when you only need the next winner is like alphabetizing every patient's chart before treating anyone.

Hold that image — the triage queue — through everything that follows. The heap *is* the triage queue. A sort is what you'd do if you needed to publish the official waiting-room ranking on a leaderboard.

---

## What's actually happening

### The heap is a tree in disguise

Conceptually, a heap is a binary tree with two constraints:

1. **Shape property**: it is a *complete* binary tree — every level is fully filled except possibly the last, which is filled from left to right. This is non-negotiable; it is what keeps the tree shallow.
2. **Heap property**: every node satisfies an ordering relationship with its children. In a *min-heap*, every node's value is less than or equal to its children's values — so the minimum is always at the root. In a *max-heap*, every node is greater than or equal to its children — so the maximum is always at the root.

The beautiful trick is that this complete binary tree can be stored in a plain array without any pointers. If a node sits at index `i`, its left child is at `2i + 1`, its right child is at `2i + 2`, and its parent is at `floor((i - 1) / 2)`. You navigate the tree by arithmetic on indices. This gives a heap much better cache locality than a linked tree and makes it extremely practical.

```mermaid
flowchart TD
    A0["index 0: 5"] --> A1["index 1: 12"]
    A0 --> A2["index 2: 8"]
    A1 --> A3["index 3: 20"]
    A1 --> A4["index 4: 15"]
```
*The same array `[5, 12, 8, 20, 15]` is the tree — child of index i lives at 2i+1 and 2i+2, no pointers required.*

### What operations cost

**Peek (read the top):** O(1). The minimum (or maximum) is always at index 0. One memory access. That is the whole point.

**Insert:** O(log n). You place the new element at the next open slot at the bottom of the tree (the next index in the array) to maintain the shape property. This new element may violate the heap property — it might be smaller than its parent. So you "bubble up" (also called sift-up or heapify-up): swap the new element with its parent if it is out of order, then check again, repeatedly, until it either reaches the root or finds a parent it is correctly ordered relative to. Because the tree is always complete and balanced, its height is always floor(log₂ n). You can do at most log₂ n swaps. Hence O(log n).

**Extract-min (or extract-max):** O(log n). You remove the root (that is the min you want), replace it with the last element in the array (to maintain shape), then "bubble down" (sift-down): compare the new root against its two children, swap with the smaller child if out of order, continue down until the heap property is restored everywhere. Again, at most log₂ n levels to traverse.

**Build a heap from n elements:** O(n), not O(n log n). This is a classic non-obvious result. If you insert n elements one at a time you pay O(n log n). But if you start with an array and heapify from the bottom up — starting at the last internal node and sifting down each node — most nodes are near the bottom where they barely need to move, and the math works out to O(n). In practice most languages do this for you when you initialize a heap from a list.

### The partial order is the point

This is the core mental shift. A heap does not give you sorted iteration. If you extract every element from a min-heap one by one, you get them in sorted order — but that costs O(n log n) total (n extractions, each O(log n)). That is no better than sorting.

The heap's value is *not* sorted iteration. Its value is: O(1) access to the next winner, O(log n) to maintain that guarantee after any change. If you only ever need to take the next winner (or the top K winners out of n), you pay far less than a full sort.

The comparison:
- Full sort of n elements to find the top K: O(n log n) to sort, then O(K) to read off the top. Total: O(n log n).
- Build a heap of n elements, extract K times: O(n) to build + O(K log n) to extract K. Total: O(n + K log n).

When K is much smaller than n — say, find the top 10 results from a million documents — the heap wins substantially. When K approaches n, sorting becomes competitive or better because sort implementations are heavily tuned with cache-friendly access patterns and low constant factors.

### The three canonical use cases for heaps

**Top-K selection.** You have a stream or large collection and want the K largest (or smallest) items. Classic approach with a min-heap of size K: iterate through all n items; for each item, if the heap has fewer than K elements, push it; if the heap is full and the item is larger than the current min (the root), pop the min and push the new item. After processing all n items, the heap contains exactly the K largest. Cost: O(n log K). You never hold more than K items in memory at once. This pattern appears constantly — top search results, top-scoring players, most frequent words.

```python
import heapq
heap = []
for score in scores:
    if len(heap) < k:
        heapq.heappush(heap, score)
    elif score > heap[0]:
        heapq.heapreplace(heap, score)  # pop the min, push the new score
# heap now holds the k largest scores seen, in O(n log k)
```

**Priority scheduling.** You have tasks or events with priorities and need to always process the most urgent next. Heaps are the natural backing structure for a priority queue. The operating system scheduler, Dijkstra's shortest-path algorithm, event-driven simulation — all of these use a heap (or something heap-like) under the hood. New tasks arrive and are inserted O(log n); the next task to run is extracted O(log n); the heap always knows who is next in O(1).

**Merging k sorted streams.** You have k already-sorted sequences and want to produce one sorted output. A naive approach picks the next element by scanning the fronts of all k sequences — O(k) per output element, O(nk) total. With a min-heap of size k containing one front element per stream, you extract the minimum in O(log k), then push the next element from that stream in O(log k). Total: O(n log k). When k is large (merging a thousand sorted files) this is a massive win over the naive approach.

### Partial order versus total order — keeping these straight

**Total order**: every element has a definite rank relative to every other element. A fully sorted array has total order. Asking "what is the 47th element?" is O(1). Asking "what comes between X and Y?" is O(1) or O(log n) depending on structure.

**Partial order**: only some orderings are guaranteed. A heap guarantees only that every node is ordered relative to its direct parent and children. The 47th element in the heap array is not the 47th smallest. The two children of the root are not the second and third smallest — they might have large subtrees that contain smaller values than each other.

The practical question before reaching for either structure: *what question do I actually need to answer?*

- "Give me the next most urgent" — partial order is enough, use a heap.
- "Give me all items ranked from first to last" — total order is needed, sort.
- "Is item X in the top 10?" — partial order (heap of size 10) is enough.
- "What is the median?" — actually tricky; a single heap doesn't give this cheaply, but two heaps (a max-heap for the lower half and a min-heap for the upper half) can.

The mistake most people make early is defaulting to sort because it feels "complete." Total order feels thorough. But thoroughness you don't need is waste, and for large n the waste is measurable.

### Sorting as a family of tradeoffs

When you genuinely need total order, you need to sort. Understanding the family helps you reason about when the built-in sort is right (almost always) versus when something else applies.

**The comparison-sort floor.** Any algorithm that sorts by asking "does A come before B?" — regardless of which pairs it compares or in what order — cannot beat O(n log n) in the general case. This is a proven lower bound from information theory: there are n! possible orderings of n elements, and each comparison eliminates roughly half the remaining orderings, so you need at least log₂(n!) comparisons, which is asymptotically Θ(n log n). Merge sort and heapsort achieve this exactly; quicksort achieves it on average with a better constant factor in practice.

The common comparison sorts and their characters:

- **Merge sort**: O(n log n) guaranteed, stable, but requires O(n) extra memory for the merge step. Predictable and trustworthy. Good default for linked lists or when stability is required.
- **Quicksort**: O(n log n) average, O(n²) worst case (with bad pivot choice on already-sorted or adversarial input), in-place, not stable in the typical implementation. In practice, extremely fast due to cache locality. Modern implementations use randomized pivots or median-of-three pivot selection to reduce worst-case risk substantially. Most language sort implementations use a variant of quicksort for non-stable sorts.
- **Heapsort**: O(n log n) guaranteed, in-place, not stable. Theoretically satisfying but slower than quicksort in practice because of poor cache locality — the heap's access pattern jumps around memory. Rarely used as a first choice but appears in introsort (a hybrid that falls back to heapsort when quicksort's recursion depth suggests a bad pivot sequence).
- **Timsort**: the adaptive hybrid used by Python and Java for object sorts. Detects already-sorted runs in the data and merges them — exploiting real-world data's tendency to have partial order already. Stable, O(n log n) worst case, O(n) best case on already-sorted data.

**Non-comparison sorts.** Three algorithms break the O(n log n) floor by not comparing elements to each other. They work only for specific key structures.

- **Counting sort**: keys are non-negative integers in a bounded range. Build a count array over that range, then reconstruct. O(n + range). If range is much larger than n, this is worse than comparison sort.
- **Radix sort**: sort integers (or strings of fixed width) digit by digit from least to most significant, using a stable sort at each digit. O(n · digit-width). Works beautifully for fixed-length integers or fixed-length strings.
- **Bucket sort**: distribute elements into buckets covering sub-ranges, sort each bucket (often with insertion sort for small buckets), concatenate. Works well when input is uniformly distributed over a known range.

These are powerful in their niches and irrelevant outside them. A sorting interview question almost never requires non-comparison sort; the tell is when the problem gives you integer keys with a bounded range.

### The built-in sort is almost always right

Language standard libraries spend enormous engineering effort on their sort implementations. They handle edge cases, adapt to data characteristics, choose pivot strategies, use insertion sort for small partitions (where O(n²) algorithms are actually faster due to lower constant factors), and guarantee stability when needed. You are almost never going to write a sort that beats the built-in for general data.

When you find yourself about to implement a sort from scratch, stop and ask: is there a reason the built-in is wrong for this case? The honest answer is almost always no. The built-in is the right call. What you should spend mental energy on is whether you need to sort at all, and what you sort by.

### The "sort first" superpower

This is one of the highest-leverage patterns in algorithm design, and it is under-appreciated by beginners who have not yet had the experience of struggling through a hard problem and then watching it collapse to three lines once sorted.

The insight: many problems that look quadratic when you approach them on unsorted data become linear — or close to linear — on sorted data, because sorting creates structure that a single pass can exploit.

The classic examples:

**Finding duplicates.** On unsorted data: compare every pair, O(n²), or use a hash set, O(n) time and space. After sorting: duplicates are adjacent. One pass, O(1) extra space, O(n log n) total dominated by the sort.

**Finding if any two numbers sum to a target.** On unsorted data: nested loop O(n²), or hash set O(n) extra space. After sorting: use two pointers at the front and back, converge, O(n) pass after the sort. Total O(n log n), O(1) extra space.

**Finding overlapping intervals.** Sort intervals by start time. Then a single pass through the sorted list can detect all overlaps: if the current interval's start is before the previous interval's end, they overlap. On unsorted data this is O(n²). After sorting: O(n log n) for the sort, O(n) for the scan.

**Finding the closest pair of values.** Sort the array. Adjacent elements in sorted order are candidates. O(n log n) sort, O(n) scan. Compare to the O(n²) brute-force comparison of all pairs.

**Grouping or deduplication.** Sort by the grouping key; equal keys are adjacent. One pass groups everything. Much simpler than building a hash map when you can sort.

The pattern to internalize: *if you find yourself writing a nested loop or building a complex hash structure to avoid missing pairs or overlaps, ask whether sorting first would make those relationships visible to a linear scan.*

The cost you pay is always O(n log n) for the sort. The question is whether that is cheaper than the O(n²) you were about to write, and whether you can afford the O(n log n) given your constraints. For most practical n, you can.

### The spectrum: heap for partial answers, sort for total answers

Lay these out on a spectrum from "need the single next winner" to "need everything in order":

- **Need only the single minimum or maximum ever:** constant-time with a simple variable tracking the running min/max. No heap needed.
- **Need the next winner repeatedly (priority queue):** heap. O(log n) insert and extract.
- **Need the top K out of n:** heap of size K. O(n log K).
- **Need to merge k sorted streams:** heap of size k. O(n log k).
- **Need everything ranked:** sort. O(n log n).
- **Need ranked with fast range queries or order-statistic queries:** sorted array + binary search, or a balanced BST.

Moving left on this spectrum is cheaper. The skill is diagnosing where on the spectrum your actual requirement sits — and not reaching further right than necessary.

---

## The workflow (copy this)

Use this sequence every time you encounter a "find important items" or "keep things ordered" problem:

**Step 1: Identify what ordering question the problem is actually asking.**
Write it out explicitly. "Give me the minimum at any point" is different from "give me the top 10" is different from "give me everything sorted." Don't let the problem's framing fool you into thinking you need total order when you don't.

**Step 2: Check the spectrum.**
- Single winner at any point? → running variable or heap.
- Top K, always process most urgent, merge sorted streams? → heap.
- Need everything ranked, or need to exploit sorted structure for a linear scan? → sort.

**Step 3: If heap — decide min-heap or max-heap, and the size.**
- Top K *largest*: use a min-heap of size K. Keep only K items; evict the current minimum when a larger item arrives.
- Top K *smallest*: use a max-heap of size K. Keep only K items; evict the current maximum when a smaller item arrives.
- Priority queue (always process most urgent): min-heap with priority as key.
- Merging k streams: min-heap of size k holding one front element per stream.

**Step 4: If sort — pick what to sort by, and check stability needs.**
What is the sort key? Does the relative order of equal elements matter (stability)? If you need stability, verify your language's built-in is stable for the data type in question.

**Step 5: If sort-first-then-scan — verify the scan is actually linear.**
Sketch the pass through the sorted data. Confirm there are no nested loops hiding inside the "linear scan." The whole benefit is that sorting creates adjacency that makes the scan one pass.

**Step 6: Write the complexity.**
State it: O(n log K) for the heap, O(n log n) for the sort, O(n log n + n) = O(n log n) for sort-then-scan. Compare to the brute-force complexity you would have paid without the structure. If the improvement is not meaningful for your n, use whichever is simpler to read.

**Step 7: Check whether K or n changes at runtime.**
If items are inserted and deleted dynamically (a priority scheduler, an event loop), the heap is clearly right — you cannot re-sort on every change. If data is static and you need multiple queries, sort once and query many times.

---

## Produce the artifact

Your lesson handle is two write-ups. Use this template:

```
=== HEAP SOLUTION ===

Problem:
  [Describe the problem in one sentence. E.g. "Find the 10 highest-scoring
   players from a log of 2 million score events."]

Why NOT a full sort:
  [One sentence. E.g. "Sorting 2 million records to read the top 10 wastes
   O(n log n) when we only need K results."]

Heap approach:
  - Heap type: [min-heap / max-heap]
  - Heap size: [K = ...]
  - Initialization: [empty heap, or built from first K elements]
  - Per-element logic:
      if heap.size < K:
          heap.push(element)
      elif element [> / <] heap.peek():
          heap.pop()
          heap.push(element)
  - Result: heap contains the top-K elements

Complexity:
  - Time:  O(n log K)  [n elements processed, each push/pop is O(log K)]
  - Space: O(K)        [heap never exceeds K elements]

Contrast with naive sort:
  - Time:  O(n log n)
  - Space: O(n) or O(1) depending on sort
  - For K << n, heap wins on time; for K ~ n, sort may win on constant factors.


=== SORT-FIRST SOLUTION ===

Problem:
  [Describe the problem. E.g. "Given a list of meeting time intervals,
   find all pairs of meetings that overlap."]

How I originally solved it (the hard way):
  [Brief description. E.g. "Compared every pair of intervals in a nested
   loop."]

Original complexity:  O(n²)

Sort-first insight:
  [One sentence explaining what sorting reveals. E.g. "Sorting by start
   time puts potentially-overlapping meetings adjacent; a single scan
   comparing each meeting to the previous one's end time finds all overlaps."]

Sort key:  [what field/value you sort by]
Stability needed?  [yes/no, and why]

After-sort scan (describe in one sentence):
  [E.g. "Walk left to right; if current.start < previous.end, record overlap,
   extend previous.end if needed; otherwise advance."]

Resulting complexity:
  - Sort:  O(n log n)
  - Scan:  O(n)
  - Total: O(n log n)

Improvement over brute force:  O(n²) → O(n log n)
```

Fill out both blocks with a real problem you have encountered or can construct. The goal is not a perfect solution — it is the reasoning: why heap over sort, and what does sorting reveal that the brute force missed.

---

## Pitfalls

**Pitfall 1: Sorting everything to get the top few.**
The tell: your code sorts a large collection and then reads only the first K elements. If K is five and n is a million, you paid O(n log n) for O(K) information.
Fix: use a heap of size K. O(n log K) is substantially faster, and you hold only K items in memory. The sort-for-top-K pattern is one of the most common performance mistakes in data processing code.

**Pitfall 2: Hand-rolling a sort instead of using the built-in.**
The tell: you implement merge sort or quicksort in application code, usually "for control" or "because I need a custom comparator." Custom comparators are supported by every standard-library sort. The hand-rolled version is slower (no adaptive behavior, no small-partition optimization), less tested, and more likely to contain an off-by-one error.
Fix: use the built-in sort with a comparator or key function. Save the hand-rolled sort for the interview whiteboard where you are demonstrating understanding, not for production code.

**Pitfall 3: Assuming a heap gives sorted iteration.**
The tell: you build a heap and then iterate over the underlying array expecting sorted order, finding it is not sorted.
Fix: a heap array is NOT sorted. The root is the minimum (or maximum), but the rest of the array is only heap-ordered — parent before children, nothing more. To get sorted iteration from a heap, you must extract elements one by one, which costs O(n log n) total — the same as sorting. If you need sorted iteration, sort.

**Pitfall 4: Forgetting sort stability when it matters.**
The tell: you sort objects by one key, then sort the already-sorted result by a second key, expecting the first sort's order to be preserved among ties in the second key — and it is not, because you used an unstable sort.
Fix: either use a stable sort (Timsort in Python and Java's Arrays.sort for objects are stable), or sort by a composite key that incorporates both fields at once. Know your language's stability guarantees. Stability matters when secondary order within equal primary keys is semantically meaningful.

**Pitfall 5: Forgetting the sort's cost in the total.**
The tell: you add a "sort first" step to an algorithm, note that the post-sort scan is O(n), and declare the whole algorithm O(n) — ignoring the O(n log n) sort.
Fix: always fold the sort into your total complexity. Sort-then-scan is O(n log n), not O(n). That is still usually excellent — vastly better than the O(n²) it replaced — but you must account for it honestly, especially when reasoning about whether the sort is affordable at your input size.

**Pitfall 6: Using a heap when a single running variable suffices.**
The tell: you reach for a heap to track "the current minimum seen so far" as you scan an array once.
Fix: if you never need to remove arbitrary elements or maintain more than one "extreme" value, a simple variable updated each step is O(1) per update and O(n) total — simpler and faster than a heap. A heap earns its complexity when you need repeated insert/extract-min on a dynamically changing set. For a pure running minimum or maximum, a variable is correct and far simpler.

---

## Terms used

- **Heap**: a tree-shaped structure keeping a partial order so the min or max is always at the top for O(1) peek; insert and extract-min/max cost O(log n).

- **Min-heap**: a heap whose minimum element sits at the root; every node is less than or equal to its children.

- **Max-heap**: a heap whose maximum element sits at the root; every node is greater than or equal to its children.

- **Priority queue**: an abstract queue that serves the highest-priority item next, usually backed by a heap.

- **Partial order**: an ordering that ranks only some elements relative to each other — specifically, parents relative to children — rather than establishing a complete ranking of all elements.

- **Total order**: a complete strict ranking of all elements from first to last, as produced by sorting.

- **Peek**: reading the top element of a heap or stack without removing it; O(1) on a heap.

- **Extract-min**: removing and returning the minimum element from a min-heap, an O(log n) operation involving replacing the root with the last element and sifting down.

- **Comparison sort**: a sorting algorithm that determines order solely by asking "does A come before B?"; provably cannot beat O(n log n) in the general case.

- **Stable sort**: a sort that preserves the relative order of elements that compare as equal; important when secondary ordering must be respected.

- **Top-K**: finding the K largest or smallest items from a collection of n; efficiently done with a heap of size K in O(n log K).

- **Merge**: combining sorted sequences into one sorted output; a heap of size k (one element per stream) enables O(n log k) k-way merge.

- **Linearithmic**: O(n log n); the cost of a good comparison sort and the total cost of sort-then-scan approaches.

- **Build-heap**: constructing a heap from an unsorted array in O(n) by heapifying from the bottom up, faster than inserting elements one at a time.

---

## Going deeper

**Read:**
- Look up your language's heap implementation and read what guarantees it makes. Python's `heapq` module is a min-heap; Java has `PriorityQueue`; C++ has `std::priority_queue` (max-heap by default). Read the documented time complexity for push, pop, and peek in your language of choice.
- Look up your language's sort stability guarantee. Python's `sort` and `sorted` are stable (Timsort). Java's `Arrays.sort` for objects is stable; for primitives it uses a variant of dual-pivot quicksort that is not stable. JavaScript's `Array.prototype.sort` has been required to be stable since the ECMAScript 2019 spec, but older engines may differ.

**Practice:**
- Implement the top-K largest elements problem using a min-heap of size K. Verify the complexity by measuring or reasoning through the steps. Then implement it by sorting and compare the code complexity and running time on a large input.
- Take a problem you have previously solved with a nested loop — finding duplicate values, checking for overlapping ranges, finding the closest pair of numbers — and solve it again using sort-first. Write down the before and after complexity.
- Implement k-way merge of k sorted arrays using a min-heap. The heap should hold `(value, array_index, element_index)` triples so you know which array to pull the next element from after each extraction.

**Bridge to Rung 7 — Graphs and Traversal:**
At Rung 7 you will meet Dijkstra's algorithm, which finds the shortest weighted path between nodes in a graph. The core of Dijkstra is a priority queue: you always process the unvisited node with the smallest known distance so far. That priority queue is backed by a min-heap. Everything you learned in this lesson — O(log n) insert/extract, always get the next minimum cheaply — is exactly what makes Dijkstra's algorithm efficient. When you hit Rung 7, the heap will feel familiar; what will be new is the graph structure it operates over and the way edge relaxation updates priorities dynamically.
