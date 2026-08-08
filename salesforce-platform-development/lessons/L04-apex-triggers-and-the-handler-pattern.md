# Apex, Triggers, and the Trigger-Handler Pattern

> Writing Apex for a bulk-first execution context, with one trigger per object delegating to a testable handler.

**Tier:** Novice  ·  **Lesson handle:** A trigger never fires for one record. Write it as if it never will.

---

## Intuition

Picture a mail-sorting facility that receives packages in *trucks*, not one at a time through a mail slot. A truck backs up to the dock, the doors open, and out comes a pallet of two hundred boxes. The sorting facility's whole design assumes this: conveyor belts sized for pallets, workers scanning boxes in batches, a manifest that lists everything on this truck as one unit. If a worker at this facility only knew how to open a mail slot and process one envelope at a time, they would be paralyzed the moment a truck arrived — or worse, they'd try to process the truck one box at a time by hand, checking a paper ledger for every single box, and the line behind them would back up until the whole facility ground to a halt.

Apex triggers are that sorting facility, and Salesforce is that truck. When someone edits one record in the UI, sure, one box comes through — a truck with a single box on the pallet. But when a data import runs, when an integration pushes updates, when a Flow does a bulk update, when a batch job processes a chunk of records, the truck arrives full: up to two hundred records land on the trigger's dock in a single invocation. The trigger does not fire two hundred times. It fires *once*, and it is handed all two hundred records together, in a list.

This is the single fact that separates code that works forever from code that works until the day it matters. If you write your trigger logic assuming there's one record — reach into `Trigger.new[0]` and work with it directly, query something for just that one record, insert one related record — your code will pass every manual test you run in the sandbox, because you'll always be testing by editing one record in the UI. Then a real data load hits it. Two hundred records arrive on the truck. Your code either does the wrong thing (only the first box gets sorted, the other 199 sit ignored) or, far more commonly, it tries to do a database query or a database write *inside a loop over the 200*, and the sorting facility's own resource limits — the governor limits you'll meet properly in the next lesson — physically cannot allow that many trips to the database in one transaction. The transaction dies. The whole truckload rolls back. Nothing was sorted, and the exception message that greets the person running the data load is cryptic and unhelpful.

So before you write a single line of Apex, internalize this: a trigger is a facility built to receive a truck, and the correct code is code that processes the truck's manifest as one job — one query to look up everything the batch needs, one loop in memory to do the work, one database write for everything that changed. Never one trip per box.

---

## What's actually happening

### Apex, briefly, as a language

Apex is a strongly-typed, class-based, Java-flavored language. If you've written Java or C#, the syntax will feel immediately familiar: classes, interfaces, access modifiers (`public`, `private`, `global`), typed collections (`List<Account>`, `Map<Id, Contact>`, `Set<String>`), for-loops, try/catch, and so on. What makes it distinct is that database access is built directly into the language grammar rather than bolted on as a library call.

**SOQL** (Salesforce Object Query Language) is embedded in the syntax with square brackets:

```
List<Account> accts = [SELECT Id, Name, Industry FROM Account WHERE Industry = 'Technology'];
```

That's not a string being parsed at runtime and handed to a driver — it's a first-class language construct, checked at compile time against your actual schema. Misspell a field name and the class won't compile.

**DML** (Data Manipulation Language — insert, update, delete, upsert) is likewise a language keyword, not a method call:

```
insert accts;
update accts;
delete accts;
```

That's the whole surface an experienced engineer needs to start reading Apex comfortably. The part that actually requires new instincts isn't the syntax — it's the *execution context* the code runs inside, and that's the rest of this lesson.

### The context: a trigger fires once per batch, up to 200 records

Here is the fact to memorize before anything else: **a trigger invocation is handed a batch of records, never a single record in isolation, and that batch can contain up to 200 records.**

Where does 200 come from? It's the batch size the platform uses when it hands work to triggers — the size of one "truck." A single UI save produces a batch of one (a truck with one box). But:

- A Data Loader import processes records in batches, and each batch invokes the trigger once with up to 200 records.
- An API integration inserting or updating many records at once triggers the same batching behavior.
- A Flow performing bulk record operations, or a Batch Apex job processing its scope, likewise hands the trigger a multi-record batch.

The trigger code has no idea, and should not care, whether it received one record or two hundred. It should be written identically either way — as code that operates on a *collection*.

This is where the classic beginner mistake lives:

```apex
trigger AccountTrigger on Account (before insert) {
    Account acct = Trigger.new[0]; // WRONG: assumes exactly one record
    acct.Description = 'Created ' + Date.today();
}
```

