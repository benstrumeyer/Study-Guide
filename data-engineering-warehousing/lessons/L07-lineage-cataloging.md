# L07 — Data Lineage, Cataloging & Governance

> **Knowing where every field came from**: lineage turns "the number is wrong" into "this specific upstream table changed on Tuesday" — and the catalog makes the warehouse usable by non-engineers.

**Tier:** Advanced · **Lesson handle:** Walk a lineage graph from a broken metric back to its source; write a catalog entry for one mart table; and define a PII classification policy for a panel data warehouse.

---

## Intuition

The client report shows that the 18–34 completion count for panel X dropped 12% last Tuesday. You open the warehouse. The `fact_completions` table shows the drop. Where did it come from? You check the staging model — the drop is there too. You check the raw table — the rows are missing from the raw extract on Tuesday. You check the Postgres source — the rows are there. The extraction pipeline ran on Tuesday, but a bug in the watermark query skipped a 3-hour window in the afternoon.

You found the root cause in 10 minutes because you could trace the lineage: `client_report → fact_completions → stg_completions → raw.completions → postgres.completions`. Without that trace, you'd be guessing. Lineage is the difference between a 10-minute diagnosis and a 3-hour archaeology expedition.

---

## What's Actually Happening

### What lineage means

**Table-level lineage**: which tables were used to produce which other tables. dbt provides this out of the box — its DAG graph shows that `fact_completions` depends on `stg_completions` and `dim_respondent`, which depend on `raw.completions` and `raw.respondents`. This is sufficient for most diagnoses.

**Column-level lineage**: which specific columns from which upstream tables produced each column in a downstream table. More granular and more powerful: "where did the `country` column in `fact_completions` come from?" — it came from `stg_completions.country`, which came from `raw.completions.ip_country`, which came from `postgres.completions.ip_country`.

Column-level lineage requires tooling beyond basic dbt: tools like dbt's column-level lineage (added in dbt 1.6+), OpenLineage, DataHub, or Marquez can parse SQL models and extract column-level dependencies.

**Cross-system lineage**: lineage that spans system boundaries — from the BI tool back through the warehouse back through the pipeline back to the source system. A full lineage graph lets you answer: "which Looker dashboard fields are downstream of this Postgres column?" This is the gold standard and requires dedicated tools.

### The dbt lineage graph

dbt generates a DAG of all your models automatically. Access it via:
- `dbt docs generate && dbt docs serve` — a local web UI showing the full graph
- dbt Cloud's UI — the same graph, hosted

The lineage graph is queryable: "which models depend on `stg_completions`?" returns all downstream models. This makes impact analysis fast: before you change a staging model, you can see everything that will be affected.

```bash
# dbt CLI: list all models downstream of stg_completions
dbt ls --select stg_completions+
```

### Using lineage for root cause diagnosis

A structured lineage walk for "the completions count dropped by 12% on Tuesday":

1. **Start at the metric**: the client report's completion count is 12% lower for Tuesday.
2. **Check the mart**: `SELECT COUNT(*) FROM fact_completions WHERE DATE(completed_at) = '2024-01-16'` — confirms 12% drop. The problem is in or before the mart.
3. **Go up one level**: check `stg_completions` for the same date. If the drop is here too, the staging model is not the cause; go upstream. If staging is correct and the mart is wrong, the mart model has a bug.
4. **Check the raw layer**: same query on `raw.completions`. If the drop is here, the extraction pipeline failed to capture those rows. If raw is correct and staging is wrong, the staging model has a bug.
5. **Check the source**: query Postgres directly for the same date. If the rows exist in Postgres and not in raw, the pipeline missed them. If the rows don't exist in Postgres either, the source system has the problem.

This structured walk — client report → mart → staging → raw → source — is only possible if you know the lineage. If your pipeline is a black box, step 3 through 5 require reading code, not running queries.

```mermaid
flowchart TD
    A["Client report shows<br/>wrong metric"] --> B{"fact_completions<br/>wrong for that date?"}
    B -- No --> Z["Bug is in the report<br/>query itself"]
    B -- Yes --> C{"stg_completions<br/>wrong for same date?"}
    C -- No, staging correct --> Y["Bug is in the<br/>mart model"]
    C -- Yes --> D{"raw.completions<br/>wrong for same date?"}
    D -- No, raw correct --> X["Bug is in the<br/>staging model"]
    D -- Yes --> E{"Postgres source<br/>wrong for same date?"}
    E -- No, source correct --> W["Bug is in the<br/>extraction pipeline"]
    E -- Yes --> V["Bug is in the<br/>source system itself"]
```
*The lineage walk as a decision procedure — each layer either clears itself or hands the problem upstream.*

