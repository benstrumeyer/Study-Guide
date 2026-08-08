# Rung 5 — Reviewing for Design Without Becoming a Blocker

> **Above correctness sits structure**: once you know a change is right, you have to ask whether it fits — and whether saying so out loud will help or just slow the team down.

**Tier:** Intermediate  ·  **Lesson handle:** A design review of a real diff with at least one structural concern framed as a tradeoff-question, each design comment marked blocking or follow-up with reasoning, including one place you let a reasonable choice stand.

---

## Intuition

Picture a building under construction. The first inspection is simple: do the bricks hold together? Is the mortar mixed right? Does each individual brick meet spec? That is correctness review — rung 3 work. You are checking the units.

Design review is the second kind of inspection, and it asks different questions: Are the bricks in the right wall? Is that wall loadbearing when the architect said it shouldn't be? Can a second floor be added without tearing out the staircase? Is the plumbing running through the structural core in a way that means every future renovation costs three times as much?

None of those problems will show up on a per-brick check. A brick can be perfect and still be in the wrong place. The building can stand today and be nearly impossible to modify tomorrow. This is why design review exists as a distinct discipline — it operates at a higher altitude than correctness, asking about the shape of the solution rather than the correctness of each piece.

The catch is that design review carries a unique danger that correctness review does not. When you catch a bug, you are right or wrong and the evidence is right there in the diff. When you raise a design concern, you are almost always raising a tradeoff — a judgment call about which of several reasonable shapes serves the future better. And because design is inherently more subjective, it is much easier for a design reviewer to become a blocker without realizing it: the reviewer who insists on their preferred architecture, who withholds approval until the code looks the way they would have written it, who treats every structural judgment call as a flaw rather than a decision.

This lesson is about developing the altitude to see design concerns, the vocabulary to raise them as questions rather than verdicts, and the calibration to know when a concern actually blocks merge versus when it is better tracked and handled later. The goal is to make you a reviewer whose structural feedback consistently makes software better — without making it slower to ship.

---

## What's Actually Happening

### The five things design review examines

Design review is not a vague "does this feel right" intuition, though experienced reviewers sometimes make it look that way. There are specific structural dimensions worth examining, and naming them makes your feedback more useful and less arbitrary.

**Layering.** Most systems have some explicit or implicit notion of layers — a presentation layer, a business logic layer, a persistence layer, an integration layer. Layering exists so that each part of the system can be understood, tested, and replaced without tangling everything else. A common design flaw is when logic leaks across layer boundaries: a controller that reaches directly into a database query, a model that formats strings for a UI, a test that imports production configuration. The question is not "does this code work" but "does this code live in the right place, and does its placement preserve the layer boundaries we rely on?"

When layers leak, the immediate damage is small. The compounding damage is large: the next person who needs similar logic follows the pattern they see, and in six months you have business logic scattered across a dozen controllers, none of it testable in isolation.

```javascript
// Layer leak: controller reaches straight into the ORM
app.get('/invoices/:id', (req, res) => {
  res.json(db.invoices.findById(req.params.id));
});

// Layer respected: controller depends on an interface, not the schema
app.get('/invoices/:id', (req, res) => {
  res.json(invoiceRepository.getById(req.params.id));
});
```

**Naming.** Names are one of the most consequential design decisions in a codebase, and they are also one of the cheapest to change early and most expensive to change late. A name is a contract between the author and every reader who comes after. When a function named `getUser` also writes an audit log, or a class named `UserService` handles payment processing, the name is lying — and every future developer who encounters it will spend mental energy reconciling the name with the behavior. Naming review is not about style preferences; it is about whether the name creates or destroys understanding.

**Coupling.** Two things are coupled when a change to one requires a change to the other. Some coupling is unavoidable and correct — a payment form should know what a payment looks like. But unnecessary coupling is a slow tax: it makes changes harder to reason about, harder to test in isolation, and harder to deploy independently. In a review, coupling shows up as: a class that imports fifteen other classes to do its job; a function that takes a large object and only uses one field; a module that reaches sideways into another module's internals rather than going through a public interface. The design question is whether this coupling is inherent to the problem or incidental to the implementation.

