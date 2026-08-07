# Lesson 5 — Profiling: Flame Graphs and CPU/Memory Profilers

> **Stop guessing, start seeing**: a profiler replaces your intuition about where time goes with evidence, and a flame graph makes that evidence readable in thirty seconds.

**Tier:** Intermediate  ·  **Lesson handle:** A flame graph (or profiler output) of a real slow path with the widest bar identified as the hot spot, a targeted change made to that hot spot, and a second profile confirming the bar shrank — annotated with a note on whether you used a sampling or instrumenting profiler and why.

---

## Intuition

Imagine you are a city planner trying to fix rush-hour gridlock. Your first instinct is to look at a map and guess. You stare at the highway interchange near downtown — it looks complicated, it has a lot of ramps, surely that is the problem. So you spend three months redesigning it. Traffic gets marginally better, or maybe not at all. The real bottleneck was a two-lane surface street six blocks east that you never thought about because it looked unremarkable on the map.

Now imagine you have a helicopter. You fly over the city at 5 PM and look down. You are not reading a diagram of what the city is supposed to look like — you are seeing where the cars actually are right now. One thing stands out immediately: a single stretch of road is packed bumper-to-bumper for half a mile in both directions. Every other road is moving freely. You did not need to know the city's history or its intended design. The aerial photo told you exactly where the congestion is, and the size of the jam told you how much time is being lost there.

A flame graph is that aerial photo. The "map" is your mental model of what the code does — what you think is slow, which function you suspect, which library you distrust. The flame graph is what the CPU is actually doing while the slow path runs. And just like the aerial photo, it communicates bottlenecks through one visual variable: width. Wide means the CPU spent a lot of cycles there. Narrow means it didn't, regardless of how architecturally interesting or visually prominent that code looks. Your intuition about which ramp looks complicated is irrelevant. The width doesn't lie.

This is the shift that Rung 5 is about. Up through Rung 4 you have been timing things from the outside — measuring how long a request takes, counting how many queries it fires, attributing time to named phases. That is necessary, and you should keep doing it. But at some point the phase timer says "the query phase took 80ms" and you still don't know which function inside the query phase is responsible. You are still outside the box. A profiler opens the box. You attach it to the running program, it watches the CPU, and it produces a picture of where cycles are actually going. From that moment forward you are not guessing. You are reading.

---

## What's Actually Happening

### The call stack and why it matters

At any given instant, a running program has a call stack — a chain of function calls currently active, from the program's entry point at the bottom all the way down to whatever instruction is executing at this exact microsecond. If `handleRequest` called `fetchUser`, which called `runQuery`, which called `parseResultSet`, the stack at that moment is (bottom to top): `handleRequest → fetchUser → runQuery → parseResultSet`. The CPU is inside `parseResultSet` right now.

If you could take a snapshot of that stack a hundred thousand times over the course of a slow request, you would have a record of every instant the CPU was present. Some functions would appear in many snapshots — they were running for a lot of those instants. Others would appear in almost none. The functions that appear most are the ones consuming the most time. That is all a profiler is: a machine for collecting and aggregating those stack snapshots.

```mermaid
graph TD
    A["handleRequest (entry point)"] --> B[fetchUser]
    B --> C[runQuery]
    C --> D["parseResultSet (CPU is here right now)"]
    style D fill:#f96,stroke:#333
```

**One stack snapshot is a single vertical slice; a profiler aggregates thousands of these slices into the flame graph below.**

### How a flame graph turns stacks into a picture

A flame graph is a way to visualize thousands of stack snapshots at once. Here is how to read it:

**Each box is a function.** The box's label is the function's name.

**Boxes stack vertically to show the call chain.** The function at the bottom of a column called the one above it. So if you see `handleRequest` at the bottom and `parseResultSet` four boxes above it, you are looking at the call chain `handleRequest → ... → parseResultSet`. The bottom of the graph is where execution enters; the top of each tower is where the CPU was at leaf level.

