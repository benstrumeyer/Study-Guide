# L09 — Serve a DSAR End-to-End

## Intuition

Every other lesson in this ladder builds a piece of infrastructure: a map of where PII lives, a way to tokenize it, a TTL that expires it, a cascade that deletes it, a gate that restricts who can see it. Those are all things your team builds on its own schedule, tests in a staging environment, and rolls out gradually. A DSAR (Data Subject Access Request) is the day someone outside your team — a customer, a regulator's test case, an ex-employee, sometimes a hostile actor — pulls the fire alarm and all of that infrastructure has to work, together, correctly, under a legal clock, on their timeline, not yours.

Think of the difference between a building's sprinkler system and an actual fire. The sprinkler system (data map, de-identification, retention TTLs, erasure cascade, access gates) is engineering you did in advance. The DSAR is the fire drill that proves whether it actually works end-to-end, live, with a person standing in the parking lot checking their watch. If your erasure cascade only ever ran against synthetic test users, a real DSAR is the first time it runs against a real account with real foreign keys, real vendor copies, and a real 30-day deadline. Most DSAR failures aren't "we don't have an erasure cascade" — they're "we have one, but nobody had ever run it against production data end-to-end before a regulator asked."

The other thing DSARs make unavoidable: your company's data almost never lives only in your company's database. It lives in Stripe, Segment, Intercom, your email marketing platform, your data warehouse, your customer support tool, and a backup snapshot somewhere. A DSAR isn't "query one table" — it's an orchestration problem across every system on your data map, including the ones you don't operate. This lesson is about building that orchestration as a repeatable, auditable process — a runbook — rather than reinventing it under pressure every time a request lands.

## What's actually happening

A DSAR is a data subject exercising a legal right. The major flavors, and what each actually obligates you to do:

| Right | Source (representative) | What it obligates | What it does NOT obligate |
|---|---|---|---|
| **Access** | GDPR Art. 15, CCPA "right to know" | Tell them what personal data you hold, why, where it came from, who you share it with | Does not require a specific file format — a readable report is fine |
| **Portability** | GDPR Art. 20 | Give them *the data they provided*, under consent/contract basis, in a **structured, commonly used, machine-readable format** (JSON/CSV, not a PDF) | Does not apply to data you inferred/derived (risk scores, internal notes) — only what they gave you |
| **Rectification** | GDPR Art. 16 | Correct factually inaccurate data | Not a mechanism to dispute a business decision made using accurate data |
| **Erasure ("right to be forgotten")** | GDPR Art. 17, CCPA "right to delete" | Delete personal data on request, subject to exemptions | Doesn't override legal retention obligations (tax, litigation hold) — those become exceptions, not blockers |

Access and portability are frequently conflated and shouldn't be: access can (and often should) include a human-readable *summary* — "here is the data we hold and why" — while portability must be the *raw, structured records the person actually gave you*, exportable into another service. Handing someone a PDF of prose when they asked to port their data to a competitor fails the requirement even if it's technically "all their data."

Two structural facts drive everything else in this lesson:

**The clock starts on receipt, not on convenience.** GDPR gives you one month from receipt (extendable by two more months for complex requests, with notice to the subject explaining why). CCPA/CPRA gives 45 days (extendable once by another 45, with notice). "Receipt" is a legal term of art some regulators interpret as the moment the request arrives, not the moment you finish verifying identity — which means your internal SLA has to budget verification time *inside* the legal deadline, not as a delay that pauses it. Get your jurisdiction's exact rule confirmed by legal before you assume otherwise.

**Your systems don't end at your database.** Every vendor and sub-processor on your data map (L02) that received this person's PII under a DPA is contractually obligated to help you fulfill this request — but only if you actually ask them, track the ask, and confirm the response. An erasure cascade (L07) that deletes rows in your Postgres instance but leaves a full copy of the same person sitting in your marketing automation platform hasn't fulfilled a deletion request — it's produced the appearance of compliance while leaving the actual PII intact and reachable.

## The workflow

**1. Intake through one channel, with a hard timestamp.**
Every DSAR must be capturable through a defined channel — a privacy@ inbox, an in-app "Download my data" / "Delete my account" flow, a form. Log it as a first-class record the instant it arrives, before verification, before triage. The timestamp on this record is what your SLA clock is measured against; if requests can arrive by unlogged side channels (a reply to a support ticket, a tweet, a phone call to sales), you will miss deadlines you didn't know existed.

