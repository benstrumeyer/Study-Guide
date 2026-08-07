# Billing & Subscriptions — The High-Level Lesson

> This is a standalone mini-course, not a table of contents. Read it top to bottom and you have the whole ladder — the vocabulary, the mechanisms, and the one rule that resolves most billing arguments: **the provider owns money-truth, your database owns access-truth, webhooks are the channel that syncs them, and reconciliation is the safety net for when that channel fails.** Idempotency and webhook handling are load-bearing — they hold up everything built above them. No fee, rate, or retry schedule in this document is a real number; those live in your provider's dashboard and your accountant's spreadsheet, never in a study guide. Ten parts, one per rung, each self-contained enough to answer out loud.

---

## Part 1 — Access Grantor: Recurring vs One-Time

**The Handle:** *A sale is a moment; a subscription is a relationship — you're not shipping a box, you're keeping a door unlocked.*

### The mechanism

Start with the mental model, because almost every billing bug traces back to someone quietly reverting to the wrong one. A one-time purchase is a single event: money moves, a thing is delivered, the transaction is closed. Nothing about your system needs to remember that it happened next Tuesday. A subscription is the opposite of closed — it's an ongoing promise that a specific account gets to keep doing something, for as long as a specific condition (usually "they keep paying") stays true. The code you write for a one-time purchase is fire-and-forget. The code you write for a subscription has to live for years, survive your own deploys, and keep making decisions — charge them again, check if they're still allowed in, notice if the money stopped arriving — without a human clicking "buy" each time.

That shift changes what your system is *for*. With a one-time purchase, the interesting question is "did this transaction succeed?" With a subscription, there are three separate ongoing questions running at all times, and keeping them separate in your head is the single highest-leverage habit in this whole guide:

1. **Who is allowed in right now?** — this is an access question, answered by looking at current entitlements.
2. **What are we charging them, and on what schedule?** — this is a pricing/plan question, answered by looking at what price object they're attached to.
3. **Did the money actually arrive?** — this is a settlement question, answered by looking at invoice and payment state, not by assuming.

