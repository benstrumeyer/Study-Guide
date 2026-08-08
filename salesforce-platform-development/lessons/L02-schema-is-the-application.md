# Objects, Fields, and Relationships — The Schema Is the Application

> Modeling the domain in metadata, where relationship choice determines lifecycle, sharing, and aggregation.

**Tier:** Beginner
**Lesson handle:** L02-schema-is-the-application

## Intuition

On most stacks you build the schema and then you build the application on top of it. The database holds rows; the application holds the rules. If you want a field to be required, you write a check in a controller or a form component. If you want a number to be computed from other numbers, you write a function that computes it, probably in a service layer, and you call that function from wherever the number is needed. The schema is dumb storage. The behavior lives in code.

On this platform, that split mostly doesn't exist. The schema *is* a large fraction of the application. When you declare a field, you are not just naming a column — you are choosing a data type that comes with built-in validation, a default UI widget, and often behavior that would otherwise be a small function. A checkbox field can't hold anything but true or false, full stop, no code required to enforce that. A picklist field constrains input to a fixed set of values and renders as a dropdown without anyone writing a `<select>`. A formula field is a small program — written in a spreadsheet-like expression language — that recalculates every time it's read, with no trigger, no batch job, and no stored intermediate value to keep in sync. A validation rule is an enforcement statement that runs on every save, again with zero application code.

The metaphor that fits best: imagine if your database schema definition language had first-class support for "this column must satisfy this business rule," "this column's value is always derived from these other three columns," and "this column, when it changes, must automatically ripple a total up to a parent row" — and all of that lived in the same file where you declared the column's type. That's roughly what you're working with here. A junior engineer who has only ever worked in a normal three-tier stack will look at an unfamiliar org and ask "where's the code that does X?" and the honest answer, disturbingly often, is: there isn't any code, it's a field.

This has a direct consequence for how you learn a codebase here. In a typical web app, you start by reading route handlers or controllers to understand what the system does. Here, you start by reading the schema — the objects, the fields, and above all the relationships between objects — because the relationships encode ownership, cascading behavior, and permission propagation that would otherwise require careful, error-prone application code to get right. Get the relationship type wrong and you don't get a subtle bug that shows up in code review; you get corrupted data ownership, orphaned records, or a sharing model that leaks or hides data incorrectly, baked into the platform's enforcement layer where it's very hard to see from the outside.

## What's actually happening

**Objects are tables, sort of.** A Salesforce "object" corresponds loosely to a database table: it has a name, it holds records (rows), and each record has field values (columns). There are two kinds:

- **Standard objects** — Account, Contact, Opportunity, Case, Lead, and so on — are objects Salesforce ships pre-built with the platform. They come with their own fields, their own standard behavior (an Opportunity closing as "won," for instance, is meaningful to platform-provided reports and forecasting), and their own standard relationships to each other.
- **Custom objects** — anything you define yourself — always carry a `__c` suffix on their API name, e.g. `Project_Milestone__c`. This suffix is not decoration; it's how the platform (and every piece of code that references the object) distinguishes "something a developer at this org built" from "something Salesforce shipped." Custom fields get the same suffix: `Priority__c`, `Region__c`. When you see `__c` in code or in a query, you know instantly you're looking at org-specific customization, not platform furniture.

**Fields carry more than a type — they carry behavior.** A field's type is a contract about what the field enforces automatically, with no application code:

- A **checkbox** field is a boolean; there is no code path where it can hold a third value.
- A **picklist** constrains values to a defined set (and can be "restricted" so no other value is even accepted by the platform on save).
- A **lookup relationship field** and a **master-detail relationship field** are both, at the storage level, essentially a foreign key — a pointer from one record to another. But which type you pick changes ownership, sharing, and cascade-delete behavior, covered in depth below. This is the single most consequential modeling decision you will make on this platform, more consequential than almost any schema decision in a conventional stack, because it is silently enforced everywhere, all the time, by the platform itself.
- A **formula field** holds no stored value at all — its value is computed on every read from an expression referencing other fields, sometimes on the same record, sometimes reachable through relationships. Conceptually this is a computed property or a derived column, except it needs no code, no cache invalidation, and no recompute job; the platform recalculates it live.
- A **roll-up summary field** (available only on the "detail" side of a master-detail relationship — more on that below) aggregates values from child records — a count, a sum, a min, a max — directly onto the parent record, again with no batch job or trigger required.

