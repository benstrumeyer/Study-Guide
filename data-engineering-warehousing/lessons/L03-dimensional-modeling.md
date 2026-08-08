# L03 — Dimensional Modeling: Facts, Dimensions, Star & Snowflake

> **The analytical schema idiom**: separate what happened (facts) from what it was about (dimensions) — then arrange them so any slice-and-dice query is a single join away.

**Tier:** Novice · **Lesson handle:** Design a complete star schema for a survey panel delivery system — at least one fact table and four dimension tables, with explicit grain, foreign keys, and the analytical query it enables.

---

## Intuition

You have a million survey completion records. A client asks: "Give me completions by country, by age bracket, by survey wave, and by device type, for the last quarter." On the OLTP schema this requires five joins across six tables. On a well-designed dimensional model it's one or two joins and a GROUP BY.

Dimensional modeling (introduced by Ralph Kimball in *The Data Warehouse Toolkit*) is the answer to the question "how do I arrange data so that any slice-and-dice analytical query is trivial to write and fast to run?" The insight is simple: analytical questions always have two parts — *what happened* (the measurement) and *in what context* (the dimensions). Separate those two parts into two kinds of tables, and you get a shape that serves virtually any analytical query efficiently.

---

## What's Actually Happening

### Fact tables: things that happened

A **fact table** records events or measurements. One row = one thing that happened at a specific grain.

**Grain** is the most important concept in dimensional modeling. It is the precise definition of what one row represents. The grain of `fact_completions` might be: *one completed survey response per respondent per survey, with one row per completion event*. The grain must be stated explicitly before you start designing columns. If you mix two different grains in one table (e.g., completion events and start events), every query becomes ambiguous.

A fact table contains:
- **Foreign keys** to dimension tables (all context lives in dimensions, not the fact table)
- **Degenerate dimensions**: low-cardinality context that doesn't need its own dimension table (e.g., `device_type` VARCHAR, `is_mobile` BOOLEAN)
- **Numeric measures**: the things you aggregate (duration_seconds, quota_count, revenue_cents)
- **The grain timestamp**: when the event happened

Fact tables are typically:
- **Tall**: millions or billions of rows
- **Narrow**: 10–30 columns, mostly keys and measures
- **Append-only or insert-heavy**: events are recorded, not updated

### Dimension tables: context for what happened

A **dimension table** describes an entity that participated in or characterized an event. Dimension tables answer the "who, what, where, when, which" questions.

Examples for a survey platform:
- `dim_respondent`: respondent_id, country, region, age_bucket, gender, panel_tenure_days, language
- `dim_survey`: survey_id, panel_id, client_id, wave_number, survey_length_category, topic_vertical
- `dim_date`: date_id, date_day, year, quarter, month, week_of_year, day_of_week, is_weekend, is_holiday
- `dim_panel`: panel_id, client_name, panel_type, target_n, launch_date, methodology

Dimension tables are:
- **Short**: hundreds to millions of rows (much fewer than fact tables)
- **Wide**: many columns, all descriptive attributes
- **Denormalized**: the respondent's country is stored directly on `dim_respondent`, not in a separate geography table linked by FK (that's the snowflake schema; more on that below)
- **Updated in place or via SCD**: when a respondent changes country, you update the row (SCD Type 1) or add a new row with validity dates (SCD Type 2)

### The star schema

Arrange one fact table with foreign keys pointing outward to denormalized dimension tables. From above, the structure looks like a star:

```
                    dim_date
                    (date_id PK)
                         |
                         |
 dim_respondent ──── fact_completions ──── dim_survey
 (respondent_id PK)   (completion_id PK)    (survey_id PK)
                      (date_id FK)
                      (respondent_id FK)     dim_panel
                      (survey_id FK)    ──── (panel_id PK)
                      (panel_id FK)
                      duration_seconds
                      is_qualified
```

A query that answers "completions by country by month" is:
```sql
SELECT
    r.country,
    d.year,
    d.month,
    COUNT(*) AS completions,
    AVG(f.duration_seconds) AS avg_duration
FROM fact_completions f
JOIN dim_respondent r ON f.respondent_id = r.respondent_id
JOIN dim_date d ON f.date_id = d.date_id
GROUP BY r.country, d.year, d.month
ORDER BY d.year, d.month, r.country;
```

Two joins, one aggregation. No subqueries, no recursive joins, no complex CTEs. This is the payoff of dimensional modeling.

### The snowflake schema: when to normalize dimensions

A **snowflake schema** normalizes dimensions further. Instead of `dim_respondent` storing `country` and `region` as strings, it stores a `country_id` FK pointing to a `dim_country` table, which stores a `region_id` FK pointing to a `dim_region` table.

