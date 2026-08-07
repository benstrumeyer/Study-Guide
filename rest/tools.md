# REST — Designing HTTP APIs: Tools

> The staff engineer's instrument panel for HTTP APIs — the handful of instruments that let you see a request exactly as the wire saw it, before opinions get involved.

Everything in this domain travels as text over HTTP: a method, a path, some headers, maybe a body, and a status line coming back. That is a gift. It means almost every problem is *observable* if you have the right instrument pointed at the right layer. The trap is reaching for your application's logs when the truth is in a header your framework silently rewrote, or trusting your browser's rendered JSON when the actual bytes on the wire tell a different story. This page is about seeing the raw thing.

Read [./concepts.md](./concepts.md) first if the terms below (validator, ETag, conditional request, content negotiation, idempotency key) aren't second nature yet — this page assumes them.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **curl** | "What are the *exact* bytes on the wire — headers, status, body — with nothing rewritten?" | The ground-truth check. Reproduce any request from a shell, scriptable and copy-pasteable into a bug report. |
| **HTTP GUI client** (Postman / Insomnia / Bruno) | "What does this whole *flow* look like — auth, then create, then read-back — saved and shareable?" | Exploratory design, sharing a reproducible collection with a teammate, environment/token juggling. |
| **Browser DevTools → Network tab** | "What did the *browser* actually send and receive, including the CORS preflight and cache decisions?" | Frontend-reported bugs, CORS failures, "works in curl but not in the app," cache/304 behavior in a real client. |
| **Intercepting proxy** (mitmproxy / Charles / Fiddler) | "What is *really* leaving this app or mobile device, including calls I didn't write?" | Black-box clients, mobile apps, SDKs, third-party integrations you can't add logging to. |
| **OpenAPI spec + linter** (Spectral) | "Does the contract say what we think, and does it obey our house rules?" | Design review, catching breaking changes, enforcing org-wide consistency, generating clients/mocks. |
| **Server access logs** | "What did the *server* see — method, path, status, latency, at what rate?" | The first thing you read in an incident. Ground truth for what actually reached the origin. |
| **jq** | "What's in this JSON body, sliced the way I need it?" | Piping curl output into something you can assert on; scripting checks over large responses. |
| **Contract / load tools** (Pact, k6/Vegeta) | "Does the provider still honor what consumers expect?" / "What happens at 500 req/s?" | Pre-merge safety net for API evolution; capacity and rate-limit validation before launch. |

---

## Core tools, deeply

### curl — the ground-truth instrument

**What it is.** A command-line HTTP client that sends exactly what you tell it and shows you exactly what came back, byte for byte. No rendering, no auto-retry, no helpful reformatting. In this domain, curl is your oscilloscope: when two people disagree about what an endpoint does, you settle it with curl.

**How a staff engineer actually uses it.** Not `curl <url>` and eyeballing the body. You live in the *headers and status line*, because that's where REST's contract lives — the body is just the representation. You reach for `-i` to include the response headers inline, and `-v` when you need to see the full request headers going out and the TLS handshake alongside them. You reproduce the precise failing request: `-X` for the method, repeated `-H` flags for each header, `-d` (or `--data-binary` when whitespace and encoding must be preserved exactly) for the body. The discipline that separates staff from junior use is *isolation*: you strip the request down to the minimum that still reproduces the bug — drop one header at a time until the behavior flips, and now you've localized the fault to that header. A curl command is also the ideal bug-report currency: it's complete, unambiguous, and the person on call can paste it and see what you saw.

**One power move.** curl speaks conditional requests natively. It can save a response's ETag validator to a file and replay it as `If-None-Match` on the next request (`--etag-save` / `--etag-compare`), so you can *prove* your caching layer returns `304 Not Modified` instead of arguing about whether it should. Pair that with the write-out facility (`-w`) to print just the status code and timing after a request, and you can build a tiny loop that hammers an endpoint and reports only status + latency — a poor man's probe you can assemble in thirty seconds during an incident.

