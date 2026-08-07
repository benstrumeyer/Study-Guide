# Queueing Theory and Capacity Planning — Dictionary

**Amdahl contention (σ)** — The serialized fraction of work in the Universal Scalability Law; it flattens the linear-scaling curve as nodes are added because that portion cannot be parallelized.

**Arrival rate (λ)** — The rate at which requests, customers, or tasks enter a system; the "λ" in Little's Law and the numerator of utilization (ρ = λ/μ).

**Autoscaling** — Automatically adding or removing capacity in response to a scaling signal; treated as a slow reflex whose real math question is whether the system survives the minutes before added capacity arrives, not merely whether capacity can be added.

**Back-of-envelope sizing** — The capacity-estimation recipe of QPS × per-request cost × headroom ÷ per-node capacity, cross-checked with a second derivation and delivered with named assumptions.

**Backpressure** — A designed limit, such as a queue placed in front of a pool, that pushes contention back toward the caller instead of letting an oversized pool silently move the queue into a downstream system like the database.

**Bandwidth** — The rate of data transfer, distinguished from payload (the size of a single unit of data); bandwidth is computed as payload × rate.

**Cache state** — The warm/cold condition of caches during a load test; realistic cache state (along with warm-up and payload realism) is required for a load test's throughput-latency curve to be trustworthy.

**Capacity model** — A turned-vague-requirement-into-numbers construction built from a dominant resource, named assumptions, a failure threshold, and cost, used to reason about capacity in a design review.

**Closed-loop generator** — A load-testing traffic generator that waits for each response before issuing the next request, which can understate true latency under load (contrasted with an open-loop generator).

**Coherency/crosstalk (κ)** — The pairwise coordination cost term in the Universal Scalability Law; it bends the scaling curve downward and, past a point, causes retrograde scaling.

**Concurrency** — The number of requests, tasks, or units of work in flight/in the system at once; the quantity Little's Law solves for as L = λW, and the target for pool sizing.

**Connection pool** — A bounded set of reusable connections that caps concurrency to a downstream resource; sized via Little's Law as roughly target throughput × per-task latency.

**Contention point** — The point on a scaling curve, readable qualitatively, where Amdahl contention (σ) becomes visible as diminishing returns from adding nodes.

**Coordinated omission** — A measurement artifact in load testing (and in percentile reporting generally) where slow responses cause fewer requests to be sent, undercounting the true tail latency unless specifically measured around.

**Dominant resource** — The single resource (CPU, I/O, a pool, a downstream dependency, etc.) that actually limits capacity in a system, and the thing a capacity model must identify.

**Fan-out** — The pattern of a single request touching many downstream servers; per "The Tail at Scale," fan-out means the p99 latency of the servers touched becomes the effective median latency of the overall request.

**Failure threshold** — The point at which a system's behavior under load is deemed unacceptable; one of the named components of a capacity model used in design review.

**Growth runway** — The margin built into a capacity estimate to account for expected future growth, alongside peak-to-average ratio and headroom.

**Hedged requests** — A tail-latency mitigation in which a duplicate request is issued if the first is slow, reducing the odds that a single slow server dominates the result.

**Histogram** — The honest record of a latency distribution, in contrast to a single averaged mean or an averaged percentile, which can misrepresent the underlying data.

**I/O-bound vs CPU-bound** — The distinction that determines pool-sizing rules: I/O-bound pools can be sized larger than core count since threads spend time waiting, while CPU-bound pools should track available cores.

**Knee** — The point on a throughput-latency curve where the linear region ends and latency begins rising disproportionately; the number to size a system for, not the peak throughput the curve later reaches.

**Latency** — The time a single request takes to complete; described as the "speed limit," distinct from throughput (the "lane count").

**Linear scaling** — The fantasy baseline in the Universal Scalability Law where adding N nodes yields N× throughput, before Amdahl contention and coherency/crosstalk bend the curve.

