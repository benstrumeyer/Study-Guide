# Mobile Release & App Store — The Complete Mini-Course

> Standalone. Read top to bottom, then use it as the spine for spoken Q&A — every term is defined where it first appears.

**The governing idea, held through all ten parts:** on the web, deploy and release are almost the same keystroke, and you own the whole path to the user. On mobile, you never touch the user directly. You hand a sealed, signed package to a gatekeeper — Apple's App Review, Google's Play review — who inspects it against a long rulebook, and only after they're satisfied does a user *pull* the result on their own schedule. Every mechanism in this guide is machinery built around that one constraint: how you prove the package is really you (signing), how you rehearse before the real gate (test channels), how the store tells your builds apart (versioning), what the gate actually checks (review, money rules, privacy labels), how you release cautiously even after you clear the gate (staged rollout), and the narrow ways you can still move fast without going back through the gate at all (OTA, forced update). The last part is the judgment call: designing one pipeline that serves two different, constantly-shifting gatekeepers without becoming a hero act every time.

Attribution is qualitative throughout. The canon is Apple's App Store Review Guidelines, App Store Connect / TestFlight and code-signing docs; Google Play Console Help, the Play policy center, and Android app-signing docs; plus tool docs (fastlane, EAS Update, CodePush) for automation and OTA. Review times, commission rates, and specific policy carve-outs change often and are described qualitatively here — verify current docs before betting a launch on any exact number or exception.

Ten parts, one per rung. Each gives you the mental model, a worked example, and a short self-quiz. Say your answers out loud before checking — that's the point of a voice companion.

---

## Part 1 — Shipping Through a Gatekeeper

### The Handle

*You don't ship to users — you hand a sealed package to a gatekeeper and wait.* On the web, your server restarts with new code and the next visitor gets it. On mobile, there is a third party — a store — standing between your finished build and every single user, and that party decides whether, when, and to whom your app becomes available.

### The Mechanism

Two dominant storefronts carry almost all real distribution. **Apple's App Store** is nearly the only path onto consumer iOS devices; Apple runs App Review (automated scanning plus human reviewers) against the App Store Review Guidelines, and also controls the signing chain — your build must carry a certificate Apple issued before iOS will even run it. **Google Play** is the dominant path on Android even though sideloading an APK is technically possible; Google runs its own automated-plus-human review against Play's policy set, using Play Console as its counterpart to App Store Connect.

