# Secret Rotation
> Assume every key leaks eventually — design rotation, revocation, and expiry so a leak is an inconvenience, not an incident.

**Tier:** 4/10 - Secret Rotation | **Lesson handle:** `secret-rotation`

## Intuition

You already learned to issue API keys as revocable, hashable credentials (Lesson 3). Rotation is what happens *after* issuance, over the key's entire lifetime. The mental shift is this: don't design for "a key might leak." Design for "a key will leak, on a timeline you don't control, and you'll usually be the last to know."

Keys leak in boring, unglamorous ways: committed to a public repo, pasted into a Slack channel, logged in plaintext by a customer's own crash reporter, left in a Postman collection someone exports and emails around, sitting in a CI variable that gets echoed into build logs. None of this requires an attacker to be clever. It requires an integrator to be a normal, busy engineer who copy-pastes a value once and forgets it exists.

The old-world instinct is "we'll rotate keys when we suspect a leak." That's reactive, and reactive means slow — someone has to notice, decide, coordinate, and act, usually under pressure, usually after damage is already done. The platform-mindset instinct is: rotation is a *routine operation*, not an incident response. If rotating a key is as easy and safe as deploying a config change, people will do it proactively — on a schedule, before a contractor's access should have ended, before an employee who had the key leaves. If rotating a key is scary and can break production, nobody does it until it's forced on them, which is exactly when it's most costly.

The other habit to build here: leaked-credential scanning isn't optional hardening, it's a floor-level expectation now. GitHub scans public (and, for paying orgs, private) repos for recognizable secret patterns and will notify you or the vendor automatically. If your key format doesn't participate in that ecosystem, you're relying entirely on your customers noticing their own mistakes.

## What's actually happening

Three mechanisms do the real work, and they're distinct even though people often lump them together.

**Rotation** is the process of introducing a new credential and retiring an old one *without a gap where nothing works and without a moment where both credentials must be swapped atomically*. The key design constraint is overlap: the old key and the new key must both be valid for some window, so the integrator can update every system that holds the old value — servers, CI, background workers, mobile app configs pushed via remote config — before the old one dies. If you don't support overlap, you're not offering rotation, you're offering "regenerate and hope they update everything before their integration breaks at 2am."

**Revocation** is different: it's an immediate, one-way kill of a specific credential, used when you know or suspect it's compromised, not on a schedule. Revocation needs to be fast (seconds, not "next deploy") and needs to invalidate the credential everywhere it's checked — which means your key validation path can't be cached indefinitely somewhere that won't see the revocation. A revocation that takes 20 minutes to propagate because of a stale cache is a broken feature dressed up as a working one.

**Expiry** is revocation's proactive cousin: a credential dies on its own on a known schedule, whether or not anyone asked. Expiry matters for keys that are meant to be short-lived by design (sandbox test keys, temporary contractor access, session-scoped tokens) and it matters as a backstop for keys that never get rotated because nobody remembered to. An org policy of "keys expire after 12 months unless renewed" catches the credentials that would otherwise live forever in some forgotten cron job.

Leaked-credential scanning is the detection layer underneath all three. Two forms matter:
- **External scanning**: services like GitHub's secret scanning recognize your key's format (a stable prefix helps enormously here — see Lesson 3) in public and private commits, and can call a partner webhook you register so you get notified the moment your own customers' keys show up in a public repo, often within minutes.
- **Internal scanning**: your own logs, error trackers, and support-ticket systems are prime leak surfaces — a customer pastes a stack trace with an `Authorization` header into a support ticket, or your own backend accidentally logs request headers. Scanning your own systems for your own key format is table stakes.

The two axes below are what most platforms get wrong when they first ship key management: they build issuance and forget that rotation, revocation, and expiry are three separate flows with three separate triggers, not one "regenerate key" button.

| Mechanism | Trigger | Speed needed | User-visible risk if missing |
|---|---|---|---|
| Rotation | Scheduled / voluntary hygiene | Can be gradual, needs overlap window | People never rotate because it's scary; keys live forever |
| Revocation | Suspected or confirmed compromise | Immediate (seconds) | A known-leaked key stays live; damage compounds |
| Expiry | Time-based policy, no human trigger needed | N/A (automatic) | Stale/forgotten keys accumulate as permanent attack surface |

