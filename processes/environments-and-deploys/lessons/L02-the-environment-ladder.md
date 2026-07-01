# The Environment Ladder — local, dev, staging, prod

> Four rungs — local, dev, staging, prod — each existing to catch a different class of mistake before it reaches real paid participants.

**Tier:** Beginner · **Lesson handle:** A one-page table showing each environment's name, purpose, who may touch it, what data it holds, and one example of the class of mistake it is designed to catch.

---

## Intuition

Think about how a play comes to life. A playwright drafts scenes at a desk — crossing things out, rewriting dialogue, testing ideas with no audience and no consequence. Then the cast gathers for a read-through around a table: they say the lines aloud for the first time, catch places where a speech doesn't land, find blocking problems before anyone builds the set. Weeks later comes the full dress rehearsal — costumes, lights, every cue run in order, the whole machine turning as if opening night were real. Only then does the curtain actually go up in front of a paying audience.

Every professional theater production moves through those four phases because each one catches a different class of mistake cheaply. A rewrite at the desk costs an hour of the playwright's time. The same rewrite discovered mid-dress rehearsal costs a company of thirty people an evening. Discovered on opening night, it costs the production's reputation. The same economics hold in software, but the stakes at Interpret are sharper: the "audience" is real paid research participants — including minors whose data carries COPPA exposure — and the "performance" involves real money (incentive payments), real consent records, and in some workflows real biometric video. Getting it wrong on the equivalent of opening night is not just embarrassing; it is legally and ethically serious.

The environment ladder is the industry's name for the playwright's four phases, translated into software. Local is the desk. Dev is the read-through. Staging is the dress rehearsal. Prod is opening night — and it stays opening night every single night.

---

## What's actually happening

**Local — the writer's desk**

Local is your laptop. It runs entirely inside your own machine, isolated from everyone else. The database is a local Postgres instance (or an in-memory SQLite, or a Docker container that disappears when you close the lid). The third-party services — survey platform, incentive-payment processor, CRM — are either mocked out (a fake API that returns canned responses) or pointed at sandbox accounts the vendor provides for development. The data is invented: participants named "Test User 1" with email addresses like `test@example.com`, incentive balances of exactly $0.00.

The purpose of local is to let a developer think fast. You change a line of code, reload the browser, and see what happened. You don't need anyone's permission. You don't need network access. You can break things freely because nothing real is attached. The class of mistake local catches is the syntactically broken, the obviously wrong, the typo in the query — things that fail immediately the first time you try them.

**Dev — the read-through**

Dev (sometimes called "development" or "sandbox") is the first shared environment. It lives on a real server — often an automatically deployed branch in a cloud host — and multiple people can see it at once. The database here is throwaway: engineers seed it with fake participant records, run automated tests against it, and don't care if it gets wiped. Integrations point at vendor sandbox or staging accounts.

What dev adds that local cannot provide is the collision between people. Two engineers discover their changes conflict. A QA tester finds a flow that only breaks when it runs against a real network. A product manager previews a feature without having to set up a local environment. The class of mistake dev catches is the integration bug — code that works in isolation but breaks when it meets another piece of the system.

**Staging — the dress rehearsal**

Staging is the dress rehearsal, and it is the most important environment you will ever explain to a non-technical stakeholder. Its single rule is: it must be shaped exactly like production. Same infrastructure tier. Same database engine and version. Same third-party integrations — but pointed at sandbox or test accounts, never at real vendor production credentials. The data in staging is synthetic but realistic: it has the same volume, the same column shapes, the same edge cases as real participant records. It contains no actual PII.

The purpose of staging is to catch the class of mistake that only appears at prod-scale, prod-shape. A migration that takes three seconds on a small local database might lock a table for forty seconds on a table with two million rows. A webhook handler that works fine in dev might fail silently when the vendor's staging environment sends a payload formatted slightly differently than the mock did. These bugs are invisible until you run them against something that looks like the real thing — and staging is the last place you can find them before the real thing is at risk.

**Prod — opening night, every night**

Production is where real participants live. It holds real consented PII, real payment records, real COPPA-covered data for minors, real biometric video. Every action taken in production has legal weight, financial weight, and — for a research panel whose entire value is the trust of real people — reputational weight. A participant who receives a duplicate incentive payment or has their survey response overwritten by a bad migration is not a test case; they are a person Interpret made a commitment to.

Prod is not a place for experimentation. It is not where you "just quickly check" a configuration change. It is not where you debug a problem by trying things. Every change that lands in prod should have already run successfully in staging. The change arriving in prod should be, in every meaningful sense, the exact change that ran in staging — not a re-typed version of it, not an approximation.

**Who touches what**

The permission model follows directly from the stakes. Any developer can modify their local environment freely; that's the point. Dev is usually open to the whole engineering team and can be accessed by QA. Staging is typically restricted to engineers and QA; a product manager might have read access to review behavior, but no one is directly running database queries or editing config files there. Prod is locked. Access is granted on a least-privilege basis, changes require a formal process, and anything touching the database requires a reviewed migration file — never a manual query run ad hoc.

This is not bureaucracy for its own sake. It is the same logic as requiring a surgeon to wash hands before entering an operating room. The friction exists because the cost of contamination in that room is catastrophically higher than in any other room in the hospital.

**The cardinal sin**

