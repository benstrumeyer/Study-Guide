# L09 — Scale, Limits, Cost, and Operating the Tenant

> Throughput arithmetic, object ceilings, HSC mode's capability tradeoff, seven-day logs, and all-users MAU billing.

**Tier:** Expert
**Lesson handle:** Sizing an external tenant from arithmetic (200 req/sec ceiling, per-flow request-consumption weights), the object and app-registration ceilings that shape how many tenants and clients you provision, the HSC-mode tradeoff between raw scale and directory-query capability, the thin native observability story, and the MAU billing rule that catches teams who assume B2B-guest-only pricing.

---

## Intuition

Picture a small toll bridge with exactly 200 booths that can process a car per second, combined, across every lane. Some cars are quick — a returning commuter who taps a pass and rolls through in one booth-second. Some cars are slow — a first-time visitor who has to pull over, fill out a form, get a temporary badge printed, and get waved through, consuming six booth-seconds before they're on the bridge. The bridge doesn't care how many *cars* want to cross per second. It cares how many *booth-seconds* get consumed per second, because that's the resource that's actually capped.

This is exactly how an external tenant's throughput limit works, and it is the single most common sizing mistake: people ask "how many users per second can we support?" as if it were one number. It isn't. It's 200 divided by however many booth-seconds your busiest flow costs. A tenant doing nothing but returning-user sign-ins can process far more people per second than the same tenant during a launch day dominated by new sign-ups with email verification. Sizing this tenant is arithmetic, not vibes — and the formula is short enough to do on a whiteboard before you commit to a launch date.

The rest of this lesson is the same idea applied to other resources that look infinite until they aren't: how many *objects* (mostly user accounts) a tenant can hold before you need to call support, how many tenants you're allowed to spin up under one subscription, and the sharpest tradeoff in the whole platform — a "high scale" mode that buys you enormous headroom on user count by removing entire categories of directory query you might be relying on without realizing it. Layered on top of all of that is an operational reality that's easy to miss until an incident: the platform keeps very little history. Logs age out in a week. There's no provisioning log at all. If you don't actively export data somewhere durable, your forensic window for "what happened to this user's account three weeks ago" is simply gone.

---

## What's actually happening

### The 200 requests/second ceiling, and why "requests" isn't "users"

An external tenant is rate-limited at three layers simultaneously: **20 requests/sec per IP address**, **200 requests/sec for the whole tenant**, and — for trial tenants specifically — a lower **20 requests/sec** tenant-wide ceiling regardless of IP distribution. The per-IP limit exists to blunt a single bad actor or a misconfigured client hammering the endpoint from one address; the per-tenant limit is the real capacity planning number for anyone forecasting a launch.

The critical detail is what counts as a "request" here isn't one HTTP call — it's the whole authentication ceremony a user goes through, and different ceremonies cost different amounts. The platform expresses this as a documented request-consumption weight per flow:

- **Sign-up** consumes 6 requests worth of budget.
- **Sign-in** consumes 4.
- **Password reset** consumes 4.
- **Email one-time-passcode (OTP)** adds 2 on top of whichever flow it's attached to.

From this, the platform derives a simple formula: **Tokens/sec = 200 / requests-consumed**. Plug in a flow's weight and you get the maximum steady-state rate at which that flow alone can complete, tenant-wide, before you're rate-limited.

Work the arithmetic for a concrete, easy-to-get-wrong scenario: a launch day where every new customer is signing up for the first time, and — because you (reasonably) want to verify the email address is real — sign-up includes email OTP. That's 6 (sign-up) + 2 (OTP) = **8 requests-consumed per user**. Tokens/sec = 200 / 8 = **25 sign-ups per second**, tenant-wide, sustained. That's roughly 90,000 new accounts an hour if the rate held constant, which sounds like a lot — until you remember that launch traffic doesn't arrive as a smooth rate, it arrives as a spike right when a marketing email goes out or a product gets featured somewhere. A spike that exceeds the sustained ceiling doesn't queue politely; it starts getting rate-limited, and users see failures at the worst possible moment — their first impression of the product.

Compare that to a mature product a year post-launch, where the overwhelming majority of traffic is returning users signing in, no OTP: 200 / 4 = **50 sign-ins per second**, double the launch-day OTP-heavy sign-up rate. Same tenant, same 200 req/sec ceiling, very different practical capacity — because the *mix* of flows changed, not the platform.

