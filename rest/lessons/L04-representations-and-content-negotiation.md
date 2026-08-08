# Representations and Content Negotiation
> **The bytes on the wire are not the resource**: A resource is an abstract thing; what clients receive is one possible representation of it, chosen through negotiation.

**Tier:** Novice  ·  **Lesson handle:** Write the canonical JSON representation for one resource and document its rules: naming convention, date format, how absent vs null is handled, and whether you wrap in an envelope. Then show the same resource negotiated to a second format (or explain why you only offer JSON).

## Intuition

Imagine a museum artifact — say, a Roman coin from 44 BC. The coin itself is the *resource*. But that coin can be *represented* in many ways: a high-resolution photograph, a pencil rubbing, a curator's written description, a 3D scan file, an entry in a database spreadsheet. None of those representations *is* the coin. Each is a different rendering of the same underlying thing, chosen because it suits a particular audience or purpose.

REST works the same way. When a client requests `/coins/44bc-julius-caesar`, the server does not hand the client a coin — it hands the client a *representation* of the coin resource. Usually that's a JSON document. But the same resource could also be represented as XML for a legacy integration partner, as CSV for a data analyst piping to a spreadsheet, or as an HTML page for a browser. The resource is stable; its representations can vary.

Content negotiation is the handshake that decides which representation to send. The client announces what it can handle, the server picks the best match from what it has, and the response tells the client exactly what it got. Most of the time this handshake is invisible because everyone defaults to JSON — but understanding the mechanism gives you the vocabulary to add new formats later without breaking existing clients, and it explains a cluster of HTTP headers you will encounter in every real API.

The second half of this lesson is about *designing* the JSON representation itself. A JSON body is not just a dump of your database columns — it is a public contract that clients will write code against. Field names, date formats, how you signal "this field doesn't exist" versus "this field exists but has no value," whether you wrap your body in an envelope — these choices calcify quickly. Getting them right early prevents a thousand small inconsistencies from spreading across your API surface.

## What's Actually Happening

### Resources vs. Representations

In REST, a **resource** is anything worth naming with a URI. A resource is conceptual — it exists whether or not it has been serialized. A **representation** is a sequence of bytes, plus metadata describing how to interpret those bytes. The metadata is carried in HTTP headers; the bytes are the response body.

When you `GET /orders/1042`, the server:
1. Identifies the resource (order 1042).
2. Determines the best representation to send, given what the client asked for.
3. Serializes the resource into that representation.
4. Sends the bytes with headers that describe the representation.

The key insight is that step 2 and step 3 are separate from the resource itself. The resource has a stable identity (its URI). Its representation is ephemeral, context-dependent, and can change without changing the resource.

```mermaid
flowchart TD
    A["Client sends GET /orders/1042"] --> B["Server identifies the resource<br/>(order 1042)"]
    B --> C["Server determines best representation<br/>given what the client asked for"]
    C --> D["Server serializes the resource<br/>into that representation"]
    D --> E["Server sends bytes with headers<br/>describing the representation"]
```
*The resource stays fixed at step 1; everything after it is negotiable.*

### The Content-Type Header

Every response that has a body carries a `Content-Type` header. It tells the client how to parse the bytes it just received.

```
Content-Type: application/json; charset=utf-8
```

The value is a **media type** (formerly called a MIME type). The structure is `type/subtype`, optionally followed by parameters. Common media types in REST APIs:

| Media type | Meaning |
|---|---|
| `application/json` | JSON, the default for most REST APIs |
| `application/xml` | XML |
| `text/csv` | Comma-separated values |
| `text/html` | HTML document |
| `application/pdf` | PDF binary |
| `application/problem+json` | RFC 7807 error body (covered in L07) |
| `application/vnd.api+json` | JSON:API format |

The `vnd.` prefix signals a **vendor media type** — a format registered by or for a specific organization or standard. If your API evolves its JSON shape in a breaking way, you can publish a new vendor type (e.g., `application/vnd.yourco.order.v2+json`) rather than changing the path.

### The Accept Header

When a client sends a request, it can advertise which representations it is willing to accept using the `Accept` header:

```
Accept: application/json, application/xml;q=0.8, */*;q=0.1
```

Breaking this down:
- `application/json` — most preferred, implicit quality factor of 1.0
- `application/xml;q=0.8` — acceptable, but less preferred (quality 0.8)
- `*/*;q=0.1` — will accept anything else as a last resort

