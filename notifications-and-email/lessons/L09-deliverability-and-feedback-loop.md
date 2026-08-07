# Deliverability and Feedback
> Sending a message is not the same as delivering it — deliverability is earned continuously through authentication and reputation, and lost in an afternoon by ignoring the signals mailbox providers send back.

**Tier:** 9/10 - Deliverability and Feedback | **Lesson handle:** `deliverability-and-feedback-loop`

## Intuition

Imagine you're a stranger showing up at someone's door claiming to deliver a package from a company they trust. The homeowner has three questions before they let you in: are you who you say you are, does the company you claim to represent actually vouch for you, and do you have a history of showing up with junk instead of real packages. Email deliverability is exactly this doorstep interaction, repeated billions of times a day, adjudicated automatically by Gmail, Outlook, Yahoo, and every other mailbox provider on earth.

You don't get to skip this. It doesn't matter how well-templated your email is, how perfectly localized, how precisely batched to avoid fatigue — if the receiving mail server doesn't trust the messenger, the message never reaches the inbox tab, or it never reaches the inbox at all. It lands in spam, or worse, gets silently dropped with no bounce and no explanation. This lesson is about earning and keeping that trust: proving identity with SPF, DKIM, and DMARC; building and protecting sender reputation; processing the feedback the ecosystem gives you (bounces and complaints) so you never send to people who don't want it or addresses that don't exist; and sending idempotently so your own retry logic never becomes the thing that tanks your reputation.

Every other lesson in this guide assumes the pipe works. This lesson is about keeping the pipe open.

## What's actually happening

### Authentication: proving you are who you say you are

When a receiving mail server gets a message claiming to be from `noreply@yourapp.com`, it has no inherent reason to believe that. Email's core transport protocol (SMTP) was designed in an era with no adversaries in mind — the "From" header is just text, trivially forgeable. Three DNS-based mechanisms, layered together, let receivers verify authenticity:

**SPF (Sender Policy Framework)** is a DNS TXT record on your sending domain that lists which mail servers are allowed to send email claiming to be from that domain. When a receiving server gets a message, it checks the connecting server's IP against your domain's SPF record. If your delivery provider's servers aren't listed, the message fails SPF. SPF authenticates the *envelope sender* (the technical return-path address), not the visible "From" header a human sees — an important and commonly misunderstood distinction.

**DKIM (DomainKeys Identified Mail)** is a cryptographic signature. Your sending domain publishes a public key in DNS; your delivery provider signs each outgoing message with the matching private key, covering specific headers and the body. The receiver fetches your public key from DNS and verifies the signature. If even one byte of the signed content changed in transit, verification fails. DKIM proves the message wasn't tampered with and really was signed by a party holding your private key — it survives forwarding better than SPF does, because forwarding doesn't touch the signed content.

**DMARC (Domain-based Message Authentication, Reporting and Conformance)** sits on top of both. It's a DNS TXT record that does two things: it tells receivers what to do when a message fails SPF and/or DKIM alignment (`p=none` — do nothing, just report; `p=quarantine` — send to spam; `p=reject` — refuse delivery outright), and it gives you an email address where receivers send aggregate reports about what they saw claiming to be from your domain. The "alignment" piece matters — DMARC requires that the domain in the visible From header matches (or is a subdomain of) the domain that passed SPF or DKIM. This closes the gap where an attacker could pass SPF for their *own* domain while spoofing your visible From header.

> **Common misconception:** "I set up SPF, so I'm authenticated." SPF alone authenticates the invisible envelope sender, not the domain a human actually sees in their inbox. An attacker can pass SPF for evil.com while forging a From header of yourbank.com, and without DMARC alignment checks, nothing catches that. You need all three working together — SPF and DKIM as the mechanisms, DMARC as the policy that ties them to the visible From domain and tells receivers what to do on failure.

