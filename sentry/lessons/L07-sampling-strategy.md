# Sampling Strategy: tracesSampleRate vs. tracesSampler
> **Spend your trace budget where it matters**: Uniform random sampling wastes quota on noise; a sampler function lets you over-sample what's important and nearly ignore what isn't — while keeping distributed traces whole.

**Tier:** Advanced  ·  **Lesson handle:** Replace a flat `tracesSampleRate` with a `tracesSampler` that down-samples a noisy health-check route to near-zero while keeping checkout-path transactions at a high rate, and verify the parent decision is honored so cross-service traces stay intact.

---

## Intuition

Imagine you run a coffee shop with ten baristas, and you want to record every customer interaction to study service quality. If the shop serves 10 customers a day, recording everything is easy. If it serves 50,000 customers a day, you physically cannot watch every transaction — you have to sample.

The naive approach: flip a coin for every customer. One-in-ten gets recorded. Simple, but now you've recorded a thousand people ordering drip coffee and only two people who had a complicated bespoke order that later went wrong. You burned your recording budget on the boring majority and have almost nothing on the edge cases that matter.

The smart approach: you station a recorder at the espresso bar full-time, ignore the self-serve drip station almost entirely, and always keep recording whenever a manager steps in — because that signals something unusual is happening.

That's what `tracesSampler` lets you do. Instead of one number for the whole shop, you write a function that looks at each incoming customer (transaction) and returns the probability of recording it. You make the decision per-transaction, and you can read anything you know about the transaction at the moment it starts — the route name, a custom attribute someone stamped on it, or whether the upstream service already decided to record.

The critical extra rule: if a customer arrived as part of a group (a distributed trace), the group must either all be recorded or all be dropped. Half a group is useless — you'd have a receipt from the front of the shop with no record of what happened in the kitchen. So when the upstream service has already made a sampling decision, you inherit it rather than re-rolling the dice.

---

## What's actually happening

### The two knobs

Sentry's performance SDK exposes two mutually exclusive configuration options for controlling trace volume:

**`tracesSampleRate`** — a single float between `0.0` and `1.0` applied uniformly to every transaction. Set it to `0.1` and roughly one in ten transactions is sent. This is a probability, not a quota: you will not get exactly 10% every minute, but the long-run average converges there. It is fast to configure and easy to reason about, but it treats a `/healthz` ping identically to a `/checkout/complete` mutation.

**`tracesSampler`** — a function you provide that receives a `samplingContext` object and must return a number between `0.0` and `1.0` (or a boolean `true`/`false` as shorthand for 1.0/0.0). The SDK calls this function once per transaction, at the moment the transaction is started. The return value is the probability that this specific transaction will be sampled.

These two options are **mutually exclusive**. If you provide `tracesSampler`, the SDK ignores `tracesSampleRate` entirely. `tracesSampler` takes precedence in all cases. Do not set both; pick one.

### The samplingContext object

When the SDK calls your `tracesSampler`, it passes a single argument — `samplingContext` — which carries everything the SDK knows about the transaction at start time. The key fields (JavaScript SDK, but other SDKs mirror this shape):

| Field | Type | What it contains |
|---|---|---|
| `name` | `string` | The transaction name (e.g., `GET /api/checkout`, `POST /api/health`) |
| `attributes` | `SpanAttributes \| undefined` | Initial span attributes attached to the transaction at creation |
| `parentSampled` | `boolean \| undefined` | Whether the upstream (parent) span was sampled; `undefined` if there is no incoming trace |
| `parentSampleRate` | `number \| undefined` | The sample rate the upstream service reported; useful for audit/debugging, not typically used for decisions |
| `inheritOrSampleWith` | `(fallback: number) => number` | A utility that returns `parentSampled` if defined, otherwise the `fallback` rate — a clean idiom for "honor the parent, otherwise use this default" |

Other SDKs expose the same concepts under slightly different names — Python uses `sampling_context["parent_sampled"]`, Java uses `transactionContext.getParentSampled()` — but the shape is the same. Verify against your SDK's docs for exact field names.

