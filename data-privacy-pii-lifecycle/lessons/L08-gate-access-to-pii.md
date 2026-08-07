# L08 — Gate Access to PII

## Intuition

Every lesson before this one has been about making less PII exist, for less time, and in fewer places: classify it (L01), map it (L02), only collect what you need under a real lawful basis (consent, L03), keep it out of logs (L04), de-identify it where you can (L05), expire it (L06), delete it on request (L07). This lesson is about a different failure mode entirely — the PII that you have *every right* to keep, sitting in a database that fifty engineers, fifteen support agents, six internal tools, and three vendor integrations can all read in full.

Most real-world PII incidents aren't sophisticated attacks on encryption. They're a support agent looking up an ex's account "just to check," a data scientist running an ad-hoc query against the production users table because the analytics warehouse didn't have the field they needed, a marketing tool given a full database export "temporarily" that never got revoked, or a compromised service-account API key that had read access to every column because nobody ever scoped it down. In every case, the data was properly classified, properly consented, properly retained — and still leaked, because *access* was the unguarded door.

Two things have to be true simultaneously for PII access to be trustworthy:

1. **Least privilege, at field granularity.** Not "can this role see the users table" but "can this role see this user's `ssn`, this user's `email`, this user's `precise_location`" — because a support agent who legitimately needs a customer's email to answer a ticket almost never needs their SSN, and bundling both behind one "can read user records" grant means the SSN is one careless dashboard away from being on everyone's screen.
2. **Provable after the fact.** Even a perfectly scoped grant is worthless for incident response if you can't answer "who looked at this person's data, when, and why" six months later. Write auditing (who changed this record) is common. *Read* auditing — who merely *looked* — is the part teams skip, because reads don't mutate anything and feel free. For PII, the read is the security-relevant event.

Gating access is where the classification work from L01-L07 finally becomes an enforced boundary instead of a taxonomy on a wiki page.

## What's actually happening

Access control has two independent axes that get conflated constantly:

- **Authentication** — proving who or what is asking (a person, a service account, a batch job). This lesson assumes you already have this solved; see [[../web-auth/_index.md]].
- **Authorization** — deciding what that verified identity is allowed to *do*, and at what granularity. This is the axis this lesson is about, specialized to PII fields rather than generic resources.

Most systems implement authorization at the level of a table, an endpoint, or a whole resource: "the `support` role can read the `users` table." That's coarse-grained access control, and it's the wrong granularity for PII, because a `users` table typically mixes fields of wildly different sensitivity — a display name next to a government ID next to a home address. **Field-level authorization** treats each PII field (or, more practically, each *sensitivity tier* of fields, reusing the tiers from L01: direct identifiers, quasi-identifiers, sensitive/special categories) as its own grantable resource. A role's access to `users.email` and its access to `users.ssn` are two separate decisions, not one.

There's a second layer under "can read": **purpose binding**. RBAC (role-based access control) answers "does this role have this permission." ABAC (attribute-based access control) and purpose-based access control go further and ask "does this specific access, right now, serve a legitimate purpose" — a billing agent reading a card's last four digits while resolving *this customer's* open ticket is a different risk profile than the same agent querying ten thousand random customers' card digits with no ticket attached. Binding access to a stated purpose (a ticket ID, a case ID, a DSAR reference) is what turns "the role is allowed to see this" into "this specific access was justified," and it's the field that makes an audit log actually useful during an investigation rather than just a wall of grants that were technically permitted.

The third piece is **the actor isn't only a human**. Service accounts, cron jobs, ETL pipelines, and third-party integrations read PII too, usually at higher volume and with less scrutiny than any single human — a compromised or over-scoped service credential is one of the most common real-world PII exfiltration paths precisely because "it's just a service" makes people skip the same access discipline they'd apply to a person. The access matrix and the audit log both need a row for every actor type, not just employees.

Finally: **auditing what already has to be enforced is nearly free; auditing after the fact when nothing was enforced is a forensic nightmare.** The workflow below builds the matrix and the enforcement point first, and gets the audit event as a side effect of the same check — not as a separate logging pass bolted on later.

## The workflow

**1. Start from the field classification you already have.**
L01's output (which fields are direct identifiers, quasi-identifiers, sensitive/special-category) is the input here. Don't re-invent sensitivity tiers per feature team — one classification, reused for minimization, retention, *and* access.

