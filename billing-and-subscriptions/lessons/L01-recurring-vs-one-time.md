# Recurring vs One-Time
> A subscription doesn't sell a thing — it sells the right to keep using a thing, for as long as money keeps arriving.

**Tier:** 1/10 - Access Grantor | **Lesson handle:** `recurring-vs-one-time`

## Intuition

Picture two vending machines standing side by side.

The first one is ordinary: you insert money, it drops a candy bar, the transaction is over. The machine doesn't know you. It doesn't care if you come back. Money moved, an object moved, done. This is a **one-time purchase**. It's a single event with a beginning and an end that happen in the same instant.

The second machine is stranger. You insert money and it unlocks a door. Behind the door is a room full of candy you can eat from freely — but only as long as the light above the door stays green. Every month, if you don't insert more money, the light turns red and the door locks. You didn't buy candy. You bought **access to the room, for a period of time**, renewed on a schedule.

That's the entire conceptual leap this lesson exists to make: a subscription is not "a purchase that happens to repeat." It is a fundamentally different kind of thing being sold — **time-boxed access**, re-granted (or revoked) on a cadence, where the product of the business is really a *relationship with a clock* rather than an object.

Once you take that seriously, an enormous amount of what looks like "billing complexity" turns out to be logical consequences of one sentence: **access must track payment status, continuously, for as long as the relationship exists.** Everything in the rest of this guide — provider boundaries, proration, dunning, entitlements — is downstream of that sentence.

## What's actually happening

### The core distinction

| | One-time purchase | Subscription |
|---|---|---|
| What's sold | A thing (or a single act) | Access to a thing, over time |
| When is it "done" | At the moment of payment | Never, until cancelled — it's ongoing |
| Who initiates each payment | The buyer, explicitly, each time | The system, automatically, on a schedule |
| What triggers loss of access | Nothing — access, once granted, is permanent | A missed, failed, or cancelled payment |
| What state must exist between payments | None required | A durable record of "is this account currently entitled?" |
| Failure mode if you get it wrong | Refund the order | Silently let someone use a product they didn't pay for, or worse, silently lock out someone who did |

The right column is the whole reason this guide exists. Every row in that column implies infrastructure that a one-time-purchase system simply does not need.

### Why "recurring" forces new vocabulary

If you've only ever built a checkout flow, your mental model is probably: *user pays -> order created -> fulfil -> done.* A subscription breaks every part of that model:

- **There is no single "the payment."** There is a *stream* of payments, and the business has to reason about the stream, not any one event in it — did the third payment fail? Is this the customer's fourth month or fortieth? Are they in a trial that hasn't billed yet?
- **"Paid" is not a fact about the past, it's a state that decays.** A one-time purchase, once paid, stays paid forever. A subscription is "paid" only in the sense that its *current period* is covered — that fact literally has an expiry date built into it. This is the single biggest mental shift: think of subscription status not as a boolean you set once, but as a **lease that needs continual renewal**.
- **Access and payment are two different systems that must be kept in sync.** In a one-time purchase, granting access *is* the fulfilment step, so there's nothing to keep "in sync" — it happens once. In a subscription, access must be checked *continuously* against a payment state that changes on its own schedule, independent of anything the user does in your app. This is the seed of the two-truths / reconciliation problem that shows up over and over later in this guide (see Lessons 5 and 10) — for now, just notice that it exists.
- **Cancellation is a first-class event, not an absence of purchase.** With a one-time product, "not buying" and "cancelling" look the same — the customer simply doesn't come back. With a subscription, cancellation is an explicit state transition that has to be handled, because access was already granted and now has to be actively taken away (or scheduled to be taken away).

### The vocabulary that follows

Once you accept "selling access over time," a specific vocabulary becomes necessary — you'll meet the mechanics of each of these in later lessons, but you need the *words* now because they shape how you should read a pricing page or a contract before you ever open a provider dashboard.

