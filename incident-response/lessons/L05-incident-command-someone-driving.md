# Incident Command: Someone Is Driving

> **Five brilliant engineers with no structure equals five separate fires**: explicit roles are what transform a swarm of experts into a coordinated response.

**Tier:** Intermediate  ·  **Lesson handle:** A half-page "taking command" script — the words to declare yourself IC, the first three things you establish (who is executing, who is communicating, who is scribing), and two sentences for redirecting a responder chasing an interesting-but-irrelevant thread back toward reducing impact.

---

## Intuition

Picture an emergency room receiving a multi-trauma patient. The room fills with capable, trained people: surgeons, nurses, anesthesiologists, techs. Every single one of them could in theory do something useful. But without structure, here is what actually happens: two nurses reach for the same IV line at once and bump each other's hands. The anesthesiologist starts asking the patient questions the surgeon also just asked. Someone runs to grab imaging before anyone has decided whether imaging is even the next priority. The attending physician, wanting to help, dives into chest compressions and is no longer watching the patient's overall trajectory. The room fills with competent, well-meaning motion that produces heat instead of light.

Now picture the same room with one person standing slightly back from the patient, not touching anything. They are the attending on trauma call and their job is different from everyone else's: they watch the whole patient, direct the team, call the next move, break ties when two people want to do conflicting things, and notice when someone has gone quiet and is stuck. Their hands are not busy. That is not a flaw — it is the design. The attending's value is their unobstructed view of the whole situation, not their technical skill applied to one corner of it.

Incident command works exactly the same way. The Incident Commander is the attending. The ops lead with their hands on the keyboard is the surgeon. The comms lead fielding the frantic messages from stakeholders is the nurse keeping the outside world from walking in. The scribe is the person writing everything down so that when it is over, there is a record that memory alone could never reconstruct.

You do not need years of training to step into the IC role. You need to know what the role is, commit to the discipline of not fixing things yourself, and say the words clearly out loud — or in the channel — so everyone else can orient around you.

---

## What's actually happening

### The problem: expert swarm collapse

When a serious incident fires and everyone skilled rushes in, a predictable set of failure modes appears within minutes. Understanding them makes the rationale for incident command concrete rather than bureaucratic.

**Duplicated leads.** Two people both start executing the obvious mitigation — say, rolling back the last deploy — without knowing the other is doing it. One rollback triggers a database migration rollback. The other rollback triggers a different database migration rollback at the same moment. Now the database is in a state no one planned for, and the incident is worse than it started.

**Conflicting changes.** One engineer disables a feature flag to reduce load. Another engineer, not knowing the flag is off, scales up the service that depends on that flag to handle more traffic. Now you have additional capacity hammering a turned-off code path in an unexpected way. The two changes were individually reasonable. Combined, they are a mess.

**Stalled decisions.** Nobody wants to call a rollback because it will undo three days of work. Everyone is waiting for someone else to make the call. The incident drags on while technically qualified people avoid the decision because the authority to make it is ambiguous. No one is explicitly in charge, so no one feels authorized to act.

**Curiosity-driven debugging.** A genuinely interesting hypothesis about the root cause emerges — something in the distributed tracing that suggests a subtle race condition in the new service mesh configuration. Three of the most skilled engineers chase it for forty minutes. They are learning fascinating things. Users are still down. The mitigations that would have stopped the bleeding (a simple rollback, a flag flip) sit untried because everyone followed the intellectually interesting scent instead of the fastest path to user recovery.

**Loss of shared state.** After twenty minutes, different people in the incident channel have different mental models of what has been tried, what the current state of the system is, and what decision was made and why. Everyone is working from their own private version of reality. Coordination becomes impossible without knowing what the others already know.

All of these failure modes share a common cause: no single person is holding the picture of the whole incident. Incident command solves exactly this.

### The Incident Commander: coordinator, not fixer

The IC's job description is precise enough to memorize: coordinate and decide; do not fix.

