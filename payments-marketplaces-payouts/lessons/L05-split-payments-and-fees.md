# Split Payments and Application Fees
> One buyer charge, cut into pieces before it ever becomes two payouts.

**Tier:** 5/10 - Split Router | **Lesson handle:** `split-payments-and-fees`

## Intuition

Picture a single credit card swipe for $100 at a farmers-market app. The buyer sees one charge, one line on their statement, one moment of "did this work." But behind that one swipe, the money has to become at least two things: the seller's share (what they're owed for the tomatoes) and the platform's cut (what you charge for running the market). If there are three sellers in the cart — tomatoes from one stall, bread from another, honey from a third — that one charge has to become *four* pieces: three seller shares and one platform fee, and they might not even be the same shape (percentage cuts, flat fees, tiered fees).

This is the "split" in split payments: an amount that enters your system as one atomic buyer-facing event and exits as several ledger-facing events, each attributed to a different party, each subject to a different accounting treatment (revenue for you, payable for them), and each potentially released on a different schedule.

The mental model worth holding onto: **splitting is not a payment action, it's an attribution action.** The card network processed one charge. Nothing physically divides that money at the network level. What splits is the *bookkeeping* — who the money belongs to inside your ledger, before your payout process later moves it out the door in Connect-shaped separate transfers.

> **Common misconception:** People assume "split payment" means the card network sends money to two different bank accounts in one transaction. It doesn't. The processor settles one amount to the platform's balance (or lets it flow to a connected account directly, depending on charge type — see Lesson 3). The *split* is your ledger deciding how much of that balance belongs to whom. The multi-destination-transfer part is a separate, later step.

## What's actually happening

Let's build up the pieces in order, because "split payment" is really three sub-decisions stacked together.

**1. What's the seller's share, and what's the fee?**

The simplest split is a flat percentage: platform keeps 10%, seller gets 90%. But real marketplaces often have fee logic that varies by seller tier, category, promotion, or payment method (a debit-card-only checkout might carry lower processing cost than a credit card, and some platforms pass that difference through). The point for this lesson isn't which fee model you pick — it's that *the fee is computed once, at the moment the charge is captured or the order is finalized*, and that computed number becomes a durable fact attached to that charge, not something recalculated later. If you recompute the fee % after the seller's tier changes, old orders should NOT silently reprice — that breaks reconciliation (Lesson 7) and looks like theft from the seller's point of view.

**2. What is the "application fee"?**

In Connect-shaped systems, the platform's cut has a name: the **application fee** (sometimes called a platform fee). It's the amount the platform is *permitted to keep* from a charge that otherwise belongs to a connected account. Conceptually it's the mirror image of the seller's share — application_fee + seller_share (+ any processing fee handling) = the buyer's charge. Because the seller is a distinct legal/financial party (their own connected account, their own KYC — Lesson 4), the application fee has to be tracked as a *separate object* in your system, not just "the leftover after we pay the seller." That's because disputes, refunds, and partial cancellations all need to know "how much of this was ours to begin with" independent of what happens to the seller's part later (Lesson 8).

**3. What's a transfer, and why is it distinct from the charge?**

A **transfer** is the mechanism that moves the seller's share of money from the platform's balance to the connected account's balance. Depending on the charge model (Lesson 3), this can happen automatically as part of charge creation (destination charges with `transfer_data`) or as an explicit, separate action your backend triggers after the fact (separate charges and transfers). Either way, conceptually: **charge is buyer-to-platform-balance; transfer is platform-balance-to-seller-balance.** They are two different money movements, they can fail independently, and they can be reversed independently. A failed transfer doesn't undo a charge; a refunded charge should trigger you to reverse a transfer (or decide not to, if the seller already did the work — a business decision, not a technical one).

**4. What happens with a multi-seller cart?**

This is where splitting stops being "one buyer charge, two destinations" and becomes "one buyer charge, N+1 destinations" (N sellers plus the platform). Two broad shapes exist:

- **One charge, N transfers.** The buyer pays once. The platform receives the full amount into its balance, then fires off N separate transfers, one per seller, each carrying that seller's share minus their piece of the application fee. This is the common pattern because it matches "one cart, one payment method swipe" UX.
- **N charges, N transfers (or N destination charges).** Less common for a single checkout UX, but some systems split the *charge itself* per seller — effectively running the checkout as N mini-orders that happen to be presented together. This trades UX simplicity for cleaner per-seller accounting (each seller's dispute/refund story is isolated to its own charge from the start).

Whichever shape you pick, the multi-seller cart forces you to confront: what if one seller's transfer fails (bad account, over their negative balance limit) while the others succeed? The charge already happened — you can't "partially un-charge" the buyer for just that seller's portion without a real refund action. This is why transfer failures need their own retry/alerting path independent of the original charge succeeding.

## The workflow (copy this)

A general split-payment sequence, independent of specific charge-model plumbing:

```mermaid
sequenceDiagram
    participant Buyer
    participant Platform as Platform Balance
    participant Ledger as Platform Ledger
    participant SellerA as Connected Account A
    participant SellerB as Connected Account B

    Buyer->>Platform: Pay $130 (cart: $80 item A, $50 item B)
    Platform->>Ledger: Record charge $130
    Ledger->>Ledger: Compute split: A share $72, B share $45, platform fee $13
    Ledger->>SellerA: Transfer $72
    Ledger->>SellerB: Transfer $45
    Note over Ledger: $13 remains in platform balance as revenue
    SellerA-->>Ledger: Transfer confirmed
    SellerB-->>Ledger: Transfer confirmed
    Ledger->>Ledger: Mark order fully reconciled
```

**One charge becomes recorded splits, then independent transfers that can each succeed or fail on their own.**

Concretely, the steps:

1. **Compute the split at order finalization**, not at payout time. Persist seller_share and application_fee per line item (or per seller, if items roll up) as immutable facts tied to that order.
2. **Capture the charge** for the full cart total. At this point money is the platform's to hold, not anyone's to spend yet (see Lesson 2 on hold and Lesson 6 on escrow).
3. **Create one transfer per seller** for their computed share. Tag each transfer with the order ID and seller ID so it's traceable back (this tagging is what makes Lesson 7's reconciliation possible at all).
4. **Let the platform's remaining balance be the application fee**, recognized as revenue. Nothing needs to "transfer" this — the platform's fee stays in the platform's own account by construction (it's what's left after seller transfers, not a transfer itself, when using the application-fee-plus-transfer pattern).
5. **Handle partial failure per seller, not per order.** If seller B's transfer fails, seller A still gets paid. Don't roll back A because B failed — that would punish an unrelated seller for someone else's account problem. Alert on the failed leg and retry or manually resolve it.
6. **Record everything with IDs that survive to reconciliation.** A split payment scheme is only as good as its audit trail: given an order, you must be able to answer "how much went to whom, and did every transfer land."

## Produce the artifact

Take a real (or realistic hypothetical) multi-seller cart from your own project and produce a **split ledger table** — one row per money movement, not per order:

| Movement | From | To | Amount | Type | Linked Order/Charge ID |
|---|---|---|---|---|---|
| Charge | Buyer | Platform balance | $130.00 | charge | ord_001 |
| Transfer | Platform balance | Connected Account A | $72.00 | transfer | ord_001 / seller_A |
| Transfer | Platform balance | Connected Account B | $45.00 | transfer | ord_001 / seller_B |
| Fee retained | Platform balance | Platform balance | $13.00 | application_fee | ord_001 |

Then write one paragraph answering: **"If Connected Account B's transfer fails today, what does my system do automatically, and what requires a human?"** If you can't answer that in your own project, that's the gap this lesson exists to close — go define the retry/alert path before you ship split payments.

## Pitfalls

- **Computing fees at payout time instead of order time.** If your fee percentage or seller tier can change, and you compute the split lazily when the payout batch runs, old orders can reprice using new rules. Freeze the split at order finalization.
- **Treating the application fee as "whatever's left over" with no ledger row of its own.** When a partial refund happens later, you need to know exactly how much fee you're entitled to keep or must give back — a phantom "leftover" number can't be adjusted cleanly.
- **Rolling back all transfers in a cart when one fails.** This punishes sellers who did nothing wrong and creates confusing "why was I paid then unpaid" situations. Isolate failures per seller.
- **Forgetting processing-fee burden in the split math.** Depending on your charge model (Lesson 3), the card network / processor fee might come out of the platform's cut, the seller's cut, or be split — decide explicitly and encode it, don't let it default silently to whichever account happens to be charged.
- **Not tagging transfers back to orders and sellers.** A transfer with no linkage to the originating order is a reconciliation dead end (Lesson 7) — you'll be stuck manually matching amounts by eyeballing timestamps.
- **Assuming a successful charge guarantees successful transfers.** They're separate operations against separate accounts (one of which might have KYC/capability issues per Lesson 4) and must be monitored independently.
- **Double-splitting on refunds without a plan.** If a buyer is refunded after sellers were already paid, naively "reversing the split" can push a seller's balance negative. This is the seed of Lesson 8's clawback problem — split logic and refund logic have to agree on who owes what back.