**Width is time — the only rule that matters.** A box's horizontal width represents how much of the total profiled time was spent in that function and everything it called. A box that spans half the width of the graph means roughly half the time was spent in that subtree. A box that is two pixels wide means that function and everything it called consumed almost nothing.

**Left-to-right order within a row is arbitrary.** The horizontal position of a box does not encode time sequence — it does not mean "this happened before that." The x-axis is purely a packing mechanism. Different profiling tools may shuffle sibling boxes differently, and that is fine. The only thing the x-axis encodes is relative time via width.

These two rules — stack depth is on the y-axis, time-share is on the x-axis as width — mean that to find your bottleneck, you look for the widest bars. You do not look for the tallest towers. You scan horizontally for any box that is noticeably wide and appears near the top of its column, meaning it is not delegating all its time to something below it.

### Self-time versus total-time

Every function has two time numbers:

**Total-time** (sometimes called "inclusive time") is the time the function and everything it called consumed. This is what flame-graph width reflects. A function high in the call chain that calls ten expensive helpers will have a large total-time even if it personally does almost nothing.

**Self-time** (sometimes called "exclusive time") is the time the function spent executing its own code — not including any time inside functions it called. A function with high self-time is doing a lot of work directly, not just orchestrating others.

In a flame graph, a box whose width is large but whose children collectively fill almost all of that width has low self-time — it is delegating. A box whose width is large but whose children are narrow or absent has high self-time — it is doing the work itself. The second shape is what you are hunting for. It is the plateau: a wide, flat-topped region with short or no children. That plateau is where cycles are going without being passed further down the chain.

### The tall narrow tower versus the wide flat plateau

These two shapes carry completely different meanings and beginners frequently mix them up.

A **tall narrow tower** is a long vertical column of boxes, each one narrow. This means a deep call chain where each individual function is cheap. It might look visually dramatic — lots of boxes, lots of nesting — but if the whole column is narrow, it consumed very little total time. Chasing a tall narrow tower is the classic beginner mistake. It looks like a lot of work is happening, but the width says otherwise.

A **wide flat plateau** is a box (or a few stacked boxes) that spans a large horizontal fraction of the graph, with children that are either absent or much narrower. This is the shape of real work. The function is using a significant share of CPU cycles, and it is not passing them on to helpers. This is the target.

When you open a flame graph for the first time, train your eye to scan horizontally for width before you read any function names. Find the widest thing in the top half of the graph. Read its name. That is almost certainly where you should start.

### The two kinds of CPU profiler

There are two fundamentally different ways to build a CPU profiler, and the choice between them is a real engineering decision.

**A sampling profiler** works by interrupting the running program at regular intervals — say, every one millisecond — and recording the current call stack at each interruption. After profiling for thirty seconds, you have thirty thousand stack samples. The profiler aggregates them: functions that appeared in many samples consumed a large fraction of time; functions that appeared in few samples did not. The flame graph is built from these aggregated samples.

The key properties of a sampling profiler:

- **Low overhead.** Because the profiler only wakes up periodically and records a stack, the program spends very little extra time being profiled. Overhead is typically a few percent, sometimes less. This makes sampling profilers safe to run in production — cautiously, with care — or in a load-testing environment that needs to stay close to production behavior.
- **Statistical, not exact.** Because you are sampling, you might miss a function that ran briefly but was always between samples. Short-lived functions can be underrepresented. This is rarely a problem in practice because hot paths are, by definition, visited frequently, and frequent visitors show up in samples.
- **Does not distort the thing it measures.** Because the profiler is mostly out of the way, the code runs at near-normal speed. The timing you see reflects real behavior, not profiler-induced slowdown.

**An instrumenting profiler** works differently: it modifies the program — either by recompiling it with extra instructions, or by patching function preambles at runtime — so that every time a function is entered or exited, the profiler records a timestamp. After profiling, you have an exact log of every function call and its precise duration.

