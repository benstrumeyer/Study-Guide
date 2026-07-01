# Engineering Communication & Collaboration — How Writing, Meetings & Influence Scale a Staff Engineer — Dictionary

Every term used across the ten lessons of this guide, defined in plain English, roughly alphabetical.

---

- **Action item**: A discrete task that emerged from a conversation or meeting, assigned to a named owner with a deadline. Without a name and a date attached, an action item is just a wish.

- **Ask (the request)**: The specific thing you need the reader to do, decide, or provide — stated explicitly, not implied. A message without a clear ask forces the reader to guess, which is how round-trips happen.

- **Asynchronous communication**: Communication where sender and receiver are not present at the same time — email, Slack messages, documents, tickets. The sender composes at one moment; the reader reads and responds later, on their own schedule.

- **Audience**: The people who will read or hear your communication. Knowing your audience determines what context to supply, what vocabulary to use, and what outcome to aim for.

- **BLUF (bottom line up front)**: A military-originated writing discipline: put the conclusion or request in the very first sentence, before any supporting detail. Readers who stop after one sentence still know the point.

- **Blast radius**: The scope of harm if a decision goes wrong — how many teams, systems, or users are affected. Naming blast radius in a design doc or escalation is a concrete way to frame urgency and risk.

- **Blocker**: Anything that prevents forward progress on a task or project. A true blocker halts work entirely; distinguishing it from a slowdown (friction, not a wall) keeps escalations credible.

- **Broadcast**: Publishing information once in a durable, findable place so that anyone can read it on their own time, rather than delivering it individually to each interested party. Broadcasting scales; repeated one-on-one retelling does not.

- **Burden of understanding**: The cognitive work required to make sense of a message. Good writing shifts that burden from reader to writer — you do the work of structuring, anticipating questions, and supplying context so the reader doesn't have to.

- **Cadence**: A recurring rhythm of communication — weekly syncs, monthly all-hands, daily standups. Cadences create predictable moments for shared context; the risk is that they become rote if the content doesn't stay meaningful.

- **Canonical source**: The single authoritative location for a piece of information. When the same information exists in five places and they disagree, there is no canonical source — only confusion.

- **Channel**: The medium through which a message travels — Slack, email, a document, a meeting, a recorded video. Choosing the wrong channel (e.g., burying a decision in a chat thread instead of a doc) degrades how well the message lands.

- **Context (assumed vs supplied)**: Assumed context is background the writer expects the reader already has; supplied context is background the writer explicitly provides. Misjudging the gap — assuming too much or re-explaining what everyone knows — is one of the most common communication failures.

- **Coordination**: The work of keeping multiple people or teams aligned on who is doing what, by when, and toward what shared goal. Coordination overhead grows with team size; good artifacts (shared roadmaps, decision logs) let coordination happen asynchronously.

- **Curse of knowledge**: The cognitive bias where knowing something makes it hard to imagine not knowing it. Experts over-assume shared context and under-explain — what feels obvious to the writer is opaque to the reader.

- **Decision log**: A running record of the significant decisions made on a project or in a team, including who decided, when, and the reasoning. A decision log answers "why did we do it this way?" months or years later.

- **Decision record**: A single entry in a decision log — one captured decision, often structured as context → options considered → decision made → rationale. Sometimes called an Architecture Decision Record (ADR) in engineering contexts.

- **Defended tradeoff**: An option presented alongside its explicit costs and benefits, not just its benefits. A defended tradeoff is honest: it says "this choice gains X and costs Y, and here is why X outweighs Y in our context."

- **Defensiveness**: The reflexive urge to protect yourself when receiving feedback — explaining, rebutting, or minimizing before you've fully heard the critique. Defensiveness closes the feedback loop and prevents learning.

- **Dependency (explicit vs implicit)**: A dependency is something your work relies on from another team or system. An explicit dependency is named and tracked; an implicit dependency is real but unacknowledged, and surfaces as a surprise failure.

- **Design doc**: A written artifact that frames a technical problem, lays out options as defended tradeoffs, names non-goals, and records the decision reached. Its purpose is alignment — giving people who weren't in the room enough context to understand and trust the direction.

- **Disagree and commit**: The practice of voicing genuine disagreement during deliberation, then fully supporting the decision once it's made. It distinguishes healthy dissent from passive resistance, and requires that the dissent was actually heard.

