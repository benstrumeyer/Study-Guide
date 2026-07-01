# Rung 4 — Attacker Personas and Abuse Cases

> **Threats are relative to an actor**: name your adversaries before you reason about what can go wrong, or you'll waste half the exercise worrying about the wrong people.

**Tier:** Novice  ·  **Lesson handle:** An attacker-persona table for one feature (three adversaries with motivation/capability/access, marked in/out of scope with reasons) plus at least three user stories converted into abuse cases, each tagged with the persona who could execute it.

---

## Intuition

Picture a heist movie. The director doesn't open with "someone might rob a bank." She opens by introducing the crew: the inside man who has a badge and knows every camera blind spot; the network hacker who can ghost into the alarm system from a parking lot; the opportunist who noticed the loading-dock door doesn't latch properly. Each member of that crew has a different starting position, a different set of tools, and a different reason for being there. The job they could pull off — and the defenses that would stop them — are completely different depending on who we're talking about.

Now drop that framing into your last sprint. You shipped a "bulk export" button on the admin dashboard. Who would misuse it? A bored competitor scraping your customer list? An angry employee who's been given notice and wants to take something on the way out? An automated bot that found the endpoint in a JavaScript bundle? A nation-state intelligence operation? These four scenarios share a feature name and a button, but they require entirely different responses. The competitor might be stopped by rate-limiting. The insider might require an audit log and an out-of-band approval step. The bot needs a challenge or an auth wall. The nation-state is probably out of scope for a fifteen-person SaaS company — chasing that scenario wastes the room's time and dilutes attention from the threats that are actually going to bite you.

The lesson of the heist movie is this: **know your crew before you design the vault**. Attacker personas give your threat model a concrete, scoped cast of adversaries. Abuse cases give every feature in your backlog a dark mirror — a description of how a legitimate capability becomes a weapon in the hands of each persona. Together, they are your first prioritization cut: which threats are real at your threat level, with your actual adversaries, at your real scale.

---

## What's actually happening

### Threats are relative to an actor

STRIDE from rung 3 gave you a vocabulary for categories of bad outcomes. It's a powerful checklist. But a checklist is not yet a priority. "Spoofing is possible" says almost nothing until you ask: spoofing by whom? An unauthenticated visitor with a Chrome devtools panel? A disgruntled employee with read access to your session store? A well-funded attacker with access to your telecom provider? The technical finding might be the same token — but the likelihood, the required mitigations, and the urgency are completely different depending on the actor.

Threat modeling without named adversaries tends to produce one of two failure modes. In the first, the team implicitly assumes the threat actor is a sophisticated, motivated, technically skilled attacker with unlimited time and resources. Everything looks scary. Every threat seems critical. The model becomes a catalog of existential concerns that no team could ever fully address, and it quietly gets shelved. In the second failure mode, the team implicitly assumes the attacker is an opportunist with almost no access or skill. Most threats get dismissed. The model produces a false sense of safety and the insider walks out with the data anyway.

Naming personas forces the team to make their assumptions explicit and revisable. It converts "we should worry about attackers" into "we are specifically worried about Alex the disgruntled contractor and Markov the credential-stuffing bot, and we are explicitly not worried about the NSA this quarter, and here is why."

### The three axes — motivation, capability, access

Every attacker persona lives on three axes. Together, they give you enough resolution to scope the threat without inventing fictional biographies.

**Motivation** is what the attacker wants. Money is the most common driver for external attackers — ransomware, fraud, credential theft that feeds account takeover at scale. Disruption or reputational damage is common for competitors, hacktivists, and disgruntled former employees. Data theft — customer records, intellectual property, trade secrets — motivates industrial espionage and some insider threats. Curiosity or bragging rights motivates a segment of hobbyist attackers who aren't doing serious damage today but may escalate. Understanding motivation helps you reason about what the attacker will target first, how persistent they'll be, and whether they'll stay quiet or make noise.

**Capability** is how skilled and resourced the attacker is. A useful rough spectrum runs from "can paste a script from a forum" at the low end, through "understands OWASP Top 10 and can use Burp Suite comfortably," through "can reverse-engineer binaries, write custom exploits, and operate persistent infrastructure," to "nation-state resources and zero-days" at the high end. Most real-world attackers that hit most real-world applications are somewhere in the lower half of this spectrum. They are opportunists, script runners, and credential stuffers, not elite hackers writing bespoke exploits. Placing your expected adversaries on this spectrum lets you dismiss threats that require capability far above your attacker tier without hand-waving — you have a recorded rationale.

