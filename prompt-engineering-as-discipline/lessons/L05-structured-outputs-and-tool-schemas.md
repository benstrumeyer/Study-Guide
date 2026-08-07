# Structured Outputs and Tool Schemas
> Constrain the decode to a schema instead of asking nicely for JSON — then still validate what comes back.

**Tier:** 5/10 - Intermediate | **Lesson handle:** `structured-outputs-and-tool-schemas`

## Intuition

Somewhere around your third production integration you'll write a prompt that ends with "Respond only in valid JSON, no other text." Then a Tuesday-afternoon request comes back wrapped in a markdown code fence, or with a trailing "Here's the JSON you requested:", or with a comment slipped in after the closing brace, and your parser throws. You add a regex to strip code fences. Two weeks later a field is missing because the model decided a value was "not applicable" and omitted the key instead of writing `null`. You add a default. This is not a prompting problem you can word your way out of — you're asking a next-token predictor to also act as a serializer, and prose instructions about format are just more text competing with everything else in the prompt for the model's attention.

The fix is to stop asking and start constraining. Structured output modes and tool-calling schemas change where the guarantee lives: instead of the model choosing to comply with a format description, the decoding process itself is restricted to only ever produce tokens that keep the output valid against a schema. It's the difference between telling someone "please only pick a card from this deck" and physically handing them a deck with no other cards in reach. The model can still choose *badly* — wrong values, hallucinated content, a field it shouldn't have filled — but it categorically cannot produce syntactically malformed output when true schema-constrained decoding is in play. That collapses an entire category of production bugs (unparseable responses) down to zero, while leaving a different category (wrong values in a well-formed shape) fully intact. Knowing which category you've eliminated and which one is still your problem is the whole lesson.

## What's actually happening

There are two related but distinct mechanisms, and conflating them is where most confusion starts.

**JSON mode / structured outputs** constrains the model's *response* to be a JSON object (or, in stronger implementations, JSON matching a specific schema you supply — property names, types, required fields, enums, nesting). Under the hood, providers that do this properly use constrained decoding: at each token-generation step, the set of tokens the model is allowed to sample from is masked down to only those that keep the partial output on a path toward valid JSON (and, for schema-constrained variants, valid against your schema). This is enforced at the sampling layer, not by the model "trying hard" — it's closer to a grammar-constrained parser sitting between the model's raw probability distribution and the token it actually emits. Weaker "JSON mode" implementations only guarantee syntactic JSON validity (parseable braces and quotes) without guaranteeing your schema's shape; read your specific vendor's documentation carefully, because "JSON mode" and "structured outputs" are not always the same guarantee, and the strength of that guarantee varies by provider and has changed over time as the field matures.

**Tool schemas / function calling** is a related but separate mechanism: instead of asking the model to describe an action in prose ("I would call the search function with query X"), you define typed tool definitions up front — name, description, and a parameter schema — and the model emits a structured tool-call object when it decides to invoke one. This does double duty. First, it gives you the same decode-time shape guarantee as structured outputs, scoped to that tool's parameters. Second, and more importantly, it changes *what the model is doing conceptually* — it's not generating a JSON blob that happens to look like a function call, it's selecting from a closed set of available actions and filling in typed arguments for the one it picked. That framing measurably improves the model's ability to pick the right action and fill arguments correctly, independent of the formatting guarantee, because the tool definitions become part of what the model is conditioned on when deciding what to do next, not just how to format what it already decided.

The critical thing both mechanisms share: they constrain *shape*, not *content*. A schema-constrained decode can still produce a syntactically perfect JSON object where the `"total"` field is arithmetically wrong, the `"date"` field is a plausible-looking but nonexistent date, or the `"tool_name"` field names a real tool with hallucinated argument values. Schema conformance is a necessary condition for a usable response, never a sufficient one. This is why "then still validate and repair" isn't a hedge tacked onto the end of the lesson — it's the other half of the technique. Constrained decoding buys you parseability for free; it does not buy you correctness, and treating a 200-status schema-valid response as "done" is the single most common mistake teams make the first time they adopt this.

> **Common misconception:** "I turned on JSON mode / structured outputs, so I don't need a parser or a try/catch anymore." Schema-constrained decoding eliminates malformed JSON, but it does not eliminate wrong values, missing business-logic constraints your schema can't express (e.g. "end_date must be after start_date"), or provider-side failures where the constraint mechanism itself has a bug or a fallback path. You still validate. You just validate a narrower, more useful set of failure modes.

Here's the decision most teams actually need to make when a JSON-shaped response fails validation:

```mermaid
flowchart TD
    A[Model returns response] --> B{Parses as valid JSON?}
    B -- No --> C[Decoding constraint failed<br/>or provider fallback triggered]
    C --> D[Retry with stricter mode /<br/>escalate to on-call, this is rare<br/>and usually infra, not the model]
    B -- Yes --> E{Matches schema:<br/>required fields, types, enums?}
    E -- No --> F[Schema-conformance repair:<br/>retry with the error appended,<br/>or programmatic coercion]
    E -- Yes --> G{Passes semantic /<br/>business-logic checks?}
    G -- No --> H[Content repair: re-ask with<br/>the specific violation named,<br/>or reject and fall back]
    G -- Yes --> I[Accept and use]
    F --> B
    H --> G
```

