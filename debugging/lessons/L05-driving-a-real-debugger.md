# Lesson 5 — Driving a Real Debugger

> **A print answers 'this value, this line, this once'; a debugger answers 'the whole state, now, and how it got here'.**

**Tier:** Intermediate  ·  **Lesson handle:** A recorded debugger session on a real bug: a conditional breakpoint stopping only on the failing case, a call-stack/scope walk to the wrong value, and one sentence on why a debugger beat a print here (or wouldn't have).

---

## Intuition

Picture a film editor trying to understand why a particular scene looks wrong. One approach: write down a note on a piece of paper every time an actor enters the frame — name, position, expression. You flip back through hundreds of notes afterward, squinting at the sequence. That is print-statement debugging. You scattered observations through the timeline, but you only captured what you thought to ask about in advance, and the notes are already cold by the time you read them.

Now picture the editor pressing pause. The film freezes on a single frame. Every actor is visible simultaneously: their positions, their expressions, what they are holding, who they are facing, and how they got to this position (the whole sequence of prior frames is still in memory). You can lean in and inspect any detail. You can press frame-advance once, then once more, watching exactly how the state evolves. You can press play, let the film run until the moment the scene breaks, and then pause again. That is a debugger.

The edit station does not replace your understanding of the story — you still need the hypothesis from Rung 4 to know *which* frame to pause on and *which* actor to inspect. But it gives you access to the full truth of a single moment, not just the fragments you remembered to ask about.

This lesson is about operating that edit station fluently. By the end you will set breakpoints that fire only on the case you care about, walk the call stack to find where a wrong value came from, and step through code at exactly the zoom level you need. You will also learn when to put the debugger down — because some films are better analyzed while they are running.

---

## What's actually happening

### What a debugger is, mechanically

A debugger is a process (or a protocol) that can suspend another process at an arbitrary instruction boundary and give you read/write access to its memory, registers, and call stack at that moment. In modern tooling this usually happens over a standardized protocol so that any editor can drive any language runtime — you are interacting with a live, paused snapshot of the program's execution state.

When you set a breakpoint, you are telling the debugger: "When execution reaches this location, pause before running the instruction there." The program runs at full speed until that moment, then hands control to you. Every local variable, every closure the current function captured, every frame on the call stack, every field of every object you can navigate to — all of it is readable. You are not looking at a log from the past; you are looking at the present.

### The five core capabilities (language-agnostic)

These exist in every serious debugger, regardless of language, IDE, or runtime. Learning them once means you can drive any debugger with a short ramp-up.

**Breakpoints.** A marker on a line (or a function entry, or a thrown exception) that pauses execution when reached. The most basic form. Set them where you want to inspect state; the program runs at full speed until it arrives.

**Step over / step into / step out.** How you move through paused execution (more on the distinctions below). These are the directional controls of the edit station.

**Call stack.** When paused, the call stack shows you every function currently active — from the bottom-level entry point up through the current frame. Each frame is a function that called the next one and has not yet returned. Clicking a frame shifts your view to that function's local scope and shows you the line of code that made the call.

**Locals and closure scope.** In the current (or selected) frame, you can see every variable in scope: local variables, function arguments, and any closed-over values from outer scopes. This is the "whole state" — not a value you remembered to log, but everything.

**Watch expressions.** An expression you type once; the debugger evaluates it continuously as you step. Useful for derived values, object properties several levels deep, or computed conditions. `user.cart.items.length > 0` evaluated at every step tells you whether the cart empties during the traversal.

### The fluency leap: conditional breakpoints and hit-count breakpoints

Here is the moment most developers jump from "I know what a debugger is" to "I actually use it." Imagine you are debugging a loop that processes ten thousand records, and the bug manifests only on the record with `id === 4173`. A plain breakpoint on the loop body fires on every iteration. Pressing Continue ten thousand times is not a workflow; it is punishment.

A **conditional breakpoint** attaches a predicate to the breakpoint. The program only actually pauses when the predicate is true. You set it once — `record.id === 4173` — and the debugger runs at full speed through the first 4172 iterations and stops exactly where you need it. This is not a minor convenience; it transforms the debugger from something you use on toy examples into something you use on real, data-heavy code.

A **hit-count breakpoint** is a simpler variant: pause only on the Nth time this line is reached. If you know the bug surfaces around the 500th invocation but not before, set a hit count of 500 and arrive there in one shot.

**Logpoints** (also called tracepoints) are a middle ground between print statements and breakpoints. They attach a message to a line and emit that message to the debug console when the line is reached — without pausing execution. You get the observability of print debugging without modifying source code, and without the restart that sometimes follows a source edit. Logpoints are especially useful when you want a trace across many calls but cannot afford the disruption of pausing on each one.

### Stepping altitude: controlling your zoom

Three stepping commands; each answers a different question.

**Step over** executes the current line and moves to the next line in the same function — without descending into any calls that line makes. Use it when you trust the called function and want to move forward at the current level of abstraction. This is your default; it keeps you zoomed out to the function you care about.

**Step into** descends into the first function call on the current line and pauses at its first instruction. Use it when you suspect the bug lives *inside* that call. You are zooming in. The call stack gains a new frame.

**Step out** runs the rest of the current function and pauses at the return site in the calling frame. Use it when you stepped into something and realized it is not where the bug is. You are zooming out. You do not have to step through every line of the function you entered; just step out and you are back at the caller, one frame up.

The practical rhythm is: step over to find the line where state goes wrong, step into that line, inspect, step out if you went too deep. You are adjusting your zoom level in real time, descending when suspicious and surfacing when a detour proves fruitless.

One trap: stepping into library or framework internals. If you step into a call and find yourself inside code you did not write — a standard library, a framework, a compiled dependency — step out immediately. These internals are usually correct; your hypothesis is about *your* code. Most debuggers let you configure "just my code" or "skip files from node_modules" to prevent accidental descent.

### The call stack as provenance

The call stack is not just a navigation aid — it is the answer to "how did execution arrive here?" Every frame represents a function that called the next one down. The top frame is where execution is paused. The frame below it is the function that called the top frame. Below that is whoever called that function, and so on down to the entry point.

When you click a frame in the call stack panel, the editor jumps to that function's source and shows you its local scope at the moment the call was made. This means you can walk upward through the call chain, inspecting state at each level, until you find the frame where the wrong value was introduced. The bug might be three or four frames below the symptom — the call stack lets you traverse that distance in seconds rather than adding print statements at every level.

### Attaching to a running process

Most people start the debugger by launching the program through the IDE's "debug" command. But you can also **attach** a debugger to a process that is already running — one you started from the command line, one that a test runner spawned, or even a remote server you connect to over a network socket. This matters when:

- Your program behaves differently when launched through the IDE versus the command line.
- The bug only surfaces after a long setup sequence you do not want to repeat.
- You need to debug a server process that is already serving requests.
- You want to inject the debugger after you have already triggered the problematic condition.

Attaching is a first-class workflow, not an advanced trick. Most runtimes support it natively.

### Debugging across async/await and callbacks

Asynchronous code introduces discontinuity into the call stack. When a function suspends at an `await` expression, it is not on the call stack; it is parked somewhere waiting for a promise to resolve. When it resumes, the call stack below it is different from the one that was present when the function started.

Modern debuggers handle this with an **async stack** (sometimes called a synthetic or virtual call stack). The debugger reconstructs the logical chain of async calls — the sequence of awaits that led to the current suspension point — even though the physical call stack only reflects the current microtask. This lets you trace back through async boundaries as though the code were synchronous. The async stack may be labeled separately or interleaved with the synchronous frames, depending on the tool.

When the async stack is missing or truncated, you lose provenance at the async boundary. In that case, a structured log at each async boundary (logged before `await`) can reconstruct the chain manually. This is one of several places where the debugger and logging are genuinely complementary rather than competing.

### The debugger vs. logging: a spectrum, not a rivalry

Treat these as tools on a spectrum, not opponents.

| Situation | Better tool |
|---|---|
| "What is the state of the whole object graph right now?" | Debugger |
| "What sequence of values did this variable take over a thousand calls?" | Logs |
| "Why did execution reach this point?" | Debugger (call stack) |
| "Did this event happen, and at what time?" | Logs |
| "Stop at the exact moment `x` becomes negative" | Conditional breakpoint |
| "How often is this code path hit in production?" | Metrics / logs |
| "Debug a race condition" | Logs (debugger changes timing) |
| "Understand a complex object's shape" | Debugger watch expression |

The practical rule: reach for the debugger when your question is "what is the state here and how did we get here?" Reach for logs when your question is "what happened over time, across many calls, in an environment I cannot pause?"

Logpoints blur the line usefully: they let you observe over time (like logs) without modifying source (like the debugger). When you are unsure which tool fits, start with a logpoint and escalate to a conditional breakpoint if you need to pause and inspect.

### When NOT to use the debugger

This is as important as knowing how to use it.

**Tight, high-frequency loops.** Pausing on every iteration of a loop that runs a million times per second is not practical. Use a conditional breakpoint to isolate the specific iteration, or add a counter and log a summary.

**Timing-sensitive races and concurrency bugs.** When a bug depends on two threads or two async tasks interleaving in a particular way, pausing one of them changes the timing — and often makes the bug disappear. This is the **observer effect** (the Heisenbug phenomenon, covered in Rung 7). Pausing changes the outcome, so your observations do not reflect the real behavior. For these bugs, logs and carefully designed stress loops are more reliable.

**Production systems.** You generally cannot pause a production process. Requests time out; SLAs break; other users are affected. Production debugging belongs to the observability toolchain — metrics, structured logs, distributed traces — covered in Rung 9.

**When the search space is too large for state inspection.** If a value is wrong but it could have been introduced at any of five hundred code locations across twenty files, inspecting state at one location tells you little about the others. For this class of problem — especially input minimization and regression localization — the binary search approach from Rung 6 is more efficient. Knowing that the debugger is the wrong tool for the current question is itself a sign of mastery.

---

## The workflow (copy this)

This is the step-by-step procedure to follow every time you sit down to debug with a debugger. It builds directly on the hypothesis from Rung 4.

1. **State the question you are trying to answer.** Write it down. "I believe `calculateDiscount` is returning the wrong value when `user.tier` is `'gold'` and `cart.total` exceeds 100." This anchors every subsequent decision.

2. **Identify the first location where you can observe the suspected wrong state.** This is where you set your first breakpoint. Choose the entry point of the function or block you are most suspicious of — not the line where the symptom surfaces, but the point where you can begin watching state evolve.

3. **Make the breakpoint conditional if you need to.** If the function is called many times and the bug only appears on a specific input, add a condition immediately. Do not use a plain breakpoint and press Continue repeatedly. Set `user.tier === 'gold' && cart.total > 100` and arrive in one shot.

4. **Run the program to the breakpoint.** Exercise the feature in the way that triggers the bug.

5. **Inspect the call stack.** Orient yourself before diving into locals. Which frame are you in? Who called this function? Is anything surprising about the chain of callers?

6. **Inspect locals and scope.** Check every variable in the current frame. Is anything already wrong at entry? Compare actual values to what you expected.

7. **Step over to find where state diverges from expectation.** Move line by line, checking the locals panel after each step. The moment a variable holds a wrong value that it did not hold on the previous step, you have found the line where the divergence occurs.

8. **Step into that line if the cause is not obvious.** Descend into the called function and repeat from step 5 in that frame. If you go too deep, step out and try a different angle.

9. **Use watch expressions for derived values.** If your hypothesis involves a computed property or a condition across multiple variables, add it to the watch panel so you see it update automatically.

10. **Confirm or falsify the hypothesis.** Does the state at the breakpoint match your prediction from Rung 4? If yes, step further to confirm the mechanism. If no, your hypothesis was wrong — return to the hypothesis step with what you now know.

11. **Record what you found.** Note the frame, the variable, the value, and how it got there. This becomes the "actual" entry in your scientific loop ledger and the starting point for a fix.

---

## Produce the artifact

Copy this template. Fill it in during or immediately after your debugging session.

```
DEBUGGER SESSION LOG
====================

Bug description (symptom observed):
  [e.g., "Order total shows negative for some gold-tier users"]

Hypothesis entering this session (from Rung 4):
  [e.g., "calculateDiscount returns wrong value when tier=gold and total>100"]

--- BREAKPOINT SETUP ---

File / line:          [e.g., discount.js:42]
Type:                 [ ] Plain   [x] Conditional   [ ] Hit-count   [ ] Logpoint
Condition (if any):   [e.g., user.tier === 'gold' && cart.total > 100]
Rationale:            [Why here? Why this condition?]

--- ARRIVAL ---

Triggered on input:   [Brief description of what you did to hit the breakpoint]
Call stack (top 4 frames, most recent first):
  1. [function name] — [file:line]
  2. [function name] — [file:line]
  3. [function name] — [file:line]
  4. [function name] — [file:line]

Anything surprising in the call chain?
  [e.g., "called via applyPromotions, which I didn't expect to be in the chain"]

--- STATE INSPECTION ---

Variable              | Expected value        | Actual value
--------------------- | --------------------- | -------------------
[e.g., user.tier]     | "gold"                | "gold"  ✓
[e.g., cart.total]    | > 100                 | 105.00  ✓
[e.g., multiplier]    | 0.15                  | 1.15    ✗  <-- WRONG

Watch expressions set:
  [e.g., "baseDiscount * multiplier" → evaluated to 120.75, expected ~15.75]

--- STEPPING TRACE ---

Step | Line | Action taken         | What changed / observed
-----|------|----------------------|----------------------------------
 1   | 42   | step over            | multiplier assigned from tierMap
 2   | 43   | step into tierMap()  | saw map lookup returning 1.15 not 0.15
 3   | 18   | inspect locals       | tierMap['gold'] = 1.15 (off-by-one: additive not multiplicative)

--- CONCLUSION ---

Hypothesis confirmed?    [x] Yes   [ ] No   [ ] Partially
Root cause:              [e.g., "tierMap stores the rate as 1 + fraction, but calculateDiscount multiplies by it directly instead of subtracting 1 first"]
Fix direction:           [e.g., "either change tierMap values to fractions (0.15) or change the formula to subtract 1"]

Why debugger beat print here (or wouldn't have):
  [e.g., "The tierMap object's structure only became visible when I stepped into the lookup — a print would have shown the final wrong value but not the intermediate map contents or that the root was in tierMap construction"]
```

The last line — "Why debugger beat print here (or wouldn't have)" — is the most important sentence in this artifact. It forces you to articulate the actual tradeoff, not just use the tool by default.

---

## Pitfalls

**Pitfall 1: Continue-spamming instead of using conditional breakpoints.**
The tell: you set a plain breakpoint in a loop body and press Continue dozens or hundreds of times, checking the locals panel each time, looking for the failing iteration.
Fix: as soon as you realize you need to hit Continue more than three or four times, pause and set a condition. If you know the discriminating value (an ID, an index, a flag), add it to the breakpoint immediately. If you do not know the discriminating value yet, add a logpoint to gather data about which iterations are interesting — then set the condition.

**Pitfall 2: Stepping into library internals and getting lost.**
The tell: you pressed step-into and found yourself inside a standard library, a framework's internal implementation, or compiled vendor code — dozens of files deep, with variable names you do not recognize.
Fix: press step-out immediately, or use "step out to frame" to jump back to your code. Then configure your debugger's "skip files" or "just my code" setting so this cannot happen automatically. The bug is almost certainly not in the standard library. Your hypothesis is about your code; keep yourself anchored there.

**Pitfall 3: Trusting stale watch expressions after compiler or runtime optimization.**
The tell: a watch expression shows a value that seems impossible given the line you just stepped over, or it shows `<optimized out>` or an unexpected `undefined` even though the variable clearly exists in the source.
Fix: some runtimes optimize away variables that are no longer needed by later code, or reorder instructions in ways that make source-line-to-instruction correspondence imprecise. Switch to a debug build configuration (no optimization) if your tool has one. If not, treat optimized-out values as "the runtime doesn't know" and move the inspection to an earlier point in the function where the value is still live.

**Pitfall 4: Using the debugger to investigate a race condition (observer effect).**
The tell: you set a breakpoint on a shared variable access, run the program, and the bug disappears — or the behavior changes in ways that make no sense given the code.
Fix: this is the classic Heisenbug. Pausing a thread or a task changes the scheduling, which changes whether the race manifests. Stop using the debugger for this class of bug. Switch to logging (which has low enough overhead that it does not substantially change timing), and read Rung 7 for the full toolkit: stress loops, lock-order analysis, and scheduler-aware instrumentation.

**Pitfall 5: Forgetting that attach is an option.**
The tell: you restart the program from scratch through the IDE every time you want to debug, even when the bug requires a long setup sequence to reach, or when the program behaves differently under IDE launch conditions.
Fix: learn your runtime's attach mechanism. For most languages, this is a configuration in the debug launch settings: instead of "launch," choose "attach" and specify the process ID or a port. Start the program the way it normally runs, trigger the conditions that approach the bug, then attach. You arrive in the live process without the artificial constraints of IDE-launched startup.

**Pitfall 6: Not recording what you found.**
The tell: you find something interesting in the debugger, think "I'll remember this," close the session, and three minutes later you cannot reconstruct exactly what the scope looked like or which frame held the wrong value.
Fix: fill in the session log (the artifact above) in real time, not afterward. The call stack and scope panes show you exactly what to record. A completed log also gives you a clean input to the fix step: you know the variable, the value, the frame, and the mechanism.

---

## Terms used

- **Debugger** — A tool (or protocol) that can suspend a running process at an arbitrary instruction boundary and expose its memory, call stack, and variable state for inspection and traversal.

- **Breakpoint** — A marker set by the developer on a source line (or function entry, or exception type) that causes the debugger to pause execution when that location is reached.

- **Conditional breakpoint** — A breakpoint that only fires when a developer-supplied predicate evaluates to true at that location — for example, `i === 4173` or `user.tier === 'gold'`. Allows precise targeting of a specific case within a loop or frequently-called function.

- **Hit-count breakpoint** — A variant of a conditional breakpoint that fires only on the Nth invocation of the breakpoint location, rather than a boolean predicate.

- **Logpoint / tracepoint** — A marker that emits a message (potentially including evaluated expressions) to the debug console when reached, without pausing execution. Provides print-style observability without modifying source code or requiring a restart.

- **Step over** — A stepping command that executes the current source line and moves to the next line in the same function, without descending into any called functions.

- **Step into** — A stepping command that descends into the first function call on the current line, pausing at that function's first instruction and adding a new frame to the call stack.

- **Step out** — A stepping command that runs the rest of the current function and returns control to the caller at the call site, removing the current frame.

- **Call stack** — The sequence of active function frames at a given moment of paused execution, from the most recently called function (top) down to the program's entry point (bottom). Each frame represents a function that has been called and has not yet returned.

- **Scope (local / closure)** — The set of variables visible within a given stack frame: local variables, function parameters, and any values captured by closures from outer scopes.

- **Watch expression** — A developer-defined expression that the debugger evaluates and displays continuously as execution steps, without the developer needing to re-type it after each step.

- **Attach (to a running process)** — Connecting a debugger to a process that is already running, rather than launching the process through the debugger from scratch. Requires the runtime to support a debug attachment mechanism (usually over a local socket or port).

- **Async stack / async boundary** — The reconstructed logical chain of asynchronous calls (awaits, promise resolutions) that led to a current suspension point, shown by the debugger as a synthetic call stack that spans async boundaries even though the physical call stack does not.

- **Observer effect** — The phenomenon where the act of observing or instrumenting a system changes its behavior — particularly relevant when a debugger's pausing alters the timing of concurrent code, causing a race condition to disappear or manifest differently.

- **Print / debug statement** — A direct write to standard output or a log from within source code, used to observe a variable's value at a specific point in time. Requires a source edit and (often) a restart.

- **Hypothesis** — A specific, falsifiable claim about the cause of a bug, formed in Rung 4's scientific loop, which the debugger session then tests.

- **Scientific loop** — The iterative cycle of observation, hypothesis formation, experiment, and falsification that structures systematic debugging (covered in depth in Rung 4).

- **Ledger (rule-in / rule-out notes)** — A running written record of hypotheses, evidence collected, and conclusions reached during a debugging session, used to avoid losing track of what has been confirmed or eliminated.

---

## Going deeper

**Read:** The documentation for your primary debugger's conditional breakpoints and logpoints. In VS Code's built-in debugger, right-click any breakpoint in the gutter to access these options — spending ten minutes exploring them here will pay off immediately. In browser DevTools, the Breakpoints panel has similar controls. Every debugger has them; they are usually one right-click away.

**Practice:** Take a bug you fixed recently with print statements and reproduce the debugging session using a debugger instead. Set a conditional breakpoint at the key location, walk the call stack, and fill in the session log artifact above. Then write the "why debugger beat print here" sentence honestly — even if the answer is "it wouldn't have been faster this time." The honest comparison builds your calibration about when to reach for which tool.

**Bridge to Rung 6:** The debugger's power is inspecting state at a specific moment with surgical precision. But precision requires you to already know roughly *where* to look. When the fault could live anywhere in a large codebase, or when it only surfaces on certain inputs from a large input space, inspecting one location at a time is too slow. Rung 6 introduces a different strategy: instead of looking more carefully at one place, halve the search space — shrink the failing input to its minimum form, and use `git bisect` to narrow a regression across hundreds of commits in logarithmic time. The two strategies are complementary: binary search gets you to the right neighborhood; the debugger then tells you exactly what is happening there.
