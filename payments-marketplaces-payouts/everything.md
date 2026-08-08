Payments Marketplaces Payouts. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/high-level-lesson.md)
5. [Two Sided Money](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L01-two-sided-money.md)
6. [Charge Hold Payout](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L02-charge-hold-payout.md)
7. [Platform Vs Connected Accounts](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L03-platform-vs-connected-accounts.md)
8. [Kyc Kyb Identity](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L04-kyc-kyb-identity.md)
9. [Split Payments And Fees](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L05-split-payments-and-fees.md)
10. [Escrow And Delayed Payouts](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L06-escrow-and-delayed-payouts.md)
11. [Payout Scheduling Reconciliation](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L07-payout-scheduling-reconciliation.md)
12. [Chargebacks Disputes Refunds](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L08-chargebacks-disputes-refunds.md)
13. [Fraud And Risk Two Sided](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L09-fraud-and-risk-two-sided.md)
14. [Marketplace Money Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/lessons/L10-marketplace-money-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/payments-marketplaces-payouts/dictionary.md)


Part 1. Index.

Payments, Marketplaces & Payouts.
Two sided money, beyond the billing guide.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Payments, Marketplaces & Payouts, Rate Yourself 1 10.
Read each level top to bottom. Your level is the highest one where every descriptor is true without looking anything up. Be honest, this guide only works if you start on the right rung. This ladder assumes you already understand single sided billing (a provider owns money truth, your DB mirrors it, webhooks sync them, idempotency is load bearing). It is about the harder case: moving other people's money between two strangers, taking a cut, and staying solvent and legal when either stranger lies. This is education, not financial or legal advice, never trust a fee, rate, reserve, or tax threshold you didn't get from your provider or your accountant.

Level 1, Marketplace Mapper.
You can explain the difference between one sided billing (you charge a customer) and two sided money (you sit between a buyer and a seller).
You can name the three parties, buyer, seller, platform, and describe the platform as an intermediary that takes a cut (a take rate).
You can state that money in and money out are two separate movements.
You could not yet diagram how the money actually flows between them.

Level 2, Flow Tracer.
You can draw the core flow: charge the buyer becomes hold the funds becomes pay out the seller.
You can explain gross vs net (buyer pays gross, seller nets less, the platform keeps the difference minus processing fees).
You can explain why a "hold" step exists between charge and payout at all.
You can articulate that "the charge succeeded" and "the seller got paid" are two different facts on two different clocks.
You could not yet explain who is legally the seller, or where the liability sits.

Level 3, Account Modeler.
You can explain the platform account vs connected account model and what "merchant of record" means.
You can describe, structurally, the difference between a charge that settles on the seller directly, a charge that transfers to the seller, and separate charge then transfer.
You can explain that the model you choose determines where the liability and the processing fee burden land.
You understand that this choice is expensive to change later.

Level 4, Identity Verifier.
You can explain why you cannot pay out to a seller you haven't verified, and the difference between KYC (individuals) and KYB (businesses).
You can name roughly what verification collects (ID, tax ID, beneficial owners, a payout bank account) and why (AML / sanctions obligations the platform inherits).
You can explain "capabilities" and "requirements" as the gate that blocks payouts until a connected account is verified.
You know verification is an ongoing state, not a one time checkbox, and that hosted onboarding keeps this data off your servers.

