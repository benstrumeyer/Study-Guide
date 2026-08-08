# L10 — Privacy by Design — DPIAs and Setting the Org Standard

> **The master move**: stop retrofitting compliance onto finished systems and start building systems that are compliant by design — because the cost of a DPIA before building is a fraction of the cost of a redesign after a regulatory inquiry.

**Tier:** Advanced · **Lesson handle:** A completed DPIA for a real or proposed high-risk feature, plus a one-page compliance operating model for an engineering team.

---

## Intuition

A research platform's product team proposes a new feature: an automated behavioral segmentation engine that classifies panelists into 40 audience segments based on their gaming session data, platform IDs, and self-reported demographics, and sells access to those segments to game publishers for targeted marketing.

The feature is technically straightforward. The engineers are excited. Product wants it shipped in Q2. Legal says: "Get a privacy policy update drafted."

What actually needs to happen: a Data Protection Impact Assessment. The feature involves:
- Large-scale processing of personal data (the full panel, thousands of users).
- Profiling with significant effects (commercial targeting decisions made about individuals based on inferred attributes).
- Processing of potentially sensitive data (gaming behavior that may reveal health conditions, age, mental health status).
- Disclosure to new third parties (publishers) for a new commercial purpose.
- No clear lawful basis from existing consent (panelists consented to academic research, not commercial targeting).

A DPIA would catch all of this before a line of code is written. The outcome might be: the feature is feasible but requires fresh consent, a new lawful basis assessment, a purpose-limitation analysis, a re-consent campaign, new DPAs with publishers, and a design that minimizes the data sent to publishers. Or the outcome might be: the residual risk is too high and the feature, as proposed, should not be built.

The DPIA is not the thing that kills good features. It is the tool that reveals whether a feature is actually good.

---

## What's Actually Happening

### Privacy by design: the seven foundational principles

Privacy by design, articulated by Ann Cavoukian and codified in GDPR Article 25, means privacy protections are embedded into systems by design rather than added on after the fact. The seven principles:

1. **Proactive, not reactive; preventive, not remedial.** Anticipate and prevent privacy risks before they occur. Not incident response as the primary mechanism.
2. **Privacy as the default.** Without any action from the individual, privacy is automatically protected to the highest degree. Opt-in for data collection; minimum necessary data as the default.
3. **Privacy embedded into design.** Not a bolt-on. Privacy considerations are part of the system architecture, not a feature added at the end.
4. **Full functionality — positive-sum, not zero-sum.** Privacy and functionality are not in opposition. Design for both. Reject the idea that strong privacy requires a worse product.
5. **End-to-end security.** Security across the full data lifecycle, from collection to deletion.
6. **Visibility and transparency.** System practices are verifiable and accountable to users and regulators.
7. **Respect for user privacy.** User-centric design: the system serves the user's interests, not just the product's.

For engineers, these translate to concrete design rules:
- Collect the minimum data necessary for the specific stated purpose.
- Default to not collecting; require an explicit reason to collect each field.
- Build deletion paths at the same time as write paths.
- Design data flows to minimize the data shared with each system to the minimum necessary for its function.
- Make user-facing privacy controls easy to find and use.

### When a DPIA is required

GDPR Article 35 requires a DPIA when processing is "likely to result in a high risk to the rights and freedoms of natural persons." The regulation specifies processing that requires a DPIA:

1. **Systematic and extensive evaluation of personal aspects based on automated processing, including profiling, which produces legal or similarly significant effects.** → ML models that classify users for consequential decisions.
2. **Processing on a large scale of special categories of data** (health, biometrics, religion, etc.) or personal data relating to criminal convictions. → Health gaming studies, biometric verification.
3. **Systematic monitoring of a publicly accessible area on a large scale.** → Video surveillance, large-scale web scraping of public profiles.

Supervisory authorities can also publish lists of processing types that require a DPIA. The UK ICO, French CNIL, and other DPAs have published such lists.

For a research or panel company: new segmentation or profiling features, expansion into health data, any feature that profiles based on sensitive-category data, and new commercial uses of panelist data all typically require DPIAs.

### The DPIA structure and process

A DPIA is not a form to fill in — it is a risk-management exercise. The structure:

**1. Describe the processing.**
- What personal data is collected, from whom, and how?
- What is the purpose?
- What is the legal basis?
- What processing operations will be performed?
- Who are the recipients?
- What transfers are involved?

