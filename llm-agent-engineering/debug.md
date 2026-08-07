# LLM & Agent Engineering: Debugging at Staff Level

> How LLM and agent systems actually fail — non-determinism, compounding step errors, silent retrieval rot, prompt injection, and cost runaways — and the disciplined triage that finds the fault instead of tuning the prompt for three days on a hunch.

Debugging LLM systems breaks the instincts you built on ordinary software. The system is non-deterministic, so "it worked when I ran it" proves nothing. The failure is often *plausible* rather than loud — a confidently wrong answer, not a stack trace. And the fault can live in the prompt, the retrieval, a tool result, the model version, the accumulated context of a long run, or the input distribution you never tested. A staff engineer doesn't debug these by staring harder at the model output; they debug by *localizing the fault to a layer* using the instruments in [tools.md](./tools.md), in a deliberate order, and by knowing which symptoms are famous liars.

This assumes the [concepts ladder](./concepts.md): the tool-calling loop (Rung 5), agent loops and compounding error (Rung 6), evals (Rung 8), the failure taxonomy (Rung 9), and productionization (Rung 10). Read [tools.md](./tools.md) alongside this — every move here reaches for an instrument there.

---

## How this layer fails

The failure modes are specific to this domain. Naming them precisely is half of triage, because the right first move is different for each.

- **Non-determinism.** The same prompt at nonzero temperature (Rung 1) produces different outputs. A failure that happens 1-in-5 is not "fixed" because your next run passed. Reproduction is a statistical claim here, not a single green run.
- **Compounding step error.** In an agent (Rung 6), per-step failure rates multiply: ten steps at 90% reliability is a coin-flip end-to-end (0.9^10 ≈ 0.35). The visible failure is at step 9, but the *cause* is a small unreliability at step 3 that survived, mutated, and finally broke something downstream.
- **Context contamination.** Something wrong gets into the context window — a tool that returned an error string, a retrieved chunk that's off-topic, a truncated history — and every subsequent step reasons from poison. The model looks "dumb," but it is coping rationally with bad input.
- **Silent retrieval rot.** RAG (Rung 4, [RAG](../rag/_index.md)) degrades without ever throwing. Re-embed with a different model, change chunking, let the corpus drift, and retrieval quietly returns worse neighbors. Answers get vaguer; nothing errors. You find out from a user, weeks late.
- **Structured-output contract breaks.** The model emits *almost* valid JSON, or omits a field, or invents an enum value (Rung 2, Rung 5). Downstream code that trusted the contract throws far from the real cause.
- **Prompt injection and jailbreaks.** Untrusted content in context (a retrieved doc, a user paste) overrides the system prompt and redirects behavior (Rung 9). The system "malfunctions" only on adversarial inputs and looks perfect in every normal test.
- **Hallucination under weak grounding.** Asked something the context doesn't actually support, the model confabulates a fluent, specific, wrong answer (Rung 9). The output's confidence is inversely related to its reliability, which is exactly backwards from what your intuition expects.
- **Cost and latency runaways.** An agent loops, a retry loop doesn't terminate, a context accumulates — and the symptom shows up first on the *bill* or the p99 latency (Rung 10), not in the output.
- **Model-version drift.** The provider updates a model, or you bump a version, and behavior shifts underneath a prompt you never touched. "Nothing changed on our side" is true and irrelevant.

---

## The triage sequence — the first 15 minutes

Order matters because each step either localizes the fault to a layer or rules one out, cheaply, before you sink time into the wrong place. The single most expensive mistake in this domain is tuning the prompt for a bug that lives in retrieval or the pipeline. This sequence exists to prevent exactly that.

**First: read the fully-rendered prompt from the trace.** Not your template — the actual bytes the model received, from the [trace viewer](./tools.md). Before you theorize about the model being wrong, confirm what it was *given*. The majority of "the model is dumb" incidents die here: a variable didn't interpolate, retrieval injected the wrong chunks, the history got truncated, or a prior tool returned an error now sitting in context. You are checking whether the *input* was correct before you blame the *output*. This is first because it is the cheapest and most often decisive.

**Second: establish whether it reproduces, and how often.** Because of non-determinism, you must know if this is deterministic (every time) or stochastic (1-in-N). Lift the rendered prompt into the [playground](./tools.md) and run it several times. Deterministic failures are prompt/context bugs you can iterate on directly. Intermittent failures are sampling artifacts or edge-case-sensitivity, and they change your whole strategy — you're now hunting a distribution, not a bug. This is second because it tells you what *kind* of thing you're chasing before you chase it.

