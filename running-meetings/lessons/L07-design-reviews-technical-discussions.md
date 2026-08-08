# L07 — Design Reviews & Technical Discussions

> **Content and facilitation at once**: design reviews require the facilitator to manage a room while also holding a technical opinion — and the two roles are in tension in ways that must be managed explicitly.

**Tier:** Advanced · **Lesson handle:** Facilitate a design review where you are not the author. Write the decision or open questions that came out of it.

---

## Intuition

A senior engineer shares a design doc for the new panel-matching algorithm. It is thorough: thirty pages, three alternative approaches, complexity analysis, a recommendation. She scheduled a one-hour design review with eight people.

She spends the first forty minutes walking through the document. Questions are fielded as they come, which means the discussion bounces between high-level architecture and specific implementation details without a coherent arc. At minute fifty-five, the head of engineering says "I think there's a fundamental question here about consistency guarantees that we haven't addressed." There are five minutes left. The meeting ends with a promise to "continue the discussion async."

The design was good. The review was not. Nothing was decided. The author does not know if she should proceed. The head of engineering's concern is unresolved.

The failure was in the format, not the content.

---

## What's Actually Happening

### The purpose of a design review

A design review serves two purposes, and confusing them produces bad reviews:

**Purpose A: Stress-testing the proposal.** The review is adversarial in a constructive sense — its goal is to find the holes, surface the unstated assumptions, identify the risks, and produce either a confident "proceed" or a specific list of what must change or be answered before proceeding. This is the technical purpose.

**Purpose B: Building shared understanding.** The review ensures that the people who will implement, operate, or be affected by the design have a shared mental model of what is being built. This is the organizational purpose.

Both matter. A review that only stress-tests produces a better design but a team that does not understand it. A review that only builds shared understanding produces a team that has heard the design but has not pressure-tested it.

The failure mode of most design reviews is that they do neither: they produce a walkthrough of the document that the author reads aloud, which neither stress-tests nor builds real understanding.

### Why the walkthrough model fails

The walkthrough — the author presents, others listen and occasionally ask questions — fails for structural reasons:

1. **The audience has not engaged with the material before the meeting.** They are processing and evaluating simultaneously, which produces shallow engagement.
2. **Questions are triggered by the presentation order, not by importance.** The most important architectural question may not surface until the author reaches the relevant section, at which point thirty minutes of the meeting have passed.
3. **The author's framing shapes the questions.** The author naturally emphasizes the parts they are confident about and moves quickly through the parts they are less sure of — which are exactly the parts that need the most scrutiny.
4. **Social dynamics suppress the most important input.** The person who did not fully understand the document is least likely to ask the question that reveals the gap, because it might look like they did not read it. The junior engineer who spots a fundamental flaw is least likely to say so in a room full of seniors.

### The better format

A design review that actually works has a different structure:

**Before the meeting**: the design doc is shared at least forty-eight hours ahead. Everyone reads it. The author explicitly asks reviewers to come with: (a) one question they think is not yet answered in the doc, and (b) one concern or risk they think is underweighted.

**At the opening**: the author gives a three-to-five minute framing — not a summary of the doc, but an orientation: what problem this is solving, what the key tradeoff is, and what they most need from the reviewers. Then stop talking.

**The review proper**: the facilitator (ideally not the author) runs a structured discussion:
- First round: each person states their biggest concern or question. No responses yet. These get written down.
- The group prioritizes: which of these concerns is most important to address?
- Discussion of the prioritized concerns, in order, with time boxes.
- The author responds and the group evaluates whether the response resolves the concern.

**The close**: one of three outcomes is documented:
- **Proceed**: the design is approved, possibly with minor specified changes.
- **Revise and re-review**: specific changes are required before approval.
- **Reject**: the design needs fundamental rethinking; specific reasons stated.

Any other outcome — "continue the discussion," "good conversation," "lots to think about" — is a failure. The review produced no actionable output.

### Facilitating content you also hold opinions about

The hardest situation in a design review is when the facilitator is also a technical authority in the room — the head of engineering facilitating a review of an architectural decision they have a view on, or the tech lead facilitating a review of a design in their domain.

This is a genuine conflict of interest between the facilitation role (neutral, drawing out all perspectives, not anchoring the group) and the participant role (having and sharing a technical opinion).

The options:

1. **Separate the roles explicitly.** Assign someone else to facilitate. The technical authority participates as a contributor, speaking last, after all other input has been gathered. This is the cleanest solution.

2. **Facilitate the input-gathering phase, then participate in the discussion phase.** "I'm going to facilitate us through the concerns round. Then I'll share my own perspective." This works if you genuinely withhold your opinion until after others have spoken.

3. **Disclose the conflict.** "I have a strong view on this, and I want to make sure that doesn't shut down other perspectives. I'm going to consciously hold back and ask for everyone else's view first." Naming the tension reduces its effect.

What does not work: facilitating while signaling your opinion through questions, facial expressions, or body language. The group will read your signals and anchor on them, producing the appearance of diverse input without the substance.

### Technical discussions: keeping them productive

Technical discussions (architecture debates, tradeoff conversations, technology choices) share the design review's failure modes but without the structure of a written proposal to anchor them.

Common failure modes:

**The whiteboard spiral**: the discussion expands outward into adjacent technical territory, never returning to the original question. An hour passes; the original question is unresolved.

Fix: write the specific question on the whiteboard before the discussion starts. "We are deciding: PostgreSQL or MongoDB for the panel response store. The factors are: query complexity, write volume, team familiarity, operational complexity." Every tangent can be evaluated: is this relevant to the question on the board?

