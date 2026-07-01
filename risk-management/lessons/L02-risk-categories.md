# Where Risk Hides: The Categories

> **The risk that kills you is the one nobody on the team was looking at**: systematic discovery across all six risk categories is the skill that separates teams who get blindsided from teams who don't.

**Tier:** Beginner  ·  **Lesson handle:** A category sweep on a real project — at least one concrete, specifically-phrased risk per category (technical, dependency, schedule, scope, people/knowledge, external), plus one sentence naming the category the team under-watches and why that blind spot is dangerous.

---

## Intuition

Imagine you've lost your car keys. It's dark outside, and there's one streetlight on your block. Where do you look first? Under the streetlight. Of course you do — that's where you can see.

After five minutes of not finding them, here's the trap most people fall into: they look *harder* under the streetlight. They get down on hands and knees. They use their phone flashlight. They check the drain grate at the curb. They are completely, utterly confident that if the keys were there, they'd have spotted them by now. What they do not do — or do only as a last resort, after real frustration — is walk over to the dark part of the driveway and look there.

The keys are almost always in the dark.

This is exactly what happens when a software team thinks about risk. The "streetlight" is whatever the team is most expert in and most anxious about. For engineering teams, it is almost always the technical dimension: will this architecture hold up, can we hit the performance targets, is this algorithm correct? Those are real questions. But the team can see them clearly. They have language for them. They argue about them in design reviews. The streetlight is bright.

The vendor contract that has an auto-renew clause locking you into a pricing tier you can't afford once you scale — that's in the dark. The product manager who is the only person who understands what the enterprise customer actually needs and who has been quietly interviewing at other companies — that's in the dark. The regulatory guidance from the relevant authority that is expected in Q3 and could redefine what your product is allowed to do — that's in the dark.

None of those are technical risks. None of them would show up on a design review whiteboard. But any one of them can kill a project faster than a bad algorithm can.

The purpose of this lesson is to hand you a map of the entire parking lot — not just the lit part — and teach you to walk it methodically, category by category, before you start ranking or responding to anything you find.

---

## What's actually happening

### Discovery is a distinct skill — and teams skip it

Most engineers who think about risk at all jump immediately to ranking and responding. They do this because ranking feels productive ("we're doing something about it") and responding feels even more productive ("we're building a mitigation"). Both of those activities are good and necessary. But they are useless if your input list is incomplete.

The process looks like this in sequence:

1. **Find** the risks (discovery — this lesson)
2. **Size** the risks (ranking — Rung 3)
3. **Respond** to the risks (response strategy — Rung 4)
4. **Track** the risks (register — Rung 5)

When you skip step one and jump to step two, you are ranking a list you compiled by intuition alone. Intuition is fast and it is biased. It finds the risks that feel scary and ignores the risks in categories you haven't thought about this week. The most dangerous risks in any project are precisely the ones that don't feel scary to the people running it, because if they felt scary, someone would already be watching them.

Risk discovery is a formal act of imagination constrained by a checklist. The checklist is the antidote to intuition-bias.

### The six categories

There is nothing magical about this particular taxonomy. Different organizations use slightly different names or slightly different carve-outs. What matters is that the categories together cover all the main ways a project can fail, and that no single category dominates the others so much that it swamps the exercise. These six hold up well across software projects of most sizes.

#### Technical risk

Technical risk is the question: *will this thing actually work the way we think it will?*

This is the category your engineering team is best at seeing and most likely to over-index on. Technical risks include:

- The chosen approach cannot be made to perform at the required scale.
- A critical library has a known bug in the version you need, and the fix isn't upstream yet.
- The integration between System A and System B requires a data transformation that turns out to be lossy in ways nobody anticipated.
- The third-party ML model produces outputs that are statistically valid on average but systematically wrong for the subpopulation that represents your paying customers.
- The new database technology the team is excited about turns out to require operational expertise nobody on the team has.

