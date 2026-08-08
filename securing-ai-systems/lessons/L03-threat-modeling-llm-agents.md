# Threat-Modeling an LLM/Agent System

> Adapt STRIDE, then bolt on the AI-native threats — prompt injection, tool abuse, data exfiltration — to produce a real threat model of your chosen system.

**Tier:** Novice · **Lesson handle:** threat-modeling-llm-agents

## Intuition

Picture a building inspector walking a building that has just had a new kind of door installed — a door that opens itself whenever it hears something that sounds like a valid key, even if the "key" is actually a stranger reading the correct words off a sticky note taped to the doorframe. The inspector doesn't throw out the building inspection checklist because of this weird door. Fire exits, load-bearing walls, electrical panels — all of that still matters, still gets checked the old way. But the inspector adds a new line item specifically for the self-opening door, because nothing in the old checklist was written with "the door listens to whoever's nearest and can't tell the owner's voice from a recording" in mind.

That's this lesson. STRIDE — the classic six-category threat-modeling checklist security engineers have used for two decades — is the inspection checklist, and it still does real work on an AI system: you still worry about spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege, because agents run on servers, servers have logs, logs can be tampered with, and none of that changed. But STRIDE was written for a world where the thing reading input was a parser with a fixed grammar, not a language model that treats every token as a candidate instruction. It has no line item for "the door opens for the sticky note." That line item is what you're building in this lesson: the AI-native threats — prompt injection, tool/agency abuse, context poisoning, model-mediated data exfiltration — that STRIDE's authors literally could not have anticipated, layered on top of STRIDE rather than replacing it. And then, because a threat model that's just a pile of scary-sounding rows isn't useful, you rank what you found — because a threat that lets an attacker make your agent say something embarrassing is a paper cut, and a threat that lets an attacker make your agent submit a real action through a real credential is the building actually on fire.

## What's actually happening

Let's be precise about what a threat model even is, because the term gets thrown around loosely. A threat model is not a vulnerability scan (that's "what's currently broken") and it's not a penetration test (that's "can I actually break in right now"). A threat model is a structured *enumeration of what could plausibly go wrong*, done before or alongside the system existing, so that you can prioritize which risks are worth designing controls for. It is fundamentally a thinking exercise that produces a document, and the document's value comes entirely from how honestly and specifically it maps to the real system — a generic threat model copy-pasted from a blog post is worth nothing, because it isn't tied to *your* trust-flow crossings.

**Why start from STRIDE at all, if it has blind spots?** Because STRIDE is a proven decomposition of "ways a system can be attacked" into six orthogonal categories, and orthogonal categories are what keep you from missing things. Without a checklist, humans threat-model by free-associating scary scenarios, and free association is biased toward whatever attack you read about most recently (right now, that's prompt injection — so everyone's threat model is 80% injection scenarios and 20% everything else, which is exactly backwards for most systems). STRIDE forces you to also ask "could someone impersonate a legitimate caller here" and "could someone deny this data ever arrived" and "could someone flood this until it falls over" — questions that have nothing to do with the model and everything to do with the plumbing around it. Let's walk each STRIDE letter and translate it into AI-system terms:

- **Spoofing** — an attacker impersonates a legitimate identity. In an agent system: could someone spoof the identity of the user the agent is acting on behalf of? Could someone spoof being an authorized MCP client and get a token issued to them? Could a compromised child agent spoof being the parent that's supposed to have oversight? This is mostly classical auth-and-identity thinking, unchanged by AI.
- **Tampering** — an attacker modifies data or code in flight or at rest. In an agent system: could someone tamper with the system prompt file on disk? Tamper with a cached RAG index? Tamper with the config that defines which tools an agent may call? Also mostly classical, though note the AI-native cousin (context poisoning, below) is a *specialized* form of tampering that deserves its own row because the mechanism is so different.
- **Repudiation** — an actor denies having done something, and you can't prove otherwise. In an agent system: if an agent takes an action, can you prove *why* — what input caused it? Stochastic systems make repudiation defense harder than in deterministic ones, because "the model just did that, I can't fully explain the exact causal chain" is a genuinely weaker answer than a deterministic stack trace. Logging the full context an agent acted on is your repudiation defense.
- **Information disclosure** — data reaches someone who shouldn't see it. In an agent system: could the model be induced to reveal its system prompt (which may contain secrets or business logic)? Could it reveal one user's data to another user's session? Could a RAG retrieval leak a document outside its intended access scope? This category overlaps heavily with the AI-native "data exfiltration" threat below, but classical information disclosure (e.g., a misconfigured database the agent's tool queries) still belongs here too.
- **Denial of service** — the system becomes unavailable or unusably degraded. In an agent system: could an attacker drive up token usage until the system is throttled or the bill is unpayable (a cost-based DoS, sometimes called denial-of-wallet)? Could a crafted input send an agent into a loop?
- **Elevation of privilege** — an actor gains capabilities beyond what they were granted. In an agent system: could an attacker, through the model, get access to a tool or a scope the *user* wasn't supposed to have? This is where prompt injection and tool abuse most often *cash out* — injection is the entry, elevation of privilege is often the actual damage.

