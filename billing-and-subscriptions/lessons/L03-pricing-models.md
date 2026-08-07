# Pricing Models
> Flat, per-seat, usage, tiered, and hybrid pricing are different answers to "what quantity are we billing," and the provider's price object is where that answer becomes code.

**Tier:** 3/10 - Price Shaper | **Lesson handle:** `pricing-models`

## Intuition

A pricing page is a sales artifact. It's three or four boxes with a headline number, a list of checkmarks, and a "Contact us" link for the biggest tier. Someone in marketing built it to make the product easy to buy. Nobody built it to be easy to implement.

Your job is to take that page and turn it into objects the provider can bill against — without losing the shape of what was promised. This is harder than it sounds because pricing pages lie by omission. "$49/month" doesn't say whether that's per account or per seat. "Usage-based" doesn't say whether usage is metered per API call, per GB, or per something you haven't defined an event for yet. "Custom pricing" means a human is going to type numbers into a dashboard that don't exist as a public price ID.

The core skill in this lesson is translation: every box on the pricing page becomes one or more **price** objects in the provider, attached to a **product**, and your subscription logic references those objects by ID — never by re-deriving the dollar amount yourself.

## What's actually happening

Recall from Lesson 2 that the provider owns three tiers of object: **products** (the thing being sold, e.g. "Pro Plan"), **prices** (a specific way to charge for that product — amount, currency, interval, and billing scheme), and **subscriptions** (a customer attached to one or more prices, running on a cycle). Lesson 3 lives entirely inside the **price** object, because that's where "how much" and "for what quantity" get defined.

A price object needs to answer four questions:

1. **What's the unit?** A flat monthly fee, a seat, an API call, a gigabyte, a support ticket.
2. **What's the billing scheme?** Per-unit (multiply quantity by a fixed rate) or tiered (the rate changes as quantity crosses thresholds).
3. **When does the amount get set?** At subscription time (flat, seat) or after the billing period closes (usage, because you don't know the quantity until the period is over).
4. **Is it standalone or does it stack with other prices?** A subscription can hold more than one price — a hybrid plan is usually a flat "platform fee" price plus a usage price, both attached to the same subscription.

That fourth point is the one people miss. Providers don't have a "hybrid pricing" price *type*. Hybrid pricing is an *emergent property* of a subscription holding two prices at once. There's no special object to reach for — you just attach a flat price and a metered price to the same subscription, and the invoice sums both line items.

### Flat pricing

One product, one price, `usage_type: licensed` (or equivalent — "not metered"), fixed amount, fixed interval. The subscription has quantity 1. This is the simplest case and the one most engineers over-build for, because it feels like there should be more to it. There isn't. If your product only sells "the whole app for $X/month," you need exactly one price object per plan tier (Starter, Pro, Enterprise), and the subscription just points at whichever one the customer picked.

### Per-seat pricing

Still a licensed (non-metered) price, but now the subscription's **quantity** field matters. Quantity = number of seats. When a seat is added, you don't create a new price — you update the subscription's quantity, and the provider prorates the difference (proration is Lesson 6's territory; for now, just know the quantity field is what moves).

The trap: "seat" is a business concept, not a provider concept. The provider only knows quantity is an integer. *Your* system has to define what a seat is — an invited user? An active user in the last 30 days? A named license regardless of activity? — and keep the subscription's quantity in sync with your own count of seats. If your app lets someone add a teammate without going through a code path that also calls the provider's "update subscription quantity" endpoint, the two numbers drift and you either underbill or lock out a paying seat.

### Usage-based pricing

`usage_type: metered`. There is no fixed amount at subscription time — the subscription just says "this customer is on this metered price," and the amount is computed at the end of the billing period from reported usage. This requires a **billing scheme**:

- **Per-unit**: every unit costs the same, e.g. a flat rate per API call.
- **Tiered — graduated**: the first N units cost one rate, the next M units cost a different (usually lower) rate, and so on — like a graduated income tax. Total cost is the sum across tiers.
- **Tiered — volume**: whichever tier the *total* quantity lands in determines the rate for *all* units. Crossing a threshold changes the price of everything, not just the marginal units.

Graduated vs. volume tiering is the single most common "wait, why is the invoice wrong" bug in usage billing, because the two produce very different totals for the same quantity, and it's easy to configure the wrong one or to compute an internal estimate assuming the other. Always confirm which scheme a given tiered price uses before writing any code that predicts an invoice total (e.g., a "current usage cost" widget in your app) — if you guess, you will eventually guess wrong.

Usage pricing depends on **metering** (capturing and reporting usage events), which is Lesson 9. For this lesson, the only thing that matters is: usage pricing is a price object with no fixed amount, waiting for reported quantity.

### Hybrid pricing

