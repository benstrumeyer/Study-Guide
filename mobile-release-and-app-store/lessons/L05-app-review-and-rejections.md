# App Review and Why Apps Get Rejected
> Review is a human-plus-automated gate against a long rulebook, and the fastest rejections come from crashes, broken features, and misleading metadata.

**Tier:** 5/10 - Review Candidate | **Lesson handle:** `app-review-and-rejections`

## Intuition

You've signed your build (Tier 2), run it through TestFlight or a Play testing track (Tier 3), and bumped the version and build number correctly (Tier 4). Now you submit for real. What happens next is not a compiler, not a linter, and not a simple pass/fail script — it's a review pipeline that mixes automated scanning with human judgment, checking your app against a rulebook that is long, partly public, partly discretionary, and updated more often than anyone reads it end to end.

Think of it less like a CI pipeline and more like airport security plus a human customs officer. The automated scanner (the "CI pipeline" part) catches the mechanical stuff fast — crashes on launch, missing permission strings, disallowed API usage, binary-level policy violations. The human reviewer (the "customs officer" part) actually uses your app for a few minutes, clicks around, and judges things a machine can't: does this app do what the store listing claims? Is this content appropriate? Is this login flow actually functional, or does it 404 the moment you tap "Sign in with Apple"? Both apple and google run review this way, in some blended form: automated pre-checks plus human eyes on the disputed or judgment-heavy cases.

The mental model that matters most: rejection is not a verdict, it's a loop iteration. You submit, you may get rejected, you read the reason, you fix it, you resubmit. Most working apps go through this loop at least once. The goal of this lesson is to help you spend as few iterations as possible by understanding what reviewers actually check and in what order they tend to find things.

## What's actually happening

### Two rulebooks, one shared shape

Apple's App Review Guidelines and Google Play's Developer Program Policies are separately maintained, separately worded, and cover some ground the other doesn't. But structurally they rhyme. Both organize rules into similar buckets:

- **Safety / content** — no illegal content, no hate speech, appropriate age ratings, no apps that exist purely to harass or defraud.
- **Performance** — the app must actually launch, must not crash, must not be an unfinished placeholder ("beta," "demo," "coming soon" builds are rejected).
- **Business** — how you charge money, what you're allowed to sell through in-app purchase versus external payment (covered in depth in Tier 6), no misleading pricing.
- **Design / UX** — the app must be a genuinely native, functional experience — not a repackaged website with no added value, not a copy of another app, not spam.
- **Legal** — privacy policy required, data handling disclosed, compliance with local laws for regulated categories (finance, health, gambling).

Neither company publishes an exhaustive, mechanically checkable rulebook, because much of it is deliberately about intent and quality, which resists precise codification. That ambiguity is a permanent feature of both platforms, not a documentation gap that will someday close.

### The pipeline: automated first, human for the ambiguous

When you submit a build, it typically goes through automated static and dynamic analysis first — this is where crash-on-launch, disallowed private API usage, malware signatures, and missing required metadata get caught, often quickly, without a person looking at it. Apps that fail automated checks get bounced without ever reaching a human reviewer.

Builds that clear automated checks proceed to human review for the judgment calls: does the app work as described, is the content appropriate for its declared age rating, does the account-deletion flow (a specific, commonly-checked requirement) actually delete the account, does an app that claims to be a game actually behave like one rather than a gambling app in disguise.

Google's Play Console is more transparent about pairing this with a **pre-launch report** — automated crawling of your app on real device configurations that surfaces crashes, accessibility issues, and security findings *before* you even submit for the review that gates public release. Apple does not offer an equivalent automated pre-check tool as part of the standard submission flow; the closest analog is your own testing through TestFlight, plus tools like Xcode's built-in analyzers, before you submit.

Do not treat vague or slow-feeling review outcomes as a sign you can predict exact turnaround. Review timing is qualitatively described by both companies as variable — it depends on submission volume, app complexity, and whether your app trips a flag requiring deeper manual look. Do not plan a launch around a specific number of days; build in schedule slack instead.

### The reject-fix-resubmit loop

