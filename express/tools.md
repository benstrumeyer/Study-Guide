# Express — Node Web Framework: Tools

> The staff engineer's instrument panel for an Express service — what to reach for when a route misbehaves, a request hangs, or throughput falls off a cliff, and what to wire up *before* any of that happens.

Express is a thin layer over Node's `http` module (see [concepts.md](./concepts.md), Rung 4), and that thinness shapes the whole toolkit. There is very little "Express" to inspect — the interesting state lives in the middleware stack, the `req`/`res` objects, and the Node event loop underneath. So your instruments split into two families: ones that watch the **HTTP boundary** (what came in, what went out, in what order the middleware ran) and ones that watch the **runtime** (event loop lag, memory, CPU flame). A senior engineer knows the first family. A staff engineer reaches for the second the moment a symptom smells like "the framework is fine, the process isn't."

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `curl` / HTTPie | "What does the raw request/response actually look like — headers, status line, body?" | First move for any "the endpoint returns the wrong thing" report; reproduces without a browser's caching or CORS noise. |
| Browser DevTools → Network | "What is the *browser* actually sending, and is CORS/preflight the real story?" | When only the browser fails but `curl` succeeds — points at CORS, cookies, or client code, not the route. |
| `DEBUG=express:*` | "Which middleware and route layers matched, and in what order?" | Middleware ordering mysteries; a route that never fires; a 404 that should have matched. |
| Request logger (morgan) | "What is the live traffic — methods, paths, status codes, latency per request?" | Always-on. The baseline you read during an incident to see the shape of traffic. |
| Structured logger (pino / winston) | "What did *my* code decide at each step, with request correlation?" | Business-logic branches, auth decisions, the `req.requestId` trail across middleware. |
| supertest | "Does this route behave correctly through the full middleware stack, without a socket?" | Reproducing a bug as a failing test; guarding middleware order and error paths in CI. |
| APM (OpenTelemetry / Sentry / Datadog / New Relic) | "Where does wall-clock time go across the request, and which errors fire in prod?" | Production latency and error-rate questions you cannot reproduce locally. |
| Load generator (autocannon / k6 / wrk) | "How does this hold up under concurrency, and where does it break?" | Before a launch; to reproduce a throughput ceiling; to prove a fix moved the number. |
| Node inspector (`node --inspect`) | "What is the actual state at this line — variables, call stack, async chain?" | A logic bug you can reproduce locally but can't reason out from logs. |
| CPU profiler / flamegraph (clinic, 0x, `--prof`) | "What is burning CPU or blocking the event loop?" | The process is pegged, p99 latency is bad, and the DB is *not* the bottleneck. |

---

## Core tools, deeply

### `curl` / HTTPie — the ground truth at the HTTP boundary

**What it is:** a command-line HTTP client that shows you the unvarnished request and response — status line, every header, the exact body bytes.

**How a staff engineer actually uses it:** not to "hit an endpoint," but to *strip away every other variable*. A bug report says "the app shows stale data." Before touching code, you replay the exact request with `curl`, look at the response headers, and settle three questions at once: is the server actually returning stale data, or is a `Cache-Control` header letting the browser serve it? Is the status even 200? Are you being redirected? The browser lies to you through caching, service workers, and CORS; `curl` does not. You keep a scratch file of the exact reproducing commands so anyone can re-run them.

**One power move:** send a request with a deliberately wrong or missing `Content-Type` against a JSON endpoint. Because `express.json()` only parses bodies whose content-type matches (concepts.md, Rung 5), you'll instantly see whether an empty `req.body` is a parser-config problem versus a validation problem — a distinction that eats hours when you only test through a well-behaved frontend.

**Blind spot:** it tells you nothing about *why* the server chose that response. It sees the boundary, not the middleware chain behind it. A correct-looking 404 from `curl` doesn't tell you whether no route matched or a middleware short-circuited — for that you need `DEBUG` or logs.

### `DEBUG=express:*` — the middleware x-ray

**What it is:** Express is instrumented with the `debug` module. Setting the `DEBUG` environment variable to the Express namespaces makes it print, to stderr, which routers, layers, and routes it evaluates for each request.

