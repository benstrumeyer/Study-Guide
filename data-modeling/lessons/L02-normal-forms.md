# Normalization and the Shape of Truth

> **One fact, one place**: redundancy is not merely wasteful — it is a lie waiting to happen, because two copies of the same fact will eventually disagree.

**Tier:** Beginner  ·  **Lesson handle:** A messy wide table normalized step-by-step to 3NF, with one sentence per step naming the exact anomaly that step removes, ending in the final tables and their keys.

---

## Intuition

Imagine a small town before computers. Every time someone moves, the post office writes their new address on a sticky note. The pharmacy writes it on a different sticky note. The library has one, the school has one, the town tax office has one. When Maria Garcia moves from 14 Elm Street to 22 Oak Avenue, she has to find every single sticky note in every single drawer and update it by hand. She gets most of them. The pharmacy, being busy, gets the note three days late. The school never gets the memo. A week later, a package is delivered to 14 Elm Street. A prescription reminder goes to 22 Oak Avenue. A school report card goes to 14 Elm Street.

Maria's address is now simultaneously two different values in the same town's record system. Nobody knows which one is right. Nobody knows how many copies exist. Nobody can trust any of them.

This is exactly what an unnormalized database looks like. A single fact — Maria lives at 22 Oak Avenue — is scattered across dozens of rows, duplicated in dozens of columns, owned by nobody, trusted by nobody. The moment any one copy diverges from the others, you have not just a bug; you have a contradiction baked into your permanent record.

Normalization is the discipline of making the town agree: each fact lives in exactly one place, maintained by exactly one mechanism. When that fact changes, exactly one row changes. Every other place that needs it looks it up. The redundancy disappears. The contradictions become structurally impossible.

The three normal forms are not arbitrary academic rules. They are each the answer to a specific, painful class of problem you will encounter when building real software. You learn to recognize the problem first, and then the form names the cure.

---

## What's actually happening

### The unnormalized starting point: repeating groups

Consider a table a developer might naively build for a small online course platform. They want to track which courses each student is enrolled in and who teaches those courses:

```
enrollments (wide, ugly version)
---------------------------------------------------------------------------
student_id | student_name | course1_id | course1_name | course1_instructor
           |              | course2_id | course2_name | course2_instructor
           |              | course3_id | course3_name | course3_instructor
```

This is a repeating group: the same logical structure (a course enrollment) appears multiple times as a horizontal block of columns. The maximum number of courses is baked into the schema itself. A student with four courses cannot be represented. A student with one course leaves six columns empty. You cannot query "all students in course CS101" without writing a mess of `OR` conditions checking each course slot.

This is the pre-1NF state. The fix is to ungroup: each enrollment gets its own row.

### First Normal Form (1NF): one value per cell, no repeating groups

**The rule:** Every column holds a single, atomic value. No column contains a list, a set, or a repeated-group structure. There exists at least one candidate key that uniquely identifies each row.

After applying 1NF:

```
enrollments (after 1NF)
------------------------------------------------------
student_id | student_name | course_id | course_name | instructor_name
-----------+--------------+-----------+-------------+----------------
1          | Alice Chen   | CS101     | Intro to CS | Prof. Okafor
1          | Alice Chen   | MATH201   | Calculus II | Prof. Singh
2          | Bob Marsh    | CS101     | Intro to CS | Prof. Okafor
2          | Bob Marsh    | BIO150    | Cell Biology| Prof. Reyes
```

Now each row represents exactly one enrollment. The composite primary key is `(student_id, course_id)` — together they uniquely identify a row.

**What anomaly this removes:** The repeating-group anomaly. Before 1NF, you could not represent a fact (a fourth enrollment) at all without restructuring the table. You also could not query across all enrollments with a single predicate. 1NF gives you a uniform, queryable structure.

Notice, though, what is still wrong. `student_name` and `instructor_name` are repeated on every relevant row. If Alice Chen legally changes her name, you have to update multiple rows. If every student drops CS101 until the last one, and that last student drops it too, you lose the fact that Prof. Okafor teaches CS101 — it evaporates with the last row. These are the 2NF and 3NF problems, respectively.

