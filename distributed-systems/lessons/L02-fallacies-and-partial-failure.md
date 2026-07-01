# The Eight Fallacies and the Shape of Partial Failure

> **The bugs that survive code review are the assumptions nobody wrote down**: name the eight comfortable lies that newcomers tell themselves about networks, then internalize the defining property of distributed systems — one node can be dead while its neighbors are perfectly fine, and you cannot tell the difference from the outside.

**Tier:** Beginner  ·  **Lesson handle:** A one-line-per-fallacy table (fallacy, concrete way it bites, observable symptom) plus a short paragraph defining partial failure and the dead-or-slow problem.

---

## Intuition

Picture a city's water supply. Every morning you walk to your kitchen tap, turn the handle, and water comes out. You do not think about the pumping station, the pressure regulators, the miles of pipe buried under streets, or the cast-iron valves maintained by a crew you have never met. You assume the water is there, that it arrives instantly, that there is enough pressure to fill your pot, that it is clean, that the pipes have not been rerouted overnight, and that the whole system is free for you to use with no extra charge per litre. For ninety-nine mornings this works perfectly, which is exactly why it fails to prepare you for morning one hundred.

On morning one hundred a water main breaks two neighbourhoods over. Your tap is fine. Your upstairs neighbour's tap is fine. But your neighbour across the street gets nothing — or worse, gets a thin, pressureless trickle that takes four minutes to fill a glass instead of four seconds. She calls the city and waits on hold. The city does not know yet. The break happened quietly, underground, at three in the morning. There is no error message, no alarm on anyone's phone. The pipe did not announce its failure; it just stopped delivering, and the absence is indistinguishable from "it will arrive any second now."

Distributed software is exactly this plumbing. Every time your code calls another machine — a database, an API, a message broker, a cache — you are opening a tap. The overwhelming majority of the time water comes out. So it becomes completely natural to write code as if the tap always works, as if the water always arrives instantly, as if there is always plenty of it, as if someone poisoning the pipes is someone else's problem, as if the plumbing never changes shape, as if one competent superintendent runs the whole network, as if using the water is free, and as if all taps in the world are plumbed the same way. Each of these assumptions is reasonable in isolation. Collectively, they constitute the eight fallacies of distributed computing — and each one is a silent time bomb waiting for morning one hundred.

---

## What's actually happening

### A brief history of the list

The eight fallacies were articulated by engineers at Sun Microsystems during the 1990s, drawing on accumulated pain from building large networked systems. Peter Deutsch is most often credited with the first seven; James Gosling added the eighth. The names have been stable for decades because the underlying physics has not changed. A 2020s microservices deployment makes every single one of these mistakes just as readily as a 1990s CORBA deployment did, just faster and at larger scale.

They are not a checklist in the sense of "fix these eight things and you are done." They are a perceptual frame. The goal is to make the comfortable assumption visible so that the design question becomes: when this assumption is violated — not if — what does my system do?

---

### Fallacy 1: The network is reliable

This one feels obvious when stated plainly. Of course networks drop packets. Of course routers crash. But the error rarely looks like "I believe the network never drops packets." It looks like code with no retry logic, no timeout, no error path for a lost response. The programmer did not consciously assume a reliable network; they just did not picture the case where the call never comes back.

The concrete bite: a service calls a downstream API to record a payment. The TCP connection is established. The request bytes leave the machine. Somewhere in transit — maybe a NIC, maybe an overloaded switch buffer, maybe the remote server accepted the connection and then rebooted — the response never arrives. The calling code, written with no timeout, blocks the thread. The next request blocks another thread. Within thirty seconds all threads in the pool are frozen waiting for responses that will never come. The service is now dead to its own callers, even though the downstream is back up.

The network is not a wire. It is a probabilistic, stateful, shared medium operated by hardware that degrades gradually and fails suddenly.

---

### Fallacy 2: Latency is zero

Latency being non-zero is even more physically certain than packets being dropped. Light through fibre travels roughly two hundred thousand kilometres per second. A round trip between data centres on opposite sides of a continent is a real physical distance. You cannot make that round trip faster by writing better code.