**How a staff engineer actually uses it:** to resolve the single most common Express confusion — *ordering* (concepts.md, Rung 3). When a middleware "isn't running" or a route "isn't matching," you don't guess. You turn on the Express debug namespaces locally, send the one failing request, and read the trace of which layers were consulted and in what sequence. It makes the invisible pipeline visible: you see the mount path matching, the layer being skipped, the route that swallowed the request before yours.

**One power move:** pair it with a single `curl` of the failing path so the trace is uncluttered by other traffic. The layer-by-layer output next to the known input turns "why doesn't my auth middleware fire on this route" from speculation into a two-line reading.

**Blind spot:** it shows framework-internal matching, not your code's decisions. Once control is inside *your* handler, Express's debug output goes quiet — from there you're on your own logger. And it's a firehose in production; it's a local/diagnostic tool, not something you leave on.

### Request logging (morgan) vs structured logging (pino / winston)

**What they are:** morgan is HTTP-request-line middleware — one log line per request with method, path, status, and response time. pino and winston are general structured loggers for your own application events, emitting JSON you can query.

**How a staff engineer actually uses them — as two different instruments:** morgan is your *traffic monitor*: during an incident it's the first thing you read, because the shape of the traffic (a flood of 499s, a spike of 401s, latencies climbing) frames everything else. pino/winston is your *decision trail*: you attach a request id early in the pipeline (concepts.md, Rung 3 — data on `req`) and log business branches against it, so one request's journey across many middleware can be reconstructed by filtering on that id. The staff move is refusing to conflate them — HTTP access logs and application logs answer different questions, and mixing them produces noise that's useless in both roles.

**One power move:** generate a request id in the first middleware and put it on both the log context *and* a response header. Now a user or a downstream service can hand you the id from a failed request, and you pull its entire server-side story in one query — no "can you reproduce it?" round trip.

**Blind spot:** logs only contain what you decided to log. They are blind to the code paths you didn't instrument, and blind to time spent *between* log statements. A gap of 800ms between two log lines tells you *something* was slow, not *what* — that's where a profiler starts.

### supertest — the full-stack test without a socket

**What it is:** a test client that drives your exported Express `app` through the entire middleware stack in-process, without binding a real port (concepts.md, Rung 9). It works because you separated the `app` object from the `app.listen` bootstrap (Rung 8).

**How a staff engineer actually uses it:** as the *reproduction harness* for HTTP-layer bugs, not just as a happy-path test. When a bug involves middleware ordering, an auth gate, or a validation rejection, you write a supertest case that fails the way production fails — the failing test is the bug report made executable. Fix it, the test goes green, and the test stays as the regression guard. This is faster and more honest than clicking through a UI, and it exercises the real stack (unlike a unit test that mocks Express away).

**One power move:** assert the *error and edge paths* — the 401, the 400 with its field-error list, the 403 for the wrong role — not just the 200. Middleware-ordering bugs and auth leaks hide almost exclusively on the non-happy paths, which is exactly where hand-testing gets lazy.

**Blind spot:** it runs in one process with a test config. It cannot catch anything that only emerges under real concurrency, real network timing, or production configuration — TLS/proxy trust, real CORS preflights from a browser, connection-pool exhaustion. Green supertest is necessary, not sufficient.

### APM — the production truth you can't reproduce

**What it is:** application performance monitoring (OpenTelemetry as the vendor-neutral instrumentation standard; Sentry, Datadog, New Relic as backends) that traces requests through your service and captures errors with context.

**How a staff engineer actually uses it:** to answer questions that only exist in production — "p99 latency doubled at 2pm, on which route and in which downstream call?" APM breaks a request's wall-clock time into spans (middleware, DB query, external API) so you can see *where* the time actually goes rather than guessing. For errors, it captures the stack, the request context, and the frequency — turning "a user says it sometimes fails" into "this throws on 0.3% of requests, always with this input shape."

**One power move:** propagate the same request-id/trace-id you put in your logs into the APM trace. Then a spike on the latency dashboard links directly to the exact log lines for the slow requests — you jump from "something is slow" to "these specific requests are slow, and here's what they logged" without a reproduction step.

