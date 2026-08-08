# L06 — Error-Budget Policy: Making the Budget Have Teeth

> **A budget nobody acts on is a decoration**: the error-budget policy is the short, pre-signed document that turns the number into a governance mechanism — healthy means ship freely, low means slow down and review, exhausted means freeze features until reliability is restored.

**Tier:** Intermediate  ·  **Lesson handle:** A one-page tiered error-budget policy with healthy/low/exhausted thresholds and actions, a named enforcing owner, an emergency escape hatch, and the sentence that gets product to pre-sign it.

---

## Intuition

Picture the last time your city ran a fire drill. Nobody invented the evacuation route while the smoke alarm was going off. Somebody — weeks earlier, with coffee in hand and zero adrenaline — walked the corridors, drew arrows on a map, decided which stairwell to use and which to avoid, taped a laminated sheet to every door, and got the building manager to initial it. When the alarm sounded, nobody deliberated. They followed the sheet.

The error-budget policy is that laminated sheet for your reliability budget.

You already know from Rung 5 that the SLO produces an error budget — a finite pool of allowed failure measured over a rolling window. You know the budget converts the SLO from a passive measurement into a permission system: while budget remains, you have permission to take risk; when it runs out, you do not. That's a beautiful idea. But ideas don't stop deploys. Agreements do.

Here is what happens in organizations that track the error budget but never write the policy. The budget is at thirty percent remaining — clearly stressed. A product manager walks in on Monday with a launch that has been on the roadmap for two months, and the launch absolutely must happen on Thursday. The on-call engineer knows this is a bad idea. The product manager knows the budget exists but also knows the company is counting on that launch. Both people are smart, both are acting in good faith, and they are about to have an argument where the loudest voice or the highest title wins. The budget number is displayed on a dashboard in the background. Nobody is actually using it to govern the decision. It is theater.

Now imagine the same Monday, same thirty percent, same two people — but now there is a laminated sheet on the metaphorical wall. It says: "Below thirty-three percent remaining: risky changes require explicit SRE sign-off and a rollback plan verified before merge." That conversation is completely different. Neither person invented that rule in the heat of the moment. They both agreed to it three months ago in a planning meeting when the budget was full and nobody had skin in the game. The engineer isn't being obstinate. The product manager isn't being reckless. They are both just following the sheet they both signed.

That is the entire lesson. The rest is detail.

---

## What's actually happening

### Why "pre-agreed" is the only kind that works

Human beings are terrible at negotiating rules in the middle of a crisis. Every cognitive bias we carry — loss aversion, sunk-cost thinking, social pressure, the desire to not disappoint someone who is visibly stressed — conspires to override our cooler judgment. A launch that has cost six engineer-months of work is on the line. The error budget is at eight percent remaining. A reasonable-sounding voice says "we'll monitor it closely and roll back immediately if anything goes wrong." That sounds prudent in the moment. It usually isn't: the rollback plan wasn't verified, the monitoring coverage isn't adequate, and "monitor closely" means different things to different people.

The policy short-circuits this. It was written when the budget was at one hundred percent and the stakes were theoretical. Both engineering and product were able to negotiate the thresholds fairly, because neither side had a live launch hanging in the balance. The policy that emerges from that calm conversation reflects everyone's actual values. The policy negotiated at eleven PM before a launch reflects whoever had more political capital that night.

This is not a cynical observation — it's a structural one. The policy's power comes entirely from being pre-agreed. A policy written during the incident is not a policy; it is a capitulation dressed up in policy language.

### The three tiers: what changes at each threshold

Most effective policies use three tiers named by their relationship to the budget, not by arbitrary numbers. "Healthy," "low," and "exhausted" communicate meaning faster than "tier one, tier two, tier three," and the names survive translation across teams.

**Healthy** means a meaningful fraction of the budget remains — commonly somewhere in the top half, though the exact threshold is a team decision anchored to your window length and deployment frequency. In this tier, normal engineering velocity applies. Features ship, experiments run, risky deploys are accepted with normal review. The point of the healthy tier is to give an explicit green light, not just an absence of red. Teams that only define restrictions end up treating the budget like a trip wire rather than a governance tool.