**Little's Law** — The relation L = λW: the number of items in a system (concurrency) equals the arrival rate times the average time each item spends in the system (residence time); holds under a steady-state assumption and applies to servers, queues, pools, and whole systems.

**Load shedding** — Deliberately rejecting or dropping excess load as a last line of defense, distinct from and complementary to autoscaling.

**M/M/1 wait formula** — The formula W = S/(1−ρ), used as intuition for why wait time explodes as utilization ρ approaches 1.

**Min-instance floor** — A lower bound on instance count maintained under an autoscaling policy so capacity never drops below a safe minimum, part of an asymmetric (fast-out, slow-in) scaling policy.

**Open-loop generator** — A load-testing traffic generator that issues requests on a fixed schedule regardless of response times, giving a more honest picture under saturation than a closed-loop generator.

**Payload** — The size of a single unit of data transferred; combined with rate to produce bandwidth (payload × rate = bandwidth).

**Peak-to-average ratio** — The ratio between peak load and average load, a factor accounted for in back-of-envelope capacity sizing.

**Percentiles (p50/p95/p99/p99.9)** — Points in a latency distribution below which a given percentage of requests fall; used because means and averaged percentiles misrepresent user experience, especially under fan-out.

**Pool exhaustion** — The failure state in which a thread pool or connection pool runs out of available capacity, a symptom that pool sizing is undersized for the offered concurrency.

**QPS (queries/requests per second)** — A throughput rate; one of the core units of Rung 1, requiring conversion between time windows and clear labeling to avoid ambiguity.

**Queue depth** — The number of items waiting in a queue; usable as an autoscaling signal alongside CPU and concurrency.

**Residence time (W)** — The average time a unit spends in a system; the "W" in Little's Law (L = λW).

**Retrograde scaling** — The regime in the Universal Scalability Law where adding more nodes actually decreases throughput, caused by coherency/crosstalk (κ) dominating at high node counts.

**Saturation** — The state where a system's utilization approaches its limit and queues grow unbounded; the third regime of a throughput-latency curve, after the linear region and the knee.

**Scale-out lag** — The delay between an autoscaling signal firing and new capacity actually becoming available; the central risk autoscaling math must provision for.

**Scaling signal** — The metric (CPU, concurrency, or queue depth) an autoscaling policy monitors to decide when to add or remove capacity.

**Service rate (μ)** — The rate at which a server or system completes work; the denominator of utilization (ρ = λ/μ).

**Steady-state assumption** — The condition under which Little's Law holds — arrival and service rates are stable over the averaging window — and a limitation, since the law does not capture tails or transients.

**Tail latency** — The latency experienced at the high percentiles (e.g., p99, p99.9) of a distribution; the focus of Rung 4 because it dominates user experience once requests fan out to many servers.

**Thread pool** — A bounded set of reusable threads that caps concurrent execution; sized via Little's Law as roughly target throughput × per-task latency, with different rules for I/O-bound vs CPU-bound work.

**Throughput** — The rate at which a system completes work, described as the "lane count," distinct from latency (the "speed limit").

**Throughput-latency curve** — The curve produced by a load test showing latency as a function of offered throughput, with a linear region, a knee, and a saturation region.

**Universal Scalability Law (USL)** — A model of how throughput scales with added nodes, incorporating linear scaling as a baseline, Amdahl contention (σ) that flattens the curve, and coherency/crosstalk (κ) that bends it into retrograde scaling.

**Unbounded queue** — A queue with no capacity limit, which at high utilization (ρ near 1) allows wait time to grow without bound, per the M/M/1 wait formula.

**Utilization (ρ)** — The fraction of capacity in use, ρ = λ/μ; latency degrades sharply as ρ approaches 1, with a practical operating ceiling around 70–85%.

**Warm-up** — The period during which a system's caches and other state have not yet reached steady operating condition; must be accounted for so a load test's results reflect realistic conditions.
