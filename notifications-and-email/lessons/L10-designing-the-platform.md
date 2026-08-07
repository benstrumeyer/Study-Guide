# The Notification Platform
> Every layer you've built — channels, templates, inbox, preferences, batching, deliverability — only earns the name "platform" once it's composed with one hard wall down the middle: transactional never touches marketing.

**Tier:** 10/10 - The Notification Platform | **Lesson handle:** `designing-the-platform`

## Intuition

You've spent nine lessons building parts: a channel picker, a template engine, an inbox with read state, a preference center, a batching layer, a deliverability posture. Each part is defensible in isolation. The failure mode at this rung isn't in any single part — it's in the wiring between them, and in the one architectural decision that, if you get it wrong, poisons everything downstream: letting transactional and marketing traffic share infrastructure.

Think of it like a hospital with one mailroom. If the mailroom that delivers lab results is the same mailroom that delivers drug-rep flyers, and enough flyers get thrown away unopened, the postal service starts throttling *everything* that mailroom sends — including the lab results. The fix isn't a better flyer. It's two mailrooms, two reputations, two sets of rules, sharing a building but not a truck.

That's the whole lesson. A notification platform is not a bigger notification service. It's the same nine capabilities you already know, deliberately partitioned so that one stream's failure can never become another stream's outage.

## What's actually happening

By this point every piece exists somewhere in your system:

- An **event** happens (order shipped, comment posted, weekly digest cron fires).
- A **rule** decides who gets told, on what channel(s), and how urgently (Lesson 3).
- A **template** renders content from data, localized (Lesson 5).
- A **provider integration** hands the rendered message to an ESP, APNs/FCM, or SMS gateway (Lesson 4).
- The **inbox** persists in-app items with delivered/seen/read state (Lesson 6).
- **Preferences** gate whether the send happens at all (Lesson 7).
- **Batching** decides whether it happens now or later, alone or bundled (Lesson 8).
- **Deliverability infrastructure** protects the sending reputation and processes the bounces/complaints that come back (Lesson 9).

"The platform" is the answer to three integration questions that don't show up when you build each piece alone:

**1. Where does transactional stop and marketing start, structurally — not just by policy?**

You already learned the definitional line in Lesson 3 (transactional serves a transaction the user initiated; marketing solicits one) and the legal stakes in Lesson 7 (unsubscribe must not silence transactional mail; CAN-SPAM/GDPR treat them differently). The platform question is: does your *infrastructure* enforce that line, or does it just document it?

If a single sending domain, a single IP pool, and a single ESP account carry both streams, then a poorly-targeted marketing campaign that spikes complaints will degrade the sender reputation shared by your password-reset emails. You cannot fix this with a code review checklist ("please tag this send as transactional"). You fix it by making the two streams physically incapable of sharing fate: separate sending subdomains, separate IP pools (or separate ESP accounts entirely), separate suppression logic, separate on-call alerting. A developer should not be able to accidentally send a marketing blast through the transactional pipe, because the pipe shouldn't exist for marketing traffic in the first place.

**2. What single service of record answers "should this notification exist"?**

Each earlier lesson gave you one gate: preferences say "is this topic on for this channel," batching says "is this the moment to send it," deliverability says "is this recipient suppressed." A platform needs these evaluated in a fixed order, by one component, so that every send path — the transactional order-confirmation code, the marketing campaign tool, the ad-hoc admin "send an announcement" button — goes through the same checks. If three different code paths each reimplement "check preferences, check suppression, check quiet hours," they will drift, and one of them will eventually leak a marketing email to someone who unsubscribed eight months ago.

**3. What do you actually watch, and what does it tell you to *stop* sending?**

A mature platform isn't graded on notifications sent. It's graded on delivery rate, complaint rate, and unsubscribe rate *per notification type*, and on the discipline to cut a notification type that's technically deliverable but not worth receiving. This is the return to Lesson 1's premise — attention is a borrowed budget — now operationalized as a metric you actually look at, not just a philosophy you agree with in the abstract.

### The composed architecture

```mermaid
flowchart TD
    E[Event: order.shipped, comment.created, digest.cron] --> R{Notification rule engine}
    R -->|policy: which channels, urgency, template| P{Preference & suppression check}
    P -->|blocked: opted out / suppressed| DROP[Drop, log reason]
    P -->|allowed| B{Batch or send now?}
    B -->|coalesce| Q[Digest queue]
    B -->|send now| T[Template render + localize]
    Q --> T
    T --> S{Stream router}
    S -->|transactional| TX[Transactional pipe\nown domain, own IP pool]
    S -->|marketing| MK[Marketing pipe\nown domain, own IP pool]
    TX --> PR1[Provider: ESP / APNs / FCM / SMS]
    MK --> PR2[Provider: ESP]
    PR1 --> FB[Delivery, bounce, complaint webhooks]
    PR2 --> FB
    FB --> SUP[Suppression list]
    SUP --> P
    PR1 --> INBOX[In-app inbox write]
    PR2 -.->|marketing rarely writes inbox| INBOX
```

