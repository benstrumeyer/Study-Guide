# Salesforce Platform Development: Debugging at Staff Level

> Diagnosing failures inside a runtime you don't control — where the record count that breaks it is always bigger than your sandbox, why the platform's own error messages point at the wrong culprit, and when to stop debugging and go redesign the schema instead.

Grounding in [the route up](./concepts.md): the shared multi-tenant runtime and per-component API versioning (rung 1), relationship-driven schema (rung 2), the Flow/Apex boundary sharing one transaction budget (rung 3), the trigger-handler pattern and bulk execution context (rung 4), governor limits (rung 5), SOQL selectivity (rung 6), the security model and the API 67.0 user-mode shift (rung 7), LWC and inherited legacy UI (rung 8), and source-tracked deployment (rung 9).

Debugging here has one property that makes it unlike debugging a normal service: **the platform runs your code inside other people's automation, on a data volume your sandbox has never seen, under a resource budget you cannot raise.** A bug that is invisible in a fifteen-record sandbox test is not "probably fine" — it is untested. Most of what makes Salesforce debugging hard is not the Apex itself; it's that the failure surface includes declarative automation you didn't write, a security mode that changed based on which API version a class happens to declare, and an optimizer decision (index vs. table scan) that flips only once the object crosses a row-count threshold nobody set up in a dev org.

---

## How this layer fails

A working taxonomy, because naming the failure narrows the hunt immediately:

- **The bulk-only failure.** Code that works perfectly for one record throws `Too many SOQL queries: 101` or a similar governor exception the moment it runs against 200. The bug was there from the first line — a query or DML statement inside a loop — but nothing in a manual UI test could ever have found it, because a UI save never sends more than one record.
- **The invisible-cascade failure.** A single record save quietly fires a trigger, two record-triggered Flows, a roll-up summary recalculation, and a validation rule, all in the same transaction, all sharing the same 100-query budget. The exception blames whichever consumer happened to cross the line last — usually not the actual offender — because the budget is transaction-scoped, not component-scoped.
- **The version-pin surprise.** A class that has run unchanged for years starts behaving differently after someone bumps its API version during a routine deploy. At API 67.0 this is not hypothetical: a class with no sharing keyword now defaults to `with sharing`, and `Database` operations without an explicit mode now enforce the running user's field-level security. The code didn't change. The meaning of the same code changed.
- **The silent-strip failure.** A query returns fewer fields, or fewer rows, than expected — not an exception, just quietly incomplete data — because the running user lacks field-level security or record access and user-mode enforcement stripped or filtered rather than throwing. This is the hardest class to notice because nothing *fails*; a report just looks wrong.
- **The production-only table scan.** A query that returns instantly in every sandbox times out in production, because the filter is non-selective and the object only has enough rows in production to force a full table scan. Sandbox data is always too small to expose this.
- **The order-of-execution race.** Two automations on the same object — a trigger and a Flow, or two Flows — depend on each other's side effects but fire in an order nobody guaranteed. It works after a metadata deploy that happened to preserve ordering, and breaks after the next one that didn't.
- **The async-context surprise.** Code tested synchronously works; the same logic wrapped in `@future`, Queueable, or Batch behaves differently, because async contexts get their own (higher, but different) limits, run under a different user context in some cases, and cannot always see uncommitted state from the calling transaction.
- **The coverage-without-assertion pass.** A deploy succeeds because the org is at 75% coverage, but the tests that provide that coverage never assert on outcomes — they just execute the code path without checking it did the right thing. The gate passed; nothing was actually verified.
- **The declarative-automation blind spot.** A developer debugging Apex never thinks to check whether a Flow, a Workflow Rule still limping along from before its 2025 end-of-support, or a validation rule is the actual source of the wrong value, because none of those show up when you're staring at a class.

