# Socializing Before the Forum
> Big meetings ratify decisions; they almost never make them — so change the minds one at a time, in private, before the room ever convenes.

**Tier:** 5/10 - Pre-Wirer | **Lesson handle:** `socializing-before-the-forum`

## Intuition

Picture the design review that goes badly. You spent two weeks on the doc. It's rigorous — problem-first, honest option comparison, steel-manned alternatives, everything Rung 4 taught you. You drop it in the channel Monday, the review is Thursday, and you walk in confident.

Ten minutes in, the senior engineer from the platform team — someone you've barely spoken to — raises an objection you didn't anticipate. It's not fatal, but it's public, and now the meeting reorganizes itself around it. Two other people, who hadn't formed opinions yet, anchor on the objection because it's the first strong signal in the room. The director, sensing unresolved conflict, does the safe thing: "Let's take this offline and revisit next month." Your proposal isn't dead. It's worse — it's stalled, and it now has a public objection attached to its name.

Here's what actually went wrong, and it wasn't the doc. You asked a group of people to change their minds *in public, in real time, in front of their peers and their management*. That is close to the most expensive possible setting in which a human can update a belief. In the meeting, an objection is a position; positions get defended. In a 1:1 the week before, the same objection is just a question, and questions get answered.

The practice of fixing this has a name from Japanese business culture: **nemawashi** (根回し) — literally "going around the roots." It comes from gardening: before you transplant a tree, you carefully dig around the root ball and prepare it, so the tree survives the move. In consensus-driven Japanese organizations (Toyota's decision culture is the commonly cited example), nemawashi means quietly laying the groundwork for a proposal by talking to each affected party individually before any formal decision meeting. By the time the meeting happens, everyone has been heard, objections have been worked through, and the meeting confirms what has already been agreed.

That's this rung. The design doc from Rung 4 argues for you while you sleep. Pre-wiring makes sure that by the time the doc reaches the forum, the argument is mostly already won — and won honestly, because you actually engaged every objection instead of steamrolling the room.

**The handle for this rung:** *The meeting is the last place a mind gets changed — do the changing before the meeting.*

## What's actually happening

### Why minds don't change in meetings

Three forces make the group forum a terrible venue for persuasion:

1. **Public commitment.** The moment someone states a position in front of others, backing down carries social cost. They're no longer evaluating your idea; they're managing their reputation. In a 1:1, there's no audience, so there's nothing to defend. The same person who would dig in publicly will often say "huh, I hadn't thought of that" privately.

2. **Anchoring and cascades.** Groups converge fast on early signals. The first confident opinion voiced in a meeting disproportionately shapes the outcome — not because it's right, but because it's first. If the first voiced opinion is an objection, undecided attendees anchor on skepticism. If the first voices are "we looked at this last week, it holds up," they anchor on confidence. Pre-wiring is, in part, deciding what the early signals will be.

3. **Real-time asymmetry.** In a meeting, an objector needs ten seconds to raise a concern; you may need ten minutes and a whiteboard to answer it properly. You will never get those ten minutes in a forum with twelve people and a hard stop. In a 1:1, you get them. Harvest objections where you have the time to actually address them.

Will Larson makes the structural version of this point in *Staff Engineer*: the rooms where decisions appear to be made are usually downstream of conversations that already happened. Getting into "the room" matters, but what makes you effective in the room is the work done outside it. Being right isn't enough (Rung 1); being right *and documented* isn't enough either (Rung 4). The proposal has to arrive at the forum already carrying the weight of the people in it.

### What pre-wiring actually buys you

- **Objections surface where they're cheap.** A concern raised privately costs nothing to concede. You can say "you're right, I'll change the design" without a room watching. The objector can drop the concern without losing face. Every objection you resolve 1:1 is one that never becomes a public position.
- **Your reviewers become co-authors.** When you incorporate someone's feedback and the doc visibly reflects it — their edge case in the risks section, their alternative honestly weighed in the options table — they walk into the forum with fingerprints on the proposal. People defend what they helped build. This is Cohen & Bradford's exchange model (from *Influence Without Authority*) operating quietly: you paid in the currency of *being heard and credited*, and the return is advocacy.
- **You learn the real map.** Rung 3 taught you to map stakeholders and currencies on paper. Pre-wiring is where the map meets terrain. The 1:1s tell you who actually cares, who's a silent blocker, whose "concern about scalability" is actually a concern about their team's roadmap. You'll rewrite parts of your stakeholder map after the first three conversations. That's the system working.
- **The forum becomes ratification.** When the meeting finally happens, the decider has already heard the proposal, the likely objectors have already been engaged, and the open questions are genuinely open — the small set you couldn't resolve privately. The meeting does the one thing meetings are good at: making a commitment visible and official.

### The ambush, and why it costs you twice

The opposite of pre-wiring is the **ambush**: the proposal nobody has seen before the meeting, sprung on the room, with a decision demanded on the spot. Ambushes fail twice. First, the immediate failure: surprised people don't say yes; they say "let me think about it," which in forum-speak means "no, slowly." Senior people in particular hate being asked to make consequential calls with zero preparation — you've put them in a position where any answer is risky for them, and they'll resent it. Second, the credibility failure (Rung 2): ambushing reads as either naivety or manipulation, and both are withdrawals from your account. A decider who got ambushed once will demand pre-reads forever after — from you specifically.

A special case worth naming: **never let your decider be surprised in their own meeting.** Whatever else you skip, the person who owns the decision must have seen the proposal, and your best guess at the contentious points, before the forum. A surprised decider defaults to "no" or "later," because those are the only safe answers available to someone thinking on their feet in public.

### The ethics line: pre-wiring vs. rigging

Now the uncomfortable part, because this rung has a shadow. There is a version of "socializing before the meeting" that is just politics in the bad sense: lining up votes, cutting side deals, isolating the one dissenter so the meeting steamrolls them. You will meet people who play it that way, and you need to know exactly where the line is so you never cross it — and so you can recognize when it's being run on you.

The test is simple to state: **pre-wiring changes minds with the same arguments you'd make in public; rigging changes outcomes with pressure or selective information you'd never show in public.**

| Honest pre-wiring | Manipulation |
|---|---|
| Same story to every stakeholder (emphasis varies; facts don't) | Different facts for different audiences |
| Seeks out the strongest objector *first* | Avoids the objector, builds a bloc around them |
| Objections change the doc, visibly and with credit | Objections are managed, deflected, or buried |
| Forum still has real power to say no | Forum is theater; the "decision" is pre-cooked and dissent is futile |
| You'd be comfortable if all your 1:1s were transcribed and shared | You'd be embarrassed if stakeholders compared notes |
| Open questions are surfaced honestly at the forum | Known problems are hidden until after approval |

Three honest-keeping rules fall out of this:

1. **Go to the strongest objector early — not last, not never.** The manipulative move is to build a coalition of the easily convinced and present the skeptic with a fait accompli. The honest (and, conveniently, more effective) move is the reverse: your sharpest critic, engaged early and privately, is your best free red team. If your proposal survives them, the forum is easy. If it doesn't, you just saved yourself a public failure.
2. **One story, adapted emphasis.** Rung 3 taught you to translate into each stakeholder's currency — reliability for the SRE, roadmap relief for the product lead. That's framing, and it's fine. What's not fine is telling the SRE the migration is two weeks and telling the product lead it's a quarter. Stakeholders talk to each other. Inconsistency isn't just unethical; it's operationally fatal, because being caught once converts every past and future 1:1 into suspected manipulation.
3. **The forum must retain the power to say no.** If you've pre-wired well, a "no" at the forum is unlikely — but it has to be *possible*, and new information raised in the room has to be able to change the outcome. The moment the meeting becomes pure theater, you've stopped building consensus and started laundering a private decision through a public ritual. People can smell it, and it burns exactly the trust that Rung 2 spent months building.

> **Common misconception:** "Pre-wiring is playing politics — a strong proposal should be able to win on merits in the open meeting." This gets it backwards. The forum is not a neutral merit-evaluation machine; it's a social setting with anchoring, status dynamics, and time pressure, where the *cost of changing one's mind is at its maximum*. Refusing to socialize your idea doesn't make the process purer — it just means the objections arrive in the venue where they're most expensive to resolve and most likely to be about face-saving rather than substance. Pre-wiring done honestly is the opposite of politics: it's making sure every stakeholder gets a real, unhurried hearing of the actual argument, and that the argument gets improved by their objections before it's frozen in public positions.

## The workflow (copy this)

You have a proposal (doc drafted per Rung 4, stakeholder map from Rung 3) and a forum on the calendar in ~2 weeks. Here's the sequence.

**Step 1 — List and sort the room.** Take everyone who'll be in the forum (plus anyone influential who won't be but whose opinion travels). Sort into four bins from your Rung 3 map: **decider**, **likely objectors**, **affected/needed** (their team does work if this lands), and **supportive/neutral**. Verify: you can name the likely #1 objection for each objector. If you can't, your map is stale — ask an ally what each person cares about lately.

**Step 2 — Sequence the 1:1s.** Order matters:

```mermaid
flowchart TD
    A[Trusted ally first:<br>rehearsal + intel] --> B[Strongest likely objector:<br>harvest the hard objections early]
    B --> C{Objections survivable?}
    C -- "Fatal flaw found" --> D[Stop. Rework the proposal.<br>Cheapest possible failure —<br>thank the objector, revise, restart]
    C -- "Addressable" --> E[Affected teams / needed parties:<br>their currency, their costs, their fingerprints]
    E --> F[Decider, near the end:<br>full picture, remaining open questions,<br>zero surprises]
    F --> G[Forum: ratify, resolve the<br>genuinely open items, commit]
```

**The order is a funnel: cheap intel first, hard objections early while change is cheap, the decider late enough to see an already-hardened proposal, the forum last — where it merely ratifies.**

Why this order: the ally costs you nothing and tells you what you're walking into. The strongest objector goes second because their objections drive the biggest revisions, and you want revisions *before* you've shown the doc widely (re-socializing a changed doc to five people is expensive). The decider goes near the end because they should see the strongest version, along with an honest account of who objected to what and how you resolved it. Deciders are heavily influenced by "have the right people looked at this?" — arrive with that answered.

**Step 3 — Run each 1:1 as a harvest, not a pitch.** 25–30 minutes. Send the doc (or a one-pager) a day ahead. The shape:

- *Frame (2 min):* "This isn't decided — I want your objections while the design is still cheap to change." Say it and mean it.
- *Context in their currency (5 min):* the problem as it affects *them*, per Rung 3.
- *Listen (15 min):* ask "what would make this fail?" and "what am I missing about your side of this?" Then be quiet. Take visible notes. Do not rebut in real time unless the answer is trivial — "let me think about that properly" is a power move, not a weakness, and it keeps the exchange from becoming a debate.
- *Close with an honest ask (3 min):* If they're convinced: "Can I note in the doc that you've reviewed the oncall impact?" (Only if true — Rung 9 covers borrowed endorsements; the rule here is never claim more agreement than you got.) If they're not convinced: "What would change your mind?" — and write down the answer verbatim. That sentence is either your next work item or the honest open question you'll surface at the forum.

**Step 4 — Metabolize between conversations.** After each 1:1, before the next: update the doc where the objection was right (credit it: "Priya flagged that the dual-write window risks…"), add honestly-weighed alternatives where someone proposed one, and add unresolved disagreements to an explicit **Open questions** section with the dissenter's position stated fairly — check the phrasing with them ("here's how I've summarized your concern — did I get it right?"). That check is both ethics and tactics: a dissenter whose objection is accurately represented in your doc has little to ambush you with, and often softens because being heard was half of what they wanted.

**Step 5 — Brief the decider.** Late, but never last-minute. Cover: the proposal in two minutes, who you've talked to, what changed as a result, what remains genuinely open, and what you're asking the forum to decide. Ask: "Anything you'd want resolved before Thursday?" Verify: the decider can state your proposal and its main tradeoff back to you in one sentence. If they can't, they're not ready, and neither are you.

**Step 6 — Run the forum as ratification.** Open by naming the process: "This doc's been through 1:1s with platform, SRE, and payments; sections 4 and 6 changed as a result. Two questions are still open — that's most of today." Then spend the meeting on the genuinely open items. Effect on the room: objectors hear their input already shaped the doc; the undecided hear that scrutiny already happened (the anchor is now confidence, not doubt); and the meeting does real work on the real remaining questions — so the ratification is earned, not staged.

**Verify the whole loop worked:** no objection raised at the forum should be one you're hearing for the first time from someone you pre-wired. If a pre-wired stakeholder ambushes you anyway, that's signal — either your 1:1 didn't actually land (they didn't feel safe objecting privately) or something shifted since. Follow up 1:1, not in the room.

