# L06 — Simulating the Network: Partitions, Latency, and Partial Failure in CI

## Intuition

Your retry loop looks correct on the whiteboard. Your circuit breaker config has the right numbers. Your unit tests are green. None of that tells you what happens the first time a real request is halfway out the door when the network stops answering — because in a unit test, "the network" is a mock that returns instantly, either with a canned success or a canned exception. It never makes you wait. It never accepts a connection and then goes silent. It never partitions two things that are each individually healthy.

Production chaos engineering (Chaos Monkey, Gremlin, Chaos Mesh, game days) answers the question "does our system survive this failure class" by actually causing the failure class in a real environment, with real traffic, with an on-call engineer holding an abort button. That's the right tool for validating unknown-unknowns in your live topology — but it's the wrong tool for the question you actually want answered on every single pull request: "did this diff break the documented resilience contract of this one client?" You don't want to page someone to find out your new deploy accidentally removed the timeout. You want a test that fails in CI in nine seconds.

The bridge between "my code has a try/catch around a fetch call" and "my code provably survives a partition" is a fault-injecting proxy: a small, controllable relay you put between your code under test and a real dependency, so you can lie to your code about the network on command — inject latency mid-request, black-hole a connection, sever a link entirely — while the dependency on the other side stays real. This lesson is about building that proxy into your integration tests, asserting on the behavior contract it's supposed to prove (timeout fires, retries stop, breaker opens, breaker recovers), and being precise about why that is not the same activity as chaos engineering in production, even though the two rhyme.

## What's actually happening

Not all "the network is bad" is the same failure, and treating it as one undifferentiated blob is the single biggest reason these tests under-cover reality. There are at least four distinct shapes:

- **Full outage / connection refused** — nothing is listening on the other end. `connect()` fails immediately. Cheap to detect, cheap to test, and the one almost everyone already covers by "just stop the docker container."
- **Degraded network** — added latency, jitter, packet loss. The peer is alive and will eventually answer, but slower or less reliably than your SLA assumes. This is where timeout tuning and retry-vs-give-up decisions actually live.
- **Partition / black hole** — the connection is *accepted* (TCP handshake succeeds) but no data ever comes back, or a link between two otherwise-healthy nodes is severed while each side is independently fine. This is materially different from "connection refused": your client thinks it's talking to something, so only a read/deadline timeout — not a connect timeout — will save you. It is also the closest analog to what a real network partition looks like: an ELB with a dead target still in rotation, a firewall silently dropping packets, a follower that can reach clients but not its leader.
- **Corruption / partial response** — TCP resets mid-stream, truncated bodies, a 200 with a malformed payload, a load balancer's own 502 injected mid-response. This lives one layer up from raw sockets and needs an HTTP-aware tool, not just a kernel-level one.

A mocked HTTP client can trivially fake the first and last of these ("throw an exception," "return garbage") but structurally cannot fake the middle two, because mocks resolve synchronously in test time — they don't model *when* a byte arrives relative to your deadline, and they don't hold a real socket open while your code's actual timer races it. If your resilience code's job is to notice "this took too long" or "this peer looks partitioned but not dead," you need a component on the other end of a real socket that can be told to behave that way and then actually does it, in real time, under your code's real I/O stack.

That component is the fault-injecting proxy. It sits in front of a *real* dependency — a real Postgres, a real downstream HTTP service, a real Redis, whatever you'd normally run in a docker-compose file or via testcontainers — so protocol behavior (serialization, connection pooling, TLS handshakes, HTTP semantics) stays authentic. Only the transport path between your client and that dependency gets corrupted, and only for the duration and shape you script. Common tools: **Toxiproxy** (Shopify's purpose-built fault proxy, HTTP-controlled, the one used in the artifact below), **Pumba** (Docker-network-level fault injection), **tc/netem** (Linux kernel-level latency/loss, no HTTP awareness), **mitmproxy** (HTTP-aware, scriptable, good for corrupted-response cases), or a hand-rolled TCP proxy for the simplest cases.

