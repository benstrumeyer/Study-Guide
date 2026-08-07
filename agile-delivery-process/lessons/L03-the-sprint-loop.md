
# L03 — The Sprint Loop: Planning, Standup, Review, Retro

> **A sprint is a heartbeat, not a deadline**: four ceremonies pump work through the team and pump feedback back — skip or corrupt one beat and the whole rhythm degrades.

**Tier:** Novice  ·  **Lesson handle:** A one-page iteration playbook: sprint goal + work pulled, three blocker-style standup check-ins, what you would demo at review, and a retro ending in exactly one or two concrete changes.

---

## Intuition

Picture the human heart. It has four chambers, and they fire in a fixed sequence. Atria fill, ventricles contract, blood flows out, blood flows back. The job of the heart is not to pump blood "when it feels ready." It pumps on a cadence — approximately once per second for a lifetime — because the value of a heartbeat comes from its regularity as much as from any individual beat.

A sprint is the same structure. It has four chambers — planning, standup, review, retrospective — and they fire in sequence on a fixed cadence. Work flows in at planning, moves through the system during the week, flows out (as working software) at review, and feedback about the process itself flows back at retro. Then the cycle starts over.

The analogy goes deeper. If one chamber of the heart fires incorrectly — say the atria skip a beat — the whole system is disrupted, not just that one moment. The same is true of the sprint loop. Teams that have no real sprint goal treat planning as a grocery list. Teams that turn standup into a status report lose their blocker-clearance mechanism. Teams that have nothing runnable to demo at review learn nothing from stakeholders. Teams that run retros with no follow-through generate cynicism, not improvement. Each corrupted ceremony damages the whole.

What makes the heartbeat metaphor useful is that it captures why the timebox matters. A heartbeat that "runs until it's done pumping" is a medical emergency. A ceremony that "runs until the topic is exhausted" is a scheduling emergency. The timebox is not an arbitrary productivity hack — it is the thing that makes the rhythm a rhythm at all.

By the end of this lesson you will be able to run all four ceremonies with their intentions clear, recognize their signature failure modes by feel, and produce a one-page playbook that documents a sprint's intent, its daily check-ins, its demo commitment, and its retro output — a single artifact that makes the heartbeat legible to anyone who picks it up.

---

## What's actually happening

### The sprint as a unit of learning

A sprint is not primarily a unit of delivery, though delivery happens inside it. It is primarily a unit of learning. Every sprint answers two questions:

1. Can we build a coherent increment of the product, given what we know today about scope, complexity, and our own capacity?
2. Is what we are building actually valuable to stakeholders?

The first question is answered by the planning and standup rhythm. The second is answered by the review. The retrospective answers a third question that teams often forget to ask: is the way we are working producing the results we want, or are we burning energy in friction?

These three questions nest. You cannot improve the way you work (question three) if you do not regularly produce something real to show (question two). You cannot produce something real to show if your commitments are disconnected from your actual capacity (question one). The four ceremonies are, in this sense, not arbitrary Scrum rituals — they are the minimum set of feedback loops for a team doing uncertain knowledge work.

---

### Ceremony 1: Sprint Planning

Sprint planning is a negotiation. The product owner brings a priority-ordered backlog of refined stories. The team brings its honest estimate of capacity. The output is a sprint goal — a one-sentence statement of what the sprint is for — and a sprint backlog — the specific set of stories the team believes it can complete to their definition of done within the timebox.

#### What "refined" means here

Planning only works if the stories at the top of the backlog are actually ready — meaning the team understands what done looks like, the work has been discussed enough that there are no obvious open questions, and stories have been sized at least roughly. Refinement (sometimes called grooming) is the upstream activity that makes planning fast. Without it, planning becomes a discovery session, which blows the timebox and produces low-confidence commitments.

This is why the workflow in this lesson starts with "refine ahead of planning." Planning should feel like confirming a flight you already booked, not like buying a ticket at the gate.

#### The sprint goal: the most underused practice in the loop

The sprint goal is a single sentence that explains why this sprint exists — what business or user outcome it advances. "Complete all stories in the backlog" is not a sprint goal. "Enable a user to complete checkout without a registered account" is a sprint goal. The distinction matters enormously in practice. With a real goal, the team can make mid-sprint decisions: if a story turns out harder than expected, they can ask "does this story serve the goal?" and sometimes drop or scope it rather than blowing the sprint. Without a goal, every story is equally load-bearing and nothing can be negotiated.

