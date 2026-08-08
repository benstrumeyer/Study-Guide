# Pattern Recognition — Two Pointers, Sliding Windows, Tries

> **The shape of the loop is the answer**: before picking a data structure, name the movement pattern your data invites — then the O(n²) nested loop collapses on its own.

**Tier:** Advanced  ·  **Lesson handle:** A nested-loop-over-a-sequence problem collapsed to a single pass using two pointers, a sliding window, or a prefix-sum precompute, with the invariant written in one sentence and before/after complexity stated.

---

## Intuition

Imagine two librarians standing at opposite ends of a very long shelf of books sorted by publication year. A reader walks up and asks: "Is there any pair of books whose combined page counts add up to exactly 900?" The naive approach would be for one librarian to pick up every book and carry it the entire length of the shelf, checking it against every other book. That is O(n²): n books, n checks per book, the whole shelf traversed n times over.

But the sorted order gives you a gift. The first librarian starts at the leftmost book (thinnest), the second starts at the rightmost (thickest). They call out their combined count. If it is too small, the left librarian steps one position right — the only move that can increase the sum. If it is too large, the right librarian steps one position left — the only move that can decrease it. They walk toward each other until they either find the match or meet in the middle. The shelf is traversed once. O(n). The key insight is that the sorted order creates an invariant: moving the left pointer right can only increase the sum, and moving the right pointer left can only decrease it. Because of that invariant, neither pointer ever needs to rewind. The two pointers converge.

Now picture a different scene: a window blind on a long glass wall, the kind you roll sideways. It covers exactly a portion of the wall at any moment. Behind the glass, items are displayed in a row. You want to know: "What is the largest number of red items visible through the window at any one time?" The brute-force approach re-counts every window position from scratch. The sliding window insight is that when you move the shade one position right, exactly one item enters from the right and one leaves from the left. You do not re-count the whole window — you add the new arrival and subtract the departure. A running summary, updated cheaply at the edges, replaces the full recount. The window slides; it never resets.

These two analogies — converging walkers on a sorted shelf, a shade sliding along a wall — capture the entire family of patterns this lesson is about. The trie we will meet later is a different shape: instead of traversing positions, it traverses characters, walking down a shared prefix so that comparing a thousand strings that all start with "pre" costs almost nothing for that shared part. All three patterns share the same philosophical move: find the structure the data already has, name the invariant that structure provides, and ride it to avoid redundant work.

---

## What's actually happening

### Two pointers: converging from both ends

The converging two-pointer pattern applies when you have a sequence — almost always sorted, or sortable — and you are searching for a pair (or tuple) satisfying some condition. You place one pointer at the start and one at the end, then advance them inward based on whether your current result is too small or too large.

The correctness argument rests entirely on the invariant. Write it out before you code. For the pair-sum problem on a sorted array, the invariant is: "At all times, any valid pair must have both its elements between left and right, inclusive." When the current sum is too small, you know no pairing with the current left element can ever produce the target (since the right element is already the maximum available), so you can safely discard the left element by advancing left. When the sum is too large, the symmetric argument discards the right element. Neither pointer ever needs to go backward because the invariant tells you what has already been conclusively ruled out.

```python
def has_pair_with_sum(nums, target):  # nums sorted ascending
    left, right = 0, len(nums) - 1
    while left < right:
        total = nums[left] + nums[right]
        if total == target:
            return True
        elif total < target:
            left += 1   # only move that can increase the sum
        else:
            right -= 1  # only move that can decrease it
    return False
```

The palindrome check is the simplest illustration: place left at index 0, right at the last index, and walk inward while characters match. The invariant is: "All characters outside [left, right] already match their mirror." If any character pair fails, the string is not a palindrome; you do not need to check further.

A common variant is the chasing two-pointer, also called the fast-and-slow or tortoise-and-hare pattern. Here both pointers start at the same end and move in the same direction, but at different speeds or triggered by different conditions. This is the classic cycle-detection technique in a linked list: one pointer advances one step at a time, the other two steps at a time. If a cycle exists, the fast pointer eventually laps the slow one and they meet. If no cycle exists, the fast pointer reaches the end. The invariant is about distance: the fast pointer is always ahead by a number of steps that increases by one each iteration, so if there is a loop, that gap eventually wraps around. The key property is that you never restart from the beginning.

A third variant is the same-direction sliding pointer used to skip duplicates in a sorted array or to select elements into a "keep" region. One pointer marks the write position; the other scans forward. The invariant: "Everything before the write pointer is already deduplicated."