### A worked scenario

You're a staff engineer proposing to replace the homegrown feature-flag system with a vendor product. Forum in two weeks: your director Dana (decider), platform lead Marcus (his team built and owns the current system), SRE lead Priya, product eng leads Sam and Aisha, plus your ally Tomás.

**Day 1 — Tomás (ally):**

> **You:** Before I socialize the flag proposal — what am I walking into?
> **Tomás:** Marcus. That system is his baby, he built v1. And honestly the doc reads like the current system is junk. He'll hear it as a performance review.
> **You:** Ugh. It's not junk, it's just outgrown. Okay — I'll reframe. What does Marcus want these days?
> **Tomás:** His team's drowning in flag-related support tickets. He complains about it constantly.

Two things learned for free: the objection isn't technical, and the currency is *support burden relief*. Your doc's framing was about to insult the one person whose cooperation you most need.

**Day 3 — Marcus (strongest objector).** You've already reworked the doc's framing: the current system was the right build for 2021 and succeeded so hard it outgrew its design.

> **You:** You built this system, so you know its edges better than anyone — I want your objections while this is still cheap to change.
> **Marcus:** *(reading)* …The migration section is fantasy. You've got two weeks for the payments flags. Payments has flags nested inside flags. That's a month alone.
> **You:** I didn't know about the nesting. What else am I underestimating?
> **Marcus:** Vendor SDK cold-start cost. We measured it when we evaluated vendors in 2022 and it killed the idea.
> **You:** Is that eval written up anywhere? If the numbers still hold, that might genuinely kill this. Let me benchmark the current SDK version and bring you the results either way.
> **Marcus:** …Sure. It's in the platform wiki.
> **You:** One more thing — if this lands, the flag support-ticket queue moves to the vendor. Does that matter to you?
> **Marcus:** *(pause)* That queue is a third of my team's interrupts.