```mermaid
flowchart TD
    SYM["Symptom reported"] --> Q1{"Exception with a<br/>governor limit message?"}
    Q1 -->|Yes| GOV["Bulk/budget class<br/>go to Localizing: bisect by record count"]
    Q1 -->|No| Q2{"Data present but wrong<br/>or incomplete, no exception?"}

    Q2 -->|Yes| Q3{"Recently changed API version,<br/>or run by a different user/profile?"}
    Q3 -->|Yes| STRIP["Silent-strip class<br/>check WITH USER_MODE / sharing keyword"]
    Q3 -->|No| CASCADE["Invisible-cascade class<br/>enumerate everything that fires on this object"]

    Q2 -->|No, it's a timeout or slow query| SCAN["Production-only table scan<br/>run Query Plan tool"]

    Q1 -->|"Different error each run,<br/>same input"| RACE["Order-of-execution race<br/>or async-context surprise"]

    style GOV fill:#f9d5d3,stroke:#b23,color:#000
    style STRIP fill:#f9d5d3,stroke:#b23,color:#000
    style SCAN fill:#f9d5d3,stroke:#b23,color:#000
    style RACE fill:#f9d5d3,stroke:#b23,color:#000
```

---

## The triage sequence — the first fifteen minutes

Order matters: each step either localizes the fault or eliminates a whole category, cheapest and most decisive first.

1. **Read the exact error, then distrust its attribution.** A governor limit exception names the resource that was exhausted (SOQL queries, CPU time, heap) but almost never names the actual offender, because the budget is shared across every trigger, Flow, and roll-up in the transaction. Note the resource and the count, then move on — don't start editing the class the stack trace happens to point at.

2. **Ask what actually fired.** Before touching code, list everything that runs on this object for this operation: the trigger, every active record-triggered Flow, any surviving Workflow Rule, validation rules, roll-up summary recalculation, and assignment/escalation rules. Salesforce debug logs show this if you turn on the right log categories; the Setup Audit Trail shows what changed recently. Most "Apex bugs" are actually a Flow someone added last sprint.

3. **Reproduce at the real batch size, not one record.** If the report came from a data load, an API integration, or any bulk path, test with 200 records, not one. A huge fraction of governor-limit and DML-row bugs simply do not exist at n=1 — the bug is genuinely absent in a single-record test, not merely hidden.

4. **Check who is running it and what API version the failing class declares.** Because behavior is version-pinned per component, and because API 67.0 made Apex enforce the running user's object/field/record access by default, the same code can behave differently for a system administrator profile versus a standard user, and differently before and after a version bump with no other code change. Reproduce as the *reporting* user, not as yourself with admin rights.

5. **Separate "wrong data" from "an exception was thrown."** An exception localizes fast — you have a stack trace and a line number. Wrong-but-silent data (missing fields, missing rows, a stale value) is the harder case and usually means the security layer stripped something or a cache (Lightning Data Service, `@wire`) is serving an old value. Don't debug these the same way.

6. **Only then open the actual code.** By this point you know whether you're chasing a shared-budget exhaustion, a security-mode change, a selectivity problem, or a plain logic bug — and which specific automation or class to open. Opening the code first, before this sequence, is how people spend an afternoon fixing the wrong trigger.

---

## Localizing the fault — cutting the search space

- **Bisect by record count.** Run the operation at 1 record, then 200. If it only fails at 200, the bug is a non-bulkified SOQL/DML call inside a loop — rung 4/5 territory — and you don't need to read further than "is there a query or DML statement between the `for` and its closing brace."
- **Bisect by disabling automations one at a time.** Most well-built orgs have a bypass mechanism (a custom setting, permission set, or hierarchy custom setting checked at the top of triggers and Flow entry conditions) for exactly this reason. Toggle each automation off in isolation against a sandbox copy until the symptom disappears — the last one you disabled is your culprit, and you've ruled out everything else without reading their logic.
- **Bisect by running user.** Reproduce as the profile that reported the bug, then as a system administrator. If it only breaks under the restricted profile, you're in the security layer (object/field permission, sharing, or the v67 user-mode default) — not in the business logic, which is identical for both users.
- **Bisect sync versus async.** If a `@future`, Queueable, or Batch wrapper behaves differently from the same logic called synchronously, the fault is in what changes across that boundary: a different limit ceiling, loss of visibility into uncommitted data from the calling transaction, or (for Batch) a different execution user or `Database.Stateful` scoping. Isolate the wrapped logic and call it directly to confirm the core logic is sound before suspecting the async plumbing.
- **Bisect selectivity with the Query Plan tool, not guesswork.** For a slow or timing-out query, run it through the Developer Console's Query Plan against a full-size (or production) org and read whether it chose an index or a table scan, and at what estimated cardinality. Don't tune a WHERE clause by trial and error against a sandbox that will never show you the scan.
- **Bisect an order-of-execution race by pinning order.** If two automations on the same object seem to race, temporarily force strict ordering — run one synchronously, defer the other, or merge both into one handler for the test — and see if the symptom becomes deterministic. If it does, you've confirmed an ordering dependency that the platform never promised you, and the fix is to remove the dependency, not to hope the deploy order stays lucky.

