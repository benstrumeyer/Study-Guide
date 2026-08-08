# L06 — Setting Technical Direction That Actually Gets Adopted

> **"We will use X" is an opinion; a framed tradeoff is a direction people can follow AND challenge.**

**Tier:** Intermediate  ·  **Lesson handle:** A technical-direction one-pager: the constraint, two or three options framed as tradeoffs against stated criteria, an explicit 'do nothing / buy instead' option, a single defended recommendation, and a sketch of the incremental migration path.

---

## Intuition

Imagine a city being built in the 1950s. The city planner doesn't design every building — that would be absurd, and the buildings haven't been imagined yet. What the city planner does is lay out the zoning map: residential here, commercial there, industrial at the edge, a grid of roads at this block size, a setback requirement so buildings don't crowd the sidewalk, a height limit in the historic district.

Those constraints look boring. They're not. They are the direction. A hundred developers working across decades will make decisions inside that frame. Some will build ugly buildings and some beautiful ones, but they will all be connected to the same roads, they won't accidentally put a rendering plant next to the elementary school, and the downtown will be walkable because the setbacks forced it.

Now imagine the planner instead spent those years producing an exquisite rendering of The Perfect City — a gleaming vision of how everything could look in 2080 if everything went exactly right. It's beautiful. Architects pin it to their walls. No one knows how to use it to decide whether to put parking behind the building or beside it. It's admired. It doesn't get adopted.

Technical direction at staff level is the zoning map, not the rendering. It is the constraint inside which many teams build for quarters or years. Its value is not in being pretty or clever or visionary — its value is in being specific enough that the next hundred decisions can be made consistently and correctly without you in the room. The zoning map is worth almost nothing if it can't be incrementally built out — if every lot requires a variance hearing with the planner before anything gets done, the planner has not set direction, they have created a bottleneck.

This lesson is about how to write the zoning map.

---

## What's actually happening

### What technical direction actually is

Technical direction is not a technology choice. It is the architecture, strategy, or set of constraints that a group of teams lives inside for quarters or years. It answers questions like:

- How will we structure our services boundary-wise for the next two years while the platform team builds the new event bus?
- What is the acceptable surface area of direct database access versus going through the service layer?
- How do we handle auth across our mobile and web clients while the identity system is being rebuilt?
- Do we write our own observability tooling or adopt the vendor solution?

Notice that all of those are questions about constraints and patterns, not about individual features. Technical direction operates at a higher altitude than "how should this API be designed" and lower altitude than "what is the company's three-year technology strategy." It is the middle layer — the layer that translates high-altitude strategy into constraints that individual teams can make daily decisions against.

A direction that operates at this layer has three properties:

1. It is durable enough to be worth the coordination cost of setting it — it will still matter in six months.
2. It is specific enough that teams can make consistent decisions without asking you every time.
3. It is open to challenge — it states its reasoning so that when the world changes, teams know which assumption broke and can come back.

If it lacks property one, it's not direction, it's a design review comment. If it lacks property two, it's not direction, it's a philosophy. If it lacks property three, it's not direction, it's a mandate, and mandates get quietly ignored.

### The difference between a verdict and a defended tradeoff

The most common failure mode when a senior engineer is asked to "set technical direction" is producing a verdict: "We will use Kafka." "We should move to a monorepo." "All new services will use gRPC." These statements might be correct. They are almost never adopted at scale, because nobody can reason inside them.

A defended tradeoff is different in shape. It says:

- Here is the constraint we are working inside (the forcing function — the thing making the current situation untenable or the opportunity real).
- Here are the two or three meaningfully different ways to address it.
- Here is what we would optimize for if we chose each one (stated criteria — not post-hoc rationalization, but the actual values in tension).
- Here is what each option costs: not just engineering effort, but operational burden, learning curve, blast radius if it goes wrong, lock-in.
- Here is what I recommend, and here is specifically what we give up by not choosing the others.

That last sentence is load-bearing. Naming the conscious sacrifice is what makes it a tradeoff rather than a verdict. It tells the reader: I have actually considered the alternatives, I am not in love with my conclusion, and if the thing I sacrificed matters more to you than it does to me, I want to hear that.

The full shape of a direction is not "choose A" — it is "given constraint C, with criteria X, Y, Z in roughly that order of priority, option A wins, but it costs us W, and if W turns out to matter more than we think, we should revisit."

### Stated criteria: how to avoid rigging the choice

