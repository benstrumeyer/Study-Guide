# Paved road, not cage
> The golden-path mindset: build a road so good engineers choose it, not a mandated gate they resent and route around.

**Tier:** 2/10 - Paved road, not cage | **Lesson handle:** `paved-road-not-cage`

## Intuition

Picture two ways a platform team could get everyone onto Kubernetes with proper observability, secrets management, and CI wired in correctly.

Version A: a policy doc lands in Confluence. A Slack announcement says "as of next sprint, all new services must use the platform-approved deployment pipeline." A gatekeeper reviews every deploy config. Non-compliant services get blocked at a merge check. Teams that already had something working now file exception tickets, or quietly maintain a shadow pipeline that technically passes the check but does the real work elsewhere.

Version B: there's a `create-service` template. Run it, answer four prompts, and ninety seconds later you have a service with logging, tracing, a CI pipeline, a deploy target, and a runbook stub already wired up correctly — more correctly, honestly, than most teams would bother to wire it themselves. Nobody requires you to use it. Teams use it anyway, because doing it the blessed way is now the path of least resistance, and doing it any other way means hand-rolling infrastructure nobody wants to own.

Both versions might converge on the same end state — most services running on the same golden stack. But they get there by opposite mechanisms, and those mechanisms determine everything else that happens downstream: how much trust the platform team has, how much active enforcement they need to keep spending, whether edge cases get handled gracefully or generate friction, and whether the platform improves based on real usage feedback or ossifies into a compliance regime everyone routes around.

This lesson is about that fork. The paved road is a road: something engineers choose to drive on because it's faster and safer than the alternative. A cage is a wall: something engineers are prevented from going around. The failure mode this lesson exists to name is building a cage and calling it a paved road — mandating the golden path instead of earning adoption of it — and the reason that failure mode matters is it quietly poisons every downstream investment described in the rest of this guide (templates, self-service infra, the portal, CI/CD, DX metrics) because none of it works if people are gaming compliance instead of genuinely using the thing.

## What's actually happening

The term "paved road" (also "golden path") comes out of platform engineering practice, most visibly associated with Netflix's internal infrastructure culture and later formalized as a concept in Team Topologies (Skelton & Pais), which frames the platform team as one of four fundamental team types whose job is to reduce cognitive load for the stream-aligned teams that actually ship product features.

Here's the structural distinction that matters. A stream-aligned team building a customer-facing feature has a fixed budget of cognitive load. Some of that budget must go to the business problem — what the feature should do, how it should behave, what the users need. The rest is consumed by everything else: how to provision a database, how to wire up observability, how to configure the deploy pipeline, how to handle secrets rotation, how to set up on-call routing. None of that second category is differentiated work. It's the same problem every team on the same underlying infra faces, solved independently, badly, N times.

A platform team's reason to exist is to absorb that undifferentiated load into a shared capability — but Team Topologies is specific that the interaction mode between a platform team and a stream-aligned team should be X-as-a-Service: the stream-aligned team consumes the platform's capability with minimal ongoing collaboration overhead, the way you consume a cloud API. Not "collaboration" (constant synchronous back-and-forth), not "facilitating" (the platform team doing the work for you), but a clean, self-service, well-documented interface you pull from when you need it.

That X-as-a-Service framing is the mechanical reason "paved road" beats "mandate." A mandate requires an enforcement mechanism — someone or something has to check compliance and block non-compliance, which is itself an X-as-a-Service failure, because now the stream-aligned team's velocity depends on a synchronous gate. A paved road requires no enforcement mechanism at all. It requires only that the road be better than the alternative. If it's better, adoption follows from self-interest, and self-interest doesn't need policing, doesn't generate resentment, and scales without added headcount on the platform side.

There's a second, subtler mechanism worth naming: a cage caps out at 100% compliance and stays there through active cost. A road can exceed a mandate's ceiling, because engineers who freely chose the road will also improve it, report its rough edges honestly (instead of hiding a workaround), and defend it to newcomers — none of which happens under compulsion, where the rational move is minimum viable compliance plus a shadow system for anything that actually matters.

