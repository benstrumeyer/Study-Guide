# In-App Purchases and Subscriptions
> Digital goods and services generally must transact through the platform's own billing system, not a credit card form you built yourself.

**Tier:** 6/10 - Toll Collector | **Lesson handle:** `iap-and-subscriptions`

## Intuition

Imagine a mall where every store pays rent to the mall owner, and the mall owner also insists on running the only cash registers. You can sell whatever you want inside your store, but if the sale is a "digital good consumed inside the mall" — an upgrade, a subscription, extra lives — you have to ring it up on the mall's register, at the mall's cut. You can't quietly hand the customer a QR code to pay you directly out back. That's the App Store and Google Play's relationship to in-app purchases: if what you're selling is used and consumed inside the app, StoreKit (Apple) or Play Billing (Google) is generally the only checkout counter you're allowed to operate, and the mall takes a commission.

This single rule — "digital goods go through our billing, physical goods and most services don't" — is the source of a huge fraction of app rejections and an even huger fraction of developer frustration, because the line between "digital good consumed in the app" and "everything else" is drawn by the platforms, redrawn periodically under regulatory pressure, and enforced inconsistently enough that reasonable people disagree about which side of the line their app falls on.

## What's actually happening

Both Apple and Google operate closed payment systems for a specific category of transaction: digital content and digital services consumed within the app. Physical goods (an Uber ride, a pizza, a pair of shoes bought through a shopping app) are exempt — you can use any payment processor you like for those, including your own. The rule targets things like unlocking premium features, buying in-game currency, removing ads, or subscribing to access content.

**Why it exists (platform framing):** the stores position this as bundling — a single trusted payment method across every app, unified subscription management, refund handling, and fraud protection, in exchange for a cut of revenue that also funds the review process and the developer tooling. Whether or not you buy that framing, it's the qualitative justification both companies give.

**The commission:** both platforms take a percentage of the transaction. The headline number has historically been around 30%, with reduced rates for smaller developers/businesses under certain revenue thresholds, and reduced rates for subscriptions that have been active for an extended period (roughly a year, though you should verify current numbers rather than trust a memorized figure — these have shifted in both direction and detail over time). Do not treat any specific percentage you recall as gospel in your own planning; check current Apple and Google developer documentation.

**What must go through platform billing:**
- Unlocking app features or functionality
- Premium content (extra levels, filters, chapters)
- Virtual currency or virtual goods
- Subscriptions to access digital content or services within the app
- Removing ads or other in-app limitations

**What is generally exempt:**
- Physical goods and services consumed outside the app (ride-shares, food delivery, hotel bookings, retail purchases)
- Person-to-person payments where the app is a facilitator, not the seller of goods
- Some "reader" app categories (content you already purchased elsewhere and are just consuming — this has been a particular carve-out battleground on iOS, discussed below)
- B2B / enterprise tools that are not selling consumer digital content

**Subscriptions specifically** get their own layer of platform rules on top of the general IAP requirement, because subscriptions are recurring revenue the platforms particularly want routed through their billing:
- Clear disclosure of price, billing period, and renewal terms before purchase
- Auto-renewal must be disclosed as auto-renewal — no silent recurring charges framed as one-time
- A functioning, discoverable cancellation path, and increasingly a requirement that cancellation be at least as easy as sign-up (this "easy cancellation" expectation has strengthened over time and is echoed in consumer-protection regulation outside the app stores too, so treat it as directionally durable even if exact enforcement details shift)
- Free trial terms, including what happens at trial end, stated clearly
- Introductory/promotional pricing rules (e.g., not letting the same user re-claim an intro price indefinitely)
- Restore-purchases functionality so a user who reinstalls or switches devices can recover what they paid for

**The shifting carve-outs — read this qualitatively, not as fixed law:**

