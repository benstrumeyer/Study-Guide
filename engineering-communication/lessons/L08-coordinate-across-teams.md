# Rung 8 — Coordinate Across Teams

> **The outcome is entirely in the coordination:** Driving a multi-team effort when you have no command authority is almost pure communication — translate the same reality into each audience's language, make every dependency explicit and owned, and keep the work coordinated through durable written artifacts rather than meetings that live only in people's heads.

**Tier:** Advanced  ·  **Lesson handle:** A cross-team coordination one-pager for a real multi-team effort: the shared goal, each team's owner and dependency, the surfaced risks, and the same status rewritten in three registers — one paragraph each for a leader, an engineer, and a peer team.

---

## Intuition

Picture a symphony conductor. She plays no instrument. She does not write the notes — a composer did that. She does not build the violins or tune the oboes. She cannot force the first-chair cellist to do anything; the cellist is a professional with his own judgment, and if pushed too hard, he will simply find a different orchestra.

What she does is coordinate. She reads the score with every section's part in mind simultaneously. She notices that the brass are about to drown the woodwinds in bar forty-seven and signals for restraint before it happens. She makes sure the oboe knows when to come in after a long rest — not by hovering over the oboist all rehearsal, but by making the cue unmistakable. She keeps everyone playing the same piece in the same key at the same tempo without being the one actually producing any sound.

Now imagine the conductor had no baton, no podium, and the orchestra was spread across three buildings — the strings in one wing, the winds in another, the percussion in a third — each section also playing for a different conductor on Tuesday and Thursday afternoons. The sections have different languages for the same musical concepts. The trombonists care about the key changes; the percussionists care about the time signature; the strings care about the phrasing. And nobody designated her the primary coordinator — she just needs the piece to be performed.

That is cross-team coordination at the staff-engineer level. The outcome is real. The deadline is real. The dependencies are real. And the only tools available are communication: clarity about what you need, from whom, by when; a shared map of who owns what; a living record of what has been decided; and the translation skill to make the same truth legible to each audience without distorting it.

The conductor who fails to translate — who sends the full score to every section and says "figure out your part" — ends up with confusion, silence, or noise. The coordinator who fails to translate sends one undifferentiated status update to every stakeholder and wonders why the VP asks questions that were answered two paragraphs in, while the engineers tune out because there was nothing actionable for them.

---

## What's actually happening

### The same reality, three different concerns

When you are driving a cross-team effort, you typically have at least three distinct audiences: the leaders above you in the hierarchy (one or more), the engineers doing the work (across multiple teams), and the peer teams whose work intersects with yours.

These three audiences are not withholding their attention to be difficult. They are optimizing their attention for what they actually need to act on.

**Leaders** — directors, VPs, product managers with portfolio scope — need to know: are we on track? What is the risk to the timeline or budget? Is there a decision they need to make, or an escalation they need to unblock? They are scanning for signal about whether this effort will succeed or require intervention. They do not need the implementation details. If you bury the risk in paragraph four of a six-paragraph update, they may miss it, not because they are careless but because paragraph four reads like implementation detail.

**Engineers** doing the work need to know: what are we building, and why does it need to be this way? What are the constraints that come from other teams, and when do those constraints change what we can do? Who do they talk to when they hit the seam between their system and the next one? They care about the how and the why at a technical level. Sending them a leadership-register update — "we remain on track toward Q3 delivery" — is like sending them a map scale bar instead of the map.

**Peer teams** need to know: what do you need from us, and by when? What will we need from you? Where do our systems touch, and who agreed on the contract at that seam? They are managing their own roadmaps and their own competing priorities. The thing they need from you is not your whole story — it is the interface specification and the dependency timeline.

The skill of translation is not about dumbing things down for some audiences or inflating things for others. It is about ruthlessly filtering the same true underlying reality down to what each audience actually needs to act or decide. The VP status paragraph and the engineer context doc and the peer-team interface note all describe the same effort. They are not different truths — they are different projections of the same truth onto different planes.

### Why one undifferentiated broadcast fails

There is a tempting shortcut: write one update and send it everywhere. It is faster. It feels thorough. It avoids the awkward question of whether you are saying different things to different people.