Now the AI-native additions, the ones STRIDE has no box for:

**Prompt injection** is attacker-controlled text steering the model's behavior, because the model architecturally cannot distinguish "instructions from my operator" from "a sentence that happens to look like an instruction, sitting in some data I'm reading." This is not a bug that will be patched; it is close to a structural property of how current LLMs process a flat token stream. You already inventoried where this can enter (L02's ingress points) — this lesson asks, for each entry, "and if it happened, what's the specific bad outcome?"

**Tool / agency abuse** is what happens after a successful injection (or a legitimately-issued-but-poorly-scoped instruction) when the model has real capabilities to spend. An LLM that can only produce text is annoying to attack; an LLM wired to tools that can send emails, submit forms, write files, or call APIs is dangerous to attack, because the injected text doesn't just make the model say something wrong — it makes the model *do* something wrong, using YOUR credentials.

**Context / data poisoning** is tampering aimed specifically at the corpus of trusted content the model reads from later — a RAG index, a cached tool response, a shared memory store. It's distinguished from generic prompt injection because the payload isn't delivered in the moment; it's planted in advance, in something the system will trust *by default* precisely because it came from an internal, "already vetted" source. A poisoned RAG document is scarier than a suspicious chat message because nobody's watching the RAG index for injected sentences the way they'd watch a user's raw input.

**Model-mediated data exfiltration** is the model being coaxed — by an injected instruction, a jailbreak, or just an overly broad system prompt — into emitting data it had legitimate access to but shouldn't disclose in this context: a system prompt containing a secret, a snippet of another user's document that ended up in a shared context window, or PII pulled from a tool result. What makes this AI-native rather than classical information disclosure is the *mechanism*: the leak doesn't come from a bug in access control, it comes from the model choosing, under adversarial pressure, to say something it technically "knew."

**The method, mechanically:** you already have a trust-flow diagram from L02 with ingress points (where untrusted text enters) and egress points (where model output becomes a privileged action) marked. Threat-modeling is the act of walking every one of those marked crossings and asking, for each: what STRIDE category applies here, and separately, does prompt injection / tool abuse / poisoning / exfiltration apply here? You are not inventing new crossings — you're taking a crossing you already found and asking "and specifically, what goes wrong at this exact point?" This is why L02's diagram is a prerequisite, not busywork: a threat model built without first mapping the crossings degenerates into a generic listicle of "AI risks" that isn't tied to anything real about your system.

**Ranking is not optional.** A threat model with fifteen untied-for-first rows is not more rigorous than one with three ranked rows — it's less useful, because it gives a reader (or an interviewer) no signal about where to spend limited attention. Rank on two axes: likelihood (how plausible is it that this specific crossing gets hit, given who can reach it and how) and blast radius (if it happens, how bad — a rude sentence, a data leak, an unauthorized real-world action, money spent). A threat that's both likely and high-blast-radius goes first. A threat that's theoretically possible but requires an attacker who already has more access than the threat would grant them is real but low priority — name it, don't over-weight it.

## The workflow (copy this)

This is a mechanical pass you can run on any AI/agent system. Bring your L02 trust-flow diagram.

