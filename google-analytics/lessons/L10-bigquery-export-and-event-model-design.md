# The Raw Truth: BigQuery Export and Designing the Event Model
> **Ground truth, not approximations**: BigQuery gives you the unsampled, unrounded rows the GA4 UI is built on — and a governed tracking plan is the contract that keeps those rows trustworthy.

**Tier:** Master  ·  **Lesson handle:** Connect BigQuery export, write a query that UNNESTs event_params to reconstruct a funnel from raw rows, reconcile it against the GA4 UI, and publish a one-page tracking plan (event names, params, scopes, key events) that the whole org commits to.

---

## Intuition

Imagine a newspaper that publishes a summary every morning. The summary is useful — headlines, totals, percentages — but it is not the raw reporting notes. A journalist trimmed things for space. A sub-editor rounded numbers. Some stories got cut because they were too niche to mention. If you want to know exactly what happened, you go to the notes.

The GA4 UI is the newspaper. BigQuery is the reporter's notebook.

Every number the UI shows you — sessions, conversions, funnel drop-off — is computed from rows stored in BigQuery. The UI applies sampling when the dataset is large, collapses low-traffic dimensions under "(other)" due to cardinality limits, and rounds fractional values. When a stakeholder asks "why does our funnel report say 1,240 checkouts but our order system says 1,198?", the answer lives in BigQuery, not in the Explorations panel.

The schema is not a flat table. It is a **nested, repeated** structure: one row per event, with a bag of parameters inside each row represented as an array of key-value structs. You cannot query it like a spreadsheet. You have to learn to reach inside the bag — that is what `UNNEST` is for.

Once you can query the raw data, the next question is: how do you keep those rows reliable over time as a product grows, engineers change, and marketing adds campaigns? The answer is a **governed tracking plan** — a written contract that specifies every event name, every parameter, its expected type, its scope, and which ones are key events (conversions). Without it, the schema drifts. Two engineers independently add `add_to_cart` and `addToCart` and suddenly no query is trustworthy.

This lesson teaches both skills: reading the raw truth, and writing the contract that protects it.

---

## What's Actually Happening

### The export pipeline

When you link a GA4 property to BigQuery (via Admin → BigQuery Links), Google begins copying event data into a BigQuery dataset in your GCP project. The export is not a one-time dump — it is continuous and produces a family of tables.

**Five table types exist in the export dataset:**

| Table pattern | When it exists | What it contains |
|---|---|---|
| `events_YYYYMMDD` | After daily processing completes (typically next morning, UTC) | All events for that date; complete, permanent |
| `events_intraday_YYYYMMDD` | During the current day, if streaming export is enabled | Events as they arrive, within minutes; **deleted** once the daily table is finalized |
| `events_fresh_YYYYMMDD` | GA4 360 eligible properties only | A fresher version of the daily table, delivered sooner |
| `pseudonymous_users_YYYYMMDD` | If user export is enabled | One row per `user_pseudo_id`; updated on change |
| `users_YYYYMMDD` | If user export is enabled and `user_id` is set | One row per authenticated `user_id` |

For most analysis, you work with `events_YYYYMMDD`. For same-day monitoring or debugging, you query `events_intraday_YYYYMMDD` — but you must know that three fields are **never populated** in intraday tables: `traffic_source`, `user_ltv`, and `is_active_user`. Any query that depends on those fields will silently return nulls until the daily table is written.

