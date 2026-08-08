# The Decision Record: Problem, Options, Decision, Consequences

> **The consequences section is where a record earns or loses its credibility**: anyone can document a decision that worked out — only an honest writer documents what it costs.

**Tier:** Intermediate  ·  **Lesson handle:** A complete one-page ADR using the four-part spine, with a status and date, whose consequences section names at least two honest downsides or newly-created problems.

---

## Intuition

Think about a receipt.

When you buy something, the receipt does four things and nothing else. It tells you what you bought, what you paid, when the transaction happened, and what the terms are going forward — including the return policy, which is the part nobody reads until they need it. The receipt is not a brochure. It does not try to convince you the purchase was a good idea. It does not list the features of the product or explain why the store is great. It is a dated, itemized, signed record of an exchange that already happened.

An Architecture Decision Record is a receipt for a decision.

Not a pitch deck. Not a retrospective blog post. Not a design doc still trying to convince people. A receipt: here is the context we were in, here are the options we evaluated, here is the choice we made and on what date, and here — and this is the part most people skip — is what it costs. What we gave up. What new problems we created. What we now owe the future.

The receipt metaphor earns its keep in another way: receipts are small. A receipt for a sandwich is not the size of a novel. It does not include the entire menu, the restaurant's history, or a philosophical defense of lunch. It covers one transaction, briefly and completely. An ADR that sprawls across dozens of decisions, hypothetical futures, and cascading "and also" considerations is not an ADR — it is a receipt that has eaten the whole filing cabinet.

And receipts are kept. You do not go back and alter a receipt to reflect your current feelings about the purchase. If you return the item, you get a new receipt — a supersession — that references the original. The history of the transaction is preserved. The record is immutable not because of some ideological commitment to immutability, but because the record's entire value is that it can be trusted. An alterable receipt is worthless; so is an alterable ADR.

That is the whole mental model for this lesson. Small, dated, itemized, kept.

---

## What's actually happening

### The four-part spine

An ADR has four named sections. They are not decorative. Each section does one job that the others cannot do.

**Context** (assembled from rung 3) is the problem as it actually existed at the time of the decision. The pain-and-who, the forces pulling in different directions, the constraints that were real versus the ones that were preferences, the state of the world as it was on the day the decision was made. Context is written in the past tense or present-at-the-time tense, because the world may have changed. Future readers need to see what you saw, not what you know now. Context is also where you can name any hard constraints — things that were not negotiable regardless of the option chosen. Without the context section, the decision is a conclusion floating in air. With it, a reader can evaluate whether the decision was sound given what was known, even if circumstances have changed.

**Options** (assembled from rung 4) is the honest menu. At minimum three real options, including do-nothing. Each steelmanned — meaning written to make it look as good as it actually was, not sandbagged to make the chosen option look better by comparison. Options without steelmanning are not options — they are the illusion of a choice staged to make the conclusion feel inevitable. If a reader cannot look at Option B and say "I can see why a reasonable team would choose that," Option B was not written honestly. Each option should note what it buys, what it costs, and under what conditions it wins. Confidence labels (fact, estimate, guess) help readers calibrate how solid each claim is.

**Decision** is two sentences and a date. Which option you chose. Why, briefly — the single decisive factor that tipped the balance. And the date it was decided and who holds the status. This section is almost always the shortest, and that is correct. If the decision requires paragraphs to defend, the defense belongs in the options section as steelman, or it suggests the decision-making process was incomplete. The decision section should be citable: you should be able to write "per ADR-0027, accepted 2024-03-14, we use X" and have that mean something.

**Consequences** is where the record earns its credibility.

### Consequences: the credibility test

Most people treat the consequences section as a place to restate the benefits of the chosen option in mildly different words. "This gives us better performance, enables future scalability, and simplifies the codebase." That is not a consequences section. That is the last slide of a sales pitch.

Real consequences are honest about three things:

First, the trade-offs accepted. Every real decision involves giving something up. If you chose Option A, you did not get what Option B would have given you. Name that explicitly. "We accepted higher operational complexity in exchange for lower latency." "We gave up flexibility for this class of future requirements to get simplicity now." If there are no trade-offs, the decision was not a real decision — it was an obvious move that did not need a record.