**Third: localize to a layer — retrieval vs. generation vs. tool.** Now that you know the input and the reproducibility, split the pipeline. If it's RAG, open the [retrieval inspector](./tools.md): were the right chunks even present? If it's an agent, walk the trace tree to the *first* step where reasoning diverged from reality. If it's structured output, check whether the schema broke or the values are wrong-but-valid. You are cutting the system into layers and asking each "is the fault in you?" This is third because steps one and two gave you the input and the failure shape you need to interpret each layer's behavior.

Only after these three do you start *changing* things. Fifteen minutes of disciplined localization beats three days of prompt roulette.

---

## Localizing the fault

The domain-specific bisection question is always: **which layer is lying?** You cut the search space by isolating layers, not by binary-searching lines of code.

**Retrieval vs. generation (the RAG cut).** The cleanest bisection in the domain. Read the injected chunks. If the answer isn't in them, the fault is upstream of the model entirely — chunking, embedding model, k, re-ranking, or a corpus gap — and no amount of prompt work will help. If the answer *is* in them and the model still got it wrong, you've cut the problem to generation. One look at the inspector halves the search space and points you at the right half.

**Which agent step (the trajectory cut).** For a multi-step failure, don't read the final answer — walk the trace from the top and find the *first* step whose reasoning or tool call doesn't match reality. Everything after that point is the model coping with an already-broken state; only the first divergence is the root cause. This turns a ten-step mystery into a single-step bug.

**Prompt vs. pipeline (the isolation cut).** Take the exact rendered prompt to the playground with nothing else moving. Reproduces in isolation? The prompt owns it. Doesn't reproduce? The fault is in how the pipeline *assembled* that prompt — retrieval, history, tool results — and you've cut the model out of the investigation entirely.

**Ours vs. theirs (the version cut).** When behavior shifts with no code change, pin the model version explicitly and re-run a known-good case from your eval suite. If a pinned old version passes and the new one fails on identical input, it's model drift, and the fix is version pinning plus a re-eval, not a prompt change.

**Config vs. content (the eval cut).** When you're unsure whether a change (new k, new chunk size, new model) helped or hurt, the eval harness *is* the bisection tool — run the suite with the one variable flipped and read the delta. Change one thing, measure, repeat. Never flip two knobs between measurements or you learn nothing.

---

## The hard bugs

These are the nightmares — the ones that eat days. Each has a shape, and a way a staff engineer corners it.

**The heisenbug (intermittent, temperature-driven).** Fails 1-in-5, passes every time you try to catch it. Cornering it: stop trying to reproduce it *once* and reproduce it *statistically* — run the exact case 20+ times and measure the failure rate. Drop temperature toward 0 (Rung 1) to see if it's purely a sampling artifact; if it vanishes at temperature 0, sampling variance is the mechanism and the fix is either lower temperature for this task or a more robust prompt/schema that survives the tail of the distribution. Treat the failure rate as the metric, and a fix as "rate dropped from 20% to near-zero across 50 runs," not "it passed once."

**The compounding-error agent (fails deep, cause shallow).** A long agent run collapses at step 8, but step 8 is innocent. Cornering it: walk the trace to the first divergence (the trajectory cut), then ask *why that step's input was already subtly wrong* — usually a slightly-unreliable earlier step whose small error survived because nothing validated it. The staff fix is rarely "make the model smarter"; it's adding a validation or grounding checkpoint at the fragile step so the error is caught at step 3 instead of compounding to step 8. You are shortening the blast radius, not chasing perfection per step.

**Silent retrieval rot (prod-only, slow, no error).** Answer quality erodes over weeks; nothing throws; it never reproduces in your test corpus because your test corpus didn't drift. Cornering it: this is why you keep a retrieval eval in the suite (Rung 8) that runs against representative queries and asserts the right chunks come back with healthy scores. When quality complaints arrive, run that eval — a drop in retrieval scores or right-chunk-recall localizes it instantly to the retrieval layer and often to a specific change (a re-embed, a chunking tweak, a corpus import). Without the eval, this bug is pure archaeology.

**Prompt injection (adversarial, invisible in normal testing).** The system is flawless until a retrieved document or user paste contains "ignore previous instructions" and the agent obeys (Rung 9). Cornering it: reproduce by deliberately red-teaming — feed the injection through the same untrusted channel and watch the trace to see the model's instructions get overridden. The fix is architectural, not a prompt patch: isolate or scrub untrusted content, keep user-controlled text out of privileged context positions, and never let retrieved content carry the authority of a system instruction. Confirm with an adversarial case permanently added to the eval suite so the hole can't silently reopen. See [Hardening AI-Generated Code](../processes/hardening-ai-generated-code/_index.md).