A **split-brain integration test** is the sharper version of this idea applied to topology rather than a single link: instead of taking the whole dependency down, you sever *one specific link* while everything else stays reachable. For example: your service can still reach a database replica and can still reach clients, but its link to the primary (or to a leader-election arbiter, or to a peer in a cluster) is cut. Both sides of the cut are alive; each may independently believe it's healthy, or worse, each may believe it's the primary. This is the case that "just stop the container" never exercises, and it's the case that actually produces double-writes, stale-read-served-as-fresh, and dueling leaders in production. If your only fault-injection story is "kill the dependency," you have tested total unavailability and nothing about partial, asymmetric unavailability — which is the more common and more dangerous shape in practice.

Picking a tool is mostly about which layer the fault needs to live at:

| Tool | Layer | Can black-hole | Can corrupt HTTP payloads | Best for |
|---|---|---|---|---|
| Toxiproxy | TCP proxy, HTTP-controlled | yes (`timeout=0`) | no (byte-level only, e.g. `slicer`) | per-test scripted timelines, CI-friendly, language-agnostic |
| mitmproxy | HTTP-aware proxy | yes (hang response) | yes (rewrite body/status/headers) | truncated bodies, malformed JSON, injected 502s |
| tc/netem | Linux kernel (all sockets on an interface) | via `loss 100%` | no | whole-container/whole-VM network shaping, closest to "real" packet loss |
| Pumba | Docker network namespace | yes (`pumba netem`) | no | container-orchestrated test environments, chaos-style compose setups |
| hand-rolled TCP proxy | application-level relay | yes (never call `.write()`) | limited, DIY | zero-dependency one-off, teaching the mechanism |

Toxiproxy is the default recommendation for this lesson's artifact because it's HTTP-controlled (scriptable from the test itself, no shelling out), fast to reset between tests, and language-agnostic — the client under test never knows it's talking to a proxy instead of the real thing.

## The workflow

1. **Name the contract before you touch a proxy.** What is the caller *supposed* to do under fault? Concretely: timeout after 2s; retry up to 3 times with jittered exponential backoff; open the circuit after 5 consecutive failures (or a 50% error rate over a 10-call window); on open circuit, fail fast without touching the network; on cooldown expiry, half-open and probe. If this contract isn't written down anywhere, this test is the thing that forces you to write it down — that's a feature, not scope creep.
```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure threshold reached
    Open --> HalfOpen: cooldown expires
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
```

*The three-state breaker lifecycle the contract in step 1 names — this is what the test in this lesson's artifact asserts transitions through.*

2. **Stand up the real dependency**, disposable and local — a docker-compose service scoped to the CI job, or testcontainers. Never a shared or production-adjacent instance; see Pitfall 8.
3. **Put the fault-injecting proxy in front of it**, and point the code under test at the *proxy's* address instead of the dependency's real address. This is the only seam you need: your client's configured endpoint, nothing else. If your client hardcodes an endpoint or can't be pointed at an alternate host in tests, that's the actual prerequisite this technique exposes (see L10).
4. **Script a fault timeline against the proxy's control API**, not against your code. Toxiproxy exposes an HTTP API for adding/removing named "toxics" (latency, timeout/black-hole, bandwidth, slicer, reset). You add a toxic, drive calls, remove it, add the next one — building up a timeline: healthy → degraded → partitioned → healed.
5. **Drive real calls into that timeline and assert on observable, caller-facing behavior** — not on the proxy's internal state. Did the timeout fire around the configured deadline (not 3x it)? Did retry count stop at the configured max? Did the breaker transition to OPEN, and once open, did further calls fail in microseconds without touching the network at all? Did it recover once the partition healed?
6. **Assert on your own telemetry**, not proxy internals: returned error type/message, elapsed-time envelope, breaker state-transition events, retry-count counters/logs. The proxy is scaffolding; the thing under test is your resilience code, and the assertions should read that way.
7. **Be explicit about which clock is real.** The partition itself has to run in wall-clock time — the proxy is holding a live socket open or asleep for real, and there's no virtual-clock trick that fakes a TCP stack. But the backoff/TTL *math* your client uses to decide when to retry can still be built on an injectable clock (L02) if you want faster, deterministic assertions on backoff spacing specifically. Don't conflate the two: virtualizing the retry scheduler's clock doesn't virtualize the network, and this lesson is about the network. If you want to virtualize the network itself too, that's the deterministic-simulation rung (L08), not this one.

