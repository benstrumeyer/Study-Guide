# The Architect: Org-Wide Secret Hygiene and Leak Response

> **At org scale, secret management is a public-health system**: prevention (sanitation), detection (surveillance), and a practiced outbreak plan — not a per-app afterthought bolted on when something goes wrong.

**Tier:** Master  ·  **Lesson handle:** An org-level plan: scanning wired up (pre-commit hook + push protection + history scan) on a repo, a revoke-and-rotate-first leak-response runbook, a defined rotation-and-lifetime policy and root-key custody model, and a one-page brief teaching platform-not-code to a team.

---

## Intuition

Picture a city's water system. Nobody expects every household to purify their own water. Instead, the city builds treatment plants (prevention), runs water-quality labs on a schedule (detection), and keeps a crisis response team on call with a clear protocol for when contamination is found (response). Individual residents benefit from the system without having to fully understand it. The system is what makes safety the default, not individual vigilance.

Secret management at org scale works exactly the same way. When you have one application and one developer, discipline and attention can carry you. When you have dozens of teams shipping hundreds of services, personal vigilance is the wrong control. A single developer who moves fast and doesn't think twice about a database password in a config file can expose data that belongs to every customer in the product. The risk is not distributed — it is concentrated in the weakest habits of the team with the lowest awareness.

The public-health framing sharpens what you are actually building. Sanitation means the platform makes it hard to put credentials in code in the first place — identity-based access is the default, short-lived credentials are automatic, and the secret manager is how your systems talk to each other, not .env files shared by Slack. Surveillance means you have sensors at every layer: before code enters version control, as it enters version control, against existing history, and inside your running systems. An outbreak plan means that when something leaks — and eventually something will, at any scale — you have already decided what to do in what order, and you execute that plan without hesitation, without waiting to understand what happened.

The analogy that sharpens the response piece: a leaked credential is a fire. When there is a fire in a building, you evacuate and call the fire department. You do not stand in the hallway figuring out whether the smoke is coming from the second or third floor, or whether it was an electrical fault or an unattended candle. Evacuation comes first. Investigation is for after everyone is safe. Revoking a leaked credential is the evacuation. Rotating a replacement is getting people back inside. Investigating the root cause is the fire marshal's report. In the wrong order, each of those activities is dangerous.

This lesson is the capstone. Everything in rungs one through nine — naming what a secret is, moving it out of code, understanding what a secret manager actually does, envelope encryption, workload identities, rotation, CI/CD injection, GitOps patterns — comes together here into an architecture you run across an entire organization and defend to regulators, executives, and the engineers who have to live inside it every day.

---

## What's actually happening

### Three pillars: prevention, detection, response

Every serious approach to org-wide secret hygiene eventually collapses into the same three-pillar structure. They reinforce each other but they are not interchangeable. Prevention reduces the attack surface. Detection catches what prevention missed. Response contains the damage when detection alerts. Optimizing any one pillar while ignoring another leaves the system fragile.

Organizations that invest only in prevention eventually discover they have no idea what made it through when the prevention layer had a gap — because they have no detection. Organizations that invest only in detection have a permanent backlog of alerts they cannot respond to fast enough because the prevention layer lets too many secrets in. Organizations that respond heroically every time but have never written down the runbook discover in a crisis that institutional knowledge is held by whoever is on vacation.

The architecture question is not "should we do all three?" — you should — it is "what does each pillar look like for our org, and how do we make them self-sustaining?"

---

### Prevention: platform-not-code made mandatory

The platform-not-code principle is simple to state: secrets should live in the platform infrastructure, not in code or config files that engineers write. The reason it is hard to operationalize is that writing a secret into code is the path of least resistance. It works immediately. The developer does not have to figure out how to wire up an IAM role or fetch from a secret manager. Left to their own devices, under time pressure, engineers will take the easy path.

Making prevention robust means inverting the effort gradient. The platform-backed path should be the easy path. That requires investment in a few specific areas.

Identity-based access as the default means that a new service should be able to get AWS/GCP/Azure credentials by virtue of running in the right environment, not by having a key stored somewhere. A new developer should be able to authenticate to internal services by virtue of their corporate identity, not by receiving a shared password in their onboarding packet. Achieving this requires platform work — configuring workload identity for every compute tier, federating with CI/CD providers via OIDC so pipelines can request short-lived tokens without a stored secret, and auditing every existing service to eliminate legacy credential usage over time.

