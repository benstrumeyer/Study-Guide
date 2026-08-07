# Healthcare & Telehealth Engineering

> Building software that touches PHI.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What PHI Is and Who HIPAA Binds](./lessons/L01-what-phi-is-and-who-hipaa-binds.md) | What counts as PHI/ePHI (the 18 identifiers) and whether HIPAA binds you as a covered entity, business associate, subcontractor, or not at all. |
| 2 | [The Privacy Rule and Minimum-Necessary](./lessons/L02-privacy-rule-and-minimum-necessary.md) | Permitted uses and disclosures of PHI (treatment, payment, operations) and minimum-necessary as the default engineering posture on every read, export, and log. |
| 3 | [The Security Rule and the Three Safeguards](./lessons/L03-security-rule-and-safeguards.md) | The administrative, physical, and technical safeguard families, required vs addressable specifications, and the risk analysis that every control must trace back to. |
| 4 | [BAAs and the Vendor Chain](./lessons/L04-baas-and-the-vendor-chain.md) | Why every vendor that touches PHI needs a Business Associate Agreement before go-live, how obligations flow to subcontractors, and the limits of the conduit exception. |
| 5 | [Encryption at Rest and in Transit](./lessons/L05-encryption-at-rest-and-in-transit.md) | Protecting ePHI on every wire and in every store with TLS and storage encryption, the key-management question, and why encryption is the breach safe-harbor lever. |
| 6 | [Access Controls and Identity for PHI](./lessons/L06-access-controls-and-identity.md) | Unique user identification, least-privilege role-based access to PHI, automatic logoff, and reviewed break-glass emergency access as running minimum-necessary. |
| 7 | [Audit Logging and Accountability](./lessons/L07-audit-logging-and-accountability.md) | Recording who accessed what PHI when, in a tamper-evident log that is actually reviewed for snooping, plus the distinct accounting-of-disclosures obligation. |
| 8 | [Telehealth Engineering](./lessons/L08-telehealth-engineering.md) | Real-time video as PHI end to end: waiting-room isolation, consent, session recording, and mapping the WebRTC media path so safeguards hold at every hop. |
| 9 | [The Data Lifecycle: De-identification, Retention, Rights, and Breach](./lessons/L09-lifecycle-rights-and-breach-response.md) | PHI's later life: Safe Harbor vs Expert Determination de-identification, retention and disposal, patient rights of access and amendment, and breach response. |
| 10 | [PHI Systems as Architecture](./lessons/L10-phi-systems-as-architecture.md) | Auditable-by-construction design, SOC 2/HITRUST in a healthcare context, end-to-end PHI threat modeling, and the judgment to avoid the classic HIPAA engineering mistakes. |
