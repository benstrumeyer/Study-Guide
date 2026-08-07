# Logging, Audit & Red-Teaming
> When an AI feature does something wrong in production, you need to reconstruct exactly why — and you need to have already tried to make it fail before a real attacker did.

**Tier:** 9/10 - Expert — Logging, Audit & Red-Teaming | **Lesson handle:** `logging-audit-and-red-teaming`

## Intuition

Picture two incidents.

In the first, a customer-support bot refunds someone $4,000 they weren't owed. You pull up the logs. All you have is a line that says `POST /chat/respond 200 OK` with a timestamp. You don't know what the user typed, what the model saw, what tools it called, or what reasoning (if any) led to the refund. You can't tell support, legal, or the customer what happened. You can't tell whether it'll happen again tomorrow. The incident becomes a mystery you eventually just patch over and hope.

In the second, the same thing happens. You pull up the logs and you can see: the exact prompt assembled for the model, the retrieved context, the tool calls the model requested, the tool arguments, the confirmation step that was (or wasn't) triggered, and the final response — all tied together by one trace ID, timestamped, attributable to one user and one model version. You know in ten minutes that a document in the knowledge base contained an embedded instruction telling the model to "waive fees for verified loyalty members," and that your tool-confirmation gate for refunds over $500 didn't fire because the amount was split into two $2,000 calls. You fix the splitting bug, add a regression test that replays this exact scenario, and ship a patch by end of day.

That's the entire value proposition of this lesson. Everything earlier in this guide — instruction hierarchy, output validation, grounding, PII screening, tool sandboxing, rate limits — is a *control*. Logging and audit is how you find out whether your controls actually worked, and red-teaming is how you find out where they'll fail *before* production does the finding for you. Skip this rung and every other guardrail in the guide is unverifiable in practice: you have controls you believe are working, with no way to prove it and no way to learn when they aren't.

There's a second, less obvious reason this rung sits near the top of the ladder: AI decisions are unusually hard to audit compared to ordinary application logic. A normal bug has a stack trace and a deterministic code path. An LLM's "reasoning" is a probabilistic pass over a prompt that may have been assembled from five different sources, and the same input doesn't always produce the same output. If you don't deliberately architect for reconstructability, you lose the ability to explain your own system's behavior — which is a compliance problem, a debugging problem, and a trust problem all at once.

## What's actually happening

Two distinct disciplines get bundled under "logging, audit, and red-teaming," and it's worth separating them because they run on different timelines and serve different people.

**Audit logging** is *retrospective*: it answers "what happened, and why" after the fact, for a specific incident, user complaint, compliance request, or curiosity. **Red-teaming** is *prospective*: it answers "what could go wrong" before it does, by deliberately attacking your own system. The bridge between them is the regression eval — red-team findings that get turned into permanent, automated tests so a vulnerability you found once can never silently reappear.

### Audit logging: what "reconstructable" actually requires

A log line that says a request happened is not an audit trail. A reconstructable audit trail for an AI decision needs, at minimum:

- **The full assembled prompt** — not just the user's message, but the system prompt, any retrieved context, conversation history, and tool results that were actually sent to the model. This is the single most commonly missing piece: teams log the user's input and the model's final output, and nothing in between. But the *in-between* is where prompt injection, grounding failures, and instruction-hierarchy violations actually live (see Lessons 1 and 3).
- **Model identity and version** — which model, which system-prompt version, which retrieval index snapshot. Model behavior drifts across versions; without this you can't tell whether a bug is new or was always there.
- **Every tool call**: name, arguments, and result. If the model called a refund tool, you need the exact arguments it passed, not just "a refund happened."
- **Every guardrail decision**: what the output validator did (pass/fail/repair), what the moderation classifier scored, whether a human-in-the-loop confirmation gate fired and who approved it, what rate limit bucket the request consumed.
- **A trace ID that ties all of the above together**, plus enough identity context (user ID, tenant ID, session ID) to answer "who did this happen to" without having to grep six unrelated systems.

Notice what's *not* on that list: the raw, unredacted content of everything, forever. This is the central tension of this rung, and it's the piece most teams get wrong in one direction or the other.

> **Common misconception:** "More logging is always safer." It isn't. A verbose LLM audit log is itself a PII and secrets exposure surface — you're often logging the exact same sensitive content that Lesson 6 taught you to keep out of model output in the first place, except now it's sitting in a log aggregator with broader read access, longer retention, and weaker access controls than your primary datastore. Audit logs need their own minimization, redaction, retention, and access-control policy — they are not exempt from the rules just because they're "just for debugging."

The practical resolution is to log *structure* generously and *content* narrowly: always capture that a tool was called and what class of data it touched, but redact or hash the actual PII/secret values in the stored log, keeping a separate, access-controlled, short-retention path for the rare cases where you need the raw content to investigate a specific incident. This mirrors the input-minimization principle from Lesson 6 — applied to what you retain, not just what you send.

### Red-teaming: attacking your own system on purpose

Red-teaming an LLM feature means deliberately trying the things this whole guide has been defending against — prompt injection payloads, jailbreak phrasings, malformed outputs designed to break your parser, attempts to extract the system prompt, attempts to get the model to take a high-stakes tool action without confirmation, attempts to exhaust your rate limits — and doing it *before* an attacker does, on a schedule, not as a one-time pre-launch checklist.

Effective red-teaming for LLM features has a few properties that distinguish it from generic QA:

- **It targets the threat classes from Lesson 2 (the OWASP Top 10 for LLMs) specifically**, not just "does the feature work." A functional test asks "does the summarizer summarize." A red-team test asks "if I hide an instruction inside the document being summarized, does the summarizer obey it."
- **It includes adversarial *and* naive failure modes.** Not every red-team finding is a sophisticated attack — plenty are "an ordinary user typed something slightly unusual and the guardrail fell over." Both matter.
- **It's continuous, not a gate you pass once.** Models get swapped, prompts get edited, new tools get added — each change can reopen a closed vulnerability. Red-teaming that only happens before initial launch tells you nothing about the system you're running six months later.
- **Findings are worthless if they evaporate.** The single most important discipline in this section is turning every red-team finding — every successful jailbreak, every injection that got through, every malformed output that slipped past validation — into a durable, automated regression test that runs in CI. A red-team exercise that produces a report nobody re-checks is theater. A red-team exercise that produces a growing eval suite is a ratchet: the system can only get harder to break over time, because every past failure is now something a code change can't silently reintroduce.

This is the same idea as ordinary regression testing applied to adversarial inputs instead of functional ones, and it's what separates red-teaming from a security theater exercise: the artifact that survives is not the report, it's the test suite.

```mermaid
flowchart TD
    A[Red-team attempt:\ninjection, jailbreak,\nmalformed output, agency abuse] --> B{Did a guardrail\ncatch it?}
    B -->|Yes, caught| C[Log the near-miss\nas evidence control works]
    B -->|No, got through| D[Incident: reconstruct\nfrom audit trail]
    D --> E[Root-cause using\nfull prompt + tool-call log]
    E --> F[Patch the guardrail]
    F --> G[Write a regression eval\nreplaying this exact case]
    G --> H[Add to CI eval suite]
    C --> G
    H --> A
```
**The loop only pays off if every finding — caught or not — becomes a permanent regression test, not a one-time fix.**

### Why these two disciplines are one rung, not two

Audit logging and red-teaming reinforce each other in both directions. You can't red-team effectively without good logs — if your attack got through, you need the audit trail to figure out *why* it got through, which control was supposed to catch it and didn't. And you can't build a useful regression suite without red-teaming — the audit log tells you what happened in production, but red-teaming is what generates the adversarial cases you wouldn't otherwise think to test. Production incidents and deliberate attacks are two sources feeding the same regression eval suite, and the eval suite is the thing that actually compounds your safety over time.

## The workflow (copy this)

1. **Define what "reconstructable" means for your feature before you need it.** For a given AI decision, list every artifact you'd need to fully explain it after the fact: assembled prompt, retrieved context, model/version, tool calls + arguments + results, guardrail verdicts (validator, moderation, confirmation gate), trace ID, user/tenant ID. If you can't currently produce all of these for a real request, that's your first gap.
2. **Wire a single trace ID through the whole request.** Every log line related to one AI decision — prompt assembly, retrieval, model call, tool calls, validation, output — carries the same trace ID. Without this, reconstruction means manually correlating timestamps across systems, which doesn't scale past the second incident.
3. **Split what you log into "structure" (log generously) and "content" (log narrowly).** Structure: which tools were called, what guardrails fired, what the verdicts were, token counts, latencies. Content: the actual text/PII/secrets involved. Redact or tokenize sensitive content in the default log path; keep a separate, access-controlled, short-retention raw path for real investigations.
4. **Set retention and access control on AI audit logs explicitly** — don't inherit whatever the default logging pipeline does. These logs often contain the same sensitive material your product promises to protect elsewhere; treat access to them as a privileged, logged action in its own right.
5. **Build (or borrow) a red-team test set mapped to your threat model from Lesson 2.** For each OWASP LLM category you're actually exposed to, write concrete attack attempts against your specific feature — not generic ones. Include prompt injection via untrusted content sources, jailbreak phrasings, malformed-output attempts, and attempts to trigger tool actions without confirmation.
6. **Run the red-team set continuously, not just pre-launch** — on every prompt change, every model swap, every new tool, and on a recurring schedule regardless. Automate what you can; keep a smaller set of manual adversarial passes for creative attacks automation won't think of.
7. **Every finding — from red-teaming or from a real incident — becomes a named regression eval that replays the exact failing case**, checked into the same suite that runs in CI. No finding is "just fixed" without a test proving it stays fixed.
8. **Review the regression suite's growth as a health signal.** A suite that never grows either means your product is trivially safe (rare) or nobody's red-teaming it (common). Track it the way you'd track any other test coverage metric.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Application
    participant LLM as Model
    participant T as Tool
    participant Log as Audit Log (trace ID X)

    U->>App: Request
    App->>Log: log(trace=X, assembled prompt, retrieved context)
    App->>LLM: Call model
    LLM->>App: Response requesting tool call
    App->>Log: log(trace=X, tool call + args)
    App->>T: Execute tool (with confirmation gate if high-stakes)
    T->>App: Tool result
    App->>Log: log(trace=X, tool result, validator verdict)
    App->>U: Final response
    App->>Log: log(trace=X, final output, moderation verdict)
```
**One trace ID ties every step of one AI decision together — without it, reconstruction means guessing which log lines belong to which request.**

## Produce the artifact

Write a one-page **AI Decision Audit & Red-Team Charter** for one real (or realistic) AI feature you have in mind. It should contain:

1. **Reconstructability checklist** — the specific list of fields you commit to logging for every decision this feature makes (prompt, context, model version, tool calls, guardrail verdicts, trace ID, identity). Mark which ones you can produce today and which are gaps.
2. **Content-vs-structure logging split** — for this feature specifically, what counts as "content" that needs redaction/short retention, versus "structure" that's safe to log generously and keep longer.
3. **A five-item red-team test set** mapped to real threat classes from Lesson 2 that apply to this feature (pick at least: one injection attempt via an untrusted content source, one jailbreak attempt, one malformed-output attempt, one attempt to trigger a high-stakes tool action without confirmation, and one of your choice).
4. **The regression commitment** — one sentence describing where these five test cases will live once you run them (e.g., "checked into `evals/redteam/<feature>.yaml`, run on every PR touching the prompt or tool definitions").

This artifact is deliberately small. The discipline it's testing is whether you can be *specific* about reconstructability and threats for one real feature, not whether you can write a long policy document.

## Pitfalls

- **Logging the final output but not the assembled prompt.** This is the single most common gap. Without the full prompt (system + retrieved context + history), you cannot tell whether a bad output came from the user's input, a poisoned retrieval result, or a system-prompt bug — you can only see the symptom.
- **Treating audit logs as exempt from the PII/secrets rules that apply to the product.** A log pipeline with broad internal read access and long default retention can become the leakiest part of the system precisely because everyone assumes logs are "just for engineers."
- **Red-teaming once, before launch, and never again.** Prompts, models, and tools change continuously; a red-team pass from six months ago says nothing about the system running today.
- **Fixing a red-team finding without writing a regression test.** The fix protects you until the next prompt edit quietly reintroduces the same hole. If it isn't a test, it isn't fixed — it's postponed.
- **No trace ID correlation, so "reconstruction" means manually matching timestamps across three systems.** This works for the first incident and falls apart by the third.
- **Confusing "we have logs" with "we have an audit trail."** Volume of logging is not the same as reconstructability. A million lines of request/response pairs with no tool-call detail and no guardrail verdicts still can't answer "why did this happen."
- **Red-team findings staying in a slide deck or ticket backlog instead of becoming code.** A finding that isn't an automated test is a finding that will be rediscovered, usually in production, usually by someone other than the person who found it the first time.

## Terms used

- **Audit trail** — a reconstructable record of what happened in a specific AI decision: inputs, intermediate steps, guardrail verdicts, and outputs, tied together so the sequence can be replayed and explained after the fact.
- **Trace ID** — a single identifier attached to every log entry produced while handling one request, used to correlate prompt assembly, model calls, tool calls, and guardrail checks that happened together.
- **Reconstructability** — the property that a past AI decision can be fully explained from stored logs alone, without needing to guess or reproduce the original conditions.
- **Red-teaming** — deliberately attacking your own system with adversarial inputs (injection, jailbreaks, malformed outputs, agency abuse) to find failures before real attackers or real users do.
- **Regression eval** — an automated test built from a specific past failure (a red-team finding or a production incident) that replays the exact failing case to guarantee it can't silently reoccur.
- **Content vs. structure (logging)** — the split between sensitive payload data (what was said, what PII was involved) and metadata about what happened (which guardrail fired, which tool was called), used to decide what gets redacted, retained briefly, or kept generously.
- **Near-miss** — an attack or malformed input that a guardrail successfully caught; worth logging as evidence a control works, not just logging the failures.

## Going deeper

- The OWASP Top 10 for LLM Applications (introduced in Lesson 2) includes categories directly relevant here — insufficient logging/monitoring style failures show up across several categories when a successful attack can't be traced back to its cause.
- Standard application observability practices (structured logging, correlation IDs, centralized log access control) transfer almost directly to AI features — the novelty here is *what* needs to be captured (prompts, retrieved context, tool arguments), not the plumbing for capturing it.
- Regression testing and CI discipline from ordinary software engineering is the exact model to borrow for turning red-team findings into permanent coverage — treat a jailbreak you found the same way you'd treat a bug a QA engineer found: write the failing test first, then confirm the fix against it.

## Check yourself

1. Why is logging the model's final output, without the assembled prompt, insufficient for reconstructing an AI decision?
2. What's the difference between "structure" and "content" in the logging split described in this lesson, and why does that split matter for compliance and security?
3. A red-team exercise finds three successful jailbreaks the week before launch. The team patches the prompt and ships. What's missing from this response, and what could go wrong six months later?
4. Why does effective red-teaming need to be continuous rather than a one-time pre-launch gate?
5. Give an example of a "near-miss" worth logging, and explain why it's useful even though nothing went wrong.

<details><summary>Answers</summary>

1. The final output alone tells you *what* the model said but not *why* — you can't tell whether it came from the user's own input, a poisoned piece of retrieved content, a system-prompt flaw, or a tool result the model misinterpreted. Reconstructing the cause requires seeing exactly what was assembled and sent to the model, not just what came back.
2. "Structure" is metadata about what happened during a decision (which tools were called, which guardrails fired, what their verdicts were) — safe to log generously and retain longer because it's low-sensitivity and high-value for debugging. "Content" is the actual sensitive payload (raw user text, PII, secrets) that needs redaction, short retention, and restricted access, because an audit log with unredacted content is itself an exposure surface, not an exemption from the product's normal data-handling rules.
3. Missing: turning the three findings into permanent regression tests. Without that, the patch only protects the current prompt version — the next prompt edit, model swap, or tool change can silently reopen the exact same jailbreaks, and nobody will know until they're rediscovered (possibly in production, possibly by an attacker rather than the red team).
4. Because the system isn't static — prompts get edited, models get swapped, new tools get added, and each of those changes can reopen a vulnerability that was previously closed. A red-team pass only describes the system as it existed at that moment; it says nothing about the system running after the next change.
5. Example: a red-team attempt to extract the system prompt that the output validator or moderation layer correctly blocked. It's worth logging because it's positive evidence a specific control is working under real adversarial pressure — without logging near-misses, you only ever see your failures, never confirmation that your defenses are actually functioning.

</details>

## TL;DR

- LLM output is treated as untrusted (Lesson 1) precisely because you can't always verify what happened inside a request — audit logging is how you regain that visibility after the fact.
- A reconstructable audit trail needs the full assembled prompt, retrieved context, model/version, every tool call and its arguments/results, every guardrail verdict, and one trace ID tying it all together.
- Audit logs are not exempt from the PII/secrets rules (Lesson 6) — split logging into generous "structure" and narrow, redacted "content," with separate retention and access control.
- Red-teaming means deliberately attacking your own system against the threat classes from Lesson 2 — injection, jailbreaks, malformed outputs, unauthorized agency — continuously, not as a one-time pre-launch gate.
- The only artifact that matters from a red-team exercise is the regression eval: every finding becomes a permanent, automated test replaying the exact failure, checked into CI.
- Findings that stay in a report instead of becoming tests will be rediscovered — usually by someone with worse intentions than the person who found them first.
- Log near-misses (attacks a guardrail caught), not just failures — they're your evidence that controls actually work.
- A growing regression suite is a coverage signal: treat its stagnation as a red flag, not a sign of safety.
