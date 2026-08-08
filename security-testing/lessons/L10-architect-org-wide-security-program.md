# L10 — The Architect: Designing an Org-Wide Security Testing Program

## Intuition

Every lesson before this one taught you a tool: SAST catches taint bugs, SCA catches vulnerable dependencies, DAST catches runtime misconfigurations, pentest catches business-logic abuse a scanner will never see. Individually each one is cheap to justify — "turn on Semgrep, it's free and finds real bugs." The trap is assuming a security program is just the union of all these tools turned on everywhere, all blocking, all the time.

It isn't. At ten engineers, you can run every scanner on every repo and read every finding personally. At two hundred engineers across twelve teams, that same posture produces ninety thousand open findings, four different SAST vendors because every team picked their own, a pentest that happened once in 2019, and a security team of three people drowning in triage. The tools didn't change. The math did.

The architect's job is not "run more scans." It's a portfolio allocation problem: given a fixed budget of security-team headcount, engineering tolerance for friction, and audit deadlines, which testing capability goes on which service, enforced by whom, blocking what, and in what order over the next year? Get the allocation wrong and you either bleed engineering trust (blocking builds on noise) or bleed the auditors' trust (a coverage matrix full of holes when SOC2 asks "show me your SAST results for the payments service"). This lesson is about building that allocation deliberately instead of by accretion.

## What's actually happening

A mature security testing program has four moving parts that a single-repo view never surfaces:

**1. Risk tiering.** Not every repo deserves the same testing rigor. A marketing landing page and a payments-processing service are not the same risk, and treating them the same either overspends on the landing page or underspends on payments. Tiering assigns each service/repo a risk tier based on data sensitivity, blast radius, and exposure (internet-facing vs. internal-only), and the tier determines which scans are mandatory, which are blocking, and what SLA remediation gets.

**2. Tool consolidation.** Organic growth means Team A adopted Snyk, Team B adopted Dependabot, Team C is on Trivy, and nobody can answer "what's our SCA coverage" without querying three dashboards. Consolidation isn't about picking the "best" tool in a vacuum — it's about picking the tool that gives you a single pane of glass for compliance reporting, negotiates a better enterprise contract at volume, and doesn't require three different sets of pipeline YAML to maintain. The cost of consolidation (migration, retraining, losing a tool a team genuinely likes) has to be weighed against the cost of fragmentation (no unified metrics, no unified SLA enforcement, duplicated licensing spend).

**3. Culture — security champions.** A central security team of 3-5 people cannot review findings for 200 engineers, cannot own remediation for 40 repos, and cannot be in every design review. The scalable model is a security champion embedded per team: not a security expert, but an engineer on that team who gets extra training, a direct line to the security team, and informal authority to triage findings and push back on scope creep in code review. Champions are a force multiplier — without them, the central team becomes a bottleneck that either rubber-stamps everything or blocks everything.

**4. Compliance drivers.** SOC2 and PCI-DSS don't ask "do you have good security" — they ask for specific, auditable evidence: "show me that code is scanned before merge" (SOC2 CC7.1, CC8.1), "show me that vulnerabilities are tracked and remediated within defined SLAs" (PCI-DSS Req 6.3.2, 11.3), "show me penetration test results from the last 12 months" (PCI-DSS Req 11.4). A program that isn't explicitly mapped to these controls will pass audits by accident or fail them by surprise. Compliance should shape the roadmap's sequencing — not because compliance is the point, but because "what evidence does an auditor need in month 6" is a forcing function that prevents endless scope debate.

These four parts interact. Risk tiering tells you *where* rigor goes. Tool consolidation tells you *how* it's enforced consistently. Champions tell you *who* keeps it running day to day. Compliance tells you *when* it has to be done by and what "done" provably means.

There's a fifth part underneath all of them that rarely gets named explicitly: **budget as a hard constraint**. A security team of three people has, say, 120 person-hours a week. Reading every SAST finding personally across 40 repos, running manual triage on every DAST alert, and doing pentests in-house all costs hours from that same pool. Every decision in this lesson — which tier gets blocking gates, which tool gets consolidated onto, how many champions get recruited — is really a decision about where those 120 hours go. Treat the program design exercise as capacity planning with a security label on it, not a purity exercise in "what would be ideal." An ideal program that needs 400 hours a week is not a program, it's a wish list. This is exactly the portfolio-allocation framing from the Intuition section made concrete: you are choosing which bets get the scarce resource, and a charter that doesn't show its work on that trade-off will get rewritten by whoever controls the headcount anyway.

