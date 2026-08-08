# Leading the Assessment — and the Honest Narrative

> Assemble the whole climb into a security-assessment writeup with a risk sign-off, then produce the interview artifact: a first-person "I owned X" STAR narrative grounded in the real system, WITH an honest map of what you have NOT led and how you'd attack their system.

**Tier:** Master · **Lesson handle:** leading-the-assessment-and-the-narrative

## Intuition

You've spent nine rungs doing the work. You picked a real system and inventoried it. You drew its trust flows. You threat-modeled it. You found where it's exposed to injection. You mapped its tool permissions against least privilege. You shipped one real guardrail. You built an eval harness to keep that guardrail honest under repetition. You audited its data leakage and its supply chain. You specified how you'd watch it at runtime and what you'd do the night it breaks. Nine documents sit on disk. None of them, alone, is the payoff.

Think about what a building inspector does at the end of a real inspection. They don't hand the homeowner nine separate Post-it notes — one for the foundation, one for the wiring, one for the roof. They assemble a report: here's what I checked, here's what I found, here's what's fine, here's what needs work before you'd want to live here, and here's my signature on the bottom saying I stand behind this assessment as of today, knowing tomorrow could reveal something I missed. That signature is the whole point. It's not a claim of perfection. It's a professional saying "I looked carefully, here's the truth as I found it, and here's what I'm still worried about."

This rung is that signature. You take the nine artifacts and you write the report a competent, honest engineer writes when they're asked to own the security posture of a system they actually built. Then — and this is the part most engineers flinch at — you take that same material and you turn it into the sentence you'll say out loud in an interview chair. Not a résumé bullet. Not a buzzword salad. A specific story about a specific decision, told the way you'd tell a war story to a colleague you respect: what happened, what you chose, what it cost, and — the part that makes it credible instead of a brag — what you did NOT do, stated plainly, before anyone can catch you overselling it.

Here's the analogy that should stick: a rookie pilot who claims flight hours they don't have gets caught in the first five minutes of a real cockpit conversation, because a real pilot asks about weather minimums and crosswind landings and the story falls apart. A pilot with 40 honest hours who says "I've flown 40 hours, mostly calm-weather cross-country, I have not landed in a crosswind above 15 knots, here's how I'd approach one" is instantly more trustworthy than the one who claims 400. Security interviews work the same way. The tell isn't the size of the claim — it's whether the claim survives one follow-up question. This rung is where you make sure yours does, by building it entirely out of things that actually happened.

## What's actually happening

Two separate cognitive moves are bundled into this rung, and it helps to see them as distinct even though they use the same raw material.

**Move one: assembly and sign-off.** This is documentation work, and it's less about generating new content than about compression and honesty. You have nine artifacts, each written at a different altitude — some are diagrams, some are tables, some are code plus a trade-off note, some are prose specs. The assessment writeup takes all of it and re-presents it at ONE consistent altitude: the altitude of someone who's going to read this in fifteen minutes and needs to know (a) what was examined, (b) what was found, (c) what was done about it, and (d) what's still true and unresolved. The sign-off at the end is the hardest sentence to write honestly, because the instinct on any assessment — security, code review, home inspection — is to end on reassurance. "Overall the system is secure." Resist that sentence. It's not falsifiable, and a security-literate reader distrusts it on sight, the same way you'd distrust a mechanic who says "yeah, it's basically fine" without listing what he actually checked. The honest sign-off names residual risk specifically: this attack surface is contained by a human gate, not by anything structural, so a distracted or rushed reviewer is still a real weak point. This token scope is real but only covers this one credential; a different credential in the same system might not have equivalent scoping. That's not weakness — that's what a signature backed by actual understanding looks like, and it's the single biggest signal of seniority in the whole document.

**Move two: translation into an interview narrative.** This is a different skill entirely — it's storytelling, but storytelling with zero slack in it. The STAR structure (Situation, Task, Action, Result) is old and well-worn for a reason: it forces you to ground a claim in a specific moment rather than a general capability. "I care about security" is a trait claim, unfalsifiable, worthless in an interview. "Shellphone submits job applications on my behalf while I'm not watching it — I decided that no application could leave the system without a human explicitly approving it first, even though that adds friction and slows the whole pipeline down, because the cost of an autonomous agent submitting a bad or unwanted application unsupervised was worse than the cost of friction" is a Situation-Task-Action-Result unit. It's checkable. It invites a follow-up question, and you want it to, because you can answer the follow-up truthfully.

