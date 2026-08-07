# Serverless Architecture — The Route Up

> Ten rungs from "what is a serverless function" to architect-level judgment about when to use FaaS at all. This ladder is about the **execution model** — functions triggered by events, running in short-lived environments you don't manage — and the design and cost consequences that flow from it. Concepts are attributed to AWS Lambda docs qualitatively; no specific prices or numeric limits appear here, because those change and belong in the live docs. Sibling guides: event-driven-architecture (async correctness), message-queues (transport), cloud-cost-finops (spend).

Each rung assumes only the rungs below it. Read the lesson, produce the artifact, self-check against the rubric, then climb.

---

## Rung 1 — The Function

**Cluster:** what Functions-as-a-Service (FaaS) is; the function as the unit of deployment; the three parts of an invocation — event/trigger, handler, result; where compute comes from when nothing is running (the platform starts it on demand); what "serverless" actually removes (provisioning, patching, capacity planning, keeping a process alive) and the honest caveat that servers still exist, you just don't own them; scale-to-zero as the defining behavior.

**Handle:** *A serverless function is code that only exists while it runs — an event wakes it up, it does one job, it returns, and it disappears. You bring the code; the platform brings the machine, but only for a moment.*

Lesson: [L01 — What Is FaaS](./lessons/L01-what-is-faas.md)

## Rung 2 — Event Sources

**Cluster:** the taxonomy of triggers — HTTP request (API-gateway-fronted), queue message, schedule/timer (cron), and stream record; synchronous invocation (caller blocks on the return value) vs asynchronous (event is accepted, processed later, result goes nowhere the caller sees); push sources (the source hands the platform an event) vs poll-based sources (the platform reads a queue or stream on your behalf); how the source shapes retry, batching, and error handling; one function, many possible triggers.

**Handle:** *A function is inert until something pokes it. Learn the four pokes — a request, a message, a clock, a stream — because each one delivers events on different terms and fails in a different way.*

Lesson: [L02 — Event Sources and Invocation Models](./lessons/L02-event-sources.md)

## Rung 3 — The Cold Start

**Cluster:** the execution-environment lifecycle — create environment, initialize your code, run the handler; the cold start (first invocation into a fresh environment pays the init cost) vs the warm path (a reused environment skips it); why the platform reuses environments and why you can never predict when one is reaped; init-phase code (runs once per environment: import, config, client construction) vs handler code (runs every invocation); what makes cold starts worse (large packages, heavy runtimes, big init work).

**Handle:** *The first call into a fresh environment pays a tax the next calls don't — so do your expensive setup once, at the top, and keep the handler lean. You don't control when a warm environment dies, only how cheap it is to be reborn.*

Lesson: [L03 — The Execution Model and Cold Starts](./lessons/L03-execution-model-cold-starts.md)

## Rung 4 — Statelessness by Force

**Cluster:** forced statelessness as a consequence of the lifecycle — in-memory and local-disk state may vanish before the next call and is never shared across concurrent environments; the three shaping limits — maximum execution duration, a memory setting that also scales CPU, and a small ephemeral scratch disk; no reliable work after the response returns (the environment may freeze); where state actually goes (external stores, object storage, caches); designing handlers that assume nothing survives.

**Handle:** *Treat every invocation as if it runs on a machine that is destroyed the instant it returns — because it might be. Nothing you keep in memory or on disk is promised to the next call, and nothing runs after you return.*

Lesson: [L04 — Statelessness, Duration, Memory, and Disk](./lessons/L04-statelessness-and-limits.md)

## Rung 5 — Concurrency

**Cluster:** the scaling model — one execution environment per concurrent request, the platform adding environments as load rises rather than multiplexing; concurrency limits (account-wide and per-function) and what throttling looks like when you exceed them; the noisy-neighbor risk where one function's burst starves others sharing a limit; reserved concurrency (guarantee/cap a function's share) vs provisioned/pre-warmed concurrency (keep environments hot to kill cold starts); the cost of each lever.

**Handle:** *Serverless scales by cloning, not by threading — a thousand simultaneous requests means up to a thousand copies of your function, each alone. That elastic fan-out is the superpower and the source of every downstream problem.*

Lesson: [L05 — Concurrency, Scaling, and Throttling](./lessons/L05-concurrency-and-scaling.md)

## Rung 6 — The Connection Problem

