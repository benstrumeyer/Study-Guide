# Asking for More

> How to ask for feedback that's actually honest, scope that actually stretches you, and a promotion that actually lands — by arming your manager instead of petitioning them.

**Tier:** 8/10 - The Big Asks | **Lesson handle:** `asking-for-more`

## Intuition

Everything before this rung was about being a reliable, legible, low-drama engineer your manager can deploy with confidence. This rung is where you cash some of that in.

There are three big asks in an engineering career, and they come in a natural order:

1. **Feedback** — "Tell me what's actually limiting me."
2. **Scope** — "Give me a bigger problem."
3. **Promotion** — "Recognize, in title and pay, that I already operate at the next level."

Most engineers get all three backwards. They ask for feedback in a way that guarantees a polite non-answer ("any feedback for me?" → "no, you're doing great!"). They wait for scope to be handed to them, then feel passed over when it goes to someone who asked. And they treat the promotion as a single dramatic conversation — a courtroom plea delivered once, in a 1:1, usually after the decision was already made somewhere else.

Here's the reframe that makes all three asks work: **you are not asking your manager to judge you favorably. You are equipping your manager to advocate for you in rooms you will never enter.** Promotion committees, calibration meetings, headcount discussions, "who should own this?" hallway conversations — the decisions that shape your career happen without you present. Your manager is your representative in those rooms. The handle for this rung is literal: *promotions are decided in rooms you're not in — your job is to arm the person who is.*

An armed advocate needs three things from you: an accurate picture of your gaps (which is why feedback comes first), evidence that you close gaps when they're named (which is why scope comes second), and a documented case they can read aloud (which is why the promotion campaign comes last). Do them in order and each ask makes the next one easier.

## What's actually happening

### Why "any feedback?" gets you nothing

When you ask a vague feedback question, you hand your manager a social grenade. To answer honestly, they must — on the spot, with no preparation — choose a criticism, phrase it kindly, and risk souring the relationship. The safe move is "nope, keep doing what you're doing," and that's what most people do. It's not cowardice so much as economics: the cost of candor is immediate and personal; the benefit is distant and yours.

Kim Scott's **Radical Candor** framework names this failure precisely. Scott plots feedback behavior on two axes: *care personally* and *challenge directly*. The quadrant most managers fail into is not the nasty one — it's **ruinous empathy**: caring about you so much that they can't bring themselves to tell you the thing that would actually help. Scott's central claim is that withholding the hard truth is not kindness; it's a failure of care. Your job, when asking upward, is to make the challenge-directly half cheap for them.

You do that by:

- **Asking specific questions.** "What's one thing that would make my design docs easier to approve?" is answerable in ten seconds. "Any feedback?" requires them to do your homework.
- **Making the first critical answer safe.** The first time your manager risks a real criticism, your reaction sets the price of every future one. If you explain, defend, or visibly deflate, you've taught them that honesty with you is expensive. If you say "that's useful — tell me more," you've opened a pipe that keeps flowing.
- **Naming your own suspected gap first.** "I suspect I ramble in incident reviews — is that what you see?" gives them permission to confirm something you've already made discussable.

### SBI — the structure for feedback in both directions

The **Situation-Behavior-Impact (SBI)** model comes from the **Center for Creative Leadership**, and it's worth learning for two reasons: it's how good feedback arrives (so you can recognize and request it), and it's the safest structure for giving feedback *upward* — which you will eventually need to do.

- **Situation:** anchor to a specific, recent moment. ("In Tuesday's sprint planning...")
- **Behavior:** describe what was observably done — not motive, not character. ("...the two new tickets were added after we'd committed the sprint...")
- **Impact:** state the concrete effect. ("...which meant the team saw the commitment as soft, and two people asked me privately whether sprint scope is negotiable.")

SBI works upward because it never accuses. You are not saying "you're disorganized" (a character judgment your manager must defend against); you're reporting an observation and its effect, which they can act on without losing face. When you *request* feedback, you can even ask for it in this shape: "Can you give me a specific situation where I did that? I want to see what you saw."

