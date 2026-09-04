# Stripe

> Card processing, billing, and payment infrastructure — powerful, but **not** a merchant of record, so the global sales-tax obligation stays on your entity. **Concept guide:** [payments-marketplaces-payouts](../payments-marketplaces-payouts/_index.md) and [billing-and-subscriptions](../billing-and-subscriptions/_index.md) in the study-guides workspace.

Pick your payments provider on one question before any other: **who is the legal seller?** Everything else — fee percentages, API ergonomics, dashboard quality — is a rounding error next to whether you or your provider is the party that must register with 80+ tax authorities, file returns, and answer an audit. Stripe is a payment service provider: you sell, you owe. Paddle, Lemon Squeezy, and Polar resell your product: they sell, they owe. That is the axis.

## Payments Comparison

*Verified against official docs and pricing pages, 2026-09-04. US-published rates; all fees change — re-verify before quoting.*

| | **Stripe** | **Paddle** | **Lemon Squeezy** | **Polar** | **Adyen** | **Braintree** |
|---|---|---|---|---|---|---|
| **Merchant of record** | **You** — Stripe's own docs table reads "Merchant of record: Managed Payments → Stripe; Other Stripe products → Your business" | **Paddle** — "acts as a reseller of your product, and is, therefore, the 'seller on record'" | **Lemon Squeezy** — MoR on every transaction (Stripe-owned since 2024) | **Polar** — "liable for all of the above as your reseller" | **You** | **You** |
| **Who owes sales tax / VAT / GST** | **You.** "You must file and remit the tax you collect for every location where you're registered." | Paddle — "responsible for the collection and payment of VAT and tax instead of you" | Lemon Squeezy — collects, files, remits | Polar — "We take on the liability of international sales taxes globally for you" (your *income* tax stays yours) | You | You |
| **Who registers with tax authorities** | **You.** "As a business, you're required to identify the states, provinces, and countries where you have tax obligations. You must then register with the tax authorities in the applicable jurisdictions." | Paddle | Lemon Squeezy | Polar | You | You |
| **Headline fee (US)** | 2.9% + 30¢ per successful card charge; +1.5% international; +1% currency conversion | 5% + 50¢ per checkout transaction | 5% + 50¢ (+1.5% international) | 5% + 50¢ free tier → 3.4% + 30¢ on Scale ($400/mo); +1.5% non-US cards | Interchange++: $0.13 fixed + payment-method fee; no monthly/setup/closure fees but a minimum invoice applies | 2.89% + $0.29 (cards & third-party wallets) |
| **Tax product** | Stripe Tax, sold separately: 0.5%/txn (no-code) or $0.50/txn (API); Tax Complete from $90/mo on a 1-year contract | Included | Included | Included | Third-party | Third-party |
| **Subscriptions** | Stripe Billing, 0.7% of billing volume (pay-as-you-go) or from $620/mo | Included | Included | Included | Via your own logic | Via your own logic |
| **Disputes** | Yours to fight; $15 dispute-received fee, $15 to counter manually | Provider absorbs the process | Provider absorbs the process | Provider absorbs the process | Yours | Yours |
| **Marketplaces / split payments** | Yes (Connect) | No | No | No | Yes | Yes |
| **Physical goods** | Yes | Digital-first | Digital only | Digital only | Yes | Yes |
| **Control surface** | Deepest API of the six; Elements, Checkout, Payment Links, Terminal, Issuing | Checkout + API | Checkout + API | API + storefront | Enterprise API, holds its own acquiring licences (European acquiring licence 2012; also SG, HK, AU, NZ, MY, PR, JP, UAE) | Gateway + merchant account, PayPal company |
| **The escape hatch** | **Managed Payments** — Stripe *is* the MoR: 3.5% **on top of** standard processing fees, digital products only, ~35 supported business locations, no Connect, no physical goods, no Elements | — | Being folded into Stripe Managed Payments | Built on Stripe underneath | — | — |

## Merchant of Record vs PSP vs Gateway vs Acquirer

