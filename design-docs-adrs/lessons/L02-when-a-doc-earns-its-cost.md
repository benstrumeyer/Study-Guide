# L02 — When a Doc Earns Its Cost

> **The best design doc is sometimes the one you decided not to write**: before you open a blank document, ask whether this decision is worth the multiplied cost of writing and reading it — and let three signals answer honestly.

**Tier:** Beginner  ·  **Lesson handle:** A sort of 8–10 real recent decisions into doc-worthy vs not, each tagged with the one signal — irreversibility, reach, or contention — that decided it.

---

## Intuition

Think about a meeting. Not a good meeting — just a meeting. Someone schedules it, twelve people accept, calendars fill up, and everyone shows up somewhat prepared and somewhat not. The meeting takes an hour. That is not one hour spent. That is twelve hours of human attention consumed, plus the switching cost of everyone coming in and out of flow. A meeting has to clear a bar proportional to what it costs, and that bar scales with the headcount in the room.

A design doc is the same arithmetic, but the denominator is hidden. When you write a doc, you see the cost to you: the hour or three you spend drafting, revising, cleaning up. What you do not see as vividly is the cost to everyone who reads it. If six engineers read a two-thousand-word doc, each spending twenty minutes, you have spent two hours of your time to consume two hours of theirs. The doc cost four hours total, minimum. A longer doc read by a larger audience over multiple review cycles can easily cost twenty or thirty hours of collective attention. That is a real expenditure. It comes out of real work.

This does not mean do not write docs. It means a doc must clear a bar, and the bar is this: the cost of writing and reading it must be less than the cost of not writing it. The cost of not writing it is some mixture of: making the wrong decision silently, re-litigating the same argument every few months, new team members inheriting a choice with no explanation of why it was made, or a future incident revealing that nobody knew a constraint existed. Those costs are also real. They are just quieter and more diffuse, which makes them easy to undercount.

The skill this lesson teaches is that gating decision — the moment before you open a new doc where you ask: does this decision actually owe us a document? Three signals tell you yes. Several signals tell you no. And two failure modes bracket the dial.

---

## What's Actually Happening

### The core tradeoff

Every documentation decision is a bet. You are betting that the future costs of not having a record — rediscovery, miscommunication, lost context, repeated argument — will exceed the present and future costs of creating and maintaining one. This is a genuine tradeoff, not a question with an obvious answer. Getting it right means developing an instinct for when documentation pays and when it is expensive theater.

The costs of writing a doc are front-loaded and visible:
- Your time drafting
- Reviewer time reading and commenting
- Time in review sync or async comment threads
- Ongoing cost of keeping it from going stale

The costs of not writing a doc are back-loaded and invisible until they land:
- Engineers re-derive the same constraints when they revisit the area
- A new hire makes a decision that contradicts an old one, triggering an incident that nobody can fully explain because nobody remembered the original reasoning
- Two teams disagree about an interface contract that was "obviously" agreed verbally somewhere, sometime, by someone who may or may not still be at the company
- A post-mortem surfaces a constraint nobody knew, and the implicit question in the room is "why didn't anyone write this down"

Neither side of the ledger is fake. The question is which side is larger, for this specific decision, right now.

### The three signals that say "this doc is owed"

These three signals are not a checklist where all three must be true. Any one of them, if strong enough, is sufficient to tip the balance toward documentation.

**Signal 1: Irreversibility (the one-way door)**

Some decisions can be revisited cheaply. You pick a variable name, you change it later in an afternoon. You choose an internal folder structure, you move files, you update imports, done. These decisions are two-way doors: you can walk back through them without serious pain.

Other decisions are one-way doors. Once you have shipped a public API contract and external consumers have integrated against it, changing the signature breaks them. Once you have migrated a production database from one schema to another, rolling back is a multi-step, risky, potentially data-lossy operation. Once you have chosen a third-party vendor and built a significant system on their primitives, switching costs are enormous. Once you have committed to a particular wire protocol between distributed services, changing it requires coordinating deployments across many teams simultaneously.

