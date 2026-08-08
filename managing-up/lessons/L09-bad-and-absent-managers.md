# Bad and Absent Managers

> Diagnose which failure mode your manager is in before choosing a play — then supply the structure they can't, use skip-levels without stepping on landmines, build sponsors beyond one person, and recognize when leaving is the correct move.

**Tier:** 9/10 - Hard Mode | **Lesson handle:** `bad-and-absent-managers`

## Intuition

Everything in rungs 1-8 assumed a manager who is at least *present* and *trying*: someone who reads your updates, shows up to 1:1s, and can carry your story into rooms you're not in. This rung is about what happens when that assumption breaks.

Here's the uncomfortable frame that makes the whole lesson click: **your manager is a system dependency, and dependencies fail.** When a database goes down, you don't stand at your desk being angry at the database. You diagnose the failure mode (is it slow? partitioned? corrupted? actively returning wrong answers?), you route around it where you can, you keep a degraded-mode protocol running, and you escalate through legitimate channels. If the outage becomes permanent, you migrate.

Most engineers do the opposite with a failing manager. They collapse every failure mode into one bucket — "my manager sucks" — and then choose from exactly two bad plays: silent resentment (stop sending updates, stop asking, quietly disengage) or a venting session with the skip-level that torches the relationship. Both are the career equivalent of `kill -9` on a process you still depend on.

The discipline of this rung is the same discipline as the rest of the guide, run in hard mode:

- **Diagnose before judging.** Absent, overloaded, misaligned, and genuinely bad are four different conditions with four different treatments. Applying the "bad manager" treatment to an overloaded manager makes things worse.
- **Supply the structure yourself.** The communication contract (rung 3), status updates (rung 4), and options memos (rung 5) don't stop working when the manager stops holding up their end — they become *more* important, because now they're also your evidence trail and your safety net.
- **Diversify.** One manager should never be your single point of failure for context, sponsorship, and career progress. Build the redundancy before you need it.
- **Know the exit condition.** Some situations are not fixable from your seat. Recognizing that early — with evidence, not vibes — is a skill, not a defeat.

The rung's handle says it all: *when the manager is absent, become your own manager — and keep sending the updates anyway.* The second half of that sentence is the part people skip, and it's the part that protects you.

## What's actually happening

### The four failure modes

"Bad manager" is a diagnosis the way "computer broken" is a diagnosis — too coarse to act on. In practice, manager failure clusters into four modes, and the observable symptoms overlap enough that you have to look carefully.

| Failure mode | What it looks like | Root cause | Is it about you? | Prognosis |
|---|---|---|---|---|
| **Absent** | 1:1s cancelled repeatedly, Slack messages unanswered for days, no feedback ever, doesn't know what you're working on | Manager is elsewhere: split across two teams, on a rescue mission, checked out, or halfway out the door | No | Often survivable — you can route around absence |
| **Overloaded** | 1:1s happen but manager is distracted, decisions bottleneck on them, they apologize a lot, everything is "next week" | Too many reports, too many fires, a reorg doubled their scope | No | Usually temporary or fixable — reduce their load from you |
| **Misaligned** | Manager is present and engaged but their priorities contradict yours or the org's; your best work lands with a shrug; they push you toward work that doesn't matter to your goals | They're optimizing for something you can't see, they misread the org, or their incentives genuinely diverge from yours | Partially — the mismatch is between you two | Fixable if the misalignment is informational; hard if it's structural |
| **Genuinely bad** | Takes credit for your work, blames down, punishes bad news, plays favorites, retaliates against pushback, lies to you or about you | Character, fear, or incompetence at the actual job of managing | No — but you'll be told it is | Rarely fixable from below; protect yourself and plan the exit |

Two diagnostic rules keep you honest:

**Rule 1: Distinguish capacity failures from intent failures.** Absent and overloaded are *capacity* failures — the manager would do the job if they could. Misaligned and genuinely bad are *intent/direction* failures — the manager is doing a job, just not the one you need. Capacity failures respond to you reducing the load. Intent failures do not; pouring more effort into a misaligned or bad manager just feeds the problem.

**Rule 2: One incident is weather; a pattern is climate.** Every manager cancels a 1:1 sometimes, drops a ball during a launch, or pushes a priority you disagree with. Diagnose on a 6-8 week window, not a bad Tuesday. And write the incidents down as they happen (factually, dated) — partly because memory is unreliable, and partly because if this ends in an HR conversation or a transfer request, contemporaneous notes are the difference between "credible" and "disgruntled."

