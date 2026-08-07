# Charge, Hold, Payout
> The marketplace money flow isn't one event — it's three separable steps running on three different clocks.

**Tier:** 2/10 - Flow Tracer | **Lesson handle:** `charge-hold-payout`

## Intuition

In the billing guide, money moved in one direction on one clock: customer pays, you keep it. In a marketplace, money passes *through* the platform on its way to someone else, and that changes everything about timing.

Think about a food-delivery app. The customer's card gets charged the moment they tap "order" — that's instant, synchronous, done in a couple of seconds. But the restaurant doesn't get their cut the moment the charge clears. They get paid on some later schedule — maybe daily, maybe weekly — after the platform has had a chance to see whether the order actually went fine. If the customer disputes the charge, or the order gets refunded because the restaurant was closed, the platform needs to be able to unwind that money before it's irreversibly gone out the door.

That gap between "money came in" and "money went out" is not an accident or a processing delay you're stuck with. It's a deliberate design choice, and understanding *why* the gap exists — and what state the money is in while it sits there — is the whole lesson.

The mental model to build here: **charge**, **hold**, and **payout** are three separable steps, each with its own trigger, its own clock, and its own failure modes. A platform can charge a buyer in one second and payout a seller thirty days later, and every day in between the money is sitting in a defined, trackable state — not just "in limbo."

## What's actually happening

### Three steps, three clocks

1. **Charge** — the buyer's payment method is debited. This happens synchronously (or near-synchronously) at the moment of purchase, exactly like the one-sided billing case you already know. The buyer's bank clears the charge, funds move toward the platform's payment processor, and from the buyer's point of view the transaction is over.

2. **Hold** — the money sits somewhere before it's released to the seller. This is not a physical vault; it's a *state* on a ledger. The platform's payment processor (or the platform's own ledger, or both) tracks the money as belonging to a specific connected account, in a specific status, not yet eligible for payout. The hold period can be seconds, or it can be weeks, depending on the platform's risk posture and business needs.

3. **Payout** — the money actually moves out of the platform's control to the seller's bank account. This happens on a schedule (daily, weekly, on-demand) and is a completely separate operation from the charge. Payouts are typically *batched*: many charges accumulate, and one payout transfers the net total.

Each of these steps can fail or be reversed independently. A charge can fail at authorization. A held balance can be seized to cover a refund before it's ever paid out. A payout itself can fail (bad bank details, closed account) and get returned to the platform. Because these are separable steps, the platform needs to track state transitions for money, not just log "a payment happened."

> **Common misconception:** "The buyer's charge *is* the seller's payout, just routed through the platform." No — they are two distinct financial events, often on entirely different schedules, sometimes in different currencies, and separated by a hold period whose entire purpose is to let the platform intervene between them.

### Why the hold exists at all

Skipping the hold — charging the buyer and instantly paying the seller — is possible and some low-risk, high-trust flows do something close to it. But for most marketplaces, the hold exists because of a few real problems that only show up *after* the charge:

- **Chargebacks and disputes.** A card network dispute can arrive days or weeks after the original charge. If the seller has already been paid and disappears, the platform is left holding the loss (this is explored fully in the Dispute Absorber lesson — for now, just know the risk exists and the hold is the platform's main defense against it).
- **Refunds and cancellations.** Orders get canceled, items don't ship, services don't get delivered. A refund is trivial to process if the money hasn't left the platform yet; it's a clawback problem if it has.
- **Fraud review.** Some charges look risky — new seller, unusual order size, mismatched signals — and warrant a manual or automated review window before funds are released.
- **Verification gates.** A seller who hasn't completed identity verification yet (see the Identity Verifier lesson) may not be payout-eligible at all, so their earnings sit in a held state regardless of dispute risk.

The hold period is the platform's buffer between "we have the buyer's money" and "we've committed it to the seller by paying out." Every day of hold is a day the platform can still act cheaply. Once payout happens, reversing the seller's side becomes a clawback — asking someone for money back, which is far harder than simply not sending it.

### Gross vs. net

A single order produces more than one number, and mixing them up is the single most common bookkeeping mistake in this domain.

- **Gross amount** — what the buyer was charged. This is the number that shows up on the buyer's statement and in the platform's revenue-adjacent reporting.
- **Fees** — processing fees (the cost of running the card), the platform's own application fee or commission, and any other deductions (taxes withheld, referral fees, etc.).
- **Net amount** — what actually lands in the seller's payout. Net = Gross − Fees − Refunds attributable to that order.

These numbers diverge for reasons beyond simple math: fees can be charged to different parties depending on the account model (covered in the Account Modeler lesson), refunds can happen after a payout already went out (creating a negative adjustment against a future payout), and currency conversion can introduce its own gross/net gap when buyer and seller currencies differ.

The practical consequence: a seller's payout is almost never simply "sum of charges I received." It's a net figure that has already absorbed fees and any refund activity, and a platform that reports gross numbers to sellers as if they were net (or vice versa) will generate support tickets and mistrust fast.

### The three states of held money

It helps to think of a seller's balance as living in one of a few buckets at any moment:

- **Pending / not yet available** — the charge succeeded, but the hold period hasn't elapsed, or the funds haven't cleared from the processor's perspective yet.
- **Available** — the hold has cleared and the funds are eligible to be included in the next payout.
- **Paid out** — the funds have actually been transferred to the seller's bank account. This is the only bucket where the money has left the platform's control.

A refund or dispute after the money moves to "paid out" is what creates a clawback situation — the platform may need to debit the seller's *future* available balance, or, if there isn't enough future balance, chase the seller directly. This is exactly why the hold exists: every dollar still in "pending" or "available" is a dollar the platform can net a refund against for free; every dollar in "paid out" is a dollar it might have to ask for back.

```mermaid
stateDiagram-v2
    [*] --> Charged: buyer pays
    Charged --> Pending: funds routed to connected account
    Pending --> Available: hold period elapses / clears
    Available --> PaidOut: payout batch runs
    Pending --> Refunded: refund or dispute before hold clears
    Available --> Refunded: refund debits available balance
    PaidOut --> Clawback: refund or dispute after payout
    Refunded --> [*]
    PaidOut --> [*]
    Clawback --> [*]
```

**A dollar is cheapest to refund while it's still Pending or Available — once it crosses into PaidOut, a refund becomes a clawback.**

### Tracing one order end to end

Walk a single order through all three steps and both ledgers (platform and seller) to see how the clocks diverge:

```mermaid
sequenceDiagram
    participant Buyer
    participant Platform
    participant Processor as Payment Processor
    participant Seller

    Buyer->>Platform: Places order ($100)
    Platform->>Processor: Charge buyer's card
    Processor-->>Platform: Charge succeeds (t=0)
    Note over Processor: $100 held on connected<br/>account, status = pending
    Processor-->>Processor: Hold period elapses (t=+2 days)
    Note over Processor: Status = available<br/>(minus fees, e.g. net $94)
    Processor->>Processor: Payout batch runs (t=+7 days, scheduled)
    Processor->>Seller: Transfer $94 net to seller bank account
    Note over Buyer,Seller: Charge happened at t=0.<br/>Payout happened at t=+7 days.<br/>These are different events on different clocks.
```

**The charge clock and the payout clock are independent — a successful charge today says nothing about when (or whether) the seller sees the money.**

## The workflow (copy this)

When you're mapping or designing the money flow for a marketplace feature, work through it in this order:

1. **Identify the charge trigger.** What buyer action causes money to be pulled? (Checkout, subscription renewal, usage-based billing event.) Confirm it's synchronous from the buyer's perspective even if downstream processing isn't.
2. **Define the hold state and its entry condition.** The instant a charge succeeds, where does the money "live"? What status does it carry, and which system is the source of truth for that status — your own ledger, or the payment processor's?
3. **Enumerate what can interrupt the hold.** List every event that can pull money out of the hold before payout: refund, dispute, chargeback, seller-verification failure, manual fraud hold. For each, note whether it's initiated by the buyer, the seller, the platform, or an external party (the card network).
4. **Define the hold's exit condition (the release trigger).** Is it purely time-based ("clears after N days"), event-based ("clears when order marked delivered"), or a combination? Name the actual trigger — don't leave it as "eventually."
5. **Define the payout trigger and cadence.** Is payout on a fixed schedule (daily/weekly), triggered per-order, or on-demand? This is a separate decision from the hold's release condition — funds can be "available" for days before a scheduled payout batch actually sweeps them out.
6. **Compute gross vs. net at each checkpoint.** For the amount shown to the buyer (gross), the amount tracked as the seller's available balance (net of fees), and the amount that leaves in the payout (net of fees and any interim refunds) — write down which number is which. Never let "the amount" be ambiguous in a diagram or a ticket.
7. **Draw the state diagram for money status**, not just the happy path. Include the "money already paid out, now needs to be clawed back" branch even if you hope never to hit it — that branch is where real platforms get hurt.

## Produce the artifact

Take a marketplace scenario — your own product, or a placeholder like "a freelance marketplace where clients pay for completed gigs" — and produce:

1. **A timeline sketch** (even in plain text) showing, for one order: the charge timestamp, the hold-clears timestamp, and the payout timestamp, with the gross amount at charge and the net amount at payout labeled separately.
2. **A one-paragraph answer** to: "What event releases this seller's held funds, and what event(s) could pull those funds back out of the hold before that release happens?"
3. **A short table** listing the states money can be in (pending, available, paid out, refunded, clawback) and, for each, whether a refund at that state is free (net against available balance) or costly (requires clawback / debiting a future payout).

This artifact is the thing you'd bring into a design review before writing any payout-scheduling code — it forces you to name the triggers instead of hand-waving "the money eventually gets to the seller."

## Pitfalls

- **Treating charge and payout as one event.** The most common conceptual error. They have different triggers, different failure modes, and often different currencies. Design them as separate state machines that happen to be linked by an order ID.
- **Confusing "available" with "paid out."** A seller-facing balance screen that shows "available" funds is showing money that has cleared the hold but has *not yet left the platform*. Sellers (and support teams) routinely misread "available" as "already in my bank," which causes confusing support tickets when a payout is still days away.
- **Reporting gross where net is expected, or vice versa.** If a seller's order confirmation shows the gross ($100) but their payout report shows net ($94) with no visible fee breakdown, every seller will assume something was stolen. Always show the bridge: gross → fees → net.
- **Assuming the hold period is fixed and simple.** In real systems it's often a function of account risk, account age, industry, and jurisdiction — not a single constant. Don't hardcode "funds clear in 2 days" as a business rule without checking whether that's actually true for every seller type on the platform.
- **Forgetting that a payout itself can fail.** A payout can bounce (closed bank account, failed KYC re-check, sanctions match). That returned money re-enters the hold — plan for that state transition too, not just the forward path.
- **Ignoring the clawback branch until it happens in production.** Because refunds-after-payout are rare relative to normal refunds, teams often build only the "refund from available balance" path and discover the clawback path doesn't exist the first time a real dispute lands after a seller's already been paid.

## Terms used

- **Charge** — the act of debiting a buyer's payment method for an order.
- **Hold** — the period and ledger state during which funds have been charged but not yet paid out to the seller.
- **Payout** — the transfer of funds from the platform's control to the seller's bank account.
- **Gross** — the full amount charged to the buyer before any fees or deductions.
- **Net** — the amount remaining after fees and refunds are deducted; what the seller actually receives.
- **Pending balance** — funds that have been charged but have not yet cleared the hold period.
- **Available balance** — funds that have cleared the hold and are eligible for the next payout.
- **Clawback** — reclaiming funds already paid out to a seller, typically by debiting a future payout or contacting the seller directly.
- **Connected account** — the seller-side account within the platform's payment infrastructure that funds are routed to and paid out from (introduced fully in the Account Modeler lesson).

## Going deeper

- The hold period you design here is the direct precursor to the escrow-as-pattern discussion in the Escrow Holder lesson — escrow is essentially a more formal, sometimes regulated version of "the hold," triggered by explicit events (delivery confirmation, milestone approval) rather than just time.
- Payout scheduling and batching — how many orders get bundled into one payout, and how that batch reconciles back to individual orders — is covered in depth in the Payout Reconciler lesson.
- The specific mechanics of *who* the fee burden and dispute liability fall on (platform vs. seller vs. buyer) depend heavily on the account model chosen, which is the subject of the very next lesson, Platform vs. Connected Accounts.
- If you want to see this pattern in the wild without fabricating numbers yourself, read any major payment platform's own documentation on "available vs. pending balance" and "payout schedule" for their connected-account or marketplace product — the concepts map directly onto what's taught here, and the platforms document their actual current hold/payout timing far better than any static guide can.

## Check yourself

1. Why can't a platform simply forward the buyer's charge straight to the seller's bank account in one atomic operation, in most real marketplace designs?
2. A seller sees "$500 available" in their dashboard. Has that money reached their bank account? What would you tell them if they ask when it will?
3. What is the difference between a refund issued while an order's funds are still "pending," and a refund issued after those funds have already been paid out?
4. Name two different events that could each independently trigger the release of a hold on a specific order's funds.
5. Why is it misleading to describe a seller's payout amount as "the sum of what buyers paid for their orders"?

<details><summary>Answers</summary>

1. Because the platform needs a buffer to handle disputes, refunds, cancellations, and fraud/verification checks that can only be discovered after the charge has already happened. Instant forwarding removes the platform's ability to intervene before money is irreversibly out the door.
2. No — "available" means the hold has cleared and the funds are eligible for the next payout, not that they've been transferred yet. Tell them the actual payout happens on the next scheduled payout run (or on-demand trigger, if the platform supports that), and point them to the payout schedule.
3. A refund from "pending" (or "available") funds is a simple ledger adjustment — the money never left the platform, so it's just netted out. A refund after payout is a clawback: the platform has to reclaim money that already left its control, usually by debiting a future payout or contacting the seller directly, which is harder and can fail.
4. Any two of: elapsed hold period (time-based), an order-status event like delivery/completion confirmation, seller passing a required verification check, or a manual fraud-review clearance.
5. Because the payout amount is net of processing fees, the platform's application fee/commission, and any refunds attributable to those orders — it's never simply the raw sum of buyer charges (gross).

</details>

## TL;DR

- Charge, hold, and payout are three separable steps on three different clocks, not one event.
- The hold exists specifically to give the platform a cheap window to handle refunds, disputes, fraud review, and verification gates before money is irreversibly sent to the seller.
- Money sits in a trackable state (pending → available → paid out) between charge and payout — it's a ledger status, not a mystery gap.
- Gross (what the buyer paid) and net (what the seller receives) are different numbers, separated by fees and any interim refunds — never conflate them in reporting.
- Refunding from "pending" or "available" balance is cheap; reclaiming money already paid out is a clawback and is much harder.
- A payout itself can fail and re-enter the hold state — design for that reversal path, not just the forward one.
- "Available" in a seller's dashboard does not mean "in my bank account" — that distinction is a frequent source of seller confusion.