One of the most common ways technically correct direction fails to get adopted is through rigged option sets. The writer — often without malice — frames the options so that their preferred answer is the only one that satisfies the obvious criteria, and the alternatives are characterized in their weakest form.

Rigged option sets have a tell: the criteria and the preferred answer were developed together. You can feel it when you read them — the criteria seem suspiciously tailored to exclude exactly the option the author didn't want.

The fix is to state your criteria before you evaluate your options, and to force yourself to steelman each alternative. Ask: what would a senior engineer who preferred this option say about why it's right? Write that down honestly. Then evaluate all options against the same criteria.

The stated criteria are also what let the direction be challenged legitimately. When someone comes back six months later and says "the situation has changed," they can point to a specific criterion: "We chose A because Y mattered more than Z, but now Z is the bottleneck." That is a productive conversation. Without stated criteria, the challenge sounds like "I don't like A" and the direction-setter sounds like "well I do" — and nothing useful happens.

### The don't-build option as first-class

Most technical direction documents present two or three build options and ask which one to build. This is a mistake. One of your options must always be: don't build this ourselves.

Don't-build can take several forms:
- **Buy**: a vendor solves this problem well enough that the cost of owning it ourselves isn't justified.
- **Adopt**: an open-source solution already exists and is actively maintained; we should use it, even if it doesn't fit our exact shape.
- **Defer**: the problem is real but not blocking enough to justify the coordination cost of solving it now. Solve the current constraint with a known-temporary hack and revisit in two quarters.
- **Delete**: the system or feature creating the problem can be removed. The simplest migration path is the one where you don't arrive at the destination at all.

The don't-build option is often the highest-leverage choice — not because building is bad, but because every system you own is a system you operate, secure, debug at 2am, onboard new engineers into, and eventually have to migrate away from. The lifetime cost of a system is almost always higher than its build cost, and most direction-setters are much better at estimating build cost than lifetime cost.

Including a serious don't-build option also signals intellectual honesty. It tells your audience you have considered whether the premise of the question is right. That credibility is worth a lot — it makes your recommendation when you do recommend building much more persuasive.

This idea foreshadows Rung 9 (Judgment, Restraint, and Knowing What Not to Do), where restraint becomes the signature move of the most experienced engineers. At this rung, just get in the habit of naming it.

### The destination-vs-path trap: architecture astronautics

Architecture astronautics is the condition of producing technically correct, impossibly ambitious, beautifully reasoned direction that nobody can actually migrate to. The astronaut has figured out the ideal end-state. They have not figured out how to get there from Tuesday.

The trap is understandable. Setting direction requires thinking clearly about where you want to land, and it is genuinely easier to reason about the destination than about the messy, partial, politically complicated path. The destination is clean. The path is full of legacy systems, teams with competing priorities, features that got built on top of the thing you want to deprecate, and engineers who have spent three years learning the old way.

Direction that can't be migrated to incrementally is not direction. It is a document.

The migration story has several components:

**The incremental adoption path.** What is the first step that produces value? What does the system look like after step one, step two, step three? Each step should be independently shippable and should leave the system in a better (or at minimum no worse) state than before it. If the only version of the migration is "we do all of it at once," the direction is not ready.

**What gets deprecated and when.** Direction that adds without subtracting grows the system. Be specific about what the old pattern is, when new work should stop using it, and when existing uses will be migrated. A direction that says "new services should use the new pattern but old services can keep the old one indefinitely" is not direction — it is permission to have two systems forever.

**What value lands early.** The teams who live through a migration bear a real cost. Their velocity drops while they're learning the new thing, their existing code looks worse against the new standard, their backlog grows with migration work that doesn't ship user value. You owe them something that improves their situation before the migration is complete. If the payoff is entirely back-loaded — "it'll be better once we're done" — you will lose people midway through.

**The human cost of change.** Engineers who have spent years mastering the system you're deprecating are not wrong to feel the loss. Their knowledge is real and it was hard-won. A migration story that ignores this gets quietly sabotaged — not out of malice, but because the people bearing the highest cost are also the people with the most leverage to slow it down. Name the cost. Find the people most affected and involve them in the migration design. The migration will be better for it, and you will get adoption you wouldn't have gotten otherwise.

### Adopted vs admired

The distinction that matters most at this rung is not whether the direction is correct. It is whether the direction gets followed.

Direction that is technically correct but practically un-followable fails. The teams nod politely and then do what they were going to do anyway, perhaps with a thin veneer of the new terminology. This is the "admired but not adopted" failure mode — the document gets linked in onboarding, mentioned in architecture reviews, held up as the ideal, and quietly ignored in actual implementation decisions.