**2. Enumerate every actor type that touches PII, not just human roles.**
Support tiers, billing ops, fraud/trust-and-safety, data engineering, marketing ops, admins — and also service accounts (email delivery provider, analytics pipeline, backup job) and batch/cron processes. Each gets a row in the matrix. Vendors and sub-processors get covered in depth in L11-style third-party governance, but their service accounts still need a row here.

**3. Build the access-control matrix: roles × fields → policy.**
For each (actor type, field) pair, decide one of three policies: `allow` (full value), `masked` (partial/redacted value — last 4 of a card, city/state instead of street address), or `deny`. Default every new field to `deny` until someone explicitly grants it — default-allow is how matrices rot into "everyone can see everything."

**4. Pick the enforcement layer(s).** Options, not mutually exclusive:
   - **Database-level** — column/row-level security, or masked views with `GRANT`/`REVOKE` per role. Strongest guarantee (nothing bypasses it by hitting the DB directly) but coarser and harder to make purpose-aware.
   - **Application/service layer** — a field accessor function or middleware every read path funnels through. Best place to attach purpose binding and emit audit events; weakest if some other code path queries the DB directly and skips it.
   - **API/gateway layer** — response filtering/masking at the edge. Good defense-in-depth, bad as the *only* layer since anything server-side that reads the raw value before the gateway has already touched unmasked PII.

   In practice: enforce at the application layer (where purpose and audit live) and back it with database-level grants as a second, independent layer so a bug in the app-layer check isn't the only thing standing between a role and raw SSNs.

**5. Implement masking functions per field type**, not a single generic `***`. A masked phone number keeps the last 4 digits; a masked address keeps only city/state; a masked SSN keeps the last 4. Masking should be *useful* (agent can still confirm "yes, that's the account") while not exposing the full value.

**6. Wire every PII read and export through the same accessor, and emit an audit event on every call — allowed or denied.**
Denied attempts are often more interesting than allowed ones (someone probing what they can reach). Bulk exports (CSV downloads, API list endpoints, warehouse syncs) are a distinct `access_method` from a single-record UI lookup, and deserve tighter default policy — see the pitfalls below.

**7. Ship the audit log to a store the application itself cannot mutate or delete from.**
If the same database and the same service credentials that write business data can also `DELETE FROM pii_access_events`, the audit log can't survive the exact compromise scenario it exists to detect. Append-only table with revoked `DELETE`/`UPDATE` grants for the app role, or a separate log store entirely.

**8. Build a small number of standing anomaly queries against the audit log** — bulk access spikes, off-hours access, access with no purpose/ticket attached, denied-then-retried patterns — and alert on them. See [[../incident-response/_index.md]] for how these feed a real detection pipeline rather than sitting unread.

**9. Define break-glass access as its own explicit, time-boxed, extra-logged workflow**, not as "give this person the admin role because it's faster." Emergency access to sensitive-tier fields should require a stated reason, auto-expire, and generate a louder audit signal than routine access.

**10. Recertify the matrix on a schedule.** Access reviews (quarterly is a common cadence) catch the incident-driven grant from eight months ago that nobody ever revoked. A matrix that's accurate on the day it's written and never checked again is a compliance document, not a control.

## Produce the artifact

### Access-control matrix (roles × PII fields)

| Field | Tier (from L01) | support_l1 | support_l2 | billing_ops | fraud_analyst | data_engineer | marketing_ops | admin |
|---|---|---|---|---|---|---|---|---|
| full_name | direct identifier | allow | allow | allow | allow | deny¹ | allow | allow |
| email | direct identifier | allow | allow | allow | allow | deny¹ | allow | allow |
| phone | direct identifier | masked | allow | allow | allow | deny | masked | allow |
| home_address | direct identifier | masked (city/state) | allow | allow | allow | deny | deny | allow |
| date_of_birth | quasi-identifier | deny | allow | deny | allow | deny | deny | allow |
| ip_address | quasi-identifier | deny | masked | deny | allow | deny (hashed only)¹ | deny | allow |
| ssn | sensitive | deny | masked (last 4) | masked (last 4) | allow | deny | deny | break-glass only |
| payment_card_last4 | sensitive | allow | allow | allow | allow | deny | deny | allow |
| health_notes | sensitive (special category) | deny | deny | deny | deny | deny | deny | break-glass only |

¹ `data_engineer` reads a tokenized/pseudonymized copy from the warehouse (see L05), never the production table directly — this row is a pointer to that boundary, not a grant against raw data.

