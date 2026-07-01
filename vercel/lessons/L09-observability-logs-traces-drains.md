# Observability: Logs, Traces, Insights, and Drains
> **Seeing the inside of a running deployment**: query logs, follow a request through a distributed trace, capture real-user Web Vitals, and route all of it to the external sink your team already uses.

**Tier:** Expert  ·  **Lesson handle:** Diagnose a real latency or error problem using runtime logs and traces, capture Web Vitals via Speed Insights, and configure a drain to export observability data to an external sink — explaining how a log entry links to its trace.

---

## Intuition

Imagine you manage a large airport and planes are the requests passing through your system. The departures board is your logs — it tells you which flights left, when, and whether they landed. The air traffic control radar is your distributed traces — it shows each plane's full path, handoffs between towers, and exactly where a delay appeared. The passenger satisfaction survey is your Speed Insights — it captures how the experience felt from the seat, not the cockpit. And Drains are the telemetry feeds you pipe out to a central airline operations center that aggregates data from every airport in your network.

Any one of these in isolation gives you a partial picture. A departure board entry that says "flight delayed" tells you something went wrong but not where. The radar trace shows the full journey. Without the survey you never know whether a 200ms taxi delay actually bothered anyone. Without the central ops center each airport is flying blind relative to the network. Vercel's observability surface gives you all four layers. This lesson teaches you to use them together and, critically, to route them out of Vercel's walled garden into the enterprise observability stack that your SRE team actually lives in.

---

## What's actually happening

### The four observability layers

Vercel's observability offering decomposes into four distinct subsystems. They are related but not the same thing.

**Runtime logs** are the raw text stream your functions emit: every `console.log`, every unhandled exception, every request/response record Vercel captures automatically. They arrive in near-real-time in the dashboard and are queryable through a structured filter interface. As of mid-2025, teams on Pro or Enterprise with **Observability Plus** enabled have 30 days of retention and can view up to 14 consecutive days within that window. Without Observability Plus the default window is much shorter — check current docs for exact figures because this has changed across plan generations.

Build logs live separately. They are captured during the build phase and accessible from the deployment tile in the dashboard. They are not streamed into the runtime log view.

**Distributed traces** are the mechanism that links causally related work across service boundaries. When a browser request hits an Edge Network node, triggers a Vercel Function, which calls an upstream database or third-party API, each hop is a *span*. The collection of spans sharing a *traceId* is the *trace*. Vercel auto-instruments the infrastructure layer; your application code opts into the same trace by initializing `@vercel/otel` in an `instrumentation.ts` file. When a request is traced, Vercel enriches the corresponding log lines with `traceId` and `spanId` fields. This is the key link: from a log line showing an error you can pivot directly into the trace that shows you which span introduced the latency or threw the exception.

Under the hood, Vercel's tracing implementation is **OpenTelemetry-native**. Spans follow the OTLP wire format. This matters because it means you do not need a custom exporter — any OTLP/HTTP-compatible backend can receive them.

**Speed Insights** is real-user monitoring (RUM) for the browser-side performance story. It collects the three Core Web Vitals:

- **LCP (Largest Contentful Paint)** — how long until the main content renders. Good: under 2.5 seconds.
- **INP (Interaction to Next Paint)** — how quickly the page responds to user interaction. Good: under 200 milliseconds.
- **CLS (Cumulative Layout Shift)** — how much the layout jumps around unexpectedly. Good: 0.1 or lower.

These numbers are captured in actual user browsers, not synthetic lab tests. The `@vercel/speed-insights` package injects a small script that fires a beacon back to Vercel when a page load concludes. Crucially, it reports at the **p75** — the 75th percentile of real users — which is the same threshold Google uses for CWV ranking signals. You are measuring what Google measures.

**Web Analytics** is the fourth layer: privacy-first page-view and referrer analytics. It does not use cookies or fingerprinting. It counts visitors, top paths, referrers, and rough location/device breakdowns without requiring a consent banner. It is distinct from Speed Insights (performance) — they can both be enabled simultaneously.

### The Observability dashboard

