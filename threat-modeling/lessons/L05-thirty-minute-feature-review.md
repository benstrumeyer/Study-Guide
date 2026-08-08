# The 30-Minute Feature Threat Review

> **Threat modeling as a habit, not an event**: A time-boxed, right-sized review run as part of normal design work that produces a short threat-to-decision list — not a report, not a ceremony, and not a burden.

**Tier:** Intermediate  ·  **Lesson handle:** An actual timed 30-minute review on one feature: a one-page sketch plus a threat-to-decision list where each line gives the threat, rough severity, and decision (fix now / fix later / accept / N/A), with a note on how the review was right-sized.

---

## Intuition

Think about the pre-flight checklist a commercial pilot runs before every departure. It is not an annual airworthiness inspection. It is not a months-long engineering audit of the aircraft's structural history. It is a focused, disciplined sweep of the things that matter right now, for this flight, in this configuration. It takes minutes, not days. It runs every time — not once at the aircraft's birth and then never again. The pilot does not try to verify every rivet. They hit the checklist, confirm the critical items, note anything that needs follow-up, and then fly. The value comes entirely from the habit, not from the occasional heroic thoroughness.

That is the mental model for the feature threat review.

A code review works the same way. Nobody dreads a code review the way they dread a security audit. Code reviews are fast because they are scoped — one pull request, right now, with a specific question: does this change do what it claims, and does it introduce obvious problems? They are not an attempt to re-examine the entire codebase. Their value is exactly the habit and the lightweight ritual, not comprehensive perfection. You do not need a facilitator, a conference room, a multi-page report, or an executive summary. You need a few minutes of deliberate attention, a place to capture what you found, and the discipline to stop when time is up.

The threat review you are learning in this lesson is that kind of thing. It sits alongside the code review and the design doc, not in a separate "security lane" that requires special scheduling and sign-off. It runs on features as you design them, before code gets written. It uses the skills from the four rungs below: the data-flow sketch from rung 2, the STRIDE vocabulary from rung 3, and the attacker personas from rung 4. Rung 5 is about snapping those three things together into a repeatable, timed, right-sized motion — and learning the discipline of when not to apply it.

The contrast to keep in mind is between a pre-flight checklist and an annual airworthiness audit. The audit has its place. A once-a-year deep inspection by specialists finds things a daily checklist would never catch. But the audit cannot replace the checklist, and the checklist cannot replace the audit. They serve different purposes at different timescales. Your feature threat review is the checklist. A penetration test or a formal threat model of an entire product is the audit. Confusing the two — trying to make every feature review exhaustive, or skipping feature reviews because a pen test is scheduled for next quarter — is the central failure mode this lesson is designed to prevent.

---

## What's actually happening

### The repeatable shape

A feature threat review has a fixed skeleton. You run through the same motions every time, in the same order. This predictability is a feature, not a constraint — it is exactly what makes the review fast. When you internalize the shape, you stop wondering "what should I be doing right now?" and just do it.

The skeleton is: **sketch the flow, mark the boundaries that matter, STRIDE those boundaries with your personas in mind, write a threat-to-decision line for each threat you surface, flag anything that needs a second look, and stop.** That is the whole thing. Each step is short. The goal of step one is not a perfect diagram — it is a shared picture good enough to reason from. The goal of the STRIDE step is not to enumerate every possible attacker action — it is to break blank-page paralysis and generate a handful of concrete, plausible threats. The goal of the capture step is decisions, not documentation.

The output is a list that looks like a small table: threat, rough severity, decision. Three columns. It fits on half a page. Printed out, it would not impress anyone at a compliance meeting. That is a feature. The threat-to-decision list is not for compliance. It is for the engineer writing the code tomorrow morning. It answers the question: "Given what we found in the review, what are we actually going to do?" Every line resolves to one of four dispositions: fix now, fix later, accept, or N/A (meaning the threat does not actually apply once you reason through it). If a threat is on the list and has a decision, the review did its job for that threat. If a threat is on the list and has no decision, it is still open — which is fine as long as it is flagged for follow-up as a revisit item.

### Solo vs. one or two colleagues

You can run a feature threat review alone, and there is genuine value in doing so. Solo review forces you to articulate assumptions you would otherwise leave implicit. The act of drawing the sketch and walking through STRIDE, even in your own head, surfaces things that passive reading of a spec would not.

