# Threat Modeling: Tools

> The instruments of the practice are not software — they are the diagram, the prompt set, the risk band, the decision record, and the reusable library. Master the cheap ones and you rarely need the expensive ones.

Threat modeling is a discipline, not a product you install, so its "tools" are the concrete instruments you reach for when you sit down to ask *what can go wrong here, and what will we do about it?* A junior treats them as forms to fill; a staff engineer treats them as thinking aids that produce **decisions that change the code**. The whole point of the ladder in [concepts.md](./concepts.md) is that these instruments are lightweight enough to use before the code calcifies — so this page is about wielding them under real time pressure, not admiring them in a template.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Data-flow diagram (DFD) + trust boundaries | *What are we building, and where does trust change hands?* | First, always — before any "what can go wrong" thinking. See [L02](./lessons/L02-drawing-the-system.md). |
| STRIDE-per-element prompt sheet | *What categories of thing can go wrong at each part of the design?* | The moment the blank page paralyzes you. See [L03](./lessons/L03-stride-what-can-go-wrong.md). |
| Attacker-persona table | *Who would actually do this, and can they reach it?* | To cut a raw STRIDE list down to threats a real adversary can execute. See [L04](./lessons/L04-attacker-personas-abuse-cases.md). |
| Abuse-case list | *What happens when each feature is used against us?* | When you already have user stories and want threats fast. See [L04](./lessons/L04-attacker-personas-abuse-cases.md). |
| Likelihood × impact risk matrix | *Of everything we found, what do we fix first?* | After the threat list exists and must be ranked. See [L06](./lessons/L06-ranking-risk-likelihood-impact.md). |
| Threat → decision record | *What did we actually decide, who owns it, when is it revisited?* | Every review — this is the artifact, not a report. See [L07](./lessons/L07-mitigate-accept-transfer-eliminate.md). |
| Attack tree | *How many distinct paths lead to this one bad outcome?* | For a single high-value goal (account takeover, funds theft) worth deep decomposition. |
| Known-threats / accepted-risk library | *Have we already reasoned about this shape of feature?* | The tenth payment feature — so you don't re-derive nine threats. See [L09](./lessons/L09-scaling-the-practice.md). |
| Change-trigger checklist | *Does this change even need a review?* | At PR or design-doc time, to decide review vs. shrug. See [L08](./lessons/L08-integrating-models-into-lifecycle.md). |

---

## Core tools, deeply

### The data-flow diagram with trust boundaries

**What it is.** Four element types — external entities, processes, data stores, data flows — plus lines marking where data crosses from one zone of trust into another. Nothing more. It is deliberately impoverished so that it stays cheap to draw and legible to everyone.

**How a staff engineer actually uses it.** Not as documentation drawn after the design is settled, but as the *first sketch of the design itself*, drawn on a whiteboard while the feature is still soft. The tutorial draws the whole system; you draw exactly one feature and stop at the page edge, because a diagram of the whole company is wallpaper and a diagram of one feature is a weapon. You draw the boundaries *first* and let them tell you where to look — nearly every interesting threat lives on a flow that crosses a boundary, so the boundaries are a heat map of where your attention is worth spending. When someone starts adding deployment topology or the org chart, you stop them: that is a different diagram answering a different question.

**One power move.** Draw the boundary and then ask, out loud, "what is trusted on each side, and which way does data cross?" for *every* line. The sentence "everything crossing this line from the user is attacker-controlled no matter what the UI tried to enforce" is the single most productive thing said in most reviews, and it falls out of this exercise for free.

**Its blind spot.** A DFD shows structure, not behavior over time. It cannot show you a race condition, a time-of-check-to-time-of-use gap, or a threat that emerges only from the *sequence* of two legitimate calls. It also silently trusts whatever you drew as one box — if a "process" is really three services with a boundary between them you collapsed, the diagram hides your worst boundary. It tells you where trust changes; it does not tell you whether the box is honest.

### The STRIDE-per-element prompt sheet

**What it is.** Six categories — Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege — each the violation of one desirable property, walked against each element of the diagram rather than the system as a vague whole.

**How a staff engineer actually uses it.** As a *creativity aid to defeat the blank page*, never as a checklist to complete to 100%. You know which categories attach to which element types — flows get tampering, disclosure, and denial of service; external entities get spoofed; processes can suffer all six — so you move fast and skip the combinations that do not apply, noting *why* you skipped them rather than silently. The discipline that separates a staff pass from a novice one is phrasing: you write "an attacker replays the captured session token to impersonate the user," a concrete attacker action that can be ranked and mitigated, never "authentication might be weak," a worry that can do neither.

**One power move.** Run STRIDE against *one trust boundary at a time* rather than the whole diagram at once. Boundaries are where trust is granted and abused, so STRIDE-per-boundary concentrates the six prompts exactly where threats hatch and keeps a large diagram from becoming an unbounded exercise.

