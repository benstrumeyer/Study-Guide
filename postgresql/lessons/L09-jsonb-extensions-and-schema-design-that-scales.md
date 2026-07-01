# JSONB, Extensions, and Schema Design That Scales
> **Judgment over rules**: Know when to enforce rigid structure and when to let the schema breathe — then keep integrity either way.

**Tier:** Expert  ·  **Lesson handle:** Take a feature with semi-structured data and design a hybrid schema — normalized columns for the queried/constrained fields, a GIN-indexed JSONB column for the flexible rest — then write a zero-downtime migration that adds a NOT NULL column to a large table without a long table lock.

---

## Intuition

Imagine you are building a product catalog for an e-commerce platform. Every product has a name, a price, and a category — things every query filters on, things you sort by, things you aggregate. But each category has its own set of attributes: a shirt has a size and a fabric; a laptop has RAM, CPU, and screen resolution; a book has an ISBN and a page count. No two categories look the same. If you design a single normalized table you end up with hundreds of nullable columns, most of them NULL for any given row. If you design a separate table per category you end up maintaining dozens of schemas that drift apart and never join cleanly.

The hybrid approach is the expert move: put the universal, heavily-queried, constraint-worthy fields in ordinary typed columns — `name TEXT NOT NULL`, `price_cents INTEGER NOT NULL`, `category_id INTEGER REFERENCES categories(id)` — and pour the category-specific attributes into a single `JSONB` column called `attrs`. Index the JSONB with GIN so containment queries stay fast. Enforce what you can with constraints and generated columns. Accept that the schema cannot fully describe every attribute shape, but compensate with application-layer validation and careful operator choice.

This is not laziness. It is a deliberate tradeoff that a normalized-only design cannot express and a document-only design cannot guarantee. Knowing when to draw the line between the two halves is the expert skill this lesson builds.

---

## What's Actually Happening

### JSON vs JSONB: The Storage Difference

Postgres has two JSON types. `JSON` stores the raw text verbatim — whitespace, key ordering, and duplicate keys are all preserved. Every time you access a field, Postgres re-parses the entire string from scratch. `JSONB` decomposes the JSON on write into a binary format: keys are sorted, duplicates are discarded (last value wins), and whitespace is stripped. Reads are fast because the parsing work has already been done. Writes are slightly slower because of the decomposition step.

For almost every real use case, reach for `JSONB`. The only reason to prefer `JSON` is when you need to round-trip the exact original text (audit logs, upstream API payloads you must replay byte-for-byte). Otherwise JSONB is strictly better: faster to read, indexable with GIN, and supports the full operator set.

### The Operator Vocabulary

JSONB comes with a concise but powerful set of operators. You need to internalize all of them:

```sql
-- Navigate to a field, returning JSONB
attrs -> 'color'           -- {"value": "red"}  (JSONB)

-- Navigate to a field, returning TEXT
attrs ->> 'color'          -- red  (TEXT, no quotes)

-- Navigate a path (array of keys), returning JSONB
attrs #> '{dimensions, width}'    -- 14.5  (JSONB)

-- Navigate a path, returning TEXT
attrs #>> '{dimensions, width}'   -- 14.5  (TEXT)

-- Containment: does the left JSONB contain the right?
attrs @> '{"color": "red"}'       -- true/false

-- Does the left side exist as a top-level key?
attrs ? 'color'                   -- true/false

-- Do any of these keys exist?
attrs ?| ARRAY['color', 'size']

-- Do all of these keys exist?
attrs ?& ARRAY['color', 'size']
```

The containment operator `@>` is the one you will use most in WHERE clauses — and crucially, it is the one that GIN indexing can accelerate.

### GIN Indexing of JSONB

A GIN (Generalized Inverted Index) on a JSONB column works by decomposing each JSONB document into a set of "entries" — essentially every key-value path in the document — and building an inverted index from entry to the set of rows that contain it. When you query `attrs @> '{"color": "red"}'`, Postgres looks up the entry `"color" = "red"` in the GIN index and gets back the matching row IDs directly, without scanning the table.

```sql
CREATE INDEX idx_products_attrs_gin ON products USING GIN (attrs);
```

GIN indexes support `@>`, `?`, `?|`, and `?&` out of the box. They do not support `->` or `->>` navigation directly (those are not containment checks). For range queries on a JSONB field — say, all products where `attrs->>'price_override'` is between 10 and 50 — GIN cannot help; you would need a separate B-tree expression index on that extracted field:

```sql
CREATE INDEX idx_products_price_override
    ON products ((attrs->>'price_override'));
```

### jsonb_path_query and SQL/JSON Path

Postgres also supports the SQL/JSON path language, a mini query language for navigating and filtering inside a JSONB document. The primary functions are:

```sql
-- Return all JSONB values matching a path expression
jsonb_path_query(attrs, '$.tags[*]')

-- Return the first match, or NULL
jsonb_path_query_first(attrs, '$.dimensions.width')

-- Test whether a path matches (returns boolean)
jsonb_path_exists(attrs, '$.tags[*] ? (@ == "outdoor")')

-- The @? operator (path exists shorthand)
attrs @? '$.tags[*] ? (@ == "outdoor")'

-- The @@ operator (path predicate shorthand, returns bool)
attrs @@ '$.color == "red"'
```

Path expressions can include filters (`? (@ > 5)`), array subscripts, recursive descent (`.**`), and method calls (`.type()`, `.size()`, `.double()`). This makes JSONB capable of surprisingly sophisticated in-database document querying without pulling data into application code.

GIN indexes on JSONB support `@?` and `@@` as well as `@>`, so your index covers all the major access patterns.

### When to Model with JSONB vs Normalized Columns

This is the judgment call. Here is the framework:

| Signal | Lean normalized | Lean JSONB |
|---|---|---|
| You filter, sort, or aggregate on the field | Yes | No |
| The field must satisfy a NOT NULL or FK constraint | Yes | No |
| Every row has the field | Yes | No |
| The field's structure varies by row type | No | Yes |
| The set of fields grows with business logic, not schema changes | No | Yes |
| You need full-text or containment search across many keys at once | No | Yes |
| You are storing upstream API payloads for later processing | No | Yes |

The canonical mistake in the JSONB direction is putting fields that belong in columns into JSONB because "it's more flexible." Flexibility is not free: you lose type coercion, constraint enforcement, planner statistics (Postgres cannot build a histogram for a JSONB field the way it can for a typed column), and clarity. Every field you push into JSONB that you then filter on in 80% of your queries is a field that probably belongs in a column.

The canonical mistake in the normalized direction is designing 40 nullable columns to cover every possible product attribute, most of which are NULL for any given row. Null-heavy tables are ugly, their intent is opaque, and they still require a schema migration every time a new attribute type appears.

The hybrid wins by putting the discipline where it earns its keep and the flexibility where rigidity would cost more than it buys.

### Normalization and Denormalization Tradeoffs

Normalization (3NF and beyond) eliminates redundancy and update anomalies. A `categories` table with a `display_name` column means you only update that name in one place. A denormalized `products` table with `category_name` copied into every row means a category rename requires updating millions of rows (or living with stale data).

But normalization has a cost: joins. Every additional join is a potential performance cliff if the planner misjudges row counts or if the join key lacks an index. Denormalization — copying a read-heavy field into the table where it is consumed — trades write overhead and redundancy for read speed. It is appropriate when:

- The field is read on almost every query of the table
- The field changes very infrequently
- The join it replaces is measurably slow and cannot be fixed by indexing

The expert move is to start normalized, measure, and denormalize surgically where evidence demands it. Never denormalize speculatively.

### Constraints and Generated Columns for Integrity

Even when some fields live in JSONB, you do not have to abandon integrity entirely. Postgres gives you several tools:

**Check constraints on JSONB fields:**

```sql
ALTER TABLE products
    ADD CONSTRAINT chk_price_positive
    CHECK ((attrs->>'price_override')::numeric > 0
           OR attrs->>'price_override' IS NULL);
```

**Generated columns** extract a frequently-queried JSONB field into a real typed column that Postgres keeps synchronized automatically:

```sql
ALTER TABLE products
    ADD COLUMN color TEXT
    GENERATED ALWAYS AS (attrs->>'color') STORED;

CREATE INDEX ON products (color);
```

Now `color` is a real TEXT column with a B-tree index, queryable with normal operators and planner statistics, but you never write to it — Postgres derives it from `attrs` on every insert or update. This is the bridge between document flexibility and relational discipline.

**Partial indexes** can enforce "if this JSONB key exists, this other column must not be null" kinds of invariants at the database level. They are also useful for filtering a JSONB condition down to a manageable subset:

```sql
CREATE INDEX idx_products_outdoor
    ON products USING GIN (attrs)
    WHERE category_id = 7;  -- only index outdoor products
```

### Key Extensions Worth Knowing

Postgres's extension system lets you load additional types, functions, and index strategies. You should know these by name and reach for them without hesitation:

**pg_stat_statements** — records query execution statistics (total calls, total time, mean time, rows returned) for every distinct query shape seen since the last reset. This is the first tool to reach for when diagnosing slow queries in production. Enable it in `postgresql.conf` with `shared_preload_libraries = 'pg_stat_statements'`, then query `pg_stat_statements` view.

```sql
SELECT query, calls, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

**pg_trgm** — adds trigram-based similarity search and GIN/GiST indexes for fast LIKE and ILIKE queries with leading wildcards (`LIKE '%widget%'`), which a normal B-tree cannot accelerate.

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_products_name_trgm ON products USING GIN (name gin_trgm_ops);

SELECT * FROM products WHERE name ILIKE '%ergonomic%';
-- Uses the trigram index
```

**PostGIS** — adds a full geometry/geography type system, spatial indexes (GiST), and hundreds of spatial functions (distance, area, containment, nearest-neighbor). If you store coordinates, delivery zones, or anything geographic, PostGIS is the answer. Do not store lat/lng as two FLOAT columns and do geometry in application code.

**uuid-ossp / pgcrypto** — provide `gen_random_uuid()` (UUID v4), cryptographic hash functions, and random bytes. Use `gen_random_uuid()` as a primary key default when you need globally unique IDs without coordination (distributed inserts, merge-replication scenarios, public-facing IDs that should not be guessable).

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
ALTER TABLE products ADD COLUMN public_id UUID DEFAULT gen_random_uuid() NOT NULL;
```

**pg_partman** — automates partition management (creating future partitions, dropping old ones) for time-series tables. Rung 10 covers partitioning in depth; know this extension exists and handles the operational overhead.

**Extensions are not free.** Each one adds surface area: upgrade compatibility, potential security patches, and cognitive overhead for every engineer who reads the schema. Install extensions when they solve a real problem, not because they are available.

### Schema Evolution and Safe Migrations

This is where expert knowledge separates itself from intermediate knowledge. Adding a column to a table with millions of rows is not the same as adding one to a dev table with fifty rows.

The danger: `ALTER TABLE ... ADD COLUMN col TYPE NOT NULL DEFAULT expr` on a large table used to (and in some configurations still can) take an `ACCESS EXCLUSIVE` lock that blocks all reads and writes while Postgres rewrites every row to add the new column. On a busy table, this is a production outage.

The safe pattern, which works in modern Postgres (verify your exact version's behavior in the official docs), uses three steps separated by deploys:

**Step 1 — Add the column as nullable, with a default (no lock required for volatile defaults in recent versions):**

```sql
-- This acquires only a brief metadata lock in modern Postgres
-- for a constant default. Verify this for your version.
ALTER TABLE products ADD COLUMN weight_grams INTEGER;
```

If you need a non-trivial default, add it without a DEFAULT clause first (so no row rewrite), then backfill in batches.

**Step 2 — Backfill existing rows in batches:**

```sql
DO $$
DECLARE
    batch_size INT := 10000;
    last_id    BIGINT := 0;
    max_id     BIGINT;
BEGIN
    SELECT MAX(id) INTO max_id FROM products;
    WHILE last_id < max_id LOOP
        UPDATE products
        SET weight_grams = 500   -- your computed default
        WHERE id > last_id
          AND id <= last_id + batch_size
          AND weight_grams IS NULL;
        last_id := last_id + batch_size;
        PERFORM pg_sleep(0.05);  -- breathe between batches
    END LOOP;
END;
$$;
```

Batching matters because a single UPDATE touching millions of rows holds locks on those rows for the duration of the transaction, blocks autovacuum from reclaiming dead tuples, and can cause replication lag. Small batches with a brief sleep between them are polite to the rest of the system.

**Step 3 — Add the NOT NULL constraint after the column is fully backfilled:**

In modern Postgres you can add a NOT NULL constraint using `NOT VALID` (skips checking existing rows) and then validate it in a separate transaction that only holds a `SHARE UPDATE EXCLUSIVE` lock (which does not block reads or writes):

```sql
-- Step 3a: add the check constraint, skipping existing rows
ALTER TABLE products
    ADD CONSTRAINT chk_weight_not_null
    CHECK (weight_grams IS NOT NULL) NOT VALID;

