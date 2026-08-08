# Lesson 5 — Synthesize Research Into Personas and Jobs-to-Be-Done

> **The difference between a decoration and a constraint**: a persona that doesn't change a design decision is just a character sheet someone hung on the wall.

**Tier:** Intermediate  ·  **Lesson handle:** One evidence-grounded persona (goals / behaviors / context) plus two job stories in the canonical shape, and a one-sentence defense of why a segment is or isn't worth designing for.

---

## Intuition

Imagine you are a contractor hired to renovate a kitchen. Before you pick a single cabinet style, your client hands you two documents.

**Document A** reads:

> *"Sarah, 34. Loves cooking. Busy mom. Tech-savvy. Values convenience and family time."*

You nod. But when you go to spec the countertop height, the drawer pull placement, the lighting temperature — Document A gives you nothing. You're guessing. Sarah is a vibe, not a constraint.

**Document B** reads:

> *"The person using this kitchen batch-cooks on Sunday afternoons for the whole week. She has three kids under seven and works full-time. She moves between the stove, the counter, and the fridge in a tight loop that takes her about forty seconds per cycle. She has never once used the breakfast bar — it collects mail. She resents anything that adds a step when her hands are full."*

Now you can make decisions. Counter height: standard or slightly lower for leverage. Drawer pulls: large loop handles operable with an elbow. Overhead lighting: bright and even over the prep zone. Breakfast bar: reclaim it as storage. Document B is a constraint document. Document A is a mood board.

That gap — between a character description and a decision filter — is the entire lesson.

A persona is only useful when it is the distilled residue of real observations about a real user type, and when you can hold it up against a proposed feature and ask: "Would this person, in this situation, actually want this?" If the answer is "I still can't tell," the persona hasn't done its job.

Jobs-to-be-done work the same way. A job story is not a feature request in disguise. It is a description of a situation, a motivation, and a desired outcome — with no solution baked in. The job exists before your product existed and will exist after your product is discontinued. Getting the job shape right is what keeps you honest about whether you're solving the user's real problem or the one your team found easiest to pitch.

---

## What's actually happening

### From raw notes to pattern to persona

After a round of user interviews or usability tests, you are sitting on a pile of observations: quotes, behaviors, workarounds, moments of confusion, moments of ease, complaints about competitors, stories from last Tuesday. This pile is not a persona. It is raw material.

Synthesis is the act of moving from individual data points to patterns that hold across multiple people, and then from patterns to representations that are useful as design tools. It is explicitly a compression operation. You are choosing what to keep and what to discard. That choice is where skill lives.

A **persona** is a grounded representation of a user type — a composite built from observed patterns, not invented from assumptions. The word "grounded" is load-bearing. It means every claim in the persona can be traced back to at least two or three actual observations from actual research participants. "She batch-cooks on Sunday" is grounded if three of your five interviewees described a similar behavior pattern. "She values family time" is ungrounded — it is a projection, an assumption, a feel-good attribute that almost no one would ever say they *don't* value.

The test for whether a persona attribute is grounded: *Can you point to the research that produced this?* If you can't, either remove the attribute or flag it as an assumption to test.

### What a persona actually contains

A useful persona contains three categories of information:

**Goals.** What the user is ultimately trying to accomplish — the outcome they want in their life or work. Not the task they perform in your product; the reason they care about the task at all. "Have the week's food handled before Monday so she can be present with her kids at dinner" is a goal. "Click the 'Schedule' button" is not.

**Behaviors.** What the user actually does — including workarounds, existing tools, habits, and patterns observed during research. Behaviors are more honest than stated preferences. What people *say* they do and what they *actually* do often diverge; behaviors come from observation, not self-report.

**Context.** The situation the user is in when they encounter your product. Time pressure, physical environment, device, interruption frequency, other people involved, emotional state. Context is the most commonly omitted category in weak personas, and it is the one most likely to change a design decision.

Demographics — age, job title, city — are almost never the constraint. They are proxies for behaviors and contexts. When you find yourself writing "Sarah, 34, marketing manager," ask: what behavior or context is the age or job title pointing at? Write that instead. Or drop the demographic entirely if it isn't doing any work.

### The stereotype-persona problem

