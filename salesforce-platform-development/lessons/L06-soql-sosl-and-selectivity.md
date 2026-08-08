# SOQL, SOSL, and Query Selectivity at Volume

> Relationship queries, index selectivity thresholds, and why a sandbox-fast query times out in production.

**Tier:** Intermediate  ·  **Lesson handle:** SOQL as a relationship-aware query language against a shared, indexed, multi-tenant store — and selectivity as the number that decides whether your query is fast at 500 rows and dead at 5 million.

---

## Intuition

Picture a library that isn't organized by a single card catalog but by dozens of separate index cards, one stack per attribute — a stack sorted by author, a stack sorted by publication year, a stack sorted by ISBN. If you ask the librarian for "the book by this exact author," she pulls the author stack, flips to the right card, and hands you the book in seconds — she never touches the shelves. If you ask for "every book that does *not* have a blue cover," there is no stack for that. She has no choice but to walk every shelf in the building, checking each book by hand.

That's the entire selectivity story in one scene. An index card stack is fast because it narrows the search before any shelf is touched. A request that can't be satisfied by flipping to a card forces a walk of every shelf — a **full table scan**. The librarian will still get you an answer. She just won't get it to you quickly, and the bigger the library gets, the worse "not quickly" becomes.

Salesforce's underlying database is a single, gigantic, shared table holding every customer's data for every object of a given type, distinguished only by an organization ID column. Your production org's 4 million Account rows live in the same physical table as thousands of other orgs' Account rows. An index that works for you is doing real, measurable work to find your organization's slice of a much larger table. A query written and tested against your 200-row sandbox has no way to reveal whether it's using an index card or forcing a shelf walk — 200 rows fly by either way. Volume is the only thing that makes selectivity visible, and by the time you have volume, you're usually in production.

SOQL and SOSL are the two languages you use to ask this library for things. SOQL is precise — you name the object, the fields, and the filter, and it can walk relationships up to parent records and down into child records in the same query. SOSL is the librarian's front desk — you hand over a search term and it checks every stack across multiple objects at once, the way a full-text search engine would. Understanding both, and understanding exactly when the library reaches for an index card versus when it starts walking shelves, is the difference between a query that scales and one that quietly becomes the reason a batch job times out six months after launch.

---

## What's actually happening

### SOQL is relationship-aware by design

SOQL (Salesforce Object Query Language) looks like a restricted dialect of SQL, but its defining feature is that relationships between objects are first-class syntax, not something you bolt on with a `JOIN` clause.

**Child-to-parent traversal** walks *up* a lookup or master-detail relationship using dot notation through the relationship name, suffixed with `__r` for custom relationships (standard relationships use their own predefined relationship name, like `Account` from `Contact`). If a `Contact` has a lookup to `Account`, you can pull fields off the parent Account directly in a query against Contact:

```sql
SELECT Id, Name, Account.Name, Account.Industry
FROM Contact
WHERE Account.Industry = 'Manufacturing'
```

No join keyword, no join condition to write — the relationship is baked into the schema (see L02), so the query language just walks it. This works up to a limited number of relationship levels from the query's root object; deeply nested parent chains (grandparent, great-grandparent) are possible but the traversal depth is bounded.

**Parent-to-child traversal** goes the other direction using a **subquery** — a nested `SELECT` inside the parent object's query, referencing the *child relationship name* (typically the plural form for custom objects, suffixed `__r`):

```sql
SELECT Id, Name,
       (SELECT Id, Subject, Status FROM Cases)
FROM Account
WHERE Industry = 'Manufacturing'
```

This returns each matching Account with its related Cases nested underneath, in one round trip. Without this, you'd query Accounts, then loop over the results issuing one Case query per Account — which is exactly the pattern that burns through the governor limit on synchronous SOQL queries per transaction (covered in L05). Parent-to-child subqueries exist specifically so you don't write that loop.

**Aggregate functions** — `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()` — paired with `GROUP BY` let you summarize without pulling every row into memory:

```sql
SELECT AccountId, COUNT(Id) caseCount
FROM Case
WHERE Status != 'Closed'
GROUP BY AccountId
HAVING COUNT(Id) > 5
```

This returns one row per Account with an open-case count above five — not five thousand Case rows for your code to count in Apex. Aggregate queries push the counting work into the database layer, which is both faster and lighter on heap.