The key properties of an instrumenting profiler:

- **High overhead.** Recording every call entry and exit is expensive. On a hot path that calls many small functions, the profiler can add so much overhead that the program runs several times slower than normal.
- **Exact, not statistical.** You see every call, including very short-lived ones that a sampler would miss. This is useful for finding the precise call count of a function, or confirming an optimization reduced the call count.
- **Distorts the timing.** Because the program is running slower, the relative proportions can shift. A function that is normally a trivial 2% of runtime might appear as 15% because the overhead of recording its calls is disproportionate compared to its actual cost. This is called the observer effect. It is not a flaw you can calibrate away — it is structural. An instrumenting profiler tells you where the calls are; it does not always tell you accurately how long they take.

**When to use each.** Use a sampling profiler when you need a realistic picture of where time goes, when you are profiling something close to production load, or when overhead matters (you are profiling a live service, or a load test you want to stay accurate). Use an instrumenting profiler when you need exact call counts, when you are debugging a correctness issue involving unexpected call patterns, or when you are working with very short-lived functions that a sampler misses. For finding performance bottlenecks in production-like code, sampling is almost always the right default.

| | Sampling profiler | Instrumenting profiler |
|---|---|---|
| Overhead | Low — a few percent | High — can run several times slower |
| Precision | Statistical; can miss very short-lived calls | Exact; every call entry/exit recorded |
| Distorts the timing it measures? | No — near-normal execution speed | Yes — the observer effect |
| Best for | Production and production-like load | Exact call counts, correctness debugging, short-lived functions |

**Sampling trades exactness for honesty about timing; instrumenting trades overhead for an exact call log — default to sampling and reach for instrumenting only when you need precise counts.**

### What a memory/heap profiler answers

A CPU profiler answers: where are the cycles going? A memory profiler (also called a heap profiler) answers a different set of questions:

**What is allocating?** Which functions are requesting new memory from the heap, and how frequently? High allocation rates drive garbage collection work, which has CPU cost. Even if the objects are short-lived and are collected promptly, creating them at a very high rate causes the GC to run more often.

**What is retained?** Which objects are still alive and referenced, preventing the GC from reclaiming them? This is the question you ask when memory is growing over time. A leak is not fundamentally about allocation rate — it is about retention. Something is holding a reference that prevents collection.

A memory profiler produces an allocation trace (who allocated how much, and from what call chain) and a heap snapshot (what is live right now, organized by type or by the call chain that created it). The flame-graph format applies here too: a wide bar in an allocation flame graph means that code path is allocating a large share of total memory.

Memory profiling sets up Rung 8 of this ladder. For now, the key point is that the tool exists, it answers a different question than a CPU profiler, and you reach for it when your problem is "the process is using more memory than expected" or "the GC is showing up as a wide bar in the CPU flame graph."

### The before-and-after discipline

A profiler without before-and-after discipline is a curiosity, not a tool. Here is the failure mode: you profile a slow path, find a wide bar, spend a week optimizing it, deploy, and declare victory. But you never profiled again. You do not know if the bar actually shrank. You do not know if the time you removed from that function just moved into a different function — maybe a helper that was being short-circuited by the bottleneck and is now running fully. You feel like you won but you have no evidence.

The discipline is simple and non-negotiable:

1. Profile the slow path. This is your baseline. Save it.
2. Identify the widest bar (the hot spot). Form exactly one hypothesis about why it is wide.
3. Make one targeted change to address that hypothesis.
4. Profile the same path under the same conditions.
5. Compare. Did the bar shrink? By roughly how much? Did another bar grow in compensation? Is the overall time lower?

Step 5 is the one that closes the loop. Without it, you have done work, not engineering. The second profile is what converts a change into a confirmed improvement. It also catches the sneaky failure mode where you did optimize the wide bar but inadvertently enabled more work elsewhere — the overall path is no slower, and you would have never known if you hadn't re-profiled.

