# Mitigate, Accept, Transfer, Eliminate

> **Disposition is a decision, not a default**: every ranked threat demands a deliberate answer — and "we should probably fix that" is not an answer.

**Tier:** Advanced  ·  **Lesson handle:** For the top three ranked threats, a disposition each (mitigate / eliminate / transfer / accept) with justification; for each mitigation, structural-vs-compensating classification, residual risk, and a verifiable check; and a written decision record for any accepted risk (what / why / owner / revisit date).

---

## Intuition

Picture a homeowner who just learned that her house sits in a flood plain. The insurance agent has laid four options on the kitchen table.

The first option is to raise the house three feet onto a new foundation. Expensive upfront, disruptive for a month, but once done, the flood water physically cannot enter — the threat is eliminated by construction. The house does not remember floods. It simply cannot experience them the way it used to.

The second option is to install a sump pump in the basement and reinforce the door seals. The water can still arrive; the controls slow it down and pump it out. Some carpet might still get damaged in a really bad storm. The threat is mitigated — its impact is reduced, but not zeroed. She is implicitly accepting the residual: the pump could fail, the storm could exceed its capacity, and she will live with that remaining chance.

The third option is to buy flood insurance. She is not making the flood less likely or less destructive; she is transferring the financial consequence to a party — the insurer — whose entire business model is absorbing exactly that kind of risk at scale. The house is just as vulnerable. Her bank account is not.

The fourth option is to look up the historical flood record, note that the last significant flood was forty years ago, decide that the cost of any of the first three options outweighs a once-in-a-generation event, and consciously decide to live with it — writing nothing down, telling no one. That last part is the trap. "Accept" as a disposition is only legitimate when it is explicit, written, owned, and scheduled for review. The homeowner who decides verbally over coffee and then forgets has not accepted the risk; she has merely ignored it, and those are very different things.

Now picture two ways to guard a building. One approach puts a single turnstile at the only entrance to the secure wing. Everyone who wants to reach the servers must pass through it. The turnstile is a **structural chokepoint**: the control is as hard to bypass as the physical architecture, and a single well-designed gate covers every person regardless of their intent. The other approach hires a guard who patrols the corridors, watching for suspicious behavior. The guard is valuable — they catch things the turnstile misses, they can respond to incidents already in progress — but any determined attacker who sneaks past the guard on a coffee break, or distracts them, or comes in as a cleaner, gets all the way to the servers unchallenged.

The turnstile is a structural control. The patrolling guard is a compensating control. Your threat model's job at this rung is to know which kind you have, because confusing them leads to a dangerous overconfidence: you believe you have a wall, but you actually have a watchman.

---

## What's actually happening

### The four dispositions defined

When a threat has been named and ranked, you must answer one question: what are we going to do about it? Every answer falls into one of four buckets.

**Mitigate** means adding a control — a technical, process, or architectural change — that reduces the threat's likelihood (making it harder to exploit) or its impact (limiting damage when it does). A rate limit makes brute-force less practical. Encryption in transit makes eavesdropping less damaging. Input validation makes injection harder to land. Mitigation does not make the threat disappear; it changes the economics for the attacker and the consequences for you. After the control, some risk remains — that remainder is residual risk, and you are now implicitly accepting it.

**Eliminate** means redesigning so the threat cannot occur at all. You do not patch the SQL injection vulnerability; you switch to parameterized queries and the entire injection class vanishes for that code path. You do not monitor for server-side request forgery; you route all outbound calls through an egress proxy with an allow-list, so there is no path by which attacker-controlled input can reach arbitrary external URLs. Elimination costs something — it often requires more redesign work upfront — but it removes the ongoing maintenance burden of keeping controls calibrated and the ongoing residual risk of those controls being bypassed.

**Transfer** means moving the risk to a party better equipped to hold it. Managed cloud services transfer certain infrastructure risks — a managed database handles patching, replication, and physical security, offloading those threats from your engineering team. Cyber insurance transfers financial risk. A third-party identity provider transfers much of the authentication attack surface. The threat does not disappear; your exposure to its consequences does (within whatever contractual or coverage limits apply). Transfer is appropriate when the other party has structural advantages — scale, specialization, dedicated security teams — that make them genuinely better at managing the risk than you are.

