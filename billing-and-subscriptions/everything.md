Billing And Subscriptions. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/high-level-lesson.md)
5. [Recurring Vs One Time](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L01-recurring-vs-one-time.md)
6. [The Provider Boundary](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L02-the-provider-boundary.md)
7. [Pricing Models](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L03-pricing-models.md)
8. [Subscription Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L04-subscription-lifecycle.md)
9. [Entitlements](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L05-entitlements.md)
10. [Proration And Plan Changes](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L06-proration-and-plan-changes.md)
11. [Webhooks And Idempotency](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L07-webhooks-and-idempotency.md)
12. [Dunning And Failed Payments](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L08-dunning-and-failed-payments.md)
13. [Usage Metering And Aggregation](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L09-usage-metering-and-aggregation.md)
14. [Reconciliation And Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/lessons/L10-reconciliation-and-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/billing-and-subscriptions/dictionary.md)


Part 1. Index.

Billing & Subscriptions.
Productionizing money.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Billing & Subscriptions, Rate Yourself 1 10.
Read each level top to bottom. Your level is the highest one where every descriptor is true without looking anything up. Be honest, this guide only works if you start on the right rung. This ladder is about productionizing money: the discipline of charging real people real amounts, correctly, forever.

Level 1, Access Grantor.
You can explain why a subscription is "selling access over time," not "selling a thing once," and why that changes everything about the code.
You can name the core nouns in plain words: customer, plan, subscription, invoice, payment.
You could not yet explain who actually stores the credit card or who is the source of truth for money.

Level 2, Boundary Keeper.
You can explain why your servers should never see or store a raw card number, and roughly what PCI scope means for you.
You can sketch the provider's object model (customer, product, price, subscription, invoice, payment method, charge) and say which object holds what.
You can state the load bearing rule: the payment provider is the source of truth for money; your database mirrors it.
You could not yet map a real pricing page onto those price objects.

Level 3, Price Shaper.
You can distinguish flat, per seat, usage/metered, tiered (graduated vs volume), and hybrid pricing, and give a real product example of each.
You can take a pricing page and say which provider price objects and quantities you'd configure to represent it.
You can explain why prices are typically immutable, you create a new price and migrate, rather than editing an existing one.

Level 4, Lifecycle Tracker.
You can name the subscription states (trialing, active, past due, canceled, incomplete, paused) and draw the transitions between them.
You can explain the billing cycle and billing anchor, and what "renews on the 3rd" actually schedules.
You can walk an invoice through its lifecycle (draft becomes open becomes paid, or becomes void / uncollectible) and say what each state means.
You can explain the difference between cancel immediately and cancel at period end.

Level 5, Entitlement Deriver.
You can explain entitlements as "what this account is allowed to do," derived from its plan, and why that derivation lives in your system, not the provider's.
You can design an access check that reads local entitlement state, not a live API call to the provider on every request.
You can explain why plan and entitlements are two truths that must be kept in sync, and what breaks when they drift (paid user locked out, or churned user still using premium).

Level 6, Change Handler.
You can explain proration in plain words (credit the unused portion, charge the new prorated portion) and hand compute a simple mid cycle upgrade.
You can reason about trials (with card vs without card, what happens at trial end) and how a trial converts to a paid subscription.
You can decide when to apply a change now vs schedule it for the next period, and when not to prorate at all.
You can explain what a coupon/discount does to an invoice without breaking the underlying price.

Level 7, Webhook Wrangler.
You can explain why billing is event driven and asynchronous, and why you cannot trust the response to your own API call as the final word.
You can handle webhook delivery that is at least once, out of order, and duplicated, and say what each of those means for your handler.
You can verify a webhook signature, and explain why you must before trusting the payload.
You can make an event handler idempotent (process each event's effect exactly once even if delivered five times) and explain the role of an idempotency key or a processed events table.

Level 8, Dunning Keeper.
You can explain the difference between voluntary churn and involuntary (failed payment) churn, and why involuntary churn is recoverable.
You can describe a dunning flow: payment fails becomes retries on a schedule becomes dunning notifications becomes subscription goes past due becomes eventually canceled or written off.
You can explain what a grace period buys you and how it interacts with entitlements (do you cut access on day one of failure, or hold it?).
You know that SCA / 3 D Secure and expiring cards exist as first class failure causes, not edge cases.

Level 9, Usage Meterer.
You can design a usage metering path: capture usage events, store them idempotently, aggregate them into a billable quantity, and report that to the provider.
You can explain why usage ingestion must be idempotent and how you dedupe on an event id so a retried event isn't billed twice.
You can reason about aggregation windows and a high water mark / cutoff, so you don't double count or bill across a closed period.
You can explain how metered usage lands on an invoice at the end of a period vs how flat/seat charges land at the start.

Level 10, Billing Architect.
You can articulate and solve the reconcile provider with your DB problem: detect drift between provider state and local state, decide which is authoritative for each field, and run a reconciliation job that heals it.
You can design the money adjacent operations that create discrepancies, refunds, credits / credit notes, and mid period adjustments, and trace how each one flows back to entitlements and to your ledger.
You can explain that tax/VAT exists as a real obligation, who is responsible for calculating and remitting it, and why it is not a number you invent.
You can hold the whole system at once: provider as money truth, your DB as access truth, webhooks as the sync channel, reconciliation as the safety net, and say which failure mode each layer defends against.
You know which single question to ask ("show me a customer whose provider state and local state disagree") to find where a billing system is quietly lying.


Part 3. Concepts.

Billing & Subscriptions, The Route Up.
Ten rungs from "what even is a subscription?" to architecting a billing system that keeps a payment provider and your own database honest with each other. The spine of the whole guide: the provider owns the money truth, your database owns the access truth, webhooks are the channel that syncs them, and reconciliation is the safety net for when the channel fails. Idempotency and webhook handling are load bearing, everything above rung 7 assumes them. Every fee, rate, and retry schedule here is described structurally, never invented, real numbers come from your provider's dashboard and your accountant, not from this guide. Each rung assumes only the rungs below it.

Rung 1, Access Grantor.

Concepts: subscription vs one time purchase; "selling access over time" as the core mental shift; the vocabulary, customer, plan/product, subscription, invoice, payment/charge; why recurring revenue changes the code (state that lives for years, charges that happen without a human clicking buy); the three ongoing questions a billing system answers, who is allowed in, what do we charge them, did the money actually arrive.

Handle: A sale is a moment; a subscription is a relationship, you're not shipping a box, you're keeping a door unlocked.

Lesson: L01, Recurring vs One Time

Rung 2, Boundary Keeper.

Concepts: the provider boundary (Stripe shaped); why raw card numbers never touch your servers and what PCI scope means at a glance; the provider object model, Customer, Product, Price, Subscription, Invoice, PaymentMethod, PaymentIntent/Charge, and which object owns which fact; test mode vs live mode and API keys; the load bearing rule that the provider is the source of truth for money and your DB is a mirror.

Handle: You don't hold the money or the card, you hold a pointer to them. The provider is the vault; your database is the index card that says which vault box is whose.

Lesson: L02, The Provider Boundary

Rung 3, Price Shaper.

Concepts: the pricing models, flat/fixed, per seat (per unit), usage/metered, tiered (graduated vs volume), and hybrid (base + usage); mapping a real pricing page onto provider Product and Price objects with quantities; recurring interval (monthly/annual) and currency; why price objects are treated as immutable (create new and migrate, not edit in place); the gap between the pricing you sell and the price objects you configure.

Handle: The pricing page is marketing; the price objects are plumbing, your job is the faithful translation between them, and prices are written in ink, not pencil.

Lesson: L03, Pricing Models

Rung 4, Lifecycle Tracker.

Concepts: subscription states (trialing, active, past due, incomplete, paused, canceled) and the transitions between them; the billing cycle and billing anchor (what "renews on the 3rd" schedules); the invoice lifecycle (draft becomes open becomes paid, or becomes void / uncollectible); renewal as an automatic recurring invoice; cancel immediately vs cancel at period end and what each does to access.

Handle: A subscription is a state machine that bills itself, learn the states and the arrows, and most "weird billing bugs" become just an unexpected transition.

Lesson: L04, The Subscription Lifecycle

Rung 5, Entitlement Deriver.

Concepts: entitlements as "what this account may do," derived from its plan; why entitlement derivation and enforcement live in your system, not the provider's; caching entitlement state locally so access checks are a local read, not a live provider call per request; the two truths model, plan (money truth, provider) vs entitlements (access truth, your DB), and the two failure directions when they drift (paying customer locked out; churned customer still using premium); feature limits and quotas as entitlement data.

Handle: The provider knows what they paid for; only you know what that unlocks, entitlements are the translation of a plan into a set of open doors, and that translation is yours to own.

Lesson: L05, Entitlements

Rung 6, Change Handler.

Concepts: mutating a live subscription; proration explained (credit the unused time, charge the new prorated time) with a hand worked mid cycle upgrade; upgrades vs downgrades and immediate vs scheduled changes; when not to prorate; trials (card required vs no card, trial length, behavior at trial end, trial becomes paid conversion); coupons and discounts as adjustments layered on an invoice without altering the underlying price; billing anchor shifts when a plan changes.

Handle: Changing a plan mid cycle is a fair settlement problem, give back what they didn't use, charge for what they now will, and pick your moment: now, or at the next renewal.

Lesson: L06, Proration and Plan Changes

Rung 7, Webhook Wrangler.

Concepts: why billing is event driven and asynchronous, and why your own API call's response is not the final word (the truth arrives later, as an event); webhook delivery semantics, at least once, out of order, duplicated; signature verification before trusting any payload; idempotent event handling (apply each event's effect exactly once) via an idempotency key or a processed events table; idempotency keys on outbound write requests too; reacting to events (e.g. invoice paid, payment failed, subscription updated) instead of polling.

Handle: Webhooks are load bearing: the provider tells you what happened, but it may tell you twice, late, and out of order, so every handler must ask "have I already done this?" before doing it.

Lesson: L07, Webhooks and Idempotency

Rung 8, Dunning Keeper.

Concepts: voluntary vs involuntary (failed payment) churn and why involuntary churn is recoverable; decline reasons (insufficient funds, expired card, SCA/3 D Secure challenge, fraud block); the dunning flow, failure becomes automatic retries on a configurable schedule becomes dunning notifications becomes subscription moves to past due becomes eventual cancellation or write off (uncollectible); grace periods and how they interact with entitlements (cut access immediately or hold the door); card update / recovery flows; smart retry logic as a provider feature, not something you hand roll.

Handle: A failed charge isn't a lost customer yet, dunning is the polite, automated argument with a declined card, and the grace period is how long you keep the lights on while you have it.

Lesson: L08, Dunning and Failed Payments

Rung 9, Usage Meterer.

Concepts: the metering path, capture usage events, store them idempotently (dedupe on event id), aggregate into a billable quantity, report that quantity to the provider; why ingestion must be idempotent so a retried event is never billed twice; aggregation windows and a high water mark / period cutoff to avoid double counting or crossing a closed period; how metered charges settle at period end (arrears) while flat/seat charges bill at period start; reconciling reported usage against your own event store.

Handle: Usage billing is a counting problem wearing a money hat, count each event exactly once, sum it inside the right window, and hand the provider the total, not the firehose.

Lesson: L09, Usage Metering and Aggregation

Rung 10, Billing Architect.

Concepts: the reconcile provider with your DB problem, detecting drift, deciding which side is authoritative per field, and running a reconciliation job that heals it; the money adjacent operations that manufacture discrepancies, refunds, credits / credit notes, and mid period adjustments, and how each flows back to entitlements and to your own ledger; tax/VAT as a real legal obligation (who calculates, who remits, why it is never a number you invent); currency and multi currency existence; holding the whole system at once, provider as money truth, DB as access truth, webhooks as sync channel, reconciliation as safety net, and naming which failure mode each layer defends against; the diagnostic instinct: find the customer whose provider state and local state disagree.

Handle: A billing system is two ledgers pretending to be one, mastery is knowing exactly where they're allowed to disagree, for how long, and the job that quietly walks them back into agreement.

Lesson: L10, Reconciliation and Billing Architecture


Part 4. High Level Lesson.

Billing & Subscriptions, The High Level Lesson.
This is a standalone mini course, not a table of contents. Read it top to bottom and you have the whole ladder, the vocabulary, the mechanisms, and the one rule that resolves most billing arguments: the provider owns money truth, your database owns access truth, webhooks are the channel that syncs them, and reconciliation is the safety net for when that channel fails. Idempotency and webhook handling are load bearing, they hold up everything built above them. No fee, rate, or retry schedule in this document is a real number; those live in your provider's dashboard and your accountant's spreadsheet, never in a study guide. Ten parts, one per rung, each self contained enough to answer out loud.

Part 1, Access Grantor: Recurring vs One Time.

The Handle: A sale is a moment; a subscription is a relationship, you're not shipping a box, you're keeping a door unlocked.

The mechanism.

Start with the mental model, because almost every billing bug traces back to someone quietly reverting to the wrong one. A one time purchase is a single event: money moves, a thing is delivered, the transaction is closed. Nothing about your system needs to remember that it happened next Tuesday. A subscription is the opposite of closed, it's an ongoing promise that a specific account gets to keep doing something, for as long as a specific condition (usually "they keep paying") stays true. The code you write for a one time purchase is fire and forget. The code you write for a subscription has to live for years, survive your own deploys, and keep making decisions, charge them again, check if they're still allowed in, notice if the money stopped arriving, without a human clicking "buy" each time.

That shift changes what your system is for. With a one time purchase, the interesting question is "did this transaction succeed?" With a subscription, there are three separate ongoing questions running at all times, and keeping them separate in your head is the single highest leverage habit in this whole guide:
Who is allowed in right now?, this is an access question, answered by looking at current entitlements.
What are we charging them, and on what schedule?, this is a pricing/plan question, answered by looking at what price object they're attached to.
Did the money actually arrive?, this is a settlement question, answered by looking at invoice and payment state, not by assuming.

Notice these are three different questions with three different answers that can, and regularly do, diverge. A customer can be "allowed in" (you haven't revoked access yet) while their last payment failed. A customer can be on the "Pro" plan by label while their actual charged amount reflects a coupon or a grandfathered price. Keeping these three questions distinct is what separates a billing system that degrades gracefully from one that produces mystery bugs nobody can reproduce.

The vocabulary that follows falls directly out of this shift. A customer is the billing identity, not a card, not a subscription, just "who." A plan (sometimes split into product + price) is "what they're buying and on what terms." A subscription is the live binding of a customer to a plan on a recurring cadence, the object that says "keep this going." An invoice is a bill generated against that subscription, usually automatically, once per cycle. A payment or charge is the actual attempted movement of money against an invoice. Every later rung in this guide is really just adding detail to one of these five nouns.

Worked example.

Picture a note taking app with a $12/month "Pro" tier. A one time purchase mental model would treat "customer signs up for Pro" as: charge $12, done. But the actual system has to answer, indefinitely, into the future: is this account still Pro today (access)? What's their renewal amount and date (plan)? Did the charge on the 3rd of this month actually clear, or did their card expire (settlement)? A support ticket six weeks from now, "why did my access get cut off", is really always a question about which of these three sub systems disagrees with the customer's expectation. Naming which one is broken is 80% of the debugging work.

Self quiz.
Why does a subscription require code that "lives for years" in a way a one time purchase doesn't?
Name the three ongoing questions a billing system must keep answering, and give an example of a real account where the answers to two of them would disagree.
What's the difference between a "plan" and a "subscription" in the vocabulary this rung introduces?

Part 2, Boundary Keeper: The Provider Boundary.

The Handle: You don't hold the money or the card, you hold a pointer to them. The provider is the vault; your database is the index card that says which vault box is whose.

The mechanism.

You are not going to build a payment processor, and you shouldn't try. Instead you build a careful, thin layer around one, and the entire industry has converged on roughly the same shape for that layer, so much so that "Stripe shaped" is a reasonable generic term even when talking about any comparable provider. Learning that shape once means the vocabulary transfers everywhere.

The provider models a small, stable set of real world entities:
Customer, the billing identity. Not a card, not a subscription, just an account the provider can attach things to.
Payment Method, a tokenized card or bank account. The provider hands you back an opaque token (something like pm 1N.) that is useless outside their system. You never see, store, or transmit the actual 16 digit card number.
Product / Price, the split between "the thing being sold" (Product) and "one specific way of charging for it" (Price: an amount, currency, and interval). This split is why you can have monthly and annual variants of the same product without duplicating the product concept, and it's the seed of Part 3.
Subscription, a Customer bound to one or more Prices on a recurring schedule.
Invoice, a bill generated for a Customer, with line items and a status describing whether it's been paid.
Charge / Payment Intent, the actual attempt to move money for an invoice, where declines, fraud checks, and authentication challenges happen.
Webhook Event, an asynchronous notification the provider sends to you when any of the above changes. You find out about state changes this way; you do not poll for them.

The reason this model exists isn't abstract compliance theory, it's that money has two properties most software isn't designed for: it's regulated (PCI DSS and similar frameworks govern anyone who touches raw card data) and it's adversarial (people will probe every gap in your reasoning about state, whether maliciously or just by being an edge case). Routing raw card data through a provider's own tokenizing fields, a hosted JavaScript widget, an SDK provided form element, collapses both problems at once: cardholder data never transits or touches storage on infrastructure you control, which keeps you out of the strictest PCI DSS audit tier, and every fact about whether money actually moved comes from a system whose entire job is getting that fact right.

This gives you the load bearing rule of the rung: the provider owns money truth. Your database is allowed, encouraged, even, to keep a local copy of billing state, because you query it constantly and hitting the provider's API on every page load would be absurd. But that copy is always a cache, never the origin. When your local record and the provider's actual state disagree, the provider wins, full stop, no exceptions for "our logs show something else." This single rule resolves an enormous number of support tickets before they even start, because it tells you exactly which system to trust when two sources of billing truth disagree.

The corollary that trips people up: a synchronous API response is a snapshot, not a promise. When your server calls "create subscription" and gets back, that's true at that instant, but the invoice behind it can still fail to collect moments later, especially with authentication challenges (3 D Secure) or async payment methods in the mix. Treat that response as an optimistic UI hint ("looks like that worked, show a spinner turning into a checkmark") and treat the corresponding webhook, invoice.paid, specifically, as the actual authorization to grant durable access.

Worked example.

A checkout flow: the browser talks directly to the provider's hosted card field and gets back a payment method token, your server is never in that leg of the conversation. The browser hands your server only the token. Your server calls the provider's API to attach that token to a Customer and create a Subscription. The response comes back synchronously with. A naive implementation flips the account to "paid" right there. The correct implementation shows an optimistic "processing becomes success" UI state, but the account only becomes durably Pro when the invoice.paid webhook lands, because between those two moments, the actual charge behind that subscription could still fail.

Self quiz.
Why can your server never see a raw card number, even briefly, without taking on major compliance obligations?
Your local subscriptions table says a customer is active; the provider's dashboard says past due. Which one is correct, and why is that the rule rather than an exception?
What's the difference between a Product and a Price, and why split them into two objects instead of one?

Part 3, Price Shaper: Pricing Models.

The Handle: The pricing page is marketing; the price objects are plumbing, your job is the faithful translation between them, and prices are written in ink, not pencil.

The mechanism.

A pricing page is a sales artifact, three columns, a checkmark grid, maybe a "most popular" ribbon. A price object is an engineering artifact, an amount, a currency, an interval, and (sometimes) a metering rule. Your job is translating faithfully between them, and the translation isn't always 1:1: one pricing page tier can require multiple price objects working together (a base fee plus a metered add on), and one price object can back multiple pricing page presentations (the same monthly Price shown with and without a promotional badge).

The five shapes you'll see, in increasing complexity:
Flat / fixed, one price, one interval, no variables. "$49/month" and that's the whole story.
Per seat (per unit), a price multiplied by a quantity that the customer controls (usually "number of users"). The provider tracks quantity as a property of the subscription item, and multiplies at invoice time.
Usage / metered, the bill is calculated from reported consumption, API calls, GB stored, messages sent, rather than a quantity you set. This is arrears billing by nature: you can't know August's usage based charge until August is over. (Part 9 covers how you actually capture and report that usage.)
Tiered, the per unit rate changes based on volume, and there are two distinct sub flavors that are easy to conflate: graduated tiering charges different rates for different slices of usage (like a tax bracket, the first 1,000 units at one rate, the next 9,000 at a lower rate), while volume tiering charges one rate for the entire quantity, determined by which bracket the total quantity falls into. These produce meaningfully different bills at the same usage level, and picking the wrong one when configuring a price object is a common, expensive mistake.
Hybrid, a base flat or per seat fee plus a usage based component layered on top. Most B2B SaaS "platform fee + usage" pricing is this shape: a Team plan at $99/month base, plus metered overage above an included quota.

A design decision that surprises people the first time they hit it: price objects are treated as immutable. You don't edit a live Price's amount in place. If you need to change what "$49/month Pro" costs, you create a new Price object at the new amount and migrate subscriptions onto it, you don't mutate the old one. The reason is durability of history: existing subscriptions, invoices, and revenue reports reference specific Price ids, and if you silently changed the amount underneath an existing Price, every historical invoice referencing it would retroactively appear to describe a different amount than it actually charged. "Create new, migrate forward" preserves the truth of what happened in the past while still letting you evolve pricing going forward, a pattern worth recognizing because it recurs throughout financial systems generally (append, don't mutate).

Worked example.

A pricing page shows: Free ($0, capped features), Pro ($15/seat/month), and Team ($99/month base + $0.002 per API call above 100k/month included). Mapping this onto price objects: Free needs no Price object at all (or a $0 one, depending on how you want trial adjacent bookkeeping to work). Pro maps to one per seat Price with unit amount $15 and a quantity equal to seat count. Team is a hybrid subscription with two price objects attached to the same subscription: a flat recurring Price at $99, and a metered Price with a per unit rate for usage, where the provider is configured to track and bill only the overage past the included quota (some providers model the "included quota" as a tier boundary on the metered price itself, others require you to net it out yourself before reporting, this detail is provider specific, verify it against current docs rather than assuming).

Self quiz.
What's the difference between graduated and volume tiering, and why can they produce different totals for the same quantity?
Why are price objects treated as immutable, and what pattern replaces "just edit the amount" when a price needs to change?
For a hybrid plan (base fee + usage), how many price objects typically attach to one subscription, and why?

Part 4, Lifecycle Tracker: The Subscription Lifecycle.

The Handle: A subscription is a state machine that bills itself, learn the states and the arrows, and most "weird billing bugs" become just an unexpected transition.

The mechanism.

A subscription isn't a static row, it's a state machine, and most of the states you'll ever see map onto a small, stable set: trialing (in a free trial, no invoice collected yet), active (paid and current), past due (a renewal charge failed but the subscription hasn't been given up on yet, this is the doorway into dunning, Part 8), incomplete (the very first invoice's payment hasn't succeeded yet, often because it requires an authentication step like 3 D Secure), paused (billing suspended without canceling, if your provider supports it), and canceled (done, no further charges, though access may or may not already be revoked, which is exactly the nuance below).

Two structural concepts sit underneath the states. The billing cycle is the length of the recurring period (monthly, annual). The billing anchor is the specific day of month (or day of year) renewals land on, "renews on the 3rd" is the anchor talking. The anchor usually gets set the moment a subscription is created and stays fixed even across plan changes, unless you deliberately reset it, which matters because customers notice when their renewal date unexpectedly shifts.

Each cycle, the subscription automatically generates an invoice, and the invoice itself has its own smaller lifecycle: draft (being assembled, line items can still change) becomes open (finalized, awaiting payment) becomes paid (money collected, this cycle is done), or, on the failure branch, becomes void (canceled before payment was attempted, no obligation) or becomes uncollectible (payment was attempted and given up on, written off). Renewal is nothing more than "generate a new invoice automatically, on schedule, off the anchor date", there's no separate renewal mechanism to reason about once you understand invoices generate themselves.

The transition that generates the most support tickets is cancellation, because there are two meaningfully different things "cancel" can mean, and conflating them is the single most common lifecycle bug:
Cancel immediately, the subscription ends right now, access is revoked right now, and (depending on your refund policy, a business decision, not a technical one) the unused portion of the current period may or may not be refunded.
Cancel at period end, the customer keeps access through the period they already paid for, and the subscription actually transitions to canceled only when that period's end arrives. This is usually what a "cancel" button in a self serve SaaS product should do, because a customer who paid through the 31st reasonably expects access through the 31st.

Getting this distinction right matters because it's the first place lifecycle state and entitlement state (Part 5) have to be deliberately kept in sync, "canceled" doesn't automatically mean "access revoked" unless you built it that way.

Worked example.

A customer on a monthly plan, billing anchor the 3rd, clicks "cancel" on the 20th. If your product implements cancel at period end (the common default), the subscription's status stays active but gets a flag; on the 3rd of next month, no new invoice generates, and the status transitions to canceled, that transition is the exact moment entitlements should flip. If instead your product implements cancel immediately, the subscription flips to canceled on the 20th itself, and the entitlement flip happens right then. A bug where a customer who clicked "cancel" on the 20th still has access on the 25th isn't necessarily wrong, it depends entirely on which of these two policies you built, and whether your support team and your code agree on which one it is.

Self quiz.
What's the difference between the billing cycle and the billing anchor?
Walk through an invoice's lifecycle from draft to paid, and name the two failure branch end states.
A customer cancels mid period. Under a cancel at period end policy, what specific event should trigger the entitlement revocation, and why is "the moment they clicked cancel" the wrong answer?

Part 5, Entitlement Deriver: Entitlements.

The Handle: The provider knows what they paid for; only you know what that unlocks, entitlements are the translation of a plan into a set of open doors, and that translation is yours to own.

The mechanism.

An entitlement is a concrete answer to "what may this account do right now", can they create a fourth project, can they export to PDF, can they invite more than five teammates. Entitlements are derived from the plan a subscription is on, but they are not the same object, and the provider has no opinion about them at all. The provider knows "this Customer is subscribed to Price price pro monthly." It has no idea that Price maps to "up to 10 projects, PDF export enabled, priority support" in your product, that mapping exists only in your system, because only your system knows what your product's features are.

This is the load bearing design decision of the rung: entitlement derivation and enforcement live in your database, not the provider's. Two consequences follow immediately. First, you need a mapping table (or equivalent) somewhere in your own code translating plan identifiers to feature flags and quotas, this mapping is product configuration, and it should be easy to change without a database migration, because "we're raising the Pro tier's project limit from 10 to 15" is a business decision that happens far more often than the provider's pricing structure does. Second, access checks in your product, "can this user do X right now", should be a fast local read against your own cached entitlement state, not a live API call to the provider on every request. Hitting the provider synchronously to answer "is this user still Pro" on every page load doesn't scale and adds a hard dependency on the provider's uptime for basic navigation.

