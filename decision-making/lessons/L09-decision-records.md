# Decision Records — Writing the Bet Down So the Organization Learns

> **The meeting happened three times**: the third time, no one could remember why you made the original call — so you made it again, and got the same answer, at three times the cost.

**Tier:** Expert  ·  **Lesson handle:** A complete decision record for a real recent call — context, options, decision, assumptions and uncertainty at the time, rationale, and an explicit review trigger — written so a newcomer can judge the process without knowing the outcome.

---

## Intuition

Picture a ship's navigator in the era before GPS. Every day the navigator updates the ship's log: where they are (or where they think they are), what the weather is doing, what hazards are nearby, what heading they've chosen and why, and — crucially — what conditions would cause them to change that heading. Not just "we turned left." The full entry reads something like: *"Visibility poor. Wind from NW at fifteen knots. Estimate we are forty miles east of the shoals, confidence moderate — last reliable fix was eighteen hours ago. Chose to hold northerly heading to gain sea room before the storm closes in. If the barometer drops below threshold before dawn, we alter course to shelter."*

Six weeks later, a different navigator picks up the log and can reconstruct not just what happened, but what was known, what was uncertain, and what the original navigator was thinking. They can ask: given what was known then, was that a reasonable call? And they can ask the harder question: did the conditions that were supposed to trigger a heading change ever materialize — and if so, did the crew actually change course?

That is exactly what a decision record is. It is the ship's log entry for an organizational bet. It captures the state of knowledge at the moment of commitment, not the wisdom that accrued afterward. It names the options that were on the table, the reasoning that ruled them out or in, the assumptions that could be wrong, the uncertainty that could not be resolved, and the explicit conditions under which the decision ought to be revisited. It is not a summary of what happened. It is a record of what was decided — and why, given what was known at the time.

This distinction sounds obvious and turns out to be brutally hard to honor. The human brain is a narrative machine. It doesn't store the world as it was; it continuously edits memory to fit what came next. By the time you write up a decision two weeks after the meeting, you have already quietly rewritten the reasoning to match the outcome. You think you're recording history. You're actually writing post-hoc justification. A decision record only does its job if it is written at the time of the decision — before the outcome is known, before the assumptions have been confirmed or crushed, before the future has made anyone look wise or foolish.

---

## What's actually happening

### The problem a decision record solves

Organizations make decisions constantly. They document outcomes — in quarterly reviews, post-mortems, product retrospectives. They almost never document process. So when something goes wrong, they audit the result but cannot audit the reasoning. They can see that the call was wrong; they cannot see whether the call was reasonable. That is the gap a decision record fills.

Without records, three failure modes compound:

**Groundhog Day decisions.** The same question resurfaces every eighteen months because no one can find — or never wrote — the reasoning behind the original answer. Teams relitigate the same ground, burn the same hours, sometimes reach the same conclusion, sometimes reach a different one for equally forgettable reasons. The cycle repeats. Each iteration costs real time, generates real friction, and leaves the organization no wiser.

**Hindsight punishment.** When outcomes go badly and there are no records, the investigation collapses into outcome-blaming. The people who made the decision look reckless in retrospect, even if they made an excellent call under genuine uncertainty. This punishes good process and, perversely, incentivizes people to either avoid making consequential calls or to obfuscate their reasoning so they can't be held to it later. Both outcomes are catastrophic for organizational learning.

**Knowledge locked in heads.** The person who understood why the architecture was built this way, why the pricing model was set up like that, why the partnership was structured in a particular direction — that person leaves, and the understanding leaves with them. What remains is a set of constraints whose origins are mysterious, which makes them both hard to change sensibly and hard to defend. Organizations accumulate institutional scar tissue from decisions nobody remembers.

Decision records are the remedy for all three failure modes. They make process auditable, they protect decision-makers from hindsight punishment, and they allow judgment to outlive the individual who exercised it.

### The kinship with architecture decision records

Software engineers have been grappling with a specific version of this problem for decades. Codebases accumulate architectural choices — why is this service separate? Why is data stored this way? Why does this module have that dependency? — that are perfectly sensible when made and mystifying eighteen months later. The response the engineering community developed is the architecture decision record, or ADR: a short, structured document written at the time a significant architectural choice is made, capturing context, options considered, the decision, and the consequences.