What that means in practice:

The IC maintains live state. They know what has been tried, what is currently being tried, what has been ruled out, and what the current impact is. They are the one person in the room (or channel) who is tracking all threads simultaneously, not executing any single thread.

The IC assigns work. When a new hypothesis emerges, the IC decides whether to pursue it, and if so, assigns it to a named person. Work does not start speculatively — it starts when the IC names someone to do it.

The IC prevents duplicated and conflicting effort. Before a change is executed, it is flagged to the IC. The IC is aware of all active changes and can stop two changes from colliding. This is not about control for its own sake; it is about maintaining coherence in a fast-moving, high-stakes environment where collisions are genuinely dangerous.

The IC breaks ties. When two responders disagree about the right mitigation, they are not supposed to debate it to resolution. They brief the IC, the IC makes a call, and that call executes. The goal is a decision that can be wrong but moves quickly, not a decision that is certainly right but arrives after another fifteen minutes of downtime.

The IC keeps focus on impact. When someone goes deep on a fascinating diagnostic thread that is unlikely to shorten the incident, the IC redirects them. Not dismissively — the diagnostic work may genuinely matter — but clearly: "Hold that thread, let's first determine if the rollback closes the user-visible harm." Impact is the north star; everything else is context.

### Why the IC is deliberately not hands-on-keyboard

This is the hardest discipline to maintain, and it is worth understanding deeply rather than just following as a rule.

The moment a person opens a terminal, pulls up a trace, or starts editing a config, their cognitive field narrows. This is not a character flaw — it is how attention works. Focused technical work demands a specific kind of concentration that is incompatible with peripheral awareness. You cannot simultaneously track six parallel threads in a fast-moving channel and hold the syntax of a kubectl patch in your head accurately enough to execute it safely.

The experienced IC who "just helps" with the fix is, without meaning to, abandoning the role that nobody else is filling. The fix might go a little faster for having them on it. But the coordination collapses, the stalled decision goes unbroken, the duplicated change happens, and the overall incident gets longer.

There is a meaningful skill gap here between an intermediate responder and an experienced IC. The intermediate responder has spent their whole career learning to fix things. The IC discipline asks them to resist the very impulse that made them good at their job. It feels wrong in the moment — everyone is suffering and here you are with your hands in your lap. The experienced IC has learned to reframe this: the most high-leverage thing I can do right now is hold the bird's-eye view.

This is also why the best ICs are not necessarily the most technically brilliant people in the room. Technical brilliance is enormously valuable — in the ops lead role. The IC role benefits from a different set of skills: situational awareness, clear communication, comfort with ambiguity, and the ability to make a confident call without complete information.

### The ops lead: the hands that execute

The ops lead (sometimes called the tech lead) is the person who actually does the things. They roll back the deploy. They flip the feature flag. They drain the node. They run the scaling command.

The ops lead works under the IC's coordination — meaning they communicate what they are about to do before doing it, get a nod from the IC (explicit or implicit, depending on urgency), execute the change, and then report back what happened. This creates a single thread of awareness about what is changing in the system at any given moment.

```mermaid
sequenceDiagram
    participant Ops as Ops lead
    participant IC as Incident Commander

    Ops->>IC: proposing rollback of deploy abc123
    IC->>Ops: go ahead
    Ops->>Ops: executes rollback
    Ops->>IC: rollback complete, error rate dropping
    IC->>IC: updates live state
```
*Every change is visible to the coordinating layer before it happens, which is what prevents two responders from colliding on the same lever.*

On large incidents there may be multiple technical specialists working under the ops lead or in parallel tracks coordinated by the IC. The principle is the same: changes are visible to the coordinating layer before they happen.

### The comms lead: owning the outside world

While the IC and ops lead are heads-down on restoring service, there is a parallel universe of people who urgently need information: customers whose workflows are broken, account managers who are getting calls, the engineering director who is about to walk into a board meeting, the support team writing answers to a flood of tickets.