**Access** is where the attacker starts. This axis is the one teams most often skip, and skipping it is expensive. Access determines which trust boundaries the attacker has already crossed before the attack begins. An anonymous internet user starts outside every boundary. An authenticated user has passed the login boundary but nothing more. An employee or contractor starts inside the network boundary and possibly inside several data boundaries as well. A compromised dependency starts inside your build pipeline or runtime, which may mean it starts with the privileges of your application process itself. Access interacts with capability: a low-capability insider with database read access can cause damage that would require extreme capability for an outside attacker to replicate.

### Common personas

Rather than inventing adversaries from scratch every time, most systems face a recognizable population of threat actors that recur across industries. Knowing this roster helps teams avoid both over-invention and blind spots.

**The opportunistic external scanner** has low-to-medium capability, no special access, and is primarily motivated by finding the path of least resistance — an exposed admin panel, default credentials, a publicly disclosed CVE that hasn't been patched. This actor is automated or semi-automated. They are not targeting you specifically; they are running broad scans across large swaths of the internet and harvesting whatever responds. They are the most common attacker most applications face, and the controls that stop them (patched dependencies, no default credentials, no accidental exposure of admin surfaces) are unglamorous but critical.

**The curious authenticated user** has low-to-medium capability but meaningful access: they have a legitimate account. Their motivation varies — some are genuinely curious about what they can see, some want a competitive advantage, some are a disgruntled customer. They know the application's feature set from the inside. They can test edge cases, enumerate IDs, try to access other users' data, or abuse rate-limit gaps. This persona is dramatically undermodeled in most threat reviews, because teams frame "user" as the person the feature was built for and forget that users can have adversarial intent.

**The malicious insider** has legitimate, trusted access — often more than any external attacker — and motivation that has turned adversarial: they're about to be laid off, they're being paid by a competitor, or they've decided the data they can access is worth money. Capability varies but matters less here because access is the dominant axis. The insider threat is responsible for a disproportionate share of serious data breaches in practice. It is the one persona teams most systematically undermodel, partly because imagining your own colleagues as adversaries is uncomfortable.

**The automated bot** is not a person but a process, and it is worth naming as a persona. Bots scrape data, perform credential stuffing, abuse promo codes, create fake accounts, and conduct enumeration at a scale no human attacker could. Capability is typically low; motivation is economic; access starts anonymous. The relevant question for bots is always: does this endpoint or flow offer something scalable enough to automate? If the answer is yes, you should expect bots.

**The supply-chain attacker** is the most sophisticated persona on the common roster. They compromise a dependency, a build tool, a CI plugin, or an upstream service and use that position to reach you indirectly. Their starting access is often deep inside your trust model — your own code may invoke their compromised package with the privileges of your application. Detecting and mitigating supply-chain threats requires a different set of controls than perimeter or authentication-focused work. Most teams scope supply-chain threats out explicitly unless the application handles very high-value data — and they should record that scoping decision.

### The two scoping failures

There are two ways to scope your adversary model badly, and they fail in opposite directions.

**Over-modeling** is imagining adversaries of a sophistication level your application will never actually face. A hobby project or a small B2B SaaS explicitly scoping out nation-state actors is making a correct and honest decision. The problem is when teams resist scoping and instead model every persona at full sophistication, producing a threat model that is technically comprehensive but practically useless — everything is "critical," nothing is actionable, and the exercise gets skipped next time. Over-modeling is often well-intentioned. It feels responsible to imagine the worst. But the cost is paralysis, and paralysis serves no one.

**Under-modeling** is the dangerous failure. It happens silently. The most common form is ignoring the authenticated malicious user — treating "user" as synonymous with "trusted," which it is not once someone has compromised an account, shared credentials, or simply holds a legitimate account and adversarial intent. The second most common form is pretending every attacker is low-capability, which means every threat can be dismissed as "hard to exploit" even when the attacker just needs to know the OWASP Top 10 and have a free afternoon. Under-modeling does not generate a bad-looking threat model; it generates a confident-looking one that misses the attacks that will actually land.

