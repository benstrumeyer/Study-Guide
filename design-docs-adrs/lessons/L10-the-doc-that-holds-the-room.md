# L10 — The Doc That Holds the Room and the Year

> **The master doc does every job at once, under the conditions where each job is hardest**: thinking honestly, giving skeptics a real choice, recording durably, converging a divided room, earning buy-in from the people who'll live with the loss, and surviving the twelve-month audit by a stranger.

**Tier:** Master  ·  **Lesson handle:** A full decision dossier for a hard, contested, consequential decision — master-grade ADR, dissent-resolution record, its place in a coherent set of records, and a one-page spoken defense — plus a paragraph naming one decision deliberately left undocumented and why.

---

## Intuition

Think about a stone arch — the kind you see in Roman aqueducts, still standing two thousand years later. Every stone in the arch is under compression. Every stone pushes against its neighbors. The whole structure is in tension with itself, and that tension is what makes it strong. Now look at the very top: the keystone. It is the last stone placed, wedged between the two rising sides. Pull it out and the arch collapses immediately. Not because the keystone is the heaviest stone, or the most carefully carved, but because it is the stone that holds every other force in equilibrium simultaneously.

A master-grade design document is the keystone.

The nine rungs below this one each trained you on a single job the doc has to do. Rung 1: write to think, not to announce. Rung 2: earn the cost before you write at all. Rung 3: get the context honest before the solution appears. Rung 4: give reviewers genuine options, steelmanned. Rung 5: assemble the canonical decision record with status, date, and consequences. Rung 6: shape the prose so real humans can actually review it. Rung 7: use the doc to converge a divided room without letting the loudest voice win. Rung 8: keep the record honest as reality shifts, superseding without rewriting history. Rung 9: install the practice for a team that will outlast you.

Each of those jobs, practiced in isolation, is learnable in a month. The mastery is not learning job ten; there is no job ten. The mastery is holding all nine simultaneously, in the conditions where each one is hardest, without trading one off against another. The room is skeptical. The stakes are real. The timeline is compressing. The dissenter is senior. The decision is a one-way door. The record will be read twelve months from now by someone who wasn't there, who doesn't have your context, and who will be trying to understand why things are the way they are.

Under those conditions, a doc that does eight of the nine jobs collapses like an arch missing its keystone.

---

## What's actually happening

### The synthesis problem

Every rung below this one had a discrete skill to acquire. You learn to steelman an option. You learn to write consequences honestly. You learn to hold criteria-before-options to prevent bikeshedding. These are learnable because you can do them one at a time, in a quiet moment, with unlimited revision.

The synthesis problem is that these jobs are not independent. They pull against each other. Making a doc readable for an executive (rung 6) tends to smooth over the painful specificity that makes consequences honest (rung 5). Writing to converge a divided room (rung 7) tempts you to shade the options so the preferred one looks better than it is, which breaks the honest-weighing that rung 4 demands. Keeping a record durable and immutable (rung 8) means you cannot go back and fix the parts that look embarrassing in hindsight — which means you had better get them right the first time, under pressure, in a contested room.

The master doc holds all nine jobs simultaneously. It is direct enough for an executive to read, yet specific enough for an engineer to implement from. It gives dissenting voices a genuine steelman, yet still arrives at a clear decision. It names painful consequences without softening them, yet is written in language that won't trigger defensiveness in the people who proposed the path not taken. It is short enough to be read by a skeptic who is already skeptical of the time cost, yet complete enough to survive the twelve-month audit.

This is not a list of techniques to combine. It is a discipline of simultaneous attention.

### What a decision dossier is

At the master level, the output is no longer a single document. It is a dossier — a coherent packet of related records that together tell the complete story of a consequential decision.

The core is the ADR itself: context, options weighed with criteria, decision with status and date, consequences stated honestly. Around the core sit the supporting pieces. A dissent-resolution record — not a summary that sanitizes the objections, but a document that names each blocking objection, who raised it, what accommodation was offered, and whether the dissenter reached disagree-and-commit or remained unresolved. A placement record that shows where this decision sits in the sequence of related decisions — what it depends on, what depends on it. A spoken defense outline — a one-page skeleton you could walk a skeptical principal through in fifteen minutes, in a hallway, under pressure.

