# Rung 10 — Identity Architecture: Build-vs-Buy, Standards Judgment, and Defense in Depth

> **Identity is no longer a feature — it's infrastructure**: every decision you make about how your system authenticates users and delegates authority carries org-wide blast radius, and the architect who treats it as an afterthought is the one who ends up in the incident postmortem.

**Tier:** Master  ·  **Lesson handle:** A one-page identity-architecture decision memo: a justified build-vs-buy call against explicit criteria, the required defense-in-depth layers with what each defends, and two places a real requirement might justify deviating from standard guidance with a named de-risking approach for each.

---

## Intuition

Picture a bank vault. You need somewhere safe to store extremely valuable, extremely sensitive assets — in this case, the proof that your users are who they say they are, the tokens that let them act across your systems, and the keys that underpin all of it.

You have two options.

**Option one: rent space in someone else's vault.** The vault is professionally built, rated by independent auditors, maintained by specialists whose entire job is vault security. The guards are on a rotation you don't manage. The alarm systems are tested continuously. If there's a new attack technique against vault hinges, someone on staff already knows about it and is patching it. You pay rent every month, you accept that the vault layout is not entirely yours to decide, and you agree to the landlord's rules about what you can and cannot do inside. If the landlord goes bankrupt or changes their pricing, you have a problem. But day-to-day, the vault is more secure than most tenants could build themselves.

**Option two: build your own vault.** You control every bolt, every lock, every access log. You can design the layout exactly as your workflow demands. You owe no rent. But you are now permanently responsible for every weld in the walls. When a new attack technique emerges, your team needs to already know about it, already have a patch cycle, and already have someone awake at 3am to deploy it. You cannot outsource the expertise you forgot to hire. The vault is only as secure as the least-informed decision your team ever made about it.

Neither option is obviously right. The choice depends on how many assets you're storing, what kind of attacks you face, what your team is good at, what regulations you operate under, and how much you trust any single vendor with a critical dependency.

This is the build-vs-buy question for identity. And it is the first question an identity architect must answer with evidence, not instinct.

Now extend the analogy. Even after you've chosen your vault, you need a full security posture around it. The vault protects the assets inside — but a criminal doesn't have to break into the vault if they can trick a legitimate employee into opening it for them (phishing, session hijack), or if they can follow an authorized person through the door (token theft), or if the employee has keys to rooms they don't need (overly broad scopes). A single vault, however good, is not a security strategy. A security strategy is concentric layers: the moat that slows attackers down, the wall that stops most of them, the guards who challenge anyone who gets through, the vault that holds out even if someone gets past the guards, the audit logs that detect the breach after the fact. Each layer is designed with the assumption that the other layers might fail. No single layer is trusted to be perfect.

This is defense in depth applied to identity. And it is the second major concept of this rung.

---

## What's Actually Happening

### (a) The Build-vs-Buy Decision — Real Criteria

The phrase "build vs buy" is often treated as a cost question. It is actually a risk-allocation question. When you build, you retain the risk. When you buy, you transfer some risk to the vendor and accept new risks in return (vendor dependency, integration risk, lock-in). The right call is the one that results in the least total risk for your organization given your constraints.

Here are the criteria that actually matter:

**Compliance and certification requirements.** Some industries require that user authentication meet specific standards — SOC 2, FedRAMP, HIPAA, PCI-DSS. A managed identity provider that already holds these certifications can dramatically accelerate your compliance posture. Building an equivalent in-house means either getting those certifications yourself (expensive, slow) or arguing to auditors that your homegrown system is equivalent (difficult, sometimes impossible). If your target market demands these certifications, the calculus often swings toward a managed IdP simply because self-certifying is prohibitively slow.

**Scale and reliability requirements.** A managed IdP has almost certainly handled traffic spikes you have not imagined yet. Their uptime SLAs, their global CDN for authentication endpoints, and their DDoS mitigation are all pre-built. If your authentication system goes down, every user-facing feature in your product goes down with it. Managing that reliability yourself is non-trivial at scale.

