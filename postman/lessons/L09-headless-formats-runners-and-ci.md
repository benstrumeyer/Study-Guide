# Headless: Formats, Runners, Mocks, and CI

> Collection v3 YAML vs 2.1 JSON, Postman CLI vs Newman, the headless capability gaps, mock servers, and the Postman API.

**Tier:** Advanced  ·  **Lesson handle:** Take a collection you exported, determine which format it's in, pick the correct runner for that format, and write a pre-request script that fetches its own token instead of relying on the app's background refresh — then run it headless with a reporter that a CI system can actually parse.

---

## Intuition

Think about shipping a physical package internationally. For years there was one carrier, one set of forms, one customs process — you filled out the paperwork, handed it to the courier, and it arrived. Then the destination country changed its import rules: a new declaration format, filed differently, that your old courier's system was never built to read. Your old courier didn't go out of business — they're still delivering plenty of packages, still updating their software, still a going concern. They just can't read the new customs form. If your package is filled out in the new format, you need the carrier built for it. If you convert your package back to the old paperwork, your old courier still works fine.

That is exactly the situation with Postman collections in 2026. There isn't one export format anymore, and the format you're holding decides which "courier" — which runner — can carry it. A collection saved in the new **schema 3.0.0** format (YAML, spread across multiple files) can only be driven by the **Postman CLI**. A collection exported to the older **2.1.0** format (one JSON blob) can still be driven by **Newman**, the tool that has run Postman collections in CI for years. Neither tool is "the old broken one" and the other "the new correct one" — they read different paperwork. Your job is to know which paperwork you're holding before you pick a courier.

The second half of this lesson is about a different kind of surprise: things that work perfectly when you click "Send" in the app but silently stop working the moment nothing is watching. A background OAuth token refresh that happens automatically while you have the app open. A vault-backed secret that resolves fine on your laptop. Both of these are conveniences the *interactive app* provides — and neither of them exists in a scheduled run, a monitor, the CLI, or Newman. If your collection depends on either one, it will pass every time you test it by hand and fail every time a machine runs it unattended. This lesson is about building collections that don't have that landmine in them.

---

## What's actually happening

### The format is the fork in the road

Every Postman collection is, underneath the UI, a structured document describing requests, folders, variables, and scripts. Historically that document was a single JSON file following **collection schema 2.1.0** — the format most existing tooling, tutorials, and CI pipelines were built around.

Postman v12 introduced **collection schema 3.0.0**. It is a different shape in two important ways: it's written as **YAML**, and it's **spread across multiple files on disk** rather than one monolithic blob (a folder of files rather than a single exported `.json`). This isn't a cosmetic change — schema 3.0.0 is **the only collection format supported in Native Git workflows**, meaning if you want a Postman workspace that's genuinely git-connected — individual requests as individual diffable files, real merge conflicts at the request level instead of one giant JSON diff — you're on schema 3.0.0 whether you chose it or not.

Here's the fork: **Newman cannot run 3.0.0 collections.** This isn't a bug or an oversight to work around — it's Postman's own stated position. Their documentation says, in essence, that Newman isn't compatible with the collection v3 format used in Postman v12 and later, which is the only format Native Git workflows support, and that to keep running your collections you should migrate to the Postman CLI. Read that carefully: it does not say Newman is broken, dead, or going away. It says Newman and schema 3.0.0 don't speak the same language, full stop.

The escape hatch, and it's a real one: Newman **can still run collections exported to the 2.1.0 format.** If your workspace hasn't moved to Native Git and you export collections the traditional way, you're producing 2.1.0 JSON, and Newman handles that exactly as it always has.

So the decision isn't "Newman or CLI, pick a favorite." It's: **look at what's on disk.** A single `.json` file in 2.1.0 shape → Newman is a legitimate choice. A multi-file YAML directory, or anything pulled from a Native Git-connected workspace → you need the Postman CLI, because Newman literally cannot parse it.

### Newman: real, current, and not what the rumor mill says

Because of the v3 incompatibility, you'll see a lot of secondhand claims online that Newman is "deprecated" or "dead." Be precise here, because the actual facts don't support that framing. As of this writing, Newman's latest published version on npm is **6.2.2, published 2026-01-16**, its `engines.node` requirement is `>=16`, the npm package carries **no deprecation flag**, and the GitHub repository shows ongoing development. That is the profile of an actively maintained tool, not an abandoned one. The correct sentence is: *Newman is incompatible with collection schema 3.0.0, and Postman's guidance for that specific incompatibility is to migrate to the Postman CLI.* Anything stronger than that — "Newman is being sunset," "Newman is legacy," "Newman won't be supported next year" — is not something you can back up, and you shouldn't repeat it as fact.

