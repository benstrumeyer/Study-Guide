# L06 — Retention Isn't a Policy Doc, It's a TTL

## Intuition

Every company has a retention policy. It lives in a Confluence page or a PDF from legal, and it says things like "we retain user account data for the lifetime of the account plus 30 days after deletion" or "support tickets are retained for 3 years." Everyone nods. Nobody enforces it.

Six months later an engineer runs a query against the `support_tickets` table and finds rows from 2019. A regulator asks for proof that you actually delete data on the schedule you published in your privacy policy, and the honest answer is "we don't have proof, we have intentions." An auditor asks "show me the mechanism," and the answer is a paragraph of English, not a piece of infrastructure.

The fix is to stop treating retention as a compliance narrative and start treating it as a distributed systems problem: every row, blob, and log line in a category with a retention period needs an expiry timestamp and something that actually reaps it. A retention policy that isn't backed by a TTL (time-to-live) mechanism is a wish, not a control. This lesson is about converting the wish into code: TTL indexes on hot databases, lifecycle rules on object storage, and scheduled jobs for everything that doesn't have native expiry support — plus a query you can run at any time to prove the policy is actually being honored.

## What's actually happening

Retention sits at the intersection of two things this guide has already covered separately: data mapping (L02 — you need to know *where* a data category lives before you can expire it everywhere it lives) and de-identification (L05 — sometimes the "retention" answer is "downgrade to pseudonymous instead of deleting," which is a different mechanism than hard delete). Retention is the scheduling layer that sits on top of the map.

Concretely, a retention policy has three parts, and each part needs a distinct enforcement mechanism:

1. **A clock start** — the event that begins the countdown. Usually `created_at`, but sometimes `last_activity_at` (rolling retention), `account_closed_at` (post-termination retention), or `consent_withdrawn_at`.
2. **A duration** — how long after the clock starts the data may be kept. This comes from legal/compliance and should be a named constant somewhere versioned, not a number buried in a cron job.
3. **A disposal action** — what happens at expiry. Not always "DELETE FROM." Sometimes it's "move to cold storage," sometimes "anonymize in place," sometimes "downgrade retention tier" (hot 90 days → warm 1 year → cold 7 years → purge).

The reason retention is hard in practice is that different data categories live in different substrates, and each substrate has a different native mechanism (or none) for expiry:

| Substrate | Native TTL support | Enforcement style |
|---|---|---|
| MongoDB | Yes — TTL indexes | Passive, background reaper thread |
| DynamoDB | Yes — TTL attribute | Passive, background reaper (up to 48h lag) |
| Redis | Yes — `EXPIRE`/`PEXPIRE` | Passive, lazy + active eviction |
| Postgres / MySQL | No native TTL | Active — scheduled job must DELETE |
| S3 / GCS / Blob Storage | Yes — lifecycle rules | Passive, storage-tier engine |
| Elasticsearch / OpenSearch logs | Yes — ILM (Index Lifecycle Management) | Passive, index rollover + delete |
| Kafka topics | Yes — `retention.ms` | Passive, log segment deletion |
| Data warehouse (Snowflake/BigQuery) | Partial — time travel + partition expiry | Active — scheduled DELETE or partition drop |
| Application logs (Datadog, CloudWatch) | Yes — retention setting per index/group | Passive, platform-managed |
| Backups / snapshots | Usually — lifecycle policy on the backup vault | Passive, but often *longer* than primary retention (the classic gap) |

The insight that separates a mature retention program from a naive one: **native TTL only deletes the row/object. It does not cascade.** If a MongoDB TTL index expires a `sessions` document, nothing tells your search index, your data warehouse replica, or your backup vault that the row is gone. Retention enforcement is necessary but not sufficient — L07 (erasure cascade) is what handles the fan-out. This lesson gets the *primary copy* expiring correctly and verifiably; L07 handles propagating deletion to every derived copy.

## The workflow

Step 1: **Extract every retention clause from the policy doc into a table.** For each PII category, you need: data category, legal basis for the duration (contract, legal obligation, legitimate interest), clock-start event, duration, and disposal action. This is a joint exercise with legal/compliance — engineering does not get to invent retention periods, but engineering does get to insist the periods are expressed as unambiguous, machine-checkable rules ("90 days after `created_at`" not "a reasonable period").

Step 2: **For each row in that table, identify the physical system(s) holding that category** (pull from your L02 data map) and pick the enforcement mechanism from the substrate table above.

Step 3: **Implement the mechanism per data category:**