Notice these are three different questions with three different answers that can, and regularly do, diverge. A customer can be "allowed in" (you haven't revoked access yet) while their last payment failed. A customer can be on the "Pro" plan by label while their actual charged amount reflects a coupon or a grandfathered price. Keeping these three questions distinct is what separates a billing system that degrades gracefully from one that produces mystery bugs nobody can reproduce.

The vocabulary that follows falls directly out of this shift. A **customer** is the billing identity — not a card, not a subscription, just "who." A **plan** (sometimes split into product + price) is "what they're buying and on what terms." A **subscription** is the live binding of a customer to a plan on a recurring cadence — the object that says "keep this going." An **invoice** is a bill generated against that subscription, usually automatically, once per cycle. A **payment** or **charge** is the actual attempted movement of money against an invoice. Every later rung in this guide is really just adding detail to one of these five nouns.

### Worked example

Picture a note-taking app with a $12/month "Pro" tier. A one-time-purchase mental model would treat "customer signs up for Pro" as: charge $12, done. But the actual system has to answer, indefinitely, into the future: is this account still Pro today (access)? What's their renewal amount and date (plan)? Did the charge on the 3rd of this month actually clear, or did their card expire (settlement)? A support ticket six weeks from now — "why did my access get cut off" — is really always a question about which of these three sub-systems disagrees with the customer's expectation. Naming which one is broken is 80% of the debugging work.

### Self-quiz

1. Why does a subscription require code that "lives for years" in a way a one-time purchase doesn't?
2. Name the three ongoing questions a billing system must keep answering, and give an example of a real account where the answers to two of them would disagree.
3. What's the difference between a "plan" and a "subscription" in the vocabulary this rung introduces?

---

## Part 2 — Boundary Keeper: The Provider Boundary

**The Handle:** *You don't hold the money or the card — you hold a pointer to them. The provider is the vault; your database is the index card that says which vault box is whose.*

### The mechanism

You are not going to build a payment processor, and you shouldn't try. Instead you build a careful, thin layer around one — and the entire industry has converged on roughly the same shape for that layer, so much so that "Stripe-shaped" is a reasonable generic term even when talking about any comparable provider. Learning that shape once means the vocabulary transfers everywhere.

The provider models a small, stable set of real-world entities:

- **Customer** — the billing identity. Not a card, not a subscription — just an account the provider can attach things to.
- **Payment Method** — a *tokenized* card or bank account. The provider hands you back an opaque token (something like `pm_1N...`) that is useless outside their system. You never see, store, or transmit the actual 16-digit card number.
- **Product / Price** — the split between "the thing being sold" (Product) and "one specific way of charging for it" (Price: an amount, currency, and interval). This split is why you can have monthly and annual variants of the same product without duplicating the product concept, and it's the seed of Part 3.
- **Subscription** — a Customer bound to one or more Prices on a recurring schedule.
- **Invoice** — a bill generated for a Customer, with line items and a status describing whether it's been paid.
- **Charge / Payment Intent** — the actual attempt to move money for an invoice, where declines, fraud checks, and authentication challenges happen.
- **Webhook Event** — an asynchronous notification the provider sends *to* you when any of the above changes. You find out about state changes this way; you do not poll for them.

The reason this model exists isn't abstract compliance theory, it's that money has two properties most software isn't designed for: it's *regulated* (PCI-DSS and similar frameworks govern anyone who touches raw card data) and it's *adversarial* (people will probe every gap in your reasoning about state, whether maliciously or just by being an edge case). Routing raw card data through a provider's own tokenizing fields — a hosted JavaScript widget, an SDK-provided form element — collapses both problems at once: cardholder data never transits or touches storage on infrastructure you control, which keeps you out of the strictest PCI-DSS audit tier, and every fact about whether money actually moved comes from a system whose entire job is getting that fact right.

This gives you the load-bearing rule of the rung: **the provider owns money-truth.** Your database is allowed — encouraged, even — to keep a local copy of billing state, because you query it constantly and hitting the provider's API on every page load would be absurd. But that copy is always a *cache*, never the origin. When your local record and the provider's actual state disagree, the provider wins, full stop, no exceptions for "our logs show something else." This single rule resolves an enormous number of support tickets before they even start, because it tells you exactly which system to trust when two sources of billing truth disagree.

The corollary that trips people up: a synchronous API response is a **snapshot**, not a **promise**. When your server calls "create subscription" and gets back `status: "active"`, that's true at that instant — but the invoice behind it can still fail to collect moments later, especially with authentication challenges (3-D Secure) or async payment methods in the mix. Treat that response as an optimistic UI hint ("looks like that worked, show a spinner turning into a checkmark") and treat the corresponding webhook — `invoice.paid`, specifically — as the actual authorization to grant durable access.

### Worked example

A checkout flow: the browser talks directly to the provider's hosted card field and gets back a payment method token — your server is never in that leg of the conversation. The browser hands your server only the token. Your server calls the provider's API to attach that token to a Customer and create a Subscription. The response comes back synchronously with `status: active`. A naive implementation flips the account to "paid" right there. The correct implementation shows an optimistic "processing → success" UI state, but the account only becomes durably Pro when the `invoice.paid` webhook lands — because between those two moments, the actual charge behind that subscription could still fail.

### Self-quiz

1. Why can your server never see a raw card number, even briefly, without taking on major compliance obligations?
2. Your local `subscriptions` table says a customer is `active`; the provider's dashboard says `past_due`. Which one is correct, and why is that the rule rather than an exception?
3. What's the difference between a Product and a Price, and why split them into two objects instead of one?

---

## Part 3 — Price Shaper: Pricing Models

**The Handle:** *The pricing page is marketing; the price objects are plumbing — your job is the faithful translation between them, and prices are written in ink, not pencil.*

### The mechanism

A pricing page is a sales artifact — three columns, a checkmark grid, maybe a "most popular" ribbon. A price object is an engineering artifact — an amount, a currency, an interval, and (sometimes) a metering rule. Your job is translating faithfully between them, and the translation isn't always 1:1: one pricing-page tier can require multiple price objects working together (a base fee plus a metered add-on), and one price object can back multiple pricing-page presentations (the same monthly Price shown with and without a promotional badge).

The five shapes you'll see, in increasing complexity:

- **Flat / fixed** — one price, one interval, no variables. "$49/month" and that's the whole story.
- **Per-seat (per-unit)** — a price multiplied by a quantity that the customer controls (usually "number of users"). The provider tracks quantity as a property of the subscription item, and multiplies at invoice time.
- **Usage / metered** — the bill is calculated from *reported consumption* — API calls, GB stored, messages sent — rather than a quantity you set. This is arrears billing by nature: you can't know August's usage-based charge until August is over. (Part 9 covers how you actually capture and report that usage.)
- **Tiered** — the per-unit rate changes based on volume, and there are two distinct sub-flavors that are easy to conflate: **graduated** tiering charges different rates for different slices of usage (like a tax bracket — the first 1,000 units at one rate, the next 9,000 at a lower rate), while **volume** tiering charges one rate for the *entire* quantity, determined by which bracket the total quantity falls into. These produce meaningfully different bills at the same usage level, and picking the wrong one when configuring a price object is a common, expensive mistake.
- **Hybrid** — a base flat or per-seat fee plus a usage-based component layered on top. Most B2B SaaS "platform fee + usage" pricing is this shape: a Team plan at $99/month base, plus metered overage above an included quota.

A design decision that surprises people the first time they hit it: **price objects are treated as immutable.** You don't edit a live Price's amount in place. If you need to change what "$49/month Pro" costs, you create a *new* Price object at the new amount and migrate subscriptions onto it — you don't mutate the old one. The reason is durability of history: existing subscriptions, invoices, and revenue reports reference specific Price ids, and if you silently changed the amount underneath an existing Price, every historical invoice referencing it would retroactively appear to describe a different amount than it actually charged. "Create new, migrate forward" preserves the truth of what happened in the past while still letting you evolve pricing going forward — a pattern worth recognizing because it recurs throughout financial systems generally (append, don't mutate).

