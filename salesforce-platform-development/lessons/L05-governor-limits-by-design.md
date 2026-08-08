# L05 — Governor Limits as the Defining Constraint

> The per-transaction resource budget isn't a performance ceiling you bump into occasionally — it's the specification your code is written against from the first line, because the runtime is shared and nobody gets to raise it.

**Tier:** Intermediate  ·  **Lesson handle:** Take one save on a busy object, enumerate every SOQL query and DML statement everything that fires on it will issue, and show the running total against the transaction's budget.

---

## Intuition

Picture a shared commercial kitchen. A dozen food trucks rent time in it, each running their own menu, their own staff, their own equipment. The kitchen doesn't care whose burger is on the grill — it cares that nobody hogs all six burners for forty minutes, nobody leaves every pot dirty and stacked in the sink, nobody runs the walk-in door open long enough to spoil everyone else's inventory. So the kitchen manager posts hard rules on the wall: max four burners per fifteen-minute slot, dishes must be back in circulation within an hour, walk-in door closed within ten seconds. Break a rule and your slot ends immediately — food half-cooked, no appeal.

That's a governor limit. Salesforce runs your Apex transaction on shared infrastructure alongside every other customer's orgs, at the same moment, on the same physical machines (rung 1 established this). If your code could run an unbounded number of database queries or hold the CPU indefinitely, one badly written trigger in one org could degrade the platform for everyone else sharing that hardware. So instead of trusting each tenant to behave, the platform enforces hard, fixed ceilings on every transaction — a maximum number of queries, a maximum amount of memory, a maximum slice of processor time — and if you cross any one of them, the transaction is killed and rolled back, no partial credit, no appeal to a human, no environment variable that raises the number.

Here's the part that trips up experienced engineers arriving from other stacks: on most platforms, resource limits are things you tune. You profile, you find the query that's slow, you add an index, you scale the box, you raise a connection-pool size in a config file. Governor limits are none of that. They are fixed by Salesforce, identical for every customer, non-negotiable through any support channel, and — this is the crucial reframe — they are not a warning sign that your code is inefficient. They are the actual specification for how Apex code must be shaped. You don't write code and then optimize it to fit inside the limits. You design against the limits from the first line, the same way you'd design a shipping container's contents against its fixed dimensions rather than pack it and hope.

The kitchen has one more feature worth carrying forward: a food truck that needs to slow-braise a brisket for six hours doesn't try to do it during its fifteen-minute burner slot. It preps ingredients during the slot and hands the actual braising off to a separate overnight process with its own separate time allowance. That's the async boundary you'll meet later in this lesson — moving work to `@future`, Queueable, Batch, or Scheduled Apex doesn't just move it off the critical path, it hands the work a *fresh* set of limits to work within. Understanding when and how to make that handoff is half of writing Apex that survives contact with real data volume.

---

## What's actually happening

### Why the limits exist, and why they're fixed

Rung 1 covered the mechanism: your org is a logical tenant inside a shared runtime, not a machine you were given. Governor limits are the enforcement layer of that arrangement. Every transaction — a button click, a REST call, a scheduled job firing, a trigger cascading through automation — gets a fresh, isolated budget of resources for that single transaction, and the platform tracks consumption against that budget in real time as your code runs. Cross any single ceiling and Salesforce throws a `LimitException` that, in practice, you cannot meaningfully catch and recover from — the transaction is over, and everything it did rolls back.

The fixed part is not an accident or a temporary limitation waiting for a bigger server. It's the mechanism that makes multi-tenancy survivable at all. If Salesforce support could raise your SOQL limit because your org "really needs it," the ceiling would stop meaning anything, and the platform would be back to trusting individual customers not to overwhelm shared hardware — the exact problem the limits exist to prevent. So the numbers below are not targets to approach carefully. They are walls. Design so you never get close.

### The numbers, verbatim, per transaction

