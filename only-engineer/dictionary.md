# The Only Engineer — Operating as a Company's Sole Technical Voice — Dictionary

> Every term this ladder uses, defined in plain English so you can read any lesson without stopping to guess.

---

**ADR (Architecture Decision Record)**
A short written document that captures a technical decision — what you chose, what you rejected, and why — so future-you (or a new hire) can reconstruct the reasoning without interrogating anyone. The canonical artifact for leaving a paper trail when you're the only one who could explain the choice.

**Alerting fatigue**
What happens when your monitoring fires so many non-urgent alerts that people start ignoring them. When you are the only on-call engineer, alerting fatigue is catastrophic — you miss the signal that actually matters.

**Blast radius**
How much breaks if a given change, outage, or mistake goes wrong. A schema migration that touches one internal tool has a small blast radius; a deploy that touches the authentication path for all users has a large one. Reducing blast radius before you act is a core discipline when there is no safety net.

**Boring technology**
A deliberate choice to use mature, well-documented, widely-understood tools rather than novel ones. "Boring" is not an insult — it means the failure modes are known, the Stack Overflow answers exist, and you can reason about it at 2 a.m. without reading release notes. Coined in spirit by Dan McKinley's "Choose Boring Technology" essay.

**Build-vs-buy**
The decision framework for whether to build a capability in-house or pay for an existing product/service. As the only engineer, the hidden cost of "build" is always your own time and future maintenance; the hidden cost of "buy" is vendor lock-in, integration overhead, and a dependency you can't debug.

**Bus factor (also: truck factor)**
The number of people who would have to be hit by a bus (or quit, get sick, go on vacation) before a project or system becomes unmaintained. As the only engineer, your bus factor is 1 by definition. The entire guide is about raising the effective bus factor through documentation, runbooks, and process.

**Change freeze**
A period — typically around major business events, holidays, or audits — during which no non-emergency changes are deployed to production. Useful for a solo engineer to protect against self-inflicted outages at the worst possible time.

**Cognitive load**
The total mental effort required to hold a system or situation in your head. As the only engineer, you carry the cognitive load of the entire technical stack. Decisions that reduce cognitive load (fewer systems, cleaner interfaces, automation) compound over time.

**Dependency debt**
The accumulation of third-party libraries, services, or APIs your system relies on, each of which can break, be abandoned, change pricing, or introduce vulnerabilities. Distinct from technical debt in that it is partly outside your control.

**Disagree-and-commit**
A working norm where you voice your technical objection clearly, the decision is made (possibly overruling you), and you then execute the agreed direction without passive resistance or "I told you so" energy. Essential when you must influence non-technical leadership — you can't win every call, and how you lose matters.

**Escalation path**
A documented chain of who gets notified, and in what order, when something goes wrong. Without one, every incident becomes an improvised phone tree. As the only engineer, defining this path is your job, not someone else's.

**Feature flag**
A configuration switch — stored in code, config, or a dedicated service — that lets you turn a feature on or off without a code deploy. Lets you merge code and decouple it from release, which is especially valuable when you have no review process to catch mistakes before they go live.

**Hero-martyr antipattern**
The pattern where a solo engineer saves the day repeatedly through heroic effort, overtime, and personal sacrifice — and is rewarded with more heroism being expected. The martyr arc ends in burnout, resentment, or departure. The guide teaches you to recognize the early signs and refuse the role structurally, not just emotionally.

**Incident post-mortem (also: blameless post-mortem)**
A structured written review conducted after an outage or significant failure, focused on what happened, why, and what systemic changes prevent recurrence. "Blameless" means the goal is process improvement, not assigning fault. As the only engineer, you write these for yourself and present them to leadership as evidence of mature practice.

**Indispensability trap**
The situation where you have made yourself so central and undocumented that leadership believes the company cannot function without you — and uses that belief to avoid hiring, delegation, or investment. It feels like job security; it is actually a cage. The guide distinguishes healthy expertise from this trap.

**Infrastructure-as-code (IaC)**
The practice of defining servers, networks, databases, and cloud resources in version-controlled configuration files (Terraform, Pulumi, CloudFormation, etc.) rather than clicking through a console. Without IaC, your infrastructure exists only in your memory and the cloud provider's state — a bus factor of 1 with no runbook.

**Interrupt tax**
The productivity cost of being pulled out of deep work by a question, Slack message, or urgent request. Context switching is expensive for any engineer; for the only engineer, constant interrupts can make it impossible to do the sustained work the company actually needs.

**Least privilege**
The security principle that every person, service, and process should have access to exactly what it needs and nothing more. Operationally, this means API keys scoped to one service, IAM roles that can't touch unrelated resources, and admin access that is not everyone's default.

