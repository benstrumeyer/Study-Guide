# Preferences and Consent
> The preference center is where you keep the right to keep messaging people — treat it as a product surface, not a compliance afterthought.

**Tier:** 7/10 - Preferences and Consent | **Lesson handle:** `preferences-unsubscribe-legal`

## Intuition

Every notification system eventually meets the same fork in the road: a user who wants order-shipped emails but not the weekly digest, wants push for mentions but not for marketing, wants SMS for two-factor codes and nothing else. If your only lever is a single global "unsubscribe," you've built a blunt instrument that forces a binary choice — all or nothing — on people who actually have nuanced preferences. Most of them will pick "nothing," and you'll have lost a channel to a user who might have kept three of your five notification types if you'd only asked properly.

The preference center is the negotiated treaty between what you want to say and what the user wants to hear. Get it right and you keep permission to reach people for the messages that matter. Get it wrong — bury the unsubscribe link, ignore stated preferences, or dress marketing up as a "service update" to dodge an opt-out — and you don't just annoy one user, you risk your domain's sender reputation (last lesson's rung) and your legal standing (this lesson's other half).

There's a second, quieter reason to take this seriously: the transactional/marketing line, introduced back in Lesson 3, isn't just an internal taxonomy anymore — here it becomes the legal and ethical fence you must not climb over. A password reset email is not a suggestion. A "you might also like" email is. Preferences and consent only work if that boundary is airtight, because the whole system depends on some messages being un-optional and everything else being negotiable.

## What's actually happening

Three separate ideas get conflated under "unsubscribe," and pulling them apart is the core skill of this lesson.

**Preference granularity.** A preference center is a matrix: topics (or notification types) on one axis, channels on the other. "Order updates" might be email + push + SMS, all on by default. "Product tips" might be email-only, off by default. "Weekly digest" is a frequency choice layered on top of a topic. The naive version — one unsubscribe link, one global boolean — throws away information the user is trying to give you: they don't hate you, they hate one specific thing you keep sending.

**Consent and the legal floor.** Different jurisdictions and channels impose different minimums, and none of them are optional:
- **CAN-SPAM** (US email): requires a visible, working unsubscribe mechanism, honored within a defined window, plus accurate header/from information and no deceptive subject lines. It does not require opt-in before the first marketing email — an existing business relationship is enough to email once — but it does require an easy way out.
- **GDPR** (EU/EEA, and in practice anyone emailing EU residents): generally requires affirmative opt-in consent before marketing communication, not just an opt-out after the fact. Consent must be specific, informed, and freely given — a pre-checked box doesn't count.
- **TCPA** (US phone/SMS): governs SMS and calls specifically; requires prior express consent to text someone, with a stricter bar for marketing texts than for transactional ones, and mandates STOP-keyword honoring.
- **CASL** (Canada): similar to GDPR in spirit — opt-in consent (express or implied) required for commercial electronic messages, with its own unsubscribe and identification rules.

You don't need to be a lawyer to build this system, but you need the shape: some regimes are opt-out (default on, must offer exit), some are opt-in (default off, must earn permission first), and SMS carries its own extra layer of consent requirements regardless of jurisdiction. Your preference center's defaults have to be aware of which regime applies to the recipient — which in practice often means defaulting to the stricter regime (opt-in) globally rather than maintaining per-region default logic you're likely to get wrong.