The decision record for organizational bets is the same idea applied more broadly. An ADR is a decision record about how software is built. A decision record about, say, entering a new market, changing a pricing structure, hiring for a role before funding closes, or delaying a product launch is applying the same discipline to business and operational choices. The core insight transfers exactly: write it down at the time, capture the state of knowledge, preserve the reasoning, and set a review trigger so the record doesn't just sit there accumulating dust.

The parallel is worth dwelling on because software engineers, at least in mature teams, have largely accepted that ADRs are a professional norm rather than a bureaucratic burden. The same acceptance has not yet fully arrived in broader organizational decision-making. One of the goals of this lesson is to make the case that it should.

### What to capture — and why each element earns its place

A decision record is not a meeting summary. It is not a strategy document. It is not a post-mortem. It has a specific job, and that job determines what belongs in it.

**Context.** Why is this decision being made now? What conditions have made it necessary? Context answers the question a future reader will immediately ask: why did this come up at all? It should be short — a paragraph or two — but honest about pressure, constraints, and timing. "We decided to switch vendors" is not context. "Our current vendor raised prices by forty percent with sixty days notice; we had three alternatives under consideration; we needed to choose before our contract renewal date to avoid automatic renewal" — that is context.

**Options considered.** Which paths were actually on the table? This is where many records go thin, and where they lose most of their value. Future readers cannot audit the reasoning if they can only see the chosen path. They need to see what was ruled out and why. The options section should include, at minimum, the alternatives that received serious consideration and a sentence on why each was not chosen. It should also always include the do-nothing option — even if it was rejected immediately, naming it and explaining why helps future readers understand the urgency.

**The decision.** What was chosen? This should be stated plainly and unambiguously. Not "we leaned toward Option B" but "we are doing Option B." The decision section is often the shortest part of the record and that is fine.

