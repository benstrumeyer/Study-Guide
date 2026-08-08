# Salesforce Platform Development: Tools

> The instrument panel for building on Salesforce day to day — the CLI that moves metadata, the consoles that show you what the runtime actually did, and the query tools that tell you whether your SOQL will survive contact with a million-row org. The tutorials teach you to open each one; this teaches you which one answers *your specific question right now*, the one move that earns its keep, and the blind spot that will burn you if you trust it past where it can see.

Salesforce development is unusual because you are never fully in control of the runtime — you're a tenant inside someone else's server, and most of your tools exist to answer one recurring question: **what is actually happening inside the box I can't open?** Every tool below is a different window into that box. Learn which window shows which room.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `sf` CLI | "What's the state of my metadata, and how do I move it between orgs?" | Every deploy, retrieve, org auth, scratch-org spin-up, and local dev loop |
| Setup UI (Object Manager, Flow Builder, Permission Sets) | "What does this org's configuration look like right now, point and click?" | Exploring an unfamiliar org, quick declarative changes, verifying what actually deployed |
| Developer Console | "What did this specific Apex transaction do, line by line?" | Debug logs, the Query Plan tool, ad-hoc anonymous Apex, execution-time inspection |
| Debug logs / log levels | "What ran, in what order, and how much of my limit did it burn?" | Diagnosing governor-limit failures, silent trigger recursion, unexpected DML counts |
| Query Plan tool | "Will this SOQL hit an index, or scan the table?" | Before shipping any query against a large or growing object |
| VS Code + Salesforce Extension Pack | "Where does this symbol come from, and what breaks if I change it?" | Day-to-day Apex/LWC authoring, source-tracked orgs, inline deploy/retrieve |
| Apex test runner (`sf apex run test`) | "Does my code still work, and do I have the coverage to deploy?" | Every deploy gate; regression checking; the 75%-coverage requirement |
| Scratch orgs / sandboxes | "Can I break this safely, on data that isn't production?" | Feature development, destructive experiments, release-preview testing |
| Setup Audit Trail / Field History | "Who changed this, and when?" | Reconstructing a config drift; investigating "it worked yesterday" |
| API version pin (per component) | "What behavior does *this specific class or component* run under?" | Reasoning about the v67 user-mode shift; deciding whether to bump a component |

```mermaid
flowchart TD
    A["Something's wrong or unclear"] --> B{"Declarative or code?"}
    B -->|"Config / Flow / permissions"| C["Setup UI"]
    B -->|"Apex / trigger behavior"| D["Debug logs"]
    C --> E{"Need history?"}
    E -->|"Yes"| F["Setup Audit Trail"]
    E -->|"No"| G["Done — confirmed live config"]
    D --> H{"Governor-limit or logic bug?"}
    H -->|"Limit exceeded"| I["Read the limit-usage lines in the log"]
    H -->|"Wrong rows / slow query"| J["Query Plan tool"]
    I --> K["Fix in code, re-test with sf apex run test"]
    J --> K
    K --> L["sf project deploy — gated by coverage"]
```

## Core tools, deeply

### The `sf` CLI

**What it is.** The command-line interface for everything that touches metadata: authenticating to orgs, retrieving and deploying source, spinning up scratch orgs, running Apex tests, and executing anonymous Apex from a script. It replaced the older `sfdx` CLI (deprecated, in maintenance mode since mid-2023), and it ships weekly updates.