A persona built from assumptions rather than observations is called a **proto-persona**. Proto-personas are not automatically bad — they can be a starting point when you have zero research, a way of making implicit team assumptions explicit so they can be examined. But they must be labeled as assumptions and prioritized for validation.

The danger is when proto-personas get treated as if they were evidence-grounded. This happens constantly. Someone on the team sketched a persona in an afternoon, it went into a slide deck, it got referenced in sprint planning, and six months later it is treated as gospel even though no one ever verified it against a real user.

Stereotype-personas are worse than having no personas at all. They give you false confidence. They let you feel like you did the user-research work without actually doing it. A demographic caricature ("Busy Brenda, 34, loves coffee, wants everything fast") actively blocks you from seeing real user complexity, because it fills the slot in your head where an actual human being should be.

The tell: if your persona would describe almost anyone in a broad demographic group, it is not doing any work. A persona is useful only when it *excludes* things — when you can say "this persona would *not* want X" and have that exclusion actually constrain a decision.

### How many personas

The right number of personas is the number of genuinely distinct user types whose needs are in meaningful tension with each other. In practice, this is usually two to four for most products.

The failure mode is persona proliferation: twelve personas covering every possible edge case. When you have twelve personas, you have twelve excuses to not constrain anything. Features get built "for persona seven" that no one ever validates, and the persona list becomes a buffet that every stakeholder raids to justify their favorite idea.

The other failure mode is a single persona so broad it fits everyone — which again constrains nothing.

If two personas would make the same decision in every scenario you can think of, they are the same persona. Merge them.

### Personas constrain decisions — or they're decorative

The moment a persona earns its place is when it causes a design decision to go differently than it would have otherwise. "We were going to add an advanced filter panel, but our primary persona is on a time-pressured task and won't stop to configure filters — so we pre-set the most common filter and move the advanced controls to a secondary screen." That's a persona doing work.

If you finish a design sprint and realize you never consulted the persona, the persona failed — either because it was too vague to consult, or because it wasn't integrated into how decisions get made.

### Jobs-to-be-done: the job that exists independent of your product

The jobs-to-be-done framework starts from a different angle than personas. A persona describes who the user is. JTBD describes what the user is trying to accomplish, framed as a *job* they need done — a job that exists independent of any solution.

The classic framing: people don't want a drill, they want a hole. More precisely, they want a picture on the wall, which means they want people who come to their home to feel like the space reflects who they are. The drill is a solution to a job that long preceded the drill and will outlast it.

The power of this framing is that it keeps you from anchoring to your current solution. If you define the job as "use our app to schedule an appointment," you will optimize the scheduling flow. If you define the job as "make sure a qualified provider is available to treat this patient without a gap in care," you will ask much bigger and more useful questions — including whether a scheduling flow is even the right intervention, and what happens when a provider gets sick unexpectedly.

### The job story shape

The canonical job story takes this form:

> **When** [triggering situation], **I want to** [motivation / capability], **so I can** [expected outcome].

Each clause is doing specific work.

**When [triggering situation]** — this is the context that makes the job relevant. It should describe a real, observable circumstance, not a vague timeframe. "When I'm planning next week's patient schedule" is a triggering situation. "When I use the scheduling module" is circular (it references the solution). "When I'm at work" is too vague to constrain anything.

**I want to [motivation / capability]** — this is what the user needs to be able to do or know. It should describe the capability they need, not the feature they want. "I want to see which providers have availability in the next 48 hours" is a motivation. "I want a filter button" is a solution smuggled in as a motivation.

**So I can [expected outcome]** — this is the goal the job is in service of. It should be one level above the immediate task — the reason the task matters. "So I can fill the opening before it disrupts the week's schedule" is an outcome. "So I can finish the scheduling task" is circular.

When all three clauses are filled with concrete, solution-free language, the job story becomes a test that any proposed feature can be evaluated against. Does this feature make it easier to accomplish the motivation in the given situation, in pursuit of the stated outcome? If yes, it is relevant. If no, you need to justify why you are building it.

```json
{
  "trigger": "A provider calls in sick less than 2 hours before a shift",
  "motivation": "find and notify a qualified replacement fast",
  "outcome": "keep the schedule covered without a gap in care",
  "sourceInterviews": ["P2", "P4", "P7"]
}
```
*A job story recorded as data — the three clauses map directly onto fields a team can track and cite.*