This is why sizing has to happen per-scenario, not once. A team that computes "our tenant supports 50 users/sec" from the sign-in weight and then gets surprised on launch day, when the mix is sign-up-heavy with OTP, has done the arithmetic against the wrong flow.

### Object limits: the ceiling on how many users a tenant can hold

Separate from throughput (how fast) is capacity (how many, total). An external tenant defaults to **300,000 objects** — this includes user accounts and other directory objects, not just "customers" in some narrower sense — and that default is **raisable via a support request** if a product's user base is going to exceed it. This is not a hard platform ceiling; it's a starting quota, and the practical lesson is to request the increase *before* you're within striking distance of it, not when you hit the wall in production.

**Trial tenants are different in kind, not just degree**: they're capped at **10,000 objects**, and that cap is **non-extendable** — no support request raises it. A trial tenant is for evaluation and prototyping, not for a product that's about to onboard its first 15,000 users. Building a real launch on a trial tenant and discovering the hard 10,000 ceiling mid-rollout is an entirely avoidable failure mode; the fix is knowing at design time that trial and production tenants have structurally different capacity, not just different price tags.

A subscription is further limited to **20 external tenants**. This matters for teams that reach for "spin up a separate tenant per environment" or "per customer" as an isolation strategy — the ceiling on tenant count means that pattern doesn't scale indefinitely under one subscription, and a multi-tenant-per-customer architecture needs to be evaluated against this number early, not assumed to be unlimited.

At the application-registration level, three limits shape how many clients and redirect targets one app can have: **1,000 scopes per app**, **100 redirect URIs per app**, and — worth calling out because it surprises people coming from more permissive platforms — **exactly one sign-out URL per app**. That last one is a real design constraint: if a single app registration needs to serve multiple client surfaces that each want to redirect somewhere different after sign-out, one app registration can't do it. The options are to register separate apps per surface or to route all sign-out redirects through a single URL that then internally dispatches to the right destination.

### HSC mode: trading directory-query capability for user-count headroom

Standard mode supports the directory features people expect — filtering, sorting, counting, full-text search, and transitive group membership queries via Graph — up to **15 million directory objects**. That's a large number, comfortably past what most products will ever reach, and standard mode is the right default.

**High-scale (HSC) mode** exists for the products that genuinely will blow past that — and it buys headroom the hard way, by removing capability rather than adding hardware. In HSC mode, the following are **unsupported, regardless of how large the directory actually is**: advanced Graph directory queries (filter, sort, count, search, transitive membership), **delta queries**, and **outbound SCIM provisioning**. These aren't temporarily degraded or rate-limited differently — they don't work in HSC mode at all.

The reason this is the sharpest tradeoff in the whole platform, not just another limit to note, is that these are exactly the capabilities an admin console, an analytics pipeline, or a provisioning integration is built on. "Show me all users who signed up last week" is a filtered/sorted query. "Sync group membership changes into our downstream HR-adjacent system" is a delta query. "Push new hires from our directory into a third-party SaaS tool automatically" is outbound SCIM. A team that flips into HSC mode to handle directory size, without first inventorying what their admin tooling and integrations actually query for, can find that the feature that unblocked their scale problem quietly broke their internal admin dashboard.

The decision trigger, put plainly: **stay on standard mode unless you have a directory that will exceed roughly 15 million objects, or a documented, hard requirement to operate past that scale** — and if you do cross into HSC mode, audit every consumer of Graph directory queries, delta queries, and SCIM provisioning first, because those consumers will break, not degrade gracefully.

```mermaid
flowchart LR
    subgraph Standard["Standard Mode"]
        S1["Advanced Graph queries<br/>(filter, sort, count, search)"]
        S2["Transitive group membership"]
        S3["Delta queries"]
        S4["Outbound SCIM provisioning"]
        S5["Supported up to ~15M objects"]
    end

    subgraph HSC["HSC (High-Scale) Mode"]
        H1["Advanced Graph queries: unsupported"]
        H2["Transitive group membership: unsupported"]
        H3["Delta queries: unsupported"]
        H4["Outbound SCIM: unsupported"]
        H5["No documented object ceiling from this constraint"]
    end

    Trigger{"Directory will exceed<br/>~15M objects, or a hard<br/>documented requirement<br/>to operate past that scale?"}

    Trigger -- "No — default choice" --> Standard
    Trigger -- "Yes, and admin tooling/<br/>integrations audited<br/>for query dependence" --> HSC

    style Standard fill:#1f6f43,color:#fff
    style HSC fill:#8a3b12,color:#fff
```