**Team expertise and attention budget.** Identity is a deep specialty. OAuth2, OIDC, token cryptography, session management, MFA, federation — each is its own world. Most product engineering teams do not have, and should not need to maintain, deep expertise in all of these. Managed IdPs employ teams of people who do nothing but this. The question is not "can we figure it out?" — the question is "is this what we want our team's attention budget spent on?" For most teams building a product, the answer is no.

**Cost structure and lock-in.** Managed IdPs charge by monthly active users at scale. At large scale — tens of millions of users — this can become significant. More importantly, identity is extremely sticky. Your users' accounts, credentials, and linked social logins live in the IdP. Migrating away is painful: you can migrate hashed passwords only if the IdP exports them (many do for bcrypt/scrypt/argon2, but not always), you lose linked social accounts unless you re-link them, and your entire integration surface changes. You must understand this lock-in cost before you sign a contract, not after you've grown to depend on it.

**Risk appetite and control requirements.** Some organizations — government agencies, security-critical infrastructure, highly regulated financial institutions — have requirements or threat models that mean they cannot put user credential management in a third-party cloud. Full stop. For them, self-hosting is not optional regardless of cost. Knowing your own threat model is prerequisite to this conversation.

**The integration risk that remains regardless of what you choose.** This is the most commonly missed criterion. Even if you buy the best managed IdP on the market, you still own the integration. The tokens flow into your application. Your backend validates them. Your frontend stores the session. Your API enforces scopes. Your logout flow terminates sessions correctly. Buying a secure vault does not protect you if your application leaves the vault door open. The threat model of the integration layer is entirely yours to own. Architects who forget this inherit breaches.

```mermaid
flowchart TD
    Start["Evaluate identity build-vs-buy"] --> Q1{"Compliance certification required<br/>(SOC2, FedRAMP, HIPAA, PCI-DSS)?"}
    Q1 -->|"Yes, self-certifying is too slow"| Buy["Lean managed IdP"]
    Q1 -->|No| Q2{"Threat model forbids third-party<br/>credential custody?"}
    Q2 -->|Yes| Build["Self-host"]
    Q2 -->|No| Q3{"Team has, or can staff,<br/>dedicated identity expertise?"}
    Q3 -->|No| Buy
    Q3 -->|Yes| Q4{"Need deep protocol customization<br/>beyond core auth flows?"}
    Q4 -->|Yes| Hybrid["Hybrid: managed core auth<br/>+ in-house authorization layer"]
    Q4 -->|No| Buy
```

*Every path still ends the same way: the integration layer is yours to threat-model regardless of which branch you take.*

### (b) What Managed IdP Buys You — and the Costs

A mature managed identity provider gives you, more or less out of the box: vetted OAuth2 and OIDC implementation, MFA including TOTP, push, and hardware keys, social login federation, user management UI and APIs, compliance certifications, key management and rotation, anomaly detection and brute-force protection, audit logs, and usually a recovery and account-linking flow that took years of edge-case handling to get right. This is genuinely a lot. The cost is money (especially at scale), lock-in, and a reduced ability to customize behavior at the protocol layer. You also inherit whatever bugs or limitations the vendor has, and you are subject to their API changes and deprecation cycles.

Self-hosting an open-source identity server gives you full control, no per-user fee at scale, and the ability to customize deeply. The cost is that your team now owns a high-stakes security surface with a real on-call obligation. Every CVE in the identity server is yours to patch. Every cryptographic primitive is yours to configure correctly. Every upgrade is yours to test. This is not necessarily the wrong call — for organizations with the expertise and the compliance requirements that demand it, self-hosting is correct. But it must be entered with clear eyes.

The hybrid is common in practice: use a managed IdP for the core authentication flows (login, MFA, token issuance), and build the authorization layer — fine-grained permissions, resource ownership, role management — in your own application. This keeps the highest-stakes crypto and protocol work off your plate while retaining control over the policy logic that varies most by product.

### (c) Standards Judgment — Applying and Deviating with Intent