A quick worked version of that math for Meridian: 3 security engineers, ~30 productive hours/week each after meetings and on-call = 90 hours. Tier 1 (4 services) at full maturity generates roughly 15-25 net-new findings/week across SAST+SCA+DAST once blocking gates are live; at ~20 minutes of central-team triage per finding for the subset champions can't resolve themselves, that's 5-8 hours/week just for Tier 1 steady-state triage. Add a quarterly external pentest cycle (scoping, retest coordination — roughly 15-20 hours spread across the quarter it runs) and the SOC2 evidence-gathering push in months 5-6 (10+ hours/week for that stretch). That leaves well under half the team's capacity for Tier 2/3 rollout, tool migration work, and champion enablement — which is exactly why Tier 2/3 gets advisory-only gates and a slower rollout in the roadmap below, not because those tiers don't matter, but because the arithmetic doesn't support blocking gates everywhere in year one. If your own numbers show Tier 1 alone consuming more than ~60% of team capacity, that's a signal to request headcount before committing to the roadmap, not a signal to quietly under-deliver on Tier 2.

Every discipline in the maturity model below is a lesson you've already worked through — this rung doesn't teach a ninth testing technique, it teaches how to combine the eight you know:

| Discipline | Lesson | What it contributes to the program |
|---|---|---|
| Vulnerability classes & severity | [L01](./L01-your-first-vulnerability.md) | The CWE/CVSS vocabulary the coverage matrix and severity SLAs are built on |
| SAST | [L02](./L02-reading-a-sast-report.md) | Source-level scanning — the first row of the tool consolidation plan |
| SCA | [L03](./L03-dependencies-are-attack-surface.md) | Dependency/CVE coverage — the second row, and the source of SBOM requirements |
| Secret scanning | [L04](./L04-secrets-dont-belong-in-git-history.md) | The cheapest, highest-value org-wide rollout (Step 5) |
| DAST | [L05](./L05-attacking-your-own-app-dast.md) | Runtime coverage for Tier 1/2 exposed services |
| IAST & fuzzing | [L06](./L06-instrumented-testing-iast-fuzzing.md) | The deeper Tier 1 capability layered in after the basics are blocking |
| Pentest & red teaming | [L07](./L07-human-layer-pentesting-red-teaming.md) | The annual/18-month human-adversarial check that compliance explicitly names |
| Pipeline placement | [L08](./L08-wiring-into-the-pipeline.md) | How "blocking vs. advisory" from the maturity model actually gets enforced in CI |
| Triage & SLAs | [L09](./L09-triage-at-scale-signal-noise-slas.md) | The remediation-workflow machinery the exceptions process and RACI plug into |

If any row in your own coverage matrix is empty, that's not a gap in this lesson — it's a gap in rollout, and the fix is to go implement the corresponding lesson on that repo, not to invent a tenth testing discipline.

## The workflow

Designing the program is itself a project. Here's the sequence that works in practice, roughly in order:

**Step 1 — Inventory.** Before you can tier anything, you need a real list of what exists: every repo, every deployable service, its owning team, and — critically — what it touches (customer PII, payment card data, internal-only tooling). Most orgs discover this list is wrong the first time they build it; shadow repos and abandoned services show up. Pull this from your source control org (GitHub/GitLab API), not from a wiki page someone stopped updating two years ago. At Meridian, pulling the GitHub org's repo list turned up 61 repositories against a wiki page that listed 38 — the extra 23 included a `billing-export-script` repo, unowned since the engineer who wrote it left eighteen months earlier, that runs monthly against the production payments database via a cron job on someone's old laptop-turned-server. That single discovery is worth the entire inventory exercise on its own; it's also exactly the kind of Tier 1 exposure a coverage matrix built from the wiki page would never have surfaced.

