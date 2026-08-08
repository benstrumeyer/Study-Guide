# The Triage Loop: Acknowledge, Assess, Act

> **The pager fires and untrained responders do one of two things:** they freeze in place, unsure who owns this, or they dive headfirst into the scariest graph and start guessing — and both paths make the incident worse.

**Tier:** Beginner  ·  **Lesson handle:** A one-page "first five minutes" checklist in acknowledge/assess/act shape, with the four assess questions, the exact status sentence you'd post for a plausible incident, and the one condition under which escalating is your correct first action.

---

## Intuition

Picture a lifeguard on duty at a crowded public pool. A bystander on the far side shouts that someone might be in trouble. What does a trained lifeguard do?

They do not sprint blindly into the water. They do not stand paralyzed, wondering if the shout was real. They do not start asking the bystander a twenty-question interview about the drowning victim's swimming history.

They do three things in fast sequence:

1. They **signal** — they blow a short blast on the whistle to alert their colleagues that they have seen something and are handling it. The other lifeguards stop scanning that zone and stop about to run over; one person owns it.
2. They **scan** — they spend three to five seconds actually looking at the person in the water. Are they struggling or just playing? Where are they? Are they moving toward the surface or sinking? How far out?
3. They **act** — they enter the water, or they grab the reaching pole, or they call for the boat. But only one thing, chosen based on what the scan told them.

Notice what did not happen. The lifeguard did not dive in and start wrestling someone who turned out to be fine. The lifeguard did not hold a team meeting while the person sank. The lifeguard did not try to determine how the swimmer ended up in distress before deciding whether to help.

That three-beat sequence — signal, scan, act — is exactly what the triage loop gives you when your pager fires. The terminology changes slightly: it becomes **acknowledge, assess, act**. But the shape is identical, the purpose is identical, and the failure modes you are defending against are identical. Untrained people either freeze (no signal, nobody knows) or thrash (diving before scanning).

This loop is not the full incident response. It is the first five minutes, the thing that runs before you understand anything. Its job is to convert chaos into shared state fast enough that the right people can begin the real work.

---

## What's actually happening

### Why the loop exists at all

When an alert fires, the system that fired it does not know whether a human has seen it. Most on-call systems will auto-escalate — page the secondary, then the manager, then the VP — if no acknowledgment arrives within a window. That is a good safety net, but it means that silence from you reads the same as no-one-home.

Meanwhile your teammates in the incident channel are also seeing the alert. In the absence of any signal from you, each of them is running a silent, parallel calculation: "Someone else probably has this, but what if they don't? Should I jump in? I don't want to duplicate effort." That calculation takes time, and the answer everyone independently lands on is "probably someone else has it" — until enough time passes that it becomes obvious no one does.

This is the **everyone-assumes-someone-else** disaster. It is not a failure of caring or competence. It is a structural failure caused by missing information. The acknowledge step exists entirely to eliminate that structural failure by injecting the one piece of information that resolves everyone's calculation: a named human has this.

### Acknowledge: one sentence that does real work

Acknowledging is not just clicking a button in your paging tool (though you should do that too, to silence auto-escalation). It is posting a visible, attributable message in whatever channel the incident will live in. The form is simple:

> "I've got eyes on this. Assessing now."

That sentence does three things simultaneously. It stops the everyone-assumes-someone-else spiral. It tells the system to halt its escalation timer. And it starts the clock — the team now knows when human eyes first hit the problem, which will matter later when you reconstruct the timeline.

The cost of acknowledging is about ten seconds. The cost of not acknowledging is a second responder jumping in on their own thread, two people doing the same work, no one coordinating, and a manager paging in ten minutes asking what is going on.

```mermaid
sequenceDiagram
    participant Alert as Alerting system
    participant Resp as Responder
    participant Chan as Incident channel

    Alert->>Resp: page fires
    Resp->>Alert: acknowledge
    Alert->>Alert: halt auto-escalation timer
    Resp->>Chan: "I've got eyes on this. Assessing now."
    Note over Chan: everyone-assumes-someone-else spiral resolved
```
*Acknowledging is two separate actions — silencing the tool's escalation and posting attributable state to the team — and both matter.*

A paging tool's acknowledgment is itself a small, structured update, not just a click:

```json
{
  "incident": {
    "id": "PT4KHLK",
    "status": "acknowledged",
    "acknowledged_by": "responder@example.com",
    "acknowledged_at": "2026-08-07T14:53:00Z"
  }
}
```

### Assess: the four questions

After you acknowledge, you have a very short window — call it sixty to ninety seconds — to answer four questions before you are expected to either act or update. These are not arbitrary questions. They are the minimum information set for a reasonable first action.

**Question one: Is this real?**

Alerts are not perfectly calibrated. Some fire on noise — a momentary latency spike that self-healed before the page landed, a scheduled job that caused a metric blip, a synthetic monitor that lost its heartbeat in a transient way. Before you do anything else, you want a quick gut-check: is there actual user-visible harm happening right now, or is this a flaky alert?

The fastest check is usually your error rate and latency dashboards for the affected service, filtered to the last five minutes. If everything looks green and recovering, you are probably looking at a flaky alert — note it, clear the page, and file it as a noise event for later tuning. If something is genuinely red and trending badly, proceed.

**Question two: What is the user-visible impact?**

The answer to this question is the heart of everything that follows. Incidents are defined by harm to users, not by internal system states. A database replica falling behind on replication is not necessarily an incident. Users being unable to complete purchases is. Your job in this question is to translate the technical alert into a user experience statement.

"Checkout is erroring for an unknown fraction of users" is a user-visible impact statement. "The payment service is throwing 5xx at an elevated rate" is a technical observation. You need the first form to communicate, to size severity, and to decide whether you need to escalate.

**Question three: How widespread is it?**

This is the **blast radius** question. Is this affecting one user, ten users, a particular geographic region, a specific product tier, all users? Blast radius is one of the primary inputs to severity, which in turn determines how many people you pull in, whether you open a formal incident, and how fast you need to move.

Blast radius is often genuinely unknown in the first five minutes, and that is fine — "unknown but potentially broad" is itself a data point that biases you toward escalating and declaring high. The mistake is to assume narrow scope when you have not checked.

**Question four: Is it getting worse, holding, or recovering?**

This is the **trend** question, and it is more urgent than most beginners expect. A small problem that is actively worsening — error rate climbing from two percent to five percent to twelve percent over three minutes — can outrank a large problem that is stable at an elevated level. Trend tells you whether you have time to be careful or whether you need to act in the next thirty seconds.

The fastest way to assess trend is to look at a time-series graph going back fifteen minutes with a short resolution. Is the metric still climbing? Has it plateaued? Is it coming back down on its own? The answer shapes everything.

### The spectrum of confidence: act when sure, escalate when not

After you have your four answers — or your best current guess at them — you arrive at the act step. This is where beginners often stumble, because they interpret "act" as "fix." It is not. Act means: take **one obvious safe step** appropriate to your current confidence level.

The confidence spectrum looks like this:

At the high-confidence end: you know exactly what changed (the last deploy five minutes ago, the config push fifteen minutes ago), you know how to reverse it, and the reversal is low-risk. You act: you initiate the rollback or the revert, you say what you are doing in the channel, and you watch the metrics.

In the middle: you have a plausible hypothesis but are not certain. You act: you identify the one least-risky step that tests or addresses your hypothesis, state it, take it, wait for signal before taking the next step.

At the low-confidence end: you do not know what is wrong, you do not know the safe action, or you are not the right person to be making this call. Here, **escalating is the correct action.** Not a failure, not a punt — the correct action. "I have acknowledged this, I've assessed it as a potentially broad impact on checkout, trend is worsening, and I do not have enough context to act safely. Paging the payment service owner." That is a complete, professional, correct response to the act step.

The cardinal sin here is not escalating when you should. It is taking five speculative actions in sequence — changing a config, then reverting it, then restarting a service, then changing a flag, then reverting that — without any evidence guiding each step. That is **thrashing**, and it takes a situation you did not understand and makes it genuinely harder to understand, because now there are five uncontrolled changes in the window.

