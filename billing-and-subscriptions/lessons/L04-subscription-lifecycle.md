# The Subscription Lifecycle
> A subscription is a state machine with a clock attached — learn its states, its heartbeat, and the two ways to stop it.

**Tier:** 4/10 - Lifecycle Tracker | **Lesson handle:** `subscription-lifecycle`

## Intuition

You already know a subscription object exists on the provider side of the boundary, and you already know pricing gets attached to it as one or more price objects. What you don't know yet is what that object *does* once it's alive.

Think of a subscription the way you'd think of a long-running process, not a database row you write once. It has a status that changes on its own, driven by a clock you don't control. Every so often — on a schedule set the moment the subscription was created — the provider wakes up, looks at the subscription, decides what's owed, generates a bill, and tries to collect it. Your application didn't ask it to do that. It just happens, on a timer, forever, until the subscription ends.

This is the part where engineers coming from CRUD-app instincts get tripped up. A `User` row doesn't change itself at 3am. A `Subscription` does — its status flips, its `current_period_end` advances, an invoice gets born, money moves or fails to move — all without your code executing a single line at that moment. Your code finds out *after the fact*, via webhook (rung 7 covers the mechanics; this lesson covers what the events are *about*).

So the job of this lesson is to give you the actual shape of that clock and that state machine: what statuses a subscription can be in, what a "billing cycle" and "billing anchor" really are, what happens inside an invoice from birth to payment, and the one decision every cancel button secretly makes — right now, or at the end of what's already been paid for.

## What's actually happening

**Subscription status.** A subscription is not just "active" or "canceled." It moves through a small number of states, and each one has consequences for what a customer can do. In Stripe-shaped systems the statuses are conceptually:

- **trialing** — subscribed, no payment collected yet, full or partial access per your trial design.
- **active** — subscribed, current on payment.
- **past_due** — a payment attempt failed, but the provider is still retrying (this is where dunning, rung 8, takes over).
- **canceled** — the subscription has ended; no further billing will happen.
- **incomplete / incomplete_expired** — the first payment on a brand-new subscription didn't succeed (e.g. a 3D Secure step wasn't completed), so the subscription never really started.
- **unpaid** — retries exhausted and you've configured the provider to mark it unpaid rather than auto-cancel.

The exact label set is provider-specific, but the *shape* is universal: there is always a happy state, a healthy-but-not-yet-billing state, a struggling-but-not-dead state, and a terminal state. Your entitlement logic (rung 5) reads this status — not a boolean "isSubscribed" flag you invented — as one of its primary inputs.

**Billing cycle and anchor.** The billing cycle is the recurring window a subscription bills for — monthly, annual, whatever the price object says. The **billing cycle anchor** is the specific day-of-month (or day-of-year) that window resets on. If a customer subscribes on the 15th, their anchor is the 15th; every invoice going forward targets the 15th, indefinitely, unless something explicitly moves the anchor (a plan change with certain proration settings, or an explicit reset).

This matters because customers don't all sign up on the 1st. Real subscription bases have anchors scattered across every day of the month. `current_period_start` and `current_period_end` on the subscription tell you exactly where in its cycle a given subscription is right now — this is the field you diff against "now" any time you need to answer "when do they get billed next" or "how much of this period is left" (which feeds directly into proration in rung 6).

**The invoice lifecycle.** An invoice isn't a payment — it's a *bill*, and it has its own lifecycle that sits inside the subscription's lifecycle:

1. **draft** — the provider has assembled line items (the recurring price, any usage, any one-off charges) but nothing is final yet. This is your window to add or adjust items programmatically if your billing model needs to inject something before it closes.
2. **open** — finalized, amount is locked, payment is being attempted (or, for invoice-based flows, waiting to be paid).
3. **paid** — payment succeeded. This is the event that should extend `current_period_end` and keep the subscription active.
4. **uncollectible / void** — payment failed permanently, or you or the provider wrote it off.

Every billing cycle mints a new invoice. That invoice's payment outcome is what actually drives the subscription's status transitions — `active` stays `active` because invoices keep landing on `paid`; `active` becomes `past_due` because an invoice's payment attempt failed. The subscription status is a *summary* of recent invoice outcomes, not an independent fact.

**Cancel-now vs cancel-at-period-end.** This is the one decision every "Cancel Subscription" button in the world is secretly making, and most product teams under-think it:

- **Cancel now (immediate):** the subscription's status flips to `canceled` this instant. Access should be revoked this instant. Depending on your refund policy, you may owe the customer a prorated refund for unused time (rung 10 covers refunds properly — for now, just know that immediate cancellation raises the refund question and cancel-at-period-end usually doesn't).
- **Cancel at period end (scheduled):** the subscription keeps its `active` status and the customer keeps full access, but a flag (commonly `cancel_at_period_end`) is set. No further invoices are generated after the current one. When `current_period_end` arrives, the provider transitions the subscription to `canceled` on its own — no action from your code required, though you'll get a webhook telling you it happened.