The `q` parameter is a **quality factor** from 0 to 1 (default 1). The server reads the client's preference list and picks the best format it can produce. This process is **content negotiation**.

If the server cannot produce any format the client listed, it should return `406 Not Acceptable` with a body describing what it *can* produce. In practice, most APIs only offer JSON and most clients only ask for JSON — so the negotiation is implicit, defaulting to `application/json` on both sides. But if you ever add a second format, you have the machinery ready.

### The Content-Type Request Header

When the client sends a body (POST, PUT, PATCH), it must tell the server what format the body is in, using the request's own `Content-Type` header:

```
POST /orders
Content-Type: application/json

{ "item_id": "SKU-9900", "quantity": 2 }
```

If the server does not support the format the client sent, it returns `415 Unsupported Media Type`.

### The Accept-Language and Accept-Encoding Headers

Two cousins of `Accept` are worth knowing:
- `Accept-Language: en-US, fr;q=0.7` — preferred natural language for human-readable strings
- `Accept-Encoding: gzip, br` — acceptable compression schemes for the body

`Accept-Encoding` is the most practically important of these because gzip compression typically reduces JSON bodies by 70–80%, which matters at scale. Most HTTP clients and servers negotiate compression automatically, but it is still content negotiation.

### The Vary Header

When a server uses content negotiation, cached responses must be keyed not just on the URL but also on the headers used to negotiate. The `Vary` header tells caches which request headers were consulted:

```
Vary: Accept, Accept-Encoding
```

This prevents a cache from returning a JSON response to a client that asked for XML. L06 covers caching in depth; the key takeaway here is: if your server does content negotiation, set `Vary` correctly.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: GET /orders/1042, Accept: application/json
    Server->>Server: Pick best format from Accept list
    Server-->>Client: 200 OK, Content-Type: application/json, Vary: Accept, Accept-Encoding
    Note over Client,Server: Vary tells caches to key the response on the Accept header too