**2. Assess necessity and proportionality.**
- Is this processing necessary to achieve the stated purpose? Could the purpose be achieved with less data, or no personal data at all?
- Is the processing proportionate to the purpose? Are the privacy risks proportionate to the benefits?
- How are data-subject rights (access, erasure, portability) handled?

**3. Identify and assess risks to data subjects.**
For each identified risk: What is the nature of the harm? (unauthorized access, unlawful processing, loss of control over personal data, discrimination, financial harm, reputational harm.) What is the likelihood? What is the severity? Produces a risk matrix.

**4. Identify mitigating measures.**
For each identified risk: what controls reduce the likelihood or severity? (Pseudonymization, encryption, data minimization, access controls, retention limits, contractual protections.)

**5. Assess residual risk.**
After mitigations: what is the residual risk? Is it acceptable? If the residual risk to data subjects is high, you must consult the supervisory authority before proceeding.

**6. Sign-off and record.**
The DPO (if you have one) must be consulted. The decision to proceed (or not) must be documented. The DPIA document is kept and updated if the processing changes.

```mermaid
flowchart TD
    A["1. Describe the processing"] --> B["2. Assess necessity and proportionality"]
    B --> C["3. Identify and assess risks"]
    C --> D["4. Identify mitigating measures"]
    D --> E["5. Assess residual risk"]
    E --> F{"Residual risk still high?"}
    F -- Yes --> G["Consult supervisory authority<br/>(Article 36)"]
    F -- No --> H["6. Sign-off and record"]
    G --> H
```
*A DPIA is a sequential risk-reduction pass, not a form — a high residual risk forces a detour through the regulator before sign-off.*

### The mandatory consultation

If the DPIA concludes that residual risk remains high even after mitigation: GDPR Article 36 requires you to consult the supervisory authority before starting the processing. The DPA will provide written advice within 8 weeks (extendable to 14). If you proceed without this consultation when it is required, you are in violation.

In practice, mandatory consultation is relatively rare because most high-risk processing can be mitigated to acceptable risk levels. But the obligation to consult is real and has been enforced.

```mermaid
sequenceDiagram
    participant Controller
    participant DPA as Supervisory Authority

    Controller->>DPA: Submit DPIA for consultation (Article 36)
    Note over Controller: Processing must not begin yet
    DPA-->>Controller: Written advice, within 8 weeks (extendable to 14)
    Controller->>Controller: Proceed only if advice permits it
```
*The clock runs on the DPA's advice, not on the product roadmap — processing waits until the advice arrives.*

### Setting the org standard: compliance operating model

At senior/founding-engineer level, the task is not just running one DPIA — it is building the system so that DPIAs happen automatically when they should, without requiring heroic individual effort.

The compliance operating model for an engineering org:

**1. Privacy review gate in the feature development process.**
Every feature that involves new personal data collection, new data processing, or new third-party data flows triggers a privacy review checklist. The checklist lives in the Jira/Linear ticket template or the PR template. "Does this feature require a DPIA?" is one of the checklist items.

**2. DPIA trigger criteria documented and communicated.**
Engineers know which types of features require a DPIA before they start building. This does not require every engineer to be a privacy expert — it requires the trigger criteria to be clear and the escalation path to be known.

**3. Data map updated as part of feature completion.**
When a feature is shipped that introduces new personal data processing, the data map is updated. This is a definition-of-done item, not an annual cleanup task.

**4. Privacy training for engineers.**
Not a one-time compliance video. Real training: what is personal data in your specific domain, what are the common pitfalls (logging PII, over-collection, undefined retention), what is the process for raising a privacy concern.

**5. DPO or privacy counsel accessible to engineers.**
Engineers must be able to get a privacy question answered quickly. If the path to a privacy answer runs through three layers of management and takes three weeks, engineers will stop asking. The privacy function must be a resource, not a gatekeeper.

**6. Incident response includes privacy.**
When a security incident involves personal data, the GDPR 72-hour breach notification clock starts. Incident response procedures must include: "Is personal data affected? If yes, notify the DPO immediately." Not discovered two weeks later during the post-mortem.

**7. Annual privacy review.**
Once a year: review the data map for drift, audit the DPIA register for any features that should have had a DPIA but didn't, review the sub-processor registry, and check that retention policies are being enforced.

---

## The Workflow

