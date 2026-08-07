# Batching and Digesting
> Nothing you send is free — every notification spends attention you borrowed, so bundle the small stuff and only interrupt for what earns it.

**Tier:** 8/10 - Batching and Digesting | **Lesson handle:** `batching-and-digesting`

## Intuition

Picture two coworkers. One walks over to your desk every time they have a thought — twelve interruptions before lunch, each one small, none of them urgent. The other keeps a running list and gives you one focused update at 4pm, plus a tap on the shoulder the one time something's actually on fire. You trust the second coworker more, listen more closely when they do interrupt, and don't dread seeing them walk over.

Notification systems face the same choice at scale, except the "coworker" is every event producer in the codebase — a comment service, a billing service, an activity feed, a recommendation engine — each of which thinks its event is the important one. None of them can see what the other nine are also sending your user this hour. Batching and digesting is the discipline of stepping back from individual events and asking: across everything this user could hear about, what's worth an interruption right now, and what should wait to be told alongside its neighbors?

This lesson is not about suppressing notifications (that's [Preferences and Consent](./L07-preferences-unsubscribe-legal.md) — the user's explicit dial). It's about a layer the user never has to touch: the system's own judgment that ten "someone liked your post" events in an hour should become one notification, not ten, even if the user never asked for that specifically.

## What's actually happening

Every notification system without a batching layer degenerates the same way. Early on, each event type gets its own send-immediately handler because that's simplest to build and ship. It works fine when the product has ten users and three event types. Then the product grows: more users, more event types, more automated systems (a recommendation engine that fires opportunistically, a billing system that fires on every retry, a social feature where popular content generates many small reactions). Volume compounds because it's cross-multiplied — more users × more event types × more triggers per event type. The user's inbox fills with a hundred emails a day, each individually well-intentioned, collectively unbearable. They mute the channel, unsubscribe from the topic, or — worse for the business — stop trusting notifications from you at all, so they miss the one that actually mattered.

The fix isn't "send less" as a blanket policy — that throws away real-time value for the messages that need it. It's routing every message through a decision about *when* it should land, using a small set of distinct techniques that solve different problems:

**Debouncing** delays sending until a burst of related events settles down, then sends once for the whole burst. If a user edits a document five times in ten seconds, you don't want five "document updated" notifications to collaborators — you want one, sent a few seconds after the *last* edit, once things look stable. The trigger is silence: nothing happened for N seconds, so now is a safe moment to summarize what did happen. This is the same debounce concept from UI event handling, applied to outbound events instead of keystrokes.

**Coalescing** takes multiple *distinct* events about the same subject and merges them into one notification, without necessarily waiting for a quiet window. "Alice liked your post" and "Bob liked your post" thirty seconds apart become "Alice, Bob, and 3 others liked your post" — not because you waited for silence, but because you recognized the events share a subject (this post) and a type (like) and rewrote the template to summarize the set instead of sending N copies of it. Coalescing is a merge policy; debouncing is a timing policy. They're often used together — coalesce the events that arrive, debounce so you know when to stop waiting for more of them to coalesce.

**Batching** groups unrelated (or loosely related) notifications that are simply going to the same user, and delivers them together on a schedule rather than as they occur. This is closer to "hold everything from the last hour and send it as one push" than to merging duplicates — the underlying events aren't the same subject, they're just competing for the same inbox.

**Digesting** is batching's user-facing product: a single, curated message — usually email, sometimes a push summary — that represents a time window ("your day," "this week") rather than a live stream. A digest isn't just concatenation. A good digest ranks and trims (nobody wants to read forty bullet points), groups by theme, and is *generated*, not accumulated — built by a job that queries "what happened for this user since last digest" rather than by literally storing up rejected sends. That distinction matters: digest content is derived from state (activity since last send), while batching is often about deferring already-triggered sends. You can implement digests as either "defer everything to a digest window" or "no per-event trigger at all, just periodic query" — the second is usually cleaner because it doesn't require every producer to opt into a deferred-send API.

**Quiet hours** are a per-user time window — usually inferred from timezone, sometimes explicit — during which non-urgent sends are held and released after the window ends, rather than delivered at 3am. This is orthogonal to batching (you might hold one urgent-adjacent notification for a few hours) but composes naturally with it: many systems use quiet-hours-end as a batching boundary, releasing the accumulated queue at 8am local time.

**Frequency caps** are a hard ceiling — "no more than 3 marketing emails per user per week," "no more than 1 push per topic per hour" — enforced independently of any single event's urgency. A cap doesn't decide *when* to send, it decides *whether* this send is even allowed to happen given what's already gone out. It's the backstop for when batching and coalescing still leave you over budget.