### Second Normal Form (2NF): no partial dependencies

**The rule:** The table is in 1NF, and every non-key column depends on the *whole* primary key, not just part of it.

This only applies when you have a composite primary key. A table with a single-column key is automatically in 2NF.

Our key is `(student_id, course_id)`. Ask about each non-key column:

- `student_name` — does it depend on both `student_id` and `course_id`? No. It depends only on `student_id`. Alice Chen's name is Alice Chen regardless of which course row we're looking at. This is a **partial dependency**.
- `course_name` — does it depend on both? No. It depends only on `course_id`. "Intro to CS" is "Intro to CS" regardless of which student row we're looking at. Another partial dependency.
- `instructor_name` — depends only on `course_id`. Another partial dependency.

The fix is to decompose: split the partially-dependent columns into their own tables, carrying only the key they actually depend on.

```
students (after 2NF)
----------------------
student_id | student_name
-----------+-------------
1          | Alice Chen
2          | Bob Marsh

courses (after 2NF)
-------------------------------------
course_id | course_name  | instructor_name
----------+--------------+----------------
CS101     | Intro to CS  | Prof. Okafor
MATH201   | Calculus II  | Prof. Singh
BIO150    | Cell Biology | Prof. Reyes

enrollments (after 2NF)
--------------------------
student_id | course_id
-----------+----------
1          | CS101
1          | MATH201
2          | CS101
2          | BIO150
```

**What anomaly this removes:** The 2NF step removes partial-dependency redundancy. Specifically:

- *Update anomaly:* Before, changing Alice's name required updating every row where she appeared. Now it's one row in `students`.
- *Deletion anomaly:* Before, if all students dropped CS101, the fact that Prof. Okafor teaches it would disappear. Now that fact lives in `courses`, independent of enrollment.
- *Insertion anomaly:* Before, you could not add a new course to the catalog without inventing a fictitious student enrollment. Now you can insert a row in `courses` freely.

### Third Normal Form (3NF): no transitive dependencies

**The rule:** The table is in 2NF, and every non-key column depends directly on the primary key — not on another non-key column.

Our `courses` table is almost there, but look at it again. Suppose we add a `department` column and a `department_building` column:

```
courses (with department info added)
------------------------------------------------------------------
course_id | course_name  | instructor_name | department | dept_building
----------+--------------+-----------------+------------+-------------
CS101     | Intro to CS  | Prof. Okafor    | CompSci    | Turing Hall
MATH201   | Calculus II  | Prof. Singh     | Math       | Newton Hall
BIO150    | Cell Biology | Prof. Reyes     | Biology    | Mendel Hall
```

Now ask: does `dept_building` depend on `course_id`? Indirectly, yes — but really it depends on `department`. The building is a fact about the department, not about the course. The chain is `course_id → department → dept_building`. That middle arrow, from `department` to `dept_building`, is the transitive dependency.

The tell: if you could determine `dept_building` from a non-key column (`department`) alone, without knowing the primary key (`course_id`), then you have a transitive dependency.

The fix, again, is decomposition:

```
courses (after 3NF)
--------------------------------------------
course_id | course_name  | instructor_name | department
----------+--------------+-----------------+-----------
CS101     | Intro to CS  | Prof. Okafor    | CompSci
MATH201   | Calculus II  | Prof. Singh     | Math
BIO150    | Cell Biology | Prof. Reyes     | Biology

departments (after 3NF)
-----------------------------
department  | dept_building
------------+--------------
CompSci     | Turing Hall
Math        | Newton Hall
Biology     | Mendel Hall
```

**What anomaly this removes:** The 3NF step removes transitive-dependency redundancy. If CompSci moves to a new building, you change one row in `departments`. Before, you'd have to update every CS course row. If all CS courses were ever deleted, you'd also lose the fact that CompSci lives in Turing Hall. Now that fact is safe in its own table.

### Boyce-Codd Normal Form (BCNF): the stricter cousin

