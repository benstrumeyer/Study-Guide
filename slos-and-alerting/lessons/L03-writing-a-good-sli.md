# L03 — Writing an SLI That Measures the User's Experience

> **The measurement is the argument**: a vague reliability wish produces arguments; a precise SLI specification produces a number everyone can audit.

**Tier:** Novice  ·  **Lesson handle:** A complete SLI specification for one user journey: event definition, good-criteria with thresholds, valid-set with exclusions, percentile choice, and measurement vantage point.

---

## Intuition

Picture a referee watching a soccer match. Their job is not to have a *feeling* about whether things went well. Their job is to apply an exact, pre-agreed rule: the ball must completely cross the line between the posts and below the crossbar. Every pixel of the ball must be on the far side of the line. Nothing about "mostly in" or "it looked good from here." The rule is precise enough that any two referees, watching the same video frame, reach the same verdict.

An SLI is that rule for your service. Before you write one, every conversation about reliability sounds like this: "It felt slow today." "No it didn't, the dashboard looks fine." "Well, a customer complained." "Customers always complain." Nothing resolves because nothing is falsifiable. Once you have a real SLI, the conversation becomes: "The checkout latency SLI was 98.2% for the last hour." "The target is 99.5%." "We are burning budget fast. What do we do?" Two people, same number, same decision surface.

The rest of this lesson is about building the rule precisely enough that it could be evaluated by someone who has never spoken to you — just from your logs, your tracing system, or your browser telemetry.

---

## What's Actually Happening

### The skeleton: good events over valid events

Every SLI reduces to this fraction:

```
SLI = (count of good events) / (count of valid events)
```

The result is a number between 0 and 1, usually expressed as a percentage. 99.3% means 99.3 out of every 100 valid events were good. Simple arithmetic — but the precision lives entirely in how carefully you defined "good" and "valid." Get either wrong and the number is lying to you, and you will not know it.

In a metrics system, that ratio is usually one query over another query, both scoped to the same window:

```promql
sum(rate(http_requests_total{job="search-api", code=~"2.."}[5m]))
  /
sum(rate(http_requests_total{job="search-api"}[5m]))
```

### Step one: define the event

The event is the atomic unit of user interaction you are measuring. This sounds obvious and turns out to be surprisingly easy to get wrong.

Ask yourself: what is the smallest thing a user does that they would notice failing? For a web API, the event is usually a single HTTP request. For a checkout flow, you might care specifically about the POST to `/orders`, not every request to every endpoint. For a search feature, the event is a search query and its result set. For a batch pipeline, the event is a single job run. For a message queue consumer, the event might be a single message processed end to end.

The temptation is to define the event as "a user session" or "a visit" — some big aggregate. Resist it. Aggregates are hard to count uniformly and they hide the granularity you need to diagnose problems. Pick the smallest meaningful unit of work the user sends your system, and count each instance.

One more constraint: the event must be countable from your actual data. If you cannot get a count of this event from your logs or metrics, your SLI is theoretical. You need to be able to point at a query, a metric name, a log filter, and say "that's the denominator."

### Step two: define "good"

A good event is one that the user would consider successful. The word "would" is doing a lot of work. You are making a judgment about the user's experience from inside the system — which means you have to pick concrete, binary criteria that proxy for user satisfaction.

The criteria need to be specific enough to evaluate without ambiguity. "The response was fast" is not a criterion. "The response was received within 300 milliseconds" is a criterion. "The response was correct" is not a criterion. "The response body contained a valid JSON object with a non-empty `results` array, and the HTTP status was 200" is a criterion.

Most goodness criteria fall into a few buckets:

**Status codes.** For HTTP services, a 2xx response generally signals success. You need to decide whether 3xx counts (redirects may be fine or may be a symptom of misconfiguration), whether 4xx counts (often the client's fault, not a reliability failure — though a flood of 4xx can signal something is wrong with your input validation or your API contract), and whether 5xx always counts as bad (yes, almost always). Be explicit.

**Latency threshold.** Pick a number in milliseconds (or seconds) below which the response is considered timely. This number should come from user research, past behavior, or industry knowledge about the type of interaction — not from what your 99th percentile happens to be today. For interactive UI actions, humans begin to notice delay around 100ms and start abandoning around 1 second. For background jobs or data exports, tolerances are much longer. The point is to choose a threshold with a reason, not a guess.

**Correctness checks.** For some services, a successful status code is not enough. A search service could return 200 with an empty results list when it should not. A payment service could return 200 with the wrong charge amount. A recommendations service could return 200 with a completely stale model. Correctness criteria require you to actually inspect the response body or compare it against a reference — which is expensive but sometimes the only honest measure. Be specific: "response body JSON validates against schema X" or "returned item count is greater than zero when the query term has known results."

**Freshness bounds.** For services that serve data rather than compute results on demand — a caching layer, a data pipeline output, a read replica — freshness matters. A user querying "what's my current balance" expects data that is no more than a few seconds old. An analytics dashboard might tolerate data that is hours old. The freshness SLI measures whether the data the user received was within the agreed staleness bound, not just whether the request succeeded.

Write these criteria as a bulleted list you could hand to an engineer who has never worked on your service, and they should be able to write the log filter that computes the SLI from scratch.

### Step three: define the valid set (and the exclusions)

The denominator is as important as the numerator. The valid set is everything you are willing to be held accountable for. Get this wrong and you are lying — either flattering yourself or penalizing yourself unnecessarily.

The most common exclusions, and why they matter:

**Health checks and synthetic monitors.** Every load balancer, every Kubernetes liveness probe, every uptime monitor hits your service constantly. These are not user interactions. If they fail — say because you restart a pod — they look like a huge spike of failures, but no user experienced anything. Including them inflates your denominator and makes outages look worse than they are from a user perspective. Exclude them by user-agent, by source IP range, or by endpoint path.

**Client-cancelled requests.** When a user navigates away before the response arrives, their browser sends a connection reset. Your server logs this as an error or an incomplete response. But the user cancelled — they do not care about the response anymore. Counting these as failures is unfair to your service and muddies the picture. Filter them by the TCP RST signal or the specific log code your server emits for client-side disconnects.

**Non-user traffic.** Internal services calling your API, developer load tests, CI pipelines hitting your staging endpoint that happens to point at production, data migration scripts — none of these represent user interactions. Identify them by authenticated identity, by a test header, or by IP range, and exclude them.

**Known-invalid inputs.** If a request is malformed in a way that makes it categorically impossible to serve — missing a required authentication token, requesting a resource that definitionally does not exist — a 4xx response is correct behavior, not a reliability failure. Whether to exclude these depends on your service contract. If your API guarantees that authenticated users will never receive 4xx, include them. If 4xx is expected for unauthenticated requests, exclude them.

The discipline here is to exclude things that would produce false signals — either false failures (you are blamed for something you cannot fix) or false successes (you look reliable while users suffer). When in doubt, write down the reason for each exclusion. "We exclude health checks because they are not user interactions" is a complete reason. "We exclude 5xx responses from the payment provider because they represent an upstream failure, not ours" requires more scrutiny — you are responsible for your user's experience even when a dependency fails.

### The SLI category menu

There are six recognized categories of SLI. Most non-trivial services need two or three; most services do not need all six.

**Availability.** The most fundamental: was the service reachable and did it respond at all? An availability SLI usually counts 2xx responses divided by all non-excluded requests. This is the SLI everyone starts with, but it is often not enough on its own. A service can be perfectly available while being so slow that users give up.

**Latency.** How long did it take? This is the second SLI almost every interactive service needs. Covered in depth in the percentile section below.

**Correctness.** Did the response contain the right data? The hardest SLI to measure because it requires semantic knowledge of what "right" means, but the most important for data-serving systems. A financial reporting service that returns 200 with wrong numbers is worse than one that returns 500.

**Freshness.** How old was the data? Relevant for any system that caches, replicates, or pipelines data. The SLI measures what fraction of responses delivered data that was within the agreed staleness bound.

**Throughput.** Did the service handle the required volume? Relevant for streaming systems, batch processors, and high-volume ingest pipelines. The event here might be "did the service process at least N messages per second during this window?" rather than a per-request ratio.

**Durability.** For storage systems: is the data still there when retrieved? A durability SLI measures what fraction of data written to the system can be successfully read back over time. This is the SLI that matters for databases, object stores, and backup systems. It is rare to measure continuously — usually sampled.

Pick the categories that correspond to the user complaints you most dread. If users complain about slowness, add a latency SLI. If they complain about stale prices, add a freshness SLI. Do not add a category you have no mechanism to measure.

### Latency must be a percentile, not a mean

This is one of the most important ideas in the whole field of reliability measurement, and it is worth dwelling on.

The arithmetic mean of a latency distribution is almost always misleading. Here is why. Suppose you have 1,000 requests in one minute. Nine hundred of them respond in 50ms. The remaining 100 take 4,000ms. The mean is: (900 × 50 + 100 × 4000) / 1000 = (45,000 + 400,000) / 1000 = 445ms. That sounds slow but vague. Now look at the percentile picture: p50 is 50ms, p90 is 50ms, p99 is 4,000ms.

The mean told you "a bit slow." The p99 told you "one in a hundred users waited four full seconds." Those are completely different operational realities. The users experiencing 4,000ms latency are disproportionately likely to be your highest-traffic users (who make more requests and thus hit more of the distribution), users on slow networks (who already have less tolerance), and users deep in long user sessions (who are invested and will remember). The mean obscured their experience entirely.

The p99 latency is the latency at or below which 99% of requests are served. The p99.9 (sometimes written p999) is the threshold below which 99.9% of requests fall — only one in a thousand is slower. Which percentile to choose depends on your context:

- **p50**: the median experience. Good as a sanity check. Bad as an SLI because it hides half of all user requests.
- **p90** or **p95**: a reasonable choice for services where you want to capture "most users" without being dominated by extreme outliers. Often used for bulk-data endpoints.
- **p99**: the standard for interactive services. Captures the slow tail that the mean hides while being stable enough to alert on.
- **p99.9**: for latency-sensitive services where even one-in-a-thousand slow responses is damaging — payment flows, authentication, real-time collaboration. Can be noisy at low traffic volumes.

The choice of percentile belongs in the SLI spec. "Response latency" is not a complete SLI. "The fraction of requests with response latency at or below 400ms, measured at p99" is a complete SLI.

One practical note: at low traffic volumes, high-percentile measurements become statistically fragile. If you handle 100 requests per minute, your p99 is computed from a single data point, which can swing wildly from minute to minute. In this case, either aggregate over a longer window before computing percentiles, or use p90 instead. Write down which choice you made and why.

### Vantage point changes truth

Where you measure is as important as what you measure. The same system can show completely different numbers depending on where the measurement is taken.

**Load balancer / reverse proxy.** Measuring at the edge of your infrastructure is common and easy — most load balancers emit access logs with status codes and latency. But this vantage point is blind to anything that happens between the user's browser and your load balancer: DNS resolution time, TCP handshake time, TLS negotiation, network transit across ISPs, CDN behavior, last-mile connectivity. A user on a slow mobile network in a rural area may experience 2 seconds of overhead before your load balancer even sees the request. Your load balancer logs will show 80ms response time and you will consider yourself in good shape. The user will have experienced 2.08 seconds.

**Server-side instrumentation.** Measuring inside your application code — at the handler level, before and after business logic — gives you the most control and the most detail. You can measure the time your code actually consumed, tag measurements with request attributes, and emit correctness and freshness signals that no infrastructure layer could produce. The blind spots: everything outside the application process (network, load balancer, client-side rendering) is invisible.

**Real-user monitoring (RUM).** Measuring from JavaScript running in the user's browser, or from a native SDK in a mobile app, captures the true end-to-end experience: DNS, TCP, TLS, server processing, network transit back, and browser render time all included. This is the most honest picture of what the user experienced. The tradeoffs: it requires shipping instrumentation code to clients; it introduces noise from user device diversity (slow phones, ad blockers, background tabs); it requires sampling at scale; and it depends on the user's browser executing the instrumentation correctly, which does not always happen (page abandonment before load, JS errors, privacy extensions).

No single vantage point is right for every situation. A common pattern is to use server-side or load-balancer measurements as the primary SLI (because it is reliable and consistent) while using RUM as a secondary signal to sanity-check whether server-side latency actually predicts the user experience. If your server-side p99 is 200ms but your RUM p75 is 1,500ms, something is consuming time between your server and the user — and your server-side SLI is flattering you.

The most important rule: pick one vantage point per SLI and document it. Do not blend measurements from multiple vantage points into one ratio — you will not know what you are measuring.

---

## The Workflow (copy this)

Follow these seven steps, in order, every time you write a new SLI.

**Step 1: Name the user journey.**
Write one sentence: "A user does X." Not "the system does X" — always frame it from the user's perspective. "A user submits a checkout form and receives an order confirmation" is a journey. "The order service processes a POST request" is a system description.

**Step 2: Identify the event.**
What is the smallest measurable unit of this journey? For the checkout example: one HTTP POST to `/api/orders`. Write down: what system emits a record of this event? (load balancer access log, application trace, etc.) Can you query a count of this event right now? If not, you do not yet have a measurable event.

**Step 3: Write the good criteria.**
Fill in the blanks: "An event is good if [status code condition] AND [latency condition] AND [optional correctness condition]." Use concrete numbers. Cite the source of each threshold — "300ms based on prior p95 behavior" or "200ms based on user research showing abandonment above 300ms." Every criterion should be individually testable.

**Step 4: Write the valid-set exclusions.**
List every category of request you are excluding from the denominator. For each exclusion, write one sentence justifying it. If you cannot justify an exclusion, include it. Common starting list: health checks, synthetic monitors, client-cancels, internal service accounts, known load-test traffic.

**Step 5: Choose the percentile.**
For latency SLIs only. State which percentile and why. If traffic volume is low, acknowledge that and state the aggregation window.

**Step 6: Choose the vantage point.**
Name exactly where you are measuring. "Application server handler, before response is written to the socket" or "AWS ALB access logs" or "JavaScript Navigation Timing API via our analytics endpoint." One vantage point. One sentence justifying the choice.

**Step 7: Write the one-paragraph spec.**
Combine steps 1-6 into a single written paragraph (template below). Review it with the team. If two engineers read it and compute different numbers from the same logs, it is not precise enough — revise.

---

## Produce the Artifact

Copy this template and fill it in for your user journey. Every bracketed field is mandatory.

```
SLI SPECIFICATION

Journey: [One sentence describing what the user is doing.]

Event: [The atomic unit of interaction. Name the system layer that records it
and the specific endpoint, job type, or operation.]

Good criteria (ALL must be true):
  - Status: [e.g., HTTP response code is 2xx]
  - Latency: [e.g., response received within 400ms, measured at p99]
  - Correctness: [e.g., response body is valid JSON / omit if not applicable]
  - Freshness: [e.g., response data is no more than 60 seconds old / omit if not applicable]

Valid set: All [event] requests EXCEPT:
  - [Exclusion 1] — Reason: [one sentence]
  - [Exclusion 2] — Reason: [one sentence]
  - [Add more as needed]

Percentile: [p99 / p99.9 / p95 — state which and why. State traffic volume
if percentile stability is a concern.]

Vantage point: [Exactly where the measurement is taken. One sentence justifying
why this vantage point was chosen over alternatives.]

How to compute: [A brief description of the query or filter that produces the
numerator and denominator. Does not need to be runnable SQL — just enough that
an engineer can reconstruct it.]

Threshold source: [Where did the latency/correctness threshold come from? User
research? Historical baseline? Team agreement? Be honest.]
```

Here is a filled-in example for a search feature:

```
SLI SPECIFICATION

Journey: A user types a search query and receives a results page.

Event: One HTTP GET request to /api/search, recorded in the application
server access log.

Good criteria (ALL must be true):
  - Status: HTTP response code is 200
  - Latency: Response received within 500ms, measured at p99
  - Correctness: Response body contains a valid JSON array (may be empty)

Valid set: All GET /api/search requests EXCEPT:
  - Requests from user-agent "HealthChecker/1.0" — Reason: load balancer
    health probes, not user traffic.
  - Requests with Authorization header absent — Reason: unauthenticated
    probes; authenticated search is the product contract.
  - Requests where TCP connection was reset before response — Reason:
    client cancelled; user experience is not attributable to the service.

Percentile: p99. Traffic volume is ~8,000 requests/minute during business
hours, providing stable percentile estimates. p99 chosen because 1% of users
experiencing slow search is material given search is the primary discovery path.

Vantage point: Application server (Node.js process), measured from request
receipt to response send. Load balancer vantage point considered but rejected
because it cannot measure correctness or distinguish client-side cancels.
RUM considered but rejected as primary signal due to device diversity noise;
will use as secondary sanity check.

How to compute: Numerator = count of log lines where path=/api/search,
method=GET, status=200, duration_ms <= 500, auth_present=true,
client_cancelled=false, user_agent != "HealthChecker/1.0".
Denominator = same filters except remove the status and duration conditions.

Threshold source: 500ms threshold based on 6-month historical p95 of ~320ms,
with headroom to 500ms; product team confirmed search results beyond 500ms
show measurable abandonment in A/B test data.
```

This is the artifact you produce at the end of this lesson. One spec per journey. If your service has three user journeys (search, checkout, account settings), you write three specs.

---

## Pitfalls

**Pitfall 1: Measuring the mean instead of a percentile.**
The tell: your latency SLI reads "average response time under 200ms." The mean is smooth, rarely alarming, and systematically hides your worst-performing users. A service with a mean of 180ms can have a p99 of 3,000ms.
Fix: Replace every "average" with a percentile. Choose p99 as the default unless you have a reason to go higher or lower. Add the threshold to the SLI spec explicitly.

**Pitfall 2: Forgetting the valid-set exclusions.**
The tell: your SLI drops dramatically every time you deploy, even during off-hours with no user traffic, because Kubernetes readiness probes fire against the new pod during startup and log failures.
Fix: Audit your access logs before writing the SLI. Count how many requests come from non-user sources. List them, exclude them, and document why. Revisit the exclusion list whenever you add a new infrastructure component.

**Pitfall 3: Measuring infrastructure metrics instead of user outcomes.**
The tell: your SLI is "CPU utilization under 70%" or "database connection pool less than 80% full." These are cause metrics, not outcome metrics. CPU can be at 30% while every user request is timing out (because the database is down). A full connection pool might be invisible to users if the queue drains in time.
Fix: Start from the user journey. Ask "what would a user notice going wrong?" and measure that. Infrastructure metrics belong on dashboards and runbooks, not SLIs.

**Pitfall 4: One giant SLI for the whole service.**
The tell: you have a single SLI called "API availability" that aggregates every endpoint in your application. The SLI stays above target because your high-volume cheap endpoints (health checks, static assets, analytics pings) dominate the denominator, drowning out failures in the critical checkout or authentication paths.
Fix: Write per-journey SLIs. The checkout SLI, the login SLI, the search SLI — each measured separately. Aggregate them for executive reporting, but keep them separate for alerting and diagnosis.

**Pitfall 5: Choosing a vantage point that flatters the number.**
The tell: your load balancer SLI shows 99.9% availability and sub-100ms latency. Support tickets show users complaining about frequent timeouts. The gap is explained by network and client-side overhead your vantage point cannot see.
Fix: Cross-reference your server-side SLI with at least one alternative signal — RUM, client-side SDK measurements, or CDN logs — on a regular cadence. If they diverge significantly, investigate. When server-side and user-side measures agree, you can trust the server-side number. When they disagree, the user-side number is usually closer to the truth.

**Pitfall 6: Pulling thresholds from thin air.**
The tell: "We set the latency threshold at 200ms because it felt reasonable" — with no reference to historical data, user research, or business requirements. The threshold is either too tight (you are perpetually out-of-SLO on perfectly acceptable service) or too loose (users are suffering but the SLI says you are fine).
Fix: Set thresholds by looking at at least two inputs: what your service actually achieves on a typical healthy day (the measured baseline), and what users or the business considers acceptable. If you have no user research, industry conventions for interactive web services are a reasonable starting point. Document the source of every threshold.

---

## Terms Used

- **Service Level Indicator (SLI):** A quantitative measure of service behavior, expressed as the ratio of good events to valid events. The instrument that produces the number you compare against your SLO.

- **Good events:** Events that meet all specified criteria for a successful user interaction — the numerator of the SLI ratio.

- **Valid events:** The complete set of events the SLI is accountable for — the denominator. Defined by including all user interactions and explicitly excluding non-user traffic, health checks, and client cancellations.

- **Availability SLI:** An SLI measuring what fraction of requests received a successful response (typically non-5xx status code).

- **Latency SLI:** An SLI measuring what fraction of requests were served within a specified time threshold, expressed at a chosen percentile.

- **Correctness SLI:** An SLI measuring what fraction of responses contained semantically correct data, not just a successful status code.

- **Freshness SLI:** An SLI measuring what fraction of responses contained data within an agreed staleness bound.

- **Throughput SLI:** An SLI measuring whether the service handled the required volume of work within a period.

- **Durability SLI:** An SLI measuring what fraction of data written to a storage system can be successfully retrieved.

- **Percentile (p99, p99.9):** A value below which a given percentage of observations fall. p99 latency is the value below which 99% of request latencies fall; only 1% of requests are slower.

- **Mean vs percentile:** The arithmetic mean averages all values and is pulled toward outliers but does not reveal their magnitude; percentiles show the actual distribution shape and expose the slow tail the mean hides.

- **Long tail:** The portion of a latency distribution at the high end — the slowest requests. Often experienced by a small fraction of users but a disproportionately impactful one.

- **Measurement vantage point:** The layer in the system stack where a measurement is taken. Different vantage points capture different portions of the user experience; no single vantage point captures everything.

- **Real-user monitoring (RUM):** Measurement of service behavior as experienced by actual user devices — browsers or mobile apps — capturing the full end-to-end latency including network transit, DNS, and rendering.

- **Health-check exclusion:** The practice of removing load balancer health probes and synthetic monitors from the valid set because they are not user interactions and their failures do not represent user impact.

- **SLO target:** The threshold value the SLI must stay above to be considered in compliance — set in rung 4, not rung 3.

- **Measured baseline:** The historical distribution of SLI values during normal, healthy operation — the empirical foundation for setting a defensible threshold.

---

## Going Deeper

**Read:** The Google SRE Book (freely available online) chapter on Service Level Objectives describes the good-events-over-valid-events model in detail and provides worked examples from Google's production services.

**Practice:** Pick one user journey in a service you work on. Open the access logs or tracing tool. Write down the first draft of the good criteria and valid-set exclusions by auditing the actual log lines — look for health checks, 4xx patterns, client cancels. See if you can write a query that computes a preliminary SLI value from the last 24 hours of data. Do not worry about whether the threshold is right yet.

**Reflect:** Ask yourself: if someone doubled the traffic to this service tomorrow, would the percentile measurement I chose still be statistically stable? If not, what would you change?

**Bridge to Rung 4:** You now have a precise, computable SLI. It tells you what the measurement is. What it does not tell you is whether the current value is good enough, what level of reliability the business actually needs, or how long a window you should measure over to make the number meaningful. Rung 4 — Choosing a Target and Sizing the Window — takes your SLI spec and answers those questions: how to set a defensible SLO target anchored to measured reality, and how the shape and length of the measurement window changes both what you can catch and what commitments you can make.
