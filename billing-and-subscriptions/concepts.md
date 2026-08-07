# Billing & Subscriptions — The Route Up

> Ten rungs from "what even is a subscription?" to architecting a billing system that keeps a payment provider and your own database honest with each other. The spine of the whole guide: **the provider owns the money-truth, your database owns the access-truth, webhooks are the channel that syncs them, and reconciliation is the safety net for when the channel fails.** Idempotency and webhook handling are load-bearing — everything above rung 7 assumes them. Every fee, rate, and retry schedule here is described structurally, never invented — real numbers come from your provider's dashboard and your accountant, not from this guide. Each rung assumes only the rungs below it.

## Rung 1 — Access Grantor
**Concepts:** subscription vs one-time purchase; "selling access over time" as the core mental shift; the vocabulary — customer, plan/product, subscription, invoice, payment/charge; why recurring revenue changes the code (state that lives for years, charges that happen without a human clicking buy); the three ongoing questions a billing system answers — who is allowed in, what do we charge them, did the money actually arrive.

**Handle:** *A sale is a moment; a subscription is a relationship — you're not shipping a box, you're keeping a door unlocked.*

Lesson: [L01 — Recurring vs One-Time](./lessons/L01-recurring-vs-one-time.md)

## Rung 2 — Boundary Keeper
**Concepts:** the provider boundary (Stripe-shaped); why raw card numbers never touch your servers and what PCI scope means at a glance; the provider object model — Customer, Product, Price, Subscription, Invoice, PaymentMethod, PaymentIntent/Charge — and which object owns which fact; test mode vs live mode and API keys; the load-bearing rule that **the provider is the source of truth for money and your DB is a mirror**.

**Handle:** *You don't hold the money or the card — you hold a pointer to them. The provider is the vault; your database is the index card that says which vault box is whose.*

Lesson: [L02 — The Provider Boundary](./lessons/L02-the-provider-boundary.md)

## Rung 3 — Price Shaper
**Concepts:** the pricing models — flat/fixed, per-seat (per-unit), usage/metered, tiered (graduated vs volume), and hybrid (base + usage); mapping a real pricing page onto provider Product and Price objects with quantities; recurring interval (monthly/annual) and currency; why price objects are treated as immutable (create-new-and-migrate, not edit-in-place); the gap between the pricing you *sell* and the price objects you *configure*.

**Handle:** *The pricing page is marketing; the price objects are plumbing — your job is the faithful translation between them, and prices are written in ink, not pencil.*

Lesson: [L03 — Pricing Models](./lessons/L03-pricing-models.md)

## Rung 4 — Lifecycle Tracker
**Concepts:** subscription states (trialing, active, past_due, incomplete, paused, canceled) and the transitions between them; the billing cycle and billing anchor (what "renews on the 3rd" schedules); the invoice lifecycle (draft → open → paid, or → void / uncollectible); renewal as an automatic recurring invoice; cancel-immediately vs cancel-at-period-end and what each does to access.

**Handle:** *A subscription is a state machine that bills itself — learn the states and the arrows, and most "weird billing bugs" become just an unexpected transition.*

Lesson: [L04 — The Subscription Lifecycle](./lessons/L04-subscription-lifecycle.md)

## Rung 5 — Entitlement Deriver
**Concepts:** entitlements as "what this account may do," derived from its plan; why entitlement derivation and enforcement live in **your** system, not the provider's; caching entitlement state locally so access checks are a local read, not a live provider call per request; the two-truths model — plan (money-truth, provider) vs entitlements (access-truth, your DB) — and the two failure directions when they drift (paying customer locked out; churned customer still using premium); feature limits and quotas as entitlement data.

**Handle:** *The provider knows what they paid for; only you know what that unlocks — entitlements are the translation of a plan into a set of open doors, and that translation is yours to own.*

Lesson: [L05 — Entitlements](./lessons/L05-entitlements.md)