**Accept** means deciding that the remaining risk is tolerable given its likelihood, impact, cost of treatment, and your organization's risk appetite — and recording that decision explicitly. Accept is a legitimate, sometimes wise choice. Security resources are finite; not every low-likelihood, low-impact threat deserves engineering time. What makes accept legitimate is the writing down: a decision record with what was decided, why, who is accountable for watching it, and when it gets revisited. What makes it illegitimate — and extremely common — is doing this verbally, or not doing it at all, and calling the result "we've accepted that risk." Unwritten acceptance is silent neglect wearing a professional costume.

### Why eliminate beats mitigate beats accept when economics allow — and why all four are real tools

The preference ordering exists for a structural reason: controls have maintenance surfaces. Every mitigation you add must be kept calibrated, monitored, patched when the control itself has a vulnerability, and tested when the system changes around it. A rate limit that was adequate two years ago may be inadequate today. An input validation rule that covered known attack patterns may not cover new ones. Structural elimination does not have this problem: the threat class is removed, not suppressed.

This does not mean eliminate is always the right answer. Raising the house is expensive. Sometimes the mitigation is cheap and the elimination would require rebuilding core architecture. Sometimes transfer is the obvious move — you should not be running your own certificate authority when a managed certificate service exists. Sometimes accept genuinely is correct — a theoretical timing attack that requires local access to a machine you already consider compromised is not worth engineering resources.

The point is that the choice should be made deliberately, with a clear-eyed look at all four options, rather than defaulting reflexively to "we'll add a control" without considering whether the threat could be eliminated or whether the risk is worth treating at all.

```mermaid
flowchart TD
    Th["Ranked threat"] --> Q1{"Can a redesign make it impossible?"}
    Q1 -- Yes --> E["Eliminate<br/>(threat class removed by construction)"]
    Q1 -- No --> Q2{"Is another party structurally better positioned to hold it?"}
    Q2 -- Yes --> Tr["Transfer<br/>(managed provider, insurer)"]
    Q2 -- No --> Q3{"Is an affordable control available?"}
    Q3 -- Yes --> M["Mitigate<br/>(structural or compensating)"]
    Q3 -- No --> A["Accept<br/>(written record, owner, revisit date)"]
```
*The four dispositions in the order they should be considered — eliminate and transfer are questions asked before you default to mitigate.*

### Transfer via managed providers and insurance

Transfer deserves more examination than it usually gets. When you move an authentication system to a specialized identity provider, you are not just buying convenience — you are offloading a substantial threat surface to an organization whose entire business model is defending it, who runs dedicated red teams against their own infrastructure, and who can afford to invest in protections that would be disproportionate for a single product team. That is a rational security decision, not just a build-vs-buy tradeoff.

The important discipline around transfer is understanding what actually transfers. Contractual indemnification does not transfer reputational damage. An identity provider taking over credential management does not transfer your application's session handling, your authorization logic, or your data access controls. Cyber insurance covering incident response costs does not transfer the engineering work of containing a breach. You need to be precise about exactly which risk is moving to which party under which conditions, or "we've transferred that to our cloud provider" becomes a comfortable fiction that leaves most of the actual exposure with you.

### Accept as a written, owned decision — not silent neglect

The discipline of written acceptance deserves its own section because the failure mode is so common and so costly.

A team reviews a threat, decides the likelihood is low and the fix would require two weeks of refactoring, concludes informally that "it's probably fine," and moves on. Six months later, a new engineer asks why this code path has no protection against the obvious attack. No one remembers. The decision gets re-examined at a much higher cost. Or worse, the attack happens, and in the post-mortem no one can explain why the vulnerability was left — because there was no decision, only drift.

A proper acceptance record changes this. It says: on this date, this team looked at this specific threat, considered these alternatives, concluded the risk was acceptable for these reasons, assigned this person to monitor it, and set this date to reconsider. That record serves three functions. It demonstrates due diligence. It creates a forcing function for revisiting as context changes (the likelihood just went up because the attack became commoditized; the impact just went up because you started storing more sensitive data). And it makes the decision visible to people who join the team later, rather than leaving them to inherit invisible, unexplained gaps.

