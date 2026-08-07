# Postman

> A single request is a struct of intent; a collection is that struct multiplied across an API and version-controlled like code.

**Tier:** High-level overview
**Lesson handle:** postman/high-level-lesson

## Intuition

Think of Postman as a workbench for talking to APIs, plus a filing cabinet for remembering exactly how you talked to them last time. The workbench part is obvious: you build a request, fire it, look at what came back. The filing cabinet part is the part people underuse. Every request you build is worth saving, because the *next* person (often future-you) shouldn't have to reconstruct headers, auth, and body shape from memory or from reading server code.

The mental model that unlocks Postman is this: **a request is data, not an action.** It's a JSON-ish object sitting on disk (or in the cloud) with a method, a URL, headers, a body, and now — increasingly — scripts attached to it. "Sending" a request is just one thing you can do with that object. You can also template it with variables, chain it into a sequence, replay it a thousand times with different data, or point a mock server at it and let *other* people's requests hit your recorded shape instead of a real backend.

Once you see requests as data, the rest of Postman falls out naturally:
- A **collection** is a folder of that data, because APIs have more than one endpoint.
- **Variables** exist because the same request needs different hosts/tokens in dev vs. staging vs. prod, and you don't want four copies.
- **Scripts** exist because "the data I need for request #2" sometimes only exists after request #1 responds (a login token, a created ID).
- **Auth helpers** exist because computing an OAuth signature by hand is a chore nobody should repeat.
- **The Runner** exists because "run this collection 500 times with 500 rows of CSV data" is a real testing need.
- **Newman and the Postman CLI** exist because a computer script (CI) wants to do everything a human does in the app, without the app.

The whole tool is one idea — *capture the shape of an interaction, then reuse and multiply that shape* — expressed across a request, a folder, a script, a variable scope, and a pipeline.

## What's actually happening

### The object model

A request in Postman is not "a button you press." It's closer to a small document: method, URL (itself broken into protocol, host, path, and query params so you can edit each piece independently), headers, a body (raw, form-data, urlencoded, GraphQL, or binary), an auth block, and — since scripting matured — a pair of attached scripts that run before the request goes out and after the response comes back.

```mermaid
flowchart LR
    A["Request object<br/>(method, url, headers, body, auth)"] --> B["Pre-request script runs"]
    B --> C["Variables resolved into<br/>final URL/headers/body"]
    C --> D["Request sent over the wire"]
    D --> E["Response received"]
    E --> F["Post-response script runs<br/>(assertions, variable writes)"]
    F --> G["Result shown in app<br/>or captured by runner/CI"]
```

Saving that object into a collection doesn't change what it *is* — it changes what it's *part of*. A collection is the unit Postman actually cares about for reuse: it's what you version, what you share with a team, what a Runner iterates over, and — as of the 2026 collection format — what gets committed to Git as a set of files rather than one giant blob.

### Two collection formats, and why the difference matters now

For years, a Postman collection was a single JSON file (schema 2.1) — one big nested tree of folders and requests. That format still exists and still works for a lot of tooling, including Newman.

Postman's newer major version introduced a different on-disk shape: **schema 3.0.0**, which is YAML-based and spread across *multiple files* rather than one JSON blob. This isn't cosmetic. A multi-file, human-diffable format is what makes "put your collection in a real Git repo and open real pull requests on it" workable — a one-line change to one request produces a one-line diff, not a full-file rewrite of a giant JSON tree. That's the whole point of "Native Git workflows," and 3.0.0 is the *only* format those workflows support.

```mermaid
flowchart TD
    A["Collection Schema"] --> B["v2.1<br/>single JSON file"]
    A --> C["v3.0.0<br/>YAML, multi-file on disk"]
    B --> D["Newman can run it"]
    B --> E["Postman CLI can run it<br/>(if exported this way)"]
    C --> F["Native Git workflows<br/>(only format supported)"]
    C --> G["Newman CANNOT run it directly"]
    C --> H["Postman CLI runs it"]
```

