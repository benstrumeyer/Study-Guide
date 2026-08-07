# Cloud-Native Architecture — Dictionary

**admin process** — A one-off management task (database migration, console/REPL session, one-time script) that should run in the same environment and against the same codebase/config as the app's regular processes, per the Twelve-Factor App methodology, rather than as an ad hoc snowflake action.

**autoscaler thrash** — Rapid, repeated scale-up/scale-down cycling caused by a metric oscillating around the autoscaler's threshold, wasting resources and destabilizing the service; usually fixed with cooldown periods, hysteresis, or smoother metrics.

**autoscaling** — Automatically adjusting the number of running instances (or resources allocated) in response to observed load or metrics, so capacity tracks demand without manual intervention.

**backing service** — Any external resource an app consumes over the network to do its work — database, message queue, cache, SMTP service, third-party API. Twelve-Factor apps treat backing services as attached resources, swappable via configuration without code changes.

**build-vs-buy** — The recurring decision of whether to build a capability in-house or adopt an existing (often managed) product/service for it; in cloud-native contexts this weighs engineering time and differentiation against cost, lock-in, and speed to value.

**cattle, not pets** — A metaphor for infrastructure: pets are individually named, hand-maintained, and irreplaceable servers; cattle are numbered, identical, disposable instances that get replaced (not nursed back to health) when they fail. Cloud-native systems are built to treat instances as cattle.

**CNCF (Cloud Native Computing Foundation)** — A Linux Foundation project that hosts and stewards open-source cloud-native software (including Kubernetes, Prometheus, and OpenTelemetry), defines cloud-native practices, and runs the CNCF Cloud Native Landscape and certification programs.

**CNCF landscape** — An interactive map published by the CNCF cataloging the enormous ecosystem of cloud-native tools and projects (orchestration, observability, service mesh, storage, security, etc.), organized by category and often cited as an example of the space's tooling sprawl.

**cloud-native** — An approach to building and running applications that fully exploits cloud computing's model: services are packaged in containers, dynamically orchestrated, decomposed into microservices, and designed to be elastic, resilient, and observable, rather than merely hosted on cloud infrastructure.

**cold start** — The latency penalty incurred when a new instance, container, or serverless function has to be provisioned and initialized from scratch before it can serve a request, as opposed to reusing an already-warm instance.

**configuration drift** — The gradual divergence of a running system's actual configuration from its intended/documented state, typically caused by manual, untracked changes made directly to servers over time.

**connection draining** — Allowing in-flight requests/connections on an instance to finish before it is removed from a load balancer or terminated, so shutdown or scale-down doesn't abruptly cut off active clients.

**container image** — An immutable, portable package containing an application's code plus all its dependencies, libraries, and runtime configuration, built once and run identically across environments (e.g., a Docker image).

**control plane** — The set of components in an orchestrator (like Kubernetes) responsible for making and enforcing decisions about the cluster's state — scheduling, API handling, and reconciliation — as distinct from the data plane, which actually runs application traffic.

**declarative desired state** — Specifying *what* the end state of a system should look like (e.g., "run 3 replicas of this image") rather than the imperative steps to get there; the orchestrator is responsible for figuring out and maintaining that state.

**dev/prod parity** — A Twelve-Factor principle of keeping development, staging, and production environments as similar as possible (same backing services, same tooling, small time gaps between deploys) to avoid "works on my machine" failures in production.

**disposability** — The property of processes that can be started or stopped instantly, with fast startup and graceful shutdown, enabling elastic scaling, rapid deploys, and robust recovery from crashes; a core Twelve-Factor tenet.

**distributed tracing** — A technique for tracking a single request as it flows across multiple services, recording timing and causal relationships between the calls so the full path (and where time was spent or errors occurred) can be reconstructed.

**elasticity** — The capacity of a system to automatically expand and contract its resource usage in response to real-time demand, adding capacity under load and shedding it when idle.

**externalized config** — Storing configuration (credentials, hostnames, feature flags, per-environment values) outside the codebase — in environment variables, config services, or secret stores — so the same build can move between environments without code changes, per the Twelve-Factor App.

**GitOps** — An operational model where a Git repository is the single source of truth for declarative infrastructure and application state, and automated agents continuously reconcile the live system to match what's committed in Git.

**graceful shutdown** — A process's ability to catch a termination signal, finish or hand off in-flight work, close connections cleanly, and exit, rather than dying abruptly mid-request.

**grace period** — The window of time an orchestrator waits after sending a termination signal (e.g., SIGTERM) before forcibly killing a process (e.g., with SIGKILL), giving the process time to shut down gracefully.

**horizontal scaling** — Increasing capacity by adding more instances/machines running copies of the same workload, as opposed to making a single instance bigger (vertical scaling).

**immutable infrastructure** — An approach where deployed servers, containers, or images are never modified in place after creation; any change is made by building and deploying a new replacement artifact and discarding the old one.

**infrastructure-as-code** — Defining and provisioning infrastructure (servers, networks, load balancers, etc.) through machine-readable declarative configuration files rather than manual, interactive setup, so infrastructure changes are versioned, reviewable, and repeatable.

**lift-and-shift** — A migration strategy that moves an application to the cloud largely unchanged — same architecture, same deployment model — rather than re-architecting it to be cloud-native; fast to execute but often forfeits cloud-native benefits like elasticity.

**liveness probe** — A health check an orchestrator runs against a container to determine whether the process is still alive and functioning; if it fails repeatedly, the orchestrator restarts the container.

**load balancing** — Distributing incoming traffic or work across multiple instances of a service so no single instance is overwhelmed and capacity is used evenly.