### Structural vs compensating controls

This distinction is one of the most practically important and most commonly blurred in security conversations.

A **structural control** changes the architecture so that a threat becomes impossible, or impossible via a specific vector. Parameterized queries do not make SQL injection harder — they make it impossible for that code path, because user input is never interpolated into the query string.

```python
# Compensating-at-best: user input interpolated directly into the query string
query = f"SELECT * FROM users WHERE email = '{email}'"

# Structural: input is bound as a parameter, never parsed as SQL syntax
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
```
*The second form doesn't make injection harder to pull off — there is no code path left for it to occur on.*

An append-only audit log does not make tampering with records harder — it makes retroactive alteration impossible by construction. An egress proxy with an allow-list does not make SSRF harder — it makes it impossible to reach any destination not on the list. The control works independently of whether an attacker tries hard, whether an engineer forgets to apply it in one place, or whether monitoring is up.

A **compensating control** assumes the threat may still occur and limits the blast radius or increases the chance of detection. Rate limiting assumes a brute-force attempt may arrive and slows it down. Anomaly detection assumes something bad may be happening and alerts on it. Encryption at rest assumes an attacker may reach the storage layer and reduces what they can read. These controls are genuinely valuable — defense in depth requires them. But they have two properties structural controls lack: they can be tuned wrong, and they can be bypassed.

The danger is treating a compensating control as though it were structural. "We have monitoring" is not the same as "this threat cannot succeed quietly." "We have rate limiting" is not the same as "brute force is architecturally impossible." When a team believes their compensating control is structural, they do not invest in the structural fix — and they do not treat the residual risk with appropriate seriousness.

Defense in depth means layering both kinds. Structural controls at the core, compensating controls in the surrounding layers. The failure mode to avoid is having only compensating controls and calling the posture strong.

### Residual risk as the implicit acceptance after any control

Here is the uncomfortable truth: every mitigation leaves a residual risk, and that residual is an implicit acceptance. When you add rate limiting to prevent brute-force attacks, you are implicitly accepting that a very slow, patient attacker who stays under the rate limit might eventually succeed. When you add encryption in transit, you are implicitly accepting the risk that a compromised endpoint could still exfiltrate data before it is encrypted. When you add an authentication layer, you are implicitly accepting the risk of credential theft.

Good threat modeling names residual risks explicitly rather than leaving them implied. For each mitigation, the question is: after this control, what threat scenario still works? What would have to be true for an attacker to succeed despite the control? That remaining scenario is the residual risk you are now accepting. If the residual is unacceptable, you need a stronger or additional control. If it is acceptable, you should say so — in writing, with an owner.

This is also why "defense in depth" is more than a slogan. When you stack a structural control with compensating controls around it, the residual of the structural control (which should be very small) is covered by the compensating controls, and the residual of those compensating controls is reduced by the structural control behind them. The layers protect against each other's failure modes.

### Cost in complexity, latency, friction, and why over-heavy controls get routed around

Security controls are not free. They add code that must be maintained. They add latency that affects user experience. They add friction that affects developer velocity. They add complexity that creates new failure modes. A control that is too expensive to operate will eventually be turned off, bypassed, or degraded — often quietly.

This is a real dynamic in engineering organizations. A security control that adds two seconds to every API call will face enormous pressure to be removed or disabled. An authentication step that requires a second factor on every action will be circumvented by users sharing sessions or engineers disabling it in development environments that later leak to production. A monitoring rule that fires a hundred false-positive alerts per day will be muted, and then real alerts will be missed.

When you choose a mitigation, you are not just choosing a technical control — you are choosing a maintenance burden, a performance contract, and a friction budget. A control that is theoretically sufficient but practically unsustainable is worse than a slightly weaker control that actually stays on. The best controls are the ones that require the least ongoing human attention to remain effective — which is another argument for structural controls over compensating ones.

### Tying mitigations to verifiable checks

A mitigation that exists only as an intention — a decision in a threat model document, a comment in a PR, a verbal agreement in a review meeting — is not a mitigation. It is a plan that has not been executed, or an execution that has not been confirmed, or a confirmation that will not be repeated when the codebase changes.

