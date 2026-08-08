# L09 — On-Call, Runbooks, and Dashboards That Answer Questions

> **A perfect alert is useless if the woken human has no idea what it means or where to start**: build the human and operational layer — rotation, runbook, dashboard, postmortem — that turns a page into a calm, fast fix.

**Tier:** Expert  ·  **Lesson handle:** Three linked artifacts for one alert — an on-call expectation note (rotation shape, escalation chain, per-shift page cap), a runbook (meaning, confirm-impact, diagnostics, mitigations, escalation triggers), and a top-down dashboard sketch.

---

## Intuition

Picture a well-run emergency room at three in the morning.

The doctor on call did not walk in blind. Before the shift started, the charge nurse gave a handoff: who is in bay four, what their vitals have been doing for the last six hours, what the attending tried before going home, and where the crash cart lives. On the wall above every bay there is a laminated card: the triage protocol. It does not contain every fact in a medical textbook. It contains the six questions this doctor needs to answer in the first ninety seconds — is the airway clear, is the patient breathing, is there circulation — and the immediate actions for each answer. Behind the card is the detailed treatment protocol, also on the wall, not in a binder in a storage room two floors away.

Now picture the alternative: the same doctor, woken at three in the morning by an unidentified beeping machine. No label on the machine. No handoff from the previous shift. The patient chart is in another building. The doctor knows something is wrong — the machine is beeping — but has to figure out from first principles what the machine measures, whether the reading is actually bad, what the normal range is, and what to do about it. Every minute spent reconstructing context is a minute not spent fixing the patient.

Your on-call engineer is that doctor. The alert is the beep. The runbook is the laminated card. The dashboard is the patient's chart on the wall. The blameless postmortem is the case review where the team asks "what did the system teach us tonight?" rather than "whose fault was this?"

When you design the operational layer — rotation, runbooks, dashboards, postmortems — you are building the ER, not just installing the beeper.

---

## What's actually happening

### The on-call rotation as a reliability artifact

On-call is not a punishment. It is a structured contract between the people who build a system and the users who depend on it at all hours. When that contract is designed badly, it becomes a slow-motion harm: chronic sleep deprivation, learned helplessness ("the alerts are always noise so I stopped reading them"), hero culture ("only Alex knows this system"), and eventually attrition of the engineers who knew the most.

A humane rotation has several properties working together.

**Coverage without single points of failure.** The rotation needs at least a primary on-call and a secondary. When the primary is overwhelmed, confused, or simply cannot reach a resource they need, there must be a named human they can call — not "escalate to your manager" as an undefined gesture, but "call Jordan's cell, Jordan owns the database cluster." Escalation paths should be written down, agreed to in advance, and tested at least once before anyone needs them in anger.

```mermaid
sequenceDiagram
    participant Alert as Fast-Burn Alert
    participant P as Primary On-Call
    participant S as Secondary On-Call
    participant L as Team Lead

    Alert->>P: page fires
    P->>P: confirm impact, run diagnostics
    alt resolved within 15 minutes
        P->>Alert: mitigation verified, close incident
    else unresolved after 15 minutes
        P->>S: escalate, unreachable or need help
        S->>L: still unresolved after 30 minutes
        L->>L: engage vendor or declare major incident
    end
```

*Each hop has a named human and a time-based trigger — nobody has to judge in the moment whether the incident is "serious enough" to escalate.*

**Follow-the-sun where the team spans timezones.** If your engineers are distributed across multiple continents, a single global rotation means someone is always on call during their sleep hours. Follow-the-sun hands the rotation off at the start of each regional business day. This is not always possible for small teams, but where it is achievable it dramatically reduces the sustained fatigue that degrades judgment. The handoff itself requires discipline: a written summary of what happened in the previous window, any ongoing incidents, and any alerts that fired but resolved without investigation.

**Real compensation.** Engineers who carry pagers outside business hours are providing a service. Whether that is compensated through explicit on-call pay, time off in lieu, or reduced sprint load, the cost must be recognized and paid. Teams that treat on-call as an invisible tax on top of full sprint commitments burn out their best people first, because the best people are paged most often.