#### The skill is honesty about capacity

The central discipline of sprint planning is not decomposing stories or estimating points — it is being honest about how much work the team can actually complete. This is harder than it sounds because most teams operate under a social pressure to say yes, to look capable, to fill the sprint to the brim to demonstrate commitment. The result is overcommitment: a pile of half-done work at sprint end that counts as zero in a strict definition of done, a review with nothing to show, and a team that is demoralized because they "didn't finish."

The fix is not working harder. It is pulling less. A team that consistently delivers on a modest commitment builds trust and velocity data far faster than a team that consistently overreaches. Underpromise and overdeliver is a cliche precisely because it is true, and most teams get it backwards under pressure.

Overcommitment is the signature failure mode of sprint planning. You will know it is happening when: every sprint ends with two or three stories "almost done"; the team starts negotiating the definition of done at sprint end to count things as finished; stakeholders begin discounting sprint commitments because they know not everything will land. These are all symptoms of the same root cause: the plan did not match reality.

---

### Ceremony 2: The Daily Standup

The daily standup is a fifteen-minute, standing, timeboxed team synchronization. The canonical format has each person answer three questions: What did I complete since last standup? What will I complete before next standup? What is blocking me or the team?

The third question is the one that matters most, and the first two exist mainly to give it context.

#### What it is actually for

The standup is a blocker-clearance mechanism, not a status report. The distinction is subtle but critical. A status report flows upward — its audience is management, its purpose is accountability, and the natural response is evaluation ("good job" / "why did that take so long?"). A blocker clearance flows laterally — its audience is teammates, its purpose is removing friction, and the natural response is "I can help with that after we're done here."

When the standup becomes a status report, several things happen simultaneously. Developers start reporting to a manager or Scrum Master instead of talking to each other. The team stops listening when it is not their turn. Blockers go unreported because surfacing them feels like admitting failure. The meeting gets longer because people instinctively fill space when being evaluated. None of the actual coordination that standups are supposed to produce occurs.

The tell for a corrupted standup is directional: if everyone is making eye contact with one person (the manager) rather than with each other, you are watching a status report, not a standup.

#### Blockers should not wait for standup

One important nuance: the standup is not the only time blockers should surface. It is a forcing function that ensures every blocker is visible at least once a day, but a blocker that arises at 9 AM on a Tuesday should be surfaced immediately, not held until Wednesday's standup. Teams that treat the standup as their only blocker channel develop a 24-hour latency in clearing friction. The healthy pattern is: raise blockers the moment they appear (in chat, in person, immediately), and use standup to verify that every blocker that emerged since last time has been assigned to someone to clear.

```mermaid
flowchart TD
    A[Blocker appears] --> B{Standup happening right now?}
    B -- Yes --> C[Raise it in standup]
    B -- No --> D[Raise it immediately: chat / in person]
    C --> E[Owner assigned to clear it]
    D --> E
    E --> F[Next standup verifies:\nevery blocker has an owner]
```

**Blockers get raised the moment they appear; standup only verifies every one of them has an owner, it doesn't originate the clearing.**

#### The timebox is not optional

Fifteen minutes for a team of eight is less than two minutes per person. This forces concision. Topics that need deeper discussion ("let's figure out the architecture of this API together") should be "parked" — noted, assigned a time and subset of people — and explicitly taken offline. The discipline of parking keeps the standup from expanding into a design session.

---

### Ceremony 3: The Sprint Review (Demo)

The sprint review is the team showing real, working software to stakeholders and getting their reactions. It is the moment when the outside world — product owners, users, customers, executives — encounters what the team built and tells the team whether it is the right thing.

#### "Real working software" is load-bearing

Every word in that phrase matters. "Real" means it runs on something close to production infrastructure, not on a developer's local machine with mocked data and special flags. "Working" means it does what it is supposed to do, end to end, without narrated hand-waving over incomplete sections. "Software" means you are demonstrating the product, not a slide deck about the product.

The reason this matters is that feedback quality is entirely dependent on what you are asking people to react to. A slide deck produces slide-deck feedback: vague approval, minor wording suggestions, things that are easy to evaluate in the abstract. A running product produces product feedback: "wait, why does clicking this button take me back to the home page?" or "this flow assumes I remember my account number — most of our users don't." That kind of feedback is actionable. It changes what you build next. A demo from slides never produces it.

#### The failure mode: nothing real to show