```mermaid
stateDiagram-v2
    [*] --> Active: key issued
    Active --> Overlapping: rotation started (new key issued)
    Overlapping --> Active: old key retired after grace window (new key becomes sole active key)
    Active --> Revoked: compromise suspected/confirmed
    Overlapping --> Revoked: old key revoked early if confirmed leaked
    Active --> Expired: TTL reached, not renewed
    Overlapping --> Expired: TTL reached mid-rotation
    Revoked --> [*]
    Expired --> [*]
```
**A key's life has three ways to end — scheduled retirement, immediate kill, or automatic timeout — and only rotation gives the integrator a safe window to migrate.**

## The workflow (copy this)

This is the sequence a platform team walks through when adding rotation to a key system that currently only supports "issue" and "delete."

1. **Support two simultaneously-valid keys per app/account, not one.** Your data model needs a key to have a status (`active`, `active-overlapping`, `revoked`, `expired`) and your auth middleware needs to accept any credential in an "active" state, not just "the current one." This is the single schema change that makes everything else possible.
2. **Add a rotation endpoint/action that issues a new key without invalidating the old one.** Calling "rotate" returns a brand-new key and sets both old and new to active. Nothing breaks for the integrator at this moment — that's the point.
3. **Set (or let the caller choose, within bounds) a grace period.** A default overlap window — commonly somewhere in the range of a week to 30 days depending on how core the credential is — after which the old key auto-expires. Surface the countdown to the integrator (dashboard banner, email, webhook event) so it isn't a silent cliff.
4. **Notify on every rotation and every approaching expiry.** Email or webhook the account owner immediately when a new key is issued (so an *unexpected* rotation — a sign of account takeover — is itself an alarm) and again as the grace window closes.
5. **Build revocation as a separate, always-available action, decoupled from rotation.** "Revoke this specific key right now" must work even if no new key has been issued yet — sometimes the right move is "kill it and let them request access again," not "kill it and hand them a replacement."
6. **Make revocation propagate fast.** If key validation is cached, cap the cache TTL tightly (seconds, not minutes) or invalidate the cache entry on revoke. A revoke that "works" 10 minutes later isn't a security control.
7. **Set a default expiry policy and enforce it uniformly**, not just for keys someone happens to remember to rotate. Sandbox/test keys can expire faster than live keys. Consider forcing rotation (not just warning) past some max age for high-privilege keys.
8. **Register for leaked-credential scanning on any platform your key format is likely to land in** (GitHub secret scanning is the big one for developer-facing products) and build the receiving webhook: on notification, auto-revoke or at minimum auto-flag and notify the account owner within minutes, not after a manual review queue.
9. **Log and expose rotation/revocation history to the integrator.** "Which key was used for this request, when was it created, when was it revoked, by whom/what" needs to be answerable both by your support team and, ideally, by the integrator themselves in their dashboard — this is what makes a leak *investigable* instead of just detected.

```mermaid
sequenceDiagram
    participant Dev as Integrator
    participant Dash as Your Dashboard/API
    participant Sys as Auth Middleware
    participant Scanner as Leak Scanner (e.g. GitHub)

    Dev->>Dash: Request key rotation
    Dash->>Dash: Issue new key, status=active
    Dash->>Dash: Old key status=active-overlapping
    Dash-->>Dev: New key + grace period end date
    Note over Sys: Both old and new key valid during overlap
    Dev->>Sys: Requests continue using old key (unnoticed for now)
    Dash->>Dev: Reminder email as grace window closes
    Dev->>Sys: Systems updated to new key
    Dash->>Dash: Grace window ends -> old key expires
    Scanner-->>Dash: Webhook: old key pattern found in public repo
    Dash->>Dash: Auto-revoke immediately (already expired, but confirm + alert)
    Dash-->>Dev: Notify: leaked key detected and revoked
```
**Rotation gives a safe migration window; revocation and leak-scanning are the fast, unplanned exits that run independently of it.**