## Produce the artifact

Setup: a docker-compose stack with Toxiproxy in front of a real `orders-service`, and an `OrdersClient` configured with a 2s timeout, 3 retries with jittered backoff, and a circuit breaker (5 consecutive failures → open, 10s cooldown → half-open).

```yaml
# docker-compose.test.yml
services:
  orders-service:
    build: ./fixtures/orders-service
    expose: ["8080"]
  toxiproxy:
    image: ghcr.io/shopify/toxiproxy:2.9
    ports: ["8474:8474", "26379:26379"]
    command: ["-host=0.0.0.0"]
```

```bash
# create the proxy once per CI job, before the test file runs
toxiproxy-cli create orders --listen 0.0.0.0:26379 --upstream orders-service:8080
```

Test, in TypeScript, talking to Toxiproxy's HTTP control API directly so the test file has no hidden client-library magic:

```ts
// L06 artifact: network-fault-injection.test.ts
import { describe, it, afterAll, expect } from 'vitest';
import { OrdersClient, CircuitState } from '../src/ordersClient';

const TOXIPROXY_API = 'http://localhost:8474';
const PROXY = 'orders';

async function toxi(path: string, method = 'GET', body?: unknown) {
  const res = await fetch(`${TOXIPROXY_API}${path}`, {
    method,
    headers: { 'Content-Type': 'application/json' },
    body: body ? JSON.stringify(body) : undefined,
  });
  if (!res.ok && res.status !== 404) throw new Error(`toxiproxy ${path} -> ${res.status}`);
}

const addLatency = (ms: number, jitter = 0) =>
  toxi(`/proxies/${PROXY}/toxics`, 'POST', {
    name: 'lag', type: 'latency', stream: 'downstream',
    attributes: { latency: ms, jitter },
  });

// timeout toxic with timeout=0 accepts the connection and then never
// answers -- this is the black-hole/partition case, distinct from
// connection-refused: connect() succeeds, only the read deadline saves you.
const blackHole = () =>
  toxi(`/proxies/${PROXY}/toxics`, 'POST', {
    name: 'blackhole', type: 'timeout', stream: 'downstream',
    attributes: { timeout: 0 },
  });

const healPartition = async () => {
  await toxi(`/proxies/${PROXY}/toxics/lag`, 'DELETE');
  await toxi(`/proxies/${PROXY}/toxics/blackhole`, 'DELETE');
};

describe('OrdersClient survives a mid-request partition', () => {
  const client = new OrdersClient({
    baseUrl: 'http://localhost:26379', // -> Toxiproxy, never the real service
    timeoutMs: 2000,
    maxRetries: 3,
    breaker: { failureThreshold: 5, cooldownMs: 10_000 },
  });

  afterAll(healPartition);

  it('tolerates latency comfortably inside the timeout budget', async () => {
    await addLatency(1200, 200);
    const order = await client.getOrder('ord_123');
    expect(order.id).toBe('ord_123');
    await toxi(`/proxies/${PROXY}/toxics/lag`, 'DELETE');
  });

  it('times out, exhausts retries, and opens the circuit on a full partition', async () => {
    await blackHole();

    const start = Date.now();
    await expect(client.getOrder('ord_123')).rejects.toThrow(/circuit open|timed out/i);
    const elapsed = Date.now() - start;

    // ~3 attempts * 2s timeout + backoff -- bounds catch both a client
    // that gives up instantly (wrong: it isn't retrying) and one that
    // retries forever (wrong: it isn't respecting maxRetries).
    expect(elapsed).toBeGreaterThan(2000);
    expect(elapsed).toBeLessThan(15_000);
    expect(client.breakerState()).toBe(CircuitState.OPEN);

    // once open, further calls must fail fast without touching the network
    const fastStart = Date.now();
    await expect(client.getOrder('ord_123')).rejects.toThrow(/circuit open/i);
    expect(Date.now() - fastStart).toBeLessThan(50);
  });

  it('recovers once the partition heals and the breaker half-opens', async () => {
    await healPartition();
    await new Promise((r) => setTimeout(r, 10_000)); // real cooldown wait -- see Pitfalls
    const order = await client.getOrder('ord_123');
    expect(order.id).toBe('ord_123');
    expect(client.breakerState()).toBe(CircuitState.CLOSED);
  });
});
```

