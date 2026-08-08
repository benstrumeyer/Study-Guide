# L08 — Reading Unfamiliar Code to Localize a Fault

> **You don't need to understand the whole system to find the bug**: work backward from the symptom, trace the data upstream, and corner the fault before you've read more than a fraction of the codebase.

**Tier:** Advanced  ·  **Lesson handle:** A fault-localization trail — a written record showing symptom → grep hits → data-flow upstream trace → git blame/pickaxe finding → the specific function or boundary where reality violated its contract.

---

## Intuition

Imagine you are a detective called to an unfamiliar house. A window is broken. Someone hands you a floor plan and says: "Read every room before you form a theory." That's obviously wrong. You don't memorize the floor plan. You look at the glass scattered *inside*, not outside — so the blow came from without. You look for scuff marks on the windowsill, mud tracked across the kitchen floor, a draught leading toward the back door. You follow evidence trails, not blueprints.

Now imagine the house is a large codebase. The broken window is a crash, a wrong value, a failing assertion. The floor plan is the source tree: tens of thousands of lines, unfamiliar module names, layers of abstraction, years of accumulated decisions. The beginner's instinct is to start reading at the top — "I need to understand the architecture first." That instinct will cost you hours before you've ruled out a single hypothesis.

The right move is to trace the mud.

Think of it another way: you are standing at a river's mouth, watching muddy brown water flow past. Somewhere upstream something disturbed the riverbed. You don't walk every tributary from source to sea. You walk *upstream* — staying with the main channel, sampling the water — until the water runs clear. The defect is between the last clean sample and the first dirty one. That boundary is where you start digging.

This lesson teaches you to trace mud.

---

## What's actually happening

### The trap: comprehension-first debugging

When you open a codebase you didn't write, the natural human response is anxiety followed by over-ambition. "Let me understand the architecture." You open the README, you read module headers, you skim class hierarchies. Twenty minutes later you have a fuzzy mental model of the system and still haven't touched the symptom. This is not debugging — it's reconnaissance without a target.

The discipline of fault localization says: **you do not need to understand the system to find the bug. You need to understand a narrow corridor through the system — the path the fault traveled.** Full comprehension comes *after* you've cornered it, and even then you only need to understand the corner it's in.

### Three strategies for working backward from a symptom

There is no single method that works every time. The three strategies below are not exclusive — in practice you blend them. But it helps to name them because each has a different starting point.

**Strategy 1: Grep for the error string.**
Every error message, every assertion failure string, every log line has to be produced somewhere. That production site is your first anchor in unfamiliar territory. You grep for the exact text. You find the function that emits it. Now you know where the fault *surfaces*. That is not necessarily where the fault *lives*, but it's a beachhead.

**Strategy 2: Call-graph tracing.**
From the production site you ask two questions: who calls this function (callers, upstream), and what does this function call (callees, downstream)? You trace outward in both directions until you find the boundary where a value enters the system or where the logic takes a wrong turn. This is navigating the call graph — not reading it completely, but walking the single path the bug traveled.

**Strategy 3: Data-flow tracing.**
This is the most powerful strategy when the symptom is a wrong value rather than a crash or an exception. You identify the specific piece of data that's wrong — a field, a variable, a record — and you walk backward: where was this value last used correctly? Where was it first wrong? The defect is in between. You are following the data's biography, not the code's structure.

These strategies are not alternatives: they are phases. You typically grep first to find an anchor, then use the call graph to orient yourself, then switch to data flow once you've identified the specific value that's misbehaving.

```mermaid
flowchart TD
    A["Symptom observed<br/>(error, wrong value)"] --> B["Grep the exact error string<br/>or field name"]
    B --> C{"Hit found?"}
    C -->|"No"| D["Broaden the search,<br/>check interfaces/callbacks"]
    D --> B
    C -->|"Yes"| E["Trace call graph from a<br/>known entry point toward the hit"]
    E --> F{"Is the symptom a wrong value<br/>rather than a crash?"}
    F -->|"Yes"| G["Switch to data-flow tracing:<br/>walk upstream to last-correct point"]
    F -->|"No"| H["Read signatures at the<br/>suspect boundary"]
    G --> I["Fault pinned to a function<br/>or boundary"]
    H --> I
```

*Backward-from-symptom tracing blends the three strategies in sequence rather than picking one — grep gives the anchor, the call graph gives the corridor, data flow gives the exact boundary.*

### Grep: finding the anchor