The secret manager as the single source of truth means that "where does service X get its database password?" has exactly one answer: it fetches it from the secret manager at startup (or via a sidecar at runtime). There are no secondary copies floating in .env files, in a spreadsheet managed by the ops team, in a Kubernetes ConfigMap that someone created three years ago and forgot about. Achieving this requires an inventory, a migration plan, and a policy that new services must use the secret manager from day one — no exceptions without a written waiver.

Short-lived credentials as the default means that wherever a stored static credential cannot yet be eliminated (legacy systems exist; migration takes time), there is a rotation schedule enforced by automation, not by remembering. The ideal is credentials with lifetimes measured in minutes — Vault dynamic secrets, assume-role with short-duration tokens, OIDC federation tokens. The fallback for credentials that cannot be dynamic is automated rotation with an overlap window so nothing breaks at rotation time.

Driving this across teams requires more than a policy document. It requires internal tooling, documented patterns, example repositories, and engineers who understand the why enough to explain it in a code review. The crowning skill of the architect is not designing the technical system — it is getting a whole organization to hold the same instinct, so that a developer in their first week says "I'll fetch that from the secret manager" not because a linter told them to, but because they understand that code is a terrible home for a secret.

---

### Detection, layered

Prevention will never be perfect. People make mistakes; legacy systems drift; a third-party contractor checks in a key without knowing your policy. Detection is the safety net, and it needs to be layered because no single detection mechanism catches everything.

**Pre-commit hooks** are the first layer. A hook runs on the developer's machine before a commit is created. Tools in this category scan the staged diff for patterns that look like secrets — high-entropy strings, known key prefixes, credential shapes. The value is immediate feedback: the developer sees the problem before it touches version control at all. The limitation is that pre-commit hooks can be bypassed, are not installed by default on every developer's machine, and only run on machines where they are configured. They are a friction mechanism, not a security control by themselves.

**Push protection** is the second layer, and it is the more reliable one. Instead of running client-side, push protection runs server-side — the version control host (GitHub, GitLab, Bitbucket, and others offer variants of this) inspects every push before it lands in the remote repository. If a secret is detected, the push is rejected. The developer must either remove the secret and push again, or explicitly acknowledge the detection and force-push (which creates an audit event). This matters because it catches secrets that slipped past the pre-commit hook and closes the gap for developers who never configured their local toolchain. Verify your provider's current documentation for configuration details; the specifics of which patterns are detected, how false-positives are handled, and what bypass mechanisms are available change across product releases.

**History scanning** is the third layer. Even with pre-commit hooks and push protection in place, you may have secrets that entered the repository before those controls existed, or that arrived via a bypass, or that live in branches that were never merged but are still accessible. Periodic history scanning tools analyze the entire commit history of a repository — every commit, every branch, every tag — looking for credential patterns. Running this on a schedule (or continuously, on a new-commits basis) ensures that a secret that entered the repository through any path eventually surfaces. The output is a list of findings, each tied to a specific commit and file path. Triage requires human judgment — some findings will be false positives, some will be real keys that have already been rotated, and some will be live credentials that need immediate response.

**Canary tokens** are a qualitatively different detection mechanism. Instead of detecting the presence of a secret in code, a canary token detects when a secret is used. The principle is simple: you generate a credential that is valid, that points to an alerting system rather than a real resource, and that you deliberately plant in a location you want to monitor. If the credential is ever used, you get an alert. You know immediately that someone found and used a credential from that location, and you have a timestamp and enough metadata to begin an investigation.

Canary tokens are valuable for monitoring backups, old snapshots, archive repositories, or documentation. They are also useful as a test of your detection pipeline: plant a canary in a staging repo, push it, and verify that your alert fires within the expected window. If it does not, something in your detection chain is broken.

The layered model matters because attackers are not passive — they probe your defenses. A pre-commit hook alone fails if a developer bypasses it. Push protection alone fails if the provider's detection patterns don't match the credential format your system uses. History scanning alone is reactive rather than preventive. Canary tokens alone tell you a secret was used but not how it left the system. Together, these layers make it very difficult for a secret to leak without generating a signal somewhere.

---

### Response runbook: one hard rule

The most important sentence in a leak response runbook is the first one, and it should be unambiguous: **a credential that may have leaked is compromised — revoke and rotate first, investigate second.**

The rationale for this ordering is the asymmetry of cost. The cost of rotating a credential that turned out not to be compromised is, in most systems, a few minutes of downtime risk (mitigated by an overlap window) and some engineering time. The cost of hesitating to rotate a credential that actually was compromised is a breach — unauthorized access to whatever the credential protected, for however long the attacker used it before you acted. Those costs are not in the same order of magnitude. The decision calculus is not even close.

