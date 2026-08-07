# L03 — Scripting the Critical Path (k6 / Gatling / Locust)

## Intuition

You've stated your question (L01) and you know which percentiles will answer it (L02). Now you have to actually write something that generates traffic. This is the lesson where "load testing" stops being a concept and becomes a file you can run.

Here's the trap almost everyone falls into on their first script: they pick a tool because it's the one a blog post used, point it at `/` or `/health`, crank the virtual user count to some round number, watch a dashboard go green, and call it done. That script answered a question nobody asked. `/health` doesn't touch your database, doesn't hit your cache, doesn't run your auth middleware. A load test script is only as good as the path it exercises and the checks it enforces — a script with no assertions isn't a test, it's a traffic generator with a graph attached.

The three big tools — k6, Gatling, Locust — are not interchangeable skins on the same idea. They encode genuinely different mental models for what a "virtual user" is, they support different protocols with different fidelity, and they fit different teams for reasons that have nothing to do with raw throughput. Picking the right one, understanding what a VU and an iteration actually mean inside it, and writing checks that fail loudly when they should — that's the whole job of this lesson. Everything downstream (traffic shape, ramping, soak, CI gates) is built on top of the script you write here. If the script is wrong, every number after it is wrong too.

## What's actually happening

### The three tools, structurally

**k6** (Go binary, scripts in JavaScript, from Grafana Labs) runs each virtual user as a goroutine executing your default-exported JS function in a loop. It's not running a real JS engine with a browser or Node runtime underneath — it's an embedded JS interpreter (goja) calling out to Go HTTP clients. That's why it's fast and cheap per-VU (a few KB of goroutine stack, not a JS heap and event loop per user), but also why arbitrary npm packages don't just work — you need k6-compatible modules or the experimental Node compatibility layer. k6 is code-first: there's no GUI, the script *is* the test plan, and it's built to be checked into source control and run in CI.

**Gatling** (JVM, DSL originally Scala, now also Java/Kotlin builders) compiles your test into an Akka-based (or in Gatling 3.9+, Pekko-based) actor simulation. Each virtual user is a lightweight actor state machine, not an OS thread, which is how Gatling gets very high concurrency out of a single JVM. The DSL reads like a fluent builder — `exec(http("name").get("/path")).pause(1)` — and Gatling's async, non-blocking core is arguably the most efficient per-VU of the three, at the cost of JVM startup time and a steeper mental model (you're describing a *simulation*, not writing imperative "do this, then this" code the way k6 reads).

**Locust** (Python, gevent-based) is the odd one out: virtual users are literally instances of a `User` class you write in plain Python, with `@task`-decorated methods, running under gevent's cooperative greenlets. Locust's headline feature is that it's *just Python* — you can import your company's existing Python HTTP client, reuse fixtures, pull in `requests` or any library, and reason about control flow with normal `if`/`for`/`try` instead of a DSL. It ships with a live web UI for driving and watching a run interactively, which the other two don't have built in (k6 has Grafana Cloud/dashboards, Gatling has post-run HTML reports, but neither has Locust's "adjust user count live in the browser" mode).

### Tool anatomy compared

| | k6 | Gatling | Locust |
|---|---|---|---|
| Runtime | Go binary + embedded JS (goja) | JVM (Scala/Akka or Pekko actors) | Python + gevent |
| Script language | JavaScript (ES modules) | Scala/Java/Kotlin DSL | Python classes |
| VU model | Goroutine per VU | Actor per VU | Greenlet per VU |
| Concurrency ceiling (single node) | Very high, low memory/VU | Very high, low memory/VU | Lower — Python + GIL-adjacent overhead per greenlet even with gevent |
| Protocol support | HTTP/1.1, HTTP/2, WebSocket, gRPC, browser (k6 browser module) | HTTP/1.1, HTTP/2, WebSocket, SSE, JMS, MQTT, gRPC (Gatling Enterprise) | HTTP is first-class; anything-over-Python via custom `User` subclasses (gRPC, WebSocket, Kafka) but you write more glue |
| Native distributed mode | Cloud (k6 Cloud) or run-your-own with xk6-disruptor/Kubernetes operator | Gatling Enterprise (paid) or manual multi-node | Built-in, free (`--master`/`--worker` flags) |
| Reporting | JSON/summary out of the box; Grafana dashboards via InfluxDB/Prometheus output | Rich HTML report generated per run, out of the box | Web UI live charts; CSV/HTML export |
| Best team fit | Teams comfortable in JS/TS, want CI-native single-binary tooling, SRE/platform-adjacent teams | Teams with JVM expertise, need very high single-machine throughput, complex multi-protocol scenarios | Teams that live in Python (data/ML shops, Django/Flask backends), want to reuse existing Python test helpers |