That said, a pair or a small group of three is usually better, for a specific reason: diversity of perspective. You have blind spots in what you built or what you are planning to build. A colleague who was not part of the design will immediately notice a boundary you glossed over, or will ask "wait, who controls that input?" in a way that opens a line of thinking you had closed prematurely. The personas from rung 4 partially substitute for this — thinking from the point of view of an insider threat or a supply-chain attacker when you are a developer thinking about normal users is a deliberate perspective shift — but another human is still more effective.

The key constraint is that "one or two colleagues" means one or two. A feature threat review does not scale to a committee. The moment you have five or more people in the room, you have a meeting, and meetings have dynamics — status, deference, tendency to drift toward what the most senior person thinks, tendency to produce minutes rather than decisions. Keep it small, keep it informal, and keep the timer running.

### Output is decisions that shape code, not a filed report

This deserves its own section because it is the thing most people get wrong coming from enterprise security backgrounds where every activity produces an artifact that goes into a system of record. The threat-to-decision list is not a report. It is not filed. It is not emailed to a security team for review. It does not require sign-off. It is working material, like a design doc comment thread or a whiteboard photo. Its value is entirely in how it changes what gets coded.

The practical test is this: if you cannot point to a line of code, a ticket, or a conscious decision that was influenced by the review, the review produced no value — regardless of how thorough it was. A beautifully formatted five-page threat model that sits in a shared drive and is never consulted again is worth less than a scrawled half-page that caused one engineer to add an authorization check they would otherwise have omitted.

This means the right home for the output is wherever the team's work actually lives. For most teams, that is a ticket in the project tracker (for "fix now" and "fix later" decisions), a note in the design doc or the pull request description (for "accept" decisions with rationale), and a mention in code review (for "N/A" items that might confuse a reader). The threat-to-decision list does not need to be a standalone document; it can be a section at the bottom of the design doc, or a comment on the issue that triggered the review.

### Timing it in the design phase before code calcifies

The design phase has a specific economic property: changes are cheap. Before a line of code is written, a decision costs a conversation. After the code exists, the same decision costs a rewrite, which may mean untangling assumptions that have already spread to other parts of the system. After the code ships to production, the decision may cost a security incident, a breach notification, customer churn, or regulatory scrutiny.

This is not a novel observation — it is the foundational argument for designing security in (rung 1). But it has a concrete implication for when to run the feature threat review: the review must happen before implementation begins, not after. "Before" means when there is still a design doc or a spec or at minimum a sketch of what the feature will do. Running the review on a pull request is better than nothing, but it is already compromised — if the review surfaces a structural problem, the author has to throw away work, which creates psychological resistance to acting on the finding.

The right trigger is the same trigger that sends you to write a design doc: "I am about to build something." When that thought arises, run the review. If the feature is small enough that you would not write a design doc, the review is proportionally lighter — but it still happens before you write the code, not after.

### Right-sizing — matching depth to the change

Not every change deserves a 30-minute review. This is critical to the health of the practice. If you apply full scrutiny to a copy tweak — changing the label on a button from "Submit" to "Continue" — you are training your team to resent the practice. They will start to see it as bureaucratic overhead, and they will route around it, which is worse than not having it at all.

Right-sizing is a judgment about the threat picture of the change. The questions to ask are:

**Does this change introduce a new external input?** A new API endpoint, a new file upload capability, a new webhook receiver, a new form field that writes to the database — these all expand the attack surface. They get the full review.

**Does this change touch authentication or authorization logic?** Auth is where the most consequential mistakes live. Any change that affects who can do what, how identity is established, how sessions are managed, or how access tokens are issued or validated gets the full review. No exceptions.

**Does this change introduce a new data store or a new integration with an external system?** New data stores create new information disclosure and tampering surfaces. New integrations with third-party services introduce trust assumptions. Both warrant review.

**Does this change cross a trust boundary in a new way?** If the change adds a new path by which attacker-controlled data can reach a privileged process or a data store, review it.

If the answer to all of those is no — if the change is internal refactoring, a dependency version bump with no API changes, a UI copy edit, a documentation update, a configuration change to an existing well-understood variable — then the review is a shrug. You note that you thought about it and found nothing, and you move on. The 30-minute ritual is reserved for changes that actually move the threat picture.

