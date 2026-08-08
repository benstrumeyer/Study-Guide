# L04 — Reading a Flame Graph

> **Width is cost, height is depth, left-to-right is not a timeline**: the full grammar of the most useful — and most misread — profiling visualization.

**Tier:** Novice  ·  **Lesson handle:** An annotated flame graph with the widest frame circled as the optimization target and a written note distinguishing the wide-plateau cost from a tall-but-cheap tower.

---

## Intuition

Picture a city skyline — not as a photographer sees it from the street, but as a city planner sees it from a satellite, looking straight down at a heat map of floor space.

In that heat map, a building that covers an entire city block shows up as a wide, fat rectangle. A skyscraper that occupies a single narrow lot shows up as a thin sliver, no matter how many floors it has. The planner trying to figure out *where people actually live* ignores the spires and goes straight for the wide footprints. Floor space — not height — is where the population is.

A flame graph works exactly the same way. The horizontal axis is not a clock. It is floor space. Every function in your program's call stack gets a box, and the width of that box is proportional to how many profiler samples were taken while that function (and everything it called) was on the stack. Wide box equals expensive function. The vertical axis is simply how many stack frames deep the program was at the time — the number of floors in the building. A tall narrow tower is a deeply recursive or deeply nested function that was barely ever observed. It is not slow; it is merely deep.

The #1 mistake people make when they first open a flame graph is to read it left to right like a timeline: "first this function ran, then that one, then the other." That is not what is happening. The horizontal position of a box is determined by how the tool happened to lay out the alphabetical merge of stack traces — it is more like a street address than a timestamp. The function on the left did not necessarily run before the function on the right.

A second common mistake is to be drawn to the dramatic tall towers — the thin spires that shoot up to the top of the graph. They look impressive, and they feel like they must be the expensive part. But if the tower is narrow, it was rarely observed by the profiler. It might be a deeply nested utility path that fires once in a blue moon. Chasing it is like buying up skyscrapers to add housing when you should be subdividing the wide low warehouses.

The city planner's move: find the widest rectangles, trace them down to understand which subtree owns the cost, identify the function doing the most *direct* work (the plateau — the wide box that has no wide children, meaning the cost belongs to the function itself rather than something it calls), and mark that as the target. Everything else — the tall thin towers, the left-right ordering, the precise numeric Y-axis — is noise until you have circled the plateau.

---

## What's actually happening

### Each box is a stack frame; a box sits on its caller, so height = call depth

When a profiler runs in sampling mode (see Rung 3), it periodically interrupts the running program and records a complete stack trace — the ordered list of function calls currently on the call stack. After the run, the profiler collects thousands of these snapshots and merges them.

The merge process works like this: every stack trace is a path from the bottom (the root of the program — `main`, a thread entry point, an event loop tick) upward through the call chain. The profiler lines up all the traces that share the same root, then the same first callee, then the same second callee, and so on, grouping identical paths together. The result is a tree where each node is one function call and each node's width is proportional to how many traces passed through it.

A flame graph renders this tree with the root at the bottom and the leaves at the top. The bottom row contains `main` (or your thread root) spanning the entire width, because every trace passed through it. One level up, you see the first-level callees — perhaps `handleRequest`, `loadConfig`, and `renderPage` — each spanning a fraction of the total width corresponding to how many traces showed them on the stack. One level higher you see what each of those called, and so on.

Height, therefore, is nothing more than how many levels deep the call chain goes. A function at height 15 was called through 14 other functions. That says nothing about its cost. Its width does.

### Width = total time attributed to that frame and its callees — wide means expensive

When a box is wide, it means a large fraction of all profiler samples were taken while that function was somewhere on the call stack — either executing directly or waiting for one of its callees to return. This is called the function's *total time* (sometimes labeled *inclusive time* or *on-CPU time including children*).

A box that is wide but has wide children underneath it is telling you: "I am expensive, but most of that expense is in the things I call, not in my own code." You can keep tracing upward to find which callee is responsible. A box that is wide and has only narrow (or absent) children is telling you: "Most of my cost is my own code — lines of code executing inside this function, not in callees." This is the *self time* (also called *exclusive time*). A wide box with high self time is the plateau. It is your primary target.