The cardinal sin of software operations is doing work on prod that belonged on a lower rung. It has a hundred forms: "I'll just quickly fix this typo in the database directly." "The change is so small, I'll deploy straight to prod without staging." "I tested it locally, that's basically the same thing." Every one of these sentences has preceded a serious incident somewhere. The temptation is always strongest when time is short — which is precisely when the risk of a mistake is highest and the capacity to recover from it is lowest. Prod is sacred. Not as a slogan, but as a structural commitment that holds even when it's inconvenient.

---

## The workflow (copy this)

```
1. Write the change locally.
   → Verify: it works on your machine against fake data.

2. Push to dev.
   → Verify: automated tests pass; QA can preview; integration
     mocks behave correctly.

3. Promote to staging.
   → Verify: behavior is correct against prod-shaped infrastructure
     and realistic synthetic data; migrations run cleanly; no
     silent failures in third-party sandbox integrations.

4. Promote to prod.
   → Only after staging sign-off. The artifact deployed to prod
     is the same artifact that passed staging — not a rebuild.
```

Before each promotion, ask: "What class of mistake am I counting on the next environment to catch?" If you cannot name one, you may be skipping a rung in your head.

---

## Produce the artifact

Create a one-page table with five columns and four data rows (one row per environment). The columns are:

| Environment | Purpose (one sentence) | Who may touch it | What data it holds | One class of mistake it catches |
|---|---|---|---|---|

Fill every cell concretely. Use Interpret's shape as your framing — the data column should reference participant records, payment data, PII, and biometric video where appropriate. The "who may touch it" column should reflect least-privilege thinking: be specific about roles (developer, QA, product manager, operations owner, nobody-without-approval).

This table is the artifact you would hand to the interviewer if she asked: "Walk me through how a code change gets from an engineer's laptop to our participants."

---

## Pitfalls

**Pitfall 1 — "Staging is close enough to prod."**
Close enough is not the same as identical. If staging runs on a smaller database instance, you will not catch performance-related bugs. If staging uses a different version of the survey platform's API than prod, you will not catch integration-format bugs. "Close enough" gives you false confidence — the most dangerous kind.

**Pitfall 2 — Letting real PII into lower environments.**
It is tempting to seed staging with a copy of the production database because it's realistic and easy. Don't. A data breach from a staging environment that was holding live participant records is legally indistinguishable from a breach from production. Synthetic data must be realistic enough to catch bugs; it must never be the real thing.

**Pitfall 3 — Treating prod as the place to debug.**
When something breaks in production, the instinct is to log into the server, poke at configuration, run a quick fix. Every ad-hoc change made directly to prod is a change that was never tested, never reviewed, and leaves prod in a state that no lower environment reflects. The correct move is to reproduce the problem in staging, fix it there, and promote the fix.

**Pitfall 4 — Bypassing staging when "it's urgent."**
Urgency is exactly when you most need staging. A bad fix deployed under time pressure to prod — without staging validation — can turn one problem into two. The environment ladder exists precisely for high-stakes moments, not just routine changes.

**Pitfall 5 — Leaving dev permanently broken.**
If dev is always broken, engineers stop trusting it and start doing more work in prod (or locally, which hides integration problems). Keeping dev green is a team discipline, not a nice-to-have.

---

## Terms used

**Environment** — A named, isolated instance of the application with its own infrastructure, configuration, and data, used for a specific phase of the development process.

**Local** — The developer's own machine; fully isolated, no real data, changes are private until pushed.

**Dev (Development / Sandbox)** — The first shared environment; throwaway data; used for integration testing and team collaboration during active development.

**Staging** — A production-shaped environment used as a final dress rehearsal before changes go live; holds synthetic but realistic data, no real PII.

**Production (Prod)** — The live environment serving real participants; holds real PII, real payment data, biometric video, and other sensitive records; every action has legal and financial weight.

**PII (Personally Identifiable Information)** — Any data that can identify a real person: names, email addresses, payment records, survey responses tied to a real participant.

**COPPA** — The Children's Online Privacy Protection Act; governs the collection and handling of data from users under 13. At Interpret, where the GEG panel can include minors, COPPA exposure makes data-handling mistakes in prod especially serious.

**Least-privilege access** — The principle that a person or system should have exactly the access they need to do their job and no more; applied here as the rule that lower environments have broader access and prod has the narrowest.

**Promotion** — Moving a validated, tested artifact from one environment to the next rung up the ladder, without rebuilding or re-typing the change.

**Synthetic data** — Invented data designed to mimic the shape, volume, and edge cases of real data without containing any actual PII. Used in staging to make tests realistic while keeping the environment safe.

**Throwaway data** — Data in dev that is expected to be reset, wiped, or overwritten freely; it has no durability guarantee and no connection to real participants.

---

## Going deeper

The environment ladder is the foundation on which everything else in this guide rests. Environment parity (Rung 3) is about making sure staging actually earns its status as a dress rehearsal. Config and secrets management (Rung 4) is about how each environment gets its own credentials without those credentials being baked into code. The "build once, promote many" principle (Rung 5) is about making sure the artifact that passed staging is provably identical to the one that lands in prod — eliminating the entire class of "but it worked in staging" failures caused by rebuilding.

If you take one thing from this lesson: the environment ladder is not a bureaucratic obstacle. It is a series of cheap rehearsals for an expensive opening night. Every rung exists because someone, somewhere, skipped it and paid a price that was not worth paying. At Interpret, where the panel's trust is the product, and where real people's consented data is held in your care, skipping a rung is not a technical decision — it is an ethical one.