But the fallacy is not really about the speed of light. It is about the assumption that a remote call is "basically as fast as a local call." That assumption quietly shapes architecture. It leads engineers to call remote services in a loop: fetch a list of order IDs, then call the product service once per ID to resolve names. This pattern is called N+1, and in a single-process program it is mildly inefficient. In a distributed system it is a latency multiplier. Fetch a list of a hundred IDs, make a hundred sequential remote calls at two milliseconds each, and the operation that "should be fast" takes two hundred milliseconds — and that is the median case, not the slow case. Add cross-region deployment and the milliseconds become tens of milliseconds; two hundred remote calls become seconds.

The chattiness fallacy is the most common way Fallacy 2 kills performance in practice. Systems designed assuming local-call speeds reveal themselves the moment the teams involved are deployed into different regions.

---

### Fallacy 3: Bandwidth is infinite

Even when latency is acceptable, volume can overwhelm a link. Logs, metrics, event streams, serialized object graphs — modern services generate enormous amounts of data, and it all has to travel through finite pipes. A service that fetches whole database rows when it only needs two fields, that sends un-compressed JSON when it could send a compact binary format, or that streams a full dataset when it could send a diff — all of these are making the bandwidth-is-infinite assumption.

The bite typically looks like a service that works perfectly at moderate traffic and silently degrades as data volumes grow, eventually causing timeouts that look exactly like Fallacy 1 failures but have a different root cause. The link is not broken; it is saturated.

---

### Fallacy 4: The network is secure

Network security is deeply unsexy to think about while building features. The happy path does not involve an adversary. But production networks are not private. They run over shared infrastructure, shared clouds, shared data centres. Traffic can be observed. Certificates expire without warning. Service-to-service calls made over plain HTTP in "internal" environments have been observed by co-tenants, misconfigured load balancers, and compromised internal hosts.

The bite from ignoring this fallacy is usually not immediate. Security failures are characteristically delayed — the assumption holds fine until an attacker finds the gap, which happens on their schedule, not yours. By then the cost of fixing it is much higher than the cost of building it in.

---

### Fallacy 5: Topology doesn't change

"Topology" means the physical and logical layout of the network — which machines exist, what addresses they have, which subnets can reach which other subnets. In a 1990s data centre, topology changed infrequently: a new server was racked, cabled, and configured over days or weeks. The assumption that topology is stable was not unreasonable.

In a cloud environment with autoscaling, containers, and orchestration, topology changes constantly. Instances come and go in seconds. IP addresses are recycled. Network policies update dynamically. A service discovery record that was accurate ten seconds ago may now point at a terminated instance. Firewalls that were provisioned manually by one team may be overwritten by another team's infrastructure-as-code.

The bite: a service hardcodes the IP addresses of its dependencies. This works in staging. In production with autoscaling it fails randomly, because the hardcoded address stops being valid the moment the target autoscales or a deployment rolls over. The debugging experience is maddening because the system works most of the time.

---

### Fallacy 6: There is one administrator

This fallacy is about organizational assumptions baked into technical design. When one administrator controls the whole network, you can make policy changes atomically: update the firewall, notify all the teams, done. When multiple teams own different pieces of the infrastructure — which is true in virtually every non-trivial production environment — policy changes require coordination across organizational boundaries. TLS certificates are managed by one team, network ACLs by another, application deployments by a third. Each has its own change windows, its own processes, its own priorities.

The bite: a service needs a new outbound port opened to reach a third-party API. The network team's change window is Thursday. It is Tuesday. The service cannot deploy until Thursday. The system was designed assuming someone would just flip a switch; instead there is a ticket, a review, a window, and a rollback plan.

The deeper structural problem: when something breaks at the intersection of two teams' responsibilities, both teams will initially assume it is the other team's problem. Debugging takes longer than the failure itself.

---

### Fallacy 7: Transport cost is zero

Sending data over a network has real costs: financial costs in cloud environments (egress fees, inter-AZ transfer fees), latency costs, and CPU costs for serialization, deserialization, encryption, and checksumming. The financial cost in particular is invisible at the level of a single request and only shows up in billing dashboards at the end of the month — by which time the architecture is already in production.

