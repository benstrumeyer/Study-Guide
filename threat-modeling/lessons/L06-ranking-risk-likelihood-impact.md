# Ranking Risk — Likelihood × Impact

> **You can't fix everything at once — so sort by how bad and how plausible, then make a call.**

**Tier:** Intermediate  ·  **Lesson handle:** The rung-5 threat list ranked with coarse likelihood/impact bands, sorted into fix-now / fix-later / accept, with a paragraph defending the top and bottom rankings and one threat re-ranked after reconsideration.

---

## Intuition

Picture the trauma bay of a busy emergency department on a Saturday night. Twelve patients arrive in forty minutes. The triage nurse does not treat them in the order they walked in. She does not treat the most interesting case first, or the patient who is yelling the loudest, or the one whose injury sounds the scariest when described out loud. She sorts by two axes — how severe is this, and how urgent is this — and then she makes a call: resuscitation room immediately, treatment room within ten minutes, waiting room with a check every hour. That sorting is not a medical verdict. It is a judgment call under uncertainty, made with imperfect information, that allows the whole department to function instead of freezing while everyone debates who to help first. She will re-triage the waiting-room patient if his color changes. The ranking is not permanent; it is current best judgment.

Now picture a weather forecast. A good meteorologist does not say "there is a 73.2% chance of rain tomorrow at 2:47 PM." She says "high chance of afternoon showers." That number sounds more precise, but it is not more honest — the model uncertainty swamps any claim to one-decimal-place accuracy. The qualitative band captures what the data actually supports. Anyone who tells you their threat list has been ranked on a scale of 1–10 with two decimal places has not done more rigorous work than the person with three bands. They have just hidden their guesswork behind arithmetic.

Ranking threats is triage. You take the raw list that came out of your feature threat review (rung 5), and you sort it by two independent questions: how plausible is this, and how bad would it be? Then you combine those into a rough rank and split the list into three buckets: fix now, fix later, accept. The whole exercise is in service of making decisions — not producing a perfect rank, not proving you were thorough, not covering yourself. The payoff is that when you walk out of the room, every threat has a bucket, someone is responsible for each bucket, and nothing fell through because it was hard to think about.

---

## What's actually happening

### Risk ≈ likelihood × impact, informally

Risk is not a thing you can measure directly. It is a concept that combines two other estimates — how probable is the bad outcome, and how much would it hurt — into a single ordering signal. You do not need a formula. The informal version is: a likely thing with small harm is a lower priority than an unlikely thing with catastrophic harm, and a very likely thing with very large harm goes to the top of the stack immediately. That mental model gets you most of the way there.

The multiplication metaphor is useful because it makes two important things visible. First, either factor alone can dominate. A threat that is near-certain but trivially reversible (someone can enumerate your public list of product categories) might land lower than a threat that is improbable but catastrophic (a credential compromise that exposes your entire customer table). Second, a zero in either dimension effectively removes a threat from consideration — something that is technically possible but for which you have eliminated every attacker path has a likelihood that rounds to negligible, regardless of how bad it would theoretically be. This is why controls already in place matter: a threat that exists on paper but is behind three working mitigations is not the same risk as one with no controls at all.

You are not doing actuarial mathematics. You are doing ordered judgment. The result does not need to survive a statistics audit; it needs to survive a ten-minute conversation with your tech lead.

### Likelihood factors

Likelihood asks: if an attacker in the relevant persona tried this, how probably would it succeed, and how often would they try?

**Surface exposure** is the first dial. Is this threat path reachable from the public internet, from any authenticated user, from a specific role, or from someone with physical access to a server? The more restricted the starting position, the lower the likelihood. A stored cross-site scripting payload in a field only editable by admins is far less likely to reach victims than one in a field editable by any registered user.

