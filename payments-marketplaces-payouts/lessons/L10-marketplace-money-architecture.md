# Marketplace Money Architecture
> Zoom out from any single mechanism and draw the whole two-sided money system as one liability map, then use it to choose a model for a new marketplace.

**Tier:** 10/10 - Money Movement Architect | **Lesson handle:** `marketplace-money-architecture`

## Intuition

You've spent nine lessons zoomed in: the charge/hold/payout clock, account models, KYC gates, split payments, escrow triggers, payout batches, chargebacks, fraud reserves. Each one taught you a mechanism in isolation. This lesson teaches you nothing new mechanically — it teaches you to hold all of it in your head *at once*, as one system, so you can answer the question that actually shows up on the job: "we're building a new marketplace, what should the money architecture look like?"

That question has no single right answer. It has a right *process*: draw where money sits and who is liable for it at every moment between "buyer clicks pay" and "seller can spend the funds," then layer on the two problems that only bite once you're operating in more than one country — multi-currency/FX and tax reporting — and the one problem that follows you from the very first line of payment code — PCI scope. The architecture is the sum of decisions you've already learned to make individually, now made *together*, because they constrain each other. Escrow length affects your reserve needs. Your charge model affects who files 1099s. Your account model affects your PCI scope. None of these are independent choices.

Think of it like designing a building, not learning what a load-bearing wall is. You already know what walls, beams, and foundations do. This lesson is the one where someone hands you an empty lot and says "design the building" — and the skill is knowing which structural decisions to make first because everything else hangs off them.

## What's actually happening

A marketplace money architecture is the composition of answers to a fixed set of questions, and the questions have a dependency order — some choices lock in others.

**The order that actually matters:**

1. **Charge model** (Lesson 3): who is the merchant of record — the platform, or the seller? This is the first domino. It determines who owns the chargeback liability, who the processor considers its customer, and who is legally on the hook for what gets sold.
2. **Account model** (Lesson 3): platform account plus connected accounts, in whatever shape your processor's Connect-style product offers. This determines whose balance the money lands in and who has to pass KYC/KYB to unlock payouts (Lesson 4).
3. **Split shape** (Lesson 5): single seller per order, or multi-seller carts that need application fees split N ways? This determines the complexity of your transfer logic and your reconciliation surface (Lesson 7).
4. **Hold policy** (Lesson 6): what triggers release from pending to available balance — time, delivery confirmation, manual review? This determines how long the platform is exposed to reversal risk before money is gone.
5. **Dispute and refund unwind** (Lesson 8): once funds are held per (4), what's your clawback path when a paid-out seller has a chargeback land? This determines your negative-balance and reserve policy.
6. **Risk posture** (Lesson 9): reserves, rolling reserves, risk holds — sized against the loss patterns your charge model (1) and hold policy (4) actually expose you to.

Everything below is *new* material this lesson adds on top of that stack: multi-currency/FX, tax reporting, and PCI scope. Then the lesson ends with the liability map — the artifact that ties all nine prior lessons together.

### Multi-currency and FX

The moment your buyers and sellers aren't all in the same currency, you introduce a new axis of risk and reconciliation that has nothing to do with fraud or disputes: exchange rate movement between the moment you charge the buyer and the moment you pay the seller.

A few qualitative truths, no invented numbers:

- **Someone bears FX risk.** Either the platform absorbs the spread between buyer-currency-in and seller-currency-out (and eats rate movement in the gap), or the processor/payout rail does, or the seller receives a variable amount depending on when the payout clears. Which one happens is a product decision, not a technical default — you have to decide it, not discover it after the fact.
- **"Charge in the seller's currency" and "charge in the buyer's currency" are different products.** If you charge buyers in their local currency for a listing priced in the seller's currency, you need a conversion step *before* the charge, and you need to decide who's contractually bound by which price if the rate moves between page-load and checkout.
- **Payout currency and hold currency don't have to match charge currency.** A connected account can be denominated in a currency different from the one the buyer paid in; that's an extra conversion hop, and it's an extra place reconciliation (Lesson 7) can drift if the FX rate used for internal accounting doesn't match the rate the rail actually applied.
- **FX fees are usually separate from processing fees.** Don't assume your existing net-vs-gross math (Lesson 2) already accounts for currency conversion cost — it's a distinct line item that needs its own place in the reconciliation ledger.