**Abstraction level and timing.** Abstractions exist to hide complexity and let you work at a higher level. The failure modes are two: premature abstraction, where an interface is introduced before there are two concrete cases to justify it, locking in a design before the real shape of the problem is understood; and leaky abstraction, where the abstraction fails to actually hide the underlying complexity and callers need to understand the internals anyway. Both are worth raising — premature abstraction is expensive to back out of once more code depends on it, and leaky abstraction provides the cost of indirection without the benefit.

**Corners that are expensive to back out of.** Some design choices are two-way doors — easily reversed if they turn out to be wrong. Others are one-way doors: they shape the schema, the public API, the wire protocol, or the file format in ways that are hard or impossible to change after the fact. A design reviewer's job includes flagging one-way-door decisions and asking whether they have been made with appropriate deliberateness. This is not the same as blocking them — it is surfacing them so the author has the chance to confirm they meant to make a permanent choice.

### Why design concerns are higher-leverage than nits

Nits matter. Consistency and clarity in small things does add up. But a nit in one file affects one file. A structural mistake in one PR, if it becomes the pattern, affects every PR that follows. The controller-writes-to-the-database pattern does not live in isolation; it gets copied the next time someone needs a similar result. The misleading name does not stay isolated; it seeds future code that trusts the name over the behavior. This compounding is why raising a design concern on a small PR is worth the friction — you are not just reviewing this diff, you are influencing the shape of all the code that comes after it.

The leverage also runs in the other direction. If you can name a structural pattern before it becomes established — "I notice we're adding database calls to controllers; should we talk about a repository layer?" — you can prevent an entire category of technical debt. That conversation costs almost nothing when the first instance appears and a great deal when it is the hundredth.

### Framing as tradeoff-questions, not verdicts

This is the core skill of design review and the place where most reviewers, even experienced ones, drift into the wrong mode.

A verdict sounds like this: "This is wrong. The controller shouldn't be hitting the database directly. Use a repository." It is stated as a fact. It leaves no room for the author's judgment. It implies the reviewer has considered all the tradeoffs and the verdict is settled. Even if the reviewer is right, this framing creates friction: the author's back goes up, the conversation becomes adversarial, and the reviewer is now the obstacle rather than a collaborator.

A tradeoff-question sounds like this: "I notice the controller is calling the query directly here — is that intentional, or would routing it through a repository help keep the layer boundary clean? Either way I want to understand the choice." This does several things at once: it names what you saw, it names the concern, it signals that you might be missing context, and it genuinely invites the author's reasoning. If the author has a good reason — "this is a one-time migration script, not production code" — they can give it, and you can learn something. If they don't, the question has already surfaced the concern and they are now thinking about it.

The distinction matters even when you are confident you are right. Being right about the design flaw does not mean you know everything about the tradeoffs the author navigated: time pressure, deliberate temporary decisions, constraints you cannot see from the diff. A tradeoff-question is epistemically honest — it acknowledges that the author knows things you don't — and practically effective, because it gets you to the right outcome faster.

One useful framing device: state what you observe, name the concern it creates, then ask whether the author considered the alternative. "I see X. One thing X tends to cause is Y. Was Z considered?" This is concrete, names the risk without asserting it as definitive, and opens the door.

### The bottleneck trap

Design review is where good reviewers most often accidentally stall the team. It is worth being direct about why this happens.

A correctness problem has a clear resolution condition: fix the bug, and the blocker is gone. A design concern often does not. "The abstraction is too thin" or "these things are more coupled than they should be" do not have a single correct resolution — there are multiple ways to improve them, reasonable people can disagree about the degree of improvement required, and the reviewer's mental image of the ideal solution may not match what the author is willing or able to produce in a reasonable time. The result is a PR that sits, accrues comments, gets revised, sits again, and eventually ships after an argument that consumed more energy than the original coding.

The antidote is calibration: the disciplined practice of sorting design concerns by whether they actually justify blocking the merge. The question to ask is not "is this the best possible design?" but "does this design create a problem serious enough that shipping it now makes future work materially harder?" For many concerns, the honest answer is no — the change works, it is correct, it is a reasonable judgment call, and the design question is worth discussing but not worth delaying a two-day review cycle over.