One-way doors earn a doc even when the decision feels obvious and uncontested right now. The problem is not whether the decision is clear today. The problem is that in twelve months, when someone asks "why did we choose this," or when a new constraint makes you wonder if you can revisit it, the absence of a record forces expensive archaeology — reading old code, pulling Slack threads, hunting down the three people who might remember the conversation. That archaeology costs more than the doc would have. And sometimes the archaeology fails: the original reasoning is simply lost, and you are left either trusting an undocumented choice or re-deciding it with incomplete information.

A useful mental check: "If we wanted to reverse this in six months, how hard would that be?" If the honest answer involves coordinating more than one team, touching production data, breaking external interfaces, or requiring a multi-week migration project, the door is one-way enough to warrant a record.

**Signal 2: Reach (blast radius)**

Reach is about how many people or systems are affected by this decision, not as a headcount but as a blast radius. A decision that touches only your own code, that no other team depends on, that no external surface is affected by — that decision has low reach. A decision that determines how an API contract is shaped, and that three other teams will build integrations against, has high reach even if only two engineers are in the room when it is made.

Blast radius is the right frame because it captures something headcount misses: the severity and spread of the impact, not just the count of people. A decision affecting one team of forty people all working on the same surface might be local. A decision affecting four teams of five people each, all integrating against the same interface from different directions, has higher reach even though fewer people are involved.

Reach also includes temporal blast radius: decisions that will shape the work of people who are not yet hired, not yet on the project, not yet aware that this decision exists. If you are making a foundational architecture choice today that every engineer who joins the project for the next three years will inherit, that decision has enormous reach even if only two people are making it.

The reach signal says: when a decision's blast radius extends meaningfully beyond the people in the room making it, a doc closes the information gap between the people who decided and the people who will live with it.

**Signal 3: Contention (live disagreement or future auditor)**

Contention comes in two flavors, both of which earn a doc.

The first is live contention: there is actual disagreement in the room. Two reasonable engineers hold different views on the right approach, and both views have merit. When you make a decision under live contention without a doc, the minority position often resurfaces: the dissenting engineer mentions it again three months later, a new team member independently arrives at the same dissenting view and raises it as if it is fresh, or an incident prompts a post-mortem where someone says "we should have done it the other way." Without a record of why you chose what you chose and what the trade was, you are relitigating the argument from scratch every time it resurfaces. A doc converts the disagreement from a recurring argument into a settled record with a return address.

The second flavor is anticipated contention from a future auditor. Even if everyone in the room is aligned today, some decisions will attract "why did we do it this way?" scrutiny in the future — from a new engineer, a post-mortem reviewer, a compliance audit, a technical lead joining later, or your future self. These are decisions where the reasoning is non-obvious, where the constraints that drove the choice are not self-evident from the code, where someone looking at the outcome without context would reasonably wonder why the apparently-worse option was taken.

If you can imagine a specific future question — "why do we not use X for this?", "why did we pick this vendor over the obvious alternative?", "why is this service responsible for that concern?" — and the answer requires knowing context that is not in the code, that is a contention signal. The future auditor is real; the cost of not having a record is real; a doc prevents that cost.

```mermaid
flowchart TD
    D["New decision"] --> Q1{"One-way door?<br/>(hard to reverse in six months)"}
    Q1 -->|Yes| DOC["Doc-worthy"]
    Q1 -->|No| Q2{"Blast radius beyond<br/>this team or service?"}
    Q2 -->|Yes| DOC
    Q2 -->|No| Q3{"Live disagreement, or<br/>a future auditor's 'why'?"}
    Q3 -->|Yes| DOC
    Q3 -->|No| SKIP["Not doc-worthy"]
```

*Any one of the three signals firing strongly is enough to tip the decision toward writing something down.*

### The signals that say "this is overkill"

The absence of the three signals above is the primary indicator that documentation is overkill. If a decision is:

- **Reversible**: changing it later costs an hour or a day, not a week or a migration project
- **Local**: only your team or your service is affected, with no external integration points or dependencies
- **Uncontested**: everyone agrees, the reasoning is obvious from the code or context, and no future auditor would be confused

...then writing a doc creates cost without commensurate value. You spend two hours drafting a record of an obvious, local, cheap-to-revisit decision that nobody will ever need to consult. That time is genuinely lost.

