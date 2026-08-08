# L05 — COPPA & Minors — Age Gating and Parental Consent

> **The COPPA problem**: it is not enough to prohibit under-13s from signing up — you need a technical system that makes it unlikely they will succeed, and if you have actual knowledge a user is a child, your obligations trigger regardless of what your terms say.

**Tier:** Novice · **Lesson handle:** A technical spec for the age-gate and parental-consent flow for one product, including the "actual knowledge" risk surface.

---

## Intuition

A verified gamer panel launches with a terms-of-service checkbox: "By signing up, you confirm you are 13 or older." Three months later, a support ticket comes in from a parent: their 11-year-old created an account, completed several surveys, and received a gift card. The engineering team's response: "We have a ToS that says you must be 13. It's not our fault."

The FTC's response would be different. COPPA holds operators strictly liable when they have "actual knowledge" that a user is a child under 13. A support ticket from a parent saying "my 11-year-old is using your platform" is actual knowledge. At that moment, the operator must: stop collecting any personal information from the child, stop sending them communications, delete all personal information already collected, and not retain any further data until verified parental consent is obtained. A ToS checkbox does not satisfy any of these requirements.

Beyond actual knowledge: if a platform is "directed to children" — determined by factors including subject matter, visual content, animated characters, music, celebrities popular with children, and whether children are a disproportionate part of the audience — COPPA applies even without individual knowledge of a specific child's age. A gaming panel is in the gray zone: gaming is popular with minors, the subject matter (games, streamers, esports) skews young, and the panel likely reaches minors even if not specifically targeting them.

---

## What's Actually Happening

### COPPA fundamentals