By rung 10, you know the OAuth2 and OIDC specifications well enough to implement them. The master-level skill is knowing them well enough to apply them appropriately and to recognize when a real requirement pushes you off the standard path — and to handle that deviation deliberately rather than accidentally.

The security best-current-practice documents that exist in the OAuth2 ecosystem — the OAuth 2.0 Security BCP and the OAuth 2.0 for Browser-Based Apps document, among others — consolidate hard-won lessons from real-world attacks into guidance. Following them is not bureaucratic box-ticking. It is learning from other people's breaches without having to experience your own. A senior identity architect reads these documents not to memorize them but to internalize the reasoning: why is the implicit grant deprecated? Because tokens in the fragment are visible to the browser history and injected scripts. Why is PKCE required for public clients? Because the authorization code alone is not sufficient protection against interception. The reasoning is the specification; the spec text is just the summary.

Where you may legitimately deviate: real product requirements sometimes push against standard flows. An embedded device with no browser cannot do an authorization-code redirect flow in the normal way; the device authorization grant exists for exactly this reason and is a standards-sanctioned deviation. An enterprise customer may require SAML federation even though you'd prefer OIDC; SAML is a legitimate standard even if it's more operationally complex. A mobile application running on a secure enclave may have device-binding requirements that go beyond what basic OAuth2 specifies.

The discipline is: deviate on purpose, document why, understand the threat model delta introduced by the deviation, and compensate for it explicitly. "We added a nonstandard claim to the JWT because our API gateway needs it" is fine if you've thought through whether that claim could be forged and whether the gateway validates the signature. "We skipped PKCE because it felt like extra complexity" is not fine — that's an accidental deviation with an unexamined threat model.

```mermaid
flowchart TD
    Q1{"Design differs from<br/>BCP or spec guidance?"} -->|No| Standard["Follow the standard path"]
    Q1 -->|Yes| Q2{"Was the deviation deliberate,<br/>with a documented reason?"}
    Q2 -->|"No, unexamined"| Fix["Accidental gap, treat as a bug and fix it"]
    Q2 -->|Yes| Q3{"Threat model delta understood<br/>and a compensating control in place?"}
    Q3 -->|No| Fix
    Q3 -->|Yes| Ok["Intentional, documented deviation"]
```

*The same "we did X instead of Y" sentence is either a defensible architecture decision or a latent vulnerability, depending only on whether the right two questions were asked.*

The absolute non-negotiables that never admit deviation:
- You do not roll your own cryptographic primitives. You use audited libraries. The number of teams that have broken their own token signing by reimplementing HMAC-SHA256 incorrectly is not zero.
- You do not implement your own JWT validation from scratch. The number of subtle bugs in JWT validation — alg:none acceptance, algorithm confusion between RS256 and HS256, failure to validate aud — is high enough that every language ecosystem has a well-tested library. Use it.
- You do not invent your own password hashing scheme. bcrypt, scrypt, or argon2id. That is the list.

### (d) Defense in Depth — The Layers

Defense in depth in identity means designing the system so that the compromise of any single layer does not result in a complete breach. Each layer is named, motivated by a specific threat, and implemented explicitly.

**Layer 1 — Multi-factor authentication and step-up authentication.**

MFA addresses the threat that a password alone is insufficient proof of identity. Passwords are phished, reused, leaked in third-party breaches, and brute-forced. A second factor — TOTP, a push notification to a registered device, a hardware security key — significantly raises the cost of impersonation because the attacker must compromise two independent channels simultaneously.

Step-up authentication extends this: rather than requiring MFA at every login, you require it at the moment a user attempts a high-value action. Changing an email address, initiating a large financial transaction, accessing an admin panel, deleting an account. The session remains authenticated at the baseline level, but the system demands re-verification before crossing the high-value threshold. This is the right balance between friction and security for most consumer products. The mechanism is typically a claim in the id_token or session indicating the authentication method and time — your application checks this and redirects for re-authentication if the claim is insufficient for the action being requested.

