# Entities, Attributes, Relationships: Your First Honest Model

> **The schema is the floor plan you draw before pouring concrete**: get it wrong on paper and you spend the next two years jackhammering load-bearing walls.

**Tier:** Beginner  ·  **Lesson handle:** An entity-relationship sketch of a familiar domain — every entity with attributes, every relationship labeled by cardinality, primary keys marked, foreign keys drawn as arrows, join tables made explicit, and one surrogate-vs-natural-key choice justified.

---

## Intuition

Imagine you are hired to redesign a small public library. On your first day you walk through the building and take notes. You notice *things*: shelves of books, a wall of membership cards, a stack of checkout slips, a room of staff desks. Then you notice *facts about those things*: each book has a title, an ISBN, a publication year. Each member has a name, an email, a join date. Each checkout slip records which book went home with which member, and when it is due back.

Finally you notice *connections*: a member can check out many books at once; a book can be checked out by many different members over its lifetime; a staff member manages exactly one branch, and a branch has exactly one manager.

That is the whole job. Things, facts about things, and connections between things. When you sit down to design a database schema, you are doing exactly this walk-through — except instead of a physical building you are walking through a domain described in plain language, and instead of a notepad you are producing a drawing that a database engine can enforce.

The drawing is called an **entity-relationship sketch**, and it is the first honest answer to the question "what is this system actually storing?" Before you write a single `CREATE TABLE`, before you pick a framework or a cloud provider, you need this drawing. It does not need to be beautiful. It needs to be honest.

The reason this matters so much — the reason the whole guide opens here — is that a schema is not like application code. You can refactor a function in an afternoon. You can rename a variable across ten files in minutes. But a schema that has been running in production for a year with a million rows in it is concrete that has already cured. Every mistake you baked in is now structural. So the discipline of drawing before building is not perfectionism; it is the minimum viable caution.

---

## What's actually happening

### Entities are the nouns

An **entity** is a distinguishable thing in your domain that you need to store data about. A good rule of thumb: if you would give it a row in a table, it is an entity. Users are entities. Orders are entities. Products are entities. Reviews are entities.

What is *not* an entity? A single fact — a number, a name, a timestamp — is an **attribute**, not an entity. The user's email address is not an entity; it is a fact stored *about* a user. The date an order was placed is not an entity; it is a fact stored *about* an order. The confusion between entities and attributes is one of the two most common beginner mistakes (the other is conflating a relationship with an entity, covered below in Pitfalls). When you are unsure, ask: "Would I ever need to query this thing independently, relate it to many different other things, or track facts *about it* separately?" If yes, it is an entity. If it is just a descriptor, it is an attribute.

Entities become tables in a relational model. Each row is one instance of that entity.

### Attributes are the facts

An **attribute** is a single fact stored about an entity. It maps to a column in a table (or a field in a document). The keyword is *single*: one column, one fact, one value per row.

This constraint — one value per cell — is actually the root of first normal form, which you will study deeply in rung 2. For now, just notice that the moment you find yourself wanting to store a list inside a single cell ("comma-separated tags", "a JSON array of phone numbers", "a pipe-delimited list of permissions"), you have spotted an entity masquerading as an attribute. Lists mean there is another entity hiding inside what you thought was a simple fact.

Attributes have types: a string, a number, a date, a boolean. Choosing the right type is part of modeling — a phone number stored as an integer loses leading zeros and cannot hold international formatting; an email stored without a case-insensitive uniqueness constraint will give you duplicate users. These decisions feel small but they are structural.

### Relationships are the connections

A **relationship** is a connection between two (or occasionally more) entities. "A user places orders" is a relationship between the User entity and the Order entity. "A product belongs to a category" is a relationship between Product and Category.

Relationships have two important properties: a name and a **cardinality**. The name comes from reading the domain sentence naturally: "user places order", "product belongs to category", "student enrolls in course". The cardinality says *how many* of one side can relate to *how many* of the other.

### Cardinality: the spectrum from one to many