BCNF tightens the 3NF rule slightly. In 3NF, there is a narrow exception: a transitive dependency through a non-key column is tolerated if the right side is part of a candidate key. BCNF closes this loophole: every functional dependency must have a superkey on its left side, full stop.

In practice, the difference between 3NF and BCNF rarely matters for straightforward tables. It shows up in tables with multiple overlapping candidate keys, which is uncommon in everyday application schemas. For rung 2, the practical takeaway is: reach 3NF by default, be aware BCNF exists and is slightly stricter, and do not worry about the edge case until you are staring at it concretely.

### The three anomalies as the *why*

It is tempting to memorize the forms as rules and apply them mechanically. Resist this. The forms are just names we give to the solutions. What you actually want to internalize are the three failure modes, because you will feel them before you can name them.

**Update anomaly.** The same fact lives in multiple rows. You change one and miss another. Now your database contains a contradiction. This is the most common and the most insidious because it is often silent — nobody knows the data is wrong. In the sticky-note analogy: you updated 47 of the 48 sticky notes. The 48th is still wrong. Nobody knows about the 48th.

**Insertion anomaly.** You want to record a real-world fact, but you cannot insert it without also fabricating another, unrelated fact. In the pre-2NF `enrollments` table, you cannot add a new course to the catalog without simultaneously inventing a fake student enrollment. The schema has coupled two independent concerns — the existence of a course and the existence of an enrollment — into one row. You are forced to lie to tell the truth.

**Deletion anomaly.** You delete what you mean to delete, and something else disappears silently. The last student drops CS101. The enrollment row is gone. And with it, the fact that Prof. Okafor teaches CS101 is also gone, even though nobody intended to delete that. The schema mixed two independent facts — who enrolled, and who teaches — into a single row.

When you look at a table and feel vague discomfort, run the three anomaly checks. "What happens if I update this column on just one row?" "What do I have to invent to insert a row?" "What unrelated fact do I lose if I delete this row?" The answers will tell you where your dependencies are tangled.

### Normalization is a spectrum, not a finish line

3NF is the conventional stopping point for most application schemas. It eliminates the most painful class of redundancy without producing so many tables that every query becomes a seven-way join. It is not a moral position. It is a practical default.

Higher normal forms exist (4NF, 5NF, domain-key normal form) and address even more subtle dependency anomalies involving multi-valued dependencies and join dependencies. These are rarely the right answer for production application schemas. They produce deeply fragmented data that is hard to query and hard to understand.

More importantly, you will sometimes deliberately stop before 3NF, or even deliberately denormalize a table that was once in 3NF, because the read workload demands it. A reporting table that is queried a million times a day and written once an hour might deliberately copy `student_name` next to each enrollment row so reports can avoid a join. This is not a mistake. It is a deliberate tradeoff, taken with open eyes, with a named strategy for keeping the copies in sync. Rung 4 is entirely about how and when to make that trade. For now, understand that 3NF is the baseline you start from, not the ceiling you aspire to.

---

## The workflow (copy this)

Follow this procedure every time you encounter a table that feels wrong, or every time you are designing a table from scratch with more than a few columns.

1. **Write down the candidate key first.** Before you can evaluate 2NF, you need to know what uniquely identifies a row. If you cannot name the key, stop here. A table without a clear key is not even in 1NF in spirit.

2. **Check for repeating groups.** Are there column groups like `course1_id, course2_id, course3_id`? Are there columns that contain comma-separated lists? Are there JSON columns stuffing multiple instances of the same sub-structure? If yes, ungroup: move the repeating structure to its own table with a foreign key back to the parent.

3. **Check for partial dependencies (2NF).** For every non-key column, ask: does this column depend on the entire key, or only on part of it? List any partial dependencies you find. For each, split the dependent columns into a new table with the partial key as its primary key.

4. **Check for transitive dependencies (3NF).** For every non-key column pair (A, B), ask: can I determine B from A alone, without knowing the primary key? If yes, that is a transitive dependency. Move B — and all columns that depend on A — into a new table keyed by A.