One important nuance: a profiler captures a statistical picture, not a deterministic one. Run the same path twice and the flame graphs will not be identical. Noise exists. This means a very small bar that shrinks by a tiny amount is ambiguous — you may be looking at run-to-run variation. A wide bar that shrinks by thirty or forty percent is unambiguous. Focus on changes large enough that noise cannot explain them.

---

## The Workflow (Copy This)

This is the profiling workflow. Follow these steps in order every time you profile something.

**Step 1: Reproduce the slow path under the profiler.**

You must profile the actual slow thing, not a cousin of it. If the slow path is "the API endpoint `/search` with a query returning five hundred results," that is what you run. If you profile it with a two-result query, you will get a flame graph of a fast path. Configure your profiler, then trigger the slow path repeatedly — enough passes to give the sampler enough samples to work with, usually several seconds of continuous execution or several hundred iterations of the operation.

Also verify that the workload is realistic. If production runs this endpoint under ten concurrent users, profile under something similar. A single serial invocation may give different relative proportions than a concurrent workload.

**Step 2: Capture the profile and save it.**

This is your baseline. Save the flame graph file or the profiler output. Label it with the date, the workload, and what you were measuring. You will need it for direct comparison in step 5. Do not rely on memory.

**Step 3: Find the widest bar.**

Open the flame graph. Do not read any function names yet. Scan horizontally. Identify the single widest bar in the upper half of the graph — meaning it is not just wide because it is the root function. That box is your hot spot. Note both its name and its approximate width as a fraction of the total.

If there are two or three bars of similar large width, note all of them, but rank them. You will address them one at a time.

**Step 4: Form one hypothesis.**

Read the hot spot's name. Look at its position in the call chain — what called it, and what it calls. Form a single, specific hypothesis about why it is wide. For example: "This function is serializing a large object on every request and the serialization is happening redundantly" or "This function is parsing a regular expression on every call instead of compiling it once."

Do not form multiple hypotheses at once. Do not act on anything other than the widest bar. Optimizing a narrow bar first is premature optimization — it is spending effort where the evidence says the work is not.

**Step 5: Change exactly that one thing.**

Make the smallest change that tests your hypothesis. If you think the regex is being recompiled every call, move it to a module-level constant. If you think serialization is redundant, cache the result. Keep the change targeted. Do not refactor adjacent code. Do not fix three things at once. You need to be able to attribute the outcome of step 6 to a single, understood cause.

**Step 6: Re-profile under identical conditions.**

Run the same workload, the same query, the same concurrency, against the same code path — but with your change applied. Capture a new profile. Save it with a new label.

**Step 7: Compare the before and after profiles.**

Open both. Does the bar that was wide in the baseline appear narrower in the new profile? By roughly how much? Is the overall time for the operation lower? Did a different bar grow to compensate?

If the bar shrank significantly and total time improved, you have confirmed the win. If the bar is about the same width, your hypothesis was wrong — the function is still doing the same amount of work for a different reason. Go back to step 4 and form a new hypothesis. If the bar shrank but total time did not change, you moved time somewhere else — look for what grew.

```mermaid
flowchart TD
    S1["1. Reproduce the slow path\nunder the profiler"] --> S2["2. Capture and save\nthe baseline profile"]
    S2 --> S3["3. Find the widest bar"]
    S3 --> S4["4. Form one hypothesis"]
    S4 --> S5["5. Change exactly\nthat one thing"]
    S5 --> S6["6. Re-profile under\nidentical conditions"]
    S6 --> S7["7. Compare before\nand after"]
    S7 -->|Bar shrank, total time improved| Done["Confirmed win"]
    S7 -->|Bar unchanged| S4
    S7 -->|Bar shrank but total time did not| Hunt["Look for what grew"]
```

**The workflow is a loop, not a line — an unchanged bar sends you back to step 4 to form a new hypothesis, not back to the drawing board.**

---

