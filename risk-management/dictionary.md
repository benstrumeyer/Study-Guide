# Risk Management for Engineers — Seeing the Iceberg Before You Hit It — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically for quick lookup.

---

**Abstraction interface**: A layer of code you write that sits between your application and a specific vendor or library, so your internals call your interface rather than the vendor's API directly. When you need to swap the vendor, you rewrite the adapter behind the interface instead of hunting down every call site in your codebase.

**Accept**: A deliberate, documented decision to acknowledge a risk and do nothing active about it because the cost of mitigation exceeds the expected cost of the risk materializing. Conscious acceptance is a legitimate risk response; ignoring a risk without a conscious choice is not.

**Act-now tier**: The band of risks on your register whose leading indicators have crossed the pre-decided threshold, triggering an immediate, pre-planned response. Risks in this tier are no longer just monitored — they demand action today.

**Avoid**: A risk response in which you eliminate the source of uncertainty entirely, usually by descoping a feature, choosing a different technology, or not entering a situation at all. Avoidance trades ambition for certainty, so it is only worth it when the risk is large and the thing being avoided is not essential.

**Bus factor**: The number of people on your team who would need to leave or become unavailable before a critical system or process becomes unworkable. A bus factor of one means a single absence cripples the effort; raising the bus factor through documentation, pairing, or rotation is the mitigation.

**Calibration**: The degree to which your likelihood and impact estimates match reality over time. A well-calibrated team finds that roughly the fraction of risks they labeled "30% likely" actually fire about 30% of the time; poor calibration usually shows up as systematic over-confidence or over-caution.

**Cause-and-effect statement**: A one-sentence risk description that names the uncertain condition and its consequence, typically framed as "If [uncertain event], then [impact on the project]." Writing risks in this form prevents vague entries and forces clarity about both the trigger and what it damages.

**Coarse bands**: A small set of discrete labels — commonly Low / Medium / High, or a 1-to-3 scale — used to score likelihood and impact rather than trying to assign false-precision percentages. Coarse bands are honest about the uncertainty in your estimates and are fast to apply consistently across a team.

**Concentration risk**: The danger that too much of something critical — a capability, a dependency, a vendor, a team member's knowledge — is held in one place, so a single failure point takes down more than it should. Spreading the load (redundancy, cross-training, multiple suppliers) reduces concentration risk.

**Contingency plan**: A pre-written response that activates when a risk crosses its threshold and becomes reality. Having the plan in advance compresses reaction time and prevents panic-driven decisions; the plan should name the owner, the first actions, and the communication steps.

**Criticality**: How essential a dependency or component is to the core function of your system or project. A highly critical dependency is one whose failure halts everything; a low-criticality dependency's failure is an inconvenience. Criticality is one of the two axes (along with substitutability) used to prioritize vendor risk.

**Crying wolf**: The pattern of raising every minor uncertainty as a serious risk, which trains stakeholders to ignore risk communications over time. Calibrating the size and urgency of your communications to the actual severity of the risk preserves your credibility for when a serious warning matters.

**Definition of done**: A crisp, agreed-upon statement of what a spike or task must produce before it is considered complete. For spikes, the definition of done is typically "an answer to a specific question" rather than a feature, so the time box closes with something concrete in hand.

**Deliberate risk-taking**: Accepting a known risk with eyes open because the expected upside justifies it, rather than stumbling into the risk unknowingly. Deliberate risk-taking is healthy engineering and business behavior; the key word is "deliberate" — the risk is named, sized, and owned before the bet is placed.

**Dependency**: Any external thing your project relies on that you do not fully control — a third-party library, a vendor API, another team's service, a hardware supplier, or a data feed. Dependencies introduce risk because their behavior, availability, and roadmap are outside your authority.

**Dependency graph**: A map showing which parts of your system depend on which external components and on each other. Drawing the graph surfaces hidden concentration risks — for example, two apparently separate services that both flow through a single third-party API.

**Dependency risk**: The risk that something your project relies on but does not control — a library, vendor, upstream team, or data feed — fails, changes, disappears, or degrades in a way that breaks your work.

**Documentation**: Written records of how a system works, why decisions were made, and what a person needs to know to operate or extend it. In the context of bus factor and knowledge risk, documentation is a mechanism for moving knowledge out of one person's head and into a durable, shareable artifact.

**Exit plan**: A pre-thought strategy for migrating away from a vendor or dependency if it becomes necessary — covering data export, replacement candidates, migration effort, and timeline. Having an exit plan does not mean you will use it; it means you have priced in the possibility and are not trapped by inertia.