The practical implication for architecture: if you know at day one that you'll operate multi-currency, decide *now* who absorbs FX risk and where the conversion happens in the flow, because retrofitting it after your charge/split/payout code is written usually means touching every one of those layers.

### Tax reporting (1099-shaped)

In the US, when a platform pays sellers who are independent businesses or individuals rather than employees, tax law generally requires reporting those payments to the tax authority above certain thresholds, using forms in the 1099 family — exact form and threshold vary by year, payment type, and jurisdiction, and you should treat this section as pointing at the *shape* of the obligation, not as tax advice or a source of current numbers.

What matters architecturally:

- **Reporting responsibility tracks merchant-of-record.** In the model where the platform is merchant of record (Lesson 3), the platform is typically the one with the reporting relationship to the seller and the tax authority, because from the money's perspective the platform paid the seller. In the model where the seller is merchant of record and the platform is a wallet or referrer, the reporting obligation can sit differently — sometimes with the underlying payments processor instead of the platform.
- **This is why KYC/KYB collects tax ID.** Lesson 4's onboarding step — hosted forms collecting legal name, address, tax identification number — exists largely *because* of this downstream reporting obligation. If you skip collecting it at onboarding, you can't file correctly later, and you can't easily go back and collect it from someone who's already been paid.
- **Aggregation is per-seller, per-year, across the whole relationship** — not per-payout, not per-order. That means your reconciliation ledger (Lesson 7) needs to be able to sum every payout to a given connected account over a tax year, which is a very different query shape than "reconcile this batch to its orders."
- **Multi-currency and cross-border sellers complicate this further** — a seller paid in a foreign currency, or a seller who isn't a US taxpayer at all, may fall under different reporting rules or none of these US-specific ones, which is exactly the kind of jurisdiction-dependent judgment call that belongs to a tax professional, not to this lesson.

The architectural takeaway: tax reporting isn't a feature you bolt on before year-end. It's a downstream consequence of the account model and the KYC data you decided to collect at the very start of the pipeline, so it has to be designed in from lesson 3 and 4's decisions, not from a compliance ticket filed later.

### PCI-scope minimization

PCI DSS (the Payment Card Industry Data Security Standard) applies to anyone who stores, processes, or transmits cardholder data. The entire architecture of "platform routes money it doesn't touch" (Lesson 1) has a security-scope benefit that's easy to under-appreciate: if raw card numbers never pass through your servers, your PCI compliance burden shrinks dramatically.

The pattern, consistent with everything you've learned:

- **Card collection happens in hosted fields or hosted checkout**, iframed or redirected from the processor, exactly the same trust-boundary move you learned for KYC/KYB onboarding in Lesson 4. The processor's JS or hosted page collects the card number; your servers only ever see a token or a charge result.
- **Your servers handle tokens and charge/transfer/payout IDs, never raw PANs (primary account numbers).** This is what lets a marketplace platform typically qualify for a much lighter self-assessment questionnaire (SAQ) tier than a company that touches raw card data directly — the specific SAQ tier and its requirements are something your processor and a QSA (qualified security assessor) determine for your actual setup, not something to assume from this lesson.
- **The same minimization logic extends to bank account numbers and identity documents** collected during KYC/KYB (Lesson 4) — hosted onboarding isn't just a payout-compliance convenience, it's the same "don't become the thing attackers want to steal" architecture applied to a second category of sensitive data.
- **Scope creep is the failure mode.** The moment a support tool logs a full card number for "debugging," or a CSV export includes raw account numbers for a manual reconciliation step, you've pulled sensitive data back into your scope and undone the minimization the hosted-fields architecture bought you. PCI scope isn't a one-time design decision — it's a property you have to keep protecting operationally.

