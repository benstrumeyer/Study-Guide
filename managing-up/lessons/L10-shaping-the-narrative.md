# Shaping the Narrative

> At senior/staff level, managing up stops being reporting and becomes co-authorship: you write the story of your systems in your director's voice, translate technical risk into business consequence early enough to matter, and teach the whole skill downward.

**Tier:** 10/10 - Shaping the Narrative | **Lesson handle:** `shaping-the-narrative`

## Intuition

Everything below this rung had one shape: you produce clean signal, your manager amplifies it. Rung 4 taught you to send status before anxiety arrives. Rung 7 taught you to keep your outcomes legible. Rung 8 taught you to arm your manager for rooms you're not in. In all of those, the story already existed — your job was to report it accurately and on time.

At senior and staff level the shape inverts. There often *is* no story yet. Leadership doesn't have a paragraph about your platform's migration risk, or why the team is spending a quarter on reliability instead of features, or what "the auth system is fragile" actually means for the Q3 launch. Somebody is going to write that paragraph. If you don't, it gets written by whoever is loudest, most senior, or most recently in the room — and then you spend six months living inside a narrative you'd never have signed off on.

Think of the difference between a war correspondent and a speechwriter. The correspondent reports what happened, accurately, after the fact — that was rungs 1 through 9, and it's honorable, necessary work. The speechwriter works *before* the speech: they know what the speaker needs to say, they know the audience, and they draft words the speaker will deliver as their own. Nobody applauds the speechwriter. The speech still moves the room.

That's the rung-10 move: **you stop being the source of the story and become its author, and you deliberately publish it in someone else's voice.** Your director walks into the VP staff meeting and says, "The payments migration is our biggest risk this half; we're de-risking it in three cuts, and the first cut ships in March." She believes it, she can defend it, she'll repeat it under questioning — and you wrote it. Not by manipulation. By doing the translation work she didn't have the technical depth or the hours to do, and handing it to her in exactly the shape her room needs.

There's a second inversion at this rung. Below staff level, managing up is mostly *for you* — your autonomy, your growth, your promotion. At this rung the skill matures into something the org depends on: technical truth reaching decision-makers while there's still time to act on it. When a staff engineer fails at managing up, the cost isn't a missed promotion. It's a datacenter migration nobody budgeted for, a security posture the board learns about from an incident, a team that burns a year on the wrong bet because the risk paragraph never got written. Mastery here looks less like career management and more like being the org's early-warning system with a really good editor.

## What's actually happening

### The narrative layer is real and it runs the company

Organizations above a certain size don't run on facts; they run on *compressions of facts* — short, repeatable stories that survive being retold. "Search is slow because of tech debt." "The mobile team ships fast but breaks things." "The migration is basically done." Rung 2 taught you that information compresses as it moves up a level. At rung 10 you internalize the consequence: **by the time information reaches the people who allocate money and headcount, only the compression survives.** The full nuance you put in your beautifully calibrated status update is gone by the second hop. What survives is one or two sentences.

Those sentences drive real decisions. A director hears "the migration is basically done" and reassigns two engineers. A VP hears "that system is fragile" without a quantified consequence and either overreacts (freeze all changes) or underreacts (nods, moves on). The compression *is* the decision input. So the question is never *whether* your work will be compressed into a sentence — it will be. The question is who writes the sentence.

Junior engineers experience this as unfairness: "they don't understand what we actually do." Senior engineers experience it as physics and work with it: if only a sentence survives, then craft the sentence, test it, and hand it to the person who'll carry it.

### Your manager becomes a partner, not a conduit

Through rung 9, your manager sat between you and the org: you sent signal up, context came down. At staff level, you and your manager (and often your director) jointly own a piece of the org's story — the technical health of an area, a multi-quarter bet, a risk register. The relationship stops being reporting and becomes something closer to a writers' room:

- **They bring:** what the VP is anxious about this quarter, which narratives are already circulating, what the budget cycle looks like, which battles are winnable.
- **You bring:** ground truth about the systems, early detection of technical risk, and the translation from "the replication lag is growing" to "we will start losing orders during peak in roughly Q4 if nothing changes."