## Produce the Artifact

The lesson handle is: a flame graph (or profiler output) of a real slow path, the hot spot identified with annotation, a targeted change, and a second profile with annotation showing the bar shrank.

Here is the annotated report template. Fill it in as you complete each step.

```
## Profiling Report — [date] — [endpoint or operation name]

### Workload
- Path under test: [e.g., GET /api/search?q=example&limit=500]
- Profiler used: [e.g., py-spy, async-profiler, Node.js --prof, pprof]
- Profiler type: [sampling / instrumenting] — chosen because: [1 sentence]
- Profiling duration / iteration count: [e.g., 30 seconds of continuous load]

### Baseline Profile (Profile A)
- File / screenshot saved at: [path or label]
- Widest bar: [function name]
- Approximate width as fraction of total: [e.g., ~42% of sampled time]
- Call chain context: [caller → hot-spot-function → callee if any]
- Self-time vs total-time: [is the bar wide because of its own code, or its children?]

### Hypothesis
- One sentence: [e.g., "The JSON serializer is being called once per result item
  in a loop instead of once per response."]

### Change Made
- Description: [one paragraph — what was changed and why]
- Files modified: [list]
- No other changes made: [confirm yes/no]

### After Profile (Profile B)
- File / screenshot saved at: [path or label]
- Former hot spot width now: [e.g., ~11% of sampled time]
- Overall operation time: [baseline → after, e.g., p50 450ms → 280ms]
- Any new wide bars that appeared: [function name and width, or "none"]

### Verdict
- Bar shrank: [yes/no]
- Total time improved: [yes/no; by how much]
- Hypothesis confirmed: [yes/no]
- Next hot spot to investigate (if any): [function name and approximate width]

### Sampling vs instrumenting note
[One paragraph: which profiler type you used, why you chose it for this context,
and whether you would switch to the other type for a follow-up investigation.]
```

---

## Pitfalls

**Pitfall 1: Reading top-to-bottom and chasing the tall narrow tower.**

The tell: you spend time investigating a function deep in the call chain because there are many frames stacked above it, but the whole column is narrow — maybe five percent of the total width.

Fix: cover the function name labels with your hand and look only at width. Identify the widest horizontal extent anywhere in the graph before you read a single function name. Width first, names second. A tall narrow tower is visually dramatic but represents almost no time. A wide flat plateau is visually boring and represents where all the time actually is.

---

**Pitfall 2: Profiling a workload that does not match production.**

The tell: the flame graph looks clean, or the hot spot seems minor, but users are still complaining. Alternatively, the hot spot you find is something like "startup initialization" that production never pays because the server stays up.

Fix: before profiling, write down what the real slow case looks like — the query parameters, the data size, the concurrency level — and configure your profiling harness to reproduce exactly that. Profile against realistic data volume. A function that serializes a two-item result will look nothing like the same function serializing a five-hundred-item result.

---

**Pitfall 3: Using an instrumenting profiler in production and distorting the result.**

The tell: the profiler output shows a different distribution than you expected, or the slowdown during profiling is so severe that the service becomes non-functional. Some functions that are trivially cheap in real life appear huge in the profile because the overhead of recording their calls is disproportionate.

Fix: use a sampling profiler for production or production-like environments. Reserve instrumenting profilers for development environments where overhead does not matter, or for narrow investigations where you specifically need exact call counts. If you do use an instrumenting profiler, interpret its output as "call frequency and relative ordering" rather than "accurate wall-clock durations."

---

**Pitfall 4: Optimizing a bar that is wide but cold.**

The tell: you find a wide bar and make it faster, but it is a bar that only appears during startup or a rarely triggered code path. The hot request path you were investigating is not meaningfully faster.

Fix: verify that the wide bar is on the hot path — meaning it appears in every (or almost every) profile run of the slow operation, not just occasionally. If you can reproduce the slow path ten times and only two profiles show this bar as wide, it is not reliably on the critical path. Look for bars that are consistently wide across multiple profiling runs.