**Explicit rotation length.** A week is the most common window. Longer than two weeks for a single engineer is usually too much. Shorter than three days means the handoff overhead becomes a significant fraction of the total rotation.

### The per-shift page cap: a hard number you treat as a bug

This is the concept most teams learn only after something breaks badly.

Set a hard cap on how many pages a single on-call shift should receive. A reasonable number is somewhere in the range of three to five actionable pages per twelve-hour overnight window. The exact number is less important than the principle: if the cap is exceeded, that is a reliability bug in your alerting system, not evidence that your on-call engineer needs to be tougher.

Ten pages a night is not a hard rotation. Ten pages a night means your alerts from rungs seven and eight are still broken. It means your burn-rate thresholds are miscalibrated, or your fast-burn alert is firing on transient spikes rather than genuine sustained burns, or you have symptom alerts that have decayed into cause alerts without anyone noticing. The alert noise is the problem. The human absorbing the noise is not the solution.

Track page counts per shift as a metric. Make it visible. If a shift exceeds the cap, that excess becomes a ticket with higher priority than the next feature. The on-call engineer's report at the end of the shift should include: alerts that fired, which were actionable, which were noise, and what would need to change to prevent the noise from recurring. This is how the system eats its own feedback.

### Runbooks: the laminated card

A runbook is a short, opinionated document written for an engineer who has just been woken up, may be groggy, and needs to move in a specific direction within the first two minutes.

It is not documentation. Documentation is comprehensive. A runbook is decisive. It does not try to explain everything about the system. It answers the five questions that matter right now:

**1. What does this alert mean?**
Plain English, one paragraph. What is being measured, what threshold was crossed, and why that threshold was chosen. Not the query string. The human meaning. "This alert fires when we are burning our error budget at a rate that would exhaust it in under two hours. It means users are currently experiencing elevated error rates or latency."

**2. How do I confirm real user impact?**
Before touching anything, the on-call engineer needs to know whether this is a real user-facing problem or a false positive. Name the two or three signals that confirm impact. "Check the top-line SLI panel in the service dashboard. If error rate is above X% for the last five minutes and the dashboard shows budget burn above Y%, the impact is real. If the SLI panel is green, this may be a false alarm — check alert channel history for duplicate fires and escalate if uncertain."

**3. What are the first diagnostic steps?**
Three to five steps, numbered, opinionated. Not "investigate logs." Specific. "Check the deployment history for the last two hours. If a deployment went out in the last ninety minutes, proceed to the rollback mitigation. If no deployment, check the database connection pool metrics."

**4. What are the known mitigations?**
Concrete, ordered from least invasive to most. Each mitigation should say what it does, how to execute it, and how to verify it worked. Common mitigations: rollback to the previous deployed version, fail over to a secondary region or replica, restart a specific service component, toggle a feature flag to disable a specific code path, shed load by temporarily rejecting low-priority traffic.

**5. When and how do I escalate?**
Name the condition that triggers escalation ("if none of the above mitigations reduce error rate within fifteen minutes"), the name of the person or team to call, and the channel. Do not leave this implicit. "If unresolved after fifteen minutes, call the database team lead. Their number is in the internal directory under Database On-Call."

A runbook without mitigations is a diagnostic guide. A runbook without escalation criteria is a trap that keeps a confused engineer spinning alone. A runbook that is longer than two printed pages is probably documentation that wandered in by mistake. Edit ruthlessly.

The relationship between a page and a runbook is this: **a page without a runbook is a half-finished alert.** You made the decision to wake a human. You handed them a phone buzzing in the dark and then said nothing. Complete the thought. Write the runbook before you enable the alert.

The link is usually just an annotation carried on the alert itself:

```json
{
  "alertname": "CheckoutFastBurn",
  "severity": "page",
  "runbook_url": "https://runbooks.internal/checkout-fast-burn",
  "dashboard_url": "https://grafana.internal/d/checkout-slo"
}
```