The part of this move that most people get wrong is treating the narrative as a highlight reel — lead with the win, stop talking. The stronger shape, and the one this ladder insists on, has three parts instead of one: the owned decision (the STAR story), an explicit "here's what I have NOT led" statement, and a live pivot to "here's how I'd attack your system." The middle part feels counterintuitive to include voluntarily — why hand the interviewer ammunition? Because the alternative is worse: if you don't name your own boundary, the interviewer has to probe for it, and probing feels adversarial and makes you look like you're hiding something even when you're not. Naming it yourself, cleanly, before they ask, reframes the entire conversation. It says: I know exactly where my knowledge ends, which means everything on the other side of that line is trustworthy. A candidate who can say "I have not run a formal red-team engagement, I have not owned a compliance audit, I have not had 'security' in a job title" and then immediately follow it with a sharp, specific decision they DID own reads as senior. A candidate who dodges the question, or who inflates "I turned on OAuth scopes" into "I led our threat-modeling program," reads as either junior or dishonest, and both are fatal in a security conversation specifically, because the whole discipline is about knowing what you don't know.

The final piece — attacking their system — is the move that actually differentiates you in real time, live, in the room. Everything up to that point is prepared material; this is improvisation built on a skill you've now practiced nine times. When an interviewer describes their system (even in passing — "we have an agent that reads support tickets and drafts responses"), you now have a reflex: where does untrusted text enter that agent's context? A support ticket, written by a customer, is exactly the kind of ingress point you spent Rung 4 learning to spot. You can say, out loud, in the moment: "So a support ticket is text a customer controls — if your agent reads ticket content into its context and also has a tool to, say, apply account credits or send emails, that's a plausible indirect-injection path worth checking: could a crafted ticket body get the agent to take an action it shouldn't?" That's not memorized. That's the trust-flow-diagramming reflex from Rung 2 and the confused-deputy reflex from Rung 4, running live on new input. It is, by a wide margin, the most convincing thing you can do in the room, because reciting a corpus of adversarial cases you already have is training your own tools onto a new problem. Nobody can front that; you either have the reflex or you don't.

## The workflow (copy this)

This is the assembly-and-narrative process. Run it once, fully, on your chosen system.

**Step 1 — Lay all nine artifacts side by side.**
Pull up (or print, or open in nine tabs): system-inventory.md, trust-flow.md, threat-model.md, injection-exposure.md, tool-permissions.md, guardrail.md, eval-harness results, leakage-and-supply-chain-audit.md, monitoring-and-runbook.md. Don't summarize yet — just confirm each one actually says something true and specific about your system. If any of them is thin or generic, that's a signal to go back and strengthen it before you build on top of it; the assessment can only be as honest as its weakest input.

**Step 2 — Write the assessment's skeleton first, content second.**
```
# Security Assessment: <System Name>
## Executive Summary (3-5 sentences: what was assessed, top findings, overall posture)
## Scope
## System Overview (condensed from L01/L02)
## Threat Model Summary (condensed from L03/L04)
## Access Control & Least Privilege (condensed from L05)
## Controls Implemented (condensed from L06/L07 — the guardrail + its measured effectiveness)
## Data Handling & Supply Chain (condensed from L08)
## Monitoring & Incident Readiness (condensed from L09)
## Risk Sign-Off
```
Filling the skeleton with condensed pointers back to the source artifact (rather than copy-pasting whole tables) keeps the assessment readable in one sitting — fifteen minutes, not ninety.

**Step 3 — Write the Risk Sign-Off last, and write it twice.**
First draft: write the reassuring version you're tempted to write. Second draft: cross out every unfalsifiable phrase ("robust," "comprehensive," "industry-standard," "secure by design") and replace each with a specific, checkable statement plus the residual risk it leaves. "The decline gate blocks unreviewed actions" becomes "The decline gate blocks unreviewed actions, but its effectiveness depends entirely on a human actually reading the proposal before approving — a rushed or fatigued reviewer is a real bypass path this system does not structurally prevent." Keep only the second draft.

**Step 4 — Extract the ONE decision for the STAR narrative.**
Scan the nine artifacts for the single most concrete, most personally-owned decision — not the biggest-sounding one, the most OWNED one. A decision you can describe by naming the alternative you rejected and why. Candidates from Ben's real systems: the decline gate design on Shellphone (why human-in-the-loop instead of an automated policy check), the mindex PAT scoping (why workspace-handle scoping instead of a single all-access token), a doxy.me data-boundary call (what stayed out of a log or a prompt, and why). Pick one. Resist the urge to list three — one, told fully, beats three, told thinly.

