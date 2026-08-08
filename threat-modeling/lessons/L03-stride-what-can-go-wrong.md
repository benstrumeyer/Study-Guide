# STRIDE — A Vocabulary for What Can Go Wrong

> **Blank-page paralysis is the real enemy**: STRIDE gives you six concrete lenses you rotate over every element in your diagram, turning "what can go wrong?" from an open-ended question into a structured prompt set.

**Tier:** Novice  ·  **Lesson handle:** For one trust boundary, a STRIDE pass over the elements it touches — one concrete attacker-action threat per applicable category, with explicit notes on any category judged not applicable and why — at least four categories populated.

---

## Intuition

Imagine you are a safecracker hired to break into a vault — legally, for a security audit. You walk up to the vault and stare at it. Your brain, flooded with possibilities, goes blank. Where do you even start? The combination lock? The hinges? The floor underneath? The guard who hands you the key?

Now imagine someone hands you a laminated card with six questions:

1. Can I pretend to be someone I'm not to get in?
2. Can I change what's inside without anyone knowing?
3. Can I deny I was ever here?
4. Can I see what's inside without permission?
5. Can I lock everyone else out?
6. Can I get deeper access than I was supposed to have?

Suddenly you have a starting point. You work through the card methodically. Some questions turn out irrelevant for this particular vault. Others open up three possible attack approaches each. You stop staring at the blank wall and start generating real findings.

That is exactly what STRIDE does for software systems. It is not a magic algorithm that finds every vulnerability. It is a prompt deck — a deliberate forcing function that breaks blank-page paralysis by giving you six concrete lenses to rotate over each element in your data-flow diagram, one at a time.

The analogy extends further. The safecracker's card doesn't promise that if you ask all six questions you have definitively checked every possible attack. Maybe the vault has a gas leak vulnerability that none of the six questions surface directly. But the card ensures you don't miss the obvious stuff, and it gives you a shared language to use with your team: "I checked the hinges — question two, tampering — no finding. But question one, spoofing, the guard's shift change is a real problem."

That shared language is the other thing STRIDE gives you. Before STRIDE (or any threat taxonomy), security conversations in design reviews tended to be impressionistic: "I just feel like this is risky," or "have you thought about security?" With STRIDE, you can say "the authentication token on this flow has a spoofing exposure because..." and everyone in the room knows what terrain you are describing.

---

## What's actually happening

### The six categories and the property each violates

STRIDE is a mnemonic, and each letter names both a category of attack and implicitly names a security property whose violation it represents. Understanding both sides — the attack and the property — makes the categories stick and helps you recognize when a finding belongs in one bucket rather than another.

**S — Spoofing / Authentication**

Spoofing means pretending to be something or someone you are not. An attacker spoofs when they forge a cookie to claim they are a different user, when one service impersonates another service's identity in an API call, when a malicious process poses as the legitimate payment processor, or when a phishing page impersonates your login screen to harvest credentials before forwarding the real request.

The property being violated is authentication — the guarantee that "you are who you say you are." Every external entity on your diagram has an identity the rest of the system trusts. Every service-to-service call assumes the caller is who the token says it is. Spoofing attacks target that assumption directly.

What makes spoofing interesting to model is that the question is always: what does the target component use to verify identity, and can an attacker forge, steal, or replay it? Session tokens, API keys, client certificates, source IP addresses, shared secrets — all of these can be spoofed in different ways, and the concrete threat should name which mechanism is at risk.

**T — Tampering / Integrity**

Tampering means modifying data or code you should not be able to modify. An attacker tampers when they alter a request in transit to change a price or a quantity, when they modify a record in a database their privileges should not cover, when they replace a binary on disk before it is executed, when they inject content into a log so an audit trail is misleading, or when they flip a bit in a JWT payload before the signature is checked.

The property being violated is integrity — the guarantee that "data and behavior are what they are supposed to be." Unlike spoofing, which is about identity, tampering is about the contents of what flows between identities.

Tampered data is particularly insidious because it often looks completely legitimate to the receiving system. If the signature check is missing, the database blindly trusts the modified price. The concrete threat phrasing should specify what data gets modified, at what point in the flow, and what the downstream consequence is.

```json
// Decoded JWT payload — the signature covers this, but an attacker
// who obtains the signing key (or exploits an "alg: none" bypass)
// can rewrite it before the signature is ever checked.
{
  "sub": "u_8841",
  "role": "customer",
  "iat": 1754586000,
  "exp": 1754589600
}
```
*Rewriting the `role` claim before verification is exactly the integrity violation the T category names.*

