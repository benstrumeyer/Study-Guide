# The Provider Boundary
> Cards never touch your servers, and the provider — not your database — is the source of truth for whether money moved.

**Tier:** 2/10 - Boundary Keeper | **Lesson handle:** `the-provider-boundary`

## Intuition

You are not going to build a payment processor. You are going to build a thin, careful layer around one. That sentence is the whole lesson, but it takes a while to feel true in your hands, because the temptation to "just store the card" or "just track subscription status in a column" is enormous and it looks harmless every single time.

Think of the provider — Stripe is the shape everyone in this industry has converged on, so we'll use it as the reference vocabulary — as a bank teller standing between you and your customer's money. You never touch the cash. You hand the teller a request ("charge this customer $X for this thing"), the teller does the actual movement of funds, and hands you back a receipt. Your job is to keep good records of what the receipts say, and to build your product's behavior (does this account get access? how many seats do they have?) on top of those records — never on top of a guess about what the teller is doing right now.

The reason this matters isn't abstract compliance theory. It's that money has two properties software developers aren't used to designing for: it's regulated (PCI-DSS, and depending on where your customers are, a pile of other frameworks), and it's adversarial (people will find every gap in your reasoning about state — did the charge really go through? did they really cancel? — and either accidentally or on purpose end up on the wrong side of it). A boundary that a third party enforces for you, with your name nowhere near raw card data, collapses both problems into "trust the provider's object model and verify everything through its events."

## What's actually happening

Every major payment provider models the same handful of real-world entities, because the real world only has a few moving parts here. Learn the model once and the vocabulary transfers.

- **Customer** — a record representing the person or account paying you. Not a card. Not a subscription. Just an identity the provider can attach payment methods, subscriptions, and invoices to.
- **Payment Method** — a tokenized representation of a card (or bank account, or wallet) that the provider stores. You receive a token like `pm_1N...`, never the PAN (the 16-digit card number). This token is useless to anyone who steals your database — it only works inside the provider's system, scoped to your account.
- **Price** (sometimes called a Plan in older APIs) — a specific amount, currency, and billing interval attached to a Product. "Pro plan, monthly, $49" is a Price. The Product ("Pro plan") is the thing being sold; the Price is one way of selling it. This split is what lets you have monthly and annual variants of the same product without duplicating the product concept.
- **Subscription** — a Customer bound to one or more Prices on a recurring schedule. This is the object that says "keep billing this customer this amount on this cadence until something changes."
- **Invoice** — a bill generated for a Customer, either automatically (each billing cycle) or on demand. An invoice has line items, a total, and a status describing whether it's been paid.
- **Charge / Payment Intent** — the actual attempt to move money for an invoice (or a one-time purchase). This is where success/decline/3-D Secure friction happens.
- **Webhook Event** — an asynchronous notification the provider sends to your server when any of the above objects change state. This is how you find out what happened; you do not poll.

The object model looks like this:

```mermaid
erDiagram
    CUSTOMER ||--o{ PAYMENT_METHOD : has
    CUSTOMER ||--o{ SUBSCRIPTION : subscribes_to
    CUSTOMER ||--o{ INVOICE : billed
    PRODUCT ||--o{ PRICE : offered_as
    SUBSCRIPTION }o--o{ PRICE : uses
    SUBSCRIPTION ||--o{ INVOICE : generates
    INVOICE ||--o{ CHARGE : paid_by
```

**Everything your app needs to reason about money is one of these six shapes — the relationships almost never change even as the pricing model on top gets complicated.**

The critical design decision that falls out of this model is where the boundary sits. Draw it as a sequence, because the *direction* of each arrow is the entire point:

```mermaid
sequenceDiagram
    participant Browser
    participant YourServer as Your Server
    participant Provider as Payment Provider

    Browser->>Provider: Card details (via Elements/Checkout, provider-hosted JS)
    Provider-->>Browser: Payment Method token (pm_...)
    Browser->>YourServer: Payment Method token + intent to subscribe
    YourServer->>Provider: Create Customer, attach token, create Subscription
    Provider-->>YourServer: Subscription object (status, ids)
    Provider--)YourServer: Webhook: invoice.paid / subscription.updated (async, later)
    YourServer->>YourServer: Update local DB from webhook, not from the API response
```

**The card data path (top) never routes through your server at all — the token path (bottom) is the only thing you ever handle.**

Notice that the raw card number takes a path that starts and ends at the browser and the provider — your server is never in that leg. The browser talks directly to provider-hosted JavaScript (an iframe or a tokenizing SDK) that captures the card and exchanges it for a token before your server ever sees a request. Your server only ever handles the token. This isn't a suggestion for how to be extra safe — it's the mechanism by which you avoid being in scope for the strictest tier of PCI-DSS compliance. If a card number ever transits or touches storage on infrastructure you control, you've taken on an obligation (audits, network segmentation, staff training, incident response) that is completely disproportionate to what most product teams are equipped to carry. Provider-hosted tokenization fields (think Stripe Elements, Stripe Checkout, or the equivalent from any comparable processor) exist specifically so you can say, truthfully, "cardholder data never touches our servers."