`grep` (and its faster equivalent `ripgrep`, invoked as `rg`) is your first instrument in unfamiliar code. You are not reading — you are searching for a literal string that you know exists.

The error message is the most reliable anchor. If the symptom is `"invalid user ID format"`, you grep the entire codebase for that string. If it appears in one place, you've found where the error is raised. If it appears in a test, you've found a test that was written to catch exactly this case — which means someone anticipated it, which means there's a contract being violated.

From the grep hit you look at the surrounding function. You note what it receives and what it checks. You note the condition that triggers the error. That condition is your hypothesis: something upstream is producing a value that fails that condition.

Grep is also useful in the reverse direction. If you know a variable name or a field name, you grep for all assignments to it. In most codebases, a field is assigned in only a handful of places. Each assignment is a candidate for the source of the corruption.

One discipline worth internalizing: **grep for the exact string first, then broaden.** Don't start with a fuzzy keyword. Start with the most specific string you have, because that string was written by a human who wanted it to be findable.

### Call-graph tracing

A call graph is the directed network of function calls: A calls B, B calls C, and so on. In a dynamic language you often can't see this graph completely — function references can be stored in maps, passed as callbacks, generated by decorators. But you don't need the complete graph. You need the path the bug traveled.

The technique is to pick an entry point — a function you can identify as either the source of the problem (based on grep) or the known-good boundary of the system (a public API, a route handler, a queue consumer) — and trace inward toward the failure.

When you trace calls, you are not reading function bodies line by line. You are reading function *signatures* and *call sites*. A function signature tells you what it expects and what it promises. A call site tells you what it receives and what it does with the return. You are looking for a mismatch: something passed that violates the callee's expectation, or something returned that violates the caller's assumption.

In practice this looks like: open the entry-point function, read its signature, find the call to the next function in the chain, open that function, read its signature, and so on. You are following a thread through a tapestry — you only need to see the one thread.

When you can't determine the path forward (because the call is indirect — a callback, an interface, a generic handler), you pivot to grep. You grep for where the interface is implemented, or where the callback is registered, or where the handler is invoked. This is "grep as a substitute for an IDE's jump-to-definition."

### Data-flow tracing

Data-flow tracing is the most surgical technique when the bug manifests as a wrong value rather than an explicit error.

The starting question is: **at what point in the code is this value observably wrong?** This is your first sample. Find the earliest point in execution where the value is wrong — not where you notice it's wrong, but where it first becomes wrong. Then find the most recent point where it was correct. The defect lives in between.

This is the upstream/downstream metaphor made concrete. "Upstream" means closer to where the value was produced or received. "Downstream" means closer to where it's consumed or displayed. You walk upstream from the first-wrong sample until you find the last-correct sample.

To do this in practice you need to either instrument the code (add temporary print statements or logpoints) or run the code in a debugger with watch expressions. You are not reading the code passively — you are interrogating it. Place an assertion or a log at each checkpoint in the data's journey. Run it. The assertion that fires last before things go wrong is your refined upstream boundary.

The discipline here is to be systematic, not clever. Don't try to guess where the data is corrupted. Sample it. Binary-search the range if the data path is long. The data can't lie.

### Reading at altitude

When you open an unfamiliar module, resist reading top to bottom. Instead, read at altitude first.

At high altitude you skim: what are the exported names? What are the major data structures? What are the module's dependencies (imports/requires)? This gives you a mental map in thirty seconds — not a deep understanding, but a sense of what this module *is*: is it a repository, a validation layer, a protocol parser, a worker?

From that altitude you can identify the specific function you care about and descend into it. Read that function carefully: its signature, its preconditions, its side effects, its error paths. Read the functions it calls at one level of depth (their signatures, not their bodies). That is usually sufficient to form a hypothesis.

The anti-pattern is to read linearly from the top of a file because it feels thorough. It isn't thorough — it's unfocused. The function you need is probably in the middle of the file, and reading the first hundred lines first wastes time and clutters your working memory with irrelevant context.

Think of it as using a map vs. reading a novel. You read a novel from page one. You use a map by orienting yourself (the red dot that says "you are here") and then tracing your specific route. Code is a map, not a novel.

### Version control as a map of intent

The codebase as it exists today is the product of every change ever made to it. Version control preserves that history, and that history is a map of *intent*: why was each line written, who wrote it, what were they trying to accomplish?

Two tools are essential here.