```mermaid
sequenceDiagram
    participant App as Your app
    participant ESP as Delivery provider
    participant DNS as Your DNS records
    participant MB as Receiving mailbox (Gmail etc.)

    App->>ESP: Send message (From: you@yourapp.com)
    ESP->>ESP: Sign message body/headers with DKIM private key
    ESP->>MB: Deliver via SMTP from provider's IP
    MB->>DNS: Look up SPF record for yourapp.com
    DNS-->>MB: Is this IP an authorized sender?
    MB->>DNS: Look up DKIM public key for yourapp.com
    DNS-->>MB: Verify signature matches
    MB->>DNS: Look up DMARC policy for yourapp.com
    DNS-->>MB: p=reject / quarantine / none + alignment rule
    MB->>MB: Combine authentication + reputation + content signals
    MB-->>App: Inbox, spam folder, or silent drop
```
**Takeaway: authentication is a three-legged DNS handshake that happens on every single message, invisibly, before reputation or content is even considered.**

Practically, you almost never hand-manage SPF and DKIM signing yourself. Your delivery provider (Section on providers, previous lesson) gives you DNS records to add — a DKIM key pair, an SPF include, sometimes a custom "return-path" subdomain for better alignment. You add those to DNS once and the provider signs and routes on your behalf. DMARC you own directly: publish a `p=none` policy first so you can read the reports without risking real mail, watch the reports for a few weeks to confirm everything you actually send is passing, then ratchet up to `p=quarantine` and eventually `p=reject` once you're confident nothing legitimate is failing.

### Reputation: the score nobody shows you

Authentication answers "is this really you?" Reputation answers "should we trust *you*, specifically, going forward?" Every mailbox provider maintains an internal, never-fully-disclosed reputation score per sending domain and per sending IP, built from signals like: how many recipients mark your mail as spam, how many recipient addresses bounce, how consistent your sending volume is, whether recipients open and engage with your mail, how old and "warmed" your sending domain/IP is, and whether your content trips spam-pattern heuristics.

This score is why the same email content sent from a fresh domain and from a five-year-old domain with a clean history can land in completely different places — one in the inbox, one in spam, one nowhere. Reputation is slow to build and fast to lose. A single bad campaign — buying a list, sending to stale addresses, ignoring unsubscribes — can tank a domain's reputation for weeks.

The practical implication for engineers: **reputation is a shared resource you can spend down accidentally.** If transactional and marketing mail share the same sending domain and IP pool, a sloppy marketing campaign that spikes complaints can drag down deliverability for password reset emails too. This is the technical reason (beyond the legal one covered in the preferences lesson) that transactional and marketing streams are kept on separate subdomains or dedicated IPs — `transactional.yourapp.com` versus `marketing.yourapp.com` — so a reputation hit in one doesn't bleed into the other.

### The feedback loop: bounces, complaints, suppression

Sending is not fire-and-forget. The ecosystem talks back, and ignoring what it says is the single fastest way to burn reputation.

**Bounces** come in two flavors. A *hard bounce* means the address is permanently invalid — doesn't exist, domain doesn't exist, mailbox closed. A *soft bounce* is temporary — mailbox full, receiving server briefly down, message too large. Your delivery provider reports both back to you (via webhook, typically) with a bounce classification. The rule that must never be broken: **hard-bounced addresses go on a suppression list and never get mailed again**, automatically, without a human in the loop. Continuing to send to addresses that hard-bounce is one of the most reliable ways mailbox providers identify a sender as careless or malicious — it looks exactly like what a spammer with a stale, purchased list does.

**Complaints** (a.k.a. "this is spam" clicks, feedback loop reports, FBL) are the sharpest signal a receiving provider gives you. When a recipient clicks "report spam" instead of unsubscribing, major providers relay that back to your delivery provider, which relays it to you. A complaint is worse than an unsubscribe in every way: it dings your domain reputation directly with the provider that received it, and it means your unsubscribe flow failed that person — they didn't trust it to work, or didn't know it existed, so they escalated. **Any address that complains must be suppressed immediately and permanently**, same as a hard bounce, no exceptions, regardless of what your own preference center says. A complaint overrides everything.

