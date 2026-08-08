# Deciding Where to Spend Yourself: Your Judgment as a Portfolio of Bets

> **The unit of work is no longer a problem or a project — it's you**: at this altitude, your judgment and attention are the scarcest, least-scalable resource in the system, and where you choose to spend them is the most consequential technical decision you make.

**Tier:** Master  ·  **Lesson handle:** A personal leverage portfolio for the next two quarters — current bets tagged by type and expected leverage, the work you're consciously declining, your definition of success across the portfolio, and the one staff-thinking move you'll teach someone else.

---

## Intuition

Imagine a portfolio manager sitting down each morning with a finite pool of capital. The capital itself doesn't grow by working harder — there are only so many dollars, only so many hours in the trading day. What grows, or shrinks, is the return on how that capital is deployed. A bad portfolio manager chases the hottest stock from last quarter, over-weights one sector because it feels safe, and never rebalances because rebalancing means admitting the last allocation was wrong. A good portfolio manager holds a deliberately balanced book: some long-duration bets that take a year to pay off, some short-cycle trades that unlock liquidity fast, some investments in instruments that hedge the rest of the book, and a deliberate list of things they've decided not to touch no matter how interesting they look from the outside.

Your judgment and attention are the capital. The org is the market. The bets are the problems, people, and systems you choose to spend yourself on.

The analogy earns its keep in one specific way: a portfolio is not defined only by what it holds. It is defined equally by what it excludes. An index fund that holds every stock is not a portfolio — it's drift. A staff engineer who says yes to everything incoming is not exercising judgment — they are outsourcing their allocation decisions to whoever asked loudest this week. The discipline is not in finding good bets; there are always more good bets than capital to fund them. The discipline is in maintaining a coherent book across time: enough short-cycle unblocking to stay credible and connected, enough long-arc direction-setting to actually change what the system produces, enough investment in other people's growth to compound your judgment beyond your own hours, and enough restraint to let some things fail or stay untouched.

The fund is finite. The compounding is real. The rebalancing is never done.

---

## What's actually happening

### The meta-decision most staff engineers never quite make

Every rung below this one was about a particular class of move: how to set technical direction, how to build alignment without authority, how to exercise restraint, how to do glue work deliberately. Rung 10 is the rung where all of those moves become inputs to a single higher-order question: given everything I know about this org and this moment, where should I spend myself?

That question sounds like it has an obvious answer — wherever the impact is highest, obviously — but in practice it is far harder than any individual technical decision. It has no natural forcing function. Nobody schedules a meeting to make sure you answered it. The quarterly planning process will hand you a list of projects and ask you to estimate, not ask you to decide whether the entire list is pointing at the right problems. Your manager wants you engaged, visible, and not complaining about scope. The gravitational pull of the day-to-day is enormous.

So the meta-decision tends not to get made. Instead, it happens by default: you accumulate commitments, each one individually reasonable, until you're spread thin across eight things, deep in none of them, genuinely useful to everyone but transformationally useful to no one. You become a slightly more senior version of a very good senior engineer — technically excellent, personally generous, chronically over-committed, and operating below your leverage ceiling.

Making the meta-decision means treating *where to spend yourself* with the same rigor, the same written criteria, the same explicit tradeoffs, that you would bring to a major architectural choice. It means doing it on a horizon longer than any single project — at least two quarters, ideally a year — and revisiting it deliberately rather than waiting for a crisis to force your hand.

### Reading the org as a system

Before you can allocate yourself well, you have to be able to read the org accurately. This is harder than it sounds because orgs produce a lot of noise that looks like signal.

The first distinction to make is between **genuinely stuck** and **merely slow**. A lot of things in a large org are slow: processes have friction, decisions take time, teams have competing priorities. Slow is normal. Stuck is different: stuck means a small number of specific constraints are blocking disproportionate value, and those constraints will not resolve on their own. Stuck deserves your attention. Slow mostly doesn't — adding yourself to a slow process usually makes it slower (more coordination surface) and rarely makes it faster.

The second distinction is between **places where a small push compounds** and **places where effort is absorbed without trace**. Some problems have structural leverage: solving them once changes the behavior of many downstream systems or many teams. Others are load-bearing in the sense that removing them creates immediate visible relief but leaves the underlying system exactly as fragile as before. When you drop a stone in water, sometimes you get a ripple that reaches every shore; sometimes you get a splash and the water returns to flat. The topology of the org determines which is which, and you have to read it — through your relationships, your cross-team visibility, your pattern-matching across the problems you've already solved.

