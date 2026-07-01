# Info-Leak-Safe Errors and Defeating Re-Identification

> A gated, least-privilege agent can still leak through its exits — error messages and over-precise aggregates that re-identify a participant.

**Tier:** Expert · **Lesson handle:** A server-side error-hygiene spec and a small-cell suppression policy, written as a one-page decision record your team can ratify.

---

## Intuition

You spent weeks locking the front door. Least-privilege tool scopes, human-approval gates, a proposal state machine, an immutable audit log — the full stack from L01 through L08. Then a researcher types a query into the agent interface, the query fails, and the error message reads:

> `No panelist found matching SSN suffix 4471 in cohort "minors-biometric-wave-3".`

The front door is locked. The error message is a window left open.

This is a side-channel leak. The researcher didn't need read access to the SSN field. The agent wasn't supposed to surface PII in model context (L04). But the error path — the branch that fires when nothing matches — echoed the lookup key back verbatim. In one API response, you've confirmed that you hold SSN data, that you can look it up by suffix, and that no panelist in a named minor cohort has that suffix. That last part is information. Depending on what the researcher already knows, it may be enough to confirm or rule out a specific person's identity.

Re-identification works the same way through aggregates. Imagine the agent is allowed to answer: "How many panelists in cohort X completed the biometric session?" If the answer is `1`, you have just named that person. Not by outputting their name — by outputting a number so small that only one human being could be behind it. The GEG panel is built on verified, consented real people. A count-of-one cohort is a dossier.

The uncomfortable truth is that these leaks are not bugs you find in a code review. They are emergent behaviors of a system that composes queries at runtime. No designer sat down and wrote `return "No panelist found matching SSN suffix " + key`. The agent composed that query dynamically, the database returned an empty result, and the generic error handler filled in the lookup key because that's what error handlers do when nobody told them not to. The agent's flexibility — its ability to construct queries the designer never anticipated — is also the mechanism by which it discovers error surfaces the designer never anticipated.

The lesson is that neither prompt instructions nor careful agent design are sufficient defenses here. The server must enforce error hygiene and aggregate suppression as hard policy, unconditionally, regardless of what the agent asks for.

---

## What's actually happening

### Errors as a confirmation oracle

In security, a "confirmation oracle" is any system that answers yes/no to questions it shouldn't be able to answer. Classic examples are timing attacks and username-enumeration endpoints ("No account found for that email" versus "Wrong password" — two different messages that tell an attacker which usernames exist).

Your agent's error path is a confirmation oracle if it echoes lookup keys. The fix is not complicated, but it must be enforced at the right layer.

**Leak-unsafe pattern:**
```
// Database returns 0 rows for: SELECT * FROM panelists WHERE ssn_suffix = '4471'
return { error: "No panelist found matching SSN suffix 4471" }
```

**Leak-safe pattern:**
```
// Same query, same empty result
return { error: "Lookup returned no results. Reference: err-20260620-a3f9" }
// Audit log (internal, never surfaced): { query_key: "ssn_suffix=4471", cohort: "minors-biometric-wave-3", result_count: 0, actor: "agent:geg-query-v2", timestamp: "..." }
```

The external error message is generic. It gives the caller enough information to know something went wrong and to report a reference code. The full detail — what was looked up, against what cohort, with what result — goes exclusively into the audit log. An analyst who legitimately needs to debug the failure can look it up there. An attacker who is probing for data cannot enumerate values by watching error messages.

This pattern applies to every lookup the agent can make: panelist IDs, session tokens, survey responses, payment references, anything. The rule is: the external error message must not confirm or deny the existence or value of any data field. Generic message out, full detail in the log.

### Re-identification through aggregates

Re-identification via aggregates is subtler and more dangerous because it feels like a legitimate analytics feature.

The attack surface opens whenever the agent (or any query it composes) can return a count, a mean, a list, or any aggregate over a filtered cohort. The smaller the cohort, the more identifying the aggregate. A count of one is exact identification. A mean over two people narrows the field dramatically. A list of three session completion dates, combined with external knowledge about who attended a specific session, can name all three people.