**Required attacker skill** is the second dial. Some attacks are commodity — they are packaged in off-the-shelf tools, covered in tutorial blog posts, and require no custom research. An attacker who has decided to target your application can execute them immediately. Other attacks require original vulnerability research, months of reconnaissance, or custom exploit development. The commoditization of an attack technique dramatically increases likelihood, regardless of how impressive the technique sounds in a textbook. An automated credential-stuffing attempt against your login endpoint is a near-certain regular occurrence. A novel side-channel attack against your specific hardware configuration is a remote theoretical.

**Already automated** is the third dial, and it is really a special case of required skill. Some threats are not just technically feasible but are being actively attempted against every internet-facing service all the time. Brute-force login attempts, dependency vulnerability scanning, and injection probes are not hypothetical; they are ambient. If your surface is exposed and the attack is automated, your likelihood band is high regardless of whether you have ever been specifically targeted.

The combination of these three factors gives you a band. You are not computing a number. You are asking: is this high, medium, or low? High means motivated, capable, and likely-to-try attackers can reach this with commonly available tools. Medium means some barrier exists — attacker skill, access restriction, or novelty. Low means the path requires unusual capability, highly restricted access, or attack techniques that are not yet widely available.

### Impact factors

Impact asks: if this threat succeeds, how bad is it really?

**Blast radius** is how far the damage propagates. A vulnerability that leaks a single user's preference settings on request has a blast radius of one record. A vulnerability in a shared session cache that allows arbitrary session fixation has a blast radius of every active user. A vulnerability in an admin API that allows schema modification has a blast radius of the entire data model. Always ask: if this goes wrong at scale, what is the worst reasonable outcome?

**Data sensitivity** is about what kind of information is at stake. Public metadata and internal counters are low sensitivity. Personal information — names, emails, behavioral records — is higher. Financial data, credentials, health information, and anything with regulatory significance (data subject to a specific compliance regime) are at the top. Sensitivity is not just about embarrassment; it is about the actual harm caused to real people if the data escapes and the legal and contractual consequences to your organization.

**Reversibility** asks whether you can undo the harm. A threat that allows an attacker to read data cannot be undone once the read happens — you cannot un-expose information. A threat that allows corruption of a database can sometimes be mitigated by restoring from backup, which introduces downtime and data loss but is at least bounded. A threat that poisons a machine-learning training set or injects data that gets propagated to downstream systems may be irreversible in practice. Irreversibility pushes impact up.

**Regulatory and reputational weight** is a real factor even though it is not purely technical. A threat that results in a breach of specifically regulated data (health records, payment data, personal data with notification requirements) carries consequences beyond the immediate technical harm — fines, mandatory disclosures, loss of certifications, press coverage. These downstream consequences are part of the impact estimate. You do not need to quantify them to a dollar figure; you need to acknowledge they exist and let them influence your band.

### Coarse bands and why false precision is dishonest

You will be tempted — or someone on your team will push you — to assign numeric scores. "Rate likelihood from 1 to 10 and impact from 1 to 10, then multiply." This feels more rigorous. It produces a number. Numbers feel authoritative. But consider what you actually know: you estimated likelihood from a few minutes of conversation about attacker skill and surface exposure. You estimated impact from a rough sense of blast radius and data sensitivity. Neither of those estimates was measured. Neither has an error bar. Multiplying two guesses produces a precise-sounding guess, not a measurement.

Worse, numeric scoring invites false comparisons. A threat scored 7.4 looks meaningfully different from one scored 6.9, but your estimates do not support that distinction. It implies a level of accuracy that would require actuarial data you do not have. It gives your ranking false authority — people treat the number as a fact and stop interrogating the underlying reasoning, which is where all the insight lives.

Qualitative banding is more honest and, in practice, just as useful. High/medium/low for likelihood crossed with high/medium/low for impact gives you nine cells. You can collapse those nine cells into a three-level priority order without any arithmetic. High likelihood and high impact is unambiguously your top priority. Low likelihood and low impact is unambiguously your bottom. The interesting judgment calls live in the middle — medium/medium, high/low, low/high — and those are exactly where you want your team's conversation focused, not on whether something is a 6.8 versus a 7.1.

