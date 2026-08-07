# Prompt Engineering as a Discipline — Dictionary

**A/B testing** — Running two prompt variants against the same inputs (or a live traffic split) and comparing outcomes on a metric to decide which one performs better before fully adopting it.

**Assistant message** — The role label in a chat-formatted conversation for turns the model itself produced, as distinct from what the user or system said.

**Assistant prefill** — Seeding the start of the assistant's response with text you write, so the model continues from that point instead of starting fresh — used to steer format, tone, or force past refusals.

**Cargo-cult prompting (folklore)** — Copying prompt phrases, formatting tricks, or rituals (e.g. "take a deep breath," excessive capitalization) because they're rumored to work, without evidence they help for your specific model and task.

**Chain-of-thought (CoT)** — Prompting or generation style where the model produces intermediate reasoning steps before its final answer, which often improves accuracy on multi-step problems.

**Context engineering** — The broader discipline of deciding what information (instructions, retrieved documents, tool outputs, history) goes into the context window and how it's organized, of which prompt engineering is one part.

**Context window** — The maximum number of tokens (input plus output) a model can attend to in a single request; content beyond it is truncated or must be dropped.

**Defense in depth** — Layering multiple independent safeguards (input filtering, instruction hierarchy, output validation, monitoring) so that a single bypassed control doesn't fully compromise the system.

**Delimiter** — A marker (like triple quotes, XML tags, or a unique string) used in a prompt to visually and structurally separate instructions from data, reducing the chance the model confuses one for the other.

**Few-shot** — A prompting style that includes several example input-output pairs in the prompt to demonstrate the desired pattern before asking the model to perform the task.

**Fine-tuning** — Further training a pretrained model's weights on task-specific data so the desired behavior is baked into the model itself, as an alternative or complement to prompting.

**Golden set / eval set** — A curated collection of representative inputs with known-good expected outputs, used to measure whether a prompt or model performs acceptably.

**Grammar-constrained generation** — Restricting the model's token-by-token output to only sequences that satisfy a given formal grammar (e.g. a context-free grammar), guaranteeing syntactic validity.

**Guardrails** — Programmatic checks or constraints wrapped around a model's input or output (filters, validators, policies) that catch or correct behavior outside acceptable bounds.

**In-context learning** — The model's ability to pick up a task's pattern purely from examples or instructions given in the prompt, without any weight updates.

**Indirect prompt injection** — Prompt injection where the malicious instructions arrive not from the direct user but embedded in third-party content the model processes, such as a web page, email, or document.

**Instruction following** — How reliably a model does what its instructions say, especially under competing, ambiguous, or unusual instructions.

**Instruction hierarchy** — A model's (attempted) ranking of trust across different instruction sources — e.g. system message > developer message > user message > retrieved content — so higher-priority instructions override lower ones.

**JSON mode** — A model or API feature that constrains output to be syntactically valid JSON, reducing but not always eliminating the need for output parsing safeguards.

**Jailbreak** — An attempt, often via crafted prompts, to get a model to bypass its safety training or stated policies and produce disallowed content or behavior.

**Knowledge cutoff** — The date after which a model has no training data, meaning it may be unaware of events, releases, or facts occurring after that point.

**Least privilege** — Giving a model or its tools only the access and capabilities strictly necessary for the task, minimizing the damage a compromised or misled agent could do.

**LLM-as-judge** — Using a language model to score or grade another model's (or its own) outputs against criteria, as a scalable substitute for full human evaluation.

**Lost-in-the-middle** — The observed tendency of models to attend less reliably to information placed in the middle of a long context, compared to the beginning or end.

**Model migration / portability** — The practice of updating prompts, evals, and workflows so they continue to work correctly when swapping to a different model or model version.

**One-shot** — A prompting style that includes exactly one example input-output pair before the actual task, a special case of few-shot.

**Output format** — The structural shape (prose, list, JSON, markdown table, etc.) a prompt requests the model's response take.

**Output validation** — Checking a model's output against expected structure, types, or constraints after generation, and rejecting, retrying, or repairing it if it fails.