```
*The negotiation is invisible to most clients only because everyone defaults to JSON.*

---

## Designing the JSON Representation

Now we turn to the body itself. Even if you only ever serve JSON (which is fine for most APIs), you still have many design decisions to make. These decisions form an implicit contract. Make them consciously and document them; consistency within an API matters more than any particular choice.

### Field Naming Conventions

Pick one and apply it everywhere. The three main options:

**`camelCase`** — idiomatic JavaScript, maps directly to object properties in the browser. Most common in REST APIs consumed by web or mobile clients.
```json
{ "orderId": "1042", "createdAt": "2026-06-14T10:00:00Z" }
```

**`snake_case`** — idiomatic Python and Ruby. Common in APIs from companies with Python or Rails backends that expose columns directly.
```json
{ "order_id": "1042", "created_at": "2026-06-14T10:00:00Z" }
```

**`PascalCase`** — rare in REST, more common in SOAP/XML-heritage APIs and some .NET ecosystems.

The choice matters less than the consistency. A field named `order_id` in one endpoint and `orderId` in another is a genuine tax on every client developer who reads your docs. Pick one, write it into your API style guide (L10 returns to this), and lint for it.

### Dates and Times: ISO 8601 / RFC 3339

Always use ISO 8601 / RFC 3339 strings for dates and timestamps. Never use Unix epoch integers, and never use locale-specific formats like `06/14/2026`.

```json
{
  "created_at": "2026-06-14T10:30:00Z",
  "scheduled_for": "2026-06-15T09:00:00-05:00",
  "birth_date": "1990-04-22"
}
```

Rules:
- Timestamps include date, time, and a timezone offset or `Z` (UTC). A timestamp without timezone information is ambiguous and will cause bugs when servers cross DST boundaries.
- Date-only values (birthdays, invoice dates with no relevant time component) use `YYYY-MM-DD` without a time part.
- Duration values use ISO 8601 duration strings: `P30D` (30 days), `PT1H30M` (1 hour 30 minutes).

RFC 3339 is a strict profile of ISO 8601 commonly used in HTTP. They are compatible for all practical API purposes. The critical properties: strings are sortable lexicographically, parseable by every modern language's standard library without a third-party library, and unambiguous across timezones.

### Numbers: The Money and Big Integer Traps

JSON's number type is IEEE 754 double-precision floating point. That gives you 53 bits of integer precision, which covers integers up to 2^53 (about 9 quadrillion). This is fine for most IDs and counts, but it creates two notorious traps:

**Money:** Never represent monetary amounts as floating-point JSON numbers. `0.1 + 0.2` is not `0.3` in IEEE 754. Represent money as either:
- An integer in the smallest currency unit (cents for USD): `"amount_cents": 1999`
- A string if the receiving environment may not have a decimal type: `"amount": "19.99"`

Document your convention and pick one across the API.

**Large integers (IDs from 64-bit databases):** Twitter's original API sent tweet IDs as JSON numbers. JavaScript clients silently truncated IDs larger than 2^53, causing clients to request the wrong tweets. Twitter had to add a parallel `id_str` field. If your database issues 64-bit integer IDs, send them as strings in JSON. Alternatively, use UUIDs or other string identifiers from the start.

```json
{
  "id": "9223372036854775807",
  "amount_cents": 1999,
  "quantity": 3
}
```

### Nulls vs. Omitted Fields

Two different things can be true:
1. A field has been set to the explicit value "nothing" — the user cleared it out.
2. A field is not applicable or was never set — it doesn't belong in this context.

JSON gives you two tools: `null` (explicit nothing) and field omission (not present). Use them to mean different things:

| Signal | Meaning | Example |
|---|---|---|
| Field present with a value | Normal | `"cancelled_at": "2026-06-14T..."` |
| Field present, value is `null` | Explicitly cleared or known-to-be-absent | `"cancelled_at": null` means "was set, then unset" or "the order was not cancelled" |
| Field absent entirely | Not applicable to this resource instance, or not yet loaded | Omitting `"cancelled_at"` from an order that was never cancelled |

The problem with inconsistent treatment: if your clients write `if (order.cancelled_at)` they are relying on both `null` and absence being falsy. That works in JavaScript but produces silent bugs in strictly typed languages like TypeScript, Swift, or Go where a missing key versus an explicit null are structurally different.

Pick a policy and document it:
- **Nullable policy:** Include all fields always; use `null` for absent values. Simpler for clients to type because the shape is always the same.
- **Omission policy:** Omit fields that are not applicable. Smaller payloads but clients must handle optional fields.
- **Hybrid:** Include required fields always; omit optional fields when not applicable and use `null` when explicitly cleared.

Whatever you choose, document it in your API reference so client developers do not have to reverse-engineer it from examples.

```mermaid
flowchart TD
    Q1{"Is the field applicable<br/>to this resource instance?"}
    Q1 -- No --> A["Omit the field entirely"]
    Q1 -- Yes --> Q2{"Was it explicitly<br/>cleared or unset?"}
    Q2 -- Yes --> B["Include the field, value null"]
    Q2 -- No, it has a value --> C["Include the field with its value"]
