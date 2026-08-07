# The Three Lookalikes
> Flags, entitlements, and experiments look identical in code but differ in lifetime and owner.

**Tier:** 3/10 - The Three Lookalikes | **Lesson handle:** `three-lookalikes`

## Intuition

Look at this line of code:

```
if (isEnabled("new-checkout-flow", user)) {
  return renderNewCheckout();
}
```

Now answer, with nothing but that line in front of you: is this a feature being rolled out to 5% of users this week? Is it a premium feature the customer paid for and will have forever? Or is it a randomized A/B test measuring conversion lift?

You cannot tell. The `if` statement is identical in all three cases. The `isEnabled()` call is identical. The boolean is identical. This is the trap: three completely different systems, with completely different owners, completely different lifetimes, and completely different consequences for getting them wrong, all compile down to the same shape of code. A codebase that treats them as one thing accumulates a specific, recognizable kind of mess — and it's the single biggest reason "just use a flag for it" turns into a six-month cleanup project.

This lesson is the sorting hat. By the end you should be able to look at any toggle in a codebase — old or new — and correctly name which of the three it is, in under ten seconds, using three questions.

## What's actually happening

The three lookalikes are:

**Flags** — operational levers *you* (engineering) control to manage the safety of a rollout. A flag exists because deploying code and releasing a feature are two different moments (see Lesson 2), and you want a dial between them. Flags are meant to be temporary. Once the feature is fully rolled out and stable, the flag should be deleted and the code should just... do the thing, unconditionally.