**Validation rules are enforcement, not documentation.** A validation rule is an expression that must evaluate to false for a save to succeed; if it evaluates to true, the save is blocked and the user sees an error. This is functionally equivalent to a `CHECK` constraint that also generates its own user-facing error message and can reference values across the record being saved — but again, no code. When you're trying to understand why a save is failing in an unfamiliar org and there's no exception being thrown by any trigger, check validation rules before you look anywhere else.

**Record types and page layouts change the shape of the same object for different audiences.** A single object — Opportunity, say — might represent both "new business deals" and "renewal deals" for a given company, and those two kinds of deals might need different picklist value sets (a renewal doesn't need a "competitor" field, say) and a different arrangement of fields on the edit screen. A **record type** is a named subtype of an object that controls which picklist values are available and which business process (if applicable) applies. A **page layout** controls which fields, in what arrangement, appear on the record's detail and edit screens, and page layouts are typically assigned per record-type-per-profile, meaning two users can look at the identical database row and see two entirely different screens. If you're trying to understand what an object "does," you usually need to look at more than the field list — you need to see which record types exist and what layout each combination of record type and user profile produces, because that's what actually structures the day-to-day work being done against that data.

### Lookup vs. master-detail: the centerpiece decision

Both relationship field types point one record at another. The difference is what that pointer *means*, and it changes several distinct behaviors at once — not just one.

**Lookup relationship**
- The child record has its own independent lifecycle. Deleting the parent does **not** delete the child (by default the lookup field on the child is simply cleared, or the delete is blocked, depending on configuration).
- The child has its own owner, independent of the parent's owner.
- The child's sharing (who can see it) is determined by its own sharing rules, not inherited from the parent.
- No automatic roll-up summary fields — you can't roll up a count or sum from lookup children onto the parent without writing code (a trigger) or declarative automation to do it yourself.
- Use this when the two records are related but genuinely independent: a Contact can exist and be worked whether or not a particular related record exists; an Opportunity is linked to a Contact but the Contact's life doesn't depend on that Opportunity.

**Master-detail relationship**
- The child ("detail") record's lifecycle is bound to the parent ("master"). Deleting the parent **cascades**: all detail records are deleted with it (this is enforced by the platform, not by a trigger someone wrote).
- The detail record has **no owner field of its own** — ownership is inherited from the master.
- Sharing on the detail record is inherited from the master's sharing — if a user can see the parent, by default they can see the children, and you generally cannot grant separate sharing rules directly on the detail object.
- Roll-up summary fields become available on the master, letting you aggregate detail records (count, sum, min, max) with zero code.
- The master-detail field is **required** on the detail object — a detail record cannot exist without its master.
- Use this when the child record's entire reason for existing is to belong to, and be aggregated into, the parent: an OpportunityLineItem (a line item on a deal) doesn't make sense floating free of its Opportunity, and you want the Opportunity to automatically total its line items.

**The trap: converting between them on populated data is a migration, not a settings toggle.** It looks like flipping a dropdown in the field's setup page. It is not. Converting a lookup to master-detail requires every existing child record to already have a non-blank value in that relationship field (because master-detail can't be blank), and it changes ownership and sharing model for every affected record going forward — records that used to have their own owner and sharing now inherit the parent's. Converting master-detail back to lookup removes cascade-delete and removes the ability to keep any roll-up summary fields that depended on it (those fields either need to be deleted first or will error). Treat either direction, on an object with real data in production, the same way you'd treat a schema migration that changes a column's nullability and ownership semantics on a live table with foreign key constraints: plan it, back up first, and expect to reconcile broken assumptions (integrations, reports, sharing rules) that were written against the old behavior.

### Junction objects: how many-to-many actually gets modeled

Neither lookup nor master-detail directly expresses "many Accounts can be related to many Contacts" or "many Students can enroll in many Courses." Just like in a conventional relational schema, many-to-many is modeled with an intermediate table — here called a **junction object**: a custom object that sits between the two objects you want to relate, holding two relationship fields, one to each side.

