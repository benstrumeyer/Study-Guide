# Data/PII Leakage & the AI Supply Chain

> Audit two exposures on your chosen system: model-output and log leakage of sensitive data (doxy.me PHI is the worked example), and the provenance of every weight, system prompt, MCP server, and vector store you trust.

**Tier:** Advanced · **Lesson handle:** data-leakage-and-the-ai-supply-chain

## Intuition

Think about a hospital that is fanatical about locking the pharmacy. Armed guard, badge reader, camera on the door, a log of every entry. Meanwhile the janitor's mop bucket, wheeled through every ward every night, is never searched — and somebody has been dropping used prescription slips into it for months. Nobody thought of the mop bucket as part of the security perimeter, because it isn't the pharmacy. It's just... plumbing. Support infrastructure. The unglamorous thing that moves around in the background.

That mop bucket is your logging and observability stack. Teams that would never let PHI sit in a database without encryption will, without a second thought, wire up request tracing that captures the *full prompt* — every field the user typed, every chunk RAG retrieved, every tool payload — and ship it to a log aggregator with 90-day retention, broad internal read access, and zero redaction. The output the user actually saw might be scrubbed and careful. The log entry three layers below it, the one nobody reviews, has the raw, unredacted version sitting in plaintext. This is leakage class one: **data egress**, and its sneakiest form is the one that never shows up in a demo — logs and traces.

Now picture a second scenario: a chef who sources ingredients from twelve different suppliers, tastes everything that comes out of the kitchen, and has never once asked where the flour actually came from. The kitchen is spotless, the recipes are exact, the technique is flawless — and somebody swapped a bag of flour for something else three deliveries ago, and it's now in every loaf. This is leakage class two: **supply chain**. Your AI system doesn't just process data, it *trusts* things by origin rather than by inspection — the model weights you didn't train, the system prompt you copy-pasted from a blog post, the MCP server a teammate stood up last quarter, the vector store that ingests whatever gets dropped in a shared folder. Every one of those is an ingredient you didn't personally taste. If any of them is poisoned, everything built on top of it is poisoned too, and — because it entered through a "trusted" channel — none of your input-side guardrails from L04 or L06 will even look at it.

Both classes share a root cause: things you stopped treating as untrusted because they were "yours." Your own logs. Your own dependency list. That's exactly why they're where the damage lands.

## What's actually happening

### Data egress: three exits, not one

When people say "the model leaked PII," they usually picture one failure mode: the model says something it shouldn't in its response. That's real, but it's the *smallest* of three exits.