**Step 5 — Write the STAR narrative in first person, spoken-word register.**
Situation (1-2 sentences: what the system does, who it's for). Task (1-2 sentences: what needed deciding, and why it mattered). Action (2-4 sentences: what you chose, and — critically — what you chose NOT to do and why; a decision without a rejected alternative isn't a decision, it's a default). Result (1-2 sentences: what's true now, stated honestly — including if the "result" is just "it hasn't been tested by a real attacker yet," which is a fine, honest result). Read it out loud. If any sentence uses a term you couldn't define under a follow-up question, cut it.

**Step 6 — Write the "what I have NOT led" paragraph, unhedged.**
One direct paragraph. No "however I do have..." qualifier tacked onto the end — that undercuts the honesty move you're making. State the boundary cleanly: no formal security-lead title, no compliance-audit ownership, no red-team engagement led, whatever is actually true for you. Let it stand alone. The STAR story you just wrote is the thing that answers "so what DO you bring," and it doesn't need this paragraph's help.

**Step 7 — Build the "how I'd attack your system" framework as a live reflex, not a script.**
Don't write out a canned attack against a hypothetical system — you don't know their system yet. Instead, write yourself a three-question checklist you can run silently the moment an interviewer describes any system: (1) Where does text the system didn't author enter its context — a document, a ticket, a scraped page, a tool response? (2) What can the system DO with that context — which of those actions would be bad in an attacker's hands? (3) What currently stands between (1) and (2) — anything, or nothing? That's the whole framework. It's the trust-flow-plus-confused-deputy reflex from Rungs 2 and 4, compressed into three questions you can run on anything, live, out loud.

**Step 8 — Rehearse both documents against a skeptical read.**
Read the assessment sign-off and ask: would a security-literate reader believe this, or does any sentence oversell? Read the STAR narrative and ask: does every clause survive "and how do you know that?" If a sentence wobbles under that question, it's not ready — cut it or soften it to what's actually true.

## Produce the artifact

Operate on the one real shipped system you've been building this ladder around. Two files, assembled honestly from everything above.

**security-assessment.md** — the assembled writeup:

```markdown
# Security Assessment: [Ben: confirm system name — e.g. "Shellphone / questboard"]

## Executive Summary
[Ben: 3-5 sentences condensing what was assessed and the top 2-3 findings, drawn
from your actual L01-L09 artifacts. Do not write this until those artifacts exist —
this section is a compression of real findings, not a projection of hoped-for ones.]

## Scope
System assessed: [Ben: confirm — Shellphone/questboard, or another chosen system]
Components in scope: [Ben: pull directly from L01 system-inventory.md]
Out of scope: [Ben: name what this assessment deliberately did not cover]

## System Overview
[Ben: condense L01 inventory + L02 trust-flow diagram into 1-2 paragraphs —
assets, AI/agent components, ingress/egress points]

## Threat Model Summary
[Ben: condense L03 threat-model.md + L04 injection-exposure.md — top-ranked
threats, and the honest injection-exposure rating]

## Access Control & Least Privilege
[Ben: condense L05 tool-permissions.md — tools, scopes, blast radius, and
where the decline gate / token scoping actually sits as a containment control]

## Controls Implemented
[Ben: condense L06 guardrail.md + L07 eval-harness results — the ONE real
guardrail shipped, its fail-closed behavior, its trade-off, and its measured
catch-rate with confidence from the eval harness. Use the real number from
your eval run, or [Ben: confirm the real catch-rate from the eval harness run]
if not yet executed.]

## Data Handling & Supply Chain
[Ben: condense L08 leakage-and-supply-chain-audit.md — sensitive-data egress
paths and provenance/poisoning ratings]

## Monitoring & Incident Readiness
[Ben: condense L09 monitoring-and-runbook.md — telemetry, alarm signals,
and the incident runbook]

## Risk Sign-Off
Assessed by: Ben Strumeyer, [Ben: confirm date]
This assessment reflects the system as of the date above. The following
residual risks are known and accepted, not resolved:
- [Ben: name at least one real, specific residual risk — e.g. "the decline
  gate's effectiveness depends on human attentiveness at review time and is
  not independently verified by a second control"]
- [Ben: name a second, if one exists]
This is not a claim that the system is free of vulnerabilities. It is a
record of what was examined, what was found, and what remains open.
```

**interview-narrative.md** — the STAR story plus the two honesty moves:

```markdown
# Interview Narrative: Security Ownership on [Ben: confirm system name]

## The story (STAR)

**Situation:** [Ben: 1-2 sentences — what the system does and who it's for.
E.g. "Shellphone is a job-application connector I built — a phone-facing
front end talks over a Cloudflare tunnel to a backend that runs Claude
child agents through one or more MCP servers to find and prepare job
applications."]

**Task:** [Ben: 1-2 sentences — what needed deciding, and why. E.g. "The
agents can take real-world actions — including submitting an application
on my behalf — so I had to decide how much autonomy to give them."]

**Action:** [Ben: 2-4 sentences naming the actual decision AND the
alternative you rejected. E.g. "I chose not to let any agent-proposed
action execute automatically, no matter how confident the agent was.
Instead I built a decline gate: every proposed action surfaces to me and
I have to approve it before anything runs. I rejected a policy-based
auto-approval model — rules like 'auto-submit if the match score is above
X' — because [Ben: confirm the real reasoning: e.g. false-positive risk on
irreversible actions, or trust in the model's own confidence estimate]."]

**Result:** [Ben: 1-2 sentences, stated honestly. If it hasn't been
attacked or measured yet, say so. E.g. "Every application currently sent
by the system has been through my explicit approval. [Ben: confirm — has
this gate ever actually caught a bad proposed action? If yes, say what
happened in one sentence. If unknown/never observed, say that honestly
rather than implying it has."]

## What I have NOT led

[Ben: one unhedged paragraph. E.g. "I have not held a formally titled
security-lead or threat-model-owner role on a production system. I have
not run a red-team engagement against a system in production, and I have
not owned a compliance audit (HIPAA, SOC 2, or otherwise). What I have is
hands-on ownership of specific security-relevant decisions on systems I
built and shipped myself — the decline gate above, the workspace-scoped
access token in a separate tool I use daily, and data-boundary calls in
a regulated (HIPAA) product I work on professionally, [Ben: confirm which
specific doxy.me decision, if you want to reference it here]."]

## How I'd attack your system

I don't have a canned answer for this because it depends on what you
describe — but here's the framework I actually run, live, on anything I hear:

1. **Where does text your system didn't author enter its context?**
   A document, a support ticket, a scraped page, a tool or API response —
   anything the model reads that a person outside your team could
   influence.
2. **What can the system DO with that context?** Which of its actions —
   sending something, submitting something, calling another tool, writing
   to a record — would be bad in the hands of whoever controls that text?
3. **What currently stands between (1) and (2)?** A human review step? A
   scoped credential that can't reach the sensitive action regardless of
   what the model outputs? Nothing yet?

[Ben: optionally add one or two lines showing this framework applied live
to something the interviewer described earlier in the conversation, if
that happened during prep or a mock interview — keep it real, not
hypothetical.]
```

The bracketed placeholders are not filler to delete later without thought — they're the boundary of what's actually known right now. Filling one in with a fabricated number or an invented outcome defeats the entire purpose of this rung. If the real answer is "I don't know, I never measured that," the honest move is to write that sentence into the document, not to make up a plausible-sounding statistic. A placeholder left visible in a rehearsal draft is a prompt to go find the real answer — from your own memory, from the actual code, from the actual eval run — not a prompt to invent one.

## Pitfalls

**Ending the sign-off on reassurance instead of residual risk.** "Overall, the system's security posture is strong" is the sentence a nervous first-year writes because it feels like a satisfying conclusion. It's also the sentence that costs you credibility the instant a security-literate reader asks "strong compared to what, measured how?" End on the specific unresolved risk instead. It reads as more confident, not less, because it proves you actually looked.

**Turning a side-effect into a titled program.** OAuth scopes existing on an MCP server is a real, honest, small fact. "I ran a comprehensive access-control review" is not the same fact — it's the same fact wearing a suit it didn't earn. The honesty rail here is absolute: describe what you actually did, in the words that actually fit its size. A scoped token is a scoped token. It's still a genuinely good answer; it doesn't need inflation to land.

**Choosing the biggest-sounding decision instead of the most-owned one.** The temptation is to lead with whichever artifact sounds most impressive on paper — usually the threat model, because it has the most rows. But a threat model you wrote by walking a diagram is knowledge, not ownership. The decline gate, which you actually built, argued for, and now live with the friction of, is ownership. Pick the thing you can defend under "why did you build it that way and not the obvious simpler way," because that question is coming.

**Writing the "what I have not led" paragraph with a hedge at the end.** "I haven't led a formal security program, but I've basically been doing that work anyway" quietly retracts the honesty you just offered. Say the boundary, then stop. Let the STAR story — told separately — do the work of showing what you do bring. Don't make the honesty paragraph defend itself.