**Step 2 — Current-state coverage matrix.** For every repo in the inventory, record: which scan types run today (SAST/SCA/secrets/DAST/IAST/fuzzing/pentest), which tool, whether it's blocking or advisory, and when it last ran. This matrix is usually depressing — it reveals the four different SAST tools, the repos with nothing running at all, and the "DAST" that's actually a Postman collection someone ran once. That's fine; the point of Step 2 is to see the gap, not to feel good about it.

**Step 3 — Risk tiering.** Assign each service a tier using a small number of concrete signals, not vibes. A workable rubric:

| Signal | Weight |
|---|---|
| Processes payment card data | Tier 1 automatically |
| Stores/processes customer PII or health data | Tier 1 or 2 |
| Internet-facing (has a public ingress) | +1 tier severity |
| Internal-only, no sensitive data | Tier 3 baseline |
| Authenticates users / holds session tokens | +1 tier severity |

Tier 1 = crown jewels (payments, auth, PII stores). Tier 2 = internet-facing but lower sensitivity (marketing site with a lead-gen form, internal admin tools exposed via VPN). Tier 3 = internal tooling, no sensitive data, no external exposure. Tiering isn't permanent — a service can be re-tiered when its data model changes (e.g., "internal analytics tool" starts ingesting customer emails).

Walking `billing-export-script` from Step 1 through this rubric: it processes payment card data (Tier 1, automatic), it's not directly internet-facing but it holds a standing database credential with production write access (functionally equivalent to +1 severity — a compromised laptop is now a path to the payments database), and it doesn't authenticate end users. Result: Tier 1, full stop, despite looking like a throwaway internal script. This is the case that tiering rubrics exist to catch — "looks unimportant" and "is unimportant" are different questions, and only the second one should set testing rigor.

**Step 4 — Target-state maturity model.** For each tier, define what "good" looks like across all eight testing disciplines from L01–L09 (see the discipline table above). This becomes your target, and the gap between Step 2 (current) and Step 4 (target) is your backlog.

**Step 5 — Tool consolidation plan.** Pick one tool per category org-wide (one SAST, one SCA, one secret scanner, one DAST), migrate the highest-tier repos first, and set a sunset date for the tools being retired. Never rip out an old tool before the new one has run clean on that repo for at least one full cycle — you want overlap, not a coverage gap.

**Step 6 — Roadmap sequencing tied to compliance.** Lay the 12-month plan against your actual compliance deadlines (SOC2 Type II audit window, PCI assessment date) and sequence Tier 1 work first, always. Compliance auditors sample; they will pick your highest-risk services to check, not your easiest ones.

**Step 7 — Champions and governance cadence.** Recruit one champion per team, define their time allocation (commonly 10-20% of a sprint), and set a recurring cadence (e.g., monthly champions sync, quarterly maturity review with engineering leadership).

**Step 8 — Define the exceptions process before you need it.** The moment you flip a scan from advisory to blocking, someone will hit a true positive they can't fix before their release deadline (a transitive dependency CVE with no patch available yet, a SAST finding in vendored code you don't own). If there's no pre-defined waiver process, the first blocked engineer either goes around the gate (disabling the check, merging with `--no-verify`) or escalates to whoever will unblock them fastest — usually not the security team. Define, in writing, before rollout: who can grant a time-boxed exception, what the maximum duration is without re-approval, and where exceptions are tracked so they show up in the next audit instead of being discovered by it. This single artifact is often the difference between "blocking" gates that actually hold and "blocking" gates that are blocking in name only.

**Step 9 — Publish the RACI.** For each testing discipline, write down who's Responsible (does the work), Accountable (owns the outcome), Consulted (champions, platform team), and Informed (engineering leadership, compliance). Without this, "org-wide program" quietly means "the three people on the security team personally do everything," which is Step 1's inventory problem wearing a different hat — it doesn't scale past the headcount you started with.

## Produce the artifact

The artifact for this lesson is a **security testing program charter** for a fictional but realistic mid-size org — Meridian Health Analytics, ~45 engineers across 12 teams, pursuing SOC2 Type II this year with a PCI-adjacent payments integration launching in Q3.

### 1. Current-state coverage matrix (excerpt)