```mermaid
flowchart TD
    A["Change about to ship"] --> B{"New external input?"}
    B -- Yes --> F["Full 30-minute review"]
    B -- No --> C{"Touches auth or authz?"}
    C -- Yes --> F
    C -- No --> D{"New data store or integration?"}
    D -- Yes --> F
    D -- No --> E{"Crosses a trust boundary in a new way?"}
    E -- Yes --> F
    E -- No --> G["Explicit shrug:<br/>note it, move on"]
```
*Right-sizing is a small decision procedure, not a gut call — four questions decide whether the full review runs.*

### The discipline of what NOT to do

The failure modes of a lightweight review are not that it misses things — it will always miss things, and that is acceptable. The failure modes are that it stops being lightweight.

**Exhaustiveness creep.** The impulse to be thorough is professionally admirable and tactically destructive in this context. The moment you start saying "let me just check one more thing," you have broken the contract with the timebox. A review that took three hours is not a better review — it is a review that will not happen next time because the team learned it costs three hours.

**Rat-holing.** A close relative of exhaustiveness creep. You surface an interesting threat, and instead of capturing it in the list and moving on, you spend 20 minutes discussing its mechanics, its exploit scenarios, its relationship to three other features, and the theoretical mitigations. The threat does not become more actionable for any of this. Write it down, assign a rough severity, write the decision, and move forward. If it is genuinely complex, the right outcome is a revisit item — a flag that says "this one needs more thought, here is why, here is who will think about it."

**Ceremony accumulation.** A feature threat review is not a standing meeting. It does not have minutes. It does not have a recurring calendar event with a fixed attendee list. The moment it becomes a scheduled recurring ceremony, it starts accumulating the dysfunctions of meetings: attendance for appearance's sake, decisions made to satisfy the process rather than to address the threats, and eventual ritualization where everyone fills in the template without thinking. The review should be triggered by the work, not by the calendar.

**Over-application to trivial changes.** Covered under right-sizing above, but worth naming as a distinct discipline failure. Teams that apply the full review to every change, regardless of threat picture, quickly have a team that has learned "threat review = friction" and optimizes to route around it.

**Producing a report instead of decisions.** This was touched on under "output," but it is worth naming as a discipline failure specifically. The signal is when you find yourself writing prose — "in this section we describe the potential threats to the authentication subsystem" — rather than making decisions. Prose is for design docs and post-mortems. The threat-to-decision list uses a table, not paragraphs, because a table forces you to commit to a row: threat, severity, decision. If you cannot fill in the decision column, the review is not done.

**Doing it after the code is written.** Also covered above, but the discipline version is: if someone sends you a pull request and says "can you threat model this for me?", the correct response is "I will, but let's also talk about doing this earlier next time — what I find here we may not be able to act on cleanly." Review the PR, do your best, but treat the timing as a process debt to address, not as the intended workflow.

---

## The workflow (copy this)

This is the repeatable motion. Run it every time, in this order. The annotations explain the why; once internalized, you only need the steps.

**1. Set a timer for 30 minutes.**
The timer is not motivational. It is structural. It tells you that exhaustiveness is not the goal. When the timer goes off, you stop — with whatever you have. The discipline of stopping is as important as the discipline of starting.

**2. Sketch the flow for this feature.**
Draw the data-flow diagram at the feature level, not the system level. You do not need to re-draw the entire system. Draw only what changes or what the feature touches: the new endpoints, the new process, the data stores it reads or writes, the external entities it interacts with. Use the four element types from rung 2 (external entity, process, data store, data flow) and draw them quickly — boxes and arrows, labels, nothing polished. If you are on a whiteboard, take a photo. If you are in a text document, ASCII boxes are fine. The sketch does not need to be pretty; it needs to be good enough to point at and say "the threat lives here."

**3. Mark the boundaries that matter.**
Look at your sketch and draw the trust boundaries — the lines that separate zones of control. For a feature review, the boundaries that matter are: where user-controlled data enters your system, where your system talks to external services, where one service talks to another service with different trust, and where privilege levels change. Circle or underline these on the sketch. These are where you will spend your STRIDE attention. Internal function calls between code you own and control are usually not worth marking unless there is a meaningful privilege difference.