Technical risk is legitimate. It is real, it is important, and it is worth the attention it gets. The problem is that when a team is largely composed of engineers who love technical problems, technical risk becomes the *only* category that gets serious attention. The other five categories don't show up in architecture review decks. That's the gap this lesson closes.

A well-phrased technical risk is not "the system might not scale." It is: "If the message queue backs up under a Black Friday–level event, the downstream order processor has no backpressure mechanism and could run out of memory within minutes." The first is a vague worry. The second is a specific event you can plan for.

#### Dependency risk

Dependency risk is the question: *what if something outside our direct control fails to deliver what we're counting on?*

Dependencies come in several forms:

- **External vendor or SaaS**: a payment processor, a mapping API, a cloud service. You are betting that they stay up, stay affordable, don't change their API in a breaking way, and don't disappear.
- **Open-source library**: a package you depend on but don't control. The maintainer could abandon it, introduce a breaking change, or a security vulnerability could be discovered that has no patch yet.
- **Another team inside your organization**: a platform team's API that your feature requires, a data pipeline maintained by the analytics team, a shared service that another squad owns.
- **A specific person at a partner organization**: the one engineer at the vendor who actually understands the integration and who will answer your Slack messages. If they leave, does the relationship survive?

Dependency risk is treacherous because it lives outside the team's mental model. When you're building, you're thinking about what *you* are building. The vendor is a solved problem — you've already integrated it, the API call works, done. The risk you're not watching is: what happens when it stops working, changes, or disappears?

A well-phrased dependency risk: "The geolocation vendor we use for all address validation is a small startup. If they raise prices or shut down, we have no fallback and every address validation flow breaks simultaneously."

#### Schedule risk

Schedule risk is the question: *what if this takes longer than we planned?*

This is the category that teams think they understand but routinely underestimate, for two reasons. First, engineers are notoriously optimistic about how long tasks take, and estimates compound — if every subtask is 20% slower than planned, a three-month project becomes a four-month project before a single unexpected thing happens. Second, schedule risk is often not driven by the work itself but by external factors: a dependency that isn't ready when promised, a key engineer who goes on leave, a review process that takes two weeks instead of two days.

Schedule risk examples:

- The compliance review board meets monthly. If the submission misses the next window, the launch date slips by a month.
- A key dependency (the authentication service upgrade) is owned by another team and has repeatedly slipped. Our feature cannot ship without it.
- The performance testing environment is shared with two other teams. During crunch periods, access is unpredictable and we have no fallback testing strategy.
- We have no buffer in the schedule between completing integration and the committed customer demo date.

Note that schedule risks are not the same as the underlying technical or dependency risks that *cause* delays. "The API integration might be harder than we think" is a technical risk. "If the integration takes two extra weeks, we miss the launch window" is the schedule risk downstream of it. Both are worth naming separately.

#### Scope risk

Scope risk is the question: *do we agree on what we're building, and will that agreement hold?*

Scope risk has two flavors:

**Undefined scope** is when the boundaries of the work are not actually settled, even if everyone acts like they are. Different stakeholders have different mental models of what the feature does. Nobody has noticed the disagreement yet because nobody has tried to write it down precisely.

**Scope creep** is when the boundaries were settled but are gradually expanding. Requests arrive for adjacent features. "While you're in there, can you also..." is the sound of scope creep. Each individual request seems small. The aggregate is a different project than the one you planned.

Scope risk is especially common when:
- The feature is being built for an external customer who is involved in the process.
- The "product requirements" document is a Confluence page with tracked changes and eighteen comment threads.
- The team lead and the product manager have never actually sat down and agreed on which use cases are in scope for this version.
- The feature has a fuzzy boundary with an existing feature, and nobody has decided which team owns the overlap.

A well-phrased scope risk: "The admin dashboard requirements cover the core CRUD flows but do not specify behavior for bulk operations. The customer has mentioned bulk operations twice in calls. If we define that as in scope after development starts, it will add at least two weeks to the estimate."

#### People and knowledge risk

People and knowledge risk is the question: *what if a critical person is unavailable, or critical knowledge exists only in one head?*

