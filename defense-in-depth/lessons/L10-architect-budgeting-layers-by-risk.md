# L10 — The Architect: Budgeting Layers by Risk Across the Org

## Intuition

Every lesson before this one taught you to be a good tenant: lock your own apartment door, don't trust what comes through the mail slot, keep your valuables in a safe even if the building has a doorman. This lesson is about being the person who writes the building code for the whole city — the one who decides that bank vaults get six-inch steel and biometric locks, apartment buildings get deadbolts and a doorman, and a garden shed gets a padlock, and who has to defend that allocation to a budget committee that would rather spend the money on something else.

That's the job shift in L10. Every other lesson in this guide assumes someone already decided *which* system you're defending and roughly *how much* defense it deserves. The architect is the one who makes that decision — for every system in the org, not just the one they're staring at today — and who has to live with the consequence that security effort is a finite budget, not an infinite virtue. Put six independent, expertly-implemented layers around the internal wiki and you've wasted three engineer-quarters that the payments database needed. Put two layers around the payments database because "we're a startup, we'll harden it later" and you've written the incident report before the breach happens. The architect's actual skill isn't knowing every control from L02 through L09 — it's knowing how many of them a *given* asset earns, proving that reasoning on paper, and making it a standard the whole org is held to instead of a private opinion held by whichever team happens to be paying attention this quarter.

This is also the lesson where "defense in depth" stops being a checklist and starts being a resource-allocation problem with real trade-offs: complexity cost, review-cycle cost, false-confidence cost. Over-layering a low-risk system isn't free — it's alert fatigue, slower ship cycles, and a team that stops reading alerts because 95% of them are noise from a system that never needed this much scrutiny in the first place. The architect's output isn't "add more layers everywhere." It's a defensible, written answer to "why does *this* asset get *this* many layers, and why is that enough."

## What's actually happening

Every prior lesson operated inside a single system, at a single layer, defending against a single class of failure. The architect operates across the **org's entire portfolio of systems** and answers a different question at each of three levels.

**1. What is this asset worth to an attacker, and what happens if it's fully compromised?** This is blast radius, and it's not the same question as "how likely is an attack." A public marketing site and a payments database might both get probed by the same automated scanners at the same rate — likelihood is similar — but the blast radius of a compromised marketing site (defacement, some reputational damage) is nowhere near the blast radius of a compromised payments database (regulatory exposure, mass PII leak, direct financial fraud, contractual liability with your payment processor). **blast-radius-and-network-segmentation** (L07) taught you to contain what a single compromised credential or container can reach *inside one system*. The architect uses the same blast-radius thinking one level up: to decide how much a whole *asset class* deserves, before a single line of infrastructure gets provisioned.

