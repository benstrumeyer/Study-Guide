# SLOs, Error Budgets & Alerting — What To Do When the Numbers Move — Dictionary

Every term used across the ten lessons of this guide, defined in plain English, roughly alphabetical.

---

- **Actionable alert**: An alert that, when it fires, tells the on-call engineer exactly what decision to make right now. If the only rational response is "wait and see," the alert is not actionable and should be demoted to a ticket or silenced.

- **Alert audit**: A periodic review of every alert in a system to ask whether each one is still urgent, actionable, and distinct. Audits prune duplicate, flapping, or permanently-ignored alerts before they erode on-call trust.

- **Alert fatigue**: The state where an engineer receives so many low-signal pages that they begin ignoring or silencing alerts rather than investigating them. Alert fatigue is the single biggest enemy of a responsive on-call culture.

- **Allowed failure**: The complement of the SLO target — the fraction of events that can be bad before the objective is violated. If the SLO is 99.9%, allowed failure is 0.1% of valid events over the window.

- **Availability SLI**: An SLI that measures the proportion of requests (or time intervals) during which the service returned a successful response, typically defined as HTTP 2xx or equivalent non-error status.

- **Blameless postmortem**: A structured written review of an incident that focuses on what happened and why the system allowed it, not on which person made a mistake. Blameless culture is a prerequisite for honest incident data.

- **Budget consumption**: The fraction of the error budget that has been spent so far within the current window. Consumption is calculated as actual bad events divided by allowed bad events; 100% consumption means the SLO is at the edge of violation.

- **Budget remaining**: The inverse of consumption — the fraction of allowed failure not yet spent. A high budget remaining signals permission to take risk; a low budget remaining signals it is time to slow down or stabilize.

- **Budget tier (healthy / low / exhausted)**: The three bands in a typical error-budget policy. Healthy: normal operations and feature work proceed. Low: teams slow risky changes and conduct a review. Exhausted: a feature freeze or mandatory reliability sprint is triggered.

- **Burn rate**: The speed at which the error budget is being consumed relative to the rate that would exactly exhaust it by end of window. A burn rate of 1 means you are on track to spend exactly 100% by the window's end; a burn rate of 10 means you will exhaust it ten times faster than that.

- **Burn-rate multiplier**: The numeric factor applied to the background consumption rate to define "fast" versus "slow" burn. Choosing the right multiplier is a tradeoff: a high multiplier catches only acute outages; a low multiplier catches slow bleeds but may fire on noise.

- **Calendar window**: An SLO measurement window aligned to a fixed calendar period — typically a calendar month. Calendar windows are easy to report to the business but reset abruptly, which can mask chronic issues that span the boundary.

- **Cause-based alert**: An alert that fires when a known internal indicator changes — CPU spikes, a queue depth rises, a dependency times out. Cause-based alerts are useful for diagnosis but should not be the primary page trigger, because a cause may not yet be affecting users.

- **Correctness SLI**: An SLI that measures whether responses are semantically right, not merely syntactically successful. A search service that always returns HTTP 200 but returns garbage results has poor correctness; correctness SLIs are often harder to instrument than availability SLIs.

- **Dashboard that answers questions**: A dashboard designed around the specific questions an engineer asks during an incident — "Are users affected?", "Which region?", "Is it getting worse?" — rather than a collection of all available metrics. Questions-first design cuts time-to-diagnosis.

- **Detection time**: The elapsed time between the start of a reliability degradation and the moment an alert fires. Reducing detection time is one of the two levers (alongside time-to-mitigate) that shrinks the user impact of an incident.

- **Dev-versus-ops conflict**: The organizational tension between developers who want to ship features quickly and operations teams who want to protect stability. An error-budget policy resolves this conflict by making reliability a shared, quantified constraint rather than a political negotiation.

- **Durability SLI**: An SLI that measures the probability that data written to a storage system can still be read back correctly after a given time period. Durability is typically expressed over very long windows and is relevant for databases, object stores, and backup systems.

- **Error budget**: The total quantity of allowed failure derived from the SLO target over the measurement window. If a service handles one million requests per month and the SLO is 99.9%, the error budget is one thousand bad requests — no more.

- **Error-budget policy**: A written, pre-approved document that specifies what actions are mandatory at each budget tier. A policy converts the budget from a number to a governance instrument with real consequences for feature velocity.

- **Escalation path**: The sequence of contacts that are notified if the primary on-call engineer does not acknowledge or resolve an incident within a defined time. A clear escalation path prevents incidents from stalling when the first responder is unavailable.

- **Escape hatch**: A clause in an error-budget policy that allows a team to proceed with a risky action even when the budget is low or exhausted, provided specific conditions are met — for example, a time-sensitive security patch. Without a formal escape hatch, teams bypass policies informally, which is worse.