| Repo / Service | Tier | SAST | SCA | Secrets | DAST | Pentest (last) | Blocking? |
|---|---|---|---|---|---|---|---|
| `payments-gateway` | 1 | CodeQL (advisory) | Dependabot | none | none | never | No |
| `auth-service` | 1 | Semgrep (blocking) | Snyk | gitleaks (CI) | none | 2023-11 | Partial |
| `patient-portal-web` | 1 | none | Dependabot | none | none | never | No |
| `internal-admin` | 2 | none | none | none | none | never | No |
| `marketing-site` | 3 | none | none | none | none | never | No |
| `analytics-pipeline` | 3 | Semgrep (advisory) | none | none | n/a | never | No |

Takeaway visible immediately: `payments-gateway` and `patient-portal-web` are Tier 1 and have almost no enforced coverage. This is the single most important sentence in the whole charter — it's the thing that justifies the entire roadmap's Tier-1-first sequencing.

### 2. Target-state maturity model

| Tier | SAST | SCA | Secrets | DAST | IAST/Fuzz | Pentest | Manual review |
|---|---|---|---|---|---|---|---|
| 1 (crown jewel) | Blocking, every PR | Blocking, every PR + daily rescan | Blocking, pre-commit + CI | Weekly authenticated scan, staging | IAST in staging; fuzzing on parsers | Annual, + on major feature | Required for auth/crypto/payment code |
| 2 (exposed) | Blocking, every PR | Blocking, every PR | Blocking, CI | Monthly scan | Advisory | Every 18 months | On request |
| 3 (internal) | Advisory | Weekly batch scan | Blocking, CI | n/a | n/a | n/a | Standard code review only |

This table *is* the policy. It answers "what does my team need to do" without anyone needing to ask the security team directly, and it's the thing new services get slotted into on day one via the inventory process.

### 3. Tool consolidation plan

| Category | Current state | Target tool | Migration order | Sunset date |
|---|---|---|---|---|
| SAST | Semgrep + CodeQL + ad hoc | Semgrep (org-wide) | Tier 1 → Tier 2 → Tier 3 | CodeQL sunset month 4 |
| SCA | Dependabot + Snyk (2 repos) | Snyk (org-wide, SBOM support) | Tier 1 first | Dependabot sunset month 3 |
| Secrets | gitleaks (1 repo) + none | gitleaks pre-commit + CI, org-wide | All tiers simultaneously (cheap, high value) | n/a — first rollout |
| DAST | None | OWASP ZAP (baseline scan in CI) + annual Burp-assisted pentest | Tier 1 → Tier 2 | n/a — first rollout |

Rationale line for the charter: Snyk over Dependabot for Tier 1 because Snyk supports SBOM export required for the PCI assessment; gitleaks rolls out everywhere immediately because it's cheap, has near-zero false-positive cost, and closes the secrets-in-git-history gap from [L04](./L04-secrets-dont-belong-in-git-history.md) that the SOC2 pre-audit flagged as a finding last quarter.

### 4. 12-month roadmap tied to compliance drivers

| Month | Milestone | Compliance driver satisfied |
|---|---|---|
| 1 | Inventory + coverage matrix complete; gitleaks org-wide rollout | SOC2 CC7.1 (evidence of vulnerability identification process) |
| 2 | Risk tiering finalized and signed off by eng leadership | SOC2 CC3.2 (risk assessment) |
| 3 | Semgrep blocking on all Tier 1 repos; Snyk SCA blocking on Tier 1 | SOC2 CC8.1 (change management includes security testing) |
| 4 | DAST baseline scans live on `payments-gateway`, `patient-portal-web` | PCI-DSS Req 11.3 (internal vuln scanning) |
| 5 | Champions program launched — 12 champions recruited, trained | Supports CC7.1 ownership evidence |
| 6 | SOC2 Type II observation window begins | — |
| 7 | Tier 2 SAST/SCA blocking rollout | SOC2 CC7.1 coverage breadth |
| 8 | External pentest on `payments-gateway` and `auth-service` | PCI-DSS Req 11.4.1 (annual penetration test) |
| 9 | Remediation SLA dashboard live (see [L09](./L09-triage-at-scale-signal-noise-slas.md)); exceptions process documented | SOC2 CC7.1 (remediation tracking) |
| 10 | IAST pilot on `auth-service`; fuzzing on payment parser | Defense-in-depth, not directly required but reduces residual risk before PCI assessment |
| 11 | Tier 3 advisory rollout complete; tool sunset (CodeQL, Dependabot) finished | Reduces audit surface (fewer tools to explain) |
| 12 | SOC2 Type II audit fieldwork; PCI assessment readiness review | Both — this is the deadline everything above was sequenced against |

