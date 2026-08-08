# Solutions, Not Problems

> Turn every problem you carry upward into a decision your manager can make in ninety seconds — and know exactly which problems you shouldn't be carrying up at all.

**Tier:** 5/10 - Solutions, Not Problems | **Lesson handle:** `solutions-not-problems`

## Intuition

Two engineers walk into their manager's 1:1 in the same week, with the same underlying problem: the vendor API the team depends on is deprecating an endpoint in six weeks.

**Engineer A:** "Hey, so, the vendor is killing the v2 endpoint. That's going to break our ingestion pipeline. Not sure what we're going to do about it."

**Engineer B:** "The vendor is deprecating the v2 endpoint on August 30. Three options: migrate to their v3 API (about two weeks of work, cleanest long-term), pin to v2 through their paid extended-support tier (zero eng work, costs $800/month, buys us six months), or swap to a competitor's API (three-plus weeks, kills the vendor lock-in problem we've complained about, but riskiest on that timeline). I recommend v3 migration starting next sprint — it fits if we push the reporting revamp by one sprint. I need you to okay that reshuffle, or tell me the reporting date is harder than I think."

Both engineers spotted the problem. Both flagged it early — they've internalized the no-surprises rule from rung 3 and the "flag slippage with a revised plan" habit from rung 4. But look at what each one *handed* their manager. Engineer A handed over a worry. The manager now owns an open-ended problem: they have to go research options, guess at costs, and come back. Engineer A made their manager's day *heavier*. Engineer B handed over a **decision** — pre-chewed, costed, with a default already selected. The manager can say "yes, do it" in ninety seconds, or apply the one piece of context only they have ("actually, reporting is contractually committed — take the extended-support option and migrate in Q4").

That's the whole rung. This is where the handle earns its keep: *arrive with a recommendation and you're a peer; arrive with only a problem and you're a ticket.* Tickets get triaged, prioritized, and assigned — by someone else. Peers get consulted, trusted, and given bigger problems on purpose.

One warning before we go deeper, because this rung is the most commonly weaponized piece of managing-up advice: "bring me solutions, not problems" is *not* a rule that you must silently sit on problems you can't yet solve. That misreading causes real damage — engineers hiding risks for weeks while they hunt for a solution they may never find. The real rule is subtler: **bring every problem paired with the best next step you can currently offer** — and sometimes the best next step is honestly "I've spent two hours on this, here's what I've ruled out, and I need help." We'll draw that line precisely in the pitfalls section.

## What's actually happening

### Why recommendations change the transaction

When you bring a bare problem upward, three things happen mechanically:

1. **Ownership transfers.** The moment you say "not sure what we're going to do," the problem hops from your plate to theirs. Managers track open loops; you just gave them one. Every open loop you hand up is cognitive load on the person whose calendar is already the most fragmented on the team.
2. **You get evaluated as a sensor, not a processor.** You detected the problem — good, that's worth something. But detection is the cheapest part of the value chain. Analysis (what are the options?), evaluation (what do they cost?), and judgment (which one should we pick?) are where engineers demonstrate the thing that gets them trusted with scope. Handing up a bare problem shows you did step one of four.
3. **The decision degrades.** Your manager has less context on the technical details than you do. If they have to construct the options themselves, they'll construct worse options than you would have. Then they'll pick from worse options. Then you'll implement a worse plan. Bringing a recommendation isn't just self-interested career mechanics — it produces objectively better decisions, because the person with the most context did the analysis.

When you bring a recommendation, the transaction inverts. Ownership stays with you ("I'll drive the v3 migration"). You demonstrated the full chain: detect → analyze → evaluate → recommend. And the decision gets the benefit of both parties' context: your technical depth, their organizational picture. That combination — your depth plus their altitude — is the entire point of the manager relationship from rung 1. A recommendation is the interface where the two contexts actually plug into each other.

### The three-zone decision boundary

