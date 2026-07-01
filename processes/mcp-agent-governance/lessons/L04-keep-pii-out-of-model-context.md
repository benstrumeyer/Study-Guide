# Keep PII Out of Model Context — IDs, Aggregates, Server-Side Assembly

> The model reasons over identifiers and counts; when an action needs PII, the MCP server assembles the contact payload from the ID where the model can never see it.

**Tier:** Novice · **Lesson handle:** Write the contract for one action tool proving no PII crosses the model boundary

---

## Intuition

Imagine you run a call center and you hire a temp contractor to sort incoming work orders. You hand the contractor a stack of numbered tickets — "route ticket 4471 to the payments queue" — but you never hand them the manila folder with the customer's home address, bank routing number, or the child's date of birth. The contractor does not need that information to make a routing decision. If something goes wrong — the contractor leaves, their notebook is photocopied, their email is breached — the exposure is a list of ticket numbers, not a directory of people's lives.

Now replace "temp contractor" with "the language model" and "ticket number" with "panelist_id." The principle is identical. The model is a reasoning engine: it is extraordinarily good at deciding *what to do* and in *what order*. It is extraordinarily bad at being a safe place to store or transit sensitive data. Every piece of text that enters the model's context window is, from a data-governance perspective, an uncontrolled copy: it could appear in a log, in an error trace, in a debug replay, in a fine-tuning dataset, or in a response to a slightly different prompt. For a panel like the GEG — paid, consented, verified adults, with a real COPPA exposure surface for minor panelists and biometric video data for some screener protocols — "uncontrolled copy" is unacceptable language for the same sentence as "home address" or "payment account."

The fix is not heroic. It is a design constraint you bake in before you write the first tool: **the model sees IDs and aggregates; the server sees rows.** The model proposes actions against identifiers; the server assembles the sensitive payload from those identifiers and executes the action without the payload ever making the round-trip back through context.

---

## What's actually happening

### The context window is a liability surface

A language model's context window is the entire universe of text the model can "see" at inference time. This includes the system prompt, all prior messages in the conversation, every tool result returned so far, and the new user turn. Anything in that window is, effectively, in RAM that you do not control. The model can:

- Echo it verbatim in a response (it does this constantly)
- Include it in an error message when a downstream call fails
- Carry it forward into future turns where a different user might be reading
- Surface it in a debug trace if your framework logs the full context on exception

In a standard "dump the database row into context" design, you call a tool like `get_panelist(id: 4471)` and it returns `{ name: "Maria Reyes", email: "maria@...", bank_routing: "021000089", dob: "2008-04-12", ... }`. That entire object now sits in the context window. Even if the model never *does* anything wrong with it, the data has already escaped your database's access controls the moment it entered context.

For a 2006 consumer-insights firm whose product *is* the trustworthiness of its panel, this is not a theoretical risk. A breach of the GEG roster — names, emails, payment data, or worse, a minor's profile — is an existential event. You can rebuild a broken webhook. You cannot un-leak a child's date of birth.

### Read tools return IDs and aggregates, not rows

The corrective design principle: every **read tool** the model can call returns the minimum signal the model needs to reason, and no more. For most decisions, that minimum signal is:

- A **stable opaque identifier** (panelist_id, cohort_id, payment_request_id) so the model can reference the entity in subsequent tool calls
- **Status enums** (eligibility: `ACTIVE | SUSPENDED | PENDING_CONSENT`, payment_status: `QUEUED | SENT | FAILED`) so the model can make routing decisions
- **Aggregate counts** (cohort_size: 312, completed_screeners: 287) so the model can reason about scale
- **Timestamps** (last_activity, consent_refreshed_at) so the model can reason about recency

Notice what is absent: names, emails, phone numbers, addresses, payment credentials, device fingerprints, biometric flags, dates of birth. The model simply does not need them to answer "should I queue a payment for this panelist" or "is this cohort ready for the next screener wave." It needs a status and an ID. It gets exactly those.