Notice the shape: Tier 1 gets full coverage by month 4, before the SOC2 observation window even opens in month 6 — because SOC2 Type II checks whether controls operated effectively *over* the observation period, so evidence needs to exist before observation starts, not be scrambled together at the end.

### 5. RACI for ongoing operation

| Discipline | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| SAST triage (Tier 1) | Team's champion | Security team lead | Central security eng | Eng leadership (monthly) |
| SCA / dependency patching | Owning team engineer | Team lead | Champion, platform team | Security team (SLA dashboard) |
| Secrets remediation (rotation) | Owning team engineer | Team lead | Security team (on-call) | Compliance (audit trail) |
| DAST scan review | Central security eng | Security team lead | Champion (for context) | Owning team |
| Pentest scoping & follow-up | Security team lead | CTO / Head of Eng | External pentest vendor | All eng leads |
| Exception/waiver approval | Champion (< 30 days) or Security lead (> 30 days) | Security team lead | Owning team, compliance | Audit trail (logged) |

This table is what turns "the security team owns security" — a sentence that means nothing operationally — into something a new hire can actually read and know who to ping.

### 6. Exceptions process (excerpt from the charter)

> A Tier 1 finding blocking a merge may be waived for up to 30 days by the team's security champion, logged in the `security-exceptions` tracker with: finding ID, justification, planned remediation date, and champion sign-off. Waivers beyond 30 days, or any waiver on a Critical/CVSS 9+ finding, require Security Team Lead approval and are reviewed at the monthly champions sync. All open exceptions older than 60 days are escalated to the owning team's engineering manager automatically.

This is deliberately boring. The value of an exceptions process is that it's boring and predictable — a security review three months from now should be able to reconstruct exactly why a given finding was open for six weeks without anyone having to remember the conversation.

### 7. Enforcement mechanics (what "blocking" means in the pipeline)

The maturity model's "Blocking, every PR" column is a policy statement; it only becomes real when it's a required status check. A minimal GitHub branch protection snippet for a Tier 1 repo once Step 6 is live:

```yaml
# .github/branch-protection.yml (applied via API/Terraform, not hand-clicked)
required_status_checks:
  strict: true
  contexts:
    - "semgrep/sast-blocking"
    - "snyk/sca-blocking"
    - "gitleaks/secrets-blocking"
required_pull_request_reviews:
  required_approving_review_count: 1
enforce_admins: true   # no self-merge bypass, even for the security team
```

`enforce_admins: true` is the line most orgs skip and regret — without it, the exceptions process in section 6 gets bypassed by anyone with admin rights simply clicking "merge without waiting for checks," which puts you back to informal, unlogged waivers. If a check needs to be bypassed, it goes through the waiver process and a bot or the champion temporarily marks that specific finding as suppressed in the scanner's own suppression file (tracked in git, reviewable in the PR diff) — the branch protection rule itself never gets weakened.

### 8. Compliance control mapping (sample)

| Control | What the auditor asks for | Artifact section that supplies it |
|---|---|---|
| SOC2 CC7.1 | Evidence vulnerabilities are identified through a defined process | Section 1 (coverage matrix) + Section 4 (roadmap) |
| SOC2 CC3.2 | Evidence of a documented risk assessment process | Section 3 of the workflow (risk tiering rubric) |
| SOC2 CC8.1 | Evidence changes go through security testing before deploy | Section 7 (branch protection / required checks) |
| PCI-DSS Req 6.3.2 | Evidence of a documented vulnerability management process with defined SLAs | RACI (Section 5) + exceptions process (Section 6) |
| PCI-DSS Req 11.3 | Internal and external vulnerability scans on a defined cadence | Section 2 (maturity model scan cadence) |
| PCI-DSS Req 11.4.1 | Annual penetration test performed by a qualified party | Roadmap month 8 (Section 4) |