This compiles. It passes a test where you create one Account in the UI. It silently does the wrong thing — only touching the first record — the moment 200 Accounts arrive in one batch, and every record from index 1 through 199 is left untouched with no error raised. Worse versions of this mistake put a SOQL query or a DML statement inside a `for` loop over `Trigger.new`, which doesn't silently misbehave — it throws a governor-limit exception and rolls back the *entire* batch, because now you're attempting 200 separate database round-trips in a context that permits only a small fixed number of them per transaction (the next lesson covers this budget in detail).

The fix is always the same shape: loop over the collection once to gather what you need, do **one** query (if any) for everything the whole batch requires, loop again in memory to compute results, and do **one** DML statement for everything the whole batch produced. This discipline is called *bulkification*, and it is not optional style — it is the only way trigger code survives contact with a real data volume.

### Context variables: what the trigger can see

Inside a trigger, Salesforce populates a set of implicit context variables that describe what fired and what the records looked like:

- **`Trigger.new`** — a `List` of the records after the change (available on insert, update, undelete).
- **`Trigger.old`** — a `List` of the records before the change (available on update, delete).
- **`Trigger.newMap`** — a `Map<Id, SObject>` version of `Trigger.new`, keyed by record Id (not available on insert, because the records don't have Ids yet before they're saved).
- **`Trigger.oldMap`** — a `Map<Id, SObject>` version of `Trigger.old`.
- **Boolean context flags** — `Trigger.isInsert`, `Trigger.isUpdate`, `Trigger.isDelete`, `Trigger.isUndelete`, `Trigger.isBefore`, `Trigger.isAfter` — let one trigger body branch on which event fired.

The map variants exist specifically so you can detect *change*: comparing `Trigger.newMap.get(id).SomeField` against `Trigger.oldMap.get(id).SomeField` for each record is how you write "only do this if the field actually changed" logic across a whole batch, without a separate query.

### The before/after split

Every trigger event happens at one of two moments relative to the database write, and the two moments have very different rules.

**Before triggers** (`before insert`, `before update`, `before delete`) run *before* the records are committed to the database. This is your chance to look at and *change the records themselves* — set a default value, normalize a field, compute a derived value — by directly mutating fields on the `Trigger.new` records. Whatever you change here gets saved as part of the same write; you never issue DML to save changes to the trigger's own records in a before context, because the platform is about to write them anyway. Since nothing has hit the database yet, records in a before-insert context have no Id.

**After triggers** (`after insert`, `after update`, `after delete`, `after undelete`) run *after* the records are committed. Now `Trigger.new` records have real, permanent Ids. This is the right place to do anything that needs an Id that didn't exist before — creating related child records, calling out to another system with the new record's identifier, updating a *different* object based on what just happened. Because the records are already saved, changing a field on `Trigger.new` here does nothing on its own; if you need to modify the *same* records further, that requires a separate DML statement, and separate DML statements have consequences.

That last point deserves its own line: **before triggers avoid DML because the save is about to happen anyway, and avoiding an extra DML statement also avoids re-entrancy** — issuing DML on the trigger's own object from inside its own trigger can cause the trigger to fire again on those records, and a badly guarded recursive re-fire is a classic way to blow through the DML-statement and CPU-time budgets or create an infinite loop. `after` triggers doing DML on *related* objects don't have this specific self-recursion risk, but any DML anywhere still consumes the shared per-transaction budget covered in the next lesson.

The rule of thumb: **mutate in memory in before, do related-record work and anything ID-dependent in after.**

```mermaid
stateDiagram-v2
    [*] --> BeforeInsert: 200 new records submitted

    BeforeInsert: before insert<br/>Trigger.new has no Ids yet
    BeforeInsert --> Validate: mutate fields in memory<br/>(defaulting, normalization)
    Validate --> Save: no DML here,<br/>changes ride along with the save

    Save: platform commits the 200 records
    Save --> AfterInsert

    AfterInsert: after insert<br/>Trigger.new now has real Ids
    AfterInsert --> RelatedWork: create related child records,<br/>call external systems,<br/>update other objects
    RelatedWork --> [*]: one DML for all related work

    note right of BeforeInsert
        before update / before delete
        follow the same shape:
        mutate Trigger.new in memory,
        no DML on this object here
    end note

    note right of AfterInsert
        after update / after delete / after undelete
        follow the same shape:
        Ids and committed state available,
        DML against related objects is safe
    end note
```