**Suppression lists** are the enforcement mechanism tying it together: a durable, provider-agnostic list of addresses that must never receive mail again, populated from hard bounces, spam complaints, and legal opt-outs. Suppression must be checked at *send time*, not just at list-import time — a "never contact these people again" record only works if every code path that sends mail consults it, including one-off admin scripts, re-engagement campaigns, and anything triggered by an event handler that doesn't route through your normal notification service.

```mermaid
stateDiagram-v2
    [*] --> Sendable
    Sendable --> Delivered: accepted by receiving server
    Sendable --> SoftBounced: temporary failure
    SoftBounced --> Sendable: retry later (backoff)
    SoftBounced --> Suppressed: repeated soft bounces
    Sendable --> HardBounced: permanent failure
    HardBounced --> Suppressed: automatic, immediate
    Delivered --> Complained: recipient marks spam
    Complained --> Suppressed: automatic, immediate, no override
    Delivered --> Unsubscribed: recipient opts out
    Unsubscribed --> Suppressed: honored per topic/channel
    Suppressed --> [*]: never sent to again
```
**Takeaway: every negative signal — soft, hard, or human — has exactly one terminal path, and it's suppression; nothing routes back to "keep sending."**

### Idempotency: the retry that shouldn't cost you a complaint

Distributed systems fail partway through. Your notification worker sends an email, the network blips before you get the provider's success response, your retry logic — reasonably — fires again. Now the recipient gets the same "your payment failed" email twice, or five times if the failure repeats. At best this is annoying; at worst, a recipient who gets duplicate marketing email or duplicate alerts marks it spam, and you've converted a transient infrastructure hiccup into a permanent reputation hit and a suppressed address.

The fix is the same idempotency pattern used everywhere else in distributed systems: every notification-worthy event gets a stable, deterministic key — often `event_id` plus `channel` plus `recipient`, or a hash of the semantically meaningful fields — and before sending, you check whether that key has already been sent (or is currently in flight). If it has, you skip. Most delivery providers also support passing an idempotency key on the send API itself, so even if your own dedup check has a gap, the provider's is a second backstop. This isn't optional plumbing — it's the mechanism that makes "retry on failure" safe to do at all. Without it, your reliability engineering directly damages your deliverability.