In practice, the temptation to investigate first is strong. The developer who receives an alert wants to understand whether the finding is a false positive before triggering an incident. The on-call engineer who gets paged at 2am wants to confirm the finding is real before waking up their manager. The security team wants to understand the scope of exposure before pulling a trigger that might be unnecessary. All of these impulses are reasonable, and all of them are wrong in the acute phase.

The practical resolution is a runbook that separates the phases clearly. In the first phase — call it the acute phase — the single allowed activity is containment: identify the credential, revoke it, issue a rotation, verify the rotation is live. This phase should be executable in under fifteen minutes for any credential your organization holds. If it takes longer, that is a finding: your rotation procedures are too slow or too manual. In the second phase — the investigation phase — you determine how the credential left your control, what it was used for while it was potentially compromised, and what systemic changes prevent recurrence.

```mermaid
flowchart TD
    A[Leak alert fires] --> B{"Confirmed live credential?"}
    B -->|No, false positive| C[Close alert, document reason]
    B -->|Yes| D[Revoke credential]
    D --> E[Issue rotation, verify replacement live]
    E --> F[Notify security team and owner]
    F --> G[Pull audit log, assess blast radius]
    G --> H{"Evidence of exploitation?"}
    H -->|Yes| I[Escalate to incident commander]
    H -->|No| J[Continue root cause analysis]
    I --> J
    J --> K[Document and remediate]
```

*Containment (revoke, rotate) happens before investigation at every branch — the order is the control, not the diagram.*

A complete response runbook covers:

1. **Triage**: Is this a confirmed leak or a detection hit that needs verification? Verification should take no more than five minutes. A credential found in a public commit is confirmed. A high-entropy string in an internal repository may need a human to confirm it is a live credential versus a test value.

2. **Escalation**: Who needs to know? The on-call engineer, the credential owner, the security team, and potentially legal or compliance — the escalation path should be documented and should not require anyone to figure it out in the middle of an incident.

3. **Revocation**: How do you disable this credential? Every class of credential in your inventory should have a documented revocation procedure. This is an argument for keeping the inventory current: you cannot execute a revocation procedure for a credential type you didn't know you had.

4. **Rotation**: How do you issue a replacement and get running services using it? This is where your rotation automation pays off. If rotation is a three-click operation in your secret manager with an overlap window that prevents downtime, you will do it without hesitation. If it requires coordinating five teams and redeploying twelve services manually, you will hesitate.

5. **Blast-radius assessment**: What did this credential have access to, and what evidence is there of unauthorized use? Review the audit log for the credential. If the credential was used outside of your expected access pattern — wrong source IP, wrong time, unexpected resource access — that is evidence of exploitation and escalates the incident.

6. **Root cause and remediation**: How did the credential leave your control? Was it a commit, a log statement, a build artifact, a screenshot, an employee offboarding failure? The root cause determines the systemic fix.

7. **Post-incident review**: What does the runbook need to say differently next time? Did anything in the response take longer than it should have? Were any steps missing?

The runbook should live somewhere that is accessible during an incident — not behind the authentication system the leaked credential may have protected. A printed copy in a physical location is not overkill for the most sensitive credentials.

---

### Policy substrate: rotation and lifetime strategy

Incident response is ad hoc without a policy underneath it. The policy answers three questions for every class of credential in your org: what type is it, how long can it live, and who owns rotation?

**Credential classes and their lifetime strategies:**

Dynamic credentials (Vault dynamic secrets, OIDC federation tokens, assume-role with short-duration sessions) should have lifetimes measured in minutes to hours. Their rotation is implicit — they expire and are re-issued by the system. There is no manual rotation procedure because there is nothing to rotate; the credential simply stops working at expiry and a new one is issued on the next request. This is the target state for every credential your org holds, where technically feasible.

Rotated-static credentials are credentials that are long-lived enough to require a stored copy (service account keys, API keys for third-party services without OIDC support, database passwords for systems that do not support IAM authentication) but that can be replaced on a schedule. The policy should define the maximum lifetime for each subtype — a reasonable baseline is ninety days, though the right answer depends on the sensitivity of what the credential protects and the cost of rotation. Rotation should be automated wherever possible; manual rotation is a procedure that depends on someone remembering to run it.

Emergency-rotation credentials are credentials for systems where rotation is difficult or slow — a key embedded in hardware, a master key that cannot be easily replaced, a credential whose rotation requires coordinated downtime. These require a specific plan: a documented procedure, a tested runbook, and potentially a pre-staged replacement that can be activated quickly.