**2. Given that blast radius, how many genuinely independent layers does this asset need — and are the layers it has actually independent?** This is **risk-based-layer-budgeting**, the core skill of this lesson. A "layer budget" is a conscious, written number: the crown-jewel payments API gets a minimum of five independent controls across its full path (perimeter, boundary, app logic, data at rest, infra segmentation) with observability wired to all five; the internal admin dashboard used by twelve employees gets two. The word doing the real work is *independent*. Two WAF vendors in front of the same origin are not two layers — they fail together the moment an attacker finds a payload neither vendor's ruleset catches, because both live at the same trust boundary solving the same problem the same way. A real second layer has to sit at a *different* trust boundary, catch a *different* failure mode, and — critically — survive the first layer's total failure. This is **no-single-point-of-trust** applied at the scale of the whole system design: not "the client can't be trusted" (L02's narrow claim) but "no single team's control, no single credential, no single service, and no single class of control should be the only thing standing between an attacker and the crown jewels." An architect auditing a layer budget asks, for every pair of controls claimed as "two layers": *if the first one silently failed right now, would the second one still catch this — and would anyone know it happened only because of the second one?*

**3. Which of those layers are structural, and which are compensating — and does the budget lean on compensating controls where it needed structural ones?** **structural-vs-compensating-controls** is a distinction every earlier lesson touched (L03's WAF is compensating, its origin-lockdown is closer to structural; L05's in-code authorization check is structural, its audit log is compensating) but the architect is the one who has to *decide the ratio* on purpose. A structural control removes an entire attack class by construction — parameterized queries make SQL injection impossible regardless of who forgets to sanitize input; a network policy that makes the payments service unreachable except from the API gateway makes lateral movement impossible regardless of what gets compromised elsewhere. A compensating control limits damage after something already went wrong — a WAF rule, an anomaly alert, a rate limit. Compensating controls are cheaper to add, which is exactly why under-resourced teams over-rely on them: it's much faster to bolt on a monitoring dashboard than to redesign a service boundary. The architect's job is to notice when a layer budget is "five layers deep" on paper but four of the five are compensating controls sitting behind one missing structural one — which means all five fail together the moment that one structural gap gets exploited.

The reason this has to be an org-wide, standard-setting function and not something each team decides locally is straightforward: blast radius doesn't respect team boundaries. The marketing team's low-risk microsite can share a VPC, a CI/CD pipeline, or a base container image with the payments service, and a compromise of the "who cares, it's just marketing" system becomes the entry point into the crown jewels — this is the org-wide reading of **no-single-point-of-trust**: no single *team's* risk tolerance should be allowed to become the whole org's actual exposure. Local teams are well-positioned to implement layers correctly (that's L02 through L09); they are structurally badly-positioned to decide how many layers their system *needs*, because that requires visibility into what else shares its blast radius — which only the architect role has.

## The workflow

**Step 1 — Inventory assets and classify by blast radius, not by team or by gut feeling.**
Walk every system the org runs — services, databases, internal tools, third-party integrations, CI/CD infrastructure — and sort into tiers by "what is the worst realistic outcome if this is fully compromised," not "how important does the owning team think it is." A payments database, an auth service, and a secrets store are Tier 0 regardless of team size. An internal Slack bot is Tier 2 even if the team that built it is proud of it.

**Step 2 — Map the full client-to-dependencies path for each tier, and lay existing controls onto it.**
For a representative system in each tier, walk the whole path this guide has covered layer by layer: client (L02) → perimeter (L03) → API/service boundary (L04) → application logic (L05) → data at rest (L06) → infra/network (L07) → CI/CD and dependencies (L08) → observability (L09). Mark what control exists at each hop today. Gaps become visible immediately once it's a row-by-row matrix instead of an oral tradition of "I think the DB is encrypted."

**Step 3 — For each existing control, tag it structural or compensating, and check independence.**
For every layer, ask: does this control make the failure impossible, or does it just make the failure smaller/slower/more visible? Then check pairs: do any two "layers" actually share a common failure mode (same IAM role, same base image, same vendor, same on-call human who has to notice the same alert)? If yes, that's one layer wearing two hats, not two layers.

**Step 4 — Set the layer budget per tier: a minimum count of independent, mostly-structural controls, sized to blast radius.**
Write it down as a number with a reason attached, not a vibe: "Tier 0 requires ≥5 independent layers spanning perimeter through data-at-rest, at least 3 of which must be structural, plus mandatory blast-radius-scoped observability." This budget is the artifact's spine (see below).

**Step 5 — Turn the budget into a gate, not a suggestion.**
Wire the budget into design review or the ADR template (see `design-docs-adrs` in Going Deeper): a new Tier 0 system cannot go to production without a reviewer checking its control matrix against the budget and signing off, with a named exception process (time-boxed, owner-assigned, tracked) for anything shipped under-budget.

**Step 6 — Set a review cadence and explicit re-budgeting triggers.**
A layer budget set at launch goes stale the moment the system's blast radius changes — new data types stored, new regulatory scope, a merger of two databases, a new third-party integration added to the dependency graph. Cadence: Tier 0 reviewed quarterly and on any architecture change; Tier 1 semi-annually; Tier 2/3 annually or on incident.

## Produce the artifact

The artifact is two parts: a human-reviewable **control matrix with written justification**, and a machine-checkable **layer-budget policy** that a design-review gate or CI check can reference. Both are for one real system — here, Northwind Commerce's order-and-refund platform, the same shape of system referenced throughout this guide (public storefront → order API → refund logic → payments DB → payment-processor dependency).

**Part 1 — Asset classification for the full portfolio (excerpt):**

| Asset | Tier | Blast radius if fully compromised |
|---|---|---|
| Payments DB (card tokens, refund ledger) | 0 | Regulatory fines (PCI), mass financial fraud, contractual termination by payment processor |
| Auth service / session store | 0 | Full account takeover across every downstream system that trusts its tokens |
| Order & refund API | 0 | Direct financial loss via forged refunds; read access to every customer's order history |
| Customer support internal tool | 1 | PII exposure for customers a given agent has touched; no direct financial write access |
| Marketing analytics pipeline | 2 | Aggregate, mostly non-PII data exposure; reputational, not financial |
| Public marketing site | 3 | Defacement, reputational; no customer data, no write path to Tier 0/1 systems |

**Part 2 — Layer-by-layer control matrix for the Tier 0 order & refund API**, mapped against this guide's own layers, with structural/compensating tags:

| Layer (lesson) | Control in place | S/C | Independent of others? |
|---|---|---|---|
| Client (L02) | None trusted; all checks re-run server-side | — | n/a — advisory only |
| Perimeter (L03) | TLS 1.2+, CDN origin-lock, WAF rate limit on refund endpoint | C | Yes — network edge, own failure mode (rule misses a new payload shape) |
| API boundary (L04) | Every internal call re-validates auth token + schema, including service-to-service | S | Yes — different trust boundary than perimeter; survives WAF bypass |
| App logic (L05) | Refund handler checks `order.owner_id == session.user_id` and `refund.amount <= order.remaining_balance` in code, not just at the route | S | Yes — survives both perimeter and boundary bypass; this is the one a forged-but-valid token still has to clear |
| Data at rest (L06) | Card tokens encrypted with per-customer key; DB credentials scoped read-only for the reporting service, read-write only for the refund service | S | Yes — survives full app-layer compromise; limits what a stolen DB dump or leaked credential actually yields |
| Infra/network (L07) | Refund service reachable only from the API gateway via network policy; no direct DB access from the marketing VPC | S | Yes — contains lateral movement even if a *different* Tier 2/3 system is popped first |
| Supply chain (L08) | Signed container images, dependency SBOM scanned in CI, refund service pinned to reviewed base image | S/C mix | Partially — shares CI infra with lower-tier systems; **flagged gap**, see justification below |
| Observability (L09) | Alert on refund-amount anomalies, alert on any direct-DB-access attempt bypassing the service | C | Yes — the layer that makes every other layer's silent failure visible |

**Written justification (the part a reviewer actually reads):**

> Northwind's order & refund API is Tier 0: full compromise means forged refunds at scale and exposure of every customer's payment history. It carries **6 independent layers**, 4 of them structural, satisfying the Tier 0 budget (≥5 independent, ≥3 structural). The one flagged gap — supply chain (L08) sharing CI infrastructure with Tier 2/3 systems — means a compromised marketing-site build pipeline could theoretically push a malicious image through the same CI system that builds the refund service. This violates **no-single-point-of-trust** at the org level: two systems in different risk tiers currently share one control (CI signing) that, if bypassed, defeats the supply-chain layer for both simultaneously. **Remediation, not acceptance**: separate signing keys and a required manual approval gate for any Tier 0 deploy, tracked as a Q3 action with the platform team as owner.

**Part 3 — Layer-budget policy (machine-checkable, referenced by the design-review gate):**

```yaml
# layer-budget-policy.yaml
# Referenced by design review checklist and quarterly architecture audit.
tiers:
  tier_0:
    description: "Full compromise = direct financial loss, regulatory exposure, or mass PII leak"
    min_independent_layers: 5
    min_structural_layers: 3
    required_layer_categories:
      - perimeter
      - api_boundary
      - app_logic_authz
      - data_at_rest
      - infra_segmentation
      - observability
    review_cadence: quarterly
    reboudget_triggers:
      - new_data_classification_added
      - new_third_party_dependency_with_write_access
      - merger_or_split_of_underlying_datastore
      - post_incident_review_finding
    exception_process:
      requires: [owner, expiry_date, compensating_interim_control]
      max_duration_days: 90

  tier_1:
    description: "Compromise = scoped PII exposure or internal-only operational impact"
    min_independent_layers: 3
    min_structural_layers: 1
    review_cadence: semi_annual

  tier_2:
    description: "Compromise = aggregate/non-PII data exposure, no financial write path"
    min_independent_layers: 2
    min_structural_layers: 0
    review_cadence: annual

  tier_3:
    description: "Compromise = reputational only, no customer data, no write path to tier 0/1"
    min_independent_layers: 1
    min_structural_layers: 0
    review_cadence: annual_or_on_incident
```

That YAML file is the enforceable half of the artifact: a design-review bot or a quarterly audit script can walk a system's declared tier, count its declared layers against `min_independent_layers`, and fail the review if the count (or the structural minimum) isn't met — turning "we should really have more layers around that" from a hallway opinion into a gate nobody can quietly skip.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **Security Theater by Layer Count** | A system's design doc lists "7 layers of defense," but 4 of them are redundant instances of the same control (two WAFs, two IDS tools) sharing one failure mode | Nobody checked independence — counting *instances* of controls instead of *genuinely different* failure modes being covered |
| **The Crown Jewel That Inherited a Public Budget** | A feature that started as a low-risk internal prototype quietly starts storing real customer payment data eighteen months later, still running under its original Tier 2 budget | Tiering was assigned once at project kickoff and never revisited as scope grew — no re-budgeting trigger tied to "new data classification added" |
| **Compliance-Driven Budgeting Instead of Risk-Driven** | Every system gets the exact same checklist of controls because "that's what the SOC 2 audit asks for," regardless of actual blast radius | Compliance frameworks set a floor, not a ceiling, and are often generic across industries — treating them as the budget itself skips the actual risk analysis this lesson is about |
| **The Static Budget** | A Tier 0 system's control matrix hasn't been reviewed since it launched three years ago; two of its "layers" were quietly disabled during an infra migration and nobody re-verified | No mandated review cadence, or a cadence that exists on paper but isn't tied to an actual calendar owner |
| **Uniform Layers Everywhere** | The internal admin tool used by six people gets the same five-layer treatment as the payments API — slower ship cycles, alert fatigue, and reviewers who stop reading design docs because every one of them claims maximum rigor | No tiering at all, or a tiering exercise that was skipped because "just be secure everywhere" sounds safer than making an actual risk call |
| **Local Optimization Blindness** | Every individual team's system passes its own security review; nobody owns the question of what a compromised low-tier service can reach in a *different* team's high-tier system | Layer budgets set and reviewed per-team, with no org-level view of shared infrastructure, shared CI, or shared network paths — see the CI-signing gap in the artifact above |
| **The Budget With No Owner or Enforcement Mechanism** | The control-matrix doc is well-written, accurate, and completely ignored — new systems ship without anyone checking it against the budget | The matrix exists as a document, not a gate; nothing in the design-review or deploy pipeline actually reads `layer-budget-policy.yaml` |
| **Confusing Layer Count with Independence** | Five controls are listed for a Tier 0 system, but all five are enforced through the same IAM role or the same config-management pipeline | The failure mode of one shared dependency (a leaked IAM credential, a compromised config repo) takes out all five "layers" in one move — this is exactly what **no-single-point-of-trust** is checking for and what a naive layer *count* misses |
| **Supply Chain Excluded From the Budget for "Legacy" Systems** | A five-year-old Tier 0 system has excellent app-layer and data-at-rest controls but was never brought into the CI-signing and SBOM-scanning rollout because "it's stable, don't touch it" | Supply-chain integrity (L08) gets treated as a new-system-only concern instead of a portfolio-wide budget line, leaving the oldest and often most-trusted systems the least covered |

## Terms used

- **risk-based-layer-budgeting** — consciously deciding, per asset class and in writing, how many genuinely independent controls a system gets, sized to its blast radius rather than applied uniformly or by gut feeling. The core deliverable of this lesson: a number with a reason attached, enforced as a gate.
- **structural-vs-compensating-controls** — a structural control removes an attack class by construction (parameterized queries, network policy making a service unreachable except from one caller); a compensating control limits damage after something already went wrong (a WAF rule, an anomaly alert). The architect sets the *ratio* the org requires per tier, because compensating controls are cheaper to add and get over-relied on under time pressure.
- **no-single-point-of-trust (org-wide)** — extended from its narrower per-system reading in L01–L09: no single team's risk tolerance, shared credential, shared CI pipeline, or shared infrastructure component should be able to defeat the layer budgets of two different risk tiers at once. Checked by asking, for any two "independent" layers, whether they'd actually fail together.
- **blast-radius-and-network-segmentation** (L07, applied one level up) — the same "what can this reach if compromised" question, asked here about a whole asset class before any infrastructure is provisioned, to decide the tier and therefore the budget.
- **trust-boundary** (L03/L04) — the architect's control matrix is literally a walk of every trust boundary in the client-to-dependencies path, one row per boundary, to check nothing was skipped.
- **assume-breach-and-observability** (L09) — every tier's budget requires at least one layer whose entire job is making the other layers' silent failure visible; a budget with controls but no observability layer can't prove any of the other layers are actually working.
- **supply-chain-and-pipeline-integrity** (L08) — explicitly called out as a budget line that legacy and "boring" Tier 0 systems are most likely to be missing, because it's often added org-wide after those systems already shipped.

## Going deeper

- **Sibling lessons**: This lesson is the synthesis point for the whole guide — every layer from [L02 — Never Trust the Client](./L02-never-trust-the-client.md) through [L09 — Assume Breach](./L09-assume-breach-observability.md) becomes one row in the control matrix above. [L01 — One Control, One Breach](./L01-one-control-one-breach.md) is the founding argument this lesson operationalizes into a repeatable, org-wide process instead of a one-off lesson learned from a single incident. [L07 — Infra and the Network](./L07-infra-network-blast-radius.md) is the closest sibling in spirit — this lesson takes L07's blast-radius reasoning and applies it to decide tiers *before* any network gets designed, rather than containing damage after the design exists.
- **Corpus guides**: `../risk-management/_index.md` for the formal blast-radius/likelihood scoring methodology behind the tiering in Step 1. `../threat-modeling/_index.md` for walking the client-to-dependencies path systematically rather than from memory. `../design-docs-adrs/_index.md` for wiring the layer-budget gate into the review process teams already use, so it's enforced rather than aspirational. `../systems-thinking/_index.md` for reasoning about shared infrastructure and cross-team blast radius rather than optimizing one system in isolation. `../distributed-systems/_index.md` and `../microservices/_index.md` for why shared CI, shared base images, and shared network paths are the default in modern architectures — and therefore why the "Local Optimization Blindness" pitfall above is the norm unless someone actively counters it. `../incident-response/_index.md` and `../sre-reliability-engineering/_index.md` for the review-cadence triggers (post-incident re-budgeting) referenced in the YAML policy. `../privacy-compliance-law/_index.md` for where regulatory scope (PCI, GDPR-class data) should raise a tier, not substitute for the risk analysis.