A subscription with more than one price attached: typically a flat platform/base fee (licensed) plus one or more metered prices (usage). Example shape: "$99/month includes the platform, plus $0.01 per API call over 10,000." That's two prices on one subscription — a licensed price at $99, and a metered price with a tiered (or per-unit, with an included-quantity offset if the provider supports it) scheme for the overage.

Per-seat and usage can also combine — "$20/seat/month plus $0.02 per generated report" — same principle: multiple price objects, one subscription, one invoice with multiple line items.

```mermaid
graph TD
    PP["Pricing page tier"] --> Q{"What varies the bill?"}
    Q -->|"Nothing — one price for everyone"| Flat["Flat: 1 licensed price, qty fixed at 1"]
    Q -->|"Number of users"| Seat["Per-seat: 1 licensed price, qty = seat count"]
    Q -->|"Amount consumed"| Usage["Usage: 1 metered price, per-unit or tiered scheme"]
    Q -->|"Base fee AND consumption"| Hybrid["Hybrid: licensed price + metered price, same subscription"]
```
**Takeaway: the pricing-page tier maps to a count of price objects, not a single formula — figure out what actually varies the bill before you touch the provider's dashboard.**

> **Common misconception:** "Tiered pricing" and "hybrid pricing" are not the same thing, and "usage-based" doesn't imply "no fixed fee." Tiered describes how a *single* metered price's rate changes with quantity. Hybrid describes a subscription made of *multiple* prices, at least one of which is often flat. A plan can be tiered and not hybrid (pure usage, rate steps up with volume) or hybrid and not tiered (flat fee + straight per-unit overage, no steps).

## The workflow (copy this)

1. **List every pricing-page tier and, for each, every line that changes the bill.** Not "what does it cost" — what makes the cost different from a flat number. A checkbox feature that's included/excluded isn't pricing, it's entitlements (Lesson 5). Only quantity-driven cost belongs here.
2. **For each cost-driver, classify it**: fixed (same every period) → licensed price. Counted, provider-tracked (seats) → licensed price with variable quantity. Counted, event-tracked (API calls, GB, jobs run) → metered price.
3. **For metered drivers, pick the billing scheme**: per-unit if the rate never changes with volume; graduated or volume tiered if the pricing page shows step-downs (or step-ups) at thresholds. Write down which — don't leave it implicit.
4. **Create one product per plan concept** (not per price — "Pro Plan" is a product; monthly and annual variants of Pro are two prices on that one product).
5. **Create one price object per cost-driver per plan**, referencing the product. A hybrid plan gets multiple prices under the same product.
6. **Record the provider's price ID in your own DB**, mapped to your internal plan/tier identifier. Never hardcode a price ID in application code that a marketing/ops person might need to change — and never let your app compute a dollar amount itself; it should only ever pass price IDs and quantities to the provider and treat the provider's returned invoice as the source of truth for the number.
7. **Write a test subscription against each price combination** (flat, seat at qty 2+, usage with at least two tiers if tiered) and inspect the resulting invoice line items before shipping — confirm the shape matches what the pricing page promised.

## Produce the artifact

Take your own product's pricing page (or a hypothetical SaaS pricing page if you don't have one) and produce a **pricing-to-price-object map**: a table with one row per pricing-page tier, columns for plan name, cost-drivers identified, price type (licensed/metered) per driver, billing scheme (flat/per-unit/graduated/volume) per driver, and the number of provider price objects that tier requires. Add one row at the bottom for a hypothetical hybrid tier you invent (base fee + one usage dimension) to prove you can reason about a case not on the original page. This artifact is what you'd hand to whoever configures the provider dashboard — it should be unambiguous enough that they don't have to ask you follow-up questions.

## Pitfalls

- **Treating "seat" as self-evident.** Define it in writing (active user? invited user? named license?) before wiring subscription quantity to anything. This is a business decision, not a technical one, and it needs to be made once, deliberately, not implicitly by whichever engineer wrote the invite flow.
- **Confusing graduated and volume tiering.** They produce different totals for identical usage. If you build any UI that shows a customer their projected or current cost, verify the scheme against the actual price object configuration, not against your intuition of how tiers "should" work.
- **Computing prices client-side or in application code.** The moment your code contains a formula like `quantity * rate`, you've created a second source of truth that will drift from whatever the provider actually charges (rate changes, currency rounding, tax). Display estimates if you must, but label them as estimates, and let the provider's invoice be final.
- **One price object per customer instead of per plan.** If sales negotiates a custom discount, that's a coupon/discount object applied to a subscription, not a new price object cloned for that one customer. Cloning prices per customer makes the price list impossible to audit and impossible to change globally.
- **Forgetting that annual vs. monthly is a separate price object**, not a flag on one price. "Pro Monthly" and "Pro Annual" are two distinct price objects under the same product, each with its own ID, its own interval, and often its own effective per-unit rate (annual plans are commonly discounted).
- **Not versioning prices when the number on the pricing page changes.** Existing subscribers are usually meant to keep their original rate (grandfathering) unless you explicitly migrate them. That means the old price object needs to stay archived-but-referenceable, and a new price object gets created for new signups — you don't edit the amount on an existing price object that active subscriptions already reference.