- **False-alarm rate**: The proportion of pages that fire without a real user-facing problem. A high false-alarm rate is the primary driver of alert fatigue; burn-rate alerting is specifically designed to reduce it compared to fixed-threshold alerting.

- **Failover**: The act of shifting traffic or workload from a failing component to a healthy replica or backup, typically automated. Failover is a mitigation strategy; it addresses the symptom (users are affected) without necessarily fixing the underlying cause.

- **Fast-burn alert**: An alert that fires when the burn rate is very high over a short window — typically minutes to a couple of hours. Fast-burn alerts catch acute outages quickly but produce more false positives during brief transient spikes.

- **Feature freeze**: A period during which no new features or risky changes are deployed to a service, usually triggered by an exhausted error budget or a critical incident in progress. A feature freeze is the most visible and consequential consequence in a typical error-budget policy.

- **Fixed-threshold alert**: An alert that fires when a metric crosses an absolute value — for example, error rate above 5%. Fixed thresholds do not adapt to traffic variation and tend to produce both false positives at high traffic and missed detections at low traffic.

- **Follow-the-sun**: An on-call model in which responsibility rotates between teams in different geographic time zones so that engineers are only on-call during their local waking hours. Follow-the-sun reduces burnout but requires thorough handoff documentation.

- **Freshness SLI**: An SLI that measures how recently data in a read path was updated. Stale data that is technically accessible can be just as harmful to users as data that is unavailable; freshness SLIs capture this class of failure.

- **Good events**: The subset of valid events during a measurement window that met the success criteria — requests that returned successfully, within the latency threshold, with correct data. The ratio of good events to valid events is the SLI value.

- **Health-check exclusion**: A rule that removes synthetic or internal health-probe traffic from SLI calculations. Including health checks in the valid-events denominator can artificially inflate the SLI, hiding real user-facing degradation.

- **Latency SLI**: An SLI that measures the distribution of response times for a service, typically expressed as a percentile — for example, the fraction of requests completed under 300 ms at the 99th percentile. A latency SLI tracks slowness as a distinct reliability dimension separate from errors.

- **Long tail**: The portion of a latency distribution far from the median — users in the 99th or 99.9th percentile who experience significantly worse response times than average. Optimizing only for mean latency leaves long-tail users systematically underserved.

- **Mean vs percentile**: Mean (average) latency is heavily influenced by the majority of fast requests and can obscure slow outliers. Percentile-based latency (p99, p99.9) directly expresses the experience of the slowest N% of users and is a more honest reliability signal.

- **Measured baseline**: The actual historical SLI value observed before an SLO target is set. Setting an SLO far above the measured baseline is aspirational but immediately burns the error budget; starting near the baseline and improving incrementally is more sustainable.

- **Measurement vantage point**: The location and method from which SLI data is collected — client-side real-user monitoring, a load balancer, an application server, or an external synthetic probe. Different vantage points see different failure modes; the vantage point should be as close to the user's experience as feasible.

- **Measurement window**: The time period over which SLI data is aggregated to produce an SLO compliance verdict. Common choices are 28 days (four weeks), 30 days (calendar month), or a rolling 30-day window.

- **Mitigation**: Any action taken to reduce or stop user impact during an incident, without necessarily identifying the root cause. Mitigation is the first priority during an active incident; root-cause analysis comes after users are no longer affected.

- **Multi-window multi-burn-rate alerting**: An alerting strategy that evaluates burn rate over at least two time windows simultaneously — typically a short window (one hour) and a longer window (six hours) — and requires both to exceed thresholds before paging. This structure catches spikes without over-alerting on transient noise, and catches slow leaks that a short window alone would miss.

- **Number of nines**: Informal shorthand for the number of 9 digits in an availability target. "Four nines" means 99.99% availability. Each additional nine roughly divides the allowed downtime by ten and substantially increases the engineering cost to achieve it.

- **On-call rotation**: The schedule that determines which engineer is the primary responder to pages at any given time. A healthy rotation distributes burden fairly, ensures adequate rest between shifts, and does not rely on a single person indefinitely.

- **Page**: A high-urgency alert delivered immediately — by phone call, SMS, or push notification — that requires a human to respond within minutes. Pages are reserved for situations where user impact is happening right now and human judgment is needed.

- **Per-shift page cap**: A target or hard limit on the number of pages an on-call engineer should receive during a single shift. Exceeding the cap is a signal that alert configuration needs remediation, not that engineers need to work harder.

- **Percentile (p99, p99.9)**: A statistical measure expressing the value below which a given percentage of observations fall. p99 latency is the latency value below which 99% of requests fall; 1% of requests are slower than this value. The higher the percentile, the more it characterizes the worst-case user experience.

- **Policy owner**: The person or role accountable for ensuring the error-budget policy is followed, updated, and enforced. Without a named owner, policies drift and are selectively ignored.

