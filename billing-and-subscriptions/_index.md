# Billing & Subscriptions

> Productionizing money.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Recurring vs One-Time](./lessons/L01-recurring-vs-one-time.md) | Why a subscription is selling access over time, not selling a thing once — and the vocabulary that follows. |
| 2 | [The Provider Boundary](./lessons/L02-the-provider-boundary.md) | The Stripe-shaped object model, why cards never touch your servers, and the rule that the provider owns money-truth. |
| 3 | [Pricing Models](./lessons/L03-pricing-models.md) | Flat, per-seat, usage, tiered, and hybrid pricing, and how to map a pricing page onto provider price objects. |
| 4 | [The Subscription Lifecycle](./lessons/L04-subscription-lifecycle.md) | Subscription states, billing cycle and anchor, the invoice lifecycle, and cancel-now vs cancel-at-period-end. |
| 5 | [Entitlements](./lessons/L05-entitlements.md) | Deriving what an account may do from its plan, why that lives in your DB, and the two-truths drift problem. |
| 6 | [Proration and Plan Changes](./lessons/L06-proration-and-plan-changes.md) | Mutating a live subscription: proration math, trials, upgrades and downgrades, and immediate-vs-scheduled changes. |
| 7 | [Webhooks and Idempotency](./lessons/L07-webhooks-and-idempotency.md) | The load-bearing rung: event-driven billing, at-least-once out-of-order delivery, signature verification, and idempotent handlers. |
| 8 | [Dunning and Failed Payments](./lessons/L08-dunning-and-failed-payments.md) | Involuntary churn, decline reasons, the retry-and-dunning flow, grace periods, and how failure interacts with entitlements. |
| 9 | [Usage Metering and Aggregation](./lessons/L09-usage-metering-and-aggregation.md) | Capturing usage events idempotently, aggregating within windows, and reporting billable quantity to the provider. |
| 10 | [Reconciliation and Billing Architecture](./lessons/L10-reconciliation-and-architecture.md) | The reconcile-provider-with-your-DB problem, refunds and credits, tax/VAT existence, and holding the whole system as one design. |
