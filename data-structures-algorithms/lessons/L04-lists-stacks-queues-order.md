# Lesson 4 — Lists, Stacks, and Queues: Order Matters

> **The structure is the storage; the discipline is the rule about which end you use**: once you know where items enter and leave, the right structure picks itself.

**Tier:** Novice  ·  **Lesson handle:** An ad-hoc list-manipulation problem re-expressed as an explicit stack or queue, with the backing structure (dynamic array vs linked list) chosen to make the two key operations cheapest.

---

## Intuition

Picture two scenes from a single busy Saturday morning.

**Scene one: the plate stack in your kitchen.** You washed dishes last night and stacked them on the drying rack, largest on the bottom, smallest on top. This morning you need a plate. You don't dig through the stack looking for a specific one — you grab from the top. The last plate you set down is the first one you pick up. If you add three more plates before breakfast, they go on top too, and you'll still always reach for whichever is highest. The stack has a personality: it is relentlessly present-tense. It cares only about the most recent arrival.

**Scene two: the line at your neighborhood bakery.** People queue at the door, and the counter serves them in the order they arrived. The person who has been waiting longest goes first. Nobody cuts in at the front. If a new customer walks in, they join the back. The line has a completely different personality: it is patient and fair. It rewards arrival time. It has memory all the way to the beginning.

These two scenes are not just useful pictures. They are the two fundamental disciplines for sequencing work, and they appear everywhere in software: in the call stack inside your own program, in the print spooler on your network printer, in the browser history you navigate with the back button, in the order requests are served by a web server. Before you can pick the right data structure, you have to identify which discipline a problem secretly demands.

That identification is what this lesson trains.

---

## What's actually happening

### The two backing stores: dynamic array and linked list

Everything else in this lesson layers on top of one question: where does the raw storage come from? There are two practical answers.

#### Dynamic array

A dynamic array is an array that can grow. Underneath it is a contiguous block of memory — a single unbroken run of slots, like a row of numbered lockers. Because the lockers are numbered and adjacent, jumping to any one of them takes exactly one step regardless of how many lockers there are. That is the indexing superpower: `array[42]` is computed directly from the base address plus an offset, with no searching required.

The complication is that a fixed block of memory cannot grow. When you fill the last slot, the dynamic array performs a resize: it allocates a new, larger block — typically twice the current size — copies every existing element into it, and then frees the old block. That resize is expensive in proportion to how many elements there are. Copying a thousand elements takes a thousand steps.

Here is the trick that makes dynamic arrays practical anyway: because the array doubles each time it resizes, resizes happen less and less frequently as the array grows. An array that resizes at sizes 1, 2, 4, 8, 16, 32… has already done a total of 1 + 2 + 4 + 8 + 16 + 32 = 63 copy operations to hold 32 elements. If you spread those 63 steps across the 32 appends that triggered them, you get roughly 2 copy steps per append on average. That average stays bounded even as the array grows to any size. The technical name for this is amortized constant time: the occasional spike is real, but it averages out to O(1) per append across a sequence of operations.

The weaknesses of a dynamic array are equally concrete. Inserting in the middle means shifting every element to the right of the insertion point one slot over to make room. If you insert at position 0 — the front — you shift every single element. That is O(n) work. Deleting from the front has the same problem in reverse. If your application frequently adds or removes items at the front, a dynamic array punishes you with a linear cost on every such operation.

#### Linked list

A linked list gives up contiguity to gain flexibility at the ends. Instead of one block, it is a chain of individual nodes scattered anywhere in memory. Each node holds its value and a pointer to the next node. To reach the fifth element, you start at the first node, follow its pointer to the second, follow that to the third, and so on. There is no shortcut; you cannot compute the address of the fifth node from the address of the first. Indexing a linked list is O(n).

Where linked lists shine is at the ends. To prepend — add to the front — you allocate one new node and update two pointers: the new node points to the old head, and the head reference is updated to the new node. Two pointer updates, regardless of how long the list is. O(1). To append to the back, you do the same if you keep a tail pointer. To remove the head, you advance the head reference forward one node and free the old head. Again O(1).