The unifying principle across all two-pointer variations is the same: an invariant about the state at the current pointer positions makes it safe to advance one pointer without reconsidering what came before. Without that invariant — without sorted order, or a cycle property, or a duplication boundary — two pointers give you nothing. This is the mistake beginners make: applying two pointers to an unsorted array because the problem "looks like a pair search," then getting wrong answers.

### Sliding window: a running summary over a moving range

The sliding window is the right pattern when the problem asks about a contiguous subarray or substring and the answer can be updated incrementally as the window edges move.

The mechanics: maintain a left edge and a right edge, both starting at index 0. The right edge expands (increments) in the outer loop, one step at a time, adding each new element to your running summary. Whenever the window violates a condition — it is too long, its sum exceeds a budget, it contains a disqualifying character — you advance the left edge, removing elements from the summary, until the condition is restored. The right edge never moves backward. The left edge never moves backward. The total number of pointer movements is at most 2n, so the whole algorithm is O(n).

The running summary is what you maintain inside the window. It might be a simple integer (the running sum, or the count of a particular element), or it might be a hash map counting the frequency of each character in the current window. The pattern and the structure compose: the sliding window is the movement strategy; the hash map (or integer, or set) is the bookkeeping structure inside. They are not alternatives — they work together.

The "longest substring without repeating characters" problem is the canonical example. The right edge advances and adds each character to a frequency map. Whenever a character's count in the map reaches 2, the window contains a repeat: advance the left edge, decrementing each departing character's count, until the repeat is gone. At every position you record the current window length. You never examine any pair of indices twice. The complexity is O(n) rather than the O(n²) of checking every substring.

```python
def longest_unique_substring(s):
    last_seen, left, best = {}, 0, 0
    for right, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1   # shrink past the earlier occurrence
        last_seen[ch] = right
        best = max(best, right - left + 1)
    return best
```

The condition that governs when the left edge advances is the window's invariant. Write it explicitly: "The window always contains no duplicate characters." When that condition is violated, shrink from the left until it is restored. When it holds, expand from the right. The invariant is what makes the one-pass approach correct.

A subtler variant is the fixed-size window: instead of shrinking, you slide the entire window one position at a time, adding the rightmost element and removing the leftmost. This applies when you want the maximum (or average, or other aggregate) over all windows of a fixed length k. The running sum approach gives O(n); re-summing each window from scratch gives O(n·k).

### Prefix sums: precompute once, answer forever

Prefix sums are the right pattern when you will receive many range-sum queries over a fixed array. The idea is deceptively simple: walk the array once, building a new array where position i holds the sum of all elements from index 0 through i. Call it `prefix[i]`. Then the sum of any contiguous range from index L to R is just `prefix[R] - prefix[L-1]`. One subtraction. O(1) per query, after an O(n) precomputation pass.

This matters because the alternative — summing the range from L to R each time it is queried — is O(range length) per query. If you have n queries each touching a range of length n, that is O(n²) total. Prefix sums collapse that to O(n) upfront plus O(1) per query regardless of range size.

The pattern extends into two dimensions (prefix sum matrices for rectangle queries), into other aggregates (prefix XOR for range XOR queries), and into difference arrays for applying range updates cheaply. The core move is always the same: the brute-force approach recomputes a range property from scratch on each query; the prefix approach recognizes that the range property has a telescoping structure — subtracting one prefix from another — and precomputes to exploit it.

Prefix sums also pair with the sliding window and two-pointer patterns. In some problems you need to find a subarray whose sum equals a target. One approach uses prefix sums combined with a hash map: as you compute running prefix sums, you store them in a hash map. For each new prefix sum value, you check whether `current_prefix - target` has been seen before. If it has, you have found a subarray with sum equal to the target, in O(n) with O(n) space. The structure (hash map) and the technique (prefix sum) compose.

### Trie: walking shared prefixes

A trie (pronounced "try") is a tree where each edge is labeled with a character and paths from the root spell out strings. Every string in your dataset is represented as a path from the root to a node, and all strings that share a common prefix share the initial portion of their path. A node's depth equals the prefix length that all strings passing through it share.

The power of a trie is that lookup, insert, and prefix-search all take O(k) time where k is the length of the key — completely independent of how many strings are stored. A hash set of whole strings gives you O(k) per lookup too, so for pure membership testing a hash set is simpler and usually faster in practice. Where the trie wins is prefix-oriented operations: "Give me all strings starting with 'pre'." In a hash set you scan every stored string, O(total characters). In a trie you walk the path for 'p', 'r', 'e' — three steps — and then collect the entire subtree below that node. If many strings share that prefix, you found them all by walking the shared path exactly once.