The policy should also address what happens when a credential's owner (a human or a team) changes. Offboarding an employee who was the sole holder of a credential is an incident waiting to happen without a policy that requires transferring or rotating before offboarding is complete.

---

### Root-key custody: break-glass and separation of duties

Everything in your secret management system ultimately depends on a root of trust — the master key in your KMS, the root token for your Vault cluster, the recovery keys for your HSM. These credentials are simultaneously the most important things in your system and the ones that are hardest to use safely.

**Separation of duties** means that no single person should be able to both access a root credential and use it to exfiltrate data undetected. In practice, this means requiring multiple people to authorize any operation involving root-level credentials — M-of-N authorization, sometimes called threshold authorization or Shamir Secret Sharing in the Vault context. If accessing the root key requires three of five key holders to contribute their fragment, a single compromised employee cannot unilaterally access it.

**Break-glass procedures** address the scenario where normal access controls have failed and you need to get into a system urgently — a KMS outage that has made all your encrypted secrets inaccessible, a Vault cluster that is sealed and the unseal keys are held by people who are unreachable. A break-glass procedure is a documented, authorized path to emergency access that bypasses the normal controls. It should be used rarely, should generate a strong audit trail, and should trigger an automatic post-use review. The existence of a break-glass procedure is what prevents an org from being locked out of its own systems during a disaster.

Break-glass credentials should be stored physically, not digitally. A sealed envelope in a physically secured location, requiring multiple people to open, with a tamper-evident seal that makes unauthorized access visible — this is not paranoia for most organizations; it is the last line of defense when digital systems have failed.

**Backup and recovery** for root keys is the question that keeps architects up at night. You need your backup to be secure enough that it cannot be accessed by an attacker, available enough that it can be retrieved when you need it, and durable enough that it will still exist and be readable years from now. The standard approach is to distribute encrypted key fragments to trusted custodians, with a documented recovery procedure that has been tested. "Tested" means you have actually retrieved and used a backup fragment in a drill — not just that the fragments were created and filed somewhere.

The question of who the custodians are is not a technical question. It is a governance question: who does the organization trust enough to hold a fragment of its root key? The answer typically involves executives, board members, or trusted third parties who are not members of the engineering team — people who are unlikely to be socially engineered by the same attack that might target a developer.

---

### Audit and compliance

A well-run secret management system is largely self-documenting for compliance purposes. Every secret in your inventory is in the secret manager, with an access policy, with an audit log that records every fetch and rotation. You can answer questions like "who accessed this credential in the last thirty days?" and "when was this credential last rotated?" without scrambling.

The gap between "we have an audit log" and "we can demonstrate compliance" is smaller than most organizations expect if the system was built correctly, and larger than most expect if it was built with audit as an afterthought. Audit should be a byproduct of good secret management, not an additional control layer you add before a review.

Where regulators or auditors ask for evidence, the secret manager's own logs are usually sufficient: access logs showing least-privilege access, rotation logs showing credentials are rotated within policy, inventory showing no credentials exist outside the managed system. The work to produce that evidence during an audit is mostly the work of exporting and formatting data that already exists, not the work of going out and collecting it.

```json
{
  "timestamp": "2026-03-14T02:17:41Z",
  "identity": "arn:aws:iam::123456789012:role/payments-api-prod",
  "action": "GetSecretValue",
  "resource": "prod/db/credentials",
  "sourceIp": "10.4.12.9",
  "result": "Allowed"
}
```

The caution here is in the word "usually." Compliance requirements vary by industry, jurisdiction, and certification type. Verify against the specific standard you are targeting — PCI-DSS, SOC 2, ISO 27001, HIPAA, FedRAMP — and against its current revision, not a summary you read somewhere. Standards change. Interpretations vary. The evidence format that satisfied one auditor may not satisfy another. This is exactly the kind of area where remembered behavior can diverge from current reality.

---

### Knowing where knowledge expires

This point deserves its own section because it is the most commonly violated practice among architects who have been doing this for a while. The tools in this space evolve faster than practitioner knowledge.

A detection pattern that reliably identified AWS keys two years ago may have been superseded by AWS's own credential format changes. A push protection feature that required a specific configuration last year may be enabled by default today. A Vault authentication method you relied on may have been deprecated in a recent release. A scanning tool's false positive rate may have changed dramatically with a model update.

The rule is: before making an org-level architectural decision that depends on a specific tool behavior, verify that behavior against the tool's current documentation. Not a blog post. Not a conference talk. Not memory. The vendor's own documentation, at the version you are running. This discipline is especially important when advising other teams — when you say "the scanner will catch X" with confidence, teams will not verify it themselves. If you were wrong, you will not find out until X is in production.