### Why the no-surprises rule still binds you

Here's the counterintuitive core of this rung: when your manager stops holding up their end of the communication contract, you keep holding up yours — *especially* the written parts.

Three reasons, in increasing order of importance:

1. **Absence is often intermittent.** The absent manager surfaces at review time, or when their boss asks about your project. If your weekly updates were waiting in their inbox the whole time, you're the reliable one in the story. If you stopped sending them "because nobody reads them," you've handed them a narrative: *communication broke down on both sides.*
2. **Written updates are your decision log.** When nobody is approving your decisions, your updates become the record that you made reasonable calls with the information available, flagged the risks, and gave anyone who cared a chance to object. "I proceeded on X as flagged in my June 3rd update" is an unanswerable defense.
3. **Updates are forwardable.** In a healthy setup, your manager compresses your work upward. When the manager is absent, a crisp, self-contained update is the artifact a skip-level or peer manager can read cold — and it does the compressing for them.

This is the "become your own manager" move made concrete: you take over the functions a manager provides — prioritization, decision-making within a documented boundary, context-gathering, status reporting — and you *document that you're doing it*, so that the org can see the machine still running.

### Forced-choice asks: routing around a bottleneck

An absent or overloaded manager can't process open-ended questions ("what should I prioritize?" dies in their inbox). But almost anyone can process a **forced-choice ask with a default**: a message that requires zero thought to approve and one word to redirect.

The format:

> "I need a decision on X by Thursday. Options: (A) ship behind a flag, (B) delay to next sprint. I recommend A because [one line]. **If I don't hear back by Thursday EOD, I'll proceed with A.**"

This is the rung-5 options memo compressed for a manager with no bandwidth. The default-with-deadline is the load-bearing part: it converts silence from a blocker into an answer, while still giving the manager a genuine veto window. Used honestly — real deadline, reasonable default, documented in writing — it is unimpeachable. Used to sneak decisions past a manager you've given four hours to respond, it's a career-limiting trick. The deadline should be as long as the decision allows.

### Skip-levels: the geography of the landmines

