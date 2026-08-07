# The Channels
> Email, in-app, push, and SMS each have a grain — reach, latency, cost, richness, intrusiveness, consent — that makes them good for some messages and wrong for others.

**Tier:** 2/10 - The Channels | **Lesson handle:** `the-channels`

## Intuition

Wood has a grain. Cut with it and the wood splits clean; cut against it and you tear the fibers, and the piece comes out ragged no matter how sharp the saw. Notification channels have a grain the same way. Email, in-app, push, and SMS are not four interchangeable pipes for the same water — each one is shaped by physical and social constraints that make certain messages flow naturally and others tear.

Push notifications interrupt a person mid-task on a device they're holding. SMS lands on a phone number that used to mean "emergency" and mostly still does, in the user's head, even if their inbox says otherwise. Email sits in a queue the user checks on their own schedule, more archive than alarm. In-app messages only exist for someone who already opened your product — they're free real estate that costs nothing to send and nothing to regret.

If you don't learn the grain, you'll reach for whichever channel is easiest to integrate, or whichever one your instincts say is "the important one," and you'll cut against it constantly. The password reset that sits unread in an inbox for six hours because it went to email. The "welcome to your trial" push that yanked someone out of a meeting. The reactivation SMS that made someone believe, for one heart-dropping second, that something had gone wrong with their bank account. These are all grain violations, and every one of them costs trust.

## What's actually happening

Each channel can be described along the same six dimensions. Learn these once and you can reason about any future channel a vendor invents — the same axes will still apply.

