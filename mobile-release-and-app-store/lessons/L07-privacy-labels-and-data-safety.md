# Privacy Labels and Data-Safety Forms
> Before a store shows your app to a single user, you have to fill out a form describing what your code does with their data — and both stores treat "your form doesn't match your app" as a violation in its own right.

**Tier:** 7/10 - Label Maker | **Lesson handle:** `privacy-labels-and-data-safety`

## Intuition

Think about the nutrition label on a box of cereal. The FDA doesn't taste the cereal to check the label — the manufacturer self-reports the numbers, and the penalty for lying is separate from whatever the food itself might do to you. App privacy labels work the same way. Apple's "App Privacy" details on the App Store product page and Google Play's "Data safety" section are both **self-declared questionnaires** you fill out in App Store Connect or the Play Console. Nobody runs your binary through an oracle that automatically detects every network call and auto-fills the form. You answer questions — does the app collect location, does it collect contact info, is any of that used for tracking — and the store publishes your answers as a label for users to read before they install.

The trap is that your app is not just your code. It's your code plus every SDK you dropped in: the ad network, the analytics library, the crash reporter, the social login button, the push notification service. Each of those can phone home with data on its own schedule, using its own logic, often without a single line of your code triggering it directly. The label you fill out has to describe what *all of that combined* actually does at runtime — not what you intended, not what your own code does, but the observable behavior of the shipped binary. That's the part people get wrong: they fill out the form once, honestly, based on their own code, and never revisit it when they add a new SDK or that SDK updates itself to collect more.

Layered on top of this, for iOS specifically, Apple requires a runtime consent prompt — App Tracking Transparency (ATT) — before an app can access the device's advertising identifier (IDFA) or otherwise track a user across other companies' apps and websites. This is a second, independent mechanism from the privacy label: the label is a *disclosure*, ATT is a *permission gate*. You can honestly disclose that you track users and still be required to ask for their consent before doing it, and if the user says no, your tracking code has to actually respect that.

## What's actually happening

**Two different self-declared forms, two different stores, two different taxonomies.**

Apple's App Privacy details are organized around **data types** (contact info, health & fitness, financial info, location, browsing history, identifiers, usage data, diagnostics, and more) and then, for each type you say you collect, three linkage questions:

- **Data Used to Track You** — data combined with third-party data, or shared with a data broker, to track the user across apps/sites owned by other companies. This is the category that also triggers the ATT requirement.
- **Data Linked to You** — data connected to the user's identity via their account, device, or other info held by you.
- **Data Not Linked to You** — collected but not tied back to an identifiable person (e.g., aggregated or properly anonymized).

Google Play's Data safety section is organized around **data collection and sharing**, with its own categories (location, personal info, financial info, health & fitness, messages, photos/videos, app activity, device/other IDs, and more), and per category you declare whether it's **collected**, **shared** with third parties, whether collection is **required or optional**, and the **purpose** (app functionality, analytics, advertising, fraud prevention, personalization, account management). Google also asks about security practices — is data encrypted in transit, can users request deletion.

The two forms don't map 1:1, which is exactly why teams that write the label once for iOS and copy-paste an "equivalent" answer for Android tend to drift out of accuracy on one side or the other. They are separate declarations against separate taxonomies, and both need to be kept honest independently.

**The part that trips almost everyone: third-party SDKs are your data collection.**

If you embed an analytics SDK and it silently collects device identifiers, or an ad SDK reads the advertising ID, or a crash reporter scoops up the last few user actions before a crash — that is data your app collects, full stop, whether or not you personally wrote a line of code to request it. Apple explicitly makes you respons­ible for accounting for your SDKs' behavior on the label. Google similarly expects the Data safety form to reflect the app's actual data handling including that of third-party libraries and SDKs bundled into it. Reputable SDK vendors publish their own data collection disclosures specifically so you can fold them into your label, but it's on you to go find that documentation, read it, and keep it current across SDK version bumps — a "quick" SDK upgrade can silently add a new data type to what your app collects, and now your label is stale until you catch it.

**App Tracking Transparency is a separate, runtime mechanism — not a form field.**