### Blocking versus follow-up

This is the most operationally important distinction in design review, and it is worth spending time on.

A blocking design concern is one that satisfies several conditions: the current design will create real, not hypothetical, future pain; the cost of fixing it grows significantly if it ships as-is; and the fix is within the scope of the current PR (it does not require a separate redesign). The paradigm case is a one-way-door decision being made without full awareness — a schema migration, a new public API, a serialization format that will be baked into stored data. These warrant blocking because once they ship, you cannot take them back without disproportionate effort.

A follow-up concern is one where the design is suboptimal but correct, the change is reversible or the issue is contained, and fixing it now would require expanding the PR scope or the author's time in a way that is not proportionate to the risk. In this case the right move is to name the concern explicitly, mark it as non-blocking, and create a ticket so it does not disappear. "Non-blocking, but I'd love a follow-up ticket for this — the layering concern here is going to keep surfacing until we address it."

Making the blocking/non-blocking call explicit in your comment is important. It removes ambiguity. Without it, the author does not know whether you are holding approval or just musing, and the PR stalls while they try to figure that out. With it, you have given them the information they need to act: fix this before merging, or log it and merge.

### The hardest distinction: flaw versus preference

Every reviewer who has been doing design review for a while has a moment of honest self-examination where they realize: some of what I've been calling design concerns are actually just how I would have done it.

A design flaw is a structural problem that will cause real pain — bugs, compounding complexity, inability to test, difficulty adding the next feature, production incidents. It has identifiable consequences that are not dependent on personal style.

A design preference is a choice you would make differently, but where the author's choice is also reasonable and does not create the kind of damage above. Different names for the same thing. A slightly different partition of responsibilities. An architectural style that is unfamiliar to you but coherent in its own terms.

Conflating these two is one of the most common and most corrosive mistakes in design review. When a reviewer overrides preferences as though they were flaws, the damage is not just to this PR — it is to the author's sense of ownership and agency. If every judgment call you make gets replaced with the reviewer's judgment call, you stop making judgment calls. You start writing code you think the reviewer wants rather than code you've thought through. The reviewer has effectively made themselves the de facto architect, but without any of the context or accountability of that role.

The test for flaw versus preference is: can I describe the specific, concrete bad outcome that the author's choice will produce? Not "I find this less clean" or "I would have done it differently" — but "this will make it impossible to test X without spinning up Y, which will cause Z." If you cannot pass that test, you may be looking at a preference.

This does not mean you cannot share preferences. You can. But mark them as preferences: "Personal taste, feel free to ignore — I'd have split this differently, but I can see the logic in how you've grouped it." That comment adds value without overriding the author's judgment.

---

## The Workflow (Copy This)

**Step 1: Read the description first.** Before looking at a single line of code, read the PR description. What problem is it solving? What approach did the author choose, and did they say why? What explicitly was left out? You cannot evaluate whether the design fits the system without knowing what the author was trying to do. A design comment that would be correct about code written for one purpose may be wrong about code written for another.

**Step 2: Form a fit hypothesis before diving in.** After reading the description, ask yourself: based on what I know about this codebase, what design shape do I expect? Where should the new logic live? What should it be coupled to? What layer should it be in? Having a hypothesis before you read makes you a better reader — you notice divergences when they appear rather than absorbing the code passively.

**Step 3: Read the diff looking for layer, name, coupling, abstraction, and permanence.** Go through the diff actively, holding the five design dimensions in mind. Do not look for bugs at this stage — you did that at rung 3. Ask: does each piece live in the right place? Do the names tell the truth about what the code does? Are new dependencies introduced, and are they appropriate? Is any new abstraction earning its indirection? Are any one-way-door choices being made?

**Step 4: For each concern, write a tradeoff-question, not a verdict.** Draft your comment with: what you observe, the concern it creates, and an invitation for the author's reasoning. "I see X. One consequence of X is Y. Was Z considered, or is there context I'm missing?" Keep it short. Do not write a design document in the comment — name the concern and ask.

