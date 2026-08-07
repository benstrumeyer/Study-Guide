# Serverless Architecture — Dictionary

**Access pattern** — The specific set of queries an application needs to run against its data (e.g., "get order by ID," "list orders by customer"), used to drive schema design in access-pattern-first databases like DynamoDB rather than designing the schema first and querying it however needed later.

**API gateway** — A managed service that sits in front of backend functions or services, routing HTTP(S) requests to the correct function invocation, and handling concerns like authentication, throttling, and request/response transformation.

**Asynchronous invocation** — An invocation model where the caller submits an event and returns immediately without waiting for the function to finish; the platform queues the event and retries on failure, decoupling caller and callee in time.

**AWS Lambda** — Amazon Web Services' Functions-as-a-Service offering; runs code in response to events without the caller provisioning or managing servers, billing per invocation and duration.

**Choreography** — A style of coordinating multiple functions/services where each component reacts to events independently (e.g., via an event bus) with no central controller, as opposed to orchestration's single coordinator.

**Cold start** — The latency incurred when a platform must provision a brand-new execution environment (download code, start the runtime, run initialization code) before it can run an invocation, because no warm environment was available to reuse.

**Cold-start mitigation** — The set of techniques used to reduce cold-start latency, including provisioned concurrency, pre-warming, smaller deployment packages, faster runtimes, and minimizing initialization-phase work.

**Concurrency** — The number of invocations of a function executing at the same time.

**Concurrency limit** — The maximum number of concurrent executions a function (or account) is allowed to run at once; invocations beyond the limit are throttled.

**Concurrent executions** — The count of a function's individual invocations that are actively running simultaneously at a given moment.

**Connection limit** — The maximum number of simultaneous connections a downstream resource (such as a relational database) can accept, which serverless functions can easily exceed because each concurrent execution may open its own connection.

**Connection pool exhaustion** — A failure mode where a burst of concurrent function invocations each opens a database connection, collectively exceeding the database's connection limit and causing new connection attempts to fail or queue.

**Connection proxy** — An intermediary service (e.g., RDS Proxy) that pools and multiplexes database connections on behalf of many concurrent function executions, so the function layer's connection count doesn't map one-to-one onto the database's connection limit.

**Correlation ID** — A unique identifier attached to a request and propagated across every function invocation and service call it triggers, used to stitch together logs and traces from a single logical operation.

**Cost crossover** — The workload volume/utilization point at which serverless's pay-per-use pricing becomes more or less expensive than a comparable always-on server or container deployment.

**Data API over HTTP** — A database access pattern (e.g., Amazon Aurora Data API) where queries are sent as HTTP requests to a proxy service instead of opening a persistent TCP connection, avoiding connection-limit problems from highly concurrent, short-lived function invocations.

**Deployment package size** — The total size of a function's code and dependencies as uploaded to the platform; larger packages increase cold-start time because more data must be fetched and unpacked before the runtime can start.

**Distributed tracing** — The practice of recording timing and causal relationships across the multiple functions and services a single request passes through, typically visualized as a trace made of linked spans.

**DynamoDB** — Amazon's managed, serverless NoSQL key-value/document database that scales automatically and charges per request or provisioned throughput, commonly paired with Lambda because it has no persistent connections to exhaust.

**Environment reuse** — The platform's practice of keeping an already-initialized execution environment around after an invocation finishes so that a subsequent invocation can reuse it, avoiding another cold start.

**Ephemeral storage** — Temporary local disk space attached to an execution environment that persists only for the life of that environment and is not guaranteed to survive between invocations.

**Event batching** — Grouping multiple events from a source (such as a queue or stream) into a single function invocation instead of invoking the function once per event, reducing invocation overhead.

**Event source** — The origin of the data or trigger that causes a function to be invoked, such as an HTTP request, a queue message, a storage upload, or a scheduled timer.

**Execution duration limit** — The maximum wall-clock time a single function invocation is allowed to run before the platform forcibly terminates it.

**Execution environment** — The isolated sandbox (process/container) in which a function's code actually runs, including its runtime, memory, and ephemeral storage.

**Forced statelessness** — The architectural constraint that a function cannot reliably keep in-memory or on-disk state between invocations, since the platform may reuse, replace, or destroy the execution environment at any time.

**Function handler** — The specific entry-point function in a codebase that the platform invokes with the event and context data when a function is triggered.

**Functions-as-a-Service (FaaS)** — A cloud computing model where developers deploy individual functions that the provider runs on demand in response to events, automatically managing provisioning, scaling, and infrastructure.

**GB-seconds** — The billing unit many FaaS platforms use, computed as memory allocated (in GB) multiplied by execution duration (in seconds), used to price an invocation.

