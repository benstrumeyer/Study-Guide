# Aligning Across Teams
> Your migration is their tax: alignment means translating your proposal into each team's currency and agreeing on how the decision will be made — not getting everyone to love it.

**Tier:** 8/10 - Cross-Team Aligner | **Lesson handle:** `aligning-across-teams`

## Intuition

Everything up to this rung worked inside one blast radius: one team, one design review, one room of people who mostly share your incentives. Rung 8 is where that stops. You want to deprecate the legacy auth service, standardize on one event schema, or move three teams onto a shared platform — and suddenly the people you need to move don't share your OKRs, don't attend your standup, and don't get promoted for helping you.

Here is the uncomfortable core of cross-team work: **your project is their tax.** The migration that is the centerpiece of your quarter is, to the Payments team, an unfunded interruption to *their* quarter. They are not wrong to see it that way. Their roadmap was set before you showed up, their oncall is already loud, and their director will not remember "helped Platform with a schema change" at calibration time. If you walk in expecting enthusiasm because your proposal is technically correct, you're replaying the "lone correct engineer" failure mode from Rung 1 — just at org scale, where it costs more.

The rungs below this one gave you the tools; this rung is about deploying them across an incentive boundary:

- Rung 3 (Cohen & Bradford's currencies) told you influence is exchange. Cross-team, the exchange is explicit: what does Payments *get* for paying your tax?
- Rung 5 (pre-wiring) told you to socialize before the forum. Cross-team, the "forum" is a kickoff or a leads sync, and the pre-wiring happens team by team, in a deliberate order.
- Rung 7 (disagree-and-commit) told you how to lose gracefully. Cross-team, you need something stronger: a *shared understanding of how the decision gets made at all*, because with no common manager, "who decides?" is genuinely ambiguous.

The Handle for this rung is the whole lesson in one line: **alignment isn't everyone agreeing — it's everyone able to say what was traded and why they can live with it.** A team that can articulate "we're taking two weeks of migration pain in Q3 because we get off the deprecated client before the security deadline, and Platform is writing the codemod" is aligned. A team that nodded in a meeting and quietly deprioritized your work is not — no matter how positive the meeting felt.

## What's actually happening

### Why cross-team is structurally different

Within a team, disagreements are usually about *approach* — everyone already wants roughly the same outcome. Across teams, disagreements are about *whether the work should exist on their books at all*. Three structural facts drive this:

1. **Incentives are local.** Teams are rewarded for their own metrics: their reliability, their feature throughput, their OKRs. Anything that doesn't move those numbers is overhead, however virtuous. This isn't cynicism; it's how orgs deliberately focus attention. Will Larson makes this point throughout *Staff Engineer*: most organizational friction that looks like obstruction is just other people rationally pursuing the goals they were given.

2. **There is no shared decider in the room.** Inside a team, the tech lead or EM can break ties. Across teams, the nearest common authority might be a VP three levels up who has thirty seconds of attention for your topic per quarter. Escalating everything to that person is both slow and credibility-expensive (Rung 2: escalation withdrawals are large). So cross-team decisions mostly have to be *self-arbitrating*: the participants must agree in advance on how they'll decide.

3. **Trust starts near zero.** Your credibility account (Rung 2) is full with your own team and nearly empty with a team that's never worked with you. Deposits transfer imperfectly across org boundaries. This is why cross-team asks that feel small to you feel risky to them — they can't yet price your say-do ratio.

### Cohen & Bradford at org scale

Cohen & Bradford's exchange model (*Influence Without Authority*) says influence works when you offer currencies the other party values. At the individual level (Rung 3), currencies were things like recognition, learning, time. At the team level, the currency list shifts:

- **Roadmap relief** — you do part of the work: codemods, migration scripts, PRs into their repo, a shared engineer for two weeks.
- **Oncall relief** — your change retires alerts, deletes a flaky dependency, or shrinks their pager surface.
- **Metric contribution** — your proposal moves a number *they* are accountable for (latency, cost, incident count), and you help them claim it.
- **Risk reduction** — you take a compliance deadline, a deprecation, or a security finding off their worry list.
- **Political cover** — a written decision record they can point at when their director asks why they spent time on this.
- **Reciprocal priority** — a concrete, dated commitment that when they need something from your team, they jump the queue.

Cohen & Bradford's other cross-team-critical rule: **assume potential allies, not enemies.** The team stonewalling your migration is not hostile; they are protecting commitments they made to someone else. The moment you model them as adversaries, your emails start sounding like litigation, and they respond in kind. Model them as allies with a resource problem, and the conversation becomes "how do we make this affordable for you?" — which is a conversation people actually join.

### Consensus vs consent vs a named decider

The most common cross-team failure isn't disagreement — it's *ambiguity about what agreement even means*. Three distinct decision modes get blurred into the mush word "alignment":

| Mode | The bar | Speed | Fails when |
|---|---|---|---|
| **Consensus** | Everyone actively agrees this is the best option | Slowest | Any party can stall forever; converges to the least objectionable (often worst) option |
| **Consent** | Nobody has a *reasoned, stated* objection they can't live with — "safe to try" | Medium | Objections aren't genuinely harvested, so silence gets mistaken for consent |
| **Named decider** | One agreed person decides after hearing input | Fastest | The decider is named *after* conflict starts, so the naming itself becomes the fight |

Staff-level judgment is picking the mode *before* the disagreement, and saying it out loud: "This is a consent decision — I need each team to either raise a blocking objection by Friday or we proceed," or "Priya is the decider on the schema question; the working group is advisory." Most cross-team standoffs you'll be dragged into are not disputes about technology. They are disputes between people who each silently assumed a different decision mode — one thought they had a veto, one thought majority ruled, one thought the doc author decides.

A useful default for technical cross-team decisions: **consent with a named tiebreak decider.** You get the speed of consent, and when a genuine impasse appears, everyone already knows whose call it is — so escalation is a pre-agreed step, not a betrayal.

### Sequencing: the order of yeses

Yeses are not independent events. Each early agreement changes the price of the next one:

- **Credibility transfer.** "Search has already signed up for the Q3 window" tells the next team that someone with skin in the game vetted this.
- **Cost proof.** The first migrated team turns your effort estimate from a claim into a fact ("took Search six engineer-days, here's their writeup") — this is Rung 6, artifacts beat opinions, applied to the migration itself.
- **Default-setting.** After three of five teams agree, the question stops being "should we do this?" and becomes "when do the last two land?" The social default has flipped.

So sequence deliberately. Start with the team that has the most to gain and the least to pay — your natural first ally. Go *early* to the team most likely to object hard (your Rung 5 instinct: harvest the objection privately while it's cheap), but don't necessarily ask them to commit first. And identify the *bellwether* — the team others watch. In many orgs there's one team whose adoption signals "this is real"; their yes is worth two of anyone else's.

### Working groups and coalitions

When a decision genuinely spans teams, a lightweight working group beats serial 1:1 diplomacy: one named representative per affected team, a written charter (what's in scope, what decision mode, what deadline), and a default expectation that it *disbands* when the decision ships. The charter matters more than the meetings — it's what prevents the group from becoming a standing committee that meets forever and decides nothing.

The trap: a working group with no decision mode is just a recurring meeting where everyone restates their team's position. If you convene one, put the decision mode in the invite.

### Making cooperation cheap

The compounding move at this rung: teams involve you early *when involving you is cheaper than routing around you*. That means:

- **You do the annoying part.** You write the first draft of their migration PR. You bring the codemod. Rung 6's paved-road idea, pointed across the org boundary.
- **You are predictable.** Written asks, real dates, no surprise scope. A team that has been burned by "one small schema change" that became a quarter of churn will make every future team pay for that burn.
- **You leave a record they can use.** The decision doc that protects *them* — "we did this because of the agreed deprecation, here's the sign-off" — is political cover, one of the most underrated currencies.

Over time this becomes reputation-level: "loop in Platform early, they make it easy" is durable influence you never have to spend down.

## The workflow (copy this)

When you need N teams to move (a migration, a standard, a shared component):

1. **Map the teams like stakeholders (Rung 3, one level up).** For each affected team: What do they gain? What do they pay (the tax, in engineer-days and oncall risk)? What currency do they trade in? Who is their real decider (often the EM or TL, not the loudest engineer)? → verify: you can state each team's cost *in their words* before you've talked to them, then correct it when you do.

2. **Translate the proposal per team.** One core doc, plus a short per-team framing: what changes for *them*, what it costs *them*, what they get, what you'll do to shrink the bill. Never send the generic pitch to everyone. → verify: each team's version leads with their metric or their pain, not yours.

3. **Set the decision mode before the first group conversation.** Decide — and write down — whether this is consent, consensus, or a named decider, and who breaks ties. Get the mode itself agreed 1:1 with each lead. → verify: any participant, asked "how does this get decided?", gives the same answer.

4. **Sequence the yeses.** First: the team with the best gain-to-pain ratio. Early (for input, not commitment): the hardest objector. Watch for the bellwether. → verify: you have a written order and a reason for each position in it.

5. **Pre-wire team by team (Rung 5 at scale).** 1:1 with each team's lead before any group forum. Harvest objections, fold their fingerprints into the doc, and record what they said they could live with. → verify: no objection surfaces in the group forum that you're hearing for the first time.

6. **Shrink each team's bill with artifacts (Rung 6).** Codemods, migration guides, a done-for-you first PR, a rerunnable benchmark on *their* workload. → verify: the first migrated team's actual cost is written up and shareable.

7. **Convene the forum as ratification.** Working group or leads review — with charter, decision mode, and deadline in the invite. The meeting confirms trades already negotiated; it doesn't open them. → verify: the meeting output is a decision record naming what each team traded and the dates.

8. **Publish the trade ledger.** A short decision doc: what was decided, decision mode used, what each team gives and gets, dates, and what would reopen the decision (Rung 7's reopening criteria, now multi-team). → verify: six weeks later, a skeptical director on any team can reconstruct why their team said yes.

```mermaid
flowchart TD
    A[Cross-team decision needed] --> B{Can one team's<br>choice bind the others?}
    B -- No, each team just adopts<br>at their own pace --> C[Consent per team:<br>paved road + deadline<br>no group forum needed]
    B -- Yes, one shared choice --> D{Is there a genuine<br>best-answer dispute?}
    D -- No, mostly logistics --> E[Consent: written proposal,<br>blocking objections by date,<br>silence = proceed]
    D -- Yes --> F{Do the teams trust each<br>other enough to converge?}
    F -- Yes --> G[Working group with charter:<br>consent + named tiebreak decider]
    F -- No --> H[Name the decider FIRST,<br>agree the mode 1:1,<br>then gather input]
    C & E & G & H --> I[Publish decision record:<br>who traded what, dates,<br>reopening criteria]
```

**The decision mode is chosen by the shape of the decision — and it's always chosen *before* the disagreement, never during it.**

## Produce the artifact

Build a **cross-team alignment brief** for a real (or realistic) migration touching at least three teams — this is the doc you'd actually work from, not a homework essay. One page per section:

1. **The team ledger.** A table: team · what they gain · what they pay (in engineer-days and risk, honestly estimated) · their currency · their real decider · predicted objection. Force yourself to fill in "what they pay" *first* — if the tax column is vague, you haven't done the work.

2. **Per-team framing paragraphs.** Three short pitches for the same proposal, one per team, each leading with that team's metric or pain. Read them side by side: if you could swap the team names without anyone noticing, rewrite them.

3. **Decision mode declaration.** One paragraph: the mode (consent / consensus / named decider), who breaks ties, the objection deadline, and what counts as a blocking objection vs a preference.

4. **The yes-sequence.** An ordered list of teams with one sentence per entry explaining why this position ("first: gains most, pays least"; "second: bellwether — Infra adopting signals seriousness to everyone else").

5. **The trade ledger (post-decision skeleton).** The template you'd publish after the forum: decided / mode used / each team's give-and-get with dates / reopening criteria.

Then run the acid test: hand the brief to someone playing the most-taxed team's EM and let them attack section 1. If they say "you underestimated our cost," you've built the artifact correctly — that correction happening *now*, on paper, is the whole point.

## Pitfalls

**Pitching your reasons to their team.** The single most common failure: you present the migration in terms of *your* goals ("this unblocks the platform consolidation OKR") to a team that is not measured on your OKR. Every pitch across a team boundary must be denominated in the listener's currency. If you can't find any currency they'd accept, that's not a messaging problem — your proposal may genuinely be a bad trade for them, and you need to change the proposal (fund the work, shrink the ask, shift the date), not the adjectives.

**Mistaking a friendly meeting for alignment.** Teams say encouraging things in meetings because meetings are social. Alignment is measured in *scheduled, named, dated* commitments: "Dana from Payments, two weeks in the sprint starting Oct 6." If the meeting ends with vibes instead of a ledger entry, you have a pleasant memory, not alignment.

**Leaving the decision mode implicit.** If you never said "this is consent-based with Priya as tiebreak," then when conflict hits, you'll spend three weeks arguing about *how to argue*. Worse, someone will assume they had a veto they didn't have, feel ambushed, and burn trust you needed. Name the mode while everyone's calm.

**Chasing consensus on a decision that only needed consent.** Consensus feels virtuous and inclusive, but demanding that five teams all actively *prefer* your option hands each of them a veto and converges on the blandest compromise. Most technical decisions only need "no one can name a reasoned objection they can't live with." Save consensus-seeking for the rare decisions that are cheap to discuss and ruinous to impose.

**Escalating as an ambush.** Going over a team's head *without telling them* converts a resource negotiation into a war. If you must escalate a genuine impasse, do it the Rung 7 way, adapted: tell the other lead first ("we're stuck; I think we need Priya to call it — want to write the options up together?"), present both positions fairly, accept the outcome fully. A joint escalation is a process; a surprise escalation is a betrayal.

**Winning the commitment and losing the follow-through.** Cross-team commitments decay silently — reorgs, oncall fires, a new director. The published trade ledger plus a light periodic check-in ("still on for the Oct window?") is what keeps a yes a yes. If their situation changed, renegotiate openly rather than letting the commitment die of neglect; a renegotiated trade preserves the relationship, a quietly-defaulted one poisons the next ask.

**Doing all of this and forgetting reciprocity.** If Payments took your tax this quarter, their next ask of your team jumps the queue — and you say so, and you make it happen. Cohen & Bradford's exchange model is not a one-shot trick; teams have long memories, and the second migration you run is priced by how the first one felt.

> **Common misconception:** "If the proposal is good for the company, other teams are obligated to prioritize it — and if they don't, that's a dysfunction to escalate." No. Teams are *built* to prioritize their local goals; that's what focus means. A proposal that's good for the company but unfunded for the team paying its cost is an incomplete proposal. Completing it — finding the currency, shrinking the bill, or getting the tax explicitly funded by someone with the authority to fund it — is precisely the staff engineer's job, not an injustice done to the staff engineer.

## A realistic scenario: the event-schema migration

You're driving a migration from ad-hoc event payloads to a shared, versioned schema registry. Three teams must adopt: **Search** (wants it — schema drift breaks their pipelines monthly), **Payments** (neutral — no pain, real cost), and **Growth** (opposed — mid-quarter on a launch, sees only tax).

**Wrong opening, with Growth's tech lead:**

> **You:** Hey Marcus — we're standardizing event schemas org-wide this quarter. Platform's committed to it at the leads level. We need Growth's producers migrated by end of Q3.
> **Marcus:** We're launching referrals in Q3. This isn't on our roadmap.
> **You:** It's a company-wide initiative. It'll only take a couple of weeks.
> **Marcus:** Everything "only takes a couple of weeks." Send me the doc, we'll look after launch.

You led with your mandate (his least favorite currency), quoted your estimate of *his* cost, and got a soft no that will cost a quarter to reverse. Compare:

**The sequenced version.** First, Search — best gain-to-pain ratio:

> **You:** Priya, you paged twice last month on schema drift from Growth's events, right?
> **Priya:** Three times.
> **You:** The registry makes producer-side breakage a build failure instead of your 2 a.m. page. Search adopting first means your pipelines get validation soonest — and honestly, your writeup of the migration cost is what makes the case to everyone else.
> **Priya:** If you bring the codemod, we can slot it in in two weeks.

Search migrates; actual cost: five engineer-days, written up. *Now* Growth, and notice the currency shift:

> **You:** Marcus — not asking for Q3, I know referrals owns your quarter. Two things. One: Search adopted last sprint, five engineer-days total, here's their writeup — and we drafted the first PR for your top three producers already. Two: the thing in it for you — the drift alerts you get paged on when Search's pipeline chokes on your events? Those become compile-time failures on *our* side. That's pager noise off your team permanently.
> **Marcus:** ...What do you need and when?
> **You:** Consent by Friday on the schema shapes for your three producers — thirty minutes of Dana's review, since she knows those payloads. Actual migration in your first post-launch sprint, October. And it's in the decision doc that Growth's window is October, so nobody upstream pings you in August.
> **Marcus:** Dana can review Thursday. If the shapes are sane, October works.

Same proposal, same tax — but denominated in Marcus's currencies (pager relief, roadmap protection, a shrunk bill, political cover in writing), sequenced after a cost-proving first adopter, with a decision mode ("consent by Friday") and a date. That's what alignment looks like at the moment of purchase.

```mermaid
sequenceDiagram
    participant You as You (Platform)
    participant S as Search (ally)
    participant P as Payments (neutral)
    participant G as Growth (objector)
    You->>S: 1:1 - pitch in their currency (pager relief), ask to go first
    S-->>You: Yes + migration cost writeup (artifact)
    You->>G: Early 1:1 - harvest objections only, no commitment ask
    G-->>You: "Not in Q3" - real constraint recorded
    You->>P: Pitch with Search's cost data + drafted PRs
    P-->>You: Consent, dated window
    You->>G: Return with proof, shrunk bill, post-launch window
    G-->>You: Consent, October window
    You->>You: Publish trade ledger - who gave what, got what, by when
```

**Each yes is engineered to lower the price of the next one — the objector is heard first but asked last.**

## Terms used

- **Consent (decision mode)** — proceed unless someone raises a reasoned objection they can't live with; "safe to try," not "everyone's favorite."
- **Consensus** — everyone actively agrees; expensive, veto-prone, reserved for decisions that are ruinous to impose.
- **Named decider** — one pre-agreed person makes the call after input; the naming must precede the conflict.
- **Currency (Cohen & Bradford)** — what a party values and will trade for: roadmap relief, oncall relief, metrics, risk reduction, political cover, reciprocal priority.
- **Trade ledger / decision record** — the published account of what was decided, how, what each team gave and got, and what would reopen it.
- **Bellwether team** — the team whose adoption signals to the rest of the org that a change is real.
- **Paved road** — making the desired path the cheapest path (codemods, drafted PRs, migration guides); Rung 6 pointed across a team boundary.
- **Pre-wiring / nemawashi** — socializing and objection-harvesting 1:1 before the group forum (Rung 5).
- **Working group charter** — the written scope, decision mode, membership, and end condition that keeps a working group from becoming a permanent committee.

## Going deeper

- **Cohen & Bradford, *Influence Without Authority*** — the exchange model and currencies this lesson scales up; their chapters on influencing other groups and "assume all are potential allies" are the direct source for the team-ledger thinking.
- **Will Larson, *Staff Engineer*** — the "Getting things done" and "Being right isn't enough" threads; Larson's writing on managing organizational surface area maps closely to making cooperation cheap. His site (staffeng.com) also collects practitioner stories of exactly these migrations.
- **RFC/design-doc culture (Rung 4)** — your cross-team decision record is a design doc whose audience is five directors who weren't in the room.
- The consent-based decision framing ("no reasoned objection you can't live with") comes from sociocratic practice and is widely adapted in engineering orgs; treat the version here as the industry-adapted form, not the full formal method.
- Revisit **L03** before running your first real multi-team ledger, and **L07** before your first cross-team escalation — those are the two rungs this one leans on hardest under pressure.

## Check yourself

1. Why is "your migration is their tax" a structural fact rather than a sign of a dysfunctional org — and what does that imply about whose job it is to make the trade work?
2. Distinguish consensus, consent, and a named decider. Which default does this lesson recommend for most cross-team technical decisions, and why?
3. You get an enthusiastic meeting with three teams and everyone says the proposal "makes sense." What do you actually have, and what converts it into alignment?
4. In what order should you engage the eager ally, the neutral team, and the hard objector — and why is the objector engaged *early* but asked to commit *last*?
5. Name four team-level currencies from the Cohen & Bradford exchange model as applied in this lesson, and give a concrete example of paying each.

<details><summary>Answers</summary>

1. Teams are deliberately incentivized on local goals — that's what organizational focus *is*. So a cross-team proposal that's unfunded for the team paying its cost is an incomplete proposal, not an injustice. Completing it (finding their currency, shrinking their bill, or getting the tax explicitly funded) is the proposer's job — i.e., yours.
2. Consensus: everyone actively agrees (slow, veto-prone). Consent: nobody has a reasoned objection they can't live with — "safe to try." Named decider: one pre-agreed person calls it after input. Recommended default: **consent with a named tiebreak decider**, chosen and announced *before* any disagreement — you get speed, plus a pre-agreed escalation path so a tiebreak isn't a betrayal.
3. You have social goodwill, not alignment. Alignment is measured in scheduled, named, dated commitments recorded in a published trade ledger: which engineer, which sprint, what each team gives and gets, and what would reopen the decision.
4. Ally first (best gain-to-pain ratio; their adoption produces a cost-proving artifact). Objector early for *input only* — harvest their objections privately while changing the proposal is cheap. Neutral team next, armed with the ally's real cost data. Objector asked to commit last, when the bill has shrunk, the proof exists, and the social default has flipped.
5. Examples: **roadmap relief** — you write the codemod and the first PRs into their repo; **oncall relief** — your change turns their pager noise into compile-time failures; **political cover** — the decision doc records their agreed window so nobody upstream pressures them early; **reciprocal priority** — their next ask of your team jumps the queue, in writing. (Also acceptable: metric contribution, risk reduction.)

</details>

## TL;DR

- Cross-team work crosses an incentive boundary: your project is their tax, and that's by design, not dysfunction.
- Cohen & Bradford scaled up: influence other teams by trading in *their* currencies — roadmap relief, oncall relief, their metrics, risk reduction, political cover, reciprocal priority.
- Never send the generic pitch; denominate every ask in the listener team's currency, and if no currency works, change the proposal, not the adjectives.
- Name the decision mode (consensus / consent / named decider) *before* disagreement; default to consent with a pre-agreed tiebreak decider.
- Most cross-team standoffs are two parties who assumed different decision modes — the mode dispute, not the tech dispute, is what you're actually resolving.
- Sequence yeses: best gain-to-pain first, objector heard early but asked last, watch the bellwether; each yes lowers the price of the next.
- Shrink the bill with artifacts: codemods, drafted PRs, and the first adopter's written real cost beat any estimate you could quote.
- A friendly meeting is not alignment; a published trade ledger — who gives what, gets what, by when, and what reopens it — is.
- Escalate impasses jointly and openly (write up both positions together), never as an ambush.
- The rung's handle: alignment isn't everyone agreeing — it's everyone able to say what was traded and why they can live with it.