**How you actually use it.** As the backbone of the local dev loop, not a deploy-day-only tool. You authenticate once (`sf org login`), then the day-to-day rhythm is: edit source in your IDE → retrieve/deploy against a scratch org or sandbox → run the Apex test class that covers your change → repeat. The CLI is also how you read org state without opening a browser tab — org info, deployed component status, and (new as of the Summer '26 CLI) access tokens are deliberately *not* printed by default in `org display`/`org list` output; you have to ask for them explicitly. That's a security default, not a missing feature — treat a script that tries to scrape a token from the default output as broken by design, not by bug.

**Power move.** Drive your whole deploy pipeline — retrieve, deploy, run tests — from the CLI in CI, not by hand from a laptop. Source-tracked development means your repo is the source of truth and the CLI is the only thing that's allowed to push it, which is what makes a deploy reproducible instead of "whatever was clicked in Setup that day."

**Blind spot.** The CLI tells you whether a deploy *succeeded*, not whether the *thing you deployed does what you meant*. A deploy can pass cleanly — valid metadata, sufficient coverage — while quietly changing behavior for reasons unrelated to your diff, most notably an API-version bump silently flipping a class from system mode to user mode. The CLI has no concept of "did this deploy change what data the running user can see." That's a code-review and testing question, not a CLI question.

### The Setup UI (Object Manager, Flow Builder, Permission Sets)

**What it is.** The point-and-click admin console — the same surface an admin uses, and the ground truth for what an org's declarative configuration actually is right now.

**How you actually use it.** As the fastest way to confirm what's *really* configured, independent of what a metadata file on disk claims. Source files can drift from the org (someone clicked a change directly in production, a merge conflict silently dropped a field), so when behavior in an org doesn't match what you expect from the repo, the UI is where you go to see ground truth — open the object, the flow, the permission set, and read it as it exists in that org right now, not as your local checkout says it should be.

**Power move.** Use it to *explore* an unfamiliar org before you touch it. Walking Object Manager for the objects involved in a change — their fields, their relationships, the flows and validation rules already attached — before writing a line of Apex tells you what's already handling a case declaratively, so you don't duplicate logic in code that a Flow already owns.

**Blind spot.** The UI shows you the current state, not how it got there or what depends on it. It will happily let you delete a field with no warning about the seventeen Flows, Apex classes, and reports that reference it — dependency awareness in the UI is partial at best. Treat a change made through Setup as invisible to your source-tracked repo until you retrieve it; the UI and your git history are two different sources of truth that only agree when you deliberately sync them.

### Debug logs and log levels

**What it is.** The per-transaction trace of everything that ran — SOQL issued, DML performed, governor-limit usage at each checkpoint, exceptions thrown — captured at a log level you configure per user or per trace flag.

**How you actually use it.** As the only reliable way to answer "why did this transaction fail, and how close was it to a limit before it did?" Governor limits fail with a runtime exception that names the limit, but the debug log is where you see the *trajectory* — how many SOQL queries had already run, how many DML rows were already queued, whether a trigger fired recursively and multiplied a call count you thought was bounded. You read it top to bottom looking for the `LIMIT_USAGE` markers and the point right before the exception, because that's where the actual mistake is, not necessarily where the exception surfaces.

**Power move.** Set the log level narrowly (the specific user or the specific automated process) rather than broadly. A debug log at maximum verbosity across a busy org is enormous and gets truncated before you find the line you need; a scoped trace flag on the one user or one integration you're diagnosing gives you a log you can actually read start to finish.

**Blind spot.** Logs are per-transaction and reactive — they tell you what happened *after* you've reproduced the failure, and they say nothing about a class compiled at a different API version behaving differently than you expect. A log won't flag "this class defaults to `with sharing` now because it's pinned to API 67.0 and it wasn't before" — it will just show you fewer rows returned than you expected, and you have to already know to check the version pin to connect the two.

### The Query Plan tool

**What it is.** A Developer Console feature that shows whether a given SOQL query will use an index or fall back to a full table scan, based on the standard and custom index selectivity thresholds the platform enforces.

**How you actually use it.** Before you ship any query against an object that will grow past a trivial size, not after a customer reports a timeout. You paste the query, and it tells you the query plan the optimizer will actually pick — whether your filter is selective enough to use an index (roughly under 30% of the first million records for a standard index, tighter for custom indexes) or whether it's about to scan the whole table. A query that's instant in a sandbox with a thousand records and painfully slow in production with five million is almost always this exact problem, invisible until you deliberately check it.

**Power move.** Run it against a realistic data volume, not your dev sandbox's toy dataset. Selectivity thresholds are percentage-based, so a filter that looks selective against a thousand rows can be non-selective against five million — the tool only tells you the truth if you feed it a query plan built on data that resembles production.

**Blind spot.** It evaluates one query in isolation. It has no opinion on whether that query, called 200 times in a loop inside a trigger processing a bulk update, is about to blow the per-transaction SOQL-query limit regardless of how well-indexed it is. Selectivity and bulkification are two separate problems, and this tool only diagnoses the first one.

### VS Code with the Salesforce Extension Pack

**What it is.** The standard local IDE setup — syntax highlighting, Apex/LWC language support, inline deploy-on-save against a connected org, and integrated debug-log viewing.

**How you actually use it.** As the place where source-tracked development actually lives day to day: you edit, the extension deploys the changed component to your scratch org or sandbox, and you see errors inline before you've even run a test. It's also where you navigate — jump to a field's definition, see where a class is referenced — which matters enormously on a platform where the "source" of a behavior might be a Flow, a validation rule, or an Apex trigger, and you need to rule two of the three out fast.

**Power move.** Let it manage the API version per component through the project's source-format metadata rather than hand-editing version numbers. Since behavior changes (like the v67 user-mode default) are version-pinned per component, the IDE workflow of "author against a known, deliberate version" is what keeps you from accidentally shipping a security-behavior change disguised as an unrelated edit.

**Blind spot.** It knows your local source tree; it does not know what's live in the target org beyond what you've explicitly retrieved. Editing a file locally tells you nothing about whether someone else changed the same component directly in the org since your last retrieve — deploy conflicts on a shared sandbox are a source-of-truth problem the editor can't see coming.

### The Apex test runner

**What it is.** The `sf apex run test` command (and its Developer Console / IDE equivalents) that executes your test classes and reports pass/fail plus code coverage, the number that gates whether a deploy to production is even allowed.

**How you actually use it.** As a gate, not a chore. Production deploys require 75% aggregate Apex coverage and at least one covered line in every trigger, so the test runner is the tool that stands between "I think this works" and "this is allowed to ship." Beyond the gate, it's your fastest regression signal: run the specific test class touching your change before you run the whole suite, because the full org test run on anything nontrivial is slow enough that you don't want it in your inner loop.

**Power move.** Write tests that assert on governor-limit-relevant behavior — bulk inserts of 200 records, not one — because a test that only exercises a single record will pass cleanly on code that fails the instant it meets a real bulk operation. Coverage percentage says nothing about whether your test actually exercised the bulk path; only the assertions you write do that.

**Blind spot.** Coverage is a *quantity* metric, not a *quality* one. A test with no assertions that merely calls a method still counts toward the 75% — it proves the code executed without throwing, not that it did the right thing. High coverage and a broken feature coexist constantly; treat the number as a deploy gate, never as evidence of correctness.

### Scratch orgs and sandboxes

**What it is.** Disposable or long-lived non-production org instances — scratch orgs defined by a config file and spun up fresh from source, sandboxes copied (fully or partially) from production — where you develop and test without touching real data or real limits.

**How you actually use it.** As the place you deliberately try to break things. A scratch org built from your source-tracked metadata is cheap to discard and rebuild, which makes it the right place to test destructive changes, data-volume edge cases, or a feature end to end before it ever gets near a code review. Sandboxes matter separately because some behavior — governor limits at realistic scale, integration with other connected systems, release-preview behavior ahead of the next platform release — only shows up somewhere that isn't a throwaway scratch org.

**Power move.** Test against a **preview** sandbox instance in the run-up to a new release (Winter '27's preview window opens in late August 2026, per the standard cadence), specifically to catch a version-pinned behavior change — like a class quietly inheriting a new API version's defaults — before it surfaces in production on release weekend.

**Blind spot.** A scratch org's data is synthetic and its volume is small by default, so it will not reproduce a selectivity or governor-limit problem that only appears at real scale. "It works in my scratch org" is evidence about correctness, not about survivability under load — those are different questions, and only one of them is answerable in a small disposable environment.

### Setup Audit Trail and field history

**What it is.** The built-in log of configuration changes made in Setup — who changed what, and when — plus, separately, field-level history tracking for actual record data changes.

**How you actually use it.** As the tool for "this used to work, what changed?" When a Flow that's been stable for months suddenly behaves differently, or a permission set someone edited last week is now the reason a user can't see a record, the audit trail is where you go to find the *event*, not just the current state. It's the only tool in this list that answers a "when" question about configuration rather than a "what is it now" question.

**Power move.** Check it *before* you assume the bug is in your code. A surprising number of "the Apex is broken" investigations turn out to be "someone changed a validation rule or a permission set three days ago," and the audit trail finds that in thirty seconds where reading code finds it never.

**Blind spot.** It only covers what's tracked, and retention is limited — it does not go back indefinitely, and it doesn't capture every category of change with the same granularity. Treat it as a strong first check, not a guarantee; if the change is old enough or the record type isn't tracked, the trail has already gone cold.

## Choosing under pressure

The wrong first tool costs you the first twenty minutes of an incident. Match the tool to the symptom:

- **"A record is missing fields the user swears they should see."** Don't start with the Apex. Check whether the component is compiled at API 67.0 or later, then check whether it declares `with sharing`/`without sharing` explicitly — a version bump that silently defaulted the class into user-mode enforcement is now the single most common cause of "fewer rows than expected," and it will not throw an exception to tell you.
- **"A transaction just threw a governor-limit exception."** Debug log first, read top to bottom for the `LIMIT_USAGE` trail, and look specifically for a loop issuing SOQL or DML inside it — that's the overwhelming majority of limit failures, and the log will show you the count climbing before it breaks.
- **"This query is fast in my sandbox and times out in production."** Query Plan tool, run against production-realistic volume assumptions, not your test data. This is a selectivity problem almost every time, and the fix is an index or a tighter filter, not more code.
- **"It worked yesterday, nobody touched the Apex."** Setup Audit Trail before anything else. Declarative changes — a Flow, a permission set, a validation rule — cause the majority of "nothing changed but it's broken" reports, and they're invisible to a code diff.
- **"A deploy to production failed on coverage."** Run the Apex test runner locally first to see the actual percentage and which classes are under it, rather than guessing from the CI error text — the local run gives you the per-class breakdown the pipeline summary often truncates.

## Setup that pays rent

The staff-level move is that the incident is not the time to figure out which API version your classes run at. Everything below is decided and configured before you need it:

- **Know the API version pinned on every Apex class and LWC bundle, and bump it deliberately, one class at a time, with tests re-run after each bump.** Since the v67 user-mode default is a per-component, version-pinned change, a blanket "bump everything to the latest API version" pass is a security-and-behavior change wearing a routine-maintenance disguise. Bump, test, confirm the coverage and the row counts didn't shift, then move to the next class.
- **Wire the Apex test runner into CI as a blocking gate, with bulk-data assertions in the tests that matter.** A coverage gate that only checks the percentage, not what the tests assert, will let a broken bulk path through as easily as a correct one.
- **Keep a preview sandbox current with the upcoming release**, and put it in the calendar ahead of each release's preview window open date, so version-behavior surprises show up in a sandbox with time to fix them, not in production on release weekend.
- **Use `WITH USER_MODE` explicitly in new SOQL rather than relying on class-level sharing alone**, since it's the direct replacement for the now-non-compiling `WITH SECURITY_ENFORCED` and it reports every field-level-security violation instead of stopping at the first one — better information at the moment you actually need it.
- **Retrieve before you assume your local source matches the org.** On any org where more than one person (or a running automation) can make declarative changes through Setup, a stale local checkout is a standing source of "why did my deploy just overwrite someone's config change" incidents. Retrieve first, diff, then deploy.

## See also

- [Salesforce Platform Development — the full course](./_index.md) — the ten-lesson ladder this instrument panel supports
- [L05 — Governor Limits as the Defining Constraint](./lessons/L05-governor-limits-by-design.md) — the budget the debug log and Query Plan tool are both measuring against
- [L06 — SOQL, SOSL, and Query Selectivity at Volume](./lessons/L06-soql-sosl-and-selectivity.md) — the selectivity thresholds the Query Plan tool evaluates
- [L07 — The Security Model and the v67 User-Mode Shift](./lessons/L07-security-model-and-user-mode.md) — the version-pinned behavior change behind most of this file's "check the API version first" advice
- [L09 — Release Engineering, Packaging, and Data Migration](./lessons/L09-deployment-packaging-and-data-migration.md) — the `sf` CLI and source-tracked deploy pipeline in full
- [Concepts](./concepts.md) · [Dictionary](./dictionary.md) · [Rubric](./rubric.md)
