# Rung 6 — Reason from First Principles

> **Analogy is fast and usually right; first principles is expensive and occasionally transformative**: the skill is knowing which move to spend — and being honest about when the familiar pattern actually fits.

**Tier:** Intermediate  ·  **Lesson handle:** For a solution you'd reach for by analogy: the named analogy, its assumed constraints marked fundamental or convention, and a sketch of a from-scratch answer with the conventions dropped.

---

## Intuition

Imagine you are a builder and a client hands you a lot. Most of the time, the lot is a flat suburban rectangle. You pull out the floor plan you've used a dozen times — foundation, stud walls, roof pitch — and you build. It's fast, proven, and correct. The plan has already absorbed every lesson from a thousand houses before it. Using it isn't laziness; it's accumulated wisdom compressed into a reusable form.

Now imagine the lot is a steep coastal cliff, thirty meters above the waterline, with fractured granite underfoot and an ocean view the client will pay a serious premium for. You pull out the same floor plan and start sketching footings at the four corners. The first problem appears immediately: there is no flat ground to pour a footing. You improvise: cantilever one corner. A new problem: the roof pitch sheds water right toward the cliff edge. Another improvisation. After twenty compromises, you have a design that sort of works, but it reads like a suburban house wrestling with a cliff it was never meant to sit on. The floor plan's assumptions — flat lot, soil that accepts a standard footing, gutters that drain away from the structure — aren't laws of nature. They're habits tuned to a common case. On this lot, every one of them becomes a liability.

A different builder looks at the same cliff and asks: what is actually true here? Gravity pulls down at a fixed rate. The rock has a load-bearing capacity that can be tested. The ocean view is a direction. Steel can span horizontally in a way timber cannot. Cantilevered concrete decks exist and are well-understood. Starting from those truths, she designs something that stops fighting the cliff and works with it — dramatic overhangs, a foundation that pins into the rock rather than sitting on top of it, drainage routed under the structure toward the cliff face. The house looks nothing like the suburban floor plan, and it's better for it.

That is first-principles reasoning. It isn't cleverness for its own sake. It's what you do when the lot is genuinely unusual and the familiar plan is going to spend all its energy fighting the terrain.

The trap the second builder avoids is the mirror image: she doesn't derive gravity from scratch, she doesn't question whether steel exists, she doesn't refuse to look at how other cliff houses have been built. Prior art is still fast and still useful. She just stays alert to which parts of that prior art are real constraints and which are conventions — habits that made sense on flat lots and shouldn't immigrate to a cliff.

---

## What's actually happening

### Reasoning by analogy versus reasoning from first principles

Every time you face a problem, you have at least two modes available.

**Reasoning by analogy** says: this problem looks like a problem I've solved before (or that someone else has solved and published). Let me map the current situation onto that template and adapt from there. It's fast because it borrows prior work. Its failure mode is importing irrelevant constraints — the template has assumptions baked in, and if your situation violates those assumptions, you end up defending the template instead of solving the problem.

**Reasoning from first principles** says: set aside the template. What is actually true about this situation? What are the real requirements, the real costs, the real physical and logical limits? Build up from those truths rather than down from a familiar pattern. It's expensive because it requires you to do work that analogy offloads to memory. Its failure modes are two: you might spend enormous time deriving things that the template would have given you for free, or you might get arrogant about the novelty of your situation and refuse to learn from people who've been here before.

The key insight is that these are not philosophies — they are tools. Most problems, most of the time, don't need first principles. A CRUD endpoint, a standard authentication flow, a queue-backed background job — these have well-worn solutions. Use them. Analogy is the right move. First principles becomes valuable in a specific, narrower set of situations, and spending it everywhere is a mistake.

### Fundamental constraints versus conventions

This is the diagnostic at the heart of the lesson.

A **fundamental constraint** is a limit imposed by physics, mathematics, or a logical necessity that cannot be sidestepped regardless of how clever you are. You can work within it, you can trade it against other fundamentals, but you cannot dissolve it by thinking harder.

