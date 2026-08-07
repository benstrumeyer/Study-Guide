# Fraud and Risk on Both Sides
> In a marketplace, fraud isn't one problem with two victims — it's two different attack surfaces, and the platform sits underneath both of them holding the bag.

**Tier:** 9/10 - Risk Steward | **Lesson handle:** `fraud-and-risk-two-sided`

## Intuition

In one-sided billing, fraud has a simple shape: someone uses a stolen card to buy your product, you eat a chargeback, you move on. It's unpleasant but it's *your* loss, against *your* risk model, on *your* one ledger.

A marketplace breaks that simplicity in two directions at once. Buyers can still defraud the platform — stolen cards, friendly fraud, chargeback abuse — but now there's a seller sitting between the buyer's money and the platform's balance sheet, and that seller can *also* be the fraud. A seller can take orders and never ship. A seller can collect payouts against fabricated sales. A seller can be a shell account laundering money through fake transactions. And critically: by the time either kind of fraud is detected, the platform has often already paid the seller out and cannot get that money back from them — so the platform, not the buyer and not the seller, ends up holding the loss.

That's the core idea of this lesson: in a two-sided system, risk isn't "will this transaction get reversed" — it's "who is holding the money when it does, and can the platform actually claw it back from there." Reserves, rolling reserves, and risk holds exist because the answer to "can we claw it back" is so often no.

## What's actually happening

### Two fraud surfaces, not one

**Buyer-side fraud** looks the way it always has in card-not-present commerce: stolen card numbers, account takeover, "friendly fraud" (a legitimate cardholder disputes a charge they actually authorized, often to get a free good or service), and promo/coupon abuse. The victim of a successful buyer-side fraud is whoever ends up eating the chargeback — and in a marketplace, that's frequently the platform, not the seller, because the platform is the merchant of record on the card network rails (see Lesson 3's discussion of who the processor considers "the merchant").

**Seller-side fraud** is the pattern that doesn't exist in one-sided billing at all. A seller can:
- Take payment for goods or services and never deliver ("non-fulfillment").
- Sell counterfeit, misrepresented, or prohibited goods.
- Run collusive transactions — a seller and a "buyer" who are the same bad actor, generating fake sales to extract payouts, sometimes using stolen cards to fund the buyer side (this is money laundering with extra steps: dirty card money in, "clean" payout out).
- Onboard as a shell business specifically to cash out before anyone notices the account is fraudulent — a "bust-out."

These two surfaces interact. A seller running a bust-out scheme often *uses* stolen cards as the buyer-side funding source, so a spike in buyer-side chargebacks against one connected account is frequently the first signal of seller-side fraud, not a separate problem.

### Why the platform holds the loss

This is the structural fact that makes marketplace risk different from one-sided risk, and it comes straight out of the charge/hold/payout timing from Lesson 2. A charge happens now. A payout happens later — sometimes days later, sometimes on the far side of a delayed-payout hold from Lesson 6. A dispute can arrive weeks after that.

Walk the sequence: buyer's card is charged, funds sit in the platform's available balance, the seller is paid out per the payout schedule, and *then* the buyer disputes the charge. The money the buyer paid has already left the platform's control and landed in the seller's bank account. The card network doesn't ask the seller for the money back — the card network debits whoever it considers the merchant of record, which in most Connect-shaped models is the platform. The platform now has a negative balance against that connected account (this is the clawback problem, developed fully in Lesson 8) and has to try to recover it from a seller who may have already spent it, closed the account, or never intended to make good in the first place.

So the platform is structurally positioned as first-loss capital for two-sided fraud: it fronts the payout speed sellers want, and it absorbs the gap when a dispute lands after the money is gone. This isn't a bug that better fraud detection eliminates — it's the shape of holding money you don't own and moving it faster than disputes resolve. Detection reduces how often it happens; it doesn't remove the exposure.