The three-band system also survives honest uncertainty. When you genuinely do not know if something is medium or high likelihood, you can say "probably medium, possibly high, let's keep it in view" without having to pretend you know whether it is a 5 or a 7.

### The fix-now / fix-later / accept split as the payoff

The point of ranking is not the rank itself. The rank is a means to an end. The end is sorting your threat list into three buckets that have different action implications.

**Fix-now** is the bucket for threats where the combination of likelihood and impact means you cannot ship or proceed without a control in place. These are the threats that, if they materialized the day after you deploy, you would have no defensible answer for. They block progress. Concretely, fix-now threats are those that land in the high-impact / high-likelihood cell, and often anything high-impact with even medium likelihood deserves serious consideration here.

**Fix-later** is the bucket for threats that are real, warrant a control, but do not block your current sprint. They get a ticket, an owner, and a revisit date. They are not forgotten or dismissed — they are deferred with intention. Medium likelihood / medium impact lives here most often, as does high likelihood / low impact (something annoying that will happen often but causes limited damage), and occasionally low likelihood / high impact when you judge the probability genuinely remote.

**Accept** is the bucket for threats that, after honest scrutiny, you decide to tolerate in their current form. This is not the same as ignoring them. Accepted risks are recorded explicitly — what the risk is, why you chose to accept it, who owns that decision, and when it gets revisited. A risk you can articulate and defend is a risk you have actually thought about. The distinction between accept and ignore is the written record. Accept without a record is just ignore with plausible deniability.

The three-bucket outcome is what you bring out of the room. Not a ranked table for its own sake, but three lists: what's blocking, what has a ticket, and what's written down as accepted. That is a set of decisions. That is what threat modeling is for.

### The canonical discriminator: exploitability over theoretical severity

When two threats are close in your ranking and you need to break the tie, the right question is almost always: which one is more readily exploitable in practice? A theoretically severe threat that requires compromising three other systems first, finding a race condition with a millisecond window, and having authenticated access to an endpoint only used by internal tools is less urgent than a moderately severe threat any external user can trigger with a single malformed request. Severity describes the worst case; exploitability describes what will actually happen to you.

This is why "trivial PII leak beats theoretical privilege escalation behind three other breaks" is a useful heuristic. A personally identifiable information exposure that requires nothing but knowing a user ID in a predictable format and hitting an unauthenticated endpoint is almost certain to be discovered and exploited. A privilege escalation that requires first compromising an admin account, then exploiting a race condition in a job queue, then issuing a correctly formatted internal RPC is possible but operationally remote. The PII leak ranks higher, even if a pure severity assessment would put privilege escalation above it.

Exploitability pulls together the likelihood side of your estimate — but it also corrects overweighting of scary-sounding names. "Privilege escalation" sounds serious. "Information disclosure" sounds mild. Neither name tells you the actual risk. The actual risk is: how hard is it to pull off, and how bad is the realistic outcome when someone does?

### Defending and re-ranking as judgment, not verdict

A ranking is an argument, not a finding. When you present your ranked list, you should be able to explain, in two or three sentences, why the top item is there and why the bottom item is there. If you cannot explain those, you have probably been doing pattern-matching rather than reasoning. "It involves the database so it must be high" is not reasoning. "An unauthenticated endpoint returns user records based on a sequential integer ID; any external actor can enumerate it, the data includes email addresses, and there's no rate limiting" is reasoning.

When someone challenges your ranking — and someone should, because disagreement surfaces evidence you missed — the right response is not defensiveness. It is to ask: what do you know that changes the likelihood or impact estimate? If a colleague points out that the endpoint you thought was public is actually behind an OAuth gate you didn't notice, your likelihood estimate drops. If a security engineer points out that the data in that store is also used for two-factor authentication seed values, your impact estimate rises. Re-ranking in response to new information is not weakness. It is the model working correctly.

The ranking is not a verdict you are defending in court. It is your current best judgment given what you know. Document the reasoning briefly, invite challenge, and update when challenged with substance.