This is the category most teams are most embarrassed to talk about, which is why it so often goes undiscovered until it's too late. It feels personal. But it is not a statement about anyone's value or loyalty — it is a factual observation about concentration.

People and knowledge risks include:

- **The bus factor problem**: only one engineer understands how the legacy batch processing system works. If they leave, get sick, or get hit by a bus (the scenario the term is named for), the knowledge leaves with them.
- **Key departure**: a founding engineer who owns three critical subsystems has been unusually quiet about future plans. If they leave, it is not just their work that leaves — it is the reasoning behind thousands of decisions.
- **Onboarding lag**: the project depends on a new hire ramping up fast enough to contribute meaningfully. If onboarding takes longer than expected, the schedule assumption falls apart.
- **Burnout and availability**: the one person who can debug the production data pipeline is also carrying two other critical projects. They are a single point of failure for three different teams simultaneously.
- **Knowledge silos**: the entire understanding of the customer's edge cases lives with the account manager. Engineering has never spoken directly to the customer.

This category is important to name explicitly because "what if someone leaves" is a question that makes teams deeply uncomfortable. Making it a formal risk category depersonalizes it. You are not predicting disloyalty. You are documenting concentration.

#### External risk

External risk is the question: *what could change in the environment around us that we have no control over?*

External risks include:

- **Regulatory change**: a new law or updated guidance from a relevant authority redefines what your product is allowed to do, or adds compliance requirements you haven't built for.
- **Market shift**: a major competitor releases a feature that changes customer expectations. What was a differentiator last month is now table stakes.
- **Security and adversarial threats**: a new class of attack is disclosed that affects a component you rely on. A zero-day in a library you use drops on a Friday afternoon.
- **Upstream ecosystem changes**: the framework you're building on releases a major version with breaking changes, or announces deprecation of an API you're built on top of.
- **Infrastructure events**: a cloud provider has a region outage. A CDN is compromised. A DNS provider fails.
- **Economic conditions**: a budget cycle causes a customer to reduce their contract, which changes which features are worth investing in.

External risks are the easiest to dismiss because you can't do anything about the underlying cause. You can't prevent a regulator from issuing new guidance. But that's not the point. The point is that you can decide whether you're watching for early signals, and what you'll do if the signal appears. A team that has thought explicitly about "what if the regulator requires X" is in a dramatically better position than a team that learns about it the day the guidance drops.

### Why brilliant teams die in the wrong category

There is a very consistent pattern in project postmortems. The team was excellent at the thing they were trained to do. The engineers were good engineers. The architecture was sound. The technical implementation was clean. And then the project failed, or was severely delayed, or cost twice as much as planned — because of something in a category nobody was watching.

The most common failure mode in engineering teams is: over-investment in technical risk discovery, severe under-investment in scope and dependency risk discovery. The second most common is: over-investment in technical risk, complete blindness to people and knowledge risk until after a key departure.

Why does this happen? Because technical risk is the risk engineers are trained to think about. Engineering school teaches you about algorithmic complexity and system design and failure modes in distributed systems. It does not teach you to ask "what happens if our vendor raises their API prices by 400%?" or "what happens if the only person who understands this subsystem moves to a different city and takes a new job?"

The risk categories function as a forcing function against this bias. They make you look in the dark part of the parking lot even when the keys might not be there — because that's the only way you'll find them when they are.

### Discovery must be broad, not deep in one place

There is a second trap that is subtler than ignoring categories entirely: spending all your discovery time going deep on one category and touching the others briefly.

If you walk into a risk discovery session with five minutes per category and twenty minutes arguing about the technical architecture, you have not done a balanced sweep. You've done a deep technical review with a couple of minutes of lip service to the other categories.

This matters because the depth-of-attention bias is exactly correlated with the team's comfort level. Teams spend time on what they find interesting and comfortable. Scope risk doesn't generate long interesting technical debates. It generates short, slightly awkward conversations about whether the product manager and the lead engineer actually agree on what's in scope. Those conversations feel less intellectually stimulating, and they get cut short.