The project-level Observability dashboard in the Vercel UI surfaces pre-built and queryable views across traffic, function invocations, error rates, cache behavior, and bandwidth. You can write custom queries to filter by route pattern, HTTP method, status code, cache outcome, and more. The filter syntax in the Runtime Logs search bar parses structured pills — typing `level:error` or `status:500` converts into a removable filter chip, making iterative narrowing fast. A Vercel Request ID in a log line becomes a direct filter when you click it.

The **Vercel Functions tab** shows invocation count and error rate per function. The **Edge Requests tab** breaks down traffic by route across the global network, including per-region data and cache hit ratios. These views are the starting point for any performance investigation before you reach for a trace.

### Drains: escaping the walled garden

Vercel's native UI is designed for individuals and small teams. The moment you have an SRE team, an enterprise observability contract with Datadog or Grafana, or a compliance requirement for centralized log storage, you need to get data *out*. That is what **Drains** do.

A Drain is a configured export pipeline. As of September 2025, Vercel unified what were previously separate "log drains" under a single **Drains** surface that supports four data types:

1. **Logs** — runtime, build, and static logs from all deployments
2. **Traces** — distributed trace data in OTLP format
3. **Speed Insights** — Web Vitals metrics
4. **Web Analytics** — page view events

Each drain sends data to either a **custom HTTP endpoint** you control (Vercel POSTs HTTPS, expects a `200 OK`) or a **native integration** from the Vercel Marketplace (Datadog, Honeycomb, Grafana, New Relic, Logflare, Dash0, Statsig, and others). For custom HTTP endpoints you can add authentication headers — Bearer tokens or API keys — as custom headers on the drain configuration.

Trace drains send OTLP/HTTP payloads to your endpoint on port 4318 at `/v1/traces`. This plugs directly into Datadog APM, Honeycomb, Grafana Tempo, or any OTLP-native backend.

**Sampling rules** let you control what fraction of trace data each drain forwards. At high traffic volumes you typically do not want to export every span; sampling rules let you balance observability depth against egress cost.

Drains are available on Pro and Enterprise plans. Data exported via Drains is billed per GB of egress — check current pricing docs for the exact rate as it can change.

### How a log entry links to its trace

This is worth stating explicitly because it is the mechanism that makes Vercel's observability actually useful rather than a collection of disconnected dashboards.

When a request is processed by a traced function, Vercel injects `traceId` and `spanId` into every log line emitted during that request's lifetime. The `traceId` is the stable identifier for the entire end-to-end request across all services. The `spanId` identifies which specific unit of work (span) that log line belongs to.

So the workflow looks like this:

1. You see a log line with `level:error` and a `traceId`.
2. You click the `traceId` or paste it into the trace viewer.
3. The trace shows every span in the request: Edge middleware, function cold start, database call, third-party fetch. Each span has its own duration.
4. You find the span with the 2.3-second duration. That is your database call that didn't have a query timeout.

Without `traceId` correlation you are reading a log line in isolation and guessing. With it you have a causal chain.

If you are exporting via a Log Drain with OTel support, those same `traceId`/`spanId` fields appear in the log payload and your external backend can correlate them against the trace data exported by your Trace Drain — giving you the same jump-to-trace experience in Datadog, Honeycomb, or Grafana as you get natively in Vercel's UI.

---

## The workflow (copy this)

### Phase 1: Set up runtime log access and filters

1. Open your project in the Vercel dashboard. Navigate to **Observability → Logs** in the left sidebar.
2. Confirm you are on the **Runtime** tab (not Build). You should see a live stream of log lines.
3. In the search bar, type `level:error` and press Enter. This filters to error and fatal level logs only. Observe that the input converts to a pill filter you can remove.
4. Add a second filter: `status:500`. Now you are seeing only requests that resulted in a 5xx and emitted an error log.
5. Click any log line to expand it. Note the fields: timestamp, deployment ID, region, request path, status, duration — and, if tracing is enabled, `traceId` and `spanId`.
6. Copy a `traceId` from an error line. Keep it for Phase 2.

### Phase 2: Enable tracing and follow a request end-to-end

1. Install the OTel package:
   ```bash
   npm install @vercel/otel
   ```