Second, the new problems created. This is the most important and most often omitted part. Decisions do not solve problems; they trade one set of problems for another, hopefully smaller, set. Choosing a particular data store does not eliminate data-access concerns — it creates new ones specific to that store: migration patterns, consistency guarantees, backup procedures, vendor dependency. Writing those new problems down is not a sign of weakness in the decision. It is a sign of maturity in the writer. It tells the reader "we saw this coming, we accepted it, here is where to watch." It is the highest-trust move available: demonstrating that you thought past the happy path.

Third, the ongoing obligations. Some decisions create work that does not end on the day of the decision. "Someone needs to own the migration path when this version goes end-of-life." "We have increased the cognitive load for new engineers onboarding to this subsystem." "This choice requires a design review if we ever expand to more than N clients." These are not reasons the decision was wrong. They are honest accountings of what the team signed up for.

A consequences section that lists only upsides tells every experienced reader exactly one thing: the author was trying to protect the decision, not document it. That protection has the opposite effect — readers stop trusting the record, and eventually stop reading records at all.

### Status and the lifecycle

Every ADR has a status field, and the status is not cosmetic.

**Proposed** means the record is in review. The decision has not been made; the document is a proposal for a decision. This is the state during the review period. It tells reviewers "this is still live for input." It tells casual readers "this may change."

**Accepted** means the decision is made. The record is now fixed. Work can proceed on the basis of this decision. The date of acceptance belongs next to or just below the status field. That date is not a formality — it is part of the citation. "We made this call in March 2024" has different weight than "we made this call in December 2021" when you are auditing whether the decision still makes sense.

**Superseded** means a newer decision has replaced this one. The superseded record is not deleted. It is not edited. It gets a note at the top: "Status: Superseded by ADR-0041 (2025-09-02)." The reasoning that led to the original decision is still there. Future readers can trace the whole arc: what we thought in 2024, what changed, what we decided in 2025, and why. That trace is the entire value of keeping records at all. If you delete or silently edit superseded records, you have the appearance of a paper trail without the substance of one.

**Deprecated** is a softer form of superseded, for decisions that are no longer applicable but not directly replaced. A technology was retired. A product line was shut down. A constraint was lifted. The record is still kept, still readable, but marked as no longer operative.

The lifecycle is: Proposed → Accepted → (Superseded or Deprecated). That is the whole state machine. You cannot go backwards. An accepted record is not un-accepted; it is superseded by a new one that may well reverse it. This is not bureaucracy. It is the thing that makes the records worth keeping.

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted
    Accepted --> Superseded
    Accepted --> Deprecated
    Superseded --> [*]
    Deprecated --> [*]
```

*There is no arrow back to Proposed or Accepted — the only way to change a decision is a new record.*

### Immutability via supersession

This principle is worth slowing down on, because the impulse to edit in place is strong and feels harmless.

Imagine you made a decision eighteen months ago, accepted it, documented it. The world has changed. The decision was reasonable then but is wrong now. The obvious move seems to be: open the ADR, update it to reflect current reality, commit the change.

The problem is that anyone who cited that ADR — in code comments, in other design docs, in meeting notes, in Slack threads — is now citing something different from what they cited. The link is the same but the content changed. Future readers reading the original citation see a document that does not match what the original citer was responding to. The history of how the team's thinking evolved has been erased.

More practically: the people who disagreed with the original decision, who accepted it in the spirit of disagree-and-commit, who said "okay, the record says we go this way, I'll trust the process" — they are now owed an explanation. The decision changed. The process that changed it should be visible. A new record that supersedes the old one gives them that visibility.

Immutability via supersession is not about being precious about old files. It is about maintaining the trustworthiness of the record system. Once you establish that old records can be quietly changed, every record becomes suspect. How do I know this is what you decided in 2023, and not what you decided to claim you decided in 2023 after seeing how things turned out?

```mermaid
flowchart LR
    A["ADR-0007<br/>Accepted 2024-03-14<br/>(kept, unedited)"] -.->|"header note added:<br/>Superseded by ADR-0019"| B["ADR-0019<br/>Accepted 2025-09-02<br/>(new decision)"]
    B -->|"explicitly references"| A