A skip-level (a 1:1 with your manager's manager) is one of the most valuable and most dangerous meetings on your calendar. Valuable, because it's a direct line to context your manager may be failing to pass down, and it's where sponsorship above your manager gets built. Dangerous, because your skip-level and your manager talk to each other constantly, and anything you say lands in that relationship.

The map is simple once you see it. **What belongs in a skip-level:**

- Career interests and long-term direction ("I want to grow toward staff-level scope — what does that look like from where you sit?")
- Org and strategy context ("How is leadership thinking about the platform split?")
- Offering signal upward about the team's work (a demo, a crisp summary of what shipped)
- Questions that are genuinely above your manager's pay grade

**What never belongs there (first):**

- Any complaint about your manager that your manager hasn't already heard from you, directly. This is the landmine. The instant you skip a level with a grievance, three bad things happen at once: the skip-level's first question is "have you told them?" and your answer is no; the skip-level is now obligated to either sit on information about their own report or relay it, and either way you've made *them* the surprise-carrier; and when it gets back to your manager — it gets back — you've violated the no-surprises rule against the one person you most need it with.
- Relitigating decisions your manager already made, hoping for a different answer (this is an appeal, and it reads as one).
- Anything you'd be uncomfortable having repeated verbatim to your manager. Assume it will be.

The exceptions are real but narrow: harassment, discrimination, ethics violations, retaliation, or anything unlawful goes up or to HR directly and immediately — the "tell your manager first" rule protects working relationships, not misconduct.

There's a legitimate escalation path for the *non*-misconduct case too, and it runs through warning, not ambush: you raise the problem with your manager directly (using SBI — Situation-Behavior-Impact, the feedback structure from the Center for Creative Leadership — because it keeps the message factual and non-accusatory), you give it a real window to change, and if nothing changes, you *tell your manager* you're going to raise it upward: "I've flagged this twice and it's still blocking me, so I'm going to ask [skip] for help with it." That sentence transforms the skip-level conversation from betrayal into escalation-by-contract. Your manager may not enjoy it, but they can't call it a surprise.

### Sponsors: eliminating the single point of failure

A manager plays three distinct roles in your career: **context source** (what's going on, what matters), **evaluator** (writes your review), and **sponsor** (spends their credibility advocating for you in rooms you're not in). A failing manager degrades all three — but only the evaluator role is structurally locked to them. Context and sponsorship can and should be diversified *before* the failure, because building relationships during a crisis looks like what it is.

The sponsor network isn't networking-event schmoozing. It's the natural exhaust of visible work (rung 7) aimed deliberately: the adjacent team's manager who saw your design review, the staff engineer you unblocked, the PM who watched you rescue their launch, the skip-level who's seen three crisp demos. These people can't write your review, but when calibration or re-org or internal-transfer time comes, they're the voices that say "oh, them — they're good" in rooms your manager isn't carrying you into. Will Larson's writing on staff-plus careers (StaffEng) treats sponsorship as *the* gating resource for senior promotions; when your direct manager can't or won't provide it, a distributed version is the only substitute.

### When the answer is to leave

Some situations are not fixable from your seat, and recognizing them early is a skill. The signal isn't "my manager is annoying" — it's structural:

- **The genuinely-bad pattern with evidence over months**, especially credit-taking, retaliation for honest bad news, or lying — these are character-level, and character doesn't patch.
- **Your manager has lost the org's confidence** and you're evaluated through their discount. When your manager's stock falls, your team's stock falls with it.
- **The misalignment is structural, not informational** — e.g., your manager is measured on something that genuinely requires burning what you care about, and you've confirmed this isn't a misunderstanding.
- **You've run the plays** — direct feedback, contract-with-warning escalation, skip-level help — and the pattern is unchanged after two honest attempts and a real time window.

"Leave" has a gradient: internal transfer (cheapest — you keep your equity in the org and your sponsor network is exactly what makes it possible), then external move. People-leave-managers-not-companies is a cliché because it's mostly true; the mistake is leaving *first* and diagnosing later, or staying two years past the evidence.

## The workflow (copy this)

When you notice the manager relationship failing, run this sequence. Steps 1-3 are always safe; steps 4-6 branch on diagnosis.

1. **Log for 6-8 weeks.** Keep dated, factual notes of incidents (cancelled 1:1s, unanswered decisions, credit events, contradictory priorities). No adjectives, no interpretations — just what happened. → *verify: you can point at a pattern, not a feeling.*

2. **Diagnose the failure mode.** Run the notes through the decision tree below. Key questions: Is this capacity (absent/overloaded) or intent (misaligned/bad)? Is it about everyone or just me? Is it new (situational) or constant (structural)?

```mermaid
flowchart TD
    A[Manager relationship failing] --> B{Are they engaged<br>when you DO get time?}
    B -- "No — can't get time at all" --> C{Do they respond<br>to forced-choice asks<br>with defaults?}
    C -- "Yes, eventually" --> D[ABSENT / OVERLOADED<br>Capacity failure]
    C -- "No — silence even then" --> E[ABSENT — severe<br>Route around + build sponsors]
    B -- "Yes, but rushed and apologetic" --> D
    B -- "Yes, engaged" --> F{Do their priorities<br>make sense from<br>THEIR incentives?}
    F -- "Yes — we just want different things" --> G[MISALIGNED<br>Negotiate or accept or transfer]
    F -- "No — behavior is credit-taking,<br>blame, retaliation, dishonesty" --> H[GENUINELY BAD<br>Protect yourself, document,<br>plan exit]
    D --> I[Reduce your load on them:<br>self-serve context, decision log,<br>forced-choice asks, keep updates flowing]
    G --> J[Surface the mismatch explicitly<br>with SBI; test if informational<br>or structural]
    H --> K[Everything in writing,<br>sponsors + allies,<br>transfer/exit timeline]
```

**The first fork is capacity vs. intent — because effort fixes capacity failures and feeds intent failures.**

3. **Tighten your written trail regardless of diagnosis.** Weekly progress + risks + asks updates continue, sent even into silence. Every decision you make solo gets a line in a running decision log ("Decided X on [date] because Y; flagged in update, no objection"). This is both good practice and your armor. → *verify: a stranger could reconstruct your last month from your updates alone.*

4. **Run the mode-specific play:**
   - *Absent/overloaded:* switch every ask to forced-choice-with-default; compress your 1:1 agenda to the top 3 items with decisions pre-framed; self-serve context from planning docs, all-hands notes, and peers; explicitly offer load relief ("want me to just run the intern's onboarding and send you a summary?").
   - *Misaligned:* name the mismatch directly and neutrally — "I want to check my model: I've been prioritizing X, but your feedback keeps pointing at Y. What am I missing about what matters right now?" Half the time misalignment dissolves under this question (you were missing context). If it doesn't dissolve, decide: adapt, negotiate scope, or transfer.
   - *Genuinely bad:* stop trying to fix them. Move all substantive communication to writing (or confirm verbal agreements in follow-up messages: "Recapping what we agreed…"). Accelerate sponsor-building. Learn your org's transfer process quietly. Involve HR only for documentable policy violations, and know that HR's client is the company.

5. **Escalate by contract, not ambush.** If the failure is blocking real work: raise it with your manager directly using SBI, give a genuine window, then announce the escalation before making it. → *verify: your manager heard every complaint from you before anyone above them did (misconduct excepted).*

6. **Set an exit tripwire in advance.** Write down, now, what evidence and what date would mean "this is not fixable" — e.g., "if the credit pattern recurs after I've raised it twice, or nothing changes by end of Q3, I start the transfer conversation." Pre-committed tripwires defeat the boiling-frog problem. → *verify: you have a date and a condition written somewhere you'll see them.*

### Dialogue: the announced escalation

The one conversation people most avoid, scripted. Context: Dana's manager Raj has left a security-review signoff blocking her launch for three weeks despite two asks.

> **Dana:** Raj, I want to flag where I am on the payments launch. The security signoff has been pending three weeks — I raised it on the 2nd and the 11th. It's now the only blocker, and we slip the quarter commitment if it's not resolved this week. *(Situation-Behavior-Impact: dated, factual, consequence named.)*
>
> **Raj:** I know, I know. I just haven't had a minute. Next week, I promise.
>
> **Dana:** I get that you're slammed — I'm not asking you to find time you don't have. Here's what I'd like to do instead: I'll ask Priya [skip-level] to either delegate the signoff or deprioritize the launch officially. I wanted you to hear that from me first, not discover it.
>
> **Raj:** …You're going to Priya with this?
>
> **Dana:** With the *blocker*, not with a complaint about you. My message will be: "signoff is stuck, Raj is underwater, can we delegate it or officially move the date." You'll be cc'd. If you'd rather resolve it before Thursday, even better — that's my preferred outcome.

Notice what makes this safe: two documented prior attempts, the escalation framed as unblocking work rather than reporting Raj, the preview before the act, and the cc. Raj may still bristle — but he cannot call it a surprise, and Priya will read it as exactly what it is: a senior engineer keeping a commitment alive.

### Dialogue: the skip-level done right vs. wrong

Same engineer, same skip-level meeting, two versions.

**Wrong:**

> **Priya:** How are things going?
>
> **Dana:** Honestly? Rough. Raj is basically checked out. He cancels half our 1:1s, decisions sit for weeks, the team's frustrated. I don't think he's really doing the job anymore.
>
> **Priya:** *(now holding a live grenade)* …Have you talked to him about this?
>
> **Dana:** What's the point? He'd just get defensive.

Dana just made Priya responsible for information she can't un-know, admitted she skipped the direct conversation, and guaranteed the next Raj-Priya 1:1 is about her.

**Right:**

> **Priya:** How are things going?
>
> **Dana:** Payments launch is on track for the 28th — I can demo the retry flow if you've got five minutes, it's the part I'm proudest of. One thing I'd love your read on: with the platform reorg coming, where do you see the biggest gap a senior engineer could grow into next year? I'm thinking about my next scope.
>
> **Priya:** *(learns Dana ships, communicates crisply, and thinks about the org — and files her under "sponsor-worthy")*

If Raj's absence is truly blocking work, it enters this meeting only via the announced-escalation route above — as a work problem with a proposed fix, previewed to Raj first.

> **Common misconception:** "My manager stopped doing their job, so the managing-up rules are suspended — no point sending updates nobody reads, and going around them is fair game now." Exactly backwards. A failing manager raises the stakes on your discipline: the updates you send into silence are your decision log and your defense; the no-surprises rule is the only thing that keeps a skip-level from detonating; and the moment you match their unprofessionalism, the story becomes "communication broke down" instead of "the record shows I held my end." You don't keep the contract because they deserve it. You keep it because it protects *you*.

## Produce the artifact

Build a **Manager Outage Runbook** for your current (or most recent) manager relationship — one page, private, honest. Even if your manager is great, write it: runbooks are written before outages.

Sections:

1. **Baseline contract.** What cadence/format/escalation thresholds do you currently have with this manager (explicit or implied)? Two lines.
2. **Failure log.** Dated, factual entries for anything from the last 8 weeks that felt like a contract breach. If it's empty, good — you've established the baseline.
3. **Diagnosis.** If there's a pattern: which of the four modes, and what evidence sorts it into capacity vs. intent? One paragraph, adjectives forbidden.
4. **Degraded-mode protocol.** Your three forced-choice asks currently pending or likely soon, each rewritten in options-default-deadline form. Plus: where you would self-serve context if 1:1s vanished tomorrow (name the actual docs, meetings, and people).
5. **Sponsor map.** Three people beyond your manager who could credibly say "they're good" — and for each, the last time they saw evidence. Any entry older than a quarter gets a concrete next touch (demo invite, design-review ask, update cc).
6. **Escalation script.** The SBI opener you'd use with your manager for your most likely grievance, and the one-sentence escalation announcement you'd use if it didn't change.
7. **Tripwire.** The written condition + date that would mean "start the transfer conversation."

Done well, this takes 45 minutes and you'll never regret having it. Update the log monthly; it doubles as brag-doc raw material (rung 7) when things are healthy.

## Pitfalls

- **Diagnosing from one bad month.** A manager mid-reorg or mid-crisis looks identical to a checked-out one for about six weeks. Log first, label later.
- **Applying the "bad manager" treatment to an overloaded one.** Going cold, documenting defensively, and skip-leveling around a manager who's drowning-but-decent poisons a relationship that would have recovered. Capacity failures want *less load from you*, not more distance.
- **Stopping the updates.** "Nobody reads them" is not the point. The written trail is the point.
- **The venting skip-level.** One cathartic session can undo a year of relationship-building in two directions at once. If it hasn't been said to your manager's face, it doesn't go up (misconduct excepted).
- **Forced-choice asks with fake deadlines.** A four-hour veto window on a real decision isn't a default — it's a fait accompli with paperwork. The technique survives only as long as the deadlines are honest.
- **Confusing "misaligned with me" and "bad."** A manager pushing you toward work you find boring may be reading the org correctly while you aren't. Run the "what am I missing?" conversation before the verdict.
- **Building the sponsor network during the crisis.** Reaching out to skip-levels and adjacent managers for the first time while feuding with your manager reads as exactly what it is. Build in peacetime.
- **Staying past the tripwire.** The boiling-frog failure: each individual week is survivable, so two years pass. That's why the tripwire is written down *in advance*, when you're calm.
- **Treating HR as your advocate.** HR manages risk to the company. Sometimes that aligns with you (documentable policy violations), often it doesn't. Go in with evidence and calibrated expectations.

## Terms used

- **Skip-level:** a 1:1 between you and your manager's manager.
- **Forced-choice ask:** a decision request pre-packaged as 2-3 options with a recommendation, a deadline, and a stated default if no response arrives.
- **Decision log:** a dated running record of decisions you made, the rationale, and where they were flagged — a manager function you self-supply during an outage.
- **SBI (Situation-Behavior-Impact):** feedback structure from the Center for Creative Leadership — anchor to a specific situation, describe observable behavior, state its impact. Used here to raise grievances upward without accusation.
- **Sponsor:** someone who spends their own credibility advocating for you in rooms you're not in — distinct from a mentor (advice) or evaluator (writes the review).
- **No-surprises rule:** the rung-3 load-bearing rule — bad news travels by agreed channel before it travels by rumor; here extended to "your manager hears your complaint before their boss does."
- **Capacity vs. intent failure:** whether the manager *can't* do the job (absent/overloaded) or is doing a different job than you need (misaligned/genuinely bad); determines whether reducing their load helps.
- **Tripwire:** a pre-committed condition + date that triggers the exit conversation, set while calm to defeat gradual normalization.

## Going deeper

- **Camille Fournier, *The Manager's Path*** — the chapter on being managed, and the book's manager-side chapters, which are the fastest way to understand what a functioning manager owes you (and thus what's missing).
- **Kim Scott, *Radical Candor*** — the care-personally/challenge-directly frame from rung 8 applies to upward feedback too; her taxonomy (ruinous empathy, obnoxious aggression, manipulative insincerity) is useful for diagnosing *your own* behavior toward a failing manager.
- **Will Larson, *StaffEng* / *An Elegant Puzzle*** — sponsorship as the gating resource for senior careers, and org-level views of why managers end up absent or overloaded.
- **Allan Cohen & David Bradford, *Influence Without Authority*** — the exchange/currencies model; directly applicable to getting what you need from an org when the formal channel (your manager) is down.
- **Andy Grove, *High Output Management*** — the classic statement of what a manager's output is (their team's output); reading it clarifies exactly which functions you're self-supplying during an outage.
- **Mary Abbajay, *Managing Up*** — a full book on adapting to difficult manager styles, including chapters specifically on absentee and incompetent bosses.

## Check yourself

1. Name the four manager failure modes and state, for each, whether it's a capacity failure or an intent failure. Why does that distinction change your play?
2. Your manager hasn't answered a blocking question in a week. Write the forced-choice ask you'd send, including all three required components.
3. What's the one category of content that must never reach a skip-level before your manager has heard it from you — and what are the exceptions?
4. Your manager keeps presenting your work as their own. Walk the escalation sequence you'd run, in order, and name the step most people skip.
5. Why do you keep sending written status updates to a manager who demonstrably doesn't read them? Give at least two reasons.

<details><summary>Answers</summary>

1. **Absent** (capacity), **overloaded** (capacity), **misaligned** (intent/direction), **genuinely bad** (intent). Capacity failures improve when you reduce the load you place on the manager (self-serve context, forced-choice asks, offering to take work); intent failures don't respond to extra effort — misalignment needs an explicit "what am I missing?" negotiation, and genuinely-bad needs self-protection, documentation, and an exit plan. Applying the capacity treatment to an intent failure feeds the problem; applying the intent treatment (distance, defensive documentation) to a capacity failure poisons a recoverable relationship.
2. Must contain: (a) 2-3 concrete options, (b) your recommendation with a one-line reason, (c) a deadline plus a stated default — e.g., "Need a call on the retry-queue approach by Fri EOD. A: reuse the outbox table (my pick — zero new infra, slightly slower). B: new Kafka topic (cleaner, +1 week). If I don't hear by Friday, I'll proceed with A." The default-with-honest-deadline is what converts silence into an answer.
3. Complaints or negative feedback about your manager that they haven't already heard directly from you — including relitigating their decisions. Exceptions: harassment, discrimination, retaliation, ethics/legal violations, which go up or to HR immediately; the manager-first rule protects working relationships, not misconduct.
4. (1) Log dated, factual instances. (2) Raise it directly with the manager using SBI, without accusation ("In the platform review Tuesday, the migration was presented without the team named; the room now credits it elsewhere, which affects my promotion case"). (3) Give a real window and watch for the pattern, not the apology. (4) If unchanged, *announce* the escalation to the manager before making it — the step most people skip — then raise it with the skip-level as a work/career problem with a proposed fix. (5) In parallel: everything in writing, sponsors warm, transfer process understood, tripwire date set.
5. (a) The updates are your decision log — proof you made reasonable, flagged decisions when nobody was approving them; (b) they keep you no-surprises-clean, so when the manager resurfaces (reviews, their boss asking) you're the reliable party in the story; (c) they're forwardable artifacts a skip-level or peer manager can read cold, which does your upward compression for you. You keep the contract because it protects you, not because they've earned it.

</details>

## TL;DR

- "Bad manager" is not a diagnosis. Sort into **absent / overloaded / misaligned / genuinely bad** — the first two are capacity failures (reduce their load), the last two are intent failures (extra effort feeds the problem).
- Log incidents dated and factually for 6-8 weeks before labeling; one bad month of a manager in crisis looks identical to checked-out.
- When the manager goes dark, **become your own manager**: self-serve context, keep a decision log, convert every ask into options + recommendation + deadline + honest default.
- **Keep sending the updates anyway.** Into silence. They are your decision record, your no-surprises compliance, and your forwardable evidence.
- Skip-levels are for career, org context, and demos — never for complaints your manager hasn't heard from you first (misconduct goes straight up or to HR).
- Escalate by contract: SBI to the manager, real window, then *announce* the escalation before making it. No ambushes — even against a manager who ambushes you.
- Build 3+ sponsors beyond your manager in peacetime; one person should never be your single point of failure for context and advocacy.
- Never match a bad manager's unprofessionalism — the written record of you holding your end is your best asset.
- Pre-commit an exit tripwire (condition + date) while calm; internal transfer before external move.
- HR manages company risk, not your grievance — bring documentation, calibrate expectations.
