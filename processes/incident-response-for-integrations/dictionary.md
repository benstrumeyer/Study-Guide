# Incident Response for Integrations — When the Silent Failure Surfaces — Dictionary

Every term used in this guide, defined in plain English with Interpret's integration context in mind.

### Acknowledge / Assess / Act
The triage loop run on autopilot at the start of every incident: claim ownership so no one else is running in parallel, size it (is this real? what's the blast radius? is it getting worse?), then take one safe step or escalate to someone who can. Repeating this loop prevents both paralysis and reckless action.

### Action item
A post-incident fix that is specific, has a named owner, is prioritized by recurrence risk, and is tracked in the real backlog. An action item without an owner and a ticket is a wish — it will not happen, and the incident will recur.

### Blast radius
How many participants, datasets, or satellite tools an incident touches — one of the three dimensions used to size severity. A corrupted sync that touches ten records in a test cohort and a corrupted sync that touches the entire GEG panel have the same root cause but vastly different blast radii and therefore severity declarations.

### Blameless postmortem
A review that treats failure as a property of the system — its tools, defaults, process, and design — rather than the person who was on call or who wrote the glue code. Blameless culture is not about avoiding accountability; it is about making it safe to surface problems so they get fixed at the system level instead of hidden until they recur.

### Comms lead
The role that owns all stakeholder and customer-facing updates during an incident, shielding the responders from the "any progress?" flood. Without a comms lead, every researcher, ops manager, and vendor contact interrupting the responders extends time-to-mitigate.

### Contributing factors
The several distinct threads that lined up to cause an incident — a missing heartbeat alert, an AI-generated connector that lacked input validation, a deploy that went unreviewed — recorded separately rather than collapsed into one triumphant "the cause." Listing them individually is what generates the action items that actually prevent recurrence.

### Counterfactual reasoning
"If only she had checked the dashboard" — a fantasy about a timeline that didn't happen. It feels like analysis but teaches nothing real because the dashboard didn't alert, or wasn't checked because no process required it. Counterfactuals belong in hindsight bias, not in postmortems.

### Data-freshness alert
A detector that fires when a dataset's newest row is older than expected — for example, when the incentives table hasn't received a new record in four hours during a normally active window. This is one of the most important detectors for silent failures, where an upstream feed quietly dies while dashboards stay green.

### Declare-high-and-downgrade
The safe severity bias: when in doubt, summon a large response (IC, comms, full team) and scale it down once you have clarity. The cost of convening help you don't need is a wasted hour; the cost of under-declaring and discovering forty-five minutes in that you needed help you never called is measured in participant PII and corrupted panel records.

### Detectability
How quickly a failure announces itself after it begins — the dimension that makes silent integration failures so dangerous. A webhook that starts returning 500s is bad but detectable; a webhook that stops firing entirely leaves dashboards green while data diverges. Detectability is what time-to-detect measures, and improving it is the highest-leverage investment in monitoring.

### Durability ladder
The escalation of fixes ranked by how permanently they eliminate a failure class: manual remediation (least durable) < process change < guardrail or automated check < design that makes the failure class unrepresentable (most durable). Post-incident action items should climb as high on this ladder as is feasible given recurrence risk.

### Glue code
The often AI-generated connectors — REST calls, webhooks, OAuth flows, sync jobs, ETL scripts — wiring Interpret's SaaS estate together (CRM, incentives, survey tools, video rescreening, etc.). Glue code is the most common source of integration incidents because it is generated quickly, tested lightly, and operates without the safety rails of a mature product codebase.

### Heartbeat / dead-man's-switch
A signal a healthy job emits every cycle — a row written, a counter incremented, a ping sent. The alert fires on its absence, not on an error. This is the correct pattern for monitoring sync jobs, because a job that stops running emits no errors; only its silence is detectable.

### Hindsight bias
The illusion that the right answer was obvious all along — "of course the webhook token would expire, someone should have caught that." It wasn't obvious at the time, with the information then available. Postmortems that fall into hindsight bias produce punitive action items ("be more careful") instead of systemic ones ("add token-expiry alerting").

### Human-approval gate
A PanelOps-style guardrail requiring a person to explicitly approve any participant-facing or destructive write before it executes — the decline-before-execute philosophy. This makes it structurally impossible for a runaway sync job or AI-generated connector to silently overwrite panel records or trigger participant-facing actions without a human in the loop.

### Incident Commander (IC)
The single decision-maker who coordinates the response and does not personally fix — holding the live state, assigning work, calling severity changes, and preventing two responders from making conflicting changes simultaneously. During a fast-moving integration incident, the IC is the most important role in the room.

### Integration incident
A time-bounded divergence between what one tool believes and reality or another tool, severe enough to warrant urgent coordinated response. Examples in Interpret's estate: the CRM and incentives platform disagree on participant eligibility counts; a sync job silently overwrote verified profile data with stale records; a video-rescreening webhook stopped firing and screening results are missing.

### Job-success alert
A detector tied to a sync or ETL run that alerts when a successful completion fails to occur within the expected window — not just when a run errors. Most job schedulers emit errors on crash but emit nothing when a job simply never starts.

### Least-privilege credentials
Scoping a connector's database or API access so a runaway or compromised job physically cannot touch records it shouldn't. A sync job that only needs to read survey responses should not hold credentials that can delete participant PII. This is a guardrail-tier fix on the durability ladder.

### Mitigation
Any action that reduces user-visible harm now, whether or not you understand the cause: roll back a deploy, flip a feature flag, pause a sync, rotate a compromised token, fail over to a backup feed. Mitigation is deliberately separated from root-cause analysis because stopping the harm is always more urgent than understanding it.

### PII / COPPA exposure
Leak or corruption of participants' personal data — and, critically for Interpret's GEG panel, minors' data under COPPA — severe enough to floor severity at the highest level regardless of participant count. One record of a minor's data in the wrong place is a Sev-1, not because of its data-quality impact, but because of its legal and reputational impact.

### Point-in-time restore
Recovering corrupted records from a database backup at a chosen earlier timestamp — the core mitigation when a sync job has overwritten production data with stale or wrong values. It is always followed by a reconciliation check to verify the restored state matches the expected state on both sides of the integration.

### Reconciliation check
A detector — or a post-mitigation verification step — that compares counts and totals on two sides of an integration: CRM contacts vs. incentives platform participants vs. payments issued. Drift between those numbers is the fingerprint of data corruption, even when no error was logged.

### Root-cause analysis
The slower, separate work of figuring out why something broke — deliberately deferred until after mitigation has stopped the harm. Running root-cause analysis in parallel with mitigation splits attention and slows both.

### Scribe
The role that records the running timeline as events happen, capturing timestamps, decisions, and observations in real time. The scribe's notes become the factual spine of the postmortem timeline; without them, the timeline is reconstructed from memory and is wrong.

### Severity
A declaration made at incident open — not a label applied afterward — that summons a sized response (IC, comms lead, clocked SLA). Reasoned from blast radius × impact × trend, with PII/COPPA exposure as an automatic floor to Sev-1. Declaring severity early is what triggers the right people; adjusting it later is expected and cheap.

### Silent failure
A break that leaves dashboards green while data or a connection diverges — a webhook that stopped delivering, a sync that ran successfully but wrote wrong values, an OAuth token that expired and caused all API calls to silently no-op. Silent failures have long time-to-detect by definition, and in a panel like GEG, the longer they run, the larger the reconciliation burden.

### Single source of truth (war room)
One dedicated channel or call that holds the live incident state, so it isn't scattered across DMs, email threads, and individual memory. Anyone joining mid-incident reads the war room and is immediately current; anyone with an update posts it there first.

### Single-threaded decision-making
During an incident, one clear decision-maker who can be wrong beats a committee that is slow. Consensus-seeking during active harm is a process failure. The IC holds the decision thread; others advise and execute.

### Staging-table promote
A design-tier fix where a sync writes to a staging table first, a diff is verified, and only a verified diff is promoted to production. This design makes "overwrite production with stale or wrong data" unrepresentable — the failure class cannot occur — placing it at the top of the durability ladder.

### Time-to-detect
The gap from when a divergence begins to when it is detected. A long time-to-detect indicts monitoring — specifically the absence of heartbeat alerts, data-freshness alerts, or reconciliation checks. For silent integration failures, time-to-detect is almost always the dominant gap, often measured in hours or days.

### Time-to-mitigate
The gap from detection to harm-stopped. A long time-to-mitigate usually indicts tooling or process: no rollback button, unclear ownership, missing runbooks, slow approval chains. Reducing it means building the rollback capability before the incident, not during it.

### Time-to-resolve
The full span from incident begin to genuinely healthy — which, for data corruption, includes the slow work of restoring records from backup and reconciling both sides of the integration. Time-to-resolve is always longer than time-to-mitigate when data is involved.

### Timeline
The factual spine of a postmortem, built from evidence (logs, alerts, commit history, message timestamps) not memory. Marks when the incident began, when it was detected, when it was declared, when key actions were taken, when it was mitigated, and when it was resolved. The timeline is what separates a postmortem from a blame session.

### War changed? ("what changed?")
The mitigation default question: most incidents trace to a recent change — a deploy, a config edit, a feature flag flip, a dependency update, an AI-regenerated connector, or a vendor-side bump to an API. Identifying and reverting "what changed" is the fastest path to mitigation when you don't yet know the root cause.