- **Disagree up**: Raising disagreement with a manager, director, or executive in a way that is constructive and credible — framing the concern as a decision to reconsider rather than a complaint about authority.

- **Disposition**: The stance or posture you bring to a conversation or piece of writing — open, defensive, skeptical, collaborative. Disposition is often legible to the reader even when the writer doesn't intend to reveal it.

- **Durable vs ephemeral**: Durable communication persists in a searchable, linkable location and retains value over time (docs, wikis, decision records). Ephemeral communication disappears or becomes unfindable quickly (chat messages, verbal hallway conversations). Important information in ephemeral channels must be promoted to durable ones.

- **Escalation**: Bringing a risk, blocker, or unresolved decision to a higher level of authority — not as a complaint, but as a framed request for a decision or resource the current team cannot provide. Escalations should arrive with context, options, and a recommended path.

- **Facilitation**: The active management of a meeting or discussion to keep it productive — drawing out quieter voices, parking tangents, enforcing the timebox, and steering toward the stated outcome. A facilitator's job is process, not content.

- **Feedback (giving)**: Specific, observable, and actionable input on someone's work or behavior, delivered with the intent to help them improve. Good feedback names what was observed, what effect it had, and what a different approach might look like — without global judgments about the person.

- **Feedback (receiving)**: The practice of listening to critique without defending, asking clarifying questions to fully understand the point, and extracting the useful signal even from feedback that is clumsily delivered. Receiving feedback well is a skill separate from giving it.

- **Findability**: How easily a piece of information can be located by someone who knows it exists but doesn't know exactly where it lives. Findability depends on naming, location, linking, and search. Information that cannot be found might as well not exist.

- **Force multiplier**: Something that amplifies the output of people or effort beyond a linear ratio. A well-maintained runbook that lets any on-call engineer resolve an incident is a force multiplier; a staff engineer who individually answers the same question every week is not.

- **Framing**: How a problem, decision, or risk is presented — the context, the emphasis, the options offered, and the recommendation. Framing shapes what people pay attention to and what solutions seem available. A poorly framed escalation reads as a complaint; a well-framed one reads as a decision request.

- **Lead with the point**: Placing the most important information — the conclusion, request, or recommendation — at the beginning of a message, not at the end. Readers scan; if the point is buried, it may never be found.

- **Leverage (additive vs multiplicative)**: Additive leverage means your contribution adds to team output (you do a task that would otherwise take someone else an hour). Multiplicative leverage means your contribution multiplies others' output — a document that unblocks ten people, a norm that changes how the team works. Staff-level communication aims for multiplicative leverage.

- **Living document**: A document maintained over time to stay accurate as circumstances change — as opposed to a snapshot document written once and abandoned. Living documents require an owner; without one they become stale.

- **Non-goal**: An explicit statement of what a design, project, or decision is not trying to accomplish. Non-goals prevent scope creep and miscalibrated expectations; they signal "we considered this and chose not to address it here."

- **Norm (vs rule)**: A norm is an unstated but widely shared expectation about behavior — how people act when no one is watching or enforcing. Rules are written and imposed; norms are modeled and adopted. Changing a communication norm requires public modeling, not just a policy doc.

- **Observation vs judgment**: An observation is factual and specific — what someone said or did. A judgment is an interpretation or evaluation — what it means about them. Good feedback leads with observations; judgment masquerades as observation when feedback goes wrong ("you're not collaborative" is a judgment; "you didn't share the spec before the review" is an observation).

- **Operating system (communication)**: By analogy to an OS, the underlying set of norms, channels, cadences, and artifacts that govern how information moves through an organization. A staff engineer who shapes the communication OS changes how the whole team works, not just their own output.

- **Opportunity cost**: What you give up by choosing one option over another. Every meeting attended is time not spent writing; every document maintained is time not spent building. Naming opportunity cost in a design doc makes tradeoffs honest.

- **Owner / ownership**: The single person accountable for the state of a document, decision, project, or process. Shared ownership without a named single owner tends to mean no one owns it.

- **Parking lot**: A designated holding area — usually a list in a doc or on a whiteboard — for topics that arise during a meeting but are out of scope for the current discussion. Items parked are explicitly saved for later, not discarded.

