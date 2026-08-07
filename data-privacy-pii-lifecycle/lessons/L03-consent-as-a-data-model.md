# L03 — Capture Consent as a First-Class Data Model

## Intuition

Most systems treat consent as a checkbox: `marketing_opt_in: true`. It gets set once at signup, maybe flipped by a settings toggle, and then nobody thinks about it again. The checkbox tells you the *current* state, but it can't answer the questions regulators, auditors, and your own legal team will actually ask: What did the user agree to, in what words, on what date, under what privacy policy version? Did they consent to email marketing specifically, or did we lump it in with "terms of service"? If they withdrew consent eighteen months ago, can you prove it — and did every downstream system that was using their email for marketing actually stop?

A checkbox is a snapshot. Consent is a *history*. The moment you need to defend a decision ("why did we email this person after they unsubscribed?") or serve a regulator's audit request, you need a ledger, not a flag. This lesson is about treating consent the way you'd treat money in a ledger system: append-only, versioned, attributable, and reconstructable at any point in time.

The other half of the intuition: consent is not the only lawful basis for processing data, and conflating "consent" with "permission to have your data at all" is a category error that breaks under the first GDPR audit. You process a customer's shipping address under *contract* — you don't need their consent to ship the thing they paid for, and you can't let them "withdraw consent" for it and still expect delivery. You process their marketing email under *consent*, which they genuinely can withdraw at any time, no questions asked. Getting this distinction wrong either makes your product legally fragile (treating contractual necessity as revocable consent) or ethically sloppy (treating consent-requiring processing as some other "basis" to dodge the opt-out requirement).

## What's actually happening

Under GDPR (and most modern privacy laws modeled after it — CCPA/CPRA, PIPEDA, LGPD, POPIA), every instance of processing personal data needs a **lawful basis**. GDPR Article 6 lists six:

1. **Consent** — the person said yes, freely, specifically, informed, unambiguously.
2. **Contract** — necessary to perform a contract with the person (shipping their order).
3. **Legal obligation** — you have to do it (tax records, KYC).
4. **Vital interests** — life-or-death (rare in normal SaaS).
5. **Public task** — official authority (mostly government/public bodies).
6. **Legitimate interests** — you have a legitimate business reason, balanced against the person's rights (fraud prevention, basic analytics, security logging).

Consent is just one of six, and it's the *hardest one to get right* because it comes with the most obligations: it must be as easy to withdraw as to give, it must be granular (not bundled with unrelated terms), it must be re-obtained when the purpose changes, and you must be able to prove it existed. Contract and legal-obligation bases don't have a withdrawal mechanism at all — you can't "opt out" of the address needed to ship your package, though you can cancel the contract itself.

This is why purpose limitation matters here specifically: each lawful basis is scoped to a **purpose**. "We have your email" is not a purpose. "We have your email for order confirmations (contract)" and "we have your email for product marketing (consent)" are two different purposes with two different bases, and mixing them under one flag is the single most common consent-model bug. If your schema has one `has_consent` column instead of per-purpose rows, you cannot express "yes to receipts, no to marketing" — which is exactly the split most users want.

The engineering translation: consent isn't a property of the *user*. It's a property of the **(user, purpose, version) triple at a point in time**, and it has state transitions. That's a state machine with a history table, not a boolean column.

## The workflow

Building a consent system, in order:

**1. Enumerate purposes before writing schema.**
Sit down with legal/product and list every distinct reason you touch personal data, and tag each with its lawful basis. Example for a B2C SaaS:

| Purpose | Lawful basis | Consent required? |
|---|---|---|
| account_creation | contract | no |
| order_fulfillment | contract | no |
| fraud_detection | legitimate interest | no (but disclosed) |
| product_analytics | legitimate interest | no (but disclosed) — or consent in EU depending on cookie classification |
| email_marketing | consent | yes |
| sms_marketing | consent | yes |
| third_party_ad_sharing | consent | yes |
| research_participation | consent | yes |