**Low** means the budget has been meaningfully consumed but the SLO has not yet been breached. The budget has real work left to do, but the runway is narrowing. In this tier, the response is not a freeze — it is friction. Risky changes (large schema migrations, sweeping dependency upgrades, new features with significant surface area, anything that has caused incidents in the past) get additional scrutiny: a mandatory SRE review, a verified rollback plan, a communication plan for if the change degrades. Reliability work gets bumped up in priority — the team should be investigating why the budget was consumed this fast and addressing root causes. The low tier is the conversation, not the confrontation.

**Exhausted** means the SLO has been breached — or is imminent, depending on how you define your threshold. The error budget is gone. There is no more mathematical permission to take reliability risk. In this tier, the policy calls for a feature freeze: no new features, no risky changes, all engineering effort focused on reliability until the budget recovers to the low threshold. This is the tier that makes engineers nervous about product pushback, and it is the tier that makes the pre-sign-off essential. Product signed the policy knowing that a freeze is the consequence of exhaustion. That signature is the reason the engineer can say "we agreed to this" rather than "I'm blocking your launch."

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Low: budget drops below healthy threshold
    Low --> Exhausted: SLO breached, budget hits zero
    Low --> Healthy: budget recovers above threshold
    Exhausted --> Low: budget recovers to low threshold<br/>AND owner declares freeze lifted
    Exhausted --> Exhausted: escape hatch change ships -<br/>security fix or in-progress outage mitigation
