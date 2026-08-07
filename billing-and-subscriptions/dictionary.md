# Billing & Subscriptions — Dictionary

**3-D Secure** — A card-network authentication protocol (e.g. Visa's "Verified by Visa") that redirects the customer to their bank to confirm a payment, usually via a one-time code or app approval. It's the mechanism issuers use to satisfy SCA requirements and shift fraud liability away from the merchant.

**active** — Subscription state meaning the customer is currently paid up and entitled to the plan's features. The "happy path" state most billing logic optimizes for.

**aggregation window** — The time bucket (e.g. hourly, daily, monthly) over which raw usage events are summed before being turned into a billable quantity. Choosing the window size is a tradeoff between billing accuracy and processing cost.

**API key** — A secret credential used to authenticate server-to-server calls to the billing provider's API. Typically comes in a test-mode and live-mode pair, and must never be exposed client-side.

**arrears billing** — Billing for usage after it happens (bill at the end of the period for what was consumed during it), as opposed to billing in advance. Standard for usage-based and metered pricing since the quantity isn't known until the period closes.

**at-least-once delivery** — The delivery guarantee most webhook systems offer: an event may be delivered more than once (due to retries after timeouts or non-2xx responses), but never zero times if the provider's own send succeeded. This is why idempotent handlers are mandatory, not optional.

**billing anchor** — The reference date used to calculate when a subscription's periods start and renew (e.g. "the 15th of each month"). It can differ from the subscription's creation date, especially after plan changes or trials.

**billing cycle** — One iteration of a subscription's billing interval — the span from one invoice/charge to the next.

**billing interval** — The cadence at which a subscription recurs and is invoiced (e.g. monthly, annually, weekly).

**charge** — A specific attempt to move money (capture funds from a payment method). An invoice is settled by one or more charges; a charge can succeed, fail, or be disputed.

**coupon** — A provider-side object defining a discount (percent-off or amount-off, one-time or repeating) that can be applied to a subscription or invoice.

**credit note** — A record that reduces the amount a customer owes or is owed, issued against an invoice — used for corrections, partial refunds, or goodwill credits without literally reversing the original charge.

**currency** — The ISO currency code (e.g. USD, EUR) a price, invoice, or charge is denominated in. Subscriptions are generally locked to a single currency; multi-currency support typically means separate price objects per currency, not on-the-fly conversion.

**customer** — The provider-side record representing a person or account being billed — holds payment methods, subscriptions, invoices, and billing metadata. Almost always needs to be linked to a row in your own database via an external ID, since the provider's customer ID is not your primary key.

**decline code** — A machine-readable reason a charge attempt failed at the card network or issuer (e.g. insufficient funds, expired card, do not honor). Distinguishing decline codes matters because some are retryable (temporary) and some aren't (permanent — retrying just annoys the customer and burns retry budget).

**discount** — The applied effect of a coupon (or promotion) on an invoice or subscription — the actual amount subtracted, as opposed to the coupon definition itself.

**downgrade** — A plan change that reduces price or entitlements. Often deliberately scheduled for the end of the current period rather than applied immediately, to avoid mid-cycle refund complexity and because taking away access instantly is a worse UX than adding it instantly.

**draft invoice** — An invoice that has been created but not yet finalized — line items can still be added or edited. Nothing is owed yet; it's a staging state.

**drift detection** — The practice of periodically comparing your database's view of a subscription/entitlement against the provider's actual state to catch cases where the two have silently diverged (a missed webhook, a manual dashboard edit, a bug).

**dunning** — The automated process of retrying failed payments and communicating with the customer (emails, in-app banners) to recover a subscription before it lapses into cancellation.

**entitlements** — The set of features, limits, or access rights a customer actually has, derived from their current plan and subscription state. Entitlements are a projection your app computes and caches — they are not the plan or subscription object itself.

**event-driven** — An architecture style where the billing provider notifies your system of state changes (payment succeeded, subscription canceled) via asynchronous events rather than you polling for state. Webhooks are the delivery mechanism.

**feature flag** — A boolean or graded switch in your app that gates a feature. Entitlement checks are often implemented as feature flags derived from plan/subscription state, but feature flags are a more general mechanism (also used for rollout/experimentation) than billing alone.

**flat pricing** — A pricing model with a single fixed price per billing interval regardless of usage or seat count. Simplest model to reason about and reconcile.

**grace period** — A window after a payment fails during which the customer keeps access (or reduced access) while dunning retries run, before the subscription is actually canceled or downgraded.

**graduated tier** — A tiered pricing structure where usage is priced progressively: the first N units are billed at one rate, the next N at another rate, and so on — similar to income tax brackets. Contrast with volume tier, where the entire quantity is billed at the rate of the tier it lands in.

**high-water mark** — For usage that can fluctuate up and down within a period (e.g. active seats added and removed), billing based on the peak value observed during the period rather than the value at any single point in time or a sum of events.

**hybrid pricing** — A pricing model that combines a fixed base charge (flat or per-seat) with a variable usage-based component on top — e.g. a base platform fee plus metered overage.

**idempotency key** — A unique value the caller attaches to a request (e.g. "create this charge") so that if the request is retried — by the client, a proxy, or a flaky network — the provider recognizes the duplicate and returns the original result instead of performing the action twice.

**idempotent handler** — A webhook or API handler written so that processing the same event/request multiple times produces the same end state as processing it once. Required because of at-least-once delivery.

**immutable price** — The convention that a price object, once created and used, is never edited in place — changing an amount means creating a new price object and pointing new subscriptions at it. This keeps historical invoices and existing subscriptions stable and auditable.

**incomplete** — Subscription state meaning the subscription was created but its first payment hasn't succeeded yet (e.g. requires additional authentication like 3-D Secure). Not yet entitled to plan features.

**invoice** — A billing document listing line items, totals, and tax owed for a period — the thing that actually gets paid. A subscription generates invoices on each billing cycle.

**invoice lifecycle** — The sequence of states an invoice moves through: draft → open (finalized, awaiting payment) → paid, or open → void / uncollectible if payment isn't collected.

**ledger** — An append-only record of every financial event (charges, refunds, credits, adjustments) for a customer or account, used as the authoritative history for accounting and reconciliation — distinct from the current-state view (e.g. "balance") which is derived from it.

**metered billing** — A usage-based pricing implementation where the customer or your system reports discrete usage events (API calls, minutes, GB) to the provider, which aggregates them and bills accordingly at period end.

**one-time charge** — A single, non-recurring payment, as opposed to a subscription. Used for setup fees, one-off purchases, or add-ons that aren't part of the recurring plan.

**out-of-order delivery** — The webhook reality that events are not guaranteed to arrive in the order they occurred (a "payment failed" event can arrive after a later "payment succeeded" event). Handlers must use event timestamps or object state, not arrival order, to decide what's current.

**past_due** — Subscription state meaning a renewal payment failed but the subscription hasn't been canceled yet — usually while dunning retries are in progress.

**paused** — Subscription state meaning billing is temporarily suspended without canceling the subscription outright — no invoices are generated, and it can be resumed later.

**payment intent** — A provider object that tracks a single payment attempt through its full lifecycle (created, requires authentication, processing, succeeded, failed), including any steps like 3-D Secure needed to complete it. Introduced by modern providers to handle SCA properly.

**payment method** — A stored, tokenized representation of how a customer pays (a card, bank account, wallet). Tokenized so your systems never touch or store the raw card number, which is the whole point of staying out of PCI scope.

**PCI scope** — The set of systems that fall under PCI-DSS compliance requirements because they touch, store, or transmit raw cardholder data. Using a provider's hosted fields/tokenization keeps your own servers out of scope — the moment raw card numbers pass through your backend, you're in scope.

**per-seat pricing** — A pricing model where the price scales with the number of users/seats provisioned, typically billed as quantity × unit price per interval.

**plan** — The commonly-used umbrella term for "what a customer is subscribed to" — in practice this maps to a product + price combination in most providers; "plan" often survives as a legacy/customer-facing term even after the provider's API has split it into separate product and price objects.

**price object** — The provider-side record defining how much a product costs: amount, currency, billing interval, and pricing model (flat, per-unit, tiered). A product can have multiple price objects (e.g. monthly vs. annual).

**processed-events table** — A table in your own database that records the IDs of webhook events already handled, checked before processing a new event — the standard mechanism for making webhook handling idempotent in practice.

**product** — The provider-side record representing what's being sold at a conceptual level (e.g. "Pro Plan"), separate from its price(s). One product can have several prices attached (monthly, annual, different currencies).

**proration** — Calculating a partial charge or credit when a subscription changes mid-cycle (upgrade, downgrade, quantity change) so the customer is billed only for the portion of the period at each price, rather than the full old or new amount.

**provider boundary** — The dividing line between what the payment provider (e.g. a Stripe-shaped API) owns and manages — cards, compliance, charge execution — and what your own system owns — user identity, entitlements, product logic. Almost every billing bug traces back to confusion about which side of this boundary a piece of state actually lives on.

**quota** — A numeric usage limit tied to a plan (e.g. "10,000 API calls/month"), enforced by your app and typically reset each billing period.

**recurring revenue** — Revenue that repeats on a predictable cadence because it comes from active subscriptions, as opposed to one-time charges — the basis for metrics like MRR/ARR.

**reconciliation** — The ongoing process of comparing your database's billing/entitlement state against the provider's actual records and fixing discrepancies — necessary because webhooks can be missed, delayed, or mishandled, so the two stores can drift apart even with correct code.

**refund** — Returning some or all of a previously captured charge to the customer's payment method. Distinct from a credit note, which adjusts what's owed without necessarily reversing an actual charge.

**renewal** — The automatic creation of a new invoice/charge at the start of a new billing cycle for an active subscription.

**retry schedule** — The sequence of timed attempts a dunning system makes to retry a failed payment (e.g. day 1, day 3, day 7) before giving up and canceling the subscription.

**scheduled change** — A plan or quantity change queued to take effect at a future point (typically the start of the next billing period) rather than immediately — the usual pattern for downgrades.

**SCA (Strong Customer Authentication)** — A regulatory requirement (notably under EU PSD2) that online payments include multi-factor authentication of the customer, typically satisfied via 3-D Secure. Affects how payment intents must be built for European customers.

**signature verification** — Validating that an incoming webhook request actually came from the provider (and wasn't forged or tampered with) by checking a cryptographic signature the provider includes in the request headers against a shared secret.

**source of truth** — The system whose state is authoritative when your database and the provider's records disagree. For billing, the provider is generally the source of truth for payment/subscription state; your database is the source of truth for everything else about the customer — mixing this up is a common design mistake.

**subscription** — The provider-side object representing a customer's ongoing commitment to a price, which drives recurring invoice generation on a billing interval until canceled.

**subscription state** — The current lifecycle status of a subscription (e.g. trialing, active, past_due, incomplete, paused, canceled) that determines what invoicing and entitlement behavior applies.

**tax** — Amount owed to a government on a sale, calculated based on jurisdiction, product type, and customer location/status — added to invoices, often via a dedicated tax-calculation service since correct tax logic is jurisdiction-heavy and easy to get wrong.

**test mode** — An isolated environment in the billing provider where API keys, customers, and charges are fake — no real money moves — used for development and testing without a separate account.

**tiered pricing** — A pricing model where the unit price depends on the quantity consumed, split into ranges ("tiers") — implemented as either graduated or volume tiers.

**trial period** — A defined span at the start of a subscription during which the customer has access without being charged, after which billing begins automatically unless canceled.

**trialing** — Subscription state meaning the customer is inside their trial period — entitled to plan features but not yet billed.

**two-truths drift** — The general failure mode where your database's record of a subscription/entitlement and the provider's actual record disagree, usually due to a missed or mishandled webhook — the root problem reconciliation and drift detection exist to catch.

**uncollectible** — Invoice state meaning payment was pursued through the full dunning/retry process and failed — the invoice is written off rather than left open indefinitely.

**upgrade** — A plan change that increases price or entitlements, typically applied immediately (often with proration) since giving the customer more access right away is low-risk.

**usage-based pricing** — A pricing model where the amount billed is a function of measured consumption (API calls, GB transferred, minutes used) rather than a fixed fee.

**usage event** — A single reported record of consumption (e.g. "1 API call at 14:03:02") sent to the provider or your own metering system, which gets aggregated into a billable quantity.

**VAT (Value-Added Tax)** — A consumption tax used in the EU and many other countries, collected at each stage of a supply chain and ultimately borne by the end customer — relevant to billing because rates vary by country and product category, and B2B vs. B2C treatment differs (e.g. reverse charge for validated business customers).

**void invoice** — An invoice that is canceled before being paid — no money changes hands and it's excluded from revenue, distinct from a refund which reverses a completed payment.

**volume tier** — A tiered pricing structure where the entire quantity is billed at the single unit rate of whichever tier the total quantity falls into (unlike graduated tiers, where only the portion within each tier is billed at that tier's rate).

**webhook** — An HTTP callback the billing provider sends to your server when an event happens (payment succeeded, subscription updated) — the primary mechanism for keeping your system in sync with provider-side state changes.

**cancel at period end** — A cancellation mode where the subscription is marked to end at the close of the current billing cycle rather than immediately — the customer keeps access (and isn't refunded) for the period already paid for.

**canceled** — Subscription state meaning the subscription has ended and the customer is no longer entitled to plan features (barring any grace period already granted).

**involuntary churn** — Subscription loss caused by payment failure (expired card, insufficient funds) rather than the customer choosing to leave — the type dunning is specifically built to reduce.

**voluntary churn** — Subscription loss caused by the customer actively choosing to cancel, as opposed to a failed payment.

**open invoice** — Invoice state meaning it has been finalized (line items locked) and is awaiting payment — the customer now actually owes this amount.

**live mode** — The production environment in the billing provider where API keys, customers, and charges are real and money actually moves.
