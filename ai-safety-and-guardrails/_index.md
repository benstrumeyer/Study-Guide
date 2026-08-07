# AI Safety & Guardrails

> Keeping LLM features safe and on-rails in production.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Output Is Untrusted Input](./lessons/L01-output-is-untrusted-input.md) | The core trust shift: an LLM's output is untrusted input to whatever consumes it, and everything the model reads is attacker-influenceable text. |
| 2 | [The Threat Map: OWASP Top 10 for LLMs](./lessons/L02-owasp-llm-threat-map.md) | The OWASP Top 10 for LLM Applications (OWASP Foundation) as shared vocabulary for the recurring failure classes, and triaging which a feature is exposed to. |
| 3 | [Prompt Injection & Jailbreak Defense](./lessons/L03-prompt-injection-and-jailbreak-defense.md) | Jailbreak vs injection, direct vs indirect, the instruction hierarchy, and why shared-channel input means defense is layered damage-limitation, not a filter. |
| 4 | [Output Validation & Schema Enforcement](./lessons/L04-output-validation-and-schema-enforcement.md) | Structured output plus validation that fails closed, and the sink families (HTML, SQL, shell, URL, tool args) that make raw model text dangerous. |
| 5 | [Grounding & Hallucination Mitigation](./lessons/L05-grounding-and-hallucination-mitigation.md) | Retrieval grounding, traceable citations, faithfulness vs correctness, and designed refusal over confident fabrication. |
| 6 | [PII, Secrets & Content Moderation](./lessons/L06-pii-secrets-and-content-moderation.md) | Input minimization, output screening for leaked PII/secrets/system-prompt, moderation on both directions, and the disclosure channels (system-prompt leak, extraction, cross-tenant). |
| 7 | [Bounding Agency & Tool Use](./lessons/L07-bounding-agency-and-tool-use.md) | Least-privilege tools, human-in-the-loop confirmation gates, allow/deny lists, sandboxing, and the cardinal rule that controls live outside the model. |
| 8 | [Rate Limits & Abuse Control](./lessons/L08-rate-limits-and-abuse-control.md) | Per-user/tenant limits, token and cost caps, denial-of-wallet and model DoS, and abuse-pattern detection that fails safe. |
| 9 | [Logging, Audit & Red-Teaming](./lessons/L09-logging-audit-and-red-teaming.md) | Reconstructable audit trails for AI decisions, keeping sensitive data out of logs, and adversarial red-teaming turned into durable regression evals. |
| 10 | [Defense-in-Depth Guardrail Architecture](./lessons/L10-defense-in-depth-guardrail-architecture.md) | Layered controls where a single bypass is contained, placing each control at the right boundary, threat-modeling AI features, and structural controls over theater. |
