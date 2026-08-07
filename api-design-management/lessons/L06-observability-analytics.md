# Observability & analytics

> You cannot manage what you cannot see. Metrics tell you *something* is wrong, traces tell you *where*, logs tell you *exactly what* — and you need all three.

## Intuition

A car dashboard is metrics: the temperature gauge spikes and you know *something* is overheating, but not what. Popping the hood and following the coolant line is a trace: you walk the system hop by hop until you find the hot spot. The mechanic's diagnostic printout is logs: the precise event — "thermostat stuck closed at 14:32." Each view is useless for the others' job. The gauge can't tell you *which* part; the printout can't show you a trend. Observability is running all three at once.

## What's actually happening

The **three pillars**, and the exact question each answers:

```mermaid
flowchart LR
  M[Metrics: aggregate numbers over time] --> QM[how much / how often?]
  L[Logs: discrete timestamped events] --> QL[what happened in THIS event?]
  T[Traces: one request across all hops] --> QT[where did the time/failure go?]
```

```
Metrics : cheap aggregate numbers over time -> dashboards, alerts. Answers "how much/often."
          Blind to any single request's story.
Logs    : discrete timestamped events -> full detail. Answers "what happened HERE."
          Expensive at volume; no built-in trend view.
Traces  : one request followed across gateway->auth->service->DB -> answers "WHERE did
          the 400ms go." The only view that spans hops.
```

The **debugging loop** uses them in sequence:

```
Alert fires (a METRIC crosses a threshold)
   -> open the TRACE for a failing request -> it points at the slow/failing hop
   -> read the LOG line for that hop -> root cause
```

For a request-driven API the metric shortlist is the **RED method**:

```
Rate     -> requests per second (throughput)
Errors   -> failed requests per second (and error RATE as a fraction)
Duration -> latency DISTRIBUTION: p50, p95, p99 -- never just the mean.
            The mean hides the tail. p99 is where your worst-served users actually live;
            a 50ms mean with a 3s p99 means 1 in 100 users has a terrible time.
```

The glue that makes cross-hop debugging possible is a **correlation ID** (trace ID):

```mermaid
flowchart LR
  C[Client] -->|request| GW[Gateway: stamps trace-id abc123]
  GW -->|header trace-id abc123| S[Service]
  S -->|trace-id abc123| DB[(Database)]
  GW --> Search[every log + span carries abc123: one search returns the whole request]
  S --> Search
  DB --> Search
```

```
Gateway stamps each request with a unique trace-id (abc123) and passes it downstream in a
header. EVERY log line and trace span carries abc123. One search on abc123 returns every
record for that one request across every service. Without it: grep-and-pray.
```

**Distributed tracing** (OpenTelemetry is the standard) formalizes this: each hop emits a *span* sharing the trace ID, and the spans assemble into a waterfall showing which hop ate the latency.

```
trace abc123
  [ gateway            2ms  ]
     [ auth            5ms  ]
        [ service     40ms  ]
           [ db query 380ms ]   <- the culprit, obvious at a glance
```

The management layer adds a distinction pure operators miss:

```
API analytics (business): which CONSUMERS call which ENDPOINTS how often.
  -> capacity planning, deprecation tracking (L05), usage-based billing, product decisions.
Operational monitoring (health): error rates, latency, saturation.
  -> alerts, SLOs, incident response.
The gateway produces BOTH for free, because every request already passes through it.
```

Finally, **SLIs / SLOs / error budgets** turn all this into a management contract:

```
SLI (indicator) : a measured signal, e.g. fraction of requests served under 200ms.
SLO (objective) : the target, e.g. 99.9% under 200ms over 30 days.
Error budget    : 100% - SLO = the allowed failure. 99.9% -> 0.1% budget.
                  Spend it deliberately: ship risky changes while budget remains,
                  freeze changes when it's exhausted. Reliability becomes a NUMBER
                  a team manages, not a vibe.
```

## Walkthrough

Debugging "the dial results feel laggy" on your SSE stream:

1. **Metric**: alert on the results-stream RED — specifically p99 event-delivery latency crossing, say, 500ms. The alert tells you *something* is slow.
2. **Trace**: pull a slow request by its correlation ID; the span waterfall shows the delay is in the Postgres batch-write hop, not the SSE fan-out.
3. **Log**: the log line for that span shows the batch grew huge under load, so the write blocked. Root cause found — three views, one path.
4. **SLO**: define one for the path — "99% of dial updates delivered to subscribers within 300ms over 30 days." While the error budget holds, you can ship the new worm-aggregation algorithm; if a bad deploy burns the budget, you freeze and stabilize.
5. **Analytics**: separately, per-session usage counts feed capacity planning (how many concurrent rooms can one node hold) and, later, deprecation tracking when you version the results contract.

## Tools

- **OpenTelemetry** — the vendor-neutral standard for traces, metrics, and logs; instrument the gateway and services once, export anywhere.
- **Prometheus + Grafana** — metrics collection and dashboards; the RED panels live here.
- **Jaeger / Tempo / Honeycomb** — trace storage and the span-waterfall view.
- **Structured logging (pino)** — JSON logs with the correlation ID as a field, so search is exact instead of regex-over-text. Pairs naturally with Fastify.
- **Sentry** — error aggregation and alerting on the Errors pillar.
- **The gateway's own access log** — the single richest analytics source, since every request already passes through it: consumer, endpoint, status, latency, quota state.