The junction object is typically built with **two master-detail relationships** — one to each parent — specifically so that both parents can define roll-up summary fields off the junction (e.g., a Course rolling up "number of enrolled Students," and a Student rolling up "number of enrolled Courses"), and so that deleting either parent correctly cascades away the join records that only make sense in that parent's context. A junction object can also carry its own fields beyond the two relationships — grade, enrollment date, role — exactly like a rich join table in a normal relational schema.

### 15- vs. 18-character record IDs

Every record on the platform gets a unique ID, and you'll encounter it in two lengths:

- The **15-character ID** is case-sensitive. It's what a human sees in the browser URL bar and in the standard UI.
- The **18-character ID** appends 3 extra characters that encode a checksum derived from the case pattern of the first 15, making the 18-character version **case-insensitive** — two IDs differing only in letter case still compare equal.

Why this matters in practice: any integration or storage system that isn't guaranteed to preserve character case (a lot of external databases, spreadsheets, and case-insensitive lookup systems) will silently corrupt a 15-character ID's meaning if the case gets normalized somewhere in the pipe. The 18-character ID is the safe one to persist externally, in integrations, or in any comparison where you can't be sure the case survived the round trip. When you see code or an integration explicitly converting a 15-character ID to 18 characters before storing or comparing it, that's not defensive paranoia — it's protecting against a real, previously-common bug class.

## The workflow (copy this)

When you need to model a new relationship, or you're deciding how to represent a piece of the domain, walk through this in order:

1. **Ask: does the "child" record make sense without the parent?** If a Contact should still exist and be workable even if some related record were deleted, that's independence — lean lookup. If the child record's whole purpose is to be a piece of the parent (a line item, a milestone, an enrollment), that's dependence — lean master-detail.
2. **Ask: who should be able to see the child record?** If the child needs its own, separately configurable sharing (different visibility rules than the parent), it must be a lookup — master-detail forces inherited sharing, full stop.
3. **Ask: does the child need its own owner, distinct from the parent's owner?** Same constraint as above — master-detail children have no owner field.
4. **Ask: do you need aggregated totals/counts on the parent, computed live with no code?** If yes, and the relationship also satisfies the dependency and sharing checks above, master-detail unlocks roll-up summary fields for free. If you need aggregation but the relationship must stay independent (own owner/sharing), you'll need a trigger, Flow, or scheduled aggregation to fake the roll-up yourself.
5. **Ask: is this actually two-object relationship, or is it many-to-many?** If both sides can have many of each other, stop trying to force it into a single lookup or master-detail field and build a junction object instead, typically with master-detail relationships on both sides so both parents can roll up.
6. **Before converting an existing populated relationship field's type**, treat it as a migration: audit which records have blanks in that field (blockers for lookup→master-detail), audit dependent roll-up summaries and sharing rules that assume the current behavior, and plan for the ownership/sharing change explicitly rather than discovering it after the fact.

## Produce the artifact

Below are the two required diagrams for this lesson: the ER model showing lookup vs. master-detail edges with a junction object, and the decision tree for choosing a relationship type. A third diagram maps the schema-element taxonomy — which elements carry behavior and which are pure structure.

```mermaid
erDiagram
    ACCOUNT ||--o{ CONTACT : "master-detail (owner + sharing inherited, cascade delete)"
    ACCOUNT ||--o{ OPPORTUNITY : "lookup (independent owner + sharing)"
    OPPORTUNITY ||--o{ OPPORTUNITY_LINE_ITEM : "master-detail (owner + sharing inherited, cascade delete)"
    OPPORTUNITY }o--o{ CONTACT : "many-to-many via junction"
    OPPORTUNITY ||--o{ OPPORTUNITY_CONTACT_ROLE : "master-detail to Opportunity"
    CONTACT ||--o{ OPPORTUNITY_CONTACT_ROLE : "master-detail to Contact"

    ACCOUNT {
        string Name
        string Industry
        id Id
    }
    CONTACT {
        string LastName
        id AccountId "master-detail FK"
        id Id
    }
    OPPORTUNITY {
        string Name
        decimal Amount
        id AccountId "lookup FK"
        id Id
    }
    OPPORTUNITY_LINE_ITEM {
        decimal Quantity
        decimal TotalPrice
        id OpportunityId "master-detail FK"
        id Id
    }
    OPPORTUNITY_CONTACT_ROLE {
        string Role
        id OpportunityId "master-detail FK, junction"
        id ContactId "master-detail FK, junction"
        id Id
    }
```