**Treating "how I'd attack your system" as a memorized script.** If you walk in with a pre-written paragraph about SQL injection or a canned RAG-poisoning example and deliver it regardless of what the interviewer actually described, it reads as recitation, and a sharp interviewer will notice the mismatch between their system and your answer within one sentence. The three-question framework in Step 7 exists so you have a reflex, not a script — practice running it on random systems (a friend's app, a product you use, a system described in a job posting) until it's fast enough to do live.

**Fabricating the "Result" in the STAR story because the honest result is undramatic.** If the decline gate has never actually caught a bad proposed action, the honest result is "it hasn't been tested by a real failure yet — its value so far is that every submitted application has had a human's eyes on it first." That is a complete, credible result. Inventing a dramatic near-miss to make the story land better is exactly the fabrication this whole ladder exists to prevent, and it's also unnecessary — the undramatic honest version is already a good answer.

**Letting the assessment sprawl past a fifteen-minute read.** Nine source artifacts contain a lot of detail; the assessment's job is to compress, not transclude. If a section balloons past what you'd comfortably read aloud in two minutes, it's still a source artifact, not yet an assessment section. Cut to the finding and the pointer; leave the depth in the L01-L09 files where it belongs.

**Treating this rung as optional polish after "the real work" of L01-L09.** It isn't polish — it's the only rung whose output another human being (an interviewer, a hiring manager, a teammate reading the assessment before a launch) will actually read. Nine rungs of rigorous, honest analysis that never gets assembled and told is nine rungs of private homework. This rung is where the climb becomes legible to someone else.

## Terms used

**STAR** — Situation-Task-Action-Result, the interview-answer structure. Here it frames a first-person "I owned this decision" narrative grounded in a real shipped system, not a hypothetical or academic one.

**Residual risk** — the risk that remains after controls are applied. A mature security sign-off names it honestly and accepts it as a stated trade-off rather than claiming the system is fully secured.

**Risk sign-off** — the closing statement of a security assessment: who assessed it, as of when, and what's still known to be exposed. The professional signature that makes the rest of the document trustworthy.

**Decline gate** — Shellphone's human-in-the-loop control: the agent proposes an action and a human reviews and can decline it before anything executes. The load-bearing decision in the worked STAR example above.

**Personal Access Token (PAT)** — mindex's scoped credential, granted specific workspace handles and structurally unable to reach others. A second candidate decision for the "owned decision" slot in the narrative.

**Confused deputy** — a program with legitimate authority tricked into using that authority on an attacker's behalf. The concept underneath the "how I'd attack your system" framework's second question (what can the system DO with untrusted context).

**Trust-flow diagram** — the L02 artifact this rung's live-attack reflex is built on: mark where untrusted text enters, mark where output becomes action, ask what sits between the two.

**Indirect injection** — attacker instructions hidden in content a model reads later (a ticket, a document, a tool response) and acts on. The mechanism behind the "where does text your system didn't author enter its context" question.

## Going deeper

This lesson is the capstone — it has no rung above it, only the nine below it, which are the actual substance this rung compresses and tells. If any section of the assembled assessment feels thin when you sit down to write it, that's a signal to strengthen the corresponding rung's artifact rather than paper over the gap in the assessment prose:

- Thin threat model or injection exposure → revisit [Threat-Modeling an LLM/Agent System](./L03-threat-modeling-llm-agents.md) and [Prompt Injection, Direct and Indirect](./L04-prompt-injection-direct-and-indirect.md).
- Thin access-control section → revisit [Agent Tool-Use Abuse & Least Privilege](./L05-tool-use-abuse-and-least-privilege.md).
- No measured guardrail effectiveness → revisit [Designing & Shipping a Guardrail](./L06-designing-and-shipping-a-guardrail.md) and [Red-Teaming & Evals as the Real Test Suite](./L07-red-teaming-and-evals-as-test-suite.md).
- Thin data-handling or supply-chain section → revisit [Data/PII Leakage & the AI Supply Chain](./L08-data-leakage-and-the-ai-supply-chain.md).
- No incident runbook → revisit [Runtime Monitoring, Observability & Incident Response for AI](./L09-runtime-monitoring-and-incident-response.md).

For the rubric this ladder is scored against, see [../rubric.md](../rubric.md). For the plain-English walk through every rung's reasoning, see [../concepts.md](../concepts.md). For every term used across the climb in one place, see [../dictionary.md](../dictionary.md).

Once both artifacts exist and survive a skeptical read, the last useful step is not more writing — it's saying the narrative out loud, unscripted, to another person, and letting them ask the follow-up questions a real interviewer would ask. The document proves you did the work. The spoken version, held up under a real follow-up, proves you understand it.
