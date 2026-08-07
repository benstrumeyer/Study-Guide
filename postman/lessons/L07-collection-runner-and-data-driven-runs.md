# L07 — The Collection Runner and Data-Driven Runs

> Running collections as suites, CSV/JSON data files, pm.iterationData, the data-type gotchas, and idempotent iterations.

**Tier:** Intermediate  ·  **Lesson handle:** A data-driven run plan for one real collection or folder: the environment and iteration source, the CSV/JSON checklist applied to the actual data file, and the ordering/idempotency argument for why the folder can run unattended.

---

## Intuition

Up to this point in the ladder, you've been sending one request at a time and reading one response at a time. That's you, standing at a single door, knocking once, checking who answers. The Collection Runner is what happens when you stop knocking on one door and start walking a whole street with a clipboard — visit every house on the block, in order, and at each one run through the same checklist: knock, note who answers, mark the house as done, move to the next one.

Now extend the metaphor one more step. Instead of walking the same street once, you're going to walk it many times, and each time you visit, you're delivering a *different* package to each house. House 1 gets package A on the first pass, package X on the second pass. That's what a data file gives you: the same requests, run repeatedly, each time substituted with a different row of values. The clipboard checklist doesn't change. The package in your hand does.

This is the point where a Postman collection stops being "a folder of requests I click through by hand" and becomes something closer to a **test suite** — something you can point at a target, let run unattended, and trust the pass/fail report it hands back. That trust is not automatic. A suite you have to double-check by eye every time it runs isn't really a suite; it's a slower way of doing what you were already doing manually. Getting to the point where you *believe* a green run and *investigate* a red one — without re-verifying by hand — is the actual skill this lesson teaches. Everything else (CSV formatting, iteration counts, execution order) is in service of that one outcome.

---

## What's actually happening

```mermaid
flowchart TD
    Start(["Start run:<br/>collection/folder + environment"]) --> IterCheck{"More iterations<br/>remaining?"}
    IterCheck -- No --> Report(["Aggregate report:<br/>pass/fail per assertion"])
    IterCheck -- Yes --> ReqCheck{"More requests<br/>in this iteration?"}
    ReqCheck -- No --> IterCheck
    ReqCheck -- Yes --> Pre["Run pre-request script<br/>(resolve variables, set up state)"]
    Pre --> Send["Send request"]
    Send --> Post["Run post-response script<br/>(pm.test assertions)"]
    Post --> Collect["Collect pass/fail results<br/>for this request"]
    Collect --> ReqCheck
```

### The Runner as an execution loop

The Collection Runner takes a collection (or a folder within one), an environment, and a few execution parameters, and runs the requests inside it as a loop rather than one at a time by hand. Conceptually, there are two nested loops:

- The **outer loop** is the iteration count — how many times to run the whole sequence.
- The **inner loop** is the request order within the collection or folder — which requests fire, and in what sequence.

For every iteration, every request in the folder runs in order: its pre-request script executes, the request is sent, the response comes back, and the post-response script executes, evaluating whatever `pm.test()` assertions were written. The runner collects every test result — pass or fail — across every request, across every iteration, and rolls it up into a single report at the end: total requests sent, total assertions run, and how many of those assertions failed and where.

That last part is the whole point. A single request run in the app gives you one response you eyeball. A Runner execution gives you a *report* — a structured statement of "this many checks were made, this many held true." That report is what makes the collection a suite instead of a script you happen to click through.

Configuring a run means deciding, deliberately, on a handful of settings:

- **Which collection or folder** to run — you don't have to run the whole collection every time. Running a single folder is how you test one feature in isolation without dragging every other request in the collection along with it.
- **Which environment** to run against — this determines which values `{{variables}}` resolve to, and is exactly the resolution chain from earlier in this ladder. Running the same suite against a staging environment and a local environment is one of the main reasons the Runner exists.
- **Iteration count** — how many times to repeat the whole sequence. Default is one pass. Anything higher only makes sense when paired with a data file, iteration-aware scripting, or a deliberate reason to hit the same requests repeatedly (which is a functional, not a load-testing, reason — more on that later).
- **Delay between requests** — an optional pause inserted between each request. This exists to be polite to a target that rate-limits or needs a moment between calls, not to simulate real-world user think-time and not to produce load.
- **Data file** — the CSV or JSON source that drives iteration-by-iteration variable substitution. Optional. Without one, every iteration runs identically.