Neither of you can write the story alone. They'd get the technical substance wrong; you'd get the audience and timing wrong. The failure modes at this level are almost always one party trying to solo it: the staff engineer who writes a 12-page technically-perfect doc that lands with a thud because it ignores the political weather, or the director who presents a technical strategy their staff engineer first hears about in the all-hands.

### Why "in their voice" is load-bearing

You could present the narrative yourself — sometimes you will. But a story carried by your director does things your version can't:

1. **It travels rooms you'll never enter.** VP staffs, budget reviews, board prep. Rung 8's handle — promotions are decided in rooms you're not in — generalizes: *everything* important is decided in rooms you're not in. The narrative has to work without you standing next to it.
2. **It survives cross-examination only if the carrier owns it.** A director reading your slide verbatim gets one follow-up question deep before collapsing. A director who *believes* the story — because you built it with her, stress-tested her on the hard questions, and gave her the numbers behind each claim — can defend it for an hour.
3. **It doesn't cost you the credit that matters.** Engineers new to this rung worry that writing in someone else's voice means invisibility. The opposite happens: directors know exactly who armed them, and being the person who makes leadership smarter is the single most-repeated description of staff-level impact. Your rung-7 brag doc entry isn't "I presented to the VP." It's "authored the risk framing that redirected two headcount to the migration two quarters before the deadline."

The corollary: ghost-writing a narrative means **the carrier gets final edit.** If your director softens your risk paragraph in a way you think is dishonest, that's a rung-6 pushback conversation. If she softens it in a way that's merely less dramatic than you'd like, that's her call — it's her voice, her room, her judgment about her audience. In their voice means genuinely theirs, not you operating them like a puppet. The moment it stops being honestly theirs, you've crossed from influence into manipulation, and it will eventually detonate on both of you.

> **Common misconception:** "If I write the narrative in my director's voice, I disappear — she gets the credit and I get nothing." Backwards. The director knows exactly who armed her, and so does everyone who watches which engineer she pulls into the room when the hard questions start. "Presented well to the VP" is a line-item; "the person who makes my director dangerous in planning meetings" is a reputation — and reputations, not line-items, are what staff+ promotions are built from. The engineers who insist on personally presenting everything cap out at the rooms they can physically attend.

### Risk translation: the core technical skill of this rung

The highest-value narrative you'll ever write is the early risk translation. The pattern of a preventable disaster is depressingly constant: engineers knew for months, engineers said so repeatedly, and what they said never converted into a form that could compete for leadership attention. "The test suite is flaky" loses to "here's a revenue dashboard" every single time — not because leadership is stupid, but because one of those is denominated in a currency they can act on and one isn't.

The translation has a fixed grammar:

**Technical fact → business consequence → time window → decision.**

- *Technical fact:* "Write throughput on the primary DB grows 8% monthly; we're at 70% of instance ceiling."
- *Business consequence:* "When we hit the ceiling, checkout latency spikes and we start dropping orders during traffic peaks."
- *Time window:* "At current growth, that's roughly Q4 — before the holiday peak."
- *Decision:* "We can shard now for about six engineer-months, or buy 12 more months with a vertical upgrade at $X/month while we plan the shard. I recommend the upgrade now and sharding in H1. I need a decision by end of month for either to land in time."

Every clause is doing work. Without the consequence, it's a technical curiosity. Without the window, it's not urgent. Without the decision, it's a worry, not an ask — and rung 5 taught you what arriving with only a problem makes you. The rung-10 addition to rung 5 is *earliness*: you're running this translation on risks that are two to four quarters out, where the data is fuzzy and you have to commit to rough numbers anyway. A precise-sounding "roughly Q4, ±1 quarter" that turns out to be Q1 is vastly more useful to the org than a defensible silence. Calibrated language (rung 4) is what lets you be early *and* honest: say your confidence out loud.

### Multi-level managing up without undermining anyone

At staff level you routinely interact two or even three levels up — your director, their VP, sometimes a CTO. This is the highest-landmine terrain in the whole guide, and rung 9's skip-level rules still apply, with one extension: **the more senior you get, the more your unmanaged words move markets.** A casual "yeah, that service is held together with tape" said to a VP in a hallway can spawn a surprise audit of a team whose manager first hears about it in the audit invite.

Three rules keep multi-level influence clean:

1. **No new information upward without the middle knowing first.** Not approval — *knowledge*. Before the VP hears your migration-risk framing, your manager and director have seen it. This is the no-surprises rule (rung 3) pointed sideways: never make anyone in your chain look uninformed about their own area. A blindsided director becomes an opponent of your narrative for reasons that have nothing to do with its content.
2. **Deliver consistent narratives at different compressions.** The VP gets one paragraph, the director gets one page, your team gets the full doc — but they must be the *same story* at three zoom levels. The moment you tell the VP a rosier version than your team hears, you've forked the narrative, and forked narratives always merge eventually, in the worst possible meeting.
3. **Represent, don't relitigate.** If a decision was made at director level and you disagree, the VP conversation is not your appeals court. Disagree and commit (Grove — argued at full force in the room, then executed at full force outside it) binds harder at staff level, because your visible dissent up-level doesn't read as one engineer's opinion; it reads as "engineering is not aligned," and that story damages everyone including you.

### Teaching it downward closes the loop

The last mark of mastery is that you stop being the only person who can do this. Senior engineers on your team have the same structural problem you had at rung 4: real impact, illegible narrative. You now run the rehearsal room: before their design review with the director, they pitch you; you play the director, ask the questions she'll ask ("what happens if we do nothing?", "why now?", "what does this cost us in feature work?"), and they revise. You review their promo packets not for grammar but for *narrative* — does a sentence survive compression? You forward their wins upward with their name welded on (rung 7's crediting discipline, now pointed at other people's credit).

This isn't altruism accounting. An org where only one person can translate technical truth upward has a bus factor of one on its early-warning system. Fixing that is itself a staff-level narrative: "I made the whole team legible to leadership" is a sentence directors repeat.

```mermaid
flowchart TD
    A[Ground truth:<br/>technical risk or opportunity] --> B{Who does this<br/>decision belong to?}
    B -->|"Mine (within my scope)"| C[Decide, note it in a<br/>decision log, mention in status]
    B -->|"My manager's or director's"| D[Run the translation:<br/>fact → consequence → window → decision]
    B -->|"VP-level or cross-org"| E[Same translation, PLUS<br/>brief the chain before it travels]
    D --> F[Draft the narrative<br/>in the carrier's voice:<br/>one paragraph, their vocabulary,<br/>numbers they can defend]
    E --> F
    F --> G[Rehearse the carrier:<br/>play the hostile audience,<br/>stress-test the hard questions]
    G --> H{Carrier edits<br/>the story?}
    H -->|Softened but honest| I[Their voice, their call —<br/>ship it]
    H -->|Softened into dishonesty| J[Rung-6 pushback:<br/>make the cost of the<br/>soft version visible]
    J --> G
    I --> K[Narrative travels rooms<br/>you're not in]
    K --> L[Log outcome in brag doc +<br/>decision log; teach the<br/>pattern to your seniors]
```

**The staff-level narrative pipeline: translate early, draft in the carrier's voice, rehearse them, let them own the final edit — and escalate only dishonest softening, not stylistic softening.**

## The workflow (copy this)

This is the repeatable loop for taking a technical reality and turning it into a narrative your leadership carries. Run it whenever you spot a risk or opportunity that's more than a quarter out and bigger than your own scope.

**Step 1 — Write the ugly truth for yourself first.**
One page, no audience, no diplomacy. What is actually true? What breaks, when, how bad? What are you uncertain about? You cannot craft an honest compression of something you haven't stated plainly somewhere. This page never ships; it keeps you honest when the polished versions start drifting.

**Step 2 — Run the translation grammar.**
Fact → business consequence → time window → decision needed. Force numbers even when they're rough, and mark them as rough: "roughly Q4," "order of $200-400k," "two of the six engineers for a quarter." Verify: could a non-engineer read your four sentences and know what happens if nothing is done, by when, and what you're asking for? If any of the four clauses is missing, you're not done.

**Step 3 — Identify the carrier and the room.**
Whose voice does this story need? Usually your director; sometimes your manager; occasionally you. What room does it need to reach — planning, budget review, VP staff? What does that room already believe (there's *always* an incumbent narrative, even if it's "everything's fine over there")? Your story isn't landing in a vacuum; it's displacing something.