None of this means "no rules, ever." Some things genuinely need to be non-negotiable — security controls, compliance requirements, data-handling policy. The skill this lesson is teaching is telling those apart from the much larger set of things that only feel like they need to be mandatory because building a road good enough to win voluntarily is harder than writing a policy. Reach for a gate only after a road has been tried and failed to win adoption on its own merits — not as the default first move.

> **Common misconception:** "If we don't mandate it, people won't adopt it, so the platform team's real job is enforcement." This gets the causality backwards. If a paved road needs a mandate to get adopted, that is diagnostic information — it means the road isn't actually faster or safer than the alternative yet, for at least some real segment of your users. The fix is to find out why (missing use case? too rigid? too slow to scaffold? doesn't handle their language/framework?) and improve the road, not to compensate for a bad road with an enforcement layer. Mandates don't fix adoption problems; they hide them, which is worse, because now you have a road nobody wanted plus the compliance theater built around it.

```mermaid
flowchart TD
    A[Engineer starts a new service] --> B{Is the paved road<br/>faster and safer<br/>than DIY?}
    B -->|Yes| C[Engineer chooses the road]
    B -->|No| D[Engineer routes around it]
    C --> E[Platform gets real usage +<br/>honest feedback]
    D --> F{Platform team response?}
    F -->|Mandate + gate| G[Compliance theater:<br/>shadow systems, resentment,<br/>gamed checks]
    F -->|Improve the road| H[Road gets better,<br/>loop back to B]
    E --> H
```
**Takeaway: adoption is a signal to route into road improvement, not a target to hit with a gate.**

## The workflow (copy this)

This is the operating loop for building and maintaining any paved road — a service template, a CI pipeline, a provisioning flow, whatever. It's the same loop whether you're a one-person platform effort or a full platform team.

1. **Find the undifferentiated load, not the interesting problem.** Talk to two or three stream-aligned teams and ask what they redo, badly, every time they start something new. The paved road candidates live in the answers that bore the person answering — "oh, we just copy the last service's Dockerfile and hope" is a paved-road candidate; "we spent three weeks designing our event schema" is not, because that's differentiated, valuable, team-specific thinking you don't want to pave over.

2. **Build the road to actually be better, not just standard.** Faster to a working state, safer by default (secrets handled correctly without the user thinking about it), fewer decisions required, better failure modes than what teams currently hand-roll. If the paved road is merely "the sanctioned way" but not measurably better, you have not built a road — you've built a policy waiting for an enforcement mechanism, and you're one reorg away from someone asking why nobody uses it.

3. **Ship it to one willing, moderately skeptical team first.** Not the friendliest team — a real one, ideally one who has opinions and will tell you what's wrong instead of quietly working around it. Their adoption (or non-adoption) is your first honest signal, and their specific complaints are your backlog.

4. **Watch what people do, not what they say in surveys.** Adoption rate is a leading indicator that beats stated satisfaction: if usage is flat or people fork the template and never touch it again, something is off even if a survey says "fine." (You'll build a fuller measurement approach in the DX-metrics lesson later in this guide — for this lesson, the operational point is just: watch actual behavior as your adoption signal, don't wait for a quarterly survey.)

5. **Make leaving the road cheap to notice and cheap to explain.** Don't block deviations — instrument them. If a team skips the template and hand-rolls their pipeline, that should be visible (not punished) so you know it happened and can go ask why. The answer is usually a real gap in the road, occasionally a real reason the road doesn't apply to their case — both are useful information, neither is a compliance violation.

6. **Fix the top complaint, re-ship, repeat.** Treat the road like a product with a release cycle, because it is one — this is the seed of the "platform as a product" lesson later in the guide. The loop only breaks if you stop treating unpopularity as data and start treating it as a discipline problem to be solved with a mandate.

7. **Reserve mandates for the genuinely non-negotiable, and say so explicitly.** Security baselines, compliance-driven controls, data-residency rules — name these up front as rules, not road, so nobody confuses "you must do this" with "this is our best offering, hope you like it." Keeping the two categories visibly separate protects the credibility of both: the road stays optional and therefore trustworthy, and the rules stay clearly justified rather than diluted by attachment to a hundred small preferences that didn't need to be mandatory.

## Produce the artifact