**Blind spot:** APM shows *where* time and errors accumulate, not *why* at the line level. It'll tell you a handler spends 400ms on CPU; it won't tell you which function is hot. And auto-instrumentation can miss your own tight loops. For line-level CPU truth you need a profiler.

### Load generators (autocannon / k6 / wrk) and profilers (clinic / 0x / `--prof`)

**What they are:** load generators fire concurrent requests and report throughput and latency distribution; profilers sample the running process to show where CPU is spent (often as a flamegraph) and whether the event loop is being blocked.

**How a staff engineer actually uses them — together:** you never profile in a vacuum. You put the service under representative load with a generator, *then* attach a profiler, because CPU hotspots and event-loop stalls only appear under concurrency. The flamegraph answers the question logs and APM can't: which synchronous function is monopolizing the single-threaded event loop (concepts.md, Rung 10 — not blocking the loop). A wide bar deep in a JSON-serialization or crypto call is the smoking gun for a latency ceiling that no amount of "add more routes carefully" will fix.

**One power move:** capture a flamegraph of the *baseline* before you change anything, then again after your fix, under the identical load profile. The before/after pair is how you prove — to yourself and to reviewers — that the optimization moved the real number and didn't just feel faster.

**Blind spot:** synthetic load is a model, not reality. It uses the request mix *you* chose; the production mix that actually hurts you may be one you didn't script. Profilers also add overhead and can shift timing (a mild heisenbug risk — see [debug.md](./debug.md)). Numbers from a profiled run are directional, not absolute.

---

## Choosing under pressure

**"The endpoint returns the wrong body or status."** Start with `curl` — establish ground truth at the boundary before anything else, so you know whether you're chasing a server bug, a cache header, or a client. Then `DEBUG=express:*` if it's a "which middleware/route ran" question, or your structured logs if it's a "what did my code decide" question.

**"It works in `curl` but fails in the browser."** Go straight to DevTools → Network. This is almost always CORS, a preflight, cookies, or client-side code (concepts.md, Rung 9) — none of which `curl` exercises. Reading the failing request/preflight in the Network tab resolves it faster than any server-side digging.

**"Latency is bad in production and I can't reproduce it."** Lead with APM to localize *which* route and *which* span is slow. If the slow span is a downstream DB/API call, the framework is innocent — go there. If the slow span is CPU inside your process, escalate to a load generator plus a flamegraph to find the hot function.

**"A route intermittently 500s and the logs are thin."** Write the failing case as a supertest reproduction first — if you can pin it down in-process, you've made it deterministic and cheap to fix. If it *only* happens in prod, lean on APM's captured error context (the request shape that triggers it) and add targeted logging around the suspect branch before the next occurrence.

---

## Setup that pays rent

The incident is not the time to add logging. Instrument the boring path *before* it's on fire:

- **A request id on every request, from the first middleware.** Put it on the log context and on a response header. Nearly every fast diagnosis above depends on being able to follow one request end-to-end; retrofitting correlation mid-incident is miserable.
- **Structured logging wired from day one**, with a level you can raise in production without a deploy. If your only knob is "redeploy with more logs," you've already lost the first hour of every incident.
- **The `app` exported separately from `app.listen`** (concepts.md, Rung 8). This one architectural choice is what makes supertest possible at all — without it your fastest reproduction harness doesn't exist.
- **A centralized error-handling middleware** (concepts.md, Rung 6) that logs full server-side detail while returning a safe client shape. It's both a security control and your single best source of error context when APM isn't in the picture.
- **APM/tracing installed and quiet in production**, with trace-ids that match your log request-ids. Standing it up during an outage means you learn nothing about the outage you're in.
- **A committed load-test script and a baseline flamegraph** for your hottest routes. When someone claims "the last deploy made it slower," a saved baseline turns an argument into a measurement.

---

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook that puts these instruments to work.
- [concepts.md](./concepts.md) — the concepts ladder these tools operate on.
- [../nodejs/_index.md](../nodejs/_index.md) — the runtime underneath; event loop, streams, process lifecycle.
- [../backend-performance/_index.md](../backend-performance/_index.md) — profiling and latency work beyond the framework layer.
- [../incident-response/_index.md](../incident-response/_index.md) — the operational frame around mitigate-first decisions.
