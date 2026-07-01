# Arrays, Memory, and the Cost of a Step

> **The physical foundation**: memory is a wall of numbered slots; a data structure is how you arrange your mail across them; and 'fast' is nothing more than a count of steps the machine takes.

**Tier:** Beginner  ·  **Lesson handle:** An annotated function — each line marked with how many times it runs for n items (once / n / n×n), plus one sentence naming the dominant line and why indexing never counts as more than one step.

---

## Intuition

Picture the largest post office you have ever imagined. The back wall stretches in both directions far beyond what you can see. Every slot in that wall is numbered, consecutively, from zero upward — slot 0, slot 1, slot 2, on into the millions and billions. Each slot holds exactly one small piece of information. That is your computer's memory. Not a metaphor for it. That is, at the level that matters for this lesson, exactly what it is: a vast, flat, numbered row of boxes.

Now imagine you are a mail clerk. You have a pile of letters to manage — maybe they are customer orders, maybe they are quiz scores, maybe they are positions of enemy ships on a radar screen. You have two problems. First, where do you put the letters? You could scatter them randomly, one in slot 4, one in slot 4,019, one in slot 847,302. Or you could pack them together: letters 0 through 99 go in slots 1,000 through 1,099, side by side, no gaps. Second, once they are stored, what route do you walk to fetch or refile them?

The answer to the first question — the discipline of arrangement — is a **data structure**. The answer to the second question — the route you walk — is an **algorithm**. Every data structure and algorithm question you will ever face is, at its root, a question about those two things: how did you arrange the mail, and what route are you walking?

The insight of this lesson is deceptively simple: the quality of a data structure is measured by how many steps the clerk must walk. Not seconds, not megabytes of code — steps. A fast data structure is one that requires few steps for the operations you care about most. A slow one forces the clerk to trudge through corridor after corridor to accomplish what should be a simple retrieval.

The array, which is the most fundamental data structure in computing, exploits the numbered-slot property of memory in a particularly clever way. When you pack your letters into consecutive slots with no gaps, the clerk can compute where any letter is with arithmetic alone — no searching required. That single insight, so obvious it almost feels like cheating, is the reason arrays sit at the foundation of almost every other data structure you will encounter.

---

## What's Actually Happening

### Contiguous memory and address arithmetic

When a program creates an array of, say, one hundred integers, it asks the operating system for one unbroken stretch of memory large enough to hold all one hundred items back to back. "Contiguous" is the word — stored in one unbroken run of slots, as though you claimed slots 1,000 through 1,099 all at once and refused to let anyone else park in those boxes.

Each integer in most languages takes a fixed, known number of bytes. Let's call it four bytes, which is typical for a 32-bit integer. The program knows three things:
- The address of the first element — call it `base`.
- The size of each element — call it `element_size`.
- The position you want — call it `i`.

Given those three numbers, the address of element `i` is always `base + i * element_size`. That is not a search. It is a single arithmetic expression. The machine evaluates it in a fixed number of processor instructions regardless of how large `i` is or how big the array is.

This is why `arr[5]` and `arr[5000]` cost the same. The machine is not looping through elements 0, 1, 2, 3, 4 to reach element 5. It jumps directly to the right address in one step. This is sometimes called **random access** — not "random" in the sense of chaotic, but in the sense of arbitrary: any element, accessed in the same constant time, regardless of position.

This is a profound and non-obvious fact. Beginners often imagine that `arr[99]` somehow requires more work than `arr[0]`, as if the machine has to count its way there. It does not. The index is an arithmetic input to an address calculation, not a loop counter.

### The spectrum from cheap to expensive: reading, writing, and growing

Not all operations on an array are equal. It helps to think about them on a spectrum from very cheap to surprisingly expensive.

**Reading by index** is at the cheapest end. One address calculation, one memory fetch. Doesn't matter where in the array. This is O(1) — constant — meaning it costs the same step count regardless of array size. If you know the index, you're done instantly.