The practical upshot: if your collection lives in a Git-connected workspace on the current app version, it's almost certainly 3.0.0-shaped, and a CI step that tries to run it with Newman will fail or behave unexpectedly unless you first export it down to 2.1.0. This single fact reorganizes a lot of "how do I run this headlessly" decisions, which is why it shows up again in the CI-focused part of this guide.

### Scripts: two hooks, one sandbox

Every request can carry two scripts, both JavaScript, both running in a sandboxed environment separate from your OS:

- **Pre-request script** — runs before the request is sent. Good for: computing a timestamp-based signature, setting a variable from an environment, doing setup math.
- **Post-response script** — runs after the response arrives. Good for: asserting the response looks right, pulling a value out of the JSON body and stashing it in a variable for the *next* request in the collection.

Note the naming: current Postman groups these under one **Scripts** tab with a sidebar toggle, and the half that runs after the response is response, is labeled **Post-response**, not "Tests." The "Tests" label is a holdover from how people describe *what they usually put there* (assertions), but it isn't a separate tab anymore — pre-request and post-response live together as two modes of the same scripting surface.

Inside a script you have a global-ish object, `pm`, that exposes the current request/response, every variable scope, cookies, and utility functions. A few things worth knowing without memorizing an exhaustive API list:

- `pm.test()` and `pm.expect()` are how you write and check assertions (Chai-style `expect` syntax).
- `pm.environment`, `pm.collectionVariables`, `pm.globals`, and `pm.variables` are separate variable scopes you read and write from script code.
- `pm.sendRequest()` lets a script fire an *extra* HTTP call mid-script (useful for a one-off auth-token fetch that isn't itself part of your recorded sequence).
- `pm.execution.setNextRequest()` lets a script control which request runs next when the collection is run in the Runner — useful for looping, branching, or early-exiting a run.

That last one has a small but real gotcha: Postman's sandbox used to expose this as `postman.setNextRequest()` (and a sibling `postman.setEnvironmentVariable()`, and a raw `tests[]` array for assertions). All three of those are legacy — they still work, but they log deprecation warnings and are getting phased toward newer `pm.*` equivalents. If you're following an old blog post or Stack Overflow answer, expect it to use the old names; write new scripts against `pm.execution.setNextRequest()`, `pm.environment.set()`, and `pm.test()` instead.

### Variable resolution: the chain that decides what actually gets sent

Variables are why the same collection works against dev, staging, and prod without four copies of every request. A variable written as `{{base_url}}` in a URL gets resolved at send-time by walking a scope chain from most specific to least:

```mermaid
flowchart TD
    A["{{variable}} in a request"] --> B{"Local var set in this script run?"}
    B -->|yes| Z["Use it"]
    B -->|no| C{"Data var from<br/>Runner/CSV/JSON iteration?"}
    C -->|yes| Z
    C -->|no| D{"Collection variable?"}
    D -->|yes| Z
    D -->|no| E{"Environment variable<br/>(currently selected environment)?"}
    E -->|yes| Z
    E -->|no| F{"Global variable?"}
    F -->|yes| Z
    F -->|no| G["Unresolved -<br/>literal {{variable}} sent"]
```

The practical consequence: if a value looks wrong and you can't figure out why, the bug is very often "a more specific scope is shadowing the one you edited." You changed the environment variable, but a collection variable of the same name is closer in the chain and wins. Knowing the chain order turns a confusing mystery into a two-second check.

### Auth helpers, and where OAuth actually lives

Postman has built-in auth *helpers* — UI panels that compute the right header or query param for a given auth scheme (API key, Bearer token, Basic, OAuth 2.0, and others) so you don't hand-build an `Authorization` header string yourself. The one that has the most moving parts is OAuth 2.0, because OAuth 2.0 itself has multiple grant types, each modeling a different real-world trust situation:

```mermaid
flowchart TD
    Start["Which OAuth 2.0 grant?"] --> Q1{"Is there a human<br/>logging in via browser?"}
    Q1 -->|"yes, and you can<br/>keep a client secret safe"| AC["Authorization Code"]
    Q1 -->|"yes, but this is a public<br/>client (SPA/mobile/no secret)"| PKCE["Authorization Code + PKCE<br/>(SHA-256 or Plain challenge)"]
    Q1 -->|no human, machine-to-machine| CC["Client Credentials"]
    Q1 -->|"legacy: app collects<br/>username/password directly"| PC["Password Credentials"]
    Q1 -->|"legacy: token returned<br/>directly in redirect fragment"| IM["Implicit"]
```

Postman's OAuth 2.0 helper supports all five of those grant types, plus a choice of how the client authenticates itself to the token endpoint (a Basic auth header, or credentials placed in the request body).

The thing that trips people up isn't getting a token once — it's **automatic refresh**. Inside the Postman app, when a stored OAuth token is expiring, Postman quietly refreshes it in the background before your next request goes out. That refresh dance does *not* happen everywhere: scheduled collection runs, monitors, the Postman CLI, and Newman do not support automatic token refresh. This is the single most common cause of "it works when I click Send in the app, and then the exact same collection 401s in CI." The fix isn't a Postman setting — it's designing your collection so a *script* fetches a fresh token explicitly (e.g., via `pm.sendRequest()` against the token endpoint) rather than relying on invisible app-only magic.

There's a related, narrower feature called the **Vault**: secrets referenced as `{{vault:secret-name}}` and pulled at runtime rather than stored inline. Vault secrets have the same "doesn't work everywhere" shape as auto-refresh — scheduled runs, monitors, the Postman CLI, and Newman don't support `pm.vault` methods. If your CI pipeline needs a genuinely masked value, use the `secret` variable type on an environment or global variable (which masks the value in the UI) rather than reaching for vault syntax in a context that can't resolve it.

### Debugging: the Console is the ground truth

When a request does something unexpected, the fastest path to an answer is almost never "stare at the response body harder." It's opening the **Postman Console**, which shows you the *literal* request that went over the wire after every variable was resolved and every script ran — actual headers, actual resolved URL, actual body. The UI's request builder shows you your *template*; the Console shows you what your template turned into. Bugs caused by variable-scope shadowing, a script that silently failed, or an auth helper computing the wrong header all become visible the moment you compare "what I meant to send" against "what actually got sent."

### The Runner and data-driven testing

The Collection Runner takes a collection (or a folder within one) and replays it — once, or once per row of an external data file. Two file formats work: **CSV** and **JSON**. For CSV, the first row is treated as variable names, each subsequent row is one iteration's values, columns must line up (equal count per row), and the file needs Unix line endings. Inside your scripts, that per-row data shows up on `pm.iterationData`, distinct from environment/collection/global variables — it's iteration-scoped, so it changes every loop.

A data-type gotcha worth knowing before it bites you: CSV is text by default, so long numeric IDs (more than 16 digits), values with leading zeros, and phone numbers with a `+` prefix will get mangled by default numeric coercion unless you explicitly set that column's type in the file preview before running. If a run keeps sending `98765` where the CSV clearly says `098765`, this is why.

```mermaid
sequenceDiagram
    participant Runner
    participant DataFile as CSV/JSON file
    participant Req as Request (templated)
    participant Server

    Runner->>DataFile: Read row 1
    DataFile-->>Runner: pm.iterationData for row 1
    Runner->>Req: Resolve variables, run pre-request script
    Req->>Server: Send resolved request
    Server-->>Req: Response
    Req->>Runner: Run post-response script, record test results
    Runner->>DataFile: Read row 2
    Note over Runner,DataFile: Repeat for every row
```

### Schema validation: checking shape, not just status code

`pm.response.to.have.jsonSchema(schema)` is the built-in assertion for "does this response body actually match the contract I expect." Under the hood Postman ships two JSON Schema validators: the older **tv4** (draft-4 only, slower) and **Ajv**, the modern, actively-developed one. For anything beyond a toy schema — and especially for schemas that use `$ref` to compose smaller pieces — you generally want to reach for Ajv more directly rather than leaning on the convenience assertion, since `$ref`-heavy schemas are where the simple wrapper tends to fall short.

This matters because "the response came back 200" and "the response matches the contract" are different claims. A backend can return `200` with a field renamed, a type changed from string to number, or a required field silently dropped, and a status-code-only check will wave it through. Schema validation is how you catch contract drift instead of just liveness.

### Headless: Newman, the Postman CLI, and where each one fits

This is the part of Postman that most needs updating in anyone's mental model, because a real architectural fork happened here.

**Newman** is a Node-based command-line collection runner — it's been the standard way to run a Postman collection inside CI for a long time, and it's still a real, actively-published package (current version well above 6, no deprecation flag on the registry, and the GitHub repo shows ongoing work). It reads reporters (built-in ones include `cli`, `json`, `junit`, `progress`, `emojitrain`), takes an environment file, a data file for iterations, an iteration count, a folder scope, and other run-shaping flags.

**The Postman CLI** is a separate, Postman-signed binary — not Newman, not built on Newman. You install it independently (via npm as its own package, via a curl installer on macOS/Linux/WSL, or via a PowerShell installer on Windows). It runs collections, checks API specs against governance rules, drives monitors and performance tests, and can spin up mock servers, including local/CI-runnable ones.

The fork between them is the collection format. **Newman cannot run the newer 3.0.0-format collections** — Postman's own documentation says this outright: those collections are YAML/multi-file, that format is the only one Native Git workflows support, and Newman isn't compatible with it. Newman *can* still run a collection that has been exported to the older 2.1.0 format. So the decision tree in CI looks like this:

```mermaid
flowchart TD
    A["Need to run a collection headlessly (CI)"] --> B{"What format is<br/>the collection in?"}
    B -->|"2.1.0 JSON<br/>(exported or legacy)"| C["Newman works"]
    B -->|"3.0.0 YAML<br/>(Git-connected workspace)"| D["Newman will not run it directly"]
    D --> E["Option 1: export/convert<br/>to 2.1.0, then use Newman"]
    D --> F["Option 2: use the<br/>Postman CLI instead"]
    C --> G{"Need pm.vault secrets<br/>or auto token refresh?"}
    F --> G
    G -->|yes| H["Neither Newman nor the<br/>Postman CLI supports these -<br/>redesign the script/secrets flow"]
    G -->|no| I["Proceed"]
```

Postman's official guidance, in their own words, is to "migrate to the Postman CLI" specifically *because of* this v3-collection incompatibility — not because Newman has been deprecated or is going away. Those are different claims, and it's worth keeping them separate: Newman not supporting the new format is confirmed; Newman being unmaintained or sunset is not.

**Mock servers** are the other headless-adjacent piece. A mock server is built from a request's saved **examples** — you record what a response should look like for a given input, and the mock server serves that recorded example back to any request that matches on path, query params, method, and status code. A special header, `x-mock-response-code`, lets an authenticated caller force a specific example's status code back, which is handy for testing how your client handles a 404 or 500 without standing up a real failure condition. The newer app version added the ability to run mocks locally/in CI via the Postman CLI, not just as an always-on cloud mock.

**The Postman API** (for scripting Postman itself — creating collections, triggering runs, managing workspaces programmatically) authenticates with an `X-API-Key` header against `https://api.getpostman.com` (or the EU-hosted base URL for EU Enterprise accounts). This is a different surface from *running* collections — it's for automating Postman's own management plane.

### Judgment: what Postman is for, and what it isn't

Postman earns its keep in three situations: exploring an API you don't fully understand yet (manual point-and-click, read the Console, learn the shape); documenting and sharing a known-good sequence of calls so a teammate doesn't have to reverse-engineer it; and running that sequence repeatedly, either as a human check before a release or as an automated gate in CI.

It stops being the right tool the moment "a script attached to a request" starts doing real application logic — heavy data transformation, business rules, anything that would embarrass you if a coworker read it as "production code." At that point the pre-request/post-response scripts have become a shadow codebase living inside a GUI tool with no proper code review, no type checking, and no natural place to write unit tests for *the script itself* (as opposed to the request it's driving). If a "test" script has grown past a few lines of assertion and setup, that's usually a sign the logic belongs in an actual test suite or service, with Postman kept for what it's good at: capturing and replaying the *shape* of an HTTP interaction.

## The workflow (copy this)

This is the path from "I have an API and no tooling" to "this API has a reusable, headlessly-runnable Postman collection."

1. **Build one request manually.** Method, URL, headers, body, auth. Send it. Read the raw response in the app, not just the pretty-printed summary.
2. **Save it into a collection**, and create a folder structure that mirrors the API's resource groupings (one folder per resource or feature area is a reasonable default).
3. **Extract the environment-specific bits into variables.** Host, API key, and anything else that differs between dev/staging/prod becomes `{{a_variable}}`, backed by an Environment. Don't hardcode a token into a request body that's about to get shared or committed.
4. **Add scripts only where a value genuinely depends on runtime state.** A post-response script that pulls a created resource's `id` out of the response and stashes it in a collection variable for the next request is the canonical case. Resist the urge to script things that could just be another saved request.
5. **Add assertions with `pm.test()` / `pm.expect()`**, and reach for `pm.response.to.have.jsonSchema()` (backed by Ajv for anything nontrivial) when you care about the response's *shape*, not just its status code.
6. **Chain requests into a sequence** using folder order (and `pm.execution.setNextRequest()` if you need branching or looping), then verify the sequence end-to-end in the Collection Runner with a single manual iteration before trying data-driven runs.
7. **Build a small CSV or JSON data file** and run the same sequence across many rows to catch edge cases a single manual run won't surface. Watch for the long-number/leading-zero/phone-number gotcha in CSV.
8. **Decide your headless story before you need it in CI.** Check what collection schema you're actually holding (2.1.0 JSON vs. 3.0.0 YAML/multi-file). If it's 3.0.0 and you were planning to use Newman, either export to 2.1.0 or switch the plan to the Postman CLI.
9. **Redesign around the "doesn't work headlessly" list before your CI run fails mysteriously.** Automatic OAuth token refresh and `pm.vault` secrets both silently don't function in scheduled runs, monitors, Newman, or the Postman CLI — bake explicit token-fetch scripts and non-vault secret variables into the collection instead of relying on app-only conveniences.
10. **Wire it into CI** with the tool that matches your format (Newman with 2.1.0 + reporters like `junit` for build-system integration, or the Postman CLI for anything living in a Git-connected 3.0.0 workspace), and treat a failing run the same as a failing unit test — something that blocks the pipeline, not a nice-to-have dashboard.

## Produce the artifact

The artifact of doing this well isn't "a folder of requests" — it's a collection that a stranger (or CI, which is the strictest possible stranger) can run correctly with zero out-of-band knowledge. Concretely, that means:

- **A collection file** (2.1.0 JSON or 3.0.0 multi-file YAML, matching whatever your Git workflow expects) checked into version control, not living only in someone's local Postman app.
- **At least one Environment file per target** (dev/staging/prod) holding the variables that differ, with secrets marked as the `secret` variable type rather than plaintext.
- **Assertions on every request that matters**, not just the happy path — a schema check where the shape matters, and explicit status/value checks where a wrong-but-200 response is a real risk.
- **A data file** (CSV or JSON) covering the edge cases you actually care about, checked in alongside the collection so a run is reproducible by anyone, not dependent on values only you have locally.
- **A CI step** that runs the collection with the correct tool for its schema version, exports a machine-readable report (a `junit` reporter output is the natural choice if your CI already parses JUnit XML from other test suites), and fails the build on a failed assertion.
- **A short README-equivalent** (even a collection description field) noting which grants/tokens/secrets the collection needs and — critically — that automatic refresh and vault resolution won't happen in the CI context, so the next person doesn't lose an afternoon to a 401 that only reproduces in the pipeline.

## Pitfalls

- **Assuming a 3.0.0 collection will "just work" in Newman.** It won't — Newman is not compatible with the v3 collection format used by newer Postman versions, which is also the only format Native Git workflows support. Check your schema version before you build a CI step around Newman.
- **Calling Newman "deprecated."** That's an overreach. What's confirmed is that Newman can't run the new collection format and Postman is steering people toward the CLI *for that reason*. The npm package shows no deprecation flag and the repo shows ongoing activity. Don't repeat a stronger claim than the source supports.
- **Relying on automatic OAuth token refresh in CI.** It's an app-only convenience. Scheduled runs, monitors, the Postman CLI, and Newman all skip it — your token will just go stale and start 401ing on a schedule that has nothing to do with your code changes.
- **Reaching for `pm.vault` in a Newman or CLI run.** Same shape of bug as above: vault methods aren't supported in scheduled runs, monitors, the CLI, or Newman. Use a `secret`-typed environment/global variable if the value needs to be masked but still resolvable everywhere.
- **Looking for a "Tests" tab.** It's gone as a separate top-level tab; it's the **Post-response** mode inside the merged **Scripts** tab. If you're following an older tutorial, mentally translate "Tests tab" to "Scripts tab, post-response side."
- **Copying `postman.setNextRequest()` / `postman.setEnvironmentVariable()` / a bare `tests[]` array from an old snippet.** They still run, but they're legacy and log deprecation warnings. Prefer `pm.execution.setNextRequest()`, `pm.environment.set()`, and `pm.test()`.
- **Debugging by staring at the request builder instead of the Console.** The builder shows your template; the Console shows what variables and scripts actually turned it into. If a value is wrong, the Console tells you *where* in the resolution chain it went wrong.
- **Forgetting CSV data typing.** Long numeric IDs, leading zeros, and `+`-prefixed phone numbers get silently coerced unless you explicitly set the column's data type in the file preview before a data-driven run.
- **Letting scripts grow into real application logic.** A pre-request or post-response script with dozens of lines of branching business logic is a maintenance trap — no code review path, no unit tests for the script itself, easy to silently break. That logic belongs in an actual codebase.
- **Referring to "API Builder" or "Scratch Pad" as current features.** API Builder's spec-design responsibilities moved to **Spec Hub**; Scratch Pad was removed and replaced by the lightweight, signed-out-capable **Postman API Client**. Using the old names in current documentation or onboarding material will confuse anyone following along in a current install.
- **Assuming a Free-plan account can spin up a team.** Confirmed: Free is limited to a single user and can't create a team. If you need teammates in the same workspace, that's a plan boundary, not a settings toggle you missed.

## Terms used

- **Collection** — a saved, ordered group of requests (and folders of requests) treated as one reusable unit; the thing you version, share, and run.
- **Collection schema 2.1.0** — the older, single-JSON-file collection format; still runnable by Newman.
- **Collection schema 3.0.0** — the newer, YAML-based, multi-file-on-disk format; the only format Native Git workflows support; not runnable directly by Newman.
- **Environment** — a named set of variables (e.g., "Staging") you switch between so the same collection targets different hosts/credentials without editing requests.
- **Variable scope chain** — the order Postman resolves `{{name}}` in: local, data (iteration), collection, environment, global, from most to least specific.
- **Pre-request script** — JavaScript that runs before a request is sent; used for setup, computed values, and fetching prerequisite data.
- **Post-response script** — JavaScript that runs after a response arrives; used for assertions and for extracting values into variables for later requests. Replaces the old standalone "Tests" tab conceptually.
- **`pm` object** — the API surface available inside scripts: request/response access, all variable scopes, `pm.test()`/`pm.expect()` for assertions, `pm.sendRequest()` for extra calls, `pm.execution` for run control, `pm.vault` for vault secrets, and more.
- **`pm.execution.setNextRequest()`** — current API for controlling which request runs next in a Runner sequence; replaces the deprecated `postman.setNextRequest()`.
- **Vault / `{{vault:secret-name}}`** — a local secret-storage mechanism; not resolvable in scheduled runs, monitors, the Postman CLI, or Newman.
- **`secret` variable type** — an environment/global variable flagged so its value is masked in the UI; works everywhere, unlike vault references.
- **OAuth 2.0 grant type** — the specific flow used to obtain a token: Authorization Code, Authorization Code with PKCE, Implicit, Password Credentials, or Client Credentials, each suited to a different trust scenario.
- **PKCE** — Proof Key for Code Exchange; an addition to Authorization Code grant for public clients that can't hold a secret, using a code verifier/challenge pair (SHA-256 or Plain).
- **Automatic token refresh** — the app's background renewal of expiring OAuth tokens; does not happen in scheduled runs, monitors, the Postman CLI, or Newman.
- **Postman Console** — the panel showing the literal, fully-resolved request sent over the wire and the raw response received; the primary debugging tool.
- **Collection Runner** — the in-app feature that replays a collection (or folder) once or once-per-row against a data file.
- **`pm.iterationData`** — the current data-file row's values, available inside scripts during a Runner or Newman run.
- **`pm.response.to.have.jsonSchema()`** — the built-in assertion for validating a response body against a JSON Schema, backed by tv4 (legacy) or Ajv (current, recommended for anything nontrivial).
- **Newman** — a Node.js CLI tool that runs Postman collections outside the app; compatible with 2.1.0 collections; not compatible with 3.0.0 collections.
- **Postman CLI** — a separate, Postman-signed binary (not built on Newman) that runs collections (including 3.0.0), checks specs against governance rules, and drives monitors, performance tests, and mock servers.
- **Reporter** — a Newman output format for run results; built-ins include `cli`, `json`, `junit`, `progress`, `emojitrain`.
- **Mock server** — a server that answers requests using saved response **examples**, matched by path/query/method/status; `x-mock-response-code` forces a specific example's status.
- **Spec Hub** — the current home for API spec design, replacing the older API Builder for that role.
- **Postman API Client** — the current lightweight, signed-out-capable local client, replacing the removed Scratch Pad.
- **Postman API** — Postman's own management-plane HTTP API (for automating collections/workspaces), authenticated via an `X-API-Key` header against `api.getpostman.com` (or the EU base URL for EU Enterprise).

## Going deeper

- Read the official docs on **collection schemas** to see the 2.1.0 vs. 3.0.0 structural difference directly, rather than taking a summary's word for it — this is the fact with the most downstream consequences in this whole guide.
- Read the **Newman CLI** and **Newman options** docs together with the **Postman CLI overview** and **installation** docs, side by side, so the boundary between the two tools (and which one your actual collection format requires) is concrete rather than remembered secondhand.
- Read the **postman-sandbox** reference and its changelog to see the full, current `pm.*` surface and exactly which legacy sandbox methods are deprecated — useful the first time an old script snippet throws a console warning you don't recognize.
- Read the **OAuth 2.0** docs section to see all five grant types laid out with their actual parameter names, rather than relying on a paraphrase — useful before configuring auth against a real identity provider.
- Read the **mock server** docs on matching and examples before building a mock-based test double for a service you don't control, so you understand exactly what triggers a match versus a fallback/miss.
- Read the **working with data files** doc before your first large data-driven run, specifically for the CSV formatting rules (headers, line endings, column counts, explicit typing) — this is the section most likely to save you a confusing hour.
- Read the **migrate to Spec Hub** guide if you have anything sitting in the old API Builder — it names exactly which spec formats migrate cleanly (OpenAPI, AsyncAPI, protobuf, GraphQL) and which don't (OpenAPI 1.0, RAML, WSDL).
- Read the **about plans** doc directly before making any claim about limits or pricing to a teammate — plan structure changed in 2026 and secondhand numbers circulating online are inconsistent with Postman's own current wording.