But one undifferentiated broadcast fails every audience simultaneously, for different reasons.

Leaders stop reading when they hit a paragraph that looks like implementation detail. They skim to the end looking for an ask or a risk flag and may miss both if they are buried in prose that was written for an engineer. Their mental model of the effort stays stale.

Engineers read the leadership-register language and see no actionable content. "The program is progressing toward key milestones" tells them nothing about which dependency just shifted or who they should talk to about the API contract question they have been sitting on for three days.

Peer teams see a wall of context they did not ask for and cannot easily extract the specific thing they need to know — which is whether the timeline change on your side just moved the deadline on their side.

Each audience tunes out the parts that are not in their language, and if those parts happened to contain the thing they needed, they missed it. The cost is not just the ten minutes of confusion — it is the decision made on stale information, the dependency missed until it was too late, the escalation that could have been a quick redirect three weeks earlier.

### Building shared context before you need it

There is a phase of cross-team coordination that most engineers skip because it feels low-urgency: the work of accumulating shared context during calm times, before the deadline pressure starts.

The engineer who has had a thirty-minute working session with the platform team six weeks before the migration starts knows who to call when a production edge case appears at ten PM. The engineer who never invested that time is, at ten PM, frantically trying to find the Slack handle for someone she has never spoken to, in a channel she is not in, about a system she only partially understands.

Shared context is relationship plus common understanding of each other's systems, constraints, and ways of working. Investing in it looks like: reading the other team's design docs before you need something from them, not just when you need something from them. Introducing yourself before you have an ask. Walking the other team through your system's internals when there is no pressure — so that when the pressure arrives, the explanation is already cached.

This is not about networking as a career-advancement activity. It is about reducing the coordination tax at the moment when the tax is most expensive to pay. A crisis is a terrible time to be building a shared vocabulary from scratch.

Assembling shared context mid-crisis is not impossible, but it is slow and error-prone. You are simultaneously managing the crisis and doing the orientation that should have happened weeks ago. Every round-trip — "wait, what does your system call that?" — costs time you do not have.

### The implicit-dependency failure

The most common failure mode in multi-team coordination is not conflict. Conflict is visible. The most common failure is the implicit dependency: the thing one team assumed the other team would do, never discussed, never written down, discovered at the worst possible moment.

The infrastructure team assumed the application team was handling the database migration script. The application team assumed that was covered by infrastructure. Nobody wrote it down. Neither team considered it a dependency worth surfacing because it felt obvious — to each of them, as someone else's job.

The discovery happens in the final integration week, or in a production incident, or in the release review meeting when someone asks "who owns the migration rollback procedure?" and both teams turn to look at the other.

Implicit dependencies are invisible by definition, which makes surfacing them a deliberate act rather than a natural one. The technique is to ask the uncomfortable question explicitly, in writing, early: "What are we each assuming the other team will handle that we have not actually agreed on?" Then write the answers down, assign ownership to each, and make the document visible to both teams.

It feels slightly over-formal to do this for things that seem obvious. That feeling is the signal, not the deterrent. The things that feel obvious are exactly the things that fall through the seam, because they feel too obvious to mention.

### Ownership and the single-throat-to-choke principle

A workstream without an owner is a workstream that will not get done, or will get done inconsistently, or will surprise you three weeks before the deadline when you discover nobody was minding it.

The single-throat-to-choke principle sounds harsh, and in a blame-culture context it becomes a way to punish people. But the underlying logic is sound: every piece of the effort needs exactly one named human being who knows they are responsible for it. Not a team — a person. Not a committee — a person. The team may do the work, but one person is accountable for whether the work happens and for raising their hand if it is in trouble.

This matters for coordination specifically because accountability lives in people, not in org charts. You can escalate to a person. You can check in with a person. You can ask a person "is this going to be ready?" and get a direct answer or, if not, a direct acknowledgment that they are struggling. You cannot do any of those things with a team as an abstract entity.