- Light travels through fiber at roughly two-thirds the speed of light in a vacuum. A round-trip between New York and London through an undersea cable will take a minimum amount of time set by that physics. No protocol improvement removes this.
- A comparison-based sorting algorithm requires at least O(n log n) comparisons in the worst case. This is provable from information theory. An algorithm that claims to beat it is either not comparison-based or wrong.
- You cannot build a distributed system that is simultaneously strongly consistent, fully available, and tolerant of network partitions. This is the content of a well-known result in distributed systems. You have to pick what you sacrifice.
- Memory access is slower than CPU register access. Disk access is slower than memory access. These are hardware realities that constrain every architecture.

A **convention** is a practice that has become habitual in a given organization, industry, or codebase without being required by any underlying physical or mathematical truth. Conventions exist for good historical reasons — they solved a real problem at a point in time, they reduce coordination overhead, they match the tools available when the practice was established. But they are not laws.

- "Reports are generated as a nightly batch job" — this was reasonable when computing cycles were expensive and real-time processing was hard. The question is whether it's still the right design now.
- "We always use synchronous HTTP calls between these services" — this is a choice, not a requirement. Whether it's the right choice depends on the coupling and latency properties you actually need.
- "The search index is rebuilt weekly" — probably a consequence of an older system's limitations, not a fundamental property of what search needs to be.
- "New features require a ticket and a two-week sprint" — a process convention, not a physical law.

Conventions masquerade as constraints because they're old and unexamined. The question "is this fundamental or just habit?" is where surprising solutions live, because the answer reveals which constraints you actually have to respect and which ones you've been respecting out of inertia.

### The diagnostic: is this constraint fundamental or convention?

When you look at the obvious solution to a problem, it comes with a set of constraints baked in. Some of those constraints came from the analogy you're using. The diagnostic is to surface each one and ask: if this constraint disappeared, would the laws of physics or mathematics be violated? Or would just someone's expectations be surprised?

A good test: can you name the decision that created this constraint? If yes, and if that decision was made by a human at a specific time for specific reasons, it's probably a convention. If you cannot name a decision — if the constraint would be there even if every human who ever worked on the system had made different choices — it's probably fundamental.

Another test: does this constraint exist outside your organization/codebase/industry? If the constraint is only visible within one context and not in analogous systems elsewhere, it's likely a local convention.

The payoff: when you mark a constraint as convention and ask "what would the answer look like if this constraint didn't exist?" you are doing the move that generates genuinely different solutions. You're not being reckless. You're identifying the dial you might actually be allowed to turn.

### The diagnostic is not permission to ignore physics

Mistaking a fundamental limit for a convention is equally dangerous, and it's a subtler error because it feels like creative thinking.

If someone tells you "we're going to eliminate network latency between our two data centers by improving our algorithm," they're treating a fundamental constraint as a convention. The latency is set by the distance and the speed of signal propagation. No algorithm changes that. The correct move is to design around the latency: replicate data closer to where it's needed, design for eventual consistency, or accept the latency as a given and make the user experience work within it. Chasing the impossible is a real cost — it uses engineering time, generates frustration, and eventually collapses back into the same constraint you tried to tunnel through.

The discipline of first-principles reasoning includes the step of checking your rebuilt answer against the fundamentals you started with. If the answer you derived implies faster-than-light communication, or implies sorting without comparison, something went wrong in the derivation.

### When to spend first-principles reasoning

Because first-principles is expensive, you want a clear threshold for when to spend it. The signal is usually one of three things:

**Analogy keeps not fitting.** You've tried two or three familiar templates and each one requires increasingly violent contortions. The solution keeps wrestling with the terrain instead of working with it. This is the cliff-house signal — the lot is genuinely unusual.

**Genuine novelty.** The problem involves a capability, constraint, or context that didn't exist when the conventional solutions were designed. New hardware primitives, new scale requirements, new regulatory context. The conventional solution was designed for a world that doesn't quite match the one you're in.

**Stakes high enough to justify the cost.** This is judgment. A side feature in an internal tool probably doesn't merit a full first-principles derivation even if the conventional solution is a little awkward. A core architectural decision that will shape a system for five years might merit it even if the conventional solution would mostly work. The question is: if the conventional solution is subtly wrong because it's importing irrelevant assumptions, how bad is the outcome, and how expensive is it to reverse?