This lesson intentionally does not cite specific version numbers, specific API parameters, or specific scanner detection rates — because any of those could have changed between when this was written and when you are reading it. The structural principles here (detect early, revoke fast, separate duties, test recovery) are stable. The implementation details are not. Treat the principles as durable; verify the details every time.

---

### Teaching the ladder

The architecture described in this lesson does not run itself. It runs on the habits and instincts of the engineers who build and operate your systems. That makes teaching the most important long-term control.

The crowning skill of an architect at this level is not designing the perfect technical system. It is making the principles so clearly understood across the organization that the system runs correctly even without the architect in the room. When a developer on a team you have never worked with reaches for a Kubernetes Secret backed by External Secrets rather than hardcoding a password, and they do it not because a linter blocked them but because they understood why — that is the system working at full depth.

Teaching the ladder means making rung one — "what a secret is and why code is the wrong place for it" — obvious to everyone at every level. It means making the later rungs accessible to senior engineers and leads who need to understand the tradeoffs, not just follow the rules. It means creating internal documentation, recorded onboarding content, code review checklists, and architectural patterns that carry the knowledge without requiring you to personally explain it each time.

The one-page brief described in the artifact section is one tool for this. It is designed to communicate the core of the platform-not-code principle to a team that does not yet understand it — why the policy exists, what they need to do differently, and what help is available to do it. A single page is not accidental: if you cannot explain it in a page, the explanation is not yet clear enough.

---

## The workflow (copy this)

Follow these four tracks to build the org-level plan. They do not have to happen in order, but each must be complete.

**Track 1: Wire up detection on a repository**

1. Install a pre-commit hook framework (commonly used ones include pre-commit as a framework; confirm current tooling against current documentation for your organization) and configure a secrets-scanning hook across the codebase. Test it by staging a fake credential pattern and verifying the hook fires.
2. Enable push protection at the version control provider level. Read the provider's current documentation to understand which credential types are detected by default and which require configuration. Test it by creating a branch with a mock credential, attempting to push, and verifying the push is rejected.
3. Run a one-time history scan against the repository's full commit history. Triage every finding: false positive, already-rotated, or live and requiring immediate response. Document the triage decisions.
4. Set up periodic history scanning on a schedule — weekly or on every merge to main, depending on the repository's sensitivity and velocity.
5. Identify one or two locations in your systems (a backup, a staging config, an archive) worth monitoring with canary tokens. Generate tokens (verify current tooling options against documentation), plant them, and test that an alert fires if the token is used.

**Track 2: Write the response runbook**

1. List every credential class your org holds. For each class, document: where it lives, who owns it, how to revoke it, how to rotate it, what it protects, and what the audit log looks like.
2. Write the runbook with explicit phases: triage, escalation, revocation, rotation, blast-radius assessment, root cause, post-incident review. Include contact names (or roles) and time targets for each phase.
3. Identify the runbook's access point during a crisis. Ensure it is reachable when your normal systems are unavailable.
4. Run a tabletop drill: present a fictional leak scenario to the team and walk through the runbook. Note every point of confusion, missing information, or step that would take longer than targeted. Update the runbook.

**Track 3: Define the rotation and lifetime policy**

1. Categorize every credential class as dynamic, rotated-static, or emergency-rotation.
2. For each rotated-static class, define the maximum lifetime. Document the owner and the automation (or manual procedure) for rotation.
3. For each emergency-rotation class, document the rotation procedure and verify it has been tested recently.
4. Define what happens to credentials at offboarding (for human-owned credentials) and at service retirement (for service-owned credentials).
5. Review the policy with the security and compliance teams and get formal approval. The policy is not a living document in the sense that it can be changed informally — any change should go through the same approval process.

**Track 4: Define the custody model and write the teaching brief**

1. Identify every root-level credential in your system (KMS master keys, Vault root tokens, HSM recovery keys).
2. For each, define the custodians (M-of-N), the break-glass procedure, the backup location and format, and the recovery test schedule.
3. Test at least one root-level recovery procedure end to end. Document the result.
4. Write the one-page teaching brief. Structure: what problem we are solving (one paragraph), what the platform-not-code principle means for daily work (one paragraph), what changed and what help is available (one paragraph), three bullet points of "do this, not that." Review with a developer who has not seen it before and verify they understand the core message without additional explanation.

---

## Produce the artifact