The intuition holds perfectly: if `serialize()` takes up 40% of the flame graph's width but 35% of that width comes from `JSON.stringify()` underneath it, the real cost is in `JSON.stringify()`, not the few lines wrapping it in `serialize()`. You follow the width downward until you find the widest thing with no wide children.

### The Y-axis carries no time meaning; a tall stack is deep, not slow

It is worth belaboring this because the instinct to treat height as importance is almost universal in beginners. The Y-axis in a flame graph is purely structural: it encodes the depth of the call stack, nothing else. A function that calls deeply into libraries will appear high on the graph. A function that does heavy computation in a tight loop with no callees will appear as a single row near the bottom.

Consider a function `computeMatrix()` that runs a double loop doing arithmetic — no function calls, just raw CPU work. It appears as a single box, possibly one row up from the root. It might be the single most expensive thing in your program. But it looks completely unremarkable by height.

Contrast that with a function `validateConfig()` that goes through ten layers of framework plumbing before calling a built-in that runs in microseconds. It stacks up tall on the flame graph and looks dramatic. But if its box is narrow, the profiler barely ever saw it. It is fast.

Height misleads. Width informs.

### Left-to-right is alphabetical or merge order, not chronological — the number-one misread

This is the single most important thing to internalize about flame graphs, and it is not obvious from looking at one.

When the profiler merges stack traces into a tree, it has to decide in what order to lay out sibling functions (functions called by the same parent). Different tools use different strategies. Brendan Gregg's original `flamegraph.pl` script (which popularized the format) sorts siblings alphabetically by function name. Other tools may sort by frequency (widest first), by insertion order, or by some other heuristic.

Whatever the strategy, the result is that the left edge of a function's box tells you nothing about *when* it ran. `alpha()` appearing to the left of `zebra()` does not mean `alpha` ran first. They may have interleaved throughout the entire profile run. The positions are just how the tree was rendered on screen.

This matters enormously in practice because people try to read causality from left-to-right position. They see a wide box on the left and assume "this is where the program starts getting slow." They see a wide box on the right and assume "this is the final bottleneck, the thing everything leads to." Neither inference is valid from position alone. Only width tells you cost. Only the parent-child relationship (vertical stacking) tells you call order within a single chain.

There is a separate visualization called a **flame chart** (used prominently in browser DevTools) that *is* time-ordered. In a flame chart, the X-axis really is a timeline. Functions appear from left to right in the order they were called. Flame charts are useful for a different question: not "where does total time go?" but "what sequence of events happened, and how did individual calls overlap?" Confusing a flame graph for a flame chart (or vice versa) leads to completely wrong conclusions, so the very first thing you do when opening a visualization is confirm which one you have.

### Reading technique: eyes go to widest bars; the plateau is the target; ignore tall narrow towers

Once you understand the grammar, reading a flame graph is a three-step physical scan:

**Step 1 — find the widest boxes at any height.** Your eye is naturally good at spotting wide rectangles. Scan the whole image and identify the two or three boxes that look significantly wider than their neighbors. These are your candidates.

**Step 2 — trace each candidate upward.** For a wide box, look at its children (the boxes sitting on top of it). Are any of them nearly as wide? If yes, the cost belongs to the child — the parent is merely a container. Keep following the widest child until you find a box that is wide but whose children are all narrow. That is the plateau.

**Step 3 — note the plateau and ignore the towers.** Write down the function at the plateau. Look at the tall, narrow towers nearby. They are likely deep call chains that are rarely traversed. Note them but do not chase them. Your optimization target is the plateau.

```mermaid
flowchart TD
    A["Scan the whole graph for the widest boxes"] --> B["Pick a wide candidate box"]
    B --> C{"Is any child nearly as wide as the box?"}
    C -- "Yes" --> D["Follow that child upward"]
    D --> C
    C -- "No" --> E["This is the plateau, high self time"]
    E --> F["Mark it the optimization target"]
```

*Tracing a wide frame upward until its children stop being wide finds the plateau — the function actually doing the work.*

### Vocabulary trap: icicle graph vs flame chart vs flame graph

These three things are related but distinct, and conflating them is a source of genuine confusion:

A **flame graph** has roots at the bottom, leaves at the top. The X-axis is not time — it is the sorted/merged order of stack traces. It answers: "where does aggregate time go?"

