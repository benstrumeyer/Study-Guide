# L09 — SOC 2 / ISO 27001 — Building Auditable Systems

> **The audit problem**: anyone can claim their system is secure — SOC 2 and ISO 27001 are the frameworks for proving it to a third party, and building auditability in from the start costs a fraction of retrofitting it under audit pressure.

**Tier:** Advanced · **Lesson handle:** A controls matrix for one service — each control mapped to evidence source, evidence format, and whether collection is automated.

---

## Intuition

An enterprise pharma company wants to use a research panel platform for a clinical survey panel. Their legal team sends a security questionnaire: 200 questions about encryption standards, access control, change management, incident response, penetration testing, vendor management, employee background checks, and audit logging. Their procurement team says: "Do you have a SOC 2 Type II report?"

The panel company doesn't. They spent six months building the platform, during which time: production access is shared among all engineers via a root AWS key stored in a Slack channel, database backups are enabled but never tested, there are no alerts on unusual data access patterns, change deployments have no change-management records, and the only incident response plan is "figure it out when it happens."

Preparing a SOC 2 Type II report now will take twelve to eighteen months and require retroactive evidence collection that mostly reveals gaps. The pharma deal is lost. Two other enterprise deals in the pipeline are also at risk.

The same engineering investment, made six months earlier, would have produced a system that was ready to audit. The controls are not exotic — they are basic operational hygiene applied systematically.

---

## What's Actually Happening

### SOC 2 vs. ISO 27001: what each is

**SOC 2** is a report, not a certification. An independent CPA firm examines your controls and issues a report. Type I: controls are suitably designed at a point in time. Type II: controls operated effectively over a period (typically 6–12 months). Enterprise customers want Type II; Type I is a stepping stone. SOC 2 is defined around five Trust Service Criteria:

1. **Security (CC)**: the common criteria, required in all SOC 2 reports. Covers logical and physical access controls, risk assessment, change management, incident response.
2. **Availability (A)**: system availability meets commitments. Relevant for SLAs.
3. **Processing Integrity (PI)**: system processing is complete, valid, accurate, timely, and authorized. Relevant for financial or research data.
4. **Confidentiality (C)**: information designated as confidential is protected. Relevant for non-personal confidential data (trade secrets, research data).
5. **Privacy (P)**: personal information is collected, used, retained, disclosed, and disposed of in conformity with commitments. The privacy criterion maps to GDPR/CCPA obligations.

For most SaaS companies pursuing their first SOC 2, the scope is Security + possibly Availability and Confidentiality. Privacy is added when it is a selling point or customer requirement.

**ISO 27001** is a certifiable standard for an Information Security Management System (ISMS). A certification body audits your ISMS against the standard and issues a certificate (valid for 3 years with annual surveillance audits). ISO 27001 is broader than SOC 2 — it covers the management system around security, not just the controls. It is more common in Europe and in government/public sector contexts. Annex A of ISO 27001:2022 contains 93 controls across four themes (organizational, people, physical, technological).

For a US-focused company selling to enterprise: SOC 2 Type II is the standard ask. For European enterprise customers: ISO 27001 is often preferred. Many companies pursue both.

```mermaid
flowchart TD
    A["Where is your enterprise customer base?"] -->|"US-focused"| B["SOC 2 Type II"]
    A -->|"European enterprise"| C["ISO 27001"]
    A -->|"Both regions matter"| D["Pursue both"]
```
*Which framework to pursue depends on where the enterprise customers are.*

### The Security criterion's Common Criteria (CC) in engineering terms

The CC are organized around: control environment, communication, risk assessment, monitoring, logical and physical access, system operations, change management, and risk mitigation.

The engineering controls that map to CC and that an auditor will look for evidence of:

**Access control:**
- Unique accounts per person (no shared root accounts).
- Production access requires MFA.
- Least-privilege: engineers have read access; writes require elevation; root/admin access is rarely used and reviewed.
- Offboarding: when an employee leaves, access is revoked within 24 hours (or better: automated via an identity provider).
- Periodic access reviews: quarterly or semi-annual review of who has access to what, with documented approval.

**Change management:**
- All production changes go through version control and a documented deployment process.
- No manual (undocumented) changes to production.
- Change records exist for every deployment: what changed, who approved, when deployed.
- Rollback process exists and is tested.

**Incident response:**
- A written incident response plan that includes: detection, classification, escalation, containment, remediation, post-mortem.
- At least annual tabletop exercise or drill.
- Incidents are logged with timeline, severity, and resolution.

**Encryption:**
- Data at rest: encrypted using AES-128 or AES-256 (AES-256 is the usual standard).
- Data in transit: TLS 1.2 or higher; no plaintext transmission of personal data.
- Key management: encryption keys are managed separately from data; rotation is automated and documented.

