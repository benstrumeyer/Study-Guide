---
title: "Postman — API Development, Testing and Debugging: Concepts Ladder"
tags: [postman, api-testing, newman, postman-cli, oauth2, openapi, study-guide, concepts]
---

# Postman — Concepts

A guided ladder from "I clicked Send and got a 200" to "I decide what our API-testing practice lives in, and when it should not live in Postman at all." Each rung names a concept cluster, orients you in it, and gives a **handle** — a small concrete deliverable that forces the thinking. Work them in order; the later rungs lean hard on the earlier ones (you cannot debug an OAuth 401 at Rung 6 until variable scope at Rung 3 is reflexive, and you cannot make the CI call at Rung 9 until you know what the Rung 5 auth helper does *not* do headless).

The throughline: **Postman is a GUI over HTTP with a scripting sandbox bolted on, and everything hard about it comes from the gap between what the app does for you interactively and what actually runs when nobody is watching.** Token refresh, vault secrets, collection formats, and schema validation all sit on that fault line. An engineer who has internalized that fault line debugs "works in the app, 401 in CI" in a minute. An engineer who hasn't spends a day.

Version note: this ladder describes **Postman v12.x** (the v12 line became available for upgrade on 1 March 2026; v11 remains available with legacy functionality). Two v11/v12 changes are load-bearing throughout: the **Tests tab no longer exists** — it is the **Post-response** section of the unified **Scripts** tab — and **collection schema 3.0.0** is YAML and multi-file on disk. Both come back to bite you at Rungs 4 and 9.

Companion files: [rubric.md](./rubric.md) for self-assessment, [dictionary.md](./dictionary.md) for terms, and the lessons under [lessons/](./lessons/).

---

## Rung 1 — [Beginner] The Request Is the Whole Object

**Cluster: HTTP anatomy, and what Postman actually is**