Direction fails to get adopted for predictable reasons:

- It requires too much investment to comply with before any benefit appears.
- The people who have to comply weren't involved in making it and don't understand the reasoning.
- Compliance requires navigating dependencies the direction-setter doesn't control.
- The direction is stated as a destination without a path, so every team has to invent their own migration independently.
- The existing pattern is not actively deprecated, so teams correctly reason that the old way still "works" and the new way costs them time.

The test for adopted direction is embarrassingly simple: six months later, are the teams that this direction was aimed at making decisions consistent with it? Not "do they know about it" — do they actually make different decisions because of it?

### The firmness spectrum: mandate vs guideline

Not all direction needs the same firmness. Firmness should track reversibility and blast radius.

For a decision that is hard to reverse and has a large blast radius — say, the choice of event-streaming infrastructure that will underpin fifteen services — firm prescriptive direction is appropriate. The cost of teams diverging is high, the cost of changing course later is high, so it is worth the friction of saying "this is the standard and deviating requires a documented exception."

For a decision that is easy to reverse and has a small blast radius — say, how to structure the directory layout of a new service — a loose guideline is more appropriate. Teams can experiment, best practices can emerge from practice rather than being declared up front, and enforcing a single answer costs more than the inconsistency.

The mistake is applying the same firmness to everything. Over-prescriptive direction on low-stakes decisions creates resentment and trains people to ignore direction generally. Under-prescriptive direction on high-stakes decisions leads to divergence that is expensive to fix.

A useful heuristic: the harder it is to reverse a decision, the more important it is to make it once and enforce it consistently. Reversibility is your calibration signal.

---

## The workflow (copy this)

Use this six-step sequence every time you are asked to set technical direction. Don't skip steps. Each one exists because skipping it is a specific failure mode.

**Step 1: State the constraint.**
Before you name any options, write one paragraph describing the forcing function. What is breaking, slowing down, or creating risk today? What opportunity will close if you don't decide? What makes the current state untenable? If you can't write this paragraph clearly, you do not yet understand the problem well enough to set direction. Go talk to the teams experiencing the pain before you continue.

**Step 2: Enumerate two to three real options, plus an explicit don't-build option.**
Not the option you want and a strawman — real alternatives that a thoughtful engineer might choose. For each option, write two to three sentences describing what it actually is and what makes it genuinely attractive. Include at least one don't-build variant (buy, adopt, defer, or delete).

**Step 3: State your criteria before scoring.**
Write down three to five criteria you will use to evaluate the options. These should reflect the actual values in tension: delivery speed vs. operational simplicity, vendor lock-in vs. engineering cost, team learning curve vs. long-term maintainability. State these criteria in the order you will prioritize them, and commit to that ordering before you score anything.

**Step 4: Score honestly.**
Evaluate each option against each criterion. Where an option you don't prefer wins on a criterion, say so. Where the don't-build option is stronger than you'd like, say so. The purpose of this step is to surface the genuine tradeoffs, not to justify a predetermined answer.

**Step 5: Recommend with the conscious sacrifice named.**
Make a single recommendation. State specifically what you give up by not choosing the alternatives. Use language like: "We recommend X. This means accepting [the cost]. If [criterion Z] turns out to matter more than we currently believe, the right revisit point would be [milestone or signal]."

**Step 6: Sketch the migration path.**
Write the first three steps of adoption. What does a team do this sprint to start complying? What does the system look like in six weeks? What gets deprecated, when, and who owns that deprecation? If you can't write this, go back to Step 1 — the direction is not ready.

---

## Produce the artifact

The technical-direction one-pager. Aim for one to two pages. If it's longer, you have not made the hard choices yet.