**Blind spot.** curl tells you what happens for *one request from your shell*. It cannot tell you what your users' browsers do: it doesn't run CORS preflights the way a browser does, doesn't share the browser's cache, doesn't carry the browser's cookie jar or send the same `Origin`. "It works in curl" is the single most common false lead in this domain (see [./debug.md](./debug.md)). curl also won't reveal load-dependent behavior — races, rate limits, connection-pool exhaustion — because it's one request at a time.

### The HTTP GUI client (Postman / Insomnia / Bruno)

**What it is.** A workbench for building, saving, and organizing requests into collections, with environments (dev/staging/prod), stored variables, and token management. Where curl is one shot, these tools hold a *workflow*.

**How a staff engineer actually uses it.** For multi-step flows that curl makes tedious: authenticate and capture the token, use it to create a resource, capture the returned ID, read it back, then clean up. You save that as a collection so the next engineer — or future you at 2am — can replay the whole sequence without reconstructing it. The staff move is treating a collection as *executable documentation of the contract*: a well-organized collection is often more honest than the written docs because it actually runs. You also lean on the environment switcher to run the identical request against staging and prod and diff the responses — a fast way to catch config drift.

**One power move.** Extract a reproduction into a shareable collection and hand it to whoever owns the failing service. You've converted "the API is broken" into "here is the exact sequence that breaks it, click Run." That collapses a day of back-and-forth into one exchange. (Most of these tools also export any saved request *as* a curl command — bridge the GUI convenience back to the scriptable ground truth when you need to put it in a ticket.)

**Blind spot.** Convenience hides the wire. These clients quietly add headers you didn't set (`Accept`, `User-Agent`, encoding), manage cookies for you, and follow redirects — so a request that "works in Postman" may carry headers your real client never sends. When Postman and curl disagree, drop to curl `-v` and diff the outbound headers; the difference is your bug.

### Browser DevTools — the Network tab

**What it is.** The browser's own record of every request the page made: method, URL, status, timing waterfall, request/response headers, payload, and the cache decision. This is ground truth for the *browser as a client* — a fundamentally different client from curl.

**How a staff engineer actually uses it.** Frontend-reported API bugs get triaged here first, because the browser does things no shell client does. You check whether a failing cross-origin call was preceded by an `OPTIONS` preflight and whether that preflight — not the real request — is what got rejected. You read the "from disk cache" / "from memory cache" / `304` annotations to understand whether the browser even hit your server. You copy any request straight out as a curl command to move it to the shell. The staff instinct: when a user says "the save button does nothing," you look for the request that *didn't happen* or the `4xx`/`304` the app swallowed silently.

**One power move.** Filter to the failing request, then "copy as curl" and replay it in a terminal. If it now *works* in curl, the delta is browser-specific — CORS, cache, cookies, or a header the browser added — and you've just cut the search space in half without touching server code.

**Blind spot.** It only sees this one browser, this one session, on your machine. It won't show you what a different browser version, a corporate proxy, or a mobile WebView does, and it can't see server-side latency causes — only that the response was slow, not *why*.

### Intercepting proxy (mitmproxy / Charles / Fiddler)