**`git blame`** annotates every line of a file with the commit hash and author that last changed it. When you're looking at a suspicious piece of logic, blame tells you when it was introduced. If a line was changed two weeks ago and the bug report came in two weeks ago, that's a lead. You open the commit, read the diff, read the commit message, and often the bug is right there — a well-intentioned change that introduced an edge case.

The important discipline with blame: **read the commit message and the full diff, not just the line.** A line shown in isolation can look correct. In the context of what the author was trying to do, a violation becomes obvious.

**`git log -S`**, known informally as the "pickaxe," searches the commit history for commits that added or removed a specific string. If you know the name of a function, a constant, an error message, or a field, you can find every commit that touched it. This is more powerful than blame in one respect: blame only shows you the *most recent* change to a line, but the pickaxe shows you the entire history of every time a particular string entered or left the codebase.

The pickaxe is most useful when a line looks correct in isolation but a bug was introduced by removing something — a check, a guard, a fallback — rather than adding something wrong. Blame won't show you what used to be there. The pickaxe will show you the commit that removed it, and the diff will show you what was lost.

Together, blame and the pickaxe answer the question: "What happened to this part of the code, and why?" That's the intent map.

### Contracts: tests and types as documentation

In any well-maintained codebase, the intended behavior of a module is documented in two machine-readable ways: its type signatures and its tests.

A **type signature** is a contract expressed in the language itself. It says: this function takes a value of this shape and returns a value of that shape. When a bug is a type mismatch — a null where a non-null was expected, an integer where a string was required, an array where a scalar was assumed — the type signature shows you exactly where the contract was supposed to be enforced. In statically typed languages the compiler finds these; in dynamically typed languages you find them at runtime or in optional type annotations.

```typescript
// The contract, in the signature:
function applyDiscount(order: Order, code: CouponCode): Order

// What actually got called at the crash site:
applyDiscount(order, undefined)
// TypeScript would catch this at compile time — but a `.js` call site,
// or a `code as any` cast upstream, lets `undefined` slip through.
```

*The signature says what's promised; grep the call sites for where reality stops matching it.*

**Tests** are contracts expressed as executable specifications. A test that says "given input X, the function returns Y" documents the author's understanding of the function's behavior. When you're in unfamiliar code, the tests are often the fastest way to understand what a function is supposed to do. They show you the happy path, the edge cases, the error cases. A bug is often visible as a test that almost covers the failing case but not quite — the test says `userId >= 0` is valid, and someone passed a string.

When you find the suspected function, read its tests before you read its implementation in detail. The tests tell you what the function is supposed to do. The implementation tells you what it actually does. The delta between those two things is often the bug.

### Isolate before comprehending

The discipline that separates a systematic fault localizer from a haphazard one is this: **you commit to pinning the fault to a specific function or boundary before you try to understand why the code is structured the way it is.**

It is very tempting, in unfamiliar code, to stop and understand interesting things you encounter. "Oh, this is a custom event system — I should understand how it works." "This module has an unusual caching layer — let me read it." This is curiosity doing its job. But in the middle of a debugging investigation, curiosity is the enemy of progress.

Write down what you find interesting but don't understand. Come back to it after the fault is localized. The investigation has a goal: find the specific function that violates its contract. Everything else waits.

When you have pinned the fault to a function or a boundary — "the bug is in this function, it receives a value that should be non-null but is null here because the caller at line X doesn't check for the null case" — *then* you can expand your understanding. The fault is cornered. Now you can understand the surrounding context as much as you need to fix it correctly.

---

## The workflow (copy this)

1. **Reproduce the failure.** Run it, get the error message, the log output, the wrong value. Write down the exact symptom. You need a reliable trigger before you trace anything.

2. **Grep for the error string.** Search the entire codebase for the exact text of the error message or the identifier of the wrong value. Find where it's produced. This is your anchor.

3. **Identify your entry point.** From the anchor, find the nearest known-good boundary: the route handler, the queue consumer, the public API method, the test that exercises this path. This is where you start tracing.

4. **Trace the call graph toward the failure.** From the entry point, follow function calls toward the anchor. Read signatures, not full bodies. At each step, ask: what value is passed in? What is returned? Is there a mismatch?

5. **Switch to data-flow tracing when you find a suspicious value.** Once you identify a value that looks wrong, switch modes. Find where it's first consumed incorrectly and walk backward (upstream) to where it was last correct. Instrument with temporary logs or breakpoints if necessary.

6. **Consult git blame on the suspect lines.** When you've narrowed to a function or a few lines, run blame. Look at when each suspicious line was last changed. If the timing matches the bug report, open the full commit and read the diff.