**Step 4 — Draft the paragraph in the carrier's voice.**
One paragraph. Their vocabulary, not yours: if your director says "customer trust" instead of "reliability," write "customer trust." Lead with consequence, not mechanism (BLUF, rung 3 — the mechanism is the appendix). Include the one number that makes it concrete and defensible. Then draft the two-sentence version that survives the next compression hop, because it will be compressed again.

**Step 5 — Co-author, don't present.**
Bring it to your manager/director as a draft, explicitly: "Here's how I'd frame the payments risk for the planning meeting — edit freely, you know that room better than I do." Then take their edits seriously; the ones that feel like watering-down are usually audience calibration you lack. Push back (rung 6 style — cost of the soft version made visible) only when an edit makes the story *false*, not merely calmer.

**Step 6 — Rehearse the carrier.**
Ten minutes, you play the hostile VP. The canonical five: *Why now? What if we do nothing? What does it cost? What are we not doing instead? How confident are you?* Give them the backing numbers on one reference sheet. A carrier who has survived your questioning survives the real room; a carrier who hasn't is one follow-up away from "let me get back to you," which downgrades the whole story.

A rehearsal in practice — Priya (staff engineer) prepping Dana (her director) for the H2 planning review:

> **Priya:** Before Thursday, let me play the VP for ten minutes. Start with the payments paragraph.
> **Dana:** "Payments is our biggest platform risk this half. Write volume grows 8% a month and we hit the database ceiling around Q4 — before holiday peak. We either shard now for six engineer-months, or buy twelve months of headroom for about $30k a month while we plan the shard. I'm recommending the headroom buy now and sharding in H1, and I need the call by end of month."
> **Priya:** *[as VP]* Q4 "roughly" — how roughly? If it's actually Q2 next year this can wait.
> **Dana:** ...it's based on the growth trend?
> **Priya:** That answer downgrades the whole ask. Here's the line: "Three months of measured growth, ±1 quarter of confidence — and the failure mode lands on holiday peak, so we plan for the early edge." Say it back.
> **Dana:** "Plus or minus a quarter — but the downside case lands on holiday peak, so we plan to the early edge." Good. He'll also ask what we're *not* doing.
> **Priya:** Truthfully: the reporting revamp slips six weeks in the shard-now option, nothing slips in the headroom option. That's actually your closer — the recommendation costs him nothing this half.
> **Dana:** Then I'm leading with that. And I'm cutting your third paragraph about replication topology entirely.
> **Priya:** It's yours. Cut away.

Notice what happened: Dana's first fuzzy answer got caught in rehearsal instead of in the room, the "what slips" answer became the close, and Priya conceded the topology cut without a fight — mechanism is appendix, and it's Dana's voice.

**Step 7 — Keep the chain lit.**
Before the story travels above your director, everyone between you and its destination has seen it. A two-line heads-up is enough: "FYI — this framing of the migration risk is going into Thursday's planning deck." No one in your chain should ever learn your narrative from their boss.

**Step 8 — Track the story after it ships.**
Narratives decay and mutate. Three weeks later, ask your director what stuck; listen in reviews for how your paragraph is being paraphrased. If it's mutating into something false ("I heard the migration is done?"), issue a correction through the same carrier, fast — stale narratives are surprise generators, and rung 3 taught you what surprises cost. Log what actually happened (decision made, resources moved) in your brag doc with the outcome, not the activity.

**Step 9 — Teach the loop.**
Each time you run steps 1-8 with a senior engineer riding along, you've deepened the org's bench. Rehearse their pitches the way you rehearse your director. The steady state you're aiming for: the loop runs on your team without you.

## Produce the artifact

Build a **Narrative One-Pager** for one real technical risk or opportunity in your current org (or your most recent one). This is the artifact you'd hand your director. Format:

```markdown
# [Risk/opportunity name] — narrative brief
Prepared for: [carrier, e.g., "Dana (Director, Platform)"]  Target room: [e.g., "H2 planning review"]
Status of this doc: draft for co-editing — you own the final voice.

## The paragraph (carrier's voice, ≤120 words)
[Consequence-first. One defensible number. Ends with the decision needed and the window.]

## The two-sentence version (survives the next compression)
[What the VP repeats to the CTO.]

## Backing numbers (one line each, with confidence)
- [metric, value, trend, confidence: high/med/low]
- [cost estimate, range, confidence]
- [time window, basis, confidence]

## Hostile-question prep
- Why now? → [answer]
- What if we do nothing? → [answer]
- What does it cost / what slips? → [answer]
- How confident are we? → [honest calibration]

## Chain status
- [ ] Manager has seen this
- [ ] Director has seen this
- [ ] Safe to travel above director
```