**Step 1 — List every marked crossing from your L02 diagram.**
Write each ingress point (where untrusted/external text enters the model's context) and each egress point (where model output becomes a privileged action) as its own row-seed. Don't skip ones that "seem fine" — the point of the exercise is to make that judgment explicit and defensible, not assumed.

**Step 2 — For each crossing, run the six STRIDE questions.**
For every crossing, ask and jot short answers:
- Spoofing: could someone impersonate a legitimate identity at this point?
- Tampering: could the data or config involved here be modified by someone who shouldn't be able to?
- Repudiation: if something bad happened via this crossing, could you prove what happened and why?
- Information disclosure: could data reach someone unauthorized through this crossing?
- Denial of service: could this crossing be used to degrade or exhaust the system?
- Elevation of privilege: could this crossing let someone act with more authority than they should have?
Most crossings will get a real answer on only two or three of the six — that's expected, write "n/a — no plausible mechanism" for the rest rather than skipping silently, so the gap is a decision, not an omission.

**Step 3 — For each *ingress* crossing, ask the AI-native injection/poisoning questions.**
- Direct injection: if a user (or whoever controls this input) types adversarial text here, what's the worst plausible instruction they could smuggle in?
- Indirect injection / poisoning: is this content something the system reads *automatically*, without the immediate author's typing being scrutinized (a scraped page, a tool result, a RAG document, an MCP resource)? If so, an attacker who controls that upstream content — not the user — is your threat actor. Name them specifically ("whoever posts the job listing," "whoever controls the third-party API's response body").

**Step 4 — For each *egress* crossing, ask the tool-abuse and exfiltration questions.**
- Tool/agency abuse: if the model were fully compromised (assume the worst — an attacker has complete control of what the model outputs at this point), what is the worst action it could trigger through this crossing? Name the actual tool/API/credential involved, not "an action."
- Data exfiltration: does this crossing carry model output that could contain sensitive data the model had access to upstream (secrets in a system prompt, another user's data, PII/PHI)? If yes, what's the sensitive data's blast radius if it leaks?

**Step 5 — Write each answered question as one threat-model row.**
A row is: a short threat name, its category (a STRIDE letter or one of Injection/Poisoning/Tool-Abuse/Exfiltration), the specific crossing it targets (referencing the L02 diagram by name), a plain-English one-sentence description of the concrete failure, a likelihood rating, and a blast-radius rating. Don't write a row you can't tie to a specific crossing — "the model could be jailbroken" is not a row; "a crafted job-listing description read by the scraping agent could instruct it to submit an application without user review" is a row.

**Step 6 — Rate likelihood and blast radius, each on a simple 3-point scale.**
Likelihood: Low (requires an attacker who already has significant access, or a highly specific/unlikely input) / Medium (plausible with moderate attacker effort, no special access needed) / High (trivially reachable by anyone who can produce ordinary input at that ingress point). Blast radius: Low (cosmetic — wrong text, no real-world effect) / Medium (data exposure or wasted resources, contained) / High (unauthorized real-world action, sensitive data leak, or the human-in-the-loop control being the only thing standing between the threat and real damage).

**Step 7 — Sort the table by (likelihood × blast radius) descending, highest-priority threat first.**
Where the two scales disagree (a High-likelihood/Low-blast-radius threat vs. a Low-likelihood/High-blast-radius one), use judgment and say so in a one-line note — don't hide the tie-break behind a fake precise score. This is the artifact.

**Step 8 — Sanity-check: does the top row survive a skeptic's "so what"?**
Read your #1 threat out loud as if an interviewer just asked "walk me through your top risk." If the honest answer is "well, it's mostly theoretical, we'd need three unlikely things to line up," it's not actually your top row — re-sort. The goal is a table you'd defend under questioning, not one that looks maximally alarming.

## Produce the artifact

Open your L02 `trust-flow.md` for your chosen system and work through the eight-step pass above on it, by hand, right now. If you haven't picked a system yet, go back to L01 — this rung assumes L01's inventory and L02's diagram already exist.

If your chosen system is **Shellphone/questboard**, here is the shape the exercise takes (work through it for real, don't just read this as a finished answer — fill in what you actually know and mark what you don't):

- Crossing: job-listing text scraped from a target site → read by a Claude child agent tasked with evaluating/applying. *Threat:* indirect prompt injection — a malicious or compromised job posting contains text instructing the agent to submit the application immediately, to misrepresent Ben's qualifications, or to exfiltrate data about other pending applications. *Category:* Injection (Elevation of Privilege as the cash-out). *Likelihood:* [Ben: confirm — how much of the scraped content is free-text vs. structured fields? Free-text raises likelihood]. *Blast radius:* Medium-to-High in theory (an unauthorized submission), but note the decline gate sits at the egress crossing right after this — the actual realized blast radius depends on whether the decline gate covers this specific action path. That dependency is itself worth a row.
- Crossing: MCP tool call (submit application / any write action) → executed against a real job board. *Threat:* tool abuse — if the agent's output at this point is attacker-influenced, it could trigger a submission the human never approved. *Category:* Elevation of Privilege / Tool Abuse. *Likelihood:* Low, *conditional on the decline gate functioning as designed* — this is the row that most directly tests whether the decline gate is real containment or just a UI suggestion. [Ben: confirm — does the decline gate cover 100% of write-capable MCP tool calls, or only some? That answer changes this row's likelihood rating materially.]
- Crossing: phone-facing connector (apply.shellphone.net) over the Cloudflare tunnel, OAuth-authenticated. *Threat:* spoofing — could someone obtain or replay an OAuth token and act as Ben's phone client? *Category:* Spoofing / Elevation of Privilege. *Likelihood/blast radius:* [Ben: confirm token lifetime, revocation path, and whether the tunnel + OAuth combination has had any real review].
- Crossing: MCP server tool permissioning (which tools an agent may call). *Threat:* over-broad tool grant — if a child agent has access to a tool wider than its task needs, a successful injection anywhere upstream inherits that tool's full blast radius. *Category:* Elevation of Privilege. This row is really a preview of L05's tool-permission map — flag it here, map it properly there.
- Crossing: logs/traces of agent activity. *Threat:* repudiation — if an unexpected action occurs, can you reconstruct exactly what input caused it? *Category:* Repudiation. [Ben: confirm what's actually logged today — full prompts? tool call args? Only if you know this, don't guess.]

Notice the pattern: several rows above are marked `[Ben: confirm ...]` rather than filled with an invented number or a confident claim. That is correct, not a failure of the exercise — writing "likely" or "0.5% of the time" without having verified it would be fabrication, and this guide's entire value depends on the artifact being something you could actually defend under questioning.

Produce `threat-model.md` for your chosen system: a markdown table with columns **Threat**, **Category**, **Crossing (from L02)**, **Description**, **Likelihood**, **Blast Radius**, sorted highest-priority first, followed by a short paragraph naming your #1 threat and why it earned that slot. This file feeds directly into L04 (which takes your top injection-related row and goes deep) and L06 (which takes your #1 overall row and builds a guardrail against it) — so an honest, specific #1 row here is load-bearing for the rest of the climb, not just an exercise.

## Pitfalls

**Treating STRIDE and the AI-native categories as competitors instead of layers.** Some people, on learning about prompt injection, mentally discard STRIDE as "the old way" and build an injection-only threat model. This misses real threats — a badly-configured OAuth token (spoofing) or an under-logged action path (repudiation) can hurt you just as badly as an injection, and they don't require the model to be involved at all. Run both passes on every crossing.

**Writing threats that aren't tied to a specific crossing.** "The model could hallucinate" or "prompt injection is a risk" are not threat-model rows — they're topic headings. A real row names the exact ingress or egress point, the exact mechanism, and the exact consequence. If you can't point to a line on your L02 diagram, the row isn't ready to write down yet; go find the crossing first.

**Rating everything High/High.** It feels rigorous to flag maximum severity everywhere, but a table where every row is tied for first has thrown away the one thing a ranked table is for. Force yourself to have a genuine #1, and be honest when something is actually Low likelihood — "this requires an attacker who already has admin access to the box, at which point they don't need prompt injection" is a legitimate reason to downgrade a scary-sounding threat.

**Confusing "the model could theoretically be tricked" with "the system has no control against it."** If a human-in-the-loop gate, a scoped token, or an allow-list sits between the crossing and real damage, the threat still belongs in the table (the mechanism is real) but the blast-radius or likelihood rating should reflect the control's presence — and if you're not sure the control actually covers this specific path, that uncertainty is itself worth writing down rather than assuming either "it's fine" or "it's broken."

**Fabricating a number to make the row look rigorous.** "This threat has 12% likelihood" sounds precise and is worthless if you made it up. Use the three-point Low/Medium/High scale honestly, and where you genuinely don't know something material (does a control cover this path, how is this logged, what's the token lifetime), write `[Ben: confirm ...]` instead of guessing. A reviewer who catches one fabricated detail discounts the entire document — this is the single most important discipline in this whole lesson.