**2. Verify identity — proportionate to the sensitivity of what's being requested.**
Match verification strength to the risk of getting it wrong in each direction. Logging in and clicking "download my data" from an already-authenticated session is usually sufficient verification for that account's own data. A request that arrives by email claiming to be someone who can't authenticate (lost account access, requesting deletion of *someone else's* data on their behalf, requesting highly sensitive categories) needs step-up verification — but step-up should never mean "collect a new, more sensitive piece of PII just to prove identity" (e.g., demanding a government ID scan for a low-risk marketing-email opt-out request is itself a proportionality violation, and now you're storing a new sensitive document). Under-verification is an account-takeover vector: an attacker submits a deletion request for a victim's account using only a guessed email address.

**3. Scope the request.**
Confirm what's actually being asked — access, portability, deletion, rectification, or several — and the scope (all data, or a specific system/time range they mentioned). If the request is ambiguous ("delete my info"), ask a clarifying question; the clock doesn't stop for this in most regimes, so ask immediately, not on day 25.

**4. Fan out to every internal system, using the data map as your enumeration source.**
This is the payoff for L02: the data map is the authoritative list of every system that might hold this person's PII. Walk it system by system. For deletion, this is the same dependency-ordered walk as the erasure cascade in L07 — DSAR deletion *is* the erasure cascade, just triggered externally instead of by a TTL. For access/portability, each system needs a "export this subject's data" capability — a scoped query or API, not an engineer hand-writing SQL against production under time pressure (that's how the wrong rows get pulled, or the query times out at 2am on day 29).

**5. Fan out to every vendor and sub-processor.**
Cross-reference the same data map for third parties. Some modern vendors (Stripe, Segment, Intercom, many others) expose DSAR-specific APIs or dashboards built exactly for this. Others require a manual request referencing the DPA clause that obligates them to respond. Either way, track each vendor request as its own sub-task with its own internal sub-deadline — set *shorter* than your external deadline, because you need slack to chase non-responders and still make the real one.

**6. Package the response: assemble, then redact.**
Raw exports from five systems will contain more than the requesting subject's own data — a support ticket thread that mentions another customer's name, a shared document, an internal risk-score field. Before delivery, redact or strip anything that isn't (a) their own data or (b) legally required to be disclosed to them. Apply the de-identification techniques from L05 where content needs to stay (the thread's substance) but another party's identifiers don't.

**7. Route through a review gate before anything leaves the building.**
A human — usually the DPO or a designated privacy lead — signs off before release, especially where legal-hold exceptions apply to a deletion request, or where redaction judgment calls were made. This gate is cheap insurance against the two most expensive failure modes: sending someone else's data to the wrong person, or deleting something you were legally obligated to retain.

**8. Deliver or execute, and collect proof.**
For access/portability: deliver via a secure, time-limited channel (expiring signed download link, not an email attachment). For deletion: trigger the cascade, and — critically — wait for and record confirmation from every internal system *and* every vendor before considering the request done. "We sent the vendor a deletion request" is not the same fact as "the vendor confirmed deletion," and only the second one closes the loop.

**9. Close the request and retain the evidence, not the payload.**
Log completion time, what was sent/deleted, and every confirmation received. Then apply retention policy (L06) to the request record itself — the DSAR record is now its own piece of PII-adjacent data ("this person exercised their erasure right on this date") and needs its own TTL, typically driven by how long you need to prove compliance, not forever.

**10. Run an escalation path against the clock, not just at the deadline.**
Automated reminders at fixed offsets from the deadline (e.g., T-10 days, T-3 days) that page a human, not just the assignee, if a request is still open. A DSAR that quietly blows its SLA because the one engineer who owned it went on vacation is a governance failure, not a technical one — the runbook exists specifically so no single person is a single point of failure for a legal deadline.

## Produce the artifact

### The request record (source of truth for the SLA clock)