- **Subscriber / Account** — the entity whose access is being tracked. Not necessarily one human; could be a company, a workspace, a household.
- **Plan (or Price)** — the offer: what's being granted, and the cadence and amount for renewing it. "Pro, $29/month" is a plan.
- **Billing cycle** — the recurring interval on which the subscriber is charged (monthly, annual, etc.). This is the "clock" from the vending-machine analogy.
- **Period (current period)** — the specific span of time *this* payment covers, e.g. "Jul 14 - Aug 14." Not the same as the billing cycle in the abstract — the period is one concrete instance of it.
- **Entitlement** — what the subscriber is actually allowed to do or access right now, derived from their plan and payment status. (Full treatment in Lesson 5 — for now, just know that "has a subscription" and "is entitled right now" are different claims.)
- **Renewal** — the automatic act of charging again to extend the period and keep entitlement alive.
- **Churn** — the event of a subscriber's access ending, either because they cancelled (voluntary churn) or because payment failed and was never recovered (involuntary churn — the subject of Lesson 8).
- **Grace period** — a window after a failed renewal during which access is *not yet* revoked, giving payment a chance to succeed on retry.

Notice the shape of this list: almost every term is either *about the clock* (cycle, period, renewal) or *about what the clock currently permits* (entitlement, grace period, churn). That's not a coincidence — it's the same idea from the intuition section, restated as engineering vocabulary.

```mermaid
flowchart TD
    A["One-time purchase"] --> B["Single event:\npay once -> access forever"]
    C["Subscription"] --> D["Ongoing relationship:\naccess = f(payment state, time)"]
    D --> E["Billing cycle\n(the clock)"]
    D --> F["Entitlement\n(what the clock currently permits)"]
    E --> G["Renewal succeeds\n-> period extends"]
    E --> H["Renewal fails\n-> grace period -> churn"]
    F -.derived from.-> E
```
**Takeaway: a one-time sale ends at payment; a subscription's payment state and granted access must be continuously derived from an ongoing clock.**

> **Common misconception:** "A subscription is just a one-time purchase on a timer — I'll build checkout, then add a cron job that charges the card again every 30 days." This is the trap almost everyone falls into on their first attempt, and it quietly reintroduces every problem this guide is about to spend nine more lessons solving. A naive recurring-charge cron job doesn't know what to do when a card is declined, doesn't track that a customer is *between* periods versus *lapsed*, doesn't handle someone changing plans mid-cycle, and has no concept of entitlement separate from "did the last charge succeed." Subscriptions aren't a scheduling feature bolted onto checkout — they're a different object model, which is exactly why a real payment provider gives you dedicated objects (customer, subscription, invoice) instead of just letting you replay a charge on a timer. That's the subject of Lesson 2.

### Why this matters before you touch any code

This lesson has no code in it on purpose. The workflow below is a thinking exercise, not an implementation step — because the single most expensive mistake in billing systems is architectural, made in the first hour, before any provider is chosen: treating a subscription's *state* as something you compute fresh each time from "did the last charge go through," instead of treating it as a durable thing that persists between charges and has its own lifecycle. Get the mental model right here, and every later lesson (proration, webhooks, dunning) is "add a feature to a clock." Get it wrong here, and every later lesson is "patch a special case into a checkout form."

## The workflow (copy this)

