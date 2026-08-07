# Dunning and Failed Payments
> When a charge fails, the subscription doesn't end — a process begins, and your job is to run that process without silently losing the customer or the revenue.

**Tier:** 8/10 - Dunning Keeper | **Lesson handle:** `dunning-and-failed-payments`

## Intuition

Voluntary churn is a customer clicking "cancel." Involuntary churn is a customer who never meant to leave — their card expired, their bank flagged a charge as suspicious, or they simply didn't have the funds that day — and got kicked out anyway because nobody handled the failure gracefully. In mature subscription businesses, involuntary churn is often the larger of the two churn sources, and almost all of it is preventable with retry logic, communication, and a grace period.

Dunning is the umbrella term for the whole process a business runs after a payment fails: retrying the charge on a schedule, emailing the customer, giving them a way to update their card, and eventually deciding when enough is enough and the subscription actually has to stop. The word predates SaaS by a century — it's an old term for the practice of pursuing a debtor for payment. Your provider (Stripe-shaped) automates most of the mechanical part. Your job is to react correctly to what it tells you, and to make the entitlements layer (Lesson 5) respect the in-between state where payment is late but the account isn't dead yet.

This lesson is where lifecycle (Lesson 4), webhooks (Lesson 7), and entitlements (Lesson 5) all have to work together. If you skipped straight here, the mental model assumes you already know: subscriptions have states, webhooks are the only reliable way to learn about state changes, and entitlements should be derived from a `plan_status` field in your DB — not queried live from the provider on every request.

## What's actually happening

A recurring charge fails for one of a few broad reasons, and the reason matters because it changes what happens next:

- **Insufficient funds** — the card is fine, the account behind it is temporarily short. Highly retriable; often succeeds a few days later on payday.
- **Card expired** — the card itself is dead. Retrying the same card number will never work. The customer needs to add a new one (or the provider's card-updater network needs to silently refresh it, where available).
- **Do not honor / generic decline** — the bank declined without giving detail. Ambiguous; worth a couple of retries but don't loop forever.
- **Fraud / risk block** — the bank's fraud system flagged the charge. Retrying immediately often triggers the same block again; spacing retries out matters.
- **Card lost or stolen / closed account** — permanently dead. Retrying is pointless and some banks penalize merchants who keep hammering a dead card.

Your provider exposes a decline reason (a `decline_code` or equivalent) on the failed payment. You don't need to build a taxonomy from scratch — mirror the provider's categories, because your retry and communication logic should key off "is this retriable" more than off the exact bank message.

**The retry-and-dunning flow.** When a subscription's invoice fails to collect, most providers run (or let you configure) a *smart retry schedule*: a handful of retry attempts spaced days apart, sometimes intelligently timed based on when a given card issuer historically approves charges. While retries are in flight, the subscription typically sits in a `past_due` state. If all retries are exhausted without success, the provider transitions the subscription further — commonly to `unpaid` or straight to `canceled`, depending on how you've configured the product.

Two configuration knobs matter most:

1. **How many retries, over what window.** More retries and a longer window recover more revenue but leave `past_due` accounts around longer, which complicates your entitlements story.
2. **What happens when retries are exhausted.** Auto-cancel is clean but loses recoverable customers who just haven't fixed their card yet. Marking `unpaid` and leaving the subscription alive (with access revoked) buys more recovery time at the cost of more bookkeeping.

**Grace periods** sit on top of this. A grace period is a deliberate business decision to keep granting access (or a degraded version of access) for some window after payment first fails, even though technically the invoice is unpaid. It is not a provider primitive — it's something you build in your own entitlements logic, keyed off `past_due` plus a timestamp of when that state started. The provider doesn't know or care whether you consider a `past_due` customer "still allowed in"; that's a product decision your code enforces.

**How failure interacts with entitlements.** This is the crux of the lesson. Your entitlements table (Lesson 5) should not simply read "active = allowed, anything else = blocked." It needs at least three buckets:

- `active` / `trialing` → full access.
- `past_due` (within grace period) → full or degraded access, with a nag to fix payment.
- `past_due` (past grace period) / `unpaid` / `canceled` → access revoked.

The grace period is a business policy, not a webhook event, so you compute it: store `past_due_since` when the subscription first enters that state, and compare against "now" each time you check entitlements (or run a scheduled job that flips access off once the grace window elapses).

> **Common misconception:** "The subscription is `past_due`, so I should cut off access immediately to avoid giving away free service." In practice, immediately cutting access on the first failed charge is usually the wrong call — insufficient-funds failures often self-resolve in days, and yanking access on attempt one turns a recoverable payment blip into a support ticket and a canceled account. A short grace period recovers more revenue than it gives away.

```mermaid
stateDiagram-v2
    [*] --> active
    active --> past_due: invoice payment fails
    past_due --> active: retry succeeds
    past_due --> past_due: retry fails, retries remain
    past_due --> unpaid: retries exhausted (config: keep alive)
    past_due --> canceled: retries exhausted (config: auto-cancel)
    unpaid --> active: customer updates card, manual/auto charge succeeds
    unpaid --> canceled: manual cleanup or timeout
    canceled --> [*]
```
**Failure doesn't jump straight to cancellation — it's a retry loop with an exit ramp you configure, and your entitlements logic has to track where in that loop the customer is.**

**Signals beyond the retry schedule.** Two more mechanisms matter in a full dunning setup:

- **Card updater / automatic card refresh.** Some card networks let the provider silently pick up a new expiration date or number when a card is reissued, without the customer doing anything. This quietly fixes a chunk of "card expired" failures before they ever become a support problem.
- **Customer-facing recovery.** A hosted billing portal or an emailed "update your payment method" link lets the customer fix it themselves. Providers can host this so you don't have to build a card-collection form (recall Lesson 2: cards never touch your servers).

**Webhook events you're reacting to.** In a Stripe-shaped model, the events that drive this whole lesson are things like: invoice payment failed, invoice payment succeeded (a retry recovered), subscription updated (status changed to `past_due`/`unpaid`/`canceled`), and customer's default payment method changed. Every one of these needs an idempotent handler per Lesson 7 — a retry-succeeded event and a redelivered duplicate of the same event must not double-send a "you're all set" email or double-flip entitlements.

```mermaid
sequenceDiagram
    participant Provider
    participant Webhook as Your webhook handler
    participant DB as Your DB
    participant Email as Notification

    Provider->>Webhook: invoice.payment_failed (attempt 1)
    Webhook->>DB: set subscription past_due, past_due_since=now
    Webhook->>Email: send "payment failed, update card" notice
    Note over Provider: provider retries per schedule
    Provider->>Webhook: invoice.payment_failed (attempt 2)
    Webhook->>DB: idempotent no-op update (already past_due)
    Provider->>Webhook: invoice.payment_succeeded
    Webhook->>DB: set subscription active, clear past_due_since
    Webhook->>Email: send "you're all set" notice
```
**Every retry is a webhook, and your handler must be safe to run twice — recovery and re-failure both arrive the same way duplicates do.**

## The workflow (copy this)

1. **Configure the provider's retry schedule and post-exhaustion behavior.** Decide: how many retry attempts, over what span, and whether the subscription auto-cancels or moves to `unpaid` when retries run out. This is a dashboard/config setting on the provider side, not something you build.
2. **Add `past_due_since` (or equivalent) to your subscription record.** Set it when a webhook first reports `past_due`; clear it when the subscription returns to `active`.
3. **Define your grace period as an explicit business rule.** E.g., "full access for 3 days past due, then read-only until day 7, then revoked." Write it down before you code it — this is a product decision, not an engineering one.
4. **Handle `invoice.payment_failed`:** mark `past_due`, stamp `past_due_since` if not already set, trigger the "please update your card" notification. Idempotent — check current status before writing.
5. **Handle `invoice.payment_succeeded` (recovery case):** clear `past_due`, clear `past_due_since`, restore full entitlements, send a "you're all set" confirmation.
6. **Handle the subscription reaching `unpaid` or `canceled`:** revoke entitlements fully, and if `canceled`, follow your normal cancellation cleanup.
7. **Compute effective entitlements from status + grace-period elapsed, not from status alone.** A scheduled job or a check-on-read comparing `now - past_due_since` against your grace window decides "degrade" vs "full access" vs "revoke."
8. **Surface a self-serve fix path.** Point customers at the provider's hosted billing portal (or your own card-update flow that still never touches raw card data) directly from the dunning email and from any in-app "payment failed" banner.
9. **Log every dunning-relevant event** (fail, retry, recover, exhaust) to a table you can query for support and for a churn dashboard — you'll want to know your involuntary-churn rate distinctly from voluntary cancellations.

## Produce the artifact

Write the entitlements decision function for the grace-period logic described above. Don't wire it to a real database — stub the inputs so the branching is the point.

```python
from datetime import datetime, timedelta
from enum import Enum

class AccessLevel(Enum):
    FULL = "full"
    DEGRADED = "degraded"
    REVOKED = "revoked"

GRACE_FULL_ACCESS_DAYS = 3
GRACE_DEGRADED_ACCESS_DAYS = 7

def effective_access(
    subscription_status: str,   # "active", "trialing", "past_due", "unpaid", "canceled"
    past_due_since: datetime | None,
    now: datetime,
) -> AccessLevel:
    if subscription_status in ("active", "trialing"):
        return AccessLevel.FULL

    if subscription_status == "past_due":
        if past_due_since is None:
            # Defensive: shouldn't happen if the webhook handler is correct,
            # but don't grant unlimited free access on a data bug.
            return AccessLevel.DEGRADED
        elapsed = now - past_due_since
        if elapsed <= timedelta(days=GRACE_FULL_ACCESS_DAYS):
            return AccessLevel.FULL
        if elapsed <= timedelta(days=GRACE_DEGRADED_ACCESS_DAYS):
            return AccessLevel.DEGRADED
        return AccessLevel.REVOKED

    # "unpaid", "canceled", anything else
    return AccessLevel.REVOKED
```

Write out, in prose, what your `invoice.payment_failed` and `invoice.payment_succeeded` webhook handlers do to `past_due_since` — this is the part people get wrong (forgetting to clear it on recovery leaves stale timestamps that later corrupt the grace-period math).

## Pitfalls

- **Treating `past_due` as binary "blocked."** You lose recoverable revenue by cutting access on the first failed attempt instead of honoring a grace period.
- **Forgetting to clear `past_due_since` on recovery.** If a customer fails, recovers, then fails again weeks later, a stale timestamp makes the grace-period math think they've been past-due since the first incident.
- **Retrying dead cards forever.** An expired or stolen card will never succeed. Retrying it anyway wastes attempts, delays the customer noticing, and can affect your account's standing with payment networks that penalize excessive retries on dead cards.
- **Not distinguishing retriable from non-retriable decline reasons in your own communications.** "Please try again" is the wrong email for "your card expired" — the customer needs to add a new card, not wait for a retry.
- **Building your own retry scheduler instead of using the provider's.** The provider's smart retry logic is tuned against real issuer behavior; reinventing it with a naive "retry every 3 days" cron job usually recovers less revenue.
- **No self-serve recovery path.** If the only way to fix a failed payment is "contact support," you've turned an automatable problem into a staffing cost and a slower recovery time.
- **Non-idempotent notification sends.** A redelivered `invoice.payment_failed` webhook (Lesson 7's core lesson) must not re-send the "your card was declined" email for the third time in an hour.
- **Confusing involuntary and voluntary churn in reporting.** If your churn dashboard can't tell "customer clicked cancel" from "customer's card died and nobody fixed it," you can't tell whether your dunning process is working.

## Terms used

- **Dunning** — the process of pursuing payment after a charge fails: retries, notifications, and eventual resolution (recovery or cancellation).
- **Involuntary churn** — a customer loses access due to a payment failure they didn't intend, as opposed to voluntary churn (they chose to cancel).
- **Decline reason / decline code** — the category a failed charge falls into (insufficient funds, expired card, fraud block, etc.), used to decide retry strategy and customer messaging.
- **Smart retry** — a provider-managed retry schedule that times retry attempts based on factors like issuer behavior rather than a fixed interval.
- **Grace period** — a window after a payment first fails during which you continue granting some or all access, defined by your own business logic, not the provider.
- **`past_due`** — subscription status indicating an invoice failed to collect and retries are (or were) in progress.
- **`unpaid`** — subscription status indicating retries were exhausted without the invoice collecting, but the subscription itself was not canceled.
- **Card updater** — a card-network service that lets the provider silently refresh an expired or reissued card's details without customer action.
- **Billing portal** — a provider-hosted, provider-secured page where customers can update their payment method themselves.

## Going deeper

- Read your provider's documentation on configuring retry schedules and the subscription behavior when retries are exhausted — the exact defaults and configuration options vary and change over time, so verify against current docs rather than assuming.
- Look at your provider's decline-code reference to see the exact taxonomy it exposes, and decide which codes you treat as retriable versus "needs a new card" in your own messaging.
- If you operate in a region with Strong Customer Authentication or similar requirements, failed payments can also stem from authentication challenges, not just funds or fraud — worth a dedicated look if that applies to you.

## Check yourself

<details><summary>Questions</summary>

1. Why is cutting off access on the very first failed charge usually the wrong policy?
2. What's the difference between `past_due` and `unpaid`, and which one implies retries have been exhausted?
3. Where does "grace period" logic live — in the provider, or in your own system? Why does that matter for how you implement it?
4. Give an example of a decline reason where retrying immediately is pointless, and one where it's likely to work.
5. What field would you add to your subscription record to compute grace-period elapsed time, and what two webhook events must maintain it?

</details>

<details><summary>Answers</summary>

1. Many failures (especially insufficient funds) are temporary and self-resolve within days; cutting access immediately turns a recoverable blip into lost revenue and an angry customer, when a short grace period would have let the retry succeed quietly.
2. `past_due` means an invoice failed and the provider is still (or was recently) retrying it; `unpaid` means the configured retries were exhausted and collection failed, but the subscription itself wasn't set to auto-cancel. `unpaid` implies retries are done; `past_due` does not.
3. In your own system — the provider only reports status (`past_due`, `unpaid`, etc.); it has no concept of "still let them in for 3 more days." You compute grace-period access yourself from the status plus a timestamp you maintain.
4. A closed/stolen card will never succeed on retry — retrying it is pointless and can hurt standing with payment networks. Insufficient funds is often worth retrying, since paydays and account top-ups make a later attempt likely to succeed.
5. A `past_due_since` timestamp (or equivalent), set when `invoice.payment_failed` first moves the subscription into `past_due`, and cleared when `invoice.payment_succeeded` (or the subscription returning to `active`) fires. Both handlers must be idempotent so redelivered webhooks don't corrupt it.

</details>

## TL;DR

- Dunning = the full process after a failed charge: retries, notifications, grace period, eventual recovery or cancellation.
- Involuntary churn (payment failed) is distinct from voluntary churn (customer canceled) — track them separately.
- The provider runs the retry schedule; you configure how many attempts and what happens when they're exhausted (`unpaid` vs auto-cancel).
- `past_due` ≠ blocked. Build an explicit grace period as a business rule, computed from a `past_due_since` timestamp you maintain.
- Entitlements should have at least three states: full access, degraded/grace access, revoked — not just "active or not."
- Decline reasons matter: retriable (insufficient funds) vs. dead (expired, stolen, closed) should drive different messaging, not the same "please retry" email.
- Card updater networks and a self-serve billing portal recover failures without support tickets.
- Every dunning webhook handler must be idempotent — retries, recoveries, and redelivered duplicates all arrive as webhooks (Lesson 7 is load-bearing here too).
- Log fail/retry/recover/exhaust events distinctly so you can measure and improve involuntary-churn recovery over time.