```sql
CREATE TABLE dsar_requests (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_identifier  TEXT NOT NULL,          -- email or account id as submitted, pre-verification
    verified_user_id    UUID REFERENCES users(id),  -- filled in once identity is confirmed
    request_types       TEXT[] NOT NULL,        -- subset of {'access','portability','rectification','erasure'}
    channel             TEXT NOT NULL,          -- 'privacy_inbox' | 'in_app_form' | 'support_escalation'
    received_at         TIMESTAMPTZ NOT NULL,   -- SLA clock starts here — do not backdate, do not wait for verification
    verification_status TEXT NOT NULL DEFAULT 'pending'
                            CHECK (verification_status IN ('pending','verified','failed','step_up_required')),
    verified_at         TIMESTAMPTZ,
    sla_deadline         TIMESTAMPTZ NOT NULL,   -- received_at + jurisdiction window, computed at intake
    extension_notified_at TIMESTAMPTZ,           -- set if a one-time extension was invoked, per regime rules
    status               TEXT NOT NULL DEFAULT 'intake'
                            CHECK (status IN ('intake','verifying','scoping','gathering',
                                               'vendor_pending','review','delivered_or_deleted','closed')),
    scope_notes          TEXT,                   -- clarifications captured in step 3
    assigned_to          TEXT NOT NULL,
    closed_at            TIMESTAMPTZ,
    evidence_bundle_ref   TEXT                    -- pointer to the retained proof-of-completion, not the payload itself
);

-- One row per system/vendor this request had to touch — the actual fan-out tracker.
CREATE TABLE dsar_targets (
    id                  BIGSERIAL PRIMARY KEY,
    request_id          UUID NOT NULL REFERENCES dsar_requests(id),
    target_name         TEXT NOT NULL,          -- 'primary_db', 'support_tool', 'stripe', 'segment', ...
    target_kind         TEXT NOT NULL CHECK (target_kind IN ('internal_system','vendor')),
    action_required      TEXT NOT NULL,          -- 'export' | 'delete' | 'both'
    requested_at         TIMESTAMPTZ,
    sub_deadline          TIMESTAMPTZ,             -- internal buffer deadline, earlier than sla_deadline
    completed_at          TIMESTAMPTZ,
    confirmation_ref      TEXT,                    -- ticket #, email thread, API response id — the proof
    exception_applied     TEXT,                    -- e.g. 'retained_for_tax_law_7yr' — null if none
    status                TEXT NOT NULL DEFAULT 'pending'
                            CHECK (status IN ('pending','requested','confirmed','exception_applied','failed_escalated'))
);
```

The two-table split matters: `dsar_requests` is the legal clock and overall state; `dsar_targets` is the actual fan-out checklist. A request isn't `delivered_or_deleted` until every row in `dsar_targets` is `confirmed` or `exception_applied` — there is no path from "gathering" to "closed" that skips an unresolved target row.

### The runbook checklist

```
DSAR RUNBOOK — request {{id}}  |  type: {{request_types}}  |  deadline: {{sla_deadline}}

[ ] INTAKE
    [ ] Logged in dsar_requests with received_at = arrival time (not today, not verification time)
    [ ] sla_deadline computed from jurisdiction rule (GDPR 30d / CCPA 45d — confirm which applies)
    [ ] Assigned to a named owner + backup

[ ] VERIFY IDENTITY
    [ ] Verification method matches sensitivity of request (see intuition/workflow step 2)
    [ ] verified_user_id populated OR request marked failed/step_up_required with reason

[ ] SCOPE
    [ ] Request type(s) confirmed unambiguous — if not, clarification sent same day
    [ ] Any explicit exclusions/time ranges noted in scope_notes

[ ] GATHER — INTERNAL (one dsar_targets row per system from the data map)
    [ ] Every system on the data map with this subject's PII has a target row
    [ ] Export/delete executed per system; confirmation_ref captured
    [ ] Legal-hold / retention exceptions flagged with exception_applied, not silently skipped

[ ] GATHER — VENDOR
    [ ] Every vendor/sub-processor on the data map with this subject's PII has a target row
    [ ] Request sent via vendor's DSAR API or DPA-referenced email template
    [ ] sub_deadline set earlier than sla_deadline to leave chase time
    [ ] Non-responding vendors escalated by sub_deadline, not by sla_deadline

[ ] PACKAGE / REDACT
    [ ] Third-party PII incidentally present in exports (other users, shared threads) redacted
    [ ] Portability output is structured/machine-readable (JSON/CSV), not prose, if portability requested
    [ ] Access output distinguishes "data we hold" from "why we hold it / who we share it with"

[ ] REVIEW GATE
    [ ] DPO/privacy lead sign-off recorded before delivery or deletion execution

[ ] DELIVER OR DELETE
    [ ] Delivery via expiring secure link (access/portability) OR
    [ ] Deletion cascade executed and confirmed across ALL target rows (erasure)

[ ] CLOSE
    [ ] closed_at set, evidence_bundle_ref stored (proof, not payload)
    [ ] Requester notified of completion (and of any exceptions applied, with reason)
    [ ] Retention TTL applied to this request record itself
```