2. Create `instrumentation.ts` in your project root (or in `src/` if you are using Next.js with a `src` directory):
   ```typescript
   import { registerOTel } from '@vercel/otel';

   export function register() {
     registerOTel({ serviceName: 'my-app' });
   }
   ```
   For Next.js, also add to `next.config.ts`:
   ```typescript
   experimental: {
     instrumentationHook: true,
   }
   ```

3. Deploy the change. Then trigger a real request (or wait for organic traffic).

4. Return to **Observability → Logs**, filter to an error log line, expand it, and click the `traceId`. This opens the trace view showing every span.

5. Look for spans with anomalous duration (the wide bars). That is where your time is going.

6. Add a custom span to pinpoint a specific operation in your code:
   ```typescript
   import { trace } from '@opentelemetry/api';

   const tracer = trace.getTracer('my-app');

   export async function GET(request: Request) {
     return tracer.startActiveSpan('fetch-user-data', async (span) => {
       try {
         const user = await db.user.findUnique({ where: { id: userId } });
         span.setAttribute('user.found', !!user);
         return Response.json(user);
       } finally {
         span.end();
       }
     });
   }
   ```

7. Redeploy. Your custom span now appears in the trace waterfall alongside Vercel's auto-instrumented spans.

### Phase 3: Enable Speed Insights for real-user Web Vitals

1. Install the package:
   ```bash
   npm install @vercel/speed-insights
   ```

2. Add the component to your app root. For Next.js App Router (`app/layout.tsx`):
   ```tsx
   import { SpeedInsights } from '@vercel/speed-insights/next';

   export default function RootLayout({ children }: { children: React.ReactNode }) {
     return (
       <html>
         <body>
           {children}
           <SpeedInsights />
         </body>
       </html>
     );
   }
   ```
   For other frameworks, import from `@vercel/speed-insights` (not the `/next` sub-path).

3. Deploy. Navigate to **Observability → Speed Insights** in the dashboard.

4. After a few page loads (real or synthetic), you will see LCP, INP, and CLS scores by page, broken down by device type and percentile. The p75 column is the number that matters for Google's ranking signals.

5. Sort by LCP descending to find your slowest pages. Click into a page to see per-route breakdown.

### Phase 4: Configure a Drain to export to an external sink

1. In the Vercel dashboard, navigate to **Settings → Drains** (at the team or project level).

2. Click **Add Drain**.

3. Choose **Custom HTTP Endpoint** (or pick a Marketplace integration if you use Datadog, Honeycomb, etc. — those handle configuration automatically).

4. For a custom endpoint:
   - **Delivery URL**: your receiver, e.g. `https://logs.mycompany.com/vercel`
   - **Data types**: select **Logs** for now. You can add Traces, Speed Insights, Analytics later.
   - **Headers**: add an `Authorization: Bearer <your-token>` header so your receiver can authenticate Vercel's POSTs.
   - **Sampling** (for Trace drains): set an appropriate rate — 100% for low-traffic apps, lower for high-volume production.

5. Save. Vercel immediately begins POSTing log payloads to your endpoint as logs arrive.

6. To add a Trace Drain to an OTLP backend (e.g. Grafana Tempo):
   - Add a second drain, data type **Traces**.
   - Delivery URL: your OTLP/HTTP collector endpoint, typically on port 4318 path `/v1/traces`.
   - Vercel will send OTLP protobuf payloads. Your collector ingests them as standard OTel spans.

7. Verify delivery: trigger a request to your app, wait ~30 seconds, and confirm the log/trace appears in your external sink.

---

## Produce the artifact

### Instrumentation file (`instrumentation.ts`)

```typescript
import { registerOTel } from '@vercel/otel';

export function register() {
  registerOTel({
    serviceName: process.env.OTEL_SERVICE_NAME ?? 'my-app',
  });
}
```

### Speed Insights integration (`app/layout.tsx`, Next.js App Router)

```tsx
import { SpeedInsights } from '@vercel/speed-insights/next';
import { Analytics } from '@vercel/analytics/next'; // optional: Web Analytics

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        {children}
        <SpeedInsights />
        <Analytics />
      </body>
    </html>
  );
}
```

### Custom span with attribute tagging