Without a comms lead, these people interrupt the responders. Every "any update?" Slack ping, every manager tapping an engineer on the shoulder, every escalation call that pulls the ops lead away from their terminal — these are tax on the people who are trying to fix the problem. Individually each interruption is small. Cumulatively they degrade performance and introduce errors.

The comms lead is a shield. Their job is to stand between responders and the outside world, provide regular honest updates about impact and progress, and absorb all the "any news?" anxiety before it reaches the fixers. They do not need to know the technical details — they need the IC to give them a status sentence every few minutes that they can broadcast in appropriate form to appropriate audiences.

The comms lead is covered in depth in Rung 6. For now, the important thing is knowing the role exists and naming someone to it as part of taking command.

### The scribe: memory that does not lie

During an active incident, human memory is constructing a plausible narrative rather than recording events. You remember the actions that turned out to matter and forget the ones that did not. You remember the timeline in a way that makes the sequence of decisions seem more sensible than it was. You forget exactly when something happened and fill in a reasonable-sounding time.

The scribe fights this by writing everything down as it happens. Every timestamp. Every change made and by whom. Every hypothesis formed and then discarded. Every decision and the stated reason. Every measurement and its value at the time it was taken.

This record becomes priceless about ninety minutes after the incident is over, when you are trying to reconstruct what actually happened for the postmortem. Without the scribe's log, you will argue about the order of events, miss the gap between "we noticed this" and "we acted on it," and lose the context for decisions that seemed obvious at the time but will be mysterious later.

Scribing is cognitively lighter than the IC or ops lead roles, which makes it a good entry point for someone new to structured incident response. But it requires discipline: write everything, even things that seem obvious, even things that seem embarrassing. The scribe's log is a factual record, not a curated narrative.

Naming the roles out loud is often literally a pinned message in the war room:

```json
{
  "incident_id": "INC-4821",
  "ic": "alex@example.com",
  "ops_lead": "priya@example.com",
  "comms_lead": "alex@example.com",
  "scribe": "jordan@example.com"
}
```

### Role scaling: one person, many hats

The four-role model (IC, ops lead, comms lead, scribe) describes a large, complex incident with enough participants to fill each role with a dedicated person. Smaller incidents — a single service degraded for a subset of users, handled by two engineers — do not need this full structure.

For a small incident with two people, one person takes the IC role and also handles comms (because there may not be much to communicate) while the other is hands-on-keyboard as ops lead. Scribing might be partially automated or just light. The roles still conceptually exist — someone is coordinating, someone is executing — even if the coordination is a casual "I'm going to try the rollback, sound good?" followed by "go for it."

The key question is not "do we have enough people to fill every role" but "is coordination and execution separated, and does one person have the authority to decide." As incidents grow larger, the role boundaries become more important and explicit. As incidents shrink, they can be informal while still preserving the underlying principle.

### Deep principles: why this structure works

**Separation of coordination from execution** is the load-bearing principle. The person tracking the whole incident cannot also be the one deep in a debugger executing changes. These two activities require incompatible cognitive modes. Holding them simultaneously means doing both badly.

**Single-threaded decision-making** is the other. Under clock pressure, a committee is a disaster. Even a committee of highly competent people takes too long, produces compromise decisions when decisive action is needed, and creates ambiguity about whether a decision was actually made. One person holding decision authority — even a person who can be wrong — moves faster and more clearly than a group trying to reach consensus while the incident meter runs.

Neither principle is true in normal engineering life. In normal life, collaborative decision-making is valuable. In normal life, everyone pitches in on whatever needs doing. Incident command borrows a different set of norms from domains that have worked out the same problems under time pressure: emergency medicine, aviation, firefighting, naval operations. In each of those domains, the hard-won lesson is the same: someone has to be driving.

---

## The workflow (copy this)

