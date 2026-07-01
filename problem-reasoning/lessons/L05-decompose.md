# Rung 5 — Decompose: Break the Problem into Solvable Parts

> **A good decomposition is most of the solution**: carve a too-big problem at its real joints into parts you can reason about, track which parts are coupled, and attack the riskiest part first — so a fatal flaw surfaces on day one, not day thirty.

**Tier:** Intermediate  ·  **Lesson handle:** A decomposition of one big problem into named parts, each marked independent or coupled (to which part), with the single riskiest part identified and a reason why.

---

## Intuition

Picture a butcher and a novice standing in front of the same animal carcass. The novice picks up the cleaver and hacks — bone splinters, meat tears, the resulting chunks are ragged and uneven. She's working hard but fighting the animal's structure the whole way. The butcher sets the cleaver down, runs a finger along a seam, finds the joint, and separates the shoulder from the rib in a single clean pull. No splintering. The pieces come apart the way the animal was already organized.

That's decomposition. The animal already has joints — natural separation points where different systems meet and can be pulled apart without breaking either side. The novice ignores the joints and invents her own cut lines. She produces pieces that look like parts but aren't: they're arbitrary chunks that don't map to anything structurally meaningful. Reassembling them is hard because they don't snap back together cleanly.

When you face a problem too large to hold in your head at once, you're doing the same thing. You need to cut it into pieces. The question is where you cut. Arbitrary cuts — "I'll do the frontend piece, then the backend piece" with no analysis of whether that's where the problem actually separates — produce parts that fight each other. One part's answer constrains another in ways you didn't anticipate. You finish the frontend, start the backend, and discover the contract between them was never defined.

Carving at the joints means finding where the problem already separates. Where do responsibilities genuinely differ? Where does one stage of the work complete before another begins? Where are the failure modes distinct? Those are the seams. Cut there.

Here's the second half of the butcher analogy that most people miss: a butcher doesn't just cut — she knows which cut to start with. A shoulder roast can hang in the refrigerator; a liver cannot. She does the time-sensitive cut first. Problem decomposition has the same logic: parts aren't equally urgent or risky, and the order you attack them matters as much as how you cut them.

---

## What's actually happening

### Why decomposition is necessary

Most interesting problems arrive as one undifferentiated blob. "Build a system that ingests data from our partners, normalizes it, stores it, and makes it queryable." That's not a problem you can sit down and solve — it's a region of problems. Your brain can't hold all the moving pieces simultaneously, can't reason about the storage design while also reasoning about the ingestion contract, can't evaluate the query layer's trade-offs while also evaluating the normalization logic.

Decomposition is cognitive chunking. You convert one problem your brain can't hold into several problems your brain can. Each chunk can be reasoned about, estimated, assigned, prototyped, or delegated independently. The whole becomes tractable through its parts.

But decomposition is not automatically correct. A bad decomposition — one that cuts at arbitrary rather than natural seams — produces parts that have hidden dependencies, leave gaps (cases that no part handles), or overlap (cases that two parts handle inconsistently). A bad decomposition doesn't simplify the problem; it just hides the hard parts in the interfaces between chunks.

### Axes of decomposition

The central skill is choosing the right axis for a given problem. There are several common axes, and the right one depends on the problem's structure.

**By stage (pipeline):** If the work flows in sequence — raw input transformed into processed output — decompose by the stages in that pipeline. Parse, validate, transform, write. Each stage takes the output of the previous one as its input. This axis works naturally when the problem has a clear "flow" direction and each stage has a different job. The seam between stages is the data contract: what shape does one stage emit, and what shape does the next expect?

**By component (responsibility):** If the system has distinct responsibilities that operate in parallel — auth, storage, routing, scheduling — decompose by component. Each component owns a domain; the seams are the interfaces between them. This axis works naturally when different pieces of the system have genuinely different invariants. The auth layer cares about identity. The storage layer cares about durability. Mixing those concerns in one chunk makes each harder to reason about.

**By case (scenario):** If the problem has structurally different outcomes — a happy path and several failure modes, or several user types with different flows — decompose by case. Handle the normal case. Handle the case where the upstream is down. Handle the case where the input is malformed. This axis forces you to be explicit about error handling and edge cases, which often contain most of the real engineering complexity.

**By uncertainty (risk):** This is less a decomposition axis and more a sequencing principle, but it deserves its own heading. Some parts of the problem are well-understood; others are genuinely unknown territory. The right axis for decomposition is often determined by where the risk lives. Decompose so the riskiest part is isolated as its own chunk — not buried inside a larger chunk alongside easier work. You want to be able to attack the uncertainty directly.