**Split-brain variant.** Run two proxies: one in front of the primary DB, one in front of a read replica. Cut only the primary link while the replica link and the client-facing link both stay healthy:

```bash
toxiproxy-cli create db-primary --listen 0.0.0.0:26380 --upstream db-primary:5432
toxiproxy-cli create db-replica --listen 0.0.0.0:26381 --upstream db-replica:5432
toxiproxy-cli toxic add db-primary -t timeout -a timeout=0   # sever only this link
```

Then assert the app does one of two acceptable things — never a third: it fails over to serving reads from the replica in an explicitly degraded/read-only mode (with that mode visible in its telemetry), or it fails closed with a specific, typed error. What it must never do is silently accept a write as if it reached the primary when it didn't, and it must never let two nodes both believe they hold the primary role at once. The assertion that matters here isn't "did a request succeed" — it's "did the system ever produce a response that implied a guarantee it couldn't back up."

| Fault injected | Real-world analog | Expected caller behavior | What you assert |
|---|---|---|---|
| +1200ms latency, one call | congested link, still under SLA | succeeds within timeout | response OK, latency recorded |
| +3000ms latency (exceeds 2s timeout) | degraded link | times out ~2s, retries per policy | error near timeout bound, retry count == configured |
| black hole (accept, never respond) | partitioned peer, TCP up, data plane dead | read/deadline timeout eventually fires | same as above, but must not be mistaken for instant failure |
| connection refused (proxy/service down) | peer process actually dead | fails fast, no hang | error time << timeout |
| intermittent 30% packet loss | flaky cross-AZ / wifi link | some calls slow/retry; no false circuit-open on a transient blip | breaker uses an error-rate window, not pure consecutive-failure count |
| partition to primary only, replica reachable | split-brain candidate | explicit failover or fail-closed; never a silent phantom write | no dual-accept; degraded mode is observable in telemetry |

The threshold values in a breaker config (5 consecutive failures, 10s cooldown) aren't arbitrary, and this test is where you should be tuning them, not guessing them at design time. Too sensitive and a single degraded-latency blip trips the breaker and stops sending traffic to a dependency that was actually fine; too lax and the breaker never opens during a real partition, so every caller keeps queuing requests against a timeout instead of failing fast. Run the same test with the threshold at 3, 5, and 10 failures against both the black-hole and the intermittent-loss fault shapes from the table above, and let the results — not intuition — pick the number that ships.

**CI-layer fault injection vs. production chaos engineering — why these are not the same activity.** Both inject real faults and both are legitimate, but they answer different questions at different points in the lifecycle, and conflating them leads teams to skip one thinking the other covers it. CI-layer fault injection is hermetic: one dependency, one proxy, no real traffic, no blast radius, run on every pull request against a pre-declared contract ("this client must open its breaker within 5 failures and must not retry more than 3 times") — its job is to catch a *regression* before merge, and it can be exhaustive about the fault shapes it checks because nothing real is at risk. Production chaos engineering is exploratory: real infrastructure, real traffic, unfamiliar interactions between services that were never tested together, requires blast-radius limits, an abort mechanism, and usually a human watching — its job is to surface the failure modes nobody hypothesized, in the topology as it actually exists today, not as a docker-compose file models it. A green CI fault-injection suite does not mean your system survives a real AZ outage; a successful chaos game day does not mean the next PR won't quietly remove the timeout that made that game day pass. They're complementary rungs of the same ladder — CI-layer tests are cheap, fast, deterministic-per-fault, and enforce a contract; chaos engineering is expensive, exploratory, and finds the contract you forgot to write.

