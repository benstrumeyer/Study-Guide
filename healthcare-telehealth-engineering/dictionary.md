# Healthcare & Telehealth Engineering — Dictionary

**Access Control** — A Technical Safeguard requirement under HIPAA that systems holding ePHI must only allow authorized users to access it, typically implemented through unique logins, role-based permissions, and automatic logoff.

**Accounting of Disclosures** — A patient's right under HIPAA to receive a list of certain disclosures of their PHI made by a covered entity (to whom, when, why) over the prior six years, excluding disclosures for treatment, payment, and operations.

**Administrative Safeguards** — One of the three HIPAA Security Rule safeguard categories; the policies, procedures, workforce training, risk analysis, and management processes an organization puts in place to protect ePHI, as opposed to technology or physical controls.

**Audit Controls** — A Technical Safeguard requiring hardware, software, or procedural mechanisms that record and examine activity in systems containing ePHI.

**Audit Log** — The actual record produced by audit controls: a chronological log of who accessed or modified what data, when, and from where, used for security monitoring and compliance review.

**Automatic Logoff** — An addressable Technical Safeguard specification that terminates an electronic session after a predetermined period of inactivity, reducing the risk of unauthorized access to an unattended workstation.

**Breach** — Under HIPAA, the acquisition, access, use, or disclosure of PHI in a manner not permitted by the Privacy Rule that compromises the security or privacy of the data, unless a risk assessment shows a low probability of compromise.

**Breach Notification** — The act of informing affected individuals (and, depending on scale, HHS and media) that a breach of their unsecured PHI has occurred, as required by the Breach Notification Rule.

**Breach Notification Rule** — The HIPAA rule requiring covered entities and business associates to notify affected individuals, HHS, and in some cases the media, following discovery of a breach of unsecured PHI, generally within 60 days.

**Business Associate** — A person or entity that performs functions or services on behalf of a covered entity involving the use or disclosure of PHI (e.g., a cloud hosting provider, billing company, or telehealth platform vendor), and is therefore directly bound by many HIPAA requirements.

**Business Associate Agreement (BAA)** — A required contract between a covered entity and a business associate (or between two business associates) that specifies how PHI may be used, protected, and returned or destroyed, and allocates HIPAA compliance obligations.

**Conduit Exception** — A narrow HIPAA exception holding that entities which merely transmit PHI without accessing it in any meaningful way (e.g., a postal service or, arguably, some internet service providers) are not business associates; it does not apply to most SaaS or cloud vendors that store or process data.

**Covered Entity** — A health plan, health care clearinghouse, or health care provider that transmits health information electronically in connection with certain standard transactions; covered entities are directly regulated by HIPAA's Privacy and Security Rules.

**Data Retention** — Policies governing how long PHI and related records must be kept before secure disposal, driven by a mix of HIPAA, state law, and organizational need (HIPAA itself sets retention for certain administrative documentation, commonly six years).

**Data Use Agreement** — A required agreement between a covered entity and a recipient of a Limited Data Set that restricts the recipient's use and disclosure of that data and requires appropriate safeguards.

**De-identification** — The process of removing or altering information so that it no longer identifies an individual and there is no reasonable basis to believe it could be used to identify them; de-identified data falls outside HIPAA's PHI protections.

**Designated Record Set** — The group of records maintained by or for a covered entity that includes medical and billing records, or that is used to make decisions about individuals; it defines the scope of records a patient has a right to access or amend.

**Electronic PHI (ePHI)** — Protected Health Information that is created, received, maintained, or transmitted in electronic form; it is the specific subset of PHI governed by the HIPAA Security Rule.

**Emergency Access (Break-glass)** — An addressable Technical Safeguard procedure allowing authorized personnel to access ePHI during an emergency by overriding normal access controls, typically logged and reviewed after the fact for appropriateness.

**Encryption at Rest** — Encrypting stored data (databases, files, backups) so that it is unreadable without the correct key even if the underlying storage is accessed directly; a common addressable Technical Safeguard for protecting ePHI.

**Encryption in Transit** — Encrypting data as it moves across a network (e.g., via TLS) so it cannot be read or altered by an intermediary; required in practice to satisfy the Transmission Security standard for ePHI.

**End-to-end Encryption** — Encryption where data is encrypted on the sender's device and only decrypted on the recipient's device, such that no intermediate server (including the service provider) can read the plaintext content.