### The data catalog

A data catalog is a searchable, human-readable index of data assets — tables, columns, models, dashboards — with enough context for a non-engineer to understand what they're looking at.

A good catalog entry for a table includes:
- **Table name and description**: "Fact table of completed survey sessions. One row per completed survey per respondent. Excludes partial completions."
- **Owner**: who is responsible for this table's accuracy
- **Update frequency**: "Updated daily at 6 AM UTC via the completions pipeline"
- **Data freshness SLA**: "Guaranteed fresh within 2 hours of scheduled update time"
- **Column descriptions**: for every column, a plain-English description of what it represents
- **Usage notes**: "For completion rate, join to `fact_survey_starts` on `(respondent_id, survey_id)`. Do not divide `fact_completions` rows by `fact_survey_starts` rows directly — see `rpt_completion_rates` for the pre-computed version."
- **Sample queries**: 2–3 common queries to get started
- **Known issues**: "Due to device type detection limitations, approximately 3% of mobile completions are classified as 'desktop'. See issue #342."

dbt generates catalog documentation from YAML configs:
```yaml
# models/marts/schema.yml
models:
  - name: fact_completions
    description: >
      Fact table of completed survey sessions. One row per completed survey
      per respondent. Excludes partial completions and test respondents.
      Updated daily at 6 AM UTC.
    columns:
      - name: completion_id
        description: Unique identifier for this completion event. Surrogate key.
      - name: duration_seconds
        description: >
          Time from survey start to completion in seconds.
          NULL for completions where timing data was unavailable (approximately 0.5% of rows).
```

`dbt docs generate` produces a full catalog site from these YAML files.

### PII classification and governance

A panel company handles personal data. Governance is not a nice-to-have; it is a regulatory requirement (GDPR, CCPA) and a client trust requirement.

**PII classification at the column level**:

| Category | Examples | Treatment |
|----------|----------|-----------|
| Direct identifier | email, phone, name, national ID | Never in warehouse mart layer; masked or pseudonymized in staging |
| Quasi-identifier | IP address, device fingerprint, zip code | Hashed or generalized (zip → state) in staging |
| Sensitive attribute | age, gender, race, health status | Accessible only to approved users; logged on access |
| Non-PII | completion count, duration, device_type, country | Unrestricted |

Implement this in the transformation layer:
```sql
-- staging/stg_respondents.sql
SELECT
    -- pseudonymize the natural ID
    SHA256(CONCAT(respondent_id::TEXT, '{{ var("pii_salt") }}')) AS respondent_key,
    -- generalize zip to state
    LEFT(zip_code, 2) AS state_prefix,
    -- keep non-PII
    country,
    age_bucket,  -- already bucketed; fine
    gender,
    language,
    panel_tenure_days
    -- email and phone are NOT selected: they stay in raw, access-controlled
FROM {{ source('raw', 'respondents') }}
```

**Access control architecture**:
- Raw layer: service accounts only (the pipeline service account and DBAs)
- Staging layer: data engineers and senior analysts
- Mart layer: all analysts and BI tools
- PII columns even in mart: explicit row-level security or column-level masking (BigQuery and Snowflake both support column masking policies)

**Retention policies**: Raw layer data older than N months is deleted (or moved to cold storage). dbt models don't help here; this requires scheduled deletion jobs or table expiration policies. BigQuery has table-level partition expiration; Snowflake has data retention policies.

**Right to erasure (GDPR)**: When a respondent requests deletion, you must remove their data from the raw layer, the staging layer, and the mart layer. This is operationally complex in an append-only warehouse — you can't DELETE from a columnar table efficiently. Common approaches:
- Pseudonymize at staging so the mart never contains the original respondent ID; deletion means updating the pseudonymization lookup table
- Store deletable records in a "deletion log" and filter them out in the staging model (`WHERE respondent_id NOT IN (SELECT respondent_id FROM deletion_requests)`)
- Accept that full deletion from columnar storage requires a table rewrite (expensive; schedule quarterly)

---

## The Workflow

**Step 1: Build the dbt lineage graph.**

