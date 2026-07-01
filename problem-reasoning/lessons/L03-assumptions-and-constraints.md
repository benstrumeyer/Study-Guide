# Lesson 3 — Surface Assumptions and Constraints

> **The box you're working in might not be real**: Most "impossible" problems are only impossible under a constraint nobody actually required — and most blown designs rest on an assumption nobody actually checked.

**Tier:** Novice  ·  **Lesson handle:** Two written lists for a problem: every assumption as a checkable statement, and every constraint marked hard or soft, with imported-not-required constraints circled.

---

## Intuition

Imagine you're packing for a two-week trip to a conference. You've been there before and you remember it being cold, so you pack heavy sweaters and a thick jacket. You also have a strict rule in your head: one carry-on only, must fit in the overhead bin. You pack accordingly, squeezing everything in, and you're proud of yourself for being disciplined.

You land. It's eighty degrees. The conference moved to a warm-weather city this year. The sweaters were wasted space. You have no light clothes.

Now let's unpick what went wrong. You had two invisible structures guiding your packing decisions, and you never wrote either of them down.

The first was an **assumption**: "It'll be cold, roughly as cold as last time." That was a guess about the world you treated as settled fact. You didn't check the forecast. You didn't look up the new location. The assumption lived in your head as a background truth, not a claim you were actively holding.

The second was a **constraint**: "One carry-on, must fit the overhead bin." But here's the question you didn't ask yourself: is that constraint real or imported? Did the conference organizer say "one carry-on"? Did you buy a non-checked-bag ticket? Or did you just carry over a rule from a different trip, a different context, where it actually applied? If it was a checked-bag ticket and you had room in the hold, the constraint wasn't real. You boxed yourself in for free.

This is the shape of Rung 3. Before you design anything, before you write the first line of code, before you propose an architecture, you do two quick things: you **surface the assumptions** you are resting on — each one as a checkable claim — and you **surface the constraints** the answer must meet — marking each one hard or soft, and interrogating the ones you imported from somewhere else rather than received from the actual problem.

The sweaters were expensive. Wrong assumptions in engineering are more expensive. And self-imposed constraints that aren't real — those are the ones that make problems look impossible when they're not.

---

## What's actually happening

### Assumptions are invisible truths you haven't checked

An assumption is a claim about the world you are treating as settled without having verified it. That sounds obvious when you say it out loud. In practice, assumptions are nearly invisible — they don't feel like claims, they feel like context. They are the water you're already swimming in.

The reason they are dangerous is not that they are wrong — many will turn out to be correct. The reason they are dangerous is that they **fail silently**, and the failure surfaces far from where the assumption was made.

You write a function that processes a list of records, and somewhere in the logic you write `records[0]` to grab the first item. You didn't even consciously decide "the list is always non-empty." You just assumed it. The function works in every test you run, because in every test you constructed, you gave it at least one record. Weeks later, in production, an edge case delivers an empty list and the function crashes. The error log points to `records[0]`. But the real cause is the invisible assumption made much earlier, in the design phase, that never got written down.

This is the structure of silent failure: the assumption is made early, at design time, when the context feels obvious. The failure happens late, in a context the designer didn't anticipate, in a way that gives no hint about where the assumption was formed. The gap between those two moments — that's the cost.

**Common dangerous assumptions in engineering work:**

- *Input is always sorted* — you reason about the algorithm assuming ordered data, then an upstream service changes its output order.
- *This runs once* — you design for a single execution and later the system calls the function on every request, and the linear-time cost you didn't notice becomes a scalability crisis.
- *The network is reliable* — you don't build retry logic because in development the network never fails, and the assumption only breaks in the real environment.
- *IDs are unique* — you use an identifier as a primary key and discover, much later, that the upstream system recycles them after some expiration period.
- *The clock is monotonic* — you build time-based logic assuming time only moves forward, and then a clock adjustment, a leap second, or a distributed system with clock skew puts time briefly backward and your ordering logic produces garbage.

These are not exotic edge cases. They are extremely common engineering assumptions that, when left unwritten, eventually find the environment that falsifies them.

The discipline at Rung 3 is not to verify every assumption before you proceed — that would be paralyzing. It is to **write them down** and **express each one as a checkable claim**. "The input list is always non-empty" is a checkable claim. You can look at the upstream documentation. You can add an assertion. You can ask the person who owns the data pipeline. Once it's written, it's no longer invisible. It becomes something you can decide to verify, note as a risk, or protect against.

### Constraints are the boundary the solution must live inside

