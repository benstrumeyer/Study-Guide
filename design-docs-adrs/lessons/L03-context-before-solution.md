# L03 — Context Before Solution

> **The half everyone skips is the half that makes the doc worth reading twelve months later**: write the problem as the pain it causes, name who feels it, catalog the forces acting on the decision, and describe the world as it is today — before you let yourself reach for a solution.

**Tier:** Novice  ·  **Lesson handle:** A context section — problem as pain-and-who, forces and constraints, current state — that a colleague can read independently and propose a reasonable solution from.

---

## Intuition

Picture a film editor who drops you into scene three without any establishing shot. You don't know the city, the era, the characters' relationship, or what they want from each other. The dialogue plays, the actors are good, and yet you feel nothing — because you have no ground beneath your feet. You're watching events without stakes. The editor knew all of that backstory while cutting, so they didn't notice it was missing. To them, the context was obvious. To you, it's not there at all.

That is exactly what happens when an engineer writes a design doc while already holding the solution in their head. The context section becomes a few obligatory sentences, rushed through so the writer can get to the part they find interesting: the architecture diagram, the schema, the API surface. The writer knows the backstory, so they don't notice it's thin. The reviewer — who wasn't in the three hallway conversations that led here — reads the doc and feels like they've been dropped into scene three. They can follow the sentences, but they can't feel the stakes. They can't push back usefully, because they don't know what world this decision is trying to answer.

The worst part: the writer isn't wrong or lazy. They genuinely believe the context is there, because in their head it is. The omission is invisible to the person most responsible for fixing it.

Good context is an establishing shot. It slows the doc down at the front so the reader can get their bearings: here is the world, here is the pain, here is who is hurting, here are the constraints we can't move, here is where we are standing right now. Once the reader has that ground underfoot, everything that follows — the options, the tradeoffs, the eventual decision — lands with weight. Without it, everything is floating.

---

## What's actually happening

### The writer's curse

When you've lived with a problem long enough to be designing a solution, you've absorbed enormous amounts of context that you no longer consciously carry. You know that the current system was written before the company crossed a thousand users, that the original database schema predates the multi-tenant pivot, that the team tried a queue-based approach two years ago and it collapsed under the specific way customers burst traffic on Monday mornings. That knowledge shapes every choice you're about to propose. But it lives in your head, not in the document.

This is sometimes called the curse of knowledge: once you know something, it becomes nearly impossible to remember what it was like not to know it. When you write "the current approach doesn't scale," you are compressing weeks of observation, a production incident, a performance profile, and a conversation with customer success into seven words. To you, those seven words feel full. To a reader who joined three months ago, or who will join three months from now, they are empty.

The future reader and the absent reviewer are not you. They need what you've stopped noticing.

### What context actually contains

A complete context section has three distinct pieces. Most writers include fragments of all three; few include all three cleanly. Naming the pieces makes it easier to check whether you have them.

**Piece one: the problem as pain-and-who.** This is the answer to "what is wrong, and who is being hurt by it?" It is not the same as "what are we missing?" Stating a problem as an absence of a solution — "we don't have a cache," "we lack a notification system," "there's no rate-limiting layer" — forecloses alternatives before they've been considered. It is the single most common and most damaging form of bad context writing, and it gets its own section below. The honest version names a symptom and attaches a person: "API reads time out under peak load, and roughly a third of checkout attempts fail on Friday evenings." The who can be a user ("customers see errors"), a business function ("customer success spends three hours a week manually retrying failed exports"), or an internal team ("the on-call engineer is paged twice a week at 2 a.m. for a problem that resolves itself by morning"). Whoever is hurting, name them.

**Piece two: the forces.** Forces are everything acting on the decision from outside the decision itself. They include hard requirements ("we must stay within the existing cloud vendor contract"), hard constraints ("we cannot migrate the production database during business hours"), deadlines ("the compliance audit is in six weeks"), existing systems ("any new service must speak the authentication protocol the gateway already uses"), and team reality ("we have one person who has written Rust in production; everyone else has not"). Forces are different from preferences — preferences are things the team cares about but could trade away if the tradeoffs were good enough. Forces are things that are genuinely non-negotiable, at least for this decision window. Conflating preferences with forces is a common mistake that narrows the option space unnecessarily (more on this in Pitfall 3).

**Piece three: current state.** This is a plain description of the world as it is today, before the proposed change. It answers: what system, process, or approach is handling this problem right now? What is it doing well enough, and where exactly does it break? If the honest answer is "nothing handles this today and that's the gap," say that. Current state is not an indictment of the past; it is orientation for the future reader who can't know the system's history from memory. A good current-state section is the difference between a doc that ages and a doc that rots. A year from now, when someone tries to understand why you made this decision, current state is the only section of the document that tells them what world you were navigating. If it's missing, the logic of the decision becomes opaque.