The most common review failure mode is having no working software to demonstrate. This almost always traces to how stories were sliced. If a two-week sprint was spent building database schemas, API endpoints, and UI scaffolding as three separate tracks that converge into a complete feature only in week three, then weeks one and two have reviews with nothing to show. This is the horizontal slicing trap — organizing work by technical layer rather than by user-visible behavior. The fix is covered in depth in rung 5 (vertical slicing), but the pattern is worth flagging here: if your review has nothing runnable, look at how your stories are structured, not at how hard your team worked.

#### Who attends and what they do

The review is not a demo for the team. It is a demo for stakeholders — product owners, customers, subject-matter experts, anyone whose input shapes the direction of the product. Their job is not to applaud. Their job is to react honestly, ask questions, and help update the backlog. A review where stakeholders say "looks great, keep going" every time is almost certainly not producing real feedback. A review where someone says "actually, I just realized that's not how our users think about this" is doing its job.

---

### Ceremony 4: The Retrospective

The retrospective turns the lens on the team's own process. Where the review asks "did we build the right thing?", the retro asks "did we work in the right way?"

A basic retro structure: team members reflect on what went well, what was difficult or frustrating, and what they would do differently. The facilitator guides the team to patterns, not complaints. The output is one or two concrete, assigned, time-bounded action items — not a list of twelve vague observations.

#### "One or two" is not an arbitrary constraint

Teams often want to record every observation. This feels productive. It is actually a trap. A list of twelve retro action items will result in zero follow-through. Attention and energy are finite. Trying to improve twelve things at once means improving nothing. Choosing one or two forces the team to prioritize: which process problem, if fixed, would have the highest impact on the next sprint?

The one or two items should be concrete and assigned. "Improve communication" is not an action item. "Before closing any ticket, the engineer adds a comment with the deploy step taken" is an action item. The difference is that the second one is verifiable — at next retro, you can check whether it happened.

#### The failure mode: venting theater

A retro that produces no follow-through is not a retro. It is a venting session. The danger is not just wasted time — it is that repeated venting with no change actively destroys trust in the process. Engineers learn that raising problems in the retro accomplishes nothing, and they stop raising them. The team's ability to self-correct atrophies. By the time a serious problem surfaces in an escalation or a resignation, it has been present (and voiced in retros) for months.

The single most important thing a retro facilitator can do is open the next retro by reading last retro's action items and asking: did these happen? If they did not happen, why not? That ten-second moment of accountability is what distinguishes a healthy retro from theater.

#### The retrospective improves the machine

A useful way to think about the retro's role in the loop is that planning, standup, and review all operate on the work. Only the retro operates on the system that produces the work. You can execute the other three ceremonies perfectly and still be working in a fundamentally inefficient way — poor tooling, dysfunctional dependencies, unclear ownership, a planning process that takes four hours when it should take ninety minutes. The retro is the only ceremony with a mandate to look at those things and change them.

---

### The timebox principle

Every ceremony has a timebox. The timebox is not a soft guideline — it is the constraint that makes ceremonies reliably schedulable and protects focus time for the rest of the day.

The discipline is: when time is up, the ceremony ends. If you did not finish, you either made a decision with the information you had, or you schedule a separate smaller meeting to resolve the open item. You do not keep going.

This sounds obvious. It is violated constantly. The way it gets violated is through gradual expansion — a planning meeting that "just needs fifteen more minutes" every time, a retro that runs long because the team is finally talking about something important. Each expansion feels locally justified. The cumulative effect is that ceremonies eat unpredictable chunks of the calendar, focus time becomes unreliable, and developers start dreading ceremony days because they cannot predict when they will regain their flow.

The fix is to treat the timebox as a hard constraint and get better at deciding under time pressure. That is itself a skill worth developing. The timebox forces prioritization — you learn to identify what the meeting must accomplish versus what would be nice to resolve.

Common timeboxes (these are guidelines, not laws — calibrate to team size and sprint length):

- Sprint planning: two to four hours for a two-week sprint; roughly proportional to sprint length
- Daily standup: fifteen minutes
- Sprint review: one to two hours for a two-week sprint
- Retrospective: ninety minutes to two hours

---

### How the four ceremonies connect

The four ceremonies are not independent rituals that happen to share a calendar. They form a closed feedback loop:

**Planning** sets intent. It answers: what are we trying to accomplish this sprint, and do we have a realistic plan to accomplish it?