**R — Repudiation / Non-repudiation**

Repudiation means denying that you performed an action, with no reliable way for the system to prove otherwise. An attacker repudiates when they make a financial transaction and then claim they never initiated it, when they delete records and the audit log was also deletable, when they perform an action under someone else's credentials so the trace points to the victim, or when weak logging means the system cannot reconstruct what happened.

The property being violated is non-repudiation — the guarantee that "actions can be attributed to their actor and proven." This is the STRIDE category that most often gets skipped because it feels abstract or legal rather than technical. That is a mistake. Repudiation failures mean fraud cannot be detected, attacks cannot be forensically attributed, and support disputes cannot be resolved. In financial, medical, or compliance-sensitive systems, repudiation is one of the most costly threat categories.

The concrete threat for repudiation usually involves some combination of: the actor can perform an action, the logging of that action is missing or inadequate, and/or the log itself can be altered. All three components matter.

**I — Information Disclosure / Confidentiality**

Information disclosure means exposing data to parties who should not see it. An attacker causes information disclosure when they extract a user's credentials from an error message, when they enumerate account IDs through a poorly designed API, when they read another tenant's data in a multi-tenant system due to a missing authorization check, when they intercept traffic on an unencrypted channel, or when a verbose stack trace reveals internal architecture.

The property being violated is confidentiality — the guarantee that "data is only visible to those permitted to see it." This is one of the most commonly surfaced threat categories because it is concrete and resonates with both engineers and non-technical stakeholders. Almost every data flow and data store will have at least one information disclosure threat worth noting.

What makes information disclosure threats rich to model is the spectrum of sensitivity. Disclosing a public product ID to an unauthenticated user is usually irrelevant. Disclosing another user's email address is a privacy concern. Disclosing a session token is catastrophic. The concrete threat should name the data and the sensitivity, not just say "data could leak."

**D — Denial of Service / Availability**

Denial of service means making a system or resource unavailable to legitimate users. An attacker causes denial of service when they flood an endpoint with requests it cannot serve fast enough, when they exhaust a connection pool so legitimate requests queue indefinitely, when they craft inputs that trigger catastrophic backtracking in a regex, when they consume all available disk space with log spam, or when they repeatedly lock accounts to block legitimate logins.

The property being violated is availability — the guarantee that "the system is accessible when users need it." DoS threats tend to be underweighted in threat models because engineers associate them only with large-scale volumetric DDoS attacks, which feel like someone else's problem (the CDN, the load balancer). But application-layer denial of service — the kind that comes from an expensive query, a missing rate limit, or a resource that can be exhausted per-user — is a real design concern and belongs in the model.

The concrete threat should identify what resource is being exhausted and what trigger an attacker can pull to exhaust it. "An unauthenticated caller can hit the PDF generation endpoint with a large malicious file and consume all worker threads" is actionable. "The service could get DDoSed" is not.

**E — Elevation of Privilege / Authorization**

Elevation of privilege means gaining capabilities or access beyond what you are permitted. An attacker elevates privilege when they manipulate a parameter to act as an admin, when they exploit a bug in an authorization check to read another user's private data, when they abuse a service account's overly broad permissions to reach a resource it was never meant to touch, when they leverage a dependency vulnerability to execute arbitrary code with the process's privileges, or when they chain a lower-severity vulnerability with a higher-severity one to reach something they otherwise could not.

The property being violated is authorization — the guarantee that "authenticated actors can only do what they are permitted to do." Elevation of privilege is in some ways the capstone of the STRIDE categories: if an attacker can fully elevate privilege, all the other properties collapse. They can read everything (information disclosure), change everything (tampering), and act as anyone (spoofing).

The concrete threat for elevation of privilege should name the starting privilege level, the mechanism of escalation, and the resulting capability gain. "An authenticated regular user can send a crafted request to the admin endpoint because the authorization middleware only checks for authentication, not role" is precise and actionable.

---

### STRIDE-per-element: the technique and its origin

STRIDE was developed at Microsoft in the early 2000s, initially by Loren Kohnfelder and Praerit Garg, as a way to help developers who were not security specialists reason systematically about threats during design. It was formalized and spread through Microsoft's internal security training and eventually through Adam Shostack's widely read writing on the practice.

