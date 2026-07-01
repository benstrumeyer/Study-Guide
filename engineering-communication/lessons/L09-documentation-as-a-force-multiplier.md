# L09 — Documentation as a Force Multiplier

> **Communication as infrastructure**: the right durable artifacts answer a question a thousand times, onboard every future hire, and resolve a 3am incident for someone who has never met you.

**Tier:** Expert  ·  **Lesson handle:** A documentation audit of your team's space flagging the three documents worth keeping alive (each with an owner and a freshness cadence), the stale docs to archive or delete, and the one missing document whose absence costs the team the most repeated effort.

---

## Intuition

Think about roads and water pipes.

A city doesn't build a new road every time someone needs to travel from the harbor to the market. It builds the road once, paves it, names it, maintains it — and then a thousand journeys happen on that road without anyone having to re-survey the route. The road is invisible to most of the people using it. They only notice it when it doesn't exist yet: when they're hacking through undergrowth, asking locals for directions, backtracking, losing time. They notice the *absence* of infrastructure far more keenly than its presence.

Documentation is roads and pipes for knowledge.

A good runbook, written once on a Tuesday afternoon when the incident was still fresh, will guide some engineer through a crisis at 3am on a Saturday three years later — an engineer who was in college when you wrote it, who has never heard the name of the service's original author, who has no context whatsoever except what the document supplies. They'll follow the steps, restore the service, and go back to sleep. They will never know your name. They will never know the document was hard to write. They'll just notice that the road was there.

This is what *force multiplier* means in the context of documentation. Not additive leverage — "I wrote this down so I don't have to repeat myself five times this week" — but multiplicative leverage that compounds across time, across team turnover, across reorgs that scatter your original collaborators to four different orgs. One good document answers a question a thousand times. It answers questions before the asker even knows to ask them. It answers questions from people who haven't joined the company yet.

The trap that prevents most engineers from building this kind of leverage is a subtle one: they conflate *documenting everything* with *building useful documentation*. The instinct — born from painful experience of discovering there was no doc — is to write everything down. Every meeting note, every Slack thread, every architecture choice, every runbook candidate, every "quick explainer." The result is a wiki with four hundred pages, half of them outdated, a quarter of them never finished, all of them returned in a search query when you're desperate and in a hurry, and none of them reliably correct.

The real discipline is curation. The roads worth building and maintaining. The pipes worth keeping clear. The small, accurate, findable set that you actually trust — versus the sprawling one that you secretly don't.

This lesson is about how to develop that discipline.

---

## What's actually happening

### The compounding-leverage case

Every time you answer the same question verbally — in a Slack DM, in a meeting, in an onboarding call — you're paying the full cost of the answer but banking none of it. The knowledge evaporates when the conversation ends. The next person who has the question finds no trace that it was ever asked.

Write the answer once, in a durable and findable place, and the economics flip. The marginal cost of each subsequent answer approaches zero. You're building something that appreciates rather than something that depreciates. The hundredth person to onboard doesn't need to find you; the document finds them. The incident responder at 3am doesn't need to call anyone; the runbook is already there.

This is the core argument for documentation as infrastructure rather than documentation as housekeeping. It's not about tidiness. It's about leverage. The engineer who writes a clear, accurate, self-contained design record on a Friday afternoon gives an hour. In return, every future reader of that document — everyone who needs to understand why the system is shaped this way, who needs to propose a change, who needs to debug a behavior that seems wrong — saves thirty minutes to two hours. If the document gets read fifty times over three years, the author has given one hour and received back a hundred hours of collective saved time. That ratio only improves with team growth and turnover.

The compounding nature of this matters. In the early years of a system or team, most knowledge lives in the heads of the people who built it. Questions are cheap because the people are present. But teams grow. Engineers leave. Reorgs scatter the original group. The system outlives its creators. Every year that passes increases the gap between the people who built the thing and the people operating it — and every year that good documentation exists, it's silently closing that gap.

### Writing for the future reader

The specific skill that separates useful documentation from documentation-shaped noise is *writing for the reader six months and three reorgs out*.

This reader:

- Has no memory of the context that made a decision feel obvious.
- Does not know the people involved or what their roles were.
- Cannot distinguish between "we did it this way on purpose" and "we did it this way because we ran out of time."
- Cannot ask clarifying questions — at least not easily, and maybe not at all, because the people who could answer may no longer be at the company.
- Is likely acting under time pressure, which means they will not read carefully or charitably; they'll skim for the thing they need.
- May be in a different part of the org, with different vocabulary, coming at the system from a different angle than you did.

Writing for this reader forces genuine self-containment. You can't lean on "everyone knows" context, because six months from now, "everyone" is a different group. You can't omit the reasoning and just record the conclusion, because the conclusion without the reasoning looks arbitrary — and arbitrary constraints get overridden by the next engineer who's in a hurry.

The single most useful habit for writing for the future reader is this: *assume no shared context except what's in the document.* If the document says "we chose Kafka over SQS because of the requirements we discussed in the Q3 planning meeting," it is worthless. The Q3 planning meeting is not accessible. The requirements are not here. What were the requirements? Write them down. What would have gone wrong with SQS? Write that down. What would a future engineer need to know to evaluate whether this decision still makes sense given the current state of the system? Write that down.

This is harder than it sounds, because knowledge is sticky. The people closest to a decision are the least able to see what they're omitting, because what they're omitting feels obvious to them. This is the *curse of knowledge*: once you know something, it's nearly impossible to remember what it was like not to know it. The cure is to write the document, let it sit for a day, and read it as if you had no prior knowledge of the system. Better: ask someone unfamiliar with it to try to use it for its intended purpose. Anywhere they stumble is a gap.

### The genres and what each is for

Not all documentation is the same kind of thing. Each genre serves a different audience, operates at a different altitude, and has a different failure mode.

**Design records (the why-we-chose-this)**

A design record — sometimes called an Architecture Decision Record, or ADR, though the format matters less than the habit — captures the problem, the options considered, the tradeoffs defended, the decision made, and enough context to understand why this decision was right *at this moment in time even if it wouldn't be right forever.* It is not a spec for how to build the thing; it's a record of the reasoning that led to the shape of the thing.

The audience is future engineers who will be tempted to change the thing and need to know what they'd be undoing. The failure mode of missing design records is: the reasoning disappears, a future engineer sees a constraint that looks like an accident, removes it, and re-encounters the problem the original decision was solving. The design record doesn't prevent all revisits — the context may have genuinely changed and a different decision might now be correct — but it forces the revisit to be deliberate rather than accidental.

**Runbooks (how to operate and recover)**

A runbook is a concrete, step-by-step guide for operating a system in a specific scenario: how to deploy, how to roll back, how to respond to a specific class of alert, how to recover from a specific failure mode. The audience is the engineer on-call who may be unfamiliar with this system, under stress, at 3am. The altitude is low: not "what does this system do" but "what do I press right now."

The failure mode of a bad runbook is worse than a missing one in some ways: the engineer follows the outdated steps confidently, makes the situation worse, and loses time discovering they were wrong. Runbooks require the highest freshness cadence of any documentation genre, because they track a live system that changes.

**Onboarding guides (how to start)**

An onboarding guide gets a new team member to productive in the shortest possible time. It is not a system reference; it is a curated path through the information someone needs to go from "I just joined" to "I can do the work." The audience is someone with no history and high motivation. The failure mode is either omitting the steps that veterans perform without thinking (invisible to the writer, blocking to the new person) or including so much information that the new person can't find the actual steps.

Good onboarding docs answer: what do I install, what do I access, what do I read, what is the first real task someone trusts me to do, and who do I ask when I get stuck?

**Decision logs (what we decided)**

A decision log is lighter-weight than a full design record. It captures: this was the question, this was the answer, this was the date, this was who made the call. No lengthy preamble, no option analysis. It is useful for the decisions that don't warrant a full design record but would otherwise be invisible: "we decided not to add caching to this layer," "we decided the team's on-call rotation is two-week blocks," "we decided not to pursue the migration to the new framework before Q3."

Without decision logs, these decisions silently disappear. Six months later, someone proposes the same thing again. Nobody can remember whether it was tried and rejected, or simply never considered. The decision log makes the organization's reasoning history legible.

**Canonical answers (the FAQ)**