And then, deliberately, a paragraph about what you chose not to document — a specific decision that was reversible enough, uncontested enough, or low-blast-radius enough that writing a formal record would have been documentation theater, not thinking. Not lazy omission. Deliberate omission, explained.

### Managing the body of records

A single decision dossier is a stone. A coherent set of dossiers is a cathedral. And like a cathedral, the whole can be magnificent or it can be an incoherent pile of individually fine stones that don't know they're supposed to form arches.

At the architect level, you are not just writing individual records. You are sequencing decisions in a large effort so that each record stands alone — any stranger can pick it up and understand it without reading twenty predecessors — yet the set coheres. A reader who does read the set sees a logical progression: the earlier decisions constrain and enable the later ones; the later ones supersede and extend the earlier ones in a traceable way.

The failure mode here is the graveyard. A graveyard is a collection of individually correct ADRs that have lost their relationship to each other. Records pile up. Some are superseded but aren't marked as such. Some are accepted but refer to a context that has completely changed. Some were accepted, abandoned in practice, and never superseded — technically active, practically dead. A reader trying to understand why the system is the way it is has to read thirty records and reconstruct the logic themselves.

Navigability is the antidote to the graveyard. A navigable record set has a lightweight index — not elaborate tooling, just a document that lists active records in decision order, marks superseded ones, and links related records to each other. A new engineer joining the team can read the index in ten minutes and then pull the five records most relevant to the work they're about to do. The index is itself a living document, maintained as part of the practice (rung 9), not maintained by one hero who will eventually leave.

The sequencing discipline means you think ahead. Before writing a record, you ask: what decision must be true before this one can be made? What decisions will this one unlock or constrain? The answers become explicit dependencies in the record. The record says "this decision presupposes ADR-007 (data storage strategy) and constrains ADR-012 (caching policy)." Now the set has structure. The graveyard grows vines; the cathedral has load-bearing walls.

```mermaid
flowchart LR
    A007["ADR-007<br/>(data storage strategy)"] -->|constrains| A012["ADR-012<br/>(caching policy)"]
    AOld["ADR-old<br/>(prior approach)"] -.->|superseded by| A007
```
*Explicit dependency and supersession links are what separate a navigable set from a graveyard.*

### Holding the room in person

A doc that can hold a room in person is a qualitatively different artifact from a doc that gets approved asynchronously by people who didn't read it carefully.

The difference is adversarial. In an async review, a reader who disagrees can close the tab and let the decision happen without them. In a room, a skeptical principal — someone with real authority, real experience, and a genuine objection — is sitting across from you. They have read the doc, or more likely read the TL;DR and skimmed the options section, and they have a position. They may challenge the framing. They may object to the criteria. They may say the preferred option has a fatal flaw you haven't acknowledged. They may simply be the highest-status person in the room and used to getting their way.

Holding the room under those conditions requires three things working together.

First, the doc itself must be unimpeachable on the facts. Every claim labeled. Every option genuinely steelmanned. Every consequence honestly stated, including the painful ones. A skeptic who checks your work and finds it accurate will start from a posture of respect, even in disagreement. A skeptic who finds one inflated claim or one softened consequence will dismiss the entire document.

Second, you must be able to walk the doc out loud, not read it. You should be able to say: "Here is the problem, here is who it hurts and how. Here are the forces that constrain our options. Here are three genuine paths forward — here is what each one buys, here is what each one costs, here is when each one wins. Here is why we are proposing option two. Here are the consequences we are accepting. Here is the condition under which we would revisit." You say all of that in fifteen minutes, from memory, in sequence, without the slides. If you need the slides to hold the narrative, the doc is doing compensatory work that should be load-bearing knowledge.

Third — and this is the hardest part — you must be able to distinguish between a legitimate blocking objection and a preference dressed as an objection. A legitimate blocking objection is one that, if correct, changes the decision. It introduces new information, surfaces a constraint the doc didn't account for, or identifies a consequence the doc missed. You engage it fully, on the merits, in front of the room. Sometimes it changes the decision. That is not a failure; that is the process working.

A preference dressed as an objection is a position held because of history, ego, sunk cost, or aesthetic disagreement that does not meet the decision criteria the room agreed to before the options were presented. You name it honestly — not in a way designed to embarrass the objector, but clearly enough that the room can see the distinction. "I think what you're describing is a real cost, and I want to make sure I'm understanding it correctly. Is this a case where you believe the consequence I've described is understated, or is it more that you'd weigh this criterion differently?" That question often does more work than any argument.