The key insight that makes STRIDE practically useful — and that is often lost when people first encounter it — is STRIDE-per-element. The technique is not "apply STRIDE to the system." It is "apply STRIDE to each element of your data-flow diagram, one at a time."

This distinction matters enormously. If you ask "can our system be tampered with?" the answer is always a vague yes, and you have no idea where to start. If you ask "can the payment amount on the checkout flow between the browser and the API gateway be tampered with?" you now have a specific, rankable, actionable threat that maps to a concrete control (verify the price server-side, sign the cart contents, or reconstruct the total from stored item records rather than accepting it from the client).

STRIDE-per-element turns a shape on a diagram into a set of specific security questions. Each element type has a natural subset of STRIDE categories that are most relevant to it, and walking through them systematically prevents the common failure mode of a threat-modeling session that circles the same two obvious worries without ever surfacing the less obvious ones.

---

### Which categories attach to which element types

Not every STRIDE category applies equally to every element type. Understanding the natural fit prevents the frustration of forcing a category onto an element where it genuinely has nothing to say, and helps you focus where the real exposure is.

**External entities** are most naturally subject to **Spoofing**. External entities are principals with identities — users, third-party services, other systems. The central question for any external entity is: can someone pretend to be this entity? Beyond spoofing, external entities can be sources of **Tampering** (malicious input in what they send), **Repudiation** (they can deny actions they performed), and **Elevation of Privilege** (they may try to exceed what they are supposed to be able to do). Information disclosure and denial of service are less about the external entity itself and more about what happens downstream.

**Data flows** are most naturally subject to **Tampering** and **Information Disclosure**. Data flowing across a wire, between services, or across a trust boundary can be intercepted (confidentiality) or modified in transit (integrity). Data flows can also contribute to **Denial of Service** (flooding a channel) and **Spoofing** (forging the source of a flow). Repudiation and elevation of privilege are less naturally a property of a flow than of what produces or consumes it, though there are edge cases.

**Data stores** are most naturally subject to **Tampering**, **Information Disclosure**, and **Repudiation**. A data store holds things — a database, a cache, a file, a queue. The central questions are: who can read it, who can modify it, and can we tell what was done to it? Repudiation is naturally associated with data stores because audit logs are themselves data stores — if the log can be modified or deleted, repudiation becomes possible. Denial of service applies to stores that can be exhausted (disk space, connection pool). Spoofing and elevation of privilege apply when access to the store is the mechanism of escalation.

**Processes** are the most versatile element type and are subject to **all six STRIDE categories**. A process has an identity (spoofing), produces and consumes data (tampering, information disclosure), performs actions (repudiation), consumes resources (denial of service), and runs with privileges (elevation of privilege). When in doubt about where to focus a STRIDE pass, processes — especially ones that sit across trust boundaries or handle sensitive data — are the richest source of findings.

Understanding these natural fits does not mean you ignore the less-natural categories. It means you spend proportionally more time where the exposure is richest, and when a category yields no finding for a given element, you can note that explicitly rather than feeling like you missed something.

```mermaid
flowchart TD
    EE["External entity<br/>(user, third-party API)"]
    DF["Data flow<br/>(the arrow)"]
    DS["Data store<br/>(database, cache, queue)"]
    PR["Process<br/>(service, function, job)"]

    EE --> S[Spoofing]
    EE --> T[Tampering]
    EE --> R[Repudiation]
    EE --> EoP[Elevation of Privilege]

    DF --> S
    DF --> T
    DF --> I[Information Disclosure]
    DF --> D[Denial of Service]

    DS --> T
    DS --> R
    DS --> I
    DS --> D

    PR --> S
    PR --> T
    PR --> R
    PR --> I
    PR --> D
    PR --> EoP
```
*Which STRIDE categories attach most naturally to which DFD element type — processes take all six; the others take a subset.*

---

### STRIDE as a creativity aid, not a completeness checklist

This is the most important conceptual correction most practitioners need. STRIDE is not a checklist you complete. It is a creativity aid you use.

The difference is significant. A completeness checklist implies: if you asked all six questions and found no finding for a given (element, category) pair, you can certify that no threat exists there. STRIDE does not give you that. It gives you a structured starting point that reliably surfaces the obvious and moderately obvious threats, biases you toward the less obvious ones (repudiation, denial of service) that people miss without prompting, and creates a shared vocabulary for discussing what you find.