When you map the workstreams in a multi-team effort, every row in that map needs a name. If you find yourself writing "Platform Team" or "TBD" in the owner column, you have found a risk. Either no one has accepted ownership, or ownership is so diffuse that accountability is meaningless. Surface that risk immediately. Do not wait for the work to be late to notice that nobody owned it.

### Coordinating through durable artifacts instead of standing meetings

The standing meeting is the default coordination mechanism because it is familiar and it feels like coordination. Everyone is in the room (or on the call) at the same time; things get discussed; people leave feeling aligned.

The problem is that it is expensive, ephemeral, and it does not scale. It is expensive in aggregate person-hours — a one-hour weekly sync with eight people from four teams costs eight hours per week for the life of the effort. It is ephemeral because the alignment from Monday's meeting decays by Wednesday when someone makes a decision outside the meeting, and by the following Monday half of what was discussed needs to be re-explained because the context has moved on. It does not scale because you cannot add a ninth stakeholder without making the meeting worse, and you cannot span time zones without making it miserable.

Durable artifacts — a living status document, a dependency map, a decision log — do the work of coordination without requiring everyone to be in the same place at the same time. They are readable asynchronously. They do not decay between readings; they get updated. They can include anyone who needs to be included without the coordination cost scaling linearly with the number of stakeholders. A newcomer to the effort can reconstruct weeks of history and reasoning without requiring a synchronous onboarding session.

The shift in mental model is from "we coordinate by meeting" to "we coordinate through documents, and we meet only to resolve what documents cannot." A meeting to work through a real ambiguity where synchronous back-and-forth is genuinely faster than async — that meeting is valuable. A standing weekly sync that exists mainly because it was scheduled at the start of the quarter and nobody canceled it — that meeting is coordination debt.

The living status document is the cornerstone artifact. It answers, for any reader at any moment: what are we doing, where are we, what is blocked, and what decisions have been made. It is not a static report — it gets updated before stakeholders ask, not after. It is not a project management tool with dozens of tickets in unknown states — it is a one-to-two page synthesis that someone actually reads.

### Making decisions findable

Coordination at scale has a second failure mode beyond the implicit dependency: the decision made once, held in the heads of the three people who were in the room, invisible to the six people who need to act on it.

The pattern goes like this: in a sync call, four people align on a key architectural choice. The meeting ends. Nobody writes it down. Three weeks later, two engineers on a different team are building something that contradicts that choice, because they were not in the room and never heard about the decision. By the time the contradiction surfaces, work is done that has to be undone.

The solution is simple to describe and requires discipline to execute: decisions get written down, immediately, in a place that is visible to everyone affected. Not in the notes buried at the bottom of a meeting invite that nobody re-reads. Not in a Slack thread that scrolls out of view in two days. In the coordination document, or in a decision log linked from it, in a form that makes the decision, the rationale, and the date findable for someone who was not in the room.

A newcomer who joins the effort three weeks in should be able to read the decision log and reconstruct why the team made the choices it made. This is not bureaucracy for its own sake — it is coordination that compounds over time rather than living in a few heads that may not be available when the question resurfaces.

### The interface as the unit of coordination

When two teams need to build systems that talk to each other, the temptation is to coordinate continuously — daily check-ins, shared planning sessions, interleaved design reviews. This feels thorough but creates coupling that makes both teams slower.

The alternative is to treat the interface between the systems as the unit of coordination, agree on it explicitly and early, and then let the teams move independently behind their respective sides of the contract.

The interface agreement covers: what data crosses the boundary, in what form, under what performance and reliability expectations, with what error behavior. It is a written contract, not a verbal understanding. Once both teams have signed off on it — meaning both teams have read it, raised objections, and explicitly agreed — each team can build toward it without needing constant synchronization.

This is the coordination that scales. You are not coordinating on every implementation detail; you are coordinating on the seam. Changes to the seam require renegotiation. Changes behind the seam — on either side — do not require the other team's involvement. This is the mechanism by which two teams can move fast without stepping on each other.

The failure mode is the seam nobody agreed on. One team has an implicit assumption about what the interface will look like; the other team has a different implicit assumption; neither surfaced it because it seemed too obvious. This is the implicit dependency at the architectural level, and it typically surfaces at integration time, which is the most expensive time to discover a mismatch.