**managed service** — A cloud offering (database, queue, cache, etc.) where the provider operates and maintains the underlying infrastructure, patching, scaling, and availability, so consumers use it via an API/config rather than running it themselves.

**metrics** — Numeric measurements of system behavior over time (request counts, latencies, error rates, resource usage), typically aggregated and queried to understand trends and trigger alerts; one of the three pillars of observability.

**monitoring** — The practice of collecting and watching predefined signals (metrics, health checks, alerts) about a system's known failure modes to detect when something is wrong, as distinct from the broader, exploratory practice of observability.

**object storage** — A storage architecture that stores data as discrete objects (with metadata and a unique identifier) accessed over an API rather than as files in a hierarchy or blocks on a disk; used for durable, scalable storage of unstructured data like images, backups, and logs (e.g., S3-style storage).

**observability** — The degree to which a system's internal state can be inferred from its external outputs (logs, metrics, traces), especially for understanding novel or unanticipated failure modes rather than just predefined ones.

**one build, many environments** — A Twelve-Factor principle stating that a single build/artifact produced from the codebase should be promoted unchanged through staging and production, with environment differences handled entirely through externalized configuration, not rebuilding.

**OpenTelemetry** — A CNCF open-source project providing a vendor-neutral set of APIs, SDKs, and tools for generating, collecting, and exporting telemetry data (metrics, logs, and traces) from applications, aimed at standardizing observability instrumentation.

**orchestrator** — A system (such as Kubernetes) that automates the deployment, scaling, networking, and lifecycle management of containers across a cluster of machines, based on declared desired state.

**platform team** — An internal team responsible for building and operating the shared infrastructure, tooling, and paved-path abstractions (CI/CD, deployment platforms, observability stacks) that other engineering teams build on top of, treating internal developers as their customers.

**port binding** — A Twelve-Factor principle where a service is self-contained and exports itself as a service by binding to a port, rather than relying on runtime injection of a webserver into an execution environment.

**readiness probe** — A health check an orchestrator uses to determine whether a container is ready to accept traffic; if it fails, the container is temporarily removed from load-balancing rotation without being restarted.

**reconciliation loop** — The continuous control-loop process by which an orchestrator compares a system's actual state to its declared desired state and takes action to correct any difference.

**replica** — One running instance of a given workload/pod among potentially many identical copies managed by an orchestrator to provide redundancy and scale.

**rolling update** — A deployment strategy that incrementally replaces instances of an old version with the new version, a few at a time, so the service remains available throughout the rollout.

**scale out** — Synonym for horizontal scaling: adding more instances to handle increased load, rather than enlarging existing ones (scaling up).

**secret store** — A dedicated system for securely storing and controlling access to sensitive configuration values (API keys, passwords, certificates), separate from general application config, with features like encryption, access control, and rotation.

**self-healing** — A system's ability to automatically detect and recover from failures — restarting crashed processes, rescheduling failed instances, replacing unhealthy nodes — without human intervention.

**service discovery** — The mechanism by which services running in a dynamic environment locate the current network addresses of other services they depend on, since instances are frequently created, destroyed, and rescheduled.

**service mesh** — An infrastructure layer (often implemented as sidecar proxies) that handles service-to-service communication concerns — traffic routing, retries, encryption, observability, access policy — separately from application code.

**share-nothing** — An architectural principle where each process/instance operates independently with no shared local state (memory, disk) that other instances depend on, enabling any instance to handle any request and be freely scaled or replaced.

**SIGTERM** — A Unix signal sent to a process requesting it terminate gracefully, giving the process a chance to clean up and shut down before being forcibly killed (e.g., with SIGKILL).

**small-app trap** — The pitfall of adopting heavyweight cloud-native infrastructure (full orchestration, service mesh, distributed tracing, etc.) for a small application that doesn't need that complexity, incurring operational overhead disproportionate to the app's actual scale.

**startup probe** — A health check that determines whether a container's application has finished starting up, delaying liveness and readiness checks until startup completes, useful for slow-starting applications.

**stateless process** — A process that stores no persistent data of its own between requests, keeping any state it needs in an external backing service, so any instance can handle any request and instances can be freely started, stopped, or replaced.

**sticky session** — A load-balancing behavior that routes all requests from a given client to the same backend instance, typically because that instance holds session state locally; conflicts with stateless, share-nothing design.

**structured logs** — Log entries emitted in a consistent, machine-parsable format (such as JSON with defined fields) rather than free-text lines, enabling reliable filtering, querying, and correlation across large volumes of logs.

**the three pillars (of observability)** — The commonly cited trio of telemetry types used to understand system behavior: logs, metrics, and traces.

**the Twelve-Factor App** — A methodology of twelve principles for building software-as-a-service applications that are portable, scalable, and maintainable in cloud environments, covering areas like config, dependencies, backing services, processes, and logs.

**trace ID** — A unique identifier attached to a single request as it propagates across services, used to correlate and reassemble all the spans/events belonging to that request in a distributed trace.

**undifferentiated heavy lifting** — The routine, non-differentiating operational work (provisioning servers, patching OSes, managing databases) that every organization must do but that doesn't itself create competitive advantage; a common justification for offloading it to managed cloud services.

**vendor lock-in** — The condition of being dependent on a particular provider's proprietary services or APIs to the extent that switching to another provider becomes costly or difficult, often weighed against the benefits of that provider's managed services.

**vertical scaling** — Increasing capacity by adding more resources (CPU, memory) to an existing instance/machine, as opposed to adding more instances (horizontal scaling).