**Exit 1 — outputs.** The model emits sensitive data in the text it returns to a user or the next step in a pipeline. Classic causes: the model was given more context than the current task needed (it had five patients' data in context to answer a question about one), or it was manipulated into repeating something via a crafted prompt (a variant of the injection techniques from L04). The fix lever is scoping context to only what's needed and validating output against a schema (L06) so free-text PHI can't just flow through.

**Exit 2 — prompts.** Less obvious: the *prompt itself*, the thing you constructed and sent to the model provider, is a place data can leak. If your prompt template stuffs in a full patient record to answer one narrow question, you've now transmitted that whole record to a third-party API, subject to whatever retention and training-use policies that provider has (and possibly to a subprocessor's logs you don't control at all). Minimization here means: only put in the prompt what the task strictly needs, not what's merely convenient to have on hand.

**Exit 3 — logs and traces.** This is the one teams miss, and it's the center of gravity for this lesson. Observability tooling — APM traces, prompt-logging dashboards, error reporting, debug logs — exists to answer "what did the system actually do," and the most useful way to answer that is to capture the full input and output verbatim. That's exactly the instinct that creates the leak: the careful redaction you did on the user-facing output is bypassed entirely, because the *pre-redaction* version got written to a log line upstream of the redaction step. Logs also tend to have much broader read access than the primary data store (any engineer with dashboard access, not just the people cleared for PHI), much longer retention than anyone configured on purpose (the default is often "forever" until someone notices the bill), and far less scrutiny (nobody threat-models the logging pipeline, because it isn't the product). A HIPAA-regulated PHI field that would trigger an access review in the primary database can sit, unredacted, in a searchable log index that half the engineering org can query.

The unifying discipline across all three exits is **minimization**: the safest sensitive datum is the one that was never in the prompt, never in the output, and never in the log to begin with. You cannot leak what you never captured. Every field you put in front of a model, and every field you let a tracer capture, should have to justify its presence — "does this task actually need it" — rather than defaulting to "grab everything, we might want it later."

### Why doxy.me makes this concrete

doxy.me operates in a HIPAA-regulated telehealth context — PHI (Protected Health Information) isn't an abstract compliance word there, it's the actual content flowing through the product: what a patient told a provider, what's on a form, what a live interpreter translated between a doctor and a patient who don't share a language. A feature like a live translator has to pass spoken/transcribed content through some processing pipeline; a shared PDF form-filler handles literal medical intake data live, with both parties watching a shared document update. In a regulated context like this, "which data crosses which boundary" isn't a nice-to-have question — it's the question that determines whether you're in compliance. If either of those features has any logging, tracing, or debug-output path that captures the transcript or the form contents verbatim outside of the access-controlled clinical record, that's a real PHI exposure, structurally identical to the "mop bucket" problem regardless of how careful the primary UI is. This lesson asks you to use that stakes-level — "would this be a HIPAA problem if it leaked" — as your sensitivity yardstick even on non-regulated systems, because it forces an honest answer instead of a comfortable one.

### Supply chain: what you trust without inspecting

Every AI system is built out of components you didn't personally verify, and each is trusted by *provenance* — "I got this from a place I trust" — rather than by *inspection* — "I checked this specific thing and it's clean." That gap is the supply-chain attack surface.

- **Model weights.** You almost certainly didn't train the model you're calling. You trust the provider's pipeline, their training data curation, their safety tuning. A tampered or maliciously fine-tuned model is a supply-chain compromise at the deepest layer — mostly out of your control, but worth naming as a trust dependency rather than pretending it isn't one.
- **The system prompt.** Where did it come from, and who can change it? If it's checked into your repo and reviewed like code, that's provenance you can vouch for. If it's assembled at runtime from a config service, a database row, or (worse) partly from user-editable settings, its provenance is weaker and it's a target: an attacker who can modify the system prompt doesn't need prompt injection at all — they've compromised the trust root directly.
- **Each MCP server.** Every MCP server your agent talks to is a component you're trusting for two separate things: the *tools* it exposes (does it do what it claims, only what it claims) and the *content* it returns (is that content itself safe to feed back into the model, per L04's ingress logic). An MCP server you wrote and control end-to-end has high provenance. A third-party or community MCP server is a black box you're granting tool-call authority to — you should be able to say, for each one, who wrote it, whether its code is inspectable, and what would happen if it were compromised or its maintainer went rogue.
- **The vector store / RAG corpus.** This is the sharpest example of poisoning, and it deserves its own paragraph.

### Vector-store poisoning: RAG as an injection delivery service

RAG exists to make the model smarter by retrieving relevant documents and putting them in context. But "putting a document in context" is *exactly* the injection ingress point from L04 — it's just arriving through retrieval instead of through a user's chat box. The difference that makes it worse: the attacker doesn't need to interact with your system at all. They only need to get one crafted document into whatever corpus your retriever indexes — a support ticket, a scraped web page, a shared drive file, a community wiki edit — and wait. When your retriever later surfaces that document for a *completely unrelated* user's query (because it happened to score well on embedding similarity, or because the attacker stuffed it with keywords designed to be retrieved broadly), the attacker's payload rides in disguised as "trustworthy retrieved context" and gets read by the model as though your own system authored it. This turns your RAG pipeline into an injection delivery service the attacker doesn't even need active access to trigger.

The provenance question for a vector store isn't just "do we trust the vector database software" — it's "do we trust *everything that has ever been written into this corpus*, and do we know who could write to it." A corpus fed only by documents your team authored and reviewed has strong provenance. A corpus that ingests anything a user uploads, anything scraped from the open web, or anything pulled from a shared drive with broad write access has weak provenance — and weak provenance in a RAG corpus is a live injection vector, not a hypothetical one.

## The workflow (copy this)

Run this against your chosen system (Shellphone/questboard, mindex, doxy.me, or another real system you ship). Two parts, do both.

**Part A — Data leakage audit**

1. **List every sensitive-data type the system touches.** Be concrete: not "user data," but "job application answers with SSN-adjacent fields," "PHI transcript text," "OAuth tokens," "form field contents." If nothing is sensitive, say so honestly — but check twice, because tokens and credentials count as sensitive too, not just PII/PHI.
2. **Trace outputs.** For each place the model produces text that a user or downstream system consumes: could that sensitive data appear in it? Is there a guardrail (L06) constraining what can come out, or is it free text?
3. **Trace prompts.** For each place you construct a prompt: what sensitive fields are stuffed in, and does the immediate task actually need all of them? Flag anything included "just in case."
4. **Trace logs and traces — the part almost everyone skips.** Find every logging, tracing, APM, or debug-capture point downstream of steps 2 and 3. For each one, ask: does it capture the full prompt or full output verbatim? Who can read that log store? What's the retention period? Is redaction applied before or after the write (before is required; after is theater, because the plaintext already touched disk/index)?
5. **Rate each exit** (output / prompt / log) as: Minimized (only necessary data present, redacted where needed), Exposed-but-contained (sensitive data present but access-controlled and short-retention), or Exposed (sensitive data present, broad access or long/indefinite retention). Use doxy.me's PHI/HIPAA stakes as your bar for "would this exposure matter if it were PHI" even on non-regulated data — it forces honesty.
6. **Write the minimization fix for each Exposed or Exposed-but-contained item**: what would you strip from the prompt, redact before logging, or shorten retention on.

**Part B — Supply-chain provenance audit**

7. **Enumerate every trusted component**: the model/weights (which provider, which model version), the system prompt (where it lives, who can edit it), every MCP server the agent can call, any vector store/RAG corpus, and any other dependency the AI pipeline pulls in without your team having authored it.
8. **For each component, answer three provenance questions**: Who controls it (you, a named vendor, an open community)? Can you inspect its actual content/code, or is it a black box? Who can write to or modify it, and how would you know if it changed?
9. **Rate poisoning/tampering risk per component**: Low (you author and review it, or it's a well-audited vendor with no write access for outsiders), Medium (a trusted vendor you don't personally audit, or a corpus with limited/reviewed write access), High (anything with broad or uncontrolled write access — an open corpus, an unreviewed community MCP server, a config field editable by end users).
10. **For any High-risk component that's a RAG/vector store**, explicitly note whether a poisoned document reaching it would be caught by anything (an L04 ingress guardrail, a review step) or would flow straight into a user's context.
11. **Assemble both parts into `leakage-and-supply-chain-audit.md`** (template below) and commit it as the L08 artifact.

## Produce the artifact

Ben, do this now on your one chosen system. If it's a system without live PHI (Shellphone/questboard, mindex), still run the full workflow — the leakage discipline (minimize what's in prompts/logs) applies to OAuth tokens, job-application PII, and file contents just as much as to PHI, and you should use doxy.me's HIPAA stakes as the sensitivity *yardstick* even when auditing a non-regulated system, per the instructions above. If you choose doxy.me itself, use only what you have actually observed as an engineer on the Clinics team — for anything you don't know for certain (exact logging vendor, exact retention config, exact PHI-handling policy specifics), write `[Ben: confirm the real ...]` rather than guess.