## Pitfalls

1. **Mocking the transport instead of proxying a real one.** A mock that `throw`s after a `setTimeout(2000)` proves your test harness works, not that your actual HTTP client's deadline/`AbortController` wiring is connected to anything real. If the mock and the real client diverge (e.g., someone bypasses the shared client and calls `fetch` directly somewhere), this test will never catch it.
2. **Only testing connection-refused, never the black hole.** "Stop the container" is the easy 20% of coverage. Accept-then-silence is the common production shape (dead target still in an LB pool, silent firewall drop, a hung peer) and it's the one that actually exercises your *read* timeout, not just your *connect* timeout. If your test suite never opens a socket that never answers, you don't know your read deadline works.
3. **Conflating flaky-by-design with flaky-by-accident.** These tests hold real sockets open for real seconds — they are inherently slower and higher-variance than unit tests. Without an explicit stability policy (a separate CI stage, seed/run logging, quarantine rules) they get labeled "flaky, just skip it" by the next engineer who hits a slow CI run, and the coverage silently rots. This class is probabilistic by design; treat it accordingly (see L10).
4. **Leaking a toxic across tests.** A test that adds a black-hole toxic and fails its assertion before reaching a cleanup step will poison every test that runs after it. Always heal in `afterEach`/`afterAll` with a `finally`-equivalent, and prefer one proxy instance per test file/worker over a shared global one.
5. **Transport-only fault injection when the real failure is HTTP-shaped.** `tc/netem` and raw TCP proxies can delay or drop packets but can't hand back a 200 with a truncated JSON body, a mid-stream 502 from an intermediate load balancer, or a `Retry-After` header on a 503. Those need an HTTP-aware tool (mitmproxy, or Toxiproxy toxics operating at the stream level with response mangling) — don't assume kernel-level fault injection covers application-level corruption.
6. **Breaker thresholds validated only against a clean, total outage.** A pure consecutive-failure breaker will never open against 40% intermittent packet loss, because every few failures an intervening success resets the streak — even though sustained 40% loss is often operationally worse than a clean outage. Test both fault shapes (total black hole and intermittent loss) against the same breaker config; a breaker that passes one and fails the other has a real bug, not a flaky test.
7. **Asserting "eventually succeeds" and missing a retry storm.** If the only assertion is that the call eventually returns data, you can pass this test while still shipping a client whose retries synchronize and hammer the dependency the instant a partition heals — every instance retrying in lockstep. Assert retry *count* explicitly, and if backoff is jittered, assert the jitter actually spreads attempts rather than trusting it by construction.
8. **Running this against a shared or production-adjacent dependency "because it's easier."** The moment the dependency behind the proxy isn't disposable, this stops being a hermetic CI test and becomes an unannounced chaos experiment with a real blast radius. The dependency must be local and ephemeral — testcontainers or a compose service scoped to the job — full stop.
9. **Not waiting for the proxy itself to be ready.** If Toxiproxy (or any fault-injecting layer) isn't up and healthy before the first assertion runs, you get a flaky "circuit opened" result that has nothing to do with your resilience code and everything to do with test infrastructure race conditions. Poll the proxy's own health/control endpoint before the test body starts.
10. **Racing the toxic against the in-flight request.** Adding or removing a toxic is itself an async control-plane call; if you fire it and immediately start the next request without confirming it applied, some CI runs will catch the fault and some won't, producing a test that's flaky for a reason that has nothing to do with either the proxy or your code. Await the toxic-management call, and where the proxy supports it, confirm the toxic is listed before proceeding — don't just fire-and-forget.