```
# Org Secret Management Plan
# [Organization Name] — [Date] — Owner: [Security/Platform Team]

## 1. Detection Layers

| Layer             | Mechanism                          | Coverage                          | Status   |
|-------------------|------------------------------------|-----------------------------------|----------|
| Pre-commit        | Secrets-scanning hook, local       | Staged diffs, developer machines  | [ ] Done |
| Push protection   | Provider-level, server-side block  | All pushes to remote              | [ ] Done |
| History scan      | Periodic full-repo history scan    | All commits, all branches         | [ ] Done |
| Canary tokens     | Token-in-sensitive-location alerts | Backups, archives, staging config | [ ] Done |

Scan schedule: [e.g., history scan weekly on main; push protection continuous]
Alert routing: [where detection alerts go, who is paged]

---

## 2. Leak Response Runbook

### Hard rule: REVOKE AND ROTATE FIRST. Investigate second.

**Phase 1 — Acute (target: under 15 minutes)**
1. Confirm the finding is a live credential (not a false positive, not already rotated).
   - If false positive: close the alert, document the reason.
   - If live: proceed immediately.
2. Identify the credential: class, owner, what it protects.
3. Revoke the credential using the class-specific procedure (see Section 4).
4. Issue a rotation, verify replacement is live (see Section 4).
5. Notify: [security team contact], [credential owner], [on-call lead].

**Phase 2 — Assessment (within 24 hours)**
6. Pull the audit log for the credential. Note the last authorized use.
7. Identify any access events outside expected pattern (time, source, resource).
8. If evidence of exploitation: escalate to [incident commander], notify [legal/compliance].
9. Assess blast radius: what data or systems were accessible via this credential.

**Phase 3 — Root Cause and Remediation (within 72 hours)**
10. Determine how the credential left the system (commit, log, build artifact, insider, other).
11. Implement the systemic fix (add scanner rule, fix logging config, update onboarding).
12. Document the incident and remediation in [incident tracking system].

**Phase 4 — Post-Incident Review**
13. Run a blameless review. Was the runbook accurate? Were time targets met?
14. Update this runbook with findings.

---

## 3. Rotation and Lifetime Policy

| Credential Class           | Type              | Max Lifetime     | Rotation Owner     | Automation       |
|----------------------------|-------------------|------------------|--------------------|------------------|
| OIDC federation tokens     | Dynamic           | Minutes–Hours    | Platform (implicit)| N/A — auto-expiry|
| Cloud IAM assume-role      | Dynamic           | [org-defined]    | Platform (implicit)| N/A — auto-expiry|
| Database passwords (IAM)   | Dynamic           | [org-defined]    | Platform (implicit)| N/A — auto-expiry|
| API keys (third-party SaaS)| Rotated-static    | 90 days          | [Team/service owner]| [Automation tool]|
| Service account keys       | Rotated-static    | 90 days          | [Team/service owner]| [Automation tool]|
| TLS/mTLS certificates      | Rotated-static    | [per cert type]  | [Platform team]    | [Automation tool]|
| Signing keys               | Emergency-rotation| [defined per use]| [Security team]    | Manual + runbook |

Offboarding policy: all human-owned credentials rotated or transferred before offboarding completes.
Service retirement policy: all service credentials revoked within [N] days of service decommission.

---

## 4. Credential Revocation and Rotation Quick Reference

| Credential Class  | Revoke Procedure            | Rotation Procedure          | Overlap Window |
|-------------------|-----------------------------|-----------------------------|----------------|
| [Class 1]         | [Steps or link to runbook]  | [Steps or link to runbook]  | [Yes/No, length]|
| [Class 2]         | ...                         | ...                         | ...            |

---

## 5. Root-Key Custody Model

| Root Credential       | Custodians (M-of-N)       | Break-Glass Procedure         | Backup Location         | Recovery Test Date |
|-----------------------|---------------------------|-------------------------------|-------------------------|--------------------|
| KMS master key        | [N custodians, M required]| [Procedure link]              | [Physical location]     | [Last tested]      |
| Vault root token      | [N custodians, M required]| [Procedure link]              | [Physical location]     | [Last tested]      |
| HSM recovery keys     | [N custodians, M required]| [Procedure link]              | [Physical location]     | [Last tested]      |

Separation of duties: no single person may both access and deploy any root credential without a second approver.
Break-glass usage triggers: immediate post-use review, audit entry, and notification to [security officer].

---

## 6. Teaching Brief (Platform-Not-Code)

**The problem we are solving**

When a credential lives in code — in a .env file, a config, a hardcoded string, a build argument — it travels everywhere that code goes. It is in git history, in build artifacts, in backups, in pull requests, in developer laptops. It can leak through paths that have nothing to do with the credential's intended use. A single leaked database password can expose every customer record. The problem is not careless developers; it is that code is the wrong container for a secret.

**What platform-not-code means for daily work**

Secrets live in the secret manager, fetched at runtime. Services authenticate to each other and to cloud resources using workload identity — the platform infrastructure asserts "this is service X running in environment Y" and that assertion is trusted, without a stored key. For third-party integrations that cannot yet use workload identity, credentials are stored in the secret manager and rotated on a defined schedule. There are no credentials in code, in config files committed to repositories, in container images, or in build logs.

**What changed and what help is available**

[Describe specific changes to tooling, default templates, or onboarding procedures. Identify the team or person who answers questions.]

**Do this, not that**

- Fetch secrets from [secret manager name] at runtime — do not hardcode, do not copy into config files.
- Use [workload identity mechanism] for service-to-service calls — do not create and share service account keys.
- If you see a credential in code during a review, flag it — do not merge it and plan to fix it later.
```