**Layer 2 — Sender-constrained tokens.**

The standard OAuth2 bearer token has one serious weakness: anyone who possesses it can use it. If an access token is stolen — intercepted in transit, exfiltrated from a log, captured via an XSS attack — the attacker has full access for the token's remaining lifetime. Bearer semantics mean possession equals authorization.

Sender-constrained tokens bind the token to the client that is authorized to use it. The two major mechanisms are DPoP (Demonstrating Proof of Possession) and mTLS (mutual TLS). In both cases, the client proves at the time of use that it holds the private key that was registered when the token was issued. A stolen token is useless to an attacker who does not also have the private key. At the conceptual level: the token is no longer a bus pass that anyone can present — it is a signed check that only clears if the presenter's signature matches the account holder's.

DPoP is an application-layer mechanism where the client generates an asymmetric key pair, binds the public key to the token during issuance, and then signs a small proof object on every request that includes the HTTP method, the URI, and a nonce. The resource server verifies both the access token and the DPoP proof. mTLS is a transport-layer mechanism where the client certificate presented during the TLS handshake is bound to the token. Both mechanisms significantly raise the bar for token theft being useful to an attacker.

```mermaid
sequenceDiagram
    participant App as Client App
    participant AS as Auth Server
    participant RS as Resource Server
    participant Attacker

    Note over App,RS: Plain bearer token
    App->>AS: Request access token
    AS-->>App: Bearer access token
    Attacker->>RS: Replay stolen bearer token
    RS-->>Attacker: Access granted, possession is enough

    Note over App,RS: DPoP-bound token
    App->>App: Generate key pair
    App->>AS: Request token, bind public key
    AS-->>App: Access token bound to that public key
    App->>RS: Request + DPoP proof signed with private key
    RS-->>App: Access granted, proof verified
    Attacker->>RS: Replay stolen access token alone
    RS-->>Attacker: Rejected, no matching DPoP proof
```

*A stolen bearer token is a usable credential, a stolen DPoP-bound token by itself is not.*

These are not universally deployed yet, but they represent the direction the standards are moving for high-value and regulated use cases. An identity architect should know they exist, understand why they exist, and be able to articulate when the additional complexity is warranted.

**Layer 3 — Device binding and anomaly detection.**

Even with MFA and sender-constrained tokens, a determined attacker who has fully compromised a legitimate user's device can still act as that user. Device binding — registering a device fingerprint or a device-specific credential at enrollment time and requiring it at authentication time — adds a layer of "something you have" that is harder to exfiltrate than a password or TOTP secret. Passkeys (FIDO2/WebAuthn) are the current standards-backed expression of device binding and deserve serious attention for any product targeting users at high risk of credential phishing.

Anomaly detection is the detective layer: assuming that all your preventive layers might fail, you watch for behavior that doesn't fit the pattern. A login from a new country three minutes after a login from the user's usual location. A burst of API requests with the same access token from two different IP addresses. A sequence of failed MFA attempts followed by a success. These signals don't prove an attack, but they raise the probability enough to trigger additional verification or session termination. This layer does not prevent breaches — it shortens the window between breach and detection.

**Layer 4 — Least-privilege scopes and short token TTLs.**

The authorization code and OAuth2 scopes exist precisely to implement least privilege: the access token should carry the minimum permissions required for the task at hand, nothing more. An application that only reads a user's profile should not hold a token that can also write to their account or access their billing information. An internal service that only reads from one database table should not hold credentials that can write to all tables.

Short TTLs implement temporal least privilege: access tokens that expire in minutes rather than days dramatically limit the window in which a stolen token is useful. The corresponding cost is the need for refresh token infrastructure, but that cost is worth paying. Broad scopes and long TTLs are the identity equivalent of leaving your keys in the car — convenient, and occasionally disastrous.

**Layer 5 — Disciplined secret and key management with rotation.**

