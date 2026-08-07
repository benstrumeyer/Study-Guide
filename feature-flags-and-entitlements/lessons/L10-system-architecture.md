# System Architecture
> Every toggle in your product belongs in exactly one system — flag service, billing/entitlements, or experiment platform — and mixing them up is how you get outages, revenue leaks, and unreadable analytics.

**Tier:** 10/10 - System Architecture | **Lesson handle:** `system-architecture`

## Intuition

You've now met all three lookalikes individually: flags (Lesson 3), entitlements (Lesson 7), experiments (Lesson 8). Each lesson taught you to recognize one animal in isolation. This lesson is about the zoo — what happens when a real product has all three running at once, evaluated in the same request, sometimes touching the same feature.

Picture a single API request that has to decide: "Should this user see the new dashboard?" Answering that might require checking a release flag (is the dashboard code turned on for anyone yet?), an entitlement (does this customer's plan include the dashboard?), and an experiment assignment (is this user in the treatment group for the new-dashboard-layout test?). Three different systems, three different owners, three different lifetimes, one boolean the frontend actually reads.

The architect's job isn't inventing new mechanics — it's routing. Given a new toggle request, which system does it belong to? Who owns the answer when it's stale? What happens if the systems disagree? What's the safe default if the whole apparatus is down? Get the routing wrong and you end up with entitlement logic buried in a flag service that has no idea what a customer paid for, or a billing system trying to do percentage rollouts, or an experiment silently overridden by an ops kill switch nobody documented.

This is also the lesson where "flag debt" (Lesson 9) becomes an organizational problem instead of an individual one. One engineer forgetting to clean up a flag is a nuisance. A company with three uncoordinated systems, no shared registry, and no evaluation-order convention is a production incident waiting for a trigger.

## What's actually happening

Three systems, three jobs, three owners:

| System | Question it answers | Owner | Lifetime | Source of truth |
|---|---|---|---|---|
| Flag service (e.g. LaunchDarkly, Unleash, homegrown) | "Is this code path active right now, for whom?" | Engineering / on-call | Days to months (should trend to zero) | Flag service config |
| Billing / entitlements system | "Did this customer pay for this?" | Product / billing / finance | Life of the subscription | Subscription record, plan definition |
| Experiment platform | "Which variant is this user assigned, and did we measure it?" | Data science / growth / PM | Duration of the test | Experiment config + assignment log |

These systems should not share a config surface, even though they often share an SDK or a client-side "is this on for this user" call. The unification happens at the evaluation layer, not the storage layer. A feature-flag SDK might expose one `isEnabled(flagKey, context)` call to application code, but underneath, "context" already carries plan, region, and experiment bucket as attributes — the *routing* of who decides the answer for each key still lives in separate systems.

The architectural question to ask for any new toggle: **if this switch disappeared tomorrow, who would notice, and why?**
- If the answer is "engineering, because a rollout would break" — flag service.
- If the answer is "finance, because we'd stop being able to bill for it" — entitlements.
- If the answer is "the data team, because we'd lose our sample" — experiment platform.

If you can't answer that question, you don't yet understand what the toggle is, and building it will produce exactly the kind of lookalike confusion this whole guide has been warning about since Lesson 3.

### Evaluation order and precedence

When a request needs to resolve "should this user see X," the systems typically get consulted in this order, because each one can only *narrow* what the previous one allowed:

1. **Entitlement check first.** Does the plan include this at all? If no, stop — nothing else matters. A customer who didn't pay for the feature doesn't get it regardless of rollout percentage or experiment bucket.
2. **Kill switch / ops flag second.** Is this feature currently disabled globally or for this segment because something is on fire? If yes, stop — safety overrides everything downstream.
3. **Release flag third.** Has this code been released to this user's targeting segment yet?
4. **Experiment assignment last.** Given that the user is entitled, the feature is live, and it's not killed — which variant do they get, and log the exposure.

This order matters because it encodes precedence: paying-for-it beats safety-off beats released-yet beats which-flavor. Get the order backwards — say, checking experiment assignment before entitlement — and you can end up A/B testing a feature against users who never should have seen either variant, contaminating your results with people whose entitlement should have excluded them entirely.

```mermaid
flowchart TD
    A[Request: should user see feature X?] --> B{Entitled?<br/>billing system}
    B -- No --> Z[Off. Stop.]
    B -- Yes --> C{Kill switch active?<br/>flag service, ops}
    C -- Yes --> Z
    C -- No --> D{Release flag on<br/>for this segment?}
    D -- No --> Z
    D -- Yes --> E{In an experiment<br/>for this feature?}
    E -- No --> F[Show default variant]
    E -- Yes --> G[Show assigned variant,<br/>log exposure]
```

**Precedence flows one direction: paying for it and being safe always outrank which experience you get.**

> **Common misconception:** "We have a flag system, so we can build entitlements on top of it and save building a second system." This works for a demo and fails at scale. Entitlements need to survive a flag-service outage (a customer's paid access shouldn't vanish because a third-party SDK timed out), need an audit trail tied to billing events (refunds, downgrades, chargebacks), and need to be queryable by finance without engineering involvement. Flag services are optimized for fast, ephemeral, developer-driven toggles — the opposite operational profile.

### What happens when systems disagree

Real systems fail independently. Design for it:

- **Flag service is down.** Default should be "last known good config" cached locally, or a hardcoded safe default (usually: don't show the new thing). Never let flag-service unavailability mean "show everyone everything" — that's how kill switches become useless exactly when you need them.
- **Billing system is slow or down.** This is the dangerous one, because the naive failure mode is "assume entitled" (revenue leak, could give away paid features free) versus "assume not entitled" (support tickets, angry paying customers locked out). Most teams cache entitlement state aggressively (refreshed on login, on webhook from billing events, or on a short TTL) specifically so a billing-system blip doesn't cascade into a product outage.
- **Experiment platform is down.** Fall back to the control/default variant. An experiment failing open should never take down the feature itself — the experiment is a measurement layer riding on top of a working feature, not a dependency of the feature working.

The general safe-default principle: **rank the systems by how bad it is to fail open vs. fail closed, and default toward the cheaper failure.** Ops kill switches fail closed (off) because "briefly unavailable" is cheaper than "briefly on when it shouldn't be." Entitlements usually fail toward honoring recently-known state rather than hard denial, because locking out a paying customer is a support and trust cost, not just an inconvenience.

### Governance: registries, ownership, expiry

At the individual-flag level (Lesson 9) the discipline is "every flag has an owner and an expiry." At the system level, governance means:

- **A single registry of what exists**, even if the three systems are physically separate. Anyone should be able to answer "what toggles affect checkout" without grep-ing three dashboards and a codebase.
- **A naming convention that encodes type.** Something like `release.checkout-v2`, `ops.checkout-kill`, `exp.checkout-layout-2026q3` isn't cosmetic — it lets a reader infer lifetime and owner from the key alone, which is exactly the ambiguity Lesson 3 warned about.
- **A quarterly (or release-cadence) audit** that walks the flag service specifically hunting for anything that should have graduated to permanent code, been deleted, or been reclassified as an entitlement or experiment that got mistakenly built as a flag.
- **An incident-response runbook** that names, for each system, who has the authority and access to flip it under pressure. During an incident this is not the moment to discover that the person who can hit the kill switch is on vacation and nobody else has permissions.

```mermaid
classDiagram
    class FlagService {
        +release flags
        +ops/kill switches
        +permission flags
        owner: Engineering
        lifetime: days-months
    }
    class BillingSystem {
        +plan entitlements
        +feature packaging
        owner: Product/Billing
        lifetime: subscription life
    }
    class ExperimentPlatform {
        +variant assignment
        +exposure logging
        +metrics
        owner: Data/Growth
        lifetime: test duration
    }
    class EvaluationLayer {
        +resolve(user, feature): decision
    }
    EvaluationLayer --> FlagService : checks kill switch, release
    EvaluationLayer --> BillingSystem : checks entitlement
    EvaluationLayer --> ExperimentPlatform : checks variant
```

**Three independently-owned systems feed one evaluation layer — none of them talks to application code directly.**

## The workflow (copy this)

When a new toggle request comes in ("can we make X configurable / rollout-able / plan-gated"), run it through this decision sequence:

1. **Classify it** using the Lesson 4 taxonomy: release, ops, permission, or experiment. If it doesn't cleanly fit one, that's a signal you're conflating two concerns — split it.
2. **Ask the disappearance question**: "if this switch vanished tomorrow, who notices and why?" Route to the system whose owner would notice.
3. **If it's permission-shaped** ("depends on what they paid for"), it's an entitlement — it does not go in the flag service, even temporarily. Put it in billing/plan config from day one; retrofitting later means migrating live customer state, which is riskier than doing it right the first time.
4. **If it's experiment-shaped** (needs a measured outcome, a control group, statistical read), it goes in the experiment platform, not a bare flag. A flag can *drive* the assignment but the exposure logging and metric definition must live where the analysis happens.
5. **If it's release- or ops-shaped**, it's a flag — but name it with the convention (type prefix, e.g. `release.` / `ops.`) and assign an owner + expiry per Lesson 9's discipline before it ships.
6. **Wire the evaluation order**: entitlement → kill switch → release → experiment. Don't let a later stage run before an earlier one has vetoed.
7. **Define the failure mode for each system explicitly** before launch: what does the feature do if the flag service, billing system, or experiment platform is unreachable at evaluation time? Write it down; don't leave it implicit.
8. **Register it** in the shared toggle inventory (even a spreadsheet counts if that's genuinely all the org has) so it's discoverable outside the code.

## Produce the artifact

Draw the resolution map for a feature you're currently building or maintaining — real or the worked example below. It should show, for one feature, all three systems and the order they're checked in, plus the failure-mode default for each.

**Worked example — a "bulk export" feature:**

```mermaid
flowchart TD
    A[User clicks Export] --> B{Plan includes<br/>bulk export?<br/>Billing system}
    B -- No, or billing<br/>unreachable --> Z1[Hide button.<br/>Fail closed.]
    B -- Yes --> C{ops.export-kill<br/>active?<br/>Flag service}
    C -- Yes, or flag<br/>service unreachable --> Z2[Show maintenance<br/>message. Fail closed.]
    C -- No --> D{release.bulk-export-v2<br/>on for user segment?}
    D -- No --> E[Use export v1<br/>legacy code path]
    D -- Yes --> F{exp.export-format-test<br/>assigned?<br/>Experiment platform}
    F -- Unreachable --> G[Default to CSV,<br/>v2 path, no exposure logged]
    F -- Assigned --> H[Show assigned format,<br/>CSV or Parquet,<br/>log exposure]
```

Write one sentence under each node explaining *why* that system owns that decision — that sentence is the actual deliverable, not the diagram. If you can't write the sentence, you've found a toggle that's misclassified.

## Pitfalls

- **Building entitlement logic as a flag "for now."** It never gets migrated. Six months later billing can't answer "who has access to X" without pinging engineering, and a plan downgrade doesn't actually revoke access because nothing wired the flag to the subscription event.
- **Letting the experiment platform gate access instead of just measuring it.** If an experiment assignment can accidentally grant a paid feature to a free user (because entitlement wasn't checked first), you've turned a measurement tool into an unintended discount.
- **No documented evaluation order.** Two engineers each assume their system is checked first. Neither is wrong on their own; together they produce nondeterministic behavior that only shows up in production under specific timing.
- **Same failure default for every system.** Treating "flag service down" and "billing system down" identically (e.g., both fail open) ignores that one failure mode costs you a support ticket and the other costs you revenue or a compliance problem.
- **No single registry.** When toggles live in three UIs with no shared index, "what's currently affecting checkout" becomes an investigation instead of a lookup — exactly when you need the answer fastest, during an incident.
- **Governance that's all process, no removal.** A quarterly audit that only ever adds rows to a spreadsheet isn't governance, it's inventory. The audit has to have teeth: flags past their expiry get an owner paged, not just flagged (pun intended) for later.
- **Kill switches without tested access.** The runbook says "flip `ops.checkout-kill`" but nobody has verified, recently, that the on-call engineer actually has permissions and knows where the UI is. Discipline that hasn't been rehearsed doesn't exist under pressure.

## Terms used

- **Evaluation layer** — the shared code path (often inside a feature-flag SDK's context object) where all three systems' answers get combined into one decision for a given request; not a fourth storage system, just the merge point.
- **Fail open / fail closed** — whether a system defaults to "on" or "off" when it can't be reached; the right choice differs per system based on which failure is cheaper.
- **Toggle registry** — a discoverable, centralized list of every flag, entitlement, and experiment affecting the product, independent of which underlying system stores each one.
- **Precedence order** — the fixed sequence (entitlement, kill switch, release, experiment) in which the three systems are consulted, so that safety and payment always outrank cosmetic variation.
- **Toggle inventory audit** — a recurring review (not one-time) of all live toggles across systems, checking for expired flags, misclassified toggles, and orphaned owners.

## Going deeper

- Revisit Lesson 4 (Flag Taxonomy) and Lesson 7 (Entitlements & Packaging) side by side — this lesson's routing logic only makes sense once those two axes (lifetime, dynamism, and payer-driven-ness) are solid.
- If your org uses a commercial flag platform (LaunchDarkly, Split, Unleash, etc.), read their docs specifically on "targeting rules" and "prerequisite flags" — most platforms let you chain a release flag on top of an entitlement check inside their own context model, which is one legitimate way to implement the evaluation order above without hand-rolling it.
- Look into how your billing provider (Stripe, Chargebee, Recurly, or a homegrown ledger) emits webhooks on plan change — the reliability of your entitlement cache depends entirely on how promptly and durably you consume those events.
- The concept of "fail open vs. fail closed" is borrowed from security engineering; reading about it in that context (access control system design) sharpens the intuition for why the two failure directions aren't symmetric.

## Check yourself

1. A support ticket says a customer downgraded their plan yesterday but still has access to a premium feature. Which system's failure mode would you investigate first, and why?
2. Why does entitlement get checked before experiment assignment in the evaluation order, rather than the other way around?
3. Your flag service SDK times out during a request. What should the *default* behavior be for a release flag, and why is that different from the default behavior you'd want for an entitlement check?
4. A teammate proposes building a "beta access" toggle directly in the flag service because "it's basically like a rollout." What question would you ask to figure out if that's actually an entitlement in disguise?
5. Why isn't a single unified "toggle database" the right architecture, even though it would simplify the mental model?

<details><summary>Answers</summary>

1. Entitlement/billing system — specifically, whether the plan-downgrade webhook fired and was consumed, and whether the entitlement cache has a TTL that's stale. This is a billing-integration bug, not a flag bug.
2. Because entitlement determines *whether the user should see the feature at all*; experiment assignment only determines *which variant* of a feature they see. Checking experiment first risks assigning (and measuring) users who were never supposed to have access, contaminating results and potentially granting unpaid access.
3. A release flag should fail closed (default to the pre-release behavior) since it's an engineering rollout control and the safe default is "nothing changed." Entitlement checks, by contrast, usually shouldn't hard-fail-closed on a timeout because that risks locking out paying customers over a transient blip — most teams cache last-known entitlement state and serve from cache rather than defaulting to "not entitled."
4. Ask: "If this switch vanished tomorrow, who notices, and would it be because we stopped getting paid for something, or because engineering wanted to change a rollout percentage?" If access maps to what the customer is paying for (or will pay for), it's an entitlement — even if it's currently being tested with a small "beta" cohort, because that cohort maps to a business relationship, not a code-safety concern.
5. Each system has different owners, different failure-cost profiles, different audit/compliance requirements (billing needs financial audit trails; flags need fast developer access; experiments need statistical rigor), and different lifetimes. Merging them into one database either forces one owner to gatekeep everyone else's changes, or strips away the safeguards each domain actually needs (e.g., a fast-moving flag UI with no change-control next to entitlement records that legally need an audit trail).

</details>

## TL;DR

- Route every new toggle by asking: "if this vanished tomorrow, who'd notice, and why?" — that answer picks the system.
- Three systems, three owners, three lifetimes: flag service (engineering, short-lived), billing/entitlements (product/finance, life of subscription), experiment platform (data/growth, test duration).
- Evaluation order matters: entitlement → kill switch → release flag → experiment assignment. Each stage can only narrow, never widen, what the prior stage allowed.
- Design explicit failure-mode defaults per system — they should differ. Kill switches fail closed; release flags fail closed; entitlements usually serve last-known-good state rather than hard-denying paying customers.
- Never build entitlements as "just a flag for now" — the migration cost later exceeds the setup cost now, and billing needs an audit trail flag services don't provide.
- Never let an experiment gate access — it should only select a variant among users already entitled and released to.
- Governance at the system level means a shared discoverable registry, a naming convention encoding type, a recurring audit with real teeth, and a tested incident runbook with verified access.
- A single unified toggle database is the wrong shape — the systems need different owners, controls, and audit properties, not a shared table.