### JTBD keeps you honest about objective versus requested feature

This connects directly to rungs two and three. When a user says "I need a better search," they are giving you a feature request. The job-story discipline asks: what is the triggering situation that makes search relevant to them? What are they trying to accomplish? What outcome matters?

You might discover that the search request is actually a symptom of a navigation failure — users can't find things, so they reach for search as a workaround. The real job is "locate the patient record I need without interrupting my train of thought." Better search might solve that job. Better navigation might solve it more cheaply. A recently-viewed list might solve it best of all. You would never see those alternatives if you took the feature request at face value.

This is why job stories, written from observation rather than from the product backlog, are a discipline against premature solution-locking.

### Synthesizing patterns versus serving the loudest voice

One of the most important and least discussed skills in synthesis is resisting the loudest voice in your dataset.

After interviews, certain users linger in memory more vividly than others — the passionate advocate who had a detailed opinion about every feature, the frustrated user who cried during the session, the executive who demanded a specific workflow. These voices feel like important signals because they are emotionally salient.

But salience is not the same as representativeness. If one user out of eight described an advanced power-user workflow, that is a data point worth noting. It is not a mandate to build a power-user interface. The synthesis task is to notice the pattern across the full set of observations, and to be honest when a compelling data point is an outlier rather than a signal.

The defense of a segment is the other side of this: when you decide which user types to design for, you should be able to state a reason based on evidence. "We're designing primarily for the admin users who schedule in batch because they are the ones whose errors propagate downstream and whose efficiency is most constrained by the current interface" is a defensible segment choice. "We're designing for power users because the CEO mentioned them in a meeting" is not.

A one-sentence segment defense sounds like: "We are prioritizing [segment] because our research shows [observed behavior or pain] that [affects / has magnitude / can be improved by design]."

### The spectrum from data-grounded to invented

Persona quality sits on a spectrum.

At the grounded end: personas built from direct observation across multiple representative users, with specific behavioral attributes that trace to specific research sessions, validated by showing the draft back to participants or colleagues who observed the same sessions.

In the middle: proto-personas built from team assumptions, explicitly labeled as such, used as a starting point for research rather than a substitute for it.

At the invented end: demographic archetypes with no research basis, often built by copying a template and filling in plausible-sounding attributes, presented as if they represent real users.

Most teams' personas sit in the bottom half of that spectrum, because building grounded personas takes time that most schedules don't protect. The pragmatic move is to be explicit about where your personas fall on the spectrum, and to treat invented personas as hypotheses — items on the research backlog — rather than as facts about your users.

---

## The workflow (copy this)

**Step 1 — Gather and externalize raw findings.**
Before you try to synthesize, get everything out of your head and into a form you can move around. Transcripts, notes, recordings, sketches from observation — all of it. Write individual observations on sticky notes (physical or digital), one observation per note. Resist categorizing at this stage. You want volume before you want structure.

**Step 2 — Cluster by pattern, not by person.**
Start moving notes toward each other when they describe the same behavior, pain, goal, or workaround — regardless of which user produced them. You are looking for patterns that hold across multiple people. A cluster that only one person contributed to is a candidate for setting aside, or for flagging as an interesting outlier to investigate further.

Name each cluster with a descriptive phrase that captures the behavior or need, not the demographic. "Batches work to avoid context-switching" is a good cluster name. "Power users" is not — it's a label, not a description.

**Step 3 — Identify distinct user types.**
Look at your clusters and ask: do these clusters group naturally into two or three distinct profiles — people whose goals and contexts are genuinely different from each other? If two clusters would lead to the same design decision, they belong to the same user type. If a cluster would lead to a *different* decision, it signals a distinct user type worth representing.

Name each type descriptively: "the batch-scheduling admin" or "the provider covering a gap on short notice" rather than "User A" or "Busy Professional."

**Step 4 — Draft the persona.**
For each user type you're representing, write a persona using the three-category structure: goals, behaviors, context. Keep it to one page. Every attribute should be traceable to at least two research observations. Where you're uncertain, note the uncertainty explicitly rather than papering over it with confident-sounding prose.

Include a name and enough humanizing detail to make the persona feel like a real person — but don't let the humanizing detail crowd out the behavioral specifics. A face and a name help the team remember the persona; the behavioral attributes are what make it useful.