Some questions get asked over and over: "What's the difference between X and Y?" "Why doesn't this work in environment Z?" "What's the process for requesting access to P?" These questions often have correct, stable answers — they're just not written anywhere findable. The canonical answer captures the definitive response in one place and makes it findable.

The failure mode is not having one, and instead having the answer scattered across five Slack threads, two different runbooks, and a comment in a pull request from two years ago — each version slightly different, some outdated. The canonical answer replaces the scatter with a single authoritative source.

### Documentation vs. comments vs. the document — altitude and audience

There's a common confusion between three different things:

**Code comments** live at the lowest altitude. Their audience is engineers reading the specific code. Their job is to explain *why* the code does something non-obvious, or to mark a deliberate tradeoff that looks like a mistake. They don't explain the system; they explain the line.

**Inline documentation** (docstrings, API docs, type annotations with descriptions) sits slightly higher. Its audience is engineers using the interface, not reading the internals. Its job is to specify what a function does, what its inputs and outputs are, what its contract is. It doesn't explain why the interface exists or how it fits in the larger system.

**Documents** — design records, runbooks, onboarding guides — sit at the highest altitude. Their audience is anyone who needs to understand the system *as a system*: its purpose, its shape, its history, its operation. They don't replace comments or inline docs; they operate at a completely different level.

The mistake is writing a document at comment altitude — so detailed and so tightly coupled to the current implementation that it's outdated within weeks — or writing comments at document altitude — so vague and contextual that they don't help the engineer reading the actual code at all.

### The curation discipline: don't document everything

This is the counterintuitive part, and it's the part most engineers skip.

The instinct is: the more documentation, the better. Every gap is a failure. Every question that doesn't have a document is a problem to fix. The result is a team that treats every Slack thread as a reason to write a new doc, accumulates a wiki that grows faster than it can be maintained, and ends up with a corpus where you can't trust anything you find because you don't know whether it's current.

The discipline is: **identify the small set that carries load-bearing leverage, keep those alive with real ownership, and let everything else go stale on purpose.**

This means asking, for every document: does this answer a question that is asked repeatedly? Does it enable someone to act without me? Does it prevent a class of mistakes or incidents? Does it compress onboarding meaningfully? If the answer to all of these is "not really," the document probably shouldn't exist — or if it was useful at one point, it should be archived rather than left in the living corpus to mislead future readers.

The goal is a small, accurate, findable corpus that people actually trust — because they've learned that when they find something there, it's reliable. This trust is destroyed the moment someone follows a runbook that hasn't been updated in two years and makes an incident worse. Once trust is gone, people stop using the documentation even when it's accurate, which accelerates its decay.

### Stale-but-trusted is worse than nothing

The most dangerous documentation artifact is the one that looks authoritative and is wrong.

A missing runbook means someone has to page the on-call expert. Painful, but recoverable. An outdated runbook that someone follows confidently means someone takes actions that make the incident worse, potentially for twenty minutes before they realize they've gone off the rails. The gap between "this used to be correct" and "this is currently correct" is invisible from the document's surface — there's no visual indicator that the procedures no longer match the system.

This is why the curation discipline can't just be "write good docs." It has to be "write fewer docs, own them, keep them accurate." Volume and quality are in tension because quality requires effort per document, and that effort is finite.

### Ownership and freshness cadence

Every load-bearing document needs two things: an owner and a review cadence.

An *owner* is a specific named person (not a team, not a role, not "whoever maintains X") who is responsible for keeping the document accurate. Not for knowing everything in it — the owner may need to consult others to update it — but for noticing when it's drifted and for making the updates happen.

Documents without owners rot. It's not a matter of whether; it's a matter of how quickly. Even well-intentioned teams leave documents authorless because assigning ownership feels presumptuous or like extra work. The result is that no one feels responsible, no one updates the document when the system changes, and the document silently drifts from accurate to wrong while continuing to look authoritative.

A *freshness cadence* is a rhythm for reviewing the document, independent of whether anything has obviously changed. The cadence varies by genre:

- Runbooks: every time the system changes in a relevant way, plus a quarterly sweep regardless.
- Onboarding guides: every time a new person onboards (they're the best detector of gaps), plus biannually.
- Design records: rarely, because they're historical records — but a flag should exist to update the "status" field if the decision has been revisited or reversed.
- Canonical answers: whenever the answer might have changed (which is hard to know without a scheduled review), so at minimum annually.

The cadence doesn't need to be elaborate. A calendar reminder, a task in the team's backlog, a note in the document itself: "Owner: [Name]. Last reviewed: [Date]. Next review: [Date]." The machinery matters less than the habit.

### Findability: the leverage multiplier for leverage

A document that answers the right question but can't be found has zero leverage. Zero. It might as well not exist.

Findability has several components, each of which can fail independently:

**Title.** The title of a document is the thing a search query matches against. Titles that are vague ("System Notes") or internal-jargon-heavy ("Kronos DSRP Runbook") fail readers who don't already know the terminology. Titles should describe what the document is for from the perspective of someone who needs it: "How to deploy the payments service" instead of "Payments Service Deployment," because the former matches the shape of a question someone would actually ask.

**Location.** Documents filed in a place that makes sense to their author are often filed in a place no one else would look. Location should follow the reader's mental model, not the author's. If runbooks are scattered across three different team spaces, no one knows where to look. If the canonical answer for a cross-cutting question lives in one team's space, other teams won't find it. Location decisions should be made from the perspective of a person who's looking, not a person who's storing.

**Links.** A document that is linked from the places where people encounter the relevant context — the service's README, the on-call guide, the onboarding checklist — gets read. A document that exists only in a search index gets read only by people who already know they need it and already know what to search for. The link is the road from the point of need to the resource.

**Search index coverage.** In most wiki tools and documentation systems, documents are searchable. But search only works if the document uses the vocabulary the reader will use. A runbook that describes a process using internal jargon that a new engineer doesn't know yet won't be found by that engineer, because they don't know to search for the jargon. Including the common names and synonyms — in the title, the first paragraph, or a "also known as" note — extends findability to readers who don't share your vocabulary.

### Documentation as a guilt-free leverage choice

There is a cultural problem in many engineering teams where documentation is treated as something separate from — and lower in status than — "real work." The unspoken hierarchy: building features is real work. Fixing bugs is real work. Improving performance is real work. Writing documentation is what you do when you've run out of real work, or when someone tells you you have to.

This framing is both inaccurate and actively harmful. It means documentation gets done under duress and at the last minute, by people who feel like they're paying a tax rather than building something useful. It gets written poorly because it's rushed. It gets skipped because there's always something that feels more urgent.

The reframe is this: documentation is a leverage-building activity, and leverage-building is the highest-value use of a senior engineer's time. When you write a good runbook, you're not doing housekeeping. You're reducing the blast radius of the next incident. When you write a good design record, you're not filing paperwork. You're preventing a future engineer from making a costly mistake by undoing a decision they didn't know was deliberate. When you write a good onboarding guide, you're not making a training manual. You're compressing the time it takes your team to integrate new people, which is a direct multiplier on team capacity.

The guilt comes from a failure to account for time. It's easy to see the cost of writing (an hour now) and invisible to see the benefit (thirty hours saved across ten people over two years, distributed in tiny invisible increments). Reframing requires explicitly accounting for the future savings — not precisely, but directionally. This document will be read how many times? By how many people? At how much cost per read if it didn't exist? The math is usually very favorable.

---

## The workflow (copy this)

This workflow produces the documentation audit that is this lesson's artifact. It takes two to four hours of focused work, spread across a week.

**Step 1: Inventory what exists.**

Spend one hour (no more) doing a full pass through your team's documentation space — wiki, Notion, Confluence, internal GitHub repos, wherever your team stores docs. Don't read any of them carefully. Skim titles and last-modified dates. Make a list of every document. Note: what is this for, when was it last updated, who last updated it?

Don't get drawn into reading or updating anything at this stage. You're mapping, not fixing.

**Step 2: Triage into buckets.**

Sort the list into three buckets:

- **Possibly load-bearing**: documents that people could plausibly rely on for action — runbooks, onboarding guides, canonical answers, design records for live systems.
- **Probably historical**: documents that describe something that existed at a point in time — old design records for deprecated systems, notes from old planning cycles, migration guides for migrations that are complete.
- **Unclear**: documents where you can't tell from the title and skim whether they're current or what they're for.

**Step 3: Assess the load-bearing candidates.**

For each document in the "possibly load-bearing" bucket, answer three questions:
- Is it still accurate? (If you can't tell by skimming, flag it for verification by whoever owns the system.)
- Is anyone responsible for keeping it accurate?
- Does it have a review cadence?

This assessment will usually reveal that most "load-bearing" documents have no owner and no cadence. That's the finding. That's the thing you're going to fix.

**Step 4: Identify the three worth keeping alive.**

From the load-bearing candidates, pick the three documents where the leverage is highest: the runbook someone will follow during a production incident, the onboarding doc new engineers use, the canonical answer that stops a recurring Slack question. For each, assign a named owner and a review cadence. Record this explicitly: "Owner: [Name]. Review: [Cadence]."

If a document is genuinely load-bearing but clearly outdated, it needs an immediate update before it goes back on the "trusted" list. Schedule that work.

**Step 5: Archive the dead weight.**

Move the historical documents and the clearly stale ones to an archive location (most wikis have one). Don't delete them — the history has value, and someone may have bookmarked the link — but move them out of the main view and label them "Archived — may be outdated." This reduces the noise in the corpus and makes the remaining documents easier to trust.

For the "unclear" bucket: if you genuinely can't tell whether a document is current or what it's for, that's diagnostic. Either the document is doing such a poor job of scoping itself that it's confusing, or it's been abandoned mid-draft. Both are candidates for archiving.

**Step 6: Identify the one missing high-value document.**

Ask the team: what question do you answer repeatedly in Slack, in one-on-ones, in onboarding calls? What's the thing you find yourself explaining over and over, that doesn't have a document? What's the gap that would save the most time if it were closed?

Usually this surfaces quickly. Teams tend to be aware of their own documentation gaps even if they haven't acted on them. Pick the one that would have the most leverage — the question asked most often, or the one where getting it wrong is most costly — and scope it as a concrete writing task.

**Step 7: Write the missing document.**

Block two hours. Write the missing document. Don't aim for perfection; aim for a first draft that future-you-or-anyone-else can act on. Apply everything in this lesson: write for the reader six months and three reorgs out, supply all context, use the vocabulary the reader will arrive with rather than the vocabulary the author uses internally. Assign yourself as owner, set a review reminder.

---

## Produce the artifact

The artifact for this lesson is a documentation audit in the following format.

```
# Documentation Audit — [Team Name]
Conducted: [Date]
Auditor: [Your Name]

---

## Load-Bearing Documents (Keep Alive)

### 1. [Document Title]
- Location: [Link or path]
- Purpose: [One sentence: what question does this answer, what action does it enable?]
- Current status: [Accurate / Needs update / Unverified]
- Owner: [Name]
- Review cadence: [Quarterly / Every deploy / Biannually / etc.]
- Notes: [Anything relevant to the next reviewer]

### 2. [Document Title]
[same fields]

### 3. [Document Title]
[same fields]

---

## Documents to Archive

| Document | Reason to Archive | Last Modified | Action |
|---|---|---|---|
| [Title] | [Stale / System deprecated / Historical only] | [Date] | Archive to [Location] |
| [Title] | ... | ... | ... |

---

## The Missing Document

**Title:** [What this document would be called]
**Why it's missing:** [What question goes unanswered today]
**Cost of absence:** [What repeated effort this causes — Slack threads, onboarding friction, incident delays]
**Audience:** [Who would read this and when]
**Scope:** [3-5 bullet points describing what the document should cover]
**Proposed owner:** [Name]
**Target completion:** [Date]

---

## Notes

[Anything else the audit surfaced — findability problems, duplicate docs, a genre that's missing entirely, a team that has docs your team should link to]
```

This artifact is deliverable by itself. Post it in your team channel, share it in your next team meeting, or send it to your manager as a proposal. It's concrete, actionable, and requires no buy-in to begin acting on — the owner assignments and archive decisions are yours to make.

---

## Pitfalls

**Pitfall 1: Documenting everything — "If some is good, more is better"**

The tell: your team wiki has hundreds of pages, search returns too many results to read, and people have stopped trusting what they find there because they've been burned by outdated information.

Fix: explicitly adopt a curation posture. Not every decision needs a record. Not every process needs a runbook. The question is not "should this be documented?" but "if this is documented, will someone read it and act on it?" If the honest answer is no, don't write it. If you've already written it and the honest answer has become no, archive it.

**Pitfall 2: The ownerless document that rots**

The tell: the team's "most important runbook" hasn't been updated in eighteen months, and when you ask who's responsible for it, nobody knows.

Fix: every document that is treated as load-bearing must have a named human owner — not a team, not a role. Assign the owner at the moment the document is created or at the moment you identify it as load-bearing. The first action of the documentation audit is often just: go through the five most important docs and assign owners.

**Pitfall 3: Stale-but-trusted — the confident wrong answer**

The tell: an incident response engineer follows the runbook step-by-step, the system behaves unexpectedly, and it takes twenty minutes to realize the runbook was describing the old architecture.

Fix: documents that are out of the active corpus can't be trusted. The archive must be clearly marked as archived. The active corpus must have freshness signals: "Last reviewed: [Date]" near the top of every load-bearing document. When a document in the active corpus fails to be reviewed on its cadence, it should be automatically flagged or removed until it's reviewed. The cost of a confident wrong answer is higher than the cost of an empty answer.

**Pitfall 4: The unfindable document — wrote it, nobody reads it**

The tell: a team member asks a question in Slack, three people point them to a document, the asker says "I searched for this and couldn't find it."

Fix: audit findability separately from content. Check the title: does it use the vocabulary someone would search with? Check the location: would a reader who didn't know where to look know to look there? Check the links: is this document linked from the places where people encounter the relevant context — service README, on-call guide, onboarding checklist? Add at least one link from a high-traffic location to every load-bearing document.

**Pitfall 5: Write-once-never-update**

The tell: a design record accurately described the system as it was designed three years ago. The system has since changed significantly. The record still describes the old system, in present tense, as if nothing has changed.

Fix: design records are historical at their core — they describe a decision made at a point in time — but they should have a *status field* that is updated: Active / Superseded / Partially superseded / Under revision. When a decision is revisited, the old record should be updated to note "this decision was revisited in [date] — see [link to new record]" rather than simply replaced. The history has value; the status distinguishes the history from the current truth.

**Pitfall 6: Treating documentation as below "real work"**

The tell: documentation tasks sit in the backlog forever, always pushed aside for features or bugs. Engineers say "I'll write that up when things slow down." Things never slow down.

Fix: make the leverage case explicit. When proposing documentation work, frame it as leverage rather than housekeeping: "Writing this runbook will reduce the blast radius of the next incident in this service and save the on-call engineer twenty minutes of fumbling. We've had three incidents in this service in the last quarter." This is not a soft claim. It's a calculation. Treat documentation tasks as first-class engineering work in sprint planning, not as something to do "when there's time."

---

## Terms used

- **Broadcast**: publishing information once in a durable, findable place so that many people can access it without requiring the author's repeated presence — see Rung 3. Documentation is broadcast at its most extreme: you write once for every future reader.

- **Cadence**: a recurring rhythm for doing something — in this lesson, the scheduled review rhythm for a document. A quarterly cadence means the document is reviewed and updated (or confirmed accurate) at least once per quarter.

- **Canonical source**: the single authoritative location for a piece of information. When a canonical answer exists, it resolves the question definitively rather than directing the reader to triangulate across multiple partial sources.

- **Curse of knowledge**: the cognitive difficulty of remembering what it was like not to know something you now know. The primary enemy of good documentation, because it causes authors to omit context that feels obvious to them but is invisible to the future reader.

- **Decision log**: a lightweight record of decisions made — the question, the answer, the date, the decision-maker — without requiring the full structure of a design record. Prevents decisions from silently disappearing.

- **Design doc / Design record**: a document capturing the problem, the options considered, the tradeoffs defended, and the decision made. Its primary audience is future engineers who will interact with the system and need to understand why it is shaped the way it is.

- **Durable vs. ephemeral**: the axis of how long a communication artifact persists and remains accessible. A Slack message is ephemeral; a wiki page is durable. Documentation is, by definition, a durable artifact.

- **Findability**: the property of a document that determines whether someone who needs it can locate it without already knowing where it is. Determined by title, location, links, and search index coverage.

- **Force multiplier**: a factor that multiplies the effect of effort — not just adding to it. A document is a force multiplier because one hour of writing can produce benefits for a hundred future readers.

- **Freshness**: the degree to which a document accurately reflects the current state of the system or process it describes. A document that was accurate when written but has not been updated as the system changed is stale, regardless of its age.

- **Leverage (additive vs. multiplicative)**: additive leverage improves outcomes linearly — you do more. Multiplicative leverage improves the effectiveness of others — they do more because of your work. Documentation is multiplicative: the author's effort scales across all future readers.

- **Living document**: a document that is actively maintained and updated to remain accurate over time, as opposed to a point-in-time record. Runbooks and onboarding guides are living documents; design records are often point-in-time records with a status field.

- **Owner / ownership**: a named individual who is responsible for keeping a document accurate. Ownership is the single most important determinant of whether a document stays useful over time.

- **Runbook**: a step-by-step operational guide for a specific scenario — deploying a service, responding to an alert, recovering from a specific failure mode. Audience: the engineer who needs to act right now, under pressure, possibly without prior knowledge of the system.

- **Stale documentation**: documentation that was accurate at the time of writing but has since drifted from the reality it describes, without being updated or marked as outdated. Stale documentation that is still trusted is actively harmful.

- **Shared context**: the common knowledge, vocabulary, and history that a group of people hold. Documentation substitutes for shared context when the original group has changed, dispersed, or grown.

- **Working in the open**: the practice of making work, decisions, and reasoning visible and accessible to others by default — recording it in durable, findable places rather than in private conversations. Documentation is one of the primary outputs of working in the open.

- **Writing as thinking**: the observation that the act of writing forces clarity on ideas that feel clear when unexamined. Writing a design record often reveals gaps in the reasoning that weren't visible in discussion; writing an onboarding guide often reveals steps that felt implicit but weren't.

---

## Going deeper

**Read:**

- The concept of Architecture Decision Records (ADRs) — first described by Michael Nygard — is worth reading in its original short form. Search for "ADR - Architecture Decision Records" and read the original post. It's brief and describes a lightweight format that many teams have found workable.
- "Docs as Code" is a philosophy and ecosystem worth exploring if your team is engineering-heavy: it treats documentation as software, with version control, review processes, and continuous integration. The core idea is that documentation lives alongside code and is maintained with the same rigor.
- Any material on Diataxis — a framework for thinking about documentation that distinguishes tutorials, how-to guides, references, and explanations. It's a useful vocabulary for the "genres" section of this lesson and helps diagnose why a given document isn't working.

**Practice:**

- Take the documentation audit workflow and apply it to your own team's space this week. Do just Steps 1–3: inventory, triage, and assess. Even without completing the full audit, this step alone will surface actionable findings.
- Take one document you own (or one that has no owner and is load-bearing) and improve its findability: update the title, add a "Last reviewed" line, and add one link to it from a high-traffic location.
- The next time you answer the same question twice in Slack, stop and write the canonical answer. You don't need it to be polished — a rough doc that exists beats a perfect doc that doesn't.

**Bridge to Rung 10:**

This lesson is about individual documents and a team's documentation corpus. Rung 10 scales this up by one level: to the *communication operating system* of an entire organization.

If you've developed the discipline described in this lesson — identifying what's worth keeping alive, assigning ownership, curating aggressively — you've started to notice patterns. You've noticed that some teams have functional documentation norms and others don't. You've noticed that the absence of documentation norms causes specific, recurring failure modes: decisions getting relitigated, incidents taking longer, onboarding being inconsistent, knowledge disappearing when people leave. You've noticed that the teams with good norms tend to have one or two engineers who modeled the behavior and made it feel normal, rather than mandated it from above.

Rung 10 is about recognizing that this pattern — the communication behavior of the organization — is itself a system that can be designed. And that at sufficient seniority, the highest-leverage thing you can do is not write the best possible document, but steward the conditions under which good documents get written by everyone. That means reading where the org loses information, installing the lightest norms that fix it, and making the whole thing self-sustaining by modeling it visibly and consistently.

The distinction is: Rung 9 is being the person who builds the roads. Rung 10 is being the person who decides which roads the city needs and makes sure the road-building capacity outlives any single builder.
