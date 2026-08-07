# Payments, Marketplaces & Payouts — The Route Up

> Ten rungs from "money has two sides now" to architecting the money movement of a real marketplace — where a platform charges a buyer, holds the funds, and pays out a seller, while proving who everyone is and staying solvent when either side cheats. This guide assumes the Billing guide's spine (provider owns money-truth, your DB mirrors it, webhooks sync them, reconciliation heals drift, idempotency is load-bearing) and builds the *two-sided* case on top of it. The spine here: **a marketplace never really owns the money it moves — it routes funds from a buyer to a seller, takes a cut, verifies both parties, and carries the liability for the gap in time between money-in and money-out.** That time gap is where escrow, disputes, fraud, and reserves all live. This is EDUCATION, not financial or legal advice. Every fee, rate, reserve percentage, payout delay, and tax threshold here is described *structurally* — real numbers come from your provider's dashboard, your compliance team, and your accountant, never from this guide. Each rung assumes only the rungs below it.

## Rung 1 — Marketplace Mapper
**Concepts:** the shift from one-sided billing (you charge a customer for your product) to two-sided money (you sit between a buyer and a seller who transact with each other); the three parties — buyer, seller/merchant, platform — and the platform as an *intermediary* that facilitates a transaction it is not the ultimate provider of; money-in vs money-out as two distinct movements, not one; the platform's cut (take rate) as the business model; the three questions a marketplace answers that billing didn't — who is the seller and are they real, when does the seller get paid, and who is liable when the deal goes wrong.

**Handle:** *Billing is a line between you and a customer; a marketplace is a triangle — money comes in one corner, goes out another, and your job is to route it, prove the corners are real, and hold the bag in the middle.*

Lesson: [L01 — Two-Sided Money](./lessons/L01-two-sided-money.md)

## Rung 2 — Flow Tracer
**Concepts:** the core money flow — **charge the buyer → hold the funds → pay out the seller** — as three separable steps that can be seconds or weeks apart; gross vs net (buyer pays gross, seller receives net, platform keeps the difference minus processing fees); why the hold step exists at all (you may need to confirm delivery, wait out a dispute window, or verify the seller before releasing money); the funds-flow diagram as the single most useful artifact in this domain; that "the charge succeeded" and "the seller has been paid" are two different facts on two different clocks.

**Handle:** *Charge, hold, payout — three verbs on three clocks. Most marketplace bugs are one verb happening at the wrong time, or someone assuming two of them are the same event.*

Lesson: [L02 — Charge, Hold, Payout](./lessons/L02-charge-hold-payout.md)

## Rung 3 — Account Modeler
**Concepts:** the platform account vs connected (seller) accounts model (Stripe-Connect-shaped); merchant of record — who legally sells to the buyer, whose name is on the statement, who owes the tax and the refund; the structural charge models — a charge that settles directly on the seller's account, a charge on the platform that then transfers to the seller, and separate-charge-then-transfer — and how each one moves the *liability* and the *processing-fee burden* to a different party; on-behalf-of and settlement-account choices; why the model you pick is the hardest thing to change later.

**Handle:** *Choosing a Connect model is choosing where the liability sits and whose name is on the receipt — pick it like you're pouring the foundation, because you are.*

Lesson: [L03 — Platform vs Connected Accounts](./lessons/L03-platform-vs-connected-accounts.md)

## Rung 4 — Identity Verifier
**Concepts:** you cannot pay out to someone you haven't verified — KYC (know your customer, for individuals) and KYB (know your business, for entities) as legal prerequisites for moving money, not optional friction; what verification collects (identity documents, tax ID / TIN, beneficial owners, bank account for payout) and why (anti-money-laundering and sanctions obligations that the platform inherits); capabilities and requirements as the machine-readable gate — a connected account can't receive payouts until its requirements are satisfied; hosted / provider-run onboarding as the way to keep this data (and its liability) off your servers; verification as an ongoing state, not a one-time checkbox (accounts can fall back into "requirements due").

**Handle:** *Money movement is a licensed activity you're borrowing from your provider — and the rent is proving every seller is a real, sanctioned-clear, tax-identified party before a single dollar flows out.*

Lesson: [L04 — KYC, KYB and Identity Verification](./lessons/L04-kyc-kyb-identity.md)

