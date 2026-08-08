# Building Leverage — Tools, Vendors, Automation & Boring Tech

> One engineer can do the work of a team — but only if the machine does the repetitive work and vendors handle the undifferentiated plumbing.

**Tier:** Advanced · **Lesson handle:** leverage

---

## Intuition

You have roughly 40 focused hours a week. Your company has the needs of a 5-person engineering org. The only way that math works is **leverage**: every hour you spend building something that runs 1,000 times without you is worth more than an hour of direct labor.

Leverage, for the only engineer, comes from three sources:

1. **Automation** — the machine does the toil you'd otherwise repeat by hand.
2. **Managed services / vendors** — someone else operates the foundation so you don't have to.
3. **Boring tech** — mature, well-understood tools whose failure modes you know and whose answers are on Stack Overflow at midnight.

The failure mode is building leverage on the wrong things: writing a sophisticated internal CI pipeline when GitHub Actions + a $9/month runner would have done it, or rolling your own auth because the open-source option "wasn't quite right." Every custom thing you build becomes a thing you maintain — alone.

---

## What's actually happening

### The build-vs-buy decision

When you're the only engineer, build-vs-buy is not a cost question — it's a **time-and-maintenance question**.

| Question | Build | Buy/Use managed |
|---|---|---|
| Is this the core IP of the product? | Yes → build | No → buy |
| Will you need to debug it at 2am? | Acceptable if core | Unacceptable if commodity |
| Does a mature open-source or SaaS option exist? | Irrelevant if core | Strong signal to buy |
| Does this need to evolve with your business logic? | Yes → build | No → buy |
| How long to onboard the next engineer? | Longer for custom | Shorter for known tools |

The test: **"Would a user pay for this feature if we charged separately?"** If yes, it's differentiating — own it. If no, it's infrastructure — buy it.

### Managed services and the hidden cost of self-hosting

Every self-hosted service you run is a second job:
- OS patches and CVEs are yours.
- Disk-full pages at 3am are yours.
- Major version upgrades are yours.
- Backup verification is yours.

Managed services (RDS instead of PostgreSQL on EC2, Vercel instead of a custom Nginx config, Auth0 instead of Passport.js + session store) transfer operational burden in exchange for money. At 100 people, the company can afford $200/month to not have you spend 10 hours per quarter babysitting a database server. Make that case explicitly when the CFO squints at the bill (see [Managing Up — L05](./L05-managing-up-and-sideways.md)).

### Boring tech as a leverage multiplier

"Boring" is a compliment. Boring tech means:
- Failure modes are documented.
- There are 10 years of StackOverflow answers.
- The next hire will have used it.
- The vendor/community will outlive your tenure.

Exotic, cutting-edge choices shift the maintenance burden entirely onto you. If the only person alive who understands a library is you (or its GitHub Issues are ghost towns), you are the support contract.

Default to boring unless you have a concrete, business-justified reason to deviate. Postgres over something exotic. React over a niche framework. S3-compatible storage over a self-hosted object store.

### Automation: spending an hour to save a hundred

Toil is work that:
- Is manual and repeatable.
- Has no lasting value once done.
- Scales linearly with your workload.

Toil is a leverage killer. The SRE practice of capping toil at 50% of work time exists for a reason: beyond that threshold, you are a human cron job, not an engineer.

Common toil buckets for the only engineer:

| Toil type | Automation target |
|---|---|
| Deploying to production | CI/CD pipeline (GitHub Actions, Render auto-deploy) |
| Provisioning dev/staging environments | Infra-as-code (Terraform, Pulumi, CDK) |
| Running database migrations | Migration script in deploy pipeline |
| Rotating secrets | Secrets manager with auto-rotation |
| Generating weekly status reports | Scheduled query + Slack webhook |
| Onboarding new SaaS tools for teammates | IaC or a checklist in your runbook |
| Checking that backups ran | Automated backup verification + alert |

Not all toil is worth automating immediately. Use the heuristic: **if it takes more than 20 minutes and happens more than once a month, automate it or script it**.

### Knowing when leverage has run out

Leverage has a ceiling. At some point:
- The backlog is measured in engineer-years, not weeks.
- Automation debt is accumulating faster than you can pay it down.
- Every new feature carries the operational weight of one you're already running.
- On-call fatigue is degrading your judgment (see [Operational Safety — L06](./L06-operational-safety.md)).

This is not a failure — it's a growth signal. The honest answer becomes: **"We need a second engineer."** Your job is to recognize that signal early and make the case before you burn out or ship something catastrophic under exhaustion.

---

## The workflow (copy this)

### Before choosing a tool or vendor

```
1. Define the job-to-be-done in one sentence.
2. List options: managed SaaS / open-source managed / self-hosted / build custom.
3. For each option, estimate:
   - Setup time (one-time)
   - Ongoing maintenance time per quarter
   - Operational blast radius if it fails (who is blocked?)
4. Default to managed unless core IP or prohibitive cost.
5. Document the decision in an ADR (see [Owning Decisions Solo — L04](./L04-owning-decisions-solo.md)).
```

### Before building a new internal tool or script

```
1. Is there a SaaS or open-source tool that does 80% of this?
2. If yes: can you live with the 20% gap? (Usually yes.)
3. If building: scope to the minimum. No abstractions for future flexibility.
4. Add it to the leverage audit as "build" with a maintenance estimate.
```

