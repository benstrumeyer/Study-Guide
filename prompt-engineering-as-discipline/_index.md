# Prompt Engineering as a Discipline

> Treating prompts as versioned, tested code.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What a Prompt Actually Is](./lessons/L01-what-is-a-prompt.md) | A prompt is the full text the model conditions on and continues probabilistically — so ambiguity in words becomes ambiguity in output; write specific, direct instructions. |
| 2 | [Structure and Roles: The Anatomy of a Prompt](./lessons/L02-prompt-anatomy-and-roles.md) | Use system/user/assistant roles deliberately and the role-task-context-format skeleton, walling instructions off from data with delimiters. |
| 3 | [Few-Shot and In-Context Examples](./lessons/L03-few-shot-and-in-context-examples.md) | Examples put the model in the target distribution rather than describing it — match example format to desired output and cover edge cases, not just the happy path. |
| 4 | [Reasoning, Chain-of-Thought, and the Folklore Line](./lessons/L04-reasoning-and-chain-of-thought.md) | Step-by-step reasoning buys accuracy on hard tasks at a token/latency cost; separate techniques that move the needle from cargo-cult rituals by testing, not believing. |
| 5 | [Structured Outputs and Tool Schemas](./lessons/L05-structured-outputs-and-tool-schemas.md) | Constrain the decode to a schema (JSON mode / structured outputs) and define typed tool calls instead of asking for JSON in prose — then still validate and repair. |
| 6 | [Context Management and Token Budgets](./lessons/L06-context-management-and-token-budgets.md) | Treat the window as a scarce, ordered, metered resource: budget tokens, place critical content at the edges against position bias, and cache stable prefixes. |
| 7 | [Prompts as Versioned Code](./lessons/L07-prompts-as-versioned-code.md) | Take prompts out of string literals: template, name, version, and changelog them across environments so a prompt edit is a reviewable, rollback-able deploy. |
| 8 | [Testing, Regression, and A/B Evaluating Prompts](./lessons/L08-testing-and-ab-evaluating-prompts.md) | Gate prompt changes on a golden set using property checks and LLM-as-judge, and A/B the risky ones in production — fusing prompting with LLM app evaluation. |
| 9 | [Prompt Injection, Trust Boundaries, and Robustness](./lessons/L09-prompt-injection-and-robustness.md) | Untrusted text shares one channel with your instructions, so it can hijack the model; no prompt-only defense is complete — put the real guardrails on what the output may do. |
| 10 | [Model Judgment: Prompt vs Fine-Tune vs RAG](./lessons/L10-prompt-vs-finetune-vs-rag-judgment.md) | Prompts aren't portable across models, and prompting is one lever among few-shot, RAG, fine-tuning, and changing the model — mastery is choosing right and knowing when to stop tuning strings. |