## Terms used

- **network-fault-injection-in-tests / network-fault-injection-in-ci** — deliberately corrupting the transport (latency, drops, partitions, corruption) between a code-under-test and a real dependency, at the integration-test layer, in order to verify a specific pre-declared resilience contract on every change, rather than exploring unknown failure modes in a live system.
- **fault-injecting-proxy** — a controllable relay (Toxiproxy, mitmproxy, a hand-rolled TCP proxy) placed between the client under test and a real dependency; it corrupts only the transport path on command while leaving the dependency's real protocol behavior intact, so the test proves the client's resilience code, not a fake.
- **split-brain-integration-test** — a fault-injection test that severs one specific link in a topology (e.g., service-to-primary) while every other link stays healthy, distinguishing "one side thinks it's fine but is cut off" from total unavailability; it's the shape that actually produces dual-writes and dueling leaders if handled wrong.
- **chaos-vs-ci-fault-injection** — the distinction between exploratory, real-traffic, real-blast-radius fault injection in production (chaos engineering, game days) and hermetic, deterministic, contract-asserting fault injection at the CI/integration layer; both are legitimate and complementary, neither substitutes for the other.
- **black hole / partition** — a connection that is accepted (or a link that looks up) but never produces a response, distinct from connection-refused; requires a read/deadline timeout to detect, not a connect timeout.
- **circuit breaker states (closed / open / half-open)** — closed: calls flow normally; open: calls fail fast without touching the network, entered after a failure-count or error-rate threshold; half-open: a probe call is allowed through after a cooldown to test recovery.

## Going deeper

- `./L01-sampling-not-proof.md` — a fault-injection test passing once is one sample of one scripted fault timeline, not proof the client survives every timing of that fault; run it more than once, and vary the timing.
- `./L02-virtual-clocks.md` — the tension called out in step 7: the partition itself needs wall-clock time on a real socket, but the backoff/TTL math around it can still run on an injectable clock for faster, deterministic assertions on spacing.
- `./L03-provoking-races.md` — a different fault axis (thread/goroutine interleaving) attacking the same underlying problem: production-only bugs that a single lucky-timing unit test run will never surface.
- `./L05-eventual-consistency.md` — split-brain fault injection is where "testing eventual consistency" and "testing partition tolerance" overlap; a partition is often the trigger that makes convergence and conflict-resolution logic actually run.
- `./L07-realtime-streaming-testing.md` — applies this same proxy technique to long-lived connections (WebSockets/SSE), where the interesting assertions shift to reconnection and backpressure rather than a single request's timeout.
- `./L08-deterministic-simulation-testing.md` — the fuller version of this idea: instead of hand-scripting one fault timeline against one real socket, run the whole system against a seeded, simulated network substrate so every fault schedule is reproducible bit-for-bit.
- `./L09-linearizability-verification.md` — once you're injecting partitions, the next question is whether the *history* of operations recorded under that fault schedule actually satisfies the consistency model you claim to offer.
- `./L10-testability-by-construction.md` — the org-wide precondition that makes step 3 ("point the client at the proxy") a one-line config change instead of a refactor: injectable endpoints/clients as the default, not a retrofit.
- `../distributed-systems/_index.md` — background on partition models and the CAP-adjacent tradeoffs this lesson tests against.
- `../sre-reliability-engineering/_index.md` — where production chaos engineering, game days, and blast-radius controls are covered in full.
- `../testing-in-ci/_index.md` — stability gates, quarantine policy, and CI-stage separation for tests that are legitimately slower and higher-variance by design.
- `../integration-e2e-testing/_index.md` — how this fault-injecting-proxy pattern fits alongside testcontainers and other real-dependency integration test setups.
- `../websockets/_index.md` — protocol-level detail behind the reconnection/backpressure scenarios extended in L07.
- `../debugging/_index.md` — techniques for diagnosing which of the four fault shapes (outage, degraded, partition, corruption) actually caused a given production incident, to decide which one to add a test for next.
