# Status Updates That Build Trust
> The weekly update is not paperwork — it's the instrument you use to charge your manager's trust battery and buy back your own autonomy.

**Tier:** 4/10 - Trustworthy Status | **Lesson handle:** `status-updates-that-build-trust`

## Intuition

Picture two engineers on the same team, both three weeks into a migration project.

Engineer A goes quiet when work gets hard. Their manager pings them Thursday afternoon: "Hey, how's the migration going?" A answers honestly — "pretty good, hit a snag with the auth service but working through it" — and feels vaguely annoyed at being checked on. Two weeks later the snag turns out to be a two-week delay, the manager finds out in a planning meeting when someone else mentions it, and now the manager checks in every other day. A experiences this as micromanagement. The manager experiences it as the only way to know what's true.

Engineer B sends a short written update every Friday without being asked. Progress, in plain terms. The two things that might go wrong, named before they happen. One specific thing they need. When the auth-service snag appears, it shows up in that week's update as a risk with a date attached: "if the auth team can't review by Wednesday, the end-of-month date moves — here's my fallback." The manager forwards the update almost verbatim to their director, spends zero minutes wondering what's really happening, and — this is the payoff — leaves B completely alone.

Same work. Same snag. Radically different amount of freedom.

The mechanism is not charm and it's not luck. It's Rung 3's communication contract, executed: the no-surprises rule turned into a repeating, predictable artifact. Your manager's core fear (from Rung 2) is being surprised — looking uninformed in front of their boss, discovering a slipped commitment after they've already re-promised it upward. A good status update is you defusing that fear on a schedule, before the anxiety even forms. That's the rung's handle: **send the update before their anxiety arrives — status is how you buy autonomy.**

Micromanagement, in the overwhelming majority of cases, is not a personality flaw in your manager. It's an information-starvation response. Managers pull for status when it isn't pushed to them. Push it, consistently and honestly, and the pulling stops — because there's nothing left to pull for.

## What's actually happening

### The trust battery

Tobi Lütke, CEO of Shopify, describes working relationships with a metaphor he calls the **trust battery**. When you start working with someone, the battery sits at some middling charge — say 50%. Every interaction after that either charges it or drains it. Deliver what you said, when you said, flagged the way you said you'd flag it: small charge. Miss silently, surprise them, shade the truth even slightly: large drain. Critically, the battery's charge level determines how your future actions get interpreted. At 80% charge, a slipped date reads as "something unusual happened to a reliable person." At 20%, the identical slip reads as "this is who they are."

Status updates are the highest-frequency trust-battery transaction you have with your manager. A 1:1 happens weekly at best and is half conversation. A project ships every quarter or two. But a written update lands every single week, and every single one is a data point in your manager's running model of the question that actually matters to them: *when this person tells me something, is it true, and is it early?*

This is why the update's honesty matters more than its news. A truthful "we slipped a week, here's why, here's the new plan" is a **deposit**. A cheerful "on track!" that turns out to be false is a withdrawal so large it can wipe out months of deposits — because it doesn't just cost you that project, it retroactively poisons every previous "on track" you ever sent. Your manager now has to re-audit their model of you.

### Why the surprise is worse than the slip

Here's the asymmetry most engineers don't see until someone shows them. From Rung 2: information compresses as it moves up. Your manager took your last status, compressed it into a sentence, and gave that sentence to their director. The director compressed it again for the VP. Your "on track" is now load-bearing in commitments two levels above you, made by people who have never seen your codebase.

When you slip and say so **early**, your manager absorbs the change cheaply: they update their sentence before repeating it, maybe reshuffle a dependency, and the org's picture stays true. When you slip **silently** and it surfaces later, your manager has already spent their own credibility vouching for a false picture. They are now surprised *in front of their boss* — the exact fear from Rung 2 — and the damage lands on their trust battery with the director, not just yours with them.

That's why the emotional math is inverted from how it feels. Reporting a slip feels like confessing failure. It is actually the opposite: it's the one move that demonstrates your reporting is real. Managers do not primarily grade you on whether estimates hold — every experienced manager knows estimates are probabilistic. They grade you on whether your *signal* is reliable, because your signal is what they build on.

### The anatomy: progress + risks + asks

