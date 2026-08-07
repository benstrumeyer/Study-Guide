# Right Message, Right Channel
> Match a message's urgency and importance to the channel's grain, use fallback chains, and never blur the transactional-vs-marketing line that governs everything downstream.

**Tier:** 3/10 - Right Message, Right Channel | **Lesson handle:** `right-message-right-channel`

## Intuition

You already do this triage by hand, all day, without a framework. A text from your bank about a suspicious charge — you look now. A text from your bank about a new savings product — you might look this week, or never. Same sender, same channel, wildly different response, because the *content* told you how urgent it was and you decided, unconsciously, whether the channel's intrusion was worth it.

Now flip it around: you're the one sending. You have an event — "payment failed," "new comment on your post," "we have a feature you might like" — and four channels to choose from, each with a different way of grabbing a human's attention. Pick wrong and one of two things happens. You under-notify: the payment failure sits in an inbox the user checks twice a week, the card gets declined again next month, and support gets the ticket. Or you over-notify: the "you might like" message rings through as a push notification at 11pm, and the user's thumb finds the notification settings screen before it finds anything you sent.

The fix isn't a bigger hammer. It's a small, disciplined decision procedure: read the message's urgency and importance, read the channel's grain (from the last lesson), match them, and build a fallback path for the cases where the first channel doesn't land in time. Underneath all of it sits one rule you're not allowed to bend: whether a message is transactional or marketing decides its whole distribution — you don't get to choose the "friendlier" classification because you like the channel it unlocks.

## What's actually happening

Three separate judgments get made every time a notification is designed, and conflating them is where teams get into trouble.

**Judgment 1: Urgency.** How much does *elapsed time* degrade the value of this message reaching the user? "Your ride is 2 minutes away" loses almost all value if seen 20 minutes late. "You earned a badge" loses almost none. Urgency is a property of the *moment* — it's about whether now matters more than later.

**Judgment 2: Importance.** How much does the user's *life or account* depend on this message reaching them at all, regardless of when? "Your card on file expired" is important even if it's not urgent this second — ignore it for a week and the subscription lapses. "Someone liked your photo" is neither urgent nor important. Importance is a property of the *stakes*.

Urgency and importance are independent axes. A password-reset code is both urgent (expires in 10 minutes) and important (locks you out if missed). A weekly digest of new followers is neither. A flight gate change is urgent but only moderately important (you can ask a gate agent). A tax document being ready is important but not urgent (you have months).

**Judgment 3: Classification.** Is this message transactional (the user needs it to use the product, initiated by their own action or account state) or marketing (you want them to do something they haven't asked to do — buy, upgrade, come back)? This is not a spectrum, and it's not a vibe. It's closer to a legal and architectural fork in the road, because CAN-SPAM, GDPR, and every downstream sending system treat the two categories completely differently — different suppression lists, different consent requirements, different unsubscribe rules (Lesson 7 covers the legal floor in depth; here you just need to know the fork exists and that it's decided by content, not convenience).

Once you have urgency, importance, and classification, the channel choice mostly falls out.

```mermaid
flowchart TD
    A[New notification event] --> B{Transactional or marketing?}
    B -->|Marketing| M[Marketing rules apply:\nopt-in required, always unsubscribable,\nnever pushed as fake-urgent]
    B -->|Transactional| C{High importance?}
    C -->|No| D[Low-stakes: in-app inbox\nand/or digest]
    C -->|Yes| E{High urgency?}
    E -->|No| F[Email now, or next digest\nif not time-critical]
    E -->|Yes| G[Push and/or SMS now,\nemail as durable record]
    G --> H{Acknowledged or acted on\nwithin SLA window?}
    H -->|No| I[Escalate: next channel\nin fallback chain]
    H -->|Yes| J[Stop — done]
    I --> H
```
**One takeaway: classification forks first, then importance and urgency together pick the channel, and unacknowledged urgent messages escalate through a chain instead of firing once and hoping.**