COPPA (Children's Online Privacy Protection Act, 15 U.S.C. §§ 6501–6506) applies to:

1. Operators of websites or online services **directed to children** under 13; and
2. Operators who have **actual knowledge** they are collecting personal information from children under 13.

Required before collecting any personal information from a child under 13:
- **Notice to parents**: a clear, direct notice (not buried in a ToS) explaining what information is collected, how it is used, and how parents can review or delete it.
- **Verifiable parental consent (VPC)**: a mechanism reasonably designed to ensure the person giving consent is the parent, not the child.

Exception: operators can collect a parent's email to notify them and seek consent, but cannot collect any other personal information from the child until consent is verified.

### What "directed to children" means

The FTC uses a totality-of-circumstances test. Factors:
- Subject matter: is the content about topics disproportionately popular with children?
- Visual or audio content: animated characters, child-appeal imagery, child-friendly music?
- Age of models or characters featured?
- Presence of celebrities popular with children?
- Advertising on the site: is it targeted to children?
- Evidence of audience composition: do analytics show a disproportionate child audience?
- Whether the platform uses child-appealing language or imagery in marketing?

For a gaming panel: gaming is broadly popular with children (especially mobile gaming, Minecraft, Fortnite, Roblox). If the panel's survey topics include games popular with children, or if participant acquisition channels reach minors (school communities, gaming streamers popular with teens), the "directed to children" analysis is live.

The FTC can determine a platform is directed to children even if the operator claims it is for adults. Evidence matters more than intent.

### Verifiable parental consent: what "verifiable" actually means

The FTC's approved methods for obtaining VPC depend on what you will do with the data:

**For all uses (including disclosure to third parties):**
- Credit/debit card transaction (even a $0.01 charge to verify card control)
- Electronic signatures with identity verification
- Video conference with a parent
- Government ID verification
- Signed consent form sent via U.S. mail or fax (slower but valid)
- Knowledge-based authentication (KBA) using data from a credit agency or other source

**For "internal use only" (data not disclosed externally):**
- Email-plus-confirmation: send a consent email to the parent's email, wait for a response, then wait 2 weeks before permitting the child to use the service with that data. If the parent does not confirm, no collection.
- Toll-free number answered by a live person.

"Email plus confirmation" (often called "email-plus") is only valid for internal-use-only data. If your platform shares any child's data with third-party game publishers, analytics vendors, or research institutions, you need the higher-assurance methods.

```mermaid
flowchart TD
    Q{"Will the child's data be disclosed<br/>to third parties?"}
    Q -- "Yes" --> High["High-assurance VPC required<br/>(credit card charge, signed form,<br/>KBA, video call, government ID)"]
    Q -- "No, internal use only" --> Email["Email-plus-confirmation"]
    Email --> Send["Send consent email to parent"]
    Send --> Wait["Wait for parent response"]
    Wait --> Delay["Wait 2 weeks"]
    Delay --> Permit["Permit child's use of the service"]
```
*The consent method is chosen by data destination, not by convenience — internal-only data gets the light-touch path.*

### Age gating: what actually works

A birthdate input field that a child can fill in with a false age is not an age gate. It is theater. The FTC expects operators to make a reasonable effort to screen for children, not to create a trivially circumventable barrier.

The approaches that hold up:

**Neutral age screen:** Present a birthdate field with no indication of the age threshold before entry. Do not say "you must be 13." If the entered birthdate indicates under-13, immediately:
- Halt the signup flow.
- Collect only the minimum necessary to facilitate parental consent (parent email, if desired).
- Do not allow the child to provide their own personal information.
- Set a "blocked" cookie or device flag to prevent circumvention by re-entering a different date.

```mermaid
flowchart TD
    Start["User submits birthdate<br/>(no age threshold shown)"] --> Q{"Entered birthdate<br/>indicates under 13?"}
    Q -- "No" --> Proceed["Proceed to normal signup"]
    Q -- "Yes" --> Halt["Halt signup flow"]
    Halt --> Min["Collect only parent email, if offered"]
    Min --> Block["Set blocked cookie / device flag"]
    Block --> NoPII["No further PII collected from the child"]
```
*The gate has to be neutral going in and irreversible going out — no age hint before entry, no re-entry after a blocked date.*

**Session flagging:** If a user signs up as an adult but later triggers an "actual knowledge" indicator (support ticket, parent complaint, disclosed age in a survey response), flag the account as potentially under-13, pause all processing of their data, and initiate the parental-consent flow or delete the data.

```mermaid
flowchart TD
    Trigger["Actual-knowledge event<br/>(support ticket, parent complaint,<br/>age disclosed in a survey)"] --> Flag["Flag account as potentially under-13"]
    Flag --> Pause["Pause all processing of the account's data"]
    Pause --> Choice{"Parental consent obtained?"}
    Choice -- "Yes" --> Resume["Resume processing under verified consent"]
    Choice -- "No" --> Delete["Delete the collected data"]
```
*Actual knowledge doesn't wait for a legal review — it fires a pause immediately, then resolves toward consent or deletion.*

**The COPPA safe harbor programs:** CARU (Children's Advertising Review Unit) and other FTC-approved programs allow operators to certify compliance. Certification does not eliminate the compliance burden but provides some regulatory goodwill.

### What COPPA prohibits, concretely

For under-13 users without verified parental consent:
- Cannot collect name, address, email, phone number, device identifiers, persistent IDs, geolocation, photos, videos, audio containing the child's voice, or any other personal information.
- Cannot target advertising to them (behavioral or otherwise).
- Cannot create profiles of them.
- Cannot retain their data for longer than necessary to provide the service they requested.
- Cannot condition access to a service on providing more personal information than necessary.

The FTC has brought enforcement actions with civil penalties in the millions of dollars: YouTube ($170M), TikTok ($5.7B settlement), musical.ly/TikTok ($5.7M), various apps. The penalties scale with audience size and severity of violation.

### COPPA interaction with GDPR and CCPA

GDPR requires explicit parental consent for data processing of children under 16 (member states can set the age between 13 and 16; most set it at 16). There is no flexible lawful-basis option for children's data in many GDPR interpretations — legitimate interests is generally excluded, and contract is generally excluded. In practice: if you have EU participants under 16, explicit parental consent is required regardless of whether COPPA also applies.

CCPA (as noted in L04) requires opt-in consent for sale/sharing of data from consumers ages 13–15 (not just under-13). So for the 13–15 age band, COPPA does not require parental consent (COPPA only covers under-13), but CCPA does require opt-in before you can sell/share their data.

For a panel company: the conservative approach is to require parental consent for all participants under 16 for EU participants and under 13 for US participants, and to require opt-in (from the minor themselves) for sale/sharing for US participants ages 13–15.

---

## The Workflow

**Step 1: Assess COPPA applicability.**
Is your platform directed to children? Apply the FTC factors. If uncertain, assume partial direction (a "mixed audience" site) and implement the neutral age screen regardless.

**Step 2: Implement neutral age screen at registration.**
Collect birthdate. If under 13 (US) or under 16 (EU): halt signup. Do not allow the child to provide further personal information. Optionally collect a parent email to initiate parental consent flow.

**Step 3: Implement session flagging for actual knowledge.**
Any event that creates actual knowledge of a child user (support ticket, age disclosed in survey, parent complaint) must trigger: (a) pause all processing, (b) initiate parental-consent flow or delete data.

**Step 4: Design the parental consent flow.**
For internal-use-only data: email-plus-confirmation acceptable. For any data shared with third parties: credit card verification, signed form, or KBA required. Implement accordingly.

**Step 5: Implement data minimization for child users.**
Even with parental consent, collect only what is necessary. Do not collect more than the specific purpose requires.

**Step 6: Implement the special deletion flow.**
Parents can request deletion of their child's data at any time. This deletion must be complete — same coverage as the GDPR right to erasure.

---

## Produce the Artifact

A technical spec for the age-gate and parental-consent flow:

```markdown
## Age-Gate & Parental Consent: Technical Spec

### Registration flow
1. Birthdate field (neutral — no age hint displayed)
2. On submit:
   - If age >= 16 (EU) or >= 13 (US): proceed to normal signup
   - If age 13–15 (US only): proceed but flag for CCPA sale/sharing opt-in
   - If age < 13 (US) or < 16 (EU): block signup flow, see below

### Under-threshold flow
- Store: [blocked_device_token], parent_email (if provided), attempted_dob
- Do NOT store: child's name, real email, device ID, or any other PII
- Show: "Parental consent required" message
- If parent email provided: send parental notice email
- Wait for parental consent before any further processing

### Parental consent method
- Data use: [internal only / shared with third parties]
- Method selected: [email-plus / credit card / signed form]
- Implementation: [describe technical flow]
- Consent record: stored in consent_ledger with parent_verified=true, method, timestamp

### Actual knowledge triggers
- Support ticket keywords: ["my child", "my son", "my daughter", "age X"]
- Survey response disclosing age under threshold
- Parent complaint via any channel
- On trigger: account_status = 'pending_coppa_review', processing paused, ops team notified

### Parental deletion request
- Same deletion path as GDPR erasure
- Covers: primary DB, events, analytics, ML stores, third-party processors
- Deadline: 10 business days
```

---

## Pitfalls

**Pitfall 1: Treating a ToS checkbox as an age gate.**
A checkbox that says "I am 13 or older" does not satisfy COPPA. A child can check it. The FTC holds operators liable when they should have known, or when they receive actual knowledge, regardless of ToS.

**Pitfall 2: Not defining "actual knowledge" technically.**
Actual knowledge is not just a legal concept — it needs a technical definition and a handling procedure. Specific keywords in support tickets, specific survey question responses, and parent emails are all actual-knowledge events. They must be routed to a response procedure, not treated as general customer service items.

**Pitfall 3: Using email-plus for data shared with third parties.**
Email-plus consent is only valid for internal-use-only data. If you share any child's data with game publishers, research partners, or analytics vendors, you need a higher-assurance consent method.

**Pitfall 4: Blocking signup but still logging the attempt.**
If you log the under-13 signup attempt with the child's IP address, device ID, and entered birthdate, you have just collected personal information from a child without consent. The block must happen before any logging of PII.

**Pitfall 5: Not addressing the 13–15 CCPA opt-in.**
COPPA ends at 13. CCPA's minor opt-in for sale/sharing starts at 13 and runs to 16. The gap between COPPA-covered (under-13) and CCPA minor-opt-in (13–15) requires a separate mechanism: these users can use the platform, but you cannot sell or share their data without their affirmative opt-in.

---

## Terms Used

- **COPPA**: Children's Online Privacy Protection Act. US federal law governing collection of personal information from under-13s.
- **Directed to children**: The FTC standard for determining whether a platform must comply with COPPA, based on subject matter, visual content, advertising, and audience composition.
- **Actual knowledge**: A trigger for COPPA obligations — when an operator has a specific, credible indication that a user is under 13.
- **Verifiable parental consent (VPC)**: The COPPA requirement for confirmed, verifiable consent from a parent before collecting personal information from a child under 13.
- **Email-plus-confirmation**: The low-assurance VPC method, valid only for internal-use-only data. Requires sending a consent email and waiting for parent confirmation.
- **Mixed audience site**: A platform not exclusively directed to children but with a significant child audience. Must implement neutral age screening.
- **Neutral age screen**: An age gate that does not reveal the minimum age before the user enters their birthdate, preventing children from entering a false date with knowledge of the threshold.

---

## Going Deeper

**Read:** The COPPA Rule (16 C.F.R. Part 312) and the FTC's COPPA compliance guidance — "Complying with COPPA: Frequently Asked Questions" is comprehensive and practical.

**Read:** FTC enforcement actions against YouTube, TikTok, and app developers — the complaints describe exactly what violations look like in technical terms.

**Practice:** Apply the "directed to children" factor analysis to your current product. Identify any "actual knowledge" scenario in your support ticket history. Design a response procedure.

**Bridge to L06 — Consent Management:**
COPPA requires verifiable parental consent. GDPR requires granular, specific, recorded consent. CCPA requires opt-in for sensitive PI and minors. These are three different consent regimes that a single product may need to satisfy simultaneously. L06 builds the consent-management architecture that handles all of them — including versioning, withdrawal propagation, and the consent ledger as a first-class engineering system.