### The deepest judgment: knowing when not to write

Every technique in this guide points toward writing. That is appropriate, because most teams err toward writing too little, too late, too vaguely, too politely. The preceding nine rungs have armed you against those failures.

But at the master level, the rarest skill is recognizing when the senior move is not to write at all.

The test is rung 2's framework: irreversibility, reach, and contention. A decision scores low on all three when it is a two-way door — you can reverse it without significant cost — when its blast radius is small — the people affected can be informed informally — and when there is no genuine disagreement about what to do. A team choosing which of two equivalent HTTP client libraries to use for a new side service is not making an architecture decision in any meaningful sense. Writing a full ADR for it is documentation theater: it looks like rigor, it consumes time and attention, and it adds noise to the record set without adding signal.

The master-level move is to say: "This is a two-way door with low reach and no genuine contention. We will decide in the standup, implement it this sprint, and note the choice in the PR description. We are not writing a formal record." And then to say it in a way that cannot be read as laziness — specifically, to name the criteria you used, the factors that would flip the judgment (if the reach grows, if contention emerges, if we discover it's actually a one-way door), and the lightweight record you are leaving instead.

The deliberately-undocumented decision is not a gap in the record. It is a positive choice. Including it in your dossier — as a paragraph that names the decision, names the criteria you used to judge it undocumented-worthy, and names the threshold at which you would revisit — is itself evidence of a mature practice. A record set that documents everything with equal weight has lost the ability to signal what matters.

```mermaid
flowchart TD
    Q1{"One-way door?<br/>(hard to reverse)"} -->|Yes| WRITE["Write the full ADR"]
    Q1 -->|No, two-way door| Q2{"High reach?<br/>(many people affected)"}
    Q2 -->|Yes| WRITE
    Q2 -->|No, low reach| Q3{"Genuine contention?"}
    Q3 -->|Yes| WRITE
    Q3 -->|No| SKIP["Decide informally,<br/>leave a lightweight record instead"]
```
*Irreversibility, reach, and contention are the three gates rung 2 uses to decide whether writing at all is the senior move.*

### The twelve-month standard

Every rung in this guide has pointed toward a single standard: the twelve-month review.

Imagine a skeptic who was not in the room when the decision was made. They have no memory of the context, no emotional investment in the outcome, no gratitude toward the people who made the hard call, and no patience for the social dynamics that shaped the process. They are reading your record twelve months later, in a world where the consequences have become visible, where some of the estimates turned out to be wrong, where the option you didn't choose looks better in hindsight than it did at the time. They are trying to understand: was this a reasonable decision, given what was known? Could a reasonable team, working honestly, have reached this conclusion?

This is the standard. Not "does it look good." Not "does it make us look smart in hindsight." Not "does it match what we actually ended up doing." Does it survive the twelve-month review by that skeptic?

The doc survives if: the context was stated honestly. The options were genuinely weighed, not staged. The consequences were acknowledged, not minimized. The dissent was recorded, not erased. The revisit triggers were named, not vague. The status was updated when the world changed.

The doc fails if: the problem statement smuggled the solution. The options were a strawman contest. The consequences section listed only the costs of the options not taken. The dissenter was steamrolled and their objection doesn't appear in the record. The revisit trigger was "we'll know it when we see it."

At the master level, you write every sentence of every section with the twelve-month skeptic in your mind. Not as an exercise in defensive self-protection. As a discipline of honesty. A record that a stranger can trust a year later is a record that is actually true. That standard does not change whether you are writing rung 5 or rung 10. What changes at rung 10 is that you hold that standard simultaneously with all the other jobs the doc is doing — the persuasion, the convergence, the navigability, the spoken defense — without letting any one of them erode the honesty that makes the whole thing worth reading.

---

## The workflow (copy this)

**Step 1: Establish decision criteria before touching options.**

Write down, in a shared space before the options are drafted, the criteria by which a good decision will be recognized. Be specific. "Performance" is not a criterion. "P99 latency under 200ms at 10k concurrent users" is a criterion. "Team familiarity" is not a criterion. "Ability to hire and onboard engineers in our current market without retraining" is a criterion. Criteria should be enumerable, debatable, and ideally orderable by weight. Get rough agreement on the criteria from the people who will be in the decision room before those people see the options. This is the single most powerful tool for killing bikeshedding before it starts.

**Step 2: Write context as pain-and-forces, not solution-setup.**

State the problem as who is hurting and how. State the forces that constrain you — hard technical limits, organizational realities, timeline pressure, dependencies you cannot move. State the current state of the system as it actually is, not as you wish it were. Do not let the option you prefer appear in the problem statement dressed as a constraint. Read your own context section and ask: could a reasonable person read this and conclude the right answer is option B (not your preferred option A)? If not, revise.

**Step 3: Draft at least three genuine options, including do-nothing.**

The do-nothing baseline is not a joke option. It is the honest answer to: what happens if we make no decision today? Sometimes the do-nothing baseline is actually fine, and naming that forces a harder conversation about whether the problem is real. Each option gets a steelman — the strongest possible case for it, written as if by its most thoughtful advocate. Each option gets an honest costs section — including costs that hurt your preferred option. Label every claim: fact (you know it), estimate (you've reasoned about it), or guess (you're not sure). Reviewers who see confidence labels trust the analysis more, not less.

**Step 4: Assemble the master ADR.**

Header: title, status (proposed), date, decision owner, stakeholders. Context section (from step 2). Decision criteria (from step 1, with weights if you have them). Options section (from step 3, three genuine options). Decision section: which option, stated plainly, with a date. Consequences section: what gets better, what gets worse, what we are accepting. Revisit triggers: specific, named conditions under which this record should be reopened — not "if things change" but "if daily active users exceed 500k" or "if the vendor announces end-of-life." Status line: Proposed.

**Step 5: Write the dissent-resolution record.**

Before the decision is marked Accepted, document every blocking objection raised. Name the objector (or their role, if the record will be public and naming feels punitive). State the objection in its strongest form — steelman it, do not summarize it dismissively. State what accommodation was offered or considered. State the resolution: did the objector reach disagree-and-commit? Did the objection change the decision? Did the objection remain unresolved, and if so, does that affect the status? A dissent-resolution record that says "one senior engineer disagreed with the data storage consequence and was not persuaded; they have agreed to proceed under disagree-and-commit and will raise the question at the six-month review" is honest and durable. A record set with no dissent in it is a record set that was never contested, which means either the decisions were trivial or the dissent was erased.

```mermaid
stateDiagram-v2
    [*] --> ObjectionRaised
    ObjectionRaised --> AccommodationOffered
    AccommodationOffered --> DisagreeAndCommit
    AccommodationOffered --> DecisionChanged
    AccommodationOffered --> Unresolved
    DisagreeAndCommit --> [*]
    DecisionChanged --> [*]
    Unresolved --> [*]
```
*Every blocking objection lands in exactly one of these three resolved states, not left ambiguous.*

**Step 6: Place the record in the set.**

Update the record index. Mark what this decision depends on. Mark what decisions this decision unlocks or constrains. If this decision supersedes an earlier one, mark the earlier one superseded (status: Superseded by ADR-N) and link forward. Do not leave a record as Accepted when the world has moved on. The five minutes of index maintenance now is the difference between a navigable set and a graveyard.

**Step 7: Draft the spoken defense.**

Write a one-page outline, not a script. Five sections: problem (two sentences), forces (three bullets), options (one sentence each, with the single most important tradeoff per option), decision and why (three sentences max), consequences accepted (two bullets). Practice saying it out loud to someone who hasn't read the doc. You should be able to do it in twelve minutes. If you can't, the doc has a structure problem — the logic is not load-bearing enough to be walkable from memory.

**Step 8: Write the deliberate omission paragraph.**

Name one decision that was made in the same period that you deliberately did not write a formal record for. State the decision in one sentence. State the criteria that made it undocumented-worthy — specifically, which of the rung 2 factors (irreversibility, reach, contention) were low enough that formal documentation would have been theater. State the lightweight record left instead (PR description, team note, Slack decision thread). State the threshold that would flip the judgment. This paragraph belongs at the end of the index, not buried in an individual record. It demonstrates that the practice has judgment, not just compliance.

---

## Produce the artifact

The decision dossier is four parts. Below is the skeleton for each.

```
PART 1: THE MASTER ADR
======================

# ADR-[N]: [Decision Title]

**Status:** Proposed | Accepted | Superseded by ADR-[N]
**Date:** YYYY-MM-DD
**Decision owner:** [Name / role]
**Stakeholders:** [Names / roles]
**Depends on:** ADR-[X], ADR-[Y]
**Constrains:** ADR-[Z] (pending)

---

## Context

[Who is hurting. How they are hurting. What the current state of the system actually is.
Forces that constrain us — hard technical limits, organizational realities, dependencies
we cannot move. No solution-smuggling.]

---

## Decision Criteria

| Criterion | Weight | Notes |
|-----------|--------|-------|
| [Criterion 1] | High | [What "good" looks like here] |
| [Criterion 2] | Medium | [What "good" looks like here] |
| [Criterion 3] | Low | [What "good" looks like here] |

---

## Options

### Option A: [Name]
**The steelman:** [Strongest case for this option, written as its best advocate]
**Costs:** [Honest costs, including the ones that hurt this option]
**When this option wins:** [Conditions under which this would be the clear choice]
**Confidence labels:** [which claims are fact / estimate / guess]

### Option B: [Name]
[same structure]

### Option C: Do nothing / defer
[same structure — always include this]

---

## Decision

We are choosing **Option [X]** because [plain statement of the reasoning, referencing
criteria weights, not preferences].

---

## Consequences

**What improves:**
- [Specific, honest]

**What gets worse or what we are accepting:**
- [Specific, honest — do not minimize]

**Open questions this decision does not resolve:**
- [Name them]

---

## Revisit triggers

This record should be reopened if:
- [Specific condition 1]
- [Specific condition 2]
- [Date-based review, if applicable: "No later than YYYY-MM-DD"]

---

PART 2: DISSENT-RESOLUTION RECORD
===================================

# Dissent Record — ADR-[N]

**Decision:** [one sentence]
**Date of record:** YYYY-MM-DD

| Objector (role) | Objection (steelmanned) | Accommodation offered | Resolution |
|-----------------|------------------------|----------------------|------------|
| [Role] | [Strongest form of objection] | [What was offered/considered] | Disagree-and-commit / Changed decision / Unresolved |

**Narrative:**
[1-2 paragraphs describing the arc of the disagreement — what was said, what shifted,
what was accepted, what remains live.]

---

PART 3: PLACEMENT IN THE RECORD SET
=====================================

[In the record index:]

- ADR-[N-2]: [Title] — Accepted — depends on: none — constrains: ADR-[N-1], ADR-[N]
- ADR-[N-1]: [Title] — Accepted — depends on: ADR-[N-2] — constrains: ADR-[N]
- ADR-[N]:   [Title] — Proposed — depends on: ADR-[N-2], ADR-[N-1] — constrains: ADR-[N+1]

[Supersessions:]
- ADR-[old]: [Title] — Superseded by ADR-[N] — [one-line reason]

---

PART 4: SPOKEN DEFENSE OUTLINE (one page)
==========================================

**Problem (2 sentences):**
[What is broken. Who it hurts.]

**Forces (3 bullets):**
- [Hard constraint]
- [Organizational reality]
- [Dependency or timeline]

**Options and their core tradeoff (1 sentence each):**
- Option A: [name] — buys [X], costs [Y]
- Option B: [name] — buys [X], costs [Y]
- Option C: Do nothing — buys [X], costs [Y]

**Decision and why (3 sentences max):**
[Which option. The single most important reason. The most important consequence accepted.]

**Consequences accepted (2 bullets):**
- [Most significant thing that gets worse]
- [Most significant open question this leaves live]

**Revisit condition (1 sentence):**
[The specific named trigger.]

---

DELIBERATE OMISSION PARAGRAPH
===============================

During the same period as ADR-[N], we also decided [decision in one sentence].
We did not write a formal record for this decision because [it is a two-way door /
its blast radius is limited to X / there was no genuine contention among the people
affected]. The lightweight record left is [PR description / team decision note / link].
We would write a formal ADR for this if [specific threshold — e.g., we extend this
pattern to three or more services, or if the volume handled exceeds Y].
```

---

## Pitfalls

**Pitfall 1: A doc that nails one job and fails another**

The tell: the review comes back with "great writeup, but we don't actually agree on option B" — or, a year later, someone reads the record and says "this is well-written but it doesn't say what consequences we accepted." A doc that is beautifully readable but fails the twelve-month review. A doc that achieved perfect consensus but through option-staging, not honest deliberation. A doc that recorded the decision faithfully but in language so technical that the executive team never understood what they approved.

Fix: After drafting, read the doc through each of the nine rung lenses in sequence. Does it think honestly (rung 1)? Earn its cost (rung 2)? State context without smuggling (rung 3)? Give genuine options (rung 4)? Record durably (rung 5)? Read cleanly (rung 6)? Converge honestly (rung 7)? Survive time (rung 8)? Each check takes two minutes. Together they catch the single-job failures before the doc goes out.

**Pitfall 2: A record set that's individually fine but collectively incoherent**

The tell: a new team member reads six ADRs trying to understand the system and comes away more confused than they started. Records refer to contexts that no longer exist. Records are superseded in practice but not in status. The set has no index, no dependency graph, no sequencing logic. The cathedral has turned into a graveyard.

Fix: Maintain the index as a first-class artifact, not a nice-to-have. Treat status updates (marking a record Superseded, adding a dependency link) as part of the cost of writing any new record. Budget the five minutes. The index is what turns a pile of stones into load-bearing architecture.

**Pitfall 3: Defending by authority instead of reasoning**

The tell: when challenged in the room, you appeal to your role, your tenure, or the seniority of the people who already agreed — rather than walking back through the evidence and the criteria. "We've already aligned on this" is not a response to a legitimate blocking objection. "The VP approved this last week" is not an argument.

Fix: Treat every challenge in the room as a chance to either strengthen the record or update the decision. If the challenge is a legitimate new constraint, say so out loud: "That's new information that the doc didn't account for. Let me take that away and revise." If the challenge is a preference that doesn't meet the agreed criteria, explain that distinction clearly and return to the criteria. The criteria are the ref. You appeal to the ref, not the crowd.

**Pitfall 4: Writing the doc when the senior move was to skip it**

The tell: the team spends two hours in a doc review for a decision that took two minutes to make, is trivially reversible, and had zero disagreement. Everyone's frustration is audible. The doc exists because "we do design docs for things like this," not because the decision warranted one. The practice has become compliance theater.

Fix: Apply the rung 2 test explicitly before initiating a formal record. Make the judgment call visible — say in the team channel or standup: "I considered writing an ADR for this and decided the blast radius and reversibility don't warrant it. Here's the lightweight record instead." Visible judgment is not laziness. Invisible judgment looks like laziness.

**Pitfall 5: Mistaking length or polish for mastery**

The tell: a thirty-page document with a beautiful table of contents, professional formatting, numbered subsections, and a bibliography. The consequences section is two sentences. The dissent-resolution record doesn't exist. The revisit triggers are "as circumstances warrant." The doc looks like architecture. It is not.

Fix: Length is not a signal of quality. The master doc is exactly as long as it needs to be and no longer. Every section earns its place by answering a specific reader question that the twelve-month skeptic will have. If a section exists for appearance, cut it. If a section is thin where it should be load-bearing, strengthen it regardless of length.

**Pitfall 6: Never marking the decision's own expiry**

The tell: a record from three years ago, marked Accepted, sitting in the index next to records from last month. The context it describes no longer exists. The system it addresses has been replaced. The team members it names have all left. Nobody superseded it because "it's not technically wrong." It is technically wrong. It describes a world that is gone. Readers who trust the record set will be misled.

Fix: Every record should have a revisit-by date or a named trigger, and one of those triggers should be "the thing this decision is about no longer exists." When a system is decommissioned, the ADRs that governed it should be marked with a terminal status — Superseded, Retired, or at minimum a note that the context no longer applies. A graveyard of zombie records is a trust erosion event waiting to happen.

---

## Terms used

- **ADR (Architecture Decision Record):** A single-purpose, immutable record of one consequential technical or organizational decision — context, options weighed, decision with date and status, and honest consequences.

- **Decision dossier:** The full packet for one consequential decision: the master ADR, the dissent-resolution record, its placement in the record set, and the spoken defense outline.

- **Record set / body of records:** The collection of all ADRs and design docs for a system or team — the cathedral rather than the individual stones. Healthy when navigable and sequenced; unhealthy when a graveyard.

- **Navigability:** The property of a record set that allows a new reader to find the records relevant to their work in minutes, understand the progression of decisions, and identify what is active versus superseded. Requires a maintained index.

- **Holding the room:** The live skill of walking a skeptical, senior group through a decision — options, tradeoffs, accepted consequences, revisit conditions — under pressure, without capitulating to authority and without steamrolling legitimate objection.

- **Twelve-month review:** The standard test for a record: can a skeptic who was not in the room, reading twelve months later in a world where consequences are visible, determine that this was a reasonable decision made honestly by reasonable people?

- **Knowing-when-not-to:** The master-level judgment that identifies decisions too reversible, uncontested, or low-blast-radius to warrant a formal record — and names that omission explicitly rather than leaving a gap.

- **Dissent-resolution record:** A document separate from or appended to the ADR that names each blocking objection, its steelmanned form, the accommodation offered, and the resolution (disagree-and-commit, changed decision, or unresolved).

- **Disagree-and-commit:** The resolution mode in which a dissenter, not persuaded but out of legitimate objections, agrees to proceed and not relitigate the decision passively.

- **Supersession:** The act of marking an older record as replaced by a newer one — updating its status to Superseded, linking forward — rather than editing the older record. Preserves the historical truth of what was decided and why.

- **Blocking objection:** An objection that, if correct, would change the decision. Distinct from a preference or an aesthetic disagreement. Must be engaged on the merits, not dismissed by authority.

- **Steelman:** The strongest possible version of an argument or option — written as if by its most thoughtful advocate, not as a strawman to be easily dismissed.

- **Consequences:** The honest downstream effects of the decision — what improves, what gets worse, what is accepted, what is deferred. The most commonly minimized section of a real ADR and the most scrutinized in a twelve-month review.

- **Revisit trigger:** A specific, named condition under which a closed record should be reopened. Not "if things change." A named threshold, event, or date.

- **Documentation theater:** The practice of writing formal records because the process requires them, not because the decisions warrant them — consuming time and attention, adding noise to the record set, and eroding trust in the practice.

- **Do-nothing baseline:** The option of making no decision and letting the current state persist. Always a genuine option. Often the honest answer to "what happens if we don't act."

- **Inverted pyramid:** Writing structure that leads with the decision and conclusion, then provides supporting evidence — the opposite of the suspense structure that buries the conclusion. Required for skimmability with senior readers.

- **Buy-in:** Not enthusiastic agreement, but genuine acceptance — including from the people who didn't get their preferred option. Buy-in from dissenters requires that their objection was heard, steelmanned in the record, and resolved through the process, not steamrolled.

- **Practice weight:** The calibration of how formal the team's documentation practice is — set to match the team's risk profile, reversibility of decisions, and cost of writing. Too heavy for low-risk work is theater; too light for high-risk work is negligence.

---

## Going deeper

**Read:**

- Go back to the rubric for this guide and use it against a real document you have written or been party to. Not a practice doc — a real one, for a real decision, where real consequences landed. Score it honestly against the twelve-month standard. The gap between where you scored it and where it actually lands under audit is your next learning edge.

- Read decision records from open-source projects that have published their ADR history. Several large projects maintain public ADR directories. Read the oldest records in the set and the newest, and look for the change in quality and navigability over time. Notice what degrades without maintenance.

**Practice:**

- Take the hardest contested decision you have been part of in the last year — one that was messy, where someone left the room unhappy, where the context has shifted since. Write the decision dossier for it now, retroactively, as if you were writing it at the time. Include the dissent-resolution record. Include the deliberate omission paragraph for something adjacent that you chose not to document. Then ask: does it survive the twelve-month review? What would the person who disagreed say if they read it?

- Practice the spoken defense. Find a colleague who wasn't involved in a real decision you made. Give them the one-page outline. Ask them to push back on the hardest part. Do it without the doc in front of you. If you lose the thread, that's the signal about where the doc's logic is weakest.

**Bridge:**

There is no rung eleven. The capstone synthesis is not a destination you arrive at — it is a standard you hold. Every decision you write from here forward is an opportunity to hold all nine jobs simultaneously, under the conditions where each one is hardest, and to check the result against the twelve-month standard.

The standard never changed from rung 1: does it survive the twelve-month review by a skeptic who wasn't in the room?

At rung 1, that question was aspirational. At rung 10, it is the only question that matters.