```mermaid
flowchart TD
    Q1{"How confident are you<br/>in a safe next step?"}
    Q1 -->|"High: know the change,<br/>know the reversal"| A1["Act: initiate the rollback,<br/>state it, watch metrics"]
    Q1 -->|"Medium: plausible<br/>hypothesis only"| A2["Act: take the one<br/>least-risky test step"]
    Q1 -->|"Low: don't know the<br/>safe action, or not the<br/>right person"| A3["Escalate: page the<br/>owner, state why"]
```
*"Act" scales to your actual confidence — escalating at low confidence is a correct outcome of this decision, not a fallback for when the loop fails.*

### Saying state out loud is itself progress

There is a principle here that sounds obvious but is routinely violated under pressure: **converting private knowledge to shared state is productive work.**

When you are deep in a terminal window running queries, forming a theory in your head, and not posting anything — you are not making progress from the team's perspective. Your mental model might be improving, but the incident response system is getting nothing. Your teammates cannot help you. Your incident commander, if there is one, cannot coordinate around you. Anyone asking "what's going on" is getting silence.

When you post one sentence — "Errors are concentrated in the EU-West region, currently affecting roughly twenty percent of requests there, trend is flat for the last three minutes" — you have done something genuinely valuable even if you cannot yet fix anything. You have converted panic into shared actionable state. Your teammates can now help. Your IC can make decisions. The comms lead can draft an external update.

The format for that sentence is worth committing to muscle memory:

> **"[What is impacted], affecting [who/how many], since approximately [time], trend is [worsening/stable/recovering]. Currently [what you are doing or about to do]."**

You will fill in some blanks with "unknown" and that is fine. "Payment checkout impacted, scope unknown but errors are non-zero, since approximately 14:32 UTC, trend appears worsening. Assessing payment service logs now." That sentence is better than silence even though it contains no diagnosis.

### The first job is establish and stabilize, not root cause

This needs to be stated explicitly because it runs against most engineers' instincts.

Engineers are trained to find causes. When something breaks, the satisfying answer is a clear causal chain: "X happened because Y was set to Z, which caused W to exceed its threshold, which triggered Q." Finding that chain is intellectually rewarding and genuinely necessary — but it is necessary **later**, not in the first five minutes.

In the first five minutes, chasing root cause costs you time that should go toward establishing that a human is engaged, understanding what users are experiencing, and taking the fastest safe action to reduce harm. You can build a beautiful causal theory while users suffer through four more minutes of checkout errors. The theory is not worth four minutes of users in checkout errors.

Root cause analysis is the work of the learning phase. In the triage loop, your only obligation is: someone has this, here is what is happening to users, here is what I am doing about it right now.

---

## The workflow (copy this)

Run these steps in order. Do not skip steps, do not reorder them. The whole point is that this sequence works under stress precisely because you have practiced it until it is automatic.

**Step 1 — Note the time.**
Before you touch anything, look at the clock. Note the current time to the minute. This is when you began responding. It will matter when you reconstruct the timeline later. Many people forget this step entirely and have to reconstruct from log timestamps or Slack history.

**Step 2 — Acknowledge in the paging tool.**
Click acknowledge in whatever tool received the page. This stops the auto-escalation timer. Takes five seconds.

**Step 3 — Acknowledge in the incident channel.**
Post one sentence. "I've got eyes on this. Assessing." Tag yourself so it is attributable. This stops the everyone-assumes-someone-else spiral.

**Step 4 — Silence duplicate pages.**
If the same alert or related alerts are firing additional pages, silence or suppress them now. You do not want to get re-paged every two minutes for the same thing while you are trying to assess.

**Step 5 — Run the four assess questions.**
Open your dashboards. Answer, in order: real or flaky? user-visible impact? blast radius? trend? Spend no more than sixty to ninety seconds on this pass. You will get better answers later; right now you need good-enough answers.

**Step 6 — Post a brief status sentence.**
"[What is impacted], affecting [who/how many], since approximately [time], trend is [worsening/stable/recovering]. Currently [what you are doing]." Fill unknowns with "unknown." Post it.

**Step 7 — Determine your confidence level.**
Ask yourself: do I know what safe action to take right now? If yes, state it in the channel and take it. If no, state that you do not have enough context to act safely, name who would, and escalate.

**Step 8 — Take one action or escalate.**
Do not take two actions. Take one. Say what it is. Wait for signal before taking the next. If you escalated, hand off cleanly — tell the person you paged what you know, what you have tried, and what the current state is. Do not just fire a bare page.