Cardinality is not a binary — it is a spectrum with three main shapes, and reading it wrong is the most expensive diagramming error you can make.

**One-to-one (1:1).** One instance of A relates to exactly one instance of B, and vice versa. A user profile and a user's private settings object. A country and its capital city (if you model them separately). One-to-one relationships are rarer than they look, and when you see them you should ask whether the two entities could just be merged. Sometimes there is a good reason to keep them separate — different access patterns, different security scopes, an optional extension that most rows don't have — but you should name the reason explicitly.

**One-to-many (1:N).** One instance of A relates to many instances of B, but each instance of B relates to exactly one A. This is the workhorse of relational modeling. A customer has many orders; each order belongs to exactly one customer. A blog post has many comments; each comment belongs to exactly one post. In a relational database this is implemented by putting a **foreign key** on the "many" side (the order, the comment) pointing back to the "one" side (the customer, the post).

**Many-to-many (M:N).** One instance of A can relate to many instances of B, *and* one instance of B can relate to many instances of A. A student enrolls in many courses; a course has many students enrolled. An article can have many tags; a tag can be on many articles. A product can appear in many orders; an order can contain many products.

Here is the most important thing to internalize about many-to-many: **a relational database cannot store a many-to-many relationship directly between two tables.** The relationship itself has to become a third thing — a **join table** — that holds one row per pair. That join table almost always has attributes of its own. For student-course enrollment, the join table is `enrollments`, and it stores not just which student and which course but also the grade, the enrollment date, whether the student is auditing or for credit. The join table is not a technicality; it is a real entity in your domain. The sentence just didn't say it out loud.

Whenever you identify a many-to-many relationship, your next question must be: "What do I need to know *about this connection*?" The answer tells you what attributes live on the join table.

### Identity: giving each entity a stable address

Every entity needs a **primary key** — an attribute (or combination of attributes) that uniquely identifies each row. The primary key is the address of the row. Other tables will point to it. It must be stable (never changing after it is assigned), unique (no two rows share it), and never reused (if a row is deleted, its key is retired, not handed to a new row).

This leads to a practical choice you will make on every entity: **natural key vs surrogate key**.

A **natural key** is a key drawn from real-world data. An email address could be a natural key for a user. An ISBN could be a natural key for a book. A social security number could be a natural key for a person. Natural keys are appealing because they are meaningful — you can read one and know what it refers to without joining to another table.

The problem is that real-world data changes, gets duplicated, or violates uniqueness in ways that surprise you later. Emails change when people switch providers or get married. ISBNs have historical formatting inconsistencies. SSNs have reuse and fraud complications. A key that is correct today and wrong in two years is a structural defect, because every foreign key in your system that pointed to it must now be updated too.

A **surrogate key** is a generated identifier with no business meaning — an auto-incrementing integer, a UUID, or some other generated value. It is stable by design: nothing in the real world can change it, because it corresponds to nothing in the real world. The tradeoff is that it is opaque — seeing `42` or `a3f7c891-...` tells you nothing — but that opacity is the point. Surrogates are almost always the safer default.

**Composite keys** exist too: a primary key made of two or more columns together. The enrollment join table naturally uses `(student_id, course_id)` as its composite key, because the same student should not appear twice in the same course. Composite keys are correct in these cases, but they make foreign keys more complex (everything that points to this row must carry all columns) and can become awkward when three or four columns are needed.

The choice is not always obvious and does not need to be absolutist. You can give a surrogate key as the primary key *and* put a unique constraint on the natural key as well, enforcing business uniqueness without depending on the natural key for references. This is frequently the best of both worlds.

### Foreign keys: an enforceable promise

A **foreign key** is a column in one table that holds the primary key of a row in another table. It is a promise: "this row refers to that row, and that row exists." The database can enforce this promise — it is called **referential integrity** — and you should let it.

When you declare a foreign key, you also declare what happens when the referenced row is deleted. This is not a detail; it is policy. The three main options:

- `ON DELETE RESTRICT` (or `NO ACTION`): refuse to delete the parent row if any child rows reference it. The library cannot delete a member who still has books checked out.
- `ON DELETE CASCADE`: automatically delete all child rows when the parent is deleted. If a blog post is deleted, delete all its comments too.
- `ON DELETE SET NULL`: set the foreign key column to NULL in the child rows when the parent is deleted. If a staff member leaves, their authored articles' `author_id` becomes NULL (they become anonymous).

Choosing wrong here causes real harm. Cascade when you should restrict and you silently destroy data. Restrict when you should cascade and you leak orphaned rows. Set null when you should restrict and you break query invariants. The choice should be documented alongside the schema, not buried in migration files.

---

## The workflow (copy this)

Follow these seven steps every time you model a new domain from a plain-language description.

**Step 1: List the nouns.**
Read the domain description slowly. Underline every noun that seems like something the system needs to store independently. Write them down as entity candidates. Do not filter yet — just collect.

**Step 2: Attach facts to each entity.**
For each entity candidate, list what you need to know *about* it. These become attribute candidates. If an "attribute" is itself a thing with multiple facts about it, it is probably another entity. If an "attribute" is really a list, see step 5.

**Step 3: Draw the connections.**
Read the domain description again. Find every sentence that connects two nouns: "a user places an order", "a post has comments", "a student enrolls in a course". Draw a line between each pair of entities. Name the line from the domain sentence.

**Step 4: Label the cardinality.**
For each connection, read it in both directions and ask: can one A relate to many Bs? Can one B relate to many As? Assign 1:1, 1:N, or M:N. Write the labels on both ends of the line.

**Step 5: Surface every M:N as a join table.**
For each many-to-many, create a new entity (the join table). Name it from the relationship (enrollment, order_line, article_tag). Ask what attributes live on this join table — they are facts about the *connection*, not about either entity alone. Add them to the join table's attribute list.

**Step 6: Assign primary keys.**
For each entity, decide on a primary key. Default to a surrogate (auto-increment or UUID) unless there is a clear, stable natural key with good uniqueness properties. For join tables, decide between a composite key of the two foreign keys or a separate surrogate; composite is usually fine and cleaner. Mark the primary key on your diagram (usually with PK).

**Step 7: Draw the foreign keys as arrows.**
For every 1:N relationship, add a foreign key column to the "many" side pointing at the "one" side's primary key. For every join table, add two foreign key columns pointing at the two parent entities. Draw these as arrows on your diagram. For each arrow, note the `ON DELETE` behavior alongside it.

After step 7, check: every relationship in the domain is represented. Every M:N is resolved to a join table. Every table has a primary key. Every FK has an `ON DELETE` policy. That is a complete first sketch.

---

## Produce the artifact

Use this template as your starting point. Fill in your domain's entities, attributes, and relationships. The format is plain text so you can do it in any editor; convert to a visual tool (dbdiagram.io, draw.io, or your database IDE's diagram view) once the thinking is done.

```
ENTITY: <EntityName>
  PK: <key_column>   [surrogate: auto-increment int | uuid]
                     [natural: <field> — justified because: <reason it is stable>]
  Attributes:
    - <column_name>  <type>   [unique?] [nullable?]
    - <column_name>  <type>   [unique?] [nullable?]
    ...

ENTITY: <EntityName>
  PK: ...
  Attributes:
    ...

JOIN TABLE: <join_table_name>   (resolves M:N between <EntityA> and <EntityB>)
  PK: (<fk_a>, <fk_b>)         [or surrogate if needed]
  FK: <fk_a> → <EntityA>.pk    ON DELETE <RESTRICT|CASCADE|SET NULL>
  FK: <fk_b> → <EntityB>.pk    ON DELETE <RESTRICT|CASCADE|SET NULL>
  Attributes (facts about the connection):
    - <column_name>  <type>
    ...

RELATIONSHIP: <EntityA> →1:N→ <EntityB>
  FK on <EntityB>: <fk_column> → <EntityA>.pk   ON DELETE <policy>
  Cardinality note: one <EntityA> has many <EntityB>; each <EntityB> belongs to exactly one <EntityA>

RELATIONSHIP: <EntityA> →M:N→ <EntityB>
  Resolved by JOIN TABLE: <join_table_name>
  (see join table entry above)

KEY CHOICE NOTE:
  <EntityName>: using surrogate key because <reason>
              / using natural key <field> because <reason it is stable>
```