**Step 5: For each concern, decide blocking or non-blocking.** Is the design choice creating a one-way-door problem? Will it make the next feature materially harder? Is it incorrect or leaking in a way that will cause real production problems? If yes — blocking, say so explicitly. If the concern is real but the change is reversible, correct, and time-sensitive — non-blocking, say so explicitly, and make a note to file or suggest a ticket.

**Step 6: Find one place to explicitly let a reasonable choice stand.** This is not optional. Finding a choice you might have made differently and naming it as reasonable is part of reviewing well. It signals to the author that you have genuinely engaged with their decisions rather than pattern-matched for departures from your own style. "I'd have kept these in separate files, but this works and I can see the cohesion argument for grouping them together — leaving it."

**Step 7: Record non-blocking concerns as tickets before approving.** If you are marking something non-blocking and intending to approve, do not let the concern dissolve. Create a ticket, paste the link in the comment, and request it be referenced in the PR. This is how non-blocking concerns get followed up rather than forgotten.

---

## Produce the Artifact

The lesson handle is: a design review of a real diff with at least one structural concern framed as a tradeoff-question, each design comment marked blocking or follow-up with reasoning, including one place you let a reasonable choice stand.

Use these two reference tools to produce it.

---

### Design Review Lens Checklist

Work through this against any diff before leaving design comments.

```
DESIGN REVIEW LENS
==================

[ ] LAYERING
    — Does new logic live in a layer appropriate to its role?
    — Are any layer boundaries crossed without a stated reason?
    — If logic is in the wrong layer, what is the consequence for testing? for the next change?

[ ] NAMING
    — Do new names accurately describe what the code does (not what it did, not what the author hoped)?
    — Are there new abstractions whose names over- or under-promise?
    — Does any name create a false contract that the next reader will trust?

[ ] COUPLING
    — What new dependencies does this change introduce?
    — Are any of them incidental (the caller imports a large object to use one field)?
    — Is any module now reachable sideways through internals that were previously opaque?

[ ] ABSTRACTION
    — Is any new interface/class/module introduced with only one concrete use case (premature)?
    — Do callers need to understand the internals of a new abstraction to use it correctly (leaky)?
    — Does any existing abstraction now have a new responsibility it wasn't designed to carry?

[ ] ONE-WAY DOORS
    — Does this change alter a schema, a public API, a wire format, or stored data?
    — If this ships and turns out to be wrong, what does reverting it cost?
    — Has the author signaled awareness of the permanence of any such decisions?
```

---

### Blocking vs. Non-Blocking Decision Rubric

For each design concern you've identified, run it through this rubric.

```
BLOCKING / NON-BLOCKING RUBRIC
================================

Ask these questions in order. Stop at the first "No" — that concern is non-blocking.

1. Is the current design incorrect or dangerous (not just suboptimal)?
   Yes → continue   No → non-blocking

2. Will this concern compound if it ships — will the next person copy this pattern?
   Yes → continue   No → non-blocking

3. Is this a one-way-door decision (schema, public API, wire format, stored data)?
   Yes → continue   No → re-examine; may still be non-blocking

4. Can the fix be made within the current PR scope without expanding it significantly?
   Yes → blocking, explain concretely   No → non-blocking, file a ticket

COMMENT TEMPLATE — BLOCKING:
"[BLOCKING] I see <observation>. This creates <specific consequence> because <mechanism>.
I'd suggest <alternative>, which would resolve it without expanding scope.
Happy to talk through it if the tradeoff isn't clear."

COMMENT TEMPLATE — NON-BLOCKING:
"[NON-BLOCKING] <observation> — worth a follow-up ticket.
The concern is <specific consequence>, but the current approach is correct and reversible,
and I don't think it's worth holding the merge over it.
Filed: <link to ticket, or 'can you file one?'>"

COMMENT TEMPLATE — PREFERENCE (let it stand):
"[PREFERENCE / letting it stand] I'd have <alternative>, but
<author's choice> is coherent and I can see the reasoning.
Leaving it."
```