**Standup** steers daily. It answers: are we still on track toward the sprint goal, and is anything blocking that trajectory?

**Review** gets external feedback. It answers: is what we built actually valuable and right, from the perspective of people who will use it?

**Retro** improves the machine. It answers: is the way we are working producing good outcomes, and what would we change about it?

Notice that each operates on a different timescale and a different subject. Planning is forward-looking about the sprint. Standup is present-looking about today. Review is outward-looking at the product. Retro is inward-looking at the process. Together they cover all four orientations. Remove any one of them and you lose a dimension of feedback entirely.

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Standup: sprint begins — intent set
    Standup --> Standup: daily — steers toward goal
    Standup --> Review: sprint ends
    Review --> Retro: external feedback gathered
    Retro --> Planning: next sprint — machine improved
```

**Each ceremony answers a different question on a different timescale; drop one and the loop loses a whole dimension of feedback.**

---

### A note on sync versus async

Each ceremony has a mode question: should this be synchronous (everyone in a room or video call at the same time) or asynchronous (written updates, comments, recorded walkthroughs)?

The short answer is that synchronous is appropriate when you need real-time negotiation — planning (where you are trading commitments) and review (where you want genuine stakeholder reactions). Asynchronous often works for standup (a written post in a channel can surface blockers as efficiently as a call, with better documentation). Retro sits somewhere in the middle — the discussion benefits from synchrony, but the input-gathering phase can be async.

This question deserves its own treatment, and it gets one in rung 8 (Designing the Ceremony Set: Async vs Sync). For now, the principle to carry forward is: synchronous time is expensive; use it for decisions that require live negotiation, and protect the rest.

---

## The workflow (copy this)

Follow this sequence every sprint. Each step has a verification condition.

**Step 1 — Refine ahead of planning**
Before the sprint begins, run a backlog refinement session (or ongoing rolling refinement). Verify: the top several stories in the backlog have clear acceptance criteria, the team has discussed them enough to have no obvious open questions, and they are sized.

**Step 2 — Sprint planning: pull to a goal and a capacity**
Open planning with a sprint goal proposed by the product owner. Discuss whether it is the right goal. Then pull stories from the top of the refined backlog until the team's capacity estimate is filled — and stop there, even if it feels conservative. Verify: you have a one-sentence sprint goal and a sprint backlog the team genuinely believes it can complete.

**Step 3 — Daily: blocker sweeps, not status reports**
Each working day, run a fifteen-minute standup. Each person says what they completed, what they plan to complete, and — most importantly — whether anything is blocking them or the team. Blockers get assigned to someone for clearance today. Verify: every blocker surfaced in the standup has an owner and an expected resolution time before the next standup.

**Step 4 — Raise blockers immediately, not just at standup**
When a blocker emerges between standups, surface it in chat or to the relevant person immediately. Do not hold it for tomorrow's standup. Verify: the team has a shared norm for how to raise a blocker in real time.

**Step 5 — Demo working slices at review**
At sprint end, demo only what is actually done to your definition of done — runnable, end to end, on real infrastructure. Do not narrate slides about features that are not working yet. Gather stakeholder reactions and update the backlog accordingly. Verify: at least one piece of working software ran in front of at least one stakeholder, and their feedback produced at least one backlog change.

**Step 6 — Retro: commit to one or two concrete changes**
Run the retrospective. Gather what went well and what was difficult. Identify patterns. Choose one or two action items that are specific, assigned, and verifiable at next retro. End the retro only when those items are written down with an owner. Verify: you can read the action items aloud and everyone agrees they are specific enough to check at next retro.

**Step 7 — Verify last retro's changes landed**
Open the next retro by reading last sprint's action items and asking whether each one happened. If it did not, treat that as the first retro topic. Verify: the team has a norm of holding itself accountable to its own commitments.

---

## Produce the artifact

The one-page iteration playbook captures the sprint's intent, its daily check-ins, its demo commitment, and its retro output on a single page. Fill it in at the corresponding ceremony; use it as a reference and accountability document through the sprint.

```
SPRINT PLAYBOOK — Sprint [number] · [start date] → [end date]
═══════════════════════════════════════════════════════════════

SPRINT GOAL
[One sentence: what outcome or user capability does this sprint advance?]
e.g. "A shopper can complete checkout without creating an account."

