# Payments, Marketplaces & Payouts — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where *every* descriptor is true without looking anything up. Be honest — this guide only works if you start on the right rung. This ladder assumes you already understand single-sided billing (a provider owns money-truth, your DB mirrors it, webhooks sync them, idempotency is load-bearing). It is about the harder case: **moving other people's money between two strangers, taking a cut, and staying solvent and legal when either stranger lies.** This is education, not financial or legal advice — never trust a fee, rate, reserve, or tax threshold you didn't get from your provider or your accountant.

## Level 1 — Marketplace Mapper
- You can explain the difference between one-sided billing (you charge a customer) and two-sided money (you sit between a buyer and a seller).
- You can name the three parties — buyer, seller, platform — and describe the platform as an intermediary that takes a cut (a take rate).
- You can state that money-in and money-out are two separate movements.
- You could not yet diagram how the money actually flows between them.

## Level 2 — Flow Tracer
- You can draw the core flow: charge the buyer → hold the funds → pay out the seller.
- You can explain gross vs net (buyer pays gross, seller nets less, the platform keeps the difference minus processing fees).
- You can explain why a "hold" step exists between charge and payout at all.
- You can articulate that "the charge succeeded" and "the seller got paid" are two different facts on two different clocks.
- You could not yet explain who is legally the seller, or where the liability sits.

## Level 3 — Account Modeler
- You can explain the platform-account vs connected-account model and what "merchant of record" means.
- You can describe, structurally, the difference between a charge that settles on the seller directly, a charge that transfers to the seller, and separate-charge-then-transfer.
- You can explain that the model you choose determines where the liability and the processing-fee burden land.
- You understand that this choice is expensive to change later.

## Level 4 — Identity Verifier
- You can explain why you cannot pay out to a seller you haven't verified, and the difference between KYC (individuals) and KYB (businesses).
- You can name roughly what verification collects (ID, tax ID, beneficial owners, a payout bank account) and why (AML / sanctions obligations the platform inherits).
- You can explain "capabilities" and "requirements" as the gate that blocks payouts until a connected account is verified.
- You know verification is an ongoing state, not a one-time checkbox, and that hosted onboarding keeps this data off your servers.

## Level 5 — Split Router
- You can take a single buyer charge and split it into the seller's share and the platform's application fee.
- You can explain the difference between an application fee (your revenue) and a transfer (the seller's money), even though both come from one charge.
- You can reason about a multi-seller cart — one checkout fanning out to several sellers — and how you'd route each portion.
- You can say where the processing fee is deducted and who bears it in a given split.

## Level 6 — Escrow Holder
- You can explain available vs pending balance and where held funds sit.
- You can implement a "hold" using delayed or manual payout timing, and name the triggers that release funds (buyer confirms, timer expires, dispute closes).
- You can explain the difference between escrow-as-a-pattern (funds held pending a condition) and escrow-as-a-regulated-service (licensed third-party custody), and why the word carries legal weight.
- You can reason about how long to hold funds given a return or dispute window.

## Level 7 — Payout Reconciler
- You can explain payout schedules (automatic rolling vs manual/triggered) and what determines when available balance leaves for the seller's bank.
- You can describe a payout as a batch that bundles many transactions net of fees, refunds, and adjustments.
- You can use a balance-transaction ledger to reconcile a payout back to the orders and fees that composed it, per connected account.
- You can answer a seller's "why is this deposit this exact amount?" from the ledger, and you understand that year-end seller tax reporting (1099-shaped) reads from this same data.

## Level 8 — Dispute Absorber
- You can explain the difference between a refund (you choose to give money back) and a chargeback (the buyer's bank forcibly pulls it), and walk a dispute through its lifecycle (dispute → evidence → win/lose).
- You can describe the clawback problem — recovering funds after the seller was already paid out — and what a negative connected-account balance is.
- You can unwind a refund across a split, reversing the seller's share and the platform's application fee in the right order.
- You can say, for a given Connect model, who ultimately eats the loss on a lost dispute.

## Level 9 — Risk Steward
- You can name fraud vectors on both sides: buyer-side (stolen cards, account takeover, friendly fraud) and seller-side (collusion, undelivered goods, cash-out-and-vanish, transaction laundering).
- You can explain why the platform is the party left holding losses from either side, and therefore manages risk actively.
- You can explain reserves and rolling reserves as buffers against future disputes, and risk holds / payout pauses on suspicious accounts.
- You can articulate the friction-vs-safety tension and the two-sided trust problem (protect the buyer from bad sellers *and* yourself from bad buyers).

## Level 10 — Money Movement Architect
- You can hold the whole system at once — buyer, platform, connected accounts, provider as money-truth, DB as order-truth, webhooks as sync, reconciliation as safety net, reserves as liability buffer — and say which failure each layer defends against.
- You can reason about multi-currency and FX (presentment vs settlement currency, who bears conversion, cross-border payouts) without inventing rates.
- You can explain seller tax reporting (1099-shaped) and buyer-side sales tax/VAT as separate obligations you calculate but never fabricate, and PCI-scope minimization as a system property (hosted checkout + hosted onboarding keep card and identity data out of your scope).
- You can draw the liability map: for any dollar in flight, who owns it, who's liable if it's disputed, and when it moves next.
- You can choose a Connect model, hold policy, and reserve strategy for a *new* marketplace from its risk profile, and you know the one question to ask to stress-test any marketplace: "walk me one order end to end, including a buyer dispute after the seller's already been paid."
