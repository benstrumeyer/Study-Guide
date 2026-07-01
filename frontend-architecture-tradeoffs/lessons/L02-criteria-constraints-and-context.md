# Surfacing the Real Criteria and Constraints
> **Know what you are optimizing for before you pick anything**: Most bad architecture decisions come from optimizing for the wrong criterion, not from picking the wrong tool.

**Tier:** Beginner  ·  **Lesson handle:** Write a weighted criteria sheet for one concrete project — each criterion with a weight, a source, and how it would be measured — and identify the single binding constraint.

---

## Intuition

Imagine you are helping someone buy a car. They hand you a one-page description: "I need something reliable for getting to work and back, I have two kids, and I try to keep expenses down." You could spend an hour comparing sedans on horsepower. But then they mention, almost in passing, that they live on a dirt road that floods in spring. That one detail — the road — is the binding constraint. Everything else is secondary. A sedan with great fuel economy fails immediately; you are now shopping for ground clearance first and everything else second.

Frontend architecture briefings read exactly like that car description. The stated goals are vague and friendly ("fast, reliable, easy to maintain"). The binding constraint is usually buried in a subordinate clause, delivered as an aside in a meeting, or not stated at all — it lives in someone's head as an obvious assumption. The entire discipline of surfacing criteria and constraints is the art of finding the dirt road before you start comparing cars.

The flip side is equally important: not every goal is a constraint. "We want it to be fast" is a goal. "Our SLA requires a Lighthouse performance score above 85 on a simulated 4G connection, or the contract gets reviewed" is a criterion with a source, a threshold, and a measurement method. Most teams operate on goals. Staff engineers operate on criteria.

---

## What's Actually Happening

When you receive an architecture brief — whether it is a PRD, a Slack message, or a hallway conversation — it contains several overlapping types of information that are easy to conflate.

### The four sources of requirements

Every frontend requirement originates in one of four places:

**1. Users.** What the person using the interface actually needs in order to accomplish their goal. These are often understated in briefs because product managers assume them. "People need to find their order history quickly" is a user requirement. Users do not care what rendering strategy you choose; they care about the outcome: speed, clarity, reliability, accessibility.

**2. Business.** What the organization needs in order for the product to generate value. Time-to-market, conversion rate, SEO ranking, revenue attribution, compliance with regulations. Business requirements are often stated as deadlines ("ship before Q3 budget review") or targets ("10% improvement in activation rate"). They frequently disguise themselves as technical requirements.

**3. Team.** What the engineering team can realistically build and maintain given its size, skill set, and runway. A brilliant microservices micro-frontend architecture is a liability if the team has four engineers, two of whom are contractors rotating out in six weeks. Team constraints are the most politically sensitive and therefore the most frequently suppressed in briefs.

**4. Platform.** What the deployment environment, existing infrastructure, and third-party integrations permit or require. A company already running on a particular CDN, an existing auth system everyone depends on, a design system the company has spent three years building — these are platform constraints. They show up as "we use X" statements that feel like neutral facts but are often load-bearing decisions.

### Functional requirements vs. quality attributes

A functional requirement describes what the system does: "Users can filter their invoice list by date range." A quality attribute describes how well it does it: "The filter results must appear within 200ms on a median consumer device." Both are requirements. Both need to end up on your criteria sheet.

Quality attributes have a formal taxonomy. The most important ones for frontend work:

- **Performance**: Load time, interaction latency, Core Web Vitals, time-to-interactive. Always specify the measurement device, connection, and percentile.
- **Accessibility**: WCAG conformance level (A, AA, AAA), specific assistive technology support, screen reader compatibility.
- **Security**: Authentication requirements, data exposure rules, CSP headers, third-party script policy.
- **Operability**: Error observability, feature flags, A/B testing support, rollback capability, deployment frequency.
- **Maintainability**: Onboarding time for new engineers, test coverage expectations, code ownership clarity.
- **Time-to-market**: Hard deadlines, milestone dependencies, dependencies on other teams.

Each of these is a dimension along which a solution can be better or worse. The criteria sheet forces you to name which ones apply, how much they matter relative to each other, and how you will measure them.

### Weights: relative importance, not scores

Weighting criteria is not about scoring technology options — that comes in L03. It is about forcing clarity among stakeholders about what actually matters more when things trade off. "We want it to be fast AND accessible AND cheap AND fast to build" is the default answer everyone gives. Weighting makes the implicit priorities explicit: if performance and time-to-market conflict, which wins? You need the answer before the conflict arises, not during a code review at midnight.