You didn't pitch; you harvested. You got a real risk (migration estimate), a testable objection (SDK cold-start — which becomes a Rung 6 benchmark artifact), and you surfaced his currency without making it a bribe. Note what "what would change your mind" produced: a falsifiable claim you can go measure.

**Day 8 — after 1:1s with Priya, Sam, Aisha.** Priya wanted vendor-outage behavior specified (doc now has a failure-modes section crediting her). Sam is enthusiastic. Aisha is unconvinced on cost and won't move: her objection goes in Open Questions, phrased her way — you Slacked her the summary first and she adjusted one word. Your benchmark came back: cold-start fixed two SDK versions ago; you sent Marcus the results and the harness so he can rerun it himself (artifacts that opponents can rerun — Rung 6). His migration correction is now in the doc, with credit, and the timeline moved from six weeks to ten. The honest number, not the pretty one.

**Day 10 — Dana (decider), 15 minutes:**

> **You:** Short version: vendor flags, ten-week migration — that's up from my first draft because Marcus caught a real problem in payments. Priya's reviewed failure modes. One open question, and it's real: Aisha thinks the seat pricing doesn't scale past next year, and we haven't resolved it. I'd like Thursday to focus there.
> **Dana:** Marcus is okay with this? Honestly I expected him to be the blocker.
> **You:** He hasn't endorsed it and I won't claim he has. But his two big objections are in the doc, one changed the timeline, and the other we benchmarked — he has the harness. Ask him directly on Thursday.
> **Dana:** That's better than most proposals I see. Send me the cost model before the meeting.