### The observability story: short retention, thin coverage, one durable export path

Native logging in an external tenant is intentionally minimal, and treating it as a durable audit trail is a mistake. **Log retention is seven days.** Whatever happened to a user's account, a sign-in attempt, or a token issuance eight days ago is gone from native storage — there's no native archive to page back into.

Two gaps compound the short window. First, **sign-up logs are a preview feature that exists only in external tenants** — workforce tenants don't have an equivalent, and even in external tenants it's explicitly a preview capability, not a mature guarantee. Second, **there are no provisioning logs at all** in external tenants — if something goes wrong in how an account got created or attributes got populated, there's no dedicated log stream to trace it through natively.

The durable path is **Azure Monitor for external tenants**, itself still marked **preview**, which is the mechanism for exporting logs somewhere with retention you control before the native seven-day window closes them off. The operational conclusion is unambiguous: if a team needs more than a week of look-back — for compliance, for incident response, for basic "what happened to this account" support tickets — Azure Monitor export has to be wired up proactively. It is not something you reach for after an incident, because by the time the incident is noticed, the native seven-day window may have already closed over the relevant events.

One more piece worth flagging precisely because it's tempting to lean on: **"User Insights" (reports for application user activity) is retiring August 31, 2026**, with documented migration guidance already published. Any monitoring plan built today that treats User Insights as its dashboard of record is building on a feature with a public expiration date. It should not anchor a durable monitoring story — Azure Monitor export is the piece to build the durable story around instead.

```mermaid
sequenceDiagram
    participant U as User action
    participant T as Tenant (native logs)
    participant AM as Azure Monitor export (preview)
    participant Ops as Incident responder

    U->>T: Sign-in / sign-up / token issuance event
    T->>T: Event recorded, 7-day retention clock starts
    Note over T: Day 0-7: event visible natively

    T-->>AM: Continuous export (if configured)
    Note over AM: Durable retention, controlled by the team

    Note over T: Day 7: native event expires, gone from tenant logs

    Ops->>T: Query native logs for an event from day 10
    T-->>Ops: Not found — outside 7-day window

    Ops->>AM: Query exported logs for the same event
    AM-->>Ops: Found — export ran before day 7 cutoff
    Note over Ops: If export was never configured,<br/>this query also comes back empty
```

### The billing asymmetry: workforce bills guests, external bills everyone

Both tenant types bill on monthly active users (MAU), but the *definition* of a billable user differs in a way that has caught teams off guard when they carried a workforce-tenant mental model into an external tenant. **Workforce tenants bill MAU only for B2B guest users** — internal employee accounts (`UserType` other than Guest) aren't counted toward the MAU bill in that model. **External tenants bill MAU for every user, regardless of role or `UserType`.** There's no internal/external distinction to exploit in an external tenant — every consumer or business-customer account that authenticates in a given month counts.

This guide does not state a specific free MAU allowance for External ID, because that number wasn't verified against a first-party source for this product; do not plan a budget around an assumed free tier without confirming the current figure directly. What's confirmed and safe to build a mental model on is the *rule* — all users count, not just guests — and that rule alone is often what changes a rough cost estimate by an order of magnitude if a team quietly assumed the workforce-tenant guest-only billing carried over.

---

## The workflow (copy this)

Run this sequence whenever you're sizing a new external tenant for a launch, or re-sizing an existing one ahead of a growth event.

**Step 1 — Enumerate the flow mix for the scenario you're sizing.**
Don't compute one number for the tenant. Compute it per scenario: launch day (sign-up heavy), steady state (sign-in heavy), a password-reset campaign, whatever the actual traffic shape will be. For each scenario, estimate the percentage of traffic in each flow (sign-up, sign-in, password reset) and whether OTP is attached.

**Step 2 — Compute requests-consumed per user for the dominant flow in each scenario.**
Use the weights: sign-up 6, sign-in 4, password reset 4, +2 if OTP is involved. If a scenario blends flows, compute a weighted average requests-consumed per user across the mix, not just the worst-case single flow, unless you specifically want the worst-case number for a stress test.

