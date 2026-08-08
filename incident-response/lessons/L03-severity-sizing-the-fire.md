# Severity: Sizing the Fire Before You Fight It

> **Severity is a declaration, not a description**: the moment you call a level, the level calls the trucks — IC, comms, stakeholders, the clock — so calibrate it before you fight the fire, not after.

**Tier:** Novice  ·  **Lesson handle:** A three-to-four-level severity scheme for a product you know, each level defined by blast radius / impact / trend with an example symptom, plus two sentences defending declare-high-and-downgrade and describing an upward re-grade and its announcement.

---

## Intuition

Picture a city fire department dispatch center at two in the morning. A call comes in. The dispatcher has one job before any truck moves: size the fire. Is this a kitchen that set off a smoke alarm, a fully involved structure, or an industrial warehouse with chemical tanks? The answer does not just describe the situation — it summons a response. A one-alarm fire sends one engine and one ladder. A four-alarm fire sends dozens of units, mutual aid from neighboring districts, a command vehicle, a public-information officer, and a deputy chief. The alarm level is not a label the fire department staples to a report the next morning. It is a verb. Calling the level is the act that makes the response happen.

Notice two things that follow from this. First, the dispatcher calls the level from a phone call, with incomplete information, under time pressure. They do not wait until they have a full damage assessment to dispatch. They use three rough inputs — how many buildings are involved, how badly, and whether it is spreading — and pick the highest level that the evidence supports. Second, they are allowed to upgrade mid-response. If the first-arriving crew radios back that the fire jumped to the building next door, dispatch sends more trucks immediately. Nobody treats that upgrade as an admission of error. It is attentiveness. The alternative — insisting on the original level to avoid looking wrong — would leave the second building to burn.

Severity in software incidents works exactly this way. The level you call is not a description you apply once you understand what happened. It is a directive you issue based on the best information you have right now, and its job is to mobilize the right size response before another minute of user harm passes. Every second you spend looking for certainty before calling a level is a second the fire burns unstaffed.

---

## What's actually happening

### The three sizing dimensions

Every incident sits somewhere on three axes. Together, these three axes give you enough information to pick a severity level quickly without waiting for certainty.

**Blast radius** is how much of the system or how many users are affected. A complete outage of a core API hits every user. A bug in a rarely visited settings page hits almost no one. Blast radius can be measured by user count, revenue-bearing transactions, percentage of traffic, or geographic scope — whatever units make sense for your product. The key is not precision; it is order of magnitude. "Roughly all users" versus "roughly a tenth" versus "a handful" is enough to act on.

**Impact** is how badly affected users are harmed. A complete inability to log in is catastrophically different from a one-second latency increase on search results, even if the blast radius is identical. Impact runs on a spectrum from total failure of core functionality (users cannot use the product at all) down through significant degradation (users can use it but it is noticeably broken or slow) to minor or cosmetic problems (users rarely notice). When something is in the middle — the product works but a key workflow is broken — the impact dimension captures that it is not a trivial noise ticket but not a full-scope catastrophe either.

**Trend** is the dimension most people forget, and it is the one that most often produces the wrong severity call. Trend asks: is the situation stable, recovering, or actively worsening? A problem that hit ten percent of users and stopped growing is different from a problem that started at one percent five minutes ago and is now at three percent and climbing. The climbing problem is small now but may not be small in twenty minutes. Trend is how a small-but-worsening incident can legitimately outrank a large-but-stable one in urgency, even if its current blast radius and impact are lower on the scale.

These three dimensions interact. You are not averaging them. You are asking: given what I see on all three axes, what is the most severe reading I can honestly give? If blast radius is moderate, impact is high, and trend is worsening rapidly, that is not a moderate incident. The worsening trend pulls the severity up because the blast radius you see now is not the blast radius you will have in ten minutes.

### The ladder

Most mature incident programs settle on three or four severity levels. Fewer than three collapses meaningful distinctions. More than five invites paralysis and argument about whether something is a three or a four. A common shape looks like this, though your organization will name them differently (P1/P2/P3, SEV1/SEV2/SEV3, Critical/High/Low, or anything else):