The unifying theme: SOQL wants you to describe the shape of the data you need in one declarative statement, and let the query engine figure out how to assemble it — rather than you assembling it procedurally in Apex with multiple round trips.

### SOSL is the multi-object full-text cousin

SOSL (Salesforce Object Search Language) answers a different question: "where does this search term appear, across however many objects I care about?" Rather than filtering rows of one object by field equality, SOSL performs full-text search against indexed text fields and can return results from several object types in a single call.

```sql
FIND {Acme} IN ALL FIELDS
RETURNING Account(Id, Name), Contact(Id, Name, Email), Lead(Id, Name)
```

This looks for "Acme" across Accounts, Contacts, and Leads simultaneously and returns typed result lists for each. This is the shape of a global search box — the user doesn't know or care which object holds the match; they just want anything relevant.

SOSL is capped at **20 search queries per transaction** — tighter than SOQL's synchronous cap of 100. It also behaves differently under the hood: SOSL always searches the search index (a separately maintained full-text index Salesforce builds behind the scenes), which is why it can search across objects and free-text fields efficiently, but also why it doesn't support the same precise relational filtering SOQL does. SOSL answers "does this term appear anywhere relevant," not "give me exactly these rows meeting this exact condition." When you know the object and the exact field condition, reach for SOQL. When you're building a cross-object search experience, reach for SOSL — and budget your 20 calls per transaction carefully if the surrounding code also does other things.

### Selectivity: the number that decides everything

Here is the fact that governs every performance conversation on this platform: **an index is only used if the filtered result set is small enough, relative to the total row count, to be worth using.**

This sounds backwards the first time you hear it — shouldn't an index always help? But think back to the library. If you ask for "every book except the ones with blue covers," and 95% of the books in the library don't have blue covers, checking an index card for "not blue" doesn't save the librarian anything — she still has to visit nearly every shelf. Below some threshold of how much of the collection you're excluding, walking every shelf directly is actually just as fast, or the query optimizer judges it not worth the overhead of consulting the index at all.

Salesforce publishes concrete numbers for this threshold:

- **Standard indexes** (the ones Salesforce automatically maintains on certain fields — Id, Name, OwnerId, CreatedDate, and fields marked Unique or External ID) are used when the filter targets **fewer than roughly 30% of the first million records**, and **fewer than roughly 15% of records beyond the first million** — with a hard cap of **1,000,000 targeted records** regardless of percentage.
- **Custom indexes** (ones your admin has Salesforce Support add to a specific field) are used when the filter targets **fewer than roughly 10% of the first million records**, and **fewer than roughly 5% beyond the first million** — capped at **333,333 targeted records**.

The custom-index thresholds are tighter than the standard-index thresholds. A custom index is a heavier structure to maintain against write-heavy tables, so the query optimizer sets a stricter bar before it decides consulting it is worth the cost.

Notice what this actually means in practice: at 2 million rows, a filter that would return 400,000 rows (20% of the total) will **not** use even a standard index, because 20% exceeds the 15% threshold for records beyond the first million. The query falls back to scanning the whole table. At 500,000 rows, that same 20% filter (100,000 rows) *would* use a standard index, because 20% is under the 30% threshold for the first million. Same filter logic, same field, different outcome — purely because of table size. This is exactly why a query that flies in a sandbox with a few hundred records tells you nothing about whether it will use an index in a production org with millions.

Fields marked **Unique** or **External ID** are automatically indexed by the platform, on top of the standard indexes Salesforce maintains by default (Id, Name-type fields, OwnerId, CreatedDate, system audit fields, master-detail/lookup foreign keys, and a few others depending on object).

### What defeats an index even when one exists

Having an eligible index on a field doesn't guarantee your specific query uses it. Certain filter shapes make an index unusable no matter how selective the underlying data is:

- **Leading wildcards.** `LIKE '%acme%'` cannot use an index, because an index is sorted, and a sorted structure can only be searched efficiently from a known starting point. `LIKE 'acme%'` (trailing wildcard) can use an index, because the engine can jump straight to entries starting with "acme." `LIKE '%acme%'` (leading wildcard) can match "Pinnacme" or anything containing the substring anywhere, so there's no starting point to jump to — every row has to be inspected.
- **Negative operators.** `!=`, `NOT IN`, `NOT LIKE` — these describe everything *except* some set, which is usually most of the table. An index card stack tells you where the matches are; it's not built to efficiently enumerate everything that *isn't* a match.
- **Null checks.** `WHERE Field = null` or `Field != null` typically cannot use a standard index the way an equality filter on a real value can, because null handling in indexes is a special case, not a normal indexed value.
- **Non-deterministic formula fields.** A formula field that references data outside the record itself — related-object fields, certain system context — can't be pre-computed and stored the way a deterministic formula can, so it can't be indexed the way a stored value can.

