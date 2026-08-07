# Notifications & Email

> Telling the human well.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why We Notify](./lessons/L01-why-we-notify.md) | A notification pulls a human's attention to what matters — but attention is a scarce, borrowed budget, so the goal is to be worth receiving, not to send more. |
| 2 | [The Channels](./lessons/L02-the-channels.md) | Email, in-app, push, and SMS each have a grain — reach, latency, cost, richness, intrusiveness, consent — that makes them good for some messages and wrong for others. |
| 3 | [Right Message, Right Channel](./lessons/L03-right-message-right-channel.md) | Match a message's urgency and importance to the channel's grain, use fallback chains, and never blur the transactional-vs-marketing line that governs everything downstream. |
| 4 | [Event to Delivery](./lessons/L04-event-to-delivery.md) | Trace a notification from triggering event through template-plus-data assembly to a delivery provider (ESP, APNs, FCM, SMS) that owns the last mile. |
| 5 | [Templating and Localization](./lessons/L05-templating-and-localization.md) | Build templates that separate content from data, ship plain-text alongside HTML, and localize the formatting — time, number, plural, direction — not just the words. |
| 6 | [The In-App Inbox](./lessons/L06-in-app-inbox-and-read-state.md) | Design the in-app feed as a first-class channel with an explicit delivered/seen/read state model, correct cheap unread counts, fan-out, cross-device sync, and actionable items. |
| 7 | [Preferences and Consent](./lessons/L07-preferences-unsubscribe-legal.md) | Build a granular per-topic, per-channel preference center with frictionless honored unsubscribe, and satisfy the legal floor (CAN-SPAM, GDPR, TCPA, CASL) without laundering marketing through transactional mail. |
| 8 | [Batching and Digesting](./lessons/L08-batching-and-digesting.md) | Fight notification fatigue with batching, coalescing, debouncing, digests, quiet hours, and frequency caps — trading immediacy for volume per message type. |
| 9 | [Deliverability and Feedback](./lessons/L09-deliverability-and-feedback-loop.md) | Earn the inbox with SPF/DKIM/DMARC and sender reputation, defend it by processing bounces, complaints, and suppression, and send idempotently so a retry never costs a complaint. |
| 10 | [The Notification Platform](./lessons/L10-designing-the-platform.md) | Compose every layer into one multi-channel platform with transactional and marketing streams kept strictly apart, run on delivery and complaint metrics and the judgment of what not to send. |
