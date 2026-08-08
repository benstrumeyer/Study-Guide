# Data Across Environments

> Data is what makes lower environments lie — get the data strategy wrong and staging will pass everything while prod burns.

**Tier:** Applied · **Lesson handle:** data

---

## Intuition

Every other lesson in this guide is about *structure* — which boxes exist, how code moves between them. This lesson is about what lives *inside* the boxes. Specifically: the database.

The uncomfortable truth is that an environment is only as realistic as its data. You can have perfect parity (→ `parity`), a clean promotion pipeline (→ `promotion`), and airtight secrets management (→ config-and-secrets), and still watch staging miss a production bug because staging's users table has 200 rows while production has 40 million.

Data also carries the biggest compliance risk of any artifact in your system. Real user PII — names, emails, health records, payment info — must never leave the production boundary without explicit, controlled transformation.

The discipline this lesson covers: match production data *shape* in lower environments, without moving production data *content*.

---

## What's actually happening

### The data spectrum

There is a spectrum of data strategies for lower environments, ordered from safest-to-handle to most realistic:

```
SAFEST TO HANDLE                              MOST REALISTIC
      |                                              |
      v                                              v
Synthetic/Seed ──► Anonymized/Masked ──► Subsetted Prod ──► Live Prod Clone
      |                  |                    |                    |
  Safe, fast         Realistic-ish        Realistic          Never below prod
  Unrealistic        PII removed          Reduced vol        Legal/ethical line
```

You will use all four — but never Live Prod Clone in any environment below production. The goal is to get the realism of the right side of the spectrum without the risk.

### Why each environment needs a different answer

| Environment | Primary goal | Best data strategy | Typical refresh |
|---|---|---|---|
| Local | Fast iteration, zero friction | Seed data + fixtures | On demand |
| Dev/Integration | CI passes, schema correct | Seed + nightly anonymized subset | Nightly or per-deploy |
| Staging | Catch prod-shaped bugs | Anonymized/masked prod subset | Weekly or per release |
| Production | Real operations | Real data | N/A |
| Preview/Ephemeral | PR-level checks | Seed + schema only | Per PR |

### PII and the legal/ethical line

PII (Personally Identifiable Information) is any data that can identify a real person: name, email, phone, address, IP, SSN, health record, payment card, biometrics.

**The rule:** Real PII does not leave the production security boundary without explicit masking or removal. This is not just a good idea — it is often legally required (GDPR, HIPAA, CCPA, etc.). A staging breach exposing masked data is a compliance event. A staging breach exposing real names and emails is a lawsuit.

What "leaving the boundary" means in practice:

```
Production DB ──(dump/export)──► Staging DB     ← crossing the boundary

If dump contains real PII:  ILLEGAL / VIOLATION
If dump is masked first:    Depends on your compliance posture
If dump is synthetic:       Safe
```

Cross-reference: the **secrets-management** guide covers the related concern of credentials and tokens that also must not cross boundaries.

### Masking, anonymization, and synthetic generation

These are three distinct techniques — use the right one for the job:

| Technique | What it does | When to use | Tools / examples |
|---|---|---|---|
| **Masking** | Replaces PII fields with fake-but-format-valid values | Staging, dev — keeps row counts and joins intact | `faker`, `pg_anonymizer`, `Neosync`, `Datadog Sensitive Data Scanner` |
| **Anonymization** | Irreversibly removes or generalizes PII | Long-term test datasets, archived dumps | k-anonymity transforms, aggregation |
| **Synthetic generation** | Generates entirely fake data matching schema + statistical shape | Local, ephemeral, greenfield features | `Faker`, `factory_boy`, `Mimesis`, `Tonic`, `Gretel` |
| **Subsetting** | Pulls a representative % of rows, masking PII in transit | Staging — realistic volume without full prod size | `db-subset`, custom ETL scripts |

The most powerful combo for staging: **subset + mask**. Pull 5–10% of prod rows, mask PII columns in the extract pipeline, load into staging. You get realistic data shapes, foreign key integrity, edge-case rows, and index behavior — without any real user data.

A masking rule declared at the column level, using `postgresql_anonymizer`, looks like this:

```sql
SECURITY LABEL FOR anon ON COLUMN users.email
  IS 'MASKED WITH FUNCTION anon.fake_email()';

SECURITY LABEL FOR anon ON COLUMN users.phone
  IS 'MASKED WITH FUNCTION anon.fake_phone()';
```

The column stays the same type and shape — joins and indexes still work — but every row a lower environment sees is fabricated.

### Schema migrations and prod-shaped data

This is the critical payoff. When you run a migration against staging that has only 200 rows, you will not see:

- Long-running lock contention on a 40M-row table
- Index builds that time out
- Constraint violations hiding in edge-case rows
- Query planner choosing the wrong index at scale

Staging with prod-shaped data (realistic volume and distribution, even if anonymized) will surface all of these before prod. That is the whole point.

**Migration testing workflow:**

```
1. Run migration on local (seed data, fast) → catch syntax errors
2. Run migration on staging (prod-shaped, anonymized) → catch scale issues
3. Check rollback: can you reverse this migration cleanly?
4. Run migration on production → no surprises
```

Reversibility is not optional at scale. Every migration should have a tested rollback path before it touches prod. Cross-reference: data-modeling and background-jobs guides cover the mechanics of zero-downtime migrations and long-running async schema changes.

---

## The workflow (copy this)

### Setting up a data provisioning pipeline

```
Production DB
     │
     ▼
[1. Export / Dump]       ← scheduled job, e.g. nightly at 2 AM
     │
     ▼
[2. Subset]              ← pull N% rows; preserve FK relationships
     │
     ▼
[3. Mask PII]            ← replace PII columns; same format, fake values
     │
     ▼
[4. Store masked dump]   ← encrypted object storage (S3, GCS)
     │
     ├──► Staging DB     ← restore weekly or per release
     │
     └──► Dev DB         ← restore nightly (smaller subset)
```

