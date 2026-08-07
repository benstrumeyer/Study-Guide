# Notifications & Email — Dictionary

**actionable notification** — A notification that carries a button, link, or inline action (Approve, Reply, Mark as read) so the user can respond without leaving the notification surface.

**APNs (Apple Push Notification service)** — Apple's push delivery service for iOS/macOS apps. Your backend sends a device token + payload to APNs, and Apple handles delivery to the physical device.

**badge count** — The small number shown on an app icon (e.g. on a phone home screen), usually representing unread items. Distinct from in-app unread count in that it's an OS-level UI element the app must explicitly set.

**batching** — Grouping multiple individual events into one send so the user gets one notification instead of many (e.g. "5 people liked your post" instead of 5 separate notifications).

**bounce (hard/soft)** — See hard bounce, soft bounce.

**CAN-SPAM** — US federal law regulating commercial email: requires accurate headers, no deceptive subject lines, a working unsubscribe mechanism honored within 10 business days, and a physical postal address in the message.

**CASL (Canada's Anti-Spam Legislation)** — Canadian law requiring express or implied consent before sending commercial electronic messages, with stricter consent rules than CAN-SPAM and mandatory unsubscribe/identification info.

**channel** — The delivery mechanism for a notification — email, in-app, push, or SMS. Choosing a channel means trading off intrusiveness, latency, cost, and whether the user is likely to see it in time.

**coalescing** — Merging multiple near-duplicate or rapidly repeating events into a single update before sending, often as a lower-level mechanism that batching or debounce logic relies on.

**consent** — A user's affirmative agreement to receive a given type of message on a given channel, which is the legal and practical basis for marketing sends (and, in some jurisdictions, certain transactional-adjacent sends).

**CASL, TCPA, GDPR, CAN-SPAM** — see individual entries.

**cross-device sync** — Keeping notification state (read/unread, dismissed) consistent across a user's devices, so marking something read on one device reflects everywhere.

**dedicated IP** — A sending IP address used only by one sender, whose reputation is entirely under that sender's control. Requires enough volume to build and maintain a good reputation (see IP warmup).

**dedication list** — not a standard term; omitted.

**deduplication** — Detecting and suppressing sends that would notify a user about the same event twice, whether from duplicate events, retries, or overlapping trigger logic.

**debounce** — Delaying a send until a burst of triggering events has quieted down, so a notification fires once after activity settles rather than once per event.

**delivery provider** — A third-party service that handles the actual transmission of a message to its destination (email, SMS, or push), managing infrastructure like sending servers, carrier relationships, and provider APIs.

**delivery rate** — The percentage of sent messages that are successfully accepted by the recipient's server/device, i.e. not bounced or rejected. A core deliverability health metric.

**digest** — A periodic (daily/weekly) summary notification that rolls up multiple events into one message, used to reduce send frequency while still keeping users informed.

**DKIM (DomainKeys Identified Mail)** — An email authentication method that cryptographically signs outgoing messages so receiving servers can verify the message wasn't altered and genuinely came from the claimed sending domain.

**DMARC (Domain-based Message Authentication, Reporting and Conformance)** — A policy layer on top of SPF and DKIM that tells receiving servers what to do (quarantine, reject, or nothing) when a message fails authentication, and provides reporting back to the domain owner.

**double opt-in** — A consent flow where a user signs up and then must confirm via a follow-up email/link before being added to a list, reducing fake sign-ups and improving list quality.

**email** — A channel delivered via SMTP to a mailbox; asynchronous, persistent, and widely used for both transactional and marketing messages, with the most mature deliverability infrastructure of any channel.

**ESP (email service provider)** — A vendor (e.g. Postmark, SendGrid, Mailgun, SES) that provides the sending infrastructure, APIs, and deliverability tooling for sending email at scale. A type of delivery provider specific to email.

**fallback chain** — A configured sequence of channels to try in order (e.g. push, then SMS, then email) if earlier channels fail or go unacknowledged, used for time-sensitive notifications.

**fan-out** — The process of taking one triggering event and expanding it into the set of individual notifications/recipients it needs to reach (e.g. one new-comment event fanning out to all thread subscribers).

**FCM (Firebase Cloud Messaging)** — Google's push delivery service, used for Android (and also supports iOS/web). Analogous to APNs but cross-platform via Firebase.

**feedback loop (FBL)** — A mechanism, usually run by mailbox providers, that reports back to a sender when a recipient marks their message as spam, allowing the sender to suppress that address going forward.

**frequency cap** — A hard limit on how many notifications (overall or per type) a user can receive in a given time window, regardless of how many events would otherwise trigger sends.

**GDPR (General Data Protection Regulation)** — EU data protection law that, among other things, requires a lawful basis (often consent) for marketing communications, gives users rights to access/delete their data, and requires clear unsubscribe/withdrawal mechanisms.

**hard bounce** — A permanent delivery failure (e.g. invalid or nonexistent address) indicating the message should not be retried; addresses that hard bounce should go on a suppression list.

**idempotent send** — A send operation designed so that retrying it (due to a timeout, crash, or duplicate trigger) does not result in the user receiving duplicate notifications for the same logical event.

**idempotency key** — A unique identifier attached to a send request so the receiving system can recognize and discard duplicate requests, enabling idempotent sends.

**in-app inbox** — A persistent, in-product list of notifications a user can browse, distinct from a fleeting toast/banner — it retains history and read state.

**in-app notification** — A notification surfaced inside the product itself (banner, badge, inbox item) rather than through an external channel like email or push.

**IP warmup** — The gradual, staged increase of sending volume on a new (or dedicated) IP address, done to build sender reputation with mailbox providers before sending at full volume; sending too much too fast damages deliverability.

**list hygiene** — Ongoing maintenance of a mailing/recipient list — removing bounced, complained, or unengaged addresses — to protect sender reputation and deliverability.

**List-Unsubscribe header** — An email header (`List-Unsubscribe`, often paired with `List-Unsubscribe-Post`) that lets mailbox clients (like Gmail) show a native "Unsubscribe" button, which triggers unsubscribe without the user opening the email.

**localization (i18n)** — Adapting notification content to a user's language and region — translated text, correct pluralization, date/number formatting, and RTL layout where needed.

**locale** — An identifier (e.g. `en-US`, `pt-BR`) combining language and region, used to select translations and formatting rules for a given user.

**marketing message** — A message promoting a product, feature, or offer that the user has not necessarily requested as part of using the product, and which generally requires explicit opt-in and an unsubscribe path under law.

**multipart (plain-text alternative)** — An email format (`multipart/alternative`) that includes both an HTML version and a plain-text version of the same message, so clients that can't or won't render HTML still display something, and so spam filters see a text counterpart.

**notification** — A message sent to a user, through any channel, to inform them of something that happened or needs their attention.

**notification fatigue** — The degraded user attention/trust that results from receiving too many notifications, leading users to ignore, mute, or unsubscribe from all notifications — including important ones.

**one-click unsubscribe** — An unsubscribe flow that requires a single click with no login or additional confirmation, now effectively required by major mailbox providers (Gmail, Yahoo) for bulk senders.

**open rate** — The percentage of delivered emails that were opened, typically tracked via a tracking pixel; an approximate engagement metric (increasingly unreliable due to privacy features like Apple Mail Privacy Protection).

**opt-in** — A user's explicit choice to start receiving a given type of message.

**opt-out** — A user's explicit choice to stop receiving a given type of message, i.e. unsubscribing.

**personalization token** — A placeholder in a template (e.g. `{{first_name}}`) that gets replaced with recipient-specific data at send time.

**pluralization** — Selecting the grammatically correct plural/singular (and, in some languages, other numeric forms) of a word based on a count, needed for correct localized notification text (e.g. "1 comment" vs "2 comments").

**preference center** — A user-facing settings page where a user can control which notification types they receive and on which channels, rather than an all-or-nothing unsubscribe.

**push notification** — A notification delivered directly to a device (mobile or desktop/browser) outside the app itself, via a platform push service like APNs or FCM, typically appearing even when the app isn't open.

**quiet hours** — A configured time window (e.g. overnight, per the user's timezone) during which non-urgent notifications are held back and delivered later instead of interrupting the user.

**read state** — Whether a given notification has been marked as read by the user, tracked per notification (and often per user/device) to drive unread counts and inbox display.

**right-to-left (RTL)** — A text direction (used by languages like Arabic and Hebrew) that requires mirrored layout in notification UI and templates, not just translated text.

**send budget** — A cap on the total number of notifications a user (or the system overall) can receive/send within a period, used to enforce restraint across multiple notification types collectively, not just per-type (see frequency cap).

**sender reputation** — A score, maintained by mailbox and carrier providers, reflecting how trustworthy a sending domain/IP is, based on factors like bounce rates, complaint rates, and engagement; directly affects inbox placement.

**seen vs read** — A distinction where "seen" means the notification was displayed/rendered to the user (e.g. appeared in a feed), while "read" means the user actively opened or acknowledged it — not all seen notifications are read.

**shared IP** — A sending IP address used by multiple senders (typically smaller-volume senders) through the same ESP, where reputation is a pooled average across everyone using that IP.

**SMS (Short Message Service)** — A text-message channel delivered via mobile carriers, high open rates and near-real-time delivery, but limited to short plain text and subject to per-message cost and regulation (e.g. TCPA).

**soft bounce** — A temporary delivery failure (e.g. mailbox full, server temporarily down) where retrying later may succeed, unlike a hard bounce.

**spam complaint** — An action where a recipient marks a message as spam/junk in their mail client, reported back to the sender via a feedback loop; a strong negative signal for sender reputation.

**SPF (Sender Policy Framework)** — An email authentication method where a domain publishes a DNS record listing which mail servers are authorized to send on its behalf, letting receiving servers reject mail claiming that domain from unauthorized servers.

**subdomain separation** — Sending different message categories (e.g. transactional vs. marketing) from distinct subdomains (e.g. `mail.` vs `news.`) so that reputation problems in one category (like marketing spam complaints) don't damage deliverability of the other (like critical transactional email).

**suppression list** — A list of addresses/numbers that should never be sent to again, populated from hard bounces, spam complaints, and unsubscribes, checked before every send.

**TCPA (Telephone Consumer Protection Act)** — US law restricting automated calls and texts (including SMS) to consumers, generally requiring prior express consent and providing for statutory damages, making SMS opt-in especially strict.

**template** — A reusable message structure with placeholders for dynamic content (personalization tokens), used to generate the final rendered notification for each recipient/event.

**timezone formatting** — Rendering dates/times in a notification according to the recipient's local timezone rather than the server's or a fixed timezone, so "3pm" means 3pm for them.

**transactional message** — A message triggered by and directly related to a specific action the user took or a state change tied to their account (e.g. password reset, order confirmation, payment failed) — generally exempt from marketing opt-in/unsubscribe rules because it's expected and necessary for using the product.

**unread count** — The number of notifications a user has not yet marked as read, typically shown as a number near an inbox or bell icon.

**unsubscribe** — The action and mechanism by which a user opts out of receiving further messages of a given type or from a given sender.

**webhook (delivery event)** — An HTTP callback that a delivery provider sends to your system to report what happened to a message after it was sent (delivered, bounced, opened, complained), used to update suppression lists and delivery status.