A written interface contract is concrete, not a paragraph of prose gesturing at "the event." For example, two teams agreeing on what crosses a queue boundary might settle on something as specific as:

```typescript
// Contract: Payments team -> Notifications team, topic "payments.completed"
interface PaymentCompletedEvent {
  paymentId: string;
  userId: string;
  amountCents: number;
  currency: "USD" | "EUR" | "GBP";
  completedAt: string; // ISO 8601
}
// Delivery: at-least-once, consumer must dedupe on paymentId.
// Redelivery window on consumer NACK: 24h.
```

Both teams read this, raise objections, and sign off before either builds deep — changing a field name or the delivery guarantee later is a renegotiation, not a silent edit.

---

## The workflow (copy this)

1. **Name the shared goal clearly.** Write one sentence that captures what success looks like for this multi-team effort, in terms both teams would accept. If you cannot write that sentence, the teams are not aligned on the goal yet — and that is the first thing to fix, before anything else.

2. **Map the teams, owners, and dependencies.** For each team involved: who is the named owner on their side, what are they building, and what do they need from the other teams to build it? Draw the dependency arrows explicitly. Every arrow is a potential implicit dependency waiting to be surfaced.

3. **Ask the implicit dependency question out loud.** In a kickoff or early sync, ask: "What is each team assuming the other team will handle that we have not yet explicitly agreed on?" Write the answers down in the coordination document. Assign ownership to each item.

4. **Agree on the interfaces early.** For every seam where two systems will touch, write the interface contract before either team builds deep into their side. Both teams review it and explicitly sign off. Changes to the interface are renegotiated, not assumed.

5. **Write the status in three registers.** Before sending any cross-team status update, ask: who are the audiences, and what do they each actually need? Write the leader paragraph first (risk, timeline, decision needed), then the engineer paragraph (what is happening, what is blocked, what changed), then the peer-team paragraph (what we need from you, what you need from us, what has changed in the dependency timeline).

6. **Keep the coordination document living.** Update it before stakeholders ask questions — not after. If you are updating it in response to someone asking "what is the status?" you are already behind. The document should answer that question preemptively.

7. **Escalate blockers via Rung 7 mechanics.** When a dependency is blocked and the owning team cannot unblock it themselves, escalate early, in writing, framed as a decision needed — not as a complaint. The escalation document names the blocker, the options, the recommendation, and the deadline for the decision.

8. **Review the dependency map on a cadence.** Dependencies shift as the work evolves. Scan the map weekly — or whenever something significant changes — and update ownership and risk flags. A dependency map that is never updated becomes a false sense of security faster than it becomes useful.

---

## Produce the artifact

The coordination one-pager. Keep it under two pages. Update it whenever something materially changes.

```
# [Effort Name] — Cross-Team Coordination

**Last updated:** [date]  **Owner:** [your name]

---

## Shared Goal

[One sentence. What does success look like? Stated in terms both teams would accept.]

---

## Teams, Owners, and Dependencies

| Team | Named Owner | What They're Building | Depends On |
|------|-------------|----------------------|------------|
| [Team A] | [Name] | [Brief description] | [Team B: X by date] |
| [Team B] | [Name] | [Brief description] | [Team A: Y by date] |
| [Team C] | [Name] | [Brief description] | [Team A: Z by date] |

---

## Interface Contracts

| Seam | Contract Owner | Agreed? | Location |
|------|---------------|---------|----------|
| Team A ↔ Team B | [Name] | [Yes / Draft / Pending] | [link] |
| Team B ↔ Team C | [Name] | [Yes / Draft / Pending] | [link] |

---

## Surfaced Risks

| Risk | Owner | Status | Escalation needed? |
|------|-------|--------|-------------------|
| [Description] | [Name] | [Watching / Blocked / Resolved] | [Yes/No] |

---

## Decision Log

| Decision | Date | Who decided | Rationale |
|----------|------|-------------|-----------|
| [What was decided] | [date] | [names] | [why] |

---

## Status — Three Registers

### For leaders
[One paragraph. Risk posture, timeline confidence, any decision or unblock needed from leadership. Lead with where things stand; name any risk clearly; state the ask if there is one.]

### For engineers
[One paragraph. What is happening technically, what is blocked and who owns the blocker, what changed since last update, what engineers on any team need to act on.]

### For peer teams
[One paragraph. What we need from you and by when. What you should expect from us and by when. What has shifted in the dependency timeline that affects your planning.]
```

