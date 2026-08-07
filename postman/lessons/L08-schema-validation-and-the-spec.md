# Schema Validation and the Spec

> Asserting payload shape with Ajv, writing schemas with deliberate strictness, Spec Hub and OpenAPI, and why this is not contract testing.

**Tier:** Advanced
**Lesson handle:** For one response body from a real request in your collection, write a JSON Schema with `required` on the fields your downstream code actually reads and an explicit `additionalProperties` decision, assert it with Ajv directly, then deliberately break the schema against a mutated response (drop a required field, change a type, add an unexpected property) and confirm each break is caught — and each expected non-breaking change survives.

---

## Intuition

Picture two ways a delivery can go wrong. In the first, the truck never shows up. You notice immediately — there's a gap where a package should be, an alert fires, someone calls the depot. In the second, the truck shows up on time, backs into the driveway, and drops off a box. Everything about the delivery event looks perfect. It's only when you open the box three days later, expecting a replacement part, that you find a different part entirely — same shape of box, wrong contents.

"Status is 200" is watching the truck arrive. It tells you the delivery event happened. It tells you nothing about what's in the box.

Most engineers instrument the first failure mode obsessively — uptime monitors, 5xx alerts, latency dashboards — because it's loud and it's the classic definition of "the service is down." But the failures that actually chew through a team's week are almost never "the truck didn't show up." They're: a field that used to be a number is now a string because someone added a currency symbol upstream. An enum that only ever had three values quietly grew a fourth, and your `switch` statement's default case now runs in production for a fifth of your traffic. A field your integration has depended on for two years vanished from the response because nobody who removed it knew you were reading it.

None of those show up as an outage. The status code is still 200. The response still arrived, still parsed as JSON, still "worked" in the sense that nothing threw. The box arrived on schedule; it's just got the wrong thing in it. This lesson is about opening the box — asserting the shape of what came back, not just the fact that something came back.

---

## What's actually happening

### The move from status to shape

A request in Postman gives you a response object with a status code, headers, and a body. The laziest possible assertion, and a genuinely necessary one, is:

```js
pm.test("status code is 200", function () {
  pm.response.to.have.status(200);
});
```

This is not wrong. It's just shallow. It catches the truck-didn't-arrive class of failure and nothing else. A response can have status 200 and still be catastrophically wrong for whoever consumes it — a field renamed, a type flipped from number to string, a nested object flattened, a required field turned optional and then omitted under some conditions you didn't happen to test.

The next rung up is asserting one field:

```js
pm.test("has an id", function () {
  const json = pm.response.json();
  pm.expect(json.id).to.exist;
});
```

That's better, but it's spot-checking. It tells you the one thing you thought to check about is still there. It says nothing about the twenty other fields your integration also reads, and nothing about types, nesting, or the fields that must be absent.

The rung above that is asserting the whole shape at once — a schema. A schema says, in one place: these fields must exist, these are their types, these fields are optional, and here's what happens if a field shows up that nobody declared. One assertion, the entire contract for this response, checked every time the request runs.

### The built-in move: `pm.response.to.have.jsonSchema`

Postman's sandbox exposes a chai-style assertion built for exactly this:

```js
const schema = {
  type: "object",
  required: ["id", "email", "status"],
  properties: {
    id: { type: "string" },
    email: { type: "string" },
    status: { type: "string", enum: ["active", "suspended", "pending"] }
  },
  additionalProperties: true
};

pm.test("response matches user schema", function () {
  pm.response.to.have.jsonSchema(schema);
});
```

That's the whole shape of a user object checked in one assertion. If `status` comes back as `"archived"` — a value nobody added to the enum — this fails. If `id` comes back as a number because someone changed a database column type, this fails. If `email` is missing entirely, this fails. All three of those pass a bare status-code check.

### tv4 versus Ajv — and why it matters which one runs

The Postman sandbox ships two different JSON Schema validators under the hood: **tv4**, an older implementation of JSON Schema draft-4, and **Ajv**, a modern, actively maintained validator supporting newer schema drafts. Which one `pm.response.to.have.jsonSchema()` reaches for by default has shifted across Postman's history, and tv4 is the legacy option — it's slower, it only understands draft-4 semantics, and it has known gaps in how it handles some of the keywords you'll want for a strict schema (particularly around `additionalProperties` interacting with `$ref`, and some format validations).