There is a hidden cost that Big-O does not capture: cache locality. When the CPU reads a dynamic array, it loads a contiguous block of memory into its fast cache in one shot. Subsequent reads of nearby elements are nearly free because the data is already sitting in the cache. A linked list's nodes are allocated independently and may be scattered across memory. Every pointer follow is potentially a cache miss — a trip out to slower memory. For workloads that traverse the whole list frequently, this scattered-node penalty can make a linked list measurably slower than a dynamic array even when the Big-O is identical, because cache misses are a real cost that asymptotic notation ignores.

#### Comparing the two: a spectrum, not a binary

Do not think of this as "dynamic array = good, linked list = bad" or vice versa. Think of it as a spectrum of tradeoffs keyed to access pattern:

| Operation | Dynamic array | Linked list |
|---|---|---|
| Index by position | O(1) | O(n) |
| Append to back | O(1) amortized | O(1) with tail pointer |
| Prepend to front | O(n) — shift all | O(1) |
| Insert in middle | O(n) — shift | O(1) at the node, O(n) to find it |
| Remove from front | O(n) — shift all | O(1) |
| Cache locality | Excellent | Poor |
| Memory overhead | Low | Per-node pointer overhead |

The pattern to internalize: if your operations cluster at one end (append only, or pop from back only), a dynamic array is almost always the right choice, and its cache advantage usually wins. If your operations cluster at both ends — frequent additions and removals from the front AND back — a linked list or a structure built from one (like a deque) starts to look attractive. If you ever need to access elements by position in the middle of the collection, a linked list is the wrong tool entirely.

### The amortized doubling trick in depth

It is worth sitting with the doubling argument a bit longer because "amortized O(1)" is one of those phrases that sounds like it means something magical when it is actually just arithmetic.

Suppose you append N items to an empty dynamic array that doubles when full. The resize operations happen at sizes 1, 2, 4, 8, ..., up to N (assuming N is a power of two for simplicity). Each resize copies all current elements. The total work done in resizes is:

1 + 2 + 4 + 8 + ... + N/2 + N

This is a geometric series. Its sum is less than 2N. So across N appends, the total resize work is at most 2N steps. Divide that by N appends, and the average resize cost per append is at most 2 — a constant. The per-append cost is O(1) amortized.

What this means in practice: most appends cost one step (write the value into the next slot, increment the size counter). Occasionally — roughly when the array size is a power of two — an append costs O(n) for the resize. That spike is real and visible in a profiler. If your system has hard latency requirements — say, every operation must complete in under a millisecond — a resize spike might violate that promise. In those situations, you either pre-allocate the array to its expected maximum size (eliminating resizes entirely) or you use a linked list or a deque where every operation is strictly O(1), giving up average throughput for consistency.

This is a recurring theme in data structure choice: amortized cost is the right metric for throughput, worst-case cost is the right metric for latency. Knowing which one your problem cares about changes the answer.

### Stack: the LIFO discipline

A stack is not a specific data structure in the physical sense. It is a discipline — a set of rules about which end of a sequence you interact with. The rules are:

- **Push**: add an item to the top.
- **Pop**: remove and return the item at the top.
- **Peek**: read the item at the top without removing it.

That is all. The constraint is that you never touch anything except the top. This is LIFO: Last In, First Out. The most recently pushed item is the first one popped.

Because all operations happen at one end, and a dynamic array has O(1) operations at its back, a dynamic array is the natural backing store for a stack. Push = append to back. Pop = remove from back. No shifting, no pointer following, excellent cache locality for sequential pushes.

Where does this LIFO discipline appear in software?

**The call stack.** When your program calls a function, the runtime pushes a frame containing local variables and the return address onto the call stack. When the function returns, that frame is popped. The function that was called most recently is always the one being executed — pure LIFO. When you see a stack trace after an exception, you are reading the call stack top to bottom: the most recently called function at the top, the original entry point at the bottom.

**Undo history.** When a text editor records undo operations, it pushes each action onto a stack. Hitting undo pops the most recent action and reverses it. You cannot undo the action from three edits ago without undoing the two actions on top of it first. The stack enforces the temporal ordering that makes undo feel natural.