```markdown
# Technical Direction: [Short problem label]

**Date:** [YYYY-MM-DD]  
**Author:** [Your name]  
**Status:** Draft / Proposed / Accepted  
**Audience:** [Teams affected]

---

## Constraint

[One paragraph. What is the forcing function? What is breaking or slowing down today?
What makes the current state untenable or the opportunity real?]

---

## Options

### Option A — [Name]
[2-3 sentences: what this is and what makes it genuinely attractive.]

### Option B — [Name]
[2-3 sentences: what this is and what makes it genuinely attractive.]

### Option C — [Name]
[2-3 sentences: what this is and what makes it genuinely attractive.]

### Option D — Don't build / buy / defer / delete
[2-3 sentences: what the don't-build path looks like and what makes it genuinely attractive.]

---

## Criteria (in priority order)

1. [Criterion 1] — [Why this matters most in this context]
2. [Criterion 2] — [Why this matters and how it relates to #1]
3. [Criterion 3] — [Why this matters and its relationship to the above]

---

## Evaluation

| Criterion           | Option A | Option B | Option C | Don't Build |
|---------------------|----------|----------|----------|-------------|
| [Criterion 1]       |          |          |          |             |
| [Criterion 2]       |          |          |          |             |
| [Criterion 3]       |          |          |          |             |

[2-3 sentence narrative of where the genuine tensions are. Where does the preferred option lose?]

---

## Recommendation

We recommend **[Option X]**.

**What we give up:** [Specific cost. Be honest about what the alternatives would have done better.]

**Revisit signal:** If [specific condition or metric], we should revisit this decision at [milestone].

---

## Migration path

**Step 1 (this sprint / [date range]):** [What a team does first. What value this delivers.]

**Step 2 ([date range]):** [Next increment. What has changed. What value lands.]

**Step 3 ([date range]):** [Following increment. What gets deprecated. Who owns it.]

**Deprecation:** [Old pattern] will be deprecated by [date]. New work should not use it starting [date]. Existing uses will be migrated by [date / team].

**Human cost acknowledgment:** [Who bears the highest cost of this migration. What we're doing to involve them and reduce that cost.]
```

---

## Pitfalls

**Pitfall 1: Verdict, not tradeoff.**
The tell: your document says "we will use X" without naming what X costs or what you'd lose by choosing Y. Other teams read it and either comply without understanding the reasoning or ignore it without being able to articulate why.
Fix: Go back to Step 5. Write the sentence "We recommend X. This means accepting [cost]." If you can't finish that sentence honestly, you have not finished the direction.

**Pitfall 2: No don't-build option.**
The tell: all of your options are variants of building the same thing in different ways. Nobody reading the document would know that buying or deferring was considered.
Fix: Before writing options, force yourself to spend fifteen minutes making the strongest possible case for not building this at all. Write it down. Even if you conclude building is right, this exercise will sharpen your reasoning and build credibility with readers who will ask "did you consider just using the vendor solution?"

**Pitfall 3: Falling in love with the destination (architecture astronautics).**
The tell: your direction document is detailed and compelling about the end state but vague about how to get there. It includes phrases like "once we've completed the migration" without specifying what completing the migration actually means.
Fix: Write the migration steps before you finalize the direction. If you can't write a credible step one, the direction is not ready. A direction without a migration path is a wish.

**Pitfall 4: No migration path — or a migration path that requires doing everything at once.**
The tell: the migration section says something like "teams should migrate to the new pattern as part of their normal work" with no specifics about what that means or when it should be done.
Fix: Write three concrete, dated steps. Each step should be independently shippable and should leave the system better than before. If you can't do this, the direction needs more design work before it's shared.

**Pitfall 5: Ignoring the human cost of migration.**
The tell: your migration story is entirely about technical steps and timelines. The people who built the existing system, who know it deeply, who will bear the cost of learning and migrating — they don't appear in your document.
Fix: Name the teams that bear the highest migration cost. Talk to the engineers who will be most affected before you finalize the direction. Involve them in the migration design. At minimum, acknowledge in the document that migration has a human cost and that you're tracking it.

**Pitfall 6: Rigged option set.**
The tell: the criteria and the preferred option appear to have been designed together. The alternatives are described in their weakest form. A reader who preferred a different option would feel their view wasn't seriously considered.
Fix: Before writing criteria, ask yourself: "What would a thoughtful engineer who prefers Option B say is the right set of criteria?" Write down the criteria that would make Option B win. Then synthesize an honest set of criteria that captures the real tension. If the criteria that would change the outcome don't appear in your document, your option set is rigged.

**Pitfall 7: Mistaking a correct direction for an adopted one.**
The tell: you wrote a technically excellent document, presented it to an architecture forum, got polite approval, and declared it done. Six months later, half the teams are still using the old pattern.
Fix: Adoption is a separate project from direction-setting. After the direction is accepted, track whether teams are actually making different decisions. Find the teams that aren't complying and understand why — often there is a legitimate obstacle you didn't anticipate. Direction that isn't followed needs either a better migration path or a harder look at whether the direction itself was right.

---

## Terms used

- **Technical direction**: The architecture, strategy, or set of constraints that a group of teams lives inside for quarters or years. Not a single design decision — a frame that shapes many decisions.