| | Definition | Who owes the tax |
|---|---|---|
| **Merchant of record (MoR)** | The legal seller on the receipt. It resells your product to the end customer, so the contract of sale is between the MoR and the buyer — not you and the buyer. Paddle, Lemon Squeezy, Polar, and Stripe Managed Payments. | **The MoR.** It registers, calculates, collects, files, and remits, and it is the entity a tax authority audits. |
| **PSP (payment service provider)** | Moves money and provides the payment rails and tooling on your behalf. It is your agent, never your seller. Stripe core, Adyen, Braintree. | **You.** The PSP may calculate tax for you (Stripe Tax) but the registration and the return are in your entity's name. |
| **Gateway** | The transport layer: encrypts card data and routes an authorization request to an acquirer. Historically a separate vendor; now usually bundled. | **You.** A gateway has no relationship to the sale at all. |
| **Acquirer** | The licensed bank or institution that holds your merchant account, is a member of the card networks, and actually receives the funds before settling to you. Adyen holds its own acquiring licences; Stripe uses acquiring affiliates (*Stripe Payments Company* / *Stripe Technology Europe, Limited*). | **You.** The acquirer settles funds; it does not sell anything. |

**Synthesis:** gateway, acquirer, and PSP are all descriptions of *who moves the money*; merchant of record is the only one that describes *who sold the thing* — which is why it, and only it, decides whose name is on the tax registration.

## Stripe Team Roles: The Key-Minting Problem

Stripe's role model has a structural property that surprises people the first time they try to onboard a contractor: **every live-mode role that can create or view API keys also gets "View balance" and "Payout balance to external bank account."** These are the exact permission strings Stripe lists.

| Role | Create, view, edit, and delete API keys | View balance | Payout balance to external bank account |
|---|---|---|---|
| **Account Owner** | ✅ (special Administrator, can perform all actions) | ✅ | ✅ |
| **Super Administrator** | ✅ | ✅ | ✅ |
| **Administrator** | ✅ | ✅ | ✅ |
| **Developer** | ✅ | ✅ | ✅ |
| Analyst | ❌ | ✅ | ✅ |
| Support Specialist / Support Associate | ❌ | ❌ | ❌ |
| Refund Analyst, Dispute Analyst, View Only, Accountant, Tax Analyst, IAM Administrator, all Connect roles | ❌ | varies | ❌ |
| Sandbox Admin / Sandbox User | sandbox only — explicitly cannot "Create, view, edit, and delete **live** API keys" | cannot "View **live** balance" | ❌ |

Read the top block and the bottom block together: the set of roles that can mint a live API key is exactly `{Account Owner, Super Administrator, Administrator, Developer}`, and that set is a strict subset of the roles holding both balance visibility and payout authority. **There is no role that can mint a restricted key without also being able to see the money and move it to a bank account.** Sandbox roles are the only key-minting roles without balance access, and they are test-mode only.

The practical consequence: you cannot hire a contractor, give them the narrowest key-creating seat, and keep them out of your balance. A real project resolved this by giving the contractor **no Stripe seat at all** — the account owner mints scoped restricted keys in the Dashboard and hands those over. The contractor gets exactly the API surface they need and zero Dashboard access, zero balance visibility, zero payout authority.

## Restricted API Keys: The Real Security Boundary

A restricted API key (`rk_live_` / `rk_test_`) is a drop-in replacement for a secret key with per-resource permissions set to **None**, **Read**, or **Write** (Write implies Read). All Stripe APIs support them, and Stripe now recommends them over `sk_` for new integrations.

The critical property: **enforcement happens at Stripe's API, not in your code.** "If a restricted API key doesn't have the correct permissions to complete an API request, Stripe returns an invalid request error." A compromised key, a confused deputy, an AI agent that goes off-script, a bug in your own service — none of them can exceed the key's grant.

A concrete "store" key with Checkout Sessions / Products / Prices / Coupons set to **Write** and PaymentIntents set to **Read**:

- **cannot refund** — no Refunds write
- **cannot read customers** — no Customers read
- **cannot see balance** — no Balance read
- **cannot pay out** — no Payouts write

That is a real boundary, not a convention. Mapping to permissions is mechanical: `GET` → read, `POST`/`DELETE` → write. Audit the key's own request logs in the Dashboard to trim it down, and use **one key per service** (billing service, reporting service, webhook handler) so a single compromise doesn't hand over the whole integration.