A rejection is not the end of anything — it's a structured piece of feedback. Both stores return a reason, and Apple's Resolution Center additionally lets you message the reviewer directly to ask clarifying questions or push back if you believe the rejection was a mistake (there's also a formal App Review Board appeal path for genuine disagreements). Google's rejections come with a policy citation and, for many categories, a path to request a human re-review if you believe an automated decision was wrong.

The loop looks the same regardless of store:

1. Submit the build.
2. Wait for a decision (approved, rejected, or in some cases "metadata rejected" without touching the binary).
3. If rejected: read the specific reason and guideline citation.
4. Fix the actual cause — not just what you *guess* the cause is.
5. Resubmit (sometimes just updated metadata, sometimes a new build).
6. Repeat until approved.

The costly mistake is guessing at the fix instead of reading the citation carefully, submitting a hasty patch, and drawing a second, unrelated rejection because you didn't actually understand the first one. Read the whole rejection message before touching code.

```mermaid
flowchart TD
    A[Submit build] --> B{Automated checks}
    B -- fail --> R1[Rejected: crash, missing metadata,\ndisallowed API, malware signature]
    B -- pass --> C{Human review}
    C -- fails guideline --> R2[Rejected: broken feature,\nmisleading listing, policy violation]
    C -- passes --> D[Approved]
    R1 --> E[Read citation, fix root cause]
    R2 --> E
    E --> A
    D --> F[Released per Tier 3/8 rollout policy]
```
**Takeaway: automated checks catch mechanical failures fast; human review catches judgment failures; either path loops back through fix-and-resubmit until approved.**

### The fastest, most common rejections

Across both platforms, the same handful of failure categories account for the bulk of avoidable rejections. In rough order of "how fast and how often this trips reviewers":

1. **Crashes and bugs.** The single fastest way to get rejected is an app that crashes on launch, on a core flow, or on a specific device/OS combination the reviewer happens to test on. This is also the most avoidable — it means you shipped something you didn't adequately test across device and OS variety before submitting.
2. **Broken or incomplete features.** Login flows that don't authenticate, buttons that go nowhere, "coming soon" placeholders, demo accounts that don't work when the reviewer tries them. Reviewers are explicitly instructed to actually use the app, not just skim the listing.
3. **Misleading metadata.** Screenshots that show functionality the app doesn't have, a description that overpromises, a title stuffed with unrelated keywords, an age rating that doesn't match actual content. This is a "your words don't match your app" failure and it's treated seriously because it's a trust violation with the end user, not just a technicality.
4. **Missing or broken required flows.** Account deletion (both stores now require it if you allow account creation), a working privacy policy link, a functional way to restore purchases, a required demo account for reviewers to test gated content.
5. **Guideline violations that are content or business-model based.** Payment flows that circumvent the platform's commission (Tier 6 territory), inappropriate content for the declared age rating, spam or clone apps, apps that are just a WebView wrapper around a website with no native value add.

> **Common misconception:** "If my app works fine on my own device, it'll pass review." Reviewers test across a spread of devices, OS versions, and network conditions you may not have covered, and they specifically probe edge cases like signing in with a fresh account, denying a permission prompt, or losing network mid-flow. An app that only ever ran on your one physical test device and the simulator has not actually been tested for review-readiness.

### Reviewer accounts and reproducibility

Both stores expect you to make the app reviewable end to end. If any part of your app is gated behind login, paid subscription, or a special account state (like an enterprise-only feature), you must supply working demo credentials or a way for the reviewer to bypass the gate — this is submitted as reviewer notes alongside your build. A shockingly common self-inflicted rejection is submitting an app where the demo account you provided doesn't actually work, because it was never re-tested after the last backend change. This is worth treating as a build-time check, not an afterthought typed in five minutes before hitting submit.

### Metadata review is a separate, faster lane

Both Apple and Google let you update store listing text, screenshots, and keywords independently of shipping a new binary. This "metadata-only" review path is generally handled faster and more mechanically than a full binary review, because there's no functional testing to do — it's checking that your words and images comply with content and accuracy policy. Knowing this matters operationally: if you only need to fix a screenshot or a misleading sentence in your description, you often don't need to cut a whole new build and go through the full review queue again — check whether your platform allows a metadata-only resubmission for the specific rejection you got.

## The workflow (copy this)

A pre-submission checklist that catches the majority of avoidable rejections before you ever hit "submit":

1. **Test on real, varied devices** — not just your primary dev device. Cover at least one low-end/older OS version and one current one.
2. **Walk every user-facing flow with a fresh account** — signup, login, permission prompts (accept and deny both), payment/subscription flow, account deletion, logout.
3. **Kill the network mid-flow at least once** — confirm the app fails gracefully, not with a crash or infinite spinner.
4. **Re-read your own store listing against the actual app** — do the screenshots match current UI? Does the description claim anything the app doesn't do? Is the age rating accurate to current content?
5. **Prepare reviewer notes** — working demo credentials, a plain-language note on anything unusual (e.g. "this feature requires physical hardware, here's a video"), and confirm those credentials still work today, not last month.
6. **Check your metadata against the platform's current content and business policy** — pricing display, subscription terms, any regulated-category requirements (health, finance, gambling, kids).
7. **Submit.**
8. **If rejected: read the full citation before writing any code.** Identify whether it's an automated (mechanical) or human (judgment) rejection — the tone and specificity of the message usually tells you.
9. **Fix the root cause, not the symptom** — if reviewer notes say the demo login failed, don't just resubmit the same credentials with a hopeful retry; verify them yourself first.
10. **Resubmit** — metadata-only if the fix was purely listing content, full build if you touched the binary.
11. **If you believe the rejection is mistaken, use the platform's appeal or reviewer-contact channel** rather than repeatedly resubmitting the same unmodified build.

## Produce the artifact

Build a **pre-submission review checklist** for a real or hypothetical app you're shipping. Write it as a markdown checklist with these sections, filled in with specifics for your app (not generic placeholders):

- **Core flows to walk fresh**, listing each screen/action by name.
- **Device/OS matrix** you'll test on before submitting.
- **Reviewer notes draft** — the actual text you'd paste into the submission form, including demo credentials or access instructions.
- **Metadata audit** — for each store listing asset (title, subtitle/short description, full description, screenshots, age rating), a one-line note on whether it currently matches the app truthfully.
- **A "kill switch" list** — the 3-5 things most likely to get *your* specific app rejected, based on what it does (e.g. an app with in-app purchase should list "subscription terms visible before purchase" and "restore purchases button works").

This artifact should be reusable — the next time you submit an update, you re-run the same checklist rather than re-deriving it from memory.

## Pitfalls

- **Guessing at the fix instead of reading the full rejection text.** The citation usually names the specific guideline; skimming and assuming leads to a second, different rejection.
- **Treating your one dev device as sufficient testing.** Reviewers use varied hardware and OS versions; an app that only works on your iPhone 15 Pro Simulator is not review-tested.
- **Letting demo/reviewer credentials go stale.** Backend changes, expired test data, or a database reset silently break the account you told the reviewer to use.
- **Screenshots and descriptions drifting from the actual UI** after a redesign, without anyone updating the store listing to match.
- **Submitting a build with debug flags, placeholder content, or "TODO" text still visible** — reviewers treat this as an incomplete app, not a minor oversight.
- **Resubmitting the identical build hoping for a different human reviewer** without changing anything — this wastes a review cycle and, on some rejection types, can be flagged as evasive.
- **Assuming a rejection reason is exhaustive.** A rejection may only list the first blocking issue found; fixing it can surface a second one on the next pass. Don't be surprised by "another" rejection after a good-faith fix — recheck against the full checklist, not just the last cited issue.
- **Ignoring age-rating and content-policy mismatches** because "the core feature is fine" — a single inappropriate piece of user-generated content example in a screenshot, or an inaccurate content rating, is enough to trigger rejection on its own.
- **Not distinguishing metadata-only rejections from binary rejections**, and cutting a whole new build (with a new build number, per Tier 4) when only the listing text needed fixing.

## Terms used

- **App Review Guidelines (Apple) / Developer Program Policies (Google)** — the platform-specific rulebooks review is judged against; separately maintained, overlapping in structure.
- **Automated review / static-dynamic analysis** — the machine-run pre-check pass for crashes, disallowed APIs, and malware signatures, ahead of any human look.
- **Human review** — a person actually using the app to judge functionality, content, and listing accuracy.
- **Pre-launch report (Google Play)** — an automated crawl across device configurations that surfaces crashes and issues before/alongside review.
- **Metadata rejection** — a rejection of only the store listing (text/images), resolvable without a new binary.
- **Reviewer notes** — the free-text field and demo credentials you submit alongside a build to help a human reviewer test gated functionality.
- **Resolution Center (Apple)** — the messaging channel for discussing or appealing a specific rejection with App Review.
- **Appeal / re-review** — the formal path on both platforms to contest a rejection you believe is mistaken, separate from a routine resubmission.

## Going deeper

- Read Apple's App Review Guidelines and Google Play's Developer Program Policies directly at least once end to end — this lesson summarizes shape, not substitutes for the source text, and both are updated on their own schedule.
- Search each platform's official documentation for "common rejection reasons" — both publish qualitative guidance on what trips reviewers most, without giving numeric statistics.
- Look at your own store listing's public rejection history if your organization has submitted before — patterns repeat within a team/app more than people expect.
- Tier 6 (Toll Collector) goes deep on the in-app purchase and subscription rules that are a major recurring rejection surface of their own.
- Tier 7 (Label Maker) covers the privacy-label accuracy requirements that intersect with "misleading metadata" rejections.

## Check yourself

<details>
<summary>Questions</summary>

1. Why does review typically run automated checks before human review, rather than the reverse or a single combined pass?
2. Name three of the most common categories of fast, avoidable rejections described in this lesson.
3. What's the difference between a metadata rejection and a full binary rejection, and why does that difference matter operationally?
4. Why is providing working reviewer/demo credentials part of your responsibility, not just a courtesy?
5. What should you do first after receiving a rejection, before writing any fix?

</summary>
</details>

<details>
<summary>Answers</summary>

1. Automated checks are cheap and fast, so they filter out mechanical failures (crashes, disallowed APIs, malware signatures) before spending human reviewer time on apps that wouldn't pass anyway; human review is reserved for judgment calls a machine can't make (content appropriateness, listing accuracy, whether a feature genuinely works).
2. Any three of: crashes/bugs, broken or incomplete features, misleading metadata, missing required flows (like account deletion or working demo access), and content/business-model guideline violations.
3. A metadata rejection only concerns store listing text/images and can typically be fixed and resubmitted without a new build or build-number bump; a binary rejection requires code changes, a new build, and a full review pass. Operationally, conflating them wastes a build cycle when only the listing needed a fix, or under-fixes a problem that actually required a code change.
4. Because reviewers must be able to actually exercise gated functionality (login-only features, paid tiers, enterprise-only screens) to evaluate the app; if the credentials you provide don't work, the reviewer can't test the app as intended and will reject it — the burden of making review possible is on the submitter, not the reviewer.
5. Read the full rejection text and cited guideline carefully to understand the actual root cause, rather than guessing and patching a symptom, which risks a second unrelated rejection on resubmission.

</summary>
</details>

## TL;DR

- App review is a two-stage pipeline: fast automated checks for mechanical failures, then human judgment review for functionality, content, and listing accuracy.
- The fastest, most common rejections are crashes, broken/incomplete features, and misleading metadata — all avoidable with real pre-submission testing.
- Rejection is a loop, not a verdict: read the citation, fix the root cause, resubmit — and use the appeal/resolution channel if you genuinely disagree.
- Provide working reviewer/demo credentials and re-verify them before every submission — stale credentials are a common self-inflicted rejection.
- Metadata-only issues can often be fixed without cutting a new binary; know which lane your rejection falls into before you start coding.
- Review timing is variable and undocumented in exact terms by either platform — plan schedule slack, not a specific day count.
- Both stores' rulebooks share structure (safety/content, performance, business, UX, legal) even though wording and specifics diverge.
- A rejection reason may not be exhaustive — fixing the cited issue can surface another on the next pass; recheck your full pre-submission checklist, not just the last citation.