These are the steps in order, starting from the moment you decide you are taking command.

**Step 1: Declare out loud.**
Post in the incident channel — or say it on the call — clearly and specifically. "I am taking IC. [Name], you are ops lead. [Name], you are on comms. I'll scribe for now / [Name], please scribe." If roles are not yet filled, say so and ask for volunteers: "I need an ops lead — who has context on this service?"

**Step 2: Establish live state.**
Before doing anything else, surface what is known. "What is the current user-visible impact? What has already been tried? What is the system doing right now?" You are assembling the starting picture. You cannot coordinate from an empty map.

**Step 3: Confirm a single comms channel.**
Declare where coordination happens. Everyone types in one channel. Side conversations that produce decisions or changes get reported back. This is how you prevent parallel private threads from diverging the shared picture.

**Step 4: Name the next most impactful action.**
Based on what you know, assign the single highest-impact thing to do next to a named person. "Ops lead: try the rollback first. What is your ETA?" This is not a suggestion — it is an assignment. The ops lead may push back with better information ("rollback won't help here because the database schema migration already ran") and you adjust. The assignment creates a shared next step that everyone can see.

**Step 5: Establish a heartbeat.**
Commit to a regular status check-in interval. For fast-moving incidents: every five to ten minutes. Slower-moving: every fifteen to thirty. At each heartbeat: "What is the current state? What just changed? What are we trying next?" This prevents drift and keeps the whole team synchronized.

**Step 6: Redirect curiosity toward impact.**
When someone chases an interesting diagnostic thread that is unlikely to shorten the incident, redirect them clearly and without judgment. The script: "Hold that thread — we'll want it for the postmortem. Right now, does it change what we'd try to mitigate impact?" If the answer is no, steer them back. If the answer is yes, let them run.

**Step 7: Verbalize changes before they happen.**
Establish the norm explicitly if needed: "Before executing any change in production, flag it in this channel first." This takes five seconds per change and prevents collisions that cost hours.

**Step 8: Declare the end.**
When impact is mitigated, say so clearly. "User-visible impact is resolved. We are moving out of active incident response. Please save the timeline and channel history. We'll schedule the postmortem." This matters because the team needs to decompress and the scribe needs to know the live record is complete.

---

## Produce the artifact

The artifact for this lesson is a taking-command script — something you can post in an incident channel or read on a bridge call within the first two minutes of stepping into the IC role. It is also a roles card you can keep open in a second tab during any serious incident.

```
=== TAKING COMMAND SCRIPT ===

[Post in the incident channel / say on the call]

"I'm taking IC on this incident.

Current roles:
- Ops lead (hands on keyboard): [name / "TBD — need someone with context on X"]
- Comms lead (stakeholders + status): [name / "I'll cover this for now"]
- Scribe (timeline + decisions): [name / "I'll cover this for now"]

First: what is the current user-visible impact, and what has already been tried?

We are coordinating here in [#channel-name / this call]. Flag any changes in production
before executing them. I'll checkpoint every [5 / 10 / 15] minutes.

Objective right now: reduce user impact. We diagnose after we stop the bleeding."

---

=== REDIRECTING A CURIOSITY-DRIVEN THREAD ===

[When a responder is chasing an interesting-but-not-urgent diagnostic]

"That's a good thread — hold it for the postmortem. Does what you're finding change
what we'd do right now to mitigate user impact?"

[If no]: "Let's revisit it in the postmortem. For now, can you [specific task that
reduces impact]?"

[If yes]: "Okay, keep going — what's the next action it suggests?"

---

=== ROLES CARD (keep open during the incident) ===

INCIDENT COMMANDER
- Holds the live picture; assigns work; breaks ties; keeps focus on impact
- Does NOT execute changes hands-on-keyboard
- Redirects curiosity; prevents duplicate/conflicting changes
- Declares incident open and closed

OPS LEAD (tech lead)
- The hands: executes rollbacks, flag flips, failovers, scale changes
- Flags every change to IC before executing
- Reports back what happened after each change

COMMS LEAD
- Owns stakeholders, customers, and status updates
- Shields responders from "any update?" interruptions
- Gets a status sentence from IC every [N] minutes; broadcasts appropriately
- Keeps external messages plain and impact-focused

SCRIBE
- Writes everything: timestamps, changes, decisions, hypotheses, measurements
- Does not editorialize — factual record only
- Preserves the channel history and timeline for postmortem

---

=== IC HEARTBEAT (every [5-15] min) ===

"Status check:
- Current user impact: [what users are experiencing right now]
- Last change: [what was done, when, result]
- Active thread: [what is being tried now]
- Next checkpoint: [time]"
```