### The cardinal sin: solution-smuggling

Solution-smuggling is when the problem statement contains the solution hidden inside it, disguised as a description of a gap.

"The problem is we don't have a message queue."
"The problem is the database is not replicated."
"The problem is there's no caching layer."
"The problem is we're not using a CDN."

Each of these looks like a problem statement. None of them is. They are all solution statements with the word "not" stuck in front. The actual problems they are pointing at — response latency, read scalability, hot-path load, geographic performance — have multiple possible solutions. A message queue is one option. Adding read replicas is one option. A CDN is one option. By writing the problem as an absent solution, you've cut off every alternative before the document even reaches the options section.

The damage is real. Reviewers who read a solution-smuggled problem statement often spend their review energy evaluating whether the named solution is the right one, rather than questioning whether the problem is correctly understood. The decision process becomes narrower than it should be, and the review misses the level where it could add the most value.

The fix is not complicated. Ask yourself: "If I delete the technology from this sentence, what pain remains?" That pain is the problem. "Reads time out under peak load" names a pain without smuggling a solution. "API calls that touch user data are slow enough that mobile clients time out, and about fifteen percent of session-startup requests fail on weekday mornings" is even better — it has a rate, a context, and a who. A reader holding only that sentence has genuine freedom to propose caching, connection pooling, a denormalized read model, a queue, an architecture change, or a half-dozen other things. That freedom is what makes the review valuable.

```mermaid
flowchart TD
    A["Problem statement"] --> B["Delete the technology<br/>from the sentence"]
    B --> C{"Does pain remain?"}
    C -->|"No, sentence collapses"| D["Solution-smuggled<br/>rewrite around the pain"]
    C -->|"Yes, pain still stands"| E["Genuine problem statement<br/>options stay open"]
```
*Deleting the named technology is the test for whether a "problem" is actually a solution in disguise.*

### The independent-arrival test

Here is the most useful test for a context section: hand it to a colleague who was not in the conversations that led here, and ask them to stop reading after the context section. Before they see any options or proposed solutions, ask: "Based on what you've read, what approaches would you consider?"

If they can form a genuine opinion — even a rough one — your context section is doing its job. If they say "I don't know, I'd need to understand the system better," ask yourself what they would need to know and whether it's in the section. If they immediately name the same approach you're proposing, you may have solution-smuggled. Their arrival at your answer without being pushed there is fine; their feeling that they had no other choice is a warning sign.

The independent-arrival test is not a real gate you have to literally pass every doc through. It is a mental model for writing. Ask yourself, while writing: "Could a smart person read this and form their own opinion about what to do?" If no, your context section needs more. If yes, proceed.

```mermaid
flowchart TD
    A["Colleague reads only<br/>the context section"] --> B{"Can they form<br/>a genuine opinion?"}
    B -->|"No, need more info"| C["Context is thin,<br/>add what's missing"]
    B -->|"Yes, they name your answer<br/>and feel it was the only choice"| D["Possible solution-smuggling,<br/>check the problem statement"]
    B -->|"Yes, they reach a reasonable,<br/>independent view"| E["Context section<br/>is doing its job"]
```
*The test isn't whether they agree with you — it's whether they could have arrived somewhere on their own.*

### Requirements, constraints, and preferences — briefly

Forces come in different flavors, and treating them the same narrows your option space unnecessarily. Three categories matter here, and Rung 4 expands on them when you're evaluating options.

A **hard constraint** is something you genuinely cannot change within the scope of this decision. The compliance regulation exists. The existing API contract is locked because other teams depend on it. The launch date was set by leadership and changing it requires escalation beyond this doc's scope. Hard constraints should be stated as such, with a brief note on why they are non-movable. If you can't say why, the constraint might actually be a preference in disguise.

A **requirement** is something the solution must satisfy for the problem to be solved. It is derived from the pain: if reads are timing out, a requirement is that the solution must reduce read latency below the timeout threshold. Requirements are verifiable — you can, in principle, check whether a solution meets them. They are different from constraints because they describe the success condition, not the boundaries.

A **preference** is something the team cares about but could trade away for other benefits. Using a language the whole team knows is a strong preference, but if the only available solution uses an unfamiliar one, the preference can yield. Staying on the existing infrastructure is often a preference. Keeping the blast radius small is usually a preference, not a constraint, unless there is a specific reason it cannot be violated.

Distinguishing these matters because hard constraints close options and preferences should not. When you list forces in the context section, try to label them honestly. You don't need elaborate tagging — a phrase like "hard constraint: cannot change" or "strong preference but not binding" is enough. It signals to reviewers which things they should take as given and which things are negotiable.

### Non-goals