> **Common misconception:** "Rotating a key" means the old one stops working immediately, like changing a password. If that's how your rotation works, integrators will avoid rotating until they're forced to, because rotation itself becomes an outage risk. The whole value of rotation as a *routine* practice comes from the overlap window — old and new both valid — which is precisely what distinguishes it from revocation.

> **Common misconception:** Expiry and revocation are the same thing with different names. They're not — expiry is time-based and passive (nobody has to act, it just happens), revocation is event-based and active (someone or something decided *right now* this credential is dead). A system that only has "delete key" has revocation but not expiry, and will accumulate forgotten, never-rotated, effectively-permanent keys.

## Produce the artifact

Write a one-page **Key Lifecycle Policy** for your API, aimed at both your own team and integrators reading your docs. Include:

1. **States and transitions** — list every state a key can be in (active, overlapping, revoked, expired) and what triggers each transition. A simple table is fine; you can adapt the state diagram above.
2. **Default grace period** for rotation, and whether it's configurable per plan/tier.
3. **Default expiry policy** — do keys expire automatically at all? After how long? Does it differ for test/sandbox vs. live keys?
4. **Revocation SLA** — how fast does a revoked key actually stop working, end to end (including any caching layer)? State it honestly; if you don't know, that's the first thing to go measure.
5. **Notification triggers** — the exact list of events that generate an email/webhook to the account owner (new key issued, grace period ending, key revoked, leaked-credential match found).
6. **Leaked-credential scanning coverage** — which external scanners you're registered with (if any), and what your internal logging/support-ticket scrubbing does about your own key format appearing in plaintext.

This artifact becomes both an internal engineering reference and — trimmed of internal detail — a section of your public API docs (tie-in to Lesson 9, Developer Experience). Integrators with any security maturity will look for exactly this page before they trust you with credentials.

## Pitfalls

- **No overlap window ("hard cutover" rotation).** Forces integrators to either risk a synchronized break or avoid rotating altogether. This is the single most common mistake and it undermines the entire premise that rotation should be routine.
- **Revocation that isn't actually fast.** A revoke button that "works" but is masked by a 15-minute cache TTL on your auth layer gives false confidence. Test the actual end-to-end propagation time, don't assume it.
- **No expiry at all.** Without a backstop, some fraction of issued keys will simply never be rotated by anyone, ever, and will sit as permanent, unmonitored attack surface for the life of the product.
- **Treating "regenerate" as rotation.** A button that immediately invalidates the old key and hands back a new one is revocation-plus-issuance wearing a rotation costume. It has none of rotation's safety properties.
- **Silent rotation/revocation.** If the account owner isn't notified when a key is created, rotated, or revoked, an attacker who compromises the dashboard itself (not just a leaked key) can rotate keys under your integrator's nose and you've lost your best early-warning signal.
- **No stable, greppable key format.** If keys don't have a recognizable, consistent prefix and shape (Lesson 3), leaked-credential scanners — yours or third-party — can't reliably find them, and your entire detection layer is weaker for it.
- **Ignoring your own systems as a leak vector.** Teams build elaborate external scanning and forget that their own logs, error trackers, and support tools routinely capture full request headers, including the customer's own key.
- **One grace period for every credential regardless of privilege.** A read-only, low-scope key and a full-access live key don't need the same rotation cadence or expiry policy; treating them identically means either annoying low-risk integrators or under-protecting high-risk ones.

## Terms used

- **Rotation** — replacing a credential with a new one while keeping the old one valid for a defined overlap/grace period, so nothing breaks mid-migration.
- **Grace period / overlap window** — the span of time during which both the old and new credential are simultaneously valid.
- **Revocation** — immediate, deliberate invalidation of a specific credential, independent of any rotation in progress.
- **Expiry** — automatic, time-based invalidation of a credential that requires no human action to trigger.
- **Leaked-credential scanning** — automated detection (by you or a third party such as a source-hosting platform) of your credential format appearing somewhere it shouldn't, e.g. a public code repository.
- **Propagation time** — how long it actually takes, end to end including any caching, for a revocation or expiry to take effect across all systems that check the credential.

