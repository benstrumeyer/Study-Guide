# Postman — Dictionary

Every term a reader meets across the ten-lesson ladder, defined plainly in one or two sentences. Alphabetical, grouped under headings.

---

## Symbols

**--bail**
A Newman `run` flag that stops the run immediately on the first failed assertion or error instead of continuing through the rest of the collection.

**--env-var**
A Newman `run` flag that injects a single environment variable (name and value) into the run without needing a full environment file — useful for one-off overrides in a CI step.

**--iteration-data**
A Newman `run` flag (short form `-d`) that points the run at a CSV or JSON data file, driving one iteration of the collection per row/record in that file.

---

## A

**Agent Mode**
A capability added in Postman v12 alongside Git-connected workspaces and the API Catalog. What exactly it automates is not documented in enough detail here to describe further without guessing — treat it as a v12 feature name, not a specific workflow.

**Ajv**
The current, actively maintained JSON Schema validator Postman ships in its sandbox, used under the hood by the `pm.response.to.have.jsonSchema()` assertion. It's the one to reach for over the older `tv4` engine, especially for schemas that use `$ref`.

**API Catalog**
An org-wide management plane, added in Postman v12, for tracking APIs and services across an organization rather than within a single workspace.

**Auth helper**
The UI layer in a request's Auth tab that fills in the mechanics of a chosen auth type — for example, Postman's OAuth 2.0 helper walks through the grant-type fields, token requests, and token storage so the author doesn't hand-build headers or token exchanges themselves.

**Auth inheritance**
The behavior where a request without its own auth setting falls back to the auth configured on its parent folder, and a folder without its own falls back to the collection's auth — letting a whole collection share one login setup instead of repeating it on every request.

**Automatic token refresh (app-only)**
The Postman desktop/web app's background behavior of re-requesting an OAuth token before it expires so a request doesn't fail with a stale token. It only runs inside the interactive app — scheduled collection runs, monitors, the Postman CLI, and Newman do not perform automatic token refresh, which is a common cause of a request 401ing in CI after working fine by hand.

---

## B

**Bearer token**
An access token sent in the `Authorization: Bearer <token>` request header, the standard way OAuth 2.0 (and many API-key schemes) authenticate a request once a token has been obtained.

---

## C

**can-i-deploy gate**
A deployment-safety check, most associated with consumer-driven contract testing tooling, that blocks a service from shipping until it has verified compatibility with every consumer version currently deployed. It's a CI/CD concept, not a Postman feature — worth knowing when deciding what belongs in Postman versus a dedicated contract-testing tool.

**Client authentication (Basic header vs body)**
The two ways an OAuth 2.0 client proves its own identity when exchanging a code or credentials for a token: sending client ID and secret as an HTTP Basic Authorization header, or including them as fields in the request body. Postman's OAuth 2.0 helper lets you choose which one the token request uses.

**Client Credentials grant**
An OAuth 2.0 grant type where the client authenticates directly with its own client ID and secret (no end user involved) to get a token representing the application itself — the shape used for service-to-service and machine-to-machine calls.

**Collection**
A saved, shareable group of requests (organized into folders) plus the auth, scripts, and variables attached to them — the basic unit of work in Postman, and the thing you export, version, run, and hand to a teammate.

**Collection hygiene**
The discipline of keeping a collection maintainable over time: consistent naming, folders that reflect real API structure, no hardcoded secrets or environment-specific values baked into requests, and scripts kept small and purposeful. Not a Postman feature — a practice.

**Collection Runner**
The Postman feature that executes every request in a collection (or a chosen folder) in sequence, optionally once per row of a data file, and reports pass/fail results from each request's test assertions.

**Collection schema 2.1.0**
The older, monolithic-JSON collection format — a single `.json` file holding the whole collection. Newman can still run collections exported in this format.

**Collection schema 3.0.0 (YAML, multi-file)**
The collection format introduced with Postman v12: YAML-based and split across multiple files on disk rather than one JSON blob. It's the only collection format supported in Native Git workflows, and Newman cannot run it directly.

**Collection variable**
A variable scoped to a specific collection and stored with it, visible to every request inside that collection regardless of which environment is active.

**Column data type (file preview)**
A setting in the Collection Runner's data-file preview that lets you force how a CSV/JSON column's values are interpreted — needed for values like long numbers, numbers with leading zeros, or `+`-prefixed phone numbers that would otherwise be auto-coerced incorrectly.

**Consumer-driven contract test**
A test written from the consumer's expectations of a provider API (rather than the provider's own test suite), used to catch breaking changes before they reach production. A distinct discipline from the request-level checks you write inside Postman.