**Top severity (often called SEV1 or P1):** Full or near-full outage of a core product capability. Data loss or corruption. A security breach with active or plausible exfiltration. Any incident where a significant fraction of users cannot do the core thing the product exists to do. The trend at this level often does not matter much — even a stable total outage is top severity. This level summons the most resources: an incident commander, a communications lead, executive notification, the full war room.

**Middle severity (often called SEV2 or P2):** Significant partial degradation. Core functionality is impaired for a meaningful portion of users, or a specific important workflow is completely broken for many users, or a smaller outage is actively spreading. This is the level where trend matters most — a SEV3 that is worsening fast often becomes a SEV2 not because of where it is, but because of where it is going. The response is still coordinated and real, but it may not require executive escalation or a public status page update in the first few minutes.

**Lower severity (often called SEV3 or P3):** Minor degradation, cosmetic issues, slow performance within acceptable thresholds, or an isolated error affecting a small number of users. Real enough to track and assign, not urgent enough to pull people off other work. No IC, no war room, no stakeholder comms — but it gets a ticket, gets triaged, and gets fixed.

Some programs add a fourth tier between the top two for incidents that are not full outages but are causing significant measurable harm to a specific user segment (a large enterprise customer, a major geographic market). Others keep three tiers and handle the nuances through annotations in the declaration. What matters is not the exact number of tiers but that the whole team agrees on the definitions before an incident happens, so there is no argument during one.

### Severity is a declaration, not a post-hoc label

Here is the reframe that changes how the whole system works. Most people instinctively treat severity as something you determine — you investigate, you gather evidence, you figure out what happened, and then you classify. Severity flows from understanding.

That instinct produces the wrong outcome. If you wait for understanding before you classify, you wait before you mobilize. You wait before you summon an IC. You wait before you open a war room or notify stakeholders. In the meantime, users are experiencing the incident, and the response is underway only in the informal ad-hoc sense that one person is staring at a dashboard.

The correct model is that severity is performative. Declaring it causes things to happen. A SEV1 declaration does not describe a situation that already has an IC and an open war room — it creates them. The declaration is the act of pulling the alarm lever. You do not wait until the building is fully on fire to pull the alarm. You pull it when the smoke suggests the building might be fully on fire.

This means the threshold for declaring is evidence, not certainty. "I see a sharp error-rate spike across all regions, the trend is still climbing, and I do not yet know the cause" is sufficient to declare SEV1. You do not need to know the cause. You do not need to confirm the full blast radius. You need enough signal on the three dimensions to form a reasonable assessment of the severity level, and then you declare and mobilize while you continue to investigate.

The investigation and the mobilization happen in parallel, not sequentially.

A declaration is a record with teeth — it is what actually pulls people and channels into existence, not a label attached after the fact:

```json
{
  "incident_id": "INC-4821",
  "severity": "SEV1",
  "blast_radius": "all_regions",
  "impact": "core_checkout_down",
  "trend": "worsening",
  "auto_actions": ["page_ic", "open_war_room", "notify_stakeholders"]
}
```

### Calibration in both directions

Severity calibration fails in two opposite directions, and both failures are real.

**Under-declaring** is the more dangerous failure mode. It looks like caution — you do not want to cry wolf, you do not want to wake people up unnecessarily, you do not want to look like you panicked. So you call it a SEV3 when it is probably a SEV2, or you delay calling anything while you investigate. The consequence is that a real fire gets a one-alarm response while it quietly becomes a five-alarm situation. By the time you upgrade, you have lost the window where early decisive action would have shortened the incident. Under-declaring is particularly common early in an incident when information is scarce — the exact moment when the safe bias matters most.

**Over-declaring**, which some call severity inflation, is the less dangerous failure but still a real one. If every minor blip gets called a SEV1, the organization trains itself to shrug at SEV1 declarations. The responders who drop everything and sprint when they hear SEV1 stop sprinting, because SEV1 no longer means anything. The word that was supposed to summon maximum response now summons mild interest. Severity inflation taxes the goodwill and energy of responders, and it ruins the signal value of the high levels for the moments when they genuinely matter.

The way to think about calibration is that both failure modes harm your ability to respond to real incidents. Under-declaring understaffs them in real time. Over-declaring trains the organization to ignore the signal. Neither is safe.