The discipline of the persona table is to be explicit about both directions. Say who you're modeling, why, and who you've scoped out and why. That recorded honesty is the artifact that lets a future review catch errors rather than inherit them.

### Abuse cases as the inverse of user stories

If you've been doing rung 3 work, you already have a mental inventory of your feature's surfaces. Now you have adversary personas to attach to them. The mechanism for combining these two inputs is the abuse case.

A user story is a short statement of what a legitimate user wants to do and why: "As a subscriber, I want to export my data as a CSV so I can migrate to another service." It focuses on the happy path. It describes the capability the team is about to build. It is the unit of feature work.

An abuse case is the same capability seen through adversarial eyes: "As a malicious insider with a legitimate subscriber account, I want to export every user's data as a CSV so I can sell the list." Or: "As an automated bot, I want to trigger thousands of export jobs in parallel to exhaust server CPU and cause a denial-of-service event." Or: "As a curious authenticated user, I want to increment the user_id parameter on the export endpoint to retrieve other users' data."

The same feature. Three different abuse cases. Each tied to a specific persona. Each pointing toward a different control: access scoping, rate limiting, authorization checks on the object being exported.

The mechanical process is pure inversion. Take each user story. Ask: which of my in-scope personas could bend this capability to harm someone — the user, another user, or the system itself? What does that bending look like in concrete terms? Write it down. You don't need to solve it yet. You're cataloging. Solving comes in rungs 5 through 7.

The power of abuse cases over raw STRIDE output is that they are grounded in the feature inventory your team already thinks in. STRIDE tells you "tampering is a category." An abuse case tells you "Marcus the malicious insider could modify the audit log entries for his own account before exporting them." One of those is actionable. The other is a starting point.

### Personas and abuse cases as the first prioritization cut

Before you can rank threats by likelihood and impact (rung 6), you need to thin the threat list down to ones that are realistic for your actual adversary population. Personas do this. If you've scoped out nation-state actors, you can remove any threat that requires zero-day exploit chains, persistent access to your telecom provider, or compromise of your hardware supply chain. Those aren't dismissed forever — they're recorded as out-of-scope with a rationale, which a future review can revisit if the threat landscape changes.

What remains after scoping is a list of threats that are actually plausible given your adversary population. Against these threats, you now have abuse cases: specific stories about specific actors executing specific attacks against specific features. This is the input rung 5 needs. The 30-minute feature threat review takes exactly this material and runs it through a time-boxed judgment pass to produce decisions. You cannot run that review efficiently without the persona and abuse-case work that shapes its input.

---

## The workflow (copy this)

**Step 1 — List candidate adversaries.**

Start with the common persona roster: opportunistic external scanner, curious authenticated user, malicious insider, automated bot, supply-chain attacker. Add any domain-specific personas your threat landscape warrants (e.g., a regulated industry might add "fraud ring" or "sanctioned-country actor"). You're brainstorming a long list before you cut it.

**Step 2 — Score each persona on motivation, capability, and access.**

For each candidate, write one sentence each on motivation (what do they want?), capability (where do they sit on the low/medium/high spectrum?), and access (where do they start — anonymous, authenticated, employee, dependency?). Don't over-engineer this. Three sentences per persona is plenty.

**Step 3 — Mark each persona in-scope or out-of-scope with a reason.**

This is the honest scoping step. "In scope: the automated bot — our signup endpoint has no challenge, bot activity is already visible in logs, and this is a realistic and immediate risk. Out of scope: nation-state actor — we are a single-tenant B2B analytics tool with no government contracts; the capability required exceeds any plausible attacker interest at our scale." Record your reasons. A future reviewer who disagrees with your scoping should be able to write a one-sentence rebuttal to a specific reason, not argue with a vague assumption.

**Step 4 — List the feature's user stories.**

Take the user stories already written for the feature. If they don't exist formally, write a brief informal version: "User can do X so that Y." You need at least one per major feature surface — typically two to five for a focused feature. You are not writing new requirements; you are capturing what you've already committed to building.

**Step 5 — Invert each user story into one or more abuse cases.**

For each user story, ask: which of my in-scope personas could misuse this capability? How? Write the abuse case in parallel form: "As [persona], I want to [action] so that [adversarial goal]." If a user story maps to multiple personas with meaningfully different attack vectors, write a separate abuse case for each. If two personas would execute the same abuse case in the same way, collapse them.