**Its blind spot.** STRIDE enumerates *categories*, not *reachability*. It will happily generate a beautiful spoofing threat that no adversary in your actual model can execute, and it says nothing about which threats matter. It is a generator, not a filter — that is what personas and ranking are for. It also has a known weak spot on business-logic abuse (a valid user doing a valid thing in an invalid order); STRIDE will not prompt you toward it, so you supplement with abuse cases.

### The attacker-persona table

**What it is.** A named short list of realistic adversaries for *this* system, each reasoned along three axes: motivation (what they want), capability (skill and resources), and access (where they start — anonymous, authenticated, insider, compromised dependency).

**How a staff engineer actually uses it.** As the *filter* that turns a sprawling STRIDE output into a ranked-ready shortlist. The move that matters most is scoping honestly: writing "nation-state — out of scope, and here is why" is as important as the personas you keep, because it stops the review from protecting against fantasies while the real door — usually the curious authenticated user poking at IDs that are not theirs — stands open. You explicitly mark in-scope and out-of-scope, because an unstated scope decision is the one a reviewer will later, correctly, call theater.

**One power move.** Always include the *authenticated malicious (or merely curious) user* by default. Most real damage comes from someone with legitimate access using it wrongly, and it is the persona teams most often forget because their instinct pictures a hooded outsider.

**Its blind spot.** Personas are your *guess* about who cares about your system, and a wrong guess quietly narrows the whole model. If you under-model the insider or fail to imagine an adversary who does not yet exist (a new integration partner, a future acquirer of the data), nothing downstream will catch it — every later tool inherits the blind spot you baked in here.

### The likelihood × impact risk matrix

**What it is.** A coarse two-axis ranking. Likelihood weighs exposure (internet-facing vs. internal), required skill or luck, and whether the attack is already automated and commodity. Impact weighs blast radius, data sensitivity, reversibility, and regulatory or reputational weight. Bands are high/medium/low or a small ordinal scale — deliberately not decimals.

**How a staff engineer actually uses it.** To force the clean three-way split — fix now, fix later, consciously accept — and to *defend it in a skeptical room*. The senior tell is refusing false precision: a 7.4 implies a measurement you did not make, while "high likelihood, high impact" is honest and just as decisive. You use it as a conversation structurer, not an oracle: the value is that a trivially exploitable PII leak visibly outranks a theoretical privilege escalation that needs three other things already broken, even when the latter sounds scarier.

**One power move.** When two threats land in the same band, break the tie by exploitability and blast radius, not by which one *sounds* frightening — the boring commodity bug that a script hits today beats the exotic chain that needs a lab.

**Its blind spot.** The matrix launders your inputs. Garbage likelihood and impact estimates produce a confident-looking ranking that is exactly as wrong as your guesses, and the coarse bands hide the fact that you may have mis-estimated by an order of magnitude. It also cannot see correlated risk — ten "low" threats that all fire together in one compromise. Re-rank gracefully when someone surfaces a control or an exposure you missed; the ranking is a judgment, not a verdict.

### The threat → decision record

**What it is.** The actual output of the practice: a short list where each line names a threat, its rough severity, and the decision — fix now, fix later, accept, or not applicable — with an owner and rationale for anything accepted.

**How a staff engineer actually uses it.** As the thing that makes threat modeling *engineering* rather than a wish list. You keep it one line per threat so it survives contact with a real backlog, and you tie every "mitigate" to something verifiable — a test that reproduces the threat and then fails to, a CI rule, a config assertion — so the control has a regression guard and a home ([L08](./lessons/L08-integrating-models-into-lifecycle.md)). The move that separates maturity from theater: an *accepted* risk gets a written decision record with an owner and a revisit date, so "we'll accept that" does not silently decay into "we forgot about that."

**One power move.** Attach the record to the design doc or the PR that introduces the feature, not to a separate security silo. Threats living next to the thing they govern get read; threats in a security wiki do not.

**Its blind spot.** A decision record captures what you decided, not whether the decision was *right* or whether it was ever *implemented*. A tidy record with a "mitigated" line and no test behind it is a fossil that lies. The record is only as trustworthy as the verifiable homes you gave its findings.

### The attack tree

**What it is.** A single bad outcome at the root (say, "attacker withdraws another user's funds") with the distinct paths to achieve it decomposed as branches, AND/OR-style, down to concrete leaf actions.

**How a staff engineer actually uses it.** Sparingly, and only for a high-value goal that justifies the cost — you do not attack-tree every feature. Its value is completeness on *one* thing that must not happen: it forces you to enumerate every path to the crown-jewel outcome, so you notice the cheap side door while everyone else is hardening the front gate. You prune branches your personas cannot reach, which keeps it from exploding.

**One power move.** Cost or difficulty each leaf and let the tree surface the *cheapest* path to the root — attackers take the easy route, so the tree's job is to find the branch you would be embarrassed to have missed.

**Its blind spot.** Attack trees combinatorially explode and give a false sense of completeness — you only ever enumerate the paths you could imagine, and the tidy tree hides the branch you never drew. They are expensive; reserve them for goals where that expense is repaid.