---

## Pitfalls

**Pitfall 1: Scanning without push protection**

The tell: your detection setup includes history scanning and pre-commit hooks, but no server-side push protection. A developer bypasses or never installs the pre-commit hook. The secret lands in the remote repository. History scanning will eventually find it — but "eventually" might be next week's scan run, while the credential is live and potentially indexed by automated scanners that crawl public repositories or that an attacker runs against your organization.

Fix: treat push protection as the core control, not pre-commit hooks. Pre-commit is a developer-experience improvement (faster feedback) but not the security boundary. The security boundary is server-side, where you control the environment.

**Pitfall 2: Investigating before revoking**

The tell: an alert fires indicating a possible credential leak. The team's first instinct is to determine whether the alert is real before taking action. Several hours pass while the finding is analyzed. During those hours, if the credential was actually compromised, an attacker with access is doing work.

Fix: write the runbook with Phase 1 being purely about revocation and rotation, and make the time target explicit. Fifteen minutes from alert to rotation is achievable for most credential types with modern secret managers. If it is not achievable, the rotation procedure needs to be improved. Triage is about whether to execute Phase 1, not about delaying it.

**Pitfall 3: No break-glass procedure so rotation cannot happen in a crisis**

The tell: an incident requires rotating the database password for a critical system. The rotation requires access to the KMS master key to decrypt the current secret. The two people authorized to access the master key are unreachable (traveling, sick, asleep in a different timezone). The incident stalls.

Fix: design break-glass procedures before you need them, test them, and include them in the runbook. The test does not have to be against production — a staging replica of the custody model is sufficient to verify the procedure works. If the test reveals the break-glass takes four hours, that is a finding that needs to be addressed before a real incident.

**Pitfall 4: One person holding all root-key custody**

The tell: the security architect or CTO is the only person who knows the Vault unseal key, the KMS root key, or the break-glass credentials. This feels like security through concentration — fewer people means fewer attack surfaces. In practice, it creates a single point of failure: that person's absence, incapacitation, or compromise means the org either cannot access its own root credentials or must create a new root of trust from scratch.

Fix: implement M-of-N custody with a minimum of three custodians for any root credential, spread across people who are not organizationally proximate (so a single social engineering campaign or a single team being unavailable cannot block the quorum). Document who the custodians are outside the system they protect.

**Pitfall 5: Treating compliance as the goal rather than the byproduct**

The tell: the team builds the secret management system by reverse-engineering what an auditor will ask for, rather than by building what actually protects the organization. The result is a system with excellent documentation and audit trails for the credential types auditors look for, and a collection of undocumented credentials in places auditors don't check. The org passes the audit and has a false sense of security.

Fix: design for actual security first. Ask "where could a credential leak?" not "what will the auditor ask about?" A complete inventory, enforced platform-not-code, and working detection and response will satisfy most compliance requirements as a byproduct, because compliance requirements are (mostly) a codification of good practice. The inverse is not true: building for compliance does not produce actual security.

**Pitfall 6: Assuming a tool's behavior is fixed without checking docs**

The tell: an architect says confidently "push protection catches AWS access keys automatically" — and they're right, as of the product version they were using two years ago. What they don't know is that the provider has changed their detection scope, or modified the bypass mechanism, or altered the configuration required for certain credential types. The team trusts the architecture without verifying it, and a gap exists.

Fix: verify current tool behavior against current vendor documentation before relying on it in an architectural decision. This is especially important for detection coverage (what patterns are detected), bypass mechanics (how can push protection be overridden, and what audit trail does that create), and secret manager integration points (API shapes, SDK versions, authentication flows). These change. Your memory does not update automatically.

