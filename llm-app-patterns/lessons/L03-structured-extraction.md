# Structured Extraction & Output Contracts
> Get typed, schema-conformant output from the model, and validate-then-trust it before it touches anything real.

**Tier:** 3/10 - Novice | **Lesson handle:** `structured-extraction`

## Intuition

Everything in the previous two lessons treated the model's output as text you show to a human: a paragraph, a stream of tokens, something forgiving eyeballs can parse even when it wanders. The moment you want that output to become a database row, a function argument, a filter applied to a search index, or a field in a form your app renders, "mostly right text" stops being good enough. You need `{"amount": 42.50, "currency": "USD", "date": "2026-03-14"}` — not "the invoice totals about $42.50 in US dollars, dated mid-March."

The core move of this lesson is a contract: you hand the model a schema describing exactly the shape you want back, the model does its best to fill that shape, and your code checks the answer against the schema before using it for anything. Think of it like accepting a form submission from a stranger on the internet. You don't trust the stranger; you trust the validator that stands between the stranger's input and your database. The model is the stranger. The schema validator is the guard at the door. "Validate-then-trust" means the model's output is never trusted directly — it's trusted only after it survives validation, and even then only as far as the validated shape, not the semantic correctness of the values inside it.

This is a novice-rung lesson because the mechanics are approachable — most SDKs give you a `response_format` or "tool" hook that does the schema-following for you — but the failure modes are subtle and easy to underestimate: a model can produce syntactically valid JSON that is semantically wrong, confidently invent a field value it doesn't have evidence for, or silently violate a constraint your schema didn't think to encode.

## What's actually happening

There are two different mechanisms that get called "structured output," and conflating them causes real bugs, so separate them clearly.

**Constrained decoding (schema-enforced).** Some providers let you pass a JSON Schema and the inference server itself restricts which tokens the model is allowed to emit at each step, so the output is *guaranteed* to be syntactically valid JSON that matches the schema's shape (types, required fields, enums). This is usually exposed as something like a "structured output" or "JSON schema" mode. It eliminates a whole category of failure — malformed JSON, missing required keys, wrong types — for free, at the decoding layer, not the prompting layer.

**Prompted JSON (best-effort).** Everything else: you ask nicely in the system prompt ("respond only with JSON matching this shape"), maybe show a one-shot example, and hope. The model usually complies, especially strong instruction-tuned models, but there is no hard guarantee. It can wrap the JSON in a markdown code fence, add a trailing sentence of commentary, use a slightly different key name, or emit invalid JSON on an off day (a trailing comma, an unescaped quote inside a string).

Constrained decoding is strictly stronger where it's available and should be your default. But it only guarantees the *syntax* — that the JSON parses and the types match. It says nothing about the *semantics* — whether the values are true, complete, or sensible. A constrained-decoding call can return `{"amount": 0, "currency": "USD", "date": "1970-01-01"}` for an invoice that clearly says $4,200 due June 1st, because the model hallucinated when uncertain and the schema was satisfied by *any* number, *any* currency, *any* date. Schema conformance and correctness are orthogonal properties. You need validation for the first and something else (confidence signals, sanity checks, human review, cross-referencing) for the second.

The second layer of "what's actually happening" is the extract → validate → repair loop. A schema is not a promise, even under constrained decoding, once you factor in real systems: providers occasionally fall back to unconstrained mode under load, older models don't support constrained decoding at all, and your schema might encode constraints the decoding mechanism doesn't check (e.g., "end_date must be after start_date" is a cross-field business rule no JSON Schema type system enforces well). So your code should always run the model's output back through a real validator — the same kind of library you'd use to validate an API request body — before touching it. When validation fails, you have three choices, in ascending cost: fix it in code if the error is mechanical (strip a code fence, coerce `"42"` to `42`), ask the model to repair it by feeding the validation error back in a follow-up turn, or reject the extraction and fall back (ask a human, retry with a different prompt, or refuse the request). This is "validate-then-trust": trust is earned per-field, not granted to the whole response because it parsed.

> **Common misconception:** "The API returned valid JSON, so the data is correct." Valid JSON only means the *shape* matched. A model can be schema-conformant and confidently wrong about every value inside that shape — it might invent a phone number, misread a total, or default a missing field to a plausible-looking guess. Schema conformance is a syntax guarantee, not a truth guarantee.

## The workflow (copy this)

```mermaid
flowchart TD
    A[Define schema: fields, types, required/optional] --> B[Call model with schema attached]
    B --> C{Constrained decoding available?}
    C -->|Yes| D[Model output is syntax-guaranteed]
    C -->|No| E[Model output is best-effort JSON]
    D --> F[Run through validator anyway]
    E --> F
    F --> G{Validates against schema?}
    G -->|Yes| H[Semantic sanity checks: ranges, cross-field rules, confidence]
    G -->|No| I{Mechanically fixable?}
    I -->|Yes: strip fences, coerce types| F
    I -->|No| J[Repair turn: feed error back to model]
    J --> K{Repair succeeds within retry budget?}
    K -->|Yes| F
    K -->|No| L[Fall back: reject, ask human, or use default]
    H --> M{Sanity checks pass?}
    M -->|Yes| N[Trust and use the data]
    M -->|No| L
```
**Take-away: schema-valid is a gate you pass through, not a finish line — semantic sanity checks and a bounded repair loop sit between "parses" and "trust this."**

