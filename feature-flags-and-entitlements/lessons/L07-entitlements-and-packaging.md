# Entitlements & Packaging
> Entitlements are permanent business rules from what the customer pays for, and they live in the billing/plan system, not the flag tool.

**Tier:** 7/10 - Entitlements & Packaging | **Lesson handle:** `entitlements-and-packaging`

## Intuition

Picture two switches on the same feature — say, "advanced reporting."

Switch one is flipped by an engineer during a rollout: 10% of users this week, 50% next week, 100% once nothing breaks. Switch one gets deleted from the codebase the day it reaches 100%. Nobody outside engineering cares that it existed.

Switch two is flipped by whether a customer's invoice includes the Enterprise line item. It never gets deleted — it is the enforcement mechanism for a business promise made in a sales contract. It can be flipped a thousand times over a customer's five-year lifetime as they upgrade, downgrade, or lapse. Finance cares about it. Sales cares about it. Support cares about it when a customer calls asking why a feature vanished.

Both switches, in the code that reads them, might look identical: `if (isEnabled("advanced-reporting", context))`. That similarity is the trap. Lesson 3 named this collision — flags, entitlements, and experiments look alike in code but differ in lifetime and owner. This lesson is about entitlements specifically: what makes them different in kind, not just in duration, and why putting one in the wrong system quietly breaks your business.

The one-sentence test: **if the answer to "should this be on?" depends on a contract, not a rollout plan, it's an entitlement.**

## What's actually happening

An entitlement answers a question with legal and financial weight: *what did this customer buy, and are they still paying for it?* That question has properties no flag-rollout system was built to handle well:

**It must survive a deploy service outage.** If your flag evaluation service goes down, a release flag failing open or closed for a few minutes is an inconvenience. An entitlement failing open means you just gave away a paid feature for free to everyone; failing closed means every paying Enterprise customer suddenly loses functionality they're contractually owed — a support and trust crisis, not a bug ticket.

**It must be auditable by non-engineers.** When a customer disputes a bill or asks "why don't I have SSO," support and finance need to look up *the* answer — not query a flag-targeting rule engine that an engineer wrote for a different purpose and might change next sprint. The system of record has to be legible to people who don't read code.

**It changes on business events, not deploy events.** A flag changes when an engineer decides to ramp a rollout. An entitlement changes when a customer signs a contract, upgrades a plan, misses a payment, or churns. Those triggers come from a billing system, a CRM, or a self-serve upgrade flow — not from a feature-flag dashboard.

**It has no expiry by design.** Every other flag type in this guide (Lesson 4) has a natural end state: release flags graduate to 100% and get deleted; ops flags stay dormant as safety valves; experiment flags end when the test concludes. An entitlement for "Enterprise tier" doesn't expire — it persists as long as the customer's subscription does, which could be years. Lesson 9's flag-debt discipline (every flag needs an owner and an expiry) doesn't apply to entitlements, because "expiry" isn't a bug for them, it's the wrong frame entirely.

**It's the plan's job, not engineering's.** A product manager or account exec decides what's in the Starter, Pro, and Enterprise tiers. That decision lives in a pricing/packaging spreadsheet before it ever touches code. The system that enforces it — the billing or entitlement service — is downstream of that business decision, not a peer to your flag-rollout tooling.

The architectural consequence: entitlements should be evaluated from a **plan/subscription record**, keyed by customer or account, sourced from your billing system (or a dedicated entitlements service that billing feeds). Flags, by contrast, are keyed by rollout percentage or explicit user/segment overrides, sourced from a flag service. They can *look* the same at the call site, but they should never be *stored* in the same table, using the same "owner" field, with the same "delete when done" lifecycle.

> **Common misconception:** "We already have a flag system with per-user targeting — I'll just add a rule like `if plan == enterprise` and call it done." This conflates the *mechanism* (a boolean check) with the *system of record*. The moment you do this, your plan definitions live in two places: the billing system's source of truth and a targeting rule buried in flag config. They will drift. A customer downgrades in billing; nobody updates the flag rule; they keep the feature for free. Worse, when finance asks "list every customer entitled to SSO," they can't query your flag tool for that — it was built to answer "who's in the 25% rollout," not "who's paying for this."

