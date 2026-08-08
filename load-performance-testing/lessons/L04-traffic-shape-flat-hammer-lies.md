# L04 — Traffic Shape: Why the Flat Hammer Lies

## Intuition

Someone on the team runs a load test the easy way: 500 virtual users, each one loops "send request, wait for response, send next request" as fast as it can, against one endpoint, for ten minutes. The report comes back clean — p95 at 180ms, p99 at 340ms, no errors. It ships as the capacity number for the quarter. Six weeks later, a real traffic spike half that size takes the service down.

What happened isn't a tooling bug. It's that the test measured a system that doesn't exist. Production traffic isn't 500 identical users hammering one endpoint in a tight request-response loop — it's a mix of different request types, arriving at a rate that doesn't care whether the server is healthy, from users who pause to read and think between clicks, carrying payloads of wildly different sizes. Flatten any one of those dimensions and the test stops being a question about your system and starts being a question about a system you made up. Flatten the *interaction model* — closed loop instead of open loop — and something worse happens: the tool doesn't just simplify reality, it actively hides the exact measurements that would have told you the truth, because it never attempts the requests that would have exposed the failure. That's coordinated omission, and it's the single most common reason a load test says "fine" the week before an incident.

This lesson is about the difference between a load generator that asks "how does the system respond when work arrives the way it really arrives?" and one that asks "how fast can my loop spin?" Only the first one is measuring your system.

## What's actually happening

Traffic shape is four things, and a test is only as trustworthy as the weakest of the four:

1. **Request mix** — the percentage breakdown of which endpoints/actions get hit, in proportion to how production actually uses the flow.
2. **Arrival pattern** — the distribution of *when* requests show up: constant, Poisson-ish, bursty, diurnal, spiky.
3. **Think time** — the pause a real user takes between one action and the next, which is not zero and is not constant.
4. **Payload realism** — the distribution of request/response body sizes, not one canned payload replayed forever.

Get all four from production data and you have a traffic-shape spec. Guess at any of them and you have a number that describes your load generator, not your system.

### Open-loop vs. closed-loop: the mechanical difference that matters most

This is the axis that decides whether your tool is even capable of telling you the truth, independent of how well you modeled the other three dimensions.

**Closed-loop generator:** a fixed pool of N virtual users (VUs). Each VU runs a loop — send a request, block until the response comes back, then (optionally) think, then send the next request. The *arrival rate* of requests at your server is therefore a function of your server's own response time. If the server slows down, each VU's loop slows down with it, so fewer requests get sent per second. The load generator is coupled to the system under test.