**Endpoint Security** — Controls applied to the devices (laptops, phones, workstations) that access ePHI, such as device encryption, screen locks, remote wipe, and malware protection, to prevent a compromised device from exposing PHI.

**Expert Determination** — One of the two HIPAA-approved de-identification methods, in which a qualified statistician or expert applies statistical or scientific principles to determine that the risk of re-identifying an individual from a dataset is very small, and documents the analysis.

**HHS Office for Civil Rights (OCR)** — The federal office within the U.S. Department of Health and Human Services responsible for enforcing HIPAA's Privacy, Security, and Breach Notification Rules, including investigating complaints and issuing penalties.

**HIPAA Privacy Rule** — The HIPAA regulation that establishes national standards for when and how PHI may be used and disclosed, and grants patients rights over their own health information (such as the right of access and amendment).

**HIPAA Security Rule** — The HIPAA regulation that specifically governs ePHI, requiring covered entities and business associates to implement administrative, physical, and technical safeguards to ensure its confidentiality, integrity, and availability.

**HITECH Act** — The Health Information Technology for Economic and Clinical Health Act (2009), which strengthened HIPAA enforcement, introduced the Breach Notification Rule, extended direct liability to business associates, and promoted adoption of electronic health records.

**HITRUST CSF** — A widely used security framework and certification (Common Security Framework) that harmonizes HIPAA, NIST, ISO, and other standards into a single certifiable set of controls, often used by healthcare vendors to demonstrate compliance maturity to partners.

**Individually Identifiable Health Information** — Health information (including demographic data) that relates to an individual's past, present, or future physical or mental health, health care, or payment for care, and that identifies the individual or could reasonably be used to identify them; this is the information HIPAA calls PHI when held by a covered entity or business associate.

**Integrity Controls** — A Technical Safeguard requirement that ePHI not be improperly altered or destroyed, typically implemented via checksums, digital signatures, versioning, or audit trails that detect unauthorized modification.

**Key Management** — The practices and infrastructure for generating, distributing, rotating, storing, and revoking encryption keys, critical to making encryption at rest and in transit actually secure rather than nominal.

**Least Privilege** — A security principle stating that users and systems should be granted only the minimum access necessary to perform their function, reducing the blast radius of a compromised account or bug.

**Limited Data Set** — PHI from which most direct identifiers have been removed (but not all, e.g., dates and city/state/zip may remain) that can be shared for research, public health, or health care operations under a Data Use Agreement without full de-identification.

**Media Server (SFU)** — A Selective Forwarding Unit, a server architecture for real-time video/audio calls that receives each participant's media stream and forwards it to other participants without decoding and re-encoding it, enabling scalable multi-party telehealth video visits.

**Minimum Necessary** — A HIPAA Privacy Rule standard requiring covered entities and business associates to make reasonable efforts to use, disclose, and request only the minimum amount of PHI needed to accomplish the intended purpose.

**Notice of Privacy Practices** — A required document that a covered entity provides to patients describing how their PHI may be used and disclosed and what rights they have regarding that information.

**Patient Authorization** — A specific, signed permission from a patient allowing use or disclosure of their PHI for a purpose not otherwise permitted under the Privacy Rule (e.g., marketing), distinct from the general consent implied for treatment, payment, and operations.

**Permitted Use and Disclosure** — Categories of PHI use or disclosure that HIPAA allows without patient authorization, primarily treatment, payment, and health care operations, along with certain public interest and legally required disclosures.

**Physical Safeguards** — One of the three HIPAA Security Rule safeguard categories; physical measures, policies, and procedures to protect a covered entity's or business associate's facilities, equipment, and systems from unauthorized physical access, tampering, or theft.

**Protected Health Information (PHI)** — Individually identifiable health information held or transmitted by a covered entity or business associate, in any form (electronic, paper, or oral); it is the core category of data HIPAA protects.

**Re-identification** — The act of using de-identified data, alone or combined with other information, to determine the identity of the individual it describes; HIPAA restricts the conditions under which a covered entity may re-identify data it has de-identified.

**Required vs Addressable Specification** — A distinction within HIPAA Security Rule implementation specifications: "required" specifications must be implemented as stated, while "addressable" specifications must be implemented if reasonable and appropriate, or the entity must document why not and adopt an equivalent alternative measure.

**Right of Access** — A patient's HIPAA right to inspect and obtain a copy of their PHI held in a designated record set, generally within 30 days of request and for a reasonable, cost-based fee.