**4. STRIDE the boundaries that matter, with your personas in mind.**
For each marked boundary, run through the STRIDE categories. You do not need to generate a threat for every category at every boundary — you need to think about each category and either produce a concrete threat or consciously dismiss it. Keep your attacker personas from rung 4 in mind as you do this: which persona would attempt each threat, and is that persona realistic for this feature? An insider threat might be very relevant for an admin feature; an anonymous internet attacker is the right lens for a public API endpoint. A supply-chain attacker matters when you are adding a new third-party dependency. Use the personas to filter out implausible threats quickly and to make the plausible ones concrete.

For each concrete threat you surface, write a one-line description: "An unauthenticated caller can POST to /api/export and trigger a database dump because the endpoint does not check the session." That specificity — actor, action, target, mechanism — is what makes the threat actionable. Vague worries ("someone could abuse the export feature") do not belong in the list.

**5. Write the threat-to-decision lines.**
For each concrete threat, write a row in the table: threat description, rough severity (high / medium / low — three buckets, not a number), and decision (fix now / fix later / accept / N/A). You do not need a precise severity score. High means: if this is exploited, the damage is significant and the attacker does not need unusual skill or access. Low means: exploitation requires effort or access that is unrealistic for any plausible attacker, or the damage is contained. Medium is everything in between. At this rung, you are not yet doing systematic likelihood-times-impact ranking — that is rung 6. You are making a quick judgment that is good enough to drive a disposition.

The decision column is non-negotiable. Every row must have a decision. If you genuinely cannot decide right now, the decision is "revisit item — [reason] — [who will revisit]." That is still a decision.

**6. Flag revisit items.**
Some threats will surface something you cannot resolve in 30 minutes — a genuine architectural question, a dependency whose behavior you need to verify, a threat that requires input from someone not in the room. Flag these explicitly. A revisit item is not a failure; it is honest accounting. Write down what the item is, why it is deferred, and who is responsible for resolving it and by when. Without those three pieces, revisit items die in the list.

**7. Stop at the buzzer.**
When the timer goes off, stop. If you are mid-STRIDE on a boundary, note where you are ("stopped mid-review, covered boundaries 1 and 2, boundary 3 untouched — low risk based on sketch") and finish the decision list for what you did cover. An incomplete review of the high-risk parts of a feature is more valuable than no review, and significantly more valuable than a three-hour review that exhausted everyone and produced a report nobody will read.

---

## Produce the artifact

Copy this template for your review. Fill it in during the 30 minutes. The sketch goes in the first section (photo, ASCII, or link to a drawing tool). The table is the output.

```
# Feature Threat Review — [Feature Name]
Date: [YYYY-MM-DD]
Reviewer(s): [names]
Timer: 30 min  |  Actual time used: [X min]
Right-sizing note: [Why this feature warranted a full review, or what triggered it]

---

## Sketch

[Paste photo, ASCII diagram, or link to drawing]

Key trust boundaries marked:
- Boundary 1: [description, e.g. "public internet → API gateway"]
- Boundary 2: [description, e.g. "API service → payment processor webhook"]
- Boundary 3: [description, e.g. "user session → admin endpoint"]

---

## Threat → Decision List

| # | Threat (actor · action · target · mechanism) | Severity | Decision |
|---|----------------------------------------------|----------|----------|
| 1 | [e.g. Unauthenticated caller POSTs to /export, no session check] | High | Fix now — add auth middleware before merge |
| 2 | [e.g. Attacker submits oversized payload to /upload, no size limit] | Medium | Fix now — add Content-Length cap in handler |
| 3 | [e.g. Logged export events can be deleted by the triggering user] | Medium | Fix later — ticket #TBD, owner: [name] |
| 4 | [e.g. Export filename echoed into response header unescaped] | Low | Fix later — ticket #TBD |
| 5 | [e.g. Supply-chain attacker on csv-parser library] | Low | Accept — library is widely used, pinned, scanned in CI; residual risk acknowledged |
| 6 | [e.g. Insider exfiltrates bulk export] | Medium | Revisit — need to confirm audit log coverage; [name] to verify by [date] |

---

## Revisit Items

- [Item 1]: [what, why deferred, owner, due date]
- [Item 2]: ...

---

## What was NOT covered (scope boundary)

[e.g. "Did not review the downstream consumer of the export file — out of scope for this feature review"]
```

A few notes on using this template:

The "right-sizing note" forces you to say explicitly why you ran the full review. This is useful in two directions: it reminds you that the review was justified (not just habit), and it creates a record that can be pattern-matched later to refine your right-sizing heuristics.

The "what was NOT covered" section is not an apology. It is a scope statement. It tells any future reader exactly what the review did and did not examine, which prevents the document from being used as evidence that areas outside the scope were reviewed.

The threat descriptions should be specific enough that an engineer who was not in the room can read the line and understand what to fix. "Authentication weakness" is not a threat description. "An attacker who obtains any valid session token can access any user's export, because the export endpoint checks only that a session exists and not that the session belongs to the requesting user" is a threat description.

---

## Pitfalls

**Pitfall 1: Exhaustiveness creep — "let me just check one more thing"**
The tell: the timer has gone off and you are still generating threats. Or the review has expanded to cover not just the new feature but three adjacent services "while we're at it."
Fix: Trust the timebox. The review's value is the habit of doing it every time, not the completeness of any single instance. A review that misses some threats and takes 30 minutes beats a review that covers everything and takes three hours — because the 30-minute version will run again next sprint, and the three-hour version will not. When you feel the pull to keep going, ask: "Is what I'm about to check more valuable than ensuring we do this review again next time?" Usually the answer is no.

**Pitfall 2: Rat-holing on an exotic threat**
The tell: ten minutes have passed and you are still discussing one threat — its theoretical exploit chain, whether a nation-state actor would bother, what the exact payload would look like.
Fix: Write the threat down, assign a severity, assign a decision, and move on. The purpose of the review is not to fully understand every threat; it is to make a decision about each one. If a threat requires extended analysis to decide on, that analysis is a separate piece of work — make the decision "revisit item" and keep moving. Rat-holing is often a proxy for anxiety about getting the decision wrong; the antidote is accepting that an imperfect decision made now is better than a perfect decision made never.

**Pitfall 3: Letting it become a standing meeting with minutes**
The tell: someone books a recurring calendar event called "Threat Review" with a fixed attendee list and a rotating agenda. Attendees start showing up having not read the feature spec. Someone starts taking notes in a shared doc called "Threat Review Minutes."
Fix: Feature threat reviews are triggered by work, not by the calendar. If you find yourself in a standing meeting, cancel it. Establish instead that any engineer designing a new feature is responsible for running a review before implementation begins and sharing the threat-to-decision list in the design doc or PR. The accountability is individual and work-triggered. Recurring ceremonies drift toward security theater with startling speed.

**Pitfall 4: Applying the full review to trivial changes**
The tell: someone has applied the full 30-minute review template to a change that renames an internal variable or fixes a typo in an error message. Engineers start complaining that "threat modeling takes forever." PRs sit unreviewed because nobody wants to spend 30 minutes on a one-line fix.
Fix: Right-size explicitly. Establish with your team a short list of change types that trigger a full review (new external input, auth change, new data store, new external integration) and change types that do not. Make the no-review path explicit and documented — "this change does not cross any trust boundaries and introduces no new inputs; threat review: N/A" is a valid and complete threat review for a trivial change. The explicit N/A is important because it shows the decision was made, not skipped.

**Pitfall 5: Producing a report instead of decisions**
The tell: the output of the review is several paragraphs of prose describing the threat landscape, with recommendations and risk commentary but no column that says "fix now" or "accept." The document sounds authoritative but contains no commitments.
Fix: Force the decision column. If you cannot write a word in the decision column — "fix now," "fix later," "accept," "N/A," or "revisit" — the review is not done. Prose descriptions of threats are useful context, but they are not decisions. A threat with a decision is actionable; a threat with a description and a recommendation is still open. The table format enforces this: you cannot write a row without filling in every column.

**Pitfall 6: Running the review after the code is written**
The tell: a developer submits a pull request and adds "here is the threat model I did" in the description. The threats identified require architectural changes — but the code is already written, tested, and the developer has moved on mentally.
Fix: Establish the expectation that the review happens in the design phase, attached to the design doc or the spec, not in the PR. When a review does arrive late, run it anyway — finding a problem late is better than not finding it — but note the timing explicitly and use it as a coaching moment. The question to ask is: "What would have needed to be true for this review to happen two weeks ago?" Usually the answer involves making the review a lighter, more habitual motion rather than a heavy ritual that gets scheduled separately.

---

## Terms used