The bite: a batch job that runs daily copies a large dataset across cloud availability zones to perform a join. At low data volume this is fine. At high data volume the egress bill is significant, and the data transfer time is now a material part of the job duration. The fix (co-locate the computation with the data) requires an architectural change that is expensive after the fact.

---

### Fallacy 8: The network is homogeneous

Every machine on your network runs the same operating system, the same runtime version, with the same byte order, the same default character encoding, and the same notion of what a timestamp means. Or does it?

In practice, production environments are heterogeneous. Legacy services run on older OS versions. Microservices are written in different languages with different serialization libraries. One service treats a timestamp as UTC; another uses local time. One serializer represents null as an absent field; another represents it as a literal null token. The mismatch is invisible until two services that "should" be able to talk to each other produce silently corrupted data.

The bite: a service written in one language sends a JSON payload with a floating-point number. The receiving service, written in a different language, parses it as a string because the field name collides with a reserved keyword in its deserialization framework. No error is raised. The downstream computation silently produces wrong results. This class of bug is notoriously hard to find in testing because test environments are typically more homogeneous than production.

---

### The fallacy map at a glance

Before going further, here is how the eight relate to each other conceptually:

- Fallacies 1, 2, 3 are about the physical properties of the network: reliability, latency, bandwidth. These are physics. You cannot fix them; you can only design around them.
- Fallacy 4 is about trust: the network is a shared, adversarial environment.
- Fallacy 5 is about mutability: topology is dynamic, especially in cloud.
- Fallacy 6 is about organization: the humans managing the network are multiple teams with different incentives.
- Fallacy 7 is about economics: using the network costs money and time.
- Fallacy 8 is about compatibility: the machines on the network are not identical.

None of these is a software bug. All of them show up as software bugs when the code ignores them.

---

### Partial failure: the defining property of distributed systems

Now we can be precise about what makes distributed systems different from everything that came before.

In a single process — a desktop app, a command-line tool, a monolithic server — failure is binary and total. If the process crashes, everything in it crashes together. The function call you were waiting for is in the same process; when the process dies, your wait ends. You get an exception. You know something went wrong. The failure is complete and immediately observable from within the system.

Across a network, failure is neither binary nor total. This is the definition of partial failure: one node can fail while its neighbors continue running. The database replica that holds your writes can fall off the network while the primary and the two other replicas remain healthy. The job queue consumer can crash while the producer keeps publishing. The CDN edge node serving users in one region can start dropping connections while users in every other region are served perfectly.

Partial failure is not a bug in distributed systems. It is a structural property that follows directly from physics. The machines are separate. They run on separate hardware. They are powered separately. They are connected by a network that is not part of either of them. There is no shared fate.

This has a profound consequence: from the perspective of any given node, a failure in a remote node is not directly observable. You do not receive an exception that says "the remote node has crashed." You receive silence, or a timeout, or a network error that could mean fifty different things. The remote node's failure is an inference you make from the absence of expected communication.

---

### The dead-or-slow problem

Here is the problem in its sharpest form. You send a request to a remote service. You wait. And wait. And wait.

Is the remote service dead?

Or is it alive and just slow?

You cannot tell.

The remote service could be:

- **Crashed.** The process exited. No response will ever come.
- **Pausing for garbage collection.** The runtime is doing a stop-the-world GC pass. The service will resume and respond, but not for another two hundred milliseconds, or two seconds, or twenty seconds — you do not know which.
- **Swapping to disk.** The machine ran out of memory and started paging. The service is alive but responding hundreds of times more slowly than normal.
- **Behind a congested link.** The service is fine; the network between you and it is saturated. Responses are buffered and delayed.
- **Alive but overloaded.** The service accepted your request but its thread pool is full; your request is sitting in a queue waiting for a worker to become free.
- **Alive but stuck.** The service received your request and is waiting on its own downstream dependency, which is in turn dead or slow. The wait propagates.

From the outside, all of these states look identical: you sent a request, you have not received a response. The only instrument you have is time.