The standard engineering defense is **small-cell suppression**: any query result whose underlying cohort contains fewer than some minimum number of distinct individuals is suppressed entirely. The exact threshold is a policy decision that belongs to your privacy officer, your legal team, and the context of your data. For research panels handling biometric or minor data, a minimum cell size of five or ten is common. For health data, some regimes require twenty or more.

Small-cell suppression must also be applied **recursively**: if you suppress a count-of-one result but return the complementary count (total minus suppressed), and the total is known, the attacker can reconstruct the suppressed value by subtraction. This is called a differencing attack. The defense is to also suppress (or add noise to) any aggregate that would allow reconstruction of a suppressed cell.

### Why the server, not the prompt

It is tempting to handle this in the agent prompt: "Never echo lookup keys in error messages. Never return results for cohorts smaller than five." Two reasons this is insufficient:

1. **Prompts are not enforcement boundaries.** A sufficiently complex conversation, a sufficiently creative query composition, or a model update can cause the agent to deviate from prompt instructions. Instructions describe behavior; they do not prevent alternative behavior.

2. **The agent composes queries the designer never anticipated.** The whole value proposition of an agent is that it can construct novel query combinations at runtime. Any suppression rule that depends on the designer having enumerated every possible query is broken by design. The server — which sees every query, always, unconditionally — is the only layer that can apply policy universally.

The correct architecture is: the agent calls a tool, the tool calls the server-side API, the API enforces error hygiene and suppression before returning any response, and the agent never sees the raw database result. From the agent's perspective, the API is the data layer. From the data layer's perspective, the agent is an untrusted caller, same as any other, subject to the same output controls.

This is the same principle as SQL injection defense: you don't fix SQL injection by telling developers to write safe queries. You fix it by parameterizing queries at the driver level, unconditionally, so a developer who forgets cannot create a vulnerability.

### GEG stakes: why this is not abstract

For a generic B2B SaaS tool, re-identification through aggregates is a privacy concern. For the GEG, it is a COPPA and consent exposure with direct legal and reputational consequences.

The panel includes verified minors. Some panel members have provided biometric data — video, facial recognition inputs, behavioral signals. The consent scope for that data is specific: it was collected for defined research purposes under specific consent terms. Re-identifying a minor panelist through aggregate queries — even without returning their name — violates the spirit of that consent and potentially the letter of COPPA, depending on what the re-identified information reveals.

The researcher who runs the query may have no malicious intent. They may be legitimately trying to understand wave completion rates. But if the agent returns a count of one, and the researcher knows from context who the one person in that cohort is, the system has disclosed protected information regardless of intent. The researcher now knows that specific minor completed a biometric session on a specific date, which is a fact about a real child that the data system was not authorized to reveal.

This is why small-cell suppression is not a nice-to-have. It is the mechanism that makes aggregate access safe for populations that include legally protected individuals.

---

## The workflow (copy this)

### Error hygiene implementation checklist

**At the API layer (not the agent layer):**

1. **Centralize error serialization.** Every API response goes through a single error-formatting function before it is returned to any caller. There is no path by which a raw database error, a query key, or a lookup parameter reaches the response body.

2. **Define two error payloads:** external and internal.
   - External: `{ "error": "<generic human-readable message>", "reference": "<opaque ID>" }`
   - Internal (audit log only): full context — actor, tool called, parameters, query executed, result count, timestamp.

3. **Map error classes to generic messages.** "Not found" is "Lookup returned no results." "Permission denied" is "This operation is not permitted for your role." "Validation error" is "The request could not be processed." None of these messages reference the input values that triggered them.

4. **Reference codes are your bridge.** The opaque reference ID in the external error maps to the audit log entry. An authorized person can look it up. An unauthorized person gets nothing useful from it.

### Small-cell suppression implementation checklist

**At the query/API layer:**

