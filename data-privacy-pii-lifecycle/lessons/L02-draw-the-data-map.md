# L02 — Draw the Data Map

## Intuition

Picture a single drop of dye poured into one end of a plumbing system you've never seen the blueprints for. It doesn't stay in one pipe. It seeps into branch lines you forgot existed, pools in a low corner of the basement (a log file), gets pumped into a holding tank three buildings over (a vendor), and shows up faintly in the runoff a year later (a backup snapshot). Nobody *decided* to spread it everywhere — every branch was added for a legitimate, local reason: "we need retries, so let's queue the write," "we need to debug signups, so let's log the payload," "marketing wants a drip campaign, so let's sync users to the email tool." Each decision was reasonable. The sum is a PII footprint nobody can draw from memory.

This is why "where does the user's email address live?" is one of the most humbling questions you can ask a mature engineering org. Everyone knows their own pipe. Almost nobody has traced the whole system. A data map is the blueprint you build by actually following the dye — one field, through every system it touches, until you hit systems where the trail goes cold (which is itself a finding, not a stopping point).

The skill this lesson teaches isn't diagramming for its own sake. It's the investigative discipline: pick one real field, refuse to accept "I think it goes to analytics" as an answer, and verify each hop against code, config, or a running system until the map is something you'd bet your incident response on.

## What's actually happening

A **data flow diagram (DFD)** for PII answers one question per arrow: *how does this specific data element get from system A to system B, and why is that movement legitimate?* Three ideas do the heavy lifting:

**Systems of record vs. systems of reference.** A system of record is the authoritative source — if the email address here is wrong, it's wrong everywhere downstream, and only here can you legitimately correct it. Everything else that holds a copy of the email is a system of reference (or just a leak, if nobody intended it to be there). Your primary Postgres `users` table is a system of record. The copy of that email sitting in your Segment analytics warehouse is a system of reference — it exists to serve analytics purposes, not to be the truth about the user, and it must stay in sync with (or be deleted in response to changes in) the record.

This distinction matters because it tells you where correction and deletion *originate* versus where they must *propagate*. Confusing the two is how you end up with an erasure request that "succeeds" against the primary DB while the user's email is still sitting in six other places (this is the whole subject of L07).

**Data flows, not just data stores.** A map that lists "systems that contain email" is a static inventory. A map that also draws the *edges* — this system writes to that system, on this trigger, at this frequency, over this transport — is what lets you reason about blast radius. A schema migration on the primary DB doesn't just affect the DB; it affects every downstream flow whose contract assumed the old shape. An outage in your event bus doesn't just drop events; it may silently stop propagating deletions. The edges are where the risk lives, not just the nodes.

**Purpose limitation as the filter for "should this edge exist."** Every arrow on the diagram should be traceable to a stated purpose: "email flows to SendGrid *because* we send transactional receipts." When you can't state the purpose for an edge — "email flows to the BI warehouse because... it's always been there?" — you've found either dead weight to remove or an undocumented use that needs a lawful basis. Purpose limitation isn't a legal abstraction you bolt on after the fact; it's the question you ask at every single arrow while you're drawing it. An arrow with no purpose is a liability with no offsetting benefit.

Put together: a data map is a directed graph of {system, purpose, retention, access, legal basis} nodes connected by {trigger, transport, frequency} edges, rooted at the moment of capture. Everything else in this study guide — consent, minimization, retention, erasure, DSARs — operates *on* this graph. You cannot enforce retention on a system you didn't know held the data. You cannot cascade a deletion through an edge you never drew.

## The workflow

Work one PII element at a time. Trying to map "all PII" in one pass produces a shallow, wrong document; mapping one field end-to-end produces something you can actually verify and that becomes a template for the next field.

**1. Pick the element and its capture point(s).**
Example: `user.email`. List every place it can enter the system — signup form, OAuth callback, CSV bulk-import by an admin, support ticket transcription, a partner API webhook. Each capture point is a separate root on your graph; a field captured three ways has three starting arrows, not one.

**2. Find the system of record.**
Grep the codebase for the field to find the canonical write path, not just any table with a column named `email`.

```bash
# find every schema/model that defines the field
rg -n "email" --type-add 'schema:*.{prisma,sql,rb}' -tschema

# find every place code writes to it (not just reads)
rg -n "\.email\s*=" src/ | rg -v "_test|spec"
rg -n "INSERT INTO users" -A3 db/
```

