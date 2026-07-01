# Input Validation and Schemas at the Boundary

> Every webhook, callback, and form field is untrusted until validated against an explicit schema — and AI drafts always assume the happy shape.

**Tier:** Novice · **Lesson handle:** A working boundary-validation schema for one integration seam in Interpret's glue stack, with rejection logic that logs loudly and halts propagation.

---

## Intuition

Imagine you run a panel of thousands of verified, consented human research participants. Their incentive balances, survey responses, and profile attributes live across five SaaS tools — a CRM hub, a payments/incentives platform, a behavioral-profile store, a survey engine, and a video-rescreening service. These tools talk to each other through webhooks, REST callbacks, and ETL sync jobs. Most of that glue code was generated in an afternoon by an AI assistant.

The AI did something subtle and dangerous: it assumed the happy shape. When it wrote the webhook handler that receives a survey completion event, it wrote `const participantId = payload.participant_id` and moved on. It never asked: what if `participant_id` is missing? What if it's a string that looks like an integer but overflows? What if it's a valid-looking ID that belongs to a *different* participant — one the calling system has no right to touch?

A boundary is any seam where data crosses a trust boundary: an HTTP endpoint that receives a webhook from a survey vendor, a function that processes a REST response from your payments satellite, a form submission from a screener page. The data on the far side of that seam is untrusted by definition. The AI treats it as trusted by default. That gap — between the AI's cheerful assumption and the actual chaos of external systems — is where silent data corruption lives.

**The core discipline of this lesson: validate every payload at the seam, before it touches anything downstream. Validate shape. Validate types. Validate meaning. Reject loudly. Never propagate garbage.**

---

## What's actually happening

### The AI's mental model of external data

When an AI assistant generates a webhook handler, it reasons from the API documentation's example payload. That example shows the happy path: all fields present, correctly typed, plausible values. The AI writes code that matches that example. It does not ask "what if this field is absent?" or "what if this value is 50,000 characters long?" or "what if this participant ID belongs to a different tenant's cohort?"

This is not a flaw in the AI — it's a rational response to the information it was given. The documentation showed one shape. The AI coded for that shape. The problem is that real external systems send dozens of shapes, and some of those shapes are malformed, adversarial, or simply the result of a vendor's own bug.

### The five ways a payload goes wrong

**Missing fields.** A survey vendor updates their webhook schema and drops a field your code depends on. Your handler does `payload.participant_id` and gets `undefined`. That `undefined` propagates into a database write as a null participant ID, silently corrupting a record.

**Wrong types.** The vendor sends `participant_id` as a string (`"pan_4829"`) but your code expects a numeric database key. JavaScript's loose equality or Python's duck typing may let this slip through, and now you're querying with the wrong type — either returning no rows (silent miss) or, worse, matching by coercion.

**Oversized or injected values.** A malformed or adversarial payload sends a `response_text` field that is 500,000 characters long, or contains a SQL fragment, or a JSON-injection string. Your code faithfully writes it to the profile store. Now a research analyst's export contains injected content.

**Wrong-owner IDs.** This is the subtlest failure. The payload contains a `participant_id` that is syntactically valid — it passes a type check, it matches your ID format — but it belongs to a participant in a different study, a different cohort, or a different client. Your code looks up that ID, finds a real record, and mutates it. No error is raised. The wrong person's incentive balance just changed.

**Unexpected extra fields.** The vendor adds a new field to their schema. Your code ignores it — but if you're doing a blind `Object.assign(record, payload)` or `**payload` spread into a model, that new field overwrites a column it was never meant to touch.

### Why this matters more at Interpret than at a typical SaaS

Interpret's panel is the company's moat. The GEG participants are real, verified, consented humans. Their data — incentive balances, survey responses, behavioral profiles, video rescreenings — is sensitive PII. A silent mutation that credits the wrong participant, or that overwrites a verified attribute with injected data, is not a minor bug. It is a research integrity failure, potentially a compliance event, and certainly the kind of thing that erodes trust in the panel's data quality.

The AI-generated glue code connecting these five satellites was written fast. It assumed the happy shape. Boundary validation is the cheapest intervention available: you add it at the seam, once, and it stops corruption from propagating across all five tools.

### The diagram: what happens without it, and with it