**Reach** — What fraction of your users can this channel actually touch? Email reach is close to universal for any signed-up user (everyone has an address, even if it's stale). Push reach is conditional and often startlingly low: the user must have installed your app, granted OS-level permission, and kept notifications on — each step sheds people, and app-store data has repeatedly shown default opt-in rates for push permission sitting well under half in some categories. SMS reach requires a phone number and, in most jurisdictions, explicit consent to text it. In-app reach is technically 100% for anyone who opens the app, but that's the catch: it only reaches people who show up on their own.

**Latency** — How fast does it land in front of a human, not just how fast does it leave your server? Push and SMS are near-instant and visible even when the app is closed, which is why they own the "your ride is here" and "your code is 483920" use cases. Email is asynchronous by design — the send might be instant, but the read might be six hours or six days later. In-app is instant only while the user is present; if they're not in the app, the message just waits in a queue with zero interruption power, for better or worse.

**Cost** — Per-message cost varies by orders of magnitude. Email and in-app messages, delivered through a competent provider, cost fractions of a cent each and the marginal cost of one more email approaches zero. SMS carries real per-message carrier costs that add up fast at volume, and international SMS is markedly more expensive still. Push sits close to free at the API layer (APNs and FCM don't meaningfully charge per message) but costs you the scarcer resource of the user's tolerance.

**Richness** — How much can you actually put in the message? Email supports full HTML, images, tables, long-form copy — it's the only channel built for a genuine document. In-app can borrow your whole UI toolkit — buttons, rich components, deep links that resolve instantly since you're already in the app. Push is deliberately terse: a title, a body of a sentence or two, maybe one action button, rendered by the OS and clipped if you go long. SMS is the most restrictive of all — plain text, historically capped around 160 characters before splitting into multi-part messages, no formatting, and links look like the raw URLs they are.

**Intrusiveness** — How much does receiving this message cost the user's attention right now, uninvited? Push is the most intrusive channel that still asks permission — it can vibrate a phone in someone's pocket during dinner. SMS carries even higher perceived urgency because of its history as an emergency/OTP channel; an unexpected SMS reads as "something happened," not "here's an update." Email is the least intrusive — it waits in a folder and interrupts nothing. In-app is the least intrusive of all in one sense (the user opened the app voluntarily) and yet can be the most annoying in another (a modal blocking the screen the instant they open it).

**Consent** — What does the user have to agree to before you're allowed to use the channel, and how expensive is it to violate that agreement? Email requires an address and, for marketing mail, an opt-in plus a working unsubscribe. Push requires an explicit OS permission prompt the user can revoke at any time from settings. SMS carries the strictest consent bar of the four — in the US, TCPA exposes senders to statutory damages *per message* for unsolicited texts, which is a different order of legal risk than a CAN-SPAM violation. In-app requires no external consent at all, because the user consented the moment they logged in — but that "free" consent is exactly why it's the easiest channel to abuse into a wall of unread badges.

> **Common misconception:** "Push is the most reliable way to reach someone urgently." In practice push has some of the *lowest* guaranteed reach of the four channels — it depends on a chain of opt-ins (app installed, notifications enabled, device online, OS not throttling background delivery) that SMS and email don't share. Push is fast *when it lands*, but "when it lands" is doing a lot of work in that sentence. For anything truly urgent and high-stakes (a security alert, a two-factor code), SMS or a push-with-email-fallback chain will outperform push alone.

The table below is the cheat sheet — the one artifact worth memorizing from this lesson.

| Dimension | Email | In-App | Push | SMS |
|---|---|---|---|---|
| Reach | Near-universal (any signed-up user) | Only while user opens app | Conditional — install + OS opt-in required | High, but consent-gated |
| Latency | Asynchronous — minutes to days | Instant, but only if present | Near-instant when it lands | Near-instant |
| Cost per message | Very low | Very low | Very low (API-side) | Meaningfully higher, scales with volume |
| Richness | Full HTML, images, long copy | Full UI components | Short text, 1-2 actions | Plain text, ~160 chars/segment |
| Intrusiveness | Low — waits for the user | Low to moderate — user-initiated | High — interrupts in the moment | Highest — reads as urgent/emergency |
| Consent bar | Moderate (opt-in + unsubscribe for marketing) | None (implicit via login) | OS-level explicit permission | Strictest — TCPA per-message exposure (US) |
| Best for | Records, receipts, digests, long-form | Contextual, in-session prompts | Time-sensitive, app-open nudges | OTP, urgent alerts, appointment reminders |

**Why this shape exists, not just what it is:** every one of these constraints traces back to who owns the last inch of delivery. Email is owned by the mail client and the user's own triage habits — nobody can force a read. In-app is owned by *you*, the product — which is why it's cheap and low-risk, but also why it's invisible to anyone not currently inside your walls. Push is owned by the OS vendor (Apple, Google), who treats notification real estate as a scarce, tightly gated resource on the user's behalf — hence the permission prompt, hence the character limits, hence the ease of being disabled. SMS is owned by telecom carriers and regulators who built the channel around emergency and person-to-person use, and the law (TCPA, CASL, and equivalents elsewhere) still enforces that original intent. Once you see "who's the gatekeeper," the whole shape of each channel's constraints stops looking arbitrary.

```mermaid
flowchart TD
    A["Who ultimately controls whether\nthis message reaches the human?"] --> B{Is the user\ncurrently in your app?}
    B -->|Yes| C[In-App: free, rich, but only heard right now]
    B -->|No| D{Does it need to interrupt\nthem right now?}
    D -->|Yes, urgent/time-sensitive| E{Is it truly critical\nor security-related?}
    E -->|Yes — OTP, fraud alert| F[SMS: highest urgency signal,\nhighest consent bar]
    E -->|No — just time-sensitive| G[Push: fast if opted in,\nbut reach is conditional]
    D -->|No, can wait| H[Email: richest format,\nasync, near-universal reach]
```
**Takeaway: the channel decision is really a question of who owns delivery and how much interruption the message deserves — not which channel is "best."**

## The workflow (copy this)

A repeatable way to reason about any message before you decide where it goes:

1. **Name the message's job.** Is it a record (receipt, invoice), a nudge (re-engage, complete your profile), an alert (something needs action now), or a credential (OTP, password reset)? The job constrains the channel before anything else does.
2. **Ask if it's transactional or marketing.** This is the single most consequential fork in the entire system — get it wrong and you inherit legal risk and provider blocklisting downstream (covered fully in Lesson 3). A rough test: would a reasonable user be surprised or annoyed *not* to receive this because they need it to use your product? If yes, transactional. If it exists to bring them back or sell them something, marketing.
3. **Check reach for the message's audience.** Does the *specific user* you're notifying have push enabled? A phone number on file? An email that hasn't bounced? Reach is per-user, not per-channel-in-the-abstract — plan for the channel to be unavailable and know your fallback.
4. **Match urgency to intrusiveness.** A message that must be seen in the next five minutes justifies push or SMS's intrusiveness. A message the user can see whenever belongs in email or the in-app inbox, where it costs nothing to wait.
5. **Match content shape to richness.** A monthly summary with charts is an email. A one-line "your table is ready" is push or SMS. A "review this before it expires" with a button is in-app or push with a deep link.
6. **Verify consent exists for the channel you picked.** Confirm you have a lawful basis to use this channel for this user for this message type *before* wiring the send — not after a complaint.
7. **Pick a fallback, don't pick a single point of failure.** If push doesn't land (not opted in, device offline) does the message matter enough to retry on email? Decide this explicitly rather than letting silence be the default outcome.

## Produce the artifact

Build a **channel decision matrix** for a small, realistic notification set — the kind of table a team would actually pin to a wiki page. Take five message types from a mid-size product (e.g., a project-management SaaS tool) and, for each, fill in: message type, transactional or marketing, chosen primary channel, chosen fallback channel, and one sentence of *why* grounded in the six dimensions above.

Example starting row:

| Message | Type | Primary Channel | Fallback | Why |
|---|---|---|---|---|
| Password reset link | Transactional | Email | None (email is the only channel with the necessary identity binding) | Needs full richness (a clickable secure link) and no urgency beyond "soon"; low intrusiveness is fine since the user initiated the request |

Now do the same for: a "your invoice failed to charge" alert, a "teammate mentioned you in a comment" notification, a "we miss you, come back" re-engagement message, and a "your scheduled export is ready to download" message. For each, write the *why* in your own words using the reach/latency/cost/richness/intrusiveness/consent vocabulary — that's the actual skill this lesson is building, not the specific answers.

## Pitfalls

- **Treating push as "the fast one" without checking opt-in reality.** A large fraction of your users may never see a push notification at all because they declined the permission prompt or later muted it in OS settings. Design as if push is a bonus channel for the subset who opted in, never the sole path to something important.
- **Using SMS for anything the user didn't explicitly sign up to receive by text.** Beyond the legal exposure (TCPA-style statutory penalties apply per message in the US), SMS's cultural weight as an "emergency" channel means unsolicited texts read as alarming even when the content is mundane, which burns trust fast.
- **Cramming email-length content into push or SMS.** The OS truncates long push bodies with an ellipsis; SMS silently splits into multiple billed segments or gets rejected by some carriers past certain lengths. If the content needs more than a sentence, it needs a different channel, not a longer notification.
- **Using in-app as a dumping ground because it's "free."** Because in-app costs nothing to send and carries no legal consent requirement, it's tempting to route everything there "just in case." The result is a bell icon with 47 unread items nobody will ever triage — which defeats the channel's whole advantage of being contextual and low-friction.
- **Picking a channel by team convenience instead of message shape.** "We already have SendGrid wired up, let's just email it" is how time-sensitive alerts end up sitting unread for eight hours. The channel serves the message, not the other way around.
- **Forgetting that channel choice and consent are the same decision.** You cannot separate "which channel fits this message" from "do we have the right to use that channel for this user." A channel that fits perfectly but lacks consent is not a channel you have.

## Terms used

- **Reach** — the fraction of your addressable users a channel can realistically deliver to, accounting for opt-in and technical prerequisites.
- **Latency** — the typical time between send and the message being seen by a human, not just leaving your server.
- **Richness** — how much content (formatting, length, interactivity) a channel can carry per message.
- **Intrusiveness** — how much a message interrupts whatever the user was doing when it arrived.
- **Transactional message** — a message the product owes the user because of something they did (receipt, password reset, delivery status); generally exempt from marketing opt-out rules but still bound by anti-spam basics.
- **Marketing message** — a message sent to promote engagement, retention, or sales, requiring explicit opt-in/opt-out handling under most regulations.
- **APNs / FCM** — Apple Push Notification service and Firebase Cloud Messaging, the OS-level gatekeepers that actually deliver push notifications to devices.
- **TCPA** — the US Telephone Consumer Protection Act, which governs consent for SMS and calls and carries per-message statutory damages for violations.
- **Fallback chain** — a predetermined sequence of channels tried in order (e.g., push, then SMS, then email) when the preferred channel is unavailable or unconfirmed.

## Going deeper

- Read Apple's Human Interface Guidelines section on notifications and Google's Android notification design guidance — both describe, from the OS vendor's side, exactly why push is deliberately terse and permission-gated. Seeing the gatekeeper's own reasoning makes the constraints feel like design decisions rather than arbitrary limits.
- Look up your jurisdiction's SMS consent rules (TCPA in the US, CASL in Canada, GDPR-adjacent rules in the EU) before shipping any SMS feature — the rules genuinely vary and "we'll just add an unsubscribe link" is not always sufficient for SMS the way it is for email.
- If your team uses a delivery provider (Twilio, SendGrid, OneSignal, etc.), read their own "which channel for which use case" guidance — providers that operate across multiple channels tend to publish comparison content that's a useful sanity check against this lesson's framework, though remember they have an incentive to sell you all four.

## Check yourself

1. Why can push notifications not be treated as a universally reliable "instant reach" channel, even though delivery from the API is fast?
2. A team wants to send a "your subscription renews in 3 days" notice. Walk through the six dimensions and argue for a channel (or fallback chain).
3. Why does SMS carry a stricter consent requirement than email in most jurisdictions? What does that difference trace back to?
4. What makes in-app notifications simultaneously the "cheapest" and the "easiest to abuse" channel?
5. A password reset email and a "flash sale ends in 1 hour" email both go out over the same channel. What differs about them from a *decision-making* standpoint, even though the channel choice is identical?

<details><summary>Answers</summary>

1. Push reach is conditional on a chain of opt-ins the sender doesn't control — app installed, OS permission granted, notifications not later muted, device online. The API call succeeding only means the request reached Apple/Google's servers, not that it reached the human.
2. Reach: needs to hit users regardless of app-open state, so not in-app alone. Latency: doesn't need instant delivery — 3 days out is not urgent. Richness: a sentence is enough, doesn't need HTML. Intrusiveness: low urgency means a low-intrusion channel is appropriate — email fits well, with in-app as a companion for anyone who opens the app in that window. Consent: transactional (billing-related), so no marketing opt-in required. Likely answer: email primary, in-app secondary; push/SMS would be overkill and mismatched to urgency.
3. SMS's cultural and legal history treats it as a channel for urgent/emergency and person-to-person communication, and unsolicited texts carry real intrusiveness (interrupting a phone in someone's hand) plus historical spam abuse via carrier networks. Regulators (TCPA in the US) responded with per-message statutory damages, a materially higher bar than email's opt-out-based regime.
4. In-app requires no external consent (the login itself is the consent) and costs nothing to send, which makes it the easiest channel to reach for. But because there's no opt-in friction stopping teams from overusing it, and no character/format limits forcing restraint, it's the channel most likely to accumulate into an ignored pile the user stops checking.
5. The channel is the same, but they sit on opposite sides of the transactional/marketing line: the password reset is something the user needs to complete an action they initiated, exempt from opt-out rules and expected regardless of marketing preferences; the flash-sale email exists to drive revenue and must respect the user's marketing opt-in/opt-out status. Sending both through the same "email" pipe without distinguishing them is exactly the mistake the next lesson's channel-selection rule exists to prevent.

</details>

## TL;DR

- Every channel has a grain — reach, latency, cost, richness, intrusiveness, consent — shaped by who actually controls the last inch of delivery (mail client, your app, the OS vendor, or telecom carriers/regulators).
- Email: near-universal reach, asynchronous, richest format, lowest intrusiveness — best for records, receipts, digests, and anything that can wait.
- In-app: free and rich, but only reaches users who are currently present — best for contextual, in-session prompts; easiest channel to overload into an ignored pile.
- Push: fast when it lands, but reach is conditional on OS-level opt-in that a meaningful share of users decline or later disable — best for time-sensitive nudges to engaged users, never the sole path for something critical.
- SMS: highest urgency signal, most restrictive format, strictest consent bar (TCPA-style per-message legal exposure) — best for OTPs, fraud alerts, and appointment reminders users explicitly signed up for.
- Match urgency to intrusiveness and content shape to richness before picking a channel; pick fallbacks explicitly instead of letting silence be the default outcome.
- Channel choice and consent are the same decision — a channel that fits the message but lacks consent is not an available channel.
