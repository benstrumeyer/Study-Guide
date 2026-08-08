# Reliability vs. Velocity

> The capstone that integrates the whole ladder. The central SRE tension is shipping fast versus staying up — and the error budget ([./L02-slis-slos-error-budgets.md](./L02-slis-slos-error-budgets.md)) turns it from a recurring fight into a number: budget healthy, ship; budget burned, fix reliability. This lesson teaches the error-budget *policy* (the rule you agree before the crisis), then the first/only-engineer reality: how to stand up *just enough* reliability from zero without gold-plating. For you specifically, reliability is a trust and communication problem as much as a technical one — see [../only-engineer/_index.md](../../only-engineer/_index.md), [../release-management/_index.md](../../release-management/_index.md), and [../processes/_index.md](../../processes/_index.md).

**Tier:** Mastery
**Lesson handle:** reliability-vs-velocity

## Intuition

Every ladder you've climbed so far points at one argument that happens in every engineering org, usually in a hallway, usually with raised voices: *the exec wants the feature shipped this week; someone is worried it'll take the site down.* The feature side has a roadmap and a deadline. The reliability side has a bad feeling and a pager. Both are right. Both lose, because the argument is decided by whoever is more senior, more confident, or more recently burned — not by anything you can write down.

The entire point of SRE is to refuse to have that argument. Not by picking a side — by replacing the argument with a measurement. You already built the measurement in L02: the SLO says how reliable the service must be, and the error budget is the slack between that target and perfection. The budget is a balance. Shipping risky things spends it. The insight that makes this the capstone is that **the budget's balance is the decision.** Budget healthy means you have room to take risks, so ship — fast, even sloppily. Budget burned means you've used up your allowance for failure, so stop adding risk and pay reliability down until it refills.

The argument doesn't go away because someone won. It goes away because there's nothing left to argue about — the number already decided, and everyone agreed in advance to abide by the number. That agreement, written down before anyone is angry, is the **error-budget policy**, and teaching it is the heart of this lesson.

The second half is your actual job. The textbook version of all this assumes a reliability team, a platform, dashboards someone else built. You will be the *first and only* engineer, under a non-technical exec, alongside a Director of Systems who owns the infrastructure. You don't get to build the full SRE apparatus, and you'd be wrong to try — gold-plating reliability nobody asked for is just velocity you set on fire. The skill you need is the opposite of comprehensive: the *pragmatic minimum*, the floor below which you're gambling, and the sequence for adding the rest only as the business earns it.

## What's actually happening

Three things are happening at once, and you have to hold all three.

**1. The tension is real and permanent.** Velocity and reliability genuinely trade off. Every deploy is a risk. Every new feature is more surface area to break. More change per unit time means more incidents per unit time, all else equal. You cannot ship maximally fast *and* be maximally reliable; the laws don't allow it. Anyone who tells you the tension is a false dichotomy is selling something. What SRE offers is not the elimination of the tradeoff but a *governing mechanism* for it.

**2. The error budget is that mechanism — it converts a values fight into an arithmetic fact.** "Are we being too risky?" is a values question, and values questions get decided by status. "Have we spent more than 0.1% of requests on failure this month?" is an arithmetic question, and arithmetic questions get decided by data. The error budget launders a political problem into a numerical one. The exec who wants to ship and the person who wants to slow down are now both pointing at the same dashboard, and the dashboard doesn't have a rank.

**3. The policy is what gives the number teeth.** A balance with no consequences is just a stat. The error-budget policy is the pre-agreed, written-down rule for *what changes about how you work* depending on the balance. The critical property — the one that makes it work at all — is that it's negotiated **before** the crisis. In the calm, you get the exec, the Director of Systems, and yourself to agree: "When the budget is gone, feature work pauses and we fix reliability." You sign that in peacetime. Then when the budget runs out mid-quarter with a launch looming, you are not *asking permission* to slow down — you are *executing a policy the exec already approved.* That difference is everything. It's the difference between "the engineer is being a blocker" and "the policy we all agreed to is doing its job."