The second half of the boundary — the async arrow at the bottom of that diagram — is just as important as the first. When you call the provider's API to create a subscription, the response you get back is a snapshot, not a promise. It tells you what the object looked like at that instant. But subscriptions and invoices continue to change state after that — a payment authorizes, then settles, then might get disputed; a subscription's first invoice might still be processing. The provider's webhook stream is the only channel that reliably tells you about state changes over time, including ones that happen entirely outside your API calls (a customer updates their card in the provider's customer portal, a bank reverses a charge weeks later). This means your local database should treat webhook events as the write path for billing state, and treat direct API responses as, at best, an optimistic hint you're willing to overwrite the moment a webhook disagrees.

> **Common misconception:** "I called `subscriptions.create()` and got back `status: active`, so the subscription is active — I can flip the account to paid right now." The API call succeeded, meaning the object was created, but "active" in that response is a snapshot that can be superseded within milliseconds by the invoice actually failing to collect. Treat the synchronous response as a hint for optimistic UI ("nice, looks like that worked, show a spinner-to-checkmark") and treat the corresponding webhook as the actual authorization to grant access.

There's a name for the discipline this implies: **the provider owns money-truth.** Your database is allowed to have an opinion about billing state, and that opinion is genuinely useful (you query your own DB constantly, you don't hit the provider's API on every request), but it is always a cached copy of a fact that lives elsewhere. When your cache and the provider disagree, the provider wins, full stop — no exceptions for "but our logs show X" or "the user swears they paid." This single rule resolves an enormous number of support tickets and on-call pages before they start, because it tells you exactly which system to trust when two sources of billing state disagree, and it's the seed of the "two truths drift" problem you'll formalize two rungs from now.

## The workflow (copy this)

This is the sequence you implement once and reuse for every "customer sets up billing" flow:

1. **Create the Customer record early**, ideally at account signup or the moment they enter a checkout flow — before they've entered any payment info. Store the provider's customer id (`cus_...`) on your own user/account row immediately. This id is the join key between your DB and the provider for the account's entire lifetime.
2. **Collect payment details client-side only**, using the provider's hosted field/SDK (Elements, Checkout, a mobile SDK's equivalent). Your frontend never sees the raw PAN in a form field you control — it hands the provider's script a DOM node and gets a token back.
3. **Send only the token to your server.** Your server calls the provider's API to attach that payment method to the Customer, then creates the Subscription against the desired Price.
4. **Treat the synchronous response as UI feedback, not as ground truth.** Show the user "processing" or an optimistic success state, but don't unlock the paid feature yet.
5. **Register a webhook endpoint** with the provider before you ship this flow at all — not as an afterthought. Subscribe to at minimum `customer.subscription.created`, `customer.subscription.updated`, `invoice.paid`, and `invoice.payment_failed` (naming varies by provider, but this event set is universal).
6. **Grant or revoke access only from the webhook handler**, keyed off the event's subscription/invoice id, looked up against your local record via the provider's id — never off a value the client sent you.
7. **Never let the client tell you the price.** The Price id/amount is looked up server-side from your own catalog mapping, not accepted from a request body — otherwise a modified client request could ask for a $1,000 product at the $1 Price id.

## Produce the artifact

Sketch (as text, or in whatever your team uses for architecture diagrams) your own account/billing schema's minimum viable shape, mapped explicitly to the provider's ids. Even before you write a line of billing code, this artifact forces you to commit to the boundary instead of drifting into "just cache the card" territory.

```
accounts
  id (your pk)
  provider_customer_id   -- cus_..., set once, never null after checkout starts
  email

subscriptions            -- local cache, written ONLY from webhook handlers
  id (your pk)
  account_id             -- fk -> accounts.id
  provider_subscription_id  -- sub_..., unique
  provider_price_id      -- price_..., what they're actually on
  status                 -- mirrors provider's status enum, nothing invented
  current_period_end     -- mirrors provider, used for entitlement checks
  updated_from_event_id  -- last webhook event id that wrote this row (idempotency aid, covered in rung 7)
```

Write down, in one sentence per row, which system is allowed to write each column. If you can't answer "webhook handler, and only the webhook handler" for `status`, you've found a place where your app might race ahead of what the provider actually confirmed — go fix that before building anything on top of it.

## Pitfalls