One underrated element of a strong context section is the non-goal list. Non-goals state explicitly what this decision is *not* trying to solve. They are not failures or limitations — they are scope declarations. "This decision addresses read latency for the session-startup path; it does not address write performance or background job throughput" is a gift to the reviewer. It prevents scope creep in the review comments, it prevents the author from feeling obligated to solve every related problem at once, and it signals that the author has thought about where the problem ends.

Non-goals also serve the twelve-month reader. A year from now, when someone is trying to understand whether this decision applies to a new problem they are facing, a clear non-goal list tells them where the original decision's reach ended. Without it, they have to guess.

---

## The workflow (copy this)

1. **Name the pain first, before anything else.** Write one to three sentences describing what is going wrong in the world right now, phrased as a symptom rather than an absent solution. If you find yourself writing "we lack X" or "there is no Y," stop and rewrite: "who is hurting, and how are they hurting?"

2. **Attach the pain to a person or function.** Your problem statement should answer: who experiences this? A user, a team, an on-call rotation, a business process? If the pain is abstract ("system performance degrades"), make it concrete ("checkout conversions drop by measurable amounts on Friday evenings when traffic spikes"). Pain without a face is easy to deprioritize.

3. **Write current state as a neutral tour.** Describe the existing system, process, or absence of one. Be honest about what works, not just what doesn't — it helps calibrate how big a change is needed. A reader who has never touched the system should be able to orient themselves from this description.

4. **List forces, labeled by type.** Work through: what hard constraints are non-negotiable here? What requirements does any solution have to satisfy? What are strong preferences versus genuine constraints? Be honest about the distinction. If you're unsure whether something is a constraint or a preference, write it as a preference — it's easier to upgrade a preference to a constraint in review than to discover mid-implementation that a "constraint" was actually negotiable.

5. **Write non-goals.** What related problems is this doc explicitly not addressing? Two to four bullet points is usually enough. If you catch yourself wanting to solve everything, pick the most adjacent and declare it out of scope.

6. **Stop. Do not write the options section yet.** Hand the context section to someone who was not in the conversations. Ask them to tell you what approaches they would consider. Listen without steering. If they reach a reasonable answer on their own, the context is working. If they ask questions, those questions are missing context — add it. If they reach only your answer and feel like they had no choice, look for solution-smuggling.

7. **Revise based on the feedback.** This is the most valuable loop in writing a design doc. It costs five minutes and saves hours of confused review later.

---

## Produce the artifact

Below is a context-section template. Fill it in and stop — do not write the options section until the context section passes the independent-arrival test. The bracketed notes are prompts; remove them in your actual document.

```markdown
## Context

### Problem

[State the pain in plain language. Who is experiencing it, how often, and under what conditions?
Do NOT name a technology or system that is absent. Name what is breaking or missing in the
user or operational experience.]

Example: "API calls on the session-startup path time out at a rate of roughly 15% under
weekday peak load. Mobile clients surface this as a failed login; users retry manually or
abandon the session. Customer success receives three to five tickets per week from users
who believe their accounts are locked."

### Who is affected

[Name the humans, teams, or business functions that feel this pain directly. Include scale
if you have it ("affects all users who authenticate during business hours").]

### Forces

**Hard constraints** — cannot change within this decision:
- [List each. Note why it is non-negotiable.]

**Requirements** — any solution must satisfy:
- [What does success look like? State verifiably where possible.]

**Strong preferences** — care about but could trade away:
- [List preferences honestly. Do not label them as constraints.]

**Context about existing systems or team**:
- [What does any proposed solution have to interoperate with?]
- [What skills or knowledge does the team currently have or lack?]
- [What timelines or deadlines are in play?]

### Current state

[Describe what is handling this problem today — a system, a process, manual effort, or
nothing. What does it do adequately? Where exactly does it fail? If there is no current
solution, say so and describe what happens in that absence.]

### Non-goals

This decision does not address:
- [Related problem explicitly out of scope]
- [Adjacent concern that is real but belongs in a different doc]
```

---

## Pitfalls

**Pitfall 1: Solution-smuggling**
The tell: your problem statement contains the word "lack," "missing," "no," or "without" followed by a technology or architecture ("the problem is we lack caching," "the problem is there is no event bus"). The solution has been embedded in the framing, closing off alternatives before they're considered.
Fix: delete the technology from the sentence. What pain remains? Name that. "Reads are slow under load" is a problem. "We lack Redis" is a solution dressed up as a problem.

**Pitfall 2: Assuming shared context that won't survive turnover**
The tell: phrases like "as everyone knows," "given our existing setup," or "obviously the legacy system." You are writing for the reader who will open this document in eighteen months, who was not in those meetings, and who cannot ask you what you meant.
Fix: write the context section as if for a smart new hire on their first week. Everything that shapes the decision goes on the page. If it feels too basic, put it in a footnote or a "background" subsection — but put it somewhere.