The point isn't "outsource compliance and forget it." It's that the architectural decision to keep sensitive data out of your servers, made once, keeps paying off across cards, bank accounts, and identity documents alike — and every new internal tool or export is a place that decision can quietly get undone.

## The workflow (copy this)

Use this as a working session structure for architecting a new marketplace's money flow, or for auditing an existing one.

1. **Name the triangle.** Who's the buyer, who's the seller, what does the platform take a cut for? (Lesson 1.) Write down the cut mechanism in one sentence — commission, subscription-plus-transaction, or something else.
2. **Pick merchant-of-record.** Platform or seller? This is the single decision with the most downstream consequences — chargeback liability, tax reporting relationship, and processing-fee burden all flow from it (Lesson 3).
3. **Pick the account/charge model shape** your Connect-style provider offers that matches (2), and sketch which party's balance the money lands in first.
4. **Decide the onboarding gate.** What KYC/KYB tier does a seller need to clear before they can receive a payout, and what capability does that unlock? (Lesson 4.)
5. **Decide the split shape.** Single seller per order, or multi-seller cart? Sketch the application-fee math for one representative order (Lesson 5).
6. **Decide the hold policy.** What moves funds from pending to available — time-based, event-based, manual? State the trigger explicitly (Lesson 6).
7. **Decide the payout schedule and the reconciliation contract.** How often do payouts run, and what's the unit you reconcile — a payout, per connected account, back to its constituent orders? (Lesson 7.)
8. **Decide the dispute/refund unwind path.** When a paid-out seller gets a chargeback, where does the clawback come from — reserve, negative balance, platform absorption? (Lesson 8.)
9. **Size the risk buffer.** Given (6) and (8), what reserve or rolling-reserve policy actually covers your exposure window? (Lesson 9.)
10. **Layer in currency.** Do buyers and sellers share a currency? If not, decide who bears FX risk and where conversion happens, before writing charge code.
11. **Layer in tax reporting.** Given (2), who has the reporting relationship to sellers, and does your KYC step (4) already collect what that requires?
12. **Layer in PCI scope.** Confirm card data and sensitive KYC data both flow through hosted fields/hosted onboarding, never your servers directly.
13. **Draw the liability map** (next section) as the artifact that shows all of the above at once, and stress-test it by walking one order through best case, dispute case, and cross-border case.

## Produce the artifact

Draw a **liability map**: at each stage of one order's life, who legally owns the money, who's exposed if something goes wrong, and what state it's in. This is the artifact that proves you can hold the whole system, not just recite the stages.

```mermaid
flowchart TD
    A["Buyer pays platform<br/>(charge)"] --> B{"Merchant of record?"}
    B -->|Platform| C["Platform liable for<br/>buyer-side chargeback"]
    B -->|Seller| D["Seller liable for<br/>buyer-side chargeback"]
    C --> E["Funds land in<br/>platform + connected account split"]
    D --> E
    E --> F{"KYC/KYB cleared?"}
    F -->|No| G["Payout blocked —<br/>platform holds funds"]
    F -->|Yes| H["Pending balance<br/>(hold policy applies)"]
    H --> I{"Hold trigger met?"}
    I -->|No| H
    I -->|Yes| J["Available balance"]
    J --> K["Payout batch<br/>(scheduled)"]
    K --> L["Seller's bank account"]
    L --> M{"Dispute arrives<br/>after payout?"}
    M -->|Yes| N["Clawback: reserve,<br/>negative balance,<br/>or platform absorbs"]
    M -->|No| O["Order closed clean"]
```

**Takeaway: every arrow in this diagram is a place liability can sit with a different party, and the architecture is the sum of those choices, not any single one of them.**

Write the map as a short table alongside the diagram — one row per stage, columns for "who owns the money," "who's exposed to loss," and "what unblocks the next stage." That table is what you'd actually hand to a team building the system, because the diagram shows the shape and the table shows the decisions.