```

*Neither record is deleted or rewritten — the old one gets a pointer, the new one gets a citation.*

### Single purpose

One decision per record.

Not "the database choice and the caching strategy and the session management approach." Not "all the infrastructure decisions we made during Q3." One decision, its context, its options, its conclusion, its consequences.

The reason is not aesthetic. It is practical in at least three ways.

First, a multi-decision record cannot be superseded cleanly. If you later want to reverse only the caching strategy, you need to supersede the whole document — but the database choice in that same document is still valid. You end up writing a new record that says "supersedes ADR-0012 except for the database section," which is a mess. Single-purpose records supersede cleanly: ADR-0019 supersedes ADR-0007. Done.

Second, a multi-decision record cannot be reviewed in a sitting. The ADR format earns its name partly because it is short. Reviewers will read a one-page record in the time it takes their coffee to cool. They will save a ten-decision document for later — and later often means never. The format's velocity advantage disappears the moment a record tries to cover too much ground.

Third, a multi-decision record gets cited but not read. "We made these choices in the big Q3 infra doc" is a citation that tells you nothing about which choice applies to which question. Single-purpose records are directly citable: "ADR-0027 says we use X for this class of problems."

Focus is not a constraint on thoroughness. It is the thing that makes thoroughness possible: one context, one set of options, one decision, one honest set of consequences, fully developed — rather than ten decisions each developed at a tenth of the depth.

### Brief history of the format

The ADR format has a lineage in the software craft community going back at least to the early 2010s, associated most often with Michael Nygard's writing on lightweight decision records. The core insight was that architecture decisions were consistently being made and consistently being forgotten — not because engineers were irresponsible, but because there was no standard, lightweight place to put them. Heavyweight formal architecture documents were too costly for most decisions; leaving decisions implicit in code and conversation meant new team members had no way to understand why things were the way they were.

The four-part spine — context, options, decision, consequences — was a deliberate simplification. It captured everything necessary for a decision to be recoverable and nothing that made the format costly to maintain. The result has been widely adopted in forms that vary in small ways (some teams add a "drivers" or "decision makers" field; some add a structured options table) but share the essential structure.

What matters is not the specific field names or the exact template. What matters is the practice: record decisions when they are made, in a standard place, with honest consequences, kept immutably. The specific format is a vehicle for that practice, not the practice itself.

---

## The workflow (copy this)

Follow these steps each time you write an ADR.

**Step 1: Confirm this decision earns a record.**
Run the doc-worthiness check from rung 2. Is this decision irreversible or hard to reverse? Does it affect multiple teams, components, or future engineers? Is there genuine contention about the right answer? If yes to any of these, proceed. If it is a two-way door that affects only you and can be undone in an afternoon, a Slack message may be enough.

```mermaid
flowchart TD
    Q1{"Hard to reverse, or affects<br/>multiple teams/components/<br/>future engineers?"}
    Q2{"Genuine contention about<br/>the right answer?"}
    Record["Write an ADR"]
    Slack["A Slack message may be enough"]
    Q1 -->|Yes| Record
    Q1 -->|No| Q2
    Q2 -->|Yes| Record
    Q2 -->|No| Slack
