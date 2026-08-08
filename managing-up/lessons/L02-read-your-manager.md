# Read Your Manager

> Learn to see your manager as a person under pressure — with incentives, fears, and a communication style you can map — and write every upward message for the reader two levels above you.

**Tier:** 2/10 - Know Your Reader | **Lesson handle:** `read-your-manager`

## Intuition

In Rung 1 you accepted the reframe: your manager is an amplifier, and amplifiers need clean input. But "clean" is not an absolute property. Clean *for whom*? A perfectly clear message to one manager is noise to another. Before you can send good signal up, you have to know your receiver.

Think of the best technical writing you've ever done. You didn't just dump facts — you modeled the reader. What do they already know? What are they afraid of? What decision are they trying to make? Managing up starts with exactly the same move, applied to a specific human: your manager.

Here's the part most engineers never internalize: your manager is not a free agent evaluating your work in a vacuum. They are a middle node in a pressure system. Someone above them is asking them questions every week, and their competence is judged largely by how well they can answer those questions. When you understand *what questions your manager is being asked*, everything they do — the sudden priority shifts, the "quick status?" pings at 4:55pm, the weird insistence on a date for something that obviously can't be dated yet — stops looking like dysfunction and starts looking like physics.

And there's a second, quieter fact: almost nothing you tell your manager stays with your manager. Your update becomes a line in their update. Your risk becomes a bullet in their slide. Your explanation gets compressed, paraphrased, and forwarded — usually without you in the room to correct the paraphrase. So the real audience for your writing was never just your manager. It was always your manager's manager, reading a compressed copy.

That's the handle for this rung: **every message you send up gets forwarded — write for the reader two levels above you.**

## What's actually happening

### Your manager lives inside three forces

To read your manager, separate three things people usually blur together:

1. **Incentives — what they are measured on.** Managers are typically evaluated on: shipping what they committed to, keeping their team staffed and not quitting, staying within budget/headcount, and having no ugly surprises reach their boss. Notice what's *not* prominently on that list: the elegance of your code, the cleverness of your architecture, how hard you personally worked. Those matter only insofar as they move the measured things. When your manager seems weirdly indifferent to a technical triumph and weirdly excited about a boring milestone, they are not philistines — they're responding to their scoreboard, not yours.

2. **Pressures — what their boss is asking for this quarter.** Incentives are stable; pressures rotate. This quarter it might be a launch date, a cost-cutting mandate, an incident-reduction push after a bad outage, or a reorg they're trying to survive. Pressures explain the *timing* of your manager's behavior. If your manager suddenly cares intensely about something they ignored last month, the most likely explanation is that someone above them started asking about it. You can often infer the current pressure just by noticing which of your updates get immediate replies and which sit unread.

3. **Fears — what keeps them defensive.** Nearly every manager shares a core set: being **surprised** (learning about a problem from their boss instead of from their team), **looking uninformed** (being asked a question about their own team and not knowing the answer), and **missing a commitment** they made upward. These fears are rational — each of those events directly damages the manager's own standing. A huge fraction of "annoying manager behavior" is fear-management: the status pings, the pre-meeting prep requests, the "just keep me in the loop" refrains. If you proactively neutralize the fears, most of the annoying behavior evaporates, because it was never about controlling you — it was about not being caught flat-footed.

The practical consequence: **the most valuable thing you can hand your manager is not finished work — it's the ability to answer their boss's questions confidently.** Finished work is table stakes. Confident answers are what they actually spend all day trying to manufacture.

### The org chart is a pressure map

Most engineers read an org chart as a hierarchy of authority: who can tell whom what to do. Read it instead as a **pressure map**: every downward edge is a channel through which questions, deadlines, and anxieties flow down, and through which compressed summaries flow up.

When you know that your director is on the hook for a cross-team commitment, you can predict that your manager will soon care about your piece of it — before your manager even says so. When you know a peer team's manager reports to the same director, you can predict that a conflict with that team will get resolved at the director level, which tells you how to frame your side of it (in terms the director cares about, not in terms of who wrote worse code).

You don't need political espionage to build this map. You need to pay attention to information that is already public: who presents at all-hands, what the quarterly goals say, which projects get named by leadership, what your manager mentions their boss asked about. Engineers filter this out as "corporate noise." It's not noise. It's the weather report for the pressure system you live inside.

### Information compresses as it moves up

Here is the mechanical fact that justifies the whole rung. Watch what happens to your work as it travels upward:

```mermaid
sequenceDiagram
    participant You as You (engineer)
    participant M as Your manager
    participant D as Director
    participant VP as VP

    You->>M: 2 pages: migration details, root cause, edge cases, revised plan
    Note over M: Compresses to fit their update
    M->>D: 3 bullets: "Migration slipped 1 wk - root cause found - new date Jun 12"
    Note over D: Compresses again for the exec review
    D->>VP: 1 line: "Data migration: at risk, recovering, lands mid-June"
    VP-->>D: "Is mid-June solid?"
    D-->>M: "Is mid-June solid?"
    M-->>You: "Hey — is June 12 SOLID solid?"
```

**Every level strips detail and keeps only the claim — so the claim you write is the only part of your message guaranteed to survive.**

Three consequences follow directly:

- **Your nuance will not survive, so put the truth in the headline.** If your headline says "on track" and paragraph four says "unless the vendor API stays broken," the version that reaches the VP says "on track," full stop. When the vendor API stays broken, the VP experiences a surprise — and surprise flows back down the chain as blame. The fix is not more nuance; it's an honest headline: "At risk: vendor API dependency, mitigation in progress, confidence medium."
- **Ambiguity compounds.** A slightly vague phrase from you ("mostly done") becomes a confident claim two levels up ("done"). You are responsible for the compressed version, because you could have written a phrase that compresses safely ("code complete, not yet load-tested — load test is the remaining risk").
- **Write the forwardable sentence yourself.** The kindest thing you can do for your manager is include, in your update, the exact one-liner they can paste into *their* update. If you write it, it's accurate. If they write it under time pressure at 6pm, it's a coin flip.

This is what "write for the reader two levels above you" means in practice. Not "write vague executive fluff" — write so that after two rounds of lossy compression, what remains is still true.

### The calendar and the style tell you how to deliver

Two cheap diagnostics tell you most of what you need about *how* to package information for your specific manager.

**The calendar.** If your manager's calendar is visible (it usually is), it's a live map of their pressures and their capacity. Back-to-back meetings from 9 to 5 means: they read messages in 90-second gaps, on their phone, between contexts. Long written arguments will be skimmed or deferred. A recurring Thursday meeting called "Q3 commitments review" tells you exactly when they need ammunition from you — send your status Wednesday, not Friday. A calendar suddenly full of 1:1s with names from another org is a reorg tell. You're not stalking; you're doing the same environmental awareness you'd apply to any system you depend on.

**Reader vs. listener.** Peter Drucker, in his essay "Managing Oneself" (Harvard Business Review, 1999), made the durable observation that people split into **readers** (who process information best in writing, and want the document *before* the meeting) and **listeners** (who process by talking, and won't really absorb your doc until you've walked them through it). Drucker's point was blunt: it's your job to know which one your boss is and to deliver accordingly — not to resent that they don't consume information the way you produce it.

You diagnose this empirically in about two weeks:

| Signal | Reader manager | Listener manager |
|---|---|---|
| You send a detailed doc | Replies with inline comments before you meet | "Looks good — walk me through it?" |
| In meetings | Wants the doc sent ahead; annoyed by cold walkthroughs | Thinks out loud; decisions happen in the room |
| Best way to land a risk | Crisp written flag with headline + detail below | Grab 10 minutes and *say* it, then confirm in writing |
| Slack behavior | Reads long messages fully, responds precisely | Responds to the first two lines, misses the rest |
| Your adaptation | Invest in written form; meetings just confirm | Lead with conversation; the doc is the receipt |

There's a second axis: **detail vs. summary appetite.** Some managers (often ex-engineers, recently promoted) want mechanism — they relax when they hear root causes and design specifics. Others (often managing larger scopes, or non-technical) want state — "is it on track, what could break it, what do you need." Giving a summary-appetite manager deep detail reads as *not knowing what matters*. Giving a detail-appetite manager only summaries reads as *hiding something*. Same information, opposite failure, purely a packaging error.

The disciplined move — and the one engineers resist — is Drucker's: **adapt to their style instead of grading it.** "My manager should read my design docs properly" may be righteous, but the manager who absorbs your input is the one who can amplify you, and you don't get to pick their input format.

### A worked scenario: same fact, two readings

**Setting:** Priya (engineer) discovered Thursday that the payments migration will slip about a week because a partner sandbox environment is flaky. Her manager, Sam, has a Monday sync with his director, Elena, who committed the migration date to the VP as part of a quarterly goal.

**Take 1 — Priya hasn't done this rung:**