### Two failure modes to avoid

**Gold-plating low risks** is the failure mode where a team spends significant engineering time eliminating a threat that, on honest analysis, has negligible likelihood or trivially bounded impact. This happens partly because some threats are technically interesting and partly because it is psychologically easy to work on the threat you understand. The cost is opportunity: every hour spent on a low risk is an hour not spent on a high one. A coarse ranking that honestly reflects this should make the wasted effort visible.

**Waving away hard high risks** is the opposite failure mode and the more dangerous one. Some threats are genuinely hard to address — they require rearchitecting a core pattern, negotiating a dependency change, or having a conversation about a design decision that someone senior made. It is tempting to under-rank these by finding reasons the attacker couldn't really get there, or by reclassifying the impact as lower than it honestly is. The tell is when your ranking conveniently places all the hard-to-fix items in the accept or fix-later buckets. A ranking that never produces uncomfortable fix-now decisions is probably not an honest ranking.

Both failure modes share a root cause: the ranking was made to serve the team's comfort rather than to map reality. The discipline of defending the top and bottom items out loud — explaining why they are where they are, to someone who will ask questions — is the best check against both.

---

## The workflow (copy this)

**Input:** The raw threat list from your rung-5 feature threat review.

**1. Take the raw list as-is.**
Do not sort, filter, or combine anything yet. Every threat from the review goes in. Resist the urge to pre-cut anything before ranking — that pre-cutting is the ranking, done silently and without scrutiny.

**2. Band each threat on likelihood.**
For each threat, ask three questions: How reachable is the attack path from the relevant attacker persona? How much skill or custom tooling does it require? Is this attack commonly automated or commodity? Assign a band: **H** (high), **M** (medium), or **L** (low). Write one phrase of reasoning next to each — not to show your work for its own sake, but because the phrase is the check against hand-waving. If you cannot write the phrase, you have not actually thought about it yet.

**3. Band each threat on impact.**
For each threat, ask: What is the blast radius if this succeeds? What is the sensitivity of any data at risk? Is the damage reversible? Are there regulatory or reputational multipliers? Assign a band: **H**, **M**, or **L**. Again, one phrase per entry.

**4. Combine into a rough rank.**
High/High goes to the top. Low/Low goes to the bottom. For everything in between, use the following rough order: High/Medium and Medium/High are next. Medium/Medium is middle. High/Low and Low/High depend on context — high frequency/low damage is often lower than low frequency/high damage, but not always. Look at exploitability as the tiebreaker: which one is more readily triggered by a realistic attacker right now?

**5. Sort into the three buckets.**
Go through the ranked list top to bottom and assign each threat a bucket: **Fix-now**, **Fix-later**, or **Accept**. The canonical question for fix-now is: "Would I be embarrassed to explain, the day after launch, why this had no control?" For accept, the canonical requirement is: you must write a sentence explaining why it is tolerable and who owns the decision.

**6. Defend the top and the bottom.**
Write one paragraph for the highest-ranked threat explaining, in plain language, why it earned that position. Write one paragraph for the lowest-ranked (accepted) threat explaining why you are comfortable leaving it in the accept bucket. Do this out loud in the room if you are in a group. It surfaces the assumptions.

**7. Re-rank where challenged.**
Invite one round of challenge. For each objection, ask what new information it introduces about likelihood or impact. If there is new information, update the band and let the rank change. If the objection is "but that sounds really serious," ask for the concrete evidence that changes the estimate. Document the final ranking with any re-ranking and the reason for the change.

---

## Produce the artifact

Your artifact is a ranked risk table with a short defense paragraph appended.