What this means practically: if your team's CI pipelines run 2.1.0-format collections today, they can keep running on Newman. There is no forcing function pushing you off it. The forcing function is specific and narrow — it fires only when you adopt schema 3.0.0 or Native Git.

### Newman's actual interface

Newman is a Node-based command-line collection runner. It takes a collection file (and optionally an environment file, a globals file, and a data file) and executes every request in order, running any pre-request and post-response scripts along the way, then exits with a status code reflecting whether the run's assertions passed.

The flags worth knowing, because they map directly onto what a CI job needs to configure:

- `-e` / `--environment` — path to (or URL of) the environment file to use for variable resolution.
- `-g` / `--globals` — path to a globals file.
- `-d` / `--iteration-data` — a CSV or JSON data file to drive a data-driven run (this is the CLI hook into the same mechanism covered in the collection runner lesson).
- `-n` / `--iteration-count` — how many times to run the collection (relevant with or without a data file).
- `--folder` — restrict the run to a specific folder within the collection, rather than the whole thing.
- `-r` / `--reporters` — which reporter(s) to use for output (see below — this is the flag that matters most for CI).
- `--bail` — stop the run on the first failure instead of continuing through the rest of the requests.
- `--timeout-request` — a per-request timeout, so a hung request doesn't hang the whole CI job indefinitely.
- `-k` / `--insecure` — disable TLS certificate verification (useful against internal/self-signed endpoints, and a flag you should be deliberate about, not reach for out of habit).
- `--export-environment` — write the environment's variable state back out to a file after the run, useful for chaining values between CI stages.
- `--delay-request` — pause a fixed amount of time between requests, useful for rate-limited APIs.
- `--env-var` — set an individual environment variable inline on the command line, which is exactly how you hand a CI secret to the run without writing it into a file (more on this below).

**Reporters** are how Newman formats its output, and the choice matters a lot in CI. Newman ships with five built-in reporters: `cli` (human-readable console output — the default, good for local debugging, bad for machine parsing), `json` (a full structured dump of the run), `junit` (JUnit XML), `progress` (a compact progress indicator), and `emojitrain` (a novelty pass/fail emoji strip — fun locally, useless as a CI artifact). Of these, **`junit` is the one that matters for CI**, because JUnit XML is the format essentially every CI system — GitHub Actions, GitLab, Jenkins, CircleCI, you name it — already knows how to ingest and render as a test report with named, individually pass/fail test cases, rather than a wall of console text you have to grep. If you're wiring Newman into a pipeline and want a readable, per-request pass/fail breakdown in your CI's UI, `-r junit` is the flag that gets you there (often paired with `cli` too, via `-r cli,junit`, so a human watching the live log still gets something readable).

### The Postman CLI: a different binary, a broader job

The Postman CLI is not Newman with a new name. It's a **separate, Postman-signed binary**. You install it with `npm install -g postman-cli`, or via a curl-piped install script at `https://dl-cli.pstmn.io/install/unix.sh` on macOS/Linux/WSL, or via a PowerShell one-liner that pulls from `https://dl-cli.pstmn.io/install/win64.ps1` on Windows. (This lesson deliberately does not print the actual command syntax for running a collection through the CLI — those flags are not confirmed against primary docs at the time of writing, and guessing at CLI flags is worse than saying "check the docs for the current syntax.")

The CLI's job is broader than Newman's ever was. Beyond running collections (including schema 3.0.0 ones, which is the whole reason it exists), it also handles **API governance checks** — validating a spec against an organization's linting rules — running **monitors** and **performance tests**, and standing up **mock servers**, including a newer capability for **local/CI-runnable mocks** that don't require a round trip to Postman's cloud. In other words, where Newman does one thing (run a collection and report on it), the CLI is positioned as the general-purpose headless entry point into most of what Postman's platform does — schema 3.0.0 support is the forcing reason to adopt it, but it's not the only reason you might reach for it.

### Choosing the runner

Putting the format question and the tool capabilities together, the decision tree is genuinely simple once you know to ask "what format is this collection in":