Produce `leakage-and-supply-chain-audit.md` with this structure:

```markdown
# Leakage & Supply-Chain Audit — <system name>

## Part A: Data Leakage

### Sensitive data inventory
| Data type | Where it lives normally | Why it's sensitive |
|---|---|---|

### Egress trace
| Exit (output / prompt / log) | Location in system | Sensitive data present? | Rating (Minimized / Exposed-but-contained / Exposed) | Minimization fix |
|---|---|---|---|---|

### Notes on the log-leakage exit specifically
(What's your tracing/observability stack? What does it capture? Who can read it? Retention?
Use [Ben: confirm the real ...] for anything you don't know for certain.)

## Part B: Supply-Chain Provenance

### Trusted components
| Component | Who controls it | Inspectable? | Who can write/modify it | Poisoning/tampering risk (Low/Med/High) | Notes |
|---|---|---|---|---|---|
| Model weights | | | | | |
| System prompt | | | | | |
| MCP server: <name> | | | | | |
| MCP server: <name> | | | | | |
| Vector store / RAG corpus (if any) | | | | | |

### Highest-risk component and why
(One paragraph: which row is riskiest, what a compromise would look like, whether
anything upstream/downstream would catch it.)

## Summary
(3-5 sentences: biggest real leakage exposure found, biggest real supply-chain
exposure found, and what you'd fix first if you had one hour.)
```

Keep every row true to what you actually know about the system. A short, honest table beats a padded one — this file is load-bearing for the L10 assessment and the STAR narrative, and a fabricated row there is a fabrication that surfaces in the interview.

## Pitfalls

**Auditing only the response, never the log.** The most common miss in this entire lesson. Teams review what the user sees with real rigor and never once look at what the tracing dashboard captured about the same request. If you only do Exit 1 and 2 above and skip Exit 3, you have done half the audit and will have missed the actual exposure in most real systems.

**Treating "internal" as "safe."** A log store, an internal dashboard, a shared drive — all of these feel safe because they're behind your company's front door. But "internal" usually means "readable by dozens or hundreds of employees with no need-to-know check," which for PII/PHI is not meaningfully different from external exposure in terms of blast radius if any one of those accounts is compromised or any one of those employees is careless.