**The laundering trap.** The single most common way teams break this system is smuggling marketing content into a transactional envelope to dodge unsubscribe rules — "your weekly account summary" that's 80% upsell, or a shipping notification with a large embedded ad. Regulators and mailbox providers both watch for this pattern, and it erodes the one channel (transactional) that's supposed to be unconditionally reliable. The fix is definitional, not technical: decide what counts as transactional (triggered by a user's own action, required for them to use the product, not optional) versus marketing (anything designed to prompt engagement, purchase, or growth) and hold that line even when marketing wants "just one more banner" on the receipt email.

> **Common misconception:** "Unsubscribe" and "consent" are the same lever. They aren't. Unsubscribe is a topic/channel-level *revocation* mechanism you must always provide. Consent is the *permission you needed before sending in the first place* for certain channels and jurisdictions (opt-in SMS, opt-in EU marketing email). A compliant system needs both — an unsubscribe link doesn't retroactively justify a message that required prior opt-in you never collected.

```mermaid
flowchart TD
    A["Notification about to be sent"] --> B{"Transactional or marketing?"}
    B -- "Transactional (password reset, receipt, security alert)" --> C["Always send — no preference gate, no unsubscribe link needed for delivery"]
    B -- "Marketing (digest, promo, product update)" --> D{"Channel requires opt-in? (SMS/TCPA, EU email/GDPR)"}
    D -- "Yes, and no consent on file" --> E["Do not send — no consent"]
    D -- "Yes, and consent on file" --> F{"User preference for this topic+channel is ON?"}
    D -- "No, opt-out regime is enough (e.g. US email/CAN-SPAM)" --> F
    F -- "Off" --> G["Suppress — respect preference"]
    F -- "On" --> H["Send, with working unsubscribe link"]
```
**One decision tree, two independent gates: consent-to-send first, then standing preference — skipping either one is the compliance bug.**

## The workflow (copy this)

1. **Classify every notification type as transactional or marketing, in writing, before building anything.** Keep this as a small registry (a table, a config file) that product and engineering both read from — not a judgment call made per-email. If a type is ambiguous ("your account was upgraded" — informational or a growth nudge?), force a decision; ambiguity here is where laundering creeps in later.
2. **Model preferences as (topic × channel) pairs, not a single flag.** A user's preference row should look like `{topic: "weekly_digest", channel: "email", enabled: true}`, one row per combination that exists. Transactional topics don't get rows at all — they're not subject to preference (see step 6).
3. **Set defaults by regime, not by growth-team wishlist.** Default marketing email to on only where opt-out consent is legally sufficient and you have a lawful basis (e.g., an existing customer relationship); default marketing SMS and EU-region marketing email to off until explicit opt-in is captured, and record when/how consent was given (timestamp, source, IP if applicable) for the day someone asks you to prove it.
4. **Build one preference center page that covers every channel and topic**, not a scatter of per-email "unsubscribe from this list only" links. Users should be able to see and change everything in one place — this is both better UX and easier to defend legally ("we gave a clear, complete opt-out mechanism").
5. **Make the one-click unsubscribe link in the email itself resolve a single topic+channel by default**, with a link onward to the full preference center for people who want to fine-tune. Don't force every unsubscribe click through a multi-page flow — friction here is treated by mailbox providers as an anti-pattern and increases complaint (spam-report) rates, which damages deliverability.
6. **Never gate transactional sends on marketing preferences.** The preference check happens before dispatch only for marketing-classified notifications; transactional notifications bypass the preference table entirely (they're required for product function) but still respect a hard channel-level suppression like a global unsubscribe from *all* email, if your legal posture requires honoring that too — check with counsel on this specific edge, since "all mail" opt-outs vs. "marketing only" opt-outs are handled differently across regimes.
7. **Process every opt-out signal, not just the preference-center click**: List-Unsubscribe header one-click (RFC 8058), SMS STOP keyword, mailbox-provider complaint (spam report), and manual support requests all have to land in the same suppression system so no channel can re-add someone who opted out through a different one.
8. **Honor changes immediately, or as close to it as your infra allows**, and definitely inside the legal window (CAN-SPAM gives 10 business days as an outer bound — treat that as a worst case, not a target; same-request suppression is achievable and is the standard users now expect).
9. **Audit-log every consent and preference change** — who, what, when, from where — because "prove the user actually opted in" is a request you will eventually get, from a regulator, a partner audit, or your own legal team.

```mermaid
erDiagram
    USER ||--o{ CONSENT_RECORD : "grants/revokes"
    USER ||--o{ PREFERENCE : "sets"
    TOPIC ||--o{ PREFERENCE : "scoped by"
    CHANNEL ||--o{ PREFERENCE : "scoped by"
    USER ||--o{ SUPPRESSION : "triggers"
    CHANNEL ||--o{ SUPPRESSION : "scoped by"

    USER {
        string id
        string region
    }
    TOPIC {
        string id
        string classification "transactional or marketing"
    }
    CHANNEL {
        string id "email, sms, push, in_app"
    }
    PREFERENCE {
        string user_id
        string topic_id
        string channel_id
        bool enabled
    }
    CONSENT_RECORD {
        string user_id
        string channel_id
        string basis "opt_in, opt_out_sufficient"
        datetime granted_at
        string source
    }
    SUPPRESSION {
        string user_id
        string channel_id
        string reason "unsubscribe, stop_keyword, complaint, bounce"
        datetime created_at
    }
```
**Preferences, consent, and suppression are three related but distinct tables — collapsing them into one flag is how systems end up either over-sending (legal risk) or under-sending (lost revenue).**

## Produce the artifact

Design the preference-center data model and the send-time gate for a product with these notification topics: `security_alerts` (transactional), `order_receipts` (transactional), `product_tips` (marketing, email + push), `weekly_digest` (marketing, email only), `sms_delivery_updates` (marketing-adjacent but requires TCPA opt-in — treat as marketing for consent purposes even though users often want it).

Produce:
1. A table of the five topics with columns: classification, default channels, default state (on/off), consent basis required (opt-in vs. opt-out-sufficient).
2. The preference table schema (columns only, no full DDL needed) plus the suppression table schema.
3. Pseudocode for `shouldSend(user, topic, channel)` that implements the two-gate check from the flowchart above (consent, then preference), with transactional topics short-circuiting to "always send."
4. One sentence on where the SMS opt-in for `sms_delivery_updates` would need to be captured (i.e., not silently defaulted on at signup).

This is the artifact a real team would put in a design doc before writing the first line of the preference-center UI — if you can produce it cleanly, you understand the gates well enough to build them.

## Pitfalls

- **Single global unsubscribe boolean.** Cheapest to build, worst for retention — a user annoyed by one topic silences all of them, including the transactional ones they'd have wanted if the system distinguished.
- **Marketing content riding in a transactional envelope.** The receipt email with a big "20% off your next order" banner is the classic offender; it works until a regulator or a mailbox provider's spam filter decides it's marketing and holds you to marketing rules retroactively.
- **Defaulting SMS or EU email to opt-in without consent on file.** This isn't a UX nitpick, it's the difference between a warning letter and a TCPA class action; SMS in particular has real per-message statutory penalties in the US.
- **Not honoring List-Unsubscribe / STOP across channels uniformly.** If someone texts STOP and you keep pushing them because push wasn't wired to the same suppression list, you've violated the spirit (and possibly letter) of the opt-out even though "technically" they only unsubscribed from SMS.
- **Multi-step, login-required unsubscribe flows.** Every extra click between "I don't want this" and "it's stopped" increases the odds the user hits the spam button instead — which costs you deliverability reputation, the subject of the next lesson, not just one recipient.
- **Treating consent as a checkbox you don't log.** When (not if) someone disputes having consented, "we assume they did" is not a defense; you need a timestamped, sourced record.
- **Forgetting re-consent on repurposing.** Collecting an email for "order updates" and later using that same address for a marketing newsletter without new consent is exactly the kind of scope-creep GDPR-style opt-in regimes are built to catch.

## Terms used

- **Preference center** — the user-facing page where topic/channel notification settings are viewed and changed.
- **Transactional message** — a notification triggered by and required for a user's own action (receipt, password reset, security alert); not subject to marketing opt-out rules.
- **Marketing message** — a notification designed to prompt engagement, purchase, or growth; subject to opt-out (and in stricter regimes, opt-in) rules.
- **Opt-in consent** — permission that must be affirmatively given before a message may be sent (default: off).
- **Opt-out sufficiency** — a legal regime where sending is allowed by default as long as an easy exit is offered (default: on, with an exit).
- **CAN-SPAM** — US law governing commercial email; opt-out model, requires visible unsubscribe and accurate sender info.
- **GDPR** — EU/EEA data-protection regulation; generally requires opt-in consent for marketing communications.
- **TCPA** — US law governing phone calls and SMS; requires prior express consent, stricter for marketing texts.
- **CASL** — Canada's anti-spam law; opt-in model for commercial electronic messages.
- **List-Unsubscribe header** — an email header (including the RFC 8058 one-click variant) that lets mailbox providers offer a native unsubscribe action without opening the message.
- **Suppression list** — the record of addresses/numbers that must not receive further sends for a given reason (unsubscribe, STOP, complaint, bounce), checked before every dispatch.
- **Laundering (marketing-as-transactional)** — disguising promotional content as a required transactional message to bypass opt-out obligations.

## Going deeper

- Read the actual text (or a reputable summary) of CAN-SPAM's unsubscribe-timing requirement and GDPR's consent-specificity requirement side by side — the opt-out vs. opt-in split is the single most load-bearing legal distinction in this lesson, and seeing it in the source language sharpens it more than any paraphrase.
- Look at how a mailbox provider (Gmail, in its sender guidelines) talks about the one-click List-Unsubscribe requirement for bulk senders — it's a case where a legal minimum (CAN-SPAM) and a platform requirement (mailbox provider policy) have converged on the same technical mechanism for different reasons.
- If you build the preference center for real, spend time on the *empty* and *partial* states: a brand-new user with no preferences set yet, and a user who opted out of SMS years ago before you added push — your defaults-and-migration logic gets exercised by these edge cases far more than the happy path.

## Check yourself

<details><summary>Questions</summary>

1. Why is "add an unsubscribe link" not sufficient by itself to make an SMS marketing campaign legally compliant in the US?
2. A teammate proposes adding a "you might like these" product carousel to the bottom of the order-receipt email, arguing "it's not a separate email, so it's not marketing." What's wrong with that reasoning, and what's the risk?
3. Why does the preference table need a row per (topic, channel) pair instead of one row per topic?
4. What's the functional difference between a preference and a suppression, and why keep them in separate tables?
5. Under GDPR-style opt-in regimes, why can't a pre-checked "yes, send me marketing email" checkbox at signup satisfy the consent requirement?

</details>

<details><summary>Answers</summary>

1. TCPA requires *prior express consent* before sending marketing SMS at all — an unsubscribe link only lets someone exit after the fact; it doesn't retroactively create the consent that should have existed before the first message went out.
2. The carousel is promotional content (designed to prompt a purchase), regardless of which email it's embedded in — classification is about content and intent, not which envelope it rides in. The risk is that it turns a transactional message into a de facto marketing message without the required opt-out/opt-in mechanism, which both regulators and mailbox spam filters can penalize.
3. Because real user intent is per-topic and per-channel — someone may want order updates by SMS but not email, or product tips by push but not by email — a single row per topic can't represent that, and collapsing it back to one flag per topic throws away exactly the granularity users are trying to express.
4. A preference is a standing, revisable setting the user actively manages ("I don't want weekly digests"); a suppression is a hard stop triggered by a specific opt-out event (STOP keyword, spam complaint, bounce) that should override preference UI entirely and can't be casually re-enabled by a marketing campaign re-opting people in. Separating them prevents a preference-center bug or a re-import from silently reviving someone who explicitly said stop.
5. Opt-in consent must be specific, informed, and freely given — a pre-checked box doesn't require an affirmative action from the user, so it fails the "freely given, unambiguous" bar; the user has to actively check it themselves for the consent to count.

</details>

## TL;DR

- A single global unsubscribe boolean is too blunt — model preferences as (topic × channel) pairs so users can keep what they want and drop what they don't.
- Transactional messages (triggered by and required for the user's own action) are never gated by marketing preferences; marketing messages always are.
- Consent and preference are two different gates: consent is permission to send at all (required up front for SMS/TCPA and EU marketing/GDPR), preference is an ongoing, revisable setting for whether to keep sending.
- CAN-SPAM (US email) is opt-out-sufficient with a required easy exit; GDPR (EU) and CASL (Canada) generally require opt-in; TCPA (US SMS/calls) requires prior express consent regardless of the email regime.
- Laundering marketing content into a transactional envelope to dodge opt-out rules is the single most common and most damaging failure mode — hold the classification line even under growth-team pressure.
- Honor every opt-out signal (preference center, List-Unsubscribe header, SMS STOP, spam complaint, support request) into one shared suppression list — a gap in any channel undermines the whole system.
- Make the one-click unsubscribe frictionless; every extra step increases the odds of a spam complaint instead, which costs deliverability reputation.
- Log consent and preference changes with timestamp and source — you will eventually need to prove what a user agreed to and when.