The other half of idempotent sending is *at-least-once delivery with exactly-once effect*: your queue or event bus may deliver the same event to your notification worker more than once (that's the normal contract for most message queues), so the dedup check has to live at the point of actually calling the delivery provider, not earlier in the pipeline where a duplicate could still slip through.

## The workflow (copy this)

1. **Authenticate the domain before sending real volume.** Add SPF, DKIM, and a DMARC record (`p=none` to start) using the DNS values your delivery provider gives you. Verify all three pass using your provider's test tools or a seed-list checker before flipping on production traffic.
2. **Separate reputation surfaces.** Use distinct sending subdomains (and, at scale, distinct IP pools) for transactional versus marketing mail, so a reputation hit in one stream can't drag down the other.
3. **Wire up bounce and complaint webhooks from day one**, not after your first deliverability incident. Every hard bounce and every complaint writes to a suppression table synchronously with processing the webhook — don't batch this on a delay.
4. **Gate every send path through the suppression list**, including admin tools, backfills, and anything that doesn't go through your primary notification service. A suppression list that only some code paths check isn't a suppression list.
5. **Generate a stable idempotency key per notification event** (event id + channel + recipient) and check/record it atomically before calling the delivery provider. Pass it through to the provider's own idempotency parameter if one exists as a second layer.
6. **Ratchet DMARC policy up over weeks, not days.** Watch aggregate reports at `p=none`, confirm your own legitimate mail streams are all passing, then move to `p=quarantine`, then `p=reject`.
7. **Warm new sending domains/IPs gradually.** Start with low volume to your most engaged users and ramp — sending your full volume immediately from a brand-new domain looks exactly like spammer behavior to receiving providers.
8. **Monitor bounce rate and complaint rate as first-class metrics**, not an afterthought — this is covered fully in the next lesson, but the instrumentation for it starts here.

## Produce the artifact

Design a **suppression and feedback-handling schema** for a notification platform. Produce:

1. A `suppressions` table/model with columns for: recipient identifier, channel (email/SMS/push), reason (`hard_bounce`, `complaint`, `unsubscribe`, `manual`), source event id, and timestamp.
2. Pseudocode for the webhook handler that processes a delivery provider's bounce/complaint event and writes to that table — make it idempotent itself (what happens if the provider redelivers the same webhook twice?).
3. Pseudocode for the send-time guard: given a recipient and channel, how does the send path check suppression before calling the delivery provider, and what does it do if the check itself is unavailable (fail open or fail closed — pick one and justify it)?
4. The idempotency key scheme for outbound sends: what fields compose the key, where it's checked, and what happens on a duplicate detection (silently skip? log? return the original result?).

Keep it to schema plus pseudocode — no need for a working implementation, but every field and code path should be one you could hand to another engineer and have them build from.

## Pitfalls

- **Treating DMARC `p=reject` as step one.** Jumping straight to reject before confirming (via aggregate reports) that all your legitimate sending sources pass authentication will silently drop real mail — including mail from tools you forgot were sending on your domain's behalf, like a support ticketing system or a CRM.
- **Confirming a hard bounce is truly permanent before suppressing.** Some providers loosely classify ambiguous failures as "hard" — but the far more common and costlier mistake is the opposite: treating a hard bounce as retryable and continuing to send. When in doubt, suppress; a false-positive suppression costs one address, a missed suppression costs domain reputation.
- **Letting marketing and transactional share a sending domain "for now."** This tends to get grandfathered in forever because splitting domains later means re-warming a new one. Set it up separately from the start.
- **Silent drops mistaken for successful sends.** Receiving providers sometimes accept a message at the SMTP layer (no bounce) and then quietly file it to spam or drop it later based on reputation. A clean bounce log does not mean your mail is reaching inboxes — this is why engagement metrics (opens, in-app read receipts) matter as a deliverability signal too, not just delivery API responses.
- **Idempotency keys that aren't actually stable.** Using a timestamp or a freshly generated UUID as part of the dedup key defeats the purpose — if the key changes on retry, every retry looks like a new, distinct send. The key must be derivable identically from the same underlying event every time.
- **Suppression checked only at import time.** If you scrub a list against suppressions once when it's uploaded but the campaign runs three weeks later, addresses that complained or bounced in between still get mailed. Check at send time, not list-prep time.
- **No suppression on SMS/push.** Suppression logic often gets built for email only because that's where bounce/complaint webhooks are most visible, but TCPA-covered SMS opt-outs and push token invalidations (a user uninstalled the app) need the identical never-send-again treatment.

## Terms used

- **SPF (Sender Policy Framework):** DNS record listing IP addresses/servers authorized to send mail for a domain; authenticates the envelope sender.
- **DKIM (DomainKeys Identified Mail):** Cryptographic signature added to outgoing mail, verified against a public key published in DNS; proves the message wasn't altered and was signed by a legitimate key holder.
- **DMARC (Domain-based Message Authentication, Reporting and Conformance):** DNS policy record tying SPF/DKIM results to the visible From-header domain (alignment), specifying what receivers should do on failure, and providing an aggregate reporting channel.
- **Sender reputation:** A mailbox provider's internal, evolving trust score for a sending domain/IP, built from bounce rate, complaint rate, engagement, and volume consistency.
- **Hard bounce:** A permanent delivery failure (invalid address/domain) — must trigger immediate, permanent suppression.
- **Soft bounce:** A temporary delivery failure (full mailbox, server down) — eligible for retry with backoff, escalates to suppression if persistent.
- **Complaint (FBL, feedback loop report):** A recipient marking a message as spam, relayed back to the sender by the receiving mailbox provider; the strongest negative signal in the ecosystem.
- **Suppression list:** The durable record of addresses/identifiers that must never be sent to again, populated by bounces, complaints, and opt-outs, checked at send time.
- **Idempotency key:** A stable, deterministic identifier for a specific send attempt, used to detect and skip duplicate sends caused by retries or at-least-once delivery.
- **Domain/IP warming:** Gradually ramping sending volume on a new domain or IP so reputation builds credibly instead of triggering spam heuristics from a sudden volume spike.

## Going deeper

- Read your delivery provider's own deliverability documentation (most major ESPs publish detailed, current guides) rather than relying on general web advice — authentication requirements and DMARC guidance have shifted as major mailbox providers (Gmail and Yahoo notably tightened bulk-sender requirements in recent years) raise the bar, and provider docs track those changes fastest.
- Look into **BIMI (Brand Indicators for Message Identification)**, which lets an authenticated, DMARC-enforcing domain display a verified brand logo in supporting inboxes — a visible reward for having done the authentication work properly.
- Study how your delivery provider exposes bounce/complaint webhooks concretely (payload shape, retry/redelivery semantics) — the abstract feedback-loop model in this lesson has to be wired to a real API surface.
- Look at how large ESPs describe "list hygiene" practices — the operational discipline of removing stale, unengaged, or risky addresses proactively, before a bounce or complaint forces the issue.

## Check yourself

<details><summary>Answers</summary>

1. **What's the difference between what SPF authenticates and what DKIM authenticates, and why does DMARC need both?**
   SPF authenticates the envelope sender (which servers are allowed to send for a domain) by IP. DKIM authenticates message integrity and origin via cryptographic signature, and survives forwarding better. DMARC needs both because it requires *alignment* — the visible From-header domain matching a domain that passed SPF or DKIM — closing the gap where an attacker passes SPF for their own domain while spoofing the visible sender.

2. **Why must a complaint override a recipient's existing preference-center settings?**
   A complaint means the recipient trusted the "report spam" button more than they trusted your unsubscribe flow — it's a sharper, provider-verified negative signal that directly damages your domain reputation with that provider. Continuing to send to a complaining address, even if some unrelated preference toggle says "yes," reproduces the exact behavior mailbox providers use to identify bad senders.

3. **Why should transactional and marketing mail be sent from different subdomains rather than the same one?**
   Sender reputation is tracked per domain/IP. If both streams share a domain, a reputation hit from a sloppy marketing campaign (high complaint rate) can drag down deliverability for transactional mail like password resets, which recipients actually need to receive reliably.

4. **What makes an idempotency key for a notification send "stable," and why does that matter?**
   It must be derivable identically from the same underlying event every time — typically event id plus channel plus recipient — not a timestamp or freshly generated value. If retries produce different keys, every retry looks like a brand-new send, defeating deduplication and risking duplicate delivery that can trigger a spam complaint.

5. **Why isn't checking suppression at list-upload time sufficient?**
   Time passes between list prep and actual send — an address can bounce or complain in the interim from other campaigns. Suppression has to be enforced at send time, on every code path that sends mail, or addresses that should never be contacted again will still get mailed.

</details>

## TL;DR

- SPF, DKIM, and DMARC together prove message authenticity — SPF authenticates the envelope sender, DKIM authenticates content integrity via signature, DMARC ties both to the visible From domain (alignment) and sets an enforcement policy.
- Ratchet DMARC from `p=none` (report only) to `p=quarantine` to `p=reject` over weeks, after confirming legitimate senders all pass.
- Sender reputation is a slow-building, fast-losing score per domain/IP based on bounce rate, complaint rate, engagement, and volume consistency.
- Keep transactional and marketing mail on separate sending domains/subdomains so one stream's reputation damage can't sink the other.
- Hard bounces and spam complaints must trigger immediate, permanent, automatic suppression — no human-in-the-loop delay, no exceptions.
- Suppression must be checked at send time across every code path, not just at list-import time.
- Idempotency keys (stable, deterministic, derived from event + channel + recipient) prevent retries from becoming duplicate sends that cost you complaints.
- Warm new sending domains/IPs gradually rather than blasting full volume on day one.
- A clean bounce log doesn't guarantee inbox placement — engagement signals matter too, since providers can silently file mail to spam without bouncing it.