**Cluster:** why fan-out breaks traditional databases — hundreds of concurrent environments each opening a connection exhausts an RDBMS's finite connection pool; the serverless-native data store (DynamoDB-shaped): each operation is an independent HTTP request, no persistent connection, throughput scales with the caller instead of collapsing under it; access patterns and single-table-ish thinking vs relational joins; mitigations for using an RDBMS anyway — a managed connection proxy/pooler, per-environment connection reuse across warm invocations, data-API-over-HTTP; the limits of each mitigation.

**Handle:** *A relational database expects a few long-lived connections; a serverless fleet hands it thousands of short ones and knocks it over. Either put a pooler in front of it or use a store that speaks HTTP and scales the way your functions do.*

Lesson: [L06 — Serverless Data Stores and the Connection Problem](./lessons/L06-serverless-data-and-connections.md)

## Rung 7 — Orchestration

**Cluster:** why hand-chaining functions (each calls the next) rots — no shared view of progress, ad-hoc retries, and long waits that burn paid duration; the managed state machine (Step-Functions-shaped): named steps, transitions, built-in retry/catch, and waits that suspend without consuming running compute; orchestration (a central coordinator issues the steps and holds the state) vs choreography (each function reacts to events, no coordinator — ties back to event-driven architecture); when a coordinator earns its keep (visibility, long-running flows, complex error paths) vs when events are simpler.

**Handle:** *Chaining functions by hand means nobody is holding the map. A state machine holds the map for you — it remembers where the flow is, retries the step that failed, and waits for hours without paying for compute the whole time.*

Lesson: [L07 — Orchestration vs Choreography](./lessons/L07-orchestration-step-functions.md)

## Rung 8 — Pay Per Invoke

**Cluster:** the cost model — billed per request plus for compute time scaled by allocated memory (GB-seconds shaped), and zero when idle; the crossover — serverless wins on spiky, low-volume, unpredictable, or scale-to-zero workloads and loses to an always-on server on steady high-throughput; the counterintuitive memory-cost coupling — more memory means more CPU means shorter runtime, so a bigger setting can cut the bill; hidden costs (event sources, data transfer, orchestration steps, logging); why performance tuning and cost tuning are one knob.

**Handle:** *You pay by the invocation and by the millisecond, and nothing while idle — so serverless is cheap when traffic is spiky and gets expensive when it's constant. And counterintuitively, giving a function more memory can make it cheaper, because it finishes faster.*

Lesson: [L08 — The Pay-Per-Invoke Cost Model](./lessons/L08-cost-model-pay-per-invoke.md)

## Rung 9 — Running It in Production

**Cluster:** observability without a long-lived process — structured logs per invocation, metrics (invocations, errors, duration, throttles, concurrency), and distributed tracing to follow a request across functions and services; correlation IDs across async hops; the local-development gap — you cannot faithfully reproduce cloud event sources, IAM permissions, and limits on a laptop, and the emulate-locally vs deploy-to-a-dev-account coping strategies; cold-start mitigation end to end — provisioned/pre-warmed concurrency, smaller packages, lighter runtimes, lazy init, keep-warm pings — and the cost of each.

**Handle:** *There's no server to SSH into and no process to watch — your only window is what each short-lived invocation emits. So instrument everything, accept that your laptop can't be the cloud, and treat cold starts as a dial you tune, not a bug you fix.*

Lesson: [L09 — Observability, Local Dev, and Cold-Start Mitigation](./lessons/L09-observability-and-local-dev.md)

## Rung 10 — The Decision

**Cluster:** the serverless-vs-containers decision framed on real axes — traffic shape (spiky vs steady), latency tolerance (cold-start budget), execution duration (short jobs vs long-running), state needs, and the team's operational capacity; reviewing a serverless design for the classic defects from the diagram (RDBMS behind a high-fan-out function, stateful assumptions, sync chains that should be state machines, workloads that will outcost a box); vendor lock-in — which parts are portable (business logic) and which are wedded to one provider's event sources, IAM, and managed data/orchestration services; pricing the exit before committing.

**Handle:** *Serverless is a bet: you trade operational burden and idle cost for cold starts, hard limits, and deep coupling to one vendor's plumbing. The architect's job is to know which workloads make that trade pay — and to price the way out before signing in.*

Lesson: [L10 — Serverless vs Containers and Vendor Lock-In](./lessons/L10-serverless-vs-containers-and-lock-in.md)