**Step 9 — Keep updating.**
After your first action or escalation, you are no longer in the triage loop — you are in the response phase. But the discipline of posting state carries forward. Every significant finding or action gets a line in the channel with a timestamp.

---

## Produce the artifact

The handle for this lesson is a one-page "first five minutes" checklist. Adapt it to your incident tooling and post it somewhere your on-call rotation can find it during an actual incident — not as a thing to read mid-incident, but as a thing to have practiced so that the steps are automatic.

```
FIRST FIVE MINUTES CHECKLIST
=============================

[ ] Note the time: ___________

ACKNOWLEDGE
[ ] Click acknowledge in paging tool (stops auto-escalation)
[ ] Post in incident channel: "I've got eyes on this. Assessing now."
[ ] Silence duplicate pages from the same alert

ASSESS — answer all four, fill unknown if you don't know yet
[ ] 1. Real or flaky?       Real / Flaky / Unclear
[ ] 2. User-visible impact? ________________________________
[ ] 3. Blast radius?        ________________________________
[ ] 4. Trend?               Worsening / Stable / Recovering

POST STATUS SENTENCE
[ ] "[What is impacted], affecting [who/how many], since ~[time],
     trend is [worsening/stable/recovering].
     Currently [what I am doing / what I am about to do]."

ACT
[ ] Do I know a safe first action?
      YES → State it in channel. Take it. Wait for signal.
      NO  → ESCALATE: "I don't have enough context to act safely.
             Paging [service owner / secondary on-call]."
             Hand off: tell them current state, blast radius, trend.

ESCALATE CONDITION
Escalate immediately (even before full assess) if:
  - Trend is worsening fast and you cannot identify a safe action
  - Blast radius appears to be broad and you are not the service owner
  - You are more than ~2 minutes in with no clear next step
```

---

## Pitfalls

**Pitfall 1: Silent investigation — "Let me just look at this first."**

The tell: You have been heads-down in logs or dashboards for three minutes, formed a theory, and posted nothing since your initial acknowledge. Teammates are waiting. The on-call manager has no idea what is happening. Your mental model is improving while the team's shared model is stalled.

Fix: Time-box your assess to ninety seconds. Post your current best-guess status sentence before you have all the answers. "Blast radius unknown, still assessing" is more useful than silence. Set a personal rule: no more than two minutes without a channel post during active assessment.

---

**Pitfall 2: Thrashing — taking actions before you know the impact.**

The tell: You have already tried three things — restarted a service, changed a config, toggled a flag — and you are not sure if any of them helped or made things worse, because you did not wait for signal between them.

Fix: State each action before you take it. Wait for the metrics to respond — usually thirty to sixty seconds is enough to see a directional signal — before deciding whether to take the next step. Each uncontrolled change you make narrows your understanding. One clean action followed by observation beats five speculative actions followed by confusion.

---

**Pitfall 3: Skipping the acknowledge step.**

The tell: You went straight to looking at dashboards. You clicked nothing. You posted nothing. The pager is still ticking toward auto-escalation. Your teammates see an unacknowledged page.

Fix: Make "click acknowledge, post in channel" the first two physical actions you take — before you open a single dashboard. Keep your paging tool and your incident channel open in adjacent tabs or windows so this is a two-second habit. The cost of skipping is the everyone-assumes-someone-else disaster plus auto-escalation noise.

---

**Pitfall 4: Assessing forever without acting.**

The tell: You have been assessing for five minutes, asking for more data, running more queries, wanting more certainty before you commit to a first action. The channel is quiet. The trend is worsening.

Fix: The assess step is bounded. Ninety seconds, four questions, best available answers. You will not have certainty. The loop does not require certainty — it requires enough information to choose between "I can take this safe action" and "I cannot act safely and should escalate." Both are valid outputs. Refusing to produce either output is the failure.

---

**Pitfall 5: Hero-soloing instead of escalating.**

The tell: You have been working this for seven minutes, you are not making progress, you have a growing sense that this is bigger than you, and you have not paged anyone else because you feel like you should be able to handle it, or you do not want to wake someone up unnecessarily, or you are not sure who owns this service.