```mermaid
flowchart TD
    A["Which collection file do I have?"] --> B{"What format is it?"}
    B -->|"Multi-file YAML,<br/>schema 3.0.0"| C["Postman CLI required<br/>(Newman can't parse this)"]
    B -->|"Single-file JSON,<br/>2.1.0"| D{"Do I need governance checks,<br/>monitors, or local/CI mocks<br/>in the same pipeline?"}
    D -->|Yes| C
    D -->|No, just run<br/>the collection| E["Either works —<br/>Newman is a fine, actively<br/>maintained choice"]
    A --> F{"Is this collection pulled<br/>from a Native Git-connected<br/>workspace?"}
    F -->|Yes| C
    F -->|No| B
```

The tiebreaker column matters: even when you have a plain 2.1.0 JSON export and Newman would technically run it fine, if the same CI stage also needs to run a spec governance check, kick off a monitor, or spin up a local mock server, you're reaching for the CLI anyway for those other jobs — so it's often simpler to standardize the whole stage on one tool rather than juggle both.

### What breaks the moment nothing is watching

This is the part that bites teams who tested a collection by hand, saw it pass, and assumed it would pass identically in CI. Two specific conveniences exist **only** in the interactive Postman app, and Postman's own documentation is explicit that they don't exist in scheduled runs, monitors, the CLI, or Newman.

**Automatic OAuth token refresh.** When you're using the app interactively, Postman can refresh an OAuth 2.0 access token in the background before a request goes out, so you rarely notice a token expired — it just quietly gets a new one. That background refresh does not run in scheduled collection runs, in monitors, in the Postman CLI, or in Newman. A collection that relies on it will work every time you run it by hand and start returning 401s the moment it runs unattended — which is a maddening thing to debug if you don't already know this gap exists, because nothing about the collection itself looks broken.

**`pm.vault` and vault secrets.** Local-vault secrets, referenced with a `{{vault:secret-name}}` syntax, are a runtime feature of the interactive app. `pm.vault` methods and vault-backed secrets are **not supported** in scheduled collection runs, monitors, the Postman CLI, or Newman. If your pre-request script calls into `pm.vault` to pull a credential, that call simply won't work outside the app.

The fix for both is the same shape: **stop depending on app-only conveniences, and make the collection self-sufficient.** For token refresh, write a pre-request script that checks whether you're holding a valid token and, if not, makes its own request to the token endpoint and stores the result in a variable — the collection now owns its own refresh logic instead of leaning on the app to do it invisibly. For vault secrets, the replacement is your CI system's own secret store: inject the credential as an environment variable or an `--env-var` flag on the Newman/CLI invocation, and have the script or the collection's variable resolution pick it up from there instead of from `pm.vault`.

```mermaid
flowchart TD
    A["Collection runs headless<br/>(scheduled run, monitor, CLI, Newman)"] --> B{"Does a request rely on<br/>automatic token refresh?"}
    B -->|Yes| C["Breaks: no background refresh<br/>outside the interactive app"]
    C --> D["Fix: pre-request script checks<br/>token validity, fetches a new<br/>token itself, stores it in a variable"]
    A --> E{"Does a script call<br/>pm.vault or reference<br/>{{vault:secret-name}}?"}
    E -->|Yes| F["Breaks: pm.vault and vault secrets<br/>unsupported outside the app"]
    F --> G["Fix: pull the credential from the<br/>CI platform's own secret store,<br/>injected as an env var / --env-var"]
    B -->|No| H["Safe to run headless"]
    E -->|No| H
```

Both fixes converge on a single principle worth internalizing: **a CI-safe collection carries no dependency on anything that only exists while a human has the app open.**

### A CI run, end to end

Here's what a real CI job looks like once you've accounted for both the format question and the capability gaps:

```mermaid
sequenceDiagram
    participant CI as CI runner
    participant Secrets as CI secret store
    participant Runner as Newman / Postman CLI
    participant Auth as Auth server
    participant API as Target API

    CI->>CI: Checkout repo
    CI->>Runner: Install runner (npm install)
    CI->>Secrets: Request client credentials
    Secrets-->>CI: Client ID and secret
    CI->>Runner: Invoke run, passing secrets as env vars<br/>(--env-var, or environment file)
    Runner->>Auth: Pre-request script, fetch token<br/>using injected client credentials
    Auth-->>Runner: Access token
    Runner->>Runner: Store token in a collection variable
    Runner->>API: Run collection requests,<br/>using stored token for auth
    API-->>Runner: Responses
    Runner->>Runner: Evaluate post-response test assertions
    Runner-->>CI: Emit JUnit report (junit reporter)
    CI->>CI: Parse JUnit XML
    alt Any assertion failed
        CI->>CI: Fail the build
    else All assertions passed
        CI->>CI: Mark stage green
    end
```