The third and most uncomfortable distinction is between **work only you can do** and **work you are merely the most comfortable doing**. These feel identical from the inside. You reach for both because you know them, because you're good at them, because they feel productive. The test is: if you stepped away, what would happen? Some things would stall in ways no one else could resolve — those are the only-you problems. Others would get picked up by someone else in a week, or a month, and done reasonably well — those are the comfortable problems. The only-you work deserves your actual attention. The comfortable work deserves a path to someone else.

Getting this read right requires a kind of continuous peripheral awareness: knowing what's happening across the org beyond your immediate team, knowing where the seams are, knowing whose roadmap is blocked on whose API or whose decision. It is one reason that staff engineers who retreat entirely into deep technical work gradually lose the situational awareness they need to deploy themselves well. The reconnaissance is part of the job.

### How all the rungs converge here

Every previous rung in this ladder described a separable move. You could, in principle, study influence without authority (Rung 7) without particularly engaging with scope awareness (Rung 2) or restraint (Rung 9). At Rung 10 they stop being separable. Deciding where to spend yourself requires you to fire all of them at once, as a single integrated act.

You need scope awareness (Rung 2) to assess your altitude honestly and resist operating below it. You need leverage thinking (Rungs 3 and 4) to evaluate which bets are worth making at all. You need ambiguity handling (Rung 5) because your highest-value work is often the least specified — you can't wait for someone to hand you a clear problem statement. You need direction-setting skill (Rung 6) because some of your bets will be long-arc technical strategy that you are the only one positioned to write. You need influence craft (Rung 7) because your direction is worthless if it doesn't move people. You need the glue mindset (Rung 8) because some of your highest-leverage moves are unglamorous and invisible. And you need restraint (Rung 9) because without it you can't protect the time the important bets need to breathe.

The convergence is why Rung 10 is genuinely different from Rung 9 and not just slightly harder. It is not a new skill. It is the orchestration of everything below it into a coherent personal strategy.

### The portfolio framing: bet types and allocation axes

It helps to name the kinds of bets explicitly, because naming them reveals when your book is imbalanced.

**Direction bets** are the long-arc investments: writing the technical strategy, setting the architecture that will govern three teams for two years, getting alignment on a major platform shift. These are slow to mature, high-uncertainty, and high-ceiling. They require protected time — not an hour squeezed between meetings, but actual uninterrupted thinking. They are also the ones most likely to get crowded out, because they produce nothing visible for months and the org has no patience sensor calibrated to that time horizon.

**Unblock bets** are the fast-cycle, high-urgency interventions: a cross-team dependency that has been festering for six weeks, a design review that will unblock two squads if you show up once and give a clear verdict, a conversation with a skeptical VP that will unset a blocking veto. These are high-certainty, lower-ceiling, and perishable — the value of the unblock drops sharply if you wait. They are also the ones that feel like real work because they have an obvious before-and-after. Over-indexing here is easy and feels virtuous.

**Growth bets** are the investments in other people: deliberately expanding a senior engineer's scope, giving someone the room to fail with a safety net, pairing with someone on exactly the kind of problem where your pattern-matching is most visible so they can internalize the heuristics rather than just the answer. These have the longest time horizon of any bet type — the return is measured in quarters and years, not days — and the most compounding character. If you successfully grow someone into a staff-caliber thinker, you have not added one engineer's capacity; you have added a multiplier that runs without your involvement for the rest of their career.

**Restraint bets** are the deliberate non-actions: the project you've decided not to own, the initiative you've decided to let fail or evolve without your involvement, the meeting you've removed yourself from, the cleanup you've decided not to do right now because the cost of deferral is lower than the cost of your attention. These are invisible by definition — no one sees the things you didn't do — but they are real bets with real expected leverage. A restraint bet says: my judgment, applied here, would produce less value than my judgment held back from here and applied somewhere else.

A well-constructed personal portfolio holds all four types, in proportions that match the current moment of the org and your own current leverage surface. A portfolio with only direction bets is a philosopher who never connects to the ground. A portfolio with only unblock bets is a very expensive junior engineer. A portfolio with only growth bets is a manager without a title and without the authority that makes management effective. And a portfolio with no restraint bets at all is not a portfolio — it's a list of everything anyone ever asked you to do.