There will be real threats that STRIDE does not surface for a given element. A business-logic abuse case — using a legitimate feature to bulk-extract data within rate limits, or timing a transaction to exploit a race condition in settlement — may not fall cleanly into any STRIDE bucket. A supply-chain attacker who compromises a dependency you use may be missed if you never look at the trust assumptions around your package manager. An insider who deliberately misconfigures a service may appear to be acting within authorization while actually causing harm.

STRIDE is good enough to find enough real threats to make design decisions. That is its goal. When you are done with a STRIDE pass, the next question is not "did I complete the checklist?" but "have I found the threats that matter enough to decide something about?" If yes, move on. If you have a nagging sense that something important is missing, bring a threat actor persona into the analysis — which is exactly what rung four is for.

---

### Concrete attacker-action phrasing versus vague worry

This is the craft dimension of STRIDE that separates useful models from useless ones. Every threat you record should be phrased as a specific attacker action against a specific element, with a specific consequence, so that it can be ranked, assigned, and eventually mitigated or accepted.

Here is the test. Read your threat statement aloud. Can someone who did not attend the threat-modeling session:

- Understand what element is at risk?
- Understand what the attacker would actually do?
- Understand what would go wrong if the attack succeeded?
- Make a decision about whether to fix it and how?

If the answer to any of those is no, the threat is too vague to be useful.

**Vague worry:** "The API could be tampered with."

This is not a threat. It is an anxiety. You cannot rank it. You cannot decide what control would address it. You cannot assign it.

**Concrete threat:** "An attacker who can intercept traffic between the mobile client and the API gateway can modify the `quantity` field in a checkout request because the gateway does not re-derive price from the catalog — it accepts the client-provided total — resulting in completing a purchase at an attacker-chosen price."

This is a threat. You know the element (the checkout flow), the attacker action (intercept and modify a field), and the consequence (arbitrary price manipulation). You can immediately decide: does the API re-validate price server-side? If not, fix it. If so, the threat does not apply. The concrete phrasing already implies the control.

```json
// Client-supplied checkout request — the gateway trusts "total"
// from the client instead of recomputing it from items + catalog price
{
  "items": [{ "sku": "SKU-1001", "qty": 2 }],
  "total": 4000
}
```
*The vulnerability is structural: nothing here is validated against the catalog before the charge is placed.*

The formula for concrete threat phrasing is roughly: **"[actor] can [action] the [element] by [mechanism] because [missing or broken control], resulting in [consequence]."** Not every word needs to be that explicit, but that frame prevents the vague-worry failure mode.

---

## The workflow (copy this)

This is the STRIDE-per-element workflow. Use it at the whiteboard, in a document, or on a shared call. It takes fifteen to forty-five minutes for a single trust boundary, depending on complexity.

**Step 1: Pick a trust boundary and list the elements it touches.**

Do not try to do the whole diagram at once. Pick one trust boundary — ideally the one that feels most interesting or sensitive from your rung two DFD. List every element that the boundary crosses or sits adjacent to: external entities on one side, flows that cross it, processes and stores on either side.

If you have never done a STRIDE pass before, start with the smallest, most self-contained boundary on your diagram. Build the muscle before tackling the most complex one.

**Step 2: Take the first element and walk the six letters.**

For each element, go through S-T-R-I-D-E in order. The order matters less than the habit of going through all six, but sequential is fine.

**Step 3: For each letter, ask "how would an attacker do this to this element, here, in this system?"**

This is the question that generates concrete threats. Not "is spoofing a concern?" (too abstract), but "how would an attacker spoof this external entity in this system, given what I know about how identity is verified?" Let the answer be specific. If nothing comes to mind after genuine effort, the category may genuinely not apply to this element.

**Step 4: Write each finding as a concrete attacker-action threat.**

Use the formula from the previous section. Element, actor, action, mechanism, missing control, consequence. Do not clean up or rate at this point. Just capture. You can phrase five threats in the time it takes to debate whether one of them is high or medium severity.

**Step 5: Mark N/A with a reason for any category that doesn't apply.**

The explicit N/A is not bureaucratic overhead. It is a record that you asked the question and decided it was not applicable, along with why. "N/A — this flow is internal to the same process, no external entity can forge its source" is more useful than a blank cell, because the next person who reads the model does not have to wonder whether you forgot.

**Step 6: Move to the next element. Stop when you have the threats that matter.**