```
*Same "falsy" surface in JavaScript, but structurally different in Go, Swift, or strict TypeScript.*

### Envelopes vs. Raw Bodies

Should you wrap your response in a container object?

**Raw body** — the resource directly:
```json
{
  "id": "1042",
  "status": "shipped",
  "created_at": "2026-06-14T10:00:00Z"
}
```

**Enveloped body** — wrapped in a container:
```json
{
  "data": {
    "id": "1042",
    "status": "shipped",
    "created_at": "2026-06-14T10:00:00Z"
  },
  "meta": {
    "request_id": "req_abc123",
    "took_ms": 14
  }
}
```

Arguments for envelopes:
- A consistent place to put metadata (request IDs, timing, deprecation warnings) without putting it in headers where clients may ignore it.
- Easier to add top-level keys later without changing the resource shape.
- Required by some standard formats like JSON:API.

Arguments against:
- Every client has to unwrap `data` before accessing the resource.
- HTTP headers (`X-Request-Id`, `Deprecation`) already have a standard place for metadata.
- Makes list responses slightly awkward (is it `data: [...]` or `orders: [...]`?).

Many successful APIs (GitHub, Stripe) use a light envelope or no envelope for single-resource responses and a consistent wrapper for lists (`{ "data": [...], "meta": { "total": 1204, "cursor": "..." } }`). JSON:API and HAL are more opinionated standards that define the full envelope shape. L09 covers HAL/hypermedia; for now, pick a policy and stick to it.

### Consistent List Shape

List endpoints deserve their own shape contract. A minimal, defensible list response:

```json
{
  "data": [
    { "id": "1042", "status": "shipped" },
    { "id": "1041", "status": "delivered" }
  ],
  "meta": {
    "total": 8312,
    "limit": 20,
    "offset": 0
  }
}
```

L05 goes deep on pagination strategies (offset vs. cursor). For this lesson, the key point is that the list shape should be the same across all collection endpoints. A client building a generic data layer should not have to know whether orders are in `orders`, `data`, `items`, or `results` depending on the endpoint.

---

## The Workflow (Copy This)

When designing the representation for a new resource, walk through these steps in order:

1. **Name the resource and its fields.** List every field the representation will carry. Resist copying your database schema — the representation is a public contract, not an ORM dump.

2. **Apply your naming convention.** Pick `camelCase` or `snake_case`. Apply it to every field name, including nested objects. Write it down.

3. **Mark each field's type and constraints.** For each field, write: type (`string`, `integer`, `boolean`, array, object), required or optional, nullable or omittable, possible values for enumerations.

4. **Classify all date/time fields.** Apply ISO 8601 / RFC 3339. Decide: timestamp (with timezone) or date-only? Document it next to the field.

5. **Audit numeric fields for money and large-integer hazards.** Any field representing money → use cents integer or decimal string. Any field that could exceed 2^53 → use a string.

6. **Define your null/omit policy.** Write one sentence that applies to all optional fields in the API. Put it at the top of your API docs.

7. **Decide: envelope or raw?** For single-resource responses. For list responses, always wrap. Document the shape.

8. **Write the canonical example.** A real, complete JSON body — not a schema, a full example. This is the artifact clients will copy from your docs.

9. **Decide what other formats you will support.** For most teams: JSON only is correct. Write down explicitly that JSON is the only supported format and that the server will return `406` for other `Accept` headers. If you want to add CSV for data export, document it as a separate endpoint or with a `?format=csv` query param (simpler than full conneg for this case).

10. **Document the Content-Type and Accept headers** your API requires and returns. Put this in the getting-started section of your docs, not buried in a reference page.

---

## Produce the Artifact

Below is a canonical JSON representation for an `Order` resource, with accompanying documentation. Fill in your own domain; this is the template.

### Canonical JSON Representation: Order

```json
{
  "id": "ord_9yR7qXLkMn2p",
  "status": "shipped",
  "customer_id": "cus_4aK8wZvB1Qp0",
  "line_items": [
    {
      "sku": "WIDGET-BLUE-L",
      "description": "Blue Widget, Large",
      "quantity": 2,
      "unit_price_cents": 2499
    }
  ],
  "subtotal_cents": 4998,
  "tax_cents": 400,
  "total_cents": 5398,
  "currency": "USD",
  "notes": null,
  "shipped_at": "2026-06-14T08:15:00Z",
  "estimated_delivery_at": "2026-06-16T18:00:00Z",
  "cancelled_at": null,
  "created_at": "2026-06-13T22:04:11Z",
  "updated_at": "2026-06-14T08:15:22Z"
}
```

### Field Rules (Document These)

**Naming convention:** `snake_case` for all field names, including nested objects.

**IDs:** All `id` fields are opaque strings prefixed with a resource code (`ord_`, `cus_`). Never parse the prefix or assume the trailing characters are numeric. IDs may be up to 64 characters.

**Monetary amounts:** All money fields use the `_cents` suffix and carry integer values in the smallest unit of the stated currency. The `currency` field is a 3-letter ISO 4217 code. Divide by 100 for USD/EUR/GBP display; check the ISO 4217 minor unit for other currencies before dividing.

**Timestamps:** All timestamps are ISO 8601 / RFC 3339 with UTC offset (`Z`). All timestamps are in UTC. Date-only fields use `YYYY-MM-DD` without a time component.

**Status enum:** `status` is one of: `pending`, `processing`, `shipped`, `delivered`, `cancelled`. The set of values may grow; clients must handle unknown values gracefully (treat as opaque strings, do not error).

**Null vs. omitted:**
- Fields that are always applicable but may have no value are present and `null` when empty. (`notes`, `cancelled_at`, `shipped_at` on a pending order.)
- Fields that belong only to certain resource subtypes are omitted entirely when not applicable.
- Clients should treat a missing field and a `null` field the same way unless documentation says otherwise.

**Envelope:** Single-resource responses are returned as a raw JSON object (no wrapping). List responses are wrapped:
```json
{
  "data": [ /* array of Order objects */ ],
  "meta": {
    "total": 1204,
    "limit": 20,
    "offset": 0
  }
}
```

### Content Negotiation Contract

| Header | Value |
|---|---|
| Request `Accept` | `application/json` (only supported format) |
| Response `Content-Type` | `application/json; charset=utf-8` |
| Unsupported `Accept` | `406 Not Acceptable` |
| Request `Content-Type` (write ops) | `application/json` |
| Unsupported request `Content-Type` | `415 Unsupported Media Type` |

**Why JSON-only:** Our clients are web and mobile applications. We have no current requirement for XML or CSV. If data-export use cases emerge, we will add a `GET /orders/export` endpoint returning `text/csv` rather than adding XML support to existing endpoints.

### Negotiation Headers in Practice

```http
GET /orders/ord_9yR7qXLkMn2p HTTP/1.1
Accept: application/json
Authorization: Bearer <token>
```

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Vary: Accept, Accept-Encoding
Cache-Control: private, max-age=0

{
  "id": "ord_9yR7qXLkMn2p",
  ...
}
```

