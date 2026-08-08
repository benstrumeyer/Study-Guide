# Performance Tracing: Transactions, Spans, and Distributed Traces

> **Tracing turns "the app feels slow" into "this one DB span is 800ms"**: Instrument a frontend+backend pair, propagate the trace across the network boundary, add a custom span around a slow operation, and read the resulting waterfall to name the culprit.

**Tier:** Advanced  ·  **Lesson handle:** Enable tracing on a frontend+backend pair, propagate the trace across the network boundary, add one custom span around a slow operation, and read the resulting waterfall to name the single span responsible for most of a request's latency.

---

## Intuition

Imagine you run a restaurant and a table complains the food arrived cold after forty-five minutes. You know *something* went wrong, but you have no idea where the time was lost. Was it the host seating the table late? The server forgetting to submit the order? The kitchen queue backed up? The runner leaving plates under the heat lamp?

Error monitoring is like reviewing the incident report: you know the final outcome was bad. Tracing is like having a stopwatch on every person in that chain — you can reconstruct the exact sequence and see that the kitchen queue was 38 of those 45 minutes.

In software, a **trace** is that stopwatch record for a single request as it crosses every service. It is a tree of timed operations. The root of the tree is called a **transaction** (or root span, in modern Sentry). Each branch and leaf is a **span** — a named, timed chunk of work with a start time, an end time, and whatever attributes you attached to it. When the request crosses a network boundary — say, a React app calling a Node.js API — the trace tree extends across that boundary as long as you pass the right headers. Both sides end up as branches of the same tree, so the waterfall shows the full story end-to-end.

The key insight: **spans nest by parent-child relationship, not by service**. A frontend page-load span can have a child HTTP-request span, which has a child server-middleware span, which has a child database-query span. The nesting is hierarchical work, not deployment topology.

---

## What's Actually Happening

### The transaction as root span

In Sentry's current SDK (v8 and later), the concept of a "transaction" and the concept of a "span" are unified. Every trace begins with a **root span** — historically called a transaction — that represents one complete unit of work from the user's perspective: a page load, an HTTP request handled by a server, a background job execution, or a user interaction. The root span is what shows up as a row in Sentry's Performance view. All other spans are descendants of this root.

When you set `tracesSampleRate`, you are deciding what fraction of root spans to record. Child spans are only captured when their root span is sampled — you can't sample a child span independently of its root.

### Automatic vs. custom spans

The Sentry SDK ships **automatic instrumentation** for common operations. For browser JavaScript (`browserTracingIntegration`), the SDK auto-creates root spans for page loads and navigation events, and child spans for `fetch`/`XHR` calls, resource loads, and (in some frameworks) component renders. For Node.js, auto-instrumentation covers incoming HTTP requests, outgoing HTTP calls, database queries (via ORM or driver integrations), and framework middleware. You get useful traces just by enabling tracing — no manual code needed.

**Custom spans** are what you add when auto-instrumentation doesn't cover a specific operation you care about: a third-party API call, an expensive in-memory computation, a cache lookup, a file system operation. You wrap the code you want to measure in `Sentry.startSpan(...)` and everything inside becomes a child span of whatever span is currently active.

### The active span and implicit context