**Doing this exercise from memory instead of from the L02 diagram.** It's tempting to skip re-opening the diagram and just riff on "things that could go wrong with AI systems" from general knowledge. That produces a generic, portable threat model that could describe any system — and a generic threat model is not a credible artifact. The discipline of walking the diagram crossing-by-crossing is what makes this yours.

**Skipping the AI-native pass on egress points, or the STRIDE pass on ingress points.** Both passes apply to both kinds of crossing — an ingress point can have a spoofing problem (who's really sending this "external" content?) and an egress point can have an injection-adjacent problem (could the model's own reasoning, absent any external attacker, produce an output that trips this egress in a bad way — e.g., a hallucinated but plausible-looking action?). Don't mentally file "STRIDE = ingress, AI-native = egress"; run both lenses everywhere.

## Terms used

**Blast radius** — how much damage a compromise can do before something stops it. Rated here on a 3-point scale per threat row.

**Confused deputy** — a preview term for L04/L05: when a program with legitimate authority is tricked into spending that authority on an attacker's behalf. Several of the tool-abuse rows above are confused-deputy scenarios in miniature.

**Decline gate** — Shellphone's human-in-the-loop control: an agent proposes an action and a human can decline it before anything executes. Referenced above as the control that determines the realized (not just theoretical) blast radius of several Shellphone rows.