### Worked example

A pricing page shows: Free ($0, capped features), Pro ($15/seat/month), and Team ($99/month base + $0.002 per API call above 100k/month included). Mapping this onto price objects: Free needs no Price object at all (or a $0 one, depending on how you want trial-adjacent bookkeeping to work). Pro maps to one per-seat Price with unit amount $15 and a quantity equal to seat count. Team is a hybrid subscription with *two* price objects attached to the same subscription: a flat recurring Price at $99, and a metered Price with a per-unit rate for usage, where the provider is configured to track and bill only the overage past the included quota (some providers model the "included quota" as a tier boundary on the metered price itself, others require you to net it out yourself before reporting — this detail is provider-specific, verify it against current docs rather than assuming).

### Self-quiz

1. What's the difference between graduated and volume tiering, and why can they produce different totals for the same quantity?
2. Why are price objects treated as immutable, and what pattern replaces "just edit the amount" when a price needs to change?
3. For a hybrid plan (base fee + usage), how many price objects typically attach to one subscription, and why?

---

## Part 4 — Lifecycle Tracker: The Subscription Lifecycle

**The Handle:** *A subscription is a state machine that bills itself — learn the states and the arrows, and most "weird billing bugs" become just an unexpected transition.*

### The mechanism

A subscription isn't a static row — it's a state machine, and most of the states you'll ever see map onto a small, stable set: **trialing** (in a free trial, no invoice collected yet), **active** (paid and current), **past_due** (a renewal charge failed but the subscription hasn't been given up on yet — this is the doorway into dunning, Part 8), **incomplete** (the very first invoice's payment hasn't succeeded yet, often because it requires an authentication step like 3-D Secure), **paused** (billing suspended without canceling, if your provider supports it), and **canceled** (done — no further charges, though access may or may not already be revoked, which is exactly the nuance below).

Two structural concepts sit underneath the states. The **billing cycle** is the length of the recurring period (monthly, annual). The **billing anchor** is the specific day-of-month (or day-of-year) renewals land on — "renews on the 3rd" is the anchor talking. The anchor usually gets set the moment a subscription is created and stays fixed even across plan changes, unless you deliberately reset it — which matters because customers notice when their renewal date unexpectedly shifts.

Each cycle, the subscription automatically generates an **invoice**, and the invoice itself has its own smaller lifecycle: **draft** (being assembled, line items can still change) → **open** (finalized, awaiting payment) → **paid** (money collected, this cycle is done) — or, on the failure branch, → **void** (canceled before payment was attempted, no obligation) or → **uncollectible** (payment was attempted and given up on, written off). Renewal is nothing more than "generate a new invoice automatically, on schedule, off the anchor date" — there's no separate renewal mechanism to reason about once you understand invoices generate themselves.

The transition that generates the most support tickets is cancellation, because there are two meaningfully different things "cancel" can mean, and conflating them is the single most common lifecycle bug:

- **Cancel immediately** — the subscription ends right now, access is revoked right now, and (depending on your refund policy — a business decision, not a technical one) the unused portion of the current period may or may not be refunded.
- **Cancel at period end** — the customer keeps access through the period they already paid for, and the subscription actually transitions to canceled only when that period's end arrives. This is usually what a "cancel" button in a self-serve SaaS product should do, because a customer who paid through the 31st reasonably expects access through the 31st.

Getting this distinction right matters because it's the first place lifecycle state and entitlement state (Part 5) have to be deliberately kept in sync — "canceled" doesn't automatically mean "access revoked" unless you built it that way.

### Worked example

A customer on a monthly plan, billing anchor the 3rd, clicks "cancel" on the 20th. If your product implements cancel-at-period-end (the common default), the subscription's status stays `active` but gets a `cancel_at_period_end: true` flag; on the 3rd of next month, no new invoice generates, and the status transitions to `canceled` — that transition is the exact moment entitlements should flip. If instead your product implements cancel-immediately, the subscription flips to `canceled` on the 20th itself, and the entitlement flip happens right then. A bug where a customer who clicked "cancel" on the 20th still has access on the 25th isn't necessarily wrong — it depends entirely on which of these two policies you built, and whether your support team and your code agree on which one it is.

### Self-quiz

1. What's the difference between the billing cycle and the billing anchor?
2. Walk through an invoice's lifecycle from draft to paid, and name the two failure-branch end states.
3. A customer cancels mid-period. Under a cancel-at-period-end policy, what specific event should trigger the entitlement revocation — and why is "the moment they clicked cancel" the wrong answer?

---

## Part 5 — Entitlement Deriver: Entitlements

**The Handle:** *The provider knows what they paid for; only you know what that unlocks — entitlements are the translation of a plan into a set of open doors, and that translation is yours to own.*

### The mechanism