Note what you did *not* do: claim Marcus's support. You reported exactly the state of agreement. If Dana asks Marcus and his account matches yours, your credibility compounds (Rung 2). If you'd oversold and Marcus contradicted you in the room, the proposal — and your account balance — would take the hit instead.

**Day 14 — the forum** opens with the process summary, spends forty minutes on Aisha's cost question (the one genuinely open item), and lands on approval gated on a renegotiated pricing tier — an outcome the meeting itself produced, which is exactly what a ratification forum with real power looks like.

## Produce the artifact

Build a **pre-wire plan** for a real (or realistic) proposal you want to land. One page, three parts:

1. **The room roster.** Every forum attendee plus off-forum influencers. For each: bin (decider / likely objector / affected / support), their currency (Rung 3 terms), your predicted #1 objection from them, and the sentence you'd open their 1:1 with.
2. **The sequence.** Ordered list of 1:1s with dates, following the funnel (ally → strongest objector → affected → decider), and for each: the *harvest question* you'll ask and what "this conversation succeeded" looks like (e.g., "Marcus's objections are specific and testable, not positional").
3. **The honesty checks.** Written answers to: What is the one story I'm telling everyone? What would I do if the strongest objector finds a fatal flaw? Which open questions will I surface at the forum even though they weaken my pitch? Would I be comfortable if all my 1:1s were transcribed and compared?