## Rung 5 — Split Router
**Concepts:** splitting one buyer charge across parties — the seller's share and the platform's cut (the application fee / take rate) taken from a single payment; transfers as the mechanism that moves the seller's portion to their connected account; multi-seller carts (one buyer checkout that must fan out to several sellers) via transfer groups or separate transfers; where the processing fee is deducted and who bears it in each split; the difference between an application fee (your platform's revenue) and a transfer (the seller's money) even though both come out of the same charge.

**Handle:** *One charge, many pockets — a split payment is arithmetic on a single incoming dollar, and the only hard part is being explicit about which cent is revenue, which is the seller's, and which the processor already took.*

Lesson: [L05 — Split Payments and Application Fees](./lessons/L05-split-payments-and-fees.md)

## Rung 6 — Escrow Holder
**Concepts:** the hold step made real — keeping the seller's funds in the platform's control before releasing them, to cover delivery confirmation, a return/dispute window, or seller verification; available vs pending balance as the two-bucket model of where money sits; delayed payouts and manual payout timing as the levers that implement a hold; escrow as a *pattern* (funds held pending a condition) versus escrow as a *regulated service* (true third-party custody with its own licensing) — and why calling something "escrow" has legal weight you may not intend; release triggers (buyer confirms, timer expires, dispute closes) that move money from pending to available to paid-out.

**Handle:** *Holding funds is just refusing to advance the clock on "payout" until a condition is met — but the word "escrow" is a legal claim, so know whether you're implementing a pattern or promising a regulated service.*

Lesson: [L06 — Escrow and Delayed Payouts](./lessons/L06-escrow-and-delayed-payouts.md)

## Rung 7 — Payout Reconciler
**Concepts:** the payout schedule (automatic daily/weekly/monthly rolling payouts vs manual/triggered payouts) and what determines when available balance actually leaves for the seller's bank; a payout as a *batch* that bundles many underlying transactions net of fees, refunds, and adjustments; the balance-transaction ledger as the line-item truth of every charge, fee, transfer, refund, and payout; reconciliation in the two-sided world — matching each payout back to the orders and fees that composed it, per connected account, so a seller's "why is this deposit this amount?" always has an answer; tax reporting as a downstream consumer of this same ledger (what you paid each seller across the year, 1099-shaped) — described as an obligation, never with invented thresholds.

**Handle:** *A payout is a sealed envelope of many transactions minus many deductions — reconciliation is being able to reopen any envelope and name every cent, because eventually a seller (or an auditor) will ask.*

Lesson: [L07 — Payout Scheduling and Reconciliation](./lessons/L07-payout-scheduling-reconciliation.md)

## Rung 8 — Dispute Absorber
**Concepts:** the two-sided failure the billing guide couldn't have — a buyer disputes or charges back a payment *after* the seller was already paid out; chargebacks vs refunds (a refund is you choosing to give money back; a chargeback is the buyer's bank forcibly pulling it) and the dispute lifecycle (dispute → evidence / representment → win or lose); the clawback problem — reversing a transfer or driving a connected account into a negative balance to recover funds already sent, and what happens when the seller's balance can't cover it; refunds across a split (unwinding the seller's share *and* the platform's application fee, in the right order); who ultimately eats the loss under each Connect model chosen back at Rung 3.

**Handle:** *The nightmare case is money you already paid out coming back — a dispute after payout is a clawback, and mastery is knowing, before it happens, whose balance it lands on and what you do when that balance is empty.*

Lesson: [L08 — Chargebacks, Disputes and Refunds](./lessons/L08-chargebacks-disputes-refunds.md)

## Rung 9 — Risk Steward
**Concepts:** fraud and risk on *both* sides of the triangle — buyer-side (stolen cards, account takeover, friendly fraud) and seller-side (collusion, fake or undelivered goods, a seller who cashes out then vanishes, transaction laundering); the platform as the party left holding losses from either side, which is why it manages risk actively; reserves (a held-back portion of a seller's funds) and rolling reserves as buffers against future disputes; risk holds and payout pauses on suspicious accounts; the tension between friction and safety (every verification step and hold costs conversion); the two-sided trust problem — you must protect the buyer from bad sellers *and* protect yourself from bad buyers, and the same seller can be a victim on Monday and a fraudster on Tuesday.

**Handle:** *You're liable for everyone's bad behavior in both directions, so you hold back money you might need to claw back — a reserve is just the platform pre-losing an argument it hasn't had yet.*

Lesson: [L09 — Fraud and Risk on Both Sides](./lessons/L09-fraud-and-risk-two-sided.md)

## Rung 10 — Money Movement Architect
**Concepts:** holding the whole two-sided system at once — buyer, platform, connected accounts, provider as money-truth, your DB as order/entitlement-truth, webhooks as sync, reconciliation as safety net, reserves and holds as the liability buffer; the cross-cutting concerns that only make sense at the top — multi-currency and FX (buyer's presentment currency vs seller's settlement currency, who bears the conversion, cross-border payouts), tax reporting (1099-shaped seller-payout reporting and buyer-side sales tax/VAT as separate obligations you calculate but never invent), and PCI-scope minimization as a *system property* (hosted checkout and hosted onboarding so neither buyer card data nor seller identity data ever lands in your scope); drawing the liability map — for any dollar, who owns it right now and who eats it if it's disputed; choosing the Connect model, hold policy, and reserve strategy for a *new* marketplace from its risk profile; the diagnostic instinct — "walk me one order end to end: buyer charge, fee split, hold, payout, and what happens if the buyer disputes after the seller's paid."

**Handle:** *A marketplace is a liability map drawn in money and time — mastery is being able to point at any dollar in flight and say who owns it, who's liable for it, when it moves next, and which layer catches it if the deal falls apart.*

Lesson: [L10 — Marketplace Money Architecture](./lessons/L10-marketplace-money-architecture.md)