---

## Pitfalls

### Pitfall 1: Floating-Point Money

**Mistake:** `"price": 19.99` — looks fine, breaks under arithmetic.

**Why it hurts:** `19.99 * 3` in IEEE 754 is `59.97000000000000284...`. At scale, rounding errors accumulate, tax calculations drift, and reconciliation fails.

**Fix:** `"price_cents": 1999` with a documented `currency`. Let the client format for display.

---

### Pitfall 2: Timestamps Without Timezone

**Mistake:** `"created_at": "2026-06-14T10:00:00"` — no `Z`, no offset.

**Why it hurts:** Is that UTC? Server local time? EST? When servers migrate data centers or cross a DST boundary, timestamps become uninterpretable. Clients in different timezones render wrong times.

**Fix:** Always append `Z` for UTC or a numeric offset like `+05:30`. Prefer UTC (`Z`) for storage and API transmission; let clients convert to display timezone.

---

### Pitfall 3: Inconsistent Field Naming

**Mistake:** `orderId`, `customer_id`, `ShippedAt` — three conventions in one object.

**Why it hurts:** Client developers must remember exceptions. Codegen tools produce inconsistent property names. It signals the API was not designed but assembled.

**Fix:** Pick one convention before writing the first endpoint. Use a linter (L10 covers this) to enforce it. If you inherit an inconsistent API, at minimum be consistent within each new resource you add.

---

### Pitfall 4: Treating Null and Omitted Identically (Then Changing Your Mind)

**Mistake:** Sometimes you return `"notes": null`, sometimes you omit `notes` entirely. Clients write code that handles one case and breaks on the other.

**Why it hurts:** In Go, a missing JSON key does not set a pointer to `nil` — the pointer keeps its zero value. In TypeScript with strict null checks, an optional field `notes?: string | null` requires different handling than `notes?: string`. Flip-flopping between `null` and absent forces clients to handle both cases for every field.

**Fix:** Write a one-sentence policy before your first endpoint. Apply it mechanically. Document it visibly.

---

### Pitfall 5: Forgetting the Vary Header

**Mistake:** Your server does content negotiation but does not set `Vary: Accept`.

**Why it hurts:** A CDN or shared cache stores the JSON response for `GET /orders/1042`. The next request comes in with `Accept: application/xml`. The cache serves the JSON. The client gets `Content-Type: application/json` when it expected XML, and the parse fails.

**Fix:** Any response whose content depends on a request header must list that header in `Vary`. For most REST APIs: `Vary: Accept, Accept-Encoding` covers both format negotiation and compression.

---

### Pitfall 6: Enveloping Inconsistently

**Mistake:** Some endpoints return `{ "order": { ... } }`, others return `{ "data": { ... } }`, others return the resource directly.

**Why it hurts:** Client code that processes API responses has to special-case every endpoint. Generic API clients and code generators cannot handle it.

**Fix:** Pick one wrapper key (or none) and use it everywhere. If you use an envelope for lists, use a consistent key (`data` is conventional). Write down the rule.

---

### Pitfall 7: Exposing Internal Database Column Names

**Mistake:** `"crt_ts"`, `"upd_by_usr_id"`, `"ord_stat_cd"` — the DBA's abbreviations become your public API.