```mermaid
flowchart TD
    Start(["Modeling a new relationship<br/>between two objects"]) --> Q1{"Can both sides have<br/>many of each other?<br/>(many-to-many)"}
    Q1 -->|Yes| Junction["Build a junction object<br/>with two relationship fields,<br/>typically master-detail on both sides,<br/>so both parents can roll up"]
    Q1 -->|No, one-to-many| Q2{"Does the child record<br/>make sense without<br/>the parent existing?"}
    Q2 -->|"Yes, independent lifecycle"| Q3{"Does the child need<br/>its own owner and<br/>separately configurable sharing?"}
    Q2 -->|"No, child only exists<br/>as part of the parent"| Q4{"Does the child need<br/>its own owner or<br/>separate sharing rules?"}
    Q3 -->|Yes| Lookup["Use a LOOKUP relationship<br/>independent lifecycle, owner,<br/>and sharing; no auto roll-up"]
    Q3 -->|"No, but still independent"| Lookup
    Q4 -->|"Yes (rare — reconsider<br/>whether it's really dependent)"| Lookup
    Q4 -->|No| Q5{"Do you need live<br/>roll-up totals/counts<br/>on the parent?"}
    Q5 -->|Yes| MasterDetail["Use a MASTER-DETAIL relationship<br/>inherited owner + sharing,<br/>cascade delete, roll-up summaries available"]
    Q5 -->|"No, but still tightly coupled"| MasterDetail

    style Junction fill:#4a5568,stroke:#2d3748,color:#fff
    style Lookup fill:#2b6cb0,stroke:#1a4971,color:#fff
    style MasterDetail fill:#276749,stroke:#1c4a35,color:#fff
```

```mermaid
classDiagram
    class SchemaElement {
        <<abstract>>
    }

    class StandardObject {
        Account, Contact, Opportunity, Case
        no suffix on API name
        platform-defined behavior
    }
    class CustomObject {
        __c suffix on API name
        e.g. Project_Milestone__c
        fully org-defined
    }

    class Field {
        <<abstract>>
        has a data type
    }
    class SimpleField {
        Text, Number, Date, Checkbox
        enforces type only
        "carries structure, not logic"
    }
    class PicklistField {
        fixed value set
        renders as dropdown automatically
        "carries UI + input constraint"
    }
    class LookupField {
        FK, independent lifecycle
        own owner, own sharing
        "carries relationship, not cascade"
    }
    class MasterDetailField {
        FK, cascade delete
        inherited owner + sharing
        enables roll-up summaries
        "carries lifecycle + sharing logic"
    }
    class FormulaField {
        no stored value
        recomputed on every read
        "carries logic, is derived logic"
    }
    class RollupSummaryField {
        aggregates master-detail children
        count/sum/min/max
        "carries aggregation logic"
    }

    class ValidationRule {
        expression must evaluate false to save
        blocks save + shows message
        "pure enforcement logic"
    }
    class RecordType {
        subtype of an object
        controls picklist values available
    }
    class PageLayout {
        controls field visibility + arrangement
        assigned per record type per profile
    }

    SchemaElement <|-- StandardObject
    SchemaElement <|-- CustomObject
    SchemaElement <|-- Field
    SchemaElement <|-- ValidationRule
    SchemaElement <|-- RecordType
    SchemaElement <|-- PageLayout
    Field <|-- SimpleField
    Field <|-- PicklistField
    Field <|-- LookupField
    Field <|-- MasterDetailField
    Field <|-- FormulaField
    Field <|-- RollupSummaryField
```

## Pitfalls