Apple's strictest position for years was that *any* digital content or service must use IAP and apps could not even mention that cheaper purchasing existed elsewhere ("anti-steering"). That position has been challenged by regulators and courts in multiple jurisdictions (notably around the EU's Digital Markets Act and US litigation), and Apple has made region-specific and case-specific changes — allowing some apps to link out to external purchase flows, allowing some "reader" apps more latitude, and adjusting fee structures for external transactions in some markets. Google has made parallel but not identical moves around alternative billing in certain regions and for certain app types. The exact rules differ by app category, by user's region, and by which legal fight most recently concluded — and they keep moving. The durable lesson isn't "here's the current carve-out list," it's: **assume the exemptions are narrower than you'd like, assume they vary by where your user is, and check current docs before shipping a payment flow that isn't platform billing** — don't design around a remembered exception that may no longer apply or may not apply in the user's region.

> **Common misconception:** "I'll just add a 'subscribe on our website' link and dodge the commission entirely." For most digital-content apps this is exactly the pattern both stores have historically rejected — it's called "steering" if done subtly (mentioning external purchase exists) or a flatter violation if done directly (linking to an external checkout for digital goods), and it was, for a long time, grounds for rejection outright on iOS regardless of subtlety. Recent regulatory-driven changes have opened narrow, jurisdiction-specific doors for external links in some cases, but treating this as a general-purpose workaround will get an app rejected far more often than it will succeed. If your business model depends on avoiding the platform cut, that needs to be a deliberate, informed decision checked against current rules for your specific app category and target regions — not a corner cut hoping review misses it.

## The workflow (copy this)

1. **Classify what you're selling.** Digital good/service consumed in-app -> platform billing required. Physical good/service, or content purchased outside the app and merely consumed inside it -> platform billing likely not required, but confirm against current guidelines for your app category.
2. **Design the product in each store's console** (App Store Connect for Apple, Play Console for Google) before writing purchase code — consumables, non-consumables, auto-renewing subscriptions, non-renewing subscriptions are distinct product types with different rules and different receipt/entitlement behavior.
3. **Implement the purchase flow against the platform SDK** — StoreKit (or StoreKit 2) on iOS, Play Billing Library on Android — never a custom checkout for a product classified as requiring platform billing.
4. **Handle the full purchase lifecycle in code**, not just the happy path: purchase initiated, purchase pending (e.g., parental approval, deferred payment methods), purchase succeeded, purchase failed, purchase restored, subscription renewed, subscription expired, subscription in a billing-retry/grace period after a failed renewal charge, refund/chargeback.
5. **Verify entitlement server-side** when your business logic matters (unlocking content, granting currency) — don't trust only client-side purchase state, since it can be spoofed or lost on reinstall. Apple and Google both provide server notification mechanisms (App Store Server Notifications, Real-time Developer Notifications on Play) so your backend learns about renewals, cancellations, and refunds independent of the client being open.
6. **Implement restore purchases** as a visible, working user action, especially for non-consumables and subscriptions — required by both stores' review guidelines and just good practice for users who reinstall or move devices.
7. **Write subscription disclosure copy that matches guideline requirements**: price, duration, auto-renewal, trial terms, cancellation instructions — displayed before the purchase, not buried in a settings screen only.
8. **Test with sandbox/test accounts** provided by each platform (compressed renewal cycles so a "monthly" subscription renews in minutes during testing) before submitting.
9. **Submit and watch for IAP-specific rejection reasons** distinct from general app review — missing restore functionality, unclear subscription terms, non-compliant external payment links, subscription that doesn't actually unlock what it promises.

```mermaid
flowchart TD
    A["What are you selling?"] --> B{"Digital content/service<br/>consumed in-app?"}
    B -- "Yes" --> C{"Purchased elsewhere,<br/>just displayed here?<br/>(reader app pattern)"}
    C -- "Yes" --> D["May be exempt --<br/>verify current reader-app rules"]
    C -- "No" --> E["Must use StoreKit / Play Billing"]
    B -- "No" --> F{"Physical good/service<br/>consumed outside the app?"}
    F -- "Yes" --> G["Exempt -- any payment<br/>processor allowed"]
    F -- "No" --> H["Ambiguous -- check current<br/>guidelines for your category<br/>and target regions"]
```
**Takeaway: the classification decision at the top of the flow determines your entire payments architecture, and the exempt paths are narrower and more region-dependent than most developers assume.**