A constraint is a condition the solution must satisfy. Every real problem has them. Budget. Deadline. Scale. Latency. Compatibility requirements. Blast radius — meaning: what this change must not break. Regulatory compliance. Existing interfaces that consumers depend on. Team expertise.

Constraints are useful. They narrow the space of valid solutions, which is exactly what you want when you're trying to decide what to build. A solution space that is entirely open — no constraints at all — is actually harder to navigate than one with real boundaries. Constraints give you traction.

The problems come in three flavors.

**First: implicit constraints.** Constraints that are real and binding but never stated. You discover them the hard way, after you've already designed something that violates them. "Oh, we can't do it that way, the legacy system can't handle requests that fast." If that constraint had been on the list from the start, you wouldn't have gone down that path.

**Second: treating soft constraints as hard.** A hard constraint is one whose violation makes a solution invalid — a deal-breaker, a compliance failure, a broken interface that external code depends on. A soft constraint is a preference — something you'd like the solution to satisfy, but which could be traded against other preferences if there's a good reason. The problem is that both types often get expressed the same way: "We need X." That phrasing sounds binding. When you never explicitly ask "how hard is this constraint?", you can end up treating a preference as a non-negotiable and boxing yourself into a far narrower solution space than the problem actually demands.

**Third: treating hard constraints as soft.** The reverse failure. You decide a constraint is negotiable and violate it, only to discover it was actually load-bearing. A backwards-compatibility guarantee you thought you could break. A latency requirement you thought was aspirational that turns out to be a contractual SLA. These are expensive corrections.

The discipline is simple: when you list a constraint, ask yourself whether a solution that violated it would be **invalid** (hard) or merely **non-ideal** (soft). That question is worth a lot.

### Hard versus soft is a spectrum, not a binary

In practice, the hard/soft boundary is fuzzier than it sounds. Some constraints are genuinely hard — violating them makes the solution wrong, full stop. Some are genuinely soft — a stated preference that any reasonable design should accommodate if it can, but can trade off. But many sit in the middle: "we want latency under 200 milliseconds" might be hard for a real-time trading system and soft for an internal reporting dashboard on the same team.

When you're not sure, the right move is to name the uncertainty rather than decide it in your head. Write the constraint down, mark it "hard? / soft?", and make it a thing you explicitly resolve — by asking, by checking documentation, by looking at what breaks if you violate it. That explicit resolution is the whole game.

### The "is this real or imported?" question

This is the most powerful question on the list, and the one engineers ask least often.

Some constraints are **given** — the problem owner stated them, they're in the requirements, they're in the contract. You didn't have to go looking for them; they came to you.

Some constraints are **imported** — you carried them in from a different context, a different project, a convention from the way your team usually does things, an assumption about what the organization will accept, a rule you followed last time. Nobody told you this was a constraint. You just... brought it.

Imported constraints are dangerous not because they're wrong — many imported constraints are perfectly sensible. They're dangerous because you never interrogated them. You didn't ask: does this apply here? Is this actually required? Or am I carrying it over because it was true somewhere else?

The clearest example: conventions that look like laws. Your team always adds a caching layer. Your codebase always uses a particular design pattern. The previous version of the system had a database schema that everyone's been careful to maintain. These patterns can feel mandatory. Sometimes they are. Often, for this particular problem, they're not. The convention is a solution to a constraint that existed somewhere else; it may not apply here.

When you list your constraints, the last step is to run each one through a quick check: **"Did someone actually tell me this, or did I bring it with me?"** The ones you brought with you are the ones to circle — not to discard, but to explicitly question. You might keep the constraint after questioning it. That's fine. The point is to have chosen it rather than inherited it silently.

---

## The workflow (copy this)

This workflow takes between five minutes and thirty minutes depending on problem complexity. For small problems, it might just be a quick mental pass that you write up in a few bullets. For large architectural decisions, it's a real artifact you share with your team.

**Step 1: Write down every assumption your approach rests on.**

Don't filter yet. Just externalize. What is your approach taking for granted about the inputs, the environment, the scale, the users, the system state, the operating conditions? Dump everything you can think of.

**Step 2: Convert each assumption into a checkable statement.**

"The list won't be empty" is checkable. "Input will behave normally" is not checkable — it's too vague. Force yourself to express assumptions in terms a test or a conversation could resolve. If you can't phrase it as something that could be checked, you don't understand the assumption clearly enough yet.

**Step 3: Write down every constraint the solution must satisfy.**