7. **Use the pickaxe for removals.** If the code looks like it should work but doesn't, search for a guard or check that might have been removed. `git log -S <relevant-string>` shows commits that added or removed that string. Look for a removal that left the code unprotected.

8. **Check the contract.** Read the function's type signature and its tests. Identify what the function promises. State explicitly where reality diverges from that promise.

9. **Pin the fault to a specific location.** Write down: "The fault is in [function/file], which receives [value] at [call site]. It should [expected behavior] but [actual behavior]. The contract it violates is [contract]."

10. **Only then read for full understanding.** Once the fault is localized, expand your reading to understand why the code is structured the way it is, what the correct fix is, and whether the fix has side effects.

---

## Produce the artifact

The artifact for this lesson is a **fault-localization trail** — a written record of how you cornered the fault. The purpose is threefold: it disciplines your investigation (you can't skip steps you've committed to documenting), it provides a paper trail for reviewers, and it becomes the basis of a bug report or postmortem.

```
## Fault Localization Trail

### Symptom
- Error message / wrong value / unexpected behavior:
  [exact text]
- Observed when:
  [reproduction steps — minimal]
- Environment:
  [version, platform, config]

### Grep anchor
- Search string used:
  [exact string you grepped]
- Hits found:
  [file:line for each relevant hit]
- Production site (where error surfaces):
  [file:line:function]

### Call-graph trace
Entry point:
  [file:line:function] — reason chosen:

Trace steps (each: function name, file:line, what it passes in / returns):
  1. [function] called at [file:line] — passes [value], returns [value]
  2. ...
  3. [function] — this is where the suspicious value first appears

### Data-flow trace
- Value being tracked:
  [variable name and type/shape]
- Last known-correct point:
  [file:line — why correct here]
- First known-wrong point:
  [file:line — how verified]
- Candidate corruption site:
  [file:line — what operation is performed on the value here]

### Version-control investigation
- git blame finding:
  [file:line changed by commit <hash> on <date>]
  Commit message: [text]
  Diff summary: [what changed]
- git log -S finding (if applicable):
  String searched: [string]
  Relevant commit: <hash> on <date>
  Change: [added / removed what]

### Contract analysis
- Function under suspicion:
  [function name, file]
- What the type signature / tests say it should receive:
  [description]
- What it actually received in this case:
  [value]
- The violated invariant / contract:
  [explicit statement]

### Fault pinned to
Function: [name]
File: [path]
Line range: [N–M]
Root cause (one sentence):
  [The function / caller does X when it should do Y, because Z]

### Recommended fix (brief)
  [What to change and why]

### Open questions for full fix
  [Side effects, related callsites to check, tests to write]
```

Fill this in as you go, not after the fact. The act of writing forces precision: you can't write "the value looks wrong here" without committing to what "wrong" means. That commitment is what separates a hypothesis from a guess.

---

## Pitfalls

**Pitfall 1: Trying to understand the whole system first.**
The tell: you've been reading for 30 minutes and haven't looked at the symptom yet. You can describe the high-level architecture but you haven't touched the error message.
Fix: Start with the symptom. The first thing you do is grep for the error string. Everything else is secondary until you have an anchor.

**Pitfall 2: Reading top to bottom.**
The tell: you open `index.ts` (or `main.py`, or `App.java`) and start reading from line 1.
Fix: Use altitude. Skim for exports and major data structures, identify the function you need, descend into it. You are using a map, not reading a novel.

**Pitfall 3: Ignoring version history.**
The tell: you stare at a piece of logic trying to figure out why it exists or why it's broken, without checking blame or the pickaxe.
Fix: When a line or function looks suspicious, run blame before forming a theory. The commit message often explains why the line exists, which tells you immediately whether the intent was correct and the implementation is wrong, or vice versa.

**Pitfall 4: Trusting comments over code.**
The tell: you read a comment that says "this function returns null-safe values" and stop checking the implementation.
Fix: Comments document intent; code documents behavior. When they conflict, code wins. Always verify a comment's claim by reading the implementation. Particularly watch for comments that were written for an older version of the function that has since been changed — the comment is no longer accurate, but nobody updated it.

**Pitfall 5: Chasing the symptom's location instead of the data's origin.**
The tell: you find where the error is raised, conclude the bug is in that function, and start trying to fix it there.
Fix: The place an error is raised is where the error is *detected*, not where the error was *introduced*. The detection point is your anchor, not your target. Work upstream from it — find where the data was last correct, and the defect will be between there and the detection point.