Purposes that don't require consent still need to exist as rows somewhere (you still need an audit trail of what basis you relied on and why), but the state-machine machinery below is really built for the consent-required rows.

**2. Model consent as versioned records, never as an update-in-place column.**
Every time consent state changes, you *insert*, you don't *update*. The old record stays, immutable, as history.

**3. Capture what was actually agreed to, not just that something was agreed to.**
Store a reference to the exact policy/notice version and the exact purpose text shown, not a live pointer to "whatever the privacy policy says today." Policies change; consent must be pinned to what the user actually saw.

**4. Build the state machine with a small, closed set of transitions.**
See the diagram below. Resist the urge to add ad-hoc states — GRANTED, WITHDRAWN, and EXPIRED cover nearly everything; anything else is usually a UI concern, not a data-model concern.

**5. Make "current effective consent" a derived read, not a stored field.**
`current_consent_for(user, purpose)` = latest record in the history table for that (user, purpose) pair. Never let some other table cache "is this user opted in" as a mutable flag that can drift from the ledger — that cache is exactly the bug this lesson exists to prevent.

**6. Wire every consent-gated write path to check current state at write time, not at read time.**
The marketing email job checks `current_consent_for(user, 'email_marketing').status == 'granted'` *right before sending*, not by trusting a stale flag pulled hours earlier.

**7. Propagate withdrawal downstream.**
When consent is withdrawn, anything relying on it (mailing list sync, ad platform audience sync, analytics export) needs to react — ideally via an event (`consent.withdrawn`) that downstream consumers subscribe to, not a nightly batch join that might lag by a day. This is the same "cascading" idea you'll formalize for deletion in L07, but for consent it's cascading *suppression*, not deletion.

## Produce the artifact

### Schema

```sql
-- Canonical list of purposes and their lawful basis.
-- This table changes rarely and is reviewed by legal, not by engineers ad hoc.
CREATE TABLE processing_purposes (
    purpose_key         TEXT PRIMARY KEY,        -- 'email_marketing', 'order_fulfillment', ...
    display_name        TEXT NOT NULL,
    lawful_basis        TEXT NOT NULL CHECK (lawful_basis IN
                            ('consent', 'contract', 'legal_obligation',
                             'vital_interest', 'public_task', 'legitimate_interest')),
    requires_consent    BOOLEAN NOT NULL,
    description          TEXT NOT NULL            -- shown to users at capture time
);

-- Immutable, versioned policy/notice text. Consent is pinned to a specific
-- version so you can always answer "what did they agree to, verbatim?"
CREATE TABLE consent_notice_versions (
    id                  BIGSERIAL PRIMARY KEY,
    purpose_key         TEXT NOT NULL REFERENCES processing_purposes(purpose_key),
    version             INT NOT NULL,             -- monotonic per purpose_key
    notice_text         TEXT NOT NULL,
    effective_from      TIMESTAMPTZ NOT NULL,
    UNIQUE (purpose_key, version)
);

-- Append-only consent event ledger. NEVER update rows in this table.
-- "Current state" is always derived by taking the latest row per (user, purpose).
CREATE TABLE consent_events (
    id                  BIGSERIAL PRIMARY KEY,
    user_id             UUID NOT NULL REFERENCES users(id),
    purpose_key         TEXT NOT NULL REFERENCES processing_purposes(purpose_key),
    notice_version_id   BIGINT NOT NULL REFERENCES consent_notice_versions(id),
    status              TEXT NOT NULL CHECK (status IN ('granted', 'withdrawn', 'expired')),
    method              TEXT NOT NULL,            -- 'signup_form', 'settings_toggle',
                                                    -- 'email_unsubscribe_link', 'import', 'api'
    actor               TEXT NOT NULL,            -- 'user' | 'admin' | 'system'
    ip_address          INET,                     -- for proving consent was actively given
    user_agent          TEXT,
    occurred_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()   -- ingestion time, may differ from occurred_at on backfill
);

CREATE INDEX idx_consent_events_current
    ON consent_events (user_id, purpose_key, occurred_at DESC);

-- Materialized "current state" view — a READ optimization, never the source of truth.
-- Rebuildable at any time from consent_events; if this and the ledger ever
-- disagree, the ledger wins and this view is wrong.
CREATE MATERIALIZED VIEW current_consent AS
SELECT DISTINCT ON (user_id, purpose_key)
    user_id, purpose_key, status, notice_version_id, occurred_at
FROM consent_events
ORDER BY user_id, purpose_key, occurred_at DESC;
```