An **entitlement** is a concrete answer to "what may this account do right now" — can they create a fourth project, can they export to PDF, can they invite more than five teammates. Entitlements are *derived from* the plan a subscription is on, but they are not the same object, and the provider has no opinion about them at all. The provider knows "this Customer is subscribed to Price `price_pro_monthly`." It has no idea that Price maps to "up to 10 projects, PDF export enabled, priority support" in your product — that mapping exists only in your system, because only your system knows what your product's features are.

This is the load-bearing design decision of the rung: **entitlement derivation and enforcement live in your database, not the provider's.** Two consequences follow immediately. First, you need a mapping table (or equivalent) somewhere in your own code translating plan identifiers to feature flags and quotas — this mapping is product configuration, and it should be easy to change without a database migration, because "we're raising the Pro tier's project limit from 10 to 15" is a business decision that happens far more often than the provider's pricing structure does. Second, access checks in your product — "can this user do X right now" — should be a fast local read against your own cached entitlement state, not a live API call to the provider on every request. Hitting the provider synchronously to answer "is this user still Pro" on every page load doesn't scale and adds a hard dependency on the provider's uptime for basic navigation.

That local cache is exactly where the two-truths problem lives, and naming it clearly is the whole point of this rung. You now have **two truths** about the same account: the **plan** (money-truth, lives at the provider — "what did they pay for") and the **entitlements** (access-truth, lives in your DB — "what does that unlock"). These two truths can drift apart, and they drift in exactly two directions, both bad in different ways:

- **A paying customer is locked out** — their subscription is genuinely active at the provider, but your local entitlement cache never got updated (a missed webhook, a bug in the handler), so your product denies them access they're actually paying for. This is the more urgent failure because it directly damages a paying customer's trust and generates immediate support tickets.
- **A churned customer still has access** — their subscription is canceled or past_due at the provider, but your local entitlement cache still says "Pro," so they keep using paid features for free. This is quieter — nobody complains — which is exactly what makes it dangerous; it can run for months as silent revenue leakage before anyone notices.

Both directions are symptoms of the same root cause: entitlement state that isn't being kept faithfully in sync with plan state. The mechanism that's supposed to keep them in sync is the webhook handler (Part 7) — every plan-state-changing event should end with an entitlement write, and Part 10's reconciliation job exists specifically as the backstop for when that sync silently fails.

Entitlements aren't just booleans, either — quotas and limits are entitlement data too. "Up to 10 projects" is an entitlement exactly the same way "PDF export: yes/no" is; both are facts derived from the plan that your product enforces locally.

### Worked example

A customer upgrades from Free to Pro. The provider's webhook for the subscription update fires, your handler looks up "what does `price_pro_monthly` unlock" in your entitlement-mapping table, and writes `max_projects: 10, pdf_export: true` onto that account's local entitlement row. From that moment, every "can I create a new project" check in the product is a local read of that row — fast, no provider call, no added latency. If that webhook handler silently failed to fire (a bug, a missed event), the account is Pro at the provider but still shows `max_projects: 3` locally — a paying customer locked out of the feature they just paid for, and exactly the failure mode Part 10's reconciliation job is designed to catch.

### Self-quiz

1. Why shouldn't an entitlement check ("can this user do X") make a live API call to the provider on every request?
2. Name the two directions entitlement/plan drift can go, and explain why one is louder (generates tickets) and the other is quieter (silent revenue leakage).
3. Where should the mapping from "plan identifier" to "feature flags and quotas" live, and why does it need to be easy to change without a code deploy?

---

## Part 6 — Change Handler: Proration and Plan Changes

**The Handle:** *Changing a plan mid-cycle is a fair-settlement problem — give back what they didn't use, charge for what they now will, and pick your moment: now, or at the next renewal.*

### The mechanism

Picture a tenant paying rent on the 1st. On the 15th they move from a one-bedroom to a two-bedroom in the same building. Nobody makes them pay two full months, and nobody lets them live in the bigger unit free until the 1st — the landlord does math: 15 days at the old rate credited back, 15 days at the new rate charged, netted into one settlement. That's **proration**, and subscriptions have exactly the same shape of problem: a customer paid up front for a full period, then changes mid-period, and the system has to true up the money without a manual refund-and-recharge dance.

The math itself — splitting a period into unequal price segments and netting the difference — is something the provider computes for you; you almost never hand-roll day-counting arithmetic (calendar edge cases like variable month lengths and billing-anchor timezone quirks make hand-rolled proration a reliable source of off-by-a-few-cents bugs). What you *do* own is the policy layer sitting on top of that math, and it reduces to two independent yes/no decisions made *per change*, not fixed per plan:

- **When does it take effect — immediate or scheduled for period end?**
- **Is it prorated at all, or does the new price just start applying from the next cycle with no mid-period settlement?**