### Declining without guilt: the daily discipline

The hardest operational move at this rung is not choosing the right bets. It is protecting them from the things you've decided not to do.

The gravitational pull has two sources. The first is glue demand: the org has a bottomless appetite for capable people to absorb friction, attend escalations, smooth handoffs, and hold context that nobody else has documented. Some of this is your genuine only-you work. But a lot of it is tax-glue that your visibility makes you the default target for, not because you're uniquely positioned but because you're known to say yes. The pull is not malicious — the org is simply optimizing for its immediate needs, and you happen to be available.

The second source is what you might call the seduction of the interesting. The brilliant engineer down the hall is working on a fascinating distributed systems problem and keeps pulling you in for design reviews that stretch into two-hour whiteboard sessions. You genuinely learn from it. You enjoy it. And it is, quietly, not your job right now. The interesting and the high-leverage are different axes, and they are only occasionally aligned.

Declining without guilt requires two things. First, an explicit portfolio — something written, not just held in your head — so that when a request comes in, you can evaluate it against a stated strategy rather than against an instinct that can be argued out of its position by a compelling ask. "I can't take this on right now because I've committed to X and Y for this quarter" is a different kind of answer than "I'm kind of busy" — it's defensible, it's visible, and it makes the trade-off clear to the person asking.

Second, it requires a worked-out relationship with the word no. Saying no to a request is not abandoning the person who made it. At this altitude, it is often the more generous act: your engaged half-attention is worth less than your genuine recommendation for who actually can help, combined with your full attention protected for the work only you can move. The guilt comes from conflating being helpful with being available. They are not the same thing.

### The most generous move: making it transferable

There is one final dimension to deploying yourself well that is easy to overlook: the moves you make become more valuable if other people can learn to make them too.

A staff engineer who exercises great judgment and never names what they're doing is a point solution. The org's leverage capability increases by exactly the person's hours. A staff engineer who exercises great judgment and narrates it — who names the leverage points as they move, who explains why they're declining a certain class of request, who walks a senior engineer through how they read the org topology — is building a multiplier. The judgment starts to replicate.

This is not about formal mentoring programs or explicit teaching time, though those have their place. It is about the habit of making the invisible visible. When you decline something, say why in terms of your portfolio and leverage calculus, not just "I'm too busy." When you set a technical direction, walk someone through the framing, the criteria, the tradeoffs you rejected — not just the conclusion. When you exercise restraint, name the second-order effect you were protecting against. When you do glue work deliberately, point out that you're doing it deliberately and why it's worth it right now.

The payoff is asymmetric. An hour of narrated decision-making, if it lands, can permanently change how someone at the senior or staff level reads a class of problem. That is leverage on a leverage move — a multiplier on a multiplier. It is the highest-return thing this rung can do, and it is also genuinely free in the sense that you are doing the thinking anyway. You are just doing it out loud.

### The spectrum: deliberate portfolio vs reactive drift

The failure mode at this rung has a name: reactive drift. It describes the state in which your time allocation is determined not by your considered judgment about where leverage is highest, but by whoever presented a compelling case for their need most recently. Reactive drift is not laziness — it is often very hard work. You are genuinely helpful to many people. Your calendar is full. Your contributions are real. But the directionality is not yours; it has been ceded to the incoming queue.

Reactive drift feels fine from the inside because each individual decision is defensible. Yes, that escalation needed attention. Yes, that design review was genuinely valuable. Yes, that person asked for your help and you could give it. The problem only becomes visible at the portfolio level: when you look across the quarter and ask which direction bets you made progress on, which growth investments you tended, how many restraint bets you actually honored — and find that the answers are thin because the week-to-week demands absorbed everything.

The antidote is not a stricter calendar, though that helps. It is a written portfolio, reviewed regularly, that makes the gap between stated strategy and actual allocation visible before the quarter is over rather than after.

---

## The workflow (copy this)

This workflow is designed to run once at the start of each planning cycle — roughly every two quarters — and to be referenced weekly as you make day-to-day decisions.