**Step 3 — Apply Tokens/sec = 200 / requests-consumed to get the ceiling for each scenario.**
This gives you the sustained tenant-wide max for that scenario. Compare it against your traffic forecast, remembering that marketing spikes and press moments don't arrive as smooth averages — build headroom, don't size to the exact forecasted peak.

**Step 4 — Check the object-count trajectory against the 300,000 default and the 20-tenant subscription ceiling.**
Project user growth for the next 12-18 months. If you'll approach 300,000 objects, file the support request to raise it well before you're close, not when you hit it. If your architecture is heading toward per-customer or per-environment tenants, check that plan against the 20-tenants-per-subscription ceiling now.

**Step 5 — Decide standard vs. HSC mode, and if HSC, audit the query dependents first.**
Standard mode is the default. Only consider HSC if the directory will genuinely exceed the ~15 million object range standard mode supports, or there's a hard documented requirement to operate past that scale. Before switching, list every consumer of Graph filter/sort/count/search/transitive-membership queries, delta queries, and outbound SCIM provisioning — admin dashboards, analytics jobs, HR-adjacent sync integrations — and confirm each one either doesn't apply here or has an alternative path that doesn't depend on the unsupported query types.

**Step 6 — Wire up Azure Monitor export before you need more than seven days of history.**
Treat this as a launch-blocking task, not a post-incident scramble. Confirm what retention window your compliance, support, and incident-response needs actually require, and configure export to cover that window durably. Do not build a monitoring plan around User Insights, given its documented retirement date.

**Step 7 — Confirm the MAU billing model matches your budget assumptions.**
If anyone on the team previously worked with a workforce tenant, explicitly state in the design doc: "this external tenant bills MAU for all users, not just guests." Re-derive the cost forecast under that rule rather than carrying over a workforce-tenant assumption.

---

## Produce the artifact

The artifact for this lesson is a tenant-sizing worksheet — one page per tenant, filled out before launch and revisited at each significant growth milestone.

```
TENANT SIZING WORKSHEET — [Tenant Name / Environment]
=====================================================

THROUGHPUT SIZING (per scenario)

  Scenario: [e.g., "Launch day"]
    Flow mix: [e.g., 80% sign-up w/ OTP, 20% sign-in]
    Weighted requests-consumed/user: [e.g., 0.8*(6+2) + 0.2*4 = 7.2]
    Tokens/sec ceiling: 200 / [weighted value] = [result]
    Forecasted peak users/sec: [estimate]
    Headroom: [ceiling - forecast, or ratio]

  Scenario: [e.g., "Steady state, 6 months post-launch"]
    Flow mix: [...]
    Weighted requests-consumed/user: [...]
    Tokens/sec ceiling: [...]
    Forecasted peak users/sec: [...]
    Headroom: [...]

OBJECT CAPACITY

  Current object count: [figure]
  300,000 default ceiling — projected date of approach: [date, or "N/A"]
  Support request to raise filed: [Yes — date / No — planned for date / N/A]
  Tenant is trial (10,000, non-extendable)?  [Yes/No]
  Tenants under this subscription: [count] / 20 max

APP REGISTRATION LIMITS CHECK

  Scopes needed vs. 1,000 max: [count] — [OK / at risk]
  Redirect URIs needed vs. 100 max: [count] — [OK / at risk]
  Sign-out URL strategy (exactly 1 per app): [single URL / per-app registrations
    split by surface / dispatcher pattern]

MODE DECISION

  Standard or HSC: [choice]
  If HSC — Graph filter/sort/count/search dependents: [list, or "none found"]
  If HSC — delta query dependents: [list, or "none found"]
  If HSC — outbound SCIM dependents: [list, or "none found"]
  If HSC — mitigation for each dependent above: [plan, or accepted gap]

OBSERVABILITY PLAN

  Native retention relied upon: [7 days — confirm this is sufficient for what?]
  Azure Monitor export configured: [Yes — target/destination / No — planned for date]
  Compliance/incident-response retention requirement: [e.g., 90 days]
  Does export cover that requirement? [Yes/No]
  Sign-up logs (preview) in use for: [purpose, or "not relied upon"]
  Provisioning log gap — mitigated by: [alternative tracing, or accepted gap]
  User Insights retirement (Aug 31, 2026) — plan does NOT depend on it: [confirmed]

BILLING MODEL

  Tenant type: [workforce / external]
  MAU billing rule: [workforce = B2B guests only / external = all users]
  Budget forecast re-derived under correct rule: [Yes/No]
  Free MAU allowance assumed: [state explicitly if assumed, and how confirmed —
    do not carry over an unverified figure]
```