WORK PULLED (stories committed)
  □ [Story title / ID]
  □ [Story title / ID]
  □ [Story title / ID]
  □ [Story title / ID]
  □ [Story title / ID]
  Capacity note: [brief honest note on why this is the right amount]

──────────────────────────────────────────────────────────────
STANDUP LOG (one row per check-in; focus on blockers)

  Date       | Who raised it           | Blocker / update        | Owner / resolved by
  -----------|-------------------------|-------------------------|--------------------
  [date]     | [name]                  | [blocker description]   | [name] by [date]
  [date]     | [name]                  | No blockers             | —
  [date]     | [name]                  | [blocker description]   | [name] by [date]

  (Add rows for each standup. Three rows here are a placeholder — fill all of them.)

──────────────────────────────────────────────────────────────
DEMO COMMITMENT (sprint review)

  What we will demo (must be runnable, end to end):
    1. [Feature or flow — describe in user terms]
    2. [Feature or flow — describe in user terms]

  What we explicitly will NOT demo (not done-done):
    - [anything in progress but not shippable]

  Stakeholder feedback captured:
    - [reaction / question / backlog change that resulted]

──────────────────────────────────────────────────────────────
RETROSPECTIVE

  Went well:
    - [observation]
    - [observation]

  Was difficult:
    - [observation]
    - [observation]

  ACTION ITEMS (maximum two; must be specific and assigned):
    1. [What exactly will happen] — owner: [name] — verify at next retro by: [how]
    2. [What exactly will happen] — owner: [name] — verify at next retro by: [how]

──────────────────────────────────────────────────────────────
LAST RETRO ACTIONS — DID THEY LAND?

  Action from last sprint: [description]  →  [ ] Yes  [ ] No  [ ] Partial
  Notes: [what happened, and what (if anything) to carry forward]