A verifiable control has a test or assertion attached to it. For a structural control like parameterized queries, the verifiable check might be a linter rule that flags dynamic query construction, combined with an integration test that attempts injection and verifies it is rejected. For a compensating control like rate limiting, the check might be a test that fires requests at a rate above the limit and asserts the expected response. The check serves two purposes: it confirms the control is actually deployed, and it provides a regression guard — if someone removes or breaks the control later, the check fails, and the regression is caught before it reaches production.

This is the difference between a living security posture and a security posture that erodes silently. Controls without tests are beliefs. Controls with tests are facts.

---

## The workflow (copy this)

1. **Take one ranked threat from your priority list.** Use the fix-now / fix-later ranking from Rung 6. Start with the highest-priority threat that does not yet have a disposition.

2. **Consider all four dispositions before committing to one.** For each:
   - *Eliminate*: Is there a redesign that makes this threat impossible? What would it cost in time, complexity, and dependencies removed or changed?
   - *Transfer*: Is there a managed service, provider, or insurance product that is structurally better positioned to hold this risk? What exactly would transfer, and what would remain?
   - *Mitigate*: What control reduces likelihood or impact? Is it structural or compensating? What is the residual risk after the control?
   - *Accept*: Is the untreated risk tolerable given likelihood, impact, and cost of treatment? If yes, can you write that down with an owner and a revisit date?

3. **Pick one disposition with an explicit rationale.** Write one or two sentences explaining why this disposition is appropriate for this threat given your system, your team, and your risk appetite. "We're mitigating because elimination would require restructuring the data layer and the residual risk is low" is a rationale. "We'll add rate limiting" is not.

4. **If you chose mitigate: classify the control.** Is it structural (makes the threat impossible by construction) or compensating (assumes the threat may occur and limits damage)? If you called it structural, pressure-test that claim: is there any realistic scenario in which an attacker succeeds despite the control? If yes, it is compensating.

5. **Name the residual risk.** After your control, what attack scenario still works? Write one sentence describing it. This is the risk you are implicitly accepting. If it is unacceptable, go back to step 2.

6. **Attach a verifiable check.** What test, assertion, or automated check would fail if this control were removed or broken? Assign it an owner. If you cannot name a verifiable check, the control is an intention, not a fact.

7. **If you chose accept (or if the residual risk from a mitigation warrants its own record): write the decision record.** Fill in: what the threat is, why you are accepting it, who owns this decision, and what date triggers a revisit. A change in context — new data sensitivity, new attack commoditization, new regulatory requirement — should trigger an early revisit regardless of the scheduled date.

Repeat for each threat in your priority list, working down until you reach threats where the cost of any treatment exceeds the risk.

---

## Produce the artifact

The artifact has two parts: a disposition table covering your top threats, and a decision record for any accepted risks.

```markdown
## Threat Disposition Table

| # | Threat (specific) | Disposition | Rationale | Control type | Residual risk | Verifiable check | Owner |
|---|-------------------|-------------|-----------|--------------|---------------|------------------|-------|
| 1 | [Attacker submits crafted input to /api/query, causing SQL injection against the user DB] | Eliminate | Switch to parameterized queries; injection class removed for this path; cost is a refactor of 3 query builders | Structural | Injection via ORM misuse in future code (mitigated by linter rule) | Linter rule: flag raw string interpolation in query builders; integration test: attempt injection, assert rejection | @alice |
| 2 | [Unauthenticated caller enumerates user accounts via password-reset timing difference] | Mitigate | Constant-time response regardless of account existence; low effort, high exploitability without it | Structural (for timing oracle) + compensating (rate limit) | Attacker who stays under rate limit and is patient; residual likelihood low | Unit test: assert response time variance < threshold for existing vs non-existing account; rate-limit test | @bob |
| 3 | [Compromised third-party analytics script exfiltrates session tokens] | Transfer + Mitigate | Move to managed CSP enforcement (structural chokepoint); transfer script supply-chain risk to provider with SRI hashes | Structural (CSP) + compensating (SRI) | CSP bypass via allowed origin that is itself compromised | CI check: assert CSP header present and contains script-src with no wildcards; SRI hash verification in deploy pipeline | @carol |

---

## Accepted-Risk Decision Record

**Threat:** [Describe the specific threat concretely — attacker, action, target, consequence]

**Risk summary:** Likelihood [high / medium / low] · Impact [high / medium / low] · Current severity [high / medium / low]

**Why we are accepting this:**
[2–4 sentences. Cover: cost of treatment vs. magnitude of risk; compensating factors that reduce likelihood or impact; why this falls within organizational risk appetite.]

**What would change this decision:**
[Name the specific context changes that would require re-evaluation: attack becomes commoditized / automated, data sensitivity increases, regulatory requirement arrives, blast radius grows due to system change.]

**Residual risk statement:**
[One sentence: "We accept that [specific attacker scenario] may succeed, causing [specific consequence].]

**Risk owner:** @[name] — accountable for monitoring context changes and triggering early revisit if warranted.

**Scheduled revisit date:** [Date, typically one quarter or one cycle out for medium risks; one year for low risks; immediately for any triggering context change listed above.]

**Decision made by:** [Names or team] on [Date]
```