Why append-only: an `UPDATE` that flips `status` from granted to withdrawn destroys the fact that consent was ever granted, and destroys the timestamp/IP/notice-version evidence with it. If a regulator asks "prove this user consented to marketing on March 3rd, 2024, and prove they withdrew it on June 10th, 2025," an update-in-place column can prove neither — it only knows the current value. The ledger answers both, plus "what exact text did they see."

### State machine

```
                    ┌─────────────┐
     (no record) ──▶│   NO_STATE   │  (purpose never presented to user)
                    └──────┬───────┘
                           │ present notice + capture explicit action
                           ▼
                 ┌───────────────────┐
        ┌───────▶│      GRANTED       │◀───────┐
        │        └─────────┬──────────┘        │
        │                  │                    │
        │   user withdraws │      re-consent    │ user re-grants
        │   (settings /    │      after policy  │ (settings /
        │   unsubscribe)   │      version bump   │ signup_form /
        │                  │      invalidates    │ unsubscribe undo,
        │                  │      old grant       │ if offered)
        │                  ▼                    │
        │        ┌───────────────────┐          │
        └────────│     WITHDRAWN      │──────────┘
                  └─────────┬──────────┘
                             │  purpose retired /
                             │  legal max duration hit
                             │  (e.g. re-consent required
                             │   every 24 months)
                             ▼
                  ┌───────────────────┐
                  │      EXPIRED       │  (terminal for that grant;
                  └───────────────────┘   re-grant creates a NEW event,
                                            doesn't "revive" this one)
```

Rules encoded by this machine:

- **NO_STATE is not the same as WITHDRAWN.** A user who was never asked has no opinion recorded; treat unknown as "cannot process under consent," same *practical* effect as withdrawn, but don't conflate the two in reporting — legal will want to distinguish "never asked" from "asked and said no" from "said yes then changed their mind."
- **GRANTED → WITHDRAWN must be as easy as the reverse.** If signup is one click and unsubscribe requires calling support, that's a compliance defect, not just bad UX (GDPR explicitly requires this symmetry).
- **A policy version bump invalidates old grants for that purpose.** If you materially change what "email_marketing" means (e.g., you start sharing marketing data with a new third-party ad network), the old GRANTED event was consent to the *old* notice text, not the new one. Model this as the old grant transitioning to EXPIRED and requiring a fresh GRANTED event against the new `notice_version_id` — don't silently reinterpret an old grant as covering new behavior.
- **Every transition is a new row, never a mutation.** "Re-granting" after withdrawal is a new GRANTED event, not an undo of the WITHDRAWN one — the WITHDRAWN event stays in history because it really happened.

### Reading current state (the query every consent-gated code path uses)

```sql
-- Is this user currently consented for this purpose?
SELECT status
FROM current_consent
WHERE user_id = $1 AND purpose_key = $2;
-- status = 'granted'  → allowed to process
-- status = 'withdrawn' / 'expired' / no row → NOT allowed
```

Any service that sends marketing email, syncs an ad-platform audience, or exports data to a research vendor calls this check immediately before acting — not once at the start of a batch job, but per-record, because state can change mid-run.

### Worked example: a user's consent lifecycle

Walk one user, `jane@example.com`, through eighteen months to see how the ledger reads in practice.

**March 3, 2024 — signup.** Jane checks an unticked box: "Send me product updates and offers" next to notice v1. This inserts:

```sql
INSERT INTO consent_events
    (user_id, purpose_key, notice_version_id, status, method, actor, ip_address, occurred_at)
VALUES
    ('jane-uuid', 'email_marketing', 101, 'granted', 'signup_form', 'user', '203.0.113.7', '2024-03-03T14:22:00Z');
```

Nothing is written to `consent_events` for `order_fulfillment` — it's a contract-basis purpose, not consent-gated, so it doesn't go through this ledger at all; it's tracked only as a `processing_purposes` row referencing "contract" as the basis, satisfied by the fact she placed an order.

**September 2024 — company changes marketing vendor, notice text changes materially** (now discloses sharing email hashes with a new ad platform). Legal ships notice v2 and the system re-triggers consent for every user whose latest `email_marketing` grant references v1:

```sql
INSERT INTO consent_events
    (user_id, purpose_key, notice_version_id, status, method, actor, occurred_at)
VALUES
    ('jane-uuid', 'email_marketing', 101, 'expired', 'policy_version_bump', 'system', '2024-09-15T00:00:00Z');
```

Jane is now NO_STATE-equivalent for `email_marketing` (latest status = expired) — marketing sends stop for her until she re-consents. She logs in, sees the new notice, and clicks "Yes, keep me subscribed":

```sql
INSERT INTO consent_events (..., notice_version_id, status, method, actor, occurred_at)
VALUES ('jane-uuid', 'email_marketing', 102, 'granted', 'settings_toggle', 'user', '2024-09-20T09:03:00Z');
```

**June 10, 2025 — Jane clicks "unsubscribe" in a marketing email.**

```sql
INSERT INTO consent_events (..., notice_version_id, status, method, actor, occurred_at)
VALUES ('jane-uuid', 'email_marketing', 102, 'withdrawn', 'email_unsubscribe_link', 'user', '2025-06-10T11:47:00Z');
```

`current_consent` now returns `withdrawn` for (jane, email_marketing). The marketing job's pre-send check skips her on the next campaign, and the `consent.withdrawn` event fired at insert time drives the ad-platform audience sync to remove her hashed email from the shared list within minutes, not at the next nightly batch.

If a support ticket six months later asks "why did Jane stop getting emails," the full answer — granted under v1, expired by a policy change, re-granted under v2, withdrawn via unsubscribe — is a single `SELECT * FROM consent_events WHERE user_id = 'jane-uuid' AND purpose_key = 'email_marketing' ORDER BY occurred_at`. A boolean column could never have answered that.

## Pitfalls

- **The single boolean column.** `users.marketing_opt_in BOOLEAN` cannot represent per-purpose granularity, cannot prove history, and gets silently overwritten by imports/migrations with no trace. This is the pitfall this whole lesson exists to fix.
- **Bundling consent with Terms of Service acceptance.** "By signing up you agree to our Terms and to receive marketing emails" is not valid consent under GDPR — consent must be separable from performing the contract. If withdrawing marketing consent would (even technically) block account access, it isn't freely given.
- **Treating "we have an email on file" as consent to email them for anything.** Consent is purpose-scoped. Collecting an email for password-reset (contract/legitimate interest) does not grant permission to use it for a newsletter (consent).
- **Silent auto-migration of consent across policy changes.** When the privacy policy changes materially, old consent doesn't automatically cover the new terms. Systems that just keep honoring old GRANTED rows forever, ignoring notice versioning, are accumulating legal risk invisibly.
- **Consent cache drift.** A denormalized "is_subscribed" flag on a CRM record that's supposed to mirror the ledger but gets updated by three different services independently — eventually one of them writes stale data and you email someone who withdrew consent two weeks earlier. If you cache, cache read-through from the ledger and treat the ledger as the single writer.
- **No proof of *how* consent was captured.** A checkbox pre-ticked by default, or consent inferred from inactivity ("we'll assume yes unless you opt out"), generally does not meet the "freely given, unambiguous" bar. Storing `method` and requiring it to be an active, opt-in action (never `default_checked`) is part of the audit trail, not decoration.
- **Forgetting expiry for jurisdictions that require re-consent.** Some regulators/contracts require re-affirming consent periodically (commonly cited: 24 months for marketing consent in several EU guidance documents). If your model has no EXPIRED transition, you'll keep emailing people on consent that's stale enough to be legally void.
- **Applying the consent model to data that isn't consent-based.** Don't build a GRANTED/WITHDRAWN toggle for order_fulfillment — that's contract-basis processing; a user can't "withdraw consent" for something they never consented to in the first place. Trying to force every purpose through the consent state machine is over-engineering and confuses the actual legal posture. Use the `requires_consent` flag on `processing_purposes` to short-circuit this in code.
- **No linkage from consent event to the exact notice text.** Storing `notice_version = 3` without an immutable `consent_notice_versions.notice_text` row means that when policy text is edited in place six months later, you lose the ability to show what version 3 actually said.