Confirm with the team (or the migration history) which table is authoritative. In our example: `public.users.email` in the primary Postgres instance, written by `POST /signup` and `POST /admin/users/import`.

**3. Walk every outbound edge from the system of record.**
This is the part people skip. For each system, ask "does this system receive `email`, and how does it get there?" Concretely hunt for:

| Hunt for | Where to look | What you're finding |
|---|---|---|
| ORM hooks / triggers | `afterCreate`, `afterUpdate` model callbacks; Postgres triggers | Sync writes fired on every save |
| Async jobs / queues | job definitions, `enqueue(...)` call sites, queue consumer code | Fan-out to email vendor, CRM, fraud checks |
| ETL / warehouse sync | Fivetran/Airbyte connector configs, dbt sources | Replication into the analytics warehouse |
| Event/analytics SDKs | `analytics.track(...)`, `Sentry.setUser(...)`, `mixpanel.identify(...)` | Third-party SDKs that silently attach PII to every event |
| Log statements | `logger.info(...)`, request/response logging middleware | PII embedded in unstructured logs (this is L04's whole subject, but you must *find* it here) |
| Cache layer | Redis `SET user:{id}`, session store contents | Copies with their own TTL and access surface |
| Search index | Elasticsearch/Algolia index mappings | Copies optimized for lookup, often over-retained |
| Backups / snapshots | DB snapshot schedule, WAL archiving, S3 backup buckets | Copies that outlive the primary record's retention |
| Vendor integrations | env vars for API keys (`SENDGRID_API_KEY`, `INTERCOM_TOKEN`), webhook configs | Third parties who now hold a copy under their own retention rules |

**4. For each system found, record it — don't just note its existence.**
Minimum fields per system (this becomes your inventory table in the next section): purpose, trigger/frequency, retention, who/what has access, encryption at rest, whether it's a sub-processor (external vendor) requiring a DPA, and how a deletion would reach it.

**5. Verify, don't trust the docs.**
Config says "analytics events are anonymized"? Pull an actual event off the wire and look.

```bash
curl -s https://api.segment.io/v1/track \
  -u "$SEGMENT_WRITE_KEY:" -H 'Content-Type: application/json' \
  -d '{"event":"Signed Up","userId":"usr_9f2","properties":{"email":"ada@example.com"}}'
```

If `email` shows up in `properties`, the "anonymized" claim in the runbook is wrong, and you now have a real finding instead of an assumption. This step is why the artifact must come from tracing, not from interviewing people about what they think happens.

**6. Stop at trust boundaries, and mark them as such.**
Once the trail leaves your infrastructure into a vendor you don't operate (SendGrid, your CRM, a fraud-scoring API), the map's job changes: you're no longer tracing internal flow, you're recording the *contractual* boundary — what data crosses it, under what DPA/sub-processor agreement, and what that vendor's own retention/deletion posture is (L11's territory). Draw the edge, label the vendor, and move on; you don't map their internals.

## Produce the artifact

Trace `user.email` for a hypothetical SaaS product ("Acme Boards") from signup through every downstream system.

**Data flow diagram:**

```mermaid
flowchart LR
    A[Signup form / Admin CSV import] -->|write on signup| B[(Primary DB\nusers.email\nsystem of record)]
    B -->|ORM afterCreate hook, sync| C[Redis session cache\nkey: session:*]
    B -->|CDC via Debezium, ~1 min lag| D[(Analytics warehouse\ndbt: stg_users)]
    D --> E[Product analytics\nAmplitude — email in\nuser traits]
    B -->|app + request logging middleware| F[Log aggregator\nDatadog Logs]
    B -->|error context, Sentry.setUser| G[Sentry\nerror events]
    B -->|async job on signup/update| H[Email vendor\nSendGrid — contact list]
    B -->|async job on signup| I[CRM\nHubSpot — contact record]
    B -->|nightly pg_dump + WAL archive| J[(S3 backups\n35-day retention)]
    B -->|reindex job, hourly| K[Elasticsearch\nadmin user search]
```

**Inventory table (one row per system on the diagram):**