**Leverage**
Getting a disproportionately large outcome from a small input of time or effort. A well-written runbook that handles three incidents per month without your involvement is high leverage. Writing the same fix by hand each time is zero leverage.

**Maker-time**
Blocks of uninterrupted time (typically half-days or more) during which you do the actual work of building and thinking. Coined by Paul Graham in "Maker's Schedule, Manager's Schedule." Protecting maker-time is a specific skill when you are embedded in a non-technical org full of meetings.

**Managing up**
The practice of proactively communicating status, risk, and constraints to your manager and leadership so they can make informed decisions — rather than waiting to be asked or assuming they understand the technical situation. As the only engineer, managing up is part of your job description whether or not it appears there.

**On-call rotation**
A schedule defining who is responsible for responding to production incidents outside business hours. When you are the only engineer, you are permanently on call unless you negotiate explicit coverage boundaries. Naming this explicitly to leadership is a necessary act of self-protection.

**Opportunity cost**
What you give up by choosing to do one thing instead of another. Every hour spent on toil is an hour not spent on automation, documentation, or product work. As the only engineer, opportunity cost is always visible even when it isn't explicitly calculated.

**RACI**
A responsibility matrix: who is Responsible (does the work), Accountable (owns the outcome), Consulted (provides input), and Informed (receives updates). For the only engineer, building RACI clarity with non-technical stakeholders prevents the creeping assumption that "engineering" means "everything."

**Reversibility**
The property of a decision or change that allows you to undo it cheaply if it turns out to be wrong. Reversible decisions (feature flags, small deploys, staged rollouts) should be made quickly; irreversible decisions (schema changes, vendor contracts, data deletions) deserve much more deliberation. Jeff Bezos's "Type 1 vs Type 2 decisions" is the canonical framing.

**Risk register**
A living document that lists known technical risks, their likelihood, their potential impact, and what mitigation exists. Writing one for your organization is a way to make invisible risk visible to leadership without dramatizing it.

**Runbook**
A step-by-step document that describes how to perform a specific operational task — restart a service, rotate credentials, restore a backup — written at a level of detail that someone unfamiliar with the system could follow at 2 a.m. The primary tool for reducing bus factor in operational work.

**Scope creep**
The gradual expansion of a project's requirements beyond what was originally agreed, usually without corresponding adjustments to timeline, budget, or staffing. Especially dangerous for a solo engineer who has no team to absorb the extra work.

**Single point of failure (SPOF)**
Any component — system, process, or person — whose failure brings down the whole. You, as the only engineer, are a SPOF for the organization. Treating yourself as such (through documentation, runbooks, and explicit limits) is not melodrama; it's accurate risk modeling.

**Stakeholder map**
A simple document or diagram identifying who has influence over, or interest in, your technical work — their role, what they care about, and how often you should communicate with them. Especially useful when you are the only technical voice and must navigate a complex org without a manager to run interference.

**Technical debt**
The accumulated cost of shortcuts, deferred refactors, missing tests, and aging dependencies. Like financial debt, small amounts are manageable and sometimes strategic; large amounts accrue interest in the form of slower delivery and higher defect rates.

**Technical strategy**
A written articulation of where the technical systems need to go over the next 12–24 months, which tradeoffs you are accepting, and why — aligned to the company's actual goals. Without one, you make dozens of micro-decisions that point in inconsistent directions without realizing it.

**Toil**
Operational work that is manual, repetitive, tactical, and produces no lasting improvement — running the same deploy script, resetting the same password, answering the same question. Google SRE coined the term. Tracking and reducing toil is how you reclaim time for leverage work.

**Tribal knowledge**
Information that exists only in someone's head — typically yours — and has never been written down. The enemy of bus-factor resilience. Tribal knowledge is not a sign of expertise; it is a liability that makes you indispensable for the wrong reasons.

**Upgrade treadmill**
The ongoing obligation to keep dependencies, frameworks, and infrastructure current. Ignoring it accumulates security risk and compatibility debt; staying ahead of it consumes engineering time. For the only engineer, the treadmill never stops, so the question is always how to make it cheap rather than whether to run it.

**Vendor lock-in**
The state where switching away from a third-party service or tool would be prohibitively expensive in time, money, or migration effort. A manageable risk if you enter it knowingly; a trap if it sneaks up on you through incremental dependency.

**Work-in-progress (WIP) limit**
An explicit cap on how many things you are actively working on at once. Borrowed from Kanban. For a solo engineer fielding requests from many directions, a WIP limit is a way to say "no" to new work structurally rather than personally.