The discipline of the category sweep is: equal time, equal rigor, for each category. You are not done with a category until you have written down at least one specific, concretely-phrased risk that came out of thinking about it deliberately. If you can't find anything in a category, that's a data point too — but you should be skeptical of a clean sweep across all six categories. Real projects have risks in all six.

### Phrasing risks as specific events, not vague worries

This point deserves its own section because it is so commonly violated that it deserves emphasis.

A vague worry: "There might be performance issues."
A specific risk event: "The search API returns full document payloads for all results. At 10,000 concurrent users, the estimated response size per query is several MB, which could cause timeout failures for users on slower connections."

A vague worry: "Scope might change."
A specific risk event: "The enterprise customer has not yet approved the data model for their custom fields. If they require structural changes after the API is frozen, the integration will need a redesign that adds at minimum two sprints."

A vague worry: "We might lose a team member."
A specific risk event: "Only one engineer has commit access to the billing integration codebase and has institutional knowledge of the third-party payment processor's quirks. If that engineer becomes unavailable, any bug in billing would require someone else ramping up on undocumented context before they could safely make changes."

The reason specificity matters at discovery time is that vague worries are invisible in a risk register. "Performance issues" is a phrase that nobody owns, nobody can monitor, and nobody can put a threshold on. A specific event has a cause, a mechanism, and a consequence — all of which make it actionable at the later stages of ranking and response planning.

You don't need to solve the risk to phrase it specifically. You just need to name what would have to happen for it to become a problem.

---

## The workflow (copy this)

This is the procedure for a category sweep. Run it at the start of a project, at the start of a major new phase, or whenever the team feels like they've lost the picture. It takes thirty to sixty minutes done well.

**Step 1: Set the scope boundary.**
Write one sentence describing the project, feature, or release you are sweeping for. This is your anchor. "We are shipping the new customer-facing reporting dashboard by end of Q3, including the data export feature." If you don't anchor, the sweep drifts.

**Step 2: For each of the six categories, ask the category's signature question.**
Work through them in order. Use the questions below. Don't skip categories. Don't spend more than ten minutes on any one category at this stage.

- Technical: *What could go wrong with how we're building this — the architecture, the technology choices, the performance, the correctness?*
- Dependency: *What are we counting on that we don't control, and what happens if it fails, changes, or disappears?*
- Schedule: *What could make this take longer than planned — external blockers, shared resources, unrealistic estimates, missing buffer?*
- Scope: *Is what we're building actually agreed upon? Are there areas where different stakeholders have different expectations? Where could the boundaries expand?*
- People/Knowledge: *Is any critical knowledge, skill, or decision-making authority concentrated in one person? Who could become unavailable?*
- External: *What could change in the world around us — regulations, competitors, infrastructure, market conditions — that would affect this project?*

**Step 3: Write down every candidate risk as a specific event.**
Do not filter yet. Do not rank. Do not immediately dismiss something because it seems unlikely. The job right now is to find, not to judge. Write it down even if your first instinct is "that'll never happen." You will have the chance to assign it a low likelihood score in Rung 3. A risk you dismiss before writing it down is a risk that doesn't get another chance to surface.

**Step 4: Phrase each candidate as a cause-and-effect statement.**
For each item, tighten the wording until you have a specific triggering event and a specific consequence. "The vendor could have downtime" becomes "If the geolocation vendor has more than four hours of downtime in a single incident, all new user registrations fail because address validation is synchronous and has no fallback." You don't need a paragraph — one or two crisp sentences is the target.

**Step 5: Name the blind spot.**
After you have at least one risk in each category, look at your list and write one sentence: "The category this team is most likely to under-watch is [X], because [reason]." Common patterns: engineering teams under-watch scope and dependency; startup teams under-watch regulatory external risk; teams with strong founders under-watch people/knowledge risk (because the founder seems permanent). Naming the blind spot explicitly gives the team permission to take it seriously.