**External risk**: Uncertainty that originates entirely outside your organization — regulatory changes, market shifts, macroeconomic events, natural disasters, or geopolitical developments. External risks are usually uncontrollable but can sometimes be transferred (insurance) or partially mitigated by building flexibility.

**Failover**: An automatic or manual switch that routes traffic or workload to a backup component when the primary fails. Failover is the operational mechanism that makes redundancy useful; redundancy without failover just means you have a spare gathering dust.

**Future expected value**: The probability-weighted outcome of a decision taken over time, accounting for the chance that circumstances change. In risk management, future expected value is the mental model behind "accept" decisions — you are betting that the probability-weighted cost of the risk is less than the certain cost of mitigation.

**Gold-plating**: Adding features, polish, or capability beyond what was asked for, often driven by engineering enthusiasm. Gold-plating inflates scope and schedule, introduces unasked-for complexity, and is itself a risk source because it creates more surface area for failure and delay.

**Heat map**: A visual representation of a risk matrix where color intensity (typically from green through yellow to red) encodes the combined severity of likelihood and impact. Heat maps make the relative priority of a risk list visible at a glance and are useful in stakeholder presentations.

**Impact**: The magnitude of harm to the project, system, or organization if a risk materializes. Impact is usually assessed along dimensions such as schedule delay, cost overrun, quality degradation, or customer harm. Combined with likelihood, impact determines a risk's priority.

**Incident**: A problem that is actively happening — a production outage, a failed deployment, a data breach in progress. An incident is the past-tense realization of a risk; managing it requires incident response skills, not risk management skills (though good risk management reduces incident frequency).

**Known-unknown**: A gap in your knowledge that you are aware of — you know you don't know the answer. Known-unknowns can be attacked directly with spikes or research. The goal of rung-seven spiking work is to convert known-unknowns into knowns before they become surprises.

**Knowledge sharing**: Any deliberate practice that moves information held by one person into the heads or documentation of others — pair programming, tech talks, wiki writing, code review. Knowledge sharing is the primary mitigation for high bus-factor risks.

**Lagging indicator**: A signal you observe after the risk has already fired or the damage is already done — a missed deadline, a failed build in production, a customer complaint. Lagging indicators confirm what happened; they are too late to trigger preventive action.

**Last-reviewed date**: The date a specific risk entry in the register was last examined and either updated or consciously reaffirmed. A stale last-reviewed date is a warning sign that the register is not being maintained; regular review cadences exist to keep this date fresh.

**Leading indicator**: An observable, measurable signal that changes before a risk materializes, giving you early warning that the risk is "waking up." A slipping sub-task, a rising error rate, a vendor's support response time increasing — these are leading indicators if you have pre-decided to watch them.

**Likelihood**: The probability or frequency with which a risk is expected to occur. In most engineering risk work, likelihood is estimated in coarse bands rather than precise percentages, because the false precision of "27% likely" is misleading given the underlying uncertainty.

**Lock-in**: The degree to which switching away from a vendor, platform, or technology is expensive, slow, or practically infeasible. Lock-in is not inherently bad — you should price it honestly and decide whether the value you receive justifies the switching cost — but undisclosed or unexamined lock-in is a dependency risk.

**Managed service**: A third-party product where the vendor operates the infrastructure and you consume it through an API or control plane, rather than running the software yourself. Managed services reduce operational burden but introduce vendor risk: the service's availability, pricing, and roadmap are outside your control.

**Mitigate**: A risk response in which you take action to reduce the likelihood of a risk, its impact, or both — without eliminating the risk entirely. Mitigation is the most common response; it accepts that residual risk remains while making it smaller and more manageable.

**Options with tradeoffs**: A communication frame in which you present stakeholders not with a demand or a single recommendation but with two or three concrete paths, each with its costs, benefits, and risks stated. This respects that risk decisions often have no objectively correct answer and keeps decision-making authority with the right people.

**Pairing**: The practice of two engineers working together on the same task, whether in real time or through close code review. Pairing is a knowledge-sharing mechanism that raises bus factor and often catches errors earlier, at the cost of short-term throughput.

**Pause and re-plan**: A deliberate decision to stop forward progress on an effort, reassess the landscape, and produce a revised plan before continuing. Pausing is distinct from stopping; it acknowledges that the current trajectory is wrong without committing to cancellation.

**People/knowledge risk**: The risk that the project is impaired because the humans carrying critical knowledge, skills, or relationships become unavailable — through departure, illness, burnout, or competing priorities. People risk is among the most underestimated categories because it feels impolite to plan around.