Fill one disposition row per threat. Fill one decision record for every threat you are accepting (whether the primary disposition is accept, or whether you have a mitigation with a non-trivial residual you are explicitly accepting).

---

## Pitfalls

**Pitfall 1: Reflexively mitigating when elimination is cheap**
*The tell:* The team immediately jumps to "we'll add a control" without asking whether the threat could be removed from the architecture entirely. Common in codebases where the structural change would touch established patterns — it feels easier to add a check than to change the design.
*Fix:* Make elimination the first question in every disposition discussion. Ask: "Is there a redesign that removes this threat class entirely? What would it cost?" If the cost is within a sprint and the threat class is significant, elimination is usually worth it. Only move to mitigation if elimination is genuinely disproportionate.

**Pitfall 2: "Accepting" risk verbally with no owner or revisit**
*The tell:* Someone in a review says "that's low enough risk, we don't need to do anything," everyone nods, and nothing gets written down. The threat model has a gap, no one knows why, and six months later the conversation repeats.
*Fix:* Accept is a decision that requires a decision record. No exceptions. If you are not willing to write it down, own it, and set a revisit date, you are not accepting — you are avoiding. The extra five minutes to fill in the template is the cost of intellectual honesty.

**Pitfall 3: Mistaking a compensating control for a structural one**
*The tell:* The team says "we're protected against injection because we have WAF rules" or "we're protected against privilege escalation because we have logging and alerting." These are compensating controls — they assume the attack may occur. Treating them as structural leads to under-investment in the actual structural fix.
*Fix:* For any control you call structural, apply the pressure test: is there any realistic scenario in which an attacker succeeds despite this control? If yes, it is compensating. Structural controls admit no such scenario for the specific threat class they address. When in doubt, classify as compensating and treat residual risk accordingly.

**Pitfall 4: Ignoring residual risk**
*The tell:* The disposition table has a mitigation column but no residual risk column. The team believes that applying a control means the threat is handled. No one asks what attack scenario still works after the control.
*Fix:* Make residual risk a mandatory field. For every mitigation, write one sentence describing the attack that still works. If the residual is non-trivial, either add a second control or write an explicit decision record accepting the residual. Leaving it unnamed means you are accepting it without knowing you are.

**Pitfall 5: Adding controls so heavy they get bypassed**
*The tell:* A security control that causes significant developer friction, significant latency, or significant operational overhead quietly gets disabled in staging environments, turned off during incidents, or worked around by engineers under deadline pressure. Nobody updates the threat model.
*Fix:* Before committing to a control, ask: will this control still be in place and calibrated correctly in eighteen months? If it requires constant maintenance or imposes enough friction to generate workaround pressure, it will degrade. Prefer controls with low ongoing maintenance burden. Lighter controls that stay on are better than heavy controls that get bypassed.