> **Common misconception:** "If we do good KYC/KYB at onboarding, we've solved seller fraud." Verifying *who* a seller is (Lesson 4) stops fake identities and shell registrations, but it does nothing about a real, verified person or business choosing to defraud buyers after onboarding, or a legitimate account slowly drifting into a scheme once they see how the payout timing works. Identity verification and fraud risk are related but separate controls — one answers "is this a real entity," the other answers "is this entity behaving safely right now."

### Reserves as the buffer

If the platform can't fully prevent seller-side loss and can't always claw it back after the fact, the remaining lever is to *not hand over all the money in the first place*. That's what a reserve is: the platform holds back a portion of a seller's payout — keeping it in the platform's available balance rather than transferring it out — as a buffer against future disputes, refunds, or discovered fraud on that seller's account.

A **flat reserve** withholds a fixed percentage or amount from every payout, released after a fixed period (for example, holding back a slice of each payout for a set number of days before it becomes payable). It's simple and predictable for the seller, but it applies the same brake to a low-risk seller and a high-risk one.

A **rolling reserve** is the more targeted version: instead of a fixed cutoff, some percentage of *each* payout is held back on a rolling window, so at any given moment the platform is sitting on, say, the last N days' worth of held-back funds from that seller, continuously refreshed as older held amounts age out and new ones get added. The effect is a reserve balance that always covers roughly the platform's chargeback/refund window, without ever fully unfreezing the seller's payouts or fully committing to a one-time hold. Platforms typically apply rolling reserves selectively — to sellers with elevated risk signals (new accounts, high dispute rates, certain business categories) — rather than uniformly, since a reserve is a real cost to a seller's cash flow.

A **risk hold** is different in kind from a reserve: it's not a routine percentage skim, it's an event-triggered freeze. Something about a specific transaction, account, or pattern crosses a threshold — an unusual spike in volume, a cluster of disputes, a mismatch between claimed business activity and actual transaction patterns — and the platform pauses payout (or a portion of it) for manual review before it releases. A risk hold is investigative and temporary by design; a reserve is a standing buffer that's part of the seller's normal operating terms.

```mermaid
flowchart TD
    A[Seller's charge settles] --> B{Risk signal on this account?}
    B -- No elevated risk --> C[Standard payout schedule applies]
    B -- Elevated risk profile --> D[Rolling reserve withholds a % of each payout]
    D --> E[Held amount ages out and releases after the reserve window]
    B -- Specific trigger event --> F[Risk hold freezes payout for review]
    F --> G{Review outcome}
    G -- Cleared --> C
    G -- Confirmed fraud/high loss risk --> H[Funds retained toward loss recovery, account restricted]
```
**One-line takeaway:** most sellers just get paid on schedule; reserves are a standing brake on risky accounts, risk holds are an emergency stop for specific events.

### Where the loss actually lands

None of these buffers make the platform whole automatically — they change the odds and the size of the gap the platform has to cover. Think of it as three lines of defense, each catching less than the one before it:

1. **Prevention** — KYC/KYB at onboarding, transaction monitoring, velocity checks, category restrictions — stops some fraud before money moves at all.
2. **Buffers** — reserves and risk holds keep a slice of the seller's money inside the platform's control so that when a dispute *does* land, there's something to net it against without going negative.
3. **Absorption** — whatever gets through both of the above becomes a loss the platform (or, per its terms of service, sometimes the seller via a negative balance carried against future earnings) has to eat.

The size of layer 3 is a direct function of how well layers 1 and 2 are tuned — too little reserve and disputes routinely exceed what's held back; too much reserve and sellers churn off the platform because their cash flow is strangled. There's no fraud-proof setting; there's a chosen risk appetite.

## The workflow (copy this)

A practical way to reason about risk posture for a connected account, whether you're designing the system or just reading one:

1. **Classify the fraud surface.** Is the signal buyer-side (chargebacks, disputed charges) or seller-side (non-fulfillment complaints, identity mismatches, unusual payout-then-vanish patterns)? They call for different responses.
2. **Check what's already been paid out.** Cross-reference the flagged activity against the payout schedule (Lesson 7) — is the disputed money still in the available balance, or has it already crossed into the seller's bank account? This determines whether you're preventing a loss or chasing one.
3. **Decide: buffer or hold?** If the account has an ongoing elevated-risk profile (new, high dispute rate, high-risk category), a rolling reserve is the standing tool. If it's a specific incident, a risk hold on the affected payout is the targeted tool. Reach for the smaller intervention that covers the actual exposure — a risk hold shouldn't quietly become a permanent reserve, and a reserve shouldn't substitute for investigating a live incident.
4. **Size the buffer to the exposure window.** A reserve only protects you for disputes that arrive within its window. If your typical dispute lands 60 days after the charge and your reserve only covers 14, the buffer is decorative.
5. **Net any loss against the held funds first**, then pursue the remainder against the seller's future earnings or outside the platform, before writing it off as absorbed by the platform.
6. **Feed outcomes back into classification.** An account that triggers repeated holds should escalate — tighter reserve, category restriction, or offboarding — rather than being treated as independent one-off incidents each time.

## Produce the artifact

Sketch a one-page **risk posture table** for three hypothetical connected accounts on a marketplace you're designing (or one you use). For each, note: account age/profile, dispute rate, current reserve treatment (none / flat / rolling), and whether a risk hold has ever fired. Then write one sentence per account on what would make you tighten or loosen their treatment. This is the artifact a risk or trust-and-safety function actually produces and revisits — not a one-time diagram but a living table that changes as accounts behave.

| Account | Profile | Dispute rate | Reserve | Risk hold history | Next move |
|---|---|---|---|---|---|
| Example: new seller, 3 weeks old | High-ticket category, no track record | n/a (too new) | 10% rolling, 30-day window | none | Keep reserve until 90 days of clean history |
| Example: established seller, 2 years | Steady volume, low complaints | Below platform's internal threshold | none | none | No change; candidate for reserve removal if policy allows |
| Example: seller with recent spike | Volume tripled in a week, mismatched business description | Rising | Flat reserve applied ad hoc | One hold fired last month, cleared | Escalate to rolling reserve + manual review of next payout |

## Pitfalls

- **Treating reserves as a fraud filter instead of a loss buffer.** A reserve doesn't stop fraud — it just makes sure some money is still around when the fraud is discovered. If nothing is caught until after the reserve window closes, the reserve did nothing.
- **Applying a uniform reserve to everyone.** This either under-protects genuinely risky sellers or over-penalizes low-risk ones — both are avoidable with even coarse risk segmentation.
- **Forgetting that buyer-side and seller-side fraud correlate.** A cluster of buyer disputes against one connected account is often the leading indicator of seller-side fraud (see the bust-out pattern above), not a set of unrelated one-off buyer problems.
- **Confusing a risk hold with a permanent account state.** A hold that never resolves either way (never cleared, never escalated) is a process failure, not a safety measure — it just quietly damages a possibly-legitimate seller's cash flow indefinitely.
- **Assuming the reserve window matches the dispute window.** Card network dispute windows and marketplace-specific complaint windows aren't automatically aligned with whatever reserve period you configure; the buffer has to be sized to the actual exposure, not to a round number.
- **Ignoring the negative-balance mechanics.** When a loss exceeds what's held in reserve, the shortfall becomes a negative balance against the seller's account (formalized in Lesson 8) — designing risk policy without knowing what happens past that point leaves a gap in the actual loss story.

## Terms used

