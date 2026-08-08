# Incident Response & Blameless Postmortems

> When something breaks in production, the goal is not to look smart — it's to restore service fast, communicate calmly, and then learn enough that the system changes. This lesson gives you the incident lifecycle, the roles (even when you're the only one filling them), the two metrics that actually matter, and a blameless postmortem template you can run today.

**Tier:** Operate
**Lesson handle:** incident-response-and-postmortems

## Intuition

An incident is not a test of your intelligence. It's a stress test of your *system* — and of your *temperament*. The engineers who become the person everyone wants in the room during an outage are almost never the ones with the deepest knowledge of the failing component. They're the ones who stay calm, narrow the problem methodically, communicate on a steady cadence, and treat the eventual write-up as an investigation rather than a trial.

Here's the mental flip that makes everything else click: **during an incident, restoring service and diagnosing the cause are two separate jobs, and the first one wins.** Your customers do not care *why* checkout is down. They care that it's down. So the lifecycle is built around a single rule — mitigate first, understand later. The understanding is real work, but it happens in a postmortem, with coffee and a whiteboard, not while the pager is screaming.

The second flip is about the postmortem itself. The instinct after a bad outage is to find who did it. That instinct is exactly backwards. If your culture punishes the person who pushed the bad config, the next person who notices something weird will stay quiet — and the truth, the thing you need to actually fix the system, goes underground. Blameless postmortems are not about being nice. They're a *data-gathering strategy*: you remove the fear so the facts surface, and only then can the system improve.

This whole lesson lives inside the through-line of the guide: reliability is engineered, measured, and budgeted — and *learning, not blame, is how systems improve.* Incidents are where that learning is harvested.

## What's actually happening

An incident has a lifecycle, and naming the stages keeps you oriented when adrenaline is trying to scramble your thinking.