---

## The hard bugs

The ones that eat real time, and the move that actually corners each one.

- **The recursive-trigger cascade that only appears in bulk data loads.** A trigger updates a related record; that update fires another trigger (or a Flow) on the related object, which updates back, and at low volume the loop terminates inside the limit budget, but a 200-record load with cross-references multiplies the query count past the ceiling. It reads as correct because a manual test with two records never hits the wall. Corner it by logging (or asserting in a test) the query/DML count consumed per record processed at increasing batch sizes — if it's not roughly flat, something is scaling with N instead of being bulkified, and that's your leak.
- **The class that silently returns fewer rows after an API-version bump, for one profile only.** Nothing throws. A report or a component just shows less data than before, and it reproduces for some users and not others. This is the v67 user-mode default doing exactly what it's supposed to for a profile that genuinely lacks field or object access — except nobody expected a *version bump* to be the trigger. Corner it by diffing the class's declared API version against its last-known-good version, and testing the exact same query with `WITH USER_MODE` against the affected profile explicitly, rather than as an admin.
- **The full table scan that only exists in production.** The query is filtered, looks selective, passes every sandbox test instantly, and times out in production once the object crosses roughly a million rows. The filter field isn't indexed, or the operator (`!=`, a leading wildcard, a non-deterministic formula) defeated the index that does exist. Corner it with the Query Plan tool against a production-scale org — never by staring at the SOQL — and treat the fix as a schema/indexing decision, not a query-tuning one.
- **Mixed-context DML in the same transaction.** An operation touches a setup object (e.g., a User or permission-related record) and a non-setup object in the same transaction and throws a mixed-DML error, but only on the specific save path that happens to combine both — most paths through the org never touch a setup object at all, so this is invisible until the one workflow that does. Corner it by tracing which object types are written in the failing transaction and separating the setup-object DML into its own asynchronous context (a `@future` call, for instance), which runs outside the calling transaction's mixed-context restriction.
- **The Flow-and-trigger order dependency nobody documented.** A Flow assumes a trigger has already run and set a field; the trigger assumes the Flow already ran. It's worked for months because deployment happened to preserve execution order, and it breaks the day someone reorders record-triggered Flows in Setup or adds a new one that now runs first. Corner it by pinning order explicitly in a test (force each sequence) rather than trusting whatever order the UI shows today — and treat "this depends on Flow-before-trigger" as a design defect to remove, not a fact to defend.

---

## False trails

Symptoms that reliably send people at the wrong cause.