Then run at least the first two 1:1s and revise the plan afterward. The revision is the point — if nothing in your stakeholder map changed after two conversations, you weren't listening, you were pitching.

## Pitfalls

- **Pitching instead of harvesting.** If you talk for 20 of the 30 minutes, you ran a rehearsal, not a pre-wire. The 1:1's product is *their objections*, captured accurately. Ratio check: they talk more than you do.
- **Skipping the scary conversation.** The strongest objector is precisely the 1:1 you'll be tempted to skip or schedule last. Skipping it converts a cheap private objection into an expensive public one — and it's the first step onto the manipulation side of the line, because avoidance and isolation are the same move.
- **Claiming support you don't have.** "Marcus is on board" when Marcus said "I don't hate it" will detonate in the meeting the moment Marcus speaks. Report agreement at exactly the resolution you received it: reviewed ≠ agreed ≠ endorsed.
- **Inconsistent stories.** Different emphasis per audience is framing; different facts per audience is lying with extra steps. Stakeholders compare notes — assume every 1:1 is eventually common knowledge.
- **Pre-wiring into a rubber-stamp meeting.** If you've resolved *everything* privately and the forum is pure theater, attendees eventually notice their attendance is decorative, and the resentment lands on you. Leave the genuinely open questions genuinely open, and let the room work on them.
- **Surprising the decider.** Every other slip is recoverable. A decider blindsided in their own forum will stall the proposal on principle — saying "later" is how they regain control.
- **Treating incorporated feedback as a favor granted.** When you take Priya's failure-mode concern into the doc, credit her in the text. Silent incorporation gets you a better doc but forfeits the co-authorship effect, which was half the value.
- **Over-wiring small decisions.** Nemawashi for a two-way-door, ten-line-diff decision is process theater and burns other people's time — a Rung 2 withdrawal. Pre-wire in proportion to blast radius and reversibility.

## Terms used

- **Nemawashi (根回し):** Japanese term, from preparing a tree's roots before transplanting; in business (notably Toyota's consensus culture), the practice of quietly building agreement with each stakeholder individually before a formal decision meeting.
- **Pre-wiring:** the Western business-vernacular equivalent — socializing a proposal with attendees before the meeting so the forum confirms rather than discovers.
- **Harvesting objections:** running early 1:1s to *collect* concerns rather than to pitch; the objections are the yield.
- **Fingerprints:** visible traces of a reviewer's input in the final doc; the mechanism by which reviewers become defenders.
- **Ratification:** a meeting whose function is to make an already-socialized agreement official and commit the group to it — while still retaining real power to say no.
- **Ambush:** presenting a consequential proposal to a forum with no prior socialization and expecting a same-meeting decision.
- **Exchange model / currencies:** Cohen & Bradford's framework (*Influence Without Authority*): influence as trade in what each party values (Rung 3).
- **Say-do ratio / credibility account:** Rung 2's frame; pre-wiring honestly is a deposit, being caught overselling is a large withdrawal.
- **Open questions section:** the part of the doc that states unresolved disagreements fairly, in phrasing the dissenter has approved.

## Going deeper

- **Cohen & Bradford, *Influence Without Authority*** — the exchange model underlying why incorporated feedback produces advocacy: you're paying in the currencies of recognition and being-heard.
- **Will Larson, *Staff Engineer*** — "Getting in the room (and staying there)" and the writing-and-influence material; the structural argument that forums are downstream of prior conversations.
- **Toyota's nemawashi practice** — widely described in lean-management literature (e.g., Jeffrey Liker, *The Toyota Way*, principle 13: "make decisions slowly by consensus, thoroughly considering all options; implement rapidly") as the consensus half of decision-making.
- **Rung 4 (design doc)** is the *what* you socialize; **Rung 6 (artifacts)** is what you build when a harvested objection is testable — like Marcus's cold-start claim; **Rung 7 (disagree-and-commit)** is what happens when the forum, despite good pre-wiring, decides against you.