**CORS (browser-only)**
Cross-Origin Resource Sharing — a browser security mechanism that blocks a web page's JavaScript from reading responses from a different origin unless the server opts in via headers. It's enforced by browsers, not by servers or tools like curl, Newman, or the Postman app, which is why a request that fails in a browser due to CORS can still succeed from Postman.

**curl**
The ubiquitous command-line HTTP client. Often the fastest way to reproduce or share a single request outside any GUI tool, and the lowest-common-denominator format teammates without Postman installed can still run.

---

## D

**Data file (CSV / JSON)**
The file format the Collection Runner (or Newman's `-d` flag) reads to drive a data-driven run — a CSV's first row supplies variable names and each subsequent row is one iteration's values, or a JSON file supplies an array of objects with the same effect.

**Data variable**
A variable populated for the current iteration from a data file during a Collection Runner or Newman run, accessible in scripts via `pm.iterationData`. It exists only during that run, one row at a time.

**Deprecated legacy sandbox API (postman.setNextRequest, postman.setEnvironmentVariable, tests[])**
A set of older sandbox functions that still work but emit console deprecation warnings and are being phased out in favor of current equivalents — `postman.setNextRequest()` in favor of `pm.execution.setNextRequest()`, `postman.setEnvironmentVariable()` in favor of `pm.environment.set()`, and the `tests[]` object in favor of `pm.test()`.

**Dynamic variable ({{$guid}}, {{$timestamp}}, {{$randomEmail}})**
A built-in variable, written with a `$` prefix inside double curly braces, that the sandbox generates a fresh value for on every use — a random GUID, the current timestamp, a fake email address, and similar values useful for filling requests with realistic but disposable test data.

---

## E

**Environment**
A named set of variables (base URLs, tokens, IDs) that can be swapped in and out as a group, letting the same collection run against dev, staging, or production just by switching which environment is selected.

**Example (saved request/response pair)**
A saved snapshot of a request and one specific response for it, stored on a request in a collection. Mock servers serve saved examples back to callers, matching incoming requests against them by path, query params, method, and status code.

---

## G

**Global variable**
A variable available across every collection and environment in a workspace, regardless of which one is currently active — the broadest and least isolated variable scope, so it's easy for a stray global to leak into a request that shouldn't see it.

---

## I

**Idempotent iteration**
A design goal for data-driven runs: each row of the data file should produce the same result no matter how many times the run executes, and running the same row twice shouldn't corrupt state (for example, by creating duplicate records). Something to design for in scripts and test data, not a feature Postman enforces automatically.

**Implicit grant**
An OAuth 2.0 grant type where the access token is returned directly in the redirect, without a separate code-exchange step. Postman's OAuth 2.0 helper supports it as one of five grant types.

**Initial value vs current value**
The two values every Postman variable carries: the initial value is what gets saved and synced when the collection or environment is shared or checked into version control; the current value is a local, session-only override that lets you test with a different value without changing what teammates see.

**Iteration**
One full pass through a run — one execution of every selected request, using one row of data (if a data file is attached). A run of N rows means N iterations.

---

## J

**JSON Schema**
A specification for describing the shape a JSON document should have — required fields, types, nested structure, and constraints — used as the source of truth a response body can be validated against.

**jsonSchema assertion (pm.response.to.have.jsonSchema)**
The built-in Postman test assertion that checks a response body against a JSON Schema, failing the test if the body doesn't conform.

**JWT claims (exp, iss, aud, scope)**
The standard name/value fields inside a JSON Web Token's payload: `exp` is the expiration time, `iss` identifies the issuer, `aud` identifies the intended audience, and `scope` lists what the token is authorized to do. Reading these claims (for example to check token expiry before a request) is a common thing to do in a pre-request script.

---

## K

**k6**
A separate, dedicated load-testing tool for scripting and running performance tests at scale. Worth knowing as a distinct tool from Postman's own request/collection-running features when deciding what belongs where.

---

## L

**Local variable**
A variable scoped to a single script's execution — set and read only within that pre-request or post-response script run, gone once the script finishes. The narrowest and most temporary variable scope.

---

## M

**Mock server (cloud vs local/CI)**
A server that returns saved examples in response to matching requests, letting a client be built and tested against an API shape before the real backend exists. Cloud mock servers are the traditional hosted kind; Postman v12 added local/CI mock servers that can be run via the Postman CLI.

**Monitor**
A Postman feature for running a collection on a recurring schedule outside the app, typically used to check that an API is still healthy over time. Automatic OAuth token refresh and `pm.vault` methods are not available inside monitor runs.

**Multi-protocol support (GraphQL, gRPC, WebSocket, Socket.IO, MQTT, MCP)**
Protocols Postman v12 supports beyond plain HTTP, alongside the older addition of GraphQL support in the lightweight API Client — letting the same tool send requests, inspect messages, and (for streaming protocols) use `pm.message` for GraphQL, gRPC, WebSocket, Socket.IO, MQTT, and MCP traffic.

---

## N

**Native Git workspace / git-connected workspace**
A Postman v12 workspace type that stores its collections directly as files in a Git repository (using collection schema 3.0.0) instead of Postman's own cloud storage, so collections version, branch, and merge like any other code.

**Newman**
Postman's official command-line collection runner, published to npm, used to run collections outside the desktop app — commonly in CI. As of the latest published version it cannot run collection schema 3.0.0 collections; it can still run collections exported to schema 2.1.0.

**Newman reporter (cli, json, junit, progress, emojitrain)**
The output format Newman produces for a run, chosen with the `-r/--reporters` flag. Built-in reporters include `cli` (human-readable terminal output), `json`, `junit` (for CI test-result integration), `progress`, and `emojitrain`.

---

## O

**OAuth 2.0 Authorization Code grant**
The OAuth 2.0 grant type where the client first gets a short-lived authorization code (via a redirect through the user's login), then exchanges that code for an access token in a separate server-to-server call. The most common grant for apps with a backend, and the one PKCE is layered on top of for public clients.

**OpenAPI document**
A specification file (JSON or YAML) describing an HTTP API's endpoints, request/response shapes, and auth requirements in a standard, machine-readable format. Spec Hub's migration path from the old API Builder supports importing OpenAPI documents, among other spec formats.

---

## P

**Password Credentials grant**
An OAuth 2.0 grant type where the client collects the user's username and password directly and exchanges them for a token. Supported by Postman's OAuth 2.0 helper as one of five grant types.

**PKCE (code verifier, code challenge, S256)**
"Proof Key for Code Exchange" — an extension to the Authorization Code grant that adds a client-generated secret (the code verifier, 43–128 characters) and its hash (the code challenge, using method S256 or Plain) to prevent an intercepted authorization code from being redeemed by an attacker. Postman's OAuth 2.0 helper supports Authorization Code with PKCE as one of its five grant types.

**pm.collectionVariables**
The sandbox object for reading and writing variables scoped to the current collection from a script.

**pm.cookies / cookie jar**
The sandbox object for reading cookies associated with the current request's domain, backed by Postman's cookie jar — the store of cookies the app has captured from prior responses for that domain.

**pm.environment**
The sandbox object for reading and writing variables scoped to the currently active environment from a script.

**pm.execution.setNextRequest()**
The current sandbox method for controlling which request runs next during a Collection Runner or Newman run — for example, to skip ahead or repeat a request based on a script's logic. It replaces the deprecated `postman.setNextRequest()`.

**pm.execution.skipRequest()**
A sandbox method, alongside `setNextRequest()`, for skipping the current request during a run from within a script.

**pm.expect() / Chai-style assertion**
The assertion function inside `pm.test()` blocks, written in the fluent, readable style of the Chai assertion library (`pm.expect(value).to.equal(...)`, `.to.be.above(...)`, etc.) to state what should be true about a response.

**pm.globals**
The sandbox object for reading and writing global-scope variables from a script.

**pm.info**
The sandbox object exposing metadata about the currently running request — things like its name, the iteration number, and how many iterations the run has in total.

**pm.iterationData**
The sandbox object for reading the current iteration's row of data when a run is driven by a CSV or JSON data file.

**pm.request**
The sandbox object representing the request about to be sent (in a pre-request script) or the request that was sent (in a post-response script) — its URL, headers, body, and method.

**pm.require()**
A sandbox function for pulling in shared code — letting a script reuse logic defined elsewhere rather than duplicating it in every request's script.

**pm.response**
The sandbox object representing the response to the current request, available in post-response scripts — status code, headers, body, and response time.

**pm.sendRequest()**
A sandbox method for firing an additional HTTP request from within a script, separate from the collection request itself — commonly used to fetch a token or fetch setup data before the main request runs.

**pm.test()**
The function used to define a named test assertion inside a script; the Collection Runner and Newman report each `pm.test()` call as an individual pass/fail result.

**pm.variables**
The sandbox object for reading and writing variables without specifying a scope — it resolves and writes according to Postman's variable resolution order.

**pm.vault**
The sandbox object for reading vault secrets from a script. It only works in the interactive Postman app — scheduled collection runs, monitors, the Postman CLI, and Newman do not support `pm.vault` methods.

**pm.visualizer**
The sandbox object used to render a custom HTML/JS view of a response inside Postman's response pane, instead of (or alongside) the raw JSON/body view.

**Post-response script**
The script that runs after a response comes back, where test assertions live. In Postman v11 and later it's the second panel inside the merged Scripts tab — what used to be a separate "Tests" tab.

**Postman API (api.getpostman.com)**
Postman's own REST API for managing collections, environments, workspaces, and other resources programmatically, authenticated with an `X-API-Key` header. The base URL is `api.getpostman.com`, with a separate EU base URL for EU Enterprise accounts.

**Postman API Client (lightweight, offline)**
The lightweight, signed-out-capable client that replaced Scratch Pad, storing everything locally and supporting HTTP, GraphQL, gRPC, and WebSocket requests without requiring a Postman account.

**Postman CLI**
A separate, Postman-signed command-line binary (not Newman) for running collections, checking API specs against governance rules, running monitors and performance tests, and starting mock servers — installed via npm (`postman-cli`) or a platform install script.

**Postman console**
The panel in the Postman app that shows the raw, low-level detail of every request and response in a run — actual headers sent, redirects followed, and script `console.log()` output — the first place to look when a request doesn't behave as expected.

**postman-sandbox**
The JavaScript runtime Postman scripts (pre-request and post-response) execute inside, providing the `pm.*` API surface and enforcing isolation from the rest of the app.

**Pre-request script**
The script that runs before a request is sent, used to set up variables, compute signatures, or fetch a token the request will need. In Postman v11 and later it's the first panel inside the merged Scripts tab.

---

## R

**required / additionalProperties**
Two JSON Schema keywords used constantly in API validation: `required` lists which fields must be present, and `additionalProperties` (set to `false`) forbids fields not explicitly defined in the schema, catching typos and unexpected extra data.

**REST client file (.http / .rest)**
A plain-text file format (used by editor extensions like VS Code's REST Client) for writing HTTP requests directly as text and running them from the editor — a lighter-weight alternative to Postman for simple, version-controlled request files that don't need a GUI, scripting, or a runner.

---

## S

**SameSite cookie**
A cookie attribute that controls whether a browser sends the cookie along with cross-site requests, used to mitigate cross-site request forgery. A browser-enforced behavior, relevant when debugging why a session cookie isn't showing up on a request made from a different origin.

**Scheduled run**
A collection run kicked off automatically on a timer rather than manually — the mechanism behind monitors. Like monitors, scheduled runs don't get automatic OAuth token refresh or `pm.vault` support.

**Scripts tab**
The single tab (introduced in Postman v11) on a request that holds both the pre-request script and the post-response script, replacing the older separate Pre-request Script and Tests tabs.

**Secret variable type**
A variable type available on environment and global variables that masks both the initial and current value in the UI, reducing the chance a secret gets shoulder-surfed, screen-shared, or accidentally pasted somewhere.

**Smoke check**
A minimal, fast test run against a small set of critical requests to confirm an API is basically alive and functioning, run before investing time in a fuller test pass.

**Spec Hub (formerly API Builder)**
The current home for designing and managing API specifications in Postman, replacing the older API Builder. Postman publishes a migration guide for moving specs from API Builder to Spec Hub, covering OpenAPI, AsyncAPI, protobuf, and GraphQL (not OpenAPI 1.0, RAML, or WSDL).

---

## T

**TLS verification / insecure mode**
The check that a server's TLS certificate is valid and trusted before a request completes. Newman's `-k/--insecure` flag disables that check, letting a request succeed against a server with a self-signed or otherwise untrusted certificate — useful for local/dev servers, risky anywhere else.

**tv4**
The older, legacy JSON Schema validator (draft-4, slower) Postman also ships in its sandbox. Ajv is the one to prefer for new work.

---

## V

**Variable resolution order**
The precedence Postman uses when the same variable name exists in more than one scope — from highest to lowest priority: local, data, environment, collection, and global. The narrowest scope that defines a name wins.

**Vault secret / {{vault:secret-name}}**
A secret stored in Postman's local vault and referenced in a request or script with the `{{vault:secret-name}}` syntax. Like `pm.vault`, vault secrets aren't available to scheduled runs, monitors, the Postman CLI, or Newman.

---

## W

**Workspace (personal, team, public)**
The container that holds collections, environments, and other resources in Postman. A personal workspace is visible only to its owner, a team workspace is shared with defined collaborators, and a public workspace is visible to anyone.

---

## X

**X-API-Key header**
The HTTP header used to authenticate against the Postman API — pass an API key here, not in an `Authorization` header. A missing or invalid key returns a 401.

**x-mock-response-code**
A header an authenticated request can send to a mock server to force it to return the example matching a specific status code, overriding the mock's normal path/method/query matching for that one field.
