# Runtime Monitoring, Observability & Incident Response for AI

> You can't test your way to safety in a stochastic system — you need to see what the agent actually did at runtime, catch token-amplification and abuse as security events, and have a runbook for when a guardrail is bypassed.

**Tier:** Expert · **Lesson handle:** runtime-monitoring-and-incident-response

## Intuition

Every rung below this one has been about reducing the odds that something goes wrong: mapping the attack surface, threat-modeling it, shrinking exposure, cutting tool permissions to the bone, shipping a guardrail, and proving the guardrail holds under adversarial pressure with an eval harness. All of that work shares a hidden assumption — that if you do it well enough, you get to stop worrying. A stochastic system will not let you make that trade. The same guardrail that blocks an attack ninety-four times out of a hundred will, on some unlucky Tuesday, let the hundredth one through, and nothing in your L06–L07 work tells you the moment that happens. It only tells you the long-run rate.

Think about the difference between a smoke detector and a fire-rated door. The door is prevention — it's L06's guardrail, a fixed barrier that (mostly) stops the fire from spreading. The smoke detector is a different kind of control entirely: it doesn't stop anything, it notices. It assumes the fire might get past whatever containment you built, and its entire job is to make sure that when it does, someone finds out in seconds instead of hours. Most teams building AI features ship the door and skip the detector, because the door is the interesting engineering problem and the detector feels like plumbing. But the detector is what turns "we got compromised and didn't know for three weeks" into "we got compromised, caught it in the trace log nine minutes later, and pulled the token." This lesson is about building the detector — and writing down, in advance, what you do when it goes off.

There's a second, sneakier idea bundled into this rung: some of your telemetry isn't just for debugging, it's a security sensor in disguise. An agent that suddenly generates ten times its normal token volume isn't just costing you more money — that's what a prompt-injected loop, a jailbroken agent stuck retrying a forbidden action, or an attacker probing your system for a way to make it spend forever, all look like from the outside. A cost dashboard and an intrusion-detection system, for an LLM agent, are closer to the same artifact than people expect. Once you see token volume and tool-call-pattern shape as security signals rather than just ops metrics, you start alarming on things nobody else on the team thought to watch.

## What's actually happening

**Why prevention alone is insincere for AI systems.** A guardrail is a probabilistic filter wrapped around a probabilistic model. Even a well-built one (fail-closed, schema-constrained, regression-tested against a red-team corpus per L06/L07) has a catch rate, not a guarantee — and the eval harness that proves the catch rate is itself sampling a distribution, not certifying zero failures. Add to that: the threat landscape moves. A prompt-injection technique that didn't exist when you wrote your L03 threat model can exist next week. So the honest engineering posture is "prevention reduces likelihood; it does not reduce likelihood to zero," and the professional response to that fact is to build the second layer — detection and response — rather than pretend the first layer is sufficient.

**Observability for an agent is not the same problem as observability for a web service.** In a normal service, "what happened" is largely a call stack and a set of log lines tied to a deterministic code path — request came in, hit handler X, wrote row Y, returned 200. In an agentic system, "what happened" is a *trace of decisions*: which tool the model chose to call, what text it read before choosing, what arguments it passed, what came back, and what it decided to do next. None of that is implied by the code path, because the code path is "call the model" — the interesting behavior lives inside the token stream. If you don't explicitly capture that stream of tool calls and the context that produced them, an incident investigation runs into a wall: you know the model was invoked, and you know what it ultimately did, but you can't reconstruct *why*, which means you can't tell an honest injection from an honest mistake from a coincidence.

**The telemetry-vs-leakage tension is real and it's the same tension from L08.** The richest possible trace — full prompt, full tool output, full model response, on every call — is also the richest possible trove of exactly the sensitive data L08 taught you to keep out of logs. A telehealth system logging full LLM traces of a live translator session is one design decision away from writing PHI into a plaintext observability pipeline that a hundred engineers and third-party log-processors can read. So runtime monitoring for AI systems isn't "log everything" — it's a deliberate choice about which *shapes* of information you capture (tool name, argument schema conformance, source of the triggering text, decision outcome, timing) versus which *contents* you redact or hash before they ever reach the trace store. You are building telemetry that answers "what did the agent do and why" without also being an unredacted copy of the conversation.

**Some ordinary-looking metrics are actually security signals.** Three deserve names:

- *Token amplification / denial-of-wallet.* An agent that reads a hostile document and gets goaded into an enormous, looping, or repeated generation is spending your money on someone else's schedule. This can be a deliberate cost attack (an attacker's goal is just to run up your API bill) or a side effect of a successful injection that put the agent into a retry loop. Either way, a sudden spike in tokens-per-session or tokens-per-user, especially uncorrelated with any legitimate spike in usage, is a security event, not just a finance event.
- *Tool-call pattern shift.* Agents tend to have a "normal shape" — for a given task, they call roughly the same tools, in roughly the same rough order, with roughly bounded argument sizes. A session that suddenly calls a tool it's never called before, or calls a sensitive tool far more often than baseline, or passes an argument that doesn't look like the others, is worth flagging the same way an anomalous login pattern is worth flagging on a normal account.
- *Guardrail trip-rate.* Your L06 guardrail should be tripping at some low background rate from ordinary noisy input. A sustained spike in trip rate means either an active attack is being attempted repeatedly (someone probing for the gap) or something upstream changed and is now feeding the guardrail more suspicious input than before. A trip-rate spike is the guardrail equivalent of a smoke detector's own low-battery chirp — it's telling you to look, even if this particular event was blocked.