Runbooks need maintenance. They rot. The mitigation steps that worked six months ago may no longer apply after a major infrastructure change. Assign ownership. Review runbooks during postmortems. Every time someone uses a runbook, they should ask: is this still accurate? If not, fix it before closing the incident.

### Dashboards that answer questions

The failure mode of dashboards is that they are built by people who love metrics. These dashboards display every metric the system exposes, arranged in the order the metrics were instrumented, which is usually the order the features were built, which has no relationship to the questions a human trying to fix something actually needs to answer.

The result is a wall of two hundred graphs. The graphs are all technically correct. The wall is useless at three in the morning.

A dashboard that answers questions is built backwards from the questions, not forwards from the metrics.

**The top-down principle.** Start at the top with the highest-level question: are users in trouble right now? The answer to this question should be immediately readable in the first row of the dashboard — SLIs for the key user journeys, error budget burn rate, budget remaining. Traffic light colors help. Trend arrows help. If the top row is green, an engineer can stop there for most pages. If something is red, they move down.

The second layer answers: where is the trouble? This layer breaks the top-line SLI down by service boundary, region, or user segment — whatever partition is most likely to isolate the cause. If overall availability is degraded but the partition view shows it is entirely in one region, the diagnosis just narrowed by ninety percent.

The third layer answers: what is causing it? This is where you surface the leading indicators that historically correlate with the symptom above — database latency, upstream dependency error rates, queue depths, memory pressure, recent deployments. These metrics are causes, not symptoms. They belong on the third layer, not the first. Putting causes at the top is the dashboard equivalent of answering "yes, users are in trouble" with "the p99 of the internal cache miss rate is elevated."

**Each section of the dashboard should have a label that is a question.** Not "Availability Metrics." Instead: "Are users experiencing errors right now?" Not "Infrastructure." Instead: "Which layer is degraded?" The question form forces the builder to think about what decision the reader needs to make and ensures the metrics in that section actually answer it.

**Time ranges matter.** The default view should cover a window long enough to show the current incident in context — typically the last one to three hours. Budget remaining and budget burn panels should also show a longer window — the current SLO measurement window — so the engineer can see how much headroom remains. Both views are necessary: the short window shows the current state, the long window shows the consequence.

**Avoid bottom-up dashboards.** A bottom-up dashboard starts with infrastructure metrics and works upward. It is useful for capacity planning and deep forensics, but it is the wrong starting point for an on-call engineer trying to determine whether users are affected. The harm is subtle: a bottom-up dashboard trains on-call engineers to think in terms of causes before they have confirmed symptoms, which leads to fixing things that are not the problem while the actual user-facing issue continues.

### Blameless postmortems: teaching the system

A postmortem is not a ritual apology. It is not a document written to reassure management that someone was held accountable. It is an investment in the system's intelligence.

Blameless means: the postmortem explicitly assumes that engineers made reasonable decisions given the information and tools available to them at the time. If an engineer missed a signal that seems obvious in hindsight, the question is not "why didn't they catch it?" but "what about our system made that signal hard to catch?" If an engineer took an action that made the incident worse, the question is not "who authorized that?" but "what about our runbook or our tooling led to that action being the reasonable choice?"

This framing is not moral relativism. It is a recognition that systems fail due to accumulated gaps — in observability, in runbooks, in escalation paths, in dashboards — and that punishing the human who happened to be on call when the gap became visible does nothing to close the gap. It does, however, ensure that the next time a gap opens, the on-call engineer hesitates to escalate, hides uncertainty, or avoids writing an honest postmortem.

A postmortem has a structure that keeps it actionable:

**Timeline.** A chronological sequence of what happened, when, and who did what. Not a narrative with editorial judgment — a log. This section is written from records: alert timestamps, deployment records, chat logs, metrics. Memory is unreliable under stress and gets more unreliable as time passes. Write the postmortem within forty-eight hours.

**Impact.** Quantify what users experienced. What was the error rate or latency degradation? How long did it last? How much error budget was consumed? This section connects the incident back to the SLO framework so the team understands the incident's actual magnitude.