**Pre-decided response**: An action plan written in advance for what you will do when a specific leading indicator crosses its threshold. Having the response pre-decided means you react quickly and deliberately rather than improvising under pressure when a risk wakes up.

**Priority**: The rank of a risk relative to others on the register, derived from the combination of likelihood and impact. Priority determines where to focus mitigation energy and how frequently to review a risk's status.

**Problem**: A situation that is already wrong and requires attention now. Unlike a risk, a problem is not uncertain — it has already happened or is actively happening. The distinction matters because problems require different tools (debugging, incident response) than risks (planning, mitigation).

**Provider health**: An assessment of a vendor's or dependency maintainer's financial stability, organizational continuity, and commitment to the product. A technically excellent library maintained by a single burned-out engineer is a higher dependency risk than a slightly less elegant library backed by a stable organization.

**Redundancy**: The presence of backup components, paths, or capacity that can absorb load or take over when the primary fails. Redundancy converts a single point of failure into a tolerable degradation; it costs money and complexity upfront in exchange for resilience.

**Re-rating a risk**: The act of updating a risk's likelihood or impact score during a periodic review because circumstances have changed. Re-rating keeps the register honest as the project evolves; failing to re-rate leaves the register as a historical document rather than a live management tool.

**retiring a risk**: Removing a risk from the active register because it is no longer applicable — either it has been fully mitigated, it has already materialized, or the condition that made it possible no longer exists. Retiring risks is as important as adding them; an overcrowded register dilutes attention.

**Risk**: An uncertain future event that, if it occurs, would have a consequence for your project or system. A risk has not happened yet and might never happen; it is defined by two numbers — its likelihood and its impact — not by a single feeling of dread or certainty.

**Risk appetite**: The level and type of risk an organization or team is willing to accept in pursuit of its objectives. Teams with high risk appetite take bigger bets; teams with low risk appetite prefer certainty over potential upside. Knowing your team's appetite helps calibrate which risks to accept versus mitigate.

**Risk category**: A named class of risk used to organize a systematic discovery sweep. Common engineering categories include technical, dependency, schedule, scope, people/knowledge, and external. Categorizing risks ensures you do not skip an entire class of threats because you were focused elsewhere.

**Risk communication**: The practice of surfacing risk information to the right people at the right level of detail and urgency. Good risk communication is proportionate — not crying wolf on small risks, not burying large ones — and presents options with tradeoffs rather than demands.

**Risk discovery**: The structured process of searching for risks before they find you, typically by sweeping across risk categories, reviewing assumptions, and asking "what could go wrong?" Risk discovery is most valuable at the start of a project and at major phase transitions.

**Risk matrix**: A two-axis grid — likelihood on one axis, impact on the other — used to place and compare risks visually. The matrix makes relative severity obvious and helps teams agree on priority without having to argue about each risk in isolation.

**Risk owner**: The named person responsible for monitoring a specific risk, executing its response plan, and updating its status in the register. A risk without an owner is effectively unmanaged; someone needs to wake up in the morning thinking about it.

**Risk ranking**: The ordering of risks by priority, typically derived from their position on the risk matrix. Ranking focuses attention on the risks that most deserve mitigation effort and guides how frequently each risk should be reviewed.

**Risk register**: A living document — usually a table or tracker — that records all known risks, their likelihood and impact, their response strategy, their owner, their leading indicators, and their last-reviewed date. The register's value comes from being maintained and consulted regularly, not from being created once.

**Risk response**: The chosen strategy for dealing with a specific risk, selected from avoid, mitigate, transfer, and accept. Every risk on the register should have an explicit response; "we'll deal with it if it happens" is not a response.

**Risk review cadence**: The recurring schedule at which the team opens the risk register, re-rates existing risks, retires resolved ones, and adds new ones. Cadence is what turns a register from a one-time artifact into a living management tool; the right frequency depends on project pace and risk volatility.

**Risk sizing**: The process of estimating the likelihood and impact of a risk and placing it in context relative to other risks. Sizing uses coarse bands rather than false-precision numbers and is always a team exercise to surface diverse perspectives.

**Risk surface**: The total set of things that could go wrong across a system or project. The goal of systematic risk discovery is to map as much of the risk surface as possible before work begins, so surprises emerge from genuinely novel conditions rather than foreseeable categories.

**Rotation**: The practice of moving engineers between different parts of a system or different responsibilities over time, so that no single person is the permanent sole expert. Rotation is a bus-factor mitigation that trades short-term efficiency for long-term resilience.

**Schedule risk**: The risk that the project will take longer than planned — due to underestimation, discovery of complexity, dependencies blocking progress, or scope growth. Schedule risk is one of the most common and most underestimated categories in software engineering.