None of these is "the best tool." They're the best tool *for a team*. A Python-shop backend team writing Locust scripts will move faster and maintain them better than the same team wrestling with Gatling's Scala DSL, even though Gatling might squeeze out a higher max throughput per test box. Tool fit is a team-topology decision, not a benchmark decision — put it on the same axis as "what language does this team already debug in at 2am."

### Virtual users and iterations — the part people get wrong

This is the single most common source of a load test that silently measures the wrong thing. There are two fundamentally different ways to define "load":

1. **Closed model (VU-based):** You declare N virtual users. Each VU runs your script in a loop: send request, wait for response, maybe `sleep()`, then immediately start the next iteration. Throughput is an *emergent property* — it equals `VUs / (response_time + think_time)`. If the server slows down, each VU's loop takes longer, so fewer iterations complete per second, so **your load-generator automatically backs off exactly when the server is struggling**. This is the default mode in k6 (`vus` + `duration`, or `vus` + `iterations`), the default in Locust (`users` + `spawn_rate`, each `User` looping over its `@task`s), and the default in Gatling if you write `atOnceUsers(n)` or `rampUsers(n)`.

2. **Open model (rate-based / arrival-rate):** You declare a target *arrival rate* — e.g., "200 requests per second" — independent of how many concurrent users that takes. The tool spins up however many VUs it needs to sustain that rate, even if that means requests pile up faster than they're answered. k6's `ramping-arrival-rate` and `constant-arrival-rate` executors do this. Gatling's `constantUsersPerSec()` / `rampUsersPerSec()` injection profiles do this. Locust doesn't have a first-class open-model executor — you approximate it by decoupling task scheduling from response waiting, which most Locust scripts don't do by default.