**Assumptions and uncertainty at the time.** This is the most important and most neglected element. Every consequential decision rests on assumptions — about what customers will do, about how competitors will respond, about what the team can execute, about what the market will bear. Some of those assumptions were confident and some were shaky. Some were known unknowns (we know we don't know this) and some were genuinely ambiguous risks.

Writing them down at the time forces intellectual honesty: you cannot pretend after the fact that you knew something you didn't. And it gives future readers the most powerful tool for auditing process — they can look at each assumption and ask whether it was reasonable to hold it then, regardless of whether it turned out to be correct. This is the Rung 1 discipline applied to institutional memory: we judge the process by what was known at the time of the decision, not by what was known afterward. The assumptions log is what makes that possible.

Uncertainty should be named as uncertainty. "We assumed demand would grow at a rate consistent with the prior two quarters, with moderate confidence — we knew we had limited data from the new segment." That is an honest assumptions entry. "We expected strong growth" is not; it erases the uncertainty that actually existed.

**Rationale.** Why did the chosen option win over the alternatives? This is the reasoning that connected the context and options to the decision. It should be honest about which considerations were decisive and which were marginal. It should note if the decision was close — if two options were nearly equivalent and a small factor tipped it. That information is valuable: future reviewers need to know whether the reasoning was robust or knife-edge.

The rationale is also where you record dissent, if any existed. Not in an accusatory way — "so-and-so disagreed" — but in terms of the substance. "The primary concern raised against Option B was execution risk given current team capacity. We judged that risk acceptable given the time pressure, but it should be monitored." That note protects both the dissenters (their concern was heard and logged) and the decision-makers (the risk was acknowledged, not ignored).

### Legibility to people who weren't in the room

A decision record that only makes sense to the people who made the decision has failed at its core purpose. The whole point is institutional memory — keeping knowledge alive when the original participants are gone, moved on, or simply don't remember. Write for the newcomer who joins a year from now and finds this record in a search. They weren't in the room. They don't have the ambient context. They need to be able to read the record and understand, without supplementary interviews, what was decided, why, and under what conditions.

This means naming things explicitly that feel obvious to insiders. It means spelling out acronyms and internal jargon. It means identifying the people who owned the decision by role, not just by name — because names lose meaning over time but roles persist. It means stating things that everyone in the room took for granted but that a newcomer would not.

Legibility is a discipline, not a talent. You get better at it by reading your own records six months later, noticing where you had to reconstruct context that you'd assumed rather than written, and then writing those things down in future records.

### The review trigger — turning a one-time call into a living bet

Every consequential decision is a bet on a future state of the world. That bet has a shelf life. The conditions that made it the right call will change. Assumptions will be validated or invalidated. Information will arrive. The world will move.

A decision record without a review trigger is a bet you forgot to check. You made the call, filed the paper, and moved on. Twelve months later the world has shifted and the decision has quietly decayed into a wrong answer — but because no one is watching, it just keeps running.

The review trigger is the mechanism that prevents this. It is a simple commitment, written at the time of the decision: *what would cause us to revisit this?* That commitment can take two forms, and both are useful.

The first is condition-based: "Revisit if customer acquisition cost in this channel rises above X, or if the vendor misses two consecutive delivery commitments, or if we lose more than Y% of users at the onboarding step we're betting on." These are specific observable conditions. When any of them fires, someone is supposed to pull the record and re-examine the call.

The second is time-based: "Review in two quarters," or "Check this in the next annual planning cycle." Time-based triggers are coarser but important for decisions where you don't know exactly what signal to watch for, or where you simply want to force a deliberate look rather than letting the decision run indefinitely on autopilot.

The review trigger should be recorded with an owner and, ideally, a mechanism: who is responsible for watching for the condition, or who will bring the decision back to the table at the appointed time? A trigger without an owner is a trigger that will be missed.

### Closing the loop — feeding records back to calibration

Decision records are not just an archive. They are a feedback mechanism. When the review trigger fires — or when a decision reaches a natural resolution — the record should be updated with what actually happened and whether the assumptions held.

This is how individual judgment improves over time in the aggregate. On Rung 4, the discipline is calibration: tracking your predictions so your stated sevens actually happen roughly seventy percent of the time. Decision records are the organizational version of that discipline. When you go back and look at which assumptions proved out and which didn't, you learn things about your organization's systematic biases. You learn which parts of your model of the world are reliable and which are routinely wrong. You learn which kinds of uncertainty you habitually understate.

Without records and review, this learning happens informally — someone in a meeting says "we always underestimate how long partnerships take to close" — but it doesn't happen systematically. With records and review, you can actually test that claim. You can look at past decisions and see whether partnership timelines were consistently optimistic, by how much, and whether the pattern is stable or getting better.

```mermaid
stateDiagram-v2
    [*] --> Active: decision made, record written
    Active --> Active: review trigger fires,<br/>assumptions still hold
    Active --> Superseded: a new decision replaces this one
    Active --> Closed: decision reaches natural resolution
    Superseded --> [*]
    Closed --> [*]
```
*The Status field is a lifecycle, not a label — most records sit in Active until a trigger moves them.*

This feedback loop is one of the highest-leverage things a decision record enables, and it is almost never the main reason people start writing records. People start writing records to avoid groundhog decisions and to protect institutional memory. They discover the calibration value later, when they start doing reviews and find patterns in their own history that they couldn't have seen otherwise.

### How records make judgment outlive the individual

The senior person who made a good call carried something more than a decision. They carried a mental model: an understanding of why, a feel for what variables matter, an implicit hierarchy of trade-offs. When they leave, the decision stays in the record — but without the record, only the decision stays, not the model.

A good decision record captures enough of the mental model to let the next person reason from it. Not perfectly — you cannot fully transfer tacit judgment through text — but sufficiently. Someone reading a well-written record from three years ago can understand not just what was decided but how that person was thinking: what they were worried about, what they were optimizing for, what they were willing to trade off.

Over time, a corpus of good decision records becomes something like a training set for organizational judgment. New leaders can read through past calls, see the reasoning, check the outcomes, and develop a feel for how the organization thinks. That is institutional memory in its richest form: not just "this is how we do things" but "this is why we do things, and here are the conditions under which that reasoning would change."

---

## The workflow (copy this)

**Step 1: Decide to record.** Not every decision needs a record. Two-way doors with limited blast radius can often be executed without ceremony. The cost of documenting every minor call would be real, and it would erode the habit by making it feel bureaucratic. Apply the discipline to decisions that are consequential, hard to reverse, or based on assumptions whose failure would matter. When in doubt, err toward writing it down — a record that turns out to be unnecessary costs thirty minutes; a missing record for an important call can cost years.

**Step 2: Write the record at decision time.** The record captures the state of knowledge *before* the outcome is known. This is non-negotiable. Writing it a week later already distorts the assumptions and confidence levels. The discipline is: the meeting ends, the decision is made, the record is written. If you can't write it that day, write it the next morning before you learn anything new.

**Step 3: Draft context, options, decision, assumptions, rationale.** Work through each element in order. Context: why is this decision happening now? Options: what was on the table, including do-nothing? Decision: what was chosen, stated plainly? Assumptions and uncertainty: what must be true for this to work out, and how confident were you? Rationale: why this option over the others, and were there close calls or significant dissents?

**Step 4: Write the review trigger.** State explicitly what would cause a revisit: conditions to watch, time horizons to honor, or both. Name the owner of each trigger. Make the trigger specific enough to actually fire — "revisit if anything major changes" is not a trigger; "revisit if our monthly churn rate rises above our baseline for two consecutive months" is.

**Step 5: Store it where it will be found.** A record that lives in someone's private notes folder is as good as no record. It needs to go in a shared, searchable location that new team members are pointed to. Naming conventions and file structures matter: they determine whether future searchers find the record in the first place. The storage location should be decided at the team level, not left to individual preference.

**Step 6: Honor the triggers.** When a condition fires or a review date arrives, someone must actually pull the record and look at it. This is the step most often skipped, and skipping it undoes the value of everything that came before. The review doesn't need to be long — often a paragraph noting that the assumptions held, or that one didn't and this is what was changed — but it must happen. A record that is never reviewed is better than nothing, but not by as much as it should be.

**Step 7: Close the loop.** When a decision reaches a natural resolution — the project shipped, the partnership ended, the experiment concluded — update the record with what happened and what was learned. Which assumptions proved correct? Which didn't, and by how much? Did the reasoning hold? This is where the calibration value of the practice is realized: the record becomes evidence about your organization's judgment, not just a reminder of one decision.

---

## Produce the artifact

```markdown
# Decision Record: [Short Title]

**Date:** YYYY-MM-DD
**Owner:** [Name / Role]
**Status:** Active | Superseded | Closed

---

## Context

[Why is this decision being made now? What conditions or constraints have made it necessary?
What happens if we don't decide? 2–4 sentences of honest situation description.]

---

## Options Considered

**Option A — [Name]**
[One paragraph: what this option is and why it was not chosen, or why it is the chosen path.]

**Option B — [Name]**
[One paragraph: same structure.]

**Option C — Do Nothing / Defer**
[Why this was or was not viable.]

[Add further options as needed. Every serious contender belongs here.]

---

## Decision

We are doing **[Option X]**.

[One clear sentence. No hedging. If the decision has phases or conditionality, state them explicitly.]

---

## Assumptions and Uncertainty at the Time of Decision

| # | Assumption | Confidence at decision time | Why it might be wrong |
|---|---|---|---|
| 1 | [e.g., Customer adoption will follow the pattern seen in similar launches] | Moderate — limited comparable data from this segment | New segment may behave differently; our comparison set is small |
| 2 | [e.g., We can execute this within the current team's capacity] | Low — team is stretched; this depends on two key people] | Any departure or scope creep breaks this |
| 3 | [Add rows for each significant assumption] | | |

**Known unknowns we could not resolve before deciding:**
- [e.g., How the primary competitor will respond to this pricing move]
- [e.g., Whether the regulatory environment will shift in the relevant jurisdiction]

---

## Rationale

[Why Option X over the alternatives? Which considerations were decisive? Were any close calls?
Was there dissent, and what was the substance of it? 3–6 sentences.]

---

## Review Triggers

**Condition-based:**
- Revisit if [specific observable condition fires] — Owner: [Name/Role]
- Revisit if [second condition] — Owner: [Name/Role]

**Time-based:**
- Review on [date or interval] — Owner: [Name/Role]

---

## Review Log

| Date | Reviewer | Finding | Action |
|---|---|---|---|
| [Date] | [Name/Role] | [What was checked; which assumptions held or didn't] | [Changed / Sustained / Closed] |

---

## Outcome (complete when decision is resolved)

**Date closed:** YYYY-MM-DD
**What happened:**
**Which assumptions held:**
**Which didn't, and by how much:**
**What we'd do differently:**
```

---

## Pitfalls

**Pitfall 1: Applying ceremony to two-way doors**
The tell: your team starts grumbling that the decision record process is slowing down routine calls. You notice people writing records for choices that could be made and reversed in a week without significant cost.
Fix: Revisit Rung 2. Decision records are for one-way or difficult-to-reverse decisions, for decisions where the assumptions matter and could be wrong in costly ways, and for decisions others will need to reconstruct later. A decision about which meeting software to use for a two-week experiment does not need a record. A decision about which meeting software to standardize across a five-hundred-person organization does. The calibration question is: if this goes wrong, will we wish we'd written it down? If the answer is no, skip the record.

**Pitfall 2: Hindsight-flattering records written after the fact**
The tell: the assumptions section reads suspiciously confident. Every assumption that turned out to be true is listed as "high confidence." Every assumption that turned out to be false is quietly absent. The rationale sounds like it was written by someone who knew the outcome. There's no mention of the arguments that nearly tipped the decision the other way.
Fix: Write the record before the outcome is known. If you are reconstructing a past decision (sometimes necessary), be explicit that you are doing so and flag the retrospective distortion risk. Ask the people who were in the room: what were we unsure about? What was the argument that almost won? Force yourself to include assumptions that didn't hold.

**Pitfall 3: Omitting uncertainty**
The tell: the assumptions log reads like a project plan — confident, declarative, no hedging. You see phrases like "customers will adopt quickly" rather than "we believe customers will adopt quickly; confidence moderate because our existing base has low overlap with this segment."
Fix: For every assumption, write down two things: how confident you were and why you might be wrong. If you can't think of a reason you might be wrong, you are probably suffering from overconfidence and need to probe harder. The whole point of naming assumptions is to make the uncertainty visible, not to create a list of things you expect to come true.

**Pitfall 4: Records that rot — written and never reviewed**
The tell: your organization has a folder full of decision records. Nobody looks at them. Review triggers fire and are ignored. The records become a cargo-cult practice: you go through the motions of writing them but the organizational learning loop never closes.
Fix: The review trigger is not optional. It needs an owner, a mechanism, and a consequence for being missed. The most practical approach is to make trigger review part of a regular cadence — quarterly planning, team retrospectives, annual strategy reviews — so the question "are there decision records whose triggers have fired?" gets asked on a schedule rather than left to individual initiative. The records are only as valuable as the reviews.

**Pitfall 5: Triggers that are too vague to ever fire**
The tell: every record in your corpus ends with "revisit if circumstances change significantly" or "review annually" with no named owner. Nobody can point to a case where a trigger actually caused a decision to be reopened.
Fix: A trigger is a test, not a sentiment. It should be specific enough that a reasonable person could evaluate whether it has fired. "Revisit if our NPS in this segment drops by more than ten points" is a trigger. "Revisit if customer satisfaction declines" is not — it's too easy to rationalize that satisfaction hasn't declined enough to warrant reopening. And every trigger needs an owner: a specific role or person who is responsible for watching for it.

**Pitfall 6: Confusing the decision record with a ratification document**
The tell: records are written to justify decisions that were already made in private, to create a paper trail for compliance, or to perform rigor rather than achieve it. The options section lists two real options and one straw man. The assumptions section covers only the favorable ones. The record exists to say "we have a record" rather than to capture genuine reasoning.
Fix: The audience for a decision record is a future reader who needs to audit the process, not an approver who needs to be satisfied. Write it as if the future reader is intelligent, skeptical, and has access to the actual outcome — because they will. A flattering record is worse than no record, because it trains future readers not to trust the corpus.

---

## Terms used

**Decision record** — A written document, created at the time of a consequential decision, that captures the context, options considered, the decision itself, the assumptions and uncertainty held at that moment, the rationale, and a review trigger. Its purpose is to make the decision process auditable by future readers who were not present.

**Architecture decision record (ADR)** — The software engineering practice of writing decision records specifically for significant architectural choices in a codebase. The organizational decision record is the same concept applied to business and operational decisions.

**Assumptions log** — The section of a decision record that explicitly names the beliefs the decision rests on, along with the confidence level and the reasons each assumption might prove wrong. The most important and most neglected element of a decision record.

**Review trigger** — An explicit commitment, written into the decision record at the time of the decision, stating what conditions or time horizons should cause the decision to be revisited. Takes two forms: condition-based (specific observable events) and time-based (dates or intervals). Requires an owner.

**Institutional memory** — The accumulated understanding within an organization about why things are the way they are, how past decisions were made, and what has been learned over time. Decision records are a mechanism for making institutional memory explicit and durable rather than locked in individual heads.

**Legibility** — The quality of a document that allows a reader who was not present when it was written to fully understand the context, reasoning, and decisions it contains, without needing supplementary explanation. A decision record must be legible to people who were not in the room and may join the organization years later.

**Decision quality** — A judgment of how good a decision was based on the reasoning, information available, and process at the time it was made — independent of how the outcome turned out. The purpose of a decision record is to preserve the information needed to evaluate decision quality.

**Outcome quality** — How the actual result of a decision turned out. Distinct from decision quality: good decisions can produce bad outcomes, and bad decisions can produce good outcomes, due to variance and luck.

**Process vs. outcome** — The distinction between how a decision was made (the process, which is under our control) and what resulted (the outcome, which is not fully under our control). Decision records focus on preserving the process for future audit.

**Resulting** — The cognitive error of judging the quality of a decision by its outcome rather than by the quality of the reasoning at the time. Decision records combat resulting by preserving the state of knowledge that should be used to evaluate the call.

**Calibration** — The property of a forecaster or decision-maker whose stated confidence levels match actual frequencies — their seventies really come true about seventy percent of the time. Decision records feed calibration by creating a historical record of assumptions and confidence levels that can be checked against actual outcomes.

**Do-nothing option** — The explicit choice to take no action and accept the status quo. Should always appear in the options section of a decision record, even if it was quickly ruled out, because naming it forces clarity about why action was preferable to inaction.

**Hindsight bias** — The tendency to remember past beliefs as more accurate than they were, or to feel that outcomes were predictable in advance when they were not. Decision records combat hindsight bias by preserving the actual state of knowledge at decision time before the outcome is known.

**Decision rot** — The gradual decay of a once-reasonable decision into a wrong answer as circumstances change, assumptions fail, or new information arrives — without anyone noticing because no review mechanism was in place. Review triggers are the primary defense.

**Blast radius** — The scope of harm if a decision turns out to be wrong: how many people, resources, or outcomes are affected. A relevant input to deciding whether a decision warrants a full decision record.

**Reversibility** — The degree to which a decision can be undone or changed without significant cost or harm. Highly reversible decisions generally warrant lighter documentation than irreversible ones.

---

## Going deeper

**Read:** Michael Nygard's writing on architecture decision records is the cleanest articulation of the practice in a software context and translates directly to organizational decisions. The core insight — that you are writing for the future reader who lacks your present context — is exactly right.

**Read:** Jeff Bezos's distinction between one-way and two-way doors (from Amazon's shareholder letters) is the calibration lens for deciding which decisions deserve records. Rung 2 covers this in depth; review it alongside this lesson to sharpen your trigger for when to write a record.

