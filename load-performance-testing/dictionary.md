---
title: "Load & Performance Testing: Dictionary"
tags: [load-performance-testing, load-testing, k6, gatling, locust, capacity-planning, study-guide, dictionary]
---

# Load & Performance Testing — Dictionary

Every term used across the ten rungs of this guide, defined in plain English.

---

**Arrival pattern / Poisson process**: The statistical shape of how requests arrive over time — constant, bursty, diurnal, or randomly distributed. A Poisson process is a common model for "random, independent arrivals at a known average rate," used to generate a realistic open-loop request schedule instead of a rigid fixed interval.

**Backpressure**: A system's mechanism for signaling upstream that it cannot keep up, so producers slow down, queue, or get rejected instead of the system silently falling over. Verifying backpressure means proving under test that this signaling and shedding actually happens.

**Blast radius**: The scope of systems, users, or environments that could be affected if a load or stress test goes wrong — a shared database, a downstream partner API, or production traffic. Controlling blast radius (scoping the test target, using synthetic data, rate-limiting the generator) is what keeps a stress test from becoming an actual incident.

**Capacity planning**: The practice of translating a known or forecasted demand curve into a provisioning decision — how many instances, how much headroom, by when — using load-test results (especially the knee) as the raw input.

**Circuit breaker**: A software pattern that stops calling a failing or overloaded dependency after a threshold of errors, failing fast instead of piling up timeouts, and periodically probing to see if the dependency has recovered. Load tests verify a circuit breaker actually trips and resets under real saturation, not just in unit tests.

**Coordinated omission**: A measurement bug where a closed-loop load generator waits for each response before sending the next request, so during a system stall it silently sends fewer requests and never samples the worst latencies — making a struggling system's reported percentiles look better than what real users experienced.

**Distributed load generation**: Running the load-generating traffic from multiple machines or regions instead of one, needed when a single generator can't produce enough throughput or realistic geographic distribution to stress the system under test.

**Error rate**: The fraction of requests that fail (timeouts, 5xx responses, connection resets) during a test, tracked alongside throughput and latency as one of the three core signals — often the earliest and clearest indicator that a system has passed its knee.

**Game day**: A scheduled, sanctioned exercise — often against production or a production-adjacent environment — where a team deliberately induces load or failure to rehearse detection and response, with stakeholders informed and a rollback plan ready.

**Gatling**: A load-testing tool built on Scala/Akka with a code-based (Scala DSL) scripting model, strong async/HTTP support, and detailed built-in reporting; commonly chosen by teams comfortable with a JVM-based, code-first workflow.

**Graceful degradation**: A system's ability to keep serving reduced or lower-quality functionality under overload — shedding non-critical work, serving cached or simplified responses — rather than failing completely once past capacity.

**HdrHistogram**: A histogram data structure and library designed to record latency values across a huge dynamic range (microseconds to minutes) with configurable precision and constant memory, used by load-testing tools to compute accurate high percentiles (p99.9 and beyond) without the distortion of naive bucketing.

**Headroom**: The gap between a system's current typical load and its measured capacity (the knee), usually expressed as a safety margin (for example, "we provision for 2x expected peak"). Capacity forecasting is the process of deciding how much headroom is enough.

**JMeter**: An older, mature Java-based load-testing tool with a GUI-driven test-plan model and broad protocol support (HTTP, JDBC, JMS, and more), often used where GUI-based test authoring or long-established protocol plugins matter more than a modern code-first scripting model.

**k6**: A developer-centric load-testing tool scripted in JavaScript, built around virtual users (VUs) executing iterations, with first-class support for checks, thresholds (pass/fail gates), and easy CI integration — a common default for teams that want load tests to live alongside application code.

**The knee**: The point on a throughput-vs-load curve where added load stops producing added throughput and instead only adds latency (and eventually errors) — the practical capacity limit of the system under test, distinct from the eventual point of total collapse.

**Little's Law**: A queueing-theory identity — average number in a system equals arrival rate multiplied by average time in the system (L = λW) — used in load testing to reason about how many virtual users are needed to sustain a target throughput given an expected response time, or to sanity-check whether observed concurrency, throughput, and latency numbers are mutually consistent.