```mermaid
flowchart TD
    A["Solution reached by analogy"] --> B{"Analogy keeps needing contortions,<br/>problem is genuinely novel,<br/>or stakes justify the cost?"}
    B -->|No| C["Use the analogy"]
    B -->|Yes| D["List the constraints the analogy assumes"]
    D --> E{"Fundamental or convention?"}
    E -->|Fundamental| F["Keep as a real limit"]
    E -->|Convention| G["Drop it and rebuild"]
    G --> H["Sanity-check the rebuild against the fundamentals"]
```
*Analogy is the default; the three-part diagnostic is what earns the more expensive first-principles move.*

The twin failures are both real:

*Always-analogy* engineers import familiar solutions wholesale without checking whether the analogy actually fits. They end up with cliff houses. The solution works, sort of, but it fights the problem instead of expressing it.

*Always-from-scratch* engineers distrust every prior solution on principle, derive everything from axioms, and build systems nobody else can maintain because the "obvious" solutions were rejected without a rigorous case for why. They also burn enormous time re-deriving things the conventional solution had already figured out. This is not rigor — it's arrogance wearing rigor's clothes.

The productive move is analogy first, first-principles when the diagnostic says the analogy isn't fit for purpose.

### Using prior art without importing irrelevance

First-principles reasoning doesn't mean ignoring what others have built. Prior art is still available to you — it just plays a different role.

In analogy mode, prior art is the template. You start from it and adapt.

In first-principles mode, prior art is evidence. You've derived a candidate answer from fundamentals. Now you look at what others have built to see if someone has tried something like this, what surprised them, what failed at scale, what they wish they'd done differently. You're looking for calibration, not templates. The prior art can tell you whether your fundamentals are right, whether your reasoning missed a real constraint, and whether there are solutions you didn't consider. What it can't do is substitute for the derivation — because you're working with different fundamentals than whoever built the thing you're reading about.

---

## The workflow (copy this)

1. **Name the analogy you'd reach for.** Before doing anything else, write down the obvious template: "This is basically an X." Be specific. "This is basically a job queue with retry logic." "This is basically a cache-aside pattern with TTL expiry." If there's more than one candidate, list them. The goal is to make the implicit template explicit so you can examine it.

2. **List the constraints the analogy assumes.** Pull out every assumption baked into the template. This is the hard part because assumptions are invisible by design. Ask: what would have to be true for this solution to be the right one? Scale, latency requirements, consistency requirements, the relationship between components, operational assumptions, staffing assumptions — get them all out.

3. **Mark each constraint: fundamental or convention?** For each item on the list, apply the diagnostic. Can you name the decision that created this constraint? Does it exist outside this context? Would violating it break physics or mathematics, or just someone's expectations? Mark each one F (fundamental) or C (convention).

4. **Drop the conventions and ask: what would the answer look like now?** You're not committed to an answer yet — you're exploring. Take the conventions off the board and rebuild. You still have to respect the fundamentals. The question is: if the conventional constraints weren't there, what solution would you design? Sometimes the answer is almost identical to the analogy — the conventions turned out to be load-bearing in the same direction as the fundamentals. Sometimes you get something genuinely different.

5. **Sketch the rebuilt answer.** This doesn't have to be detailed. A whiteboard sketch, a few paragraphs, a block diagram. Enough to check whether the insight from step 4 is real or illusory. A lot of first-principles insights look brilliant in the "drop the conventions" step and then encounter a real constraint in the sketch step. That's fine — it tells you either that the convention is actually capturing something real, or that you found a genuine obstacle you need to solve.

6. **Sanity-check against the fundamentals.** Look at your sketched answer and check it against every fundamental constraint you identified. Does it imply anything physically impossible? Does it violate any mathematical limit you named? This step catches the "mistaking a fundamental for a convention" failure. If the check fails, the convention you dropped might actually have been tracking a real underlying limit, and you need to go back to step 3 and re-examine your classification.

7. **Decide whether the rebuild is worth it.** You now have the original analogy and a sketch of a from-scratch alternative. Which one is better? "Better" is context-specific: simpler to build, cheaper to operate, more correct for the actual requirements, more maintainable. Sometimes the conventional solution wins — the conventions turned out to be sensible defaults, not accidents of history. That's a legitimate outcome. The point was to check, not to automatically discard the familiar solution.

---

## Produce the artifact

The artifact for this lesson is a first-principles worksheet. Fill it out for any solution you'd normally reach for by analogy.