```
## Ranked Risk Table — [Feature Name]
[Date] · [Reviewer(s)]

| # | Threat (concrete attacker action)              | Likelihood | Impact | Rank  | Bucket     | Notes / Reasoning                                         |
|---|------------------------------------------------|------------|--------|-------|------------|-----------------------------------------------------------|
| 1 | External actor enumerates user records via     | H          | H      | 1     | Fix-now    | Unauthenticated endpoint, sequential IDs, no rate limit;  |
|   | predictable integer ID on GET /api/users/{id}  |            |        |       |            | email + display name exposed; trivial to automate         |
| 2 | Authenticated user escalates to org-admin role | M          | H      | 2     | Fix-now    | Role check only on create path, not on role-change path;  |
|   | by replaying role assignment request           |            |        |       |            | requires auth but no extra skill; blast radius is all org |
| 3 | Attacker replays expired password-reset token  | M          | M      | 3     | Fix-later  | Tokens have no server-side expiry; requires possessing    |
|   | to regain access after password changed        |            |        |       |            | an intercepted email; limited window but no current guard |
| 4 | High-volume unauthenticated search requests    | H          | L      | 4     | Fix-later  | Commodity automation; damage is latency/cost not data;    |
|   | exhaust search index quota                     |            |        |       |            | reversible; rate limit is straightforward, non-blocking   |
| 5 | Internal service reads audit log entries it    | L          | M      | 5     | Accept     | Service is internal-only, authenticated by mTLS, no       |
|   | does not own via overly broad log query scope  |            |        |       |            | external path; accept pending log-scope tightening in Q3  |

---

### Defense: Why threat #1 ranks first

[Threat #1] ranks first because both axes are unambiguous. The attack path starts at the public internet, requires no authentication and no special tooling — a basic loop over integers is sufficient — and the result is a bulk extraction of user emails and display names with no current control on rate or scope. The blast radius is every registered user. The data is directly personally identifiable. The attack is fully reversible in the sense that we can add a control, but the exposure of already-scraped records is not. No mitigating control is currently in place on this path.

### Defense: Why threat #5 is accepted

[Threat #5] is accepted because the access path requires a compromised internal service that is already authenticated via mutual TLS and has no external exposure. An attacker would first need to compromise a different internal service, which is out of scope for this feature's threat model. The impact if that prior compromise occurred is overly broad log access — a confidentiality concern — but the data in scope is operational logs, not personal records. We are recording this as accepted with a revisit attached to the Q3 log-scoping work.

### Re-ranking note

[Threat #3] was initially ranked below [threat #4] because the token replay requires email interception. During review, we noted that the tokens are also visible in browser history if the reset link is followed on a shared device, which removes the interception requirement and raises likelihood to M. Rank adjusted accordingly.
```

---

## Pitfalls

**Pitfall 1: Inventing precise numeric scores**
The tell: your ranking table has numbers like 7.4, 6.8, or 3.2. People are treating these as measurements rather than estimates.
Fix: Replace numeric scores with bands. If the team resists, ask them to explain what measured data produced the 7.4 versus 6.9 difference. The inability to answer is the argument.

**Pitfall 2: Ranking by scary-sounding name rather than exploitability**
The tell: "Privilege escalation" and "SQL injection" float to the top of every list regardless of whether the specific instance is realistic, while "information disclosure" threats with trivial paths sit near the bottom.
Fix: For each top-ranked threat, write the concrete attacker action and the concrete path. If you cannot write a specific sentence describing how a real attacker gets there from a realistic starting position, the rank is based on the category name, not the actual threat.

**Pitfall 3: Gold-plating cheap low-risk fixes**
The tell: The team spends the most time discussing a fix-later or accept-level threat because the fix is interesting or quick to implement. High-ranked threats are deferred because they are architecturally complex.
Fix: Use the ranked table as a forcing function. Address fix-now items before working on any fix-later item. If you find yourself implementing a fix for a fix-later item before the fix-now ones are done, stop and ask why.

**Pitfall 4: Ignoring high risks because the fix is hard**
The tell: All the fix-now items happen to be small, easy changes. The threats that would require real rework are in fix-later or accept.
Fix: Separate the ranking from the disposition. Rank first on likelihood and impact, then decide the bucket. If a high/high threat ends up in accept, that decision needs explicit executive awareness and a written record — it should not slide there silently because the fix felt expensive.

