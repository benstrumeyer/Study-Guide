# Reconciliation and Billing Architecture
> Your database and the provider will disagree eventually — the whole system is designed around that fact, not around preventing it.

**Tier:** 10/10 - Billing Architect | **Lesson handle:** `reconciliation-and-architecture`

## Intuition

Nine lessons in, you've built the pieces: provider objects, pricing, lifecycle, entitlements, proration, webhooks, dunning, usage. Each one assumed the others were working correctly. This lesson removes that assumption.

Here's the uncomfortable truth about billing systems: your database and the provider's database are two independent sources of truth that are supposed to agree, kept in sync by a network, a queue, and code you wrote. Every one of those can fail. A webhook gets dropped by a proxy timeout. A deploy happens mid-event. Someone issues a refund from the provider's dashboard instead of your app, bypassing your code entirely. Your database migration silently drops a column your webhook handler needed.

None of these are exotic failures. They are the normal operating condition of any system that has been running for more than a few months at more than trivial scale. A billing architecture that assumes "the sync will always work" is not really an architecture — it's a hope. A billing architecture that assumes "the sync will drift, and here is how we detect and correct that" is the real thing.

This lesson is about designing for the drift: reconciliation as a standing process, not a one-time fix; refunds and credits as first-class flows, not afterthoughts; tax as a real system boundary you must acknowledge even if you don't build it yourself; and then — because this is the last rung — pulling all nine previous lessons into one coherent picture of what a production billing system actually looks like end to end.

## What's actually happening

### Why drift is guaranteed, not just possible

Go back to Lesson 2's provider boundary: the provider owns money-truth. Your database holds a *derived copy* of billing state — plan, status, entitlements — that you update in response to events (Lesson 7) or API responses (Lesson 6). Any derived copy can go stale relative to its source. The question was never "will these ever disagree," it was "how do we notice and fix it when they do."

Concretely, drift happens through:

- **Missed or delayed webhooks.** Even with retries (Lesson 7), a webhook can be delivered late, or — in provider outages or misconfiguration — never delivered at all. Your DB doesn't know an event happened until it processes the event.
- **Out-of-band changes.** Someone on your team issues a refund, cancels a subscription, or edits a customer directly in the provider's dashboard. No webhook handler bug here — your code did exactly what it was supposed to. The problem is the change didn't originate in your app, so nothing prompted your DB to update — except the webhook that dashboard action itself fires, which brings you back to the same reliability question.
- **Handler bugs.** A webhook handler that silently swallows an exception, an idempotency key collision that suppresses a legitimate update, a schema change that breaks deserialization for one event type. These fail quietly — no alert, no crash the user sees, just a database that's slightly wrong.
- **Partial failures in multi-step operations.** You update your DB, then call the provider — and the network call times out. Did it succeed on the provider's end or not? You don't know without checking.
- **Provider-side data corrections.** Providers occasionally correct their own records (chargeback reversals, fraud reviews) that generate events you must handle correctly or drift again.

None of these are rare edge cases you can engineer away entirely. You can reduce their frequency (better handlers, better idempotency, better monitoring) but you cannot get their probability to zero over a long enough time horizon. So the design goal shifts: not "prevent all drift" but "bound how long drift can persist undetected and make correction cheap."

> **Common misconception:** "If our webhook handler is idempotent and never crashes, we don't need reconciliation." Idempotency protects you from processing the *same* event twice, and crash-safety protects you from losing work mid-handler. Neither protects you from an event that was never delivered, a manual change that never fired the event you expect, or a bug that processes an event *incorrectly* rather than not at all. Reconciliation is a separate, independent safety net — it catches classes of failure that good webhook hygiene cannot.

### Reconciliation as a standing process

Reconciliation means periodically comparing your database's billing state against the provider's actual state and correcting mismatches. It is not a debugging technique you reach for during an incident — it is a scheduled job that runs continuously, the same way you'd run a data-integrity check on any system holding a derived copy of someone else's truth.

A minimal reconciliation job does three things:

1. **Pull current state from the provider** for a batch of subscriptions/customers — status, current period, plan, next invoice date.
2. **Compare against your database's corresponding rows.**
3. **On mismatch: log it, alert if severity warrants, and reconcile** — typically by treating the provider as authoritative and updating your DB, since Lesson 2 established the provider owns money-truth. (The exception: reconciling entitlements *derived* from plan, which is your business logic, not the provider's.)

```mermaid
flowchart TD
    A[Scheduled reconciliation job runs] --> B[Fetch batch of subscriptions from provider]
    B --> C[Fetch matching rows from your DB]
    C --> D{States match?}
    D -->|Yes| E[No action, mark checked]
    D -->|No| F{Which field diverged?}
    F -->|Status or plan| G[Provider wins: update DB to match provider]
    F -->|Entitlement flag| H[Recompute from provider's plan per Lesson 5 rules]
    G --> I[Log the correction with before/after + event context]
    H --> I
    I --> J{Correction rate above threshold?}
    J -->|Yes| K[Page on-call: something upstream is systematically broken]
    J -->|No| L[Routine drift, no page]
```
**A reconciliation job doesn't just fix rows — it measures your webhook pipeline's health by how often it has to.**

The threshold check in that last diamond is the part teams skip and then regret. A reconciliation job that silently fixes a handful of mismatches every night looks like it's "working." But if the correction rate creeps up, that's a leading indicator that something in your webhook pipeline is degrading — a deploy that broke a handler, a provider API version change, a queue backing up — long before anyone notices from customer complaints. Track the correction count as a metric, not just a side effect.

Scope reconciliation to what's cheap to check often (subscription status, plan ID) and run deeper checks (full invoice history, usage totals) less frequently. Full historical reconciliation against every invoice ever issued is expensive and rarely necessary — recent activity is where drift concentrates, because that's where recent code changes and recent webhook traffic live.

### Refunds and credits

Refunds and credits are where reconciliation stops being theoretical and starts being about money moving backward — and they interact with entitlements and invoices in ways that are easy to get wrong.

**Refund** — money is returned to the customer's payment method. This happens on the provider side (that's who touched the card) and, like every other money event, should reach your system as a webhook, not as something your app "decides" and pushes outward in isolation. Even when *you* initiate a refund through your app's admin panel by calling the provider's API, you still want the resulting event to be what actually updates your DB — so that a refund issued from the provider's dashboard by a support rep updates your DB the exact same way a refund issued through your app does. One code path, one source of truth, regardless of where the refund was initiated.

**Credit** — an amount applied to the customer's balance with the provider, to be consumed against a future invoice, rather than returned to a card. Credits are how you typically handle "we owe you something but don't want to touch the payment rail" — service outages, goodwill gestures, downgrade true-ups.

The question that trips people up: **does a refund revoke entitlements?** There's no universal answer — it's a product decision — but you have to make it explicitly rather than let it fall out of whatever your webhook handler happens to do:

| Scenario | Typical entitlement handling | Why |
|---|---|---|
| Full refund, subscription also canceled | Revoke immediately | Customer isn't paying going forward; access should track that, mirroring normal cancellation |
| Partial refund (goodwill, billing error), subscription stays active | No entitlement change | They're still a paying customer for the current/next period |
| Refund tied to a dispute/chargeback | Revoke, likely with account-level flag | Chargebacks often indicate payment method fraud, not just a billing disagreement |
| Credit issued | No entitlement change | Nothing was taken away — it's a future-invoice offset |

The chargeback row deserves its own note: a chargeback is not a normal refund. It's the customer's bank forcibly reversing the charge, usually accompanied by a fee to you, and it can arrive well after the entitlement period it covered has ended. Your reconciliation and refund-handling logic needs to treat "dispute opened," "dispute lost," and "dispute won" as distinct events, because they have different implications for whether you keep, revoke, or never granted the entitlement in question. Don't fabricate specifics about how any one provider structures these events — the point to internalize is that chargebacks are a different event class from voluntary refunds, and your handler code should treat them as such rather than reusing refund logic wholesale.

### Tax and VAT — existence, not implementation

This lesson will not teach you tax rates, thresholds, or jurisdiction rules — those change by law, vary by region, and any specific number given here would be exactly the kind of fabricated detail this guide avoids. What you need at the architecture level is narrower and more durable: **knowing that tax is a real system boundary that touches your billing design, even before you've decided how to solve it.**