- **Feature threat review**: A lightweight, time-boxed threat-modeling session run on a single feature as part of normal design work, producing decisions rather than a report.

- **Timebox**: A fixed time limit (such as 30 minutes) that keeps a review fast and forces prioritization. The timebox is not a target to hit; it is a ceiling not to exceed.

- **Threat-to-decision**: The capture format of a lightweight review, recording each threat alongside the decision made about it (fix now, fix later, accept, N/A, or revisit). The decision column is what makes the list actionable.

- **Right-sizing**: Matching the depth of a review to the change — heavy scrutiny for new inputs or auth changes, a glance or explicit N/A for trivial edits. Right-sizing is a judgment, not a formula.

- **Design phase**: The point in development, before code is written, where threat-model decisions are cheapest to act on. The design phase is the intended home of the feature threat review.

- **Revisit item**: A threat or decision deliberately deferred for later reconsideration, with an explicit owner and date. A revisit item is not a failure; it is honest accounting.

- **Security theater**: Security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk. Standing threat-review meetings with no connection to work-in-progress are a common form of security theater.

- **Facilitator**: The person who runs the clock, keeps the review moving, prevents rat-holing, and ensures every threat gets a decision rather than a discussion. In a solo review, you play this role for yourself.

- **STRIDE**: The mnemonic prompt set of six threat categories (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) used at step 4 to generate concrete threats from the sketch and boundaries.

- **Trust boundary**: A line marking where data or control crosses from one zone of trust into another. The boundaries marked in step 3 are where STRIDE attention is concentrated.

- **Attacker persona**: A named, characterized adversary (with motivation, capability, and access) used to scope STRIDE to realistic threats and filter out implausible ones.

- **Concrete threat**: A threat phrased as a specific attacker action against a specific element — who does what to which element and how — so it can be ranked and decided upon.

- **Disposition**: The chosen response to a threat: fix now, fix later, accept, or N/A in the context of the feature review. Rung 7 will expand this vocabulary to mitigate, eliminate, transfer, and accept with explicit owners and rationale.

- **Scope statement**: The explicit declaration of what the review covered and what it deliberately left out, written in the "what was NOT covered" section. A scope statement prevents the document from being misread as evidence of comprehensive review.

---

## Going deeper

**Read:**
- The Threat Modeling Manifesto (threatmodelingmanifesto.org) is short, opinionated, and worth reading in full. Its core claim — that the output of threat modeling is decisions, not documents — is the philosophical foundation of this lesson.
- Adam Shostack's writing on "lightweight threat modeling" and "agile threat modeling" describes the evolution from heavy, infrequent models toward the habitual, right-sized reviews this lesson teaches. His framing of "when, what, why, how" maps cleanly onto the workflow here.
- OWASP's Threat Modeling Cheat Sheet covers practical guidance on running threat models in engineering teams, with attention to the tradeoffs between lightweight and comprehensive approaches.

**Practice:**
- Run the full workflow on a feature you are designing right now. Set a real timer. Do not skip the sketch. Fill in every row of the table, including the decision column. Note how long it actually took and where the time went.
- Run a second review on a different feature, this time with one colleague. Compare what each of you surfaced independently before discussing. The delta — the things your colleague saw that you missed, and vice versa — is a direct measure of the blind-spot problem that solo reviews cannot fully address.
- Look back at a feature you built in the last few months. Draw the sketch now, mark the boundaries, run STRIDE. What do you find? How expensive would it be to address anything significant now versus during design?

**Bridge to rung 6:**
The threat-to-decision list you have just produced assigns a rough severity (high/medium/low) by intuition. That intuition is often good enough to make a fix-now decision obvious, and it will always make the true low-severity items obvious. But the middle band — the medium-severity items where "fix later" and "accept" are genuinely close calls — is harder. Which medium threats deserve a ticket this sprint versus next quarter versus an explicit acceptance? The answer requires reasoning about likelihood and impact with slightly more structure than gut feel.

Rung 6 introduces qualitative banding — a lightweight, explicit framework for scoring likelihood and impact in coarse buckets and multiplying them into a priority tier. It does not add false precision; it adds shared vocabulary so two engineers discussing the same threat reach the same priority without arguing. The threat-to-decision list you produce at rung 5 is the raw input. Rung 6 shows you how to rank it so effort goes where it matters most.