- **Treating lookup and master-detail as an implementation detail you can pick arbitrarily and fix later.** They aren't equivalent options with different names; they encode different ownership, sharing, and lifecycle contracts that other parts of the org (reports, sharing rules, integrations, other automation) come to depend on. Changing your mind later on populated data is a migration project, not a field-setting change.
- **Assuming a formula field is "just a calculated column" with no cost.** It's recomputed on every read, and if it traverses relationships to pull in fields from parent records, that traversal has real performance and query implications, especially inside reports or list views touching many rows.
- **Forgetting that master-detail children have no owner field.** Code, reports, or integrations that assume every record has an `OwnerId` populated the normal way will break or behave unexpectedly on detail records — their ownership is a property of the master, not a stored field on themselves in the same way.
- **Not noticing record types and page layouts when reading an unfamiliar object.** The field list alone tells you what data *can* exist. It doesn't tell you what a given kind of user actually sees or is required to fill in — that's controlled by record type + page layout + profile, and skipping this step means you'll misjudge what the "real" business process actually forces someone to do.
- **Persisting or comparing 15-character IDs across any system that might normalize case.** Spreadsheets, some external databases, and case-insensitive string comparisons will silently treat two different records as the same one, or vice versa. Always use the 18-character ID for anything leaving the platform's own case-sensitive UI/API context.
- **Reading Apex before reading the schema.** In a codebase this metadata-heavy, code often exists to handle the exceptional cases that couldn't be expressed declaratively — it's the tail, not the body, of the application's behavior. Starting with the trigger and working backward to the schema gets the emphasis backward and wastes time.

## Terms used

- **Object** — the platform's equivalent of a database table; holds records (rows) with fields (columns). Standard (platform-provided) or custom (org-defined, `__c` suffix).
- **Field** — a typed column on an object; the type itself often enforces validation and determines the default UI control with no code required.
- **`__c` / `__r` suffix** — `__c` marks a custom object or custom field's API name. `__r` marks the relationship name used when traversing a lookup or master-detail field to reach related record fields (as opposed to `__c`, which refers to the raw ID value stored in the field itself).
- **Lookup relationship** — a relationship field giving the child record an independent lifecycle, its own owner, and its own sharing; no cascade delete, no automatic roll-up summaries.
- **Master-detail relationship** — a relationship field binding the child ("detail") record's lifecycle to the parent ("master"): cascade delete, inherited owner and sharing, and it unlocks roll-up summary fields on the parent. The relationship field is required on the detail record.
- **Roll-up summary field** — a field on a master-detail parent that aggregates (count/sum/min/max) values from its detail children, computed live with no code.
- **Formula field** — a field with no stored value, computed on every read from an expression over other fields, potentially traversing relationships.
- **Validation rule** — an expression that, when true, blocks a save and shows an error message; declarative enforcement with no code.
- **Junction object** — a custom object modeling a many-to-many relationship between two other objects, typically via two master-detail relationships, one to each side.
- **Record type** — a named subtype of an object controlling which picklist values (and business process, where applicable) apply to a given record.
- **Page layout** — controls which fields appear, and how they're arranged, on an object's detail/edit screens; usually assigned per combination of record type and user profile.
- **15-character ID** — the case-sensitive record identifier shown in the standard UI URL.
- **18-character ID** — the case-insensitive record identifier (15 characters plus a 3-character case checksum), safe to use in external systems or comparisons where case may not survive.

## Going deeper

- Open Setup's object management pages for a handful of standard objects (Account, Contact, Opportunity) in any org you have access to and look at their relationship fields before looking at anything else — you'll start to see the shape of the sharing and ownership model just from the relationship types, without reading a line of code.
- Practice reading an unfamiliar org "top-down": list its custom objects (the `__c` ones), note which relationships are master-detail versus lookup, and try to state in a sentence what the business process is — before opening any Apex class or trigger. You'll usually get most of the way there.
- Look for roll-up summary fields on parent objects and read what they're aggregating — they're often the fastest way to find out what the org's builders considered the important derived numbers for a given entity, without reading a single report definition.
- Next: [L03 — Declarative-First and the Real Clicks-vs-Code Boundary](./L03-declarative-first-and-the-flow-boundary.md) picks up directly from formula fields, validation rules, and roll-up summaries, and asks the next question — when does declarative automation stop being enough, and what does "real code" actually buy you on this platform.