5. **Re-run the three anomaly checks on each resulting table.** "What happens if I update one row here but not others?" "What do I have to invent to insert a row?" "What do I lose if I delete a row?" If the answers are clean, you are done. If not, repeat from step 2.

6. **Name the keys explicitly.** Every table that results from normalization should have a named primary key and named foreign keys. Write them down. This is part of the artifact.

---

## Produce the artifact

Work through this template with any wide, messy table you encounter. The artifact is the before table, the step ladder, and the after tables with their keys called out.

```
=================================================================
NORMALIZATION STEP LADDER
=================================================================

BEFORE TABLE
-------------------------------------------------------------------
<table_name> (unnormalized)

Columns: <list all columns>
Candidate key: <what you think uniquely identifies a row, or UNCLEAR>
Obvious problems: <what looks wrong at a glance>

-------------------------------------------------------------------
STEP 1 — Apply 1NF
-------------------------------------------------------------------
Problem found: [Repeating group / Non-atomic value / No clear key]
Anomaly this causes: <describe one concrete anomaly>
Action: <what you did — e.g., "extracted courses into a separate table with student_id FK">
Result tables: <list tables with columns>
New key(s): <name each>

-------------------------------------------------------------------
STEP 2 — Apply 2NF
-------------------------------------------------------------------
Problem found: Partial dependency — [column X] depends only on [part of key], not full key
Anomaly this causes: <e.g., "deleting last enrollment destroys the instructor fact">
Action: <e.g., "moved course_name and instructor_name to a courses table keyed by course_id">
Result tables: <list tables with columns>
New key(s): <name each>
Foreign keys added: <list>

-------------------------------------------------------------------
STEP 3 — Apply 3NF
-------------------------------------------------------------------
Problem found: Transitive dependency — [column B] depends on [column A], not on primary key
Anomaly this causes: <e.g., "updating dept building requires touching every course row">
Action: <e.g., "extracted department info into a departments table">
Result tables: <list tables with columns>
New key(s): <name each>
Foreign keys added: <list>

-------------------------------------------------------------------
ANOMALY CHECKS ON FINAL TABLES
-------------------------------------------------------------------
Update anomaly: <none / describe residual risk if any>
Insertion anomaly: <none / describe residual risk if any>
Deletion anomaly: <none / describe residual risk if any>

-------------------------------------------------------------------
FINAL TABLES
-------------------------------------------------------------------

Table: <table_name>
  Primary key: <column(s)>
  Foreign keys: <column → other_table.column>
  Columns: <list>

Table: <table_name>
  Primary key: <column(s)>
  Foreign keys: <column → other_table.column>
  Columns: <list>

(repeat for each table)

=================================================================
```

### Worked example: a real normalization run

**Starting table** — `order_items` as a developer might naively build it:

```
order_items (unnormalized)
---------------------------------------------------------------------------------
order_id | customer_name | customer_email | product_id | product_name | category
         | product_price | category_manager_email
```

**Step 1 — 1NF check.** Each cell is atomic, and there are no column repetitions. We have a candidate key: `(order_id, product_id)`. No 1NF work needed.

*Anomaly removed: none at this step (already atomic).*

**Step 2 — 2NF check.** Non-key columns:

- `customer_name`, `customer_email` — depend only on `order_id`, not on `product_id`. Partial dependency.
- `product_name`, `product_price`, `category` — depend only on `product_id`, not on `order_id`. Partial dependency.
- `category_manager_email` — depends only on `product_id` (and transitively on `category`). Partial dependency.

Action: extract customers and products into their own tables.

```
customers
  PK: customer_id
  Columns: customer_id, customer_name, customer_email

products
  PK: product_id
  Columns: product_id, product_name, product_price, category, category_manager_email

order_items
  PK: (order_id, product_id)
  FK: order_id → orders.order_id
  FK: product_id → products.product_id
  Columns: order_id, product_id, quantity, unit_price_at_time_of_order
```

*Anomaly removed (update): changing a customer's email no longer requires touching every order row. Anomaly removed (insertion): a new product can be added to the catalog without inventing a fake order.*

