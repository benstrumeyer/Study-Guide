# L08 — Renting Compute by the Request — Serverless and FaaS

> **You do not own a server; you rent a moment of execution**: Serverless flips the deployment model from "keep a process alive" to "run this code once, then disappear."

**Tier:** Advanced  ·  **Lesson handle:** Pick one workload that fits serverless and one that does not (for example, a spiky webhook handler vs a steady high-throughput low-latency API) and justify each choice using cold-start, cost, statefulness, and runtime-limit reasoning.

---

## Intuition

Imagine two ways to get coffee in the morning.

The first way: you hire a barista full-time. They stand behind the counter all day. When you walk in at 7 a.m. they are already there, warmed up, ready to pull your shot in three seconds flat. When you don't show up for six hours they stand there anyway, because you're paying them whether they're busy or not. They remember your usual order because they've been chatting with you for months.

The second way: you call a staffing agency each morning. Within thirty seconds a barista materializes, makes your coffee, hands it over, and disappears. You pay only for the time they spent making the coffee. If ten thousand people call the agency at once, ten thousand baristas materialize simultaneously. When no one orders, you pay nothing.

The first model is a traditional always-on server — a process that boots once and stays alive, holding your state in memory, ready to respond instantly, costing you money around the clock. The second model is **serverless**. There is still a server, of course — there is always a server — but you don't manage it, you don't reserve it, and you don't pay for idle time. You describe a function, upload it, and the cloud provider takes care of the rest: scaling, patching, load balancing, health checks, and billing by the millisecond.

The catch with the staffing-agency model is obvious: that thirty-second materialization delay is the **cold start**. When your barista has to drive across town to get to your kitchen, the first cup is slow. Subsequent cups, if you order quickly enough, are fast because the barista is still in the building. But leave it too long and they go home, and the next order triggers another cold start. Almost every nuance in serverless architecture flows from this single tradeoff: you give up persistent process state and guaranteed instant response in exchange for infinite elastic scale and zero idle cost.

---

## What's Actually Happening

### The Execution Model

A **Function-as-a-Service (FaaS)** platform — AWS Lambda, Google Cloud Functions, Azure Functions, Cloudflare Workers, Vercel Functions — accepts a bundle of code and a trigger definition. When the trigger fires, the platform:

1. Finds (or creates) an execution environment — a lightweight container or microVM.
2. Loads your function code into it.
3. Passes the event payload to your handler function.
4. Runs your function to completion.
5. Returns the result (for synchronous invocations) or acknowledges delivery (for async).
6. Keeps the environment alive for a short window in case the next invocation arrives soon (the **warm instance** window).
7. Eventually reclaims the environment if no further invocations arrive — **scale to zero**.

Your function is stateless by design. Whatever you write to local memory or the local filesystem is gone when the environment is reclaimed. Across concurrent invocations, each gets its own isolated environment — there is no shared process memory between two parallel function executions. If you need state to survive across invocations you must push it somewhere external: a database, a cache, a blob store, a message queue.

```mermaid
stateDiagram-v2
    [*] --> NoInstance
    NoInstance --> ColdStart: invocation arrives
    ColdStart --> Warm: environment provisioned<br/>and handler returns
    Warm --> Warm: next invocation within<br/>the warm window
    Warm --> Reclaimed: idle timeout elapses
    Reclaimed --> [*]
```

*An execution environment is in exactly one of these states at any moment — traffic shape decides how often you pay the cold-start cost.*

### Cold Starts: The Physics

A **cold start** is the latency cost of provisioning a new execution environment from scratch. It has several components:

- **Environment provisioning**: spinning up the microVM or container (tens to hundreds of milliseconds for most platforms; AWS Lambda's Firecracker microVMs are typically sub-100ms at the hypervisor level).
- **Runtime initialization**: starting the language runtime — JVM startup is notorious here, Python and Node.js are lighter, compiled Go or Rust binaries are fastest.
- **Your initialization code**: anything you run outside the handler function (importing libraries, opening database connection pools, reading configuration) executes on cold start and not on subsequent warm invocations.

```javascript
// Runs once per cold start; skipped on warm invocations
const db = createConnectionPool({ max: 5 });

exports.handler = async (event) => {
  const order = await db.query("SELECT * FROM orders WHERE id = $1", [event.orderId]);
  return { statusCode: 200, body: JSON.stringify(order) };
};
```

In practice, cold starts range from a few milliseconds for a simple Node.js function to several seconds for a large Java/JVM function with heavy dependencies. Cloudflare Workers, which runs V8 isolates rather than full containers, achieves sub-millisecond cold starts for many workloads — a fundamentally different tradeoff. The cold start penalty is not paid on every request, only when the platform needs to provision a new instance because no warm one is available. At steady moderate traffic, the majority of requests hit warm instances. At bursty or irregular traffic, cold starts bite more.

Mitigations include **provisioned concurrency** (pre-warming a fixed number of instances — AWS Lambda offers this) and keeping functions small with few dependencies. Provisioned concurrency effectively slides you back toward the always-on model for the pre-warmed slots, complete with the idle cost.

### Scale to Zero and the Pay-Per-Use Contract

The defining economic property of serverless is **scale to zero**: when nothing is calling your function, you pay nothing. The platform deallocates all instances. This makes serverless extraordinarily cheap for low or irregular traffic — a webhook handler that fires ten times a day costs almost nothing, whereas a small VM running around the clock costs real money regardless.

The flip side: very high sustained traffic can make serverless more expensive than a reserved fleet of servers, because you are paying a per-invocation premium for the convenience of not managing infrastructure. The break-even point depends on the platform, the workload shape, and how efficiently you use compute inside each function. For many workloads the operational savings (no infrastructure team, no patching, no capacity planning) outweigh the per-unit cost premium. For high-throughput low-latency APIs processing millions of requests per minute around the clock, reserved or spot instances often win on pure cost.

### Backend-as-a-Service (BaaS)

**Backend-as-a-Service** is the complementary half of the serverless picture. Where FaaS handles your custom compute logic, BaaS platforms provide managed backend capabilities — authentication (Auth0, Firebase Auth, Supabase Auth), databases (Firebase Firestore, Supabase Postgres, PlanetScale), file storage (S3, Firebase Storage), push notifications, and more — all accessible via SDKs directly from clients without you writing server code at all. In a fully serverless architecture you might have a mobile client that talks directly to a BaaS for auth and data, triggers FaaS functions for custom business logic, and never talks to a traditional server process. The "server" in "serverless" has not disappeared; it has been absorbed into managed services.

### Event-Source Bindings

FaaS platforms expose your function to the world through **trigger bindings**. Common triggers include:

- **HTTP / API Gateway**: an HTTP request arrives, your function handles it and returns an HTTP response. This is the most familiar trigger for web developers.
- **Queue / message broker**: a message lands in an SQS queue, a Pub/Sub topic, or a Kafka topic; the platform delivers it to your function. This connects FaaS naturally to the event-driven architecture you studied in L07.
- **Object storage events**: a file is uploaded to S3 or GCS; your function fires to process it (resize an image, parse a CSV, trigger a pipeline).
- **Database change streams**: a record changes in DynamoDB or Firestore; your function reacts.
- **Scheduled triggers (cron)**: the platform invokes your function on a schedule, like a managed cron job.
- **Streaming sources**: Kinesis or Kafka streams deliver batches of records to your function for processing.

This tight integration with event sources makes FaaS a natural runtime for the event-driven pipelines from L07 — each stage of a pipes-and-filters pipeline can be a separate function triggered by the previous stage's output queue.

### Execution Limits: The Hard Edges

Every FaaS platform imposes hard limits you cannot negotiate away:

- **Maximum execution duration**: AWS Lambda allows up to 15 minutes per invocation. Azure Functions Consumption Plan allows up to 10 minutes. Cloudflare Workers allows 30 seconds (CPU time) on most plans. If your function runs longer, the platform kills it.
- **Memory limits**: Lambda allows up to 10 GB; CPU allocation scales proportionally with memory. Cloudflare Workers allows up to 128 MB.
- **Payload size limits**: the event payload passed to your function and the response it returns both have maximum sizes (Lambda: 6 MB synchronous, 256 KB async; varies by trigger type).
- **Concurrency limits**: platforms impose account-level and per-function concurrency limits. Hitting the concurrency limit means requests start queuing or failing with throttling errors.
- **Ephemeral storage**: Lambda provides up to 10 GB of ephemeral `/tmp` storage per instance, but it is wiped when the instance is reclaimed.

These limits are not bugs; they are the shape of the contract. Designing for serverless means designing within them. If a task takes 20 minutes, you split it into stages connected by queues — which is often better architecture anyway.

### Orchestrating Functions: State Machines

Pure FaaS is stateless and short-lived. Complex workflows — multi-step approval flows, retry-with-backoff pipelines, saga patterns — require coordination across multiple function invocations over time. This is where **step/state machines** come in: AWS Step Functions, Azure Durable Functions, and Google Cloud Workflows let you define a workflow as a graph of states, transitions, and function invocations. The orchestrator manages state durably between steps, handles retries, timeouts, and branching, and gives you a visual audit trail. This pattern is the serverless answer to long-running processes — instead of one function running for twenty minutes (illegal under most limits), you have twenty functions each running for one minute, with the state machine stitching them together.

### Vendor Lock-In: The Real Cost

When you use a BaaS database with its own query API, a proprietary event binding, or a platform-specific step-function DSL, you are writing code that only runs on one vendor's platform. Migrating later is expensive — not because the compute logic is hard to move, but because all the glue (triggers, bindings, IAM policies, proprietary SDK calls) has to be rewritten. The degree of lock-in scales with how deeply you use platform-native features. Mitigation strategies include:

- Keeping business logic in plain framework-agnostic code and limiting the FaaS adapter layer to a thin wrapper.
- Using open standards where possible (standard HTTP, standard Postgres protocol, OTEL for observability).
- Accepting some lock-in deliberately because the operational value is worth it, but naming that choice explicitly.

Frameworks like the Serverless Framework, SST, and AWS SAM reduce the configuration lock-in by letting you define infrastructure as code portably, but the runtime APIs of the underlying platform remain.

---

## The Workflow (copy this)

Here is a concrete process for evaluating and deploying a workload to FaaS. Work through these steps in order.

1. **Characterize the traffic pattern.** Is the workload spiky (webhook, file-upload trigger, overnight batch) or steady (main API, real-time game server)? Plot expected requests-per-minute across a 24-hour window. If the ratio of peak to trough is greater than about 10:1, serverless is a strong candidate. If the load is flat and high, do the math before committing.

2. **Check the runtime constraints.** Does the workload complete in under the platform's maximum duration? Can it run statelessly (or can state be externalized)? Is the payload within size limits? If any answer is no, reconsider or redesign the workload into smaller stages.

3. **Identify the trigger type.** HTTP call? Queue message? File upload? Scheduled job? Choose the appropriate trigger binding. Prefer queue-based triggers for workloads that don't need a synchronous response — they decouple caller from callee and give you built-in retry and backpressure.

4. **Isolate initialization code.** Move anything that should run only once (database connection setup, loading config, SDK initialization) outside the handler function into the module initialization scope. On warm invocations this code is skipped, reducing latency significantly.

5. **Write the handler as a pure function of the event.** Accept the event, do the work, return the result or write to an external store. Do not rely on in-memory state persisting between invocations. If you must share state (rate limiting, deduplication), use an external cache (Redis, DynamoDB) with a short TTL.

6. **Set memory and timeout conservatively, then tune.** Start with more memory than you think you need — on Lambda, CPU scales with memory, so under-allocating memory can make functions slower and more expensive. Profile with real traffic and right-size.

7. **Configure concurrency limits and dead-letter queues.** Cap concurrency to protect downstream dependencies (databases, third-party APIs) from being overwhelmed. Route failed invocations to a dead-letter queue for inspection and replay.

8. **Add observability from day one.** Structured logs with correlation IDs, distributed traces spanning multiple function invocations, and a dashboard for cold-start rate, duration p99, and error rate. Debugging a silent failure across five chained functions without traces is a nightmare.

9. **Test locally before deploying.** Most frameworks support local invocation (SAM local, Serverless Framework's `sls invoke local`). Use it. Catching a missing environment variable locally is free; catching it in production costs you.

10. **Define your deployment pipeline.** Immutable deployable artifacts, environment-specific configuration via environment variables or a parameter store, and blue-green or canary traffic shifting for zero-downtime deploys.

---

## Produce the Artifact

The lesson handle asks you to pick one workload that fits serverless well and one that does not, then justify each choice using cold-start, cost, statefulness, and runtime-limit reasoning.

Work through this exercise as if you were presenting it to a technical lead who will push back on weak reasoning. Here is a template to fill in:

---

**Workload A — fits serverless:** _[name it]_

- **What it does:** _[one sentence]_
- **Traffic pattern:** _[spiky / irregular / low-volume]_
- **Cold start:** _[acceptable because... — e.g., the caller is an async webhook, latency tolerance is high, or invocation frequency keeps most instances warm]_
- **Cost:** _[cheap because... — e.g., fires only on events, idles for free, or peak load is short-lived]_
- **Statefulness:** _[stateless because... — or: state is externalized to X]_
- **Runtime limit:** _[fits within N seconds because... — each invocation completes quickly]_
- **Conclusion:** _Serverless is a good fit because [one synthesizing sentence]._

---

**Workload B — does not fit serverless:** _[name it]_

- **What it does:** _[one sentence]_
- **Traffic pattern:** _[steady / high-throughput / latency-sensitive]_
- **Cold start:** _[problematic because... — e.g., p99 latency SLA is 50ms, cold start can add 500ms]_
- **Cost:** _[expensive because... — e.g., constant high RPS means per-invocation billing exceeds reserved instance cost]_
- **Statefulness:** _[stateful because... — e.g., holds in-memory connection pool, session cache, or long-lived WebSocket]_
- **Runtime limit:** _[violated because... — or: architecturally awkward because the operation spans minutes]_
- **Conclusion:** _An always-on server (or container fleet) is better because [one synthesizing sentence]._

---

A well-executed example might look like this:

**Workload A — fits serverless:** GitHub webhook handler that triggers a CI lint check on pull-request events.

Traffic is deeply spiky: quiet for hours, then a burst when engineers push code. Each invocation completes in a few seconds. The caller (GitHub) does not require a sub-100ms response — it just needs an HTTP 200 acknowledgment within a few seconds, and the actual lint work can be queued. Cold starts of a few hundred milliseconds are invisible. The function is stateless — it reads the payload, enqueues a job, returns. Cost is essentially zero at off-hours. This is a textbook serverless workload.

**Workload B — does not fit serverless:** A real-time multiplayer game server maintaining authoritative state for active game rooms.

Traffic is steady and high. The server holds in-memory game state (player positions, scores, room lifecycle) that must survive across thousands of tightly-coupled messages per second from WebSocket connections. You cannot externalize this state to a database without adding latency that breaks the gameplay feel. WebSocket connections are long-lived — the platform's 15-minute execution limit would forcibly disconnect players mid-game. Cold starts would introduce visible latency spikes for players. At sustained load, per-invocation billing exceeds the cost of a small dedicated VM. A containerized always-on process (or a dedicated game server process on a VM) is the right model.

---

Run your own two examples from your domain. The exercise is not about picking the "right" answer from a list — it is about training your judgment to apply the four axes (cold start, cost, statefulness, runtime limit) fluently to any new workload you encounter.

---

## Pitfalls

1. **Treating the function as a long-running process.** You write a function that opens a database connection inside the handler on every invocation, runs a twenty-step pipeline, closes the connection, and returns. It works locally but in production it is slow, expensive, and hits timeout limits under load.
*Fix:* Move connection setup outside the handler (initialization scope, runs once per warm instance). Break long pipelines into stages connected by queues, with each stage as its own short function.

2. **Ignoring cold starts for latency-sensitive workloads.** You deploy a customer-facing API as a FaaS function and wonder why p99 latency spikes to 800ms at off-peak hours.
*Fix:* Use provisioned concurrency for the minimum baseline of always-warm instances on latency-sensitive endpoints, or accept that this workload belongs on an always-on server.

3. **Storing state in the global scope and assuming it persists.** You cache a large dataset in a module-level variable and assume it will be there on the next invocation. It usually is — until the platform recycles your instance, which happens unpredictably.
*Fix:* Treat in-scope state as a best-effort cache, not reliable storage. Always be prepared to re-initialize it. For data that must persist, use an external store.

4. **Over-sharing a single function across many unrelated responsibilities.** One Lambda handler has thirty `if event.type ==` branches covering email sending, payment webhooks, user creation, and report generation. It has a huge deployment package, long cold starts, and is impossible to reason about.
*Fix:* One function, one responsibility. Keep functions small and focused. The deployment artifact should be the smallest possible bundle that satisfies that single purpose.

5. **Neglecting downstream concurrency limits.** Your function scales to 500 concurrent instances, each opening a database connection. Your database has a connection limit of 100. Everything falls over.
*Fix:* Use a connection pooler (PgBouncer, RDS Proxy) between your functions and the database. Set function concurrency limits to a number your downstream dependencies can actually absorb.

6. **No dead-letter queue for async invocations.** An event fails processing, the platform retries it three times, then silently discards it. You never know.
*Fix:* Configure a dead-letter queue (SQS, SNS) for all async function triggers. Alert on DLQ depth. Build a replay mechanism.

7. **Shipping secrets as environment variables without rotation.** You hard-code database passwords and API keys in function environment variables and never rotate them because it is annoying.
*Fix:* Use a secrets manager (AWS Secrets Manager, HashiCorp Vault) and fetch secrets at initialization time. Wire rotation to automatic function redeployment or dynamic secret fetching with caching.

8. **Skipping distributed tracing because "it's just a function."** Your five-function pipeline fails silently on 0.1% of requests. Without trace IDs linking log lines across invocations you spend days debugging.
*Fix:* Propagate a correlation/trace ID through every invocation — inject it into the event payload and log it on every line. Use an observability platform (Datadog, Honeycomb, AWS X-Ray) that understands distributed traces.

---

## Terms Used

- **FaaS (Function-as-a-Service)**: A cloud execution model where you deploy individual functions and the provider handles the runtime, scaling, and infrastructure. You are billed per invocation and per unit of execution time.

- **Serverless**: Broad term covering FaaS plus BaaS — any architecture where you do not manage server processes or infrastructure directly. "Serverless" does not mean no servers; it means you do not see or pay for idle servers.

- **BaaS (Backend-as-a-Service)**: Managed cloud services (auth, database, file storage, push notifications) that replace entire backend subsystems, accessible via SDK without writing server code.

- **Cold start**: The latency penalty incurred when a FaaS platform must provision a new execution environment from scratch because no warm instance is available. Includes environment boot time, runtime startup, and initialization code.

- **Warm instance**: An execution environment that was used recently and has not yet been reclaimed. Subsequent invocations to a warm instance skip the cold-start penalty.

- **Scale to zero**: The property of FaaS platforms that allows the number of running instances to drop to zero when there are no invocations, eliminating idle cost.

- **Pay-per-use**: The billing model of FaaS — you pay only for the compute consumed by actual invocations, not for reserved or idle capacity.

- **Ephemeral runtime**: An execution environment that is created on demand and reclaimed when idle; any in-process state is lost on reclamation.

- **Trigger / event-source binding**: The mechanism that connects a FaaS function to an event source — HTTP gateway, message queue, object storage event, database stream, or cron schedule.

- **Provisioned concurrency**: A FaaS feature (notably on AWS Lambda) that pre-warms a specified number of instances, eliminating cold starts for those instances at the cost of paying for idle pre-warmed capacity.

- **Concurrency limit**: The maximum number of function instances that can execute simultaneously, either at account level or per function.

- **Dead-letter queue (DLQ)**: A queue where failed events are deposited after exhausting retry attempts, allowing later inspection and replay.

- **Step function / state machine**: An orchestration service (AWS Step Functions, Azure Durable Functions, Google Cloud Workflows) that coordinates multiple FaaS invocations over time, managing state durably between steps.

- **Execution time limit**: The hard maximum duration a single function invocation is allowed to run before the platform kills it (e.g., 15 minutes on AWS Lambda).

- **Idempotency**: The property of an operation that produces the same result whether it is executed once or many times. Required for safe retries in async FaaS triggers.

- **Vendor lock-in**: The degree to which your code, configuration, and data are coupled to a specific cloud provider's proprietary APIs, making migration costly.

- **Microvm**: A lightweight virtual machine (e.g., AWS Firecracker) used to provide fast, isolated execution environments for FaaS functions. More isolated than a container, much lighter than a full VM.

- **V8 isolate**: A lightweight JavaScript execution context used by Cloudflare Workers. Because isolates share a process, they start far faster than containers but are restricted to the V8 runtime.

---

## Going Deeper

**Practice before moving on:**

- Deploy a minimal HTTP-triggered function on a FaaS platform of your choice (AWS Lambda + API Gateway, Vercel Functions, or Cloudflare Workers). Measure the cold start latency by invoking it after a long idle period and comparing to a warm invocation.
- Add a queue-triggered function: put a message on SQS (or any queue), have your function pick it up, and write the result to a database or log. Notice how the coupling between producer and consumer disappears.
- Deliberately hit the execution time limit: write a function that sleeps longer than the platform allows and observe the error. Then refactor it into two functions connected by a queue.
- Price out a realistic workload on both serverless and a small always-on VM. The AWS Lambda Pricing Calculator and the equivalent for your chosen platform make this concrete.
- Read your chosen platform's documentation on cold starts, provisioned concurrency, and connection pooling. The details vary enough that generic advice will mislead you.

**Suggested reading:**

Yan Cui's blog (theburningmonk.com) is the most practical deep-dive on Lambda behavior available. The AWS Well-Architected Serverless Lens is dense but authoritative. For Cloudflare Workers' isolate model, the Cloudflare blog explains the architecture clearly. For step functions, the AWS Step Functions documentation's pattern library covers saga, parallel, map, and wait patterns.

---

**Bridge to L09 — CQRS and Event Sourcing:**

Notice what serverless has done to your system's shape: by the time you are orchestrating multiple functions with queues and state machines, you have already separated the act of receiving a command from the act of processing its effects. A webhook arrives (the command), a function validates it and writes an event to a queue (the record), a downstream function reads that event and updates a read model (the projection). You have been inching toward Command Query Responsibility Segregation and Event Sourcing without necessarily naming it. In L09 we make that pattern explicit — separating the write side (commands that change state) from the read side (queries that report state), and storing state as an append-only log of events rather than a mutable snapshot. CQRS and Event Sourcing are the natural completion of the event-driven thinking you developed in L07 and the stateless, event-triggered function model you practiced here. The question shifts from "how do I handle this request?" to "what happened, and how do I let every part of the system learn from it?"