**Practice:** Find a consequential decision your team has made in the past six months for which no record exists. Reconstruct it as honestly as you can — talk to the people in the room, resist the urge to flatten uncertainty that actually existed. Write the assumptions section last, after you've forced yourself to ask what was uncertain at the time. Notice where the reconstruction feels uncomfortable, where memory has already smoothed over the real uncertainty. That discomfort is showing you the gap the practice is designed to close.

**Practice:** Look at your team's most recent significant decision. Before you know how it turns out, write the decision record. Set a specific review trigger with an owner and a date. In three months, honor it: pull the record, check the assumptions, update the review log. Do this consistently for two quarters. Notice whether your assumptions get more accurate. Notice whether the organization gets better at naming uncertainty.

**Bridge to Rung 10:** A single decision record improves one decision's legibility. A habit of writing decision records improves a team's legibility. But neither of those things, by itself, creates a culture where good decision-making is the default. Rung 10 asks the harder question: how do you design an organization so that the path of least resistance leads to good decisions — and so that when consequential calls are made, they land with the people who have to execute them? The answer involves the operating model of decision-making itself: which decisions are pushed down versus escalated, how decisions are communicated to skeptics, and what defaults and norms make rigor feel like the natural way rather than an imposed overhead. Decision records are a tool inside that culture, not a substitute for it.