You are not trying to produce the longest possible threat list. You are trying to produce the list that contains enough real, rankable threats to make decisions. When you have gone through all the elements at the boundary and the last several have yielded nothing new, you are done. If you are still generating novel findings on the fifteenth element, keep going.

A practical stopping signal: when you start writing threats that duplicate each other with minor variation, or when every new finding would get the same disposition as existing ones, the diminishing return has set in. Stop, review what you have, and decide if anything important was missed.

---

## Produce the artifact

The output of a STRIDE-per-element pass is a table. Copy this template:

```
## STRIDE Pass — [Trust Boundary Name]
Date: [YYYY-MM-DD]
Participants: [names or roles]
Diagram version: [link or version tag]

| Element            | Category              | Concrete Threat                                                                                                                                    | Applicable? | Notes                              |
|--------------------|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------------------------------|
| [element name]     | Spoofing              | [actor] can [action] by [mechanism] because [gap], resulting in [consequence]                                                                       | Yes / N/A   | [reason if N/A; owner if Yes]       |
| [element name]     | Tampering             |                                                                                                                                                    |             |                                     |
| [element name]     | Repudiation           |                                                                                                                                                    |             |                                     |
| [element name]     | Information Disclosure|                                                                                                                                                    |             |                                     |
| [element name]     | Denial of Service     |                                                                                                                                                    |             |                                     |
| [element name]     | Elevation of Privilege|                                                                                                                                                    |             |                                     |
```

**Worked example — the login boundary of a hypothetical web application.**

Boundary: browser to authentication service (crosses external internet, no mTLS, session token returned).

Elements at this boundary: browser (external entity), HTTPS flow inbound, authentication service (process), session-token flow outbound, user credentials store (data store).

```
| Element                      | Category               | Concrete Threat                                                                                                                                                                              | Applicable? | Notes                                               |
|------------------------------|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|------------------------------------------------------|
| Browser (external entity)    | Spoofing               | An attacker who has stolen a valid session token can replay it against the auth service to act as the victim user, because session tokens have no per-device binding and no short expiry.     | Yes         | Pair with token rotation and short TTL review        |
| Browser (external entity)    | Tampering              | Attacker modifies the `remember_me` flag in a login request to force an indefinitely-lived session the user did not choose.                                                                  | Yes         | Server should not trust client-side session lifetime |
| Browser (external entity)    | Repudiation            | N/A — external entities do not generate log entries directly; repudiation is modeled on the auth service which receives and records requests.                                                | N/A         | Covered under auth service repudiation row           |
| Browser (external entity)    | Information Disclosure | N/A — the browser sends data outbound; information disclosure risk is on flows and stores, not on the entity itself.                                                                         | N/A         | —                                                    |
| Browser (external entity)    | Denial of Service      | An attacker submits rapid-fire login attempts against a target account, triggering repeated bcrypt evaluations on the auth service, consuming available CPU capacity.                        | Yes         | Rate limiting + account lockout policy               |
| Browser (external entity)    | Elevation of Privilege | N/A — the browser is a principal that requests access; it does not execute privileged actions itself. EoP is modeled on the auth service that grants access.                                 | N/A         | —                                                    |
| HTTPS flow (inbound)         | Spoofing               | N/A — TLS with a valid cert on the server side prevents a passive attacker from forging the server. Active MITM is addressed by HSTS and certificate pinning, out of scope here.            | N/A         | HSTS posture reviewed separately                     |
| HTTPS flow (inbound)         | Tampering              | An attacker on the same local network as the user can strip TLS (SSL stripping) if HSTS is not set, modifying credentials in transit.                                                       | Yes         | Requires HSTS preloading                             |
| HTTPS flow (inbound)         | Repudiation            | N/A — the flow itself cannot repudiate; the auth service log is the attribution mechanism.                                                                                                   | N/A         | —                                                    |
| HTTPS flow (inbound)         | Information Disclosure | An attacker who can observe traffic on an unprotected network segment intercepts plaintext credentials if TLS is absent or misconfigured.                                                     | Yes         | TLS configuration should be reviewed in CI           |
| HTTPS flow (inbound)         | Denial of Service      | An attacker floods the auth endpoint with high-volume login attempts, exhausting the connection queue and blocking legitimate logins.                                                         | Yes         | CDN-layer rate limiting                              |
| HTTPS flow (inbound)         | Elevation of Privilege | N/A — flows are channels, not principals. EoP from a flow would require tampering first, captured above.                                                                                     | N/A         | —                                                    |
| Auth service (process)       | Spoofing               | A compromised sibling service sends a request to the auth service using a stolen internal service-account token, causing the auth service to issue a session for an arbitrary user.           | Yes         | Service-to-service token validation review           |
| Auth service (process)       | Tampering              | An attacker with write access to the auth service's configuration file can change the JWT signing key to one they control, allowing them to forge arbitrary session tokens.                  | Yes         | Config access controls + secret rotation             |
| Auth service (process)       | Repudiation            | A malicious insider triggers a large number of account resets and then deletes the auth service's audit log, making it impossible to attribute the actions.                                  | Yes         | Audit log must be append-only and off-host           |
| Auth service (process)       | Information Disclosure | The auth service returns a different error message for "account does not exist" versus "wrong password," allowing an attacker to enumerate valid usernames.                                   | Yes         | Normalize error responses                            |
| Auth service (process)       | Denial of Service      | An attacker submits login requests with deliberately long passwords, triggering bcrypt evaluation at maximum cost for every request without rate limiting.                                    | Yes         | Cap input length before hashing                      |
| Auth service (process)       | Elevation of Privilege | A regular user exploits a missing authorization check on the "reset any user's password" admin endpoint because the endpoint validates authentication but not role, gaining account takeover. | Yes         | Role-based authorization check on admin endpoints    |
| User credentials store (DB)  | Spoofing               | N/A — a data store does not have an identity that can be spoofed; it is a principal-agnostic repository.                                                                                     | N/A         | —                                                    |
| User credentials store (DB)  | Tampering              | An attacker who achieves SQL injection on the auth service can update the password hash of any user to one they know, enabling silent account takeover.                                      | Yes         | Parameterized queries only; least-privilege DB user  |
| User credentials store (DB)  | Repudiation            | An attacker who modifies user records in the credentials store can also modify the audit table in the same database, destroying evidence of the modification.                                | Yes         | Audit table must be in a separate, append-only store |
| User credentials store (DB)  | Information Disclosure | An attacker who achieves a full table dump via SQL injection exposes all password hashes; if weak hashing is used, mass credential cracking follows.                                          | Yes         | bcrypt/Argon2 with per-user salts; column encryption for PII |
| User credentials store (DB)  | Denial of Service      | An attacker causes repeated expensive queries against the credentials table, exhausting DB connections and blocking all login attempts.                                                       | Yes         | Connection pool limits; query timeouts               |
| User credentials store (DB)  | Elevation of Privilege | N/A — the data store does not grant privileges; privilege escalation would be via the auth service consuming the store, captured above.                                                      | N/A         | —                                                    |
```