**Step 6: Do not rank or respond yet.**
Resist the urge to immediately start prioritizing. The ranking step is its own activity, and doing it while you're still discovering is how you lose risks. When you rank before you're done finding, you start unconsciously filtering out things that "seem low priority" before you've written them down. Keep the list open and unsorted until you are satisfied you have swept all six categories.

---

## Produce the artifact

The output of a category sweep is a table. It does not need to be in a sophisticated tool. A shared doc, a spreadsheet, a paper notepad — the format doesn't matter. The content does.

```markdown
## Category Sweep — [Project Name] — [Date]

**Scope anchor:** [One sentence describing the project/feature/release being swept.]

**Blind spot note:** [One sentence naming the category this team is most likely to under-watch and why.]

---

| Category            | Risk (specific event)                                                                                                                                                              |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Technical           | [E.g.: The real-time collaborative editing feature uses operational transforms, which our team has not implemented before. If the implementation is incorrect, concurrent edits can produce corrupted document state that is difficult to detect and repair.] |
| Dependency          | [E.g.: All file storage is handled by a single third-party provider with no in-contract SLA for 99.9% uptime. If the provider has an extended outage, users cannot upload or download any project files.] |
| Schedule            | [E.g.: The backend API team is currently at capacity with another project until mid-month. If their availability slips, our frontend integration work cannot begin until week three, cutting the testing window in half.] |
| Scope               | [E.g.: The PM and the enterprise client have different mental models of whether "advanced filters" in the dashboard include saved filter sets. If the client expects saved filters and we ship without them, the demo will fail.] |
| People / Knowledge  | [E.g.: The DevOps engineer who set up the CI/CD pipeline and knows all the environment-specific configuration is the only person with that context. If they are unavailable during a deployment incident, no one else can safely debug the pipeline.] |
| External            | [E.g.: The data privacy regulation for our EU users is under active revision. If the new guidance requires consent flows before data processing begins, we will need to redesign the onboarding sequence after it has already been built.] |

---

**Status:** Discovery complete — not yet ranked. Proceed to Rung 3 for sizing.
```

Fill in one row per category at minimum. You can add multiple rows per category if you found several risks — just repeat the category label. The "Status" line at the bottom is a forcing function: do not move to ranking until you've written it.

---

## Pitfalls

**Pitfall 1: Only listing risks in the familiar category.**
The tell: your sweep table has four rows in "Technical" and one token entry in each other category. Something like "scope could change" or "vendor could have issues" that is clearly a placeholder rather than a real finding.
Fix: if a category row is vague, treat it as incomplete. Sit with the category for two more minutes and try to think of a project-specific, concrete risk before accepting that the category is clean.

**Pitfall 2: Phrasing risks as vague worries instead of specific events.**
The tell: the risk statement doesn't name a specific mechanism or consequence. "Performance could be a problem." "We might have timeline pressure." "Dependencies could slip."
Fix: add the mechanism and the consequence. Ask: "What specifically would have to go wrong? What specifically would break as a result?" Don't stop writing until both questions are answered in the risk statement.

**Pitfall 3: Dismissing risks before writing them down.**
The tell: someone says "oh, that's not really a risk" or "that's extremely unlikely" during the discovery session, and the item never gets written down.
Fix: write everything down. The dismissal conversation belongs in Rung 3 (sizing), not in Rung 2 (finding). A risk that gets written down and later gets a low likelihood score is a risk you've formally evaluated and chosen to watch from a distance. A risk that gets dismissed before it's written down is a risk that disappears from the team's awareness entirely. They are not the same outcome.

**Pitfall 4: Stopping after the first scary risk.**
The tell: the discovery session produces one big, alarming technical risk that dominates all subsequent conversation, and nobody gets around to filling in the other five categories.
Fix: put the alarming risk in its row immediately, park it, and keep going. It will still be alarming when you come back to it in the ranking step. The fact that one risk is scary does not reduce the probability that another category also contains a risk you need to know about. The team that finds the scary technical risk and misses the vendor lock-in risk is only half protected.