That local cache is exactly where the two truths problem lives, and naming it clearly is the whole point of this rung. You now have two truths about the same account: the plan (money truth, lives at the provider, "what did they pay for") and the entitlements (access truth, lives in your DB, "what does that unlock"). These two truths can drift apart, and they drift in exactly two directions, both bad in different ways:
A paying customer is locked out, their subscription is genuinely active at the provider, but your local entitlement cache never got updated (a missed webhook, a bug in the handler), so your product denies them access they're actually paying for. This is the more urgent failure because it directly damages a paying customer's trust and generates immediate support tickets.
A churned customer still has access, their subscription is canceled or past due at the provider, but your local entitlement cache still says "Pro," so they keep using paid features for free. This is quieter, nobody complains, which is exactly what makes it dangerous; it can run for months as silent revenue leakage before anyone notices.

Both directions are symptoms of the same root cause: entitlement state that isn't being kept faithfully in sync with plan state. The mechanism that's supposed to keep them in sync is the webhook handler (Part 7), every plan state changing event should end with an entitlement write, and Part 10's reconciliation job exists specifically as the backstop for when that sync silently fails.

Entitlements aren't just booleans, either, quotas and limits are entitlement data too. "Up to 10 projects" is an entitlement exactly the same way "PDF export: yes/no" is; both are facts derived from the plan that your product enforces locally.

Worked example.

A customer upgrades from Free to Pro. The provider's webhook for the subscription update fires, your handler looks up "what does price pro monthly unlock" in your entitlement mapping table, and writes onto that account's local entitlement row. From that moment, every "can I create a new project" check in the product is a local read of that row, fast, no provider call, no added latency. If that webhook handler silently failed to fire (a bug, a missed event), the account is Pro at the provider but still shows locally, a paying customer locked out of the feature they just paid for, and exactly the failure mode Part 10's reconciliation job is designed to catch.

Self quiz.
Why shouldn't an entitlement check ("can this user do X") make a live API call to the provider on every request?
Name the two directions entitlement/plan drift can go, and explain why one is louder (generates tickets) and the other is quieter (silent revenue leakage).
Where should the mapping from "plan identifier" to "feature flags and quotas" live, and why does it need to be easy to change without a code deploy?

Part 6, Change Handler: Proration and Plan Changes.

The Handle: Changing a plan mid cycle is a fair settlement problem, give back what they didn't use, charge for what they now will, and pick your moment: now, or at the next renewal.

The mechanism.

Picture a tenant paying rent on the 1st. On the 15th they move from a one bedroom to a two bedroom in the same building. Nobody makes them pay two full months, and nobody lets them live in the bigger unit free until the 1st, the landlord does math: 15 days at the old rate credited back, 15 days at the new rate charged, netted into one settlement. That's proration, and subscriptions have exactly the same shape of problem: a customer paid up front for a full period, then changes mid period, and the system has to true up the money without a manual refund and recharge dance.

The math itself, splitting a period into unequal price segments and netting the difference, is something the provider computes for you; you almost never hand roll day counting arithmetic (calendar edge cases like variable month lengths and billing anchor timezone quirks make hand rolled proration a reliable source of off by a few cents bugs). What you do own is the policy layer sitting on top of that math, and it reduces to two independent yes/no decisions made per change, not fixed per plan:
When does it take effect, immediate or scheduled for period end?
Is it prorated at all, or does the new price just start applying from the next cycle with no mid period settlement?

The common defaults, worth knowing because they match what customers instinctively expect: upgrades are usually immediate and prorated, if someone's paying more for more capability, they expect that capability right now, not next month. Downgrades are usually scheduled for period end and unprorated, the customer keeps what they already paid for through the period they paid for it, then drops to the cheaper plan at the next boundary, with nothing to true up because nothing changed until the period the money already lines up with. But these are defaults, not laws, the provider lets you override proration behavior on any individual update call, so the same subscription can be upgraded immediate prorated today and downgraded scheduled unprorated tomorrow.

Trials are the elegant special case: a trial subscription has no invoice yet, so there's no "already paid" to reconcile against. Proration reconciles money already collected against a changed entitlement period, during a trial, the collected side is zero, which collapses the whole mechanism to "just swap the price and let the first real invoice, generated when the trial ends, reflect it."

The workflow that actually holds up: decide the policy per direction (upgrade/downgrade/seat change) before writing code, as a small table your support and growth teams can read. Call the provider's subscription update endpoint with the new price and a proration behavior flag, pass intent, don't precompute amounts. Read back what the provider actually did (the resulting invoice or an upcoming invoice preview) and store that, not what you expected. And critically: update entitlements only after the provider confirms the change succeeded, never optimistically the moment a button is clicked, if an immediate charge upgrade's card declines and you'd already flipped entitlements on click, the account now has access it never successfully paid for.

Worked example.

A customer on Pro ($15/seat, billed monthly, currently mid cycle with 10 days left in a 30 day period) upgrades to Team ($99 flat + usage). Policy: immediate, prorated. The provider computes a credit for the 10 unused days of Pro at $15/seat and a charge for 10 days of Team's flat portion, nets them into one line item on the response (or a proration invoice), and returns the actual amounts. Your handler reads those amounts back, doesn't recompute them, logs the before/after price and the resulting invoice id for the audit trail, and only then, once the update call has confirmed success, flips the account's entitlements from Pro's limits to Team's. If the customer had instead downgraded Team becomes Pro, the default policy would more likely be scheduled for period end: no proration, entitlements stay at Team's limits until the current paid period actually ends, and only the boundary crossing event (not the downgrade click) triggers the entitlement flip down to Pro.

Self quiz.
Why does a trial subscription's plan change require no proration math at all?
What two independent decisions does every plan change reduce to, and why are they made per call rather than fixed per plan?
A customer clicks "upgrade" and the immediate charge attempt fails on a declined card. What went wrong if entitlements were already updated the moment they clicked, and what's the fix?

Part 7, Webhook Wrangler: Webhooks and Idempotency.

The Handle: Webhooks are load bearing: the provider tells you what happened, but it may tell you twice, late, and out of order, so every handler must ask "have I already done this?" before doing it.

The mechanism.

Everything up to this rung has been things your app does, call the provider, get a response, move on. That model breaks the instant you need to react to something the provider does on its own schedule: a renewal firing at 3am, a card declining after your team's gone home, a dispute filed through a bank rather than your UI. None of those originate from a request your server made. They originate on the provider's side, and the provider has to reach out, that reach out is a webhook: an HTTP request the provider makes to you, unprompted, saying "this happened."

The intuitive trap is treating a webhook like a normal function call, arrives once, arrives in order, arrives promptly. None of those are guaranteed. The provider has no idea if your server was down, your network blipped, or your handler crashed mid write, so it does the only safe thing: it keeps retrying until you acknowledge receipt, from infrastructure that doesn't promise ordering. Your job is building a handler that produces the same correct result no matter how many times, or in what order, a given event shows up, that property is idempotency, and it's the entire rung.

A few concrete facts fall out of this design:

At least once delivery means duplicates aren't an edge case, they're the normal, expected consequence of any transient failure anywhere in the chain, your server times out after already committing a write, an ack drops on the way back, you deploy mid request. If a handler isn't safe to run twice on the same event, it eventually will run twice, and something double charges, double grants, or double emails.

Out of order delivery means retries and parallel delivery workers can land events for the same object in a different sequence than they were generated. A naive handler that does "set local status = whatever this payload says" can process a newer event, then process an older retried one, and stomp correct state with stale data, silently "resurrecting" a subscription that a later subscription.deleted had already correctly canceled. The fix is comparing an event timestamp (or a monotonic version) against what's already stored, and refusing to apply anything older.

