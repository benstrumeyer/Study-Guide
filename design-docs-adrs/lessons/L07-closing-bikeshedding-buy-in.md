# L07 — Closing Bikeshedding and Earning Buy-In

> **Winning a vote isn't buy-in**: buy-in is a decision the losers can live with — and a doc is the most reliable tool for getting there.

**Tier:** Advanced  ·  **Lesson handle:** A contested-decision doc with criteria stated before options, the strongest objection steelmanned and answered in-doc, a two-way/one-way-door classification, and a named log of objections with their resolutions.

---

## Intuition

Picture a committee responsible for approving the construction of a nuclear power plant. The agenda item is enormous — reactor design, coolant systems, containment protocols, regulatory compliance. The committee approves it in eleven minutes. Nobody has a strong opinion; the subject is too large and too technical and too unfamiliar for casual argument to gain traction. The committee moves to the next item: the design of the employee bicycle shed. Should the roof be aluminum or asbestos cement? Should it be painted red, blue, or green? Should the bicycle hooks be horizontal or vertical? Now everyone has a view. The meeting runs ninety minutes. The shed is thoroughly designed.

This is Parkinson's law of triviality, popularized under the nickname "bikeshedding." C. Northcote Parkinson observed it in organizational committees in the 1950s and the pattern has not changed since. The energy in any group discussion flows toward things people can form an intuitive opinion about quickly — color, naming, formatting, the length of a timeout constant — and away from decisions that are consequentially large but require sustained abstract reasoning to evaluate. The nuclear reactor gets waved through. The bike shed absorbs the meeting.

Design reviews suffer from exactly this. The proposed database migration strategy — irreversible, load-bearing, likely to affect every team downstream — gets a round of "looks fine" from people who did not fully engage. The name of the configuration flag — trivially changeable, affects nothing at runtime — generates a forty-message thread. Decisions with real blast radius get rubber-stamped. Decisions with near-zero stakes get relitigated until someone declares victory by attrition.

A well-shaped design doc is the antidote. Not because it prevents people from having opinions — it doesn't — but because it redirects the energy of disagreement toward the right objects. It does this by settling what the decision criteria are before it presents what the options are. Once criteria are on the table and provisionally agreed, an argument about options has to engage with evidence and tradeoff weights rather than taste. "I just prefer X" has nowhere to land when the group has already agreed that the criteria are latency, blast radius on rollback, and engineer-weeks of implementation work. You can still prefer X, but now you have to explain how X wins on those dimensions, or make a case for changing the criteria — both of which are productive.

---

## What's actually happening

### Bikeshedding is a symptom of unclear criteria

The fundamental reason bikeshedding happens is that in the absence of explicit decision criteria, the implicit criterion becomes comfort-with-argument. Easy things to argue about displace hard things to evaluate. The group does not decide to bikeshed; it slides into bikeshedding because the structure of the discussion gave it no other affordance.

"Which database should we use?" invites bikeshedding. "Given that our write volume is expected to double every six months, our team has no operational experience with document stores, and our data model has strong referential integrity requirements — which database should we use?" does not invite bikeshedding in the same way, because the criteria create a surface for arguments to attach to. Someone who wants to advocate for a document store now has to address the referential integrity requirement or argue it doesn't apply. Someone who wants to advocate for staying with the current system has to address the write volume trend. The argument becomes about evidence rather than preference.

Writing criteria before options is the structural move that transforms a taste-fight into a tradeoff evaluation.

### The written antidote: criteria-first structure

A design doc that wants to close a contested decision does this in sequence:

1. State the problem and its constraints (Rung 3 territory — context before solution).
2. State the decision criteria explicitly, with weights or relative priorities if they're contested.
3. Present options as responses to those criteria, not as free-standing proposals.
4. Record the decision and the reasoning that connects criteria to choice.