*MongoDB TTL index (passive):*
```js
// Session tokens: expire 30 days after creation, no admin action needed
db.sessions.createIndex(
  { "createdAt": 1 },
  { expireAfterSeconds: 60 * 60 * 24 * 30 }
)
```
MongoDB's background TTL monitor sweeps every 60 seconds and deletes expired documents. This is why TTL indexes are called "passive" — the deletion isn't driven by application code, it's driven by the database engine. Caveat: the sweep interval means you should never assume exact-second precision; build a 60-90 second buffer into anything time-sensitive.

*DynamoDB TTL attribute (passive):*
```json
{
  "userId": "u_123",
  "eventType": "login_attempt",
  "expiresAt": 1735689600  // Unix epoch seconds, DynamoDB TTL attribute
}
```
Enable TTL on the `expiresAt` attribute via the console/API once; every item with that attribute set self-deletes. DynamoDB's TTL sweep can lag up to 48 hours — do not rely on it for compliance-critical hard deadlines without a verification job (Step 4).

*Postgres — no native TTL, so you build an active scheduled job:*
```sql
-- retention_policies table: the machine-readable version of the legal doc
CREATE TABLE retention_policies (
  data_category   text PRIMARY KEY,
  table_name      text NOT NULL,
  clock_column    text NOT NULL,
  duration_days   int  NOT NULL,
  disposal_action text NOT NULL CHECK (disposal_action IN ('delete','anonymize','archive'))
);

INSERT INTO retention_policies VALUES
  ('support_tickets_closed', 'support_tickets', 'closed_at', 1095, 'archive'),  -- 3 years
  ('failed_login_attempts',  'auth_events',      'created_at', 90,  'delete'),
  ('marketing_consent_log',  'consent_events',   'created_at', 2555,'anonymize'); -- 7 years
```

```sql
-- The reaper job (run nightly via cron / Airflow / your scheduler of choice)
DELETE FROM auth_events
WHERE created_at < now() - interval '90 days';
```

The critical design decision here: **the reaper reads its rules from `retention_policies`, not from hardcoded SQL scattered across cron jobs.** One table is the source of truth; the job is a generic executor that loops over rows in that table and applies `disposal_action`. This is what makes retention auditable — you can hand an auditor the `retention_policies` table and it *is* the policy, in a form a machine enforces, not a paragraph a machine ignores.

*S3 lifecycle rule (passive, for archived/cold objects):*
```json
{
  "Rules": [{
    "ID": "expire-user-uploads-after-2-years",
    "Filter": { "Prefix": "user-uploads/" },
    "Status": "Enabled",
    "Transitions": [
      { "Days": 90,  "StorageClass": "GLACIER" }
    ],
    "Expiration": { "Days": 730 }
  }]
}
```
This is the archival/cold-storage tier piece: data doesn't have to be either "hot and queryable" or "gone." A lifecycle rule can *transition* storage class (S3 Standard → Glacier, cheaper but slower to retrieve) before it eventually *expires* (hard delete). Map this against your policy table's `disposal_action = 'archive'` rows — archive isn't a separate system, it's a cheaper tier with its own, usually longer, TTL.

*Elasticsearch ILM (log/telemetry retention):*
```json
PUT _ilm/policy/app-logs-policy
{
  "policy": {
    "phases": {
      "hot":   { "min_age": "0d",  "actions": { "rollover": { "max_age": "1d" } } },
      "warm":  { "min_age": "7d",  "actions": { "shrink": { "number_of_shards": 1 } } },
      "delete":{ "min_age": "30d", "actions": { "delete": {} } }
    }
  }
}
```
Directly relevant to L04 (keep PII out of logs): even with good scrubbing discipline, logs still carry IP addresses, user IDs, and free-text error messages that can contain PII. ILM's `delete` phase is your safety net — even a scrubbing failure is bounded by a 30-day retention window instead of living forever.

Step 4: **Build the verification query.** This is the artifact — see below. Native TTL mechanisms are eventually-consistent and invisible; you need a query that proves, on demand, that nothing exceeds its allotted lifetime.

Step 5: **Wire the verification query into a scheduled check** (nightly job, dashboard, or CI-style assertion) that pages someone when a table has rows older than policy allows. This turns retention from "we set it up once" into "we monitor it continuously," which is the difference between a control and a hope.

## Produce the artifact

**The retention policy table**, machine-readable and 1:1 with enforcement mechanism:

| Data category | System | Clock start | Duration | Disposal action | Enforcement mechanism |
|---|---|---|---|---|---|
| Active session tokens | MongoDB `sessions` | `createdAt` | 30 days | Delete | Mongo TTL index (`expireAfterSeconds`) |
| Auth failure events | Postgres `auth_events` | `created_at` | 90 days | Delete | Nightly reaper job (`retention_policies` row) |
| Closed support tickets | Postgres `support_tickets` | `closed_at` | 3 years | Archive to S3, then delete from Postgres | Nightly reaper job → S3 lifecycle expiry at 730d after archive |
| Marketing consent log | Postgres `consent_events` | `created_at` | 7 years | Anonymize (strip `user_id`, keep aggregate) | Nightly reaper job, `disposal_action = 'anonymize'` |
| User-uploaded files | S3 `user-uploads/` | Object `LastModified` | 2 years (90d → Glacier) | Transition then expire | S3 lifecycle rule |
| Application logs | Elasticsearch `app-logs-*` | Index rollover date | 30 days | Delete | ILM policy, delete phase |
| Ephemeral cache entries | Redis `cache:*` | `SET ... EX` | Varies (minutes-hours) | Delete | Redis native `EXPIRE` |
| Deleted-account tombstones | Postgres `account_deletions` | `deleted_at` | 30 days (grace period) then cascade-purge | Delete (triggers L07 cascade) | Nightly reaper job, calls erasure cascade |
| Database backups | Backup vault (e.g., AWS Backup) | Snapshot creation date | 35 days | Delete snapshot | Backup vault lifecycle policy |

**The verification query** — this is what you hand to an auditor, or run every morning, to prove enforcement isn't theoretical. It cross-references the policy table against actual data age, for the substrates where enforcement is active (Postgres) — the whole point being that passive TTL substrates rarely need this because the engine itself refuses to hold expired data, but active substrates can silently drift if a cron job breaks:

```sql
-- Retention compliance check: any row older than its declared policy = violation
WITH violations AS (
  SELECT
    rp.data_category,
    rp.table_name,
    rp.duration_days,
    count(*) AS overdue_row_count,
    min(now() - t.clock_value) AS oldest_overdue_by
  FROM retention_policies rp
  CROSS JOIN LATERAL (
    -- dynamic column lookup pattern; in practice generate this per-table
    -- via a code generator rather than literal dynamic SQL, shown here for clarity
    SELECT clock_column::timestamptz AS clock_value FROM information_schema.columns
  ) t
  WHERE false -- placeholder: real implementation is generated per table, e.g.:
  GROUP BY rp.data_category, rp.table_name, rp.duration_days
)
SELECT * FROM violations WHERE overdue_row_count > 0;

-- Concrete, non-generic version for one table (this is what actually runs):
SELECT
  'auth_events' AS data_category,
  count(*) AS overdue_row_count,
  max(now() - created_at) AS oldest_overdue_by
FROM auth_events
WHERE created_at < now() - interval '90 days';
```

In practice you generate one concrete `SELECT` per row of `retention_policies` (a 10-line script templating `table_name`, `clock_column`, and `duration_days` into the query above) and union them, or run them as separate assertions in a scheduled job/dbt test. The output you want on a dashboard: **zero rows across every category, every morning.** A non-zero `overdue_row_count` means the reaper job failed, was paused, or has a bug — and now you know within 24 hours instead of finding out during an audit or a breach investigation eighteen months later.

## Pitfalls

- **Confusing "TTL exists" with "TTL is correct."** A MongoDB TTL index with the wrong `expireAfterSeconds` value silently deletes data too early (data loss, possible legal exposure for under-retention) or too late (over-retention, the more common privacy violation). Test the actual duration, don't just confirm the index exists.
- **Backups outliving the primary.** You TTL the primary table to 90 days, then discover your nightly backups are retained for 7 years by default because nobody configured the backup vault's lifecycle policy. The backup *is* a copy of the PII — it needs its own row in the retention policy table, usually with a longer but still bounded duration.
- **DynamoDB/Mongo sweep lag treated as exact.** DynamoDB TTL can lag up to 48 hours; Mongo's TTL monitor runs every 60 seconds but can fall behind under load. If a regulator asks "was this deleted within 24 hours," passive TTL alone can't promise that — you need either a tighter active job or a documented, accepted lag window in the policy.
- **No cascade from primary delete to derived stores.** The `auth_events` table TTLs correctly in Postgres, but the data warehouse ETL copied those rows into Snowflake six months ago and nothing tells Snowflake to expire them too. This is exactly what L07 solves — retention TTL and erasure cascade are two different mechanisms and conflating them leaves derived copies immortal.
- **Retention duration hardcoded in application code instead of the policy table.** When legal changes the policy (common — regulations change, or a lawsuit hold requires suspension), a hardcoded `interval '90 days'` scattered across six cron scripts means six deploys to update it. Centralize in one table so the retention change is a data change, not a code change.
- **"Anonymize" implemented as a no-op.** Some engineers mark a row `is_anonymized = true` without actually stripping identifying columns, because the disposal action was in the policy doc but nobody wrote the anonymization SQL. Verify the actual columns are null/hashed, not just a flag being set.
- **Legal holds not modeled.** A litigation hold means data that would otherwise be deleted must be preserved. If your reaper job has no way to exclude held records, you'll delete evidence you're legally required to keep — arguably worse than the over-retention problem this lesson is trying to solve. Add a `legal_hold boolean` escape hatch to the reaper's WHERE clause from day one, even if unused initially.
- **Rolling vs. fixed clocks confused.** "Retain support tickets for 3 years" (fixed, from creation) is different from "retain data while the account is active plus 30 days" (rolling, tied to an external event). Using the wrong clock column is the single most common bug in retention implementations — always double check whether the policy's English wording implies a rolling or fixed anchor.
- **Test/staging environments treated as exempt.** Production PII copied into staging for debugging often has none of the retention tooling applied, and outlives prod by years because "it's just staging." Retention policy applies to every environment holding real PII, not just prod.