```mermaid
flowchart TD
    R((root)) --> C["c"]
    C --> A["a"]
    A --> T1["t (end: cat)"]
    A --> R2["r"]
    R2 --> E2["end: car"]
    R2 --> T3["t (end: cart)"]
```
*"cat", "car", and "cart" share the "ca" path — it is walked once, not once per string.*

Autocomplete is the canonical application: the user has typed three characters, and you want every word in a dictionary that begins with those three characters. Walk the trie for three steps; enumerate the subtree. Spell-checkers use a similar idea — they explore paths near the query string within a small edit distance. IP routing in network hardware uses tries (specifically Patricia tries / radix trees) where edges represent bit prefixes of IP addresses: a router walks the trie one bit at a time, and the longest matching prefix tells it which port to forward to.

The trie's cost is memory. Each node may hold an array or hash map of up to 26 children (for lowercase English letters) or up to 128 or more for general character sets. A compressed trie (Patricia trie, radix trie) merges single-child chains into a single edge labeled with a multi-character substring, reducing node count. But the principle is the same: shared prefixes are stored once, not once per string.

The recognition signal for a trie is: "I have many strings and the queries are about prefixes, not whole-string equality." If all you need is "does this exact string exist?", a hash set is simpler, faster in practice, and uses less memory. Pull out the trie when the prefix itself is the query.

### Recognition is the skill

Here is the practical discipline that separates someone who knows these patterns from someone who can use them. When you see a problem, before you write code, ask three questions in order.

First: what does the data look like? Is it a sorted sequence? A sequence where you are looking for a contiguous range? A collection of strings with prefix structure? Each answer suggests a different pattern.

Second: what is the nested loop in the brute-force solution, and why is it doing redundant work? Identify what the inner loop is re-computing. That re-computation is what the pattern eliminates.

Third: what invariant makes it safe to advance without rewinding? Write it in one sentence. If you cannot write the invariant, you do not yet understand why the pattern works on this problem, and you risk an off-by-one error or a correctness bug that only shows up on edge cases.

The spectrum runs from quadratic brute force to invariant-backed linear pass. The brute force is always easy to see: a loop inside a loop, both ranging over the input. The linear solution exists when there is an invariant — a monotonic property, a sorted order, a cumulative structure — that makes revisiting earlier positions provably unnecessary. Finding that invariant is the creative act. Writing it down is the discipline that prevents bugs.

### Patterns and structures compose

The sliding window almost always carries a data structure inside it. The most common pairing is a window with a frequency map (hash map of element-to-count). The window's movement pattern tells the loop how to advance; the frequency map tells the loop what the current window contains.

Two pointers can be paired with binary search (to find a third element after fixing two), with a hash set (to skip duplicates while converging), or with sorting as a preprocessing step. Prefix sums are often paired with a hash map of seen values (to find subarrays with a target sum). A trie often has metadata at each node (end-of-word flags, counts, link to a full result object).

None of these is a standalone trick. They are a movement pattern (how indices move) plus a bookkeeping structure (what you track at each position). Learning to see both — and to see which structure the movement pattern needs — is what the advanced-level practitioner develops.

---

## The workflow (copy this)

Follow these steps each time you face a "find/optimize over a sequence" problem.

1. **Write the brute-force complexity.** Identify the nested loop. Name its structure: "For every starting index, I scan forward to find the best ending index." That is your O(n²) baseline.

2. **Identify the redundant work.** What does the inner loop recompute that the outer loop already touched? If the inner loop re-sums a range, consider prefix sums. If it re-scans a window, consider sliding window. If it re-checks all pairs, consider two pointers (requires sorted order or a monotonic property).

3. **Ask: is the input sorted, or can it be sorted?** Sorted order is the prerequisite for converging two pointers. If sorting costs O(n log n) and your current brute force is O(n²), sorting first still wins.

4. **Name the pattern.** Choose: two pointers (converging or chasing), sliding window, prefix sum, trie, or a composition. Write the name down before writing any code.

5. **Write the invariant in one sentence.** Examples:
   - Two pointers: "At all times, any valid pair lies entirely within [left, right]."
   - Sliding window: "The window always satisfies [condition]; we expand right and shrink left to restore it."
   - Prefix sum: "prefix[i] holds the sum of all elements from index 0 through i."
   - Trie lookup: "At each node, we have consumed the first d characters of the query and are at the subtree for that prefix."

6. **Code the pattern.** Let the invariant drive the boundary conditions. If advancing left, the invariant tells you when to stop. If the window is invalid, the invariant tells you what to shrink.