### The trigger-handler pattern

A trigger body written directly in the `.trigger` file is hard to unit test — Apex test classes can insert records and let the trigger fire, but they can't call trigger logic as an isolated method, and untestable logic tends to rot. The pattern the Salesforce developer community converged on to fix this — with no single canonical author, though lineage is usually traced back to Kevin O'Hara's early trigger framework and carried forward by successors like the Trigger Actions Framework — is the **trigger-handler pattern**.

The shape: exactly **one trigger per object**, and that trigger's entire body is a thin dispatcher that delegates every context to a **handler class**. The handler holds the real logic as ordinary, testable methods — one method per context (`beforeInsert`, `afterUpdate`, and so on) — which means you can call those methods directly from a test without needing the full trigger machinery to fire. A well-built handler also exposes two more things: an explicit **ordering** of the pieces of logic that run in each context (so "validate, then default, then calculate" is a readable list, not an accident of file position), and a **bypass switch** — a static flag or custom setting a script or another trigger can set to skip the handler's logic entirely, which matters enormously during data migrations and integration replays where you deliberately do not want your automation re-running.

Say this plainly, because guides and blog posts often blur it: **the trigger-handler pattern is a widely adopted community convention, not an official Salesforce standard.** Salesforce's own documentation does not mandate it, ship an official framework for it, or require it to pass any review. You will find it in the overwhelming majority of professionally maintained orgs because it solves real, recurring pain — testability, ordering, recursion control — but you adopt it because those problems are real in your org, not because a platform doc told you to.

```mermaid
flowchart TD
    T["AccountTrigger<br/>(one trigger, all contexts)"] --> BP{"Bypass switch set?<br/>(static flag / custom setting)"}
    BP -->|Yes, skip| SKIP["Return immediately<br/>no logic runs"]
    BP -->|No, proceed| DISPATCH["Handler.dispatch(Trigger context)"]

    DISPATCH --> BI{"before insert?"}
    DISPATCH --> BU{"before update?"}
    DISPATCH --> AI{"after insert?"}
    DISPATCH --> AU{"after update?"}

    BI -->|Yes| BI1["1. DefaultFields.apply(Trigger.new)"]
    BI1 --> BI2["2. Validate.checkRequired(Trigger.new)"]

    AI -->|Yes| AI1["1. RelatedRecords.create(Trigger.new)"]
    AI1 --> AI2["2. Integration.notifyExternalSystem(Trigger.new)"]

    BI2 --> DONE["return to platform,<br/>save proceeds"]
    AI2 --> DONE2["return to platform,<br/>transaction continues"]

    style BP fill:#d6e8f7,stroke:#246,color:#000
    style SKIP fill:#f9d5d3,stroke:#b23,color:#000
    style DISPATCH fill:#d9f2d9,stroke:#284,color:#000
```

Notice the ordering is explicit and numbered inside each context — that's the whole point. Anyone reading the handler can see exactly what runs, in what order, and can add a new step by inserting a line rather than hoping their new trigger doesn't race an existing one.

### Testing: `@isTest`, `Test.startTest`/`Test.stopTest`, and the coverage gate

Apex test classes are marked with the `@isTest` annotation, and test *methods* inside them are marked `@isTest` (or the older `testMethod` keyword) as well. A test class runs in its own transaction with its own fresh, empty view of the org's data — you don't see the real org's records, and the real org never sees anything your test inserts. This means every test has to set up its own data: insert the Accounts, Contacts, or whatever records the logic under test needs, before exercising it.

Inside a test method, code wrapped between `Test.startTest()` and `Test.stopTest()` gets a **fresh set of governor limits**, separate from whatever the test's setup code already consumed. This exists so that setup-heavy tests (inserting a lot of records to establish realistic state) don't eat into the limit budget you're actually trying to test against. `Test.stopTest()` also forces any asynchronous work queued inside the block — `@future` calls, Queueable jobs, scheduled jobs — to run synchronously before the method continues, which is how you can assert on the *results* of async work inside a synchronous test.

```apex
@isTest
private class AccountTriggerHandlerTest {
    @isTest
    static void insertsBulkAccountsAndDerivesDefaults() {
        List<Account> accts = new List<Account>();
        for (Integer i = 0; i < 200; i++) {
            accts.add(new Account(Name = 'Test Account ' + i));
        }

        Test.startTest();
        insert accts;
        Test.stopTest();

        List<Account> saved = [SELECT Id, Description FROM Account];
        System.assertEquals(200, saved.size());
        for (Account a : saved) {
            System.assertNotEquals(null, a.Description);
        }
    }
}
```