The format that carries all of this is three sections. Not five, not a template with twelve fields. Three.

**Progress** — what moved since last update, stated as outcomes, not activity. "Auth middleware merged and deployed to staging" is progress. "Worked on auth stuff, lots of meetings" is a diary entry. Anchor to the milestones your manager already knows about, because those are the nouns in the sentence they repeat upward.

**Risks** — the things that could break the plan, named *while they are still maybes*. This is the section that separates trust-building updates from CYA updates. A risk entry has three parts: the thing, its trigger or deadline, and what you're doing about it. "Risk: auth team hasn't scheduled our security review. If it's not on the calendar by Wed, the 3/28 date moves ~1 week. I've pinged their lead; if no reply by Tuesday, I'll ask you to escalate." A named risk that later materializes is not a failure — it's the system working. You predicted it, everyone had time to react, nobody was surprised.

**Asks** — specific, actionable requests with owners and deadlines. "Need: your +1 on the design doc by Thursday so we can start the risky part Monday." An update with no asks, week after week, is a mild smell — it usually means you're absorbing blockers silently instead of routing them to the person whose job is removing them.

The whole thing should be readable in ninety seconds. BLUF from Rung 3 applies: overall state in the first line, details after.

### Calibrated language

The three-section format fails if the words inside it are mush. "Making good progress," "mostly done," "should be fine" — these phrases are doing hedging work, not communicating work. The fix is a small controlled vocabulary where each term has a defined meaning that you and your manager share (agree on it once, explicitly — it takes two minutes in a 1:1):

| Term | Defined meaning | What your manager does with it |
|---|---|---|
| **On track** | I still expect to hit the committed date; no unmitigated risks | Nothing. Repeats it upward with confidence. |
| **At risk** | Date still possible, but a named risk could move it; mitigation in flight | Reads the risk, decides whether to help; pre-warns their boss softly |
| **Slipped** | Date has moved. New date attached, always. | Updates commitments upward *now*, cheaply |
| **Blocked** | Zero progress possible until a named thing happens; owner and ask attached | Acts today — unblocking is their job |
| **Done** | Shipped/merged/verified — the definition of done we agreed on, not "code complete" | Crosses it off for real |

Two rules make the vocabulary trustworthy. First: **"at risk" must appear before "slipped" ever does.** If a date moves without having spent at least one update in "at risk," you were either not looking or not saying — both drain the battery. (True bolts from the blue happen; when one does, say explicitly that it was unforecastable and why.) Second: **"slipped" always ships with a revised plan in the same message.** A slip without a new date is a problem-dump; a slip with a new date and a cause is a professional managing reality. This is the bridge to Rung 5 — you never hand up a problem without at least the first draft of the answer.

```mermaid
flowchart TD
    A[Something changed on your project] --> B{Does it threaten a<br>committed date or scope?}
    B -- No --> C[Fold into next<br>scheduled update]
    B -- Yes --> D{Has the date<br>actually moved?}
    D -- Not yet, but it could --> E[Mark AT RISK in next update:<br>risk + trigger + mitigation.<br>If trigger is before the next update, flag now]
    D -- Yes --> F[Do not wait for Friday]
    F --> G[Same day: slip + cause +<br>revised date + revised plan,<br>via the agreed channel]
    E --> H{Risk materialized?}
    H -- Yes --> F
    H -- No --> I[Note it resolved next update —<br>credibility for the forecast]
```

**The takeaway: routine news waits for the cadence; a moved date travels the moment you know it, never later.**

### Why this kills micromanagement at the root

Put the pieces together. Micromanagement is pull-based status collection by an information-starved manager. The weekly progress+risks+asks update converts the whole relationship to push. Calibrated language means the update can be trusted at face value, no interrogation needed. The at-risk-before-slipped rule means the manager never gets ambushed, so their surprise-fear stays dormant. And the trust battery, charged weekly, means that when you eventually say "I need three more days and I don't want to explain why yet," the answer is "sure" — because two years of accurate Fridays are standing behind the sentence.

Autonomy isn't granted. It's purchased, in weekly installments, with accurate status.