Run `dbt docs generate` and open the DAG UI. Verify that every mart model has a complete lineage chain back to a source. If any model has a gap (depends on a raw table that's not documented as a source), document it.

**Step 2: Write column descriptions for mart tables.**

For every mart table, write a YAML description of each column. Prioritize columns that are: frequently used in queries, potentially ambiguous, or have known data quality caveats.

**Step 3: Classify columns by PII sensitivity.**

Audit every column in every table. Assign a sensitivity level (none, quasi-identifier, sensitive, direct identifier). Document the classification in the catalog. Apply transformations in the staging layer for any column that should not reach the mart in its original form.

**Step 4: Set up access controls.**

Grant schema-level permissions by role. In BigQuery: dataset-level IAM. In Snowflake: role-based access control (RBAC). In both: apply column masking policies for sensitive-but-needed columns (e.g., respondent_age that analysts need to see bucketed but not raw).

**Step 5: Define and document SLAs.**

For each mart table, document: update schedule, freshness SLA (maximum acceptable lag), completeness SLA (minimum acceptable row count), and contact for issues.

---

## Produce the Artifact

1. **Lineage walk**: a client metric is wrong. Walk through the lineage diagram for `fact_completions`, checking at each layer (mart, staging, raw, source) whether the problem is present. At which layer would each of these root causes first appear?
   - Extraction pipeline had a 3-hour gap in Tuesday's run
   - The staging deduplication logic has a bug that drops one respondent's data
   - The mart join to `dim_respondent` silently drops rows for respondents not in the dimension (a LEFT JOIN vs. INNER JOIN bug)

2. **Catalog entry**: Write a complete dbt YAML catalog entry for `fact_completions` — table description, owner, update schedule, freshness SLA, and at least 6 column descriptions including `completion_id`, `respondent_id`, `duration_seconds`, and `device_type`.

3. **PII policy**: list the columns in a hypothetical `raw.respondents` table and classify each as: not_null PII, quasi-identifier, sensitive, or non-PII. Write the staging SELECT that appropriately handles each classification.

---

## Pitfalls

**Pitfall 1: Lineage that stops at system boundaries.**

dbt lineage covers the transformation layer. But what about the extraction step? If a Fivetran connector or a custom Python script loads data into the raw table, that step is invisible to dbt's lineage graph. Document it explicitly in the source YAML, or use an OpenLineage emitter in the extraction job so the lineage graph spans the full pipeline.

---

**Pitfall 2: A catalog that drifts stale.**

A catalog that was accurate 6 months ago and hasn't been updated since is worse than no catalog — it misleads analysts. Build catalog documentation into the code review process: when a dbt model changes, the YAML description must be updated as part of the PR.

---

**Pitfall 3: PII reaching the mart because it's "just for internal use."**

"We won't expose this to clients" is not a GDPR legal basis. PII in the mart layer creates risk regardless of who queries it. Apply pseudonymization in staging as a structural control, not a policy aspiration.

---

**Pitfall 4: No owner assigned to data assets.**

A table with no documented owner has no one who is responsible when it breaks. Every table in the catalog should have a named owner (a person or team) who is alerted when quality tests fail and who is responsible for the documentation staying accurate.

---

## Terms Used

- **Table-level lineage**: Which tables depend on which other tables in the pipeline DAG.
- **Column-level lineage**: Which specific columns in upstream tables produced each column in a downstream table.
- **Data catalog**: A searchable index of data assets with descriptions, owners, and metadata for non-engineer users.
- **PII (Personally Identifiable Information)**: Data that can identify an individual, either directly or in combination with other data.
- **Pseudonymization**: Replacing a direct identifier with a reversible or irreversible hash, so the data can be used analytically but is not directly tied to the individual.
- **Right to erasure**: The GDPR right for an individual to request that their personal data be deleted from all systems.
- **Column masking**: A warehouse feature that shows different values to different users based on their role (e.g., analysts see `XXX-XXXX` while DBAs see the full phone number).

---

## Going Deeper

**Read:** DataHub's documentation on "Data Lineage" — shows how cross-system lineage (source → pipeline → warehouse → BI tool) can be assembled from OpenLineage events.

**Read:** GDPR Article 17 (right to erasure) and Article 25 (data protection by design) — two minutes of reading that makes the engineering implications concrete.

**Practice:** Run `dbt docs generate` on a project with at least 5 models and use the lineage graph to answer: "if I drop the `stg_respondents` model, which downstream models break?"

**Bridge to L08 — Warehouses & Query Engines:**

You now know how to fill the warehouse, test what's in it, and document where it came from. L08 goes inside the warehouse itself: why columnar storage makes analytical queries fast, how BigQuery and Snowflake differ in their architecture and cost model, and how to diagnose and fix a slow or expensive warehouse query.