Acceptance test: give the paragraph to someone non-technical. If they can answer "what happens if nothing is done, by when, and what's being asked for," it works. If they say "sounds like some technical thing," return to Step 2.

## Pitfalls

- **Writing the doc instead of the paragraph.** Staff engineers default to the 12-page RFC. Leadership decisions run on the paragraph; the RFC is the appendix for the two people who'll read it. If you can't compress it, you don't own the story yet — someone else will compress it for you, badly.
- **Puppeteering the carrier.** Scripting your director so tightly that she's reciting words she doesn't believe. It fails at the first follow-up question and it corrodes the partnership. Co-author, rehearse, then genuinely hand over ownership — including edit rights you don't love.
- **Crossing from influence into spin.** The line: influence is choosing which true things to emphasize for which audience; spin is emphasis that creates a false impression. If the two-sentence version would make an engineer on your team say "that's… not what's happening," you've crossed it. Your credibility is the asset every future narrative draws on; spend it once on spin and rung 4's trust battery drains for years.
- **Blindsiding the middle.** Getting the VP excited about a framing your manager has never seen. Even when the story is flattering, the blindside converts your chain from amplifiers into skeptics. The two-line heads-up costs nothing.
- **Risk translation without the decision clause.** Delivering fact + consequence + window and stopping. Leadership hears a worry, files it, and you get credit for anxiety rather than foresight. Rung 5 still governs: end with the decision, the options, and your recommendation.
- **Forked narratives.** Telling leadership "on track with manageable risk" while telling the team "this is a death march." The fork always merges — usually in an attrition conversation or an incident review — and when it does, both audiences stop trusting you.
- **Relitigating settled decisions up-level.** Using VP access to re-argue what your director already decided. It reads as disloyalty even when you're right, and it teaches your director to stop bringing you into rooms. Disagree and commit, or escalate *openly* with your director's knowledge — never around her.
- **Hoarding the skill.** Staying the sole translator feels indispensable and is actually a ceiling: if legibility collapses whenever you're on vacation, you've built dependence, not capability — and "irreplaceable in current role" is a classic anti-promotion narrative.

## Terms used

- **Narrative / compression:** the one-to-two-sentence version of a technical reality that survives retelling up the org; the actual input to leadership decisions.
- **Carrier:** the person whose voice a narrative travels in — usually your director; the carrier owns final edit.
- **Risk translation grammar:** technical fact → business consequence → time window → decision needed. All four clauses or it isn't done.
- **BLUF:** bottom line up front (rung 3) — consequence first, mechanism in the appendix.
- **Trust battery:** Tobi Lütke's model (rung 4) — credibility as a charge level that accurate early communication raises and surprises drain; at rung 10 it's the collateral behind every narrative you ship.
- **Disagree and commit:** Andy Grove / Intel, popularized at Amazon — full-force argument before the decision, full-force execution after; at staff level, binding across levels.
- **No-surprises rule:** rung 3's load-bearing rule, extended here to the whole chain: nobody between you and a narrative's destination learns it from above.
- **Forked narrative:** telling materially different stories to different audiences; always merges, always expensively.
- **Rehearsal room:** playing the hostile audience for a carrier (or a mentee) before the real meeting.
- **Skip-level:** conversation with your manager's manager (rung 9 rules still fully apply).

## Going deeper

- **Tanya Reilly, *The Staff Engineer's Path* (2022)** — the fullest treatment of operating at this level; her framing of staff work as maps, executive communication, and "being the adult in the room" extends this whole rung.
- **Will Larson, *Staff Engineer: Leadership Beyond the Management Track* (2021)** — especially the sections on managing your promotion narrative, working with executives, and "engineering strategy as narrative"; the collected staff-eng interviews show the voice-of-the-carrier pattern repeatedly.
- **Andrew S. Grove, *High Output Management* (1983)** — the origin of much of this guide's machinery: information flow as a manager's medium, and the disagree-and-commit discipline in its original form.
- **Kim Scott, *Radical Candor* (2017)** — rung 8's framework; at this rung, reread the guidance on challenging directly *upward*, which is what honest co-authorship with a director requires.
- **Allan R. Cohen & David L. Bradford, *Influence Without Authority* (1989)** — the exchange model (currencies, reciprocity) that underlies clean multi-level influence: you're trading translation and foresight for context and reach, and it only works when both sides value the currency.
- **Barbara Minto, *The Pyramid Principle* (1987)** — the classic on consequence-first structured writing; the discipline behind the paragraph and the two-sentence version.

