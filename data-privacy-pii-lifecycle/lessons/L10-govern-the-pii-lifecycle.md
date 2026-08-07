# L10 — The Architect: Govern the Whole PII Lifecycle

## Intuition

Think about how a hospital handles infection control. Every doctor and nurse on every ward already practices good hand hygiene at their own station — that's a real, necessary skill, and it's on them. But no hospital relies on forty wards each independently deciding what "good hygiene" means. There's an infection-control program: a classification of what counts as a contamination risk, a mandatory review before any new procedure that introduces one (a new needle protocol doesn't go live because one surgeon thinks it's fine), a live map of which wards have which risk exposure right now, automatic protocols that don't depend on anyone remembering ("this cart is auto-restocked with sterile gloves, no one has to ask"), a dashboard the hospital board actually looks at (infection rate by ward, trending), and a rehearsed outbreak-response plan that doesn't get written for the first time during the outbreak.

L01 through L09 are the hand-hygiene skills: how to recognize PII in a schema, trace it, model consent for it, keep it out of logs, de-identify it, expire it, delete it on request, gate access to it, and serve a subject-rights request end to end. Any single engineer can do all nine well for their own service and still work at a company that has a terrible privacy posture — because nobody owns the aggregate. One team tags SSNs as Restricted and encrypts them; a second team stores the same SSN in a support-ticket transcript with no tag at all, because nobody told them SSNs showed up there. A third team ships a new "recommendation engine" that does exactly the kind of systematic profiling that legally requires an impact assessment *before* launch — and nobody asked, because there was no gate that would have stopped them from shipping without asking.

This is the gap Lesson 2's "Acme Boards" data map exposed without naming it: an analytics warehouse receiving email under an undocumented legal basis, three vendors with no deletion path wired to anything, a marketing flow doing double duty as transactional and promotional under one undifferentiated consent. Every one of those gaps was locally reasonable and organizationally invisible. That's not a training problem — better-trained engineers reproduce the same gaps at the next company, because "notice the gap yourself, on your own initiative, on top of your regular ticket" doesn't scale past about a dozen engineers. It has to become structural: gates that stop you from shipping the gap in the first place, and instruments that show the org anything already shipped.

This lesson is not a new privacy technique. It's the missing management layer that turns nine correct point solutions into one coherent, governed, auditable system — the thing a staff or principal engineer, or a Data Protection Officer partnering with engineering, is accountable for that no single IC on a single team is.

## What's actually happening

An org-wide privacy program has six moving parts. They compose in a specific order, and each one is close to useless without the one before it.

