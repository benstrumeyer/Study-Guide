# Lesson 3 — Declarative-First and the Real Clicks-vs-Code Boundary

> **Every line of Apex you write is a line an admin can no longer touch, a line that needs a test, and a line that spends from the same shared CPU budget as everything else in the org** — so the decision to write it is not "can I," it's "have I earned it."

**Tier:** Novice  ·  **Lesson handle:** For a set of real automation requirements, a written decision table that routes each one to Flow or Apex with a justified reason, plus a diagram of the shared transaction budget those decisions all draw from.

---

## Intuition

Picture a building with two ways to change how a room works. The first way: walk up to a wall panel, flip labeled switches, and the change takes effect immediately. Anyone trained on the panel can do it, the change is visible to everyone who looks at the panel, and if you flip the wrong switch you flip it back. The second way: call an electrician, who opens the wall, rewires something, closes it back up, and hands you documentation of what changed. The rewiring can do things the panel can't — route power in ways the panel was never designed for — but now only an electrician can touch that wall again, and if the electrician makes a mistake, nobody finds out until something downstream stops working.

Salesforce automation is built the same way. The wall panel is declarative configuration — Flow Builder, validation rules, approval processes — a set of switches that live admins and non-developers can see, understand, and safely operate inside the guardrails Salesforce built for them. The rewired wall is Apex — code that can do things the panel fundamentally cannot, but that only someone who reads code can touch, that has no undo button beyond redeploying a fixed version, and that draws on the same shared electrical capacity as the rest of the building (more on that shared capacity below — it's the same governor-limit budget from Lesson 5, and it doesn't care whether the draw came from a switch or a rewire).

The temptation, especially for someone who already knows how to code, is to reach for the electrician's tools by default — because code feels more controllable, more precise, more like "real engineering." On this platform that instinct is backwards. The platform was built declarative-first: most of what a business automation actually needs — update a field when a record changes, route a request for approval, send a notification, branch on a status — was designed to be expressible as switches on a panel, on purpose, so that the people who understand the business process can also be the people who maintain it. Code is not the senior move here. Code is the expensive move, and the platform expects you to justify reaching for it.

---

## What's actually happening

### Why "declarative first" isn't a slogan, it's a cost structure

On most platforms, "should this be code or config" is a taste question. On this platform it's an operational cost question with real, measurable dimensions:

**Who can maintain it.** A Flow lives in a visual builder that an admin — someone without a software engineering background, who owns the business process day to day — can open, read, and modify. An Apex class lives in source code that requires someone who can read and write a programming language, understands the org's deployment pipeline, and (per Lesson 9) has to get it through a release process. Every automation you write in Apex instead of Flow moves ownership of that piece of the business process out of the hands of the people who understand the business process and into the hands of whoever wrote the code — who may not still work there in a year.

**What it costs to change safely.** A validation rule or a Flow element can be edited and activated in minutes, tested by clicking through the UI, and rolled back by deactivating it. An Apex class requires updating a test class alongside it (Lesson 9 covers the 75% code-coverage requirement to deploy to production, and every trigger needs at least one line of coverage), running that test suite, and deploying through whatever pipeline the org uses. This isn't bureaucracy for its own sake — it's the honest cost of the fact that code can do more, and "can do more" needs more verification before it's trusted in production.