**Logging and monitoring:**
- Audit logs for: production access, administrative actions, authentication events (especially failed), data access by service accounts.
- Logs are retained for the required period (12 months is the typical SOC 2 standard).
- Alerts on anomalous patterns: unusual data volumes, off-hours access, failed authentication attempts.
- Logs are tamper-evident and not accessible to the subjects being audited.

**Vendor management:**
- Vendor risk assessments before engaging new vendors with access to personal data.
- DPAs and security contracts in place.
- Periodic vendor review.

**Vulnerability management:**
- Dependency scanning in the build pipeline.
- Regular penetration testing (annually at minimum).
- CVE monitoring and patch management process with defined SLAs by severity.
- Secrets scanning to prevent credentials in source code.

### Building for auditability, not for the audit

The difference between a compliant system and an auditable system: a compliant system does the right things; an auditable system produces evidence automatically that it is doing the right things.

A compliance failure that auditors commonly find: "We review access quarterly" — but the only evidence is someone's memory that a meeting happened. An auditable system: access reviews are ticketed, the output (the approved list) is stored with a timestamp, and the change (removing someone's access) generates a log entry. The auditor can verify the review happened, what was found, and what was done about it.

Building for auditability means: before implementing any control, ask "how will we prove this is operating?" and design the evidence collection as part of the control implementation.

```mermaid
flowchart TD
    R["Quarterly access review happens"] --> M{"How is it recorded?"}
    M -->|"Someone remembers a meeting happened"| F["No evidence artifact<br/>Audit exception"]
    M -->|"Ticketed, approved list stored with timestamp,<br/>removals generate a log entry"| P["Auditor can verify it happened<br/>Passes"]
```
*The control is the same either way — only the evidence trail decides whether the audit passes.*

Tools that generate audit-ready evidence automatically:
- **AWS CloudTrail / GCP Cloud Audit Logs / Azure Activity Log**: every API call to the cloud provider, immutable, retained automatically.
- **Terraform / IaC**: infrastructure changes are in version control; every change is traceable to a PR, a CI/CD run, and a deployment record.
- **GitHub/GitLab audit logs**: who committed what, which PRs were approved, who merged.
- **Okta / Auth0 audit logs**: authentication events, MFA use, user provisioning and deprovisioning.
- **Vault (HashiCorp) audit log**: every secret access, every rotation, every policy change.

### The evidence collection problem

For SOC 2 Type II, the auditor will request evidence for each control over the audit period. Common evidence requests:

- "Provide a list of all users with production access as of [date] and the approval record for each."
- "Provide change-management records for all production deployments in the audit period."
- "Provide evidence of the quarterly access review, including the list reviewed and any changes made."
- "Provide the incident log for the audit period."
- "Provide evidence that encryption is enabled on all databases."
- "Provide a sample of onboarding/offboarding records showing access provisioning/deprovisioning."

If the evidence is not already collected automatically, each request requires manual extraction, which takes days and is error-prone. If the evidence is in version control, cloud logs, and ticketing systems, each request is a matter of querying the right system.

---

## The Workflow

**Step 1: Define your scope.**
Which Trust Service Criteria will your SOC 2 cover? For most companies starting out: Security only. Which systems are in scope? Define the system boundary clearly.

**Step 2: Map controls to the common criteria.**
For each CC criterion, identify: what is the control, who is responsible, what is the evidence that it operates?

**Step 3: Identify evidence gaps.**
For each control: is evidence currently being collected automatically? If not, implement the evidence collection (logging, ticketing templates, IaC, etc.).

**Step 4: Implement and document the controls.**
For each control not yet implemented: build it, document it in your security policies, and implement the evidence collection.

**Step 5: Run for the observation period.**
SOC 2 Type II typically requires a minimum 6-month observation period. During this time, controls must operate as documented and evidence must be collected.

**Step 6: Engage an auditor.**
Select a SOC 2 audit firm. Provide evidence packages organized by control. Respond to findings (exceptions) during the audit. Receive the report.

```mermaid
flowchart TD
    S1["1. Define scope<br/>(TSC + system boundary)"] --> S2["2. Map controls to CC"]
    S2 --> S3["3. Identify evidence gaps"]
    S3 --> S4["4. Implement controls + document"]
    S4 --> S5["5. Run observation period<br/>(6+ months)"]
    S5 --> S6["6. Engage an auditor"]
```
*Steps 3 and 4 repeat per control; the observation period only starts once controls are actually operating.*

---

## Produce the Artifact

A controls matrix:

```markdown
## Controls Matrix: [Service Name]

| Control area | Specific control | Evidence source | Evidence format | Automated? | Current gap? |
|---|---|---|---|---|---|
| Logical access | Unique accounts per engineer | Okta user list | Export from Okta admin | Partial | Check service accounts |
| Logical access | MFA required for production | Okta policy report | Policy screenshot + enforcement log | Yes | None |
| Logical access | Quarterly access review | Jira ticket + approval | Ticket with output list attached | No — manual | Needs template |
| Logical access | Offboarding within 24h | Okta deprovisioning log | Log showing account disabled | Partial | IAM AWS not linked to Okta |
| Change management | All prod changes via PR | GitHub PR log | PR history with reviewer + merge time | Yes | None |
| Change management | Change records for deployments | GitHub Actions + Jira | CI/CD run logs linked to ticket | Partial | Manual changes possible |
| Incident response | Written IR plan | Confluence | Policy doc + last-reviewed date | No | Last reviewed 18 months ago |
| Encryption | AES-256 at rest | AWS RDS settings | AWS CLI output / Terraform state | Yes | Check S3 buckets |
| Encryption | TLS 1.2+ in transit | ALB listener config | Terraform config | Yes | None |
| Logging | Audit log for prod access | AWS CloudTrail | CloudTrail log archive | Yes | Retention period check |
| Vendor management | DPA for all data vendors | Sub-processor registry | Registry with signed DPA dates | No | See L08 gaps |
```

---

## Pitfalls

**Pitfall 1: Treating SOC 2 as a one-time project.**
SOC 2 Type II is a continuous commitment. Controls must operate over the observation period and beyond. A system built for the audit but allowed to drift afterward will fail the next renewal audit.

**Pitfall 2: Over-scoping the first audit.**
Including too many systems, too many criteria, or too many controls in a first SOC 2 extends the timeline and increases cost without adding proportionate value. Start with a clean scope: the core SaaS product, Security criterion, 6-month observation.

**Pitfall 3: Manual evidence collection.**
If you cannot generate evidence for a control without a manual process, the control is one failure of memory or process away from an audit exception. Every control should have at least a clear evidence artifact; ideally that artifact is generated automatically.

**Pitfall 4: Shared credentials in production.**
A shared AWS root key or a shared database password is an immediate audit exception. Every human with production access needs a unique, attributable credential. This is also a security baseline, not just an audit concern.

**Pitfall 5: Security policies that are not followed.**
Having a written incident response plan that nobody has read, or a change-management policy that permits manual changes "in emergencies," creates audit exceptions when the auditor finds evidence of the exceptions. Write policies that reflect actual practice, not aspirational practice.

---

## Terms Used

- **SOC 2**: Service Organization Control 2. A report on controls at a service organization, issued by a CPA firm. Type I: design; Type II: operating effectiveness over time.
- **Trust Service Criteria (TSC)**: The five criteria for SOC 2: Security, Availability, Processing Integrity, Confidentiality, Privacy.
- **Common Criteria (CC)**: The Security TSC controls that are common to all SOC 2 reports. Required in any SOC 2 scope.
- **ISO 27001**: The international standard for an information security management system. A certifiable standard with a 3-year certification cycle.
- **Observation period**: The time period (typically 6–12 months) over which SOC 2 Type II controls are observed and evidence is collected.
- **Control**: A safeguard or countermeasure that reduces security or privacy risk. SOC 2 requires controls to be both suitably designed and operating effectively.
- **Evidence**: The documented proof that a control operated as designed during the observation period. Can be logs, screenshots, exports, policies, or records.
- **Audit exception**: A finding by the auditor that a control did not operate as described. Each exception must be explained and remediated.

---

## Going Deeper

**Read:** The AICPA's Trust Services Criteria document (TSP Section 100) — the authoritative source for SOC 2 controls.

**Read:** ISO 27001:2022 Annex A — the 93 controls that make up the ISO 27001 control set. Comparing Annex A to the SOC 2 common criteria reveals significant overlap.

**Practice:** Run the controls matrix for one service. For each control, test whether you can produce the evidence today without manual effort. Find three controls where you cannot. Implement automated evidence collection for one.

**See also:** [../threat-modeling/_index.md](../../threat-modeling/_index.md) for the risk-assessment methodology that feeds into SOC 2's risk management controls.

**Bridge to L10 — Privacy by Design:**
SOC 2 proves to external auditors that your security controls work. Privacy by design is about ensuring that privacy protections are built into systems from the start, not just demonstrated to auditors. L10 covers DPIAs, privacy-by-design principles, and how to set a compliance standard for an engineering organization so that future systems are compliant by default rather than by exception.