```mermaid
sequenceDiagram
    participant SV as Survey Vendor
    participant Glue as Integration Glue
    participant Sat as Profile/Payments Satellite
    participant DS as Data Store

    Note over SV,DS: Lane A — Unvalidated (AI default)
    SV->>Glue: POST /webhook {participant_id: "pan_9981_INJECTED", score: null, extra: "<script>..."}
    Glue->>Sat: forward payload unchecked
    Sat->>DS: UPDATE participant SET score=null WHERE id="pan_9981_INJECTED"
    Note over DS: Wrong record mutated. No error raised. Corruption is invisible.

    Note over SV,DS: Lane B — Hardened (boundary schema)
    SV->>Glue: POST /webhook {participant_id: "pan_9981_INJECTED", score: null, extra: "<script>..."}
    Glue->>Glue: schema.parse(payload) → FAIL (null score, unrecognized extra field, wrong-owner id)
    Glue-->>SV: 400 Bad Request
    Glue->>DS: structured log + alert written
    Note over Sat: No mutation. Incident is visible immediately.
```

*Two-lane comparison: an unvalidated payload silently corrupts a downstream record (Lane A), while a boundary schema check stops propagation at the seam and surfaces the incident (Lane B).*

### Shape validation vs. meaning validation

There are two distinct layers, and the AI almost always generates only the first.

**Shape validation** checks that the payload matches its structural contract: required fields are present, types are correct, strings are within length bounds, enums are in the allowed set. A schema library like Zod (TypeScript) or Pydantic (Python) does this well. It catches missing fields, wrong types, oversized strings, and unexpected extra fields.

**Meaning validation** checks that the values are semantically correct in *this specific request context*. A `participant_id` might pass shape validation — it's a string, it matches the `pan_NNNN` format — but if it doesn't belong to the study referenced in the same payload, or if the calling webhook signature corresponds to a different tenant, it is still invalid. Meaning validation requires business logic, not just schema libraries. You have to write it explicitly.

AI drafts skip meaning validation almost universally. It's not in the API docs. It requires knowledge of your data model and your authorization context. The AI cannot infer it. You must add it.

---

## The workflow (copy this)

This is the pattern to apply at every integration seam.

**Step 1: Identify the seam.** Name the specific integration point — "the survey completion webhook from Vendor X" or "the REST response from the incentives API when crediting a participant." One schema per seam.

**Step 2: Write the shape schema first.** Use a schema library. Define every field the handler is allowed to receive. Mark fields required or optional explicitly. Set string length bounds. Constrain enums. Strip or reject extra fields — never allow unknown keys through.

**Step 3: Parse, don't just validate.** Use `schema.parse(payload)` (Zod) or `Model(**payload)` (Pydantic) rather than `schema.safeParse` followed by using the original payload. The parsed/typed output is what your code should use downstream. This ensures the rest of your handler only ever sees validated, typed data.

**Step 4: Add meaning validation immediately after parsing.** Check that the `participant_id` in the payload belongs to the study or cohort the webhook is authorized to touch. Check that the calling webhook's HMAC signature matches the expected source. Check that values that reference your own entities actually exist in your system.

**Step 5: Reject loudly on failure.** Return a 400 with a structured error body. Log a structured event that includes: the seam name, the rejection reason, the offending field (not the raw value if it might be PII), a timestamp, and a correlation ID. Emit an alert if the rejection rate crosses a threshold.

**Step 6: Never use the raw payload downstream.** After parsing, pass only the validated, typed object to your business logic. The raw request body should never be forwarded.

---

## Produce the artifact

Write a boundary validation module for the survey completion webhook seam. It should:

1. Define a shape schema using Zod (TypeScript) or Pydantic (Python) that covers: `participant_id` (string, format-constrained), `study_id` (string), `completed_at` (ISO timestamp string), `score` (number, 0–100 inclusive), and optionally `response_metadata` (object with known keys only). Reject extra fields.

2. Add a meaning-validation step: assert that `participant_id` belongs to the `study_id` in the payload (pseudocode or a real DB lookup stub is fine). Assert that the HMAC signature on the request matches the expected secret for that vendor.

3. On validation failure, return a structured rejection: HTTP 400, a JSON body with `error`, `field`, and `correlation_id`, and a structured log line.

4. Export a single `parseSurveyWebhook(rawPayload, requestSignature, studyContext)` function that callers use. The return type should be the validated, typed object — never the raw payload.

Annotate each section with a comment explaining *why* this check exists (what failure mode it prevents).

---

## Pitfalls

**Validating and then using the raw payload anyway.** The most common mistake. You call `schema.parse(payload)`, get back a typed result, and then write `db.update({ id: payload.participant_id })` using the original untyped variable. Use only the parsed output.

**Treating shape validation as sufficient.** Passing a shape check is not the same as being valid. A well-formed `participant_id` that belongs to a different study is still a dangerous payload. Always add meaning validation.