### Quarterly toil review

```
1. List every manual task you performed this quarter.
2. Estimate hours spent on each.
3. Tag: automate / buy / accept (genuinely one-off) / escalate (needs a second hire).
4. Pick the top 2 automations. Build them before new features.
```

---

## Produce the artifact

**The Leverage Audit** — a living doc, reviewed quarterly. Keep it in your runbook or ADR folder.

```markdown
# Leverage Audit — [Quarter/Date]

## Toil to automate
| Task | Current cost (hrs/qtr) | Automation target | Effort to automate | Status |
|---|---|---|---|---|
| Manual deploys | 4 hrs | GitHub Actions pipeline | 1 day | TODO |
| Checking backup logs | 1 hr | Scheduled alert | 2 hrs | Done |

## Things to buy, not build
| Component | Current state | Target | Rationale |
|---|---|---|---|
| Auth | Custom JWT + sessions | Auth0 / Clerk | Not core IP; CVE risk |
| Email delivery | SMTP self-hosted | Resend / Postmark | Deliverability, SPF/DKIM complexity |

## Dependencies I now own alone (vendor risk)
| Dependency | Last release | Community health | Risk if abandoned | Mitigation |
|---|---|---|---|---|
| [library X] | 18 months ago | Low | High | Evaluate replacement |

## The case for the next hire
- Backlog size: [N weeks at current velocity]
- Toil I cannot automate away: [X hrs/week]
- Single points of failure: [list]
- Revenue impact of backlog growth: [estimate or anecdote]
- Recommended hire profile: [generalist / specialist]
```

Fill this in and bring it to your next 1:1 with leadership. Don't wait until you're at the wall.

---

## Pitfalls

**Over-automating the wrong things.** Spending three days automating a task you do once a year is negative leverage. Apply the 20-minute / once-a-month threshold first.

**"We might need to customize it later."** This is the build-over-buy rationalization. You might. But you are not building for a future engineering team that doesn't exist yet. Build for now, with a clear migration path if you need it.

**Choosing exotic tech because it's interesting.** You will live alone with that choice. The fun of adopting something new wears off by the first production incident at midnight.

**Not auditing your dependencies.** A library abandoned by its maintainer is now your problem. Check `npm outdated`, `pip list --outdated`, GitHub Insights for last commit dates — quarterly.

**Conflating "managed" with "zero-ops."** Managed services still need you to configure backups, set alerts, review access controls, and handle their incident windows. They reduce ops load, not eliminate it.

**Never making the case for a second hire.** Grinding through leverage exhaustion alone is not heroic — it's a reliability risk for the company. The company's inability to ship faster is a business problem, not a personal challenge to overcome. Surface it clearly and early (see [Saying No and Setting Boundaries — L07](./L07-saying-no-and-boundaries.md)).

**Counting vendor cost in dollars only.** Every new SaaS vendor is also: an integration you maintain, a credential in your secrets manager, a line on the offboarding checklist, and a contract someone in leadership needs to renew. Total cost of ownership includes your time.

---

## Terms used

| Term | Definition |
|---|---|
| **Toil** | Manual, repetitive operational work that scales linearly with system load and carries no lasting value once completed. From Google SRE. |
| **Managed service** | A cloud or SaaS offering where the vendor handles operations (patching, scaling, backups) and you consume via API or config. |
| **Boring tech** | Mature, widely-adopted tools with documented failure modes, large communities, and proven track records. A compliment, not a criticism. |
| **Bus factor** | The number of people who must be hit by a bus before a project grinds to a halt. For the only engineer, this is 1 unless you build legibility (see [Documentation — L09](./L09-documentation-as-survival.md)). |
| **Build-vs-buy** | The decision framework for whether to implement something in-house or use an external tool/vendor. For one engineer, defaults toward buy for non-core-IP. |
| **ADR** | Architecture Decision Record — a short document capturing why a technical decision was made. Invaluable when you are the only person who made the decision. |
| **Infra-as-code (IaC)** | Defining and provisioning infrastructure through declarative configuration files (Terraform, Pulumi, CDK) rather than manual console clicks. |
| **Leverage** | Output per unit of your time. Automation, managed services, and process multiply your effective capacity beyond what your raw hours allow. |

---

## Going deeper

- **"The Site Reliability Engineering Book" (Beyer et al., Google SRE)** — Chapters on toil elimination and operational workload are directly applicable even outside Google's scale. The 50% toil cap is a real working heuristic, not a thought experiment.

- **"Staff Engineer: Leadership Beyond the Management Track" — Will Larson** — Covers how staff-level engineers create leverage through technical strategy, systems thinking, and writing decisions down. The only engineer is implicitly operating at this level from day one.

- **"The Phoenix Project" — Kim, Behr, Spafford** — Narrative treatment of what happens when operational toil is never automated and one person becomes the bottleneck for everything. Uncomfortably recognizable.

- **ADR practice (Michael Nygard's original post + adr-tools)** — Short, lightweight decision records. When you are the only engineer, writing down why you chose something is the only hedge against your own future amnesia. `adr-tools` on GitHub is a simple CLI for maintaining them.
