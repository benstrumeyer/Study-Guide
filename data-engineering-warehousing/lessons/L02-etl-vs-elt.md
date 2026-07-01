# L02 — ETL vs. ELT and the Modern Data Stack

> **Where the transformation lives changes everything**: ETL transforms data before it lands; ELT lands the raw data first and transforms it inside the warehouse — and the modern stack has a strong preference for the latter.

**Tier:** Beginner · **Lesson handle:** Build a pseudocode or real ELT pipeline for one source; describe the layers it passes through (raw → staging → mart) and why each exists.

---

## Intuition

Imagine you're moving apartments. One approach: pack every item into labeled, pre-sorted boxes at the old place, then unpack each box directly into the right drawer at the new place. Another approach: throw everything into the moving truck now, and sort it out once you're at the new place with space to spread things out.

The first approach (ETL) is careful and produces a clean result, but it's slow and you can't start moving until everything is sorted. If you realize halfway through that you sorted it wrong, you have to undo it all. The second approach (ELT) gets the data to its destination fast, keeps the raw record of what you had, and lets you sort in a more comfortable environment with better tools. If you realize the sorting logic was wrong, you sort again — the raw stuff is still there.

Cloud data warehouses made ELT the dominant pattern because they provide the "comfortable environment" — effectively infinite compute and SQL as a first-class transformation language.

---

## What's Actually Happening

### ETL: the traditional approach

ETL stands for Extract, Transform, Load. The word order is the process order:

1. **Extract**: Pull data from the source system (Postgres, API, file).
2. **Transform**: On a dedicated ETL server or service, clean the data, rename columns, join tables, compute derived fields, filter bad rows — all before the data reaches the warehouse.
3. **Load**: Write the already-transformed data into the warehouse in its final shape.

ETL was the standard approach from the 1990s through roughly 2015 because warehouse compute was expensive and storage was the bottleneck. You did not want to land raw, messy data in an expensive Oracle Exadata system and run transforms there; you cleaned it up first on cheaper hardware.

ETL has real advantages:
- **Privacy/compliance**: you can strip PII before it ever lands in the warehouse
- **Source-system protection**: the warehouse never sees the raw shape of the operational database, which can be important for vendor contracts or security boundaries
- **Small warehouse footprint**: only transformed data is stored

Its disadvantages are significant:
- **Raw data is lost**: if your transformation logic is wrong, you have to re-extract from the source (which may be expensive, or the source may not retain history)
- **ETL code is bespoke and hard to test**: Java/Python transformation code outside the warehouse is harder to version, test, and run iteratively than SQL inside the warehouse
- **Brittle**: a change in the source schema breaks the ETL job at the transformation step, often producing an opaque error

### ELT: the modern approach

ELT stands for Extract, Load, Transform. The process order:

1. **Extract**: Pull data from the source — ideally raw, exactly as it came, including columns you don't yet know you need.
2. **Load**: Write the raw data into a landing zone in the warehouse (typically a "raw" or "bronze" schema). No transformation yet.
3. **Transform**: Inside the warehouse, using SQL (via dbt or raw SQL scripts), derive the shapes analysts need.

ELT became dominant when three things converged: cloud warehouses (BigQuery, Snowflake, Redshift) made compute cheap and elastic; dbt made warehouse-internal SQL transformation manageable at scale; and Fivetran/Airbyte/Stitch made extraction a commodity. The raw landing layer is now cheap to store (cloud object storage is near-free) and the transformation layer is fast to run (warehouse compute is parallelized).

ELT advantages:
- **Raw data is preserved**: if the transformation is wrong, re-run the transformation job — the raw data is still there
- **SQL is the transformation language**: easier to read, test, version-control, and run iteratively than bespoke ETL code
- **Iterative development**: analysts can prototype transforms directly against the raw layer without re-extracting
- **Schema evolution is survivable**: if the source adds a column, the raw table gains a new column and downstream models can be updated without re-extracting

ELT disadvantages:
- **PII lands in the warehouse**: if the source contains sensitive data, it enters the warehouse raw — requiring masking or access controls at the raw layer (not before)
- **Warehouse costs raw storage**: raw tables are retained indefinitely, which has a cost
- **Transformation bugs produce stale marts**: if a mart model is wrong, clients see bad data until the model is fixed and re-run

### The layered architecture: raw → staging → mart

Most mature ELT architectures layer the warehouse into zones:

```
Source          Extract+Load          Warehouse
                                      ┌─────────────────────┐
                                      │ Raw / Bronze layer   │
  Postgres  ──extract/load──→         │ (one table per       │
  REST APIs                           │  source table, exact │
  CSV files                           │  copy of source)      │
                                      │          ↓ dbt        │
                                      │ Staging / Silver     │
                                      │ (typed, cleaned,     │
                                      │  deduplicated)       │
                                      │          ↓ dbt        │
                                      │ Mart / Gold layer    │
                                      │ (fact + dimension    │
                                      │  tables, analyst-    │
                                      │  facing)             │
                                      └─────────────────────┘
```

**Raw layer**: Exact copies of source tables as they arrived. No column renaming, no type casting, no filtering. Every column from the source is kept. This layer is append-only or full-refresh; it is the source of truth for re-derivation. Raw tables are typically never directly queried by analysts.

**Staging layer**: Applies minimal, consistent cleaning: rename columns to warehouse conventions (snake_case, consistent suffixes), cast types (string `'2024-01-15'` to `DATE`), deduplicate exact duplicates, parse JSON blobs, add metadata columns (`_loaded_at`, `_source`). One staging model per source table. Staging models are still fairly close to source shape — they haven't been joined or aggregated yet.

**Mart layer**: Business-facing models. Dimensional models (fact + dimension tables), aggregates, report tables. This is what analysts and BI tools query. Mart models join across staging models, compute business logic (completion rate = completions / starts), and produce the shape clients expect. These models change when business requirements change; when they do, they're re-derived from staging, which is derived from raw.

### The modern data stack

"Modern data stack" (MDS) is the industry term for the tool set that enables ELT at scale:

- **Extraction layer**: Fivetran, Airbyte, or Singer connectors for commodity sources; custom Python for proprietary sources
- **Orchestration**: dbt Cloud (if dbt-first), Airflow, Prefect, or Dagster for more complex DAGs
- **Warehouse**: BigQuery, Snowflake, or Redshift (all columnar, all cloud, all support ELT natively)
- **Transformation**: dbt (the de facto standard — SQL models, tests, documentation, lineage)
- **BI / delivery**: Looker, Metabase, Mode, or a custom client report (L10)

For a founding-engineer context at a research company, the practical stack might be: Python extraction scripts + Airflow on a small instance, raw/staging/mart layers in BigQuery, dbt for transforms, and a custom client report generated from mart tables.

---

## The Workflow

**Step 1: Inventory your sources.**

For each source, note: connection method (Postgres, REST API, CSV), volume (rows/day), change pattern (append-only, update-in-place, delete+reinsert), PII presence, and latency requirement (nightly is fine? Or do analysts need hourly?).

**Step 2: Build the extraction job.**

For a Postgres source, the extraction query is typically:
```python
# Incremental extract: new rows since last run
watermark = get_last_watermark('completions')  # e.g., '2024-01-15 00:00:00'
rows = pg.execute("""
    SELECT *
    FROM completions
    WHERE updated_at > %(watermark)s
    ORDER BY updated_at
""", {'watermark': watermark})
```

**Step 3: Load to raw layer.**

Write the extracted rows as-is to the raw table. Use INSERT for append-only sources, or MERGE/UPSERT for sources where records are updated.

**Step 4: Build staging models in dbt.**

```sql
-- models/staging/stg_completions.sql
SELECT
    id AS completion_id,
    respondent_id,
    survey_id,
    CAST(started_at AS TIMESTAMP) AS started_at,
    CAST(completed_at AS TIMESTAMP) AS completed_at,
    CAST(duration_seconds AS INTEGER) AS duration_seconds,
    device_type,
    _loaded_at
FROM {{ source('raw', 'completions') }}
WHERE completed_at IS NOT NULL  -- exclude abandoned sessions
```

**Step 5: Build mart models.**

```sql
-- models/marts/fact_completions.sql
SELECT
    c.completion_id,
    c.completed_at,
    d.date_id,
    d.year, d.quarter, d.month, d.week,
    r.respondent_id,
    r.country, r.age_bucket, r.gender,
    s.survey_id, s.panel_id, s.wave_number,
    c.duration_seconds
FROM {{ ref('stg_completions') }} c
JOIN {{ ref('dim_date') }} d ON d.date_day = DATE(c.completed_at)
JOIN {{ ref('dim_respondent') }} r ON r.respondent_id = c.respondent_id
JOIN {{ ref('dim_survey') }} s ON s.survey_id = c.survey_id
```