### Server-side assembly: the action never round-trips PII

When the model decides to act — "send payment to panelist 4471" — it calls an **action tool** with nothing but the identifier and the action parameters:

```json
{
  "tool": "send_panelist_payment",
  "panelist_id": "4471",
  "amount_cents": 2500,
  "currency": "USD",
  "memo": "Q2 screener incentive"
}
```

The MCP server receives this call. Inside the server — behind the API boundary, never visible to the model — it:

1. Looks up panelist 4471's payment method from the secure store (Supabase row, vault secret, payment processor record)
2. Validates eligibility one more time (re-reads live data, does not trust what the model summarized)
3. Assembles the payment payload with the actual bank or email address
4. Calls the payment processor
5. Records the outcome in the audit log (action, actor, panelist_id, result — but *not* the payment credentials)
6. Returns to the model only a result envelope: `{ status: "QUEUED", payment_request_id: "pmt_8821", eta_minutes: 15 }`

At no point does the panelist's bank routing number, email address, or legal name travel from the server back into the model's context. The model learns that the payment was queued and gets a reference ID. That is all it needs.

### Why this is harder than it sounds

The naive approach — and the one you'll see in a lot of AI-generated glue code — is to write a tool that returns a full database row because it's simple and "the model can figure out what to use." That approach works until something leaks, and then you're explaining to a COPPA attorney why a minor's profile was in a model's context window. The ID-centric, server-side-assembly approach requires more upfront engineering:

- Your tools must be designed with explicit intent (what does the model need to reason, not what does the model need to execute)
- Your MCP server must have privileged database access the model's context layer does not have
- Your action tools must do more work server-side (lookup, validate, assemble, call)
- You must resist the temptation to "just return the email so the model can confirm it"

That last one is where teams slip. "Just put the last four digits of the account in the result so the model can show the user a confirmation." Now the model has PII in context. Once you crack the seal, you will keep cracking it. The discipline is binary: PII stays server-side, period.

---

## The workflow (copy this)

```
1. Design every read tool with the question:
   "What is the minimum the model needs to REASON about this entity?"
   → IDs, statuses, counts, timestamps. Never names, emails, addresses, credentials.

2. Design every action tool with the question:
   "What does the model need to SPECIFY the action?"
   → The entity ID + the action parameters (amount, memo, etc.). Nothing else.

3. All PII lookup happens INSIDE the MCP server handler, after the tool is called.
   → The handler is privileged code. The model's context is not.

4. The tool result that returns to model context contains:
   → Outcome status (success/failure enum), reference IDs, non-PII summaries.
   → NEVER the PII that was used to execute the action.

5. Log the action server-side with the panelist_id and outcome.
   → The log is for audit, not for the model to read back.
```

### The PII boundary in practice

```mermaid
flowchart LR
    subgraph MODEL_CONTEXT ["Model Context (what the model sees)"]
        direction TB
        MC1["panelist_id: 4471"]
        MC2["status: ACTIVE"]
        MC3["cohort_size: 312"]
        MC4["Tool call:\nsend_panelist_payment\npanelist_id=4471\namount=2500"]
        MC5["Result:\nstatus=QUEUED\npmt_id=pmt_8821"]
    end

    BARRIER["🚫 PII NEVER CROSSES\n──────────────────\nThis line is a\nhard architectural\nboundary"]

    subgraph SERVER_SIDE ["MCP Server Internals (privileged)"]
        direction TB
        SS1["DB lookup:\npanelist 4471\n→ routing + email"]
        SS2["Validate eligibility\n(live re-read)"]
        SS3["Assemble payload\nwith real PII"]
        SS4["Call payment\nprocessor"]
        SS5["Write audit log\n(ID + outcome,\nnot credentials)"]
    end

    subgraph DOWNSTREAM ["Downstream Systems"]
        DS1["Payment Processor\n(sees real PII\nover TLS)"]
        DS2["Audit Log\n(IDs + outcomes\nonly)"]
    end

    MC4 -->|"ID + amount only\n(no PII)"| BARRIER
    BARRIER --> SS1
    SS1 --> SS2 --> SS3 --> SS4
    SS4 --> DS1
    SS5 --> DS2
    SS4 -->|"QUEUED / pmt_8821\n(no PII)"| MC5

    style BARRIER fill:#ff4444,color:#fff,font-weight:bold
    style MODEL_CONTEXT fill:#e8f4fd,stroke:#2196F3
    style SERVER_SIDE fill:#fff3e0,stroke:#FF9800
    style DOWNSTREAM fill:#e8f5e9,stroke:#4CAF50
```