If your app (or a bundled SDK) accesses the IDFA, or otherwise links user or device data collected from your app with data from other companies for targeted advertising or ad-measurement purposes, Apple requires you to call the AppTrackingTransparency framework and show the system tracking-permission prompt before doing so. The user taps Allow or Ask App Not to Track. If they decline, the app is expected to genuinely not track — not track anyway with a workaround, not silently fall back to some other cross-app identifier to reconstruct the same capability. The prompt has a mandated system-provided UI; you don't get to design your own dialog that pre-frames the choice, though you are allowed to show your own explanatory screen *before* the system prompt appears, to give context for why you're about to ask.

**Runtime behavior is the ground truth — the form is graded against it.**

Both stores reserve the right to check declared labels against what the app is observed to actually do, using a mix of automated traffic/behavior analysis and complaint-driven investigation. A label that under-declares — says "no data collected" while an ad SDK is quietly grabbing device identifiers — is a policy violation independent of whatever the SDK itself is doing, and can result in rejection, removal, or an account-level enforcement action. This is why "we'll just say we don't collect anything, it's simpler" is actively dangerous: it isn't a shortcut, it's a false statement about a shipped binary, and shipped binaries can be inspected.

> **Common misconception:** "If the SDK does the data collection, not my code, it's not my responsibility to disclose it." Both Apple and Google explicitly hold the app developer responsible for the combined behavior of the app plus every SDK inside it. The label describes the binary a user downloads, not the authorship of each line inside it.

```mermaid
sequenceDiagram
    participant App as Your App (launch)
    participant ATT as System ATT Prompt
    participant User
    participant SDK as Ad/Analytics SDK

    App->>App: Show optional pre-permission context screen
    App->>ATT: Request tracking authorization
    ATT->>User: "Allow tracking?" (system-owned dialog)
    alt User taps Allow
        User->>ATT: Allow
        ATT-->>App: Authorized
        App->>SDK: IDFA accessible, cross-app tracking permitted
    else User taps Ask App Not to Track
        User->>ATT: Deny
        ATT-->>App: Denied
        App->>SDK: IDFA zeroed out, tracking must not occur
    end
```
**Takeaway: ATT is a runtime gate the OS enforces at the moment of the request — the user's answer must actually change what the SDK does next, not just what a form claims.**

**Filling out the label is a decision walk, not a single checkbox.**

For every category of data your app or its SDKs might touch, you're effectively answering a small decision tree: do we touch this data at all → is it linked to an identifiable person → is it used to track across other companies' apps/services → is it shared with third parties → is collection required for the app to function or optional. Doing this rigorously means going category by category rather than trying to eyeball the whole app at once.

```mermaid
flowchart TD
    A[Data type: does app or any bundled SDK<br/>touch this data at all?] -->|No| Z[Do not declare this category]
    A -->|Yes| B{Combined with other<br/>companies' data to track<br/>the user across apps/sites?}
    B -->|Yes| C[Declare as Tracking data<br/>iOS: requires ATT prompt<br/>Android: declare + disclose purpose]
    B -->|No| D{Tied to the user's<br/>identity, account, or device?}
    D -->|Yes| E[Declare as Linked to user]
    D -->|No| F[Declare as Not linked<br/>only if truly de-identified/aggregated]
    C --> G[Document purpose, sharing,<br/>required vs optional]
    E --> G
    F --> G
```
**Takeaway: the label isn't one yes/no — it's a per-data-type classification you have to run for every category your app or its SDKs touch.**

**Where the two systems genuinely differ.**

| Dimension | Apple App Privacy | Google Play Data safety |
|---|---|---|
| Where it lives | App Store product page, filled out in App Store Connect | Play Store listing, filled out in Play Console |
| Core taxonomy | Data type × (Tracking / Linked / Not Linked) | Data type × (Collected / Shared) × purpose |
| Runtime enforcement | Yes — ATT gates IDFA/tracking access at the OS level | No equivalent OS-level runtime permission gate for the label itself (Android permissions are separate and cover different things, e.g. location/camera access) |
| Consent UX | System-owned modal (AppTrackingTransparency), can't be reskinned | No parallel mandatory system dialog tied specifically to the Data safety declaration |
| Granularity trigger | Any use for cross-company tracking, regardless of whether it's "shared" per se | Explicit "shared with third parties" flag plus purpose tags |
| Update trigger | Any change in what the app/SDKs collect or how it's used | Same principle — form must stay current with app behavior |