- **Buyer-side fraud** — Fraud where the buyer (or someone impersonating one) is the bad actor: stolen cards, account takeover, friendly fraud.
- **Seller-side fraud** — Fraud where the seller is the bad actor: non-fulfillment, misrepresentation, collusive/self-dealing transactions, bust-outs.
- **Bust-out** — A scheme where a seller onboards, builds up transaction volume (often funded by stolen cards on the buyer side), and cashes out before the pattern is caught.
- **Reserve** — A standing portion of a seller's payouts withheld by the platform as a buffer against future disputes or losses.
- **Flat reserve** — A reserve that withholds a fixed percentage/amount per payout, released after a fixed period.
- **Rolling reserve** — A reserve that continuously withholds a percentage of recent payouts on a moving window, so held funds always cover roughly the platform's recent exposure window.
- **Risk hold** — An event-triggered, typically temporary freeze on a specific payout or account pending investigation, distinct from a routine reserve.
- **First-loss capital** — Capital (here, the platform's own balance) that absorbs losses before any other party does.
- **Negative balance** — What a connected account owes the platform when losses exceed what's held; developed fully in Lesson 8.

## Going deeper

- Compare how the buffer concept here (reserves, risk holds) differs from the escrow concept in Lesson 6: escrow is about *when* funds are eligible to move under normal conditions; reserves are about *how much* stays behind even after eligibility, specifically to cover abnormal conditions like fraud.
- Notice the parallel to underwriting in traditional lending: a reserve is functionally similar to a lender holding back part of a loan against default risk — the marketplace platform is underwriting its own sellers, whether or not it thinks of the function that way.
- Fraud/risk teams in real platforms typically build velocity and pattern-based signals (rate of new listings, sudden volume changes, geographic/IP mismatches) on top of the identity data from Lesson 4 — identity answers "who," behavior monitoring answers "is this who acting safely."

## Check yourself

<details><summary>Answers</summary>

1. **Why does the platform, rather than the buyer or the seller, typically end up holding fraud losses in a marketplace?**
   Because of payout timing: the platform pays sellers out before disputes have a chance to arrive, and card networks hold the merchant of record (usually the platform) liable for chargebacks. By the time fraud is caught, the money has often already left the platform's control and gone to the seller, who may not be recoverable.

2. **What's the difference between a reserve and a risk hold?**
   A reserve is a standing, routine withholding of a portion of payouts as an ongoing buffer, usually applied because of an account's general risk profile. A risk hold is an event-triggered, typically temporary freeze on a specific payout or account, applied in response to a specific incident, pending investigation.

3. **Why doesn't strong KYC/KYB solve seller-side fraud?**
   KYC/KYB verifies *who* a seller is at onboarding. It doesn't monitor or prevent a verified, real seller from choosing to defraud buyers, or from drifting into fraudulent behavior after onboarding. Identity verification and ongoing risk/fraud monitoring are separate, complementary controls.

4. **Why is a spike in buyer-side chargebacks against one seller often a leading indicator of seller-side fraud?**
   Schemes like bust-outs frequently use stolen-card-funded buyer-side transactions to generate the sales volume a seller then cashes out on. So buyer-side dispute clusters concentrated on one account are often the earliest visible sign of a seller-side scheme, not a set of unrelated buyer problems.

5. **What happens when a loss exceeds what's held in reserve?**
   The shortfall becomes a negative balance against the seller's connected account — the platform absorbs it directly or tries to recover it against the seller's future earnings, a mechanic covered in full in Lesson 8.

</details>

## TL;DR

- Marketplaces have two fraud surfaces — buyer-side (stolen cards, friendly fraud) and seller-side (non-fulfillment, collusion, bust-outs) — and they're not the same problem.
- The platform structurally ends up holding fraud losses because payouts often happen before disputes arrive, and the platform is typically the merchant of record liable to the card network.
- KYC/KYB (Lesson 4) verifies identity at onboarding; it does not prevent a verified seller from later committing fraud — identity and ongoing risk monitoring are separate controls.
- A **reserve** (flat or rolling) is a standing buffer that withholds part of a seller's payouts as ongoing protection; a **risk hold** is an event-triggered, typically temporary freeze for a specific incident.
- Rolling reserves are usually applied selectively to higher-risk accounts, sized to roughly cover the platform's realistic dispute/exposure window.
- Buyer-side dispute spikes on one account are a common early signal of seller-side fraud — the two surfaces correlate.
- Losses that exceed the reserve become a negative balance against the seller's account (full mechanics in Lesson 8).
- Defense is layered: prevention -> buffers -> absorption, and the platform's chosen risk appetite determines how much loss lands in that last layer.
- This is education, not financial or legal advice, and contains no invented fee amounts, thresholds, or fines — real reserve percentages and hold periods are set by processors/platforms and their terms.
