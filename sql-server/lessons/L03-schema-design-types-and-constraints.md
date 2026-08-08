# Schema Design, Data Types, and Constraints
> **Front-load correctness into the schema**: Pick types that fit the data, enforce every business rule as a constraint, and let the engine do the policing instead of trusting application code.

**Tier:** Novice  ·  **Lesson handle:** Design and create a small normalized schema (3–5 related tables) from a real-world spec, enforce every business rule with the right constraint rather than application code, and write a CHECK and a foreign key that reject bad data on insert.

---

## Intuition

Think of a database schema the way a good contractor thinks about building a house. You could skip the blueprints, cut every board on-site by eye, and rely on the painter to fix gaps. The house might stand for years. But when the client wants a wall moved or an inspector shows up, you'll pay for every shortcut you took at the start.

Schema design is the blueprint. The data types you choose are the materials — you would not use cardboard where you need concrete just because cardboard is lighter. The constraints are the building codes: not bureaucratic rules for their own sake, but the accumulated wisdom of what happens when walls are not load-bearing or circuits are not grounded. And normalization is the principle that every fact should live in exactly one place — so when a customer changes their address, you change it once, not in forty-seven order rows.

Most beginners treat the database like a passive storage bucket — put data in, pull data out, let the application handle all the rules. The problem is that applications have many entry points: a web form, a batch import, a developer script run at 2 a.m. to fix "just one record." The only code path that sees every write, without exception, is the database engine itself. Constraints and data types are enforcement that cannot be bypassed. Once you internalize this, you will stop thinking of a schema as a technical detail and start thinking of it as a contract.

---

## What's Actually Happening

### DDL — the language of structure

SQL splits into two main sublanguages. DML (Data Manipulation Language) is the one you have been using: SELECT, INSERT, UPDATE, DELETE — it works with the rows inside tables. DDL (Data Definition Language) works one level up: it creates and modifies the structures that hold those rows. The core DDL verbs are:

- `CREATE TABLE` — define a new table with its columns, types, and constraints.
- `ALTER TABLE` — add or drop columns, constraints, or change column definitions on an existing table.
- `DROP TABLE` — permanently destroy a table and all its data.

DDL is auto-committed in SQL Server: there is no implicit transaction wrapping a `CREATE TABLE`, so you cannot accidentally roll it back. Be deliberate.

### Data types — choosing the right container

Every column has a type that tells SQL Server how much storage to reserve, what operations are valid, and what values are legal. Choosing the wrong type is not just wasteful — it allows data in that column to be wrong in ways the engine will silently accept.

**Integer families**

SQL Server provides several integer sizes:

| Type | Storage | Rough range |
|---|---|---|
| `TINYINT` | 1 byte | 0–255 |
| `SMALLINT` | 2 bytes | ±32 thousand |
| `INT` | 4 bytes | ±2.1 billion |
| `BIGINT` | 8 bytes | ±9.2 quintillion |

Use `INT` as the default. Upgrade to `BIGINT` when you genuinely expect counts above two billion (row IDs in a high-volume event log, for example). Do not use `TINYINT` for a primary key just to save three bytes — you will run out of surrogate keys faster than you expect in any table that grows.

**Exact decimals vs. floating-point**

`DECIMAL(p, s)` (also written `NUMERIC(p, s)`) stores exact values. `p` is the total number of significant digits; `s` is how many are to the right of the decimal point. `DECIMAL(10, 2)` stores values up to 99,999,999.99 exactly. Use this for money, measurements, and anything where rounding error is unacceptable.

`FLOAT` and `REAL` are IEEE 754 floating-point types — they are fast and compact but inherently approximate. `0.1 + 0.2` does not equal `0.3` in floating-point arithmetic. Never store currency in a `FLOAT`. Use `FLOAT` only for scientific data where approximate magnitude is what matters.

**Character data: `VARCHAR` vs. `NVARCHAR`**

This is one of the most consequential choices in schema design:

- `VARCHAR(n)` stores up to `n` bytes of non-Unicode characters (ASCII and the server's default code page). One character typically occupies one byte.
- `NVARCHAR(n)` stores up to `n` Unicode characters using UTF-16 encoding. Most characters occupy two bytes; some (supplementary characters) occupy four. This means `NVARCHAR(100)` can store any character from any language — Chinese, Arabic, emoji — without data loss.

The cost: `NVARCHAR` columns are roughly twice as wide on disk and in memory compared to equivalent `VARCHAR` columns. For a table with hundreds of millions of rows, that is real storage and cache pressure.

The rule of thumb: if users will ever enter data in more than one language, or if your system accepts data from external sources you do not fully control, use `NVARCHAR`. If you are storing internal codes, file paths, or identifiers that are definitively ASCII, `VARCHAR` is appropriate.

`VARCHAR(MAX)` and `NVARCHAR(MAX)` store up to roughly 2 GB of text. Use these only when you truly need document-length text — they have special storage behavior and cannot be indexed directly.

**Date and time types**

SQL Server has a richer date/time palette than many databases:

| Type | What it stores | Storage |
|---|---|---|
| `DATE` | Date only (year, month, day) | 3 bytes |
| `TIME(n)` | Time of day, fractional seconds up to n digits | 3–5 bytes |
| `DATETIME2(n)` | Date + time, fractional seconds, wide range | 6–8 bytes |
| `DATETIMEOFFSET(n)` | Date + time + UTC offset | 8–10 bytes |
| `DATETIME` | Legacy type, lower precision, narrower range | 8 bytes |
| `SMALLDATETIME` | Legacy, minute precision | 4 bytes |

Prefer `DATETIME2` over `DATETIME` for new designs — wider range, higher precision, smaller storage at lower precision settings. Use `DATE` when you truly have no time component (a birth date, a fiscal period). Use `DATETIMEOFFSET` when you need to record the time zone of an event, not just UTC.

Avoid storing dates as `VARCHAR`. It is nearly universal beginner bait. Strings accept '2024-13-45', do not sort chronologically without special handling, and cannot be filtered with date arithmetic.

**BIT**

`BIT` stores a boolean-equivalent value: 0, 1, or NULL. SQL Server is efficient about storage — it packs up to eight BIT columns in a single byte. Use it for true/false flags rather than a `CHAR(1)` with 'Y'/'N', which requires application-level interpretation.

### NULL and three-valued logic

NULL means "unknown" or "not applicable" — it is not zero, not an empty string, not false. This distinction compounds through your schema. A NOT NULL column forces the caller to provide a value; a nullable column allows absence of a value.

As you saw in L02, NULL propagates through comparisons in a way that surprises people: `NULL = NULL` is not TRUE, it is UNKNOWN. This matters when writing CHECK constraints — be deliberate about whether NULL should be allowed in a constrained column.

### Primary keys

A primary key uniquely identifies each row in a table. SQL Server enforces this automatically: it creates a unique index and rejects any INSERT or UPDATE that would produce a duplicate or NULL key value.

**Surrogate vs. natural keys**

A *natural key* is a piece of real-world data that is inherently unique: an email address, a US Social Security number, a product barcode. Natural keys have an appealing quality — they mean something. But they tend to change (people change email addresses), they can be longer than necessary for a join column (a 50-character email vs. a 4-byte INT), and their uniqueness is often softer than it appears (barcodes get recycled, SSNs have been reused historically).

A *surrogate key* is a meaningless integer (or GUID) the database generates purely to serve as an identifier. It never changes, it is compact, and it carries no business meaning that could become wrong. The trade-off is that it requires a join to recover the human-readable identifier.

The practical recommendation for most tables: use a surrogate key as the primary key, and enforce the natural key's uniqueness with a separate UNIQUE constraint. This gives you a stable, compact join column while still preventing duplicates on the real-world identifier.

**IDENTITY columns and sequences**

`IDENTITY(seed, increment)` is SQL Server's built-in auto-increment mechanism. Declare a column as `INT IDENTITY(1,1)` and SQL Server generates a new value automatically on every INSERT, starting at 1 and incrementing by 1. You never supply the value explicitly. Retrieve the last generated value with `SCOPE_IDENTITY()`.

IDENTITY values are not reused when rows are deleted. If you delete rows 8, 9, 10, the next insert gets 11 — not 8. This is correct behavior; surrogate keys should not be reused because old references (in logs, foreign tables, external systems) would then point to the wrong row.

`SEQUENCE` is a newer, more flexible alternative — a standalone object that generates a series of numbers, decoupled from any specific table. Useful when you need to share a counter across multiple tables or generate a number before the INSERT.

### Foreign keys

A foreign key (FK) is a column (or column group) in one table that must match a value in the primary key (or unique key) of another table — or be NULL. It enforces *referential integrity*: you cannot have an order that points to a customer who does not exist.

When you define `FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)`, SQL Server:
1. Rejects any INSERT into the child table where the FK value does not exist in the parent.
2. Rejects any DELETE from the parent table that would leave orphaned rows in the child (unless you configure cascades).

**Cascade options**: `ON DELETE CASCADE` causes SQL Server to automatically delete child rows when the parent row is deleted. `ON DELETE SET NULL` sets the FK column to NULL instead. Use cascades carefully — a single delete can ripple through many rows invisibly.

### UNIQUE constraints

A UNIQUE constraint prevents duplicate values in a column or column combination while allowing NULLs. (By convention, SQL Server allows multiple NULL values in a UNIQUE column — NULL means unknown, and two unknowns are not considered equal.) Use UNIQUE to enforce natural key uniqueness alongside a surrogate primary key.

### CHECK constraints

A CHECK constraint is an arbitrary boolean expression that must evaluate to TRUE (or NULL — the NULL loophole is important) for a row to be accepted. This is where you encode business rules directly into the schema:

```sql
CONSTRAINT chk_order_quantity CHECK (Quantity > 0)
CONSTRAINT chk_status         CHECK (Status IN ('Pending', 'Active', 'Cancelled'))
CONSTRAINT chk_end_after_start CHECK (EndDate IS NULL OR EndDate >= StartDate)
```

CHECK constraints run on every INSERT and UPDATE. If the expression evaluates to FALSE, the statement fails with a constraint violation error. If it evaluates to NULL (because one of the operand columns is NULL), the row is accepted — this is the "NULL loophole." In most cases this is the right behavior: if EndDate is not yet known, we cannot check whether it's after StartDate, so we allow it.

### DEFAULT constraints

A DEFAULT supplies a value automatically when an INSERT does not specify one for that column:

```sql
CreatedAt DATETIME2(0) NOT NULL DEFAULT GETUTCDATE()
IsActive  BIT          NOT NULL DEFAULT 1
```

Defaults make schemas friendlier to evolve — you can add a new NOT NULL column with a DEFAULT to existing tables without rewriting every existing row's INSERT statement.

### Normalization: 1NF through 3NF

Normalization is a formal process of organizing a schema so that each fact is stored exactly once. The "normal forms" are levels of this organization. You need 1NF, 2NF, and 3NF for everyday schema design; higher forms exist but are rarely applied in practice.

**First Normal Form (1NF)**

Every column contains atomic (indivisible) values, and there are no repeating groups. Concretely:
- No column stores a comma-separated list of values (e.g., `Tags = 'sql,database,design'`).
- No repeating column sets (e.g., `Phone1`, `Phone2`, `Phone3` — instead, create a separate Phones table with a FK back to the customer).
- Every row is uniquely identifiable (there is a primary key).

Violation: a `Products` table with a `CategoryList VARCHAR(200)` column. Fix: create a `ProductCategories` table with one row per product-category pair.

**Second Normal Form (2NF)**

Every non-key column depends on the *entire* primary key, not just part of it. This only applies when the primary key is composite (multiple columns). If a column depends only on one part of the composite key, it belongs in a separate table.

Example: an `OrderItems` table keyed on `(OrderID, ProductID)`. If it also stores `ProductName`, that's a 2NF violation — `ProductName` depends only on `ProductID`, not on the full `(OrderID, ProductID)` pair. Move `ProductName` to the `Products` table.

**Third Normal Form (3NF)**

Every non-key column depends directly on the primary key, not transitively through another non-key column. If column C depends on column B, and column B depends on the key, then C is transitively dependent and belongs in its own table.

Example: an `Orders` table that stores `CustomerID`, `CustomerCity`, and `CustomerCountry`. `CustomerCity` and `CustomerCountry` depend on `CustomerID`, not directly on the `OrderID` primary key. Move them to a `Customers` table.

**When deliberate denormalization helps**

Normalization is a correctness tool, not an absolute law. There are legitimate reasons to denormalize:

- **Read performance**: a reporting table that pre-joins several sources avoids expensive joins at query time.
- **Historical accuracy**: an order row might store `UnitPrice` at the time of purchase, even though the product's current price has changed. That is intentional denormalization, not a mistake.
- **Simplified application logic**: sometimes a duplicated summary column (like a `TotalAmount` column on an order) is maintained deliberately for convenience, with a constraint or trigger ensuring it stays correct.

When you denormalize, document it explicitly. Future engineers (including future you) need to know that a redundant column is there by design and how it stays in sync.

---

## The Workflow (copy this)

This is the procedure for designing a schema from a real-world spec. Work through these steps in order.

**1. Read the spec and identify the entities**

Parse the requirements for nouns that have attributes and persist over time. Each entity is probably a table. Write them down as a flat list. Do not jump to SQL yet.

**2. List the attributes of each entity and note their real-world type**

For each entity, write down every piece of information you need to store. For each attribute, ask: is it a number? A date? A short string? A long description? A yes/no flag? Can it be absent? Will it ever contain non-ASCII characters?

**3. Identify relationships between entities**

For each pair of entities, ask:
- Is this one-to-one (one customer has one profile)?
- One-to-many (one customer has many orders)?
- Many-to-many (many orders contain many products)?

One-to-many relationships become a foreign key on the "many" side. Many-to-many relationships become a *junction table* (also called a bridge or association table) with foreign keys to both sides.

**4. Choose surrogate or natural primary keys**

For most tables, add an `INT IDENTITY(1,1)` surrogate key. Identify the natural key separately and mark it for a UNIQUE constraint.

**5. Assign SQL Server types to each column**

Map your real-world type observations to specific SQL Server types. Challenge every `VARCHAR(255)` default — does this column actually need 255 characters? Should it be `NVARCHAR`? Is this a date column disguised as a string?

**6. Write the CREATE TABLE statements in dependency order**

Parent tables (those that will be referenced by FKs) must be created before child tables. No circular dependencies at creation time.

**7. Add constraints**

For every business rule in the spec, ask: can a CHECK constraint enforce this? A NOT NULL? A UNIQUE? A FK? Write the constraint into the table definition.

**8. Test the constraints by trying to break them**

Insert rows that violate each constraint. Verify the engine rejects them with a meaningful error. Then insert valid rows and verify they succeed.

---

## Produce the Artifact

We will build a schema for a small event-ticketing system. The spec:

> Customers purchase tickets for events. Each event takes place at a venue. Each ticket has a seat assignment and a price paid. Customers have a unique email address. Events have a start date and time. A ticket's price must be greater than zero.

**Step 1 — entities**: Customer, Venue, Event, Ticket.

**Step 2 — attributes** (abbreviated):
- Customer: name, email, phone (optional), registration date
- Venue: name, city, country, capacity
- Event: name, venue, start date/time, total capacity (can differ from venue capacity)
- Ticket: customer, event, seat label, price paid, purchase timestamp, status

**Step 3 — relationships**:
- Event is held at one Venue (Event → Venue, many-to-one)
- Customer buys many Tickets (Ticket → Customer, many-to-one)
- Ticket is for one Event (Ticket → Event, many-to-one)

```mermaid
erDiagram
    VENUES ||--o{ EVENTS : hosts
    EVENTS ||--o{ TICKETS : sells
    CUSTOMERS ||--o{ TICKETS : buys
```

*One venue hosts many events; one event and one customer each produce many tickets.*

**Step 4–8 — the DDL**:

```sql
-- =====================================================
-- 1. VENUES
-- No FK dependencies; create first.
-- =====================================================
CREATE TABLE dbo.Venues
(
    VenueID   INT            NOT NULL IDENTITY(1, 1),
    VenueName NVARCHAR(120)  NOT NULL,
    City      NVARCHAR(80)   NOT NULL,
    Country   NVARCHAR(60)   NOT NULL,
    Capacity  INT            NOT NULL,

    CONSTRAINT pk_Venues          PRIMARY KEY (VenueID),
    CONSTRAINT uq_Venues_Name_City UNIQUE (VenueName, City),
    CONSTRAINT chk_Venues_Capacity CHECK (Capacity > 0)
);

-- =====================================================
-- 2. CUSTOMERS
-- No FK dependencies; create before Tickets.
-- =====================================================
CREATE TABLE dbo.Customers
(
    CustomerID      INT             NOT NULL IDENTITY(1, 1),
    FullName        NVARCHAR(150)   NOT NULL,
    Email           NVARCHAR(254)   NOT NULL,   -- RFC 5321 max
    Phone           NVARCHAR(30)    NULL,        -- optional
    RegisteredAt    DATETIME2(0)    NOT NULL
                        CONSTRAINT df_Customers_RegisteredAt DEFAULT GETUTCDATE(),

    CONSTRAINT pk_Customers       PRIMARY KEY (CustomerID),
    CONSTRAINT uq_Customers_Email UNIQUE (Email)
);

-- =====================================================
-- 3. EVENTS
-- References Venues; create after Venues.
-- =====================================================
CREATE TABLE dbo.Events
(
    EventID      INT           NOT NULL IDENTITY(1, 1),
    EventName    NVARCHAR(200) NOT NULL,
    VenueID      INT           NOT NULL,
    StartsAt     DATETIME2(0)  NOT NULL,
    TicketQuota  INT           NOT NULL,   -- may differ from venue capacity

    CONSTRAINT pk_Events            PRIMARY KEY (EventID),
    CONSTRAINT fk_Events_Venue      FOREIGN KEY (VenueID)
                                        REFERENCES dbo.Venues (VenueID),
    CONSTRAINT chk_Events_Quota     CHECK (TicketQuota > 0),
    CONSTRAINT chk_Events_Futureish CHECK (StartsAt >= '2000-01-01')
        -- sanity floor; real systems might enforce StartsAt > GETUTCDATE()
        -- via application logic or a trigger instead, since CHECK cannot
        -- call non-deterministic functions like GETDATE().
);

-- =====================================================
-- 4. TICKETS
-- References both Customers and Events.
-- =====================================================
CREATE TABLE dbo.Tickets
(
    TicketID    INT              NOT NULL IDENTITY(1, 1),
    EventID     INT              NOT NULL,
    CustomerID  INT              NOT NULL,
    SeatLabel   NVARCHAR(20)     NOT NULL,   -- e.g. 'A-14', 'GA'
    PricePaid   DECIMAL(10, 2)   NOT NULL,
    PurchasedAt DATETIME2(0)     NOT NULL
                    CONSTRAINT df_Tickets_PurchasedAt DEFAULT GETUTCDATE(),
    Status      VARCHAR(20)      NOT NULL
                    CONSTRAINT df_Tickets_Status DEFAULT 'Active',

    CONSTRAINT pk_Tickets               PRIMARY KEY (TicketID),
    CONSTRAINT fk_Tickets_Event         FOREIGN KEY (EventID)
                                            REFERENCES dbo.Events (EventID),
    CONSTRAINT fk_Tickets_Customer      FOREIGN KEY (CustomerID)
                                            REFERENCES dbo.Customers (CustomerID),
    CONSTRAINT uq_Tickets_Seat          UNIQUE (EventID, SeatLabel),
        -- one seat per event, one ticket holder
    CONSTRAINT chk_Tickets_Price        CHECK (PricePaid > 0),
    CONSTRAINT chk_Tickets_Status       CHECK (Status IN ('Active', 'Cancelled', 'Used'))
);
```

**Insert and constraint verification**

```sql
-- Insert a venue
INSERT INTO dbo.Venues (VenueName, City, Country, Capacity)
VALUES ('Grand Hall', 'Chicago', 'USA', 2000);

-- Insert a customer
INSERT INTO dbo.Customers (FullName, Email)
VALUES ('Alice Nguyen', 'alice@example.com');

-- Insert an event at the venue (VenueID = 1)
INSERT INTO dbo.Events (EventName, VenueID, StartsAt, TicketQuota)
VALUES ('Spring Jazz Festival', 1, '2026-09-15 19:00', 500);

-- Insert a valid ticket
INSERT INTO dbo.Tickets (EventID, CustomerID, SeatLabel, PricePaid)
VALUES (1, 1, 'B-22', 75.00);

-- THESE SHOULD ALL FAIL:

-- 1. Negative price → violates chk_Tickets_Price
INSERT INTO dbo.Tickets (EventID, CustomerID, SeatLabel, PricePaid)
VALUES (1, 1, 'B-23', -10.00);

-- 2. Duplicate seat → violates uq_Tickets_Seat
INSERT INTO dbo.Tickets (EventID, CustomerID, SeatLabel, PricePaid)
VALUES (1, 1, 'B-22', 80.00);

-- 3. Non-existent EventID → violates fk_Tickets_Event
INSERT INTO dbo.Tickets (EventID, CustomerID, SeatLabel, PricePaid)
VALUES (999, 1, 'C-01', 50.00);

-- 4. Invalid status → violates chk_Tickets_Status
INSERT INTO dbo.Tickets (EventID, CustomerID, SeatLabel, PricePaid, Status)
VALUES (1, 1, 'C-01', 50.00, 'Refunded');

-- 5. Duplicate email → violates uq_Customers_Email
INSERT INTO dbo.Customers (FullName, Email)
VALUES ('Alice Smith', 'alice@example.com');
```

**Basic DML against the schema**

```sql
-- UPDATE a ticket status
UPDATE dbo.Tickets
SET    Status = 'Cancelled'
WHERE  TicketID = 1;

-- This fails: 'Expired' is not in the allowed set
UPDATE dbo.Tickets
SET    Status = 'Expired'
WHERE  TicketID = 1;

-- DELETE a ticket (safe; no child tables reference Tickets)
DELETE FROM dbo.Tickets
WHERE  TicketID = 1;

-- Attempting to delete a venue that has events will fail
-- because Events has a FK referencing Venues with no cascade:
DELETE FROM dbo.Venues WHERE VenueID = 1;
-- Msg 547: The DELETE statement conflicted with the REFERENCE constraint.
```

---

## Pitfalls

**Pitfall 1: Storing dates as strings**

`OrderDate VARCHAR(20)` seems flexible until you need to filter on a date range, sort chronologically, or do any date arithmetic. '2024-02-29' might be valid or not depending on the year, and VARCHAR does not know or care. Fix: use `DATE`, `DATETIME2`, or whatever date type fits the data.

**Pitfall 2: Using `FLOAT` for money**

`FLOAT` is an approximation. Two `FLOAT` values that look equal might differ at the 15th decimal place, and that difference can accumulate across thousands of rows. Fix: use `DECIMAL(p, 2)` for any monetary or exact-decimal value. Choose `p` large enough for your maximum plausible amount plus the integer digits.

**Pitfall 3: `VARCHAR(MAX)` everywhere**

`VARCHAR(MAX)` is convenient, but it prevents the column from being included in a standard index key, complicates storage, and signals nothing about the expected size of the data. Fix: think about the real maximum length and use a bounded `VARCHAR(n)` or `NVARCHAR(n)`. Reserve `MAX` for genuine document or large-text storage.

**Pitfall 4: Skipping NOT NULL**

Every nullable column is a silent question mark on every row. Queries must handle NULL propagation. Aggregates skip NULLs. Application code must check for NULL. Fix: default to NOT NULL. Add NULL only when the absence of a value is genuinely meaningful for that column.

**Pitfall 5: Putting business rules in application code only**

If the rule "an order cannot have a negative quantity" lives only in your web service, it will eventually be violated by a batch import, a manual SQL update, or a second application that did not get the memo. Fix: put the rule in a CHECK constraint. The application can still validate and provide a friendly error message, but the database is the final enforcer.

**Pitfall 6: Circular foreign keys at creation time**

If Table A has a FK to Table B and Table B has a FK to Table A, neither can be created first in a straightforward way. Fix: create both tables without the circular FK, then add the FK on one side using `ALTER TABLE`. Real circular references are often a sign of a design problem — reconsider whether the relationship is truly bidirectional or whether a third table should mediate.

**Pitfall 7: CHECK constraints cannot call non-deterministic functions**

You cannot write `CHECK (StartsAt > GETDATE())` because `GETDATE()` returns a different value each time it is called, and SQL Server disallows it in check expressions. Fix: enforce time-based business rules in a trigger or application layer. Use CHECK for rules that depend only on the column values themselves.

**Pitfall 8: Forgetting `SCOPE_IDENTITY()` after IDENTITY inserts**

After inserting a row into an IDENTITY table and needing the generated key (e.g., to insert a child row immediately after), beginners sometimes use `@@IDENTITY` instead of `SCOPE_IDENTITY()`. `@@IDENTITY` returns the last identity value generated in the session by any table, including those generated by triggers. `SCOPE_IDENTITY()` returns the value generated in the current scope (your statement), which is almost always what you want.

**Pitfall 9: Not testing constraint violations**

Writing CREATE TABLE statements and assuming they work is like writing code without running it. Fix: after every schema change, write explicit INSERT/UPDATE statements designed to violate each constraint and verify the correct error fires. Add these to a test script alongside the schema DDL.

**Pitfall 10: Natural keys as physical primary keys on large child tables**

Using a 50-character email address as both the primary key and a FK column in a million-row table means every row in that child table stores 50 bytes for the relationship. A 4-byte `INT` surrogate key stores the same relationship in one-twelfth the space, with faster joins. Fix: use a surrogate key as the physical PK and FK column; enforce the natural key's uniqueness with a separate UNIQUE constraint.

---

## Terms Used

**DDL (Data Definition Language)** — The subset of SQL used to create, modify, and drop database structures (`CREATE`, `ALTER`, `DROP`). Distinct from DML, which manipulates rows.

**DML (Data Manipulation Language)** — The subset of SQL used to read and modify row data (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).

**Data type** — The declaration of what kind of value a column holds (integer, decimal, character, date, etc.), which determines storage size, valid values, and legal operations.

**NOT NULL constraint** — A column-level rule requiring that every row supply a non-NULL value for that column.

**PRIMARY KEY** — A constraint designating one or more columns as the unique, non-null identifier for each row in a table. Automatically creates a unique index.

**FOREIGN KEY (FK)** — A constraint requiring that the value(s) in a column match an existing value in the referenced table's primary or unique key, enforcing referential integrity.

**UNIQUE constraint** — A constraint preventing duplicate non-NULL values in a column or column group.

**CHECK constraint** — A boolean expression that must not evaluate to FALSE for a row to be inserted or updated.

**DEFAULT constraint** — A value supplied automatically by the engine when an INSERT omits the column.

**IDENTITY** — A column property that causes SQL Server to auto-generate a sequential integer on each INSERT.

**SEQUENCE** — A standalone database object that generates a series of numbers, usable across multiple tables.

**SCOPE_IDENTITY()** — A function returning the last identity value generated in the current scope, used after an IDENTITY insert.

**Surrogate key** — A system-generated, meaningless identifier (typically an integer) used as a primary key. Has no real-world significance.

**Natural key** — A primary key composed of real-world data that is inherently unique (email, barcode, etc.).

**Normalization** — The process of organizing a relational schema to reduce redundancy and ensure each fact is stored in exactly one place.

**1NF (First Normal Form)** — Each column holds atomic values; no repeating groups; each row is uniquely identifiable.

**2NF (Second Normal Form)** — 1NF, plus every non-key column depends on the entire primary key (eliminates partial dependencies in composite-key tables).

**3NF (Third Normal Form)** — 2NF, plus every non-key column depends directly on the primary key, not transitively through another non-key column.

**Denormalization** — A deliberate departure from normal form, trading data redundancy for read performance or historical accuracy.

**Junction table** — A table used to represent a many-to-many relationship between two entities, containing foreign keys to both.

**Referential integrity** — The guarantee that every FK value in a child table matches an existing PK value in the parent table.

**Cascade** — An optional FK behavior where deleting or updating a parent row automatically deletes or updates matching child rows.

**DECIMAL(p, s)** — An exact-precision numeric type with `p` total significant digits and `s` digits to the right of the decimal point.

**VARCHAR(n) / NVARCHAR(n)** — Variable-length character types; `VARCHAR` is non-Unicode, `NVARCHAR` is Unicode (UTF-16).

**DATETIME2(n)** — A date-and-time type with configurable fractional-second precision. Preferred over the legacy `DATETIME` for new designs.

---

## Going Deeper

The schema you built in this lesson is correct — it rejects bad data and organizes facts without redundancy. But correctness and performance are separate concerns. A normalized schema with well-chosen types still has to answer queries against potentially millions of rows. The next question is: how does SQL Server find rows efficiently?

That is the domain of indexes: the structures that transform a full-table scan into a targeted seek. **Rung 4** goes deeper into expressive T-SQL — window functions, CTEs, and set-based thinking — before **Rung 6** tackles indexes directly. As you write CTEs and window functions in L04, notice how the schema choices you made here (compact integer keys, narrow join columns) make those queries simpler to write and cheaper to run. Every decision at design time ripples forward.

One concrete exercise before moving on: take the ticketing schema above and add a `Promotions` table that can apply to many Events, and where each Event can have many Promotions. Design the junction table, enforce that a discount percentage must be between 1 and 100, and verify that deleting a Promotion does not silently leave orphaned junction rows.