- **Real-user monitoring (RUM)**: Collecting performance and error data from actual user clients — browsers, mobile apps — rather than from the server side. RUM captures the full end-to-end experience including network variability and client-side failures that server metrics miss.

- **Reliability**: The probability that a system will perform its intended function correctly over a defined period under stated conditions. In SRE practice, reliability is a continuous ratio — not a binary up/down state — and is always scoped to a specific user population and interaction type.

- **Reliability as a product feature**: The framing that treats reliability — expressed as an SLO — as a product decision with a cost and a benefit, comparable to any other feature. This framing gives product managers and engineers a common language for making explicit tradeoffs between stability and velocity.

- **Reliability program**: The organizational system that selects which services get SLOs, defines how they are measured and enforced, and connects SLO health to engineering decisions. A mature reliability program covers scoping, measurement, budgeting, on-call, and postmortem practice as an integrated whole.

- **Rollback**: Reverting a recent deployment to the previously known-good version. Rollback is typically the fastest mitigation for a reliability regression caused by a code change, and should be the default first response before root-cause investigation.

- **Rolling window**: An SLO measurement window that continuously advances — for example, always the last 28 days from right now. Rolling windows provide a stable, always-current view of compliance but can feel less intuitive to report to stakeholders than calendar months.

- **Runbook**: A written document associated with a specific alert or failure mode that tells the on-call engineer step by step what to check, what decisions to make, and how to escalate. A good runbook reduces mean-time-to-mitigate by removing the need to reason from first principles under stress.

- **Service Level Agreement (SLA)**: A contract between a service provider and a customer that defines what happens — credits, penalties, remediation — if the service falls below a specified reliability level. The SLA target is typically set below the SLO target, providing a buffer so that internal SLO violations do not automatically trigger contractual consequences.

- **Service Level Indicator (SLI)**: A carefully defined quantitative measure of a specific dimension of service behavior, expressed as a ratio of good events to valid events. The SLI is the raw measurement; the SLO is the target applied to it.

- **Service Level Objective (SLO)**: The internal reliability target for an SLI over a measurement window — for example, "99.9% of requests must complete successfully over a rolling 28-day window." The SLO is an engineering commitment, not a customer contract.

- **Service scoping (SLO eligibility)**: The process of deciding which services deserve formal SLOs and which do not. Not every internal service warrants the overhead of SLO measurement; scoping prioritizes user-facing services and critical internal dependencies.

- **Slow-burn alert**: An alert that fires when the burn rate is moderate but sustained over a longer window — typically several hours to a day. Slow-burn alerts catch silent degradations that would exhaust the budget before end of window even though no single moment looks alarming.

- **SLO target**: The numeric threshold set for an SLI that defines success — for example, 99.9% or 300 ms at p99. The target is a deliberate choice, not a technical maximum, and should be informed by the measured baseline and user expectations.

- **Symptom-based alert**: An alert that fires when a user-facing metric degrades — error rate rises, latency worsens, throughput drops. Symptom-based alerts are the correct trigger for pages because they directly reflect user impact, regardless of which internal component caused it.

- **Throughput SLI**: An SLI that measures the rate at which a service successfully processes requests or data volume. A throughput SLI matters when users expect sustained capacity — a streaming pipeline or a batch processing system — not just individual request success.

- **Ticket vs page**: The routing decision for an alert: a ticket queues work for the next business day or sprint, while a page demands immediate human response. Most alert-audit work involves reclassifying inappropriately-paged conditions as tickets.

- **Top-down dashboard**: A dashboard organized from the highest-level user-facing health indicator down through layers — region, service, component — so the engineer starts with "are users affected?" and drills only as deep as necessary. The opposite is a bottom-up dashboard that shows infrastructure metrics without a clear link to user experience.

- **Uptime**: Colloquial measure of the fraction of time a service was reachable, typically expressed as a percentage. Uptime is a coarse proxy for reliability; it does not capture partial degradation, latency problems, or correctness failures, and should be replaced by SLI-based measurement wherever precision matters.

- **User-facing vs internal dependency**: The distinction between services that end users interact with directly (user-facing) and services that exist only to support other services (internal dependencies). SLO targets for internal dependencies are often derived from the SLO of the user-facing service that depends on them.

- **Valid events**: The full set of requests or interactions counted in the denominator of an SLI calculation — all events that should have succeeded, including both good and bad ones. Defining what counts as valid (and what is excluded, such as health checks or intentional test traffic) is one of the most important and often underspecified parts of writing an SLI.

- **Velocity vs reliability tradeoff**: The fundamental tension between deploying new features quickly (which introduces risk) and maintaining a stable service (which requires slowing change). The error budget makes this tradeoff explicit and quantitative: remaining budget is permission to move fast; an exhausted budget is a signal to stop and stabilize.
