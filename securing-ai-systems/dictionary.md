# Securing AI Systems — Threat Models, Guardrails & Assessments You Can Own on a Real System: Dictionary

Every term used across the ladder, defined plainly and precisely — use this as a quick reference while working the rungs, not as a substitute for them.

**AI supply chain** — Everything an AI system trusts by provenance rather than authoring itself: model weights, the system prompt, MCP servers, dependencies, and vector-store/RAG corpora. Any of these could be tampered with or poisoned by an attacker.

**Blast radius** — How much damage a compromise can do before something stops it. For an agent, blast radius is set by its most powerful tool times its widest scope; least privilege is the main lever for shrinking it.

**Confused deputy** — A program with legitimate authority tricked into using that authority on an attacker's behalf. A prompt-injected agent is a confused deputy: it spends its own tokens, tools, and permissions for the attacker's benefit.

**Data exfiltration** — Sensitive data escaping the system, whether an attacker coaxes a model into emitting secrets or PII it had legitimate access to, or that data leaks through outputs, prompts, or logs.

**Decline gate** — Shellphone's human-in-the-loop control: the agent proposes an action and a human reviews and can decline it before anything executes. A fail-closed guardrail implemented as a person, not code.

**Denial-of-wallet** — An abuse attack aimed at running up cost rather than downing the service, typically by driving an LLM agent to generate excessively or loop. Detected via token-amplification monitoring.

**Direct injection** — Prompt injection where the user themselves types text trying to override the system's instructions. Less dangerous than indirect injection, because the attacker is only attacking their own session.

**Eval / eval harness** — A way of measuring an AI feature's behavior by running many adversarial cases and reporting a rate with a confidence indication, instead of a single pass/fail. Functions as the real test suite for stochastic systems; here it regression-guards a shipped guardrail.

**Fail closed** — Designing a control so that when it's unsure or fails, the safe outcome happens (block, redact, escalate to a human) rather than the convenient one. The non-negotiable property of a good guardrail.

**Guardrail** — A control placed at a boundary that constrains what can cross it: input/output filtering, PII redaction, jailbreak detection, or schema-constrained output. Lives outside the model itself, where injected text can't reach it.

**Human-in-the-loop** — Requiring a person to approve or decline an action before it executes. Containment that doesn't depend on the model behaving correctly; Shellphone's decline gate is the canonical example.

**Indirect injection** — The flagship AI-security threat: attacker instructions hidden in content the model reads later — a scraped page, a tool result, an MCP resource — and acted on as if they were the operator's own instructions. The victim isn't the one who typed the malicious text.

**Ingress point** — Any place external or attacker-influenceable text enters the model's context: the chat box, a RAG document, a tool response, an MCP resource. Every ingress point is a potential injection path and belongs on the trust-flow diagram.

**Jailbreak** — An input crafted to make a model bypass its own safety constraints or instructions. Related to but distinct from injection, which is specifically about steering a model using untrusted content it reads rather than direct user coaxing.

**Least privilege** — Granting an agent only the permissions and scope its task strictly requires, nothing wider. The strongest lever in AI security because it holds even against a model that has been fully hijacked.

**MCP (Model Context Protocol)** — A protocol for exposing tools and resources to an AI agent. Each MCP server is both a capability the agent can invoke (an egress risk) and an ingress point for whatever text it returns.

**Minimization** — Keeping sensitive data out of prompts, outputs, and logs in the first place. The safest PII/PHI is the datum that never entered the context at all, so you audit what's actually necessary and redact the rest.

**OAuth scoping** — Restricting what an OAuth-granted credential can access. On Shellphone's MCP server it limits what the phone-facing connector may reach — a real, if narrow, least-privilege boundary.

**Output validation / schema-constraining** — Forcing model output into an allowed schema and rejecting anything that doesn't fit, so raw model text can never flow straight into a dangerous sink. The most robust output guardrail because it shrinks the attack surface structurally.

**Personal Access Token (PAT)** — mindex's scoped credential: granted specific workspace handles and structurally unable to reach others ("token lacks the handle"). A lived, concrete example of scope-based least privilege on an agent's data access.

**PII / PHI** — Personally Identifiable Information / Protected Health Information — sensitive personal data. PHI carries HIPAA obligations; doxy.me's telehealth context makes leakage stakes concrete and regulated rather than abstract.

**Poisoning** — Planting malicious content in something an AI system trusts, most sharply a vector store or RAG corpus, so that retrieval becomes an indirect-injection delivery service. A supply-chain attack on the data a system relies on.

**Privileged action / egress point** — A place where model output stops being merely displayed and DOES something: a tool call, MCP invocation, file write, or form submission. This is where security actually lives — "the model caused something," not just "the model said something."

**Prompt injection** — Attacker-controlled text steering a model because the model cannot structurally distinguish instructions from data. The SQL injection of the LLM era; exists in direct and indirect variants.

**Provenance** — Where a trusted component came from and whether it could have been tampered with along the way — weights, system prompt, MCP servers, vector stores. Auditing provenance is how you assess supply-chain risk.

**RAG (Retrieval-Augmented Generation)** — Feeding retrieved documents into a model's context to ground its answers. Because retrieved text enters the context, RAG is a major indirect-injection ingress point and a natural poisoning target.

**Red-teaming** — Actively trying to break your own AI system with adversarial inputs. Turned durable when each successful attack becomes a permanent case added to the eval corpus rather than a one-off finding.

**Residual risk** — The risk that remains after controls are applied. A mature security sign-off names it honestly and accepts it as a stated trade-off rather than claiming everything is fixed.

**STAR** — Situation-Task-Action-Result, the interview-answer structure. Here it frames a first-person "I owned this decision" narrative grounded in a real shipped system, not a hypothetical.

**STRIDE** — A classic threat-modeling checklist: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. Still useful for AI systems, but blind to AI-native threats that must be added on top.

**Threat model** — A structured enumeration of what could go wrong in a system, ranked by likelihood and impact. Built here by walking the trust-flow diagram and applying STRIDE plus AI-native threat categories.

**Token amplification** — An agent generating output or looping far beyond what a task needs, whether from attack or malfunction. Both a cost/denial-of-wallet signal and a runtime intrusion signal worth alarming on.

**Tool abuse** — An attacker getting an agent to use its own tools against its owner. The damage a foothold can do is bounded by the tools and scopes the agent holds, which is why least privilege matters so much.

**Trust boundary** — The line separating trusted from untrusted. In AI systems it collapsed into natural language itself, because the model can't structurally tell your instructions apart from an attacker's text.

**Trust-flow diagram** — A data-flow diagram that marks trust zones, every ingress point for untrusted text, and every egress point where model output crosses into a privileged action. The map a threat model is built on.