Advantages of snowflake:
- Less storage (country name stored once, not once per respondent)
- Easier to update the country hierarchy without changing respondent records
- Natural for dimensions that are genuinely hierarchical (geography, product category tree)

Disadvantages:
- Every query across the hierarchy adds joins (country → region → market requires three joins on top of the fact join)
- More complex to understand and maintain
- Most columnar warehouses are fast enough that the star schema's storage overhead is not meaningful

**When to use snowflake**: when a dimension has a genuine, deep hierarchy (4+ levels) that is updated frequently (e.g., a product category tree), or when storage costs are meaningful and the dimension is very large. For most research/panel contexts, the star schema wins.

### Slowly changing dimensions (SCDs)

Dimensions change over time. A respondent changes country. A panel changes client. A survey wave is extended. How you handle this determines whether historical analysis is correct.

**SCD Type 1 — Overwrite**: Update the existing row. Simple. Loses history. The fact table row will forever reflect the *current* country, not the country at the time of the completion. Wrong for any historical analysis that cares about the attribute at the time of the event.

```sql
-- SCD Type 1: overwrite in place, no history kept
UPDATE dim_respondent
SET country = 'CA'
WHERE respondent_id = 98765;
```

**SCD Type 2 — Add a new row with validity dates**: When an attribute changes, expire the current row (`valid_to = today`) and add a new row (`valid_from = today`, `valid_to = NULL`). The fact table's FK always points to a specific version of the dimension. Historical analysis is correct because the completion's FK points to the row that was valid at the time.

```sql
-- SCD Type 2 dim_respondent
respondent_key   BIGINT PRIMARY KEY  -- surrogate key
respondent_id    VARCHAR             -- natural/source key
country          VARCHAR
valid_from       DATE
valid_to         DATE                -- NULL means current
is_current       BOOLEAN
```

**SCD Type 2 fact join:**
```sql
FROM fact_completions f
JOIN dim_respondent r
    ON f.respondent_id = r.respondent_id
    AND f.completed_at BETWEEN r.valid_from AND COALESCE(r.valid_to, '9999-12-31')
```

**SCD Type 3 — Add a "previous value" column**: Add `previous_country` to the dimension. Stores one level of history. Works for specific "current vs. previous" comparisons but doesn't scale to arbitrary history. Rarely the right choice.

For most panel contexts: SCD Type 2 on demographic attributes that affect quota calculations; SCD Type 1 on contact/preference attributes that are always meant to reflect current state.

### The date dimension: build it once, use it everywhere

Every analytical warehouse should have a `dim_date` table. Generate one row per calendar day, from the earliest possible event date to a few years in the future:

```sql
date_id          INTEGER PRIMARY KEY  -- YYYYMMDD as integer, e.g. 20240115
date_day         DATE
year             INTEGER
quarter          INTEGER  -- 1-4
month            INTEGER  -- 1-12
week_of_year     INTEGER
day_of_week      INTEGER  -- 1=Monday, 7=Sunday
day_name         VARCHAR  -- 'Monday'
month_name       VARCHAR  -- 'January'
is_weekend       BOOLEAN
is_us_holiday    BOOLEAN
fiscal_year      INTEGER  -- if your company has a non-calendar fiscal year
fiscal_quarter   INTEGER
```

Joining on `date_id` (an integer) is faster than truncating timestamps in the query. Computed attributes (is_weekend, fiscal_quarter) are stored in the table rather than computed in every query.

---

## The Workflow

**Step 1: Start with the business question.**

Before designing any tables, write down three analytical queries the business needs to answer. The grain of the fact table is defined by the most granular event those queries need.

Example questions:
- "How many completions per panel per survey wave, broken down by country and age bracket?"
- "What is the average completion rate (completions / starts) by device type by month?"
- "Which respondents have completed fewer than 3 surveys in the last 90 days and are eligible for re-contact?"

**Step 2: Define the grain.**

The grain of `fact_completions` = "one completed survey session per respondent per survey." One row = one completion. This means:
- A respondent who completes 3 surveys = 3 rows
- A survey with 500 completions = 500 rows
- Partial completions (started but not finished) = NOT in this table (they go in `fact_survey_starts`)

**Step 3: Identify the dimensions.**

For each business question, identify what context is needed. Each unique entity type becomes a dimension table:
- Respondent (who completed)
- Survey (which survey was completed)
- Date (when)
- Panel (which panel the survey belongs to)

**Step 4: Design dimension tables.**

For each dimension: write the natural key (source system ID), decide on surrogate key (use a surrogate key if you need SCD Type 2), list all descriptive attributes, decide SCD type for each attribute.