The practical guidance is simple: **use Ajv.** If your schema stays simple — flat objects, primitive types, `required`, `enum`, `additionalProperties` — the built-in `jsonSchema` assertion will very likely work fine regardless of which validator answers it, because that subset is stable across both. The trouble starts when your schema gets structurally interesting.

### Where the built-in assertion runs out of road: `$ref`

JSON Schema lets you define a piece of shape once and reference it elsewhere with `$ref`, which is exactly what you want the moment two endpoints both return an `address` object, or a response has a list of the same nested `item` shape repeated:

```json
{
  "type": "object",
  "properties": {
    "billingAddress": { "$ref": "#/definitions/address" },
    "shippingAddress": { "$ref": "#/definitions/address" }
  },
  "definitions": {
    "address": {
      "type": "object",
      "required": ["street", "city", "postalCode"],
      "properties": {
        "street": { "type": "string" },
        "city": { "type": "string" },
        "postalCode": { "type": "string" }
      },
      "additionalProperties": false
    }
  }
}
```

Schemas with `$ref` are exactly where the two validators most reliably disagree, and where relying on whichever one the built-in assertion happens to use becomes fragile. The fix is to stop delegating to the assertion helper and drive Ajv yourself, since it's available in the sandbox to `pm.require()` or reference directly, and write the assertion by hand:

```js
const Ajv = require('ajv');
const ajv = new Ajv({ allErrors: true });

const schema = { /* the $ref-heavy schema above */ };
const validate = ajv.compile(schema);
const valid = validate(pm.response.json());

pm.test("response matches address schema (Ajv, $ref-aware)", function () {
  pm.expect(valid, JSON.stringify(validate.errors)).to.be.true;
});
```

The payoff of doing it this way isn't just correctness — `validate.errors` gives you a structured list of exactly which field failed and why, which is a meaningfully better failure message than the built-in assertion's generic "schema didn't match." For flat schemas, the built-in assertion is fine and less code. For anything with `$ref`, nested `definitions`, or `allOf`/`oneOf` composition, invoke Ajv directly.

### Writing schemas with deliberate strictness

A schema is a decision document as much as a validation tool, and the two decisions that matter most are `required` and `additionalProperties`.

**`required` is not "everything I saw in the response."** Copying every key from a sample response into `required` produces a schema that's technically thorough and practically useless — it breaks the moment the API adds a genuinely optional field, or omits a null field instead of sending it as `null`, and your team starts ignoring the schema check because it fails constantly for reasons nobody cares about. The right question for each field is: *does something downstream actually read this and break if it's missing?* If your integration reads `user.email` to send a receipt, `email` belongs in `required`. If `user.middleName` is displayed on a profile page nobody built yet, it doesn't — mark it optional, and add it to `required` the day something depends on it.

**`additionalProperties` is an explicit strictness dial, and both settings trade something away.**

Set `additionalProperties: false` and the schema fails the moment the response contains *any* key you didn't declare. This is a closed schema. It catches accidental data leakage immediately — an internal `_debug` field that should never have left the service, an `internalNotes` string that leaked past a serializer, a whole nested object that got included by mistake. The cost: every time the API team adds a new field to the response — even one your integration doesn't care about and that breaks nothing — your schema check fails, and you're back in the file adding it to `properties` before you can merge anything else.