Signature verification exists because your webhook endpoint is a public URL, anyone who finds it can POST a fake invoice.payment succeeded and try to get free access. Providers sign each payload with a secret shared only with you, typically an HMAC in a request header; verification means recomputing that signature from the raw request body and comparing it, not the parsed and re serialized JSON, because reparsing can reorder keys or normalize whitespace and silently break byte for byte HMAC comparison. Skipping this is the single most common critical mistake in webhook handlers, because everything "just works" in development (you're testing with real payloads) and the hole only surfaces once someone hostile finds the endpoint in production.

Idempotency runs in two directions, worth keeping distinct: outbound keys are ones you attach to write requests you send to the provider, so a retried request on your end (your HTTP client timed out, you don't know if the first attempt landed) gets recognized as a retry rather than creating a duplicate object. Inbound deduplication is what you build on the receiving side, so processing the same incoming event twice has no additional effect the second time. The load bearing one for this rung is inbound, because you don't control how often the provider retries at you, you fully control how your handler behaves when it does.

The pattern that holds up in production: verify signature becomes check for a duplicate event id (via a database unique constraint, not an in memory or application level check, because two concurrent deliveries of the same retried event can both pass an app level check before either finishes writing, only a DB constraint closes that race atomically) becomes persist the event and apply its effect inside one transaction becomes return 2xx fast. Slow side effects (sending an email, pinging analytics) get pushed to after the fast ack or to a background worker, because providers enforce response timeouts and treat a slow response as a failure worth retrying, which now races your own still running first attempt.

Worked example.

An invoice.payment failed event fires. Delivery attempt one: your server verifies the signature, inserts the event id into a webhook events table with a unique constraint, and inside that same transaction sets the subscription's local status to past due and kicks off the dunning flow (Part 8), then returns 200. But the network drops the response before the provider sees it, so the provider retries the identical event five minutes later. Delivery attempt two: signature verifies again, but the insert into webhook events hits the unique constraint and fails, meaning the effect (status already set, dunning already started) never runs a second time. The handler returns 200 anyway, because "already processed" is a correct, boring outcome, not an error.

Self quiz.
Why is at least once delivery not an edge case to defend against occasionally, but the normal operating condition to design for?
Why must signature verification happen against the raw request body rather than the parsed and re serialized JSON?
Why does an app level "have I seen this event id" check fail to actually prevent duplicate effects, and what closes the gap?

Part 8, Dunning Keeper: Dunning and Failed Payments.

The Handle: A failed charge isn't a lost customer yet, dunning is the polite, automated argument with a declined card, and the grace period is how long you keep the lights on while you have it.

The mechanism.

Churn splits into two kinds, and the split matters because they call for completely different responses. Voluntary churn is a customer deciding to leave, they click cancel, nothing more to do but make the offboarding clean. Involuntary churn is a customer who never decided to leave at all, their renewal charge simply failed, usually for a mundane reason (an expired card, insufficient funds, a bank's fraud filter, or a required authentication step like 3 D Secure that never got completed). Involuntary churn is the recoverable kind: the customer still wants the product, they just have a payment problem, and a good chunk of involuntary churn resolves itself if you give it a structured, automated chance to.

That structured chance is dunning: failure becomes automatic retries on a schedule becomes notification emails prompting the customer to update their payment method becomes subscription status moves to past due while this plays out becomes eventual resolution, either a successful retry (recovered) or exhausting the retry schedule and moving to cancellation or a written off (uncollectible) invoice. Most providers ship a "smart retry" feature, timing retries based on patterns like typical payday cycles or bank specific decline behavior, that meaningfully outperforms a naive fixed schedule; this is a provider feature to configure and lean on, not something worth hand rolling, because the provider has aggregate data across many more attempts than any single business will ever see.

The design decision that's genuinely yours to make sits at the intersection of dunning and entitlements: what happens to access while a subscription sits in past due? Two policies, both legitimate, with a real tradeoff:
Cut access immediately on first failure, protects you from giving away product to accounts that may never pay again, but risks frustrating a customer whose card simply expired and who was always going to update it within a day.
Hold the door during a grace period, keep access live for some window while retries run, on the bet that most past due accounts resolve themselves and you'd rather not interrupt a paying in spirit customer over a transient card hiccup. The tradeoff is carrying some risk (and some cost, if the product has marginal cost per active user) on accounts that ultimately don't recover.

Neither policy is universally correct, it's a product and risk decision, not an engineering one, but it has to be a deliberate decision, made explicit in the entitlement logic, rather than an accident of whatever the past due webhook handler happened to do. Recovery flows matter too: the update card and retry now UI you offer a past due customer is often the highest leverage screen in the whole billing surface, because it's the last chance to convert an involuntary churn back into a healthy subscription before the retry schedule runs out.

Worked example.

A renewal charge fails on the 3rd, the card expired last month and the customer hasn't noticed. The provider's automatic retry schedule attempts again on, say, day 3 and day 7 after failure (exact cadence is provider configured, never assume specific numbers), sending a dunning email at each attempt prompting a card update. The subscription sits in past due the whole time. If the product chose "grace period," the account keeps full access through this window, a reasonable bet, since expired card failures resolve at a high rate once the customer sees the email. On day 8, the customer updates their card via a self serve billing portal link from one of those emails, the retry succeeds, the subscription flips back to active, and nothing about their access ever visibly changed. If instead the retries had exhausted with no card update, the subscription would move to canceled (or the invoice to uncollectible), and that transition, not the original failure, is what should finally revoke access if it hadn't already been cut at grace period's end.

Self quiz.
Why is involuntary churn described as "recoverable" in a way voluntary churn isn't?
What two access policies can a product choose for a past due subscription, and what's the real tradeoff between them?
Why is smart retry logic generally treated as a provider feature to configure rather than something to hand roll?

Part 9, Usage Meterer: Usage Metering and Aggregation.

The Handle: Usage billing is a counting problem wearing a money hat, count each event exactly once, sum it inside the right window, and hand the provider the total, not the firehose.

The mechanism.

Usage based pricing (Part 3's metered model, and the usage component of hybrid plans) requires your system to do something flat and per seat plans never ask of it: capture what actually happened, not just track a quantity you set. That's a four stage pipeline, and each stage has a specific failure mode to design against:
Capture usage events. Every billable action, an API call, a message sent, a GB processed, gets recorded as an event with enough identifying information to dedupe it later (an event id, ideally one your own system generates deterministically from the action itself, like a request id, rather than one assigned after the fact).
Store idempotently. This is the same idempotency discipline as Part 7, applied to your own ingestion path instead of the provider's webhooks: if the same usage event gets submitted twice, a retried client request, a duplicate queue delivery, it must not get counted twice. Dedupe on event id with a database uniqueness guarantee, the same pattern as inbound webhook handling.
Aggregate into a billable quantity. Raw events aren't what you report, you sum them within a window (typically the current billing period) into a single quantity. This is where a high water mark or period cutoff matters: you need a clear, unambiguous boundary for "which period does this event belong to," or events near a period boundary can get double counted (summed into both the closing and the opening period) or dropped (falling into neither).
Report the aggregated quantity to the provider. You hand the provider a number, "1,432 units this period", not the underlying event stream. The provider uses that reported quantity, against the metered Price's rate, to generate the usage based line item on the next invoice.

A structural fact worth internalizing because it explains a lot of confused support tickets: metered charges settle in arrears (at period end), while flat and per seat charges bill in advance (at period start). You know a customer owes $15/seat for next month before the month happens, quantity is a fact you already have. You cannot know a customer's usage based charge for August until August is actually over, because usage is a fact only observable in retrospect. This is why a single hybrid invoice often mixes a forward looking flat line item with a backward looking usage line item, and why "why does my bill show usage from last month" is a correct, expected description of the mechanism, not a bug.

The reconciliation habit that catches drift early: periodically compare what you reported to the provider against your own event store's sum for the same window. If they disagree, something in the aggregation or reporting pipeline has a bug, a race in the window cutoff logic, a batch report that silently failed partway, and it's much better to catch that by comparing your own numbers against your own ledger than to wait for a customer to notice their bill looks wrong.

Worked example.

An API metering product logs one event per API call, tagged with the calling account's id, a timestamp, and a request id generated by the client (so retried requests carry the same id and dedupe correctly). A background job runs hourly, summing new events into a running per account, per period counter, using the account's subscription period boundaries (not calendar month boundaries, which would misalign with a billing anchor that isn't the 1st) as the window. At the end of each billing period, the job reports the final summed quantity to the provider's usage record endpoint for that subscription's metered Price. Two weeks later, an account disputes their bill; the team pulls the raw event log for that account's exact period window, sums it independently of the production aggregation job, and confirms the reported number matches, closing the ticket with evidence instead of a guess.

Self quiz.
Why must usage events be stored idempotently, and what does "idempotent" mean concretely in the context of a duplicate API call event?
Why do metered charges bill in arrears while flat and per seat charges bill in advance, what makes usage fundamentally different?
What's a high water mark / period cutoff for, and what goes wrong near a period boundary if you don't have one?

Part 10, Billing Architect: Reconciliation and Billing Architecture.

The Handle: A billing system is two ledgers pretending to be one, mastery is knowing exactly where they're allowed to disagree, for how long, and the job that quietly walks them back into agreement.

The mechanism.

Every rung before this one built one piece of a system that has, at its core, two separate ledgers that are supposed to agree: the provider's money truth and your database's access truth, kept in sync by webhooks. This rung names the problem that's been implicit the whole time, those two ledgers will drift, no matter how carefully you build the sync channel, because the channel (webhooks) can fail in ways that are individually rare but collectively inevitable at scale: a handler bug on a rarely hit event type, a brief outage during a delivery window that exhausts even the provider's retry budget, a race condition nobody noticed in testing. Reconciliation is the deliberate, scheduled process of detecting that drift and healing it, a job that periodically walks provider state and local state side by side, finds disagreements, and, for each field, applies a predetermined rule for which side wins.

That "which side wins, per field" question is worth being explicit about, because it's not uniformly "the provider always wins" even though that's the default rule from Part 2. For most fields, subscription status, current period end, price id, yes, the provider is authoritative and reconciliation means overwriting your local copy. But a few fields genuinely originate in your system (an internal note on why a manual comp period was granted, for instance) and reconciliation there means the opposite, or means flagging the conflict for a human rather than silently picking a side. A reconciliation job that blindly overwrites everything from the provider without this per field awareness can erase legitimate local state it never should have touched.

A handful of money adjacent operations reliably manufacture the kind of discrepancy reconciliation exists to catch, and each deserves explicit handling rather than being treated as a variant of a normal invoice:
Refunds, money returned to the customer after collection. A refund changes the provider's revenue record but doesn't automatically change your entitlement state or your own internal ledger unless you wire that connection deliberately; a refunded invoice that still shows the account with full paid access is a classic drift.
Credits / credit notes, an adjustment applied to a customer's balance or a future invoice, distinct from a refund (money already returned) in that a credit is typically applied forward against something not yet billed.
Mid period adjustments, anything from Part 6's proration mechanics to a manual support team comp, that touch the invoice total outside the normal renewal flow, and therefore outside the code path most heavily tested.

Each of these needs an explicit answer to "how does this event flow back to entitlements, and how does it flow back to our own ledger", treating them as edge cases of the happy path, rather than first class flows with their own webhook handlers and reconciliation checks, is where a lot of billing system technical debt accumulates.

Tax and VAT deserve one honest paragraph here, not because this guide can tell you rates (it can't, and shouldn't try) but because their existence as a real legal obligation needs to register before you ship: depending on where your customers are, you may be required to calculate, collect, and remit sales tax or VAT, and the rules for who is responsible for that (you, or a payment facilitator acting as merchant of record) vary by jurisdiction and by how your provider relationship is structured. This is not a number to invent or a detail to defer indefinitely, it's a compliance obligation that belongs on the same "verify with current authoritative sources, don't guess" shelf as PCI scope from Part 2. Most providers offer a tax calculation add on or integration; whether you need it, and how it's configured, is a decision made with real research (or a professional), not a guess baked into a price object.

Zooming out to the full system, held at once: the provider is money truth. Your database is access truth, cached from the provider. Webhooks are the sync channel that keeps the cache honest in near real time. Reconciliation is the safety net for when that channel silently fails, and naming which layer defends against which failure mode is the diagnostic instinct this whole guide has been building toward: a customer complaint about billing state is almost always resolved by asking "which of these four layers is disagreeing with which other layer, and why," rather than by guessing at the specific bug from scratch each time.

Worked example.

A monthly reconciliation job pulls every active local subscription, batch fetches the corresponding provider subscription objects, and diffs status, current period end, and price id field by field. It finds one account: local says active, provider says canceled (canceled three weeks ago). Tracing back, the customer.subscription.deleted webhook for that event is nowhere in the webhook events log, it was never delivered, or was delivered during a brief outage window and exhausted the provider's retry budget before the endpoint came back up. The reconciliation job applies the provider wins rule: sets local status to canceled, and, because this is exactly the "churned customer still has access" failure named in Part 5, triggers the same entitlement revocation logic the webhook handler would have run, closing a gap that had been open, invisibly, for three weeks.

Self quiz.
Why is "the provider always wins" not a complete answer to "which side is authoritative during reconciliation", what's the exception, and why does it matter?
Name three money adjacent operations that reliably manufacture drift between provider and local state, and explain why refunds specifically don't automatically flow through to entitlements.
Holding the whole system at once, provider, database, webhooks, reconciliation, which layer defends against which specific failure mode? Answer for all four.

Closing: the whole ladder in one breath.

A subscription sells access over time, not a thing once (1). The provider is the vault for money and cards; your database holds pointers to that vault, never the contents (2). Pricing models are the shapes a price page can take, translated faithfully into price objects that are written in ink (3). A subscription is a state machine that bills itself on a cycle and anchor, generating invoices that move through their own draft to paid lifecycle (4). What a plan unlocks is a translation only your system owns, cached locally as entitlements that can drift from the plan in two directions (5). Changing a live subscription mid cycle is a fair settlement problem the provider does the arithmetic for, while you own the policy of when and whether to prorate (6). Everything above this line assumes the provider can tell you what happened, but that telling arrives at least once, out of order, and must be verified and deduplicated before it's trusted (7). A failed renewal isn't a lost customer yet; dunning is the automated, structured chance to recover it, and grace periods decide how generous that chance is (8). Usage based billing turns metering into a counting problem, capture once, aggregate in a window, report the sum, settle in arrears (9). And because no sync channel is perfect, reconciliation is the standing job that walks provider truth and your truth back into agreement, catching refunds, credits, and silent webhook failures before a customer has to report them for you (10). Two ledgers, one channel keeping them honest, one net for when it fails, that's the whole system.


Part 5. Recurring Vs One Time.

Recurring vs One Time.
A subscription doesn't sell a thing, it sells the right to keep using a thing, for as long as money keeps arriving.

Tier: 1/10 Access Grantor Lesson handle:

Intuition.

Picture two vending machines standing side by side.

The first one is ordinary: you insert money, it drops a candy bar, the transaction is over. The machine doesn't know you. It doesn't care if you come back. Money moved, an object moved, done. This is a one time purchase. It's a single event with a beginning and an end that happen in the same instant.

The second machine is stranger. You insert money and it unlocks a door. Behind the door is a room full of candy you can eat from freely, but only as long as the light above the door stays green. Every month, if you don't insert more money, the light turns red and the door locks. You didn't buy candy. You bought access to the room, for a period of time, renewed on a schedule.

That's the entire conceptual leap this lesson exists to make: a subscription is not "a purchase that happens to repeat." It is a fundamentally different kind of thing being sold, time boxed access, re granted (or revoked) on a cadence, where the product of the business is really a relationship with a clock rather than an object.

Once you take that seriously, an enormous amount of what looks like "billing complexity" turns out to be logical consequences of one sentence: access must track payment status, continuously, for as long as the relationship exists. Everything in the rest of this guide, provider boundaries, proration, dunning, entitlements, is downstream of that sentence.

What's actually happening.

The core distinction.

The right column is the whole reason this guide exists. Every row in that column implies infrastructure that a one time purchase system simply does not need.

Why "recurring" forces new vocabulary.

If you've only ever built a checkout flow, your mental model is probably: user pays order created fulfil done. A subscription breaks every part of that model:
There is no single "the payment." There is a stream of payments, and the business has to reason about the stream, not any one event in it, did the third payment fail? Is this the customer's fourth month or fortieth? Are they in a trial that hasn't billed yet?
"Paid" is not a fact about the past, it's a state that decays. A one time purchase, once paid, stays paid forever. A subscription is "paid" only in the sense that its current period is covered, that fact literally has an expiry date built into it. This is the single biggest mental shift: think of subscription status not as a boolean you set once, but as a lease that needs continual renewal.
Access and payment are two different systems that must be kept in sync. In a one time purchase, granting access is the fulfilment step, so there's nothing to keep "in sync", it happens once. In a subscription, access must be checked continuously against a payment state that changes on its own schedule, independent of anything the user does in your app. This is the seed of the two truths / reconciliation problem that shows up over and over later in this guide (see Lessons 5 and 10), for now, just notice that it exists.
Cancellation is a first class event, not an absence of purchase. With a one time product, "not buying" and "cancelling" look the same, the customer simply doesn't come back. With a subscription, cancellation is an explicit state transition that has to be handled, because access was already granted and now has to be actively taken away (or scheduled to be taken away).

The vocabulary that follows.

Once you accept "selling access over time," a specific vocabulary becomes necessary, you'll meet the mechanics of each of these in later lessons, but you need the words now because they shape how you should read a pricing page or a contract before you ever open a provider dashboard.
Subscriber / Account, the entity whose access is being tracked. Not necessarily one human; could be a company, a workspace, a household.
Plan (or Price), the offer: what's being granted, and the cadence and amount for renewing it. "Pro, $29/month" is a plan.
Billing cycle, the recurring interval on which the subscriber is charged (monthly, annual, etc.). This is the "clock" from the vending machine analogy.
Period (current period), the specific span of time this payment covers, e.g. "Jul 14 Aug 14." Not the same as the billing cycle in the abstract, the period is one concrete instance of it.
Entitlement, what the subscriber is actually allowed to do or access right now, derived from their plan and payment status. (Full treatment in Lesson 5, for now, just know that "has a subscription" and "is entitled right now" are different claims.)
Renewal, the automatic act of charging again to extend the period and keep entitlement alive.
Churn, the event of a subscriber's access ending, either because they cancelled (voluntary churn) or because payment failed and was never recovered (involuntary churn, the subject of Lesson 8).
Grace period, a window after a failed renewal during which access is not yet revoked, giving payment a chance to succeed on retry.

Notice the shape of this list: almost every term is either about the clock (cycle, period, renewal) or about what the clock currently permits (entitlement, grace period, churn). That's not a coincidence, it's the same idea from the intuition section, restated as engineering vocabulary.

Takeaway: a one time sale ends at payment; a subscription's payment state and granted access must be continuously derived from an ongoing clock.
Common misconception: "A subscription is just a one time purchase on a timer, I'll build checkout, then add a cron job that charges the card again every 30 days." This is the trap almost everyone falls into on their first attempt, and it quietly reintroduces every problem this guide is about to spend nine more lessons solving. A naive recurring charge cron job doesn't know what to do when a card is declined, doesn't track that a customer is between periods versus lapsed, doesn't handle someone changing plans mid cycle, and has no concept of entitlement separate from "did the last charge succeed." Subscriptions aren't a scheduling feature bolted onto checkout, they're a different object model, which is exactly why a real payment provider gives you dedicated objects (customer, subscription, invoice) instead of just letting you replay a charge on a timer. That's the subject of Lesson 2.

Why this matters before you touch any code.

This lesson has no code in it on purpose. The workflow below is a thinking exercise, not an implementation step, because the single most expensive mistake in billing systems is architectural, made in the first hour, before any provider is chosen: treating a subscription's state as something you compute fresh each time from "did the last charge go through," instead of treating it as a durable thing that persists between charges and has its own lifecycle. Get the mental model right here, and every later lesson (proration, webhooks, dunning) is "add a feature to a clock." Get it wrong here, and every later lesson is "patch a special case into a checkout form."

The workflow (copy this).

Use this as a translation exercise whenever you're handed a pricing page, a sales contract, or a vague feature request and need to figure out whether you're looking at a one time sale or a subscription in disguise (they hide as each other more often than you'd expect).
Ask: "What ends, and when?"
If the answer is "nothing, once they have it, they have it forever," it's one time. If the answer is "access ends unless something renews it," it's recurring, no matter how it's billed.
Ask: "Is there a clock, or just an event?"
A one time purchase is a point on a timeline. A subscription is an interval that repeats. If you find yourself needing to say "per month" or "per year" to describe the price, you have a clock.
Identify the period. Don't accept "monthly" as sufficient, get the actual start and end of the current period you're reasoning about. This is the concrete instance of the abstract billing cycle, and almost every later bug in this guide (proration errors, wrong invoice dates, entitlement drift) traces back to conflating "the cycle" with "this period."
Identify what "entitled" means, separate from "paid." Write down, in one sentence, what the subscriber can do if entitled and can't do if not. If you can't write that sentence, you don't yet know what you're selling access to, go find out before building anything.
Name the failure mode. For a one time purchase, ask "what if the payment fails" (answer: no order is created, trivial). For a subscription, ask "what if a renewal fails", and notice this is a much harder question, because the subscriber already has access, granted from a previous successful period, and now you must decide what happens to it. Don't answer this yet (Lesson 8 does), just confirm you've noticed the question exists.
Only now, choose a billing model (flat/seat/usage/hybrid, Lesson 3) and a provider (Lesson 2). Doing this first, before steps 1 5, is how teams end up hand rolling a fragile cron based charge loop instead of using a subscription object model built for exactly this problem.

Takeaway: decide what kind of thing you're selling before you decide how to bill for it, the model dictates the architecture, not the other way around.

Produce the artifact.

Take a real (or realistic) offer, your own product's pricing page, or one you know well (a streaming service, a SaaS tool, a gym), and write a short Access Statement for it. This is the artifact this lesson produces, and you'll reuse the habit of writing one every time you meet a new pricing model in this guide.

Format (keep it to a paragraph or two, in plain language, no code):

Example, filled in for a fictional product:

Why this artifact matters: it forces you to separate three things that beginners conflate, what's being sold, when the clock ticks, and what "entitled" concretely means, before a single provider SDK enters the picture. Every later lesson in this guide assumes you can produce one of these in under five minutes for any offer you're handed.

Pitfalls.
Treating "subscription" as a payment frequency label instead of an access model. If your design doc says "we'll just charge the card every month," stop, that describes a cron job, not a subscription system. The question is never "how often do we charge," it's "how is access continuously derived from payment state."
Forgetting that access, once granted, has to be actively revoked. One time purchases never require a "take it away" code path. Subscriptions always do (cancellation, non renewal, failed payment). Teams that build the "grant" path and never seriously design the "revoke" path end up giving away free access indefinitely when payments fail silently.
Conflating "billing cycle" (the abstract interval) with "period" (the concrete dates). This looks pedantic here but causes real bugs later: proration math, invoice date math, and entitlement expiry all operate on the concrete period, not the abstract cycle name.
Assuming the subscriber is always a single end user. "Subscriber" is deliberately a generic term, team plans, household plans, and API key based subscriptions all exist, and the entity holding the subscription is often not the entity using the product. Get this wrong and your entitlement checks end up hard coded to "the logged in user," which breaks the moment you sell a team plan.
Designing the happy path only. Because a one time purchase's failure mode is trivial (payment fails, no order, nothing to unwind), it's easy to carry that intuition into subscriptions and underestimate how much of the system exists purely to handle the unhappy paths of an ongoing relationship. Lessons 6 8 are almost entirely about this.

Terms used.
Subscriber / Account, the entity whose access is tracked over time.
Plan / Price, the specific offer: what's granted, at what cadence, for how much.
Billing cycle, the abstract recurring interval (e.g. "monthly").
Period (current period), the concrete start/end dates of the span currently paid for.
Entitlement, what an account may actually do right now, derived from plan + payment status (full treatment: Lesson 5).
Renewal, the automatic recurring charge that extends the period.
Churn, access ending, voluntarily (cancellation) or involuntarily (failed payment recovery, Lesson 8).
Grace period, a window after a failed renewal before access is revoked.
Access Statement, this lesson's artifact: a short plain language description of what's sold, the cycle, and the entitlement rule.

Going deeper.
Read your own product's (or a product you admire's) terms of service or cancellation policy, it's usually the most precise plain language statement of the entitlement rule and grace period a company has actually committed to, and it's a good real world Access Statement to reverse engineer.
Notice how many "one time purchase" products are quietly recurring in disguise, game "seasons," annual "license renewals," domain registrations. Try writing Access Statements for a few; the exercise sharpens the eye you'll need for the rest of this guide.
Keep an eye out, as you move through this guide, for every place a lesson says "the provider tracks X", that's the provider boundary from Lesson 2, and it only makes sense once you've internalized that what's being tracked is a lease on access, not a receipt for a purchase.

Check yourself.
In your own words, what is the single sentence that explains why subscriptions need so much more infrastructure than one time purchases?
What's the difference between a "billing cycle" and a "period," and why does the distinction matter?
Why is "revoke access" a first class code path for subscriptions but not for one time purchases?
A friend says: "I'll build a subscription by writing a cron job that charges the saved card every 30 days." What's the core problem with that plan, independent of which provider they use?
Write the entitlement sentence for a product you use that has a free tier and a paid tier.

Answers
Access must be continuously derived from an ongoing, decaying payment state ("a lease that needs continual renewal"), not granted once as a permanent fact, that single requirement is the source of nearly every later complexity (proration, webhooks, dunning, entitlements).
The billing cycle is the abstract recurring interval (e.g., "monthly"); the period is the concrete start/end date range of one specific instance of that cycle (e.g., "Jul 14 Aug 14 2026"). Confusing them causes real bugs in proration and entitlement expiry math because those calculations need actual dates, not an abstract cadence label.
One time purchases never grant access before the payment is confirmed successful, so there's nothing to take back if something goes wrong later. Subscriptions grant access up front for a period and then must actively watch for the period ending or a renewal failing, meaning "take access away" is a code path that has to exist and be exercised regularly, not just a theoretical edge case.
A charge on a timer cron job has no model of subscription state, it doesn't know what to do when a charge fails, can't distinguish "between periods" from "lapsed," has no way to represent a mid cycle plan change, and conflates "did the last charge succeed" with entitlement. It's missing the durable, provider managed subscription object model (Lesson 2) that's built specifically to handle these cases.
Answers will vary, but should follow the pattern: "If the account is on the paid plan / active, it can specific capability; if not, it can only reduced capability." The exercise is testing whether the entitlement rule can be stated concretely, not whether any particular product is chosen.

TL;DR.
A subscription sells access over time, not a thing, the product is a relationship with a clock.
One time purchases are single events (pay access forever); subscriptions are ongoing states (access = payment status, continuously re evaluated).
Key vocabulary: billing cycle (abstract interval) vs period (concrete current span), entitlement (what's allowed right now), renewal, churn, grace period.
Access, once granted in a subscription, must have an explicit revoke path, this doesn't exist in one time purchase systems and is easy to under build.
Don't conflate "charges repeat" with "it's a subscription system", a cron job that replays a charge is not a subscription architecture; it's missing the durable state model providers exist to supply (Lesson 2).
Before choosing a provider or pricing model, write an Access Statement: what's sold, the cycle, the concrete period, and one plain language entitlement sentence.
The renewal failure question ("what happens to access when a renewal fails?") should be named now and answered later (Lesson 8), don't skip naming it.


Part 6. The Provider Boundary.

The Provider Boundary.
Cards never touch your servers, and the provider, not your database, is the source of truth for whether money moved.

Tier: 2/10 Boundary Keeper Lesson handle:

Intuition.

You are not going to build a payment processor. You are going to build a thin, careful layer around one. That sentence is the whole lesson, but it takes a while to feel true in your hands, because the temptation to "just store the card" or "just track subscription status in a column" is enormous and it looks harmless every single time.

Think of the provider, Stripe is the shape everyone in this industry has converged on, so we'll use it as the reference vocabulary, as a bank teller standing between you and your customer's money. You never touch the cash. You hand the teller a request ("charge this customer $X for this thing"), the teller does the actual movement of funds, and hands you back a receipt. Your job is to keep good records of what the receipts say, and to build your product's behavior (does this account get access? how many seats do they have?) on top of those records, never on top of a guess about what the teller is doing right now.

The reason this matters isn't abstract compliance theory. It's that money has two properties software developers aren't used to designing for: it's regulated (PCI DSS, and depending on where your customers are, a pile of other frameworks), and it's adversarial (people will find every gap in your reasoning about state, did the charge really go through? did they really cancel?, and either accidentally or on purpose end up on the wrong side of it). A boundary that a third party enforces for you, with your name nowhere near raw card data, collapses both problems into "trust the provider's object model and verify everything through its events."

What's actually happening.

Every major payment provider models the same handful of real world entities, because the real world only has a few moving parts here. Learn the model once and the vocabulary transfers.
Customer, a record representing the person or account paying you. Not a card. Not a subscription. Just an identity the provider can attach payment methods, subscriptions, and invoices to.
Payment Method, a tokenized representation of a card (or bank account, or wallet) that the provider stores. You receive a token like pm 1N., never the PAN (the 16 digit card number). This token is useless to anyone who steals your database, it only works inside the provider's system, scoped to your account.
Price (sometimes called a Plan in older APIs), a specific amount, currency, and billing interval attached to a Product. "Pro plan, monthly, $49" is a Price. The Product ("Pro plan") is the thing being sold; the Price is one way of selling it. This split is what lets you have monthly and annual variants of the same product without duplicating the product concept.
Subscription, a Customer bound to one or more Prices on a recurring schedule. This is the object that says "keep billing this customer this amount on this cadence until something changes."
Invoice, a bill generated for a Customer, either automatically (each billing cycle) or on demand. An invoice has line items, a total, and a status describing whether it's been paid.
Charge / Payment Intent, the actual attempt to move money for an invoice (or a one time purchase). This is where success/decline/3 D Secure friction happens.
Webhook Event, an asynchronous notification the provider sends to your server when any of the above objects change state. This is how you find out what happened; you do not poll.

The object model looks like this:

Everything your app needs to reason about money is one of these six shapes, the relationships almost never change even as the pricing model on top gets complicated.

The critical design decision that falls out of this model is where the boundary sits. Draw it as a sequence, because the direction of each arrow is the entire point:

The card data path (top) never routes through your server at all, the token path (bottom) is the only thing you ever handle.

Notice that the raw card number takes a path that starts and ends at the browser and the provider, your server is never in that leg. The browser talks directly to provider hosted JavaScript (an iframe or a tokenizing SDK) that captures the card and exchanges it for a token before your server ever sees a request. Your server only ever handles the token. This isn't a suggestion for how to be extra safe, it's the mechanism by which you avoid being in scope for the strictest tier of PCI DSS compliance. If a card number ever transits or touches storage on infrastructure you control, you've taken on an obligation (audits, network segmentation, staff training, incident response) that is completely disproportionate to what most product teams are equipped to carry. Provider hosted tokenization fields (think Stripe Elements, Stripe Checkout, or the equivalent from any comparable processor) exist specifically so you can say, truthfully, "cardholder data never touches our servers."

The second half of the boundary, the async arrow at the bottom of that diagram, is just as important as the first. When you call the provider's API to create a subscription, the response you get back is a snapshot, not a promise. It tells you what the object looked like at that instant. But subscriptions and invoices continue to change state after that, a payment authorizes, then settles, then might get disputed; a subscription's first invoice might still be processing. The provider's webhook stream is the only channel that reliably tells you about state changes over time, including ones that happen entirely outside your API calls (a customer updates their card in the provider's customer portal, a bank reverses a charge weeks later). This means your local database should treat webhook events as the write path for billing state, and treat direct API responses as, at best, an optimistic hint you're willing to overwrite the moment a webhook disagrees.
Common misconception: "I called and got back, so the subscription is active, I can flip the account to paid right now." The API call succeeded, meaning the object was created, but "active" in that response is a snapshot that can be superseded within milliseconds by the invoice actually failing to collect. Treat the synchronous response as a hint for optimistic UI ("nice, looks like that worked, show a spinner to checkmark") and treat the corresponding webhook as the actual authorization to grant access.

There's a name for the discipline this implies: the provider owns money truth. Your database is allowed to have an opinion about billing state, and that opinion is genuinely useful (you query your own DB constantly, you don't hit the provider's API on every request), but it is always a cached copy of a fact that lives elsewhere. When your cache and the provider disagree, the provider wins, full stop, no exceptions for "but our logs show X" or "the user swears they paid." This single rule resolves an enormous number of support tickets and on call pages before they start, because it tells you exactly which system to trust when two sources of billing state disagree, and it's the seed of the "two truths drift" problem you'll formalize two rungs from now.

The workflow (copy this).

This is the sequence you implement once and reuse for every "customer sets up billing" flow:
Create the Customer record early, ideally at account signup or the moment they enter a checkout flow, before they've entered any payment info. Store the provider's customer id (cus.) on your own user/account row immediately. This id is the join key between your DB and the provider for the account's entire lifetime.
Collect payment details client side only, using the provider's hosted field/SDK (Elements, Checkout, a mobile SDK's equivalent). Your frontend never sees the raw PAN in a form field you control, it hands the provider's script a DOM node and gets a token back.
Send only the token to your server. Your server calls the provider's API to attach that payment method to the Customer, then creates the Subscription against the desired Price.
Treat the synchronous response as UI feedback, not as ground truth. Show the user "processing" or an optimistic success state, but don't unlock the paid feature yet.
Register a webhook endpoint with the provider before you ship this flow at all, not as an afterthought. Subscribe to at minimum customer.subscription.created, customer.subscription.updated, invoice.paid, and invoice.payment failed (naming varies by provider, but this event set is universal).
Grant or revoke access only from the webhook handler, keyed off the event's subscription/invoice id, looked up against your local record via the provider's id, never off a value the client sent you.
Never let the client tell you the price. The Price id/amount is looked up server side from your own catalog mapping, not accepted from a request body, otherwise a modified client request could ask for a $1,000 product at the $1 Price id.

Produce the artifact.

Sketch (as text, or in whatever your team uses for architecture diagrams) your own account/billing schema's minimum viable shape, mapped explicitly to the provider's ids. Even before you write a line of billing code, this artifact forces you to commit to the boundary instead of drifting into "just cache the card" territory.

Write down, in one sentence per row, which system is allowed to write each column. If you can't answer "webhook handler, and only the webhook handler" for status, you've found a place where your app might race ahead of what the provider actually confirmed, go fix that before building anything on top of it.

Pitfalls.
Storing raw card numbers "just for this one edge case." There is no edge case that justifies it. If you think you need it, you need a provider feature (saved payment methods, off session charging) you haven't found yet.
Trusting the synchronous API response as final state. As covered above, always let the webhook confirm before granting anything durable.
Letting the client dictate price or plan. Look up the Price id server side from a slug or plan name the client sends; never accept a raw amount or Price id from the client for anything that affects what gets charged.
Building your own "is this card valid" or "is this subscription active" logic by inspecting card metadata yourself. That's the provider's job; your job is to read the status field it gives you.
Skipping webhook setup until "later." Teams that build the happy path checkout first and bolt on webhooks afterward almost always ship a window where synchronous response optimism silently grants access that a subsequent failed payment should have revoked. Wire webhooks in from lesson one of implementation, even in a skeleton form.
Conflating the Customer object with your User/Account object. They are related, not identical, a provider Customer is a billing identity, and one of your accounts might in principle have zero, one, or (in team/org billing) a shared Customer. Keep the ids distinct and the mapping explicit.

Terms used.
Provider, the third party payment processor (Stripe shaped) that holds card data and moves money on your behalf.
Tokenization, replacing a sensitive card number with an opaque reference (a token) that's meaningless outside the provider's system.
PCI DSS, the security standard governing anyone who stores, processes, or transmits cardholder data; tokenization is the standard way small teams avoid being in its strictest scope.
Customer, the provider's object representing a billable identity, distinct from your own user/account record.
Payment Method, a tokenized, reusable reference to a card or other funding source.
Product / Price, the provider's split between "the thing being sold" and "a specific way of pricing it" (amount, currency, interval).
Webhook, an HTTP callback the provider sends to your server when an object changes state, used as the authoritative async notification channel.
Money truth, this lesson's shorthand for the rule that the provider's state is authoritative whenever it disagrees with your local cache.

Going deeper.
Read your provider's documentation on hosted tokenization fields (e.g., Stripe Elements / Checkout) end to end once, paying attention to exactly which network requests originate from your server versus the browser, you'll see the boundary drawn in the actual request log, not just in a diagram.
Look at the PCI DSS Self Assessment Questionnaire tiers (SAQ A vs. SAQ D) to understand concretely what "never touching card data" buys you in audit burden, you don't need to memorize the compliance detail, just internalize that the gap between the tiers is enormous.
The next rung (Pricing Models) builds directly on the Product/Price split introduced here, nothing about how much to charge makes sense until this who owns what data boundary is solid.

Check yourself.
Why can't your server simply accept a card number from a form field and forward it to the provider's API itself?
A checkout request returns a Subscription object with synchronously. Is it safe to grant the user paid access at that point? Why or why not?
What's the difference between a Product and a Price, and why does the provider model them separately?
If your local subscriptions table and the provider's dashboard disagree about a customer's status, which one is correct, and why is that the rule?
Where should the mapping from "which plan did the user click" to "which Price id gets charged" live, client or server, and what goes wrong if you get it backwards?

Answers
Because doing so puts raw cardholder data on infrastructure you control, pulling you into the strictest PCI DSS compliance scope. Provider hosted tokenization fields capture the card directly from the browser and hand your server only a token, so cardholder data never transits or touches storage on your systems.
No, not durably. That response is a snapshot of the object at creation time; the invoice behind it can still fail to collect moments later. Use it for optimistic UI feedback, but grant lasting access only once the corresponding webhook (e.g., invoice.paid) confirms it.
A Product is the thing being sold conceptually ("Pro plan"); a Price is one specific way to charge for it (amount, currency, interval, e.g., monthly vs. annual). Separating them lets you offer multiple pricing variants of the same product without duplicating the product concept.
The provider is correct, because it's the system that actually moves money, your database is always a cached copy of that fact, never the source of it. This is the "provider owns money truth" rule.
Server side, looked up from a slug/plan identifier the client sends. If the client can send a raw amount or Price id directly, a modified request can ask for arbitrary pricing that your server would then honor.

TL;DR.
The provider (Stripe shaped) models six recurring shapes: Customer, Payment Method, Product/Price, Subscription, Invoice, Charge/Payment Intent, plus Webhook Events as the async notification channel.
Cards are tokenized client side by provider hosted fields; your server only ever sees a token, keeping you out of the strictest PCI DSS scope.
Synchronous API responses are snapshots, not promises, grant durable access from webhooks, not from the create subscription response.
Rule of the rung: the provider owns money truth, when your DB and the provider disagree, the provider wins.
Never accept a price/plan identifier from the client for anything that affects what gets charged; resolve it server side from your own catalog.
Store the provider's Customer id on your account record immediately, before payment details are even collected, it's the permanent join key.
Register webhooks before shipping the happy path, not after.


Part 7. Pricing Models.

Pricing Models.
Flat, per seat, usage, tiered, and hybrid pricing are different answers to "what quantity are we billing," and the provider's price object is where that answer becomes code.

Tier: 3/10 Price Shaper Lesson handle:

Intuition.

A pricing page is a sales artifact. It's three or four boxes with a headline number, a list of checkmarks, and a "Contact us" link for the biggest tier. Someone in marketing built it to make the product easy to buy. Nobody built it to be easy to implement.

Your job is to take that page and turn it into objects the provider can bill against, without losing the shape of what was promised. This is harder than it sounds because pricing pages lie by omission. "$49/month" doesn't say whether that's per account or per seat. "Usage based" doesn't say whether usage is metered per API call, per GB, or per something you haven't defined an event for yet. "Custom pricing" means a human is going to type numbers into a dashboard that don't exist as a public price ID.

The core skill in this lesson is translation: every box on the pricing page becomes one or more price objects in the provider, attached to a product, and your subscription logic references those objects by ID, never by re deriving the dollar amount yourself.

What's actually happening.

Recall from Lesson 2 that the provider owns three tiers of object: products (the thing being sold, e.g. "Pro Plan"), prices (a specific way to charge for that product, amount, currency, interval, and billing scheme), and subscriptions (a customer attached to one or more prices, running on a cycle). Lesson 3 lives entirely inside the price object, because that's where "how much" and "for what quantity" get defined.

A price object needs to answer four questions:
What's the unit? A flat monthly fee, a seat, an API call, a gigabyte, a support ticket.
What's the billing scheme? Per unit (multiply quantity by a fixed rate) or tiered (the rate changes as quantity crosses thresholds).
When does the amount get set? At subscription time (flat, seat) or after the billing period closes (usage, because you don't know the quantity until the period is over).
Is it standalone or does it stack with other prices? A subscription can hold more than one price, a hybrid plan is usually a flat "platform fee" price plus a usage price, both attached to the same subscription.

That fourth point is the one people miss. Providers don't have a "hybrid pricing" price type. Hybrid pricing is an emergent property of a subscription holding two prices at once. There's no special object to reach for, you just attach a flat price and a metered price to the same subscription, and the invoice sums both line items.

Flat pricing.

One product, one price, (or equivalent, "not metered"), fixed amount, fixed interval. The subscription has quantity 1. This is the simplest case and the one most engineers over build for, because it feels like there should be more to it. There isn't. If your product only sells "the whole app for $X/month," you need exactly one price object per plan tier (Starter, Pro, Enterprise), and the subscription just points at whichever one the customer picked.

Per seat pricing.

Still a licensed (non metered) price, but now the subscription's quantity field matters. Quantity = number of seats. When a seat is added, you don't create a new price, you update the subscription's quantity, and the provider prorates the difference (proration is Lesson 6's territory; for now, just know the quantity field is what moves).

The trap: "seat" is a business concept, not a provider concept. The provider only knows quantity is an integer. Your system has to define what a seat is, an invited user? An active user in the last 30 days? A named license regardless of activity?, and keep the subscription's quantity in sync with your own count of seats. If your app lets someone add a teammate without going through a code path that also calls the provider's "update subscription quantity" endpoint, the two numbers drift and you either underbill or lock out a paying seat.

Usage based pricing. There is no fixed amount at subscription time, the subscription just says "this customer is on this metered price," and the amount is computed at the end of the billing period from reported usage. This requires a billing scheme:
Per unit: every unit costs the same, e.g. a flat rate per API call.
Tiered, graduated: the first N units cost one rate, the next M units cost a different (usually lower) rate, and so on, like a graduated income tax. Total cost is the sum across tiers.
Tiered, volume: whichever tier the total quantity lands in determines the rate for all units. Crossing a threshold changes the price of everything, not just the marginal units.

Graduated vs. volume tiering is the single most common "wait, why is the invoice wrong" bug in usage billing, because the two produce very different totals for the same quantity, and it's easy to configure the wrong one or to compute an internal estimate assuming the other. Always confirm which scheme a given tiered price uses before writing any code that predicts an invoice total (e.g., a "current usage cost" widget in your app), if you guess, you will eventually guess wrong.

Usage pricing depends on metering (capturing and reporting usage events), which is Lesson 9. For this lesson, the only thing that matters is: usage pricing is a price object with no fixed amount, waiting for reported quantity.

Hybrid pricing.

A subscription with more than one price attached: typically a flat platform/base fee (licensed) plus one or more metered prices (usage). Example shape: "$99/month includes the platform, plus $0.01 per API call over 10,000." That's two prices on one subscription, a licensed price at $99, and a metered price with a tiered (or per unit, with an included quantity offset if the provider supports it) scheme for the overage.

Per seat and usage can also combine, "$20/seat/month plus $0.02 per generated report", same principle: multiple price objects, one subscription, one invoice with multiple line items.

Takeaway: the pricing page tier maps to a count of price objects, not a single formula, figure out what actually varies the bill before you touch the provider's dashboard.
Common misconception: "Tiered pricing" and "hybrid pricing" are not the same thing, and "usage based" doesn't imply "no fixed fee." Tiered describes how a single metered price's rate changes with quantity. Hybrid describes a subscription made of multiple prices, at least one of which is often flat. A plan can be tiered and not hybrid (pure usage, rate steps up with volume) or hybrid and not tiered (flat fee + straight per unit overage, no steps).

The workflow (copy this).
List every pricing page tier and, for each, every line that changes the bill. Not "what does it cost", what makes the cost different from a flat number. A checkbox feature that's included/excluded isn't pricing, it's entitlements (Lesson 5). Only quantity driven cost belongs here.
For each cost driver, classify it: fixed (same every period) becomes licensed price. Counted, provider tracked (seats) becomes licensed price with variable quantity. Counted, event tracked (API calls, GB, jobs run) becomes metered price.
For metered drivers, pick the billing scheme: per unit if the rate never changes with volume; graduated or volume tiered if the pricing page shows step downs (or step ups) at thresholds. Write down which, don't leave it implicit.
Create one product per plan concept (not per price, "Pro Plan" is a product; monthly and annual variants of Pro are two prices on that one product).
Create one price object per cost driver per plan, referencing the product. A hybrid plan gets multiple prices under the same product.
Record the provider's price ID in your own DB, mapped to your internal plan/tier identifier. Never hardcode a price ID in application code that a marketing/ops person might need to change, and never let your app compute a dollar amount itself; it should only ever pass price IDs and quantities to the provider and treat the provider's returned invoice as the source of truth for the number.
Write a test subscription against each price combination (flat, seat at qty 2+, usage with at least two tiers if tiered) and inspect the resulting invoice line items before shipping, confirm the shape matches what the pricing page promised.

Produce the artifact.

Take your own product's pricing page (or a hypothetical SaaS pricing page if you don't have one) and produce a pricing to price object map: a table with one row per pricing page tier, columns for plan name, cost drivers identified, price type (licensed/metered) per driver, billing scheme (flat/per unit/graduated/volume) per driver, and the number of provider price objects that tier requires. Add one row at the bottom for a hypothetical hybrid tier you invent (base fee + one usage dimension) to prove you can reason about a case not on the original page. This artifact is what you'd hand to whoever configures the provider dashboard, it should be unambiguous enough that they don't have to ask you follow up questions.

Pitfalls.
Treating "seat" as self evident. Define it in writing (active user? invited user? named license?) before wiring subscription quantity to anything. This is a business decision, not a technical one, and it needs to be made once, deliberately, not implicitly by whichever engineer wrote the invite flow.
Confusing graduated and volume tiering. They produce different totals for identical usage. If you build any UI that shows a customer their projected or current cost, verify the scheme against the actual price object configuration, not against your intuition of how tiers "should" work.
Computing prices client side or in application code. The moment your code contains a formula like, you've created a second source of truth that will drift from whatever the provider actually charges (rate changes, currency rounding, tax). Display estimates if you must, but label them as estimates, and let the provider's invoice be final.
One price object per customer instead of per plan. If sales negotiates a custom discount, that's a coupon/discount object applied to a subscription, not a new price object cloned for that one customer. Cloning prices per customer makes the price list impossible to audit and impossible to change globally.
Forgetting that annual vs. monthly is a separate price object, not a flag on one price. "Pro Monthly" and "Pro Annual" are two distinct price objects under the same product, each with its own ID, its own interval, and often its own effective per unit rate (annual plans are commonly discounted).
Not versioning prices when the number on the pricing page changes. Existing subscribers are usually meant to keep their original rate (grandfathering) unless you explicitly migrate them. That means the old price object needs to stay archived but referenceable, and a new price object gets created for new signups, you don't edit the amount on an existing price object that active subscriptions already reference.

Terms used.
Product, the sellable concept (e.g., "Pro Plan"); has no price of its own, only prices attached to it.
Price object, a specific way to charge for a product: amount (or metered scheme), currency, interval, billing scheme.
Licensed / non metered price, fixed amount per billing cycle, optionally multiplied by a quantity field on the subscription (used for flat and per seat pricing).
Metered price, amount computed after the billing period closes, based on reported usage quantity (used for usage based pricing).
Billing scheme, how a metered price's rate relates to quantity: per unit (flat rate), graduated tiers (rate steps apply to their portion of quantity), volume tiers (one rate applies to all quantity based on which tier the total falls in).
Quantity, the multiplier on a licensed price (seat count) or the reported consumption on a metered price (usage count); lives on the subscription for licensed prices, reported separately for metered ones.
Hybrid pricing, a subscription holding two or more price objects simultaneously (commonly one licensed + one or more metered), so a single invoice sums multiple line items.
Grandfathering, keeping existing subscribers on an older (often cheaper) price object after the pricing page changes, by not migrating their subscription to the new price.

Going deeper.
Read your chosen provider's documentation on billing schemes for metered prices specifically, confirm current terminology and exactly how graduated vs. volume tiers are configured, since exact field names and defaults are the kind of detail this lesson deliberately keeps qualitative.
Look at three real SaaS pricing pages you use personally and try the workflow above on each one before building anything, you'll find at least one page where the cost driver isn't stated clearly enough to model, which is itself a useful lesson about what pricing pages leave for engineering to figure out.
Skim ahead to Lesson 6 (Proration and Plan Changes) to see why the distinction between "quantity on the subscription" (seats) and "quantity reported per period" (usage) matters even more once a customer changes plans mid cycle.

Check yourself.

Questions
A pricing page says "$15/user/month, plus $0.05 per 1,000 API calls over the included quota." How many price objects does this plan need at minimum, and what type is each?
What's the difference between graduated and volume tiering, in terms of what happens to the marginal unit when a threshold is crossed?
Why shouldn't your application code compute the dollar amount a customer owes, even for a simple flat plan?
A pricing page changes its Pro plan from $29/month to $39/month. What should happen to existing Pro subscribers' price object, and why shouldn't you just edit the existing price object's amount?
Is "per seat" pricing metered or licensed, and what field on the subscription drives the amount?

Answers
Two, minimum: one licensed price at $15/user/month (quantity = seat count) and one metered price for the API call overage, likely per unit or tiered depending on how the "included quota" is implemented (sometimes modeled as a tier with a zero cost first bracket). This is a hybrid plan.
Graduated: only the units within each tier's range are charged at that tier's rate, crossing a threshold only changes the rate on units above it. Volume: crossing a threshold changes the rate applied to all units in the total, including ones that were already below the threshold.
Because the provider is the source of truth for money, rates, currency conversion, rounding, discounts, and tax can all affect the real amount, and a locally computed number will eventually diverge from what's actually invoiced, creating a two truths problem before the money even changes hands.
A new price object should be created for the new $39/month rate; existing subscribers stay attached to the original $29 price object (grandfathered) unless you deliberately migrate them. Editing the existing price object's amount would silently change what current subscribers are charged, which is rarely the intent and can violate what they agreed to.
Licensed (non metered), it's a fixed rate per unit, not consumption based. The subscription's quantity field (seat count) drives the total amount, and the provider multiplies quantity by the per seat rate.

TL;DR.
A pricing page tier maps to one or more price objects attached to a product, never to a formula in your code.
Flat: one licensed price, quantity fixed at 1.
Per seat: one licensed price, quantity = seat count you define and keep in sync with the provider.
Usage: one metered price, amount computed after the period closes from reported quantity; pick per unit, graduated, or volume tiering deliberately.
Hybrid: multiple prices (typically one licensed + one or more metered) on the same subscription; the invoice sums the line items, there's no separate "hybrid" object type.
Graduated and volume tiering produce different totals for the same usage, know which one is configured before predicting a bill.
"Seat" is a business definition you must write down; the provider only knows an integer quantity.
Never compute dollar amounts yourself, pass price IDs and quantities to the provider, treat its invoice as final.
Pricing changes get new price objects; existing subscribers stay grandfathered on the old one unless migrated on purpose.


Part 8. Subscription Lifecycle.

The Subscription Lifecycle.
A subscription is a state machine with a clock attached, learn its states, its heartbeat, and the two ways to stop it.

Tier: 4/10 Lifecycle Tracker Lesson handle:

Intuition.

You already know a subscription object exists on the provider side of the boundary, and you already know pricing gets attached to it as one or more price objects. What you don't know yet is what that object does once it's alive.

Think of a subscription the way you'd think of a long running process, not a database row you write once. It has a status that changes on its own, driven by a clock you don't control. Every so often, on a schedule set the moment the subscription was created, the provider wakes up, looks at the subscription, decides what's owed, generates a bill, and tries to collect it. Your application didn't ask it to do that. It just happens, on a timer, forever, until the subscription ends.

This is the part where engineers coming from CRUD app instincts get tripped up. A User row doesn't change itself at 3am. A Subscription does, its status flips, its current period end advances, an invoice gets born, money moves or fails to move, all without your code executing a single line at that moment. Your code finds out after the fact, via webhook (rung 7 covers the mechanics; this lesson covers what the events are about).

So the job of this lesson is to give you the actual shape of that clock and that state machine: what statuses a subscription can be in, what a "billing cycle" and "billing anchor" really are, what happens inside an invoice from birth to payment, and the one decision every cancel button secretly makes, right now, or at the end of what's already been paid for.

What's actually happening.

Subscription status. A subscription is not just "active" or "canceled." It moves through a small number of states, and each one has consequences for what a customer can do. In Stripe shaped systems the statuses are conceptually:
trialing, subscribed, no payment collected yet, full or partial access per your trial design.
active, subscribed, current on payment.
past due, a payment attempt failed, but the provider is still retrying (this is where dunning, rung 8, takes over).
canceled, the subscription has ended; no further billing will happen.
incomplete / incomplete expired, the first payment on a brand new subscription didn't succeed (e.g. a 3D Secure step wasn't completed), so the subscription never really started.
unpaid, retries exhausted and you've configured the provider to mark it unpaid rather than auto cancel.

The exact label set is provider specific, but the shape is universal: there is always a happy state, a healthy but not yet billing state, a struggling but not dead state, and a terminal state. Your entitlement logic (rung 5) reads this status, not a boolean "isSubscribed" flag you invented, as one of its primary inputs.

Billing cycle and anchor. The billing cycle is the recurring window a subscription bills for, monthly, annual, whatever the price object says. The billing cycle anchor is the specific day of month (or day of year) that window resets on. If a customer subscribes on the 15th, their anchor is the 15th; every invoice going forward targets the 15th, indefinitely, unless something explicitly moves the anchor (a plan change with certain proration settings, or an explicit reset).

This matters because customers don't all sign up on the 1st. Real subscription bases have anchors scattered across every day of the month. current period start and current period end on the subscription tell you exactly where in its cycle a given subscription is right now, this is the field you diff against "now" any time you need to answer "when do they get billed next" or "how much of this period is left" (which feeds directly into proration in rung 6).

The invoice lifecycle. An invoice isn't a payment, it's a bill, and it has its own lifecycle that sits inside the subscription's lifecycle:
draft, the provider has assembled line items (the recurring price, any usage, any one off charges) but nothing is final yet. This is your window to add or adjust items programmatically if your billing model needs to inject something before it closes.
open, finalized, amount is locked, payment is being attempted (or, for invoice based flows, waiting to be paid).
paid, payment succeeded. This is the event that should extend current period end and keep the subscription active.
uncollectible / void, payment failed permanently, or you or the provider wrote it off.

Every billing cycle mints a new invoice. That invoice's payment outcome is what actually drives the subscription's status transitions, active stays active because invoices keep landing on paid; active becomes past due because an invoice's payment attempt failed. The subscription status is a summary of recent invoice outcomes, not an independent fact.

Cancel now vs cancel at period end. This is the one decision every "Cancel Subscription" button in the world is secretly making, and most product teams under think it:
Cancel now (immediate): the subscription's status flips to canceled this instant. Access should be revoked this instant. Depending on your refund policy, you may owe the customer a prorated refund for unused time (rung 10 covers refunds properly, for now, just know that immediate cancellation raises the refund question and cancel at period end usually doesn't).
Cancel at period end (scheduled): the subscription keeps its active status and the customer keeps full access, but a flag (commonly cancel at period end) is set. No further invoices are generated after the current one. When current period end arrives, the provider transitions the subscription to canceled on its own, no action from your code required, though you'll get a webhook telling you it happened.

Almost every consumer SaaS product defaults to cancel at period end because customers already paid for the current period and yanking access early feels punitive and generates support tickets and chargebacks. Immediate cancellation is usually reserved for admin initiated terminations (fraud, ToS violations) or explicit "cancel and refund me now" flows.
Common misconception: "Cancel at period end" is not a scheduled job your backend has to run. You don't need a cron that checks "has this subscription's period ended, if so mark it canceled." The provider does that transition on its own clock and tells you about it via webhook. If you build your own cron to do this, you now have two systems racing to decide when a subscription ends, and they will eventually disagree.

Here's the state machine, collapsed to the transitions that matter for this lesson:

One caption is worth more than the diagram alone: every arrow here is triggered by an invoice outcome or a clock tick, never by your application code directly setting status.

Notice what's not on that diagram: your backend directly writing into the provider. You call an API to request a cancellation (now or at period end); the provider is the one that actually performs the state transition and tells you about it. This is the provider boundary rule from rung 2 showing up again here: the provider owns the state machine, you own reacting to it.

The workflow (copy this).

This is the mental checklist for reasoning about any subscription lifecycle question, building a cancel flow, debugging why an account lost access, or designing a status page.
Identify which invoice is "in flight." Every open question about a subscription's health traces back to its most recent invoice. Is it paid, open, or failed? The subscription status is downstream of this.
Read current period start / current period end, not a date you calculated yourself. Never hand roll "add 30 days" logic to guess when the next bill happens, the provider's anchor driven period fields are the source of truth, and they account for month length differences, anchor resets, and mid cycle changes that your own arithmetic won't.
Decide cancel now vs cancel at period end explicitly, in the product spec, before writing the cancel button. Don't let this default silently to whatever the SDK's first example does. State the answer, and state what happens to access and to money in each case.
Let the provider drive state transitions; your code only reacts. When you build the cancel flow, you call "cancel this subscription" (with a flag for which mode) and then you wait for the webhook to confirm the transition before you change anything in your own DB. Don't optimistically flip your local status the instant the API call returns 200, the request succeeding means "the provider accepted the instruction," not "the state changed" (for cancel at period end, it explicitly hasn't changed yet).
Treat every status as entitlement input, never as a UI only concern. past due should already be degrading access via your entitlement layer before you ever build a "past due" banner, the banner is presentation on top of a decision that has to exist regardless.