1. **Design the schema like an API contract, not a wishlist.** Mark fields required only if the source material always contains them; make everything else optional or nullable. A schema that forces the model to fill an "amount" field for a document that has no amount is a schema that *guarantees* a hallucinated zero or invented number. If a value might be genuinely absent, give the model an explicit way to say so (`null`, or a `"found": false` flag) rather than a required field it must invent something to satisfy.
2. **Prefer constrained/schema-enforced decoding when your provider offers it.** Check the provider's docs for the current mechanism name and support matrix (it varies by model and changes over time) — this is exactly the kind of version-specific detail to verify against current docs rather than assume from memory.
3. **Keep the schema flat and small where you can.** Deeply nested or huge schemas increase the chance the model drifts on a field buried three levels down, and they're harder for you to review by eye. Split a big extraction into a few smaller, focused calls if the source document supports it.
4. **Always run a real validator, even under constrained decoding.** Parse the JSON, run it through a schema validation library, and treat "the SDK said this was structured output" as a hint, not a guarantee — providers change behavior, your schema might not be enforced identically across model versions, and cross-field rules never get enforced at the decoding layer.
5. **Separate mechanical repair from semantic repair.** Stripping a stray code fence or coercing `"42"` to `42` is a code fix — cheap, deterministic, do it yourself. A genuinely wrong or missing value needs either a repair turn (show the model its own output plus the validation error, ask it to fix just that) or a fallback (human review, default value, reject the record). Cap repair attempts (2 is a reasonable default) — an unbounded repair loop is just a retry storm with extra steps.
6. **Add semantic sanity checks on top of schema checks.** Range checks (`date` isn't in the future for a historical invoice), cross-field checks (`end_date > start_date`), and cardinality checks (an extracted list isn't empty when the source clearly has entries) catch the "schema-valid but wrong" failure mode that no amount of JSON Schema syntax fixes.
7. **Log every extraction with its validation outcome.** You want to know, in aggregate, how often first-pass validation fails, how often repair succeeds, and how often you fall back — that rate is your real signal for whether the schema or the prompt needs work.

## Produce the artifact

Take a single unstructured input your app already handles — an email, a support ticket, a scanned-receipt OCR dump, a free-text form field — and produce:

1. **A schema** for the fields you actually need downstream, with every field marked required/optional deliberately (not by default), and a documented reason for each optional field ("the source text doesn't always include a due date").
2. **A validate-then-repair function**, in pseudocode or real code, that: parses the model's raw output, runs it against the schema, and on failure either mechanically fixes it, issues one bounded repair turn, or returns a typed failure (not an exception that crashes the caller, not a silently-defaulted value).
3. **A short table** (5-10 rows) of real or plausible inputs to that extraction, with what the schema-valid-but-wrong output would look like for at least two of them, and what sanity check would have caught it. This is the exercise that makes "validate-then-trust" concrete instead of a slogan.

You are not building a production extraction pipeline here — you're proving you can name, in writing, the difference between "the shape is right" and "the content is right," and design a schema and repair path that reflects that difference.

## Pitfalls

- **Trusting "it's valid JSON" as "it's correct."** Covered above, but it's the single most common mistake at this rung — schema validity and data correctness are checked by two different mechanisms and neither substitutes for the other.
- **Making every field required.** Forces the model to invent values for absent data. If your schema can't represent "not present," your extraction can't represent reality, and you will get confident-looking noise instead of honest gaps.
- **Unbounded repair loops.** "Keep asking the model to fix it" without a retry cap turns one bad extraction into a slow, expensive, and still-possibly-wrong final answer. Cap it, and have a real fallback for when the cap is hit.
- **Skipping the validator because constrained decoding "guarantees" the shape.** Provider guarantees have edge cases (fallback to unconstrained mode, model-specific support gaps, provider bugs) and never cover cross-field business rules. Validate every time, regardless of which mechanism produced the JSON.
- **Conflating "extraction" with "generation."** Extraction should only surface information present in the source; if the model is filling gaps with world knowledge or plausible guesses, that's generation wearing an extraction schema, and it will look identical to a correct extraction until someone checks it against the source.
- **No confidence or provenance signal.** If your schema has no way for the model to flag "I'm not sure about this field" or "I didn't find this in the source," you lose the single cheapest semantic-correctness signal available — ask for it explicitly (a `confidence` field, a `source_span` field) rather than discovering the gap in production.
- **Testing only on clean, well-formed inputs.** Structured extraction earns its keep on the messy 20% — truncated documents, mixed languages, ambiguous formats. A schema and repair path that only survive the happy path haven't been tested at all.

## Terms used