Here's the shape of the confusion, and the fix:

```mermaid
flowchart TD
    Q["Should this be on for this user?"]
    Q --> D1{"Driven by a deploy/rollout decision engineering controls?"}
    D1 -->|Yes| FLAG["Flag service\n(percentage, targeting, kill switch)"]
    D1 -->|No| D2{"Driven by what they're paying for?"}
    D2 -->|Yes| ENT["Billing / plan system\n(entitlement, keyed by account)"]
    D2 -->|No| D3{"Driven by a measured test with a control group?"}
    D3 -->|Yes| EXP["Experiment platform\n(assignment + metrics)"]
    D3 -->|No| RECHECK["Re-examine — you likely have\ntwo concerns tangled together"]
```
**One takeaway: the question "should this be on?" always has exactly one true owner — deploy-safety, payment, or measurement — and the answer tells you which system should hold the switch.**

Note the fourth branch. In practice, real features often *do* tangle two concerns — a feature is both being progressively rolled out **and** gated by plan. That's not a contradiction; it means you need two separate checks composed together, not one flag doing both jobs. We'll cover exactly that composition in the workflow below.

## The workflow (copy this)

Use this when you're about to gate a feature and need to decide where the switch lives, or when you're auditing existing code for a flag that's secretly doing entitlement work.

1. **Ask who changes the switch and why.** List the actual trigger events: "engineer ramps rollout to 50%," "customer upgrades to Pro in the billing portal," "ops flips a kill switch during an incident." If the triggers are business/contract events, it's an entitlement question.

2. **Ask who needs to query the current state without reading code.** If support, finance, or sales need a legible answer ("is Acme Corp entitled to SSO right now?"), that state must live somewhere they — or a tool they use — can query directly. Flag-service dashboards built for engineers rarely satisfy this.

3. **Identify the system of record.** For entitlements this is almost always your billing/subscription platform (in-house or third-party) or a dedicated entitlements service fed by billing events. It is keyed by **account or organization**, not by individual user ID with ad-hoc segment rules.

4. **Write the check as a plan lookup, not a flag lookup.** Something like `hasEntitlement(account, "advanced-reporting")` backed by the account's current subscription tier — not `isFlagEnabled("advanced-reporting", userContext)` backed by a targeting rule.

5. **If the feature genuinely needs both a rollout AND a plan gate, compose two checks — don't merge them into one flag.** Example: you're launching advanced reporting as an Enterprise-tier feature, but you also want to roll it out gradually to Enterprise customers in case of bugs.

```mermaid
sequenceDiagram
    participant U as Request
    participant F as Flag service
    participant B as Billing/entitlement service
    participant A as Application

    U->>A: Request advanced-reporting
    A->>B: hasEntitlement(account, "advanced-reporting")
    B-->>A: false (not on Enterprise plan)
    A-->>U: Feature hidden (entitlement gate fails first)

    Note over A: Different request, Enterprise account
    U->>A: Request advanced-reporting
    A->>B: hasEntitlement(account, "advanced-reporting")
    B-->>A: true
    A->>F: isFlagEnabled("advanced-reporting-rollout", context)
    F-->>A: false (not yet in rollout cohort)
    A-->>U: Feature hidden (paid for it, rollout hasn't reached them)
```
**One takeaway: check the entitlement first (cheap, stable, rarely false) and the rollout flag second (temporary, gets deleted after 100%) — never fuse them into a single toggle.**

6. **Delete the rollout flag when the release finishes; never delete the entitlement check.** After advanced-reporting is fully shipped, the `advanced-reporting-rollout` release flag goes away per Lesson 9's cleanup discipline. The `hasEntitlement(account, "advanced-reporting")` call stays in the codebase permanently — it's not debt, it's the product's packaging logic.

7. **Verify: can someone answer "who has access to X and why" from the billing system alone, with zero code archaeology?** If yes, you've placed the entitlement correctly. If the honest answer requires reading flag-targeting rules or grepping code for hardcoded plan checks, it's in the wrong place.

## Produce the artifact

Take one real (or realistic) feature from your own product that varies by plan tier — something like "CSV export," "SSO," "audit log retention," or "API rate limit." Produce a short **entitlement decision note**, in your own docs or notebook, with these fields:

- **Feature name:**
- **Which plan tiers include it?** (e.g., Pro and Enterprise, not Starter)
- **Trigger events that change access:** upgrade, downgrade, trial expiry, payment failure, seat count change — whatever applies
- **System of record:** name the actual system (Stripe metadata, an internal `subscriptions` table, an entitlements microservice, etc.) — not "the flag tool"
- **Query path for support/finance:** how would a non-engineer confirm a specific customer's access right now?
- **Is there also a rollout component?** If this feature is mid-launch, name the separate rollout flag and confirm it's tracked for deletion (tie back to Lesson 9's expiry discipline) independently of the entitlement.

Writing this down for even one feature forces the distinction to become concrete instead of theoretical — and it's the exact note you'd want on hand the first time support asks "why does this customer have access to a feature they didn't pay for."

## Pitfalls

- **Encoding plan tiers as flag-targeting rules.** `if (segment == "enterprise")` inside your flag tool feels convenient because the tooling is already there — but now plan logic is defined in two places (billing's source of truth and the flag rule) and they *will* drift.
- **Letting engineers self-serve entitlement changes.** If any engineer can flip a customer's access via the flag dashboard, you've built an unaudited backdoor around your billing system. Entitlement changes should flow from billing events, not ad-hoc dashboard clicks.
- **Applying flag-cleanup discipline to entitlements.** Don't schedule an entitlement check for deletion the way you would a release flag — it has no natural expiry. Trying to "clean it up" as debt is a category error.
- **Forgetting the downgrade/churn path.** Teams often wire up "customer upgrades → feature turns on" and forget "customer downgrades or payment fails → feature turns off." An entitlement system that only grants and never revokes isn't enforcing the contract, it's just handing out free upgrades.
- **No fail-safe default when the billing system is unreachable.** Decide explicitly: does a billing outage fail features open (customer keeps access, you eat some risk) or closed (customer loses access, support gets angry calls)? For most paid features, failing open briefly is the safer business call than punishing a paying customer for your outage — but this must be a deliberate choice, not an accident of whatever the code happens to do when a call times out.
- **Free trials modeled as flags instead of time-bounded entitlements.** A trial is still an entitlement — "entitled until date X" — not a release flag. It belongs in billing/subscription state, with the expiry as a first-class field, not as a flag someone remembers to turn off manually.
- **One flag doing double duty for rollout and plan-gating.** Covered above, but common enough to repeat: if you can't cleanly answer "would we ever want these two conditions to differ" (yes — you'd want a beta Enterprise customer to *not* get the feature yet during a risky rollout), they need to be separate checks.

## Terms used

- **Entitlement** — A permanent (or contract-duration) grant of access to a feature, derived from what a customer is paying for, enforced by the billing/plan system.
- **Plan/tier** — A named bundle of entitlements sold as a unit (e.g., Starter, Pro, Enterprise).
- **System of record** — The one authoritative source for a given piece of state; for entitlements, this is the billing/subscription platform, not the flag service.
- **Seat-based / usage-based entitlement** — Variants where access depends on quantity (number of seats, API calls) rather than a simple on/off, but the ownership principle is identical: billing owns it.
- **Fail-open / fail-closed** — What a system does by default when it can't reach the authority it depends on (here: the entitlement service). A deliberate choice, not a default to leave unexamined.
- **Rollout flag** — The release-type flag (Lesson 4) that may coexist with an entitlement check on the same feature but is a separate, temporary switch.

## Going deeper

- Revisit Lesson 3 (The Three Lookalikes) for the broader ownership/lifetime distinction this lesson specializes into entitlements specifically.
- Revisit Lesson 4 (The Flag Taxonomy) to see why "permission" flags in that taxonomy are the closest flag-shaped thing to an entitlement — and why even those are usually better modeled as entitlements once they're tied to paid tiers rather than to individual admin-granted permissions.
- Lesson 9 (Flag Debt & Cleanup) is the mirror image of this lesson: it's about disciplined deletion of temporary flags, precisely the discipline that does *not* apply to entitlements.
- Lesson 10 (System Architecture) will return to this decision point as one instance of the general "which system owns this switch" judgment call, alongside ops flags and experiments.
- If your product uses a third-party billing platform (Stripe, Chargebee, Orb, or similar), look into whether it exposes plan/entitlement metadata directly — many do, which can save you from building a bespoke entitlements service for a straightforward SaaS packaging model.