Keep the masked dump encrypted at rest even though it contains no real PII — defense in depth, and auditors will ask.

### Keeping test data fresh

Stale test data is almost as dangerous as no test data. A staging DB that was last refreshed six months ago will have a schema that has drifted from production and data distributions that no longer match reality.

**Freshness policy (suggested starting point):**

| Environment | Refresh trigger | Responsible party |
|---|---|---|
| Local | Developer seeds on demand | Developer |
| Dev/Integration | Nightly CI job | Platform team |
| Staging | Weekly + before major release | Platform / Release manager |
| Ephemeral/Preview | On PR creation (seed only) | CI pipeline |

---

## Produce the artifact

A **data-provisioning plan** for each environment. One table, one source of truth. Fill this in and commit it to your runbook / IaC repo.

```markdown
## Data Provisioning Plan

| Environment | Data Source        | Masking Rules              | Subset %    | Refresh Cadence | Access |
|-------------|--------------------|----------------------------|-------------|-----------------|--------|
| Local       | Seed scripts       | N/A (synthetic)            | N/A         | On demand       | Dev    |
| Dev         | Masked prod export | Emails, names, phones, IPs | 1%          | Nightly         | Dev    |
| Staging     | Masked prod export | Same + payment fields      | 10%         | Weekly + release| Dev, QA|
| Ephemeral   | Seed scripts       | N/A (synthetic)            | N/A         | Per PR          | CI     |
| Production  | Live               | None (real data)           | 100%        | Continuous      | On-call|

### Masking rules detail
- `users.email`     → fake_email() preserving domain format
- `users.name`      → fake_name()
- `users.phone`     → fake_phone() preserving country code
- `orders.address`  → fake_address() preserving state/zip distribution
- `payments.*`      → zeroed / tokenized references only

### Pipeline
- Export job: nightly at 02:00 UTC via [cron / Airflow / dbt]
- Masking tool: [pg_anonymizer / Neosync / custom script]
- Storage: s3://company-masked-dumps/ (encrypted, 30-day retention)
- Restore: [Terraform / runbook link]

### Compliance sign-off
- Last reviewed: [date]
- Reviewed by: [security / legal]
- Applicable regulations: [GDPR / HIPAA / CCPA]
```

This document is a living artifact. Update it when you add new PII columns, change environments, or change refresh cadence.

---

## Pitfalls

**Masking one column but not a related one.** You blank `users.email` but leave `users.username` as `jsmith1984`. Combined with a public profile URL, that re-identifies the user. Masking is a system — audit every column that could contribute to identification.

**Assuming seed data volume is enough for migration testing.** A migration that adds a non-null column to a 200-row table takes milliseconds. The same migration on 40M rows may lock the table for minutes. Always test migrations against prod-shaped data in staging.

**Refreshing staging too infrequently.** Six-month-old staging data has six-month-old schema drift, missing edge cases, and stale distributions. Automate the refresh; don't rely on someone remembering.

**Letting developers access the masked dump directly.** The dump should restore into an environment, not be downloaded to laptops. Even masked data should stay in controlled infrastructure.

**Synthetic data that is too clean.** Real data has nulls in unexpected columns, utf-8 edge cases, duplicate emails from a 2019 merge, rows with negative balances from a billing bug. Seed data that is perfectly normalized will miss all of these. Periodically seed known-tricky edge cases explicitly.

**Forgetting ephemeral environments.** PR preview environments (→ `the-ladder`) often get no data strategy — they just start with an empty schema. That's fine for UI checks, but migrations should still be tested against a realistic seed that includes known edge-case rows.

**Treating "anonymized" as a binary.** Anonymization is a spectrum with attack surfaces. A dataset of zip code + birth year + gender re-identifies 87% of Americans (the Latanya Sweeney result). Apply k-anonymity thinking; get a privacy engineer to review.

---

## Terms used

**PII (Personally Identifiable Information)** — data that can identify a real person, directly or by combination with other data.

**Masking** — replacing PII field values with fake-but-structurally-valid values; the row and its relationships remain intact.

**Anonymization** — irreversibly transforming data so it can no longer be linked to an individual; stronger guarantee than masking.

**Synthetic data** — entirely generated data that matches the statistical shape and schema of real data but was never real.

**Subsetting** — taking a representative sample (e.g. 5–10%) of production rows rather than a full clone, to keep volumes manageable.

**Referential integrity** — FK relationships between tables remain consistent after subsetting/masking; child rows are not orphaned.

**k-anonymity** — a property of a dataset: every record is indistinguishable from at least k-1 others on quasi-identifying fields.

**Data lineage** — the record of where data came from and what transformations it has been through; important for compliance audits.

---

## Going deeper

- **The Twelve-Factor App — Config** (12factor.net): the canonical argument for why environment-specific concerns (including data connections) belong in the environment, not the build. The "dev/prod parity" factor directly motivates the data strategy here.
- **Sibling guide: secrets-management** — covers credentials, tokens, and connection strings that gate access to the databases this lesson is about.
- **Sibling guide: release-management** — covers feature flags and safe deploys, which interact with migrations: dark-launching a schema change behind a flag is a common zero-downtime pattern.
- **Sibling lesson: promotion** (→ `promotion`) — the gate at which you verify staging data integrity before promoting to production; the data-provisioning plan feeds directly into your promotion checklist.
- **Neosync** (neosync.dev) and **pg_anonymizer** (postgresql-anonymizer.readthedocs.io) — two actively maintained open-source tools for database masking pipelines; worth evaluating before building a bespoke solution.