An **icicle graph** (also called a "cold" graph) is the same data flipped vertically: roots at the top, leaves hanging down like icicles. Some tools render this way because readers find top-to-bottom more natural for call hierarchies. The grammar is identical — width is still cost, vertical position is still depth, left-right is still not time — the picture is just upside down.

A **flame chart** (common in Chrome DevTools, Firefox Profiler, and similar browser tools) *does* use the X-axis as real time. Each function call appears as a horizontal bar spanning the exact time interval it occupied. You can read left-to-right as a timeline. You can zoom into a specific 10ms window and see which calls happened inside it. This is powerful for diagnosing individual slow requests or specific UI jank events. But because every call gets its own bar rather than being merged with similar calls, a flame chart tells you about individual events — not about aggregate cost across the whole run.

The practical test: open the visualization and look for gaps. A flame graph has no gaps — it is a solid wall of boxes because all traces are merged and stacked. A flame chart has gaps because real time passes when the CPU is idle or the thread is blocked.

### Differential flame graphs: a qualitative mention

One advanced variant is the **differential flame graph**, which layers two profiles on top of each other and colors each box according to whether it is wider or narrower in the second run compared to the first. Boxes that grew (more expensive after your change) appear in one color; boxes that shrank appear in another; unchanged boxes are neutral.

Differential flame graphs are invaluable for before/after comparisons: "did my optimization actually shrink the hot path, or did it just move the cost somewhere else?" You do not need to master their mechanics at this rung — just knowing they exist prevents you from doing a naive before/after comparison by eyeballing two separate flame graphs side by side, which is unreliable because the layouts may differ.

---

## The workflow (copy this)

Follow these steps every time you open a flame graph. Steps are numbered so you can check them off.

1. **Confirm you have a flame graph, not a flame chart.** Look for gaps in the visualization. If the display is solid (no time gaps between function bars), it is a flame graph or icicle graph and the X-axis is not time. If there are gaps, you have a flame chart — adjust your reading accordingly. Also check the tool's documentation or UI label.

2. **Orient yourself to the root.** Find the bottom row — the widest single bar that spans most or all of the graph. That is your program entry point (main thread, event loop root, or similar). Everything above it is called by it, directly or indirectly.

3. **Scan for the widest bars.** Let your eye sweep the image and identify the two or three widest boxes anywhere in the graph. Do not worry about height at this stage. Make a mental note of their function names.

4. **Trace each wide bar upward to find the plateau.** Starting from each wide box, look at the boxes stacked on top of it. Ask: is any child box nearly as wide as the parent? If yes, cost is in the child — follow it. If no (the parent is wide but its children are all narrow slivers), you have found the plateau. The function at the plateau has high self time — its cost is its own code, not its callees.

5. **Record the plateau function.** Note its name, its approximate percentage of total width, and whether it is a function you own (and can change) or a library call (which tells you the real problem is in *how* you call it — frequency, data size, unnecessary calls).

6. **Look at the wide bar's parent chain (downward).** Trace from the plateau down to the root. This tells you the call path that leads to the expensive function — the context in which the cost occurs. Knowing that `JSON.stringify` is expensive is less useful than knowing it is called from `serialize()` called from `renderPage()` called on every HTTP request. The parent chain gives you that.

7. **Identify and dismiss the tall narrow towers.** Note any tall stacks that caught your eye visually. Measure their width. If they are narrow (say, less than a few percent of total width), they are not your target. Add a note: "tall but cheap — revisit only if plateau is fixed and these grow."

8. **Pick your optimization target and write a hypothesis.** Write one sentence: "The plateau function is X. It accounts for approximately Y% of total profiled time. My hypothesis is that Z is causing this cost, and the fix candidate is W." This is the artifact you carry forward into benchmarking (Rung 5).

---

## Produce the artifact

After every flame graph reading session, produce an annotation checklist. You can print a screenshot and mark it by hand, use an image editor, or simply write the checklist as a text note alongside the profiler session. The point is to make the reading explicit and repeatable.

