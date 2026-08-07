# Payments, Marketplaces & Payouts — The High-Level Lesson

> This is a standalone mini-course, not a table of contents. Read it top to bottom and you have the whole ladder — the vocabulary, the mechanisms, and the one rule that resolves most marketplace-money arguments: **a marketplace never really owns the money it moves — it routes funds from a buyer to a seller, takes a cut, verifies both parties, and carries the liability for the gap in time between money-in and money-out.** That time gap is where escrow, disputes, fraud, and reserves all live. This guide assumes the companion Billing guide's spine (provider owns money-truth, your database owns access-truth, webhooks sync them, reconciliation heals drift) and builds the *two-sided* case on top of it. This is EDUCATION, not financial or legal advice. Every fee, rate, reserve percentage, payout delay, and tax threshold in this document is described structurally — real numbers come from your provider's dashboard, your compliance team, and your accountant, never from a study guide. Ten parts, one per rung, each self-contained enough to answer out loud.

---

## Part 1 — Marketplace Mapper: Two-Sided Money

**The Handle:** *Billing is a line between you and a customer; a marketplace is a triangle — money comes in one corner, goes out another, and your job is to route it, prove the corners are real, and hold the bag in the middle.*

### The mechanism

One-sided billing has two parties and one relationship: a customer pays a business, and the business keeps the money. It owns every dollar that lands in its account — it can spend it, refund it, argue about it, because it's the business's own money for the business's own product. A marketplace breaks that shape. Instead of a line between payer and payee, you get a triangle: a buyer pays the platform, and the platform is now holding money that isn't fully its own, because most of it economically belongs to a seller who actually provided the goods or service. The platform has to route that money onward, minus whatever fee it's entitled to keep.

That's the single structural fact everything else in this guide falls out of: **the platform's bank balance, at any given moment, contains money it does not own.** In billing, "money in our account" and "our revenue" are nearly the same thing. In a marketplace, "money in our account" is mostly other people's money in transit, and only a thin slice — the platform's cut, or take rate — is actually revenue. Get sloppy about that distinction and you'll eventually treat seller money as your own revenue, or fail to keep enough cash on hand to cover refunds and clawbacks, or lose track of whose money funds a chargeback once the seller has already spent theirs.