A workable error-budget policy has three states. The thresholds are illustrative — you set the real ones with your stakeholders:

- **Budget healthy (say, > 50% remaining):** Ship freely. Take reasonable risks. This is the part people forget — a healthy budget is *permission to go fast*. Unspent budget is not a trophy; it means you're being too cautious and leaving velocity on the table. If you're consistently ending the window with most of the budget unused, your SLO is too loose or you're shipping too slowly — either way it's a finding.
- **Budget low (say, < 25% remaining):** Slow down deliberately. More review on risky changes, no optional migrations or dependency bumps, reliability tickets jump the queue. You're rationing.
- **Budget exhausted (SLO breached for the window):** Feature freeze. Engineering effort redirects to reliability work until the budget recovers. No new feature ships until you're back in the black. This is the teeth, and it only works because it was agreed in advance.

The policy can carry refinements — an exemption process for genuine business-critical launches (with the exec explicitly choosing to spend into the red and owning that choice), a "the freeze is on the team that burned the budget" scoping rule, a hard cap on how long a freeze lasts before it escalates. But the three-state core is the thing. Everything else is detail.

The three-state core, written down as the thing everyone actually signed off on:

```yaml
error_budget_policy:
  slo_target: 0.999
  window_days: 28
  states:
    healthy:   { remaining_pct: ">50",  action: "ship freely" }
    low:       { remaining_pct: "<25",  action: "slow down, reliability jumps the queue" }
    exhausted: { remaining_pct: "<=0",  action: "feature freeze until budget recovers" }
```

Note what the policy does to *your* role. Without it, slowing down is something you advocate for, and advocacy from the only engineer reads as either heroics or obstruction. With it, slowing down is something the *system* does, and you're just the person who reads the gauge out loud. You've moved from "the engineer who's nervous" to "the engineer who runs the instrument." That is the entire reason this discipline exists.

## The workflow (copy this)

This is two workflows braided together: how to run the policy once you have a system, and how to *get* to a system worth running a policy on when you're starting from zero.

**Part A — Establish the policy (do this early, in peacetime).**

1. **Have the SLO first.** You can't budget without a target. If you haven't done L02 for your money-path service, do that before anything here. One SLO is enough to start.
2. **Draft the three-state policy** in plain language — healthy / low / exhausted, with the consequence for each. One page. No jargon the exec can't read.
3. **Negotiate it out loud with the stakeholders who'll be bound by it.** For you that's the non-technical exec (who owns the roadmap and must agree to freezes) and the Director of Systems (who owns the infra the SLO sits on). Get verbal agreement, then get it in writing. The conversation is the artifact; the document just records it.
4. **Agree the exemption path** — how a launch ships even when the budget says no, and who owns that call. Make it the exec's call, explicitly, so spending into the red is a business decision they made, not a corner you cut.
5. **Make the balance legible.** One dashboard the exec can glance at: budget remaining, burn rate, days left in window. If they can't read it without you translating, the policy can't run without you in the room — which defeats the purpose.
6. **Let the number decide, every time.** The first time the budget runs low and the policy bites, *follow it* even though it's inconvenient. The policy's credibility is set by whether you honor it when it costs something. Override it once for convenience and it's dead.

**Part B — Stand up "just enough" reliability from zero (the only-engineer minimum).**

Do these roughly in order. Each rung links to where the depth lives — this is the umbrella sequence, not the manual.