---

## Terms used

- **Audit log**: A timestamped, append-only record of operations on a system — in the context of secret management, recording who fetched, created, or rotated a secret and when.

- **Audit trail**: The broader evidence chain that demonstrates a system has been operating within policy — typically built from audit logs across multiple systems.

- **Blast radius**: The scope of damage from a compromise — what systems, data, or users are accessible via the compromised credential.

- **Break-glass**: An emergency access procedure that bypasses normal authorization controls, used when normal controls have failed. Should generate a strong audit event and trigger immediate review.

- **Canary token**: A credential or token that points to an alerting system rather than a real resource; its use signals that someone found and used it, enabling detection of unauthorized access.

- **Compliance**: Demonstrable adherence to a regulatory or certification standard. In well-run systems, it is a byproduct of good security practice rather than a separate effort.

- **Dynamic secret**: A credential generated on demand with a defined expiration, typically by a secret manager or identity platform. No stored copy exists; the credential simply expires and a new one is issued for the next request.

- **History scanning**: Analysis of a version control repository's full commit history to find credentials that may have been introduced at any point — not just recent commits.

- **Incident runbook**: A documented, step-by-step procedure for responding to a specific class of security incident. In the context of secret leaks, it defines the sequence from detection through revocation, rotation, investigation, and remediation.

- **Leak detection**: The set of mechanisms — pre-commit hooks, push protection, history scanning, canary tokens — that identify when a secret has left or may have left its intended container.

- **Platform-not-code principle**: The design principle that secrets belong in platform infrastructure (secret managers, identity systems) rather than in code, config files, or build artifacts that developers write and commit.

- **Pre-commit hook**: A script that runs on a developer's machine before a commit is finalized, allowing automatic checks (including secret scanning) before code enters version control.

- **Push protection**: A server-side control, enforced by the version control host, that inspects each push for credential patterns and rejects pushes that contain detected secrets.

- **Revocation**: The act of immediately invalidating a credential so it can no longer be used to authenticate. The first action in a leak response, taken before investigation.

- **Root-key custody**: The governance model for who holds access to the master cryptographic keys that the entire secret management system depends on — including how many custodians are required, how access is granted in a break-glass scenario, and how the keys are backed up and recovered.

- **Rotation**: Replacing a credential with a new one and retiring the old one, typically via an overlap window that allows both credentials to be valid briefly so no service is interrupted.

- **Secret scanning**: The practice of analyzing code, commit history, or build artifacts for patterns that look like credentials — high-entropy strings, known key prefixes, or credential formats.

- **Separation of duties**: The control that requires more than one person to authorize a sensitive operation, preventing any individual from unilaterally performing an action they could use for malicious purposes.

---

## Going deeper

**Read:**
The current documentation for your organization's version control provider on push protection configuration — specifically which credential types are detected by default, which require configuration, and how bypass events are handled. This information changes across product versions and is the kind of thing that should be verified, not remembered.

The current documentation for your secret manager on audit log formats and export options. Before an audit, know what fields the log contains, how long logs are retained by default, and what is required to extend retention or export to a long-term store.

NIST SP 800-57 (Key Management Recommendations) for a durable framework on key lifecycle concepts. NIST publications are stable and authoritative; they do not change as frequently as vendor tooling.

**Practice:**
Run a tabletop drill against the runbook you wrote. Assign roles, present a realistic scenario (a developer pushes a working AWS key to a private repository; the alert fires twenty minutes later), and walk through every step. Clock each phase. Document what broke.

Plant a canary token in a location you consider sensitive (a backup, a staging config). Set a reminder to verify the alert mechanism is still functioning in thirty days.

Run a history scan against a repository that predates your push protection setup. Triage every finding. If you find a live credential, execute the runbook — it is better to find this in a practice context than during an actual incident.

**Bridge back to rung 1:**
This lesson is the top of the ladder. The principle at rung one — a secret is a piece of information that confers power, and code is the wrong place for it because it travels — is still the foundation of everything here. At rung one, you protect one application by moving one password out of one file. At rung ten, you protect an organization by making that move the default, by detecting failures automatically, by responding to breaches before they compound, and by teaching enough engineers to understand why that the system outlasts any single person's attention.

The ladder is not a sequence you walk once. It is a set of levels at which your organization operates simultaneously. Rung ten architects need rungs one through nine to function in the teams they serve. The crowning skill is not knowing everything at the top; it is knowing enough of the whole ladder to teach any rung to anyone, and to build a system in which that knowledge propagates on its own.