### Reading the report as a real result

Once a run completes, the report shows, for each request, which `pm.test()` assertions passed and which failed, and for the run as a whole, aggregate counts. This is not decoration — it's the artifact you should actually trust once the collection has matured into a suite. A run with all-green tests across every iteration means every assertion you wrote held true against every row of data you fed it. A run with a red test tells you exactly which request, which iteration, and which named assertion failed — which is the entire reason for naming your `pm.test()` blocks descriptively rather than something generic. "Status code is 200" tells you less than "creating a user with a duplicate email returns 409."

The credibility of that report rests entirely on the discipline covered in the rest of this lesson: correct data, correct ordering, and requests that don't quietly corrupt each other's state. A report can be green and still be lying to you, if (for example) a request earlier in the sequence silently failed to create the record a later request depends on, but the later request's assertions were loose enough not to notice. Reading the report as "real" means also reading it critically — a suite is only as trustworthy as the assertions inside it.

### Data-driven runs: CSV or JSON

The Runner can source iteration data from an external file — CSV or JSON — so that instead of running the same request body every time, each iteration substitutes a different set of values.

**CSV** is the simplest form. The **first row is the header row**, and each header becomes a variable name. Every row after that is one iteration's worth of values. If your CSV looks like:

```
username,password,expectedStatus
alice,correct-pw,200
bob,wrong-pw,401
,missing-user,400
```

then the Runner treats `username`, `password`, and `expectedStatus` as variable names, and runs the collection three times — once per data row — substituting a different set of values each time.

**JSON** works the same way conceptually but as an array of objects, one object per iteration, with each object's keys becoming the variable names for that iteration:

```json
[
  { "username": "alice", "password": "correct-pw", "expectedStatus": 200 },
  { "username": "bob", "password": "wrong-pw", "expectedStatus": 401 },
  { "username": "", "password": "missing-user", "expectedStatus": 400 }
]
```

JSON has an advantage CSV doesn't: it can carry real types (numbers, booleans, nested objects) without the ambiguity that plain-text CSV cells introduce, which becomes relevant in the gotchas below.

**How the values actually reach your requests and scripts.** Inside a pre-request or post-response script, the current iteration's row is available through `pm.iterationData` — you read a specific column with something like `pm.iterationData.get("username")`. Inside the request itself — URL, headers, body, params — you reference the same column as a plain `{{username}}` template variable, exactly like any other variable in the resolution chain. Postman resolves `{{columnName}}` against the current iteration's data row alongside environment, collection, and global variables, following the same layered resolution order covered earlier in this ladder.

### The CSV checklist — and the gotchas that silently corrupt data

CSV looks like the simpler format, and it is, right up until the data itself is subtly wrong in a way that doesn't throw an error — it just quietly changes what gets sent.

**The structural requirements, non-negotiable:**

- The **first row must be the header row** — column names, not data. If you accidentally include data in row one, that row's values become variable *names*, not values, and the whole file is broken from the top.
- **Unix line endings are required.** A CSV saved with Windows line endings can fail to parse as expected. If you're editing on Windows (a fair assumption, given you're likely reading this in a Windows-native editor), save or convert the file to Unix line endings before importing it into the Runner.
- **Every row must have the same number of columns as the header row.** A row with a trailing comma missing, or an extra stray comma from an unescaped value, shifts every subsequent column in that row — silently. The row doesn't error out; it just misaligns, and every variable in that iteration now holds the wrong value.

**The data-type gotchas — these are the ones that don't announce themselves at all:**

CSV is plain text. Every cell is, by default, read and treated as a string unless you explicitly tell the file preview otherwise. Three specific value shapes get silently mangled if you don't set the column's data type explicitly in the Runner's file preview before running:

1. **Numbers longer than 16 digits.** Long numeric identifiers — a credit card number, a large order ID, a 64-bit account number — can lose precision or get reformatted (e.g., converted to scientific notation) when treated as a general number rather than as an explicit long-form value. If a column holds numbers that long, set that column's type explicitly rather than letting it default.
2. **Leading zeros.** A ZIP code of `07030` or an account number of `00042` is a string that happens to look numeric. Read as a number, the leading zeros vanish — `07030` becomes `7030` — and now you're sending a value that doesn't match the real-world identifier at all. This is invisible until a downstream assertion (or a human reviewing production data) notices the mismatch.
3. **`+`-prefixed phone numbers.** A phone number like `+15551234567` in E.164 format starts with a `+`. Depending on how the cell is interpreted, that leading `+` can be stripped or the value otherwise reinterpreted as a numeric expression rather than a literal string. The fix is the same: mark the column's type explicitly so it's preserved as written.

```mermaid
flowchart TD
    A["CSV data-file checklist"] --> B{"First row is<br/>the header row?"}
    B -- No --> Bfix["Fix: move column names<br/>to row 1"]
    B -- Yes --> C{"Unix line endings?"}
    C -- No --> Cfix["Fix: save/convert file<br/>to Unix line endings"]
    C -- Yes --> D{"Every row has the same<br/>column count as the header?"}
    D -- No --> Dfix["Fix: find the row with a<br/>missing/extra comma"]
    D -- Yes --> E{"Any column holds a long<br/>number (16+ digits)?"}
    E -- Yes --> Efix["Set that column's type<br/>explicitly in the file preview"]
    E -- No --> F{"Any column holds a<br/>leading-zero value?"}
    F -- Yes --> Ffix["Set that column's type<br/>explicitly in the file preview"]
    F -- No --> G{"Any column holds a<br/>+-prefixed phone number?"}
    G -- Yes --> Gfix["Set that column's type<br/>explicitly in the file preview"]
    G -- No --> Ready(["File is ready to run"])
    Efix --> F
    Ffix --> G
    Gfix --> Ready
```

The common thread across all three: **the file preview in the Runner lets you inspect and set the data type per column before the run starts.** Get in the habit of opening that preview and checking every column that holds an identifier-shaped value — not just the ones you assume are "text" — before trusting a data-driven run's results. A run that silently strips a leading zero from every account number doesn't fail loudly. It produces a report that looks green while testing the wrong data.

If a data set is dominated by exactly these kinds of values — long IDs, zero-padded codes, phone numbers — JSON is often the more robust choice, since a JSON string literal (`"phone": "+15551234567"`) has no ambiguity about type the way a bare CSV cell does.

### Ordering and state: what separates a trusted suite from a muted one

Requests inside a collection or folder run in **collection order** — top to bottom, exactly as they're arranged in the sidebar, unless a script explicitly redirects the flow. This single fact is the source of both the Runner's power and its most common failure mode.

The power: you can build a *sequence* that tells a real story — create a resource, read it back, update it, delete it — and have each step depend on state the previous step produced. A creation request can capture a generated ID into a variable; the following requests use that variable to act on exactly the resource that was just created.

The failure mode: if a folder's requests assume state left behind by a *previous run* — a record that was created last time and never cleaned up, a variable set by a request that isn't actually going to run this time — then the folder cannot be trusted to run in isolation. It only passes if you run it in exactly the right sequence, against exactly the right starting state, in the right order relative to other runs. That's not a suite anymore. That's a fragile manual ritual wearing a suite's clothing — green today because of an accident of history, not because the requests are actually correct.

**The fix is idempotent, self-cleaning iterations.** Design each iteration (or each logical unit of work within a folder) to leave the system exactly as it found it:

1. **Create** a resource using a uniquely-generated identifier — Postman's dynamic variable `{{$guid}}` (or a timestamp, or another generator) baked into the name or key, so that running the same request a thousand times in a row never collides with a previous run's leftover data.
2. **Assert** against that resource — confirm it was created correctly, confirm a subsequent read returns what you expect, confirm business rules held.
3. **Delete** the resource before the iteration ends, so the next run — whether it's the next iteration in this same execution, or tomorrow's scheduled run, or a teammate's run five minutes from now — starts from the same clean baseline you did.

A folder built this way can be run once, run a hundred times back to back, or run by two people at the same time without any of the runs corrupting each other's results, because nothing in the folder depends on accumulated leftover state, and nothing in the folder leaves any behind.

**Deliberate flow control, not duct tape.** `pm.execution.setNextRequest()` lets a script explicitly name which request should run next, overriding the default top-to-bottom order; `pm.execution.skipRequest()` lets a script bail out of the current request before it's sent. Used deliberately, these are legitimate tools — branching a sequence based on a response ("if this user already exists, skip straight to the cleanup step"), or short-circuiting a folder early when a precondition isn't met. Used as duct tape — patched in to route around a request that's broken, or to force an order that only works because of an undocumented dependency the author never fixed — they turn the folder into something that only makes sense to the person who wrote the patch, and stops making sense to anyone (including future-you) trying to run just one folder in isolation. The test of whether you're using them deliberately or as a patch: can you explain, in one sentence, the *business* reason the flow branches here? "If the user already exists, we skip creation and go straight to the update test" is deliberate. "I skip request 4 because it fails for a reason I never got around to fixing" is duct tape.

The broader goal behind both idempotency and disciplined flow control is the same: **a folder should be runnable on its own**, without needing the rest of the collection to have run first, without depending on the state of a shared environment left over from someone else's run yesterday, and without silently accumulating garbage every time it executes. That's the difference between a suite you trust and a suite you've learned to work around.

---

## The workflow (copy this)

Follow these steps to take a collection or folder from "a set of requests" to "a data-driven suite you trust."

**Step 1: Decide the scope of the run.**

Pick the collection or the specific folder you're running, and the environment it should run against. Running a folder in isolation, rather than the whole collection, is how you validate one feature without dragging unrelated requests along.

**Step 2: Write or confirm the data file.**

For CSV: header row of variable names, Unix line endings, every data row with the same column count as the header. For JSON: an array of objects, one object per iteration, consistent keys across objects.

**Step 3: Walk every column and flag the risky ones.**

For each column, ask: could this value be a long number (16+ digits), have a leading zero, or start with `+`? If yes, open the file preview in the Runner and set that column's data type explicitly rather than trusting the default inference.

**Step 4: Check ordering and dependencies.**

Read through the folder top to bottom. For every request, ask: does this depend on state a *previous run* left behind, rather than state created earlier in *this* run? If yes, that's a hidden dependency that will eventually break the suite.

**Step 5: Make each iteration self-cleaning.**

Wherever a request creates something, generate a unique identifier for it (`{{$guid}}` or similar) and add a corresponding cleanup step — typically a delete — later in the same folder or iteration, so the resource doesn't outlive the run that created it.

**Step 6: Use `setNextRequest`/`skipRequest` only where the business logic actually branches.**

If you find yourself reaching for either to route around a broken or fragile request, stop and fix the underlying request instead.

**Step 7: Configure the run.**