1. **One SLO on the money path.** Not every service — the *one* user journey that, if it breaks, the business notices (checkout, login, the core API call). One indicator (errors or latency), one target, one window. ([./L02-slis-slos-error-budgets.md](./L02-slis-slos-error-budgets.md))
2. **Structured logs + an error tracker.** You cannot fix what you can't see. Structured (queryable) logs and an off-the-shelf error tracker (Sentry-class) catch the long tail of exceptions for near-zero effort. This is the highest-leverage hour you'll spend. ([./L03-observability-metrics-logs-traces.md](./L03-observability-metrics-logs-traces.md))
3. **Symptom-based alerts with runbooks.** Alert on what the *user* feels (errors, latency on the money path), not on causes (CPU, disk). Every alert links to a short runbook so a 3am page is actionable, not a panic. As the only engineer, an alert with no runbook is a cruelty you inflict on future-you. ([./L04-alerting-that-doesnt-lie.md](./L04-alerting-that-doesnt-lie.md))
4. **Tested backups.** Backups you have never restored are a rumor, not a safety net. One real restore drill. This is the cheapest insurance against the unrecoverable disaster, and it's usually the Director of Systems' turf — so *partner* on it, don't reinvent it.
5. **Safe deploys + a rollback you've actually run.** The ability to undo a bad deploy in minutes is worth more than elaborate pre-deploy gating. Make rollback a one-button, rehearsed move. ([../release-management/_index.md](../../release-management/_index.md))
6. **A lightweight incident habit.** Even solo: when something breaks, a blameless note on what happened and one follow-up action. Not a process for its own sake — a way to stop the same fire twice. ([./L05-incident-response-and-postmortems.md](./L05-incident-response-and-postmortems.md))

That's the floor. Below it you're gambling; the business is one bad day from an unrecoverable mess. Notably, that list does *not* include chaos engineering, multi-region failover, distributed tracing, or capacity modeling. Those are real (L07–L09) and you add them *when the business has earned them* — when scale, revenue, or team size makes the next failure mode worth pre-empting. Adding them on day 30 with three users is gold-plating: reliability nobody asked for, paid for in the velocity you didn't have to spare.

**The sequencing rule:** add the next layer when a *specific, plausible failure* would hurt and isn't covered. Not before. "We might someday need multi-region" is not a reason. "A single-AZ outage takes us fully down and we have customers who'd churn over it" is.

## Produce the artifact

Write your **Minimum Viable Reliability plan for a hypothetical first 90 days** as the only engineer under a non-technical exec and a Director of Systems. One page. Concrete, sequenced, defensible out loud. Fill every blank with a real choice:

```
CONTEXT
  The money path (the one journey that must not break): ______________________
  Who owns the infra it runs on: ________ (the Director of Systems)
  Who owns the roadmap / approves freezes: ________ (the exec)

DAYS 0–30  — SEE AND SURVIVE
  [ ] One SLO on the money path:  ____% over a ____-day window  (why this number: ____)
  [ ] Structured logs + error tracker stood up:  tool = ____________
  [ ] Tested backup: last successful *restore* drill date = ________
  Boring-proven tools chosen (and why, vs. building):  ____________________

DAYS 30–60 — REACT WITHOUT PANIC
  [ ] Symptom alerts on the money path:  alert on ____________ (not causes)
  [ ] Each alert has a runbook:  link/location = ____________
  [ ] Safe deploy + rehearsed rollback:  rollback time target = ____ min
  [ ] Error-budget policy drafted (healthy / low / exhausted), one line each:
        healthy:    ______________________________________
        low:        ______________________________________
        exhausted:  ______________________________________

DAYS 60–90 — MAKE IT LEGIBLE & AGREED
  [ ] One dashboard the exec can read unaided:  what's on it = ____________
  [ ] Error-budget policy negotiated OUT LOUD and signed by exec + Director
  [ ] Exemption path agreed (who can spend into the red): ____________
  [ ] Lightweight incident habit in place (blameless note + 1 action)

EXPLICITLY NOT DOING YET (and the signal that would change that)
  ____________________ — add when: ____________________
  ____________________ — add when: ____________________

THE GAPS I'D NAME OUT LOUD (honesty move)
  I have NOT personally owned: ____________________
  I'd partner with the Director of Systems on: ____________________
```

The last two blocks are the ones that separate a senior answer from a junior one. Naming what you're *not* doing — and the specific signal that would change your mind — proves you understand reliability as a cost decision, not a checklist. Naming the gaps in your own experience and the person you'd partner with proves you can be the only engineer without pretending to be a whole team. That honesty is not weakness in this room; it's the exact thing a non-technical exec is desperate to find in their first hire, because it's how they'll know when to trust you and when you'll ask for help.