**Right to Amendment** — A patient's HIPAA right to request that a covered entity correct or amend PHI in a designated record set that they believe is inaccurate or incomplete.

**Risk Analysis** — A required Administrative Safeguard process in which a covered entity or business associate assesses potential risks and vulnerabilities to the confidentiality, integrity, and availability of ePHI it holds, forming the basis for its security program.

**Role-Based Access Control (RBAC)** — An access control model that grants permissions based on a user's role within an organization (e.g., nurse, billing clerk, admin) rather than to each individual separately, making least-privilege access easier to enforce and audit.

**Safe Harbor Method** — One of the two HIPAA-approved de-identification methods, requiring removal of 18 specific categories of identifiers (the 18 HIPAA Identifiers) from a dataset, after which the remaining information is considered de-identified.

**Secure Disposal** — The requirement to destroy or dispose of PHI (electronic or paper) in a manner that renders it unreadable and unrecoverable, such as media sanitization, degaussing, shredding, or cryptographic erasure.

**Session Recording** — The capture of a telehealth video, audio, or chat session for clinical documentation, quality, or legal purposes; because recordings contain PHI, they must be secured, access-controlled, and covered by appropriate consent and retention policies.

**SOC 2** — A voluntary audit standard (issued under the AICPA's attestation framework) evaluating a service organization's controls related to security, availability, processing integrity, confidentiality, and privacy; commonly requested from health tech vendors as third-party assurance, though it is not itself a HIPAA certification.

**Subcontractor** — An entity that a business associate engages to perform a function involving PHI on its behalf; HIPAA treats subcontractors as business associates in their own right, requiring a BAA to flow down the chain.

**Tamper-evidence** — A property of audit logs or records whereby any unauthorized alteration is detectable, typically achieved through append-only storage, cryptographic hashing/chaining, or write-once media.

**Technical Safeguards** — One of the three HIPAA Security Rule safeguard categories; the technology and related policies that protect ePHI and control access to it, including access control, audit controls, integrity controls, and transmission security.

**Telehealth Consent** — Patient consent, often required by state law and/or organizational policy, acknowledging the nature, risks, benefits, and limitations of receiving care via telehealth before a virtual visit proceeds.

**The 18 HIPAA Identifiers** — The specific list of identifiers that must be removed from a dataset under the Safe Harbor de-identification method, including: name; geographic subdivisions smaller than a state; all dates (except year) related to an individual; telephone numbers; fax numbers; email addresses; Social Security numbers; medical record numbers; health plan beneficiary numbers; account numbers; certificate/license numbers; vehicle identifiers; device identifiers/serial numbers; URLs; IP addresses; biometric identifiers; full-face photographs (and comparable images); and any other unique identifying number, characteristic, or code.

**Transmission Security** — A Technical Safeguard standard requiring measures (such as encryption in transit) to guard against unauthorized access to ePHI while it is being transmitted over an electronic network.

**Transport Layer Security (TLS)** — The standard cryptographic protocol used to encrypt data in transit over networks (the successor to SSL), commonly used to secure web traffic, APIs, and telehealth signaling/media connections.

**Treatment, Payment, and Operations (TPO)** — The three core categories of activity for which a covered entity may use and disclose PHI without needing specific patient authorization: providing care (Treatment), billing and collecting payment (Payment), and internal business activities like quality assessment or training (Operations).

**Trust Services Criteria** — The set of criteria (security, availability, processing integrity, confidentiality, privacy) defined by the AICPA against which a SOC 2 audit evaluates an organization's controls.

**Unique User Identification** — A required Technical Safeguard specification that each user of a system containing ePHI be assigned a distinct identifier (login) so that activity can be tracked and attributed to a specific individual, rather than shared accounts.

**Unsecured PHI** — PHI that has not been rendered unusable, unreadable, or indecipherable to unauthorized persons (e.g., not encrypted to an approved standard); a breach involving unsecured PHI triggers Breach Notification Rule obligations, while properly encrypted PHI generally does not.

**Virtual Waiting Room** — A telehealth interface where a patient checks in and waits online before a provider admits them into the live video visit, analogous to a physical waiting room, often used to verify identity and manage session flow.

**WebRTC** — Web Real-Time Communication, an open standard and set of browser APIs enabling peer-to-peer or server-mediated real-time audio, video, and data exchange directly from a web browser without plugins; it is the underlying technology behind most browser-based telehealth video visits.