Almost every consumer SaaS product defaults to cancel-at-period-end because customers already paid for the current period and yanking access early feels punitive and generates support tickets and chargebacks. Immediate cancellation is usually reserved for admin-initiated terminations (fraud, ToS violations) or explicit "cancel and refund me now" flows.

> **Common misconception:** "Cancel at period end" is not a scheduled *job* your backend has to run. You don't need a cron that checks "has this subscription's period ended, if so mark it canceled." The provider does that transition on its own clock and tells you about it via webhook. If you build your own cron to do this, you now have two systems racing to decide when a subscription ends — and they will eventually disagree.

Here's the state machine, collapsed to the transitions that matter for this lesson:

```mermaid
stateDiagram-v2
    [*] --> incomplete: subscription created
    incomplete --> trialing: trial configured, no charge due yet
    incomplete --> active: first invoice paid
    incomplete --> incomplete_expired: first payment never completes
    trialing --> active: trial ends, first charge succeeds
    trialing --> past_due: trial ends, first charge fails
    active --> active: renewal invoice paid (period rolls forward)
    active --> past_due: renewal invoice payment fails
    past_due --> active: retry succeeds
    past_due --> canceled: retries exhausted
    active --> canceled: cancel-at-period-end fires OR immediate cancel
    canceled --> [*]
```

**One caption is worth more than the diagram alone:** every arrow here is triggered by an invoice outcome or a clock tick — never by your application code directly setting status.

Notice what's *not* on that diagram: your backend directly writing `status = "canceled"` into the provider. You call an API to *request* a cancellation (now or at period end); the provider is the one that actually performs the state transition and tells you about it. This is the provider-boundary rule from rung 2 showing up again here: the provider owns the state machine, you own reacting to it.

## The workflow (copy this)

This is the mental checklist for reasoning about *any* subscription lifecycle question — building a cancel flow, debugging why an account lost access, or designing a status page.

1. **Identify which invoice is "in flight."** Every open question about a subscription's health traces back to its most recent invoice. Is it paid, open, or failed? The subscription status is downstream of this.
2. **Read `current_period_start` / `current_period_end`, not a date you calculated yourself.** Never hand-roll "add 30 days" logic to guess when the next bill happens — the provider's anchor-driven period fields are the source of truth, and they account for month-length differences, anchor resets, and mid-cycle changes that your own arithmetic won't.
3. **Decide cancel-now vs cancel-at-period-end explicitly, in the product spec, before writing the cancel button.** Don't let this default silently to whatever the SDK's first example does. State the answer, and state what happens to access and to money in each case.
4. **Let the provider drive state transitions; your code only reacts.** When you build the cancel flow, you call "cancel this subscription" (with a flag for which mode) and then you *wait for the webhook* to confirm the transition before you change anything in your own DB. Don't optimistically flip your local status the instant the API call returns 200 — the request succeeding means "the provider accepted the instruction," not "the state changed" (for cancel-at-period-end, it explicitly hasn't changed yet).
5. **Treat every status as entitlement input, never as a UI-only concern.** `past_due` should already be degrading access via your entitlement layer before you ever build a "past due" banner — the banner is presentation on top of a decision that has to exist regardless.

## Produce the artifact

Build a **subscription status table** for your own product concept — a single markdown table, five rows minimum, that forces you to make the decisions this lesson is about instead of leaving them implicit in code:

| Status | Can the customer use the product? | What triggered this status | What your backend does on entry |
|---|---|---|---|
| trialing | yes, full access (or your defined trial scope) | subscription created with a trial period | grant entitlements, start trial countdown for UI |
| active | yes, full access per plan | invoice paid | grant entitlements per plan, clear any dunning banners |
| past_due | your call — usually yes, degraded/warned | invoice payment attempt failed, retries in progress | show payment-issue banner, keep access (grace period) or downgrade, per your dunning policy |
| canceled (period-end) | no, as of current_period_end | scheduled cancellation reached its date | revoke entitlements, stop showing "resubscribe reminder", archive if needed |
| canceled (immediate) | no, immediately | admin action or immediate-cancel request | revoke entitlements now, trigger refund logic if applicable |

Fill this in for real with your own product's plans before you write a single line of cancel-button code. If you can't fill the third column ("what triggered this status") without guessing, you don't understand your own state machine yet — go back to the provider's docs for the exact event names before building.

## Pitfalls

- **Computing your own "next billing date" instead of reading the period fields.** Anchors don't move in predictable 30-day increments — February exists, leap years exist, and any proration or plan change can shift the anchor. Always read `current_period_end`, never derive it.
- **Flipping local access the moment the cancel API call returns.** For cancel-at-period-end, the subscription is still `active` and the customer has *paid for* continued access until the period ends. Cutting them off early because your code assumed "canceled" means "canceled now" is a refund-worthy mistake.
- **Building a cron job to enforce period-end cancellation.** The provider already does this and emits a webhook for it. A parallel cron introduces a race between two systems deciding the same fact.
- **Treating `past_due` as a binary "cut them off" switch.** Involuntary churn (a card that failed for a transient reason) is different from voluntary cancellation, and most products intentionally keep access alive through some or all of the retry window. That's a deliberate product decision (rung 8), not something to shortcut by treating every non-`active` status identically.
- **Assuming the invoice and the subscription are the same object.** The subscription is the ongoing agreement; the invoice is one bill within it. A subscription can be perfectly healthy (`active`) while its *previous* invoice sits in `paid` and its *current* one is still `open` waiting on a payment attempt — these are two different objects with two different lifecycles that happen to be nested.
- **Not distinguishing `incomplete` from `active`.** A subscription that was just created but whose first payment hasn't cleared (e.g. mid-3D-Secure) is not yet a paying customer. Granting full entitlements on subscription-creation instead of on first-invoice-paid lets people get free access that silently expires into nothing.