Fix: Escalating is not failure. Escalating when you do not know enough to act safely is the professionally correct move, and it is required by the triage loop. The cost of a false-positive escalation is waking someone up unnecessarily. The cost of a false-negative escalation is an incident that runs twice as long while you solo-struggle. Those costs are not symmetric. Escalate early, hand off cleanly.

---

**Pitfall 6: Skipping the trend question.**

The tell: You assessed impact (moderate, some users) and blast radius (EU region) and declared it manageable, without checking whether the error rate has been climbing for the past four minutes.

Fix: Trend is not optional. A moderate-impact, worsening incident can outrank a large-impact, stable incident for how urgently you need to act and how many people you pull in. Always look at a time-series going back at least fifteen minutes before you form a severity instinct.

---

## Terms used

- **Triage loop** — the first-responder cycle of acknowledge, assess, act that a responder runs before attempting anything clever; the structure that prevents both freezing and thrashing.

- **Acknowledge** — telling the system and teammates that a human has taken the page, silencing auto-escalation and ending the everyone-assumes-someone-else dynamic.

- **Assess** — determining, in roughly ninety seconds, whether an alert is real, the user-visible impact, how widespread it is, and whether it is worsening; the information-gathering pass before any action.

- **Act** — taking one obvious safe step or escalating; both are legitimate outputs of the assess step, and escalating when you cannot act safely is itself a correct action, not a failure.

- **Escalate** — handing the incident or part of it to someone with more authority or knowledge (a service owner, a secondary on-call) when you cannot act safely yourself.

- **Impact** — how badly users are harmed by an incident; the user-visible dimension of what is going wrong, as distinct from internal system states.

- **Blast radius** — how many users or how much of the system an incident affects; a primary input to assessing scope and sizing severity.

- **Trend** — whether an incident is stable, recovering, or actively worsening; a fast-worsening trend can make a small incident more urgent than a large stable one.

- **Flaky alert** — an alert that fires on noise rather than real user impact; the "is it real?" assess question exists to screen these out before you treat them as incidents.

- **On-call** — the responder or rotation responsible for receiving pages and beginning incident response.

- **Page** — an urgent automated or human notification summoning a responder to a potential incident.

- **Response** — the phase where a human engages and begins triage; what you enter the moment you acknowledge.

- **Root-cause analysis** — the slower, deliberate work of determining why an incident happened, explicitly deferred until after harm is mitigated; not the job of the triage loop.

---

## Going deeper

**Read:**

The triage loop gives you a controlled first five minutes. The immediate next question it leaves open is: once you have assessed impact, blast radius, and trend, how do you formally size the incident? That is the work of Rung 3, which introduces severity as a declared classification — not a feeling, but a tier that summons a specific calibrated response.

Before you move there, it is worth reading any postmortem your organization has published on an incident where the response started badly. Look specifically for the gap between when the alert fired and when someone acknowledged it, and look for whether the first actions were taken before or after a status sentence was posted. These gaps are where the triage loop, or the absence of it, becomes visible.

**Practice:**

Run a tabletop exercise with a teammate using a fictional but plausible scenario — "payment checkout error rate is at eight percent and climbing, the last deploy was forty minutes ago." Time yourself from "pager fires" to "status sentence posted." It should take under three minutes. If it takes six, identify which step you lingered on. Repeat until the steps feel automatic.

Practice writing the status sentence for five different scenarios before you are on-call. The format is: "[What is impacted], affecting [who/how many], since approximately [time], trend is [worsening/stable/recovering]. Currently [what I am doing or about to do]." Writing it five times when nothing is on fire makes writing it in two minutes under pressure dramatically easier.

**Bridge to Rung 3:**

You now know how to run the triage loop: acknowledge, assess with the four questions, act or escalate. But "this looks pretty bad" is not yet useful information for the organization. Rung 3 — Severity: Sizing the Fire Before You Fight It — teaches you to convert your assess answers into a formal severity declaration. That declaration is what summons an incident commander, opens the war room, notifies stakeholders, and starts the official clock. It is not a label you apply after things calm down. It is a decision you make early, with incomplete information, biased toward high — and the reasons for that bias are exactly what Rung 3 unpacks.