```

*The budget is in exactly one tier at a time, and only the named owner's declaration — not the number alone — moves it out of Exhausted.*

### How the tiers dissolve the dev-versus-ops conflict

The classic dysfunction goes like this: developers want to ship, operators want stability, and the two groups are structurally at odds. Every deployment decision becomes a negotiation between those interests, with no neutral arbiter. The error budget policy introduces a neutral arbiter: the number.

"Should we ship this?" becomes "what does the policy say at this budget level?" That is a completely different conversation. It doesn't require either side to back down from a position — it requires both sides to look at a third thing they both agreed describes reality. The developer who is frustrated by a freeze isn't being told their work is bad; they're being told the shared number that both teams agreed governs deployments says the budget is exhausted. The operator who wants to slow down isn't exercising veto power over product decisions; they're reporting that the shared number crossed the threshold that both teams agreed triggers the freeze.

This only works if both engineering and product signed the policy. An engineering-only policy is a wish. A policy signed by product has organizational weight.

### Thresholds: anchored to measurement, not intuition

A common mistake is picking round-number thresholds with no relationship to historical data. "We freeze when we've used fifty percent of the budget" sounds reasonable until you realize your deployment cadence is fast enough that you routinely use forty-five percent in a week of normal operations, meaning you'd trigger the low tier almost constantly even during stable periods.

Effective thresholds are anchored to measurement: look at historical budget consumption during periods you considered good reliability months, and set the healthy-to-low threshold at a point that rarely triggers during those periods. Look at periods you considered bad, and confirm the thresholds would have triggered then. The exact percentages are less important than being calibrated to your actual system behavior.

Whatever thresholds you choose, define them precisely in the policy. "We've used a lot of budget" is not a threshold. "Budget remaining falls below thirty-three percent" is a threshold. If two people reading the policy could disagree about whether a threshold has been crossed, the threshold is underspecified.

### The escape hatch: keeping the policy from becoming a roadblock

A feature freeze that prevents a critical security patch from shipping is not a reliability policy — it's a liability. Every error-budget policy needs an explicit escape hatch defining the narrow category of changes that ship regardless of tier.

The escape hatch is not "important things." Every launch looks important to someone. The escape hatch covers two categories:

Security fixes where the vulnerability poses live risk to users or data, and leaving it unpatched is more dangerous than shipping during a freeze. The decision to invoke the escape hatch for a security fix is not optional — it is what any reasonable engineer would do and the policy should acknowledge it rather than leave it as an awkward exception.

Genuine operational emergencies where the alternative to shipping is service loss worse than the current state. This includes emergency rollbacks, hotfixes for outages already in progress, and changes that are required to keep the service from total failure.

The escape hatch is emphatically not for "we really want to ship this feature" or "the stakeholders are counting on this" or "we already announced this to customers." If the policy allows those exceptions, it is not a policy — it is a suggestion box.

Write the escape hatch into the policy explicitly: "The following categories of change are exempt from the feature freeze: (a) security fixes addressing active vulnerabilities; (b) emergency mitigations for in-progress outages. Invoking the escape hatch requires the policy owner to be notified within one hour."

### The named owner: the policy needs a human, not a process

A policy enforced by nobody is theater. There must be one named role — not a team, not a committee, a role with a specific on-call person filling it at any given time — that has both the responsibility and the organizational authority to call a freeze and hold it.

In many organizations this is a staff or principal SRE, the engineering manager of the service, or the tech lead. The specific title matters less than two things: the person has organizational standing to say "we are in a freeze" and have it stick, and the person is reachable. An owner who is traveling internationally for two weeks during which the budget is exhausted and nobody can invoke the freeze is not a policy — it is a governance gap.

The policy should name the role (not the individual — people change roles) and how to reach the current person in that role. "The service's on-call SRE lead is the policy owner; reach them via the on-call rotation channel." If the owner is unreachable, the policy should specify a backup.

### The exit criteria: how you get out of a freeze

A freeze with no exit criteria is a trap. Teams that have been frozen for unclear reasons lose morale, lose trust in the policy, and eventually start working around it. The policy must specify what "back in the black" means: what budget level must be recovered before the freeze lifts, and over what window that recovery is measured.

The exit criterion is usually returning to the low-tier threshold: the freeze triggered at exhaustion, and it lifts when the budget recovers to the low threshold. This means the exit is symmetric with the entry — you enter the low tier on the way down, exit the freeze on the way up. That symmetry makes the policy easier to reason about and harder to game.

The exit also requires the owner to make an explicit call that the freeze is lifted. The budget recovering doesn't automatically resume normal velocity — the owner reviews the situation, confirms the root causes of the budget burn have been addressed or at least identified, and then announces the lift. Automatic exits create the impression that the budget managing itself is good enough, which undermines the policy's governance function.

---

## The workflow (copy this)

1. **Pull your historical data.** Before writing a single word of policy, look at twelve months of error-budget consumption. Identify which months were operationally healthy, which were stressful, and which involved significant outages. You want thresholds that would have been quiet during healthy months and loud during bad ones.

2. **Draft the three tiers with provisional thresholds.** Start with: healthy (above X%), low (Y% to X%), exhausted (below Y%). Calibrate X and Y using the historical data from step 1. Write one sentence for each tier describing the observable condition and two to four sentences describing what changes under that tier.

3. **Define the escape hatch categories explicitly.** Write the specific, narrow list of change types that are exempt from the freeze tier. Resist the urge to add "other critical changes at the owner's discretion" — that clause will swallow the policy.

4. **Name the policy owner role and the backup.** Identify the role by title and specify how to reach the current occupant. Name the backup in case the primary is unavailable. Write this directly into the policy document.

5. **Write the exit criteria.** Specify the budget level that lifts the freeze, the measurement window used to verify recovery, and the requirement for an explicit owner declaration.

6. **Get pre-sign-off from engineering and product.** Schedule a thirty-minute review with the engineering lead and product owner. Walk through the thresholds with historical context. The goal is a signed acknowledgment from both parties that the policy governs deployment decisions. Get this in writing — a comment in a shared doc, a Slack acknowledgment in a durable channel, an email. Oral agreements are invisible six months later.

7. **Publish the policy visibly.** Put it in your team wiki, link it from your service's runbook, and link it from the dashboard where the error budget is displayed. The policy must be findable at 2 AM without knowing where to look.

8. **Review annually or after any incident where you felt the policy failed you.** Thresholds calibrated to last year's deployment cadence may be wrong this year. The policy is a living document, not a contract carved in stone.

---

## Produce the artifact

The one-page error-budget policy. Copy this template and fill in the bracketed sections:

```markdown
# Error-Budget Policy: [Service Name]

**Last reviewed:** [Date]  
**Owner role:** [Title of enforcing role]  
**Owner contact:** [How to reach the current owner, e.g., on-call channel]  
**Backup owner:** [Role and contact for when the primary is unreachable]  
**Signed by (Engineering):** [Name / Role / Date]  
**Signed by (Product):** [Name / Role / Date]

---

## SLO Reference

- **SLO:** [e.g., 99.9% of valid requests succeed within 500 ms, measured over a 28-day rolling window]
- **Budget window:** [e.g., 28 days rolling]
- **Total allowed failures:** [compute from SLO + traffic volume if known, or express as % of events]

---

## Tier Definitions

### Tier 1 — Healthy (Budget remaining: above [X]%)

Normal engineering velocity applies. Features ship, experiments run, risky changes are
accepted through the standard review process. The budget is healthy enough to absorb
normal deployment risk.

### Tier 2 — Low (Budget remaining: [Y]% to [X]%)

