# Chargebacks, Disputes and Refunds

> The two-sided failure: the buyer disputes after the seller was already paid, and someone has to eat the gap.

**Tier:** 8/10 - Dispute Absorber | **Lesson handle:** `chargebacks-disputes-refunds`

## Intuition

Every lesson so far in this guide assumed the happy path: buyer pays, platform holds, seller gets paid, everyone moves on. This lesson is about what happens when that path breaks *after* step three has already happened.

In one-sided billing, a refund is simple: you gave the money, you can take it back. You still have it. But in a marketplace, by the time a buyer complains, the money has usually already left the building. It went to the seller's payout, and the seller may have already spent it, withdrawn it, or — worse — closed the account. The platform is left holding a claim against money it no longer has.

That's the whole problem in one sentence: **disputes and refunds are demands to reverse a transaction whose funds have already moved on to a third party.** Everything in this lesson is the machinery for handling that gap — who fronts the money, who eventually eats the loss, and how you unwind a transaction that was never a simple two-party exchange to begin with.

Think of it like a relay race where the baton (money) has already been passed to the third runner (the seller) when someone in the stands (the buyer's bank) says "wait, that handoff shouldn't have happened, bring the baton back." Someone has to physically go get it. If the third runner already left the stadium, you're now chasing them, and if you can't catch them, the second runner (the platform) has to produce a baton out of their own pocket.

## What's actually happening

There are three distinct mechanisms in this lesson, and conflating them is the single biggest source of confusion. Get them straight first:

- **Refund** — the seller (or platform, on the seller's behalf) voluntarily agrees to give money back. Cooperative. Usually cheap. The seller (or platform) initiates it.
- **Dispute / chargeback** — the buyer's card-issuing bank forcibly reverses the charge, usually because the buyer complained directly to their bank instead of the seller, or claims fraud, or claims the goods never arrived. Non-cooperative from the seller's side — it happens *to* them. Carries a fee, evidence burden, and reputational cost regardless of outcome.
- **Reversal timing relative to payout** — the variable that decides who is exposed. If the dispute lands before payout, the platform can simply not pay the seller for that order. If it lands after payout, the platform (or its processor) has to claw money back from a seller who may not have it anymore.

That last bullet is the crux of the entire lesson. A chargeback is a known, bounded cost when it's caught before payout — it just erases revenue that was never disbursed. A chargeback after payout is a *credit event*: the platform now has an exposure to a specific seller's solvency, no different in kind from having lent them money.

**Why the seller ends up on the hook at all.** In most Connect-shaped models (see lesson 3), the platform is a Stripe merchant of record or similar for the underlying charge — meaning the payment processor holds the *platform* liable for chargebacks on charges it processed, not the connected seller directly. But the platform's business logic almost always passes that liability through to the seller, because the platform didn't keep the goods or the money — the seller did. So the platform's processor debits the platform, and the platform's ledger then debits the seller's account. Two separate clawback hops, same underlying event.

**The negative balance problem.** When a seller's account is debited for a chargeback and the seller has no funds sitting in escrow (lesson 6) to cover it, the connected account balance goes negative. A negative balance is a claim, not cash — it only becomes real money again if:
1. The seller has future sales, and the negative balance is deducted from those before any payout goes out, or
2. The platform actively debits a linked bank account or card on file, or
3. The seller pays it back some other way (rare, manual, adversarial), or
4. The platform (or its processor, contractually) writes it off and eats the loss.

This is why reserves exist (covered properly in lesson 9) — they're a buffer specifically sized to absorb negative balances before they become the platform's problem.

**Refunds across a split are a mirror-image unwind.** Recall from lesson 5 that a single buyer charge gets split into a seller transfer and a platform application fee. A full refund has to reverse *both* halves, in proportion, or the ledger stops balancing:

- The buyer gets their money back (from the original charge).
- The seller transfer that funded their share must be reversed or debited — same negative-balance mechanics as a chargeback if it already paid out.
- The platform's application fee is typically refunded too — most Connect-shaped models don't let a platform keep a cut of a transaction that got fully undone, though partial refunds and fee-retention policies vary and are a real design decision, not something to assume.

A *partial* refund is worse to model correctly than a full one: you must decide whether the seller's share shrinks proportionally, whether the platform's fee shrinks proportionally, or whether one side absorbs the whole partial refund. There's no universally correct answer — it's a policy call the platform has to make and document, and it needs to be decided before the first refund happens, not improvised during one.

> **Common misconception:** "A refund and a chargeback are basically the same thing, just initiated by a different party." They are operationally very different. A refund is voluntary, fast, cheap, and fully controlled by the platform/seller. A chargeback is compulsory, slow (can take weeks), carries its own fee even if the platform wins the dispute, and comes with a formal evidence-submission process through the card network. Treating them as interchangeable in your system design means your chargeback flow will be missing evidence collection, dispute deadlines, and win/loss outcome handling — all things a refund flow never needs.

```mermaid
sequenceDiagram
    participant Buyer
    participant Bank as Buyer's Card-Issuing Bank
    participant Platform
    participant Seller

    Buyer->>Bank: "I never got this order"
    Bank->>Platform: Chargeback filed (funds pulled back immediately)
    Platform->>Platform: Debit application fee from own revenue
    Platform->>Seller: Debit seller's connected account for their share
    alt Seller balance covers it
        Seller->>Seller: Balance reduced, no further action
    else Seller balance insufficient
        Seller->>Seller: Balance goes negative
        Note over Seller,Platform: Recovered from future sales,<br/>reserve, or written off
    end
    Platform->>Bank: (Optional) Submit evidence to dispute the chargeback
    Bank-->>Platform: Win: funds returned. Lose: chargeback stands.
```

**The clawback cascades through both sides of the split, and if the seller can't cover it, the negative balance becomes the platform's problem to recover or absorb.**

## The workflow (copy this)

This is the sequence a platform needs to design for — not code, but the decision path every refund or dispute has to go through.

1. **Classify the event.** Is this a voluntary refund request (buyer contacted seller/platform support) or an involuntary dispute (buyer's bank notified you directly)? They enter different pipelines.
2. **For refunds — check payout status of the underlying order.**
   - Not yet paid out: reverse the pending transfer before it happens. Cheapest path, no clawback needed.
   - Already paid out: this becomes a debit against the seller's current or future balance. Flag it, don't pretend it's free.
3. **For refunds — decide the split policy** (this must already be documented policy, not decided ad hoc):
   - Does the platform's application fee get refunded, partially or fully?
   - On a partial refund, does the seller's share shrink proportionally or does the platform absorb it (or vice versa)?
4. **For disputes — collect and submit evidence before the deadline.** Card networks give a limited response window. Evidence typically includes proof of delivery, communication logs, service records — a formal, time-boxed process, not a support ticket.
5. **For disputes — debit the seller's connected account immediately**, regardless of whether the platform intends to fight the dispute. The clawback happens now; a win later credits it back.
6. **Check for negative balance.** If the debit exceeds the seller's available balance, the account goes negative. Decide recovery order: reserve funds first (if any exist), then future payouts, then linked bank debit, then write-off.
7. **Reconcile.** Every refund and dispute resolution must tie back to the original order and the original payout batch (lesson 7) so the platform's books, the seller's books, and the buyer's statement all agree on what happened and why.
8. **Record the outcome for risk scoring.** Dispute rate and refund rate per seller feed directly into the reserve and risk-hold decisions in lesson 9 — this lesson's output is next lesson's input.

## Produce the artifact

Draw the **state diagram for a single order's dispute lifecycle** — not the money movement (that's the sequence diagram above), but the states the order itself moves through and what triggers each transition. Use this shape:

```mermaid
stateDiagram-v2
    [*] --> Paid
    Paid --> PaidOut: payout batch runs
    Paid --> Refunded: voluntary refund, pre-payout
    PaidOut --> Refunded: voluntary refund, post-payout (clawback)
    PaidOut --> Disputed: buyer files chargeback
    Disputed --> DisputeWon: evidence accepted
    Disputed --> DisputeLost: evidence rejected or not submitted
    DisputeWon --> PaidOut: funds restored
    DisputeLost --> ClawedBack: seller debited
    ClawedBack --> Recovered: balance covered
    ClawedBack --> WrittenOff: seller balance insufficient, no recovery
```

Do this for your own marketplace idea (real or hypothetical) and answer, in writing, for each transition: *who initiates it, and within what time window?* If you can't answer that for a transition, that's a gap in your design, not a detail to fill in later.

**A one-line caption for your own diagram once you draw it: state the trigger and the deadline for the transition you're least sure about.**

## Pitfalls

- **Refunding the full amount without checking payout status.** If the order already paid out and you issue a refund from the platform's own operating funds without also debiting the seller, the platform silently eats every refund forever. This is the single most common design bug in first-pass marketplace refund logic.
- **Treating chargeback wins as "nothing happened."** Even a won dispute usually carries a non-refundable dispute fee from the processor. A pattern of disputes — win or lose — is a cost and a risk signal, not a null event.
- **No documented partial-refund split policy.** Teams often ship full-refund handling and improvise partial refunds order by order. This produces inconsistent seller payouts and support nightmares. Decide the policy before the first partial refund, not during it.
- **Ignoring the evidence deadline.** Card network dispute windows are real and short. A platform that doesn't build evidence collection into the seller's support flow will lose disputes by default (non-response), not on the merits.
- **Assuming a negative balance is inert.** A negative connected-account balance sitting unresolved is a real receivable the platform is carrying. It should show up in the platform's own financial reporting, not just as a flag on a seller record nobody reviews.
- **Conflating "seller closed their account" with "liability closed."** If a seller with a negative balance closes or is removed from the platform, the debt doesn't disappear — it becomes the platform's write-off, and that should be a deliberate accounting decision, not a side effect of account deletion.
- **Fabricating "typical" chargeback fee amounts or dispute win rates.** These vary by processor, region, and agreement, and change over time. Don't put a specific number in a design doc unless you've pulled it from your own processor's current documentation.

## Terms used

- **Chargeback** — a forced reversal of a card charge, initiated by the buyer's card-issuing bank rather than the merchant, usually following a buyer complaint or fraud claim.
- **Dispute** — the broader process a chargeback triggers: evidence submission, network review, and a win/lose outcome. "Dispute" and "chargeback" are often used interchangeably in casual conversation but the dispute is the process, the chargeback is the money event.
- **Refund** — a voluntary reversal of a charge, initiated by the seller or platform rather than compelled by the buyer's bank.
- **Clawback** — recovering funds already disbursed to a seller, typically by debiting their connected account balance.
- **Negative balance** — a connected account balance below zero, representing money owed back to the platform that hasn't yet been recovered.
- **Merchant of record** — the party contractually and financially responsible for a card charge in the eyes of the payment processor and card networks (see lesson 3); usually the platform in Connect-shaped models, even though the seller is who actually fulfilled the order.
- **Application fee** — the platform's cut of a split transaction (see lesson 5); its treatment on refund is a policy decision, not a given.
- **Evidence submission** — the formal documentation a merchant provides to a card network to contest a chargeback within a fixed deadline.
- **Reserve** — funds held back from a seller's available balance specifically to cover future disputes or refunds (fully covered in lesson 9).
- **Write-off** — a platform's decision to formally absorb an uncollectible negative balance as a loss rather than continue pursuing recovery.

## Going deeper

- Read your actual payment processor's current documentation on dispute handling and evidence requirements for the specific card networks you'll support — this guide deliberately avoids naming fees, deadlines, or win-rate figures because they're processor-specific and change over time; get them from the primary source, not a study guide.
- Look at how your chosen Connect-shaped provider structures the clawback API call — is it a transfer reversal, a balance debit, or a separate "chargeback" object? The mechanics differ by provider and shape how much of this you build versus get for free.
- Consider how dispute handling interacts with the identity verification work from lesson 4 — a seller who fails KYC re-verification while carrying a negative balance is a genuinely hard edge case worth designing for explicitly.
- Skim how consumer protection regulation (e.g., card network rules, and in some jurisdictions statutory buyer protections) shapes what a platform is *required* to do versus what it chooses to do — this guide is education, not legal advice, and the actual rules governing your specific market are something to verify with counsel or your processor's compliance documentation, not inferred from general principles.

## Check yourself

<details>
<summary>Questions</summary>

1. Why does the timing of a dispute relative to the payout schedule matter more than the dispute's outcome?
2. A buyer requests a refund on an order that already paid out. Walk through what has to happen on the platform's ledger, on the seller's balance, and on the buyer's statement.
3. What's the difference between a refund and a chargeback, and why does that difference matter for how a platform builds its support flow?
4. Why can't a platform just always keep its application fee on every refund, or always refund it in full? What has to be decided instead?
5. A seller's account goes negative after a chargeback and then the seller deletes their account. Does the platform's liability disappear too? Why or why not?

</summary>
<details>
<summary>Answers</summary>

1. Because timing determines whether the platform is stopping money that hasn't moved yet (cheap, simple) or clawing back money that already left (a credit event with real risk of non-recovery). The dispute's win/lose outcome affects whether the platform eventually gets made whole, but the operational cost and exposure is created by the timing, not the outcome.
2. Platform: process the refund against the buyer's original charge. Seller: debit the connected account balance for their share of the order (it may go negative if they have no available balance). Buyer: sees the refund on their statement, tied back to the original charge. All three must reconcile back to the same order ID.
3. A refund is voluntary and initiated by the seller/platform; a chargeback is compulsory and initiated by the buyer's bank, with a formal evidence process and deadline. A support flow needs refund handling to be fast and low-friction, but needs chargeback handling to include structured evidence collection and deadline tracking — a generic "process a refund" button doesn't cover the chargeback case.
4. Because a full refund undoes the entire transaction, including (in most designs) the service the platform's fee was paying for — refunding nothing means the platform keeps revenue for a transaction that didn't happen. But on partial refunds, there's no single correct proportional split, so the platform must explicitly decide and document the policy rather than let it vary order to order.
5. No — the debt was created by the chargeback event, not by the account's continued existence. Deleting the account doesn't erase a negative balance; the platform has to explicitly decide to pursue recovery through other means or formally write it off. Treating deletion as automatic resolution just hides the loss instead of accounting for it.

</details>
</details>

## TL;DR

- A chargeback or refund is a demand to reverse a transaction whose money may have already moved to the seller — that gap is the whole problem.
- Refunds are voluntary and platform/seller-initiated; chargebacks are compulsory, bank-initiated, and carry a formal evidence process with a deadline.
- If the dispute lands before payout, the platform just withholds funds. After payout, it must claw back from the seller's balance.
- A seller's connected account can go negative when a clawback exceeds their available balance — that's a real receivable, not a dead flag.
- Recovery order for a negative balance: reserve, then future payouts, then linked bank debit, then write-off — decide this order deliberately.
- Refunding across a split means unwinding both the seller's transfer and the platform's application fee, and partial refunds need an explicit, pre-decided split policy.
- Every refund and dispute outcome must reconcile back to its original order and payout batch, and feeds seller risk scoring for reserves (lesson 9).
- Never fabricate specific fee amounts, deadlines, or win rates — they're processor- and region-specific; verify against your processor's current documentation.
