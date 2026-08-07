# Serverless Architecture

> FaaS from first principles.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What Is FaaS](./lessons/L01-what-is-faas.md) | A serverless function is code that runs on demand in response to an event, with no server for you to provision or keep alive. |
| 2 | [Event Sources and Invocation Models](./lessons/L02-event-sources.md) | Functions are triggered by HTTP requests, queue messages, schedules, or streams — each synchronous or asynchronous, push or poll, with its own retry behavior. |
| 3 | [The Execution Model and Cold Starts](./lessons/L03-execution-model-cold-starts.md) | Environments are created, initialized, then reused; the first call pays the init cost (cold start), so do expensive setup once and keep the handler lean. |
| 4 | [Statelessness, Duration, Memory, and Disk](./lessons/L04-statelessness-and-limits.md) | Nothing in memory or on local disk survives to the next call, and duration, memory-coupled CPU, and scratch disk are capped — so design every handler as if the machine dies on return. |
| 5 | [Concurrency, Scaling, and Throttling](./lessons/L05-concurrency-and-scaling.md) | Serverless scales by cloning one environment per concurrent request; concurrency limits, throttling, and reserved vs provisioned concurrency are the levers. |
| 6 | [Serverless Data Stores and the Connection Problem](./lessons/L06-serverless-data-and-connections.md) | High fan-out exhausts a relational database's connection pool; a DynamoDB-shaped HTTP store scales with the caller, and poolers or reuse mitigate an RDBMS. |
| 7 | [Orchestration vs Choreography](./lessons/L07-orchestration-step-functions.md) | Hand-chaining functions rots; a managed state machine holds progress, retries, and waits cheaply — orchestration centralizes control, choreography reacts to events. |
| 8 | [The Pay-Per-Invoke Cost Model](./lessons/L08-cost-model-pay-per-invoke.md) | You pay per request and per millisecond of memory-scaled compute and nothing when idle, so serverless wins on spiky traffic and more memory can lower the bill. |
| 9 | [Observability, Local Dev, and Cold-Start Mitigation](./lessons/L09-observability-and-local-dev.md) | With no long-lived process, you rely on structured logs, metrics, and tracing; local dev can't fully mirror the cloud, and cold starts are a tunable dial. |
| 10 | [Serverless vs Containers and Vendor Lock-In](./lessons/L10-serverless-vs-containers-and-lock-in.md) | Judge FaaS against containers on traffic shape, latency, duration, state, and team capacity — and price the vendor lock-in before committing. |