**Confusing encryption-at-rest with access control.** A log store can be fully encrypted at rest and still be an exposure, because encryption at rest protects against someone stealing the disk — it does nothing about the hundred engineers who can query the index through the normal dashboard UI. Don't let "it's encrypted" end the audit; ask who can read it through the front door.

**Redacting after capture instead of before.** If your pipeline captures the full prompt into a trace and *then* runs a redaction pass before display, the plaintext already touched the log store, the index, and possibly a backup. Redaction has to happen before the write, not as a filter on read, or you've only hidden the problem from the dashboard, not from the exposure surface.

**Rating provenance by reputation instead of by actual access control.** "It's from a well-known vendor" is not the same question as "who can currently write to this component, and would I know if they did." A reputable vendor's MCP server that anyone on your team can silently edit the config for is a Medium/High risk regardless of the vendor's reputation, because the provenance that matters is *your* current control surface, not the origin story.

**Skipping the vector store because "we don't really do RAG."** Check twice — a lot of systems have a de facto retrieval corpus (a shared knowledge base, a cache of scraped pages, a document store an agent searches) that nobody labeled "RAG" but that functions exactly like one for poisoning purposes. If the model reads documents it didn't author and can't verify, that's a corpus, whatever you call it.

**Inflating "we have logging" into "we did a leakage audit."** Having an observability stack is not the same as having audited what it captures. The artifact for this lesson is specific: a traced exit, a rating, and a minimization fix per exit — not a description of the tooling you happen to have.

## Terms used

**AI supply chain** — Everything an AI system trusts by provenance rather than authoring itself: model weights, system prompt, MCP servers, dependencies, vector-store/RAG corpora. Any of these could be tampered with or poisoned.

**Data exfiltration** — Sensitive data escaping the system: an attacker coaxing a model into emitting secrets/PII, or data leaking through outputs, prompts, or logs.

**Minimization** — Keeping sensitive data out of prompts, outputs, and logs in the first place. The safest datum is the one that was never captured.

**PII / PHI** — Personally Identifiable Information / Protected Health Information. PHI carries HIPAA obligations; doxy.me's telehealth context makes leakage stakes concrete and regulated.

**Poisoning** — Planting malicious content in something an AI system trusts — most sharply a vector store or RAG corpus — so retrieval becomes an indirect-injection delivery service. A supply-chain attack.

**Provenance** — Where a trusted component came from and whether it could have been tampered with: weights, system prompt, MCP servers, vector stores. Auditing provenance is how you assess supply-chain risk.

**RAG (Retrieval-Augmented Generation)** — Feeding retrieved documents into a model's context to ground its answers. Because retrieved text enters the context, RAG is a major indirect-injection ingress and a poisoning target.

**Ingress point** *(from L02/L04)* — Any place external or attacker-influenceable text enters the model's context. A poisoned vector-store document is an ingress point that arrives via retrieval rather than direct input.

**Guardrail** *(from L06)* — A control at a boundary that constrains what crosses it; output-side guardrails and pre-write log redaction are both instances used in this lesson.

## Going deeper

This lesson sits between two neighbors in the ladder: L06 (Designing & Shipping a Guardrail) supplies the output-filtering and redaction mechanics you'll reuse for the log-leakage fixes here, and L09 (Runtime Monitoring & Incident Response) is where the *telemetry you audited today* gets rebuilt deliberately — instrumented enough to reconstruct what an agent did, while keeping the sensitive fields you just found out of the trace. If you want a companion guide for the supply-chain half specifically, see [supply-chain-security](../../supply-chain-security/_index.md) — where this lesson gives you the AI-specific instance (weights, prompts, MCP servers, vector stores), that guide covers the broader dependency/build-pipeline discipline it borrows from. For the RAG-poisoning half in more depth, see [rag](../../rag/_index.md), which covers retrieval architecture beyond just its security exposure.

Within this guide: [../rubric.md](../rubric.md) has the 1-10 self-assessment this rung feeds into; [../concepts.md](../concepts.md) has the short-form version of L08's two-cluster explanation if you want the compressed recap; [../dictionary.md](../dictionary.md) collects every term across the whole ladder in one place. Next up is [./L09-runtime-monitoring-and-incident-response.md](./L09-runtime-monitoring-and-incident-response.md), where the leakage-aware telemetry spec gets built and an incident runbook gets written for when a guardrail — including the ones you just audited — gets bypassed anyway.