Take one real internal workflow at your organization (or a past one, or a plausible one if you're between jobs) that currently forces every team to redo the same undifferentiated work — provisioning a new service, standing up a new environment, adding a new consumer to a shared queue, whatever fits. Write a one-page "paved road pitch" with these four sections:

- **The tax:** what does a team currently have to do, step by step, to get this done today? Where does the redundant, error-prone, boring work actually live?
- **The road:** what would the self-service, batteries-included version look like? What's the one command / one form / one template that replaces the manual steps?
- **Why they'd choose it (not why they'd be told to):** name the concrete way the road beats DIY — faster, safer by default, fewer decisions, better failure modes. If you can't name a real advantage beyond "it's standard," that's a signal the road isn't ready yet — say so honestly in this section rather than papering over it.
- **The one thing that stays a rule, if any:** is there a genuinely non-negotiable piece here (a security control, a compliance requirement)? Name it explicitly and separately from the road, so it's clear the rest is earned adoption, not policy.

Keep it to one page. The discipline is in being honest about section three — if you're reaching for "because it's the standard" as your reason, you've written a cage pitch wearing a road's clothing.

## Pitfalls

- **Calling a mandate a paved road.** The tell is a merge-blocking check that exists before the road has actually won voluntary adopters. If the enforcement showed up before the adoption did, you built a gate.
- **Building the road for the platform team's convenience, not the user's.** A template that's easy for the platform team to maintain but forces the consuming team through five confusing prompts and a 20-minute wait isn't a road yet — it's a work-shifting exercise. The road needs to be the *fastest* option for the person on the road, not just the most centrally managed.
- **Treating every hand-rolled deviation as a violation instead of a data point.** The team that skips your template did so for a reason. Punishing the deviation instead of investigating it trains people to hide their workarounds instead of surfacing them, which destroys your best source of "what's actually wrong with the road" feedback.
- **Skipping the "reserve mandates for the genuinely non-negotiable" step and mandating everything "to be safe."** Every rule you add for convenience rather than necessity dilutes the credibility of the rules that truly matter (security, compliance) and turns the whole platform into "the compliance team" in engineers' minds, which is exactly the reputation a paved road is meant to avoid.
- **Confusing "nobody complained" with "it's working."** Silence from a team that quietly maintains a shadow system looks identical, on a dashboard, to silence from a team that's happily on the road. Watching actual usage (not just the absence of complaints) is the only way to tell the difference — and it's the reason the next lesson's self-service mechanics and later the DX-metrics lesson both matter: they're how you turn "no news" into a real signal.
- **Assuming the road, once built, stays paved.** Infrastructure drifts, dependencies age, the "one command" quietly breaks on the new OS version nobody tested. A road that isn't maintained degrades back into a worse-than-DIY option, and adoption erodes quietly until someone asks why the metrics dipped.

## Terms used

- **Paved road / golden path** — the officially supported, well-maintained way of doing a common task, made deliberately better than the alternatives so engineers choose it voluntarily; used interchangeably in most platform-engineering writing.
- **Platform team** — in Team Topologies terms, a team type whose purpose is to reduce the cognitive load of stream-aligned teams by providing internal services, most healthily as a self-service capability rather than a gate or a full-service dependency.
- **Stream-aligned team** — a Team Topologies team type aligned to a single, continuous stream of business value (a product area, a user journey); the team the platform exists to serve.
- **X-as-a-Service (interaction mode)** — one of the three team interaction modes in Team Topologies; the platform team provides a capability the stream-aligned team consumes with minimal synchronous collaboration, like calling an API.
- **Cognitive load** — the total mental capacity a team must spend to get work done; Team Topologies treats minimizing extraneous (non-differentiating) cognitive load as a primary design goal for how teams are structured and supported.
- **Undifferentiated heavy lifting** — work that's necessary but not unique to any one team's problem (provisioning, wiring up logging, configuring a pipeline) — the category of work a paved road exists to absorb.
- **Compliance theater** — the appearance of adherence to a mandated process without the substance, typically produced by gates that are technically satisfied while the real work happens elsewhere (a shadow pipeline, a manual workaround).
- **Shadow system** — an unofficial, team-maintained alternative to a platform capability, built because the official one was slower, less flexible, or otherwise worse than DIY for that team's case.