7. **State the before/after complexity.** "Brute force: O(n²) time, O(1) space. After: O(n) time, O(n) space (frequency map)." The space trade is real — acknowledge it.

8. **Check the edges.** Empty input. Single element. All elements identical. Input where the answer spans the entire array. Run the invariant mentally through these cases before testing.

---

## Produce the artifact

The deliverable for this lesson is a written collapse: take a problem with a nested loop, apply one of the patterns, and record the result in this template.

```
Problem: <one sentence describing the problem>

Brute-force approach:
  Outer loop: <what it ranges over>
  Inner loop: <what it re-computes>
  Complexity: O(___) time, O(___) space

Redundant work: <what the inner loop recomputes unnecessarily>

Pattern chosen: <two pointers | sliding window | prefix sum | trie | composition>

Invariant (one sentence):
  "<state the condition that holds at all times and makes rewinding unnecessary>"

Collapsed approach:
  <brief description of the single-pass algorithm>

Complexity after:
  Time: O(___)
  Space: O(___)

Edge cases checked:
  - Empty input: <how it behaves>
  - Single element: <how it behaves>
  - All identical elements: <how it behaves>
  - Answer spans entire input: <how it behaves>
```

Example filled in:

```
Problem: Find the length of the longest subarray with sum at most k.

Brute-force approach:
  Outer loop: every possible left boundary (index 0..n-1)
  Inner loop: every possible right boundary starting from left, accumulating sum
  Complexity: O(n²) time, O(1) space

Redundant work: each time left advances, the inner loop re-sums the same elements
  that the previous iteration already counted.

Pattern chosen: sliding window

Invariant (one sentence):
  "The window [left, right] always has a sum at most k; when it exceeds k, we
  advance left until it is restored."

Collapsed approach:
  Right pointer advances each iteration, adding the new element to a running sum.
  While the running sum exceeds k, advance left and subtract the departing element.
  Track the maximum (right - left + 1) seen while the invariant holds.

Complexity after:
  Time: O(n) — each element enters and exits the window at most once
  Space: O(1) — only two pointers and a running sum

Edge cases checked:
  - Empty input: loop never runs; return 0.
  - Single element: window of size 1; return 1 if element <= k, else 0.
  - All identical elements: window expands until the sum just exceeds k; correctly shrinks.
  - Answer spans entire input: window never needs to shrink; right reaches n-1.
```

Produce one filled artifact per problem you practice. The act of writing the invariant before writing code is the habit that eliminates the off-by-one errors and the "why does this fail on duplicates?" debugging sessions.

---

## Pitfalls

**Pitfall 1: Two pointers on unsorted data without a justifying invariant.**
The tell: you write a converging two-pointer solution, it passes the examples, then fails on a test case where the values are not ordered. You realize there is no reason to believe advancing left rules out a valid pair on the right.
Fix: before applying converging two pointers, ask explicitly: "Does sorted order (or some monotonic property) guarantee that once I advance a pointer, I can never find a better answer by going back?" If you cannot answer yes with a sentence, sort the array first — or use a different pattern. Never apply converging two pointers to an unsorted sequence on instinct alone.

**Pitfall 2: Off-by-one window boundaries.**
The tell: your sliding window produces an answer that is too small by one, or it incorrectly excludes the last element, or it fails when the answer is the entire array.
Fix: be precise about whether your window is inclusive on both ends. Decide: is `right` the last included index, or the one past the end? Pick a convention and hold it. The window size is `right - left + 1` for an inclusive-inclusive window, or `right - left` for an inclusive-exclusive right boundary. Write this down in a comment before the loop. Then check the edge case where `right` equals `n - 1`: does your loop still process that element?

**Pitfall 3: Forgetting to shrink the window, accidentally creating O(n²).**
The tell: your window expands every iteration but the left pointer barely moves. On inputs where the invariant is frequently violated, the window grows very large and the inner while-loop shrinks it many times — turning a supposedly linear algorithm into quadratic behavior.
Fix: the shrink condition must be correct and the left pointer must actually advance inside the shrink loop. A common mistake is checking the wrong condition (using `>` instead of `>=`) or advancing `right` inside the shrink loop by accident. Trace through a small example by hand, moving each pointer one step at a time, and count total pointer movements. For O(n), each pointer should move at most n times total.