Two force multipliers worth knowing: **access policies** can pin a key to specific IPv4 ranges, ASNs, or countries and block VPN/proxy/Tor sources — Stripe blocks the request *and notifies you*, which turns a leaked key into an alert rather than an incident. And **rotation has a grace period**: both old and new keys work for up to 7 days, so you can roll a key without downtime.

## Webhooks: Bytes, Truth, and Idempotency

**The signature is computed over the exact raw bytes.** Stripe's guidance is unambiguous: "Stripe requires the raw body of the request to perform signature verification. If you're using a framework, make sure it doesn't manipulate the raw body. Any manipulation to the raw body of the request causes the verification to fail." The failure modes Stripe names are all invisible in a debugger — "adding or removing whitespace, reordering the key-value pairs, converting the string to JSON, or changing the encoding." One extra space, one reserialized JSON round-trip, and you get a 400 while the payload still looks perfectly correct on screen.

So the raw body must be captured **before any JSON parsing middleware runs**. In Express, that means `app.use(express.json())` goes *after* the webhook route, not before — middleware order is the whole bug.

Mechanically: the `Stripe-Signature` header carries `t=<timestamp>,v1=<sig>`, and the signature is HMAC-SHA256 over `timestamp + "." + raw_body` keyed by the endpoint secret. Verify with a constant-time compare, ignore any scheme that isn't `v1`, and keep the default 5-minute tolerance (never set it to `0` — that disables the recency check and reopens replay attacks).

**Signing secrets are per-endpoint and per-mode.** "Stripe generates a unique secret key for each endpoint. If you use the same endpoint for both test and live API keys, the secret is different for each one." The `stripe listen` CLI secret is a *third* distinct secret — don't verify Dashboard-delivered events with it, or vice versa. Roll secrets periodically; during a roll, up to 24 hours of overlap means multiple secrets are active and Stripe sends one signature per secret.

**The webhook — not the redirect — is the source of truth.** Stripe states it plainly: "You can't rely on triggering fulfillment only from your Checkout landing page, because your customers aren't guaranteed to visit that page. For example, someone can pay successfully in Checkout and then lose their connection to the internet before your landing page loads." Users close tabs, lose signal, and hit back. "Webhooks provide the most reliable way to confirm when you get paid." Fire fulfillment from `checkout.session.completed` (plus `checkout.session.async_payment_succeeded` for delayed methods like ACH), and *additionally* from the landing page as a latency optimization — which is precisely why your fulfillment function must be safe to call twice.

**Delivery is at-least-once, so the consumer must be idempotent.** "Webhook endpoints might occasionally receive the same event more than once. You can guard against duplicated event receipts by logging the event IDs you've processed, and then not processing already-logged events." Dedupe on **event ID**, never on `created` — snapshot events record `created` in seconds, so distinct events share timestamps, and Stripe "doesn't guarantee the delivery of events in the order that they're generated." Where two separate Event objects describe the same thing, key on `data.object.id` + `event.type`. Stripe retries for up to three days in live mode with exponential backoff, so a handler that isn't idempotent will double-fulfill.

**Idempotency keys are the outbound counterpart.** Send `Idempotency-Key: <v4 uuid>` on POST requests; Stripe saves the first response's status code and body and replays it for the same key — "including 500 errors." Keys are pruned after ~24 hours, and reusing a key with different parameters errors rather than silently doing the wrong thing. They apply to POST only; GET and DELETE are idempotent by definition.

**Test clocks (now surfaced as "Simulations") let you fast-forward subscriptions.** They exist specifically to "ensure your integration processes Billing lifecycle webhooks correctly" — trials ending, mid-cycle plan changes, quarterly renewal payment failures, multi-phase schedules. Sandbox only, but the only honest way to test a year of billing before shipping it.

## Gotchas & Mental Model Traps

1. **"Stripe handles my sales tax."** — Stripe Tax *calculates and collects*; you *register, file, and remit*. "You must file and remit the tax you collect for every location where you're registered." Stripe Tax is a rate engine, a threshold monitor, and a marketplace of filing partners (TaxJar, Taxually, Marosa, Hands-off Sales Tax) — the legal obligation never leaves your entity. The single exception is Managed Payments.