**Step 1: Read the org before opening your calendar.**
Before you look at what people are asking of you, spend an hour mapping what the org actually needs. Write down: where is the system genuinely stuck (not just slow)? Where would a small push compound across many teams? Where are you the only one positioned to move something, versus merely the most comfortable? Be ruthless about the third question.

**Step 2: Inventory your current commitments.**
List everything you're currently doing or have implicitly agreed to do. Include the informal things — recurring 1:1s you've become load-bearing in, design reviews you've become the default reviewer for, Slack channels where your opinion is treated as a gate. Write them all down. Do not edit yet.

**Step 3: Tag each commitment by bet type.**
For each item on your list, assign one of four tags: **direction**, **unblock**, **growth**, or **restraint** (the last being the things you've decided not to do, which you'll fill in later). If something doesn't fit any category, it's probably tax-glue — note it separately.

**Step 4: Estimate expected leverage.**
For each active commitment, write a one-sentence answer to: if I do this well, what specifically changes, and how many people or systems does that change touch? Be honest about the denominator. "It helps one team be more confident in their architecture" is a true and useful answer. "It will transform the entire platform" is probably not.

**Step 5: Identify the imbalances.**
Look at your tagged list. Are you all unblocks and no direction? All direction and no growth? Do you have any restraint bets, or is every row an active commitment? Flag the imbalances explicitly — they are the output of this step.

**Step 6: Name the declines.**
Write a list of the things you are consciously choosing not to own this quarter. These might be things people have asked you to do, or things you can see need doing but have decided someone else should own, or ongoing commitments you're going to hand off. For each one, write one sentence on why: what you're trading it for, or who is better positioned to carry it.

**Step 7: Write your success definition across the portfolio.**
Not per task — across the whole portfolio. What does good look like at the end of this period? Try to write it in terms of outcomes, not outputs. "The platform direction document is written and has active buy-in from three teams" is better than "I wrote a document." "Two senior engineers are leading design reviews independently" is better than "I did a lot of mentoring."

**Step 8: Pick one move to teach.**
Look at your portfolio and identify one leverage move you made or are making that is non-obvious and transferable. Name the move — actually name it, in a sentence — and identify one person who would benefit from understanding it. Commit to narrating it once this quarter, either in conversation, in a written retrospective, or in a structured pairing session.

**Step 9: Review and recalibrate weekly.**
Keep your portfolio list somewhere you actually see it. Once a week, spend ten minutes asking: did my actual time this week reflect my stated portfolio? If not, what pulled it off course, and was that pull legitimate (a genuine only-you emergency) or was it reactive drift? You don't need to be perfect. You need to be aware.

---

## Produce the artifact

```
# Personal Leverage Portfolio — [Quarter] [Year]

## Current bets

| Bet | Type | Expected leverage (one sentence) | Time horizon |
|-----|------|----------------------------------|--------------|
| [e.g., Write platform migration strategy] | direction | Removes independent decision-making by 4 teams for 18 months | 2 quarters |
| [e.g., Unblock auth service handoff] | unblock | Unblocks 2 squads who are currently blocked on a single decision | 1–2 weeks |
| [e.g., Expand L's scope to own API design] | growth | One senior engineer gains independent ownership of a critical surface | 1–2 quarters |
| ... | | | |

## Tax-glue I'm carrying (not yet handed off)

- [Item] — [Who could own this instead?]
- ...

## Conscious declines this quarter

| What | Why I'm not owning it | Who/what instead |
|------|----------------------|-----------------|
| [e.g., Rewrite of logging infrastructure] | Lower expected leverage than my direction bets; a strong IC on that team can drive it | [Name] with a monthly check-in |
| ... | | |

## Portfolio balance check

- Direction bets: [N]
- Unblock bets: [N]
- Growth bets: [N]
- Restraint bets named: [N]
- Tax-glue I'm actively trying to hand off: [N]
- Imbalance flagged: [e.g., "Heavy on unblocks, no long-arc direction work protected"]

## Success definition (portfolio-level, not per-task)

By the end of this period, I'll know this was the right allocation if:
1. [Outcome, not output]
2. [Outcome, not output]
3. [Outcome, not output]

## The one move I'm teaching this quarter

**Move name:** [e.g., "Reading stuck vs slow in the org"]
**What I'll narrate:** [One sentence on what the move is and why it's non-obvious]
**Who I'll narrate it to:** [Name or role]
**Format:** [Conversation / written retrospective / pairing session]

## Recalibration log (updated weekly)

| Week | Did allocation match portfolio? | What pulled it off course? | Legitimate or drift? |
|------|--------------------------------|---------------------------|---------------------|
| [Date] | [Yes/Mostly/No] | [One sentence] | [Legitimate / Drift] |
```