## Produce the artifact

Write a one-page **IAP classification and compliance brief** for a hypothetical app of your choosing (or a real one you're building). Include:

1. **Product classification table** — every purchasable thing in the app, and which bucket it falls into (must use platform billing / exempt / ambiguous-needs-verification), with a one-line reason for each.
2. **Product type mapping** — for each item requiring platform billing, which product type it is (consumable, non-consumable, auto-renewing subscription, non-renewing subscription) and why that type fits the use case.
3. **Subscription disclosure draft** — actual copy a user would see before subscribing: price, period, auto-renewal statement, trial terms if any, and where/how they cancel.
4. **Lifecycle event list** — enumerate the purchase/subscription states your app must handle (from the workflow step 4) and, for each, one sentence on what the app does in that state.
5. **Restore-purchases plan** — where in your UI the restore action lives and what triggers you'll test it against (reinstall, new device, account switch).

This artifact is the thing you'd actually hand to an engineer implementing payments — it should be concrete enough that no classification decision is left implicit.

## Pitfalls

- **Building a custom checkout for digital goods "to save the commission" without checking current rules for your category/region** — the single most common and costly IAP-related rejection and business risk; the carve-outs are real but narrow and shifting, not a general escape hatch.
- **Merely mentioning that cheaper pricing exists elsewhere ("steering")** treated as a lesser sin than linking out directly — historically both have been guideline violations on iOS, and even where regulatory changes have opened doors, they are jurisdiction- and category-specific, not blanket permission.
- **Trusting client-side purchase state as your source of truth** — a user can lose entitlement on reinstall, or a receipt can be spoofed, if your backend never independently verifies the purchase.
- **Forgetting restore purchases entirely**, or building it but never testing it — this is an explicit, commonly-cited review guideline item and a real user-trust problem (a paying user who "loses" their purchase on a new phone).
- **Vague or missing subscription disclosure** — no clear auto-renewal statement, trial-end behavior left unstated, or terms buried where a user won't see them before paying.
- **Treating in-app currency as a way to obscure real-world pricing of virtual goods** in a way that violates clarity requirements — currency bundles still need to make the real cost of items reasonably clear.
- **Assuming subscription commission rates and carve-out details you memorized are still current** — these have changed multiple times industry-wide; verify against current Apple/Google developer documentation before any business-model decision leans on a specific number.
- **Not planning for the billing-retry/grace-period state** — a subscription whose renewal payment fails doesn't instantly vanish; both platforms give a retry window, and your app needs to decide what access looks like during that window rather than treating "not actively renewed" as binary.

## Terms used

- **StoreKit** — Apple's framework for implementing in-app purchases and subscriptions on iOS (StoreKit 2 is the modern async/await version).
- **Play Billing Library** — Google's equivalent SDK for Android in-app purchases and subscriptions.
- **Consumable** — a purchasable item that is used up and can be bought again (e.g., in-game currency).
- **Non-consumable** — a one-time purchase that persists permanently (e.g., unlocking a pro feature).
- **Auto-renewing subscription** — recurring purchase that renews automatically until cancelled.
- **Non-renewing subscription** — a subscription for a fixed period that does not auto-renew; the user must repurchase.
- **Restore purchases** — required user-facing action that re-associates a user's previously bought non-consumables/subscriptions with a new device or reinstall, using the platform account's purchase history.
- **Steering** — directing users toward a purchase method outside platform billing, historically restricted even when done indirectly (e.g., mentioning that a website has lower prices).
- **Grace period / billing retry** — the window after a subscription renewal payment fails during which the platform retries the charge before the subscription is treated as expired.
- **Server notifications (App Store Server Notifications / Real-time Developer Notifications)** — webhook-style mechanisms that inform a developer's backend of purchase/subscription state changes independent of the client app being open.
- **Reader app** — a category (news, magazines, video, music, and similar content apps) that has historically had somewhat different treatment regarding linking to external subscription management, subject to ongoing rule changes.

## Going deeper

- Apple's In-App Purchase guidelines and StoreKit documentation, and the App Review Guidelines sections covering business model and payments — the authoritative, most-current source for what's required and what's exempt.
- Google Play's Billing policy and Play Billing Library documentation — the Android-side equivalent, including the current state of alternative billing programs by region.
- Regulatory developments around app store payment rules (EU Digital Markets Act, and ongoing litigation in various jurisdictions) — these are actively reshaping the carve-outs discussed in this lesson, so treat any specific claim about current exemptions as time-sensitive and worth re-verifying periodically, not just once.
- Subscription-specific guideline sections on both platforms (Apple's Auto-Renewable Subscriptions guidelines, Google's Subscriptions policy) — worth a direct read before designing subscription UX, since the disclosure requirements are detailed and specific.

## Check yourself

1. Your app lets users buy a physical enamel pin shipped to their house, and separately lets them unlock a "pro" filter pack used inside the app. Which one needs platform billing, and why?
2. A user subscribes, then the app doesn't clearly say anywhere that the subscription auto-renews or how to cancel. Is this a compliance problem, and if so, at what point in the flow does it need to be fixed?
3. Why is "just link to our website for cheaper pricing" not a safe general-purpose strategy, even though narrow carve-outs for external links now exist in some places?
4. What's the difference between trusting client-side purchase state and verifying entitlement server-side, and why does it matter for a user who reinstalls the app?
5. Name two distinct states in a subscription's lifecycle beyond "active" and "cancelled" that your app's code needs to explicitly handle.

<details><summary>Answers</summary>

1. The enamel pin is a physical good consumed outside the app — exempt, any payment processor is fine. The pro filter pack is a digital feature unlocked and consumed inside the app — it must go through platform billing (StoreKit/Play Billing).
2. Yes, this is a compliance problem — both platforms require clear disclosure of auto-renewal terms and cancellation before the purchase completes, not discoverable only after the fact or buried in settings.
3. Because the exemptions are narrow, category-specific, and region-specific, driven by ongoing regulatory and legal changes rather than a blanket platform policy change. Applying it broadly risks rejection or removal wherever the carve-out doesn't actually apply to your app or the user's region.
4. Client-side purchase state can be lost (reinstall, device switch) or spoofed, so if your backend logic (unlocking content, granting currency) depends on it, users can lose access they paid for or, conversely, gain access they didn't pay for. Server-side verification via receipts and platform server notifications gives a durable, tamper-resistant source of truth.
5. Any two of: purchase pending (e.g., awaiting parental approval), billing retry/grace period after a failed renewal charge, subscription restored after reinstall, refunded/charged-back.

</details>

## TL;DR

- Digital goods/services consumed inside the app generally must transact through StoreKit (iOS) or Play Billing (Android), at a platform commission.
- Physical goods and services consumed outside the app are generally exempt from platform billing.
- Subscriptions carry extra required disclosures: price, period, auto-renewal, trial terms, and a working cancellation path.
- "Steering" users toward cheaper external purchase — even just mentioning it — has historically been restricted, and remains risky outside narrow, shifting, region-specific carve-outs.
- Never trust client-side purchase state alone for entitlement that matters — verify server-side using receipts and platform server notifications.
- Restore purchases is a required, testable feature, not an afterthought.
- Commission percentages, reduced-rate thresholds, and regional carve-outs change over time — verify current numbers against Apple/Google docs rather than relying on memory.
- Handle the full lifecycle in code: pending, succeeded, failed, restored, renewed, billing-retry/grace period, expired, refunded.
- IAP and subscription compliance is consistently one of the top sources of app rejections — classify what you're selling correctly before you write any purchase code.