These five techniques compose. A realistic pipeline: an event arrives → coalescing checks if it should merge with a recent sibling on the same subject → debouncing decides whether to wait a little longer for more siblings → quiet hours checks if now is an allowed send time → frequency cap checks if this user has budget left for this message type → if none of that suppressed it, batching decides whether this message type sends immediately or waits for the next digest window.

The one thing every one of these techniques trades away is immediacy. That's the whole point — you're deliberately spending latency to buy back attention. Which means the first design decision isn't "how do I batch" — it's "which message types are even allowed to be batched." A password-reset email cannot go into tomorrow's digest. A "you have a new follower" notification almost certainly can. The dividing line is usually urgency and the cost of a late delivery: does the message lose its value, or worse become actively wrong or unsafe, if delayed an hour? If yes, it's exempt — see the section below on notifications users don't turn off.

```mermaid
flowchart TD
    E[Event fires] --> U{Urgent /\ time-sensitive?}
    U -->|Yes: security, OTP, critical alert| SEND[Send immediately, bypass everything]
    U -->|No| C{Same subject as\na recent pending event?}
    C -->|Yes| COAL[Coalesce into existing group]
    C -->|No| NEW[Start new pending group]
    COAL --> D{More events likely\nsoon? Debounce window}
    NEW --> D
    D -->|Still arriving| D
    D -->|Settled| Q{Inside user's\nquiet hours?}
    Q -->|Yes| HOLD[Hold until quiet hours end]
    Q -->|No| F{Under frequency cap\nfor this user/topic?}
    HOLD --> F
    F -->|No, over cap| DROP[Drop or defer to next window]
    F -->|Yes| B{Message type is\nbatch-eligible?}
    B -->|No| SEND2[Send now]
    B -->|Yes| DIG[Add to next digest window]
```
**One event takes a different path depending on urgency, subject overlap, timing, cap headroom, and batch policy — most paths end in a delay, not a drop.**