### The declare-high-and-downgrade bias

Given that both failure modes are real, how do you calibrate at the moment of declaration when you have incomplete information? The answer is a deliberate asymmetry: bias toward declaring high and downgrading.

The reasoning is straightforward. Compare the cost of the two mistakes. If you declare SEV1 and it turns out to be a SEV2, you mobilized an IC and opened a war room and maybe sent a brief notification to stakeholders. An hour later, you say "we have a clearer picture, this is a SEV2, we are releasing the IC and will handle this with a smaller team." The responders who showed up can stand down. The war room is closed. The cost is some interrupted time and a brief "never mind" message.

If you declare SEV2 and it turns out to be a SEV1, you ran a real full-scale outage with a SEV2 response. You had no IC, so coordination was informal and slow. You had no comms lead, so stakeholders were either in the dark or pinging the one engineer trying to debug. You had no war room, so information was fragmented. The cost is measured in minutes or hours of extra harm to users — harm that was paid by real people who could not use the product — plus the secondary cost of the chaotic response undermining people's confidence in the system.

Releasing unneeded help is cheap. Discovering an hour in that you needed more help is expensive. That asymmetry is the whole argument for declare-high-and-downgrade. It is not a rule that says always declare the highest level. It is a rule that says when you genuinely are not sure whether this is a SEV1 or a SEV2, you call it a SEV1 and watch.

### Re-grading mid-incident

Severity is not frozen at declaration. As responders gather information, the severity assessment should track what they learn. Two directions of re-grading matter.

**Downgrading** is common and straightforward. You declared SEV1 because you had a sharp error spike. Twenty minutes later, the spike has plateaued and only affects a specific integration that serves a small fraction of users. The information you have now does not support SEV1. You downgrade to SEV2. The announcement is simple: "Based on what we now know — limited blast radius, stable trend — we are moving this to SEV2. War room remains open. Full postmortem will still run."

**Upgrading** is less comfortable and more important to normalize. You declared SEV2 because the initial read was a partial degradation. Fifteen minutes later, error rates are climbing across all services. The blast radius has grown. What you thought was contained is spreading. This is now SEV1. The announcement is also simple: "New information — error rates are spreading to the payments service and trending up across all regions. Upgrading to SEV1. We are opening the full war room now and pulling in the IC. If you were standing by at SEV2, stay in."

The critical cultural point is that an upward re-grade is not a confession of a bad initial call. Severity is assessed from the information available at the time of assessment. A responder who declared SEV2 at minute zero and upgraded to SEV1 at minute fifteen when new evidence arrived made two correct calls: the first was right given what was known at the time, and the second was right given what was known at that later time. Treating the upgrade as an error — "you should have called it SEV1 from the start" — is hindsight bias, and it will train responders to over-declare out of self-protection rather than assess honestly.

What you want is a team that calls the level they genuinely believe is correct now, and upgrades without hesitation when the evidence demands it. Ego should never hold a severity level in place.

```mermaid
stateDiagram-v2
    [*] --> SEV2: initial declaration
    SEV2 --> SEV1: new evidence,<br/>blast radius spreading
    SEV1 --> SEV2: new evidence,<br/>blast radius contained
    SEV1 --> Closed: response released
    SEV2 --> Closed: response released
```
*An incident is in exactly one severity state at a time, and either direction of transition is a correct response to new evidence, not an admission that the prior state was a mistake.*

---

## The workflow (copy this)

1. **Notice a symptom.** An alert fires, a teammate pings you, a customer support ticket spikes. Something seems wrong.

2. **Place the symptom on the three axes.** Quickly, roughly — this does not need to take more than sixty seconds.
   - Blast radius: order of magnitude of affected users or system scope.
   - Impact: how badly are they harmed? Can they use the product at all?
   - Trend: is the situation stable, recovering, or growing?

3. **Pick the highest level the evidence supports.** Do not seek certainty. Use the evidence you have. If any axis reads high and the others are unclear, bias toward declaring high.

4. **Declare.** Say the words out loud or type them in the incident channel: "Declaring SEV1." That act opens the response. An IC is summoned. A war room is opened. The clock starts.