```typescript
import { trace, SpanStatusCode } from '@opentelemetry/api';

const tracer = trace.getTracer('api-handler');

export async function processOrder(orderId: string) {
  return tracer.startActiveSpan('process-order', async (span) => {
    span.setAttribute('order.id', orderId);
    try {
      const result = await db.order.update({
        where: { id: orderId },
        data: { status: 'processing' },
      });
      span.setAttribute('order.status', result.status);
      return result;
    } catch (err) {
      span.setStatus({ code: SpanStatusCode.ERROR, message: String(err) });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

### Drain receiver (minimal Express example)

```typescript
import express from 'express';

const app = express();
app.use(express.json({ limit: '10mb' }));

app.post('/vercel-logs', (req, res) => {
  const token = req.headers['authorization']?.split(' ')[1];
  if (token !== process.env.DRAIN_SECRET) {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  const entries = req.body; // Array of Vercel log objects
  for (const entry of entries) {
    // entry.message, entry.level, entry.traceId, entry.spanId, entry.deploymentId, etc.
    console.log(JSON.stringify(entry));
    // Forward to your storage system: Elasticsearch, Loki, S3, etc.
  }

  res.status(200).json({ ok: true });
});

app.listen(3001);
```

### Drain configuration checklist

```
Drain name:          vercel-logs-to-<sink>
Endpoint:            https://logs.mycompany.com/vercel
Data types selected: [ ] Logs  [ ] Traces  [ ] Speed Insights  [ ] Web Analytics
Auth header:         Authorization: Bearer <token>
Sampling rate:       100% (adjust downward for trace drains at scale)
Environment:         Production (optionally also Preview)
Verified:            trigger a request → confirm payload arrives at sink
```

---

## Pitfalls

**Pitfall: You added `@vercel/otel` but logs still have no `traceId`.**
The instrumentation hook must be activated in your framework config. In Next.js, `experimental.instrumentationHook: true` must be set in `next.config.ts`. Without it, the `instrumentation.ts` file is never executed and OTel is never initialized. After enabling the flag, redeploy and confirm the hook fires by adding a `console.log('OTel registered')` inside `register()`.

**Pitfall: Your trace drain is sending data but Grafana/Honeycomb shows nothing.**
Most OTLP backends expect the Content-Type `application/x-protobuf` and the path `/v1/traces`. Double-check that your drain's delivery URL includes the full path, not just the host. Also confirm your collector is listening on the right port — OTLP/HTTP defaults to 4318 for HTTP (not 4317 which is gRPC).

**Pitfall: Speed Insights shows data for production but not preview.**
By default Speed Insights tracks all deployed environments when enabled, but check that you have not accidentally scoped the package initialization to `NODE_ENV === 'production'`. The `<SpeedInsights />` component should be unconditional unless you have a specific reason to exclude previews.

**Pitfall: Log drain receiver keeps getting retried.**
Vercel retries drain POSTs if your endpoint does not return a `200 OK` within a reasonable timeout. If your receiver is slow (because it is synchronously writing to a database), it will get hammered with retries. Fix: respond `200 OK` immediately, then process the payload asynchronously. Queue it to a background worker or write to a fast buffer (Redis, SQS) before doing anything slow.

**Pitfall: You are exporting all trace data and your drain bill is large.**
At high traffic volumes, 100% trace sampling produces a lot of egress. Set a sampling rate on trace drains — 10% or 1% is often sufficient for performance baselines; reserve 100% for debug periods or low-traffic services. Sampling rules are configured per-drain in the Vercel dashboard. Head-based sampling (deciding at the root span) is simpler; tail-based sampling (deciding after you see the full trace) requires a collector in the middle.

**Pitfall: Build logs appear in runtime log searches.**
Build logs and runtime logs are separate. Build logs live on the deployment detail page, not in the runtime log stream. If you are searching runtime logs for a build-time error, you will not find it. Navigate to the deployment tile and open the build log there.

**Pitfall: Observability Plus is not enabled for your team, retention is shorter than expected.**
For Pro teams created before April 3, 2026, Observability Plus is not automatically enabled — you must opt in through Settings. Teams created or upgraded after that date have it on by default. The difference in retention is significant. Check your team settings before assuming you have 30-day retention.

**Pitfall: `traceId` appears in the log but clicking it does nothing.**
The Vercel UI's trace pivot only works if the trace was exported through Vercel's own tracing infrastructure. If your function emits a custom `traceId` to `console.log` as plain text (rather than through OTel context propagation), Vercel does not recognize it as a trace correlation field. Use `@vercel/otel`; do not hand-roll trace ID logging.

---

## Terms used

**Runtime logs** — The stream of log output emitted by Vercel Functions and captured by the platform during request execution. Includes console output, unhandled errors, and platform-level request metadata.

**Build logs** — Log output from the build phase (the npm run build step). Separate from runtime logs; accessed from the deployment tile.

**Distributed trace** — A record of a request's journey across multiple services or components, composed of causally linked spans sharing a common `traceId`.

**Span** — A single named, timed unit of work within a trace. A trace is a tree of spans.

**traceId** — A 128-bit identifier shared by every span in one end-to-end request. The field that links a log line to its trace.

**spanId** — A 64-bit identifier for a specific span. The field that links a log line to the exact unit of work that emitted it.

**OpenTelemetry (OTel)** — The open-source observability framework that standardizes how traces, metrics, and logs are collected and exported. Vercel's tracing is OTel-native.

**OTLP (OpenTelemetry Protocol)** — The wire format used to export OTel data. OTLP/HTTP uses port 4318; OTLP/gRPC uses 4317. Vercel's trace drains produce OTLP.

**`@vercel/otel`** — Vercel's thin wrapper over the OpenTelemetry SDK. Initializes the tracer, wires up Vercel-specific context propagation, and reduces boilerplate.

**instrumentation.ts** — A special file recognized by Next.js (and other supported frameworks) that runs once per cold start on the server side, used to initialize OTel.

**Speed Insights** — Vercel's real-user monitoring product. Collects Core Web Vitals (LCP, INP, CLS) from real browsers via the `@vercel/speed-insights` package.

**Core Web Vitals (CWV)** — Google's three browser performance metrics: Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS). The p75 of these across real users is what matters for SEO and UX.

**p75** — The 75th percentile. 75% of users experience this value or better. The threshold Google uses for CWV assessment.

**Web Analytics** — Vercel's cookie-free, privacy-first page-view analytics. Counts visits, referrers, and demographics without requiring a consent banner.

**Drains** — Vercel's export mechanism that streams observability data (logs, traces, Speed Insights, Web Analytics) to an external HTTP endpoint or Marketplace integration.

**Log Drain** — A drain configured for the Logs data type. Renamed from "log drain" to "drain" in September 2025 when the system was unified to support all four data types.

**Trace Drain** — A drain configured for the Traces data type. Sends OTLP/HTTP payloads to an external OTLP backend.

**Sampling rule** — A configuration on a trace drain that controls what fraction of spans are exported. Used to manage egress cost at high traffic volumes.

**Observability Plus** — A Vercel add-on (available on Pro and Enterprise) that extends log retention to 30 days and unlocks more granular data exploration. Enabled by default for teams on Pro created or upgraded after April 3, 2026.

**Head-based sampling** — A sampling strategy that decides whether to record a trace at the start (root span). Simple to implement; the decision is made before you know whether the trace will be interesting.

**Tail-based sampling** — A sampling strategy that defers the recording decision until the trace is complete, allowing you to always capture traces with errors or high latency. Requires a collector tier between your app and the export backend.

---

## Going deeper

This lesson covered the full observability surface: runtime logs with structured filters, distributed traces linked by `traceId`/`spanId`, Speed Insights for real-user Web Vitals, Web Analytics for privacy-first traffic data, and Drains for exporting everything to your existing enterprise stack. The key insight is that these layers are designed to be used together — a log anomaly becomes a pivot to a trace; a slow p75 LCP becomes a search for slow Edge Function responses; everything drains out to a system that aggregates signal from your whole infrastructure, not just Vercel.

**What to study next:** The topics in this lesson — compute cost, egress cost for drains, log retention tiers, sampling trade-offs — all feed directly into the final rung. Rung 10 takes every system you have learned (static vs. functions, CDN, ISR, config, domains, observability) and asks the hard question: given what you now know about costs, limits, and operational complexity, when does Vercel's model actually make sense — and when does it not? Build-vs-buy reasoning with specifics rather than vibes.
