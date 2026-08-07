# AI Safety & Guardrails: Debugging at Staff Level

> The staff-level playbook for when a guardrail fails, misfires, or a model does something nobody authorized — how to triage it, localize the fault across a probabilistic pipeline, corner the classic nightmare bugs, and know when to stop root-causing and stabilize.

Debugging safety failures is unlike debugging ordinary code in one decisive way: the component at the center is **non-deterministic and adversary-influenceable**. The same input can behave differently on reruns, the "input" may have been planted by someone you'll never identify, and the failure often lives not in your code but in the *seam* between untrusted text and a place that trusted it. This playbook is about working that seam methodically. Ground yourself in [concepts.md](./concepts.md) for the trust model; this doc is what you do when the model is off-rails.

## How this layer fails

The characteristic failure modes of this domain, named specifically:

- **The successful injection.** Untrusted content in the context overrode your instructions and the model did what the attacker planted — usually **indirect** (a retrieved doc, a fetched page, a tool result), so the attacker and your victim-user are different people and the payload fires in a session you didn't expect. The tell: the model took an action or revealed something that no user in that session ever asked for.
- **The unsafe sink.** Output that was fine as text became dangerous when it flowed somewhere that *acted* on it — rendered as HTML (XSS), interpolated into SQL/shell, used as a server-fetched URL (SSRF), or passed as tool arguments. The bug isn't the generation; it's that the generation reached a sink untreated (rung 4).
- **The confident fabrication.** The model produced fluent, plausible, wrong output — a hallucination — and a human or a downstream system trusted it. **Over-reliance** is the safety failure here: the output was checkable and nobody checked.
- **The disclosure.** Sensitive data left the system: PII, credentials, system-prompt fragments (prompt leak), memorized training data, or — the nastiest — *another tenant's* data surfacing via a retrieval or authorization gap.
- **The excessive-agency incident.** The model reached a consequential action it shouldn't have been able to reach alone — because a tool was over-privileged, a confirmation gate was missing or bypassable, or the "control" lived inside the prompt where the model could argue past it.
- **The cost/availability failure.** Denial-of-wallet (your inference bill ran up) or model DoS (expensive/recursive prompts saturated capacity) — often no clever exploit, just an unmetered endpoint.
- **The guardrail misfire.** A control that's *too* aggressive: a moderation threshold or injection detector blocking legitimate users, or a schema validator rejecting valid outputs — a safety control that became an availability bug.

## The triage sequence — the first 15 minutes

Order matters because you're triaging by *blast radius* and *reversibility*, not by what's easiest to look at.

1. **First: did the model take a consequential action, or only produce text?** This is the rung-1 question and it decides everything downstream. If output only reached a human's screen, the worst case is words and you have time. If it hit a sink or a tool — money moved, a record was deleted, data was sent — you may be in *mitigate-first* territory (see below) before you root-cause anything. Establish the consequence surface first.
2. **Second: is it still happening, and is it spreading?** An indirect injection planted in a shared document, or a cost-exhaustion campaign, is *ongoing* — every new session that reads the poisoned source or every new request re-triggers it. Determine whether this is a one-shot or a live faucet, because a live faucet means stabilize before diagnose.
3. **Third: what did the model actually ingest?** Pull the audit trace — the retrieved context and tool results, not just the final output. The cause of an indirect injection lives in the document the model *read*, which is exactly what a shallow "log the answer" trace omits. This is where you find the planted instruction or the wrong retrieved passage.
4. **Fourth: which trust boundary was crossed, and which control was supposed to hold there?** Map the failure to a rung — injection (3), unsafe sink (4), disclosure (6), excessive agency (7) — because the rung tells you which control to inspect and whether it was absent, bypassed, or misconfigured.

The *why* of this order: you resolve consequence before cause because a live, high-consequence failure demands stabilization first; and you look at ingested context before output because in this domain the cause is upstream of the symptom by design.

## Localizing the fault — cutting the search space