## Going deeper

- If your platform issues OAuth access/refresh tokens (Lesson 5) rather than long-lived API keys, the same three mechanisms apply but the vocabulary shifts: "rotation" becomes refresh-token exchange, and short-lived access tokens make revocation-propagation delay much less consequential because the token dies on its own within minutes anyway.
- Look at how major API platforms structure their own key-prefix and secret-scanning partner programs — the pattern of "stable, recognizable prefix + registered partner webhook with a scanning platform" is close to an industry norm for anything developer-facing, and reading a real vendor's public secret-scanning partner docs is worth the half hour.
- Secret rotation for *your own infrastructure's* secrets (database passwords, internal service-to-service credentials) is a related but distinct discipline from rotating credentials you *issue to customers* — the mechanisms rhyme (overlap windows, automated rotation) but the audience and blast radius differ. Don't conflate the two when writing internal policy.

## Check yourself

<details>
<summary>Questions</summary>

1. Why does a rotation flow that immediately kills the old key fail to deliver rotation's core benefit, even though a new key is issued?
2. Name two ways revocation and expiry differ, beyond just "one is manual and one is automatic."
3. Why does a stable, recognizable key prefix matter specifically for leaked-credential scanning, as opposed to just key issuance?
4. What's wrong with measuring "revocation works" purely by checking that the database row's status flipped to `revoked`?
5. Give one reason a platform might want different grace periods for different key types rather than one global default.

</summary>
<details>
<summary>Answers</summary>

1. If the old key dies the instant the new one is issued, the integrator has no window to update every system that holds the credential — it's functionally the same risk as a hard cutover, just with a friendlier UI. The benefit of rotation is specifically the overlap period that lets migration happen without an outage.
2. Revocation is event-triggered (a specific decision made in response to a specific concern) and typically needs to be fast and immediate; expiry is time-triggered, requires no human decision at the moment it happens, and is meant as a routine backstop rather than an incident response. They also usually have different UX: revocation is often a deliberate dashboard action with confirmation, expiry is a passive/background policy.
3. Scanners (external ones like a source-hosting platform's, or your own internal log/ticket scrubbing) work by pattern-matching on recognizable credential shapes. A key with no distinguishing prefix or format is indistinguishable from any other random string in a codebase or log, so nothing can reliably flag it as "this is one of our secrets" versus, say, a random UUID or hash.
4. The database status is only meaningful if every system that authorizes requests actually checks current status before granting access. If auth decisions are served from a cache that isn't invalidated on revoke, the key can keep working in practice for however long that cache lives, regardless of what the database says.
5. Higher-privilege or higher-blast-radius keys (e.g., full-access live keys) warrant shorter grace periods and stricter expiry to limit the window a leaked credential stays useful; low-risk, narrowly-scoped, or sandbox keys can tolerate longer windows without meaningfully increasing risk, and forcing them onto the strict schedule just adds friction for no security benefit.

</details>
</details>

## TL;DR

- Design for "every key leaks eventually," not "keys might leak" — that shift makes rotation routine instead of reactive.
- **Rotation** = new + old key both valid during a grace/overlap window, so migration is safe. Without overlap, it's not really rotation.
- **Revocation** = immediate, deliberate kill of one credential, independent of rotation, triggered by suspected/confirmed compromise.
- **Expiry** = automatic, time-based death with no human trigger — the backstop that catches keys nobody remembers to rotate.
- Revocation is only real if propagation is fast end-to-end, including any caching layer in your auth path — measure it, don't assume it.
- Notify the account owner on every rotation, approaching expiry, and revocation — an *unexpected* rotation is itself a security signal.
- Register for leaked-credential scanning (e.g. a source-hosting platform's secret scanning) and scrub your own logs/support tools — your own systems are a common leak vector.
- A stable, recognizable key prefix (from Lesson 3) is what makes scanning possible at all.
- Vary grace periods and expiry by key privilege — high-access live keys deserve tighter policy than sandbox or read-only keys.
- Publish a Key Lifecycle Policy: states, transitions, default grace period, expiry policy, revocation SLA, and notification triggers.