### SLA clock states

```
received ──▶ verifying ──▶ scoping ──▶ gathering ──▶ vendor_pending ──▶ review ──▶ delivered/deleted ──▶ closed
   │                                        │                │
   │                                        │                └── escalate at sub_deadline if any target unconfirmed
   │                                        └── escalate at T-10d if internal gather still open
   │
   └── if scope is genuinely complex: ONE extension notice sent to subject before original
       deadline, with new deadline — this must happen before the clock runs out, not after
```

### Vendor request tracking (the piece teams most often skip)

| Vendor | Holds | Action | Method | Sub-deadline | Status |
|---|---|---|---|---|---|
| Stripe | payment/billing PII | export + delete (subject to financial retention) | native DSAR API | day 12 | confirmed |
| Segment | event/analytics PII | delete | native suppression API | day 12 | confirmed |
| Intercom | support conversation PII | export + delete | manual, DPA §4.2 template | day 15 | escalated (no response) |
| Email ESP | marketing profile | delete | native unsubscribe + delete API | day 10 | confirmed |
| Backup snapshots | full account copy | exception — deletion applied on next rotation, not immediately | internal policy | n/a | exception_applied |

That last row matters: point-in-time backups are a legitimate, common exception to *immediate* erasure — the standard defensible position is "removed from live systems now; purged from backups on the normal rotation schedule, and not restored without re-applying the deletion." Document this as policy in advance so it isn't invented ad hoc mid-request.

## Pitfalls

- **Starting the clock at verification instead of receipt.** In most GDPR guidance the month starts when the request arrives, verification included. Teams that pause the clock while chasing ID proof routinely miscalculate their real deadline and find out on day 31.
- **Under-verifying and enabling account takeover via DSAR.** An attacker who knows a victim's email submits a deletion or "send me their data" request; without adequate verification, you either wipe someone's account out from under them or mail their personal data to an impersonator. This is a threat-modeling problem (see Going deeper) hiding inside a compliance process.
- **Over-verifying and creating new PII collection.** Demanding a government ID scan as the default verification step for a low-stakes request is itself disproportionate collection — and now you're storing a scan of someone's driver's license that didn't need to exist.
- **"Completed" internally but the vendor copy still exists.** The most common way erasure requests silently fail: engineering confirms the internal database is clean, marks the request done, and nobody checks whether the marketing platform, the support tool, or the data warehouse still has a live, re-identifiable copy. A DSAR is not done until every `dsar_targets` row is confirmed, not just the ones you operate directly.
- **Dumping raw exports without redacting bystander PII.** A support ticket thread quoting another customer's email address, a shared document with a colleague's name — these ride along in a naive export and turn a compliant response into a new, separate privacy breach affecting a *different* person.
- **Conflating access with portability.** Handing over a human-readable PDF summary satisfies access but fails a genuine portability request, which requires structured, machine-readable, "their data as provided" output. Handing over raw structured dumps for a simple access request can also over-disclose internal fields (risk scores, moderation notes) that access doesn't actually require you to share verbatim.
- **Ignoring legitimate retention exceptions — or hiding behind fake ones.** Tax records, active litigation holds, and fraud-investigation data are real, narrow exceptions to erasure — but "exception_applied" needs a specific legal reason attached and reviewed, not a reflexive excuse to avoid doing the deletion work.
- **No dedup across a person's multiple identifiers.** Someone who changed emails, merged two accounts, or has both a free and paid account may exist under more than one identifier across your systems. A DSAR scoped only to the identifier they submitted with can miss data tied to their old identifier entirely.
- **Manual vendor emails with no tracking, no sub-deadline.** "We emailed the vendor" is not a completed state. Without an internal sub-deadline earlier than the real one, non-responsive vendors are discovered on day 28, too late to escalate meaningfully.
- **DSAR records themselves living forever.** The record of "this person exercised their rights" is its own piece of sensitive metadata and needs a retention TTL like everything else (L06) — keeping it exactly as long as needed to prove compliance, not indefinitely by default.
- **No path to push back on abusive requests.** GDPR/CCPA both allow refusing or charging a reasonable fee for requests that are "manifestly unfounded or excessive" (e.g., the same person submitting the same request weekly). This is a narrow exception requiring documented justification, not a general excuse — but a runbook with zero mechanism to invoke it either burns out the team on bad-faith requests or, worse, tempts someone to invoke it inappropriately on a legitimate one.