Read the tree as a set of defaults, not a law of physics — but defaults that require a real reason to override, not a mood.

- **Low importance, any urgency → in-app inbox, maybe digested.** "Someone commented on your post" belongs in the bell icon, not the lock screen. It costs nothing to leave it there until the user opens the app; nothing decays.
- **High importance, low urgency → email.** "Your annual report is ready," "we updated our terms," "here's your invoice." Email's latency is fine because the value doesn't decay fast, and email gives you a durable, searchable, forwardable record — which matters for anything you might need to prove was sent (Lesson 9 goes deeper on the legal weight of email as a record).
- **High importance, high urgency → push and/or SMS, with email as backup record.** "Your payment failed," "suspicious login detected," "your ride arrived." These need to interrupt. Push is the default interrupt channel because it's cheap and the user already granted permission; SMS is the escalation when push can't be trusted to have landed (uninstalled app, notifications disabled, or the channel needs to reach a *device* rather than an *account*, like a 2FA code).
- **Low importance, but time-boxed → still not push.** A flash sale ending in an hour is *urgent* by the letter of the definition — time decays its value fast — but it's marketing, and marketing does not get to borrow urgent channels to manufacture pressure. This is the single most common muscle-memory mistake teams make, and it's worth sitting with because it looks so reasonable in a sprint planning meeting.

> **Common misconception:** "This is time-sensitive, so it deserves a push notification" is true only if the message is also transactional or the user opted in to promotional pushes specifically. Urgency justifies channel intrusion only inside the classification that permits that intrusion. A marketing message doesn't get to borrow urgency's channel privileges — that's exactly the move that trains users to disable your push permission entirely, at which point you lose the channel for the messages that actually needed it.

### Fallback chains

For the high-importance, high-urgency cell, a single send-and-hope is not enough, because channels fail silently. Push notifications get lost if the OS killed background delivery, the token is stale, or the user muted the app. SMS costs money per message, so you don't want it as the *first* attempt for everything — you want it as the *safety net* when the cheaper channel didn't get an acknowledgment.