| System | Purpose (stated) | Data element(s) | Legal basis / purpose limitation | Retention | Access | Encrypted at rest | Sub-processor / DPA | Deletion path |
|---|---|---|---|---|---|---|---|---|
| Primary DB (`users.email`) | Account identity, login, primary contact | email, plus name/hashed password | Contract necessity (account itself) | Life of account + 30d grace | App servers, on-call eng (audited) | Yes (RDS encryption) | N/A — first party | Direct `DELETE`/anonymize on erasure request |
| Redis session cache | Fast session lookup | email (denormalized into session blob) | Contract necessity, derivative of DB | TTL 24h (auto-expires) | App servers only | No (in-VPC only) | N/A | Expires automatically; explicit `DEL` on logout/erasure |
| Analytics warehouse (`stg_users`) | BI dashboards, cohort analysis | email, signup date, plan | Legitimate interest — **undocumented**, flag for review | Undefined — **finding** | Data team (broad access, no row-level audit) | Yes (Snowflake default) | N/A — first party | No automated path — **gap** |
| Amplitude | Product usage analytics | email as user trait | Legitimate interest, but email isn't needed for cohort analysis — **minimization finding** | Vendor default: indefinite | Product + growth teams | Vendor-managed | Yes — DPA signed 2023 | Vendor deletion API, not wired to our erasure flow — **gap** |
| Datadog Logs | Debugging, incident response | email appears in ~12% of sampled log lines (request bodies) | Not a stated purpose — **should not be here** | 15 days (Datadog default) | All eng with Datadog access | Vendor-managed | Yes — DPA on file | Ages out at 15d; no manual purge needed given short TTL, but exposure window still counts |
| Sentry | Error monitoring | email via `Sentry.setUser()` | Legitimate interest (support triage) | 90 days | Eng team | Vendor-managed | Yes — DPA on file | Vendor scrub API available, unused |
| SendGrid | Transactional + marketing email | email, name, unsubscribe status | Consent (marketing) / contract (transactional) — **two purposes on one flow, needs separating** | Indefinite (contact list) | Marketing + growth | Vendor-managed | Yes — DPA on file | Vendor contact-delete API, not wired to erasure flow — **gap** |
| HubSpot CRM | Sales/support relationship mgmt | email, name, plan, support notes | Legitimate interest (support) | Indefinite | Sales + support | Vendor-managed | Yes — DPA on file | Manual only — **gap** |
| S3 backups | Disaster recovery | Full DB snapshot, incl. email | Necessity (business continuity) | 35 days rolling | Infra on-call (audited via IAM) | Yes (SSE-S3) | N/A — first party | Ages out at 35d; erased users remain in backups until then — **document this as an accepted exception**, don't pretend it's instant |
| Elasticsearch (admin search) | Internal admin tooling — find a user by email | email, name, plan | Operational necessity (support) | Reindexed nightly from DB — no independent TTL | Internal admins only | Yes (in-VPC, encrypted volumes) | N/A | Reindex naturally drops erased users within 24h |

Every row with a **gap** or **finding** annotation is the actual output of the exercise — the map's value isn't the pretty diagram, it's the list of undocumented purposes and missing deletion paths it surfaces. Feed those directly into L06 (retention) and L07 (erasure cascade).

## Pitfalls