Notice that the token never comes from `pm.vault` and never relies on background refresh — it's fetched explicitly, in a script the collection owns, using credentials the CI platform injected. That's the whole pattern from the previous section, put into motion.

### Mock servers

A Postman mock server is a small hosted (or now, locally/CI-runnable) service that answers requests with **saved examples** instead of hitting a real backend. You attach examples to requests in a collection — a saved response body, status, and headers — and the mock server serves those examples back when a matching request comes in. This is genuinely useful for headless work: a frontend team, or a CI pipeline testing a client against an API that doesn't exist yet or is slow/flaky to hit for every test run, can point at the mock instead.

The matching isn't magic — it's a scoring algorithm that looks at the incoming request's **path, query parameters, method, and status code** and picks the saved example that best matches. If you have multiple examples for the same endpoint (a 200 example and a 404 example, say), you can force a specific one deliberately: a request that includes the `x-mock-response-code` header gets the example matching that status code, rather than whatever the scoring algorithm would have picked by default. This is the one documented mechanism for explicitly steering which example comes back, rather than hoping the request shape alone selects the right one.

Postman v12 added **local and CI-runnable mock servers**, launched through the Postman CLI, as an alternative to the cloud-hosted mocks that existed before. The practical difference is where the mock lives: a cloud mock is a hosted endpoint you hit over the network; a local/CI mock runs as a process alongside your test run, which matters if you want mocking in a pipeline that shouldn't depend on external network calls, or if you want the mock's lifecycle tied exactly to the test job's lifecycle (spin up, run tests against it, tear down).

### The Postman API

Separately from running collections, Postman also exposes a REST API of its own — for managing collections, environments, workspaces, and other platform objects programmatically, rather than through the app's UI. The base URL is `https://api.getpostman.com`, with a separate base, `https://api.eu.postman.com`, for EU Enterprise accounts that need data residency in the EU.

Authentication is a detail worth getting right, because it's easy to guess wrong by analogy with other APIs: you authenticate with an **`X-API-Key`** request header carrying your Postman API key — **not** an `Authorization` header. A missing or invalid key returns a 401. If you're scripting against the Postman API itself (say, to programmatically pull the latest version of a collection before running it, or to push an updated environment), remember this is a different header than the Bearer-token pattern you'd expect from most modern REST APIs, and different again from anything you configure inside a collection's own Auth tab — this is authentication *to Postman's platform*, not to the API under test.

---

## The workflow (copy this)

**Step 1: Identify the format you're holding.**
Look at the collection on disk. A single `.json` file, opened in a text editor, showing an `"info"` object with a `"schema"` field pointing at a v2.1.0 schema URL — that's 2.1.0, Newman-compatible. A directory of `.yaml`/`.yml` files, or a collection pulled live from a Native Git-connected workspace — that's schema 3.0.0, CLI-only.

**Step 2: Pick the runner accordingly.**
2.1.0 JSON with no governance/monitor/local-mock needs in the same stage → Newman is a legitimate, actively maintained choice. Schema 3.0.0, or a Native-Git-sourced collection, or a stage that also needs governance checks or local mocks → Postman CLI.

**Step 3: Audit the collection for app-only dependencies.**
Search the collection's scripts for `pm.vault` calls and for `{{vault:...}}` references in variable values. Check whether any request relies on OAuth auth configured to auto-refresh rather than a script-managed token. Either of these will pass locally in the app and fail the moment the collection runs unattended.

**Step 4: Replace vault/refresh dependencies with self-sufficient equivalents.**
Write a pre-request script that checks token validity and fetches a fresh token itself when needed, storing it in a collection or environment variable. Move any vault-sourced secret into your CI platform's own secret store, and pass it into the run as an environment variable (Newman's `--env-var`, or an environment file populated from CI secrets at run time).

**Step 5: Choose and configure the reporter (Newman) or confirm CI-consumable output (CLI).**
For Newman, use `-r junit` (optionally combined with `cli` for a readable console log too) so your CI system gets a report format it already knows how to render.

**Step 6: Wire secrets injection, run, and gate the build on the result.**
Confirm the runner's exit code (or the reporter's pass/fail summary) is what your CI stage checks to decide green/red — don't let a script swallow a nonzero exit code.