**Takeaway: every send passes through one preference/suppression gate before the streams fork, and never after — so the two pipes can fail independently without either leaking around the gate.**

Notice the loop: feedback from the provider (bounces, complaints) feeds the suppression list, which feeds back into the preference check for the *next* send. This is Lesson 9's bounce handling wired into Lesson 7's preference center — the platform is where those two lessons stop being separate chapters and become one live circuit.

> **Common misconception:** "We'll use one ESP account with tags to separate transactional and marketing, and filter by tag in our reporting." Tags let you *report* on the split after the fact; they do nothing to *protect* one stream from the other's reputation damage, because most ESPs and receiving mailbox providers score reputation at the sending-domain/IP level, not the tag level. A shared-infrastructure "logical" separation is not a real separation — it's a spreadsheet column pretending to be a firewall.

## The workflow (copy this)

This is the checklist for standing up (or auditing) a notification platform, in build order:

1. **Draw the stream boundary first, before any code.** List every notification type you send today. For each, classify transactional or marketing using Lesson 3's test (did the user initiate the transaction this serves?). Anything ambiguous — "your trial ends in 3 days," "you have unread messages" — needs an explicit team decision, written down, not inferred at send time.

2. **Provision separate sending infrastructure per stream.** Separate subdomains (e.g., `notify.example.com` vs `news.example.com`), separate SPF/DKIM/DMARC setup per subdomain (Lesson 9), separate ESP sending pools or accounts if your provider supports it. Marketing IP/domain reputation should be able to crater without touching transactional deliverability, and vice versa.

3. **Build one preference-and-suppression service, called from everywhere.** Every send — no exceptions, including admin tools and one-off scripts — resolves through this service before rendering. It answers: is this topic enabled for this user on this channel, and is this recipient globally or per-stream suppressed. Nothing downstream re-implements this check.

4. **Route by stream after the gate, not before.** The rule engine decides content and urgency; the gate decides permission; only after both does the stream router pick transactional vs. marketing infrastructure. This ordering matters — if routing happens before the preference check, you risk a code path that skips the check for one stream.

5. **Wire provider feedback back into suppression, per stream.** Bounce and complaint webhooks (Lesson 9) update the suppression list scoped to the stream that generated them where the provider allows it. A marketing complaint should not auto-suppress transactional mail to that user (they may still need their receipts) — but a hard bounce (invalid address) should suppress both, since the address doesn't exist.

6. **Instrument delivery, complaint, and unsubscribe rate per notification type**, not just per stream. Aggregate "marketing delivery rate" hides that one specific campaign type is driving all your complaints. You need granularity down to the template/topic level to know what to cut.

7. **Establish a recurring "what should we stop sending" review.** Not a one-time launch decision — a standing practice. Pull the per-type metrics from step 6; anything with rising unsubscribe/complaint rate and flat engagement is a candidate to cut or demote to a less intrusive channel, independent of whether it's "technically working."

8. **Idempotency and retry safety apply platform-wide, not per-integration.** Every send call carries an idempotency key (Lesson 9); this must be true whether the call originates from the transactional order-service, the marketing campaign scheduler, or the digest cron — one retry policy, enforced at the platform boundary, not reinvented per caller.

## Produce the artifact