**Root cause and contributing factors.** This is where the five-whys thinking lives. Start with the immediate technical cause and ask why at each layer. Contributing factors are the conditions that made the immediate cause possible — a runbook that pointed in the wrong direction, a dashboard that buried the relevant signal, a deployment that went out without adequate burn-rate alerting in place.

**What went well.** Genuinely important. What did the team do that limited the damage? Which runbook step worked? Which alert fired at the right time? Reinforcing effective behaviors is as important as fixing gaps.

**Action items.** This is the part that makes a postmortem more than a historical document. Each action item should be: specific (not "improve alerting" but "add a slow-burn alert for checkout latency SLI"), owned by a named person, and tracked to completion. Action items that improve SLOs, alert configurations, runbooks, or dashboards close the feedback loop. The system gets smarter. The same class of incident becomes less likely or less severe.

The failure mode of postmortems is when action items are written and never completed. The postmortem exists as a document that satisfies a process requirement but changes nothing. Track postmortem action items in whatever system the team uses for reliability work. Review them at a regular cadence. If an action item has been open for three months, either it is not actually important or it is blocked by something that needs to be surfaced.

---

## The workflow (copy this)

**Step 1 — Design the on-call rotation.**
List every engineer who will participate. Determine shift length and rotation order. Identify the primary and secondary for each shift. Write the escalation chain: who does primary call when they need help, who does secondary call, and what is the threshold for escalating to management or external vendor support. Document the handoff format: what the outgoing on-call must communicate to the incoming on-call before their shift ends.

**Step 2 — Set and publish the per-shift page cap.**
Decide on a number (start conservatively — five actionable pages per twelve-hour overnight window is a reasonable starting point). Publish it. Make page count per shift a visible metric. Declare that exceeding the cap generates a reliability ticket that is prioritized above feature work.

**Step 3 — Write the runbook for one specific alert.**
Choose one alert that is currently enabled and either has no runbook or has a runbook that has not been reviewed in over six months. Write or rewrite it using the five-section structure: meaning, confirm impact, diagnostics, mitigations, escalation. Have a second engineer read it cold and attempt to follow it without asking questions. Fix every point where they got confused.

**Step 4 — Sketch the top-down dashboard.**
Draw it on paper or a whiteboard first. Three layers: are users in trouble, where is the trouble, what is causing it. Identify the two or three metrics that best answer each layer for this specific service. Build the dashboard in your observability tooling, putting the question as the section title. Verify that an engineer unfamiliar with this service could answer "are users in trouble?" in under thirty seconds by looking at the first row.

**Step 5 — Run a tabletop exercise.**
Before the next real incident, run a practice: show an engineer the dashboard as it looked during a past incident, give them the runbook, and ask them to walk through what they would have done. This surfaces gaps before they matter at three in the morning. Fix the gaps immediately.

**Step 6 — Commit to the postmortem loop.**
For every incident that triggers a page and takes more than fifteen minutes to resolve, write a postmortem using the structure above. Assign action items. Track them to completion. Review open postmortem actions at a regular reliability review meeting.

---

## Produce the artifact

Three linked artifacts for one alert. Adapt the templates below to your actual service, alert, and team.