> **Common misconception:** "Batching" and "rate limiting" are not the same tool. Rate limiting protects your *sending infrastructure* (don't blow through your ESP's throughput limits, don't get throttled by APNs). Batching and frequency caps protect the *user's attention*. You need both, but conflating them is how teams end up with a rate limiter that happens to also be their only defense against spam — which means the day you scale up your sending infrastructure (raise the rate limit), you silently remove your only anti-fatigue control too.

## The workflow (copy this)

This is the repeatable design process for deciding how a *new* notification type should be timed — run it whenever you're adding a notification, not just when retrofitting an existing system.

1. **Classify urgency first, before anything else.** Ask: if this notification arrives an hour late, does the user care, or does something break (a fraud alert missed, an OTP expired, a shipment already left)? Sort into three buckets: *never delay* (security, auth, critical operational), *delay a little is fine* (most engagement/social), *delay is actually better* (weekly summaries, recommendations, anything the user benefits from seeing bundled). Only the last two buckets are candidates for the rest of this workflow.

2. **Identify the natural subject key for coalescing.** What's the "same thing" that repeated events should merge around? Usually it's `(user, resource_id, event_type)` — e.g., `(alice, post_123, like)`. Define this key before writing any code; if two engineers guess differently, you get half-coalesced notifications that look like a bug.

3. **Pick a debounce window per event type, not a global constant.** A live document sees edits seconds apart — debounce for maybe 30 seconds to a few minutes. A "someone joined your team" event doesn't need debouncing at all, it's rare enough to just coalesce over a longer batch window instead. Don't reuse the same window for every type; that's cargo-culting a number that was tuned for a different access pattern.

4. **Decide batch-eligibility and cadence per message type**, not globally. Ask the product question directly: does this message type belong in a daily digest, a weekly digest, or does it stay immediate-but-coalesced? Write this down as a table — it becomes your source of truth and the thing product reviews when fatigue complaints come in.

5. **Apply quiet hours as a delivery-time gate, computed in the user's local timezone**, not the server's. Store an IANA timezone (or derive one from locale/last-known-location) per user; a global "no sends between 22:00–08:00 UTC" quiet hours policy is not quiet hours, it's an accident waiting to embarrass you with a 3am push to someone in a different hemisphere.

6. **Apply frequency caps as the final backstop**, scoped to (user, message type) or (user, channel) depending on what you're protecting — inbox trust or channel deliverability. Caps should be visible to the sender at send-time (a check the pipeline makes) not just an emergent property of upstream throttling.

7. **Build digest generation as a query over state, run on a schedule, not as an accumulation of deferred sends.** At digest time, ask "what happened for this user since their last digest" (a timestamp you track per user per digest type) rather than trying to keep a live queue of "things waiting for the next digest." The query approach survives service restarts, backfills cleanly, and doesn't require every event producer to know about digests.

8. **Rank and trim before rendering the digest.** Decide a max item count and a ranking rule (recency, importance score, or both) up front. A digest with 40 unranked bullet points is not a digest, it's the spam you were trying to avoid, wearing a trench coat.

9. **Log every suppression decision with a reason**, even when nothing gets sent. When a user says "I never got notified about X," you need to answer "coalesced into digest at 8am" or "dropped, over weekly cap" rather than shrugging. This is the single highest-leverage debugging investment in this whole system — see Pitfalls below.

## Produce the artifact

Design the per-message-type policy table for your own product (or a plausible one) — this is the artifact every team building this eventually needs, and writing it forces you to actually make the urgency-classification decision from step 1 instead of leaving it implicit in code.

| Message type | Urgency bucket | Coalesce key | Debounce window | Batch-eligible? | Cadence | Quiet hours apply? | Cap |
|---|---|---|---|---|---|---|---|
| Password reset code | Never delay | — | none | No | immediate | No | none (but rate-limited for abuse) |
| Payment failed | Never delay | `(user, invoice_id)` | none | No | immediate | No | none |
| New comment on your post | Delay OK | `(user, post_id, comment)` | 2 min | Yes, if >1 in window | immediate after debounce, else next digest | Yes | 1 push/hour on this topic |
| Someone liked your post | Delay OK | `(user, post_id, like)` | 5 min | Yes | folded into daily digest if not sent live | Yes | — |
| Weekly activity summary | Delay is better | n/a (query, not event) | n/a | Yes, by design | weekly, fixed day/time | Yes | 1/week |
| Product announcement (marketing) | Delay is better | n/a | n/a | Yes | scheduled campaign | Yes | governed by marketing frequency policy, see [Preferences and Consent](./L07-preferences-unsubscribe-legal.md) |

Fill in your own row set for the product you're actually working on (or use this template one), then write one sentence per row justifying the urgency bucket — that sentence is the thing you'll cite the next time someone on the team proposes "let's just send it immediately, it's easy."

## Pitfalls

**Treating every message type with one global batching policy.** A single "batch everything into a daily digest" rule feels simple to build but is wrong for half your notifications — security alerts that must never wait, and highly time-sensitive social nudges that lose all value by tomorrow. Policy must be per-type, decided deliberately (step 1 of the workflow), not a platform-wide default that people then have to remember to bypass.

**Debouncing without a maximum wait.** A naive debounce that resets its timer on every new event can wait forever if events keep trickling in — a user who's actively editing a document for two hours never gets a "document updated" notification to collaborators because the debounce window never closes. Always pair a debounce window with a hard maximum delay ("send after 2 minutes of silence, or after 15 minutes regardless").

**Silently dropping instead of logging suppression.** When a frequency cap or a debounce or a digest deferral means a notification doesn't go out *right now*, that decision needs to be recorded somewhere queryable — not just "the send never happened and nobody knows why." Support tickets that start with "I never got notified" are unanswerable without this, and the fix (add a suppression log after the fact) is much more annoying than building it in from day one.

**Computing quiet hours in server time.** This produces confidently-wrong behavior: it looks correct in every test written by an engineer in the same timezone as the server, and it's wrong for every user who isn't. Store and use the user's actual timezone.

**Coalescing across message types that don't actually belong together.** "Alice commented on your post" and "Alice mentioned you in a comment" are different enough in intent that mashing them into one "Alice did some stuff" notification loses information the user needed. Coalescing should merge *the same kind of event about the same subject*, not everything from the same actor.

**Batching the wrong direction — deferring urgent messages by accident.** This usually happens when a new message type is added to an existing pipeline and inherits the default batch policy instead of being explicitly classified. A fraud alert that quietly starts riding along in tomorrow's digest because nobody re-ran step 1 for it is a security incident wearing a notification-system costume.

**Digests that are just unfiltered event dumps.** Skipping the ranking/trim step (workflow step 8) turns your fatigue-prevention tool into its own source of fatigue — a 40-item daily digest email that nobody reads defeats the purpose as thoroughly as 40 individual pushes would have.

## Terms used

- **Debouncing** — delaying a send until a burst of related events goes quiet for a defined window, then sending once for the whole burst.
- **Coalescing** — merging multiple distinct events about the same subject into a single notification (often via a rewritten "and 3 others" style template) rather than sending one per event.
- **Batching** — grouping notifications destined for the same user and releasing them together on a schedule, rather than as each is triggered.
- **Digest** — a generated, ranked, time-windowed summary notification (usually email) representing "what happened" rather than a single live event.
- **Quiet hours** — a per-user, timezone-aware window during which non-urgent sends are held and released after the window closes.
- **Frequency cap** — a hard ceiling on how many notifications of a given type or channel a user can receive in a period, enforced independently of any single event's merits.
- **Coalesce key** — the tuple (commonly `user + resource + event type`) that determines whether two events are "the same thing" for merging purposes.
- **Suppression log** — a record of decisions not to send (or to defer) a notification, kept for debugging and support, distinct from the send log.

## Going deeper

- Compare this lesson's coalesce-key idea to database composite keys — the discipline of "what makes two rows the same" transfers directly.
- The debounce-with-max-wait pattern here is the same shape as debounce functions in frontend event handling (search-as-you-type, resize handlers) — same tradeoff between responsiveness and noise, different domain.
- Frequency caps interact with the legal opt-out requirements from [Preferences and Consent](./L07-preferences-unsubscribe-legal.md) — a cap is a product decision, an opt-out is a legal floor, and the cap should never be the only thing standing between a user and unwanted mail.
- The next lesson, [Deliverability and Feedback](./L09-deliverability-and-feedback-loop.md), covers what happens when batching fails and a user complains anyway — bounce and complaint handling closes the loop this lesson opens.

## Check yourself

<details>
<summary>1. What's the difference between debouncing and coalescing, and why would a system need both?</summary>

Debouncing is a *timing* decision — wait until a burst of events goes quiet before sending. Coalescing is a *merge* decision — combine multiple distinct events about the same subject into one notification. You often need both together: coalescing decides *what* the combined notification should say ("Alice, Bob, and 3 others liked your post"), and debouncing decides *when* it's safe to assume no more events are coming and finalize that combined message.
</details>

<details>
<summary>2. Why is a global "batch everything into one daily digest" policy usually wrong?</summary>

Because message types have different urgency requirements. A password-reset code or a fraud alert loses all value (or becomes actively harmful) if delayed to a digest window; social/engagement notifications generally tolerate or even benefit from delay. Policy needs to be classified per message type, not applied as one blanket rule.
</details>

<details>
<summary>3. Why must quiet hours be computed using the user's timezone rather than the server's?</summary>

Because "quiet" is defined relative to the user's local clock, not the server's. A server-time quiet-hours rule looks correct to engineers testing in the same timezone as the server, but sends notifications at 3am local time to users elsewhere — the opposite of what quiet hours is for.
</details>

<details>
<summary>4. What's the risk of a debounce window with no maximum wait?</summary>

If the debounce timer resets on every new incoming event, a steady trickle of events (e.g., continuous document edits) can push the send out indefinitely — the notification never fires because the window never truly goes quiet. A hard maximum delay caps how long any single debounce can stall a send.
</details>

<details>
<summary>5. Why should suppression decisions (drops, defers, digest-folding) be logged, not just silently applied?</summary>

Because "I never got notified about X" is an unanswerable support question without a record of *why* — was it coalesced, capped, deferred to a digest, or genuinely lost? A suppression log turns an invisible policy decision into a debuggable, explainable one, and it's far cheaper to build in from the start than to retrofit after the complaints arrive.
</details>

## TL;DR

- Batching and digesting trade immediacy for volume-per-message — the goal is fewer, better-timed interruptions, not fewer features.
- Five distinct tools, often composed: debouncing (wait for quiet), coalescing (merge same-subject events), batching (group unrelated sends to one user), digesting (generate a ranked periodic summary), quiet hours (timezone-aware delivery window), frequency caps (hard ceiling backstop).
- Classify urgency per message type first — never-delay, delay-OK, delay-is-better — before choosing any batching policy; this decision should be explicit and written down, not inherited by default.
- Coalescing needs a defined subject key (commonly user + resource + event type); debouncing needs a hard maximum wait so it can't stall forever.
- Quiet hours must use the user's actual timezone, not the server's, or they systematically fail for everyone not co-located with the server.
- Digests are generated from a state query ("what happened since last digest"), not accumulated from deferred sends — and they must be ranked and trimmed, not dumped.
- Frequency caps are the final backstop, independent of any single event's merits, and are a product control distinct from the legal opt-out floor.
- Log every suppression decision with a reason — it's the cheapest insurance against unanswerable "I never got notified" complaints.
- Rate limiting protects your sending infrastructure; batching and caps protect user attention — don't let one substitute for the other.