---

## Pitfalls

**Pitfall 1: The one-size message**
The tell: you write one update and send it to the engineering channel, the leadership Slack, and the peer-team channel without any modifications.
Fix: Write three short paragraphs before sending anything cross-team. One for each audience. They describe the same state of affairs, filtered ruthlessly for what each audience needs to act on. The extra ten minutes of writing saves multiple rounds of follow-up questions and decisions made on misread information.

**Pitfall 2: Under-communicating to the "obvious" audience**
The tell: you update the engineers on your own team regularly but assume the other teams can figure out their part from the overall plan. They are professionals; they will figure it out.
Fix: The "obvious" audience — the one you assume does not need hand-holding — is often the one operating on stale assumptions. Explicit is not condescending; it is the cost of coordinating across a seam where you do not share daily context. Send the peer-team register.

**Pitfall 3: The implicit dependency**
The tell: the phrase "I assumed you were handling that" appears in an integration review, a postmortem, or a 10 PM Slack message from a teammate who just discovered a gap.
Fix: Ask the implicit dependency question explicitly at the start of the effort and at every major milestone: "What is each team assuming the other will cover?" Write every answer down and assign an owner. The things that feel too obvious to mention are the ones that fall through.

**Pitfall 4: The ownerless workstream**
The tell: a row in the dependency map that says "TBD" or "Platform Team" in the owner column. A workstream that, when you check on it, everyone assumed someone else was driving.
Fix: Do not leave the kickoff — or the coordination document — until every workstream has a named human owner who knows they own it. If no one will accept ownership, that is a scope and staffing problem that needs to be escalated now, not discovered late.

**Pitfall 5: The standing-meeting crutch**
The tell: the primary coordination mechanism is a weekly sync that has grown to include everyone who might ever be affected, runs over time, and nobody feels they can leave without missing something important. The coordination document either does not exist or has not been updated since the kickoff.
Fix: Write the coordination document. Make it the authoritative source of truth. Reduce the standing meeting to a brief checkpoint — fifteen minutes, clearly scoped — to handle only what the document cannot resolve. Move decisions out of the meeting and into the document.

**Pitfall 6: Mistaking your own alignment for org alignment**
The tell: you feel clear and confident about the plan, and are surprised when a team you thought was aligned acts on a different understanding. "But we talked about this."
Fix: Alignment is not the feeling of having had a good conversation. Alignment is a written record that other people have read and explicitly acknowledged. "I think we're aligned" is not the same as "here is the doc we agreed on, linked, with sign-offs." Write it down; ask for explicit confirmation, not just nodding in a meeting.

**Pitfall 7: The seam nobody agreed on**
The tell: two teams built toward each other for two months and discovered at integration that their assumptions about the interface were incompatible. The API shape one team built does not match what the other team expected to consume.
Fix: Agree on the interface contract before either team builds deep. Make the contract explicit, written, and signed off by both sides. Treat any change to the interface as a renegotiation that requires both teams' explicit acknowledgment.

---

## Terms used

- **Audience** — The specific set of people a communication is written for, considered in terms of what they need to understand and act on, not just who receives it.

- **Broadcast** — Sending a message to multiple recipients simultaneously, without differentiating content for their different concerns. Effective for announcements with a single universal audience; ineffective when audiences have different information needs.

- **Cadence** — A recurring rhythm for communication or review — weekly status updates, bi-weekly dependency reviews — chosen deliberately rather than by default.

- **Canonical source** — The single authoritative location for a piece of information; the place you update when something changes, so readers know where to look.

- **Coordination** — The work of ensuring multiple independent agents (people, teams) act in a coherent way toward a shared goal, without requiring constant synchronous supervision.