```
=== ARTIFACT 1: ON-CALL EXPECTATION NOTE ===

Service: <service name>
Alert: <alert name>
Last reviewed: <date>

ROTATION
  Primary:   <name>, <contact>
  Secondary: <name>, <contact>
  Shift length: <e.g., one week>
  Handoff time: <e.g., 09:00 local / 17:00 UTC Monday>
  Handoff format: written summary in #on-call-handoff channel

ESCALATION CHAIN
  1. Primary on-call
  2. Secondary on-call (page if primary unreachable or overwhelmed after 10 min)
  3. <Team lead name>, <contact> (page if unresolved after 30 min)
  4. <Vendor/external escalation> (per runbook section 5)

PER-SHIFT PAGE CAP
  Target: ≤ 5 actionable pages per 12-hour overnight window
  If exceeded: file reliability ticket, prioritize over next sprint cycle
  Report: on-call engineer completes shift report (template: <link>)

FOLLOW-THE-SUN (if applicable)
  Region A coverage: <times UTC>
  Region B coverage: <times UTC>
  Handoff note required: yes — written, in #on-call-handoff before shift end


=== ARTIFACT 2: RUNBOOK ===

Alert: <alert name>
Service: <service name>
Tier: <SLO tier or criticality>
Last reviewed: <date>
Owner: <team or person>

1. WHAT THIS ALERT MEANS
   <Plain English. What is being measured. What threshold fired. Why that threshold
   matters to users. One short paragraph. No query strings.>

   Example: "This alert fires when the checkout service error budget is burning at a
   rate that would exhaust the monthly budget within 2 hours. It means users are
   currently experiencing elevated error or latency on checkout at a rate we cannot
   sustain."

2. CONFIRM REAL IMPACT
   Before touching anything, verify impact is real:
   a. Open the <service name> SLO dashboard (link: <URL>).
   b. Check the top-row error rate panel. Is it above <X>% for the last 5 minutes?
   c. Check the budget burn panel. Is burn rate above <Y>x?
   If both (b) and (c) are yes → impact confirmed, proceed to step 3.
   If either is green → possible false positive. Check alert history in <channel>.
      If fired 3+ times in the last hour without impact → file noise ticket and
      acknowledge. Do not page secondary.

3. FIRST DIAGNOSTIC STEPS
   a. Check deployment history for the last 2 hours (link: <deployments page>).
      → If deployment in the last 90 minutes: jump to Mitigation A (rollback).
   b. Check <database/cache/upstream> latency panel on dashboard layer 2.
      → If elevated: jump to Mitigation B (connection pool / replica failover).
   c. Check <queue depth / memory / specific leading indicator> panel.
      → If elevated: jump to Mitigation C.
   d. If none of the above show a signal, escalate to secondary now — do not
      spend more than 10 minutes in diagnostics alone.

4. KNOWN MITIGATIONS
   A — ROLLBACK
      What it does: reverts to the last known-good deployment.
      How: <deployment tool command or UI steps>
      Verify: error rate drops below <X>% within 5 minutes of rollback completing.
      Side effects: <any known state migration risks or cache warm-up notes>

   B — REPLICA FAILOVER
      What it does: directs read traffic to the read replica, reducing primary load.
      How: <exact steps or runbook link>
      Verify: primary latency drops below <Y>ms within 3 minutes.
      Side effects: replica may lag by up to <Z> seconds; stale reads possible.

   C — FEATURE FLAG DISABLE
      What it does: disables <specific feature> which may be the source of load.
      How: <flag name>, toggle in <flag service UI or CLI command>
      Verify: error rate drops within 2 minutes.
      Side effects: <feature> is unavailable until re-enabled.

5. ESCALATION
   Condition: none of the above mitigations reduce error rate within 15 minutes,
   OR you are uncertain which mitigation applies.
   Who: <team lead name> — <contact>
   Channel: <incident channel name>
   What to say: "I have a P1 on <service>, error rate at <X>%, budget burning at
   <Y>x, been on it for <N> minutes, tried <mitigations attempted>, no resolution."


=== ARTIFACT 3: TOP-DOWN DASHBOARD SKETCH ===

Dashboard: <service name> SLO Health
Purpose: answer "are users in trouble?" in under 30 seconds.

ROW 1 — "Are users experiencing problems right now?"
  Panel A: <service> error rate (last 60 min) — threshold line at SLO target
  Panel B: <service> p99 latency (last 60 min) — threshold line at SLI threshold
  Panel C: Error budget remaining (current window) — traffic light: green/yellow/red
  Panel D: Current burn rate (1h window) — number + trend arrow

ROW 2 — "Where is the problem?"
  Panel E: Error rate by region / availability zone (last 60 min)
  Panel F: Error rate by upstream dependency (last 60 min)
  Panel G: Error rate by request type or endpoint group (last 60 min)

ROW 3 — "What is likely causing it?"
  Panel H: Database p99 latency (last 60 min)
  Panel I: Downstream dependency error rate (last 60 min)
  Panel J: Deployment events overlay (markers on timeline)
  Panel K: <Service-specific leading indicator> (last 60 min)

NOTES:
  - Default time range: last 2 hours
  - Budget panels also show full SLO window (e.g., last 30 days)
  - Each row has a plain-English label — a question, not a category name
  - No panels from Row 3 appear in Row 1
```