**Pitfall 3: Listing preferences as hard constraints**
The tell: a forces list where every item is framed as non-negotiable, but when you push on them in a conversation they turn out to be defaults or preferences. "Must use the existing database" is often a preference, not a constraint. "Must not require a new vendor relationship" is often a preference.
Fix: for each item you call a constraint, ask: "What would happen if a solution violated this? Is there genuinely no path through?" If there is a path — even a costly one — it is a preference. Label it honestly. It gives reviewers room to propose options you hadn't considered.

```mermaid
flowchart TD
    A["Item on your forces list"] --> B{"What happens if a solution<br/>violates this?"}
    B -->|"No path through, at all"| C["Hard constraint,<br/>state why it's non-movable"]
    B -->|"A path exists, even if costly"| D["Preference,<br/>label it honestly"]
```
*If you can't say why a "constraint" can't be violated, it's probably a preference wearing a disguise.*

**Pitfall 4: Omitting current state**
The tell: the context section explains the problem but doesn't describe the current system or process. The doc goes straight from "here's the pain" to "here are the options."
Fix: write a current-state paragraph even when the current state is "nothing." "Today there is no solution for this; the failure mode is X" is useful context. It tells reviewers the baseline they are comparing options against, and it tells the twelve-month reader what world the decision was made in.

**Pitfall 5: Vague pain with no measurement or frequency**
The tell: "performance is bad," "it's too slow," "users are unhappy," "reliability is poor." These are directionally true but too vague to act on or review against.
Fix: attach a rate, a threshold, a frequency, or a user report count — anything that gives the pain a shape. You don't need a precise benchmark. "Roughly once a week, the job queue backs up and stays backed up for hours" is much more useful than "the queue has reliability issues." Qualitative is fine; zero is not.

**Pitfall 6: A context section so long it buries the lede**
The tell: the context section runs to five hundred words of system history and background before it states the actual problem. By the time the reader reaches the forces, they've lost the thread.
Fix: problem-and-who first, always. Background and current state can follow; they exist to support the problem statement, not to precede it. If there is important history, consider a "Background" subsection that comes after the problem is clearly stated.

---

## Terms used

- **Context**: the section of a design doc or ADR that establishes the world in which the decision is being made — the problem, the forces, and the current state — before any options or solutions are introduced.

- **Forces**: the full set of pressures acting on the decision from outside: requirements, hard constraints, deadlines, existing system dependencies, team capabilities, and business realities. Forces are what the decision has to answer to.

- **Hard constraint**: a condition that any solution must satisfy and that cannot be changed within the scope of this decision. Examples: a regulatory requirement, a locked API contract, a non-negotiable deadline. Should be clearly distinguished from preferences.

- **Preference**: something the team cares about and would like a solution to honor, but that could be traded away if the tradeoffs were strong enough. Often mislabeled as a constraint. Honest labeling keeps the option space open.

- **Current state**: a description of how the problem is being handled today — by a system, a process, manual work, or not at all. Establishes the baseline that proposed solutions will change.

- **Non-goal**: an explicit declaration that a particular related problem is out of scope for this decision. Non-goals prevent scope creep in review and clarify the decision's reach for future readers.

- **Solution-smuggling**: embedding a specific solution inside the problem statement, usually by framing the problem as the absence of that solution ("the problem is we don't have X"). The cardinal sin of context writing — it forecloses alternatives before they are listed.

- **Independent-arrival test**: a quality check in which a reader encounters only the context section, stops before reading the options or decision, and is asked what approaches they would consider. If they can form a genuine opinion, the context is adequate. If they feel forced to one answer, solution-smuggling may be present.

---

## Going deeper

**Read:** Once your context section is honest and complete, the natural next question is: what do you do with it? Rung 4 — *Options, Honestly Weighed* — takes the open problem space you just established and populates it with real choices. The central discipline of Rung 4 is giving reviewers a genuine menu: at least three options including the do-nothing baseline, each steelmanned with its genuine best case, and each honest about its costs. The context section you just wrote is what makes that honest weighing possible. Without a clean problem statement, every option gets evaluated against a phantom — the solution that was smuggled into the framing — rather than against the actual pain.

**Practice:** Take a recent doc you wrote or reviewed — any doc, a technical proposal, a project brief, a design review. Find the context section or its equivalent. Apply the independent-arrival test to yourself: if you strip away everything after the problem framing, does a reader have enough to propose a solution? Count how many forces are listed. Check whether any of them are preferences masquerading as constraints. Look for the words "lack," "missing," and "no" in the problem statement — are any of them smuggling a solution?

**Bridge to Rung 4:** With a context section that passes the independent-arrival test, you have done something unusual and valuable: you have stated an open problem. Rung 4 is about honoring that openness by filling the option space honestly — not reaching immediately for the solution you had in mind before you started writing, but giving the problem a fair hearing against at least two or three genuine alternatives. The discipline is the same as it is here: don't let the conclusion arrive early.