**Export limits — verify current docs for exact figures:** Standard GA4 properties have a daily batch export ceiling (widely cited as 1 million events/day at the time of writing — check the [current setup docs](https://support.google.com/analytics/answer/9823238)). If a property consistently exceeds this ceiling, Google pauses the export and does **not** backfill the missed days. GA4 360 properties have dramatically higher limits and gain access to the Fresh Daily export option. Streaming export (intraday) has no event count cap on standard properties, but streaming ingestion into BigQuery carries a per-GB cost; daily batch ingestion is free beyond storage. Check current GCP pricing before enabling streaming at scale.

### The nested schema

Each row in `events_YYYYMMDD` represents one event fired by one user. The top-level columns are flat: `event_name`, `event_date`, `event_timestamp` (in microseconds, UTC), `user_pseudo_id`, `user_id` (if set), `device.*`, `geo.*`, `app_info.*`, `stream_id`, `platform`. Then come the **nested repeated** columns:

- **`event_params`** — an ARRAY of STRUCT `{key STRING, value RECORD {string_value, int_value, float_value, double_value}}`. Every parameter attached to the event lives here, including GA4's automatic ones (`page_location`, `session_id`, `engagement_time_msec`, `page_referrer`, etc.) and your custom ones.
- **`user_properties`** — same ARRAY-of-STRUCT shape, for user-scoped custom dimensions.
- **`items`** — an ARRAY of item-scope STRUCTs for ecommerce events, with fields like `item_id`, `item_name`, `price`, `quantity`, `item_brand`, etc.

Because a parameter value can be a string, integer, float, or double, the `value` RECORD has four sub-fields — one per type — and the rest are null. When you extract a parameter, you must decide which sub-field to read (or use `COALESCE` to handle all of them).

### UNNEST: reaching into the bag

Standard SQL cannot filter or project on array elements directly. `UNNEST` unpacks an array into a derived table of rows, which you then join back against the outer row using a cross join (the default when you list it in `FROM`). The most common pattern for extracting a single parameter value uses a correlated subquery:

```sql
(
  SELECT value.string_value
  FROM UNNEST(event_params)
  WHERE key = 'page_location'
) AS page_location
```

This "reach into the bag and pull out one item" pattern is the core idiom of GA4 BigQuery work. You will write it dozens of times.

### How the UI diverges from the raw data

Understanding the gap between the UI number and the BigQuery number is the whole point of dropping to raw data:

- **Sampling** — Explorations apply sampling when the event volume is high and the date range is large. The raw tables are never sampled; you compute on every row.
- **Cardinality thresholds** — Dimensions with too many distinct values get bucketed as `(other)` in reports. In BigQuery, you see every value.
- **Metric rounding** — Session and user counts in the UI are rounded. Row counts in BigQuery are exact integers.
- **Attribution** — The UI applies the property's attribution model when crediting sessions and sources. In BigQuery you see the raw `traffic_source` attached to each event; you have to reconstruct attribution logic yourself.
- **Conversion counting** — The UI applies your chosen counting method (once per session vs. every event). In BigQuery you see every raw event; you apply the counting rule in SQL.

This is not a bug in GA4. It is a deliberate split: the UI optimizes for speed and accessibility; BigQuery optimizes for precision and flexibility.

### Identity in the warehouse

`user_pseudo_id` is a cookie-based identifier — it changes when a user clears cookies, switches browsers, or uses a new device. `user_id` is your first-party identifier (set via `gtag('set', {user_id: '...'})`), stable across sessions on the same account. For identity reconciliation:

- The **session key** is `CONCAT(user_pseudo_id, '_', ga_session_id)` — `ga_session_id` lives inside `event_params`, not as a top-level column.
- The **user key** for authenticated users is `user_id`; for anonymous users it is `user_pseudo_id`.
- Events from the same physical person across devices are only linkable if `user_id` is present on both.

Deduplication is a real concern: GA4 batches events, and the combination of `user_pseudo_id + event_name + event_timestamp` is not guaranteed to be unique. A standard deduplication pattern uses `ROW_NUMBER() OVER (PARTITION BY user_pseudo_id, event_name, event_timestamp ORDER BY event_timestamp)` and filters to `rn = 1`.

---

## The Workflow (copy this)

### Phase 1: Connect BigQuery

**Step 1 — Link your property.**
In GA4: Admin → (Property column) BigQuery Links → Link. Choose your GCP project and dataset region. Enable "Daily" export. Optionally enable "Streaming" if you need same-day data. Grant the GA4 service account `BigQuery Data Editor` and `BigQuery Job User` roles on the project (GA4 walks you through this).

**Step 2 — Wait for the first daily table.**
Data begins appearing in `events_YYYYMMDD` tables roughly 24–48 hours after linking. There is no backfill of historical data — the export begins from link date.

**Step 3 — Verify the dataset.**
In BigQuery Studio: navigate to your dataset, open the table `events_YYYYMMDD` for the most recent date. Preview a few rows. Confirm that `event_params` shows as a repeated RECORD column. Click the schema tab and find `event_params.key`, `event_params.value.string_value`, etc.

### Phase 2: Write the funnel query

Below is a working query pattern for a three-step funnel: `page_view` (landing) → `view_item` → `purchase`. Replace event names and parameter names with your own. Run this against a single day first to keep costs low.

```sql
-- GA4 funnel reconstruction from raw BigQuery export
-- Replace YOUR_PROJECT.YOUR_DATASET with your actual project and dataset name.
-- Replace the date suffix to target the day you want.

WITH
-- Step 0: extract the session key and page_location from every event
base AS (
  SELECT
    user_pseudo_id,
    event_name,
    event_timestamp,
    -- ga_session_id lives inside event_params, not as a top-level column
    CONCAT(
      user_pseudo_id,
      '_',
      (SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id')
    ) AS session_key,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_location')
      AS page_location,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_title')
      AS page_title
  FROM
    `YOUR_PROJECT.YOUR_DATASET.events_20240601`   -- change date suffix
  WHERE
    -- exclude internal GA4 bookkeeping events
    event_name NOT IN ('session_start', 'first_visit')
),

-- Step 1: sessions that fired a page_view (landing)
step1 AS (
  SELECT DISTINCT session_key
  FROM base
  WHERE event_name = 'page_view'
),

-- Step 2: sessions that reached view_item
step2 AS (
  SELECT DISTINCT session_key
  FROM base
  WHERE event_name = 'view_item'
),

-- Step 3: sessions that completed purchase
step3 AS (
  SELECT DISTINCT session_key
  FROM base
  WHERE event_name = 'purchase'
)

SELECT
  COUNT(DISTINCT s1.session_key)                        AS landed,
  COUNT(DISTINCT s2.session_key)                        AS viewed_item,
  COUNT(DISTINCT s3.session_key)                        AS purchased,
  ROUND(
    SAFE_DIVIDE(COUNT(DISTINCT s2.session_key),
                COUNT(DISTINCT s1.session_key)) * 100, 2
  )                                                     AS pct_step1_to_step2,
  ROUND(
    SAFE_DIVIDE(COUNT(DISTINCT s3.session_key),
                COUNT(DISTINCT s2.session_key)) * 100, 2
  )                                                     AS pct_step2_to_step3,
  ROUND(
    SAFE_DIVIDE(COUNT(DISTINCT s3.session_key),
                COUNT(DISTINCT s1.session_key)) * 100, 2
  )                                                     AS overall_conversion_pct
FROM step1 s1
LEFT JOIN step2 s2 USING (session_key)
LEFT JOIN step3 s3 USING (session_key);
```

**What to observe:**
- The `landed` number should be close to — but possibly not identical to — the GA4 Explorations funnel for the same date.
- Any gap greater than 1–2% is a signal worth investigating: check for sampling in the Exploration, check whether the UI funnel is scoped to users vs. sessions, and check whether your query is deduplicating correctly.

### Phase 3: Reconcile against the UI

**Step 4 — Pull the equivalent funnel from GA4 Explorations.**
Build the same three-step funnel in Explorations → Funnel exploration. Set the date to match your SQL query. Note the session counts at each step.

**Step 5 — Compare and explain every gap.**

| Source of divergence | How to tell | Fix in SQL |
|---|---|---|
| Exploration is sampled | Yellow shield icon in Explorations header | Use BigQuery (you already are) |
| Scope mismatch (user vs. session) | UI shows "users at step" but your SQL counts sessions | Change `DISTINCT session_key` to `DISTINCT user_pseudo_id` in SQL, or change the UI scope |
| Counting method for conversions | UI "once per session" vs. SQL "every event" | Add `QUALIFY ROW_NUMBER() OVER (...) = 1` to dedup |
| Date processing lag | Intraday vs. daily table | Use only `events_YYYYMMDD` for completed days |
| (other) bucket | Dimension cardinality in UI | Not applicable to session/event counts |

Gaps under ~2% on a standard property are normal and expected. Gaps over 5% demand investigation before you trust either number.

### Phase 4: Audit implementation against the tracking plan

**Step 6 — Write a query that validates event shape.**
The following query checks whether every `purchase` event in a date range has a `transaction_id` parameter, a `value` parameter of type `double`, and at least one item in the `items` array. Run it after any implementation change.

```sql
SELECT
  event_date,
  COUNT(*)                                                AS total_purchase_events,
  COUNTIF(
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'transaction_id')
    IS NULL
  )                                                       AS missing_transaction_id,
  COUNTIF(
    (SELECT value.double_value FROM UNNEST(event_params) WHERE key = 'value')
    IS NULL
  )                                                       AS missing_value,
  COUNTIF(ARRAY_LENGTH(items) = 0)                        AS empty_items_array
FROM
  `YOUR_PROJECT.YOUR_DATASET.events_*`
WHERE
  _TABLE_SUFFIX BETWEEN '20240601' AND '20240630'
  AND event_name = 'purchase'
GROUP BY event_date
ORDER BY event_date;
```

Any row with non-zero counts in the last three columns is a data quality incident. Track these numbers over time as a data quality metric.

---

## Produce the Artifact

The capstone of this lesson is a **one-page tracking plan** — the org-wide contract. Below is a filled-in skeleton for a hypothetical e-commerce site. Adapt column values for your own product; the structure is the contract.

---

### Tracking Plan — [Your Product Name]
**Version:** 1.0  ·  **Owner:** Data team  ·  **Last updated:** YYYY-MM-DD  ·  **Review cadence:** Quarterly

**Naming conventions enforced:**
- Event names: `snake_case`, `object_action` pattern (e.g., `product_viewed`, `form_submitted`)
- Parameter names: `snake_case`, no abbreviations
- Reserved prefixes never used in custom events: `ga_`, `firebase_`, `google_`, `gtag_`
- Max custom event parameters per event: 25 (GA4 limit — check current docs)
- Parameter values: strings under 100 characters; no PII (names, emails, raw IPs)

---

#### Event Registry

| Event name | Trigger | Scope | Key event? | Required parameters | Optional parameters | Owner |
|---|---|---|---|---|---|---|
| `page_view` | Every page load | Event | No | `page_location` (string), `page_title` (string) | `page_referrer` (string) | Auto (GA4) |
| `session_start` | First event in a new session | Event | No | `ga_session_id` (int), `ga_session_number` (int) | — | Auto (GA4) |
| `product_viewed` | Product detail page loads | Event | No | `item_id` (string), `item_name` (string), `item_category` (string), `price` (double), `currency` (string) | `item_brand` (string), `item_variant` (string) | Frontend eng |
| `cart_item_added` | User clicks "Add to cart" | Event | No | `item_id` (string), `item_name` (string), `price` (double), `currency` (string), `quantity` (int) | `item_brand` (string) | Frontend eng |
| `checkout_started` | User enters checkout flow | Event | No | `cart_value` (double), `currency` (string), `item_count` (int) | `coupon` (string) | Frontend eng |
| `purchase` | Order confirmation page | Event | **Yes** | `transaction_id` (string), `value` (double), `currency` (string), `items` (array) | `coupon` (string), `shipping` (double), `tax` (double) | Frontend eng |
| `sign_up` | Account creation complete | Event | **Yes** | `method` (string: `email`, `google`, `apple`) | — | Auth service |
| `login` | Successful authentication | Event | No | `method` (string) | — | Auth service |
| `search` | Search query submitted | Event | No | `search_term` (string) | `result_count` (int) | Frontend eng |
| `content_shared` | User shares an item | Event | No | `method` (string: `copy_link`, `email`, `social`), `content_type` (string), `item_id` (string) | — | Frontend eng |

---

#### User Properties Registry

| Property name | Description | Value type | Scope | Set when | Owner |
|---|---|---|---|---|---|
| `customer_tier` | Loyalty tier | String: `free`, `silver`, `gold` | User | After login, from CRM | Backend |
| `account_age_days` | Days since account creation | Integer | User | After login | Backend |

---

#### Key Event (Conversion) Definitions

| Key event | Counting method | Attribution window | Why it is a business metric |
|---|---|---|---|
| `purchase` | Once per session | 30-day click, 1-day view | Revenue; over-counting inflates LTV calculations |
| `sign_up` | Once per session | 30-day click, 1-day view | Top-of-funnel acquisition; session scope prevents double-counting multi-step flows |

---

#### Change log

| Date | Change | Author | Approved by |
|---|---|---|---|
| YYYY-MM-DD | Initial version | — | — |

---

*Any event not in this registry is unapproved and should not be shipped. To add an event: open a PR against this document, get approval from the data team lead, then implement.*

---

## Pitfalls

**Pitfall 1: Querying `SELECT *` against a wildcard table range.**
`SELECT * FROM \`project.dataset.events_*\`` over a large date range will scan every byte of every table and produce a large BigQuery bill. Always filter with `WHERE _TABLE_SUFFIX BETWEEN 'YYYYMMDD' AND 'YYYYMMDD'` and select only the columns you need. Use BigQuery's query validator (the "Bytes processed" estimate before running) to check cost before executing.

**Pitfall 2: Treating `event_timestamp` as a human-readable time.**
`event_timestamp` is in **microseconds** since Unix epoch, not seconds and not milliseconds. To convert: `TIMESTAMP_MICROS(event_timestamp)`. Failure to convert produces timestamps in the year 52000 or similar nonsense — easy to spot, but surprisingly common in first queries.

**Pitfall 3: Assuming `ga_session_id` is unique by itself.**
`ga_session_id` is a timestamp-based integer generated client-side. Two different users who both happen to open a tab at the same second will share a `ga_session_id`. The true session key is always `CONCAT(user_pseudo_id, '_', ga_session_id)`. Every query that counts sessions must use the composite key.

**Pitfall 4: Reading from `events_intraday_*` for historical analysis.**
The intraday table is deleted once the daily table is written. If you run an automated query against `events_intraday_20240601` a week later, it will throw a "Table not found" error. Use `events_YYYYMMDD` for any analysis that needs to be reproducible.

**Pitfall 5: Using `UNNEST(event_params)` in `FROM` for multiple parameters.**
If you unnest `event_params` in the `FROM` clause without aliasing and filtering, you get one output row per parameter — which multiplies your rows by the number of params per event. This is correct for some queries (e.g., "list all parameter keys") but wrong for most analysis (e.g., "count purchases"). The safe default for extracting named parameters is the correlated subquery form shown in the workflow above.

**Pitfall 6: Relying on `value.string_value` when the parameter is numeric.**
GA4 stores `ga_session_id` as `int_value`, `value` (revenue) as `double_value`, and most custom string parameters as `string_value`. Reading the wrong sub-field returns `null` silently. When a parameter returns nothing, the first debugging step is checking which value sub-field is populated using a preview query:
```sql
SELECT ep.key, ep.value
FROM `YOUR_PROJECT.YOUR_DATASET.events_20240601`,
UNNEST(event_params) AS ep
WHERE event_name = 'purchase'
LIMIT 10;
```

**Pitfall 7: Publishing a tracking plan and then not enforcing it.**
The tracking plan is only a contract if there is a mechanism to reject deviations. Without a CI check, a code review requirement, or a regular SQL audit (like the validation query in Step 6), the plan becomes aspirational documentation rather than ground truth. Automate the audit query as a scheduled job and alert on failures.

**Pitfall 8: Confusing the standard 1M/day export limit with a hard data loss floor.**
If a standard property hits the export ceiling, Google does not drop individual events randomly — it pauses the entire export. You will have complete data for days below the ceiling and no data for days above it. The gap is all-or-nothing, which makes it easier to detect (a missing table for a date) but harder to recover from (no backfill). If you are approaching the limit, upgrade to 360 or implement a parallel server-side collection path. Check current documentation for the exact threshold and behavior — these details can change.

---

## Terms Used

**`events_YYYYMMDD`**
The finalized daily BigQuery table for a GA4 property. One row per event. Written after GA4's daily processing completes, typically the following morning UTC. Never updated after finalization.

**`events_intraday_YYYYMMDD`**
A streaming table written continuously during the current day when streaming export is enabled. Deleted once `events_YYYYMMDD` is finalized. Three fields (`traffic_source`, `user_ltv`, `is_active_user`) are never populated.

**`pseudonymous_users_YYYYMMDD`**
A BigQuery table with one row per `user_pseudo_id`, updated when user properties change. Does not contain `user_id`. Part of the user export (separate opt-in from the event export).

**RECORD (STRUCT)**
BigQuery's type for a structured value with named sub-fields. `event_params.value` is a RECORD with sub-fields `string_value`, `int_value`, `float_value`, `double_value`. Only one sub-field is non-null for any given parameter.

**REPEATED**
BigQuery's mode indicating a column is an array. `event_params` is REPEATED RECORD — an array of structs. You cannot filter or project on it directly; you must `UNNEST` it first.

**`UNNEST`**
A BigQuery SQL function that converts an array column into a set of rows, one per array element. Used via a correlated subquery or a cross join in the `FROM` clause to extract named parameters from `event_params`.

**`_TABLE_SUFFIX`**
A pseudo-column available when querying a wildcard table pattern (`events_*`). Contains the part of the table name that matched the wildcard (the date string, e.g., `'20240601'`). Filter on it to limit the date range scanned and control query cost.

**`user_pseudo_id`**
GA4's cookie-based anonymous user identifier. Stable within a browser until cookies are cleared. Not stable across devices or browsers. The primary identity key for anonymous users in BigQuery.

**Session key**
The composite identifier `CONCAT(user_pseudo_id, '_', ga_session_id)` used to uniquely identify a session in BigQuery analysis. `ga_session_id` alone is not unique across users.

**`event_timestamp`**
The time an event occurred, in microseconds since Unix epoch (UTC). Convert with `TIMESTAMP_MICROS(event_timestamp)` for human-readable output.

**Tracking plan**
A written specification of every event, parameter, scope, value type, and key-event designation that the organization has agreed to collect. The governing contract for the event model; the mechanism that keeps BigQuery rows trustworthy as the product evolves.

**Governed event taxonomy**
The full system of naming conventions, parameter standards, and organizational processes that keep an event model consistent and auditable over time. The tracking plan is the artifact; the taxonomy is the discipline.

**Deduplication**
The process of identifying and removing duplicate event rows in BigQuery, typically caused by GA4's client-side event batching. Standard approach: `ROW_NUMBER() OVER (PARTITION BY user_pseudo_id, event_name, event_timestamp)` and filter to `rn = 1`.

**Cardinality threshold**
The GA4 UI's limit on the number of distinct values a dimension can display before collapsing low-traffic values into `(other)`. Does not apply in BigQuery, where every distinct value is queryable.

**`SAFE_DIVIDE`**
A BigQuery function that returns `null` instead of an error when dividing by zero. Use it in conversion rate calculations to avoid query failures on days with zero sessions.

---

## Going Deeper

You have now operated at every layer of GA4: the browser event, the tag container, the debug loop, the scope model, key events, consent signals, server-side collection, and finally the raw warehouse. The curriculum is complete in the sense that you can now close every loop yourself — from "a number looks wrong in a dashboard" all the way down to the row in BigQuery that explains it.

**What to study next:**

- **dbt (data build tool)** — The standard tool for building governed, tested, documented transformations on top of raw BigQuery exports. A `dbt` model turns the raw `events_*` tables into clean, tested, version-controlled marts your BI tools can trust. The tracking plan you wrote in this lesson maps directly onto `dbt` schema tests.
- **Looker Studio / Connected Sheets** — Lightweight reporting surfaces that can query BigQuery directly, so you can build dashboards on unsampled data without duplicating the data into another store.
- **Google Analytics Data API** — The programmatic surface for reading GA4 report data (sampled, subject to thresholds). Understanding its limits after doing this lesson tells you exactly when to reach past it to BigQuery instead.
- **Consent Mode V2 and Behavioral Modeling** — Revisit Lesson 8's consent signals with the BigQuery lens: understand which rows are modeled (filled in by Google's ML) vs. observed, and how to tag them in the export so your SQL never mixes modeled and observed conversions in the same metric.
- **Customer Data Platforms (CDPs)** — Segment, RudderStack, and similar tools solve the tracking plan governance problem at the collection layer, validating events against a schema before they reach GA4 or BigQuery. If you find yourself enforcing the tracking plan purely in SQL audits, a CDP is the architectural next step.

The bridge to mastery beyond this ladder: **the tracking plan is a living document, not a one-time exercise.** Schedule a quarterly review, run the validation query as a weekly automated job, and treat a schema drift alert the same way you would treat a broken unit test — as a blocker, not a footnote.