Building this table is usually the single highest-leverage hour spent on the whole charter — it's the direct translation from "we do security testing" (unfalsifiable) to "here is the artifact that proves control X operated" (exactly what an auditor's evidence request looks like).

## Pitfalls

**Tiering everything Tier 1 to be safe.** If thirty of your forty repos are "Tier 1," you haven't tiered anything — you've just renamed "turn everything on" and recreated the resourcing problem tiering was supposed to solve. Tiering only works if it's genuinely differentiated; expect real pushback from teams whose systems get placed in Tier 2 or 3 and who feel undervalued. That pushback is a feature — it means the tiering is doing its job of forcing prioritization.

**Consolidating tools before validating parity.** Swapping Dependabot for Snyk org-wide in one sprint because "Snyk is better" without running them in parallel on your highest-risk repo for a cycle first is how you silently lose coverage on a CVE class the old tool caught and the new one configured differently doesn't. Always overlap-then-sunset (see Step 5).

**Champions without authority or time.** Naming someone "security champion" as an unfunded mandate — no dedicated time, no real say in their team's sprint planning — produces a title with no function. The champion needs explicit sprint capacity carved out (even 10%) and the standing to say "this PR needs a security review" and have it stick.

**Compliance-driven theater.** Building exactly enough coverage to pass the specific sample an auditor is expected to check, then letting it lapse, is technically passing and actually failing. Auditors often re-check the following year, and "it regressed" is a worse finding than "it was never there." Build for the maturity model, let compliance be the sequencing forcing-function, not the target itself.

**No re-tiering trigger.** A service tiered "internal, low risk" in January that gets a customer-facing feature bolted onto it in June stays untested at Tier 3 rigor unless something forces a re-tier. Wire re-tiering into your architecture/design-review process (see [threat-modeling](../../threat-modeling/_index.md)), not into a calendar reminder nobody reads.

**Treating the roadmap as static.** A 12-month roadmap built in January should be revisited quarterly. New compliance requirements, a security incident (see [incident-response](../../incident-response/_index.md)), or a major re-architecture will all invalidate sequencing. The charter is a living document, not a one-time deliverable.

**Ignoring the metrics layer.** A program with no dashboard showing coverage-by-tier, findings-by-SLA-status, and champion engagement is invisible to the leadership who funds it. Tie this into [software-quality-metrics](../../software-quality-metrics/_index.md) — the same instinct that says "measure code quality" applies to measuring security program health, not just individual finding counts.

**Skipping the exceptions process and calling gates "blocking" anyway.** A blocking gate with no legitimate escape hatch doesn't stay blocking — it gets bypassed informally the first time it collides with a launch deadline, and once one team learns the bypass exists, it spreads. A documented, time-boxed waiver path (Step 8) is what keeps blocking gates credible under real deadline pressure instead of becoming security theater with extra YAML.

**Central team as single point of approval.** If every exception, every tool onboarding, and every DAST finding review has to route through the same three-person security team regardless of tier or severity, that team becomes the bottleneck the champions program was supposed to eliminate. Push low-stakes decisions (Tier 3 waivers, routine SCA patch scheduling) down to champions per the RACI, and reserve central-team bandwidth for Tier 1 and anything Critical.

**Forgetting that consolidation has a people cost, not just a tooling cost.** The team that's been using Trivy happily for two years and gets migrated to org-wide Snyk loses tacit knowledge (custom suppressions, tuned rulesets) that took time to build. Budget migration time for retraining and rule-porting explicitly in the roadmap, don't just budget the vendor contract switch.

## Terms used