## Terms used

- **Retention policy** — the business/legal rule stating how long a category of data may be kept and what happens at expiry; the source-of-truth document this lesson operationalizes.
- **TTL (time-to-live)** — a duration after which a record is eligible for automatic expiry; can be enforced natively by a database/storage engine or simulated by a scheduled job.
- **Passive TTL** — expiry enforced by the storage engine itself in the background (Mongo TTL index, DynamoDB TTL attribute, Redis `EXPIRE`, S3 lifecycle) without application code triggering it.
- **Active TTL / reaper job** — a scheduled job that queries for and deletes/archives/anonymizes expired rows in a substrate with no native TTL support (most relational databases).
- **Clock-start event** — the timestamp that begins a retention countdown; may be fixed (`created_at`) or rolling (`last_activity_at`, `account_closed_at`).
- **Disposal action** — what happens at expiry: hard delete, anonymize-in-place, or archive/transition to a cheaper cold-storage tier before eventual delete.
- **Storage lifecycle rule** — cloud object storage's native mechanism (S3, GCS, Azure Blob) for automatically transitioning objects between storage classes and eventually expiring them.
- **ILM (Index Lifecycle Management)** — Elasticsearch/OpenSearch's mechanism for rolling over, shrinking, and deleting indices on a schedule, commonly used for log retention.
- **Cold storage tier** — cheaper, slower-access storage (Glacier, Coldline, archive tiers) used for data that must be retained but is rarely accessed; a middle ground between "hot and queryable" and "deleted."
- **Legal hold** — a suspension of normal retention/deletion for specific records due to litigation, investigation, or regulatory order; must override the TTL mechanism.
- **Retention compliance check / verification query** — a query or scheduled assertion that proves no data exceeds its declared retention duration, used to catch reaper-job failures before an audit does.

## Going deeper

- Retention is the input half of L07's erasure cascade — TTL expires the primary copy on schedule, but a user-initiated deletion request needs the same disposal logic to fire immediately and fan out to every derived store. Read them as a pair.
- The verification query pattern here (policy table + generated per-table assertions) is a lightweight version of the same idea covered more generally in [[../data-engineering-warehousing/_index.md]] for warehouse partition expiry and time-travel windows at scale.
- For the org-wide version of "how do we know retention policy actually maps to running enforcement across every system, not just the ones we thought of" — including new systems added after the policy was written — see L10.
- Scheduled reaper jobs are a specific case of general background-job reliability (missed runs, idempotency, alerting on silent failure); see [[../background-jobs/_index.md]] for the job-scheduling fundamentals this lesson assumes.
- If your retention duration decisions themselves need justification (why 90 days and not 30, why 7 years for consent logs), that traces back to the legal-basis concepts in [[../privacy-compliance-law/_index.md]] — GDPR's storage limitation principle and sector-specific statutes (e.g., financial recordkeeping rules) are usually what set the number in the policy table.
- The tension between "delete on schedule" and "keep for legal hold / audit trail" is a recurring theme covered from the incident/forensics angle in [[../incident-response/_index.md]].
- For designing the actual reaper job and policy table before building it, capture the decision (rolling vs. fixed clock, disposal action per category, lag tolerance) as a short ADR — see [[../design-docs-adrs/_index.md]] — since retention duration changes are exactly the kind of decision that needs a paper trail when a regulator asks "who decided this and when."