**The seniority anchor**: the most senior technical person speaks first, and the discussion becomes an elaboration of their view rather than an independent evaluation of the options.

Fix: write opinions independently before speaking them. Ask each person to write their assessment (which option, and why) before verbal discussion begins. The written opinions create a set of starting positions that are not anchored on the first voice.

**The depth trap**: the discussion goes deep on one technical concern — a specific edge case, a particular implementation detail — at the expense of a broader evaluation.

Fix: name the depth trap when it happens. "We've been on this point for ten minutes. Is this point decisive, or are there other concerns we should surface first?"

### The panel-company example

At a research panel company, the team is reviewing a proposed change to the PII handling architecture — moving from field-level encryption to row-level security in the database. This affects every team and has compliance implications.

Bad review: the architect presents for thirty-five minutes. Two engineers ask implementation questions. The compliance lead says at minute fifty-two that she is not sure this satisfies the GDPR requirements for purpose limitation. The meeting ends without resolution.

Good review: the doc is shared forty-eight hours ahead. The compliance lead is explicitly asked to come with the regulatory requirements she needs the design to satisfy. The facilitator opens with a five-minute framing and then runs a concerns round. The compliance concern comes up first, as the highest-priority item. The group spends thirty minutes resolving it — the architect modifies the proposal in real time to add a purpose-limitation field. The remaining twenty minutes address the two next-priority concerns. The review closes with "proceed with the modification to add purpose-limitation field" and an owner named.

---

## The Workflow

**Design review setup:**
1. Share the doc at least forty-eight hours ahead with a specific ask: "Come with one question not answered in the doc and one risk you think is underweighted."
2. Separate the author role from the facilitator role if possible.
3. Set the expected output explicitly in the invite: the review will produce "proceed," "revise and re-review," or "reject."

**During the review:**
1. Author gives a three-to-five minute framing (problem, key tradeoff, what they need from reviewers). Then stops.
2. Concerns round: each person states one concern or question. No responses. All written down.
3. Prioritize: which concerns are most critical?
4. Structured discussion of each concern, with time boxes.
5. Close: name the output explicitly.

**Technical discussion setup:**
1. Write the specific question on the board before starting.
2. List the decision factors.
3. Collect written opinions before verbal discussion.
4. Time-box and monitor for the whiteboard spiral and depth trap.

---

## Produce the Artifact

The handle for this lesson is facilitating a design review where you are not the author. Afterward, write:

```markdown
## Design Review Output

**Design reviewed:** [title or brief description]
**Date:** [date]
**My role:** Facilitator (not author)

**Concerns surfaced (concerns round output):**
1. [concern, from whom]
2. [concern, from whom]
...

**Top-priority concern addressed:**
[What was the concern? How was it resolved?]

**Outcome:** Proceed / Revise and re-review / Reject

**Specific next steps:**
- [if proceed: what changes, if any, and who implements]
- [if revise: what specifically must change and who decides when it's ready]
- [if reject: what fundamental problem must be re-approached]

**Open questions deferred:**
- [question, owner, deadline]

**What I noticed about facilitating content I had opinions about:**
[one paragraph of honest reflection]
```

---

## Pitfalls

**Pitfall 1: The walkthrough masquerading as a review**

The tell: the review consists of the author reading the doc and answering questions. The group has not engaged with the material before the meeting. The meeting ends with no decision.

Fix: make the pre-read genuinely mandatory. If key reviewers have not read the doc, reschedule rather than run a walkthrough. The forty-eight-hour read-ahead is the precondition for a real review.

---

**Pitfall 2: Approval as a rubber stamp**

The tell: reviews are scheduled as a formality. The design is already being implemented. Nobody is willing to say the design has problems because it would delay work that is already in progress.

Fix: schedule reviews before implementation begins, not after. A review of a completed implementation is archaeology, not engineering. If the organization treats reviews as post-hoc, the solution is upstream: make the review a gate, not a ceremony.

---

**Pitfall 3: Undefined output**

The tell: the review ends with "great discussion" and the author is not sure if they have approval to proceed.

Fix: the three-outcome model (proceed / revise and re-review / reject) must be stated at the open and produced at the close. Anything other than one of these three is not a design review output.

---

## Terms Used

- **Concerns round**: A structured facilitation move in which each reviewer states one concern before any responses are given — surfaces all issues before discussion anchors on any one.
- **Walkthrough**: The anti-pattern in which the author reads the design to the reviewers rather than facilitating a structured critique.
- **Design review outcome**: Proceed, revise and re-review, or reject — the three valid outputs of a design review.
- **Seniority anchor**: The tendency for a room's technical discussion to converge on the senior person's view before independent views are expressed.
- **Written pre-commit**: The practice of having each participant write their assessment before verbal discussion, to prevent anchoring.

---

## Going Deeper

**Read:** The [Design Docs & ADRs](../../design-docs-adrs/_index.md) guide in this corpus covers how to write designs worth reviewing. The quality of the review is bounded by the quality of the document.

**Practice:** Attend a design review as a pure facilitator — no opinions, just process. Notice how different the output is from a review where the facilitator also participates.

**Bridge to L08 — The Recurring 1:1:**

Design reviews are called for a specific purpose. L08 covers the opposite: the 1:1, which is the most personal and most consistently under-leveraged recurring meeting. The facilitation principles are the same — purpose, structure, close — but the dynamics are entirely different.