1. **Set a minimum cell size.** This is a policy number, not a technical number. Get it from legal/privacy, write it into a decision record, version-control that record. Call it `MIN_CELL_SIZE`.

2. **Apply suppression to every aggregate return.** Before any count, sum, mean, or list is returned: if the underlying distinct-individual count is less than `MIN_CELL_SIZE`, return a suppression signal instead of the value. Example: `{ "result": null, "suppressed": true, "reason": "cohort below minimum size" }`.

3. **Apply complementary suppression.** If a suppressed cell is part of a larger reported total, also suppress or round the total. Document which totals are derived and ensure the derivation cannot reconstruct the suppressed cell.

4. **Log suppression events.** Every suppression is an audit log entry: what was queried, what cohort, what the unsuppressed value would have been (stored in the log, never in the response), who asked, when. This gives privacy officers visibility into how often suppression is triggered and whether query patterns suggest probing.

5. **Return a consistent suppression response for all suppressed queries.** Do not return `null` for some and an error for others — a timing difference or response-shape difference between "suppressed" and "not found" can itself be a side channel.

### Decision record template

```
# Error Hygiene and Aggregate Suppression Policy
Date: [date]
Status: Ratified
Owners: [privacy officer], [engineering lead]

## Scope
All API endpoints callable by agent tools in the GEG integration estate.

## Error hygiene rule
External error responses MUST NOT include: lookup keys, query parameters,
field values, panelist identifiers, cohort names, or internal system paths.
External errors MUST include: a generic message and an opaque reference ID.
Internal audit log entries MUST include: all parameters, actor, timestamp, result.

## Aggregate suppression rule
MIN_CELL_SIZE: [N] distinct individuals
Any aggregate (count, mean, sum, list) over a cohort with fewer than MIN_CELL_SIZE
distinct individuals MUST be suppressed. The API returns { "suppressed": true }.
Complementary values that would allow reconstruction MUST also be suppressed.
All suppression events MUST be logged with the unsuppressed value stored internally.

## Rationale
Re-identification of a GEG panelist — including minors and biometric subjects —
through error confirmation or aggregate inference constitutes a consent violation
and a potential COPPA exposure regardless of the querying party's intent.

## Tradeoff acknowledged
Some legitimate analyst queries will be unanswerable under this policy.
This is the correct price of operating a panel that includes protected populations.
```

---

## Produce the artifact

Write a one-page decision record using the template above, filled in for a hypothetical GEG query endpoint. Your record must specify:

1. A concrete `MIN_CELL_SIZE` value with a one-sentence justification for why you chose it.
2. Two example error scenarios — one where a lookup key would have leaked, one where a count-of-one would have re-identified — and the suppressed output your policy produces for each.
3. A brief "tradeoff acknowledged" section that names at least one real analyst question that becomes unanswerable under the policy, and states explicitly that this is acceptable.

The record should be short enough to fit on one page and concrete enough that a non-technical operations leader can read it, understand what it protects, and sign off on it.

---

## Pitfalls

**Echoing the input in the error message "to be helpful."** Error messages that say "No results for your query about cohort X" are almost always written by developers trying to be useful to the caller. Build a code review checklist item: any string interpolation into an error message is a flag for review.

**Fixing error hygiene in the agent prompt instead of the API.** The agent might comply today and not comply after the next model update, after a long conversation that drifts context, or after someone adds a new tool that has its own error handler. The API layer is the only durable fix.

**Choosing `MIN_CELL_SIZE` without legal input.** Engineers tend to pick a number that feels conservative. The right number depends on the regulatory context, the sensitivity of the data, and the realistic background knowledge an attacker might have. Get a number from someone who has read the applicable regulations for your specific data types.

**Forgetting complementary suppression.** Suppressing a count-of-one but returning the total minus one is a common implementation mistake. Test your suppression logic with differencing queries before you ship it.

**Treating suppression as an error.** If a suppressed response looks different from a not-found response (different status code, different response time, different shape), it leaks information. Suppressed results should look like valid responses that happen to have no data, not like errors.