Level 5, Split Router.
You can take a single buyer charge and split it into the seller's share and the platform's application fee.
You can explain the difference between an application fee (your revenue) and a transfer (the seller's money), even though both come from one charge.
You can reason about a multi seller cart, one checkout fanning out to several sellers, and how you'd route each portion.
You can say where the processing fee is deducted and who bears it in a given split.

Level 6, Escrow Holder.
You can explain available vs pending balance and where held funds sit.
You can implement a "hold" using delayed or manual payout timing, and name the triggers that release funds (buyer confirms, timer expires, dispute closes).
You can explain the difference between escrow as a pattern (funds held pending a condition) and escrow as a regulated service (licensed third party custody), and why the word carries legal weight.
You can reason about how long to hold funds given a return or dispute window.

Level 7, Payout Reconciler.
You can explain payout schedules (automatic rolling vs manual/triggered) and what determines when available balance leaves for the seller's bank.
You can describe a payout as a batch that bundles many transactions net of fees, refunds, and adjustments.
You can use a balance transaction ledger to reconcile a payout back to the orders and fees that composed it, per connected account.
You can answer a seller's "why is this deposit this exact amount?" from the ledger, and you understand that year end seller tax reporting (1099 shaped) reads from this same data.

Level 8, Dispute Absorber.
You can explain the difference between a refund (you choose to give money back) and a chargeback (the buyer's bank forcibly pulls it), and walk a dispute through its lifecycle (dispute becomes evidence becomes win/lose).
You can describe the clawback problem, recovering funds after the seller was already paid out, and what a negative connected account balance is.
You can unwind a refund across a split, reversing the seller's share and the platform's application fee in the right order.
You can say, for a given Connect model, who ultimately eats the loss on a lost dispute.

Level 9, Risk Steward.
You can name fraud vectors on both sides: buyer side (stolen cards, account takeover, friendly fraud) and seller side (collusion, undelivered goods, cash out and vanish, transaction laundering).
You can explain why the platform is the party left holding losses from either side, and therefore manages risk actively.
You can explain reserves and rolling reserves as buffers against future disputes, and risk holds / payout pauses on suspicious accounts.
You can articulate the friction vs safety tension and the two sided trust problem (protect the buyer from bad sellers and yourself from bad buyers).

Level 10, Money Movement Architect.
You can hold the whole system at once, buyer, platform, connected accounts, provider as money truth, DB as order truth, webhooks as sync, reconciliation as safety net, reserves as liability buffer, and say which failure each layer defends against.
You can reason about multi currency and FX (presentment vs settlement currency, who bears conversion, cross border payouts) without inventing rates.
You can explain seller tax reporting (1099 shaped) and buyer side sales tax/VAT as separate obligations you calculate but never fabricate, and PCI scope minimization as a system property (hosted checkout + hosted onboarding keep card and identity data out of your scope).
You can draw the liability map: for any dollar in flight, who owns it, who's liable if it's disputed, and when it moves next.
You can choose a Connect model, hold policy, and reserve strategy for a new marketplace from its risk profile, and you know the one question to ask to stress test any marketplace: "walk me one order end to end, including a buyer dispute after the seller's already been paid."


Part 3. Concepts.

Payments, Marketplaces & Payouts, The Route Up.
Ten rungs from "money has two sides now" to architecting the money movement of a real marketplace, where a platform charges a buyer, holds the funds, and pays out a seller, while proving who everyone is and staying solvent when either side cheats. This guide assumes the Billing guide's spine (provider owns money truth, your DB mirrors it, webhooks sync them, reconciliation heals drift, idempotency is load bearing) and builds the two sided case on top of it. The spine here: a marketplace never really owns the money it moves, it routes funds from a buyer to a seller, takes a cut, verifies both parties, and carries the liability for the gap in time between money in and money out. That time gap is where escrow, disputes, fraud, and reserves all live. This is EDUCATION, not financial or legal advice. Every fee, rate, reserve percentage, payout delay, and tax threshold here is described structurally, real numbers come from your provider's dashboard, your compliance team, and your accountant, never from this guide. Each rung assumes only the rungs below it.

Rung 1, Marketplace Mapper.

Concepts: the shift from one sided billing (you charge a customer for your product) to two sided money (you sit between a buyer and a seller who transact with each other); the three parties, buyer, seller/merchant, platform, and the platform as an intermediary that facilitates a transaction it is not the ultimate provider of; money in vs money out as two distinct movements, not one; the platform's cut (take rate) as the business model; the three questions a marketplace answers that billing didn't, who is the seller and are they real, when does the seller get paid, and who is liable when the deal goes wrong.

Handle: Billing is a line between you and a customer; a marketplace is a triangle, money comes in one corner, goes out another, and your job is to route it, prove the corners are real, and hold the bag in the middle.

Lesson: L01, Two Sided Money

Rung 2, Flow Tracer.

Concepts: the core money flow, charge the buyer becomes hold the funds becomes pay out the seller, as three separable steps that can be seconds or weeks apart; gross vs net (buyer pays gross, seller receives net, platform keeps the difference minus processing fees); why the hold step exists at all (you may need to confirm delivery, wait out a dispute window, or verify the seller before releasing money); the funds flow diagram as the single most useful artifact in this domain; that "the charge succeeded" and "the seller has been paid" are two different facts on two different clocks.

Handle: Charge, hold, payout, three verbs on three clocks. Most marketplace bugs are one verb happening at the wrong time, or someone assuming two of them are the same event.

Lesson: L02, Charge, Hold, Payout

Rung 3, Account Modeler.

Concepts: the platform account vs connected (seller) accounts model (Stripe Connect shaped); merchant of record, who legally sells to the buyer, whose name is on the statement, who owes the tax and the refund; the structural charge models, a charge that settles directly on the seller's account, a charge on the platform that then transfers to the seller, and separate charge then transfer, and how each one moves the liability and the processing fee burden to a different party; on behalf of and settlement account choices; why the model you pick is the hardest thing to change later.

Handle: Choosing a Connect model is choosing where the liability sits and whose name is on the receipt, pick it like you're pouring the foundation, because you are.

Lesson: L03, Platform vs Connected Accounts

Rung 4, Identity Verifier.

Concepts: you cannot pay out to someone you haven't verified, KYC (know your customer, for individuals) and KYB (know your business, for entities) as legal prerequisites for moving money, not optional friction; what verification collects (identity documents, tax ID / TIN, beneficial owners, bank account for payout) and why (anti money laundering and sanctions obligations that the platform inherits); capabilities and requirements as the machine readable gate, a connected account can't receive payouts until its requirements are satisfied; hosted / provider run onboarding as the way to keep this data (and its liability) off your servers; verification as an ongoing state, not a one time checkbox (accounts can fall back into "requirements due").

Handle: Money movement is a licensed activity you're borrowing from your provider, and the rent is proving every seller is a real, sanctioned clear, tax identified party before a single dollar flows out.

Lesson: L04, KYC, KYB and Identity Verification

Rung 5, Split Router.

Concepts: splitting one buyer charge across parties, the seller's share and the platform's cut (the application fee / take rate) taken from a single payment; transfers as the mechanism that moves the seller's portion to their connected account; multi seller carts (one buyer checkout that must fan out to several sellers) via transfer groups or separate transfers; where the processing fee is deducted and who bears it in each split; the difference between an application fee (your platform's revenue) and a transfer (the seller's money) even though both come out of the same charge.

Handle: One charge, many pockets, a split payment is arithmetic on a single incoming dollar, and the only hard part is being explicit about which cent is revenue, which is the seller's, and which the processor already took.

Lesson: L05, Split Payments and Application Fees

Rung 6, Escrow Holder.

Concepts: the hold step made real, keeping the seller's funds in the platform's control before releasing them, to cover delivery confirmation, a return/dispute window, or seller verification; available vs pending balance as the two bucket model of where money sits; delayed payouts and manual payout timing as the levers that implement a hold; escrow as a pattern (funds held pending a condition) versus escrow as a regulated service (true third party custody with its own licensing), and why calling something "escrow" has legal weight you may not intend; release triggers (buyer confirms, timer expires, dispute closes) that move money from pending to available to paid out.

Handle: Holding funds is just refusing to advance the clock on "payout" until a condition is met, but the word "escrow" is a legal claim, so know whether you're implementing a pattern or promising a regulated service.

Lesson: L06, Escrow and Delayed Payouts

Rung 7, Payout Reconciler.

Concepts: the payout schedule (automatic daily/weekly/monthly rolling payouts vs manual/triggered payouts) and what determines when available balance actually leaves for the seller's bank; a payout as a batch that bundles many underlying transactions net of fees, refunds, and adjustments; the balance transaction ledger as the line item truth of every charge, fee, transfer, refund, and payout; reconciliation in the two sided world, matching each payout back to the orders and fees that composed it, per connected account, so a seller's "why is this deposit this amount?" always has an answer; tax reporting as a downstream consumer of this same ledger (what you paid each seller across the year, 1099 shaped), described as an obligation, never with invented thresholds.

Handle: A payout is a sealed envelope of many transactions minus many deductions, reconciliation is being able to reopen any envelope and name every cent, because eventually a seller (or an auditor) will ask.

Lesson: L07, Payout Scheduling and Reconciliation

Rung 8, Dispute Absorber.

Concepts: the two sided failure the billing guide couldn't have, a buyer disputes or charges back a payment after the seller was already paid out; chargebacks vs refunds (a refund is you choosing to give money back; a chargeback is the buyer's bank forcibly pulling it) and the dispute lifecycle (dispute becomes evidence / representment becomes win or lose); the clawback problem, reversing a transfer or driving a connected account into a negative balance to recover funds already sent, and what happens when the seller's balance can't cover it; refunds across a split (unwinding the seller's share and the platform's application fee, in the right order); who ultimately eats the loss under each Connect model chosen back at Rung 3.

Handle: The nightmare case is money you already paid out coming back, a dispute after payout is a clawback, and mastery is knowing, before it happens, whose balance it lands on and what you do when that balance is empty.

Lesson: L08, Chargebacks, Disputes and Refunds

Rung 9, Risk Steward.

Concepts: fraud and risk on both sides of the triangle, buyer side (stolen cards, account takeover, friendly fraud) and seller side (collusion, fake or undelivered goods, a seller who cashes out then vanishes, transaction laundering); the platform as the party left holding losses from either side, which is why it manages risk actively; reserves (a held back portion of a seller's funds) and rolling reserves as buffers against future disputes; risk holds and payout pauses on suspicious accounts; the tension between friction and safety (every verification step and hold costs conversion); the two sided trust problem, you must protect the buyer from bad sellers and protect yourself from bad buyers, and the same seller can be a victim on Monday and a fraudster on Tuesday.

Handle: You're liable for everyone's bad behavior in both directions, so you hold back money you might need to claw back, a reserve is just the platform pre losing an argument it hasn't had yet.

Lesson: L09, Fraud and Risk on Both Sides

Rung 10, Money Movement Architect.

Concepts: holding the whole two sided system at once, buyer, platform, connected accounts, provider as money truth, your DB as order/entitlement truth, webhooks as sync, reconciliation as safety net, reserves and holds as the liability buffer; the cross cutting concerns that only make sense at the top, multi currency and FX (buyer's presentment currency vs seller's settlement currency, who bears the conversion, cross border payouts), tax reporting (1099 shaped seller payout reporting and buyer side sales tax/VAT as separate obligations you calculate but never invent), and PCI scope minimization as a system property (hosted checkout and hosted onboarding so neither buyer card data nor seller identity data ever lands in your scope); drawing the liability map, for any dollar, who owns it right now and who eats it if it's disputed; choosing the Connect model, hold policy, and reserve strategy for a new marketplace from its risk profile; the diagnostic instinct, "walk me one order end to end: buyer charge, fee split, hold, payout, and what happens if the buyer disputes after the seller's paid."

Handle: A marketplace is a liability map drawn in money and time, mastery is being able to point at any dollar in flight and say who owns it, who's liable for it, when it moves next, and which layer catches it if the deal falls apart.

Lesson: L10, Marketplace Money Architecture


Part 4. High Level Lesson.

Payments, Marketplaces & Payouts, The High Level Lesson.
This is a standalone mini course, not a table of contents. Read it top to bottom and you have the whole ladder, the vocabulary, the mechanisms, and the one rule that resolves most marketplace money arguments: a marketplace never really owns the money it moves, it routes funds from a buyer to a seller, takes a cut, verifies both parties, and carries the liability for the gap in time between money in and money out. That time gap is where escrow, disputes, fraud, and reserves all live. This guide assumes the companion Billing guide's spine (provider owns money truth, your database owns access truth, webhooks sync them, reconciliation heals drift) and builds the two sided case on top of it. This is EDUCATION, not financial or legal advice. Every fee, rate, reserve percentage, payout delay, and tax threshold in this document is described structurally, real numbers come from your provider's dashboard, your compliance team, and your accountant, never from a study guide. Ten parts, one per rung, each self contained enough to answer out loud.

Part 1, Marketplace Mapper: Two Sided Money.

The Handle: Billing is a line between you and a customer; a marketplace is a triangle, money comes in one corner, goes out another, and your job is to route it, prove the corners are real, and hold the bag in the middle.

The mechanism.

One sided billing has two parties and one relationship: a customer pays a business, and the business keeps the money. It owns every dollar that lands in its account, it can spend it, refund it, argue about it, because it's the business's own money for the business's own product. A marketplace breaks that shape. Instead of a line between payer and payee, you get a triangle: a buyer pays the platform, and the platform is now holding money that isn't fully its own, because most of it economically belongs to a seller who actually provided the goods or service. The platform has to route that money onward, minus whatever fee it's entitled to keep.

That's the single structural fact everything else in this guide falls out of: the platform's bank balance, at any given moment, contains money it does not own. In billing, "money in our account" and "our revenue" are nearly the same thing. In a marketplace, "money in our account" is mostly other people's money in transit, and only a thin slice, the platform's cut, or take rate, is actually revenue. Get sloppy about that distinction and you'll eventually treat seller money as your own revenue, or fail to keep enough cash on hand to cover refunds and clawbacks, or lose track of whose money funds a chargeback once the seller has already spent theirs.

Two money legs exist where billing only had one: buyer to platform (which looks like ordinary billing, a card gets charged, a processor is involved) and platform to seller (the leg that doesn't exist at all in one sided billing). The platform is not a party to the underlying deal, it didn't make the honey, build the app, or drive the car, but it is a party to both money movements. It's worth being precise about what makes this "two sided," too: having buyer and seller user roles in your product isn't the same as having two sided money. A classified ads site where payment happens off platform has two sided product but zero sided money, the platform never becomes a financial intermediary. Two sided money specifically means the platform is in the payment path for both legs, collecting from the buyer and responsible for getting funds to the seller. That responsibility is what creates everything downstream: holds, payouts, KYC, disputes, reserves.

The platform's fee is the only piece of money in the whole triangle that is unambiguously its own revenue, compensation for doing the work of routing: running checkout, verifying identity, handling disputes, providing trust and discovery. Everything else passing through the platform's accounts is a liability it owes out, not an asset it can spend.

Worked example.

A farmers' market app connects shoppers with local beekeepers. A shopper pays $30 for a jar of honey. That $30 is not the app's money, it belongs to the beekeeper who showed up and listed the honey. The app's job is to make the transaction possible (checkout, trust, dispute handling) and take a small cut, say $3, before passing the remaining $27 to the beekeeper. If the app's finance team books that $30 charge as revenue the moment it lands, they've made the classic mistake: only $3 is revenue, and $27 is a liability sitting in the app's account until it's paid out. If the honey never arrives, the shopper's instinct is to blame the app, even though the app never touched a single bee, because the app is who they paid.

Self quiz.
What structurally distinguishes a marketplace's money flow from one sided billing's money flow?
Why isn't having "buyer" and "seller" user roles in your product enough to call it two sided money?
In the buyer platform seller triangle, which piece of money is unambiguously the platform's own revenue, and why does that matter for how the platform should account for the rest of what it holds?

Part 2, Flow Tracer: Charge, Hold, Payout.

The Handle: Charge, hold, payout, three verbs on three clocks. Most marketplace bugs are one verb happening at the wrong time, or someone assuming two of them are the same event.

The mechanism.

In billing, money moves in one direction on one clock: the customer pays, you keep it, done. In a marketplace, money passes through the platform on its way to someone else, and that changes everything about timing. A buyer's card gets charged the moment they check out, synchronous, done in seconds. But the seller doesn't get their cut the instant the charge clears. They get paid on some later schedule, after the platform has had a chance to see whether the order actually went fine. If the buyer disputes the charge, or the order gets refunded, the platform needs to be able to unwind that money before it's irreversibly sent out the door.

That gap between "money came in" and "money went out" is a deliberate design choice, not an accident. The mental model: charge, hold, and payout are three separable steps, each with its own trigger, its own clock, and its own failure modes. Charge is the buyer's payment method being debited, synchronous, like ordinary billing. Hold is a state on a ledger, not a physical vault: the money sits, tracked as belonging to a specific seller account, not yet eligible for payout, for anywhere from seconds to weeks. Payout is the money actually leaving the platform's control for the seller's bank account, on a schedule, usually batched with many other charges.

The hold step exists because of problems that only show up after the charge: a card network dispute can arrive days or weeks later; orders get canceled or never delivered; some charges warrant a manual fraud review window; a seller who hasn't finished identity verification isn't payout eligible regardless of dispute risk. Every day of hold is a day the platform can still act cheaply, reverse a pending or available balance for free. Once payout happens, reversing the seller's side becomes a clawback: asking someone for money back, which is far harder than simply not sending it.

Money in the hold lives in one of a few states: pending (charge succeeded, hold hasn't cleared), available (hold cleared, eligible for the next payout), or paid out (actually transferred, the only state where money has left the platform's control). A single order also produces two different numbers that must never be conflated: gross (what the buyer was charged) and net (what the seller actually receives, after processing fees, the platform's own cut, and any refunds). A seller's payout is almost never simply "sum of charges I received", it's a net figure, and reporting gross where net is expected (or vice versa) generates instant mistrust.

Worked example.

A food delivery order: the customer's card is charged $40 the instant they tap "order" (t=0). The restaurant doesn't see that money right away, it sits pending on the platform's ledger for, say, two days while the hold clears, then moves to available (net of fees, say $36). The actual bank deposit to the restaurant happens on the platform's next scheduled payout run, maybe five days after that. If the customer disputes the charge on day one, the money is still pending or available, a clean, free reversal. If the dispute instead arrives after the restaurant's been paid, the platform now has to claw the money back from a restaurant that may have already spent it.

Self quiz.
Why can't a platform simply forward the buyer's charge straight to the seller's bank account in one atomic operation, in most real marketplace designs?
A seller sees "$500 available" in their dashboard. Has that money reached their bank account?
Why is it misleading to describe a seller's payout amount as "the sum of what buyers paid for their orders"?

Part 3, Account Modeler: Platform vs Connected Accounts.

The Handle: Choosing a Connect model is choosing where the liability sits and whose name is on the receipt, pick it like you're pouring the foundation, because you are.

The mechanism.

Lesson 2 traced when money moves. This lesson asks whose money it legally is at each step, and the answer isn't philosophical, it's the exact question a card network, a tax authority, or a dispute arbitrator asks when something goes wrong. The precise answer is always one specific account, and Connect shaped systems (the vocabulary this lesson uses, after the most widely deployed implementation of this pattern, though the underlying shape exists with any marketplace capable processor) give you a platform account and one or more connected accounts, one per seller.

The actor that decides everything: the merchant of record (MoR), the legal entity considered the seller for a transaction. Whoever the processor treats as MoR is whose name shows on the buyer's statement, who's responsible for sales tax in many jurisdictions, who owns the refund/chargeback relationship, and whose business rules govern the sale. It's a legal and financial designation, not a UI decision, you don't become merchant of record by putting your logo on the checkout page.

Connect shaped account models give you a small number of ways to answer "who's MoR," each trading control for liability differently. If the platform is MoR, every charge processes on the platform's own account; connected accounts exist mainly to receive payouts. The platform carries chargeback liability and usually the base processing fee, but controls the checkout experience end to end, common for gig economy and less established sellers. If the connected account is MoR (a "direct charge" in Connect vocabulary), the charge is created on the seller's account: the seller's name shows on the buyer's statement, the seller's account absorbs the dispute first, and processing fees land there by default. The platform narrows to taking an application fee, closer to a payment facilitator than a seller, and common for larger, more independent sellers who want their own brand identity. Most real marketplaces live somewhere in between, "destination charges" where the platform initiates the charge but funds and dispute obligation route substantially to the connected account, with "on behalf of" parameters shifting which account's statement descriptor or region governs.

The load bearing fact: liability and fee burden don't automatically follow the money, they follow the model you picked. Two marketplaces can move identical dollars through identical checkouts and have completely different companies holding the chargeback risk, purely because of which shape they chose. And taking a cut is not the same fact as being the seller, a platform can take a 20% application fee while the seller is legally MoR, statement descriptor, and chargeback respondent, or vice versa.

Worked example.

An events ticketing marketplace onboards brand new, unverified individual sellers (people reselling personal tickets) and also established professional resellers with their own storefronts. For the unverified individuals, the platform chooses platform as MoR: tighter control, the platform's own name on the statement, and the platform absorbing chargeback risk while the seller has no track record yet. For established, verified professional resellers, the platform graduates them to connected account as MoR: the reseller's business name appears on the buyer's statement, and disputes land on the reseller's account first. Same product, same checkout flow, two different liability maps, chosen deliberately per seller tier, not left to whichever API call was easiest to wire up.

Self quiz.
A platform takes a 20% application fee, but the buyer's statement shows the seller's business name and the seller's account is first to receive a chargeback notification. Who is the merchant of record?
Why can't you infer who pays the processing fee just by knowing who the merchant of record is?
Name two things, other than the application fee, that should logically follow whichever account is designated merchant of record.

Part 4, Identity Verifier: KYC, KYB and Identity Verification.

The Handle: Money movement is a licensed activity you're borrowing from your provider, and the rent is proving every seller is a real, sanctions clear, tax identified party before a single dollar flows out.

The mechanism.

Creating a connected account via API is trivial, a POST request with a country code. That account existing in your database is not the same as it being allowed to receive money. Between those two states sits identity verification, and the mental model for the whole lesson is: verification is a gate, not a form. The form is just how data gets collected; the gate is a live status the underlying payments infrastructure checks before it lets a single dollar move outbound, because the infrastructure, not usually the platform itself, is the one carrying the regulatory anti money laundering obligation.

Two different questions get asked depending on who's behind the account. KYC (Know Your Customer) applies to individuals, confirming a real person exists: legal name, date of birth, address, a government ID. KYB (Know Your Business) applies to registered entities, and it's a heavier lift because a business isn't a single verifiable human, it needs legal registration, a tax ID, and identification of beneficial owners, real people who own or control a meaningful share of the business (regulators care because that's how shell companies and money laundering get uncovered). Most marketplaces need both flows, since sellers show up as individuals and businesses, sometimes switching as they grow.

Requirements are not a fixed checklist, they're dynamic, driven by the account's country, its business type, what it's actually trying to do, and volume/risk signals. This is where capabilities and requirements become the concrete mechanic: a connected account has capabilities (receive charges, hold a balance, receive payouts), each with a status, and each inactive capability carries specific outstanding requirements. The payout capability is the one that matters most: you cannot pay out to an account until its payout capability is active, which means until its requirements are satisfied. That's not a policy the platform chooses to enforce, it's a hard gate baked into the infrastructure underneath.

The default way to satisfy this gate without inheriting its liability is hosted onboarding: redirect the seller to a provider hosted page (or embed a provider hosted component) where the seller submits their own identity data directly to the provider. The platform gets back an account ID and a stream of status updates, never the SSN, never the ID scan. This mirrors hosted checkout for buyers: instead of building the trust critical, liability heavy surface yourself, you redirect to infrastructure that specializes in it and only handle the result. And verification is a standing state, not a one time checkbox, an account can regress back to "requirements due" from a volume spike, an expired document, a country change, or a regulatory update, and payout gating logic has to check live status, not a cached flag from signup.

Worked example.

A freelance design marketplace onboards a new seller. The platform creates a connected account shell via API and immediately checks its capability state: payout related capabilities are inactive, with currently due requirements listed. The platform generates a one time hosted onboarding link and redirects the seller there; the seller enters their legal name, ID, address, and bank details directly into the provider's hosted flow, none of it ever touches the platform's servers. A webhook later reports the account's payout capability flipped to active, and only then does the platform's UI let that seller cash out. Six months later, a regulatory refresh triggers re verification; the seller's payout capability flips back to inactive with a new requirement, and the platform's "requirements outstanding" UI, not a support ticket, is what tells them exactly what's missing.

Self quiz.
Why can't a platform simply pay out to a connected account the moment it's created in the API?
What's the core difference between KYC and KYB, and why does a marketplace often need both?
Why is hosted onboarding the recommended default over building your own identity collection form?

Part 5, Split Router: Split Payments and Application Fees.

The Handle: One charge, many pockets, a split payment is arithmetic on a single incoming dollar, and the only hard part is being explicit about which cent is revenue, which is the seller's, and which the processor already took.

The mechanism.

Picture a single $100 credit card swipe at a farmers market app. The buyer sees one charge, one line on their statement. But behind that one swipe, the money has to become at least two things: the seller's share and the platform's cut. If the cart spans three sellers, that one charge has to become four pieces. The mental model: splitting is not a payment action, it's an attribution action. The card network processes one charge; nothing physically divides the money at the network level. What splits is the bookkeeping, who the money belongs to inside your ledger, before a later, separate step actually moves it out the door.

In Connect shaped systems, the platform's cut has a name: the application fee, the amount the platform is permitted to keep from a charge that otherwise belongs to a connected account. It has to be tracked as its own object, not derived as "whatever's left over," because later events (partial refunds, disputes) need to know exactly how much fee the platform was entitled to at the time of the original order, independent of what happens to the seller's share afterward. A transfer is the separate mechanism that moves the seller's share from the platform's balance to the connected account's balance, conceptually, charge is buyer to platform balance, transfer is platform balance to seller balance, and they are two different money movements that can fail and be reversed independently. A failed transfer doesn't undo a charge, and a refunded charge doesn't automatically undo a transfer, the platform has to decide the unwind policy explicitly.

The fee itself is computed once, at order finalization, and becomes a durable, immutable fact attached to that charge, not recalculated at payout time. If a seller's tier or the fee percentage changes later, old orders should never silently reprice; that breaks reconciliation and looks like theft from the seller's point of view.

A multi seller cart turns one charge into N+1 destinations, N sellers plus the platform. The common shape is one charge with N separate transfers, one per seller, tagged with order and seller IDs so they're traceable later. The uncomfortable question this forces: what happens if one seller's transfer fails while the others succeed? The answer is to isolate failures per seller, don't roll back sellers A and C's successful transfers because seller B's account has a problem. That punishes people who did nothing wrong.

Worked example.

A $130 cart contains an $80 item from Seller A and a $50 item from Seller B, with a platform take rate that nets out to $72 for A, $45 for B, and $13 retained as the platform's application fee. The charge captures $130 into the platform's balance. Two separate transfers fire: $72 to Connected Account A, $45 to Connected Account B, each tagged with the order ID and seller ID. The remaining $13 simply stays in the platform's own balance, recognized as revenue, no transfer needed, because it was never anyone else's money to move. If Seller B's transfer fails (bad bank details), Seller A still gets their $72 on schedule; the platform alerts on and retries only the B leg.

Self quiz.
Why is it wrong to say the card network "splits" the payment between the platform and the seller?
In a three seller cart, if one seller's transfer fails, what should happen to the other two sellers' transfers, and why?
What's the difference between computing the split at order finalization versus at payout time, and why does it matter?

Part 6, Escrow Holder: Escrow and Delayed Payouts.

The Handle: Holding funds is just refusing to advance the clock on "payout" until a condition is met, but the word "escrow" is a legal claim, so know whether you're implementing a pattern or promising a regulated service.

The mechanism.

Lesson 2 established the hold as a step. This lesson is about what the hold is actually made of. Payment processors that support marketplace style holds typically expose two numbers per connected account: a pending balance and an available balance. Money lands pending first, charge succeeded, but a hold window hasn't elapsed. After the window clears, funds move to available. Only available funds can actually be paid out. This two bucket model is the mechanical substrate underneath every "your funds will be available in N days" message.

Delayed payout is a policy layered on top of that mechanism. The processor's pending to available transition is often automatic and time based, but a marketplace frequently wants to hold funds longer, for reasons the processor has no way to know: "don't release the seller's cut until the buyer confirms delivery," "don't pay the host until checkout day passes with no dispute." That's the platform adding its own gate on top of the processor's gate.

The distinction worth taking seriously, because it's a legal fork and not just vocabulary: escrow as pattern versus escrow as regulated service. Escrow as pattern is what nearly every software marketplace is actually doing when it says "we hold the funds", using the payments processor's built in delayed payout or manual payout feature to defer when a transfer happens, while the money never leaves the processor's own regulated custody. Escrow as regulated service is a different animal entirely: a licensed escrow agent, or a platform that has itself become a licensed money transmitter, holds funds under contractual and legal obligations specific to escrow law, common in real estate, large B2B deals, and some high value categories, and it comes with licensing and fiduciary duties a typical software platform doesn't want and usually doesn't need. Nearly everything at ordinary marketplace scale is escrow as pattern; reach for the regulated version only when transaction size, category, or a regulator specifically demands it, and treat that as a legal conversation, not an engineering one.

What actually distinguishes one marketplace's hold policy from another's is the release trigger: time based (N days after charge), confirmation based (buyer marks order received), inspection window based (release automatically if no dispute is filed within a window), milestone based (services, released per approved milestone), or manual/moderation based. Most real systems combine two or three, hold until delivery confirmed OR the inspection window expires, whichever comes first, capped by a maximum hold length so honest sellers aren't left waiting indefinitely for a signal that never arrives. Every hold also needs a documented default on ambiguity behavior (usually: release, since most transactions are fine and an indefinite hold punishes honest sellers for a minority of bad ones) and should be scoped per order, not per account, freezing a seller's entire balance over one disputed order punishes every other buyer's completed purchase too.

Worked example.

A rental marketplace holds a host's payout until three days after the guest's checkout date, or immediately if the guest files no complaint within 24 hours of checkout, whichever comes first, capped at a 10 day maximum hold regardless of which trigger fires. This is escrow as pattern: the platform is telling its processor "delay this transfer," not operating a licensed escrow account. If a dispute is filed on day two of the hold, the funds are still pending, a clean, free reversal. If a dispute instead arrives after day ten, when the payout has already gone out, the hold's job is over; that's now a clawback problem (Lesson 8), not an escrow problem.

Self quiz.
What's the difference between a payment's "pending balance" and "available balance," and why does a payout only ever draw from one of them?
A marketplace advertises "funds held in escrow until delivery is confirmed." Is this necessarily a regulated escrow arrangement?
Why does every delayed payout policy need a maximum hold length, even if the "real" release trigger seems reliable?

Part 7, Payout Reconciler: Payout Scheduling and Reconciliation.

The Handle: A payout is a sealed envelope of many transactions minus many deductions, reconciliation is being able to reopen any envelope and name every cent, because eventually a seller (or an auditor) will ask.

The mechanism.

A seller who sold twelve things this week sees one number land in their bank account on Friday. That single number is the net result of all twelve sales, plus a partial refund, plus a processor fee adjustment, plus a dispute on a completely different, older order. Payout scheduling is the policy question of when money leaves; reconciliation is the accounting question of whether you can prove what left and why. Most platforms get scheduling nearly for free from their processor's configuration options. Almost nobody gets reconciliation for free, it's where real engineering has to happen, because it's where support tickets, accounting close, and tax reporting all converge.

A payout is a batch, not a payment: the sum of a set of ledger entries since the last payout, charges that settled, application fees taken, refunds issued against orders in that account, chargeback debits, manual adjustments. Because the payout's batch boundary (payout date) doesn't line up with the order boundary (order date), a refund on a three week old order shows up in this week's payout, not that order's original one. This mismatch is the single biggest source of "where did my money go" tickets, and it's exactly why reconciliation has to be transaction level, not order level. Payout schedules themselves are a policy knob, not a fixed technical constant, frequency, delay, minimum threshold, and manual override/pause are all levers a platform tunes per connected account, often as part of risk posture (newer or riskier accounts ride slower, more conservative schedules).

The data model that makes reconciliation possible has three layers, and the relationships between them matter: orders (buyer facing, what was purchased, from whom, for how much), ledger transactions (accounting facing, each individual credit or debit against a connected account's balance; one order can produce several over its life), and payouts (bank facing, a batch of ledger transactions netted into one transfer). A payout doesn't reference orders directly, it references the ledger transactions swept into it, and each transaction references the order that produced it. Reconciliation walks payout becomes transaction becomes order, never payout becomes order directly. Most Connect shaped processors expose this natively, but the platform's job is to mirror it into its own persisted database, built from webhooks, never queried live against the processor mid request, so it can be joined against order data the processor has never heard of (line items, buyer identity, SKU).

A payout also has its own lifecycle, and only one state actually means the seller has the money: pending/in transit (transfer initiated, bank hasn't confirmed), paid (funds landed, the state a "you got paid" notification should wait for), failed (bank rejected it, common enough with real bank details that it needs first class handling, not edge case treatment), and canceled.

Worked example.

A seller's weekly payout shows $340, and they email asking why it's lower than expected. The platform's own persisted ledger mirror, built from webhooks, not a live processor call, is queried for every transaction tagged with that payout's ID: two clean charges totaling $215, a partial refund of $40 on a three week old order, and a dispute debit of $85 from an even older order that just resolved against the seller. $215 − $40 − $85 doesn't quite reach $340 on its own, the remainder comes from other clean charges in the batch, but the point is the support agent can paste back the specific order numbers and transaction types that caused the delta, not gesture vaguely at "fees and adjustments."

Self quiz.
Why can a single weekly payout include a refund from an order that was placed and originally paid out a month earlier?
What are the three layers in the reconciliation data model, and how does a payout relate to an order, directly, or through something else?
Why should reconciliation views be built against a persisted ledger mirror rather than live calls to the processor?

Part 8, Dispute Absorber: Chargebacks, Disputes and Refunds.

The Handle: The nightmare case is money you already paid out coming back, a dispute after payout is a clawback, and mastery is knowing, before it happens, whose balance it lands on and what you do when that balance is empty.

The mechanism.

Every lesson so far assumed the happy path: buyer pays, platform holds, seller gets paid, everyone moves on. This lesson is about what happens when that path breaks after the third step already happened. In one sided billing, a refund is simple, you gave the money, you still have it, you can take it back. In a marketplace, by the time a buyer complains, the money has usually already left the building: it went to the seller's payout, and the seller may have already spent it or vanished. The platform is left holding a claim against money it no longer has.

Three mechanisms need to be kept straight, because conflating them is the biggest source of confusion. A refund is the seller (or platform, on the seller's behalf) voluntarily giving money back, cooperative, usually cheap, initiated by the seller or platform. A dispute/chargeback is the buyer's card issuing bank forcibly reversing the charge, non cooperative, carrying a fee and an evidence burden regardless of outcome, and happening to the seller rather than being chosen by them. The variable that decides who's exposed is reversal timing relative to payout: a chargeback caught before payout just erases revenue that was never disbursed, a known, bounded cost. A chargeback after payout is a credit event, the platform now has exposure to a specific seller's solvency, no different in kind from having lent them money.

Why the seller ends up on the hook at all: in most Connect shaped models, the processor holds the platform liable for chargebacks on charges it processed (per the merchant of record model chosen in Lesson 3), but the platform's own business logic almost always passes that liability through to the seller, because the seller, not the platform, kept the goods and the money. The processor debits the platform; the platform's ledger then debits the seller. Two clawback hops, one underlying event. When a seller's account is debited and has no funds in escrow to cover it, the balance goes negative, a real receivable, not a dead flag, recovered (in order) from a reserve if one exists, then future payouts, then a linked bank debit, then, if none of that works, written off.

Refunds across a split are a mirror image unwind: a full refund has to reverse both the seller's transfer and the platform's application fee, or the ledger stops balancing. Partial refunds are the harder case, deciding whether the seller's share shrinks proportionally, the platform's fee shrinks proportionally, or one side absorbs the whole thing is a policy decision that has to be made and documented before the first partial refund happens, not improvised order by order.

Worked example.

A buyer files a chargeback on an order that was fully paid out to the seller three weeks earlier. The card network pulls the funds back from the platform immediately, the platform is merchant of record under its chosen model. The platform's ledger responds in two moves: it debits its own application fee revenue for that order, and it debits the seller's connected account for their original share. The seller's balance happens to be $30, but the debit is $60, the account goes negative $30. That negative balance sits as a receivable until the seller's next batch of sales generates enough available balance to cover it, or, if the seller closes their account first, the platform has to make a deliberate write off decision, the debt doesn't vanish just because the account did.

Self quiz.
Why does the timing of a dispute relative to the payout schedule matter more than the dispute's outcome?
A buyer requests a refund on an order that already paid out. Walk through what has to happen on the platform's ledger, the seller's balance, and the buyer's statement.
What's the difference between a refund and a chargeback, and why does that difference matter for how a platform builds its support flow?

Part 9, Risk Steward: Fraud and Risk on Both Sides.

The Handle: You're liable for everyone's bad behavior in both directions, so you hold back money you might need to claw back, a reserve is just the platform pre losing an argument it hasn't had yet.

The mechanism.

In one sided billing, fraud has a simple shape: someone uses a stolen card, you eat a chargeback, you move on, your loss, your one ledger. A marketplace breaks that simplicity in two directions. Buyer side fraud looks the way it always has: stolen cards, account takeover, "friendly fraud" where a legitimate cardholder disputes a charge they actually authorized. Seller side fraud is the pattern that doesn't exist in one sided billing at all: a seller who takes orders and never ships, sells counterfeit goods, runs collusive transactions with a fake "buyer" to extract payouts (often funded with stolen cards, money laundering with extra steps), or onboards as a shell business specifically to cash out before anyone notices (a "bust out"). These surfaces interact: a spike in buyer side chargebacks against one connected account is frequently the first signal of seller side fraud, not a separate problem.

The structural reason the platform ends up holding the loss traces straight back to Lesson 2's timing: a charge happens now, a payout happens later, and a dispute can arrive weeks after that. By the time a buyer disputes a charge, the seller has often already been paid, the money has left the platform's control and landed in the seller's bank account, but the card network debits whoever it considers merchant of record, usually the platform. The platform is structurally positioned as first loss capital: it fronts the payout speed sellers want, and it absorbs the gap when a dispute lands after the money is gone. Good KYC/KYB at onboarding doesn't solve this, verifying who a seller is stops fake identities, but does nothing about a real, verified person choosing to defraud buyers later, or drifting into a scheme once they understand the payout timing.

If loss can't always be fully prevented or clawed back after the fact, the remaining lever is to not hand over all the money in the first place. A flat reserve withholds a fixed percentage from every payout, released after a fixed period, simple, but applies the same brake to low risk and high risk sellers alike. A rolling reserve is more targeted: a percentage of each payout is held back on a continuously refreshing window, so the reserve balance always covers roughly the platform's recent exposure window without ever fully unfreezing (or fully committing to a one time hold on) the seller's payouts, typically applied selectively to elevated risk sellers, since a reserve is a real cost to a seller's cash flow. A risk hold is different in kind: not a routine skim but an event triggered freeze, a volume spike, a dispute cluster, a pattern mismatch, pausing payout for a specific account pending manual review, investigative and temporary by design rather than a standing term.

Defense here is layered, and each layer catches less than the one before it: prevention (KYC/KYB, transaction monitoring, velocity checks) stops some fraud before money moves; buffers (reserves, risk holds) keep a slice of the seller's money inside platform control so a dispute has something to net against; absorption is whatever gets through both, becoming a loss the platform (or, per its terms, the seller via negative balance) has to eat. There's no fraud proof setting, only a chosen risk appetite, tuned between "too little reserve, disputes routinely exceed it" and "too much reserve, sellers churn off from strangled cash flow."

Worked example.

A three week old seller in a high ticket category with no track record is placed under a 10% rolling reserve with a 30 day window from day one, a deliberate buffer decision, not a punishment, because the platform has no history to judge them by yet. In week four, that seller's transaction volume triples in a single week and their listed business description no longer matches their actual sales pattern. That's a risk hold trigger, independent of the standing reserve: the platform freezes the next payout for manual review. The review confirms the pattern looks like a bust out, sales volume funded partly by disputed cards. The rolling reserve, already in place, is what gives the platform something real to net the eventual chargebacks against, rather than discovering after the fact that the seller had already cashed out everything.

Self quiz.
Why does the platform, rather than the buyer or the seller, typically end up holding fraud losses in a marketplace?
What's the difference between a reserve and a risk hold?
Why is a spike in buyer side chargebacks against one seller often a leading indicator of seller side fraud?

Part 10, Money Movement Architect: Marketplace Money Architecture.

The Handle: A marketplace is a liability map drawn in money and time, mastery is being able to point at any dollar in flight and say who owns it, who's liable for it, when it moves next, and which layer catches it if the deal falls apart.

The mechanism.

Nine rungs taught nine mechanisms in isolation: the charge/hold/payout clock, account models, KYC gates, split payments, escrow triggers, payout batches, chargebacks, fraud reserves. This lesson teaches nothing new mechanically, it teaches you to hold all of it at once, because the question that actually shows up on the job is "we're building a new marketplace, what should the money architecture look like?" That question has no single right answer, but it has a right process: draw where money sits and who is liable for it at every moment between "buyer clicks pay" and "seller can spend the funds," in a dependency order, because these decisions constrain each other. Escrow length affects reserve needs. Charge model affects who files tax reports. Account model affects PCI scope.

The order that actually matters: charge model / merchant of record first (Lesson 3), the first domino, determining who owns chargeback liability and who the processor considers its customer. Then account model, whose balance the money lands in, and who has to clear KYC/KYB (Lesson 4) to unlock payouts. Then split shape (Lesson 5), single seller or multi seller carts, which sets the complexity of transfer logic and reconciliation. Then hold policy (Lesson 6), what triggers release from pending to available, setting how long the platform is exposed before money is gone. Then dispute/refund unwind (Lesson 8), the clawback path once funds have been held and released. Then risk posture (Lesson 9), reserves and holds sized against the loss patterns the earlier choices actually expose the platform to.

Three cross cutting concerns layer on top of that stack, new to this lesson. Multi currency and FX: the moment buyers and sellers aren't in the same currency, exchange rate movement between charge and payout becomes a new axis of risk, and someone bears it, the platform, the processor, or a seller receiving a variable payout amount. This is a product decision made deliberately, not a default discovered by accident during a rate swing, and it has to be decided before charge code is written because retrofitting it later touches every layer. Tax reporting (1099 shaped): reporting responsibility tracks merchant of record, and it's why KYC/KYB collects a tax ID at onboarding in the first place, if that data isn't captured then, you can't easily go back and collect it from someone already paid. Aggregation is per seller, per year, across the whole relationship, a very different query shape than reconciling one payout batch. PCI scope minimization: the same hosted boundary architecture used for KYC, hosted checkout fields so raw card numbers never touch the platform's servers, dramatically shrinks compliance burden, but scope creep (a support tool logging a full card number "for debugging," a CSV export with raw account numbers) can quietly undo that minimization, so it's a property defended continuously, not a box checked once.

The artifact that ties the whole system together is the liability map: a stage by stage accounting of who owns the money, who's exposed to loss, and what unblocks the next stage, walked through the happy path, the dispute case, and the cross border case. The single most counterintuitive fact the map reveals: the point of maximum platform exposure is right after payout, not before it, the money has left the platform's control, but a chargeback can still arrive afterward. Everything upstream (hold policy, reserves, payout scheduling) exists to shrink the window during which money can be both gone and disputed at the same time.

Worked example.

A team is architecting a new marketplace for handmade goods with individual hobbyist sellers who have no business history. Working the order: merchant of record is chosen as platform first, because unverified individual sellers shouldn't be the card network's direct counterparty. Account model follows, connected accounts exist to receive payouts, not to be charged directly. Split shape is simple (single seller per order, no multi seller carts yet). Hold policy is set to "release 3 days after delivery confirmation, capped at 10 days." Given that hold and the platform first MoR choice, dispute unwind routes clawbacks through the seller's connected account balance first, then a reserve. Risk posture: because these are unverified, no history sellers, a flat 10% reserve applies to every seller for their first 90 days, graduating to no reserve once a clean track record is established. Only after all six of those are pinned down does the team layer in that all transactions are single currency (US only, for v1) and sketch the liability map for one representative order, confirming, on paper, that the platform's exposure window between payout and the close of the dispute period is small enough to be covered by the 90 day reserve policy.

Self quiz.
Why does the order of decisions matter, why pick merchant of record before charge model, rather than the other way around?
Why is "payout complete" the point of maximum platform exposure rather than the point where exposure ends?
What's the relationship between the KYC/KYB data collected at onboarding and a platform's ability to do 1099 shaped tax reporting later?

Closing: the whole ladder in one breath.

A marketplace's money is a triangle, not a line, the platform routes funds it doesn't own, and its fee is the only piece that's unambiguously its own (1). That routing happens as three separable steps on three clocks, charge, hold, payout, with gross and net diverging along the way (2). Who's legally the seller, the merchant of record, is a foundation pouring decision that routes chargeback liability, statement descriptor, and default fee burden to one specific account (3). No dollar moves out to a seller who hasn't cleared a verification gate, KYC for people, KYB for businesses, both gated by live capability status, not a cached checkbox (4). One buyer charge becomes many ledger attributed pieces, seller shares and a platform application fee, computed once at order finalization and moved by transfers that can succeed or fail independently (5). The hold step is refusing to advance the clock until a release trigger fires, and calling it "escrow" is a legal claim you should only make if you mean the regulated kind (6). A payout is a batch, not a payment, netting many transactions across many orders, reconciliation is proving that any payout, any cent, traces back through a transaction to an order (7). The nightmare case is a dispute after the seller's already been paid, a clawback that can drive a connected account negative, and refunds across a split have to unwind both the seller's share and the platform's fee (8). Fraud runs both directions, buyer side and seller side, and because payouts often outrun disputes, the platform sits as first loss capital, which is exactly what reserves and risk holds exist to buffer (9). And holding the whole system at once, merchant of record first, account model, split shape, hold policy, dispute unwind, and risk posture, in that dependency order, plus multi currency, tax reporting, and PCI scope layered on top, produces one liability map where every dollar in flight has a named owner, a named risk bearer, and a known nex truncated


Part 5. Two Sided Money.

Two Sided Money.
A marketplace doesn't collect money for itself, it routes someone else's money to someone else, and keeps a slice for making the introduction.

Tier: 1/10 Marketplace Mapper Lesson handle:

Intuition.

Picture the difference between a lemonade stand and a farmers' market organizer.

The lemonade stand is one sided billing: a customer pays the stand, the stand keeps the money. That's the whole story. If you've built a SaaS billing system, a subscription product, or a checkout flow, this is the shape you know, one payer, one payee, and they're the same entity as the business you're building for.

The farmers' market organizer is different. A shopper hands over money for a jar of honey, but that money isn't the organizer's. It belongs to the beekeeper who showed up and set up a table. The organizer's job is to make the transaction possible, provide the space, the foot traffic, the card reader, maybe the trust and dispute handling, and in exchange, take a small cut before passing the rest to the beekeeper.

That's a marketplace. The moment your product sits between a buyer and a seller who are both someone else, you've left one sided billing behind, and a whole category of new problems opens up: whose money is this, when do they get it, what if the honey never arrives, and what happens to your business if the organizer has to cover a refund out of pocket because the beekeeper already spent the cash and vanished?

This lesson is about seeing that shape clearly, the buyer platform seller triangle, before you touch a single implementation detail. Every later lesson in this guide (holds, Connect accounts, KYC, splits, escrow, payouts, disputes, fraud, multi currency) is a consequence of this triangle existing. If you don't internalize the triangle first, every one of those topics will feel like an arbitrary pile of rules instead of the obvious answer to "well, what else could you do?"

What's actually happening.

In one sided billing, there are two parties and one relationship: customer and business. The business owns every dollar that lands in its account. It can spend it, refund it, argue about it, because it's the business's money and the business's product.

In a marketplace, there are three parties and (at minimum) two financial relationships layered on top of one transaction:
Buyer Platform: the buyer pays the platform (or pays through the platform's checkout). This is the leg that looks like normal billing, a card gets charged, a payment processor is involved, money moves into an account the platform controls.
Platform Seller: the platform is now holding money that isn't fully its own. Most of it economically belongs to the seller who provided the goods or service. The platform has to move that money onward, minus whatever fee it's entitled to keep.

The platform is not a party to the underlying deal, it didn't sell the honey, but it is a party to both money movements. This is the core structural fact of marketplace money: the platform's bank balance, at any given moment, contains money it does not own.

That single fact is why marketplace payments are a different discipline from billing. In billing, "money in our account" and "our revenue" are almost the same thing (minus refunds and processor fees). In a marketplace, "money in our account" is mostly other people's money in transit, and only a thin slice of it, the platform's cut, is actually revenue. Get sloppy about that distinction and you will eventually recognize seller money as your own revenue, or fail to keep enough of your own cash on hand to cover refunds and clawbacks, or lose track of whose money funds a chargeback when the seller has already spent theirs.

There's a name for what the platform is doing here that's worth sitting with: it's acting as a kind of financial intermediary for a transaction between two other parties. Depending on jurisdiction and structure, that role can carry real regulatory weight (money transmission, escrow like obligations), which is why later lessons in this guide spend real time on KYC/KYB, merchant of record questions, and liability mapping. For this lesson, the point is narrower: just see that the platform is now a router, not just a collector.

The buyer platform seller triangle.

The clean way to draw this is a triangle, not a line:

The platform sits in the middle of every dollar and every delivery, but owns neither the goods nor most of the money.

Notice what the triangle implies that a straight line never would:
The buyer's relationship is with the platform for payment, but with the seller for fulfillment. If the honey never ships, whose problem is it? The buyer will usually blame whoever they paid, the platform, even though the platform didn't make the honey.
The seller's relationship is with the platform for getting paid, but with the buyer for delivering. If the seller ships late, the platform still has to decide what to do with the buyer's money.
The platform's fee is the only piece of money in the whole triangle that is unambiguously the platform's own revenue. Everything else is passing through.

Compare that to one sided billing, where there's no such triangle, just a line between payer and payee, and the business is at one end of the line, not floating in the middle of it.

One sided billing has a payer and a payee; a marketplace has a payer, a router, and a payee, and the router takes a cut without ever owning the product.
Common misconception: "The platform just processes the payment, like any checkout, the money mechanics are basically the same as billing, just with an extra step at the end." This misses that the extra step isn't cosmetic. Owning the obligation to pass money to a seller you don't control, for a transaction you didn't perform, creates liability, timing, and trust problems that simply don't exist when you're billing your own customers for your own product. The rest of this guide is essentially an itemized list of what that "extra step" actually costs in engineering and process.

Two sided, not just "two customers".

It's tempting to think "two sided" just means "we have two kinds of users", buyers and sellers, the way a lot of software has multiple user roles. That's not what makes it two sided money. Plenty of products have buyer and seller roles without the platform ever touching the money (think of a classified ads site where payment happens off platform, in person or via a separate tool). That's two sided product, one sided (or zero sided) money, the platform never becomes a financial intermediary.

Two sided money specifically means the platform is in the payment path for both legs: it collects from the buyer and it is responsible for getting funds to the seller. That responsibility is what creates everything downstream, holds, payouts, KYC, disputes, reserves. If your product has buyers and sellers but money never flows through your accounts, you don't have this problem yet. You have it the moment you say "pay through us" to both sides.

What "taking a cut" actually means, structurally.

The platform's fee isn't just a line item, it's the thing that makes the platform's role coherent. Without a cut, there's no reason for the platform to exist as a business; it would just be a free pass through. The fee is compensation for doing the work of routing: running checkout, doing identity verification, handling disputes, providing trust and discovery. Later lessons cover how that fee gets carved out of the transaction (application fees, split payments), for now, just note that it's the platform's only clean revenue in an otherwise pass through system, and that fact shapes how you should think about your own ledgers from day one: seller payouts are a liability the platform owes, not an expense the platform incurred.

The workflow (copy this).

This isn't code yet, later lessons in the ladder cover the actual charge/hold/payout mechanics and the Connect shaped account models. This lesson's "workflow" is a way of thinking through any marketplace feature before you design it, so you don't accidentally design one sided billing into a two sided problem.
Name the three parties explicitly. For any money touching feature, write down: who is the buyer, who is the seller, and what does the platform actually do between them (route money, verify identity, hold funds, resolve disputes)? If you can't name a real seller distinct from the platform, you may not have a marketplace, you might just have billing with a fancy checkout.
Trace where the money is, not just where it went. At every point between "buyer pays" and "seller gets paid," ask: whose money is this right now, legally and practically? Is it sitting in an account the platform controls? Does the seller have any claim on it yet? This is the mental habit that later lessons formalize into the charge/hold/payout timeline.
Separate the platform's fee from everything else in your head (and eventually your ledger). Before writing any code, decide: what is the platform actually entitled to keep, and is that clearly distinguishable from money that's just passing through? If you can't answer that in a sentence, you don't yet understand your own business model well enough to build the money flow.
Ask who bears the loss if something goes wrong before the seller is verified or the money is delivered. You don't need the answer yet (KYC, reserves, and disputes are later rungs), but ask the question now: if the buyer never gets the honey, or the seller turns out to be fraudulent, who's out the money? If your instinctive answer is "the platform," that's normal for marketplaces and exactly why the rest of this guide exists.
Check whether your existing billing mental model is leaking in. If you (or your team) find yourselves saying things like "we'll just refund from our balance" or "sellers are just another kind of customer," stop and re draw the triangle. Those phrases are one sided billing habits that will produce real bugs and real liability in a two sided system.

Produce the artifact.

Draw your own buyer platform seller triangle for a marketplace idea, a real one you're building, or a hypothetical one (a freelance design marketplace, a local services booking app, a handmade goods site, whatever). By hand or in any tool, produce a diagram or short write up that answers:
Who is the buyer, who is the seller, and what does the platform provide that justifies its cut?
Draw the two money legs (buyer platform, platform seller) as separate arrows, labeled with what triggers each one.
Mark, in plain words, at what point the money in the platform's account stops being "the buyer's money" and starts being "money owed to the seller." (You don't need the precise mechanism yet, just your intuition. Compare it against Lesson 2's actual charge/hold/payout model once you get there.)
Write one sentence stating what the platform's fee is compensation for, in your specific case.

Keep this artifact, the later lessons in this guide (especially Lesson 3 on account models and Lesson 10 on the full liability map) will ask you to revisit and refine it.

Pitfalls.
Treating seller payouts as an expense line instead of a liability. In accounting terms, money owed to sellers that's sitting in the platform's bank account is a liability (you owe it out), not revenue and not a cost you incurred. Conflating the two leads to a platform that "spends" money it doesn't actually have a claim to, which becomes catastrophic the first time payout volume outpaces the platform's own cash reserves.
Assuming the platform's payment processor relationship maps directly onto seller payouts. The processor relationship (buyer platform) and the payout relationship (platform seller) are two different legs with different requirements, different regulatory shape, and often different providers or products. Building one and assuming the other "just falls out of it" is a common early design mistake, later lessons (especially Lesson 3) go into why Connect shaped models exist specifically to handle this second leg.
Forgetting that the buyer's trust is in the platform, not the seller, even when the platform didn't do anything wrong. When something goes sideways, bad product, no delivery, fraud, the buyer's recourse instinct points at whoever they paid. That's a product and support reality as much as a money flow reality, and it's a direct consequence of the triangle: the buyer transacted with the platform for payment even though they transacted with the seller for goods.
Building the "happy path" money flow and only later discovering the platform has taken on liability it never priced in. Because the platform is routing money it doesn't own, every failure mode on either side (buyer fraud, seller fraud, seller disappearing after being paid, disputes after payout) can land back on the platform's balance sheet. This lesson is where you should first notice that risk exists, Lesson 9 covers it in depth, but the earlier you see it, the fewer surprises later.
Confusing "two user roles" with "two sided money." As covered above, having buyer and seller accounts in your data model doesn't automatically mean the platform is a financial intermediary. Know which one you're building before you inherit the complexity of the other.

Terms used.
Marketplace (in the payments sense): A platform where a buyer pays for something a third party seller provides, with the platform routing the money (and usually taking a fee) rather than being the seller itself.
Platform: The business operating the marketplace, the router in the triangle. Not the buyer, not the seller.
Connected account / seller account: The seller's identity and payout destination within the platform's payment system (introduced properly in Lesson 3, mentioned here only so the term isn't a surprise later).
Platform fee / take rate: The portion of the buyer's payment the platform keeps for itself; the platform's actual revenue in an otherwise pass through transaction.
Pass through money: Money that moves through the platform's accounts on its way to the seller, which the platform holds temporarily but does not own economically.
Money transmission / intermediary liability: The general regulatory and business risk concept that arises when a company routes money between two other parties, rather than simply collecting money for itself. Named here as a pointer, not explained in depth, it resurfaces across this guide (KYC/KYB, account models, and the closing architecture lesson).
One sided billing: The simpler, single relationship model (customer pays business, business keeps it) that this guide's companion billing guide covers, and which this lesson explicitly contrasts against.

Going deeper.
If you've worked on or studied a subscription billing system before this guide, spend five minutes explicitly listing every assumption that system made about "the money in our account is our money." Two sided marketplaces violate nearly all of those assumptions, and seeing the specific list makes the rest of this guide land faster.
Look at a marketplace you use as a consumer (a rideshare app, a handmade goods site, a freelance platform, a food delivery app) and try to sketch its triangle from the outside: who's the buyer, who's the seller, what does the platform visibly do to earn its cut, and where do you think the money sits while your order is "in progress"? You won't have inside information, but the exercise of looking for the triangle in a product you already know is valuable.
Keep an eye out, across your own reading or research, for the difference between marketplaces that are pure fee takers (never really "owning" the transaction) versus marketplaces that act as merchant of record (effectively becoming the seller of record to the buyer, with the actual seller as their supplier). This distinction is central to Lesson 3 and worth having on your radar now, even without the detail.

Check yourself.
What structurally distinguishes a marketplace's money flow from one sided billing's money flow?
Why isn't having "buyer" and "seller" user roles in your product enough to call it two sided money?
In the buyer platform seller triangle, which piece of money is unambiguously the platform's own revenue, and why does that matter for how the platform should think about the rest of the money it holds?
Why does a buyer's sense of "who's responsible when something goes wrong" tend to land on the platform, even when the platform didn't provide the goods or service?
Name one concrete mistake a team might make if they mentally treat marketplace seller payouts the same way they'd treat a billing system's expenses.

Answers
One sided billing has two parties and one relationship (customer pays business, business keeps it), the business owns the money it collects. A marketplace has three parties and two money legs (buyer platform, platform seller); the platform routes money it doesn't fully own, keeping only a fee.
Buyer/seller roles describe the product, not the money. A platform can have both roles without ever touching payment (money moves off platform). It only becomes two sided money when the platform is actually in the payment path for both legs, collecting from the buyer and being responsible for paying the seller.
The platform's fee (its cut) is the only clean revenue in the flow, everything else is pass through money the platform holds but doesn't own economically. This matters because it means most of the balance in the platform's account is a liability (owed to sellers), not revenue, which should shape accounting, cash management, and how "our balance" gets talked about internally.
Because the buyer's payment relationship is with the platform, even though their fulfillment relationship is with the seller. When something breaks, buyers default to blaming whoever they paid, which puts reputational and often financial pressure on the platform regardless of fault.
Treating seller payouts as an "expense" rather than a liability the platform owes out, this can lead to spending or forecasting against money that isn't actually the platform's to spend, which becomes dangerous if payout obligations ever outpace the platform's own cash on hand.

TL;DR.
A marketplace's money flow is a triangle (buyer, platform, seller), not a line (customer, business), the platform routes money it doesn't own.
Two money legs exist: buyer platform (looks like normal billing) and platform seller (the leg that doesn't exist in one sided billing at all).
The platform's fee is its only unambiguous revenue; everything else passing through its accounts is a liability owed to sellers, not the platform's own money.
Having buyer and seller roles isn't the same as having two sided money, that only kicks in when the platform is actually in the payment path for both legs.
Buyers hold the platform responsible for outcomes even when the seller, not the platform, caused the problem, a direct product/support consequence of the triangle.
This triangle is the root cause of everything the rest of this guide covers: holds, account models, KYC, splits, escrow, payouts, disputes, and fraud all exist because the platform is a financial intermediary, not a merchant.
Before building any marketplace money feature: name the three parties, trace whose money is where at each step, and separate the platform's fee from the pass through balance in your own head first.


Part 6. Charge Hold Payout.

Charge, Hold, Payout.
The marketplace money flow isn't one event, it's three separable steps running on three different clocks.

Tier: 2/10 Flow Tracer Lesson handle:

Intuition.

In the billing guide, money moved in one direction on one clock: customer pays, you keep it. In a marketplace, money passes through the platform on its way to someone else, and that changes everything about timing.

Think about a food delivery app. The customer's card gets charged the moment they tap "order", that's instant, synchronous, done in a couple of seconds. But the restaurant doesn't get their cut the moment the charge clears. They get paid on some later schedule, maybe daily, maybe weekly, after the platform has had a chance to see whether the order actually went fine. If the customer disputes the charge, or the order gets refunded because the restaurant was closed, the platform needs to be able to unwind that money before it's irreversibly gone out the door.

That gap between "money came in" and "money went out" is not an accident or a processing delay you're stuck with. It's a deliberate design choice, and understanding why the gap exists, and what state the money is in while it sits there, is the whole lesson.

The mental model to build here: charge, hold, and payout are three separable steps, each with its own trigger, its own clock, and its own failure modes. A platform can charge a buyer in one second and payout a seller thirty days later, and every day in between the money is sitting in a defined, trackable state, not just "in limbo."

What's actually happening.

Three steps, three clocks.
Charge, the buyer's payment method is debited. This happens synchronously (or near synchronously) at the moment of purchase, exactly like the one sided billing case you already know. The buyer's bank clears the charge, funds move toward the platform's payment processor, and from the buyer's point of view the transaction is over.
Hold, the money sits somewhere before it's released to the seller. This is not a physical vault; it's a state on a ledger. The platform's payment processor (or the platform's own ledger, or both) tracks the money as belonging to a specific connected account, in a specific status, not yet eligible for payout. The hold period can be seconds, or it can be weeks, depending on the platform's risk posture and business needs.
Payout, the money actually moves out of the platform's control to the seller's bank account. This happens on a schedule (daily, weekly, on demand) and is a completely separate operation from the charge. Payouts are typically batched: many charges accumulate, and one payout transfers the net total.

Each of these steps can fail or be reversed independently. A charge can fail at authorization. A held balance can be seized to cover a refund before it's ever paid out. A payout itself can fail (bad bank details, closed account) and get returned to the platform. Because these are separable steps, the platform needs to track state transitions for money, not just log "a payment happened."
Common misconception: "The buyer's charge is the seller's payout, just routed through the platform." No, they are two distinct financial events, often on entirely different schedules, sometimes in different currencies, and separated by a hold period whose entire purpose is to let the platform intervene between them.

Why the hold exists at all.

Skipping the hold, charging the buyer and instantly paying the seller, is possible and some low risk, high trust flows do something close to it. But for most marketplaces, the hold exists because of a few real problems that only show up after the charge:
Chargebacks and disputes. A card network dispute can arrive days or weeks after the original charge. If the seller has already been paid and disappears, the platform is left holding the loss (this is explored fully in the Dispute Absorber lesson, for now, just know the risk exists and the hold is the platform's main defense against it).
Refunds and cancellations. Orders get canceled, items don't ship, services don't get delivered. A refund is trivial to process if the money hasn't left the platform yet; it's a clawback problem if it has.
Fraud review. Some charges look risky, new seller, unusual order size, mismatched signals, and warrant a manual or automated review window before funds are released.
Verification gates. A seller who hasn't completed identity verification yet (see the Identity Verifier lesson) may not be payout eligible at all, so their earnings sit in a held state regardless of dispute risk.

The hold period is the platform's buffer between "we have the buyer's money" and "we've committed it to the seller by paying out." Every day of hold is a day the platform can still act cheaply. Once payout happens, reversing the seller's side becomes a clawback, asking someone for money back, which is far harder than simply not sending it.

Gross vs. net.

A single order produces more than one number, and mixing them up is the single most common bookkeeping mistake in this domain.
Gross amount, what the buyer was charged. This is the number that shows up on the buyer's statement and in the platform's revenue adjacent reporting.
Fees, processing fees (the cost of running the card), the platform's own application fee or commission, and any other deductions (taxes withheld, referral fees, etc.).
Net amount, what actually lands in the seller's payout. Net = Gross − Fees − Refunds attributable to that order.

These numbers diverge for reasons beyond simple math: fees can be charged to different parties depending on the account model (covered in the Account Modeler lesson), refunds can happen after a payout already went out (creating a negative adjustment against a future payout), and currency conversion can introduce its own gross/net gap when buyer and seller currencies differ.

The practical consequence: a seller's payout is almost never simply "sum of charges I received." It's a net figure that has already absorbed fees and any refund activity, and a platform that reports gross numbers to sellers as if they were net (or vice versa) will generate support tickets and mistrust fast.

The three states of held money.

It helps to think of a seller's balance as living in one of a few buckets at any moment:
Pending / not yet available, the charge succeeded, but the hold period hasn't elapsed, or the funds haven't cleared from the processor's perspective yet.
Available, the hold has cleared and the funds are eligible to be included in the next payout.
Paid out, the funds have actually been transferred to the seller's bank account. This is the only bucket where the money has left the platform's control.

A refund or dispute after the money moves to "paid out" is what creates a clawback situation, the platform may need to debit the seller's future available balance, or, if there isn't enough future balance, chase the seller directly. This is exactly why the hold exists: every dollar still in "pending" or "available" is a dollar the platform can net a refund against for free; every dollar in "paid out" is a dollar it might have to ask for back.

A dollar is cheapest to refund while it's still Pending or Available, once it crosses into PaidOut, a refund becomes a clawback.

Tracing one order end to end.

Walk a single order through all three steps and both ledgers (platform and seller) to see how the clocks diverge:

The charge clock and the payout clock are independent, a successful charge today says nothing about when (or whether) the seller sees the money.

The workflow (copy this).

When you're mapping or designing the money flow for a marketplace feature, work through it in this order:
Identify the charge trigger. What buyer action causes money to be pulled? (Checkout, subscription renewal, usage based billing event.) Confirm it's synchronous from the buyer's perspective even if downstream processing isn't.
Define the hold state and its entry condition. The instant a charge succeeds, where does the money "live"? What status does it carry, and which system is the source of truth for that status, your own ledger, or the payment processor's?
Enumerate what can interrupt the hold. List every event that can pull money out of the hold before payout: refund, dispute, chargeback, seller verification failure, manual fraud hold. For each, note whether it's initiated by the buyer, the seller, the platform, or an external party (the card network).
Define the hold's exit condition (the release trigger). Is it purely time based ("clears after N days"), event based ("clears when order marked delivered"), or a combination? Name the actual trigger, don't leave it as "eventually."
Define the payout trigger and cadence. Is payout on a fixed schedule (daily/weekly), triggered per order, or on demand? This is a separate decision from the hold's release condition, funds can be "available" for days before a scheduled payout batch actually sweeps them out.
Compute gross vs. net at each checkpoint. For the amount shown to the buyer (gross), the amount tracked as the seller's available balance (net of fees), and the amount that leaves in the payout (net of fees and any interim refunds), write down which number is which. Never let "the amount" be ambiguous in a diagram or a ticket.
Draw the state diagram for money status, not just the happy path. Include the "money already paid out, now needs to be clawed back" branch even if you hope never to hit it, that branch is where real platforms get hurt.

Produce the artifact.

Take a marketplace scenario, your own product, or a placeholder like "a freelance marketplace where clients pay for completed gigs", and produce:
A timeline sketch (even in plain text) showing, for one order: the charge timestamp, the hold clears timestamp, and the payout timestamp, with the gross amount at charge and the net amount at payout labeled separately.
A one paragraph answer to: "What event releases this seller's held funds, and what event(s) could pull those funds back out of the hold before that release happens?"
A short table listing the states money can be in (pending, available, paid out, refunded, clawback) and, for each, whether a refund at that state is free (net against available balance) or costly (requires clawback / debiting a future payout).

This artifact is the thing you'd bring into a design review before writing any payout scheduling code, it forces you to name the triggers instead of hand waving "the money eventually gets to the seller."

Pitfalls.
Treating charge and payout as one event. The most common conceptual error. They have different triggers, different failure modes, and often different currencies. Design them as separate state machines that happen to be linked by an order ID.
Confusing "available" with "paid out." A seller facing balance screen that shows "available" funds is showing money that has cleared the hold but has not yet left the platform. Sellers (and support teams) routinely misread "available" as "already in my bank," which causes confusing support tickets when a payout is still days away.
Reporting gross where net is expected, or vice versa. If a seller's order confirmation shows the gross ($100) but their payout report shows net ($94) with no visible fee breakdown, every seller will assume something was stolen. Always show the bridge: gross becomes fees becomes net.
Assuming the hold period is fixed and simple. In real systems it's often a function of account risk, account age, industry, and jurisdiction, not a single constant. Don't hardcode "funds clear in 2 days" as a business rule without checking whether that's actually true for every seller type on the platform.
Forgetting that a payout itself can fail. A payout can bounce (closed bank account, failed KYC re check, sanctions match). That returned money re enters the hold, plan for that state transition too, not just the forward path.
Ignoring the clawback branch until it happens in production. Because refunds after payout are rare relative to normal refunds, teams often build only the "refund from available balance" path and discover the clawback path doesn't exist the first time a real dispute lands after a seller's already been paid.

Terms used.
Charge, the act of debiting a buyer's payment method for an order.
Hold, the period and ledger state during which funds have been charged but not yet paid out to the seller.
Payout, the transfer of funds from the platform's control to the seller's bank account.
Gross, the full amount charged to the buyer before any fees or deductions.
Net, the amount remaining after fees and refunds are deducted; what the seller actually receives.
Pending balance, funds that have been charged but have not yet cleared the hold period.
Available balance, funds that have cleared the hold and are eligible for the next payout.
Clawback, reclaiming funds already paid out to a seller, typically by debiting a future payout or contacting the seller directly.
Connected account, the seller side account within the platform's payment infrastructure that funds are routed to and paid out from (introduced fully in the Account Modeler lesson).

Going deeper.
The hold period you design here is the direct precursor to the escrow as pattern discussion in the Escrow Holder lesson, escrow is essentially a more formal, sometimes regulated version of "the hold," triggered by explicit events (delivery confirmation, milestone approval) rather than just time.
Payout scheduling and batching, how many orders get bundled into one payout, and how that batch reconciles back to individual orders, is covered in depth in the Payout Reconciler lesson.
The specific mechanics of who the fee burden and dispute liability fall on (platform vs. seller vs. buyer) depend heavily on the account model chosen, which is the subject of the very next lesson, Platform vs. Connected Accounts.
If you want to see this pattern in the wild without fabricating numbers yourself, read any major payment platform's own documentation on "available vs. pending balance" and "payout schedule" for their connected account or marketplace product, the concepts map directly onto what's taught here, and the platforms document their actual current hold/payout timing far better than any static guide can.

Check yourself.
Why can't a platform simply forward the buyer's charge straight to the seller's bank account in one atomic operation, in most real marketplace designs?
A seller sees "$500 available" in their dashboard. Has that money reached their bank account? What would you tell them if they ask when it will?
What is the difference between a refund issued while an order's funds are still "pending," and a refund issued after those funds have already been paid out?
Name two different events that could each independently trigger the release of a hold on a specific order's funds.
Why is it misleading to describe a seller's payout amount as "the sum of what buyers paid for their orders"?

Answers
Because the platform needs a buffer to handle disputes, refunds, cancellations, and fraud/verification checks that can only be discovered after the charge has already happened. Instant forwarding removes the platform's ability to intervene before money is irreversibly out the door.
No, "available" means the hold has cleared and the funds are eligible for the next payout, not that they've been transferred yet. Tell them the actual payout happens on the next scheduled payout run (or on demand trigger, if the platform supports that), and point them to the payout schedule.
A refund from "pending" (or "available") funds is a simple ledger adjustment, the money never left the platform, so it's just netted out. A refund after payout is a clawback: the platform has to reclaim money that already left its control, usually by debiting a future payout or contacting the seller directly, which is harder and can fail.
Any two of: elapsed hold period (time based), an order status event like delivery/completion confirmation, seller passing a required verification check, or a manual fraud review clearance.
Because the payout amount is net of processing fees, the platform's application fee/commission, and any refunds attributable to those orders, it's never simply the raw sum of buyer charges (gross).

TL;DR.
Charge, hold, and payout are three separable steps on three different clocks, not one event.
The hold exists specifically to give the platform a cheap window to handle refunds, disputes, fraud review, and verification gates before money is irreversibly sent to the seller.
Money sits in a trackable state (pending becomes available becomes paid out) between charge and payout, it's a ledger status, not a mystery gap.
Gross (what the buyer paid) and net (what the seller receives) are different numbers, separated by fees and any interim refunds, never conflate them in reporting.
Refunding from "pending" or "available" balance is cheap; reclaiming money already paid out is a clawback and is much harder.
A payout itself can fail and re enter the hold state, design for that reversal path, not just the forward one.
"Available" in a seller's dashboard does not mean "in my bank account", that distinction is a frequent source of seller confusion.


Part 7. Platform Vs Connected Accounts.

Platform vs Connected Accounts.
Every marketplace has to decide who legally sold the thing, and that decision drives who eats the liability and who eats the processing fee.

Tier: 3/10 Account Modeler Lesson handle:

Intuition.

Lesson 2 traced the money as it moved: charge, hold, payout, three clocks. This lesson asks a different question, whose money is it, legally, at each of those steps?

That's not a philosophical question. It's the question a card network, a tax authority, and a chargeback arbitrator all ask, and the answer changes who has to answer them. When a buyer disputes a charge, someone has to respond to the card network with evidence. When a seller sells $30,000 in a year, someone has to send them a tax form. When a transaction turns out to be fraud, someone eats the loss. "The platform" is not a legally precise answer to any of these, the precise answer is always one specific account, and in a two sided marketplace there are (at minimum) two kinds of account in play: the platform's own account, and a connected account representing each seller.

Think of it like a mall versus a department store. A department store buys inventory and resells it, one legal party, one set of books, customers write checks to one name. A mall doesn't sell anything; each shop is its own legal business, the mall just provides the building, the foot traffic, and (in this analogy) processes rent. A marketplace platform has to pick a spot on that spectrum for money, independent of whatever it looks like on the storefront. And it can pick different spots for different reasons: to minimize its own liability, to keep processing fees off its books, to make onboarding sellers fast, or to control the buyer experience tightly. Stripe Connect is the most widely used implementation of this spectrum, so this lesson uses its vocabulary, but the underlying shape (a platform account, one or more connected accounts, and a choice about who's the merchant of record) exists in some form with any processor that supports marketplace payments.

What's actually happening.

Start with the actor no other lesson has named yet: the merchant of record (MoR). The merchant of record is the legal entity that is considered the seller for a transaction, the one whose name appears (or should appear) on the buyer's statement, the one responsible for sales tax collection and remittance in many jurisdictions, the one who owns the customer relationship for refund and chargeback purposes, and the one whose business rules (return policy, terms of service) govern the sale. It is a legal and financial designation, not a UI decision, you don't become merchant of record by putting your logo on the checkout page.

In a one sided billing system (the earlier guide's territory), there's only ever one candidate: the business itself is obviously the merchant of record for its own subscriptions. In a marketplace, the question becomes real, because there are two candidates: the platform, or the seller. Whoever the processor considers the merchant of record is the party whose KYC/underwriting gates the whole transaction, whose name goes on the buyer's card statement, and who is first in line when a dispute lands.

Connect shaped account models give you a small number of ways to answer that question, each trading control for liability differently:
Platform is the merchant of record. The platform's own account (sometimes called the "platform account" in Connect terminology) processes every charge. Connected accounts exist purely to receive payouts, they don't process charges themselves. This is sometimes implemented with what Connect calls "Standard" or "Express" style connected accounts feeding into charges the platform initiates on its own account (a "direct charge" or a "destination charge," depending on who initiates and how the money routes). The platform carries chargeback liability, controls the checkout UX end to end, and usually pays the base processing fee, but can pass some or all of it back to the seller as an application fee. Etsy and most gig economy service marketplaces work close to this shape.
The connected account is the merchant of record. The charge is created on the connected account (a "direct charge" in Connect vocabulary, initiated with the seller's account as the charge owner). The seller's name is what the buyer's bank statement shows, the seller's account absorbs the dispute first, and processing fees land on the seller's account by default. The platform's role narrows to taking an application fee and providing the marketplace software, closer to a payment facilitator than a seller. Larger, more independent sellers (think a platform hosting established small businesses with their own brand identity) often sit here, because they want their own name on statements and are equipped to handle their own disputes.
Everything in between, which is most of real world marketplace design: destination charges where the platform initiates the charge but the funds and much of the dispute obligation route to the connected account; on behalf of parameters that shift which account's statement descriptor, MCC (merchant category code), or regional presence governs the transaction even though the platform initiated it. These hybrid shapes exist because "who's the merchant of record" and "who initiated the API call" and "whose statement descriptor shows" and "who's liable for the dispute" are actually four separate knobs, and Connect shaped systems let you turn them somewhat independently, though not fully independently; some combinations aren't offered because they'd create liability nobody agreed to hold.

The reason this matters beyond taxonomy: liability and fee burden don't automatically follow the money, they follow the model you picked. Two marketplaces can move identical dollars through identical UIs and have completely different companies holding the chargeback risk, because one used a platform as MoR shape and the other used a connected account as MoR shape.
Common misconception: "The platform takes a cut, so the platform must be the seller." Taking an application fee and being the merchant of record are independent facts. A platform can take a 15% cut while the seller is the legal merchant of record, statement descriptor, and chargeback respondent, application fees are about splitting money, not about who the law considers the seller. Conversely a platform can be the merchant of record on every sale and still pass 100% of the processing fee to the seller as a separate line item. Don't infer liability from fee flow, and don't infer fee flow from liability.

Two more concrete stakes attached to this choice:

Chargeback liability. When a card network chargeback lands, it lands on the merchant of record's account, full stop, that's who the card network has a relationship with. If the platform is MoR, the platform's dispute response team (or the platform's funds, via negative balance, see Lesson 8) absorbs it, even if the underlying product complaint is 100% about a specific seller's item. If the connected account is MoR, that seller's account eats the negative balance directly, and the platform may not even see it unless it's watching for connected account health. This is why Lesson 8 (Dispute Absorber) inherits directly from the model chosen here, the account model choice made in this lesson is what determines who Lesson 8's clawback problem happens to.

Processing fee burden. Card networks and processors charge a percentage plus fixed fee per transaction (an interchange plus or blended rate depending on processor, treat the actual number as configuration, not a fact to memorize, since it varies by processor, region, and negotiated volume). That fee has to be paid by someone's account. If the platform is MoR, it's paid out of the platform's proceeds by default, and the platform decides whether to absorb it or pass it through via an application fee (Lesson 5). If the connected account is MoR, the fee is typically deducted from the connected account's proceeds by default, and the platform decides whether to subsidize it. "Who pays the processing fee" and "who takes the application fee" are two different transfers that happen to net against the same seller payout, worth keeping distinct in your mental model even though they show up on the same reconciliation line (Lesson 7 owns untangling that line item by item).

One takeaway: the MoR decision, made once per charge model, is what routes statement descriptor, chargeback liability, and default fee burden, everything downstream just follows it.

The workflow (copy this).

A repeatable way to reason about (or design) an account model:
Name the merchant of record for this transaction. Ask: whose business name does the buyer expect on their statement? Whose refund policy governs? If you can't answer crisply, that's a design gap, not a technical one, go back to product/legal before touching the API.
Check who initiates the charge and who it's created on. These can differ (platform initiated charge routed to a connected account, vs. connected account initiated charge). Map this explicitly; don't assume "the platform's checkout page" implies "the platform's account."
Trace where the processing fee lands by default, and decide if you're leaving it there or passing it through via an application fee (Lesson 5 territory, but decide the direction now).
Trace where a chargeback would land, and confirm that account is prepared to absorb it, meaning it has funds available (Lesson 6's balance model) and, if it's a connected account, that you've onboarded it with adequate KYC (Lesson 4) to be a legitimate dispute respondent.
Confirm the statement descriptor and MCC match the MoR you named in step 1. A mismatch (buyer sees "PLATFORM INC" on their card but bought from "Jane's Pottery") is a leading cause of "I don't recognize this charge" disputes, a self inflicted fraud signal.
Write down the model as a one sentence liability map: "X is MoR; Y pays processing fees by default; Z absorbs chargebacks first." If that sentence has more than one plausible reading, the model isn't finished.

Produce the artifact.

Produce a one page liability map for a marketplace of your choosing (real or hypothetical, an events ticketing marketplace, a freelance services platform, a handmade goods marketplace). It should contain:
A one sentence statement of the account model chosen (platform as MoR, connected account as MoR, or named hybrid) and why, one line tied to a real constraint (e.g., "sellers are unverified individuals with no business history, so platform as MoR keeps the card networks dealing with one known entity").
A small table with three rows, Statement descriptor, Processing fee (default payer), Chargeback (first responder), and one column per party (Platform, Connected Account), with an X marking who owns each row.
One paragraph naming the single biggest liability the platform is accepting under this model, and one paragraph naming what it would take to move that liability to the seller instead (or vice versa), i.e., what changes if you flipped the model.

This artifact is the thing you'd actually hand to a payments engineer or a finance lead before building anything, it forces the "who's the seller, legally" question to get answered in one sentence instead of getting silently decided by whichever API call happened to be easiest to wire up.

Pitfalls.
Assuming the account model is a checkout page decision. It's a legal and financial decision that happens to be implemented via API calls. Teams sometimes pick a charge creation pattern because it was the first one in the docs, without anyone deciding who the merchant of record should be, and then discover the answer during their first chargeback.
Conflating "takes a cut" with "is the seller." Covered above as the common misconception, but it recurs constantly in casual conversation between engineers and product managers, worth explicitly correcting whenever a teammate says "well we're basically the seller because we take a fee."
Forgetting that the model can (and often should) differ by seller tier. A marketplace might run brand new, unverified individual sellers under a platform as MoR shape (tighter control, platform absorbs early risk) and graduate established, high volume sellers to a connected account as MoR shape once they've built trust and verification history. Treating the account model as a single global switch instead of a per seller tier decision is a common under design.
Letting the statement descriptor drift from the MoR. If the connected account is MoR but the statement descriptor still says the platform's name (or vice versa), you've manufactured "unrecognized charge" disputes out of nothing. This is a config detail that's easy to leave on a default and expensive to leave wrong.
Assuming processing fee burden is fixed by the account model. It's not, the model sets a default, but application fees (Lesson 5) can move the actual economic burden anywhere regardless of who's nominally paying it first. Don't stop analysis at "who's charged by the processor"; follow it through to "who ends up net worse off."

Terms used.
Merchant of record (MoR): The legal entity considered the seller for a transaction, governs statement descriptor, tax responsibility in many jurisdictions, and typically who fields chargebacks.
Platform account: The marketplace operator's own account with the processor; in Connect shaped systems, the account the marketplace itself controls (as distinct from any connected account).
Connected account: An account representing a seller (or other payee) linked to the platform's processor relationship, used to receive funds and, depending on the model, to be the party a charge is created on or attributed to.
Direct charge: A charge created on a connected account directly, making that connected account the merchant of record for the transaction.
Destination charge: A charge initiated on the platform's account but with funds (and often much of the risk posture) routed to a connected account as the destination.
On behalf of: A parameter/pattern that lets certain attributes of a charge (such as statement descriptor or regional processing presence) follow a connected account even when the platform initiated the charge.
Application fee: The platform's cut of a transaction, taken as a separate line item from the seller's proceeds, covered in depth in Lesson 5.
Statement descriptor: The text that appears on a buyer's card/bank statement identifying the charge; should match the buyer's expectation of who they paid.
MCC (merchant category code): A classification code assigned to a merchant account that affects card network treatment (fees, risk category); relevant because it typically follows the MoR, not the initiator.
Chargeback: A forced reversal of a charge, initiated by the buyer's bank at the buyer's request, landing on the merchant of record's account first (detailed in Lesson 8).

Going deeper.
The account model choice is the load bearing decision that Lesson 4 (KYC/KYB) gates, you can't onboard a connected account into a "connected account is MoR" model without collecting enough identity information to make that account a legitimate legal respondent to card networks and tax authorities. The depth of KYC required is partly a function of which model you picked here.
Lesson 5 (Split Router) assumes you've already decided the account model in this lesson, and focuses purely on how the money gets divided once a charge exists, it does not re litigate who's MoR.
Lesson 8 (Dispute Absorber) is where the chargeback liability consequence of this lesson's choice gets worked through in full, including what happens when a connected account doesn't have funds to cover a chargeback it's liable for.
If you want to look at a real system's documentation on this spectrum, search for "charge types" or "Connect account types" in a major processor's marketplace/platform documentation, treat any specific fee percentages, dollar thresholds, or product names you find there as current to that processor and date, not universal facts to memorize.

Check yourself.

Questions
A platform takes a 20% application fee on every sale, but the buyer's card statement shows the seller's business name, and the seller's account is the first to receive a chargeback notification. Who is the merchant of record?
Why can't you infer who pays the processing fee just by knowing who the merchant of record is?
Name two things (other than the application fee) that should logically follow whichever account is designated merchant of record, and explain why a mismatch causes problems.
A marketplace onboards both brand new hobbyist sellers and established small businesses. Give one reason it might use a different account model for each tier rather than one global model.
What's wrong with reasoning "the platform built the checkout page and processes the API call, so the platform must be the merchant of record"?

Answers
The seller's connected account, the statement descriptor and first responder to chargeback both point to the seller, regardless of the application fee the platform takes. Taking a cut doesn't make you MoR.
Because the account model sets a default payer for the processing fee, but the platform can redirect who ultimately bears that cost via the application fee (or by absorbing it), independent of who the processor bills first. MoR and fee burden in practice are separate knobs.
Statement descriptor and MCC (merchant category code) should follow the merchant of record. A mismatch, e.g., buyer sees the platform's name but bought from a seller, manufactures "I don't recognize this charge" disputes, since the buyer can't match the statement text to their purchase.
New, unverified sellers carry more identity/fraud risk than the platform wants to expose directly to card networks, so keeping the platform as MoR (tighter control, platform absorbs early risk) makes sense until the seller has enough history to graduate to being MoR themselves under a connected account model.
Because who initiates the API call and who is legally the merchant of record are independent facts. The platform can create a charge (initiate the API call) that is nonetheless attributed to a connected account as the merchant of record, via a direct charge or destination charge with on behalf of pattern. UI ownership and legal seller status are not the same thing.

TL;DR.


Part 8. Kyc Kyb Identity.

KYC, KYB and Identity Verification.
A platform cannot legally or safely pay money to a seller it can't identify, verification is the gate that stands between "connected account created" and "payout allowed."

Tier: 4/10 Identity Verifier Lesson handle:

Intuition.

Picture a marketplace at 2am, three days after launch. A buyer just paid $400 for a used guitar. The seller who listed it typed a name, an email, and a bank routing number into a form. Nothing else. Should the platform release that $400 to the bank account right now?

Every instinct says no, and the instinct is correct, but it's worth being precise about why. It isn't only "what if the seller is a scammer", although that's part of it. It's that the platform, by routing this money, has stepped into a role that regulators, banks, and card networks all treat as sensitive: it is moving funds on behalf of someone it doesn't actually know. Financial institutions are required to know who they're moving money for and where that money is going. A marketplace platform built on Connect shaped infrastructure inherits a slice of that obligation the moment it lets a seller receive payouts, even though the platform itself usually isn't the regulated financial institution, the payments provider underneath it is.

This is the shift the previous lesson (Account Modeler) set up: connected accounts exist as a legal and financial identity distinct from the platform's own account. But creating a connected account object in an API is trivial, a POST request with a country code. The account existing in your database is not the same as the account being allowed to receive money. Between those two states sits identity verification: proving the human or business behind the account is who they claim to be, isn't on a sanctions list, and can be held accountable if something goes wrong.

The mental model for this whole lesson: verification is a gate, not a form. The form is just how data gets collected. The gate is a live status, verified or not, for specific capabilities, that the payments infrastructure checks before it lets a single dollar move outbound. Your job as the platform is less "build a KYC form" and more "understand what the gate requires, and get out of the way of it as much as possible."

What's actually happening.

Two different questions: KYC and KYB.

"Know Your Customer" (KYC) applies when the connected account is an individual person, a freelancer, a solo seller, a driver. The payments provider needs to confirm a real person exists behind the account: legal name, date of birth, address, and a government issued ID number (or an actual ID document, depending on risk level and jurisdiction).

"Know Your Business" (KYB) applies when the connected account is a registered business entity, an LLC, a corporation, a partnership. This is a heavier lift conceptually, because a business isn't a single verifiable human, it's a legal fiction with humans behind it. KYB typically needs to establish: the business is legally registered (tax ID / registration number), what it actually does, and, critically, who the beneficial owners are. A beneficial owner is a real person who owns or controls a meaningful share of the business (commonly a threshold like 25%+ ownership, though exact thresholds are jurisdiction and provider defined and you should not hardcode a number in your product logic without checking current requirements). Regulators care about beneficial ownership because it's how shell companies and money laundering get uncovered, you can't hide behind "the LLC did it" if the LLC's real owners are on file.

A single marketplace usually needs to support both shapes, because sellers show up as both individuals and registered businesses, sometimes switching from one to the other as they grow (a hobbyist seller incorporates once volume picks up).
Common misconception: "KYC/KYB is a one time signup step, like email verification." It isn't. Verification is a standing state that can be re triggered, a large volume spike, a change in payout country, an expired ID, or a regulatory rule change can all cause the payments provider to demand new information from an already verified account before it will keep paying out. Treat verification as something you monitor continuously, not something you check off once.

Requirements are conditional, not fixed.

Here's the part that surprises people building their first Connect shaped integration: there is no single fixed checklist of "the fields we need." What's required depends on:
The account's country. A US individual seller and a German individual seller are asked for different documents, because the underlying regulatory regime (and the payments provider's read of it) differs by jurisdiction.
The account's business type. Individual vs. sole proprietor vs. company vs. non profit each carry different required fields.
What the account is trying to do. This is the capabilities concept, an account might request the ability to receive card payments, hold a balance, or receive payouts to a bank account, and each capability can carry its own verification requirement. An account might be fully able to receive charges but still blocked from payouts specifically, because payout is the higher risk capability (it's money actually leaving the regulated system into the outside world).
Volume and risk signals. An account processing $200/month and one suddenly processing $50,000/month may face different scrutiny even with identical business types, because risk scales with exposure.

This is why you should think of requirements as something the payments provider tells you, dynamically, per account, not something you can bake into a static onboarding form and forget. A well built integration treats "what does this account still need" as a value to fetch and react to, not a constant.

Capabilities and requirements as the payout gate.

The concrete mechanic: a connected account has one or more capabilities (e.g., the ability to receive transfers, the ability to be charged directly). Each capability has a status, something like inactive, pending, or active, and each capability that isn't active yet has an associated set of requirements: specific pieces of information still missing. Some requirements are currently due (needed now, often before the account can transact at all, or before a deadline), and some are eventually due (needed before some future threshold, like a volume cap, is crossed).

The payout capability specifically is the one that matters most for this lesson's promise: you cannot pay out to an account until its payout relevant capability is active, which means until its requirements are satisfied. This is the literal mechanism behind "you can't pay an unverified seller", it isn't a policy the platform enforces by choice, it's a hard gate enforced by the infrastructure underneath, because the infrastructure is the one carrying the regulatory obligation.

A connected account cycles between "verified" and "needs more" for its whole lifetime, payout access is only ever a snapshot of that cycle, never a permanent unlock.

Hosted onboarding: keeping the data off your servers.

The naive design is to build your own form: collect the seller's legal name, SSN or tax ID, date of birth, address, and bank account number, and submit that to the payments API yourself. This is legal and supported in many cases, but it comes with a heavy cost the ladder up to now hasn't required you to think about: you are now handling sensitive personal and financial identity data, which pulls your own servers into a much larger compliance surface, secure storage, breach liability, retention rules, and (for anything card data adjacent) PCI scope, which is its own topic later in this ladder.

The alternative, and the default recommendation from every Connect shaped provider, is hosted onboarding: the platform redirects the seller to a page hosted by the payments provider (or embeds a provider hosted component), the seller fills in their own identity information directly into the provider's systems, and the platform never touches the raw values. The platform gets back an account ID and a stream of status/requirement updates, never the SSN, never the ID scan.

This is the identity verification equivalent of a hosted checkout page for buyers: instead of building the trust critical, liability heavy surface yourself, you redirect to infrastructure that specializes in it and only handle the result.

The seller's sensitive identity data flows to the provider directly, the platform only ever sees status updates, never the raw values.

Two things fall out of this pattern that are worth naming explicitly:
The platform's job shifts from "collect and validate identity data" to "orchestrate and react to status." You create the account, generate onboarding links, and listen for webhook events telling you the account's capability/requirement state changed. Your UI work is showing the seller "here's what's still missing" and re generating a fresh onboarding link when they need to add more, not building form validation for tax ID formats across 40 countries.
Re verification and expiring links are normal, not edge cases. Onboarding links are typically short lived and single use for security reasons. Requirements can reappear (a document expires, a regulatory refresh happens, a volume threshold is crossed). Build the "requirements changed, seller needs to go back through onboarding" path as a first class flow, not a rare exception handler.

Why this gate exists (the honest version).

It's worth being blunt about the two reasons this exists, because conflating them leads to bad product decisions:
Regulatory reason: the payments provider, and by extension anyone routing money through it, operates under anti money laundering (AML) and counter terrorist financing obligations in the jurisdictions it serves. Knowing who receives funds is a legal requirement on the provider, not a nice to have.
Risk reason, independent of regulation: even if there were zero regulatory requirement, paying out to an unverified party is just bad risk management. An unverified seller who takes a buyer's money and vanishes leaves the platform holding the reputational and often financial fallout (this connects directly to the fraud/reserves lesson later in this ladder).

Both reasons point the same direction, verify before you pay, but only the first one is a hard legal gate enforced by infrastructure. The second is a judgment call the platform can tune (e.g., choosing to hold payouts longer, or requiring verification earlier in the seller lifecycle than the legal minimum requires) if its risk tolerance calls for it.

The workflow (copy this).

A concrete sequence for adding identity verification to a Connect shaped marketplace:
Decide account types you support. Individuals only, businesses only, or both. This determines whether you need to handle both KYC and KYB flows.
At seller signup, create the connected account object via API, specifying country and (if known) business type. Do not attempt to collect identity fields yourself at this stage, just create the shell account.
Immediately check the account's capability/requirement state. It will come back with payout related capabilities inactive and a list of currently due requirements.
Generate a hosted onboarding link and redirect the seller. Let the provider's hosted flow collect legal name, ID, address, bank details, and (for businesses) beneficial ownership info.
Register a webhook handler for account update events. This is your source of truth for "did this account's status change", don't poll, and don't assume onboarding completion means verification passed; those are separate events.
Store only the status, not the underlying data. Persist capability states and a boolean ish "is this seller payout eligible" flag in your own database for fast UI checks. Do not persist SSNs, ID images, or raw bank account numbers on your own systems if the hosted flow kept them off your servers, reintroducing them defeats the purpose.
Gate every payout triggering action on current capability status, not on a cached "verified" flag from account creation time. Re check (or trust a fresh webhook driven status) at the moment of payout, since status can regress.
Build a "requirements outstanding" UI state for sellers. When webhooks report new or still pending requirements, show the seller exactly what's missing and link them back into a fresh hosted onboarding session, don't leave them in a silent "still pending" limbo.
Handle re verification triggers as a normal lifecycle event, not a bug: volume spikes, country changes, and document expiry can all move a previously active capability back to inactive.

Produce the artifact.

Write a one page Verification Gate Map for a hypothetical marketplace of your choosing (e.g., a freelance services marketplace, a handmade goods marketplace, a local services marketplace). Include:
Account types you'll support, individual sellers, business sellers, or both, and one sentence on why.
A capability table: for each capability your sellers need (e.g., "receive transfers," "hold balance," "receive card payments"), note whether it's required for your marketplace and roughly when in the seller lifecycle it needs to become active (at signup? before first sale? before first payout?).
A sequence sketch (reuse the shape of the sequence diagram above) showing where hosted onboarding sits relative to your own signup flow, specifically, what your platform's database stores immediately after onboarding versus what only the provider holds.
Three re verification triggers you'd expect for your specific marketplace, and for each, one sentence on what the seller facing UI should say when it happens.

This isn't a coding exercise, it's a design artifact that forces you to separate "what my platform touches" from "what the payments provider touches," which is the core discipline this lesson is teaching.

Pitfalls.
Building your own identity collection form "to keep it simple." It looks simpler upfront and is dramatically more complex downstream, you inherit secure storage, retention, and compliance burdens that hosted onboarding exists specifically to avoid. Default to hosted flows unless you have a specific, well understood reason not to.
Treating "onboarding complete" as "verified." The seller finishing the hosted form and the payments provider actually approving the identity checks are two different moments, often separated by an asynchronous review window. Gate payouts on capability status, not on form completion.
Caching a "verified" flag once and never re checking it. Verification can regress. An account that was payout eligible last month can lose that status due to an expired document or a new regulatory requirement. Read status fresh (via webhook driven updates), don't treat it as a permanent unlock.
Assuming KYC and KYB need the same fields. Business accounts need beneficial ownership data individuals never provide, and individual accounts need personal ID data a business entity doesn't have. Building one generic "identity form" for both leads to a broken experience for whichever type you didn't design for.
Assuming requirements are the same across every country. Hardcoding a US shaped requirement list (SSN, US bank routing/account number) breaks the moment you onboard a seller from another jurisdiction. Let the provider's dynamic requirements response drive your UI instead of hardcoding fields.
Leaving sellers in silent limbo when requirements reappear. If a webhook reports new outstanding requirements and your platform doesn't surface that to the seller with a clear next step, you get a seller who can't understand why their payouts stopped and a support ticket that's expensive to unwind.
Confusing "capable of being charged" with "capable of being paid out." These are often separate capabilities with separate, independently gated requirements. An account can legitimately be able to receive orders (charge capability active) while still blocked from being paid (payout capability inactive), that gap is exactly where the "hold" step from the Flow Tracer lesson often has to widen.

Terms used.
KYC (Know Your Customer): identity verification process for individual persons, confirming a real, specific human exists behind an account.
KYB (Know Your Business): identity verification process for registered business entities, confirming legal registration and identifying beneficial owners.
Beneficial owner: a real person who owns or controls a significant share of a business account, and who must be identified as part of KYB.
Capability: a specific power a connected account can be granted (e.g., receiving transfers, receiving card charges), each with its own active/inactive status.
Requirement: a specific piece of missing information or documentation blocking a capability from becoming active; may be currently due or eventually due.
Hosted onboarding: an identity collection flow hosted by the payments provider itself, so sensitive personal/financial data never touches the platform's own servers.
AML (Anti Money Laundering): the category of regulation that motivates identity verification before money is allowed to move to a new party.
Payout gate: the informal term this lesson uses for the mechanism by which an inactive payout capability blocks any transfer of funds to a connected account, regardless of the platform's own intentions.

Going deeper.
Read your chosen payments provider's current documentation on account capabilities and requirements directly before implementing anything, the specific field names, thresholds, and country by country requirement sets change over time and are exactly the kind of detail this lesson deliberately keeps qualitative rather than fabricating specifics.
Look at how your provider represents "eventually due" vs "currently due" requirements, and think through what UI treatment each deserves, a seller shouldn't be alarmed by a requirement that only matters once they hit a future volume threshold.
Consider reading up on the general shape of AML/KYC regulation (e.g., how "beneficial ownership" thresholds are typically defined) at a conceptual level, understanding that exact thresholds are jurisdiction specific and something to verify against current sources rather than memorize.
The next lesson (Split Router) assumes every connected account you're routing money to is already past this gate, worth sitting with how much of the "split payment" logic silently depends on identity verification having already happened.

Check yourself.

Answers
Why can't a platform simply pay out to a connected account the moment it's created in the API?
Because creating the account object is just a database level shell, the payout capability starts inactive with outstanding requirements, and the underlying payments infrastructure won't move funds to an account until identity verification satisfies those requirements. This is a hard technical/regulatory gate, not a platform policy choice.
What's the core difference between KYC and KYB, and why does a marketplace often need both?
KYC verifies an individual person's identity; KYB verifies a registered business's legal existence and identifies its beneficial owners. A marketplace needs both because sellers show up as both individuals and businesses, sometimes switching from one to the other over time.
Why is hosted onboarding the recommended default over building your own identity collection form?
Hosted onboarding keeps sensitive identity and financial data (SSNs, ID documents, bank details) off the platform's own servers, avoiding the compliance, secure storage, and liability burden of handling that data directly, the platform only receives status updates, not raw values.
A seller was verified and receiving payouts fine for six months, then payouts suddenly stopped. What's likely happening, and what's the wrong way to have built the system such that this surprises you?
A re verification trigger likely fired, an expired document, a volume spike, a country/entity change, or a regulatory update, moving a capability back to inactive with new requirements. It's a surprise only if the platform cached a one time "verified" flag instead of treating verification status as a continuously monitored, webhook driven state.
What's the difference between a capability being "inactive" and having "requirements," and why does the distinction matter for UI design?
A capability's status (active/inactive) tells you whether an account can currently do something (like receive payouts); its requirements tell you what specific thing is blocking it. UI needs both, a status to gate the action, and requirement details to tell the seller exactly what to go fix.

TL;DR.
Creating a connected account is not the same as that account being allowed to receive money, a payout gate, enforced by the underlying payments infrastructure, sits between the two.
KYC verifies individuals; KYB verifies businesses and their beneficial owners. Marketplaces with mixed seller types need both.
Verification requirements are dynamic, not fixed, they vary by country, business type, requested capability, and risk/volume signals, and can change over an account's lifetime.
Capabilities (e.g., receive transfers, receive charges) each carry their own active/inactive status and their own outstanding requirements, an account can be able to receive orders while still blocked from being paid.
Hosted onboarding lets the payments provider collect sensitive identity data directly from the seller, keeping the platform out of that compliance surface, the platform only ever sees status, not raw values.
Gate payout triggering logic on live capability status, not a cached "verified" flag from signup time, verification can regress.
Build "requirements outstanding" and "re verification needed" as first class, expected UI states, not rare exceptions.
This gate exists for two overlapping but distinct reasons: legal AML obligation on the payments provider, and independent risk management for the platform, both point the same direction, but only one is a hard rule.


Part 9. Split Payments And Fees.

Split Payments and Application Fees.
One buyer charge, cut into pieces before it ever becomes two payouts.

Tier: 5/10 Split Router Lesson handle:

Intuition.

Picture a single credit card swipe for $100 at a farmers market app. The buyer sees one charge, one line on their statement, one moment of "did this work." But behind that one swipe, the money has to become at least two things: the seller's share (what they're owed for the tomatoes) and the platform's cut (what you charge for running the market). If there are three sellers in the cart, tomatoes from one stall, bread from another, honey from a third, that one charge has to become four pieces: three seller shares and one platform fee, and they might not even be the same shape (percentage cuts, flat fees, tiered fees).

This is the "split" in split payments: an amount that enters your system as one atomic buyer facing event and exits as several ledger facing events, each attributed to a different party, each subject to a different accounting treatment (revenue for you, payable for them), and each potentially released on a different schedule.

The mental model worth holding onto: splitting is not a payment action, it's an attribution action. The card network processed one charge. Nothing physically divides that money at the network level. What splits is the bookkeeping, who the money belongs to inside your ledger, before your payout process later moves it out the door in Connect shaped separate transfers.
Common misconception: People assume "split payment" means the card network sends money to two different bank accounts in one transaction. It doesn't. The processor settles one amount to the platform's balance (or lets it flow to a connected account directly, depending on charge type, see Lesson 3). The split is your ledger deciding how much of that balance belongs to whom. The multi destination transfer part is a separate, later step.

What's actually happening.

Let's build up the pieces in order, because "split payment" is really three sub decisions stacked together.

1. What's the seller's share, and what's the fee?

The simplest split is a flat percentage: platform keeps 10%, seller gets 90%. But real marketplaces often have fee logic that varies by seller tier, category, promotion, or payment method (a debit card only checkout might carry lower processing cost than a credit card, and some platforms pass that difference through). The point for this lesson isn't which fee model you pick, it's that the fee is computed once, at the moment the charge is captured or the order is finalized, and that computed number becomes a durable fact attached to that charge, not something recalculated later. If you recompute the fee % after the seller's tier changes, old orders should NOT silently reprice, that breaks reconciliation (Lesson 7) and looks like theft from the seller's point of view.

2. What is the "application fee"?

In Connect shaped systems, the platform's cut has a name: the application fee (sometimes called a platform fee). It's the amount the platform is permitted to keep from a charge that otherwise belongs to a connected account. Conceptually it's the mirror image of the seller's share, application fee + seller share (+ any processing fee handling) = the buyer's charge. Because the seller is a distinct legal/financial party (their own connected account, their own KYC, Lesson 4), the application fee has to be tracked as a separate object in your system, not just "the leftover after we pay the seller." That's because disputes, refunds, and partial cancellations all need to know "how much of this was ours to begin with" independent of what happens to the seller's part later (Lesson 8).

3. What's a transfer, and why is it distinct from the charge?

A transfer is the mechanism that moves the seller's share of money from the platform's balance to the connected account's balance. Depending on the charge model (Lesson 3), this can happen automatically as part of charge creation (destination charges with transfer data) or as an explicit, separate action your backend triggers after the fact (separate charges and transfers). Either way, conceptually: charge is buyer to platform balance; transfer is platform balance to seller balance. They are two different money movements, they can fail independently, and they can be reversed independently. A failed transfer doesn't undo a charge; a refunded charge should trigger you to reverse a transfer (or decide not to, if the seller already did the work, a business decision, not a technical one).

4. What happens with a multi seller cart?

This is where splitting stops being "one buyer charge, two destinations" and becomes "one buyer charge, N+1 destinations" (N sellers plus the platform). Two broad shapes exist:
One charge, N transfers. The buyer pays once. The platform receives the full amount into its balance, then fires off N separate transfers, one per seller, each carrying that seller's share minus their piece of the application fee. This is the common pattern because it matches "one cart, one payment method swipe" UX.
N charges, N transfers (or N destination charges). Less common for a single checkout UX, but some systems split the charge itself per seller, effectively running the checkout as N mini orders that happen to be presented together. This trades UX simplicity for cleaner per seller accounting (each seller's dispute/refund story is isolated to its own charge from the start).

Whichever shape you pick, the multi seller cart forces you to confront: what if one seller's transfer fails (bad account, over their negative balance limit) while the others succeed? The charge already happened, you can't "partially un charge" the buyer for just that seller's portion without a real refund action. This is why transfer failures need their own retry/alerting path independent of the original charge succeeding.

The workflow (copy this).

A general split payment sequence, independent of specific charge model plumbing:

One charge becomes recorded splits, then independent transfers that can each succeed or fail on their own.

Concretely, the steps:
Compute the split at order finalization, not at payout time. Persist seller share and application fee per line item (or per seller, if items roll up) as immutable facts tied to that order.
Capture the charge for the full cart total. At this point money is the platform's to hold, not anyone's to spend yet (see Lesson 2 on hold and Lesson 6 on escrow).
Create one transfer per seller for their computed share. Tag each transfer with the order ID and seller ID so it's traceable back (this tagging is what makes Lesson 7's reconciliation possible at all).
Let the platform's remaining balance be the application fee, recognized as revenue. Nothing needs to "transfer" this, the platform's fee stays in the platform's own account by construction (it's what's left after seller transfers, not a transfer itself, when using the application fee plus transfer pattern).
Handle partial failure per seller, not per order. If seller B's transfer fails, seller A still gets paid. Don't roll back A because B failed, that would punish an unrelated seller for someone else's account problem. Alert on the failed leg and retry or manually resolve it.
Record everything with IDs that survive to reconciliation. A split payment scheme is only as good as its audit trail: given an order, you must be able to answer "how much went to whom, and did every transfer land."

Produce the artifact.

Take a real (or realistic hypothetical) multi seller cart from your own project and produce a split ledger table, one row per money movement, not per order:

Then write one paragraph answering: "If Connected Account B's transfer fails today, what does my system do automatically, and what requires a human?" If you can't answer that in your own project, that's the gap this lesson exists to close, go define the retry/alert path before you ship split payments.

Pitfalls.
Computing fees at payout time instead of order time. If your fee percentage or seller tier can change, and you compute the split lazily when the payout batch runs, old orders can reprice using new rules. Freeze the split at order finalization.
Treating the application fee as "whatever's left over" with no ledger row of its own. When a partial refund happens later, you need to know exactly how much fee you're entitled to keep or must give back, a phantom "leftover" number can't be adjusted cleanly.
Rolling back all transfers in a cart when one fails. This punishes sellers who did nothing wrong and creates confusing "why was I paid then unpaid" situations. Isolate failures per seller.
Forgetting processing fee burden in the split math. Depending on your charge model (Lesson 3), the card network / processor fee might come out of the platform's cut, the seller's cut, or be split, decide explicitly and encode it, don't let it default silently to whichever account happens to be charged.
Not tagging transfers back to orders and sellers. A transfer with no linkage to the originating order is a reconciliation dead end (Lesson 7), you'll be stuck manually matching amounts by eyeballing timestamps.
Assuming a successful charge guarantees successful transfers. They're separate operations against separate accounts (one of which might have KYC/capability issues per Lesson 4) and must be monitored independently.
Double splitting on refunds without a plan. If a buyer is refunded after sellers were already paid, naively "reversing the split" can push a seller's balance negative. This is the seed of Lesson 8's clawback problem, split logic and refund logic have to agree on who owes what back.

Terms used.
Split payment, dividing one buyer charge's proceeds among multiple parties (one or more sellers plus the platform) inside the ledger.
Application fee, the portion of a charge the platform is entitled to keep from a connected account's proceeds; tracked as its own object, not an implicit leftover.
Transfer, a money movement from the platform's balance to a connected account's balance, distinct from the original charge.
Destination charge, a charge model where funds are routed to a connected account automatically at charge time, with the application fee and transfer built into the charge itself (see Lesson 3).
Separate charges and transfers, a charge model where the charge and the transfer(s) to connected accounts are distinct, explicitly triggered operations.
Multi seller cart, a single checkout containing items from more than one seller, requiring the charge to be split across more than one connected account.
Ledger row / movement, an individual, attributable entry recording who money moved from and to, as opposed to an order level summary.

Going deeper.
Read how your specific payment processor documents "application fees" versus "transfers" as distinct API objects, the terminology and exact mechanics (automatic vs. manual splitting, whether the fee is specified in cents or basis points) vary by provider and by API version, so verify against current docs rather than assuming.
Look at how your processor handles a transfer reversal, this becomes essential once you connect this lesson to Lesson 8 (disputes) and Lesson 6 (escrow triggers).
If you're designing fee logic that varies by seller (tiered take rate, promotional 0% periods, category based rates), study how to version that fee logic so historical orders keep referencing the rate that applied when they were placed, this is a general "point in time pricing" problem, not unique to marketplaces, but it bites marketplace platforms especially hard because sellers audit their payouts.

Check yourself.
Why is it wrong to say the card network "splits" the payment between the platform and the seller?
In a three seller cart, if one seller's transfer fails, what should happen to the other two sellers' transfers, and why?
Why does the application fee need its own ledger entry instead of being derived as "charge minus transfers" whenever it's needed?
What's the difference between "compute the split at order finalization" and "compute the split at payout time," and why does it matter?
Name one thing a failed transfer and a failed charge have in common, and one way they're fundamentally different.

Answers
The card network processes one charge to one destination (the platform's balance, or a connected account depending on charge model). Nothing at the network level divides the money among multiple parties, that division happens afterward, in the platform's own ledger and via separate transfer operations.
The other two transfers should proceed normally. A failure on one seller's transfer is specific to that seller's account/leg and shouldn't block or reverse payments to unrelated sellers who did nothing wrong, you isolate and retry/alert on the failed leg instead.
Because later events (partial refunds, disputes, reconciliation) need to know exactly how much fee the platform was entitled to at the time of the original order, independent of what happens to seller transfers afterward. A derived "leftover" number can't be cleanly adjusted or audited when refunds or reversals occur later.
Computing at order finalization freezes the seller share/fee split as an immutable fact of that specific order, using the rates in effect then. Computing lazily at payout time risks using whatever rates are current at payout, which can silently reprice old orders if fee rules or seller tiers changed in between, breaking the seller's trust and your reconciliation trail.
Common: both are money movement operations that can fail and need monitoring/retry logic; neither should be assumed to succeed just because a prior step succeeded. Different: a charge moves money from the buyer into the platform's control (an external to internal movement authorized by the buyer's payment method), while a transfer moves money that's already inside the platform's system out to a connected account (an internal to internal then external movement, gated by that account's standing, not the buyer's).

TL;DR.
Splitting a payment is a ledger/attribution action, not something the card network does, one charge in, multiple attributed movements out.
The application fee is the platform's entitled cut; it needs its own tracked object, not "whatever's left."
A transfer moves money from the platform's balance to a connected account and is a distinct operation from the original charge, it can fail independently.
Freeze the split at order finalization, not at payout time, so historical orders don't silently reprice.
Multi seller carts turn one charge into N seller transfers (+ the retained fee), treat each transfer's success/failure independently.
A failed transfer should never cause you to roll back unrelated sellers' successful transfers in the same order.
Tag every transfer with its order and seller IDs, this is the backbone of Lesson 7's reconciliation.
Refunding after payout creates a clawback problem for split math, plan for it now, solve it fully in Lesson 8.


Part 10. Escrow And Delayed Payouts.

Escrow and Delayed Payouts.
Money doesn't have to move the instant it arrives and on a marketplace, it usually shouldn't.

Tier: 6/10 Escrow Holder Lesson handle:

Intuition.

Think about the last time you bought something from a stranger online a marketplace listing, a freelance gig, a rental deposit. You paid immediately, but you didn't actually want the seller to have your money the instant you clicked "buy." You wanted them to have it once the thing you paid for actually showed up, worked, or happened. That gap between "the buyer paid" and "the seller should be allowed to keep it" is the entire reason escrow and delayed payouts exist.

In the billing guide's world, a charge and its consequences happen close together: you charge a customer, the money is yours, done. On a marketplace, the platform is a temporary custodian, not the final owner. Charging the buyer and paying the seller are two different events on two different clocks, and the platform's whole job in between is deciding when and whether to let the second event happen. Escrow is the name for holding money in that in between state on purpose.

The mental model that unlocks this lesson: money on a marketplace has a state, not just a balance. A dollar can be "collected but not yet available," "available but not yet paid out," or "paid out and gone." Every dispute, every fraud hold, every "we'll pay you once you ship" policy is really a rule about which state a dollar is allowed to move into and what has to happen first.

What's actually happening.

Lesson 2 (Flow Tracer) established charge, hold, and payout as three separable steps. This lesson is about the hold step specifically what it's made of, and how a delayed payout is really a state machine, not a timer.

Two balances, not one. Payment processors that support marketplace style holds typically expose (conceptually) two numbers per connected account: a pending balance and an available balance. Money lands in pending first the charge succeeded, but the funds are still inside whatever hold window the processor or the platform enforces (fraud review, standard settlement delay, a card network's chargeback window). After that window elapses, funds move from pending to available. Only available funds can actually be paid out to the seller's bank account. This two bucket model is the mechanical substrate underneath every "your funds will be available in N days" message you've ever seen.

Delayed payout is a policy layered on top of that mechanism. The processor's pending to available transition is often automatic and time based. But a marketplace frequently wants to hold funds longer than that default window, for reasons the processor doesn't know about: "don't release the seller's cut until the buyer confirms delivery," "don't pay the host until checkout day passes with no dispute," "don't release funds until a moderator approves the listing." That's the platform adding its own gate on top of the processor's gate. Two layers, two different owners of the rule.

Escrow as pattern vs. escrow as regulated service. This distinction matters more than it looks like it does, because it's a legal and architectural fork, not just a vocabulary choice.
Escrow as pattern is what most marketplaces are actually doing when they say "we hold the funds." They're using a payments processor's built in delayed payout or manual payout feature to defer when a transfer happens. The platform never itself takes custody of funds outside the regulated processor's own custody it's just telling the processor "not yet." This is the default, low friction path, and it's what Connect style platforms are built around.
Escrow as regulated service is a different animal: a licensed escrow agent (or a platform that has itself become a regulated money transmitter / escrow provider) holds funds under contractual and legal obligations specific to escrow law common in real estate, large B2B deals, and some high value marketplace categories. This comes with licensing requirements, fiduciary duties, and audit obligations that a typical software platform does not want and usually does not need.

Nearly everything at "startup building a two sided marketplace" scale is escrow as pattern: delayed payouts riding on a processor's existing custody and compliance, not a bespoke escrow license. Reach for escrow as regulated service only when the transaction size, category (real estate, M&A, high value goods), or a regulator specifically demands it and treat that as a "talk to a lawyer" decision, not an engineering one.

Release triggers are the actual product decision. The mechanism (pending becomes available, then payout) is generic. What makes one marketplace's escrow different from another's is what triggers the release:
Time based: N days after the charge, or N days after a scheduled event (e.g., a rental's checkout date).
Confirmation based: buyer marks the order "received" or "complete."
Inspection window based: funds release automatically if no dispute is filed within a window, whether or not the buyer does anything.
Milestone based: for services, a portion releases per milestone approved.
Manual/moderation based: a human or fraud system has to clear the transaction first.

Most real systems combine two or three of these: hold until (delivery confirmed OR inspection window expires), whichever comes first, capped by a maximum hold length so sellers aren't left waiting indefinitely.

Why the hold exists at all restated for this lesson's angle. The billing guide never needed a hold because there's no third party whose money it's protecting. Here, the platform is sitting on someone else's money, and the hold exists to make sure it doesn't hand that money to the wrong outcome before it's clear what the outcome is. Every day a payout is delayed is a day the platform still has the option to not pay it out which is precisely the leverage it needs to survive disputes, fraud, and refunds without going negative. Lesson 9 (Risk Steward) builds directly on this: reserves and rolling reserves are just escrow's release trigger pushed further out and made partial instead of all or nothing.

A dollar is always in exactly one state, and which transitions are allowed is the whole design of your escrow policy.
Common misconception: "Escrow" means the platform opened a special bank account and locked money in it. In the vast majority of real implementations, no such account exists the platform is telling its payments processor to defer a transfer it could otherwise trigger immediately. The money never left the processor's own regulated custody. If you find yourself designing a literal separate escrow account, stop and ask whether you actually need escrow as regulated service, because that's a very different (and much heavier) undertaking.

The workflow (copy this).

A practical sequence for designing a delayed payout policy, in order:
Name your release trigger(s) in plain language first, before touching any API. "We pay the seller 3 days after delivery is confirmed, or 10 days after shipment if the buyer never confirms, whichever comes first" that sentence is the spec. Write it down before you write code.
Decide the maximum hold length. Every trigger based hold needs a ceiling. Sellers will not tolerate indefinite holds, and an unbounded hold is itself a trust and possibly a legal problem. Pick a number and enforce it even if the "nice" trigger never fires.
Map each trigger to an event your system actually receives. "Buyer confirms delivery" has to correspond to a real user action or a real webhook (carrier delivery confirmation, a button in your UI, an order status change). If the event doesn't reliably exist, the trigger doesn't either don't design a policy around a signal you can't observe.
Decide what happens on ambiguity. No confirmation, no dispute, window silently expires what's the default? (Usually: release, because most transactions are fine and a permanent hold punishes honest sellers for a minority of bad ones.)
Represent hold state per order, not per account. The platform's ledger should be able to answer "why is this specific transaction's payout still held?" a single account level flag ("this seller is on hold") is too coarse and will block money that has nothing to do with the reason for the hold.
Wire the release to whatever "make funds available / trigger payout" mechanism your processor exposes, and confirm you can move a hold's ceiling and trigger independently of the payout schedule itself (Lesson 7 covers payout scheduling in depth don't conflate "funds are available" with "a payout ran").
Log every state transition with the reason. When support gets "where's my money" tickets and they will the answer needs to be a lookup, not an investigation.
Test the unhappy paths deliberately: dispute filed during the hold, dispute filed after release, buyer never confirms and window expires, seller account gets flagged mid hold. If you only test the trigger firing cleanly, you've tested the part that was never going to be the problem.

Produce the artifact.

Write a one page Escrow Policy Note for a marketplace you're designing (real or hypothetical). Keep it to these five sections, each 2 4 sentences:
Trigger. The plain language release condition(s), combined with AND/OR/whichever first logic spelled out.
Ceiling. The maximum hold length, and what happens when it's hit with the "nice" trigger unfired.
Observability. What real event or signal each trigger maps to, and what happens if that signal never arrives (lost webhook, buyer goes silent).
Escrow classification. One sentence stating explicitly: "This is escrow as pattern riding on processor 's delayed payout / manual payout feature, not a regulated escrow service" or, if it genuinely is the regulated kind, name why (transaction size, category, jurisdiction) and flag it for legal review.
Failure mode. What happens to a held dollar if a dispute or fraud flag hits during the hold, versus after release (tie this explicitly to the state diagram above which arrow does it take?).

This artifact is deliberately small. If you can't fill it in confidently, that's the signal you don't have a real policy yet, only a vague intention to "hold funds for a bit."

Pitfalls.
Confusing pending vs available with payout scheduling. "Funds are available" and "a payout has been sent" are different facts. Available funds can sit unpaid until the next scheduled payout run; that's normal and covered in Lesson 7, not a bug in your escrow logic.
Designing a trigger around a signal you don't actually receive. "Release on delivery confirmation" is worthless if you have no reliable delivery confirmation event. Build (or accept) the observable signal before you build the policy around it.
No ceiling. An open ended "we'll release it when we're satisfied" hold is a support ticket generator and, at scale, a trust and legal problem. Always cap it.
Account level holds when you meant order level holds. Freezing a seller's entire available balance because one order is disputed punishes every other buyer's completed order too. Scope holds to the transaction that caused them unless there's a specific reason (active fraud investigation on the account itself) to go broader.
Treating escrow as pattern like it carries escrow as regulated service guarantees. Marketing copy that says "your money is held in escrow until delivery" is fine as a plain English description of a processor backed delayed payout. It becomes a problem if it's read as a legal claim about a licensed escrow arrangement you don't actually have. Know which one you're building and don't oversell it.
Forgetting the late dispute case. A hold protects you while funds are pending or available. It does nothing once a payout has already gone out that's a clawback problem (Lesson 8), not an escrow problem, and it needs its own handling (often: reserves, per Lesson 9).
Silent default that surprises sellers. If your default on ambiguity behavior is "release," say so up front. If it's "keep holding," say that too. An undocumented default is a support escalation waiting to happen.

Terms used.
Pending balance funds from a settled charge that exist but are not yet eligible for payout, because a hold window hasn't elapsed.
Available balance funds that have cleared their hold window and can be included in a payout.
Delayed payout a policy that defers when funds move from available to actually paid out, whether via a processor default or a platform added rule.
Escrow as pattern using a payments processor's own delayed/manual payout mechanism to defer a transfer, without the platform taking on separate regulated escrow custody.
Escrow as regulated service a licensed escrow arrangement (a dedicated escrow agent or a platform itself licensed as one) with its own legal and fiduciary obligations, distinct from a processor's payout timing.
Release trigger the condition (time, confirmation, inspection window, milestone, manual review) that moves funds from held to releasable.
Hold ceiling / maximum hold length the upper bound on how long a hold can last regardless of whether the primary trigger has fired.
Clawback reclaiming funds already paid out to a seller, typically because of a late dispute or refund (fully covered in Lesson 8).
Reserve / rolling reserve a standing partial hold on a seller's future payouts, used as an ongoing buffer against disputes rather than a one time per order hold (fully covered in Lesson 9).

Going deeper.
Read your payments processor's documentation on balance states and payout timing for connected/merchant accounts the exact terminology and default hold windows vary by processor and by country, and you should not assume this lesson's generic "pending/available" model maps one to one onto any specific product's field names.
Look up how your processor exposes manual payouts vs automatic payout schedules, since "delayed payout" as a platform policy is usually implemented by switching an account to manual payouts and triggering the transfer yourself once your trigger fires.
If your marketplace category is one where escrow as regulated service might actually apply (real estate, high value goods, secured lending, anything where a regulator or a state's escrow statutes could plausibly be read to apply), that's a conversation with a lawyer, not a spec you write alone this lesson is education, not legal advice, and getting the classification wrong has real regulatory consequences.
Lesson 9 (Risk Steward) is the direct sequel: once you understand a single order's hold, reserves are the same idea generalized across a seller's whole balance over time.

Check yourself.

Q1. What's the difference between a payment's "pending balance" and "available balance," and why does a payout only ever draw from one of them?

Pending balance is money from a settled charge that hasn't cleared its hold window yet; available balance is money that has cleared it. Payouts can only draw from available balance because the whole point of the hold window is to make sure the platform hasn't committed to paying money out before it's had a chance to reverse the transaction if something goes wrong (fraud, early dispute, processor level reversal).

Q2. Your marketplace says "funds are held in escrow until the buyer confirms delivery." Is this necessarily escrow as regulated service? Why or why not?

No and in most real implementations, it isn't. This is typically escrow as pattern: the platform is using its payments processor's delayed/manual payout feature to defer the transfer until the confirmation event fires. The funds never leave the processor's own regulated custody into some separate escrow account. It would only become escrow as regulated service if the platform (or a partner) has taken on an actual licensed escrow role, which is a legal/licensing question, not just a UX description.

Q3. Why does every delayed payout policy need a maximum hold length, even if the "real" release trigger seems reliable?

Because triggers depend on signals that can fail to arrive a buyer who never clicks "confirm delivery," a webhook that never fires, a moderator queue that stalls. Without a ceiling, a missing signal turns into an indefinite hold, which is unfair to a seller who did nothing wrong and is also an operational and trust liability for the platform. The ceiling guarantees a resolution even when the primary trigger never happens.

Q4. A dispute is filed on an order two days after its payout already went out to the seller. Does the escrow hold you designed do anything to protect the platform here?

No. The hold only governs the window between charge and payout once funds are available and a payout has actually been sent, the hold's job is done. A dispute after payout is a clawback problem: the platform now has to recover funds it already released, which is a distinct mechanism (Lesson 8) often backstopped by reserves (Lesson 9), not by the escrow/hold logic itself.

Q5. Why should a hold usually be scoped to a specific order rather than a seller's whole account?

Because a dispute or fraud flag on one order is evidence about that transaction, not proof that every other transaction from the same seller is also bad. Freezing the entire available balance over a single disputed order punishes unrelated buyers' completed purchases and delays payment the seller has legitimately earned. Account wide holds should be reserved for account level reasons (e.g., an active fraud investigation into the seller itself), not used as the default response to a single order level issue.

TL;DR.
A dollar on a marketplace has a state (pending available paid out), not just a balance escrow is the discipline of controlling which transitions are allowed and when.
Pending balance: cleared the charge, not yet past its hold window. Available balance: past the hold window, eligible for payout. Payouts only draw from available.
Delayed payout is a platform added policy layered on top of (or instead of) the processor's default hold window.
Escrow as pattern (deferring a processor's own transfer) is the normal case for software marketplaces; escrow as regulated service (a licensed escrow arrangement) is a distinct, heavier legal category know which one you're building and don't market one as the other.
Release triggers are usually time, confirmation, inspection window expiry, milestones, or manual review often combined with "whichever comes first."
Every hold needs a ceiling, a default on ambiguity behavior, and a per order (not per account) scope.
A hold protects against pre payout problems only; disputes after payout are a clawback problem (Lesson 8), and standing buffers against that are reserves (Lesson 9).
This lesson is education, not legal or financial advice real escrow classification decisions belong with counsel.


Part 11. Payout Scheduling Reconciliation.

Payout Scheduling and Reconciliation.
A payout is not a payment, it's a settled batch of ledger activity, and reconciliation is proving that batch matches the orders that produced it.

Tier: 7/10 Payout Reconciler Lesson handle:

Intuition.

By the time you reach this lesson you already know the shape of the problem: a buyer's charge lands in a connected account's available balance, and eventually that balance moves out to the seller's bank account. This lesson is about the "eventually" and the "moves out", the plumbing that decides when money leaves the platform and how you prove what left matches what should have left.

Think about a seller who sold twelve things this week: a couple of clean sales, one that got partially refunded, one that got hit with a processor fee adjustment, and one where the buyer disputed a completely different, older order. On Friday, one number lands in that seller's bank account. That single number is the net result of all twelve line items, plus adjustments from orders placed in previous weeks that only settled this week. The seller sees one deposit. You, the platform, need to be able to explain that one deposit as the sum of specific, named transactions, or you can't answer "why did I only get paid $340 this week" without opening a spreadsheet and praying.

Payout scheduling is the policy question: when does money leave. Reconciliation is the accounting question: can you prove what left and why. Most platforms get the first one for free from their payments processor (Stripe Connect, in this guide's shape, gives you payout schedule configuration out of the box). Almost nobody gets the second one for free, reconciliation is where platforms build real engineering, because it's where support tickets, accounting close, and tax reporting all converge.

What's actually happening.

A payout is a batch, not a payment.

Recall from Lesson 2 that a charge and a payout are separable events on separable clocks. A payout is the event where accumulated available balance (see Lesson 6 on the available vs pending split) for one connected account gets swept out to that account's linked bank account. But "accumulated available balance" is not one thing, it's the sum of a batch of ledger entries since the last payout:
Charges that settled and became available (net of the processor's own fee)
Application fees the platform took (subtracted before the seller ever sees the funds, or tracked separately depending on your charge model from Lesson 3)
Refunds issued against orders in this account, which claw back previously credited amounts
Chargeback debits (Lesson 8) that landed in this window
Adjustments, corrections, reversals, manual credits

The payout amount is the net of all of that. It is almost never equal to "sum of this week's sales" because the batch boundary (payout date) doesn't line up with the order boundary (order date). A refund on a three week old order shows up in this week's payout, not that order's original payout. This mismatch is the single biggest source of "where did my money go" support tickets, and it's why reconciliation has to be transaction level, not order level.
Common misconception: "The payout for this week equals the sales for this week." It doesn't, and it structurally can't, refunds, disputes, and fee adjustments from past orders bleed into future payout batches. A platform that reports payouts as "this week's revenue" to sellers is going to have a support queue.

Payout schedules are a policy knob, not a technical constant.

Depending on your platform's risk posture and the connected account's history, payout timing is usually configurable along a few axes:
Frequency, daily, weekly (on a chosen weekday), monthly (on a chosen day), or manual (platform triggers each payout explicitly).
Delay, a minimum number of days between a charge becoming available and it being eligible for payout (this interacts with, but is distinct from, the escrow hold from Lesson 6, the hold controls when funds become available; the schedule controls when available funds actually leave).
Minimum threshold, some platforms don't bother initiating a payout below some balance floor, to avoid bank transfer overhead on trivial amounts; balance just carries forward.
Manual override / pause, platforms need the ability to freeze payouts for a specific account (fraud investigation, KYC re verification, dispute exposure) without touching every other account's schedule.

New or higher risk connected accounts typically ride a slower, more conservative schedule than established ones, this is a lever platforms pull as part of the risk posture covered fully in Lesson 9. The point for this lesson: payout scheduling is not "how does the processor work," it's "what policy do we want, expressed through the scheduling options the processor gives us."

Reconciliation: tying a payout back to its orders.

Reconciliation is the process of taking one payout (one bank deposit, one dollar amount, one date) and being able to answer, for any seller or any auditor: "show me exactly which transactions summed to this number." Concretely, that means every payout should be traceable to a set of underlying ledger transactions, and every ledger transaction should be traceable to the order (or refund, or dispute) that produced it.

The data model that makes this possible has three layers:
Orders, the buyer facing unit: what was purchased, from which connected account, for how much.
Ledger transactions, the accounting facing unit: each individual credit or debit against a connected account's balance (a charge settling, a fee being taken, a refund being issued, a dispute debit landing). One order can produce multiple ledger transactions over its life, a settle now, a partial refund next month.
Payouts, the bank facing unit: a batch of ledger transactions that were available as of the payout's cutoff, netted into one transfer.

A payout doesn't reference orders directly, it references the ledger transactions that were included in it. This indirection is what makes reconciliation possible: to explain a payout, you list its transactions; to explain a transaction, you point at its order.

Payouts reference ledger transactions, not orders directly, reconciliation walks payout becomes transaction becomes order.

Most Connect shaped processors expose this natively: a payout object and an API to list the balance transactions that were swept into it, each of which carries a reference back to the originating charge, refund, or dispute. Your job as the platform is not to invent this ledger from scratch, it's to mirror it into your own database (so you can join it against your own order records, which the processor doesn't know about) and build the seller facing and internal views on top.

Why you need your own mirror, not just the processor's dashboard.

The processor's dashboard shows the connected account its own balance transactions. But your platform's orders table has fields the processor has never heard of, order line items, buyer identity, product SKU, which listing was purchased. Reconciliation as a platform capability means joining processor side ledger truth with platform side order truth, so that:
A seller can see "your $340 payout = orders number 1042, number 1051, minus refund on number 1030" inside your product, not by decoding a processor CSV.
Your finance/support team can answer "why is this seller's payout lower than expected" without leaving your admin panel.
Your tax reporting (Lesson 10 territory, but it depends on this) can attribute annual gross payment volume per seller correctly, because you're aggregating from the same transaction level source of truth used for payouts.

This means, structurally, you need an event pipeline: webhook (or equivalent event) from the processor on every relevant ledger event, charge succeeded, refund created, payout paid, payout failed, dispute created, that updates your mirrored ledger table, which is what your reconciliation views and reports are actually built on. Do not build reconciliation reports by polling the processor's API live; build them off your own persisted, event driven mirror.

Every processor event updates a persisted ledger mirror; the seller facing view is a query against that mirror, never a live call to the processor mid request.

Payout states have their own lifecycle.

A payout isn't a single instant, it moves through states, and your platform needs to react to each one, not just assume "initiated equals paid":
Pending / in transit, the platform has told the processor to sweep funds; the bank transfer hasn't landed yet.
Paid, funds have arrived in the seller's bank account. This is the state your "you got paid" notification should wait for, not "pending."
Failed, the bank transfer bounced (closed account, invalid routing number, bank side rejection). This is common enough with real bank details that you must handle it as a first class case, not an edge case: failed payouts return funds to the available balance and usually require the seller to fix their bank details before a retry.
Canceled, the platform or processor pulled the payout before it settled (e.g., a fraud hold triggered after the batch was queued but before it left).

A payout can fail after being initiated, reconcile against final state, not initiation, and don't tell a seller "paid" until the terminal state confirms it.

The workflow (copy this).
Mirror the processor's ledger events into your own persisted table. Subscribe to charge, refund, dispute, and payout webhooks; write each into a ledger transactions table keyed by processor transaction id, with a foreign key to your internal order id wherever the event traces back to an order.
Store payout objects as they're created, capturing processor payout id, connected account, net amount, arrival date, and status. Update status as payout.paid / payout.failed / payout.canceled events arrive, don't infer status from absence of an error.
When a payout.paid (or equivalent "payout batch finalized") event arrives, fetch or receive the list of balance transactions included in that payout and set payout id on each matching row in your ledger mirror. This is the join that makes "show me what's in this payout" possible.
Build the reconciliation view as a query, not a live processor call. This is what powers both the seller facing "here's your payout breakdown" screen and your internal support tooling.
Reconcile the total: sum of included transaction amounts (charges minus fees minus refunds minus dispute debits) should equal the payout's net amount. If it doesn't, that's a bug or a processor side timing edge case, alert on it, don't silently accept the mismatch.
Surface payout schedule and next expected date to sellers so "when do I get paid" isn't a support ticket, most Connect shaped processors expose the configured schedule and can estimate next arrival.
Handle payout.failed explicitly: notify the seller, surface what needs fixing (usually bank details), and confirm the funds returned to available balance rather than assuming that's automatic in your own records, verify it against the processor state.

Produce the artifact.

Sketch your own platform's reconciliation join for one connected account, either as a real query against a test dataset or as a worked through example on paper. Take one payout and produce, by hand, the three column table a support agent would need:

Sum the amount applied column and confirm it equals the payout's net amount. Then write one sentence a support agent could paste into a reply to "why was my payout lower than expected this week", it should name the specific order and transaction type that caused the delta, not gesture vaguely at "fees and adjustments."

Pitfalls.
Treating payout amount as equal to period sales. It never is once refunds, disputes, and fee timing are in play, see the misconception callout above. Report it as "payout breakdown" not "this week's revenue."
Building reconciliation views as live calls to the processor instead of against a persisted mirror. This is slow, rate limited, and breaks the moment the processor has an outage, and it means you can't reconcile historical payouts if the processor prunes old data from easy API access.
Assuming "payout initiated" means "seller got paid." Bank transfers fail. If your notification or your own internal state treats Pending as terminal, sellers will be told they were paid when they weren't.
Losing the order to transaction link. If your webhook handler only stores the processor's transaction id without tracing it back to your internal order id, you can show that money moved but not why, which defeats the purpose of reconciliation.
No alerting when payout totals don't reconcile. A silent mismatch between "sum of included transactions" and "payout net amount" is exactly the kind of bug that goes unnoticed until a seller or an auditor catches it months later.
Ignoring the minimum threshold / manual schedule cases. If a connected account is on manual payouts or below a minimum threshold, your "next payout date" UI needs to reflect that, not assume the default schedule always applies.
Forgetting that fee timing itself is a reconciliation input. If your application fee (Lesson 5) is deducted at charge time versus at payout time depends on your charge model, and that timing changes what a single transaction row represents. Know which your model does before you build the reconciliation math.

Terms used.
Ledger transaction, a single credit or debit entry against a connected account's balance (a charge settling, a fee, a refund, a dispute debit, a manual adjustment).
Payout batch, the set of ledger transactions netted together and swept out in one payout event.
Payout schedule, the configured cadence (daily/weekly/monthly/manual) and delay controlling when available funds are eligible to leave.
Net amount, the payout's actual transferred value: gross charges minus processor fees, minus application fees, minus refunds and dispute debits included in the batch.
Reconciliation, the process (and resulting artifact) of proving that a payout's net amount is fully explained by its constituent ledger transactions, each traceable to an order.
Ledger mirror, the platform's own persisted copy of processor side ledger events, built from webhooks, used so reconciliation queries don't depend on live processor calls.
Payout status, the lifecycle state of a payout (pending/in transit, paid, failed, canceled); only "paid" is a terminal success state.

Going deeper.
Read your chosen processor's documentation on payout objects and the balance transaction to payout relationship (for Connect shaped platforms, this is usually exposed as a payout object plus a way to list the balance transactions swept into it), the exact field names and event names matter for real implementation and are worth verifying against current docs rather than assuming.
Look at how your processor represents payout failure reasons (bank side rejection codes), building good seller facing error messages depends on mapping these to plain language.
Consider how reconciliation interacts with tax reporting (Lesson 10): annual gross payment volume per seller is typically aggregated from the same transaction level ledger you're building here, so getting the transaction to order link right in this lesson pays off there too.
Think about multi connected account platforms at scale: reconciliation reporting that works for ten sellers by hand querying does not work for ten thousand, this is where a proper internal admin/reporting layer over the ledger mirror becomes necessary infrastructure, not a nice to have.

Check yourself.
Why can a single weekly payout include a refund from an order that was placed and originally paid out a month earlier?
What are the three layers in the reconciliation data model, and how does a payout relate to an order, directly, or through something else?
Why should reconciliation views be built against a persisted ledger mirror rather than live calls to the processor?
A seller says "I never got paid" a day after your system shows payout.paid. What are the first two things you'd check, and why isn't "the payout was initiated" sufficient evidence they were paid?
Name two payout scheduling knobs (besides frequency) a platform might configure differently for a new, unverified seller versus an established one.

Answers
Because the payout batch boundary is based on when transactions become available for payout, not on when the original order occurred. A refund is a new ledger transaction dated whenever it's issued, and it falls into whichever payout batch is open at that time, regardless of how old the original order is.
Orders (buyer facing), ledger transactions (accounting facing), and payouts (bank facing). A payout does not reference orders directly, it references the set of ledger transactions included in it, and each ledger transaction references the order that produced it. Reconciliation walks payout becomes transaction becomes order.
Live calls are slow, rate limited, break during processor outages, and may not have easy access to old historical data. A persisted mirror, built from webhook events, gives you a stable, queryable, historically complete source of truth that you fully control and can join against your own order data.
Check the payout's actual status (paid vs. pending vs. failed) in your ledger mirror, updated from the processor's real event stream, not just whether a payout was initiated, and check whether a payout.failed event arrived (common cause: bad bank details). "Initiated" only means the transfer was requested; only a "paid" (bank confirmed) status means funds landed.
Delay (minimum days before available funds become payout eligible) and minimum threshold (balance floor below which a payout doesn't trigger); manual override/pause is a third example, often applied more aggressively to new or unverified accounts as part of risk posture.

TL;DR.
A payout is a batch of ledger transactions netted together, not a single payment, it almost never equals "this period's sales" because refunds and disputes from earlier periods bleed into later payouts.
Payout scheduling (frequency, delay, minimum threshold, manual override) is a policy knob configured per connected account, often tied to risk posture.
Reconciliation means proving a payout's net amount is explained by its constituent ledger transactions, each traceable back to an order, payout becomes transaction becomes order, never payout becomes order directly.
Build a persisted ledger mirror from processor webhooks; never build reconciliation views as live calls to the processor.
Payouts have a lifecycle (pending, paid, failed, canceled), only "paid" is a confirmed terminal success; treat "failed" as a first class, expected case.
Alert on any mismatch between the sum of a payout's included transactions and its reported net amount, silent mismatches are exactly what audits and angry sellers find later.
This lesson's ledger mirror is also the foundation for later tax reporting (Lesson 10) and dispute clawback tracking (Lesson 8), get the order to transaction link right here.

Education, not financial or legal advice.


Part 12. Chargebacks Disputes Refunds.

Chargebacks, Disputes and Refunds.
The two sided failure: the buyer disputes after the seller was already paid, and someone has to eat the gap.

Tier: 8/10 Dispute Absorber Lesson handle:

Intuition.

Every lesson so far in this guide assumed the happy path: buyer pays, platform holds, seller gets paid, everyone moves on. This lesson is about what happens when that path breaks after step three has already happened.

In one sided billing, a refund is simple: you gave the money, you can take it back. You still have it. But in a marketplace, by the time a buyer complains, the money has usually already left the building. It went to the seller's payout, and the seller may have already spent it, withdrawn it, or, worse, closed the account. The platform is left holding a claim against money it no longer has.

That's the whole problem in one sentence: disputes and refunds are demands to reverse a transaction whose funds have already moved on to a third party. Everything in this lesson is the machinery for handling that gap, who fronts the money, who eventually eats the loss, and how you unwind a transaction that was never a simple two party exchange to begin with.

Think of it like a relay race where the baton (money) has already been passed to the third runner (the seller) when someone in the stands (the buyer's bank) says "wait, that handoff shouldn't have happened, bring the baton back." Someone has to physically go get it. If the third runner already left the stadium, you're now chasing them, and if you can't catch them, the second runner (the platform) has to produce a baton out of their own pocket.

What's actually happening.

There are three distinct mechanisms in this lesson, and conflating them is the single biggest source of confusion. Get them straight first:
Refund, the seller (or platform, on the seller's behalf) voluntarily agrees to give money back. Cooperative. Usually cheap. The seller (or platform) initiates it.
Dispute / chargeback, the buyer's card issuing bank forcibly reverses the charge, usually because the buyer complained directly to their bank instead of the seller, or claims fraud, or claims the goods never arrived. Non cooperative from the seller's side, it happens to them. Carries a fee, evidence burden, and reputational cost regardless of outcome.
Reversal timing relative to payout, the variable that decides who is exposed. If the dispute lands before payout, the platform can simply not pay the seller for that order. If it lands after payout, the platform (or its processor) has to claw money back from a seller who may not have it anymore.

That last bullet is the crux of the entire lesson. A chargeback is a known, bounded cost when it's caught before payout, it just erases revenue that was never disbursed. A chargeback after payout is a credit event: the platform now has an exposure to a specific seller's solvency, no different in kind from having lent them money.

Why the seller ends up on the hook at all. In most Connect shaped models (see lesson 3), the platform is a Stripe merchant of record or similar for the underlying charge, meaning the payment processor holds the platform liable for chargebacks on charges it processed, not the connected seller directly. But the platform's business logic almost always passes that liability through to the seller, because the platform didn't keep the goods or the money, the seller did. So the platform's processor debits the platform, and the platform's ledger then debits the seller's account. Two separate clawback hops, same underlying event.

The negative balance problem. When a seller's account is debited for a chargeback and the seller has no funds sitting in escrow (lesson 6) to cover it, the connected account balance goes negative. A negative balance is a claim, not cash, it only becomes real money again if:
The seller has future sales, and the negative balance is deducted from those before any payout goes out, or
The platform actively debits a linked bank account or card on file, or
The seller pays it back some other way (rare, manual, adversarial), or
The platform (or its processor, contractually) writes it off and eats the loss.

This is why reserves exist (covered properly in lesson 9), they're a buffer specifically sized to absorb negative balances before they become the platform's problem.

Refunds across a split are a mirror image unwind. Recall from lesson 5 that a single buyer charge gets split into a seller transfer and a platform application fee. A full refund has to reverse both halves, in proportion, or the ledger stops balancing:
The buyer gets their money back (from the original charge).
The seller transfer that funded their share must be reversed or debited, same negative balance mechanics as a chargeback if it already paid out.
The platform's application fee is typically refunded too, most Connect shaped models don't let a platform keep a cut of a transaction that got fully undone, though partial refunds and fee retention policies vary and are a real design decision, not something to assume.

A partial refund is worse to model correctly than a full one: you must decide whether the seller's share shrinks proportionally, whether the platform's fee shrinks proportionally, or whether one side absorbs the whole partial refund. There's no universally correct answer, it's a policy call the platform has to make and document, and it needs to be decided before the first refund happens, not improvised during one.
Common misconception: "A refund and a chargeback are basically the same thing, just initiated by a different party." They are operationally very different. A refund is voluntary, fast, cheap, and fully controlled by the platform/seller. A chargeback is compulsory, slow (can take weeks), carries its own fee even if the platform wins the dispute, and comes with a formal evidence submission process through the card network. Treating them as interchangeable in your system design means your chargeback flow will be missing evidence collection, dispute deadlines, and win/loss outcome handling, all things a refund flow never needs.

The clawback cascades through both sides of the split, and if the seller can't cover it, the negative balance becomes the platform's problem to recover or absorb.

The workflow (copy this).

This is the sequence a platform needs to design for, not code, but the decision path every refund or dispute has to go through.
Classify the event. Is this a voluntary refund request (buyer contacted seller/platform support) or an involuntary dispute (buyer's bank notified you directly)? They enter different pipelines.
For refunds, check payout status of the underlying order.
Not yet paid out: reverse the pending transfer before it happens. Cheapest path, no clawback needed.
Already paid out: this becomes a debit against the seller's current or future balance. Flag it, don't pretend it's free.
For refunds, decide the split policy (this must already be documented policy, not decided ad hoc):
Does the platform's application fee get refunded, partially or fully?
On a partial refund, does the seller's share shrink proportionally or does the platform absorb it (or vice versa)?
For disputes, collect and submit evidence before the deadline. Card networks give a limited response window. Evidence typically includes proof of delivery, communication logs, service records, a formal, time boxed process, not a support ticket.
For disputes, debit the seller's connected account immediately, regardless of whether the platform intends to fight the dispute. The clawback happens now; a win later credits it back.
Check for negative balance. If the debit exceeds the seller's available balance, the account goes negative. Decide recovery order: reserve funds first (if any exist), then future payouts, then linked bank debit, then write off.
Reconcile. Every refund and dispute resolution must tie back to the original order and the original payout batch (lesson 7) so the platform's books, the seller's books, and the buyer's statement all agree on what happened and why.
Record the outcome for risk scoring. Dispute rate and refund rate per seller feed directly into the reserve and risk hold decisions in lesson 9, this lesson's output is next lesson's input.

Produce the artifact.

Draw the state diagram for a single order's dispute lifecycle, not the money movement (that's the sequence diagram above), but the states the order itself moves through and what triggers each transition. Use this shape:

Do this for your own marketplace idea (real or hypothetical) and answer, in writing, for each transition: who initiates it, and within what time window? If you can't answer that for a transition, that's a gap in your design, not a detail to fill in later.

A one line caption for your own diagram once you draw it: state the trigger and the deadline for the transition you're least sure about.

Pitfalls.
Refunding the full amount without checking payout status. If the order already paid out and you issue a refund from the platform's own operating funds without also debiting the seller, the platform silently eats every refund forever. This is the single most common design bug in first pass marketplace refund logic.
Treating chargeback wins as "nothing happened." Even a won dispute usually carries a non refundable dispute fee from the processor. A pattern of disputes, win or lose, is a cost and a risk signal, not a null event.
No documented partial refund split policy. Teams often ship full refund handling and improvise partial refunds order by order. This produces inconsistent seller payouts and support nightmares. Decide the policy before the first partial refund, not during it.
Ignoring the evidence deadline. Card network dispute windows are real and short. A platform that doesn't build evidence collection into the seller's support flow will lose disputes by default (non response), not on the merits.
Assuming a negative balance is inert. A negative connected account balance sitting unresolved is a real receivable the platform is carrying. It should show up in the platform's own financial reporting, not just as a flag on a seller record nobody reviews.
Conflating "seller closed their account" with "liability closed." If a seller with a negative balance closes or is removed from the platform, the debt doesn't disappear, it becomes the platform's write off, and that should be a deliberate accounting decision, not a side effect of account deletion.
Fabricating "typical" chargeback fee amounts or dispute win rates. These vary by processor, region, and agreement, and change over time. Don't put a specific number in a design doc unless you've pulled it from your own processor's current documentation.

Terms used.
Chargeback, a forced reversal of a card charge, initiated by the buyer's card issuing bank rather than the merchant, usually following a buyer complaint or fraud claim.
Dispute, the broader process a chargeback triggers: evidence submission, network review, and a win/lose outcome. "Dispute" and "chargeback" are often used interchangeably in casual conversation but the dispute is the process, the chargeback is the money event.
Refund, a voluntary reversal of a charge, initiated by the seller or platform rather than compelled by the buyer's bank.
Clawback, recovering funds already disbursed to a seller, typically by debiting their connected account balance.
Negative balance, a connected account balance below zero, representing money owed back to the platform that hasn't yet been recovered.
Merchant of record, the party contractually and financially responsible for a card charge in the eyes of the payment processor and card networks (see lesson 3); usually the platform in Connect shaped models, even though the seller is who actually fulfilled the order.
Application fee, the platform's cut of a split transaction (see lesson 5); its treatment on refund is a policy decision, not a given.
Evidence submission, the formal documentation a merchant provides to a card network to contest a chargeback within a fixed deadline.
Reserve, funds held back from a seller's available balance specifically to cover future disputes or refunds (fully covered in lesson 9).
Write off, a platform's decision to formally absorb an uncollectible negative balance as a loss rather than continue pursuing recovery.

Going deeper.
Read your actual payment processor's current documentation on dispute handling and evidence requirements for the specific card networks you'll support, this guide deliberately avoids naming fees, deadlines, or win rate figures because they're processor specific and change over time; get them from the primary source, not a study guide.
Look at how your chosen Connect shaped provider structures the clawback API call, is it a transfer reversal, a balance debit, or a separate "chargeback" object? The mechanics differ by provider and shape how much of this you build versus get for free.
Consider how dispute handling interacts with the identity verification work from lesson 4, a seller who fails KYC re verification while carrying a negative balance is a genuinely hard edge case worth designing for explicitly.
Skim how consumer protection regulation (e.g., card network rules, and in some jurisdictions statutory buyer protections) shapes what a platform is required to do versus what it chooses to do, this guide is education, not legal advice, and the actual rules governing your specific market are something to verify with counsel or your processor's compliance documentation, not inferred from general principles.

Check yourself.

Questions
Why does the timing of a dispute relative to the payout schedule matter more than the dispute's outcome?
A buyer requests a refund on an order that already paid out. Walk through what has to happen on the platform's ledger, on the seller's balance, and on the buyer's statement.
What's the difference between a refund and a chargeback, and why does that difference matter for how a platform builds its support flow?
Why can't a platform just always keep its application fee on every refund, or always refund it in full? What has to be decided instead?
A seller's account goes negative after a chargeback and then the seller deletes their account. Does the platform's liability disappear too? Why or why not?

Answers
Because timing determines whether the platform is stopping money that hasn't moved yet (cheap, simple) or clawing back money that already left (a credit event with real risk of non recovery). The dispute's win/lose outcome affects whether the platform eventually gets made whole, but the operational cost and exposure is created by the timing, not the outcome.
Platform: process the refund against the buyer's original charge. Seller: debit the connected account balance for their share of the order (it may go negative if they have no available balance). Buyer: sees the refund on their statement, tied back to the original charge. All three must reconcile back to the same order ID.
A refund is voluntary and initiated by the seller/platform; a chargeback is compulsory and initiated by the buyer's bank, with a formal evidence process and deadline. A support flow needs refund handling to be fast and low friction, but needs chargeback handling to include structured evidence collection and deadline tracking, a generic "process a refund" button doesn't cover the chargeback case.
Because a full refund undoes the entire transaction, including (in most designs) the service the platform's fee was paying for, refunding nothing means the platform keeps revenue for a transaction that didn't happen. But on partial refunds, there's no single correct proportional split, so the platform must explicitly decide and document the policy rather than let it vary order to order.
No, the debt was created by the chargeback event, not by the account's continued existence. Deleting the account doesn't erase a negative balance; the platform has to explicitly decide to pursue recovery through other means or formally write it off. Treating deletion as automatic resolution just hides the loss instead of accounting for it.

TL;DR.
A chargeback or refund is a demand to reverse a transaction whose money may have already moved to the seller, that gap is the whole problem.
Refunds are voluntary and platform/seller initiated; chargebacks are compulsory, bank initiated, and carry a formal evidence process with a deadline.
If the dispute lands before payout, the platform just withholds funds. After payout, it must claw back from the seller's balance.
A seller's connected account can go negative when a clawback exceeds their available balance, that's a real receivable, not a dead flag.
Recovery order for a negative balance: reserve, then future payouts, then linked bank debit, then write off, decide this order deliberately.
Refunding across a split means unwinding both the seller's transfer and the platform's application fee, and partial refunds need an explicit, pre decided split policy.
Every refund and dispute outcome must reconcile back to its original order and payout batch, and feeds seller risk scoring for reserves (lesson 9).
Never fabricate specific fee amounts, deadlines, or win rates, they're processor and region specific; verify against your processor's current documentation.


Part 13. Fraud And Risk Two Sided.

Fraud and Risk on Both Sides.
In a marketplace, fraud isn't one problem with two victims, it's two different attack surfaces, and the platform sits underneath both of them holding the bag.

Tier: 9/10 Risk Steward Lesson handle:

Intuition.

In one sided billing, fraud has a simple shape: someone uses a stolen card to buy your product, you eat a chargeback, you move on. It's unpleasant but it's your loss, against your risk model, on your one ledger.

A marketplace breaks that simplicity in two directions at once. Buyers can still defraud the platform, stolen cards, friendly fraud, chargeback abuse, but now there's a seller sitting between the buyer's money and the platform's balance sheet, and that seller can also be the fraud. A seller can take orders and never ship. A seller can collect payouts against fabricated sales. A seller can be a shell account laundering money through fake transactions. And critically: by the time either kind of fraud is detected, the platform has often already paid the seller out and cannot get that money back from them, so the platform, not the buyer and not the seller, ends up holding the loss.

That's the core idea of this lesson: in a two sided system, risk isn't "will this transaction get reversed", it's "who is holding the money when it does, and can the platform actually claw it back from there." Reserves, rolling reserves, and risk holds exist because the answer to "can we claw it back" is so often no.

What's actually happening.

Two fraud surfaces, not one.

Buyer side fraud looks the way it always has in card not present commerce: stolen card numbers, account takeover, "friendly fraud" (a legitimate cardholder disputes a charge they actually authorized, often to get a free good or service), and promo/coupon abuse. The victim of a successful buyer side fraud is whoever ends up eating the chargeback, and in a marketplace, that's frequently the platform, not the seller, because the platform is the merchant of record on the card network rails (see Lesson 3's discussion of who the processor considers "the merchant").

Seller side fraud is the pattern that doesn't exist in one sided billing at all. A seller can:
Take payment for goods or services and never deliver ("non fulfillment").
Sell counterfeit, misrepresented, or prohibited goods.
Run collusive transactions, a seller and a "buyer" who are the same bad actor, generating fake sales to extract payouts, sometimes using stolen cards to fund the buyer side (this is money laundering with extra steps: dirty card money in, "clean" payout out).
Onboard as a shell business specifically to cash out before anyone notices the account is fraudulent, a "bust out."

These two surfaces interact. A seller running a bust out scheme often uses stolen cards as the buyer side funding source, so a spike in buyer side chargebacks against one connected account is frequently the first signal of seller side fraud, not a separate problem.

Why the platform holds the loss.

This is the structural fact that makes marketplace risk different from one sided risk, and it comes straight out of the charge/hold/payout timing from Lesson 2. A charge happens now. A payout happens later, sometimes days later, sometimes on the far side of a delayed payout hold from Lesson 6. A dispute can arrive weeks after that.

Walk the sequence: buyer's card is charged, funds sit in the platform's available balance, the seller is paid out per the payout schedule, and then the buyer disputes the charge. The money the buyer paid has already left the platform's control and landed in the seller's bank account. The card network doesn't ask the seller for the money back, the card network debits whoever it considers the merchant of record, which in most Connect shaped models is the platform. The platform now has a negative balance against that connected account (this is the clawback problem, developed fully in Lesson 8) and has to try to recover it from a seller who may have already spent it, closed the account, or never intended to make good in the first place.

So the platform is structurally positioned as first loss capital for two sided fraud: it fronts the payout speed sellers want, and it absorbs the gap when a dispute lands after the money is gone. This isn't a bug that better fraud detection eliminates, it's the shape of holding money you don't own and moving it faster than disputes resolve. Detection reduces how often it happens; it doesn't remove the exposure.
Common misconception: "If we do good KYC/KYB at onboarding, we've solved seller fraud." Verifying who a seller is (Lesson 4) stops fake identities and shell registrations, but it does nothing about a real, verified person or business choosing to defraud buyers after onboarding, or a legitimate account slowly drifting into a scheme once they see how the payout timing works. Identity verification and fraud risk are related but separate controls, one answers "is this a real entity," the other answers "is this entity behaving safely right now."

Reserves as the buffer.

If the platform can't fully prevent seller side loss and can't always claw it back after the fact, the remaining lever is to not hand over all the money in the first place. That's what a reserve is: the platform holds back a portion of a seller's payout, keeping it in the platform's available balance rather than transferring it out, as a buffer against future disputes, refunds, or discovered fraud on that seller's account.

A flat reserve withholds a fixed percentage or amount from every payout, released after a fixed period (for example, holding back a slice of each payout for a set number of days before it becomes payable). It's simple and predictable for the seller, but it applies the same brake to a low risk seller and a high risk one.

A rolling reserve is the more targeted version: instead of a fixed cutoff, some percentage of each payout is held back on a rolling window, so at any given moment the platform is sitting on, say, the last N days' worth of held back funds from that seller, continuously refreshed as older held amounts age out and new ones get added. The effect is a reserve balance that always covers roughly the platform's chargeback/refund window, without ever fully unfreezing the seller's payouts or fully committing to a one time hold. Platforms typically apply rolling reserves selectively, to sellers with elevated risk signals (new accounts, high dispute rates, certain business categories), rather than uniformly, since a reserve is a real cost to a seller's cash flow.

A risk hold is different in kind from a reserve: it's not a routine percentage skim, it's an event triggered freeze. Something about a specific transaction, account, or pattern crosses a threshold, an unusual spike in volume, a cluster of disputes, a mismatch between claimed business activity and actual transaction patterns, and the platform pauses payout (or a portion of it) for manual review before it releases. A risk hold is investigative and temporary by design; a reserve is a standing buffer that's part of the seller's normal operating terms.

One line takeaway: most sellers just get paid on schedule; reserves are a standing brake on risky accounts, risk holds are an emergency stop for specific events.

Where the loss actually lands.

None of these buffers make the platform whole automatically, they change the odds and the size of the gap the platform has to cover. Think of it as three lines of defense, each catching less than the one before it:
Prevention, KYC/KYB at onboarding, transaction monitoring, velocity checks, category restrictions, stops some fraud before money moves at all.
Buffers, reserves and risk holds keep a slice of the seller's money inside the platform's control so that when a dispute does land, there's something to net it against without going negative.
Absorption, whatever gets through both of the above becomes a loss the platform (or, per its terms of service, sometimes the seller via a negative balance carried against future earnings) has to eat.

The size of layer 3 is a direct function of how well layers 1 and 2 are tuned, too little reserve and disputes routinely exceed what's held back; too much reserve and sellers churn off the platform because their cash flow is strangled. There's no fraud proof setting; there's a chosen risk appetite.

The workflow (copy this).

A practical way to reason about risk posture for a connected account, whether you're designing the system or just reading one:
Classify the fraud surface. Is the signal buyer side (chargebacks, disputed charges) or seller side (non fulfillment complaints, identity mismatches, unusual payout then vanish patterns)? They call for different responses.
Check what's already been paid out. Cross reference the flagged activity against the payout schedule (Lesson 7), is the disputed money still in the available balance, or has it already crossed into the seller's bank account? This determines whether you're preventing a loss or chasing one.
Decide: buffer or hold? If the account has an ongoing elevated risk profile (new, high dispute rate, high risk category), a rolling reserve is the standing tool. If it's a specific incident, a risk hold on the affected payout is the targeted tool. Reach for the smaller intervention that covers the actual exposure, a risk hold shouldn't quietly become a permanent reserve, and a reserve shouldn't substitute for investigating a live incident.
Size the buffer to the exposure window. A reserve only protects you for disputes that arrive within its window. If your typical dispute lands 60 days after the charge and your reserve only covers 14, the buffer is decorative.
Net any loss against the held funds first, then pursue the remainder against the seller's future earnings or outside the platform, before writing it off as absorbed by the platform.
Feed outcomes back into classification. An account that triggers repeated holds should escalate, tighter reserve, category restriction, or offboarding, rather than being treated as independent one off incidents each time.

Produce the artifact.

Sketch a one page risk posture table for three hypothetical connected accounts on a marketplace you're designing (or one you use). For each, note: account age/profile, dispute rate, current reserve treatment (none / flat / rolling), and whether a risk hold has ever fired. Then write one sentence per account on what would make you tighten or loosen their treatment. This is the artifact a risk or trust and safety function actually produces and revisits, not a one time diagram but a living table that changes as accounts behave.

Pitfalls.
Treating reserves as a fraud filter instead of a loss buffer. A reserve doesn't stop fraud, it just makes sure some money is still around when the fraud is discovered. If nothing is caught until after the reserve window closes, the reserve did nothing.
Applying a uniform reserve to everyone. This either under protects genuinely risky sellers or over penalizes low risk ones, both are avoidable with even coarse risk segmentation.
Forgetting that buyer side and seller side fraud correlate. A cluster of buyer disputes against one connected account is often the leading indicator of seller side fraud (see the bust out pattern above), not a set of unrelated one off buyer problems.
Confusing a risk hold with a permanent account state. A hold that never resolves either way (never cleared, never escalated) is a process failure, not a safety measure, it just quietly damages a possibly legitimate seller's cash flow indefinitely.
Assuming the reserve window matches the dispute window. Card network dispute windows and marketplace specific complaint windows aren't automatically aligned with whatever reserve period you configure; the buffer has to be sized to the actual exposure, not to a round number.
Ignoring the negative balance mechanics. When a loss exceeds what's held in reserve, the shortfall becomes a negative balance against the seller's account (formalized in Lesson 8), designing risk policy without knowing what happens past that point leaves a gap in the actual loss story.

Terms used.
Buyer side fraud, Fraud where the buyer (or someone impersonating one) is the bad actor: stolen cards, account takeover, friendly fraud.
Seller side fraud, Fraud where the seller is the bad actor: non fulfillment, misrepresentation, collusive/self dealing transactions, bust outs.
Bust out, A scheme where a seller onboards, builds up transaction volume (often funded by stolen cards on the buyer side), and cashes out before the pattern is caught.
Reserve, A standing portion of a seller's payouts withheld by the platform as a buffer against future disputes or losses.
Flat reserve, A reserve that withholds a fixed percentage/amount per payout, released after a fixed period.
Rolling reserve, A reserve that continuously withholds a percentage of recent payouts on a moving window, so held funds always cover roughly the platform's recent exposure window.
Risk hold, An event triggered, typically temporary freeze on a specific payout or account pending investigation, distinct from a routine reserve.
First loss capital, Capital (here, the platform's own balance) that absorbs losses before any other party does.
Negative balance, What a connected account owes the platform when losses exceed what's held; developed fully in Lesson 8.

Going deeper.
Compare how the buffer concept here (reserves, risk holds) differs from the escrow concept in Lesson 6: escrow is about when funds are eligible to move under normal conditions; reserves are about how much stays behind even after eligibility, specifically to cover abnormal conditions like fraud.
Notice the parallel to underwriting in traditional lending: a reserve is functionally similar to a lender holding back part of a loan against default risk, the marketplace platform is underwriting its own sellers, whether or not it thinks of the function that way.
Fraud/risk teams in real platforms typically build velocity and pattern based signals (rate of new listings, sudden volume changes, geographic/IP mismatches) on top of the identity data from Lesson 4, identity answers "who," behavior monitoring answers "is this who acting safely."

Check yourself.

Answers
Why does the platform, rather than the buyer or the seller, typically end up holding fraud losses in a marketplace?
Because of payout timing: the platform pays sellers out before disputes have a chance to arrive, and card networks hold the merchant of record (usually the platform) liable for chargebacks. By the time fraud is caught, the money has often already left the platform's control and gone to the seller, who may not be recoverable.
What's the difference between a reserve and a risk hold?
A reserve is a standing, routine withholding of a portion of payouts as an ongoing buffer, usually applied because of an account's general risk profile. A risk hold is an event triggered, typically temporary freeze on a specific payout or account, applied in response to a specific incident, pending investigation.
Why doesn't strong KYC/KYB solve seller side fraud?
KYC/KYB verifies who a seller is at onboarding. It doesn't monitor or prevent a verified, real seller from choosing to defraud buyers, or from drifting into fraudulent behavior after onboarding. Identity verification and ongoing risk/fraud monitoring are separate, complementary controls.
Why is a spike in buyer side chargebacks against one seller often a leading indicator of seller side fraud?
Schemes like bust outs frequently use stolen card funded buyer side transactions to generate the sales volume a seller then cashes out on. So buyer side dispute clusters concentrated on one account are often the earliest visible sign of a seller side scheme, not a set of unrelated buyer problems.
What happens when a loss exceeds what's held in reserve?
The shortfall becomes a negative balance against the seller's connected account, the platform absorbs it directly or tries to recover it against the seller's future earnings, a mechanic covered in full in Lesson 8.

TL;DR.
Marketplaces have two fraud surfaces, buyer side (stolen cards, friendly fraud) and seller side (non fulfillment, collusion, bust outs), and they're not the same problem.
The platform structurally ends up holding fraud losses because payouts often happen before disputes arrive, and the platform is typically the merchant of record liable to the card network.
KYC/KYB (Lesson 4) verifies identity at onboarding; it does not prevent a verified seller from later committing fraud, identity and ongoing risk monitoring are separate controls.
A reserve (flat or rolling) is a standing buffer that withholds part of a seller's payouts as ongoing protection; a risk hold is an event triggered, typically temporary freeze for a specific incident.
Rolling reserves are usually applied selectively to higher risk accounts, sized to roughly cover the platform's realistic dispute/exposure window.
Buyer side dispute spikes on one account are a common early signal of seller side fraud, the two surfaces correlate.
Losses that exceed the reserve become a negative balance against the seller's account (full mechanics in Lesson 8).
Defense is layered: prevention buffers absorption, and the platform's chosen risk appetite determines how much loss lands in that last layer.
This is education, not financial or legal advice, and contains no invented fee amounts, thresholds, or fines, real reserve percentages and hold periods are set by processors/platforms and their terms.


Part 14. Marketplace Money Architecture.

Marketplace Money Architecture.
Zoom out from any single mechanism and draw the whole two sided money system as one liability map, then use it to choose a model for a new marketplace.

Tier: 10/10 Money Movement Architect Lesson handle:

Intuition.

You've spent nine lessons zoomed in: the charge/hold/payout clock, account models, KYC gates, split payments, escrow triggers, payout batches, chargebacks, fraud reserves. Each one taught you a mechanism in isolation. This lesson teaches you nothing new mechanically, it teaches you to hold all of it in your head at once, as one system, so you can answer the question that actually shows up on the job: "we're building a new marketplace, what should the money architecture look like?"

That question has no single right answer. It has a right process: draw where money sits and who is liable for it at every moment between "buyer clicks pay" and "seller can spend the funds," then layer on the two problems that only bite once you're operating in more than one country, multi currency/FX and tax reporting, and the one problem that follows you from the very first line of payment code, PCI scope. The architecture is the sum of decisions you've already learned to make individually, now made together, because they constrain each other. Escrow length affects your reserve needs. Your charge model affects who files 1099s. Your account model affects your PCI scope. None of these are independent choices.

Think of it like designing a building, not learning what a load bearing wall is. You already know what walls, beams, and foundations do. This lesson is the one where someone hands you an empty lot and says "design the building", and the skill is knowing which structural decisions to make first because everything else hangs off them.

What's actually happening.

A marketplace money architecture is the composition of answers to a fixed set of questions, and the questions have a dependency order, some choices lock in others.

The order that actually matters:
Charge model (Lesson 3): who is the merchant of record, the platform, or the seller? This is the first domino. It determines who owns the chargeback liability, who the processor considers its customer, and who is legally on the hook for what gets sold.
Account model (Lesson 3): platform account plus connected accounts, in whatever shape your processor's Connect style product offers. This determines whose balance the money lands in and who has to pass KYC/KYB to unlock payouts (Lesson 4).
Split shape (Lesson 5): single seller per order, or multi seller carts that need application fees split N ways? This determines the complexity of your transfer logic and your reconciliation surface (Lesson 7).
Hold policy (Lesson 6): what triggers release from pending to available balance, time, delivery confirmation, manual review? This determines how long the platform is exposed to reversal risk before money is gone.
Dispute and refund unwind (Lesson 8): once funds are held per (4), what's your clawback path when a paid out seller has a chargeback land? This determines your negative balance and reserve policy.
Risk posture (Lesson 9): reserves, rolling reserves, risk holds, sized against the loss patterns your charge model (1) and hold policy (4) actually expose you to.

Everything below is new material this lesson adds on top of that stack: multi currency/FX, tax reporting, and PCI scope. Then the lesson ends with the liability map, the artifact that ties all nine prior lessons together.

Multi currency and FX.

The moment your buyers and sellers aren't all in the same currency, you introduce a new axis of risk and reconciliation that has nothing to do with fraud or disputes: exchange rate movement between the moment you charge the buyer and the moment you pay the seller.

A few qualitative truths, no invented numbers:
Someone bears FX risk. Either the platform absorbs the spread between buyer currency in and seller currency out (and eats rate movement in the gap), or the processor/payout rail does, or the seller receives a variable amount depending on when the payout clears. Which one happens is a product decision, not a technical default, you have to decide it, not discover it after the fact.
"Charge in the seller's currency" and "charge in the buyer's currency" are different products. If you charge buyers in their local currency for a listing priced in the seller's currency, you need a conversion step before the charge, and you need to decide who's contractually bound by which price if the rate moves between page load and checkout.
Payout currency and hold currency don't have to match charge currency. A connected account can be denominated in a currency different from the one the buyer paid in; that's an extra conversion hop, and it's an extra place reconciliation (Lesson 7) can drift if the FX rate used for internal accounting doesn't match the rate the rail actually applied.
FX fees are usually separate from processing fees. Don't assume your existing net vs gross math (Lesson 2) already accounts for currency conversion cost, it's a distinct line item that needs its own place in the reconciliation ledger.

The practical implication for architecture: if you know at day one that you'll operate multi currency, decide now who absorbs FX risk and where the conversion happens in the flow, because retrofitting it after your charge/split/payout code is written usually means touching every one of those layers.

Tax reporting (1099 shaped).

In the US, when a platform pays sellers who are independent businesses or individuals rather than employees, tax law generally requires reporting those payments to the tax authority above certain thresholds, using forms in the 1099 family, exact form and threshold vary by year, payment type, and jurisdiction, and you should treat this section as pointing at the shape of the obligation, not as tax advice or a source of current numbers.

What matters architecturally:
Reporting responsibility tracks merchant of record. In the model where the platform is merchant of record (Lesson 3), the platform is typically the one with the reporting relationship to the seller and the tax authority, because from the money's perspective the platform paid the seller. In the model where the seller is merchant of record and the platform is a wallet or referrer, the reporting obligation can sit differently, sometimes with the underlying payments processor instead of the platform.
This is why KYC/KYB collects tax ID. Lesson 4's onboarding step, hosted forms collecting legal name, address, tax identification number, exists largely because of this downstream reporting obligation. If you skip collecting it at onboarding, you can't file correctly later, and you can't easily go back and collect it from someone who's already been paid.
Aggregation is per seller, per year, across the whole relationship, not per payout, not per order. That means your reconciliation ledger (Lesson 7) needs to be able to sum every payout to a given connected account over a tax year, which is a very different query shape than "reconcile this batch to its orders."
Multi currency and cross border sellers complicate this further, a seller paid in a foreign currency, or a seller who isn't a US taxpayer at all, may fall under different reporting rules or none of these US specific ones, which is exactly the kind of jurisdiction dependent judgment call that belongs to a tax professional, not to this lesson.

The architectural takeaway: tax reporting isn't a feature you bolt on before year end. It's a downstream consequence of the account model and the KYC data you decided to collect at the very start of the pipeline, so it has to be designed in from lesson 3 and 4's decisions, not from a compliance ticket filed later.

PCI scope minimization.

PCI DSS (the Payment Card Industry Data Security Standard) applies to anyone who stores, processes, or transmits cardholder data. The entire architecture of "platform routes money it doesn't touch" (Lesson 1) has a security scope benefit that's easy to under appreciate: if raw card numbers never pass through your servers, your PCI compliance burden shrinks dramatically.

The pattern, consistent with everything you've learned:
Card collection happens in hosted fields or hosted checkout, iframed or redirected from the processor, exactly the same trust boundary move you learned for KYC/KYB onboarding in Lesson 4. The processor's JS or hosted page collects the card number; your servers only ever see a token or a charge result.
Your servers handle tokens and charge/transfer/payout IDs, never raw PANs (primary account numbers). This is what lets a marketplace platform typically qualify for a much lighter self assessment questionnaire (SAQ) tier than a company that touches raw card data directly, the specific SAQ tier and its requirements are something your processor and a QSA (qualified security assessor) determine for your actual setup, not something to assume from this lesson.
The same minimization logic extends to bank account numbers and identity documents collected during KYC/KYB (Lesson 4), hosted onboarding isn't just a payout compliance convenience, it's the same "don't become the thing attackers want to steal" architecture applied to a second category of sensitive data.
Scope creep is the failure mode. The moment a support tool logs a full card number for "debugging," or a CSV export includes raw account numbers for a manual reconciliation step, you've pulled sensitive data back into your scope and undone the minimization the hosted fields architecture bought you. PCI scope isn't a one time design decision, it's a property you have to keep protecting operationally.

The point isn't "outsource compliance and forget it." It's that the architectural decision to keep sensitive data out of your servers, made once, keeps paying off across cards, bank accounts, and identity documents alike, and every new internal tool or export is a place that decision can quietly get undone.

The workflow (copy this).

Use this as a working session structure for architecting a new marketplace's money flow, or for auditing an existing one.
Name the triangle. Who's the buyer, who's the seller, what does the platform take a cut for? (Lesson 1.) Write down the cut mechanism in one sentence, commission, subscription plus transaction, or something else.
Pick merchant of record. Platform or seller? This is the single decision with the most downstream consequences, chargeback liability, tax reporting relationship, and processing fee burden all flow from it (Lesson 3).
Pick the account/charge model shape your Connect style provider offers that matches (2), and sketch which party's balance the money lands in first.
Decide the onboarding gate. What KYC/KYB tier does a seller need to clear before they can receive a payout, and what capability does that unlock? (Lesson 4.)
Decide the split shape. Single seller per order, or multi seller cart? Sketch the application fee math for one representative order (Lesson 5).
Decide the hold policy. What moves funds from pending to available, time based, event based, manual? State the trigger explicitly (Lesson 6).
Decide the payout schedule and the reconciliation contract. How often do payouts run, and what's the unit you reconcile, a payout, per connected account, back to its constituent orders? (Lesson 7.)
Decide the dispute/refund unwind path. When a paid out seller gets a chargeback, where does the clawback come from, reserve, negative balance, platform absorption? (Lesson 8.)
Size the risk buffer. Given (6) and (8), what reserve or rolling reserve policy actually covers your exposure window? (Lesson 9.)
Layer in currency. Do buyers and sellers share a currency? If not, decide who bears FX risk and where conversion happens, before writing charge code.
Layer in tax reporting. Given (2), who has the reporting relationship to sellers, and does your KYC step (4) already collect what that requires?
Layer in PCI scope. Confirm card data and sensitive KYC data both flow through hosted fields/hosted onboarding, never your servers directly.
Draw the liability map (next section) as the artifact that shows all of the above at once, and stress test it by walking one order through best case, dispute case, and cross border case.

Produce the artifact.

Draw a liability map: at each stage of one order's life, who legally owns the money, who's exposed if something goes wrong, and what state it's in. This is the artifact that proves you can hold the whole system, not just recite the stages.

Takeaway: every arrow in this diagram is a place liability can sit with a different party, and the architecture is the sum of those choices, not any single one of them.

Write the map as a short table alongside the diagram, one row per stage, columns for "who owns the money," "who's exposed to loss," and "what unblocks the next stage." That table is what you'd actually hand to a team building the system, because the diagram shows the shape and the table shows the decisions.
Common misconception: "Once the seller has been paid out, the platform's exposure is over." It's the opposite, payout is the point of maximum platform exposure, because the money has left the platform's control but a chargeback can still arrive afterward (Lesson 8). This is precisely why hold policy, reserves, and payout scheduling all exist: to shrink the window during which money can be both gone and disputed at the same time.

Pitfalls.
Designing the charge model before deciding merchant of record. The charge model is a consequence of who's merchant of record, not an independent choice, pick that first or you'll end up retrofitting liability onto a structure that doesn't fit it.
Treating multi currency as a UI localization problem. It's a money ownership problem: someone bears FX risk, and if you don't decide who at design time, you'll discover the answer by accident during a rate swing.
Assuming KYC data collected for payouts automatically satisfies tax reporting. It's usually close, but "close" isn't "correct", the fields required for identity verification and the fields required for tax filing aren't guaranteed to be identical, and you (with a tax professional) need to confirm they line up.
Believing PCI scope is a one time achievement. A single support tool log line or CSV export containing raw card or bank data can pull you back into full scope even if your checkout flow is architecturally clean. Scope is a property you defend continuously, not a box you check once.
Drawing the liability map only for the happy path. The map is only useful if you walk it through the dispute case and the cross border case too, those are exactly the paths where liability moves to a party who didn't expect it.
Copying a competitor's model without checking your own risk exposure. A charge model or hold policy that's fine for a marketplace with small, low fraud transactions can be badly wrong for one with large ticket or high dispute rate goods, the "right" architecture depends on the loss patterns of your marketplace (Lesson 9), not a generic best practice.
Forgetting that this whole lesson is educational, not a substitute for counsel. Real tax, PCI, and payments liability decisions need a tax professional, a QSA, and legal review of your processor's actual terms, this lesson gives you the shape of the questions, not the authoritative answers.

Terms used.
Merchant of record, the party a card network and issuing bank consider the seller of record for a transaction; carries the primary chargeback and compliance liability. (Lesson 3.)
FX (foreign exchange) risk, exposure to the exchange rate moving between when money is collected in one currency and paid out in another.
1099 shaped reporting, the general pattern of a payer reporting payments made to non employee payees to a tax authority; the specific form and threshold are jurisdiction and year dependent and outside this lesson's scope.
Tax identification number (TIN), the identifier (e.g., SSN or EIN in the US context) collected during KYC/KYB that a payer needs to file tax reporting on a payee.
PCI DSS, Payment Card Industry Data Security Standard; the security standard governing anyone who stores, processes, or transmits cardholder data.
PAN (primary account number), the actual card number; the piece of data hosted fields architecture is designed to keep off your servers.
SAQ (self assessment questionnaire), the tier of PCI compliance questionnaire a business qualifies for, generally lighter for businesses that never touch raw card data directly.
QSA (qualified security assessor), a certified professional who assesses PCI compliance for scopes that require it.
Liability map, this lesson's artifact: a stage by stage accounting of who owns the money and who's exposed to loss at each point in an order's life.
Scope creep (PCI context), the gradual, often accidental expansion of which systems touch sensitive data, undoing prior minimization work.

Going deeper.
Read your specific Connect style provider's documentation on cross border payouts and multi currency accounts, the mechanics (which currencies a connected account can be denominated in, how conversion is priced) vary by provider and change over time, so treat this lesson's qualitative framing as the map and the provider docs as the terrain.
Talk to a tax professional before finalizing any 1099 shaped reporting design for a real marketplace, thresholds, forms, and even which party has the reporting obligation can shift with tax law changes and don't belong in a study guide.
If your marketplace will ever go through a PCI assessment, engage a QSA (or your processor's compliance team) early, SAQ eligibility depends on details of your actual architecture that only a real assessment can confirm.
Revisit Lessons 1 9 once you can draw the liability map cleanly, each rung's mechanism should now visibly slot into one row or one arrow of the map, which is the real test of whether the ladder "clicked" as one system rather than ten separate facts.

Check yourself.
Why does the order of decisions matter, why pick merchant of record before charge model, rather than the other way around?
In multi currency flows, name two different points in the pipeline where an FX conversion could happen, and why the choice matters.
Why does hosted fields card collection reduce PCI scope, and what's a concrete way a team could accidentally undo that reduction?
Why is "payout complete" the point of maximum platform exposure rather than the point where exposure ends?
What's the relationship between the KYC/KYB data collected in onboarding (Lesson 4) and a platform's ability to do 1099 shaped tax reporting later?

Answers
Merchant of record determines who's legally the seller in the transaction, which in turn determines chargeback liability, processing fee burden, and the tax reporting relationship. The charge model is the technical implementation of that legal choice, so deciding it first would mean choosing a technical shape before knowing what liability it needs to carry.
Two examples: (a) before the charge, converting a seller priced listing into the buyer's local currency at checkout; (b) after the split, converting the seller's held balance from the charge currency into the connected account's payout currency. The choice matters because whoever "eats" the conversion, and at what rate, at what moment, determines who bears the risk of the rate moving between those two points.
Hosted fields mean the processor's own iframe or redirect collects the raw card number, so it never touches the platform's servers, which shrinks what falls under the platform's PCI DSS scope. A team can accidentally undo this by logging full card numbers in a support tool, or including raw card/bank data in a CSV export for manual reconciliation.
Because at the moment of payout, the money has left the platform's control (it's in the seller's bank account) but a chargeback can still arrive afterward, forcing a clawback from a party who no longer physically has the money, that's precisely the negative balance and reserve problem from Lesson 8/9.
KYC/KYB onboarding is typically the only point where a platform collects the legal name, address, and tax ID needed for later tax reporting, if that data isn't captured there, it's very hard to retroactively collect from a seller who's already been paid, so the onboarding design has to anticipate the tax reporting need from the start.

TL;DR.
A marketplace money architecture is the composition of decisions from every earlier lesson, made in a dependency order: merchant of record and charge model first, since they determine liability; account model, KYC gate, split shape, hold policy, dispute unwind, and risk buffer follow from that.
Multi currency/FX adds a new axis: someone must explicitly bear exchange rate risk, and conversion can happen at multiple points in the pipeline, decide where before writing charge code.
Tax reporting (1099 shaped) tracks merchant of record and depends entirely on the KYC/KYB data collected at onboarding, this is educational framing, not tax advice, and real thresholds/forms need a tax professional.
PCI scope minimization is the same hosted boundary pattern used for KYC: keep raw card and sensitive identity data off your servers via hosted fields/onboarding, and defend that scope continuously against tools and exports that quietly pull sensitive data back in.
The liability map, who owns the money, who's exposed to loss, and what unblocks the next stage, at every point in an order's life, is the artifact that proves the whole two sided system is held in one picture, not ten separate facts.
The point of maximum platform exposure is right after payout, not before it, funds are gone but disputes can still land.
None of this is financial or legal advice; every number, threshold, and rate mentioned in real design work must come from your actual processor's terms and qualified counsel, not assumption.


Part 15. Debug.

Payments, Marketplaces & Payouts: Debugging at Staff Level.
How a two sided money system fails, how to triage it in the first fifteen minutes, and when a staff engineer stops root causing a money bug and stabilizes instead, because in this domain, every minute of investigation can be a minute of money moving the wrong way.

Debugging a marketplace is not like debugging a service. A crashed service is down and everyone knows it; a broken money flow keeps working, cheerfully paying the wrong party the wrong amount, and the first symptom is often a human, a seller, a support ticket, an auditor, not an alert. The stakes are asymmetric: a read bug shows stale data, a write bug moves real money you may not get back. This playbook assumes the spine from concepts: provider owns money truth, your DB mirrors it, webhooks sync them, reconciliation heals drift, idempotency is load bearing. Almost every bug below is one of those four relationships broken.

How this layer fails.

The characteristic failure modes of a two sided money system, specific to this triangle:
Mirror drift. Your DB and the provider's money truth disagree. A dropped or double processed webhook (Rung 2 sync) leaves your order marked unpaid while the buyer was charged, or paid while the charge failed. This is the single most common class and the least alarming looking, nothing crashes.
Split arithmetic errors. The seller's share, your application fee, and the processor's cut don't add up to the buyer's charge (Rung 5). A cent rounded the wrong way, a fee taken from the wrong party, a multi seller cart that transferred twice to one seller and never to another.
Wrong clock bugs. Charge, hold, and payout are three verbs on three clocks (Rung 2), and the bug is one of them firing at the wrong time, a payout that releases before the escrow condition (Rung 6), a hold that never releases, a reserve that never rolls off.
Stuck funds. Money sitting in pending with no payout, almost always because a connected account regressed into "requirements due" (Rung 4), an expired document, a crossed threshold, a re triggered sanctions check, not because the payout engine broke.
Clawback into empty. A dispute or chargeback after payout (Rung 8) tries to reverse money the seller already withdrew, driving the connected account negative. The failure isn't the reversal, it's that there's nothing to reverse from, and the liability lands somewhere you may not have planned.
Reconciliation shortfall. The totals don't tie out: the sum of what you believe you owe sellers doesn't match money truth's balance (Rung 7). This is drift that accumulated silently until a number failed to match.
Refund order errors. A refund across a split unwinds the seller's share and your application fee in the wrong order or not at all (Rung 8), leaving the platform having refunded the buyer out of its own pocket while the seller keeps their share.

The triage sequence, the first fifteen minutes.

Order matters here, and the order is not arbitrary. You are trying to answer one question before all others: is money currently moving wrongly, or has it already moved wrongly and stopped? The first controls whether you mitigate immediately; everything else is diagnosis.
Blast radius and direction, is money still flowing wrong right now? First look: is this one account or many, and is the bad behavior ongoing or finished? A one off historical discrepancy on one seller is a diagnosis job. A pattern firing on every new order is an ongoing leak, you jump to mitigation (see the last section) before you finish understanding it. You look here first because in a money system the cost of the bug grows every minute it runs.
Money truth vs mirror, who's actually wrong? Second look: open the provider dashboard for the affected object and compare it to your DB. This single comparison forks the entire investigation. If the provider is right and your DB is stale, it's a sync bug, go to the webhook log, and no money is actually lost, which downgrades the urgency. If the provider itself shows the wrong money movement, it's a real money bug, your code told the provider to do the wrong thing, and the urgency stays maximal. You do this second because it tells you which of two completely different investigations you're in.
The event trail, what did we tell the provider, and what did it tell us? Third look: walk the event history on the object and your own webhook ingestion log side by side. For a sync bug, you're hunting the dropped, doubled, or out of order event. For a real money bug, you're finding the request your code sent that moved the money, and the business event that triggered it. You look here third because by now you know which trail to read.

The discipline: resist the instinct to open your application code first. In a mirror drift bug, the most common kind, your code is innocent and the bug is a missed message. Reading code first sends you debugging logic that was never wrong.

Localizing the fault, cutting the search space.

The domain gives you natural bisection lines. Use them to halve the problem instead of reading everything:
Bisect by clock. A wrong amount or timing bug lives in exactly one of charge, hold, or payout. Ask which verb is wrong: did the buyer get charged the right amount (charge is clean), did the funds sit for the right window (hold is clean), did the right net leave for the seller (payout is clean)? The first verb that's wrong is your half. This collapses a vague "the money is off" into a specific stage.
Bisect by party. Is the buyer's side wrong, the seller's side wrong, or the platform's cut wrong? The Rung 5 arithmetic has three pockets; check which pocket holds the wrong amount and you've eliminated two thirds of the code.
Bisect by the money truth/mirror line. Established in triage but worth repeating as a bisection tool: the provider is either right or wrong. Right provider halves you into sync/webhook code; wrong provider halves you into your money movement code. These two halves share almost no lines.
Bisect by time via reconciliation. If reconciliation has been running, its history tells you when drift began. Bisect the timeline: find the first reconciliation run that failed to tie out, and the change or event just before it is your suspect. This is why scheduled reconciliation is a debugging tool, not just a safety net.
Bisect by account scope. One account wrong points at that account's state, its requirements, its reserve, its Connect configuration. Many accounts wrong points at shared code or a shared config change. The count of affected sellers is itself a bisection.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:

The clawback into negative balance race (Rung 8). A chargeback lands after the seller has withdrawn. The money to reverse isn't there. The nightmare is that this is a timing problem you can't fix reactively, by the time you see it, the funds are gone. Cornering it is proactive: you use test clocks to simulate "dispute the day after payout, balance already empty" before production, and you decide in advance whose balance eats it and what your reserve policy (Rung 9) holds back. At incident time, the only move is recovery mechanics; the actual fix was a design decision made months earlier.

The double transfer heisenbug. A webhook redelivers, a queue message duplicates, or a retry fires, and a seller gets paid twice. It's a heisenbug because it only appears under retry conditions you can't easily reproduce, and it self heals in logs that don't record the duplicate. You corner it with idempotency keys derived from the business event, so the second transfer collapses into the first, and you prove it's cornered by finding the duplicate in the event log and confirming your handler returned the original result instead of moving money again.

The rounding drift shortfall. Split arithmetic rounds a fraction of a cent per transaction; across a million transactions the platform is short by real money, or a seller is. It's a prod only bug, invisible at test volumes, and it presents as a reconciliation shortfall that grows. Corner it by reconciling against the balance transaction ledger (the settled net, not your computed net) and finding the systematic gap; the fix is deciding explicitly who absorbs the sub cent remainder, per Rung 5.

The stale mirror phantom. Support swears an order is unpaid; the buyer swears they were charged. Both are right: the charge succeeded at the provider and the confirming webhook never landed, so your DB still says unpaid. It looks like a money bug and is actually a sync bug. Corner it by going to money truth first (triage step 2), the dashboard shows the charge, then replaying the dropped event through an idempotent handler to heal the mirror. Never hand edit the DB to "fix" it; that creates new drift the next reconciliation flags.

The requirements regression stall. A seller was getting paid for months, then payouts silently stopped. No code changed. A document expired or a volume threshold tripped a fresh KYB check (Rung 4) and the account fell back to "requirements due." It's a nightmare because engineers look for a payout engine bug that isn't there. Corner it by checking the requirements inspector before the payout code, verification is an ongoing state, and the "bug" is an account that regressed, resolved by getting the seller to satisfy the new requirement, not by patching anything.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The seller's payout is wrong" becomes blame the payout engine. Usually it's not the engine; it's a deduction the seller didn't see, a refund from last week, a rolling reserve, a processing fee, a prior negative balance netting out. The balance transaction ledger shows the real composition. The payout amount is a symptom of everything upstream, not a bug in the payout itself.
"Our numbers are off" becomes blame our code. Frequently the provider is right and your mirror is stale, a sync bug wearing a money bug costume. Check money truth before you touch a line of your own logic.
"Funds are stuck" becomes blame the payout scheduler. Far more often the account is payout ineligible (requirements due), so the scheduler is correctly refusing to move money. The scheduler looks broken because it's doing exactly the right thing.
"The buyer was double charged" becomes blame our charge code. Sometimes it's an authorization the bank held plus the actual capture, or a pending that will drop, not two real charges. Confirm two settled charges in the ledger before you go hunting a duplicate request bug.
"A dispute means fraud" becomes blame the buyer. Some disputes are friendly fraud or a confused legitimate buyer, and some are the seller's fault (undelivered goods). Diagnosing "fraud" too early sends you building buyer defenses when the real problem is a bad seller (Rung 9), remember the same account can be victim one day and fraudster the next.
"Reconciliation failed becomes something broke today." The drift may have started weeks ago and only now crossed a threshold that fails the match. Bisect the reconciliation history for the first failure, not today's.

When to stop debugging.

A staff engineer knows that in a money system, root causing and bleeding are sometimes the same activity. You stop investigating and stabilize when:
The bug is actively moving money the wrong way. An ongoing leak, every new order mis splitting, every payout over releasing, is not a puzzle to solve live. You stop the flow first: pause the affected payout path, flip the feature flag, or halt the risk holdable accounts, accepting delayed but correct over fast but wrong. Sellers tolerate a payout delay; they do not tolerate a clawback of money they already spent.
You can mitigate without knowing root cause. If pausing payouts for the affected cohort stops the damage, do that now and root cause after. The classic marketplace mitigation is a payout hold, funds keep accruing correctly in pending, nothing leaves wrongly, and you've bought unlimited debugging time with zero additional loss. Holding money is reversible; a wrong payout often isn't.
The exposure is growing faster than your understanding. If the dollar amount at risk is climbing and your hypotheses aren't converging, stabilize. Rolling back the last deploy that touched money movement is almost always safe and almost always faster than finishing the diagnosis.

Preserve evidence while you stabilize. Mitigation must not destroy the trail:
Never hand edit the database to make a number look right. It desyncs you from money truth and manufactures fresh drift. Heal the mirror by replaying events through idempotent handlers, which leaves an auditable path.
Snapshot before you pause. Capture the current provider object states, the event log around the incident, and the reconciliation output before you change anything, so the post mortem can reconstruct what happened.
Hold, don't reverse, when unsure. A payout hold is reversible and evidence preserving; a hasty reversal or refund moves more money and can compound the problem. When you don't yet know whose money it is, the safe state is stopped, not undone.
Log the mitigation as its own event. Record what you paused, when, and why, so the recovery and the reconciliation both know the pause was intentional and not a new bug.

The judgment, in one line: in a money system you optimize for not losing more money, not for fastest root cause, and a payout you haven't sent yet is the cheapest bug in the domain to fix.

See also.
Tools, the instruments these investigations run on.
The route up (concepts), the ten rungs behind every failure mode above.
Billing & Subscriptions, the one sided spine; mirror drift and idempotency start there.
Webhooks, the sync channel where most drift bugs live.
Incident Response, the general mitigate first discipline this domain specializes.


Part 16. Tools.

Payments, Marketplaces & Payouts: Tools.
The staff engineer's instrument panel for a two sided money system, the small set of tools that let you point at any dollar in flight and say who owns it, who's liable, and when it moves next.

Most of the tools here are not command line utilities. In a marketplace the "instruments" are a handful of ledgers, event logs, simulators, and one drawing you keep on the wall. The tutorial teaches you the provider's SDK. This page is about what a staff engineer actually reaches for when a seller emails "why is my deposit $47 short" or a buyer disputes a charge you paid out three weeks ago. The spine from concepts holds the whole time: the provider owns money truth, your DB mirrors it, webhooks sync them, reconciliation heals drift. Every tool below is a way of interrogating one of those four things.

The toolbox at a glance.

Core tools, deeply.

Provider dashboard (the Connect view).

What it is. The provider's own window onto money truth, every charge, transfer, application fee, payout, dispute, and connected account, as the system of record sees them. In a marketplace it has a second dimension billing never had: you can pivot from the platform balance down into any individual connected account and see that seller's world.

How a staff engineer actually uses it. Not as a browsing tool, as a tie breaker. When your database says one thing and a human says another, the dashboard is the referee, because it is the money. The move is to resist debugging in your own code first; open the dashboard, find the object, and read its actual state and its event history. Half of "our system is broken" turns out to be "our mirror is stale and the dashboard was right all along," which reclassifies the whole investigation from a money bug to a sync bug.

Power move. Follow the object graph by ID instead of by search. A payout links to the balance transactions it bundled; each balance transaction links back to a charge, transfer, or fee; a charge links to its disputes and refunds; a transfer links to its destination account. Starting from any one object and walking the links reconstructs an entire order's money story without guessing.

Blind spot. It shows you the provider's truth, never your intent. It cannot tell you what your code meant to do, which webhook you dropped, or why your DB says the order shipped. It answers "what is true of the money," never "what did we believe and why did we act."

The balance transaction ledger.

What it is. The line item truth underneath every balance and every payout: one row per movement, a charge, a processing fee, an application fee, a transfer, a refund, a dispute debit, an adjustment. A payout is a batch of these rows, net of the deductions. This is the ledger Rung 7 is built on.

How a staff engineer actually uses it. To reopen the sealed envelope. A seller's payout is a single number to them and a sum of dozens of rows to you. When they ask why a deposit is what it is, you pull the balance transactions that composed that payout, group them by type, and the answer falls out: this much in sales, minus this much in processing fees, minus your application fee, minus a refund from last week, minus a rolling reserve hold. You never argue about the number, you itemize it.

Power move. Reconcile against this ledger, not against charges. Charges tell you what came in; the balance transaction ledger tells you what actually settled net of everything, which is the only figure that matches the seller's bank statement. Matching payouts to orders through this ledger is what makes "every cent has a name" true instead of aspirational.

Blind spot. It is a financial ledger, not a causal one. It shows that a reserve was held or a transfer reversed, it does not tell you which risk rule fired or which dispute triggered the reversal. It's the "what," never the "why fired."

The webhook / event log.

What it is. The provider's record of every event it emitted and, if you instrument it, your record of whether you received and processed each one. This is the sync channel of the spine made inspectable.

How a staff engineer actually uses it. As the first place to look when the dashboard and your DB disagree. That disagreement is almost always a webhook you dropped, processed out of order, or handled non idempotently. You line up the event stream against your own processing log and find the gap: the event the provider swears it sent and your handler has no trace of, or the one you processed twice. The provider's event log plus your ingestion log together localize the fault to a single missed or double applied message.

Power move. Treat webhook replay as a first class recovery tool, not an emergency. When you find a dropped event, re delivering it through an idempotent handler heals the mirror without hand editing your database, which you should almost never do, because hand edits desync you from money truth in a way the next reconciliation run will flag as new drift.

Blind spot. Events tell you the provider tried to notify you; they cannot prove your handler's side effects completed. An event marked delivered and a database row that never updated both point at the same bug, a handler that acknowledged before it finished, and the event log alone can't see that half.

Connected account requirements inspector.

What it is. The machine readable gate from Rung 4: the structured list of what a connected account still owes before it can receive payouts, identity documents, tax ID, beneficial owners, a verified bank account, and which capabilities are consequently enabled or disabled.

How a staff engineer actually uses it. As the definitive answer to "why is this seller's money stuck." A seller with funds sitting in pending and no payout is almost never a payout engine bug; it's an account that fell back into "requirements due", a document expired, a threshold was crossed, a sanctions re check triggered. You read the requirements state before you touch any payout code, because verification is an ongoing state, not a one time checkbox, and an account can silently regress.

Power move. Wire the requirements state into your own seller facing UI and alerting before it blocks a payout. The requirements object usually distinguishes what's due now from what will become due at a future threshold, surfacing the future set turns a payout day emergency into a routine "please upload this" nudge weeks ahead.

Blind spot. It tells you what's missing, not why a submission was rejected by the underlying verification. "Document required" and "document received but not accepted" can look similar from the outside; resolving the second often means the provider's support, not your code.

Test clocks / time simulation.

What it is. The provider's mechanism for advancing a test mode account's clock so time dependent behavior, payout schedules, hold windows, reserve releases, dispute deadlines, happens on demand instead of over real weeks.

How a staff engineer actually uses it. To make the three clocks of Rung 2 visible before production does. Charge, hold, and payout happen on separate timelines, and most schedule bugs only appear when those timelines interact, a payout that fires before an escrow release, a reserve that never rolls off. You script the scenario, advance the clock, and watch the sequence, rather than shipping a payout policy you've only reasoned about on paper.

Power move. Simulate the adversarial timeline, not the happy one: buyer disputes the day after payout, seller's balance already emptied. That's the Rung 8 clawback into negative balance case, and it's the one you most want to have watched happen in test before it happens in prod.

Blind spot. It simulates the passage of time and the provider's scheduled behavior, it does not simulate real bank rails, real card network dispute timing, or real ACH return delays. It's a clock, not a bank.

Idempotency keys.

What it is. The load bearing discipline inherited from the billing guide: a caller supplied key that lets you retry a money moving request safely, because the provider returns the original result instead of doing it twice.

How a staff engineer actually uses it. As a design constraint on every write that moves money, charge, transfer, refund, payout trigger, not a patch added after a double charge incident. The rule of thumb: any operation that would be a disaster to run twice gets a deterministic key derived from the business event (this order, this transfer), so a network retry, a redelivered webhook, or a duplicate queue message collapses to one movement.

Power move. Extend the same thinking to your own internal steps, not just the provider call. If your handler transfers to a seller and then writes a local row, both need to be replay safe together, or a retry that succeeds at the provider and fails locally leaves you paying twice on the next attempt.

Blind spot. Idempotency protects against duplicate execution; it does nothing about wrong intent. A perfectly idempotent transfer of the wrong amount to the wrong account executes exactly once, wrongly.

The funds flow / liability map.

What it is. Not software, a diagram. The single most useful artifact in this domain (Rung 2, Rung 10): the drawing of money coming in one corner of the triangle, being split, held, and routed out another, annotated with who is liable at each stage under the Connect model you chose at Rung 3.

How a staff engineer actually uses it. As the shared mental model that keeps a room honest. When someone proposes a change, a new hold policy, a faster payout, a different fee split, you trace the proposal on the map and watch where liability moves. Most bad marketplace decisions are invisible in code and obvious on the map: "so in this version, we've paid the seller before the dispute window closes." It's also the fastest onboarding tool you have for a new engineer.

Power move. Keep a per Connect model version. The liability map for direct on seller charges is a different picture from separate charge then transfer, and having both side by side makes the Rung 3 tradeoff, whose name is on the receipt, who eats the dispute, a picture instead of an argument.

Blind spot. It's a model, and models lie by omission. It shows the paths you drew; it won't warn you about the currency conversion, the tax obligation, or the edge case you didn't think to draw. Trust it for structure, never for completeness.

Choosing under pressure.

"A seller says their payout is wrong." Balance transaction ledger first. Pull the transactions that composed that specific payout, group by type, and itemize. Do not open your own code until the provider's own math disagrees with the seller, which is rare.

"Our dashboard and our database disagree." Webhook/event log first. This is a sync bug until proven otherwise. Find the dropped, doubled, or out of order event; replay it through an idempotent handler; let reconciliation confirm the mirror healed. Reach for your DB writes last and reluctantly.

"A seller's funds are stuck in pending." Requirements inspector first. Verification regressed far more often than the payout engine broke. Confirm the account is actually payout eligible before you suspect a single line of scheduling code.

"A disputed charge is clawing back money we already paid out." Liability map first, then the ledger. The map tells you whose balance the reversal lands on under your model; the ledger tells you whether that balance can cover it. Together they tell you whether you're about to drive a connected account negative, the real emergency of Rung 8.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. In a money system the cost of missing instrumentation is not a slow debug, it's an unanswerable question in front of a seller or an auditor. Configure these before you need them:
A correlation ID that spans charge becomes split becomes hold becomes transfer becomes payout. One order touches many provider objects on many clocks. If you can't join them by a single business ID in your logs, every incident starts with a reconstruction project. Thread the ID through from the buyer's checkout to the seller's deposit.
Idempotency keys on every money write from day one. Retrofitting them after the first double charge means auditing history to find the damage. They're cheapest when they're a convention, not a fix.
Webhook ingestion logging with received vs processed as distinct facts. Record that you received an event separately from that you finished handling it. The gap between those two is where dropped side effect bugs hide, and you can only see the gap if you logged both halves.
Reconciliation running on a schedule, with per connected account granularity. Reconciliation you turn on during an incident tells you today's drift; reconciliation that's been running tells you when drift started, which is the actual diagnostic. Scope it per seller so a shortfall points at an account, not just a total.
Requirements state monitoring pushed ahead of the payout date. Alert on accounts drifting toward "requirements due" before a payout fails, so verification regressions surface as nudges, not emergencies.
A liability map checked into the repo, next to the code. Stale on the wall is worse than absent. Keep it in version control so it changes when the money flow changes, and so a reviewer can diff the money alongside the diff of the code.

See also.
Debugging at Staff Level, the playbook for when these instruments show something wrong.
The route up (concepts), the ten rungs these tools serve.
Billing & Subscriptions, the one sided spine this guide builds on.
Webhooks, the sync channel, deep.


Part 17. Dictionary.

Payments, Marketplaces & Payouts, Dictionary.

1099 K, A US tax form a payment platform must file (and send to sellers) reporting the gross amount of payments processed for that seller in a year, once IRS thresholds are met. It reports gross volume, not profit, the seller still nets out fees and refunds themselves.

AML (Anti Money Laundering), The body of laws and internal controls aimed at preventing criminals from disguising illegally obtained money as legitimate funds flowing through the platform. In practice it drives KYC/KYB checks, transaction monitoring, and suspicious activity reporting.

account takeover, Fraud where an attacker gains unauthorized control of a legitimate buyer's or seller's account (via stolen credentials, etc.) and uses it to steal funds, place fraudulent orders, or redirect payouts.

application fee, The cut a platform takes from a payment processed through a connected account, collected on top of (or as a portion of) the charge. Functionally the platform's take rate expressed as an actual transaction line item.

available balance, The portion of an account's funds that has cleared any hold period and is eligible to be paid out right now, as opposed to funds still pending.

balance transaction, A single ledger entry recording one event's effect on a balance, a charge, a fee, a refund, a payout, an adjustment, each with its own amount, currency, and net effect. The balance is the sum of its balance transactions.

beneficial owner, An individual who ultimately owns or controls a business entity (typically above a percentage threshold, e.g. 25%), even if not the named legal signer. KYB requires identifying beneficial owners to prevent hiding real ownership behind shell entities.

buyer, The party purchasing goods or services on a marketplace; the source of funds in a transaction.

capabilities, The specific payment functions (e.g. card charges, transfers, payouts) that a connected account has been approved and enabled for. An account can have a subset of capabilities active while others remain pending or requested.

charge, The core transaction event where money is taken from a buyer's payment method. A charge may later be linked to fees, transfers, refunds, and disputes.

chargeback, A forced reversal of a card payment initiated by the buyer's card issuing bank (often after the cardholder disputes the transaction), pulling funds back from the merchant. Distinct from a merchant initiated refund.

clawback, The platform or processor reclaiming funds already paid out to a seller, typically because of a chargeback, refund, or fraud discovered after payout, often resulting in a negative balance if the seller has no available funds to cover it.

collusion, Fraud where two or more parties (e.g. a buyer and seller, or multiple fake seller accounts) coordinate to exploit the platform, for example fake transactions to generate payouts, or arranged disputes to extract refunds.

connected account, An individual seller's or merchant's account within a platform's payments system (e.g. a Stripe Connect account), through which their transactions, balances, and payouts are tracked, separate from the platform's own account.

cross border payout, Sending payout funds to a seller whose bank account is in a different country than the platform's operating currency, which typically involves FX conversion, additional compliance checks, and sometimes different payout rails or timing.

destination charge, A charge model where the buyer's payment is charged to the platform's account, and the platform immediately routes (transfers) the seller's portion to the connected account, letting the platform control checkout and hold primary liability for the charge.

direct charge, A charge model where the payment is charged directly to the connected account (the seller), with the platform only taking an application fee on top. The seller, not the platform, is the merchant of record and bears direct liability for that charge.

dispute, The formal process triggered by a chargeback, where the merchant can contest the cardholder's claim by submitting evidence; "dispute" is often used interchangeably with "chargeback" though technically it's the resolution process around one.

dispute window, The time period during which a buyer can file a dispute/chargeback on a transaction, and separately the time period the merchant has to respond with evidence once one is filed. Windows vary by card network and dispute reason.

escrow, Holding funds from a transaction in a neutral, restricted state, not yet released to the seller, until some condition is met (e.g. delivery confirmation, dispute window closing), reducing risk for one or both parties.

evidence, The documentation (receipts, tracking numbers, communication logs, signed agreements) a merchant submits during representment to prove a disputed charge was legitimate.

friendly fraud, A chargeback filed by a genuine buyer who did receive the goods/services but disputes the charge anyway (falsely claiming non receipt, unauthorized use, or dissatisfaction) to get a refund outside the merchant's normal process.

funds flow, The end to end path money takes through a system: from buyer's payment method, through the platform/processor, split among fees and seller shares, into holds/balances, and out via payout, the overall map of who gets what, when.

FX / foreign exchange, The conversion of money from one currency to another, which happens whenever a buyer pays in one currency but the seller is paid out in another, typically at a rate that includes a margin/spread.

gross vs net, Gross is the total transaction amount before any deductions; net is what remains after subtracting fees, refunds, and other deductions. A seller's payout is a net figure derived from gross sales.

hold, A temporary restriction preventing funds from being included in the available balance or paid out, imposed for reasons like new account risk, high dispute rates, or large/unusual transactions.

hosted checkout, A payment page hosted and secured by the processor/platform rather than the merchant's own servers, so sensitive card data never touches the merchant's infrastructure, reducing PCI scope for the merchant.

hosted onboarding, A pre built, processor hosted flow that collects a seller's identity, business, and bank details (for KYC/KYB and payout setup) without the platform having to build or store that sensitive data itself.

identity verification, The process of confirming a person is who they claim to be, typically via government ID, selfie match, or database checks, as part of KYC.

intermediary, A party sitting between the buyer and the ultimate seller in a funds flow, most commonly the platform/marketplace itself, which processes payment before routing it onward.

KYB (Know Your Business), Verification of a business entity's legitimacy, registration, ownership structure, beneficial owners, address, before onboarding it as a connected account/merchant.

KYC (Know Your Customer), Verification of an individual's identity before letting them transact meaningfully on the platform, typically required by regulation for anyone receiving payouts.

ledger, The authoritative record of every financial event (charges, fees, transfers, refunds, payouts) and their running effect on balances, used for accounting and reconciliation.

liability map, A reference showing, for a given charge type or flow (direct charge, destination charge, etc.), which party, platform or seller, is legally and financially responsible for chargebacks, refunds, and compliance on that transaction.

marketplace, A platform that connects multiple independent buyers and sellers and facilitates transactions between them, typically taking a fee, without itself owning the goods/services being sold.

merchant of record, The legal entity that appears on the buyer's statement, is responsible for the transaction to the card networks, and bears primary liability for chargebacks and refunds on that charge, may be the platform or the individual seller depending on the charge model.

merchant / seller, See seller / merchant.

multi currency, The ability of a payment system to accept, process, or pay out in more than one currency, requiring handling of FX conversion and per currency balances.

multi seller cart, A single checkout containing items from more than one seller, requiring the payment to be split (via split payments/transfers) among multiple connected accounts after a single buyer charge.

negative balance, When a connected account's balance goes below zero, usually because refunds, chargebacks, or clawbacks exceeded the account's available funds, the platform typically recovers this from future sales or a reserve.

on behalf of, A parameter/setting where a platform processes a charge but designates a connected account as the effective party for purposes like statement descriptor, payout timing rules, or country specific requirements, without that account being the direct charge target.

partial refund, A refund of less than the full charge amount, leaving the buyer charged (and the seller credited) for the remainder.

payout, The transfer of a seller's or merchant's available balance from the platform/processor out to their external bank account.

payout schedule, The cadence (e.g. daily, weekly, manual) on which a connected account's available balance is automatically paid out.

PCI DSS (Payment Card Industry Data Security Standard), The security standard that any entity storing, processing, or transmitting cardholder data must comply with, covering encryption, access control, and network security.

PCI scope, The subset of a merchant's systems that fall under PCI DSS requirements because they touch raw card data; using hosted checkout or tokenization shrinks this scope significantly.

pending balance, The portion of an account's funds from recent transactions that have not yet cleared their hold period and so are not yet available for payout.

platform account, The marketplace's own top level account within the payments system, under which all connected (seller) accounts sit, and through which platform level fees and settings flow.

presentment currency, The currency the buyer sees and is charged in at checkout, which may differ from the currency the seller is ultimately settled/paid out in.

reconciliation, The process of matching a platform's internal ledger against external records (processor reports, bank statements) to confirm every transaction, fee, and payout is accounted for and balances agree.

refund, Returning some or all of a charge's funds back to the buyer, initiated by the merchant or platform (as opposed to a chargeback, which the buyer's bank forces).

representment, The merchant's formal act of contesting a dispute by submitting evidence back to the card network/issuer, attempting to overturn the chargeback and reclaim the funds.

reserve, Funds a platform withholds from a seller's balance (a fixed amount or percentage) as a buffer against future refunds, chargebacks, or losses, rather than paying out the full available balance.

risk hold, A hold placed specifically because a transaction, account, or pattern of activity was flagged as elevated risk (unusual volume, high dispute rate, new account, etc.).

rolling reserve, A reserve structure where a percentage of each transaction is held back for a fixed period (e.g. 90 days) on a rolling basis, so at any time some recent slice of revenue is withheld while older slices release.

sales tax / VAT, Consumption taxes collected on a sale, sales tax (US, collected at point of sale by jurisdiction) or VAT (value added tax, common outside the US, collected at each stage of production/sale), that a marketplace may need to calculate, collect, and remit depending on where it operates and who is legally responsible.

sanctions screening, Checking buyers, sellers, and transactions against government sanctions/watchlists (e.g. OFAC) to ensure the platform isn't transacting with prohibited individuals, entities, or countries.

seller / merchant, The party providing goods or services and receiving payment (net of fees) on a marketplace; the destination of funds in a transaction.

separate charges and transfers, A funds flow pattern where the charge to the buyer and the transfer of funds to the seller's connected account are two distinct, independently timed operations, rather than being bundled into one destination charge, giving the platform more control over timing and splitting.

settlement, The point at which a transaction's funds are actually finalized and moved between the parties' financial institutions, as opposed to authorization, which just reserves the funds.

settlement currency, The currency in which a seller's balance is actually held and paid out, which the platform converts to via FX if it differs from the presentment currency.

split payment, Dividing a single transaction's proceeds among multiple recipients (e.g. platform fee + one or more sellers) according to defined shares.

take rate, The percentage (or flat fee) of a transaction's value that the platform keeps as its own revenue.

TIN / tax ID, Taxpayer Identification Number, a government issued identifier (SSN, EIN, etc.) collected from sellers for tax reporting purposes, such as issuing a 1099 K.

tax reporting, A platform's obligation to track and report sellers' transaction volumes to tax authorities and to the sellers themselves, most commonly via forms like the 1099 K.

tokenization, Replacing sensitive card data with a non sensitive substitute token that can be used to reference the original data for future transactions, without the merchant ever storing the real card number, a key tool for reducing PCI scope.

transaction laundering, A fraud scheme where a bad actor processes payments for an illegal or undisclosed business by routing them through a legitimate looking merchant account, hiding the true nature of the transactions from the processor.

transfer, Moving funds from the platform's balance to a connected account's balance (or between accounts), distinct from a charge (which pulls funds from a buyer) or a payout (which sends funds to an external bank).

transfer group, An identifier used to tag a charge and its related transfers together, so a platform can track and reconcile which transfers correspond to which original charge, especially useful in multi seller cart splits.

VAT, See sales tax / VAT.