**Detect.** Something is wrong and you find out. Ideally an alert fires (see [L04 — Alerting that doesn't lie](./L04-alerting-that-doesnt-lie.md)) because an SLO is being burned (see [L02 — SLIs, SLOs & error budgets](./L02-slis-slos-error-budgets.md)). Worst case, a customer or your boss tells you — which means your detection is broken and that's a finding for later. The clock for **MTTD (mean time to detect)** runs from the moment the system actually started misbehaving to the moment a human knows.

**Triage.** Confirm it's real, assess blast radius, decide severity. Is this one customer or everyone? Degraded or down? Getting worse or stable? Triage answers "how bad, how fast" and sets your urgency. A good severity scale is blunt on purpose: SEV1 = major customer-facing outage, all hands; SEV2 = significant degradation, urgent; SEV3 = minor or contained, handle in business hours.

**Mitigate (first).** This is the load-bearing stage. Your only goal is to **stop the bleeding** — restore service for users by any safe means, even if it's ugly and even if you don't yet understand the root cause. Roll back the last deploy. Fail over to the healthy region. Flip the feature flag off. Scale up. Drain the bad node. Mitigation is reversible, fast, and aimed at *symptoms*. The most common rookie mistake is to start debugging — reading logs, forming theories — while users are down. Don't. Mitigate, *then* investigate. A rollback you can explain tomorrow beats a root-cause fix you ship in a panic tonight.

**Resolve.** Service is healthy, metrics are back in their normal band, and you've confirmed it's actually stable (not just briefly quiet). The active incident is over. **MTTR (mean time to recover/restore)** — the metric that actually matters — runs from detection to here.

**Learn.** The incident isn't truly closed until you've extracted what it's worth: the postmortem. This is where a one-time outage becomes a permanent system improvement. Skip it and you've paid the cost of the incident without buying anything with it.

```mermaid
stateDiagram-v2
    [*] --> Detect
    Detect --> Triage
    Triage --> Mitigate
    Mitigate --> Mitigate: not yet stable, try next lever
    Mitigate --> Resolve
    Resolve --> Learn
    Learn --> [*]
```

*Exactly one stage is active at a time, and the rule is fixed: Mitigate always comes before understanding root cause, never after.*

### Roles — even when it's just you

In a mature org these are separate humans. In a founding role, they're often *hats you put on and take off* — but naming them still helps, because it tells you which job you're doing right now.

- **Incident Commander (IC).** Owns the incident. Decides, delegates, keeps the timeline, and — critically — does *not* usually have hands on the keyboard. The IC's job is coordination and decisions, not debugging. When you're solo, the discipline is to *consciously switch hats*: "Right now I'm the IC deciding to roll back," then "now I'm the engineer executing the rollback." It sounds silly until you've felt how easily a solo responder tunnels into one log file and forgets to communicate.
- **Operations / responder.** The hands. Executes mitigations, runs commands, reports what they see back to the IC.
- **Communications.** Keeps stakeholders informed on a steady cadence. In a small shop this collapses into the IC, but treat it as a real, scheduled job — see below.
- **Scribe.** Captures the timeline as it happens: what was observed, what was tried, when. This is gold for the postmortem and almost impossible to reconstruct after the fact. A pinned Slack thread where everyone drops timestamped notes is a perfectly good scribe.

### Calm, steady communication

This is the part that separates a panic from a managed incident, and it's worth getting good at because **it's exactly the temperament a non-technical leader and an ops director are interviewing for.**

The pattern is a **regular cadence of short, honest, jargon-free updates** — even when the update is "no change yet." Pick an interval that matches severity (every 15–30 min for a SEV1) and *hold it*. Silence reads as chaos; a steady drumbeat of updates reads as someone has this under control. Each update answers three things, and nothing more:

1. **Impact** — what's broken, who's affected, in plain language. ("Checkout is failing for about half of users.")
2. **Status** — what you're doing right now. ("We've identified a bad deploy and are rolling it back.")
3. **Next update** — when they'll hear from you again. ("Next update in 20 minutes.")

Resist two temptations: don't speculate about root cause to a stakeholder ("might be the database?" — now they're anxious about the wrong thing), and don't promise a resolution time you can't keep. You're trading *certainty about cause* for *certainty about cadence*. A non-technical exec doesn't need to understand the failure; they need to trust that a competent adult is steering and will tell them what changes when it changes. Demonstrating that you can do this — and that you separate the technical fire from the human reassurance — is a strong, concrete signal in an interview.

### The metrics that matter: MTTD and MTTR

You can drown in incident metrics. Two carry most of the weight:

- **MTTD — mean time to detect.** How long the system was misbehaving before anyone knew. High MTTD points at your monitoring and alerting, not your fixing.
- **MTTR — mean time to recover.** How long from detection to service restored. High MTTR points at your runbooks, your mitigation tooling, and your decision speed.

Track them as *trends*, not scorecards. They are not used to grade individuals — that would poison the blameless culture instantly. They're used to ask system questions: "MTTD is creeping up — are our alerts lagging?" "MTTR spiked on database incidents — do we have a tested failover runbook?" (Note: averages hide tail pain; a single 6-hour outage can swamp the mean, so look at the distribution, not just the number.)

### The blameless postmortem

A postmortem is a structured investigation of an incident whose explicit rule is: **examine systems and contributing factors, not people.** Blameless does not mean "no accountability" — it means accountability lands on *the system and the process*, not on the individual who happened to be holding the wire when it sparked.

The reasoning is mechanical, not sentimental. Every serious incident has multiple contributing factors (the bad change, *and* the missing test, *and* the alert that didn't fire, *and* the runbook that was out of date). If you stop at "Dana pushed bad config," you fix nothing — the next person can push bad config just as easily. If you ask "how was it *possible* to push that config without a check catching it?" you find a fix that protects everyone. Blame finds a culprit; blamelessness finds a *cause you can engineer away.* And the payoff compounds: when people aren't afraid, they volunteer the embarrassing detail ("I'd skipped that check before and it was fine") that is often the most important fact in the whole investigation.

The deliverable's value is its **action items** — specific, owned, dated changes to the system. A postmortem with a beautiful narrative and no action items is a diary entry, not an improvement. Many of those action items will be about *paying down toil* (see [L06 — Eliminating toil and automation](./L06-eliminating-toil-and-automation.md)) or *designing out the failure mode* (see [L08 — Designing for failure](./L08-designing-for-failure.md)).

## The workflow (copy this)

When the pager fires:

1. **Acknowledge.** Stop the alert from escalating; signal that a human is on it.
2. **Declare and assess.** Is it real? Assign a severity. Say it out loud / write it down: "Declaring a SEV2, I'm IC."
3. **Communicate first contact.** One short message to stakeholders: impact, that you're on it, when the next update lands. Start the cadence clock.
4. **Mitigate — restore service.** Reach for the reversible levers first: roll back, fail over, flip the flag, scale out, drain the bad node. Do *not* start root-causing while users are down.
5. **Verify recovery.** Confirm metrics are back in their normal band and *staying* there. Resist declaring victory on the first green data point.
6. **Communicate resolution.** "Service is restored as of HH:MM. We'll follow up with a postmortem." Stop the cadence.
7. **Capture the timeline now.** Before memory fades, dump the rough sequence — when it started, when detected, what you tried, what worked.
8. **Schedule the postmortem** within a couple of days, while it's fresh but everyone's slept.

**Solo-engineer adaptation.** When you're the whole team: lean *harder* on mitigation-first, because you don't have a second pair of hands to debug in parallel — a fast rollback buys you the calm to think. Keep a running notes file open from the first minute; you are your own scribe and you *will* forget the order of events. Set a literal timer for stakeholder updates so the cadence doesn't evaporate the moment you get absorbed. And still write the postmortem — a blameless postmortem written by you, for you, is one of the highest-leverage habits a solo founder-engineer can build, because nobody else is going to catch the systemic gaps for you.

For the deeper mechanics — paging policy, escalation chains, severity matrices, runbook structure — see the dedicated [Incident Response deep-dive](../../incident-response/_index.md). For the specific shape these take when a third-party integration is the thing that broke (partner status pages, vendor escalation, contractual SLAs, replay/backfill after an outage), see [Incident response for integrations](../../processes/incident-response-for-integrations/_index.md). This lesson is the umbrella; those are where the detail lives.

## Produce the artifact

Write a **one-page blameless postmortem** for a real incident from your past — or, if you don't have a clean one, a realistic hypothetical from one of your own projects (a PanelOps deploy that took the connector down, a Shell-Phone tunnel that dropped, a database migration that locked a table). Use this template:

```markdown
# Postmortem: <short incident name>

- **Date:** <when it happened>
- **Severity:** <SEV1/2/3>
- **Authors:** <you>
- **Status:** Resolved

## Summary
Two or three sentences a non-technical reader understands.
What broke, who was affected, how long.

## Impact
Concrete: which users / what fraction, what they experienced,
duration, any SLO / error-budget burn.

## Timeline (all times in <tz>)
- HH:MM — Change/event that set it up
- HH:MM — Incident begins (when the system started misbehaving)
- HH:MM — Detected (MTTD = detect − begin)
- HH:MM — Mitigation applied (what you did to stop the bleeding)
- HH:MM — Service restored (MTTR = restore − detect)

## Contributing factors (systems, not people)
- The proximate trigger
- The reason it wasn't caught earlier
- The reason it took as long as it did to detect / recover
Frame every line as "the system allowed X," never "<name> did X."

## What went well
Genuinely — the rollback was fast, the alert fired, the runbook helped.

## What we're changing (action items)
- [ ] <specific change> — owner: <name> — by: <date>
- [ ] ...
Each item must be specific, owned, and dated.
```

Keep it to one page. If you can't fit it on a page, you're narrating instead of investigating. The test of a good postmortem: a teammate who wasn't there could read it, understand what happened, and see exactly what's changing so it doesn't happen again — and nobody reading it feels accused.

## Pitfalls

- **Debugging before mitigating.** The cardinal sin. Users are down while you read logs and form theories. Mitigate first — roll back, fail over — *then* investigate at leisure.
- **Going silent.** No updates feels like progress to you (heads down!) and like abandonment to everyone else. Hold the cadence even when the update is "still working it."
- **Speculating to stakeholders.** Telling a non-technical exec your half-formed root-cause guess creates anxiety about the wrong thing and a promise you may have to walk back. Report impact and status, not theories.
- **Blame leaking into the postmortem.** The moment a name appears next to a mistake, the room gets defensive and the useful facts dry up. Convert every "<person> did X" into "the system allowed X."
- **Postmortem with no action items.** A lovely narrative that changes nothing means you paid for the incident and bought nothing. Action items — specific, owned, dated — are the entire point.
- **Declaring victory too early.** One green data point is not recovery. Watch it hold before you stand down.
- **MTTD/MTTR as a personal scorecard.** Use them to interrogate the system's trend, never to rank engineers — the instant they're used to judge people, the honesty that makes them measurable disappears.
- **No timeline.** Reconstructing "what happened when" days later is guesswork. Capture it live, even as messy timestamped notes.

## Terms used

Incident Commander (IC), MTTD, MTTR, mitigation, severity (SEV), blameless postmortem, contributing factors, action item, cadence, runbook. Definitions in the [dictionary](../dictionary.md).

## Going deeper

- [L04 — Alerting that doesn't lie](./L04-alerting-that-doesnt-lie.md) — detection quality is upstream of MTTD.
- [L02 — SLIs, SLOs & error budgets](./L02-slis-slos-error-budgets.md) — severity and impact are framed against your SLOs.
- [L06 — Eliminating toil and automation](./L06-eliminating-toil-and-automation.md) — where many postmortem action items land.
- [L08 — Designing for failure](./L08-designing-for-failure.md) — designing the failure mode out so the next incident never starts.
- [Incident Response deep-dive](../../incident-response/_index.md) — paging, escalation, severity matrices, runbooks in full.
- [Incident response for integrations](../../processes/incident-response-for-integrations/_index.md) — the third-party / partner-outage variant.