Write a one-page **Notification Platform Charter** for a product of your choosing (or your current job's product). It should contain, in this order:

1. **Stream inventory table** — every notification type, one row each, columns: name, stream (transactional/marketing), channel(s), trigger event, current infra (shared or separated — be honest if it's not separated yet).
2. **Infrastructure diagram** (reuse or adapt the flowchart above) showing where the fork happens and what's duplicated per stream (domain, IP pool, suppression list).
3. **The one metric per stream you'd escalate on** — for transactional, likely delivery rate/latency; for marketing, likely complaint rate — and the threshold that triggers a stop-and-investigate.
4. **One notification type you'd cut**, and the one-sentence reason (not "engagement is low" — the actual judgment: who is this serving, and is it worth the attention it costs).

This charter is the artifact a platform team actually keeps pinned up — it's what onboarding a new engineer to "why do we have two ESP accounts" looks like, and it's short enough that no one skips reading it.

## Pitfalls

- **Merging streams "temporarily" to save setup cost.** The shared-infrastructure shortcut at launch becomes permanent because nobody wants to migrate a live sending domain later — migrating sender identity mid-flight itself risks a reputation reset (Lesson 9). Pay the separation cost once, early.
- **Reporting-only separation.** Tagging sends by stream in your analytics without separating the underlying domain/IP/account gives you visibility without protection. You'll see the marketing complaint spike in your dashboard the same week transactional deliverability drops — and only then understand they were never actually isolated.
- **Multiple send call sites bypassing the shared preference gate.** Admin "send to all users" tools and one-off scripts are the most common leak — they were built fast, under time pressure, and skip the service everything else goes through. Audit for every code path that calls a provider API directly instead of going through the platform's single send entry point.
- **Treating "notifications sent" or "notifications delivered" as the success metric.** A platform that optimizes for volume delivered is optimizing for exactly the wrong thing — it will drift toward more sends, more channels, more urgency, because those all move the number up, right up until complaint rate forces a reckoning.
- **No standing review to cut notification types.** Every notification type ever shipped tends to stay shipped; nobody's job is to turn things off. Without a scheduled review (step 7 above), the platform accumulates unworn muscle memory in exactly the way Lesson 1 warned against — more sends chasing the same finite attention budget.
- **Suppression scoped too broadly or too narrowly.** Too broad (one global suppression list shared identically across streams) means a marketing opt-out silences password-reset email, which may violate the transactional-mail expectations users have and the legal distinctions from Lesson 7. Too narrow (never propagating a hard bounce across streams) means you keep hammering a dead address on both pipes, hurting both reputations independently.

## Terms used

- **Stream** — one of the two top-level categories (transactional, marketing) that a notification belongs to; determines infrastructure, legal handling, and consent requirements.
- **Sending reputation** — the trust score a receiving mailbox provider assigns to a sending domain/IP, built from historical delivery, bounce, and complaint behavior (Lesson 9).
- **Suppression list** — the set of addresses/identifiers a platform will not send to, populated by hard bounces, complaints, and unsubscribes, and scoped per stream where the distinction matters.
- **Rule engine** — the component that maps an incoming event to a decision about which notification(s), channels, and urgency apply (Lesson 3).
- **Idempotency key** — a unique identifier attached to a send request so that a retried request is recognized as a duplicate and not delivered twice (Lesson 9).
- **Notification type** — the finest-grained unit you should measure and decide to keep or cut at (e.g., "weekly digest," "comment reply," "cart abandonment"), more granular than "stream."

## Going deeper

- Re-read Lesson 3's transactional/marketing line and Lesson 7's legal floor (CAN-SPAM, GDPR, TCPA, CASL) side by side with this lesson's infrastructure split — the legal distinction is exactly why the infrastructure distinction has to be real, not cosmetic.
- Study how major ESPs (SendGrid, Postmark, Mailgun, SES) structure "dedicated IP pools" or "message streams" as a first-class primitive — providers that treat transactional/marketing separation as a built-in feature, rather than something you bolt on, are signaling how load-bearing this decision is in practice.
- Look at how your own organization's incident postmortems (if any exist) trace deliverability incidents back to a shared resource — that's the fastest way to find out whether your stream separation is real or theoretical.

## Check yourself

1. Why is tagging sends by stream in analytics insufficient to protect transactional deliverability from a marketing complaint spike?
2. In the composed architecture, why must the preference/suppression check happen *before* the stream router forks the send, and not after?
3. Give an example of a suppression event that should propagate across both streams, and one that should stay scoped to a single stream. Explain the difference.
4. What's wrong with measuring a notification platform's success primarily by "notifications delivered per day"?
5. Name three things a platform should share across both streams even though the sending infrastructure itself is separated.

<details><summary>Answers</summary>

1. Tags are metadata your own reporting reads; they don't influence how receiving mailbox providers score reputation, which happens at the sending-domain/IP level. Real protection requires physically separate domains/IP pools/accounts, not just a label in your database.
2. If routing happens first, it's possible to build a code path (an admin tool, a new integration) that reaches the transactional or marketing pipe without ever passing through the shared gate — the gate has to be the mandatory front door, not a step some paths remember to include.
3. A hard bounce (address doesn't exist) should suppress sending on both streams — there's no one to reach. A marketing complaint or unsubscribe should suppress only the marketing stream — the user may still need transactional mail like receipts and password resets, and continuing to send those isn't what they objected to.
4. It rewards volume, not value, and creates an incentive to send more, which directly works against the platform's actual job (Lesson 1's scarce-attention framing) and will eventually manifest as rising complaint rates that damage reputation.
5. The rule engine's decision logic, the preference/suppression service (single source of truth even if suppression scoping differs per stream), idempotency-key handling and retry policy, and the in-app inbox's read-state model (though marketing rarely writes to it, the underlying inbox architecture from Lesson 6 is shared infrastructure, not duplicated).

</details>

## TL;DR

- A notification platform is the deliberate composition of every prior lesson's piece, not a bigger version of any single piece.
- The one non-negotiable structural rule: transactional and marketing streams get separate sending domains/IP pools/accounts — reporting tags alone are not separation.
- Every send, from every code path, passes through one shared preference-and-suppression gate before the stream fork — no exceptions, no reimplementations.
- Provider feedback (bounces, complaints) flows back into suppression; hard bounces suppress both streams, marketing complaints suppress marketing only.
- Idempotency and retry policy are platform-wide guarantees, enforced once at the boundary, not per-integration.
- Measure delivery, complaint, and unsubscribe rate per notification type, not aggregate volume sent.
- Run a standing review to cut notification types whose complaint/unsubscribe trend outpaces their value — this is the platform's actual judgment layer, not an afterthought.
- The artifact that proves the platform is real: a one-page charter showing the stream inventory, the infrastructure fork, the escalation metric per stream, and at least one notification type you're willing to cut.