```
FIRST-PRINCIPLES WORKSHEET

Problem statement (one sentence):
  [What are you actually trying to solve?]

Analogy / familiar template:
  [Name the pattern you'd reach for: "This is basically a ___"]

Constraints the analogy assumes:
  List every assumption baked into the template.
  Format: [Constraint] | [F = Fundamental / C = Convention] | [Why?]

  1. [constraint]                    | F / C | [reason]
  2. [constraint]                    | F / C | [reason]
  3. [constraint]                    | F / C | [reason]
  4. [constraint]                    | F / C | [reason]
  5. [constraint]                    | F / C | [reason]
  ...

Conventions to drop:
  [List the C-marked constraints you want to remove for the rebuild]

Rebuilt answer sketch (with conventions dropped):
  [2-5 sentences or a small diagram. What would you design if these
   conventions weren't there?]

Sanity-check against fundamentals:
  [ ] Rebuilt answer does not require faster-than-light communication
      or sub-O(n log n) comparison sorting or any other physically
      impossible property.
  [ ] Every F-marked constraint is still respected in the rebuilt design.
  [ ] Any constraint that seemed like C but failed the sanity-check
      has been re-examined.

Decision:
  [ ] Use the analogy (conventions are load-bearing or rebuild is not
      worth the cost)
  [ ] Use the rebuilt answer (conventions were unnecessary and the
      rebuild is better)
  [ ] Hybrid: keep analogy for ___ and use rebuild for ___

Reason:
  [One paragraph: why this decision, given the actual requirements and
   the stakes involved]
```

---

## Pitfalls

**Pitfall 1: Reasoning from scratch about everything**
The tell: every new problem starts with "let me think from first principles" before even naming the obvious solution. Discussions about standard CRUD endpoints, authentication flows, and event queues become philosophical. Timelines slip because derivation is slow.
Fix: Treat first principles as the escalation path, not the default. The default is analogy. Only escalate when the diagnostic says the analogy isn't fitting — repeated contortions, genuine novelty, or stakes that justify the cost. If the floor plan works for a flat lot, use the floor plan.

**Pitfall 2: Accepting a convention as a law**
The tell: when asked "why does the solution have this constraint?" the answer is "that's how we've always done it" or "that's just how X works" without any reference to what would break if you changed it. The constraint has no named origin.
Fix: Apply the diagnostic explicitly. Name the decision that created the constraint and when it was made. Ask whether the context that motivated that decision still exists. If you can't trace the constraint to a physical or mathematical necessity, treat it as provisional until you understand its actual purpose.

**Pitfall 3: Importing a familiar solution wholesale when the analogy is shallow**
The tell: the template was chosen quickly — "this is basically like Y" — without checking how many of the template's assumptions actually match the current situation. As the design proceeds, more and more of the template has to be fought or worked around.
Fix: When you name the analogy, list its assumptions before you go further. A template that requires five workarounds before it fits is not actually a good template for this problem. Either find a closer analogy or escalate to first-principles.

**Pitfall 4: Mistaking a fundamental limit for a convention and chasing the impossible**
The tell: an architectural plan hinges on eliminating something that turns out to be physically or mathematically constrained — zero-latency communication, lossless infinite compression, a distributed system that is both strongly consistent and fully available under partition.
Fix: Before marking a constraint as convention, ask whether removing it would require violating a natural law. When in doubt, look for a formal result or a widely-observed empirical pattern. If many well-resourced teams have tried to eliminate a constraint and all hit the same wall, that wall is probably real. Your rebuild should route around the wall, not tunnel through it.

**Pitfall 5: Skipping the sanity-check against real limits**
The tell: the first-principles derivation produces a striking, novel answer that nobody has done before. The team is excited. They start building. Three months later they encounter the fundamental constraint the novel answer was silently violating.
Fix: The sanity-check step is not optional. After you sketch the rebuilt answer, explicitly enumerate the fundamental constraints you identified and verify that the sketch respects each one. Novel answers are more likely to have violated a fundamental — by definition, if the answer were conventional, someone would have already caught the violation.