**The wrong axis:** The most common mistake is decomposing by team or by comfort rather than by the problem's actual structure. "I'll do the database part because I know databases; you do the API part because you know APIs." That's an organizational decomposition, not a problem decomposition. The problem's real seams may not align with your team's skill distribution, and forcing the cut there leaves the actual hard part — often sitting at the boundary between database and API — unassigned to anyone.

### Spectrums, not binaries

Decomposition quality isn't binary. It exists on a spectrum from "perfect natural joints" to "completely arbitrary hacks." Most real decompositions are somewhere in the middle. The goal isn't a perfect decomposition before you start — it's a decomposition good enough that you can make forward progress and revise as you learn.

You will often start with a rough decomposition that reveals a better one. You cut the problem into three parts, start working on the first, and realize that two of your three parts share a concern you hadn't noticed. You merge them or introduce a fourth part that handles the shared concern. This is normal. Decomposition is iterative. The first cut is not the final cut.

What makes a decomposition "good enough"? Three properties: the parts together cover the whole problem (no gaps), no case belongs to two parts (no meaningful overlaps), and each part is small enough to reason about individually. The third property is the most subjective and the most context-dependent — what's "small enough" depends on how uncertain the territory is and how much of it you can hold in your head at once.

### Coupling: the hidden cost of dependencies between parts

Independent parts can be tackled in any order. Finish one, start the next, hand one to a colleague, or tackle both in parallel. The work on one doesn't constrain the work on another.

Coupled parts are different. One part's solution constrains what's possible in another. If your storage design determines the shape of your query API, those two parts are coupled — you can't fully design the query API until you've decided something about storage. If your normalization logic determines the output schema, and your write logic depends on the output schema, normalization and writing are coupled.

Coupling isn't inherently bad — some problems genuinely have coupled parts, and that coupling is real structure you need to respect. But unrecognized coupling is dangerous. You work on two parts as if they were independent, complete them both, and then discover they don't fit together. The storage design assumes records are addressed by a generated ID; the query API was built assuming a natural key from the source system. Integrating them requires rewriting one or both.

The discipline is to identify coupling up front, even roughly. Mark each part: "independent" or "coupled to X." For coupled parts, decide which one to tackle first and what decision it must make that the other depends on. That decision — the interface contract between coupled parts — is itself something to make explicit and verify early.

### Risk-first ordering: brutal arithmetic

Once you have a decomposition, you have a sequencing decision. You can attack the parts in any order — and most people, unconsciously, attack them in the order that feels most productive. They start with the parts they understand, the parts where they have prior art, the parts that are satisfying to complete.

This is a trap.

Consider the arithmetic. You have a project with five parts. Four parts are well-understood; one is genuinely uncertain — you don't know if the approach will work, or if the underlying constraint is actually there, or if the required integration will do what you need. If you do the four easy parts first, you've spent four-fifths of the project on work that may be invalidated when you hit the hard part and discover it doesn't work. That's the scenario where you're two weeks in, the demo is polished, and you discover the core technical bet was wrong. There's nothing recoverable from that position that doesn't involve starting over or dramatically descoping.

Now reverse the order. Attack the uncertain part first — not to complete it, but to discover whether the approach is viable. Run a spike: a focused, time-boxed investigation whose only goal is to resolve the uncertainty. Can the API handle our throughput? Does the vendor's data actually arrive in the format they documented? Can we render this geometry in the browser without dropping below a usable frame rate? You don't need to finish the implementation; you need to find out whether the core bet holds.

If the spike fails — if the approach doesn't work — you've discovered that on day one, when the cost of changing direction is minimal. You have all the remaining time to find a different approach, rescope, or stop the project before pouring resources into it.

If the spike succeeds, you've validated the riskiest assumption and can proceed with confidence. The remaining easy parts can be done in any order.

The brutal arithmetic is simple: discover fatal flaws as early as possible. Every day you spend on easy parts before validating the hard part is a day you've borrowed against a bet that might not pay off.

### Recombination: the parts must reassemble into the whole

A decomposition that doesn't reassemble into the whole is a failed decomposition. You can have beautifully reasoned, individually correct parts that still don't compose into a working solution because the interfaces between them were never defined.

The key check is: for every pair of parts that need to interact, what is the contract between them? What does one emit that the other consumes? What are the types, the error behaviors, the sequencing assumptions?

A useful heuristic borrowed from set theory (without the jargon overhead): the parts should together cover the full problem space, with no case left unaddressed and no case ambiguously owned by two parts simultaneously. Gaps are cases no part handles. Overlaps are cases two parts handle differently, creating inconsistency.

Gaps are especially dangerous because they're invisible until someone hits them. You build a system, it works for every test case you tried, and then a real user hits a case that falls between the seams of your decomposition and the system either crashes or silently does nothing. Finding gaps before implementation means explicitly asking: "Is there any input, state, or scenario that doesn't belong to any of my parts?" Walking through the case decomposition axis (happy path, each distinct failure mode, edge cases) is the most reliable way to surface them.

