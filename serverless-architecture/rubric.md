# Serverless Architecture — Rate Yourself 1-10

> Read each level top to bottom. Your level is the **highest one where every descriptor is true without looking anything up**. Be honest — the ladder only works if you start on the right rung. This guide is about Functions-as-a-Service (FaaS): the execution model, its constraints, and the architecture and cost decisions that follow. Concepts are attributed to AWS Lambda docs qualitatively; no specific prices or numeric limits are asserted here — check the current docs for those.

## Level 1 — The Function
- You can explain what a serverless function is: a piece of code that runs in response to an event, with no server for you to provision, patch, or keep running.
- You can name the three parts of a function invocation — the trigger/event, the handler code, and the result — and say where the compute comes from when nothing is running.
- You can say in one sentence why "serverless" does not mean "no servers," and what the platform is actually taking off your plate.

## Level 2 — Event Sources
- You can name the main shapes of event source — HTTP request, queue message, schedule/timer, and stream record — and give a real example of each.
- You can explain the difference between a synchronous invocation (a caller waits for the return value) and an asynchronous one (the event is accepted and processed later), and which sources are which.
- You can describe the difference between a source that pushes events to the function and one the platform polls on your behalf, and why that changes retry and error behavior.

## Level 3 — The Cold Start
- You can walk through what happens the first time a function runs: an execution environment is created, your code is initialized, then the handler runs — and you can name which of those is the "cold start."
- You can explain why a warm environment is faster, why the platform reuses environments across invocations, and why you cannot predict when one is thrown away.
- You can identify what work belongs in initialization (runs once per environment) versus in the handler (runs every invocation), and why putting the wrong thing in the wrong place hurts.

## Level 4 — Statelessness by Force
- You can explain why a function must be treated as stateless: anything you keep in memory or on local disk may vanish before the next invocation and is never shared across concurrent ones.
- You can state the core limits that shape every design — a maximum execution duration, a memory setting that also determines CPU, and a small ephemeral scratch disk — and design around each.
- You can explain why you cannot do meaningful background work after returning a response, and where that work has to go instead.

## Level 5 — Concurrency
- You can explain the platform's scaling model: each concurrent request gets its own execution environment, and the platform adds environments as load rises rather than threading requests through one.
- You can explain what a concurrency limit is, what throttling looks like when you hit one, and why one busy function can starve others in the same account.
- You can describe the trade-off between reserving capacity for a function and pre-warming environments to remove cold starts, and what each one costs you.

## Level 6 — The Connection Problem
- You can explain why a traditional relational database melts under serverless load: hundreds of concurrent environments each opening a connection blows past the database's connection limit.
- You can describe the shape of a database built for serverless (DynamoDB-shaped: HTTP request per operation, no persistent connection, scales with the caller) and contrast it with a connection-oriented RDBMS.
- You can name the mitigations for using an RDBMS anyway — a connection proxy/pooler, tight per-environment reuse, data-access-over-HTTP — and their limits.

## Level 7 — Orchestration
- You can explain why chaining functions by having each one call the next gets fragile fast: no shared view of progress, retries and failures are ad hoc, and long waits burn duration.
- You can describe a managed state machine (Step-Functions-shaped): steps, transitions, built-in retry and error handling, and waits that don't cost you running compute.
- You can contrast orchestration (a central coordinator drives the steps) with choreography (each function reacts to events with no coordinator) and argue when each fits.

## Level 8 — Pay Per Invoke
- You can explain the pay-per-invoke cost model: you are billed per request and for compute time scaled by the memory you allocate, and you pay nothing when nothing runs.
- You can reason about when serverless is cheaper (spiky, low, or unpredictable traffic; scale-to-zero workloads) and when it gets pricier than an always-on server (steady, high, predictable throughput).
- You can explain why raising a function's memory can *lower* its bill, and why cost tuning and performance tuning are the same knob here.

## Level 9 — Running It in Production
- You can explain why observability is harder here — no long-lived process to attach to, many short-lived environments — and what structured logs, metrics, and distributed tracing each give you.
- You can name the local-development pain honestly: you cannot fully reproduce the cloud event sources, permissions, and limits on your laptop, and you can describe how teams cope.
- You can lay out cold-start mitigations end to end — pre-warmed/provisioned concurrency, smaller deployment packages, lighter runtimes, lazy initialization — and say what each buys and costs.

## Level 10 — The Decision
- You can run the serverless-versus-containers decision for a real workload: you weigh traffic shape, latency tolerance, execution duration, state needs, and team operational capacity, and defend the call either way.
- You can review a proposed serverless design and find the defects from the diagram — the RDBMS behind a high-fan-out function, the stateful assumption, the sync chain that should be a state machine, the workload that will cost more than a box would.
- You can reason concretely about vendor lock-in: which parts of a serverless design are portable and which are wedded to one provider's event sources, IAM, and managed services, and you can price the exit before you commit.