A few structural facts that hold regardless of jurisdiction or provider specifics:

- **Tax calculation typically needs to happen at invoice-generation time**, not at subscription-creation time, because it depends on the customer's current location/status and the amount actually being billed — both of which can change between when a subscription is created and when each invoice is generated.
- **Tax-inclusive vs tax-exclusive pricing is a decision that ripples into your pricing-page and price-object design** (Lesson 3) — whether the price shown to a customer already contains tax or has it added at checkout is a product and legal decision, not a billing implementation detail you can bolt on later.
- **Providers commonly offer tax calculation as an add-on capability** rather than something bundled automatically into every invoice — meaning "we use a Stripe-shaped provider" does not by itself mean "tax is handled." It's a separate system you opt into and configure, with its own registration/nexus obligations that are legal, not technical.
- **Tax remittance (actually paying collected tax to the correct authority) is typically a separate concern from tax calculation** (computing the correct amount to charge). A provider or add-on service may help with calculation and even remittance, but *whether you owe tax in a given jurisdiction at all* is a legal determination, not something inferable from your codebase.

The architectural takeaway: leave a seat at the table for tax. Your invoice data model should have a place for tax line items and a tax identifier on the customer (many B2B contexts need to capture a VAT/tax ID). Your reconciliation process should include tax amounts when comparing invoice totals, not just the subtotal. Beyond that, treat tax as "consult someone who owns this" territory, same as you would for financial or legal compliance generally — not as a feature you casually build the way you'd build proration.

### Holding the whole system as one design

Here's the full picture, all ten lessons as one architecture:

```mermaid
graph TD
    subgraph Provider["Provider (money-truth) — Lesson 2"]
        P1[Customers]
        P2[Prices — Lesson 3]
        P3[Subscriptions — Lesson 4]
        P4[Invoices — Lesson 4, 6]
    end

    subgraph YourApp["Your application"]
        A1[Your DB: mirrored subscription state]
        A2[Entitlements — Lesson 5]
        A3[Usage event store — Lesson 9]
        A4[Webhook handler — Lesson 7]
        A5[Dunning state — Lesson 8]
        A6[Reconciliation job — this lesson]
    end

    P3 -- "webhook events, at-least-once" --> A4
    A4 -- "idempotent writes" --> A1
    A4 -- "recompute" --> A2
    A4 -- "recompute" --> A5
    A3 -- "aggregated usage reported" --> P4
    A1 -- "periodic compare" --> A6
    P3 -- "periodic pull" --> A6
    A6 -- "corrections" --> A1
    A2 -- "gates" --> App[Feature access in your product]
```
**Money-truth flows one direction from the provider through webhooks; your DB is a correctable mirror, never the source.**

Read that diagram as the summary of everything this guide has built toward. Every arrow into `A1` (your DB) originates from the provider, either via webhook (fast path) or reconciliation (safety net). Nothing in your application should be treated as more authoritative about billing state than the provider — your DB's job is to be a fast, locally-queryable, *correctable* mirror of that truth, plus the business logic (entitlements) that's genuinely yours to own.

The single sentence that ties the whole guide together: **a subscription billing system is not "call the API and store the response" — it's an ongoing, self-correcting synchronization between your application and a financial system of record, and every lesson in this ladder is a piece of keeping that synchronization honest.**

## The workflow (copy this)

A reconciliation and drift-handling checklist to design or audit a billing system against:

1. **Identify every field in your DB that is a copy of provider state** (subscription status, plan ID, period dates, payment method status). List them explicitly — you can't reconcile what you haven't enumerated.
2. **For each field, confirm there's a webhook event that updates it.** If a field can change on the provider side with no corresponding event reaching your handler, that's a gap — either subscribe to more events or accept that field will only ever be corrected by reconciliation.
3. **Build a scheduled reconciliation job** that pulls provider state for active subscriptions and diffs against your DB. Start with a manageable scope (status + plan) before expanding to deeper checks.
4. **Decide, per field, what "provider wins" means in code** — usually a straight overwrite, but for entitlements, a recompute through your own derivation logic (Lesson 5), not a raw copy.
5. **Log every correction with enough context to diagnose why it happened** (which webhook should have caught this, when it last succeeded, what the diff was). A correction with no diagnostic trail teaches you nothing the second time it happens.
6. **Alert on correction-rate anomalies**, not just on individual corrections — a steady trickle is normal, a spike is a signal.
7. **Route all refunds through one code path** regardless of where they're initiated (your admin UI or the provider's dashboard) — the webhook the refund fires is that path.
8. **Write down your entitlement-on-refund policy explicitly** (see the table above) rather than letting it be implicit in handler code someone wrote for a different reason.
9. **Confirm your invoice data model has room for tax line items and a customer tax ID**, and confirm someone with legal/financial authority — not engineering judgment alone — has signed off on where and how tax is calculated.
10. **Draw your own version of the system diagram above** for your actual stack, and check every arrow points the direction money-truth should flow: from provider, into your DB, never the reverse.

## Produce the artifact

Produce a **one-page "Billing System Map"** for a hypothetical (or real) product, containing:

1. A short table listing every piece of billing state you'd store locally, each row noting: the field, which webhook event(s) update it, and what "reconcile" means for that field (overwrite vs. recompute).
2. A one-paragraph refund/entitlement policy, written the way you'd write it for a teammate who has to implement it — decisive, not hedged.
3. One sentence stating your tax posture: whether tax calculation is out of scope for v1, delegated to a provider add-on, or handled by a dedicated service — and who owns that decision.
4. A redrawn version of the system diagram from this lesson, adapted to your actual provider and stack (swap in real service/table names).

This artifact is deliberately the same shape as something you'd actually put in a design doc before building a real billing system — that's the point of the ladder ending here.

## Pitfalls

- **Treating reconciliation as a one-time backfill script instead of a standing job.** Drift doesn't stop after the first cleanup; it's continuous, so detection has to be continuous too.
- **Making your DB authoritative "just this once" for convenience.** The moment your app writes a subscription status directly to your DB without it flowing from a provider event, you've created a second source of truth, and now reconciliation has to guess which one is right.
- **Silent reconciliation with no alerting.** A job that quietly fixes things every night hides the exact signal (rising correction rate) that would tell you your webhook pipeline is degrading.
- **Refund logic that lives only in your app's admin panel**, so a refund issued from the provider's dashboard doesn't trigger your entitlement logic at all. Always drive off the webhook, not the button.
- **No explicit policy on refund-vs-entitlement**, leaving it to whatever a webhook handler happens to do, discovered only when a customer asks "why do I still have access after my refund" or the opposite.
- **Assuming a Stripe-shaped provider "does tax for you."** Tax calculation is commonly a separate, opt-in capability, and remittance obligations are a legal question no provider answers for you automatically.
- **Building deep reconciliation (every invoice, forever) before shipping shallow reconciliation (current subscription state).** Start where drift is cheapest to check and most consequential — active subscriptions — and expand from there.
- **Forgetting that chargebacks are not refunds** and reusing refund-handling code for them, missing the dispute-lifecycle events and fee implications that come with a chargeback.

## Terms used

- **Reconciliation** — the process of comparing your local billing state against the provider's actual state and correcting mismatches.
- **Drift** — the accumulated divergence between your database's billing state and the provider's true state.
- **Money-truth** — the principle (Lesson 2) that the provider, not your database, is authoritative for what has actually been charged, refunded, or is owed.
- **Refund** — money returned to a customer's original payment method.
- **Credit** — a balance applied to a customer's account with the provider, consumed against future invoices rather than returned to a payment method.
- **Chargeback / dispute** — a forced reversal of a charge initiated by the customer's bank, distinct from a voluntary refund, with its own event lifecycle and often an associated fee.
- **Tax-inclusive / tax-exclusive pricing** — whether a displayed price already contains tax or has tax added at checkout.
- **Nexus** — the legal concept (not defined further here — a legal, not engineering, determination) governing whether a business owes tax in a given jurisdiction.
- **Correction rate** — the frequency at which a reconciliation job finds and fixes mismatches; used as a health signal for the webhook pipeline.
- **System of record** — the single authoritative source for a given piece of data; for money, that's the provider, not your application database.

## Going deeper