> **Priya (Friday 5:52pm, Slack):** hey, heads up, the partner sandbox has been really unstable, lots of 503s, I've been fighting it all week. might affect timing a bit but I'm trying some workarounds. anyway have a good weekend!
>
> **Sam (Monday 8:40am, before the director sync, calling her):** Priya — "might affect timing a bit"? Elena's asking me right now if the migration date holds. Does it hold or not? What's the new date? What have you tried? Is this a partner problem or our problem? I'm walking in there in twenty minutes.
>
> **Priya:** Uh — probably a week? I'd have to check a couple things...
>
> **Sam:** *"Probably a week, have to check"* is what I have to say to Elena? Okay. Okay. Send me whatever you have in the next fifteen minutes.

Priya told the truth. She even told it early-ish. But she packaged it as raw feeling ("been fighting it," "a bit") instead of as forwardable claims, on Friday evening (dead zone), in Slack (Sam's worst channel for anything that needs to survive a weekend), with no revised date and no ask. Sam is now *more* anxious about the migration than the facts warrant — and about Priya.

**Take 2 — Priya has done this rung.** She knows: Sam is a reader; Monday 9am is his director sync; Elena committed this date upward; Sam's core fear is being asked a question he can't answer.

> **Priya (Friday 3:30pm, email, subject: "Payments migration: at risk — new date Jun 19, plan inside"):**
>
> **Bottom line:** Migration slips ~1 week, from Jun 12 to **Jun 19**. Cause is external (partner sandbox instability), mitigation is underway, confidence in Jun 19 is high.
>
> - **What happened:** Partner sandbox returning 503s ~30% of requests since Tuesday; blocks our final verification runs. Partner acknowledged the issue Thursday, fix ETA Monday.
> - **What I've done:** Filed ticket with partner (escalated via our TAM), built a replay harness so we can complete 80% of verification against recorded traffic while we wait.
> - **New plan:** Verification completes Jun 16-17 even if the sandbox fix slips a few days; cutover Jun 19.
> - **Ask:** None right now. If the partner fix slips past Wednesday, I'll flag it and we may want you to escalate through their account manager.
> - **For your Monday sync, if useful:** "Migration moves Jun 12 → Jun 19 due to a partner-side sandbox outage; mitigation in place; no help needed yet."
>
> **Sam (Friday 4:15pm):** This is perfect. Using your line verbatim Monday. Thanks for the early flag.
>
> **Sam, in Monday's sync — Elena:** "Payments migration still on the 12th?"
> **Sam:** "Moving to the 19th — partner-side sandbox outage, not us. Priya already built a workaround that de-risks the new date, and we have an escalation path if the partner slips again. No action needed from you yet."
> **Elena:** "Great — that's exactly the level of detail I needed. Flag me if the escalation path activates."

Identical underlying facts. In Take 1, the slip made Priya look shaky and Sam look uninformed. In Take 2, the *same slip* made both of them look on top of it — because Priya delivered forwardable claims, timed to the pressure rhythm, in Sam's preferred channel, with the two-levels-up sentence pre-written. Note that nothing here is spin: Take 2 is actually *more* honest than Take 1, because its headline states the slip plainly instead of hiding it behind "a bit."

> **Common misconception:** "Reading my manager's incentives and fears is manipulative office politics." It's the opposite. Manipulation is exploiting someone's fears; this is *relieving* them. You're doing audience analysis — the same empathy you'd apply to API consumers or doc readers — aimed at the person whose job is to represent your work in rooms you're not in. The manipulative version of this lesson would teach you to tell your manager what they want to hear. This lesson teaches you to tell them the truth in the form they can actually use.

## The workflow (copy this)

A one-time mapping exercise (~1 hour), then a lightweight ongoing loop.

**Phase 1 — Build the profile (once, then maintained):**

1. **List their incentives.** Write down, concretely: what is my manager measured on? (Committed deliverables, team health/retention, budget, absence of surprises.) If you genuinely don't know, that's a 1:1 question — see step 5. → *verify: you can name the 2-3 things that would make this a bad year for your manager.*
2. **Identify this quarter's pressures.** From quarterly goals, all-hands content, and what your manager keeps bringing up: what is their boss asking them about right now? → *verify: you can predict which of your projects gets mentioned in their update, and check your prediction next cycle.*
3. **Name the fears you can neutralize.** Default trio: surprises, looking uninformed, missing commitments. Note any manager-specific ones you've observed (e.g., burned before by a silent-failure project). → *verify: for each fear, you can name one habit of yours that either feeds it or starves it.*
4. **Diagnose their style on two axes.** Reader vs. listener (Drucker): send one substantive doc ahead of a meeting and watch what happens. Detail vs. summary: give one update each way and watch which gets engagement vs. glazing. Check their calendar for rhythm: when is their upward sync? When are their dead zones? → *verify: you can state "my manager is a [reader/listener] with [detail/summary] appetite whose upward sync is [day/time]" and point to the evidence.*
5. **Ask the direct questions.** Much of this map you can simply request. In a 1:1: *"What are you on the hook for this quarter? What does your boss ask you about most? What format do you want updates in? What kinds of things do you want to hear about immediately vs. batched?"* Managers almost never get asked this, and almost always answer gladly. → *verify: you asked, and wrote the answers into your profile.*

**Phase 2 — The forwarding discipline (every upward message):**

6. **Before sending anything up, run the two-levels test:** *If only my first sentence survives, is it true? If my manager pastes one line from this into their update, which line — and did I write it for them?* Restructure until the headline is honest and the forwardable sentence exists. → *verify: your last three updates each contain a one-liner your manager could forward verbatim.*
7. **Match channel and timing to the map.** Substantive news lands in their preferred format, *before* their upward sync, never into a dead zone with a fuzzy claim attached. → *verify: your risk flags arrive at least one business day before your manager's reporting moment, not after it.*
8. **Update the map quarterly and on every reorg.** Pressures rotate; a new boss above your manager changes everything. → *verify: after any reorg or quarter boundary, you've re-asked step 5's questions.*

## Produce the artifact

Create a private note — **`manager-profile.md`** — that you maintain like living documentation. Never share it; its value is that it's brutally practical. Template:

```markdown
# Manager profile: <name>          (updated: <date>)

## Scoreboard (incentives)
- Measured on: <committed deliverables / team retention / budget / ...>
- A bad year for them looks like: <...>

## This quarter's pressures
- Their boss is asking about: <...>
- Evidence: <what they keep raising, what gets instant replies>
- Their upward sync: <e.g., Mondays 9am with Elena>
  → my updates land by: <e.g., Friday noon>

## Fears I can neutralize
- Surprises → my counter-habit: <flag slips same-day with revised plan>
- Looking uninformed → my counter-habit: <forwardable one-liner in every update>
- <manager-specific fear> → <counter-habit>

## Style
- Reader / Listener: <which + evidence>
- Detail / Summary appetite: <which + evidence>
- Best channel for hard news: <...>   Dead zones: <e.g., Fri PM>

## Two-levels-up reader
- Skip-level: <name>. Cares about: <...>
- The compression test: my headlines must survive → <their> slide.

## Open questions to ask next 1:1
- <...>
```

Fill in every section using Phase 1 of the workflow. Where you're guessing, mark it `(guess)` and convert guesses to evidence over the next two weeks. Done well, this artifact makes Rungs 3-6 almost mechanical: the communication contract (Rung 3) is negotiated *from* this profile, and status updates (Rung 4) are formatted *for* this reader.

## Pitfalls

- **Psychoanalyzing instead of observing.** You don't need to know your manager's soul. You need five observable facts: scoreboard, current pressure, sync rhythm, reader/listener, detail/summary. Stick to what behavior shows you.
- **Building the map and then resenting it.** "I shouldn't *have* to summarize / pre-write their bullet / avoid Friday evenings." Per Drucker: adapting to the boss's style is your job, not a concession. The energy spent resenting the reader is energy not spent being read.
- **Confusing empathy with compliance.** Understanding why your manager wants a date yesterday doesn't mean inventing a fake date. The map tells you how to *package* the truth ("confidence-banded estimate now, firm date Thursday"), never to replace it.
- **Writing executive fluff and calling it compression-safe.** "Making great progress, some challenges remain" survives forwarding perfectly — and says nothing. The two-levels test demands a headline that is both survivable *and* falsifiable: dates, states, named risks.
- **Treating the profile as static.** The manager who wanted detail as a new team lead wants summaries after their scope triples. Quarterly pressures rotate by definition. A stale map is worse than none, because you'll trust it.
- **Sharing or flaunting the profile.** "I know you're afraid of being surprised, so..." lands as creepy even when accurate. The map shapes your behavior silently; it never appears in dialogue.
- **Modeling only one level up.** If your headline is true for your manager but misleadable one level higher ("mostly done"), you've failed the actual test. The compressed copy is the one that gets you a reputation.

## Terms used

- **Incentives / pressures / fears** — the three-force model of a manager: stable scoreboard, rotating quarterly demands from above, and the standing anxieties (surprise, looking uninformed, missed commitments) that drive most day-to-day behavior.
- **Pressure map** — reading the org chart as channels of downward questions and upward compressed summaries, rather than as a chain of command.
- **Information compression** — the lossy summarization applied at each level as reports travel upward; only headlines and claims reliably survive.
- **Two-levels test** — pre-send check: is the first sentence still true after two rounds of compression, and does the message contain the forwardable one-liner?
- **Forwardable sentence** — the one-line, verbatim-pasteable claim you write so your manager doesn't have to compress you under time pressure.
- **Reader vs. listener** — Peter Drucker's distinction ("Managing Oneself," HBR, 1999) between people who absorb information through documents vs. through conversation; you deliver in your boss's mode, not yours.
- **Detail vs. summary appetite** — the second style axis: whether a manager relaxes when given mechanism or when given state.
- **Dead zone** — a time/channel where substantive information reliably fails to land (Friday 5pm Slack being the canonical example).

## Going deeper

- Peter Drucker, **"Managing Oneself"** (Harvard Business Review, 1999) — source of the reader/listener distinction and the blunt claim that adapting to your boss's working style is your responsibility.
- John Gabarro & John Kotter, **"Managing Your Boss"** (Harvard Business Review, 1980) — the classic article on the boss relationship as mutual dependence; its checklist (understand their goals, pressures, strengths, blind spots, preferred style) is essentially this rung in 1980s prose.
- Andrew Grove, **High Output Management** (1983) — a manager's-eye view of reporting, meetings, and information flow; reading it shows you what your updates look like from the receiving end.
- Julie Zhuo, **The Making of a Manager** (2019) — modern first-person account of a new manager's actual fears and pressures; useful for calibrating the three-force model against a real interior monologue.
- Rung 3 of this guide turns today's profile into an explicit **communication contract**; Rung 4 applies it to the status update format.

## Check yourself

1. What are the three forces acting on your manager, and which of them rotates quarterly?
2. Why does the "two levels above you" rule exist — what mechanically happens to your message after you send it, and what does that imply about your headline?
3. Your manager replies "looks good — walk me through it?" to every doc you send, and decisions only ever happen out loud in meetings. What is this manager per Drucker's distinction, and how should you deliver your next risk flag?
4. In the Priya/Sam scenario, name three specific packaging changes (not fact changes) between Take 1 and Take 2 that changed the outcome.
5. Why is a manager's "annoying" 4:55pm status ping usually evidence of fear rather than distrust — and what habit of yours makes it stop?

<details><summary>Answers</summary>

1. **Incentives** (what they're measured on — stable: commitments, team health, budget, no surprises), **pressures** (what their boss is asking about — rotates quarterly), and **fears** (surprise, looking uninformed, missing commitments — standing anxieties). Pressures are the rotating one.
2. Each level compresses your message, stripping detail and keeping only the claim; after two hops, only your headline survives. Therefore the headline must be independently true and falsifiable — nuance buried in paragraph four will not travel, so the truth must live in sentence one, and you should pre-write the forwardable one-liner.
3. A **listener** (Drucker, "Managing Oneself"). Deliver the risk flag verbally first — grab ten minutes and say it, let them process by talking — then confirm in writing afterward as the durable receipt. Sending only a document guarantees it won't be absorbed until spoken.
4. Any three of: honest headline stating the slip and new date up front (vs. "might affect timing a bit"); delivered before Sam's Monday upward sync rather than into the Friday-evening dead zone; email (Sam's reader channel) instead of casual Slack; included cause, mitigation, and revised plan rather than raw struggle; pre-wrote the exact forwardable sentence for Sam's sync; explicit ask/no-ask statement.
5. Because someone above them may ask about your project at any moment, and not knowing the answer damages *them* — the ping is them pre-loading an answer, not auditing you. Consistent proactive updates that arrive before their anxiety does (formalized in Rungs 3-4) remove the trigger, and the pings stop.

</details>

## TL;DR

- Your manager is a node in a pressure system: stable **incentives**, rotating **pressures** from their boss, and standing **fears** (surprise, looking uninformed, missed commitments).
- The most valuable thing you send up isn't finished work — it's the ability to answer their boss's questions confidently.
- Read the org chart as a **pressure map**: questions flow down, compressed summaries flow up.
- Information **compresses at every level**; only your headline survives — so the headline must be true on its own.
- Write the **forwardable sentence** yourself; if your manager compresses you at 6pm under deadline, accuracy is a coin flip.
- Diagnose style empirically: **reader vs. listener** (Drucker, "Managing Oneself," HBR 1999) and **detail vs. summary** appetite; deliver in their mode, not yours.
- Their **calendar** tells you when they report upward — land your updates one business day before that sync, never in dead zones.
- Ask the map questions directly in a 1:1 ("what are you on the hook for this quarter? how do you want updates?") — managers answer gladly.
- Maintain a private **manager-profile.md**; refresh it quarterly and on every reorg.
- This is audience analysis, not politics: you relieve their fears with truth in usable form — never spin.