**The failure you catch determines the fix: syntax failures are rare and structural, schema failures are retry-with-feedback, semantic failures need domain validation you write yourself.**

## The workflow (copy this)

1. **Define the schema before you write the prompt, not after.** Decide the exact fields, types, required-vs-optional, and enums you need downstream. If you can't describe the shape precisely, you're not ready to constrain the decode — go back to prose output and figure out the shape first.
2. **Prefer the strongest structured-output guarantee your provider offers over a weaker "JSON mode."** Check the vendor's current documentation for what's actually enforced (full schema conformance at decode time vs. syntactic-JSON-only) — this has been an area of active, fast-moving improvement across vendors, so don't rely on stale assumptions.
3. **For anything that represents an action rather than a data extraction, use a typed tool definition instead of a JSON-shaped answer field.** "Extract the invoice total" is structured output. "Decide whether to call the refund API and with what amount" is a tool call. Don't force the second into the first just because both end up as JSON.
4. **Write tool/schema descriptions like documentation, not like a comment.** The description string is part of the prompt the model conditions on — vague descriptions ("the search tool") produce vague tool-selection behavior the same way vague instructions produce vague prose.
5. **Keep the schema minimal.** Every field you add is a field the model must fill even when it has no good value for it — this is a direct source of hallucinated content in otherwise well-formed output. Optional fields and explicit "null/unknown" affordances reduce this.
6. **Parse defensively even when the provider guarantees shape.** Wrap the parse in error handling regardless — provider guarantees can have edge cases, timeouts, or fallback paths you don't control.
7. **Validate content, not just shape, with your own rules.** Range checks, cross-field consistency, referential checks against your actual data (does this order ID exist?) — none of this is the model's job to self-police, and none of it is covered by schema conformance.
8. **On a validation failure, repair before you give up.** The cheapest repair is almost always: send the failed output and the specific validation error back to the model and ask it to fix that one thing, rather than regenerating from scratch or failing the request outright.
9. **Log schema-conformant-but-wrong cases separately from malformed-output cases.** They have different causes and different fixes, and conflating them in your error metrics hides which problem you actually have.

## Produce the artifact

Sketch, for a task you actually have (or invent one — "extract line items from a receipt image description" works fine), these four things in order:

1. **The schema itself** — field names, types, which are required, any enums. Keep it to what a downstream consumer genuinely needs; if you can't justify a field's presence to that consumer, cut it.
2. **One tool definition**, if your task has any action/decision component at all (even something as simple as "flag_for_review: boolean, reason: string"). Write its name and description as if a teammate with no other context has to decide, from that string alone, whether to use it.
3. **Two validation rules that schema conformance cannot catch** — pick real business logic, not "is this a string." Example pairs: "refund amount must not exceed original order total," "shipping_date must be on or after order_date."
4. **A one-sentence repair strategy** for what happens when rule 3 fails — retry-with-error-appended, reject-and-flag-for-human, or programmatic clamp/coercion. State which one and why that one fits this field.

This exercise is deliberately small — the point is forcing the schema-design decision and the validation-design decision to happen as two visibly separate steps, because in practice teams collapse them into one and then wonder why "valid JSON" incidents and "wrong answer" incidents get tracked as the same bug category.

## Pitfalls

- **Treating schema validity as correctness.** Covered above, but it bears repeating because it's the pitfall every other pitfall on this list is a variant of.
- **Cramming an agentic decision into a data-extraction schema.** If the model needs to choose *whether* to act and *what* to act with, that's a tool call with clear semantics, not a JSON field named `"action"` with a free-text value you regex-match against later.
- **Schemas so large the model fills fields with noise.** A twenty-field schema where twelve fields rarely have real values invites the model to hallucinate plausible-sounding filler rather than leave them empty, because "empty" often isn't a clearly modeled option unless you design for it (nullable types, explicit "unknown" enum values).
- **No repair loop, only a retry-from-scratch loop.** Regenerating the whole response after a validation failure throws away the correct 90% of the output along with the wrong 10%. A targeted repair prompt ("the `total` field must equal the sum of `line_items` — please correct just that") is cheaper and more reliable.
- **Assuming schema-constrained decoding is free.** It generally changes the shape of generation but is not zero-cost — depending on schema complexity and provider implementation it can affect latency or interact with other generation parameters. Verify against current vendor documentation and your own benchmarks for the specific case; don't assume prior experience with one provider's implementation transfers unchanged to another's or to a newer version of the same one.
- **Trusting a tool's argument values because the call was well-formed.** A tool call with a syntactically perfect `{"user_id": "12345"}` argument is not evidence that `12345` is a real user ID. Validate tool arguments against your actual system state before executing anything with side effects — this matters even more than for plain data extraction because tool calls can trigger real actions.
- **Silently coercing instead of logging.** If your repair layer clamps an out-of-range value or fills a missing field with a default, that's useful signal about prompt or schema quality being lost if you don't log it. Silent coercion hides a fixable prompt problem behind a "working" system.