The common mistake is writing docs for decisions that feel big to you in the moment but are actually local and reversible. Choosing between two libraries for an internal script that is not on any critical path. Deciding the naming convention for variables in a file only your team touches. Structuring the folder layout for a prototype nobody outside the team will run. These decisions might feel weighty while you are making them — you care about code quality, you want to do it right — but they do not clear the bar.

### The two failure modes

The dial runs from "document nothing" to "document everything," and both ends are broken.

**Document-nothing** looks like a team that operates entirely on tribal knowledge and Slack memory. Decisions get made in conversations, the reasoning lives in people's heads, and nothing is written down. This works for a while when the team is small, stable, and everyone was in the room. It breaks as soon as: anyone new joins, anyone leaves, the team splits across time zones, the team grows past the size where everyone was in every decision, or time passes far enough that memory fades. The failure mode is: every significant decision becomes archaeology. Engineers re-derive constraints that were already discovered. Disagreements recur because the original resolution left no record. New team members make choices that contradict established ones because they had no way to know. Incidents surface undocumented assumptions. The team is paying the cost of every decision repeatedly, because nothing was captured the first time.

**Document-everything** looks like a team that has made documentation into a liturgy. Every decision requires a design doc. Every choice requires sign-off. Every change requires an ADR entry. The process becomes the work. Engineers spend more time in review cycles on documentation than in the code itself. Docs proliferate so fast that nobody can keep up; most docs go unread because there are simply too many of them. The review process for docs becomes a rubber stamp because reviewers cannot give real attention to every document. Docs start to serve the writer's desire for cover — "I documented my decision, so I am not responsible for the outcome" — rather than genuinely helping readers. The team routes around the process: important decisions get made informally and documented after the fact, or not at all. The form of documentation exists; the function is absent.

Both failure modes arise from applying a blanket policy. "Always write a doc before any significant change" will over-document local reversible decisions. "Never slow down for docs" will under-document the one-way doors that shape the system for years. The right answer is neither always nor never. It is: calibrate per decision, using the three signals as your sensor.

```mermaid
flowchart LR
    A["Document-nothing<br/>(tribal knowledge only)"] -->|too little| C["Calibrated<br/>(three signals as sensor)"]
    C -->|too much| B["Document-everything<br/>(a doc for every decision)"]
```

*The dial runs between two failure modes; the three signals are what keep a team calibrated near the middle instead of drifting to either edge.*

### Why blanket policies fail

Teams that have been burned by under-documentation sometimes institute a "we always write a doc" policy as a corrective. This is well-intentioned but miscalibrated. The problem was not a missing policy — the problem was specific decisions being under-documented. The fix is developing judgment about which decisions, not requiring documentation for all of them.

Similarly, teams that have been burned by documentation overhead — where the process genuinely slowed them down without commensurate benefit — sometimes swing to "we just ship" cultures. This also overcorrects. The problem was over-documenting low-stakes decisions. The fix is raising the bar, not eliminating the practice.

Blanket policies are appealing because they eliminate the judgment call. You do not have to decide; you just follow the rule. But the judgment call is the point. Learning to make it well is the skill. A team that has internalized the three signals can make fast, consistent documentation decisions without a policy to consult — and that is more robust than any rule, because it handles novel cases the rule never anticipated.

### Skipping a doc you should write vs. writing one you should skip

These are not symmetric mistakes. Skipping a doc for a genuine one-way door is reckless. The decision has high blast radius, potentially affects everyone who will ever work on this system, and you are betting that the reasoning will stay recoverable forever through memory and archaeology. That is a bad bet. The cost of getting it wrong is paid by everyone who ever touches this code, potentially for years.

Writing a doc for a trivially reversible local decision is wasteful but not catastrophic. You spent two hours; the team spent two hours in review; the decision got documented. The outcome is fine, just expensive. Nobody will be harmed by the existence of the doc.

This asymmetry matters when you are in doubt. If you genuinely cannot tell whether a decision clears the bar, leaning toward writing a short doc is the lower-risk error. A lightweight record of a low-stakes decision costs you a couple hours. An absent record of a high-stakes decision can cost the team years.