**Load shedding**: Deliberately rejecting or dropping a portion of incoming requests when a system is at or near capacity, so the requests that are accepted can still be served within acceptable latency, instead of letting the whole system degrade for everyone.

**Load test**: A test that drives realistic, expected-level traffic against a system to verify it meets its SLOs (latency, throughput, error rate) at that load — the baseline test type, distinct from stress testing which pushes past expected levels on purpose.

**Locust**: A Python-scripted, open-source load-testing tool where user behavior is defined as Python classes/tasks, with a web UI for controlling and monitoring runs and a distributed worker model for scaling generator capacity; popular with teams that want load-test scripts written in the same language as the rest of their tooling.

**Open-loop vs. closed-loop load generation**: In closed-loop generation, each virtual user waits for a response before issuing its next request, so throughput self-throttles when the system slows down — this is what causes coordinated omission. In open-loop generation, requests are issued on a fixed schedule regardless of response time, correctly exposing queuing and overload behavior the way real, independent users do.

**Percentile (p50/p95/p99/p99.9)**: A value below which a given percentage of measurements fall — p50 is the median, p99 is the value the slowest 1% of requests exceed. SLOs and pass/fail gates are defined on percentiles (usually p95 or higher) because the mean hides exactly the tail behavior that hurts real users.

**Performance budget**: An explicit, enforceable threshold a system must stay under (a p99 latency ceiling, a maximum error rate, a throughput floor), used to gate releases in CI so a regression is caught by the pipeline instead of discovered in production.

**Ramp profile**: The shape of how load is increased during a stress test over time — for example, stepping up in fixed increments and holding each step long enough to reach steady state — designed specifically to reveal the knee rather than jumping straight to a single target load.

**Request mix**: The proportion of different request/endpoint types in a load test's traffic (for example, 70% reads, 20% writes, 10% search), built from real production data so the test exercises the system the way real usage actually does.

**Saturation**: The state of a system or a specific resource (CPU, database connections, thread pool, queue) at or beyond its capacity to accept more concurrent work, the underlying condition that produces the knee in the throughput curve.

**SLI/SLO under load**: A service-level indicator (the metric, e.g. p99 latency) and its service-level objective (the target value, e.g. "p99 < 400ms") defined specifically for behavior under a stated load level, since a system's latency and error-rate characteristics change as load increases — an SLO with no stated load level is incomplete.

**Soak test**: A test that holds a moderate, sustained load for an extended period (hours or longer) specifically to catch problems that only appear over time — memory leaks, connection pool exhaustion, gradual resource drift — that a short test would never surface.

**Spike test**: A test that suddenly ramps traffic to a high level for a short period and then drops back, to verify how the system responds to a sudden surge and how quickly it recovers to baseline afterward — distinct from a stress test's gradual ramp.

**Stress test**: A test that deliberately pushes load beyond expected levels to find where and how the system breaks — its purpose is discovering the failure point and failure mode, not verifying normal-operation SLOs.

**Tail latency**: The latency experienced by the slowest fraction of requests (typically described via p95/p99/p99.9), which matters disproportionately because those slow requests are often the ones that time out, cascade into retries, or block downstream systems.

**Think time**: The simulated pause a virtual user takes between one request finishing and the next one starting, modeling the time a real user spends reading, deciding, or filling out a form. Omitting think time makes a load test artificially more aggressive than real traffic.

**Throughput**: The number of requests or operations a system completes per unit of time (requests/second), a system-level measure distinct from latency (a per-request measure) — a system can have high throughput and still have unacceptable tail latency.

**Traffic shape**: The combined profile of a load test's realism — its request mix, arrival pattern, think time, and payload size distribution — that together determine whether the test's results predict real production behavior or just describe a synthetic hammer.

**Vegeta**: A lightweight, command-line HTTP load-testing tool that issues requests at a specified constant rate (an explicitly open-loop design) and reports latency distributions, often used for quick, scriptable load checks rather than complex multi-step scenarios.

**Virtual user (VU)**: A simulated user/thread of execution in a load-testing tool that repeatedly runs a scripted flow (an "iteration") of requests, checks, and think time; the number of concurrent VUs is one of the primary levers used to drive load up during a test.