A practical weighting system uses three tiers:

- **Must-have (binding constraint)**: The system cannot ship without satisfying this. It is not a preference. It is a gate.
- **Should-have (primary criterion)**: Strongly preferred. Solutions that miss this need to justify it explicitly.
- **Nice-to-have (secondary criterion)**: Valuable if achievable at low cost. Sacrificed first when tradeoffs arise.

Numerical weights (1–10, percentages, MoSCoW) are fine, but they often create false precision. The tier system forces you to have a real conversation about what a must-have actually means, which is where the value lives.

### The binding constraint

Every non-trivial project has one criterion that secretly decides most of the real choices. This is the binding constraint. It is called "binding" because it constrains the solution space more than any other single factor: options that fail on the binding constraint are eliminated regardless of how well they perform on everything else.

Common examples:

- "We need to launch in six weeks" (team runway is binding — you cannot choose technology you do not already know)
- "The app must render on government agency devices running IE11" (browser compatibility is binding — it eliminates most modern bundling options)
- "This is a public health tool and it must meet WCAG 2.1 AA" (accessibility is binding — the rendering and styling choices all flow from it)
- "The content must be indexable by Google, and 70% of our revenue is organic search" (SEO is binding — you are now on SSR/SSG regardless of framework preference)
- "We are acquiring a company that already has a React 16 codebase we need to integrate with" (existing platform is binding — library choices must compose with that system)

The binding constraint is often the last thing mentioned in a brief. People save the hard thing for last, or they mention it as if it is obviously understood. Your job is to pull it to the top.

### Inherited assumptions and resume-driven preferences

A large fraction of the "requirements" in any brief are not requirements at all. They are inherited assumptions — things that were true of the last project, or were decided once and never revisited — and resume-driven preferences, which are things an engineer on the team wants to use because they find them interesting.

Neither of these is automatically wrong. Sometimes the inherited assumption is correct. Sometimes the engineer's preferred tool is the right one. The problem is that they arrive disguised as requirements ("we use React" stated as a constraint when the team has no actual React commitment) and distort the criteria sheet before you start.

The test for an inherited assumption: "What happens if we do not do this?" If the answer is "nothing bad, we just always have done it this way," it is an assumption, not a requirement. Document it as such.

The test for a resume-driven preference: "Who benefits if we choose this?" If the primary beneficiary is the engineer proposing it, and the user/business/team benefit is speculative, treat it as a preference with low weight until evidence appears.

---

## The Workflow (copy this)

Run this procedure once per architecture decision you are about to make. It takes 30–90 minutes depending on project complexity. Do it before you open a browser tab to compare frameworks.

**Step 1: Collect the raw brief.**
Gather every artifact you have: the PRD, the Slack thread, the design mockups, the existing codebase, the meeting notes, any SLAs or legal requirements. Print or paste them somewhere you can annotate.

**Step 2: Highlight every statement that implies a preference or requirement.**
Go through the brief and highlight anything that sounds like a constraint, a goal, a deadline, a platform fact, or a team capability. Do not filter yet. Just collect. Look especially for:
- Numbers ("within 200ms," "by end of Q3," "fewer than 3 engineers")
- Superlatives ("as fast as possible," "must be fully accessible")
- Existing tools named as facts ("we use Postgres," "it's on Vercel," "we have a design system")
- Implied audiences ("our users are mostly on mobile," "it's B2B, so our users are on laptops")

**Step 3: Tag each statement with its source.**
For every highlighted statement, note where it came from: User, Business, Team, or Platform. If you are not sure, that is a signal to ask.

**Step 4: Translate each statement into a criterion.**
Fuzzy goals become measurable criteria. Each criterion needs:
- A name (one to four words)
- A source (User / Business / Team / Platform)
- A threshold or description of "good enough"
- A measurement method (how will you know if a solution meets this?)
- A weight tier (Must / Should / Nice)

Examples of translation:

| Raw statement | Criterion | Source | Threshold | Measurement | Weight |
|---|---|---|---|---|---|
| "It has to be fast" | Load performance | User | LCP < 2.5s on 4G median device | Lighthouse CI in merge pipeline | Should |
| "We need SEO" | Search indexability | Business | All product pages crawlable, content in HTML | Screaming Frog crawl + Googlebot rendering test | Must |
| "We only have six weeks" | Delivery timeline | Business | Shipped by [date], feature-complete | Calendar | Must |
| "We already have a design system" | Design system compatibility | Platform | New components use existing tokens; no parallel system | Manual audit at PR review | Should |
| "The team knows Vue" | Team familiarity | Team | No new framework learning curve | Team survey / knowledge check | Should |

**Step 5: Challenge the must-haves.**
For every criterion you tagged as Must, ask: "What is the actual consequence of not meeting this?" If the answer is vague ("it would be bad"), push for specifics. If the answer is concrete and severe ("we lose the contract," "we are legally non-compliant," "the product cannot launch"), it is a genuine binding constraint. If the answer is soft, demote it to Should and note the reason.

**Step 6: Find the binding constraint.**
Review the Must-have list. Ask: "If I could only satisfy one of these, which one eliminates the most candidate solutions?" That is your binding constraint. Write it at the top of the sheet and circle it. Every option you evaluate in the next step must clear this bar first.

**Step 7: Prune inherited assumptions and preferences.**
Review the full list and apply the two tests above. For any statement that fails the test, either remove it from the criteria sheet or explicitly demote it to a note: "Preference, not requirement — included at low weight."

**Step 8: Share and get sign-off.**
Send the criteria sheet to the stakeholders whose requirements you captured. The goal is not consensus — it is confirmation. You want them to tell you if you missed something, misweighted something, or misunderstood a constraint. This step takes one email or one 15-minute meeting and it prevents weeks of rework.

---

## Produce the Artifact

Here is a concrete scenario and a filled-in criteria sheet as a model. Then, a blank template you fill in for your own project.

### Scenario: Internal analytics dashboard for a SaaS company

**The brief (as received):**
"We need a new dashboard for our internal ops team — maybe 40 users total. They need to see customer health metrics, usage data from our data warehouse, and be able to drill down into individual accounts. We've talked about making it accessible to customers later, but that's not confirmed. It needs to look reasonably good — we have a Figma design system. Engineering-wise we have three frontend engineers, one of whom is part-time. Our backend team uses Python/FastAPI and they're already building the API. We want to ship something by end of Q3. Oh — and our company just signed a HIPAA BAA with a healthcare customer, so we need to be careful about data handling."

**Criteria sheet:**

| # | Criterion | Source | Weight | Threshold / Definition of "Good Enough" | Measurement Method |
|---|---|---|---|---|---|
| 1 | HIPAA data handling | Platform / Business | **Must** | No PHI exposed in client-side logs, network tab, or error tracking; all data requests authenticated; no third-party analytics scripts that exfiltrate data | Security audit checklist; CSP review; manual network tab inspection before release |
| 2 | Delivery by end of Q3 | Business | **Must** | Feature-complete dashboard shipped to internal ops team by Sept 30 | Calendar milestone; weekly progress check |
| 3 | FastAPI compatibility | Platform | **Must** | Frontend can consume JSON REST API from existing FastAPI backend without requiring backend changes | Integration test in staging |
| 4 | Load performance | User | **Should** | Dashboard loads and is interactive within 3s on a modern laptop on the office WiFi (not a public web performance bar — this is internal) | Lighthouse in dev mode; manual stopwatch test |
| 5 | Design system adoption | Platform | **Should** | New UI components use existing Figma design tokens; no parallel component library introduced | PR review against token usage checklist |
| 6 | Team capacity fit | Team | **Should** | Achievable by 2.5 engineers in ~10 weeks without heroics; no new framework requiring a learning curve longer than one sprint | Estimation session; team agreement |
| 7 | Accessibility (basic) | User | **Should** | Keyboard navigable; no obvious WCAG 2.1 A failures (contrast, labels, focus) — not AA for now, as this is internal only | axe-core automated scan in CI; manual keyboard walkthrough |
| 8 | Future customer-facing upgrade path | Business | **Nice** | Architecture does not make a future public-facing version dramatically harder — no choices that would force a rewrite for auth or data fetching | Architecture review note; document the assumption explicitly |
| 9 | Developer experience | Team | **Nice** | Engineers find the setup pleasant; reasonable hot reload, TypeScript support, good error messages | Team retrospective |