Both stores share one shape, worth memorizing as a loop, not a list: **build and sign** (cryptographic proof of authorship) → **submit to a review queue** (a gatekeeper inspects the binary *and* its metadata — screenshots, description, privacy declarations, permissions) → **approve, reject, or request changes** (you cannot force approval; a rejection sends you back to fix and resubmit) → **the store controls the availability window** (it decides who sees the approved build, can stage that exposure, and can pull the app entirely even after approval) → **users pull the update** (nothing pushes to a device the instant it's approved — the device has to check the store, whether by a manual tap or auto-update).

Two consequences fall straight out of that loop and recur through the rest of this guide. First, you do not control your own timeline — review duration is variable, and no guide should hand you a specific number of days to plan around; the discipline is to always carry buffer for at least one rejection cycle before a hard launch date. Second, "approved" and "available to everyone" are different moments, sometimes separated by weeks — because users pull rather than get pushed to, and because stores support staged rollout (Part 8), an approved build can sit at low adoption for a long time on purpose.

### Worked Example

A team finishes coding a feature on Monday and tells stakeholders "we ship Friday." What actually has to happen between Monday and any user seeing it: build a signed IPA/AAB (Part 2), attach metadata through App Store Connect / Play Console, submit for review, wait in a queue of unknown length, handle either an approval or a rejection-fix-resubmit loop, then — even once approved — decide whether to publish to 100% immediately or ramp a staged rollout (Part 8). If review takes longer than expected or bounces once, "Friday" quietly becomes "sometime after Friday," and the team that promised a hard date with zero buffer now owes stakeholders an explanation a website team would never have to give.

### Check Yourself

1. Name two separate things that both have to happen before a mobile release reaches even one device, beyond the store approving the build.
2. Why is "I submitted the build" not the same claim as "the build is live"?

<details><summary>Answers</summary>

1. The store has to actually publish/propagate the approved build (which may be staged), and the individual user's device has to pull the update or have auto-update on — approval alone puts it on zero devices.
2. Submission only starts a review; the build isn't published until the review clears, and even then the store's own staged rollout and the pull-based device model mean "published" and "everyone has it" are different, sometimes distant, moments.

</details>

---

## Part 2 — App Identity and Code Signing

### The Handle

*Every build carries a signature proving it's really you — lose that key and you can lose the app.* A store will not accept a build that doesn't carry cryptographic proof of who made it and that no one tampered with it after. The bundle ID (iOS) / application ID (Android) gives the app its permanent identity; signing proves authorship of whatever carries that identity.

### The Mechanism

The **bundle identifier** (iOS, e.g. `com.yourco.yourapp`) or **application ID** (Android) is the app's permanent name in the eyes of the store and the OS — it's how an update to "your app" is recognized as the same app rather than a new one, and it can't be casually changed later without effectively creating a new listing.

**Code signing** answers two questions at once: *who made this*, and *has it been altered since they made it*. A signature is computed from the app's contents using a private key only the signer holds; anyone can verify the signature using the corresponding public identity without ever needing the private key themselves. Change one byte of the app after signing and the signature no longer matches — that's the tamper-seal half. The authorship half comes from the store or OS trusting that the private key belongs to a specific developer account.

iOS and Android reach that guarantee through different plumbing. **iOS** uses a **certificate** (issued by Apple to your developer account, proving you're a known Apple developer) plus a **provisioning profile** (which ties a certificate, an app's bundle ID, and a set of devices or a distribution channel together, and also encodes **entitlements** — the specific capabilities, like push notifications or associated domains, the build is allowed to use). Development profiles are scoped to specific test devices; distribution profiles are what let a build go to TestFlight or the App Store. **Android** uses a **keystore** — a file holding your private signing key — with two keys worth distinguishing: the **upload key**, which you use to sign the AAB you send to Google, and the **app-signing key**, the one that actually ends up on user devices signing the final APK. Under **Play App Signing** (Google's now-standard, encouraged model), Google holds and manages the app-signing key for you, re-signing your uploaded AAB with it; you keep custody only of the upload key, which is lower-stakes to rotate if compromised because Google can re-issue you a new upload key without changing the app-signing identity users already trust.

The stakes are identical on both platforms even though the mechanics differ: a store will only trust a build signed by a key/certificate it recognizes as belonging to you, and if you lose that signing identity — the certificate and its private key on iOS, the app-signing key (pre-Play-App-Signing) on Android — you can permanently lose the ability to publish updates to that exact app listing, because a new key means a build the store no longer recognizes as "the same app." This is why signing keys get treated as crown jewels: backed up, access-controlled, and — critically — never regenerated carelessly just because a build failed to sign.

### Worked Example

A solo developer sets up a new iOS app: creates a distribution certificate in their Apple developer account, generates a provisioning profile binding that certificate to the app's bundle ID `com.smallco.timer` and to "App Store" distribution, and enables the push-notification entitlement inside that profile because the app sends reminders. On Android, they generate a keystore, use it to sign their first AAB upload, and enroll in Play App Signing on first upload — from that point forward, Google holds the actual key that ends up on devices, and the developer's local keystore is "just" the upload key, replaceable if lost. Two years later a teammate accidentally deletes the local keystore file with no backup: because Play App Signing was enabled, they can request a new upload key from Google and keep publishing under the same trusted app identity — had they *not* enrolled, that mistake could have permanently orphaned the app's ability to receive updates.

### Check Yourself

1. What two separate guarantees does a code signature provide, and why does changing one byte after signing break it?
2. Why is losing an Android upload key recoverable under Play App Signing, but losing the pre-Play-App-Signing app-signing key historically was not?
3. What does an iOS provisioning profile bind together that a bare certificate alone doesn't?

<details><summary>Answers</summary>

1. Authorship (who made it) and tamper-evidence (has it changed since). The signature is computed over the app's exact contents, so any post-signing alteration produces a mismatch when the signature is re-verified.
2. Play App Signing means Google — not the developer — holds the key that's actually trusted on devices; the developer's upload key is just a credential Google can revoke and reissue without changing the on-device trust anchor. Without that arrangement, the app-signing key itself was the sole trust anchor, and losing it meant no future build could be recognized as "the same app" by devices that already trusted the old key.
3. A certificate alone just proves you're a known Apple developer; a provisioning profile additionally ties that certificate to a specific bundle ID, a distribution channel (or device list, for development), and a set of entitlements — the actual permission slip a build needs to run as *that* app with *those* capabilities.

</details>

---

## Part 3 — Test Channels: TestFlight and Play Tracks

### The Handle

*Before the public, a graduated ladder of testers — internal first, strangers last, each with its own gate.* Before you face full public review, you graduate a build through concentric rings of testers, each ring wider and slower to reach than the last.

### The Mechanism

**iOS TestFlight** has two tiers. **Internal testers** — people on your App Store Connect team — get a build almost instantly, no separate review required, because they're already inside your trusted organization. **External testers** — anyone outside the team, up to much larger groups — require a lighter **beta review** before the build goes out to them; it's faster and less exhaustive than full App Store review, but it's still a real gate, and builds can still be rejected at this stage. TestFlight builds also **expire** after a fixed window, so a beta you stop actively pushing new builds to will eventually stop working for testers — this isn't a bug, it's meant to keep stale, unmaintained betas from lingering.

**Google Play** structures this as **tracks** rather than tiers: **internal testing** (a small, fast list of testers, effectively immediate), **closed testing** (a larger, invite-gated group, still pre-production), and **open testing** (anyone who opts in via a public link, closest to a real public beta). Tracks are explicitly ordered — you typically promote a build *up* the tracks toward production, using each wider ring as evidence the build is stable before exposing it further, rather than treating them as parallel, unrelated channels.

The point of this whole rung is that it's the first place a build runs on hardware you don't own, under conditions you didn't script — flaky networks, low-end devices, real-world data — so it's where crashes and install problems genuinely specific to the field, not your dev machine, surface first. It's also meaningfully lighter-weight than full review: internal rings need no review at all, and even external/open rings face a lighter check than the final App Store / Play production review (Part 5) — which is exactly why you should never treat "it passed TestFlight/closed testing" as proof it will pass full review.

### Worked Example

A team building a habit-tracking app ships a build to five internal TestFlight testers the same afternoon it's compiled — no review, no wait, because they're all on the developer account's team. A week later, satisfied it doesn't crash on their own phones, they invite 200 external beta testers; that submission sits in Apple's lighter beta review for a bit before those testers can install it, and two of them report the app locks up on an older device model the internal team didn't own. On Android, in parallel, they push the same functional build to their internal Play track instantly, then promote it to a closed track of 50 testers, and only after two weeks of clean closed-track usage do they promote it further toward production. The bug the older-device external tester found gets fixed and a new build goes back through the same TestFlight external-review step — it doesn't skip the gate just because a prior build from the same team already cleared it once.

### Check Yourself

1. Why does TestFlight's internal tier require no review while its external tier does?
2. On Play, what does "promoting a build up the tracks" mean, and why go through intermediate tracks instead of jumping straight to open testing?
3. Why can't a team treat "passed external/open beta" as equivalent to "will pass full store review"?

<details><summary>Answers</summary>

1. Internal testers are already inside the developer's trusted organization, so there's no unknown third party to protect; external testers are unrelated members of the public, so Apple interposes a lighter beta review before wider exposure.
2. It means moving the same build (or its successors) from a smaller, faster testing ring toward production — internal → closed → open — using stability evidence at each ring to justify exposing it to more people. Skipping straight to open testing forfeits the chance to catch problems while the blast radius is still small.
3. Beta/testing-track review is deliberately lighter and faster than full production review; it screens for gross problems, not the complete rulebook (metadata accuracy, full policy compliance, edge-case guideline checks) that full review applies before public listing.

</details>

---

## Part 4 — Versioning and Build Numbers

### The Handle

*A human name that means something to people, and an ever-climbing integer that means something to the store.* Every app tracks two numbers at once, and conflating them is a common, avoidable cause of failed uploads.

### The Mechanism

The **marketing version** is a human-facing label you choose for meaning — "2.4.1," following whatever scheme (often semantic-versioning-flavored) communicates something to your users or changelog readers. On iOS this is `CFBundleShortVersionString`; on Android it's `versionName`. You bump it when it's meaningful to say so — a new marketing version for a new feature set, a patch bump for a bugfix release — and the store displays it to users.

The **build number** is a different, machine-facing thing: an integer (or, on iOS, a dotted string that still has to compare as increasing) that the store uses internally to tell builds apart and order them. On iOS it's `CFBundleVersion`; on Android it's `versionCode`. The rule that trips people up: **it must climb monotonically** — every new build you upload, even ten builds under the exact same marketing version while you iterate through TestFlight, needs a build number strictly higher than the last one you successfully uploaded. Reuse a build number, or upload a lower one, and the store rejects the upload outright, before review even starts — this isn't a review-guideline violation, it's a structural upload constraint the store enforces mechanically.

The two numbers are intentionally decoupled. You can ship build numbers 41 through 50 all under marketing version "2.4.1" while you fix TestFlight issues, and only bump the marketing version to "2.4.2" once you're actually ready to tell users something changed. The store orders and deduplicates builds by the build number, never by the marketing string — so if you ever need to reason about "which build is newer," the build number is the only reliable answer; the marketing version is not guaranteed to sort correctly and isn't what the store's tooling relies on for ordering.

### Worked Example

A team is version "3.0.0" heading into a big redesign launch. They upload build 118 to TestFlight, find a crash, fix it, and need to upload again — they cannot reuse 118 or drop to 117; they upload 119, still under marketing version "3.0.0," because nothing user-facing changed in *meaning*, just in correctness. This repeats through builds 120, 121, 122 as more issues surface, all still "3.0.0." Once the redesign is confirmed stable and ready for the public listing, they submit build 123 for production review, still under "3.0.0" — the marketing version was decided by the product decision ("this is the 3.0 release"), while the build number was decided purely by "how many times did we upload." A month later a small bugfix goes out as marketing version "3.0.1," build 130 — the build number kept climbing from wherever internal testing left off; it never resets just because the marketing version changed.

### Check Yourself

1. Why can ten different build numbers legitimately share one marketing version?
2. What happens if you try to upload a build number equal to or lower than one you've already uploaded?
3. If you need to programmatically determine which of two uploaded builds is newer, which number do you trust, and why not the other one?

<details><summary>Answers</summary>

1. The marketing version communicates meaning to humans and is bumped deliberately for meaningful releases; the build number just counts uploads and must climb every single time regardless of whether the marketing version changed, so many build numbers can sit under one marketing version while you iterate.
2. The store rejects the upload outright as a structural violation, before any review step — build numbers must be strictly increasing, with no reuse and no going backward.
3. The build number — the store itself orders and deduplicates by it, and it's guaranteed monotonic. The marketing version is a free-form human string not guaranteed to sort correctly (and isn't what the store's own tooling uses for ordering).

</details>

---

## Part 5 — App Review and Why Apps Get Rejected

### The Handle

*A stranger opens your app cold against a long rulebook — the fastest rejections are the boring ones.* Review is a combined human-and-automated gate that checks your binary and its metadata against the App Store Review Guidelines or Play's policy set, and it's a rejection → fix → resubmit loop, not a one-shot verdict.

### The Mechanism

Both stores review two things together, not just the binary: the **app itself** (does it launch, does it crash, do the features it advertises actually work) and the **metadata** — screenshots, description, keywords, privacy declarations, age rating, permissions requested. A misleading screenshot or an inaccurate description is a real rejection reason, not a technicality, because the listing is part of what a user is trusting when they install.

The most common, most avoidable rejection classes cluster around a few themes: **crashes and broken features** (the app crashes on launch or on a common flow, or a feature described in the listing doesn't actually work) — these are the fastest, most embarrassing rejections because they suggest the submission wasn't even smoke-tested; **misleading or thin metadata** (screenshots showing functionality that doesn't exist, keyword stuffing, placeholder text); **missing privacy policy** or a privacy policy link that's broken or absent; **design/functionality guideline flags** (an interface that doesn't meet basic usability expectations, or functionality that's too thin to justify being a standalone app); **repeated login walls** or content gated behind account creation with no way to preview what's inside; and **beta or placeholder content** left in a production submission — a "Lorem ipsum" screen, a debug menu, a feature flag left visibly half-built.

Review is not purely mechanical — it blends automated scanning (for crashes, certain policy signatures, basic metadata checks) with human reviewers who actually use the app, which is why review outcomes can feel inconsistent between two seemingly similar apps: a human judgment call is genuinely part of the process, not just a checklist being ticked. When a rejection comes back, it comes with a stated reason (sometimes terse, sometimes detailed) tied to a specific guideline; the response is to fix the actual issue and resubmit — this can repeat more than once, and budgeting zero time for a second round is the single most common self-inflicted launch-date wound (echoing Part 1). Both stores offer narrow **expedited review** paths for genuine emergencies (a critical bug fix, a time-sensitive event), but these are exceptions granted at the store's discretion, not a lever you can pull on demand, and neither store commits to a fixed review-turnaround number you should plan around.

### Worked Example

A team submits a fitness app whose listing screenshots show a "share workout to friends" feature. During review, the reviewer actually taps the share button and it does nothing — the feature was cut late in development but the screenshots weren't updated. Rejected, citing metadata inaccuracy. Separately, the same submission includes a debug settings screen accidentally left reachable from a long-press gesture, showing raw API endpoint URLs — also flagged, this time as inappropriate content/incomplete app. The team removes the debug screen, updates the screenshots to match current functionality, bumps the build number (Part 4), and resubmits; the second pass clears both flagged issues and the app is approved. Nothing about this was a policy gray area — both issues were things a five-minute self-review before submission would have caught, which is exactly the "boring, avoidable" pattern the handle points at.

### Check Yourself

1. Why can a misleading screenshot get an app rejected even if the app itself has no bugs?
2. What's the actual process after a rejection — is it a final verdict?
3. Why shouldn't expedited review be treated as a routine tool for tight deadlines?

<details><summary>Answers</summary>

1. Metadata is reviewed as part of the submission, not as a separate afterthought — a screenshot showing functionality that doesn't exist misleads users about what they're installing, which is itself a guideline violation independent of the app's technical quality.
2. No — it's a fix-and-resubmit loop. The rejection states a reason tied to a specific guideline; you address the actual issue, bump the build number, and resubmit, and this can take more than one round.
3. It's granted at the store's discretion for genuine emergencies, not something you can invoke on demand — treating it as a routine deadline lever means you have no fallback plan the (likely) time it's declined.

</details>

---

## Part 6 — In-App Purchases and Subscriptions

### The Handle

*Sell anything digital and the platform wants its cut through its own register — routing around it invites rejection.* Digital goods and services consumed inside the app generally must transact through the platform's own billing — StoreKit on iOS, Play Billing on Android — at a commission, with required subscription behaviors layered on top.

### The Mechanism

The dividing line the stores draw: **digital content or services consumed inside the app** — unlocking features, premium content, virtual currency, ad removal, subscriptions to in-app content — must go through the platform's own billing system. **Physical goods and services consumed outside the app** — a ride-share fare, a food-delivery order, retail goods shipped to your door — are generally exempt and can use any payment processor. The commission the platforms take on the required category has historically hovered near 30%, with reduced rates for smaller developers and for subscriptions active past roughly a year — but treat any specific percentage as something to verify against current docs, not a fact to memorize, because it's shifted multiple times and continues to.

Subscriptions carry their own extra layer of required behavior on top of the general "use platform billing" rule: clear disclosure of price, billing period, and renewal terms *before* purchase; auto-renewal explicitly disclosed as auto-renewal, never framed as a one-time charge; a working, discoverable cancellation path (with an increasing expectation, echoed in outside consumer-protection regulation too, that cancelling should be about as easy as signing up); clear trial-end behavior; and **restore purchases** — a working feature letting a user who reinstalls or switches devices recover what they already paid for, explicitly required by both stores' review guidelines, not just good practice.

The carve-outs here are real but narrow, region-specific, and actively moving — regulatory pressure (the EU's Digital Markets Act, various litigation) has forced both platforms to open selective doors for external purchase links in specific categories and regions, and Apple's historical "reader app" category (content bought elsewhere, just displayed in-app) has had somewhat different treatment. None of that adds up to a general-purpose way to dodge the commission: the durable takeaway is to assume exemptions are narrower than you'd like, assume they vary by the user's region, and check current docs before shipping any non-platform payment flow for something that looks like a digital good — "we'll just link to our website" is exactly the pattern that has historically triggered rejection, sometimes just for mentioning that cheaper pricing exists elsewhere ("steering"), even without a direct link.

Client-side purchase state is not a safe source of truth for anything your business logic depends on — it can be spoofed, or simply lost on reinstall — so entitlement that matters gets verified **server-side**, using receipts plus the platforms' server notification mechanisms (App Store Server Notifications, Real-time Developer Notifications on Play), which tell your backend about renewals, cancellations, and refunds independent of whether the client app is even open.

### Worked Example

A meditation app sells two things: a one-time "pro pack" unlocking extra guided sessions (digital, consumed in-app → must use StoreKit/Play Billing as a non-consumable), and separately, printed meditation journals shipped to the user's address via a third-party fulfillment partner (physical, consumed outside the app → exempt, any payment processor is fine). The team correctly routes the pro pack through StoreKit, implements a visible "Restore Purchases" button tested against a fresh reinstall, and writes subscription disclosure copy stating the renewal price and period before the purchase sheet appears. A teammate later proposes adding a banner linking to the app's website "for a better deal on the pro pack" to save the commission — this is flagged during internal review as a steering pattern likely to trigger rejection even without a direct checkout link, and the team decides to verify current Apple guidance for their specific category before doing anything of the kind, rather than shipping it on a guess.

### Check Yourself

1. Why does a printed journal shipped to a user's home not need to go through StoreKit, while an in-app pro-content unlock does?
2. What's wrong with only checking purchase state on the client, and what does server-side verification actually add?
3. Why is "just mention that cheaper pricing exists on our website" risky even without an actual external checkout link?

<details><summary>Answers</summary>

1. The journal is a physical good consumed outside the app — exempt from platform billing. The pro-content unlock is a digital feature consumed inside the app — squarely inside the category both stores require to go through their own billing.
2. Client-side state can be spoofed or simply lost on reinstall, so business logic that trusts it alone can grant entitlement to someone who didn't pay, or strip it from someone who did. Server-side verification via receipts and platform server notifications gives a durable, tamper-resistant source of truth independent of the client.
3. Historically, even indirectly signaling that a cheaper external purchase exists ("steering") has been treated as a guideline violation on iOS, separate from and in addition to an actual external link — the exemptions that have opened are narrow and region/category-specific, not blanket permission to reference external pricing.

</details>

---

## Part 7 — Privacy Labels and Data-Safety Forms

### The Handle

*You fill out a nutrition label for data, and it must match what the app — and every SDK inside it — actually eats.* Both stores require a self-declared summary of what data an app collects, how it's used, and whether it's linked to identity or tracking — and the declaration is only trustworthy if it matches actual runtime behavior.

### The Mechanism

Apple's version is the **privacy nutrition label** shown on the App Store listing; Google's is the **Data safety form** in Play Console. Both ask the developer to declare, category by category, what data types the app collects (contacts, location, usage data, identifiers, and so on), what each is used for (app functionality, analytics, advertising, personalization), and whether it's linked to the user's identity. These declarations are shown to prospective users *before* they install — it's meant to be information you weigh in the decision to install, not fine print you discover after.

The rule that makes this genuinely hard to get right: the declaration has to describe **actual runtime behavior**, including data collected by **third-party SDKs embedded in the app** — an analytics library, an ads SDK, a crash reporter — even ones you didn't write and may not have fully audited. If a dependency you added for one purpose is quietly also collecting device identifiers or location for its own analytics, that data collection is happening inside your app regardless of whether you personally wrote the code that does it, and the store holds you responsible for declaring it. This is why an honest label requires an actual audit of what every embedded SDK does — reading its own privacy documentation and, where necessary, inspecting its network traffic — rather than only describing the data collection you personally wrote.

iOS layers one more mechanism on top for **tracking specifically**: **App Tracking Transparency (ATT)** requires an explicit system prompt asking the user's permission before an app can track them across other companies' apps or websites (the classic case being ad tracking via a device identifier). This is a separate, narrower concept from the privacy label — the label describes data collection broadly; ATT specifically gates *cross-app/cross-site tracking* behind an active, revocable user opt-in, and a user declining the prompt has to actually stop that tracking, not just be asked politely once and ignored.

A mismatch between the declared label and actual behavior — discovered by Apple/Google's own review tooling, by a security researcher, or by a user complaint — carries real consequences: rejection of an update, takedown of an already-live app, and a lasting trust cost with users and press that's disproportionate to the technical size of the gap. The declaration is also not a one-time task: adding a new SDK, or an SDK vendor changing what their SDK collects in a later version, means the label needs revisiting — it isn't "set once at launch and forget."

### Worked Example

A photo-editing app integrates a free analytics SDK to track feature usage. The developer declares "usage data, not linked to identity" in both the privacy label and the Data safety form, based on what they intentionally send to the analytics dashboard. Months later, inspecting the SDK's actual network calls during an unrelated debugging session, they discover the SDK also silently transmits the device's advertising identifier to the vendor's servers for its own cross-app ad-attribution product — a use the developer never opted into deliberately and never declared. Because that data collection is happening inside the shipped app regardless of the developer's intent, the label is now inaccurate; the team updates both the App Store label and the Play Data safety form to reflect identifier collection linked to advertising, and separately evaluates whether to keep that SDK at all now that its full behavior is visible.

### Check Yourself

1. Why can a developer be responsible for declaring data collection they never personally wrote code for?
2. What's the specific, narrower thing App Tracking Transparency gates, versus what the privacy label describes broadly?
3. Why isn't filling out the privacy label a one-time task done at launch?

<details><summary>Answers</summary>

1. Third-party SDKs embedded in the app can collect data on their own, independent of the developer's intended use — that collection happens inside the shipped app regardless of who wrote the code, and the store holds the app's developer responsible for declaring it accurately.
2. ATT specifically gates cross-app/cross-site tracking (e.g., ad tracking via a device identifier) behind an active, revocable user prompt. The privacy label is broader — it describes what data is collected and why, tracking or not.
3. Because embedded SDKs can change what they collect in later versions, and new SDKs can be added later — the label has to reflect actual current runtime behavior, so it needs revisiting whenever dependencies or their behavior change, not just at initial submission.

</details>

---

## Part 8 — Staged Rollout and Release Health

### The Handle

*You open the valve a crack and watch the crash graph — but you can't recall the water already delivered.* Production release on mobile is a valve you open gradually, watching health metrics, not an instant all-or-nothing switch — and the fundamental asymmetry is that halting a rollout only protects users who haven't updated yet.

### The Mechanism

**iOS phased release** is an automatic, multi-day ramp Apple manages for you once you opt in — the percentage of users offered the update climbs on a preset schedule over about a week, and you can pause it if something looks wrong, but you don't hand-tune the exact percentage day to day the way Android lets you. **Google Play staged rollout** is more directly hands-on: you set a percentage (say 5%) and manually raise it over time as you gain confidence, watching metrics between each raise.

Either way, the mechanism exists to bound **blast radius** — if the new build has a serious bug, only a fraction of your install base has it, not everyone at once. **Release health** is what you watch while the rollout is live: **crash-free users/sessions** (what fraction of the new build's usage had zero crashes), **ANR rate** on Android (Application Not Responding — the OS-level "this app is frozen" signal), and platform-provided **vitals** thresholds that flag when a release's technical health is meaningfully worse than prior releases. Crash monitoring tooling (Crashlytics, Sentry, or equivalents) attributes crashes to the specific release version, which is what makes it possible to say "build 123 specifically is unhealthy" rather than just "crashes are happening somewhere."

The discipline is to **watch before widening**: don't raise the staged percentage, and don't let a phased release continue its automatic climb unexamined, without checking that the new version's crash-free rate and ANR rate are holding steady relative to the previous release. If they're not, **halt** — pause the phased release, or freeze the staged rollout percentage where it is.

The asymmetry that defines this whole rung, and the reason "halt" is not the same as "undo": halting a rollout stops the bad build from reaching *new* installers going forward, but it does **nothing** for users who already pulled and installed it. There is no mechanism to remotely uninstall or revert an already-installed native binary — you cannot recall water that's already been delivered. The only real recovery for users already on the bad build is to **roll forward**: ship a fixed build, get it through review, and roll *that* out (potentially forcing the issue via Part 9's forced-update gate if the bad build is actively dangerous, not just buggy). "Roll back" as a phrase is a bit of a trap on mobile — there's no server-side revert; there's only "stop the spread of the bad one, and get the good one out as fast as review allows."

### Worked Example

A messaging app releases build 210 to Play's staged rollout at 5%. After a few hours, Play Console and their crash-monitoring dashboard both show build 210's crash-free session rate is noticeably lower than build 209's — a race condition in a new notification handler is crashing on a subset of Android versions. The team **halts the rollout at 5%** rather than raising it further, so 95% of their install base never receives the buggy build. But the 5% who already have it are still crashing — halting did nothing for them. The team fixes the race condition, bumps the build number to 211, submits it through review, and once approved, begins a fresh staged rollout for 211 — users on the crashy 210 build get the fix only once they update to 211, exactly like any other update; there was no way to reach back and un-install 210 from their devices in the meantime.

### Check Yourself

1. What's the practical difference between iOS phased release and Android staged rollout in terms of who controls the ramp?
2. Why doesn't halting a rollout help the users who already installed the bad build?
3. What does "roll forward" mean in this context, and why is "roll back" a misleading phrase for mobile?

<details><summary>Answers</summary>

1. iOS phased release ramps automatically on a preset multi-day schedule that you can only pause, not hand-tune; Android staged rollout gives you direct manual control of the exact percentage and when to raise it.
2. Halting only stops the *store* from offering the build to users who haven't pulled it yet — it has no mechanism to reach into devices that already installed it and revert them; there is no remote uninstall/revert for a native binary already on a device.
3. "Roll forward" means shipping a new, fixed build through review and rolling *that* out — it's the only real recovery path. "Roll back" is misleading because there's no server-side revert the way a website has; the "old" version isn't restored, a new fixed version has to be built, reviewed, and distributed like any other release.

</details>

---

## Part 9 — Over-the-Air and Forced Updates

### The Handle

*You can re-paint the JavaScript over the air, but the native engine only changes by going back through the gate.* OTA tooling (CodePush/EAS Update-shaped) can replace an installed app's JS bundle and assets without a new store submission — but never native code, and never in a way that circumvents what review actually approved. Forced update is the separate, inverse tool: a floor that blocks dangerous old *native* versions from continuing to run.

### The Mechanism

Frameworks like React Native and Expo ship a native runtime whose job includes fetching and executing an updated JS bundle from a URL. As long as what's fetched stays within the shape the native runtime already knows how to run — same native modules, same permissions, same bridge surface — the *content* (screens, logic, styling, copy) can change freely after install, no store round-trip required. The store approved the *capability* to fetch and run updated JS; it did not, and structurally cannot, re-approve every future payload that capability might fetch.

That's exactly why both stores draw the policy line at **purpose**, not mechanism. Apple's guidelines tolerate interpreted/scripted code for configuration, features, and content changes, but not changes that make the app materially different from what was submitted for review or that introduce functionality inconsistent with the reviewed submission. Google's policy is similarly purpose-based for updates delivered outside Play. **Concretely off-limits via OTA**: new native modules or code paths, new/expanded permissions, unlocking a fundamentally different feature set (especially anything that looks like dodging the in-app-purchase rules from Part 6), anything that changes the app's primary purpose. **Concretely fine**: JS logic bugfixes, UI tweaks, copy changes, A/B variants, remote-config values, non-code assets, and toggling feature flags that were already present and reviewed in the shipped binary.

**Forced update** is unrelated to delivery mechanism — it's app-side logic, checked on launch, comparing the running build number against a server-controlled minimum floor. Below the floor, the app blocks normal use with an "update required" screen linking to the store listing. This is the *only* lever against a bad **native** build already installed on real devices, since you cannot revoke or remotely disable an installed binary. It's a blunt, trust-costly tool from the user's side, so it's reserved for genuine severity — security vulnerabilities, backend contract breaks that make the old client actively malfunction, data-corruption bugs, legal deadlines — not "we'd like everyone on the latest version," which belongs to gentle in-app nudges instead.

The two tools compose with staged rollout (Part 8) into layered defense: rollout limits how many people ever encounter a bad build; OTA fixes what it structurally can without a store trip; forced update reaches backward to stop what OTA and rollout-halting can't touch — an already-installed dangerous native build. One structural gotcha ties them together: the forced-update gate's *own checking code* has to already be present and dormant in a version before you can ever use it to block that version's older peers — you cannot retroactively add the gate to builds that predate it, so it has to ship early, as permanent infrastructure, not bolted on reactively during an incident.

### Worked Example

A build has a native crash in a Bluetooth module when opening settings. This cannot be OTA'd — it's compiled native code, full stop; no JS bundle push touches it. The team judges severity: is this "just a crash on a rarely used screen" (normal staged release is enough) or "actively dangerous" (forced update warranted)? Say the crash also corrupts a locally cached auth token in a way that later causes failed logins — that crosses into data-integrity territory, so they act: halt the in-progress staged rollout of the bad build (Part 8, stops new spread), raise the forced-update floor above the bad build's number (stops existing installs from continuing to run it), and submit a fixed build through normal review as fast as the process allows. Separately, in the same release cycle, they notice a typo in an onboarding screen's copy — pure JS/text, no native or permission implications — and ship that fix instantly via OTA to everyone already on the current native build, no store trip needed.

### Check Yourself

1. Why can't a native crash ever be fixed via OTA, even a conceptually tiny one-line fix?
2. What's the difference between what "halt the rollout" protects and what "raise the forced-update floor" protects?
3. Why must forced-update gate-checking code be shipped in a normal release well before you need to use it?

<details><summary>Answers</summary>

1. OTA only replaces the JS bundle and assets that the native runtime interprets — it has no mechanism to alter already-compiled native instructions. Any native fix requires a recompiled binary and a new store submission, regardless of how small the fix conceptually is.
2. Halting a rollout stops the bad build from reaching new installers going forward but does nothing for people who already have it. Raising the forced-update floor reaches backward into devices that already installed the bad build and blocks them from continuing to use it until they update. They're complementary, not substitutes.
3. Because the gate only works if the running app already contains the code that checks the floor and shows the blocking screen — a build that predates that logic has no way to receive or obey a forced-update instruction, so it has to be baked into normal releases as standing infrastructure, ready before any specific incident arises.

</details>

---

## Part 10 — Two-Store Release Architecture

### The Handle

*You engineer one pipeline that safely feeds two moving gatekeepers — and assume every rule you memorized has already changed.* The architect's job is making safe, frequent, two-platform releases the default rather than a heroic act every time, by designing one system that accounts for everything in Parts 1–9 at once.

### The Mechanism

A mature release pipeline has to hold several disciplines simultaneously, each traceable back to an earlier rung. **Key custody and rotation** (Part 2): signing certificates and keystores are stored access-controlled, backed up, and — critically — enrolled in Play App Signing on Android so a lost upload key is recoverable rather than catastrophic; iOS certificate renewal and provisioning-profile expiry are tracked proactively, not discovered the day a release fails to sign. **Automated build, sign, and submit** (fastlane/EAS-shaped tooling): CI pipelines that produce a signed build, bump the build number automatically and monotonically (Part 4), and submit to both stores without a human manually clicking through App Store Connect and Play Console each time — because manual steps are exactly where key mishandling and version mistakes creep in.

**A coordinated cross-platform release cadence**: deciding, deliberately, whether iOS and Android ship in lockstep or independently, and what that implies for backend API compatibility windows — if a backend change requires a minimum client version, both platforms' forced-update floors (Part 9) need coordinated timing, not two teams independently guessing.

**A written release policy**, not tribal knowledge: staged-rollout percentages and the schedule for raising them (Part 8), numeric abort criteria for release health (a specific crash-free-rate drop that triggers an automatic halt, not a judgment call made under pressure at 2am), an OTA hotfix lane with its own scoping rules (Part 9) so a JS fix doesn't need to argue its way through the same review as a native one, and a forced-update floor policy defining what severity actually justifies pulling that lever.

**Privacy-declaration governance** (Part 7): an owner responsible for re-auditing the privacy label / Data safety form whenever a new SDK is added or an existing one updates, rather than treating the label as filled out once at launch and forgotten — this is a recurring process, not a one-time form.

**The surrounding compliance surface** that doesn't fit neatly into any single earlier rung but has to live somewhere in the pipeline: export compliance declarations (does the app use encryption in ways that trigger extra disclosure), age ratings kept accurate as content changes, and account-deletion requirements both stores now expect apps with accounts to support in-app, not just via a support email.

**Making the safe path the default path** is the organizing principle underneath all of this: a developer running the standard CI pipeline should *automatically* get monotonic build numbers, correctly signed builds, a staged rollout rather than 100% blast, and a privacy-label reminder when a new dependency is added — not have to remember every rule from Parts 1–9 by hand on every single release. And the final discipline is humility: every specific number in this guide — commission percentages, review-time expectations, exact policy carve-outs — is described qualitatively on purpose, because these have all moved before and will move again. The system should be built to re-verify current docs before a launch leans on any of them, not to trust what was memorized six months ago.

### Worked Example

A mid-size app with both iOS and Android clients, syncing to a shared backend. Their pipeline: a merge to `release` triggers CI, which builds both platforms, auto-increments build numbers per platform (Part 4), signs iOS via a certificate stored in a secrets manager (never on a developer laptop) and signs Android via a keystore enrolled in Play App Signing (Part 2), and submits both to their respective stores via fastlane. A written policy dictates: staged rollout starts at 2%, doubles every 24 hours if crash-free rate on the new build stays within 0.5% of the prior release's baseline, and auto-halts (paging on-call) if it drops further than that. A separate, faster OTA lane exists strictly for JS/asset fixes, scoped by an internal checklist matching Part 9's off-limits list, requiring one engineer's sign-off that nothing in the change touches native code or expands functionality beyond what was last reviewed. Privacy-label ownership sits with a specific engineer who's paged by a CI check whenever a new native dependency is added, prompting a manual SDK-behavior review before the next submission. Forced-update floors for both platforms are raised together, coordinated through the same backend-compatibility calendar that drives API deprecation timing. Before the next major regulatory-sensitive release (an EU rollout touching in-app purchase flows), the team explicitly tasks someone to re-read current Apple and Google policy on external payment links rather than act on what the team "knows" from two years ago — because Part 6 already told them that specific rule has moved multiple times.

### Check Yourself

1. Why does "making the safe path the default path" matter more than writing a good policy document?
2. Give one concrete way key custody (Part 2) and cross-platform release cadence intersect in a real incident.
3. Why does the architect's final discipline get framed as "humility" rather than "expertise"?

<details><summary>Answers</summary>

1. A policy document only helps if every release actually follows it; if the safe behavior (monotonic build numbers, correct signing, staged rollout, privacy-label checks) is automated into the default pipeline, individual developers don't have to remember and correctly apply every rule by hand on every release — which is where heroics and mistakes both come from.
2. If a signing key needs rotation (compromise, loss) on one platform, and the two platforms' forced-update floors are meant to move together for a backend compatibility reason, the rotation timeline and the coordinated floor-raise have to be planned together — rotating a key badly on one platform shouldn't silently desynchronize the cross-platform version floor the backend depends on.
3. Because the specific rules — commission rates, review-time expectations, policy carve-outs — have already changed multiple times industry-wide and will keep changing; treating any memorized specific as durable is exactly the failure mode this guide repeatedly warns against, so the mature move is building a system that re-verifies current docs before a launch leans on them, not one that trusts confidently-recalled facts.

</details>

---

## Closing Synthesis

Mobile release means handing a signed, sealed package to a gatekeeper you don't control and waiting — you never push straight to users the way a web deploy does (1); every build carries a cryptographic signature — certificates and provisioning profiles on iOS, a keystore ideally enrolled in Play App Signing on Android — proving authorship, and losing that signing identity can mean losing the ability to update your own app (2); before facing full public review you graduate a build through concentric rings of testers — TestFlight internal/external, Play's internal/closed/open tracks — each ring wider and slower than the last (3); every app tracks a human-meaningful marketing version alongside a machine-facing build number that must climb monotonically or the upload is rejected outright (4); full review is a human-plus-automated gate checking both the binary and its metadata against a long rulebook, and the fastest rejections are the boring ones — crashes, broken features, misleading listings — with rejection starting a fix-and-resubmit loop, not a final verdict (5); anything digital consumed inside the app generally must transact through the platform's own billing at a commission, with required subscription disclosures and restore-purchase support, and routing around it is one of the largest rejection surfaces (6); both stores require a self-declared, honest data label that has to match actual runtime behavior — including whatever third-party SDKs silently collect — with iOS layering an explicit tracking-consent prompt on top (7); production release is a valve opened gradually while watching crash-free and ANR metrics, and the defining asymmetry is that halting a rollout only protects users who haven't updated yet — you can never recall an installed build, only roll forward with a fix (8); OTA tooling can re-paint the JS/asset layer without a store trip but never native code and never to smuggle in what review would have rejected, while a forced-update floor is the on[truncated]

If you can narrate that paragraph from memory, in either direction, and back each clause with the mechanism underneath it, you have the whole subject.