A fallback chain is: try channel A, wait a bounded window for a signal that it landed (opened, clicked, acknowledged — whatever the message's action implies), and if that window closes without a signal, escalate to channel B. This is not "send everywhere at once" — that's spam, and it desensitizes users to every channel simultaneously. It's a sequence with a clock.

```mermaid
sequenceDiagram
    participant E as Event: Payment failed
    participant P as Push
    participant S as SMS
    participant M as Email
    participant U as User

    E->>P: Send push (t=0)
    P-->>U: Delivered?
    Note over P,U: Wait up to 15 min for open/ack
    alt Opened within window
        U->>P: Opened notification
        Note over E: Fallback chain stops here
    else No signal in window
        E->>S: Escalate to SMS (t=15m)
        S-->>U: Delivered?
        Note over S,U: Wait up to 30 min for ack
        alt Opened or replied
            U->>S: Interacts
            Note over E: Stops here
        else Still no signal
            E->>M: Escalate to email (t=45m)
            Note over E: Email is the durable\nrecord regardless of outcome
        end
    end
```
**One takeaway: escalate on a timer through progressively heavier-weight channels, and stop the chain the moment the user acknowledges — don't keep firing after they've responded.**

Two details that make fallback chains actually work instead of becoming their own spam source:

1. **The window length depends on the message, not a global constant.** A fraud alert might escalate after 5 minutes. A "your subscription renews in 3 days" reminder might escalate after a day. Set the window from how fast the underlying value decays.
2. **Every channel in the chain must be independently permitted.** You cannot SMS someone who only consented to email. The fallback chain is bounded by consent, not just by what's technically possible to fire — Lesson 7 covers how per-channel consent is stored and checked, but the constraint starts here: don't design a chain your permission model can't legally execute.

### Why the transactional/marketing line is load-bearing, not cosmetic

It's tempting to think of "transactional vs. marketing" as a compliance checkbox you fill in at the end. It's actually upstream of almost every other decision in this lesson, for three concrete reasons:

- **Consent requirements differ.** Transactional messages can be sent based on the relationship (you have an account, you made a purchase). Marketing messages generally require an affirmative opt-in, and the bar for what counts as "affirmative" varies by jurisdiction (GDPR is stricter than CAN-SPAM). If you send a marketing message down the transactional path, you may be sending mail you never had consent to send.
- **Suppression rules differ.** A user who unsubscribes from marketing must still receive their password-reset email — those are different suppression lists, and if your system conflates them, you either annoy users who correctly opted out, or worse, you make it impossible for a user to opt out of promotions without also losing account-critical mail.
- **Deliverability reputation is often tracked separately per stream.** Sending providers and mailbox providers watch complaint rates. If marketing content rides on a transactional sending domain or IP pool, a spike in marketing complaints can degrade the deliverability of your password-reset emails — the two streams contaminate each other's reputation. (Lesson 9 covers sender reputation mechanics; the point here is that the classification decision made *today* determines whether that contamination is even possible *later*.)

So when a product manager asks "can we mention the referral program in the receipt email, it's such a good moment" — that's not a copywriting question, it's a classification question. The moment the receipt email carries promotional content, does it still qualify as transactional under the rules you operate under? In many regimes, a receipt can carry a *small, secondary* promotional mention and remain transactional, but a message whose *primary purpose* is promotional cannot be laundered through a transactional trigger just because it's attached to one. This is exactly the failure mode "notifications users do not turn off" is meant to guard against as a category in this guide: the moment you use a channel the user can't opt out of (transactional) to deliver content they would have opted out of (marketing), you've spent trust you cannot easily buy back — and depending on your jurisdiction, you may have also created legal exposure.

| Question | Transactional | Marketing |
|---|---|---|
| Trigger | User action or account state (order placed, password reset, invoice due) | Business goal (re-engage, upsell, announce) |
| Consent basis | Implied by the relationship | Opt-in required |
| Can user unsubscribe from it? | No (it's needed to use the product) | Yes, always, easily |
| Typical channels | Email, push, SMS (as warranted by urgency/importance) | Email, in-app, push — only where opted in |
| Reputation pool | Kept separate; protect at all costs | Can absorb more risk, but still monitored |
| Failure mode if misclassified | Legal exposure, complaint-driven deliverability damage | Users lose the ability to opt out of things they didn't ask for |

## The workflow (copy this)

Use this checklist any time you're deciding how a new notification event should be delivered.

1. **Classify first: transactional or marketing?** Write it down. If you can't articulate why in one sentence ("the user needs this to use the product" vs. "we want the user to do something"), stop and resolve that before anything else.
2. **Score importance.** Ask: if the user never sees this, does something break for them (locked out, money lost, deadline missed)? High/low is usually enough granularity; don't build a 5-point scale for this.
3. **Score urgency.** Ask: does the value of this message decay within minutes, within a day, or basically not at all? Match to high/medium/low.
4. **Look up the channel from the importance×urgency cell** (the flowchart above), respecting the transactional/marketing fork from step 1.
5. **If high+high, design the fallback chain**: list the channels in escalation order, the acknowledgment signal that stops escalation at each hop, and the time window before escalating.
6. **Check consent for every channel in the chain.** Cut any hop the user hasn't consented to, even if it would otherwise be the "correct" channel.
7. **Write the one-line justification** for the record: "Transactional, high/high, push→SMS→email, because [reason]." This becomes documentation the next engineer (or the next you, six months later) doesn't have to reverse-engineer from the code.

## Produce the artifact

Take three real or plausible notification events from a product you know — one that should clearly be low-stakes, one that's a classic email case, and one that's genuinely urgent — and run each through the workflow above. For each, produce a one-line channel decision in this exact format:

```
EVENT: <short event name>
CLASS: transactional | marketing
IMPORTANCE: high | low        URGENCY: high | low
CHANNEL(S): <ordered list, e.g. push -> sms -> email>
ESCALATION WINDOW(S): <e.g. 15 min, 30 min>
JUSTIFICATION: <one sentence>
```

Example, using a comment-reply event on a social product:

```
EVENT: Someone replied to your comment
CLASS: transactional (system-generated from user's own content, not a business push)
IMPORTANCE: low        URGENCY: low
CHANNEL(S): in-app inbox only (digestable)
ESCALATION WINDOW(S): none — no fallback chain for low/low
JUSTIFICATION: Nothing breaks if the user sees this tomorrow; the in-app
inbox is free and doesn't spend any interruption budget.
```

Do this for your three events before moving on — the exercise only teaches the judgment if you make the calls yourself, including at least one you find genuinely debatable (a good candidate: a price-drop alert on a wishlisted item — is that transactional-ish because they wishlisted it, or marketing because the goal is to drive a purchase?).

## Pitfalls

- **Borrowing urgency's channel for marketing content.** Covered above as the single most common mistake — a flash sale is not a fraud alert, no matter how the countdown timer feels to the marketer who wrote it.
- **Treating "important to us" as "important to the user."** A re-engagement campaign is important to your growth metrics. It is not important to the user's life. Importance in this framework is scored from the user's side of the relationship, not the business's.
- **Skipping the fallback window and just multi-sending.** Firing push, SMS, and email simultaneously "to be safe" is not a fallback chain, it's carpet-bombing. It trains users to distrust every channel at once instead of preserving the channels that actually need trust.
- **Reusing a transactional trigger to smuggle in marketing copy.** "While we have you" additions to receipts, shipping confirmations, or password-reset emails are a classification violation waiting to be a complaint statistic — and complaints on a transactional stream are the expensive kind (see Lesson 9).
- **Static classification that never gets revisited.** A message that started as purely transactional can drift — someone adds a "recommended for you" section to the shipping-confirmation email, and six months later nobody remembers it's no longer purely transactional. Revisit classification when content changes, not just when the trigger is built.
- **No acknowledgment signal defined for a fallback chain.** If you don't know what "acknowledged" means for a given message (opened? clicked? completed the action?), you can't build a correct escalation window — you'll either escalate too eagerly (annoying) or never (the fallback silently does nothing).

## Terms used

- **Urgency** — how fast a message's value decays with elapsed time; a property of *when* it needs to land.
- **Importance** — how much the user's account, money, or ability to use the product depends on the message reaching them at all; a property of *whether* it needs to land, independent of timing.
- **Transactional message** — triggered by the user's own action or account state, needed to use the product; cannot be unsubscribed from.
- **Marketing message** — sent to advance a business goal (engagement, upsell, retention); requires opt-in and must always be unsubscribable.
- **Fallback chain** — an ordered sequence of channels attempted for one notification, escalating to the next channel only if the previous one goes unacknowledged within a defined time window.
- **Escalation window** — the bounded time a fallback chain waits for an acknowledgment signal before moving to the next channel.
- **Acknowledgment signal** — the event (open, click, in-app action) that tells a fallback chain the message landed and stops further escalation.
- **Sender reputation pool** — the tracked deliverability standing of a sending domain/IP, which is why keeping transactional and marketing streams separate protects the transactional side from marketing-driven complaint spikes (detailed in Lesson 9).

## Going deeper

- The channel *properties* this lesson assumes (reach, latency, cost, richness, intrusiveness, consent) were established in Lesson 2 ("The Channels") — if the grain of each channel isn't second nature yet, that's worth a re-read before leaning hard on this lesson's matching rules.
- The legal floor behind "marketing requires opt-in" — CAN-SPAM, GDPR, TCPA, CASL, and what frictionless unsubscribe actually requires in practice — is covered fully in Lesson 7 ("Preferences and Consent"). This lesson deliberately stayed qualitative about the legal detail so it wouldn't duplicate that rung.
- Why complaints on the wrong stream cost more than complaints on the right one, and how bounce/complaint processing actually works mechanically, is Lesson 9 ("Deliverability and Feedback").
- Batching low-importance events into digests instead of sending them one at a time is Lesson 8 ("Batching and Digesting") — this lesson only established *that* low-stakes events belong in the inbox/digest lane, not how digesting itself works.

## Check yourself

1. A user's subscription payment method is about to expire in 5 days. Is this high or low urgency? High or low importance? What channel(s) would you pick, and why is this a good test case for the difference between urgency and importance?
2. Your marketing team wants to send a "flash sale ends in 2 hours" push notification to all users, arguing it's clearly urgent. Walk through why urgency alone doesn't authorize this send.
3. Why can't you just send push, SMS, and email simultaneously for every high-importance, high-urgency message "to maximize the chance it's seen"?
4. A shipping-confirmation email (transactional) has a "you might also like" product carousel added to its bottom. What question do you need to answer to know if this email is still purely transactional?
5. What two things does a fallback chain need defined for each hop before it can safely escalate?

<details><summary>Answers</summary>

1. Low-to-medium urgency (5 days is not seconds-critical, but it's not "no rush" either) and high importance (losing the payment method means the subscription lapses, which the user cares about). This is a good test case because a naive read might call it "urgent" purely from the short countdown, but the correct channel is email now with maybe an in-app banner — not push/SMS — because the *value* doesn't decay in minutes even though there's a deadline. It shows urgency is about decay rate, not just "there's a deadline."
2. Urgency describes how fast a message's value decays with time, but it doesn't override classification. A flash sale is marketing — it requires opt-in and must remain unsubscribable via a permitted channel. Treating the countdown as license to push to everyone (including users who never opted into promotional push) violates consent and trains users to mute the channel, which then hurts the truly urgent transactional messages that need push to work.
3. Simultaneous multi-channel sends aren't a fallback chain, they're a blast. They spend interruption budget on every channel at once even when the first channel would have worked, they cost more (SMS isn't free), and they desensitize the user to all channels simultaneously rather than preserving trust in the channels reserved for real emergencies. A fallback chain escalates only when the cheaper/gentler channel didn't get acknowledged.
4. Whether the carousel is the *primary purpose* of the email or a small secondary addition to a message still fundamentally triggered by the user's own action. If the promotional content becomes prominent enough that the email's purpose reads as promotional rather than informational, it's drifted out of pure transactional classification and needs to follow marketing rules (opt-in, unsubscribability) for that portion.
5. The channel to escalate to next (in priority order), and the acknowledgment signal plus time window that determines when to give up waiting and escalate — without both, the chain can't tell when to move on or when to stop.

</details>

## TL;DR

- Every notification decision runs on three judgments: **urgency** (how fast value decays with time), **importance** (how much the user's account/life depends on receiving it), and **classification** (transactional vs. marketing) — classification is decided first and constrains everything else.
- High importance + high urgency → push/SMS with email as a durable record. High importance + low urgency → email. Low importance → in-app inbox, digestible.
- Urgency never authorizes a marketing message to use an interrupt channel — a flash sale is not a fraud alert, no matter how it's copywritten.
- Fallback chains escalate through channels on a timer, stopping the moment an acknowledgment signal fires — they are not "send everywhere at once."
- Every hop in a fallback chain must independently satisfy consent; a chain cannot include a channel the user hasn't opted into.
- Transactional and marketing streams must stay separated in consent basis, suppression lists, and sender reputation — mixing them either creates legal exposure or contaminates the deliverability of messages users can't opt out of.
- Never smuggle marketing content through a transactional trigger just because the trigger fires reliably and can't be unsubscribed from.
- Document the one-line justification for every channel decision — it's cheap now and expensive to reverse-engineer later.