## Terms used

- **Subscription status** — the provider's summary field for where a subscription sits in its lifecycle (trialing, active, past_due, canceled, etc.); derived from recent invoice outcomes and explicit cancel requests, not set directly by your code.
- **Billing cycle** — the recurring time window a subscription bills for (e.g. monthly, annual), set by the price object.
- **Billing cycle anchor** — the specific date within the cycle that billing resets on, fixed at subscription creation to whatever day the customer subscribed, and persisting indefinitely unless explicitly changed.
- **current_period_start / current_period_end** — the subscription fields marking the boundaries of the billing cycle currently in progress; the authoritative source for "when does this renew."
- **Invoice** — a bill generated for one billing cycle (or for an ad hoc charge), with its own lifecycle: draft, open, paid, uncollectible/void.
- **cancel_at_period_end** — a flag on the subscription meaning "keep billing and granting access through the current period, then stop" as opposed to canceling immediately.
- **Grace period** — a window during which a subscription in a struggling status (like past_due) retains some or all access while payment retries continue, a dunning-policy decision covered fully in rung 8.
- **Dunning** — the retry-and-notify process for failed payments; introduced here only because it's the reason `past_due` exists, fully covered in rung 8.

## Going deeper

The lifecycle you just learned is the backbone that rungs 5 through 8 all attach to: entitlements (rung 5) read subscription status as their primary input; proration and plan changes (rung 6) mutate the subscription mid-cycle and can shift the anchor; webhooks (rung 7) are the mechanism by which you find out a transition happened; dunning (rung 8) is the detailed policy for what happens during `past_due` specifically. If you want to go deeper right now before those rungs, the most useful next step is reading your provider's actual event names for subscription and invoice lifecycle transitions side by side — the conceptual model here is universal, but the exact event names and status enum values are provider-specific and worth having open in a tab while you build.

## Check yourself

1. What determines a subscription's billing cycle anchor, and can it change over the life of a subscription?
2. Why shouldn't your backend compute the next billing date with "current date + 30 days" logic?
3. A customer clicks "Cancel" and your cancel-subscription API call returns success. Is their subscription canceled at that moment? Does it depend on which cancellation mode you called?
4. What's the actual relationship between an invoice's status and a subscription's status — which drives which?
5. Why is granting full entitlements at subscription-*creation* time (rather than at first-invoice-*paid* time) risky?

<details><summary>Answers</summary>

1. The anchor is set to the date the subscription was created (or explicitly configured) and stays fixed indefinitely; it can only move if something explicitly resets it, such as certain proration configurations during a plan change.
2. Because months and years aren't uniform length, and the anchor can shift due to trials, proration, or plan changes — hand-rolled date math will eventually drift from the provider's actual billing date. Read `current_period_end` instead.
3. No, not necessarily. For an immediate cancellation, yes — status flips right away. For cancel-at-period-end, the subscription stays `active` (and the customer keeps access) until the current period actually ends; the API call only registers the *intent*, and you find out about the actual transition via webhook later.
4. The invoice's payment outcome drives the subscription's status — a paid renewal invoice keeps the subscription `active`; a failed one pushes it to `past_due`. The subscription status is a summary of invoice outcomes, not an independent fact you set.
5. Because a newly created subscription can sit in `incomplete` status if the first payment hasn't cleared (e.g., an unfinished 3D Secure step). Granting access before that first payment succeeds means people can get free, unpaid access — access that has no clean trigger to revoke if the payment never completes.

</details>

## TL;DR

- A subscription's status (trialing, active, past_due, canceled, incomplete, ...) is derived from invoice payment outcomes and cancellation requests — your code reads it, the provider sets it.
- The billing cycle anchor is fixed at creation and persists; read `current_period_start`/`current_period_end` rather than computing dates yourself.
- Every billing cycle mints an invoice with its own lifecycle (draft → open → paid/uncollectible); the invoice's outcome drives the subscription's status, not the other way around.
- Cancel-now revokes access immediately and often raises a refund question; cancel-at-period-end keeps access and billing running through what's already been paid for, then the provider auto-transitions to canceled on its own clock.
- Never build a cron to enforce period-end cancellation — the provider already does it and tells you via webhook.
- `past_due` is a grace-period decision, not an automatic cutoff — treat it as a deliberate entitlement policy, detailed fully in the dunning rung.
- Grant full entitlements on first-invoice-paid, not on subscription-creation, to avoid free access during an incomplete first payment.