That test deliberately inserts 200 records, not one — because a test that only ever exercises a single record will never catch the exact mistake this lesson opened with.

Then the hard gate, stated precisely because it is often misquoted: **to deploy Apex to a production org, the org-wide average code coverage across all Apex must be at least 75%, and every trigger must have at least one line of test coverage.** Coverage is a *deploy gate*, not a quality signal on its own — a test with no meaningful assertions can hit 100% coverage on a method while proving nothing about whether it's correct. Write tests that assert real outcomes (record counts, field values, exception behavior on bad input) against realistic bulk data, and let the coverage percentage be a byproduct of that discipline rather than the goal itself.

### Execution mode: triggers always run in system mode

One fact to carry forward, because it becomes sharply relevant when you study the platform's security model: **Apex triggers always execute in system mode and cannot declare a sharing keyword or an explicit access mode.** A regular Apex class can be marked `with sharing`, `without sharing`, or `inherited sharing`, and — depending on the API version it's compiled against — database operations inside it can run in system mode or enforce the running user's permissions. A trigger has no such declaration available to it at all; it simply runs with full system-level access to the object it's defined on, every time, regardless of API version or who caused it to fire.

This means any access-control enforcement that needs to apply to the effects a trigger produces has to be built deliberately inside the trigger's logic (or inside the handler/service classes it calls) — it is never inherited automatically the way it can be for an ordinary class.

---

## The workflow (copy this)

Follow this sequence every time you build automation on an object with a trigger.

**1. Confirm a trigger is the right tool.**

Before writing a trigger, check whether the requirement can be met declaratively. Triggers are for cases that genuinely need bulk-safe procedural logic, complex branching across many objects, or integration callouts with real error handling — not for a field default a formula field could handle.

**2. Create (or confirm) exactly one trigger for the object.**

If a trigger already exists for the object, add your logic to its handler rather than creating a second trigger. Multiple triggers on the same object for the same event is a common source of unpredictable ordering.

**3. Write the trigger body as a thin dispatcher.**

The `.trigger` file itself should do nothing but check the bypass switch and call into the handler with the context. No business logic lives in the trigger file.

**4. Write handler methods per context, in explicit order.**

One method per relevant context (`beforeInsert`, `beforeUpdate`, `afterInsert`, `afterUpdate`, `beforeDelete`, `afterDelete`, `afterUndelete` — only the ones you actually need). Inside each, list the steps in the order they must run, as a readable sequence of calls, not as tangled inline logic.

**5. Assign work to before or after correctly.**

Field defaulting and derivation on the trigger's own records → before, mutate in memory, no DML. Anything needing an Id, or touching a related object → after, with DML batched into as few statements as possible.

**6. Write bulk-first from the first line.**

No SOQL or DML inside a loop over `Trigger.new` or `Trigger.old`. Query once (if needed) into a `Map` keyed by Id, loop in memory, accumulate results into a `List`, and issue one DML statement per operation type at the end.

**7. Add the bypass switch.**

Give the handler a way to be skipped entirely — a static Boolean, a custom setting, whatever fits the org's existing conventions — so data migrations and integration replays can opt out deliberately.

**8. Write bulk tests before declaring it done.**

At minimum, one test that exercises a single record and one that exercises 200 records inserted or updated together. Assert real outcomes, not just "no exception was thrown." Confirm coverage meets the 75% org-wide bar and that the trigger itself has at least one covered line.

**9. Trace the batch through on paper.**

