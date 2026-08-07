# Output Validation & Schema Enforcement
> The model's job is to draft. Your job is to check the draft before it touches anything real.

**Tier:** 4/10 - Novice — Output Validation & Schema Enforcement | **Lesson handle:** `output-validation-and-schema-enforcement`

## Intuition

Picture a new hire who is extremely fast, occasionally brilliant, and has zero judgment about consequences. You wouldn't let them run arbitrary SQL against production, paste raw text into a web page, or execute shell commands — no matter how good their last ten outputs looked. You'd give them a form to fill out, check the form before acting on it, and reject anything that doesn't fit.

That's the whole lesson. An LLM's output is a draft, not a decision. The system around the model has to (1) force the draft into a shape you can check mechanically, and (2) refuse to pass anything through that fails the check — no matter how plausible it looks, no matter how rarely it happens. This lesson is the direct sequel to Lesson 1's core claim ("model output is untrusted input to whatever consumes it next") and Lesson 3's injection defense: even if you've hardened the prompt path so nothing malicious got *in*, you still can't trust what comes *out*, because models hallucinate, models get tricked by content you couldn't fully sanitize, and models sometimes just emit malformed or unsafe text for no adversarial reason at all.

Two ideas do all the work here:

1. **Structured output plus validation** — don't accept free text where a program will act on the answer; constrain the shape (JSON, an enum, a typed schema) and validate every field before use.
2. **Sink-aware escaping** — the same string is safe or dangerous depending on *where it lands*. A validated JSON blob can still contain a SQL injection payload in one of its string fields. Validation and escaping are different jobs, and you need both.

## What's actually happening

### Why raw model text is unsafe by default

An LLM produces tokens. Nothing about the generation process guarantees the output is syntactically valid JSON, obeys your business rules, or is safe to drop into an HTML page, a SQL query, a shell command, a URL, or another tool's argument list. Three separate failure sources compound:

- **Format drift.** Even a well-behaved model occasionally emits near-miss JSON — a trailing comma, an extra field, a markdown code fence wrapped around the payload, a string where you expected a number.
- **Content drift.** The model can hallucinate a value that's syntactically fine but semantically wrong: a customer ID that doesn't exist, a price that's negative, a category outside your enum.
- **Adversarial drift.** If any upstream input (a document, a webpage, a support ticket) was attacker-influenced, the model's output can be a deliberately crafted payload — a `<script>` tag, a `'; DROP TABLE` fragment, a `$(rm -rf /)` shell snippet — smuggled through the model as ordinary-looking text.

Treating all three the same way — "validate the shape, then treat every field as untrusted data at its destination" — means you don't have to correctly classify *why* an output is bad. You just have to catch that it is.

### Structured output: constrain the shape first

The cheapest, highest-leverage move is to stop asking the model for prose you'll regex apart later and instead ask for a schema-conformant response: JSON against a defined schema (JSON Schema, Pydantic/Zod model, protobuf, a fixed enum), and use a mechanism that constrains generation or immediately validates it — function/tool-calling APIs, JSON mode, grammar-constrained decoding, or a validation library run against freeform output.

This buys you three things:
- A parser either succeeds or fails — no ambiguity about whether the response "counts."
- Field-level types let you check ranges, enums, and required-ness automatically instead of eyeballing text.
- It shrinks the attack surface: a field typed as `enum: ["low","medium","high"]` cannot smuggle a script tag, because anything outside the enum is a validation failure, not a rendered string.

Structured output is necessary but not sufficient. Constraining shape doesn't constrain *content* — a `"description": string` field can still contain a hostile payload that's perfectly valid JSON. That's what the next section is for.

### Fail closed, not open

"Fail closed" means: when validation fails, the default outcome is *nothing happens* — no partial write, no fallback to raw text, no "best effort" repair that silently drops the check. The alternative, failing open, is the common mistake: catching a parse error and then falling back to using the raw model string anyway "so the feature doesn't break." That fallback is precisely the path that defeats the entire control, because it re-admits every failure mode validation was built to catch.

A fail-closed pipeline looks like: generate → parse → validate → (pass: act) or (fail: reject, log, retry-with-correction, or surface a safe error to the user). Retrying by feeding the validation error back to the model for a corrected response is fine and common — the failure-closed property is about what happens on the *final* failure, not about refusing to ever retry.

> **Common misconception:** "It came back as valid JSON, so it's safe to use." Valid JSON only proves the *shape* is right. A string field inside that JSON can still hold a SQL fragment, an HTML `<script>` tag, or a shell metacharacter sequence. Schema validation and sink-appropriate escaping are two separate controls — you need both, and skipping either one leaves you exposed.

### Sink families: the same string, five different dangers

Once a field passes schema validation, the question becomes: what consumes this string next? Every consumer — every "sink" — has its own injection grammar, and a string safe for one sink is often dangerous in another. This is the same shape of bug as classic input-side injection (SQLi, XSS), just with the LLM as the untrusted producer instead of a web form.

| Sink family | What goes wrong if unescaped | Right control |
|---|---|---|
| HTML / DOM | Model text rendered into a page becomes a stored or reflected XSS vector (`<script>`, `onerror=`, `javascript:` URLs) | Context-aware output encoding (HTML-entity encode for text nodes, attribute-encode for attributes); never `innerHTML` raw model text |
| SQL | Model text concatenated into a query string enables SQL injection, exactly like user-form SQLi | Parameterized queries / prepared statements — never string-build SQL with model output, even "validated" output |
| Shell / OS commands | Model text passed to a shell enables command injection via `;`, `|`, backticks, `$()` | Avoid shelling out to begin with; if unavoidable, use argument-array APIs (no shell interpolation) plus a strict allowlist of permitted values |
| URLs / redirects | Model-supplied URLs can point to `javascript:`, internal/metadata IPs (SSRF), or attacker domains | Allowlist schemes (`https` only) and, for server-side fetches, allowlist or block internal IP ranges before following the URL |
| Tool / function-call arguments | A "valid" tool call with attacker-steered arguments can still cause the tool to do something destructive (e.g., a `delete_file` call with the wrong path) | Schema-validate arguments *and* apply business-rule checks (path allowlists, ownership checks) before the tool executes — this is the seed of Lesson 7's agency-bounding |

The pattern across every row: **validate structure, then escape or parameterize for the specific destination — never both at once, and never neither.** A JSON schema check does not know about SQL syntax; a SQL parameterization library does not know about your business rules; neither knows the other exists. You need the right control at each layer, not one control doing everything.

```mermaid
flowchart TD
    A[Model generates response] --> B{Parses against schema?}
    B -- No --> R1[Reject / retry with error / safe fallback]
    B -- Yes --> C{Field values pass business rules?<br/>ranges, enums, required fields}
    C -- No --> R1
    C -- Yes --> D[Route each field to its sink]
    D --> E[HTML: encode for context]
    D --> F[SQL: parameterized query]
    D --> G[Shell: avoid, or arg-array + allowlist]
    D --> H[URL: scheme + host allowlist]
    D --> I[Tool args: schema + business-rule check]
    E & F & G & H & I --> Z[Action executes]