**Scope creep**: The gradual, often informal expansion of a project's requirements beyond what was originally agreed, usually without corresponding adjustments to schedule or budget. Scope creep is a risk in itself and also a driver of schedule and quality risk.

**Scope risk**: The risk that the boundaries of the project are unclear, contested, or expanding, leading to rework, missed expectations, or runaway cost. Scope risk is distinct from scope creep — it includes underspecified requirements and disagreement about what "done" means.

**Service level agreement (SLA)**: A formal or contractual commitment from a vendor or service provider about the level of service they will deliver — typically expressed as uptime percentages, response times, or support windows. SLAs matter for dependency risk assessment because they define what you can and cannot count on from an external party.

**Single point of failure (SPOF)**: Any component, person, or dependency whose failure alone is sufficient to bring down a system or halt a project. SPOFs are the highest-priority concentration risks; they are identified by tracing what happens when each node in a dependency graph is removed.

**SLA**: See *Service level agreement*.

**SPOF**: See *Single point of failure*.

**Spike**: A short, time-boxed investigation whose goal is to answer a specific question or reduce a known-unknown, not to deliver a feature. The output of a spike is knowledge — a written answer, a feasibility verdict, a prototype result — that allows the team to make a more informed decision about how to proceed.

**Stakeholder**: Any person or group with an interest in or influence over the outcome of a project — sponsors, customers, dependent teams, regulators. In risk management, stakeholders are both a source of risk requirements (what counts as a bad outcome) and an audience for risk communication.

**Stopping criteria**: Pre-agreed conditions under which an effort will be paused or cancelled rather than continuing. Establishing stopping criteria in advance makes it easier to act on them when the moment arrives, because the decision has already been made in principle and does not require a fresh emotional battle against sunk cost.

**Substitutability**: The ease with which a dependency can be replaced by an equivalent alternative. A highly substitutable dependency (many interchangeable options, standard interfaces) carries low vendor risk even if the current provider fails; a low-substitutability dependency (proprietary format, no equivalents) warrants an exit plan.

**Sunk-cost trap**: The cognitive bias toward continuing an investment because of the resources already spent rather than because of its future expected value. In risk management, the sunk-cost trap is what makes it hard to pause or kill an effort even when the signals clearly say to stop; recognizing it by name is the first step to resisting it.

**Technical risk**: The risk that the technology chosen — algorithms, architecture, performance characteristics, integration approaches — will not work as expected or will require significantly more effort than planned. Technical risk is often the most visible category for engineers and can crowd out attention on other categories.

**Threshold**: A pre-defined value of a leading indicator at which you shift from watching a risk to acting on its contingency plan. Thresholds are set in advance, when you are calm, so that the decision to act is automatic rather than requiring a judgment call under pressure.

**Time box**: A fixed, non-negotiable period of time allocated to a task — particularly a spike — after which the work stops and whatever was learned is reported. Time boxes prevent open-ended exploration from consuming unbounded calendar time.

**Transfer**: A risk response in which you shift the financial or operational consequences of a risk to another party — typically through insurance, contracts, or service-level agreements. Transfer does not eliminate the underlying uncertainty; it changes who bears the cost if the risk fires.

**Trend**: The direction in which a risk's likelihood or impact is moving over time — rising, falling, or stable. Tracking trend in the register is more informative than a single snapshot score; a risk that was Low six weeks ago and is now trending High deserves more attention than a stable Medium risk.

**Unknown-unknown**: A risk or failure mode you are not aware you don't know about — a blind spot that has not yet surfaced as a question. Unknown-unknowns are the hardest to manage because you cannot directly attack what you cannot name; spikes, broad discovery sweeps, diverse review panels, and post-mortems are the tools that most reliably convert them into known-unknowns.

**Vendor risk**: The risk that an external provider of a product, service, or component you depend on will fail to deliver as expected — through outage, price change, API breakage, product discontinuation, or organizational failure. Vendor risk is assessed along criticality, substitutability, provider health, lock-in, and SLA dimensions.

**Watch-it tier**: The band of risks on your register that have been assigned leading indicators and thresholds and are being actively monitored, but have not yet crossed into requiring immediate action. Risks in the watch-it tier receive attention at each review cadence to check whether their indicators are trending toward the threshold.

**Worst case**: The outcome if a risk materializes at its highest plausible impact and nothing goes right. Thinking through the worst case is a useful exercise to check whether the "accept" response is actually tolerable — teams often find that the worst case is worse than their intuition suggested.