Before shipping, walk through what happens when 200 records arrive at once: how many SOQL queries fire, how many DML statements fire, and whether either count is fixed regardless of batch size (it should be) or grows with the batch size (it shouldn't).

---

## Produce the artifact

Fill this out for any trigger you're building or reviewing. It forces the before/after and bulk-safety decisions into the open before code gets written.

```
=== TRIGGER DESIGN BLOCK ===

Object: ___________________________________
Trigger name: _____________________________
Handler class: ____________________________

--- CONTEXTS NEEDED ---
[ ] before insert   [ ] before update   [ ] before delete
[ ] after insert    [ ] after update    [ ] after delete   [ ] after undelete

--- PER-CONTEXT LOGIC (in execution order) ---
Context: ______________
  1. _______________________________  (before/after appropriate? mutate-in-memory or DML?)
  2. _______________________________
  3. _______________________________

Context: ______________
  1. _______________________________
  2. _______________________________

--- BULK SAFETY CHECK ---
SOQL queries per invocation:  fixed count? [yes/no]   how many: _____
DML statements per invocation: fixed count? [yes/no]  how many: _____
Any query or DML inside a loop over Trigger.new/old? [yes/no — must be NO]

--- BYPASS ---
Mechanism: [static flag / custom setting / other]: _____________
Who is expected to set it, and when: ___________________________

--- TESTS ---
Single-record test:      [name] _________________________
Bulk (200-record) test:  [name] _________________________
Assertions are on:       [record counts / field values / exception behavior — not just "no error"]
Org-wide coverage after this change: _____%
Trigger has ≥1 covered line: [yes/no]
```

---

## Pitfalls

**Pitfall 1: Assuming `Trigger.new` has exactly one record**

Code that reaches directly into `Trigger.new[0]`, or that otherwise treats the trigger as firing per-record, works perfectly in manual UI testing and breaks the moment a real bulk operation arrives.

The tell: any indexing into `Trigger.new` or `Trigger.old` by a fixed position (`[0]`) instead of iterating the whole collection.

Fix: always process the full collection with a `for` loop or a bulk-oriented method call. Never assume a batch size of one.

**Pitfall 2: SOQL or DML inside a loop over the trigger records**

A query or a DML statement placed inside a `for (SObject rec : Trigger.new)` loop issues one database round-trip per record. Two hundred records means two hundred round-trips inside one transaction, which blows past the fixed per-transaction limits covered in the next lesson and throws an uncatchable-in-practice limit exception, rolling back the entire batch.

The tell: a `[SELECT ...]` or `insert`/`update`/`delete` statement literally inside the body of a loop that iterates trigger records.

Fix: move the query above the loop (querying for everything the whole batch needs at once, typically into a `Map<Id, SObject>`) and move the DML below the loop (accumulating results into a `List` during the loop, then issuing one DML statement after it ends).

**Pitfall 3: Doing DML on the trigger's own records inside a before context**

A `before update` trigger that calls `update Trigger.new` (or similar) to save a field change is redundant at best — the platform is about to save those records anyway — and at worst causes re-entrant firing that's hard to reason about and easy to turn into runaway recursion.

The tell: DML against the trigger's own SObject type appearing inside a `before` context handler.

Fix: in before contexts, mutate the fields on the `Trigger.new` records directly in memory and let the platform's own save carry the change through. Reserve DML for after contexts and for objects other than the one the trigger is defined on.

**Pitfall 4: Multiple triggers on the same object**

A second trigger gets added to an object — maybe by a different team, maybe because someone didn't realize one already existed — and now two independent trigger bodies fire on the same event with no defined relative order and no shared bypass mechanism.

The tell: searching Setup for triggers on an object returns more than one for the same object.

Fix: consolidate into a single trigger delegating to a single handler (or a handler that itself composes multiple ordered pieces of logic). One trigger per object, full stop.

**Pitfall 5: Business logic living directly in the `.trigger` file**

Conditionals, field math, and callouts get written straight into the trigger body because it was faster than creating a handler class. This logic is now nearly impossible to unit test in isolation — a test has to insert real records and let the whole trigger fire just to exercise one branch — and it tends to accumulate without any visible ordering.

The tell: a `.trigger` file with more than a handful of lines, or with `if` statements and business rules inside it.

Fix: reduce the trigger body to a bypass check and a call into a handler class. Move every piece of logic into named, individually testable handler methods.

**Pitfall 6: Coverage without assertions**

A test method inserts records, lets a trigger fire, and ends — no `System.assertEquals`, no check on the resulting state, nothing that would fail if the logic were wrong. It contributes to the 75% coverage number and gates deployment, but it proves nothing.

The tell: a test method with no assertion statements, or assertions that only check "no exception was thrown."

Fix: assert on the actual outcome — the field values, the record counts, the related records created, the specific exception type and message for invalid input. Coverage percentage should be a side effect of testing real behavior, not the goal being optimized for directly.

**Pitfall 7: Believing a trigger can run "as the user" like a class can**

Someone reads about the user-mode Apex shift and assumes it applies to triggers too — that a trigger will now enforce the running user's field-level security and sharing automatically.

The tell: expecting a trigger's DML or SOQL to be restricted by the running user's permissions without any explicit enforcement code inside the trigger or its handler.

Fix: remember triggers always run in system mode, with no sharing keyword and no access-mode declaration available at all. If a trigger's effects need to respect the running user's access, that enforcement has to be written deliberately inside the trigger's own logic — it is never automatic.

---

## Terms used

- **Apex** — Salesforce's strongly-typed, Java-flavored programming language, with SOQL and DML built directly into the syntax.

- **SOQL (Salesforce Object Query Language)** — the query language for reading records from the platform's data store, embedded in Apex syntax with square brackets and checked at compile time against the schema.

- **DML (Data Manipulation Language)** — the `insert`/`update`/`delete`/`upsert` keywords used to write changes to the database; a first-class part of Apex syntax, not a library call.

- **Trigger** — a piece of Apex that runs automatically when records on a given object are inserted, updated, deleted, or undeleted; invoked once per batch of up to 200 records, never once per record.

- **Batch (trigger context)** — the collection of records — up to 200 — handed to a single trigger invocation. Where the batch comes from (UI save, data load, API call, Flow, Batch Apex) varies; the trigger code must handle any size uniformly.

- **Bulkification** — the discipline of writing trigger and Apex logic to operate on collections with a fixed, small number of SOQL queries and DML statements regardless of how many records are in the batch, rather than one query or DML statement per record.

- **`Trigger.new` / `Trigger.old`** — the `List` of records after and before the change, respectively, available in the relevant contexts.

- **`Trigger.newMap` / `Trigger.oldMap`** — `Map<Id, SObject>` versions of the above, used to look up a specific record's before/after state by Id and detect field-level change across a batch.

- **Before context** — a trigger context (`before insert`, `before update`, `before delete`) that runs prior to the database commit; the place to mutate the trigger's own records in memory without DML.

- **After context** — a trigger context (`after insert`, `after update`, `after delete`, `after undelete`) that runs after the database commit, when records have real Ids; the place for DML against related records and anything Id-dependent.

- **Trigger-handler pattern** — a community convention (not an official Salesforce standard) of one trigger per object that delegates its entire body to a handler class holding testable, ordered logic, typically with a bypass mechanism. Traces its lineage to community frameworks including Kevin O'Hara's early trigger framework and successors like the Trigger Actions Framework.

- **Bypass switch** — a mechanism (commonly a static Boolean flag or a custom setting) that lets calling code deliberately skip a handler's logic, used during data migrations and integration replays.

- **`@isTest`** — the annotation marking a class or method as Apex test code, which runs in its own isolated transaction with no visibility into the org's real data.

- **`Test.startTest()` / `Test.stopTest()`** — test-code markers that grant the enclosed code a fresh set of governor limits (separate from setup code) and force any queued asynchronous work to run synchronously before the method continues.

- **Code coverage gate** — the deployment requirement that Apex code coverage be at least 75% org-wide, with every trigger having at least one covered line, in order to deploy to a production org.

- **System mode** — an execution mode with full access to data and metadata, ignoring the running user's object, field, and record-level permissions. Apex triggers always run this way and cannot opt out of it.

---

## Going deeper

**Read:**

- The Apex Developer Guide's sections on triggers and on testing — read the trigger context variables reference directly rather than from memory, since exact availability per context (for example, which variables are populated on insert versus update versus delete) is easy to misremember.
- Community write-ups on the trigger-handler pattern and its lineage (Kevin O'Hara's original framework, and later community frameworks like the Trigger Actions Framework) — read a couple of different implementations side by side to see that the *shape* (one trigger, a handler, explicit ordering, a bypass) is the convention, while the specific class structure varies by author.
- The Apex testing best-practices documentation on writing meaningful assertions and bulk test data, which goes well beyond "hit 75%."

**Practice:**

Take an object in a sandbox (or a scratch org) with no existing trigger and build one from scratch following the workflow above: a single trigger delegating to a handler, a before-context method that defaults a field in memory, an after-context method that creates one related child record per parent, a bypass switch, and two tests — one single-record, one 200-record. Then deliberately break bulk-safety (move a query inside the loop) and watch the 200-record test fail with a limit exception. Put it back. This is the fastest way to feel viscerally why bulkification isn't optional.

**Bridge to Rung 5:**

This lesson established the shape bulk-safe Apex has to take, but only gestured at *why* the limits are so unforgiving. Rung 5 makes that precise: the exact per-transaction ceilings on SOQL queries, DML statements, CPU time, and heap; why they're enforced this strictly on a shared multi-tenant runtime; and how choosing an asynchronous execution boundary (`@future`, Queueable, Batch, Scheduled) gives a piece of work a fresh limit budget rather than just "making it faster." The trigger-handler shape you just learned is what makes it possible to reason clearly about which piece of logic is consuming which part of that budget.