- **Path of least resistance**: The default behavior people fall into when norms aren't explicit — the easiest channel, the quickest format, the habitual way of communicating. Shaping the communication OS means making the good behavior the path of least resistance.

- **Pre-read**: A document (or section of a doc) distributed to meeting attendees before the meeting begins, giving them time to absorb context so meeting time can focus on discussion and decisions rather than information transfer.

- **Psychological safety**: The shared belief within a team that it is safe to speak up — to raise concerns, admit mistakes, ask questions, or challenge decisions — without fear of humiliation or retaliation. It is a prerequisite for honest escalation and useful feedback.

- **Public vs private**: Whether communication is visible to a broad audience or restricted to a small one. Defaulting to public (in a shared channel or open doc) increases findability and collective awareness; defaulting to private (DMs, closed docs) creates information silos.

- **Pull (asking for feedback)**: Actively soliciting feedback rather than waiting for it to be offered. Pulling feedback lets you direct the question, signal openness, and often gets more candid responses than passive receipt.

- **RFC (request for comments)**: A document format that proposes a change or approach and explicitly invites structured feedback before a decision is made. RFCs shift alignment work from meetings to async review cycles.

- **Round-trip**: An additional back-and-forth exchange caused by an incomplete or ambiguous initial message. Every round-trip adds latency; the goal of clear writing is to reduce the number of round-trips to zero.

- **Rubber stamp**: Approval given without genuine review — nodding through a decision without engaging with it. A rubber stamp meeting or review process creates the illusion of alignment without the substance; it tends to surface problems too late.

- **Runbook**: A step-by-step operational guide for handling a known type of event — an incident, a deployment, an on-call procedure. A good runbook is specific enough that a competent engineer who has never seen the system before can follow it successfully.

- **Scope / non-goal**: Scope defines what a project, doc, or effort explicitly covers. A non-goal is the complement — what is explicitly out of scope. Together they bound ambiguity and set reader expectations.

- **Shared context**: The body of background knowledge that a group of people holds in common — the history of a decision, the current state of a system, the goals of a project. Building shared context is a precondition for productive collaboration; gaps in it are the root cause of most miscommunication.

- **Signpost**: A short orienting phrase or sentence that tells the reader what is coming next — "The next section covers the three options we evaluated" — or what section they are in. Signposts reduce cognitive load in long documents.

- **Status update**: A report on the current state of a project or effort — what's done, what's in progress, what's blocked, and what's next. A good status update is brief, factual, and surfaces risks without requiring the reader to ask follow-up questions.

- **Stakeholder**: Anyone who has an interest in, is affected by, or has input into a decision or project. Identifying stakeholders early prevents surprise objections late; missing a key stakeholder is one of the most common causes of rework.

- **Stale documentation**: A document whose content no longer accurately reflects reality — because the system changed, the decision was revisited, or the process evolved — but whose inaccuracy is not immediately obvious to the reader. Stale docs erode trust in all docs.

- **Synchronous communication**: Communication where sender and receiver are present at the same time — a meeting, a phone call, a live chat exchange. Synchronous is high-bandwidth for complex, emotional, or rapidly iterating conversations; it is expensive because it requires everyone's attention at once.

- **Timebox**: A fixed, agreed-upon limit on how long a discussion or agenda item will run. Timeboxing prevents open-ended conversations from consuming a meeting and forces prioritization of what matters most.

- **Translation (up/down/sideways)**: Adapting a message for a specific audience's frame of reference. Translating up means expressing technical details as business impact and risk; translating down means expressing strategy as concrete work; translating sideways means bridging different team vocabularies. Staff engineers spend significant time translating.

- **Verdict vs options**: A verdict is a recommendation — "we should do X" — while presenting options is "we could do A, B, or C." Effective design docs and escalations present options but include a verdict; forcing decision-makers to derive their own recommendation from raw options is a failure of communication.

- **Working in the open**: Sharing work-in-progress — drafts, proposals, early designs — in a visible, commentable format rather than waiting until something is "done." Working in the open builds shared context, surfaces problems early, and models transparency.

- **Writing as thinking**: The practice of using the act of writing to clarify your own understanding — not just to transmit a conclusion, but to discover it. If you cannot explain something clearly in writing, you probably don't understand it as well as you think.