**Pitfall 6: Not using the type system or tests as a map.**
The tell: you read an implementation trying to understand what values are valid, instead of reading the type annotations and unit tests first.
Fix: Before you read an implementation, read its type signature and its tests. They tell you what the function is supposed to do in 30 seconds. The implementation tells you what it actually does. That gap is often the entire story of the bug.

---

## Terms used

- **Call graph**: The directed network of function-call relationships in a program — A calls B, B calls C. When tracing a fault, you walk the call graph to find where a bad value enters or where a wrong decision is made.

- **Contract / invariant**: A promise a function or module makes about its inputs, outputs, and behavior — often expressed as a type signature, a precondition check, or a test. A bug is frequently a place where reality violates a contract.

- **Data flow / data-flow tracing**: The path a value takes through a program — from where it's produced (assigned, received, computed) to where it's consumed (read, passed, returned). Tracing data flow means following a specific value upstream until you find where it changed from correct to incorrect.

- **Entry point**: A well-defined place where execution enters a subsystem — a route handler, a message consumer, a CLI command handler, a public API method. Using a known entry point as your starting position for call-graph tracing gives you a fixed upstream anchor.

- **git blame**: A git command that annotates each line of a file with the commit and author that last changed it. Used to find when a suspicious line was introduced and why.

- **git log -S / pickaxe**: A git command (`git log -S "string"`) that searches commit history for commits that added or removed a specific string. Especially useful for finding when a guard, check, or value was removed.

- **grep**: A tool that searches file contents for a pattern (exact string or regular expression) and reports matching lines and their locations. The primary instrument for finding an anchor in unfamiliar code.

- **Type signature**: The formal declaration of a function's input types and return type. Serves as a machine-readable contract; reading it tells you what the function expects and promises before you read its implementation.

- **Code reading altitude**: A metaphor for how broadly or narrowly you're reading. High altitude means skimming module structure and exports (fast, low detail). Low altitude means reading a specific function line by line (slow, high detail). Effective fault localization alternates between altitudes rather than staying at one level.

- **Upstream / downstream**: Directional terms relative to data flow. Upstream means closer to where a value was produced; downstream means closer to where it's consumed or displayed. You trace upstream from the fault to find the source.

- **Symptom**: The observable sign that something is wrong — a crash, an error message, a wrong value, a test failure. The symptom is where you start; the cause is what you're looking for. They are almost never in the same place.

- **Cause vs. root cause**: The immediate cause is the specific line or operation that produces the wrong result. The root cause is the deeper reason that operation exists or was reached — a design decision, a missing guard, a violated assumption. Fault localization finds the immediate cause; a good fix addresses the root cause.

- **Differential diagnosis**: The practice of maintaining multiple hypotheses simultaneously and ruling them out by evidence rather than committing to the first plausible theory. In unfamiliar code this means not concluding "it must be the caching layer" after one grep hit — keep the call graph and data flow investigations running until one hypothesis survives.

- **Regression**: A bug introduced by a change — the code used to work correctly and now doesn't. The git blame / pickaxe workflow is specifically designed to find the introducing change of a regression.

---

## Going deeper

**Read:** After localizing the fault, the practice of writing it up formally — the violated contract, the git history of the change, the test that should have caught it — is the first step toward what Rung 10 calls a blameless postmortem. It converts a one-time investigation into institutional knowledge.

**Practice:** Take a bug report from a project you've never contributed to (open-source projects with good issue trackers are ideal) and run this workflow from scratch. Time yourself. Note where you got stuck. The sticking points tell you which of the six strategies you're underusing.

**Bridge to Rung 9:** Everything in this lesson assumes you can run the code locally, read its source, and pause its execution with a debugger. Rung 9 removes those assumptions. In production, you often cannot reproduce the failure locally — it only manifests under specific load, with specific data, in a specific environment. You cannot pause execution. The codebase may span dozens of services. The question Rung 9 answers is: how do you localize a fault when the only evidence available is the data the system emitted while it was failing — metrics, structured logs, and distributed traces? The skills you've built here (working backward from a symptom, tracing data flow, reading contracts) transfer directly. What changes is the *instruments* you use: instead of grep and a debugger, you use log queries, trace correlation by request ID, and metric anomaly patterns. But the logic of upstream tracing — find where the data is wrong, walk toward where it was last right — is exactly the same.