**Step 5 — Write job stories.**
For each persona, identify two to four situations where your product is relevant to their goals. For each situation, draft a job story in the canonical shape: *When [triggering situation], I want to [motivation], so I can [outcome].*

Read each job story back and check: (a) Is the triggering situation observable in the real world? (b) Does the motivation describe a capability, not a feature? (c) Does the outcome describe a consequence one level above the immediate task? Revise until all three pass.

**Step 6 — Pressure-test each artifact against decisions.**
For each persona, list two or three actual design decisions your team is facing. Ask: does this persona give you an answer, or at least narrow the options? If it doesn't, the persona is too vague. Add specificity.

For each job story, ask: does this story rule out any proposed features? Does it open up alternatives you hadn't considered? If neither, the story isn't doing its job. Revisit the motivation and outcome clauses.

**Step 7 — Write the segment defense.**
For each persona you're keeping, write one sentence explaining why this segment is worth designing for. Be specific: what did the research show about the size, frequency, or downstream impact of their problem? For segments you're explicitly *not* designing for, write a sentence explaining that choice too. "We are not building for the occasional one-time user because their usage pattern doesn't justify the complexity cost" is a valid segment defense.

---

## Produce the artifact

```
## Persona: [Descriptive Name]

### Who this represents
[1-2 sentences describing the user type in behavioral terms — 
not demographics, but the pattern of behavior that makes this 
person distinct. Traceable to at least 2-3 research participants.]

### Goals
- [Ultimate outcome they want — not a product task, but a life/work objective]
- [Secondary goal or constraint that shapes how they pursue the primary goal]

### Behaviors (observed)
- [Specific thing they do, including workarounds and tools they use]
- [Specific thing they do — frequency, trigger, or context matters here]
- [Specific thing they avoid or struggle with]

### Context
- When / how often this person encounters the product:
- Device / environment:
- Time pressure / interruption level:
- Other people involved:

### What would make this person's day
[One sentence describing a moment of success that this persona 
would recognize and care about — written in their voice, not product-speak.]

### What would make this person abandon the product
[One sentence describing the specific friction or failure mode 
that would cause this person to stop using it or route around it.]

### Research grounding
[1-2 sentences noting which observations / sessions produced 
this composite, and what (if anything) was assumed rather than observed.]

---

## Job Story 1

**When** [specific triggering situation — observable, not circular],
**I want to** [motivation / capability — no solution baked in],
**so I can** [outcome — one level above the immediate task].

### Does this story constrain a decision?
[Yes/no and one sentence on which decision it constrains or opens up.]

---

## Job Story 2

**When** [specific triggering situation],
**I want to** [motivation],
**so I can** [outcome].

### Does this story constrain a decision?
[Yes/no and one sentence.]

---

## Segment Defense

We are prioritizing [segment name] because [research evidence: 
observed behavior, frequency, downstream impact, or pain magnitude].

[Optional: We are explicitly not designing for [other segment] 
because [reason based on evidence or strategic scope].]
```

---

## Pitfalls

**Pitfall 1: The demographic stereotype persona**
The tell: your persona's name, age, and job title are doing more work than the behavioral attributes. Someone reading it would say "oh, this is just a typical millennial professional" rather than "this is someone who does X in situation Y."
Fix: Strip the demographics and ask if the persona still constrains decisions. If it does, the demographics were decorative. If it collapses, you've revealed that you were relying on stereotypes rather than observations. Go back to the raw research and look for actual behavioral patterns.