**Pitfall 6: The insight stays abstract — no sketch, no artifact**
The tell: the first-principles analysis produces a clear observation ("the convention here is the nightly batch, and if we dropped it the answer would look different") but the conversation moves on without anyone actually sketching the from-scratch answer. The insight evaporates, and the team defaults back to the conventional solution — not because they decided it was better, but because the alternative was never made concrete enough to decide about.
Fix: The worksheet exists for this reason. When you identify a convention that could be dropped, sketch the rebuilt answer before the meeting ends, even roughly. A bad sketch you can react to is more useful than a brilliant insight nobody captured.

---

## Terms used

- **Reasoning by analogy**: Solving a problem by mapping it onto a familiar template or previously-solved case. Fast and often correct; fails when the current situation violates the template's assumptions.

- **First-principles reasoning**: Solving a problem by starting from what is actually true — real requirements, physical limits, mathematical constraints — rather than from a familiar template. Expensive and occasionally transformative.

- **Fundamental constraint**: A limit imposed by physics, mathematics, or logical necessity that cannot be removed regardless of design choices. Example: the speed of light bounding minimum network latency.

- **Convention (vs law)**: A practice that has become habitual in an organization, codebase, or industry without being required by any underlying physical or mathematical truth. Conventions can be changed; fundamental constraints cannot.

- **Prior art**: Existing solutions, systems, or designs that address a similar problem. In analogy mode, prior art is the template. In first-principles mode, prior art is evidence and calibration.

- **Imported constraint**: A constraint that arrived with a template or analogy rather than from the actual requirements of the current problem. Imported constraints may or may not be relevant — they need to be examined, not assumed.

- **Assumption**: A belief the current design rests on that hasn't been explicitly verified. Assumptions may be correct; the problem is when they're unexamined.

- **Constraint**: Any condition the solution must satisfy. Constraints can be hard (non-negotiable) or soft (preferred but tradeable).

- **Hard constraint**: A constraint the solution must satisfy — violating it makes the solution wrong regardless of other merits.

- **Soft constraint**: A constraint the solution should satisfy but that can be traded away under sufficient pressure or against sufficient benefit.

- **Load-bearing belief**: An assumption or inference that, if wrong, would invalidate the current design or approach. First-principles analysis is largely about finding and stress-testing load-bearing beliefs.

- **Option set**: The full set of candidate solutions under consideration. First-principles reasoning often expands the option set by revealing that some conventional constraints were not real — and therefore that solutions outside the conventional range are available.

- **Engineering judgment**: The ability to make sound decisions under uncertainty, incomplete information, and real-world constraints — knowing when to spend expensive moves like first-principles analysis and when to trust the floor plan.

- **Reasoning trace**: The chain of steps that led from the problem to a conclusion. Making the reasoning trace explicit is what allows it to be checked, challenged, and improved.

- **Spike**: A short, focused exploration aimed at resolving a specific uncertainty before committing to an approach. In the context of this lesson: after a first-principles sketch, a spike is the tool for testing whether the rebuilt answer is actually viable.

---

## Going deeper

**Read:** Classic worked examples of first-principles thinking tend to appear in retrospective engineering posts — systems that were rebuilt from scratch after years of fighting a conventional solution's assumptions. The pattern to look for: "we assumed X, X turned out to be a convention from an earlier era, and when we dropped it, the answer became Y." These are more instructive than abstract treatments because they show the diagnostic moment.

**Practice:** Take a design decision from a system you know well — one that has always been done a certain way. Apply the worksheet. Name the analogy, list the constraints, mark each fundamental or convention. You don't have to rebuild the system; the practice is in the classification step. Over ten or fifteen such exercises, the pattern recognition becomes faster.

**Practice:** In your next design discussion, when a constraint is stated, ask "where does this come from?" once. Not as a challenge — as a genuine question. The answer reveals whether the constraint has a named origin (often a convention) or whether nobody can articulate one (often because it's so fundamental nobody thinks to question it — or because it's a convention so old its origin was forgotten).

**Bridge to Rung 7:** First-principles reasoning tends to produce a rebuilt answer — a single from-scratch design that drops the unnecessary conventions. But stripping away conventions usually reveals that there is more than one viable answer, not just one. The natural next step after a first-principles derivation is to notice that you've exposed a genuine option space: multiple designs, each making different trade-offs among the fundamentals you identified. Rung 7 is about that move — deliberately generating a real option set, including the do-nothing baseline, and steelmanning each option before choosing. The worksheet you filled out in this lesson is the starting point for the option set you'll build in the next.