The SDK maintains an implicit "currently active span" on the current async context (using Node.js's `AsyncLocalStorage`, or a browser-equivalent). When you call `startSpan`, the new span automatically becomes a child of the current active span. You don't need to thread parent references through your call stack — the SDK does this for you. This means any span you start inside an `await` chain is correctly parented.

### Trace propagation across services

When the browser SDK makes a `fetch` call, it injects two HTTP headers onto the outgoing request:

- **`sentry-trace`**: carries the trace ID, the parent span ID, and the sampling decision. Format: `{traceId}-{spanId}-{sampled}`.
- **`baggage`**: carries dynamic sampling context (DSC) — metadata like the environment, release, and public key needed to make consistent sampling decisions downstream. This follows the W3C Baggage spec.

On the receiving server, the Sentry SDK reads these headers automatically. If they are present, the server-side root span is created as a **child** of the browser span that made the request. The result: both sides share the same trace ID and appear in the same waterfall. This is **distributed tracing** — the trace tree spans service boundaries.

If you use server-side rendering (SSR), Sentry supports injecting the server's trace context as `<meta>` tags into the initial HTML, which the browser SDK picks up on load, connecting the SSR pass and the client-side hydration into one trace.

```mermaid
sequenceDiagram
    participant Browser as Browser SDK
    participant API as Backend SDK

    Browser->>Browser: Start pageload root span
    Browser->>API: fetch() carrying sentry-trace and baggage headers
    API->>API: Read headers, start child root span
    API->>API: Auto-instrumented DB/HTTP spans run
    API-->>Browser: Response
    Browser->>Browser: End root span
    Note over Browser,API: Both sides share one trace ID, shown together in the waterfall
```
*The headers are what let a browser span and a server span be drawn as one tree instead of two unrelated traces.*

### How the waterfall works

The waterfall visualization in Sentry's Trace View displays every span in a trace as a horizontal bar on a shared time axis. The bars are indented by parent-child depth. You read it like a Gantt chart:

- **Horizontal position** tells you when the span started relative to the trace start.
- **Bar width** tells you the span's duration.
- **Vertical nesting** tells you the parent-child relationship.
- **Sequential gaps** between sibling spans show idle time — the request is waiting for something that isn't instrumented.
- **Overlapping siblings** indicate parallel work.

The largest bar in the waterfall is almost always the root span (it encompasses everything). The diagnostic question is: which direct child of the root consumes the most wall-clock time? Then descend: which grandchild consumes the most of *that* time? Keep drilling until you find the leaf span with the largest unexplained duration — that is the bottleneck.

### OpenTelemetry alignment

Sentry's v8 SDK is built on OpenTelemetry's data model. Spans have **attributes** (key-value pairs attached at creation or any time before the span ends) instead of the old "data" field. Span names follow the OTel semantic conventions for common operations (e.g., `http.client.request`, `db.query`). If your stack already emits OpenTelemetry traces, you can route them to Sentry via the OTLP endpoint rather than the Sentry SDK. The waterfall rendering is the same either way.

---

## The Workflow (copy this)

### Step 1: Enable tracing in your SDK configuration

**Frontend (React / vanilla browser JS):**

```js
// src/instrument.js  — loaded before your app
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: "https://<key>@<org>.ingest.sentry.io/<project>",
  integrations: [
    Sentry.browserTracingIntegration(),
  ],
  tracesSampleRate: 1.0,         // 100% while developing; lower in production
  tracePropagationTargets: [
    "localhost",
    /^https:\/\/api\.yourapp\.com/,   // your API origin(s)
  ],
});
```

`tracePropagationTargets` controls which outgoing requests get the `sentry-trace` and `baggage` headers injected. **Only add origins you control** — injecting trace headers onto third-party APIs leaks your trace IDs and can trigger CORS errors.

**Backend (Node.js / Express):**

```js
// instrument.js  — must be the very first import in your entry point
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: "https://<key>@<org>.ingest.sentry.io/<project>",
  tracesSampleRate: 1.0,
  integrations: [
    Sentry.httpIntegration(),          // auto-instruments incoming HTTP
    Sentry.expressIntegration(),       // auto-instruments Express middleware
    Sentry.prismaIntegration(),        // if you use Prisma
    // or postgresIntegration(), mongoIntegration(), etc.
  ],
});
```

```js
// app.js — after Sentry.init() has run
import express from "express";
import * as Sentry from "@sentry/node";

const app = express();
Sentry.setupExpressErrorHandler(app);   // captures unhandled errors as events
// your routes below
```

Important: `import "./instrument.js"` must be the **first line** of your server entry point. Sentry patches Node.js's HTTP module on init; importing your app logic before Sentry runs means some auto-instrumentation will be missed.

### Step 2: Verify automatic instrumentation is working

1. Run both services locally.
2. Navigate in the browser, trigger an API call.
3. In Sentry, go to **Performance** → look for a transaction named after your page route (e.g., `pageload /dashboard`) or your API endpoint (e.g., `GET /api/users`).
4. Click the transaction row → open the **Trace View** → verify you see spans from both the browser and the server in the same waterfall. If both sides share a trace ID, propagation is working.

### Step 3: Add a custom span around a slow operation

Use `Sentry.startSpan` to wrap the operation. The callback pattern guarantees the span ends even if the operation throws.

**Synchronous operation:**

```js
import * as Sentry from "@sentry/node";

function processImageSync(buffer) {
  return Sentry.startSpan(
    { name: "image.process", attributes: { "image.size_bytes": buffer.length } },
    () => {
      // your slow image-processing code here
      return doTheActualWork(buffer);
    }
  );
}
```

**Asynchronous operation:**

```js
async function fetchExternalPrices(productIds) {
  return Sentry.startSpan(
    {
      name: "pricing-service.fetch",
      attributes: {
        "pricing.product_count": productIds.length,
        "pricing.service": "vendor-api",
      },
    },
    async () => {
      const response = await fetch("https://vendor.example.com/prices", {
        method: "POST",
        body: JSON.stringify({ ids: productIds }),
      });
      return response.json();
    }
  );
}
```

The span's start time is when `startSpan` is called; its end time is when the callback returns (or throws). Duration is computed automatically.

**Adding attributes after the span starts** (when you don't know the value up front):

```js
async function runDatabaseQuery(sql, params) {
  return Sentry.startSpan({ name: "db.query" }, async (span) => {
    const result = await db.query(sql, params);
    span.setAttribute("db.rows_returned", result.rows.length);
    span.setAttribute("db.query", sql);
    return result;
  });
}
```

### Step 4: Add a custom span on the frontend

The same API works in the browser:

```js
import * as Sentry from "@sentry/react";

async function loadDashboard(userId) {
  return Sentry.startSpan(
    { name: "dashboard.load", attributes: { "user.id": userId } },
    async () => {
      const [profile, metrics] = await Promise.all([
        fetchProfile(userId),
        fetchMetrics(userId),
      ]);
      return { profile, metrics };
    }
  );
}
```

Because `fetchProfile` and `fetchMetrics` both call `fetch`, and `browserTracingIntegration` auto-instruments `fetch`, those HTTP calls will become child spans of `dashboard.load`. The waterfall will show them as two parallel bars nested under your custom span.

### Step 5: Read the waterfall

Open **Performance** → click a slow transaction → **Trace View** tab.

1. **Find the root span** at the top — its total duration is the wall-clock time the user experienced.
2. **Look for the widest child spans** directly under the root. One or two of these usually account for 80%+ of the total.
3. **Expand the widest child** and look at its children. Common findings:
   - A single `db.query` span that is 800ms — the query is missing an index.
   - Ten `http.client.request` spans to the same endpoint, sequential — an N+1 pattern.
   - A large gap *between* spans with nothing underneath — a code path that isn't instrumented yet.
4. **Hover a span** to see its attributes: the SQL text, the HTTP URL, the number of rows returned, whatever you attached.
5. **Note sequential vs. parallel siblings.** Sequential siblings that could be parallelized (two independent API calls made one-after-the-other) are easy wins.

### Step 6: Confirm the trace is distributed

In the Trace View, you should see spans labeled with their origin: browser spans and server spans appear together in the same tree. Look for:

- A `pageload` or `navigation` root span at the top (browser origin).
- Under it, an `http.client.request` span for your API call (browser origin, auto-instrumented).
- As a child of that: `GET /api/your-route` (server origin) — this is where the headers were received and the server-side trace was stitched in.
- Under the server span: any DB, cache, or outgoing HTTP spans the server auto-instrumented.

If you only see browser spans or only see server spans, propagation failed — see the Pitfalls section.

---

## Produce the Artifact

Here is a minimal working frontend+backend pair with one custom span each. Fill in your DSN, your API origin, and the operation you want to time.

**`frontend/src/instrument.js`**

```js
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: "___YOUR_DSN___",
  integrations: [Sentry.browserTracingIntegration()],
  tracesSampleRate: 1.0,
  tracePropagationTargets: ["localhost", /^https:\/\/api\.yourapp\.com/],
  environment: "development",
});
```

**`frontend/src/api.js`**

```js
import * as Sentry from "@sentry/react";

export async function loadDashboard(userId) {
  // This startSpan is optional — fetch is already auto-instrumented.
  // Add it when you want to group multiple fetches under one named span.
  return Sentry.startSpan(
    { name: "dashboard.load", attributes: { "user.id": userId } },
    async () => {
      const res = await fetch(`/api/dashboard?userId=${userId}`);
      return res.json();
    }
  );
}
```

**`backend/instrument.js`** (first import in entry point)

```js
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: "___YOUR_BACKEND_DSN___",  // can be the same project or a different one
  integrations: [
    Sentry.httpIntegration(),
    Sentry.expressIntegration(),
  ],
  tracesSampleRate: 1.0,
  environment: "development",
});
```

**`backend/routes/dashboard.js`**

```js
import * as Sentry from "@sentry/node";
import { db } from "../db.js";

export async function getDashboard(req, res) {
  const { userId } = req.query;

  const data = await Sentry.startSpan(
    {
      name: "dashboard.query",
      attributes: {
        "user.id": userId,
        "db.table": "events",
      },
    },
    async (span) => {
      // Replace with your real slow operation
      const rows = await db.query(
        "SELECT * FROM events WHERE user_id = $1 ORDER BY created_at DESC LIMIT 100",
        [userId]
      );
      span.setAttribute("db.rows_returned", rows.length);
      return rows;
    }
  );

  res.json({ events: data });
}
```

**What you should see in the waterfall after wiring this up:**

```
pageload /dashboard                              [1240ms total]
  └─ http.client.request GET /api/dashboard     [820ms]
       └─ GET /api/dashboard                    [810ms]   ← server picks up the trace
            └─ dashboard.query                  [780ms]   ← your custom span
                 └─ db.query SELECT ...         [760ms]   ← auto-instrumented by Prisma/pg
```

The culprit is obvious: 760ms in a single DB query. Fix the query, reload, see the waterfall change.

---

## Pitfalls

**Forgetting `tracePropagationTargets` on the frontend**

By default, the browser SDK does not inject `sentry-trace` and `baggage` headers onto *any* outgoing request. You must explicitly allow your API origin. If you forget, every API call appears as an isolated server-side transaction — you see the server span but it is not connected to the browser span that triggered it, and the waterfall is split across two unrelated traces.

Fix: add your API origin (or a regex matching it) to `tracePropagationTargets`. Test by checking the `sentry-trace` header in browser DevTools → Network tab on any API call.

---

**Importing your app before `instrument.js` on the server**

Node.js patches need to run at process startup before any modules that use the patched APIs are loaded. If you `import express from "express"` before `import "./instrument.js"`, the HTTP instrumentation may not fire for some requests.

Fix: `instrument.js` must be the first import. In ESM projects, use the `--import ./instrument.js` Node flag to force it to load before anything else.

---

**CORS errors caused by trace headers on third-party requests**

If your `tracePropagationTargets` is too broad (e.g., `[/.*/]`), Sentry will inject `sentry-trace` and `baggage` onto every outgoing fetch, including calls to third-party APIs. Those APIs will reject the request with a CORS preflight failure because the headers are unknown.

Fix: be specific. List only the origins you control.

---

**`startTransaction` (v7 API) vs. `startSpan` (v8 API)**

In Sentry SDK v7, the custom instrumentation API was `Sentry.startTransaction(...)` and you called `transaction.finish()` manually. In v8, this API was removed. The replacement is `Sentry.startSpan(...)`, which uses a callback and always ends the span — you can never forget to call `.finish()`. If you are copying code from older blog posts or Stack Overflow answers, check whether they use `startTransaction`; that code will not compile against v8.

---

**Sampling the frontend at 1.0 but the backend at 0.1**

If you sample 100% of browser spans but only 10% of server spans, Sentry cannot always stitch the two sides together. The browser span lands in Sentry, but the server transaction was dropped. The trace appears broken — you see the browser side but not the server work.

Fix for a connected frontend+backend: use the same `tracesSampleRate` on both sides, or implement a `tracesSampler` function (covered in L07) that honors the incoming sampling decision from the `sentry-trace` header instead of re-rolling the dice. The `sampled` flag in the header tells the downstream service whether the upstream already decided to record this trace.

---

**"I added custom spans but they don't show up"**

The most common cause: there is no active root span on the current async context when your custom span runs. This happens when code runs outside any request handler — for example, in a startup script, a cron job, or a module-level `await`. There is no parent to attach to, so the span has no trace and is dropped.

Fix: ensure your custom span runs inside an existing transaction. For background jobs, use `Sentry.startSpan` with `{ name: "cron.job-name" }` as a *top-level* call to create both the root span and your child span in one go. Or check whether `Sentry.getActiveSpan()` returns something before you call `startSpan` in library code.

---

**Reading the waterfall wrong: mistaking sequential for parallel**

In the waterfall, two spans that share the same vertical depth are siblings, but they may be sequential (one starts after the other ends) or parallel (they overlap). Parallel work is a win; sequential work that could be parallel is a fix opportunity. Before concluding that a span "caused" the latency, check whether it was actually on the critical path or whether it ran concurrently with something else.

---

## Terms Used

**Trace**
The complete record of a single request's journey through your system. A tree of spans sharing a common trace ID. Begins when the first root span is created and ends when the last span in the tree ends.

**Root span (transaction)**
The top-level span in a trace. Represents one end-to-end unit of work from the system's perspective — a page load, an HTTP request handled by a server, or a background job. Historically called a "transaction" in Sentry v7 and earlier; in v8 it is unified with the span model. The sampling decision is made at the root span level.

**Span**
A named, timed unit of work within a trace. Has a `name`, a `start_timestamp`, an `end_timestamp`, a `span_id`, a `parent_span_id`, and a set of `attributes`. Spans nest by parent-child relationship to form the trace tree.

**Automatic instrumentation**
Spans the SDK creates without any code changes from you — HTTP request/response cycles, database queries, framework middleware transitions. Enabled by adding the relevant integration (e.g., `browserTracingIntegration`, `httpIntegration`, `prismaIntegration`).

**Custom span**
A span you add explicitly by calling `Sentry.startSpan(...)` around code you want to time. Use this to measure business-logic operations that auto-instrumentation doesn't know about.

**`Sentry.startSpan(options, callback)`**
The primary v8 API for creating a custom span. Starts a span, runs the callback (sync or async) with the span as the active context, ends the span when the callback returns or throws, and returns the callback's return value. Never requires a manual `.end()` call.

**`span.setAttribute(key, value)`**
Attaches a key-value pair to a span after it has been started. Values can be strings, numbers, or booleans. Attributes make spans searchable and add context visible in the waterfall detail pane.

**Distributed trace**
A trace that spans multiple services or processes. The trace tree extends across network boundaries via HTTP headers (`sentry-trace` and `baggage`), allowing you to see frontend work and backend work in the same waterfall.

**`sentry-trace` header**
HTTP header injected by the browser (or upstream service) SDK onto outgoing requests. Contains the trace ID, parent span ID, and sampling decision. The downstream SDK reads this to attach its spans as children of the upstream span.

**`baggage` header**
HTTP header carrying Dynamic Sampling Context (DSC) — metadata needed for consistent sampling decisions across services. Follows the W3C Baggage spec. Travels alongside `sentry-trace`.

**`tracePropagationTargets`**
SDK configuration option that controls which outgoing HTTP request URLs receive the `sentry-trace` and `baggage` headers. Accepts strings (matched as substrings) or RegExps. Only set origins you control.

**`tracesSampleRate`**
A number from 0.0 to 1.0 controlling what fraction of root spans are recorded and sent to Sentry. A value of `0.1` means 10% of traces are recorded. Applies to root spans only; child spans follow the decision made by their root.

**Waterfall view**
Sentry's visualization of a trace. A horizontal bar chart where each bar is a span, aligned to a shared time axis, indented by parent-child depth. Reading the waterfall reveals which spans are on the critical path and which child is responsible for most of the root span's duration.

**Sampling decision propagation**
The mechanism by which the upstream service's sampling decision is communicated downstream via the `sentry-trace` header's `sampled` flag (1 = record, 0 = drop). Downstream SDKs should honor this rather than re-rolling the dice, keeping distributed traces whole.

**Dynamic Sampling Context (DSC)**
Metadata attached to a trace at its origin — environment, release, public key, etc. — and propagated in the `baggage` header. Sentry uses DSC to apply consistent server-side sampling rules and to associate trace data with the correct release.

**OpenTelemetry (OTel)**
A vendor-neutral observability standard that Sentry's v8 SDK is built on. Sentry spans follow OTel's span data model. If you already emit OTel traces, you can send them to Sentry via OTLP without the Sentry SDK.

---

## Going Deeper

**Read next:**
- [Sentry: Set Up Distributed Tracing (JavaScript)](https://docs.sentry.io/platforms/javascript/tracing/distributed-tracing/)
- [Sentry: Custom Instrumentation](https://docs.sentry.io/guides/custom-spans/)
- [Sentry: New Tracing APIs (v7→v8 migration)](https://docs.sentry.io/platforms/javascript/migration/v7-to-v8/v8-new-performance-api/)
- [Sentry: Trace View](https://docs.sentry.io/concepts/key-terms/tracing/trace-view/)
- [W3C Baggage spec](https://www.w3.org/TR/baggage/) — for understanding what `baggage` carries

**Experiment:** Find the slowest span in a real waterfall in your app. Add one `span.setAttribute` to it so that the next time it's slow, you have the data you need to diagnose it (e.g., the query SQL, the number of results, the user ID).

**Bridge to L07 — Sampling Strategy:**
You now know how to capture traces. The next question is which traces to capture. At any real traffic volume, `tracesSampleRate: 1.0` is unaffordable — you will exhaust your quota on uninteresting requests while missing the slow ones. L07 teaches you to design a sampling policy that spends your trace budget where it matters: high-value endpoints get higher rates, health checks get zero, and the `sampled` flag in `sentry-trace` ensures downstream services stay in sync with the upstream decision rather than fragmenting traces mid-flight.