| Stage | Who owns the money | Who's exposed to loss | What unblocks next stage |
|---|---|---|---|
| Charge | Platform or seller (per merchant-of-record) | Whoever is merchant of record | Successful auth + capture |
| Split | Platform (application fee) + connected account (seller share) | Same as above, now divided per split | Transfer executes |
| Pending hold | Connected account, but not spendable | Platform, if it must fund a clawback later | Hold trigger (time/event/review) |
| Available balance | Connected account, spendable | Connected account primarily; platform if reserve is thin | Payout schedule fires |
| Paid out | Seller's bank | Platform, if a dispute lands after this point | Nothing — this is the risk-exposed end state |
| Dispute after payout | Contested | Platform (reserve/negative-balance/absorption policy) | Resolution + reconciliation entry |

> **Common misconception:** "Once the seller has been paid out, the platform's exposure is over." It's the opposite — payout is the point of *maximum* platform exposure, because the money has left the platform's control but a chargeback can still arrive afterward (Lesson 8). This is precisely why hold policy, reserves, and payout scheduling all exist: to shrink the window during which money can be both gone and disputed at the same time.

## Pitfalls

- **Designing the charge model before deciding merchant-of-record.** The charge model is a *consequence* of who's merchant of record, not an independent choice — pick that first or you'll end up retrofitting liability onto a structure that doesn't fit it.
- **Treating multi-currency as a UI localization problem.** It's a money-ownership problem: someone bears FX risk, and if you don't decide who at design time, you'll discover the answer by accident during a rate swing.
- **Assuming KYC data collected for payouts automatically satisfies tax reporting.** It's usually close, but "close" isn't "correct" — the fields required for identity verification and the fields required for tax filing aren't guaranteed to be identical, and you (with a tax professional) need to confirm they line up.
- **Believing PCI scope is a one-time achievement.** A single support-tool log line or CSV export containing raw card or bank data can pull you back into full scope even if your checkout flow is architecturally clean. Scope is a property you defend continuously, not a box you check once.
- **Drawing the liability map only for the happy path.** The map is only useful if you walk it through the dispute case and the cross-border case too — those are exactly the paths where liability moves to a party who didn't expect it.
- **Copying a competitor's model without checking your own risk exposure.** A charge model or hold policy that's fine for a marketplace with small, low-fraud transactions can be badly wrong for one with large-ticket or high-dispute-rate goods — the "right" architecture depends on the loss patterns of *your* marketplace (Lesson 9), not a generic best practice.
- **Forgetting that this whole lesson is educational, not a substitute for counsel.** Real tax, PCI, and payments-liability decisions need a tax professional, a QSA, and legal review of your processor's actual terms — this lesson gives you the shape of the questions, not the authoritative answers.

## Terms used

- **Merchant of record** — the party a card network and issuing bank consider the seller of record for a transaction; carries the primary chargeback and compliance liability. (Lesson 3.)
- **FX (foreign exchange) risk** — exposure to the exchange rate moving between when money is collected in one currency and paid out in another.
- **1099-shaped reporting** — the general pattern of a payer reporting payments made to non-employee payees to a tax authority; the specific form and threshold are jurisdiction- and year-dependent and outside this lesson's scope.
- **Tax identification number (TIN)** — the identifier (e.g., SSN or EIN in the US context) collected during KYC/KYB that a payer needs to file tax reporting on a payee.
- **PCI DSS** — Payment Card Industry Data Security Standard; the security standard governing anyone who stores, processes, or transmits cardholder data.
- **PAN (primary account number)** — the actual card number; the piece of data hosted-fields architecture is designed to keep off your servers.
- **SAQ (self-assessment questionnaire)** — the tier of PCI compliance questionnaire a business qualifies for, generally lighter for businesses that never touch raw card data directly.
- **QSA (qualified security assessor)** — a certified professional who assesses PCI compliance for scopes that require it.
- **Liability map** — this lesson's artifact: a stage-by-stage accounting of who owns the money and who's exposed to loss at each point in an order's life.
- **Scope creep (PCI context)** — the gradual, often accidental expansion of which systems touch sensitive data, undoing prior minimization work.

## Going deeper