```
**Every path either dead-ends in rejection or exits through a sink-specific control — there is no route where raw model text reaches an action unchecked.**

### Where this sits relative to injection defense (Lesson 3)

Prompt injection defense (Lesson 3) tries to stop bad instructions from steering the model in the first place. Output validation is the layer *after* that has already failed, is still failing, or was never the threat at all (plain hallucination, not attack). You should treat them as independent, stacked controls: even a perfectly injection-hardened system still needs output validation, because hallucination alone — no attacker required — produces malformed and unsafe output often enough to matter.

## The workflow (copy this)

1. **Define the schema before you write the prompt.** Decide the exact fields, types, enums, and required-ness the consumer needs. If you can't state the schema, you don't yet know what "correct" means, and you can't validate for it.
2. **Ask the model to produce that schema directly**, using the strongest constraint mechanism available (tool/function calling, JSON mode, grammar-constrained decoding) rather than free text you parse with regex.
3. **Parse and validate on receipt** with a real schema-validation library (not hand-rolled regex): required fields present, types correct, enums in range, numeric bounds sane, string lengths bounded.
4. **Apply business-rule checks on top of type checks.** A schema says `"amount": number`; a business rule says `amount > 0 and amount < account_balance`. Type-valid is not business-valid.
5. **Route every field to its destination through the sink-appropriate control** — parameterized query, context-aware HTML encoding, argument-array shell invocation, URL allowlist, or tool-argument validator. Never string-concatenate model output into a command of any kind.
6. **On any validation failure, fail closed.** Reject the output, log the failure with enough detail to debug, and either retry (feeding the model its own validation error) or surface a safe, generic error — never fall back to using the unvalidated raw text.
7. **Log validation failures as a signal, not noise.** A spike in schema-validation failures is often the first sign of a prompt-injection attempt, a broken upstream data source, or model drift after a provider-side update — feed this into the audit/logging practice in Lesson 9.

## Produce the artifact

Write a one-page **Output Contract** for one real (or realistic) LLM feature in your system — pick something concrete, like "AI support-ticket triage" or "AI-generated product description." Include:

- **The schema** — every field, its type, and its constraints (enum values, numeric ranges, max string length, required vs. optional). Sketch it as JSON Schema, a Pydantic/Zod model, or equivalent pseudocode.
- **The sink map** — a small table listing every place each field is ultimately used (rendered in HTML? inserted into a query? passed to a tool?) and which specific control protects that sink (encoding function, parameterization, allowlist, etc.).
- **The fail-closed path** — what exactly happens when validation fails: is it rejected outright, retried once with the error fed back, or does it degrade to a safe default? State the retry limit so it can't loop forever.
- **One deliberately adversarial test case** — a made-up input designed to produce an output that passes schema validation but would be dangerous at a specific sink if not escaped (e.g., a "description" field containing `<img src=x onerror=alert(1)>`). State which control in your sink map catches it.

This artifact is the thing you'd actually hand to a reviewer before shipping the feature — if you can't fill in every row of the sink map, that's a gap in the design, not a formatting exercise.

## Pitfalls

- **Treating "valid JSON" as "safe."** Schema validity says nothing about SQL/HTML/shell safety. Always pair schema validation with sink-appropriate escaping or parameterization.
- **Falling back to raw text on parse failure.** This silently defeats the entire control and is the single most common way "we validate our outputs" turns out to be false in practice.
- **Validating once, then reusing the value across multiple sinks.** A string validated for "is a safe HTML fragment" is not automatically safe as a SQL parameter or a shell argument — validate/escape per destination, not once globally.
- **Hand-rolled regex instead of a real parser/validator.** Regex-based JSON or SQL sanitization reliably misses edge cases (nested quotes, unicode tricks, encoding variants) that a proper parser handles correctly.
- **Skipping business-rule validation because type validation passed.** A syntactically valid but semantically absurd value (negative price, out-of-range date, nonexistent foreign key) will happily sail through a type checker.
- **No retry limit on "retry with the validation error."** Without a cap, a model that can't satisfy the schema becomes an infinite-retry loop — cap it and fail closed after N attempts.
- **Assuming structured-output APIs guarantee safety.** Function/tool-calling and JSON mode guarantee *shape*, generally with high but not perfect reliability, and never guarantee *content safety* — they reduce, not eliminate, the need for your own validation layer.

## Terms used

- **Structured output** — Model output constrained to (or checked against) a defined schema (JSON Schema, typed object) rather than freeform prose.
- **Schema validation** — Programmatic check that a value's shape, types, and constraints match a defined contract before it's used.
- **Fail closed** — On any validation failure, the default action is to block/reject, not to proceed with unchecked data.
- **Sink** — The destination that consumes a string and interprets it in some grammar (HTML, SQL, shell, URL, tool arguments); each sink has its own injection risks and its own correct escaping/parameterization method.
- **Parameterized query** — A SQL execution method where data values are passed separately from query structure, preventing SQL injection regardless of the value's content.
- **Context-aware output encoding** — Escaping text differently depending on where in an HTML document it lands (text node vs. attribute vs. URL vs. script context), since one universal escape function doesn't cover every context.
- **Business-rule validation** — Domain-specific correctness checks (ranges, existence, ownership) layered on top of type/schema validation.
- **Grammar-constrained decoding** — A generation-time technique that restricts the model's token choices so output can only be produced in a form matching a target grammar (e.g., valid JSON), reducing but not eliminating the need for post-hoc validation.

## Going deeper

- OWASP Top 10 for LLM Applications (OWASP Foundation) — the categories most relevant here are Insecure Output Handling (treating LLM output as directly safe to render/execute without validation) and Excessive Agency (acting on unvalidated output with real-world side effects); see Lesson 2 for the full map.
- Standard web-security references on stored/reflected XSS, SQL injection, and command injection apply unchanged once you realize the LLM is just another untrusted text producer feeding those same sinks.
- JSON Schema, Pydantic (Python), and Zod (TypeScript) are common concrete tools for defining and enforcing the schema step in this workflow — evaluate whichever matches your stack rather than treating any one as canonical.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why is "the model returned valid JSON" not sufficient proof that the output is safe to use?**
   Because schema/JSON validity only checks structure and types, not content. A string field can be well-formed JSON and still contain an XSS payload, a SQL injection fragment, or a shell metacharacter sequence that's dangerous at its destination sink.

2. **What does "fail closed" mean in this context, and what's the most common way teams violate it?**
   It means that when output validation fails, the system defaults to blocking the action (reject, log, retry, or safe error) rather than proceeding. The most common violation is catching a parse/validation error and then falling back to using the raw, unvalidated model text "so the feature doesn't break" — which defeats the control entirely.

3. **Give two different sink families and explain why a string safe for one might be dangerous in the other.**
   Example: HTML and SQL. A string like `O'Brien <b>notes</b>` is fine to store as data, but if concatenated into HTML without encoding it can inject markup, and if concatenated into a SQL string without parameterization the apostrophe can break out of the query. Each sink interprets special characters in its own grammar, so escaping must be sink-specific.

