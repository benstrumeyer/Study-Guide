# Proration and Plan Changes
> Changing a live subscription mid-cycle means reconciling money already paid against a new price — proration is that reconciliation, done automatically.

**Tier:** 6/10 - Change Handler | **Lesson handle:** `proration-and-plan-changes`

## Intuition

Imagine a tenant paying rent on the 1st of every month. On the 15th, they move from a one-bedroom to a two-bedroom in the same building. Nobody makes them pay two full months of rent, and nobody lets them live in the two-bedroom for free until the 1st. The landlord does math: 15 days of the old rate, plus 15 days of the new rate, netted against what was already paid. That's proration.

Subscriptions have the same problem. A customer paid for a full billing period up front. Partway through, they upgrade, downgrade, add a seat, or remove one. The subscription now has to represent a period where two different "yous" applied — the old plan for some days, the new plan for the rest — and the money has to be trued up without asking the customer to do a manual refund-and-recharge dance.

Everything in this lesson is about handling that seam: the math that splits a period into unequal price segments, the policy decisions about *when* the change takes effect, and the special case of trials, where "already paid" is zero.

## What's actually happening

A subscription's billing cycle defines a period — say, the 1st to the 31st — and the customer was charged (or will be charged) for the *whole* period at the *old* price. When a plan change happens on day 15:

1. **The old plan's unused portion becomes a credit.** Days 15-31 at the old price, which the customer already paid for but won't receive, are credited back.
2. **The new plan's remaining portion becomes a charge.** Days 15-31 at the new price are charged, prorated to that same partial period.
3. **The two net against each other** into a single line item (or a small set of line items) — typically appearing on the next invoice, or charged immediately as a one-off proration invoice, depending on provider configuration and plan direction.

This is proration math, and providers compute it for you — you almost never hand-roll the day-counting yourself. What you *do* own is the policy layer sitting on top of that math:

- **When does the change take effect?** Right now (immediate), or at the end of the current period (scheduled)?
- **Do we prorate at all?** Some plan changes are configured to prorate; others (especially downgrades, or changes between plans with very different structures) are configured not to — the customer just pays the new price starting next cycle.
- **What happens to unused usage-based charges** already accrued this period under the old plan?
- **Is the customer still in a trial?**, in which case there's no "already paid" to prorate against at all.

### Trials are the zero case

A trial subscription has no invoice yet. If a customer upgrades plans *during* a trial, there is nothing to prorate — no money has changed hands. The provider typically just swaps the price and lets the first real invoice, generated when the trial ends, reflect the new plan at full price. The mental model: proration reconciles *money already collected* against a *changed entitlement period*. During a trial, the "already collected" side is zero, so proration collapses to "just apply the new price going forward."

Where trials interact with proration in a way that *does* matter: a customer who upgrades near the end of a trial and whose card fails on the trial-to-paid conversion. That's dunning territory (rung 8), not proration — but it's a common point of confusion, because both involve the transition off a "special" pricing state onto normal recurring billing.

### Immediate vs scheduled: the real design decision

This is the crux of the lesson. Every plan-change UI ultimately answers one question: **does the change happen now, or at the boundary of the current period?**

- **Immediate, prorated (typical for upgrades).** The customer gets the better plan right now, credited for unused old-plan time, charged for the new plan's remaining days. This matches user expectation — if I'm paying more for more capability, I want that capability *now*.
- **Scheduled for period end (typical for downgrades).** The customer keeps what they already paid for until the period they paid for ends, then drops to the cheaper plan at the next cycle. No proration needed, because nothing changes until the boundary the money already lines up with.
- **Immediate, unprorated.** Rare, but exists for plans where the provider or the business decides not to do the math — e.g., "changes take effect immediately, next invoice reflects the new price," accepting a slightly unfair partial period in exchange for simplicity.

Providers let you choose this behavior per change (a proration behavior flag on the update call), not just per plan. That means the *same* subscription can be upgraded immediately-with-proration today and downgraded scheduled-for-period-end tomorrow — it's a choice made at the moment of the mutation, not a fixed property of the price object.