The word "short" is doing work in that sentence. When in doubt, a brief record — context, options considered briefly, choice and why — is almost always the right hedge. The mistake is treating "write a doc" as meaning "write a twenty-page detailed design doc." The threshold for a short decision note is much lower than the threshold for a full design doc. Many decisions that do not warrant a full design doc do warrant a two-paragraph ADR entry.

---

## The Workflow (copy this)

This workflow takes roughly thirty to sixty minutes the first time you run it. After a few iterations it becomes a near-instant mental check.

**Step 1: List recent decisions.**

Pull up the last two or three weeks of work — your commit history, Slack, tickets, PR descriptions, meeting notes. Extract every decision that was made, no matter how small. You are looking for choices: "we decided to use X," "we chose Y over Z," "we agreed not to do W yet." Aim for eight to twelve decisions. Do not filter yet.

**Step 2: For each decision, ask the three signals.**

For each item on your list, work through three quick questions:

- **Irreversibility:** How hard would it be to reverse this in six months? (Easy / Moderate / Very hard)
- **Reach:** Who else is affected? Does the blast radius extend beyond this team and service? (Local / Cross-team / Cross-org or external)
- **Contention:** Was there disagreement? Would a future auditor reasonably ask "why"? (Clear and obvious / Some explanation needed / Strong "why" required)

You do not need to score these on a precise scale. You are pattern-matching: are any of these signals strong?

**Step 3: Sort into two buckets.**

For each decision, call it either "doc-worthy" or "not doc-worthy" based on whether any of the three signals fired strongly. If you are uncertain, lean toward doc-worthy but flag it.

**Step 4: For each doc-worthy decision, name the deciding signal.**

Write one line per doc-worthy decision: the decision itself, and the single signal that most clearly earns it a record. Often one signal dominates. Sometimes two are close — pick the one that would be most persuasive to a skeptic.

**Step 5: For decisions you called not-doc-worthy, gut-check one more time.**

Before closing the list, re-examine each not-doc-worthy call and ask: "If this decision turned out to be wrong, or if we revisited it in a year, would I wish we had written something down?" If the answer is yes, move it to doc-worthy. If the answer is genuinely no, leave it.

**Step 6: Act on the sort.**

For each doc-worthy decision, decide whether it needs a full design doc (for decisions still in progress or being made now) or a brief ADR entry (for decisions already made). Create the record. For not-doc-worthy decisions, close the loop and move on.

```mermaid
flowchart TD
    S1["1. List recent decisions<br/>(8-12 from last 2-3 weeks)"] --> S2["2. Apply the three signals<br/>to each decision"]
    S2 --> S3["3. Sort into doc-worthy<br/>or not doc-worthy"]
    S3 --> S4["4. Name the deciding signal<br/>for each doc-worthy item"]
    S4 --> S5["5. Gut-check the<br/>not-doc-worthy calls"]
    S5 -->|"reconsidered as doc-worthy"| S4
    S5 --> S6["6. Act, full design doc<br/>or brief ADR entry"]
```

*Step 5 is a loop-back, not a formality: a not-doc-worthy call that fails the gut-check moves back into the doc-worthy pile before you act.*

---

## Produce the Artifact

The artifact for this lesson is a doc-worthiness sort sheet. Here is a template you can copy into a text file, spreadsheet, or doc:

```
DOC-WORTHINESS SORT — [Date] — [Your name or team]

DECISION LIST
=============
List every decision from the last 2–3 weeks here, one per line.
(Example: "Chose PostgreSQL over MySQL for the new analytics store")

SORT RESULTS
============
For each decision, fill in one row:

Decision                          | Doc-worthy? | Deciding signal         | Notes
----------------------------------|-------------|-------------------------|-------
[Decision 1]                      | Yes / No    | Irreversibility /       |
                                  |             | Reach / Contention /    |
                                  |             | Not doc-worthy          |
[Decision 2]                      | Yes / No    | ...                     |
[Decision 3]                      | Yes / No    | ...                     |
[Decision 4]                      | Yes / No    | ...                     |
[Decision 5]                      | Yes / No    | ...                     |
[Decision 6]                      | Yes / No    | ...                     |
[Decision 7]                      | Yes / No    | ...                     |
[Decision 8]                      | Yes / No    | ...                     |
[Decision 9]                      | Yes / No    | ...                     |
[Decision 10]                     | Yes / No    | ...                     |

TOTALS
======
Doc-worthy: __ / __ decisions
Most common deciding signal: __________________

FOLLOW-UP
=========
Decisions needing a full design doc:  [list]
Decisions needing a brief ADR entry:  [list]
Decisions that can close as not-doc-worthy: [list]
```