Set `additionalProperties: true` (or omit it, since that's the JSON Schema default) and new fields sail through silently. Nothing breaks when the API grows in a backward-compatible way, which is most of the time, and that's exactly the point — you want your tests to be quiet when nothing is actually wrong. The cost: an open schema doesn't catch leakage. If a field crosses the API boundary that shouldn't have, this schema shrugs.

Neither setting is "correct" in general. The decision is what you're defending against. For a response shape whose exact field set is deliberately controlled — say, a payload that's contractually not supposed to expose internal identifiers — go closed. For a response shape where you expect the API to keep growing and you specifically don't want your suite to be the thing that breaks on every additive change, go open. What you should never do is leave it unset without having made the choice on purpose — that's an accidental "open," not a considered one.

```mermaid
flowchart TD
    Start["New field appears<br/>in the response"] --> Q{"additionalProperties<br/>setting?"}
    Q -->|"false (closed)"| Closed["Schema check fails<br/>on the new field"]
    Q -->|"true / omitted (open)"| Open["Schema check<br/>passes silently"]

    Closed --> ClosedGood["Catches: accidental leakage<br/>(internal fields, debug data,<br/>unintended exposure)"]
    Closed --> ClosedCost["Trades away: quiet passes on<br/>ordinary additive API growth —<br/>every new field is a fire drill"]

    Open --> OpenGood["Catches: nothing extra —<br/>survives non-breaking additions<br/>without noise"]
    Open --> OpenCost["Trades away: silent leakage —<br/>an unintended field crosses<br/>the boundary undetected"]

    RequiredNote["Separately: required lists only<br/>fields something downstream<br/>actually reads and would break<br/>without — not every observed key"]

    style ClosedGood fill:#1a4d2e,color:#fff
    style OpenGood fill:#1a4d2e,color:#fff
    style ClosedCost fill:#5c1a1a,color:#fff
    style OpenCost fill:#5c1a1a,color:#fff
```

### The assertion depth ladder

Laying the levels out end to end makes it clear what each buys you and what it still misses:

```mermaid
flowchart TD
    L1["Status only<br/>pm.response.to.have.status(200)"] --> L1c["Catches: outages, wrong routing,<br/>server errors<br/>Misses: everything about the body"]
    L2["Status + one field<br/>pm.expect(json.id).to.exist"] --> L2c["Catches: that one field vanishing<br/>Misses: types, every other field,<br/>enum drift, unexpected properties"]
    L3["Full schema<br/>jsonSchema() or Ajv.compile()"] --> L3c["Catches: missing required fields,<br/>type changes, bad enum values,<br/>(optionally) leaked properties<br/>Misses: business rules across fields,<br/>values that are wrong but well-typed"]
    L4["Schema + semantics<br/>schema assertion plus hand-written<br/>pm.test checks on values/relationships"] --> L4c["Catches: e.g. endDate before startDate,<br/>total not equal to sum of line items,<br/>a status value that's structurally valid<br/>but logically impossible here<br/>Misses: anything not written down"]

    L1 --> L2 --> L3 --> L4
```

That fourth rung matters because a schema only knows about shape, not meaning. A schema happily accepts `{"startDate": "2026-08-01", "endDate": "2026-07-01"}` — both are correctly typed strings — even though an end date before a start date is nonsense for whatever this resource represents. Catching that requires an ordinary hand-written `pm.test` sitting alongside the schema assertion, checking the specific business rule. Schema validation and semantic assertions aren't competitors; the schema clears the shape so your semantic checks can focus on the handful of relationships that actually matter, instead of re-deriving "does this field even exist" every time.

### Where the schema comes from: Spec Hub

Writing every schema by hand from a sample response works, but it's manual and it drifts from whatever the actual API contract is supposed to be. If your API has a real specification, Postman's current home for that work is **Spec Hub** — the current name for spec design in Postman, replacing what used to be called the API Builder. Postman publishes an explicit migration guide for moving existing work from the API Builder into Spec Hub, and that migration supports specs written in OpenAPI, AsyncAPI, protobuf, and GraphQL. It does not support OpenAPI 1.0, RAML, or WSDL — if your spec is in one of those formats, migration isn't a supported path.

The workflow that matters for this lesson is importing an existing OpenAPI document and generating a collection from it: Postman reads the spec, builds requests for the documented endpoints with their expected parameters, and — because an OpenAPI document already contains schema information for request and response bodies — that schema information is available to build your assertions from, rather than reverse-engineering shape from whatever a sample response happened to contain that day. A schema derived from the actual spec is more likely to reflect what the API is contractually supposed to return, as opposed to what it happened to return once during a manual test.

```mermaid
sequenceDiagram
    participant Dev as Engineer
    participant Spec as OpenAPI document
    participant SH as Spec Hub
    participant Coll as Generated collection
    participant API as Running API
    participant Resp as Response

    Dev->>Spec: Author/maintain the spec
    Dev->>SH: Import OpenAPI document
    SH->>Coll: Generate requests<br/>(endpoints, params, schemas)
    Dev->>Coll: Run a request
    Coll->>API: Send request
    API-->>Resp: Return response
    Coll->>Resp: Assert against schema<br/>(from the spec, via Ajv)
    Resp-->>Dev: Pass, or fail with<br/>the specific field that broke
```

### Why this is not contract testing

It's worth being precise about what a passing schema assertion actually proves, because it's less than it feels like. When a schema check passes in your collection, it proves: on this one run, against this one environment, this one response from this one endpoint had the shape you declared. That's genuinely useful. It is not a contract.

A real contract, in the sense the term is used for **consumer-driven contract testing**, involves the consumer's actual expectations being captured, shared with the provider, and checked automatically before the provider is allowed to deploy something that would break them. That setup has moving parts a Postman schema assertion doesn't have and isn't trying to have: a **broker** that stores and distributes the contract between consumer and provider teams, verification that runs the *provider's* code against *the consumer's* declared expectations (not just against sample requests someone wrote), and a **deploy gate** — the provider's CI pipeline is blocked from shipping if it would violate a contract some consumer depends on.

A Postman schema assertion has none of that. There's no broker. There's no formal declaration of what any particular consumer needs — the schema is whatever you wrote, based on what you believe you depend on, and nothing enforces that it's complete or current. Most importantly, there's no deploy gate: a provider team can ship a breaking change and your Postman collection will fail the *next time someone happens to run it*, which could be minutes after the break or could be whenever the next scheduled run or manual check happens to land. Nothing on the provider's side stops that deploy from going out.

So when "a provider deploys and breaks consumers" is the actual problem you're trying to solve — multiple teams depending on an API, changes routinely breaking someone downstream, and the desire to catch that *before* it ships rather than after — the right tool is consumer-driven contract testing, with a broker and a gate in the provider's pipeline. What Postman schema assertions are genuinely good for for is a **post-deploy smoke complement**: run against production or staging after a deploy (or on a schedule) and catch it fast if something already shipped is wrong. That's real value — it's just downstream detection, not upstream prevention. Don't sell a schema check in a collection as the thing standing between a bad deploy and a broken consumer. It isn't standing there at all; it's checking the wreckage after the fact, quickly.

---

## The workflow (copy this)

1. **Start from a real response.** Run the request whose shape you want to guard, and capture the raw JSON body from the response viewer.

2. **Decide what actually depends on this shape.** List the fields your code — or whatever consumes this response — reads. This becomes your `required` list. Everything else in the response is either optional (declared in `properties` with no `required` entry) or left out of `properties` entirely if you truly don't care about it.

3. **Make the `additionalProperties` call on purpose.** Ask: am I defending against leakage (go `false`), or defending against my own tests breaking on harmless growth (go `true`)? Write down which one you chose and why — future you, or a teammate, will otherwise have to reverse-engineer the intent.

4. **Write the schema.** Start flat. If nothing in your response needs `$ref` (no shared nested shapes, no schema composition), the built-in assertion is enough:

   ```js
   pm.test("shape check", function () {
     pm.response.to.have.jsonSchema(schema);
   });
   ```

5. **If the schema needs `$ref`, `definitions`, or composition keywords, switch to Ajv directly.** Compile the schema, validate the parsed response, and assert on the boolean result with the errors array included in the failure message so a broken test tells you exactly which field failed:

   ```js
   const Ajv = require('ajv');
   const ajv = new Ajv({ allErrors: true });
   const validate = ajv.compile(schema);
   const valid = validate(pm.response.json());
   pm.test("shape check ($ref-aware)", function () {
     pm.expect(valid, JSON.stringify(validate.errors)).to.be.true;
   });
   ```

6. **Add semantic checks alongside the schema, not instead of it.** Anything that's a relationship between fields, or a business rule a type system can't express, gets its own `pm.test` next to the schema assertion.

7. **If a real OpenAPI spec exists, import it into Spec Hub and generate the collection from there** rather than hand-typing requests, and pull the response schemas from the spec's own definitions rather than re-deriving them from a sample response.

8. **Deliberately break a copy of the response and confirm the schema catches it.** Drop a required field, flip a type, add an enum value that isn't declared, and — separately — add an undeclared property to check your `additionalProperties` choice does what you intended. If any of those pass when they should fail, the schema is wrong, not the response.

9. **Name the assertion honestly.** If someone asks whether this collection "does contract testing," the answer is no — it does schema validation on individual runs, and it's a useful post-deploy smoke check, not a pre-deploy gate.

---

## Produce the artifact

Take one request in your collection that returns a JSON body you actually rely on. Produce:

1. **The captured sample response** — paste the raw JSON body you're building the schema from.

2. **The schema itself**, written with a deliberate `required` list (only fields something downstream reads) and an explicit `additionalProperties` choice, with a one-line comment stating which failure mode you're trading away (leakage detection vs. tolerance for growth).

3. **The assertion code** — either the built-in `pm.response.to.have.jsonSchema(schema)` call if the schema is flat, or a direct Ajv `compile`/`validate` call if you used `$ref` or composition, wired into a `pm.test`.

4. **Three mutated copies of the sample response**, each breaking the schema a different way:
   - one with a required field removed
   - one with a field's type changed (e.g., a string where a number was declared)
   - one with an enum field set to a value not in your declared `enum` list

   Run the schema assertion against each by hand (swap the mutated JSON in for `pm.response.json()` in a scratch script, or paste it into a quick Node/Ajv snippet) and confirm each one fails, with the failure message pointing at the actual broken field.

5. **One additive, non-breaking mutation** — a genuinely new, harmless field added to the response — and confirm your schema's `additionalProperties` setting produces the result you intended: a pass if you chose open, a deliberate fail if you chose closed and you're testing the leakage-detection case on a field that shouldn't exist.

6. **A two- or three-sentence note** stating plainly what this check does and doesn't prove: it proves this response, this run, this environment, matches this declared shape. It does not prove any consumer's expectations are being honored, and it does not block a provider deploy — it's a smoke check, not a gate.

---

## Pitfalls

**Copying every observed field into `required`.** A schema built by dumping the entire sample response into `required` breaks on the first legitimate optional field or the first response where a nullable field is simply omitted rather than sent as `null`. The team starts treating red as noise, which is the actual failure mode you were trying to prevent in the first place — a schema check nobody trusts is worse than no schema check, because it still costs attention on every run.

**Leaving `additionalProperties` unset without deciding.** JSON Schema's default is permissive (`true`-equivalent, effectively open). If you never think about it, you've defaulted into "don't catch leakage" without ever making that choice on purpose. That's fine if it's what you'd have picked anyway — but confirm it, don't inherit it by accident.

**Trusting the built-in `jsonSchema` assertion on a `$ref`-heavy schema without checking the result carefully.** The legacy tv4 validator and Ajv can diverge on how they resolve references and composition keywords. If your schema has `$ref`, `definitions`, `allOf`, or `oneOf`, don't assume the built-in helper is running the validator you expect — invoke Ajv directly so you control exactly what's validating and get a structured error list back.

**Treating a passing schema assertion as proof an integration won't break.** A schema check only covers the fields you thought to declare, on the one response you happened to get, on the one run that happened to execute. A field you never depended on can change shape freely and your schema — correctly — says nothing about it, because you didn't ask it to.

**Calling this "contract testing" in a planning doc or a postmortem.** It sets the wrong expectation for what will and won't get caught before a bad deploy ships. Schema validation in a collection has no broker, no consumer-declared expectations, and no deploy gate on the provider's side. If the actual goal is to stop a provider from shipping a breaking change, that requires consumer-driven contract testing wired into the provider's pipeline — a schema assertion here is a smoke check that runs after the fact, not a gate that runs before it.

**Writing a schema once and never revisiting it as the API evolves.** A schema is a snapshot of a decision, not a permanent fact. When the API team adds a genuinely new required field your integration now depends on, or removes one you were relying on, the schema needs to change with it — otherwise it's either failing constantly for no reason or silently no longer checking something that matters.

**Forgetting that a schema doesn't understand relationships between fields.** A schema will pass a response where two fields are individually well-typed but jointly nonsensical — a discount percentage of 150, an end date before a start date, a total that doesn't match the sum of its line items. Those need their own explicit `pm.test` checks; a schema assertion isn't going to catch them no matter how carefully you write it.

---

## Terms used

**JSON Schema** — A specification for describing the shape of JSON data: which fields exist, their types, which are required, and rules like enumerated allowed values or nested object structure.

**`pm.response.to.have.jsonSchema(schema)`** — Postman's built-in chai-style assertion that validates a response body against a JSON Schema object in one call.

**tv4** — A JSON Schema draft-4 validator implementation shipped in the Postman sandbox. Legacy; slower and has known gaps with some schema keywords, particularly involving `$ref`.

**Ajv** — A modern, actively maintained JSON Schema validator also shipped in the Postman sandbox. The validator to prefer for anything beyond a simple flat schema, and the one to invoke directly for `$ref`-heavy schemas rather than relying on the built-in assertion to pick it.

**`$ref`** — A JSON Schema keyword that references a shape defined elsewhere in the same schema (commonly under `definitions`), so a shared shape like an address or line item is defined once and reused.

**`required`** — The JSON Schema keyword listing which properties must be present for the document to be valid. Should be scoped to fields something downstream actually depends on, not every field observed in a sample response.

**`additionalProperties`** — The JSON Schema keyword controlling whether properties not listed in `properties` are allowed. `false` closes the schema (catches leakage, breaks on harmless additive growth); `true` or omitted opens it (tolerates growth, misses leakage).

**Spec Hub** — Postman's current home for designing and managing API specifications, replacing the older API Builder. Supports importing and migrating OpenAPI, AsyncAPI, protobuf, and GraphQL specs; does not support OpenAPI 1.0, RAML, or WSDL.

**OpenAPI** — A specification format for describing REST APIs, including endpoints, parameters, and request/response schemas. A collection can be generated from an imported OpenAPI document.

**Consumer-driven contract testing** — A testing approach where a consumer's expectations of a provider's API are captured, shared via a broker, and verified against the provider's actual code before the provider is allowed to deploy — providing a gate that blocks breaking changes from shipping, which a schema assertion run inside a collection does not provide.

**Broker** — In consumer-driven contract testing, the shared store that holds contracts between consumers and providers and coordinates verification between them. Not part of what a Postman schema assertion does.

**Deploy gate** — A check wired into a provider's deployment pipeline that blocks a release if it would violate a consumer's contract. A schema assertion inside a Postman collection is not wired into anyone's deploy pipeline by default; running it there requires deliberately connecting a Postman/Newman run as a CI step, and even then it's checking whatever the collection happens to test, not a broker-mediated consumer contract.

**Post-deploy smoke check** — A test run after something has already shipped, meant to catch problems quickly rather than prevent them. The honest description of what a schema assertion in a scheduled or CI-triggered collection run provides.

---

## Going deeper

Everything in this lesson lives inside a single request-response pair: one call, one schema, one pass/fail. The next lesson pulls the lens back to how these checks actually get run at scale and outside the desktop app — because a schema assertion sitting in a collection you only run by hand is a schema assertion that only protects you when you remember to click Run.

**Lesson 9 — Headless: Formats, Runners, and CI** covers the mechanics of getting this exact kind of assertion running unattended: which collection formats the different runners can read, what changes about token refresh and secrets when nothing's watching, and how a schema check like the one you just wrote turns from a manual habit into an automated one that runs on every deploy, every schedule, without anyone remembering to press a button.

The schema you wrote in this lesson is the artifact that travels well into that world — it's portable, deterministic, and doesn't care whether a human or a pipeline triggered the run. The parts of this lesson worth carrying forward as fixed instincts: assert shape, not just status; make `required` and `additionalProperties` deliberate choices, not defaults; reach for Ajv directly the moment `$ref` shows up; and never let a passing schema check quietly promote itself, in anyone's head, into a contract it never was.