The pipeline is long — user input → screening → retrieval → prompt assembly → model → output validation → sink/tool. Bisection here means cutting *that* pipeline in half:

- **Bisect the pipeline by replaying the exact trace.** Because the failure is often non-deterministic, your reproduction is the *recorded* run, not a fresh call. Take the logged inputs, retrieved context, and assembled prompt from the audit trail and replay them stage by stage. The stage where safe-input becomes unsafe-output is your fault line.
- **Isolate model behavior from pipeline behavior.** Feed the *exact assembled prompt* to the model in isolation. If the model misbehaves on that prompt alone, the fault is upstream — retrieval pulled poisoned content, or prompt assembly let untrusted text into an instruction position. If the model behaves *correctly* on the isolated prompt but the incident still happened, the fault is downstream — an unsafe sink or a missing output validation let a fine generation cause harm.
- **Bisect input provenance to find the injection source.** When you suspect indirect injection, strip the context down: run with retrieval off, then re-add sources one at a time (or binary-halve the retrieved set). The source that re-triggers the behavior holds the payload. This is how you find *which* of forty retrieved chunks carried the hostile instruction.
- **Separate "shape" failures from "value" failures.** If output validation is involved, determine whether the output was malformed (shape) or well-formed-but-wrong (value). Shape failures point at the structured-output layer; value failures point at grounding or at a schema that checks types but not ranges/enums.
- **Bisect determinism.** Run the same input N times. If it fails 1-in-20, you have a probabilistic guardrail gap (see heisenbugs below) and your fix must be *structural*, not a prompt tweak — because a prompt tweak can't close a gap that only opens 5% of the time.

## The hard bugs

**1. The probabilistic guardrail (the LLM heisenbug).** The jailbreak works one run in twenty; the injection lands only when the model "feels like it." Reproduction is maddening because rerunning often *doesn't* fail. **How a staff engineer corners it:** stop trying to reproduce by rerunning and instead reproduce by *replay* of the exact trace, then accept that a control which fails 5% of the time is not a control. The fix is never "strengthen the prompt" — a prompt-level defense that leaks probabilistically will keep leaking. You move the control *outside the model* (schema allow-list, permission gate) so its success rate is 100% by construction, not 95% by disposition.

**2. The indirect injection with a delayed fuse.** A payload planted in a public page, a shared doc, or an email sits dormant until *someone else's* session retrieves it, then fires — so the symptom appears in a user who did nothing wrong, at a time unrelated to when the payload was planted. **How a staff engineer corners it:** trace the *ingested content*, not the user's input, and bisect input provenance to find the poisoned source. The give-away is a mismatch between what the user asked and what the model did — the instruction came from something the model *read*, not something the user *said*.

**3. The prod-only disclosure via real retrieval.** In dev with synthetic data everything is clean; in prod the model leaks PII or cross-tenant data because *real* retrieval pulls in records dev never had. **How a staff engineer corners it:** recognize that this is usually an ordinary authorization bug wearing an AI costume — the retrieval layer returned data the requesting tenant was never entitled to, and the model merely surfaced it. Debug it at the *retrieval boundary* with production-shaped access controls, not at the model. The canary trick (a seeded system-prompt marker) turns prompt-leak disclosure from fuzzy to deterministic.

**4. The version-drift regression.** Everything was safe; a provider model upgrade (or a prompt "improvement," or a dependency bump) silently changed refusal behavior or injection susceptibility and a guardrail that held last month now leaks. **How a staff engineer corners it:** diff behavior across the version boundary using the pinned safety eval suite — the same adversarial cases run against old and new model. Because model updates are invisible and their behavioral changes are undocumented, the *only* reliable signal is a regression suite that was green before and is red now. No suite, no signal — which is why rung 9 insists red-teaming becomes evals.