---

## Pitfalls

**Pitfall 1: Reactive drift — whoever asks loudest wins your time.**
The tell: at the end of the quarter, your highest-leverage direction bet is still in the "I'll get to it" column, but your calendar was full every week. You were genuinely busy and genuinely helpful, but the help you gave was determined by the incoming queue, not your portfolio.
Fix: Write the portfolio before the quarter starts, and make the direction bets into actual calendar commitments with protected time — not aspirations that survive only if no one asks anything of you.

**Pitfall 2: No declines — everything is a yes.**
The tell: your portfolio list has twenty items and no restraint column. You feel productive because you're contributing everywhere. You feel stretched because there's no slack for the things that actually require deep thought.
Fix: Treat the restraint column as a first-class part of the artifact, not an afterthought. If you can't name five things you're consciously not doing, you haven't actually made an allocation decision — you've just listed your commitments.

**Pitfall 3: Over-indexing one bet type.**
The tell: all your bets are one type — all direction (you're writing strategies but nothing is unblocked or moving), all unblocking (you're highly connected and reactive but have no long arc), all growth (you're an informal manager without leverage on the system itself).
Fix: Review the balance check column in the artifact. Name the imbalance explicitly. Ask what the org actually needs from you right now and whether your allocation matches.

**Pitfall 4: Guilt-driven over-commitment.**
The tell: you know, rationally, that a request doesn't belong in your portfolio. But the person asking clearly needs help, and you feel bad declining, so you take it on with the private plan to "fit it in somewhere." It does not fit in anywhere. Your portfolio bets suffer.
Fix: Separate the obligation to be helpful from the obligation to be the one who helps. You can be generous with a referral, with a thirty-minute conversation to orient someone else, with a thoughtful decline that names the trade-off. You do not have to own the problem to be a good colleague.

**Pitfall 5: No success definition.**
The tell: you have a list of bets but no portfolio-level success criteria. At the end of the quarter, you can explain what you did but struggle to say whether it was the right allocation.
Fix: Write the success definition in Step 7 of the workflow. Make it outcome-based, not output-based. Review it at the quarter boundary before you set the next portfolio. The gap between what you defined as success and what happened is the most honest feedback signal available to you.

**Pitfall 6: Hoarding the moves instead of teaching them.**
The tell: you make good decisions but they're opaque to the people around you. Junior staff engineers watch you and see competence but can't articulate the heuristics. Your judgment doesn't replicate.
Fix: Name the moves as you make them. Not in a lecture — in a sentence, in the moment: "The reason I'm declining to own this is that someone else can drive it just as well, and my portfolio is already heavy on direction bets." That sentence, once a week, compounds.

**Pitfall 7: Failing to recalibrate as scope grows.**
The tell: the portfolio you set six months ago made sense at your previous scope. Your scope has grown — new teams, a new initiative, a larger org — and you're still running the old allocation. Some of the bets you're holding no longer need your involvement. Some of the things you declined now belong in your portfolio.
Fix: Build a recalibration trigger into the workflow. Any time your formal scope changes — a new reporting structure, a new organizational priority, a significant personnel change — rerun the portfolio exercise from Step 1, not just update the list.

---

## Terms used

- **Stewarding judgment and attention** — treating your cognitive capacity and decision-making bandwidth as a finite, depletable resource to be deployed deliberately rather than consumed by default.
- **Scarcest resource** — at staff and above, the bottleneck is rarely compute, headcount, or even time in the abstract; it is the accumulated judgment of experienced technical leaders, which cannot be scaled by hiring.
- **Portfolio of bets** — a coherent, balanced set of active investments — problems, people, and directions you are deliberately spending yourself on — chosen to collectively maximize expected leverage across a multi-quarter horizon.
- **Bet types (direction, unblock, growth, restraint)** — the four categories of staff-level work: long-arc technical strategy, fast-cycle interventions that remove blockers, investments in other people's capability, and deliberate non-actions.
- **Declining without guilt** — the practice of saying no to requests that fall outside your portfolio allocation, without treating the decline as a failure of generosity, because protected focus is more valuable to the org than dispersed availability.
- **Reactive drift** — the failure mode in which your time allocation is determined by incoming requests rather than your own considered strategy; each individual yes is defensible, but the aggregate direction is ceded to whoever asked most recently.
- **Reading the org as a system** — developing the situational awareness to distinguish genuinely stuck from merely slow, to find where small pushes compound, and to identify work only you can do versus work you are merely comfortable doing.
- **Compounding push** — a contribution that triggers leverage effects across many downstream systems or teams, such that the value it creates continues to grow after the initial effort is spent.
- **Only-you work vs most-comfortable work** — the distinction between problems that would genuinely stall without your specific involvement and problems you reach for because you know them, even when someone else could handle them adequately.
- **Making the moves transferable** — narrating your leverage decisions as you make them so that other engineers can internalize the heuristics, multiplying your judgment beyond your own hours.
- **Recalibration as scope grows** — the practice of deliberately re-examining your portfolio allocation whenever your scope changes, rather than running a strategy designed for a smaller or different context indefinitely.
- **Expected leverage** — an estimate of the value a bet will produce if executed well, weighted by the probability of that outcome; used as one axis alongside bet type when constructing a portfolio allocation.
- **Multiplier-glue vs tax-glue** — glue work that structurally increases the org's throughput (multiplier) versus glue work that merely keeps existing processes running without improving them (tax); both are real work, but only multiplier-glue belongs in a deliberate portfolio.
- **Opportunity cost** — the value of the best alternative you gave up by choosing a particular allocation; the invisible cost of every yes is a no to something else.
- **Success definition** — an explicit, outcome-based statement of what the portfolio as a whole needs to produce for the allocation to have been correct; written before the period begins, not reconstructed afterward.
- **Organizational debt** — the accumulated cost of structural problems in the org — unclear ownership, missing documentation, unresolved cross-team tensions — that compound over time the way technical debt does.
- **Counterfactual test** — the discipline of asking "would this have happened without me?" to distinguish your genuine only-you contributions from work that would have been done anyway, just slightly less smoothly.
- **Who-else-could-do-it test** — a practical filter for allocation decisions: if someone else could do this at, say, eighty percent of the quality, and that eighty percent is good enough, is your involvement actually the right call?
- **Restraint** — the deliberate choice not to act, build, own, or engage, when inaction produces more leverage than action by protecting scarce attention for higher-value work.
- **Influence without authority** — driving outcomes through people you do not manage, by aligning incentives, building credibility, and making the case rather than issuing directives.

---

## Going deeper

**Read:**
The core ideas in this lesson draw on a long tradition of thinking about attention as a scarce resource in organizations — Herbert Simon's observation that an abundance of information creates a scarcity of the thing information consumes (attention) is the foundational framing. Will Larson's writing on staff engineering trajectories and the "staff engineer archetypes" is the most direct application to software organizations. Tiago Forte's work on personal knowledge management and "second brains" is useful not for the technology but for the underlying idea that externalized systems free cognitive capacity for the work that actually requires you.

**Practice:**
Run the full portfolio exercise once, honestly. The most valuable step is Step 3 (tagging) and Step 5 (identifying imbalances) — most engineers find that the tag distribution is surprising, usually heavily skewed toward unblocks. Then run Step 9 for four consecutive weeks and look at the recalibration log. The gap between stated portfolio and actual allocation is the most reliable diagnostic available for where your default patterns are overriding your considered strategy.

**Bridge to capstone synthesis:**
Rung 10 is the capstone, not because it introduces the hardest concept, but because it requires all the others to be running simultaneously. The honest test of mastery is not whether you can write a good personal portfolio — that is relatively mechanical after a few iterations — but whether your portfolio over time reflects a reading of the org that turns out to be accurate. Did you actually identify where the system was stuck? Did your direction bets actually move things? Did your growth investments actually produce independent capability? The calibration loop — portfolio, execute, assess, recalibrate — is not a tool you use once. It is the practice that the entire ladder was pointing toward. The right place to spend yourself is never fixed; it is always one step ahead of the scope you currently hold, and the scope you currently hold is always smaller than the scope that's possible. The recalibration is the work.
