# The Execution Model and Cold Starts
> A serverless environment is created and initialized once, then reused for many calls — the first call always pays the setup bill.

**Tier:** 3/10 - The Cold Start | **Lesson handle:** `execution-model-cold-starts`

## Intuition

Imagine a pop-up coffee stand that only exists when a customer walks up. The stand's owner doesn't keep the stand assembled 24/7 — that would waste money on rent for a space that's empty most of the time. Instead, when a customer arrives, the owner has to drive the cart in, set up the espresso machine, grind fresh beans, and warm up the milk steamer. That setup takes a couple of minutes. But once it's set up, the owner leaves the stand assembled for a while — if another customer shows up in the next ten minutes, they get served instantly because the machine is already hot.

That's the entire mental model for a serverless execution environment. The "cart being assembled" is a **cold start**: a brand-new sandbox is provisioned, your runtime boots, your code is loaded, and anything in your top-level (outside the handler) runs once. The "machine staying hot" is a **warm start**: the same sandbox, with the same loaded code and open connections, gets reused for the next invocation, skipping all of that setup.

The lesson from Lesson 1 was that you don't provision or keep a server alive. This lesson is the fine print on that promise: "no server to keep alive" doesn't mean "no setup cost ever" — it means the platform hides the server from you, but the *cost of creating one* still exists, and it lands on whichever request happens to trigger it.

## What's actually happening

When your function is invoked and there is no existing environment able to handle it, the platform does the following, in order, before your business logic runs a single line:

1. **Provision** a compute sandbox (in AWS Lambda's case, a lightweight microVM) — this means allocating CPU, memory, and network namespace for it.
2. **Download and mount your code** (and any layers/dependencies) into that sandbox.
3. **Start the language runtime** — boot the JVM, start the Node.js or Python interpreter, initialize the .NET or Go runtime, etc.
4. **Run your initialization code** — anything you wrote outside the handler function: imports, SDK client construction, config loads, DB connection setup, model loads, etc.
5. **Invoke the handler** with the actual event — *only now* does your business logic run.

Steps 1-4 are the cold start. Step 5, and every subsequent invocation that reuses this same sandbox, is a warm start — steps 1-4 are skipped entirely, and the request goes straight to your handler with the initialized state already sitting in memory.

The critical design fact that falls out of this: **the platform does not tear the sandbox down after every single request.** It keeps it around, idle, for some period of time, hoping another request for the same function will arrive before it decides to reclaim the resources. If a request does arrive while it's still warm, that request effectively skips the entire setup phase. If no request arrives in time, or if the platform needs the resources back, the sandbox is frozen or destroyed, and the *next* request has to start the process over.

This produces a very specific mental split for your code:

- **Init-time code** (outside the handler) runs once per environment lifetime. It's amortized across every warm invocation that environment ever serves.
- **Handler code** runs once per invocation, cold or warm, every time.

Anything expensive that you put in the handler pays its cost on *every single request*, forever. The same expensive thing put in init code pays its cost once, then rides free on every warm invocation after that — until the environment eventually dies and a new cold start happens.

```mermaid
stateDiagram-v2
    [*] --> NoEnvironment
    NoEnvironment --> Initializing: request arrives, no warm env
    Initializing --> HandlerRunning: init code finishes (cold start)
    HandlerRunning --> Idle: response returned
    Idle --> HandlerRunning: next request arrives (warm start)
    Idle --> Frozen: platform reclaims/pauses
    Frozen --> HandlerRunning: resumed (fast, init skipped)
    Idle --> Destroyed: idle timeout / scale-down
    Destroyed --> [*]
    HandlerRunning --> Destroyed: platform recycles env
```
**One environment cycles through many warm invocations between the cold start that created it and the eventual teardown that ends it.**

A few things worth being precise about, since this is where a lot of hand-wavy explanations go wrong:

- **You cannot predict or control exactly when an environment gets destroyed.** Idle timeouts, deploys, scale-down events, and platform-internal rebalancing can all end an environment's life. You should treat "how long will this stay warm" as an implementation detail you tune around, not something you architect a hard guarantee on.
- **Warmth is per-environment, not per-function.** If your function is handling 50 concurrent requests, the platform is running roughly 50 separate environments (see Lesson 5 on concurrency), and each one has its own cold-start/warm-start history. A function can be "warm" for one concurrent stream of traffic and still cold-start a brand-new environment for a simultaneous burst.
- **Cold start duration depends on what you're initializing.** A "hello world" function in a lightweight runtime might add tens of milliseconds. A function that loads a large ML model, opens several database connections, or boots a heavyweight framework at startup can add seconds. The variance is almost entirely in step 4 (your init code) and, to a lesser extent, step 3 (runtime boot, which varies by language — compiled/interpreted runtimes generally boot faster than JVM-style runtimes that need to warm up their own execution engine).
- **This is a documented, expected characteristic of the model, not a bug.** AWS Lambda's own execution model documentation describes exactly this create-initialize-reuse lifecycle, and explicitly recommends moving expensive setup out of the handler and into the initialization scope for this reason.

## The workflow (copy this)

When you write a serverless handler, sort every line of your function into one of two buckets, and place it accordingly:

1. **Identify what's expensive and reusable.** SDK/client construction (DB clients, HTTP clients, cache clients), reading config/secrets that don't change per-request, loading static reference data or ML model weights, opening a connection pool. Ask: "would every invocation get the same result if I ran this once and kept it around?" If yes, it belongs in init.
2. **Move that code above/outside the handler function**, at module scope, so it executes during the init phase — once per environment — not once per request.
3. **Keep the handler itself to per-request work only**: read the event, use the already-initialized clients/connections, do the actual business logic, return a response. Nothing in the handler should construct a new client or open a new connection that init code could have made once.
4. **Never cache per-request or mutable request-specific state at module scope** — that state will leak into the *next* request on the same warm environment, because the sandbox (and its memory) survives across invocations. Only cache things that are safe to reuse identically across requests (this ties directly into Lesson 4's statelessness rule: nothing request-specific should outlive the request, but stable resources like connections *should* outlive the request, on purpose).
5. **Test cold and warm separately if latency matters.** A benchmark run entirely against a kept-warm function will hide your true worst-case (first-hit) latency. If your use case is latency-sensitive (a synchronous HTTP API, for instance), deliberately measure a cold invocation, not just steady-state throughput.
6. **If cold-start latency is unacceptable for your use case, that's a separate, later concern** — mitigations like provisioned concurrency exist, but they're a cost/complexity tradeoff covered in Lesson 9, not something to reach for by default. First, exhaust "keep the handler lean" as your lever; it's free and it's the highest-leverage fix available to you.

## Produce the artifact

Take any serverless handler you've written (or the shape below) and split it explicitly into init vs. handler, with a comment marking the boundary. This is language-agnostic — the shape is what matters:

```python
# ---- INIT (runs once per environment, on cold start) ----
import boto3
import json

dynamodb_client = boto3.client("dynamodb")   # expensive: network handshake, credential resolution
CONFIG = load_static_config()                 # expensive-ish: file/parse work, but per-env constant

# ---- HANDLER (runs once per invocation, cold or warm) ----
def handler(event, context):
    item_id = json.loads(event["body"])["id"]           # cheap, per-request
    response = dynamodb_client.get_item(                # reuses the client made above — no new connection
        TableName=CONFIG["table_name"],
        Key={"id": {"S": item_id}},
    )
    return {"statusCode": 200, "body": json.dumps(response.get("Item", {}))}
```

The artifact to produce for yourself: take a function you've written (or will write) for this course's project, and explicitly annotate each line as `# INIT` or `# PER-REQUEST`. If you find a client construction, connection open, or config load living inside the handler, that's a concrete bug to fix — move it above the handler. If you find yourself wanting to write to a module-level variable *inside* the handler and read it back on a later request, stop — that's accidentally relying on warm-start memory persistence as a feature, which is fragile (the next request might land on a different, cold environment with none of that state) and is exactly what Lesson 4 tells you not to do.

## Pitfalls

- **Putting client/connection construction inside the handler.** This is the single most common cold-start-adjacent mistake — it means you pay setup cost on *every* invocation instead of once per environment, silently multiplying your latency and (in DB cases) contributing to the connection-exhaustion problem covered in Lesson 6.
- **Treating warm-start reuse as a *guarantee* of state persistence.** It's an optimization the platform does when convenient, not a contract. Code that "happens to work" because it read a variable set on a previous invocation will break unpredictably the moment a request lands on a fresh cold environment — which can happen at any time, especially during traffic spikes when many new environments are created at once.
- **Benchmarking only warm invocations.** If you load-test with sustained traffic, you'll never see a cold start and will underestimate real-world tail latency, especially for low-traffic or spiky functions where cold starts are common, not rare.
- **Assuming all runtimes cold-start equally.** Interpreted/compiled runtimes generally boot faster than heavier managed runtimes that do more work at startup. If cold-start latency matters for your use case, runtime choice is part of the design conversation, not an afterthought.
- **Doing per-request-varying work in init scope.** Init code runs once and its result is reused by every subsequent warm invocation on that environment — so init code must produce something valid for *every* future request, not just the first one. Loading a user-specific value at init time, for example, would incorrectly serve that same value to different users on later warm invocations.
- **Ignoring that concurrent requests get separate environments.** Don't assume that because your function is "warm," a simultaneous burst of new concurrent requests will also be warm — each concurrent execution needs its own environment, and new concurrency means new cold starts (detailed in Lesson 5).

> **Common misconception:** "Cold starts mean serverless is always slower than a normal server." In practice, cold starts affect only the fraction of requests that land on a brand-new environment — for a warm, steadily-trafficked function, the overwhelming majority of requests hit warm environments and skip the setup cost entirely. The real risk is *tail latency variance* (some requests are much slower than others), not a universal slowdown, and it's concentrated in low-traffic, spiky, or just-scaled-up functions.

## Terms used

- **Execution environment / sandbox** — the isolated compute context (e.g., a Lambda microVM) that runs your function; created fresh on a cold start, reused across warm invocations until reclaimed.
- **Cold start** — an invocation that requires provisioning a new environment: sandbox creation, runtime boot, and running your init-scope code, before the handler executes.
- **Warm start** — an invocation that reuses an existing, already-initialized environment, skipping provisioning, runtime boot, and init code entirely.
- **Init code / init scope** — code written outside the handler function, at module/top level, executed once per environment lifetime during a cold start.
- **Handler** — the function the platform invokes per-request; runs on every invocation, cold or warm.
- **Environment reuse / lifecycle** — the pattern of a platform keeping an idle environment around after a request completes, hoping to serve a future request warm, before eventually destroying it.

## Going deeper

- Read AWS Lambda's own documentation on the Lambda execution environment lifecycle for the authoritative, vendor-specific description of the create → init → invoke → (reuse or shut down) sequence this lesson describes generically.
- Compare cold-start behavior across a couple of different language runtimes (e.g., a compiled/interpreted language vs. a JVM-based one) to build intuition for how much runtime choice affects step 3 of the lifecycle.
- Lesson 5 (Concurrency, Scaling, and Throttling) extends this: it explains why concurrent traffic multiplies the number of environments — and therefore the number of possible cold starts — rather than one warm environment serving everything at once.
- Lesson 9 (Observability, Local Dev, and Cold-Start Mitigation) covers the actual levers available once "keep the handler lean" isn't enough on its own — that's where this lesson's problem gets its production-grade solution.

## Check yourself

1. What is the precise difference between what happens during a cold start versus a warm start?
2. Why is it wrong to construct a database client inside the handler function instead of above it?
3. If you set a module-level variable inside your handler during one invocation, can you rely on reading it back during the next invocation? Why or why not?
4. Why can a function that has been "warm" for a while still experience a fresh cold start when traffic suddenly spikes?
5. Why is benchmarking latency only under sustained, steady traffic misleading for a serverless function?

<details>
<summary>Answers</summary>

1. A cold start provisions a brand-new environment: sandbox creation, code mount, runtime boot, and running all init-scope code, before the handler runs. A warm start reuses an already-initialized environment and skips straight to the handler, incurring none of that setup cost.
2. Constructing it in the handler means the client is created fresh on every single invocation, cold or warm — you pay connection/setup overhead on every request instead of once per environment, and it also contributes to connection-exhaustion problems against limited resources like relational databases.
3. No — not reliably. Warm-start reuse is an optimization the platform performs when convenient, not a guarantee. The next invocation may land on a completely different, cold environment where that variable was never set, so state written during the handler must never be assumed to persist.
4. Concurrent requests each need their own environment (an environment can generally serve only one invocation at a time). A traffic spike means more concurrent requests than existing warm environments can cover, so the platform must provision new environments — new cold starts — to handle the extra concurrency, even though some existing environments stay warm.
5. Sustained steady traffic keeps environments warm and mostly avoids cold starts, so a benchmark run that way undercounts real-world tail latency — it hides the first-hit cost that low-traffic periods, spiky bursts, or freshly scaled-up concurrency will actually experience.

</details>

## TL;DR

A serverless environment is created once (cold start: provision, boot runtime, run your init code) and then reused for as many subsequent invocations as the platform allows (warm starts, which skip all of that). Code outside the handler runs once per environment and should hold expensive, reusable resources (clients, connections, config); code inside the handler runs on every single invocation and should hold only per-request logic. Warm-start reuse is an optimization, not a guarantee — never rely on handler-set state persisting to the next call, and never load per-request-varying data at init time. Concurrency multiplies environments, so a "warm" function can still cold-start under a burst; measure and design for both cases, not just steady-state.