5. **Continue triaging in parallel.** Severity declaration and root-cause investigation run simultaneously. Declaring did not stop your assessment — it started the response while you keep assessing.

6. **Revisit severity every time you learn something material.** When the blast radius becomes clearer, when the trend shifts, when you confirm or rule out data loss — ask yourself: does this change the severity level? If yes, re-grade and announce immediately.

7. **Downgrade when evidence supports it.** You do not hold an incident at SEV1 because you declared it SEV1. You hold it there as long as the evidence justifies it. When it no longer does, announce the downgrade with a brief explanation of what changed.

---

## Produce the artifact

Below is the severity scheme template. Fill it in for a product you know. The goal is a document your team can reference during an incident in under thirty seconds.

```markdown
# Severity Scheme — [Product Name]

## How to use this
Call the highest level the evidence supports on blast radius, impact, and trend.
Severity is a declaration that summons a response — declare, then investigate.
When in doubt between two levels, declare the higher one and downgrade when evidence supports it.

---

## Levels

| Level | Blast Radius | Impact | Trend signal | Example symptom | Response summons |
|-------|-------------|--------|--------------|-----------------|------------------|
| **SEV1 — Critical** | Majority of users or all users; OR any data loss/corruption; OR active security breach | Core functionality completely unavailable or severely degraded | Any trend (stable total outage is still SEV1); worsening trend at SEV2 scope triggers SEV1 | API gateway returning 5xx for all regions; auth service down; database writes failing silently | Incident Commander, comms lead, scribe, war room, executive notification, status page update |
| **SEV2 — High** | Significant minority of users, or a full segment (e.g., enterprise tier, specific region) | Core or important workflow significantly impaired; users are actively blocked | Worsening trend at smaller scope; OR stable degradation at significant scope | Checkout flow broken for mobile users; search returning stale results for 30% of queries; a major integration failing | On-call lead, relevant service owners, war room, stakeholder notification, status page update if public-facing |
| **SEV3 — Medium** | Small fraction of users; OR a non-critical workflow | Users can work around it; degraded experience, not blocked | Stable or slowly worsening | A specific filter on a reports page erroring; one email notification template sending malformed links | Ticket created, assigned to on-call, no war room, no stakeholder comms |
| **SEV4 — Low** *(optional)* | Cosmetic or trivial | No user-visible workflow broken | Stable | A UI element misaligned on one browser; a log line emitting at wrong level | Normal sprint ticket, no urgency |

---

## Declare-high-and-downgrade rationale
Releasing unneeded responders is cheap. Discovering an hour in that you needed more people is expensive. When genuinely uncertain between two levels, declare the higher level and reassess within 15–30 minutes once you have more information.

## Re-grading protocol
Any responder can call for a re-grade when new information arrives. Announce the re-grade in the incident channel with one sentence of justification: what changed and what level you are moving to. An upgrade triggers the additional response summons immediately. A downgrade releases the unneeded response overhead.
```

---

## Pitfalls

**Pitfall 1: Treating severity as a post-hoc description**
The tell: you hear "we'll figure out the severity after we know what happened." The investigation proceeds with no IC, no war room, no structure — just a loose cluster of engineers pinging each other in a general channel.
Fix: Remind the team that severity is declared from current evidence, not from complete understanding. The declaration starts the response; the investigation runs inside the response. You do not need to understand the incident before you size it.

**Pitfall 2: Chronic under-declaring to avoid false alarms**
The tell: every incident starts at a low severity and only gets upgraded after the situation has clearly worsened. The response always arrives late to the scale of the actual incident.
Fix: Establish the declare-high-and-downgrade norm explicitly and reinforce it in postmortems. When you find an incident that was under-declared, name it neutrally: "we had incomplete information at the time and called it too low — what signal would have pushed the call higher?" Make it a learning discussion, not a punishment.

**Pitfall 3: Severity inflation from chronic over-declaring**
The tell: SEV1 fires several times a week, but the responders who jump on them find minor issues. People start showing up thirty minutes late to SEV1 declarations. The response to real SEV1s is slow and fragmented.
Fix: Track declaration accuracy over time. After each incident, note whether the declared severity matched the actual scope. If over-declaration is a pattern, revisit the definitions. Add a lightweight post-declaration review step (after resolution, not during) to recalibrate the team's instincts together.