The pattern across all four: an index is a precomputed shortcut to *specific* values. Anything that asks "give me everything that ISN'T like this" or "give me anything that could match this pattern anywhere" defeats the whole premise of a shortcut, because the shortcut can't be built for a negative or an open-ended condition. The safe rewrite in each case is usually the same move: restate the filter as a positive, bounded condition. Replace a leading-wildcard search with a trailing-wildcard search where the requirement allows it. Replace `!=` with an explicit `IN (list of values you do want)`. Replace a null check with a real sentinel value if the schema allows it. None of these rewrites are free — they may change what the query actually expresses — but they're the lever available when a filter shape is the thing defeating the index, not the data itself.

### The uncomfortable truth about full table scans

When no index applies, the query falls back to a **full table scan**: Salesforce reads every row in the underlying table (filtered to your organization first, since the table is shared across tenants) and evaluates your `WHERE` clause against each one in turn. This isn't a crash or an error — it's a valid, correct way to execute a query, and Salesforce will happily run it. It's just slow, and it gets slower in direct proportion to how many rows exist across the whole org.

The trap is that a full table scan against a sandbox with 300 test records is indistinguishable, from the developer's chair, from an indexed query. Both come back in under a second. The query passed code review. The query passed every test. The query shipped. Then the org accumulates two years of real data, someone runs a nightly batch job against that same query, and it times out or blows through CPU limits — not because anything in the code changed, but because the row count crossed the threshold where "fast enough that nobody noticed" became "a full scan of four million rows." This is the single most common way governor-limit and performance incidents show up in production Salesforce orgs: not a bug introduced today, but a query written months ago that was always doing a full scan and was always going to fail once the data caught up to it.

```mermaid
flowchart TD
    A["Query written with a WHERE filter"] --> B{"Is the filtered field<br/>indexed at all?<br/>(standard, custom, Unique, External ID)"}
    B -- "No index exists" --> FTS["Full table scan"]
    B -- "Yes, index exists" --> C{"Does the filter shape<br/>defeat the index?<br/>(leading wildcard, !=, null check,<br/>non-deterministic formula)"}
    C -- "Yes, shape defeats it" --> FTS
    C -- "No, shape is index-friendly" --> D{"What % of rows<br/>does the filter target?"}
    D -- "Standard index:<br/>under 30% of first 1M,<br/>under 15% beyond,<br/>capped at 1,000,000 rows" --> IDX["Index is used"]
    D -- "Custom index:<br/>under 10% of first 1M,<br/>under 5% beyond,<br/>capped at 333,333 rows" --> IDX
    D -- "Over threshold<br/>for the index type" --> FTS
    FTS --> SLOW["Fast in a small sandbox.<br/>Times out or burns CPU<br/>once row count grows in production."]
    IDX --> FAST["Consistently fast<br/>regardless of table size."]

    style FTS fill:#5a2020,color:#fff
    style IDX fill:#1f4d2e,color:#fff
    style SLOW fill:#5a2020,color:#fff
    style FAST fill:#1f4d2e,color:#fff
```

### Reading a relationship query's shape

Not every part of a relationship query costs the same. Child-to-parent traversal through `__r` (or a standard relationship name) is filtering on fields you can index directly — it's a lookup on a known key, cheap in the same way a direct field filter is cheap. A parent-to-child subquery is a separate query the engine runs per parent row in the result set; if the *outer* query is itself unselective (returning a huge slice of the parent object), the subquery cost multiplies across every one of those rows. The expensive spot is almost never the relationship traversal itself — it's an unselective filter on either side of the relationship that forces a scan, and the relationship traversal just means that scan now happens once per parent, not once total.