- **"The stack trace names this class, so this class is the bug."** Governor exceptions report which operation crossed the ceiling, not which consumer caused it. In a transaction with a trigger, three Flows, and a roll-up, the exhaustion is almost always cumulative, and the named class may simply be the unlucky one that made the final call.
- **"It passed in sandbox, so it's fine."** Sandboxes routinely have a tiny fraction of production's row count, and several of the worst bug classes here — table scans, bulk-only governor exceptions, mixed-DML in rare paths — are structurally invisible below a certain scale or combination. Passing sandbox tests is necessary, not sufficient.
- **"Coverage is above 75%, so it's tested."** Coverage counts lines executed, not outcomes verified. A test that calls a method with no assertions inflates coverage and catches nothing. If a "well-tested" area keeps producing surprises, check whether the tests that cover it actually assert anything.
- **"I'm an admin and it worked for me, so the permissions are fine."** Testing as a system administrator profile bypasses the entire object, field, and sharing layer that a standard user is subject to, and bypasses the v67 user-mode enforcement path almost by definition. A bug reported by a standard user has to be reproduced as that user, not confirmed away as an admin.
- **"The field is null, so the data is missing."** Under user-mode enforcement, a field the running user cannot see can come back null or simply absent rather than throwing — indistinguishable from the data genuinely being empty unless you check field-level security for that profile directly.
- **"It's intermittent, so it's probably a platform glitch."** Intermittent Salesforce failures are usually one of: an order-of-execution race between automations, an async job racing the calling transaction's commit, or a governor budget that's sometimes shared with a concurrent process and sometimes not. "Intermittent" here almost always means a real, findable dependency you haven't pinned yet — not noise to wait out.
- **"The deploy failed at 74% coverage, so I just need one more assertion-free test."** Chasing the coverage number instead of writing a real bulk test for the failing trigger gets you past the gate and directly into the next bulk-only production incident. The gate is a proxy for "someone tested this at scale," not the goal itself.

---

## When to stop debugging

Most bugs here resolve with the sequence above. Two situations call for stopping and re-scoping instead of continuing to dig:

**Stop when the fix is a schema or architecture decision, not a code fix.** A confirmed full table scan on a multi-million-row object, a relationship modeled as lookup where cascading business rules actually require master-detail, or a workload that structurally needs more compute or lower latency than a per-transaction governor budget can ever provide — none of these are solved by a cleverer query or a smarter trigger. Continuing to "debug" a selectivity problem by rewriting the WHERE clause five more ways burns time a rung-2 schema change or a rung-10 off-platform decision would have settled outright. Recognize the pattern — the same symptom keeps returning after each fix — as the signal to escalate to a design conversation, not another patch.

**Stop chasing headroom you haven't actually hit.** Governor limits are hard ceilings, but they are *design inputs*, not a scoreboard to optimize against for its own sake. If a transaction comfortably uses 40 of its 100 synchronous SOQL queries at realistic peak volume, further squeezing query counts "to be safe" trades engineering time for margin nobody asked for. Spend that effort on the thing that's actually broken, and revisit headroom only when volume projections say you'll need it.

**Escalate rather than keep debugging when the limit itself is the obstacle.** Per-transaction governor limits are not adjustable by support — no amount of debugging produces a case where they'll be raised. If the honest conclusion is "this design needs more than one transaction's budget can ever give it," the next step is restructuring into Batch/async chunks or moving the workload off-platform (rung 10), not further investigation of the current transaction.

---

## See also

- [Concepts — the route up](./concepts.md) — the ten-rung ladder whose failures this playbook diagnoses.
- [Rubric](./rubric.md) — self-assess where you sit on each rung.
- [L04 — Apex, Triggers, and the Trigger-Handler Pattern](./lessons/L04-apex-triggers-and-the-handler-pattern.md) — the bulk execution context behind the bulk-only failure class.
- [L05 — Governor Limits as the Defining Constraint](./lessons/L05-governor-limits-by-design.md) — the shared per-transaction budget behind the invisible-cascade and mixed-context bugs.
- [L06 — SOQL, SOSL, and Query Selectivity at Volume](./lessons/L06-soql-sosl-and-selectivity.md) — the Query Plan tool and the index thresholds behind the production-only table scan.
- [L07 — The Security Model and the v67 User-Mode Shift](./lessons/L07-security-model-and-user-mode.md) — the enforcement change behind the silent-strip and version-pin-surprise classes.
- [L09 — Release Engineering, Packaging, and Data Migration](./lessons/L09-deployment-packaging-and-data-migration.md) — the coverage gate this playbook warns not to treat as sufficient testing.