**For each new feature or significant change:**
1. Trigger assessment: does this involve new personal data, new purposes, new profiling, or new special-category data? If yes, do a privacy review.
2. DPIA assessment: does it meet any DPIA trigger criterion? If yes, run a full DPIA before build begins.
3. Design with privacy-by-design principles: minimum data, deletion path at design time, user controls accessible, purpose limitation built in.
4. Update the data map on completion.
5. Run DPIA if required. Consult DPA if residual risk is high.

```mermaid
flowchart TD
    A["New feature or significant change"] --> B{"New personal data, purpose,<br/>profiling, or special-category data?"}
    B -- No --> Z["No privacy review needed"]
    B -- Yes --> C["Run privacy review"]
    C --> D{"Meets a DPIA trigger criterion?"}
    D -- Yes --> E["Run full DPIA before build begins"]
    D -- No --> F["Design with privacy-by-design principles"]
    E --> F
    F --> G["Update data map on completion"]
    G --> H{"Residual risk high?"}
    H -- Yes --> I["Consult DPA"]
    H -- No --> J["Ship"]
    I --> J
```
*Most features exit early at the first gate — only a minority ever need the full DPIA-and-consultation path.*

**For setting the org standard:**
1. Write and circulate the privacy review checklist and DPIA trigger criteria.
2. Embed the checklist in the feature ticket template.
3. Designate a DPO or privacy point-of-contact.
4. Build the data-map update into the definition of done.
5. Schedule annual privacy review.

---

## Produce the Artifact

**Part A: DPIA template (for the behavioral segmentation feature example)**

```markdown
## DPIA: Behavioral Segmentation Engine
Date: [date] | Owner: [engineer/PM] | DPO consulted: [yes/no]

### 1. Processing description
- Data: gaming session events, platform IDs, self-reported demographics (age band, country, income bracket)
- Subjects: all active panelists, ~15,000
- Purpose: segment panelists into 40 audience groups for sale to game publishers
- Legal basis: [to be determined — existing consent does not cover commercial targeting]
- Processing: ML classification; output segments stored in analytics DB; shared with publishers via API
- Recipients: up to 50 game publishers; no DPAs currently in place
- Transfers: US-based publishers; no SCCs in place

### 2. Necessity and proportionality
- Is this necessary? Alternative: aggregate, non-panelist-linked segments? Reduces privacy impact.
- Is it proportionate? Commercial benefit vs. profiling risk. Contested — document reasoning.
- Data-subject rights: no current mechanism for panelists to see or object to their segment assignment.

### 3. Risk assessment
| Risk | Likelihood | Severity | Risk level |
|---|---|---|---|
| Unauthorized disclosure of segments to non-authorized publishers | Medium | High | High |
| Profiling of minors (teen panelists) for commercial targeting | Medium | High | High |
| Use of health-adjacent behavioral signals for targeting | Low | High | Medium |
| Re-identification of panelists by publishers | Low | High | Medium |
| Lack of lawful basis for commercial use | High | High | CRITICAL |

### 4. Mitigating measures
- Obtain fresh opt-in consent for commercial segmentation (separate from research consent)
- Exclude minors from segmentation entirely
- Limit fields in segment payload to publisher (no PII, only segment ID + aggregate attributes)
- DPAs with all publishers before any data sharing
- SCCs for US publishers
- Right-to-object mechanism for panelists

### 5. Residual risk
- After mitigations: Medium risk if lawful basis issue resolved via fresh consent.
- Without fresh consent: CRITICAL risk. Do not proceed without resolving lawful basis.

### 6. Recommendation
- Do not build until: (a) fresh consent mechanism designed and legal basis confirmed, (b) publisher DPA template drafted, (c) minor exclusion logic specified.
- Estimated compliance preparation: 6 weeks before engineering sprint.
```

**Part B: Compliance operating model (one page)**