```mermaid
erDiagram
    ACCOUNT ||--o{ CONTACT : "has (lookup)"
    ACCOUNT ||--o{ CASE : "has (lookup)"
    CASE }o--|| ACCOUNT : "Case.AccountId, indexed FK — cheap child-to-parent filter"
    ACCOUNT ||--o{ CASE_SUBQUERY : "(SELECT ... FROM Cases) subquery"

    ACCOUNT {
        string Id PK "indexed"
        string Name "standard index"
        string Industry "not indexed by default"
    }
    CONTACT {
        string Id PK "indexed"
        string AccountId FK "indexed lookup, cheap traversal"
        string Email "not indexed by default"
    }
    CASE {
        string Id PK "indexed"
        string AccountId FK "indexed lookup, cheap traversal"
        string Status "not indexed unless custom index added"
    }
    CASE_SUBQUERY {
        string cost "scales with how many Account rows<br/>the OUTER filter matches, not with<br/>total Case volume"
    }
```

The takeaway from that diagram: the foreign-key columns that implement lookups and master-detail (`AccountId` on Contact, `AccountId` on Case) are indexed by the platform because they're the mechanism relationships are built on — traversing them is cheap. What's *not* automatically cheap is filtering on a non-indexed field like `Industry` or `Status`, and it doesn't matter whether that filter sits on the parent query or inside a child subquery — the selectivity math applies the same way in both places.

### Stop guessing: the Query Plan tool

You do not have to reason about all of this from first principles every time. The Developer Console includes a **Query Plan** tool that takes your actual SOQL and tells you what the query optimizer intends to do with it — which index (if any) it plans to use, and a relative cost estimate for the plan. This turns "I think this should be selective enough" into "I confirmed this uses the index I expected."

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant DC as Developer Console
    participant QP as Query Plan tool
    participant QOPT as Query optimizer

    Dev->>DC: Open Query Editor, paste SOQL
    Dev->>DC: Click Query Plan
    DC->>QP: Submit query for analysis
    QP->>QOPT: Ask which index/plan applies
    QOPT-->>QP: Return plan, cost estimate, index used (or none)
    QP-->>Dev: Show plan rows with relative cost

    alt Cost is low, an index is listed
        Dev->>Dev: Confirm assumption, ship the query
    else Cost is high, plan shows a full table scan
        Dev->>Dev: Rewrite filter, e.g. remove leading wildcard,<br/>replace negative operator, narrow the WHERE clause
        Dev->>DC: Re-run Query Plan on the revised query
        DC->>QP: Submit revised query
        QP->>QOPT: Ask which index/plan applies now
        QOPT-->>QP: Return updated plan
        QP-->>Dev: Confirm improvement or flag it's still a scan
    end