A worked example row might look like:

```
Decision                          | Doc-worthy? | Deciding signal      | Notes
----------------------------------|-------------|----------------------|---------------------------
Chose to pin the auth service     | Yes         | Reach                | Three other services
to internal JWT format instead    |             |                      | will integrate against
of OAuth2 tokens for now          |             |                      | this; blast radius is wide
```

Or:

```
Decision                          | Doc-worthy? | Deciding signal      | Notes
----------------------------------|-------------|----------------------|---------------------------
Named the internal helper func    | No          | Not doc-worthy       | Local, reversible, obvious
`buildPayload` instead of         |             |                      |
`constructPayload`                |             |                      |
```

The point of the artifact is not the spreadsheet itself. The point is the act of making the sort explicit. Most engineers have never laid out their recent decisions in a list and asked each one whether it deserved a record. Doing it once trains the intuition that catches the question automatically going forward.

---

## Pitfalls

**Pitfall 1: Process cargo-culting**

The tell: your team has a "we write ADRs for everything" norm inherited from a previous tech lead, a blog post, or a company that operates at a very different scale. Engineers write ADR entries for trivially reversible local decisions because the process says to, not because the decision warrants it. The ADR repository fills with noise, nobody reads it, and the actual signal — the genuine one-way doors — gets buried.

Fix: audit the last ten ADRs. For each one, ask the three signals honestly. If more than half fail all three, the dial is turned too high. Propose raising the bar: not eliminating ADRs, but requiring that at least one signal is present before creating one. The goal is a record that people actually consult, which requires it to contain things worth consulting.

**Pitfall 2: Documenting to cover yourself rather than to think**

The tell: you write the doc after the decision is made, not to think through it but to create a paper trail that shows you considered alternatives. The options section lists two strawman alternatives that were never seriously considered. The decision section describes what you already built. The doc reads like a rationalization, not a record of reasoning.

Fix: recognize that documentation theater does not actually protect you. In a post-mortem, a doc that was written to cover rather than to think is visible — reviewers can tell the difference between a genuine exploration of options and a retrospective justification. The function of a design doc is to make you think more clearly, not to archive the appearance of having thought. If you catch yourself writing a doc to cover rather than to think, either do the genuine thinking now (and the doc becomes real) or ask whether the decision was low-stakes enough to not need a doc at all.

**Pitfall 3: Under-documenting one-way doors because they feel obvious now**

The tell: the team looks at a foundational architecture decision — the choice of data model, the wire protocol, the external API shape — and says "this is so clearly right that we do not need to write it down." The obviousness is real in the moment: you have all just spent three weeks deeply immersed in the constraints, you all understand why this is the right choice, the alternatives feel clearly wrong.

Fix: obvious-in-the-room does not mean obvious-forever. In twelve months, half the people in the room may have moved to different teams. A new engineer joins who did not get the three weeks of immersion. The constraint that made the choice obvious changes, and now someone is wondering whether the original choice can be revisited. The obviousness of a decision in the moment when you are making it is the least reliable predictor of whether a future reader will need context. Write the record precisely when it feels unnecessary — that is often when it will matter most.

**Pitfall 4: Treating reach as headcount rather than blast radius**

The tell: you evaluate reach by counting the people in the room. "Only four of us are affected, this is low-reach." But the decision affects an external-facing API that fifty third-party integrators have built against, or it determines the data model that every future feature of the product will be built on top of.

Fix: blast radius is not about who you are aware of right now; it is about the full set of people and systems that will feel the consequences of this decision, including those who are not yet in the picture. Ask: "If this turns out to be the wrong decision, who pays?" If the answer includes people outside your team, external partners, future engineers, or production systems owned by other teams — the blast radius is wide enough to warrant a record regardless of how many people made the decision.