---

**Pitfall 5: Not re-profiling, so you never confirm the win.**

The tell: you made a change, the code feels faster in casual testing, and you ship it. Two weeks later someone asks how much it improved and you say "I think it was about forty percent faster" but you have no data.

Fix: re-profiling after every targeted change is not optional — it is the step that makes all the preceding work meaningful. Without profile B, you have no evidence the bar shrank, no evidence the overall time improved, and no way to know whether you accidentally shifted time into a different bottleneck. It takes a few minutes. Do it every time.

---

**Pitfall 6: Trusting a single profile run.**

The tell: you make a change, run one profile before and one after, and the after-profile shows an improvement. You ship. But the "improvement" was within the natural noise range of the profiler — a slightly different machine load, a cache that happened to be warm, a GC pause that hit during one run but not the other.

Fix: run three to five profiles of each state (before and after the change) and look at whether the pattern holds across all runs. If the wide bar was consistently wide across all baseline profiles and is consistently narrower across all after-profiles, you have a real signal. If it bounces around, the effect is smaller than the noise, and you should either look for a larger optimization or instrument with explicit wall-clock timers to measure the effect more precisely.

---

## Terms Used

- **Profiler** — a tool that observes a running program to report where it spends time or memory, replacing guesswork with evidence.

- **Flame graph** — a visualization of profiled call stacks where each box is a function, boxes stack to show the call chain, and width represents time spent; read left-to-right for the widest bars.

- **Hot path / hot spot** — code executed frequently and/or consuming a large share of time; the only worthwhile target for optimization.

- **Sampling profiler** — a profiler that periodically snapshots the call stack; low overhead and statistical, suitable for production.

- **Instrumenting profiler** — a profiler that records every function call; precise but heavy, and can distort the very timing it measures.

- **Self-time vs total-time** — self-time is time spent in a function's own code; total-time includes time in functions it called; flame-graph width reflects total-time.

- **CPU profiler** — a profiler that answers where processor cycles are being spent.

- **Memory/heap profiler** — a profiler that answers what is allocating memory and what is being retained; the tool for finding allocation hot spots and leak roots.

- **Call stack** — the chain of function calls currently active, from the entry point down to the running function; what profilers sample.

- **Retained memory** — memory still referenced and therefore not reclaimable by the garbage collector; growing retention is the signature of a leak.

---

## Going Deeper

**Read:** Search for introductory material on flame graphs by Brendan Gregg, who invented and popularized the format. His writing on the subject is the canonical plain-English explanation of what the visualization encodes and how to generate them across different runtimes. Look for his explanations of "off-CPU" flame graphs as well — they show where your program is blocked waiting rather than running, which is a different and equally useful view.

**Practice:** Pick any non-trivial endpoint in a project you work on. Attach a sampling profiler (py-spy for Python, async-profiler for JVM, `node --prof` for Node, pprof for Go). Generate a flame graph. Without looking at what the code does, find the three widest bars. Then look at the code. Did the wide bars match what you expected? The exercise of being surprised by the answer is the whole point.

**Practice:** Take a function you believe is slow and time it with a wall-clock measurement. Then profile it and find the wide bar. Make one targeted change to the wide bar. Measure the wall-clock time again. Compare the magnitude of improvement to what you would have predicted from the flame graph. Calibrating your expectation against the outcome is how the "measure first" reflex solidifies.

**Bridge to Rung 6:** Once you start profiling real production-like paths, you will encounter a particular wide bar that has nothing to do with your application logic at all. It will be something like `connect`, `handshake`, or `authenticate` — the cost of establishing a connection to a database or external service from scratch on every request. This cost is real, it shows up clearly in profiles, and the fix is not algorithmic — it is architectural. Connection pooling is how you amortize the setup cost across many requests so it appears in the profile as a near-zero bar instead of a wide one. That is the subject of Rung 6.
