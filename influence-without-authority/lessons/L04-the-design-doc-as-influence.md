# The Design Doc as Influence

> A design doc isn't a record of your thinking — it's your thinking, deployed as an agent that argues your case in rooms you'll never enter.

**Tier:** 4/10 - Persuasive Writer | **Lesson handle:** `design-doc-as-influence`

## Intuition

You've earned credibility (Rung 2). You've mapped who cares about what and what currency they trade in (Rung 3). Now you need to actually move a decision — and here's the constraint nobody warns you about: **you can't be in every conversation where your proposal gets decided.**

The real decision about your proposal doesn't happen in the review meeting. It happens when your skeptical principal engineer reads the doc at 9pm and either nods or starts drafting objections. It happens when the platform team's manager forwards it to her tech lead with "thoughts?" It happens in a Slack DM between two people you've never met. You are absent for almost all of the deliberation that determines your outcome.

This is why the design doc is the staff engineer's single highest-leverage influence instrument. The handle for this rung says it exactly:

> *A good design doc is you, cloned, arguing your case in every room you're not in.*

A verbal pitch decays the moment you stop talking. A doc persists, replicates, and argues while you sleep. But — and this is the part most engineers get wrong — a doc only works as a clone of you if it's built to persuade, not just to document. Most design docs are written as records: "here's what I decided and why I'm right." Those docs don't clone you; they clone a strawman of you — one that can't answer objections, concedes nothing, and gets defensive by omission.

The docs that actually move decisions share a different architecture: they start from a problem everyone already feels, they compare options honestly, they make the opposing case *better than the opposition would*, and they state — in writing — what evidence would change the author's mind. That last move is the strangest and the strongest, and we'll spend real time on it.

Will Larson makes a version of this point throughout *Staff Engineer*: being right isn't enough, and much of staff-level work is creating and shepherding written artifacts — because writing is how technical direction scales beyond the rooms you can physically occupy.

## What's actually happening

### Why writing beats talking, mechanically

Three properties make the written doc structurally superior to verbal advocacy for anything contested:

1. **Asynchrony.** Readers engage when they have attention to spare, not when you ambush them in a meeting. A skeptic reading at their own pace is far more persuadable than a skeptic put on the spot in front of colleagues, where changing their mind costs face. (This is the seed of Rung 5 — pre-wiring — but it starts with having something worth circulating.)
2. **Fidelity.** Your argument arrives intact. When your idea travels by hallway retelling, it mutates — usually into its weakest form, because the reteller remembers the conclusion but not the reasoning. A doc carries the reasoning with the conclusion, in your words, every time.
3. **Forced rigor.** Prose exposes hand-waving that slides by in conversation. "We'll handle migration incrementally" survives a meeting; it dies on the page when a reader asks "incrementally *how*?" Writing the doc frequently changes your own position — which is the doc doing its first influence job on its first reader: you.

### The record-doc vs the influence-doc

Here's the distinction this whole rung turns on. Both look like design docs. Only one moves decisions.

| Dimension | Record-doc (common) | Influence-doc (what you want) |
|---|---|---|
| Opens with | The solution ("This doc proposes adopting X") | The problem, in terms the reader already feels |
| Alternatives section | Perfunctory; strawmen listed to be dismissed | Steel-manned; the best case for each option, including "do nothing" |
| Tradeoffs | Hidden or minimized ("minor migration cost") | Named plainly, with the author's judgment about why they're worth it |
| Falsifiability | None — the conclusion is fixed | Explicit: "here's what would change my mind" |
| Written for | The author's future self, or an approval checkbox | The busiest, most skeptical reader in the audience |
| Effect on skeptics | Triggers objection-drafting | Disarms — their objection is already in the doc, taken seriously |

**A record-doc defends a conclusion; an influence-doc walks the reader through the decision until your conclusion becomes theirs.**

### Problem-first structure

The single biggest structural error is leading with the solution. When a doc opens "This RFC proposes migrating to event-driven ingestion," every reader immediately sorts into for/against — before they've engaged with a single line of your reasoning. You've started a debate instead of a shared investigation.