These are the ceilings from the Apex Developer Guide, current as of API 67.0 (Summer '26). Memorize the shape of this table before you memorize the individual numbers — the pattern (a query-count limit, a row limit, a DML-count limit, a DML-row limit, a CPU limit, a memory limit) is what generalizes; the exact figures are what you look up when you need precision.

| Resource | Synchronous | Asynchronous |
|---|---|---|
| SOQL queries issued | 100 | 200 |
| Total SOQL rows retrieved | 50,000 | 50,000 |
| SOSL queries issued | 20 | 20 |
| DML statements issued | 150 | 150 |
| Total DML rows processed | 10,000 | 10,000 |
| CPU time consumed | 10,000 ms | 60,000 ms |
| Heap size | 6 MB | 12 MB |
| Callouts | 100 (cumulative timeout 120 s) | 100 |

Sitting alongside that table: a maximum of **50 `@future` method invocations** per transaction; a maximum of **50 `System.enqueueJob` calls** from a synchronous context, collapsing to **just 1** if you're already inside an async context (a Queueable can enqueue exactly one more Queueable, not fifty — this is the mechanism that stops infinite chaining); and a platform-wide ceiling of **100 Apex classes scheduled concurrently** (only 5 in a Developer Edition org).

Two things about this table deserve to be said explicitly rather than left implicit. First, the async column has *higher* ceilings than sync across the board — double the SOQL queries, six times the CPU time, double the heap. That's the concrete, numeric reason async Apex exists as a pattern, not just "because callouts are slow." Second — and this is the trap that catches people who've internalized "async means the async column applies" — **Scheduled Apex is asynchronous in every practical sense (it runs on a cron, off the immediate request path) but it is governed under the *synchronous* limits.** A scheduled job that assumes it has 60,000 ms of CPU because it's "async" will hit the wall at 10,000 ms. This single fact has cost more than one engineer a debugging afternoon, because the natural assumption — everything not running inline with a user click gets the generous budget — is simply wrong for this one execution context. Flag it now so you don't discover it in production.

One more grounding point: these are *per-transaction* numbers, and "transaction" doesn't mean "your Apex method." It means the entire unit of work that started when the outermost trigger, button click, batch chunk, or API call began, and everything that fires as a consequence of it — your trigger, three other triggers on the same object, a handful of record-triggered Flows, roll-up summary recalculation, sharing recalculation — all draw from the *same* pool of 100 queries and 10,000 ms. You'll come back to this at the end of the lesson, because it's the single most commonly mis-scoped idea in governor-limit thinking.

### Bulkification: the only style that survives

If the limits are the specification, bulkification is the coding style that specification forces on you. The rule is short: **never put a SOQL query or a DML statement inside a loop.** Every iteration of a loop that queries or writes is one more unit consumed from a budget that doesn't grow no matter how many records show up.

The mechanical pattern that satisfies this, every time, has three steps:

1. **Query once, into a map keyed by Id.** If you need related records for every item in a trigger batch, issue one SOQL query — using an `IN` clause against the batch's Ids, or a relationship subquery — and load the results into a `Map<Id, SObject>`.
2. **Loop in memory.** Iterate the trigger batch (or whatever collection you're processing) and read from the map you already built. No database access happens inside this loop — it's pure in-memory logic, and pure in-memory logic doesn't consume any governor budget worth worrying about (heap aside).
3. **Accumulate into a list, then issue one DML statement at the end.** Instead of updating each record as you go, collect the changed records into a `List<SObject>` inside the loop, and call a single `update` (or `insert`, or `upsert`) on the whole list after the loop finishes.

The result: whether the trigger fires for 1 record or 200, the transaction issues the same fixed handful of queries and DML statements. That invariance — resource consumption independent of record count, up to the platform's own batch ceiling — is the entire point. Code that queries or writes once per record works flawlessly against the five test records in a sandbox and then throws a `LimitException` the day someone imports a real 200-record file, because 200 records times "one query per record" blows straight through the 100-synchronous-query ceiling. This isn't a rare edge case to guard against — it's the *default* volume any real data load, integration, or bulk API call will hand your trigger, which is why rung 4 already told you to write triggers as if they'll never see a single record.

### An unbulkified loop failing, versus the bulkified rewrite

The sequence below shows the same requirement — "look up each Contact's Account and update a field on it" — implemented two ways. The first issues one SOQL query per Contact and one DML statement per Contact; the second issues exactly one of each, regardless of batch size.

```mermaid
sequenceDiagram
    participant Trig as "ContactTrigger (200 records)"
    participant Bad as "Unbulkified handler"
    participant DB as "Database"

    Trig->>Bad: afterUpdate(Trigger.new — 200 Contacts)
    loop for each of 200 Contacts
        Bad->>DB: SELECT Id FROM Account WHERE Id = :contact.AccountId
        DB-->>Bad: Account row
        Bad->>DB: UPDATE Account SET ...
        DB-->>Bad: done
    end
    Note over Bad,DB: Query #101 and DML #151<br/>both throw LimitException, transaction rolls back
```

```mermaid
sequenceDiagram
    participant Trig as "ContactTrigger (200 records)"
    participant Good as "Bulkified handler"
    participant DB as "Database"

    Trig->>Good: afterUpdate(Trigger.new — 200 Contacts)
    Good->>Good: build Set of AccountIds from all 200 Contacts
    Good->>DB: ONE SELECT Id, ... FROM Account WHERE Id IN :accountIds
    DB-->>Good: Map of up to 200 Account rows
    loop for each of 200 Contacts, in memory only
        Good->>Good: read from the map, accumulate changed Account into a List
    end
    Good->>DB: ONE UPDATE on the accumulated List
    DB-->>Good: done
    Note over Good,DB: One query and one DML,<br/>identical cost whether the batch is 1 record or 200
```

The unbulkified version isn't slightly worse — it's categorically broken at scale. It will pass every test you write against a handful of records and then fail the first time it meets real data, which is exactly the trap: the failure is invisible until volume exposes it, and by then it's usually a production incident during a data load rather than something caught in review.

### Choosing an async boundary

Sometimes bulkification alone isn't enough — the work genuinely needs more room than even the async-column limits inside the *current* transaction provide, or it needs to happen after a callout that can't run synchronously from a trigger, or it needs to process a data volume too large for any single transaction regardless of how well it's bulkified. That's when you move work to an async execution context — and the reason to do that is fundamentally about limits, not about speed. Handing work to `@future`, Queueable, Batch, or Scheduled Apex hands it a fresh transaction with its own governor budget, separate from the transaction that triggered it.

Each of the four options makes a different tradeoff:

- **`@future` methods** are the simplest form: fire-and-forget, run in their own transaction at some point after the current one commits, capped at 50 invocations per transaction. The catch is the parameter contract — `@future` methods accept only primitive types and collections of primitives (no sObjects, no complex objects), which pushes you toward passing Ids and re-querying inside the future method. There's no way to monitor or chain from a `@future` call once it's fired.
- **Queueable Apex** is the modern general-purpose async tool: it accepts real objects as state (implement `Queueable`, hold whatever you need as instance fields), and — critically — a Queueable can enqueue another Queueable, giving you a chaining mechanism `@future` doesn't have. That chaining is exactly why the enqueue limit collapses from 50 to 1 once you're already inside an async context: unrestricted chaining would let one bad job spin forever.
- **Batch Apex** is built for processing large record sets that don't fit in a single transaction at all: it implements a start/execute/finish contract, and the platform automatically chunks the record set into scope-sized pieces, each running as its own governed transaction. *(The default and maximum scope size, `Database.Stateful` semantics for carrying state across chunks, and the maximum number of concurrently active batch jobs are details worth confirming in current docs before you design a batch job around specific numbers — they weren't verified for this lesson.)*
- **Scheduled Apex** runs on a cron-like schedule via the Schedulable interface — and, as flagged above, is the one option that does *not* get the generous async limits. Treat anything you schedule as if it were running synchronously, because governance-wise, it is.

The flowchart below threads that decision, including the gotcha that scheduled Apex doesn't get the reward you'd expect from being asynchronous.

```mermaid
flowchart TD
    START["Work needs to happen<br/>outside the current transaction"] --> Q1{"Does it need to run<br/>on a recurring schedule?"}
    Q1 -->|Yes| SCHED["Scheduled Apex"]
    SCHED --> WARN["Gotcha: still governed under<br/>SYNCHRONOUS limits<br/>(10,000 ms CPU, 100 SOQL)<br/>despite running async"]

    Q1 -->|No| Q2{"Is the record set too large<br/>for one transaction, even bulkified?"}
    Q2 -->|Yes| BATCH["Batch Apex<br/>(platform chunks the set,<br/>each chunk its own transaction)"]

    Q2 -->|No| Q3{"Do you need to pass real<br/>objects as state, or chain<br/>into a follow-up job?"}
    Q3 -->|Yes| QUEUE["Queueable Apex<br/>(object state, can chain —<br/>but only 1 enqueue from<br/>inside an async context)"]

    Q3 -->|No| Q4{"Simple fire-and-forget,<br/>primitive params only?"}
    Q4 -->|Yes| FUTURE["@future method<br/>(max 50 per transaction,<br/>no chaining, no monitoring)"]
    Q4 -->|No| QUEUE

    style WARN fill:#f9d5d3,stroke:#b23,color:#000
```

### A transaction's lifecycle: accumulation, then commit or rollback

It helps to see the whole transaction as a single state machine rather than a sequence of independent operations. Every SOQL query, every DML statement, every millisecond of CPU accumulates against the budget the moment the transaction begins — and the moment any single ceiling is crossed, the entire transaction, no matter how much useful work it already did, rolls back as if none of it happened.

```mermaid
stateDiagram-v2
    [*] --> TransactionStart

    TransactionStart --> Accumulating: trigger, Flow, batch chunk,<br/>or API call begins
    Accumulating --> Accumulating: each SOQL query, DML statement,<br/>CPU tick, and heap allocation<br/>adds to the running total

    Accumulating --> LimitCheck: every resource-consuming<br/>operation is checked against<br/>its ceiling as it happens

    LimitCheck --> Accumulating: under every ceiling,<br/>keep going
    LimitCheck --> LimitException: any single ceiling exceeded<br/>(queries, rows, DML, CPU, heap, callouts)

    Accumulating --> Committing: all work in the transaction<br/>completes successfully
    Committing --> [*]: changes persisted

    LimitException --> Rollback: uncatchable in practice —<br/>the transaction cannot recover
    Rollback --> [*]: ALL work in this transaction<br/>undone, including work that<br/>was already "successful"

    note right of LimitException
        A transaction that did 199
        successful DML statements
        and then issued a 151st
        loses all 199 of them too.
    end note
```

The note on that diagram is the emotional core of this lesson. Governor limits don't fail gracefully. There's no partial success, no "committed what fit and warned about the rest." One statement over any ceiling and the whole transaction — everything it touched, including work that had nothing to do with the operation that tipped it over — is undone. That's why the discipline has to be upfront design, not after-the-fact defensive coding.

### Budgeting the whole transaction, not just your code

This is the idea the earlier sections have been building toward, and it's the one that separates competent Apex writers from people who genuinely understand the platform's constraint model: **the budget belongs to the transaction, not to your method.**

When a record saves on a busy object, the 100-query, 10,000-ms budget for that transaction is shared by every single thing that fires as a consequence of that save — not just the Apex trigger you wrote. If the object has three other triggers from other features, two record-triggered Flows doing their own lookups and updates, a roll-up summary field recalculating, and sharing rules re-evaluating because a field that affects visibility changed, all of that draws from the *exact same* pool your trigger draws from. You can write your own handler in flawless bulkified style, consuming exactly one query and one DML statement no matter the batch size, and still watch the transaction blow through its SOQL ceiling — because the other five things firing on that same save weren't as careful, and there's no per-feature allowance to protect you from someone else's mistake.

This is why rung 3's framing matters here too: Flow and Apex genuinely share one governor budget. A "we moved it to Flow so it wouldn't count against the Apex limits" plan is based on a misunderstanding — ten record-triggered Flows plus a trigger plus roll-up recalculation on one object all draw on the same fixed pool regardless of which layer wrote each piece.

The practical discipline this produces: before you add a new trigger, a new Flow, or a new automation to an object, go find out what already fires on that object and add up what it already consumes. If the existing automation on Account already uses 60 of the 100 available synchronous queries during a typical save, your new feature doesn't get a fresh 100 to work with — it gets whatever's left, and it inherits the responsibility of not being the automation that finally tips the whole save over the edge.

---

## The workflow (copy this)

Follow this sequence whenever you're about to add automation — Apex or otherwise — to an object, or whenever you're diagnosing a `LimitException`.

**Step 1: Identify the transaction boundary.** What single user action, API call, batch chunk, or scheduled job starts this transaction? Everything that fires as a downstream consequence of that one starting event shares one budget — draw the boundary before you count anything.

**Step 2: Enumerate everything that fires inside that boundary.** On the object in question, list every trigger, every record-triggered Flow, every roll-up summary recalculation, every sharing rule re-evaluation that the save could trigger. Don't just list your own code — list all of it.

**Step 3: For each item, estimate its SOQL query count and DML statement count per invocation.** If you don't know, go read the code or the Flow's elements. A rough estimate beats no estimate.

**Step 4: Sum the totals and compare against the ceiling for the execution context.** Synchronous (100 SOQL / 150 DML) unless you've deliberately moved into an async context — and remember Scheduled Apex still uses the synchronous numbers.

**Step 5: If your addition would push the total over any ceiling, choose a mitigation before writing code.** Options, roughly in order of preference: tighten your own bulkification further, consolidate duplicate queries across existing automations if you have the access to do so, or move your work to an async context that gets a fresh budget (using the flowchart above to pick which one).

**Step 6: Write the automation using the mechanical bulkification pattern.** Query once into a map, loop in memory, accumulate, one DML statement (or a small fixed number) at the end — regardless of whether the transaction ends up needing an async boundary or not.

**Step 7: Test at the batch ceiling, not at one record.** Your unit tests should insert or update 200 records (the trigger batch maximum) and assert the transaction stays under the relevant limits, not just that it produces the correct result. A test with one record proves nothing about survivability.

---

## Produce the artifact

The concrete deliverable for this lesson: a transaction budget worksheet for one busy object in a real (or realistic) org. Copy and fill in.

```
## Transaction Budget Worksheet — <ObjectName> save

### Execution context
- Trigger event(s) covered:      <e.g. after insert, after update>
- Execution context:              <Synchronous / Async — which flavor / Scheduled (sync limits!)>
- Ceiling for this context:       SOQL: <100 or 200>  DML statements: 150  CPU: <10,000 or 60,000> ms

### Everything that fires on this save

| Automation                          | Type          | Est. SOQL | Est. DML | Notes |
|--------------------------------------|---------------|-----------|----------|-------|
| <e.g. AccountTrigger>                | Apex trigger  | 1         | 1        | bulkified, own code |
| <e.g. "Sync Contacts" Flow>          | Record-triggered Flow | 2 | 1       | |
| <e.g. Opportunity roll-up summary>   | Roll-up field | (platform-managed) | — | not directly countable, budget margin for it |
| <e.g. sharing rule recalculation>    | Sharing       | (platform-managed) | — | budget margin for it |
| <new automation being added>         |               |           |          | |

### Running total vs. ceiling
- Total estimated SOQL:           <sum> / <ceiling>
- Total estimated DML statements: <sum> / 150
- Margin remaining:                <ceiling minus sum> — if negative, stop and mitigate before shipping

### Mitigation (if over budget)
<e.g. "Moved the new bulk-recalculation logic to a Queueable, giving it a fresh
200-query / 60,000ms budget instead of sharing the synchronous save transaction.">

### Bulkification check
<Confirm: no SOQL or DML inside a loop anywhere in the new code. State the query-once-map,
loop-in-memory, one-DML-at-end pattern was followed.>
```

---

## Pitfalls

**Pitfall 1: Writing against a five-record sandbox test and assuming it proves scale**

The tell: a trigger passes all its unit tests, ships, and then a data load or an integration hits it with 150 records at once, and it throws `Too many SOQL queries: 101`.

Fix: write and run tests against 200 records — the actual trigger batch maximum — before shipping, every time. If the test suite doesn't include at least one bulk test at that size for every trigger, the coverage percentage is measuring the wrong thing.

**Pitfall 2: Treating "we're under the limit today" as permanent**

The tell: a trigger that queries once and updates once per save looks perfectly bulkified in isolation, but six months later three more Flows and two more triggers were added to the same object by other teams, and the combined transaction now regularly fails.

Fix: governor-limit budgeting isn't a one-time check at ship time — it's a property of the object that degrades as automation accumulates. Revisit the transaction budget worksheet whenever new automation is added to a busy object, not just when writing new automation yourself.

**Pitfall 3: Assuming Scheduled Apex gets the async limits because it "runs in the background"**

The tell: a nightly scheduled job that processes a modest batch of records mysteriously throws a CPU-time limit exception, even though the same logic comfortably fits inside 60,000 ms when tested as a Queueable.

Fix: remember that Scheduled Apex is governed under synchronous limits (10,000 ms CPU, 100 SOQL) despite running asynchronously in every other sense. If a scheduled job needs the larger budget, have it enqueue a Queueable (or kick off a Batch job) rather than doing the heavy work directly inside the scheduled execute method.

**Pitfall 4: Querying or writing inside a loop "just this once, it's a small list"**

The tell: code that does `for (Account a : someList) { List<Contact> cons = [SELECT Id FROM Contact WHERE AccountId = :a.Id]; ... }` — reasoned as safe because `someList` is usually small in testing.

Fix: there's no such thing as a safe SOQL-in-a-loop, because you don't control what triggers your code with how many records. Query once outside the loop using an `IN` clause or a relationship subquery, build a map, and read from the map inside the loop — every time, regardless of how small the list looks today.

**Pitfall 5: Chaining Queueable jobs without noticing the async-context enqueue drop**

The tell: code that calls `System.enqueueJob` from inside a Queueable's `execute` method, intending to process the next chunk of work, throws a limit exception on the second chain attempt.

Fix: remember the enqueue ceiling collapses from 50 (synchronous context) to exactly 1 (already inside an async context). A Queueable can chain to exactly one more Queueable per execution — design the chaining logic around that single-hop constraint rather than assuming the generous synchronous number still applies.

**Pitfall 6: Forgetting that other automation on the same object shares your budget**

The tell: a well-bulkified trigger, tested in isolation and passing every test, throws a limit exception in production — but the stack trace shows the exception was thrown inside a *different* team's Flow, not your code.

Fix: before shipping new automation to a busy object, enumerate everything else that already fires on it (Step 2 of the workflow above) and account for its consumption, not just your own. The transaction budget is shared property, and the last automation to run before the ceiling is crossed isn't necessarily the one that used the most resources.

---

## Terms used

- **Governor limit** — a fixed, non-adjustable per-transaction ceiling on a specific resource (query count, DML count, CPU time, heap, etc.), enforced by the shared multi-tenant runtime; exceeding any one throws an unrecoverable exception and rolls back the whole transaction.

- **Transaction** — the full unit of work triggered by one starting event (a save, an API call, a batch chunk, a scheduled job firing) plus everything that fires as a consequence of it; governor limits apply to the transaction as a whole, not to any one piece of code inside it.

- **Bulkification** — the coding discipline of never issuing SOQL or DML inside a loop: query once into a map, operate in memory, and issue DML once (or a small fixed number of times) at the end, so resource consumption doesn't scale with record count.

- **Synchronous limits** — the tighter governor ceilings (100 SOQL, 10,000 ms CPU, 6 MB heap) applied to transactions running inline with the triggering event, including — notably — Scheduled Apex despite it running on a cron.

- **Asynchronous limits** — the looser governor ceilings (200 SOQL, 60,000 ms CPU, 12 MB heap) applied to transactions running in a genuinely deferred execution context: `@future`, Queueable, and Batch Apex.

- **`@future` method** — a simple fire-and-forget async execution context taking only primitive-typed parameters, capped at 50 invocations per transaction, with no chaining and no monitoring once fired.

- **Queueable Apex** — an async execution context that accepts real object state and can chain to one additional Queueable job from within an already-async context (versus 50 from a synchronous context), used for general-purpose deferred work.

- **Batch Apex** — an async execution context (start/execute/finish) built for processing record sets too large for a single transaction; the platform automatically splits the set into chunks, each governed as its own transaction.

- **Scheduled Apex** — Apex run on a cron-like schedule via the Schedulable interface; despite running asynchronously in every practical sense, it is governed under synchronous limits, not the looser async ceilings.

- **`LimitException`** — the exception thrown when a transaction crosses any single governor ceiling; in practice not recoverable, and it rolls back everything the transaction had done up to that point.

---

## Going deeper

**Read:**

- The Apex Developer Guide's governor limits reference page is the canonical, versioned source for the exact numbers in this lesson — bookmark it and re-check it against whatever API version you're actually building on, since limits have occasionally shifted between releases.
- Read the Apex Developer Guide's sections on Batch Apex and Queueable Apex directly before designing anything against specific scope-size or chain-depth numbers; this lesson deliberately did not assert figures for default/max batch scope size, `Database.Stateful` semantics, or maximum concurrently active batch jobs, because they weren't verified in this pass.

**Practice:**

- Take one object in an org you have access to (or a plausible hypothetical one) and do the full transaction budget worksheet from the "Produce the artifact" section: enumerate every trigger, Flow, and platform-managed automation firing on a save, estimate its SOQL and DML, and sum against the ceiling. If you can't get real numbers, estimate — the exercise is the discipline of accounting for automation you didn't write, not precision.
- Take a piece of unbulkified code (write one deliberately, or find one in a codebase) that queries or writes inside a loop. Rewrite it using the query-once-map, loop-in-memory, one-DML-at-end pattern, and confirm in a test with 200 records that the query and DML counts stay flat regardless of batch size.

**Bridge to rung 6 — SOQL, SOSL, and Selectivity at Volume:**

This lesson kept you under the *query count* ceiling — 100 or 200 queries per transaction, full stop. It says nothing about whether any individual one of those queries actually runs fast. A trigger can be flawlessly bulkified, issuing exactly one SOQL query no matter the batch size, and still time out in production on a busy object with millions of rows if that one query can't use an index. Rung 6 picks up exactly where this one stops: what makes a query selective enough for Salesforce's optimizer to use an index instead of falling back to a full table scan, and how to find out — before an incident, not during one — whether your worst queries are about to become the next problem this lesson didn't cover.