**Appending at the end** is nearly as cheap, assuming space exists. You already know where the end is (it's `base + length * element_size`), so you compute the address and write. Also one step, as long as you aren't forced to resize.

**Inserting at the front or the middle** is where things get expensive. Imagine your row of post-office boxes is packed solid. You need to insert a new letter at position 0. Every letter currently in the array must physically slide one slot to the right to make room. The letter at slot 99 moves to slot 100. The letter at slot 98 moves to slot 99. On down the line, all the way to slot 0. That is one move per element currently in the array. For an array of a hundred items, that's a hundred moves. For an array of a million items, that's a million moves. The cost grows linearly with the size of the array.

This is not a language quirk or a library inefficiency. It is the physical consequence of contiguity. The elements must stay packed together, so inserting in the middle requires shifting everything else.

**Deleting from the front or middle** is symmetrical: after removing an element, everything after it must shift left to close the gap. Same linear cost.

**Growing beyond capacity** is a different kind of expense. Arrays are allocated with a fixed size. When you fill an array and need to add one more element, a new, larger block of memory must be allocated, and every element must be copied from the old block to the new one. This is an expensive one-time cost — copying n elements for an n-element array. Languages and runtimes that give you dynamic, resizable arrays (like Python's `list` or JavaScript's `Array`) handle this automatically, but the cost is still real. The way they manage it is clever — they double the allocated size each time, so resizes happen infrequently enough that the per-element cost averages out — but for a beginner it's most important to know the copy happened at all, because it is not free.

### Reading vs. writing: a subtle asymmetry

Reading an element (`x = arr[5]`) and writing one (`arr[5] = x`) both take a single step when you know the index. But writing carries an implication that reading does not: writing changes the data, which means the program's state changes. In most of the performance analysis you'll do early on, you can treat them as equivalent in cost. Later, when you get to concurrency and caching, the difference becomes meaningful — writes require more coordination — but at the foundational level, the cost model is the same: one address calculation, one memory operation.

### The counting reflex: how many times does this line run?

Here is the single most important mental habit you will build in this lesson. Given any loop, you must be able to answer the question: how many times does this line execute when the input has n items?

Consider a trivially simple function:

```python
def find_first(items, target):
    for i in range(len(items)):   # runs once per element
        if items[i] == target:    # runs once per element
            return i              # runs at most once
    return -1                     # runs at most once
```

Walk through it. `range(len(items))` produces one value per element. The loop body executes once for each of those values. So in the worst case (the target is not found), the comparison `items[i] == target` runs exactly `n` times, where `n` is the length of `items`. The `return i` inside the loop runs at most once. The `return -1` at the end runs at most once.

The dominant cost here is the loop body: it runs `n` times. Everything else runs once or a constant small number of times regardless of `n`. If `items` has a thousand elements, the loop runs roughly a thousand times. If it has a million elements, the loop runs roughly a million times.

Now look at a doubly-nested loop:

```python
def find_pair(items, target_sum):
    for i in range(len(items)):           # runs n times
        for j in range(len(items)):       # runs n times PER outer iteration
            if items[i] + items[j] == target_sum:  # runs n*n times total
                return (i, j)
    return None
```

The outer loop runs `n` times. For each of those `n` iterations, the inner loop runs `n` times. The comparison runs `n` times for each outer iteration, and there are `n` outer iterations, so the comparison runs `n * n = n²` times in the worst case.

This is the gap that matters most at the beginner level: **the difference between touching each item once (n) and touching each item for each other item (n×n)**. For a hundred items, that's 100 vs. 10,000 executions. For a thousand items, it's 1,000 vs. 1,000,000. The gap grows so fast that what takes a millisecond at n=100 might take ten seconds at n=1,000 if your algorithm is n×n. The pain you feel when an application "just gets slow" as data grows is almost always this gap — a line somewhere that runs not once per item, but once per pair.

We don't yet have a name for these cost categories. That's Rung 2's job. For now, the goal is just to build the habit of counting — to look at any loop and annotate it with "this runs n times" or "this runs n×n times" before anything else.

### The hidden cost of operations that look free

Some operations look like single steps but actually involve copying the entire array. Be suspicious of:

- **Slicing**: In Python, `items[2:7]` creates a brand new list containing copies of those five elements. It doesn't look like a loop, but it is equivalent to one.
- **Concatenation**: `[1, 2, 3] + [4, 5, 6]` builds a new list and copies all six elements into it. The `+` looks like arithmetic, but it's a copy.
- **Passing to certain functions**: Functions that claim to "return a sorted copy" or "return a reversed copy" are doing n work under the hood.

These hidden copies are exactly the kind of thing that will make an algorithm slower than you expect. The rule of thumb: any time a data structure is created or duplicated, ask yourself how many elements are involved and whether that copy is inside a loop.

---

## The Workflow (copy this)

Use this process any time you pick up an unfamiliar function and want to understand its cost.

**Step 1 — Read the function without worrying about cost.** Just understand what it does. What goes in? What comes out? What is it trying to accomplish?

**Step 2 — Identify every loop, nested loop, and list-building operation.** Circle or underline them. Pay attention to operations that look like single steps but are secretly loops (slicing, concatenation, built-in functions that operate on all elements).

**Step 3 — For each line, ask: "If the input has n items, how many times does this line run?"** Write the answer next to the line. Use these labels for now:
- `once` — runs exactly once regardless of n
- `n` — runs once per element (proportional to input size)
- `n×n` — runs once per pair (nested)

**Step 4 — Find the dominant line.** The dominant line is the one with the highest run count. Everything cheaper than that is irrelevant to the growth story.

**Step 5 — Write one sentence** naming the dominant line and explaining why it runs that many times.

**Step 6 — Ask the sanity check question:** Does any operation that looks like one step actually hide a copy of n elements? If so, revise your annotation.

---

## Produce the Artifact

Here is the template. Fill in the blanks for any function you annotate. The example is filled in for a simple linear search.

```
FUNCTION: find_first(items, target)
─────────────────────────────────────────────────────────────────────────
Line                                      | Run count  | Notes
──────────────────────────────────────────|────────────|─────────────────
def find_first(items, target):            | once       | setup
    for i in range(len(items)):           | n          | outer loop
        if items[i] == target:            | n          | runs each loop
            return i                      | once       | early exit
    return -1                             | once       | fallback
─────────────────────────────────────────────────────────────────────────
DOMINANT LINE: "if items[i] == target"
WHY DOMINANT: It sits inside the loop and runs once per element; no other
              line runs more times than n.
WHY INDEXING IS ONE STEP: items[i] computes base + i*element_size — a
              single address calculation — not a scan from the beginning.
─────────────────────────────────────────────────────────────────────────
```

Use this exact format as a blank template:

```
FUNCTION: ________(______)
─────────────────────────────────────────────────────────────────────────
Line                                      | Run count  | Notes
──────────────────────────────────────────|────────────|─────────────────
                                          |            |
                                          |            |
                                          |            |
                                          |            |
                                          |            |
─────────────────────────────────────────────────────────────────────────
DOMINANT LINE: "____________"
WHY DOMINANT: ____________________________________________________________
WHY INDEXING IS ONE STEP: _______________________________________________
─────────────────────────────────────────────────────────────────────────
```

Produce this artifact for at least three functions before moving to Rung 2. Your annotation is not done until you have explained the indexing column in your own words.

---

## Pitfalls

**Pitfall 1: Assuming index access loops internally**

The tell: you annotate `arr[i]` as "n steps" because you imagine the machine counting from the beginning each time.

Fix: Repeat the address arithmetic to yourself — `base + i * element_size`. This expression evaluates in a fixed number of processor instructions regardless of what `i` is or how large the array is. No loop occurs. Indexing is always one step. If you find yourself annotating an index access as anything other than "once," stop and reconsider.

**Pitfall 2: Assuming all array operations cost the same**

The tell: you write `list.insert(0, x)` inside a loop and are surprised when the function is slow for large inputs.

Fix: Distinguish between operations by where they operate. Appending to the end is cheap (one step). Inserting at the front or middle requires shifting all elements after the insertion point — a cost that scales with the number of elements. The physical act of shifting is a loop, even if your code doesn't show one.

**Pitfall 3: Confusing array length with loop count**

The tell: you annotate a loop over a 100-element array as "runs 100 times" and treat that as a constant rather than as a function of n.

Fix: Always express loop counts in terms of the input size, not a concrete number. "100" is not the right annotation — "n" is. The question is always: if the input were twice as big, how would the loop count change? If it would also double, write n. If it would quadruple, write n×n. Concrete numbers hide the growth story.

**Pitfall 4: Ignoring hidden copies from slicing and concatenation**

The tell: your function looks like it has only one loop, but it is actually far slower than expected because you slice or concatenate arrays inside that loop.

Fix: Any time a new list is constructed, ask how many elements are in it. If you slice an n-element array inside an n-iteration loop, you've introduced an n×n cost that doesn't show up as a visible nested loop. The annotation for `items[a:b]` inside a loop body is not "once" — it's "however many elements are in the slice, per iteration."

**Pitfall 5: Thinking "small input now means cost never matters"**

The tell: you test a function on a few sample items, it's fast, you ship it, and then it melts when real data arrives.

Fix: Always ask: "What if n were ten times larger? A thousand times larger?" A function that takes a millisecond at n=100 might take a minute at n=100,000 if it grows as n×n. The characteristic of n×n growth is that it feels fine until it suddenly doesn't. The cost isn't visible at small n, which is exactly why it surprises people. Build the habit of asking the growth question during design, not after performance incidents.

**Pitfall 6: Conflating the cost of building a structure with the cost of using it**

The tell: you know that looking up an element in an array by index is fast, so you assume the whole function is fast — not noticing that constructing the array involved copying n elements from somewhere.

Fix: Cost is not just about the operation you're analyzing in isolation. If the array had to be built first, ask how it was built. A result that arrives "ready" to you may have cost n steps to prepare upstream. Annotate the entire call, not just the part you wrote.

---

## Terms Used

- **Memory** — the row of numbered slots where a program's data lives; every variable and data structure ultimately occupies some contiguous region of this wall of slots.

- **Address** — the numbered location of a slot in memory; computing one directly is what lets an array jump to any element in a single step.

- **Contiguous** — stored in one unbroken run of memory, as array elements are; contiguity is what makes address arithmetic possible and index access constant-time.

- **Array** — a contiguous block of memory holding elements reachable by index in one step; the most fundamental data structure, and the one whose performance characteristics all others are compared against.

- **Index** — the numeric position used to reach an array element in one step; the input to the address arithmetic `base + index * element_size`.

- **Element** — a single item stored in a structure such as an array; what occupies each numbered slot in the array's region of memory.

- **Dynamic array** — a resizable array that appends in amortized constant time by occasionally doubling its backing store; Python's `list` and JavaScript's `Array` are dynamic arrays, which is why they can grow — but the resizing copy still happens.

- **Loop** — a repeated block of code; its run count as input grows determines the dominant cost of a function; the primary object you annotate when measuring algorithm cost.

- **Dominant cost** — the operation whose total run count (across all iterations) is highest; everything cheaper is irrelevant to the growth story because the dominant term swamps the others as n gets large.

- **Constant time** (as a concept, before the formal O(1) label) — cost that does not grow with input size; indexing into an array is constant-time because the address arithmetic takes the same number of steps whether the array has ten or ten million elements.

---

## Going Deeper

**Read:** Look up how stack memory and heap memory differ in how arrays are allocated. You don't need the full story yet — just understand that "allocating a block of memory" is a real operation, not magic, and that the operating system tracks which slots are in use.

**Practice:** Take three functions from code you have written or read. Apply the workflow above to each. For each one, fill out the full artifact: annotate every line with a run count, name the dominant line, and explain in one sentence why indexing is constant. If any of your functions contain hidden copies you hadn't noticed before, mark them.

**Pressure-test the indexing claim:** Write a loop that reads elements from an array in both forward order (`arr[0]`, `arr[1]`, ...) and arbitrary order (`arr[99]`, `arr[4]`, `arr[51]`, ...). Time both on a large array. They should be essentially the same speed. If you see a difference, it's coming from something other than the index calculation itself (memory caching effects, for example — which is a layer above what we've discussed here).

**Bridge to Rung 2:** You now know how to count how many times each line runs, and you can see the difference between "touches every element once" and "touches every pair." Rung 2 gives those count patterns their formal names — the Big-O complexity classes — and teaches you to read that growth as a sentence: "O(n) means if the input doubles, the work doubles." You already understand the substance; Rung 2 gives you the vocabulary to say it precisely and to recognize which class a run-count annotation belongs to without having to re-derive it each time.