## Check yourself

<details>
<summary>Q1. A teammate proposes adding `if (customer.plan === "enterprise")` directly inside your flag-targeting rules, since the flag tool already supports custom attributes. What's the risk, and what would you propose instead?</summary>

The risk is that plan logic now has two sources of truth: the billing system's actual subscription record and the flag rule. They can drift — a customer downgrades in billing, but nobody updates the flag rule, so they keep paid access for free (or vice versa: they upgrade but the flag rule wasn't updated, so they're wrongly denied). Propose instead that the check be a lookup against the billing/entitlement system (`hasEntitlement(account, feature)`), not a rule inside the flag tool.
</details>

<details>
<summary>Q2. Why doesn't the "every flag needs an expiry" discipline from Lesson 9 apply to entitlement checks?</summary>

Because entitlements don't have a natural end state the way release flags do. A release flag ramps to 100% and then gets deleted — its job is done. An entitlement check for "Enterprise tier has advanced reporting" stays relevant as long as the plan exists and customers subscribe to it, which could be years. Treating it as debt to clean up is a category error — it's part of the product's permanent packaging logic, not a rollout artifact.
</details>

<details>
<summary>Q3. A feature is being rolled out gradually AND is Enterprise-only. Should this be one flag with both conditions baked in, or two separate checks? Why?</summary>

Two separate checks: an entitlement lookup (`hasEntitlement(account, feature)`) and a separate rollout flag (`isFlagEnabled("feature-rollout", context)`). They have different owners, different lifetimes, and different triggers — plan changes vs. deploy-safety ramping. Fusing them means you can't express real scenarios like "this Enterprise customer paid for it but hasn't reached the rollout cohort yet," and when the rollout finishes, you'd have no clean way to delete just the rollout portion without also risking the entitlement logic.
</details>

<details>
<summary>Q4. Why should a billing-outage fail-open/fail-closed decision be made deliberately rather than left to whatever the code happens to do?</summary>

Because the two failure modes have very different business consequences and neither is obviously "safe" by default. Failing open during an outage means paying customers keep access (low risk, minor revenue leak for the outage window); failing closed means paying customers suddenly lose a feature they're contractually owed, which generates support escalations and erodes trust. Which is worse depends on the feature and the business — it should be an explicit, documented decision, not an accident of a try/catch someone wrote without thinking about it.
</details>

<details>
<summary>Q5. Support asks: "Does Acme Corp currently have access to SSO, and since when?" What does a correctly-architected entitlement system let you do to answer that, that a flag-only system doesn't?</summary>

A correctly-architected entitlement system lets you query the billing/subscription system of record directly — by account — and get a legible answer with history, without touching code or engineering. A flag-only system, built for percentage rollouts and engineer-defined targeting segments, typically has no clean "since when" audit trail tied to a contract, and answering the question would require someone who understands the flag-targeting rules to reverse-engineer intent from code.
</details>

## TL;DR

- An entitlement answers "what did this customer pay for?" — a business/contract question, not a deploy-safety question.
- Entitlements are permanent (plan-duration), auditable by non-engineers, and triggered by billing events (upgrade, downgrade, churn, payment failure) — not by engineers ramping a rollout.
- The system of record for entitlements is the billing/subscription platform (or a dedicated entitlements service fed by it), keyed by account — never the flag-targeting tool.
- Flags and entitlements can look identical at the call site (`if (check(...))`) but must never share storage, ownership, or lifecycle.
- If a feature needs both a plan gate and a progressive rollout, compose two separate checks — entitlement first, rollout flag second — don't merge them into one toggle.
- Rollout flags get deleted at 100%; entitlement checks do not — applying flag-debt cleanup discipline to entitlements is a category error.
- Decide explicitly whether entitlement checks fail open or closed on a billing-system outage; don't leave it to accident.
- Trials are entitlements with an expiry date, not flags someone remembers to turn off.
- The audit test: can support or finance answer "does this customer have access, and why" from the billing system alone, with no code reading required?