### The known-threats / accepted-risk library

**What it is.** A domain-specific, accumulated record of threats you have seen before and accepted-risk decisions you have already made, so recurring feature shapes come with a starter list.

**How a staff engineer actually uses it.** As the lever that turns a review from an hour of invention into a fifteen-minute fill-in and makes a *team* consistent ([L09](./lessons/L09-scaling-the-practice.md)). The tenth payment feature inherits the nine threats the first nine surfaced, so the review spends its energy on what is genuinely new. Consistency is the quiet payoff: when everyone starts from the same library, findings are comparable and you can spot trends across features.

**One power move.** Every time a review surfaces a genuinely new threat *or* an accepted risk with real rationale, write it back into the library. The library is only as good as the discipline of feeding it; a stale library teaches the team to distrust it.

**Its blind spot.** A library breeds complacency — it is the fastest route to *security theater* at scale, because a team that fills in the known list can feel done without ever asking what is new about *this* feature. It also encodes yesterday's threat landscape. Treat it as a floor to start from, never a ceiling that ends the thinking.

---

## Choosing under pressure

- **"New feature, blank whiteboard, thirty minutes."** DFD first (you cannot reason about what you cannot see), boundaries onto it, then STRIDE-per-boundary with your personas already in mind, capturing each finding as one `threat → decision` line. This is the [30-minute review](./lessons/L05-thirty-minute-feature-review.md) and it is your default instrument. Do not open an attack tree or a risk matrix yet — you have nothing to rank.
- **"A PR just landed — does it even need a review?"** Reach for the change-trigger checklist first, not the DFD. A new external input, an auth/authz change, a new data store, a new third-party integration, or a new trust boundary earns the full half hour; a copy edit or an internal refactor earns a thirty-second glance and a documented shrug. Saying "no review needed, here's why" out loud is what keeps the gate from becoming a tax the team routes around.
- **"We have twenty threats and one sprint."** The risk matrix, immediately — an unranked list means the trivial and the catastrophic compete for the same attention. Rank in coarse bands, split into fix-now / fix-later / accept, and be ready to defend the top and bottom.
- **"One outcome absolutely cannot happen — account takeover, funds moving, PII bulk-export."** The attack tree, on that single goal, to enumerate every path before you spend on defenses. Then feed the surviving leaves back into a risk matrix. This is the one time the expensive tool earns its cost.

---

## Setup that pays rent

The staff move is that the review is not the moment to *invent* your instruments — you build them once, when calm, so the half-hour under pressure is a fill-in rather than a cold start. The incident is not the time to add logging, and the design review is not the time to write your first STRIDE sheet.

- **A shared diagram convention.** Agree once on how your team draws the four element types and boundaries, so everyone's DFDs are legible to everyone else and findings are comparable across features. Divergent notation is a silent tax on every review.
- **A STRIDE-per-boundary prompt sheet.** Pre-write the six categories with the "which elements attract which" guidance, so no one ever faces the blank page. This single sheet is the difference between a review that flows and one that stalls.
- **A one-screen feature-review template.** The `threat → decision` table, pre-shaped with columns for threat, severity band, disposition, owner, and verifiable check. Keep it to a screen; the moment it needs scrolling, people stop filling it.
- **The change-trigger checklist, written down.** Decide *in advance* which kinds of change require a fresh review and which do not, so the gate is a fast objective test, not a per-PR argument. This is what makes the practice feel like part of shipping rather than a bolt-on.
- **A seeded known-threats / accepted-risk library for your domain.** Even a thin starter list — the recurring threats of your payment flows, your file uploads, your auth — repays itself the first time a feature inherits it instead of re-deriving it.
- **The audit and evidence you'll want mid-incident.** Append-only logs on the flows a repudiation or tampering threat touches, and enough request logging to reconstruct who did what. You decide this *while threat modeling*, precisely because the disposition for a repudiation threat is often "make the log append-only" — a design decision, not an incident-time scramble. This is the handoff to [debug.md](./debug.md): the evidence a good threat model tells you to instrument is exactly the evidence you will beg for when a threat you modeled actually fires.

---

## See also

- [debug.md](./debug.md) — diagnosing when the *practice itself* is going wrong, and how the evidence you instrument here pays off during an incident.
- [concepts.md](./concepts.md) — the ten-rung ladder these instruments hang on.
- [dictionary.md](./dictionary.md) — precise definitions of vulnerability, threat, risk, and every STRIDE term used above.
- [../owasp-top-10/_index.md](../owasp-top-10/_index.md) — the concrete vulnerability classes your STRIDE and abuse-case passes keep rediscovering.
- [../secure-sdlc/_index.md](../secure-sdlc/_index.md) — where the change-trigger checklist and living-model integration live in the wider lifecycle.
- [../risk-management/_index.md](../risk-management/_index.md) — the general likelihood × impact discipline the risk matrix specializes.