## Terms used

- **Product** — the sellable concept (e.g., "Pro Plan"); has no price of its own, only prices attached to it.
- **Price object** — a specific way to charge for a product: amount (or metered scheme), currency, interval, billing scheme.
- **Licensed / non-metered price** — fixed amount per billing cycle, optionally multiplied by a quantity field on the subscription (used for flat and per-seat pricing).
- **Metered price** — amount computed after the billing period closes, based on reported usage quantity (used for usage-based pricing).
- **Billing scheme** — how a metered price's rate relates to quantity: per-unit (flat rate), graduated tiers (rate steps apply to their portion of quantity), volume tiers (one rate applies to all quantity based on which tier the total falls in).
- **Quantity** — the multiplier on a licensed price (seat count) or the reported consumption on a metered price (usage count); lives on the subscription for licensed prices, reported separately for metered ones.
- **Hybrid pricing** — a subscription holding two or more price objects simultaneously (commonly one licensed + one or more metered), so a single invoice sums multiple line items.
- **Grandfathering** — keeping existing subscribers on an older (often cheaper) price object after the pricing page changes, by not migrating their subscription to the new price.

## Going deeper

- Read your chosen provider's documentation on billing schemes for metered prices specifically — confirm current terminology and exactly how graduated vs. volume tiers are configured, since exact field names and defaults are the kind of detail this lesson deliberately keeps qualitative.
- Look at three real SaaS pricing pages you use personally and try the workflow above on each one before building anything — you'll find at least one page where the cost-driver isn't stated clearly enough to model, which is itself a useful lesson about what pricing pages leave for engineering to figure out.
- Skim ahead to Lesson 6 (Proration and Plan Changes) to see why the distinction between "quantity on the subscription" (seats) and "quantity reported per period" (usage) matters even more once a customer changes plans mid-cycle.

## Check yourself

<details>
<summary>Questions</summary>

1. A pricing page says "$15/user/month, plus $0.05 per 1,000 API calls over the included quota." How many price objects does this plan need at minimum, and what type is each?
2. What's the difference between graduated and volume tiering, in terms of what happens to the *marginal* unit when a threshold is crossed?
3. Why shouldn't your application code compute the dollar amount a customer owes, even for a simple flat plan?
4. A pricing page changes its Pro plan from $29/month to $39/month. What should happen to existing Pro subscribers' price object, and why shouldn't you just edit the existing price object's amount?
5. Is "per-seat" pricing metered or licensed, and what field on the subscription drives the amount?

</summary>
<details>
<summary>Answers</summary>

1. Two, minimum: one licensed price at $15/user/month (quantity = seat count) and one metered price for the API-call overage, likely per-unit or tiered depending on how the "included quota" is implemented (sometimes modeled as a tier with a zero-cost first bracket). This is a hybrid plan.
2. Graduated: only the units *within* each tier's range are charged at that tier's rate — crossing a threshold only changes the rate on units above it. Volume: crossing a threshold changes the rate applied to *all* units in the total, including ones that were already below the threshold.
3. Because the provider is the source of truth for money — rates, currency conversion, rounding, discounts, and tax can all affect the real amount, and a locally computed number will eventually diverge from what's actually invoiced, creating a two-truths problem before the money even changes hands.
4. A new price object should be created for the new $39/month rate; existing subscribers stay attached to the original $29 price object (grandfathered) unless you deliberately migrate them. Editing the existing price object's amount would silently change what current subscribers are charged, which is rarely the intent and can violate what they agreed to.
5. Licensed (non-metered) — it's a fixed rate per unit, not consumption-based. The subscription's **quantity** field (seat count) drives the total amount, and the provider multiplies quantity by the per-seat rate.

</details>
</details>

## TL;DR

- A pricing-page tier maps to one or more **price objects** attached to a **product** — never to a formula in your code.
- **Flat**: one licensed price, quantity fixed at 1.
- **Per-seat**: one licensed price, quantity = seat count you define and keep in sync with the provider.
- **Usage**: one metered price, amount computed after the period closes from reported quantity; pick per-unit, graduated, or volume tiering deliberately.
- **Hybrid**: multiple prices (typically one licensed + one or more metered) on the same subscription; the invoice sums the line items — there's no separate "hybrid" object type.
- Graduated and volume tiering produce different totals for the same usage — know which one is configured before predicting a bill.
- "Seat" is a business definition you must write down; the provider only knows an integer quantity.
- Never compute dollar amounts yourself — pass price IDs and quantities to the provider, treat its invoice as final.
- Pricing changes get new price objects; existing subscribers stay grandfathered on the old one unless migrated on purpose.