```mermaid
flowchart TD
    A["State problem and constraints"] --> B["State decision criteria explicitly"]
    B --> C["Present options as responses to criteria"]
    C --> D["Record decision and the reasoning that connects criteria to choice"]
```
*Criteria come before options — the sequence is what keeps the argument on tradeoffs instead of taste.*

Steps 1–2 are where most of the real work happens. Criteria are things like: "must be operationally manageable by a team of three with no specialized expertise," "must degrade gracefully rather than fail hard under load," "must be reversible within ninety days if the assumption about traffic turns out to be wrong." These are not the same as requirements (which are binary pass/fail constraints); they are the axes of the tradeoff evaluation. Explicitly writing them gives reviewers something to push back on before options appear — which is the right time to argue, because changing criteria later is much cheaper than re-evaluating options or, worse, relitigating after a decision.

Once criteria exist in writing and have been tentatively accepted, the structure of the document carries normative weight. A reviewer who wants to object to the recommended option has to either (a) show that the option fails to satisfy a stated criterion, (b) argue that a criterion was misstated or weighted wrong, or (c) introduce a new criterion the author missed. All three are legitimate and productive. "I just don't like this approach" is still possible as a feeling, but it cannot do work in a written review unless it becomes one of those three.

### Ceremony calibrated to reversibility

Not every decision deserves the same weight of process. The right dial is reversibility.

A **two-way door** is a decision you can walk back without catastrophic cost. Choosing a feature flag name, picking the initial timeout value, selecting a logging format — these are two-way doors. You can open the door, realize you want to be back in the previous room, and return. The cost is bounded. For two-way doors, ceremony should be minimal: a short record, a quick async review, a fast call. Elaborate deliberation on a reversible decision wastes everyone's time and often produces worse outcomes by encouraging over-analysis.

A **one-way door** is a decision where going back is expensive enough that you effectively can't. Migrating to a new database engine, retiring a public API, restructuring a core data model — these are one-way doors, or close to it. The cost-of-change curve has a step function in it: cheap before the door, very expensive after. For one-way doors, full deliberation earns its cost. You want the full criteria-before-options structure, multiple reviewers, explicit objection handling, and a durable record.

```mermaid
flowchart TD
    Q{"Can this decision be reversed at reasonable cost?"}
    Q -->|Yes| TW["Two-way door<br/>Short record, quick async review, fast call"]
    Q -->|No| OW["One-way door<br/>Criteria-before-options, multiple reviewers,<br/>explicit objection handling, durable record"]
```
*The dial that decides how much ceremony a decision deserves.*

The failure mode is applying equal ceremony to both types. A team that runs every minor config change through a full ADR process will burn out on documentation and start cutting corners on the decisions that actually warrant it. A team that treats every decision as a two-way door will eventually make an irreversible call too casually and live with the consequences.

Your doc should say which type it is, explicitly, near the top. "This is a one-way door: once we migrate the legacy table structure, reverting will require a multi-week project." or "This is a two-way door: the feature flag can be removed or changed in any sprint." Naming it gives reviewers permission to calibrate their scrutiny appropriately.

### The late-dissent tax

Async written review has one big advantage over synchronous meetings for contested decisions: it surfaces objections before they're expensive.

When a decision is made in a meeting, objections that weren't raised in the room often surface afterward — sometimes at implementation, sometimes at production incident, sometimes at the twelve-month retrospective. Each of these has a higher cost than raising the objection before the decision closed. A concern raised during the review of a draft doc costs the author a few hours to address. The same concern raised six months later, when three teams have built on top of the decision, may cost weeks to unwind. This is the late-dissent tax.

Async written review is a forcing function for surfacing objections early. When a doc goes out for review with a clear deadline and a clear list of what the reviewers are asked to provide (blocking objection, optional opinion, or FYI — see Rung 6), the reviewers who have concerns are prompted to voice them on a schedule that still allows the author to address them without major rework. Reviewers who didn't voice a concern in the review window have, implicitly, accepted the decision. This creates closure in a way that informal verbal discussion rarely does.