---

## The workflow (copy this)

1. **State the whole problem in one sentence.** Before decomposing, make sure you have a clean restatement of what the full problem is. If you can't state it in one sentence, you may not understand it well enough to decompose it yet.

2. **Choose a decomposition axis.** Ask: is this primarily a pipeline (decompose by stage), a system with distinct responsibilities (by component), a problem with distinct scenarios (by case), or some combination? Name the axis you're using and briefly justify it.

3. **List the parts.** Write out each part as a short noun phrase: what this chunk is, what it owns. Aim for three to seven parts. Fewer than three usually means you haven't decomposed enough; more than seven usually means you've over-decomposed and lost the shape of the whole.

4. **Check recombination (close the gaps).** Read through the list and ask: does every input, scenario, and user the problem involves belong to exactly one part? Walk through the happy path, the main failure modes, and any edge cases you know about. If you find a case that belongs to no part, add a part or expand an existing one. If you find a case that belongs to two parts, sharpen the boundary.

5. **Mark coupling.** For each part, ask: can I work on this entirely independently, or does my solution here constrain — or get constrained by — another part? Mark each part as "independent" or "coupled to [X]." For coupled parts, identify the specific interface: what decision does the upstream part make that the downstream part depends on?

6. **Rank by risk.** For each part, ask: how well do I understand this? Is there a genuine technical or factual unknown here? Rank parts from most uncertain to least uncertain. Write a one-sentence reason for your top-risk ranking.

7. **Spike the riskiest part first.** Plan a focused, time-boxed investigation — not full implementation — into the riskiest part. Define what a pass and a fail look like before you start. Keep the spike as cheap as possible: you want information, not a finished implementation.

8. **Revisit the decomposition after the spike.** New information changes the picture. The spike may reveal that two parts you thought were separate are actually coupled, or that the riskiest part isn't what you thought, or that your decomposition axis was wrong. Revise.

---

## Produce the artifact

Copy this template and fill it in for your current problem:

```
DECOMPOSITION
=============

Problem (one sentence):
  <restate the full problem>

Decomposition axis: <stage / component / case / combination — and brief justification>

Parts:
  1. <Part name>
     What it owns: <one or two sentences>
     Coupling: [ ] Independent  [ ] Coupled to: ___________
     Risk rank: <1 = highest risk, etc.>

  2. <Part name>
     What it owns: <one or two sentences>
     Coupling: [ ] Independent  [ ] Coupled to: ___________
     Risk rank:

  3. <Part name>
     What it owns: <one or two sentences>
     Coupling: [ ] Independent  [ ] Coupled to: ___________
     Risk rank:

  (add rows as needed — aim for 3–7 parts)

Gap check:
  Happy path handled by: ___________
  Main failure mode(s):
    - <failure mode> → handled by: ___________
    - <failure mode> → handled by: ___________
  Any case with no owner? ___________

Riskiest part: <Part name>
  Why it is the riskiest: <one sentence>
  Spike plan: <what will I do to resolve the uncertainty?>
  Spike pass criterion: <what result means the approach works?>
  Spike fail criterion: <what result means I need to change direction?>
```

The discipline is in filling out every field honestly. The spike pass/fail criteria are where most people get vague — resist the urge. A spike without explicit pass/fail criteria is just unstructured work you can rationalize as progress regardless of what you find.

---

## Pitfalls

**Pitfall 1: Cutting at convenient lines instead of natural joints.**
The tell: your parts map to team boundaries, file structures, or programming languages rather than to distinct problem responsibilities. "I'll do the Python part, you do the JavaScript part" — if Python and JavaScript each touch both halves of the problem, the real joints are being ignored.
Fix: ask "where does the problem actually separate?" before asking "how can we divide the work?" Let the problem structure drive the decomposition; map the work onto the parts afterward.

**Pitfall 2: Doing the easy parts first to feel productive.**
The tell: your to-do list is full of completed checkboxes and the riskiest part is still at the bottom, labeled "TBD" or "figure out later." You have a polished README, a clean project structure, and placeholder functions for the hard part.
Fix: rank parts by risk before you start, and commit to spiking the top-risk item first, explicitly, with a time box. Acknowledge the temptation directly — "I'm about to work on the easy parts to feel productive" — and redirect.

**Pitfall 3: Missing a coupling and building incompatible parts.**
The tell: two parts are described as independent, but when you integrate them, one part made an assumption about the other's interface that the other part violates. You built both parts to completion and now have to rewrite one.
Fix: for every pair of parts that will interact, explicitly ask "what does A expect from B, and what will B actually provide?" before starting implementation. Write the interface contract — even in rough prose — and get agreement on it before either side is built.