- **Decision log** — A running record of significant decisions made during an effort: what was decided, when, by whom, and why. Makes reasoning visible to latecomers and prevents re-litigation of settled questions.

- **Dependency (explicit vs implicit)** — An explicit dependency is one both teams have named, written down, and assigned an owner. An implicit dependency is one that exists but has not been surfaced — both teams may be unaware of it or may each assume the other is handling it.

- **Durable vs ephemeral** — Durable communications persist and are findable after the moment of sending (documents, decision logs, design docs). Ephemeral communications are consumed in the moment and then effectively gone (Slack messages, verbal conversations, meeting discussions without notes).

- **Escalation** — The act of raising a decision or blocker to a level of authority that can act on it, framed as a decision needed rather than a complaint. Done early, in writing, with options and a recommendation.

- **Force multiplier** — A practice or artifact that makes the same unit of effort produce more output than it would otherwise — because it reaches more people, persists over time, or reduces coordination overhead for future work.

- **Framing** — Presenting information in a structure that makes the key point, the relevant context, and the ask immediately clear to the reader, without requiring them to reconstruct the structure from raw facts.

- **Interface (team interface / contract)** — The explicit agreement between two teams about what crosses the boundary between their systems: data shape, performance expectations, error handling, and ownership of the contract itself.

- **Living document** — A document that is actively maintained as the underlying reality changes, as opposed to a snapshot that was accurate at the time of writing but is allowed to become stale.

- **Owner / ownership** — A named individual (not a team) who is accountable for a workstream, dependency, or decision — meaning they know they are responsible, they track progress, and they raise their hand if something is in trouble.

- **Shared context** — The common understanding two or more people have about each other's systems, constraints, ways of working, and vocabulary. Built in calm times; drawn on heavily during crises.

- **Single-throat-to-choke** — The principle that every workstream or dependency should have exactly one named human owner, so that accountability is clear and escalation is unambiguous. Not about blame — about clarity.

- **Stakeholder** — Anyone whose work is affected by the effort, who has a decision-making role in it, or who needs information about it to plan their own work.

- **Status update** — A communication that tells stakeholders where the effort stands at a point in time: progress, blockers, risks, and any decision needed. Most valuable when written proactively in audience-specific registers, not reactively in response to questions.

- **Translation (up/down/sideways)** — The skill of taking the same underlying facts about an effort and expressing them in the language, at the altitude, and with the focus appropriate to each audience — leaders, engineers, or peer teams — without distorting the underlying truth.

- **Working in the open** — Making work products, decisions, and status visible to affected parties without waiting to be asked, so coordination happens by default rather than requiring people to seek out information.

---

## Going deeper

**Read:** The thinking behind clean team interfaces and explicit contracts is well explored in writings on software architecture as organizational design — the observation that the structure of a system tends to mirror the communication structure of the organization that built it (Conway's Law). Reading about API design as a discipline — what makes a good contract, how to version one, how to communicate breaking changes — will sharpen your thinking about the seam as the unit of coordination.

**Practice:** Take a multi-team effort you are currently part of or recently completed. Draw the dependency map. For every dependency arrow, ask: was this explicit and written, or implicit and assumed? For every workstream, ask: was there a named owner who knew they owned it? The answer will tell you where your current coordination practice has gaps.

**Practice:** The next time you write a cross-team status update, stop before sending it and ask: who are my audiences? Write a separate paragraph for each audience before combining anything. After two or three times, the translation becomes faster — you will start drafting in the audience's register from the beginning.

**Bridge to Rung 9:** The coordination one-pager you built in this lesson is an early form of something more powerful: the durable artifact that outlasts the moment of coordination and becomes leverage for future work. Rung 9 extends this idea. A living status document is useful while the effort is active. The discipline of writing for the reader six months and three reorgs out — someone who was not in any of the rooms, who needs to reconstruct the reasoning from what you left behind — turns documentation from a coordination aid into a force multiplier that compounds over time. The same instinct that made you write the decision log so that a newcomer could get up to speed is the instinct that, at scale, makes you the person who systematically raises the quality of information available to the whole organization. That is what Rung 9 is about.