**Pitfall 5: Treating discovery as a one-time event.**
The tell: the team does a category sweep at project kickoff, puts the table in a doc, and never looks at it again. When asked about risks in week six, they say "we did that already."
Fix: discovery feeds a living register (Rung 5). The initial sweep is the first pass, not the last one. New risks appear as the project evolves, existing risks change in likelihood, and some risks retire when the thing they were contingent on resolves. The initial sweep is valuable precisely because it will be revisited and updated.

**Pitfall 6: Mixing discovery with response planning.**
The tell: during the sweep, someone raises a risk and the team immediately jumps to "here's what we'll do about it" — and the rest of the categories get rushed as a result.
Fix: keep discovery and response strictly separate. A note like "possible mitigation: add retry logic" in the margin is fine. But the formal response planning should happen after you've completed the full discovery pass. Mixing them produces a list that has deep response planning for the first three risks and none for the last three — which tend to be in the under-watched categories.

---

## Terms used

- **Risk**: An uncertain future event that, if it occurs, would have a negative effect on project outcomes. A risk has not happened yet; once it has, it becomes a problem or incident.

- **Problem**: A negative event that is already occurring and needs to be addressed now. Not a risk — a problem is present tense.

- **Risk category**: A named grouping of risks that share a common source or type of failure. The six standard categories are technical, dependency, schedule, scope, people/knowledge, and external.

- **Technical risk**: Risk that the approach, architecture, technology, or implementation will not work as intended — questions of correctness, performance, scale, or integration.

- **Dependency risk**: Risk arising from reliance on something outside the team's direct control — vendors, libraries, other teams, or individuals at partner organizations.

- **Schedule risk**: Risk that work will take longer than planned, whether from estimation error, external blockers, shared resource contention, or downstream cascade from other risks.

- **Scope risk**: Risk that the boundaries of the work are unclear or will expand — either through undefined scope that was never agreed upon, or through scope creep as requirements grow after work begins.

- **Scope creep**: The gradual expansion of project scope through incremental additions — each small, each seemingly reasonable, but collectively representing a substantially larger project than was planned.

- **People/knowledge risk**: Risk arising from the concentration of critical knowledge, skill, or decision-making authority in a small number of people, creating fragility when those people become unavailable.

- **External risk**: Risk from changes in the environment around the project — regulatory, competitive, infrastructural, or market — that the team cannot directly control.

- **Risk discovery**: The act of systematically searching for risks before ranking or responding to them. A distinct earlier skill from risk assessment or risk response.

- **Cause-and-effect statement**: A precise risk phrasing that names a specific triggering condition (cause) and a specific negative consequence (effect). The standard form for a well-phrased risk.

- **Deliberate risk-taking**: A conscious decision to take on a known risk — distinct from overlooking it. The goal of a category sweep is to turn unconscious blindness into deliberate acceptance.

---

## Going deeper

**Read:** Before moving to Rung 3, sit with your completed category sweep and notice which risks feel more alarming and which feel trivial. Notice whether those intuitions are correlated with which category they came from — that correlation is the bias that Rung 3's sizing discipline is designed to correct.

**Practice:** Take a project you are currently working on — even something personal — and run the six-category sweep cold. Give yourself eight minutes total. You will almost certainly find at least one risk you had not been consciously watching. That discovery is the point.

**Bridge to Rung 3 — Likelihood × Impact: Sizing What You Found:** Your category sweep has given you a raw list of specific, concretely-phrased risks. That list is not yet actionable, because you don't know which risks deserve urgent attention and which can be watched from a distance. A list with fifteen items on it and no ordering is just anxiety in tabular form. Rung 3 teaches you to place each risk on a two-axis grid — likelihood versus impact — so you can see which risks are in the danger zone and which are theoretical concerns worth logging but not losing sleep over. Crucially, Rung 3 also teaches you to correct the systematic human biases that distort that grid: the tendency to over-weight dramatic-but-rare risks (the catastrophic scenario that almost never happens) and under-weight boring-but-common ones (the slow slip that is quietly eating the schedule). The raw list you produced here is the input. The ranked register you produce in Rung 3 is the thing you can act on.