This table is the artifact legal and security sign off on. It should live somewhere versioned (a repo, not a wiki page that drifts from reality), and every enforcement layer below should be generated from it or reviewed against it — not hand-maintained twice.

### Enforcement: database-level masked views

```sql
-- Support L1 gets a view, never direct table access. Columns that are
-- fully denied simply don't appear; masked columns are computed here.
CREATE VIEW users_support_l1 AS
SELECT
    id,
    full_name,
    email,
    CASE WHEN length(phone) > 4
         THEN '***-***-' || right(phone, 4)
         ELSE phone END                       AS phone,
    split_part(home_address, ',', -2) || ',' ||
        split_part(home_address, ',', -1)     AS home_address_city_state
    -- ssn, date_of_birth, health_notes: intentionally omitted
FROM users;

REVOKE ALL ON users FROM support_l1_role;
GRANT SELECT ON users_support_l1 TO support_l1_role;
```

### Enforcement: application-layer field accessor (TypeScript)

```ts
type Role = 'support_l1' | 'support_l2' | 'billing_ops' | 'fraud_analyst' | 'data_engineer' | 'admin';
type Policy = 'allow' | 'masked' | 'deny';

const ACCESS_MATRIX: Record<Role, Record<string, Policy>> = {
  support_l1:    { email: 'allow', phone: 'masked', ssn: 'deny',   dob: 'deny',  address: 'masked' },
  support_l2:    { email: 'allow', phone: 'allow',  ssn: 'masked', dob: 'allow', address: 'allow'  },
  billing_ops:   { email: 'allow', phone: 'allow',  ssn: 'masked', dob: 'deny',  address: 'allow'  },
  fraud_analyst: { email: 'allow', phone: 'allow',  ssn: 'allow',  dob: 'allow', address: 'allow'  },
  data_engineer: { email: 'deny',  phone: 'deny',   ssn: 'deny',   dob: 'deny',  address: 'deny'   },
  admin:         { email: 'allow', phone: 'allow',  ssn: 'allow',  dob: 'allow', address: 'allow'  },
};

function mask(field: string, value: string): string {
  if (field === 'ssn')   return `***-**-${value.slice(-4)}`;
  if (field === 'phone') return value.replace(/\d(?=\d{4})/g, '*');
  if (field === 'address') return value.split(',').slice(-2).join(',').trim();
  return '[masked]';
}

// Every PII read in the codebase funnels through this — no controller,
// job, or report queries `users` directly for a PII field.
export async function readPiiField(
  actor: { id: string; type: 'human' | 'service' | 'batch_job'; role: Role; ip?: string },
  subjectUserId: string,
  field: string,
  purpose: string,      // e.g. 'ticket:48213', 'dsar:7791', 'fraud_review:case-991'
  requestId: string,
): Promise<string | null> {
  const policy = ACCESS_MATRIX[actor.role]?.[field] ?? 'deny';
  const raw = policy === 'deny' ? null : await db.getUserField(subjectUserId, field);
  const returned = policy === 'masked' && raw ? mask(field, raw) : policy === 'allow' ? raw : null;

  await auditLog.emit({
    event_type: 'pii.read',
    actor_id: actor.id,
    actor_type: actor.type,
    actor_role: actor.role,
    subject_user_id: subjectUserId,
    field,                                   // field NAME only — never the value
    policy_applied: policy,
    purpose,
    access_method: 'api',
    request_id: requestId,
    source_ip: actor.ip ?? null,
    occurred_at: new Date().toISOString(),
    result: policy === 'deny' ? 'denied' : 'allowed',
  });

  if (policy === 'deny') throw new ForbiddenError(`role ${actor.role} cannot read field '${field}'`);
  return returned;
}
```

Note what's *not* logged: the field's actual value. The audit log records that `ssn` was read, masked, for purpose `ticket:48213` — never the SSN itself. Putting the value in the audit log just creates a second, less-protected copy of the PII you're trying to gate (see L04's warning about PII leaking into logs — the audit log is not exempt from that discipline).

### Audit log schema