The author has a responsibility here too: the review process only works if the doc actually presents enough context for reviewers to surface concerns. A doc that buries the implications of the decision in footnotes is not a neutral failure — it's a structure that increases the chance of objections surfacing late.

### Steelmanning the opposition inside your own doc

The most disarming move available to a design doc author is to steelman the strongest objection to their own recommendation, inside the doc, and answer it.

A **steelman** is the strongest possible version of an opposing argument — not a caricature you can easily dismiss (that's a strawman), but the version that, if you're honest, you actually find somewhat compelling. Writing the steelman version of the best objection forces two things. First, it forces the author to engage honestly with the real risks of their recommendation rather than only presenting its upsides. Second, it preempts the most common social dynamic that undermines written reviews: "you didn't consider X."

When a reviewer believes they've seen something the author missed, they're not just providing information — they're also implicitly signaling that the decision might be premature. That social pressure can derail a review even when the reviewer's concern is actually answerable. If the doc has already presented the concern, attributed it fairly ("the strongest case against this approach is..."), and answered it, the reviewer's position shifts from "you missed this" to "your answer to X isn't satisfying because..." — which is a much more tractable conversation, and one that can't derail the whole decision without new evidence.

What does a proper steelman look like in a doc? Not a dismissive sentence: "Some might worry about scalability, but we don't expect to hit those limits." That's a strawman — it invokes the concern only to brush it aside without engaging it. A real steelman names the concern specifically, explains the conditions under which it would be decisive, and then explains why those conditions don't apply in this case (or, if they might apply, what the monitoring and revisit plan is). It reads more like: "The strongest case against approach B is that it introduces a new operational dependency on service X, which has historically had reliability issues in our environment. This concern would be decisive if we expected to be on this architecture for more than two years with no migration path. We think this is unlikely because [reasons], but we've added a revisit trigger at the twelve-month mark if service X's reliability record doesn't improve."

### Disagree versus wrong

There are two different things a reviewer can mean when they object to a recommended decision, and conflating them is a common cause of review dysfunction.

"I disagree" means: I've weighed the tradeoffs and I'd make a different call. This is a legitimate input that the author should take seriously, weigh against the criteria, and either incorporate or explicitly address. But it does not automatically mean the recommendation is wrong. Reasonable engineers with the same information can make different calls on genuinely uncertain tradeoffs. Disagreement is an input to the decision, not a veto.

"This is wrong" means: there is a factual error, a missed constraint, a violated requirement, or an unresolved risk that will cause the approach to fail. This is a blocking objection that must be resolved before the decision closes. It's not a matter of weighing preferences — if the claim is accurate, the recommendation is invalid and must change.

The distinction matters because the appropriate response is different. For disagreement, the author's job is to acknowledge the concern, explain the reasoning behind the weight they gave it, and either update the recommendation or document why they didn't. For a claim of wrongness, the author's job is to either correct the error or demonstrate it isn't an error — and if they can't do either, the decision should not close.

```mermaid
flowchart TD
    O["Reviewer raises an objection"] --> T{"What kind of objection is it?"}
    T -->|"I disagree - I'd weigh the tradeoffs differently"| Dis["Author acknowledges, weighs against criteria,<br/>updates recommendation or explains why not"]
    T -->|"This is wrong - factual error, missed constraint, violated requirement"| Wr["Author corrects the error,<br/>or demonstrates it isn't an error"]
    Dis --> LogD["Objection Log: Disagreement"]
    Wr --> Fixed{"Resolved?"}
    Fixed -->|Yes| LogB["Objection Log: Blocking - resolved"]
    Fixed -->|No| Block["Decision does not close"]
```
*Disagreement is an input to weigh; wrongness is a blocker that must be resolved before the decision closes.*

A good review culture preserves this distinction. It treats legitimate disagreement with respect without treating it as equivalent to a blocking issue. It takes claims of wrongness seriously without letting every expression of preference become a blocker. The doc is the right place to make this distinction visible: an objection log that records each raised concern and classifies it as "addressed by updating recommendation," "noted as disagreement — decision stands with added context," or "resolved as non-applicable" is doing real work.

### Earning a skeptic versus out-voting them

There's a version of "consensus" that is not actually consensus: the author has a larger coalition than the dissenter, the dissenter is outnumbered in the meeting or review thread, and the decision closes with the dissenter's objection unaddressed. This looks like consensus from a distance. It is not consensus. It is social pressure substituting for reasoning.

The named skeptic — the senior engineer who consistently raises concerns about the proposed approach, the architect who thinks the team is underestimating operational complexity — is not an obstacle to be neutralized by coalition-building. They are a source of information. The correct response to a named skeptic is not to outvote them. It is to read their objection carefully, ask yourself whether it is a legitimate concern you have not fully addressed, address it in writing if so, and if you genuinely believe it's a disagreement rather than a blocking issue, explain in the doc why you made the call you made given that disagreement.

An engineer who reads "We are aware that [Skeptic] believes the operational overhead is underestimated. Our estimate is based on [specific evidence]. If [Skeptic]'s model is right and throughput reaches X within 18 months, the revisit trigger at 12 months will catch it before it becomes a crisis" is much more likely to accept the decision, even if they still disagree, than an engineer whose concern was brushed aside or whose name doesn't appear in the record. The doc doesn't just document the decision — it documents that the author took the dissent seriously. That is what buy-in feels like.

### Disagree-and-commit

Disagree-and-commit is the formal close for a situation where a dissenter's concern has been heard, engaged, and not found decisive. The dissenter accepts the decision for purposes of execution while their objection is preserved in the record.

This is not capitulation and it is not suppression. It is a recognition that once a decision has been made through a legitimate process, with the dissenter's concern on the record and addressed, continued active resistance to the decision has costs that outweigh the value of the disagreement. The dissenter remains free to say "I disagreed with this at the time" — the record supports them. They are not asked to pretend they think the decision was right. They are asked to stop relitigating it and help make the chosen approach succeed.

For disagree-and-commit to be legitimate, the dissenter's concern must have actually been engaged, not merely acknowledged. "We heard your concern" is not disagree-and-commit; it's social pressure with better branding. "We heard your concern, here is how we weighed it against the criteria, here is our answer to the specific risk you named, here is the revisit trigger that will surface the problem if your model is right" is the foundation for a genuine disagree-and-commit.

The doc is the record of that engagement. The dissenter's name, the concern, the author's response, the resolution status, and the revisit condition — all of it in writing, so that twelve months later there is no ambiguity about what was agreed and what was accepted under protest.

---

## The workflow (copy this)

**Step 1 — Agree on criteria before writing options.**
Before you write any options, draft the decision criteria and circulate them to key stakeholders. Ask: "These are the dimensions we'll evaluate options on — are there criteria missing, or criteria that shouldn't be here?" Get that narrower conversation closed before the broader options conversation opens. Even informal async agreement here saves hours later.

**Step 2 — Classify the door.**
Decide explicitly: is this decision reversible at reasonable cost (two-way door) or not (one-way door)? State it near the top of the doc in one sentence. Calibrate your planned ceremony accordingly: a two-way door needs a short record and a quick sign-off; a one-way door needs the full treatment.

**Step 3 — Write options against the criteria.**
For each option, evaluate it explicitly against each stated criterion. Don't write "Option A is fast and clean." Write "Option A has lower implementation cost (estimated 2–3 engineer-weeks vs. 6–8 for Option C) but requires a new operational dependency that our SRE team has not managed before." The criteria structure keeps the evaluation honest and gives reviewers a specific surface to push back on.

**Step 4 — Steelman the strongest objection to your recommendation.**
Before you publish the doc for review, identify the strongest case against your recommended option — not the easiest case to dismiss, the hardest one. Write it in the doc. Answer it. If your answer relies on an assumption, name the assumption. If you're uncertain whether the assumption holds, say so and add a revisit trigger.

**Step 5 — Circulate for async review with a clear ask and deadline.**
Specify who should give blocking objections, who should give optional opinions, and who is FYI. Give a response deadline that is tight enough to maintain momentum but long enough to allow real engagement (one to three days is usually right for most teams). Make it clear what "no response by deadline" means — typically, implicit acceptance.

**Step 6 — Log all objections with resolution status.**
As responses come in, record each objection in the doc: who raised it, what the concern was, whether it was classified as a blocking issue or a disagreement, and how it was resolved. Update the doc rather than managing this in a separate thread. The doc is the record.

**Step 7 — Address blocking issues; engage disagreements; close the decision.**
Blocking issues require the recommendation to change or the issue to be demonstrably refuted. Disagreements require acknowledgment, engagement, and honest explanation of how you weighted them. When both are handled, update the doc's status to Accepted and add the disagree-and-commit language if applicable: "This decision was accepted with [Name]'s objection on record as a disagreement; see Objection Log."

**Step 8 — Distribute the closed record.**
Send the final accepted doc to everyone who was in scope — not just the reviewers, but anyone downstream who needs to understand what was decided and why. The record should be findable by someone who wasn't in the room.

---

## Produce the artifact

A contested-decision doc has this structure. Copy and adapt:

```markdown
# [Decision Title]

**Status:** Proposed / Accepted / Superseded  
**Date:** YYYY-MM-DD  
**Authors:** [Names]  
**Reviewers:**
  - [Name] — blocking objection
  - [Name] — optional opinion
  - [Name] — FYI

**Door classification:** [Two-way door — reversible at low cost] OR [One-way door — reverting requires significant work]

---

## Problem

[The problem statement in terms of pain, who experiences it, and what the stakes are.
No solution smuggled in. See Rung 3.]

---

## Decision Criteria

These are the dimensions we will evaluate options on. A reviewer who wants to contest
the recommendation should do so by challenging a criterion, the weight of a criterion,
or an option's performance against a criterion.

1. **[Criterion A]** — [What it means, why it matters, relative weight if contested]
2. **[Criterion B]** — [Same]
3. **[Criterion C]** — [Same]
[Add as many as are genuinely load-bearing; remove any that aren't.]

---

## Options

### Option 1 — [Name]
[Brief description.]

| Criterion | Assessment |
|-----------|------------|
| A         | [How this option performs — specific, not adjective-only] |
| B         | [Same] |
| C         | [Same] |

**Buys:** [What this option gets you]  
**Costs:** [What it costs — time, complexity, operational burden, risk]  
**When it wins:** [The conditions under which this is the right call]

### Option 2 — [Name]
[Same structure]

### Option 3 — Do Nothing / Status Quo
[Always include this. It is a real option and often the honest baseline.]

---

## Recommendation

**Recommended: Option [N]**

[Explanation of why this option wins on the stated criteria. Reference the criteria
by name. Distinguish facts from estimates from guesses.]

### Strongest objection to this recommendation

[Steelman the best case against your recommendation. "The strongest case against
Option N is...". Explain the conditions under which that objection would be decisive.
Then explain why those conditions don't apply here, or what the monitoring plan is
if they might.]

---

## Objection Log

Record all objections raised during review, with resolution status.

| # | Raised by | Concern | Classification | Resolution |
|---|-----------|---------|----------------|------------|
| 1 | [Name] | [Specific concern] | Blocking / Disagreement | [How it was addressed; or "Noted — decision stands; see above"] |
| 2 | [Name] | [Specific concern] | Blocking / Disagreement | [Same] |

---

## Disagree-and-Commit Record

[If applicable:]  
"This decision was accepted on [date] with [Name]'s objection on record as a
disagreement. [Name] has agreed to support the chosen approach. The concern is
preserved in the Objection Log."

---

## Consequences

[What changes once this decision is made. Who is affected. What dependencies are
introduced. What capabilities are gained or lost.]

**Revisit triggers:**  
- [Specific condition that would prompt re-evaluation — measurable where possible]
- [Second condition if applicable]
```

---

## Pitfalls

**Pitfall 1: Options before criteria — the invitation to a taste fight.**
The most common structural mistake: the doc presents three options and then tries to explain why one is better. Reviewers read the options first and form a preference before they've agreed on what the decision should be optimizing for. Now the criteria feel like post-hoc rationalizations for the author's preferred option, because they appeared after the options. The argument becomes about taste rather than tradeoffs. Fix: always write and circulate the criteria section first. Even if it's just a draft that reviewers can push back on, having an agreed criteria baseline before options appear changes the character of the entire review.

**Pitfall 2: Strawmanning the objection you "addressed."**
Writing a weak version of the opposing view, attributing it to unnamed skeptics, and dismissing it in a sentence is worse than not addressing it at all. It signals that the author is not engaging in good faith — which makes real skeptics more adversarial, not less. The tell: your "strongest objection" section is shorter than a paragraph, it doesn't name any specific risks or conditions, and you dismiss it with a qualitative reassurance. Fix: identify the actual concern your most thoughtful critic would raise. Write it the way they would write it, not the way you'd like it to be so you can dismiss it easily. Then answer it with specifics.

**Pitfall 3: Over-ceremony on a two-way door.**
Running a full one-way-door process on a reversible decision has real costs: it slows the team down, it creates process fatigue that reduces engagement on the decisions that actually warrant it, and it trains people to treat the documentation process as bureaucratic overhead. The tell: a doc that runs five hundred words and involves four blocking reviewers for a decision that could be undone in an afternoon. Fix: classify the door explicitly at the top of the doc and let the classification determine the process. A two-way door needs a record, not a deliberation.

**Pitfall 4: Treating disagreement as insubordination.**
When a reviewer raises a genuine concern and the author's response is to be dismissive, to go around them to a more senior stakeholder, or to close the decision without addressing the concern, the reviewer learns that the review process is a formality. Future reviews get rubber-stamped because the signal is that real engagement is unwelcome. The tell: an objection log where every entry is "Noted — decision stands" with no explanation of how the concern was weighed. Fix: engage the concern on its merits. If you think it's a disagreement rather than a blocking issue, explain why with reference to the stated criteria. The explanation is what earns the disagree-and-commit.

**Pitfall 5: Declaring consensus that doesn't exist.**
Closing a decision as "accepted by consensus" when a significant reviewer's blocking objection was not resolved — only overruled or ignored — stores up a debt that comes due later. The dissenter remembers. When the decision shows signs of trouble, the unresolved objection surfaces again, now with "I told you so" force. Fix: don't close a decision with blocking objections unresolved. Either address the blocking issue (update the recommendation, demonstrate the issue is not real, or accept a modification), or have an explicit conversation about whether the concern is actually blocking versus a strong disagreement. The latter can close with a disagree-and-commit; the former cannot.

**Pitfall 6: Bikeshedding your own doc's formatting.**
A review thread that spends ten messages debating whether the options table should have four columns or five, whether the recommendation should appear before or after the options, or whether the doc should use bold headers or H3 tags is bikeshedding the doc. The tell: more words in the review thread about presentation than about substance. Fix: use a template (like the one above) and declare formatting questions out of scope for the review. The template's purpose is partly to eliminate these discussions by having made the formatting choices in advance.

---

## Terms used

- **Bikeshedding (Parkinson's law of triviality):** The tendency for group discussion to spend disproportionate energy on trivial, easy-to-argue-about details at the expense of consequential, hard-to-evaluate ones. Named after C. Northcote Parkinson's observation that a committee will spend minutes on a nuclear reactor and hours on a bicycle shed.

- **Decision criteria:** The explicit dimensions on which options will be evaluated — the axes of the tradeoff, stated before options are presented. Not the same as requirements (which are binary pass/fail); criteria are the weights and priorities used to navigate genuine tradeoffs.

- **Two-way door:** A decision that can be reversed at reasonable cost if it turns out to be wrong. Warrants less ceremony and a shorter record.

- **One-way door:** A decision where reverting is expensive enough to be practically infeasible within any near-term horizon. Warrants full deliberation, explicit criteria, and a durable record.

- **Steelman:** The strongest possible version of an opposing argument — the one that, if honest, the author finds genuinely challenging. The opposite of a strawman. Writing the steelman of your own recommendation's opposition is a move that earns credibility and disarms the "you didn't consider X" objection.

- **Strawman:** A weak or caricatured version of an opposing argument, set up to be easily dismissed. Writing a strawman when you claim to be steelmanning is a trust-destroying move that makes real skeptics more adversarial.

- **Dissent:** A formally raised objection to a proposed decision, made through the review process. Preserved in the record whether or not it changes the outcome.

- **Buy-in:** A decision the dissenters can live with and will support in execution — not just a decision the majority prefers. Earned by engaging objections seriously, not by outnumbering dissenters.

- **Disagree-and-commit:** The close for a situation where a dissenter's concern has been heard, engaged, and not found decisive. The dissenter accepts the decision for purposes of execution while their objection remains on the record. Legitimate only when the dissenter's concern was actually engaged, not merely acknowledged.

- **Blocking objection:** An objection that must be resolved before the decision can close — because it identifies a factual error, a missed constraint, a violated requirement, or an unresolvable risk. Distinguished from a disagreement, which is a legitimate differing judgment on a tradeoff that does not prevent the decision from closing.

- **Rubber-stamping:** A review process where objections are not genuinely engaged and the outcome is predetermined — consensus theater rather than real deliberation. A sign of a broken doc culture.

- **Contention:** The degree to which reasonable people disagree about the right choice. High-contention decisions are better candidates for the full criteria-before-options structure.

- **Reach:** The number of teams, systems, or people affected by a decision. High-reach decisions warrant more deliberation and a more durable record.

---

## Going deeper

**Read:**
Parkinson's original "Parkinson's Law" (1957) is short, funny, and still accurate. The triviality observation appears in the chapter on committees. Reading the original is worth the twenty minutes.

For the two-way/one-way door framing, Jeff Bezos's 2015 and 2016 Amazon shareholder letters articulate the distinction clearly and in a practical operational context. The framing has become common in engineering culture because it is genuinely useful, not because it is novel.

**Practice:**
Take the last three decisions your team made in a meeting and ask: were the criteria stated before the options were presented? If not, try writing a retroactive criteria list for each and see whether it would have changed the conversation. This is useful both as a diagnostic and as a way to build the habit of thinking criteria-first.

Pick a decision you're currently facing and write the steelman of the opposing view before you write your recommendation. If writing the steelman makes you update your recommendation, the exercise has already paid off. If it doesn't, you now have the material for your doc's strongest-objection section.

**Bridge to Rung 8:**
Rung 7 is about closing a decision cleanly — getting to a converged outcome a divided group can live with. Rung 8 is about what happens next. The world does not stand still after a decision closes. Assumptions get falsified. Constraints change. Teams that built on top of the decision move in unexpected directions. A doc that converged a room on day one can quietly become a lie by month twelve — not because anyone was dishonest, but because nobody maintained it. The next rung is about keeping the record honest over time: naming revisit triggers up front, superseding honestly rather than silently editing, and preventing the doc-reality divergence that poisons trust in a documentation practice.