**Assuming the agent will "know" not to probe.** A well-intentioned agent running a loop over a set of cohorts will trigger suppression repeatedly and may attempt to reconstruct suppressed values by combining unsuppressed results. Rate-limit aggregate queries per actor per time window, and log high-frequency suppression patterns as anomaly signals.

---

## Terms used

**Side channel** — Information leaked through a system's behavior (timing, error messages, response shape) rather than through its intended output. Error messages that echo lookup keys are a side-channel leak.

**Confirmation oracle** — A system that answers yes/no questions it was not designed to answer, by behaving differently for matching vs. non-matching inputs. An error message that says "no match for X" is a confirmation oracle for the existence of X.

**Small-cell suppression** — A privacy technique that withholds any aggregate result whose underlying population is smaller than a defined minimum, to prevent inferring the values or identities of individuals in that population.

**Complementary suppression** — Suppressing derived values (totals, differences, ratios) that would allow a suppressed cell to be reconstructed from other reported values.

**Differencing attack** — Reconstructing a suppressed value by subtracting two reported aggregates. E.g., if total = 10 and "total minus suppressed cohort" = 9, the suppressed cohort has count 1.

**Re-identification** — Linking an anonymized or aggregate data point back to a specific individual, whether through direct inference or by combining it with external knowledge.

**MIN_CELL_SIZE** — The minimum number of distinct individuals required in a cohort before an aggregate over that cohort can be returned. A policy constant, not a technical constant.

**Generic error** — An external-facing error message that describes the failure category without revealing any data about the input that triggered it.

**Audit reference** — An opaque identifier included in an external error response that maps to the full internal error record in the audit log, enabling authorized debugging without exposing details externally.

**COPPA exposure** — Legal risk under the Children's Online Privacy Protection Act when data about verified minors is disclosed or made inferable beyond the scope of their consent.

---

## Going deeper

The conceptual home of this lesson is the intersection of two fields: **privacy-preserving data publishing** and **secure system design**.

On the privacy side, the academic literature on re-identification is sobering. Latanya Sweeney's 2000 paper demonstrating that 87% of Americans could be uniquely identified by ZIP code, date of birth, and gender alone is the canonical starting point. For panel research specifically, the concern is compounded by the fact that panel members are verified and their attributes are known — the background knowledge an attacker needs to re-identify from an aggregate is lower than for a random population.

Differential privacy is the rigorous mathematical answer to aggregate re-identification. Instead of suppressing small cells, differential privacy adds calibrated noise to every aggregate result such that no single individual's inclusion or exclusion in a dataset can change the output by more than a bounded amount. Apple and Google use it for telemetry. It is overkill for most research-panel contexts, but understanding it clarifies why small-cell suppression is an approximation — a practical, auditable approximation — rather than a proof.

On the secure-system-design side, the principle at work here is **defense in depth applied to output controls**. The same reasoning that says "don't rely on the agent's prompt to enforce least-privilege" says "don't rely on the agent's prompt to enforce error hygiene." Every layer that can enforce a control should enforce it, but the layer closest to the data — the API that owns the data — is the one that cannot be bypassed. Treat the API's output controls the same way you treat its access controls: mandatory, server-enforced, tested independently of the caller.

For the GEG specifically, the practical next step after ratifying a suppression policy is to **test it adversarially**: give a test agent access to the query tools and instruct it to determine the size of a specific small cohort by any means available. If it can reconstruct a suppressed value through differencing, iteration, or timing, you have found a suppression gap before a real actor does.

The honest tradeoff deserves a final word. Suppression will make some legitimate analyst questions unanswerable. A researcher studying a rare demographic characteristic in a panel may find that every cohort they construct is below `MIN_CELL_SIZE`. The right response is not to lower the threshold — it is to acknowledge that some research questions cannot be answered safely with the current panel composition, and to design data collection and analysis workflows that aggregate at a higher level from the start. That is a product and methodology decision. The system's job is to enforce the boundary honestly, not to make every question answerable.
