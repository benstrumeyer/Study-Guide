# Platform vs Connected Accounts
> Every marketplace has to decide who legally sold the thing — and that decision drives who eats the liability and who eats the processing fee.

**Tier:** 3/10 - Account Modeler | **Lesson handle:** `platform-vs-connected-accounts`

## Intuition

Lesson 2 traced the money as it moved: charge, hold, payout, three clocks. This lesson asks a different question — whose money is it, legally, at each of those steps?

That's not a philosophical question. It's the question a card network, a tax authority, and a chargeback arbitrator all ask, and the answer changes who has to answer them. When a buyer disputes a charge, someone has to respond to the card network with evidence. When a seller sells $30,000 in a year, someone has to send them a tax form. When a transaction turns out to be fraud, someone eats the loss. "The platform" is not a legally precise answer to any of these — the precise answer is always one specific account, and in a two-sided marketplace there are (at minimum) two kinds of account in play: the platform's own account, and a connected account representing each seller.

Think of it like a mall versus a department store. A department store buys inventory and resells it — one legal party, one set of books, customers write checks to one name. A mall doesn't sell anything; each shop is its own legal business, the mall just provides the building, the foot traffic, and (in this analogy) processes rent. A marketplace platform has to pick a spot on that spectrum for *money*, independent of whatever it looks like on the storefront. And it can pick different spots for different reasons: to minimize its own liability, to keep processing fees off its books, to make onboarding sellers fast, or to control the buyer experience tightly. Stripe Connect is the most widely used implementation of this spectrum, so this lesson uses its vocabulary — but the underlying shape (a platform account, one or more connected accounts, and a choice about who's the merchant of record) exists in some form with any processor that supports marketplace payments.

## What's actually happening

Start with the actor no other lesson has named yet: the **merchant of record (MoR)**. The merchant of record is the legal entity that is *considered the seller* for a transaction — the one whose name appears (or should appear) on the buyer's statement, the one responsible for sales tax collection and remittance in many jurisdictions, the one who owns the customer relationship for refund and chargeback purposes, and the one whose business rules (return policy, terms of service) govern the sale. It is a legal and financial designation, not a UI decision — you don't become merchant of record by putting your logo on the checkout page.