2. **"I'll give the contractor a Developer seat so they can make their own key."** — Developer includes "View balance" and "Payout balance to external bank account." There is no narrower key-minting role. Give them no seat and hand over a restricted key instead.

3. **"My code makes sure this key is only used for checkout."** — Your code is not the boundary; Stripe's API is. Scope the key so that even a total compromise of your service can't refund, read customers, or move money. Application-layer discipline is a comment, not a control.

4. **"The webhook returned 400, so Stripe sent a malformed payload."** — Almost always your framework parsed the body before verification ran. The payload is fine; the bytes changed. Check middleware ordering first, endpoint secret second.

5. **"It verifies in test, so it'll verify in live."** — Test and live have different signing secrets, and the CLI has a third. A working test integration proves nothing about live-mode secret wiring.

6. **"The user hit the success page, so the payment succeeded."** — The redirect is a UX convenience with no delivery guarantee. Tabs close, connections drop, and delayed payment methods (ACH, bank transfers) haven't even succeeded yet at redirect time. Fulfill on the webhook.

7. **"I'll dedupe webhooks on the timestamp."** — `created` is second-resolution and order isn't guaranteed. Dedupe on event ID.

8. **"Idempotency keys make my webhook handler safe."** — They protect *your outbound POSTs to Stripe*. Inbound webhook deduplication is entirely your responsibility, and Stripe's retry policy (up to three days) guarantees you'll need it.

9. **"Managed Payments' 3.5% replaces the 2.9% + 30¢."** — It doesn't. "The Managed Payments fee is in addition to the standard Stripe payment processing fees," and it's calculated on the full transaction amount *including* the collected tax.

10. **"Restricted keys are safe in the frontend since they're restricted."** — Only `pk_` publishable keys are safe to expose. Stripe is explicit that you are responsible for protecting restricted keys too; treat `rk_` with the same caution as `sk_`.

## Common Misconceptions

1. **"Merchant of record is just a billing label."** — It's the legal contract of sale. It determines which entity registers with tax authorities, whose name is on the return, who is audited, whose invoice the customer receives, and who eats the liability if a jurisdiction disagrees. It's a corporate-structure decision wearing a payments costume.

2. **"Stripe can't be a merchant of record."** — Outdated as of 2026. **Managed Payments** is Stripe's MoR product: 3.5% on top of processing fees, indirect tax handled in 80+ countries, digital products only, ~35 supported business locations. It excludes Connect, physical goods, professional services, live events, Elements, and custom domains — so it's an MoR for SaaS and digital downloads, not a general-purpose one.

3. **"An MoR means I owe no tax at all."** — It means you owe no *indirect* tax (sales tax / VAT / GST) on those sales. Polar states it directly: "you're always responsible for your own income/revenue tax in your country of residency." Corporate income tax on your revenue is untouched.

4. **"Paddle, Lemon Squeezy, and Polar are just Stripe with a markup."** — Polar is literally built on Stripe, and Lemon Squeezy is now owned by Stripe. The spread doesn't buy better rails; it buys legal substitution — someone else's entity as the seller, someone else's registrations, someone else's audit exposure.

5. **"5% vs 2.9% means Stripe is cheaper."** — Not a like-for-like comparison. The honest Stripe number for a globally-selling SaaS is 2.9% + 30¢ **+** Stripe Tax (0.5%/txn or $90+/mo) **+** Stripe Billing (0.7%) **+** per-jurisdiction registration and filing fees **+** the accounting hours and audit risk you now carry. Below a certain revenue, the MoR premium is cheaper than the compliance function you'd otherwise have to build.

6. **"Adyen is cheaper at scale, so it's the obvious enterprise pick."** — Interchange++ is genuinely more transparent and often cheaper at volume, but Adyen is not an MoR either, and there's "a minimum invoice depending on industry or business model." You're trading a headline rate for a compliance obligation and a volume floor.

7. **"Rotating a leaked key means immediate downtime."** — Dashboard rotation keeps both keys valid for up to 7 days. Roll it now, migrate gradually, watch the old key's request logs drop to zero, then expire it.