**Pitfall 4: Decomposing so finely that you lose the shape of the whole.**
The tell: you have twelve parts, several of which are one-line operations. The decomposition is exhaustive but no longer orienting — someone reading it can't tell what the system does at a glance.
Fix: if a "part" is not independently reasoned about, estimated, or delegated, it's not really a part — it's a step within a larger part. Aim for a granularity where each part represents a meaningful chunk of distinct work or uncertainty.

**Pitfall 5: A gap — a case that belongs to no part.**
The tell: during the gap check, you walk through a failure mode or edge case and realize none of your parts owns it. Or, more dangerously, you don't do the gap check at all and discover the missing case in production.
Fix: make the gap check non-optional. Walk explicitly through: the happy path, every distinct failure mode you can name, edge cases for input boundaries, and any "what if X is missing or malformed?" questions. If you find a case with no owner, either add a part or explicitly extend an existing part's ownership.

**Pitfall 6: Decomposing without recombination in mind.**
The tell: your parts list is clean, but you've never asked "what does each part emit and what does the next part consume?" The interfaces between parts are implicit, assumed, or deferred. You plan to "figure out the integration later."
Fix: for every edge in the decomposition where one part feeds another, define the contract — the data shape, the error signaling, the sequencing — before starting implementation. Contracts deferred to integration time become the most expensive conversations in the project.

---

## Terms used

- **Decomposition:** The act of breaking one large, undifferentiated problem into smaller, named parts that can each be reasoned about independently and that together cover the whole problem.

- **Carve at the joints:** To cut a problem along its natural separation points — where responsibilities, stages, or scenarios genuinely differ — rather than at arbitrary lines that ignore the problem's inherent structure.

- **Independent parts:** Parts of a decomposition where solving one places no constraints on solving another. Independent parts can be tackled in any order, in parallel, or delegated without coordination.

- **Coupled parts:** Parts of a decomposition where one part's solution constrains or depends on another's. Solving coupled parts as if they were independent risks building two halves that don't fit together.

- **Recombination:** The property that the parts of a decomposition reassemble into the whole problem with no gaps (cases unowned by any part) and no meaningful overlaps (cases inconsistently owned by two parts).

- **Risk-first ordering:** The principle of sequencing work on decomposed parts by attacking the most uncertain or least-understood part first, so that fatal flaws surface at the beginning of a project rather than the end.

- **Spike:** A focused, time-boxed investigation — not a full implementation — whose only goal is to resolve a specific uncertainty. Defined by explicit pass/fail criteria before it starts.

- **Gap (in a decomposition):** A case, scenario, or input that belongs to none of the defined parts, leaving it unhandled by the solution as designed.

- **Load-bearing belief:** An assumption so central to the approach that, if false, the whole approach fails. Identifying load-bearing beliefs in the riskiest part of a decomposition is the main purpose of a spike.

- **Decomposition axis:** The organizing principle used to carve a problem into parts. Common axes include: by stage (pipeline), by component (responsibility), and by case (scenario).

---

## Going deeper

You now have a decomposition: named parts, coupling mapped, riskiest part identified.

Here's the question Rung 6 asks about that riskiest part: *why are you planning to solve it the way you're planning to solve it?*

Most of the time, the answer is "that's how I've seen it done before" or "that's the obvious approach." Those are reasonable starting points — prior art is valuable, and obvious approaches are often obvious because they work. But they're not the same as knowing the approach is right.

Rung 6 — reasoning from first principles — is the move you apply when an inherited approach is load-bearing and the stakes are high enough to justify examining the foundations. Strip the riskiest part back to what is fundamentally true about the problem. Separate the real constraints — the ones physics, math, or the domain imposes — from the inherited conventions you've been handed: the way the last team did it, the framework everyone uses, the pattern in the documentation.

You don't need to do this for every part. Reasoning from first principles is expensive. But for the part you've identified as riskiest, with the most uncertain outcome, the move is to ask: is the obvious approach actually correct, or is it just familiar?

That's the bridge to Rung 6: take your riskiest decomposed part and ask what's actually fundamental about it.

- **Read:** Any writing on "natural abstractions" in system design — look for discussions of cohesion and coupling in software architecture. The underlying ideas about where to draw boundaries apply directly to decomposition.
- **Practice:** Next time you start a project of any size, write the decomposition artifact before writing any code. Compare your initial decomposition to the structure that actually emerged after you built it. Where did the joints shift? Why?
- **Bridge to Rung 6:** Take the riskiest part from your decomposition artifact. Write down the approach you were planning to take. Now ask: is each element of that approach something the problem fundamentally requires, or something you inherited from prior art? Anything you can't justify from the problem itself is a candidate for first-principles examination.