**Worked mini-example — a blogging platform:**

```
ENTITY: User
  PK: id   [surrogate: auto-increment int]
  Attributes:
    - email        text     [unique] [not nullable]
    - display_name text     [not nullable]
    - created_at   timestamptz

ENTITY: Post
  PK: id   [surrogate: auto-increment int]
  Attributes:
    - title        text     [not nullable]
    - body         text
    - published_at timestamptz [nullable — null means draft]
    - author_id    int      [FK → User.id]

ENTITY: Tag
  PK: id   [surrogate: auto-increment int]
  Attributes:
    - name  text  [unique] [not nullable]

JOIN TABLE: post_tags   (resolves M:N between Post and Tag)
  PK: (post_id, tag_id)
  FK: post_id → Post.id    ON DELETE CASCADE
  FK: tag_id  → Tag.id     ON DELETE RESTRICT
  (no extra attributes — the connection itself is the fact)

RELATIONSHIP: User →1:N→ Post
  FK on Post: author_id → User.id   ON DELETE RESTRICT
  Note: cannot delete a user who has authored posts

RELATIONSHIP: Post →M:N→ Tag
  Resolved by: post_tags

KEY CHOICE NOTE:
  User: surrogate id as PK; email stored with unique constraint separately.
        Email changes (name change, provider change) — safe to update without
        cascading through foreign keys.
  Tag: surrogate id as PK; name has unique constraint. Tag names could be
       renamed without touching post_tags.
```

```mermaid
erDiagram
    USER ||--o{ POST : authors
    POST }o--o{ TAG : "tagged with"
    POST ||--o{ POST_TAGS : ""
    TAG ||--o{ POST_TAGS : ""

    USER {
        int id PK
        text email UK
        text display_name
        timestamptz created_at
    }
    POST {
        int id PK
        text title
        text body
        timestamptz published_at
        int author_id FK
    }
    TAG {
        int id PK
        text name UK
    }
    POST_TAGS {
        int post_id FK
        int tag_id FK
    }
```
*The blogging schema above: `post_tags` is the join table the many-to-many between Post and Tag actually requires.*

---

## Pitfalls

**Pitfall 1: Stuffing a list into a single column.**
The tell: you have a column called `tags`, `permissions`, `phone_numbers`, or `categories` that holds a comma-separated string, a JSON array, or any multi-value encoding.
Fix: extract the list into its own entity and resolve the relationship. If each item in the list is just a string with no attributes, a join table with a `value` column suffices. If items have multiple attributes, you have a full entity on your hands. This is almost always how it works out — what looks like a list at first reveals attributes when you ask "what do I need to know about each one?"

**Pitfall 2: Using a mutable natural key as the primary key.**
The tell: you chose `email` as the PK for `users`, or `username`, or `slug`, and now your foreign keys all carry that string rather than an integer or UUID.
Fix: add a surrogate key as the PK and put a unique constraint on the natural key. References in other tables point to the surrogate. The natural key can now be updated in one place without cascading changes through every FK in the system. The refactor is cheap now; it is expensive after millions of rows exist.

**Pitfall 3: Forgetting the join table on a many-to-many.**
The tell: you have `students` and `courses` and a column `course_ids` on the student or `student_ids` on the course (see Pitfall 1), or you try to put a FK directly on one side without realizing one student maps to many courses.
Fix: pause and ask "can one student be in multiple courses?" and "can one course have multiple students?" Both yes means M:N. Create the `enrollments` join table. Ask what you need to know about each enrollment. Write it down.