**Pitfall 2: The persona that doesn't constrain anything**
The tell: you finish a design discussion and nobody said "but our persona wouldn't do that." The persona existed but played no role. Alternatively: every proposed feature is "for the persona," regardless of how different those features are.
Fix: Run the persona through at least two competing design options. If it doesn't tip the balance either way, it's too vague. Add behavioral specificity — particularly around context (time pressure, interruption, device) and avoidance (what they won't tolerate).

**Pitfall 3: Too many personas**
The tell: you have seven personas and the team references them selectively, picking whichever one supports the decision someone already wanted to make.
Fix: Challenge every persona with the "genuinely distinct" test: would this persona and persona X make a *different* decision in at least three scenarios you can name? If not, merge them. Most products need two to four. More than four is usually a sign that you haven't finished synthesizing.

**Pitfall 4: Inventing instead of observing**
The tell: you can't point to a specific research session or observation for a specific persona attribute. It "just seems true" or "we all agreed."
Fix: Either conduct the research to verify the attribute, label it explicitly as an assumption in the persona document, or remove it. A persona with three grounded attributes is more useful than a persona with twelve invented ones. Being honest about gaps is more valuable than papering over them.

**Pitfall 5: Job stories that smuggle in a solution**
The tell: the "I want to" clause describes a feature or interface element rather than a capability. "I want to use the advanced filter panel" or "I want to see a dropdown with all the options" are features, not motivations.
Fix: Apply the "five whys" to the motivation clause. Keep asking why until you get to the underlying capability the user actually needs. Usually the real motivation is one or two levels above the solution-shaped phrase you started with.

**Pitfall 6: Designing for the loudest user**
The tell: a feature that traces back to one very vocal research participant, an executive's anecdote, or a memorable support ticket — rather than to a pattern across multiple users.
Fix: Before committing to a design direction driven by a single data point, explicitly ask: "How many of our research participants described this situation?" If the answer is one, treat it as a signal to investigate further, not a mandate to build. Loudness is not representativeness.

---

## Terms used

- **Persona** — A composite, grounded representation of a user type, built from patterns observed across multiple research participants. Contains goals, behaviors, and context. Useful only when it constrains design decisions.

- **Proto-persona** — A persona built from team assumptions rather than direct user research. Not inherently wrong, but must be labeled as an assumption and treated as a hypothesis to validate.

- **Jobs-to-be-done (JTBD)** — A framework that describes what users are trying to accomplish — the "job" they need done — independent of any particular product or solution. The job exists before your product and will exist after it.

- **Job story** — The canonical JTBD artifact, shaped as: *When [situation], I want to [motivation], so I can [outcome]*. Forces the team to name the triggering context, the underlying motivation, and the desired outcome without baking in a solution.

- **Synthesis** — The process of moving from individual research observations to patterns, and from patterns to durable design representations like personas and job stories. A compression operation that requires judgment about what to keep and what to discard.

- **Segment** — A group of users whose needs, behaviors, or contexts are similar enough to be addressed together. Choosing which segments to design for is a strategic decision that should be grounded in research evidence.

- **User research** — The practice of gathering direct evidence about users — their goals, behaviors, contexts, and mental models — through observation, interviews, usability testing, and other structured methods. The raw material that grounds personas and job stories.

- **Finding** — A specific, observable fact derived from user research: something a participant did, said, or revealed. The atomic unit of synthesis, distinct from interpretations or design recommendations.

- **Workaround** — A behavior where a user adapts their process to compensate for a product's failure to support their actual need. A reliable signal that a job is being done badly.

- **Mental model** — The user's internal representation of how a system works, built from prior experience and analogy. A persona's mental model shapes what they expect the product to do before they interact with it.

---

## Going deeper

**Read:** Clayton Christensen's framing of the jobs-to-be-done idea — particularly the milkshake example, which illustrates how the same product can be "hired" for completely different jobs by different users in different contexts. Indi Young's work on mental models and empathy maps expands the persona concept into richer behavioral portraits. Alan Cooper's original arguments for persona-driven design, in *The Inmates Are Running the Asylum*, are still useful for understanding why personas emerged as a tool against feature-driven development.

**Practice:** Take the raw notes from a usability test or interview set you've already run (even from a personal project) and try the cluster-to-persona workflow without looking at any templates first. Notice where you feel the urge to add demographic flavor rather than behavioral specificity. That urge is the reflex to fight.

Write a job story for a product you use daily — not for your users, but for yourself. Then ask: does the current product actually complete that job, or does it solve a related but shallower problem? The gap between the job and the implemented feature is almost always instructive.

**Bridge to Rung 6:** You now have grounded representations of who your users are and what they're trying to accomplish. The natural next question is: how do those users actually move through your product to do those jobs? That is the domain of user flows and journey maps — the tools that let you trace a person's path from the triggering situation all the way to the outcome, including every branch, every error state, and every moment where momentum dies. The persona and job story become the starting point: you are mapping how *this person*, in *this situation*, gets from the trigger to the outcome — and where the current design breaks that path.