---

## Pitfalls

**Pitfall 1: The runbook-less page.**
The tell: your alert fires, the on-call engineer acknowledges it, and the first thing they do is ask in a chat channel "what does this alert mean?" Multiply this by every alert you have and every person who will ever be on call.
Fix: treat every enabled alert that lacks a runbook as a broken alert. It is not done. Disable it or write the runbook before you re-enable it. No alert ships to production without a linked runbook.

**Pitfall 2: The hero who never fixes the noise.**
The tell: one engineer handles most of the pages because they are the only one who knows the system, and the page volume never decreases. The hero absorbs the noise and the team calls this "working."
Fix: page volume is a team metric, not a personal one. Make it visible. Require the hero to document their knowledge into runbooks. Require the team to rotate through on-call even if others are slower initially — they will close gaps. The hero model is a single point of failure with a burnout timer attached.

**Pitfall 3: The dashboard that shows everything and answers nothing.**
The tell: the dashboard has fifty or more panels, there are no section headers, and when an engineer arrives in an incident they scroll for two minutes before finding the relevant signal.
Fix: delete panels that do not answer one of the three questions (are users in trouble, where, what is causing it). Move forensic metrics to a separate deep-dive dashboard that is explicitly not the first stop in an incident.

**Pitfall 4: The bottom-up dashboard.**
The tell: the first row of the dashboard shows infrastructure metrics — CPU, memory, disk I/O — and the SLI panels are somewhere in the middle. Engineers arrive in incidents and start asking "is this a CPU issue?" before confirming users are actually affected.
Fix: redesign top-down. User-facing SLIs and budget burn at the top. Causes at the bottom. If someone needs the infrastructure view, they click to a separate dashboard.

**Pitfall 5: The blameful postmortem.**
The tell: postmortems identify which engineer "caused" the incident. The word "should" appears frequently. Action items are things like "engineer X needs training." Participation in future postmortems drops.
Fix: reframe every "who failed" question as "what about the system made this failure easy to make?" The action items target the system: the runbook, the alert, the dashboard, the deployment process, the SLO threshold. People improve systems. Systems improve outcomes.

**Pitfall 6: Postmortems with no fed-back action items.**
The tell: postmortems are written and filed. The same class of incident happens again six months later. Someone finds the old postmortem and the action items are still open.
Fix: action items from postmortems must be tracked in the same system as engineering work. They need owners and deadlines. Review them at your regular reliability review. Close the loop or explicitly decide the item is not worth doing — which is a decision, not a default.

**Pitfall 7: On-call with no escalation path.**
The tell: the runbook says "escalate if needed" without naming who, how to reach them, or under what conditions. The on-call engineer is reluctant to escalate because they do not want to seem incapable, and so they spin alone on an incident that needs two people.
Fix: write the escalation path explicitly in every runbook. Name names. Name channels. Set a time-based trigger so the engineer does not have to make a judgment call about whether the incident is "serious enough" — after N minutes without resolution, escalation is automatic.

---

## Terms used