This is the dead-or-slow problem, and it is not solvable in principle. There is no network operation you can perform that definitively answers "is that machine crashed?" You can send a ping; if you get a reply, you know the machine can respond to pings. But a machine that can respond to pings can still have a crashed application, a full thread pool, a stuck garbage collector, or a broken dependency. And if your ping does not get a reply, you still cannot tell whether the machine is down or whether your ping itself was lost in transit.

This is why computer scientists say that failure detection in asynchronous networks is fundamentally a suspicion problem, not a certainty problem. A failure detector does not prove a node has failed. It suspects the node has failed, based on the absence of expected messages within an expected window of time.

The window of time is the timeout. The timeout is, in essence, your answer to the question "how long am I willing to wait before I decide to stop waiting?" It is not a detection of failure. It is a decision to act as if failure has occurred. This is a subtle but important distinction: you are not detecting that the remote node is dead; you are deciding that you have waited long enough that acting as if it is dead is more useful than continuing to wait.

This motivates nearly every technique that comes later in this guide. Timeouts exist because of the dead-or-slow problem. Retries exist because "acting as if it failed" sometimes means trying again. Circuit breakers exist because "acting as if it failed" sometimes means stopping all tries for a while. Health checks exist, and are systematically insufficient for the same reason — a health check that returns success only tells you the machine could respond to a health check, not that it is doing real work correctly.

---

### Why a health check is not enough

This deserves its own paragraph because it is a mistake made constantly in production systems. Teams add a health-check endpoint to their services — something that returns HTTP 200 to prove the process is running. They configure their load balancer to remove nodes that fail this check. They feel confident that their system will automatically route around dead nodes.

But the health check only catches one of the many faces of partial failure: the face where the process has exited. A process that is alive and passing its health check can simultaneously be:

- Not accepting new work because its thread pool is exhausted by slow downstream calls
- Responding to health checks at normal speed but processing real requests five times slower
- Successfully connecting to the database but returning wrong results because of a bad configuration change
- Healthy at the moment of the check but crashing one second later due to a memory leak

The health check is better than nothing. It should not be confused with "I have solved the detection problem." It has not. It has solved the cheapest and most visible version of the detection problem and left the expensive, subtle versions untouched.

---

## The workflow (copy this)

Use this as a structured review pass for any service design or any dependency relationship you are about to add.

1. **List every external dependency.** Write down every network call your service makes: databases, other services, third-party APIs, message brokers, object storage. Do not include library calls that are purely local computation.

2. **Run the fallacy checklist against each dependency.**
   - Can this dependency be unavailable? What does my service do when it gets no response?
   - Can this dependency be slow? What does my service do when it responds in ten times its normal latency?
   - Can I be sending too much data here, or receiving too much? Do I have a size budget?
   - Is this communication happening over an authenticated, encrypted channel?
   - Does my service depend on this dependency's address being stable? How does it discover the address?
   - Who owns this dependency? If there is a policy change or an outage, who do I call?
   - What is the cost of this call, financially and in latency, at ten times today's volume?
   - Are there serialization or encoding assumptions between my service and this dependency?

3. **For each dependency, answer the slow question, not just the down question.** "What happens when this is down?" is the easy version. "What happens when this is slow — when each call takes five seconds instead of fifty milliseconds, but eventually succeeds?" is the hard version. Slow failures are more dangerous than clean failures because they hold resources (threads, connections, memory) for longer.

4. **For each dependency, write down what you do when you decide to stop waiting.** This is the timeout decision. It is not enough to say "we time out." You need to say: how long, and then what? Do you return an error to your caller? Do you use a cached value? Do you retry? Do you fail open (proceed with degraded behavior) or fail closed (refuse to proceed)?

5. **Identify which fallacies your system currently has no answer for.** You do not need to solve all eight before shipping. But you should be able to name the risks you are carrying consciously. The ones you cannot name are the ones that will surprise you.

---

## Produce the artifact

Copy this table into your design document or engineering notebook for the system you are currently working on or reviewing. Fill in the "Concrete bite in your system" and "Observable symptom" columns for each fallacy by thinking about your specific dependencies.