### Why scope requests must be framed as team need

Asking for scope — a bigger project, ownership of a system, the tech-lead seat — fails when it's framed as personal appetite ("I want to grow," "I feel ready for more"). Your manager may sympathize, but sympathy doesn't allocate projects; *problems* allocate projects. The frame that works is: **here is a problem the team has, here is why I'm positioned to own it, here is what you'd get by giving it to me.**

This isn't spin. It's the same information sorted by the reader's incentives (rung 2). Your manager is measured on team output, not on your fulfillment. A scope ask framed as team need lets them say yes for reasons they can defend to *their* boss — which, per rung 2, is the only kind of yes that sticks.

### Why the promotion is a campaign, not a conversation

The promotion decision at most companies of any size works roughly like this: your manager writes or sponsors a case; that case is reviewed by a committee or calibration group of people who mostly don't know your work firsthand; they compare the written evidence against a leveling rubric and against other candidates. Three consequences fall out of this mechanism:

1. **The written evidence is the candidate.** The committee promotes the document. If your best work isn't legible in it, that work doesn't exist for this purpose. (This is why rung 7's brag doc was not optional.)
2. **Your manager's conviction and preparation matter enormously.** A manager who fumbles a question in calibration ("what's the scope of that migration, exactly?") loses your case. Arming them means they never fumble.
3. **The timeline is long.** Evidence must span quarters ("sustained performance at the next level" is the near-universal bar). A promotion you first mention in March cannot usually land in April. Serious candidates start the conversation two to four quarters out.

So the campaign has four phases, each with a named deliverable:

| Phase | What you do | Artifact |
|---|---|---|
| 1. Know the process | Learn the mechanics: rubric, cycles, who decides, what a packet looks like | Your notes on the actual leveling doc |
| 2. Name the target | Say the words out loud to your manager: level and rough timeframe | An explicit, dated agreement that you're "working toward L(n+1)" |
| 3. Agree on the gap | Turn the rubric into a specific, written gap list *your manager endorses* | Gap doc with 2-4 concrete items and evidence each would require |
| 4. Build the evidence | Take scope that closes the gaps; log results in the brag doc; check in quarterly | Growing promotion packet your manager could submit tomorrow |

The single most common failure is skipping phase 3. Without a manager-endorsed gap list, you're guessing at the target, and at packet time your manager can honestly say "I didn't realize you were expecting this cycle." With one, you've converted a vague aspiration into a checklist that two people are jointly tracking — and a manager who co-authored the gap list has quietly pre-committed to advocating when the list is done.

```mermaid
flowchart TD
    A[Want a promotion] --> B{Do you know the actual process?<br/>Rubric, cycle, who decides}
    B -- No --> C[Phase 1: Learn it.<br/>Read the leveling doc, ask how packets work]
    C --> D
    B -- Yes --> D{Has your manager heard you<br/>name the target level and timeframe?}
    D -- No --> E[Phase 2: Say it in a 1:1.<br/>'I want to work toward L5 over the next year']
    E --> F
    D -- Yes --> F{Do you have a written gap list<br/>your manager has endorsed?}
    F -- No --> G[Phase 3: Ask 'what would you need<br/>to see to sponsor me?' Write it down. Confirm it.]
    G --> H
    F -- Yes --> H[Phase 4: Close gaps with real scope,<br/>log evidence, review quarterly]
    H --> I{Gap list done and evidenced?}
    I -- No --> H
    I -- Yes --> J[Manager submits the packet<br/>you effectively co-wrote]
```

**The promotion flowchart's takeaway: never advance to the next phase on assumption — each gate is a sentence your manager must have actually said.**

> **Common misconception:** "If I'm performing at the next level, my manager will notice and promote me — asking makes me look pushy or entitled." In reality, managers juggle many reports, calibration favors the cases that are prepared and explicit, and a manager can't campaign for a target you've never named. Asking clearly and early isn't entitlement; it's the only way your manager can plan headcount, scope, and sponsorship around your goal. The engineers who look "entitled" are the ones who *skip the gap-agreement phase* and demand the title without the evidence — not the ones who ask how to earn it.

## The workflow (copy this)

### Workflow A — Getting real feedback (run monthly, takes five minutes of a 1:1)

1. **Prepare one specific question** tied to something recent. Rotate through categories: technical judgment, communication, influence, execution. Never "any feedback?"
2. **Prime it a day early** if your manager is a reader (rung 2): "Tomorrow I'd like your read on how I handled the API review — no prep needed, just flagging it."
3. **Ask, then stay silent.** Count to five in your head. The honest answer usually arrives after the polite one.
4. **Receive without defending.** Your entire allowed vocabulary in the moment: clarifying questions ("can you give me the specific situation?") and gratitude ("that's genuinely useful"). Explanation and rebuttal are banned for 24 hours — you can revisit later if something was factually wrong.
5. **Close the loop visibly.** Two weeks later: "You mentioned my design docs bury the decision — here's the last one, decision's now in the first paragraph. Better?" Nothing charges the feedback pipe like proof that feedback gets used.

### Workflow B — Asking for scope

1. **Find the intersection:** a real team problem × a capability you want to demonstrate × something nobody clearly owns. All three or don't ask.
2. **Pre-write the pitch in three sentences:** the problem and its cost; why you're positioned to own it; what you'd deliver and by when.
3. **Name the tradeoff yourself** (rung 6): what you'd deprioritize or hand off, so your manager doesn't have to discover the cost of yes.
4. **Ask in the 1:1, not in writing first** — scope requests benefit from reading their reaction — but **follow up in writing** so the ownership is on record.
5. **If the answer is "not yet," ask the gap question:** "What would you need to see for me to be the obvious choice next time?" That converts a rejection into a feedback session and a future claim.

### Workflow C — The promotion campaign (quarterly cadence)

1. **Phase 1 (one week):** Get the leveling rubric. Read the actual text, not the folklore. Find out when cycles run and what a packet contains. If no written rubric exists, ask your manager: "What distinguishes an L5 from an L4 on this team, in your words?" — and write their answer down.
2. **Phase 2 (one 1:1):** Name it plainly. Script below. Do not soften it into "someday I'd like to grow" — vague inputs produce vague sponsorship.
3. **Phase 3 (one 1:1 + one doc):** Ask: "What would you need to see, that you haven't seen yet, to sponsor me for L5?" Write the answers into a gap doc — 2 to 4 items, each with what evidence would close it. Send it back: "Here's what I heard — is this the list?" **The confirmed list is the contract.**
4. **Phase 4 (ongoing):** Use Workflow B to acquire scope that closes gaps. Log everything in the brag doc with evidence (rung 7). Every quarter, review the gap doc in a 1:1: "Where do you see each item now — closed, progressing, or stalled?" Update in writing.
5. **Packet time:** Hand your manager the raw material — gap doc with evidence per item, brag doc excerpts, peer names for feedback. Offer to draft the self-review in packet-friendly language. Then let them carry it; it must arrive in the room in *their* voice.

### The dialogue scripts

**Script 1 — Making the first critical answer safe (Workflow A in action):**

> **You:** I want to ask for something specific. I suspect that in incident reviews I jump to the fix before people have finished understanding the failure — does that match what you see?
> **Manager:** ...Honestly? A bit, yes. In the payments postmortem you proposed the retry change before Dana finished the timeline. She mentioned it felt steamrolled.
> **You:** That's really useful — I didn't know it landed that way with Dana. What would "doing it well" look like in the next one?
> **Manager:** Let the timeline fully land first. Maybe ask one question about it before proposing anything.
> **You:** Done. Flag it for me if you see it again — I'd rather hear it same-day.

Notice what didn't happen: no "well, the retry change *was* the right fix." The fix being right was never the issue, and defending it would have taxed the next piece of candor.

**Script 2 — The scope ask (Workflow B):**

> **You:** I want to pitch something. Our on-call load is the worst on the platform team — 40% of pages come from the ingestion service and nobody owns its reliability end to end. I'd like to own that: audit the alerts, kill the noise, and get us a real error budget by end of quarter. I've been the responder on most of those pages, so I already know where the bodies are.
> **Manager:** That's a real problem, but you're mid-flight on the schema migration.
> **You:** Right — the migration is my priority through the 15th. I'm proposing ingestion reliability as my next major thing after that, and I'd hand the migration runbook to Priya so it doesn't orphan. If it works, you get an on-call story for your Q3 review, and I get demonstrated ownership of a production system, which is one of the gaps we named for L5.
> **Manager:** ...Write that up in a half-page and I'll socialize it Thursday.

The ask ties together the team problem, the tradeoff (rung 6), the manager's own incentive (rung 2), and the promotion gap doc — every prior rung is load-bearing here.

**Script 3 — Naming the target and agreeing on the gap (Workflow C, phases 2-3):**

> **You:** I want to put something on the table explicitly so we can plan around it: I want to work toward Senior over the next two to three cycles. Not asking for it now — asking to build toward it deliberately, with you.
> **Manager:** Okay. I think that's a reasonable target.
> **You:** Then here's the question that matters: what would you need to see, that you haven't seen yet, to sponsor that case with full confidence?
> **Manager:** Two things, honestly. Design leadership on something cross-team — everything you've led so far has been inside our team. And I'd want other leads to know your work; right now your reputation lives mostly with me.
> **You:** So: one cross-team design where I'm the lead author, and visibility with at least two other leads — say, through design review and a demo or two. If I do those and keep everything else at current level, is the packet strong?
> **Manager:** With evidence, yes. Calibration will ask about the cross-team thing specifically.
> **You:** I'll write this up as a gap doc tonight and send it to you — correct anything I got wrong. And can we look at it together once a quarter?

The move that most people miss is the third-to-last line: **converting the manager's answer into a conditional commitment** ("if I do X and Y, is the packet strong?"). It's not a guarantee — cycles have budgets and politics — but it transforms "work hard and hope" into a tracked agreement, and it surfaces *right now* any hidden objection the manager was holding back.

**Script 4 — Giving feedback upward with SBI (because eventually you'll need it):**

> **You:** Can I give you a piece of feedback about the roadmap review? *(Ask permission — it costs nothing and buys receptivity.)*
> **Manager:** Sure.
> **You:** In Monday's review *(situation)*, the deadline for the search rewrite was presented to the VP as committed, but the team first heard that date in the meeting itself *(behavior)*. The impact is that two engineers now believe dates are decided without them, and I spent Tuesday re-selling a commitment I couldn't explain *(impact)*. Could we agree that externally-communicated dates get a team sanity-check first, even an async one?
> **Manager:** ...That's fair. I got squeezed for a date the night before. Async check works.

No accusation, no "you always," a concrete proposed fix — and note it ends with a *contract amendment* (rung 3), not a grievance.

## Produce the artifact

Build your **Gap Doc** — the phase-3 contract that drives the whole campaign. One page, in whatever doc system your team uses, shared with your manager. Template:

```markdown
# Path to [Level] — [Your name]
Target: [Level], aiming for the [cycle, e.g., H1 next year] cycle.
Agreed with [manager] on [date]. Reviewed quarterly. Last review: [date].

## Rubric expectations at [Level] (from the actual leveling doc)
- [Quote or paraphrase the 3-4 relevant rubric lines — not folklore]

## Agreed gaps (in my manager's words, confirmed)
1. **[Gap 1 — e.g., cross-team design leadership]**
   - Evidence that would close it: [e.g., lead author on one cross-team design, shipped]
   - Plan: [the scope you're pursuing via Workflow B]
   - Status: ☐ open / ◐ in progress / ✅ closed — [one line of evidence, linked]
2. **[Gap 2 ...]**
3. **[Gap 3 ...]** (2-4 items max — a 9-item list means the target is premature)

## Already at level (so calibration questions have answers)
- [2-3 bullets with brag-doc links: things you already do at target level]

## Open questions
- [e.g., "Does the packet need peer feedback from outside the team?"]
```

Rules for the artifact:

- **The gaps must be in your manager's words and confirmed by them.** A gap doc your manager hasn't blessed is a wish list.
- **Every status change gets a link**, not an adjective — a design doc, a launch email, a dashboard. You're pre-writing the promotion packet.
- **Review it quarterly out loud.** Silent docs rot. The quarterly review is also where new gaps surface early instead of at packet time.
- If you're between campaigns, the same template works for feedback themes: swap "gaps to next level" for "things I'm working on," and it becomes the doc that proves you metabolize feedback — which is itself next-level evidence.

## Pitfalls

- **Asking "any feedback for me?"** You will receive "no, you're great" approximately forever. Specific question, specific situation, or don't bother.
- **Punishing the first honest answer.** One defensive reaction can close the candor pipe for a year. Your 24-hour no-rebuttal rule exists because your in-the-moment judgment about "but that's not fair" is reliably wrong.
- **Framing scope asks as personal growth needs.** "I want to grow" gives your manager nothing to work with. "This problem is costing us X and I'm positioned to own it" gives them a reason they can repeat upward.
- **Treating the promotion ask as one conversation.** A single dramatic 1:1, especially near cycle time, reads as an ultimatum and arrives too late to shape the packet. Campaign, not courtroom.
- **Skipping the gap agreement (phase 3).** Without a manager-endorsed written gap list, you're optimizing against an imaginary rubric. This is the most-skipped, most-costly step in the entire lesson.
- **Confusing the conditional commitment with a guarantee.** "If you do X and Y the packet is strong" is real and valuable — but cycles have budgets, and reorgs happen. Keep the evidence portable (your brag doc survives a manager change; verbal promises don't).
- **Hearing "not yet" as "no."** "Not yet" plus "what would you need to see?" is a feedback session and a future claim. "Not yet" met with sulking is just a no you helped write.
- **Doing next-level work without next-level legibility.** If your cross-team design leadership isn't visible to the leads who'll be asked about you in calibration, it happened in a forest with no one around. Rung 7 runs concurrently with this entire rung.
- **Giving upward feedback as character judgment.** "You keep moving the goalposts" is an accusation; SBI's situation-behavior-impact is an observation. Only one of them gets acted on.

## Terms used

- **Radical Candor (Kim Scott):** feedback framework on two axes — *care personally* and *challenge directly*. Effective feedback requires both.
- **Ruinous empathy (Scott):** caring personally while failing to challenge directly — withholding hard truths out of kindness, the most common managerial feedback failure.
- **SBI — Situation-Behavior-Impact (Center for Creative Leadership):** feedback structure anchoring to a specific situation, observable behavior, and concrete impact; avoids character judgment, works in both directions.
- **Gap doc:** a short, manager-endorsed written list of what stands between you and the target level, with the evidence that would close each item.
- **Promotion packet:** the written case (self-review, manager case, evidence, often peer feedback) that represents you in the calibration/committee room.
- **Calibration:** the meeting where managers compare cases across teams against a shared rubric; the room your manager must be armed for.
- **Conditional commitment:** "if I demonstrate X and Y, is the packet strong?" — converting vague encouragement into a trackable agreement.
- **Brag doc (rung 7):** running log of impact with evidence; the raw material for the packet.

## Going deeper

- **Kim Scott, *Radical Candor*** — the full framework, including the quadrants (radical candor, ruinous empathy, obnoxious aggression, manipulative insincerity) and how to *solicit* candor, not just give it.
- **Center for Creative Leadership on SBI** — CCL's own materials on the model are short and worth reading in the original rather than via summaries.
- **Will Larson, *Staff Engineer* and the staffeng.com "promo packets" material** — Larson writes concretely about promotion packets and about treating them as documents you maintain continuously, not artifacts you scramble to produce at cycle time.
- **Camille Fournier, *The Manager's Path*** — the early chapters describe the manager/report relationship from the manager's side, including what makes an engineer easy to sponsor.
- **Allen Cohen & David Bradford, *Influence Without Authority*** — the exchange model (influence as currencies traded between parties) generalizes the "frame the ask in the reader's incentives" move you used in every script above.
- Your own company's **leveling guide** — read the primary source. Most engineers argue about folklore versions of a rubric they've never actually read.

## Check yourself

1. Why does "any feedback for me?" almost always produce "no, you're doing great" — and what two changes to the ask fix it?
2. Break "you blindsided the team with that deadline" into a proper SBI statement. What does each component contribute?
3. What are the four phases of the promotion campaign, and which one is most commonly skipped? What does skipping it cost?
4. Your manager says "not yet" to a scope ask. What's the exact follow-up question, and what two things does it buy you?
5. What is ruinous empathy (and whose framework is it), and why is it more dangerous to your career than harsh feedback?

<details><summary>Answers</summary>

1. A vague ask forces the manager to invent, phrase, and risk a criticism on the spot — the socially cheap answer is "you're great." Fixes: (a) ask a *specific* question tied to a recent situation ("what would make my design docs easier to approve?"), and (b) make the first critical answer safe — receive it with clarifying questions and gratitude only, no defense, so honesty stays cheap for them.

2. **Situation:** "In Monday's roadmap review..." **Behavior:** "...the search-rewrite deadline was presented to the VP as committed before the team had heard the date..." **Impact:** "...so two engineers now believe dates are set without them, and I spent Tuesday re-selling a commitment I couldn't explain." Situation makes it concrete and recent; behavior keeps it observable rather than a character judgment ("you blindsided us" accuses motive); impact supplies the reason to change. It ends actionable instead of accusatory.

3. (1) Know the process — read the real rubric, learn cycles and packet mechanics; (2) Name the target — explicitly state level and timeframe to your manager; (3) Agree on the gap — get a written, manager-endorsed gap list; (4) Build the evidence — acquire scope that closes gaps, log it, review quarterly. Phase 3 is the most skipped. Skipping it means you optimize against an imagined rubric, your manager never pre-commits to sponsorship, and at packet time they can honestly say they didn't know you expected this cycle.

4. "What would you need to see for me to be the obvious choice next time?" It buys (a) a concrete feedback session — the rejection turns into an actionable gap list — and (b) a future claim: when the criteria are met, you can point back to the stated bar.

5. Ruinous empathy is Kim Scott's term (Radical Candor) for caring personally while failing to challenge directly — withholding criticism out of kindness. It's more dangerous than harsh feedback because harshness at least transmits the information; ruinous empathy leaves you blind to the exact gap that's blocking your growth, often for years, while everyone around you thinks they're being nice.

</details>

## TL;DR

- The big asks come in order: **feedback → scope → promotion** — each one arms the next.
- You're not asking to be judged favorably; you're **equipping your advocate for rooms you'll never enter**.
- Feedback: specific question + safe first answer + visible loop-closing. Never "any feedback?"
- Kim Scott's **ruinous empathy** is why silence isn't approval — your manager likely *has* criticism they're too kind to volunteer.
- **SBI** (Center for Creative Leadership): situation + observable behavior + concrete impact. Works upward because it never accuses.
- Scope asks = **team problem × your positioning × named tradeoff**, never "I want to grow."
- The promotion is a **multi-quarter campaign**: know the process → name the target → agree the gap → build the evidence.
- The **gap doc** — written, in your manager's words, confirmed by them, reviewed quarterly — is the contract. Skipping it is the #1 failure.
- Convert encouragement into a **conditional commitment**: "if I do X and Y, is the packet strong?"
- "Not yet" + "what would you need to see?" = a feedback session and a future claim, not a rejection.