## Pitfalls

- **Gold-plating reliability nobody asked for.** The signature only-engineer failure mode in the *cautious* direction. Building chaos pipelines, multi-region failover, and distributed tracing for a product with a handful of users is velocity poured down a drain — reliability spend the business never requested and can't yet use. Every hour on premature resilience is an hour not shipping the thing that proves the business. Stop at the floor until a real failure mode justifies the next layer.
- **No reliability floor at all.** The opposite failure, and the more dangerous one, because it's invisible until the bad day. Shipping fast with no SLO, no error tracker, no tested backup, no rollback isn't velocity — it's a loan against trust at a brutal interest rate. The first unrecoverable incident (a restore that doesn't work, a deploy you can't undo) costs you the exec's confidence permanently. Move fast *on top of* the floor, never instead of it.
- **The policy that isn't agreed in advance.** A error-budget policy you wrote but never negotiated out loud is decoration. The whole mechanism depends on the exec having said "yes, freezes are okay" in peacetime. If the first they hear of a freeze is when you invoke it, you're not running a policy — you're just being a blocker with a spreadsheet.
- **Reliability that isn't legible.** If the only person who can read the dashboard is you, then reliability lives in your head, and a non-technical exec experiences it as a black box they have to take on faith. Plain-language tradeoffs and a glanceable dashboard are not nice-to-haves — they're how reliability becomes a shared fact instead of your private opinion. ([../only-engineer/_index.md](../../only-engineer/_index.md))
- **Overriding the budget whenever it's inconvenient.** The first time you let a launch ship into an exhausted budget "just this once" without going through the explicit exemption path, the policy is dead and everyone knows it. Either honor the number or route around it through the agreed exemption — never quietly ignore it.
- **Treating the Director of Systems as a rival instead of a partner.** They own the infra; you own the reliability *contract* on top of it. Reinventing their backups or deploy tooling to prove yourself wastes effort and poisons the relationship. The honest move is to partner on their turf and own the layer that's genuinely yours.
- **Choosing exciting tools over boring proven ones.** As the only engineer, every novel piece of infra is something only you understand and only you can fix at 3am. Boring, proven, managed tools are a reliability strategy, not a compromise. ([../processes/_index.md](../../processes/_index.md))
- **Confusing a quiet pager with a reliable system.** No alerts firing can mean you're stable — or that your alerting is blind. Reliability you haven't measured is a guess. ([./L04-alerting-that-doesnt-lie.md](./L04-alerting-that-doesnt-lie.md))

## Terms used

See [../dictionary.md](../dictionary.md) for full definitions: error budget, error-budget policy, burn rate, SLO, SLI, feature freeze, toil, runbook, blameless postmortem, rollback, money path, golden signals.

## Going deeper

- **The number underneath the policy** — how SLIs, SLOs, and the error budget are actually defined and defended: [./L02-slis-slos-error-budgets.md](./L02-slis-slos-error-budgets.md).
- **Being the only engineer** — the trust, communication, and scope-discipline reality of standing this up solo under a non-technical exec: [../only-engineer/_index.md](../../only-engineer/_index.md).
- **Shipping safely** — the deploy, gating, and rollback mechanics that let you keep velocity high without spending the budget recklessly: [../release-management/_index.md](../../release-management/_index.md).
- **Making it stick as practice** — lightweight processes, tool choices, and on-call habits that keep reliability legible and low-toil: [../processes/_index.md](../../processes/_index.md).
- **The ladder behind this capstone** — why reliability is a feature you budget for ([./L01-reliability-is-a-feature.md](./L01-reliability-is-a-feature.md)), and the failure-design, capacity, and chaos rungs you add *later* as the business earns them ([./L08-designing-for-failure.md](./L08-designing-for-failure.md), [./L07-capacity-planning-and-load.md](./L07-capacity-planning-and-load.md), [./L09-chaos-engineering-resilience-testing.md](./L09-chaos-engineering-resilience-testing.md)).