**Pitfall 4: Modeling a relationship as an entity, or an entity as a relationship.**
The tell: you have an entity called `UserHasProduct` with only two columns — `user_id` and `product_id` — and nothing else, and you are unsure why it exists. Or conversely, you have what should be a join table but you modeled it as a column on one of the parent entities.
Fix: the test is simple. Does this thing have facts of its own (beyond the two keys), or does it accumulate over time (many rows per pair)? If yes to either, it is a real entity (the join table variety). If it is truly just "user owns product" with a timestamp at most, the join table is correct — it is fine to have a join table with only FKs and a created_at.

**Pitfall 5: Leaving foreign keys unenforced.**
The tell: you designed foreign keys in your diagram but did not actually declare them in the schema, relying on the application to maintain consistency. Six months later a bug in a migration script leaves orphaned rows. Queries silently produce wrong results.
Fix: declare every FK in the schema with the intended `ON DELETE` behavior. Let the database refuse bad inserts. "We'll handle it in the application" is a bet against every future developer, every batch job, every direct database admin operation that will ever touch the data.

**Pitfall 6: Assigning `ON DELETE CASCADE` without reading it aloud.**
The tell: you added `ON DELETE CASCADE` because it was the default or it seemed convenient. You did not ask "if I delete a user, do I want to automatically delete all their orders?"
Fix: read every cascade rule aloud as a business sentence. "Deleting a user deletes all their orders." "Deleting a post deletes all its comments." If the sentence sounds alarming, it is alarming. Use `RESTRICT` and handle the cleanup explicitly in the application or a controlled migration.

---

## Terms used

- **Entity** — a thing in the domain you store data about (a user, an order); becomes a table.
- **Attribute** — a single fact stored about an entity, mapped to a column or field.
- **Relationship** — a connection between entities, characterized by its cardinality and often enforced by a foreign key.
- **Cardinality** — how many of one entity relate to another: one-to-one, one-to-many, or many-to-many.
- **Join table** — an intermediary table that resolves a many-to-many relationship into two one-to-many relationships.
- **Primary key** — the attribute (or set) that uniquely identifies a row; must be stable, unique, and never reused.
- **Surrogate key** — a generated identifier (like an auto-increment id or UUID) used as the primary key instead of a natural value.
- **Natural key** — a key drawn from real-world data (like an email); risky because such values can change or be reused.
- **Foreign key** — a column that references a primary key in another table; an enforceable promise that the referenced row exists.
- **Referential integrity** — the guarantee that every foreign key points to a row that actually exists.
- **Normalization** — arranging data so each fact lives in exactly one place, removing redundancy form by form. (Explored in depth starting at rung 2.)
- **First normal form (1NF)** — eliminates repeating groups; each column holds a single atomic value. (The immediate next stop after this lesson.)

---

## Going deeper

**Read:** The classic introduction to entity-relationship modeling is Peter Chen's original 1976 paper "The Entity-Relationship Model — Toward a Unified View of Data." It is short, readable, and shows you the formal notation that most modern diagramming tools inherit. You do not need it to proceed, but reading it once makes all the diagram conventions click into place.

**Practice:** Take any app you use daily — a to-do list, a music streaming service, a ticket-booking site — and write out its ER sketch from scratch before looking anything up. List the nouns you interact with as a user. Identify their attributes. Find every relationship and label the cardinality. Surface every join table. Then look up any public schema or data model for that app if one exists and compare. The gaps between your model and theirs are the lesson.

**Bridge to rung 2 — Normalization and the Shape of Truth:**
Once you have a sketch, you will discover that some entities contain redundancy. A book's author name might appear in both the `books` table and an `authors` table. An order's shipping address might duplicate the customer's address. These redundancies are not accidents — they are what happens when you model quickly and honestly. Normalization is the discipline of finding and eliminating them systematically, one form at a time.

The way you will feel the problem before you understand the theory: try to update the author's name in your schema and realize you have to change it in three places, and there is nothing stopping you from changing it in two and missing the third. That inconsistency — one fact, multiple locations, getting out of sync — is called an **update anomaly**, and it is the engine that drives everything in rung 2.

Come to rung 2 with your ER sketch and at least one example of redundancy you can already see in it. The lesson will give it a name and a systematic cure.