Again, don't filter yet. Budget, deadline, scale, latency, compatibility, blast radius, team capability, infrastructure limitations, compliance. What would make a solution to this problem invalid or problematic?

**Step 4: Mark each constraint hard or soft.**

Go through your constraint list and mark each one. Hard = a solution that violates this is invalid. Soft = a solution that violates this is non-ideal but not disqualifying. For anything you're unsure about, write "hard? / soft?" and flag it for resolution.

**Step 5: For each constraint, ask where it came from.**

Did someone tell you this was a constraint? Or did you bring it yourself? The ones that came from the problem owner or are written in requirements or contracts stay as-is. The ones you imported get circled. They're not necessarily wrong — they're just candidates for explicit questioning.

**Step 6: Question the circled ones.**

For each imported constraint: does it apply here? What happens if you relax it? Is the underlying reason for it present in this problem, or was it present in the context you imported it from?

**Step 7: Identify your highest-risk assumptions.**

Look back at your assumption list. Which ones, if they turned out to be false, would invalidate the most work? Those are the ones worth verifying early — before you've built on top of them. You don't have to verify everything; you verify the ones that would hurt most to get wrong.

---

## Produce the artifact

```
## Assumption and Constraint Audit — [Problem Name]
Date: [date]  Author: [you]

---

### Assumptions

(Each is phrased as a checkable statement.)

| # | Assumption | Risk if false | Verified? |
|---|-----------|---------------|-----------|
| 1 | [e.g., "The input list is never empty"] | [e.g., "Crash or incorrect result"] | [ ] No / [ ] Yes / [ ] Mitigated |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

**Highest-risk assumption (if wrong, most work invalidated):**
→ Assumption #___: [restate it]

---

### Constraints

| # | Constraint | Hard / Soft | Source (given / imported) | Interrogated? |
|---|-----------|-------------|--------------------------|---------------|
| 1 | [e.g., "Response time must be under 500ms"] | Hard | Given — SLA doc | ✓ |
| 2 | [e.g., "Must use the existing DB schema"] | Hard? / Soft? | Imported — convention | ⊙ Circled |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |

**Circled (imported, not verified as required) constraints:**
→ Constraint #___: [restate it]
   Question: [Does this apply here? What is the underlying reason? What happens if relaxed?]
   Decision: [Keep / Relax / Verify with stakeholder]

---

### Notes / follow-up
[Anything that needs a conversation before proceeding]
```

Fill this out before you start designing. It takes five to fifteen minutes. It will regularly save you days.

The artifact doesn't need to be polished. It needs to be honest and explicit. The value is in the act of making the invisible visible — not in the formatting.

---

## Pitfalls

**Pitfall 1: Leaving assumptions implicit ("I'll just keep them in mind")**

The tell: You're asked to walk someone through your design and you say "well, I'm assuming the data is always sorted" mid-sentence, as a caveat, rather than pointing to an item on a list.

Fix: If an assumption isn't written down, it isn't managed — it's just lurking. The moment you say "I'm assuming X" out loud, write it down. The list is the whole point.

---

**Pitfall 2: Treating all constraints as hard and boxing yourself in**

The tell: You say "we can't do it that way" but when pressed, the reason is "we've always done it the other way" or "it would be a lot of refactoring." These are costs, not hard constraints. A hard constraint makes the solution invalid; a high cost makes a solution expensive.

Fix: When you mark a constraint as hard, write down the consequence of violating it. "Violating this breaks the customer-facing API contract" is a real hard constraint. "Violating this would require us to refactor the data model, which would take a sprint" is a real cost — but it belongs in the soft column, where you can weigh it.

---

**Pitfall 3: Treating a hard constraint as soft and breaking something real**

The tell: You decide a constraint is "probably just a preference" without actually verifying it, relax it in your design, and discover later that it was a contractual SLA or a downstream dependency that breaks if violated.

Fix: When in doubt, flag it and ask. The cost of a five-minute conversation to verify a constraint's hardness is much lower than the cost of rework after you've built on a wrong assumption about what you could relax.

---

**Pitfall 4: Accepting imported constraints without questioning them**

The tell: You describe a constraint by saying "we always do it this way" or "the previous version did it this way" — and you haven't asked whether "this way" is actually required for this problem.

Fix: Anything you didn't receive from a problem owner or a requirements document gets a circle and a question. Not a rejection — a question. "Why does this constraint exist? Does the reason apply here?" You'll keep most of them. The ones you don't keep would have silently constrained you for no reason.

---