*The red barrier is the architectural commitment: the model's context window ends at the left; PII lives and moves only on the right. The only thing that crosses left-to-right is an opaque ID and action parameters; the only thing that crosses right-to-left is a status enum and a reference ID.*

---

## Produce the artifact

Write the **tool contract** for `send_panelist_payment` — a single markdown block that specifies what crosses the model boundary in each direction and explicitly calls out what does not. This is the document you hand to the next engineer who extends the system.

```markdown
## Tool: send_panelist_payment

### Purpose
Queue an incentive payment for a GEG panelist following a completed screener or study session.

### What the model sends (input — crosses into MCP server)
| Field         | Type    | Description                              | PII? |
|---------------|---------|------------------------------------------|------|
| panelist_id   | string  | Opaque stable identifier for panelist    | No   |
| amount_cents  | integer | Payment amount in US cents               | No   |
| currency      | string  | ISO 4217 currency code (e.g. "USD")      | No   |
| memo          | string  | Non-identifying reason code or label     | No   |

### What the MCP server does internally (never crosses into model context)
- Looks up panelist's payment method (bank routing, PayPal handle, or email) from secure store
- Re-validates panelist eligibility from live database (not from model-summarized state)
- Assembles payment processor payload with real PII
- Calls payment processor over TLS
- Writes audit record: { actor, panelist_id, amount_cents, result, timestamp } — no credentials

### What the model receives (output — crosses back into model context)
| Field              | Type   | Description                              | PII? |
|--------------------|--------|------------------------------------------|------|
| status             | enum   | QUEUED \| FAILED \| ALREADY_SENT         | No   |
| payment_request_id | string | Opaque reference for audit lookup        | No   |
| eta_minutes        | int    | Estimated processing time                | No   |
| error_code         | enum   | On failure: INELIGIBLE \| LIMIT_EXCEEDED \| PROVIDER_ERROR | No |

### PII guarantee
No name, email, address, bank routing number, account token, date of birth,
or biometric flag is present in the input, output, or any intermediate
value that enters the model's context window. All PII lookup and assembly
happens inside the MCP server handler behind the tool boundary.
```

Hand this contract to a code reviewer or a new engineer and ask them to confirm that nothing in either the input or output columns is PII. If they can't confirm it, the tool is not compliant.

---

## Pitfalls

**"Just return the email so the model can confirm it with the user."**
This is the most common slip. The intent is innocent — you want the operator to see "sending to maria@..." before it fires. The right fix is to return a masked hint (`m***@***.com`, assembled server-side) or nothing at all, with confirmation happening through a separate UI that reads from a privileged data layer, not from the model's context.

**Forgetting error messages carry context.**
When the payment processor rejects a call, the error response often includes the account or email that was rejected. If your server blindly passes that error up to the model, PII just crossed the boundary through the error path. Catch processor errors server-side, map them to an error_code enum (`PROVIDER_REJECTED`), and discard the raw error body before returning to context.

**IDs that are themselves PII.**
A panelist_id should be an opaque UUID or an internal integer with no intrinsic meaning. Do not use an email address, phone number, social security fragment, or anything externally identifying as the "ID" you pass to the model. If your CRM uses email as the primary key, add a surrogate key and use that.