The deeper skill on this rung isn't formatting options memos — it's knowing **which problems belong in which zone**. Every problem you encounter falls into one of three:

| Zone | What it is | What you do | Example |
|---|---|---|---|
| **Yours alone** | Reversible, inside your scope, within norms your manager has already blessed | Decide, act, mention it in your status update after the fact | Which library to use for retry logic; refactoring a module you own; how to sequence your own sprint tasks |
| **Yours with a recommendation** | Affects others, spends meaningful money/time, hard to reverse, or sets a precedent — but you have the context to analyze it | Bring options + your pick + the specific decision you need | The vendor deprecation above; slipping a committed date; adopting a new service that ops will have to run |
| **Genuinely theirs** | Requires context or authority you don't have: budget, headcount, cross-team politics, personnel, commitments made above your head | Bring facts + the sharpest framing you can, explicitly *without* pretending you can recommend | "Team X says their VP committed us to this integration — did we actually commit?"; anything involving another person's performance |

Getting the zone wrong in either direction costs you:

- **Escalate a Zone 1 problem** and you look like you need permission to do your job. Do it habitually and you *train your manager to micromanage you* — you're demonstrating that decisions don't get made unless they're in the room. This is the quiet way engineers manufacture the micromanager they then complain about.
- **Silently decide a Zone 3 problem** and you've committed the org to something you didn't have the authority or context to commit it to. One bad unilateral call in Zone 3 drains more trust than fifty good calls in Zone 1 built up (that's the trust battery from rung 4 discharging at its fastest rate — surprises with consequences attached).

The boundary isn't fixed. It's *negotiated and it moves*. Early in a relationship with a new manager, your Zone 1 is small — more things need a check-in. Every time you bring a Zone 2 decision with a good recommendation and they say "yep, do that," a little more territory migrates into Zone 1. Six months of clean recommendations later, the same manager says "you don't need to ask me about vendor stuff under $1k/month — just tell me in the weekly." That sentence is the sound of the boundary moving. **This is the mechanism by which autonomy is actually granted:** not by asking for it, but by repeatedly demonstrating that your recommendations are what they would have decided anyway, until checking with them becomes obviously redundant.

You can accelerate this by making the boundary explicit — it's a clause in the communication contract from rung 3:

> **You:** "For decisions like this — vendor tools under $500 a month, no data leaving our VPC — do you want a heads-up before, or is after-the-fact in the weekly update fine?"
> **Manager:** "After the fact is fine. Loop me in before if there's customer data involved."

Two sentences, and you've replaced months of guessing with a stated rule.

### The options memo

For Zone 2 problems, the house format is the **options memo**. It has five parts and fits on half a page:

1. **The situation, in two sentences.** BLUF (rung 3): what happened, what's at stake, by when. No throat-clearing.
2. **Two or three options.** Not one (that's a demand dressed as a memo), not five (that's analysis dumped on the reader). Each option gets: what it is, cost (time/money/risk), and the main tradeoff. Include the honest downside of each — *especially your favorite*. A memo where your preferred option has no listed downside reads as advocacy, and managers discount advocacy.
3. **Your recommendation, with the reason.** One sentence of pick, one sentence of why. "I recommend B because it's the only option that holds the September date, and the tech-debt cost is contained to one module."
4. **The decision you need, and by when.** Named precisely. Not "thoughts?" but "I need a yes/no on pushing reporting by one sprint, by Thursday, or we lose the window."
5. **What happens if you hear nothing.** The default. "If I don't hear otherwise by Thursday, I'll start the v3 migration Monday." This is the single highest-leverage line in the memo — it converts your manager's silence from a blocker into a decision. (Use it honestly: the default should be your recommendation, stated in advance, not a trap.)

Why 2-3 options and not just your answer? Because options are how you *show your work* — they prove you saw the alternatives and rejected them for reasons, rather than anchoring on the first idea. And they give your manager a real choice, which matters: a memo with one option asks for a rubber stamp, and managers who feel they're rubber-stamping start digging to prove they're not. Options with an honest recommendation ask for *judgment*, which is what managers are for.

A useful pattern for the option set: **the cheap one, the right one, and the fast one.** (Sometimes two of those coincide — fine, then it's two options.) This covers the axes a manager actually trades off, and it inoculates you against the annoying-but-fair question "did you consider just doing the quick fix?"

### Escalation is not failure — dumping is

Escalating means moving a problem to someone with more authority or context *because the problem genuinely requires it*. Done well, escalation is a professional act that managers respect: it means you know where your authority ends. The failure mode isn't escalating — it's **dumping**, and the difference is entirely in what travels with the problem:

| | Dumping | Escalating well |
|---|---|---|
| **Timing** | Late — after you sat on it hoping it would resolve | Early — the moment it's clear the problem exceeds your zone |
| **Payload** | Emotion, blame, vagueness ("the other team is impossible") | Facts, timeline, what you've already tried |
| **Ownership** | Transferred entirely ("this is your problem now") | Retained ("I'll keep driving; I need you to unblock X specifically") |
| **Ask** | None, or "fix it" | One precise ask ("I need you to get their EM to commit a reviewer by Friday") |
| **Aftermath** | Manager starts from zero | Manager spends five minutes doing the one thing only they can do |

Here's escalation done well, as an interaction:

```mermaid
sequenceDiagram
    participant E as Engineer
    participant M as Manager
    participant O as Other team's EM
    E->>E: Tries direct route: asks peer team twice over 4 days, no reviewer assigned
    E->>M: "Payments hasn't assigned a reviewer for the schema change. I've asked in their channel Mon and Thu — nothing. This blocks the migration cutover on the 22nd. Ask: can you raise it with their EM this week? I'll have the PR review-ready by Wednesday."
    M->>O: One Slack message, EM-to-EM
    O->>E: Reviewer assigned next morning
    E->>M: In weekly update: "Payments review unblocked, cutover still on for the 22nd. Thanks for the nudge."
```

**An escalation done well is a five-minute favor with a closed loop — not a transferred burden.**

Notice the anatomy: the engineer tried the direct route first *and can prove it* ("Mon and Thu"), stated the concrete consequence ("blocks cutover on the 22nd"), made one specific ask that only the manager can do (EM-to-EM leverage), kept ownership of everything else ("I'll have the PR review-ready"), and — the step almost everyone skips — **closed the loop afterward**. Closing the loop is what makes your *next* escalation land instantly: your manager learns that when you escalate, it's real, it's specific, and it resolves.

### The full triage, end to end

Putting the zones and the escalation rules together, here's the decision procedure for any problem you encounter:

```mermaid
flowchart TD
    A[Problem detected] --> B{Reversible and inside\nmy agreed scope?}
    B -- Yes --> C[Zone 1: decide and act\nMention in next status update]
    B -- No --> D{Do I have the context\nto analyze the options?}
    D -- Yes --> E{Is it urgent —\nburning now?}
    E -- No --> F[Zone 2: options memo\n2-3 options + pick + ask + default]
    E -- Yes --> G[Flag NOW with best current thinking:\nimpact + what I'm doing this hour + when I'll know more]
    D -- No --> H{Is it truly theirs —\nbudget, personnel, politics,\ncommitments above me?}
    H -- Yes --> I[Zone 3: bring facts + sharp framing\nExplicitly hand over the decision]
    H -- No --> J[Timebox research 1-2 hrs\nthen bring problem + what I ruled out\n+ specific ask for help]
    G --> F
```

**Triage on two questions — can I decide this, and can I analyze this — and every problem routes to exactly one correct move.**

The two non-obvious paths in that chart are the ones that save careers. Path **G**: when something is on fire, the no-surprises rule outranks the recommendation rule — flag immediately with whatever you have, and upgrade to a proper options memo once the flames are contained. Path **J**: when you *can't* analyze it and it isn't theirs either, you don't sit on it until you can — you timebox, then bring the problem with your partial work attached. "I don't know yet" delivered early with a plan to find out is a solution-shaped update. Silence is not.

## The workflow (copy this)

When a problem lands on you, run this sequence:

1. **Zone it (30 seconds).** Reversible + in scope → decide it yourself, log it in your status update, done. Otherwise continue.
2. **Check the clock.** If it's actively burning (customer impact, security, a commitment breaking *today*), send the immediate flag now: impact, what you're doing this hour, when they'll hear more. Recommendation comes later; the flag does not wait for it.
3. **Timebox the analysis.** For a normal Zone 2 problem: 1-4 hours of research, proportional to the stakes. Write down what you tried and ruled out — that record is part of the memo. If the timebox expires without workable options, that *is* your finding: escalate with "here's what I ruled out, I need help generating options."
4. **Draft the options memo.** Situation (2 sentences) → 2-3 options with honest costs → your pick with the reason → the precise decision needed and the deadline → the default if you hear nothing. Half a page, BLUF, no adjectives.
5. **Pressure-test your own pick.** Ask: "If my manager chooses a different option, which one, and why?" If you can't imagine their objection, you haven't found their context yet — go look (their pressures from rung 2: what are they on the hook for this quarter?). Adjust the memo so it addresses that objection *before* they raise it.
6. **Choose the channel by decision weight.** Cheap/reversible Zone 2 → async message, decide-by date attached. Expensive/irreversible → send the memo ahead, discuss in the 1:1, decide live. Never spring a heavy memo cold in a live meeting — you'll get a defensive "let me think about it" instead of a decision.
7. **Deliver, then drive the default.** If the decide-by date passes silently, one nudge ("defaulting to option B tomorrow per the memo unless you redirect"), then execute the default.
8. **Close the loop.** Whatever was decided, report the outcome when it lands: "v3 migration done, two days under estimate." That closure is the deposit that makes your next memo faster to approve.

And once a quarter, **renegotiate the boundary**: "Here are three things I brought to you recently — should any of those have been my call alone?" Managers almost always answer this generously; it's the fastest legitimate way to grow Zone 1.

## Produce the artifact

Write a real options memo for a live problem in your current work. If nothing is live, use this scenario: *your team's CI pipeline has crept to 40 minutes per run; engineers have started batching commits and skipping test runs locally, and two regressions shipped last month that CI would have caught.*

Your memo must fit on half a page and contain, in order:

1. **Situation** — two sentences max, ending with why it matters *in your manager's terms* (delivery risk, quality, cost — not "it's annoying").
2. **Three options** — aim for the cheap one, the right one, and the fast one. Each: one line of what, one line of cost, one line of honest downside. Your favorite must have a real downside listed.
3. **Recommendation** — one sentence of pick + one sentence of why, where the "why" references a constraint your manager cares about.
4. **The ask** — the exact decision, from whom, by when.
5. **The default** — what you'll do if the date passes in silence.

Then run the pressure test from workflow step 5: write one sentence predicting which *other* option your manager would pick and why. If you genuinely can't, interview them (or a peer) about the constraints you're not seeing — that gap is the lesson.

Grade yourself: could a busy reader make this decision from your memo alone, in under two minutes, without asking you a single clarifying question? If any question survives ("wait, how much does option B cost?"), the memo isn't done.

## Pitfalls

- **Weaponized "solutions not problems."** The most damaging misread of this rung. If your (or your manager's) culture treats raising an unsolved problem as weakness, people hide risks until they detonate — which violates the no-surprises rule, the load-bearing rule of the entire discipline. The fix is the timebox: you owe a problem your *best current thinking*, not a finished solution. "Here's the problem, here's what I ruled out in two hours, here's the help I need" fully satisfies this rung. If a manager punishes that, the problem is rung 9 material, not your memo format.

> **Common misconception:** "Bringing a recommendation means I should wait to speak up until I've figured out the answer." Backwards, and dangerous. Timing is governed by the no-surprises rule (rung 3) and it always wins: bad news travels *immediately*, with whatever partial analysis exists. The recommendation rule governs the *payload*, not the *timing*. When the two conflict — you know something's wrong but not yet what to do — you send the flag now ("X broke, impact is Y, I'm investigating, options by 3pm") and the memo later. An early flag with no solution builds trust; a late memo with a perfect solution destroys it.

- **The rigged memo.** Two strawmen and your real pick, or a favorite option with no listed downside. Managers pattern-match this in seconds, and once they've caught you rigging one memo, every future memo gets re-derived from scratch — you've made yourself *more* work to supervise, the exact opposite of the rung's point.
- **Five options, no pick.** Presenting a research survey instead of a recommendation. This feels safe ("I'm letting them decide!") but it's just a fancier way of dumping the problem — you did the analysis and still handed over the judgment. If you truly can't pick, say which two you'd flip a coin between and what single piece of information would break the tie.
- **Recommending outside your zone.** Marching into a Zone 3 problem ("I recommend we let the contractor go") with options-memo confidence. In Zone 3 the strong move is sharp framing plus explicit handover: "Here are the facts I can see; this one's your call, and I'm probably missing context." Pretending Zone 3 is Zone 2 reads as either naive or power-grabbing, and both are expensive.
- **Asking permission for Zone 1.** "Is it okay if I refactor the retry logic while I'm in there?" Every unnecessary permission request shrinks your territory and trains micromanagement. If it's reversible and in scope: do it, then tell.
- **No default, no deadline.** A memo that ends with "let me know what you think" can float unanswered for weeks, and now *you're* blocked on *them* — you built the bottleneck yourself. The decide-by date and the stated default are what make the memo self-executing.
- **Skipping the loop-close.** You escalated, they unblocked you, and they never heard another word. From their side, the story has no ending — and unended stories read as ongoing risks. Thirty seconds of "resolved, thanks" is what converts the episode into a trust deposit.

## Terms used

- **Options memo** — a half-page decision document: situation, 2-3 costed options, a recommendation with reasoning, a precise ask with a deadline, and a stated default.
- **Decision boundary** — the negotiated line dividing what you decide alone (Zone 1), what you bring with a recommendation (Zone 2), and what is genuinely your manager's call (Zone 3).
- **Zone 1 / 2 / 3** — this lesson's shorthand for those three regions: yours alone / yours with a recommendation / genuinely theirs.
- **Escalation** — deliberately moving a problem to someone with more authority or context, while retaining ownership and attaching facts, prior attempts, and one specific ask.
- **Dumping** — transferring a problem upward late, vaguely, with blame or emotion as the payload and no ask; the failure mode escalation is often confused with.
- **Default** — the pre-announced action you will take if the decide-by date passes with no answer; converts silence into a decision.
- **BLUF (bottom line up front)** — from rung 3: the conclusion and ask stated first, context after.
- **No-surprises rule** — from rung 3: bad news reaches your manager from you, early, before it reaches them from anyone else. Outranks the recommendation rule whenever the two conflict.
- **Trust battery** — Tobi Lütke's model, from rung 4: the relationship's charge level, credited by accurate early communication and drained by surprises.

## Going deeper

- **Andy Grove, *High Output Management*** — the foundational text on the manager's job as leverage; understanding what genuinely raises your manager's output makes it obvious why pre-analyzed decisions are so valuable to them.
- **Allen Cohen & David Bradford, *Influence Without Authority*** — the exchange model of influence (currencies, reciprocity); an options memo is precisely an exchange: you trade completed analysis for fast decisions and growing autonomy.
- **Will Larson, *Staff Engineer* and lethain.com** — writing on managing up, "managing your manager's attention," and decision documents at senior scope; the natural extension of this rung toward rung 10.
- **Amazon's one-pager / six-pager narrative culture** (described publicly by Amazon and ex-Amazonians) — an industrial-strength version of the options memo: decisions made by reading a written document rather than a live pitch.
- **Kim Scott, *Radical Candor*** — for the interpersonal layer underneath: challenging a manager's preferred option directly (in your memo's tradeoffs) while demonstrating you care about their goals is exactly the care-personally/challenge-directly pairing; you'll use it head-on in rung 8.
- Your own decision log: keep a running note of every Zone 2 memo you send and what was decided. In three months it doubles as both a boundary-renegotiation agenda and brag-doc raw material (rung 7).

## Check yourself

1. Name the three zones of the decision boundary and the correct move for a problem in each zone.
2. Your database migration tool just started throwing errors you don't understand, mid-migration, on production. Per this lesson, what do you send your manager and when — and why is that not a violation of "solutions, not problems"?
3. List at least four of the five required parts of an options memo. Which single line converts your manager's silence into a decision?
4. What are three concrete differences between escalating well and dumping?
5. By what mechanism does consistently bringing good recommendations *expand* your decision boundary over time?

<details><summary>Answers</summary>

1. **Zone 1 (yours alone):** reversible, in-scope decisions — decide, act, mention in your status update afterward. **Zone 2 (yours with a recommendation):** consequential decisions you have the context to analyze — bring an options memo with your pick. **Zone 3 (genuinely theirs):** decisions requiring authority or context you lack (budget, personnel, cross-team commitments) — bring facts and sharp framing, explicitly hand over the decision.
2. You send an immediate flag, now: impact, what you're doing this hour, when they'll hear more (e.g., "prod migration failing, assessing blast radius, update in 30 min"). It's not a violation because the recommendation rule governs the *payload* of normal communication, while the no-surprises rule governs *timing* and always wins for burning problems. The options memo follows once the fire is contained.
3. (a) Situation in two sentences; (b) 2-3 options with honest costs and tradeoffs; (c) your recommendation with the reason; (d) the precise decision needed, from whom, by when; (e) the default action if you hear nothing. The **default** line is what converts silence into a decision.
4. Any three of: escalating is early vs. dumping late; carries facts and prior attempts vs. emotion/blame/vagueness; retains ownership vs. transfers it wholesale; includes one precise ask vs. no ask or "fix it"; closes the loop afterward vs. leaving the story unended.
5. Each accepted recommendation demonstrates your judgment matches what your manager would have decided, making the check-in redundant; over repeated iterations the manager explicitly or implicitly moves that category of decision into your Zone 1 ("just tell me in the weekly"). Autonomy is granted as a consequence of demonstrated calibration, not by request — and you can accelerate it by periodically asking which recent escalations should have been your call.

</details>

## TL;DR

- Detection is the cheapest step; the value is in analyze → evaluate → recommend. Hand up decisions, not worries.
- Triage every problem into three zones: decide it (Zone 1), recommend on it (Zone 2), or frame it and hand it over (Zone 3). Wrong-zoning in either direction costs trust.
- Zone 2 travels as an **options memo**: situation, 2-3 honestly-costed options (cheap/right/fast), your pick + why, the exact ask + deadline, and the default if silence.
- Your favorite option must have a listed downside — rigged memos get caught once and re-litigated forever.
- Escalation is professional; **dumping** is the failure mode. Escalate early, with facts, prior attempts, one precise ask — and keep ownership, then close the loop.
- The no-surprises rule outranks the recommendation rule: burning problems get flagged *now* with your best current thinking; the memo comes after.
- Can't solve it and it isn't theirs? Timebox 1-2 hours, then bring the problem plus what you ruled out plus a specific ask. That counts as a solution-shaped update.
- Never end a memo with "thoughts?" — end with a decide-by date and a pre-announced default.
- Every accepted recommendation moves the boundary: this is how autonomy is actually earned. Renegotiate it explicitly once a quarter.
- *Arrive with a recommendation and you're a peer; arrive with only a problem and you're a ticket.*