**Pitfall 5: Treating "write a doc" as an all-or-nothing commitment**

The tell: when someone suggests a decision is doc-worthy, the team responds as if that means a full multi-section design doc with a two-week review cycle. The perceived overhead of documentation makes people resist calling things doc-worthy even when they are, because they are mentally committing to the full process.

Fix: unbundle the question "should this be documented?" from the question "what kind of documentation?" A two-paragraph decision note with context and a brief "why we did not do X" is legitimate documentation. It costs thirty minutes, not two weeks. Many decisions that warrant a record do not warrant a full design doc — they warrant a brief ADR entry, a decision note in the ticket, or a short addition to a service's README. The bar for "write something down" is much lower than the bar for "write a full design doc." Do not conflate them.

**Pitfall 6: Retroactively documenting everything at once**

The tell: the team decides to improve their documentation practices and immediately tries to write ADRs for every significant decision made in the last two years. This feels thorough. It is mostly a waste of time. Retroactive records of settled decisions that nobody is questioning have low value — they are expensive to write (because nobody fully remembers the reasoning), low fidelity (because the memory has degraded), and unlikely to be read (because the decisions are not live).

Fix: focus documentation effort on decisions that are in progress right now, or on areas where you are actively seeing the costs of undocumented choices — a recurring argument, a confusing constraint, an area where every new hire asks the same question. Retroactive documentation is only worth the cost when the record will actually be consulted, which means the decision needs to be in an area of active work or live disagreement.

---

## Terms Used

- **Blast radius**: The full spread of people, teams, and systems that would feel the consequences of a decision turning out to be wrong — including those not present when the decision was made. Wider than headcount; captures severity and reach together.

- **Contention**: A signal that a doc is owed. Comes in two forms: live disagreement among decision-makers, and anticipated scrutiny from a future auditor who would reasonably ask "why this choice?"

- **Doc-worthiness**: The quality of a decision that earns the cost of writing and reading a document about it — typically because it fires one or more of the three signals: irreversibility, reach, or contention.

- **Documentation theater**: Writing a doc to create the appearance of having thought rigorously, rather than to actually think rigorously or to give future readers genuine context. A doc-to-cover-yourself that reads as rationalization rather than reasoning.

- **One-way door**: A decision that is difficult or costly to reverse — one where walking back the choice would require significant engineering work, coordination across teams, or disruption to external integrations. One-way doors earn a record even when the choice feels obvious.

- **Practice weight (process weight)**: The overall overhead burden of a documentation practice on a team — how much time and friction the process consumes relative to the value it returns. A practice with high weight requires high justification.

- **Reach**: The breadth of a decision's impact — how many people, teams, and systems are affected by it, measured as blast radius rather than headcount. One of the three signals that a doc is owed.

- **Two-way door**: A decision that is cheap to revisit — where changing direction later costs an hour or a day, not a migration project. Two-way doors generally do not earn formal documentation.

---

## Going Deeper

**Read:** If you want to sharpen your intuition for one-way vs two-way door thinking, look into how product and engineering leaders at Amazon have written about the distinction — the framing has been widely discussed in engineering culture writing, though be skeptical of any version that claims to be a direct quote. The underlying concept is solid even if the provenance of specific phrasings is often garbled.

**Practice:** Run the doc-worthiness sort sheet on last quarter's decisions, not just the last two weeks. You will almost certainly find at least one genuine one-way door that was never documented, and at least two decisions that got documented unnecessarily. That ratio tells you which direction your team's dial is miscalibrated.

**Practice:** Next time your team makes a decision in a meeting, immediately after the meeting runs a thirty-second mental check: one-way or two-way door? Local or wide blast radius? Contested or clear? The goal is to make this a reflexive check, not a formal process.

**Bridge to Rung 3:** You now know when a doc is owed. The next question is what to put in it — and the part that most writers skip, or get wrong, is the beginning. Context: the problem as pain-and-who, the forces and constraints, the world as it is today before any solution appears. Rung 3 teaches you to write that half without smuggling the solution into the problem statement — and why getting the context right is the difference between a doc that converges people and one that generates noise.