**Parametric knowledge** — Facts and patterns a model learned during training and stores in its weights, as opposed to knowledge supplied at inference time via the prompt.

**Position bias** — A model's tendency to weight information differently based on where it appears in the prompt (e.g. favoring the first or last option in a list), independent of content quality.

**Prompt** — The text (instructions, context, examples, and/or data) sent to a language model to elicit a response.

**Prompt caching** — A provider feature that reuses the computed internal representation of a repeated prompt prefix across requests, cutting latency and cost for prompts sharing a common stable prefix.

**Prompt injection** — An attack where untrusted input contains text crafted to be interpreted as instructions, causing the model to deviate from its intended behavior.

**Prompt registry** — A centralized, often versioned store of a system's prompts, letting teams look up, reuse, and govern which prompt is live for a given feature.

**Prompt template** — A reusable prompt with placeholder slots that get filled in with variables at runtime, keeping instruction structure fixed while data varies.

**Prompt versioning** — Tracking changes to a prompt over time (e.g. with version numbers or commit history) so behavior changes can be attributed, compared, and rolled back.

**Property check / assertion** — An automated test that checks a model output satisfies a specific property (e.g. "contains no PII," "valid JSON," "under 200 words") rather than matching an exact expected string.

**Reasoning model** — A model variant trained or configured to generate extended internal reasoning (often hidden or summarized) before producing a final answer, typically improving performance on complex tasks at the cost of latency and tokens.

**Regression testing** — Re-running a golden/eval set against a changed prompt or model to confirm previously passing cases still pass, catching unintended behavior changes.

**Retrieval-augmented generation (RAG)** — An architecture that retrieves relevant documents or data at inference time and inserts them into the prompt so the model can ground its answer in that content rather than relying solely on parametric knowledge.

**Role** — The labeled speaker of a message in a chat-formatted conversation (system, user, or assistant), used by the model to distinguish instructions from user input from its own prior output.

**Role-task-context-format skeleton** — A common prompt-structuring pattern: state who the model should act as (role), what it should do (task), what information it has to work with (context), and how the output should be shaped (format).

**Scratchpad** — A designated space in a prompt or output (sometimes hidden from the end user) where the model can write intermediate reasoning or notes before producing its final answer.

**Schema-constrained decoding** — Restricting a model's output token-by-token so it must conform to a specified data schema (e.g. JSON Schema), guaranteeing structural validity of the result.

**Statelessness** — The property that a model has no memory of past requests beyond what is explicitly included in the current prompt; each call is independent unless conversation history is resent.

**Structured output** — Model output that follows a defined, machine-parseable format (such as JSON or XML) rather than free-form prose, enabling reliable downstream parsing.

**System message** — The role in a chat-formatted conversation used to set overarching instructions, persona, or constraints for the model, typically given highest priority among instruction sources.

**Target distribution** — The intended range and shape of inputs a prompt or system is expected to handle well; performance often degrades on inputs that fall outside it.

**Temperature** — A sampling parameter controlling randomness in token selection during generation; lower values produce more deterministic output, higher values produce more varied output.

**Token** — A chunk of text (often a word piece, whole word, or punctuation mark) that a model processes as its basic unit of input and output; usage and limits are measured in tokens rather than characters.

**Token budget** — The allotment of tokens available for a task across the context window, often subdivided among system instructions, examples, retrieved context, and expected output.

**Tool calling / function calling** — A model capability where, instead of (or alongside) a text response, the model outputs a structured request to invoke a predefined tool or function with specific arguments.

**Tool schema** — The formal definition (name, description, parameters, types) given to a model describing an available tool, which the model uses to decide when and how to call it.

**Trust boundary** — The conceptual line separating instructions and data a system trusts (e.g. from its developer) from content that may be adversarial or untrusted (e.g. user input, retrieved web content).

**User message** — The role in a chat-formatted conversation representing input from the end user, generally trusted less than the system message but more than third-party retrieved content.

**Zero-shot** — A prompting style that asks the model to perform a task with instructions alone, no example input-output pairs included.