```
FLAME GRAPH ANNOTATION CHECKLIST
=================================

Session: [project / date / profiler tool used]
Graph type confirmed: [ ] Flame graph  [ ] Icicle graph  [ ] Flame chart (X-axis IS time)

ROOT FRAME
  Function name: ___________________________
  Spans full width? [ ] Yes  [ ] No (partial — note which thread/process)

WIDEST FRAME SEARCH
  Candidate 1: _______________ approx ____% of total width  height (depth): ____
  Candidate 2: _______________ approx ____% of total width  height (depth): ____
  Candidate 3: _______________ approx ____% of total width  height (depth): ____

PLATEAU IDENTIFICATION
  Plateau function: ___________________________
  Approx % of total width: ______%
  Do its children account for most of that width? [ ] No (true plateau — high self time)
                                                  [ ] Yes (cost is in a callee — trace further)
  If Yes, next callee to trace: ___________________________

CALL PATH TO PLATEAU (root → plateau)
  root → ___ → ___ → ___ → [PLATEAU]

TALL NARROW TOWERS NOTED (dismissed)
  Tower 1: _______________ width: ____% — dismissed, width < threshold
  Tower 2: _______________ width: ____% — dismissed, width < threshold

OPTIMIZATION TARGET
  [ ] Circle / mark the plateau frame on the visual
  Target function: ___________________________
  Owned code or library call? [ ] Owned  [ ] Library (fix is call site, not the library)
  Hypothesis (one sentence): __________________________________________________

NEXT STEP
  [ ] Write a micro-benchmark isolating the target function (Rung 5)
  [ ] Check call frequency — is this called once or in a tight loop?
  [ ] Verify by re-running profiler after candidate fix and comparing widths
```

Fill this out completely before moving to any optimization work. A half-filled checklist is a sign that you have not actually read the flame graph — you have glanced at it and guessed.

---

## Pitfalls

**Pitfall 1: Reading left-to-right as a timeline.**

The tell: you say things like "first the serializer ran, then the parser ran" based on the left-right positions of boxes on a flame graph (not a flame chart). You draw causal or temporal conclusions from horizontal position.

Fix: internalize the rule immediately — horizontal position on a flame graph encodes the sort/merge order chosen by the tool, nothing more. Before making any claim about sequence, confirm you are looking at a flame chart with real timestamps. If you are not sure, look for time gaps and check the tool's documentation.

**Pitfall 2: Confusing a flame graph with a flame chart.**

The tell: you open browser DevTools (Chrome, Firefox), see a colorful stack visualization, and call it a "flame graph" — then try to read it by finding the widest bars. But DevTools shows a flame chart (time-ordered). The widest bars correspond to long-running individual calls, not aggregate cost across the whole run. You may correctly identify a slow call, but you miss the function that is called ten thousand times cheaply.

Fix: know which visualization your tool produces. Browser DevTools performance panels are typically flame charts. Server-side profilers and tools in the Brendan Gregg / perf ecosystem typically produce flame graphs. Check the legend and the X-axis label. Use the right reading technique for the right tool.

**Pitfall 3: Chasing tall towers because they look dramatic.**

The tell: you spot a stack that shoots up to the top of the graph and think "that deep recursion must be the problem." You spend time investigating a deeply nested call chain whose box is a pixel or two wide.

Fix: measure width before investigating depth. A box that is three pixels wide across a graph that is, say, 1200 pixels represents a quarter of one percent of profiled time. No optimization there will produce a measurable improvement. The visual drama of height is a distraction. Quantify width first, always.

**Pitfall 4: Forgetting that a wide box's width includes all its callees.**

The tell: you find a wide box labeled `processRequest`, declare it the target, and start optimizing the 20 lines of code inside `processRequest` itself — when in fact 90% of `processRequest`'s width comes from `fetchFromDatabase()` one level up in the stack.

Fix: always trace upward from a wide box before declaring it the target. A wide box with wide children is a container, not a cost center. Only the plateau — wide box with narrow or absent children — has meaningful self time. The annotation checklist has a specific field for this check.

**Pitfall 5: Optimizing a wide frame that is wide because of one slow callee you should fix at the call site.**

The tell: the plateau is a library function you cannot modify — say, a standard serializer or a system call. You declare it the target and start looking for a faster library. But the real problem is that it is called one thousand times per request because of a loop structure in your own code. The profiler told you where time goes; it did not tell you why.