> **Common misconception:** "Status updates are for my manager's benefit — visibility theater I perform so they feel in control." Backwards. The updates are *your* instrument. They are how you pre-empt check-ins, control the narrative about your own work in your own words, create a written record of risks you called early, and accumulate the trust that later converts into scope and slack. A manager can survive your silence — they'll just pull status by hovering. You are the one who pays for that with your autonomy.

## The workflow (copy this)

A repeatable weekly loop. Assumes you've agreed on cadence and channel per Rung 3 (say, Friday, written, Slack thread or doc).

1. **Negotiate the vocabulary once.** In a 1:1, propose the five calibrated terms and their definitions (table above). Ask: "When I say 'at risk,' here's what I'll mean — does that work for you? And what's your threshold for wanting to hear something before Friday?" Write the answers down. → verify: your manager has explicitly agreed to the definitions and named their escalation threshold.

2. **Keep a running log, not a Friday memory dump.** Two minutes at end of day: bullet what moved, what worried you. Friday's update becomes a five-minute edit instead of a twenty-minute reconstruction, and nothing gets forgotten or unconsciously rounded up to "fine." → verify: writing the update takes under ten minutes.

3. **Draft in the fixed skeleton.** Every week, same shape:

   ```
   [Project] — [On track / At risk / Slipped] for [date]

   Progress
   - <outcome shipped/merged/decided>
   - <outcome>

   Risks
   - <risk> — trigger/date — <mitigation> (or "None new; X from last week resolved")

   Asks
   - <specific request, owner, by-when> (or "None")
   ```

   First line is the whole update for a skimming reader; everything below is optional depth. → verify: the state word in line one matches the defined vocabulary, and every risk has a trigger and a mitigation.

4. **Run the honesty pass before sending.** Three questions: (a) Would I stand behind the state word if my manager's director read this? (b) Is there anything I *know* that would surprise my manager if they learned it elsewhere first? If yes, it goes in — that's the no-surprises rule with teeth. (c) Is any "risk" actually already a slip I'm soft-pedaling? If the date has moved, say slipped. → verify: nothing in your head contradicts anything in the update.

5. **Send on the cadence, every time — especially boring weeks.** "On track, no new risks, no asks" takes ten seconds to read and still charges the battery, because the *reliability of the artifact itself* is half the signal. Skipped weeks teach your manager the channel is unreliable, and the pinging resumes. → verify: you have not skipped a week in the last month.

6. **Break cadence for slips, on purpose.** The moment you know a committed date moved: same-day message, agreed channel, four parts — what slipped, why, new date, changed plan. Then reference it in the next scheduled update so the written record stays complete. → verify: time between "I knew" and "they knew" is measured in hours.

7. **Close the loop on old risks.** When a flagged risk resolves, say so ("auth review happened Tuesday; risk retired"). When one materializes, connect it ("the review slipped as flagged last week; executing the fallback, date holds"). This is what makes your risk section a forecast instead of a disclaimer pile. → verify: no risk ever silently disappears from the update.

8. **Audit quarterly.** Skim your last twelve updates. Did any slip appear without an at-risk warning first? Did your manager ask a status question the update should have answered? Each is a calibration bug — fix the update, not the manager. → verify: check-in pings from your manager are trending toward zero.

## Produce the artifact

Write one real status update for your current main project, using the skeleton from step 3, and put it through the honesty pass. If you already send updates, take last week's and rewrite it. Grade yourself against this checklist:

- [ ] Line 1 contains project, calibrated state word, and the committed date
- [ ] Every progress bullet is an outcome (shipped/merged/decided), not activity ("worked on")
- [ ] At least one risk named, with trigger and mitigation — or an explicit "none new," which you'd defend under oath
- [ ] Any slip carries a revised date and revised plan in the same message
- [ ] At least one ask with owner and by-when — or explicit "none"
- [ ] Readable top to bottom in 90 seconds
- [ ] Passes the forward test: you'd be comfortable if your manager pasted it verbatim to their director

Here's a worked example of the artifact done well, in a realistic scene:

**Scene: Friday, 4:40pm. Priya (engineer) posts her weekly update; Marcus (her manager) reads it before his Monday staff meeting.**