```
## Fallacy Checklist — [System Name]

| # | Fallacy | Concrete bite in your system | Observable symptom when violated |
|---|---------|------------------------------|-----------------------------------|
| 1 | Network is reliable | [e.g., payment call with no retry] | [e.g., threads block, pool exhausted] |
| 2 | Latency is zero | [e.g., N+1 calls to product service] | [e.g., 200ms becomes 4s cross-region] |
| 3 | Bandwidth is infinite | [e.g., fetching full rows for ID lookup] | [e.g., link saturation, timeouts] |
| 4 | Network is secure | [e.g., internal service-to-service over HTTP] | [e.g., data observed by co-tenant] |
| 5 | Topology is static | [e.g., hardcoded IPs in config] | [e.g., random failures after autoscale] |
| 6 | One administrator | [e.g., firewall rule owned by another team] | [e.g., deployment blocked for days] |
| 7 | Transport is free | [e.g., cross-AZ dataset copy in daily job] | [e.g., unexpected egress bill, slow job] |
| 8 | Network is homogeneous | [e.g., timestamp format assumed UTC] | [e.g., silent wrong results in downstream] |

## Partial Failure Summary

[Write one paragraph here: describe the worst partial failure mode in your system — the scenario where one node is slow or degraded while the rest are healthy. What holds resources? What is the observable blast radius? How do you currently distinguish dead from slow, and what is the answer when you cannot?]
```

A completed artifact for a simple e-commerce checkout service might look like:

```
## Partial Failure Summary

The worst partial failure mode is the inventory service becoming slow but not dead during
a flash sale. The checkout service calls inventory synchronously to confirm stock before
accepting payment. If inventory responds in 8 seconds instead of 80ms, each checkout
request holds an HTTP thread and a database connection for 8 seconds. At peak traffic of
200 concurrent checkouts, thread pool exhaustion occurs within 1 minute, and the checkout
service begins refusing all requests — including ones that do not need inventory at all.
Currently we have no timeout on the inventory call. We cannot distinguish a crashed
inventory service from a slow one. The plan is to add a 500ms timeout and a circuit
breaker, and to pre-cache stock status with a short TTL so the checkout service can
proceed with the cached value when the circuit is open.
```

---

## Pitfalls

**Pitfall 1: Health checks that only catch dead, not slow.**
The tell: your load balancer removes nodes that fail HTTP health checks, and you consider the detection problem solved. You discover in production that a node can pass its health check while being effectively useless — not processing requests, not releasing threads, just alive enough to answer `/health`. Fix: treat health checks as a floor, not a ceiling. Add metrics-based signals (p99 latency, error rate, queue depth) to your routing decisions. A node with 100% error rate should be treated as unhealthy even if it is alive.

**Pitfall 2: Assuming a successful ping means a healthy service.**
The tell: your runbook says "first, ping the host" as a diagnostic step, and if ping succeeds you conclude "the host is up." The ping proves the kernel's network stack is alive and can respond to ICMP. The application process, the database connection pool, the thread pool, and every downstream dependency can all be broken simultaneously while ping succeeds. Fix: distinguish infrastructure health (can the machine route packets?) from application health (is the application doing work correctly?). They are different questions with different answers.

**Pitfall 3: Treating "one admin" as meaning your team.**
The tell: your team owns the service and the database and the network between them, so you assume no coordination cost for changes. Then you discover the cloud provider controls the physical network, the platform team controls Kubernetes network policies, the security team controls TLS certificate issuance, and your team controls the application. All four parties' processes must align for certain changes. Fix: map the ownership boundaries of every component in your system before you need to make an emergency change. Know which team to call at 2am for each dependency.

**Pitfall 4: Ignoring topology change in cloud autoscaling.**
The tell: your service works perfectly in staging, where instances are stable. It fails in production with random connection errors after deployments or scaling events. You find hardcoded IPs or DNS records with TTLs too long to capture autoscaling turnover. Fix: use service discovery (cloud-native load balancers, service meshes, or DNS with short TTLs) for all service-to-service addressing. Never hardcode IPs. Treat every address as potentially stale.