```

The habit worth building: any time you write a SOQL query that will run against an object you expect to hold real production volume — not a lookup table with fifty rows, but Accounts, Contacts, Cases, custom transactional objects — run it through Query Plan before you consider the work done. It costs a minute and it replaces a guess with a fact.

---

## The workflow (copy this)

1. **Write the query for the shape of data you actually need**, using child-to-parent dot notation or parent-to-child subqueries so you get everything in one round trip instead of looping. Reach for SOSL only when the requirement is genuinely "search across multiple objects for a term," not as a substitute for a precise SOQL filter.
2. **Identify every field in your `WHERE` clause** and ask, for each one: is this field indexed (standard, custom, Unique, or External ID)? If you don't know, ask whoever administers the org, or check the field's setup page.
3. **Check the filter shape** for the four index-defeating patterns: leading wildcard, negative operator, null check, non-deterministic formula field. If you find one, decide whether it can be rewritten as a positive, bounded condition.
4. **Estimate the targeted row count against total table size.** If you can query or estimate the object's current row count, do the percentage math against the relevant threshold (30%/15% for standard, 10%/5% for custom) before you assume the filter is selective.
5. **Open the Developer Console, paste the query into the Query Editor, and run Query Plan.** Read which plan the optimizer chose and its relative cost.
6. **If the plan shows a full table scan on an object with meaningful production volume, rewrite the filter** — narrow it, remove the index-defeating shape, or add a leading condition on an indexed field — and re-run Query Plan until the plan shows index usage or you've confirmed a scan is genuinely unavoidable and acceptable for this use case.
7. **Test against a volume that resembles production**, not the sandbox default. A query that only gets exercised against a few hundred rows will never reveal a selectivity problem before it ships.

---

## Produce the artifact

Write a short document — plain text or markdown is fine — containing:

1. **One SOQL query using child-to-parent traversal** (dot notation through a relationship, e.g., pulling a parent field into a child object's query) and a one-sentence note on what makes that traversal cheap.
2. **One SOQL query using a parent-to-child subquery**, and a one-sentence note on what would make that subquery expensive (an unselective filter on the outer/parent query).
3. **One SOSL statement** searching a term across at least two objects, with a note on the 20-per-transaction cap.
4. **A worked selectivity calculation**: pick a hypothetical object with a stated row count (e.g., "2.4 million Case rows"), a hypothetical filter that would return some number of rows, and show the percentage math against both the standard-index and custom-index thresholds, concluding whether an index would be used.
5. **A screenshot or pasted output of the Developer Console Query Plan tool** run against one of your queries, with a sentence stating whether it used an index and what the relative cost was.
6. **One example of an index-defeating filter shape** (pick one of the four), rewritten into an index-friendly equivalent, with a sentence on what changed in meaning, if anything, by rewriting it.

---

## Pitfalls

**Pitfall 1: Trusting sandbox performance as a proxy for production performance**
The tell: a query performs fine in every test and in the sandbox, then times out or exceeds CPU limits weeks after a production release, with no code change in between.
Fix: selectivity is a function of row count, and sandboxes rarely hold production-scale data. Run Query Plan against production-representative estimates, or request a full-copy sandbox for genuinely volume-sensitive testing, rather than trusting a developer sandbox's near-empty tables.

**Pitfall 2: Assuming an indexed field guarantees an indexed query**
The tell: the field has a custom index, the developer knows it, and the query still runs slow.
Fix: an index existing on a field doesn't mean every filter shape against that field can use it. Check for leading wildcards, negative operators, and null checks — any of these can defeat an otherwise-eligible index. Confirm with Query Plan rather than assuming.

**Pitfall 3: Looping SOQL or SOSL inside `for` loops over another query's results**
The tell: a batch job or trigger handler issues one query per record instead of one query for the whole set, and hits the synchronous SOQL-queries-per-transaction limit on a moderately sized batch.
Fix: use parent-to-child subqueries, bulk `WHERE ... IN :collectionOfIds` filters, or `Map` collections built from a single upfront query, instead of querying inside a loop. This is the SOQL-specific instance of the "bulkify everything" discipline covered in L04 and L05.

**Pitfall 4: Reaching for SOSL to filter precisely**
The tell: a developer uses `FIND {term} IN ALL FIELDS` and then filters or post-processes the results in Apex to get an exact match on a specific field and value.
Fix: SOSL is for "does this term appear somewhere relevant across possibly several objects." If you know the object and the exact field condition, a SOQL `WHERE` clause is more precise, cheaper, and not subject to the tighter 20-per-transaction SOSL cap.

**Pitfall 5: Ignoring the relationship traversal depth limit**
The tell: a deeply nested `Grandparent__r.Parent__r.Field__c` traversal compiles fine in a small test but fails or behaves unexpectedly once the schema or query complexity grows, or simply becomes unreadable and fragile to maintain.
Fix: keep relationship chains short and legible. If you find yourself needing many hops of parent traversal routinely, that's often a sign the query — or the schema itself — deserves reconsideration, not a deeper dot-notation chain.

**Pitfall 6: Treating "it uses an index" as the end of the analysis**
The tell: Query Plan confirms index usage, but the query is still slow in absolute terms because the index narrows the search to, say, 200,000 rows, and evaluating the remaining filter conditions against those rows is itself expensive.
Fix: index usage narrows the *search*, it doesn't guarantee the *entire* query is cheap. Look at the full relative cost Query Plan reports, not just whether an index name appears in the output.

---

## Terms used

- **SOQL (Salesforce Object Query Language):** The primary query language for retrieving records from Salesforce objects, with first-class syntax for traversing relationships and computing aggregates.
- **SOSL (Salesforce Object Search Language):** A full-text search language that searches indexed text fields across one or more objects at once and returns typed result lists per object, capped at 20 search queries per transaction.
- **Child-to-parent traversal:** Following a lookup or master-detail relationship "upward," from a child object to fields on its parent, using dot notation (e.g., `Contact.Account.Name`), with custom relationships referenced via a `__r` suffix.
- **Parent-to-child subquery:** A nested `SELECT` inside a parent object's query, referencing the child relationship name, that returns related child records embedded in each parent row of the result — avoiding a separate query per parent.
- **Aggregate function:** A SOQL function (`COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`) that computes a summary value over a group of rows, typically paired with `GROUP BY`, executed by the database rather than in Apex.
- **Selectivity:** The proportion of an object's total rows that a filter condition targets. A highly selective filter narrows to a small slice of the table; an unselective filter targets a large slice.
- **Standard index:** An index Salesforce automatically maintains on certain fields (Id, Name-type fields, OwnerId, CreatedDate, and fields marked Unique or External ID, among others), used when a filter targets under roughly 30% of the first million rows and under 15% beyond, capped at 1,000,000 targeted rows.
- **Custom index:** An index added to a specific field at an admin's or developer's request (typically via Salesforce Support), used when a filter targets under roughly 10% of the first million rows and under 5% beyond, capped at 333,333 targeted rows.
- **Full table scan:** The fallback execution path when no eligible index applies to a query's filter — every row in the underlying table (scoped to the organization) is read and evaluated against the `WHERE` clause. Correct but slow, and its cost scales with total row count.
- **Leading wildcard:** A `LIKE` pattern with a wildcard at the start of the search string (e.g., `LIKE '%acme%'`), which cannot use a sorted index because there is no fixed starting point to search from.
- **Negative operator:** A filter operator (`!=`, `NOT IN`, `NOT LIKE`) that describes exclusion rather than inclusion. Typically cannot use an index efficiently, since indexes are built to locate specific matching values, not to enumerate everything that doesn't match.
- **Non-deterministic formula field:** A formula field whose computed value depends on data outside the record itself (related-object fields or certain system context), and therefore cannot be pre-computed and indexed the way a deterministic, self-contained formula can.
- **Query Plan tool:** A Developer Console feature that analyzes a SOQL query and reports the execution plan the query optimizer would use, including whether an index is used and a relative cost estimate — used to confirm selectivity assumptions instead of guessing.
- **Large data volume (LDV):** Shorthand for the class of design and performance considerations — indexing, archiving, skinny tables, sharing recalculation — that become necessary once an object's row count grows large enough that naive queries and defaults stop performing acceptably.
- **Skinny table:** A narrower, Salesforce-maintained copy of a table containing only a frequently-queried subset of fields, used to speed up common read patterns on very large objects without the full row width.
- **Sharing recalculation:** The process by which Salesforce re-evaluates and rebuilds sharing/visibility rules after data changes. On very large data loads, this recalculation can be a significant cost, and deferring it during bulk loads is a common large-data-volume technique.

---

## Going deeper

This lesson focused on the mechanics of writing relationship-aware queries and reading the selectivity math that decides whether they scale. The larger conversation, once you're operating on an object with genuinely large data volume — millions of rows, sustained growth — moves from "is this one query selective" to "how do we design and operate this object so that queries stay selective as it grows."

That conversation includes a handful of levers worth knowing exist, even without full technical depth on each: requesting a **custom index** through Support when a business-critical filter pattern isn't naturally indexed; using **skinny tables** to speed up reads that only need a narrow slice of a very wide object; **archiving** old records out of the primary table (to Big Objects, an external system, or cold storage) so the "live" table your everyday queries run against stays smaller than the object's full history; and **deferring sharing recalculation** during large data loads so that a bulk insert of hundreds of thousands of records doesn't also trigger hundreds of thousands of sharing-rule recalculations inline.

The unifying idea across all of them is the one this lesson has been building toward: **data volume is not an operational surprise to react to — it's a schema-time design input.** An object that will hold a few thousand rows for the life of the org can be designed casually. An object on a trajectory toward millions of rows needs its indexing strategy, its archiving strategy, and its query patterns considered before the volume arrives, because by the time a selectivity problem shows up in production, the fix is a migration, not a one-line change.

For where relationship and query design meets the rest of the platform, L07 picks up the security dimension of every query you've just learned to write — the v67 user-mode default that now filters SOQL results through the running user's actual field-level and object permissions, which changes what "correct" query results even means. See [L05](./L05-governor-limits-by-design.md) for the governor-limit numbers this lesson's bulkification pitfalls assume, and [L07](./L07-security-model-and-user-mode.md) for how those same queries behave once user-mode enforcement is in play.