**Pitfall 4: Refusing to re-grade upward out of ego or sunk cost**
The tell: an IC or responder has been running a SEV2 incident for forty-five minutes. New evidence suggests this should be SEV1. Instead of upgrading, the IC says "I think we're close to resolution, let's not escalate now." The incident runs another hour with an under-powered response.
Fix: Normalize the re-grade as a sign of good judgment, not a sign of a bad initial call. During training and in postmortems, explicitly praise examples of timely upward re-grades. The only wrong answer is holding a level that the evidence no longer supports.

**Pitfall 5: No agreed definitions, so everyone guesses**
The tell: two engineers on the same incident reach for different severity levels and argue. Or one team consistently uses SEV1 for things another team calls SEV2. Or a new IC declared a level, was challenged, and the first minutes of the incident were spent debating severity rather than responding.
Fix: Write down your severity definitions before an incident, put them somewhere obvious, and review them in onboarding and incident drills. The definitions do not need to be perfect — they need to be agreed. A slightly imperfect agreed definition is infinitely more useful than an unwritten perfect one.

**Pitfall 6: Forgetting trend as a sizing dimension**
The tell: a growing incident is called low severity because its current blast radius is small, and by the time the spread is obvious the response is well behind the fire.
Fix: Build trend into the assessment step explicitly. After you estimate blast radius and impact, ask: "Is this stable, recovering, or growing?" If the answer is "growing and I do not know why," the severity should be one level higher than the static read suggests. A fire that is spreading requires a faster response than one that has already reached its peak.

---

## Terms used

- **Severity** — a tiered classification of an incident by blast radius, impact, and trend that summons a calibrated response; a declaration, not a post-hoc label.
- **Blast radius** — how many users or how much of the system an incident affects; a primary input to severity.
- **Impact** — how badly users are harmed by an incident (total failure versus mild slowness), one of the dimensions that determines severity.
- **Trend** — whether an incident is stable, recovering, or actively worsening; a sizing dimension that can make a small fast-growing problem outrank a large stable one.
- **Declaration** — the act of calling an incident at a given severity, which pulls in an incident commander, opens comms, notifies stakeholders, and starts the clock.
- **Declare high and downgrade** — the safe bias of opening an incident at a higher severity and lowering it later, since releasing unneeded help is cheaper than discovering too late that you needed it.
- **Re-grading** — openly changing an incident's severity mid-response as you learn more; a sign of attentiveness, not error.
- **Severity inflation** — chronic over-declaring that trains the organization to shrug at declarations so real fires get a tired response.
- **Incident Commander (IC)** — the person who coordinates and decides during an incident; summoned by a high-severity declaration.
- **War room** — a dedicated channel or call that serves as the single source of truth for an incident; opened by a severity declaration.
- **Triage loop** — the first-responder cycle of acknowledge, assess, act; severity assessment lives inside the assess step of this loop.
- **Root-cause analysis** — the slower work of determining why an incident happened; deliberately deferred until after the harm is mitigated, and not required before a severity declaration.

---

## Going deeper

**Read:** Look at how your own organization's runbooks describe severity levels. Do they define severity in terms of blast radius, impact, and trend — or are they vague enough that two engineers could reasonably disagree? The gap between "our stated definitions" and "what people actually call in practice" is where calibration problems live.

**Practice:** Take the last three incidents your team handled. For each one, score it on the three dimensions as you now understand them. Does the severity that was actually declared match what the dimensions would predict? If there are mismatches, what caused them — missing information at the time, no agreed definitions, or a cultural tendency in one direction?

**Bridge to Rung 4:** You have sized the fire. You have declared the severity. The response is mobilized. Now the hardest instinct-management challenge of incident response begins: the pull to understand before you act. The next lesson — Mitigate First, Diagnose Later — is entirely about that pull and why you must resist it. The moment the response is staffed, the only question that matters is: what can we do right now to reduce user harm, whether or not we understand why the harm is happening? The satisfying root cause can wait. The rollback cannot.