```

---

## Pitfalls

**Pitfall 1: Overcommitment at planning**
The tell: by day six of a ten-day sprint, the team has eight open stories, four of them "in progress," and no one thinks they will complete more than half. The backlog grows at the end of every sprint with "spill-over" items that are perpetually 80% done.
Fix: At the next planning session, cut the backlog pull by 20-30% relative to what your instinct says. Track what you actually complete. Within two or three sprints you will have real data on your throughput, and you will be able to plan to a realistic capacity. The short-term discomfort of pulling less is worth the long-term reliability gain.

**Pitfall 2: Standup as status theater**
The tell: the Scrum Master or manager is the focal point; developers report to them rather than to each other; blockers are mentioned glancingly rather than surfaced as requests for help; the meeting consistently runs over fifteen minutes because people pad their updates.
Fix: Reframe who the standup is for. The team is talking to the team. The manager (if present) is an observer. Try physically rearranging the group so no one is at the "head" of the room. Enforce the timebox. After a week of this, the dynamic usually shifts.

**Pitfall 3: Nothing runnable at review**
The tell: the team demos mockups, slides, or a local build with special flags that would not work in production. Or the team announces that the feature "is mostly done" and skips the demo. Or the product owner cancels the review because "there's nothing to show."
Fix: If you have nothing to demo, hold the review anyway and use the time to discuss why. Almost always the answer is horizontal slicing — work organized by technical layer rather than by user-visible behavior. This is a story-structure problem, not a work-ethic problem. It is addressed directly in rung 5.

**Pitfall 4: Retro with no follow-through**
The tell: the same complaints appear in the retro two, three, four sprints in a row. The team generates a long list of observations but the list never shrinks. When you ask which action items from last retro were completed, there is an awkward silence.
Fix: Make the opening of every retro a reading of last retro's action items. Treat uncompleted actions as the first agenda topic, not as something to quietly drop. This small habit creates accountability without blame and makes the retro's product feel real rather than ceremonial.

**Pitfall 5: Meetings that run until "done"**
The tell: planning takes four hours because no one is willing to commit to a goal until every question is resolved. Retro runs 90 minutes over because "we're finally having an important conversation." Standup turns into a design session.
Fix: Enforce the timebox even when it is uncomfortable. If a topic is important enough to continue, schedule a separate focused meeting with the right subset of people. The timebox is not the enemy of good decisions — it forces good decisions under realistic constraints.

**Pitfall 6: Blockers held until standup**
The tell: a developer is stuck for four hours waiting for an answer, and when asked why they didn't reach out, they say "I was going to mention it at standup tomorrow." A blocker that surfaces at 2 PM on Wednesday waits until 9 AM Thursday to get an owner.
Fix: Establish a team norm that blockers are raised the moment they appear — in the team chat, by tapping someone on the shoulder, by posting in a shared channel. Standup verifies that all blockers have owners. It does not originate the clearing process.

---

## Terms used

- **Sprint**: a fixed-length timebox (commonly one or two weeks) during which a team works toward a sprint goal and produces a potentially shippable increment.
- **Sprint planning**: the opening ceremony of a sprint in which the team sets a sprint goal and pulls a believable amount of refined work from the product backlog into the sprint backlog.
- **Sprint goal**: a single sentence describing what the sprint is intended to accomplish, in terms of user or business value; it allows mid-sprint scope negotiation.
- **Sprint backlog**: the set of stories the team has committed to completing during the sprint.
- **Backlog refinement (grooming)**: the upstream activity of reviewing, clarifying, and sizing stories so that they are ready to enter planning without ambiguity.
- **Capacity**: the amount of work a team can actually complete in a sprint, accounting for holidays, interruptions, part-time availability, and realistic throughput based on past performance.
- **Overcommitment**: pulling more work into a sprint than the team can realistically complete, producing a pile of partially-done work at sprint end.
- **Daily standup**: a fifteen-minute timeboxed daily synchronization ceremony in which team members surface blockers and coordinate toward the sprint goal.
- **Blocker**: anything that prevents a team member or the team from making progress on a story — a missing dependency, an unanswered question, a technical obstacle, a waiting handoff.
- **Sprint review**: the ceremony at sprint end in which the team demonstrates real, working software to stakeholders and collects feedback that informs the next sprint.
- **Demo**: the act of running working software in front of stakeholders as part of the sprint review.
- **Retrospective**: the ceremony at sprint end in which the team inspects its own process, identifies what helped and hurt, and commits to one or two concrete improvements.
- **Action item**: a specific, assigned, verifiable task that emerges from a retrospective; the mechanism by which the retro produces real change.
- **Timebox**: a fixed-duration constraint on a meeting or activity; the meeting ends when the time expires, not when the topic is exhausted.
- **Cadence**: the regular, predictable rhythm of a recurring ceremony or event.
- **Working software**: software that runs end to end on real (or near-real) infrastructure and can be demonstrated without narration over incomplete sections.
- **Increment**: the sum of all work completed to the definition of done during a sprint; what the team has to show at review.
- **Ceremony**: a structured, timeboxed meeting that serves a specific purpose in the iteration loop; the four main ceremonies are planning, standup, review, and retrospective.
- **Inspect and adapt**: the empirical process control principle of regularly examining real results and adjusting based on what you find.
- **Vertical slice**: a story organized by user-visible behavior end to end (relevant here as the precondition for having something to demo at review; covered fully in rung 5).
- **Horizontal slice**: a story organized by technical layer (database, API, UI) rather than by user behavior; typically cannot be demonstrated at review because no layer alone produces user-visible value.
- **Definition of Done**: the team's shared quality gate defining what "complete" means for any story; introduced formally in rung 4.

---

## Going deeper

**Read:**
- The Scrum Guide (free at scrumguides.org) is short and worth reading once to understand what the ceremonies are supposed to be, even if you later modify them.
- Esther Derby and Diana Larsen's *Agile Retrospectives* is the definitive reference on facilitating retros that produce real change rather than venting.
- Any writing by Jeff Patton on user story mapping and the review ceremony will sharpen your instinct for what makes a demo valuable.

**Practice:**
- Run a personal sprint: pick a personal project, set a one-week timebox, define a goal, hold a solo "review" at the end where you evaluate what you actually built versus what you planned. The overcommitment failure mode will be visible within the first sprint.
- In your next team standup, count how many times blockers are surfaced versus how many times the meeting produces only status updates. Note the ratio. A healthy standup is blocker-heavy.
- At your next retro, read last retro's action items first. Notice what that changes about the room's energy.

**Bridge to Rung 4 — Definition of Ready and Definition of Done:**
This lesson treated "refined" and "done" as terms without pinning their exact content. Rung 4 makes both precise. The Definition of Ready is the team's shared gate for what a story must have before it enters planning — so that planning does not collapse into a discovery session. The Definition of Done is the shared gate for what a story must have before it counts as complete — so that review does not demo half-finished work and retro does not spend its time arguing over whether something is "really" done. These two quality gates are what give the sprint loop its structural integrity. Without them, both planning and review are built on sand.