## Terms used

- **Split payment** — dividing one buyer charge's proceeds among multiple parties (one or more sellers plus the platform) inside the ledger.
- **Application fee** — the portion of a charge the platform is entitled to keep from a connected account's proceeds; tracked as its own object, not an implicit leftover.
- **Transfer** — a money movement from the platform's balance to a connected account's balance, distinct from the original charge.
- **Destination charge** — a charge model where funds are routed to a connected account automatically at charge time, with the application fee and transfer built into the charge itself (see Lesson 3).
- **Separate charges and transfers** — a charge model where the charge and the transfer(s) to connected accounts are distinct, explicitly-triggered operations.
- **Multi-seller cart** — a single checkout containing items from more than one seller, requiring the charge to be split across more than one connected account.
- **Ledger row / movement** — an individual, attributable entry recording who money moved from and to, as opposed to an order-level summary.

## Going deeper

- Read how your specific payment processor documents "application fees" versus "transfers" as distinct API objects — the terminology and exact mechanics (automatic vs. manual splitting, whether the fee is specified in cents or basis points) vary by provider and by API version, so verify against current docs rather than assuming.
- Look at how your processor handles a **transfer reversal** — this becomes essential once you connect this lesson to Lesson 8 (disputes) and Lesson 6 (escrow triggers).
- If you're designing fee logic that varies by seller (tiered take-rate, promotional 0% periods, category-based rates), study how to version that fee logic so historical orders keep referencing the rate that applied when they were placed — this is a general "point-in-time pricing" problem, not unique to marketplaces, but it bites marketplace platforms especially hard because sellers audit their payouts.

## Check yourself

1. Why is it wrong to say the card network "splits" the payment between the platform and the seller?
2. In a three-seller cart, if one seller's transfer fails, what should happen to the other two sellers' transfers, and why?
3. Why does the application fee need its own ledger entry instead of being derived as "charge minus transfers" whenever it's needed?
4. What's the difference between "compute the split at order finalization" and "compute the split at payout time," and why does it matter?
5. Name one thing a failed transfer and a failed charge have in common, and one way they're fundamentally different.

<details><summary>Answers</summary>

1. The card network processes one charge to one destination (the platform's balance, or a connected account depending on charge model). Nothing at the network level divides the money among multiple parties — that division happens afterward, in the platform's own ledger and via separate transfer operations.
2. The other two transfers should proceed normally. A failure on one seller's transfer is specific to that seller's account/leg and shouldn't block or reverse payments to unrelated sellers who did nothing wrong — you isolate and retry/alert on the failed leg instead.
3. Because later events (partial refunds, disputes, reconciliation) need to know exactly how much fee the platform was entitled to at the time of the original order, independent of what happens to seller transfers afterward. A derived "leftover" number can't be cleanly adjusted or audited when refunds or reversals occur later.
4. Computing at order finalization freezes the seller-share/fee split as an immutable fact of that specific order, using the rates in effect then. Computing lazily at payout time risks using whatever rates are current at payout, which can silently reprice old orders if fee rules or seller tiers changed in between — breaking the seller's trust and your reconciliation trail.
5. Common: both are money-movement operations that can fail and need monitoring/retry logic; neither should be assumed to succeed just because a prior step succeeded. Different: a charge moves money from the buyer into the platform's control (an external-to-internal movement authorized by the buyer's payment method), while a transfer moves money that's already inside the platform's system out to a connected account (an internal-to-internal-then-external movement, gated by that account's standing, not the buyer's).

</details>

## TL;DR

- Splitting a payment is a **ledger/attribution** action, not something the card network does — one charge in, multiple attributed movements out.
- The **application fee** is the platform's entitled cut; it needs its own tracked object, not "whatever's left."
- A **transfer** moves money from the platform's balance to a connected account and is a distinct operation from the original charge — it can fail independently.
- **Freeze the split at order finalization**, not at payout time, so historical orders don't silently reprice.
- Multi-seller carts turn one charge into N seller transfers (+ the retained fee) — treat each transfer's success/failure independently.
- A failed transfer should never cause you to roll back unrelated sellers' successful transfers in the same order.
- Tag every transfer with its order and seller IDs — this is the backbone of Lesson 7's reconciliation.
- Refunding after payout creates a clawback problem for split math — plan for it now, solve it fully in Lesson 8.