This is a more populated table than you need to produce for the lesson handle. For the handle, cover one trust boundary, populate at least four STRIDE categories with concrete threats, and explicitly note N/A with reasons for any category you judge not applicable.

---

## Pitfalls

**Pitfall 1: Forcing every category onto every element** — "The tell:" Your table has a concrete threat written for every cell, including Spoofing for a data store and Elevation of Privilege for a read-only data flow, and the threats feel strained or circular. "Fix:" Embrace explicit N/A with a reason. A well-reasoned N/A demonstrates more understanding than a forced threat. Data stores are not identities and cannot be spoofed in the same way an entity can; flows are channels, not privilege holders. Write N/A and say why.

**Pitfall 2: Vague threats that can't be ranked** — "The tell:" Your threat column reads like a list of anxieties: "data could leak," "users could be impersonated," "the service might go down." No specific element, no mechanism, no consequence. "Fix:" Apply the formula: actor + action + element + mechanism + missing control + consequence. If you cannot fill in the mechanism or the missing control, you have not thought it through yet. Sit with it, or skip it and come back.

**Pitfall 3: Treating STRIDE as exhaustive** — "The tell:" You finish the table, breathe a sigh of relief, and feel like you have certified security. The next review skips the model because "we already did STRIDE." "Fix:" Close every session by explicitly asking: "What real-world attack on a system like ours does this model not capture?" STRIDE is a starting point. Business-logic abuses, supply-chain risks, and insider threats often need additional lenses beyond STRIDE.

