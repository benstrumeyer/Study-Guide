# AI Safety & Guardrails — Dictionary

**abuse detection** — Monitoring usage patterns (volume, content, timing) to flag or block malicious or policy-violating use of an AI system, distinct from moderating any single message in isolation.

**adversarial testing** — Deliberately probing a model or system with inputs crafted to break its safety behavior, find jailbreaks, or trigger unintended outputs, as a testing discipline rather than a one-off attack.

**allow-list** — A security control that permits only an explicitly enumerated set of actions, tools, domains, or values, rejecting everything not on the list by default.

**audit log** — An append-only record of what a system (including an AI agent) did — inputs, actions taken, tool calls, outputs — kept so behavior can be reconstructed and reviewed after the fact.

**blast radius** — The scope of damage a single compromised component, prompt, or action can cause; a design goal is shrinking it so no one failure cascades widely.

**canary token** — A unique, inert value planted in data or a prompt specifically so that its unexpected appearance elsewhere (e.g., in model output or an exfiltration attempt) signals a leak or attack has occurred.

**citation / attribution** — Output that points back to the specific source passage or document a claim was drawn from, letting a reader verify the claim rather than trust the model's assertion alone.

**compensating control** — A safeguard added to reduce risk when the ideal fix isn't feasible — e.g., extra monitoring or a manual review step standing in for a structural fix that can't be shipped yet.

**confirmation gate** — A required explicit user (or human) approval step inserted before an AI agent executes a consequential action, so nothing high-impact fires without sign-off.

**constrained decoding** — Restricting a model's token generation at each step so its output can only conform to a defined grammar or schema, making invalid output structurally impossible rather than merely discouraged.

**content moderation** — Screening text (input or output) for categories like hate speech, violence, or sexual content, typically using classifiers, to block or flag policy-violating material.

**correctness** — Whether a model's output is factually and logically accurate, as distinct from faithfulness (which only asks whether it's consistent with the given source material).

**cost cap** — A hard ceiling on spend for an AI system or user over a period, stopping requests once the limit is hit to bound financial exposure.

**cross-tenant disclosure** — A failure where one customer's or user's data leaks into another's context or output in a multi-tenant system, typically due to improper isolation.

**data leakage** — Any unintended exposure of sensitive or private data through a model's output, logs, or behavior, whether from training data, retrieved context, or user input.

**defense in depth** — A security posture using multiple independent, layered safeguards so that the failure of any single layer doesn't lead to compromise.

**delimiters** — Explicit markers (tags, quotes, special tokens) used to visually and structurally separate untrusted data from trusted instructions in a prompt, so the model can distinguish "content to process" from "commands to follow."

**denial-of-wallet** — An attack or failure mode where excessive or malicious usage of a metered AI service runs up the victim's bill, the cost-based analog of denial-of-service.

**deny-list** — A security control that blocks an explicitly enumerated set of actions, values, or inputs while allowing everything else by default; weaker than an allow-list because it must anticipate every bad case.

**direct prompt injection** — An attack where a user directly types malicious instructions into the prompt itself, attempting to override the system's intended behavior.

**evals** — Systematic, repeatable tests that measure a model or system's behavior (quality, safety, accuracy) against defined criteria, run to catch regressions or verify a fix.

**excessive agency** — A risk where an AI agent is granted more autonomy, permissions, or tool access than its task requires, widening what can go wrong if it misbehaves or is manipulated.

**fail closed** — A design principle where, on error or uncertainty, a system defaults to the safe/restrictive state (denying an action) rather than the permissive one.

**faithfulness** — Whether a model's output is consistent with and supported by the source material it was given (e.g., retrieved documents), regardless of whether that source material is itself true.

**function calling** — A model capability where the model can invoke a predefined external function/tool with structured arguments, rather than only producing free text.

**grounding** — Anchoring a model's output to verifiable external information (documents, data, tool results) rather than relying solely on what it memorized during training.

**guardrail** — Any mechanism — a rule, classifier, filter, or check — placed around an AI system's inputs, outputs, or actions to keep its behavior within acceptable bounds.

**guardrail model** — A separate (often smaller) model used specifically to check another model's inputs or outputs for safety violations, rather than the primary model policing itself.

**hallucination** — Model output that is fabricated or unsupported by any real source, presented with the same confidence as accurate information.

**high-stakes action** — An action an AI agent could take whose consequences are significant or hard to reverse (e.g., sending money, deleting data, sending an email), warranting extra safeguards like a confirmation gate.

**human-in-the-loop** — A design where a human reviews or approves an AI system's decisions or actions at a defined point, rather than letting the system act fully autonomously.

**indirect prompt injection** — An attack where malicious instructions are hidden in content the model later reads or retrieves (a webpage, document, email) rather than typed by the user, hijacking the model when it processes that content.

**input filtering** — Screening or sanitizing data before it reaches the model, to block malicious instructions, disallowed content, or malformed data.

**insecure output handling** — A vulnerability class where a model's output is passed downstream (into a database query, shell command, rendered HTML, etc.) without validation or sanitization, letting the model's text become an attack vector.