4. **Why is business-rule validation needed even after type/schema validation passes?**
   Because type checks only confirm shape (e.g., "amount is a number"), not domain correctness (e.g., "amount is positive and within the account balance"). A value can be perfectly type-valid and still be a hallucinated or nonsensical result.

5. **Where does output validation sit relative to prompt-injection defense, and why do you need both?**
   Injection defense (Lesson 3) tries to prevent malicious instructions from steering the model's behavior in the first place. Output validation is a downstream, independent layer that catches bad output regardless of cause — including plain hallucination with no attacker involved at all — so it's needed even in a system with strong injection defenses.

</details>

## TL;DR

- Model output is a draft; nothing guarantees its shape or safety until you check it.
- Constrain generation to a schema (structured output / tool-calling / JSON mode) instead of parsing free text.
- Schema validity proves shape only — it says nothing about SQL/HTML/shell safety.
- Layer business-rule validation (ranges, enums, existence checks) on top of type checks.
- Every sink (HTML, SQL, shell, URL, tool args) has its own injection grammar and needs its own escaping/parameterization control.
- Never string-concatenate model output into a query, command, or markup — use parameterization, context-aware encoding, or argument arrays.
- On any validation failure, fail closed: reject, log, and optionally retry with the error fed back — never fall back to raw unvalidated text.
- Cap retries so a stubbornly non-conformant model can't loop forever.
- Validation failures are a security signal worth logging and monitoring, not just an error to swallow.
- This layer is independent of and complements prompt-injection defense — you need both.