**What it is.** A man-in-the-middle proxy you deliberately point a client at, so you can watch — and modify — every request/response flowing through, including HTTPS (by trusting the proxy's certificate). This is how you see traffic from clients you *can't* instrument: mobile apps, closed-source SDKs, third-party integrations.

**How a staff engineer actually uses it.** When the misbehaving client is a black box — a vendor's mobile app hitting your API, or your app hitting a vendor's API — you route it through the proxy and finally *see* the calls: the exact auth header, the exact body, the exact sequence. The advanced move is *fault injection*: the proxy can rewrite a response on the fly, so you can force a `429`, mangle a payload, delay a response, or return a stale ETag, and watch how the client handles it — testing retry and error paths you otherwise can't reach without breaking the real server.

**One power move.** Map (rewrite) a live response to simulate the failure you're chasing — return a `500` or a truncated body for one endpoint — to confirm a hypothesis about client behavior without deploying anything. You reproduce the production symptom on demand, in a controlled setting, with evidence.

**Blind spot.** It requires trusting the proxy's cert, which many mobile apps refuse (certificate pinning), so some traffic simply won't decrypt. And it observes the *client's* view — it still can't tell you why the server produced a given response, only that it did.

### OpenAPI spec + linter (Spectral)

**What it is.** OpenAPI is the machine-readable description of your API — every path, method, request/response schema, and error shape. A linter like Spectral checks that spec against a ruleset: naming conventions, required error formats, pagination contracts, versioning policy. Together they're how you inspect the *contract* rather than a single live response.

**How a staff engineer actually uses it.** Design review happens against the spec before code exists (schema-first, per rung 10 of [./concepts.md](./concepts.md)). But the staff-level use is *governance at scale*: you encode the org's house rules — plural collection names, `problem+json` errors, cursor-pagination shape, no verbs in paths — as lint rules, and every team's spec gets checked in CI. That's how you keep fifty endpoints across ten teams feeling like one API instead of ten. You also diff two versions of a spec to catch breaking changes mechanically — a removed field or a changed type shows up in the diff before a customer's client shows up in your error budget.

**One power move.** Wire spec-linting into the pull-request check so a breaking or off-house-style change *fails the build*. Consistency stops depending on whether a reviewer happened to notice, and becomes a property of the pipeline.

**Blind spot.** A spec describes *intent*, not reality. Nothing here guarantees the running server actually matches the spec — code-first drift, an endpoint that returns an undocumented `500`, a field the implementation renamed but the spec didn't. For "does the server match the contract," you need contract tests or a live check, not a linter.

### jq — the JSON scalpel

**What it is.** A command-line processor for JSON. In this domain it's the piece that turns a curl response body into something you can *assert on* or slice, rather than scroll through.

**How a staff engineer actually uses it.** Piped after curl to pull one field out of a large response, to confirm a paginated list actually returned the cursor you expected, or to check that a field is `null` versus *absent* (a real contract distinction from rung 4 — content negotiation and representation rules). In scripts, it's how you build a check that exits non-zero when a response is malformed, so a health probe can be one curl-and-jq line.

**One power move.** Diff two environments structurally: fetch the same resource from staging and prod, normalize both with jq (sort keys, strip volatile fields like timestamps), and diff the results. Config and version drift that would hide in raw text jumps out once the noise is removed.

**Blind spot.** jq only sees the body. Everything that makes an API RESTful — status codes, headers, validators, cache directives — is invisible to it. Never let a jq check on the body convince you a response was "fine" when you never looked at its status line.

### Contract and load tools (Pact; k6 / Vegeta)

**What they are.** Contract-testing tools (e.g. Pact) verify that a provider still satisfies the expectations real consumers depend on. Load generators (k6, Vegeta, and similar) drive controlled traffic at a target so you can watch behavior under pressure.

**How a staff engineer actually uses them.** Contract tests are the safety net for API *evolution*: consumers record what they actually use, and the provider's CI fails if a change would break them — catching the breaking change at merge time instead of in a customer's incident. Load tools answer the questions single-request tools can't: at what request rate does latency spike, does your `429`/`Retry-After` rate-limiting actually kick in and back clients off correctly, does the connection pool exhaust. You run them *before* launch, deliberately, not after users find the ceiling.

**One power move.** Point a load generator at your rate-limit boundary specifically to prove the limiter returns `429` with a correct `Retry-After` and recovers cleanly — validating the failure path, not just the happy path throughput.

**Blind spot.** Contract tests only cover interactions consumers *thought to record* — an unexercised endpoint is unprotected. Load tests in a non-production environment miss real-world cache hit ratios, CDN behavior, and noisy-neighbor effects; treat their numbers as directional, not gospel.

---

## Choosing under pressure

The domain has a handful of recurring "which instrument first" moments. Match the symptom to the layer:

- **"The API returns the wrong thing" (you can call it directly).** curl first — always. Reproduce the exact request with `-i` and read the status line and headers before the body. One command settles what the endpoint actually does, with no client-side magic in the way. Only once you have the ground-truth response do you decide whether it's a server bug or the caller's fault.

- **"It works for me but not in the app / in the browser."** DevTools Network tab first, then "copy as curl" and replay in the shell. If curl works and the browser doesn't, the fault is in the browser-specific layer — CORS preflight, cache, cookies, or an added header — and you've halved the problem. If curl *also* fails, it was never browser-specific; go back to the server.

- **"A mobile app / third-party SDK is misbehaving and I can't add logging."** Intercepting proxy first. You can't instrument the client, so instrument the *pipe*. Route its traffic through mitmproxy/Charles and read the real requests; escalate to response-rewriting only once you can see them.

- **"We're about to change/ship an endpoint and I need to know what breaks."** Spec diff + linter, plus contract tests, first — before deploy. The whole point is to catch the breaking change at design/merge time. Live curl checks confirm the deployed reality *after*; they're the second move, not the first.

---

## Setup that pays rent

The staff truth of this domain: **the incident is not the time to start adding observability.** By the time an API is misbehaving in prod, the evidence you need either already exists or is gone. Configure these *before* you need them.

- **Log the request line, status, and latency on every request — with a request/correlation ID.** Structured access logs (method, path, status, duration, and a per-request ID that also comes back to the client in a response header) are the single highest-leverage thing to have in place. In an incident they let you answer "what did the server actually see, and at what rate" in seconds, and the correlation ID lets a user's failing request be found in your logs and traces from the ID alone. Without it, you're guessing.

- **Emit `problem+json` (RFC 9457) errors from day one, with a stable `type` per failure class.** If your errors are machine-readable and categorized from the start, your logs and dashboards can *count error classes* instead of grepping free-text messages. Retrofitting an error format after launch is a breaking change; doing it up front is free.

- **Instrument distributed tracing across service hops (OpenTelemetry).** A REST call that fans out to three downstream services is opaque without tracing. Propagate trace context so that when one endpoint is slow, the trace waterfall shows *which hop* — instead of you bisecting by hand at 3am. This is the difference between "the API is slow" and "the auth service's DB call is slow."

- **Publish and version-control your OpenAPI spec, and lint it in CI.** A checked-in, linted spec means breaking changes and house-style violations get caught by the pipeline, and clients/mocks/docs stay generated from one source of truth. The spec you write under deadline pressure after an outage is never as good as the one that's been guarding the contract all along.

- **Keep a saved collection of canonical requests (a smoke suite).** A small, version-controlled set of "these must always work" requests — auth, a create, a read-back, a paginated list, a conditional GET — turns "is the API healthy?" into one Run click or one script. During a deploy or an incident, you want to confirm the basics in seconds, not reconstruct them from memory.

- **Set cache and concurrency headers deliberately, and log the cache decision.** Decide `Cache-Control`, `ETag`, and `If-Match` behavior at design time (rung 6), and make sure your logs/tracing can tell you whether a given response was a cache hit, a `304`, or a `412`. "Which layer is holding a stale copy" is unanswerable after the fact unless you instrumented the cache decision before the fact.

---

## See also

- [./concepts.md](./concepts.md) — the ladder of what these tools are *for*: resources, methods, validators, idempotency, versioning.
- [./debug.md](./debug.md) — the staff-level debugging playbook; this page is the instruments, that page is the method.
- [../how-the-web-works/_index.md](../how-the-web-works/_index.md) — the HTTP/TLS/DNS layers underneath every request you're inspecting.
- [../api-design-beyond-rest/_index.md](../api-design-beyond-rest/_index.md) — when the paradigm itself (GraphQL, gRPC) is the better instrument.
- [../caching/_index.md](../caching/_index.md) — the caching model that `Cache-Control` and `ETag` plug into, one layer down.