**Idle cost** — The cost incurred by infrastructure while it sits unused waiting for requests; serverless aims to eliminate idle cost via scale-to-zero and pay-per-invoke billing, unlike an always-on server.

**Initialization phase** — The portion of a function's lifecycle, run once per execution environment before the first invocation is handled, where the runtime starts up and top-level/setup code (e.g., opening SDK clients) executes.

**Invocation** — A single execution of a function triggered by an event.

**Local development gap** — The mismatch between a developer's local testing environment and the real cloud platform's behavior (event formats, IAM permissions, cold starts, managed-service integrations), making serverless code harder to fully verify before deployment.

**Memory allocation** — The amount of memory configured for a function's execution environment, which the platform also uses to proportionally scale the CPU available to that function.

**Memory-CPU coupling** — The characteristic of platforms like AWS Lambda where CPU power is not configured directly but scales automatically with the memory allocation setting.

**Memory tuning** — The practice of adjusting a function's memory allocation to find the setting that minimizes cost and/or duration, since more memory (and thus more CPU) can sometimes finish faster and cost less overall despite the higher per-GB-second rate.

**Noisy neighbor** — A problem where one tenant's or function's resource consumption or invocation burst degrades performance or availability for others sharing the same underlying platform capacity.

**Observability** — The overall capability to understand a system's internal state from its external outputs, typically achieved in serverless systems through structured logging, distributed tracing, and metrics.

**Orchestration** — A style of coordinating multiple functions/services where a central controller (such as a state machine) explicitly directs the sequence, branching, and error handling of each step.

**Pay-per-invoke** — A pricing model that charges based on the number of times a function is invoked (and often its duration/resources used), rather than for reserved capacity that runs continuously.

**Poll-based source** — An event source that has no native way to push events, requiring the platform to continuously poll it (e.g., a queue) and invoke the function when new items are found.

**Portability** — The degree to which application code and configuration can move between cloud providers or platforms without significant rework, often reduced by serverless's reliance on provider-specific event formats and managed services.

**Pre-warming** — Proactively invoking or initializing function instances ahead of expected traffic so that execution environments are already warm when real requests arrive.

**Provisioned concurrency** — A configuration where a platform keeps a specified number of execution environments pre-initialized and ready at all times, eliminating cold starts for that reserved capacity at an additional cost.

**Push source** — An event source that actively sends (pushes) events directly to the function platform to trigger an invocation, such as an HTTP request or a storage-upload notification.

**Request-based billing** — Charging based on the number of requests/invocations processed, one of the components (alongside duration and memory) of typical FaaS pricing.

**Reserved concurrency** — A configuration that both guarantees a function a minimum share of an account's concurrency pool and caps the maximum concurrent executions that function can use, isolating it from and protecting other functions.

**Retry and catch** — Error-handling constructs in orchestration tools (such as AWS Step Functions) that automatically re-attempt a failed step according to a policy (retry) or route execution to a fallback path on failure (catch).

**Runtime** — The language-specific execution engine and supporting libraries (e.g., Node.js, Python, Java runtime) that a FaaS platform starts up to run a function's code.

**Scale-to-zero** — The property of a serverless platform automatically reducing running capacity to nothing when there is no traffic, so no resources (and no cost) are consumed while idle.

**Serverless** — A cloud computing model in which the provider dynamically manages the provisioning and scaling of servers, and the customer is billed based on actual usage rather than pre-allocated capacity; FaaS is its most common form for compute.

**Serverless vs containers** — The architectural comparison between FaaS (event-driven, ephemeral, auto-scaled, no server management) and container-based deployment (long-running processes, developer-managed scaling/orchestration, more control over the runtime environment).

**State machine** — A workflow definition, expressed as a set of states and transitions, used to model the sequence and branching logic of a multi-step process across multiple function invocations.

**Step Functions** — AWS's managed orchestration service that executes workflows defined as state machines, coordinating calls to Lambda functions and other AWS services with built-in retry and catch handling.

**Structured logging** — Emitting log entries in a consistent, machine-parseable format (typically JSON) with fields like correlation ID, so logs from many short-lived function invocations can be aggregated, filtered, and queried.

**Synchronous invocation** — An invocation model where the caller waits for the function to finish executing and receives its response directly, as with a typical HTTP request through an API gateway.

**Throttling** — The platform rejecting or delaying invocations once a function or account has hit its concurrency (or rate) limit, to protect shared infrastructure and downstream resources.

**Trigger** — The configured binding between an event source and a function that causes the function to be invoked when a matching event occurs.

**Vendor lock-in** — The degree to which an application becomes dependent on a specific cloud provider's proprietary services and APIs, making migration to another provider costly or difficult; a common concern with serverless architectures.

**Warm start** — An invocation that reuses an already-initialized execution environment, skipping the cold-start provisioning and initialization work and so returning much faster.