Problem-first structure delays that sorting. You open with the problem, stated concretely and in the reader's currency (Rung 3 vocabulary: the on-call team reads pages-per-week; the PM reads delayed launches; the director reads risk). If the reader finishes your problem statement thinking "yes, this is real and it's costing us," they are now *walking with you* toward a solution rather than defending a position against you. By the time they reach your proposal, they've traversed the same reasoning path you did — and a conclusion someone reaches feels different from a conclusion someone is handed.

### Steel-manning: the credibility multiplier

Steel-manning — presenting the *strongest* version of the opposing case, the opposite of strawmanning — is the highest-return section of any influence-doc, for three compounding reasons:

- **It pre-empts objections.** When the skeptic's argument is already in the doc, stated better than they'd have put it, they have nothing to add in the review — except, often, agreement that you've weighed it fairly.
- **It's a credibility deposit** (Rung 2, applied). A doc that concedes real costs signals an author who can be trusted on the parts you can't verify. A doc that claims its proposal has no downsides signals either dishonesty or shallow analysis, and readers discount everything else accordingly.
- **It occasionally saves you.** Sometimes, in the process of writing the strongest case against yourself, you discover it wins. That's not a failure of the doc — that's the doc preventing you from spending six months and a pile of credibility on the wrong thing.

The test: could the option's strongest advocate read your summary of their position and say "yes, that's my argument"? If not, keep writing.

### "What would change my mind"