Why this distinction is load-bearing: **closed-model tests systematically hide degradation.** If your production traffic is open (users arrive independently of how fast your last response was — that's true of almost all real internet traffic), but you test with a closed-model VU pool, your test will show throughput *flattening* right at the point of saturation instead of showing the queue back up and latency explode. The server looks like it "found its ceiling and stayed there," when in reality, under real open-model traffic, it would be falling further and further behind. This is the seed of coordinated omission (L06 territory), but it starts right here, at script-writing time, with which executor you reached for.

Practical rule: if you're testing a *capacity limit* or *knee* (L05), use an open/arrival-rate model so the tool keeps firing requests at your target rate regardless of server response time. If you're modeling a *fixed population of real users* browsing at a human pace (think-time-driven, e.g., "we expect 500 concurrent shoppers"), a closed VU model is the more honest analogy — but say so explicitly in the report, because it will never show you the ceiling.

An **iteration** is one full pass through your script body — for k6, one execution of the default function; for Gatling, one pass through the scenario chain; for Locust, one invocation of a `@task` method. Iterations, not VUs, are what map to "one simulated user session." A run with 50 VUs and a 10-minute duration might produce 3,000 iterations or 30,000 depending on response time and think time — that number, not the VU count, is what you report alongside your percentiles.

### Checks and assertions — where the test earns the word "test"

A script with requests but no checks is a load generator, not a load test. Every tool has two layers of validation and they answer different questions:

- **Checks / soft assertions** — evaluated per-request, inside the loop, and logged as pass/fail counts (e.g., k6's `check()`, Gatling's `.check()`, Locust's manual assertions inside a task with `catch_response=True`). These do *not* stop the run. They tell you "of 40,000 requests, 39,850 returned 200 and under 300ms, 150 didn't" — the shape of failure during the run.
- **Thresholds / assertions** — evaluated against the *aggregate* at the end (or continuously, for k6 thresholds), and they can fail the whole test run's exit code (e.g., k6 `thresholds`, Gatling `assertions`, Locust's exit-code-via-`--exit-code-on-error` or custom listener). This is what makes a load test CI-gateable (L09) — a threshold breach returns a non-zero exit code your pipeline can act on.

Both matter and they're not redundant: checks tell you *what* failed and roughly *how much*, thresholds tell you *whether the run as a whole passed*. A script that only has thresholds gives you a pass/fail with no diagnostic texture. A script that only has checks gives you diagnostics but nothing that fails a build.

## The workflow

1. **Name the one endpoint that matters.** Not the whole site — the single critical-path request your L01 claim is about (checkout POST, search query, login). If you can't name one endpoint in one sentence, you're not ready to script yet — go back to L01.
2. **Capture a real request.** Pull the actual request from your browser devtools network tab, an API client, or server access logs — real headers, real payload shape, real auth flow. Do not hand-write a guessed JSON body; production payloads have fields your guess will miss (and those missing fields sometimes take a different, faster code path than the real one).
3. **Pick the tool by team fit, not benchmark hype.** Use the anatomy table above. If your team already has a language home (JS, JVM, Python), default to the matching tool unless you have a specific protocol requirement (e.g., heavy WebSocket/MQTT work pushes toward Gatling; needing k6's browser-level metrics pushes toward k6).
4. **Decide closed vs. open model** based on what you're modeling (fixed user population vs. target arrival rate) — see above. Write this decision down in a comment at the top of the script; six months from now nobody will remember which one you picked or why.
5. **Parameterize the target rate/VU count as a variable, not a hardcoded literal** — an environment variable or CLI flag, so the same script can run smoke-sized (1 VU) in CI and full-scale (thousands of VUs/RPS) in staging without touching code.
6. **Write checks on every request**: status code, and at minimum one latency assertion. Add a schema/content check if the body's correctness matters (e.g., checkout response actually contains an order ID, not just a 200).
7. **Set thresholds** that encode your L01 claim as a machine-checkable condition — this is where "p95 < 300ms and error rate < 1%" becomes code, not prose.
8. **Run small first.** 1 VU, 1 iteration. Confirm the checks pass against a known-good baseline before you ever ramp up. A script that's broken at 1 VU is not more informative at 1,000 VUs — it's just broken faster.
9. **Ramp up locally against staging**, watch the tool's own console/summary output, confirm the shape of iteration count and check pass-rate looks sane, *then* hand it to L04/L05 for traffic-shape and ramping work.

## Produce the artifact

The artifact is a runnable script, one real endpoint, parameterized target rate, checks on status code and latency. Below is the same test expressed in each tool so you can compare anatomy directly — pick **one** to actually run for your artifact; don't build all three.

**k6** — open-model, arrival-rate, hitting a checkout endpoint:

```javascript
// checkout-load.js
import http from 'k6/http';
import { check } from 'k6';

const TARGET_RPS = Number(__ENV.TARGET_RPS || 20);
const BASE_URL = __ENV.BASE_URL || 'https://staging.example.com';

export const options = {
  scenarios: {
    checkout_traffic: {
      executor: 'constant-arrival-rate',
      rate: TARGET_RPS,
      timeUnit: '1s',
      duration: '5m',
      preAllocatedVUs: TARGET_RPS * 2,
      maxVUs: TARGET_RPS * 5,
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.01'],          // <1% errors
    'http_req_duration{name:checkout}': ['p(95)<300', 'p(99)<800'],
  },
};

export default function () {
  const payload = JSON.stringify({
    cart_id: 'cart_test_001',
    payment_token: 'tok_visa_test',
  });

  const res = http.post(`${BASE_URL}/api/checkout`, payload, {
    headers: { 'Content-Type': 'application/json' },
    tags: { name: 'checkout' },
  });

  check(res, {
    'status is 200': (r) => r.status === 200,
    'has order id': (r) => JSON.parse(r.body).order_id !== undefined,
    'latency under 300ms': (r) => r.timings.duration < 300,
  });
}
```

Run: `k6 run -e TARGET_RPS=50 -e BASE_URL=https://staging.example.com checkout-load.js`

**Gatling** (Java DSL, Gatling 3.9+) — same intent, closed-model rampUsers for comparison:

```java
import io.gatling.javaapi.core.*;
import io.gatling.javaapi.http.*;
import static io.gatling.javaapi.core.CoreDsl.*;
import static io.gatling.javaapi.http.HttpDsl.*;

public class CheckoutLoadSimulation extends Simulation {
  int targetUsers = Integer.parseInt(System.getProperty("TARGET_USERS", "50"));
  String baseUrl = System.getProperty("BASE_URL", "https://staging.example.com");

  HttpProtocolBuilder httpProtocol = http.baseUrl(baseUrl)
      .contentTypeHeader("application/json");

  ScenarioBuilder scn = scenario("Checkout")
      .exec(http("checkout")
          .post("/api/checkout")
          .body(StringBody("{\"cart_id\":\"cart_test_001\",\"payment_token\":\"tok_visa_test\"}"))
          .check(status().is(200))
          .check(jsonPath("$.order_id").exists())
          .check(responseTimeInMillis().lte(300)));

  {
    setUp(scn.injectOpen(rampUsers(targetUsers).during(60)))
        .protocols(httpProtocol)
        .assertions(
            global().failedRequests().percent().lt(1.0),
            global().responseTime().percentile(95).lt(300),
            global().responseTime().percentile(99).lt(800)
        );
  }
}
```

Run: `mvn gatling:test -DTARGET_USERS=50 -DBASE_URL=https://staging.example.com`

**Locust** — Python, decorated task, target rate driven by `--users`/`--spawn-rate` on the CLI:

```python
# checkout_load.py
import json
from locust import HttpUser, task, between, events

class CheckoutUser(HttpUser):
    wait_time = between(0.5, 1.5)

    @task
    def checkout(self):
        payload = {"cart_id": "cart_test_001", "payment_token": "tok_visa_test"}
        with self.client.post("/api/checkout", json=payload, catch_response=True, name="checkout") as res:
            if res.status_code != 200:
                res.failure(f"bad status {res.status_code}")
            elif res.elapsed.total_seconds() * 1000 > 300:
                res.failure(f"too slow: {res.elapsed.total_seconds()*1000:.0f}ms")
            elif "order_id" not in res.json():
                res.failure("missing order_id")
            else:
                res.success()

@events.quitting.add_listener
def check_thresholds(environment, **kwargs):
    stats = environment.stats.total
    if stats.fail_ratio > 0.01:
        environment.process_exit_code = 1
    if stats.get_response_time_percentile(0.95) > 300:
        environment.process_exit_code = 1
```

Run headless: `locust -f checkout_load.py --host=https://staging.example.com --users=50 --spawn-rate=5 --run-time=5m --headless`

Whichever one you pick, confirm three things before you consider the artifact done: (a) it runs at TARGET=1 and every check passes against staging, (b) the threshold/assertion actually fails the process (non-zero exit code) when you deliberately point it at a bad endpoint — test your own gate, or it's decorative, and (c) the target rate is a parameter, not a hardcoded number, so L04 and L05 can drive it without editing the script body.

## Pitfalls

- **No checks at all.** A script that just fires requests and reports "0 errors" because it never actually inspected the response is not evidence of anything — it's a request that always "succeeds" because nothing was asked of it.
- **Checks that only look at status code.** A 200 with an empty body, a 200 with the wrong order total, a 200 that silently degraded to a cached stale response — all invisible if you don't check the payload shape too.
- **Testing an unauthenticated or cache-friendly path** because it's easier to script than the real, authenticated, cache-busting critical path. This produces a beautiful graph that measures your CDN, not your service.
- **Hardcoding the VU/RPS number in the script body.** You'll copy-paste this script for the next test and forget to change it, or L09 CI won't be able to run it at smoke-scale.
- **Confusing closed and open models and not saying which one you used.** Reporting "we sustained 500 concurrent users" from a closed-model VU test tells you nothing about RPS if response time varied — and reporting "we hit 500 RPS" from a script that was actually VU-capped is simply false.
- **Reusing the same test data for every iteration** (same cart ID, same user ID) so the server's cache or dedup logic gives you an unrealistically fast/cheap path. Parameterize test data too, not just rate.
- **JVM/interpreter warm-up skew in Gatling and k6 reports.** The first several seconds of a run include class-loading/JIT warm-up or interpreter cold-start; either discard the warm-up window from your percentile calculation or run long enough that it's statistically negligible.
- **Running the load generator on the same box as the thing you're testing**, or on a laptop over home wifi, and attributing the resulting latency to the server. The generator itself needs enough CPU/network headroom to not be the bottleneck — verify generator-side CPU/network utilization, not just target-side.
- **Locust's GIL/greenlet ceiling silently capping your load** without an obvious error — CPU-bound Python work in your task function (e.g., heavy JSON processing, crypto) blocks the event loop for every greenlet on that worker. If Locust's achieved RPS plateaus well below target with headroom on the target server, suspect the generator, not the system under test, and either move to distributed workers (`--master`/`--worker`) or a lighter task body.
- **Forgetting to test the threshold logic itself.** A threshold that's never been proven to fail is a threshold you don't actually trust yet.

## Terms used

- **Virtual user (VU):** One simulated concurrent user/session in the load tool, implemented as a goroutine (k6), actor (Gatling), or greenlet (Locust) — not an OS thread or process.
- **Iteration:** One full pass through the test script body by a single VU; the true unit of "one simulated user action," distinct from and usually more meaningful than raw VU count.
- **Closed model:** A load-generation mode where a fixed number of VUs loop request→wait→next; throughput emerges from response time and is self-limiting under server slowdown.
- **Open model / arrival-rate model:** A load-generation mode where the tool targets a fixed rate of new request arrivals regardless of how fast prior requests complete, closer to how independent real users actually arrive.
- **Check (soft assertion):** A per-request pass/fail evaluation (status code, body content, latency) that's logged and counted but does not itself fail the test run.
- **Threshold / assertion:** An aggregate, end-of-run (or continuous) condition on a metric (e.g., p95 latency, error rate) whose failure can flip the test process's exit code — the mechanism that makes a load test CI-gateable.
- **Protocol support:** Which application-layer protocols a tool can natively drive (HTTP/1.1, HTTP/2, WebSocket, gRPC, MQTT, etc.) — a hard constraint that can eliminate a tool choice before team-fit is even considered.
- **Team fit:** The practical match between a tool's scripting language/paradigm and the language(s) a team already reads, writes, and debugs in production — treated here as a first-class selection criterion, not an afterthought.
- **Distributed/master-worker mode:** Running a load test across multiple machines coordinated by one controller, needed when a single generator box can't produce enough load without becoming the bottleneck itself.
- **Warm-up skew:** Distortion in early-run latency measurements caused by JIT compilation, connection pool establishment, or interpreter cold-start rather than the system under test.

## Going deeper

- k6 docs: executors reference (especially `constant-arrival-rate` vs `constant-vus`) — the clearest place to see closed vs. open modeled explicitly as configuration.
- Gatling docs: "Injection profiles" — `atOnceUsers`, `rampUsers`, `constantUsersPerSec`, `rampUsersPerSec` — and the Simulation/Scenario/HTTP protocol split.
- Locust docs: "Writing a locustfile" and the `--headless`/master-worker distributed mode section.
- Neil Gunther's writing on closed vs. open queueing models is the theoretical backbone for why this distinction changes what a test can and can't tell you (goes deeper in L06 on coordinated omission).
- Sibling lessons: [[./L01-load-test-is-a-question.md]] for the claim this script is meant to falsify, [[./L02-percentiles-tails-and-slis.md]] for why the threshold values are p95/p99 and not the mean, [[./L04-traffic-shape-flat-hammer-lies.md]] for turning this single-endpoint script into a realistic multi-endpoint mix, [[./L09-continuous-performance-testing.md]] for wiring the threshold exit code into a CI gate.
- Related corpus guides: `../testing-strategy/_index.md` for where load tests sit relative to unit/integration/e2e; `../testing-in-ci/_index.md` for pipeline integration patterns; `../backend-performance/_index.md` for what's actually happening server-side when these checks start failing.