**Binding constraint (circled):** HIPAA data handling (#1).

This eliminates any solution that introduces uncontrolled third-party scripts, any state management approach that logs state to external services, and any error tracking setup that could capture request payloads. It also constrains the deployment target — no free-tier hosting that might not sign a BAA.

**Assumptions and preferences removed:**
- "Looks reasonably good" was translated to "Design system adoption" (Should) rather than treated as a vague quality bar. "Reasonably good" with no design system is a speculative aesthetic preference; "uses existing design tokens" is measurable.
- "Maybe accessible to customers later" was noted as a Nice-to-have ("upgrade path") rather than a current requirement. It affects architectural choices at the margins (avoid deeply internal-only auth patterns), but does not change the core decision.
- No framework was specified in the brief, so none was added to the criteria sheet. Framework choice comes in L07 after the criteria are known.

---

### Blank template

Copy this for your own project. Aim for five to ten rows. More than ten usually means you have not pruned inherited assumptions yet.

```markdown
## Criteria Sheet — [Project Name]
**Date:** [date]
**Prepared by:** [name]
**Binding constraint:** [fill in after completing the table]

| # | Criterion | Source (User/Business/Team/Platform) | Weight (Must/Should/Nice) | Threshold / Definition of "Good Enough" | Measurement Method |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| ... | | | | | |

**Assumptions removed (and why):**
- [statement] — removed because [reason]

**Preferences noted (not requirements):**
- [preference] — noted, owner: [name], weight: low unless evidence appears
```

---

## Pitfalls

### Pitfall 1: Listing criteria but not weighting them

**What it looks like:** A Notion page with twelve bullet points — "performance, accessibility, SEO, DX, maintainability, time-to-market, scalability, security, testability, bundle size, compatibility, design system." No weights. No thresholds.

**Why it fails:** When tradeoffs appear (and they always appear), the team argues because the priorities were never explicit. One engineer says "we should use X for performance." Another says "Y is more maintainable." Both are right; neither knows which dimension wins.

**The fix:** Force a Must/Should/Nice decision for every criterion. If you cannot agree on the tier, that is the conversation to have now, not during implementation.

### Pitfall 2: Treating "we use X" as a binding constraint

**What it looks like:** "We use Redux, so the state management is decided." "We're a React shop." "We have Webpack configured, so we're keeping Webpack."

**Why it fails:** Existing technology choices are platform constraints — they are real costs to change — but they are not always binding. The question is: "What is the cost of changing this, and does that cost exceed the benefit of a better choice?" Sometimes the answer is yes, the existing choice stands. Sometimes the answer is no, the switching cost is acceptable. Treating it as a binding constraint without asking the question forecloses the latter.

**The fix:** Log existing technology as a Platform constraint with a realistic switching cost estimate. "We use Redux — switching cost is estimated at 3 engineer-weeks. This is a Should-keep, not a Must-keep." Then let the evaluation decide if it is worth it.

### Pitfall 3: Accepting fuzzy thresholds

**What it looks like:** Criterion: "Good performance." Threshold: "Fast." Measurement: "We'll know it when we see it."

**Why it fails:** "Fast" means different things to different people. An engineer who grew up building game engines thinks "fast" means 16ms frame budgets. A product manager thinks "fast" means "doesn't feel sluggy in a demo." A user on a 3G connection in rural coverage thinks "fast" means "loads before I give up and close the tab." When you measure "we'll know it when we see it," you get arguments, not data.

**The fix:** Every criterion needs a threshold in observable units and a measurement method that could be run by someone who was not in the original meeting. If you cannot write down how you would measure it, you do not understand the requirement yet. Go back to the source and ask for a number.

### Pitfall 4: Missing the binding constraint because it was stated as a fact

**What it looks like:** A brief mentions "We're deploying to AWS GovCloud" once, in a list of infrastructure facts, with no emphasis. The team spends two weeks evaluating frameworks. Later they discover that GovCloud has restrictions on which third-party services are available, which breaks the auth provider they selected.

**Why it fails:** Binding constraints are often stated as neutral facts because the person stating them does not realize they are binding. They are obvious to the person who knows the infrastructure. They are invisible to the people making the frontend choices.

**The fix:** In Step 2 of the workflow, treat all platform facts as potential binding constraints and ask the "what happens if we ignore this?" question for each one. Any platform fact that answers "something breaks" is a Must.

### Pitfall 5: Building the criteria sheet alone

**What it looks like:** A senior engineer writes the criteria sheet from memory, based on what they heard in the kickoff meeting, and then uses it to make architecture choices without review.

**Why it fails:** Requirements live in people's heads, not in documents. The PD has a business constraint she mentioned in a meeting three weeks ago and assumed everyone wrote down. The backend lead has a platform constraint about the authentication system that he considers obvious. The designer knows that the component library has a strict accessibility mandate from the brand team. None of these are in your notes.

**The fix:** Step 8 of the workflow is not optional. Share the sheet. The goal is not consensus — it is discovery. Thirty minutes of review prevents weeks of rework.

### Pitfall 6: Conflating a nice-to-have with a must-have under time pressure

**What it looks like:** "We'd really love dark mode from day one." At the kickoff, this is a Nice. Under deadline pressure, someone treats it as a Must because the CEO mentioned it in a demo. The team spends a week on theming infrastructure, ships late, and the CEO does not notice the dark mode in the demo anyway.

**Why it fails:** Nice-to-haves expand to fill available time. If they are not explicitly labeled and defended as Nice, they get promoted by enthusiasm, politics, or squeaky-wheel dynamics.

**The fix:** Every time a Nice-to-have gets promoted to Must during a project, require an explicit conversation: "What existing Must are we deprioritizing to make room for this?" That friction is protective. If the answer is "nothing, we're adding time," that needs to be a visible, acknowledged decision, not a silent scope creep.

---

## Terms Used

- **Binding constraint**: The single criterion whose failure eliminates a candidate solution regardless of how well it performs on other dimensions. The constraint that most tightly narrows the solution space.

- **Criterion**: A named, weighted, measurable requirement. Distinct from a goal (which is vague) and a preference (which is subjective). A criterion has a source, a threshold, and a measurement method.

- **Functional requirement**: A statement about what the system does — a capability or behavior it must have.

- **Quality attribute**: A statement about how well the system does something — a measurable property like performance, accessibility, security, or maintainability.

- **Source of requirement**: The origin of a criterion: User (person using the interface), Business (the organization's goals), Team (engineering capacity and knowledge), or Platform (existing infrastructure and integrations).

- **Weight tier**: A three-level classification of criteria — Must-have (binding), Should-have (primary), Nice-to-have (secondary). Forces explicit prioritization before tradeoffs arise.

- **Inherited assumption**: A belief carried forward from a previous project or decision without checking whether it still applies. Disguised as a requirement; revealed by asking "what happens if we ignore this?"

- **Resume-driven preference**: A technology choice motivated primarily by an engineer's desire to use or learn a tool, rather than by demonstrated fit to the project's criteria. Not automatically wrong, but should be labeled and weighted accordingly.

- **Threshold**: The concrete, observable definition of "good enough" for a criterion. Without a threshold, a criterion cannot be measured and therefore cannot be used to evaluate options.

- **Measurement method**: The specific, repeatable procedure by which you determine whether a solution meets a criterion's threshold. Can be automated (CI test) or manual (checklist, survey), but must be runnable by someone not present when the criterion was defined.

---

## Going Deeper

**What to read:**
- *Software Architecture in Practice* (Bass, Clements, Kazman) — Chapter 4 covers quality attributes with a rigour that applies directly to the criteria sheet. Skip the chapters on hardware if you are focused on frontend.
- The ATAM (Architecture Tradeoff Analysis Method) literature is formal but the core idea — eliciting quality attribute scenarios from stakeholders — is exactly this workflow at higher fidelity.
- Rachel Andrew's writing on the "right tool for the job" pattern in CSS and layout systems is a practical example of criteria-first thinking applied to one specific frontend domain.

**What to practice:**
- Take a brief from a previous project — something you already shipped — and write a retroactive criteria sheet. Then compare it to the choices you actually made. Where did the choices match the criteria? Where did unstated criteria or hidden binding constraints drive decisions the official brief didn't capture? This exercise is more revealing than any thought experiment.
- In your next planning meeting, try naming one inherited assumption or resume-driven preference out loud. Not as a challenge — as a clarification: "I want to note that this is a preference rather than a constraint — is that right?" Watch the conversation that follows.

**Bridge to L03:**
Once your criteria sheet exists, you have a stable surface to evaluate options against. L03 introduces the evaluation method: a disciplined, evidence-driven way to compare competing solutions against your criteria rather than reaching for the familiar tool. The criteria sheet is the input; the evaluation method is what you do with it. Without the criteria sheet, the evaluation method is empty. With it, the comparison becomes systematic.