-- Step 3b: validate (acquires ShareUpdateExclusiveLock, non-blocking)
ALTER TABLE products VALIDATE CONSTRAINT chk_weight_not_null;

-- Step 3c: now you can add the NOT NULL column property
-- (Postgres can prove it's already satisfied, so no row scan needed)
ALTER TABLE products ALTER COLUMN weight_grams SET NOT NULL;
```

Step 3c is only safe after step 3b completes, because at that point Postgres knows from the validated constraint that no NULLs exist, and it can mark the column NOT NULL by updating only the catalog — no row rewrite required.

This three-step pattern (add nullable, backfill, constrain) is the standard playbook for zero-downtime schema migrations. Learn it by heart.

---

## The Workflow (Copy This)

This workflow takes you from a vague "we have semi-structured product data" requirement to a production-ready hybrid schema with a safe migration. Run it in order.

**1. Identify the query contract.** Before touching DDL, answer: what columns will appear in WHERE, ORDER BY, GROUP BY, JOIN ON, and aggregation functions? Those fields are column candidates. Everything else is a JSONB candidate.

**2. Draft the normalized skeleton.** Write the CREATE TABLE with only the identified query-contract columns. Add types, NOT NULL, and foreign keys. Leave nothing ambiguous.

```sql
CREATE TABLE products (
    id             BIGSERIAL PRIMARY KEY,
    name           TEXT        NOT NULL,
    price_cents    INTEGER     NOT NULL CHECK (price_cents >= 0),
    category_id    INTEGER     NOT NULL REFERENCES categories(id),
    is_active      BOOLEAN     NOT NULL DEFAULT TRUE,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    attrs          JSONB       NOT NULL DEFAULT '{}'
);
```

**3. Design the JSONB contract.** Document (in code comments or a separate schema doc) what keys attrs is expected to carry for each category. This is not enforced by DDL, but it must exist somewhere. Consider using JSON Schema validation at the application layer.

**4. Add the GIN index.** Always. The cost of a GIN index on a JSONB column that gets queried is far lower than a sequential scan.

```sql
CREATE INDEX idx_products_attrs_gin ON products USING GIN (attrs);
```

**5. Add expression indexes for fields extracted from JSONB that appear in ORDER BY or range filters.**

```sql
-- If you sort or range-filter on a numeric JSONB field:
CREATE INDEX idx_products_weight
    ON products (((attrs->>'weight_grams')::integer))
    WHERE attrs ? 'weight_grams';
```

**6. Add generated columns for JSONB fields that need B-tree indexes or statistics.**

```sql
ALTER TABLE products
    ADD COLUMN brand TEXT
    GENERATED ALWAYS AS (attrs->>'brand') STORED;

CREATE INDEX idx_products_brand ON products (brand)
    WHERE brand IS NOT NULL;
```

**7. Install needed extensions explicitly in your migration scripts.**

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;  -- requires shared_preload_libraries
```

**8. When adding a NOT NULL column to an existing large table, use the three-step pattern:**
- Add nullable, no default
- Backfill in batches with pg_sleep pauses
- Add `CHECK NOT VALID`, then `VALIDATE CONSTRAINT`, then `SET NOT NULL`

**9. Test your EXPLAIN ANALYZE output (Rung 5 skills) on the JSONB queries.** Confirm the GIN index is being used for containment queries. If you see a Seq Scan, revisit your operator choice — GIN only helps `@>`, `?`, `?|`, `?&`, `@?`, and `@@`.

**10. After the migration, run ANALYZE on the table** so the planner has fresh statistics for the new column.

```sql
ANALYZE products;
```

---

## Produce the Artifact

Here is a complete worked example: a product catalog with hybrid schema, GIN index, generated column, expression index, relevant extensions, and a zero-downtime migration adding a new NOT NULL column. Fill in the business-specific parts.

```sql
-- ============================================================
-- Extensions (run once per database, by a superuser)
-- ============================================================
CREATE EXTENSION IF NOT EXISTS pgcrypto;      -- gen_random_uuid()
CREATE EXTENSION IF NOT EXISTS pg_trgm;       -- trigram search
-- pg_stat_statements requires shared_preload_libraries in postgresql.conf

-- ============================================================
-- Base schema
-- ============================================================
CREATE TABLE categories (
    id           SERIAL PRIMARY KEY,
    slug         TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL
);

CREATE TABLE products (
    id           BIGSERIAL     PRIMARY KEY,
    public_id    UUID          NOT NULL DEFAULT gen_random_uuid() UNIQUE,
    name         TEXT          NOT NULL,
    price_cents  INTEGER       NOT NULL CHECK (price_cents >= 0),
    category_id  INTEGER       NOT NULL REFERENCES categories(id),
    is_active    BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at   TIMESTAMPTZ   NOT NULL DEFAULT now(),
    updated_at   TIMESTAMPTZ   NOT NULL DEFAULT now(),
    -- Semi-structured attributes: size, color, brand, material, etc.
    -- Keys vary by category; validated at application layer.
    attrs        JSONB         NOT NULL DEFAULT '{}'
);

-- ============================================================
-- Indexes
-- ============================================================

-- GIN for all containment / existence queries on attrs
CREATE INDEX idx_products_attrs_gin
    ON products USING GIN (attrs);

-- B-tree for name prefix search (exact or prefix)
CREATE INDEX idx_products_name
    ON products (name);

-- Trigram index for fuzzy / substring search on name
CREATE INDEX idx_products_name_trgm
    ON products USING GIN (name gin_trgm_ops);

-- Filtered index: only active products (most queries ignore inactive)
CREATE INDEX idx_products_active_category
    ON products (category_id, price_cents)
    WHERE is_active = TRUE;

-- Expression index: extract brand for sorting/filtering
CREATE INDEX idx_products_brand
    ON products ((attrs->>'brand'))
    WHERE attrs ? 'brand';

-- ============================================================
-- Generated column: brand as a real column for stats + B-tree
-- (Alternative to the expression index above — pick one)
-- ============================================================
-- ALTER TABLE products
--     ADD COLUMN brand TEXT
--     GENERATED ALWAYS AS (attrs->>'brand') STORED;
-- CREATE INDEX idx_products_brand_col ON products (brand)
--     WHERE brand IS NOT NULL;

-- ============================================================
-- Sample queries demonstrating the operator vocabulary
-- ============================================================

-- 1. All red products in category 3
SELECT id, name, price_cents
FROM products
WHERE category_id = 3
  AND is_active = TRUE
  AND attrs @> '{"color": "red"}';
-- Uses idx_products_active_category + GIN

-- 2. Products that have BOTH a 'size' and a 'material' key
SELECT id, name
FROM products
WHERE attrs ?& ARRAY['size', 'material'];
-- Uses GIN

-- 3. Extract a nested dimension (width in cm)
SELECT id, name,
       (attrs #>> '{dimensions, width_cm}')::numeric AS width
FROM products
WHERE attrs #>> '{dimensions, width_cm}' IS NOT NULL
ORDER BY width DESC;

-- 4. JSON path: products tagged "outdoor" (tags is a JSON array)
SELECT id, name
FROM products
WHERE attrs @? '$.tags[*] ? (@ == "outdoor")';
-- Uses GIN (@? is GIN-acceleratable)

-- 5. Fuzzy name search
SELECT id, name
FROM products
WHERE name ILIKE '%ergonomic%'
ORDER BY similarity(name, 'ergonomic') DESC;
-- Uses trigram index

-- 6. pg_stat_statements: find slowest queries
SELECT left(query, 80) AS query_snippet,
       calls,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       rows
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;

-- ============================================================
-- Zero-downtime migration: add weight_grams NOT NULL
-- (Three steps, each in its own transaction / deploy window)
-- ============================================================

-- STEP 1: Add the column nullable, no default (instant metadata lock)
ALTER TABLE products ADD COLUMN weight_grams INTEGER;

-- STEP 2: Backfill in batches (run outside a long transaction)
DO $$
DECLARE
    batch_size INT    := 5000;
    last_id    BIGINT := 0;
    max_id     BIGINT;
    rows_done  INT;
BEGIN
    SELECT COALESCE(MAX(id), 0) INTO max_id FROM products;
    RAISE NOTICE 'Backfilling up to id=%', max_id;

    WHILE last_id < max_id LOOP
        UPDATE products
        SET    weight_grams = COALESCE(
                    (attrs->>'weight_grams')::integer,
                    0     -- fallback default for rows lacking the key
               )
        WHERE  id > last_id
          AND  id <= last_id + batch_size
          AND  weight_grams IS NULL;

        GET DIAGNOSTICS rows_done = ROW_COUNT;
        RAISE NOTICE 'Batch id % – %: updated % rows',
                     last_id, last_id + batch_size, rows_done;

        last_id := last_id + batch_size;
        PERFORM pg_sleep(0.05);  -- yield to avoid replication lag
    END LOOP;

    RAISE NOTICE 'Backfill complete.';
END;
$$;

-- STEP 3a: Add constraint without scanning existing rows
ALTER TABLE products
    ADD CONSTRAINT chk_products_weight_not_null
    CHECK (weight_grams IS NOT NULL) NOT VALID;

-- STEP 3b: Validate (ShareUpdateExclusiveLock — non-blocking)
ALTER TABLE products
    VALIDATE CONSTRAINT chk_products_weight_not_null;

-- STEP 3c: Mark column NOT NULL (catalog-only, no row scan needed)
ALTER TABLE products
    ALTER COLUMN weight_grams SET NOT NULL;

-- Drop the now-redundant check constraint (optional cleanup)
ALTER TABLE products
    DROP CONSTRAINT chk_products_weight_not_null;

-- Refresh planner statistics
ANALYZE products;
```

---

## Pitfalls

**Using `->>`  in a WHERE clause when GIN can't help.**

`WHERE attrs->>'color' = 'red'` does not use the GIN index. It extracts a text value and then compares it with `=`. Postgres will either seq-scan or use an expression index if one exists. Use `attrs @> '{"color": "red"}'` for GIN acceleration. Train yourself to reach for `@>` first.

**Storing numbers as JSON strings.**

JSON has no integer or float type distinction; everything that isn't a boolean, null, array, or object comes through as either a number or a string. If you store `{"price": "49.99"}` (with quotes), `attrs->>'price'` returns `49.99` as TEXT, and `(attrs->>'price')::numeric > 50` works — but `attrs @> '{"price": 49.99}'` will never match because the stored value is a string, not a number. Be consistent about whether numeric values are stored as JSON numbers or strings, and document the convention.

**Forgetting to ANALYZE after a large backfill.**

After step 2 of the migration pattern, the planner's statistics for `weight_grams` are either stale or nonexistent. A query that filters on `weight_grams` immediately after the backfill may get a terrible plan. Always run `ANALYZE products;` (or at minimum `ANALYZE products (weight_grams);`) before deploying code that uses the new column.

**The NOT VALID / VALIDATE CONSTRAINT sequence out of order.**

Some engineers add `CHECK (col IS NOT NULL) NOT VALID` and then immediately `SET NOT NULL` without the `VALIDATE CONSTRAINT` step, assuming that since they just backfilled, it must be fine. Do not skip the validate step. Without it, Postgres cannot prove the invariant and will scan every row during `SET NOT NULL`, defeating the purpose of the entire pattern.

**Letting JSONB become a dumping ground.**

The hybrid schema discipline breaks down when engineers stop asking "does this field belong in a column?" and just shove everything into `attrs` because it's easier. The warning sign is when you have attrs @> '{"user_id": 123}' in your queries — `user_id` is a foreign key, a queried field, and a constrained field. It absolutely belongs in a column. Establish a team convention: if a field appears in WHERE, ORDER BY, or must be NOT NULL, it goes in a column, period.

**Installing extensions without testing in staging.**

Extensions can introduce subtle behavior changes. `pg_trgm` changes how some similarity functions behave. PostGIS adds GUC parameters and background workers. Always install and test extensions in a staging environment that mirrors production before rolling out. And check that your managed Postgres provider (RDS, Cloud SQL, Supabase, etc.) supports the extension — not all do.

**Treating GIN indexes as cheap.**

GIN indexes are large and slow to build. On a table with millions of wide JSONB documents, a GIN index can be larger than the table itself. It also slows writes because every key in every JSONB value must be indexed. Measure the index size with `\di+` in psql or:

```sql
SELECT pg_size_pretty(pg_relation_size('idx_products_attrs_gin'));
```

If the GIN index is costing more in write overhead than it saves in read time (check `pg_stat_user_indexes` to see how often it is actually used), consider a more targeted expression index on only the fields you actually query.

**Holding a long transaction during the backfill.**

Running the entire backfill as a single transaction holds row-level locks on every updated row for the duration, prevents autovacuum from collecting dead tuples, and can cause replication lag to spike. Always batch the backfill with explicit transaction boundaries (or the DO block pattern shown above, which commits implicitly per batch if you structure it correctly) and sleep briefly between batches.

---

## Terms Used

**JSONB** — The binary JSON storage type in Postgres. Decomposes JSON on write; faster to read than `JSON`; supports GIN indexing and the full containment/path operator set.

**JSON** — The text JSON storage type. Preserves original formatting and key order. Re-parsed on every read. Cannot be GIN-indexed. Prefer JSONB for almost all use cases.

**`->` operator** — Navigate a JSONB column to a key or array index, returning JSONB.

**`->>` operator** — Navigate a JSONB column to a key or array index, returning TEXT.

**`@>` operator (containment)** — Test whether the left JSONB value contains the right JSONB value. Accelerated by GIN.

**`?` operator (key existence)** — Test whether a key exists at the top level of a JSONB object. Accelerated by GIN.

**`@?` operator (path exists)** — Test whether a SQL/JSON path expression matches anything in the document. Accelerated by GIN.

**`@@` operator (path predicate)** — Evaluate a SQL/JSON path predicate and return a boolean. Accelerated by GIN.

**jsonb_path_query** — Function that applies a SQL/JSON path expression to a JSONB value and returns a set of JSONB values.

**GIN (Generalized Inverted Index)** — An index type that decomposes composite values (arrays, JSONB documents, tsvector) into individual elements and builds an inverted map from element to row IDs. Efficient for containment and existence queries.

**Generated column** — A column whose value is always computed from an expression over other columns. Declared with `GENERATED ALWAYS AS (expr) STORED`. Cannot be written to directly; automatically updated on insert/update.

**Expression index** — An index built on an arbitrary expression rather than a plain column, e.g., `CREATE INDEX ON products ((attrs->>'brand'))`. Used when you need B-tree semantics on a derived value.

**NOT VALID constraint** — A check constraint that is recorded in the catalog but has not yet been verified against existing rows. New rows and updates must satisfy it; existing rows are trusted until `VALIDATE CONSTRAINT` is run.

**VALIDATE CONSTRAINT** — Scans existing rows to confirm they satisfy a `NOT VALID` constraint. Acquires a `SHARE UPDATE EXCLUSIVE` lock — non-blocking to reads and writes.

**pg_stat_statements** — A Postgres extension that tracks query-level execution statistics (calls, total time, mean time, rows). Essential for production query performance diagnosis.

**pg_trgm** — A Postgres extension that adds trigram-based string similarity and GIN/GiST indexes for fast substring and fuzzy text search.

**PostGIS** — A Postgres extension that adds geometry and geography types, spatial indexes, and hundreds of spatial functions. The standard for geospatial data in Postgres.

**Hybrid schema** — A table design that uses typed normalized columns for queried/constrained fields and a JSONB column for semi-structured or category-specific attributes.

**Zero-downtime migration** — A schema change procedure that avoids acquiring long-held `ACCESS EXCLUSIVE` locks, using the add-nullable / backfill-in-batches / constrain-with-NOT-VALID pattern instead.

**Denormalization** — Deliberately duplicating data (copying a column from a referenced table) to avoid a join, accepting the write overhead and redundancy in exchange for read simplicity and speed.

---

## Going Deeper

**SQL/JSON path language** — The path expressions used with `@?`, `@@`, and `jsonb_path_query` have substantial depth: arithmetic, type methods, `.keyvalue()`, datetime support, and lax vs strict mode. Read the PostgreSQL documentation section on "SQL/JSON Path Language" to understand edge cases around missing keys (lax mode silently skips them; strict mode errors).

**jsonb_to_record / json_populate_record** — These functions let you unpack a JSONB document into a typed record in a single step, useful in ETL pipelines that need to normalize JSONB into a real table.

**Foreign Data Wrappers (FDW)** — Extensions like `postgres_fdw` and `file_fdw` let you query remote data sources as if they were local tables. A natural next step once you have mastered extending Postgres with in-database types and functions.

**Table partitioning (Rung 10)** — Everything you learned here about schema design, JSONB indexing, and safe migrations applies inside partitioned tables. Rung 10 takes this further: when a single table grows too large for a single set of indexes to be efficient, partitioning lets you divide it physically while keeping a single logical interface — and the skills you built here for zero-downtime changes carry over directly.