**Step 3 — 3NF check on `products`.** Is there a transitive dependency? Yes: `category_manager_email` depends on `category`, not directly on `product_id`. The chain is `product_id → category → category_manager_email`.

Action: extract categories.

```
categories
  PK: category
  Columns: category, category_manager_email

products (after 3NF)
  PK: product_id
  FK: category → categories.category
  Columns: product_id, product_name, product_price, category
```

*Anomaly removed (update): changing the category manager requires updating one row in `categories`, not every product row. Anomaly removed (deletion): deleting a product category's last product no longer destroys the manager assignment.*

**Final tables and keys:**

- `customers` — PK: `customer_id`
- `orders` — PK: `order_id`, FK: `customer_id → customers.customer_id`
- `products` — PK: `product_id`, FK: `category → categories.category`
- `categories` — PK: `category`
- `order_items` — PK: `(order_id, product_id)`, FK: `order_id → orders.order_id`, FK: `product_id → products.product_id`

---

## Pitfalls

**Pitfall 1: Normalizing past the point of usefulness with no workload reason**

The tell: you can point to a formal rule being satisfied but cannot point to a concrete anomaly being prevented. You have split `first_name` and `last_name` into a `name_parts` table. You have a `boolean_values` table with two rows: true and false.

Fix: normalize to remove a real anomaly, not to satisfy a formal rule for its own sake. If no update, insertion, or deletion anomaly exists, the form is already sufficient. Do not split further.

**Pitfall 2: Confusing derived columns with redundancy**

The tell: you have a `total_price` column in `order_items` that is `quantity * unit_price`, and you are tempted to "normalize it out" because it can be computed. But you then realize every read has to compute it on the fly.

Fix: derived values are not the same as redundant facts. A derived column is redundant only if its staleness would be silent corruption — that is, if it could drift out of sync with no way to detect or repair it. A value that is always recomputed on read is not a source-of-truth problem; it is just a cache question. Decide whether to store or compute based on workload, not on normalization theory.

**Pitfall 3: Forgetting that a real key is needed before 2NF even applies**

The tell: you are trying to find partial dependencies on a composite key, but you never confirmed that the composite key actually uniquely identifies rows. You discover duplicates in production. Or you realize the key you chose is unstable (e.g., a natural key that gets reassigned).

Fix: before any normalization analysis, identify and enforce the candidate key. Add a surrogate key if no stable natural key exists. Without a reliable key, 2NF analysis is meaningless because you cannot reason about what is "dependent on the full key" if the key does not reliably identify rows.

**Pitfall 4: Over-splitting into joins nobody queries**

The tell: a simple list-users page now requires five joins. A developer asks why the address is in a separate `postal_addresses` table and you cannot name the anomaly it was preventing. The joins are slower than the update anomaly was painful.

Fix: normalize to prevent real anomalies for your real update patterns. If an address is queried as part of the user on 100% of reads and updated independently less than once a year, embedding it may be right. Normalization is a tool for managing update semantics, not an obligation to split every conceivable entity.

**Pitfall 5: Treating 3NF as morally superior to a deliberate denormalization**

The tell: a senior engineer proposes duplicating `customer_name` onto each `order` row for reporting performance, and you object on "normalization grounds" without calculating the actual anomaly cost. The table is written once and read a million times. The name changes at most once a year. The reporting team has been waiting five seconds per page load.

Fix: 3NF is a starting point, not an ending point. A deliberate denormalization that names its source of truth, defines its sync mechanism, and documents its staleness window is not a violation of anything. It is engineering. The problem is unintentional redundancy — copies that nobody acknowledged, copies without a sync strategy, copies waiting to contradict each other silently.

**Pitfall 6: Applying 2NF analysis to a single-column key and finding phantom problems**

The tell: you have a table with a single-column surrogate key (`id`), and you are hunting for partial dependencies. There are none, because partial dependencies only arise when the key is composite. You waste an hour looking for something that cannot exist.

Fix: if the primary key is a single column, the table is automatically in 2NF. Move directly to the 3NF check — hunt for transitive dependencies between non-key columns.

---

## Terms used

