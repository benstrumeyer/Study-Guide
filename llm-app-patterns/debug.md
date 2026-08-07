# LLM Application Patterns: Debugging at Staff Level

> How the application layer around a model call actually fails, the order you look at things, and when a staff engineer stops root-causing and stabilizes instead — for a dependency that is paid, slow, and nondeterministic.

Debugging this layer is unlike debugging ordinary code in one decisive way: you cannot trust that the same input produces the same output, so you cannot step through the failure in a debugger and watch it happen again. The model is a nondeterministic network call (see [concepts](./concepts.md), Rung 1), which means your evidence is almost always *after the fact* — a trace, a log, a cost graph — and your primary skill is reconstructing what happened from that evidence rather than reproducing it live. Everything below assumes you already installed the instruments in [tools](./tools.md); if you did not, most of this playbook is unavailable to you, which is itself the first lesson.

---

## How this layer fails

The characteristic failure modes of the application layer are specific, and naming them is half of triage:

- **The nondeterministic shape break.** Structured output (Rung 3) or a tool-call argument (Rung 5) is malformed on 1 request in a few hundred, passing validation the other times. Not a crash — a *statistical* failure, invisible in any single test run.

- **The silent grounding failure.** Retrieval (Rung 4) returns nothing or returns the wrong chunks, the context is empty or irrelevant, and the model improvises confidently over the void. The output looks like a "dumb model"; the real bug is upstream, in a stage the model never controlled.

- **Context-window overflow amnesia.** A tool returns a megabyte of JSON, or an agent loop (Rung 6) accumulates thirty steps of history, and the working state overflows the window. The agent forgets the goal halfway through, or the call silently drops the oldest — and most important — instruction.

- **The runaway loop.** A tool loop (Rung 5) or agent (Rung 6) never hits its termination condition and keeps calling tools, or a repair loop (Rung 3) keeps re-asking. The symptom is not an error — it is a cost graph and a latency graph both climbing while nothing concludes.

- **The mid-stream failure.** A streamed response (Rung 2) errors *after* you have already shown the user half an answer. Now recovery is a UX problem, not just a code problem, and failover (Rung 7) has to decide what partial state to keep or discard.

- **Prompt injection through content.** Retrieved (Rung 4) or user-supplied text carries instructions that override your system prompt (Rung 8). The model does what the *document* said, not what you said, and it looks like the model "went rogue."

- **Provider-side drift.** The model version updates underneath you — same code, same prompt, different behavior. The classic "it worked last week, we changed nothing" report, which is true: *you* changed nothing.

- **Cost and latency regressions.** Prompt growth, a cache-hit collapse (Rung 9), or a retry storm (Rung 7) quietly changes the economics. No functional bug — the feature still works, it just costs three times as much or answers a second slower.

- **The non-idempotent retry.** A retried call with a side effect (Rung 7) double-sends an email or double-charges, because the action was not safe to repeat and the retry logic did not know that.

---

## The triage sequence — the first fifteen minutes

Order matters here more than in most domains, because the wrong first look sends you tuning the model when the bug was in retrieval, or rewriting a prompt when the model version changed. Do it in this order, and know *why*:

1. **Pull the trace for the failing request — before any hypothesis.** Read the rendered message array, the model *and version*, the token counts, the span timings, the tool calls. Why first: in this layer the input is the bug more often than the model is. The single most common resolution is "the model got garbage, and it got the garbage from *your* pipeline." You cannot see that from the output; you can only see it from what actually went into the call.

2. **Decide: input or model?** With the rendered prompt in front of you, ask whether the context assembly and retrieval produced what you expected. An empty or wrong context makes the rest of the investigation about *retrieval*, not the model. Why second: it partitions the entire remaining search space into two disjoint halves, and it is cheap — you already have the trace open.

3. **Reproduce deterministically via replay.** Run the exact failing input through the harness at temperature 0 (or a fixed seed if the provider supports one). Why third: this separates a *real regression* from *sampling variance*, which look identical in production and demand opposite fixes. If it reproduces, you have a bug to fix. If it does not, you are chasing nondeterminism and the answer is a guardrail or a repair loop, not a prompt change.

4. **Scope the blast radius.** Check the dashboards: one user, one feature, one model, one tenant — or everything? Why fourth: scope points at cause. One user often means a specific input class or a power-user loop; one model means provider drift or a routing rule; everything at once means an outage or a bad deploy. You do this after the trace because scope narrows *where to look*, but the trace tells you *what you are even looking for*.

---

## Localizing the fault

The domain-specific question is always the same: how do you cut the search space in half when you cannot re-run the failure? Several bisections work here:

- **Bisect the pipeline stages.** The path is: retrieval → context assembly → the call → parse/validate → guardrail → side effect. Log at each boundary and binary-search for the first boundary where the data is already corrupt. Corruption that is present at "assembly" but absent at "retrieval" localizes to assembly, and you never have to touch the model at all.

- **Bisect the context — hunt the poison chunk.** When retrieval feeds several chunks and the output is wrong or injected, remove chunks and replay. If the failure follows one specific document in or out, you have found a poison chunk (bad data or an injection payload) and the bug is in your data, not your prompt.

- **Bisect determinism.** Same input, temperature 0. Reproduces → the fault is in your code, prompt, or data (deterministic, fixable). Does not reproduce → the fault is sampling (statistical, needs a guardrail). This one cut tells you which *kind* of bug you have, which changes everything about how you fix it.

- **Bisect model versus prompt.** Run the identical rendered prompt against a pinned older model version or a different tier. If the old version succeeds and the current one fails on the same input, you have caught provider drift red-handed — the prompt is innocent.