### Precedence: the exact order the SDK evaluates

1. If a sampling decision was passed directly to `startTransaction` (or the span creation API), that decision wins and nothing else is consulted.
2. If `tracesSampler` is defined, the SDK calls it and uses its return value. The sampler *can* read `parentSampled` and choose to honor or override it — but the sampler's return value is final.
3. If `tracesSampler` is not defined but there *is* a `parentSampled` value, the SDK inherits the parent decision automatically.
4. If none of the above apply, the SDK falls back to `tracesSampleRate`.
5. If `tracesSampleRate` is also not set, no transactions are sent at all.

This precedence chain means `tracesSampler` is the most powerful knob, and skipping it causes you to fall through to parent inheritance, then rate, then zero.

```mermaid
flowchart TD
    A["New transaction starts"] --> B{"Decision passed directly<br/>to the span creation API?"}
    B -- Yes --> Z["Use that decision - stop"]
    B -- No --> C{"tracesSampler defined?"}
    C -- Yes --> D["Call tracesSampler(samplingContext),<br/>use its return value"]
    C -- No --> E{"parentSampled defined?"}
    E -- Yes --> F["Inherit the parent's decision"]
    E -- No --> G{"tracesSampleRate set?"}
    G -- Yes --> H["Use tracesSampleRate"]
    G -- No --> I["No transactions sent"]
```
*Five checks, in order — each one that matches short-circuits the rest.*

### Head-based sampling and why distributed traces can fragment

Sentry uses **head-based sampling**: the sampling decision is made once, at the root span of a trace (the "head"), and then propagated to every downstream service via trace headers (`sentry-trace` and `baggage`). Every SDK that receives those headers can read `parentSampled` from them.

If your downstream service re-rolls the dice independently — ignoring `parentSampled` — you get **trace fragmentation**: the front-end captured the transaction, the API service didn't, the database service did. You have orphaned spans with no root. The waterfall view in Sentry becomes useless because the connective tissue is missing.