```

*Most everyday decisions fall through both questions to "no" — the record is for the ones that don't.*

**Step 2: Assign a sequential identifier and title.**
ADR-NNNN, where NNNN is the next number in sequence. Title should be a decision statement, not a topic: "Use PostgreSQL for the billing database" rather than "Database selection." The title should read like a headline that tells you the outcome, not a question waiting to be answered.

**Step 3: Set status to Proposed and record today's date.**
You will change the date to the acceptance date when the decision is made. For now, Proposed + today's date lets reviewers know this is live.

**Step 4: Write the Context section.**
Describe the situation that forced a decision. Name the pain: who is experiencing it, in what form. List the forces — the competing pressures that make this non-obvious. Name any hard constraints that were non-negotiable. Write in present-at-the-time tense. Do not smuggle the solution into the problem statement. If you find yourself writing "we need to choose X because…" in the context section, stop — that belongs in the decision section.

**Step 5: Write the Options section.**
At minimum three genuine options, including do-nothing. For each: what it buys, what it costs, when it wins. Steelman each one. Label uncertain claims as estimate or guess rather than presenting everything as established fact. Resist the urge to make the non-chosen options look obviously bad — if a reader cannot see why someone would choose each option, you have not steelmanned.

**Step 6: Write the Decision section.**
State the chosen option plainly. One or two sentences on the decisive factor. Do not re-argue the case; the case was made in the options section. Do not apologize for the decision or hedge excessively. The decision section should be confident and brief.

**Step 7: Write the Consequences section — force two honest downsides.**
Start by listing the benefits, briefly. Then stop and ask: what did we give up? What new problems did we create? What obligations does this create going forward? Write at least two honest downsides or newly-created problems. If you cannot name two, you have not thought through the decision fully enough to record it. If writing the downsides makes you want to revisit the decision, do that now — not after acceptance.

**Step 8: Trim to one page, one decision.**
Read the whole record. If it is longer than roughly one screen or a dense printed page, look for what to cut. Cut restating things already established. Cut hedges and qualifications that do not add information. Cut options that were never seriously considered. If the record is covering multiple decisions, split it. One decision. One page.

**Step 9: Circulate as Proposed.**
Share with reviewers. Give them a specific ask: is there an option you didn't consider? Is any context wrong or missing? Is there a consequence we didn't name? A specific ask gets you signal; an open-ended "PTAL" gets you rubber-stamping.

**Step 10: Accept with a date.**
When the decision is made, change status to Accepted and set the date. From this point, the record is immutable. If the decision later changes, write a new ADR that supersedes this one — do not edit this one.

---

## Produce the artifact

```markdown
# ADR-NNNN: [Decision stated as outcome, e.g. "Use X for Y"]

**Status:** Proposed | Accepted | Superseded by ADR-NNNN | Deprecated
**Date:** YYYY-MM-DD

---

## Context

[The situation that forced a decision. Who is experiencing the pain and in what form.
The forces pulling in different directions. Any hard constraints that were non-negotiable.
Write as the world was at the time of the decision. Do not smuggle the solution in here.]

---

## Options

### Option A: [Name]
**Buys:** [What you get]
**Costs:** [What you give up or take on]
**Wins when:** [The conditions under which this is the right choice]

### Option B: [Name]
**Buys:** [What you get]
**Costs:** [What you give up or take on]
**Wins when:** [The conditions under which this is the right choice]

### Option C: Do nothing / status quo
**Buys:** [What you preserve by not deciding]
**Costs:** [What the ongoing pain costs; what deferred decision costs]
**Wins when:** [If ever — name the conditions, or state that this option loses in all realistic scenarios]

_Note: Label uncertain claims as (estimate) or (guess) where applicable._

---

## Decision

We will [chosen option], effective [date accepted or sprint/milestone].

The decisive factor: [one or two sentences on what tipped the balance — the criterion that
mattered most and how the chosen option scored on it].

---

## Consequences

**Benefits accepted:**
- [Benefit 1]
- [Benefit 2]

**Trade-offs accepted:**
- [What we gave up by not choosing one of the other options]
- [Constraint or limitation we are now living with]

**New problems created:**
- [Problem 1 — a new thing we now have to manage that did not exist before this decision]
- [Problem 2 — another new obligation, risk, or complexity introduced by this choice]

