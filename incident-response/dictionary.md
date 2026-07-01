# Incident Response & Blameless Postmortems — From Page to Postmortem Without Losing Composure — Dictionary

Every term used across all ten lessons, defined in plain English and listed roughly alphabetically.

---

- **Acknowledge**: Telling the alerting system and your teammates that a human has taken the page. This silences auto-escalation timers and prevents two people from assuming someone else is handling it.

- **Act**: Taking the next obvious, safe step to reduce harm — or explicitly escalating when no safe step is available. Escalating is itself a correct action, not a failure.

- **Action item**: A specific change produced by a postmortem to reduce recurrence. Without a named owner, a priority, and a due date it is merely a wish; every action item needs all three to survive contact with a busy backlog.

- **Assess**: Determining whether an alert is real, how wide the user-visible impact is, and whether the situation is worsening — before acting on it. The output of assessing is a clear enough picture to act or escalate intelligently.

- **Blast radius**: How many users, services, or regions an incident affects. A narrow blast radius with severe impact can still be a high-severity incident; blast radius is one input to severity, not the whole answer.

- **Blameless**: The postmortem stance that treats failure as a property of the system rather than the fault of a person. It asks what conditions allowed a reasonable action to cause harm, so the system can be improved rather than a person shamed.

- **Closing the loop**: Verifying, weeks or months after a postmortem, that action items were completed and that recurrence metrics actually trended better. Without it, postmortems produce a graveyard of intentions.

- **Communications lead**: The role that handles all stakeholder, customer, and status-update messaging during an incident so that responders are not pulled away to answer questions. Separating this role from the technical response is what makes consistent update cadence achievable.

- **Contributing factor**: One of several conditions that combined to allow an incident to occur. Recording them as distinct threads, rather than collapsing everything into a single root cause, gives a more accurate picture of how to prevent recurrence.

- **Counterfactual reasoning**: Speculating about a timeline that did not happen ("if only she had noticed the dashboard spike"). It feels analytical but teaches nothing about the actual incident and makes postmortems unfair to the people involved.

- **Declaration**: The act of formally calling an incident at a specific severity. A declaration pulls in an incident commander, opens a war room, notifies stakeholders, and starts the clock — making it a structured trigger, not just an internal feeling that something is wrong.

- **Declare high and downgrade**: The safe bias of opening an incident at a higher severity and scaling back as the picture clarifies. Releasing unneeded help costs nothing; discovering too late that you needed it costs dearly.

- **Detection**: The moment something or someone first notices that an incident is happening. The gap between when an incident began and when it was detected is time-to-detect, and a long gap indicts monitoring coverage.

- **Durability ladder**: The ranking of fix strength, from one-off manual remediation at the bottom, through process change, through automated guardrail, up to a design change that makes the failure class structurally impossible. A fix's placement on the ladder should scale with how often the failure class recurs.

- **Escalate**: Handing the incident, or a slice of it, to someone with more authority, more context, or on-call ownership of the affected system. Escalating promptly when you are stuck is a correct and professional action.

- **External communication**: The plain, honest, impact-focused updates sent to customers, users, and stakeholders outside the response team. External messages hide internal jargon and technical uncertainty; they focus on what users experience and when the next update will come.

- **Failure class**: The general category of incident, as opposed to a single occurrence. Fixing the class — the underlying condition — is where real leverage lives; fixing only the instance leaves the door open for the next one.

- **Feature flag**: A runtime toggle that enables or disables a feature without a full deploy. During an incident, flipping a flag off is often the fastest mitigation for a newly shipped change.

- **Failover**: Redirecting traffic to a healthy region, replica, or instance as a mitigation when the primary is unhealthy. Failover reduces harm quickly without requiring the broken component to be repaired first.

- **Flaky alert**: An alert that fires on noise rather than real user impact. Treating every flaky alert as a real incident trains responders to ignore alerts, so assessing reality at the start of triage guards against it.

- **Full versus lightweight postmortem**: The program decision about which incidents warrant a rigorous multi-section postmortem and which get a brief review. Applying the full format to every incident dilutes the practice into ceremony and exhausts the people who run it.

- **Graceful degradation**: Reducing a subset of functionality to keep the core experience working rather than producing a full outage. It is a mitigation strategy that trades breadth for stability when complete recovery is not yet possible.

- **Guardrail**: An automated check or constraint that prevents a bad action without relying on human vigilance. A guardrail is stronger than a documented process because it acts even when the human is tired, distracted, or new.

- **Hindsight bias**: The illusion that the correct action was obvious all along, applied after the fact to people who were acting with incomplete information in real time. It is the primary thing that makes postmortems unfair and causes people to hide problems rather than surface them.

- **Impact**: How badly users are harmed by an incident — total outage versus mild slowness, for example. Impact is one of the two dimensions (with urgency) that determines whether something rises to the level of an incident and how severely it should be graded.

- **Incident**: A time-bounded event in which a system's behavior has diverged from what users need, severe enough to warrant a coordinated, urgent response rather than a normal support ticket. It is defined by impact and urgency, not by how stressed an engineer feels.

- **Incident Commander (IC)**: The person who coordinates and decides during an active incident. The IC holds the live state, assigns work, breaks ties, and keeps focus on reducing impact — and explicitly does not perform hands-on fixes, so their attention stays on the whole board.

- **Incident lifecycle**: The phases an incident passes through from beginning to end: detection, response, mitigation, resolution, and the learning phase. Understanding the lifecycle prevents collapsing all the phases together, which is what makes postmortems teach something useful.