- Read your specific Connect-style provider's documentation on cross-border payouts and multi-currency accounts — the mechanics (which currencies a connected account can be denominated in, how conversion is priced) vary by provider and change over time, so treat this lesson's qualitative framing as the map and the provider docs as the terrain.
- Talk to a tax professional before finalizing any 1099-shaped reporting design for a real marketplace — thresholds, forms, and even which party has the reporting obligation can shift with tax law changes and don't belong in a study guide.
- If your marketplace will ever go through a PCI assessment, engage a QSA (or your processor's compliance team) early — SAQ eligibility depends on details of your actual architecture that only a real assessment can confirm.
- Revisit Lessons 1-9 once you can draw the liability map cleanly — each rung's mechanism should now visibly slot into one row or one arrow of the map, which is the real test of whether the ladder "clicked" as one system rather than ten separate facts.

## Check yourself

1. Why does the order of decisions matter — why pick merchant-of-record before charge model, rather than the other way around?
2. In multi-currency flows, name two different points in the pipeline where an FX conversion could happen, and why the choice matters.
3. Why does hosted-fields card collection reduce PCI scope, and what's a concrete way a team could accidentally undo that reduction?
4. Why is "payout complete" the point of maximum platform exposure rather than the point where exposure ends?
5. What's the relationship between the KYC/KYB data collected in onboarding (Lesson 4) and a platform's ability to do 1099-shaped tax reporting later?

<details><summary>Answers</summary>

1. Merchant-of-record determines who's legally the seller in the transaction, which in turn determines chargeback liability, processing-fee burden, and the tax-reporting relationship. The charge model is the technical implementation of that legal choice, so deciding it first would mean choosing a technical shape before knowing what liability it needs to carry.
2. Two examples: (a) before the charge, converting a seller-priced listing into the buyer's local currency at checkout; (b) after the split, converting the seller's held balance from the charge currency into the connected account's payout currency. The choice matters because whoever "eats" the conversion — and at what rate, at what moment — determines who bears the risk of the rate moving between those two points.
3. Hosted fields mean the processor's own iframe or redirect collects the raw card number, so it never touches the platform's servers — which shrinks what falls under the platform's PCI DSS scope. A team can accidentally undo this by logging full card numbers in a support tool, or including raw card/bank data in a CSV export for manual reconciliation.
4. Because at the moment of payout, the money has left the platform's control (it's in the seller's bank account) but a chargeback can still arrive afterward, forcing a clawback from a party who no longer physically has the money — that's precisely the negative-balance and reserve problem from Lesson 8/9.
5. KYC/KYB onboarding is typically the only point where a platform collects the legal name, address, and tax ID needed for later tax reporting — if that data isn't captured there, it's very hard to retroactively collect from a seller who's already been paid, so the onboarding design has to anticipate the tax-reporting need from the start.

</details>

## TL;DR

- A marketplace money architecture is the *composition* of decisions from every earlier lesson, made in a dependency order: merchant-of-record and charge model first, since they determine liability; account model, KYC gate, split shape, hold policy, dispute unwind, and risk buffer follow from that.
- Multi-currency/FX adds a new axis: someone must explicitly bear exchange-rate risk, and conversion can happen at multiple points in the pipeline — decide where before writing charge code.
- Tax reporting (1099-shaped) tracks merchant-of-record and depends entirely on the KYC/KYB data collected at onboarding — this is educational framing, not tax advice, and real thresholds/forms need a tax professional.
- PCI-scope minimization is the same hosted-boundary pattern used for KYC: keep raw card and sensitive identity data off your servers via hosted fields/onboarding — and defend that scope continuously against tools and exports that quietly pull sensitive data back in.
- The liability map — who owns the money, who's exposed to loss, and what unblocks the next stage, at every point in an order's life — is the artifact that proves the whole two-sided system is held in one picture, not ten separate facts.
- The point of maximum platform exposure is right after payout, not before it — funds are gone but disputes can still land.
- None of this is financial or legal advice; every number, threshold, and rate mentioned in real design work must come from your actual processor's terms and qualified counsel, not assumption.