**Ongoing obligations:**
- [Work or attention this decision requires going forward, if any]
```

**Usage notes on the template:**

The status line is not optional. "Proposed" tells reviewers the decision is live for input. "Accepted" with a date makes the record citable. Without status and date, the record is an undated assertion that could have been written yesterday or three years ago.

The Options section benefits from parallel structure — the same three questions for each option. Parallel structure lets readers compare options directly rather than hunting for the relevant claim in each option's prose.

The Consequences section has four named subsections deliberately. If you only write "Consequences:" and a bullet list, the benefits tend to crowd out the trade-offs and new problems. Named subsections make the omissions visible: if the "New problems created" subsection is blank, that blankness is conspicuous and invites scrutiny.

The template fits on one page if you keep each bullet to one or two sentences. If it is spilling across three pages, something is wrong — either the scope is too broad (split it), or each section has become an essay (tighten it).

---

## Pitfalls

**Pitfall 1: Upside-only consequences**
The tell: the consequences section lists three or four benefits and nothing else. Every bullet starts with "This enables," "This gives us," or "This improves." There is no mention of trade-offs, new problems, or ongoing obligations.
Fix: After writing the benefits, treat the section as incomplete until you have named at least two honest downsides. Ask explicitly: "What did we give up?" and "What new problem did we create?" If you cannot answer either question, you have not thought about the decision carefully enough to record it. A consequences section that reads like a product brochure tells experienced readers the record cannot be trusted.

**Pitfall 2: Editing accepted records in place**
The tell: the record has status "Accepted" and a date, but the content has clearly been updated after the fact — context references events that postdate the acceptance date, or the decision section has been hedged in ways that suggest second-guessing. Sometimes it is more subtle: a small clarification that quietly shifts the meaning.
Fix: Once a record is accepted, it is frozen. Small typo corrections are fine. Substantive changes require a new record. If the decision has changed or the context has materially shifted, write a new ADR that supersedes the old one. Put a note at the top of the old one pointing to its successor. Preserve the original. The integrity of the system depends on accepted records being exactly what they said on the day they were accepted.

**Pitfall 3: Deciding ten things in one record**
The tell: the title is vague ("Infrastructure Architecture for Q3"), the context section mentions several unrelated pain points, the options section has different options for different sub-problems mixed together, and the decision section says "we will use X for A, Y for B, and Z for C."
Fix: Split. Each distinct decision gets its own record. The splitting criterion is: can this decision be superseded independently? If you later change only one of the three choices, can you write a clean supersession? If not, split now. The work of splitting is less than the confusion of maintaining a record that can never be cleanly superseded.

**Pitfall 4: Missing status or date**
The tell: the record has a title and four sections but no status field, or no date, or just "Date: TBD." Readers cannot tell whether this decision was made, is under consideration, or was abandoned. The record gets cited inconsistently — some people treat it as settled, others as still open.
Fix: Status and date are part of the record, not metadata you add later. Put them at the top, in the template, from the first draft. Proposed + today's date is fine. Accepted + acceptance date is the goal. Never leave a record in circulation without a status.

**Pitfall 5: Consequences that are just restated benefits**
The tell: the trade-offs section says things like "We accept that this approach requires PostgreSQL knowledge, which our team already has." That is not a trade-off — it is a non-cost. Or the "new problems created" section says "We will need to write tests for this, which is good practice anyway." That is not a new problem; it is an obligation that would exist regardless of this decision.
Fix: A trade-off names something you gave up or took on that has a real cost — something another reasonable option would not have required. A new problem names something that did not exist before this decision and now requires active management. If the item you are listing would be true no matter what decision you made, it is not a consequence of this decision specifically and should not be in the consequences section.

**Pitfall 6: The options section as a foregone conclusion**
The tell: Option A (the chosen one) has four substantive bullets under "Buys" and one vague sentence under "Costs." Options B and C have two sentences total and are described in terms that make them obviously wrong. The steelmanning is performative rather than genuine.
Fix: Read each option and ask whether a reasonable engineer could advocate for it given what you wrote. If they could not, the option has not been steelmanned. Go back and find the strongest case for each non-chosen option — the scenario in which it wins, the team profile or constraint set that would have led a rational decision-maker to pick it. Write that. It does not change the decision; it makes the record honest.

---

## Terms used

**ADR (Architecture Decision Record):** A short, structured document that records a single significant architecture or engineering decision: the context that forced it, the options considered, the decision made, and the consequences accepted. Intended to be small, dated, and immutable once accepted.

**Consequences:** The section of an ADR that names what the chosen option buys, what it costs, what new problems it creates, and what ongoing obligations it introduces. The credibility test for the record — a consequences section listing only upsides signals a sales pitch rather than an honest record.

**Deprecation:** A status assigned to a decision record that is no longer operative but has not been directly replaced by a new decision. The decision is kept for historical reference, marked as no longer active.

**Immutability:** The property of an accepted ADR that it is not edited in place after acceptance. Corrections are made by writing a new record that supersedes the old one. Immutability is what makes records trustworthy as citations.

**Option:** One of the genuine alternatives considered in a decision. A real option is steelmanned — written to show the strongest case for it — not sandbagged to make the chosen option look better by comparison.

**Proposed / Accepted / Superseded status:** The three primary states of an ADR's lifecycle. Proposed means the decision is under review. Accepted means it has been made and is operative. Superseded means a newer decision has replaced it. Each state has specific implications for how the record should be treated.

**Single-purpose record:** An ADR that covers exactly one decision. Single-purpose records can be superseded cleanly, reviewed in a sitting, and cited precisely. Multi-decision records suffer on all three dimensions.

**Status:** The field on an ADR that indicates where the decision is in its lifecycle. Not cosmetic — it tells readers whether the decision is live for input (Proposed), settled (Accepted), or replaced (Superseded/Deprecated).

**Steelman:** Writing the strongest honest case for an option, not the weakest case — the opposite of a strawman. Options sections require steelmanning to give reviewers a genuine choice rather than a staged conclusion.

**Supersession:** The mechanism by which an accepted ADR is replaced. A new ADR is written, explicitly referencing the one it supersedes. The old record gets a header note pointing to the new one. Neither record is deleted. The history of the team's thinking is preserved.

**Do-nothing baseline:** The option of maintaining the current state rather than making any change. Always included in an honest options section. Sometimes the right answer; always a legitimate choice that should be evaluated honestly rather than dismissed.

**Forces:** The competing pressures present in the context of a decision — technical, organizational, operational, financial — that explain why the decision was non-obvious. Named in the context section.

**Context:** The section of an ADR that describes the situation at the time of the decision: the pain, the forces, the constraints. Written as the world was then, not as it is now. The foundation without which the decision cannot be evaluated by future readers.

---

## Going deeper

You have built the complete record: context grounded in the real situation, options honestly weighed, a decision stated plainly with status and date, and consequences that name the costs without flinching. The artifact is technically correct.

But a technically correct record in a document that real reviewers skip or skim unproductively is a decision that nobody checks. Status says Accepted; reviewers rubber-stamped; important objections were never surfaced.

Rung 6 addresses this: writing so reviewers can actually review. That means structuring the document so the most important information reaches readers who skim, using the inverted pyramid so a one-minute reader comes away with the decision and the decisive trade-off. It means giving every reviewer a specific, tiered ask — blocking, optional, FYI — rather than a generic "PTAL" that produces noise or silence in roughly equal proportions. And it means using numbers over adjectives, explicit scope statements, and a summary that can be read in ninety seconds and understood in full.

The four-part spine from this lesson is the content skeleton. The next rung is the presentation layer — the difference between a record that is technically complete and one that actually gets read, challenged, and trusted.

**Read:** Michael Nygard's original writing on lightweight architecture decision records is the lineage source for this format — search for "Documenting Architecture Decisions" (2011). Jochen Mader and others have extended the format in the adr-tools and MADR projects, which are worth reading once the core discipline is solid.

**Practice:** Take a decision your team made in the last six months that was not formally recorded. Reconstruct an ADR for it: what was the context at the time, what options existed (including do-nothing), what was actually decided and when, and what consequences — especially downsides — have emerged since. Note how the exercise reveals gaps in collective memory. That gap is what ADRs prevent prospectively.

**Bridge to rung 6:** Write a one-paragraph summary of your ADR, then read it as if you are a time-pressed senior engineer who will decide in thirty seconds whether to read the rest. Does the most important information — the decision and the key trade-off — survive that cut? If not, rung 6 teaches you how to restructure so it does.