---

## Pitfalls

**Pitfall 1: The IC also tries to fix.**
The tell: the IC's name appears in the timeline making configuration changes, or the IC goes quiet in the channel for ten minutes while executing something in a terminal.
Fix: The moment you take IC, close the terminal. If you cannot resist the urge to dive in, hand the IC role to someone else and become ops lead explicitly. The two roles can swap — they just cannot coexist in one person's mind simultaneously.

**Pitfall 2: No clear IC, so decisions stall.**
The tell: the incident channel has ten people typing thoughts, nobody has declared command, and the conversation cycles through the same options without executing any of them. The status is "we're still looking at it."
Fix: Anyone can declare command. You do not need to be the most senior person in the room. You do not need a mandate. You say the words — "I'm taking IC" — and the structure exists. If someone more senior wants it, they will say so and you hand it to them gracefully. The cost of declaring and being corrected is zero. The cost of nobody declaring is measured in minutes of additional downtime.

**Pitfall 3: Committee by consensus under the clock.**
The tell: every proposed mitigation triggers a discussion about whether it is the right one. People share concerns, weigh tradeoffs, ask for opinions. Minutes pass. The discussion is technically high quality. Users are still impacted.
Fix: The IC's job is to cut this short. "I hear the concern. We're trying the rollback. If it doesn't work in ten minutes we'll revisit. Ops lead, go." A wrong decision that can be reverted beats a long discussion. Most mitigations are reversible. Most delays are not.

**Pitfall 4: Curiosity-driven debugging over impact reduction.**
The tell: the most skilled engineers are deep in traces, logs, and metrics chasing a compelling technical mystery. The channel has gone quiet. No changes are being made. Users are still impacted. Nobody is asking "what can we do right now to stop the bleeding."
Fix: The IC surfaces this explicitly. "Pause. What would stop user impact right now, regardless of whether we understand why?" The diagnostic work is not lost — it goes into the postmortem. But curiosity is deferred until the harm is contained.

**Pitfall 5: Two people executing the same change simultaneously.**
The tell: two names appear in the scribe log executing overlapping changes at nearly the same timestamp. Afterward, the system's state is unclear because two different interventions completed in an undefined order and their effects have compounded in an unplanned way.
Fix: The "flag before you execute" norm. This feels like overhead and it is — a five-second cost per change. It prevents a failure mode that takes thirty minutes to untangle. The IC enforces it by asking, at each heartbeat, "anything going on in production right now that isn't in the channel?"

**Pitfall 6: Role confusion between IC and ops lead.**
The tell: the IC says "I'll handle the rollback" and the ops lead, unclear whether they still have the role, also starts the rollback. Or the ops lead makes a significant architectural decision — failover to a secondary region — without flagging it to the IC because they assumed the authority to decide.
Fix: The IC's taking-command script is explicit about who is ops lead and what that means. The boundary is: ops lead decides *how* to execute a given mitigation (which commands, what parameters, what order); IC decides *which* mitigation to attempt and *when*. When in doubt, ops lead calls it out: "About to do X — checking with IC first."

---

## Terms used

- **Incident Commander (IC):** The person who coordinates and decides during an incident, holding the live state, assigning work, breaking ties, and keeping focus on impact; explicitly not the person fixing.