**Logging the raw injected value.** When you reject a payload, log the field name and the reason — not the raw value if it might be oversized, injected, or PII-containing. A 500,000-character string in your logs is both a log-poisoning risk and a storage cost spike.

**Allowing unknown/extra fields.** Zod's `z.object({...})` passes extra fields through by default. Use `.strict()` or `.strip()` explicitly. Pydantic v2's `model_config = ConfigDict(extra='forbid')` does the same. Know which behavior your library defaults to and override it.

**Writing a schema once and never updating it.** Vendor schemas evolve. When a vendor announces a schema change, update your boundary schema before the change goes live. Treat the schema as a contract you actively maintain, not a one-time artifact.

**Swallowing validation errors silently.** An integration that catches a parse error and returns HTTP 200 anyway is worse than no validation. The vendor thinks the event was processed. Your system silently discarded it. Use structured errors and visible alerting.

**Forgetting that meaning validation is per-request, not per-schema.** Meaning validation depends on runtime context — the calling tenant, the study in scope, the current state of your database. You cannot encode it in a static schema. It must run as imperative code after the parse step.

---

## Terms used

**Boundary / seam** — Any point where data crosses a trust boundary: an HTTP endpoint receiving an inbound webhook, a function consuming a REST response from a satellite tool, a form handler processing user input.

**Schema** — A formal, executable description of the expected shape of a data structure: which fields are required, their types, their constraints. In TypeScript, Zod schemas. In Python, Pydantic models.

**Shape validation** — Checking that a payload's structure matches its schema: required fields present, types correct, strings within bounds, enums in the allowed set. Necessary but not sufficient.

**Meaning validation** — Checking that a payload's values are semantically correct in the current request context: the referenced entity exists in your system, the caller is authorized to touch it, the values are coherent with each other.

**Parse, don't validate** — A design principle: instead of checking a payload and then using the original, parse it into a new typed object and use only that object downstream. Popularized in Haskell but applicable everywhere.

**Reject loudly** — Returning a visible, structured error (HTTP 4xx, structured log, alert) when validation fails. The opposite of silently discarding or silently forwarding a bad payload.

**HMAC signature** — A cryptographic signature on a webhook payload, computed by the sender using a shared secret, that lets the receiver verify the payload actually came from the expected source and was not tampered with in transit.

**Wrong-owner ID** — A valid-formatted identifier that refers to an entity the calling system has no authorization to access or mutate. Passes shape validation; fails meaning validation.

**Silent corruption** — A data mutation that occurs without raising an error or alert, making it invisible to operators until downstream symptoms appear (wrong incentive balance, corrupted survey result, misattributed profile attribute).

**Correlation ID** — A unique identifier attached to a request or event, included in all log lines related to that event, enabling an operator to trace a single transaction across multiple systems and log streams.

---

## Going deeper

The "parse, don't validate" principle was articulated precisely in Alexis King's 2019 essay of the same name. The core idea: a validation function that returns a boolean gives you confidence but leaves you holding the original untyped value. A parse function that returns a new typed value (or throws) gives you a proof — after the parse, you cannot accidentally use the untyped original. This distinction is especially important in TypeScript, where it's easy to validate with one variable and mutate with another.

Zod's `.strict()` mode and Pydantic's `extra='forbid'` are worth understanding in depth. The default permissive behavior exists because API consumers often want to ignore new fields gracefully — but at an integration seam where you own both sides, unknown fields are a signal, not noise. They mean either your schema is out of date or the sender is sending something unexpected.

For meaning validation specifically, the pattern of "extract the authorization context from the request, then assert the payload is consistent with it" maps cleanly onto how PanelOps frames agent tool calls: every inbound event should carry enough context to answer "who is asking, and are they allowed to touch the entity they named?" before any mutation happens. This is the same discipline as least-privilege auth (Lesson L05), applied at the data layer rather than the identity layer.

Webhook HMAC verification is frequently omitted in AI-generated handlers because it requires a shared secret that wasn't in the prompt. Always verify it. Most survey and payments vendors provide HMAC-SHA256 signatures on their webhook payloads. The verification is five lines of code and it is the difference between an endpoint that only your vendor can trigger and an endpoint that anyone on the internet can POST to.

Finally, consider the operational feedback loop. A boundary schema that rejects silently is almost as bad as no schema. You want: a counter of rejected payloads per seam, an alert when the rejection rate rises above a baseline (which would indicate a vendor schema change or an attempted injection), and enough structured log detail to reconstruct what was wrong without logging raw PII. That alerting is what turns "hardening" from a one-time code review into an ongoing operational signal.