Use this as a translation exercise whenever you're handed a pricing page, a sales contract, or a vague feature request and need to figure out whether you're looking at a one-time sale or a subscription in disguise (they hide as each other more often than you'd expect).

1. **Ask: "What ends, and when?"**
   If the answer is "nothing — once they have it, they have it forever," it's one-time. If the answer is "access ends unless something renews it," it's recurring, no matter how it's billed.

2. **Ask: "Is there a clock, or just an event?"**
   A one-time purchase is a point on a timeline. A subscription is an interval that repeats. If you find yourself needing to say "per month" or "per year" to describe the price, you have a clock.

3. **Identify the period.** Don't accept "monthly" as sufficient — get the actual start and end of the *current* period you're reasoning about. This is the concrete instance of the abstract billing cycle, and almost every later bug in this guide (proration errors, wrong invoice dates, entitlement drift) traces back to conflating "the cycle" with "this period."

4. **Identify what "entitled" means, separate from "paid."** Write down, in one sentence, what the subscriber can *do* if entitled and can't do if not. If you can't write that sentence, you don't yet know what you're selling access to — go find out before building anything.

5. **Name the failure mode.** For a one-time purchase, ask "what if the payment fails" (answer: no order is created — trivial). For a subscription, ask "what if a *renewal* fails" — and notice this is a much harder question, because the subscriber already has access, granted from a previous successful period, and now you must decide what happens to it. Don't answer this yet (Lesson 8 does) — just confirm you've *noticed* the question exists.

6. **Only now, choose a billing model** (flat/seat/usage/hybrid — Lesson 3) and a provider (Lesson 2). Doing this first, before steps 1-5, is how teams end up hand-rolling a fragile cron-based charge loop instead of using a subscription object model built for exactly this problem.

```mermaid
flowchart TD
    Start["New offer to evaluate"] --> Q1{"Does access end\nwithout renewal?"}
    Q1 -->|No, permanent| OneTime["One-time purchase\nsimple order flow"]
    Q1 -->|Yes| Q2["Identify the period\n(start/end of current cycle)"]
    Q2 --> Q3["Write the entitlement sentence:\n'if paid, can do X; if not, cannot'"]
    Q3 --> Q4["Name the renewal-failure question\n(don't answer yet - Lesson 8)"]
    Q4 --> Choose["Now choose billing model + provider\n(Lessons 2-3)"]
```
**Takeaway: decide *what kind of thing* you're selling before you decide *how* to bill for it — the model dictates the architecture, not the other way around.**

## Produce the artifact

Take a real (or realistic) offer — your own product's pricing page, or one you know well (a streaming service, a SaaS tool, a gym) — and write a short **Access Statement** for it. This is the artifact this lesson produces, and you'll reuse the habit of writing one every time you meet a new pricing model in this guide.

Format (keep it to a paragraph or two, in plain language, no code):

```
Product: <name>
Sold as: one-time | recurring
If recurring:
  Billing cycle: <e.g. monthly, annual>
  Current period example: <e.g. "Jul 14 2026 - Aug 14 2026">
  Entitlement sentence: "If the account is [status], it can [do X];
                          if not, it cannot."
  Renewal-failure question (unanswered for now):
    "If the Aug 14 renewal fails, what happens to access on Aug 15?"
```

Example, filled in for a fictional product:

```
Product: FocusPad (a note-taking app)
Sold as: recurring
Billing cycle: monthly
Current period example: Jul 14 2026 - Aug 14 2026
Entitlement sentence: "If the account is on an active or trialing plan,
                        it can sync notes across devices and export to PDF;
                        if not, notes stay local-only and export is disabled."
Renewal-failure question (unanswered for now):
    "If the Aug 14 renewal fails, what happens to sync access on Aug 15 —
     revoke immediately, or hold for a grace period?"
```

Why this artifact matters: it forces you to separate three things that beginners conflate — *what's being sold*, *when the clock ticks*, and *what "entitled" concretely means* — before a single provider SDK enters the picture. Every later lesson in this guide assumes you can produce one of these in under five minutes for any offer you're handed.

## Pitfalls

- **Treating "subscription" as a payment-frequency label instead of an access model.** If your design doc says "we'll just charge the card every month," stop — that describes a cron job, not a subscription system. The question is never "how often do we charge," it's "how is access continuously derived from payment state."
- **Forgetting that access, once granted, has to be actively revoked.** One-time purchases never require a "take it away" code path. Subscriptions always do (cancellation, non-renewal, failed payment). Teams that build the "grant" path and never seriously design the "revoke" path end up giving away free access indefinitely when payments fail silently.
- **Conflating "billing cycle" (the abstract interval) with "period" (the concrete dates).** This looks pedantic here but causes real bugs later: proration math, invoice date math, and entitlement expiry all operate on the concrete period, not the abstract cycle name.
- **Assuming the subscriber is always a single end user.** "Subscriber" is deliberately a generic term — team plans, household plans, and API-key-based subscriptions all exist, and the entity holding the subscription is often not the entity using the product. Get this wrong and your entitlement checks end up hard-coded to "the logged-in user," which breaks the moment you sell a team plan.
- **Designing the happy path only.** Because a one-time purchase's failure mode is trivial (payment fails, no order — nothing to unwind), it's easy to carry that intuition into subscriptions and underestimate how much of the system exists purely to handle the *unhappy* paths of an ongoing relationship. Lessons 6-8 are almost entirely about this.

## Terms used

- **Subscriber / Account** — the entity whose access is tracked over time.
- **Plan / Price** — the specific offer: what's granted, at what cadence, for how much.
- **Billing cycle** — the abstract recurring interval (e.g. "monthly").
- **Period (current period)** — the concrete start/end dates of the span currently paid for.
- **Entitlement** — what an account may actually do right now, derived from plan + payment status (full treatment: Lesson 5).
- **Renewal** — the automatic recurring charge that extends the period.
- **Churn** — access ending, voluntarily (cancellation) or involuntarily (failed payment recovery — Lesson 8).
- **Grace period** — a window after a failed renewal before access is revoked.
- **Access Statement** — this lesson's artifact: a short plain-language description of what's sold, the cycle, and the entitlement rule.

## Going deeper

- Read your own product's (or a product you admire's) terms of service or cancellation policy — it's usually the most precise plain-language statement of the entitlement rule and grace period a company has actually committed to, and it's a good real-world Access Statement to reverse-engineer.
- Notice how many "one-time purchase" products are quietly recurring in disguise — game "seasons," annual "license renewals," domain registrations. Try writing Access Statements for a few; the exercise sharpens the eye you'll need for the rest of this guide.
- Keep an eye out, as you move through this guide, for every place a lesson says "the provider tracks X" — that's the provider boundary from Lesson 2, and it only makes sense once you've internalized that what's being tracked is a lease on access, not a receipt for a purchase.