An explicit falsifiability clause — "If the benchmark shows p99 under 50ms on the current stack, this proposal is unnecessary and I'll withdraw it" — does something subtle: it converts your doc from an opinion to be fought into a hypothesis to be tested. Opponents can't paint you as dogmatic when you've published your own exit condition. And it reframes the review meeting: instead of "is the author right?", the question becomes "has the stated condition been met?" — a far more tractable and less personal question. (It also sets up Rung 6: the artifact that tests the condition is often the next move, and Rung 7: having stated what would change your mind makes disagree-and-commit clean if you're overruled.)

### Writing for the busy skeptic

Design your doc for one imagined reader: the most skeptical person in your audience, reading on their phone, between meetings, with seven minutes. That reader determines your fate, and they impose hard constraints:

- **The first half-page must carry the whole argument.** Problem, proposal, main tradeoff, ask. Many deciders will read only this. If your doc's summary can't survive alone, the doc can't survive.
- **Skimmable structure.** Descriptive headings, tables for comparisons, bold for the load-bearing sentences. The skeptic navigates to the section they doubt; make it findable.
- **No throat-clearing.** Every paragraph of preamble is a reader lost. Cohen & Bradford's exchange lens applies to the *reading itself*: attention is a currency, and a bloated doc is an expensive purchase you're asking the reader to make on your behalf.

### The instrument family: one-pager, full design, ADR

Not every decision deserves a ten-page RFC, and using the wrong instrument is itself an influence error — a heavyweight doc for a small decision reads as bureaucracy; a one-pager for a cross-team migration reads as unseriousness.

```mermaid
flowchart TD
    A[You need a decision or alignment] --> B{Has the decision<br/>already been made?}
    B -- Yes --> C[ADR: record decision,<br/>context, consequences.<br/>Influences the FUTURE reader.]
    B -- No --> D{Is the direction itself<br/>still contested or fuzzy?}
    D -- Yes --> E[One-pager: problem + rough options.<br/>Buy agreement that the problem<br/>is worth solving BEFORE<br/>investing in a full design.]
    D -- No --> F{Cross-team impact,<br/>hard to reverse,<br/>or expensive?}
    F -- Yes --> G[Full design doc / RFC:<br/>options, steel-man, tradeoffs,<br/>falsifiability clause, ask.]
    F -- No --> H[Skip the doc.<br/>A conversation and a<br/>ticket are cheaper.]
```

**Match the instrument's weight to the decision's stakes and stage — a one-pager earns you permission to write the full design; an ADR makes a settled decision durable.**

Two notes on the family members people misuse:

- **The one-pager is a sequencing tool.** Its job is to get agreement that *the problem is worth solving* before you've sunk two weeks into a full design. If the one-pager dies, you've spent an afternoon, not a month — and you've learned the objection early, when it's cheap (Rung 5's logic, applied to documents).
- **The ADR (Architecture Decision Record) influences forward in time.** Its audience is the engineer two years from now asking "why on earth did they do it this way?" A good ADR — context, decision, consequences, alternatives considered — prevents the two most expensive futures: relitigating a settled decision, and cargo-culting a decision whose context has expired. That's influence over people who haven't joined the company yet.

## The workflow (copy this)

For a contested technical decision that warrants a full design doc:

1. **Write the problem statement first — and get it reviewed alone.** Before designing anything, write one page: what's broken, who it hurts, what it costs, in stakeholders' currencies. Circulate just this. → *Verify: at least two stakeholders (including one likely skeptic) confirm the problem is real and worth solving.* If they don't, stop — no solution doc survives a disputed problem.
2. **Enumerate options honestly — including "do nothing" and the option you dislike.** For each: strongest case for, real costs, who bears them. Write the opposing option's case *first*, while you're still able to be fair to it. → *Verify: the steel-man test — would that option's advocate sign off on your summary of their position?*
3. **Make your recommendation and show the tradeoff arithmetic.** Not "option B is best" but "option B costs us X, which I judge worth paying because Y; here's the judgment call I'm making and the values behind it." Separate facts (checkable) from judgments (arguable) explicitly. → *Verify: a reader can point to the exact sentence where your judgment enters.*
4. **Add the falsifiability clause.** One or two sentences: what evidence or condition would change your recommendation. Make it concrete and checkable. → *Verify: someone could actually run the test or observe the condition.*
5. **Compress the top.** Write the half-page summary last: problem, recommendation, main tradeoff, specific ask (approve? comment by Friday? assign a decider?). → *Verify: the seven-minute skeptic test — hand just the summary to a colleague; can they state your proposal and its main cost back to you?*
6. **Route it before the forum.** Send it 1:1 to your likely objector and key stakeholders *before* any group review, and revise so their fingerprints are visible. (This is Rung 5's territory — here, just know the doc is built to be circulated this way, with named open questions inviting exactly that engagement.)
7. **Close the loop in the doc itself.** After the decision: record the outcome, the decider, and the date at the top. If the decision went against you, record that too, cleanly (Rung 7 will cover the conduct; the doc covers the record). A doc trail of honest, well-run decisions — including lost ones — is a compounding credibility deposit.

## Produce the artifact

Take a real contested decision from your current work (or a past one you can reconstruct) and produce a full influence-doc skeleton, filled in:

```
# [Title: the problem, not the solution — "Ingestion pipeline falls over
   at 3x load" not "Proposal to adopt Kafka"]

**Status:** Draft | In review | Decided (outcome, decider, date)
**Author / Reviewers / Decider:**

## Summary (half page, written last)
Problem in one sentence. Recommendation in one sentence.
The main tradeoff, named. The specific ask and deadline.

## Problem
What's broken, who it hurts, what it costs — in the readers'
currencies, with real numbers where you have them.

## Options
For EACH (including "do nothing"):
- Strongest case for it (steel-manned)
- Real costs, and who bears them
- What it forecloses

## Recommendation
Which option, and the explicit judgment call: "costs X, worth it
because Y." Facts separated from judgments.

## What would change my mind
Concrete, checkable condition(s).

## Open questions
Genuine unknowns — invitations for reviewers to contribute,
not gaps you forgot to close.
```

Now run the two hard checks. **Steel-man check:** show the Options section to someone who favors a different option — do they accept your rendering of their case? **Skeptic check:** give a colleague only the Summary and seven minutes — can they state your proposal, its main cost, and your ask?

Then, as a second, smaller artifact: write a retroactive **ADR** (10–15 lines: context, decision, consequences, alternatives considered) for one already-settled decision on your team that people keep re-asking about. Post it where the question keeps coming up, and watch what happens to the question.

## Pitfalls

A worked scene first, because the most common failure is tonal, not structural. Priya (staff engineer) has written a doc proposing a move off the homegrown job scheduler. Marcus (senior engineer, wrote the scheduler) is her likely objector.

**The record-doc version of the review:**

> **Marcus:** Your alternatives section says the current scheduler "doesn't scale." It handled the Q4 spike fine.
> **Priya:** Right, but it required manual sharding, which —
> **Marcus:** Which took me an afternoon. The doc makes it sound broken. It's not broken.
> **Priya:** I didn't say broken, I said —
> *(The room is now watching two people defend positions. The doc has become an attack Marcus must repel. Whatever the merits, Priya is losing.)*

**The influence-doc version — because Priya steel-manned and routed early:**

> **Marcus:** I'll say this — the doc's case for keeping the current scheduler is basically the case I'd have made. The manual-sharding point is fair; it did cost us an afternoon per spike, and it's my afternoon.
> **Priya:** And the doc's honest that the migration costs your team a quarter. That's the real tradeoff. The line I'd point everyone at is the "what would change my mind" section — if the autumn load test shows the current scheduler holding at 5x with sharding automated, I withdraw this.
> **Marcus:** That's testable. I'd actually rather run that test than argue.
> *(The disagreement just converted into an experiment. Nobody lost face. This is the doc doing its job.)*

The pitfalls, named:

- **Solution-first framing.** Opening with the proposal sorts readers into camps before your reasoning gets a hearing. Problem first, always.
- **The strawman alternatives section.** Listing options only to dismiss them in one dismissive line each. Readers who favor those options feel misrepresented, and misrepresented people become opponents. Steel-man or don't bother.
- **Hiding the tradeoff.** "Minimal migration risk" when the migration costs another team a quarter. The team that bears the cost *will* read the doc, and one discovered euphemism poisons every claim you made honestly.
- **The doc as ambush.** Dropping a finished 12-pager into a review meeting where stakeholders see it for the first time. Even a perfect doc fails this way — people who feel steamrolled object on principle. (Rung 5 covers the fix in full.)
- **Length as a proxy for rigor.** A 20-page doc nobody finishes influences nobody. The busy skeptic gives you minutes; spend them on the contested parts, and cut everything that merely proves you did homework.
- **Ego fusion.** Writing "my proposal" in a way that makes any amendment a personal defeat. The doc should be built so reviewers can improve it — visible fingerprints from reviewers are a feature (they convert reviewers into co-owners), not a dilution.
- **Skipping the doc when you'd win anyway — or writing one when a chat would do.** Both errors cost you. Undocumented decisions get relitigated forever; ceremonial docs for trivial calls teach your org that docs are theater.

> **Common misconception:** "The design doc's job is to document my design — the persuading happens in meetings." Almost exactly backwards. For any contested decision, most of the persuading happens *asynchronously, in your absence*, when stakeholders read and forward and discuss the doc without you. The meeting mostly ratifies conclusions people brought into the room (Rung 5's whole thesis). If your doc can't argue on its own — problem-first, steel-manned, tradeoffs named, falsifiable — then the version of you present in most of the deliberation is mute, and you're relying on the one forum where minds change least.

## Terms used

- **RFC (Request for Comments):** a design proposal circulated for written feedback before a decision; the common name for design-doc culture in engineering orgs.
- **ADR (Architecture Decision Record):** a short record of a decision already made — context, decision, consequences, alternatives — aimed at future readers.
- **One-pager:** a brief problem-plus-rough-options doc used to win agreement that a problem is worth solving before investing in a full design.
- **Steel-manning:** presenting the strongest version of an opposing position (opposite of strawmanning).
- **Falsifiability clause:** an explicit statement of what evidence would change the author's recommendation.
- **Problem-first structure:** opening with the problem the audience already feels, deferring the proposal until the reader has walked the reasoning path.
- **Currencies (Cohen & Bradford):** the things each stakeholder values, in which costs and benefits should be denominated when you write for them.
- **Record-doc vs influence-doc:** this lesson's shorthand for a doc that defends a conclusion vs one that walks a reader to it.

## Going deeper

- **Will Larson, *Staff Engineer*** — the "Writing engineering strategy" and "Being right isn't enough" material; Larson's collected staff-engineer interviews repeatedly name design docs as the primary lever for technical direction at scale.
- **Cohen & Bradford, *Influence Without Authority*** — the exchange model; read your doc's tradeoff sections asking "in whose currency is this denominated?"
- **Michael Nygard's ADR format** — the original short template (context / decision / status / consequences) most ADR practice descends from.
- Study published RFC cultures with public archives — e.g., Rust RFCs or Python PEPs — specifically reading *rejected* proposals: notice how the strong ones steel-man alternatives and record why they lost, and how that record keeps its value.
- Reread your own last design doc against this lesson's table. Grade it record-doc vs influence-doc, section by section. This is the fastest way to feel the difference.

## Check yourself

1. Why does problem-first structure change how a skeptical reader engages with your proposal, compared to solution-first?
2. Name the three compounding reasons steel-manning the opposing option pays off, even when you're confident you're right.
3. What does an explicit "what would change my mind" clause convert your doc into, and how does it change the review meeting's central question?
4. You need buy-in that a problem is worth solving, but the direction is still fuzzy and contested. Which instrument do you reach for, and why not the full design doc?
5. What is the imagined reader you should design the doc for, and what two structural requirements do they impose?

<details><summary>Answers</summary>

1. Solution-first sorts readers into for/against camps before they've engaged with the reasoning — you start a debate. Problem-first gets the reader to agree the problem is real and costly *first*, so they walk the reasoning path with you; a conclusion they reach alongside you persuades far more than one they're handed.
2. (a) It pre-empts objections — the skeptic's argument is already in the doc, taken seriously, leaving them little to add but agreement that it was weighed fairly; (b) it's a credibility deposit — conceding real costs makes readers trust your claims on what they can't verify; (c) it occasionally reveals that the opposing case wins, saving you from championing the wrong thing.
3. It converts the doc from an opinion to be fought into a hypothesis to be tested. The meeting's question shifts from "is the author right?" (personal, intractable) to "has the stated condition been met?" (checkable, impersonal).
4. The one-pager: problem plus rough options. It buys agreement that the problem is worth solving before you invest weeks in a full design — and if it dies, you learned the objection when it cost an afternoon, not a month. A full design doc at this stage over-invests in a direction nobody has agreed to pursue.
5. The busiest, most skeptical reader — on their phone, seven minutes, between meetings. They impose: a first half-page that carries the entire argument (problem, proposal, main tradeoff, ask), and skimmable structure (descriptive headings, tables, findable sections) so they can navigate straight to what they doubt.

</details>

## TL;DR

- You're absent for most of the deliberation that decides your proposal; the doc is your clone in those rooms — build it to persuade, not just record.
- Record-doc defends a conclusion; influence-doc walks the reader to it. Only the second moves contested decisions.
- Problem first. Get agreement the problem is real before the reader ever sees your solution.
- Steel-man every alternative, including "do nothing" — pass the test where its advocate would sign your summary of their case.
- Name the tradeoffs plainly and denominate them in each stakeholder's currency (Cohen & Bradford); one discovered euphemism poisons the whole doc.
- Publish what would change your mind — it turns opinion into hypothesis and depersonalizes the review.
- Write for the seven-minute skeptic: the first half-page must carry the whole argument alone.
- Match instrument to stakes: one-pager to sell the problem, full RFC for contested/expensive/irreversible calls, ADR to make settled decisions durable, plain conversation for everything smaller.
- Circulate 1:1 before the forum; reviewer fingerprints convert reviewers into co-owners.
- Record outcomes in the doc — including losses. An honest decision trail is a compounding credibility deposit.