- **Incident program**: The coherent assembly of all the disciplines — detection, triage, severity classification, mitigation culture, incident command, communications, blameless postmortems, and tracked action items — into one learning system with measurable outputs. The program is what turns individual incidents into organizational improvement.

- **Internal communication**: The tight, technical coordination among responders during an incident, kept separate from external messaging. Internal comms can be messy and fast-moving; external comms must be clear and calm.

- **Learning phase**: The post-incident work of studying what happened so the incident class recurs less. Its goal is improvement, not stopping the current harm — that is resolution's job.

- **Mitigation**: Any action that reduces or stops user-visible harm now, whether or not the underlying cause is understood. Rollback, failover, disabling a feature flag, draining a node, scaling up, and shedding load are all mitigations.

- **Mitigate first, diagnose later**: The discipline of stopping user-visible harm before pursuing a satisfying root-cause explanation. Following this discipline shortens most incidents, because users stop suffering while diagnosis continues in the background.

- **On-call**: The responder or rotation responsible for receiving pages and beginning incident response for a service or system. Being on-call means accepting that you may be interrupted at any hour to start the triage loop.

- **Operations lead**: The responder who actually performs hands-on changes — running commands, executing rollbacks, adjusting configs — under the Incident Commander's coordination. Also called the tech lead; keeping this role distinct from the IC is what makes separation of coordination from execution concrete.

- **Page**: An urgent automated or human notification that summons a responder to a potential incident. A page is a hypothesis that something bad is happening; acknowledging it starts the triage loop.

- **Postmortem**: The document and structured review that analyze an incident after resolution to extract durable learning. A postmortem is not a blame session; it is an engineering artifact that asks what to change in the system.

- **Psychological safety**: The condition, visibly protected by leadership behavior, in which people can surface problems, admit mistakes, and tell inconvenient truths without fear of punishment. Without it, "blameless" is a word on a wiki page rather than a lived practice.

- **Re-grading**: Openly changing an incident's severity mid-response as new information arrives. Re-grading is a sign of attentiveness and accurate calibration, not an error.

- **Resolution**: The point at which the system is genuinely healthy again — metrics normal, user impact gone, confidence high. Resolution is distinct from mitigation, which stops the harm but may leave the system in a degraded or patched state.

- **Response**: The phase where a human engages with the incident and begins triage. Response starts at acknowledgment and ends when the situation is stable enough to hand off to diagnosis and mitigation work.

- **Rollback**: Reverting a service, binary, or configuration to a previous known-good version as a mitigation. Rollback is often the fastest way to stop harm caused by a recent change, even before the exact cause is known.

- **Root-cause analysis**: The slower, careful work of determining why an incident happened, tracing the chain of conditions back to their origins. It is deliberately deferred until after the harm is mitigated during a live incident, because diagnosis while users are suffering lengthens the outage.

- **Scribe**: The role that maintains the running factual timeline of timestamps, decisions, and actions during an incident. A good scribe produces the raw material from which the postmortem timeline is reconstructed; a missing scribe forces the postmortem to rely on memory.

- **Separation of coordination from execution**: The principle that the person tracking the whole incident and making decisions cannot also be the person deep in a debugger executing changes. Mixing the two roles splits attention and degrades both.

- **Severity**: A tiered classification of an incident by blast radius, impact, and trend that summons a proportionate response. Severity is a declaration that pulls in resources, not a label applied afterward once the outcome is known.

- **Severity inflation**: Chronic over-declaring that trains the organization to shrug at high-severity declarations. When every issue is a P1, nothing is, and real emergencies get a tired response.

- **Single-threaded decision-making**: Having exactly one clear decision-maker during an active incident. A decider who can be wrong but who decides fast beats a slow committee under the clock, because speed of mitigation is usually more important than perfection of choice.

- **Status update**: A short, regular message stating what is impacted, since when, what the response team is doing, and when the next update will arrive. A status update without a stated next-update time creates anxiety rather than relieving it.

- **Timeline**: A precise, chronological, evidence-based reconstruction of an incident using logs, chat history, and monitoring data — not memory. It marks when the incident began, was detected, was declared, when key actions occurred, when it was mitigated, and when it was resolved.

- **Time-to-detect**: The interval from when an incident began to when someone or something first noticed it. A long time-to-detect usually indicts monitoring coverage, alerting thresholds, or both.

- **Time-to-mitigate**: The interval from detection to the point where user-visible harm was stopped. A long time-to-mitigate usually indicts tooling access, runbook clarity, or the discipline of mitigating before diagnosing.

- **Time-to-resolve**: The full interval from when an incident began to when the system was genuinely healthy again. It is the total customer-impact window and the number executives most often ask about.

- **Trend**: Whether an incident is stable, recovering, or actively worsening. A small incident that is growing fast can outrank a larger incident that has plateaued, because trend changes the urgency calculus.

- **Triage loop**: The first-responder cycle of acknowledge, assess, act that a responder runs before attempting anything clever. The loop runs quickly and repeatedly until the situation is stable or handed off.

- **Update cadence**: The predictable rhythm of status updates, each one promising a next update time, that prevents the anxiety-driven flood of "any progress?" interruptions. Cadence is what turns a war room from a source of chaos into a source of confidence.

- **Urgency**: Whether a problem demands that people drop other work and respond now. Combined with impact, urgency is what separates a true incident from a routine bug that can sit in a queue.

- **War room**: A dedicated channel, call, or physical space that serves as the single source of truth for an active incident. A war room has one clear entry point so everyone is working from the same information.

- **What changed?**: The default diagnostic prompt when an incident begins, because most incidents trace to a recent change — a deploy, a config push, a flag flip, a schema migration. Asking it first points directly toward the most likely mitigation target.