## The workflow (copy this)

1. **Inventory data flows before opening either form.** List every place data leaves the device or gets stored: your own backend calls, every third-party SDK (ads, analytics, crash reporting, push, social login, payments), and what each one is documented to collect. Don't start from the form's questions — start from the actual wiring diagram of your app.
2. **Pull each SDK's own privacy manifest or disclosure doc.** Reputable SDKs publish what they collect specifically so you can fold it into your labels (Apple has a structured "privacy manifest" mechanism SDKs increasingly provide for exactly this purpose). Treat "the SDK's own docs say X" as the source of truth over "I assume it only does Y."
3. **Classify each data type per store's taxonomy.** Walk the decision tree above for Apple (Tracking / Linked / Not Linked) and the parallel one for Google (Collected/Shared × purpose × required-or-optional). Do this per data type, not once for the whole app.
4. **Wire up ATT correctly if any tracking use exists.** Call the AppTrackingTransparency request at a sensible point in the user flow (with an optional pre-prompt explanation screen), and make sure a "deny" response actually suppresses the tracking behavior downstream — verify the SDK respects the denial rather than falling back to a workaround identifier.
5. **Fill out both store forms from the same inventory, in each store's own taxonomy.** Don't copy-paste one form's answers into the other's fields; they don't line up category-for-category.
6. **Re-run this whole workflow on every SDK upgrade and every new SDK addition.** This is the step teams skip. A "harmless" SDK version bump is a legitimate trigger to re-check whether its data collection behavior changed.
7. **Spot-check with a network/traffic capture before submitting.** Actually observe outbound calls from a build (proxy tool, packet capture, or the SDK vendor's own debug logging) to catch data flows nobody remembered to inventory.

## Produce the artifact

Write a **Data Flow & Label Worksheet** for a hypothetical app of your choosing (or a real one you work on). For each data type the app or any SDK might touch, produce a row with: data type, source (your code or which SDK), Apple classification (Tracking / Linked / Not Linked / not collected), Google classification (Collected + Shared? + purpose + required-or-optional), and whether it requires the ATT prompt. Include at least one row where an SDK's behavior — not your own code — is the reason the classification is "Tracking" or "Linked." End the worksheet with one paragraph describing the process you'd put in place so this worksheet gets re-validated every time a dependency changes, not just once at launch.

## Pitfalls

- **Declaring "no data collected" without auditing SDKs.** This is the single most common false statement on a submitted label, and it's a violation independent of whatever the SDK itself does.
- **Treating the label as a one-time launch task.** SDK updates, new features, and new analytics events all change what the app actually does; the label has to track that, not freeze at v1.0.
- **Confusing "Linked to You" with "Tracking" on iOS, or vice versa.** They're different boxes with different consequences — only the tracking classification triggers ATT, but under-classifying something as merely "linked" when it's really used for cross-company tracking is still a misdeclaration.
- **Assuming ATT denial only needs to hide a UI element.** If the user denies tracking, the underlying SDK calls that would have shared identifiers for cross-app matching need to actually stop, not just the visible ad personalization toggle.
- **Copying the Apple label's answers onto the Google form (or the reverse) without re-classifying.** The taxonomies don't correspond directly; a straight copy will misstate something in at least one of the two forms.
- **Forgetting server-side and backend data handling that the client triggers.** The label covers data the app causes to be collected, including what your own backend does with data the app sends it — not just on-device SDK calls.
- **Assuming "we don't show ads" means there's nothing to declare.** Analytics, crash reporting, and even basic diagnostics can still count as data collection with linkage questions of their own.

## Terms used

- **App Privacy details (Apple)** — the self-declared nutrition-label-style disclosure shown on an app's App Store product page, filled out in App Store Connect.
- **Data safety section (Google Play)** — the parallel self-declared disclosure on a Play Store listing, filled out in Play Console.
- **App Tracking Transparency (ATT)** — Apple's runtime framework and mandatory system prompt gating access to the IDFA and cross-company tracking.
- **IDFA (Identifier for Advertisers)** — Apple's device-level advertising identifier, inaccessible without ATT authorization.
- **Data Used to Track You** — Apple's label category for data combined with third-party data, or shared with a data broker, for tracking across other companies' apps/sites.
- **Data Linked to You** — Apple's label category for data tied to an identifiable user via account or device, but not used for cross-company tracking.
- **Data Not Linked to You** — Apple's label category for data collected but not connected back to an identifiable person.
- **Privacy manifest** — a structured, machine-readable disclosure some SDKs (and, increasingly, apps themselves on iOS) provide describing their own data collection, meant to be folded into the app-level label.
- **Third-party SDK** — any bundled library (ads, analytics, crash reporting, push, social login, payments, etc.) whose runtime behavior counts toward the app's declared data collection.

## Going deeper

Read Apple's own "App privacy details on the App Store" developer documentation and its AppTrackingTransparency framework reference for the authoritative, current category list and the exact rules on when the tracking prompt is required. Read Google's "Data safety" developer documentation in the Play Console help center for the current Android taxonomy and the security-practices questions (encryption in transit, deletion requests). Both documents are the only reliable source for the exact current list of data types and wording, since stores periodically add categories or refine definitions — treat any third-party summary (including this lesson) as a map, not the territory, and go to the primary docs before filling out a real label.

## Check yourself

<details>
<summary>Questions</summary>

1. Why can't you fill out your app's privacy label just by reading your own code?
2. What's the functional difference between Apple's "Data Linked to You" and "Data Used to Track You" categories, and which one triggers the ATT prompt?
3. If a user denies the App Tracking Transparency prompt, what specifically is your app obligated to do?
4. Why can't you take your completed Apple App Privacy answers and paste them directly into Google's Data safety form?
5. Name two events, besides shipping v1.0, that should trigger you to re-check your privacy label.

</summary>
</details>

<details>
<summary>Answers</summary>

1. Because bundled third-party SDKs (ads, analytics, crash reporting, etc.) can collect and transmit data on their own, independent of any code you wrote — the label has to reflect the combined runtime behavior of your code plus every SDK, not just your own logic.
2. "Data Linked to You" means data tied to the user's identity (account/device) but not used for cross-company tracking; "Data Used to Track You" means data combined with third-party data or shared with a data broker specifically to track the user across other companies' apps/sites. Only the tracking category requires the ATT prompt.
3. The underlying tracking behavior — such as accessing/sharing the IDFA or cross-app identifiers for ad matching — must actually stop, not just be hidden behind a disabled UI toggle; the code path itself has to respect the denial.
4. The two forms use different taxonomies (Apple: Tracking/Linked/Not Linked; Google: Collected/Shared × purpose × required-or-optional) that don't map one-to-one, so a direct copy will misclassify at least some data types on one side.
5. Any SDK version upgrade, adding a new third-party SDK, adding a new feature/analytics event that collects new data, or a change in how existing data is used or shared (any of these, or similar, are acceptable answers).

</details>

## TL;DR

- Both Apple's App Privacy details and Google's Data safety form are **self-declared** — no automated scan fills them out for you, but stores can check declared labels against actual runtime behavior.
- The label must cover **your code plus every bundled third-party SDK's data collection** — SDK behavior counts as your app's data collection, whether or not you wrote the code that triggers it.
- Apple's taxonomy: data type × (**Tracking** / **Linked to You** / **Not Linked to You**). Only "Tracking" use requires the ATT prompt.
- Google's taxonomy: data type × (**Collected** / **Shared**) × purpose × required-or-optional, plus separate security-practice questions.
- **App Tracking Transparency (ATT)** is a runtime permission gate on iOS (system-owned dialog, controls IDFA/cross-app tracking access) — distinct from the disclosure label itself.
- If a user denies ATT, the tracking code path must actually stop, not just hide a UI toggle.
- The two stores' forms do **not** map one-to-one; fill each out from the same underlying data inventory, not by copying answers across.
- Re-validate the label on every SDK upgrade, new SDK addition, or new data-touching feature — it is not a one-time launch task.
- Under-declaring ("no data collected" when an SDK quietly does) is a policy violation independent of what the SDK is doing.
- Always confirm current category lists and exact rules against Apple's and Google's own developer documentation — the primary docs are the only reliable source of truth.