Produce the artifact.

Build a subscription status table for your own product concept, a single markdown table, five rows minimum, that forces you to make the decisions this lesson is about instead of leaving them implicit in code:

Fill this in for real with your own product's plans before you write a single line of cancel button code. If you can't fill the third column ("what triggered this status") without guessing, you don't understand your own state machine yet, go back to the provider's docs for the exact event names before building.

Pitfalls.
Computing your own "next billing date" instead of reading the period fields. Anchors don't move in predictable 30 day increments, February exists, leap years exist, and any proration or plan change can shift the anchor. Always read current period end, never derive it.
Flipping local access the moment the cancel API call returns. For cancel at period end, the subscription is still active and the customer has paid for continued access until the period ends. Cutting them off early because your code assumed "canceled" means "canceled now" is a refund worthy mistake.
Building a cron job to enforce period end cancellation. The provider already does this and emits a webhook for it. A parallel cron introduces a race between two systems deciding the same fact.
Treating past due as a binary "cut them off" switch. Involuntary churn (a card that failed for a transient reason) is different from voluntary cancellation, and most products intentionally keep access alive through some or all of the retry window. That's a deliberate product decision (rung 8), not something to shortcut by treating every non active status identically.
Assuming the invoice and the subscription are the same object. The subscription is the ongoing agreement; the invoice is one bill within it. A subscription can be perfectly healthy (active) while its previous invoice sits in paid and its current one is still open waiting on a payment attempt, these are two different objects with two different lifecycles that happen to be nested.
Not distinguishing incomplete from active. A subscription that was just created but whose first payment hasn't cleared (e.g. mid 3D Secure) is not yet a paying customer. Granting full entitlements on subscription creation instead of on first invoice paid lets people get free access that silently expires into nothing.

Terms used.
Subscription status, the provider's summary field for where a subscription sits in its lifecycle (trialing, active, past due, canceled, etc.); derived from recent invoice outcomes and explicit cancel requests, not set directly by your code.
Billing cycle, the recurring time window a subscription bills for (e.g. monthly, annual), set by the price object.
Billing cycle anchor, the specific date within the cycle that billing resets on, fixed at subscription creation to whatever day the customer subscribed, and persisting indefinitely unless explicitly changed.
current period start / current period end, the subscription fields marking the boundaries of the billing cycle currently in progress; the authoritative source for "when does this renew."
Invoice, a bill generated for one billing cycle (or for an ad hoc charge), with its own lifecycle: draft, open, paid, uncollectible/void.
cancel at period end, a flag on the subscription meaning "keep billing and granting access through the current period, then stop" as opposed to canceling immediately.
Grace period, a window during which a subscription in a struggling status (like past due) retains some or all access while payment retries continue, a dunning policy decision covered fully in rung 8.
Dunning, the retry and notify process for failed payments; introduced here only because it's the reason past due exists, fully covered in rung 8.

Going deeper.

The lifecycle you just learned is the backbone that rungs 5 through 8 all attach to: entitlements (rung 5) read subscription status as their primary input; proration and plan changes (rung 6) mutate the subscription mid cycle and can shift the anchor; webhooks (rung 7) are the mechanism by which you find out a transition happened; dunning (rung 8) is the detailed policy for what happens during past due specifically. If you want to go deeper right now before those rungs, the most useful next step is reading your provider's actual event names for subscription and invoice lifecycle transitions side by side, the conceptual model here is universal, but the exact event names and status enum values are provider specific and worth having open in a tab while you build.

Check yourself.
What determines a subscription's billing cycle anchor, and can it change over the life of a subscription?
Why shouldn't your backend compute the next billing date with "current date + 30 days" logic?
A customer clicks "Cancel" and your cancel subscription API call returns success. Is their subscription canceled at that moment? Does it depend on which cancellation mode you called?
What's the actual relationship between an invoice's status and a subscription's status, which drives which?
Why is granting full entitlements at subscription creation time (rather than at first invoice paid time) risky?

Answers
The anchor is set to the date the subscription was created (or explicitly configured) and stays fixed indefinitely; it can only move if something explicitly resets it, such as certain proration configurations during a plan change.
Because months and years aren't uniform length, and the anchor can shift due to trials, proration, or plan changes, hand rolled date math will eventually drift from the provider's actual billing date. Read current period end instead.
No, not necessarily. For an immediate cancellation, yes, status flips right away. For cancel at period end, the subscription stays active (and the customer keeps access) until the current period actually ends; the API call only registers the intent, and you find out about the actual transition via webhook later.
The invoice's payment outcome drives the subscription's status, a paid renewal invoice keeps the subscription active; a failed one pushes it to past due. The subscription status is a summary of invoice outcomes, not an independent fact you set.
Because a newly created subscription can sit in incomplete status if the first payment hasn't cleared (e.g., an unfinished 3D Secure step). Granting access before that first payment succeeds means people can get free, unpaid access, access that has no clean trigger to revoke if the payment never completes.

TL;DR.
A subscription's status (trialing, active, past due, canceled, incomplete.) is derived from invoice payment outcomes and cancellation requests, your code reads it, the provider sets it.
The billing cycle anchor is fixed at creation and persists; read current period start/current period end rather than computing dates yourself.
Every billing cycle mints an invoice with its own lifecycle (draft becomes open becomes paid/uncollectible); the invoice's outcome drives the subscription's status, not the other way around.
Cancel now revokes access immediately and often raises a refund question; cancel at period end keeps access and billing running through what's already been paid for, then the provider auto transitions to canceled on its own clock.
Never build a cron to enforce period end cancellation, the provider already does it and tells you via webhook.
past due is a grace period decision, not an automatic cutoff, treat it as a deliberate entitlement policy, detailed fully in the dunning rung.
Grant full entitlements on first invoice paid, not on subscription creation, to avoid free access during an incomplete first payment.


Part 9. Entitlements.

Entitlements.
What an account is allowed to do is a fact about your product, not a fact Stripe knows, so you have to derive it, store it, and keep it honest.

Tier: 5/10 Entitlement Deriver Lesson handle: entitlements

Intuition.