```sql
CREATE TABLE pii_access_events (
    id               BIGSERIAL PRIMARY KEY,
    event_type       TEXT NOT NULL CHECK (event_type IN ('pii.read', 'pii.export', 'pii.bulk_read')),
    actor_id         TEXT NOT NULL,
    actor_type       TEXT NOT NULL CHECK (actor_type IN ('human', 'service', 'batch_job')),
    actor_role       TEXT NOT NULL,
    subject_user_id  UUID NOT NULL,
    fields_accessed  TEXT[] NOT NULL,          -- field NAMES, never values
    policy_applied   TEXT NOT NULL CHECK (policy_applied IN ('allow', 'masked', 'deny')),
    purpose          TEXT NOT NULL,             -- ticket/case/DSAR reference; 'unspecified' is a smell, not an error
    access_method    TEXT NOT NULL CHECK (access_method IN
                        ('ui', 'api', 'export', 'batch_job', 'break_glass')),
    request_id       TEXT,
    source_ip        INET,
    occurred_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    result           TEXT NOT NULL CHECK (result IN ('allowed', 'denied'))
);

-- Append-only in practice: the application role gets INSERT + SELECT only.
REVOKE UPDATE, DELETE ON pii_access_events FROM app_role;
```

### Break-glass grants (time-boxed emergency access)

```sql
CREATE TABLE break_glass_grants (
    id               BIGSERIAL PRIMARY KEY,
    actor_id         TEXT NOT NULL,
    subject_user_id  UUID NOT NULL,
    fields_granted   TEXT[] NOT NULL,
    justification    TEXT NOT NULL,
    approved_by      TEXT,                      -- NULL only for self-service emergency grants,
                                                  -- which must fire an immediate alert to security
    granted_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at       TIMESTAMPTZ NOT NULL        -- e.g. granted_at + interval '1 hour'
);
```

### Anomaly detection over the audit log

```sql
-- Actors reading an unusually wide set of subjects in 24h — a common
-- signature of bulk exfiltration via an otherwise-legitimate role.
SELECT actor_id, actor_role, count(DISTINCT subject_user_id) AS subjects_touched
FROM pii_access_events
WHERE occurred_at > now() - interval '24 hours'
  AND event_type IN ('pii.read', 'pii.export')
  AND result = 'allowed'
GROUP BY actor_id, actor_role
HAVING count(DISTINCT subject_user_id) > 200
ORDER BY subjects_touched DESC;

-- Access with no purpose attached — the field exists to force this to be rare.
SELECT actor_id, count(*) FROM pii_access_events
WHERE purpose = 'unspecified' AND occurred_at > now() - interval '7 days'
GROUP BY actor_id ORDER BY count(*) DESC;
```

## Pitfalls

- **Table-level grants instead of field-level.** "The support role can read `users`" leaks the SSN column to the same role that only ever needed the email. Coarse grants are the single most common gap between "we have access control" and "we have access control that matters."
- **Reads go unaudited because they don't mutate state.** Teams instrument every `UPDATE`/`DELETE` for compliance and skip `SELECT` entirely because it "doesn't change anything" — but for PII, the read *is* the event that matters. A breach investigation with write logs and no read logs can tell you what changed, never who looked.
- **The audit log records the value, not just the field name.** Logging `{field: 'ssn', value: '078-05-1120'}` duplicates the exact PII you're trying to protect into a second store, often with weaker access controls than the primary one. Log what was accessed and under what policy, never the payload — this is L04's discipline applied to the audit trail itself.
- **Break-glass becomes the default path.** Emergency override access that never gets revoked, or that gets used routinely because the normal grant process is slower, defeats the entire matrix. If break-glass logs show regular use by the same actor, that's a signal the matrix is wrong, not that break-glass is working.
- **Masking implemented only in the UI.** The frontend shows `***-**-1120`, but the API response underneath contains the full SSN in the JSON payload, retrievable by anyone inspecting network traffic or calling the API directly. Masking has to happen at the layer that produces the response, not the layer that renders it.
- **Service accounts exempted from the matrix "because they're not people."** A batch job or third-party integration with blanket table access is a bigger blast radius than any single human grant, precisely because it runs unattended and its credentials are the ones most likely to end up in a leaked config or compromised CI pipeline. Give every service account its own row.
- **Bulk export treated the same as a single-record lookup.** One support agent viewing one customer's masked phone number is a very different risk than the same role exporting a 50,000-row CSV. `access_method` should distinguish these, and export/bulk paths should default to tighter policy and louder alerting, not inherit the single-record grant automatically.
- **The matrix lives in a doc, not in enforced code/config.** A spreadsheet that says "data engineers should not see raw SSNs" changes nothing if the data warehouse ingestion job still selects `*` from the production table. The matrix has to generate or be checked against the actual grants — otherwise it's aspirational, not a control.
- **Purpose field defaults to something meaningless.** If `purpose` can be freely set to `'general'` or left blank, purpose binding provides no actual signal — it becomes a required field that's trivially satisfied without discipline. Tie it to something checkable (an open ticket ID, an active case) where feasible.
- **Access reviews never happen.** Grants added for a one-off investigation, an onboarding shortcut, or a now-departed contractor accumulate silently. Without a recurring recertification, the matrix that was correct on day one is wrong by month six and nobody notices until an audit or a breach.