**What it draws from.** This is the part that surprises people coming from a language and framework where "compute" feels close to unlimited. Every Flow interview and every Apex trigger that fires on the same record save spends from the *same* per-transaction governor-limit budget — the same pool of SOQL queries, DML statements, and CPU milliseconds covered in Lesson 5. A screen Flow calling out to code, a record-triggered Flow doing a lookup, and a trigger doing its own query are not three separate budgets. They're three withdrawals from one account. A business process that "seems simple" in isolation can blow the transaction's limits when five different automations all fire off the same save and none of them knows about the other four. Declarative-first doesn't make this problem go away — but it does mean the platform's own tooling (the Flow Builder's visual debugger, the "view dependencies" panel) gives you more visibility into what's about to fire than a codebase full of triggers scattered across dozens of Apex classes ever will.

None of this means code is bad. It means code is the tool you reach for once you've confirmed the panel genuinely can't do the job — not the tool you reach for because it's familiar.

### The landscape you're actually working in today

This part matters because the "right" declarative tool has changed, and guidance written even a couple of years ago may point you at something that's no longer where new work should go.

Salesforce has shipped three generations of point-and-click automation over the platform's history: **Workflow Rules** (the oldest, simplest — field updates, email alerts, and outbound messages triggered by simple criteria), **Process Builder** (a more capable successor that could branch, call subprocesses, and invoke Apex), and **Flow Builder** (the current and only actively developed generation, capable of everything the first two could do plus screens, loops, subflows, scheduled execution, and direct Apex integration).

As of December 31, 2025, **Workflow Rules and Process Builder reached end of support.** That is a specific, meaningful status, distinct from "removed" or "deleted": automations built in either tool that are already active in an org **continue to execute** exactly as before. Nothing breaks on that date. What changes is that Salesforce will no longer ship bug fixes for either tool. If you find a defect in how a legacy Workflow Rule behaves, there is no patch coming — your options are to work around it or migrate that automation to Flow. Salesforce provides a **"Migrate to Flow" tool in Setup** specifically for this transition, which walks an admin through converting an existing Workflow Rule or Process Builder process into an equivalent Flow.

The practical consequence for anyone doing new work: **Flow Builder is the only supported declarative automation tool for new automation.** If you're starting a new requirement today, you do not choose between Workflow Rules, Process Builder, and Flow — you choose Flow, or you choose Apex. The other two options exist only as legacy you might inherit and eventually need to retire.

### The three Flow types you'll actually build

"Flow" is a container for several different execution shapes, and picking the right one is itself part of the clicks-vs-code judgment, because each shape has a different trigger, a different audience, and a different relationship to the transaction.

**Record-triggered Flow.** Fires automatically when a record is created, updated, or deleted — the direct declarative equivalent of an Apex trigger. This is the workhorse: field updates, related-record creation, validation-adjacent logic, and notifications that need to happen the moment a record changes. Because it fires on the save transaction, it shares that transaction's budget with every trigger and every other record-triggered Flow on the same object — this is the fan-out the sequence diagram below makes concrete.

**Screen Flow.** A guided, multi-step interface a user actively runs — clicking a button, launching it from a Lightning page, or being routed into it from a list view action. This is the tool for anything that needs a human making decisions step by step: an intake wizard, a guided data-correction process, a multi-object creation flow where a user needs to review before committing. Screen Flows are declarative UI, and they cover a meaningful slice of what teams reach for a custom Lightning Web Component to build (Lesson 8 draws that line).

**Scheduled Flow.** Runs on a time-based schedule rather than in response to a record event or a user — the declarative equivalent of scheduled Apex. Useful for batch-style housekeeping: nightly cleanup of stale records, periodic recalculation, scheduled reminder notifications. Because it isn't tied to a single record's save transaction, it gets its own transaction context when it runs — but it's still bound by the platform's asynchronous governor limits (Lesson 5), and a Scheduled Flow that tries to process too many records in one run will hit the same kind of wall a poorly bulkified batch job would.

There are other Flow variants (autolaunched Flows invoked from Apex or other Flows, for instance), but these three cover the overwhelming majority of what a novice will be deciding between.

### How the three generations relate to each other over time

It helps to see the succession as a timeline of support status, not just a list of names:

```mermaid
stateDiagram-v2
    [*] --> WorkflowRules
    WorkflowRules --> ProcessBuilder: Salesforce ships a more capable successor
    ProcessBuilder --> FlowBuilder: Salesforce ships Flow as the long-term replacement

    state WorkflowRules {
        [*] --> WR_Active: Available for new automation
        WR_Active --> WR_EOS: End of support, Dec 31 2025
        WR_EOS --> WR_Executing: Still executes, no bug fixes
    }

    state ProcessBuilder {
        [*] --> PB_Active: Available for new automation
        PB_Active --> PB_EOS: End of support, Dec 31 2025
        PB_EOS --> PB_Executing: Still executes, no bug fixes
    }

    state FlowBuilder {
        [*] --> Flow_Active: Only supported tool for new automation
    }

    WR_Executing --> [*]: Migrate to Flow tool
    PB_Executing --> [*]: Migrate to Flow tool
```

Both legacy tools sit in the same place today: still running whatever was built in them, receiving no further fixes, and only leaving that state through an explicit migration to Flow. New work never enters the legacy branches at all.

### The decision boundary: ownership and failure mode, not complexity

The instinct many developers reach for is "if the logic is simple, use Flow; if it's complicated, use Apex." That's a bad heuristic, because "complicated" is subjective and Flow Builder can express surprisingly intricate branching before it becomes unmanageable. The boundary that actually holds up is about **who should own this logic** and **what happens when it fails** — not how many steps it takes.

**Reach for declarative (Flow) when:**

- The logic belongs to the business process, not to the technical architecture — record updates, field-driven branching, approval routing, and notifications that a business analyst or admin should be able to read and adjust without engineering involvement.
- The people who will maintain this change over time are the org's admins, not its developers. If ownership of the requirement will realistically sit with an admin team, build it where an admin can open it.
- The failure mode of a mistake is visible and correctable in the same tool. If a Flow's branching logic is wrong, an admin can open the Flow, see the faulty condition, and fix it in the builder — no deployment pipeline required.
- It's approvals, record updates driven by field values, cross-object field population, or notifications — the classic declarative territory that both Workflow Rules and Process Builder used to cover and that Flow now owns outright.

**Reach for code (Apex) when:**

- The logic requires **complex bulk processing** — operating correctly and efficiently across hundreds or thousands of records in a single transaction, with control over exactly how queries and DML are batched. Flow can process collections, but hand-tuned bulk logic with precise control over query shape and iteration is Apex's territory.
- It needs a **callout with retry logic** — an outbound HTTP call to an external system where you need fine-grained control over timeout handling, retry/backoff behavior, and error branching that goes beyond what a Flow's callout action exposes.
- You're building a **reusable service** that many different consumers — multiple Flows, multiple triggers, an LWC, an API endpoint — need to call with one shared, tested implementation. Duplicating logic across five Flows because there's no code to centralize it in is a maintenance trap; a well-named invocable Apex method that five Flows all call is not.
- The requirement genuinely needs **version control and tests** as a first-class property — logic complex enough, or risky enough, that you want a diffable history, code review, and an automated test asserting specific behavior before it ships. This isn't available to a Flow the same way; a Flow's version history exists, but it isn't the same discipline as a reviewed pull request against a test suite.

Notice what's *not* on the code side of this list: "it has more than three branches," "it's hard to read in the builder," or "I'm faster in code." Those are real practical pressures, but they're not the justification the platform is asking for. The justification is: does this logic need bulk control, external retry handling, reuse across many callers, or the discipline of tests and version history that only code gives you. If none of those apply, the fact that a Flow is *annoying* to build is not the same as it being the *wrong* tool.

Laid out as a decision tree, with the ending every path shares:

```mermaid
flowchart TD
    A["New automation requirement"] --> B{"Who owns this,<br/>and what's the failure mode?"}
    B --> C{"Needs complex bulk<br/>processing at volume?"}
    B --> D{"Needs a callout with<br/>custom retry/backoff?"}
    B --> E{"Needs to be called as one<br/>reusable service from<br/>many places?"}
    B --> F{"Genuinely needs<br/>version control and tests<br/>for its risk level?"}

    C -->|yes| Apex["Build in Apex"]
    D -->|yes| Apex
    E -->|yes| Apex
    F -->|yes| Apex

    C -->|no| G{"Fires on a record change,<br/>runs on a schedule,<br/>or runs interactively?"}
    D -->|no| G
    E -->|no| G
    F -->|no| G

    G -->|record change| FlowRT["Record-triggered Flow"]
    G -->|schedule| FlowSched["Scheduled Flow"]
    G -->|interactive user| FlowScreen["Screen Flow"]

    Apex --> Budget["Shared per-transaction<br/>governor-limit budget"]
    FlowRT --> Budget
    FlowSched --> Budget
    FlowScreen --> Budget
```

Whichever branch a requirement takes, it lands in the same place: one shared transaction budget that every automation on that object draws from, covered next.

### The shared budget: why this decision isn't private to your automation

Here's the part that makes this more than a style preference. Whatever you build — Flow or Apex — it does not execute in isolation. When a record is saved, every record-triggered Flow bound to that object, every Apex trigger on that object, and any Process Builder or Workflow Rule still limping along from before December 2025 all fire within **the same single transaction**. They share one governor-limit budget for that transaction: the same pool of SOQL queries, the same pool of DML statements, the same CPU-time ceiling (Lesson 5 has the exact numbers).

This has a concrete consequence for the clicks-vs-code decision: choosing Flow over Apex does not make a requirement "free" from a resource standpoint. A record-triggered Flow that queries related records inside a loop spends real SOQL queries from the transaction's budget just as surely as an un-bulkified Apex trigger would. The platform's tooling makes Flow's resource use more *visible* — you can see the elements in the builder and reason about what each one does — but visibility isn't the same as immunity. A save that fires three Flows and a trigger, each independently reasonable, can still exhaust the transaction's query or DML budget if nobody is thinking about the object's *total* automation load, not just their one piece of it.

Here is what that fan-out actually looks like for a single Opportunity save, with three independent automations all firing inside one transaction:

```mermaid
sequenceDiagram
    participant User
    participant Save as Opportunity save
    participant TxBudget as Transaction budget<br/>(SOQL, DML, CPU)
    participant FlowA as Record-triggered Flow A<br/>(update account tier)
    participant FlowB as Record-triggered Flow B<br/>(create follow-up task)
    participant Trig as Apex trigger<br/>(recalculate rollup)

    User->>Save: Update Opportunity, click Save
    Save->>TxBudget: Open one transaction
    Save->>FlowA: Fire on record change
    FlowA->>TxBudget: Spend 1 SOQL query, 1 DML statement
    Save->>FlowB: Fire on record change
    FlowB->>TxBudget: Spend 1 SOQL query, 1 DML statement
    Save->>Trig: Fire before/after triggers
    Trig->>TxBudget: Spend 2 SOQL queries, 1 DML statement
    TxBudget-->>Save: All spends counted against one shared limit
    Save-->>User: Save completes, or fails if the shared budget is exceeded
```

None of Flow A, Flow B, or the trigger can see what the others spent. Each one looks reasonable in isolation. The transaction either has room for all three, or it doesn't — and if it doesn't, the failure shows up as the whole save failing, not as a clean error pointing at whichever automation happened to be last in line.

This is also exactly why the "reusable service, testable in isolation" justification for Apex matters: a well-written Apex service can be written once, bulkified once, and called from multiple places without each caller re-deriving its own resource-hungry logic. A pattern where five different Flows each independently query the same related object because nobody centralized that lookup is a resource problem hiding behind five reasonable-looking pieces of declarative configuration.

---

## The workflow (copy this)

This is how you route a real automation requirement to Flow or Apex, and document why, so the decision survives contact with the next engineer who reads it.

**Step 1: State the requirement as a business sentence, not a technical one.**

Write down what needs to happen in plain language — "when an opportunity closes as won, create a follow-up task for the account owner" — before thinking about implementation at all. If you can't state it this way, you don't understand the requirement well enough to route it yet.

**Step 2: Ask who owns this process today, and who will own the fix when it's wrong in six months.**

If the honest answer is "the sales-ops admin," that's a strong pull toward declarative. If the honest answer is "whoever's on the platform engineering team," that's a signal code may be acceptable — but it's not yet a justification.

**Step 3: Check the requirement against the four code triggers.**

Does it need complex bulk processing across many records in one pass? Does it need a callout with custom retry/backoff logic? Will multiple different callers (Flows, triggers, UI, integrations) need to invoke the exact same logic? Does its risk profile genuinely call for tests and version-controlled review? If none of these are true, default to Flow.

**Step 4: If it's Flow, pick the type.**

Fires on a record change → record-triggered Flow. A human runs it interactively → screen Flow. Runs on a schedule independent of any single record → scheduled Flow.

**Step 5: If it's Apex, identify which of the four triggers justified it — explicitly, in writing.**

Don't just write "Apex" — write *why*. "Apex: needs a callout to the shipping carrier's API with custom retry on 5xx responses" is a decision another engineer can evaluate later. "Apex: seemed cleaner" is not.

**Step 6: Note what else already fires on this object.**

Before shipping, check whether other Flows or triggers already run on saves to this object. If they do, your new automation is not the only thing spending from that transaction's budget — factor that into the bulk-processing question in Step 3.

---

## Produce the artifact

The artifact is a decision table covering a realistic set of automation requirements, with a written justification column and a note on shared-transaction exposure. Fill in your own requirements using this template.

```
## Clicks-vs-Code Decision Table

| Requirement (plain language)                                              | Route      | Justification (which trigger, if code)                                  | Shares transaction with |
|-----------------------------------------------------------------------------|------------|---------------------------------------------------------------------------|--------------------------|
| <business requirement in one sentence>                                     | Flow/Apex  | <owner reasoning, or which of the 4 code triggers applies>               | <other automations on same object, if known> |
| <business requirement in one sentence>                                     | Flow/Apex  | <owner reasoning, or which of the 4 code triggers applies>               | <other automations on same object, if known> |
| <business requirement in one sentence>                                     | Flow/Apex  | <owner reasoning, or which of the 4 code triggers applies>               | <other automations on same object, if known> |
```

**Worked example:**

```
## Clicks-vs-Code Decision Table

| Requirement (plain language)                                                                                  | Route      | Justification                                                                                                                     | Shares transaction with |
|-------------------------------------------------------------------------------------------------------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| When an Opportunity closes as Won, create a follow-up Task for the account owner.                                | Flow       | Record-triggered Flow. Sales-ops admin owns this rule and needs to adjust the task's due-date offset without engineering.           | Existing "Update Account Tier" record-triggered Flow on Opportunity |
| When a support Case is escalated, call the on-call paging service and retry on failure before giving up.         | Apex       | Needs a callout with custom retry/backoff on failure — one of the four code triggers. No admin-editable equivalent for retry logic. | Case trigger that sets escalation timestamp |
| Nightly, find Leads untouched for 30+ days and route them back to the unassigned queue.                          | Flow (scheduled) | Scheduled Flow. Time-based, not tied to a single record save. Sales-ops owns the "30 days" threshold and adjusts it seasonally.  | None — runs in its own transaction context |
| Recalculate rolled-up shipment totals across a bulk data-load of ~50,000 order lines and reconcile discrepancies. | Apex       | Complex bulk processing at volume — needs hand-tuned query/DML batching a Flow's collection handling can't match at this scale.    | None currently, but future triggers on Order Line must account for this job's load |
```

---

## Pitfalls

**Pitfall 1: Defaulting to Apex because you already know how to code.**

The tell: a requirement that's a straightforward field update or notification gets written as an Apex trigger "because it was faster to write," and six months later an admin needs a business rule changed and has to file a ticket instead of clicking a checkbox.

Fix: Run the requirement through Step 3 of the workflow before opening a code editor. If none of the four code triggers apply, build it in Flow even if you personally find code faster to write. Speed for you today isn't the cost being measured — maintainability for the org over the requirement's lifetime is.

**Pitfall 2: Assuming Workflow Rules or Process Builder are still fine to build in because "they still work."**

The tell: an existing org has active Workflow Rules, and a new requirement gets bolted onto one of them because it's already there and "just needs one more condition."

Fix: End of support means no more bug fixes — not that new work belongs there. Any new automation, even a small addition to an existing legacy rule, should go into Flow. If you're touching a Workflow Rule or Process Builder process anyway, that's the moment to run it through the Migrate to Flow tool rather than extending the legacy tool further.

**Pitfall 3: Believing a Flow can't cause a governor-limit problem because "it's declarative."**

The tell: a record-triggered Flow with a query inside a loop element ships without review, on the assumption that Flow Builder's guardrails prevent resource problems automatically.

Fix: Flow Builder gives you tools to build efficiently — but it does not force you to. A query action placed inside a loop element executes once per loop iteration, spending from the transaction's SOQL budget exactly like an un-bulkified Apex query would. Treat "bulkify your logic" as a Flow discipline, not just an Apex one.

**Pitfall 4: Treating the Apex-justification triggers as permanent once claimed.**

The tell: a class was written in Apex two years ago because it needed a callout; the callout was later removed, but the class stayed in Apex out of inertia, even though what remains is now a simple field update an admin could own.

Fix: The four triggers justify code at the time you write it — they don't grandfather the whole class forever. When a requirement's shape changes, re-run it through Step 3. If none of the original justifications still apply, migrating the logic back to declarative is a legitimate simplification, not wasted effort.

**Pitfall 5: Building five separate Flows that each independently query the same related data.**

The tell: five different record-triggered Flows on the same object, each with its own "get related records" element pointed at the same relationship, none of them aware the other four exist.

Fix: This is where the "reusable service" justification for Apex earns its keep — a single invocable Apex method that all five Flows call centralizes the query once and gives you one place to bulkify it. Alternatively, consolidate the logic into fewer Flows if the branching allows it. Either way, before shipping a new automation, check what else already runs on saves to that object (Step 6) so you're not adding a sixth independent query to a transaction that's already crowded.

---

## Terms used

- **Autolaunched Flow** — a Flow invoked programmatically (from Apex, another Flow, or a Process) rather than by a screen or a schedule; not covered in depth here but the mechanism that lets Apex and Flow call into each other.

- **Declarative automation** — configuration built through point-and-click tools (Flow Builder, validation rules, approval processes) rather than written in a programming language; admin-maintainable by design.

- **End of support** — Salesforce's status for Workflow Rules and Process Builder as of December 31, 2025: existing automations keep executing, but no further bug fixes ship.

- **Migrate to Flow** — the Setup tool that converts an existing Workflow Rule or Process Builder process into an equivalent Flow.

- **Process Builder** — the second generation of declarative automation, more capable than Workflow Rules but now end of support; superseded by Flow.

- **Record-triggered Flow** — a Flow that fires automatically on record creation, update, or deletion, the declarative counterpart to an Apex trigger.

- **Scheduled Flow** — a Flow that runs on a time-based schedule rather than in response to a record event.

- **Screen Flow** — a Flow that presents a guided, multi-step interface a user actively runs.

- **Workflow Rule** — the original, simplest generation of declarative automation (field updates, email alerts, outbound messages); now end of support.

---

## Going deeper

**Read:** Open Setup and find the Flows list view in your own org (or a Developer Edition org if you don't have one). Look for the "Migrate to Flow" entry point and, if the org has any legacy Workflow Rules or Process Builder processes, walk through what the migration tool shows you without actually completing the migration — just to see how it maps legacy logic onto Flow elements.

**Practice:** Take three real automation requirements from a project you're familiar with — or invent three plausible ones for a common object like Opportunity or Case — and run them through the full workflow above, producing the decision table with real justifications, not placeholders.

**Bridge to L04 and L05:** This lesson established when code is justified. The next lesson, on Apex triggers and the trigger-handler pattern, assumes you've already decided code is the right tool and shows you how to structure that code so a single object doesn't end up with five uncoordinated triggers fighting for the same transaction budget. And the governor-limit numbers this lesson deliberately left unquoted for Flow — but stated precisely for Apex — are coming in full in Lesson 5.