Set the iteration count (1 for a single pass, or matching your data file's row count for one pass per row), attach the data file, set a request delay if the target needs one, and start the run.

**Step 8: Read the report, and trust it.**

Confirm the aggregate pass/fail count matches your expectation, and drill into any failing assertion by request and iteration. If everything's green, that result should be trustworthy enough to act on without re-verifying by hand — that trustworthiness is exactly what Steps 2 through 6 were building toward.

---

## Produce the artifact

The data-driven run plan for one collection or folder:

```
## Data-Driven Run Plan — <Collection/Folder Name>

### Scope
- Collection or folder:  <e.g. "Users API / Registration folder">
- Environment:           <e.g. "Staging">
- Iteration source:      <CSV | JSON | none — fixed iteration count only>
- Iteration count:       <e.g. matches data file row count, or fixed at N>
- Request delay:         <e.g. none, or 250ms — and why, if set>

### Data file checklist
- Header row present (CSV) / consistent keys (JSON):   <yes/no>
- Unix line endings (CSV):                              <confirmed>
- Equal column count every row (CSV):                   <confirmed>
- Columns requiring explicit data type in file preview:
  | Column        | Risk                          | Type set to |
  |---------------|--------------------------------|-------------|
  | <e.g. acctId> | 16+ digit number               | <e.g. String> |
  | <e.g. zip>    | leading zero                    | <e.g. String> |
  | <e.g. phone>  | +-prefixed                      | <e.g. String> |

### Ordering and state
- Requests in this folder, in run order: <list>
- Any request that depends on prior-run leftover state?  <none — confirmed self-contained>
- Idempotent create/assert/delete pattern used where:     <list requests, and the
  {{$guid}}-style uniqueness mechanism each uses>
- setNextRequest / skipRequest used, and why (business reason, not a workaround):
  <e.g. "skip the update-assertions block when the create step's response indicates
  the account already existed">

### Trust criteria
- Aggregate pass count expected: <e.g. 3 requests × 5 iterations × 4 assertions = 60>
- What a red result on this suite means: <e.g. "no manual re-check needed — the failing
  assertion and iteration number point directly at the broken behavior">
```

---

## Pitfalls

```mermaid
flowchart TD
    Q{"What's the question<br/>you're actually asking?"}
    Q -- "Does this behave<br/>correctly?" --> Func["Functional test"]
    Q -- "How does this behave<br/>under concurrent load?" --> Load["Load / stress / soak test"]
    Func --> FuncTool["Collection Runner:<br/>iterations, data files, pm.test assertions"]
    Load --> LoadTool["k6, Gatling, or JMeter:<br/>concurrency, throughput, latency percentiles"]
    FuncTool --> FuncOut(["Pass/fail per assertion"])
    LoadTool --> LoadOut(["p50/p95/p99 latency,<br/>error rate under concurrency"])
```

**Pitfall 1: Treating the Runner as a load generator**

The tell: someone sets the iteration count to 500 "to see how the API holds up," and reports the run's total duration as if it measured throughput or latency under load.

Fix: the Runner executes iterations one after another (with an optional delay between requests) — it is a **functional** tool. Iteration count is a way to repeat the same functional check, not a way to generate concurrent traffic. If the actual question is "how does this hold up under concurrent load," that's a different tool and a different lesson (see below) — don't let a big iteration count in the Runner stand in for a real load test.

**Pitfall 2: CSV columns silently mangled by default type inference**

The tell: a data-driven run passes green, but afterward someone notices the account numbers in the target system are missing their leading zeros, or a long numeric ID looks subtly different than the source data, or a phone number lost its `+`.

Fix: before trusting a data-driven run for the first time against a new file, open the Runner's file preview and check every identifier-shaped column, not just the ones you assume need it. Set the type explicitly for long numbers, leading zeros, and `+`-prefixed values.

**Pitfall 3: Windows line endings breaking a CSV import**

The tell: a CSV file that looks correct when opened in a spreadsheet program fails to parse into the expected number of iterations, or produces garbled rows, when loaded into the Runner.

Fix: save or convert the file with Unix line endings before importing.

**Pitfall 4: A folder that only passes because of yesterday's leftover data**

The tell: the suite is green when run in the "usual" order, but fails — sometimes with confusing, unrelated-looking errors — when run a second time back to back, or when run by someone else, or after a shared environment gets reset.

Fix: audit every request in the folder for hidden dependency on state from a *previous* run. Convert creates to use a unique generated identifier per run, and add cleanup steps so nothing persists past the iteration that created it.

**Pitfall 5: `setNextRequest`/`skipRequest` used to route around a broken request instead of fixing it**

The tell: a folder only produces a green run because a script somewhere skips a specific request every time — and nobody remembers exactly why anymore.

Fix: read every use of `setNextRequest` or `skipRequest` and confirm it maps to a one-sentence business reason for branching. If the honest reason is "this request is broken and I never fixed it," fix the request and remove the skip.

**Pitfall 6: A green report that nobody actually reads**

The tell: the run is treated as "done" the moment it finishes without status, without anyone opening the report to check which specific assertions ran and passed, versus assertions that simply never executed because an earlier request in the sequence failed and later requests were skipped as a result.

Fix: check the aggregate numbers against what you expect — total requests, total assertions — not just an overall "no failures" banner. A run where half the requests silently failed to execute can still show zero failing assertions, because the assertions that would have caught the problem never ran.

---

## Terms used

- **Collection Runner** — the Postman feature that executes a collection or folder as a sequence, optionally repeated across iterations and driven by an external data file, and reports pass/fail results for every `pm.test()` assertion across every request and iteration.

- **Iteration** — one full pass through the requests in the run's scope; when a data file is attached, each iteration typically pulls its variable values from one row (CSV) or one object (JSON) in that file.

- **Data file** — an external CSV or JSON source of iteration values; CSV's first row is the header (column names become variable names), and JSON is an array of objects with each object's keys as variable names for that iteration.

- **`pm.iterationData`** — the script-side accessor for the current iteration's data-file values, e.g. `pm.iterationData.get("columnName")`; requests reference the same values as `{{columnName}}` template variables.

- **Collection order** — the default execution order of requests in a run: top to bottom as arranged in the collection or folder, unless overridden by explicit flow control in a script.

- **`pm.execution.setNextRequest()`** — a script call that overrides the default collection order by naming which request should run next.

- **`pm.execution.skipRequest()`** — a script call that skips sending the current request.

- **Idempotent iteration** — a run designed so that repeating it produces no cumulative side effects: it creates data under a uniquely generated identifier, asserts against it, and deletes it before the iteration ends, so the next run starts from the same baseline.

- **`{{$guid}}`** — a built-in dynamic variable that generates a fresh unique identifier per use, commonly used to name resources created during a run so repeated runs never collide.

- **Functional test** — a check that a system behaves correctly (right response, right status, right data), as opposed to a check of how it performs under concurrent load — the distinction that draws the boundary between the Collection Runner and dedicated load-testing tools.

---

## Going deeper

**Read:**

- Postman's own documentation on working with data files covers the CSV/JSON formatting rules and the file-preview data-type controls referenced in this lesson in more depth than is worth reproducing here — read it directly before building a data file with any identifier-shaped columns.
- Read up on your target system's idempotency guarantees (or lack of them) for the create endpoints you're testing. A self-cleaning iteration pattern that assumes a create endpoint rejects duplicates, when it actually silently allows them, will accumulate orphaned data even though the delete step "ran" — because it deleted the wrong record.

**Practice:**

- Take a folder you already have that creates a resource and never deletes it. Rewrite it as a self-cleaning iteration: generate a unique name with `{{$guid}}`, assert on the created resource, then add a delete step, and confirm you can run the folder five times in a row without a single leftover record.
- Build a small CSV with three columns: one holding a plain short string, one holding a 17-digit number, one holding a value with a leading zero. Run it through the Collection Runner without setting any column types, inspect what actually got sent in the request, and compare it against setting the types explicitly in the file preview. Seeing the corruption once is the fastest way to remember to check for it every time after.

**Bridge to L08 — Schema Validation and the Spec:**

This lesson trusted `pm.test()` assertions as the unit of truth in a run's report, without asking where those assertions' expectations should come from. The next lesson addresses exactly that: instead of hand-writing an assertion for every field in every response, you validate a whole response shape against a formal schema in one call, and you ask where that schema itself should live relative to a real API specification. And on the boundary raised at the close of this lesson — the Runner is functional, not load — that boundary gets one more sentence: when the real question is concurrency and latency percentiles rather than "did the assertions pass," reach for k6, Gatling, or JMeter instead of pushing the Collection Runner's iteration count higher and higher. Those tools are built to drive genuinely concurrent traffic and measure how the system behaves under it — a different discipline from the functional, one-request-at-a-time correctness this lesson covered.