**Pitfall 5: Security as a post-launch concern.**
The tell: internal service-to-service communication runs over plain HTTP because "it's all internal." TLS is on the roadmap. Authentication is planned for after the MVP. Fix: retrofitting mTLS and service authentication to a running production system is expensive, risky, and tends to get deferred indefinitely. The cost of building it in from the start is small; the cost of adding it later is large. Make security-by-default the starting position, not the destination.

**Pitfall 6: Diagnosing partial failure as "the network is down."**
The tell: an on-call engineer looks at a timeout alert and says "the database must be down" — but the database is fine, it is just slow because of a large query from a batch job running in parallel. The diagnosis leads to a wrong remediation (restarting the database, which makes things worse). Fix: before concluding a dependency is dead, ask "could it be slow?" Check latency metrics, not just availability metrics. The dead-or-slow distinction changes every decision that follows.

---

## Terms used

- **Fallacies of distributed computing** — the eight false assumptions newcomers make about networks: that it is reliable, that latency is zero, that bandwidth is infinite, that it is secure, that topology is static, that one administrator manages it, that transport is free, and that all nodes are homogeneous. Each assumption is violated regularly in production.

- **Partial failure** — the defining property of distributed systems: one node can fail while others keep running, unlike a single process where all components share fate. From any given node, a remote node's failure is not directly observable — only inferable from the absence of expected communication.

- **Fault** — a defect in a component (a crashed process, a corrupted message, a saturated link). A fault becomes a failure when it affects the behavior visible to the system's users. Faults happen constantly in large distributed systems; good design contains them before they become failures.

- **Failure detector** — a component that suspects (never definitively proves) that a node has failed, typically by watching for missing heartbeats or timeouts. The fundamental result is that in an asynchronous network, failure detectors can be accurate or timely but not simultaneously both.

- **Latency** — the time a network call takes from initiation to completion. Has a physical floor (the speed of light across the distance), a practical floor (hardware, OS, protocol overhead), and a highly variable tail (queuing, GC, congestion) that can be orders of magnitude above the median.

- **Bandwidth** — the volume of data a network link can carry per unit time. Distinct from latency: high bandwidth does not mean low latency, and low latency does not mean high bandwidth. A satellite link can have high bandwidth and terrible latency; a serial cable can have low latency and tiny bandwidth.

- **GC pause** — a stop-the-world pause triggered by a garbage-collected runtime (Java, Go, etc.) to reclaim memory. During a GC pause the process stops responding to all requests. From the outside it is indistinguishable from a crash. Modern runtimes minimize GC pause duration but cannot eliminate it entirely.

- **Dead-or-slow problem** — the inability to distinguish a crashed remote node from a merely slow one (due to GC pauses, memory pressure, network congestion, or overload) using only network observations. The only instrument available is time: a timeout is a decision to act as if failure occurred, not a proof that it did.

---

## Going deeper

**Read:** The original articulation of the fallacies has been written about widely; the most accessible entry point is searching for "Fallacies of Distributed Computing" by name. The foundational intuition — that distributed systems fail in partial, not total, ways — is also the opening chapter of many distributed systems textbooks. Kyle Kingsbury's Jepsen analyses (jepsen.io) provide real-world evidence for each of these fallacies appearing in production databases.

**Practice:** Take a service you currently own or can access. Draw a dependency graph — every network call the service makes, to what, how often. Then run the eight-fallacy checklist against each edge. Write the artifact table. For at least one dependency, draft the partial failure paragraph: what does it look like when that dependency is slow (not dead)?

**Bridge to Rung 3:** You now understand why partial failure exists and why the dead-or-slow problem is unresolvable in principle. The immediate practical consequence is: every network call needs a bound on how long it will wait. That bound is a timeout. But a timeout by itself creates a new question: what do you do after it fires? If you give up, you may be abandoning a request that would have succeeded in another hundred milliseconds. If you retry immediately, you may be doubling load on an already overloaded system and turning a partial outage into a total one. Rung 3 is exactly this problem: how to write the client side correctly — timeouts with sensible durations, retries with exponential backoff, jitter to avoid thundering herds, and budgets plus circuit breakers to prevent a blip from becoming a self-inflicted outage.