**Entitlements** — permanent business rules describing what a *customer* is allowed to do because of what they pay for (or what plan, seat, or contract they're on). An entitlement isn't "is this feature safe to show yet" — it's "did this customer buy this." Entitlements don't get cleaned up after rollout, because they're not scaffolding around a rollout. They're the product's pricing model, expressed in code, and they live as long as the pricing tier exists.

**Experiments** — flags with a research question attached. An experiment randomly assigns each user to a variant, holds that assignment steady, logs who saw what, and measures the effect on some metric. The toggle looks like a flag, but the point isn't operational safety — it's producing a statistically defensible answer to "does B do better than A." (Lesson 8 goes deep on what "properly" means here.)

The three differ along axes that don't show up in the `if` statement at all:

| Axis | Flag | Entitlement | Experiment |
|---|---|---|---|
| **Why it exists** | De-risk a rollout | Enforce what was purchased | Answer a measurement question |
| **Who decides the value** | Engineering / on-call, via rollout plan | Billing system, from the customer's plan | Randomization algorithm, not a human |
| **Typical lifetime** | Days to weeks | Life of the customer's subscription | Life of the test (weeks), then removed either way |
| **What happens when it's "done"** | Flag deleted, code becomes unconditional | Never "done" — stays as long as tiering exists | Winner is shipped unconditionally, loser's code is deleted |
| **Who owns cleanup** | The engineer who shipped the feature | Nobody deletes it — it's not debt, it's the product | The experimenter / growth team |
| **Where it should live** | Flag service / feature-flag tool | Billing or entitlements service, keyed off plan | Experiment platform (may reuse flag *infrastructure* but not flag *ownership*) |
| **Consequence of confusing it for another kind** | Feature ships to free users who shouldn't have it | Flag debt — a permanent decision hiding as "temporary" scaffolding | No random assignment / no exposure log → the "test" produces a number nobody can trust |

That last row is where real damage happens, so let's walk through both directions of confusion.

**Mistaking an entitlement for a flag.** A team ships "advanced analytics" gated on a flag called `advanced-analytics-enabled`, targeted at users on the Pro plan. It works. Eighteen months later, someone doing flag cleanup (Lesson 9) finds this flag, sees it's been "at 100% for Pro-plan users" forever, concludes it's stale, and deletes it — meaning the code path becomes unconditional, meaning free-tier users now get advanced analytics too. Nobody decided to give away the feature; a flag-hygiene process did, by mistake, because the toggle was never re-labeled as what it actually was: a permanent entitlement wearing a flag's clothing.

**Mistaking a flag for an experiment.** A team wants to know if a new checkout flow increases conversion. They flip a percentage-rollout flag to 50%, watch conversion for a week, see a lift, and ship it. But the flag assignment wasn't sticky per user (some users got reshuffled into a different bucket on every page load), there was no exposure log (no record of which conversions came from users who actually saw the new flow, as opposed to users who were nominally "in" the rollout bucket but never hit the checkout page), and there was no pre-registered success metric. The "lift" they saw might be real, might be noise, might be a weekend effect. It looks exactly like a valid A/B test in the code — same `isEnabled()` call — but it produces a number with no evidentiary weight. That's a flag pretending to be an experiment, and decisions get made on top of it anyway.

**Mistaking an experiment for a flag.** Conversely: an experiment concludes, variant B wins, engineering "keeps the flag around at 100%" instead of deleting it and hard-coding the winning behavior. Now there's a permanent conditional in the code whose only reason for existing was a now-finished measurement question. It's flag debt with extra steps — and worse, six months later nobody can tell from the flag name (`checkout-flow-v2-test`) whether it's still being measured or just forgotten.

The pattern in all three: **the code artifact is silent about which of the three you're dealing with.** The information that disambiguates them — who owns it, why it exists, when it ends — lives entirely in metadata (a name, a description, a ticket, a system of record) that's easy to omit and easy to lose. That's the actual lesson: the danger isn't technical, it's that a runtime `if` gives you zero signal about its own governance, so you have to supply that signal deliberately, every time.

```mermaid
flowchart TD
    A["You find: if (isEnabled('x', user))"] --> B{"Who decided\nthe value, and why?"}
    B -->|"Engineering, for\nrollout safety"| C["FLAG\nTemporary. Owner must\ndelete it after full rollout."]
    B -->|"Billing/plan system,\nfrom what was purchased"| D["ENTITLEMENT\nPermanent. Lives as long\nas the pricing tier does."]
    B -->|"Randomization algorithm,\nto measure an effect"| E["EXPERIMENT\nTemporary. Winner gets\nhard-coded, loser deleted,\nflag removed either way."]
```
**The one question — "who decided this value, and why?" — sorts any toggle into its correct lifetime and owner.**

> **Common misconception:** "If it's implemented with the same flag-service SDK, it's the same kind of thing." False — the *infrastructure* (a flag service that stores keys, targeting rules, and percentages) is commonly shared across all three, because it's convenient plumbing. But shared plumbing does not mean shared ownership, shared lifetime, or shared cleanup rules. A entitlement can be *implemented* using flag-service targeting rules (e.g., "if plan == pro") without *being* a flag in the governance sense — it will never be deleted, and it must not be swept up by flag-cleanup tooling. This distinction — infrastructure vs. governance — is the crux of Lesson 10.

## The workflow (copy this)

Use this three-question sort every time you meet an unfamiliar toggle — in code review, during flag cleanup, or when you're about to add a new one:

1. **"Who decided this value, and why?"**
   - A human on the eng/rollout team, to manage risk during a launch → **flag**.
   - The billing/plan system, based on what the customer bought → **entitlement**.
   - A randomization algorithm, to produce a measurement → **experiment**.

2. **"What happens when the reason for its existence goes away?"**
   - Rollout finishes → flag should be deleted, code becomes unconditional.
   - Customer's plan changes → entitlement value changes, but the *check* never goes away.
   - Test concludes → winner gets hard-coded, loser's code deleted, flag removed.
   - If you can't answer this question about a toggle you're adding, you don't know what kind it is yet — stop and find out before you ship it.

3. **"Where does the value actually live?"**
   - Flag service / feature-flag tool, editable by engineering.
   - Billing / entitlements table, driven by the plan or subscription record — *not* manually flippable by an engineer on a whim.
   - Experiment platform's assignment service, with an exposure log — not a plain on/off switch.

If the answers to these three don't line up (e.g., "engineering decided the value" but "it lives in the billing table forever") you've found a miscategorized toggle — flag that for cleanup before you build anything else on top of it.

## Produce the artifact

Take three toggles from a real or recent project (or invent three plausible ones if you don't have a codebase handy) and run them through the sort. Write one line each in this format:

```
<toggle name> | KIND: <flag/entitlement/experiment> | owner: <who> | dies when: <condition> | lives in: <system>
```

Example:

```
new-onboarding-wizard        | KIND: flag         | owner: growth-eng        | dies when: 100% rollout stable 2 weeks | lives in: flag service
seats-over-10-require-sso    | KIND: entitlement   | owner: billing/plan tier | dies when: never (tier discontinued)   | lives in: billing service
pricing-page-cta-color-test  | KIND: experiment    | owner: growth-analytics  | dies when: test hits significance/deadline | lives in: experiment platform
```

Do this for your three, and for each one, explicitly write what would go wrong if it were miscategorized (treated as one of the other two kinds). That "what would go wrong" sentence is the real deliverable — it's the muscle you're building.

## Pitfalls

- **Naming a toggle after its mechanism, not its purpose.** `pro-features-flag` bakes "flag" into the name of something that is actually an entitlement, guaranteeing someone treats it as flag debt later. Name it for what decides it (`pro-tier-analytics`), not for the tool that implements it.
- **Letting one team's convenience become another team's governance failure.** It's fine for entitlements to be *implemented* on flag-service infrastructure — that's an infra choice, covered in Lesson 10. It is not fine for that infra choice to mean the entitlement shows up in the flag team's "stale flags older than 90 days" report and gets auto-flagged for deletion.
- **Skipping the exposure log because "it's basically already a flag."** If you want a percentage rollout to double as an experiment, you don't get experiment-grade evidence for free — you need sticky assignment and exposure logging on top, or you have a flag with vibes, not a test with results (Lesson 8).
- **Assuming ownership follows the code, not the decision.** The engineer who wrote the `if` statement is not automatically the owner of the toggle's value. For an entitlement, the "owner" of what's true is the billing/plan system — an engineer manually flipping an entitlement flag to unblock a demo is a red flag (pun intended) for exactly the reason this lesson describes: it's the wrong kind of actor deciding a value that's supposed to be decided elsewhere.
- **Forgetting that "temporary" needs an actual expiry, not a vibe.** Both flags and experiments are meant to be temporary, but "temporary" without a date or a triggering condition just means "permanent, later." Lesson 9 covers this in depth — for now, just notice that *only entitlements get to skip having an expiry condition.*

## Terms used

- **Flag** — a temporary, engineering-owned toggle used to de-risk deploying and releasing a feature (Lesson 1, Lesson 2).
- **Entitlement** — a permanent rule, driven by billing/plan data, describing what a specific customer is allowed to use.
- **Experiment** — a temporary, randomized toggle instrumented with exposure logging, used to measure the effect of a change (Lesson 8).
- **Flag service** — the tool/infrastructure (self-hosted or vendor) that stores flag keys, targeting rules, and rollout percentages. Shared plumbing that different *kinds* of toggles can be implemented on top of.
- **Flag debt** — a flag whose reason for existing has passed but which was never removed, leaving a dead-but-still-evaluated branch in the code (Lesson 9).
- **Targeting rule** — a condition (user attribute, plan, region, etc.) that determines which evaluation context gets which value from a toggle (Lesson 5).
- **Exposure log** — a record of which users were actually shown which variant, used to make experiment results attributable and trustworthy (Lesson 8).

## Going deeper

- Re-read Lesson 2 (Deploy vs Release) if the flag side of this distinction feels shaky — this lesson assumes you're solid on why flags exist at all before asking you to distinguish them from their lookalikes.
- Lesson 7 (Entitlements & Packaging) goes deep on why entitlements specifically must not live in a general-purpose flag tool, and what billing-driven evaluation actually looks like.
- Lesson 8 (Experiments & Measurement) covers what "properly randomized, properly measured" requires beyond a simple on/off toggle.
- Lesson 9 (Flag Debt & Cleanup) is the sequel to the "what happens when it's done" column above — it's entirely about the discipline of actually deleting flags and experiments once their reason for existing has passed.
- Lesson 10 (System Architecture) is where the "shared infrastructure, different governance" idea from the misconception callout gets a full architectural treatment — which system of record should own which kind of toggle, and why.

## Check yourself

1. A toggle called `beta-dashboard` is set to `true` for every user whose `signup_date` is before a certain cutoff, and engineering flips it. Six months from now, what should happen to it, and who should make that happen?
2. A toggle called `sso-enabled` is `true` only for accounts on the Enterprise plan, and its value is read from the subscription record, not set manually by an engineer. Should this ever be deleted? Why or why not?
3. A toggle called `search-ranking-v2` randomly assigns 50% of users to a new ranking algorithm and logs which variant each search request used. What's the one component this needs that a plain rollout flag wouldn't, and why does that component matter?
4. Why is "it uses the same flag-service SDK as everything else" not evidence that a toggle should be governed like a flag?
5. You find a flag named `pro-tier-features` in a "flags older than 90 days" cleanup report. Before deleting it, what question must you answer first, and what's the risk if you skip it?

<details><summary>Answers</summary>

1. It's a flag (engineering decided the rollout, based on a launch cohort). Once the beta dashboard is confirmed stable for everyone, the flag should be deleted by the engineer/team that owns the feature, and the code should become unconditional — the `if` should disappear entirely, not just get set to `true` forever.
2. No — it should never be deleted, because it's an entitlement, not a flag. Its value is permanently tied to the pricing tier and will keep changing as accounts upgrade/downgrade to/from Enterprise. "Cleanup" doesn't apply to it; only the pricing model going away would end it.
3. It needs an exposure log (plus sticky, non-reshuffling assignment). A plain rollout flag just needs a percentage; an experiment needs a record of exactly who saw which variant so that outcomes (e.g., conversions) can be correctly attributed to a variant rather than guessed at.
4. Because the flag-service SDK is shared *infrastructure*, not shared *governance*. An entitlement or an experiment can be implemented using the same targeting-rule mechanism as a flag while having a completely different owner, lifetime, and deletion rule. Using the same tool doesn't make two toggles the same kind of thing.
5. You must answer "who decided this value, and why" — specifically, is this actually an entitlement (billing-driven, tied to the Pro plan) that got named/implemented like a flag? If you skip that question and delete it because it's "old," and it's really an entitlement, deleting it makes the gated feature unconditionally available to everyone, including customers who never paid for it.

</details>

## TL;DR

- Flags, entitlements, and experiments compile to the identical `if (isEnabled(...))` shape — the code gives you zero signal about which one you're looking at.
- Ask: "who decided this value, and why?" — engineering for rollout safety (flag), billing/plan for what was purchased (entitlement), a randomization algorithm for measurement (experiment).
- Flags and experiments are meant to be temporary and deleted once their reason for existing ends; entitlements are permanent and never "cleaned up."
- Mistaking an entitlement for a flag → cleanup tooling can accidentally give away a paid feature for free.
- Mistaking a flag for an experiment → decisions get made on numbers with no real statistical backing (no sticky assignment, no exposure log).
- Mistaking an experiment for a flag → the toggle survives past the point where it answered its question, becoming unlabeled flag debt.
- Shared flag-service *infrastructure* does not imply shared *governance* — an entitlement can be implemented with targeting rules and still never be subject to flag cleanup.
- Name toggles after what decides them, not after the mechanism that implements them.