**Aggregates that re-identify.**
A cohort of three people where two withdrew consent is a cohort of one. Aggregate counts small enough to single out an individual are themselves a PII leak. Apply k-anonymity thresholds (k ≥ 5 or k ≥ 10 depending on sensitivity) before returning counts to model context. For biometric-linked cohorts, the threshold should be higher.

**Logging the full tool result.**
Many AI frameworks log tool inputs and outputs for debugging. If your logger captures the full context at each tool call, and a tool result somehow contains PII (because someone slipped), you now have PII in your debug logs — often the least-controlled data store in the estate. Lock down logging configuration as part of tool design, not as an afterthought.

**Trusting the model's summary of a read.**
The action tool should re-read eligibility from the database, not trust the status the model observed when it last called `get_panelist_status`. The model's view of the world is a snapshot that may be seconds or minutes stale. Re-read at action time; this is the same principle that shows up more formally in Rung 6's confirm-time revalidation.

---

## Terms used

**Context window** — The entire text the model can observe at a given inference step: system prompt, conversation history, tool results, and new input. Anything here is potentially loggable, echoed, or leaked.

**Opaque identifier (opaque ID)** — A reference value (UUID, surrogate integer) that points to an entity but contains no intrinsic information about that entity. Contrast with an email address used as a primary key, which *is* PII.

**Server-side assembly** — The pattern where an MCP tool handler looks up sensitive data from a privileged store, builds the full payload needed to call a downstream API, and executes the call — all inside the server process, without returning the sensitive data to the caller (the model).

**Aggregate** — A derived statistic computed over a set of records (count, percentage, average). Aggregates reduce detail but can re-identify individuals when the set is small enough.

**k-anonymity** — A threshold-based privacy property: a set has k-anonymity if every individual in it is indistinguishable from at least k-1 others on the quasi-identifying attributes. Used to decide whether an aggregate is safe to surface.

**PII (Personally Identifiable Information)** — Any data that can identify, or be combined with other data to identify, a specific individual. In the GEG context: name, email, phone, address, payment credentials, date of birth, biometric video, device fingerprint.

**Re-identification** — The process of combining apparently anonymized data (IDs, aggregates) with external information to recover the identity of a specific individual. A primary risk to guard against even in non-PII fields.

**Action tool** — An MCP tool that produces a side effect: creates, updates, sends, or deletes something in the world. Contrast with a read tool that only retrieves information.

**Boundary** — In this context, the interface between the model's context window and the MCP server's privileged execution environment. The design goal is that PII never crosses this boundary into the model's context.

---

## Going deeper

The principle here is a specific application of the **principle of least privilege** (Rung 3) to data rather than to tools: just as the agent should not hold credentials it doesn't need, the model context should not hold data it doesn't need to reason. The two principles reinforce each other.

The server-side assembly pattern is also related to **tokenization and vaulting** in payment security: payment card industry (PCI) systems have long required that actual card numbers be replaced by tokens that are meaningless outside the vault. The vault performs the lookup and the charge; the token is what flows through the rest of the system. You are building the same architecture, where the "vault" is your MCP server's privileged database access and the "token" is the panelist_id.

If you want to give operators a human-readable confirmation before an action fires — a legitimate UX goal — the right approach is for the *human-approval gate* (Rung 5) to display a confirmation screen rendered from the server, not from model-echoed data. The approval UI reads from the privileged layer and shows the operator "Sending $25 to Maria R. (account ending 4471)" without that string ever passing through the model's context. The model sees only the approval signal: `approved: true`.

Finally, consider what happens at incident response time. If you've kept PII out of model context, your logs contain IDs, statuses, timestamps, and action outcomes — none of which are regulated in the same way as PII. Your incident scope is narrow: "did the action execute correctly" rather than "did we expose personal data." In a firm whose product depends on participant trust, the ability to answer "no PII was in the model context at any point" is worth more than any engineering convenience that a full-row return would have bought.

The GEG is not a database. It is a relationship with thousands of real people who were promised their data would be handled responsibly. The boundary you draw in your tool contracts is where that promise is kept or broken.