## Rung 6 — Change Handler
**Concepts:** mutating a live subscription; proration explained (credit the unused time, charge the new prorated time) with a hand-worked mid-cycle upgrade; upgrades vs downgrades and immediate-vs-scheduled changes; when *not* to prorate; trials (card-required vs no-card, trial length, behavior at trial end, trial → paid conversion); coupons and discounts as adjustments layered on an invoice without altering the underlying price; billing-anchor shifts when a plan changes.

**Handle:** *Changing a plan mid-cycle is a fair-settlement problem — give back what they didn't use, charge for what they now will, and pick your moment: now, or at the next renewal.*

Lesson: [L06 — Proration and Plan Changes](./lessons/L06-proration-and-plan-changes.md)

## Rung 7 — Webhook Wrangler
**Concepts:** why billing is event-driven and asynchronous, and why your own API call's response is not the final word (the truth arrives later, as an event); webhook delivery semantics — at-least-once, out-of-order, duplicated; signature verification before trusting any payload; idempotent event handling (apply each event's effect exactly once) via an idempotency key or a processed-events table; idempotency keys on outbound write requests too; reacting to events (e.g. invoice paid, payment failed, subscription updated) instead of polling.

**Handle:** *Webhooks are load-bearing: the provider tells you what happened, but it may tell you twice, late, and out of order — so every handler must ask "have I already done this?" before doing it.*

Lesson: [L07 — Webhooks and Idempotency](./lessons/L07-webhooks-and-idempotency.md)

## Rung 8 — Dunning Keeper
**Concepts:** voluntary vs involuntary (failed-payment) churn and why involuntary churn is recoverable; decline reasons (insufficient funds, expired card, SCA/3-D Secure challenge, fraud block); the dunning flow — failure → automatic retries on a configurable schedule → dunning notifications → subscription moves to past_due → eventual cancellation or write-off (uncollectible); grace periods and how they interact with entitlements (cut access immediately or hold the door); card-update / recovery flows; smart-retry logic as a provider feature, not something you hand-roll.

**Handle:** *A failed charge isn't a lost customer yet — dunning is the polite, automated argument with a declined card, and the grace period is how long you keep the lights on while you have it.*

Lesson: [L08 — Dunning and Failed Payments](./lessons/L08-dunning-and-failed-payments.md)

## Rung 9 — Usage Meterer
**Concepts:** the metering path — capture usage events, store them idempotently (dedupe on event id), aggregate into a billable quantity, report that quantity to the provider; why ingestion must be idempotent so a retried event is never billed twice; aggregation windows and a high-water mark / period cutoff to avoid double-counting or crossing a closed period; how metered charges settle at period *end* (arrears) while flat/seat charges bill at period *start*; reconciling reported usage against your own event store.

**Handle:** *Usage billing is a counting problem wearing a money hat — count each event exactly once, sum it inside the right window, and hand the provider the total, not the firehose.*

Lesson: [L09 — Usage Metering and Aggregation](./lessons/L09-usage-metering-and-aggregation.md)

## Rung 10 — Billing Architect
**Concepts:** the reconcile-provider-with-your-DB problem — detecting drift, deciding which side is authoritative per field, and running a reconciliation job that heals it; the money-adjacent operations that manufacture discrepancies — refunds, credits / credit notes, and mid-period adjustments — and how each flows back to entitlements and to your own ledger; tax/VAT as a real legal obligation (who calculates, who remits, why it is never a number you invent); currency and multi-currency existence; holding the whole system at once — provider as money-truth, DB as access-truth, webhooks as sync channel, reconciliation as safety net — and naming which failure mode each layer defends against; the diagnostic instinct: find the customer whose provider state and local state disagree.

**Handle:** *A billing system is two ledgers pretending to be one — mastery is knowing exactly where they're allowed to disagree, for how long, and the job that quietly walks them back into agreement.*

Lesson: [L10 — Reconciliation and Billing Architecture](./lessons/L10-reconciliation-and-architecture.md)