- **On-call rotation**: A structured schedule that assigns specific engineers to be responsible for responding to pages during defined time windows, with an explicit primary-secondary coverage model and a named escalation path.
- **Escalation path**: A pre-agreed, written chain of humans to contact when the current responder cannot resolve the incident alone, with named individuals, contact methods, and time-based triggers.
- **Follow-the-sun**: An on-call model in which coverage is handed off across time zones so that each regional team covers during their own business hours, reducing after-hours pages.
- **Per-shift page cap**: A hard limit on the number of actionable pages expected in a single on-call shift, treated as a reliability bug in the alerting system when exceeded rather than a personal challenge for the on-call engineer.
- **Runbook**: A short, opinionated operational document written for an engineer responding to a specific alert; covers the alert's meaning, how to confirm real user impact, first diagnostic steps, known mitigations, and escalation criteria.
- **Mitigation**: An action taken to stop or reduce user-facing harm during an incident, distinct from root-cause remediation; common examples are rollback, failover, and feature-flag disable.
- **Rollback**: Reverting a system to a previous deployed version to restore known-good behavior.
- **Failover**: Redirecting traffic from a degraded component to a healthy replica or alternative, typically used for databases, regions, or upstream services.
- **Dashboard that answers questions**: A dashboard designed top-down from the questions an on-call engineer needs to answer (are users in trouble, where, what is causing it) rather than bottom-up from available metrics.
- **Top-down dashboard**: A dashboard layout in which user-facing SLIs and budget burn appear in the first row, diagnosis layers appear below, and causes appear at the bottom — structured as a decision tree.
- **Blameless postmortem**: A structured incident review that treats engineers as having made reasonable decisions given available information, and identifies system-level improvements rather than assigning personal fault.
- **Burn rate**: The speed at which error budget is being consumed, expressed as a multiple of the sustainable baseline rate; covered in depth in rung 8.
- **Error budget**: The total allowed unreliability within the SLO measurement window; covered in depth in rung 5.
- **SLI (Service Level Indicator)**: The specific measurement of user-facing reliability — a ratio of good events to valid events — covered in rung 3.
- **SLO (Service Level Objective)**: The chosen reliability target expressed as a threshold on the SLI, covered in rung 4.
- **Alert fatigue**: The state in which on-call engineers receive so many low-signal pages that they begin ignoring or reflexively acknowledging alerts without investigation.
- **Page**: An interrupt-priority alert that wakes or urgently notifies an on-call engineer, reserved for conditions requiring immediate human judgment.

---

## Going deeper

**Read:**
- The Site Reliability Engineering book (Google, freely available online) — chapters on "Being On Call," "Effective Troubleshooting," and "Postmortem Culture" give the canonical treatment of these ideas from a large-scale production environment. Read them as principles, not recipes; your context differs.
- "The Checklist Manifesto" by Atul Gawande — the aviation and medicine parallels are directly applicable to runbook design. The argument for checklists under pressure is the argument for runbooks.
- Your own team's postmortem archive, if one exists. Read the oldest ones and the newest ones. Are the same classes of failure repeating? That repetition is the shape of your system's most important gaps.

**Practice:**
- Take one currently-enabled alert that has no runbook or a stale runbook. Write it from scratch using the five-section template above. Have someone who was not involved in writing it follow it on a past incident timeline. Measure how many points they get confused.
- Pull the last thirty days of page data for your on-call rotation. Plot page count per shift. Are there shifts that consistently exceed your target cap? What alerts fired in those shifts? Are those alerts actionable?
- Draw your current dashboard's information hierarchy on paper before looking at the actual dashboard. Then look at the actual dashboard. Where do the two differ? Every gap is a place where the dashboard is not answering the question it should.
- Run a blameless postmortem on a past incident — one that was previously reviewed blamefully or not reviewed at all. Try to reframe every "who did X wrong" as "what about the system made X the natural choice?" Notice what action items emerge that were invisible in the original review.

**Bridge to rung 10:** You now have all the components of a reliability practice — SLIs that measure user experience, SLOs with defensible targets, error budgets that govern velocity decisions, error-budget policies that give the budget teeth, alerting that pages on symptoms and burns, and the operational layer that turns pages into calm resolutions. Rung 10 asks the question that precedes all of this: which services deserve this investment, and how do you make the case to a business that reliability at a given level is worth its cost? The final rung is about composition and scope — turning a set of techniques into a program that funds itself.