## Going deeper

- *Team Topologies* by Matthew Skelton and Manuel Pais — the primary source for platform team, stream-aligned team, and the X-as-a-Service interaction mode referenced throughout this lesson; read it for the fuller argument about team boundaries and cognitive load that this lesson only summarizes.
- Netflix's public engineering writing on internal tooling and the "paved road" phrase itself is a good primary-source anchor for how the term entered common platform-engineering usage — worth a search if you want the concept in its original industry context rather than secondhand.
- The next lesson in this guide, "Self-service, not tickets," picks up directly where this one leaves off: once you've decided to build a road instead of a gate, the mechanics of making that road genuinely self-service (versus a paved road that still routes through a human approval queue) is its own discipline.

## Check yourself

1. What is the structural difference between a "paved road" and a "mandate" — not in tone, but in mechanism? What does a mandate require that a road doesn't?
2. A platform team notices low adoption of their new deployment template and responds by adding a merge-blocking check that fails builds not using it. Using this lesson's framing, what did they just convert their paved road into, and what signal did they just destroy?
3. Give an example of something that genuinely should be a non-negotiable rule rather than an optional road, and explain why treating it as "optional but recommended" would be the wrong call.
4. Why does Team Topologies' "X-as-a-Service" interaction mode matter to the paved-road argument specifically — what does it rule out as a platform team's default way of operating?
5. Your team skipped the platform's provisioning template and hand-rolled their own setup. According to this lesson's workflow, what's the right platform-team response, and what's the wrong one?

<details><summary>Answers</summary>

1. A mandate requires an enforcement mechanism (someone or something checks and blocks non-compliance), which is itself a synchronous dependency on the platform team. A road requires no enforcement — it only requires being better than the alternative, so adoption follows from self-interest rather than policing.
2. They converted it into a cage, and in doing so destroyed the adoption signal itself — instead of learning why teams weren't choosing the road (an honest, fixable data point), they now get compliance data that says nothing about whether the road is actually good, and likely pushes non-adopters into shadow systems that hide the real problem instead of surfacing it.
3. Something like a security baseline (e.g., mandatory secrets-scanning before deploy) or a legal/compliance requirement (e.g., data residency rules) — these carry consequences (breach, legal exposure) severe enough that "engineers will choose it if it's good enough" isn't an acceptable risk model; the cost of a single non-adopter is too high to leave to voluntary uptake.
4. X-as-a-Service rules out the platform team operating as a "collaboration" or "facilitating" partner by default — i.e., it rules out a model where teams need ongoing synchronous back-and-forth (or worse, a review/approval gate) with the platform team to get their work done. The default should be a self-service capability you pull from, not a relationship you have to maintain.
5. Right response: treat it as a data point — find out why (a real gap in the road, or a real edge case the road doesn't cover) and feed that into improving the road. Wrong response: treat it as a discipline violation and respond by adding an enforcement gate to prevent the deviation.

</details>

## TL;DR

- A paved road is chosen because it's better; a cage is enforced because it's mandated — the mechanism, not the tone, is the whole difference.
- Team Topologies frames the platform team's job as reducing stream-aligned teams' cognitive load, ideally via an X-as-a-Service interaction mode: self-service, minimal synchronous collaboration.
- Roads scale without added enforcement headcount; cages require permanent active policing and generate shadow systems and compliance theater.
- Low adoption of a paved road is diagnostic information about the road, not a discipline problem to be solved with a gate.
- Build the road to be genuinely better (faster, safer by default, fewer decisions) — "it's the standard" is not a real reason to choose it.
- Ship to one real, moderately skeptical team first; watch actual usage, not survey sentiment, as your leading signal.
- Instrument deviations from the road instead of blocking them — visibility beats punishment for learning why people left.
- Reserve mandates explicitly for the genuinely non-negotiable (security, compliance) and name them separately from the road, so the road's optionality stays credible.
- A road that isn't actively maintained degrades back into worse-than-DIY and quietly loses adoption.
- This lesson sets up the next one ("Self-service, not tickets"): a road that still routes through a human approval queue isn't fully paved yet.