- **Treating the primary DB as the whole map.** The DB is the start of the trace, not the end of it. If your "data map" is just an ER diagram of your schema, you've mapped storage, not flow.
- **Skipping logs and traces because "that's an ops thing."** Logs are one of the highest-volume, least-governed PII stores in most companies precisely because nobody thinks of them as a data store. If you don't grep actual log output, you will miss it (this is why L04 exists as its own lesson — the map finds the problem, L04 fixes it).
- **Assuming analytics events are anonymous.** `userId` alone is a pseudonym, not anonymization, and plenty of analytics calls attach email, name, or IP directly as event properties or user traits without anyone deciding to.
- **Forgetting that backups are a copy with their own retention clock.** Deleting a user from the primary DB does not delete them from last Tuesday's snapshot. Either shrink the backup retention window to something defensible or document the exception explicitly — don't let it be an accidental discovery during a DSAR audit.
- **Vendor SDK sprawl.** A single client-side SDK (crash reporter, A/B testing tool, support widget) can silently phone home PII you never explicitly sent — it reads it off the page or the logged-in session. Map SDKs as their own category, not just server-side integrations.
- **Purpose creep going undetected.** Data collected for one stated purpose (support tickets) quietly gets reused for another (marketing segmentation) because it was sitting right there and someone found it useful. The map should flag every edge whose downstream *use* has drifted from its *original capture purpose* — that drift is a purpose-limitation violation even if no new system was added.
- **No owner per system, so the map rots.** A data map with no named owner per row is accurate on the day it's drawn and wrong six months later when someone adds a new integration. Assign an owner to each system row; make updating the map part of adding a new integration, not a follow-up nobody does.
- **Treating this as a one-time compliance exercise.** The map is a living artifact, ideally checked against reality on a cadence (quarterly spot-check, or automated via schema/config diffing) — not a PDF generated once for an audit and never opened again.
- **Diagramming from memory/interviews instead of tracing code and live traffic.** "I'm pretty sure it doesn't go to X" is not a finding. Verify with grep, config inspection, and — where possible — an actual captured payload, as in the `curl` example above.
- **Conflating "system of record" with "first place I found it."** If you map the Redis cache before you find the Postgres write path, you can mistakenly treat the cache as authoritative and build correction/deletion logic against the wrong node.

## Terms used

- **Data mapping / data inventory** — the practice (and resulting document) of enumerating every system that stores or processes a given data element, with metadata about purpose, retention, and access.
- **Data flow diagram (DFD)** — a diagram whose edges represent the actual movement of data between systems (trigger, transport, frequency), not just a list of systems.
- **System of record** — the authoritative source for a data element; corrections and the "true" value originate here.
- **System of reference** — a legitimate downstream copy that exists to serve a specific purpose and must track the system of record.
- **Purpose limitation** — the principle that data may only be used for the purpose(s) it was collected under; every flow on the map should trace to a stated purpose.
- **Sub-processor** — a third-party vendor that processes personal data on your behalf (e.g., SendGrid, Amplitude), typically bound by a Data Processing Agreement (DPA).
- **Data lineage** — the end-to-end trail of transformations and movements a piece of data undergoes, often used interchangeably with "data flow" in a warehouse/ETL context.
- **CDC (change data capture)** — a technique (e.g., Debezium) for streaming row-level changes from a primary DB into downstream systems like a warehouse.
- **Trust boundary** — the point where data crosses from infrastructure you operate into infrastructure a vendor operates; the map records the boundary and its governing agreement rather than the vendor's internals.
- **PII footprint** — the total set of systems, live or backed-up, that hold a copy of a given PII element at a point in time.

## Going deeper

- Sibling lessons: [[L01-spot-the-pii-in-a-schema]] (the classification step that tells you *which* fields deserve a map), [[L04-keep-pii-out-of-logs]] (fixes the log finding this lesson's workflow surfaces), [[L06-retention-as-ttl]] and [[L07-the-erasure-cascade]] (both consume the map's inventory table directly), [[L09-serve-a-dsar-end-to-end]] (a DSAR is, mechanically, "walk the data map and collect/delete at each node"), [[L10-govern-the-pii-lifecycle]] (keeping the map current as an org-wide practice).
- `../data-engineering-warehousing/_index.md` — CDC, ETL/ELT patterns, and warehouse modeling that show up as the analytics edge on most maps.
- `../backend-architecture-patterns/_index.md` and `../microservices/_index.md` — service boundaries and ownership models that determine how many "systems of reference" a given field ends up with.
- `../message-queues/_index.md` and `../background-jobs/_index.md` — the async fan-out edges (email vendor sync, CRM sync) that are easy to miss if you only read synchronous request code.
- `../opentelemetry/_index.md` and `../sentry/_index.md` — where the logging/tracing edges on the map actually originate, and what those tools' default behavior does with PII.
- `../privacy-compliance-law/_index.md` — the legal-basis and DPA vocabulary used in the inventory table's "legal basis" and "sub-processor" columns.
- `../design-docs-adrs/_index.md` — data maps are exactly the kind of artifact worth capturing as a living design doc rather than a one-off diagram.
- `../systems-thinking/_index.md` — the broader discipline of reasoning about a system as a graph of flows and feedback loops, which is precisely what a data map is applied to PII.