**Pitfall 4: Ignoring repudiation because it feels abstract** — "The tell:" Your repudiation column is entirely N/A without a meaningful reason, or you skip it because "that's a legal thing, not engineering." "Fix:" Repudiation is deeply engineering. The questions are: can this actor perform this action without a reliable log being written? Can that log be modified or deleted? Can the action be performed under someone else's identity? If any of those is yes, you have a real threat. In financial, compliance, or multi-user systems, missing repudiation coverage is a career-defining miss.

**Pitfall 5: Running STRIDE on the system as a blob** — "The tell:** You write "the system" in the element column and produce a list of vague categories against it. Every row reads like a general security concern rather than a specific diagram element. "Fix:** Never model the system as a unit. Go back to your DFD and name specific elements. STRIDE-per-element is the technique. The moment you apply it to the whole system at once, you lose the spatial specificity that makes the threats rankable and the controls assignable.

**Pitfall 6: Stopping at the obvious category** — "The tell:** Every element has exactly one threat, and it is always the most obvious STRIDE category for that element type. The auth flow has one Spoofing threat. The database has one Information Disclosure threat. Nothing surprising came up. "Fix:** When you find the first threat on an element, keep going. The first threat is often the one the team already knows about. The third or fourth threat on the same element is often the one that would have been missed. Walk all six letters even when the early ones are fruitful. The sixth lens on an element sometimes yields the most important finding.

---

## Terms used

- **STRIDE** — a mnemonic prompt set of six threat categories (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) developed at Microsoft to generate threats.

- **Spoofing** — pretending to be a user, system, or component you are not; violates authentication.

- **Tampering** — modifying data or code you should not be able to; violates integrity.

- **Repudiation** — denying you performed an action with no reliable way to prove otherwise; violates non-repudiation.

- **Information disclosure** — exposing data to parties who should not see it; violates confidentiality.

- **Denial of service** — making a system or resource unavailable to legitimate users; violates availability.

- **Elevation of privilege** — gaining capabilities or access beyond what you are permitted; violates authorization.

- **STRIDE-per-element** — the technique of applying the STRIDE categories to each element of a diagram in turn, rather than to the system as a vague whole.

- **Security property** — a desirable guarantee (authentication, integrity, non-repudiation, confidentiality, availability, authorization) whose violation corresponds to a STRIDE category.

- **Concrete threat** — a threat phrased as a specific attacker action against a specific element, so it can be ranked and mitigated, versus a vague worry.

- **External entity** — a DFD element representing a person or system outside your control, such as a user's browser or a third-party API.

- **Process** — a DFD element representing your code that does something, such as a service, function, or job.

- **Data store** — a DFD element representing where data rests, such as a database, cache, file, or queue.

- **Data flow** — a DFD element representing data moving between other elements, drawn as an arrow.

- **Trust boundary** — a line marking where data or control crosses from one zone of trust into another; where nearly every interesting threat lives and where controls belong.

- **Threat** — a potential bad outcome someone could cause, often by exploiting a vulnerability; phrased best as a concrete attacker action.

---

## Going deeper

**Read:**
- Microsoft's original STRIDE documentation and Adam Shostack's writing on threat modeling methodology describe the technique's origin and its intended use at engineering depth. Shostack's book *Threat Modeling: Designing for Security* is the canonical long-form treatment — chapter four covers STRIDE in full, with worked examples against DFDs. Avoid summaries that reduce STRIDE to a definition list; the value is in seeing it applied to diagrams.

**Practice:**
- Take the DFD you drew in rung two and run a complete STRIDE pass on one data store — just the data store, all six categories, explicit N/A with reasons. Data stores are ideal practice targets because they have rich Tampering, Information Disclosure, and Repudiation exposure and moderate Denial of Service exposure, which forces you to think carefully about the N/A decisions for Spoofing and Elevation of Privilege.
- After the data-store pass, pick the most complex process on your diagram and repeat. Processes hit all six categories, so this forces you to produce concrete attacker-action phrasing across the full spectrum.

**Bridge to rung four:**
You have been generating threats in this lesson with an implicit actor: "an attacker." But not all attackers are equal, and the same threat looks very different depending on whether the actor is an unauthenticated user on the public internet, an authenticated user in your own system, a disgruntled employee with internal access, or a nation-state with unlimited time. A threat with no named actor can only be ranked vaguely. Rung four gives you attacker personas — named, characterized adversaries with a motivation, a capability level, and a starting access point — and shows you how to use them to sharpen the threats you just generated and to find the ones STRIDE missed. The rung-three question is "what could go wrong?". The rung-four question is "who would actually do this, and what does knowing that change?"