Stripe (or whichever provider you're standing behind) knows that customer cus abc123 has an active subscription to price price pro monthly. That is all it knows. It has no idea that "Pro" means five projects, unlimited exports, and API access, while "Free" means one project and no API access. That mapping, plan name to product behavior, lives nowhere in the provider. It lives in your head when you design the pricing page, and it has to live in your database when your app makes a decision.

Every time a request hits your server and your code asks "can this account do X," it is asking an entitlements question. "Can they create a sixth project?" "Can they call the API?" "Can they invite a ninth teammate?" None of those questions can be answered by calling Stripe. Stripe would just shrug and tell you the subscription status is active. The gate logic, the actual rule that turns a plan into a set of permissions, is product logic, and product logic belongs in your system, not the payment provider's.

This lesson is about drawing that line deliberately: what the provider is authoritative for (is this subscription active, what price is it on) versus what your database is authoritative for (given that price, what can this account do). Get the line right and feature gating is a boring, reliable lookup. Get it wrong and you end up with two systems that each think they're the source of truth, silently disagreeing, until a customer discovers they can use a feature they cancelled, or worse, can't use a feature they're paying for.

What's actually happening.

Zoom out to the shape of the problem. A subscription lifecycle (covered in Lesson 4) produces state changes: created, past due, canceled, plan changed. Each state change is a fact about billing. Entitlements are a translation layer that sits between those billing facts and your application's authorization checks.

Concretely, there are three pieces of data at play, and they change at different speeds:
The plan catalog, the set of plans you sell and what each one includes. This changes rarely, maybe a few times a year when you ship a new tier or adjust limits. It's config, and it should live in your codebase or your database as data, not be scattered across if statements.
The account's current plan, which catalog entry applies to this specific customer right now. This changes whenever a subscription is created, upgraded, downgraded, or canceled. It's derived from provider webhook events (Lesson 7) but stored in your DB.
The account's entitlements, the actual computed permissions. This is a function of the plan, not independent data.

The mistake that causes the most pain is collapsing these three into one thing, or worse, letting entitlements be computed at read time by calling out to the provider. Neither is right. The plan catalog is config. The current plan is a cached, webhook updated fact. Entitlements are computed from the plan, ideally at the moment the plan changes, and stored so that every authorization check is a cheap local read, not a network call to Stripe, and not a live recomputation from five joined tables on every request.

Every authorization check is a local read against data your webhook handler already wrote, never a live call to the provider.

Why does the mapping have to be a deliberate table rather than inline conditionals? Because pricing pages lie about their own structure. "Free, Pro, Enterprise" on the marketing site might map to six actual price objects in the provider (monthly/annual no three tiers), and "Enterprise" might not even be a real price object, it might be a flag your sales team sets manually after a custom contract. Your plan to entitlements mapping needs to handle all of those cases, including the ones with no clean provider price at all.

The workflow (copy this).

This is the shape of building an entitlements system from scratch, or bolting one onto an existing subscription flow.
Enumerate the plans you actually sell, not the marketing names. List every distinct provider price ID (or price ID + billing interval combination) that a customer could be subscribed to, including legacy prices you no longer sell but existing customers are grandfathered into.
Define the entitlement schema, the fixed set of fields every plan produces a value for. Keep it flat and typed: booleans for feature flags, integers for limits (, use a sentinel like or null for "unlimited"), not free text.
Build the plan to entitlements table as data, not code, a config map, a database table, or a JSON file checked into the repo. This is the one place plan definitions live.
Add an entitlements (or plan limits) column or table on the account record in your own database. This is the cache, the thing your app actually reads.
Recompute and write entitlements whenever the subscription changes, inside the webhook handler for subscription.created, subscription.updated, and subscription.deleted (Lesson 7 covers making this idempotent). Look up the new price ID, run it through the plan table, write the result.
Gate every feature check against the cached entitlements, never against a live provider call and never against a hardcoded plan name string comparison scattered through the codebase. Centralize it: one function, that reads the cached row.
Handle the no subscription and past due cases explicitly in the same table, "no active subscription" should map to Free tier entitlements (or zero), not to a null that every call site has to remember to check.

Entitlements are written once at plan change time and read many times at request time, the expensive translation happens once, not on every request.

Produce the artifact.

Sketch your own entitlement schema and mapping table for a plausible three tier SaaS product. This is the artifact worth producing because it forces the two hardest decisions: what fields belong in the schema, and what happens on cancellation.

Then write the one function every authorization check should funnel through:

Notice price free and no active subscription are separate keys with the same values, that's deliberate, not a shortcut. A customer with no subscription row at all (never signed up for billing) and a customer explicitly on the free price are different states that happen to grant the same access today. Keeping them separate means a future change, like giving free price customers a trial banner but not the no subscription ones, doesn't require restructuring the table.

Pitfalls.
Common misconception: "I'll just check the plan name against a string in each feature's code." This scales fine until you have twelve features and four plans, at which point you have forty eight scattered conditionals, and adding a plan means auditing every one of them. Centralize into a table and a can function from day one, even with two plans.
Deriving entitlements at read time from a live provider call. This adds provider latency and a hard dependency to every single request in your app, and it turns a provider outage into a total product outage instead of a billing write outage. Cache locally, refresh on webhook.
Letting the plan catalog live only in the provider dashboard. Provider price objects have names and metadata fields, and it's tempting to stuff your limits into Stripe's price metadata and read them back. This works until someone edits a price in the dashboard without understanding it changes production behavior, and it makes your entitlements untestable without hitting the provider. Keep the authoritative mapping in your own code or DB; treat the price ID as just a lookup key.
Forgetting the "no subscription" and "past due" states in the mapping. If your table only has rows for paying plans, every code path that reads entitlements for a free or lapsed user has to special case null, and someone will forget to, silently granting or denying the wrong thing.
Recomputing entitlements from raw subscription fields instead of the price ID. If your handler tries to infer entitlements from plus some ad hoc logic, you've smeared the plan to permission mapping across multiple code paths. Always go through price ID becomes plan table.
Not versioning grandfathered plans. When you retire a price and launch a new one, existing subscribers often stay on the old price. If you delete the old price's row from your entitlements table because "we don't sell that anymore," those customers silently lose access to what they're paying for.
Treating entitlements as a permissions system for arbitrary access control. Entitlements answer "what does this plan grant," not "is this specific user an admin of this account." Keep billing derived entitlements and user level roles as separate concerns that combine, not one system.

Terms used.
Entitlement, a specific capability or limit an account has, derived from its plan (e.g., ).
Plan catalog, the authoritative mapping from provider price IDs to the entitlements they grant, owned by your application, not the provider.
Two truths drift, the failure mode where the provider's record of what a customer is subscribed to and your database's record of what that customer can do fall out of sync, because the write from webhook to your entitlements cache failed, was skipped, or raced.
Grandfathering, keeping old customers on a retired price (and its associated entitlements) even after that price is no longer sold to new customers.
Feature gate, a single code checkpoint  that all authorization checks for a given capability funnel through, rather than scattered plan name comparisons.
Sentinel value, a reserved value like used in a numeric field to mean "unlimited," so limit checking code has one comparison instead of a branch for "unlimited vs. numeric."

Going deeper.

The two truths problem previewed here, provider state and your DB's cached copy of that state disagreeing, is the direct subject of Lesson 10 (Reconciliation and Billing Architecture), where you'll build the periodic reconciliation job that catches drift the webhook driven cache missed (a webhook that never arrived, a handler that threw after writing halfway). This lesson assumes the happy path where webhooks always land; Lesson 7 covers making sure they actually do, reliably and exactly once in effect, and Lesson 8 covers what should happen to entitlements specifically when a payment fails and a subscription goes past due, do you cut access immediately or grace period it? That's an entitlements decision informed by a dunning state, which is why it's called out again in Lesson 8 rather than fully resolved here.

Check yourself.
Why can't you compute entitlements by calling the provider's API on every request?
What are the three distinct pieces of data described in this lesson, and which one changes fastest?
Why should "no active subscription" and "on the free price plan" be separate rows in your entitlements table even if they currently grant identical access?
What goes wrong if you delete a retired price's row from the plan to entitlements table?
Where should the plan to entitlements mapping live, and where should it not live?

Answers
It adds provider network latency to every request, creates a hard dependency where a provider outage becomes a total app outage, and duplicates logic that should be computed once and cached. Entitlements should be derived once when the subscription changes (via webhook) and read locally afterward.
The plan catalog (rarely changes, config), the account's current plan (changes on subscription events, webhook driven), and the account's computed entitlements (a function of the plan, recomputed and cached whenever the plan changes). The current plan changes fastest of the three.
Because they represent different underlying situations, someone who never subscribed at all versus someone deliberately on the free tier, and a future product decision (like showing a signup nudge only to the no subscription group) may need to treat them differently even though today they grant the same access.
Existing customers still subscribed to that price lose their entitlements mapping and fall through to whatever the default/null case does, typically silently losing access they're still paying for. Retired prices need to stay in the table as long as any customer is on them.
It should live in your own application's code or database as an explicit, testable table (price ID becomes entitlements). It should not live only in the provider's dashboard metadata, and it should not be computed live from raw subscription status fields scattered across multiple code paths.

TL;DR.
The provider knows subscription status and price ID; only your application knows what a price ID means in product terms, that mapping is entitlements, and it lives in your DB.
Three layers, three speeds: plan catalog (rarely changes) becomes current plan (webhook driven) becomes computed entitlements (cached, derived from current plan).
Compute entitlements once, at plan change time, inside the webhook handler; every request reads the cache, never calls the provider live.
Centralize authorization behind one function backed by the entitlements table, never scatter plan name string comparisons through feature code.
Explicitly define entitlements for "no active subscription" and "past due," don't let those fall through to an unhandled null.
Keep grandfathered/retired prices in the mapping table as long as any customer is still on them.
Entitlements answer "what does this plan grant," not "is this user an admin", keep billing derived permissions separate from user role permissions.
The gap between provider truth and your cached entitlements is "two truths drift", this lesson assumes it's rare; Lesson 10 builds the reconciliation job that catches it when it isn't.


Part 10. Proration And Plan Changes.

Proration and Plan Changes.
Changing a live subscription mid cycle means reconciling money already paid against a new price, proration is that reconciliation, done automatically.

Tier: 6/10 Change Handler Lesson handle:

Intuition.

Imagine a tenant paying rent on the 1st of every month. On the 15th, they move from a one bedroom to a two bedroom in the same building. Nobody makes them pay two full months of rent, and nobody lets them live in the two bedroom for free until the 1st. The landlord does math: 15 days of the old rate, plus 15 days of the new rate, netted against what was already paid. That's proration.

Subscriptions have the same problem. A customer paid for a full billing period up front. Partway through, they upgrade, downgrade, add a seat, or remove one. The subscription now has to represent a period where two different "yous" applied, the old plan for some days, the new plan for the rest, and the money has to be trued up without asking the customer to do a manual refund and recharge dance.

Everything in this lesson is about handling that seam: the math that splits a period into unequal price segments, the policy decisions about when the change takes effect, and the special case of trials, where "already paid" is zero.

What's actually happening.

A subscription's billing cycle defines a period, say, the 1st to the 31st, and the customer was charged (or will be charged) for the whole period at the old price. When a plan change happens on day 15:
The old plan's unused portion becomes a credit. Days 15 31 at the old price, which the customer already paid for but won't receive, are credited back.
The new plan's remaining portion becomes a charge. Days 15 31 at the new price are charged, prorated to that same partial period.
The two net against each other into a single line item (or a small set of line items), typically appearing on the next invoice, or charged immediately as a one off proration invoice, depending on provider configuration and plan direction.

This is proration math, and providers compute it for you, you almost never hand roll the day counting yourself. What you do own is the policy layer sitting on top of that math:
When does the change take effect? Right now (immediate), or at the end of the current period (scheduled)?
Do we prorate at all? Some plan changes are configured to prorate; others (especially downgrades, or changes between plans with very different structures) are configured not to, the customer just pays the new price starting next cycle.
What happens to unused usage based charges already accrued this period under the old plan?
Is the customer still in a trial?, in which case there's no "already paid" to prorate against at all.

Trials are the zero case.

A trial subscription has no invoice yet. If a customer upgrades plans during a trial, there is nothing to prorate, no money has changed hands. The provider typically just swaps the price and lets the first real invoice, generated when the trial ends, reflect the new plan at full price. The mental model: proration reconciles money already collected against a changed entitlement period. During a trial, the "already collected" side is zero, so proration collapses to "just apply the new price going forward."

Where trials interact with proration in a way that does matter: a customer who upgrades near the end of a trial and whose card fails on the trial to paid conversion. That's dunning territory (rung 8), not proration, but it's a common point of confusion, because both involve the transition off a "special" pricing state onto normal recurring billing.

Immediate vs scheduled: the real design decision.

This is the crux of the lesson. Every plan change UI ultimately answers one question: does the change happen now, or at the boundary of the current period?
Immediate, prorated (typical for upgrades). The customer gets the better plan right now, credited for unused old plan time, charged for the new plan's remaining days. This matches user expectation, if I'm paying more for more capability, I want that capability now.
Scheduled for period end (typical for downgrades). The customer keeps what they already paid for until the period they paid for ends, then drops to the cheaper plan at the next cycle. No proration needed, because nothing changes until the boundary the money already lines up with.
Immediate, unprorated. Rare, but exists for plans where the provider or the business decides not to do the math, e.g., "changes take effect immediately, next invoice reflects the new price," accepting a slightly unfair partial period in exchange for simplicity.

Providers let you choose this behavior per change (a proration behavior flag on the update call), not just per plan. That means the same subscription can be upgraded immediately with proration today and downgraded scheduled for period end tomorrow, it's a choice made at the moment of the mutation, not a fixed property of the price object.
Common misconception: "Proration is a billing detail I can ignore until finance complains." In practice, proration behavior is a product decision users feel immediately, an upgrade that doesn't unlock features until next month reads as a bug, and a downgrade that's immediately unprorated (charging a fee refund the user didn't expect) reads as a billing error. Get the entitlement side (rung 5) synced with whichever proration policy you chose, or the account's access and its invoice will disagree.

The seat count special case.

Per seat plans (rung 3) add a wrinkle: seat count can change multiple times within a single period, someone adds three seats Tuesday, removes one Thursday. Providers handle this by tracking quantity changes as a timeline within the period and prorating each segment, or by summing to a single net change at invoice time, depending on configuration. The practical implication for you: don't assume "quantity changed" is a single event you can prorate by hand with. Let the provider's subscription item update handle it, and read back what it billed rather than predicting it client side.

The direction of the change (upgrade vs downgrade) usually drives the default policy, but the provider lets you override it per call.

The workflow (copy this).
Decide the policy before writing code. For each plan change direction (upgrade, downgrade, lateral/seat change), decide: immediate or scheduled, prorated or not. Write this down as a small table, it's a product decision, not an engineering afterthought.
Call the provider's subscription update endpoint with the new price/quantity and the proration behavior flag for that call. Don't try to precompute the credit/charge amounts yourself, pass intent, let the provider return the result.
Read back what the provider actually did. The response (and/or the resulting invoice or upcoming invoice preview) tells you the actual line items, credit amount, charge amount, next invoice date. Store what happened, not what you expected to happen.
If you offer a preview ("here's what you'll be charged"), use the provider's preview/estimate call rather than reimplementing the math. This keeps your UI's promise and the provider's actual invoice from drifting apart.
Update entitlements to match the policy you chose in step 1. Immediate change becomes update entitlements now, in the same logical operation (or the webhook handler for the resulting event, see rung 7). Scheduled change becomes keep old entitlements and let the scheduled change's own event update them at the boundary.
Handle the trial case as a branch, not an afterthought. Before computing proration, check, if yes, skip the credit/charge dance entirely and just swap the price.
Log the before/after price, quantity, and the invoice/credit IDs the provider returns. Plan changes are one of the most common support ticket generators ("why was I charged $X"), you want an audit trail without re deriving it from the provider days later.

Produce the artifact.

Write a one page proration policy table for a hypothetical product with three plans (Free, Pro, Team) where Team is per seat. Columns. Include at least these rows: Free becomes Pro, Pro becomes Team, Team becomes Pro, Pro becomes Free, and a Team seat count increase. This artifact is the exact document a support or growth team needs to answer "what happens when a customer clicks this button", and forces you to notice any row where your instinct is "I'm not sure," which is precisely the row that will generate a support ticket in production.

Pitfalls.
Computing proration amounts yourself instead of reading them from the provider. Calendar edge cases (months of different lengths, leap years, timezone adjacent billing anchors) make hand rolled proration math a recurring source of off by a few cents bugs and customer visible discrepancies. Let the provider do the arithmetic; you supply intent and read results.
Updating entitlements before the provider confirms the change succeeded. If the update call fails (declined card on an immediate charge upgrade, for instance), and you already flipped the account to the new plan's entitlements optimistically, the account now has access it didn't pay for. Update entitlements from the confirmed result (or the webhook), not from the button click.
Treating "scheduled downgrade" as "nothing to do." A scheduled change still needs to fire something at the period boundary, either the provider emits an event when the scheduled change actually applies (handle it) or you're relying on the provider to silently do the right thing on the next invoice with no signal to you, which makes it hard to know when to update entitlements. Confirm which behavior your provider gives you rather than assuming.
Forgetting that unprorated immediate changes can look like billing errors. If a customer upgrades and the change is immediate but unprorated, they get new features today but aren't charged until next cycle, which occasionally reads as "did I get this for free?" Conversely, immediate and charged now in full (no proration credit for old plan) reads as being double charged. Both are valid configurations; both need explicit user facing copy explaining what will appear on the invoice.
Ignoring in flight usage based charges during a plan change. If a subscription mixes a flat/seat price with a usage based component (rung 3's hybrid model) and the plan changes mid period, ask explicitly: does already accrued usage this period bill against the old plan's rate or the new one? This isn't automatically obvious and depends on how the provider scopes usage to price versions, verify it for your specific setup rather than assuming.
Re deriving "what plan is this customer on" from raw price history instead of current subscription state. After several plan changes, don't try to reconstruct current entitlements by replaying every proration event, read the subscription's current items/price, which is the provider's source of truth for "what applies right now."

Terms used.
Proration, Splitting a billing period into segments at different prices and calculating a net credit/charge so a mid period change doesn't require a full refund and recharge.
Proration behavior, A flag passed on a subscription update call telling the provider whether and how to prorate this specific change (e.g., prorate vs don't, invoice immediately vs add to next invoice).
Immediate change, A plan/quantity change that takes effect the moment it's requested, typically paired with proration.
Scheduled change, A plan/quantity change queued to take effect at the next billing cycle boundary, typically without proration since it aligns with a period the customer hasn't paid for yet.
Trial, A subscription state before the first real invoice, during which there's no "already paid" amount to prorate against.
Credit, A negative line item representing unused value from the old plan, applied against the customer's balance or next invoice.
Preview/estimate call, A provider endpoint that computes what a proposed change would charge without committing it, used to power "here's what you'll pay" UI.
Subscription item, The line item level unit within a subscription (a price + quantity); per seat quantity changes and hybrid multi price subscriptions are managed at this granularity.
Upgrade / downgrade, Directional plan changes; providers often (but not always) default proration and timing policy based on this direction, though it remains overridable per call.

Going deeper.
Read your provider's documentation on subscription update / proration behavior options directly, the exact set of behaviors (e.g., "create prorations," "none," "always invoice") and their defaults are provider specific and change over provider API versions; don't rely on memory or a blog post for the current flag names and defaults.
Look at how your provider scopes usage based charges to a specific price/period when the underlying price changes mid period, this is one of the more provider specific and easy to get wrong corners of hybrid pricing plus proration.
Study your provider's "preview upcoming invoice" style endpoint, building your UI's price change preview on top of it (rather than reimplementing the math) is the single highest leverage integration decision in this rung.

Check yourself.

Questions
Why does a trial subscription not need proration when its plan changes?
A customer upgrades from Pro to Team mid period. Should you update their entitlements the moment they click "upgrade," or after the provider confirms the subscription update succeeded? Why?
What's the practical difference between "immediate, prorated" and "immediate, unprorated" plan changes, and how might a customer experience each differently?
Why is it a bad idea to hand compute proration credit/charge amounts yourself rather than reading them from the provider's response?
For a scheduled (period end) downgrade, what event or signal do you need in order to know exactly when to flip the account's entitlements to the lower plan?

Answers
Proration reconciles money already collected against a changed entitlement period. During a trial no invoice has been generated and no money has been collected yet, so there's nothing to net against, the provider just applies the new price going forward, typically reflected on the first real invoice when the trial ends.
After confirmation. If you update entitlements optimistically and the update call fails (e.g., a declined card on an immediate charge upgrade), the account gets access it never successfully paid for. Drive entitlement updates from the confirmed result or the resulting webhook event, not from the UI action.
"Immediate, prorated" credits the unused old plan time and charges the new plan's remaining time, netting to a fair partial period amount right away. "Immediate, unprorated" changes access right now but doesn't true up the money until the next invoice at the new price. A customer might read the unprorated case as getting new features "for free" this cycle, or be surprised by the jump on their next invoice if they weren't told.
Proration math involves calendar edge cases (variable month lengths, billing anchor timing, timezones) that are easy to get subtly wrong by hand, producing customer visible cent level discrepancies against what the provider's invoice actually shows. The provider is the source of truth for the money; read its result instead of predicting it.
You need whatever signal the provider emits when the scheduled change actually takes effect at the period boundary, typically an event or the next invoice/subscription update notification, and you flip entitlements in response to that signal, not on a client side timer or assumption that "it'll just happen."

TL;DR.
Proration reconciles money already paid for a period against a plan change that happens partway through it, a credit for old plan unused time netted against a charge for new plan remaining time.
Every plan change is really two decisions: when it takes effect (immediate vs scheduled for period end) and whether it's prorated, providers let you set both per call, not just per plan.
Trials collapse proration to a no op: no invoice yet means nothing to net against, so the new price just applies going forward.
Never hand compute proration amounts, pass intent to the provider's update/preview endpoints and read back what it actually charged or credited.
Update entitlements from confirmed provider state (response or webhook), never optimistically from the button click.
Seat/quantity changes within a period are handled by the provider's subscription item mechanics, not by manual day counting.
Hybrid plans (flat/seat + usage) raise an extra question at plan change time: which price does already accrued usage bill against? Verify, don't assume.
Mismatched proration policy and entitlement timing is what turns a billing detail into a support ticket, keep them explicitly in sync per plan change direction.


Part 11. Webhooks And Idempotency.

Webhooks and Idempotency.
Your database only knows what happened in billing because the provider told it, and that message might arrive twice, late, or out of order.

Tier: 7/10 Webhook Wrangler Lesson handle:

Intuition.

Up to now you've been thinking about billing as something your app does: you call the provider, it does a thing, you move on. That model breaks the moment you need to react to something the provider does on its own schedule, a renewal firing at 3am, a card declining after you've gone home, a customer disputing a charge through their bank instead of your UI.

None of those events start with a request from your server. They start on the provider's side, and the provider has to reach out and tell you. That's a webhook: an HTTP request the provider makes to you, unprompted, saying "this happened."

The intuitive trap is treating a webhook like a function call, arrives once, arrives in order, arrives promptly. None of those are true. The provider has no idea if your server was down, if your network blipped, if your handler crashed halfway through. So it does the only safe thing: it keeps sending the event until you acknowledge it, from a queue that doesn't guarantee ordering. Your job is to build a handler that gets the same correct result no matter how many times, or in what order, that event shows up. That property, idempotency, is the entire rung.

This is the lesson where "billing is a distributed system" stops being an abstract warning and becomes the thing you're designing against directly.

What's actually happening.

Why polling doesn't work. You could imagine asking the provider "did anything change?" on a timer. It's how a lot of people would first design this, and it's wrong for two reasons: latency (a customer's card fails and your app doesn't find out for minutes) and cost (you're making requests that are usually empty). Webhooks invert the relationship, the provider pushes the moment something changes, and you pay only for the events that actually happen.

The event, not the current state. A webhook payload is a snapshot of an event, invoice.payment failed, customer.subscription.updated, charge.dispute.created, not a live query. It tells you what the object looked like at the moment the event fired. If you're slow to process it, the object may have moved on again by the time you look. This is why well built handlers often re fetch the current object from the provider inside the handler rather than trusting every field on the stale payload, especially for objects that can be exists mutated by concurrent events.

At least once delivery. Providers guarantee your endpoint will receive an event at least once, they retry with backoff if you don't return a 2xx response, sometimes for a long window (many providers retry for up to a day or more; check the specific provider's retry policy rather than assuming). This means duplicates are not an edge case, they are the normal, expected consequence of any transient failure on either side: your server times out after already committing the DB write, the network drops the ack on the way back, you deploy mid request. If your handler isn't safe to run twice on the same event, it will eventually run twice on the same event, and something will double charge, double grant, or double email a customer.

Out of order delivery. Retries and multiple delivery workers mean events for the same subscription can arrive in a different order than they were generated. A naive handler that does "set local status = payload.status" can process a newer event, then process an older retried event, and stomp the correct state with stale data. You need some way to know which event is newer for a given object, typically the event's timestamp or a monotonically increasing field on the underlying object, and refuse to apply an update that's older than what you already have.

Signature verification. Your webhook endpoint is a public URL. Anyone who finds it can POST a fake invoice.payment succeeded and try to get free access. Providers sign each webhook payload with a secret only you and they share, usually via an HMAC signature in a request header. Verification means recomputing that signature yourself from the raw request body and comparing it, not the parsed JSON, the raw bytes, because re serializing JSON can change byte for byte content and break the signature. Skipping this check is the single most common critical mistake in webhook handlers, because during development everything "just works" without it (you're testing with real payloads from the provider's dashboard), and the hole only shows up when someone hostile finds the endpoint.

Idempotency keys, two directions. This rung has idempotency going both ways, and it's worth keeping them distinct:
Outbound idempotency keys are ones you attach to write requests you send to the provider (e.g., "create this subscription") so that if your own request retries, because your HTTP client timed out and you don't know if the first attempt landed, the provider recognizes the retry and returns the original result instead of creating a duplicate object.
Inbound idempotency is what you build for the webhook receiver, so that processing the same incoming event twice has no additional effect the second time.

Both matter, but the load bearing one for this rung is inbound, because you don't control how often the provider retries at you, but you can fully control how your handler behaves when it does.

Fast ack, slow work. Your endpoint should do the minimum work needed to safely record "I have this event" and return a 2xx quickly, providers often enforce a response timeout and will treat a slow response as a failure, triggering a retry you didn't need. The pattern that holds up in practice: verify signature, check for duplicate, persist the raw event (or enqueue a job), return 200. Do the actual business logic, updating entitlements, sending emails, either right after in the same request if it's fast and reliable, or in a background worker if it involves anything slow or flaky (a third party email API, for instance). This decouples "did we durably record that this happened" from "did we finish reacting to it," which matters because reacting can fail and get retried on your own terms, without making the provider retry the whole webhook.

A duplicate delivery is a normal outcome, not a bug, the unique constraint on event id is what makes replaying it safe.

The workflow (copy this).
Stand up a dedicated endpoint per event source. One URL, unauthenticated by session/cookie (the provider isn't logged in), reachable from the public internet, doing nothing except webhook receipt for that provider.
Read the raw request body before parsing it. Store or hold the raw bytes, you need them unmodified for signature verification. Parsing to JSON and re serializing will break HMAC comparisons.
Verify the signature using the provider's signing secret, comparing against the raw body, using the provider's official verification method (their SDK usually provides one, don't hand roll HMAC comparison, and never use a naive string comparison for the signature, which can leak timing information; use a constant time compare).
Reject anything that fails verification with a 4xx and stop. Do not process the payload's contents on a verification failure, no matter how well formed it looks.
Extract the event's unique id and check whether you've already recorded it, using a DB unique constraint on that id (not just an application level check, a constraint is what survives two concurrent requests for the same retried event).
If it's a duplicate, return 200 immediately and do nothing else. This is correct behavior, not an error path.
If it's new, persist it (event id, type, payload, received at) inside the same transaction as the effect it causes, so a crash between "recorded" and "applied" can't leave you with an event you'll never retry (because you already told the provider 200) but never actually acted on.
Apply the effect idempotently on the underlying object, e.g., "set subscription status to X" rather than "increment retry count by 1", so replays converge on the same state rather than compounding.
Guard against out of order updates by comparing an event timestamp or object version against what you've already stored, and skip applying older data over newer data.
Return 2xx fast. Push slow side effects (emails, analytics, Slack pings) to a background job once the core state is safely persisted.
Log every event you receive, even ones you don't act on, so when a customer says "I paid and nothing happened," you can check whether the provider ever told you, and whether you processed it.

Every branch ends in a 200 to the provider, rejection is reserved solely for signature failure.

Produce the artifact.

Sketch the webhook handler for one event type you'd actually need, invoice.payment failed is a good choice because it also sets up the next lesson. Produce, in whatever form fits your stack (pseudocode is fine):
The route/handler skeleton showing: raw body capture becomes signature verification becomes duplicate check becomes transactional persist and apply becomes fast 2xx return.
The DB schema fragment for your webhook events (or similarly named) table: at minimum id (provider's event id, unique), type, payload, received at, processed at.
One sentence per event type you plan to actually handle in your system, stating what idempotent effect it causes (not what code runs, what state results, regardless of how many times it's delivered).
A note on where in your architecture the "verify becomes record becomes ack" step is separated from "act on it", same request, or handed to a queue/worker, and why you chose that split for your system's needs.

If you don't have a project to hang this on, use a toy SaaS with a monthly subscription and write the artifact against invoice.payment failed and customer.subscription.deleted.

Pitfalls.
Trusting the payload without verifying the signature. This is the pitfall that turns a design flaw into a security incident, an unverified endpoint is an open door for anyone who can guess or find the URL to forge billing events.
Comparing signatures against parsed and re serialized JSON instead of the raw body. Byte for byte content matters for HMAC; a round trip through your JSON parser can reorder keys or normalize whitespace and silently break every verification.
No unique constraint on event id, just an in memory or application level check. Two concurrent deliveries of the same retried event can both pass an app level "have I seen this?" check before either one finishes writing. Only a DB level uniqueness constraint closes that race.
Doing slow work before acknowledging. Calling a third party email API or running a heavy report inside the webhook handler, before returning 2xx, risks a provider side timeout that triggers a retry, which now races your own still running first attempt.
Non idempotent effects: "increment," "append," "send email" run directly in the handler. If the effect is "increment usage count by 1" and the event is redelivered, you now have +2. Idempotent effects are ones phrased as "set to" a value derived from the event, or gated by "have I already sent this specific email for this specific event id."
Applying updates without checking freshness, so an out of order retry overwrites newer state. Especially dangerous for subscription status: a subscription.updated retry arriving after a newer subscription.deleted has already been processed can silently "resurrect" a canceled subscription if you don't check ordering.
No logging of received but unhandled event types. If you only log events you have a handler for, you can't answer "did the provider even tell us" when investigating a support ticket, and you can't safely add a handler for a new event type later without wondering what you missed historically.
Testing only with your own manually triggered test events, never with actual retry/duplicate scenarios. A handler that looks correct against a single clean delivery can still fail hard on the concurrent duplicate race, and that race is exactly the scenario production will eventually produce.
Common misconception: "Webhooks are basically like any other API endpoint I own, just triggered externally." No, the entire design constraint of a webhook handler is that you don't control delivery count, delivery order, or delivery timing, and the provider is the one deciding when to retry. An endpoint you call yourself fails once and you know it failed. A webhook can "fail" from the provider's perspective (timeout, non 2xx) while your handler actually succeeded, and now you'll get it again.

Terms used.
Webhook, an HTTP callback the provider initiates to notify you an event occurred, as opposed to a response to a request you made.
At least once delivery, a delivery guarantee meaning an event will arrive one or more times, never zero, but duplicates are expected and must be tolerated by the receiver.
Idempotency, the property that performing an operation multiple times produces the same result as performing it once.
Idempotency key, a unique identifier attached to a request (outbound) or an event (inbound) used to detect and collapse duplicates.
Signature verification, recomputing an HMAC (or similar) signature from the raw request body and a shared secret, then comparing it to the signature the provider sent, to confirm the request genuinely came from the provider and wasn't forged or altered in transit.
Event ordering / out of order delivery, the fact that retries and parallel delivery workers can cause events to arrive at your endpoint in a different sequence than they occurred, requiring you to detect and discard stale updates rather than blindly applying whatever arrives last.
Dead letter / event log, a durable record of every received webhook event (processed or not), used for auditing, replay, and debugging discrepancies between provider state and your DB.
Fast ack, returning a success response to the provider quickly, deferring slower business logic side effects to after the response or to a background worker.

Going deeper.
Read your specific provider's webhook documentation on retry schedule and timeout window, this varies by provider and changes over time, so treat any specific number you find as something to verify against current docs rather than something to memorize permanently.
Look at how your provider's official SDK implements signature verification (most ship a helper function) rather than hand rolling HMAC comparison, using the SDK's constant time compare avoids a subtle timing attack vulnerability.
If you use a background queue for webhook processing (SQS, a Redis backed job queue, etc.), that queue has its own at least once and ordering characteristics, read up on your specific queue's guarantees, because they compound with the provider's webhook guarantees rather than replacing them.
Study "the outbox pattern" for the general problem of "durably record an event and reliably trigger downstream effects from it", this rung is a specific instance of a broader distributed systems pattern worth knowing by name.

Check yourself.
Why is polling the provider for changes worse than receiving webhooks, beyond just "webhooks are more modern"?
A webhook handler updates directly from every event it receives, with no ordering check. What concrete failure mode does this create, and what's the minimal fix?
Why must signature verification happen against the raw request body rather than the parsed and re serialized JSON?
What's the difference between an outbound idempotency key and inbound webhook deduplication, why do you need both, and why does an app level "have I seen this event id" check (without a DB unique constraint) fail to actually guarantee no duplicate effect?
Why is it good practice to return a 2xx quickly and defer slow side effects, rather than doing everything inline before responding?

Answers
Polling means you only find out about changes on your own schedule (adding latency between the real world event and your reaction), and you pay for mostly empty checks. Webhooks push the moment the event happens and only cost you when something actually occurred.
Because delivery isn't guaranteed to be in order, a retried older event can arrive after a newer event has already been processed and overwrite correct current state with stale data, e.g., "resurrecting" a subscription that was already correctly marked canceled. The minimal fix is comparing an event timestamp or object version against what's already stored, and skipping the write if the incoming event is older.
Because the signature is an HMAC computed over the exact bytes the provider sent. Parsing to JSON and re serializing can reorder keys, change whitespace, or otherwise alter byte content, which changes the resulting hash and makes a legitimate event fail verification.
Outbound idempotency keys are attached by you to requests you send to the provider, protecting against your own retried writes creating duplicate objects on the provider's side. Inbound deduplication protects your own handler against the provider redelivering the same event to you. An app level check without a DB constraint has a race window, two near simultaneous deliveries of the same event can both pass the "have I seen this" check before either finishes writing, so both apply the effect. Only a database level unique constraint on the event id closes that race atomically.
Because providers often enforce a response timeout and treat a slow or missing response as failure, which triggers a retry you didn't need. Deferring slow side effects (emails, analytics) to after the fast ack, or to a background worker, keeps you within the timeout and avoids compounding a slow first attempt with a second, retried delivery racing it.

TL;DR.
A webhook is the provider calling you, you don't control delivery count, order, or timing, only guarantee it's at least once.
Verify every webhook's signature against the raw request body before trusting any of its contents; this is the single highest stakes step.
Deduplicate using a DB unique constraint on the event id, not an application level check, only a constraint survives concurrent duplicate deliveries.
Design effects to be idempotent: "set state to X" derived from the event, never "increment" or "append" run unconditionally.
Guard against out of order delivery by comparing event recency before applying an update, so a stale retry can't clobber newer state.
Ack fast (2xx quickly), defer slow side effects (email, analytics) to after the ack or to a background worker.
Log every event received, even ones with no handler yet, so you can answer "did the provider tell us" during support investigations.
This rung is why billing is a distributed systems problem: idempotent, order tolerant, at least once safe handling is the foundation the dunning and reconciliation rungs build on next.


Part 12. Dunning And Failed Payments.

Dunning and Failed Payments.
When a charge fails, the subscription doesn't end, a process begins, and your job is to run that process without silently losing the customer or the revenue.

Tier: 8/10 Dunning Keeper Lesson handle:

Intuition.

Voluntary churn is a customer clicking "cancel." Involuntary churn is a customer who never meant to leave, their card expired, their bank flagged a charge as suspicious, or they simply didn't have the funds that day, and got kicked out anyway because nobody handled the failure gracefully. In mature subscription businesses, involuntary churn is often the larger of the two churn sources, and almost all of it is preventable with retry logic, communication, and a grace period.

Dunning is the umbrella term for the whole process a business runs after a payment fails: retrying the charge on a schedule, emailing the customer, giving them a way to update their card, and eventually deciding when enough is enough and the subscription actually has to stop. The word predates SaaS by a century, it's an old term for the practice of pursuing a debtor for payment. Your provider (Stripe shaped) automates most of the mechanical part. Your job is to react correctly to what it tells you, and to make the entitlements layer (Lesson 5) respect the in between state where payment is late but the account isn't dead yet.

This lesson is where lifecycle (Lesson 4), webhooks (Lesson 7), and entitlements (Lesson 5) all have to work together. If you skipped straight here, the mental model assumes you already know: subscriptions have states, webhooks are the only reliable way to learn about state changes, and entitlements should be derived from a plan status field in your DB, not queried live from the provider on every request.

What's actually happening.

A recurring charge fails for one of a few broad reasons, and the reason matters because it changes what happens next:
Insufficient funds, the card is fine, the account behind it is temporarily short. Highly retriable; often succeeds a few days later on payday.
Card expired, the card itself is dead. Retrying the same card number will never work. The customer needs to add a new one (or the provider's card updater network needs to silently refresh it, where available).
Do not honor / generic decline, the bank declined without giving detail. Ambiguous; worth a couple of retries but don't loop forever.
Fraud / risk block, the bank's fraud system flagged the charge. Retrying immediately often triggers the same block again; spacing retries out matters.
Card lost or stolen / closed account, permanently dead. Retrying is pointless and some banks penalize merchants who keep hammering a dead card.

Your provider exposes a decline reason (a decline code or equivalent) on the failed payment. You don't need to build a taxonomy from scratch, mirror the provider's categories, because your retry and communication logic should key off "is this retriable" more than off the exact bank message.

The retry and dunning flow. When a subscription's invoice fails to collect, most providers run (or let you configure) a smart retry schedule: a handful of retry attempts spaced days apart, sometimes intelligently timed based on when a given card issuer historically approves charges. While retries are in flight, the subscription typically sits in a past due state. If all retries are exhausted without success, the provider transitions the subscription further, commonly to unpaid or straight to canceled, depending on how you've configured the product.

Two configuration knobs matter most:
How many retries, over what window. More retries and a longer window recover more revenue but leave past due accounts around longer, which complicates your entitlements story.
What happens when retries are exhausted. Auto cancel is clean but loses recoverable customers who just haven't fixed their card yet. Marking unpaid and leaving the subscription alive (with access revoked) buys more recovery time at the cost of more bookkeeping.

Grace periods sit on top of this. A grace period is a deliberate business decision to keep granting access (or a degraded version of access) for some window after payment first fails, even though technically the invoice is unpaid. It is not a provider primitive, it's something you build in your own entitlements logic, keyed off past due plus a timestamp of when that state started. The provider doesn't know or care whether you consider a past due customer "still allowed in"; that's a product decision your code enforces.

How failure interacts with entitlements. This is the crux of the lesson. Your entitlements table (Lesson 5) should not simply read "active = allowed, anything else = blocked." It needs at least three buckets:
active / trialing becomes full access.
past due (within grace period) becomes full or degraded access, with a nag to fix payment.
past due (past grace period) / unpaid / canceled becomes access revoked.

The grace period is a business policy, not a webhook event, so you compute it: store past due since when the subscription first enters that state, and compare against "now" each time you check entitlements (or run a scheduled job that flips access off once the grace window elapses).
Common misconception: "The subscription is past due, so I should cut off access immediately to avoid giving away free service." In practice, immediately cutting access on the first failed charge is usually the wrong call, insufficient funds failures often self resolve in days, and yanking access on attempt one turns a recoverable payment blip into a support ticket and a canceled account. A short grace period recovers more revenue than it gives away.

Failure doesn't jump straight to cancellation, it's a retry loop with an exit ramp you configure, and your entitlements logic has to track where in that loop the customer is.

Signals beyond the retry schedule. Two more mechanisms matter in a full dunning setup:
Card updater / automatic card refresh. Some card networks let the provider silently pick up a new expiration date or number when a card is reissued, without the customer doing anything. This quietly fixes a chunk of "card expired" failures before they ever become a support problem.
Customer facing recovery. A hosted billing portal or an emailed "update your payment method" link lets the customer fix it themselves. Providers can host this so you don't have to build a card collection form (recall Lesson 2: cards never touch your servers).

Webhook events you're reacting to. In a Stripe shaped model, the events that drive this whole lesson are things like: invoice payment failed, invoice payment succeeded (a retry recovered), subscription updated (status changed to past due/unpaid/canceled), and customer's default payment method changed. Every one of these needs an idempotent handler per Lesson 7, a retry succeeded event and a redelivered duplicate of the same event must not double send a "you're all set" email or double flip entitlements.

Every retry is a webhook, and your handler must be safe to run twice, recovery and re failure both arrive the same way duplicates do.

The workflow (copy this).
Configure the provider's retry schedule and post exhaustion behavior. Decide: how many retry attempts, over what span, and whether the subscription auto cancels or moves to unpaid when retries run out. This is a dashboard/config setting on the provider side, not something you build.
Add past due since (or equivalent) to your subscription record. Set it when a webhook first reports past due; clear it when the subscription returns to active.
Define your grace period as an explicit business rule. E.g., "full access for 3 days past due, then read only until day 7, then revoked." Write it down before you code it, this is a product decision, not an engineering one.
Handle invoice.payment failed: mark past due, stamp past due since if not already set, trigger the "please update your card" notification. Idempotent, check current status before writing.
Handle invoice.payment succeeded (recovery case): clear past due, clear past due since, restore full entitlements, send a "you're all set" confirmation.
Handle the subscription reaching unpaid or canceled: revoke entitlements fully, and if canceled, follow your normal cancellation cleanup.
Compute effective entitlements from status + grace period elapsed, not from status alone. A scheduled job or a check on read comparing against your grace window decides "degrade" vs "full access" vs "revoke."
Surface a self serve fix path. Point customers at the provider's hosted billing portal (or your own card update flow that still never touches raw card data) directly from the dunning email and from any in app "payment failed" banner.
Log every dunning relevant event (fail, retry, recover, exhaust) to a table you can query for support and for a churn dashboard, you'll want to know your involuntary churn rate distinctly from voluntary cancellations.

Produce the artifact.

Write the entitlements decision function for the grace period logic described above. Don't wire it to a real database, stub the inputs so the branching is the point.

Write out, in prose, what your invoice.payment failed and invoice.payment succeeded webhook handlers do to past due since, this is the part people get wrong (forgetting to clear it on recovery leaves stale timestamps that later corrupt the grace period math).

Pitfalls.
Treating past due as binary "blocked." You lose recoverable revenue by cutting access on the first failed attempt instead of honoring a grace period.
Forgetting to clear past due since on recovery. If a customer fails, recovers, then fails again weeks later, a stale timestamp makes the grace period math think they've been past due since the first incident.
Retrying dead cards forever. An expired or stolen card will never succeed. Retrying it anyway wastes attempts, delays the customer noticing, and can affect your account's standing with payment networks that penalize excessive retries on dead cards.
Not distinguishing retriable from non retriable decline reasons in your own communications. "Please try again" is the wrong email for "your card expired", the customer needs to add a new card, not wait for a retry.
Building your own retry scheduler instead of using the provider's. The provider's smart retry logic is tuned against real issuer behavior; reinventing it with a naive "retry every 3 days" cron job usually recovers less revenue.
No self serve recovery path. If the only way to fix a failed payment is "contact support," you've turned an automatable problem into a staffing cost and a slower recovery time.
Non idempotent notification sends. A redelivered invoice.payment failed webhook (Lesson 7's core lesson) must not re send the "your card was declined" email for the third time in an hour.
Confusing involuntary and voluntary churn in reporting. If your churn dashboard can't tell "customer clicked cancel" from "customer's card died and nobody fixed it," you can't tell whether your dunning process is working.

Terms used.
Dunning, the process of pursuing payment after a charge fails: retries, notifications, and eventual resolution (recovery or cancellation).
Involuntary churn, a customer loses access due to a payment failure they didn't intend, as opposed to voluntary churn (they chose to cancel).
Decline reason / decline code, the category a failed charge falls into (insufficient funds, expired card, fraud block, etc.), used to decide retry strategy and customer messaging.
Smart retry, a provider managed retry schedule that times retry attempts based on factors like issuer behavior rather than a fixed interval.
Grace period, a window after a payment first fails during which you continue granting some or all access, defined by your own business logic, not the provider.
past due, subscription status indicating an invoice failed to collect and retries are (or were) in progress.
unpaid, subscription status indicating retries were exhausted without the invoice collecting, but the subscription itself was not canceled.
Card updater, a card network service that lets the provider silently refresh an expired or reissued card's details without customer action.
Billing portal, a provider hosted, provider secured page where customers can update their payment method themselves.

Going deeper.
Read your provider's documentation on configuring retry schedules and the subscription behavior when retries are exhausted, the exact defaults and configuration options vary and change over time, so verify against current docs rather than assuming.
Look at your provider's decline code reference to see the exact taxonomy it exposes, and decide which codes you treat as retriable versus "needs a new card" in your own messaging.
If you operate in a region with Strong Customer Authentication or similar requirements, failed payments can also stem from authentication challenges, not just funds or fraud, worth a dedicated look if that applies to you.

Check yourself.

Questions
Why is cutting off access on the very first failed charge usually the wrong policy?
What's the difference between past due and unpaid, and which one implies retries have been exhausted?
Where does "grace period" logic live, in the provider, or in your own system? Why does that matter for how you implement it?
Give an example of a decline reason where retrying immediately is pointless, and one where it's likely to work.
What field would you add to your subscription record to compute grace period elapsed time, and what two webhook events must maintain it?

Answers
Many failures (especially insufficient funds) are temporary and self resolve within days; cutting access immediately turns a recoverable blip into lost revenue and an angry customer, when a short grace period would have let the retry succeed quietly.
past due means an invoice failed and the provider is still (or was recently) retrying it; unpaid means the configured retries were exhausted and collection failed, but the subscription itself wasn't set to auto cancel. unpaid implies retries are done; past due does not.
In your own system, the provider only reports status (past due, unpaid, etc.); it has no concept of "still let them in for 3 more days." You compute grace period access yourself from the status plus a timestamp you maintain.
A closed/stolen card will never succeed on retry, retrying it is pointless and can hurt standing with payment networks. Insufficient funds is often worth retrying, since paydays and account top ups make a later attempt likely to succeed.
A past due since timestamp (or equivalent), set when invoice.payment failed first moves the subscription into past due, and cleared when invoice.payment succeeded (or the subscription returning to active) fires. Both handlers must be idempotent so redelivered webhooks don't corrupt it.

TL;DR.
Dunning = the full process after a failed charge: retries, notifications, grace period, eventual recovery or cancellation.
Involuntary churn (payment failed) is distinct from voluntary churn (customer canceled), track them separately.
The provider runs the retry schedule; you configure how many attempts and what happens when they're exhausted (unpaid vs auto cancel).
past due ≠ blocked. Build an explicit grace period as a business rule, computed from a past due since timestamp you maintain.
Entitlements should have at least three states: full access, degraded/grace access, revoked, not just "active or not."
Decline reasons matter: retriable (insufficient funds) vs. dead (expired, stolen, closed) should drive different messaging, not the same "please retry" email.
Card updater networks and a self serve billing portal recover failures without support tickets.
Every dunning webhook handler must be idempotent, retries, recoveries, and redelivered duplicates all arrive as webhooks (Lesson 7 is load bearing here too).
Log fail/retry/recover/exhaust events distinctly so you can measure and improve involuntary churn recovery over time.


Part 13. Usage Metering And Aggregation.

Usage Metering and Aggregation.
Usage based billing turns your application into a sensor network, every event you fail to capture correctly is revenue or trust you don't get back.

Tier: 9/10 Usage Meterer Lesson handle:

Intuition.

Flat and per seat pricing bill something you already know: a plan, a headcount. Usage based pricing bills something that happens, an API call, a gigabyte transferred, a video transcoded, a message sent. Nobody hands you that number. You have to notice every occurrence, record it exactly once, add the occurrences up over a time window, and hand the provider a quantity it trusts enough to put on an invoice.

That's a different discipline than everything else in this guide. Lifecycle, entitlements, proration, those are about state you can re read at any time: "what plan is this account on right now?" Usage is about events you can never re read. If your server crashes half a second after a customer's API call succeeds but before you recorded the usage, that call is gone. You cannot go back and ask the customer's browser to resend it. This is the same class of problem as financial ledgers and audit logs: append only, idempotent, reconciled, because the cost of getting it wrong is either angry customers (overcharged) or quiet revenue leakage (undercharged), and both erode trust once discovered.

The mental model: usage metering is an ingestion pipeline with a billing system as its final consumer. Raw events flow in continuously; you deduplicate and store them durably; you aggregate them into windows that match the provider's billing cycle; you report a single number per window per subscription item; the provider turns that number into invoice line items. Every stage between "the event happened" and "the provider has a number" is a place bugs hide, and the earlier a bug lives in that pipeline, the more customers it silently affects.

What's actually happening.

Recall from Lesson 3 (Pricing Models) that usage based prices attach a metered price to a subscription item, instead of a fixed quantity, the provider expects you to report quantity for each billing period. Recall from Lesson 2 (The Provider Boundary) that the provider is money truth: it computes the invoice, applies tax, handles the charge. Usage metering is the piece that sits entirely on your side of that boundary, the provider has no way to know a customer called your API 40,000 times unless you tell it.

There are three layers to get right, and they fail independently:

1. Capture, recording that an event happened, exactly once, durably.

An event is something like "customer X consumed 1 unit of Y at time T." The capture layer's job is to get that fact into durable storage before anything else happens, before you respond success to the customer, ideally in the same transaction or close to it. This is harder than it sounds for three reasons:
Retries create duplicates. If your metering call to record usage times out but actually succeeded, and your code retries, you've now recorded the event twice. Networks don't tell you whether a timed out request landed.
Concurrent requests race. Two workers processing the same logical event (a webhook redelivery, a queue message picked up twice) can both try to record it.
Crashes lose events. If you increment an in memory counter and the process dies before flushing, that usage is gone and unrecoverable, you cannot ask "did customer X call the API in the last 30 seconds" retroactively with certainty.

The fix pattern is the same one from Lesson 7 (Webhooks and Idempotency): every usage event gets an idempotency key, something derived from the event itself (a request ID, a natural composite of customer+resource+timestamp+nonce), and you store events keyed by that value with a uniqueness constraint. Recording becomes "insert if not exists" rather than "increment." A duplicate delivery of the same key is a no op, not a double count.

2. Aggregation, summing raw events into a billable quantity over a window.

Raw events are too granular and too voluminous to send to the provider one at a time (some providers explicitly design against this, batching and reporting periodic aggregates is the intended pattern, not a one event per API call pattern). You aggregate: sum, count, or take a max/high watermark over a time window that lines up with the subscription's billing period. This is a straightforward, except period boundaries are exactly where off by one bugs live. An event stamped at 23:59:59.999 must land in the correct period; an event that arrives late (network delay, retried after an outage) must still aggregate into the period it actually occurred in, not the period it happened to be received in. This is why you timestamp events by occurrence time, not ingestion time, and why your aggregation query is a range over occurrence time, not "whatever came in since I last aggregated."

3. Reporting, telling the provider the number.

Once you have a per subscription item quantity for the current billing period, you report it to the provider so it can appear on the upcoming invoice. Two common shapes: incremental ("add 500 to this period's running total") and absolute/set ("as of now, this period's total is 48,200"). They are not interchangeable, reporting an increment twice double counts; setting an absolute value twice is safe (idempotent by construction) but requires you to have computed the correct total yourself, which means your own aggregation had better be right. Whichever shape you use, the report call itself needs the same idempotency discipline as any provider mutation: if you're not sure whether your last report landed, you need a way to find out before blindly resending.

The gap between "quantity you computed" and "quantity the provider has" is a second reconciliation problem, layered on top of the reconciliation problem in Lesson 10. It's worth previewing here because it's specific to usage: periodically pull the provider's recorded usage for a subscription item and diff it against your own aggregate. Drift here is silent, nobody gets an error, the invoice just quietly bills the wrong number, so it needs a proactive check, not a reactive one triggered by a complaint.

Takeaway: capture must be idempotent at the event level, aggregation must be idempotent at the window level, and reporting must be checked against the provider's own record, three separate places drift can enter.
Common misconception: "I'll just increment a counter every time the event happens, and periodically send the counter value to the provider." This conflates capture and aggregation into one lossy step. If you only ever have a counter, you cannot answer "did I already count this specific event" (no idempotency), you cannot recompute a window if you find a bug (no raw events to replay), and you cannot audit a customer's dispute ("show me what you billed me for") beyond a single number. Store the raw events; derive the counter from them, don't let the counter be your only record.

The workflow (copy this).
Define the billable unit precisely, in writing, before you write code. "One API call" is ambiguous, does a failed request count? A cached response? A request that was rate limited? Write down the exact rule (e.g., "any request that reaches the business logic, regardless of response status, counts as one unit") and treat it as a contract between engineering and whoever owns pricing. This rule is what customers will eventually read in your billing docs and dispute against.
Generate an idempotency key at the point of occurrence, not at the point of recording. The key should be derivable from the event itself, a request ID already present in your system, or a composite of (customer, resource, action, a nonce or timestamp with enough precision to be unique). If you generate the key only when the recording code runs, a retry of that code generates a new key and defeats the purpose.
Persist the raw event synchronously, or as close to the triggering action as your latency budget allows, with a uniqueness constraint on the idempotency key. A database unique index (or equivalent) turns "insert if not exists" into an atomic operation you don't have to hand roll with locks.
Timestamp by occurrence time. Store when the usage happened, not when you got around to processing it. This is what lets late arriving events aggregate into the correct billing period instead of leaking into whatever period happens to be current at ingestion time.
Aggregate on a schedule that comfortably precedes the provider's invoice finalization, not at the last possible moment. Recall from Lesson 4 that invoices move through a draft period before finalizing, usage needs to be reported while the invoice is still open. Aggregating hourly or daily (rather than only once at period end) also gives you room to catch problems before they reach a customer's bill.
Report using the shape (incremental vs. absolute) that matches your aggregation strategy, and prefer absolute/set style reporting when the provider supports it, it tolerates a resend without special casing "did I already send this" logic, because reporting the same total twice is a no op by definition.
Build a reconciliation check that runs independently of the reporting path: pull what the provider actually has recorded for each subscription item, compare to your own aggregate, and alert on any mismatch above a small tolerance. Do this before a customer notices, not after.
Expose the raw events (or a per period breakdown) to support/ops tooling, even if customers never see it directly. The first question in any usage billing dispute is "show me exactly what you counted," and a bare aggregate number cannot answer that.

Produce the artifact.

Design the usage event schema and the aggregation query for a single billable metric in your system (pick something concrete: "API requests," "GB processed," "seats active days," whatever fits your product). Produce:
The event record shape, every field you'd store per raw usage event, and which field is the idempotency key.
The aggregation query (pseudocode or real SQL) that sums events into a billing period quantity, explicit about which timestamp field it filters on and why.
The reporting call, stated as: what shape (incremental or absolute), what triggers it, what happens if it fails partway.
The reconciliation check, stated as: what you compare, on what cadence, what the alert threshold is.

A minimal worked example for "API requests," to calibrate scope, not a template to copy verbatim:

Pitfalls.
Counting at the wrong layer. Incrementing a counter in application code that runs on every retry of a request (rather than once per successfully served request) silently inflates usage. Decide whether retries of your own code should count before you write the increment.
Using ingestion time instead of occurrence time. A burst of late arriving events (after a queue backup, a downstream outage) all stamped "now" will pile into the wrong billing period and produce a spike that doesn't match what the customer actually did.
No idempotency key, "unique enough" composite keys. A composite of (customer id, timestamp to the second) looks unique until two events for the same customer legitimately happen in the same second, then real usage silently vanishes as a false duplicate.
Aggregating only once, right before period close. This leaves no time to catch a bug before it reaches an invoice, and it means a processing failure at that single critical moment has no earlier successful run to fall back on.
Reporting incremental deltas without idempotent delivery. If "add 500" can be delivered more than once because you weren't sure the first attempt landed, you will double bill customers under exactly the conditions (network flakiness, timeouts) that make idempotency matter everywhere else in this guide.
Treating the provider's number as automatically correct. The provider only knows what you reported. If your aggregation was wrong, the provider will faithfully bill the wrong number, the provider being "money truth" for charging doesn't make it truth for usage, because usage truth originates in your system.
No raw event retention, or retention shorter than your dispute window. When a customer disputes a bill weeks later, "we only kept the aggregate" means you cannot show your work.
Metering something the pricing model doesn't actually price. Teams sometimes build elaborate metering for a dimension marketing later decides not to charge for, or price a dimension nobody built metering for. Confirm the priced unit and the metered unit are the literal same thing before either team builds.

Terms used.
Usage event, a single discrete occurrence of the billable action, captured with enough detail to be counted exactly once.
Idempotency key, a value derived from the event itself that lets a duplicate delivery or duplicate processing attempt be recognized and discarded rather than double counted. Same concept as in Lesson 7, applied to usage capture instead of webhook handling.
Occurrence time vs. ingestion time, when the usage actually happened, versus when your system got around to recording or processing it; aggregation must filter on occurrence time to assign late arriving events to the correct billing period.
Aggregation window, the time span (typically matching the subscription's current billing period, see Lesson 4) over which raw events are summed into a single billable quantity.
Billable quantity, the single number, per subscription item per period, that you report to the provider and that the provider turns into an invoice line item.
Incremental vs. absolute (set style) usage reporting, two shapes for telling the provider a quantity: "add N to what you have" (not naturally idempotent, resending double counts) versus "the total for this period is now N" (naturally idempotent, resending is a no op).
Metered price, recall from Lesson 3: a price object where quantity is supplied by usage reporting rather than fixed at subscription time.
Reconciliation (usage scoped), comparing your own aggregated usage against what the provider has actually recorded for a subscription item, to catch drift between the two before it reaches a customer's invoice. A specific case of the broader reconcile provider with your own DB problem covered fully in Lesson 10.

Going deeper.
Look at how your specific provider's usage/metering API is documented, the exact terminology (e.g., "meter events," "usage records") and whether it supports absolute or only incremental reporting varies, and that detail should drive your reporting shape decision in step 6 of the workflow.
Read about event sourcing as a general pattern, usage metering is a domain specific instance of "derive current state by replaying an append only log of facts," and the tradeoffs (storage growth, replay cost, snapshotting) generalize.
Study how your provider represents usage that arrives after an invoice has already been finalized for that period, late events are inevitable at scale, and the handling (next period rollover, credit note, rejected) is a policy decision your business needs to make explicitly, not one you should back into by accident.

Check yourself.
Why is timestamping usage events by occurrence time rather than ingestion time critical for correct aggregation?
Because aggregation queries filter events into billing periods by timestamp. If events are stamped by when they were processed rather than when they actually happened, a delayed batch of events (from a queue backup, retry, or outage) gets misassigned to whatever period is current at processing time instead of the period it actually occurred in, corrupting both periods' totals.
Why doesn't "insert if not exists on a unique idempotency key" fully solve duplicate counting if the key is generated inside the retry prone code path?
If the key itself is regenerated each time the recording code runs (e.g., a fresh random ID or a low precision timestamp), then a retry produces a different key for the same logical event, so the uniqueness constraint never fires and the duplicate slips through. The key must be derived from something stable about the event itself, generated once at the point of occurrence.
What's the practical difference between incremental and absolute (set style) usage reporting, and why does it matter for idempotency?
Incremental reporting says "add N to the current total", resending the same report after an uncertain delivery double counts, because the provider has no way to know the second call is a repeat. Absolute reporting says "the total for this period is now N", resending is safe because the same value simply overwrites itself, making the report idempotent by construction.
Why should raw usage events be retained rather than only keeping the aggregated total?
Aggregates can't be audited or recomputed. If a customer disputes a bill, or a bug is later found in the aggregation logic, raw events are what let you show exactly what was counted and re run corrected aggregation, a bare running total gives you nothing to fall back on.
Why is a proactive reconciliation check (comparing your aggregate against the provider's recorded usage) necessary even if capture and reporting both look correct?
Drift between your system and the provider's is silent by nature, no error is thrown when your reported number is wrong, the invoice simply reflects the wrong quantity. Without a periodic, independent diff against what the provider actually has on record, the first sign of a metering bug is often a customer complaint after they've already been billed incorrectly.

TL;DR.
Usage metering is a three stage pipeline: capture (record each event exactly once), aggregate (sum into billing period windows), report (hand the provider a trusted quantity).
Give every usage event an idempotency key derived from the event itself, generated once at occurrence, not regenerated on retry.
Timestamp by occurrence time; aggregation must filter on occurrence time so late arriving events land in the correct billing period, not whatever period is current at processing time.
Persist raw events with a uniqueness constraint, don't let a bare counter be your only record; you need it for audits, disputes, and replay after bugs.
Aggregate on a recurring schedule well before invoice finalization, not once at the last moment.
Prefer absolute/set style reporting over incremental deltas when the provider supports it, it's idempotent by construction; incremental reporting double counts on resend.
The provider is money truth for charging, not for usage, usage truth originates in your system, and the provider only knows what you reported.
Build a standing reconciliation check that diffs your aggregate against the provider's recorded usage; drift is silent until someone's invoice is wrong.
Define the exact billable unit in writing before writing any capture code, ambiguity here becomes a pricing dispute later.


Part 14. Reconciliation And Architecture.

Reconciliation and Billing Architecture.
Your database and the provider will disagree eventually, the whole system is designed around that fact, not around preventing it.

Tier: 10/10 Billing Architect Lesson handle:

Intuition.

Nine lessons in, you've built the pieces: provider objects, pricing, lifecycle, entitlements, proration, webhooks, dunning, usage. Each one assumed the others were working correctly. This lesson removes that assumption.

Here's the uncomfortable truth about billing systems: your database and the provider's database are two independent sources of truth that are supposed to agree, kept in sync by a network, a queue, and code you wrote. Every one of those can fail. A webhook gets dropped by a proxy timeout. A deploy happens mid event. Someone issues a refund from the provider's dashboard instead of your app, bypassing your code entirely. Your database migration silently drops a column your webhook handler needed.

None of these are exotic failures. They are the normal operating condition of any system that has been running for more than a few months at more than trivial scale. A billing architecture that assumes "the sync will always work" is not really an architecture, it's a hope. A billing architecture that assumes "the sync will drift, and here is how we detect and correct that" is the real thing.

This lesson is about designing for the drift: reconciliation as a standing process, not a one time fix; refunds and credits as first class flows, not afterthoughts; tax as a real system boundary you must acknowledge even if you don't build it yourself; and then, because this is the last rung, pulling all nine previous lessons into one coherent picture of what a production billing system actually looks like end to end.

What's actually happening.

Why drift is guaranteed, not just possible.

Go back to Lesson 2's provider boundary: the provider owns money truth. Your database holds a derived copy of billing state, plan, status, entitlements, that you update in response to events (Lesson 7) or API responses (Lesson 6). Any derived copy can go stale relative to its source. The question was never "will these ever disagree," it was "how do we notice and fix it when they do."

Concretely, drift happens through:
Missed or delayed webhooks. Even with retries (Lesson 7), a webhook can be delivered late, or, in provider outages or misconfiguration, never delivered at all. Your DB doesn't know an event happened until it processes the event.
Out of band changes. Someone on your team issues a refund, cancels a subscription, or edits a customer directly in the provider's dashboard. No webhook handler bug here, your code did exactly what it was supposed to. The problem is the change didn't originate in your app, so nothing prompted your DB to update, except the webhook that dashboard action itself fires, which brings you back to the same reliability question.
Handler bugs. A webhook handler that silently swallows an exception, an idempotency key collision that suppresses a legitimate update, a schema change that breaks deserialization for one event type. These fail quietly, no alert, no crash the user sees, just a database that's slightly wrong.
Partial failures in multi step operations. You update your DB, then call the provider, and the network call times out. Did it succeed on the provider's end or not? You don't know without checking.
Provider side data corrections. Providers occasionally correct their own records (chargeback reversals, fraud reviews) that generate events you must handle correctly or drift again.

None of these are rare edge cases you can engineer away entirely. You can reduce their frequency (better handlers, better idempotency, better monitoring) but you cannot get their probability to zero over a long enough time horizon. So the design goal shifts: not "prevent all drift" but "bound how long drift can persist undetected and make correction cheap."
Common misconception: "If our webhook handler is idempotent and never crashes, we don't need reconciliation." Idempotency protects you from processing the same event twice, and crash safety protects you from losing work mid handler. Neither protects you from an event that was never delivered, a manual change that never fired the event you expect, or a bug that processes an event incorrectly rather than not at all. Reconciliation is a separate, independent safety net, it catches classes of failure that good webhook hygiene cannot.

Reconciliation as a standing process.

Reconciliation means periodically comparing your database's billing state against the provider's actual state and correcting mismatches. It is not a debugging technique you reach for during an incident, it is a scheduled job that runs continuously, the same way you'd run a data integrity check on any system holding a derived copy of someone else's truth.

A minimal reconciliation job does three things:
Pull current state from the provider for a batch of subscriptions/customers, status, current period, plan, next invoice date.
Compare against your database's corresponding rows.
On mismatch: log it, alert if severity warrants, and reconcile, typically by treating the provider as authoritative and updating your DB, since Lesson 2 established the provider owns money truth. (The exception: reconciling entitlements derived from plan, which is your business logic, not the provider's.)

A reconciliation job doesn't just fix rows, it measures your webhook pipeline's health by how often it has to.

The threshold check in that last diamond is the part teams skip and then regret. A reconciliation job that silently fixes a handful of mismatches every night looks like it's "working." But if the correction rate creeps up, that's a leading indicator that something in your webhook pipeline is degrading, a deploy that broke a handler, a provider API version change, a queue backing up, long before anyone notices from customer complaints. Track the correction count as a metric, not just a side effect.

Scope reconciliation to what's cheap to check often (subscription status, plan ID) and run deeper checks (full invoice history, usage totals) less frequently. Full historical reconciliation against every invoice ever issued is expensive and rarely necessary, recent activity is where drift concentrates, because that's where recent code changes and recent webhook traffic live.

Refunds and credits.

Refunds and credits are where reconciliation stops being theoretical and starts being about money moving backward, and they interact with entitlements and invoices in ways that are easy to get wrong.

Refund, money is returned to the customer's payment method. This happens on the provider side (that's who touched the card) and, like every other money event, should reach your system as a webhook, not as something your app "decides" and pushes outward in isolation. Even when you initiate a refund through your app's admin panel by calling the provider's API, you still want the resulting event to be what actually updates your DB, so that a refund issued from the provider's dashboard by a support rep updates your DB the exact same way a refund issued through your app does. One code path, one source of truth, regardless of where the refund was initiated.

Credit, an amount applied to the customer's balance with the provider, to be consumed against a future invoice, rather than returned to a card. Credits are how you typically handle "we owe you something but don't want to touch the payment rail", service outages, goodwill gestures, downgrade true ups.

The question that trips people up: does a refund revoke entitlements? There's no universal answer, it's a product decision, but you have to make it explicitly rather than let it fall out of whatever your webhook handler happens to do:

The chargeback row deserves its own note: a chargeback is not a normal refund. It's the customer's bank forcibly reversing the charge, usually accompanied by a fee to you, and it can arrive well after the entitlement period it covered has ended. Your reconciliation and refund handling logic needs to treat "dispute opened," "dispute lost," and "dispute won" as distinct events, because they have different implications for whether you keep, revoke, or never granted the entitlement in question. Don't fabricate specifics about how any one provider structures these events, the point to internalize is that chargebacks are a different event class from voluntary refunds, and your handler code should treat them as such rather than reusing refund logic wholesale.

Tax and VAT, existence, not implementation.

This lesson will not teach you tax rates, thresholds, or jurisdiction rules, those change by law, vary by region, and any specific number given here would be exactly the kind of fabricated detail this guide avoids. What you need at the architecture level is narrower and more durable: knowing that tax is a real system boundary that touches your billing design, even before you've decided how to solve it.

A few structural facts that hold regardless of jurisdiction or provider specifics:
Tax calculation typically needs to happen at invoice generation time, not at subscription creation time, because it depends on the customer's current location/status and the amount actually being billed, both of which can change between when a subscription is created and when each invoice is generated.
Tax inclusive vs tax exclusive pricing is a decision that ripples into your pricing page and price object design (Lesson 3), whether the price shown to a customer already contains tax or has it added at checkout is a product and legal decision, not a billing implementation detail you can bolt on later.
Providers commonly offer tax calculation as an add on capability rather than something bundled automatically into every invoice, meaning "we use a Stripe shaped provider" does not by itself mean "tax is handled." It's a separate system you opt into and configure, with its own registration/nexus obligations that are legal, not technical.
Tax remittance (actually paying collected tax to the correct authority) is typically a separate concern from tax calculation (computing the correct amount to charge). A provider or add on service may help with calculation and even remittance, but whether you owe tax in a given jurisdiction at all is a legal determination, not something inferable from your codebase.

The architectural takeaway: leave a seat at the table for tax. Your invoice data model should have a place for tax line items and a tax identifier on the customer (many B2B contexts need to capture a VAT/tax ID). Your reconciliation process should include tax amounts when comparing invoice totals, not just the subtotal. Beyond that, treat tax as "consult someone who owns this" territory, same as you would for financial or legal compliance generally, not as a feature you casually build the way you'd build proration.

Holding the whole system as one design.

Here's the full picture, all ten lessons as one architecture:

Money truth flows one direction from the provider through webhooks; your DB is a correctable mirror, never the source.

Read that diagram as the summary of everything this guide has built toward. Every arrow into A1 (your DB) originates from the provider, either via webhook (fast path) or reconciliation (safety net). Nothing in your application should be treated as more authoritative about billing state than the provider, your DB's job is to be a fast, locally queryable, correctable mirror of that truth, plus the business logic (entitlements) that's genuinely yours to own.

The single sentence that ties the whole guide together: a subscription billing system is not "call the API and store the response", it's an ongoing, self correcting synchronization between your application and a financial system of record, and every lesson in this ladder is a piece of keeping that synchronization honest.

The workflow (copy this).

A reconciliation and drift handling checklist to design or audit a billing system against:
Identify every field in your DB that is a copy of provider state (subscription status, plan ID, period dates, payment method status). List them explicitly, you can't reconcile what you haven't enumerated.
For each field, confirm there's a webhook event that updates it. If a field can change on the provider side with no corresponding event reaching your handler, that's a gap, either subscribe to more events or accept that field will only ever be corrected by reconciliation.
Build a scheduled reconciliation job that pulls provider state for active subscriptions and diffs against your DB. Start with a manageable scope (status + plan) before expanding to deeper checks.
Decide, per field, what "provider wins" means in code, usually a straight overwrite, but for entitlements, a recompute through your own derivation logic (Lesson 5), not a raw copy.
Log every correction with enough context to diagnose why it happened (which webhook should have caught this, when it last succeeded, what the diff was). A correction with no diagnostic trail teaches you nothing the second time it happens.
Alert on correction rate anomalies, not just on individual corrections, a steady trickle is normal, a spike is a signal.
Route all refunds through one code path regardless of where they're initiated (your admin UI or the provider's dashboard), the webhook the refund fires is that path.
Write down your entitlement on refund policy explicitly (see the table above) rather than letting it be implicit in handler code someone wrote for a different reason.
Confirm your invoice data model has room for tax line items and a customer tax ID, and confirm someone with legal/financial authority, not engineering judgment alone, has signed off on where and how tax is calculated.
Draw your own version of the system diagram above for your actual stack, and check every arrow points the direction money truth should flow: from provider, into your DB, never the reverse.

Produce the artifact.

Produce a one page "Billing System Map" for a hypothetical (or real) product, containing:
A short table listing every piece of billing state you'd store locally, each row noting: the field, which webhook event(s) update it, and what "reconcile" means for that field (overwrite vs. recompute).
A one paragraph refund/entitlement policy, written the way you'd write it for a teammate who has to implement it, decisive, not hedged.
One sentence stating your tax posture: whether tax calculation is out of scope for v1, delegated to a provider add on, or handled by a dedicated service, and who owns that decision.
A redrawn version of the system diagram from this lesson, adapted to your actual provider and stack (swap in real service/table names).

This artifact is deliberately the same shape as something you'd actually put in a design doc before building a real billing system, that's the point of the ladder ending here.

Pitfalls.
Treating reconciliation as a one time backfill script instead of a standing job. Drift doesn't stop after the first cleanup; it's continuous, so detection has to be continuous too.
Making your DB authoritative "just this once" for convenience. The moment your app writes a subscription status directly to your DB without it flowing from a provider event, you've created a second source of truth, and now reconciliation has to guess which one is right.
Silent reconciliation with no alerting. A job that quietly fixes things every night hides the exact signal (rising correction rate) that would tell you your webhook pipeline is degrading.
Refund logic that lives only in your app's admin panel, so a refund issued from the provider's dashboard doesn't trigger your entitlement logic at all. Always drive off the webhook, not the button.
No explicit policy on refund vs entitlement, leaving it to whatever a webhook handler happens to do, discovered only when a customer asks "why do I still have access after my refund" or the opposite.
Assuming a Stripe shaped provider "does tax for you." Tax calculation is commonly a separate, opt in capability, and remittance obligations are a legal question no provider answers for you automatically.
Building deep reconciliation (every invoice, forever) before shipping shallow reconciliation (current subscription state). Start where drift is cheapest to check and most consequential, active subscriptions, and expand from there.
Forgetting that chargebacks are not refunds and reusing refund handling code for them, missing the dispute lifecycle events and fee implications that come with a chargeback.

Terms used.
Reconciliation, the process of comparing your local billing state against the provider's actual state and correcting mismatches.
Drift, the accumulated divergence between your database's billing state and the provider's true state.
Money truth, the principle (Lesson 2) that the provider, not your database, is authoritative for what has actually been charged, refunded, or is owed.
Refund, money returned to a customer's original payment method.
Credit, a balance applied to a customer's account with the provider, consumed against future invoices rather than returned to a payment method.
Chargeback / dispute, a forced reversal of a charge initiated by the customer's bank, distinct from a voluntary refund, with its own event lifecycle and often an associated fee.
Tax inclusive / tax exclusive pricing, whether a displayed price already contains tax or has tax added at checkout.
Nexus, the legal concept (not defined further here, a legal, not engineering, determination) governing whether a business owes tax in a given jurisdiction.
Correction rate, the frequency at which a reconciliation job finds and fixes mismatches; used as a health signal for the webhook pipeline.
System of record, the single authoritative source for a given piece of data; for money, that's the provider, not your application database.

Going deeper.
Read your provider's documentation on reconciliation, refunds, and disputes directly rather than relying on secondhand summaries, this is exactly the kind of jurisdiction and provider specific detail that goes stale and that this lesson deliberately avoided fabricating.
Look at how your provider represents balance/credit objects versus refund objects in their API reference, since the two are commonly modeled quite differently even though both feel like "the customer gets money back."
If your product has any international customers, read up on the general concept of tax nexus and marketplace facilitator rules before assuming your provider's tax add on (if any) covers your exposure, this is worth a conversation with someone who owns tax/legal, not just documentation reading.
Revisit Lesson 7 (Webhooks and Idempotency) alongside this lesson, reconciliation is the second half of the reliability story that webhooks start.

Check yourself.

Q1. Why can't idempotent, crash safe webhook handlers alone guarantee your DB never drifts from the provider?

Idempotency and crash safety protect against processing the same event twice or losing work mid handler, but they can't protect against an event that was never delivered at all, a manual change made directly in the provider's dashboard that doesn't reach your handler correctly, or a handler bug that processes an event but writes the wrong result. Reconciliation is a separate, independent check that catches these failure modes.

Q2. A customer gets a partial goodwill refund but keeps their subscription active. Should their entitlements change? What about a customer whose subscription is fully refunded and canceled?

No entitlement change for the partial goodwill refund, they're still an active, paying customer for the current period; the refund was a billing correction, not a cancellation. For the full refund with cancellation, entitlements should be revoked, the same as any other cancellation, since they're no longer a paying customer going forward.

Q3. Why should tax calculation typically happen at invoice generation time rather than at subscription creation time?

Tax depends on the customer's current status/location and the actual amount being billed, both of which can change between when a subscription is first created and when each individual invoice is generated later. Calculating tax once at creation and never revisiting it would produce stale, potentially wrong amounts on later invoices.

Q4. What does a rising correction rate from your reconciliation job most likely indicate, and why should you alert on it rather than let the job just quietly fix things?

A rising correction rate is a leading indicator that something upstream, a webhook handler, a recent deploy, a provider API change, a backed up queue, is systematically failing to keep your DB in sync. If the job silently fixes mismatches without surfacing the rate as a metric, you lose that early warning and only find out about the underlying problem later, likely from a customer complaint or a bigger incident.

Q5. Why should a refund initiated from your app's admin panel and a refund initiated from the provider's dashboard both update your database through the same code path?

Because the provider, not your app, is the source of money truth, if your app updates its DB directly when it initiates a refund but relies on nothing when a refund happens elsewhere (like the provider dashboard), you've created two divergent paths with inconsistent behavior. Driving both off the same webhook event ensures your DB reflects reality regardless of where the refund actually originated.

TL;DR.
Your database is a derived, correctable mirror of the provider's billing state, never treat it as equally authoritative.
Drift is guaranteed, not just possible: missed webhooks, out of band dashboard changes, handler bugs, and partial failures all produce it over time, no matter how careful your code is.
Reconciliation is a standing scheduled job, not a one time fix, pull provider state, diff against your DB, and let the provider win on overwrite, or recompute (for entitlements) rather than raw copy.
Track correction rate as a health metric, a spike means your webhook pipeline is degrading, not just that reconciliation is "doing its job."
Route all refunds through one webhook driven code path, regardless of whether they're initiated in your app or the provider's dashboard.
Decide your refund to entitlement policy explicitly, full refund + cancellation typically revokes access; partial goodwill refunds typically don't.
Chargebacks are not refunds, they have their own dispute lifecycle and often a fee; don't reuse refund handling code for them.
Tax is a real architectural boundary, not a feature to bolt on, leave room in your data model for tax line items and customer tax IDs, but treat rates, nexus, and remittance as legal questions, not engineering ones.
The whole guide's throughline: money truth flows one direction, from the provider through webhooks (and reconciliation as the backstop) into your application, everything you built in Lessons 1 9 is a piece of keeping that flow honest.


Part 15. Debug.

Billing & Subscriptions: Debugging at Staff Level.
Billing bugs don't crash, they drift. Two ledgers that should agree quietly stop agreeing, and someone's money or someone's access is wrong until a human notices.

Everything in this playbook rests on the guide's spine: the provider owns the money truth, your database owns the access truth, webhooks are the channel that syncs them, and reconciliation is the safety net for when the channel fails (concepts). Almost every billing bug is a failure of that sync, a message dropped, applied twice, applied out of order, or applied wrong, and the whole art of debugging this domain is figuring out where in that pipeline the two truths came apart. Get oriented on that map and most "weird billing bugs" resolve into "an event did or didn't do what I assumed."

What makes this domain distinct is the silence. A rendering bug is visible; a null pointer throws. A billing bug sits there looking fine, a subscription that's active on both sides but grants the wrong features, a usage total that's off by 3%, a customer locked out while their card is perfectly valid. There's no stack trace pointing at the line. The evidence has to have been captured before you arrived, which is why this playbook and tools.md are two halves of one thing.

How this layer fails.

The characteristic failure modes of billing are not generic "the code is wrong" bugs, they're specific to a system where an external source of truth, an asynchronous channel, and your own state are all trying to stay in agreement.
Sync channel drops. A webhook the provider sent never got applied, signature verification rejected it, your endpoint 500'd before persisting, or a background job died after the ack. The two ledgers silently diverge and stay diverged until reconciliation or a customer catches it. This is the single most common billing failure and the reason the sync channel is called load bearing.
Double apply. A non idempotent handler processes the same at least once delivered event twice, or a retried outbound request creates a second object. The symptom is doubling: double charge, double grant, double dunning email, usage billed twice.
Out of order application. Events for one subscription arrive in a different order than they were generated, and a naive "set local status = payload.status" handler applies an older event after a newer one, stomping correct state with stale data.
Two truths drift. The provider's plan (money truth) and your entitlements (access truth) fall out of alignment in one of two directions: a paying customer locked out (access lags a successful payment), or a churned customer still using premium (access lags a cancellation). Both are drift; they're mirror images with very different business consequences.
Proration and anchor surprises. A mid cycle plan change computes an unexpected credit or charge, or shifts the billing anchor so the next renewal lands on a date nobody expected. The math is correct per the provider's proration rules but surprising relative to what the customer or the code assumed.
Metering miscounts. Usage is billed twice (dedupe failed on a retried event) or missed entirely (event landed outside the aggregation window or after the period's high water mark). A counting problem wearing a money hat, and the count went wrong before anything was reported.
Boundary confusion. Someone trusted the wrong ledger, read the provider as authoritative for access, or the local DB as authoritative for money, and built logic on the ledger that isn't the source of truth for that fact.
Test/live and key leakage. State that looks broken is actually state created in the wrong mode, or an event signed with a rotated secret, or a key from the wrong environment. Not a logic bug at all, a configuration bug wearing a logic bug's clothes.

The triage sequence.

The first fifteen minutes decide whether you spend the next two hours in the right place. The order below is not arbitrary, it walks the sync pipeline from the authoritative end toward the suspect end, so each step either clears a stage or hands you the next.

First: establish the money truth. Open the affected customer in the provider dashboard and read their real state cold, subscription status, latest invoice, latest charge, before forming a theory. Your database is the thing under suspicion, so you cannot use it to define "correct." This one read reframes the entire bug: if the provider says past due, you're not debugging a code bug, you're looking at dunning (L08) working as designed. If the provider says active and your app disagrees, now you have a real drift to chase.

Second: locate the pivotal event. Whatever should have changed, a grant, a revoke, a plan change, was driven by an event. Go to the provider's event log and find it. This collapses three possibilities into one answer: the event never fired (a provider side or configuration issue), it fired but delivery failed (an ingestion issue, the log shows failed delivery attempts), or it delivered cleanly with a 2xx (your handler is the suspect). You look here second because it definitively routes the rest of the investigation and takes thirty seconds.

Third: check what your receiver did with it. Cross reference the event against your own webhook events table. Present and processed cleanly, but state is still wrong? The bug is in your handler's logic, not its delivery, you're now debugging business rules. Absent? Ingestion dropped it. Stuck in processing? Your handler started and died mid flight, and you may be looking at a partial apply. You look here third because it's the only place that distinguishes "we handled it" from "we handled it correctly," and it's the last stage before the bug is provably in your own code.

The why of this order: you move from the ledger you trust most (provider) through the channel between them (event log) to the ledger under suspicion (your DB), so you never waste time debugging your handler for an event that never arrived, and you never blame the network for a bug that's actually in your logic.

Localizing the fault.

Billing search spaces are large, thousands of customers, months of events, so cut them in half deliberately rather than reading records one at a time.
Bisect by the two truths line. The very first cut: is the provider right and your DB wrong, or the reverse? The dashboard read settles it. This single split routes you to entirely different halves of the system, a provider right/DB wrong bug lives in your sync and handler code; a DB right/provider wrong bug (rarer) usually means an outbound write failed or double fired.
Bisect by time against a deploy. Pull the drift report and sort the affected customers by when they diverged. If the drift all starts at a sharp timestamp, line it up against your deploy history, a wall of drift beginning at 14:32 names the release that shipped the broken handler. Drift that's evenly smeared across weeks is a different animal: a slow leak, not a regression, usually a race or an edge case that only some customers hit.
Bisect by event type. Group the failing customers by what happened to them. If every broken account changed plans, or every broken account is metered, or every broken account hit a trial end, you've named the code path without reading any code, the bug lives in the handler for that one transition, not in billing generally.
Bisect by field. Reconciliation compares field by field; read which field drifted. All the disagreements in status? Your status sync handler. All in entitlement/quota fields? Your entitlement derivation (L05). The drifting field points almost surgically at the code that owns it.
Replay to bisect handler vs data. Take one failing customer's real events and replay them against your current handler (via the provider's redelivery or the CLI). If the replay now produces correct state, the bug was already fixed or was transient, you're looking at old damage, and the job is a backfill. If the replay reproduces the wrong result, the bug is live in your handler and you've got a deterministic repro.

The hard bugs.

The duplicate that only doubles sometimes (the idempotency heisenbug). A customer is occasionally double charged or double granted, but you can't reproduce it, most events process once, cleanly. This is at least once delivery meeting a handler with a check then act race: two deliveries of the same event arrive close enough together that both read "not yet processed" before either writes "processed," and both do the work. It vanishes under a debugger because slowing anything down serializes the two. How a staff engineer corners it: stop trying to reproduce timing and make duplication impossible instead, put a unique constraint on the provider's event id so the second insert fails at the database, converting the race into a no op. Then confirm by firing the same event twice back to back with the CLI and watching the second be rejected. You don't win this by catching it in the act; you win it by removing the state where it can happen.

The stale stomp (out of order application). A subscription's local status flips to something correct, then mysteriously flips back to something wrong seconds later, with no user action. What happened: a newer event processed first, then an older retried event arrived and a naive handler applied it on top, overwriting good state with stale. It looks like a phantom write because nothing in your recent actions caused the regression. How a staff engineer corners it: look at the webhook events table ordered by received at and compare against the events' own generated at timestamps, you'll see a later received event that's actually older. The fix is to make the handler refuse to apply an event older than what it has already applied for that object (compare the event timestamp or a monotonic field), so retries of stale events become no ops instead of stomps.

The prod only signature failure. Everything worked in development and staging; in production the endpoint silently rejects real webhooks and state stops updating. The cause is almost always signature verification against the wrong secret, a rotated signing secret, a secret from the wrong environment, or verification run against re serialized JSON instead of the raw request bytes (re serializing changes the bytes and breaks the HMAC). It's prod only because dev testing often used dashboard sent payloads or a permissive path. How a staff engineer corners it: check the provider's event log for a wall of failed deliveries with a consistent non 2xx, then confirm your endpoint is verifying against the raw body and the current secret. The tell is that the provider says "delivered and rejected" while your events table is empty, the events are arriving and being turned away at the door.

The reconciliation that heals the wrong way. Drift appears, the reconciliation job runs, and instead of fixing it the job spreads it, now more customers are wrong, or the same customers are wrong in a new way. This happens when the job trusts the wrong ledger for a field: it "heals" access truth from a stale local read, or overwrites correct local entitlements from a provider field that isn't actually authoritative for that concept. It's a nightmare because your safety net became the attacker. How a staff engineer corners it: run reconciliation dry run only and read the proposed corrections before authorizing any write, the proposed heals reveal the job's assumption about which side wins per field, and a proposal that would overwrite known good state exposes the inverted authority immediately. Never let a reconciliation job write in an incident until you've read what it wants to do.

The clock and anchor edge case. A renewal charges on an unexpected date, or a proration credit is off, or a metered period seems to double count around a boundary. The root is time: billing anchors, period boundaries, month length differences (a monthly anchor on the 31st, DST shifts, a usage event whose timestamp straddles a period cutoff). It's a classic because the math is right and the assumption about when is wrong. How a staff engineer corners it: pin down the exact anchor and period boundaries for the affected subscription from the provider, then check whether the surprising event's timestamp falls where you assumed relative to those boundaries. For metering, verify the aggregation window and high water mark, an event counted in two windows, or dropped past a closed period, is nearly always a boundary timestamp problem, not an arithmetic one (L09).

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves hours.
"The provider double charged us." Two charges on a customer usually is not a provider bug and not a code bug, it's a proration charge plus a renewal that legitimately landed the same day, or a genuine retry after a decline. Check whether the charges share an idempotency key (real duplicate) or represent distinct intended actions (working as designed) before you touch any code.
"Our webhook handler is broken." When state is wrong, the reflex is to debug the handler, but if the provider's event log shows failed delivery, the handler never ran. You'd be debugging code that was never the problem. Confirm delivery before you open the handler.
"The customer's card is fine, so this isn't a payment issue." A valid card can still fail a charge, an SCA/3 D Secure challenge the customer never completed, a fraud block, a temporary bank hold. "Card is fine" is not "charge succeeded." Read the actual decline reason on the invoice, not the card's validity.
"Reconciliation shows zero drift, so we're fine." Zero drift means the endpoints agree now. It says nothing about a customer who was locked out for six hours this morning and is correct again, and nothing about drift in a field the job doesn't compare. A clean drift report is necessary, not sufficient.
"It works in test mode." Test mode success proves your logic shape, not your production reality, different keys, different data, dashboard sent payloads that mask a missing signature check, no real decline behavior. A bug that only appears live is often a test/live boundary bug, not the logic you keep re reading.
"The number is wrong, so the math is wrong." In metering especially, a wrong total almost never means broken arithmetic, it means an event was counted twice or not at all, or landed in the wrong window. Chase the count and the window, not the sum.

When to stop debugging.

Billing bugs are money bugs, and money bugs have a property most software bugs don't: every minute you spend root causing is a minute the wrong thing keeps happening to real customers' money or access. A staff engineer knows when to stop understanding and start stabilizing.

Mitigate first when the bug is actively compounding. If customers are being double charged right now, or a broken handler is drifting more accounts every minute, stop root causing and stem the flow: disable the offending path, pause the job, roll back the deploy that lined up with the drift's start timestamp. A rollback that stops new damage is worth more than a diagnosis that arrives after another hundred customers are affected. You can understand why at leisure once the bleeding stops; you cannot un charge the customers who got hit while you were reading logs.

Roll back, don't fix forward, when a deploy is the obvious trigger. If the drift report shows a sharp onset lining up with a release, revert the release. Do not try to patch forward under incident pressure, a forward fix is unverified and might deepen the drift, and you already have a known good state one revert away. The bisect by time against deploy move exists precisely so you can make this call fast.

Preserve evidence while you stabilize. The discipline that separates staff level mitigation from panic: stabilize without destroying the crime scene. Before you roll back or run a heal, snapshot the drift report and the affected customer list so you know the exact blast radius and can verify the fix healed all of it. Never run a reconciliation job in write mode as your first mitigation, run it dry, capture what it would do, and only then authorize healing, because a reconciliation that heals the wrong way turns your safety net into a second incident. Keep the raw webhook events rows for the affected accounts; they're your black box recorder and the only way to later prove what actually happened versus what you assumed.

The stabilized state is a correct one, not a convenient one. Mitigation means putting customers back on the right side of the two truths line, a paying customer regains access, a churned one loses it, even if the elegant root cause fix comes tomorrow. Reconcile the known affected accounts back to money truth, confirm zero drift on that set, communicate to anyone financially impacted, and then go find out why. The order is: stop the harm, heal the harmed, preserve the evidence, understand the cause. Understanding first is a luxury that billing incidents rarely afford.

See also.
Tools, the instrument panel, the dashboard, event log, events table, and reconciliation job this playbook drives.
Concepts, the route up, the ten rung model of money truth, access truth, sync channel, and safety net.
L07, Webhooks and Idempotency, L08, Dunning and Failed Payments, and L10, Reconciliation and Billing Architecture, the rungs where most of these bugs live.
Webhooks, the general event delivery discipline behind the sync channel.
Feature Flags & Entitlements, the access truth side of the two truths drift.
Payments, Marketplaces & Payouts, the money movement layer these subscriptions sit on.


Part 16. Tools.

Billing & Subscriptions: Tools.
The staff engineer's instrument panel, the handful of places you actually look when money and access disagree, and what each one is honest about.

Billing has an unusual property for a software domain: the most authoritative tool is not yours. The provider's dashboard holds the money truth (L02, The Provider Boundary); your database holds the access truth (L05, Entitlements); the webhook log is the channel between them (L07, Webhooks and Idempotency); and a reconciliation job is the safety net for when that channel drops a message (L10, Reconciliation and Billing Architecture). Every tool below is really an answer to one question: when the two ledgers disagree, which one is right, and how did they get out of sync?

The provider names here are given Stripe shaped, because that's the object model the guide teaches. The concepts port to any provider, the dashboard, the event log, the CLI, and the API are universal furniture. Where an exact command or menu path would matter, this doc describes the capability in prose rather than inventing syntax; verify the literal name in your provider's own docs.

The toolbox at a glance.

Core tools, deeply.

The provider dashboard.

What it is. The provider's own web UI over the money truth, customers, subscriptions, invoices, charges, payment methods, and the event stream, all as the provider sees them. This is the definitional source for anything money shaped: if the dashboard says the subscription is past due, it is past due, full stop, regardless of what your database believes.

How a staff engineer actually uses it. Not as a browsing tool, as an arbiter. The junior move is to start in your own database when a ticket comes in. The staff move is to open the customer in the dashboard first and read the money truth cold, before you've formed a theory, because your database is the thing under suspicion. You're establishing ground truth so that every later step is measured against it. You also live in the invoice view, not just the subscription view, because the invoice lifecycle (draft becomes open becomes paid becomes void/uncollectible, per L04, The Subscription Lifecycle) is where most "why were they charged that?" questions actually resolve, the subscription tells you the intent, the invoice tells you what really happened.

One power move. When a customer swears they were double charged, pull up the two charges and check whether they share an idempotency key or a common originating request. Two charges from one intended action means a retry that wasn't deduped; two charges from two intended actions (say, a proration plus a renewal that landed the same day) means the system worked and the customer is confused. The dashboard shows you which, in seconds, and it changes your entire response.

Its blind spot. The dashboard cannot tell you what your system did with any of this. It knows the money truth flawlessly and knows nothing about entitlements, feature access, or which door your app opened. A customer can be perfectly active in the dashboard and still locked out of your product, the dashboard will never surface that, because the drift lives entirely on your side of the boundary.

The provider event log.

What it is. The provider's record of every event it generated and every attempt it made to deliver that event to your endpoint, including delivery status, response codes, and retries. This is the ground truth for the sync channel.

How a staff engineer actually uses it. As the tiebreaker in the classic "our state is wrong" investigation. There are only three possibilities when local state lags reality: the event never fired, the event fired but delivery failed, or the event was delivered and your handler mishandled it. The event log collapses the first two into a definite answer. You filter to the customer, find the event you expected (e.g. customer.subscription.updated), and read its delivery attempts. Green delivery with a 2xx means the problem is downstream in your handler, stop looking at the network. Repeated failed deliveries mean the provider tried and your endpoint rejected it, and now you're debugging your ingestion, not your business logic. This single check routes the entire rest of the investigation.

One power move. When you've shipped a handler fix, use the event log's redelivery capability to replay the exact failed events against your now corrected endpoint, rather than hand crafting a synthetic event. You're healing the real backlog with the real payloads, which means you also verify the fix against production shaped data instead of your imagination of it.

Its blind spot. The event log stops at your front door. It tells you the provider delivered the event and you returned 200, it has no idea whether your handler committed the write, threw after acking, or enqueued a job that later died. A 200 in the event log is "we received it," not "we correctly applied it." That gap is exactly why you need your own events table.

Your webhook events table.

What it is. The table where your receiver durably records every inbound event before doing the work, the inbound half of the idempotency story from L07. Ideally it stores the raw event, the provider's event id, a received at timestamp, and a processed/processing status.

How a staff engineer actually uses it. This is the instrument that closes the loop the provider's event log can't. You join the provider's "we delivered event X" against your "we recorded and processed event X," and the mismatches are your bugs. An event the provider delivered that never appears in your table means signature verification rejected it or your endpoint 500'd before persisting, an ingestion failure. An event present but stuck in processing means your handler started and died mid flight, which is where partial apply corruption hides. The staff instinct is that this table is your black box recorder: the incident is not the time to wish you had it, which is why building it is setup that pays rent (below).

One power move. Add the provider's event id as a unique constraint and let the duplicate insert fail loudly. That one constraint turns "did we already process this?" from a race prone read then write into a database enforced fact, and it converts at least once delivery from a hazard into a no op, the second delivery simply can't create a second effect.

Its blind spot. It records that you received and marked processed, it does not prove the downstream effect was correct. If your handler marks an event processed and then computes the wrong entitlement, this table shows a clean green row over a silent corruption. It answers "did we handle it," never "did we handle it right."

The provider CLI (event forwarding and triggering).

What it is. The provider's command line companion, whose two load bearing capabilities for this domain are forwarding live events to your local endpoint and triggering test events of a chosen type. It lets you exercise your webhook handler without deploying and without waiting for a real customer to do the thing.

How a staff engineer actually uses it. To make asynchronous, provider originated events reproducible on demand. The whole pain of billing bugs is that you can't easily make a card decline or a renewal fire, they happen on the provider's schedule. The CLI lets you conjure a specific event shape at your local handler and step through it. The staff usage is less "run the happy path" and more "fire the same event twice in a row and confirm the second is a no op," or "fire an out of order pair and confirm the older one doesn't stomp the newer", you're using it to test the idempotency and ordering properties, which are the properties that actually break in production.

One power move. Keep a small script of triggered events that reproduces your last three real billing incidents, and run it in CI. You're turning past outages into regression tests against the exact class of failure that hurt you, using real event shapes rather than mocks that drift from the provider's actual payload.

Its blind spot. Triggered test events are representative, not identical to your live traffic, they carry synthetic ids and sometimes simplified object graphs. They prove your handler's logic is shaped right; they do not prove it survives the messiness of real production events, unusual object states, or the specific customer whose data is weird. Use them to build confidence, then verify against replayed real events.

The reconciliation job and its drift report.

What it is. A scheduled process that walks accounts, compares provider state against local state field by field, and reports (or heals) the disagreements, the capstone tool of L10. Its output, the drift report, is a list of customers where the two ledgers disagree and on which field.

How a staff engineer actually uses it. Two ways, and both matter. In steady state, as a smoke detector, a nonzero and growing drift count means your sync channel is silently failing before any customer has complained. During an incident, as a blast radius sizer, the first question after "something's wrong with billing" is "how many customers, and which," and the drift report answers it directly instead of leaving you to guess. The staff move is to treat the drift count as a first class monitored metric with an alert, not a report someone remembers to run. A healthy billing system's drift trends toward zero and self heals; a rising line is the earliest possible signal that webhooks are being dropped.

One power move. Make reconciliation dry run by default and log every proposed correction before it's authorized to write. When drift appears, you read the proposed heals first, they tell you the shape of the bug (all in one field? all customers who changed plans yesterday?) far faster than reading raw records, and you avoid a reconciliation job that "heals" in the wrong direction and amplifies the damage.

Its blind spot. Reconciliation finds state drift, it compares snapshots. It is largely blind to history and ordering problems: a customer who was briefly locked out for six hours and is now correct shows up as zero drift, because the endpoints agree even though the middle was broken. It also can only compare fields you thought to compare; drift in a dimension your job doesn't check is invisible to it.

Your billing audit log / ledger.

What it is. Your own append only record of the money adjacent actions your system took, grants, revocations, refunds issued, credits applied, plan changes, with actor, timestamp, and reason. The provider owns the money truth, but this is your narrative of what you did in response to it.

How a staff engineer actually uses it. As the timeline you control when a dispute becomes adversarial. "I was charged twice and you won't refund me" is a conversation you win or lose on evidence, and the provider's log plus your ledger together reconstruct the full story: what the provider did, what event it sent, and what your system decided in response. The staff move is treating anything that touches money as an event worth recording with its reason, because six months later "why does this account have a credit?" is unanswerable without it, and refunds and credits are exactly the operations that manufacture the discrepancies reconciliation later trips over.

One power move. Record the reason and originating event id on every entitlement change, not just the change. When you're chasing a "why did this customer lose access?" bug, a ledger that says "revoked, triggered by invoice.payment failed event evt." collapses a multi hour investigation into one line, it links the access truth change directly back to the money truth event that caused it.

Its blind spot. It only knows what your system chose to write. Anything a human did directly in the provider dashboard (an ops person issuing a manual refund, say) bypasses your ledger entirely and appears only on the provider side, a permanent gap between the two records that reconciliation, not the ledger, has to catch.

Choosing under pressure.

"A paying customer says they're locked out." Dashboard first, confirm the money truth actually says active (if it says past due, this is a dunning question, go to L08, not a bug). If the provider says active but your app locked them out, the drift is on your side: check your entitlements state, then walk backward through your webhook events table for the event that should have granted access and either never arrived or mis applied. You're tracing money truth becomes sync channel becomes access truth in that order because that's the direction causality flows.

"A customer was double charged." Dashboard first, pull both charges and check whether they share an idempotency key or originating request. Same key means a retry slipped past your outbound idempotency; distinct intended actions means the charges are legitimate and you're explaining, not fixing. The idempotency/processed events table confirms which, and tells you whether the duplication was inbound (you processed one event twice) or outbound (you sent one request twice).

"Local subscription state is wrong for a batch of customers." Provider event log first, for one representative customer, did the events fire and deliver? Failed deliveries point at ingestion; clean 2xx deliveries point at your handler. Then the reconciliation drift report to size the batch and see whether the wrong field is the same across all of them, which almost always names the single broken code path.

"Metered usage looks over or under billed." Your event store first, not the provider, usage billing is a counting problem (L09), and the question is whether you counted right before you ever reported. Check for duplicate usage events (dedupe failure = over count) or events that fell outside the aggregation window / past the high water mark (= under count), then compare your aggregated total against what the provider recorded. The bug is nearly always in your aggregation, not the provider's arithmetic.

Setup that pays rent.

The staff conviction here is blunt: the incident is not the time to add logging. Billing incidents are quiet, no crash, no error spike, just money and access drifting apart while customers slowly notice. By the time you're looking, the diagnostic evidence had to already exist. Configure these before you need them:
A durable webhook events table with a unique constraint on the provider's event id. This is the single highest leverage thing you can build. It gives you inbound idempotency for free (duplicate insert fails harmlessly) and becomes your black box recorder for every investigation. Add a received at and a processed status so you can find events that arrived but died mid handling.
Signature verification wired in from day one, failing closed. It's the one webhook mistake that looks fine in development and becomes a security hole in production, because dashboard sent test payloads work without it. Turn it on before the endpoint is ever public, and log rejected events rather than silently dropping them, so a signing secret rotation gone wrong is visible instead of mysterious.
A reconciliation job running on a schedule, with its drift count exported as a monitored metric and alerted. Drift trending up is the earliest possible warning that your sync channel is failing, often days before a customer complains. Running it only "when you suspect a problem" means you find out from a support ticket instead of a graph. Start it in dry run so its first job is to report drift, and only later authorize it to heal.
An outbound idempotency key on every write request to the provider. Attach a stable key to subscription creates, charges, and refunds so that a retried request, from a timeout where you genuinely don't know if the first attempt landed, returns the original result instead of creating a duplicate. This is cheap to add up front and nearly impossible to retrofit cleanly after the duplicate objects already exist.
A billing audit log that records reason and originating event id on every money adjacent action. The refund you issue today is the dispute you defend in six months. Capturing why and from which event at the moment of the action is trivial; reconstructing it afterward from raw state is often impossible.
A saved set of triggered test events in CI that reproduces your worst past incidents. Every billing outage you survive should leave behind a regression test built from the real event shape that caused it. This is how a team stops re learning the same idempotency and ordering lessons.

See also.
Concepts, the route up, the ten rung ladder these tools serve.
Debugging at staff level, the playbook that puts these instruments to work.
L07, Webhooks and Idempotency and L10, Reconciliation and Billing Architecture, the two rungs most of this panel exists to support.
Webhooks, the general discipline behind the billing specific handlers here.
Payments, Marketplaces & Payouts, the money movement layer underneath subscriptions.
Feature Flags & Entitlements, the access truth side of the two truths model.


Part 17. Dictionary.

Billing & Subscriptions, Dictionary.

3 D Secure, A card network authentication protocol (e.g. Visa's "Verified by Visa") that redirects the customer to their bank to confirm a payment, usually via a one time code or app approval. It's the mechanism issuers use to satisfy SCA requirements and shift fraud liability away from the merchant.

active, Subscription state meaning the customer is currently paid up and entitled to the plan's features. The "happy path" state most billing logic optimizes for.

aggregation window, The time bucket (e.g. hourly, daily, monthly) over which raw usage events are summed before being turned into a billable quantity. Choosing the window size is a tradeoff between billing accuracy and processing cost.

API key, A secret credential used to authenticate server to server calls to the billing provider's API. Typically comes in a test mode and live mode pair, and must never be exposed client side.

arrears billing, Billing for usage after it happens (bill at the end of the period for what was consumed during it), as opposed to billing in advance. Standard for usage based and metered pricing since the quantity isn't known until the period closes.

at least once delivery, The delivery guarantee most webhook systems offer: an event may be delivered more than once (due to retries after timeouts or non 2xx responses), but never zero times if the provider's own send succeeded. This is why idempotent handlers are mandatory, not optional.

billing anchor, The reference date used to calculate when a subscription's periods start and renew (e.g. "the 15th of each month"). It can differ from the subscription's creation date, especially after plan changes or trials.

billing cycle, One iteration of a subscription's billing interval, the span from one invoice/charge to the next.

billing interval, The cadence at which a subscription recurs and is invoiced (e.g. monthly, annually, weekly).

charge, A specific attempt to move money (capture funds from a payment method). An invoice is settled by one or more charges; a charge can succeed, fail, or be disputed.

coupon, A provider side object defining a discount (percent off or amount off, one time or repeating) that can be applied to a subscription or invoice.

credit note, A record that reduces the amount a customer owes or is owed, issued against an invoice, used for corrections, partial refunds, or goodwill credits without literally reversing the original charge.

currency, The ISO currency code (e.g. USD, EUR) a price, invoice, or charge is denominated in. Subscriptions are generally locked to a single currency; multi currency support typically means separate price objects per currency, not on the fly conversion.

customer, The provider side record representing a person or account being billed, holds payment methods, subscriptions, invoices, and billing metadata. Almost always needs to be linked to a row in your own database via an external ID, since the provider's customer ID is not your primary key.

decline code, A machine readable reason a charge attempt failed at the card network or issuer (e.g. insufficient funds, expired card, do not honor). Distinguishing decline codes matters because some are retryable (temporary) and some aren't (permanent, retrying just annoys the customer and burns retry budget).

discount, The applied effect of a coupon (or promotion) on an invoice or subscription, the actual amount subtracted, as opposed to the coupon definition itself.

downgrade, A plan change that reduces price or entitlements. Often deliberately scheduled for the end of the current period rather than applied immediately, to avoid mid cycle refund complexity and because taking away access instantly is a worse UX than adding it instantly.

draft invoice, An invoice that has been created but not yet finalized, line items can still be added or edited. Nothing is owed yet; it's a staging state.

drift detection, The practice of periodically comparing your database's view of a subscription/entitlement against the provider's actual state to catch cases where the two have silently diverged (a missed webhook, a manual dashboard edit, a bug).

dunning, The automated process of retrying failed payments and communicating with the customer (emails, in app banners) to recover a subscription before it lapses into cancellation.

entitlements, The set of features, limits, or access rights a customer actually has, derived from their current plan and subscription state. Entitlements are a projection your app computes and caches, they are not the plan or subscription object itself.

event driven, An architecture style where the billing provider notifies your system of state changes (payment succeeded, subscription canceled) via asynchronous events rather than you polling for state. Webhooks are the delivery mechanism.

feature flag, A boolean or graded switch in your app that gates a feature. Entitlement checks are often implemented as feature flags derived from plan/subscription state, but feature flags are a more general mechanism (also used for rollout/experimentation) than billing alone.

flat pricing, A pricing model with a single fixed price per billing interval regardless of usage or seat count. Simplest model to reason about and reconcile.

grace period, A window after a payment fails during which the customer keeps access (or reduced access) while dunning retries run, before the subscription is actually canceled or downgraded.

graduated tier, A tiered pricing structure where usage is priced progressively: the first N units are billed at one rate, the next N at another rate, and so on, similar to income tax brackets. Contrast with volume tier, where the entire quantity is billed at the rate of the tier it lands in.

high water mark, For usage that can fluctuate up and down within a period (e.g. active seats added and removed), billing based on the peak value observed during the period rather than the value at any single point in time or a sum of events.

hybrid pricing, A pricing model that combines a fixed base charge (flat or per seat) with a variable usage based component on top, e.g. a base platform fee plus metered overage.

idempotency key, A unique value the caller attaches to a request (e.g. "create this charge") so that if the request is retried, by the client, a proxy, or a flaky network, the provider recognizes the duplicate and returns the original result instead of performing the action twice.

idempotent handler, A webhook or API handler written so that processing the same event/request multiple times produces the same end state as processing it once. Required because of at least once delivery.

immutable price, The convention that a price object, once created and used, is never edited in place, changing an amount means creating a new price object and pointing new subscriptions at it. This keeps historical invoices and existing subscriptions stable and auditable.

incomplete, Subscription state meaning the subscription was created but its first payment hasn't succeeded yet (e.g. requires additional authentication like 3 D Secure). Not yet entitled to plan features.

invoice, A billing document listing line items, totals, and tax owed for a period, the thing that actually gets paid. A subscription generates invoices on each billing cycle.

invoice lifecycle, The sequence of states an invoice moves through: draft becomes open (finalized, awaiting payment) becomes paid, or open becomes void / uncollectible if payment isn't collected.

ledger, An append only record of every financial event (charges, refunds, credits, adjustments) for a customer or account, used as the authoritative history for accounting and reconciliation, distinct from the current state view (e.g. "balance") which is derived from it.

metered billing, A usage based pricing implementation where the customer or your system reports discrete usage events (API calls, minutes, GB) to the provider, which aggregates them and bills accordingly at period end.

one time charge, A single, non recurring payment, as opposed to a subscription. Used for setup fees, one off purchases, or add ons that aren't part of the recurring plan.

out of order delivery, The webhook reality that events are not guaranteed to arrive in the order they occurred (a "payment failed" event can arrive after a later "payment succeeded" event). Handlers must use event timestamps or object state, not arrival order, to decide what's current.

past due, Subscription state meaning a renewal payment failed but the subscription hasn't been canceled yet, usually while dunning retries are in progress.

paused, Subscription state meaning billing is temporarily suspended without canceling the subscription outright, no invoices are generated, and it can be resumed later.

payment intent, A provider object that tracks a single payment attempt through its full lifecycle (created, requires authentication, processing, succeeded, failed), including any steps like 3 D Secure needed to complete it. Introduced by modern providers to handle SCA properly.

payment method, A stored, tokenized representation of how a customer pays (a card, bank account, wallet). Tokenized so your systems never touch or store the raw card number, which is the whole point of staying out of PCI scope.

PCI scope, The set of systems that fall under PCI DSS compliance requirements because they touch, store, or transmit raw cardholder data. Using a provider's hosted fields/tokenization keeps your own servers out of scope, the moment raw card numbers pass through your backend, you're in scope.

per seat pricing, A pricing model where the price scales with the number of users/seats provisioned, typically billed as quantity no unit price per interval.

plan, The commonly used umbrella term for "what a customer is subscribed to", in practice this maps to a product + price combination in most providers; "plan" often survives as a legacy/customer facing term even after the provider's API has split it into separate product and price objects.

price object, The provider side record defining how much a product costs: amount, currency, billing interval, and pricing model (flat, per unit, tiered). A product can have multiple price objects (e.g. monthly vs. annual).

processed events table, A table in your own database that records the IDs of webhook events already handled, checked before processing a new event, the standard mechanism for making webhook handling idempotent in practice.

product, The provider side record representing what's being sold at a conceptual level (e.g. "Pro Plan"), separate from its price(s). One product can have several prices attached (monthly, annual, different currencies).

proration, Calculating a partial charge or credit when a subscription changes mid cycle (upgrade, downgrade, quantity change) so the customer is billed only for the portion of the period at each price, rather than the full old or new amount.

provider boundary, The dividing line between what the payment provider (e.g. a Stripe shaped API) owns and manages, cards, compliance, charge execution, and what your own system owns, user identity, entitlements, product logic. Almost every billing bug traces back to confusion about which side of this boundary a piece of state actually lives on.

quota, A numeric usage limit tied to a plan (e.g. "10,000 API calls/month"), enforced by your app and typically reset each billing period.

recurring revenue, Revenue that repeats on a predictable cadence because it comes from active subscriptions, as opposed to one time charges, the basis for metrics like MRR/ARR.

reconciliation, The ongoing process of comparing your database's billing/entitlement state against the provider's actual records and fixing discrepancies, necessary because webhooks can be missed, delayed, or mishandled, so the two stores can drift apart even with correct code.

refund, Returning some or all of a previously captured charge to the customer's payment method. Distinct from a credit note, which adjusts what's owed without necessarily reversing an actual charge.

renewal, The automatic creation of a new invoice/charge at the start of a new billing cycle for an active subscription.

retry schedule, The sequence of timed attempts a dunning system makes to retry a failed payment (e.g. day 1, day 3, day 7) before giving up and canceling the subscription.

scheduled change, A plan or quantity change queued to take effect at a future point (typically the start of the next billing period) rather than immediately, the usual pattern for downgrades.

SCA (Strong Customer Authentication), A regulatory requirement (notably under EU PSD2) that online payments include multi factor authentication of the customer, typically satisfied via 3 D Secure. Affects how payment intents must be built for European customers.

signature verification, Validating that an incoming webhook request actually came from the provider (and wasn't forged or tampered with) by checking a cryptographic signature the provider includes in the request headers against a shared secret.

source of truth, The system whose state is authoritative when your database and the provider's records disagree. For billing, the provider is generally the source of truth for payment/subscription state; your database is the source of truth for everything else about the customer, mixing this up is a common design mistake.

subscription, The provider side object representing a customer's ongoing commitment to a price, which drives recurring invoice generation on a billing interval until canceled.

subscription state, The current lifecycle status of a subscription (e.g. trialing, active, past due, incomplete, paused, canceled) that determines what invoicing and entitlement behavior applies.

tax, Amount owed to a government on a sale, calculated based on jurisdiction, product type, and customer location/status, added to invoices, often via a dedicated tax calculation service since correct tax logic is jurisdiction heavy and easy to get wrong.

test mode, An isolated environment in the billing provider where API keys, customers, and charges are fake, no real money moves, used for development and testing without a separate account.

tiered pricing, A pricing model where the unit price depends on the quantity consumed, split into ranges ("tiers"), implemented as either graduated or volume tiers.

trial period, A defined span at the start of a subscription during which the customer has access without being charged, after which billing begins automatically unless canceled.

trialing, Subscription state meaning the customer is inside their trial period, entitled to plan features but not yet billed.

two truths drift, The general failure mode where your database's record of a subscription/entitlement and the provider's actual record disagree, usually due to a missed or mishandled webhook, the root problem reconciliation and drift detection exist to catch.

uncollectible, Invoice state meaning payment was pursued through the full dunning/retry process and failed, the invoice is written off rather than left open indefinitely.

upgrade, A plan change that increases price or entitlements, typically applied immediately (often with proration) since giving the customer more access right away is low risk.

usage based pricing, A pricing model where the amount billed is a function of measured consumption (API calls, GB transferred, minutes used) rather than a fixed fee.

usage event, A single reported record of consumption (e.g. "1 API call at 14:03:02") sent to the provider or your own metering system, which gets aggregated into a billable quantity.

VAT (Value Added Tax), A consumption tax used in the EU and many other countries, collected at each stage of a supply chain and ultimately borne by the end customer, relevant to billing because rates vary by country and product category, and B2B vs. B2C treatment differs (e.g. reverse charge for validated business customers).

void invoice, An invoice that is canceled before being paid, no money changes hands and it's excluded from revenue, distinct from a refund which reverses a completed payment.

volume tier, A tiered pricing structure where the entire quantity is billed at the single unit rate of whichever tier the total quantity falls into (unlike graduated tiers, where only the portion within each tier is billed at that tier's rate).

webhook, An HTTP callback the billing provider sends to your server when an event happens (payment succeeded, subscription updated), the primary mechanism for keeping your system in sync with provider side state changes.

cancel at period end, A cancellation mode where the subscription is marked to end at the close of the current billing cycle rather than immediately, the customer keeps access (and isn't refunded) for the period already paid for.

canceled, Subscription state meaning the subscription has ended and the customer is no longer entitled to plan features (barring any grace period already granted).

involuntary churn, Subscription loss caused by payment failure (expired card, insufficient funds) rather than the customer choosing to leave, the type dunning is specifically built to reduce.

voluntary churn, Subscription loss caused by the customer actively choosing to cancel, as opposed to a failed payment.

open invoice, Invoice state meaning it has been finalized (line items locked) and is awaiting payment, the customer now actually owes this amount.

live mode, The production environment in the billing provider where API keys, customers, and charges are real and money actually moves.