Fix: after identifying the plateau, trace the call path downward. Count how many callers invoke the plateau function, and whether that invocation happens inside a hot loop. Sometimes the fix is not to replace the expensive function but to call it less, cache its output, or batch its input. The flame graph identifies the cost; understanding the call path tells you how to eliminate it.

**Pitfall 6: Treating a single flame graph from a single run as definitive.**

The tell: you profile once, see the flame graph, conclude that X is the bottleneck, fix X, profile once again, see the flame graph looks different, and conclude you are done — all without considering run-to-run variance.

Fix: profiling is subject to the same noise as benchmarking (covered in depth at Rungs 5 and 6). The relative widths in a flame graph are stable enough for identifying major hotspots, but for small differences between before and after, you need multiple runs and a statistical comparison — or a differential flame graph. Use a single flame graph to find the target; use rigorous benchmarking to confirm the fix worked.

---

## Terms used

- **Flame graph** — a visualization that merges thousands of stack traces into a tree rendered as stacked horizontal boxes, where the root sits at the bottom, leaves at the top, and horizontal width is proportional to the number of samples that passed through each function (total time inclusive of callees). The X-axis is sorted or merged order, not real time.

- **Flame chart** — a time-ordered stack visualization where the X-axis is a real timeline. Each function call appears as a bar spanning its actual start-to-end interval. Common in browser DevTools. Answers "what happened when?" rather than "where does aggregate time go?"

- **Icicle graph** — a flame graph rendered upside down: roots at the top, leaves hanging downward. Identical grammar and semantics to a flame graph; only the visual orientation differs.

- **Differential flame graph** — a flame graph that encodes two profiles simultaneously, coloring each box to indicate whether it grew or shrank between the two runs. Used for before/after comparison after an optimization.

- **Stack frame** — one entry in a call stack, corresponding to one active function call. In a flame graph, each box represents one unique stack frame (function) observed at a given call-chain depth.

- **Self time** — the time (or number of samples) attributed to a function's own code, excluding time spent inside functions it calls. A function with high self time is doing real work in its own body, not merely delegating. Also called exclusive time.

- **Total time** — the time (or number of samples) attributed to a function including all of its callees, transitively. Also called inclusive time or on-CPU time with children. This is what a box's width represents in a flame graph.

- **Call depth** — the number of stack frames on the call stack at a given moment; equivalently, the number of nested function calls from the program entry point to the currently executing function. Corresponds to the Y-axis (height) in a flame graph.

- **Plateau (in a flame graph)** — a wide box whose children are all narrow, indicating that the cost is concentrated in the function's own code rather than its callees. The plateau is the primary optimization target identified by a flame graph reading.

- **Hot path** — the sequence of function calls that accounts for a disproportionately large share of total execution time; the path that runs most frequently or executes the most expensive code, and therefore the first candidate for optimization.

- **Sampling profiler** — a profiler that periodically interrupts program execution and records the current call stack, accumulating a statistical picture of where time is spent without executing extra code at every function entry and exit. Flame graphs are typically produced from sampling profilers.

---

## Going deeper

**Read:** Brendan Gregg's original blog post "The Flame Graph" (ACM Queue, 2016) is the authoritative description of the format from its creator. His personal site hosts the `flamegraph.pl` script and extensive documentation. For the browser-specific distinction between flame graphs and flame charts, the documentation for Chrome DevTools Performance panel and Firefox Profiler both explain their visualization choices.

**Practice:** Take any project you have profiled before (or generate a trivial one: a program that reads a file, parses JSON, and does some string manipulation in a loop). Run it through a sampling profiler available in your ecosystem (the exact tool depends on your language — this guide stays language-agnostic). Open the resulting flame graph. Fill out the annotation checklist from this lesson. Write the one-sentence hypothesis. Do this with two different programs so the muscle memory sets in.

**Bridge to Rung 5:** The flame graph has told you *where* time goes. You now have a hypothesis: "function X, called from context Y, is the plateau." The next question is: "if I replace X with a faster implementation, how much faster is it?" That question belongs to benchmarking. But benchmarking is treacherous in ways that are not obvious — warm-up periods, JIT compilation, dead-code elimination, and constant folding can all make a benchmark lie to you, showing a speed improvement that does not exist in production. Rung 5 teaches you the lies of micro-benchmarks and how to force the truth out of them.