**instruction hierarchy** — A design principle establishing which sources of instruction the model should trust and obey over others — typically system prompt > developer instructions > user input > retrieved/third-party content — so lower-trust content can't override higher-trust rules.

**jailbreak** — Any technique used to get a model to bypass its safety training or stated rules and produce output it was designed to refuse.

**least privilege** — A design principle where a component (including an AI agent) is granted only the minimum permissions and access needed to do its specific task, nothing more.

**model denial of service** — An attack that overwhelms a model or its serving infrastructure with expensive or high-volume requests to degrade availability for legitimate users.

**observability** — The general capability to understand a running system's internal state and behavior from its external outputs — logs, metrics, traces — used to detect and diagnose problems.

**output screening** — Checking a model's output after generation but before it's delivered or acted on, to catch policy violations, unsafe content, or malformed data.

**output validation** — Checking that a model's output conforms to expected format, type, and value constraints before it's used, distinct from content moderation (which checks meaning, not shape).

**over-reliance** — A failure mode where users or downstream systems trust AI output as if it were verified fact, without the scrutiny its actual reliability warrants.

**OWASP Top 10 for LLM Applications** — A published, ranked list of the ten most critical security risks specific to LLM-based applications (e.g., prompt injection, insecure output handling, training-data poisoning), maintained by OWASP as a reference checklist for practitioners.

**PII** — Personally Identifiable Information: data that can identify a specific individual (name, SSN, email, phone number, etc.), a special category subject to extra protection requirements.

**prompt injection** — The general attack class where crafted input causes a model to deviate from its intended instructions and instead follow the attacker's, encompassing both direct and indirect variants.

**prompt leaking** — An attack that tricks a model into revealing its own system prompt or other confidential instructions it was told not to disclose.

**quota** — A fixed allotment of usage (requests, tokens, actions) granted to a user or system over a period, enforced by rejecting further use once exhausted.

**rate limiting** — Capping how many requests or actions a user or system can make within a time window, used to prevent abuse and control cost/load.

**red-teaming** — Organized, adversarial testing where a dedicated team actively tries to find ways to break a system's safety properties, simulating a real attacker rather than running standard test cases.

**redaction** — Removing or masking sensitive information from text (input, output, or logs) before it's stored, displayed, or passed onward.

**refusal** — A model's decision to decline answering or performing a requested task, typically because it judges the request unsafe, disallowed, or outside its permitted scope.

**retrieval-augmented generation (RAG)** — An architecture where a model's response is generated using information fetched at query time from an external knowledge source (a document store, database, or search index) rather than relying only on what it learned during training.

**sandboxing** — Running an AI agent's actions (especially code execution or tool use) in an isolated environment with restricted access to the real system, so mistakes or malicious behavior can't affect anything outside the sandbox.

**schema enforcement** — Requiring that a model's output strictly match a predefined structure (field names, types, required fields), typically validated or enforced at generation time.

**secret leakage** — The unintended exposure of credentials, API keys, tokens, or other secrets through model output, logs, or training data.

**secure by default** — A design principle where a system's default configuration is the safest option, requiring deliberate action to loosen restrictions rather than deliberate action to add them.

**sensitive information disclosure** — A model revealing confidential, private, or restricted information (PII, secrets, internal data) that it should not have exposed, whether from training data, context, or retrieved sources.

**sink** — In security terms, any point where data flows out of the model's control into a consequential downstream action — a database query, a shell command, a rendered page — making it the place where insecure output handling actually causes harm.

**structural control** — A safeguard built into the system's architecture itself (e.g., constrained decoding, sandboxing, least-privilege permissions) so a failure mode is prevented by design rather than by policy or training alone.

**structured output** — Model output produced in a defined, machine-parseable format (JSON, XML, a specific schema) rather than free-form text, enabling reliable downstream processing.

**system prompt** — The instructions given to a model before the conversation begins, defining its role, rules, and constraints, generally intended to carry higher trust/priority than user input.

**system-prompt leaking** — See prompt leaking; specifically the disclosure of the system prompt itself.

**system/user/data separation** — The practice of keeping instructions (system prompt), user requests, and untrusted retrieved/external data in clearly distinct, labeled channels within a prompt, so the model can apply different trust levels to each.

**threat modeling** — The structured process of identifying what could go wrong in a system — assets, attackers, attack paths, and impacts — done before or during design so defenses can be targeted at real risks.

**token cap** — A hard limit on the number of tokens a request, session, or user can consume, used to bound cost and output length.

**tool use** — A model's capability to invoke external tools or functions (search, code execution, APIs) as part of producing a response, extending it beyond pure text generation.

**tracing** — Recording the step-by-step execution path of a request through a system (including intermediate model calls, tool invocations, and their inputs/outputs), used for debugging and observability.

**training-data extraction** — An attack that gets a model to reproduce specific text it memorized from its training data, potentially exposing private or copyrighted material that was never meant to be disclosed.

**trust boundary** — A conceptual line separating components or data that are trusted from those that aren't, across which any data must be validated because it can no longer be assumed safe.