**Pitfall 4: Breaking the invariant when advancing.**
The tell: you advance a pointer because a condition holds, but the act of advancing changes the state so that the condition you checked is no longer the right one to check next time. This is particularly subtle in two-pointer problems with a running aggregate: you subtract the departing element after advancing the pointer instead of before, getting a stale summary.
Fix: always update the running summary (frequency map, running sum, count) before or after advancing in the correct order for your setup. The rule: if you are removing an element that the left pointer is leaving behind, decrement/remove it before moving left. If you are adding an element the right pointer is arriving at, add it after moving right (or before, consistently — just pick one and never mix). Write a trace for a two-element input to verify the order is correct.

**Pitfall 5: Building a trie when a hash set of whole strings suffices.**
The tell: the problem says "check if a word exists in a dictionary" — you build a trie. The trie works, but it is more code, more memory, and harder to maintain than a hash set.
Fix: reach for a trie only when prefix queries are required. The signal phrases are: "all words starting with...", "longest prefix of...", "autocomplete...", "how many words share a prefix with...". For exact-match membership, a hash set is simpler, faster to implement, and often faster in practice due to cache behavior. A trie node with 26 children is large; a hash set entry is compact.

**Pitfall 6: Applying prefix sums to a mutable array.**
The tell: you precompute prefix sums for range queries, then the array gets updated mid-problem. Your queries return wrong answers because the prefix array is stale.
Fix: prefix sums are a read-only precomputation. If the underlying array changes, you must rebuild the prefix array — O(n) per update — which often erases the benefit. For a mix of point-updates and range queries, a different structure (a Fenwick tree / binary indexed tree, or a segment tree) handles both operations efficiently. If the problem says "updates" and "queries," ask immediately whether you can precompute once, or whether you need a dynamic range structure.

---

## Terms used

- **Two pointers** — a pattern walking two indices through sequential data, converging from both ends or chasing at different speeds, to avoid a nested loop.
- **Sliding window** — a two-pointer pattern maintaining a running summary over a moving contiguous range; right expands, left contracts, neither rewinds.
- **Invariant** — a condition that stays true as a pointer or window moves, making a pattern provably correct. The invariant is what justifies not rewinding.
- **Prefix sum** — cumulative totals built in one pass so any range sum can be answered in O(1). Also called cumulative sum.
- **Cumulative sum** — see prefix sum; a running total enabling O(1) range-sum queries after one pass.
- **Trie** — a tree keyed by characters where paths spell prefixes; all strings sharing a prefix share the initial portion of their path. Powers autocomplete and routing.
- **Prefix** — the leading portion of a key; tries are organized by shared prefixes.
- **Contiguous range** — a subarray or substring occupying consecutive positions; the domain of sliding windows and prefix sums.
- **Monotonic** — consistently non-increasing or non-decreasing; a property some pointer patterns exploit to justify advancing without rewinding.
- **Frequency map** — a hash map counting how many times each item appears; the most common bookkeeping structure inside a sliding window.
- **Precomputation** — doing work ahead of time (like prefix sums) so that later queries are cheap.
- **Invariant** — a condition that holds at every step of a pointer pattern, making the algorithm's correctness argument tractable.

---

## Going deeper

**Read.** Work through the "longest substring with at most k distinct characters" problem in detail. It is the sliding window plus a frequency map in its purest form, and it forces you to handle the left-shrink logic carefully when a character's count drops to zero (remove it from the map entirely, or leave a zero entry — each choice has different implications for the size check). Trace through an example with a small alphabet — say only three distinct characters — by hand, one step at a time.

**Practice.** Take any O(n²) solution you have written in the past — a substring search, a pair-finding problem, a running-maximum problem — and ask: "Is there a sorted order, a contiguous-range structure, or a cumulative property here?" Write the brute-force complexity, identify the redundant work, name the pattern, write the invariant, then collapse it. Fill in the artifact template. Do this for three different problems. The goal is not to memorize the code for each pattern; it is to make "name the invariant" a reflex.

**Explore tries.** If you have access to a word list, build a simple trie in whatever language you are using and implement prefix-search: given a prefix string, return all words in the trie that start with it. Count how many node traversals you use versus how many string comparisons a hash-set scan would require on a large word list. The difference is concrete.

**Bridge to Rung 9.** Everything in this lesson is pattern recognition on a known problem shape. Rung 9 is about diagnosing an unknown real system that is behaving slowly — where nobody has told you "this is a sliding window problem." The skill you take forward is this: find the dominant operation (frequency times per-operation cost), name the access pattern causing the waste (re-summing a range, re-scanning a window, re-comparing whole strings instead of shared prefixes), and then reach into the toolkit of patterns and structures — including all the ones from Rungs 3 through 8 — to pick the one that removes that specific waste. The invariant-writing habit from this rung becomes the "name the access pattern" habit of the next. They are the same move at different levels of abstraction.