**Bracket matching and parsing.** Given a string like `({[]})`, is it balanced? Walk left to right: when you see an opening bracket, push it. When you see a closing bracket, pop the stack and check whether it matches. If the stack is empty at the end and every pop matched, the string is balanced. This works because nested structures are LIFO by nature — the innermost opening bracket must be closed first, which is exactly what a stack enforces.

**Depth-first search (DFS).** When traversing a tree or graph depth-first, you explore as far as possible down one path before backtracking. The "path so far" is a stack: push a node when you visit it, pop when you backtrack. Recursive DFS uses the call stack implicitly; iterative DFS manages an explicit stack. (You will see this again in Rung 7 when graphs are the main subject.)

The recognition pattern: if a problem says "process the most recent item first," or "the last thing that happened must be undone first," or "check that this nesting closes in the right order" — it is a stack problem.

```python
history = []           # stack backed by a dynamic array
history.append(edit)   # push — O(1) amortized
last = history.pop()   # pop — undo the most recent edit, O(1)
```
*A plain list used with `append`/`pop` at the back is the idiomatic stack — no dedicated class needed.*

### Queue: the FIFO discipline

A queue imposes the opposite discipline: First In, First Out. Items leave in the order they arrived. The rules:

- **Enqueue**: add an item to the back.
- **Dequeue**: remove and return the item from the front.
- **Peek**: read the item at the front without removing it.

Queues are the fairness structure. No item jumps the line. Everything is served in arrival order.

Backing a queue on a dynamic array naively creates a problem: dequeue removes from the front, which requires shifting every remaining element one position to the left — O(n) per dequeue. If you process a million-item queue this way, you do roughly half a trillion shift operations total. This is the most common and costly misuse of dynamic arrays, and it gets its own pitfall section below.

The right physical backing for a queue is either a linked list (O(1) prepend and remove-head, at the cost of cache locality and per-node overhead) or a ring buffer (a fixed-size circular array where head and tail pointers wrap around, achieving O(1) for both ends without shifting). Many standard library deque implementations use a segmented approach — chunks of arrays linked together — to get good cache behavior at both ends without the ring buffer's fixed-size constraint.

Where does FIFO discipline appear in software?

**Print spooler.** When multiple users send documents to a shared printer, jobs are queued in arrival order. The printer serves the first job submitted first. No priority, just fairness.

**Request scheduling.** A web server receiving simultaneous requests often processes them in a queue — the first request received is the first to be handled. This prevents any single request from waiting indefinitely while later arrivals are processed.

**Breadth-first search (BFS).** When exploring a graph layer by layer — all nodes one hop away before any two hops away — you use a queue. Enqueue the starting node. Dequeue a node, process it, enqueue its unvisited neighbors. The queue ensures you finish every node at distance k before touching any node at distance k+1. This is why BFS finds the shortest unweighted path: it exhausts all shorter possibilities before considering longer ones. (Again, Rung 7 will develop this fully.)

**Event streams and message queues.** In distributed systems, producers publish events into a queue and consumers read them out in order. The queue decouples the production rate from the consumption rate and guarantees that messages are processed in the order they arrived.

The recognition pattern: if a problem says "process items in the order they arrived," or "serve the oldest waiting item next," or "explore all possibilities at the current distance before going further" — it is a queue problem.

```python
from collections import deque
jobs = deque()             # queue — O(1) at both ends, unlike a plain list
jobs.append(job)           # enqueue at the back
next_job = jobs.popleft()  # dequeue from the front, O(1)
```
*`deque` avoids the O(n) front-shift a plain list pays for `pop(0)`.*

### Structure vs discipline: separating the two ideas

This is a distinction that trips up many developers: the discipline (stack or queue) is not the same thing as the physical backing structure (dynamic array or linked list). A stack is a contract about access. A dynamic array is a block of memory with indexing. You can implement a stack with a dynamic array, or with a linked list, or with a ring buffer. You can implement a queue with a linked list, or a ring buffer, or a deque. The discipline specifies which operations are legal and what ordering guarantee they provide. The backing structure determines the actual cost of those operations.