- **Defended tradeoff vs verdict**: A verdict says "do X." A defended tradeoff says "given constraint C and criteria X/Y/Z, option A wins, and here is specifically what we give up." The tradeoff form allows challenge; the verdict form invites either compliance or quiet resistance.

- **Stated criteria**: The explicit values being optimized — delivery speed, operational simplicity, reversibility, etc. — written down before options are scored, so the evaluation can be audited and challenged. Criteria stated after the choice is made are rationalization, not reasoning.

- **Don't-build option (buy, adopt, defer, delete)**: An explicit option to not build the thing internally. Buy: use a vendor. Adopt: use open source. Defer: solve the immediate problem with a temporary hack and revisit later. Delete: remove the system or feature that creates the problem.

- **Migration path / migration story**: The incremental sequence of steps by which teams move from the current state to the direction's target state. Includes what gets deprecated, when, who owns it, what value lands at each step, and who bears the cost.

- **Deprecation**: The formal end-of-life of a pattern, API, or system. Deprecation has a date, an owner, and a migration path. "Deprecated" without those three things is not deprecation, it is a preference.

- **Architecture astronautics**: The condition of producing correct, ambitious technical direction that is so focused on the destination that nobody can figure out how to migrate there from Tuesday. Named for the tendency to design for an ideal future that requires leaving the current planet entirely.

- **Adopted vs admired direction**: Adopted direction changes how teams make decisions in practice. Admired direction is referenced in onboarding and linked in architecture docs but not actually followed. The distinction is whether behavior changed, not whether people agreed.

- **Human cost of change**: The real cost borne by engineers during a migration — learning new patterns, rewriting working code, having their expertise temporarily devalued, carrying migration work alongside feature work. Ignoring this cost produces quiet resistance and slow adoption.

- **Design document / technical strategy**: A written artifact that captures direction, including constraint, options, criteria, recommendation, and migration path. The one-pager format from this lesson is one shape this takes.

- **Blast radius**: The scope of impact if a decision goes wrong — how many teams, systems, or users are affected. Higher blast radius warrants firmer, more explicit direction.

- **Reversibility**: How hard it is to undo a decision. Less reversible decisions warrant more care and more prescriptive direction. More reversible decisions can be left as guidelines where teams experiment.

- **Lifetime cost (understand-operate-secure-remove)**: The total cost of a system over its life, including the cost to understand it (onboarding), operate it (on-call, monitoring), secure it (audits, patches), and eventually remove it (deprecation, migration). Almost always higher than build cost.

- **Opportunity cost**: What you give up by choosing one option. In technical direction, always name the opportunity cost of the recommended option explicitly — what the alternatives would have done better.

- **Influence without authority**: Driving outcomes through people you don't manage, by making reasoning transparent and by understanding what others care about. Covered at depth in Rung 7, but relevant here because direction is enforced through persuasion, not mandate.

---

## Going deeper

**Read:**
- Study any technical direction document your organization has produced in the last two years that was considered successful. Ask: does it have stated criteria? Does it name a conscious sacrifice? Does it have a migration path with concrete steps? Reverse-engineer the anatomy.
- Find one that was written but not adopted. Ask the same questions. The gaps will usually be in the migration path or the stated criteria.

**Practice:**
- Take a technical decision your team made in the last quarter — one that was made informally, or made as a verdict. Reconstruct it in the one-pager format. Write the constraint, the options, the criteria, the recommendation with the conscious sacrifice, and three migration steps. Share it with the team and see whether it surfaces anything that wasn't visible in the original decision.
- The next time you're in an architecture discussion that feels stuck, ask: "What are the criteria we're optimizing for, in priority order?" Write them on a shared screen. See whether the conversation becomes more productive.

**Bridge to Rung 7 — Influence Without Authority:**
A technically correct direction document that sits in a shared drive and is never discussed is not direction. Direction that travels through an organization does so through people — through conversations, through the engineers who champion it in their team's planning sessions, through the leaders who reference it when they make resource decisions.

At Rung 6 you produce the direction. At Rung 7 you learn how to move it through an organization where you have no management authority over the people who need to adopt it. That requires understanding what each stakeholder cares about, aligning early rather than presenting to a group cold, tailoring your framing to different incentives, and knowing how to disagree up when the people above you are moving in a direction you believe is wrong.

The technical content of direction and the social process of adoption are both necessary. Most engineers who are strong at one are weak at the other. Rung 7 is the social half.