The common defaults, worth knowing because they match what customers instinctively expect: **upgrades** are usually immediate and prorated — if someone's paying more for more capability, they expect that capability *right now*, not next month. **Downgrades** are usually scheduled for period end and unprorated — the customer keeps what they already paid for through the period they paid for it, then drops to the cheaper plan at the next boundary, with nothing to true up because nothing changed until the period the money already lines up with. But these are defaults, not laws — the provider lets you override proration behavior on any individual update call, so the same subscription can be upgraded-immediate-prorated today and downgraded-scheduled-unprorated tomorrow.

Trials are the elegant special case: a trial subscription has no invoice yet, so there's no "already paid" to reconcile against. Proration reconciles money already collected against a changed entitlement period — during a trial, the collected side is zero, which collapses the whole mechanism to "just swap the price and let the first real invoice, generated when the trial ends, reflect it."

The workflow that actually holds up: decide the policy per direction (upgrade/downgrade/seat-change) *before* writing code, as a small table your support and growth teams can read. Call the provider's subscription-update endpoint with the new price and a proration-behavior flag — pass intent, don't precompute amounts. Read back what the provider actually did (the resulting invoice or an upcoming-invoice preview) and store *that*, not what you expected. And critically: **update entitlements only after the provider confirms the change succeeded**, never optimistically the moment a button is clicked — if an immediate-charge upgrade's card declines and you'd already flipped entitlements on click, the account now has access it never successfully paid for.

### Worked example

A customer on Pro ($15/seat, billed monthly, currently mid-cycle with 10 days left in a 30-day period) upgrades to Team ($99 flat + usage). Policy: immediate, prorated. The provider computes a credit for the 10 unused days of Pro-at-$15/seat and a charge for 10 days of Team's flat portion, nets them into one line item on the response (or a proration invoice), and returns the actual amounts. Your handler reads those amounts back — doesn't recompute them — logs the before/after price and the resulting invoice id for the audit trail, and only then, once the update call has confirmed success, flips the account's entitlements from Pro's limits to Team's. If the customer had instead downgraded Team→Pro, the default policy would more likely be scheduled-for-period-end: no proration, entitlements stay at Team's limits until the current paid period actually ends, and only the boundary-crossing event (not the downgrade click) triggers the entitlement flip down to Pro.

### Self-quiz

1. Why does a trial subscription's plan change require no proration math at all?
2. What two independent decisions does every plan change reduce to, and why are they made per-call rather than fixed per plan?
3. A customer clicks "upgrade" and the immediate-charge attempt fails on a declined card. What went wrong if entitlements were already updated the moment they clicked, and what's the fix?

---

## Part 7 — Webhook Wrangler: Webhooks and Idempotency

**The Handle:** *Webhooks are load-bearing: the provider tells you what happened, but it may tell you twice, late, and out of order — so every handler must ask "have I already done this?" before doing it.*

### The mechanism

Everything up to this rung has been things your app *does* — call the provider, get a response, move on. That model breaks the instant you need to react to something the provider does on its own schedule: a renewal firing at 3am, a card declining after your team's gone home, a dispute filed through a bank rather than your UI. None of those originate from a request your server made. They originate on the provider's side, and the provider has to reach out — that reach-out is a **webhook**: an HTTP request the provider makes *to* you, unprompted, saying "this happened."

The intuitive trap is treating a webhook like a normal function call — arrives once, arrives in order, arrives promptly. None of those are guaranteed. The provider has no idea if your server was down, your network blipped, or your handler crashed mid-write, so it does the only safe thing: it keeps retrying until you acknowledge receipt, from infrastructure that doesn't promise ordering. Your job is building a handler that produces the same correct result no matter how many times, or in what order, a given event shows up — that property is **idempotency**, and it's the entire rung.

A few concrete facts fall out of this design:

**At-least-once delivery** means duplicates aren't an edge case, they're the *normal, expected* consequence of any transient failure anywhere in the chain — your server times out after already committing a write, an ack drops on the way back, you deploy mid-request. If a handler isn't safe to run twice on the same event, it eventually *will* run twice, and something double-charges, double-grants, or double-emails.

**Out-of-order delivery** means retries and parallel delivery workers can land events for the same object in a different sequence than they were generated. A naive handler that does "set local status = whatever this payload says" can process a newer event, then process an older retried one, and stomp correct state with stale data — silently "resurrecting" a subscription that a later `subscription.deleted` had already correctly canceled. The fix is comparing an event timestamp (or a monotonic version) against what's already stored, and refusing to apply anything older.