This matters because the discipline is what a problem demands, and the backing structure is what you choose to satisfy that demand efficiently. Getting confused between the two leads to bugs (implementing the wrong discipline) or performance problems (using a backing structure that makes the discipline's key operations expensive).

A deque (double-ended queue) is a structure that supports O(1) push and pop at both ends. It can play the role of either a stack or a queue — or both simultaneously. When you want to implement a queue efficiently in a language whose standard library gives you a deque, use it; don't use a plain dynamic array and pay O(n) for every dequeue.

---

## The workflow (copy this)

Use this sequence whenever you face a list-manipulation or sequencing problem:

**Step 1: Identify the operations.**
Write down, explicitly, what your problem does to its collection:
- Where do items enter? (front, back, middle, by priority?)
- Where do items leave? (front, back, middle, by index?)
- Do you ever need to access items by position without removing them?

**Step 2: Name the discipline.**
- Items always leave from the same end they entered, and you process the most recent first → **Stack (LIFO)**
- Items leave from the opposite end they entered, processed in arrival order → **Queue (FIFO)**
- Neither, or you need random access → plain list; re-examine whether you've correctly identified the problem shape

**Step 3: Choose the backing structure.**
- Stack: dynamic array (append/pop at back, both O(1) amortized, good cache) — use this by default
- Queue: linked list or deque (O(1) at both ends) — never use a plain dynamic array as a front-removing queue
- Need O(1) at both ends for any reason: deque
- Need indexing into the middle: dynamic array (accepting that middle insert/delete is O(n))

**Step 4: Verify against worst-case and latency requirements.**
- Is there a hard latency bound that an amortized-O(1) resize spike might violate? If yes, pre-allocate or use a linked list.
- What is the maximum expected size? If bounded, a ring buffer or pre-allocated array eliminates resize entirely.

**Step 5: Write the restatement.**
Restate your problem in one sentence using the discipline name and the backing structure: "This problem is a stack backed by a dynamic array: items are pushed when encountered and popped when their matching close bracket is found." (See artifact section below.)

---

## Produce the artifact

The deliverable for this lesson is a short written restatement of a list-manipulation problem using the discipline + backing-structure framework. Here is a template:

```
PROBLEM RESTATEMENT — DISCIPLINE + BACKING STRUCTURE

Original problem:
  [One sentence describing what the problem asks you to do with a sequence of items.]

Operations identified:
  - Items enter at: [front / back / middle / by condition]
  - Items leave at: [front / back / middle / by condition]
  - Access by position required: [yes / no]

Discipline:
  [Stack (LIFO) / Queue (FIFO) / Plain list]

Reason:
  [One sentence explaining why: what property of the problem maps onto this discipline.]

Backing structure chosen:
  [Dynamic array / Linked list / Deque / Ring buffer]

Reason:
  [One sentence: which operations must be O(1), and why this structure delivers them.]

Amortized vs worst-case concern:
  [None / Pre-allocate because [reason] / Use linked list because hard latency bound]

Restatement sentence:
  "This is a [discipline] backed by a [structure]. Items are [pushed/enqueued] when
   [condition], and [popped/dequeued] when [condition]."
```

**Worked example — bracket matching:**

```
PROBLEM RESTATEMENT — DISCIPLINE + BACKING STRUCTURE

Original problem:
  Given a string of characters, determine whether every opening bracket
  has a matching closing bracket in the correct nested order.

Operations identified:
  - Items enter at: back (top of stack)
  - Items leave at: back (top of stack)
  - Access by position required: no

Discipline:
  Stack (LIFO)

Reason:
  The innermost opening bracket must be matched first — the most recently
  seen unmatched opener must close before any earlier ones can close.
  That is LIFO ordering.

Backing structure chosen:
  Dynamic array

Reason:
  All operations are at one end (push and pop at the back), both O(1)
  amortized on a dynamic array; contiguous memory gives good cache
  performance for sequential character processing.

Amortized vs worst-case concern:
  None — the input string length bounds the stack size; no resize spike
  can occur beyond what the input itself requires.

Restatement sentence:
  "This is a stack backed by a dynamic array. Opening brackets are pushed
   when encountered; a closing bracket triggers a pop and a match check."
```

**Worked example — print job scheduler:**

```
PROBLEM RESTATEMENT — DISCIPLINE + BACKING STRUCTURE

Original problem:
  Jobs are submitted to a shared printer by multiple users; serve them in
  the order submitted, one at a time.

Operations identified:
  - Items enter at: back
  - Items leave at: front
  - Access by position required: no

Discipline:
  Queue (FIFO)

Reason:
  Fairness requires that the earliest-submitted job prints first; arrival
  order must be preserved, which is FIFO.

Backing structure chosen:
  Linked list (or deque)

Reason:
  Enqueue at back and dequeue from front must both be O(1). A plain
  dynamic array makes front removal O(n); a linked list with head and
  tail pointers makes both ends O(1).

Amortized vs worst-case concern:
  None for the discipline's key operations; per-node allocation overhead
  is acceptable given that job submission is not a tight inner loop.

Restatement sentence:
  "This is a queue backed by a linked list. Jobs are enqueued when
   submitted and dequeued when the printer becomes available."
```

---

## Pitfalls

**Pitfall 1: Using a dynamic array as a front-removing queue.**
The tell: you process items "in order" and your code does something like `array.shift()`, `array.pop(0)`, or `array.remove(0)` in a loop.
Fix: recognize this as FIFO, switch to a deque or a queue from your language's standard library. Every front-removal on a dynamic array shifts all remaining elements — O(n) per dequeue — turning a loop over n items into O(n²) total work. At small scales this is invisible. At ten thousand items it becomes noticeable. At a million items it is catastrophic.

**Pitfall 2: Reaching for a linked list because "it has O(1) insert" without asking whether you need indexing.**
The tell: someone recommends a linked list for a collection that frequently inserts in the middle, but the code also does things like `list[i]` or iterates to find elements by position.
Fix: middle insertion in a linked list is O(1) only at the node — you still have to traverse to find that node, which is O(n). If you need to find-then-insert, the traversal cost dominates. More importantly, if you need to access elements by position, a linked list is the wrong structure entirely. The O(1) insert claim is not wrong, but it only holds if you already have a pointer to the correct node. Benchmark before replacing a dynamic array with a linked list on the basis of theoretical insert costs.

**Pitfall 3: Ignoring cache effects when choosing a linked list for "better asymptotic performance."**
The tell: a linked list is chosen over a dynamic array because some operation is O(n) on an array but O(1) on a list, yet profiling shows the list is slower in practice.
Fix: remember that Big-O suppresses constant factors and cache costs. A linked list's nodes are individually allocated and may be scattered across memory. Each pointer dereference can cause a cache miss. For small collections, or for workloads that traverse the list repeatedly, the cache miss overhead can make a linked list two to five times slower than an array despite having "better" asymptotic complexity. Measure. The asymptote matters most at large n and when traversal is infrequent.

**Pitfall 4: Growing a dynamic array in a tight loop without reserving capacity.**
The tell: you know roughly how many items you will insert, but you start with an empty array and append one by one, triggering multiple resize operations when a single pre-allocation would have avoided all of them.
Fix: most dynamic array implementations provide a `reserve` or `capacity` hint. If you know you will append N items, call `reserve(N)` before the loop. This allocates the backing store once, eliminating all resize spikes and their associated copy work. This is not a micro-optimization — it reduces total copy work from O(n log n) to O(n) and eliminates GC pressure from intermediate arrays.

**Pitfall 5: Conflating the discipline with a specific class in the standard library.**
The tell: a developer writes "I need a stack, so I'll import Stack" and then discovers the language's Stack class has inconvenient performance characteristics or is not generic enough for the problem, and they give up on the discipline.
Fix: remember that the discipline is the abstraction, and the backing structure is the implementation. In most languages, the idiomatic way to implement a stack is not a dedicated `Stack` class but a plain list/array type used with push and pop. The discipline is enforced by how you use the structure, not by the class name. Similarly, a queue discipline is often best served by `collections.deque` in Python, `ArrayDeque` in Java, or similar, not necessarily a class named `Queue`. Know your standard library's actual performance characteristics, not just the class names.

**Pitfall 6: Missing the hidden stack or queue because the problem is described in domain terms.**
The tell: a problem description talks about "processing events in order" or "unwinding nested configurations" without using the words stack or queue, and you reach for a generic list without naming the discipline.
Fix: translate domain language into access pattern language before choosing a structure. "Unwinding nested configurations" = LIFO = stack. "Processing events in order" = FIFO = queue. "The most recent change is undone first" = LIFO = stack. "The request that has been waiting longest is served next" = FIFO = queue. Naming the discipline explicitly before writing code forces you to confront whether your data structure choice matches the problem's actual requirements.

---

## Terms used

- **Dynamic array**: A resizable array that maintains contiguous memory and supports O(1) indexing and O(1) amortized append by doubling its backing store when full.
- **Linked list**: A chain of individually allocated nodes each holding a value and a pointer to the next node; supports O(1) operations at the ends but O(n) indexing and poor cache locality.
- **Node**: A single element in a linked list or tree, holding a value and one or more pointers to other nodes.
- **Pointer**: A reference from one node to another; following a pointer is what you do instead of computing an index offset, at the cost of potential cache misses.
- **Cache locality**: How close together in memory the data you access actually lives. Contiguous arrays have excellent cache locality; scattered linked list nodes have poor cache locality. Poor locality means more cache misses and slower traversal in practice.
- **Amortized**: An average cost spread across a sequence of operations. An occasional expensive step (like an array resize) is divided across all the cheap operations that preceded it, giving an average that is bounded by a constant even though individual operations vary.
- **Stack**: A LIFO structure where items are added and removed from the same end (the top). Operations: push (add to top), pop (remove from top), peek (read top without removing).
- **Queue**: A FIFO structure where items are added to the back and removed from the front. Operations: enqueue (add to back), dequeue (remove from front), peek (read front without removing).
- **LIFO (last-in, first-out)**: The ordering discipline of a stack. The most recently added item is the first one removed.
- **FIFO (first-in, first-out)**: The ordering discipline of a queue. The item that has waited longest is the first one removed.
- **Enqueue**: Adding an item to the back of a queue.
- **Dequeue**: Removing an item from the front of a queue.
- **Push**: Adding an item to the top of a stack.
- **Pop**: Removing the top item from a stack and returning it.
- **Deque**: A double-ended queue that supports O(1) push and pop at both ends. Can function as either a stack or a queue, or both simultaneously. The right backing structure when you need O(1) operations at both ends.

---

## Going deeper

**Read:**
- Look up your language's standard library documentation for its deque implementation (Python's `collections.deque`, Java's `ArrayDeque`, C++'s `std::deque`). Note specifically which operations are O(1) and which are not, and compare to the plain dynamic array (`list`, `ArrayList`, `std::vector`). The difference in front-removal cost is the lesson of this rung made concrete.
- Read about ring buffers (also called circular buffers). They are a fixed-capacity implementation of a queue that achieves strict O(1) for both enqueue and dequeue — no amortized caveats, no shifting. Understanding the ring buffer cements the idea that the same discipline can have multiple physical implementations with different tradeoff profiles.