> **Common misconception:** "Proration is a billing detail I can ignore until finance complains." In practice, proration behavior is a *product* decision users feel immediately — an upgrade that doesn't unlock features until next month reads as a bug, and a downgrade that's immediately unprorated (charging a fee refund the user didn't expect) reads as a billing error. Get the entitlement side (rung 5) synced with whichever proration policy you chose, or the account's *access* and its *invoice* will disagree.

### The seat-count special case

Per-seat plans (rung 3) add a wrinkle: seat count can change multiple times within a single period — someone adds three seats Tuesday, removes one Thursday. Providers handle this by tracking quantity changes as a timeline within the period and prorating each segment, or by summing to a single net change at invoice time, depending on configuration. The practical implication for you: don't assume "quantity changed" is a single event you can prorate by hand with `(new_qty - old_qty) * days_remaining / days_in_period`. Let the provider's subscription-item update handle it, and read back what it billed rather than predicting it client-side.

```mermaid
flowchart TD
    A[Customer requests plan change] --> B{Direction?}
    B -->|Upgrade| C{Proration behavior?}
    B -->|Downgrade| D{Proration behavior?}
    C -->|Immediate + prorated| E[Apply now: credit old unused time,\ncharge new remaining time]
    C -->|Immediate, unprorated| F[Apply now: no credit/charge math,\nnew price starts next invoice]
    D -->|Scheduled for period end| G[Apply at next billing cycle boundary,\nno proration needed]
    D -->|Immediate + prorated| E
    E --> H[Update entitlements now]
    F --> H
    G --> I[Keep old entitlements until\ncycle boundary, then update]
```
**The direction of the change (upgrade vs downgrade) usually drives the default policy, but the provider lets you override it per call.**

## The workflow (copy this)

1. **Decide the policy before writing code.** For each plan-change direction (upgrade, downgrade, lateral/seat-change), decide: immediate or scheduled, prorated or not. Write this down as a small table — it's a product decision, not an engineering afterthought.
2. **Call the provider's subscription-update endpoint** with the new price/quantity and the proration behavior flag for that call. Don't try to precompute the credit/charge amounts yourself — pass intent, let the provider return the result.
3. **Read back what the provider actually did.** The response (and/or the resulting invoice or upcoming-invoice preview) tells you the actual line items — credit amount, charge amount, next invoice date. Store what happened, not what you expected to happen.
4. **If you offer a preview ("here's what you'll be charged")**, use the provider's preview/estimate call rather than reimplementing the math. This keeps your UI's promise and the provider's actual invoice from drifting apart.
5. **Update entitlements to match the policy you chose in step 1.** Immediate change → update entitlements now, in the same logical operation (or the webhook handler for the resulting event — see rung 7). Scheduled change → keep old entitlements and let the scheduled change's own event update them at the boundary.
6. **Handle the trial case as a branch, not an afterthought.** Before computing proration, check `is subscription still in trial?` — if yes, skip the credit/charge dance entirely and just swap the price.
7. **Log the before/after price, quantity, and the invoice/credit IDs the provider returns.** Plan changes are one of the most common support-ticket generators ("why was I charged $X") — you want an audit trail without re-deriving it from the provider days later.

## Produce the artifact

Write a one-page **proration policy table** for a hypothetical product with three plans (Free, Pro, Team) where Team is per-seat. Columns: `From -> To`, `Timing (immediate/scheduled)`, `Prorated? (yes/no)`, `Entitlement update timing`, `Rationale (one sentence)`. Include at least these rows: Free→Pro, Pro→Team, Team→Pro, Pro→Free, and a Team seat-count increase. This artifact is the exact document a support or growth team needs to answer "what happens when a customer clicks this button" — and forces you to notice any row where your instinct is "I'm not sure," which is precisely the row that will generate a support ticket in production.

## Pitfalls

- **Computing proration amounts yourself instead of reading them from the provider.** Calendar edge cases (months of different lengths, leap years, timezone-adjacent billing anchors) make hand-rolled proration math a recurring source of off-by-a-few-cents bugs and customer-visible discrepancies. Let the provider do the arithmetic; you supply intent and read results.
- **Updating entitlements before the provider confirms the change succeeded.** If the update call fails (declined card on an immediate-charge upgrade, for instance), and you already flipped the account to the new plan's entitlements optimistically, the account now has access it didn't pay for. Update entitlements from the confirmed result (or the webhook), not from the button click.
- **Treating "scheduled downgrade" as "nothing to do."** A scheduled change still needs to fire *something* at the period boundary — either the provider emits an event when the scheduled change actually applies (handle it) or you're relying on the provider to silently do the right thing on the next invoice with no signal to you, which makes it hard to know when to update entitlements. Confirm which behavior your provider gives you rather than assuming.
- **Forgetting that unprorated immediate changes can look like billing errors.** If a customer upgrades and the change is immediate-but-unprorated, they get new features today but aren't charged until next cycle — which occasionally reads as "did I get this for free?" Conversely, immediate *and* charged-now-in-full (no proration credit for old plan) reads as being double-charged. Both are valid configurations; both need explicit user-facing copy explaining what will appear on the invoice.
- **Ignoring in-flight usage-based charges during a plan change.** If a subscription mixes a flat/seat price with a usage-based component (rung 3's hybrid model) and the plan changes mid-period, ask explicitly: does already-accrued usage this period bill against the old plan's rate or the new one? This isn't automatically obvious and depends on how the provider scopes usage to price versions — verify it for your specific setup rather than assuming.
- **Re-deriving "what plan is this customer on" from raw price history instead of current subscription state.** After several plan changes, don't try to reconstruct current entitlements by replaying every proration event — read the subscription's *current* items/price, which is the provider's source of truth for "what applies right now."

## Terms used

- **Proration** — Splitting a billing period into segments at different prices and calculating a net credit/charge so a mid-period change doesn't require a full refund-and-recharge.
- **Proration behavior** — A flag passed on a subscription-update call telling the provider whether and how to prorate this specific change (e.g., prorate vs don't, invoice immediately vs add to next invoice).
- **Immediate change** — A plan/quantity change that takes effect the moment it's requested, typically paired with proration.
- **Scheduled change** — A plan/quantity change queued to take effect at the next billing cycle boundary, typically without proration since it aligns with a period the customer hasn't paid for yet.
- **Trial** — A subscription state before the first real invoice, during which there's no "already paid" amount to prorate against.
- **Credit** — A negative line item representing unused value from the old plan, applied against the customer's balance or next invoice.
- **Preview/estimate call** — A provider endpoint that computes what a proposed change *would* charge without committing it, used to power "here's what you'll pay" UI.
- **Subscription item** — The line-item-level unit within a subscription (a price + quantity); per-seat quantity changes and hybrid multi-price subscriptions are managed at this granularity.
- **Upgrade / downgrade** — Directional plan changes; providers often (but not always) default proration and timing policy based on this direction, though it remains overridable per call.

## Going deeper

- Read your provider's documentation on subscription update / proration behavior options directly — the exact set of behaviors (e.g., "create prorations," "none," "always invoice") and their defaults are provider-specific and change over provider API versions; don't rely on memory or a blog post for the current flag names and defaults.
- Look at how your provider scopes usage-based charges to a specific price/period when the underlying price changes mid-period — this is one of the more provider-specific and easy-to-get-wrong corners of hybrid pricing plus proration.
- Study your provider's "preview upcoming invoice" style endpoint — building your UI's price-change preview on top of it (rather than reimplementing the math) is the single highest-leverage integration decision in this rung.

## Check yourself

<details><summary>Questions</summary>

1. Why does a trial subscription not need proration when its plan changes?
2. A customer upgrades from Pro to Team mid-period. Should you update their entitlements the moment they click "upgrade," or after the provider confirms the subscription update succeeded? Why?
3. What's the practical difference between "immediate, prorated" and "immediate, unprorated" plan changes, and how might a customer experience each differently?
4. Why is it a bad idea to hand-compute proration credit/charge amounts yourself rather than reading them from the provider's response?
5. For a scheduled (period-end) downgrade, what event or signal do you need in order to know exactly when to flip the account's entitlements to the lower plan?

</details>

<details><summary>Answers</summary>

1. Proration reconciles money already collected against a changed entitlement period. During a trial no invoice has been generated and no money has been collected yet, so there's nothing to net against — the provider just applies the new price going forward, typically reflected on the first real invoice when the trial ends.
2. After confirmation. If you update entitlements optimistically and the update call fails (e.g., a declined card on an immediate-charge upgrade), the account gets access it never successfully paid for. Drive entitlement updates from the confirmed result or the resulting webhook event, not from the UI action.
3. "Immediate, prorated" credits the unused old-plan time and charges the new plan's remaining time, netting to a fair partial-period amount right away. "Immediate, unprorated" changes access right now but doesn't true up the money until the next invoice at the new price. A customer might read the unprorated case as getting new features "for free" this cycle, or be surprised by the jump on their next invoice if they weren't told.
4. Proration math involves calendar edge cases (variable month lengths, billing anchor timing, timezones) that are easy to get subtly wrong by hand, producing customer-visible cent-level discrepancies against what the provider's invoice actually shows. The provider is the source of truth for the money; read its result instead of predicting it.
5. You need whatever signal the provider emits when the scheduled change actually takes effect at the period boundary — typically an event or the next invoice/subscription-update notification — and you flip entitlements in response to that signal, not on a client-side timer or assumption that "it'll just happen."

</details>

## TL;DR

- Proration reconciles money already paid for a period against a plan change that happens partway through it — a credit for old-plan unused time netted against a charge for new-plan remaining time.
- Every plan change is really two decisions: **when** it takes effect (immediate vs scheduled-for-period-end) and **whether** it's prorated — providers let you set both per call, not just per plan.
- Trials collapse proration to a no-op: no invoice yet means nothing to net against, so the new price just applies going forward.
- Never hand-compute proration amounts — pass intent to the provider's update/preview endpoints and read back what it actually charged or credited.
- Update entitlements from confirmed provider state (response or webhook), never optimistically from the button click.
- Seat/quantity changes within a period are handled by the provider's subscription-item mechanics, not by manual day-counting.
- Hybrid plans (flat/seat + usage) raise an extra question at plan-change time: which price does already-accrued usage bill against? Verify, don't assume.
- Mismatched proration policy and entitlement timing is what turns a billing detail into a support ticket — keep them explicitly in sync per plan-change direction.