**Pitfall 6: Mitigations that live only as intentions with no test**
*The tell:* The threat model says "input will be validated before database access." The code review approves it. Six months later, a new contributor adds a fast-path that skips the validation layer, because it was a convention in documentation rather than an enforced constraint. Nobody catches it until an incident.
*Fix:* Every mitigation gets a verifiable check at merge time. A linter rule, an integration test, a CI assertion, a security test that fails if the control is removed. The check is the difference between a mitigation that degrades silently and one that catches its own regression.

---

## Terms used

- **Disposition** — the chosen response to a ranked threat: mitigate, eliminate, transfer, or accept. A disposition is a decision, not a category — it requires a rationale and an owner.

- **Mitigate** — to add a control that reduces a threat's likelihood or impact without eliminating the threat class entirely. Always leaves residual risk.

- **Eliminate** — to redesign so a threat cannot occur at all. Preferred over mitigation when affordable because it removes the ongoing maintenance burden and residual risk.

- **Transfer** — to move a risk's consequences to a party better positioned to hold them, such as a managed provider, a specialized service, or an insurer. The threat remains; your exposure to consequences changes.

- **Accept** — to decide that a residual risk is tolerable and record that decision explicitly with an owner and a revisit date. Not the same as ignoring or forgetting.

- **Residual risk** — the risk that remains after a control is applied. Every mitigation leaves residual risk; naming it makes the implicit acceptance explicit.

- **Structural control** — a control that makes a threat impossible by construction for a specific vector. Parameterized queries for injection, an egress proxy for SSRF. Does not require an attacker to fail — they simply cannot succeed via that path.

- **Compensating control** — a control that assumes a threat may occur and limits damage or increases detection. Rate limiting, monitoring, encryption at rest. Valuable as defense in depth, but not a substitute for structural controls.

- **Defense in depth** — layering controls so that a single bypass does not equal compromise, with structural controls at the core and compensating controls in surrounding layers.

- **Decision record** — a written note capturing a risk decision: what was decided, why, who owns it, and when it gets revisited. The artifact that separates genuine acceptance from silent neglect.

- **Risk owner** — the named person accountable for an accepted risk: monitoring the context for changes that invalidate the acceptance, and triggering re-evaluation when warranted.

- **Verifiable control** — a mitigation tied to something testable — an exploit test that flips, a CI assertion, a linter rule — so that if the control is removed or broken, the regression is caught automatically rather than discovered in an incident.

---

## Going deeper

**Read:**
- The classic framing for risk treatment options appears in ISO 27001's risk treatment clause and in NIST SP 800-30's risk response section. Neither requires you to read the full standards — the risk treatment taxonomy sections are short and clarifying, particularly for distinguishing transfer and accept from each other.
- The OWASP Proactive Controls catalog is a useful companion for the eliminate/mitigate decision: it shows which threat classes have structural solutions (controls that remove a class) versus which require layered compensating controls.
- Gary McGraw's writing on software security architecture makes the structural-vs-compensating distinction in terms of "design-level" versus "implementation-level" controls — a framing that maps cleanly to this lesson's vocabulary.

**Practice:**
- Take the disposition table template and apply it to a second threat set — ideally one from a different tier (try a Rung 6 risk-ranked list from a colleague or from a past project). Notice which threats you reflexively mitigate when elimination was available, and which "accepted" risks lack a written record.
- For any existing system you know well, audit three controls that are currently in place. Classify each as structural or compensating. Name the residual risk each one leaves. If any are described as structural but fail the pressure test (you can describe a scenario in which an attacker succeeds despite the control), reclassify them.
- Write a decision record for an accepted risk in your current project. The discipline of filling in all fields — especially "what would change this decision" and a revisit date — is harder than it looks and worth practicing.

**Bridge to Rung 8:**
A disposition record is worthless if it lives only in a threat model document that no one reads after the design review. Rung 8 asks: how does a disposition become a fact about the system rather than an intention? The answer requires wiring dispositions into the artifacts that actually govern how the system gets built and changed — design docs, tickets, tests, and the CI pipeline. A mitigation with a verifiable check (the thing you defined in Step 6 of the workflow) is a seed of that wiring. Rung 8 is the practice of making every disposition seed grow into something the system enforces on itself, automatically, every time code ships.