In a one-sided billing system (the earlier guide's territory), there's only ever one candidate: the business itself is obviously the merchant of record for its own subscriptions. In a marketplace, the question becomes real, because there are two candidates: the platform, or the seller. Whoever the processor considers the merchant of record is the party whose KYC/underwriting gates the whole transaction, whose name goes on the buyer's card statement, and who is first in line when a dispute lands.

**Connect-shaped account models** give you a small number of ways to answer that question, each trading control for liability differently:

- **Platform is the merchant of record.** The platform's own account (sometimes called the "platform account" in Connect terminology) processes every charge. Connected accounts exist purely to receive payouts — they don't process charges themselves. This is sometimes implemented with what Connect calls "Standard" or "Express"-style connected accounts feeding into charges the platform initiates on its own account (a "direct charge" or a "destination charge," depending on who initiates and how the money routes). The platform carries chargeback liability, controls the checkout UX end-to-end, and usually pays the base processing fee — but can pass some or all of it back to the seller as an application fee. Etsy and most gig-economy service marketplaces work close to this shape.

- **The connected account is the merchant of record.** The charge is created *on* the connected account (a "direct charge" in Connect vocabulary, initiated with the seller's account as the charge owner). The seller's name is what the buyer's bank statement shows, the seller's account absorbs the dispute first, and processing fees land on the seller's account by default. The platform's role narrows to taking an application fee and providing the marketplace software — closer to a payment facilitator than a seller. Larger, more independent sellers (think a platform hosting established small businesses with their own brand identity) often sit here, because they want their own name on statements and are equipped to handle their own disputes.

- **Everything in between**, which is most of real-world marketplace design: destination charges where the platform initiates the charge but the funds and much of the dispute obligation route to the connected account; on-behalf-of parameters that shift *which* account's statement descriptor, MCC (merchant category code), or regional presence governs the transaction even though the platform initiated it. These hybrid shapes exist because "who's the merchant of record" and "who initiated the API call" and "whose statement descriptor shows" and "who's liable for the dispute" are actually four separate knobs, and Connect-shaped systems let you turn them somewhat independently — though not fully independently; some combinations aren't offered because they'd create liability nobody agreed to hold.

The reason this matters beyond taxonomy: **liability and fee burden don't automatically follow the money** — they follow the model you picked. Two marketplaces can move identical dollars through identical UIs and have completely different companies holding the chargeback risk, because one used a platform-as-MoR shape and the other used a connected-account-as-MoR shape.

> **Common misconception:** "The platform takes a cut, so the platform must be the seller." Taking an application fee and being the merchant of record are independent facts. A platform can take a 15% cut while the *seller* is the legal merchant of record, statement descriptor, and chargeback respondent — application fees are about splitting money, not about who the law considers the seller. Conversely a platform can be the merchant of record on every sale and still pass 100% of the processing fee to the seller as a separate line item. Don't infer liability from fee flow, and don't infer fee flow from liability.

Two more concrete stakes attached to this choice:

**Chargeback liability.** When a card network chargeback lands, it lands on the merchant of record's account, full stop — that's who the card network has a relationship with. If the platform is MoR, the platform's dispute-response team (or the platform's *funds*, via negative balance — see Lesson 8) absorbs it, even if the underlying product complaint is 100% about a specific seller's item. If the connected account is MoR, that seller's account eats the negative balance directly, and the platform may not even see it unless it's watching for connected-account health. This is why Lesson 8 (Dispute Absorber) inherits directly from the model chosen here — the account-model choice made in this lesson is what determines who Lesson 8's clawback problem happens *to*.

**Processing fee burden.** Card networks and processors charge a percentage-plus-fixed fee per transaction (an interchange-plus or blended rate depending on processor — treat the actual number as configuration, not a fact to memorize, since it varies by processor, region, and negotiated volume). That fee has to be paid by *someone's* account. If the platform is MoR, it's paid out of the platform's proceeds by default, and the platform decides whether to absorb it or pass it through via an application fee (Lesson 5). If the connected account is MoR, the fee is typically deducted from the connected account's proceeds by default, and the platform decides whether to subsidize it. "Who pays the processing fee" and "who takes the application fee" are two different transfers that happen to net against the same seller payout — worth keeping distinct in your mental model even though they show up on the same reconciliation line (Lesson 7 owns untangling that line item by item).

```mermaid
flowchart TD
    A[Buyer initiates purchase] --> B{Who is Merchant of Record?}
    B -->|Platform is MoR| C[Charge created on platform account]
    B -->|Connected account is MoR| D[Charge created on connected account]
    C --> E[Platform's statement descriptor<br/>Platform absorbs chargeback first<br/>Platform pays processing fee by default]
    D --> F[Seller's statement descriptor<br/>Connected account absorbs chargeback first<br/>Connected account pays processing fee by default]
    E --> G[Application fee splits proceeds to seller]
    F --> G
```
**One takeaway: the MoR decision, made once per charge model, is what routes statement descriptor, chargeback liability, and default fee burden — everything downstream just follows it.**

## The workflow (copy this)

A repeatable way to reason about (or design) an account model:

1. **Name the merchant of record for this transaction.** Ask: whose business name does the buyer expect on their statement? Whose refund policy governs? If you can't answer crisply, that's a design gap, not a technical one — go back to product/legal before touching the API.
2. **Check who initiates the charge and who it's created on.** These can differ (platform-initiated charge routed to a connected account, vs. connected-account-initiated charge). Map this explicitly; don't assume "the platform's checkout page" implies "the platform's account."
3. **Trace where the processing fee lands by default**, and decide if you're leaving it there or passing it through via an application fee (Lesson 5 territory, but decide the direction now).
4. **Trace where a chargeback would land**, and confirm that account is prepared to absorb it — meaning it has funds available (Lesson 6's balance model) and, if it's a connected account, that you've onboarded it with adequate KYC (Lesson 4) to be a legitimate dispute respondent.
5. **Confirm the statement descriptor and MCC match the MoR you named in step 1.** A mismatch (buyer sees "PLATFORM INC" on their card but bought from "Jane's Pottery") is a leading cause of "I don't recognize this charge" disputes — a self-inflicted fraud signal.
6. **Write down the model as a one-sentence liability map**: "X is MoR; Y pays processing fees by default; Z absorbs chargebacks first." If that sentence has more than one plausible reading, the model isn't finished.

## Produce the artifact

Produce a **one-page liability map** for a marketplace of your choosing (real or hypothetical — an events ticketing marketplace, a freelance-services platform, a handmade-goods marketplace). It should contain:

- A one-sentence statement of the account model chosen (platform-as-MoR, connected-account-as-MoR, or named hybrid) and *why* — one line tied to a real constraint (e.g., "sellers are unverified individuals with no business history, so platform-as-MoR keeps the card networks dealing with one known entity").
- A small table with three rows — **Statement descriptor**, **Processing fee (default payer)**, **Chargeback (first responder)** — and one column per party (Platform, Connected Account), with an X marking who owns each row.
- One paragraph naming the single biggest liability the platform is accepting under this model, and one paragraph naming what it would take to move that liability to the seller instead (or vice versa) — i.e., what changes if you flipped the model.

This artifact is the thing you'd actually hand to a payments engineer or a finance lead before building anything — it forces the "who's the seller, legally" question to get answered in one sentence instead of getting silently decided by whichever API call happened to be easiest to wire up.

## Pitfalls

- **Assuming the account model is a checkout-page decision.** It's a legal and financial decision that happens to be *implemented* via API calls. Teams sometimes pick a charge-creation pattern because it was the first one in the docs, without anyone deciding who the merchant of record should be — and then discover the answer during their first chargeback.
- **Conflating "takes a cut" with "is the seller."** Covered above as the common misconception, but it recurs constantly in casual conversation between engineers and product managers — worth explicitly correcting whenever a teammate says "well we're basically the seller because we take a fee."
- **Forgetting that the model can (and often should) differ by seller tier.** A marketplace might run brand-new, unverified individual sellers under a platform-as-MoR shape (tighter control, platform absorbs early risk) and graduate established, high-volume sellers to a connected-account-as-MoR shape once they've built trust and verification history. Treating the account model as a single global switch instead of a per-seller-tier decision is a common under-design.
- **Letting the statement descriptor drift from the MoR.** If the connected account is MoR but the statement descriptor still says the platform's name (or vice versa), you've manufactured "unrecognized charge" disputes out of nothing. This is a config detail that's easy to leave on a default and expensive to leave wrong.
- **Assuming processing-fee burden is fixed by the account model.** It's not — the model sets a *default*, but application fees (Lesson 5) can move the actual economic burden anywhere regardless of who's nominally paying it first. Don't stop analysis at "who's charged by the processor"; follow it through to "who ends up net-worse-off."

## Terms used

- **Merchant of record (MoR):** The legal entity considered the seller for a transaction — governs statement descriptor, tax responsibility in many jurisdictions, and typically who fields chargebacks.
- **Platform account:** The marketplace operator's own account with the processor; in Connect-shaped systems, the account the marketplace itself controls (as distinct from any connected account).
- **Connected account:** An account representing a seller (or other payee) linked to the platform's processor relationship, used to receive funds and, depending on the model, to be the party a charge is created on or attributed to.
- **Direct charge:** A charge created on a connected account directly, making that connected account the merchant of record for the transaction.
- **Destination charge:** A charge initiated on the platform's account but with funds (and often much of the risk posture) routed to a connected account as the destination.
- **On-behalf-of:** A parameter/pattern that lets certain attributes of a charge (such as statement descriptor or regional processing presence) follow a connected account even when the platform initiated the charge.
- **Application fee:** The platform's cut of a transaction, taken as a separate line item from the seller's proceeds — covered in depth in Lesson 5.
- **Statement descriptor:** The text that appears on a buyer's card/bank statement identifying the charge; should match the buyer's expectation of who they paid.
- **MCC (merchant category code):** A classification code assigned to a merchant account that affects card network treatment (fees, risk category); relevant because it typically follows the MoR, not the initiator.
- **Chargeback:** A forced reversal of a charge, initiated by the buyer's bank at the buyer's request, landing on the merchant of record's account first (detailed in Lesson 8).

## Going deeper

- The account-model choice is the load-bearing decision that Lesson 4 (KYC/KYB) gates — you can't onboard a connected account into a "connected-account-is-MoR" model without collecting enough identity information to make that account a legitimate legal respondent to card networks and tax authorities. The *depth* of KYC required is partly a function of which model you picked here.
- Lesson 5 (Split Router) assumes you've already decided the account model in this lesson, and focuses purely on how the money gets divided once a charge exists — it does not re-litigate who's MoR.
- Lesson 8 (Dispute Absorber) is where the chargeback-liability consequence of this lesson's choice gets worked through in full, including what happens when a connected account doesn't have funds to cover a chargeback it's liable for.
- If you want to look at a real system's documentation on this spectrum, search for "charge types" or "Connect account types" in a major processor's marketplace/platform documentation — treat any specific fee percentages, dollar thresholds, or product names you find there as current-to-that-processor-and-date, not universal facts to memorize.

## Check yourself

<details><summary>Questions</summary>

1. A platform takes a 20% application fee on every sale, but the buyer's card statement shows the seller's business name, and the seller's account is the first to receive a chargeback notification. Who is the merchant of record?
2. Why can't you infer who pays the processing fee just by knowing who the merchant of record is?
3. Name two things (other than the application fee) that should logically follow whichever account is designated merchant of record, and explain why a mismatch causes problems.
4. A marketplace onboards both brand-new hobbyist sellers and established small businesses. Give one reason it might use a different account model for each tier rather than one global model.
5. What's wrong with reasoning "the platform built the checkout page and processes the API call, so the platform must be the merchant of record"?

</summary>

<details><summary>Answers</summary>

1. The seller's connected account — the statement descriptor and first-responder-to-chargeback both point to the seller, regardless of the application fee the platform takes. Taking a cut doesn't make you MoR.
2. Because the account model sets a *default* payer for the processing fee, but the platform can redirect who ultimately bears that cost via the application fee (or by absorbing it), independent of who the processor bills first. MoR and fee-burden-in-practice are separate knobs.
3. Statement descriptor and MCC (merchant category code) should follow the merchant of record. A mismatch — e.g., buyer sees the platform's name but bought from a seller — manufactures "I don't recognize this charge" disputes, since the buyer can't match the statement text to their purchase.
4. New, unverified sellers carry more identity/fraud risk than the platform wants to expose directly to card networks, so keeping the platform as MoR (tighter control, platform absorbs early risk) makes sense until the seller has enough history to graduate to being MoR themselves under a connected-account model.
5. Because who initiates the API call and who is legally the merchant of record are independent facts. The platform can create a charge (initiate the API call) that is nonetheless attributed to a connected account as the merchant of record, via a direct charge or destination-charge-with-on-behalf-of pattern. UI ownership and legal seller status are not the same thing.

</details>
</details>

## TL;DR

| Question | What it determines |
|---|---|
| Who is the merchant of record? | Statement descriptor, tax responsibility, chargeback first-responder |
| Platform-as-MoR vs connected-account-as-MoR | Where liability and default fee burden sit; which party card networks deal with |
| Direct charge vs destination charge | Whether the charge is created *on* the connected account or routed *to* it from the platform |
| On-behalf-of | Lets specific attributes (descriptor, MCC) follow the connected account even when the platform initiates |
| Application fee ≠ MoR | Taking a cut and being the legal seller are independent — don't infer one from the other |
| Model can vary by seller tier | New/unverified sellers may sit under platform-as-MoR; established sellers can graduate to connected-account-as-MoR |
| This choice gates | Lesson 4's KYC depth, Lesson 5's split mechanics, and Lesson 8's chargeback liability all inherit from the model picked here |