**Why it hurts:** Your public contract is now coupled to your internal schema naming. If you rename the column, the API breaks. Client developers read docs that look like archeology.

**Fix:** Map to clean, readable field names at the serialization layer. `"created_at"`, `"updated_by_user_id"`, `"status"`. The representation is a deliberate interface, not a schema reflection.

---

### Pitfall 8: Not Documenting Enum Values

**Mistake:** The `status` field can be one of several values, but the docs just say `string`.

**Why it hurts:** Clients hardcode values from examples, miss valid states, and write `if (order.status === 'Shipped')` (wrong case) in production.

**Fix:** List every current valid value. Add the note: "This list may grow; handle unknown values gracefully." Clients that `switch` on status must have a default/fallback branch.

---

## Terms Used

**Resource** — The abstract, named thing a URI identifies. Conceptually stable; exists independent of any serialization.

**Representation** — A specific serialization of a resource's state, composed of bytes and a media type. What actually travels over the wire.

**Media type** (MIME type) — A `type/subtype` string identifying a data format. Examples: `application/json`, `text/csv`, `application/xml`. Registered with IANA; vendor types use the `vnd.` prefix.

**Content-Type** — An HTTP header (on both requests and responses) that declares the media type of the accompanying body.

**Accept** — An HTTP request header listing the media types the client is willing to receive, with optional quality factors indicating preference order.

**Content negotiation** — The process by which a client expresses format preferences and a server selects and returns the best available representation.

**Quality factor** (`q`) — A decimal 0–1 appended to an `Accept` value to express relative preference. Default is 1 (highest preference).

**406 Not Acceptable** — The status code returned when the server cannot produce any format the client listed in `Accept`.

**415 Unsupported Media Type** — The status code returned when the server cannot process the format the client sent in a request body.

**Vary** — A response header listing which request headers the server consulted when generating the response. Required for correct cache behavior when content negotiation is in use.

**ISO 8601 / RFC 3339** — Standards for formatting dates and timestamps as human-readable strings. `YYYY-MM-DDTHH:MM:SSZ` is the common form. RFC 3339 is a strict internet profile of ISO 8601.

**IEEE 754** — The floating-point number standard used by JSON, JavaScript, and most CPUs. Represents numbers in binary, which causes decimal values like `0.1` and `19.99` to be approximations.

**Envelope** — A wrapper object around the resource body that provides a consistent place for metadata. `{ "data": { ... }, "meta": { ... } }` is a common pattern.

**Vendor media type** — A media type with a `vnd.` prefix, used to identify organization-specific or standard-specific formats. Example: `application/vnd.api+json` for JSON:API.

**JSON:API** — A specification for building APIs in JSON that defines a complete envelope format, relationship linking, and error shape. A more opinionated alternative to designing your own conventions.

**Null vs. omitted** — The distinction between a JSON field present with value `null` (explicitly empty) versus a field absent from the object entirely (not applicable). These carry different semantics in many typed client languages.

**`snake_case` / `camelCase`** — Two common conventions for multi-word JSON field names. `snake_case` uses underscores (`created_at`); `camelCase` capitalizes each word after the first (`createdAt`).

---

## Going Deeper

**Sharpen the mechanic:**
- Read RFC 7231 sections 3.4 (content negotiation) and 5.3 (accept header fields). It is short and precise.
- Read RFC 3339 — the actual timestamp format. It fits on a page.
- Study the Stripe API reference. Stripe's representation design is one of the most imitated in the industry: `snake_case`, amount-in-cents, string IDs, consistent envelope patterns.
- Read the JSON:API spec (jsonapi.org) to see what a fully opinionated envelope standard looks like. You do not have to adopt it, but knowing it sharpens your own choices.

**For the money problem specifically:**
- Research how your server language handles decimal arithmetic. Python has `decimal.Decimal`; Java has `BigDecimal`; JavaScript does not have a built-in decimal type (a `Decimal` proposal is in progress as of this writing — verify current status). Know your tools before you wire money through them.

**Next rung:** L05 — Statelessness, Pagination, Filtering, and Sorting. You have now locked down the shape of a single resource response. The next challenge is what happens when there are thousands of them: how you design a stateless, scalable query contract for list endpoints, including the offset-vs-cursor choice that will either serve you or haunt you at scale.