**Pitfall 5: Forgetting the "must not break" constraints**

The tell: Your solution list focuses on what the new system must do and neglects what it must not disturb. You ship a change and it works perfectly for its stated purpose and silently breaks an adjacent system that depended on old behavior.

Fix: Explicitly ask, as part of your constraint list: "What must this solution not break?" Blast radius is a constraint. Enumerate the things that are currently working and would be invalidated by getting this wrong. These don't tend to surface themselves; you have to go looking.

---

**Pitfall 6: Stating constraints so vaguely they can't be tested**

The tell: Your constraint list says things like "must be fast" or "should scale well" or "needs to be maintainable." These are hopes, not constraints. You cannot verify them. You cannot use them to evaluate a solution.

Fix: Constraints need enough precision to be testable. "Must be fast" becomes "must return a response within 500 milliseconds at the 99th percentile under the expected load." "Should scale well" becomes "must handle 10x current peak traffic without architectural changes." The more precise the constraint, the more useful it is when you're deciding between options.

---

## Terms used

- **Assumption** — A claim about the world you are treating as settled without having verified it. Assumptions are invisible by default; the discipline is making them explicit and stating them as checkable claims.

- **Checkable claim** — An assumption phrased precisely enough that some test, conversation, or lookup could confirm or refute it. "The input list is never empty" is checkable; "input will behave normally" is not.

- **Constraint** — A condition the solution must satisfy. Constraints define the boundary within which valid solutions live.

- **Hard constraint** — A constraint whose violation makes a solution invalid or disqualifying. Breaking a hard constraint means the solution doesn't work, breaks a contract, fails compliance, or damages something it must not damage.

- **Soft constraint** — A preference the solution should try to satisfy but which can be traded against other considerations if there's sufficient reason. A solution that violates a soft constraint is non-ideal, not invalid.

- **Imported constraint** — A constraint you carried in from another context — a previous project, a team convention, an inherited pattern — rather than one you received from the actual problem at hand. Imported constraints may be valid, but they require explicit questioning rather than silent acceptance.

- **Silent failure** — A failure mode where an incorrect assumption causes the system to produce wrong behavior, but the failure surfaces far from where the assumption was made, making it hard to trace back to the root cause.

- **Blast radius** — The scope of what would break, degrade, or be affected if a solution goes wrong or a constraint is violated. "What must not break" is a constraint; enumerating the blast radius is how you find it.

- **Convention (vs law)** — A convention is a way things are typically done in a given context — by habit, by historical precedent, by team norms. It can be changed without violating anything external. A law (in the engineering sense) is a real external requirement that binds you regardless of preference. Conventions masquerading as laws are a frequent source of imported constraints.

- **Load-bearing belief** — A belief (assumption or inference) that a significant portion of your design rests on. If a load-bearing belief turns out to be false, a large portion of the work may need to be revisited. Identifying load-bearing beliefs lets you prioritize what to verify.

- **Provenance (of a belief)** — Where a belief came from. Did it come from the problem owner? From documentation? From your own inference? From a convention you imported? Tracing provenance helps you identify which beliefs are well-founded and which are at risk.

---

## Going deeper

**Read:** If your assumptions and constraints list is solid, the next question is sharper: which of these items are facts you've actually confirmed, and which are inferences or guesses wearing the costume of facts? Rung 4 — "Separate Facts from Inferences from Guesses" — is where you sort your understanding into those three buckets and learn to catch the moment when an inference quietly promotes itself to a fact just through repetition.

**Practice:** Take a design decision you've made in the past — a schema, an API shape, an architectural choice — and retroactively fill out the Assumption and Constraint Audit for it. How many assumptions were never written down? How many constraints turned out to be imported? This exercise, done on past work, calibrates your eye for present work.

**Practice:** The next time you're in a design discussion and someone says "we can't do it that way," pause and ask two questions: "Is that a hard constraint or a preference?" and "Where did that constraint come from?" You don't need to challenge the constraint — just make it explicit. You'll be surprised how often the answer is "I'm not actually sure."

**Bridge to Rung 4:** There's a moment in the Assumption and Constraint Audit where something uncomfortable happens. You're writing your assumptions list and you realize that some of those items aren't quite assumptions — they're inferences you've drawn from incomplete data. And some of those inferences were drawn weeks or months ago and have since been repeated enough times that they feel like facts. Rung 4 gives you the vocabulary and the method to sort those categories out, and — crucially — to catch the moment when an inference starts to harden into a "fact" without anyone having actually verified it.
