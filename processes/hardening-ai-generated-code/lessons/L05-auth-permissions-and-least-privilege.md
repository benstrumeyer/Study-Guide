# Auth, Permissions, and Least Privilege

> AI grabs broad access because it's the fastest path to a working demo — least privilege is the hardening that contains the blast radius.

**Tier:** Intermediate · **Lesson handle:** A least-privilege audit of one integration's credentials with a before/after table showing original scopes, required scopes, and the reduction rationale.

---

## Intuition

Picture a new intern on their first day. They need to update one row in a spreadsheet, so someone hands them a master keycard that opens every door in the building — server room, HR files, the CEO's office. It's not malicious. It's just the path of least resistance: one keycard solves every possible access problem they might run into. The intern gets their work done. Nobody thinks about what happens if they drop the keycard in a parking lot.

That is exactly what AI-generated glue code does with credentials. When an AI is asked to "connect the incentive payout tool to the CRM so participant records sync," it reaches for the fastest, most permissive solution. It generates a service account with admin-level access, or pastes in a token that was already lying around with full scope, or calls the CRM's "get everything" endpoint because that's the one the documentation example used. The integration works. The demo passes. Nobody thinks about what happens when that token leaks — or when a bug in the sync logic runs wild on the wrong data set.

Least privilege is the discipline of giving each integration exactly the doors it needs and nothing else. It is not about distrust of your vendors or your teammates. It is about **containing the blast radius** of the inevitable: the leaked credential, the misconfigured webhook, the sync job that goes rogue at 2 a.m. when nobody is watching. A token scoped to "read participant email addresses from one survey tool" can only damage one thing. A token scoped to "everything" can damage everything — including the verified, consented, legally sensitive human panel that is the core business asset.

---

## What's actually happening

### Authentication vs. authorization — AI conflates both

These two words sound interchangeable but protect completely different things.

**Authentication** answers: *who is calling?* It is the act of verifying identity — presenting a credential (API key, OAuth token, service account JWT) and having the receiving system confirm it is valid and not expired. When your incentive-payment webhook arrives signed with a shared secret, the receiver verifying that signature is authentication. It answers "is this really the payment tool talking to me, and not a random internet actor?"

**Authorization** answers: *what may this caller touch?* It is the access-control decision that follows authentication. A caller can be perfectly authenticated — their identity is confirmed — and still be unauthorized to read participant PII, write to the payments ledger, or trigger a bulk delete. These are separate checks. Passing authentication does not grant authorization.

AI-generated code almost always handles authentication (it knows it needs a token) and almost always skips or assumes authorization. The pattern looks like this: the AI correctly adds a header `Authorization: Bearer ${TOKEN}` to every outbound request, proving identity to the upstream API. Then, on the receiving side of a webhook, after verifying the signature, it proceeds to process the payload with no check whatsoever about *what* the payload is allowed to do. There is no role check. There is no tenant filter. There is no verification that the record being updated belongs to the integration that called it. The AI authenticated the caller and then handed them the keys to everything behind the door.

In Interpret's glue stack — a CRM hub wired to five satellites covering incentives, behavior/profile, survey tools, customer service, and video rescreening — this distinction is critical. A survey tool's service account should be authenticated to call the CRM, yes. But it should only be *authorized* to read and write the participant fields that survey sync legitimately needs. It has no business touching the payments ledger, the biometric video records, or the customer-service ticket queue. Those are separate authorization decisions, and AI code rarely makes them.

### Default AI over-scoping: three patterns