**Triggered actions:**
- Risky changes (schema migrations, large dependency upgrades, new features with broad
  surface area, changes with recent incident history) require explicit sign-off from the
  policy owner and a verified rollback plan before merging.
- At least one reliability improvement (incident follow-up, toil reduction, monitoring
  coverage gap) must be in active progress.
- Policy owner notifies product/business of budget status at start of each week.

### Tier 3 — Exhausted (Budget remaining: below [Y]%)

**Feature freeze is in effect.**

- No new features, experiments, or risky changes until the budget recovers to Tier 2.
- All engineering bandwidth prioritized on reliability: root cause investigation,
  mitigations, monitoring improvements.
- Policy owner calls the freeze explicitly and notifies all stakeholders within [time,
  e.g., two hours].
- Weekly sync between engineering lead and product to review recovery progress.

---

## Escape Hatch

The following change types are **exempt** from the Tier 3 freeze and may ship at any budget level:

1. Security fixes addressing an active vulnerability that poses live risk to user data
   or system integrity.
2. Emergency mitigations for outages currently in progress where shipping the change
   reduces ongoing user impact.

Invoking the escape hatch **requires**:
- Policy owner notification within one hour of the decision.
- A brief written record of why the escape hatch applies (one paragraph, posted to the
  incident channel or team wiki within 24 hours).

The escape hatch does **not** cover: roadmap features, business-critical launches, or
changes described as "low risk." If there is any doubt, it does not qualify.

---

## Exit Criteria

The freeze lifts when:

1. The error budget recovers above [Y]% on the [28-day rolling] window.
2. The policy owner reviews the recovery and makes an explicit declaration that the
   freeze is lifted, confirming that known root causes of the budget burn have been
   addressed or have active remediation work in progress.

Budget recovery alone does not lift the freeze. The owner declaration is required.

---

## Policy Review Schedule