**Step 6 — Tag each abuse case with the executing persona.**

Make the linkage explicit. Each abuse case should have a persona label. This makes the artifact usable in rung 5: when you run the feature review, you can scan the tagged list and quickly see which personas' threats you haven't addressed.

---

## Produce the artifact

The artifact is two fenced tables. In practice, keep them in your design doc or a threat-model notes file alongside the DFD from rung 2 and the STRIDE output from rung 3.

```
## Attacker Persona Table — [Feature Name]

| Persona           | Motivation                        | Capability | Access                        | In/Out of Scope | Reason                                                                 |
|-------------------|-----------------------------------|------------|-------------------------------|-----------------|------------------------------------------------------------------------|
| Opportunistic bot | Harvest credentials / spam signup | Low        | Anonymous                     | IN SCOPE        | Signup endpoint has no challenge; bot traffic already visible in logs  |
| Curious auth user | See other users' data / test limits | Low-Med  | Authenticated subscriber      | IN SCOPE        | IDOR risk is realistic at our auth tier; seen in pen tests             |
| Malicious insider | Exfiltrate customer list          | Low-Med    | Employee w/ DB read access    | IN SCOPE        | We process PII; insider risk is undermodeled; recent industry incidents|
| Nation-state      | Persistent access / espionage     | Very High  | None (starts external)        | OUT OF SCOPE    | No government contracts; target profile too low; returns if profile changes |
| Supply-chain      | Backdoor via dependency           | High       | Inside build/runtime          | OUT OF SCOPE    | No critical-infra data; revisit if we handle financial records         |


## Abuse Cases — [Feature Name]

| # | User Story                                                                 | Abuse Case                                                                                     | Persona           |
|---|---------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|-------------------|
| 1 | As a subscriber, I can export my account data as CSV.                     | As a malicious insider, I modify the user_id query param to export another user's account data. | Curious auth user |
| 2 | As a subscriber, I can export my account data as CSV.                     | As a malicious insider with DB access, I trigger bulk exports for all accounts and exfiltrate the full customer list. | Malicious insider |
| 3 | As a subscriber, I can export my account data as CSV.                     | As an automated bot, I trigger thousands of export jobs in parallel to exhaust server CPU and cause denial of service. | Opportunistic bot |
| 4 | As a new user, I can register an account with an email and password.      | As an automated bot, I register thousands of fake accounts to pollute the user base and abuse trial features. | Opportunistic bot |
| 5 | As an admin, I can view all account activity in the audit dashboard.      | As a malicious insider, I read the audit log to understand which of my own actions are visible before exfiltrating data. | Malicious insider |
```

The two tables are the deliverable. They are small enough to live in a comment, a PR description, or a design doc appendix. They are specific enough to drive the review in rung 5. They are scoped enough that a future reader can challenge the scoping rather than inheriting unexamined assumptions.

---

## Pitfalls

**Pitfall 1: Defaulting to the Hollywood hacker and ignoring insiders and authenticated users.**
The tell: every persona in the table is "external attacker, high capability, no access." The insider row is missing. The curious-authenticated-user row is missing.
Fix: explicitly require at least one inside-the-perimeter persona (employee, contractor) and at least one authenticated-user persona before closing the table. If you scope these out, write the reason. The discipline of writing the reason forces the question.

**Pitfall 2: Over-scoping to nation-states.**
The tell: the team spends thirty minutes on the nation-state row, debating what a state-sponsored APT could do, while the "bot at signup" row sits unaddressed and the actual credential-stuffing campaign that landed last quarter goes unmentioned.
Fix: ask "is this adversary plausible given our scale, industry, and data?" If the honest answer is no, scope them out in thirty seconds with a written reason and move on. Speed is a feature here.

**Pitfall 3: Vague personas with no access model.**
The tell: personas are described as "hackers" or "bad actors" with no capability score and no access starting point. Every threat becomes equally murky.
Fix: enforce the three-axis format. No persona goes in the table without motivation, capability, and access filled in. If you can't fill in access, you haven't yet asked "where does this attacker start?" — which is the most important question.