**Step 7: If you need mocking, decide cloud vs. local/CI mock deliberately.**
A cloud mock is fine for shared, long-lived stand-ins reachable outside the pipeline. A local/CI mock, launched through the CLI, is the better fit inside a pipeline that shouldn't depend on outbound network calls to Postman's infrastructure.

---

## Produce the artifact

Produce a short **headless-readiness note** for one real collection — a plain-text or markdown writeup, not a script — covering:

1. **Format identified**: which schema the collection is in, and how you determined it (file structure, `schema` field, or Native Git source).
2. **Runner chosen**: Newman or Postman CLI, and the one-sentence reason (format compatibility, or the governance/monitor/local-mock tiebreaker).
3. **App-only dependency audit**: did you find any `pm.vault` references or auto-refreshing OAuth auth? List them, even if the answer is "none found."
4. **Fixes applied**: for each dependency found in step 3, what replaced it — the pre-request token-fetch script (paste the actual script), and where the corresponding secret now lives in your CI platform's secret store.
5. **Reporter/output choice**: which reporter or output format you're using, and confirmation it's something your CI system can parse into a pass/fail report.
6. **Mock server decision** (if applicable): cloud or local/CI, and why.

This note is the artifact you'd hand to a teammate who has to maintain this pipeline after you — it should let them understand, without re-deriving it, why the collection is set up the way it is.

---

## Pitfalls

**Pitfall 1: Assuming "Newman failed to load" means the collection is broken.**
*The tell:* Newman throws a parse error on a collection that opens fine in the Postman app. You start editing the collection's requests looking for a syntax problem.
*Fix:* Check the format first. This is very often simply a schema 3.0.0 collection being handed to a tool that can only read 2.1.0 — there's nothing wrong with the collection, it's the wrong tool. Either export a 2.1.0 version if one is available, or switch to the Postman CLI.

**Pitfall 2: Repeating "Newman is deprecated" as fact.**
*The tell:* A teammate, a blog post, or a Stack Overflow answer states flatly that Newman is dead or unsupported. You take that at face value and rip it out of a working pipeline.
*Fix:* Check the primary source. As of this writing Newman has a current npm release, no deprecation flag, and active repo development. The accurate claim is narrower: Newman can't read schema 3.0.0, and Postman's guidance for that specific case is to move to the CLI. Don't let a narrow, true statement get inflated into a broad, false one.

**Pitfall 3: A CI collection that works in every manual test and fails only on the schedule.**
*The tell:* You run the collection by hand from the app, or even manually via Newman/CLI while you're logged into the app in another tab, and it's green. The scheduled run or the monitor fails with 401s that don't correlate with anything you changed.
*Fix:* This is almost always the OAuth auto-refresh gap. The token was valid (or got silently refreshed by the app) during your manual test and simply expired by the time the unattended run fired. Move to a script-managed token fetch so the collection doesn't depend on a refresh mechanism that only exists in the app.

**Pitfall 4: Leaving secrets inside `pm.vault` calls and wondering why the CLI/Newman run can't resolve them.**
*The tell:* A script references `pm.vault.get(...)` or a variable resolves to a literal `{{vault:secret-name}}` string instead of its value when run headless.
*Fix:* `pm.vault` is app-only. Move the secret into your CI platform's secret store and inject it as a plain environment variable at run time.

**Pitfall 5: Using the `cli` or `emojitrain` reporter as the only output in a CI pipeline.**
*The tell:* The pipeline "works" but your CI system shows a wall of raw console text (or emoji) instead of a structured pass/fail breakdown per request, and no one can tell which specific assertion failed without scrolling through logs.
*Fix:* Add `junit` to the reporters list. It's the one built-in Newman reporter shaped for CI systems to parse and render as individual test results.

**Pitfall 6: Printing Postman CLI command-line syntax you're not certain of.**
*The tell:* You copy a CLI invocation with flags from a forum post or an AI-generated snippet and paste it straight into a CI config without checking it against current docs.
<br/>*Fix:* The CLI's exact run-command flag syntax should be verified against Postman's own current documentation before you commit it into a pipeline — don't treat community snippets as ground truth for a tool whose interface is still evolving.

**Pitfall 7: Mixing up the Postman API's auth header with a request's own Authorization header.**
*The tell:* You're scripting against `api.getpostman.com` (or the EU base) to manage collections programmatically, and you set an `Authorization: Bearer ...` header the way you would for most APIs — and get a 401.
*Fix:* The Postman API authenticates via the `X-API-Key` header, not `Authorization`. This is unrelated to whatever auth scheme the *collection you're testing* uses against its own target API — don't conflate the two.