Fill every field before a launch or a scale milestone. A blank field in the throughput or object-capacity sections is a number you'll otherwise discover the hard way, in production, at the worst possible moment.

---

## Pitfalls

**Pitfall 1: Sizing throughput from the sign-in weight and launching with sign-up-heavy, OTP-heavy traffic.**

The tell: a capacity estimate that says "we support 50 requests/sec" with no scenario attached. Someone computed 200/4 (the sign-in weight) and stopped there. Launch day is a wall of new sign-ups with email verification, which costs 8 requests-consumed per user, not 4 — half the assumed capacity.

Fix: always compute throughput per scenario, using the flow mix that scenario will actually have, per Step 1-3 of the workflow. A single "requests/sec" number without a named scenario attached is not a capacity estimate, it's a guess.

**Pitfall 2: Building a real launch on a trial tenant.**

The tell: prototyping happens in a trial tenant because it's the path of least resistance, and nobody revisits the tenant type before go-live. The team hits the 10,000-object ceiling mid-rollout and discovers, mid-incident, that it's non-extendable — there's no support request that raises it.

Fix: confirm tenant type (trial vs. production) explicitly before committing a launch date, and provision a real tenant with the 300,000 default (raisable) well ahead of any onboarding push that could approach 10,000 users.

**Pitfall 3: Flipping to HSC mode to solve a scale problem without auditing what breaks.**

The tell: directory size is approaching the standard-mode ceiling, someone flips HSC mode on as the fix, and two weeks later the admin dashboard's "search users" box silently stops returning results, or a SCIM-based provisioning integration to a downstream tool goes quiet with no obvious error.

Fix: before enabling HSC mode, inventory every consumer of Graph filter/sort/count/search/transitive-membership, delta queries, and outbound SCIM — per Step 5 — and confirm each has a plan. HSC mode is a capability trade, not a free scale dial.

**Pitfall 4: Treating native logs as an audit trail.**

The tell: a support or compliance request comes in asking "what happened to this account two weeks ago," and the answer is "we don't have that anymore" — because native retention is seven days and nobody configured export.

Fix: configure Azure Monitor export (preview) before it's needed, sized to the actual compliance or incident-response retention requirement, not the platform's native default. Treat this as a pre-launch task, per Step 6.

**Pitfall 5: Anchoring a monitoring plan on User Insights.**

The tell: a monitoring or reporting plan references "reports for application user activity" as the dashboard of record, with no fallback noted, despite its documented August 31, 2026 retirement.

Fix: build the durable monitoring story around Azure Monitor export instead, and treat User Insights (where still available pre-retirement) as a convenience view at most, never the system of record.

**Pitfall 6: Assuming external-tenant billing follows the workforce guest-only MAU rule.**

The tell: a cost forecast for an external tenant is built by someone who previously worked with workforce tenants, and it only counts a subset of users as billable — mirroring the workforce rule where only B2B guests count toward MAU.

Fix: state explicitly, for every external tenant, that MAU billing covers all users regardless of role or `UserType`, and re-derive any cost forecast under that rule rather than carrying over a workforce-tenant assumption. Per Step 7, this belongs in the design doc as an explicit line, not an implicit assumption.

**Pitfall 7: Not planning around the one-sign-out-URL-per-app limit until multiple client surfaces need different post-sign-out destinations.**

The tell: a second client surface (a new mobile app, a partner-facing web portal) gets added to the same app registration late in a project, and the team discovers there's no way to configure a second sign-out redirect target on that registration.

Fix: decide early, per Step 4, whether multiple client surfaces will share one app registration or need separate registrations — or a single shared sign-out URL that internally dispatches to the right destination — rather than discovering the exactly-one-URL constraint after the fact.

---

## Terms used

