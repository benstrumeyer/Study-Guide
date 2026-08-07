# Billing & Subscriptions — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where *every* descriptor is true without looking anything up. Be honest — this guide only works if you start on the right rung. This ladder is about *productionizing money*: the discipline of charging real people real amounts, correctly, forever.

## Level 1 — Access Grantor
- You can explain why a subscription is "selling access over time," not "selling a thing once," and why that changes everything about the code.
- You can name the core nouns in plain words: customer, plan, subscription, invoice, payment.
- You could not yet explain who actually stores the credit card or who is the source of truth for money.

## Level 2 — Boundary Keeper
- You can explain why your servers should never see or store a raw card number, and roughly what PCI scope means for you.
- You can sketch the provider's object model (customer, product, price, subscription, invoice, payment method, charge) and say which object holds what.
- You can state the load-bearing rule: the payment provider is the source of truth for money; your database mirrors it.
- You could not yet map a real pricing page onto those price objects.

## Level 3 — Price Shaper
- You can distinguish flat, per-seat, usage/metered, tiered (graduated vs volume), and hybrid pricing, and give a real product example of each.
- You can take a pricing page and say which provider price objects and quantities you'd configure to represent it.
- You can explain why prices are typically immutable — you create a new price and migrate, rather than editing an existing one.

## Level 4 — Lifecycle Tracker
- You can name the subscription states (trialing, active, past_due, canceled, incomplete, paused) and draw the transitions between them.
- You can explain the billing cycle and billing anchor, and what "renews on the 3rd" actually schedules.
- You can walk an invoice through its lifecycle (draft → open → paid, or → void / uncollectible) and say what each state means.
- You can explain the difference between cancel-immediately and cancel-at-period-end.

## Level 5 — Entitlement Deriver
- You can explain entitlements as "what this account is allowed to do," derived from its plan — and why that derivation lives in *your* system, not the provider's.
- You can design an access check that reads local entitlement state, not a live API call to the provider on every request.
- You can explain why plan and entitlements are two truths that must be kept in sync, and what breaks when they drift (paid user locked out, or churned user still using premium).

## Level 6 — Change Handler
- You can explain proration in plain words (credit the unused portion, charge the new prorated portion) and hand-compute a simple mid-cycle upgrade.
- You can reason about trials (with card vs without card, what happens at trial end) and how a trial converts to a paid subscription.
- You can decide when to apply a change now vs schedule it for the next period, and when *not* to prorate at all.
- You can explain what a coupon/discount does to an invoice without breaking the underlying price.

## Level 7 — Webhook Wrangler
- You can explain why billing is event-driven and asynchronous, and why you cannot trust the response to your own API call as the final word.
- You can handle webhook delivery that is at-least-once, out-of-order, and duplicated — and say what each of those means for your handler.
- You can verify a webhook signature, and explain why you must before trusting the payload.
- You can make an event handler idempotent (process each event's effect exactly once even if delivered five times) and explain the role of an idempotency key or a processed-events table.

## Level 8 — Dunning Keeper
- You can explain the difference between voluntary churn and involuntary (failed-payment) churn, and why involuntary churn is recoverable.
- You can describe a dunning flow: payment fails → retries on a schedule → dunning notifications → subscription goes past_due → eventually canceled or written off.
- You can explain what a grace period buys you and how it interacts with entitlements (do you cut access on day one of failure, or hold it?).
- You know that SCA / 3-D Secure and expiring cards exist as first-class failure causes, not edge cases.

## Level 9 — Usage Meterer
- You can design a usage-metering path: capture usage events, store them idempotently, aggregate them into a billable quantity, and report that to the provider.
- You can explain why usage ingestion must be idempotent and how you dedupe on an event id so a retried event isn't billed twice.
- You can reason about aggregation windows and a high-water mark / cutoff, so you don't double-count or bill across a closed period.
- You can explain how metered usage lands on an invoice at the end of a period vs how flat/seat charges land at the start.

## Level 10 — Billing Architect
- You can articulate and solve the reconcile-provider-with-your-DB problem: detect drift between provider state and local state, decide which is authoritative for each field, and run a reconciliation job that heals it.
- You can design the money-adjacent operations that create discrepancies — refunds, credits / credit notes, and mid-period adjustments — and trace how each one flows back to entitlements and to your ledger.
- You can explain that tax/VAT exists as a real obligation, who is responsible for calculating and remitting it, and why it is not a number you invent.
- You can hold the whole system at once: provider as money-truth, your DB as access-truth, webhooks as the sync channel, reconciliation as the safety net — and say which failure mode each layer defends against.
- You know which single question to ask ("show me a customer whose provider state and local state disagree") to find where a billing system is quietly lying.