- **Operations lead:** The responder (also called tech lead) who actually performs the hands-on changes — rollbacks, failovers, flag flips, scaling operations — under the IC's coordination.

- **Communications lead:** The role that handles stakeholders, customers, and status updates so responders are not pulled away to answer questions.

- **Scribe:** The role that keeps the running factual timeline of decisions and timestamps during the incident; the raw material for the postmortem.

- **Separation of coordination from execution:** The principle that the person tracking the whole incident cannot also be the one deep in a debugger executing changes — these two activities require incompatible cognitive modes and cannot be held simultaneously without degrading both.

- **Single-threaded decision-making:** Having one clear decision-maker during an incident; a decider who can be wrong beats a slow committee under the clock.

- **Rollback:** Reverting to a previous known-good version as a mitigation, often the fastest way to stop harm from a recent change.

- **Feature flag:** A runtime toggle that can disable a broken feature as a mitigation without a full deploy.

- **Failover:** Shifting traffic to a healthy region or replica to mitigate harm from an unhealthy one.

- **Mitigation:** Any action that reduces or stops user-visible harm now, whether or not the underlying cause is understood.

- **Declaration:** The act of calling an incident at a given severity, which pulls in an incident commander, opens comms, notifies stakeholders, and starts the clock.

- **Impact:** How badly users are harmed by an incident — total failure versus mild slowness — one of the dimensions that determines incident severity and the primary lens for IC decision-making.

- **Root-cause analysis:** The slower work of determining why an incident happened, deliberately deferred until after the harm is mitigated during a live incident.

- **Scribe log / timeline:** The running factual record of timestamps, changes, decisions, and hypotheses captured during an incident; becomes the foundation of the postmortem timeline.

- **War room:** A dedicated channel or call that serves as the single source of truth for an incident — the place where all coordination happens and all changes are flagged.

---

## Going deeper

**Read:**
The classic formalization of incident command structure comes from the Incident Command System (ICS) developed for wildfire management and later adopted across emergency services. The fundamental insight — that large, dynamic, multi-agency emergencies require explicit unified command, clear span of control, and separated coordination from execution — is the same principle incident response in software engineering has independently rediscovered. The conceptual lineage is worth knowing even though the specific structures differ.

For software-specific depth, the SRE Book (Google, freely available online) chapters on incident management describe how teams at large scale have operationalized these roles. The framing is different from this lesson in places but the underlying principles map cleanly.

**Practice:**
The single most effective way to learn IC discipline is a game-day or chaos exercise run specifically with IC roles assigned. The exercise does not need to simulate a real outage — even a tabletop where an IC must coordinate three "responders" working from a fictional incident scenario will surface the instinct to dive in and fix, the pull toward curiosity-driven debugging, and the discomfort of making a call with incomplete information.

If you have never declared yourself IC in a real incident, do it in the next low-stakes incident — a partial degradation, a flaky alert that turns into a small real problem — where the cost of imperfect IC discipline is low and the learning is real.

**Artifact check:**
Your taking-command script should be somewhere you can access in under thirty seconds during a real incident. Not in a wiki you will search for. In a pinned message in the on-call channel, a note on your phone, a bookmark. The value of having the words ready is that you do not have to compose them under stress — you read them and adapt.

**Bridge to Rung 6:**
This lesson established the comms lead as a role without yet defining what they actually do. Rung 6 — Comms and the War Room — covers the mechanics: how to hold a clean separation between the tight technical coordination in the war room and the plain, honest external updates stakeholders need; how to maintain a predictable update cadence with a stated next-update time so the "any news?" messages stop coming; and how to write an external status update that is truthful and impact-focused without being so technical that it is useless or so vague that it breeds distrust. The comms lead is not a PR function — they are a precision communication role under the same time pressure as everyone else. Rung 6 gives them their workflow.