## Terms used

- **Least privilege** — granting the minimum access needed to perform a function, no more; the organizing principle behind everything in this lesson.
- **Field-level authorization** — authorization decisions scoped to individual data fields (or sensitivity tiers of fields) rather than whole tables or resources.
- **RBAC (role-based access control)** — access decided by the actor's assigned role.
- **ABAC (attribute-based access control)** — access decided by attributes of the request (actor, resource, purpose, context), finer-grained than role alone.
- **Purpose binding** — requiring a stated, checkable reason (ticket, case, DSAR) attached to a PII access, so the access can be judged justified or not after the fact.
- **Masking / redaction** — returning a partial or transformed value (last 4 digits, city instead of street address) instead of the full field, preserving just enough utility for the task.
- **Break-glass access** — explicit, time-boxed emergency access to normally-restricted data, designed to be rare, logged loudly, and auto-expiring.
- **Audit log / access log** — an append-only record of who accessed what, when, and under what justification; distinct from an authentication (login) log.
- **Access review / recertification** — a recurring process of re-validating that existing grants are still needed and correctly scoped.
- **Segregation of duties** — structuring access so no single role/actor has both the ability to perform a sensitive action and to approve or hide evidence of it (e.g., the actor with SSN read access shouldn't also be the one who can delete audit log rows).
- **Just-in-time (JIT) access** — granting elevated access only for the duration it's needed, then automatically revoking it, as opposed to standing permanent grants.

## Going deeper

- [[../authorization/_index.md]] for the general RBAC/ABAC theory this lesson specializes to PII fields specifically.
- [[../web-auth/_index.md]] for the authentication layer this lesson assumes is already solved — knowing *who* is asking is a prerequisite to deciding *what* they can read.
- [[../owasp-top-10/_index.md]] — broken access control is consistently the top-ranked real-world web risk category; this lesson is largely that risk applied to one especially consequential data type.
- [[../database-internals/_index.md]] for row-level security (RLS) and column-level grant mechanics if you push enforcement down to the database layer, as the masked-view example above sketches.
- [[../backend-architecture-patterns/_index.md]] for where to place the enforcement boundary (service layer vs. gateway vs. BFF) in a multi-service system, and the tradeoffs of enforcing PII access at each.
- [[../secrets-management/_index.md]] — the service-account credentials that give a batch job or integration its PII access are themselves secrets; a leaked credential with a badly-scoped grant is one of the most common real paths from "secret leaked" to "PII breach."
- [[../threat-modeling/_index.md]] for reasoning about insider threat and compromised-credential scenarios systematically, rather than building the matrix reactively after an incident.
- [[../opentelemetry/_index.md]] and [[../sentry/_index.md]] for the structured-logging and alerting infrastructure that a real audit-log pipeline rides on — the anomaly queries above are a starting point, not a substitute for proper observability tooling.
- [[../incident-response/_index.md]] for how the audit log actually gets used under pressure — during a breach investigation, this is the artifact that answers "what did the attacker actually see," and its trustworthiness depends on the append-only, separately-stored discipline built here.
- [[../data-engineering-warehousing/_index.md]] for the pattern referenced in the matrix's `data_engineer` row: analytics and warehouse pipelines should read de-identified/tokenized copies (L05) rather than holding standing raw-PII grants against production tables.
- L04 (Keep PII Out of Your Logs) and this lesson share a discipline: neither the application logs nor the audit log that *watches* PII access should themselves become a second copy of the PII.
- L09 (Serve a DSAR End-to-End) will query `pii_access_events` directly to answer "who has accessed my data" as part of an access request — the audit log built here is load-bearing for that lesson, not just for internal security review.
- L10 (Govern the Whole PII Lifecycle) sets the organizational cadence — the recurring access reviews, the DPIA gate for new PII-touching features, the policy that this matrix isn't reviewed once and forgotten.