## Check yourself

1. In your own words, what is the single sentence that explains why subscriptions need so much more infrastructure than one-time purchases?
2. What's the difference between a "billing cycle" and a "period," and why does the distinction matter?
3. Why is "revoke access" a first-class code path for subscriptions but not for one-time purchases?
4. A friend says: "I'll build a subscription by writing a cron job that charges the saved card every 30 days." What's the core problem with that plan, independent of which provider they use?
5. Write the entitlement sentence for a product you use that has a free tier and a paid tier.

<details>
<summary>Answers</summary>

1. Access must be continuously derived from an ongoing, decaying payment state ("a lease that needs continual renewal"), not granted once as a permanent fact — that single requirement is the source of nearly every later complexity (proration, webhooks, dunning, entitlements).
2. The billing cycle is the abstract recurring interval (e.g., "monthly"); the period is the concrete start/end date range of one specific instance of that cycle (e.g., "Jul 14 - Aug 14 2026"). Confusing them causes real bugs in proration and entitlement-expiry math because those calculations need actual dates, not an abstract cadence label.
3. One-time purchases never grant access before the payment is confirmed successful, so there's nothing to take back if something goes wrong later. Subscriptions grant access up front for a period and then must actively watch for the period ending or a renewal failing — meaning "take access away" is a code path that has to exist and be exercised regularly, not just a theoretical edge case.
4. A charge-on-a-timer cron job has no model of subscription *state* — it doesn't know what to do when a charge fails, can't distinguish "between periods" from "lapsed," has no way to represent a mid-cycle plan change, and conflates "did the last charge succeed" with entitlement. It's missing the durable, provider-managed subscription object model (Lesson 2) that's built specifically to handle these cases.
5. Answers will vary, but should follow the pattern: "If the account is [on the paid plan / active], it can [specific capability]; if not, it can only [reduced capability]." The exercise is testing whether the entitlement rule can be stated concretely, not whether any particular product is chosen.

</details>

## TL;DR

- A subscription sells **access over time**, not a thing — the product is a relationship with a clock.
- One-time purchases are single events (pay -> access forever); subscriptions are ongoing states (access = payment status, continuously re-evaluated).
- Key vocabulary: **billing cycle** (abstract interval) vs **period** (concrete current span), **entitlement** (what's allowed right now), **renewal**, **churn**, **grace period**.
- Access, once granted in a subscription, must have an explicit revoke path — this doesn't exist in one-time purchase systems and is easy to under-build.
- Don't conflate "charges repeat" with "it's a subscription system" — a cron job that replays a charge is not a subscription architecture; it's missing the durable state model providers exist to supply (Lesson 2).
- Before choosing a provider or pricing model, write an **Access Statement**: what's sold, the cycle, the concrete period, and one plain-language entitlement sentence.
- The renewal-failure question ("what happens to access when a renewal fails?") should be *named* now and *answered* later (Lesson 8) — don't skip naming it.