Keys and secrets are the cryptographic foundation of everything else in identity. The private key that signs JWTs. The client secret that authenticates your server to the authorization server. The symmetric key that encrypts refresh tokens at rest. If any of these are compromised, an attacker may be able to forge tokens, impersonate your service, or decrypt stored credentials.

Key management has three non-negotiable properties. First, keys must never be hardcoded in source code or committed to version control. They live in secrets management systems — environment variables at minimum, dedicated secret stores at best. Second, keys must be rotatable without service downtime. This means your JWT validation must support multiple active public keys (via JWKS) so that you can issue tokens signed with a new key while still validating tokens signed with the old one during the rotation window. Third, rotation must actually happen on a schedule, not only after a suspected compromise. Rotation under pressure — after you suspect a key has leaked — is operationally chaotic. Rotation on a routine schedule is boring. Build the boring.

**Layer 6 — Audit logging and the ability to answer "what happened."**

Authentication events, token issuance, MFA challenges, permission grants, admin actions — all of these should produce immutable audit logs that can be queried after the fact. This is not primarily a compliance requirement (though it satisfies many of them). It is the layer that makes recovery possible: when an incident occurs, you need to be able to reconstruct the sequence of events, identify the first indicator of compromise, and scope the blast radius. Without this layer, you are blind.

---

## The Workflow (Copy This)

Use this sequence when you are making or auditing an identity architecture decision for a real system.

**Step 1 — Write down your threat model before any other decision.**
Who are your users? What are they protecting? Who are your adversaries? What do those adversaries gain if they compromise an account? What is the blast radius of a compromised admin credential vs a compromised end-user credential? You cannot evaluate security decisions without this context. A single page is enough; it does not need to be a formal document.

**Step 2 — Inventory your compliance and regulatory requirements.**
Do you need SOC 2, FedRAMP, HIPAA, PCI-DSS, or other certifications? Are there data-residency requirements? Are there audit-trail requirements with specific retention periods? These constraints may eliminate entire categories of options before you evaluate any of them.

**Step 3 — Assess your team's identity expertise honestly.**
Not "can we learn this" — that answer is always yes given infinite time. The question is "do we currently have, or can we staff for, someone who will own identity security as a specialty and be available for incidents?" If the answer is no, lean toward managed IdP for the core protocol work.

**Step 4 — Make the build-vs-buy call explicitly, naming your top three criteria.**
Write it down. "We are choosing [managed IdP / self-hosted / hybrid] primarily because [criterion 1], secondarily because [criterion 2], accepting the trade-off of [the main cost of this choice]." This forces you to have a rationale rather than a preference.

**Step 5 — Map your defense-in-depth layers to your threat model.**
For each threat you identified in step 1, identify which layer or layers defend against it. If a threat has no defending layer, you have a gap. Name it explicitly and decide whether to address it now or accept the risk and document it.

**Step 6 — Identify any deviations from standard guidance and justify them.**
Walk through the relevant best-current-practice guidance for your stack. For each place where your design differs from standard guidance, ask: is this an intentional deviation with a named reason, or is it an accidental gap? For intentional deviations, document the reason and the compensating control.

**Step 7 — Write down your key rotation and secret management plan.**
Where do secrets live? How are they rotated? Who has access? What is the runbook if you suspect a key has been compromised? "We'll figure it out if it happens" is not a plan.

**Step 8 — Define your observability requirements for identity events.**
What events do you log? Where are they stored? How long are they retained? Who gets alerted on anomalies? Does your team have runbooks for common identity incidents?

---

## Produce the Artifact

The output of this rung is a one-page identity-architecture decision memo. Copy and fill in this template:

```markdown
# Identity Architecture Decision Memo
**System:** [Name of system or product]
**Date:** [Date]
**Author:** [Name]

---

## Threat Model Summary
- **Users:** [Who they are, what they protect]
- **Adversaries:** [Who might attack, what they gain]
- **Highest-value targets:** [e.g., admin accounts, payment-linked accounts]
- **Blast radius of full compromise:** [What an attacker can do with full account access]

---

## Compliance & Regulatory Requirements
- [List certifications or data-handling requirements that constrain choices]
- [Note if none apply]

---

## Build-vs-Buy Decision
**Decision:** [Managed IdP / Self-hosted / Hybrid — name the specific product or approach]

**Primary criterion:** [The single most important reason for this choice]
**Secondary criterion:** [Second most important reason]
**Trade-off accepted:** [The main cost or risk of this choice and why it is acceptable]

---

## Defense-in-Depth Layers

| Layer | Mechanism | Threat Defended | Status |
|-------|-----------|-----------------|--------|
| MFA | [TOTP / push / hardware key] | Credential compromise, phishing | [Required / Planned / Deferred — justify if deferred] |
| Step-up auth | [Re-auth on sensitive actions] | Stolen session used for high-value actions | [Required / Planned / Deferred] |
| Sender-constrained tokens | [DPoP / mTLS / bearer for now] | Bearer token theft and replay | [Required / Planned / Deferred] |
| Least-privilege scopes | [Named scope boundaries] | Over-privileged token misuse | [Required / Planned / Deferred] |
| Short access token TTL | [e.g., 15 min] | Window of stolen token usefulness | [Required / Planned / Deferred] |
| Key/secret rotation | [Rotation schedule and mechanism] | Long-term key compromise | [Required / Planned / Deferred] |
| Audit logging | [Events logged, retention] | Inability to scope and respond to incidents | [Required / Planned / Deferred] |
| Anomaly detection | [Alerting rules or vendor-provided] | Breach going undetected | [Required / Planned / Deferred] |

---

## Intentional Deviations from Standard Guidance

### Deviation 1
- **Standard guidance:** [What the BCP or spec recommends]
- **Our approach:** [What we are doing instead]
- **Reason:** [Real requirement that forces this]
- **De-risking:** [Compensating control or constraint that limits the exposure]

### Deviation 2
- **Standard guidance:** [What the BCP or spec recommends]
- **Our approach:** [What we are doing instead]
- **Reason:** [Real requirement that forces this]
- **De-risking:** [Compensating control or constraint that limits the exposure]

---

## Gaps and Accepted Risks
- [Any defense-in-depth layer deferred with explicit rationale]
- [Any threat not currently defended, with a rationale for accepting it]

---

## Key/Secret Management Plan
- **Storage:** [Where secrets live]
- **Rotation schedule:** [How often, how executed]
- **Compromise runbook:** [Pointer to runbook or inline steps]

---

## Review Date
[When this document should be re-evaluated — recommend no longer than 12 months or after any significant architecture change]
```

A good memo is readable in five minutes and contains no vague language. "We will handle security properly" is not a statement in a good memo. "Access tokens expire in 15 minutes; refresh tokens rotate on use with reuse detection triggering revocation of the entire token family" is.

---

## Pitfalls

**Pitfall 1: Buying an IdP and treating security as "handled."**
The tell: your team has no threat model for the integration layer. No one can answer "where do tokens go after issuance?" or "what happens if our redirect URI is misconfigured?" The integration of even the best managed IdP into a real application has a significant attack surface that is entirely your team's responsibility. Tokens flow into your app, get stored somewhere, get validated somewhere, get forwarded to downstream services. Every one of those steps carries risk.
Fix: after integrating any managed IdP, write out a data-flow diagram for a full authentication cycle and trace every place a token exists in memory, in a cookie, in a header, in a log. For each location, ask: who can access this? What happens if it's stolen? Then own the answers.

**Pitfall 2: Rolling your own cryptography or protocol to feel in control.**
The tell: a comment in the codebase that says something like "we implemented our own token validation because we needed more flexibility." Or a homegrown session token format that uses a custom HMAC implementation "because the library felt like overkill." Or a bespoke login flow that resembles OAuth2 but predates the team's familiarity with it.
Fix: there is no fix that doesn't involve replacing the homegrown component with a standardized, audited implementation. The cost of this is real. The cost of not doing it is a latent vulnerability with a timer attached. This is the cardinal sin of security engineering; it compounds over time as the homegrown system accumulates undocumented behavior that no one dares change.