**Pitfall 4: Abuse cases not tied to a real persona.**
The tell: the abuse case table has rows like "user could tamper with the export" with no persona column, or the persona column says "attacker" rather than a named, scoped persona from the table.
Fix: cross-reference. Every abuse case must reference a persona by name from the persona table. If the persona isn't in the table, either add it or collapse the abuse case into an existing persona. Untethered abuse cases cannot be prioritized.

**Pitfall 5: Forgetting the supply chain.**
The tell: all personas start at your application's external boundary. No one asks "what if the npm package we're calling in our data-processing job has been backdoored?"
Fix: supply-chain attacker should appear in every initial candidate list. You may scope them out — that's fine. But naming and then explicitly scoping out is better than never naming. If your application handles high-value data or runs in a privileged environment, supply-chain risks are often in-scope even for small teams.

**Pitfall 6: Treating all in-scope adversaries as equally likely.**
The tell: the persona table has four in-scope personas and the team treats every abuse case as equally urgent, producing a flat list with no natural prioritization.
Fix: the persona table is already a probability signal. An opportunistic bot with existing traffic evidence is more likely to execute tomorrow than a sophisticated insider who requires an employee to have turned adversarial. Use the access and motivation axes as informal likelihood inputs when the team needs to sequence work. Full ranking lives in rung 6; use this table to give rung 5 a natural starting order.

---

## Terms used

- **Threat actor** — a person or group who might attack the system.
- **Attacker persona** — a named, characterized adversary used to scope and reason about realistic threats; defined by motivation, capability, and access.
- **Motivation** — what a threat actor wants (money, data, disruption, curiosity); one of the three persona axes.
- **Capability** — how skilled and resourced a threat actor is; one of the three persona axes.
- **Access** — where a threat actor starts (anonymous, authenticated user, employee, compromised dependency); one of the three persona axes.
- **Abuse case** — the inverse of a user story: a description of how an attacker bends a legitimate feature to a malicious end.
- **User story** — a statement of a capability from a legitimate user's perspective, inverted into an abuse case for threat modeling.
- **Insider threat** — an adversary with legitimate access, such as a malicious or careless employee, who causes much real-world damage and is often under-modeled.
- **Supply-chain attacker** — an adversary who compromises a dependency, build tool, or upstream component to reach you indirectly.
- **Scope (of a model)** — the deliberate limits of what a threat model covers: which feature, which adversaries, which surfaces, which time horizon; a model is only as good as its scope and its honesty about it.
- **Misuse case** — a model of how a system can be deliberately misused; closely related to an abuse case, often used as a synonym in older literature.

---

## Going deeper

**Read:**
- The academic literature on misuse cases (the term predates "abuse case" and the two are used interchangeably in many texts) explores the formal mechanics of inverting use case diagrams into their adversarial mirrors. The underlying concept holds even if you never draw a formal diagram.
- OWASP's testing guide includes attack scenarios organized by attacker type that are useful reference material for populating your common persona roster with realistic, observed behaviors.
- Writing specifically about insider threat research (the CERT Insider Threat Center has published qualitative findings for years) will sharpen your intuition for the malicious-insider axis — their research makes the "this doesn't happen to teams our size" assumption uncomfortable.

**Practice:**
- Take a second feature from your current or most recent project — something with a different profile than the one you modeled in this lesson. Invert its user stories. Does the persona table need to change, or do the same five candidates show up? Notice which personas you automatically skip.
- Try writing the abuse-case table before you write the persona table on a small feature, then build the persona table retroactively. Observe whether the order matters to the quality of the output. Most practitioners find that personas-first produces less vague abuse cases.
- Look at a post-mortem or incident report (your own, or a public one) and try to map the actual attacker to the three-axis model retroactively. Which persona does the real attacker match? Was that persona in-scope in your or the company's threat model at the time? This exercise builds calibration faster than most reading.

**Bridge to rung 5:**
You now have a persona table and an abuse-case list. The natural question is: what do you do with them? Rung 5 answers that. The 30-minute feature threat review takes exactly this material — your scoped personas and your tagged abuse cases — and runs a time-boxed, right-sized judgment pass to convert them into decisions. Every abuse case becomes a threat entry. Every threat entry gets a disposition: fix now, fix later, or accept. The work you did in this lesson is the fuel; rung 5 is the engine that burns it into something actionable.