**1. A classification taxonomy that's a registry, not a memory.** L01 taught you to classify a field by hand, well. At org scale, "well, by hand" doesn't survive the two-hundredth engineer or the third acquisition. The taxonomy has to live as queryable metadata — a small number of tiers (reuse L01's 0–3 scale: Public / Internal / Confidential PII / Restricted), attached to actual columns and event schemas via a machine-readable tag, not a spreadsheet someone updates after the fact.

**2. A DPIA / privacy-by-design gate in the feature lifecycle.** A Data Protection Impact Assessment is a structured, *pre-launch* risk assessment — GDPR Article 35 makes it mandatory for processing "likely to result in a high risk," and names concrete triggers (systematic profiling with legal/significant effects, large-scale processing of special-category data, systematic large-scale monitoring). The point isn't the paperwork; it's that it runs **before** the feature ships, not as a postmortem after a regulator asks about it. Privacy-by-design is the design posture that makes most DPIAs boring: defaults are privacy-protective, minimization is the starting assumption, and the assessment usually confirms a feature was built to already pass rather than discovering a redesign is needed at the worst possible time.

**3. A living data map registry — L02's diagram, kept alive.** A DFD drawn once during an audit is accurate on the day it's drawn and wrong within two quarters. The registry generalizes L02's per-field trace into a standing service: every system that stores or receives PII, its purpose, legal basis, retention, and deletion path, kept current because it's *fed by* the same tags from part 1, not maintained as a separate document.

**4. Retention, erasure, and redaction enforced as code — "privacy-as-code."** L04, L06, and L07 each taught you to build one enforced mechanism (log scrubbing, TTL, erasure cascade). The org-wide version is making those mechanisms **structural** — a CI check that blocks a migration adding an unclassified PII-shaped column, a scheduled job that alerts when an erasure request stalls, a redaction proxy every service goes through by default instead of opting into. The difference between "we wrote a retention library" and "retention is enforced" is whether a team can ship a new PII table without touching it.

**5. A metrics dashboard that measures outcomes, not activity.** "We ran 12 DPIAs this quarter" is an activity count. "Privacy debt (unclassified/undocumented fields) is trending from 40 to 12" is an outcome. The dashboard is what lets a VP or auditor answer "are we actually getting safer" without reading nine lessons' worth of individual controls.

**6. Vendor/sub-processor governance wired into engineering, not just legal.** A DPA (Data Processing Agreement) that legal signed and filed is not a deletion path. L02's map found three vendors — SendGrid, HubSpot, Amplitude — holding a copy of `email` with no automated way to remove it on erasure. A signed contract without a wired webhook is exactly the "compliant on paper, not in production" gap this whole lesson exists to close.

These six feed a seventh thing that isn't a step so much as a payoff: **incident response that actually works**, because the classification taxonomy tells you severity, the data map tells you blast radius, and the consent/DSAR ledgers (L03, L09) tell you who to notify — instead of reconstructing all three from scratch during the worst week of the year.

## The workflow

1. **Stand up the classification taxonomy as a registry, not a wiki page.** Define the tiers once (L01's 0–3 scale), publish objective criteria for each, and give teams a machine-readable way to declare a field's tier — a migration annotation, a schema decorator, a tag in the event-tracking config. The registry is populated by these declarations, not by someone manually re-classifying the company's tables once a year.

2. **Define DPIA trigger criteria and template, and wire the trigger into the design-review process** (not a separate, skippable process — the same gate a design doc or ADR already goes through, per this guide's `design-docs-adrs` sibling). A feature proposal that matches a trigger cannot proceed to build without a completed DPIA and a named sign-off.

3. **Convert the data map from a diagram into a registry service**, seeded from L02-style tracing, then kept current by requiring every new integration or data flow to register itself (as part of step 2's design review) rather than waiting for the next audit to discover it.

4. **Build the privacy-as-code enforcement layer**: CI checks that block unclassified PII shipping (workflow detail below), a platform-level redaction proxy/logging library every service inherits by default, a scheduled reconciliation job that diffs the registry against what's actually in production schemas and flags drift.

5. **Instrument the metrics dashboard** off the same registries — privacy debt is a count query against the classification and data-map registries, DSAR SLA is a query against the case-management system from L09, open erasure jobs is a query against L07's cascade orchestrator. If a metric can't be computed from a system of record, it's not a real metric — it's a number someone will forget to update.

6. **Fold vendor governance into the same intake gate as step 2.** No new vendor gets access to Confidential or Restricted data without a signed DPA *and* a wired deletion/export mechanism confirmed working before launch — not "before the next audit." This directly closes the SendGrid/HubSpot/Amplitude gaps from L02.

7. **Write the classification-and-map-driven breach runbook, and rehearse it.** A runbook that assumes you'll be able to look up blast radius and affected users during a live incident is only as good as whether the registries it queries are actually current — which is exactly what steps 1–4 guarantee and an annual policy refresh does not.

8. **Make every step above a standing gate in the new-feature lifecycle, not a one-time retrofit.** The single biggest predictor of whether a privacy program survives eighteen months of headcount growth is whether "does this touch PII, and did it clear the gate" is a required field on the same ticket template every feature already goes through.

9. **Run a governance cadence**: quarterly privacy-debt review with named owners per open item, annual DPIA re-certification for high-risk features whose scope has changed, and a rotating tabletop breach drill that assumes a different system is the point of compromise each time.

## Produce the artifact

**Continuing Acme Boards from L02.** The data map traced `user.email` and surfaced five concrete gaps: an analytics warehouse receiving PII under an undocumented legal basis with undefined retention; Amplitude holding email indefinitely with a deletion API that exists but isn't wired to anything; Datadog Logs containing email in ~12% of sampled lines with no stated purpose; SendGrid running transactional and marketing email off one undifferentiated consent flag; HubSpot's contact record with manual-only deletion. The org-level Privacy Program architecture doc below is the system that would have prevented every one of those from shipping unflagged, and now exists to close them.

**A. Classification taxonomy, as a registry schema (not a doc):**

```sql
-- One row per classified field, populated by migration annotations,
-- not hand-maintained. This IS the taxonomy — queryable, not narrative.
CREATE TABLE pii_classification_registry (
    id              BIGSERIAL PRIMARY KEY,
    system          TEXT NOT NULL,          -- 'primary_db', 'amplitude', 'sendgrid', ...
    table_or_stream TEXT NOT NULL,          -- 'users', 'stg_users', 'contact_list', ...
    field           TEXT NOT NULL,
    tier            SMALLINT NOT NULL CHECK (tier BETWEEN 0 AND 3),  -- L01 scale
    identifier_type TEXT NOT NULL,          -- 'direct' | 'quasi' | 'sensitive_category' | 'none'
    purpose_key     TEXT REFERENCES processing_purposes(purpose_key),  -- from L03
    owner_team      TEXT NOT NULL,
    declared_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    verified_at     TIMESTAMPTZ            -- last time reconciliation job confirmed this is still accurate
);
```

Every field a team ships gets a row here at declaration time (step below); the `verified_at` column is what step 4's reconciliation job updates, and a NULL or stale `verified_at` is itself a privacy-debt signal.

**B. New-feature DPIA gate — trigger criteria and template:**

| Trigger (any one applies → DPIA required) | Acme Boards example that would trip it |
|---|---|
| Systematic, large-scale profiling with legal or similarly significant effect on individuals | A credit-risk-style "account health score" gating feature access |
| Large-scale processing of special-category data (health, biometric, precise geolocation, children's data) | A future "team wellness check-in" feature capturing free-text mood/health notes |
| Systematic monitoring of a publicly accessible area, or of employees/users at scale | Session-replay tooling capturing every keystroke on the signup form |
| Combining or matching datasets from different sources/purposes | Joining the support-ticket text (L01's Restricted free-text field) with the marketing warehouse for "smarter" campaign targeting |
| New use of an existing dataset that wasn't part of its original stated purpose | Reusing `items_purchased` (already flagged Sensitive-by-inference in L01) to train a public-facing recommendation model |

DPIA template (kept short on purpose — a ten-page template doesn't get filled out honestly):

```
1. What's being processed, from whom, and why (plain language, one paragraph).
2. Which classification tiers and purposes does this touch? (pulled from the registry, not re-derived)
3. Necessity/proportionality: does the stated purpose require this much data, this precisely, retained this long?
4. Risk table: risk → likelihood → impact → mitigation → residual risk.
5. Sign-off: engineering owner, privacy/DPO reviewer, and — only if residual risk is Medium+ — a named executive.
6. Registry updates required before launch (new data-map rows, new retention policy, new vendor DPA).
```

Step 5's sign-off matrix is the actual gate: a design doc cannot move to "approved for build" without these three signatures recorded, the same way a security-sensitive design doc requires a security sign-off.

**C. Living data map registry, closing L02's specific gaps:**

| System | L02 finding | Registry-driven fix |
|---|---|---|
| Analytics warehouse (`stg_users`) | Undocumented purpose, undefined retention | DPIA gate (B) now blocks any new warehouse sync without a `purpose_key` row; existing flow retroactively assigned `product_analytics` purpose, 18-month retention set and enforced by (D) below |
| Amplitude | Deletion API exists, unused | (D)'s scheduled erasure orchestrator now calls Amplitude's deletion endpoint as a required step in every erasure job, not an optional one |
| Datadog Logs | Email in ~12% of lines, no stated purpose | Redaction proxy (D) applied at the logging-library level company-wide — email is scrubbed before it leaves the process, closing the gap at the source instead of the sink |
| SendGrid | Transactional + marketing on one flag | Consent model (L03) now requires separate `purpose_key` rows for `transactional_email` (contract basis) and `email_marketing` (consent basis) before any service can call SendGrid; enforced by a lint rule in the email-sending client library |
| HubSpot | Manual-only deletion | New vendor gate (F) required a wired deletion webhook before this integration could remain active past the next quarterly review; the existing exception is logged as accepted risk with an owner and date, not silently carried forever |

**D. Retention/erasure/redaction enforced as code.** A CI check, run on every migration, blocking merge if it detects a PII-shaped new column with no registry declaration:

```yaml
# .github/workflows/pii-lint.yml
- name: Block unclassified PII columns
  run: |
    pii-lint scan-migration "$MIGRATION_FILE" \
      --pattern-list email,ssn,phone,address,dob,ip_address,notes,body \
      --require-registry-entry \
      --fail-on-missing
    # Exits non-zero if a matched column has no corresponding row
    # in pii_classification_registry — the PR cannot merge.
```

A scheduled reconciliation job runs weekly, diffing live schemas against the registry (closes drift the lint check alone can't catch — columns renamed after merge, fields added outside a migration tool, event-schema changes in a vendor SDK), and a separate job monitors L07's erasure-cascade orchestrator for jobs stuck past their SLA:

```sql
-- Feeds the "open erasure jobs" dashboard metric directly.
SELECT user_id, requested_at, current_step, 
       now() - requested_at AS age
FROM erasure_jobs
WHERE status != 'completed'
  AND now() - requested_at > interval '25 days'  -- GDPR's 30-day clock, alert before breach
ORDER BY age DESC;
```

**E. Metrics dashboard:**

| Metric | Definition | Target | Computed from |
|---|---|---|---|
| Privacy debt | Count of PII-shaped fields in production with no registry row, or `verified_at` older than 90 days | Trending toward 0 | Reconciliation job vs. `pii_classification_registry` |
| DSAR SLA compliance | % of subject-rights requests fulfilled within the legal deadline (30d GDPR / 45d CCPA) | ≥ 98% | L09's case-management system |
| Median DSAR turnaround | Wall-clock time from request to fulfillment | < 10 days | Same system |
| Open erasure jobs past SLA | Count of L07 cascade jobs older than 25 days and incomplete | 0 | `erasure_jobs` query above |
| DPIA completion rate | % of features matching a trigger (B) that had a completed DPIA before launch, not after | 100% | Design-review ticket metadata |
| Vendor DPA + deletion-path coverage | % of registered sub-processors with both a signed DPA and a verified working deletion mechanism | 100% for Confidential/Restricted-tier vendors | Vendor registry (F) |

A dashboard with every metric at its target and zero open items is exactly as suspicious here as a compliance mapping with zero gaps was in the sibling data-protection guide's version of this lesson — it usually means the reconciliation jobs aren't actually running, not that the org is perfect.

**F. Vendor/sub-processor governance registry:**

```sql
CREATE TABLE subprocessor_registry (
    vendor              TEXT PRIMARY KEY,      -- 'sendgrid', 'amplitude', 'hubspot', ...
    purpose_key         TEXT NOT NULL REFERENCES processing_purposes(purpose_key),
    max_tier_shared     SMALLINT NOT NULL,      -- highest classification tier this vendor receives
    dpa_signed_date     DATE,
    dpa_expiry_review   DATE NOT NULL,          -- forces periodic re-review, not "signed once, forever"
    deletion_mechanism  TEXT NOT NULL CHECK (deletion_mechanism IN
                            ('automated_api', 'automated_webhook', 'manual_only', 'none')),
    deletion_verified_at TIMESTAMPTZ            -- last time someone actually tested it worked
);
```

`deletion_mechanism = 'manual_only'` or `'none'` on a vendor receiving tier-2+ data is what step (B)'s DPIA gate treats as a launch blocker for *new* integrations, and what the quarterly review (workflow step 9) treats as a remediation item with a deadline for *existing* ones — which is precisely how HubSpot's gap in row C gets closed instead of living forever as a footnote.

**G. Incident response linkage — the payoff of the other six sections:**

1. **Detect** — a breach signal fires (unusual export volume, a leaked credential, a vendor's own breach notice).
2. **Classify the blast radius using the registry, not memory** — query `pii_classification_registry` and the data-map registry (C) for every system touching the compromised credential/system, and their tiers. This is only fast because the registry is current; without it, this step is "guess, then spend three days confirming."
3. **Identify affected individuals from the consent/DSAR ledgers** (L03, L09) — the same append-only event tables that answer "what did this user consent to" answer "which users' Restricted-tier data passed through the compromised system in the exposure window."
4. **Determine notification obligations** from the classification tiers and jurisdictions involved (GDPR's 72-hour clock, applicable US state-law thresholds) — this is a lookup against the compliance posture, not a fresh legal research project mid-incident.
5. **Trigger sub-processor breach clauses** for any vendor in the blast radius per the registry in (F) — most DPAs obligate the vendor to notify you within a fixed window of their own breach; the registry is what tells you which vendors to even ask.
6. **Post-mortem feeds back into the metrics dashboard** — if the blast-radius assessment in step 2 was slow or wrong, that's a privacy-debt or registry-drift finding, not just an incident-response finding, and it goes on the quarterly review agenda (workflow step 9) with an owner.

Sections A–G together are the artifact: the org-level Privacy Program doc a staff engineer or DPO would hand to a new team lead, a board member, or an auditor asking "how do we actually know we're protecting user data" — every section backed by a queryable system, not a claim.

## Pitfalls

**A classification taxonomy that's a wiki page.** If "declare your field's tier" isn't enforced by CI (section D), it's advisory, and advisory classification decays to zero coverage within a couple of quarters — exactly the drift L02's Amplitude/HubSpot findings already show happening at Acme Boards before this program existed.

**DPIA as a rubber stamp after launch.** A DPIA filed the week after a feature ships is a legal liability document, not a risk-mitigation tool — it can only ever recommend "monitor closely," because the redesign window already closed. The gate has to sit before the build ticket is picked up, in the same design-review step as everything else, or engineers will (reasonably) treat it as paperwork that happens to something already decided.

**Registry drift outpacing the reconciliation job.** A data map or classification registry populated once and never diffed against live schemas again is exactly as stale as the diagram-only version L02 warns about, just with a more convincing UI. The reconciliation job (workflow step 4) is not optional infrastructure — it's the only thing that keeps the registry honest.

**Privacy-as-code applied per-team, opt-in.** A redaction library that a team has to remember to import produces the same coverage gaps as a policy nobody reads. The version that actually works is inherited by default at the platform layer (the shared logging client, the shared migration tool) so *not* having the protection requires an explicit, reviewable opt-out — not the other way around.

**Metrics that reward activity instead of outcomes.** "DPIAs completed: 12" tells you a process ran. "Privacy debt: 40 → 12, trending down" tells you the org is actually safer. If a metric can go up while real risk goes up too — completed-DPIA count with no correlation to whether high-risk features actually got redesigned — it's decoration, not governance.

**Vendor DPAs signed by legal with no engineering follow-through.** This is the single most common gap in real vendor governance: a contract exists, a deletion clause exists in the contract text, and no code anywhere calls the vendor's deletion API. Section F's registry exists specifically to make "DPA signed" and "deletion mechanism verified working" two different, both-required checkboxes.

**Over-centralizing the gate into one team that becomes a bottleneck.** If every feature at every team must wait on one central privacy reviewer, the org either slows to a crawl or — more commonly — starts routing around the gate for anything that seems "probably fine." The durable model is centrally *owned policy and registries*, executed through a distributed network of designated reviewers/privacy champions per team who can triage the common case and escalate only the genuinely high-risk DPIAs (matching (B)'s trigger table) to the central function.

**Running the breach runbook for the first time during a real breach.** Exactly like a key-compromise runbook that's never been rehearsed, a breach runbook that assumes the registries in this lesson are current, queryable, and that everyone named in it still has the access it assumes, only gets tested for real the day it matters most. Tabletop it quarterly, rotating which system is assumed compromised.

**Confusing "compliant" with "actually protecting people."** GDPR, CCPA, and HIPAA are floors negotiated years ago by committees, not ceilings. A program built to exactly satisfy a compliance checklist and nothing more will still miss gaps like L04's log-scrubbing failures or L07's incomplete cascades if those gaps happen not to be the specific thing an auditor asked about that year. The compliance mapping (implicit throughout section G) is a report generated from a real program — never the program's design goal.

## Terms used

- **DPIA (Data Protection Impact Assessment)** — a structured, pre-launch risk assessment required under GDPR Article 35 for processing likely to result in high risk; the gate this lesson wires into the feature lifecycle.
- **Privacy by design** — building privacy-protective defaults and minimization into a system from the start, so most DPIAs confirm a safe design rather than catching problems after the fact.
- **Privacy-as-code** — enforcing classification, retention, redaction, and erasure requirements through automated checks (CI gates, runtime libraries, scheduled jobs) instead of relying on policy documents and individual diligence.
- **Privacy debt** — the accumulated count of unclassified fields, undocumented data flows, and unwired deletion paths across the org; the direct, trackable analog of technical debt.
- **DPO (Data Protection Officer)** — the accountable role (mandatory under GDPR for certain organizations) overseeing the privacy program; partners with, but doesn't replace, engineering ownership of individual controls.
- **ROPA (Records of Processing Activities)** — the GDPR Article 30 requirement to maintain a record of what personal data is processed and why; the data-map registry (section C) is what makes a ROPA a live query instead of an annual document exercise.
- **Sub-processor** — a vendor processing personal data on your behalf; governed by a DPA and, per this lesson, a verified deletion mechanism, not just a signed contract.
- **DPA (Data Processing Agreement)** — the contract obligating a vendor to specific data-handling, security, and breach-notification terms; necessary but not sufficient without an engineering-side deletion path.
- **Privacy champion** — a designated reviewer embedded on a product team who triages routine privacy questions and escalates genuinely high-risk cases to the central privacy function, avoiding a single-team bottleneck.
- **Blast radius** — how much data, and how many individuals, a given breach or compromised system actually exposes; computed from the classification and data-map registries rather than estimated during the incident.
- **Tabletop exercise** — a rehearsed, simulated walkthrough of the breach runbook without a real incident, used to find gaps in the registries and the plan before an actual breach does.

## Going deeper

**This lesson closes the loop on the whole guide** — it's the system view L01 through L09 build toward:
- [L01 — Spot the PII in a Real Schema](./L01-spot-the-pii-in-a-schema.md): the per-field classification this lesson turns into an org-wide, machine-readable registry.
- [L02 — Draw the Data Map](./L02-draw-the-data-map.md): the Acme Boards trace and its five gaps, which section C's living registry exists specifically to close and keep closed.
- [L03 — Capture Consent as a First-Class Data Model](./L03-consent-as-a-data-model.md): the consent ledger this lesson's incident-response step (G3) and vendor-purpose separation (C, SendGrid row) both depend on.
- [L04 — Keep PII Out of Your Logs](./L04-keep-pii-out-of-logs.md): the redaction discipline this lesson makes structural — a platform-level default instead of a per-team opt-in (section D).
- [L05 — De-identify: Tokenize, Pseudonymize, Hash](./L05-tokenize-pseudonymize-hash.md): the technique choice this lesson's classification registry (A) should reference per field, so the tier implies the expected de-identification treatment.
- [L06 — Retention Isn't a Policy Doc, It's a TTL](./L06-retention-as-ttl.md): the enforced-expiry mechanism generalized into the org-wide retention rows of this lesson's registry.
- [L07 — Build the Erasure Cascade](./L07-the-erasure-cascade.md): the cascade orchestrator this lesson's scheduled monitoring job (section D) watches for stalled jobs, feeding the metrics dashboard directly.
- [L08 — Gate Access to PII](./L08-gate-access-to-pii.md): the least-privilege access model that should key off this lesson's classification tiers company-wide, not per-service.
- [L09 — Serve a DSAR End-to-End](./L09-serve-a-dsar-end-to-end.md): the case-management system this lesson's DSAR-SLA metric (section E) reads from directly.

**Existing corpus**:
- `../privacy-compliance-law/_index.md` — the legal detail behind DPIA triggers, GDPR Article 30/35, and jurisdiction-specific breach-notification thresholds referenced in section G.
- `../incident-response/_index.md` — the general breach-response discipline this lesson's section G specializes for PII; that guide covers detection/containment mechanics this lesson assumes.
- `../design-docs-adrs/_index.md` — the design-review process the DPIA gate (section B) rides on top of, rather than existing as a separate, skippable process.
- `../authorization/_index.md` and `../web-auth/_index.md` — the access-control mechanics behind L08's least-privilege model, which this lesson's classification tiers should drive at the IAM-policy level.
- `../data-engineering-warehousing/_index.md` — where the "analytics warehouse, undocumented purpose" gap from L02 actually lives, and how ETL ownership models intersect with the data-map registry.
- `../owasp-top-10/_index.md` and `../threat-modeling/_index.md` — the general vulnerability and blast-radius reasoning this lesson applies specifically to PII at an org level.
- `../opentelemetry/_index.md` and `../sentry/_index.md` — where the platform-level redaction proxy (section D) actually has to hook in, since these are exactly the tools that captured email in L02's Datadog/Sentry findings.
- `../systems-thinking/_index.md` — the broader discipline of reasoning about an organization as a graph of flows, incentives, and feedback loops, which this lesson applies specifically to make privacy the default rather than an individual virtue.