```mermaid
flowchart TD
    A["Design concern identified"] --> Q1{"Incorrect or dangerous, not just suboptimal?"}
    Q1 -->|"No"| NB["Non-blocking"]
    Q1 -->|"Yes"| Q2{"Will the next person copy this pattern?"}
    Q2 -->|"No"| NB
    Q2 -->|"Yes"| Q3{"One-way door: schema, public API, wire format, stored data?"}
    Q3 -->|"No"| Recheck["Re-examine, may still be non-blocking"]
    Q3 -->|"Yes"| Q4{"Fixable within current PR scope?"}
    Q4 -->|"Yes"| B["Blocking, explain concretely"]
    Q4 -->|"No"| NB2["Non-blocking, file a ticket"]
```
*Stop at the first "No" — that's the blocking/non-blocking rubric as a decision path.*

---

## Pitfalls

**Pitfall 1: Design verdicts instead of questions.**
The tell: your comment uses declarative language — "this is wrong," "you should use X," "this doesn't belong here" — without asking about the author's reasoning or naming the tradeoff.
Fix: before posting any design comment, read it back and ask whether it could be mistaken for a verdict. If it could, rewrite it as an observation + concern + question. You lose nothing — if you are right, the author will see it; if you are wrong, you learn something.

**Pitfall 2: Blocking a correct, working change over a preference.**
The tell: you are withholding approval, but when you try to pass the "flaw vs. preference test" — describe the specific concrete bad outcome — you cannot articulate one. Your concern is that you would have done it differently.
Fix: mark the comment as a preference explicitly, let the change merge, and either drop the concern or file it as a low-priority style conversation. Do not use your approval as leverage to enforce your preferred style.

**Pitfall 3: Rewriting the author's design in your head and demanding it.**
The tell: your review includes multi-paragraph descriptions of how you would have architected the solution, with implicit or explicit requests for the author to implement your version instead.
Fix: describe the problem you see, not the solution you would implement. "The controller knowing about the schema directly makes it harder to test" is useful. A three-paragraph alternative architecture in the comment is scope creep in reviewer form — you are expanding the PR into something the author didn't sign up for.

**Pitfall 4: Scope-creeping the PR with adjacent fixes.**
The tell: you find a real design concern in the PR, and while describing it you realize there are related problems in adjacent code — so you ask the author to fix those too.
Fix: review what is in the diff. Adjacent code that was broken before this PR is not the author's problem to fix in this PR. If you want it fixed, file a separate ticket. Expanding PR scope mid-review creates resentment and delays; it also makes the PR less reviewable, which hurts future review quality.

**Pitfall 5: Never raising design concerns until the code is too established to change.**
The tell: you notice a structural issue but think "it's just one PR, I'll raise it later" — and "later" never comes because the pattern has shipped in five more places by then.
Fix: the first instance is the cheapest time to name a pattern. You do not need to block the first PR; you need to name the concern and create a ticket. "I want to flag that this is the second time we've added a query directly in a controller — I don't think it's a crisis yet, but worth a team conversation before it becomes a pattern."

**Pitfall 6: Confusing "reversible" with "fine to ignore."**
The tell: you categorize a concern as non-blocking because it is technically reversible, and then assume it will therefore get fixed, when in fact it will not.
Fix: "reversible" governs whether to block merge — it does not mean the concern will be addressed unless you take explicit action. Non-blocking concerns that matter need tickets, owners, and follow-up. If you are not willing to do that work, ask yourself whether you actually believe the concern matters.

---

## Terms Used

- **Abstraction**: A design element that hides the details of an implementation behind an interface, allowing callers to work at a higher level. Abstractions add value when they genuinely hide complexity; they add cost without value when callers still need to understand the internals (leaky) or when they are introduced before there is more than one concrete use case (premature).

- **Blocking**: A review verdict or comment that indicates the concern must be resolved before the change merges. In design review, blocking is reserved for concerns that will create real, compounding pain and cannot be cheaply reversed if shipped.

- **Cohesion**: The degree to which the elements inside a module, class, or function belong together — that is, they serve a single, coherent purpose. High cohesion makes code easier to understand and test; low cohesion means a unit is doing multiple unrelated things.