**Signature verification** exists because your webhook endpoint is a public URL — anyone who finds it can POST a fake `invoice.payment_succeeded` and try to get free access. Providers sign each payload with a secret shared only with you, typically an HMAC in a request header; verification means recomputing that signature from the *raw* request body and comparing it — not the parsed-and-re-serialized JSON, because reparsing can reorder keys or normalize whitespace and silently break byte-for-byte HMAC comparison. Skipping this is the single most common critical mistake in webhook handlers, because everything "just works" in development (you're testing with real payloads) and the hole only surfaces once someone hostile finds the endpoint in production.

**Idempotency runs in two directions**, worth keeping distinct: *outbound* keys are ones you attach to write requests you send to the provider, so a retried request on your end (your HTTP client timed out, you don't know if the first attempt landed) gets recognized as a retry rather than creating a duplicate object. *Inbound* deduplication is what you build on the receiving side, so processing the same incoming event twice has no additional effect the second time. The load-bearing one for this rung is inbound, because you don't control how often the provider retries at you — you fully control how your handler behaves when it does.

The pattern that holds up in production: verify signature → check for a duplicate event id (via a **database unique constraint**, not an in-memory or application-level check, because two concurrent deliveries of the same retried event can both pass an app-level check before either finishes writing — only a DB constraint closes that race atomically) → persist the event and apply its effect inside one transaction → return 2xx fast. Slow side effects (sending an email, pinging analytics) get pushed to after the fast ack or to a background worker, because providers enforce response timeouts and treat a slow response as a failure worth retrying — which now races your own still-running first attempt.

### Worked example

An `invoice.payment_failed` event fires. Delivery attempt one: your server verifies the signature, inserts the event id into a `webhook_events` table with a unique constraint, and inside that same transaction sets the subscription's local status to `past_due` and kicks off the dunning flow (Part 8) — then returns 200. But the network drops the response before the provider sees it, so the provider retries the identical event five minutes later. Delivery attempt two: signature verifies again, but the insert into `webhook_events` hits the unique constraint and fails — meaning the effect (status already set, dunning already started) never runs a second time. The handler returns 200 anyway, because "already processed" is a correct, boring outcome, not an error.

### Self-quiz

1. Why is at-least-once delivery not an edge case to defend against occasionally, but the normal operating condition to design for?
2. Why must signature verification happen against the raw request body rather than the parsed-and-re-serialized JSON?
3. Why does an app-level "have I seen this event id" check fail to actually prevent duplicate effects, and what closes the gap?

---

## Part 8 — Dunning Keeper: Dunning and Failed Payments

**The Handle:** *A failed charge isn't a lost customer yet — dunning is the polite, automated argument with a declined card, and the grace period is how long you keep the lights on while you have it.*

### The mechanism

Churn splits into two kinds, and the split matters because they call for completely different responses. **Voluntary churn** is a customer deciding to leave — they click cancel, nothing more to do but make the offboarding clean. **Involuntary churn** is a customer who never decided to leave at all — their renewal charge simply failed, usually for a mundane reason (an expired card, insufficient funds, a bank's fraud filter, or a required authentication step like 3-D Secure that never got completed). Involuntary churn is the recoverable kind: the customer still wants the product, they just have a payment problem, and a good chunk of involuntary churn resolves itself if you give it a structured, automated chance to.

That structured chance is **dunning**: failure → automatic retries on a schedule → notification emails prompting the customer to update their payment method → subscription status moves to `past_due` while this plays out → eventual resolution, either a successful retry (recovered) or exhausting the retry schedule and moving to cancellation or a written-off (**uncollectible**) invoice. Most providers ship a "smart retry" feature — timing retries based on patterns like typical payday cycles or bank-specific decline behavior — that meaningfully outperforms a naive fixed schedule; this is a provider feature to configure and lean on, not something worth hand-rolling, because the provider has aggregate data across many more attempts than any single business will ever see.

The design decision that's genuinely yours to make sits at the intersection of dunning and entitlements: **what happens to access while a subscription sits in `past_due`?** Two policies, both legitimate, with a real tradeoff:

- **Cut access immediately on first failure** — protects you from giving away product to accounts that may never pay again, but risks frustrating a customer whose card simply expired and who was always going to update it within a day.
- **Hold the door during a grace period** — keep access live for some window while retries run, on the bet that most `past_due` accounts resolve themselves and you'd rather not interrupt a paying-in-spirit customer over a transient card hiccup. The tradeoff is carrying some risk (and some cost, if the product has marginal cost per active user) on accounts that ultimately don't recover.

Neither policy is universally correct — it's a product and risk decision, not an engineering one — but it has to be a *deliberate* decision, made explicit in the entitlement logic, rather than an accident of whatever the `past_due` webhook handler happened to do. Recovery flows matter too: the update-card and retry-now UI you offer a `past_due` customer is often the highest-leverage screen in the whole billing surface, because it's the last chance to convert an involuntary churn back into a healthy subscription before the retry schedule runs out.

### Worked example

A renewal charge fails on the 3rd — the card expired last month and the customer hasn't noticed. The provider's automatic retry schedule attempts again on, say, day 3 and day 7 after failure (exact cadence is provider-configured, never assume specific numbers), sending a dunning email at each attempt prompting a card update. The subscription sits in `past_due` the whole time. If the product chose "grace period," the account keeps full access through this window — a reasonable bet, since expired-card failures resolve at a high rate once the customer sees the email. On day 8, the customer updates their card via a self-serve billing portal link from one of those emails, the retry succeeds, the subscription flips back to `active`, and nothing about their access ever visibly changed. If instead the retries had exhausted with no card update, the subscription would move to canceled (or the invoice to uncollectible), and *that* transition — not the original failure — is what should finally revoke access if it hadn't already been cut at grace-period's end.

### Self-quiz

1. Why is involuntary churn described as "recoverable" in a way voluntary churn isn't?
2. What two access policies can a product choose for a `past_due` subscription, and what's the real tradeoff between them?
3. Why is smart-retry logic generally treated as a provider feature to configure rather than something to hand-roll?

---

## Part 9 — Usage Meterer: Usage Metering and Aggregation

**The Handle:** *Usage billing is a counting problem wearing a money hat — count each event exactly once, sum it inside the right window, and hand the provider the total, not the firehose.*

### The mechanism

Usage-based pricing (Part 3's metered model, and the usage component of hybrid plans) requires your system to do something flat and per-seat plans never ask of it: **capture what actually happened**, not just track a quantity you set. That's a four-stage pipeline, and each stage has a specific failure mode to design against:

1. **Capture usage events.** Every billable action — an API call, a message sent, a GB processed — gets recorded as an event with enough identifying information to dedupe it later (an event id, ideally one your own system generates deterministically from the action itself, like a request id, rather than one assigned after the fact).
2. **Store idempotently.** This is the same idempotency discipline as Part 7, applied to your own ingestion path instead of the provider's webhooks: if the same usage event gets submitted twice — a retried client request, a duplicate queue delivery — it must not get counted twice. Dedupe on event id with a database uniqueness guarantee, the same pattern as inbound webhook handling.
3. **Aggregate into a billable quantity.** Raw events aren't what you report — you sum them within a window (typically the current billing period) into a single quantity. This is where a **high-water mark** or period cutoff matters: you need a clear, unambiguous boundary for "which period does this event belong to," or events near a period boundary can get double-counted (summed into both the closing and the opening period) or dropped (falling into neither).
4. **Report the aggregated quantity to the provider.** You hand the provider a number — "1,432 units this period" — not the underlying event stream. The provider uses that reported quantity, against the metered Price's rate, to generate the usage-based line item on the next invoice.

A structural fact worth internalizing because it explains a lot of confused support tickets: **metered charges settle in arrears (at period *end*), while flat and per-seat charges bill in advance (at period *start*).** You know a customer owes $15/seat for next month *before* the month happens — quantity is a fact you already have. You cannot know a customer's usage-based charge for August until August is actually over, because usage is a fact only observable in retrospect. This is why a single hybrid invoice often mixes a forward-looking flat line item with a backward-looking usage line item, and why "why does my bill show usage from *last* month" is a correct, expected description of the mechanism, not a bug.

The reconciliation habit that catches drift early: periodically compare what you *reported* to the provider against your own event store's sum for the same window. If they disagree, something in the aggregation or reporting pipeline has a bug — a race in the window-cutoff logic, a batch report that silently failed partway — and it's much better to catch that by comparing your own numbers against your own ledger than to wait for a customer to notice their bill looks wrong.

### Worked example

An API-metering product logs one event per API call, tagged with the calling account's id, a timestamp, and a request id generated by the client (so retried requests carry the same id and dedupe correctly). A background job runs hourly, summing new events into a running per-account, per-period counter, using the account's subscription period boundaries (not calendar-month boundaries, which would misalign with a billing anchor that isn't the 1st) as the window. At the end of each billing period, the job reports the final summed quantity to the provider's usage-record endpoint for that subscription's metered Price. Two weeks later, an account disputes their bill; the team pulls the raw event log for that account's exact period window, sums it independently of the production aggregation job, and confirms the reported number matches — closing the ticket with evidence instead of a guess.

### Self-quiz

1. Why must usage events be stored idempotently, and what does "idempotent" mean concretely in the context of a duplicate API-call event?
2. Why do metered charges bill in arrears while flat and per-seat charges bill in advance — what makes usage fundamentally different?
3. What's a high-water mark / period cutoff for, and what goes wrong near a period boundary if you don't have one?

---

## Part 10 — Billing Architect: Reconciliation and Billing Architecture

**The Handle:** *A billing system is two ledgers pretending to be one — mastery is knowing exactly where they're allowed to disagree, for how long, and the job that quietly walks them back into agreement.*

### The mechanism

Every rung before this one built one piece of a system that has, at its core, two separate ledgers that are supposed to agree: the provider's money-truth and your database's access-truth, kept in sync by webhooks. This rung names the problem that's been implicit the whole time — **those two ledgers will drift, no matter how carefully you build the sync channel**, because the channel (webhooks) can fail in ways that are individually rare but collectively inevitable at scale: a handler bug on a rarely-hit event type, a brief outage during a delivery window that exhausts even the provider's retry budget, a race condition nobody noticed in testing. **Reconciliation** is the deliberate, scheduled process of detecting that drift and healing it — a job that periodically walks provider state and local state side by side, finds disagreements, and, for each field, applies a predetermined rule for which side wins.

That "which side wins, per field" question is worth being explicit about, because it's not uniformly "the provider always wins" even though that's the *default* rule from Part 2. For most fields — subscription status, current period end, price id — yes, the provider is authoritative and reconciliation means overwriting your local copy. But a few fields genuinely originate in your system (an internal note on why a manual comp period was granted, for instance) and reconciliation there means the opposite — or means flagging the conflict for a human rather than silently picking a side. A reconciliation job that blindly overwrites everything from the provider without this per-field awareness can erase legitimate local state it never should have touched.

A handful of money-adjacent operations reliably manufacture the kind of discrepancy reconciliation exists to catch, and each deserves explicit handling rather than being treated as a variant of a normal invoice:

- **Refunds** — money returned to the customer after collection. A refund changes the provider's revenue record but doesn't automatically change *your* entitlement state or your own internal ledger unless you wire that connection deliberately; a refunded invoice that still shows the account with full paid access is a classic drift.
- **Credits / credit notes** — an adjustment applied to a customer's balance or a future invoice, distinct from a refund (money already returned) in that a credit is typically applied *forward* against something not yet billed.
- **Mid-period adjustments** — anything from Part 6's proration mechanics to a manual support-team comp — that touch the invoice total outside the normal renewal flow, and therefore outside the code path most heavily tested.

Each of these needs an explicit answer to "how does this event flow back to entitlements, and how does it flow back to our own ledger" — treating them as edge cases of the happy path, rather than first-class flows with their own webhook handlers and reconciliation checks, is where a lot of billing-system technical debt accumulates.

**Tax and VAT** deserve one honest paragraph here, not because this guide can tell you rates (it can't, and shouldn't try) but because their *existence* as a real legal obligation needs to register before you ship: depending on where your customers are, you may be required to calculate, collect, and remit sales tax or VAT, and the rules for *who* is responsible for that (you, or a payment facilitator acting as merchant of record) vary by jurisdiction and by how your provider relationship is structured. This is not a number to invent or a detail to defer indefinitely — it's a compliance obligation that belongs on the same "verify with current authoritative sources, don't guess" shelf as PCI scope from Part 2. Most providers offer a tax-calculation add-on or integration; whether you need it, and how it's configured, is a decision made with real research (or a professional), not a guess baked into a price object.

Zooming out to the full system, held at once: the **provider** is money-truth. Your **database** is access-truth, cached from the provider. **Webhooks** are the sync channel that keeps the cache honest in near-real-time. **Reconciliation** is the safety net for when that channel silently fails — and naming which layer defends against which failure mode is the diagnostic instinct this whole guide has been building toward: a customer complaint about billing state is almost always resolved by asking "which of these four layers is disagreeing with which other layer, and why," rather than by guessing at the specific bug from scratch each time.

### Worked example

A monthly reconciliation job pulls every active local subscription, batch-fetches the corresponding provider subscription objects, and diffs status, current period end, and price id field by field. It finds one account: local says `active`, provider says `canceled` (canceled three weeks ago). Tracing back, the `customer.subscription.deleted` webhook for that event is nowhere in the `webhook_events` log — it was never delivered, or was delivered during a brief outage window and exhausted the provider's retry budget before the endpoint came back up. The reconciliation job applies the provider-wins rule: sets local status to `canceled`, and — because this is exactly the "churned customer still has access" failure named in Part 5 — triggers the same entitlement-revocation logic the webhook handler would have run, closing a gap that had been open, invisibly, for three weeks.

### Self-quiz

1. Why is "the provider always wins" not a complete answer to "which side is authoritative during reconciliation" — what's the exception, and why does it matter?
2. Name three money-adjacent operations that reliably manufacture drift between provider and local state, and explain why refunds specifically don't automatically flow through to entitlements.
3. Holding the whole system at once — provider, database, webhooks, reconciliation — which layer defends against which specific failure mode? Answer for all four.

---

## Closing: the whole ladder in one breath

A subscription sells access over time, not a thing once (1). The provider is the vault for money and cards; your database holds pointers to that vault, never the contents (2). Pricing models are the shapes a price page can take, translated faithfully into price objects that are written in ink (3). A subscription is a state machine that bills itself on a cycle and anchor, generating invoices that move through their own draft-to-paid lifecycle (4). What a plan unlocks is a translation only your system owns, cached locally as entitlements that can drift from the plan in two directions (5). Changing a live subscription mid-cycle is a fair-settlement problem the provider does the arithmetic for, while you own the policy of when and whether to prorate (6). Everything above this line assumes the provider can tell you what happened — but that telling arrives at-least-once, out of order, and must be verified and deduplicated before it's trusted (7). A failed renewal isn't a lost customer yet; dunning is the automated, structured chance to recover it, and grace periods decide how generous that chance is (8). Usage-based billing turns metering into a counting problem — capture once, aggregate in a window, report the sum, settle in arrears (9). And because no sync channel is perfect, reconciliation is the standing job that walks provider-truth and your-truth back into agreement, catching refunds, credits, and silent webhook failures before a customer has to report them for you (10). Two ledgers, one channel keeping them honest, one net for when it fails — that's the whole system.