> **Payments migration — At risk for Mar 28**
>
> **Progress**
> - Dual-write path merged and live in staging; 48h of shadow traffic, zero mismatches
> - Rollback runbook reviewed and signed off by SRE
>
> **Risks**
> - Auth team hasn't scheduled our security review (needed before prod). If it's not booked by **Wed 3/19**, Mar 28 moves ~1 week. Mitigation: pinged Dana (their lead) Thursday; if no slot by Tuesday I'll ask you to raise it with her manager.
> - Last week's flaky-CI risk: resolved (was a runner disk issue).
>
> **Asks**
> - If the review isn't booked by Tuesday EOD, need you to escalate to Dana's manager. I'll hand you a two-line summary to forward.

**Marcus** (Monday, in staff meeting, to his director): "Payments migration is at risk for the 28th — single dependency on a security review. We'll know by Wednesday; fallback only costs a week."
**Director:** "Fine. Flag me Wednesday either way."

Notice what happened: Priya's exact structure survived two levels of compression, Marcus never had to ask her a single question, and the potential slip was pre-sold upward *before it existed* — so if it lands, it's an executed contingency, not a surprise. Now the counterfactual, same facts, badly played:

**Marcus:** "Priya, quick check — payments still good for the 28th?"
**Priya:** "Yeah, should be fine. Waiting on a security review but I'm sure it'll get scheduled."
*(The review doesn't get scheduled. The 28th arrives. It slips in the Monday staff meeting, discovered live.)*
**Director:** "You told me two weeks ago this was on track."
**Marcus**, later, to Priya: "From now on, can you send me daily updates on this one?"

Same engineer, same dependency, same one-week slip. The only variable was when the information moved — and the price was paid in autonomy.

## Pitfalls

- **The watermelon update.** Green on the outside, red on the inside — "on track" driven by optimism or fear rather than evidence. One exposed watermelon costs more trust than a year of honest at-risks. If you catch yourself *hoping* rather than *expecting*, the word is "at risk."
- **Activity instead of outcomes.** "Attended 6 meetings, investigated the flaky test, paired with Sam" tells your manager you were busy, not whether the project moved. Busy is assumed; report movement.
- **Risk laundering.** Listing a slip as a "risk" because the softer word is more comfortable. If the date has already moved in your head, it has moved. Say slipped, attach the new date.
- **The disclaimer pile.** Ten vague risks every week ("scope may change," "dependencies exist") so that whatever happens, you technically called it. This destroys the section's signal. Risks are specific, dated, and mitigated, or they're not listed.
- **Saving bad news for the 1:1.** "I'll tell them Thursday face-to-face" means three days in which your manager might re-commit the old date upward. Bad news travels by the fastest agreed channel; the 1:1 is for discussing it, not revealing it.
- **Skipping boring weeks.** Silence is not "no news"; to your manager silence is *unmeasured risk*. The empty update ("on track, none, none") is the cheapest trust deposit available. Send it.
- **Asks with no handles.** "Would be great to get some support on the auth stuff" gives your manager nothing to execute. Owner, action, deadline — or it's a sigh, not an ask.
- **Letting the update replace judgment on urgency.** The cadence is the floor, not the ceiling. Anything past the escalation threshold you agreed in Rung 3 moves immediately. "It was in Friday's update" is not a defense for something you knew Tuesday.
- **Cc-ing the world.** The update's candor depends on its audience being your manager (and whoever you two agreed on). Blasting it to three teams turns it into marketing, and marketing is where honesty about risk goes to die. Visibility to wider audiences is a different artifact — that's Rung 7's territory.

## Terms used

- **Trust battery** — Tobi Lütke's (Shopify) metaphor: every interaction charges or drains a running trust level that determines how your future actions are interpreted.
- **Progress + risks + asks** — the three-section status format: outcomes achieved, threats to the plan with mitigations, specific requests with owners and deadlines.
- **Calibrated language** — a small, pre-agreed vocabulary (on track / at risk / slipped / blocked / done) where each term has one defined meaning for both parties.
- **Watermelon status** — reporting that is green outside, red inside; the canonical trust-destroying update.
- **BLUF** — bottom line up front (Rung 3): state first, details after.
- **No-surprises rule** — the load-bearing rule from Rung 3: your manager never learns material news about your work from anyone but you, and never late.
- **Push vs. pull status** — pushed status arrives on a schedule you own; pulled status is extracted by check-ins. Micromanagement is chronic pull.
- **Escalation threshold** — the pre-agreed line (Rung 3) above which news moves immediately instead of waiting for the cadence.

## Going deeper

- **Tobi Lütke on the trust battery** — his interview in *The New York Times* (Corner Office, 2016) and subsequent podcast appearances lay out the metaphor in his own words; worth reading the original rather than the paraphrases.
- **Andrew Grove, *High Output Management*** — the foundational text on reporting as a managerial instrument; his treatment of monitoring and "task-relevant maturity" explains from the manager's side exactly why good status earns loose oversight.
- **Will Larson, *An Elegant Puzzle: Systems of Engineering Management*** — Larson writes from the receiving end of engineer updates; useful for understanding what a strong engineering manager actually does with your status.
- **Julia Evans, "Get your work recognized: write a brag document"** — downstream of this rung: your weekly updates become the raw material for the brag doc you'll build at Rung 7.
- **Your own last three months of updates (or their absence)** — the single highest-value study object. Reread them next to what actually happened. Every divergence between the words and the reality is your personal calibration curriculum.

## Check yourself

1. Your manager reads "at risk" in your update. Per the calibrated vocabulary, what exactly are you claiming, and what two elements must accompany the label?
2. Why does a silent slip damage your manager's standing with *their* boss, not just your standing with your manager?
3. It's Tuesday. You just learned a committed date will move by a week. Your written update goes out Friday and your 1:1 is Thursday. What do you do, and why?
4. What is a "watermelon" update, and why does one cost more trust than a dozen honest "at risk" reports?
5. Your teammate says: "I skip the update on quiet weeks — nothing to report." Give the two reasons this is a mistake.

<details><summary>Answers</summary>

1. You're claiming the committed date is still achievable but a *named* threat could move it. The label must come with (a) the specific risk plus its trigger or decision date, and (b) the mitigation you're running. "At risk" with no risk named and no mitigation is just hedging.
2. Because information compresses upward: your manager turned your last "on track" into a commitment they personally repeated to their director. A silent slip means they vouched for a false picture — they get surprised in front of their boss, draining *their* trust battery at the level above. You didn't just miss a date; you spent their credibility without asking.
3. Send it the same day through the agreed channel — slip, cause, new date, revised plan, in one message. A moved date is past the escalation threshold, so it travels immediately; the cadence is a floor, not a ceiling. Thursday's 1:1 is for discussing the plan, not revealing the news, and Friday is three days of your manager possibly re-committing a dead date.
4. Green on the outside, red on the inside — an "on track" driven by hope or fear rather than evidence. It costs more because when it's exposed it doesn't just burn that project; it retroactively invalidates every previous green you ever sent, forcing your manager to re-audit their whole model of your signal. Honest at-risks do the opposite: each one that resolves or lands as forecast *proves* your reporting is calibrated.
5. First, silence isn't read as "all fine" — it's read as unmeasured risk, and it invites pull-based check-ins (the seed of micromanagement). Second, half the trust value is in the artifact's *reliability itself*: a ten-second "on track, no new risks, no asks" still charges the battery, because it demonstrates the channel never goes dark.

</details>

## TL;DR

- Micromanagement is information starvation; a pushed weekly update removes the reason to pull.
- Every update is a trust-battery transaction (Lütke): accurate and early charges it, surprises drain it disproportionately.
- Format is three sections: **Progress** (outcomes, not activity), **Risks** (named, dated, mitigated), **Asks** (owner + action + deadline).
- Use calibrated words with agreed definitions: on track / at risk / slipped / blocked / done. Mush like "mostly fine" is hedging, not reporting.
- "At risk" must precede "slipped"; a slip that arrives without a prior warning means you weren't looking or weren't saying.
- "Slipped" always ships with the new date and revised plan in the same message — never a bare problem.
- Slips break cadence: same-day, agreed channel. The Friday update is the floor for routine news only.
- Send the boring "on track, none, none" weeks too — the reliability of the artifact is half the signal.
- Write for the forward: your manager should be able to paste your first line to their director unedited.
- Autonomy is purchased in weekly installments of accurate status; the record of risks you called early is also your best insurance when one lands.
