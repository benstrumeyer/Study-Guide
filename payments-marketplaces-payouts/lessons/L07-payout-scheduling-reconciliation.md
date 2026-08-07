# Payout Scheduling and Reconciliation
> A payout is not a payment — it's a settled batch of ledger activity, and reconciliation is proving that batch matches the orders that produced it.

**Tier:** 7/10 - Payout Reconciler | **Lesson handle:** `payout-scheduling-reconciliation`

## Intuition

By the time you reach this lesson you already know the shape of the problem: a buyer's charge lands in a connected account's available balance, and eventually that balance moves out to the seller's bank account. This lesson is about the "eventually" and the "moves out" — the plumbing that decides *when* money leaves the platform and *how you prove* what left matches what should have left.

Think about a seller who sold twelve things this week: a couple of clean sales, one that got partially refunded, one that got hit with a processor fee adjustment, and one where the buyer disputed a completely different, older order. On Friday, one number lands in that seller's bank account. That single number is the net result of all twelve line items, plus adjustments from orders placed in *previous* weeks that only settled this week. The seller sees one deposit. You, the platform, need to be able to explain that one deposit as the sum of specific, named transactions — or you can't answer "why did I only get paid $340 this week" without opening a spreadsheet and praying.

Payout scheduling is the policy question: *when* does money leave. Reconciliation is the accounting question: *can you prove* what left and why. Most platforms get the first one for free from their payments processor (Stripe Connect, in this guide's shape, gives you payout schedule configuration out of the box). Almost nobody gets the second one for free — reconciliation is where platforms build real engineering, because it's where support tickets, accounting close, and tax reporting all converge.

## What's actually happening

### A payout is a batch, not a payment

Recall from Lesson 2 that a charge and a payout are separable events on separable clocks. A payout is the event where accumulated *available* balance (see Lesson 6 on the available-vs-pending split) for one connected account gets swept out to that account's linked bank account. But "accumulated available balance" is not one thing — it's the sum of a batch of ledger entries since the last payout:

- Charges that settled and became available (net of the processor's own fee)
- Application fees the platform took (subtracted before the seller ever sees the funds, or tracked separately depending on your charge model from Lesson 3)
- Refunds issued against orders in this account, which claw back previously-credited amounts
- Chargeback debits (Lesson 8) that landed in this window
- Adjustments — corrections, reversals, manual credits

The payout amount is the net of all of that. It is almost never equal to "sum of this week's sales" because the batch boundary (payout date) doesn't line up with the order boundary (order date). A refund on a three-week-old order shows up in *this* week's payout, not that order's original payout. This mismatch is the single biggest source of "where did my money go" support tickets, and it's why reconciliation has to be transaction-level, not order-level.

> **Common misconception:** "The payout for this week equals the sales for this week." It doesn't, and it structurally can't — refunds, disputes, and fee adjustments from past orders bleed into future payout batches. A platform that reports payouts as "this week's revenue" to sellers is going to have a support queue.

### Payout schedules are a policy knob, not a technical constant

Depending on your platform's risk posture and the connected account's history, payout timing is usually configurable along a few axes:

- **Frequency** — daily, weekly (on a chosen weekday), monthly (on a chosen day), or manual (platform triggers each payout explicitly).
- **Delay** — a minimum number of days between a charge becoming available and it being eligible for payout (this interacts with, but is distinct from, the escrow hold from Lesson 6 — the hold controls when funds become *available*; the schedule controls when *available* funds actually leave).
- **Minimum threshold** — some platforms don't bother initiating a payout below some balance floor, to avoid bank-transfer overhead on trivial amounts; balance just carries forward.
- **Manual override / pause** — platforms need the ability to freeze payouts for a specific account (fraud investigation, KYC re-verification, dispute exposure) without touching every other account's schedule.

New or higher-risk connected accounts typically ride a slower, more conservative schedule than established ones — this is a lever platforms pull as part of the risk posture covered fully in Lesson 9. The point for this lesson: payout scheduling is not "how does the processor work," it's "what policy do we want, expressed through the scheduling options the processor gives us."

### Reconciliation: tying a payout back to its orders

Reconciliation is the process of taking one payout (one bank deposit, one dollar amount, one date) and being able to answer, for any seller or any auditor: "show me exactly which transactions summed to this number." Concretely, that means every payout should be traceable to a set of underlying ledger transactions, and every ledger transaction should be traceable to the order (or refund, or dispute) that produced it.

The data model that makes this possible has three layers:

1. **Orders** — the buyer-facing unit: what was purchased, from which connected account, for how much.
2. **Ledger transactions** — the accounting-facing unit: each individual credit or debit against a connected account's balance (a charge settling, a fee being taken, a refund being issued, a dispute debit landing). One order can produce multiple ledger transactions over its life — a settle now, a partial refund next month.
3. **Payouts** — the bank-facing unit: a batch of ledger transactions that were available as of the payout's cutoff, netted into one transfer.

A payout doesn't reference orders directly — it references the ledger transactions that were included in it. This indirection is what makes reconciliation possible: to explain a payout, you list its transactions; to explain a transaction, you point at its order.

```mermaid
erDiagram
    CONNECTED_ACCOUNT ||--o{ ORDER : sells
    ORDER ||--o{ LEDGER_TRANSACTION : produces
    PAYOUT ||--o{ LEDGER_TRANSACTION : includes
    CONNECTED_ACCOUNT ||--o{ PAYOUT : receives

    CONNECTED_ACCOUNT {
        string id
        string payout_schedule
    }
    ORDER {
        string id
        string status
        decimal gross_amount
    }
    LEDGER_TRANSACTION {
        string id
        string type "charge, fee, refund, dispute, adjustment"
        decimal amount
        string order_id
        string payout_id
    }
    PAYOUT {
        string id
        date arrival_date
        decimal net_amount
        string status
    }
```
**Payouts reference ledger transactions, not orders directly — reconciliation walks payout → transaction → order.**

Most Connect-shaped processors expose this natively: a payout object and an API to list the balance transactions that were swept into it, each of which carries a reference back to the originating charge, refund, or dispute. Your job as the platform is not to invent this ledger from scratch — it's to *mirror* it into your own database (so you can join it against your own order records, which the processor doesn't know about) and build the seller-facing and internal views on top.

### Why you need your own mirror, not just the processor's dashboard

The processor's dashboard shows the connected account its own balance transactions. But your platform's orders table has fields the processor has never heard of — order line items, buyer identity, product SKU, which listing was purchased. Reconciliation as a platform capability means joining processor-side ledger truth with platform-side order truth, so that:

- A seller can see "your $340 payout = orders #1042, #1051, minus refund on #1030" inside *your* product, not by decoding a processor CSV.
- Your finance/support team can answer "why is this seller's payout lower than expected" without leaving your admin panel.
- Your tax reporting (Lesson 10 territory, but it depends on this) can attribute annual gross payment volume per seller correctly, because you're aggregating from the same transaction-level source of truth used for payouts.

This means, structurally, you need an event pipeline: webhook (or equivalent event) from the processor on every relevant ledger event — charge succeeded, refund created, payout paid, payout failed, dispute created — that updates your mirrored ledger table, which is what your reconciliation views and reports are actually built on. Do not build reconciliation reports by polling the processor's API live; build them off your own persisted, event-driven mirror.

```mermaid
sequenceDiagram
    participant Processor
    participant Webhook as Your webhook handler
    participant Ledger as Your ledger mirror (DB)
    participant Payout as Payout record
    participant UI as Seller-facing reconciliation view

    Processor->>Webhook: charge.succeeded (order #1042)
    Webhook->>Ledger: insert transaction (type=charge, order_id=1042)
    Processor->>Webhook: refund.created (order #1030)
    Webhook->>Ledger: insert transaction (type=refund, order_id=1030)
    Processor->>Webhook: payout.paid (batch of transaction ids)
    Webhook->>Ledger: mark transactions payout_id=<payout>
    Webhook->>Payout: create/update payout record (net_amount, arrival_date)
    UI->>Ledger: query transactions where payout_id=<payout>
    Ledger-->>UI: list of orders + refunds that composed this payout
```
**Every processor event updates a persisted ledger mirror; the seller-facing view is a query against that mirror, never a live call to the processor mid-request.**

### Payout states have their own lifecycle

A payout isn't a single instant — it moves through states, and your platform needs to react to each one, not just assume "initiated equals paid":

- **Pending / in transit** — the platform has told the processor to sweep funds; the bank transfer hasn't landed yet.
- **Paid** — funds have arrived in the seller's bank account. This is the state your "you got paid" notification should wait for, not "pending."
- **Failed** — the bank transfer bounced (closed account, invalid routing number, bank-side rejection). This is common enough with real bank details that you must handle it as a first-class case, not an edge case: failed payouts return funds to the available balance and usually require the seller to fix their bank details before a retry.
- **Canceled** — the platform or processor pulled the payout before it settled (e.g., a fraud hold triggered after the batch was queued but before it left).

```mermaid
stateDiagram-v2
    [*] --> Pending: batch cut, transfer initiated
    Pending --> Paid: bank confirms receipt
    Pending --> Failed: bank rejects transfer
    Pending --> Canceled: platform/processor pulls it pre-settlement
    Failed --> Pending: retried after seller fixes bank details
    Paid --> [*]
    Canceled --> [*]
```
**A payout can fail after being initiated — reconcile against final state, not initiation, and don't tell a seller "paid" until the terminal state confirms it.**

## The workflow (copy this)

1. **Mirror the processor's ledger events into your own persisted table.** Subscribe to charge, refund, dispute, and payout webhooks; write each into a `ledger_transactions` table keyed by processor transaction id, with a foreign key to your internal `order_id` wherever the event traces back to an order.
2. **Store payout objects as they're created**, capturing processor payout id, connected account, net amount, arrival date, and status. Update status as `payout.paid` / `payout.failed` / `payout.canceled` events arrive — don't infer status from absence of an error.
3. **When a `payout.paid` (or equivalent "payout batch finalized") event arrives, fetch or receive the list of balance transactions included in that payout** and set `payout_id` on each matching row in your ledger mirror. This is the join that makes "show me what's in this payout" possible.
4. **Build the reconciliation view as a query, not a live processor call:** `SELECT * FROM ledger_transactions WHERE payout_id = ? JOIN orders ON ledger_transactions.order_id = orders.id`. This is what powers both the seller-facing "here's your payout breakdown" screen and your internal support tooling.
5. **Reconcile the total:** sum of included transaction amounts (charges minus fees minus refunds minus dispute debits) should equal the payout's net amount. If it doesn't, that's a bug or a processor-side timing edge case — alert on it, don't silently accept the mismatch.
6. **Surface payout schedule and next-expected-date to sellers** so "when do I get paid" isn't a support ticket — most Connect-shaped processors expose the configured schedule and can estimate next arrival.
7. **Handle `payout.failed` explicitly:** notify the seller, surface what needs fixing (usually bank details), and confirm the funds returned to available balance rather than assuming that's automatic in your own records — verify it against the processor state.

## Produce the artifact

Sketch your own platform's reconciliation join for one connected account, either as a real query against a test dataset or as a worked-through example on paper. Take one payout and produce, by hand, the three-column table a support agent would need:

| Order ID | Ledger transaction type | Amount applied to this payout |
|---|---|---|
| #1042 | charge (net of processor fee, net of your application fee) | +$120.00 |
| #1051 | charge | +$95.00 |
| #1030 | refund (partial) | -$40.00 |
| — | dispute debit (order #1005, disputed 3 weeks after original payout) | -$85.00 |

Sum the amount-applied column and confirm it equals the payout's net amount. Then write one sentence a support agent could paste into a reply to "why was my payout lower than expected this week" — it should name the specific order and transaction type that caused the delta, not gesture vaguely at "fees and adjustments."

## Pitfalls

- **Treating payout amount as equal to period sales.** It never is once refunds, disputes, and fee timing are in play — see the misconception callout above. Report it as "payout breakdown" not "this week's revenue."
- **Building reconciliation views as live calls to the processor instead of against a persisted mirror.** This is slow, rate-limited, and breaks the moment the processor has an outage — and it means you can't reconcile historical payouts if the processor prunes old data from easy API access.
- **Assuming "payout initiated" means "seller got paid."** Bank transfers fail. If your notification or your own internal state treats `Pending` as terminal, sellers will be told they were paid when they weren't.
- **Losing the order-to-transaction link.** If your webhook handler only stores the processor's transaction id without tracing it back to your internal order id, you can show *that* money moved but not *why* — which defeats the purpose of reconciliation.
- **No alerting when payout totals don't reconcile.** A silent mismatch between "sum of included transactions" and "payout net amount" is exactly the kind of bug that goes unnoticed until a seller or an auditor catches it months later.
- **Ignoring the minimum-threshold / manual-schedule cases.** If a connected account is on manual payouts or below a minimum threshold, your "next payout date" UI needs to reflect that, not assume the default schedule always applies.
- **Forgetting that fee timing itself is a reconciliation input.** If your application fee (Lesson 5) is deducted at charge time versus at payout time depends on your charge model, and that timing changes what a single transaction row represents. Know which your model does before you build the reconciliation math.

## Terms used

- **Ledger transaction** — a single credit or debit entry against a connected account's balance (a charge settling, a fee, a refund, a dispute debit, a manual adjustment).
- **Payout batch** — the set of ledger transactions netted together and swept out in one payout event.
- **Payout schedule** — the configured cadence (daily/weekly/monthly/manual) and delay controlling when available funds are eligible to leave.
- **Net amount** — the payout's actual transferred value: gross charges minus processor fees, minus application fees, minus refunds and dispute debits included in the batch.
- **Reconciliation** — the process (and resulting artifact) of proving that a payout's net amount is fully explained by its constituent ledger transactions, each traceable to an order.
- **Ledger mirror** — the platform's own persisted copy of processor-side ledger events, built from webhooks, used so reconciliation queries don't depend on live processor calls.
- **Payout status** — the lifecycle state of a payout (pending/in transit, paid, failed, canceled); only "paid" is a terminal success state.

## Going deeper

- Read your chosen processor's documentation on payout objects and the balance-transaction-to-payout relationship (for Connect-shaped platforms, this is usually exposed as a payout object plus a way to list the balance transactions swept into it) — the exact field names and event names matter for real implementation and are worth verifying against current docs rather than assuming.
- Look at how your processor represents payout failure reasons (bank-side rejection codes) — building good seller-facing error messages depends on mapping these to plain language.
- Consider how reconciliation interacts with tax reporting (Lesson 10): annual gross payment volume per seller is typically aggregated from the same transaction-level ledger you're building here, so getting the transaction-to-order link right in this lesson pays off there too.
- Think about multi-connected-account platforms at scale: reconciliation reporting that works for ten sellers by hand-querying does not work for ten thousand — this is where a proper internal admin/reporting layer over the ledger mirror becomes necessary infrastructure, not a nice-to-have.

## Check yourself

1. Why can a single weekly payout include a refund from an order that was placed and originally paid out a month earlier?
2. What are the three layers in the reconciliation data model, and how does a payout relate to an order — directly, or through something else?
3. Why should reconciliation views be built against a persisted ledger mirror rather than live calls to the processor?
4. A seller says "I never got paid" a day after your system shows `payout.paid`. What are the first two things you'd check, and why isn't "the payout was initiated" sufficient evidence they were paid?
5. Name two payout scheduling knobs (besides frequency) a platform might configure differently for a new, unverified seller versus an established one.

<details>
<summary>Answers</summary>

1. Because the payout batch boundary is based on when transactions become available for payout, not on when the original order occurred. A refund is a new ledger transaction dated whenever it's issued, and it falls into whichever payout batch is open at that time — regardless of how old the original order is.
2. Orders (buyer-facing), ledger transactions (accounting-facing), and payouts (bank-facing). A payout does not reference orders directly — it references the set of ledger transactions included in it, and each ledger transaction references the order that produced it. Reconciliation walks payout → transaction → order.
3. Live calls are slow, rate-limited, break during processor outages, and may not have easy access to old historical data. A persisted mirror, built from webhook events, gives you a stable, queryable, historically complete source of truth that you fully control and can join against your own order data.
4. Check the payout's actual status (paid vs. pending vs. failed) in your ledger mirror, updated from the processor's real event stream — not just whether a payout was initiated — and check whether a `payout.failed` event arrived (common cause: bad bank details). "Initiated" only means the transfer was requested; only a "paid" (bank-confirmed) status means funds landed.
5. Delay (minimum days before available funds become payout-eligible) and minimum threshold (balance floor below which a payout doesn't trigger); manual override/pause is a third example, often applied more aggressively to new or unverified accounts as part of risk posture.

</details>

## TL;DR

- A payout is a **batch** of ledger transactions netted together, not a single payment — it almost never equals "this period's sales" because refunds and disputes from earlier periods bleed into later payouts.
- Payout **scheduling** (frequency, delay, minimum threshold, manual override) is a policy knob configured per connected account, often tied to risk posture.
- **Reconciliation** means proving a payout's net amount is explained by its constituent ledger transactions, each traceable back to an order — payout → transaction → order, never payout → order directly.
- Build a **persisted ledger mirror** from processor webhooks; never build reconciliation views as live calls to the processor.
- Payouts have a **lifecycle** (pending, paid, failed, canceled) — only "paid" is a confirmed terminal success; treat "failed" as a first-class, expected case.
- Alert on any mismatch between the sum of a payout's included transactions and its reported net amount — silent mismatches are exactly what audits and angry sellers find later.
- This lesson's ledger mirror is also the foundation for later tax reporting (Lesson 10) and dispute clawback tracking (Lesson 8) — get the order-to-transaction link right here.

*Education, not financial or legal advice.*