- **Storing raw card numbers "just for this one edge case."** There is no edge case that justifies it. If you think you need it, you need a provider feature (saved payment methods, off-session charging) you haven't found yet.
- **Trusting the synchronous API response as final state.** As covered above — always let the webhook confirm before granting anything durable.
- **Letting the client dictate price or plan.** Look up the Price id server-side from a slug or plan name the client sends; never accept a raw amount or Price id from the client for anything that affects what gets charged.
- **Building your own "is this card valid" or "is this subscription active" logic** by inspecting card metadata yourself. That's the provider's job; your job is to read the status field it gives you.
- **Skipping webhook setup until "later."** Teams that build the happy-path checkout first and bolt on webhooks afterward almost always ship a window where synchronous-response optimism silently grants access that a subsequent failed payment should have revoked. Wire webhooks in from lesson one of implementation, even in a skeleton form.
- **Conflating the Customer object with your User/Account object.** They are related, not identical — a provider Customer is a billing identity, and one of your accounts might in principle have zero, one, or (in team/org billing) a shared Customer. Keep the ids distinct and the mapping explicit.

## Terms used

- **Provider** — the third-party payment processor (Stripe-shaped) that holds card data and moves money on your behalf.
- **Tokenization** — replacing a sensitive card number with an opaque reference (a token) that's meaningless outside the provider's system.
- **PCI-DSS** — the security standard governing anyone who stores, processes, or transmits cardholder data; tokenization is the standard way small teams avoid being in its strictest scope.
- **Customer** — the provider's object representing a billable identity, distinct from your own user/account record.
- **Payment Method** — a tokenized, reusable reference to a card or other funding source.
- **Product / Price** — the provider's split between "the thing being sold" and "a specific way of pricing it" (amount, currency, interval).
- **Webhook** — an HTTP callback the provider sends to your server when an object changes state, used as the authoritative async notification channel.
- **Money-truth** — this lesson's shorthand for the rule that the provider's state is authoritative whenever it disagrees with your local cache.

## Going deeper

- Read your provider's documentation on hosted tokenization fields (e.g., Stripe Elements / Checkout) end to end once, paying attention to exactly which network requests originate from your server versus the browser — you'll see the boundary drawn in the actual request log, not just in a diagram.
- Look at the PCI-DSS Self-Assessment Questionnaire tiers (SAQ A vs. SAQ D) to understand concretely what "never touching card data" buys you in audit burden — you don't need to memorize the compliance detail, just internalize that the gap between the tiers is enormous.
- The next rung (Pricing Models) builds directly on the Product/Price split introduced here — nothing about *how much* to charge makes sense until this *who owns what data* boundary is solid.

## Check yourself

1. Why can't your server simply accept a card number from a form field and forward it to the provider's API itself?
2. A checkout request returns a Subscription object with `status: "active"` synchronously. Is it safe to grant the user paid access at that point? Why or why not?
3. What's the difference between a Product and a Price, and why does the provider model them separately?
4. If your local `subscriptions` table and the provider's dashboard disagree about a customer's status, which one is correct, and why is that the rule?
5. Where should the mapping from "which plan did the user click" to "which Price id gets charged" live — client or server — and what goes wrong if you get it backwards?

<details><summary>Answers</summary>

1. Because doing so puts raw cardholder data on infrastructure you control, pulling you into the strictest PCI-DSS compliance scope. Provider-hosted tokenization fields capture the card directly from the browser and hand your server only a token, so cardholder data never transits or touches storage on your systems.
2. No — not durably. That response is a snapshot of the object at creation time; the invoice behind it can still fail to collect moments later. Use it for optimistic UI feedback, but grant lasting access only once the corresponding webhook (e.g., `invoice.paid`) confirms it.
3. A Product is the thing being sold conceptually ("Pro plan"); a Price is one specific way to charge for it (amount, currency, interval — e.g., monthly vs. annual). Separating them lets you offer multiple pricing variants of the same product without duplicating the product concept.
4. The provider is correct, because it's the system that actually moves money — your database is always a cached copy of that fact, never the source of it. This is the "provider owns money-truth" rule.
5. Server-side, looked up from a slug/plan identifier the client sends. If the client can send a raw amount or Price id directly, a modified request can ask for arbitrary pricing that your server would then honor.

</details>

## TL;DR

- The provider (Stripe-shaped) models six recurring shapes: Customer, Payment Method, Product/Price, Subscription, Invoice, Charge/Payment Intent — plus Webhook Events as the async notification channel.
- Cards are tokenized client-side by provider-hosted fields; your server only ever sees a token, keeping you out of the strictest PCI-DSS scope.
- Synchronous API responses are snapshots, not promises — grant durable access from webhooks, not from the create-subscription response.
- Rule of the rung: **the provider owns money-truth** — when your DB and the provider disagree, the provider wins.
- Never accept a price/plan identifier from the client for anything that affects what gets charged; resolve it server-side from your own catalog.
- Store the provider's Customer id on your account record immediately, before payment details are even collected — it's the permanent join key.
- Register webhooks before shipping the happy path, not after.