**Full-permission tokens.** The AI generates code that calls an API using whatever token is available in the environment. If the developer was using a personal admin token during development (because it's convenient), that token ends up in the generated `.env.example`, the README, and sometimes the code itself. The AI has no concept of "this is a dev shortcut, not a production credential." It just uses what works.

**No tenant filter.** In a multi-tenant SaaS setup — common in research platforms where one tool serves many clients — the AI often generates queries with no tenant scoping. "Fetch participant records" becomes `SELECT * FROM participants` with no `WHERE tenant_id = $current_tenant` clause. Every caller sees every tenant's data. The AI did not intend a security hole; it just wrote the simplest query that returns the right shape of data.

**All-access service accounts.** When the AI scaffolds a service account for a sync job, it typically grants it the broadest role available: `admin`, `owner`, or the platform's equivalent. This is because the AI has seen documentation examples that use admin-level credentials, and using a restricted role would require the AI to understand the exact permission set needed — which it does not always get right on the first try. So it escalates to avoid dealing with "permission denied" errors mid-generation.

### Blast radius: why scope is the difference between a fire and a building fire

When a token leaks — through a git commit, a logged error response, a misconfigured environment variable export — the damage is bounded entirely by what that token can do.

```mermaid
flowchart LR
    subgraph BAD["Over-privileged token leaks"]
        T1["Leaked token\n(full admin scope)"]
        T1 --> CRM["CRM hub\n(all records)"]
        T1 --> INS["Incentives/payments"]
        T1 --> BEH["Behavior/profile"]
        T1 --> SRV["Survey tools"]
        T1 --> CS["Customer service"]
        T1 --> VID["Video/biometric"]
        CRM --> PANEL["Whole panel breach\n(PII + PII + biometric)"]
    end

    subgraph GOOD["Least-privilege token leaks"]
        T2["Leaked token\n(survey-read only)"]
        T2 --> SRV2["Survey tool only\n(scoped read)"]
        SRV2 --> CONTAIN["Single-integration\ncontainment"]
    end
```

*An over-privileged leaked token reaches the entire integration estate; a least-privilege token can only damage the one surface it was scoped to.*

An over-privileged leaked token in Interpret's environment does not just expose one participant's survey responses. It potentially exposes every verified GEG member's PII, their payment history, their behavioral profile, and — in the worst case — the biometric video data from rescreening sessions. That is not a "we had a data incident" situation. That is a regulatory event, a COPPA exposure, and a fundamental breach of the trust contract with the humans whose verified identities are the entire value of the panel.

A token scoped to read-only access on one survey tool's participant email field, if leaked, exposes exactly those email addresses for whatever participants are in that survey. Bad, but bounded. Remediable without a full panel notification.

### The authorization check the AI forgot to write

Even when a token is correctly scoped at the API level, there is a second failure mode: the receiving application does not check that the authenticated caller is allowed to perform the specific operation being requested.

This looks like: a webhook handler that receives a payload, verifies the HMAC signature (authentication — confirmed), and then immediately runs the update without checking whether the record being updated belongs to the calling integration's tenant, or whether the field being written is within the integration's allowed write surface. The AI wrote the authentication check. It did not write the authorization check. The code compiles, the tests pass (because the tests use the same permissive setup the AI scaffolded), and the hole sits there until someone sends a crafted payload.

### PanelOps: least privilege as the design, not the afterthought

The PanelOps philosophy flips the default. Instead of "give the integration what it needs and restrict later," it starts from the minimum: what is the exact set of participant records, fields, and operations this integration must touch to do its job? That scope becomes the token's permission surface. Any operation outside that surface requires a deliberate, logged escalation — not just a broader token. And participant-facing or destructive actions require a human-approval gate before execution, meaning even a fully authorized integration cannot fire a bulk update without a human seeing what is about to happen and explicitly allowing it. The audit log captures who approved what and when, creating the accountability chain that makes post-incident forensics tractable.

---

## The workflow (copy this)

Use this sequence when hardening any AI-generated integration's auth and permission model.

**Step 1: Map what the integration actually does.**
Write down every API call the integration makes and every webhook it receives. For each call: what resource does it read or write? What fields? What tenant/scope? Do this from the code, not from memory or intent — the AI may have added calls you did not notice.

**Step 2: Find the credential in use.**
Locate every token, API key, service account, or OAuth client ID the integration uses. Note where each one is stored (env var, config file, secrets manager) and what scope/role it currently has. If the scope is listed as "admin," "owner," or an undifferentiated catch-all, flag it.

**Step 3: Derive the minimum scope.**
For each credential, ask: what is the smallest permission set that allows every call in Step 1 to succeed? For OAuth tokens, this means specific scopes. For API keys on SaaS platforms, this means the most restrictive role that covers the operations. For service accounts on a database, this means only the tables and columns the job touches, and only the operations (SELECT vs. INSERT vs. DELETE) it actually performs.

**Step 4: Check for authorization logic in the code itself.**
Grep the codebase for every place a payload is processed after authentication. Ask: does this code verify that the record being touched belongs to the caller's scope? Does it verify the operation is within the caller's allowed surface? If the code goes straight from "signature verified" to "write the record," the authorization check is missing. Add it.

**Step 5: Rotate and re-issue at minimum scope.**
Provision new credentials at the derived minimum scope. Update the integration to use the new credentials. Rotate out the over-scoped ones. Do not delete the old ones immediately — keep them for one cycle in case something breaks, then expire them.

**Step 6: Verify with a permissions test.**
Write a test (or run a manual check) that attempts an operation the integration should NOT be allowed to do — reading a field outside its scope, writing to a different tenant's record, calling a destructive endpoint. Confirm that the credential is rejected. If it is not rejected, the scope was not correctly constrained.

**Step 7: Document the before/after.**
Produce the artifact: a table showing original credential scope, required scope, the delta, and why. This is the audit trail that proves the hardening happened.

---

## Produce the artifact

Pick one integration in your stack — ideally the one that moves participant data between the most systems. Produce a least-privilege audit table:

| Credential | Original scope/role | Required scope/role | Reduction | Rationale |
|---|---|---|---|---|
| Survey tool service account | CRM admin | CRM read: participants.email, participants.panel_status | Removed write, payments, video, CS | Sync job only reads email + status; never writes to CRM |
| Incentive webhook receiver | No auth check | HMAC-verified + tenant_id filter on every write | Added auth + tenant scope | Webhook was processing any payload after signature; added tenant ownership check |
| Behavior profile API key | Full read/write on profile DB | Read: behavioral_segment, last_active; Write: none | Removed write entirely | Downstream consumer; never needs to update profile records |

For each row, also note: where is this credential stored today, and where should it be stored after hardening? If any credential was found in a git history or log output, note it and mark it for immediate rotation regardless of scope.

---

## Pitfalls

**"The platform's minimum role still has too much access."** Some SaaS tools have coarse-grained roles — "editor" vs. "viewer" with no middle ground. The correct response is to scope at the API level where possible (use field-level filtering in your own code, even if the token technically could read more), document the gap, and escalate to the vendor or platform team if the over-access is material.

**"Restricting the scope broke things."** Good. That means the integration was using permissions it was not supposed to use. Now you know what it was doing. Audit every call that broke, decide if it should be happening at all, and if yes, add that operation explicitly to the required scope. This is the audit surfacing hidden behavior.

**"The authorization check slows down the hot path."** The check is a WHERE clause or a role lookup, not a full policy evaluation engine. In practice, a `WHERE tenant_id = $1` clause on an indexed column adds microseconds. The alternative is a breach. Optimize later if profiling shows it matters; add the check now.

**"We rotated the token but the old one is still in git history."** Rotation alone is not enough. Treat a token that was ever committed to git as compromised regardless of rotation. Use `git log -S 'the_token_value'` to confirm it appeared in history, then assess whether the window of exposure was material. Report it through your incident process.

**"The AI's tests all pass, so auth must be fine."** The AI wrote the tests using the same over-scoped credentials it used to write the code. Tests passing against an admin token tell you the logic works; they do not tell you the permission surface is correct. The permissions test in Step 6 is separate and must be written by a human who knows what "should be rejected" means.

---

## Terms used

**Authentication** — The act of verifying the identity of a caller. Confirms *who* is making the request. A valid API key or verified HMAC signature is an authentication signal.

**Authorization** — The access-control decision that follows authentication. Confirms *what* the authenticated caller is permitted to do. A caller can be authenticated and still unauthorized for a specific operation.

**Blast radius** — The scope of damage caused by a security failure. A breach affecting only one integration's read surface has a small blast radius; a breach affecting all participant records across all satellites has a large one.

**Least privilege** — The security principle that a credential, service account, or integration should have the minimum permissions required to perform its specific job and nothing more.

**OAuth scope** — In OAuth 2.0 flows, the explicit list of permissions a token grants. Examples: `participants:read`, `payments:write`. Tokens should be requested with only the scopes the integration needs.

**HMAC** — Hash-based Message Authentication Code. A signature scheme used to verify that a webhook payload came from the expected sender and was not tampered with. Verifying HMAC is authentication; it does not perform authorization.

**Service account** — A non-human identity used by an automated process (a sync job, a webhook receiver) to authenticate to an API or database. Service accounts should have the same least-privilege treatment as human accounts, often more so.

**Tenant filter** — A query or code condition that restricts data access to records belonging to the current caller's organization or scope. Missing tenant filters are a common source of cross-tenant data leakage.

**Token rotation** — The practice of periodically (or immediately, after suspected exposure) replacing a credential with a new one and expiring the old one. Rotation limits the window during which a leaked credential is useful to an attacker.

**Over-scoped credential** — A credential whose granted permissions exceed what the integration actually needs. The most common output of AI-generated glue code.

---

## Going deeper

The mental model that makes least privilege stick is the **fire door**: the goal is not to prevent fire (that is a different problem) but to ensure that when fire happens, it cannot spread from one compartment to the next. Every over-scoped token is a propped-open fire door. Every scope reduction is closing it.

For Interpret specifically, the participant panel is the irreplaceable asset. The GEG's value is that these are verified, consented, real humans whose responses can be trusted. Anything that undermines that trust — a breach of their PII, an unauthorized operation on their payment records, exposure of their biometric data — is not just a technical incident. It is a breach of the research relationship that makes the data valuable in the first place. Least privilege is not defensive posture theater. It is the engineering expression of respecting what the data represents.

When you are reviewing AI-generated code for auth and permission issues, the two questions to hold in your head simultaneously are: *does this code prove identity correctly?* and *does this code verify that the proven identity is allowed to do this specific thing?* AI almost always does the first adequately and skips the second entirely. Your review closes that gap.

The PanelOps human-approval gate is the final line of defense for this lesson's concerns: even a correctly scoped, correctly authorized integration should not be able to fire a participant-facing or destructive action without a human seeing the proposed operation, seeing who is requesting it, and explicitly approving it before execution. The credential model limits what is possible; the approval gate limits what is allowed to happen without eyes on it. Together, they contain both the automated failures and the mistakes a human might make in provisioning credentials.

The audit table you produce in this lesson is not a one-time artifact. Make it a living document, versioned alongside the integration code. When an integration's scope changes, the table updates. When a credential rotates, the table records the rotation date. When a new AI-generated integration is added, the table is the first hardening deliverable — produced before the integration reaches a staging environment that touches real participant data.