The fix is simple: whenever `parentSampled` is defined (meaning you're mid-trace, not the head), return it verbatim from your `tracesSampler`. Let the head service control the budget; everyone else follows.

### Relay dynamic sampling (server-side)

What the SDK does is **client-side head-based sampling**: the decision is made before the event leaves the application. Sentry also operates **Relay dynamic sampling** at ingest. Relay can apply additional rules — boosting error traces, retaining traces from new releases, or applying organization-level rate limits — *after* the SDK has already made its decision. Relay's rules only affect events that reach it; they cannot recover traces you dropped in the SDK.

For most teams, getting SDK-level sampling right is the primary lever. Relay dynamic sampling is a secondary layer available on Team plans and above (check current pricing — this changes). The key conceptual difference: SDK sampling is deterministic and free, Relay sampling is server-side and plan-gated.

---

## The workflow (copy this)

**Goal:** Replace a flat `tracesSampleRate` with a `tracesSampler` that:
- Drops health-check routes to near-zero (say, 0.5% / 1-in-200)
- Keeps checkout-path transactions at a high rate (say, 50%)
- Applies a reasonable default (say, 5%) to everything else
- Always inherits the parent sampling decision when mid-trace

**Step 1 — Identify your noisy and important routes.**

Before writing code, pull up Sentry's Performance view or your server access logs and find:
- Routes that fire constantly but carry no signal (health checks, liveness probes, static asset fetches)
- Routes where finding a problem early is worth the cost (checkout, payment, auth, data mutations)
- Everything else (the long tail)

Write these down. You need real route names, not guesses.

**Step 2 — Remove `tracesSampleRate` from your Sentry init.**

Find your `Sentry.init({...})` call. Remove or comment out `tracesSampleRate`. Leaving both set will silently discard your `tracesSampleRate` anyway (the sampler wins), but having dead config is confusing.

**Step 3 — Add `tracesSampler` to your Sentry init.**

See the artifact section below for the full implementation. The essential pattern is:

```js
tracesSampler: (samplingContext) => {
  const { name, parentSampled } = samplingContext;

  // Always honor the upstream decision first
  if (parentSampled !== undefined) {
    return parentSampled;
  }

  // Then apply your per-route policy
  // ... (see artifact)
}
```

**Step 4 — Deploy to a staging environment.**

Verify two things before production:
- Noisy routes are generating far fewer traces (check Sentry's Performance tab, filter by transaction name)
- Checkout-path traces are appearing at the expected rate
- A cross-service trace (trigger a real checkout flow end-to-end) shows all services in the waterfall

**Step 5 — Verify parent decision inheritance across services.**

You need at least two services instrumented with Sentry. Start a transaction in Service A at your high-rate route. In Service B (called by A), confirm that even if Service B's `tracesSampler` would normally return a low rate, the trace still appears in Sentry intact because `parentSampled` was `true` and was returned verbatim. The practical check: look at the Sentry trace detail view and confirm all service spans are present under one trace ID.

**Step 6 — Tune rates based on data.**

After a few days, check your Sentry quota consumption vs. your transaction counts. Adjust the rates. The goal is: enough traces to answer "is the checkout path healthy?" and "why is this endpoint slow?" — not completeness.

---

## Produce the artifact

This is a production-ready `tracesSampler` for a Node.js/Express backend. Adapt the route names and rates to match your actual application. The pattern is identical for Python, Java, and other SDKs — only the field names in `samplingContext` differ slightly.

```js
// sentry.init.js (or wherever you call Sentry.init)
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,

  // DO NOT also set tracesSampleRate — tracesSampler takes full precedence
  // tracesSampleRate: 0.1,  <-- remove this line

  tracesSampler: (samplingContext) => {
    const { name, attributes, parentSampled } = samplingContext;

    // ─── Rule 1: Inherit parent decision to keep distributed traces whole ───
    // If we are mid-trace (upstream service already decided), honor that decision.
    // Changing it here would fragment the trace — some services sampled, others not.
    if (parentSampled !== undefined) {
      return parentSampled;
    }

    // ─── Rule 2: Near-zero sampling for noisy, low-signal routes ───
    // Health checks, liveness/readiness probes, and metrics endpoints fire
    // constantly and almost never reveal anything actionable. 0.005 = 1 in 200.
    const HEALTH_CHECK_ROUTES = [
      "GET /healthz",
      "GET /readyz",
      "GET /livez",
      "GET /metrics",
      "GET /ping",
    ];
    if (HEALTH_CHECK_ROUTES.includes(name)) {
      return 0.005; // 0.5% — enough to confirm the route is reachable, no more
    }

    // ─── Rule 3: High sampling for business-critical paths ───
    // Checkout, payment, and order flows are where bugs cost real money.
    // We want dense coverage here so we can answer "what happened" quickly.
    const HIGH_VALUE_PREFIXES = [
      "/checkout",
      "/payment",
      "/orders",
      "/cart",
    ];
    if (HIGH_VALUE_PREFIXES.some((prefix) => name.includes(prefix))) {
      return 0.5; // 50% — high coverage without blowing the quota
    }

    // ─── Rule 4: Elevated sampling for authenticated user flows ───
    // If an attribute marks this as a logged-in user request, it's more likely
    // to surface real user-facing bugs than anonymous browsing.
    if (attributes?.["user.authenticated"] === true) {
      return 0.1; // 10%
    }

    // ─── Rule 5: Default for everything else ───
    // Catches all other routes: API endpoints, background jobs, etc.
    return 0.05; // 5%
  },
});
```

**Python equivalent (for a Django/Flask service that calls or is called by the Node service):**

```python
import sentry_sdk

def traces_sampler(sampling_context):
    # Inherit parent decision — same principle, different field name
    parent_sampled = sampling_context.get("parent_sampled")
    if parent_sampled is not None:
        return parent_sampled

    transaction_name = sampling_context.get("transaction_context", {}).get("name", "")

    if transaction_name in ("/healthz", "/readyz", "/ping"):
        return 0.005

    if "/checkout" in transaction_name or "/payment" in transaction_name:
        return 0.5

    return 0.05


sentry_sdk.init(
    dsn="...",
    traces_sampler=traces_sampler,
)
```

**What to adjust for your situation:**

| You want to... | Adjust this |
|---|---|
| Sample more of a slow endpoint under investigation | Add a specific rule with rate `1.0` near the top |
| Drop a new noisy route you just discovered | Add it to the near-zero list |
| Never trace background workers | Return `0` for job queue transaction names |
| Always trace errors regardless of sampling | This is separate — error events are not subject to `tracesSampler`; only performance traces are |
| Temporarily capture 100% for debugging | Temporarily return `1.0` from the sampler (or set `tracesSampleRate: 1.0` in dev) |

---

## Pitfalls

**Pitfall 1: Setting both `tracesSampleRate` and `tracesSampler`.**

Symptom: You set `tracesSampleRate: 0.1` and add `tracesSampler`, but the rate seems off and you're confused which is active. Cause: `tracesSampler` silently wins, making `tracesSampleRate` dead config. Fix: Remove `tracesSampleRate` the moment you add `tracesSampler`. One or the other.

**Pitfall 2: Ignoring `parentSampled` in a downstream service.**

Symptom: Your trace waterfall in Sentry shows spans from Service A and Service C but a gap where Service B should be — a broken chain. Cause: Service B's `tracesSampler` returned its own low rate and happened to drop a trace that Service A had already decided to keep. Fix: Always check `parentSampled !== undefined` first and return it verbatim. This is the single most important rule for distributed systems. The `inheritOrSampleWith(fallback)` helper is a clean idiom for this if your SDK provides it.

**Pitfall 3: Returning `true` or `false` instead of a number where a number is expected.**

Symptom: Unexpected sampling behavior; some SDKs accept booleans, others require a float. Cause: The JavaScript SDK accepts `true` (= 1.0) and `false` (= 0.0) as convenience shorthand, but Python's `traces_sampler` expects a float between 0 and 1. Fix: Prefer returning numeric rates (e.g., `1.0`, `0.0`) for consistency across languages. Reserve booleans for the JS SDK only.

**Pitfall 4: Using route names that don't match what the SDK actually sets as the transaction name.**

Symptom: Your health-check rule never fires; health check traces keep flooding in. Cause: The SDK may set the transaction name to `GET /healthz`, `GET /health/ready`, `/healthz`, or something else depending on your framework integration and configuration. Fix: Add a temporary log inside `tracesSampler` to print `samplingContext.name` for a few minutes in development, then match your rules against what you actually see.

```js
tracesSampler: (samplingContext) => {
  // Temporary debug line — remove before shipping
  console.log("[sentry] samplingContext.name:", samplingContext.name);
  // ... rest of logic
}
```

**Pitfall 5: Thinking `tracesSampler` applies to error events.**

Symptom: You set everything to `0.0` to disable tracing, but errors still appear. Cause: Error events (exceptions, crashes) are captured through a completely separate pipeline from performance traces. `tracesSampler` only controls whether a performance trace/transaction is recorded. Error capture is controlled by `sampleRate` (not `tracesSampleRate`). Fix: This is actually the intended behavior — understand that tracing and error capture are orthogonal. Don't set `tracesSampler` to 0 expecting it to suppress errors.

**Pitfall 6: Setting the default too high and blowing quota.**

Symptom: Your bill spikes or Sentry starts rate-limiting you within days of shipping `tracesSampler`. Cause: The "default for everything else" case is catching far more traffic than expected — maybe a new route was added, maybe traffic grew. Fix: Start conservative (1–5% default). Specific high-value routes can go higher. Also: check Sentry's Usage & Stats page to see which transaction names are generating the most volume before writing rules.

**Pitfall 7: Assuming Relay dynamic sampling replaces SDK sampling.**

Symptom: You skip SDK sampling, relying on Relay to handle it. Cause: Relay dynamic sampling operates after events arrive at the Sentry ingest pipeline. Events you never send don't consume your SDK's outbound bandwidth, but they *do* count toward your plan quota once they arrive at Relay. Dropping at the SDK is always cheaper than dropping at Relay. Fix: Do both — SDK sampling for cost, Relay rules for intelligent retention of error-bearing traces that would otherwise be dropped.

---

## Terms used

**`tracesSampleRate`** — A single float (0.0–1.0) that sets a uniform random probability for sampling every transaction. Simple, blunt, no per-route control.

**`tracesSampler`** — A user-provided function that receives `samplingContext` and returns a per-transaction sampling rate. Mutually exclusive with `tracesSampleRate`; takes precedence when both are present.

**`samplingContext`** — The object passed to `tracesSampler` at transaction start. Contains the transaction name (`name`), initial span attributes (`attributes`), and the upstream sampling decision (`parentSampled`). Exact field names vary slightly by SDK — verify in your platform's docs.

**`parentSampled`** — A boolean (or `undefined` if there is no incoming trace) indicating whether the upstream service decided to sample the current trace. Returning this value verbatim from your sampler is how you keep distributed traces whole.

**Head-based sampling** — The architectural pattern where the sampling decision is made once, at the root/head span of a trace, and then propagated downstream via trace headers. All services in the trace should respect the head's decision.

**Trace fragmentation** — What happens when a downstream service makes an independent sampling decision that conflicts with the head's decision, producing a trace where some services are captured and others are dropped. The waterfall view becomes unusable.

**Relay dynamic sampling** — A server-side sampling layer inside Sentry's ingest pipeline (via the Relay proxy) that can apply additional retention rules after events arrive — for example, always keeping traces that contain errors even if the sampling rate would drop them. This operates after SDK-level sampling, not instead of it.

**Trace budget** — Informal term for the finite volume of traces an organization can afford to send and store, constrained by cost (plan quota) and signal-to-noise ratio. Good sampling strategy = spending the budget where it buys the most insight.

**`inheritOrSampleWith(fallback)`** — A utility method on `samplingContext` (JavaScript SDK) that returns `parentSampled` if defined, otherwise returns the `fallback` number. A clean idiom for the "honor parent, else use default" pattern.

---

## Going deeper

**Read next in this series:** L08 — Alerting That Pages Only on Real Signal. Now that you're keeping only the traces that matter, the next step is ensuring your alert rules are scoped tightly enough that the alerts those traces trigger are worth waking someone up for. The sampling strategy you built here is the prerequisite: alerts on noisy, unsampled data produce alert fatigue; alerts on a curated trace set can be trusted.

**Official references (verify for your SDK version):**
- JavaScript: [Configure Sampling — Sentry for JavaScript](https://docs.sentry.io/platforms/javascript/tracing/configure-sampling/)
- Python: [Sampling — Sentry for Python](https://docs.sentry.io/platforms/python/configuration/sampling/)
- Node.js: [Sampling — Sentry for Node.js](https://docs.sentry.io/platforms/node/configuration/sampling/)
- Developer docs (SDK internals): [Sampling — Sentry Developer Documentation](https://develop.sentry.dev/sdk/telemetry/spans/sampling/)
- Dynamic Sampling Context: [DSC — Sentry Developer Documentation](https://develop.sentry.dev/sdk/telemetry/traces/dynamic-sampling-context/)

**Practical exercises:**

1. *Observe before tuning.* For one week, run with `tracesSampleRate: 0.1` and export a breakdown of transaction names by volume from Sentry's Performance tab. Then write your `tracesSampler` rules against real numbers, not guesses.

2. *Test the parent decision.* Set up a contrived scenario: configure Service B with a `tracesSampler` that would normally return `0.0` for all requests. Trigger a trace from Service A (which samples at 1.0). Confirm Service B's spans still appear in the waterfall. Then break it: comment out the `parentSampled` check in Service B and repeat. Observe the fragmentation. This makes the rule visceral.

3. *Simulate a traffic surge.* In a load test, send 10x normal health-check traffic and confirm the health-check rule absorbs the volume without pushing trace counts up proportionally. This validates your near-zero rate actually works.