- Read your provider's documentation on reconciliation, refunds, and disputes directly rather than relying on secondhand summaries — this is exactly the kind of jurisdiction- and provider-specific detail that goes stale and that this lesson deliberately avoided fabricating.
- Look at how your provider represents balance/credit objects versus refund objects in their API reference, since the two are commonly modeled quite differently even though both feel like "the customer gets money back."
- If your product has any international customers, read up on the general concept of tax nexus and marketplace-facilitator rules before assuming your provider's tax add-on (if any) covers your exposure — this is worth a conversation with someone who owns tax/legal, not just documentation reading.
- Revisit Lesson 7 (Webhooks and Idempotency) alongside this lesson — reconciliation is the second half of the reliability story that webhooks start.

## Check yourself

<details>
<summary>Q1. Why can't idempotent, crash-safe webhook handlers alone guarantee your DB never drifts from the provider?</summary>

Idempotency and crash-safety protect against processing the same event twice or losing work mid-handler — but they can't protect against an event that was never delivered at all, a manual change made directly in the provider's dashboard that doesn't reach your handler correctly, or a handler bug that processes an event but writes the wrong result. Reconciliation is a separate, independent check that catches these failure modes.
</details>

<details>
<summary>Q2. A customer gets a partial goodwill refund but keeps their subscription active. Should their entitlements change? What about a customer whose subscription is fully refunded and canceled?</summary>

No entitlement change for the partial goodwill refund — they're still an active, paying customer for the current period; the refund was a billing correction, not a cancellation. For the full refund with cancellation, entitlements should be revoked, the same as any other cancellation, since they're no longer a paying customer going forward.
</details>

<details>
<summary>Q3. Why should tax calculation typically happen at invoice-generation time rather than at subscription-creation time?</summary>

Tax depends on the customer's current status/location and the actual amount being billed, both of which can change between when a subscription is first created and when each individual invoice is generated later. Calculating tax once at creation and never revisiting it would produce stale, potentially wrong amounts on later invoices.
</details>

<details>
<summary>Q4. What does a rising correction rate from your reconciliation job most likely indicate, and why should you alert on it rather than let the job just quietly fix things?</summary>

A rising correction rate is a leading indicator that something upstream — a webhook handler, a recent deploy, a provider API change, a backed-up queue — is systematically failing to keep your DB in sync. If the job silently fixes mismatches without surfacing the rate as a metric, you lose that early warning and only find out about the underlying problem later, likely from a customer complaint or a bigger incident.
</details>

<details>
<summary>Q5. Why should a refund initiated from your app's admin panel and a refund initiated from the provider's dashboard both update your database through the same code path?</summary>

Because the provider, not your app, is the source of money-truth — if your app updates its DB directly when it initiates a refund but relies on nothing when a refund happens elsewhere (like the provider dashboard), you've created two divergent paths with inconsistent behavior. Driving both off the same webhook event ensures your DB reflects reality regardless of where the refund actually originated.
</details>

## TL;DR

- Your database is a derived, correctable **mirror** of the provider's billing state — never treat it as equally authoritative.
- **Drift is guaranteed**, not just possible: missed webhooks, out-of-band dashboard changes, handler bugs, and partial failures all produce it over time, no matter how careful your code is.
- **Reconciliation is a standing scheduled job**, not a one-time fix — pull provider state, diff against your DB, and let the provider win on overwrite, or recompute (for entitlements) rather than raw-copy.
- Track **correction rate as a health metric** — a spike means your webhook pipeline is degrading, not just that reconciliation is "doing its job."
- **Route all refunds through one webhook-driven code path**, regardless of whether they're initiated in your app or the provider's dashboard.
- **Decide your refund-to-entitlement policy explicitly** — full refund + cancellation typically revokes access; partial goodwill refunds typically don't.
- **Chargebacks are not refunds** — they have their own dispute lifecycle and often a fee; don't reuse refund-handling code for them.
- **Tax is a real architectural boundary**, not a feature to bolt on — leave room in your data model for tax line items and customer tax IDs, but treat rates, nexus, and remittance as legal questions, not engineering ones.
- The whole guide's throughline: **money-truth flows one direction, from the provider through webhooks (and reconciliation as the backstop) into your application** — everything you built in Lessons 1-9 is a piece of keeping that flow honest.
