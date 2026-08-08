# The Communication Contract
> Stop guessing how your manager wants to hear from you — negotiate the cadence, format, and escalation rules explicitly, before the first fire.

**Tier:** 3/10 - The Communication Contract | **Lesson handle:** `the-communication-contract`

## Intuition

Two engineers on the same team ship the same amount of work. One of them gets pinged constantly — "hey, any update on the migration?", "quick sync?", surprise questions in standup. The other almost never gets pinged, has short pleasant 1:1s, and somehow always seems to have their manager's backing when a decision goes sideways.

The difference is rarely talent. It's that the second engineer and their manager have an *agreement* about how information flows between them — when updates come, what they look like, what counts as "you need to know this now" versus "this can wait for Thursday." The first engineer is running the same relationship on vibes, so the manager fills the silence with pings and anxiety.

Here's the thing most engineers never notice: **that agreement already exists whether or not you negotiated it.** Every manager has expectations about how often they'll hear from you, in what form, and what you'll escalate. If you never made those expectations explicit, you're bound by a contract you never read — and you find out its terms only when you breach them. Your manager thinks weekly written updates are obviously standard; you think "no news is good news"; three weeks later you're labeled a communication problem and you genuinely don't know why.

Rungs 1 and 2 gave you the mindset (your manager is an amplifier who needs clean input) and the reader model (their incentives, pressures, and fear of surprises). This rung is where you convert that understanding into a working system: an explicit, negotiated *communication contract*. It has four clauses — cadence, format, channels, and escalation threshold — plus one load-bearing rule that holds the whole discipline together: **no surprises**.

The payoff of doing this deliberately, once, in a 15-minute conversation: your manager stops checking on you, because they know exactly when the next signal arrives and trust that anything urgent will reach them before it reaches their boss. That's what autonomy actually looks like from the inside. It isn't granted; it's *purchased* with predictable communication.

## What's actually happening

### Why the implicit contract fails

Managers vary enormously in communication preferences, and — as you saw in rung 2 — those preferences are driven by their pressures, not their personality quirks. A manager whose director runs a Monday staff meeting needs your status by Friday afternoon, or they walk into that room uninformed. A manager juggling nine reports can't hold a 30-minute verbal download per person; they need scannable writing. A manager who got burned last quarter by a slipped commitment has a hair-trigger on anything that smells like schedule risk.

None of this is visible to you unless you ask. So the default state of a new engineer-manager pairing is two people running incompatible protocols and interpreting the resulting packet loss as a character flaw in the other person. The engineer reads the manager's Friday-afternoon pings as micromanagement. The manager reads the engineer's silence as either hiding something or not making progress. Both are wrong, and both problems dissolve the moment the protocol is negotiated out loud.

The fix is a single conversation — usually early in the relationship, but it works at any point, including years in — where you make four implicit things explicit:

1. **Cadence** — when do updates flow, and when do we talk live?
2. **Format** — what does a good update from me look like to you?
3. **Channels** — which kinds of information go where?
4. **Escalation threshold** — what do you want to hear about immediately, versus at the next checkpoint?

### The no-surprises rule

Before the clauses, the constitution. If the communication contract has one load-bearing rule, it is this:

**Your manager must never learn bad news about your work from someone other than you, and never later than they needed to know it.**

Why is this the single most important rule in the discipline? Go back to the rung 2 reader model. Your manager's core professional fear is being surprised in front of *their* boss — being asked "how's the migration going?" and either not knowing, or confidently saying "on track" when it isn't. When that happens, they don't just look uninformed; they look like they don't run their own team. And the damage flows straight back down to you, because the manager's rational response to being ambushed is to install surveillance: more check-ins, more detailed questions, less delegation. Micromanagement is very often a *symptom of a broken no-surprises rule*, not a personality trait.

Note carefully what the rule does and doesn't say:

- It does **not** say "have no problems." Problems are normal; every project has them.
- It does **not** say "only report certainty." "This might slip, I'll know by Wednesday" is a perfectly good no-surprises message. Early and fuzzy beats late and precise, every time.
- It **does** mean the moment *you* know something is at risk, the clock starts on when *they* know. Sitting on bad news while you try to quietly fix it is the classic failure — you're gambling your manager's trust on your ability to fix the thing before anyone notices. When the gamble fails, you've converted a routine schedule slip into an integrity question.

The corollary that makes the rule livable: bad news delivered early, through the agreed channel, with a plan attached, is *not* a withdrawal from the trust account. It's a deposit. (Rung 4 builds the full status format on top of this; here we're just establishing the pipe it travels through.)

### Clause 1: Cadence

Cadence is the rhythm of scheduled communication: how often you send written updates, how often you meet live, and what each slot is *for*. The key design principle is that scheduled communication is what makes unscheduled communication rare. Every question your manager doesn't have to ask is a question you answered before it formed.

A typical healthy cadence for a senior IC:

| Slot | Frequency | Purpose | Owner |
|---|---|---|---|
| Written status update | Weekly (often timed to land before your manager's own reporting deadline) | Progress, risks, asks — the trust deposit (rung 4) | You |
| 1:1 | Weekly or biweekly, 30 min | Things that need dialogue: career, feedback, ambiguity, relationships, decisions | Shared agenda, you drive |
| Ad-hoc escalation | As triggered by the threshold (clause 4) | "You need to know this before the next checkpoint" | You |
| Project reviews / standups | Per team norms | Team-level coordination | Team |

Two cadence details that punch above their weight:

**Time your written update to their consumption.** If your manager compiles their own upward report Monday morning, your update landing Friday at 3pm makes their job effortless and makes you the report whose material gets forwarded verbatim (remember rung 2: everything you send up gets compressed and forwarded — write for it). Ask directly: "When do you actually read these, and when do you need them by to be useful?"

**Do not let the 1:1 become a status meeting.** This is the most common cadence failure. If your 1:1 is you verbally reciting what you did this week, you're wasting the only slot on the calendar designed for dialogue, and the things that *need* dialogue — career growth, friction with a teammate, "am I working on the right things?" — never get airtime. Status goes in writing, on schedule. The 1:1 is for everything writing can't do.

### Clause 2: Format

Format is about how information is shaped when it flows upward, and the governing principle is **BLUF: Bottom Line Up Front.** BLUF is a writing convention with a long history in US military communication: state the conclusion, decision, or ask in the first line, then provide supporting detail below it, in decreasing order of importance.

Why BLUF and not narrative order? Because of what you learned in rung 2 about compression. Your manager reads your message in a gap between meetings, extracts one sentence from it, and carries that sentence upward. If your message buries the point in paragraph three, one of two things happens: they don't reach paragraph three, or they extract the wrong sentence. BLUF means *you* choose the sentence that survives compression.

Compare:

> ❌ "Hey, so I've been digging into the payment-retry work and it turns out the vendor's sandbox has been flaky all week, and their support has been slow, and I also found out the schema change we planned conflicts with what the data team is doing, so I've been talking to them, and anyway I'm starting to think the June 6 date might be tricky."

> ✅ "**Payment-retry is at risk for June 6; I'll have a firm answer Wednesday.** Two causes: vendor sandbox flakiness (their support is engaged) and a schema conflict with the data team (meeting them tomorrow). No action needed from you yet — flagging early per our agreement. If Wednesday's answer is 'slip,' I'll bring a revised date plus what we could de-scope to hold June 6."

Same facts. The first version makes your manager do the analysis and leaves them unsure whether they were just informed of a risk or not. The second is forwardable as-is, states the risk in line one, and tells them explicitly what (not) to do. Notice also the calibrated softness: "at risk," not "fine so far" and not "doomed."

Format is also personal. Rung 2's reader-vs-listener distinction applies directly: some managers absorb a written doc and come to the 1:1 with sharp questions; others don't truly process anything until they've talked it through. Some want three bullets; some want the appendix. You find out by asking — "What does the most useful update you get from anyone on the team look like?" — and by watching what they respond to. If they consistently reply to your risk bullets and ignore your progress bullets, you've learned what they read your updates *for*.

### Clause 3: Channels

Different channels have different properties — persistence, latency, interruption cost, audience — and a surprising amount of communication friction is just information traveling on the wrong channel. Slack is fast but ephemeral and interrupt-driven. Docs are durable and referenceable but slow. The 1:1 is high-bandwidth and private but scarce. Email sits in between and crosses org boundaries well.

The mapping that works in most orgs:

| Information | Channel | Why |
|---|---|---|
| Routine status (progress/risks/asks) | Written update (doc, email, or standing Slack thread — whatever they consume) | Scheduled, scannable, forwardable, creates a record |
| Quick factual question or FYI | Slack/chat | Low ceremony; async; no meeting needed |
| Risk crossing the escalation threshold | Direct message or call *now*, then written follow-up | No-surprises rule; speed first, record second |
| Anything ambiguous, emotional, or interpersonal | 1:1 (or ad-hoc live conversation) | Tone doesn't survive text; dialogue needed |
| Decisions and their rationale | Doc (then linked in chat) | Decisions relitigated verbally are decided twice; write once, reference forever |
| Career, feedback, compensation | 1:1 only | Private, dialogic, deserves full attention |

Two channel rules deserve emphasis:

**Never deliver genuinely bad news for the first time in a broadly visible channel.** If the launch is slipping, your manager hears it from you directly before it appears in the team channel or a status dashboard their boss also reads. Not because you're hiding it — it will be public within hours — but because the no-surprises rule includes *audience* surprises. A manager who reads about their own team's slip in a public channel at the same moment as their director has been ambushed just as surely as if you'd said nothing.

**Escalation-grade news goes person-to-person first, in writing second.** Speed of delivery beats polish of delivery when the threshold is crossed. Call, then confirm in writing so there's a record and a shared artifact.

```mermaid
flowchart TD
    A[I have information for my manager] --> B{Does it cross our\nescalation threshold?}
    B -- Yes --> C[Tell them directly NOW\nDM/call — before anyone else\ncan tell them]
    C --> D[Follow up in writing:\nwhat happened, impact,\nproposed next step]
    B -- No --> E{Does it need dialogue —\nambiguous, emotional,\ncareer, interpersonal?}
    E -- Yes --> F[Put it on the 1:1 agenda\nnow, discuss it there]
    E -- No --> G{Is it a decision or rationale\nothers will need later?}
    G -- Yes --> H[Write it in a doc,\nlink it in chat]
    G -- No --> I{Quick fact or FYI?}
    I -- Yes --> J[Slack it, async]
    I -- No --> K[It's status — hold it for the\nscheduled written update]
```

**The routing takeaway: urgency picks the speed, content picks the channel, and everything that isn't urgent or dialogic waits for its scheduled slot.**

### Clause 4: The escalation threshold

This is the clause engineers most often leave implicit, and it's the one that generates the worst failures in both directions. Escalate too little and you violate no-surprises. Escalate too much and you train your manager that your alarms are noise — and you look like you can't operate independently.

The fix is to *negotiate the threshold explicitly*. In the contract conversation, you ask some version of: **"What do you want to hear about immediately, versus at the weekly update, versus never?"** Most managers have never been asked this and will give you a genuinely useful answer, because it maps directly onto their fears (rung 2). Common threshold triggers you can propose if they don't volunteer them:

- Anything that threatens a **date or commitment** someone above them has heard.
- Anything involving **another team escalating** or a conflict going above your level.
- **Security, data, or customer-facing incidents**, even suspected ones.
- Anything a **customer or executive** might contact them about.
- **Budget/vendor surprises** beyond some agreed size.
- "I'm **blocked and my unblock attempt failed**" — after you've tried, not before.

Everything below the threshold travels in the scheduled update. This is what makes the threshold liberating rather than restrictive: once it's agreed, silence between checkpoints is *informative*. Your manager knows that no ping from you means nothing threshold-crossing has happened — which is precisely the state in which they leave you alone.

One more subtlety: the threshold is *renegotiable and situational*. During a high-visibility launch week, the threshold drops ("tell me about anything weird until we're stable"). During routine quarters, it rises. Good contract-holders re-tune it out loud: "This week is exec-demo week — flag me on anything, even small stuff. Back to normal Monday."

### Running your side of the 1:1

The 1:1 is the standing enforcement mechanism of the whole contract, and the single biggest upgrade most engineers can make is embarrassingly simple: **arrive with an agenda.**

An engineer who shows up empty converts the 1:1 into whatever the manager fills it with — usually status interrogation, which you've already made redundant with written updates. An engineer who maintains a running shared doc, adds items during the week as they occur, and opens with "I've got three things; what have you got?" is *visibly running their side of the relationship*. The signal that sends about your general operating maturity is out of proportion to the effort involved.

What belongs on your agenda: decisions you need, ambiguity you want resolved ("I'm reading the priority as X over Y — right?"), context requests ("what's the story behind the reorg?"), feedback in both directions, career threads, and anything interpersonal or fuzzy. What doesn't: anything you could have written down, and anything below the escalation threshold that isn't dialogue-shaped.

Keep the doc shared and persistent. It becomes the relationship's memory: what was agreed, what was raised, what keeps recurring. When review season arrives, or when a "we never talked about this" dispute looms, the doc is quietly decisive.

### The contract conversation itself

Here's what negotiating the contract actually sounds like. Priya is a senior engineer three weeks into working with a new manager, Marcus.

> **Priya:** I want to use ten minutes to figure out how you like to work, so you're never chasing me for information. Can I ask a few operating questions?
>
> **Marcus:** Sure, go for it.
>
> **Priya:** First — updates. Do you prefer written status or verbal? And how often is actually useful, versus noise?
>
> **Marcus:** Written, definitely. I compile my staff report Monday mornings, so honestly anything that reaches me by end of Friday is gold.
>
> **Priya:** Done — Friday by 3, short written update: what moved, what's at risk, what I need from you. Second: what do you want to hear about *immediately*, not at the Friday update?
>
> **Marcus:** Hm. Anything that puts the Q3 commitments at risk. Anything where another team's manager is going to email me. And honestly, anything customer-visible breaking, even if you've already fixed it — I'd rather explain a fixed thing than get asked about a thing I've never heard of.
>
> **Priya:** That last one is good to know — I'd have assumed a fixed incident wasn't worth pinging you about. Flip side: what do you *not* want pinged about? I don't want to train you to ignore my messages.
>
> **Marcus:** *(laughs)* Day-to-day technical calls are yours. If you're picking between two reasonable approaches, just pick and tell me in the Friday note if it's interesting. I only need to be in decisions that cost real money or cross team boundaries.
>
> **Priya:** Great. Last one — our 1:1. I'll keep a shared doc and bring an agenda so we're not doing status live, since you'll have it in writing. I'd like to keep that slot for the fuzzier stuff — priorities, feedback, career. That work?
>
> **Marcus:** That works. Most people use it to re-read me their tickets, so — yes, please.

Fifteen minutes, and notice what Priya now owns: an update cadence timed to Marcus's real deadline, an explicit escalation threshold (including one term — "ping me even about fixed incidents" — she would have gotten *wrong* by default), an explicit autonomy zone, and a 1:1 charter. Also notice the meta-signal: the act of proposing the contract is itself evidence that Priya is someone who can be left alone.

And the counterfactual, for contrast — same facts, no contract, four weeks later:

> **Marcus:** Hey, the data team's manager just grabbed me — apparently there's been a schema dispute going on for two weeks? I looked pretty out of the loop.
>
> **Dev:** Oh — yeah, I didn't want to bother you with it, I thought we were close to sorting it ourselves.
>
> **Marcus:** I'd rather be bothered. Can we do a quick daily check-in for a while, just so I know where things stand?

That last sentence is how micromanagement is born. Dev isn't less skilled than Priya; Dev just never found out that "another team's manager might email you" was above Marcus's threshold — because the threshold was never spoken.

## The workflow (copy this)

Run this once with any new manager (or right now with your current one — "we never did this" is a fine opener), then maintain it.

1. **Book the conversation.** Take 10-15 minutes of a regular 1:1. Frame it as *you optimizing for them*: "I want to make sure you're never surprised and never chasing me. Can we agree on how information should flow?" → *verify: manager engages rather than deflects; if they wave it off ("just use your judgment"), propose defaults yourself and ask for objections — silence to a concrete proposal is agreement, silence to an open question is nothing.*
2. **Negotiate cadence.** Ask: "How often do you want written status, and when does it need to land to be useful to *your* reporting?" Offer weekly-written as the default. Time it upstream of their deadline. → *verify: you know the day and hour your update is due, and why.*
3. **Negotiate format.** Ask: "What does the most useful update you get look like? Bullets or prose? How much detail?" Commit to BLUF regardless — the first line always carries the point. → *verify: you can describe their preferred format in one sentence.*
4. **Negotiate the escalation threshold.** Ask both directions: "What do you want to hear immediately?" *and* "What do you not want to be pinged about?" Propose the standard triggers (date risk, cross-team conflict, incidents, exec/customer visibility) if they're vague. → *verify: you can list 3-5 concrete triggers, and you know at least one thing that's explicitly yours to decide alone.*
5. **Agree channel mapping.** Confirm where status lives, where escalations arrive (DM? call?), and that 1:1 time is for dialogue, not status. → *verify: for any given message you could route it in under five seconds using the flowchart above.*
6. **Set up the 1:1 doc.** Create a shared running doc: agenda section (both add during the week), decisions/agreements log, parking lot. Add your first three items now. → *verify: doc exists, is shared, and you open the next 1:1 from it.*
7. **Write the contract down.** Five lines at the top of the 1:1 doc: cadence, format, channels, threshold triggers, 1:1 charter. → *verify: your manager has seen it and said "yes, that's what we agreed."*
8. **Honor it for six weeks, then review.** The contract only builds trust if the updates actually arrive on schedule — a negotiated cadence you then miss is worse than no contract. At the six-week mark ask: "Is the cadence right? Too much? Too little? Anything reaching you too late?" → *verify: at least one adjustment is discussed (even "no changes" said out loud counts — it means the contract is being consciously maintained).*
9. **Re-tune when conditions change.** New quarter, launch week, incident aftermath, new boss above your manager: proactively ask whether the threshold or cadence should shift. → *verify: threshold changes are stated out loud, not inferred.*

## Produce the artifact

Create your **communication contract header** — the five-line block that lives at the top of your shared 1:1 doc. Write it for your actual current manager, filling in what you know and marking what you'd need to ask (the gaps are your agenda items for the next 1:1):

```markdown
## How we work — [Your name] ↔ [Manager name]   (agreed YYYY-MM-DD, review in 6 weeks)

- **Cadence:** Written status every [day] by [time] (lands before [manager's reporting event]).
  1:1 [weekly/biweekly], agenda in this doc.
- **Format:** BLUF; [bullets/prose]; progress → risks → asks. Anything forwardable stands alone.
- **Channels:** Status → [written update location]. Quick questions → Slack. Escalations → [DM/call]
  first, written follow-up same day. Career/feedback/ambiguity → 1:1 only.
- **Escalate immediately:** [date/commitment risk] · [cross-team conflict going above me] ·
  [customer-visible incident, even if resolved] · [anything an exec might ask you about] · [___]
- **Mine to decide alone:** [technical approach within scope] · [___]  — reported in status, not pre-cleared.

### Agenda — next 1:1
1. [Fill the gaps above]
2.
```

Then pressure-test it: take the last piece of bad news you delivered (or sat on), and check it against your contract. Which trigger did it match? Which channel should it have traveled? How much earlier would your manager have known? If the contract wouldn't have changed anything, your threshold list is too vague — sharpen it until that incident routes cleanly.

## Pitfalls

- **Treating the contract as one-and-done.** Preferences drift, pressures change quarterly, and a contract negotiated in January silently expires by June. Review it explicitly; re-tune around launches and reorgs.
- **Negotiating the contract and then missing the cadence.** An explicit promise you break is worse than an implicit one — you've converted a style mismatch into unreliability. Only commit to a cadence you'll actually sustain; weekly-and-honored beats daily-and-abandoned.
- **Sitting on bad news while you try to fix it quietly.** The classic no-surprises violation. You're betting your manager's credibility on your private repair job. Flag at "might slip," not at "has slipped."
- **Escalating everything "to be safe."** Over-escalation is a real failure mode, not a virtue: it drowns the signal, trains your manager to discount your alarms, and reads as inability to operate independently. That's why the threshold conversation asks *both* directions — what to raise *and* what's yours alone.
- **Letting the 1:1 collapse into a status meeting.** If status is written and scheduled, spending the one dialogic slot re-reading it aloud means career, feedback, and ambiguity get zero minutes, forever. Guard the charter.
- **First-publishing bad news in a public channel.** Even accurate, even timely — if your manager reads about their own team's slip in a channel their boss also watches, you've ambushed them. Person-to-person first, record second.
- **Confusing BLUF with omitting detail.** BLUF orders information; it doesn't delete it. The conclusion leads, the supporting detail follows for whoever needs it. Managers who want depth still get it — below the fold.
- **Assuming your last manager's contract transfers.** Every clause — cadence, format, channels, threshold — is reader-specific. The contract is with a person, not with the role.

> **Common misconception:** "Escalating early makes me look like I can't handle things — a strong engineer absorbs problems and surfaces them only when solved (or unavoidable)." Exactly backwards, and it's the misconception that ends careers slowly. Managers don't rate you on the absence of problems — every project has problems, and experienced managers know it. They rate you on whether *your* problems ever ambush *them*. The engineer who says "this might slip; here's what I'm doing; firm answer Wednesday" reads as in control. The engineer whose slip arrives fully formed at the deadline — or worse, via another team — reads as either blind to risk or hiding it, and both interpretations buy you a daily check-in. Early escalation within an agreed threshold isn't weakness. It's the behavior the entire contract exists to make cheap.

## Terms used

- **Communication contract** — the explicit, negotiated agreement between you and your manager covering cadence, format, channels, and escalation threshold. Exists implicitly whether or not you negotiate it; negotiating makes it survivable.
- **No-surprises rule** — the constitution of managing up: your manager never learns bad news about your work from someone else, or later than they needed it.
- **BLUF (Bottom Line Up Front)** — writing convention from US military communication: lead with the conclusion/ask, then supporting detail in decreasing importance. Ensures the sentence that survives forwarding is the one you chose.
- **Cadence** — the agreed rhythm of scheduled communication (written updates, 1:1s), designed so unscheduled communication becomes rare.
- **Escalation threshold** — the explicitly agreed line between "tell me now" and "tell me at the next checkpoint." Negotiated in both directions: what to raise immediately, and what's yours to decide alone.
- **Channel mapping** — routing information by its properties: status to scheduled writing, escalations person-to-person then written, ambiguity and career to the 1:1, decisions to docs.
- **1:1 agenda / shared doc** — the persistent document both parties add to between meetings; the relationship's working memory and the enforcement mechanism of the contract.
- **Micromanagement (as symptom)** — frequent unsolicited check-ins are usually a manager's rational response to unpredictable information flow, not a fixed personality trait; predictable cadence is the cure.

## Going deeper

- **Rung 4 (next):** the written update itself — the progress/risks/asks format and the trust-battery model (Tobi Lütke) of why each on-time, accurate update buys autonomy. This rung built the pipe; rung 4 is what flows through it.
- **Rung 5:** what to attach to an escalation — the recommendation and options memo that turn "we have a problem" into "here's the decision I need."
- *The Effective Executive* (Peter Drucker) — source of the reader-vs-listener distinction used in the format clause, and the broader discipline of asking "what does my reader need in order to act?"
- *High Output Management* (Andy Grove) — the classic treatment of 1:1s as the subordinate's meeting: the report owns the agenda, the manager owns the listening; also frames meetings and reports as instruments of managerial leverage.
- *Radical Candor* (Kim Scott) — relevant here for the 1:1 charter: the relationship-building and feedback lanes the contract deliberately reserves the 1:1 for. Treated fully in rung 8.
- **BLUF** — study any well-run incident-report or postmortem culture in your own org; the executive-summary discipline is BLUF applied at document scale. Practicing it in Slack messages is the cheapest daily rep available.
- **Your own org's artifacts:** find the engineer whose updates your manager forwards verbatim. Reverse-engineer the format. That's your local house style, pre-validated.

## Check yourself

1. State the no-surprises rule precisely. Why does violating it tend to *create* micromanagement, mechanically?
2. Your build-vs-buy analysis just revealed the vendor option will blow the budget your manager already quoted to their director. Using the channel flowchart: what do you do in the next hour, and in what order?
3. What are the four clauses of the communication contract, and which two questions do you ask to negotiate the escalation threshold in *both* directions?
4. Why should routine status never be delivered verbally in the 1:1, even though the 1:1 is your highest-bandwidth channel?
5. What's wrong with "I escalate everything immediately, so I can never violate no-surprises"?

<details><summary>Answers</summary>

1. Your manager must never learn bad news about your work from someone other than you, nor later than they needed to know it. When violated, the manager gets ambushed (often in front of their own boss), concludes your information flow is unreliable, and rationally compensates by installing surveillance — more check-ins, more detail demands, less delegation. Micromanagement is the compensating mechanism for unpredictable signal.
2. This crosses the threshold (budget surprise + a number their director already heard). Tell your manager directly *now* — DM or call, person-to-person, before it appears in any doc or channel their boss might see. Then follow up the same day in writing: BLUF the impact ("vendor option exceeds quoted budget by X"), the cause, and your proposed next step (per rung 5, ideally options with a recommendation). Speed first, record second, audience-controlled throughout.
3. Cadence (when updates and 1:1s happen), format (what a useful update looks like — BLUF, their reader/listener style), channels (which information travels where), escalation threshold (immediate vs. checkpoint). The two threshold questions: "What do you want to hear about immediately?" and "What do you *not* want to be pinged about / what's mine to decide alone?"
4. Because status doesn't need dialogue and everything else on the 1:1 charter does. Written status is scannable, forwardable, and archival; delivering it verbally burns the only scheduled dialogic slot on content writing handles better, so career, feedback, ambiguity, and interpersonal topics get zero structural airtime.
5. Over-escalation drowns signal in noise: the manager learns your alarms don't discriminate, starts discounting them (so real threshold-crossings get less attention, quietly recreating the surprise problem), and reads the pattern as inability to operate independently. The threshold exists to make escalations rare enough to be loud.

</details>

## TL;DR

- A communication contract with your manager already exists — if you didn't negotiate it, you're bound by terms you've never seen. Make it explicit in one 15-minute conversation.
- The constitution: **no surprises**. Your manager never learns bad news from someone else, or later than they needed it. Violations mechanically produce micromanagement.
- Bad news early, with a plan, through the agreed channel is a trust *deposit*. Flag at "might slip," not "has slipped."
- **Cadence:** written status weekly, timed to land before your manager's own reporting deadline. Scheduled signal is what makes unscheduled pings unnecessary.
- **Format:** BLUF — the first line carries the conclusion/ask, detail follows. You choose the sentence that survives forwarding.
- **Channels:** status → scheduled writing; threshold-crossing news → person-to-person now, written follow-up today; ambiguity/career/feedback → 1:1; decisions → docs. Never first-publish bad news in a public channel.
- **Threshold:** negotiate both directions — "what do you want immediately?" and "what's mine to decide alone?" Over-escalation is a real failure mode, not a safe default.
- Run your side of the 1:1 with a shared persistent agenda doc; never let it collapse into verbal status.
- Write the contract down (5-line header in the 1:1 doc), honor the cadence without fail, and re-negotiate at the six-week mark and whenever conditions change.