**Pitfall 5: Treating the ranking as final**
The tell: The ranked table is archived at design time and never revisited even as the system changes, new information emerges, or context shifts.
Fix: Attach a revisit trigger to every accept entry and at least a ticket to every fix-later entry. Threat rankings are current best judgment; they should be re-evaluated when mitigating controls change, when adjacent systems change, or on any time interval you deem appropriate for the risk level.

**Pitfall 6: Forgetting controls already present**
The tell: Threats are ranked as if no controls exist, inflating the likelihood band for things that already have solid mitigations in place.
Fix: Before assigning likelihood bands, note any existing controls on each threat. A threat behind a working control has lower effective likelihood than the same threat on an unprotected path. The ranking should reflect the current state of the system, not the threat in a vacuum. (Note that the residual risk — what remains after the control — is what you are ranking.)

---

## Terms used

- **Risk** — a threat weighted by how likely it is and how much it would cost; informally likelihood times impact.
- **Likelihood** — a qualitative estimate of how probable a threat is, considering exposure, required attacker skill, and whether the attack is already automated.
- **Impact** — a qualitative estimate of how much harm a threat would cause, considering blast radius, data sensitivity, reversibility, and regulatory weight.
- **Blast radius** — how far the damage from a successful attack spreads, from a single record to an entire dataset or system.
- **Data sensitivity** — how damaging exposure of given data would be, ranging from public metadata to credentials or personal data with regulatory significance.
- **Reversibility** — whether the harm from an attack can be undone after the fact.
- **Qualitative banding** — rating risk in coarse ordinal levels (high/medium/low) rather than invented precise numbers.
- **False precision** — assigning exact numeric scores to estimates that were never measured, implying more rigor than the underlying data supports.
- **Exploitability** — how readily a vulnerability can actually be exploited in practice, used to prioritize over theoretical severity.
- **Fix-now / fix-later / accept** — the three-way disposition of a ranked threat list: what to address immediately, what to defer with a ticket, and what to consciously tolerate with a written record.
- **Residual risk** — the risk that remains after a control is applied, which is the risk you are actually ranking and implicitly accepting.
- **Disposition** — the chosen response to a ranked threat: what bucket it goes into and what action (if any) follows.

---

## Going deeper

**Read:** Look into published writing on qualitative risk assessment in security contexts, and specifically into why DREAD-style scoring (a numeric scheme once used at Microsoft that assigned scores across multiple axes) has been largely retired by practitioners who used it. The critiques of DREAD are a compact, practical education in why false precision in threat ranking causes real problems. The same critiques apply to any scheme that multiplies ordinal scores. Understanding the criticism will make you a better defender of the qualitative approach when someone on your team pushes for "more rigor."

**Practice:** Take a second raw threat list — either from a different feature review you have done or from a practice scenario — and rank it from scratch. Time yourself. The goal is to get a complete coarse ranking with defenses for the top and bottom in under twenty minutes. Speed is not the point; the point is discovering where you hesitate, which is where your model is thin.

**Examine your assumptions about existing controls:** Go back to a threat you rated low or medium likelihood because a control is already in place, and ask: how confident am I that control is actually working? Is it tested? Is it enforced in all paths? A control you cannot verify is weaker than you assumed. This connects directly to rung 8, where controls become verifiable by construction.

**Bridge to Rung 7:** You now have a ranked list and three buckets. The fix-now bucket contains threats that need something done about them before you ship. But "do something about it" is not a complete answer. Rung 7 asks the next question: what exactly is the right response? There are four fundamental options — mitigate, eliminate, transfer, or accept — and they are not equivalent. Choosing the wrong one for a given threat wastes effort, creates false confidence, or leaves residual risk you did not intend to carry. The ranked list you just produced is the input to that decision. Everything in fix-now needs a deliberate disposition, not just a vague intention to "add a control."