- **JSON Schema** — a specification for describing the shape (types, required fields, enums, nesting) that a JSON document must conform to; the common language for "here is the contract" between your code and a model or API.
- **Constrained decoding** — an inference-time technique where the model is restricted, token by token, to only the tokens that keep its output valid against a target grammar or schema, guaranteeing syntactic conformance.
- **Validate-then-trust** — the discipline of never acting on model output until it has passed an explicit validation step, as opposed to trusting output because it looks right or parsed without error.
- **Repair loop** — a bounded retry pattern where a failed validation is fed back to the model (or to code) as an error to correct, distinct from a blind retry that just asks the same question again.
- **Semantic sanity check** — a validation rule that checks whether values are plausible or internally consistent (ranges, cross-field ordering, cardinality) rather than merely well-typed.
- **Hallucination (in extraction context)** — the model producing a schema-conformant value with no basis in the source material, most common when a field is marked required but the source doesn't contain that information.
- **Provenance / confidence field** — an extra field in the schema that asks the model to report where a value came from or how sure it is, giving downstream code a cheap signal to route low-confidence extractions to review.

## Going deeper

- The **retrieval integration** lesson later in this ladder covers how to get grounded source text *into* the prompt in the first place — structured extraction is only as trustworthy as the material it extracts from, and a well-retrieved, well-cited source document makes semantic sanity checks much easier to write (you can literally check the extracted value against the cited span).
- The **guardrails and output validation** lesson (Advanced rung) generalizes the validate-then-trust pattern from this lesson into a full input/output gating layer for any model call, including ones that trigger side effects — worth revisiting once you've internalized the basic extract-validate-repair loop here.
- The **fallbacks, retries and timeouts** lesson formalizes the "bounded repair loop, then fall back" pattern used in this lesson's workflow into a general-purpose resilience pattern for any flaky model call, not just extraction.

## Check yourself

<details>
<summary>1. A model call with constrained decoding enabled returns JSON that matches your schema exactly. Is that sufficient to write the data to your database? Why or why not?</summary>

No. Constrained decoding guarantees syntactic conformance — the shape, types, and required fields are correct — but says nothing about whether the values are true or complete. You still need a validator (to catch cross-field business rules and any drift the decoding mechanism didn't enforce) and semantic sanity checks (range checks, cardinality checks, confidence signals) before trusting the values.
</details>

<details>
<summary>2. Why does making every schema field "required" tend to produce worse extractions, not better ones?</summary>

If a field is required but the source document doesn't contain that information, the model has no valid way to represent absence — it must invent a plausible-looking value to satisfy the schema. This produces confident-looking hallucinated data instead of an honest signal that the field wasn't found. Fields should be required only when the source reliably contains them; everything else should be optional/nullable or paired with a "found" flag.
</details>

<details>
<summary>3. What's the difference between a mechanical fix and a repair turn, and when should you use each?</summary>

A mechanical fix is a deterministic code-level correction — stripping a stray markdown code fence, coercing a numeric string to a number — for errors that don't require the model to reconsider anything; do these yourself, cheaply, without another model call. A repair turn feeds the validation error back to the model and asks it to correct the actual content, for errors that need judgment (a genuinely wrong or missing value). Repair turns should be bounded (e.g., capped at two attempts) with a real fallback after the cap.
</details>

<details>
<summary>4. Give an example of an output that would pass JSON Schema validation but should still fail your extraction pipeline.</summary>

Many possible answers; e.g., an extracted `{"start_date": "2026-06-01", "end_date": "2026-01-01"}` — both fields are valid dates and the schema is satisfied, but the cross-field rule "end_date must be after start_date" is violated. JSON Schema types don't encode that relationship; only a semantic sanity check catches it.
</details>

<details>
<summary>5. Your extraction pipeline has no confidence or provenance field. What specific failure does this make harder to catch, and what's the cheap fix?</summary>

Without a confidence or provenance signal, you have no way to distinguish a value the model found directly in the source from one it guessed to satisfy a required field — both look identical in the output. The cheap fix is adding an explicit field to the schema (a `confidence` score, or a `source_span`/`found` flag) so the model can self-report uncertainty, giving downstream code a signal to route low-confidence extractions to review instead of trusting them silently.
</details>

## TL;DR

- Structured extraction turns free text into typed, schema-conformant data your code can act on — but "schema-conformant" is a syntax guarantee, not a truth guarantee.
- Prefer constrained/schema-enforced decoding when your provider supports it; it eliminates malformed-JSON and wrong-type failures at the decoding layer.
- Always run a real validator on the output regardless of mechanism — provider guarantees have edge cases and never cover cross-field business rules.
- Design schemas deliberately: mark fields required only when the source reliably contains them, or you force the model to invent values for absent data.
- Validate-then-trust: never act on model output until it's passed an explicit validation step, per field, not because the whole response parsed.
- Layer semantic sanity checks (ranges, cross-field rules, cardinality) on top of schema checks — this is where "schema-valid but wrong" gets caught.
- Fix mechanical errors in code; use a bounded repair turn (feed the model its validation error) for content errors; always have a real fallback when repair is exhausted.
- Add a confidence or provenance field to your schema — it's the cheapest signal for routing low-confidence extractions to review instead of trusting them blindly.
- Log every extraction's validation outcome; the pass/repair/fallback rate is your real signal for whether the schema or prompt needs work.