```markdown
## Privacy & Compliance Operating Model: [Engineering Team]

### When a privacy review is required
Any feature or change that:
- Introduces new personal data collection
- Introduces new purposes for existing data
- Introduces profiling or automated decision-making
- Shares data with a new third party
- Involves special-category / sensitive personal data
- Affects data retention or deletion

### When a DPIA is required
If the feature involves any of:
- Large-scale processing of special-category data
- Profiling with legal or significant effects
- Systematic monitoring at scale
- New commercial use of existing personal data

### Privacy review process
1. Ticket created with privacy-review checklist completed
2. If DPIA triggered: DPIA drafted before build sprint
3. DPO / privacy counsel reviews DPIA
4. Approval to proceed (or design modifications required)
5. Feature ships with data-map update

### Escalation path
- Privacy question: Slack #privacy-review → response within 1 business day
- DPIA: Schedule with DPO / counsel → review within 5 business days
- Suspected breach: Immediate DPO notification; 72-hour clock starts

### Definition of done (for data-touching features)
- [ ] Privacy review checklist completed
- [ ] DPIA completed (if triggered)
- [ ] Data map updated
- [ ] Deletion path implemented and tested
- [ ] Retention period defined and automated
- [ ] Third-party DPA confirmed (if new vendor)
```

---

## Pitfalls

**Pitfall 1: The DPIA as a rubber-stamp exercise.**
A DPIA that always results in "approved to proceed" is not a risk assessment — it is theater. A real DPIA sometimes results in "do not proceed as proposed" or "significant redesign required." If your DPIAs never block or modify features, your risk assessment is not working.

**Pitfall 2: Running DPIAs after the feature is built.**
A DPIA done after the system is built and tested has no ability to influence the design. It can only result in "approved" (if the risk is acceptable) or "we need to rebuild parts of this" (if it is not). Run DPIAs before the sprint, not before launch.

**Pitfall 3: Privacy training as a one-time compliance video.**
A 20-minute annual compliance video does not build the privacy judgment that prevents issues day-to-day. Real training involves case studies, examples from the specific domain, and regular exposure to real privacy decisions. Engineers who understand why data minimization matters make better micro-decisions in code than engineers who have watched a video.

**Pitfall 4: The privacy review as a bottleneck.**
If the privacy review is slow, opaque, or gives answers that block work without clear reasoning, engineering teams will route around it. The privacy function must be responsive, collaborative, and focused on helping teams build things the right way — not on being the department of no.

**Pitfall 5: Not connecting DPIA output to the data map and risk register.**
A DPIA identifies risks and mitigations. If those are not tracked in a risk register and reflected in the data map, they are a one-time snapshot. The identified risks must be tracked to resolution, and the mitigations must be validated after implementation.

---

## Terms Used

- **Privacy by design (PbD)**: The approach of embedding privacy protections into system design from the outset. Codified in GDPR Article 25.
- **DPIA (Data Protection Impact Assessment)**: A structured pre-build risk assessment required by GDPR Article 35 for high-risk processing. Identifies risks to data subjects and specifies mitigations.
- **Article 35**: The GDPR article that mandates DPIAs for high-risk processing.
- **Mandatory consultation (Article 36)**: When a DPIA reveals unmitigable high residual risk, the controller must consult the supervisory authority before proceeding.
- **Data minimization**: Collecting only the personal data necessary for the stated purpose. One of the seven GDPR principles and the primary design rule of privacy by design.
- **Purpose limitation**: Using data only for the purpose for which it was collected. A design constraint as well as a legal principle.
- **DPO (Data Protection Officer)**: The role responsible for monitoring GDPR compliance, advising on DPIAs, and serving as the contact point for supervisory authorities. Required for certain organizations; advisable for all.
- **Compliance operating model**: The documented framework that defines how an engineering organization handles privacy reviews, DPIAs, data-map maintenance, and escalation — so compliance is the default, not the exception.

---

## Going Deeper

**Read:** GDPR Articles 25 (data protection by design and default) and 35–36 (DPIAs and prior consultation). Short articles with significant engineering implications.

**Read:** The ICO's DPIA guidance and their DPIA screening checklist — the most accessible practical resource for determining when a DPIA is required and how to run one.

**Read:** Ann Cavoukian's original Privacy by Design framework (7 foundational principles) — still the clearest articulation of the philosophy behind Article 25.

**Practice:** Run the DPIA template on the next significant feature your team is planning. Present the output in the design review, not after it. See how the conversation changes.

**Practice:** Write a one-page compliance operating model for your current team. Identify the single biggest gap between that model and current practice. Address it.

**See also:** [../threat-modeling/_index.md](../../threat-modeling/_index.md) for the risk-assessment methodology that pairs with DPIA risk analysis. [../authorization/_index.md](../../authorization/_index.md) for how access-control design implements the least-privilege principle from privacy by design. [../interpret/research-ops-app/27-compliance-regimes.md](../interpret/research-ops-app/27-compliance-regimes.md) for how these principles apply in a research-platform context.