**Open-loop generator:** requests are scheduled to arrive at a target rate — say, 60 requests/second — that is fixed by the test plan, independent of how fast the server answers. If the server stalls, the generator keeps trying to schedule requests at 60/s regardless (queuing them, spinning up more workers, or recording that it couldn't keep up). The arrival rate is decoupled from server health, exactly like real users, who have no idea your server is having a bad five seconds and keep clicking anyway.

| | Closed-loop | Open-loop |
|---|---|---|
| Arrival rate | Function of server response time | Fixed by test config, independent of server |
| What happens when server stalls | Fewer requests attempted (self-throttles) | Requests keep arriving; they queue or get marked as missed |
| Matches real users? | Only if real users wait for your server before doing anything else — they don't | Yes — real users act independent of your server's internal state |
| Tail latency during a stall | Understated (coordinated omission) | Accurately captured |
| Typical tools/modes | Fixed-VU loops (k6 `constant-vus`, `per-vu-iterations`; Locust default `User` loop; JMeter thread groups) | k6 `constant-arrival-rate` / `ramping-arrival-rate`; Gatling open injection profiles (`constantUsersPerSec`, `atOnceUsers` composed with pacing) |

### Coordinated omission: how closed loop lies about the tail

Here's the mechanism, worked through with numbers.

Say you run a closed-loop test with 50 VUs against an endpoint that normally answers in 100ms. Steady state, that's roughly 500 requests/second (50 VUs / 0.1s each). Now the server hits a 5-second GC pause or a downstream dependency times out — a real stall that happens in production too.

In a closed-loop test: all 50 VUs are blocked waiting on the stalled requests they already sent. They can't send new requests until their in-flight one returns. So during that 5-second window, the tool attempts roughly 50 requests total (one per VU, each just sitting there), and when the stall clears, it records ~50 samples with ~5-second latency. The tool then reports something like "0.3% of requests exceeded 5s" — a rounding error in the report.

In reality — and in an open-loop test — real users don't stop clicking because your server is slow. At a real arrival rate of 500/s, 2,500 requests would have arrived during that same 5-second window. Every one of them queues up behind the stall. The first one waits ~5s, the last one waits ~5s plus its own queuing delay behind the 2,499 requests ahead of it — some of those tail requests are waiting 6, 8, 10+ seconds. The *true* population of affected requests is 2,500, not 50, and a meaningful chunk of them are worse than the 5-second pause itself because of queuing pileup.

The closed-loop tool didn't just measure the stall inaccurately — it never even attempted the 2,450 requests that would have exposed how bad it really was. It silently omits exactly the measurements that would show the problem, and it omits more of them the worse the problem is. That's why it's called coordinated omission: the *degree* of omission is coordinated with the *severity* of the failure. A tool that undercounts more when things are worse will always look reassuring right up until the incident.

```mermaid
sequenceDiagram
    participant Closed as Closed-loop generator
    participant Open as Open-loop generator
    participant Server

    Closed->>Server: request 1
    Note over Server: server stalls for 5s
    Open->>Server: request 1
    Open->>Server: request 2
    Open->>Server: request 3
    Note over Open: keeps sending at the scheduled rate,<br/>2500 requests queue up during the stall
    Server-->>Closed: response 1, 5s late
    Closed->>Server: request 2
    Note over Closed: only ~50 requests were ever attempted,<br/>the stall looks like a rounding error
    Server-->>Open: responses drain, tail as high as 10s
    Note over Open: the true tail latency gets measured
```

*Closed-loop self-throttles during the stall and never attempts the requests that would show the damage; open-loop keeps arriving and captures the real tail.*

This isn't a niche edge case — Gil Tene's "How NOT to Measure Latency" talk is the canonical reference here precisely because closed-loop / fixed-VU-count load testing was (and often still is) the default mental model for most engineers picking up a load tool for the first time.

**The fix is architectural, not statistical.** You can't patch this after the fact by "correcting" percentiles in a closed-loop tool's output (some tools like `wrk2` do apply a coordinated-omission correction by tracking expected vs. actual send times, which is a legitimate mitigation if you're stuck with a closed-loop model). The more robust fix is to not couple arrival rate to server response time in the first place — run open-loop, and the problem structurally can't happen, because the generator never stops trying to send requests just because the last one is slow.

### Request mix: don't hammer one endpoint at a uniform rate

Production traffic is never one endpoint. A checkout flow might be 38% cart views, 22% add-to-cart, 12% payment submission. If your test hits all four endpoints at 25% each, you've over-tested payment (which is usually the most expensive, most rate-limited, most externally-dependent call) and under-tested cart views (which is what actually drives your cache hit rate and connection pool behavior). The wrong mix gives you a bottleneck finding that's true of your test and false of your system.

### Arrival pattern: constant rate is also a simplification

Even inside "open loop," you still choose a *shape* for the arrival rate over time. A flat 60 req/s for ten minutes is not what a diurnal consumer app looks like (which ramps from an overnight floor to a lunchtime and evening peak) and it's not what a flash-sale or ticket-drop traffic pattern looks like (a near-vertical spike). Constant arrival rate has its place — it isolates saturation testing — but if the artifact you're building is meant to represent "what does a normal Tuesday look like," it needs the real curve, not a flat line at the daily average. A flat average also averages away the peak: a service that's fine at the 200 req/s daily mean can still fall over at the 1,100 req/s lunch peak that the average conceals.

### Think time: without it, concurrency is fictional

Little's Law: `L = λ × W` — the number of concurrent things in a system (L) equals the arrival rate (λ) times the time each one spends in the system (W). Think time is part of W for a user session. If you strip out think time and have VUs fire requests back-to-back as fast as possible, you get a fixed request rate but a *wildly* higher concurrent-connection count than production ever sees for that same request rate, because in production, users are sitting there reading a page or filling a form between requests — connections and sessions stay open, but idle, for seconds at a time. A no-think-time test will exhaust connection pools, hit rate limiters, and blow through concurrency-based licensing limits that would never trigger in real traffic at the same requests/second. You end up "finding" a bottleneck that's an artifact of your test harness, not your system.

### Payload realism: the same request isn't the same cost

A cart with 2 items serializes differently than a cart with 40. A confirmation page for a single-item order is a couple KB; for a 30-line-item wholesale order it might be 15KB. If your test always sends the same synthetic 200-byte JSON body, you will never see the serialization cost, GC pressure, or network time that the p99-sized payloads actually produce — and payload size at the tail often correlates with your highest-value customers (biggest carts, biggest orders), which is exactly the population you can't afford to have fall over.

## The workflow

Building a traffic-shape spec from real data, and turning it into an open-loop test config:

1. **Pull the source data.** Production access logs, APM traces, or a CDN/gateway log for the one flow you're testing. You need: timestamp, endpoint/action, session or user identifier, response body size (and request body size if applicable), for a representative window (a full week is better than a day — you want weekday/weekend and hourly variation, not one snapshot).

2. **Compute request mix.** Group by endpoint/action, count, divide by total. This is your weighted-random distribution for the test script.

3. **Compute the arrival pattern.** Bucket requests by time (per-minute or per-hour counts), producing a rate curve over the test window you care about (e.g., "ramp from overnight floor to lunch peak"). Optionally check inter-arrival time distribution within a busy period for goodness-of-fit against a Poisson process (coefficient of variation near 1.0 is a reasonable Poisson signal) — this tells you whether "arrival-rate executor with Poisson-like scheduling" is a fair model or whether the real traffic is bursty enough that you need a different distribution.

4. **Compute think time.** Stitch requests into sessions (group by session/user ID, order by timestamp), take the time delta between consecutive steps *within the flow you're testing* (not across unrelated activity). Fit a distribution — think time is almost always right-skewed (most people move on quickly, a long tail gets distracted), so log-normal is a common and defensible fit. Report median, p75, p90 at minimum.

5. **Compute payload size percentiles.** Per endpoint, pull request and response body sizes from the log, report p50/p90/p99. If your logs don't carry body size, this is a reason to add it — it's a cheap field and it's the one most teams are missing.

6. **Translate into an open-loop generator config.** Request mix becomes weighted action selection inside each iteration. Arrival pattern becomes the executor's rate/stages config. Think time becomes a `sleep()` sampled from the fitted distribution, *inside* an iteration that doesn't block the next scheduled arrival (this is only true if the executor is open-loop — under a closed-loop executor, `sleep()` extends the loop and further throttles arrival rate, compounding the problem). Payload percentiles become sampled body sizes per request type.

7. **Calibrate with a short run.** Before trusting the full-length test, run 1-2 minutes at the low end of the rate curve and confirm: actual achieved request mix matches target percentages within a couple points, actual arrival rate matches target (watch for a "dropped iterations" or "workers exhausted" metric — if it's non-zero, your generator itself is now the bottleneck, not your system under test), and think-time distribution in the run matches what you configured.

## Produce the artifact

**The traffic-shape spec**, derived from one week of production access logs for the checkout flow (`GET /api/cart`, `POST /api/cart/items`, `GET /api/shipping/quote`, `POST /api/promo/apply`, `POST /api/checkout/payment`, `GET /api/checkout/confirmation`):

```yaml
# traffic-shape-spec.yaml
# Source: prod access logs, 2026-06-15 to 2026-06-21, checkout flow only
flow: checkout

request_mix:
  - action: view_cart
    method: GET
    path: /api/cart
    pct: 38
  - action: add_item
    method: POST
    path: /api/cart/items
    pct: 22
  - action: shipping_quote
    method: GET
    path: /api/shipping/quote
    pct: 14
  - action: apply_promo
    method: POST
    path: /api/promo/apply
    pct: 6
  - action: submit_payment
    method: POST
    path: /api/checkout/payment
    pct: 12
  - action: confirmation
    method: GET
    path: /api/checkout/confirmation
    pct: 8

arrival_pattern:
  model: poisson-approx        # inter-arrival CoV measured at 0.94, close enough to treat as Poisson
  unit: requests_per_second
  curve:
    - { time: "00:00-06:00", rate: 9  }   # overnight floor
    - { time: "06:00-09:00", rate: 22 }   # morning ramp
    - { time: "09:00-12:00", rate: 38 }   # mid-morning plateau
    - { time: "12:00-13:00", rate: 61 }   # lunch peak (observed max)
    - { time: "13:00-18:00", rate: 34 }   # afternoon plateau
    - { time: "18:00-21:00", rate: 47 }   # evening peak
    - { time: "21:00-24:00", rate: 17 }   # evening taper

think_time_seconds:
  distribution: log-normal
  fit_params: { mu: 1.85, sigma: 0.90 }   # ln(seconds); fit from session-stitched deltas
  observed: { p50: 6.4, p75: 11.0, p90: 24.0, p99: 71.0 }

payload_bytes:
  view_cart_response:       { p50: 1200,  p90: 3800,  p99: 9600  }
  add_item_request:         { p50: 180,   p90: 260,   p99: 410   }
  apply_promo_request:      { p50: 96,    p90: 140,   p99: 210   }
  submit_payment_request:   { p50: 640,   p90: 900,   p99: 1400  }
  confirmation_response:    { p50: 2100,  p90: 5400,  p99: 14200 }
```

**The open-loop implementation in k6**, using `ramping-arrival-rate` (k6's decoupled-scheduling executor — it targets an iteration rate directly and reports `dropped_iterations` if the worker pool can't keep up, rather than silently slowing down):

```javascript
// checkout-open-loop.js
import http from 'k6/http';
import { sleep } from 'k6';

// --- request mix, straight from traffic-shape-spec.yaml ---
const REQUEST_MIX = [
  { name: 'view_cart',      weight: 0.38, method: 'GET',  path: '/api/cart' },
  { name: 'add_item',       weight: 0.22, method: 'POST', path: '/api/cart/items' },
  { name: 'shipping_quote', weight: 0.14, method: 'GET',  path: '/api/shipping/quote' },
  { name: 'apply_promo',    weight: 0.06, method: 'POST', path: '/api/promo/apply' },
  { name: 'submit_payment', weight: 0.12, method: 'POST', path: '/api/checkout/payment' },
  { name: 'confirmation',   weight: 0.08, method: 'GET',  path: '/api/checkout/confirmation' },
];

const CUM = REQUEST_MIX.reduce((acc, r, i) => {
  acc.push((acc[i - 1] || 0) + r.weight);
  return acc;
}, []);

function pickAction() {
  const r = Math.random();
  return REQUEST_MIX[CUM.findIndex(c => r <= c)];
}

// --- think time: log-normal fit from session-stitched prod logs ---
function thinkTimeSeconds() {
  const mu = 1.85, sigma = 0.90;
  const u1 = Math.random(), u2 = Math.random();
  const z = Math.sqrt(-2 * Math.log(u1)) * Math.cos(2 * Math.PI * u2); // Box-Muller
  return Math.exp(mu + sigma * z);
}

// --- payload sizes: sampled from measured percentile buckets ---
const PAYLOAD_BYTES = {
  add_item:       { p50: 180, p90: 260, p99: 410 },
  apply_promo:    { p50: 96,  p90: 140, p99: 210 },
  submit_payment: { p50: 640, p90: 900, p99: 1400 },
};

function bodyFor(action) {
  const sizes = PAYLOAD_BYTES[action.name];
  if (!sizes) return null;
  const r = Math.random();
  const bytes = r < 0.5 ? sizes.p50 : r < 0.9 ? sizes.p90 : sizes.p99;
  return JSON.stringify({ pad: 'x'.repeat(bytes) });
}

export const options = {
  scenarios: {
    checkout_flow: {
      executor: 'ramping-arrival-rate',   // OPEN LOOP: rate is fixed by config, not by response time
      startRate: 9,                        // overnight floor, req/s, from arrival_pattern
      timeUnit: '1s',
      preAllocatedVUs: 400,                // worker headroom only — not a concurrency cap on arrivals
      maxVUs: 900,
      stages: [
        { target: 9,  duration: '2m' },   // overnight
        { target: 38, duration: '5m' },   // morning ramp
        { target: 61, duration: '5m' },   // lunch peak
        { target: 61, duration: '5m' },   // hold at peak
        { target: 9,  duration: '3m' },   // taper
      ],
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<400', 'p(99)<1200'],
    dropped_iterations: ['count<1'],       // any drops = generator under-resourced, distrust the run
  },
};

export default function () {
  const action = pickAction();
  const body = bodyFor(action);
  const params = body ? { headers: { 'Content-Type': 'application/json' } } : {};

  if (action.method === 'GET') {
    http.get(`${__ENV.BASE_URL}${action.path}`);
  } else {
    http.post(`${__ENV.BASE_URL}${action.path}`, body, params);
  }

  sleep(thinkTimeSeconds());
}
```

Two details worth calling out explicitly:

- `preAllocatedVUs`/`maxVUs` are **not** a concurrency target — they're worker capacity for the executor to draw from. The arrival rate is set by `startRate`/`stages`, independent of them. If you undersize the VU pool, k6 can't keep up and increments `dropped_iterations` — that's the tool honestly telling you "I couldn't schedule what you asked for," which is the opposite of coordinated omission (it's a visible failure, not a silent one). Size the pool generously and watch that metric like a hawk.
- `sleep(thinkTimeSeconds())` runs inside the iteration, but because the executor is open-loop, the *next* iteration's arrival time was already scheduled independently — it doesn't wait for this iteration's sleep to finish. Under a closed-loop executor (`constant-vus`), that same `sleep()` call would directly reduce your achieved request rate, because the next request only fires after the current VU's full loop — including the sleep — completes.

## Pitfalls

| Failure mode | What it looks like | Why it's wrong |
|---|---|---|
| **Flat hammer, closed loop** | Fixed VU count, tight request-response loop, no think time, one endpoint | Self-throttles under stall; coordinated omission hides the exact tail latency that matters |
| **Uniform request mix** | All endpoints tested at equal weight | Over-tests cheap/rare endpoints, under-tests the ones production actually leans on; wrong bottleneck gets found |
| **No think time** | Requests fired back-to-back, zero pause | Inflates concurrent connections relative to real request rate (Little's Law); finds pool-exhaustion bugs that don't exist in production |
| **Constant payload** | Same synthetic body on every request | Misses serialization cost, GC pressure, and network time at the payload p99 — often correlated with your highest-value users |
| **Daily-average arrival rate** | Flat rate set to the 24-hour mean | Averages away the actual peak; a service fine at the mean can fail at 3-6x that during the real hourly max |
| **Treating "open-loop" as "uncapped"** | Assuming open-loop means no rate control | Open-loop still targets a specific, deliberately chosen rate — it's decoupled from response time, not undefined |
| **Stale traffic shape** | Reusing last year's mix/arrival numbers | Traffic shape drifts with product changes, seasonality, and marketing; re-derive from current logs before each major test cycle |
| **Assuming your tool is open-loop by default** | Running Locust's default `User` class loop and calling it representative | Locust's default `User` loop is closed-loop (wait → next task); approximating open-loop needs either heavy VU overprovisioning with near-zero think time as a hack, or a custom `LoadTestShape` — know which one you're actually running |
| **"Corrected" percentiles bolted onto a closed-loop run** | Post-hoc coordinated-omission correction (e.g., `wrk2`-style) treated as equivalent to open-loop | It's a legitimate mitigation if you're stuck with closed-loop tooling, but it's still modeling expected latency from a formula, not measuring the requests that never got sent — prefer a generator that's structurally open-loop when you have the choice |
| **No calibration run** | Jumping straight to the full-length test | You don't find out the generator itself was under-resourced (dropped iterations, wrong achieved mix) until after burning the whole test window |

## Terms used

- **Traffic shape** — the combination of request mix, arrival pattern, think time, and payload distribution that describes how real traffic actually hits a system.
- **Open-loop generator** — a load generator that schedules request arrivals at a target rate independent of how quickly the system under test responds.
- **Closed-loop generator** — a load generator where a fixed pool of virtual users each wait for a response before sending the next request, coupling arrival rate to system response time.
- **Coordinated omission** — the measurement bias in closed-loop testing where, during a slowdown, the generator fails to attempt (and therefore never records) the requests that would have arrived and exposed the worst latency, because it's blocked waiting on requests already in flight.
- **Think time** — the pause a real user takes between actions in a session (reading, deciding, typing) before issuing the next request.
- **Request mix** — the percentage breakdown of which endpoints or user actions make up a flow's traffic.
- **Arrival pattern / arrival rate / inter-arrival distribution** — the rate and statistical distribution describing when requests show up over time.
- **Poisson process** — a common statistical model for arrivals where events happen independently at a constant average rate; a reasonable approximation for many web traffic patterns, checkable via inter-arrival coefficient of variation near 1.0.
- **Little's Law** — `L = λ × W`: the number of concurrent items in a system equals arrival rate times time-in-system; explains why removing think time inflates apparent concurrency.
- **Payload realism** — modeling request/response body sizes as a distribution (percentiles) rather than a single fixed size.
- **VU (virtual user)** — a load generator's unit of simulated concurrent activity; in closed-loop tools, VU count is often mistaken for a meaningful capacity metric when the arrival rate it produces is what actually matters.
- **HdrHistogram** — a latency-recording data structure designed to preserve accurate tail values across orders of magnitude; commonly cited alongside coordinated-omission corrections (Gil Tene, its author, is also the source of the canonical "How NOT to Measure Latency" argument this lesson draws on).

## Going deeper

- **[[L02 — Percentiles, Tails, and SLIs Under Load]](./L02-percentiles-tails-and-slis.md)** — coordinated omission is a percentile-measurement bug at its core; read this alongside L02 to see exactly which part of the tail gets corrupted and why averages hide it even further.
- **[[L03 — Scripting the Critical Path]](./L03-scripting-k6-gatling-locust.md)** — covers which of k6/Gatling/Locust give you open-loop scheduling natively versus which require a workaround; revisit before picking a tool for a traffic-shape-sensitive test.
- **[[L05 — Finding the Knee: Ramped Stress Testing]](./L05-finding-the-knee.md)** — a ramp only finds the *real* knee if the traffic shape ramping toward it is realistic; a flat-hammer ramp finds the knee of your fictional system.
- **[[L06 — Soak and Spike: Time and Shock as Dimensions]](./L06-soak-and-spike.md)** — diurnal arrival curves and spike shapes both depend on the arrival-pattern work in this lesson.
- **[[backend-performance]](../../backend-performance/_index.md)** — queueing behavior under load, connection pool sizing, and the server-side consequences of the concurrency Little's Law describes.
- **[[distributed-systems]](../../distributed-systems/_index.md)** and **[[message-queues]](../../message-queues/_index.md)** — queueing theory shows up on both sides of this lesson: how your generator schedules arrivals, and how your system absorbs (or fails to absorb) bursts.
- Gil Tene, "How NOT to Measure Latency" — the original, still-canonical talk on coordinated omission; worth watching once end to end before you trust any load test report again.
- k6 docs on the `constant-arrival-rate` and `ramping-arrival-rate` executors, and Gatling's open workload injection profiles — both are worth reading directly since executor semantics (what "dropped" or "queued" means under load) differ in ways that matter once you're near saturation.