- **Coupling**: The degree to which one piece of code depends on the internals of another. Necessary coupling (a payment form depends on the payment model) is unavoidable. Incidental coupling (a function takes a large object to use one field) adds fragility without adding clarity.

- **Design review**: A review pass that operates above the correctness level, asking whether the change fits the system's structure — whether it respects layer boundaries, introduces appropriate abstractions, names things accurately, and avoids one-way-door decisions made without deliberateness.

- **Follow-up ticket**: A recorded work item created to track a concern that did not block the current merge but should not be forgotten. A non-blocking design comment without a follow-up ticket is a comment that will be ignored.

- **Layering**: The practice of organizing code into layers (presentation, business logic, persistence, etc.) so that each layer can be understood and modified without tangling the others. Layering review asks whether new logic lives in the appropriate layer and whether any layer boundaries are being crossed without a stated reason.

- **Non-blocking**: A comment or concern that is raised but does not prevent the change from merging. Explicitly marking a comment as non-blocking removes ambiguity and lets the author act without waiting for a separate signal about whether approval is being held.

- **One-way vs. two-way door decision**: A framing for decision reversibility. Two-way door decisions can be undone cheaply if they turn out to be wrong. One-way door decisions — schema changes, public API shapes, wire formats, stored data structures — are difficult or impossible to reverse after the fact. Design review flags one-way-door decisions so they are made deliberately.

- **Premature abstraction**: An interface, class, or layer introduced before there are at least two concrete use cases that justify it. Premature abstraction locks in a design before the real shape of the problem is understood, making the abstraction expensive to change when the second use case turns out to be different from what was assumed.

- **Reversible decision**: A design choice that can be changed later with proportionate effort. Reversibility is the key input to the blocking/non-blocking decision: a concern about a reversible decision can often be tracked as a follow-up rather than blocking merge.

- **Review bottleneck**: The condition where the review process, rather than the quality of the code, becomes the limiting factor in how fast the team ships. Design review is the most common source of bottlenecks, because design concerns are harder to resolve unambiguously than correctness concerns.

- **Scope creep**: The expansion of a PR or task beyond its original stated purpose. In review, reviewer scope creep happens when a reviewer asks the author to fix problems that are adjacent to the diff rather than part of it. This delays the current PR and damages the author-reviewer relationship.

- **Verdict**: A review comment that states a conclusion as fact rather than asking a question or naming a tradeoff. Verdicts are appropriate for clear correctness bugs; they are almost always wrong for design concerns, where the author may have context the reviewer lacks.

---

## Going Deeper

**Read:** Find a closed PR in your own codebase that had a multi-round design conversation. Read the full comment history: which comments were framed as questions, which as verdicts? Which ones blocked merge, and was blocking justified by the criteria in this lesson? What happened to the concerns that were marked non-blocking — were they followed up? This is one of the most instructive exercises available to an intermediate reviewer.

**Practice:** Take any PR you're currently reviewing or have recently reviewed, and run it through the Design Review Lens Checklist. For each concern you find, write out both the verdict form and the tradeoff-question form. Notice how much the conversation changes when you read them side by side. Then apply the Blocking/Non-Blocking Rubric to each concern and see whether your initial instinct — to block or not — survives the structured test.

**Practice the flaw vs. preference call specifically:** For each design concern in that PR, try to complete this sentence: "If this ships as-is, the specific concrete bad outcome will be ______." If you cannot complete it precisely, you may be looking at a preference. Do this for five PRs and you will develop much faster intuition for where the line is.

**Bridge to Rung 6:** This lesson has been about how to give design feedback well — how to raise concerns that serve the author rather than frustrating them. Rung 6 flips the perspective entirely: now you are the author, and the design feedback is coming at you. The skills transfer in unexpected ways. Having practiced framing concerns as questions rather than verdicts will help you recognize when incoming feedback is framed that way — and when it is not. Rung 6 is about how to read the full review before reacting, how to distinguish genuine concerns from preferences you can push back on gracefully, and how to respond without performing agreement you don't feel or capitulating to feedback you believe is wrong. The hardest part of receiving design review is the same as the hardest part of giving it: the flaw-versus-preference distinction, from the other side of the table.