**Pitfall 3: Single-factor authentication for high-value actions.**
The tell: an admin panel accessible with just a password. A payment flow that requires no re-authentication. A credential-change endpoint that asks only for the current password without a second factor.
Fix: enumerate your high-value actions explicitly and require step-up authentication at each. The re-authentication requirement should not be silently skippable by a long-lived session. The claim in the session or token indicating the authentication method must be checked at the action boundary, not assumed from the fact that the user is logged in.

**Pitfall 4: Long-lived, broadly-scoped tokens.**
The tell: access tokens that expire in hours or days. A single API token with admin scope used for all service-to-service communication. A "super-token" that a developer provisioned months ago that grants access to everything and has never been rotated.
Fix: default to short access token TTLs — fifteen minutes is a reasonable starting point for most use cases. Default to the narrowest scope that satisfies the use case. Audit all long-lived credentials in your system periodically; many organizations are surprised by how many "temporary" tokens are still active years later.

**Pitfall 5: Secrets and keys with no rotation plan.**
The tell: the private key that signs your JWTs was generated at initial setup and has never been changed. The client secret for your server-to-IdP integration is the one that was generated at account creation. No one on the team knows the rotation procedure, or whether the system even supports rotation without downtime.
Fix: make rotation testable and routine before you need it under pressure. Build JWKS support so that your validation layer can handle multiple active keys. Document the rotation runbook. Schedule a rotation drill. The goal is that rotating a key is a boring operational task, not an emergency operation.

**Pitfall 6: Deviating from standards by accident rather than on purpose.**
The tell: someone asks "why don't we use PKCE?" and the answer is "I wasn't sure we needed it for our use case" rather than "we evaluated it and our confidential server-side client makes it unnecessary, though we added it anyway for defense in depth." Or: your JWT validation does not check the aud claim because the developer who wrote it didn't know that was important.
Fix: treat standards as the default and deviations as requiring explicit justification. For any JWT validation, run through the required checks as a checklist: signature, alg, exp, nbf, iss, aud. For any OAuth2 integration, walk through the relevant BCP checklist. Gaps found by this process are almost always accidental rather than intentional, and they are usually easy to fix once identified.

---

## Terms Used

- **Identity provider (IdP):** A system responsible for authenticating users and issuing identity and access tokens. Can be a managed third-party service or a self-hosted system.

- **Build-vs-buy:** The architectural decision of whether to implement a capability in-house or procure it from a vendor. In identity, this is a risk-allocation decision as much as a cost decision.

- **Managed IdP:** An identity provider operated by a third-party vendor. The vendor handles protocol implementation, MFA, key management, and compliance certifications; the customer integrates via standard protocols.

- **Self-hosted:** Running an identity server on infrastructure you control. You retain full control and full responsibility.

- **Lock-in:** The degree to which switching away from a vendor is difficult due to data migration, integration changes, or protocol dependencies. Identity systems have high lock-in because user credentials and account linkages live in the IdP.

- **Defense in depth:** A security strategy that layers multiple independent controls so that the failure of any one layer does not result in a complete breach. Each layer is designed to assume the others might fail.

- **Multi-factor authentication (MFA):** Requiring proof of identity from two or more independent categories: something you know (password), something you have (device or hardware key), something you are (biometric). Mitigates credential theft by requiring multiple independent compromises.

- **Step-up authentication:** Requiring additional or stronger authentication at the moment a high-value action is attempted, even if the user has an existing authenticated session. The session remains valid at a lower assurance level; the sensitive action requires a higher assurance level.

- **Sender-constrained token:** An access token cryptographically bound to the client that requested it, so that mere possession of the token is insufficient to use it — the client must also prove possession of an associated key on each request.

- **DPoP (Demonstrating Proof of Possession):** An application-layer sender-constraining mechanism. The client generates a key pair, binds the public key to the token at issuance, and signs a proof object on every request. The resource server verifies both the token and the proof.