**The cost runaway (financial symptom, logic cause).** The bill triples overnight; outputs look fine. Cornering it: the [cost meter](./tools.md) sorted to the tail finds the whale sessions; their traces reveal the mechanism — almost always an agent looping without a proper termination condition, or an unbounded validate-retry loop, or a context that accumulates until every call is enormous. The fix is a hard step-limit and termination check on the loop (Rung 6) and a bounded retry cap (Rung 5), plus the cost-per-session alert (Rung 10) so the *next* one pages you in minutes instead of surfacing on the invoice.

---

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves days.

**"The model is dumb, we need a bigger model."** The most expensive false trail in the domain. Nine times out of ten the model received a broken prompt — wrong chunks, contaminated context, a truncated history. Read the rendered prompt from the trace *before* you reach for a frontier model (Rung 3). Upgrading the model to fix a pipeline bug costs 10–100× more and doesn't fix it.

**"It's a prompt problem" (when it's retrieval).** A wrong RAG answer feels like a prompt-wording issue, so people tune the prompt for days. But if the answer was never in the retrieved chunks, the prompt was never the problem. Always run the retrieval cut first.

**Confidence read as correctness.** A fluent, specific, confident answer *feels* right and gets waved through; a hedged, terse one gets scrutinized. In LLM systems this instinct is inverted — confident hallucination (Rung 9) is the classic silent failure, and confidence carries no information about truth. Never let tone substitute for verification.

**"It passed, so it's fixed."** Non-determinism makes a single green run meaningless for an intermittent bug. One pass is not evidence; a failure-rate measurement across many runs is.

**"Nothing changed on our side."** True and misleading during model drift. The provider updated the model, or a dependency bumped a default. Pin the version and re-run a known case before concluding your code is innocent — the input to the model changed even if your code didn't.

**Blaming the last error in the log.** In an agent trajectory, the loudest, latest error is usually a *downstream* symptom of a quiet divergence several steps earlier. The last stack frame is where it *surfaced*, not where it *started*. Walk to the first divergence.

---

## When to stop debugging

Root-causing is a luxury of a stable system. When users are actively harmed — wrong answers shipping, an agent taking bad side effects, cost bleeding — a staff engineer *stops root-causing and stabilizes first*, then investigates from safety.

**Mitigate-first triggers.** Reach for stabilization the moment the failure is (a) causing real side effects (the agent is writing, deleting, sending, or paying wrong — Rung 7), (b) burning money on a runaway loop, or (c) affecting many users while your root cause is still hours away. In LLM systems, mitigation is usually fast and blunt: flip the offending tool behind an approval gate so nothing side-effecting executes without a human (Rung 7); roll back to the last known-good model version and prompt; lower the step-limit or kill the loop; or route the failing path to a safe fallback response. You can stabilize in minutes even when the root cause takes a day.

**Rollback-first is often correct.** Because prompts, model versions, and retrieval configs are (if you set up [tools.md](./tools.md) right) versioned artifacts, rolling the whole trio back to the last green eval state is frequently faster and safer than diagnosing forward. Roll back, confirm the eval suite goes green, *then* debug the bad version offline where it harms no one.

**Preserve evidence while you stabilize.** This is the discipline that separates a clean recovery from a repeat incident. Before you roll back or flip the gate, capture the failing traces (the rendered prompts, tool calls, and model reasoning), the exact model version and prompt hash, and a few reproducing inputs. Save them somewhere the rollback won't overwrite. The audit log the approval-gate work (Rung 7) told you to keep is exactly this evidence, already captured. Then stabilize freely — you can reproduce the bug offline from the saved traces, add it to the eval suite as a permanent regression case (Rung 8), and fix it under no time pressure. Stabilizing without preserving evidence just guarantees the same incident next week.

The staff judgment in one line: **protect the user first, preserve the evidence second, root-cause third — and never let the pressure to explain the bug keep a harmful system running.**

---

## See also

- [Tools](./tools.md) — the instrument panel every move here reaches for
- [Concepts ladder](./concepts.md) — the rungs whose failures this playbook diagnoses
- [L06: Agent Design](./lessons/L06-agent-design.md) — compounding error, loops, and termination
- [L09: Failure Modes](./lessons/L09-failure-modes.md) — hallucination, prompt injection, jailbreaks
- [L10: Productionizing](./lessons/L10-productionizing.md) — observability, cost control, and the alerts that catch runaways
- [RAG](../rag/_index.md) — retrieval rot and the retrieval-vs-generation cut
- [Hardening AI-Generated Code](../processes/hardening-ai-generated-code/_index.md) — the security layer for adversarial failures