**Detection is worthless without a rehearsed response — that's the runbook.** The value of noticing an incident at minute nine instead of week three only materializes if the next steps are already decided instead of improvised live, under pressure, by someone reading Slack messages. A runbook is not a essay about security philosophy; it's an ordered, boring checklist: how do you know it's happening (detect), how do you stop it from getting worse right now (contain), how do you find out what actually occurred (investigate), and how do you make sure it can't happen the same way again (prevent, which for an AI system specifically means: add a case to the L07 eval corpus so the exact failure mode is now a regression test forever). The contain step for AI-native incidents usually has a distinctly AI-native shape too: pulling a human-in-the-loop lever (the decline gate stops approving actions), revoking a scoped token (mindex's PAT model), or disabling a tool rather than the whole system.

## The workflow (copy this)

This is the concrete sequence to run against your chosen system. Copy it as a checklist.

**Step 1 — Inventory what you can currently see.**
For your chosen system, list every place a trace or log is already emitted: application logs, MCP server logs, tool-call logs, any request/response capture around the model call itself. For each, note what fields it currently records. Be honest about gaps — most systems, including ones that work fine in production, have thinner AI-specific telemetry than they think.

**Step 2 — Design the reconstruction-quality telemetry.**
For each agent action, specify the minimal set of fields that would let a human reconstruct "what did the agent do and why" after the fact, without needing the raw sensitive content:
- Session/trace ID, timestamp, which agent/component acted
- Which tool was called, and a *schema-level* summary of its arguments (shape and size, not full content, unless the content is known-safe)
- The *source* of the triggering context — user input, a specific tool's prior output, a specific retrieved document — so an indirect-injection path is traceable
- The outcome: success, guardrail block, human decline, error
- Token counts in and out for that step (this is your amplification signal)
Mark explicitly, field by field, whether it can contain PII/PHI, and if so, whether it's redacted, hashed, or truncated before it's written.

**Step 3 — Name the AI-specific alarm signals and set thresholds.**
For your system, define at minimum:
- A token-amplification threshold (e.g., tokens-per-session or tokens-per-user beyond N× the observed baseline) that pages someone or auto-throttles
- A tool-call-pattern anomaly signal (new tool never seen for this task type, or call frequency beyond baseline)
- A guardrail trip-rate baseline and a "sustained spike" threshold
You do not need production-grade anomaly detection to pass this rung — you need to have *named the signal, the metric that carries it, and a threshold*, even a rough first-guess one, rather than leaving it as "we'd probably notice."

**Step 4 — Pick ONE concrete incident scenario and write the runbook for it.**
Don't write an abstract "AI incident response policy." Pick one specific, plausible incident for your chosen system — e.g., "a successful indirect prompt injection got an agent to attempt an unauthorized tool call," or "a session token-amplified into a cost spike," or "a secret or PII value appeared in a model output." Then write, as a literal ordered checklist:
1. **Detect** — which signal from Step 3 fires, and who/what sees it first
2. **Contain** — the specific, immediate action: which token gets revoked, which gate flips to deny-all, which session gets killed, which tool gets disabled
3. **Investigate** — which trace fields from Step 2 you'd pull, and what question each one answers
4. **Prevent recurrence** — the specific new case you'd add to the L07 eval corpus so this exact failure mode is now a permanent regression test

**Step 5 — Loop it back.**
Write one sentence connecting this runbook to L07: name the eval case this incident would produce, in the same format your eval corpus already uses. This is what makes the incident a durable improvement instead of a one-time fire drill.

**Step 6 — Write it up as `monitoring-and-runbook.md`.**
See the next section for the exact shape.

## Produce the artifact

Ben, pick your ONE chosen system from L01 (Shellphone/questboard is the strongest fit here, since it already has a real containment lever — the decline gate — and a real scoped-credential pattern from mindex worth reusing as a mental template even though mindex itself is a separate system). Produce `monitoring-and-runbook.md` with three parts.

**Part A — Telemetry spec.** A table: field name, what it captures, why it's needed for reconstruction, and whether/how it's redacted before storage. Cover at minimum: session/trace ID, tool called + argument shape, source of triggering context (which matters directly for tracing an indirect-injection path per L04), outcome (success / guardrail block / decline-gate reject), and token counts per step. Be explicit about what is deliberately *not* logged in full (e.g., full text of a scraped job listing, full contents of an applicant's resume) and why — tie this back to your L08 leakage audit rather than re-deriving it from scratch.

**Part B — Alarm signals.** Three named signals minimum, each with: the metric, a rough threshold or trigger condition, and what firing it should do (page a human, auto-throttle, auto-block). Include at least one token-amplification/cost signal and the guardrail trip-rate signal for whichever guardrail you shipped in L06.

**Part C — Incident runbook.** ONE concrete scenario, written as the ordered detect/contain/investigate/prevent checklist from Step 4 above, using real levers that exist on your chosen system (the decline gate flipping to deny-all, a token being revoked, a specific tool being disabled) — not generic "notify stakeholders" language. Close with the one-sentence loop-back to a new L07 eval case.

Where you genuinely don't know a concrete number — an actual observed token baseline, an actual trip-rate, whether a given log currently captures a field or not — write `[Ben: confirm the real ...]` rather than inventing a plausible-looking figure. A monitoring spec built on invented baselines is worse than an honest gap, because it will fail exactly when you need it, silently.

This file is one of the nine artifacts L10 assembles into the full security assessment, and the runbook you write here is a strong candidate for the "how would you attack / how would you respond" half of the L10 interview narrative — a rehearsed, concrete answer to "what happens when your guardrail fails" is rare and reads as senior.

## Pitfalls

**Logging everything "just in case."** The instinct to capture full prompts and full tool payloads because "we might need it during an investigation" directly recreates the L08 leakage problem inside your monitoring stack. A trace store with unredacted PHI in it is now a second copy of your most sensitive data, held by whatever logging vendor or dashboard tool you use, usually with weaker access controls than the primary system. Design the redaction *into* the telemetry schema, not as a cleanup pass you'll do later.

**Confusing dashboards with detection.** A Grafana panel that a human has to remember to look at is not an alarm. If a signal matters enough to name in Part B, it needs a threshold and an owner who gets paged, not just a line on a chart that only gets read after something has already gone wrong.

**Writing a runbook nobody could execute during an actual incident.** "Investigate the logs" is not a step. A real runbook step names the exact trace field, the exact query, the exact person or role, and the exact button/command that contains the incident. If your Step 4 output reads like policy prose instead of a checklist a tired on-call engineer could follow at 2am, it isn't done.

**Treating token amplification as purely a cost problem.** It is easy to file "tokens spiked" under finance/ops and never connect it to security. The mistake costs you the fastest, cheapest signal you have that something adversarial is happening, because a runaway or looping agent is *exactly* what several classes of successful attack look like from the outside, and it's usually visible in cost data before it's visible anywhere else.

**Building the runbook for an incident you can't actually contain.** If your "contain" step assumes a lever that doesn't exist on your real system — a kill switch you haven't built, a token-revocation path that isn't wired up — the runbook is fiction. Better to write a smaller, real runbook (even "the only real containment we have today is manually stopping the process") and flag the gap honestly than to describe a response capability you don't have. That gap, named honestly, is itself useful output for L10.

**Skipping the L07 loop-back.** A runbook that ends at "investigate" instead of "and here's the new eval case this becomes" throws away the compounding value of the whole exercise. The entire point of treating incidents as inputs to L07 is that your defenses get monotonically better instead of re-learning the same lesson on the next occurrence.

**Assuming the guardrail's L07 catch-rate means you don't need this rung.** A 94% catch rate is a promise about the long run, not about right now. The 6% is exactly what this rung exists to catch when prevention alone doesn't.

## Terms used

**Token amplification** — an agent generating or looping far beyond what a task needs, whether by attack or malfunction; both a cost/denial-of-wallet signal and a runtime intrusion signal to alarm on.

**Denial-of-wallet** — an abuse attack that runs up cost rather than downing the service, by driving an LLM agent to generate or loop expensively.

**Guardrail trip-rate** — how often a shipped guardrail (L06) fires; a sustained spike above baseline is itself a security signal, separate from whatever the guardrail is protecting against.

**Trace / telemetry** — the recorded sequence of an agent's tool calls, decision points, and outcomes, captured so a human can reconstruct after the fact what the agent actually did and why.

**Decline gate** — Shellphone's human-in-the-loop control; in an incident, flipping it to deny-all is a real containment lever, not a hypothetical one.

**Fail closed** — the property (from L06) that a control defaults to the safe outcome when uncertain; a runbook's containment step is a fail-closed action taken deliberately, on purpose, in response to a detected event.

**Regression / eval case** — (from L07) a permanent addition to the adversarial corpus; the mechanism by which an incident becomes a fix that can't silently be un-fixed by a later change.

## Going deeper

For the least-privilege containment levers this runbook leans on — the decline gate and scoped-token revocation — see [./L05-tool-use-abuse-and-least-privilege.md](./L05-tool-use-abuse-and-least-privilege.md). For what belongs and doesn't belong in the telemetry you design in Part A, see the leakage audit at [./L08-data-leakage-and-the-ai-supply-chain.md](./L08-data-leakage-and-the-ai-supply-chain.md). For how a new eval case gets added and scored, see [./L07-red-teaming-and-evals-as-test-suite.md](./L07-red-teaming-and-evals-as-test-suite.md). This artifact feeds directly into the assembled assessment at [../rubric.md](../rubric.md) and [../concepts.md](../concepts.md), and terms above are defined in full in [../dictionary.md](../dictionary.md).
