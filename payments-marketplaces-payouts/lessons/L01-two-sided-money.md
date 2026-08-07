# Two-Sided Money
> A marketplace doesn't collect money for itself — it routes someone else's money to someone else, and keeps a slice for making the introduction.

**Tier:** 1/10 - Marketplace Mapper | **Lesson handle:** `two-sided-money`

## Intuition

Picture the difference between a lemonade stand and a farmers' market organizer.

The lemonade stand is one-sided billing: a customer pays the stand, the stand keeps the money. That's the whole story. If you've built a SaaS billing system, a subscription product, or a checkout flow, this is the shape you know — one payer, one payee, and they're the same entity as the business you're building for.

The farmers' market organizer is different. A shopper hands over money for a jar of honey, but that money isn't the organizer's. It belongs to the beekeeper who showed up and set up a table. The organizer's job is to make the transaction possible — provide the space, the foot traffic, the card reader, maybe the trust and dispute-handling — and in exchange, take a small cut before passing the rest to the beekeeper.

That's a marketplace. The moment your product sits between a buyer and a seller who are both *someone else*, you've left one-sided billing behind, and a whole category of new problems opens up: whose money is this, when do they get it, what if the honey never arrives, and what happens to your business if the organizer has to cover a refund out of pocket because the beekeeper already spent the cash and vanished?

This lesson is about seeing that shape clearly — the buyer-platform-seller triangle — before you touch a single implementation detail. Every later lesson in this guide (holds, Connect accounts, KYC, splits, escrow, payouts, disputes, fraud, multi-currency) is a consequence of this triangle existing. If you don't internalize the triangle first, every one of those topics will feel like an arbitrary pile of rules instead of the obvious answer to "well, what else could you do?"

## What's actually happening

In one-sided billing, there are two parties and one relationship: customer and business. The business owns every dollar that lands in its account. It can spend it, refund it, argue about it — because it's the business's money and the business's product.

In a marketplace, there are three parties and (at minimum) two financial relationships layered on top of one transaction:

1. **Buyer -> Platform**: the buyer pays the platform (or pays through the platform's checkout). This is the leg that looks like normal billing — a card gets charged, a payment processor is involved, money moves into an account the platform controls.
2. **Platform -> Seller**: the platform is now holding money that isn't fully its own. Most of it economically belongs to the seller who provided the goods or service. The platform has to move that money onward, minus whatever fee it's entitled to keep.

The platform is not a party to the underlying deal — it didn't sell the honey — but it *is* a party to both money movements. This is the core structural fact of marketplace money: **the platform's bank balance, at any given moment, contains money it does not own.**

That single fact is why marketplace payments are a different discipline from billing. In billing, "money in our account" and "our revenue" are almost the same thing (minus refunds and processor fees). In a marketplace, "money in our account" is mostly *other people's money in transit*, and only a thin slice of it — the platform's cut — is actually revenue. Get sloppy about that distinction and you will eventually recognize seller money as your own revenue, or fail to keep enough of your own cash on hand to cover refunds and clawbacks, or lose track of whose money funds a chargeback when the seller has already spent theirs.

There's a name for what the platform is doing here that's worth sitting with: it's acting as a kind of financial intermediary for a transaction between two other parties. Depending on jurisdiction and structure, that role can carry real regulatory weight (money transmission, escrow-like obligations) — which is why later lessons in this guide spend real time on KYC/KYB, merchant-of-record questions, and liability mapping. For this lesson, the point is narrower: just see that the platform is now a *router*, not just a *collector*.

### The buyer-platform-seller triangle

The clean way to draw this is a triangle, not a line:

```mermaid
graph TD
    B[Buyer] -->|pays for the honey| P[Platform]
    P -->|pays out, minus fee| S[Seller]
    B -.->|receives| G[Goods / Service]
    S -.->|provides| G
    P -->|keeps| F[Platform fee]
```

**The platform sits in the middle of every dollar and every delivery, but owns neither the goods nor most of the money.**

Notice what the triangle implies that a straight line never would:

- The buyer's relationship is with the platform for *payment*, but with the seller for *fulfillment*. If the honey never ships, whose problem is it? The buyer will usually blame whoever they paid — the platform — even though the platform didn't make the honey.
- The seller's relationship is with the platform for *getting paid*, but with the buyer for *delivering*. If the seller ships late, the platform still has to decide what to do with the buyer's money.
- The platform's fee is the only piece of money in the whole triangle that is unambiguously the platform's own revenue. Everything else is passing through.

Compare that to one-sided billing, where there's no such triangle — just a line between payer and payee, and the business is *at* one end of the line, not floating in the middle of it.

```mermaid
graph LR
    subgraph "One-sided billing"
    C1[Customer] -->|pays| Biz[Business]
    end
    subgraph "Marketplace"
    C2[Buyer] -->|pays| Plat[Platform]
    Plat -->|pays out| Sel[Seller]
    end
```

**One-sided billing has a payer and a payee; a marketplace has a payer, a router, and a payee — and the router takes a cut without ever owning the product.**

> **Common misconception:** "The platform just processes the payment, like any checkout — the money mechanics are basically the same as billing, just with an extra step at the end." This misses that the extra step isn't cosmetic. Owning the obligation to pass money to a seller you don't control, for a transaction you didn't perform, creates liability, timing, and trust problems that simply don't exist when you're billing your own customers for your own product. The rest of this guide is essentially an itemized list of what that "extra step" actually costs in engineering and process.

### Two-sided, not just "two customers"

It's tempting to think "two-sided" just means "we have two kinds of users" — buyers and sellers — the way a lot of software has multiple user roles. That's not what makes it *two-sided money*. Plenty of products have buyer and seller roles without the platform ever touching the money (think of a classified-ads site where payment happens off-platform, in person or via a separate tool). That's two-sided *product*, one-sided (or zero-sided) *money* — the platform never becomes a financial intermediary.

Two-sided *money* specifically means the platform is in the payment path for both legs: it collects from the buyer and it is responsible for getting funds to the seller. That responsibility is what creates everything downstream — holds, payouts, KYC, disputes, reserves. If your product has buyers and sellers but money never flows through your accounts, you don't have this problem yet. You have it the moment you say "pay through us" to both sides.

### What "taking a cut" actually means, structurally

The platform's fee isn't just a line item — it's the thing that makes the platform's role coherent. Without a cut, there's no reason for the platform to exist as a business; it would just be a free pass-through. The fee is compensation for doing the work of routing: running checkout, doing identity verification, handling disputes, providing trust and discovery. Later lessons cover *how* that fee gets carved out of the transaction (application fees, split payments) — for now, just note that it's the platform's only clean revenue in an otherwise pass-through system, and that fact shapes how you should think about your own ledgers from day one: seller payouts are a liability the platform owes, not an expense the platform incurred.

## The workflow (copy this)

This isn't code yet — later lessons in the ladder cover the actual charge/hold/payout mechanics and the Connect-shaped account models. This lesson's "workflow" is a way of *thinking through* any marketplace feature before you design it, so you don't accidentally design one-sided billing into a two-sided problem.

1. **Name the three parties explicitly.** For any money-touching feature, write down: who is the buyer, who is the seller, and what does the platform actually do between them (route money, verify identity, hold funds, resolve disputes)? If you can't name a real seller distinct from the platform, you may not have a marketplace — you might just have billing with a fancy checkout.
2. **Trace where the money is, not just where it went.** At every point between "buyer pays" and "seller gets paid," ask: whose money is this right now, legally and practically? Is it sitting in an account the platform controls? Does the seller have any claim on it yet? This is the mental habit that later lessons formalize into the charge/hold/payout timeline.
3. **Separate the platform's fee from everything else in your head (and eventually your ledger).** Before writing any code, decide: what is the platform actually entitled to keep, and is that clearly distinguishable from money that's just passing through? If you can't answer that in a sentence, you don't yet understand your own business model well enough to build the money flow.
4. **Ask who bears the loss if something goes wrong before the seller is verified or the money is delivered.** You don't need the answer yet (KYC, reserves, and disputes are later rungs), but ask the question now: if the buyer never gets the honey, or the seller turns out to be fraudulent, who's out the money? If your instinctive answer is "the platform," that's *normal* for marketplaces and exactly why the rest of this guide exists.
5. **Check whether your existing billing mental model is leaking in.** If you (or your team) find yourselves saying things like "we'll just refund from our balance" or "sellers are just another kind of customer," stop and re-draw the triangle. Those phrases are one-sided-billing habits that will produce real bugs and real liability in a two-sided system.

## Produce the artifact

Draw your own buyer-platform-seller triangle for a marketplace idea — a real one you're building, or a hypothetical one (a freelance-design marketplace, a local-services booking app, a handmade-goods site, whatever). By hand or in any tool, produce a diagram or short write-up that answers:

- Who is the buyer, who is the seller, and what does the platform provide that justifies its cut?
- Draw the two money legs (buyer -> platform, platform -> seller) as separate arrows, labeled with what triggers each one.
- Mark, in plain words, at what point the money in the platform's account stops being "the buyer's money" and starts being "money owed to the seller." (You don't need the precise mechanism yet — just your intuition. Compare it against Lesson 2's actual charge/hold/payout model once you get there.)
- Write one sentence stating what the platform's fee is compensation for, in your specific case.

Keep this artifact — the later lessons in this guide (especially Lesson 3 on account models and Lesson 10 on the full liability map) will ask you to revisit and refine it.

## Pitfalls

- **Treating seller payouts as an expense line instead of a liability.** In accounting terms, money owed to sellers that's sitting in the platform's bank account is a liability (you owe it out), not revenue and not a cost you incurred. Conflating the two leads to a platform that "spends" money it doesn't actually have a claim to, which becomes catastrophic the first time payout volume outpaces the platform's own cash reserves.
- **Assuming the platform's payment processor relationship maps directly onto seller payouts.** The processor relationship (buyer -> platform) and the payout relationship (platform -> seller) are two different legs with different requirements, different regulatory shape, and often different providers or products. Building one and assuming the other "just falls out of it" is a common early design mistake — later lessons (especially Lesson 3) go into why Connect-shaped models exist specifically to handle this second leg.
- **Forgetting that the buyer's trust is in the platform, not the seller, even when the platform didn't do anything wrong.** When something goes sideways — bad product, no delivery, fraud — the buyer's recourse instinct points at whoever they paid. That's a product and support reality as much as a money-flow reality, and it's a direct consequence of the triangle: the buyer transacted with the platform for payment even though they transacted with the seller for goods.
- **Building the "happy path" money flow and only later discovering the platform has taken on liability it never priced in.** Because the platform is routing money it doesn't own, every failure mode on either side (buyer fraud, seller fraud, seller disappearing after being paid, disputes after payout) can land back on the platform's balance sheet. This lesson is where you should first notice that risk exists — Lesson 9 covers it in depth, but the earlier you see it, the fewer surprises later.
- **Confusing "two user roles" with "two-sided money."** As covered above, having buyer and seller accounts in your data model doesn't automatically mean the platform is a financial intermediary. Know which one you're building before you inherit the complexity of the other.

## Terms used

- **Marketplace (in the payments sense):** A platform where a buyer pays for something a third-party seller provides, with the platform routing the money (and usually taking a fee) rather than being the seller itself.
- **Platform:** The business operating the marketplace — the router in the triangle. Not the buyer, not the seller.
- **Connected account / seller account:** The seller's identity and payout destination within the platform's payment system (introduced properly in Lesson 3 — mentioned here only so the term isn't a surprise later).
- **Platform fee / take rate:** The portion of the buyer's payment the platform keeps for itself; the platform's actual revenue in an otherwise pass-through transaction.
- **Pass-through money:** Money that moves through the platform's accounts on its way to the seller, which the platform holds temporarily but does not own economically.
- **Money transmission / intermediary liability:** The general regulatory and business-risk concept that arises when a company routes money between two other parties, rather than simply collecting money for itself. Named here as a pointer, not explained in depth — it resurfaces across this guide (KYC/KYB, account models, and the closing architecture lesson).
- **One-sided billing:** The simpler, single-relationship model (customer pays business, business keeps it) that this guide's companion billing guide covers, and which this lesson explicitly contrasts against.

## Going deeper

- If you've worked on or studied a subscription billing system before this guide, spend five minutes explicitly listing every assumption that system made about "the money in our account is our money." Two-sided marketplaces violate nearly all of those assumptions, and seeing the specific list makes the rest of this guide land faster.
- Look at a marketplace you use as a consumer (a rideshare app, a handmade-goods site, a freelance platform, a food delivery app) and try to sketch its triangle from the outside: who's the buyer, who's the seller, what does the platform visibly do to earn its cut, and where do you think the money sits while your order is "in progress"? You won't have inside information, but the exercise of *looking* for the triangle in a product you already know is valuable.
- Keep an eye out, across your own reading or research, for the difference between marketplaces that are pure fee-takers (never really "owning" the transaction) versus marketplaces that act as merchant of record (effectively becoming the seller of record to the buyer, with the actual seller as their supplier). This distinction is central to Lesson 3 and worth having on your radar now, even without the detail.

## Check yourself

1. What structurally distinguishes a marketplace's money flow from one-sided billing's money flow?
2. Why isn't having "buyer" and "seller" user roles in your product enough to call it two-sided *money*?
3. In the buyer-platform-seller triangle, which piece of money is unambiguously the platform's own revenue, and why does that matter for how the platform should think about the rest of the money it holds?
4. Why does a buyer's sense of "who's responsible when something goes wrong" tend to land on the platform, even when the platform didn't provide the goods or service?
5. Name one concrete mistake a team might make if they mentally treat marketplace seller payouts the same way they'd treat a billing system's expenses.

<details>
<summary>Answers</summary>

1. One-sided billing has two parties and one relationship (customer pays business, business keeps it) — the business owns the money it collects. A marketplace has three parties and two money legs (buyer -> platform, platform -> seller); the platform routes money it doesn't fully own, keeping only a fee.
2. Buyer/seller roles describe the *product*, not the money. A platform can have both roles without ever touching payment (money moves off-platform). It only becomes two-sided *money* when the platform is actually in the payment path for both legs — collecting from the buyer and being responsible for paying the seller.
3. The platform's fee (its cut) is the only clean revenue in the flow — everything else is pass-through money the platform holds but doesn't own economically. This matters because it means most of the balance in the platform's account is a liability (owed to sellers), not revenue, which should shape accounting, cash management, and how "our balance" gets talked about internally.
4. Because the buyer's payment relationship is with the platform, even though their fulfillment relationship is with the seller. When something breaks, buyers default to blaming whoever they paid, which puts reputational and often financial pressure on the platform regardless of fault.
5. Treating seller payouts as an "expense" rather than a liability the platform owes out — this can lead to spending or forecasting against money that isn't actually the platform's to spend, which becomes dangerous if payout obligations ever outpace the platform's own cash on hand.

</details>

## TL;DR

- A marketplace's money flow is a **triangle** (buyer, platform, seller), not a line (customer, business) — the platform routes money it doesn't own.
- Two money legs exist: **buyer -> platform** (looks like normal billing) and **platform -> seller** (the leg that doesn't exist in one-sided billing at all).
- The platform's **fee** is its only unambiguous revenue; everything else passing through its accounts is a liability owed to sellers, not the platform's own money.
- Having buyer and seller *roles* isn't the same as having two-sided *money* — that only kicks in when the platform is actually in the payment path for both legs.
- Buyers hold the platform responsible for outcomes even when the seller, not the platform, caused the problem — a direct product/support consequence of the triangle.
- This triangle is the root cause of everything the rest of this guide covers: holds, account models, KYC, splits, escrow, payouts, disputes, and fraud all exist because the platform is a financial intermediary, not a merchant.
- Before building any marketplace money feature: name the three parties, trace whose money is where at each step, and separate the platform's fee from the pass-through balance in your own head first.