## Terms used

- **Constrained decoding** — restricting the set of tokens the model may sample at each generation step so the output stays on a path toward a valid target (a JSON grammar, a specific schema), enforced during generation rather than checked afterward.
- **JSON mode** — a provider feature guaranteeing the response is syntactically valid JSON; does not necessarily guarantee it matches a specific schema unless the provider's documentation says so explicitly.
- **Structured outputs / schema-constrained output** — a stronger guarantee than plain JSON mode: the response conforms to a schema you supply (field names, types, required fields, enums), enforced at decode time.
- **Tool call / function call** — a structured, typed request the model emits to invoke a predefined action, distinct from prose that merely describes an action.
- **Tool schema** — the typed definition (name, description, parameter types) you provide for a tool, which becomes part of what the model conditions on when choosing and filling in actions.
- **Schema conformance** — the property that a response matches the shape (types, required fields, enums) you defined, independent of whether the values inside it are correct.
- **Validation** — checking a response, post-generation, against rules the schema itself can't express (business logic, cross-field consistency, referential integrity against real data).
- **Repair** — correcting a schema-conformant-but-wrong or non-conformant response, typically by re-prompting with the specific error rather than regenerating from nothing.

## Going deeper

Every major model vendor publishes prompting and API guidance that covers structured outputs and tool/function calling in more depth than fits here — their documentation is the right place to check the *current* strength of a given provider's guarantee (full schema enforcement vs. syntax-only), since this has been an area of ongoing, provider-specific improvement and the details are exactly the kind of thing that goes stale in a static lesson. When you're choosing between providers or deciding whether to trust a "structured output" claim for a production system, read the current vendor documentation directly rather than relying on secondhand summaries (including this one) for the specifics of what's enforced. The regression-testing half of "validate and repair" — building a golden set that catches schema-conformant-but-wrong regressions before they ship — is its own discipline, covered in the testing/regression lesson later in this guide; this lesson only covers the decode-time and single-response validation layer.

## Check yourself

1. What's the difference between "JSON mode" and "structured outputs" as used by most vendors, and why does that difference matter when you're deciding whether to trust a response's shape?
2. Why does using a typed tool schema instead of a JSON-shaped prose answer improve more than just parseability?
3. Give an example of a validation rule that schema conformance can never catch, and explain why.
4. When a response fails a business-logic validation check, why is "re-ask with the specific error" usually better than "regenerate the whole response from scratch"?
5. Why can a large schema with many rarely-used fields actively cause hallucination, rather than merely being inefficient?

<details><summary>Answers</summary>

1. JSON mode typically guarantees only syntactic validity (parseable JSON), while structured outputs guarantee conformance to a specific schema you supply (field names, types, required fields, enums). Trusting a JSON-mode response to have the fields you need without checking is a category error — check current vendor docs for which guarantee you're actually getting.
2. Because the tool definitions become part of what the model conditions on when *deciding what to do*, not just how to format a decision it already made in prose — this improves action-selection and argument-filling accuracy, on top of the shape guarantee it also provides.
3. Any cross-field or referential rule, e.g. "shipping_date must be on or after order_date" or "this user_id must exist in our system" — a schema can constrain a field to be a well-typed date or string, but it has no way to know about relationships between fields or facts about the outside world.
4. Regenerating from scratch discards everything the model got right along with the one thing it got wrong, and gives no guarantee the retry doesn't introduce a new error elsewhere. A targeted repair prompt fixes exactly the identified problem and is both cheaper and more reliable.
5. A schema field the model has no real value for is a field it will still be pressured to fill, because "leave empty" often isn't a well-modeled option unless the schema explicitly supports null/unknown values — so it produces a plausible-sounding value instead. Fewer, better-justified fields reduce the surface area for this.

</details>

## TL;DR

- Constrained decoding restricts *which tokens can be sampled* at generation time so output stays on a path toward a valid schema — the guarantee lives in decoding, not in the model "trying to comply."
- "JSON mode" (syntax-valid) and "structured outputs" (schema-conformant) are not the same guarantee — check current vendor docs for which one you're getting.
- Tool/function schemas do double duty: shape guarantee plus better action-selection, because the model conditions on typed tool definitions rather than describing an action in prose.
- Schema conformance is necessary, never sufficient — a well-formed response can still be factually or logically wrong.
- Keep schemas minimal; every field the model has no good value for is a hallucination risk.
- Always validate content with your own business-logic rules; the schema can't express cross-field or referential constraints.
- Prefer targeted repair (re-ask with the specific error) over full regeneration on validation failure.
- Log coercions and repairs — silent fixes hide fixable prompt/schema problems.
- Validate tool-call arguments against real system state before executing anything with side effects.
- This lesson covers single-response validation; catching regressions across many responses over time is the testing/regression lesson later in this guide.