Two money legs exist where billing only had one: buyer-to-platform (which looks like ordinary billing — a card gets charged, a processor is involved) and platform-to-seller (the leg that doesn't exist at all in one-sided billing). The platform is not a party to the underlying deal — it didn't make the honey, build the app, or drive the car — but it is a party to both money movements. It's worth being precise about what makes this "two-sided," too: having buyer and seller *user roles* in your product isn't the same as having two-sided *money*. A classified-ads site where payment happens off-platform has two-sided product but zero-sided money — the platform never becomes a financial intermediary. Two-sided money specifically means the platform is in the payment path for both legs, collecting from the buyer and responsible for getting funds to the seller. That responsibility is what creates everything downstream: holds, payouts, KYC, disputes, reserves.

The platform's fee is the only piece of money in the whole triangle that is unambiguously its own revenue — compensation for doing the work of routing: running checkout, verifying identity, handling disputes, providing trust and discovery. Everything else passing through the platform's accounts is a liability it owes out, not an asset it can spend.

### Worked example

A farmers'-market app connects shoppers with local beekeepers. A shopper pays $30 for a jar of honey. That $30 is not the app's money — it belongs to the beekeeper who showed up and listed the honey. The app's job is to make the transaction possible (checkout, trust, dispute handling) and take a small cut, say $3, before passing the remaining $27 to the beekeeper. If the app's finance team books that $30 charge as revenue the moment it lands, they've made the classic mistake: only $3 is revenue, and $27 is a liability sitting in the app's account until it's paid out. If the honey never arrives, the shopper's instinct is to blame the app — even though the app never touched a single bee — because the app is who they paid.

### Self-quiz

1. What structurally distinguishes a marketplace's money flow from one-sided billing's money flow?
2. Why isn't having "buyer" and "seller" user roles in your product enough to call it two-sided *money*?
3. In the buyer-platform-seller triangle, which piece of money is unambiguously the platform's own revenue, and why does that matter for how the platform should account for the rest of what it holds?

---

## Part 2 — Flow Tracer: Charge, Hold, Payout

**The Handle:** *Charge, hold, payout — three verbs on three clocks. Most marketplace bugs are one verb happening at the wrong time, or someone assuming two of them are the same event.*

### The mechanism

In billing, money moves in one direction on one clock: the customer pays, you keep it, done. In a marketplace, money passes through the platform on its way to someone else, and that changes everything about timing. A buyer's card gets charged the moment they check out — synchronous, done in seconds. But the seller doesn't get their cut the instant the charge clears. They get paid on some later schedule, after the platform has had a chance to see whether the order actually went fine. If the buyer disputes the charge, or the order gets refunded, the platform needs to be able to unwind that money *before* it's irreversibly sent out the door.

That gap between "money came in" and "money went out" is a deliberate design choice, not an accident. The mental model: **charge**, **hold**, and **payout** are three separable steps, each with its own trigger, its own clock, and its own failure modes. Charge is the buyer's payment method being debited — synchronous, like ordinary billing. Hold is a *state* on a ledger, not a physical vault: the money sits, tracked as belonging to a specific seller account, not yet eligible for payout, for anywhere from seconds to weeks. Payout is the money actually leaving the platform's control for the seller's bank account, on a schedule, usually batched with many other charges.

The hold step exists because of problems that only show up *after* the charge: a card-network dispute can arrive days or weeks later; orders get canceled or never delivered; some charges warrant a manual fraud-review window; a seller who hasn't finished identity verification isn't payout-eligible regardless of dispute risk. Every day of hold is a day the platform can still act cheaply — reverse a pending or available balance for free. Once payout happens, reversing the seller's side becomes a *clawback*: asking someone for money back, which is far harder than simply not sending it.

Money in the hold lives in one of a few states: **pending** (charge succeeded, hold hasn't cleared), **available** (hold cleared, eligible for the next payout), or **paid out** (actually transferred — the only state where money has left the platform's control). A single order also produces two different numbers that must never be conflated: **gross** (what the buyer was charged) and **net** (what the seller actually receives, after processing fees, the platform's own cut, and any refunds). A seller's payout is almost never simply "sum of charges I received" — it's a net figure, and reporting gross where net is expected (or vice versa) generates instant mistrust.

### Worked example

A food-delivery order: the customer's card is charged $40 the instant they tap "order" (t=0). The restaurant doesn't see that money right away — it sits pending on the platform's ledger for, say, two days while the hold clears, then moves to available (net of fees, say $36). The actual bank deposit to the restaurant happens on the platform's next scheduled payout run, maybe five days after that. If the customer disputes the charge on day one, the money is still pending or available — a clean, free reversal. If the dispute instead arrives after the restaurant's been paid, the platform now has to claw the money back from a restaurant that may have already spent it.

### Self-quiz

1. Why can't a platform simply forward the buyer's charge straight to the seller's bank account in one atomic operation, in most real marketplace designs?
2. A seller sees "$500 available" in their dashboard. Has that money reached their bank account?
3. Why is it misleading to describe a seller's payout amount as "the sum of what buyers paid for their orders"?

---

## Part 3 — Account Modeler: Platform vs Connected Accounts

**The Handle:** *Choosing a Connect model is choosing where the liability sits and whose name is on the receipt — pick it like you're pouring the foundation, because you are.*

### The mechanism

Lesson 2 traced *when* money moves. This lesson asks *whose* money it legally is at each step — and the answer isn't philosophical, it's the exact question a card network, a tax authority, or a dispute arbitrator asks when something goes wrong. The precise answer is always one specific account, and Connect-shaped systems (the vocabulary this lesson uses, after the most widely deployed implementation of this pattern, though the underlying shape exists with any marketplace-capable processor) give you a **platform account** and one or more **connected accounts** — one per seller.

The actor that decides everything: the **merchant of record (MoR)** — the legal entity considered the seller for a transaction. Whoever the processor treats as MoR is whose name shows on the buyer's statement, who's responsible for sales tax in many jurisdictions, who owns the refund/chargeback relationship, and whose business rules govern the sale. It's a legal and financial designation, not a UI decision — you don't become merchant of record by putting your logo on the checkout page.

Connect-shaped account models give you a small number of ways to answer "who's MoR," each trading control for liability differently. If the **platform is MoR**, every charge processes on the platform's own account; connected accounts exist mainly to receive payouts. The platform carries chargeback liability and usually the base processing fee, but controls the checkout experience end-to-end — common for gig-economy and less-established sellers. If the **connected account is MoR** (a "direct charge" in Connect vocabulary), the charge is created *on* the seller's account: the seller's name shows on the buyer's statement, the seller's account absorbs the dispute first, and processing fees land there by default. The platform narrows to taking an application fee — closer to a payment facilitator than a seller, and common for larger, more independent sellers who want their own brand identity. Most real marketplaces live somewhere in between — "destination charges" where the platform initiates the charge but funds and dispute obligation route substantially to the connected account, with "on-behalf-of" parameters shifting which account's statement descriptor or region governs.

The load-bearing fact: **liability and fee burden don't automatically follow the money — they follow the model you picked.** Two marketplaces can move identical dollars through identical checkouts and have completely different companies holding the chargeback risk, purely because of which shape they chose. And taking a cut is not the same fact as being the seller — a platform can take a 20% application fee while the *seller* is legally MoR, statement descriptor, and chargeback respondent, or vice versa.

### Worked example

An events-ticketing marketplace onboards brand-new, unverified individual sellers (people reselling personal tickets) and also established professional resellers with their own storefronts. For the unverified individuals, the platform chooses platform-as-MoR: tighter control, the platform's own name on the statement, and the platform absorbing chargeback risk while the seller has no track record yet. For established, verified professional resellers, the platform graduates them to connected-account-as-MoR: the reseller's business name appears on the buyer's statement, and disputes land on the reseller's account first. Same product, same checkout flow, two different liability maps — chosen deliberately per seller tier, not left to whichever API call was easiest to wire up.

### Self-quiz

1. A platform takes a 20% application fee, but the buyer's statement shows the seller's business name and the seller's account is first to receive a chargeback notification. Who is the merchant of record?
2. Why can't you infer who pays the processing fee just by knowing who the merchant of record is?
3. Name two things, other than the application fee, that should logically follow whichever account is designated merchant of record.

---

## Part 4 — Identity Verifier: KYC, KYB and Identity Verification

**The Handle:** *Money movement is a licensed activity you're borrowing from your provider — and the rent is proving every seller is a real, sanctions-clear, tax-identified party before a single dollar flows out.*

### The mechanism

Creating a connected account via API is trivial — a POST request with a country code. That account existing in your database is not the same as it being *allowed to receive money*. Between those two states sits identity verification, and the mental model for the whole lesson is: **verification is a gate, not a form.** The form is just how data gets collected; the gate is a live status the underlying payments infrastructure checks before it lets a single dollar move outbound — because the infrastructure, not usually the platform itself, is the one carrying the regulatory anti-money-laundering obligation.

Two different questions get asked depending on who's behind the account. **KYC** (Know Your Customer) applies to individuals — confirming a real person exists: legal name, date of birth, address, a government ID. **KYB** (Know Your Business) applies to registered entities, and it's a heavier lift because a business isn't a single verifiable human — it needs legal registration, a tax ID, and identification of **beneficial owners**, real people who own or control a meaningful share of the business (regulators care because that's how shell companies and money laundering get uncovered). Most marketplaces need both flows, since sellers show up as individuals and businesses, sometimes switching as they grow.

Requirements are not a fixed checklist — they're dynamic, driven by the account's country, its business type, what it's actually trying to do, and volume/risk signals. This is where **capabilities** and **requirements** become the concrete mechanic: a connected account has capabilities (receive charges, hold a balance, receive payouts), each with a status, and each inactive capability carries specific outstanding requirements. The payout capability is the one that matters most: *you cannot pay out to an account until its payout capability is active*, which means until its requirements are satisfied. That's not a policy the platform chooses to enforce — it's a hard gate baked into the infrastructure underneath.

The default way to satisfy this gate without inheriting its liability is **hosted onboarding**: redirect the seller to a provider-hosted page (or embed a provider-hosted component) where the seller submits their own identity data directly to the provider. The platform gets back an account ID and a stream of status updates — never the SSN, never the ID scan. This mirrors hosted checkout for buyers: instead of building the trust-critical, liability-heavy surface yourself, you redirect to infrastructure that specializes in it and only handle the *result*. And verification is a standing state, not a one-time checkbox — an account can regress back to "requirements due" from a volume spike, an expired document, a country change, or a regulatory update, and payout-gating logic has to check *live* status, not a cached flag from signup.

### Worked example

A freelance-design marketplace onboards a new seller. The platform creates a connected account shell via API and immediately checks its capability state: payout-related capabilities are inactive, with currently-due requirements listed. The platform generates a one-time hosted onboarding link and redirects the seller there; the seller enters their legal name, ID, address, and bank details directly into the provider's hosted flow — none of it ever touches the platform's servers. A webhook later reports the account's payout capability flipped to active, and only then does the platform's UI let that seller cash out. Six months later, a regulatory refresh triggers re-verification; the seller's payout capability flips back to inactive with a new requirement, and the platform's "requirements outstanding" UI — not a support ticket — is what tells them exactly what's missing.

### Self-quiz

1. Why can't a platform simply pay out to a connected account the moment it's created in the API?
2. What's the core difference between KYC and KYB, and why does a marketplace often need both?
3. Why is hosted onboarding the recommended default over building your own identity-collection form?

---

## Part 5 — Split Router: Split Payments and Application Fees

**The Handle:** *One charge, many pockets — a split payment is arithmetic on a single incoming dollar, and the only hard part is being explicit about which cent is revenue, which is the seller's, and which the processor already took.*

### The mechanism

Picture a single $100 credit-card swipe at a farmers-market app. The buyer sees one charge, one line on their statement. But behind that one swipe, the money has to become at least two things: the seller's share and the platform's cut. If the cart spans three sellers, that one charge has to become four pieces. The mental model: **splitting is not a payment action, it's an attribution action.** The card network processes one charge; nothing physically divides the money at the network level. What splits is the *bookkeeping* — who the money belongs to inside your ledger, before a later, separate step actually moves it out the door.

In Connect-shaped systems, the platform's cut has a name: the **application fee** — the amount the platform is permitted to keep from a charge that otherwise belongs to a connected account. It has to be tracked as its own object, not derived as "whatever's left over," because later events (partial refunds, disputes) need to know exactly how much fee the platform was entitled to at the time of the original order, independent of what happens to the seller's share afterward. A **transfer** is the separate mechanism that moves the seller's share from the platform's balance to the connected account's balance — conceptually, charge is buyer-to-platform-balance, transfer is platform-balance-to-seller-balance, and they are two different money movements that can fail and be reversed independently. A failed transfer doesn't undo a charge, and a refunded charge doesn't automatically undo a transfer — the platform has to decide the unwind policy explicitly.

The fee itself is computed once, at order finalization, and becomes a durable, immutable fact attached to that charge — not recalculated at payout time. If a seller's tier or the fee percentage changes later, old orders should never silently reprice; that breaks reconciliation and looks like theft from the seller's point of view.

A **multi-seller cart** turns one charge into N+1 destinations — N sellers plus the platform. The common shape is one charge with N separate transfers, one per seller, tagged with order and seller IDs so they're traceable later. The uncomfortable question this forces: what happens if one seller's transfer fails while the others succeed? The answer is to isolate failures per seller — don't roll back sellers A and C's successful transfers because seller B's account has a problem. That punishes people who did nothing wrong.

### Worked example

A $130 cart contains an $80 item from Seller A and a $50 item from Seller B, with a platform take rate that nets out to $72 for A, $45 for B, and $13 retained as the platform's application fee. The charge captures $130 into the platform's balance. Two separate transfers fire: $72 to Connected Account A, $45 to Connected Account B, each tagged with the order ID and seller ID. The remaining $13 simply stays in the platform's own balance — recognized as revenue, no transfer needed, because it was never anyone else's money to move. If Seller B's transfer fails (bad bank details), Seller A still gets their $72 on schedule; the platform alerts on and retries only the B leg.

### Self-quiz

1. Why is it wrong to say the card network "splits" the payment between the platform and the seller?
2. In a three-seller cart, if one seller's transfer fails, what should happen to the other two sellers' transfers, and why?
3. What's the difference between computing the split at order finalization versus at payout time, and why does it matter?

---

## Part 6 — Escrow Holder: Escrow and Delayed Payouts

**The Handle:** *Holding funds is just refusing to advance the clock on "payout" until a condition is met — but the word "escrow" is a legal claim, so know whether you're implementing a pattern or promising a regulated service.*

### The mechanism

Lesson 2 established the hold as a step. This lesson is about what the hold is actually made of. Payment processors that support marketplace-style holds typically expose two numbers per connected account: a **pending balance** and an **available balance**. Money lands pending first — charge succeeded, but a hold window hasn't elapsed. After the window clears, funds move to available. Only available funds can actually be paid out. This two-bucket model is the mechanical substrate underneath every "your funds will be available in N days" message.

**Delayed payout** is a policy layered on top of that mechanism. The processor's pending-to-available transition is often automatic and time-based, but a marketplace frequently wants to hold funds *longer*, for reasons the processor has no way to know: "don't release the seller's cut until the buyer confirms delivery," "don't pay the host until checkout day passes with no dispute." That's the platform adding its own gate on top of the processor's gate.

The distinction worth taking seriously, because it's a legal fork and not just vocabulary: **escrow-as-pattern** versus **escrow-as-regulated-service**. Escrow-as-pattern is what nearly every software marketplace is actually doing when it says "we hold the funds" — using the payments processor's built-in delayed-payout or manual-payout feature to defer *when* a transfer happens, while the money never leaves the processor's own regulated custody. Escrow-as-regulated-service is a different animal entirely: a licensed escrow agent, or a platform that has itself become a licensed money transmitter, holds funds under contractual and legal obligations specific to escrow law — common in real estate, large B2B deals, and some high-value categories, and it comes with licensing and fiduciary duties a typical software platform doesn't want and usually doesn't need. Nearly everything at ordinary marketplace scale is escrow-as-pattern; reach for the regulated version only when transaction size, category, or a regulator specifically demands it, and treat that as a legal conversation, not an engineering one.

What actually distinguishes one marketplace's hold policy from another's is the **release trigger**: time-based (N days after charge), confirmation-based (buyer marks order received), inspection-window-based (release automatically if no dispute is filed within a window), milestone-based (services, released per approved milestone), or manual/moderation-based. Most real systems combine two or three — hold until delivery confirmed OR the inspection window expires, whichever comes first — capped by a maximum hold length so honest sellers aren't left waiting indefinitely for a signal that never arrives. Every hold also needs a documented default-on-ambiguity behavior (usually: release, since most transactions are fine and an indefinite hold punishes honest sellers for a minority of bad ones) and should be scoped per order, not per account — freezing a seller's entire balance over one disputed order punishes every other buyer's completed purchase too.

### Worked example

A rental marketplace holds a host's payout until three days after the guest's checkout date, or immediately if the guest files no complaint within 24 hours of checkout, whichever comes first — capped at a 10-day maximum hold regardless of which trigger fires. This is escrow-as-pattern: the platform is telling its processor "delay this transfer," not operating a licensed escrow account. If a dispute is filed on day two of the hold, the funds are still pending — a clean, free reversal. If a dispute instead arrives after day ten, when the payout has already gone out, the hold's job is over; that's now a clawback problem (Lesson 8), not an escrow problem.

### Self-quiz

1. What's the difference between a payment's "pending balance" and "available balance," and why does a payout only ever draw from one of them?
2. A marketplace advertises "funds held in escrow until delivery is confirmed." Is this necessarily a regulated escrow arrangement?
3. Why does every delayed-payout policy need a maximum hold length, even if the "real" release trigger seems reliable?

---

## Part 7 — Payout Reconciler: Payout Scheduling and Reconciliation

**The Handle:** *A payout is a sealed envelope of many transactions minus many deductions — reconciliation is being able to reopen any envelope and name every cent, because eventually a seller (or an auditor) will ask.*

### The mechanism

A seller who sold twelve things this week sees one number land in their bank account on Friday. That single number is the net result of all twelve sales, plus a partial refund, plus a processor fee adjustment, plus a dispute on a completely different, older order. **Payout scheduling** is the policy question of *when* money leaves; **reconciliation** is the accounting question of whether you can *prove* what left and why. Most platforms get scheduling nearly for free from their processor's configuration options. Almost nobody gets reconciliation for free — it's where real engineering has to happen, because it's where support tickets, accounting close, and tax reporting all converge.

A payout is a **batch**, not a payment: the sum of a set of ledger entries since the last payout — charges that settled, application fees taken, refunds issued against orders in that account, chargeback debits, manual adjustments. Because the payout's batch boundary (payout date) doesn't line up with the order boundary (order date), a refund on a three-week-old order shows up in *this* week's payout, not that order's original one. This mismatch is the single biggest source of "where did my money go" tickets, and it's exactly why reconciliation has to be transaction-level, not order-level. Payout **schedules** themselves are a policy knob, not a fixed technical constant — frequency, delay, minimum threshold, and manual override/pause are all levers a platform tunes per connected account, often as part of risk posture (newer or riskier accounts ride slower, more conservative schedules).

The data model that makes reconciliation possible has three layers, and the relationships between them matter: **orders** (buyer-facing — what was purchased, from whom, for how much), **ledger transactions** (accounting-facing — each individual credit or debit against a connected account's balance; one order can produce several over its life), and **payouts** (bank-facing — a batch of ledger transactions netted into one transfer). A payout doesn't reference orders directly — it references the ledger transactions swept into it, and each transaction references the order that produced it. Reconciliation walks payout → transaction → order, never payout → order directly. Most Connect-shaped processors expose this natively, but the platform's job is to *mirror* it into its own persisted database — built from webhooks, never queried live against the processor mid-request — so it can be joined against order data the processor has never heard of (line items, buyer identity, SKU).

A payout also has its own lifecycle, and only one state actually means the seller has the money: **pending/in transit** (transfer initiated, bank hasn't confirmed), **paid** (funds landed — the state a "you got paid" notification should wait for), **failed** (bank rejected it — common enough with real bank details that it needs first-class handling, not edge-case treatment), and **canceled**.

### Worked example

A seller's weekly payout shows $340, and they email asking why it's lower than expected. The platform's own persisted ledger mirror — built from webhooks, not a live processor call — is queried for every transaction tagged with that payout's ID: two clean charges totaling $215, a partial refund of $40 on a three-week-old order, and a dispute debit of $85 from an even older order that just resolved against the seller. $215 − $40 − $85 doesn't quite reach $340 on its own — the remainder comes from other clean charges in the batch — but the point is the support agent can paste back the *specific* order numbers and transaction types that caused the delta, not gesture vaguely at "fees and adjustments."

### Self-quiz

1. Why can a single weekly payout include a refund from an order that was placed and originally paid out a month earlier?
2. What are the three layers in the reconciliation data model, and how does a payout relate to an order — directly, or through something else?
3. Why should reconciliation views be built against a persisted ledger mirror rather than live calls to the processor?

---

## Part 8 — Dispute Absorber: Chargebacks, Disputes and Refunds

**The Handle:** *The nightmare case is money you already paid out coming back — a dispute after payout is a clawback, and mastery is knowing, before it happens, whose balance it lands on and what you do when that balance is empty.*

### The mechanism

Every lesson so far assumed the happy path: buyer pays, platform holds, seller gets paid, everyone moves on. This lesson is about what happens when that path breaks *after* the third step already happened. In one-sided billing, a refund is simple — you gave the money, you still have it, you can take it back. In a marketplace, by the time a buyer complains, the money has usually already left the building: it went to the seller's payout, and the seller may have already spent it or vanished. The platform is left holding a claim against money it no longer has.

Three mechanisms need to be kept straight, because conflating them is the biggest source of confusion. A **refund** is the seller (or platform, on the seller's behalf) voluntarily giving money back — cooperative, usually cheap, initiated by the seller or platform. A **dispute/chargeback** is the buyer's card-issuing bank forcibly reversing the charge — non-cooperative, carrying a fee and an evidence burden regardless of outcome, and happening *to* the seller rather than being chosen by them. The variable that decides who's exposed is **reversal timing relative to payout**: a chargeback caught before payout just erases revenue that was never disbursed — a known, bounded cost. A chargeback after payout is a *credit event* — the platform now has exposure to a specific seller's solvency, no different in kind from having lent them money.

Why the seller ends up on the hook at all: in most Connect-shaped models, the processor holds the *platform* liable for chargebacks on charges it processed (per the merchant-of-record model chosen in Lesson 3), but the platform's own business logic almost always passes that liability through to the seller, because the seller — not the platform — kept the goods and the money. The processor debits the platform; the platform's ledger then debits the seller. Two clawback hops, one underlying event. When a seller's account is debited and has no funds in escrow to cover it, the balance goes **negative** — a real receivable, not a dead flag, recovered (in order) from a reserve if one exists, then future payouts, then a linked bank debit, then, if none of that works, written off.

Refunds across a split are a mirror-image unwind: a full refund has to reverse both the seller's transfer and the platform's application fee, or the ledger stops balancing. Partial refunds are the harder case — deciding whether the seller's share shrinks proportionally, the platform's fee shrinks proportionally, or one side absorbs the whole thing is a policy decision that has to be made and documented *before* the first partial refund happens, not improvised order by order.

### Worked example

A buyer files a chargeback on an order that was fully paid out to the seller three weeks earlier. The card network pulls the funds back from the platform immediately — the platform is merchant of record under its chosen model. The platform's ledger responds in two moves: it debits its own application fee revenue for that order, and it debits the seller's connected account for their original share. The seller's balance happens to be $30, but the debit is $60 — the account goes negative $30. That negative balance sits as a receivable until the seller's next batch of sales generates enough available balance to cover it, or, if the seller closes their account first, the platform has to make a deliberate write-off decision — the debt doesn't vanish just because the account did.

### Self-quiz

1. Why does the timing of a dispute relative to the payout schedule matter more than the dispute's outcome?
2. A buyer requests a refund on an order that already paid out. Walk through what has to happen on the platform's ledger, the seller's balance, and the buyer's statement.
3. What's the difference between a refund and a chargeback, and why does that difference matter for how a platform builds its support flow?

---

## Part 9 — Risk Steward: Fraud and Risk on Both Sides

**The Handle:** *You're liable for everyone's bad behavior in both directions, so you hold back money you might need to claw back — a reserve is just the platform pre-losing an argument it hasn't had yet.*

### The mechanism

In one-sided billing, fraud has a simple shape: someone uses a stolen card, you eat a chargeback, you move on — your loss, your one ledger. A marketplace breaks that simplicity in two directions. **Buyer-side fraud** looks the way it always has: stolen cards, account takeover, "friendly fraud" where a legitimate cardholder disputes a charge they actually authorized. **Seller-side fraud** is the pattern that doesn't exist in one-sided billing at all: a seller who takes orders and never ships, sells counterfeit goods, runs collusive transactions with a fake "buyer" to extract payouts (often funded with stolen cards — money laundering with extra steps), or onboards as a shell business specifically to cash out before anyone notices (a "bust-out"). These surfaces interact: a spike in buyer-side chargebacks against one connected account is frequently the *first signal* of seller-side fraud, not a separate problem.

The structural reason the platform ends up holding the loss traces straight back to Lesson 2's timing: a charge happens now, a payout happens later, and a dispute can arrive weeks after that. By the time a buyer disputes a charge, the seller has often already been paid — the money has left the platform's control and landed in the seller's bank account, but the card network debits whoever it considers merchant of record, usually the platform. The platform is structurally positioned as **first-loss capital**: it fronts the payout speed sellers want, and it absorbs the gap when a dispute lands after the money is gone. Good KYC/KYB at onboarding doesn't solve this — verifying *who* a seller is stops fake identities, but does nothing about a real, verified person choosing to defraud buyers later, or drifting into a scheme once they understand the payout timing.

If loss can't always be fully prevented or clawed back after the fact, the remaining lever is to not hand over all the money in the first place. A **flat reserve** withholds a fixed percentage from every payout, released after a fixed period — simple, but applies the same brake to low-risk and high-risk sellers alike. A **rolling reserve** is more targeted: a percentage of each payout is held back on a continuously-refreshing window, so the reserve balance always covers roughly the platform's recent exposure window without ever fully unfreezing (or fully committing to a one-time hold on) the seller's payouts — typically applied selectively to elevated-risk sellers, since a reserve is a real cost to a seller's cash flow. A **risk hold** is different in kind: not a routine skim but an event-triggered freeze — a volume spike, a dispute cluster, a pattern mismatch — pausing payout for a specific account pending manual review, investigative and temporary by design rather than a standing term.

Defense here is layered, and each layer catches less than the one before it: **prevention** (KYC/KYB, transaction monitoring, velocity checks) stops some fraud before money moves; **buffers** (reserves, risk holds) keep a slice of the seller's money inside platform control so a dispute has something to net against; **absorption** is whatever gets through both, becoming a loss the platform (or, per its terms, the seller via negative balance) has to eat. There's no fraud-proof setting — only a chosen risk appetite, tuned between "too little reserve, disputes routinely exceed it" and "too much reserve, sellers churn off from strangled cash flow."

### Worked example

A three-week-old seller in a high-ticket category with no track record is placed under a 10% rolling reserve with a 30-day window from day one — a deliberate buffer decision, not a punishment, because the platform has no history to judge them by yet. In week four, that seller's transaction volume triples in a single week and their listed business description no longer matches their actual sales pattern. That's a risk-hold trigger, independent of the standing reserve: the platform freezes the next payout for manual review. The review confirms the pattern looks like a bust-out — sales volume funded partly by disputed cards. The rolling reserve, already in place, is what gives the platform something real to net the eventual chargebacks against, rather than discovering after the fact that the seller had already cashed out everything.

### Self-quiz

1. Why does the platform, rather than the buyer or the seller, typically end up holding fraud losses in a marketplace?
2. What's the difference between a reserve and a risk hold?
3. Why is a spike in buyer-side chargebacks against one seller often a leading indicator of seller-side fraud?

---

## Part 10 — Money Movement Architect: Marketplace Money Architecture

**The Handle:** *A marketplace is a liability map drawn in money and time — mastery is being able to point at any dollar in flight and say who owns it, who's liable for it, when it moves next, and which layer catches it if the deal falls apart.*

### The mechanism

Nine rungs taught nine mechanisms in isolation: the charge/hold/payout clock, account models, KYC gates, split payments, escrow triggers, payout batches, chargebacks, fraud reserves. This lesson teaches nothing new mechanically — it teaches you to hold all of it at once, because the question that actually shows up on the job is "we're building a new marketplace, what should the money architecture look like?" That question has no single right answer, but it has a right *process*: draw where money sits and who is liable for it at every moment between "buyer clicks pay" and "seller can spend the funds," in a dependency order, because these decisions constrain each other. Escrow length affects reserve needs. Charge model affects who files tax reports. Account model affects PCI scope.

The order that actually matters: **charge model / merchant-of-record** first (Lesson 3) — the first domino, determining who owns chargeback liability and who the processor considers its customer. Then **account model** — whose balance the money lands in, and who has to clear KYC/KYB (Lesson 4) to unlock payouts. Then **split shape** (Lesson 5) — single seller or multi-seller carts, which sets the complexity of transfer logic and reconciliation. Then **hold policy** (Lesson 6) — what triggers release from pending to available, setting how long the platform is exposed before money is gone. Then **dispute/refund unwind** (Lesson 8) — the clawback path once funds have been held and released. Then **risk posture** (Lesson 9) — reserves and holds sized against the loss patterns the earlier choices actually expose the platform to.

Three cross-cutting concerns layer on top of that stack, new to this lesson. **Multi-currency and FX**: the moment buyers and sellers aren't in the same currency, exchange-rate movement between charge and payout becomes a new axis of risk, and *someone* bears it — the platform, the processor, or a seller receiving a variable payout amount. This is a product decision made deliberately, not a default discovered by accident during a rate swing, and it has to be decided before charge code is written because retrofitting it later touches every layer. **Tax reporting (1099-shaped)**: reporting responsibility tracks merchant-of-record, and it's *why* KYC/KYB collects a tax ID at onboarding in the first place — if that data isn't captured then, you can't easily go back and collect it from someone already paid. Aggregation is per-seller, per-year, across the whole relationship, a very different query shape than reconciling one payout batch. **PCI-scope minimization**: the same hosted-boundary architecture used for KYC — hosted checkout fields so raw card numbers never touch the platform's servers — dramatically shrinks compliance burden, but scope creep (a support tool logging a full card number "for debugging," a CSV export with raw account numbers) can quietly undo that minimization, so it's a property defended continuously, not a box checked once.

The artifact that ties the whole system together is the **liability map**: a stage-by-stage accounting of who owns the money, who's exposed to loss, and what unblocks the next stage, walked through the happy path, the dispute case, and the cross-border case. The single most counterintuitive fact the map reveals: the point of *maximum* platform exposure is right after payout, not before it — the money has left the platform's control, but a chargeback can still arrive afterward. Everything upstream (hold policy, reserves, payout scheduling) exists to shrink the window during which money can be both gone and disputed at the same time.

### Worked example

A team is architecting a new marketplace for handmade goods with individual hobbyist sellers who have no business history. Working the order: merchant-of-record is chosen as platform-first, because unverified individual sellers shouldn't be the card network's direct counterparty. Account model follows — connected accounts exist to receive payouts, not to be charged directly. Split shape is simple (single seller per order, no multi-seller carts yet). Hold policy is set to "release 3 days after delivery confirmation, capped at 10 days." Given that hold and the platform-first MoR choice, dispute unwind routes clawbacks through the seller's connected-account balance first, then a reserve. Risk posture: because these are unverified, no-history sellers, a flat 10% reserve applies to every seller for their first 90 days, graduating to no reserve once a clean track record is established. Only after all six of those are pinned down does the team layer in that all transactions are single-currency (US only, for v1) and sketch the liability map for one representative order — confirming, on paper, that the platform's exposure window between payout and the close of the dispute period is small enough to be covered by the 90-day reserve policy.

### Self-quiz

1. Why does the order of decisions matter — why pick merchant-of-record before charge model, rather than the other way around?
2. Why is "payout complete" the point of maximum platform exposure rather than the point where exposure ends?
3. What's the relationship between the KYC/KYB data collected at onboarding and a platform's ability to do 1099-shaped tax reporting later?

---

## Closing: the whole ladder in one breath

A marketplace's money is a triangle, not a line — the platform routes funds it doesn't own, and its fee is the only piece that's unambiguously its own (1). That routing happens as three separable steps on three clocks — charge, hold, payout — with gross and net diverging along the way (2). Who's legally the seller, the merchant of record, is a foundation-pouring decision that routes chargeback liability, statement descriptor, and default fee burden to one specific account (3). No dollar moves out to a seller who hasn't cleared a verification gate — KYC for people, KYB for businesses, both gated by live capability status, not a cached checkbox (4). One buyer charge becomes many ledger-attributed pieces — seller shares and a platform application fee — computed once at order finalization and moved by transfers that can succeed or fail independently (5). The hold step is refusing to advance the clock until a release trigger fires, and calling it "escrow" is a legal claim you should only make if you mean the regulated kind (6). A payout is a batch, not a payment, netting many transactions across many orders — reconciliation is proving that any payout, any cent, traces back through a transaction to an order (7). The nightmare case is a dispute after the seller's already been paid — a clawback that can drive a connected account negative, and refunds across a split have to unwind both the seller's share and the platform's fee (8). Fraud runs both directions — buyer-side and seller-side — and because payouts often outrun disputes, the platform sits as first-loss capital, which is exactly what reserves and risk holds exist to buffer (9). And holding the whole system at once — merchant-of-record first, account model, split shape, hold policy, dispute unwind, and risk posture, in that dependency order, plus multi-currency, tax reporting, and PCI scope layered on top — produces one liability map where every dollar in flight has a named owner, a named risk-bearer, and a known nex[truncated]