## Terms used

- **DSAR (Data Subject Access Request)** — a request from an individual to exercise their rights over data held about them; despite the name, covers access, portability, rectification, and erasure requests.
- **Right of access** — the right to know what personal data is held and why (GDPR Art. 15).
- **Right to data portability** — the right to receive data provided under consent/contract, in structured, machine-readable form (GDPR Art. 20); narrower in scope than access.
- **Right to erasure / right to be forgotten** — the right to have personal data deleted, subject to exemptions (GDPR Art. 17).
- **Identity verification / step-up verification** — confirming the requester is who they claim to be, at a strength proportionate to request sensitivity; step-up means requiring stronger proof than default login for higher-risk requests.
- **Sub-processor** — a vendor your vendor uses, or any third party processing PII on your behalf under a DPA; must be enumerated on the data map, not just your direct vendors.
- **DPA (Data Processing Agreement)** — the contract obligating a vendor to assist with DSARs, apply your retention/deletion instructions, and disclose sub-processors.
- **SLA clock / deadline** — the legally mandated response window (commonly 30 days GDPR, 45 days CCPA), starting at receipt, with a defined (often one-time) extension mechanism.
- **Legal hold** — a retention exception that overrides normal deletion because data is subject to active litigation or investigation.
- **Manifestly unfounded or excessive request** — the narrow, documented exception allowing refusal or a reasonable fee for abusive/repetitive requests.
- **Evidence bundle / chain of custody** — the retained proof that a request was fulfilled (confirmations, timestamps), distinct from the actual PII payload, which should not be retained longer than necessary.

## Going deeper

- L02 (Draw the Data Map) is the enumeration source for step 4 and step 5 — you cannot fan out to "every system and vendor" if the map doesn't exist or is stale; a DSAR is the sharpest possible test of whether that map is actually current.
- L05 (Tokenize, Pseudonymize, Hash) supplies the redaction technique used in the "package" step when bystander PII needs to be stripped from an export while preserving the surrounding content.
- L06 (Retention as TTL) supplies the legitimate exceptions to erasure (tax/legal retention) that show up as `exception_applied` rows, and governs the DSAR request record's own lifespan.
- L07 (Build the Erasure Cascade) *is* the deletion engine this lesson triggers — DSAR erasure and TTL-driven erasure should call the same underlying cascade rather than maintaining two separate deletion code paths that can drift apart.
- L08 (Gate Access to PII) governs who is allowed to run this runbook at all, and produces the audit log proving only authorized staff touched the subject's data during fulfillment — itself sometimes part of what an access request can ask to see ("who has accessed my data").
- L03 (Consent as a Data Model) is a direct read dependency for access requests — "what have I consented to, and when" is commonly part of what's owed under a full access response.
- Cross-reference [[../privacy-compliance-law/_index.md]] for the exact statutory deadlines, extension rules, and jurisdiction-specific quirks (CCPA's opt-out-of-sale model versus GDPR's erasure model are not the same right wearing different names).
- Cross-reference [[../threat-modeling/_index.md]] for modeling the DSAR intake channel itself as an attack surface — identity-verification bypass is a real, documented abuse pattern against exactly this workflow.
- Cross-reference [[../incident-response/_index.md]] for how to handle a DSAR fulfillment failure that itself becomes a breach (e.g., another user's data sent to the wrong requester) — that stops being a compliance-process problem and becomes an incident the moment it happens.
- Cross-reference [[../background-jobs/_index.md]] for orchestrating the internal fan-out (step 4) as a durable, retryable job graph instead of a manual checklist an engineer runs by hand under deadline pressure.
- Cross-reference [[../api-design/_index.md]] when building or consuming vendor DSAR APIs (Stripe, Segment, and similar expose native endpoints) versus falling back to manual DPA-referenced email requests.
- L10 (Govern the PII Lifecycle) is where this runbook itself becomes a governed, audited process — owned by a named role, tested on a cadence, and fed into breach-response and DPIA processes rather than living as tribal knowledge in one engineer's head.