## Check yourself

1. Why is a group meeting close to the worst venue for changing someone's mind? Name at least two distinct mechanisms.
2. In what order should you run pre-wire 1:1s, and what is the reasoning for placing the strongest objector second and the decider near the end?
3. State the test that separates honest pre-wiring from manipulation, and give two concrete behaviors on each side of the line.
4. What should you do when a 1:1 stakeholder remains unconvinced after you've heard them out — and how does that action protect you at the forum?
5. Your forum went perfectly: every question was pre-answered, the meeting rubber-stamped in 15 minutes, three meetings in a row. Why might this be a warning sign rather than a success?

<details><summary>Answers</summary>

1. (a) Public commitment: stating a position in front of peers makes backing down socially costly, so people defend positions instead of evaluating arguments. (b) Anchoring/cascades: the first confident opinion disproportionately sets the room's direction. (c) Real-time asymmetry: raising an objection takes seconds, answering one properly can take minutes you don't have in a forum.
2. Ally first (free intel and rehearsal), strongest objector second (their objections drive the biggest revisions, and you want to revise *before* wide socialization — plus a fatal flaw found here is the cheapest possible failure), affected/needed parties next (currency framing, fingerprints), decider near the end (they see the hardened proposal plus an honest account of who reviewed it, with zero surprises), forum last (ratification plus the genuinely open questions).
3. Test: pre-wiring changes minds with the same arguments you'd make publicly; rigging changes outcomes with pressure or information you'd never show publicly. Honest side: going to the strongest objector early; one consistent story with adapted emphasis; visible credited revisions; forum retains real power to say no; comfortable if all 1:1s were transcribed. Manipulative side: isolating the skeptic behind a pre-built bloc; different facts for different audiences; burying known problems until after approval; a theater forum where dissent is futile.
4. Ask "what would change your mind?", record it verbatim, and put the unresolved disagreement in an explicit Open Questions section phrased in wording the dissenter has confirmed is fair. This protects you because a fairly-represented dissenter has nothing to ambush you with at the forum, the decider sees honest process instead of hidden conflict, and the objection often softens because being heard was much of what they wanted.
5. A forum with nothing genuinely open to decide is theater. Attendees eventually notice their presence is decorative, the resentment attaches to you, and you've crossed from consensus-building into laundering pre-cooked decisions through a ritual — burning the trust the pre-wiring was supposed to build. Leave real questions open and let the room do real work on them.

</details>

## TL;DR

- Minds change cheaply in private and expensively in public: forums impose public commitment, anchoring, and time pressure — so do the persuasion before the meeting (nemawashi: prepare the roots before transplanting).
- Sequence the 1:1s as a funnel: ally (intel) → strongest objector (harvest hard objections while revision is cheap) → affected teams (currency + fingerprints) → decider (no surprises, ever) → forum (ratification).
- Run 1:1s as harvests, not pitches: "what would make this fail?", then listen; they should talk more than you.
- Incorporate objections visibly and with credit — reviewers with fingerprints on the doc defend it (Cohen & Bradford's exchange: pay in recognition, receive advocacy).
- Report agreement at exactly the resolution you got it: reviewed ≠ agreed ≠ endorsed; overselling detonates publicly.
- Unresolved dissent goes into an Open Questions section, in wording the dissenter approves — heard dissenters don't ambush.
- Ethics test: same arguments you'd make publicly, one consistent story, objector engaged first not isolated, forum retains real power to say no; if transcripts of your 1:1s being shared would embarrass you, you're rigging, not pre-wiring.
- The forum's job is to make commitment official and resolve the genuinely open items — a pure rubber-stamp meeting is theater and eventually costs you trust.
- Pre-wire in proportion to blast radius; nemawashi for trivial reversible decisions is process theater.
- Handle: *the meeting is the last place a mind gets changed — do the changing before the meeting.*