- **mTLS (mutual TLS):** A transport-layer sender-constraining mechanism. The client presents a certificate during the TLS handshake; the token is bound to that certificate's thumbprint. Both ends of the connection authenticate each other.

- **Device binding:** Associating authentication with a specific registered device, so that a credential stolen from one device cannot be used from another. Passkeys/FIDO2 are the current standards expression of this.

- **Least privilege:** The principle that any credential, token, or account should have only the permissions required for its specific task — no more. Applied to tokens via narrow scopes and short TTLs.

- **Key rotation:** The practice of periodically replacing cryptographic keys with new ones and retiring old ones, limiting the damage window if a key is compromised. Requires systems to support multiple active keys during a transition window.

- **Secret management:** The discipline of storing, accessing, distributing, and rotating credentials and cryptographic keys without exposing them in source code, logs, or untrusted systems.

- **Best current practice (BCP):** A category of standards documents that codify the current community consensus on how to apply a protocol securely, based on accumulated real-world experience. In the OAuth2 ecosystem, the relevant BCP documents consolidate known attacks and recommended mitigations.

- **Threat model:** A structured analysis of what assets you are protecting, who might attack them, how they might do so, and what the impact of a successful attack would be. The prerequisite to any security architecture decision.

- **Blast radius:** The scope of damage that results from a successful attack. A compromised end-user account has a smaller blast radius than a compromised admin credential or signing key.

- **Anomaly detection:** The practice of monitoring authentication and authorization events for patterns that deviate from a user's or system's normal behavior, and treating those deviations as signals of potential compromise.

---

## Going Deeper

**Read (conceptual, no specific URLs required):**
- The OAuth 2.0 Security Best Current Practice document and the OAuth 2.0 for Browser-Based Apps document are the primary references for applying OAuth2 securely. Read them not to memorize every line but to internalize the reasoning behind each recommendation — the "why" behind the mitigations is what you need to retain.
- Your managed IdP's integration security guidance. Every major provider publishes recommendations for how to integrate their system securely into your application. These are often underread by the teams that most need them.
- The FIDO Alliance's documentation on passkeys and WebAuthn for a grounded understanding of where device-binding and phishing-resistant authentication is heading.

**Practice:**
- Fill in the decision memo template for a real system you own or have worked on. Even if the system is already built, doing the retrospective is valuable — you will almost certainly find at least one gap or one accidental deviation.
- Run a tabletop exercise: given your current identity architecture, what is the attacker's path if they compromise a single end-user credential? An admin credential? The signing key? For each path, identify which defense-in-depth layer stops them and what the impact is if that layer fails.
- Audit all long-lived tokens and secrets in one of your systems. Count them, note their scopes, and check whether a rotation plan exists for each.

**Bridge — returning to rung 1 as a designer:**
You started this ladder by separating two questions: who are you, and what may you do? Every system you have built or integrated since then encodes some answer to those questions, whether you designed it deliberately or not. The master-level move is to walk back up the ladder consciously. Find each system you own. Ask: where does it authenticate? Rung 1. How does it keep that authentication alive? Rung 2. Where are the tokens stored, and what attacks does that expose? Rung 3. If it uses JWTs, is the validation complete? Rung 4. Is the strategy stateful or stateless, and is the revocation model adequate? Rung 5. Is delegated authorization done via a standard grant with proper state and redirect handling? Rung 6. Is PKCE in place for any public client? Is the id_token used for authentication rather than the access token? Rung 7. Are tokens short-lived with proper refresh rotation? Is logout real? Rung 8. Is SSO federation via a standard mechanism? Is there a BFF pattern protecting token exposure in the browser? Rung 9. And finally: is the build-vs-buy call explicit and justified? Are the defense-in-depth layers named and motivated? Are deviations from standards intentional? Rung 10.

The ladder is not a curriculum to complete and set aside. It is the design checklist you run every time you inherit a system or start a new one. The mark of a master is not that you have memorized the answers — it is that you know exactly which questions to ask, in which order, and what it means when the answer is missing.