**Step 6: Schedule and monitor.**

Orchestrate the extraction → load → dbt run sequence. Set alerts for failures. Track freshness of the mart layer.

---

## Produce the Artifact

Write an ELT pipeline design document covering:

1. **Source inventory**: list two sources (e.g., Postgres `completions` table and a REST API for panel metadata), their update patterns, volumes, and any PII columns.
2. **Extraction design**: for each source, the extraction query or API call, the watermark strategy, and the target raw table schema.
3. **Staging model**: write the dbt SQL for one staging model, showing type casts, column renames, and any deduplication.
4. **Layer diagram**: a simple ASCII or drawn diagram showing raw → staging → mart flow.
5. **What happens on failure**: if the extraction job fails halfway through, what state is the system in? What happens on the next run? Is any data lost or duplicated?

---

## Pitfalls

**Pitfall 1: Skipping the raw layer and writing transformed data directly.**

The raw layer is your safety net. If you transform before storing, a bug in your transformation logic means you must re-extract from the source — which may be unavailable, expensive, or rate-limited. The raw layer costs almost nothing in a cloud warehouse and saves enormous pain.

---

**Pitfall 2: One monolithic pipeline script instead of layers.**

A single Python script that extracts, transforms, and loads in one function is impossible to debug, impossible to rerun partially, and impossible to test. The layered architecture (raw, staging, mart) exists specifically so that when something breaks, you can identify which layer has the problem and re-run from there.

---

**Pitfall 3: Not handling schema evolution.**

Sources change their schemas. A new column appears, a column is renamed, a type changes from integer to string. If your extraction job has a hardcoded column list, it breaks or silently misses the new column. Best practice: `SELECT *` into the raw layer (or use a wide schema with JSON for unexpected columns), and let the staging model explicitly select and cast what it needs.

---

**Pitfall 4: Treating dbt as optional "nice to have."**

dbt is the version-control, testing, documentation, and dependency-management layer for your transformation code. Without it, transformation logic lives in ad-hoc SQL scripts with no tests, no documentation, and no dependency tracking. A team of two can manage this for six months; after that, it becomes a maintenance liability.

---

**Pitfall 5: PII in the raw layer with no access controls.**

If you land raw Postgres data that includes email addresses, phone numbers, or other PII into the warehouse, the raw layer now contains PII. This is not automatically wrong (ELT requires it), but it requires that the raw layer is access-controlled — only the pipeline service account and a DBA can read it, not every analyst. The staging model is where you apply masking or pseudonymization before data becomes broadly accessible.

---

## Terms Used

- **ETL**: Extract, Transform, Load — traditional pattern where transformation happens before loading into the warehouse.
- **ELT**: Extract, Load, Transform — modern pattern where raw data lands first, transformation happens inside the warehouse.
- **Raw layer**: First landing zone in the warehouse; exact copy of source data, no transformation applied.
- **Staging layer**: Cleaned and typed version of source data; one model per source table; minimal business logic.
- **Mart layer**: Business-facing tables shaped for analytical queries; fact and dimension tables; analyst-facing.
- **dbt**: Data build tool — manages SQL transformation models as a version-controlled, tested DAG.
- **Watermark**: A bookmark (typically the max `updated_at`) that marks the point in the source data that was last extracted.
- **Idempotency**: The pipeline can be re-run with the same parameters and produce the same result without creating duplicates.

---

## Going Deeper

**Read:** The dbt documentation's "Best Practices" guide, especially the section on project structure (raw/staging/mart convention) and model materialization.

**Explore:** Airbyte's connector catalog — even if you don't use Airbyte, understanding what extraction connectors handle (schema detection, incremental sync, normalization) helps you build better custom extractors.

**Practice:** Set up a local dbt project with DuckDB (zero infrastructure, free) and model a small dataset through raw → staging → mart layers. Run `dbt test` and watch what breaks.

**Bridge to L03 — Dimensional Modeling:**

You now know how data flows from source to warehouse (ELT) and how it's organized in layers (raw, staging, mart). The next question is: what shape should the mart layer actually be in? The mart is where analysts run queries, and the shape that makes analytical queries fast and intuitive is the dimensional model — facts and dimensions arranged in a star schema. L03 teaches you how to design that shape from a business question.