**Step 5: Design the fact table.**

FKs to all dimensions + numeric measures + grain timestamp. No descriptive text (that goes in dimensions). No computed ratios (completion rate = completions/starts; this requires two fact rows, not a ratio column).

**Step 6: Validate against the business questions.**

For each business question, write the SQL query against your schema. If it requires more than 3 joins, consider whether you're missing a dimension or need to denormalize further.

---

## Produce the Artifact

Design a complete star schema for a panel delivery system:

**Required tables:**
- `fact_completions` — grain: one completion per respondent per survey
- `fact_survey_starts` — grain: one session start per respondent per survey (different grain from completions!)
- `dim_respondent` — with at least 8 columns; note which are SCD Type 1 vs. Type 2
- `dim_survey` — include wave number, panel FK, methodology type
- `dim_panel` — include client name, target N, panel type
- `dim_date` — at least 10 columns

For each table, write: the CREATE TABLE DDL (or a column list with types), the grain statement for fact tables, and the SCD type for each dimension attribute.

Then write this query against your schema:
```
"Completion rate (completions / starts) by panel, by country, for Q1 of this year,
 filtered to respondents age 25-34."
```

If it needs more than 3 joins, revise your schema.

---

## Pitfalls

**Pitfall 1: Mixing grains in one fact table.**

Putting survey starts AND completions in the same fact table with an `event_type` column. Every aggregation now requires a WHERE clause (`WHERE event_type = 'completion'`), analysts forget it, and counts are wrong. Keep grains separate. A completion rate query joins `fact_completions` to `fact_survey_starts` on respondent + survey.

---

**Pitfall 2: Putting measures in dimension tables.**

Storing `total_completions_to_date` on `dim_respondent`. This is a measure that changes daily; it belongs in a fact aggregate or a daily snapshot fact table, not a dimension. Dimension attributes are descriptive and relatively static.

---

**Pitfall 3: Skipping the surrogate key when you need SCD Type 2.**

If you use the natural key (respondent_id from the source system) as your dimension PK, you can only have one row per respondent. SCD Type 2 requires a surrogate key (a system-generated integer) so that multiple versions of the same respondent can coexist with different valid dates.

---

**Pitfall 4: Too much snowflaking.**

Normalizing country out of `dim_respondent` into `dim_country`, then normalizing region out of `dim_country` into `dim_region`. Now every query that needs country AND region needs an extra two joins. In a columnar warehouse with pre-computed statistics, this rarely pays off. Start with a star schema and snowflake only when you have a specific reason.

---

**Pitfall 5: No conformed dimensions.**

Building `dim_date` separately for each mart (one for completions, one for panel ops, one for billing). Now a query that joins across marts gets ambiguous results because the date definitions diverge. One `dim_date`, shared across all marts. Same for `dim_respondent` if respondents appear in multiple fact tables.

---

## Terms Used

- **Fact table**: Table recording events or measurements at a defined grain; contains FKs to dimensions and numeric measures.
- **Dimension table**: Table describing entities (respondent, survey, date, panel) with descriptive attributes.
- **Grain**: The precise definition of what one row in a fact table represents.
- **Star schema**: One fact table surrounded by denormalized dimension tables.
- **Snowflake schema**: Dimensions are normalized into sub-dimensions, adding joins but reducing redundancy.
- **SCD Type 1**: Overwrite dimension attributes on change. Loses history.
- **SCD Type 2**: Add a new row on change with validity dates. Preserves full history.
- **Surrogate key**: System-generated PK for a dimension, distinct from the natural (source-system) key. Required for SCD Type 2.
- **Conformed dimension**: A dimension table shared across multiple fact tables, ensuring consistent definitions.
- **Degenerate dimension**: A low-cardinality attribute stored directly on the fact table (not in a separate dimension table).

---

## Going Deeper

**Read:** Ralph Kimball & Margy Ross, *The Data Warehouse Toolkit* (3rd ed.) — Chapters 1 and 2 are the canonical source for everything in this lesson. Chapter 3 covers retail-specific examples but the patterns transfer directly to research/panel contexts.

**Practice:** Take the OLTP schema from L01 and translate it into a full star schema in SQL DDL. Compare the analytical query from L01 on both schemas.

**Bridge to L04 — Building Batch Ingestion Pipelines:**

You now know what shape the warehouse should be in. The next question is the operational one: how do you reliably fill it? The extraction and loading step — the batch ingestion pipeline — is where most production data engineering time is actually spent. L04 covers the mechanics of incremental extraction, idempotent loading, and handling the failure modes that make production pipelines hard.