Postman is not a testing framework that happens to speak HTTP. It is an **HTTP client with a UI**, and the first competence is being able to see a request as the sum of its parts rather than as "the thing in the URL bar." Method, URL, path parameters, query parameters, headers, body (and the body's *encoding* — raw JSON vs `x-www-form-urlencoded` vs `form-data` vs binary), and then on the way back: status code, response headers, body, timing, size. When something fails, the fault is in exactly one of those slots, and you cannot narrow it down if you have never enumerated them.

Two Postman-specific facts belong here so you never learn them wrong. First, **Postman quietly adds headers you did not type** — `Content-Type` inferred from the body mode, `Accept`, `User-Agent`, cookies from its own cookie jar — and the only way to know what really went on the wire is the **console**, not the request builder. Second, the offline/no-account story is the **lightweight Postman API Client** (signed out, local storage, HTTP/GraphQL/gRPC/WebSocket). The old **Scratch Pad** is gone — removed in v10.18+ and unavailable in downloads since May 2023 — so if a colleague or a blog post tells you to "use Scratch Pad," they are describing a product that no longer exists.

And the honesty that this whole guide depends on starts right here: for a single throwaway request, `curl` is faster to type, faster to paste into a ticket, and has no state you forgot about. Postman earns its keep when a request needs to be **saved, shared, parameterized, or re-run** — not before.

**Handle:** Take one real API call you already make with `curl`. Rebuild it in Postman, then open the console and diff the actual outgoing request against your `curl` line, header by header. Write down every header Postman added that you did not type, and explain where each came from.

---

## Rung 2 — [Beginner] Collections as the Unit of Work

**Cluster: Saving, structuring, and describing requests**

A saved request is a nice bookmark. A **collection** is the actual artifact of this tool: an ordered, folder-structured, documented set of requests that can be shared, versioned, run as a batch, mocked from, and executed in CI. Everything else on this ladder attaches to a collection — variables at Rung 3, scripts at Rung 4, auth at Rung 5, the runner at Rung 7, mocks and CI at Rung 9. Learning collections early is what makes the rest compose.

The structure that matters: **folders** group requests by resource or by flow; **request order within a folder is meaningful** because the runner honors it; **examples** are saved request/response pairs attached to a request (they are documentation *and* they are what mock servers serve at Rung 9 — save them deliberately, not accidentally); and **descriptions** at collection, folder, and request level are the documentation, in Markdown, that Postman renders for anyone you share with.

The judgment to plant now: a collection modeling **your API's surface** and a collection modeling **a test scenario** are different artifacts with different lifetimes, and cramming both into one is the single most common cause of the 300-request unmaintainable collection nobody trusts. You will formalize that split at Rung 10; here you just start noticing it.

**Handle:** Take a scratch pile of saved requests and restructure it into one collection with resource-based folders, a description on the collection and on every folder, and at least one saved example per request. Then write two sentences naming what this collection *is for* — surface documentation or scenario testing — and delete anything that doesn't serve that purpose.

---

## Rung 3 — [Novice] Variables and the Resolution Chain

**Cluster: One collection, many environments, zero hardcoded secrets**

The moment a collection is worth keeping, hardcoded hosts and tokens become the thing that breaks it. Postman's answer is **variables in `{{braces}}`** resolved from a layered set of scopes, and knowing that layering cold is the difference between confident edits and superstition. The scopes, narrowest-wins: **local** (script-set, single run) → **data** (from the CSV/JSON file at Rung 7) → **environment** (the "which deployment" layer: dev/staging/prod) → **collection** (things true for every environment of this API) → **global** (workspace-wide, and almost always a smell).

Two distinctions people get wrong for years. First, **initial value vs current value**: the initial value is what syncs and what teammates receive; the current value is local to you and never syncs. Putting a real token in an initial value is how secrets leak into a shared workspace. Second, **secret-typed variables** (environment/global variables can be marked `secret`, which masks both values) are a *different mechanism* from the **vault** (`{{vault:secret-name}}`, local to your machine). Vault is stronger — and, critically for later, **`pm.vault` methods are not supported in scheduled runs, monitors, the Postman CLI, or Newman**. A design that leans on vault is a design that cannot run headless. That constraint is not a footnote; it decides architecture at Rung 9.

Also here: **dynamic variables** (`{{$randomEmail}}`, `{{$guid}}`, `{{$timestamp}}`) for generating throwaway data without scripting.

**Handle:** Take a collection with hardcoded URLs and tokens. Extract the host and version to **collection** variables, the per-deployment values to two **environments** (dev and staging), and the credential to a secret-typed or vault-referenced value. Then write the resolution order out from memory and verify it by deliberately defining the same variable name at two scopes and observing which one wins.

---

## Rung 4 — [Novice] Scripts: Pre-request and Post-response

**Cluster: The sandbox that turns requests into tests**

This is where Postman stops being a client and becomes a test tool. Every request (and every folder, and the collection itself) can carry a **pre-request script** that runs before the call goes out and a **post-response script** that runs after the response lands. Both live in the single **Scripts** tab — in v11 the old "Pre-request Script" and "Tests" tabs were merged, and what everyone still calls "the Tests tab" is now **Post-response**. Use the current name; the old one will make you look like you learned this in 2019, and more practically it will make you unable to find things in the UI.

The surface to know: `pm.request` and `pm.response` (the objects), `pm.test(name, fn)` with `pm.expect()` (Chai-style assertions) for actual pass/fail results, `pm.environment` / `pm.collectionVariables` / `pm.globals` / `pm.variables` for reading and writing state, `pm.iterationData` for Rung 7's data files, `pm.sendRequest()` for firing a side request (a token call, a cleanup), `pm.execution` for flow control, `pm.info` for run metadata, and `pm.response.to.have.jsonSchema()` which you will take seriously at Rung 8.

The **deprecations matter** because half the tutorials on the internet are wrong: `postman.setNextRequest()`, `postman.setEnvironmentVariable()`, and the bare `tests[]` array are deprecated and emit console warnings. The current forms are `pm.execution.setNextRequest()`, `pm.environment.set()`, and `pm.test()`. Chaining requests — extract an id from response A, stash it in a variable, use it in request B — is the workhorse pattern and the reason collections are ordered.

**Handle:** Build a three-request chain: create a resource, read it back, delete it. Extract the id in a post-response script, assert status and one body field with `pm.test`/`pm.expect` on each, and use `pm.execution.setNextRequest()` to skip the delete when the create failed. Open the console and confirm you produced zero deprecation warnings.

---

## Rung 5 — [Intermediate] Auth Helpers and the OAuth 2.0 Grant Map

**Cluster: Getting a credential, and knowing which flow you are in**

Hand-pasting a bearer token into a header works for exactly one hour. Postman's **auth helpers** attach credentials declaratively at **collection, folder, or request level**, with child items inheriting from the parent — and "set auth once on the collection, inherit everywhere" is the single highest-leverage hygiene move in the whole tool.

The substance is **OAuth 2.0**, where Postman supports five grant types: **Authorization Code**, **Authorization Code with PKCE** (challenge method SHA-256 or Plain, with an optional 43–128 character verifier), **Implicit**, **Password Credentials**, and **Client Credentials**. Client authentication goes either as a Basic header or in the request body — a real interop difference between identity providers, and a real source of mystery 401s. You need to be able to look at a system and say which grant it should use and why: a service-to-service call is Client Credentials; a user-facing app is Authorization Code with PKCE. Postman's docs describe Implicit as less secure and Password Credentials as not recommended; that is the wording to use, and you should not claim either is formally deprecated in the UI.

Then the fact that decides Rung 9's architecture: **Postman refreshes tokens in the background before requests in the app, but scheduled runs, monitors, the Postman CLI, and Newman do not support automatic token refresh.** This is the number-one cause of "green locally, 401 in CI," and an engineer who knows it diagnoses in sixty seconds what a team can lose a day to.

```mermaid
sequenceDiagram
    autonumber
    participant U as You (browser)
    participant P as Postman app
    participant A as Auth server
    participant R as Resource API
    Note over P: Grant = Authorization Code with PKCE
    P->>P: generate verifier, derive S256 challenge
    P->>U: open authorize URL with challenge
    U->>A: log in, consent
    A-->>P: redirect back with auth code
    P->>A: exchange code plus verifier at token endpoint
    A-->>P: access token, refresh token, expires_in
    P->>R: request with Authorization Bearer token
    R-->>P: 200 OK
    Note over P,A: In the app, Postman refreshes in the background<br/>before the token expires
    Note over P,R: Headless (CLI, Newman, monitors, scheduled runs)<br/>there is no auto-refresh — you fetch the token yourself
```

**Handle:** Configure a collection-level OAuth 2.0 helper against a real provider using Authorization Code with PKCE, get a token, and call a protected endpoint. Then, in a scratch request, reproduce the *same* token acquisition manually with a pre-request `pm.sendRequest()` to the token endpoint — because that manual version is the one that will survive CI.

---

## Rung 6 — [Intermediate] Debugging: Reading What Actually Happened

**Cluster: Console-first triage of 401s, CORS ghosts, and TLS**

Everything up to here builds requests. This rung is about **not guessing** when one fails. The tool is the **Postman console**: it shows the real outgoing request after variable resolution and auth-helper injection, the real response, redirects followed, cookies sent, TLS negotiation, and every `console.log` from your scripts. If you are debugging from the request builder instead of the console, you are debugging a template, not a request.

The triage skills that matter most:

- **Token problems.** Decode the JWT (it is base64url — read `exp`, `iss`, `aud`, `scope`) and ask which one is wrong. Expired is a different bug from wrong audience, which is different from missing scope, which is different from the token never having been attached because the variable resolved empty. A `{{token}}` that resolved to an empty string produces a 401 that looks identical to a rejected token, and only the console distinguishes them.
- **Variable resolution.** Empty or stale variables are the most common non-auth failure. Hover-preview the resolved value; check *which scope* it came from.
- **State you forgot about.** Postman's **cookie jar** persists session cookies between requests and quietly makes a broken auth setup look like it works.
- **Environment mismatch.** The classic: correct request, wrong environment selected.
- **TLS and proxies.** Self-signed certs, corporate MITM proxies, and client certificates each fail in a distinctive way; `-k`/insecure is a diagnostic, not a fix.

And a boundary worth stating loudly: **CORS is a browser policy, and Postman is not a browser.** A request that works in Postman and fails in the browser with a CORS error is not a Postman finding. Postman also does not run your frontend's fetch stack, so it cannot reproduce browser-only auth behavior around cookies with `SameSite`.

```mermaid
flowchart TD
    S["401 or 403 from the API"] --> C["Open the console<br/>read the ACTUAL sent request"]
    C --> H{"Authorization header<br/>present and non-empty?"}
    H -- No --> V["Variable resolved empty<br/>or auth helper not inherited"]
    V --> V1["Check scope chain and<br/>which environment is selected"]
    H -- Yes --> D["Decode the JWT payload"]
    D --> E{"exp in the past?"}
    E -- Yes --> E1["Token expired<br/>no auto-refresh outside the app"]
    E -- No --> AU{"aud / iss match<br/>this API?"}
    AU -- No --> AU1["Wrong client or wrong<br/>auth server for this resource"]
    AU -- Yes --> SC{"Required scope or<br/>role present in claims?"}
    SC -- No --> SC1["Grant or consent problem<br/>not a Postman problem"]
    SC -- Yes --> W["Token is fine — suspect<br/>server-side authz, tenant, or clock skew"]
    E1 --> R["Reproduce headless:<br/>fetch the token in a pre-request script"]
```

**Handle:** Deliberately break one collection four ways — expired token, unset variable, wrong environment selected, and auth not inherited on one request. For each, write down the *symptom* and the *one console observation* that distinguishes it from the other three. That table is your triage sheet.

---

## Rung 7 — [Intermediate] The Collection Runner and Data-Driven Execution

**Cluster: Many requests, many rows, repeatable**

Sending requests one at a time does not scale to a regression suite. The **Collection Runner** executes a collection (or a folder) in order, with an environment, N iterations, an optional delay between requests, and an optional **data file** — and it produces a pass/fail report from your `pm.test` assertions. This is the first point where the collection behaves like a test suite rather than a notebook.

**Data-driven runs** are the real content. The runner accepts **CSV or JSON**. For CSV: the first row is the variable names, **Unix line endings are required**, and every row needs the same number of columns. Values arrive in scripts through **`pm.iterationData`** (and are resolvable as `{{colName}}` in the request). The gotchas are specific and will absolutely bite you: numbers longer than 16 digits, values with leading zeros, and `+`-prefixed phone numbers all need their **column data type set explicitly in the file preview**, or they arrive mangled.

The judgment that separates a suite people trust from one they mute: **ordering and state**. Runs execute in collection order, so a suite that depends on request 3 having created what request 7 reads is a suite that fails confusingly when you run a folder in isolation or when an iteration leaves residue behind. Design for **idempotent, self-cleaning iterations** — create with a `{{$guid}}`-unique name, assert, delete — and use `pm.execution.setNextRequest()` / `pm.execution.skipRequest()` deliberately rather than as duct tape.

Boundary: the runner is a **functional** test tool. It is not a load tool. Cranking iterations to 10,000 to "see if it holds" measures your laptop and your ISP, not the service. That is **k6**'s job (or Gatling, or JMeter), and saying so out loud is a sign of maturity, not a limitation.

**Handle:** Convert a hand-run collection into a data-driven suite: a CSV with at least six rows including one long numeric id and one leading-zero value, assertions that read `pm.iterationData`, and per-iteration cleanup so the run is repeatable from a cold environment. Run it twice in a row and confirm identical results.

---

## Rung 8 — [Advanced] Schema Validation and the Spec

**Cluster: Asserting shape, not just status**

`pm.test("status is 200")` catches an outage. It does not catch the day a field silently changes type, an enum grows a value, or a required property goes missing — which is how integrations actually break. The upgrade is **asserting the shape of the payload**.

Postman's built-in assertion is `pm.response.to.have.jsonSchema(schema)`. Under the hood the sandbox ships both **tv4** (JSON Schema draft-4, legacy, slow) and **Ajv** — **Ajv is the one to teach and to use**, and `$ref`-heavy schemas generally need Ajv invoked directly rather than going through the `jsonSchema` assertion. Learn to write a schema that is *strict where it matters*: `required` on the fields consumers actually depend on, `additionalProperties` chosen deliberately (strict catches accidental leakage; permissive survives non-breaking additions), and types that reflect reality rather than what you hoped.

The other half is **the spec as an artifact**. Postman's spec-design surface is **Spec Hub** — and note the rename: **API Builder is gone**, Postman publishes an explicit migration guide, and migration covers OpenAPI, AsyncAPI, protobuf, and GraphQL but **not** OpenAPI 1.0, RAML, or WSDL. You can import an OpenAPI document and generate a collection from it, which is the fastest path from "we have a spec" to "we have requests," and you can go the other direction to bootstrap a spec from existing traffic.

Now the honesty, because this is the rung where Postman is most often oversold: **schema assertions in a collection are not contract testing.** They check that *this* response matched *this* schema on *this* run, against whatever environment you pointed at. They do not tell a provider which consumers depend on which fields, they do not gate a provider's deploy, and there is no broker recording verified-compatible version pairs. If your actual problem is "provider deploys break consumers," the answer is consumer-driven contract testing (see [../contract-testing/_index.md](../contract-testing/_index.md)), with Postman as a complement — a smoke check after deploy — not a replacement.

**Handle:** Take one endpoint. Write a JSON Schema for its response with deliberate `required` and `additionalProperties` choices, assert it with Ajv in a post-response script, and then break it three ways in a stub (drop a required field, change a type, add an unexpected property). Record which breakages your schema caught and which it let through — and decide whether that is the trade you wanted.

---

## Rung 9 — [Advanced] Headless: Formats, Runners, Mocks, and CI

**Cluster: Everything that runs when nobody is watching**

A suite that only passes on your machine is a demo. This rung is the whole headless story, and it starts with a format fact that everything else follows from.

**Postman v12 introduced collection schema 3.0.0: YAML, multi-file on disk, and the only collection format supported in Native Git workflows.** And per Postman's own docs, **Newman is not compatible with collection v3** — Postman's guidance is to migrate to the **Postman CLI** to keep running collections. Newman *can* still run collections **exported to the 2.1.0 format**. That is the exact claim to make and nothing stronger: as of this writing Newman's latest published npm version is **6.2.2 (2026-01-16)**, `engines.node` is `>=16`, the package carries **no deprecation flag**, and the repository shows ongoing development. Do not tell anyone Newman is dead or unmaintained — that is a claim the evidence does not support. Say the true, sharper thing: **your collection format decides your runner.**

The two runners:

- **Newman** — the long-standing open-source Node CLI, `npm i -g newman`. Flags worth knowing: `-e/--environment`, `-g/--globals`, `-d/--iteration-data`, `-n/--iteration-count`, `--folder`, `-r/--reporters`, `--bail`, `--timeout-request`, `-k/--insecure`, `--export-environment`, `--delay-request`, `--env-var`. Built-in reporters: **cli, json, junit, progress, emojitrain** — `junit` is the one your CI can render as test results.
- **Postman CLI** — a separate, Postman-signed binary, *not* Newman. Install via `npm install -g postman-cli`, the `https://dl-cli.pstmn.io/install/unix.sh` script, or the `win64.ps1` PowerShell one-liner. Beyond running collections it checks specs against API governance rules, runs monitors and performance tests, and starts mock servers.

**What does not survive the trip headless** — memorize this list, it is most of the debugging value on this ladder: **no automatic OAuth token refresh** (scheduled runs, monitors, Postman CLI, and Newman all lack it), and **no `pm.vault`** in any of those runtimes. So a CI-safe collection fetches its own token in a pre-request script and takes secrets from **CI-injected environment values** (`--env-var` in Newman, your CI's secret store generally) rather than from vault.

**Mock servers** round it out: a mock returns your saved **examples**, matched by scoring on request path, query params, method, and status code, and the `x-mock-response-code` header lets an authenticated request force the example for a specific status. v12 added **local/CI mock servers** runnable via the Postman CLI alongside cloud mocks — which is what makes "consumer tests run against a mock in the pipeline" actually practical. And the **Postman API** (`https://api.getpostman.com`, EU Enterprise at `https://api.eu.postman.com`) authenticates with the **`X-API-Key` header** — not `Authorization` — which is how you script collection sync, promotion, and reporting.

```mermaid
flowchart TD
    A["I want this collection to run in CI"] --> B{"What schema is<br/>the collection?"}
    B -- "v3.0.0 YAML<br/>(v12, Native Git)" --> C["Postman CLI<br/>(Newman cannot run v3)"]
    B -- "v2.1.0 JSON" --> D{"Need Postman-signed<br/>governance, monitors,<br/>local mocks?"}
    D -- Yes --> C
    D -- No --> E["Newman<br/>(open source, junit reporter)"]
    C --> F["Headless constraints apply"]
    E --> F
    F --> G["No automatic OAuth refresh<br/>fetch the token in a pre-request script"]
    F --> H["No pm.vault<br/>inject secrets from the CI secret store"]
    G --> I["Green in CI for the right reasons"]
    H --> I
    A --> Z{"Is the real goal<br/>load or throughput?"}
    Z -- Yes --> Y["Not a collection run<br/>use k6 / Gatling / JMeter"]
```

**Handle:** Get one collection running in a real pipeline end to end: pick the runner your collection format forces, replace the auth helper with a scripted token fetch, inject the client secret from the CI secret store, emit a `junit` report your CI renders, and prove it fails the build on a broken assertion. Then export the same collection to 2.1.0 and run it the other way, so you have felt the format boundary rather than read about it.

---

## Rung 10 — [Master] Judgment: What Belongs in Postman, and What Doesn't

**Cluster: Owning an API-testing practice, including the decision not to use this tool**

At the top of this ladder the questions stop being "how do I" and become "should this live here at all, and who owns it in six months." Three strands.

**Collection hygiene as an owned system.** Collections rot in predictable ways: duplicated requests that drift, dead environments with stale secrets in initial values, a hundred assertions nobody has read since the person who wrote them left, auth configured per-request instead of inherited, and folder structures that made sense for one sprint. The countermeasures are structural — auth at collection level, variables at the narrowest scope that works, one collection per clear purpose (API surface vs scenario suite vs smoke check), documentation as a first-class artifact, and a **review process for collection changes** the same way you review code. **Git-connected workspaces** (v12, collection v3) are what make that last one literally true: the collection becomes a reviewable diff instead of a shared mutable blob in someone's cloud workspace. Team workspaces, role-based access, and the **API Catalog** as an org-wide management plane are the governance layer above that.

**Multi-protocol reach.** v12 Postman speaks HTTP, GraphQL, gRPC, WebSocket, Socket.IO, MQTT, and MCP, and has an Agent Mode. Knowing the reach exists keeps you from reaching for a second tool unnecessarily — and keeps you honest about which of those you have actually operated.

**And the part that most guides omit: knowing when Postman is the wrong answer.**

- **One-off calls, scripts, CI shell steps, and anything you want to paste into a ticket** → `curl` (or HTTPie). No state, no account, no export step.
- **Request collections that should live in the repo next to the code, reviewed in normal PRs** → `.http` / `.rest` files with a REST-client extension. Plain text, diffable, zero sync model. Postman's v3 YAML narrows this gap considerably, but a `.http` file is still simpler when all you need is "some requests, in git."
- **Load, stress, soak, throughput, latency percentiles** → **k6** (or Gatling/JMeter). The Collection Runner is a functional runner; iteration count is not concurrency.
- **"Will the provider's next deploy break its consumers?"** → consumer-driven contract testing with a broker and a `can-i-deploy` gate. Postman's schema assertions check a response after the fact; they cannot gate a deploy on consumer expectations.
- **Business logic, edge cases, and anything worth testing at speed** → tests in your application's own test framework, in the same repo, in the same CI, with the same review culture. Every assertion you move into a GUI is an assertion that lives outside your codebase's refactoring tools, blame history, and reviewers.
- **Browser-specific behavior** — CORS, `SameSite` cookies, preflight, the fetch stack → a browser. Postman is not one.

The mature position is not "Postman is bad." It is: Postman is superb at **exploration, shared API documentation, auth-flow debugging, mocking, and post-deploy smoke checks**, and it is a mediocre home for a deep functional regression suite that would be better off as code. An architect draws that line explicitly, writes it down, and defends it — because the failure mode is not choosing the wrong tool once, it is a 400-request collection that has quietly become the only description of how the system works and that nobody can run.

```mermaid
stateDiagram-v2
    [*] --> Exploration
    Exploration: Exploring — ad hoc requests, reading the API
    Exploration --> Collection: worth saving and sharing
    Collection: Collection — folders, examples, docs
    Collection --> Parameterized: needs environments and variables
    Parameterized: Parameterized — env, collection, secret vars
    Parameterized --> Asserted: needs pass or fail
    Asserted: Asserted — post-response scripts and schema checks
    Asserted --> Automated: needs to run without a human
    Automated: Automated — CLI or Newman in CI, mocks, monitors
    Automated --> Governed: needs owners and review
    Governed: Governed — git-connected workspace, roles, catalog
    Governed --> Retired: better served elsewhere
    Retired: Retired — moved to code tests, k6, or a contract broker
    Retired --> [*]
    Asserted --> Retired: assertions belong in the repo
    Automated --> Retired: real goal was load or contracts
```

**Handle:** Audit a real collection your team depends on. Classify every request as exploration, documentation, smoke check, functional regression, or load-adjacent. Then write a one-page decision doc: what stays in Postman and why, what moves to code tests / k6 / a contract broker and why, who owns the remainder, and what the review process for changing it is. Present it to someone who disagrees.

---

## Where this ladder connects

- [../api-design/_index.md](../api-design/_index.md) — the design decisions your requests are exercising
- [../contract-testing/_index.md](../contract-testing/_index.md) — where "will this break consumers" actually belongs
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — the pipeline Rung 9 plugs into
- [../authorization/_index.md](../authorization/_index.md) — the auth model behind Rung 5's grant types