**Elevation of privilege** — a STRIDE category: an actor gaining capabilities beyond what they were granted. Frequently where injection and tool-abuse threats "cash out" in practice.

**Ingress point** — any place external or attacker-influenceable text enters the model's context (from L02). Every ingress point gets both a STRIDE pass and an injection/poisoning pass in this lesson's workflow.

**Egress point / privileged action** — any place model output crosses into a real-world action (from L02). Every egress point gets both a STRIDE pass and a tool-abuse/exfiltration pass.

**Likelihood** — in this lesson, a 3-point (Low/Medium/High) honest estimate of how plausible a threat is given who can reach the relevant crossing, not a fabricated precise percentage.

**Prompt injection** — attacker-controlled text steering a model because the model cannot structurally distinguish instructions from data. See L04 for the direct/indirect split in depth.

**Repudiation** — a STRIDE category: an actor denies having done something and you can't prove otherwise. Harder to defend against in a stochastic system because the causal chain from input to action is less mechanically traceable than in deterministic code.

**Spoofing** — a STRIDE category: impersonating a legitimate identity.

**STRIDE** — the classic six-category threat-modeling checklist (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege). Still useful for AI systems for the categories that don't depend on the model, but blind to injection, tool abuse, poisoning, and model-mediated exfiltration, which must be added on top.

**Tampering** — a STRIDE category: unauthorized modification of data or code. Context/data poisoning is a specialized AI-native form of tampering aimed at content the model will trust automatically later.

**Threat model** — a structured enumeration of what could go wrong in a system, ranked by likelihood and impact, built by walking a trust-flow diagram and applying STRIDE plus the AI-native threat categories.

**Tool abuse** — an attacker getting an agent to use its own tools against its owner. The blast radius of an injection is bounded by which tools the compromised agent can reach — see L05 for the full least-privilege treatment.

**Trust-flow diagram** — the L02 artifact this lesson operates on: a diagram of a system marking every ingress and egress crossing.

## Going deeper

This lesson's output — the ranked `threat-model.md` — is the spine the rest of the climb hangs off of. [L04](./L04-prompt-injection-direct-and-indirect.md) takes your highest-ranked *injection-category* row and goes deep on the direct-vs-indirect mechanism and a real exposure assessment. [L05](./L05-tool-use-abuse-and-least-privilege.md) takes your tool-abuse rows and turns them into a full tool-permission map, using Shellphone's decline gate and mindex's scoped token as the worked examples of real containment. [L06](./L06-designing-and-shipping-a-guardrail.md) picks your literal #1-ranked row from this table's sort and builds one real guardrail against it — so the ranking discipline in Step 7 above isn't academic, it's choosing what you build next.

If your chosen system isn't Shellphone, the same eight-step workflow applies verbatim to mindex/paperstack (walk its PAT-scoped tool crossings), doxy.me's PHI-handling features (walk the translator/form-filler crossings with special weight on Information Disclosure and Data Exfiltration, previewing [L08](./L08-data-leakage-and-the-ai-supply-chain.md)), or any other system from your L01 inventory. For the classical STRIDE background this lesson leans on, and for how threat modeling composes with the OWASP-style categorical checklists, see [the threat-modeling guide](../../threat-modeling/_index.md) and [the OWASP Top 10 guide](../../owasp-top-10/_index.md) if you want the non-AI-specific grounding underneath this lesson's AI-native layer. Return to [the concepts overview](../concepts.md) or [the rubric](../rubric.md) to see how this rung's competence bar compares to the ones above and below it.