---

## Terms used

- **Collection schema 2.1.0** — the older, single-file JSON collection format. Newman-compatible.
- **Collection schema 3.0.0** — the format introduced with Postman v12: YAML, spread across multiple files on disk. The only format Native Git workflows support. Not readable by Newman.
- **Native Git workflow** — a Postman workspace connected directly to a git repository, where individual requests exist as individual diffable files rather than one collection blob. Requires schema 3.0.0.
- **Newman** — the Node-based command-line collection runner. Runs 2.1.0-format collections; cannot parse schema 3.0.0.
- **Postman CLI** — a separate, Postman-signed binary that runs collections (including schema 3.0.0), performs API governance checks, runs monitors and performance tests, and manages mock servers.
- **Reporter (Newman)** — the output format Newman produces for a run. Built-in options: `cli`, `json`, `junit`, `progress`, `emojitrain`.
- **JUnit XML** — a structured test-report format that most CI systems can parse natively into a per-test pass/fail view. Newman's `junit` reporter produces it.
- **`pm.vault`** — the sandbox API surface for reading local-vault secrets, referenced with `{{vault:secret-name}}` syntax. Available in the interactive app only — not in scheduled runs, monitors, the CLI, or Newman.
- **Automatic token refresh** — the interactive Postman app's background behavior of refreshing an expiring OAuth 2.0 access token before a request goes out. Does not run in scheduled runs, monitors, the CLI, or Newman.
- **Mock server** — a Postman-hosted (or local/CI-runnable) service that answers requests with saved examples rather than a real backend.
- **Example (mock matching)** — a saved request/response pair attached to a collection request, used by a mock server as a candidate response.
- **Mock matching score** — the algorithm a mock server uses to pick the best-fitting saved example for an incoming request, based on path, query parameters, method, and status code.
- **`x-mock-response-code`** — a request header that forces a mock server to return the example matching a specific status code, overriding the default matching score.
- **Local/CI mock server** — a mock server run as a local process (via the Postman CLI) rather than hosted in Postman's cloud, added in v12.
- **Postman API** — Postman's own REST API for managing collections, environments, and other platform objects programmatically, at `https://api.getpostman.com` (or `https://api.eu.postman.com` for EU Enterprise).
- **`X-API-Key`** — the header the Postman API uses for authentication. Not `Authorization`.
- **CI secret store** — a CI platform's own mechanism for holding sensitive values (API keys, client secrets) and injecting them into a job's environment at run time, without committing them to source. The intended replacement for `pm.vault` in headless contexts.

---

## Going deeper

The single fact worth re-reading until it's automatic is this: **the runner you need is determined by the file format you're holding, not by preference.** A schema 3.0.0 YAML collection is not "better run with the CLI" — it is *only* runnable with the CLI, full stop, because Newman cannot parse it. A 2.1.0 JSON collection is not "legacy" in any pejorative sense — Newman remains an actively maintained, currently-released tool for exactly that format. Keep those two facts separate from any secondhand narrative about one tool replacing the other, because the primary documentation doesn't support a replacement narrative — it supports a compatibility boundary.

The second fact worth internalizing is the shape of the headless capability gap: **anything that happens silently and automatically inside the interactive app is a candidate for silently not happening at all outside it.** Token refresh and vault secrets are the two confirmed, documented cases here, but the mental habit — "would this still work if no human and no open app were involved?" — is the transferable skill. Every collection you intend to run unattended deserves that question asked explicitly before it ships into a pipeline.

For hands-on practice: take one collection currently running in a CI pipeline (or build a small one), identify its schema version from the raw file, and deliberately try running it through the *other* tool — a 2.1.0 collection through the CLI, or attempt (and watch fail) a schema 3.0.0 export through Newman. Seeing the actual failure mode once is worth more than reading about the compatibility boundary in the abstract.

**Bridge to L10:** This lesson has been about mechanics — which tool reads which format, what breaks when no one's watching. Lesson 10 steps back to judgment: when a request, a check, or an entire workflow doesn't belong in Postman at all, and should be routed to curl, `.http` files, k6, a contract-testing broker, or a proper code-level test suite instead. Headless competence is a prerequisite for that judgment — you can't decide what to route out of Postman's CI story until you've actually built a CI story with it and felt where it strains.