## Terms used

- **Lawful basis** — the GDPR Article 6 justification for processing personal data; consent is one of six, not the default or only one.
- **Purpose limitation** — the principle that data collected for one stated purpose can't be silently repurposed for another without new justification (fully covered as its own rung earlier in the ladder; here it's the thing consent records must be scoped to).
- **Consent** — freely given, specific, informed, and unambiguous indication of agreement, given by a clear affirmative action; must be as easy to withdraw as to give.
- **Granular consent** — separate consent per purpose, not one blanket checkbox covering multiple unrelated processing activities.
- **Consent ledger / event sourcing for consent** — append-only log of consent state changes, where current state is derived, not stored-and-mutated.
- **Notice versioning** — pinning a consent event to the exact text of the policy/notice shown at capture time, so later edits to that policy don't retroactively reinterpret old consent.
- **Withdrawal** — a user revoking previously granted consent; must trigger downstream suppression, not just a local flag change.
- **Re-consent** — obtaining a fresh GRANTED event, typically triggered by a material policy change or a consent-expiry window.
- **Consent Management Platform (CMP)** — third-party or in-house tooling (e.g., cookie consent banners) that implements this pattern for web/cookie consent specifically; the schema above generalizes the same idea to all purposes, not just cookies.
- **Double opt-in** — a consent-capture pattern (common for email marketing) requiring a second confirming action (e.g., clicking a link in a confirmation email) before GRANTED is recorded, used as stronger proof of "freely given."

## Going deeper

- Cross-reference [[../privacy-compliance-law/_index.md]] for the legal text behind lawful basis, the GDPR Article 6/7 requirements this lesson operationalizes, and jurisdiction-specific variations (CCPA's "opt-out of sale" model is structurally different from GDPR's "opt-in consent" default — worth understanding both if you serve US and EU users from the same schema).
- This lesson's ledger pattern is a specialization of general **event sourcing** — see [[../data-modeling/_index.md]] for the broader technique of "derive current state from an immutable event log" applied outside privacy contexts.
- L07 (Build the Erasure Cascade) reuses the same "propagate a state change to every downstream consumer" problem this lesson raises for withdrawal — compare the suppression fan-out here to the deletion fan-out there.
- L09 (Serve a DSAR End-to-End) will need to read straight out of `consent_events` to answer "what has this user consented to, historically" as part of a data-access request — the ledger you build here is load-bearing for that lesson, not just for internal audit.
- For the architecture that publishes `consent.withdrawn` as an event other services subscribe to (rather than polling), see [[../message-queues/_index.md]] and [[../microservices/_index.md]] for event-driven propagation patterns.
- If you instrument consent-check code paths for observability (e.g., logging every gate check), review [[../opentelemetry/_index.md]] alongside L04 of this guide — consent-check logs are themselves a place PII can leak if you log the purpose result but also accidentally log the full user record.
- IAPP (International Association of Privacy Professionals) publishes practical guidance on consent UX patterns (double opt-in, granularity, withdrawal symmetry) that's a good sanity check against the schema above when you implement the actual capture forms.