8. **"More webhook events means more resilience."** — Stripe explicitly recommends against subscribing to events you don't need: it "puts undue strain on your server." You get 16 endpoints; scope each one narrowly, return 2xx fast, and do the work on an async queue.

## Further Reading

1. **[Stripe — User roles](https://docs.stripe.com/get-started/account/teams/roles)** — the authoritative per-role permission lists; source for the key-minting/payout coupling above.
2. **[Stripe — API keys](https://docs.stripe.com/keys)** — key types, sandbox vs live, access policies, rotation and its 7-day grace period.
3. **[Stripe — Restricted API keys](https://docs.stripe.com/keys/restricted-api-keys)** — per-resource None/Read/Write permissions and API-side enforcement.
4. **[Stripe — Receive Stripe events in your webhook endpoint](https://docs.stripe.com/webhooks)** — raw-body requirement, signature scheme, duplicate handling, retries, ordering.
5. **[Stripe — Resolve webhook signature verification errors](https://docs.stripe.com/webhooks/signature)** — the byte-level failure modes and per-framework raw-body recipes.
6. **[Stripe — Fulfill orders](https://docs.stripe.com/checkout/fulfillment?payment-ui=stripe-hosted)** — why webhooks and not the redirect are required for fulfillment.
7. **[Stripe — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)** — `Idempotency-Key` semantics, 24-hour pruning, POST-only.
8. **[Stripe — Use Simulations to simulate Billing objects](https://docs.stripe.com/billing/testing/test-clocks)** — test clocks for subscription lifecycle testing.
9. **[Stripe — Register for sales tax, VAT, and GST](https://docs.stripe.com/tax/registering)** — "you're required to identify… you must then register with the tax authorities."
10. **[Stripe — File and remit](https://docs.stripe.com/tax/filing)** — "You must file and remit the tax you collect for every location where you're registered."
11. **[Stripe — Managed Payments](https://docs.stripe.com/payments/managed-payments)** — the MoR comparison table: Managed Payments → Stripe, other Stripe products → your business.
12. **[Stripe — How Managed Payments works](https://docs.stripe.com/payments/managed-payments/how-it-works)** and **[Tax compliance](https://docs.stripe.com/payments/managed-payments/tax-compliance)** — what Stripe assumes liability for, and the countries where it doesn't.
13. **[Stripe — Managed Payments eligibility](https://docs.stripe.com/payments/managed-payments/eligibility)** and **[pricing](https://support.stripe.com/questions/managed-payments-pricing)** — supported locations, product restrictions, and the 3.5% add-on fee.
14. **[Stripe — Pricing](https://stripe.com/pricing)** — 2.9% + 30¢, Billing 0.7%, Stripe Tax, dispute and payout fees.
15. **[Paddle — How Paddle is able to take on your VAT and tax responsibilities](https://www.paddle.com/help/start/intro-to-paddle/how-paddle-is-able-to-take-on-your-vat-and-tax-responsibilities)** — "reseller of your product… the 'seller on record'."
16. **[Paddle — Pricing](https://www.paddle.com/pricing)** — 5% + 50¢ per checkout transaction, all-inclusive.
17. **[Lemon Squeezy — Merchant of Record](https://www.lemonsqueezy.com/reporting/merchant-of-record)**, **[Pricing](https://www.lemonsqueezy.com/pricing)**, and **[2026 update](https://www.lemonsqueezy.com/blog/2026-update)** — MoR positioning, 5% + 50¢, and the migration into Stripe Managed Payments.
18. **[Polar — Merchant of Record](https://polar.sh/docs/merchant-of-record/introduction)** and **[Fees](https://polar.sh/docs/merchant-of-record/fees)** — "liable… as your reseller," built on Stripe, tiered 5% + 50¢ down to 3.4% + 30¢.
19. **[Adyen — Pricing](https://www.adyen.com/pricing)** and **[About](https://www.adyen.com/about)** — interchange++ model, minimum invoice, and its own acquiring licences.
20. **[PayPal Braintree — Fees](https://www.paypal.com/us/enterprise/paypal-braintree-fees)** — 2.89% + $0.29 USD for cards and third-party wallets.