- **Requests-consumed weight** — The documented cost, in request-budget units, of a single completed authentication flow: 6 for sign-up, 4 for sign-in, 4 for password reset, +2 if email OTP is involved. The unit the 200 req/sec ceiling is actually measured against, not raw HTTP calls or raw users.

- **Tokens/sec** — The derived sustained-throughput ceiling for a given flow, computed as 200 divided by that flow's requests-consumed weight. A per-scenario number, not a single tenant-wide constant.

- **Object** — A directory entry counted against the tenant's object ceiling; primarily user accounts, but not exclusively. The unit the 300,000 default (raisable) and 10,000 trial (non-extendable) limits are measured in.

- **HSC (high-scale) mode** — A tenant configuration that supports directory sizes beyond standard mode's ~15 million object range, at the cost of unsupporting advanced Graph directory queries (filter, sort, count, search, transitive membership), delta queries, and outbound SCIM provisioning — regardless of actual directory size once HSC is enabled.

- **Delta query** — A Graph query pattern for retrieving only what changed since a prior sync point, used by integrations that keep a downstream copy of directory state current without re-reading everything each time. Unsupported in HSC mode.

- **Outbound SCIM provisioning** — Automated push of account/attribute changes from the tenant to a downstream system using the SCIM protocol. Unsupported in HSC mode.

- **Sign-up logs (preview)** — A log stream covering account-creation events, available only in external tenants and explicitly a preview capability, not a mature guarantee.

- **Provisioning logs** — Logs tracing how accounts and attributes were provisioned. Not available at all in external tenants — there is no native stream to consult here.

- **Azure Monitor for external tenants (preview)** — The export mechanism for moving tenant log data into durable, externally-controlled storage before the native seven-day retention window closes it off. The recommended path for any retention requirement longer than a week.

- **User Insights** — The "reports for application user activity" feature, scheduled to retire August 31, 2026 with published migration guidance. Not a durable component to anchor a monitoring plan on.

- **MAU (monthly active users)** — The billing unit for both workforce and external tenants, with a rule that differs by tenant type: workforce tenants bill only B2B guest users; external tenants bill all users regardless of role or `UserType`.

---

## Going deeper

**Read:**

- The official service-limits reference page is the primary source for every number in this lesson — request-consumption weights, object ceilings, app-registration limits, and the HSC-mode capability list. Numbers on this class of platform are revised over time; treat any figure quoted here as a snapshot and re-check the live reference page before committing a capacity plan to a launch date.
- The external-tenant features comparison page is where the HSC-mode capability list and the standard-mode 15-million-object figure are documented side by side — read it directly rather than relying on secondhand summaries, since the exact boundary of what's unsupported in HSC mode is the single most consequential fact in this lesson.
- Look specifically for the current documentation on Azure Monitor for external tenants before wiring up export — as a preview feature, its configuration surface is more likely to have changed since this lesson was written than the throughput and object-limit numbers, which are more stable reference facts.

**Practice:**

- Take a real or hypothetical product and run the full Step 1-7 workflow against it: compute throughput ceilings for a launch-day scenario and a steady-state scenario, project the object-count trajectory against the 300,000/10,000 ceilings, and make an explicit standard-vs-HSC call with a written justification.
- If your organization has an admin dashboard or a downstream sync integration that depends on Graph directory queries, list every specific query type it uses (filter, sort, count, search, transitive membership, delta) and check each against the HSC-mode unsupported list — this is the audit Step 5 asks for, done for real rather than hypothetically.
- Compute your own tenant's Tokens/sec ceiling under a worst-case flow mix (100% sign-up with OTP) and compare it to your actual observed peak requests/sec from production metrics, if you have them. The gap between "worst-case ceiling" and "observed peak" is your real headroom.

**Bridge to L10:**

L09 gave you the arithmetic and the operational facts for running a tenant at scale: throughput sizing, object ceilings, the HSC tradeoff, the short native log window, and the MAU billing rule. L10 asks a different kind of question — not "how do I operate this platform correctly" but "when is this platform the right call at all, versus staying on Azure AD B2C or reconsidering the split between workforce and external tenants." That's a judgment call built on everything from L01 through L09, including the operational realities this lesson covered: a team weighing platform choice needs to know that HSC mode trades away directory-query capability, that logs don't persist past a week without proactive export, and that external-tenant billing counts every user — because those operational facts are inputs to the platform decision, not just implementation details to handle after the decision is made.