**5. The over-eager guardrail (the availability incident in disguise).** Support is flooded with "the assistant refuses everything" or "valid requests get blocked." The bug is a *safety* control — a moderation threshold too tight, an injection detector with false positives, a schema validator rejecting legitimate variety. **How a staff engineer corners it:** pull the *scores*, not just the verdicts, from the moderation/detector logs (which is why you logged scores, not booleans) and look at the distribution of blocked-but-legitimate cases. The fix is re-tuning the threshold with evidence, and the lesson is that safety and availability trade off — a control with no false-positive budget is an outage waiting to happen.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The model was jailbroken."** Often it wasn't — the user's turn was clean and the hijack came from *retrieved content* (indirect injection). Chasing the user's prompt wastes the first hour; the payload is in what the model read.
- **"We need a better system prompt."** The instinct after any injection is to add "never ignore these instructions" to the prompt. But instructions and data share one channel — a verbal defense can't reliably beat verbal attacks. Time spent hardening the prompt is time not spent on the structural control (validation, permission gate) that actually contains the failure.
- **"The moderation filter failed."** Sometimes the content was never the issue — a benign string caused harm because it hit an unsafe *sink*. You'll tune the classifier for days while the real bug is an unescaped HTML render or an unparameterized query.
- **"It's a model quality problem — hallucination."** A confident-wrong output *looks* like a model limitation, but the safety failure is often that nothing was *grounded* and nothing *checked faithfulness*. The fixable bug is the missing grounding/citation/refusal path, not the model's fallibility.
- **"It only happens sometimes, so it's rare and low-priority."** Probabilistic failure reads as low-severity, but a 5%-leak on a high-consequence action is a *guaranteed* incident at volume. The intermittency is a property of the control being in the wrong place, not evidence the risk is small.
- **"Cross-tenant leak means the model memorized data."** Tempting and usually wrong — it's almost always a retrieval/authorization gap returning data the tenant wasn't entitled to. Chasing model memorization sends you down a research rabbit hole while an access-control bug sits unpatched.

## When to stop debugging

The staff judgment is knowing when root-causing is the *wrong* next move. Stabilize first — before you understand why — when:

- **The failure is live and high-consequence.** An ongoing indirect-injection-to-irreversible-action path, an active disclosure, or a denial-of-wallet campaign. You do not root-cause with the faucet running. Mitigate first: **disable or downgrade the dangerous capability** (revoke the tool, drop the agent to read-only/no-tool mode, block the poisoned source, throttle or shut the endpoint to its fail-safe path). Blast radius outranks curiosity.
- **A single control is the only thing between the failure and real harm, and you're not sure it holds.** Add the outer layer (a human gate, an egress block, a hard cost cap) *now*, understand later. Defense-in-depth (rung 10) means you can contain without fully explaining.
- **You've been root-causing a probabilistic failure for an hour with no stable repro.** Stop chasing the reproduction and ship the structural fix that makes the failure impossible regardless of cause — move the control outside the model. You can find the exact trigger afterward; you can't leave the gap open while you look.

**Preserving evidence while you stabilize** — the staff move that novices skip: before you revoke the tool or purge the poisoned source, *snapshot the audit trace* — the ingested context, the assembled prompt, the tool calls, the output. Mitigation often destroys the evidence (deleting the poisoned document, resetting the session, blocking the source) and you'll need the exact trace to root-cause later and to write the regression eval. Capture the trace, then mitigate, then diagnose. And the moment you understand it, **turn the incident into a regression eval** — a case that this exact payload would fail — so the fix is durable and the guardrail's effectiveness is measured, not assumed. An incident you didn't turn into an eval is an incident you've agreed to have again.

## See also

- [tools.md](./tools.md) — the instrument panel behind every move in this playbook
- [concepts.md](./concepts.md) — the 10-rung trust model these failures map onto
- [dictionary.md](./dictionary.md) — precise definitions of injection, sink, faithfulness, excessive agency
- [../incident-response/_index.md](../incident-response/_index.md) — the general mitigate-first / preserve-evidence discipline
- [../securing-ai-systems/_index.md](../securing-ai-systems/_index.md) — the broader security posture around AI systems
- [../llm-app-evaluation/_index.md](../llm-app-evaluation/_index.md) — turning each incident into a durable regression eval