- **Normalization** — arranging data so each fact lives in exactly one place, removing redundancy form by form.
- **First normal form (1NF)** — eliminates repeating groups; each column holds a single atomic value, and a candidate key exists.
- **Second normal form (2NF)** — eliminates partial dependencies; every non-key column depends on the whole composite key, not just part of it. Only relevant when the key is composite.
- **Third normal form (3NF)** — eliminates transitive dependencies; every non-key column depends directly on the primary key, not on another non-key column.
- **BCNF** — Boyce-Codd normal form, a stricter variant of 3NF: every functional dependency must have a superkey on the left side, closing a narrow loophole 3NF leaves open with overlapping candidate keys.
- **Update anomaly** — when the same fact is stored in multiple places and a change to one copy is not propagated to the others, producing a contradiction.
- **Insertion anomaly** — when a fact cannot be recorded without simultaneously fabricating an unrelated fact, because both are coupled in the same row.
- **Deletion anomaly** — when deleting a row to remove one fact silently destroys an unrelated fact that happened to share the row.
- **Partial dependency** — a relationship where a non-key column depends on only part of a composite primary key, not the whole key.
- **Transitive dependency** — a relationship where a non-key column B is determined by another non-key column A, rather than directly by the primary key.
- **Primary key** — the attribute or set of attributes that uniquely identifies each row; must be stable, unique, and never reused.
- **Surrogate key** — a generated identifier (like an auto-increment id or UUID) used as the primary key instead of a natural value.
- **Natural key** — a key drawn from real-world data (like an email or a product SKU); risky because such values can change or be reused.
- **Foreign key** — a column that references a primary key in another table; an enforceable promise that the referenced row exists.
- **Referential integrity** — the guarantee that every foreign key points to a row that actually exists.
- **Candidate key** — any minimal set of columns that uniquely identifies rows; a table may have several, one of which is chosen as the primary key.
- **Functional dependency** — a relationship where knowing the value of one column (or set of columns) determines the value of another column.
- **Derived value** — a value computable from other stored data; safe to recompute on demand, so drift is a staleness question, not a corruption question.
- **Source of truth** — the authoritative copy of a fact; when a fact has one source of truth and all other representations are derived from it, drift is detectable. When there are two competing sources of truth, one of them is wrong.
- **Denormalization** — deliberately duplicating or precomputing data to make reads cheaper, at the cost of keeping copies in sync. The subject of rung 4.
- **Access pattern** — the set of queries (reads and writes) a feature actually issues against the schema; the primary signal for how far to normalize or denormalize.

---

## Going deeper

**Read:** If you want to see the original formulation, E.F. Codd's 1970 paper "A Relational Model of Data for Large Shared Data Banks" is the source. It is dense but short. The normalization forms appear in his 1971 and 1972 follow-ups. You do not need to read them to use the forms, but reading them once demystifies the terminology.

**Practice:** Take any real table from a project you have worked on — an orders table, a users table, a products table. Run it through the three-step ladder in the artifact template. Write out the anomaly that each step removes. If you cannot name a concrete anomaly, the step may not have been necessary. Do this with three different tables until the anomaly checks become automatic.

**Practice:** Find a schema with a composite key (a join table, an inventory table, an event-attendance table). List every non-key column and write down whether it depends on the full key or only part of it. If you find a partial dependency, decompose it and verify that the three anomaly checks pass on the resulting tables.

**Bridge to rung 3:** 3NF guarantees that your data is honest. It does not guarantee that your queries are fast. The next rung asks a completely different question: given the queries your feature actually runs, is this schema shaped the right way to serve them? A perfectly normalized schema can be a performance disaster for the wrong access pattern. Rung 3 introduces the idea of modeling for the query — reading a schema not just for integrity, but for what the database will have to do to answer the question you are asking.

The central skill of rung 3 is developing a nose for the N+1 query problem: fetching a list of entities, then issuing one query per entity to get a related fact. That smell does not appear in normalization theory at all. It appears the moment you start thinking about how the schema actually gets used. Get comfortable with the normalized foundation here, and rung 3 will make immediate sense.