**Practice:**
Find three short code snippets in any codebase (open source projects are good for this) and apply the restatement template to each one:

1. Find a snippet where a list is processed and items are removed from the front in a loop. Is it using a dynamic array? What is the actual cost? How would you restate it as a queue, and what would you change?
2. Find a recursive function. Identify the implicit stack: what is being pushed onto the call stack at each recursive call, and what happens when the base case is reached? Write out the call stack state for a small input.
3. Find a snippet that iterates over items and needs to "remember" something about a previous item to handle the current one. Is that memory LIFO or FIFO? Could it be explicitly named as a stack or queue?

**Bridge to Rung 5 — Trees:**
When you reach the lesson on trees, the stack/queue distinction will reappear immediately, and it will matter more than it does here. Trees are traversed either breadth-first or depth-first. Breadth-first traversal visits every node at depth k before any node at depth k+1 — and it does this using a queue. Depth-first traversal plunges down one branch as far as possible before backtracking — and it does this using a stack (or equivalently, recursion, which uses the call stack). The choice between BFS and DFS is therefore the choice between a queue discipline and a stack discipline applied to a hierarchical structure. The pattern you have learned here — identify the ordering requirement, name the discipline, choose the backing structure — applies without modification. Rung 5 will extend it to logarithmic search, balanced trees, and the structures that power database indexes, but the foundation is the two scenes from the bakery and the drying rack.