This policy is reviewed annually and after any incident in which the policy was invoked
or should have been invoked but wasn't. Thresholds may be adjusted based on updated
historical data; any threshold change requires re-sign-off from both Engineering and
Product.
```

---

## Pitfalls

**Pitfall 1: No policy at all — "we use judgment"**
The tell: every deployment decision involving reliability is a negotiation. Engineers feel like they're always fighting the same battle. Launches that "everyone knew were risky" keep happening anyway.
Fix: draft the policy in the next planning meeting. Use the template above with placeholder thresholds. Even a rough first version is infinitely better than no version — it gives both sides something to edit rather than something to invent from scratch mid-incident.

**Pitfall 2: Policy exists but product never signed it**
The tell: the policy is in the engineering wiki. The product manager has never seen it. The first time the freeze is invoked, it feels to product like a unilateral engineering veto.
Fix: the sign-off step is not optional. If product won't sign, you don't have a policy — you have an engineering preference dressed up as a policy. If you can't get sign-off, escalate: the inability to agree on the policy during a calm planning meeting predicts a worse conversation during an incident.

**Pitfall 3: Negotiating thresholds during the incident**
The tell: the error budget is visibly depleted, a launch is planned for tomorrow, and someone says "let's look at the policy and see if we should adjust the thresholds given the circumstances."
Fix: treat the policy as frozen during incidents and launches. Any threshold adjustments happen during the next scheduled review, not while the budget is under pressure. Write this explicitly into the policy: "Thresholds are not adjusted mid-window except through the full review process."

**Pitfall 4: No named owner, so nobody enforces it**
The tell: the freeze threshold is crossed. Everyone can see it on the dashboard. Deploys continue. Somebody assumed someone else would call the freeze.
Fix: the owner role must be a single role with a current occupant, not "the team" or "engineering leadership in general." If your organization has an on-call rotation, the primary on-call SRE or the SRE manager is a natural owner. Put the name (of the role, not the person) in the policy document alongside the contact method.

**Pitfall 5: No escape hatch, so the policy creates a security problem**
The tell: a critical vulnerability is disclosed. The budget is at zero percent. Someone discovers that the policy, as written, prevents shipping the patch. Engineering and legal are now having a tense conversation while a known vulnerability is live.
Fix: write the escape hatch before you need it. The two categories — live security vulnerabilities and in-progress outage mitigations — are narrow enough that they don't undermine the policy but broad enough to cover the cases where the policy would otherwise cause harm.

**Pitfall 6: Thresholds so loose the freeze never triggers**
The tell: the "exhausted" threshold is set at zero percent remaining. The policy technically calls for a freeze only when every single allowed failure event has been spent. In practice, the budget is regularly at two percent for weeks at a time with no tier change.
Fix: calibrate thresholds using historical data as described in the workflow. If the freeze has never triggered in twelve months despite periods of clear reliability stress, the thresholds are set wrong. A policy that never activates provides no governance.

**Pitfall 7: Freeze with no exit criteria, so the team stays frozen indefinitely**
The tell: the freeze was called three weeks ago. The budget has been recovering for ten days. Nobody has officially lifted it. Engineers are starting to do shadow deploys to work around the freeze. Morale is visibly declining.
Fix: write explicit exit criteria including both the budget recovery threshold and the owner's explicit declaration. When the criteria are met, the owner should proactively declare the lift with a brief written note to stakeholders. Make the lift a small ceremony — it signals that the system is working and acknowledges the team's reliability work.

---

## Terms used

- **Error budget**: The complement of the SLO target expressed as allowed failure — the finite pool of unreliability the service is permitted to exhibit over the measurement window before the SLO is breached.

- **Budget consumption**: The portion of the error budget spent so far in the current measurement window, expressed as a fraction of the total allowed failure or as a percentage of budget used.

- **Budget remaining**: The error budget not yet consumed — total allowed failure minus failure that has already occurred. When this reaches zero, the SLO has been breached.

- **Error-budget policy**: A short, pre-agreed written document defining what engineering and product teams will do as a function of how much error budget remains. Establishes tiers, thresholds, actions, owner, and escape hatch.

- **Budget tier (healthy/low/exhausted)**: One of the named threshold bands in the error-budget policy. Healthy indicates normal velocity; low indicates heightened review and reliability focus; exhausted indicates a feature freeze.

- **Feature freeze**: The state triggered when the error budget is exhausted, during which no new features or risky changes ship and all engineering effort is redirected to reliability recovery.

- **Escape hatch**: An explicit, narrow provision in the error-budget policy naming the categories of change (typically security fixes and in-progress outage mitigations) that are exempt from the feature freeze.

- **Policy owner**: The named role (and its current occupant) who has organizational authority to declare a freeze, lift a freeze, and enforce the policy's provisions. Must be a single role, not a committee.

- **Dev-versus-ops conflict**: The structural tension between development teams (incentivized toward shipping velocity) and operations teams (incentivized toward stability), which the error-budget policy resolves by replacing opinion with shared measurement.

- **Velocity vs reliability tradeoff**: The fundamental tension between the rate at which software is changed and deployed and the stability and predictability of the resulting system. The error budget quantifies how much of this tradeoff the team is allowed to make in a given window.

- **SLO (Service Level Objective)**: The internally-set reliability target for a service — the percentage of good events the service aims to deliver over a defined measurement window. The source from which the error budget is derived.

- **Rolling window**: A measurement window that moves forward continuously in time, always spanning the most recent N days, rather than resetting at calendar boundaries.

- **Reliability program**: The broader organizational practice of setting SLOs, tracking SLIs, maintaining error-budget policies, alerting, on-call, and postmortems — the full suite of practices that make reliability a managed property rather than an emergent one.

---

## Going deeper

**Read:** The SRE Workbook (Google, free online) dedicates a chapter to error-budget policies and includes real policy templates that various Google teams have used. The chapter called "Implementing SLOs" covers the negotiation dynamics in more depth than this lesson can.

**Practice:** Run a tabletop exercise with your team. Present three historical scenarios — one where the budget was healthy, one where it was low, one where it was exhausted — and ask everyone to write down independently what they would have done. Compare answers. If they diverge, you have calibration work to do before you need the policy to actually work.

**Practice:** Take your current deployment calendar for the last quarter and retroactively apply your draft policy thresholds to it. How many times would the freeze have triggered? How many times would it have triggered and you would have overridden it anyway? That override count tells you either that your thresholds are too tight or that you have cultural work to do before the policy has real teeth.

**Bridge to Rung 7:** The policy tells you what the team does as the budget depletes. But it doesn't tell you when to wake a human up at 3 AM. Rung 7 answers that question: it establishes that pages should fire on user-facing symptoms, not on causes, and introduces the four-part test (urgent, actionable, requiring judgment, high impact) that distinguishes a true page from a log line masquerading as one. With budget and policy in place, you now have the governance framework that alerts will feed into — which makes understanding why and how to alert on symptoms all the more important.