- **Risk tiering** — Classifying services into tiers (e.g., 1-3) based on data sensitivity, exposure, and blast radius, so testing rigor scales with actual risk instead of being uniform.
- **Coverage matrix** — A grid of every repo/service against every testing discipline, showing what runs, what tool, and whether it's blocking — the honest current-state snapshot.
- **Maturity model** — A defined target state per tier describing exactly which capabilities are required, used as the gap-analysis baseline against the coverage matrix.
- **Tool consolidation** — Reducing the number of vendors/tools per testing category org-wide to get unified reporting, negotiating leverage, and consistent enforcement.
- **Security champions** — Engineers embedded on each team, given dedicated time and standing, who act as the local extension of a small central security team.
- **Compliance driver** — A specific audit requirement (SOC2 control, PCI-DSS requirement) that maps to a testing capability and supplies both justification and deadline for building it.
- **SOC2 Type II** — An audit attesting that security controls didn't just exist on paper but *operated effectively* over an observation window (commonly 3-12 months), meaning evidence must predate the window, not be assembled after.
- **PCI-DSS** — Payment Card Industry Data Security Standard; a compliance regime with explicit testing requirements (Req 6.x for secure development, Req 11.x for vulnerability scanning and pentesting) for anyone touching cardholder data.
- **SBOM (Software Bill of Materials)** — A machine-readable manifest of every dependency in a build, increasingly required by compliance regimes and enterprise customers as proof of supply-chain visibility.
- **Blast radius** — How much damage a compromise of a given service could cause (data exposed, systems reachable from it), a core input to tiering alongside data sensitivity.
- **Governance cadence** — The recurring meeting/reporting rhythm (champions sync, quarterly maturity review) that keeps a program from decaying back into ad hoc after the initial rollout.
- **RACI** — A responsibility-assignment framework (Responsible / Accountable / Consulted / Informed) used here to make ownership of each testing discipline explicit instead of implicitly defaulting to the central security team.
- **Exception / waiver** — A time-boxed, logged, approved bypass of a blocking gate for a specific finding, used when true-positive remediation can't happen before a deadline; the mechanism that keeps blocking gates credible instead of getting silently disabled.
- **Portfolio allocation** — The framing this whole lesson rests on: treating security-team capacity, tooling budget, and engineering friction tolerance as a fixed resource to be deliberately allocated across risk tiers, rather than spent uniformly or reactively.

## Going deeper

This lesson closes the ladder, but it's the beginning of an ongoing discipline, not a one-time deliverable. A few directions worth pursuing next:

- [risk-management](../../risk-management/_index.md) — the general-purpose framework this lesson's tiering approach is a specialization of; read it to see how security risk tiering fits into a broader enterprise risk register.
- [threat-modeling](../../threat-modeling/_index.md) — the design-time practice that should feed your re-tiering triggers; a threat model done at design review is what catches "this internal tool just became customer-facing" before it ships.
- [privacy-compliance-law](../../privacy-compliance-law/_index.md) — SOC2/PCI are two compliance regimes among several; if the org handles health data (as Meridian does) or EU users, GDPR/HIPAA obligations layer additional testing and documentation requirements on top of what's covered here.
- [software-quality-metrics](../../software-quality-metrics/_index.md) — for building the dashboard layer that makes program health visible to leadership, not just to the security team.
- [incident-response](../../incident-response/_index.md) — a security testing program and an incident response plan are two halves of the same posture; a finding your program missed becomes an incident, and incident postmortems should feed back into re-tiering and tool gaps.
- [release-management](../../release-management/_index.md) — as you move testing capabilities from advisory to blocking (Step 6 in the workflow), you're changing what "ready to ship" means; coordinate the rollout with however release gates are already governed so you don't create two competing definitions of "green."
- [cicd-pipelines](../../cicd-pipelines/_index.md) — the mechanical layer underneath Step 6's blocking/advisory decisions; useful if you need to see how gate enforcement, required-checks, and branch protection are actually implemented, not just policy.
- [code-review](../../code-review/_index.md) — champions (Step 7) exercise most of their real influence in PR review; pairing this charter with your code-review norms is what keeps a "security champion" from being a title with no daily behavior attached.

Related corpus concepts that this program design touches without teaching directly: [owasp-top-10](../../owasp-top-10/_index.md) (the vulnerability taxonomy the coverage matrix is scanning for), [secrets-management](../../secrets-management/_index.md) (what happens after a secret is found and rotated, not just detected), and [web-auth](../../web-auth/_index.md) and [security-headers](../../security-headers/_index.md) (common Tier 1/2 findings your DAST rollout in Step 6 will surface immediately).

The honest measure of whether this charter worked isn't "zero findings" — it's whether, a year from now, a new Tier 1 service gets the right testing automatically because it landed in the inventory and tiering process, instead of because someone remembered to ask.