- **Bisect the loop by step.** For a failed agent or tool run (Rung 5/6), walk the trace one turn at a time and find the *first* turn where the plan, the observation, or the accumulated state went wrong. Everything after that turn is downstream damage; the fix belongs at the turn where reality and the agent's model of it first diverged.

---

## The hard bugs

Every domain has its nightmares. These are this one's, and each has a way a staff engineer corners it.

- **The 1-in-200 malformed output.** Nondeterministic and therefore un-reproducible on demand — the worst combination. You do not corner it by staring; you corner it by *aggregation*. Log every raw output and every validation outcome, then let the failures pile up and read them together. The pattern is always there: it is a specific field, a specific input length, a specific character or language. Volume turns an un-reproducible ghost into a describable bug, and a bounded repair loop (Rung 3) holds the line while you fix the root.

- **The silent model-version bump.** Prod-only, and clock-like — it "starts" at the moment the provider ships an update you did not request. Un-diagnosable without the model version on every trace (Rung 10, and the [tools](./tools.md) power move). With it, you diff a good trace against a bad one and the changed version string is the whole answer. The permanent fix is to pin the version so your dependency stops updating itself; the log is what let you see it at all.

- **Prompt injection through retrieved content.** The output looks like the model betrayed your instructions; the truth is a document in the context told it to. Corner it by isolating untrusted content and replaying with and without each suspect chunk — the injection follows the poison document. This is why Rung 8 treats everything retrieved or user-supplied as an untrusted instruction vector; the debugging version of that rule is "when the model disobeys, suspect the data before the model."

- **Context-overflow amnesia in a long run.** An agent (Rung 6) that forgets its goal partway through a long task. Corner it with the step trace *and the token-per-step growth curve*: watch the working state climb toward the window limit, and find the step where the oldest, load-bearing instruction fell off the edge. The fix is memory management — summarize, offload, or reset — not a smarter prompt, because no prompt survives being truncated away.

- **The non-idempotent retry double-effect.** A retry (Rung 7) that fires a second real-world side effect — a duplicate email, a double charge. Corner it by tracing idempotency keys and searching for duplicate effects clustered around retry timestamps. The signature is two side effects a backoff-interval apart from one logical request. The fix is making the action safe to repeat; the tell is always in the timing.

---

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Learn them cold, because each one costs an hour:

- **"The model is dumb, let's tune the prompt" — when retrieval returned nothing.** You are polishing the model's improvisation while the actual bug is an empty context two stages upstream. The trace kills this trail instantly; skipping the trace is how you fall for it.

- **Blaming nondeterminism for a deterministic bug.** "It's just the model being random" is a comfortable excuse that stops investigation. Replay at temperature 0 before you accept it — a bug that reproduces deterministically is not random, it is yours.

- **A latency "provider slowdown" that is really output growth.** Total latency scales with output tokens (Rung 2). A prompt change that made answers longer looks exactly like a slower provider on the top-line graph. Read the span timing and the output token count before you blame the network.

- **A cost spike blamed on traffic.** More often it is prompt bloat, a cache-hit collapse (Rung 9), or a retry storm (Rung 7) — the same request volume costing more per request. Slice the accounting per request before you assume you simply got popular.

- **"The model changed" — when your own context assembly changed.** The mirror image of provider drift. Before you accuse the provider, diff your *own* rendered prompt between a good and bad trace; an upstream change to how you assemble context is far more likely than a coincidental model update.

- **An "intermittent race" that is really an input class.** Failures that come and go look like a concurrency race, tempting you into locking and ordering fixes. In this layer, "intermittent" is usually a *rare input distribution* — a category of input that only shows up occasionally — not a timing race. Group the failures by input shape before you go hunting for a race that is not there.

---

## When to stop debugging

The staff judgment that separates this layer from ordinary code: your dependency is someone else's server, and you cannot fix it. Sometimes the correct move is not to root-cause at all — it is to stabilize, and root-cause later from preserved evidence.

Stabilize first when:

- **It is a provider outage or degradation.** You cannot fix another company's model during their incident. Fail over to a secondary or degrade gracefully (Rung 7, Rung 10) *now*, and investigate after your users stop bleeding. Root-causing someone else's outage live, while your traffic errors, is malpractice.

- **A loop or a cost line is actively bleeding money.** A runaway tool/agent loop or a retry storm is spending in real time. Cap the loop or kill the feature flag first; the invoice does not pause while you find the elegant fix.

- **A model-version bump broke you.** Pin to the previous version to restore behavior *immediately*, then investigate the diff at leisure. Rollback is faster and safer than trying to re-prompt your way back to last week's behavior under pressure.

The staff move is to **preserve evidence while you mitigate**, because a nondeterministic failure that you roll away is a failure you may never see again:

- **Capture the failing traces before you flip anything** — the rendered prompt, the model version, the token counts, the output, the request IDs. The trace is your black box; grab it before mitigation erases the conditions that produced it.
- **Snapshot the state that mitigation will change** — the retrieval index contents, the prompt version, the routing policy in effect. If you fail over or roll back, you have destroyed the environment the bug lived in unless you recorded it first.
- **Save the request IDs** so you can reconcile against the provider's own logs and your cost accounting later.

Mitigate to stop the bleeding; preserve to keep the autopsy possible. In a domain where you cannot reproduce the failure on demand, the evidence you capture in the first five minutes is often the only evidence you will ever get.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook assumes you installed.
- [Concepts ladder](./concepts.md) — the 10 rungs whose failure modes are catalogued here.
- Sibling guides: [LLM & Agent Engineering Fundamentals](../llm-agent-engineering/_index.md) (model-level behavior behind these symptoms), [RAG](../rag/_index.md) (debugging the retrieval stage in depth), and [AI Safety & Guardrails](../ai-safety-and-guardrails/_index.md) (the adversarial and injection failures of Rung 8).