## Check yourself

1. State the four-clause risk translation grammar and explain what goes wrong when each clause is missing.
2. Your director rewrites your risk paragraph to sound significantly calmer. What determines whether you accept the edit or push back, and what does pushing back look like?
3. Why does a narrative carried by your director outperform the same narrative presented by you, even though you know the material better?
4. You're about to share a framing of your team's platform risk with the VP at an offsite. What must be true before you do, and why?
5. What's the difference between influence and spin at this rung, and what asset does spin spend?

<details><summary>Answers</summary>

1. **Technical fact → business consequence → time window → decision needed.** Missing consequence: it's a technical curiosity leadership can't price. Missing window: it's real but never urgent, so it loses to everything with a deadline. Missing decision: it's a worry, not an ask — leadership files it and you've generated anxiety instead of action (rung 5's problem-without-recommendation failure). Missing the fact itself: it's vibes, and it collapses at the first follow-up question.
2. The test is **honesty, not intensity**. If the calmer version is still true — same facts, softer register, calibrated for her room — it's her voice and her call; audience calibration is exactly what she brings to the co-authorship. If the edit makes the story *false* (e.g., a real Q4 breakage now reads as "no near-term risk"), that's a rung-6 pushback: make the cost of the soft version visible ("if the room hears no-near-term-risk, we won't get the headcount, and here's what Q4 looks like without it"), argue at full force, then commit to whatever she decides or escalate openly with her knowledge.
3. Three reasons: (a) her voice travels **rooms you'll never enter** — VP staffs, budget reviews — and the story must work without you beside it; (b) a carrier who genuinely owns the story survives cross-examination, where a messenger reading your slides collapses one follow-up deep; (c) organizational weight — the same sentence from a director is a directorate position, not one engineer's opinion. Your credit isn't lost: the director knows who armed her, and "makes leadership smarter" is the canonical staff-level reputation.
4. Your **manager and director must have already seen the framing** — knowledge, not necessarily approval — and the version you give the VP must be the same story your team and director hear, just at a different compression. Why: a blindsided middle converts your chain from amplifiers into opponents regardless of the story's merits (no-surprises rule pointed at the chain), and a forked narrative will merge later at maximum cost.
5. **Influence is choosing which true things to emphasize for a given audience; spin is emphasis that creates a false impression** — the test being whether an engineer close to the work would recognize the compressed version as accurate. Spin spends your credibility — the trust battery — which is the collateral behind every future narrative you'll ever need leadership to believe; it drains in one incident and recharges over years.

</details>

## TL;DR

- Above a certain altitude, orgs run on one-sentence compressions of your work — the only question is who writes the sentence. At staff level, you do.
- Your manager/director stops being a conduit and becomes a co-author: they bring the room and the politics, you bring ground truth and translation.
- Ghost-write the narrative **in the carrier's voice** — it travels rooms you can't enter and survives cross-examination only if they genuinely own it, so the carrier gets final edit.
- Core skill: risk translation grammar — **fact → business consequence → time window → decision needed.** All four clauses, quarters early, with confidence stated out loud.
- Rehearse your carrier: play the hostile VP, drill *why now / what if nothing / what does it cost / how confident*.
- Multi-level rules: no one in your chain learns your narrative from above; one story at multiple compressions, never a fork; represent settled decisions, don't relitigate them up-level.
- Push back on carrier edits only when they make the story false, not when they make it calmer — that's rung-6 machinery pointed at your director.
- Influence emphasizes true things; spin creates false impressions and drains the trust battery for years. Your credibility is the collateral behind every future narrative.
- Teach the loop downward — rehearse your seniors' pitches, keep their names on their wins. Mastery is when the team is legible to leadership without you in the room.
- The rung-10 shift in one line: you stop reporting the story and start writing it — in your director's voice, for the org's benefit.
